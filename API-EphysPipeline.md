`EphysPipeline` runs an [`EphysPipelineConfig`](API-EphysPipelineConfig) over an [`EphysProject`](API-EphysProject). It is a handle class and owns no settings of its own: everything comes from the config, and per-recording state comes from each dataset's manifest. The GUI, generated scripts and your scripts all run through it.

Task-oriented coverage is on [Running pipelines from scripts](Running-Pipelines-from-Scripts).

**Source:** [`pipeline/@EphysPipeline/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline/%40EphysPipeline)

## Construction

```matlab
pipe = EphysPipeline(cfg)                             % EphysProject(cfg.Project.Root, ...) + refresh()
pipe = EphysPipeline(cfg, Project=P)                  % reuse a project (what the GUI does)
pipe = EphysPipeline(cfg, Project=P, Refresh=false)   % ... without refreshing it
```

Construction (and assigning a new `Config`) does two things:

1. `EphysPipeline.applyConfigToDatasets(cfg, P)` pushes shared settings onto the project and every dataset: `PythonExe`, `CondaEnv`, `SIConfig`, `ArtifactConfig`, `TrialConfig`, `ReaderOptions` (the `Acquisition` section), `NamePattern`, `DatasetKey`, and `OutputDir` (`<OutputRoot>/<Name>`) **only when an output root is set**. It never touches per-recording manifest state: `ProbeFile`, `ExcludeChannels`, `ManualArtifacts`, `SortingDir`, `BehaviorFile` (nor `Scale`, `Dtype` or `Manifest`). It does not rescan either: a changed `Acquisition` section can change which folders are recordings, so call `EphysProject.discover` (or build a new pipeline) after changing it.
2. `selectDatasets()` fills `DatasetIdx` from `Project.Selection` / `Project.Datasets`. A key that matches no dataset warns `EphysPipeline:UnknownDataset`.

Without `Project=`, the project is built with the config's `OutputRoot`, `PythonExe`, `CondaEnv`, `NamePattern`, `Recursive` (`Project.Recursive`) and `ReaderOptions` (the `Acquisition` section). A root that does not exist raises `EphysPipeline:NoRoot`.

## Properties

| Property | Meaning |
| --- | --- |
| `Config`, `Project` | the config and the project it runs on |
| `DatasetIdx` | indices of the selected datasets (all when `Selection = "all"`) |
| `ProgressFcn` | called with an event struct: `step`, `dataset`, `index`, `count`, `done`, `total`, `message` (see [Progress, logging and cancelling](#progress-logging-and-cancelling)) |
| `LogFcn` | one line per event; default `fprintf`. Set to `[]` to silence |
| `CancelRequested` | set by `cancel()` |
| `Results` | table `Step`, `Dataset`, `Status`, `Message`, `Output`, `Seconds`; accumulates until `reset()` |
| `LaunchedRuns` | background Kilosort4 runs: `Name`, `statusFile`, `resultsDir`, `logFile`, `logPos`, `done` — the shape the GUI's monitor consumes |

## plan

`T = pipe.plan()` or `pipe.plan(Steps=...)` returns `Step`, `Dataset`, `Key`, `Output`, `Status`, `Note` and writes nothing. Statuses are listed on the [Run tab](Run-and-Flow-Tabs#the-plan) page. Two families block a run: anything starting with `error` and `duplicate output`.

Notes worth knowing:

- **signals** produces one row per output file; **export** produces `export:<fmt>` rows, one per format. An `export:epochs` row's note gives the window and the events it is cut around (the paired trials, `EpochLine`, or the trial line / only dig-in line), and flags a missing or unapproved pairing.
- The behavior note says when matching counts will be approved (`Behavior.AutoApprove`).
- `no extract file` is only reported when the Signals step is not part of the same run.
- Rows that would write sorted units are checked for unit-label problems: `error: unit identity` (the dataset name does not match `Project.NamePattern`) and `error: unit label collision` (another selected or already-sorted dataset shares a subject and start minute).

## run

```matlab
R = pipe.run();                                 % every enabled step, in order
R = pipe.run(Steps=["signals" "spikes"]);       % these steps, even if disabled in the config
R = pipe.run(DryRun=true);
```

`run` validates (`EphysPipeline:ConfigInvalid` on errors), plans (`EphysPipeline:PlanInvalid` on blocking rows), then dispatches each step. An unknown step name raises `EphysPipeline:BadStep`.

`run` sends one progress event as each step starts (see below). `DryRun` reaches the sorting, signals, spikes and export steps only. The probe, behavior and artifacts steps run normally and still write manifests, `<Name>_behavior.mat`, pairing records and the artifact cache.

Errors on one dataset are recorded as an `error` row and the run continues with the next dataset.

### Step methods

Each step is a method, and can be called directly even when the step is disabled. All take `Datasets=` (a subset of the selected indices); the last four also take `DryRun=`.

| Method | Step | Calls | Result rows |
| --- | --- | --- | --- |
| `checkProbes` | `probe` | assigns `Probe.DefaultProbeFile` where missing (written to the manifest when `WriteDefaultToManifest`), checks channel counts | `ok`, `no probe`, `probe file missing`, `probe-channel mismatch` |
| `checkBehavior` | `behavior` | `findEpsychSessions` + `matchEpsychSession`; then `pairTrialsFor` when `Behavior.PairTrials` (with `Behavior.AutoApprove`, `d.autoApproveTrialPairing` approves a pairing whose counts match without cuts); then `behaviorToMat` when `Behavior.WriteFile` | `associated`, `matched (prefix)`, `matched (time)`, `ambiguous`, `unmatched`; plus `behavior:pairing` (`approved`, `auto-approved`, `needs review`, `count mismatch`, `no trial line`, `error`) and `behavior:file` |
| `runArtifacts` | `artifacts` | `artifactIntervalsFor` per dataset, with the cache | `done`, `skipped`, `error` |
| `runSorting` | `sorting` | by `Sorting.Engine`: `d.runSpikeInterface(...)` (`"spikeinterface"`, with the dataset's own `SIConfig`) or `d.runKilosort(...)` (`"kilosort"`: writes a `.bin`, runs Kilosort4 natively), both with `ExtraSettings=ks4Settings, ArtifactIntervals=…, DryRun=…, Wait=…`; then `writeManifest` | `done`, `launched`, `skipped`, `dry run`, `error` |
| `runSignals` | `signals` | `d.toMat(...)` with the configured exclude handling | one row per file |
| `runSpikeDetection` | `spikes` | `d.spikesToMat(...)` | `done`, `skipped`, `error` |
| `runExport` | `export` | `d.exportChronux` / `d.exportFieldTrip` / `d.exportEpochs` per format; an unknown format raises `EphysPipeline:BadFormat` | one row per format; an `epochs` row's message adds the epoch count, event name and window |

### Artifact intervals and the cache

```matlab
[iv, source] = pipe.artifactIntervalsFor(d);                  % cached automatic + manual
[iv, source] = pipe.artifactIntervalsFor(d, report);          % report(done, total, msg) hears a detection
[iv, source] = pipe.artifactIntervalsForStep(d, applyAuto, report); % what a step actually silences
```

`artifactIntervalsFor` returns the manual periods plus, when `Artifacts.Enabled`, the automatic detections, caching them in `<outputFolder>/<Name>_artifacts.json` when `CacheIntervals` is on. The cache fingerprint covers the artifact settings, the manual periods, the recording's file list and its sample count. `source` is `"cache"`, `"computed"` or, from `artifactIntervalsForStep(d, false)`, `"manual"`. `artifactIntervalsForStep(d, false)` skips the automatic ones, which is how `ApplyToSorting` / `ApplyToSpikes` are honoured. Without `report`, a detection reports as the `artifacts` step on dataset 1 of 1; the sorting and spikes steps pass one so a detection they trigger fills the first part of their own progress. The log line gives the share of the recording the intervals cover, with a warning past `EphysDataset.MaxSilencedFraction`, the share at which sorting refuses to run.

## Progress, logging and cancelling

Every step reports per dataset: `step` is a step name (never `export:<fmt>` or `behavior:pairing`; an artifact detection that sorting or spikes triggers reports as that step), `index` of `count` places the dataset in the step's selection, and `done` of `total` is how far that dataset is, so the step is `(index - 1 + done/total) / count` done. `run` also sends one event per step as it starts, with `dataset` `""`, `index` 0 and `message` `"starting"`, so a listener sees every step begin. The export formats share each dataset's part of the export step.

`progress(...)` builds the event struct, calls `ProgressFcn` and throws `EphysPipeline:Cancelled` once `cancel()` has been called. Throwing from your own `ProgressFcn` has the same effect.

After a cancel: the dataset in flight gets a `cancelled` row (its output was written atomically, so nothing half-done remains), the remaining datasets of that step get `cancelled` rows with the message `not run`, and later steps add no rows at all. `run` returns normally.

## Paths and outputs

```matlab
f = pipe.outputPathFor("signals", d);        % one path per output file
f = pipe.outputPathFor("export:chronux", d);
f = pipe.outputPathFor("export:epochs", d);   % <Name>_epochs.mat
o = pipe.outputsFor(d);                       % DatasetOutputs, incl. the config's step folders
ds = pipe.selected();                         % the selected datasets
pipe.reset();                                 % clear Results, LaunchedRuns and the cancel flag
```

`outputPathFor` understands `signals`, `signals:base`, `spikes`, `export:chronux`, `export:fieldtrip`, `export:epochs`, `sorting`, `artifacts` and `behavior`; an unknown key returns `""`.

## Parallel execution

With `Parallel.Enabled`, the `artifacts` step and spike detection inside `spikes` process their chunks on a **process pool**. The other steps are unaffected. Results are identical to a serial run, so the artifact cache is shared between modes and a spikes file differs only in the recorded `UseParallel` (and `MaxWorkers` when set).

The number of chunks in flight comes from free memory (about five copies of a chunk per worker for artifacts, six for spikes, with a reserve for the client), then the smaller of `MaxWorkers` and the pool size. Without a usable pool the step runs serially and warns `EphysDataset:<method>:SerialFallback`. The pipeline never deletes a pool.

## Error identifiers

| Identifier | Raised when |
| --- | --- |
| `EphysPipeline:NoRoot` | `Project.Root` does not exist |
| `EphysPipeline:ConfigInvalid` | `validate` found errors |
| `EphysPipeline:PlanInvalid` | the plan has blocking rows |
| `EphysPipeline:BadStep` | `run(Steps=…)` got an unknown step |
| `EphysPipeline:BadFormat` | `Export.Formats` holds a format `runExport` does not know |
| `EphysPipeline:KS4Settings` | the Kilosort4 settings could not be built |
| `EphysPipeline:Cancelled` | thrown from `progress` after `cancel()` |
| warning `EphysPipeline:UnknownDataset` | a selected key matches no dataset |

Tested by [`test_EphysPipeline.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_EphysPipeline.m).

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [pipeline/@EphysPipeline/EphysPipeline.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/EphysPipeline.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Config` | `EphysPipelineConfig` |  | assigning a new config re-applies it to the datasets |
| `Project` | `EphysProject` |  |  |
| `DatasetIdx` | `(1,:) double` = `double.empty(1,0)` |  | selected datasets (indices into Project.Datasets) |
| `ProgressFcn` | = `[]` |  |  |
| `LogFcn` | = `@(msg) fprintf('%s\n', msg)` |  |  |
| `LaunchFcn` | = `[]` |  |  |
| `QueueFcn` | = `[]` |  |  |
| `PriorRuns` | `struct` = `EphysPipeline.emptyRuns()` |  |  |
| `CancelRequested` | `(1,1) logical` = `false` | SetAccess=protected |  |
| `Results` | `table` = `EphysPipeline.emptyResults()` | SetAccess=protected |  |
| `LaunchedRuns` | `struct` = `EphysPipeline.emptyRuns()` | SetAccess=protected |  |
| `SortingWaiting` | `(1,1) double` = `0` | SetAccess=protected |  |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = EphysPipeline(cfg, opts)`](#ephyspipelineephyspipeline) | Run an EphysPipelineConfig over a project's datasets. |

#### Public methods

| Method | Description |
| --- | --- |
| [`addResult(obj, step, dataset, status, message, output, seconds)`](#ephyspipelineaddresult) | Append one row to Results. |
| [`[iv, source] = artifactIntervalsFor(obj, d, report)`](#ephyspipelineartifactintervalsfor) | Artifact intervals for D, from the cache when valid. |
| [`[iv, source] = artifactIntervalsForStep(obj, d, applyAuto, report)`](#ephyspipelineartifactintervalsforstep) | Manual + (optionally cached auto) intervals. |
| [`cancel(obj)`](#ephyspipelinecancel) | Stop at the next progress notification. |
| [`checkBehavior(obj, opts)`](#ephyspipelinecheckbehavior) | Associate Epsych2 session files (see matchEpsychSession). |
| [`checkProbes(obj, opts)`](#ephyspipelinecheckprobes) | Assign the default probe where missing; check channel counts. |
| [`log(obj, fmt, varargin)`](#ephyspipelinelog) | Send one line to LogFcn. |
| [`logParallel(obj, step)`](#ephyspipelinelogparallel) | One log line per step when the Parallel section is on. |
| [`f = outputPathFor(obj, step, d)`](#ephyspipelineoutputpathfor) | Where a step writes for dataset D. |
| [`o = outputsFor(obj, d, varargin)`](#ephyspipelineoutputsfor) | DatasetOutputs for dataset D, including the step folders. |
| [`P = pairTrialsFor(obj, d, k, n)`](#ephyspipelinepairtrialsfor) | Pair D's trials, record the result, report it. |
| [`T = plan(obj, opts)`](#ephyspipelineplan) | What a run would do, per step and dataset, without writing anything. |
| [`progress(obj, step, dataset, index, count, done, total, message)`](#ephyspipelineprogress) | Notify ProgressFcn; throws EphysPipeline:Cancelled after cancel(). |
| [`reset(obj)`](#ephyspipelinereset) | Clear Results, LaunchedRuns and the cancel flag. |
| [`R = run(obj, opts)`](#ephyspipelinerun) | Validate, plan, then execute the enabled steps in order. |
| [`runArtifacts(obj, opts)`](#ephyspipelinerunartifacts) | Compute (and cache) the artifact intervals of each dataset. |
| [`runExport(obj, opts)`](#ephyspipelinerunexport) | Analysis-toolbox and epoch files per dataset, one per format |
| [`runSignals(obj, opts)`](#ephyspipelinerunsignals) | Derived LFP / MUA / SPIKE / AUX .mat for each selected dataset (toMat). |
| [`runSorting(obj, opts)`](#ephyspipelinerunsorting) | Kilosort4 for each selected dataset. |
| [`runSpikeDetection(obj, opts)`](#ephyspipelinerunspikedetection) | Detected and/or sorted spikes .mat per dataset (spikesToMat). |
| [`selectDatasets(obj)`](#ephyspipelineselectdatasets) | DatasetIdx from Project.Selection / Project.Datasets. |
| [`ds = selected(obj, idx)`](#ephyspipelineselected) | The selected datasets (or the given indices). |
| [`updateResult(obj, step, dataset, output, status, message, addSeconds)`](#ephyspipelineupdateresult) | Restate the Results row of STEP x DATASET x OUTPUT. |

#### Static methods

| Method | Description |
| --- | --- |
| [`applyConfigToDatasets(cfg, P)`](#ephyspipelineapplyconfigtodatasets) | Push the config's shared settings onto every dataset. |
| [`T = emptyResults()`](#ephyspipelineemptyresults) |  |
| [`s = emptyRuns()`](#ephyspipelineemptyruns) | 0x0 struct array in the shape of LaunchedRuns. |
| [`T = restateResult(T, step, dataset, output, status, message, addSeconds)`](#ephyspipelinerestateresult) | A Results table with one row restated. |
| [`run = sortRun(name, res)`](#ephyspipelinesortrun) | The LaunchedRuns element for a run launchSorting started. |

#### Method details

##### EphysPipeline.EphysPipeline

```matlab
obj = EphysPipeline(cfg, opts)
```

Run an EphysPipelineConfig over a project's datasets.

Source: [pipeline/@EphysPipeline/EphysPipeline.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/EphysPipeline.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `cfg` | `(1,1) EphysPipelineConfig` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Project` |  | `[]` |  |
| `Refresh` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  The one runner shared by the GUI, generated scripts and the command
  line. It owns no settings of its own: everything comes from the config,
  per-dataset state (probe, exclusions, manual artifacts, sorting and
  behavior associations) from each dataset's manifest.

    cfg  = EphysPipelineConfig.load("my_pipeline.json");
    pipe = EphysPipeline(cfg);           % scans cfg.Project.Root
    disp(pipe.plan())                    % what would run, writes nothing
    R = pipe.run();                      % every enabled step, in order
    R = pipe.run(Steps=["signals" "export"]);

  Steps, in execution order (EphysPipelineConfig.StepNames):
    probe      checkProbes        assign the default probe, check channel counts
    behavior   checkBehavior      associate Epsych2 sessions (matchEpsychSession),
                                  pair trials with the trial line (pairTrials)
    artifacts  runArtifacts       compute + cache artifact intervals
    sorting    runSorting         SpikeInterface + Kilosort4 (runSpikeInterface)
    signals    runSignals         derived LFP/MUA/SPIKE/AUX .mat (toMat)
    spikes     runSpikeDetection  detected and/or sorted spikes .mat (spikesToMat)
    export     runExport          analysis-toolbox / epoch files (Export.Formats)
  Each step method can be called directly (it then runs even if the
  step is disabled in the config).

  Progress and cancellation
    ProgressFcn(evt) receives struct(step, dataset, index, count, done,
    total, message): STEP is one of the step names above (artifact
    detection that Sorting or Spikes needs reports as that step), INDEX
    of COUNT places the dataset in the step's selection and DONE of
    TOTAL is how far that dataset is, so the step is
    (INDEX - 1 + DONE/TOTAL) / COUNT done. run() also sends one event
    with dataset "" and INDEX 0 as each step starts.
    cancel() (e.g. from a GUI button) makes the next
    progress notification throw EphysPipeline:Cancelled; the current
    dataset is marked "cancelled" (its output, written atomically, is
    never left half-done) and the run stops. LogFcn(msg) receives one
    line per event (default: fprintf).

  Results is a table (Step, Dataset, Status, Message, Output, Seconds),
  one row per step x dataset. LaunchedRuns lists background Kilosort4
  runs (same shape the app's KSRuns monitor consumes).

  Background Kilosort4 runs
    At most Sorting.MaxConcurrent run at once: runSorting waits for a
    free slot before each launch and returns once the last dataset has
    started. LaunchFcn(run) receives each run (a LaunchedRuns element)
    as it starts, so a monitor can follow it while the rest wait.
    SortingWaiting is how many datasets the step has still to start.
    PriorRuns lists runs started elsewhere (e.g. by an earlier run the
    app still monitors), in LaunchedRuns' shape; while they are going
    they take slots too. Sorting.Devices shares GPUs out: each run
    gets the one the fewest running runs use (sortingSlot).
    With QueueFcn set, runSorting starts nothing itself: it writes
    each dataset's run files and passes the prepared run to
    QueueFcn(d, res), whose owner starts it later with
    d.launchSorting(res, Wait=false, Device=...). The step then
    returns without waiting for a slot. updateResult restates a row
    once such a run starts or ends.

  See also EphysPipelineConfig, EphysPipelineScript, EphysProject, EphysDataset.

Constructor:
  Build the project for a config (or use a given one).
```

</details>

##### EphysPipeline.addResult

```matlab
addResult(obj, step, dataset, status, message, output, seconds)
```

Append one row to Results.

##### EphysPipeline.applyConfigToDatasets

```matlab
applyConfigToDatasets(cfg, P)
```

Push the config's shared settings onto every dataset.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `cfg` | `(1,1) EphysPipelineConfig` | *(required)* |  |
| `P` | `(1,1) EphysProject` | *(required)* |  |

<details><summary>Help text</summary>

```text
  Sets PythonExe, CondaEnv, SIConfig, ArtifactConfig, TrialConfig,
  ReaderOptions (Acquisition), OutputDir (<OutputRoot>/<Name> when
  an output root is set), and the NamePattern and DatasetKey that
  label sorted units. A changed Acquisition section changes which
  folders are recordings (Open Ephys modes): rescan the project
  (EphysProject.discover) for that. Never touches
  the per-dataset manifest state: ProbeFile, ExcludeChannels,
  ManualArtifacts, SortingDir, BehaviorFile.
```

</details>

##### EphysPipeline.artifactIntervalsFor

```matlab
[iv, source] = artifactIntervalsFor(obj, d, report)
```

Artifact intervals for D, from the cache when valid.

<details><summary>Help text</summary>

```text
  The cache (<outputFolder>/<Name>_artifacts.json) is keyed by a
  fingerprint of the artifact config, the manual periods and the
  recording files, so a change to any of them recomputes.
  SOURCE is "cache", "computed" or the manual-only note.
  REPORT(done, total, message) hears how far a detection is, so
  the step that needs the intervals can report it as its own
  progress; by default it goes out as the artifacts step on
  dataset 1 of 1.
```

</details>

##### EphysPipeline.artifactIntervalsForStep

```matlab
[iv, source] = artifactIntervalsForStep(obj, d, applyAuto, report)
```

Manual + (optionally cached auto) intervals.

<details><summary>Help text</summary>

```text
  REPORT and SOURCE as in artifactIntervalsFor; SOURCE is
  "manual" when the automatic detections do not apply.
```

</details>

##### EphysPipeline.cancel

```matlab
cancel(obj)
```

Stop at the next progress notification.

##### EphysPipeline.checkBehavior

```matlab
checkBehavior(obj, opts)
```

Associate Epsych2 session files (see matchEpsychSession).

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Datasets` | `(1,:) double` | `[]` |  |

<details><summary>Help text</summary>

```text
  With Behavior.WriteFile, every dataset that has a session
  afterwards (matched now or kept) also gets
  <outputFolder>/<Name>_behavior.mat (behaviorToMat), rewritten
  each run: the one file that carries the behavior data.
  With Behavior.PairTrials the trials are first paired, in
  order, with the TrialLine intervals (EphysDataset.pairTrials;
  the digital events are read once and cached). A reviewed
  pairing recorded in the manifest (its cuts) is reused while it
  still matches. With Behavior.AutoApprove, a pairing whose
  trial and interval counts match without cuts is approved
  ("auto-approved"; EphysDataset.autoApproveTrialPairing).
  Anything else is recorded as "unreviewed" and reported as
  "needs review", or "count mismatch" when the numbers of
  trials and intervals differ (a "behavior:pairing" result row,
  and a WARNING log line; resolve it on the app's Trials tab).
  The pairing columns are written into the behavior file either
  way.
```

</details>

##### EphysPipeline.checkProbes

```matlab
checkProbes(obj, opts)
```

Assign the default probe where missing; check channel counts.

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Datasets` | `(1,:) double` | `[]` |  |

##### EphysPipeline.emptyResults

```matlab
T = emptyResults()
```

##### EphysPipeline.emptyRuns

```matlab
s = emptyRuns()
```

0x0 struct array in the shape of LaunchedRuns.

<details><summary>Help text</summary>

```text
  Name, statusFile, resultsDir, logFile (ks4_run.log), logPos
  (bytes of the log already shown), done, device (torch device,
  "" = Kilosort4's choice) and started (datetime).
```

</details>

##### EphysPipeline.log

```matlab
log(obj, fmt, varargin)
```

Send one line to LogFcn.

##### EphysPipeline.logParallel

```matlab
logParallel(obj, step)
```

One log line per step when the Parallel section is on.

##### EphysPipeline.outputPathFor

```matlab
f = outputPathFor(obj, step, d)
```

Where a step writes for dataset D.

<details><summary>Help text</summary>

```text
  Blank OutputDir settings mean the dataset's output folder
  (<OutputRoot>/<Name>, or the recording folder without an
  output root). "signals" gives one file per ticked signal type
  when Signals.SeparateFiles (see EphysDataset.signalFiles);
  "signals:base" is the name those are derived from.
```

</details>

##### EphysPipeline.outputsFor

```matlab
o = outputsFor(obj, d, varargin)
```

DatasetOutputs for dataset D, including the step folders.

<details><summary>Help text</summary>

```text
  OUT = pipe.outputsFor(d) is d.outputs() with the configured
  Signals / Spikes / Export OutputDir folders added to SearchDirs,
  so files written elsewhere by this config are found too. D is an
  EphysDataset or an index into Project.Datasets; further
  Name=Value options go to DatasetOutputs.

  See also DatasetOutputs, EphysDataset.outputs.
```

</details>

##### EphysPipeline.pairTrialsFor

```matlab
P = pairTrialsFor(obj, d, k, n)
```

Pair D's trials, record the result, report it.

<details><summary>Help text</summary>

```text
  A new result is recorded as unreviewed, or approved when
  Behavior.AutoApprove is on and its counts match. Returns the
  pairTrials struct, or [] when pairing failed.
```

</details>

##### EphysPipeline.plan

```matlab
T = plan(obj, opts)
```

What a run would do, per step and dataset, without writing anything.

Source: [pipeline/@EphysPipeline/plan.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/plan.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Steps` | `(1,:) string` | `string.empty(1,0)` |  |

<details><summary>Help text</summary>

```text
  T = pipe.plan() returns a table (Step, Dataset, Key, Output, Status, Note)
  for every enabled step (or Steps=...) and selected dataset:
    ready                        will run
    exists: skip / overwrite     the output file exists (Overwrite decides)
    exists: skip (SkipExisting)  sorted output exists and Sorting.SkipExisting
    no recording files           the folder holds no readable recording
    no probe / probe-channel mismatch
    no sorting output            a step needs sorted units this dataset lacks
    no extract file              export needs the Signals output
    duplicate output             two selected datasets would write one file
    error: unit identity         a step reads sorted units but the dataset
                                 name does not give the subject and
                                 recording start (Project.NamePattern)
    error: unit label collision  another sorted or selected dataset has the
                                 same subject and recording start minute,
                                 so their unit labels would be the same
    error: ...                   a setting cannot apply to this dataset
                                 (e.g. LFP_Fs above the recording rate)
  Rows whose Status starts with "duplicate" or "error" stop run().

  See also EphysPipeline.run, EphysPipelineConfig.validate.
```

</details>

##### EphysPipeline.progress

```matlab
progress(obj, step, dataset, index, count, done, total, message)
```

Notify ProgressFcn; throws EphysPipeline:Cancelled after cancel().

##### EphysPipeline.reset

```matlab
reset(obj)
```

Clear Results, LaunchedRuns and the cancel flag.

##### EphysPipeline.restateResult

```matlab
T = restateResult(T, step, dataset, output, status, message, addSeconds)
```

A Results table with one row restated.

<details><summary>Help text</summary>

```text
  T = EphysPipeline.restateResult(T, STEP, DATASET, OUTPUT,
  STATUS, MESSAGE, ADDSECONDS): the last row of T with that
  Step, Dataset and Output takes STATUS and MESSAGE, and
  ADDSECONDS is added to its Seconds. T is unchanged without
  such a row. See updateResult.
```

</details>

##### EphysPipeline.run

```matlab
R = run(obj, opts)
```

Validate, plan, then execute the enabled steps in order.

Source: [pipeline/@EphysPipeline/run.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/run.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Steps` | `(1,:) string` | `string.empty(1,0)` |  |
| `DryRun` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  R = pipe.run() returns the Results table. Errors in the config
  (validate) or in the plan (duplicate outputs, per-dataset "error:" rows)
  stop before anything is written (EphysPipeline:ConfigInvalid /
  EphysPipeline:PlanInvalid). Per-dataset failures inside a step are
  recorded as "error" rows and the run continues; cancel() stops the run at
  the next progress notification and returns what was done. Each step
  starts with one progress event of its own (dataset "", index 0,
  message "starting"), so a listener sees every step begin, including
  the ones that report nothing else.

  Options
    Steps    subset of EphysPipelineConfig.StepNames to run, in the
             canonical order ([] = the enabled steps)
    DryRun   true: Sorting writes its config / script only; the other
             steps are logged as "dry run" and write nothing

  See also EphysPipeline.plan, EphysPipelineConfig.validate.
```

</details>

##### EphysPipeline.runArtifacts

```matlab
runArtifacts(obj, opts)
```

Compute (and cache) the artifact intervals of each dataset.

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Datasets` | `(1,:) double` | `[]` |  |

##### EphysPipeline.runExport

```matlab
runExport(obj, opts)
```

Analysis-toolbox and epoch files per dataset, one per format

Source: [pipeline/@EphysPipeline/runExport.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/runExport.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Datasets` | `(1,:) double` | `[]` |  |
| `DryRun` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  (export<Format>).
  The continuous signals come from the Signals step's extract file(s), the
  sorted units from the sorting association, detected spikes from the
  Spikes step's file (Export.IncludeDetected), events as configured. The
  "epochs" format organizes the same data by event, one epoch per digital
  pulse or paired trial (Export.Epoch* settings); the behavior columns of a
  paired session ride along with its trials table. Behavior data is not
  exported here (see the behavior step). One row per
  format and dataset (step "export:<format>"); progress goes out as the
  "export" step, the formats sharing each dataset's part of it.

  Options: Datasets (indices), DryRun (log only).
```

</details>

##### EphysPipeline.runSignals

```matlab
runSignals(obj, opts)
```

Derived LFP / MUA / SPIKE / AUX .mat for each selected dataset (toMat).

Source: [pipeline/@EphysPipeline/runSignals.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/runSignals.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Datasets` | `(1,:) double` | `[]` |  |
| `DryRun` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  The options come from EphysPipelineConfig.signalOptions (with the
  dataset's manifest exclusions applied per Signals.ExcludeHandling).
  Behavior data is written by the behavior step, not here. Output:
  <Signals.OutputDir or output folder>/
  <Name><Suffix>.mat, or <Name><Suffix>_<TYPE>.mat per signal type when
  Signals.SeparateFiles, skipped when any exists unless Signals.Overwrite.
  One result row per output file.

  Options: Datasets (indices), DryRun (log only).
```

</details>

##### EphysPipeline.runSorting

```matlab
runSorting(obj, opts)
```

Kilosort4 for each selected dataset.

Source: [pipeline/@EphysPipeline/runSorting.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/runSorting.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Datasets` | `(1,:) double` | `[]` |  |
| `DryRun` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  Sorting.Engine picks the route:
    "spikeinterface"  EphysDataset.runSpikeInterface: SpikeInterface loads
                      the recording, applies its preprocessing (already
                      pushed onto each dataset) and runs Kilosort4.
    "kilosort"        EphysDataset.runKilosort: the recording is written to
                      a .bin and Kilosort4 runs natively on it.
  Both get the config's typed Kilosort4 settings
  (EphysPipelineConfig.ks4Settings) and the artifact intervals (manual
  periods always; the cached automatic detection when
  Artifacts.ApplyToSorting), silenced by SpikeInterface or blanked in the
  .bin. The manifest is rewritten after each launch / completion.

  Each dataset's run files (and the .bin for the native engine) are
  written first (Launch=false), then the run starts
  (EphysDataset.launchSorting):
    blocking    (Sorting.Execution) at once; the step waits for each run
                to finish, so they go one at a time.
    background  at most Sorting.MaxConcurrent at a time: the launch waits
                for a free slot. A slot frees when a run finishes, fails
                or its process exits (EphysDataset.sortRunState). Runs in
                PriorRuns take slots too. The step returns once the last
                dataset has started. Each launch is appended to
                LaunchedRuns and passed to LaunchFcn. SortingWaiting
                counts the datasets still to start.
    queued      background with QueueFcn set: nothing starts here. Each
                prepared run goes to QueueFcn(d, res) and its row says
                "queued"; the owner of QueueFcn starts it with
                d.launchSorting(res, Wait=false, Device=...) when a slot
                frees. The step returns once the last dataset's files are
                written.
  Sorting.Devices shares torch devices out: a background run gets the one
  the fewest running runs use (sortingSlot), a blocking run the first.

  Options: Datasets (indices), DryRun (write si_config.json + the driver
  only).
```

</details>

##### EphysPipeline.runSpikeDetection

```matlab
runSpikeDetection(obj, opts)
```

Detected and/or sorted spikes .mat per dataset (spikesToMat).

Source: [pipeline/@EphysPipeline/runSpikeDetection.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/runSpikeDetection.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Datasets` | `(1,:) double` | `[]` |  |
| `DryRun` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  Detection options come from EphysPipelineConfig.detectOptions, the
  channels from Spikes.Channels (all / manifest exclusions removed / list),
  artifact rejection from the manual periods plus the cached automatic
  detection when Artifacts.ApplyToSpikes. Sorted units are read through
  the dataset's sorting association. Output: <Spikes.OutputDir or output
  folder>/<Name><Suffix>.mat.

  Options: Datasets (indices), DryRun (log only).
```

</details>

##### EphysPipeline.selectDatasets

```matlab
selectDatasets(obj)
```

DatasetIdx from Project.Selection / Project.Datasets.

##### EphysPipeline.selected

```matlab
ds = selected(obj, idx)
```

The selected datasets (or the given indices).

##### EphysPipeline.sortRun

```matlab
run = sortRun(name, res)
```

The LaunchedRuns element for a run launchSorting started.

<details><summary>Help text</summary>

```text
  RUN = EphysPipeline.sortRun(NAME, RES): NAME is the dataset's,
  RES what EphysDataset.launchSorting returned.
```

</details>

##### EphysPipeline.updateResult

```matlab
updateResult(obj, step, dataset, output, status, message, addSeconds)
```

Restate the Results row of STEP x DATASET x OUTPUT.

<details><summary>Help text</summary>

```text
  For work that ends after its step has returned, such as a
  background Kilosort4 run: the last matching row takes STATUS
  and MESSAGE, and ADDSECONDS (default 0) is added to its
  Seconds. Without a matching row nothing changes. See
  restateResult.
```

</details>
