`EphysPipeline` runs an [`EphysPipelineConfig`](API-EphysPipelineConfig) over an [`EphysProject`](API-EphysProject). It is a handle class and owns no settings of its own: everything comes from the config, and per-recording state comes from each dataset's manifest. The GUI, generated scripts and your scripts all run through it.

Task-oriented coverage is on [Running pipelines from scripts](Running-Pipelines-from-Scripts).

**Source:** [`pipeline/@EphysPipeline/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline/%40EphysPipeline)

<!-- toc -->
**Contents**

- [Construction](#construction)
- [Properties](#properties)
- [plan](#plan)
- [run](#run)
  - [Provenance, run records and the saved script](#provenance-run-records-and-the-saved-script)
  - [Step methods](#step-methods)
  - [Background Kilosort4 runs](#background-kilosort4-runs)
  - [Artifact intervals and the cache](#artifact-intervals-and-the-cache)
- [Progress, logging and canceling](#progress-logging-and-canceling)
- [Paths and outputs](#paths-and-outputs)
- [Parallel execution](#parallel-execution)
- [Error identifiers](#error-identifiers)
- [Reference](#reference)

<!-- /toc -->

## Construction

```matlab
pipe = EphysPipeline(cfg)                             % EphysProject(cfg.Project.Root, ...) + refresh() of the selected datasets
pipe = EphysPipeline(cfg, Project=P)                  % reuse a project (what the GUI does)
pipe = EphysPipeline(cfg, Project=P, Refresh=false)   % ... without refreshing it
```

Construction (and assigning a new `Config`) does two things:

1. `EphysPipeline.applyConfigToDatasets(cfg, P)` pushes shared settings onto the project (`PythonExe`, `CondaEnv`, `OutputRoot`, `NamePattern`, `ReaderOptions`) and every dataset: `PythonExe`, `CondaEnv`, `ArtifactConfig` (the `Artifacts` and `Reference` sections, `EphysPipelineConfig.artifactConfig(A, R)`), `ArtifactHandling` (how each step treats the artifact periods, for the manifest), `TrialConfig`, `ReaderOptions` (the `Acquisition` section), `NamePattern`, `DatasetKey`, and `OutputDir` (`<OutputRoot>/<Name>`, or `""` — outputs next to the recording — without an output root). It never touches per-recording manifest state: `ProbeFile`, `ExcludeChannels`, `ManualArtifacts`, `SortingDir`, `BehaviorFile` (nor `Scale`, `Dtype` or `Manifest`). It does not rescan either: a changed `Acquisition` section can change which folders are recordings, so call `EphysProject.discover` (or build a new pipeline) after changing it.
2. `selectDatasets()` fills `DatasetIdx` from `Project.Selection` / `Project.Datasets`. A key that matches no dataset warns `EphysPipeline:UnknownDataset`.

Only the selected datasets are then refreshed (`EphysProject.refresh(Datasets=DatasetIdx)`: headers and manifests); `Refresh=false` skips that. Without `Project=`, the project is built with the config's `OutputRoot`, `PythonExe`, `CondaEnv`, `NamePattern`, `Recursive` (`Project.Recursive`) and `ReaderOptions` (the `Acquisition` section). A root that does not exist raises `EphysPipeline:NoRoot`.

## Properties

| Property | Meaning |
| --- | --- |
| `Config`, `Project` | the config and the project it runs on |
| `DatasetIdx` | indices of the selected datasets (all when `Selection = "all"`) |
| `ProgressFcn` | called with an event struct: `step`, `dataset`, `index`, `count`, `done`, `total`, `message` (see [Progress, logging and canceling](#progress-logging-and-canceling)) |
| `LogFcn` | one line per event; default `fprintf`. Set to `[]` to silence |
| `LaunchFcn`, `QueueFcn`, `PriorRuns` | hooks for background Kilosort4 runs (see [Background Kilosort4 runs](#background-kilosort4-runs)) |
| `CancelRequested` | set by `cancel()` |
| `Results` | table `Step`, `Dataset`, `Status`, `Message`, `Output`, `Seconds`; accumulates until `reset()` |
| `LaunchedRuns` | background Kilosort4 runs: `Name`, `statusFile`, `resultsDir` (the run's `kilosort4` folder, which identifies the dataset), `logFile`, `logPos`, `done`, `device`, `started` (`NaT` while queued), `queued` — the shape the GUI's monitor consumes (`EphysPipeline.emptyRuns()`) |
| `SortingWaiting` | how many datasets the sorting step has still to start (or, with `QueueFcn`, to hand over) |
| `Provenance` | what this pipeline's outputs record (`provenance()`); `[]` until made and after the config changes |
| `RunRecordFile`, `ScriptFile` | the run record and the pipeline script the last `run()` wrote (`""` when none) |
| `Transfer`, `TransferFcn`, `TransferWait` | the [`OutputTransfer`](API-OutputTransfer) copying the last `run()`'s outputs elsewhere (`[]` when `Transfer.Enabled` is off, for a dry run, and until the run has an output to copy); `TransferFcn(X)` is called with it as it is made, so a caller can follow it; `TransferWait` (default `true`) makes `run()` wait for the copies at the end |

Constants: `ScriptMarker` (`"Saved by EphysPipeline"`, the header line that marks a saved script) and `ArtifactsSchema` (`"ephys-artifacts/3"`, the artifact cache's schema).

## plan

`T = pipe.plan()` or `pipe.plan(Steps=...)` returns `Step`, `Dataset`, `Key`, `Output`, `Status`, `Note` and writes nothing. Statuses are listed on the [Run tab](Run-and-Flow-Tabs#the-plan) page. Two families block a run: anything starting with `error` and `duplicate output`. `T = pipe.checkRun(Steps=)` makes the checks `run()` makes before any step — it validates (`EphysPipeline:ConfigInvalid` on errors; the warnings are logged), plans, and raises `EphysPipeline:PlanInvalid` on blocking rows — and returns the plan; a script that calls the step methods one by one calls it first.

Notes worth knowing:

- **signals** produces one row per output file; **export** produces one `export:nwb` row per dataset; **analysis** produces one row per enabled figure of each dataset (`analysis:<figure id>`) and one per report (`analysis:report`).
- The probe row's note says whether a probe rule or the default probe applies, and whether it will be saved to the manifest. The behavior note says when matching counts will be approved (`Behavior.AutoApprove`); with `Behavior.Search` off a dataset without a session is `no session`.
- A sorting row is `skip: Kilosort4 queued` / `skip: Kilosort4 running` while a run for that dataset is in `PriorRuns` or `LaunchedRuns`.
- `no extract file` is only reported when the Signals step is not part of the same run.
- Rows that would read sorted units are checked for unit-label problems: `error: unit identity` (the dataset name does not match `Project.NamePattern`), `error: unit label collision` (another selected or already-sorted dataset shares a subject and start minute) and `error: sorting folder missing` (the hand-picked `SortingDir` is not there).

## run

```matlab
R = pipe.run();                                 % every enabled step, in order
R = pipe.run(Steps=["signals" "spikes"]);       % these steps, even if disabled in the config
R = pipe.run(DryRun=true);
```

`run` makes `checkRun`'s checks, then dispatches each step. An unknown step name raises `EphysPipeline:BadStep`.

`run` sends one progress event as each step starts (see below). With `DryRun=true` every step runs with `DryRun`: nothing is written (no manifest, cache, behavior or output file, no run record or script), no artifact detection streams the recording, and each step records `dry run` rows saying what it would do. The sorting step writes only its `settings.json` and `run_ks4.py`, into `kilosort4\dryrun`; `Sorting.DryRun` does the same for that step alone.

Errors on one dataset are recorded as an `error` row and the run continues with the next dataset. An error that escapes a step stops the run: the run record says `failed`, and the error is rethrown.

### Provenance, run records and the saved script

Every file a run writes records the code version, MATLAB, host, user, the config and the run's id: `pipe.provenance()` (`ephysProvenance`), passed to each writer as `Provenance=` and stored in the file's `conversion` / `export` struct or JSON. When the run ends — finished, canceled or failed; not a dry run — `pipe.writeRunRecord(...)` writes `<OutputRoot or Root>/pipeline_runs/<runId>_<name>.json` (schema `ephys-pipeline-run/1`: the outcome, the steps, the datasets, the background runs, the script, the provenance, the config and every `Results` row) and `RunRecordFile` names it. A record that cannot be written warns `EphysPipeline:RunRecord`. A step method called on its own records the config but no run id, and writes no record. See [Run records](File-Formats#run-records).

With `Project.SaveScript` on (the default), `run` first calls `pipe.writeScript(steps)`, which saves the config's standalone script ([`EphysPipelineScript.standalone`](API-EphysPipelineScript), every setting written out) as `<Root>/pipeline_<name>.m` (`EphysPipeline.scriptFileFor(root, name)`). Its header names the run and, when the run ran only some steps, which. Each run replaces the script the previous run saved (`EphysPipeline.isSavedScript` finds the `ScriptMarker` line); a file of that name no run saved is left alone with the warning `EphysPipeline:ScriptExists`, and a script that cannot be written warns `EphysPipeline:Script`. `ScriptFile` names the file.

### Step methods

Each step is a method, and can be called directly even when the step is disabled. All take `Datasets=` (a subset of the selected indices) and `DryRun=`.

| Method | Step | Calls | Result rows |
| --- | --- | --- | --- |
| `checkProbes` | `probe` | `probeFor(d)` per dataset: its own probe, else (with `Probe.AutoAssign`) the first matching probe rule, assigned and saved to the manifest, else `Probe.DefaultProbeFile`, used and saved only with `WriteDefaultToManifest`; then checks the channel count (`EphysPipeline.probeStatus`) | `ok`, `no probe`, `probe file missing`, `probe-channel mismatch` |
| `checkBehavior` | `behavior` | `findEpsychSessions` + `matchEpsychSession` (not with `Behavior.Search` off: only the sessions already associated); then `pairTrialsFor` when `Behavior.PairTrials` (with `Behavior.AutoApprove`, `d.autoApproveTrialPairing` approves a pairing whose counts match without cuts); then `behaviorToMat` when `Behavior.WriteFile`. A TDT block without a session whose `TrialLine` is one of its epoc stores is paired and written from its epocs | `associated`, `matched (prefix)`, `matched (time)`, `ambiguous`, `unmatched`, `no session`, `behavior file missing`; plus `behavior:pairing` (`approved`, `auto-approved`, `needs review`, `count mismatch`, `no trial line`, `error`) and `behavior:file` |
| `runArtifacts` | `artifacts` | `artifactIntervalsFor` per dataset, with the cache | `done`, `dry run`, `canceled`, `error` |
| `runSorting` | `sorting` | `d.runKilosort(ProbeFile=probeFor(d), ExtraSettings=ks4Settings, ArtifactIntervals=…, DryRun=…, Launch=false)` (writes the `.bin` with the artifact periods erased, and the run files), then `d.launchSorting(res, Wait=, Device=)` and `writeManifest` | `done`, `launched`, `queued`, `skipped`, `dry run`, `canceled`, `error` |
| `runSignals` | `signals` | `d.toMat(...)` with the configured exclude handling, the common reference on the signals of `Signals.<TYPE>_Reference`, and (with `Signals.BlankArtifacts`) the artifact periods erased first | one row per file |
| `runSpikeDetection` | `spikes` | `d.spikesToMat(...)`: threshold detection only, with the artifact periods rejected or erased (`Spikes.ArtifactMode`) | `done`, `skipped`, `dry run`, `canceled`, `error` |
| `runExport` | `export` | `d.exportNWB`, the Export step's one format (`Export.Formats = "nwb"`), with the dataset's inputs read once; the units carry their quality metrics with `Export.UnitQuality` | an `export:nwb` row per dataset, its message nwbinspector's findings |
| `runAnalysis` | `analysis` | loads `Analysis.ConfigFile` and runs it with an [`EphysAnalysisRunner`](API-EphysAnalysisRunner) over the selected datasets: figure files with `Analysis.Figures`, a report with `Analysis.Report` | `analysis:<figure id>` rows (`done`, `skipped` with the reason, `error`, `canceled`) and `analysis:report` rows |

`pipe.updateResult(step, dataset, output, status, message, addSeconds)` restates a row once work that outlives its step (a background Kilosort4 run) ends; the static `EphysPipeline.restateResult(T, ...)` does the same to any results table.

`pipe.transferOutputs()` copies or moves the outputs the `Results` rows name to `Transfer.Destination` through an [`OutputTransfer`](API-OutputTransfer). It is not a step: `run()` calls it when `Transfer.Enabled` is on (a dry run never does), and a script that calls the step methods one by one calls it last.

### Background Kilosort4 runs

With `Sorting.Execution = "background"`, at most `Sorting.MaxConcurrent` runs go at once: `runSorting` writes each dataset's run files first, waits for a free slot, starts the run, appends it to `LaunchedRuns` and passes it to `LaunchFcn(run)`, and returns once the last dataset has started. `PriorRuns` lists runs started elsewhere (in `LaunchedRuns`' shape): while they are going they take slots, and a dataset with a run there or in `LaunchedRuns` that is queued or still going is skipped (`pipe.activeRun(d)`), so its `.bin` is never rewritten under a running sort. `Sorting.Devices` shares GPUs out: each run gets the device the fewest running runs use. With `QueueFcn` set, nothing starts in the step: each prepared run goes to `QueueFcn(d, res)` with the row `queued`, and its owner starts it later with `d.launchSorting(res, Wait=false, Device=...)`. `EphysPipeline.sortRun(name, res)` builds a `LaunchedRuns` element (`Queued=true` for one waiting in a queue). The app's side is on [Queued Kilosort4 runs](Run-and-Flow-Tabs#queued-sorting-runs).

### Artifact intervals and the cache

```matlab
[iv, source] = pipe.artifactIntervalsFor(d);                  % cached automatic + manual
[iv, source] = pipe.artifactIntervalsFor(d, report);          % report(done, total, msg) hears a detection
[iv, source] = pipe.artifactIntervalsForStep(d, applyAuto, report); % what a step actually erases
[ok, match, iv] = EphysPipeline.cachedDetection(cfg, d);      % does the cache hold what cfg detects? (reads no recording)
```

`artifactIntervalsFor` returns the manual periods plus, when `Artifacts.Enabled`, the automatic detection, with the bounds moved by hand on the Artifacts tab (`d.ArtifactAdjustments`) applied on every call. The automatic detection alone is cached in `<outputFolder>/<Name>_artifacts.json` (`EphysPipeline.artifactsFile(d)`) when `CacheIntervals` is on, and kept for the rest of the run either way. Its fingerprint, `EphysPipeline.artifactFingerprint(acfg, d)` of the dataset `ArtifactConfig` a config detects with (`EphysPipeline.detectionConfig(cfg)`), covers the cache schema, the detector settings (not the fill), the channels the common reference is taken over (settled first by `EphysDataset.prepareReference`), `ExcludeChannels`, the recording's file list and its sample count. `source` is `"computed"`, `"cache"`, `"reused"` (detected earlier in this run), the manual-only note when detection is off, or, from `artifactIntervalsForStep(d, false)`, `"manual"`. `artifactIntervalsForStep(d, false)` skips the automatic ones, which is how `ApplyToSorting` / `ApplyToSpikes` / `ApplyToSignals` are honoured. `cachedDetection` writes, detects and changes nothing; `ok` is false when the answer needs the recording (detection off, a common reference whose left-out channels are not settled yet, or an unknown sample count). Without `report`, a detection reports as the `artifacts` step on dataset 1 of 1; the sorting, signals and spikes steps pass one so a detection they trigger fills the first part of their own progress. The log line gives the share of the recording the intervals cover, with a warning past `EphysDataset.MaxSilencedFraction`, the share at which sorting refuses to run. `reset()` forgets the run's detections.

## Progress, logging and canceling

Every step reports per dataset: `step` is a step name (never `export:<fmt>` or `behavior:pairing`; an artifact detection that sorting, signals or spikes triggers reports as that step), `index` of `count` places the dataset in the step's selection, and `done` of `total` is how far that dataset is, so the step is `(index - 1 + done/total) / count` done. `run` also sends one event per step as it starts, with `dataset` `""`, `index` 0 and `message` `"starting"`, so a listener sees every step begin.

`progress(...)` builds the event struct, calls `ProgressFcn` and throws `EphysPipeline:Canceled` once `cancel()` has been called. Throwing from your own `ProgressFcn` has the same effect.

After a cancel: the dataset in flight gets a `canceled` row (its output was written atomically, so nothing half-done remains), the remaining datasets of that step get `canceled` rows with the message `not run`, and later steps add no rows at all. A background Kilosort4 run already launched or queued carries on and keeps its row. `run` returns normally.

## Paths and outputs

```matlab
f = pipe.outputPathFor("signals", d);        % one path per output file
f = pipe.outputPathFor("export:nwb", d);        % <Name>.nwb
f = pipe.exportExtractFiles(d);               % the extract files the Export step reads
o = pipe.outputsFor(d);                       % DatasetOutputs, incl. the config's step folders
[f, src] = pipe.probeFor(d);                  % the probe in effect, and "own" | "rule" | "default" | ""
ds = pipe.selected();                         % the selected datasets
pipe.reset();                                 % clear Results, LaunchedRuns, the run's detections and the cancel flag
```

`outputPathFor` understands `signals`, `signals:base`, `spikes`, `export:nwb` (`<Name>.nwb`), `sorting` (the dataset's `kilosort4` folder), `artifacts` and `behavior`; an unknown key returns `""`.

`probeFor` is the probe a dataset is sorted with, whose geometry also places its bad channels in the signals step and the NWB electrodes: its own `ProbeFile`, else with `Probe.AutoAssign` the first matching probe rule, else `Probe.DefaultProbeFile`, read at each call. The statics behind it: `[probe, k] = EphysPipeline.probeRule(d, subjects, probes)` (the first rule whose subject pattern, `*` and `?`, matches the `SubjectID` of the dataset's name), `T = EphysPipeline.assignProbeRules(datasets, subjects, probes, Overwrite=, DryRun=)` (assign and save the rules' probes to datasets without one) and `[st, note] = EphysPipeline.probeStatus(probe, d)`.

## Parallel execution

With `Parallel.Enabled`, the `artifacts` step and spike detection inside `spikes` process their chunks on a **process pool**. The other steps are unaffected. Results are identical to a serial run, so the artifact cache is shared between modes and a spikes file differs only in the recorded `UseParallel` (and `MaxWorkers` when set).

The number of chunks in flight comes from free memory (about five copies of a chunk per worker for artifacts, six for spikes, with a reserve for the client), then the smaller of `MaxWorkers` and the pool size. Without a usable pool the step runs serially and warns `EphysDataset:<method>:SerialFallback`. The pipeline never deletes a pool.

## Error identifiers

| Identifier | Raised when |
| --- | --- |
| `EphysPipeline:NoRoot` | `Project.Root` does not exist |
| `EphysPipeline:ConfigInvalid` | `validate` found errors (`checkRun`, `run`) |
| `EphysPipeline:PlanInvalid` | the plan has blocking rows (`checkRun`, `run`) |
| `EphysPipeline:BadStep` | `run(Steps=…)` got an unknown step |
| `EphysPipeline:BadFormat` | `Export.Formats` holds a format `runExport` does not know (an `error` row; `validate` rejects it first) |
| `EphysPipeline:KS4Settings` | the Kilosort4 settings could not be built |
| `EphysPipeline:NoTransferDestination` | `transferOutputs` with no `Transfer.Destination` |
| `EphysPipeline:Canceled` | thrown from `progress` after `cancel()` |
| warning `EphysPipeline:UnknownDataset` | a selected key matches no dataset |
| warning `EphysPipeline:probeFor:BadPattern` | the name pattern does not parse, so only `*` probe rules can match |
| warning `EphysPipeline:RunRecord`, `EphysPipeline:Script`, `EphysPipeline:ScriptExists` | the run record or the script could not be written; a file of the script's name that no run saved is left alone |
| warning `EphysPipeline:runExport:NoUnitQuality` | a sort's quality metrics could not be computed; its units are exported without them |

Tested by [`test_EphysPipeline.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_EphysPipeline.m), [`test_PipelineScriptSave.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_PipelineScriptSave.m), [`test_Provenance.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_Provenance.m) and [`test_SortingConcurrency.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_SortingConcurrency.m).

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
| `TransferFcn` | = `[]` |  | TransferFcn(X): the run's OutputTransfer, as it is made |
| `TransferWait` | `(1,1) logical` = `true` |  | run() waits at the end for its output transfer |
| `TransferTimeout` | `(1,1) double` = `86400` |  | seconds run() / transferOutputs wait for it at most (Inf: no limit) |
| `CancelRequested` | `(1,1) logical` = `false` | SetAccess=protected |  |
| `Results` | `table` = `EphysPipeline.emptyResults()` | SetAccess=protected |  |
| `LaunchedRuns` | `struct` = `EphysPipeline.emptyRuns()` | SetAccess=protected |  |
| `SortingWaiting` | `(1,1) double` = `0` | SetAccess=protected |  |
| `Provenance` | = `[]` | SetAccess=protected | What this pipeline's outputs record (ephysProvenance: the code, MATLAB, host and user, the config and, inside run(), the run id). |
| `RunRecordFile` | `(1,1) string` = `""` | SetAccess=protected | The run record the last run() wrote ("" for a dry run, or when it could not be written): &lt;OutputRoot or Root&gt;/pipeline_runs/&lt;runId&gt;_&lt;name&gt;.json. |
| `ScriptFile` | `(1,1) string` = `""` | SetAccess=protected | The script the last run() saved ("" when Project.SaveScript is off, for a dry run, or when it was not saved): &lt;Root&gt;/pipeline_&lt;name&gt;.m. |
| `Transfer` | = `[]` | SetAccess=protected | The OutputTransfer copying the outputs of the last run() elsewhere (Transfer section; [] when it is off, for a dry run, and until the run has an output to copy). |
| `LockedDatasets` | `EphysDataset` = `EphysDataset.empty(1, 0)` | SetAccess=protected, Transient | The datasets of the running run() whose run lock (RunLock) this pipeline holds; the others were in use by another session and are skipped by the steps that write. |
| `ScriptMarker` | = `"Saved by EphysPipeline"` | Constant | How the header line of a script writeScript saved starts ("% " before it): only such a file is replaced by the next run. |
| `ArtifactsSchema` | = `"ephys-artifacts/3"` | Constant | The schema of the artifact cache &lt;Name&gt;_artifacts.json (artifactIntervalsFor), part of its fingerprint. |
| `Detections` | = `[]` | Access=private | Automatic artifact detections of this run (artifactIntervalsFor), by dataset folder and fingerprint, so the steps that need them detect once even with Artifacts.CacheIntervals off. reset() empties it. |
| `TransferStep` | `(1,1) logical` = `false` | Access=private | Inside run() with Transfer.When "step": each result row's outputs are queued for the transfer as the row is recorded (addResult). |
| `TransferTick` | = `[]` | Access=private | when progress() last polled the transfer |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = EphysPipeline(cfg, opts)`](#ephyspipelineephyspipeline) | Run an EphysPipelineConfig over a project's datasets. |

#### Public methods

| Method | Description |
| --- | --- |
| [`run = activeRun(obj, d)`](#ephyspipelineactiverun) | A sort run for dataset D that is queued or still going, [] when none. |
| [`addResult(obj, step, dataset, status, message, output, seconds)`](#ephyspipelineaddresult) | Append one row to Results. |
| [`[acfg, msg] = analysisConfig(obj, idx)`](#ephyspipelineanalysisconfig) | The Analysis step's EphysAnalysisConfig, set to run on datasets IDX. |
| [`T = analysisTargets(obj, acfg, idx)`](#ephyspipelineanalysistargets) | What the Analysis step draws and writes for datasets IDX. |
| [`t = analysisTokens(obj, d)`](#ephyspipelineanalysistokens) | Dataset D's tokens for an analysis config's folder patterns. |
| [`[iv, source] = artifactIntervalsFor(obj, d, report)`](#ephyspipelineartifactintervalsfor) | Artifact intervals for D: the manual periods plus the automatic detection. |
| [`[iv, source] = artifactIntervalsForStep(obj, d, applyAuto, report)`](#ephyspipelineartifactintervalsforstep) | Manual + (optionally cached auto) intervals. |
| [`cancel(obj)`](#ephyspipelinecancel) | Stop at the next progress notification. |
| [`checkBehavior(obj, opts)`](#ephyspipelinecheckbehavior) | Associate Epsych2 session files (see matchEpsychSession). |
| [`checkProbes(obj, opts)`](#ephyspipelinecheckprobes) | Check each dataset's probe against its channel count. |
| [`T = checkRun(obj, opts)`](#ephyspipelinecheckrun) | The checks run() makes before any step: validate, then plan. |
| [`[write, status, message] = existingOutput(obj, step, d, overwrite, overwriteStale)`](#ephyspipelineexistingoutput) | What to do with an output that is already there. |
| [`f = exportExtractFiles(obj, d)`](#ephyspipelineexportextractfiles) | The extract files the Export step reads for dataset D. |
| [`busy = inUse(obj, d)`](#ephyspipelineinuse) | Why dataset D cannot be written now: another session works on it, else "". |
| [`lockDatasets(obj, runId)`](#ephyspipelinelockdatasets) | Take the run lock of every selected dataset not in use elsewhere. |
| [`log(obj, fmt, varargin)`](#ephyspipelinelog) | Send one line to LogFcn. |
| [`logParallel(obj, step)`](#ephyspipelinelogparallel) | One log line per step when the Parallel section is on. |
| [`f = outputPathFor(obj, step, d)`](#ephyspipelineoutputpathfor) | Where a step writes for dataset D. |
| [`o = outputsFor(obj, d, varargin)`](#ephyspipelineoutputsfor) | DatasetOutputs for dataset D, including the step folders. |
| [`state = outputState(obj, step, d)`](#ephyspipelineoutputstate) | Whether dataset D's output of STEP was made with the config as it is. |
| [`P = pairTrialsFor(obj, d, k, n)`](#ephyspipelinepairtrialsfor) | Pair D's trials, record the result, report it. |
| [`T = plan(obj, opts)`](#ephyspipelineplan) | What a run would do, per step and dataset, without writing anything. |
| [`pollTransfer(obj)`](#ephyspipelinepolltransfer) | Advance the run's output transfer (twice a second at most). |
| [`worked = prepareWCARFor(obj, d, report, span)`](#ephyspipelinepreparewcarfor) | Dataset D's weighted CAR state (Reference.Mode "wcar") before a step reads it. |
| [`[f, source] = probeFor(obj, d)`](#ephyspipelineprobefor) | The probe file dataset D is sorted with. |
| [`progress(obj, step, dataset, index, count, done, total, message)`](#ephyspipelineprogress) | Notify ProgressFcn; throws EphysPipeline:Canceled after cancel(). |
| [`p = provenance(obj)`](#ephyspipelineprovenance) | What the outputs of this pipeline record (ephysProvenance). |
| [`p = provenanceFor(obj, step, d)`](#ephyspipelineprovenancefor) | provenance() with the hash of the options STEP runs with on dataset D. |
| [`reset(obj)`](#ephyspipelinereset) | Clear Results, LaunchedRuns, this run's artifact detections and the cancel flag. |
| [`R = run(obj, opts)`](#ephyspipelinerun) | Validate, plan, then execute the enabled steps in order. |
| [`runAnalysis(obj, opts)`](#ephyspipelinerunanalysis) | Run the analysis config's figures on the selected datasets: figure files and report. |
| [`runArtifacts(obj, opts)`](#ephyspipelinerunartifacts) | Compute (and cache) the artifact intervals of each dataset. |
| [`runExport(obj, opts)`](#ephyspipelinerunexport) | NWB 2 files per dataset, one per format (export&lt;Format&gt;). |
| [`runSignals(obj, opts)`](#ephyspipelinerunsignals) | Derived LFP / MUA / SPIKE / AUX .mat for each selected dataset (toMat). |
| [`runSorting(obj, opts)`](#ephyspipelinerunsorting) | Kilosort4, or a SpikeInterface sorter, for each selected dataset. |
| [`runSpikeDetection(obj, opts)`](#ephyspipelinerunspikedetection) | Threshold-detected spikes .mat per dataset (spikesToMat). |
| [`selectDatasets(obj)`](#ephyspipelineselectdatasets) | DatasetIdx from Project.Selection / Project.Datasets. |
| [`ds = selected(obj, idx)`](#ephyspipelineselected) | The selected datasets (or the given indices). |
| [`h = stepHash(obj, step, d)`](#ephyspipelinestephash) | A hash of the config options the output of STEP is made with, for dataset D. |
| [`X = transferOutputs(obj, opts)`](#ephyspipelinetransferoutputs) | Copy or move the outputs of the Results rows to Transfer.Destination. |
| [`unlockDatasets(obj)`](#ephyspipelineunlockdatasets) | Give up the run locks lockDatasets took. |
| [`updateResult(obj, step, dataset, output, status, message, addSeconds)`](#ephyspipelineupdateresult) | Restate the Results row of STEP x DATASET x OUTPUT. |
| [`file = writeRunRecord(obj, steps, started, outcome, failure)`](#ephyspipelinewriterunrecord) | Write the run record of a run() (see run, file-formats.md). |
| [`file = writeScript(obj, steps)`](#ephyspipelinewritescript) | Save the config's standalone script in the project root. |

#### Static methods

| Method | Description |
| --- | --- |
| [`applyConfigToDatasets(cfg, P)`](#ephyspipelineapplyconfigtodatasets) | Push the config's shared settings onto every dataset. |
| [`[fp, referenced] = artifactFingerprint(acfg, d)`](#ephyspipelineartifactfingerprint) | What decides dataset D's automatic artifact detection, as JSON text. |
| [`f = artifactsFile(d)`](#ephyspipelineartifactsfile) | The artifact cache of dataset D: &lt;outputFolder&gt;/&lt;Name&gt;_artifacts.json. |
| [`T = assignProbeRules(datasets, subjects, probes, opts)`](#ephyspipelineassignproberules) | Assign each dataset without a probe the probe of its matching rule. |
| [`[ok, match, iv] = cachedDetection(cfg, d)`](#ephyspipelinecacheddetection) | Whether dataset D's artifact cache holds what CFG detects, without detecting. |
| [`h = configHash(c, step, d)`](#ephyspipelineconfighash) | A hash of the config options the output of STEP is made with, for dataset D. |
| [`acfg = detectionConfig(cfg)`](#ephyspipelinedetectionconfig) | The dataset ArtifactConfig CFG detects artifacts with. |
| [`T = emptyResults()`](#ephyspipelineemptyresults) |  |
| [`s = emptyRuns()`](#ephyspipelineemptyruns) | 0x0 struct array in the shape of LaunchedRuns. |
| [`tf = isSavedScript(file)`](#ephyspipelineissavedscript) | Whether FILE is a script writeScript saved. |
| [`[write, status, message, state] = outputDecision(c, step, d, overwrite, overwriteStale)`](#ephyspipelineoutputdecision) | What to do with an output that is already there. |
| [`[probe, rule] = probeRule(d, subjects, probes)`](#ephyspipelineproberule) | The probe of the first rule whose subject pattern matches dataset D. |
| [`[st, note] = probeStatus(probe, d)`](#ephyspipelineprobestatus) | How the probe file PROBE fits dataset D, and a note. |
| [`note = repointMovedSort(d, folder, newFolder)`](#ephyspipelinerepointmovedsort) | A moved sort folder stays dataset D's sorted output. |
| [`[f, source] = resolveProbe(c, d)`](#ephyspipelineresolveprobe) | probeFor from a config's Probe section C, without a pipeline. |
| [`T = restateResult(T, step, dataset, output, status, message, addSeconds)`](#ephyspipelinerestateresult) | A Results table with one row restated. |
| [`file = scriptFileFor(root, name)`](#ephyspipelinescriptfilefor) | Where a run saves its script: &lt;ROOT&gt;/pipeline_&lt;NAME&gt;.m. |
| [`run = sortRun(name, res, opts)`](#ephyspipelinesortrun) | The LaunchedRuns element for a run launchSorting started. |
| [`key = transferKey(d)`](#ephyspipelinetransferkey) | The folder below Transfer.Destination that dataset D's outputs go to. |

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
    probe      checkProbes        check each probe (the default where none is
                                  assigned, see probeFor) against the channel count
    behavior   checkBehavior      associate Epsych2 sessions (matchEpsychSession;
                                  Behavior.Search), pair trials with the
                                  trial line (pairTrials), write the behavior file
    artifacts  runArtifacts       compute + cache artifact intervals
    sorting    runSorting         Kilosort4 on a .bin (runKilosort), or a
                                  SpikeInterface sorter (runSpikeInterface)
    signals    runSignals         derived LFP/MUA/SPIKE/AUX .mat (toMat)
    spikes     runSpikeDetection  threshold-detected spikes .mat (spikesToMat)
    export     runExport          NWB 2 files (Export.Formats)
    analysis   runAnalysis        an EphysAnalysisApp config's figures and report
                                  (Analysis.ConfigFile; needs the analysis folder)
  Each step method can be called directly (it then runs even if the
  step is disabled in the config); call checkRun() first for the checks
  run() makes before any step (config errors, blocking plan rows). Each
  takes DryRun=true: it then writes nothing and records "dry run" rows
  saying what it would do.

  Progress and cancellation
    ProgressFcn(evt) receives struct(step, dataset, index, count, done,
    total, message): STEP is one of the step names above (artifact
    detection that Sorting or Spikes needs reports as that step), INDEX
    of COUNT places the dataset in the step's selection and DONE of
    TOTAL is how far that dataset is, so the step is
    (INDEX - 1 + DONE/TOTAL) / COUNT done. run() also sends one event
    with dataset "" and INDEX 0 as each step starts.
    cancel() (e.g. from a GUI button) makes the next
    progress notification throw EphysPipeline:Canceled; the current
    dataset is marked "canceled" (its output, written atomically, is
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
    app still monitors), in LaunchedRuns' shape, queued ones (queued
    true, see sortRun) included; while they are going they take slots
    too. A dataset with a run in PriorRuns or LaunchedRuns that is
    queued or still going is skipped (activeRun), so its .bin is never
    rewritten under Kilosort4. Sorting.Devices shares GPUs out: each
    run gets the one the fewest running runs use (sortingSlot).
    With QueueFcn set, runSorting starts nothing itself: it writes
    each dataset's run files and passes the prepared run to
    QueueFcn(d, res), whose owner starts it later with
    d.launchSorting(res, Wait=false, Device=...). The step then
    returns without waiting for a slot. updateResult restates a row
    once such a run starts or ends.

  Copying the outputs elsewhere (the Transfer section)
    With Transfer.Enabled, run() copies or moves each dataset's
    outputs to <Transfer.Destination>/<dataset key> in the background
    (OutputTransfer): each output as soon as its step has written it
    (When "step"), or all of them once the run is over ("run"). Each
    dataset has a "transfer" result row. Transfer is that run's
    OutputTransfer; TransferFcn(X) is called with it as it is made,
    so a caller can follow it. With TransferWait (the default) run()
    waits for it at the end (at most TransferTimeout seconds, then it
    logs the timeout and returns; the copy goes on as long as
    something polls it); without, it returns and the copy goes
    on as long as something polls it (X.poll, X.wait).
    transferOutputs() copies the outputs of the Results rows on its
    own, for a script that calls the step methods one by one.

  See also EphysPipelineConfig, EphysPipelineScript, EphysProject, EphysDataset.

Constructor:
  Build the project for a config (or use a given one).
    The project's datasets are found and the config applied to
    them all; only the selected ones are then refreshed (headers
    and manifests, EphysProject.refresh; with Project.AutoTag a
    dataset found for the first time takes Project.NewDatasetTags).
    Refresh=false skips that (e.g. for a Project= the app has
    scanned already).
```

</details>

##### EphysPipeline.activeRun

```matlab
run = activeRun(obj, d)
```

A sort run for dataset D that is queued or still going, [] when none.

<details><summary>Help text</summary>

```text
  Looks through PriorRuns and LaunchedRuns for a run writing into
  one of D's sort run folders (resultsDir: kilosort4 or
  si_<sorter>, in D's output folder, beside the .bin every
  sorter reads) that is not done: queued, or running by its
  status file (EphysDataset.sortRunState; sortRunLive also counts a
  run whose process is gone as ended). runSorting skips such
  a dataset, whichever sorter the config has now.
```

</details>

##### EphysPipeline.addResult

```matlab
addResult(obj, step, dataset, status, message, output, seconds)
```

Append one row to Results.

##### EphysPipeline.analysisConfig

```matlab
[acfg, msg] = analysisConfig(obj, idx)
```

The Analysis step's EphysAnalysisConfig, set to run on datasets IDX.

<details><summary>Help text</summary>

```text
  [ACFG, MSG] = pipe.analysisConfig(IDX) loads
  Analysis.ConfigFile (EphysPipelineConfig.loadAnalysisConfig)
  and replaces its Source by this project and the keys of
  datasets IDX (indices into Project.Datasets; default the
  selected ones), in that order (analysisSource). ACFG is []
  and MSG says why when it cannot be loaded.
```

</details>

##### EphysPipeline.analysisTargets

```matlab
T = analysisTargets(obj, acfg, idx)
```

What the Analysis step draws and writes for datasets IDX.

Source: [pipeline/@EphysPipeline/analysisTargets.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/analysisTargets.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `acfg` | `(1,1)` | *(required)* | an EphysAnalysisConfig (the analysis module is needed only when the step is used) |
| `idx` | `(1,:) double` | *(required)* |  |

<details><summary>Help text</summary>

```text
  T = pipe.analysisTargets(ACFG, IDX), ACFG the analysis config
  (analysisConfig) and IDX indices into Project.Datasets, has one row per
  dataset and enabled figure (Note "figure of <unit | channel |
  dataset>": a page per observation) -- Step "analysis:<figure id>",
  Output the
  dataset's figure folder (the analysis config's Export.Folder; "" when
  Analysis.Figures is off) -- and, with Analysis.Report, one row per
  report: Step "analysis:report", Output its file(s) joined by "; ",
  Dataset "" and Index 0 for one report over every dataset, else the
  dataset (Report.PerDataset). Columns: Step, Dataset, Index (into
  Project.Datasets), Output, Status ("ready", or "error: figure folder" /
  "error: report folder" when a folder pattern cannot be filled, Note then
  saying why) and Note (what the figure is drawn for and what is written).
  Each enabled session figure (drawn once across the datasets) is one
  row too: Dataset "", Index 0, Output the sessions folder
  (Export.SessionsFolder for the first dataset).
  Made from names alone: nothing is read. plan() lists these rows, and
  runAnalysis with DryRun.

  See also EphysPipeline.runAnalysis, EphysPipeline.analysisTokens,
  figureFileName, EphysAnalysisRunner.reportFiles.
```

</details>

##### EphysPipeline.analysisTokens

```matlab
t = analysisTokens(obj, d)
```

Dataset D's tokens for an analysis config's folder patterns.

<details><summary>Help text</summary>

```text
  The figureFileName (Kind "folder") tokens EphysAnalysisRunner
  fills for D when it runs over this project: OutputFolder (D's
  output folder), OutputRoot (Project.OutputRoot, else Root),
  Root and Name.
```

</details>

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
  Sets PythonExe, CondaEnv, Sorter (Sorting.Sorter: whose run
  folder is the dataset's sorted output), ArtifactConfig (the Artifacts and
  Reference sections, EphysPipelineConfig.artifactConfig), TrialConfig,
  ReaderOptions (Acquisition), OutputDir (<OutputRoot>/<Name>, or
  "" - outputs next to the recording - without an output root or
  for a dataset without its recording, whose outputs are its folder),
  BinDir (Sorting.BinDir: where the sorting .bin goes; "" = the
  output folder), and the NamePattern and DatasetKey that label
  sorted units. Two
  recordings with the same name share <OutputRoot>/<Name>: plan()
  stops a run on either. A changed Acquisition section changes which
  folders are recordings (Open Ephys modes): rescan the project
  (EphysProject.discover) for that. Never touches
  the per-dataset manifest state: ProbeFile, ExcludeChannels,
  ManualArtifacts, SortingDir, BehaviorFile.
```

</details>

##### EphysPipeline.artifactFingerprint

```matlab
[fp, referenced] = artifactFingerprint(acfg, d)
```

What decides dataset D's automatic artifact detection, as JSON text.

<details><summary>Help text</summary>

```text
  [FP, REFERENCED] = EphysPipeline.artifactFingerprint(ACFG, D),
  ACFG a dataset ArtifactConfig (detectionConfig): the cache
  schema, the detector settings (CommonModeUnreferenced and
  CommonModeThreshold too; not the fill fields: they say
  how the periods are erased, not which they are), the channels
  the common reference is taken over (detection runs on the
  referenced signal), the channels left out (excludedChannels), the recording files and
  the sample count. <Name>_artifacts.json is used while its
  fingerprint is FP (artifactIntervalsFor, cachedDetection).
  REFERENCED is true when ACFG has a common reference. Nothing
  is read or written: the reference channels are D's as they
  stand (EphysDataset.referenceChannels), so a run settles them
  first (EphysDataset.prepareReference).
```

</details>

##### EphysPipeline.artifactIntervalsFor

```matlab
[iv, source] = artifactIntervalsFor(obj, d, report)
```

Artifact intervals for D: the manual periods plus the automatic detection.

<details><summary>Help text</summary>

```text
  The automatic detection alone is cached
  (<outputFolder>/<Name>_artifacts.json, when
  Artifacts.CacheIntervals) and kept for the rest of the run
  (until reset), keyed by a fingerprint of what decides it
  (artifactFingerprint): the schema, the detector settings,
  the channels of the common reference (settled first,
  EphysDataset.prepareReference), ExcludeChannels and the
  recording files; a change to any of them detects again.
  cachedDetection asks whether the cache matches without
  detecting. The bounds moved by hand
  (d.ArtifactAdjustments, EphysDataset.adjustArtifacts) are
  applied and the manual periods merged in on every call
  (EphysDataset.mergeIntervals), so moving a bound on the
  Artifacts tab or marking a period on its plot needs
  no new detection. Schema 3: half-open
  [tStart tEnd) intervals of the automatic detection. SOURCE is
  "computed", "cache", "reused" (detected earlier in this run) or
  the manual-only note. REPORT(done, total, message) hears how
  far a detection is, so the step that needs the intervals can
  report it as its own progress; by default it goes out as the
  artifacts step on dataset 1 of 1.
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

##### EphysPipeline.artifactsFile

```matlab
f = artifactsFile(d)
```

The artifact cache of dataset D: &lt;outputFolder&gt;/&lt;Name&gt;_artifacts.json.

##### EphysPipeline.assignProbeRules

```matlab
T = assignProbeRules(datasets, subjects, probes, opts)
```

Assign each dataset without a probe the probe of its matching rule.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `datasets` | `(1,:) EphysDataset` | *(required)* |  |
| `subjects` | `(1,:) string` | *(required)* |  |
| `probes` | `(1,:) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Overwrite` | `(1,1) logical` | `false` |  |
| `DryRun` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  T = EphysPipeline.assignProbeRules(DATASETS, SUBJECTS, PROBES)
  sets ProbeFile on every dataset that has none and matches a
  rule (probeRule) and saves its manifest; a dataset's own probe
  is never replaced (Overwrite=true replaces it), nor is a rule
  whose probe file is not there applied. DryRun=true
  changes nothing. T has one row per assigned (or, dry,
  assignable) dataset: Dataset, Subject rule, Probe, Saved
  (the manifest was written; false in a dry run).
```

</details>

##### EphysPipeline.cachedDetection

```matlab
[ok, match, iv] = cachedDetection(cfg, d)
```

Whether dataset D's artifact cache holds what CFG detects, without detecting.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `cfg` | `(1,1) EphysPipelineConfig` | *(required)* |  |
| `d` | `(1,1) EphysDataset` | *(required)* |  |

<details><summary>Help text</summary>

```text
  [OK, MATCH, IV] = EphysPipeline.cachedDetection(CFG, D) reads
  <outputFolder>/<Name>_artifacts.json (the cache of
  artifactIntervalsFor) and compares its fingerprint with the
  one CFG's detection settings give for D as it stands
  (artifactFingerprint):
    OK     false when that cannot be known without reading the
           recording: automatic detection is off in CFG, a common
           reference is on while D's ReferenceExcludeSource is ""
           (the first referenced read suggests the channels it
           leaves out, which the fingerprint holds), bad channels
           are on while D's BadChannelsSource is "" (likewise), or D's
           sample count is not known
    MATCH  true when the file holds a detection with that
           fingerprint, so CFG detects the same periods; false
           when there is no file or it was made with other
           settings (or another recording, channels or reference)
    IV     [k x 2] that detection (half-open [tStart tEnd) s,
           before the bounds moved by hand and the manual
           periods; EphysDataset.adjustArtifacts), empty unless
           MATCH
  Nothing is written or detected, and D is not changed.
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
| `DryRun` | `(1,1) logical` | `false` |  |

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
  way, with the derived events of Behavior.DerivedEvents
  (deriveEvents; an existing extract's events follow, see
  EphysDataset.writeExtractEvents).

  An associated session is kept unless Behavior.Overwrite, also
  while its file is not there ("behavior file missing": a disk or
  share that is not connected), so no other session replaces it.
  With Behavior.Search off, SearchDirs is not searched and
  nothing is matched: only the sessions already associated (by
  hand, or the one in the recording folder) are paired and
  written, and a dataset without one is reported "no session".
  DryRun: sessions are matched, but nothing is associated,
  paired or written; "dry run" rows say what would be.

  A TDT block without an Epsych2 session whose TrialLine is one
  of its epoc stores is paired and written from its epocs
  (EphysDataset.behaviorSource "epocs"): the association row
  still reports the Epsych2 outcome, and the pairing is approved
  automatically ("auto-approved"), the epocs and the trial line
  being the same events.
```

</details>

##### EphysPipeline.checkProbes

```matlab
checkProbes(obj, opts)
```

Check each dataset's probe against its channel count.

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Datasets` | `(1,:) double` | `[]` |  |
| `DryRun` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  The probe is the dataset's own, else Probe.DefaultProbeFile
  (probeFor). With Probe.WriteDefaultToManifest the default is
  assigned (ProbeFile) and saved to the manifest; otherwise it
  is only used, never assigned, so no later manifest write
  records it and an edited default applies at once. Status:
  "ok", "no probe", "probe file missing" or "probe-channel
  mismatch". DryRun: the default is not saved (the note says it
  would be).
```

</details>

##### EphysPipeline.checkRun

```matlab
T = checkRun(obj, opts)
```

The checks run() makes before any step: validate, then plan.

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Steps` | `(1,:) string` | `string.empty(1,0)` |  |

<details><summary>Help text</summary>

```text
  T = pipe.checkRun(Steps=...) errors with
  EphysPipeline:ConfigInvalid on a config error (validate; its
  warnings are logged) and with EphysPipeline:PlanInvalid on a
  blocking plan row (Status "duplicate ..." or "error: ..."), else
  returns the plan of the steps (default: the enabled ones). A
  script that calls the step methods one by one calls it first.

  See also EphysPipeline.run, EphysPipeline.plan, EphysPipelineConfig.validate.
```

</details>

##### EphysPipeline.configHash

```matlab
h = configHash(c, step, d)
```

A hash of the config options the output of STEP is made with, for dataset D.

Source: [pipeline/@EphysPipeline/configHash.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/configHash.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `c` | `(1,1)` | *(required)* |  |
| `step` | `(1,1) string` | *(required)* |  |
| `d` | `(1,1) EphysDataset` | *(required)* |  |

<details><summary>Help text</summary>

```text
  H = EphysPipeline.configHash(C, STEP, D), C the config or a struct with
  the sections STEP reads (a standalone script's stepOptions; a pipeline's is
  pipe.stepHash), STEP "sorting", "signals", "spikes" or
  "export:<format>": "cfg-" and 16 hexadecimal digits
  (EphysDataset.optionsHash) of the step's section of the config - but
  for what only says where or whether the file is written (Enabled,
  Overwrite, OverwriteStale, OutputDir, Suffix, MatVersion, how a sort is
  run: Execution, MaxConcurrent, Devices, DryRun, SkipExisting, PythonExe,
  CondaEnv, BinDir) - with what else decides the result for D: the common
  reference, the channels left out, the artifact periods (the Artifacts
  section and D's manual periods and moved bounds) when the step erases
  them, the probe when the step reads its geometry and, for an export,
  the sorted units folder and the signals it reads (their own hash).

  The writers record it as options_hash of the step's Processing record
  (they get it in the Provenance they are called with, see
  EphysDataset.processingRecord); outputState compares the recorded
  hash with this one, so a step whose config changed since is "stale".
  The "cfg-" prefix tells it from the hash a writer makes of its own
  options when it is called without the pipeline.

  See also EphysPipeline.stepHash, EphysPipeline.outputDecision, EphysPipeline.plan,
  EphysDataset.optionsHash.
```

</details>

##### EphysPipeline.detectionConfig

```matlab
acfg = detectionConfig(cfg)
```

The dataset ArtifactConfig CFG detects artifacts with.

<details><summary>Help text</summary>

```text
  ACFG = EphysPipeline.detectionConfig(CFG): the detector
  settings and the common reference as an
  EphysDataset.ArtifactConfig (EphysPipelineConfig.artifactConfig),
  what artifactIntervalsFor gives each dataset and
  cachedDetection compares with.
```

</details>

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
  Name, statusFile, resultsDir (the run's kilosort4 folder: it
  identifies the dataset, see activeRun), logFile (ks4_run.log),
  logPos (bytes of the log already shown), done, device (torch
  device, "" = Kilosort4's choice), started (datetime; NaT while
  queued) and queued (true for a prepared run not started yet).
```

</details>

##### EphysPipeline.existingOutput

```matlab
[write, status, message] = existingOutput(obj, step, d, overwrite, overwriteStale)
```

What to do with an output that is already there.

Source: [pipeline/@EphysPipeline/existingOutput.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/existingOutput.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `step` | `(1,1) string` | *(required)* |  |
| `d` | `(1,1) EphysDataset` | *(required)* |  |
| `overwrite` | `(1,1) logical` | *(required)* |  |
| `overwriteStale` | `(1,1) logical` | *(required)* |  |

<details><summary>Help text</summary>

```text
  [WRITE, STATUS, MESSAGE] = pipe.existingOutput(STEP, D, OVERWRITE,
  OVERWRITESTALE) is EphysPipeline.outputDecision on this pipeline's config.

  See also EphysPipeline.outputDecision, EphysPipeline.outputState, EphysPipeline.plan.
```

</details>

##### EphysPipeline.exportExtractFiles

```matlab
f = exportExtractFiles(obj, d)
```

The extract files the Export step reads for dataset D.

<details><summary>Help text</summary>

```text
  The Signals step's files (outputPathFor "signals"), or - with
  Signals.SeparateFiles and a non-empty Export.Signals - only the
  <Name><Suffix>_<TYPE>.mat files of those signal types. An _AUX
  file that was never written is left out (recordedSignalFiles).
```

</details>

##### EphysPipeline.inUse

```matlab
busy = inUse(obj, d)
```

Why dataset D cannot be written now: another session works on it, else "".

Source: [pipeline/@EphysPipeline/inUse.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/inUse.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `d` | `(1,1) EphysDataset` | *(required)* |  |

<details><summary>Help text</summary>

```text
  BUSY = pipe.inUse(D) is "in use by another session (HOST, since T): ..."
  when a live run or sort lock of another process holds D (RunLock), ""
  when none does. The locks of this process - the run's own, a sort it
  started - never count. The steps that write (sorting, signals, spikes,
  export) skip such a dataset, and plan() lists it as "skip: in use by
  another session".

  See also RunLock, EphysPipeline.run.
```

</details>

##### EphysPipeline.isSavedScript

```matlab
tf = isSavedScript(file)
```

Whether FILE is a script writeScript saved.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  True when one of its first 10 lines starts with
  "% " + ScriptMarker.
```

</details>

##### EphysPipeline.lockDatasets

```matlab
lockDatasets(obj, runId)
```

Take the run lock of every selected dataset not in use elsewhere.

Source: [pipeline/@EphysPipeline/lockDatasets.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/lockDatasets.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `runId` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  pipe.lockDatasets(RUNID) takes RunLock "run" for each selected dataset
  for the run RUNID; run() calls it before the first step and
  unlockDatasets after the last. A dataset another session holds is
  logged and not locked (the steps skip it, see inUse); LockedDatasets
  lists those that were. A lock that cannot be written (a read-only
  share) is logged, and the run goes on without it.

  See also RunLock, EphysPipeline.unlockDatasets, EphysPipeline.run.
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

##### EphysPipeline.outputDecision

```matlab
[write, status, message, state] = outputDecision(c, step, d, overwrite, overwriteStale)
```

What to do with an output that is already there.

Source: [pipeline/@EphysPipeline/outputDecision.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/outputDecision.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `c` | `(1,1)` | *(required)* |  |
| `step` | `(1,1) string` | *(required)* |  |
| `d` | `(1,1) EphysDataset` | *(required)* |  |
| `overwrite` | `(1,1) logical` | *(required)* |  |
| `overwriteStale` | `(1,1) logical` | *(required)* |  |

<details><summary>Help text</summary>

```text
  [WRITE, STATUS, MESSAGE, STATE] = EphysPipeline.outputDecision(C, STEP, D,
  OVERWRITE, OVERWRITESTALE) for dataset D's existing output of STEP
  ("signals", "spikes", "export:<format>"; the step's Overwrite and
  OverwriteStale settings), C the config or a struct with the sections STEP
  reads (a standalone script's stepOptions; a pipeline's is
  pipe.existingOutput). WRITE is true when the step writes it again:
  Overwrite is on, or OverwriteStale is on and the output is stale. STATUS
  is the plan row's:
    exists: overwrite              Overwrite is on
    exists: overwrite (stale)      OverwriteStale is on and it is stale
    exists: up to date             it was made with these options; kept
    exists: stale (options changed)  made with other options; kept
    exists: skip                   no record of its options; kept
  MESSAGE is the result row's text for a kept output. STATE says whether it
  was made with the config as it is:
    "current"  the step's Processing record carries the hash of the options
               it ran with (a pipeline run's or a standalone script's,
               "cfg-...") and it is the hash of C as it stands (configHash)
    "stale"    the record has such a hash and it differs: the config, or
               what the step reads of the dataset, changed since
    "unknown"  no record, or one made without a config (a script called
               the writer; its hash is of the writer's own options and
               cannot be compared)
  Nothing is read from disk but the record in D's Processing.

  See also EphysPipeline.existingOutput, EphysPipeline.outputState,
  EphysPipeline.configHash, EphysPipeline.plan.
```

</details>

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

##### EphysPipeline.outputState

```matlab
state = outputState(obj, step, d)
```

Whether dataset D's output of STEP was made with the config as it is.

Source: [pipeline/@EphysPipeline/outputState.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/outputState.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `step` | `(1,1) string` | *(required)* |  |
| `d` | `(1,1) EphysDataset` | *(required)* |  |

<details><summary>Help text</summary>

```text
  STATE = pipe.outputState(STEP, D), STEP "sorting", "signals", "spikes"
  or "export:<format>": "current", "stale" or "unknown" (EphysPipeline.
  outputDecision says what each means). Call it only for an output that
  exists. plan() shows the state in a row's Status ("exists: up to date" /
  "exists: stale (options changed)"); Overwrite and OverwriteStale decide
  what a step does with it (existingOutput).

  See also EphysPipeline.outputDecision, EphysPipeline.stepHash, EphysPipeline.plan.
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
    ok / no probe / probe file missing / probe-channel mismatch
                                 the probe check (probeFor: the dataset's
                                 own probe, else the default)
    associated                   the associated Epsych2 session is kept
    behavior file missing        the associated session file is not there
                                 (kept; nothing is paired or written)
    no session                   none associated and Behavior.Search is off
    exists: up to date           the output file exists and was made with these
                                 options (the hash its Processing record holds,
                                 stepHash); kept unless Overwrite is on
    exists: stale (options changed)
                                 it exists but was made with other options
                                 (the config, or what the step reads of the
                                 dataset, changed since); kept unless Overwrite
                                 is on or OverwriteStale rewrites stale outputs
    exists: overwrite (stale)    OverwriteStale is on and the output is stale
    exists: skip / overwrite     the output file exists (Overwrite decides); skip
                                 also when no record says what it was made with
    exists: skip (SkipExisting)  sorted output exists and Sorting.SkipExisting
                                 (the Note says "up to date" or "stale")
    skip: Kilosort4 running / queued
                                 a run for this dataset is going or waits
                                 in a queue (PriorRuns, LaunchedRuns)
    skip: in use by another session
                                 another MATLAB or machine holds the dataset's
                                 run or sort lock (RunLock); the Note says
                                 where and since when. The steps that write
                                 (sorting, signals, spikes, export) skip it
    no recording files           the folder holds no readable recording
    no sorting output            a step needs sorted units this dataset lacks
    no extract file              export needs the Signals output (the files
                                 of Export.Signals only, exportExtractFiles)
    duplicate output             another dataset of the project, selected or
                                 not, writes the same file (e.g. both in a
                                 configured Signals / Spikes / Export
                                 OutputDir under one name)
    error: output folder shared with <key>
                                 another dataset of the project has the same
                                 name, so both would use <OutputRoot>/<Name>
                                 and read or overwrite each other's outputs
    error: .bin shared with <key>
                                 Sorting.BinDir is set and another dataset of
                                 the project has the same name, so both would
                                 write <BinDir>/<Name>.bin (sorting rows only)
    error: probe-channel mismatch
                                 the probe has more sites than the recording has
                                 channels (sorting rows; the .bin would be
                                 written and Kilosort4 fail on it)
    error: sorting folder missing
                                 a step reads sorted units but the dataset's
                                 hand-picked sorted-output folder (SortingDir)
                                 is not there (a disk or share not connected)
    error: unit identity         a step reads sorted units but the dataset
                                 name does not give the subject and
                                 recording start (Project.NamePattern)
    error: unit label collision  another sorted or selected dataset has the
                                 same subject and recording start minute,
                                 so their unit labels would be the same
    error: ...                   a setting cannot apply to this dataset
                                 (e.g. LFP_Fs above the recording rate)
    error: analysis config       the Analysis step's config cannot be
                                 loaded (Note: why)
    error: figure folder / report folder
                                 an analysis config's folder pattern
                                 cannot be filled for this dataset
  The Analysis step has a row per dataset and enabled figure
  ("analysis:<figure id>", Output its figure folder), per session figure
  (Dataset "") and per report
  ("analysis:report"; Dataset "" for one report over every dataset): see
  analysisTargets. What each dataset can draw is known only when it runs
  (a figure it cannot have is a "skipped" result row).
  With Transfer.Enabled, each dataset also has a "transfer" row, Output
  the folder its outputs would be copied to (<Destination>/<dataset
  key>, or its new version folder): "ready" (not there yet), "exists:
  new version", "exists: overwrite", "exists: skip" (Transfer.IfExists),
  or "error: destination is the output folder" (the copies would land on
  the dataset's own files).
  Rows whose Status starts with "duplicate" or "error" stop run()
  (checkRun). Only the selected datasets are planned; their output folders
  and files are compared with those of every dataset in the project, from
  names and folders alone (nothing is read).

  See also EphysPipeline.run, EphysPipeline.checkRun, EphysPipelineConfig.validate.
```

</details>

##### EphysPipeline.pollTransfer

```matlab
pollTransfer(obj)
```

Advance the run's output transfer (twice a second at most).

##### EphysPipeline.prepareWCARFor

```matlab
worked = prepareWCARFor(obj, d, report, span)
```

Dataset D's weighted CAR state (Reference.Mode "wcar") before a step reads it.

<details><summary>Help text</summary>

```text
  WORKED = pipe.prepareWCARFor(D, REPORT, SPAN) is
  EphysDataset.prepareWCAR, with REPORT(fraction, 1, message)
  hearing each window of its passes, FRACTION going through
  SPAN ([lo hi], default [0 1]) of the caller's share, so the
  step that reads the recording next shows them as its own
  progress, its bar moving; logged when it is worked out or
  read from <Name>_wcar.mat. WORKED is true when the state was
  worked out here (its windows reported), so the caller's next
  progress starts after SPAN; false when nothing was done: any
  other reference, D held the state or it was read.
```

</details>

##### EphysPipeline.probeFor

```matlab
[f, source] = probeFor(obj, d)
```

The probe file dataset D is sorted with.

<details><summary>Help text</summary>

```text
  Its own ProbeFile (from its manifest), else - with
  Probe.AutoAssign - the first probe rule matching its subject
  (probeRule), else the config's Probe.DefaultProbeFile, read at
  each call, so an edited default applies at once; "" for none.
  SOURCE is "own", "rule", "default" or "". A rule's probe is
  assigned to D (and saved) by checkProbes / assignProbeRules; the
  default only with Probe.WriteDefaultToManifest.
```

</details>

##### EphysPipeline.probeRule

```matlab
[probe, rule] = probeRule(d, subjects, probes)
```

The probe of the first rule whose subject pattern matches dataset D.

<details><summary>Help text</summary>

```text
  [PROBE, RULE] = EphysPipeline.probeRule(D, SUBJECTS, PROBES):
  SUBJECTS(k) is a pattern (* and ?, not case sensitive; "*"
  matches every dataset) for the SubjectID that D's name
  carries (D.NamePattern), PROBES(k) the probe file of that rule.
  The first match wins. PROBE is "" and RULE 0 for none; a name
  that does not parse has no subject and only a "*" rule matches
  it.
```

</details>

##### EphysPipeline.probeStatus

```matlab
[st, note] = probeStatus(probe, d)
```

How the probe file PROBE fits dataset D, and a note.

<details><summary>Help text</summary>

```text
  ST is "no probe", "probe file missing", "probe-channel
  mismatch" (more sites than recorded channels) or "ok"; NOTE is
  the file, or the two counts. Shared by checkProbes and plan.
```

</details>

##### EphysPipeline.progress

```matlab
progress(obj, step, dataset, index, count, done, total, message)
```

Notify ProgressFcn; throws EphysPipeline:Canceled after cancel().

<details><summary>Help text</summary>

```text
  It also advances the run's output transfer, twice a second at
  most, so the copies go on while the steps work.
```

</details>

##### EphysPipeline.provenance

```matlab
p = provenance(obj)
```

What the outputs of this pipeline record (ephysProvenance).

<details><summary>Help text</summary>

```text
  P = pipe.provenance() is the code version, MATLAB, host and
  user, the config (EphysPipelineConfig.toStruct) and, inside
  run(), the run id. Every step passes it to the writers
  (Provenance=), so each output and the run record agree. It
  is made once and kept until the config changes or the next
  run() starts.
```

</details>

##### EphysPipeline.provenanceFor

```matlab
p = provenanceFor(obj, step, d)
```

provenance() with the hash of the options STEP runs with on dataset D.

<details><summary>Help text</summary>

```text
  P = pipe.provenanceFor(STEP, D) is what a step passes its
  writer as Provenance=: the writer records P.optionsHash
  (stepHash) as options_hash in the output's Processing
  record, which plan() compares with the config as it stands.
```

</details>

##### EphysPipeline.repointMovedSort

```matlab
note = repointMovedSort(d, folder, newFolder)
```

A moved sort folder stays dataset D's sorted output.

<details><summary>Help text</summary>

```text
  NOTE = EphysPipeline.repointMovedSort(D, FOLDER, NEWFOLDER):
  when FOLDER, moved to NEWFOLDER by the output transfer, was
  D's sorted output (sortingResultsDir), NEWFOLDER becomes its
  sorting folder (SortingDir, saved in the manifest), so the
  Review tab, Export and the analysis read the units there.
  NOTE says so ("" when FOLDER was not D's sorted output).
```

</details>

##### EphysPipeline.reset

```matlab
reset(obj)
```

Clear Results, LaunchedRuns, this run's artifact detections and the cancel flag.

##### EphysPipeline.resolveProbe

```matlab
[f, source] = resolveProbe(c, d)
```

probeFor from a config's Probe section C, without a pipeline.

<details><summary>Help text</summary>

```text
  [F, SOURCE] = EphysPipeline.resolveProbe(cfg.Probe, D): D's own
  ProbeFile, else (Probe.AutoAssign) the first probe rule matching
  its subject, else Probe.DefaultProbeFile; SOURCE "own", "rule",
  "default" or "" for none. The app's previews use it.
```

</details>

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
  EphysPipeline:PlanInvalid; see checkRun). Per-dataset failures inside a
  step are recorded as "error" rows and the run continues; cancel() stops
  the run at the next progress notification and returns what was done.
  Each step starts with one progress event of its own (dataset "", index
  0, message "starting"), so a listener sees every step begin, including
  the ones that report nothing else.

  Options
    Steps    subset of EphysPipelineConfig.StepNames to run, in the
             canonical order ([] = the enabled steps)
    DryRun   true: every step runs with DryRun, so nothing is written
             (no manifest, cache, behavior or output file, no run record
             or script)
             and no artifact detection streams the recording; each step
             records "dry run" rows saying what it would do. Sorting
             writes its config / script only (runKilosort DryRun);
             Analysis draws nothing.

  Provenance: every output of the run records the code version, MATLAB,
  host, user, the config and the run's id (pipe.provenance(), stored in
  each file's conversion / export struct, or its JSON). When the run ends,
  finished, canceled or failed, a run record goes to
  <OutputRoot or Root>/pipeline_runs/<runId>_<name>.json (RunRecordFile):
  the steps, datasets, config, code, machine and the Results rows.

  Script: with Project.SaveScript on (the default), the run first saves
  the config's standalone script, every setting written out, as
  <Root>/pipeline_<name>.m (ScriptFile; see writeScript), replacing the
  one the previous run saved; the run record names it.

  Transfer: with Transfer.Enabled (not a dry run), each dataset's outputs
  are copied or moved to <Transfer.Destination>/<dataset key> in the
  background (Transfer, an OutputTransfer; see transferOutputs): with
  When "step" each output as soon as its step has recorded it, with
  "run" all of them once the steps are over (also after a cancel or an
  error: what was written is copied). The transfer is then closed (a
  move removes what it copied) and, with TransferWait (the default),
  waited for before the run record is written; otherwise run() returns
  while it goes on, and whoever follows it polls it (TransferFcn).

  Locks: a run (not a dry run, and not one of the probe and behavior
  steps alone) takes a run lock (RunLock, a file
  <Name>_run.lock.json in each selected dataset's output folder, its
  heartbeat refreshed as the run reports progress) for the whole run, so
  a second session - another MATLAB, another machine on the share - does
  not write the same files. A dataset another session holds is logged
  and its writing steps (sorting, signals, spikes, export) record it as
  "skipped" ("in use by another session (HOST, since T)"); plan() shows
  such a row as "skip: in use by another session". A background sort
  keeps its own sort lock until it ends.

  See also EphysPipeline.checkRun, EphysPipeline.plan, EphysPipelineConfig.validate.
```

</details>

##### EphysPipeline.runAnalysis

```matlab
runAnalysis(obj, opts)
```

Run the analysis config's figures on the selected datasets: figure files and report.

Source: [pipeline/@EphysPipeline/runAnalysis.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/runAnalysis.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Datasets` | `(1,:) double` | `[]` |  |
| `DryRun` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  Loads Analysis.ConfigFile, an EphysAnalysisApp config, when the step
  runs (EphysPipelineConfig.loadAnalysisConfig), so what is saved in the
  analysis app applies to the next run, and runs it with
  EphysAnalysisRunner over the selected datasets: its Source is replaced
  by this project and their keys (analysisConfig), and each dataset's
  outputs are also looked for in the Signals / Spikes / Export OutputDir
  folders (EphysPipelineConfig.outputSearchDirs). The figure files are
  written with Analysis.Figures and the report with Analysis.Report,
  where and as the analysis config's Export and Report sections say; the
  runner also writes its own run record (<report folder>/analysis_runs).

  Results: one row per dataset and enabled figure (Config.Figures: a
  page per observation), step "analysis:<figure id>": done (Output:
  the files written), skipped (Message: why the dataset cannot have
  that figure, figureSkipReason), error or canceled; one row per
  enabled session figure and facet (Dataset "sessions: <facet>"); and
  one "analysis:report" row per report: Dataset "" for one report over
  every dataset, else the dataset's name (Report.PerDataset). A config
  that cannot be loaded, and a dataset whose outputs cannot be read or
  that the analysis does not find, are "error" rows (step "analysis");
  the other datasets still run. Progress goes out as the "analysis" step,
  dataset by dataset; cancel() stops before the next figure observation, and a report
  over every dataset is then not written.

  Options: Datasets (indices), DryRun (writes nothing: "dry run" rows say
  what each figure and report would write; see analysisTargets).

  Needs the analysis module (the repository's analysis folder) on the path.

  See also EphysAnalysisRunner, EphysAnalysisConfig, EphysPipeline.analysisTargets.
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
| `DryRun` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  See artifactIntervalsFor. DryRun: nothing is read or written;
  a "dry run" row says what would be done.
```

</details>

##### EphysPipeline.runExport

```matlab
runExport(obj, opts)
```

NWB 2 files per dataset, one per format (export&lt;Format&gt;).

Source: [pipeline/@EphysPipeline/runExport.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/runExport.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Datasets` | `(1,:) double` | `[]` |  |
| `DryRun` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  The continuous signals come from the Signals step's extract file(s)
  (exportExtractFiles: per-type files of signals Export.Signals leaves
  out are not read), the sorted units from the sorting association (with
  their quality metrics, Export.UnitQuality), events as configured. The
  "nwb" format writes an NWB 2 file through Python (exportNWB:
  Export.NWB's metadata and Python, else the Sorting step's; the probe of
  probeFor; the trials of the behavior step's file). The inputs of the
  analysis toolboxes (Chronux, FieldTrip, kCSD, ...) and event-organized
  epochs are not written here: the DatasetBrowser's scripts make them.
  One row per format and dataset (step "export:<format>"); progress goes
  out as the "export" step, the formats sharing each dataset's part of it.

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
  Behavior data is written by the behavior step, not here. The common
  reference of the Reference section (CAR / CMR, or the adaptive weighted
  CAR for Mode "wcar", logged as WCAR; the datasets' ArtifactConfig) is
  subtracted, once, from the signals whose Signals.<TYPE>_Reference is on
  (MUA and SPIKE by default, not the LFP; see deriveSignals'
  referenceSignals). The weighted CAR runs here over the whole recording
  in memory (deriveSignals), as the streamed reads of the other steps
  give it (prepareWCAR). With
  Signals.BlankArtifacts the dataset's artifact periods (the manual ones,
  plus the automatic detection when Artifacts.ApplyToSignals, as Sorting
  and Spikes take them: artifactIntervalsForStep) are erased before any
  signal is derived and recorded in every file (info.artifacts). Output:
  <Signals.OutputDir or output folder>/
  <Name><Suffix>.mat, or <Name><Suffix>_<TYPE>.mat per signal type when
  Signals.SeparateFiles, skipped when any exists unless Signals.Overwrite,
  or Signals.OverwriteStale and the files were made with other options
  than the config's now (existingOutput). A dataset another session works
  on (RunLock) is skipped. One result row per output file.

  Options: Datasets (indices), DryRun (log only).
```

</details>

##### EphysPipeline.runSorting

```matlab
runSorting(obj, opts)
```

Kilosort4, or a SpikeInterface sorter, for each selected dataset.

Source: [pipeline/@EphysPipeline/runSorting.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/runSorting.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Datasets` | `(1,:) double` | `[]` |  |
| `DryRun` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  With Sorting.Sorter "kilosort4", EphysDataset.runKilosort writes the
  recording to a .bin and Kilosort4 runs on it, with the config's typed
  Kilosort4 settings (EphysPipelineConfig.ks4Settings). With a
  SpikeInterface sorter ("spykingcircus2", ...),
  EphysDataset.runSpikeInterface writes the same .bin and runs that
  sorter on it with its parameters (EphysPipelineConfig.siParams), the
  units labeled by the good-unit criteria (Sorting.Quality), into
  <output folder>\si_<sorter>. Either way with the dataset's probe
  (probeFor: its own, else Probe.DefaultProbeFile) and the artifact
  intervals (manual periods always; the cached automatic detection when
  Artifacts.ApplyToSorting) blanked in the .bin. The manifest is rewritten
  after each launch / completion.

  Each dataset's run files and .bin are written first (Launch=false), then
  the run starts
  (EphysDataset.launchSorting):
    blocking    (Sorting.Execution) at once; the step waits for each run
                to finish, so they go one at a time.
    background  at most Sorting.MaxConcurrent at a time: the launch waits
                for a free slot. A slot frees when a run finishes, fails
                or its process exits (EphysDataset.sortRunState). Runs in
                PriorRuns take slots too (queued ones do not). The step
                returns once the last dataset has started. Each launch is
                appended to LaunchedRuns and passed to LaunchFcn.
                SortingWaiting counts the datasets still to start.
    queued      background with QueueFcn set: nothing starts here. Each
                prepared run goes to QueueFcn(d, res) and its row says
                "queued"; the owner of QueueFcn starts it with
                d.launchSorting(res, Wait=false, Device=...) when a slot
                frees. The step returns once the last dataset's files are
                written.
  Sorting.Devices shares torch devices out: a background run gets the one
  the fewest running runs use (sortingSlot), a blocking run the first.

  Skipped ("skipped" rows): a dataset without recording files, one with a
  sort run (of any sorter) queued or still going (activeRun: PriorRuns or
  LaunchedRuns), so its .bin is never rewritten under a running sort,
  one another session works on (inUse: its run or sort lock, RunLock),
  one without a probe or whose probe file is not there, one whose probe
  has more sites than the recording has channels (the .bin would be
  written and Kilosort4 fail on it), and with
  Sorting.SkipExisting (on by default) one already sorted (also when its
  hand-picked sorted-output folder is not there now). A cancel stops the datasets not
  started yet; a run already launched, queued or finished carries on and
  keeps its row.

  Options: Datasets (indices), DryRun (write settings.json + the driver
  only; no .bin, so no artifact detection).
```

</details>

##### EphysPipeline.runSpikeDetection

```matlab
runSpikeDetection(obj, opts)
```

Threshold-detected spikes .mat per dataset (spikesToMat).

Source: [pipeline/@EphysPipeline/runSpikeDetection.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/runSpikeDetection.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Datasets` | `(1,:) double` | `[]` |  |
| `DryRun` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  Detection options come from EphysPipelineConfig.detectOptions, the
  channels from Spikes.Channels (all / manifest exclusions removed / list),
  the sites Spikes.Coincidence compares from the dataset's probe
  (probeFor; without one every copy is kept and the result says so),
  the artifact periods (Spikes.ArtifactMode "erase", the default: erased
  before detection; "reject": the events inside them dropped before the
  coincidence pass) from the manual periods
  plus the cached automatic detection when Artifacts.ApplyToSpikes.
  Output: <Spikes.OutputDir or output folder>/<Name><Suffix>.mat, kept
  when it exists unless Spikes.Overwrite, or Spikes.OverwriteStale and it
  was made with other options than the config's now (existingOutput); a
  dataset another session works on (RunLock) is skipped.

  Options: Datasets (indices), DryRun (log only).
```

</details>

##### EphysPipeline.scriptFileFor

```matlab
file = scriptFileFor(root, name)
```

Where a run saves its script: &lt;ROOT&gt;/pipeline_&lt;NAME&gt;.m.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `root` | `(1,1) string` | *(required)* |  |
| `name` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  NAME, the config name, becomes a MATLAB name: every run of
  characters other than letters, digits and _ is one _, and
  leading / trailing _ go ("" -> "config").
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
run = sortRun(name, res, opts)
```

The LaunchedRuns element for a run launchSorting started.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` |  | *(required)* |  |
| `res` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Queued` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  RUN = EphysPipeline.sortRun(NAME, RES): NAME is the dataset's,
  RES what EphysDataset.launchSorting returned.
  RUN = EphysPipeline.sortRun(NAME, RES, Queued=true) describes a
  run prepared (runKilosort with Launch=false, RES its result) and
  waiting in a queue, for PriorRuns: queued, started NaT.
```

</details>

##### EphysPipeline.stepHash

```matlab
h = stepHash(obj, step, d)
```

A hash of the config options the output of STEP is made with, for dataset D.

Source: [pipeline/@EphysPipeline/stepHash.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/stepHash.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `step` | `(1,1) string` | *(required)* |  |
| `d` | `(1,1) EphysDataset` | *(required)* |  |

<details><summary>Help text</summary>

```text
  H = pipe.stepHash(STEP, D) is EphysPipeline.configHash of this pipeline's
  config. The writers record it as options_hash of the step's Processing
  record (provenanceFor), and outputState compares it with what is recorded.

  See also EphysPipeline.configHash, EphysPipeline.outputState, EphysPipeline.plan.
```

</details>

##### EphysPipeline.transferKey

```matlab
key = transferKey(d)
```

The folder below Transfer.Destination that dataset D's outputs go to.

<details><summary>Help text</summary>

```text
  Its DatasetKey (the recording folder below the project root,
  e.g. "SUBJ-ID-1255/SUBJ-ID-1255_260916_110907"), so the copies
  have the raw data's folders; its Name when the recording is
  the root itself or not below it.
```

</details>

##### EphysPipeline.transferOutputs

```matlab
X = transferOutputs(obj, opts)
```

Copy or move the outputs of the Results rows to Transfer.Destination.

Source: [pipeline/@EphysPipeline/transferOutputs.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/transferOutputs.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Rows` | `(1,:) double` | `1:height(obj.Results)` |  |
| `Close` | `(1,1) logical` | `true` |  |
| `Wait` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  X = pipe.transferOutputs() queues, for every Results row, the files and
  folders it names (Output) on the pipeline's OutputTransfer (Transfer,
  made from the config's Transfer section when there is none or it is
  closed), adds each dataset's manifest, closes the transfer and waits
  for it. run() calls it with Transfer.Enabled; a script that calls the
  step methods one by one calls it last. The Transfer section's Enabled
  is not read here, its Destination must be set.

  Each dataset's files go to <Destination>/<key> (transferKey: its folder
  below the project root, the raw data's subject/session), with their
  paths below its output folder; IfExists decides what happens when that
  folder is already there (OutputTransfer). Which rows count:
    done                       the outputs it wrote
    skipped, output exists     the outputs already there (Overwrite off,
                               Sorting.SkipExisting): still the dataset's
    launched / queued sorting  the sort folder, once the background run
                               has ended (a run that fails is not copied)
  of the steps behavior:file, artifacts (the cache), sorting (the sort
  folder; never the .bin), signals, spikes, export:<format> and
  analysis:<figure> / analysis:report of one dataset. The association and
  pairing rows of the behavior step, the probe check and the analysis
  report over every dataset name nothing to copy. The manifest
  (<Name>_manifest.json, in the recording folder) is copied with them,
  last, and never removed by a move. A sort folder a move took becomes
  the dataset's sorting folder (repointMovedSort).

  Each dataset has one "transfer" result row (Output: its folder in the
  destination), restated as its batches go (OutputTransfer.statusOf).

  Options
    Rows    the Results rows to copy (default all)
    Close   true (default): add the manifests and close the transfer
            (no more batches; a move removes what it copied)
    Wait    true (default): wait until the transfer is done, logging
            where it is every 30 s; after TransferTimeout seconds it
            logs the timeout and returns instead (the transfer goes on
            whenever something polls it)

  See also OutputTransfer, EphysPipeline.run, EphysPipelineConfig.defaults.
```

</details>

##### EphysPipeline.unlockDatasets

```matlab
unlockDatasets(obj)
```

Give up the run locks lockDatasets took.

Source: [pipeline/@EphysPipeline/unlockDatasets.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipeline/unlockDatasets.m)

<details><summary>Help text</summary>

```text
  pipe.unlockDatasets() deletes the run lock of each dataset in
  LockedDatasets (a lock of another process is never touched) and empties
  the list. A sort lock of a background run stays with the run.

  See also EphysPipeline.lockDatasets, RunLock.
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

##### EphysPipeline.writeRunRecord

```matlab
file = writeRunRecord(obj, steps, started, outcome, failure)
```

Write the run record of a run() (see run, file-formats.md).

<details><summary>Help text</summary>

```text
  FILE = pipe.writeRunRecord(STEPS, STARTED, OUTCOME, FAILURE)
  writes <OutputRoot or Root>/pipeline_runs/<runId>_<name>.json:
  schema ephys-pipeline-run/1, the run id, the outcome
  ("finished" | "canceled" | "failed", with the error), when it
  started and finished, the steps, the datasets (key, name,
  tags, folders), the code and
  machine (provenance), the config and the Results rows. A
  record that cannot be written is a warning
  (EphysPipeline:RunRecord), never an error: the run's outputs
  are already on disk.
```

</details>

##### EphysPipeline.writeScript

```matlab
file = writeScript(obj, steps)
```

Save the config's standalone script in the project root.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `steps` | `(1,:) string` | `obj.Config.enabledSteps()` |  |

<details><summary>Help text</summary>

```text
  FILE = pipe.writeScript(STEPS) writes <Root>/pipeline_<name>.m
  (scriptFileFor): EphysPipelineScript.standalone of the config,
  every setting written out, so the file holds what the run
  used even when the config is not saved to a file. run()
  calls it before the first step when Project.SaveScript is on
  (not for a dry run). Its header names the run ("% Saved by
  EphysPipeline.run, run <runId>": the id the run record and
  every output of the run carry; called outside a run, "% Saved
  by EphysPipeline.writeScript, outside a run"). STEPS are the
  steps of that run, and when they are not the config's enabled
  steps the header says so (the script runs the enabled steps).
  Each run replaces the file writeScript saved before; a file of
  that name it did not save (no "% " + ScriptMarker line in its
  header) is left as it is (warning EphysPipeline:ScriptExists).
  A script that cannot be written is a warning
  (EphysPipeline:Script), never an error. FILE is "" when
  nothing was saved.
```

</details>
