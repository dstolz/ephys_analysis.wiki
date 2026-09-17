`EphysPipeline` runs a [config](Pipeline-Configs) over a project's datasets. It is the same runner the GUI uses, so a run from a script does exactly what the **Run** tab does.

```matlab
cfg  = EphysPipelineConfig.load("D:\EPHYS\my_pipeline.json");
pipe = EphysPipeline(cfg);      % scans cfg.Project.Root and restores every manifest
disp(pipe.plan())               % what would happen; writes nothing
R = pipe.run();                 % run the enabled steps, in order
```

## Building a pipeline

```matlab
pipe = EphysPipeline(cfg);                          % scan the config's root, refresh metadata + manifests
pipe = EphysPipeline(cfg, Project=P);               % reuse a project you already scanned
pipe = EphysPipeline(cfg, Project=P, Refresh=false) % ... and skip the refresh
```

Construction pushes the config's shared settings onto every dataset (Python, SpikeInterface and artifact settings, trial-pairing settings, the output folder, the name pattern and the dataset key) and works out the selected datasets. It never touches per-recording state from the manifest: probe, excluded channels, manual artifact periods, sorted-output folder or behavior file. Assigning `pipe.Config = cfg2` redoes both.

| Property | Contents |
| --- | --- |
| `Config`, `Project` | the config and the project it runs on |
| `DatasetIdx` | indices of the selected datasets |
| `Results` | table of results: `Step`, `Dataset`, `Status`, `Message`, `Output`, `Seconds` |
| `LaunchedRuns` | background Kilosort4 runs started by this pipeline |
| `ProgressFcn`, `LogFcn`, `CancelRequested` | progress, logging and cancellation |

## Planning

```matlab
T = pipe.plan();                       % every enabled step
T = pipe.plan(Steps="signals");        % one step
blocking = T(startsWith(T.Status, ["error" "duplicate"]), :);
```

`plan` writes nothing and returns `Step`, `Dataset`, `Key`, `Output`, `Status`, `Note`. Any row whose status starts with `error` or `duplicate` stops `run` with `EphysPipeline:PlanInvalid`; a config with validation errors stops it earlier with `EphysPipeline:ConfigInvalid`. The statuses are listed on the [Run tab](Run-and-Flow-Tabs#the-plan) page.

## Running

```matlab
R = pipe.run();                                   % every enabled step
R = pipe.run(Steps=["signals" "spikes"]);         % only these, even if disabled in the config
R = pipe.run(DryRun=true);                        % see below
```

`run` validates, plans and then runs each step in order: `probe`, `behavior`, `artifacts`, `sorting`, `signals`, `spikes`, `export`. An error on one dataset is recorded in `Results` and the run continues with the next.

`DryRun=true` makes the sorting, signals, spikes and export steps report what they would write. The probe, behavior and artifacts steps still run normally, so they still update manifests, write `<Name>_behavior.mat` and fill the artifact cache.

Each step is also a method, which runs even when the step is disabled in the config:

```matlab
pipe.checkProbes();
pipe.checkBehavior();
pipe.runArtifacts();
pipe.runSorting();
pipe.runSignals();
pipe.runSpikeDetection();
pipe.runExport();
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

Statuses are `done`, `skipped`, `dry run`, `launched`, `error` and `cancelled`, plus the step-specific ones for `probe`, `behavior` and `behavior:pairing` listed on the [Run tab](Run-and-Flow-Tabs#progress-and-results) page. Signals gives one row per file written, Export one per format (`export:chronux`, `export:fieldtrip`).

Where a step writes for a dataset:

```matlab
d = pipe.Project.Datasets(1);
pipe.outputPathFor("signals", d)          % one path per output file
pipe.outputPathFor("export:chronux", d)
out = pipe.outputsFor(d);                 % a DatasetOutputs that also searches the config's step folders
```

## Progress, logging and cancelling

```matlab
pipe.LogFcn = @(msg) fprintf("%s | %s\n", datetime("now"), msg);   % default: fprintf
pipe.ProgressFcn = @(evt) fprintf("%s %s %d/%d\n", evt.step, evt.dataset, evt.done, evt.total);
R = pipe.run();
```

The progress event has `step`, `dataset`, `index`, `count`, `done`, `total` and `message`. Throwing from `ProgressFcn` stops the run, which is how the GUI's **Cancel** button works:

```matlab
pipe.ProgressFcn = @(evt) assert(~myStopFlag(), "stop");   % any error stops the run
```

`pipe.cancel()` from another callback makes the next progress notification throw `EphysPipeline:Cancelled`. The dataset in flight is marked `cancelled` and its output is not written (outputs are written atomically), the rest of that step's datasets are marked `cancelled`, and later steps do not run. `run` still returns its results.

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

**Sort in the background, then finish later.** Sorted units cannot be used in the same run as a background sorting launch. Sort first:

```matlab
cfg.Sorting.Enabled = true;  cfg.Sorting.Execution = "background";
pipe = EphysPipeline(cfg);
pipe.run(Steps="sorting");
disp(pipe.LaunchedRuns)        % Name, statusFile, resultsDir, logFile
```

Then, once the status files report `done`, run the steps that consume the units:

```matlab
pipe = EphysPipeline(EphysPipelineConfig.load("pipeline.json"));
pipe.run(Steps=["spikes" "export"]);
```

With `Sorting.Execution = "blocking"` one run can do everything, because each dataset finishes sorting before the next step starts.

**Only datasets that lack an output:**

```matlab
T = pipe.plan(Steps="signals");
todo = unique(T.Key(T.Status == "ready"));
cfg2 = pipe.Config;  cfg2.Project.Selection = "list";  cfg2.Project.Datasets = todo.';
EphysPipeline(cfg2).run(Steps="signals");
```

## Generated scripts

`EphysPipelineScript` writes a `.m` file that reproduces a config's run. The GUI's **File → Generate script** calls the same functions.

```matlab
txt = EphysPipelineScript.compact(cfg, ConfigFile="D:\EPHYS\pipeline.json", File="run_1255.m");
txt = EphysPipelineScript.standalone(cfg, File="run_1255_standalone.m");
```

| Form | What it contains | Use it when |
| --- | --- | --- |
| **compact** | loads the JSON config, builds an `EphysPipeline`, prints the plan, then one `pipe.<step>()` call per step (disabled steps commented out), with override hints | you want a runnable record of a run and keep the config file next to it |
| **standalone** | every parameter written out as MATLAB literals, in `%%` sections; builds the project, selects datasets by key and calls `EphysDataset` methods directly. It never mentions `EphysPipeline`, and the config JSON is embedded in the header comment | you want to see exactly what a run does, or a starting point to edit |

Both produce the same output files. Two things to know about the standalone form: it still calls `EphysPipelineConfig` helpers to turn settings into method options, and its behavior section loads and saves the Epsych2 session but does **not** pair trials. Use the pipeline, or `ds.pairTrials`, when you need the pairing columns ([Behavior and trial pairing](Behavior-and-Trial-Pairing)).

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

More: [API: EphysPipeline](API-EphysPipeline), [API: EphysPipelineScript](API-EphysPipelineScript), [Loading outputs](Loading-Outputs).
