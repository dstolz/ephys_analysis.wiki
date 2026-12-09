`EphysPipeline` runs a [config](Pipeline-Configs) over a project's datasets. It is the same runner the GUI uses, so a run from a script does exactly what the **Run** tab does.

```matlab
cfg  = EphysPipelineConfig.load("D:\EPHYS\my_pipeline.json");
pipe = EphysPipeline(cfg);      % scans cfg.Project.Root and restores the selected datasets' manifests
disp(pipe.plan())               % what would happen; writes nothing
R = pipe.run();                 % run the enabled steps, in order
```

<!-- toc -->
**Contents**

- [Building a pipeline](#building-a-pipeline)
- [Planning](#planning)
- [Running](#running)
  - [Reading the results](#reading-the-results)
- [Progress, logging and canceling](#progress-logging-and-canceling)
- [Run records and the saved script](#run-records-and-the-saved-script)
- [Copying the outputs elsewhere](#copying-the-outputs-elsewhere)
- [The Analysis step](#the-analysis-step)
- [Batch recipes](#batch-recipes)
- [Generated scripts](#generated-scripts)
- [A complete script](#a-complete-script)

<!-- /toc -->

## Building a pipeline

```matlab
pipe = EphysPipeline(cfg);                          % scan the config's root, refresh the selected datasets' metadata + manifests
pipe = EphysPipeline(cfg, Project=P);               % reuse a project you already scanned
pipe = EphysPipeline(cfg, Project=P, Refresh=false) % ... and skip the refresh
```

Construction scans `Project.Root` (every sub-folder, or only one level with `Project.Recursive = false`, using the `Acquisition` reader options), pushes the config's shared settings onto every dataset (Python, the sorter (`Sorting.Sorter`, whose run folder is the dataset's sorted output), where the sorting `.bin` goes (`Sorting.BinDir`), the artifact settings and the common reference of the `Reference` section, trial-pairing and line-naming settings, the reader options, the output folder, the name pattern and the dataset key), works out the selected datasets and refreshes them (headers and manifests; with `Project.AutoTag` on, a dataset found for the first time also takes `Project.NewDatasetTags`). It never touches per-recording state from the manifest: probe, excluded channels, bad channels, tags already set, dataset variables, manual artifact periods, sorted-output folder or behavior file. Assigning `pipe.Config = cfg2` redoes the push and the selection, but not the scan: a changed `Acquisition` section can change which folders are datasets (Open Ephys recording modes), so build a new pipeline after changing it.

| Property | Contents |
| --- | --- |
| `Config`, `Project` | the config and the project it runs on |
| `DatasetIdx` | indices of the selected datasets |
| `Results` | table of results: `Step`, `Dataset`, `Status`, `Message`, `Output`, `Seconds` |
| `LaunchedRuns` | background sorting runs (Kilosort4 or a SpikeInterface sorter) started by this pipeline (`Name`, `statusFile`, `resultsDir`, `logFile`, `logPos`, `done`, `device`, `started`, `queued`) |
| `LaunchFcn` | called as `LaunchFcn(run)` with each background run as it starts |
| `PriorRuns` | background runs started elsewhere (same shape as `LaunchedRuns`, queued ones included); while they are going they take slots of `Sorting.MaxConcurrent`, and a dataset with a run there that is queued or going is not sorted again |
| `QueueFcn` | when set, background runs are not started by the sorting step but handed over prepared, as `QueueFcn(d, res)` ([below](#batch-recipes)) |
| `SortingWaiting` | how many datasets the sorting step has still to start |
| `RunRecordFile`, `ScriptFile` | the run record and the pipeline script the last `run()` wrote (`""` when none; [below](#run-records-and-the-saved-script)) |
| `Transfer`, `TransferFcn`, `TransferWait`, `TransferTimeout` | the `OutputTransfer` copying the last run's outputs, a function called with it as it is made, whether `run()` waits for it, and for how long at most (86400 s) ([below](#copying-the-outputs-elsewhere)) |
| `LockedDatasets` | the datasets whose run lock the running `run()` holds ([below](#planning)); empty outside `run()` |
| `ProgressFcn`, `LogFcn`, `CancelRequested` | progress, logging and cancellation |

## Planning

```matlab
T = pipe.plan();                       % every enabled step
T = pipe.plan(Steps="signals");        % one step
blocking = T(startsWith(T.Status, ["error" "duplicate"]), :);
```

`plan` writes nothing and returns `Step`, `Dataset`, `Key`, `Output`, `Status`, `Note`. Any row whose status starts with `error` or `duplicate` stops `run` with `EphysPipeline:PlanInvalid`; a config with validation errors stops it earlier with `EphysPipeline:ConfigInvalid`. `T = pipe.checkRun()` makes these same checks (validate, log the warnings, plan, raise either error) and returns the plan. The statuses are listed on the [Run tab](Run-and-Flow-Tabs#the-plan) page.

A Signals, Spikes or Export output that exists is `exists: up to date` when it was made with the options the config holds now, and `exists: stale (options changed)` when the config, or what the step reads of the dataset (the reference, the channels left out, the artifact periods, the probe), changed since. Either is kept unless `Overwrite` is on, and `OverwriteStale` writes a stale one again ([Pipeline configs](Pipeline-Configs#signals)). A sort that exists is kept while `Sorting.SkipExisting` is on (the default), stale or not.

**Two sessions on one dataset.** A run holds a lock on each selected dataset while it writes (`<Name>_run.lock.json` in its output folder; a sort holds `<Name>_sort.lock.json`). The steps that write skip a dataset another MATLAB or another machine is working on, with the reason, and the plan lists it as `skip: in use by another session`. `pipe.inUse(d)` says why a dataset cannot be written now (`""` when it can); [`RunLock`](API-RunLock) has the rest.

## Running

```matlab
R = pipe.run();                                   % every enabled step
R = pipe.run(Steps=["signals" "spikes"]);         % only these, even if disabled in the config
R = pipe.run(DryRun=true);                        % see below
```

`run` validates, plans and then runs each step in order: `probe`, `behavior`, `artifacts`, `sorting`, `signals`, `spikes`, `export`, `analysis`. An error on one dataset is recorded in `Results` and the run continues with the next.

`DryRun=true` runs every step with `DryRun`: nothing is written (no manifest, artifact cache, behavior or output file, no run record or script, nothing copied), no artifact detection reads the recording, and each step records `dry run` rows saying what it would do. The sorting step writes only its `settings.json` and `run_ks4.py`, into `kilosort4\dryrun` (with a SpikeInterface sorter, `settings.json`, `si_params.json` and `run_si.py` into `si_<sorter>\dryrun`), never over the files of a run already there.

Each step is also a method, which runs even when the step is disabled in the config. Call `checkRun()` first for the checks `run()` makes:

```matlab
pipe.checkRun();
pipe.checkProbes();
pipe.checkBehavior();
pipe.runArtifacts();
pipe.runSorting();
pipe.runSignals();
pipe.runSpikeDetection();
pipe.runExport();
pipe.runAnalysis();
pipe.runSignals(Datasets=[1 3], DryRun=true);   % a subset of the selected datasets
```

`Results` accumulates across calls; `pipe.reset()` clears it.

### Reading the results

```matlab
R = pipe.run();
summary(categorical(R.Status))
failed = R(R.Status == "error", :);
disp(failed(:, ["Step" "Dataset" "Message"]))
```

Statuses are `done`, `skipped`, `dry run`, `launched`, `queued`, `error`, `canceled` and `not run`, plus the step-specific ones for `probe`, `behavior` and `behavior:pairing` listed on the [Run tab](Run-and-Flow-Tabs#progress-and-results) page (`behavior` rows can also be `behavior file missing`, or `no session` with `Behavior.Search` off; `behavior:pairing` rows are `approved`, `auto-approved`, `needs review`, `count mismatch` or `no trial line`). A canceled dataset's message says `not run` when the cancel came before it started. Signals gives one row per file written, Behavior up to four (`behavior`, `behavior:pairing`, `behavior:file`, and `behavior:derived` for a [derived event](Pipeline-Configs#derived-events) a session cannot meet), Export one per format (`export:nwb`), Analysis one per dataset and figure (`analysis:<figure id>`) plus one `analysis:report` row per report, and Transfer one `transfer` row per dataset.

Where a step writes for a dataset:

```matlab
d = pipe.Project.Datasets(1);
pipe.outputPathFor("signals", d)          % one path per output file
pipe.outputPathFor("sorting", d)          % the run folder of the config's sorter: kilosort4, or si_<sorter>
pipe.outputPathFor("spikes", d)           % <Name>_spikes.mat
pipe.outputPathFor("export:nwb", d)       % <Name>.nwb
pipe.outputPathFor("behavior", d)         % <Name>_behavior.mat
out = pipe.outputsFor(d);                 % a DatasetOutputs that also searches the config's step folders
```

## Progress, logging and canceling

```matlab
pipe.LogFcn = @(msg) fprintf("%s | %s\n", datetime("now"), msg);   % default: fprintf
pipe.ProgressFcn = @(evt) fprintf("%s %s %d/%d\n", evt.step, evt.dataset, evt.done, evt.total);
R = pipe.run();
```

The progress event has `step`, `dataset`, `index`, `count`, `done`, `total` and `message`:

| Field | Meaning |
| --- | --- |
| `step` | the step name, `probe` … `analysis` |
| `dataset`, `index`, `count` | the dataset and its place in the step's selection; `dataset = ""` and `index = 0` when the step is starting |
| `done`, `total` | how far that dataset is, as a fraction `done / total` |
| `message` | what is being done (`starting`, `detecting: <file>`, `nwb: exporting`, …) |

A step is therefore `(max(index, 1) − 1 + done / total) / count` done, and that fraction only grows while the step runs. `run()` sends one `"starting"` event as each step begins, so even a step that reports nothing else is seen to start, and every step reports each dataset as it begins it. Artifact detection that Sorting, Signals or Spikes needs (no valid cache) reports as that step, filling the first half of the dataset's share. Export reports as `export`, its formats sharing each dataset's share; the result rows stay `export:<format>`.

Throwing from `ProgressFcn` stops the run, which is how the GUI's **Cancel** button works:

```matlab
pipe.ProgressFcn = @(evt) assert(~myStopFlag(), "stop");   % any error stops the run
```

`pipe.cancel()` from another callback makes the next progress notification throw `EphysPipeline:Canceled`. The dataset in flight is marked `canceled` and its output is not written (outputs are written atomically), the rest of that step's datasets are marked `canceled`, and later steps do not run. `run` still returns its results.

## Run records and the saved script

Every file a run writes records how it was made: the code version (the release, the git commit and whether the checkout had uncommitted changes), MATLAB, host, user, the config and the run's id (`pipe.provenance()`, made by `ephysProvenance`). The `.mat` outputs keep it in their `conversion` or `export` struct, the JSON ones (the `.bin` sidecar, `settings.json`) as an object ([File formats](File-Formats#provenance)). A step method called on its own records the config but no run id. Each dataset's manifest also keeps the options every output was made with (its `processing` block, `ds.Processing`), written after each output.

When a `run()` ends, finished, canceled or failed (not a dry run), it writes a run record, `<OutputRoot or Root>/pipeline_runs/<runId>_<name>.json`: the steps, the datasets (with their tags and their variables' values), the config, the code and machine, and every `Results` row ([File formats](File-Formats#run-records)). `pipe.RunRecordFile` names it, and the log ends with `Run record: <file>`. A record that cannot be written is only a warning (`EphysPipeline:RunRecord`).

With `Project.SaveScript` on (the default), a run first saves the config's [standalone script](#generated-scripts) as `<Root>/pipeline_<name>.m` (`pipe.ScriptFile`), so the project holds what the run used even when the config was never saved to a file. Its header names the run. Each run replaces the script the previous run saved, so copy it to keep your edits; a file of that name that no run saved is left alone (warning `EphysPipeline:ScriptExists`). `pipe.writeScript()` saves it outside a run.

```matlab
R   = pipe.run();
rec = readJsonFile(pipe.RunRecordFile);            % what the run did: rec.outcome, rec.steps, rec.results, rec.datasets, ...
cfg = EphysPipelineConfig.fromStruct(rec.config);  % the config it used
```

**The lab database.** With the optional [lab database](Lab-Database) turned on on this computer, each step that writes files also records what it read and wrote, as it writes, in a local outbox; a step that fails is recorded as failed. Nothing is sent while the run goes; at its end the run sends what it can for up to 10 s (the log says `Lab database: N record(s) sent, ...`) and the rest goes later. The run record's `labEvents` lists the records the run wrote. With the database off, or out of reach, a run is exactly as before.

## Copying the outputs elsewhere

The config's `Transfer` section ([Pipeline configs](Pipeline-Configs#copying-the-outputs-elsewhere-transfer)) copies, or moves, each dataset's outputs to `<Destination>/<dataset key>` in the background, for instance from a fast local disk to the share where the analysis happens (Windows only; robocopy does the copying outside MATLAB).

```matlab
cfg.Transfer.Enabled     = true;
cfg.Transfer.Destination = "S:\ANALYSIS\EXTRACT";
cfg.Transfer.When        = "step";          % each output as soon as its step has written it
cfg.Transfer.IfExists    = "version";       % an earlier copy stays: this run's go to <session>_v2
R = EphysPipeline(cfg).run();               % waits for the copies at the end (TransferWait)
R(R.Step == "transfer", :)                  % one row per dataset: Output is its folder at the destination
```

What is copied is the output of each `done` row (and each `skipped` one whose output is already there): the behavior file, the artifact cache, the sort folder (never the `.bin`), the signals, the spikes file, the NWB file and the analysis figures and per-dataset reports; each dataset's manifest goes last. A background sort is copied once it has finished. A file keeps its path below the dataset's output folder. With `IfExists = "version"` (the default) a destination folder that already holds something is left as it is and the new copy goes to `<key>_v2`, `_v3`, ...; a dataset's version folder still reads as that dataset (`EphysProject`, `DatasetOutputs`). `Method = "move"` removes the copied files here once the run is over (the manifest stays), and a sort folder that was moved becomes the dataset's sorting folder, so the units are read at the destination from then on. Each copy is checked against its source (size and time; `Verify = "hash"` adds a SHA-256). With the [lab database](Lab-Database) on, each copy is recorded as a copy of the step's file, and a move always checks by SHA-256 and removes a source only once its copy is recorded.

Set `pipe.TransferWait = false` to let `run()` return while the copies go on, and follow them with `pipe.Transfer.progress()`, `pipe.Transfer.poll()` and `pipe.Transfer.wait()`. A script that calls the step methods one by one copies what they wrote with `pipe.transferOutputs()` at the end. `OutputTransfer` also works on its own, for any files:

```matlab
X = OutputTransfer("S:\backup", Method="copy", IfExists="version", Verify="size");
X.add("SUBJ1/SUBJ1_260101_120000", ["D:\out\rec\rec_spikes.mat" "D:\out\rec\kilosort4"], ...
    Base="D:\out\rec", Dataset="rec", Label="outputs");
X.close();       % no more batches (a move removes what it copied from now on)
X.wait();        % poll until done; X.poll() advances without waiting
disp(X.table())  % Key, Dataset, Label, State, Message, DestDir, Files, Bytes
```

Every method and property is in [API: OutputTransfer](API-OutputTransfer).

## The Analysis step

The last step runs an [analysis config](Analysis-Configs) over the selected datasets: it draws the config's figures for each dataset and writes the report. The file is read when the step runs, so what the [analysis app](Analysis-App) (`EphysFigGenApp`) saved last is what runs. The repository's `analysis` folder must be on the path (`addpath_nogit` adds it).

```matlab
cfg.Analysis.Enabled    = true;
cfg.Analysis.ConfigFile = "D:\EPHYS\analysis_config.json";   % read when the step runs
cfg.Analysis.Figures    = true;                              % write the figure files
cfg.Analysis.Report     = true;                              % write the report
R = EphysPipeline(cfg).run(Steps="analysis");
R(startsWith(R.Step, "analysis"), ["Step" "Dataset" "Status" "Message"])
```

The config's own `Source` is replaced by the pipeline's project and selection; where and how the figures and the report are written is the analysis config's `Export` and `Report` sections. Figures of sorted units cannot run in the same run as a background sort (`validate` says so). From a script of your own, [Analysis scripting](Analysis-Scripting) runs the same config without the pipeline.

## Batch recipes

**Several subjects, one template config:**

```matlab
base = EphysPipelineConfig.load("C:\src\ephys_analysis\pipeline\pipeline_configs\H64LP_4x16.json");
subjects = ["SUBJ-ID-1255" "SUBJ-ID-1301"];
allResults = [];
for s = subjects
    cfg = base;
    cfg.Name         = s;
    cfg.Project.Root = fullfile("D:\EPHYS", s);
    cfg.Signals.Enabled = true;  cfg.Spikes.Enabled = true;
    pipe = EphysPipeline(cfg);
    R = pipe.run();
    R.Subject = repmat(s, height(R), 1);
    allResults = [allResults; R];          %#ok<AGROW>
end
writetable(allResults, "D:\EPHYS\run_log.csv");
```

**Tag the datasets of a run.** Tags are metadata for filtering in the apps and the dataset browser. Give every new dataset a tag as it is found, or tag the selection after the scan; a [dataset variable](Working-with-Datasets#dataset-variables) records a value of your own the same way:

```matlab
cfg.Project.AutoTag = true;  cfg.Project.NewDatasetTags = "2025-cohort";   % datasets found for the first time
pipe = EphysPipeline(cfg);
for d = pipe.Project.Datasets(pipe.DatasetIdx)
    d.Tags = TagSet.add(d.Tags, "preprocessed");
    d.writeManifest();
    writeManifestVariables(d, Name="cohort", Value=3);   % beside the tags, in every output written after
end
```

**Sort in the background, then finish later.** Sorted units cannot be used in the same run as a background sorting launch: `validate` refuses a config that sorts in the background and exports units (`Export.IncludeUnits`) or plots them in the Analysis step, whichever `Steps` a run is given. Sort first:

```matlab
cfg.Sorting.Enabled = true;  cfg.Sorting.Execution = "background";
cfg.Sorting.MaxConcurrent = 2;                  % two Kilosort4 runs at once ...
cfg.Sorting.Devices = ["cuda:0" "cuda:1"];      % ... each on its own GPU
cfg.Export.Enabled = false;                     % the units do not exist yet
pipe = EphysPipeline(cfg);
pipe.run(Steps="sorting");     % returns once the last dataset has started
disp(pipe.LaunchedRuns)        % Name, statusFile, resultsDir, logFile, device, ...
```

The sorting step writes each dataset's run files first (the `.bin` in its output folder, or in `Sorting.BinDir`; `settings.json` and `run_ks4.py` in its `kilosort4` folder, or `settings.json`, `si_params.json` and `run_si.py` in `si_<sorter>` for a SpikeInterface sorter), then waits for one of the `MaxConcurrent` slots: a slot frees when a run's `ks4_status.json` (`si_status.json`) says it is done or failed, or its process exited without one (`ks4_exit.txt`). Runs of either sorter take the same slots, and a dataset with a run of either kind queued or going is skipped. A SpikeInterface run gets the cores divided among the runs at once instead of a GPU; a Kilosort4 run gets the listed GPU that the fewest running runs use. With two or more runs at once and no more than one device listed, every run goes on the same GPU, where together they can run out of its memory; `validate` warns (not for `cpu`). `EphysDataset.sortRunState(statusFile)` tells how a run stands (`"running"`, `"done"`, `"error"` or `"canceled"`), `EphysDataset.stopSortRun(statusFile)` stops one, and the pipeline's `updateResult` restates a row once a run has ended. To have something else start the runs (as the app's **Queue the waiting runs** does), set `pipe.QueueFcn = @(d, res) ...`: the step then only writes the run files and hands each prepared `res` over, with the row `queued`; start it with `d.launchSorting(res, Wait=false, Device=...)` when a slot is free ([`sortingSlot`](API-Functions#sortingslot) checks without waiting). The app keeps such a queue, and follows the runs still going, across a restart ([Queued sorting runs](Run-and-Flow-Tabs#queued-sorting-runs)); a script passes runs it did not start as `pipe.PriorRuns` so they count against the slots. With `Transfer` on, a sort that is still going is copied once its status file says it has finished.

Then, once the status files report `done`, run the steps after it, Export reading the units:

```matlab
cfg.Sorting.Enabled = false;   cfg.Export.Enabled = true;
pipe = EphysPipeline(cfg);
pipe.run(Steps=["signals" "spikes" "export"]);
```

With `Sorting.Execution = "blocking"` one run can do everything, because each dataset finishes sorting before the next step starts.

**Only datasets that lack an output:**

```matlab
T = pipe.plan(Steps="signals");
todo = unique(T.Key(T.Status == "ready"));
cfg2 = pipe.Config;  cfg2.Project.Selection = "list";  cfg2.Project.Datasets = todo.';
EphysPipeline(cfg2).run(Steps="signals");
```

**Assign probes by subject rule from a script** (what the probe check does with `Probe.AutoAssign`):

```matlab
T = EphysPipeline.assignProbeRules(pipe.Project.Datasets, cfg.Probe.RuleSubjects, cfg.Probe.RuleProbes, DryRun=true);   % what would be assigned
T = EphysPipeline.assignProbeRules(pipe.Project.Datasets, cfg.Probe.RuleSubjects, cfg.Probe.RuleProbes);                % assign and save the manifests
```

A dataset's own probe is never replaced (`Overwrite=true` does). `pipe.probeFor(d)` gives the probe a dataset is used with (its own, else a matching rule's, else the default) and where it came from.

## Generated scripts

`EphysPipelineScript` writes a `.m` file that reproduces a config's run. The GUI's **File → Generate script** calls the same functions, and every `run()` saves the standalone form as `<Root>/pipeline_<name>.m` while `Project.SaveScript` is on ([above](#run-records-and-the-saved-script)).

```matlab
txt = EphysPipelineScript.compact(cfg, ConfigFile="D:\EPHYS\pipeline.json", File="run_1255.m");
txt = EphysPipelineScript.standalone(cfg, File="run_1255_standalone.m");
```

| Form | What it contains | Use it when |
| --- | --- | --- |
| **compact** | loads the JSON config, builds an `EphysPipeline`, calls `checkRun()` (a config error or a blocking plan row stops the script) and prints the plan, then one `pipe.<step>()` call per step (disabled steps commented out), with override hints, and `pipe.transferOutputs()` at the end | you want a runnable record of a run and keep the config file next to it |
| **standalone** | every parameter written out as MATLAB literals, in `%%` sections; builds the project (with the config's `Recursive` and reader options), selects datasets by key, pushes the artifact settings with the common reference and the trial settings onto them, and calls `EphysDataset` methods directly (the probe rules through `EphysPipeline.assignProbeRules` when `Probe.AutoAssign` is on; the behavior step's matching, trial pairing and auto-approval as `checkBehavior` does them; `runKilosort` or, with a SpikeInterface sorter, `runSpikeInterface`, with background runs going `Sorting.MaxConcurrent` at a time over `Sorting.Devices` with `Launch=false`, `waitForSortingSlot` and `launchSorting`; the `exportNWB` call, on inputs read once per dataset; the Analysis step's config carried as its JSON and run with `EphysAnalysisRunner`; an `OutputTransfer` section at the end when `Transfer` is on). Apart from a few static helpers (the probe rules, a moved sort folder) it never calls `EphysPipeline`, and the config JSON is embedded in the header comment | you want to see exactly what a run does, or a starting point to edit |

Both produce the same output files. Things to know about the standalone form: it still calls `EphysPipelineConfig` helpers to turn settings into method options; it leaves out the runner's plan checks and its cache of artifact detections, so each step that needs the automatic detection runs it again; Signals, Spikes and Export keep or write again an output by the runner's rule (`Overwrite`, `OverwriteStale`) and record the same options hash, so a script run and a pipeline run judge each other's files as up to date or stale; and its outputs record the code version but not the config or a run id.

## A complete script

```matlab
addpath_nogit('C:\src\ephys_analysis');

cfg = EphysPipelineConfig.load("D:\EPHYS\SUBJ-ID-1255\pipeline.json");
cfg.Project.OutputRoot = "D:\EPHYS\out";
cfg.Parallel.Enabled   = true;

issues = cfg.validate();
if any(issues.Severity == "error")
    disp(issues(issues.Severity == "error", :));
    error("Fix the config first.");
end

pipe = EphysPipeline(cfg);
pipe.LogFcn = @(m) fprintf("%s\n", m);
T = pipe.plan();
fprintf("%d row(s) planned, %d blocking\n", height(T), nnz(startsWith(T.Status, ["error" "duplicate"])));

R = pipe.run();
disp(R(R.Status ~= "done", :));

out = pipe.outputsFor(pipe.Project.Datasets(1));
disp(out.inventory())
```

More: [API: EphysPipeline](API-EphysPipeline), [API: EphysPipelineScript](API-EphysPipelineScript), [API: OutputTransfer](API-OutputTransfer), [Loading outputs](Loading-Outputs).
