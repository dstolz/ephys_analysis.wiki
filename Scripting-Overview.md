Everything the GUI does can be scripted, and the GUI itself is only a front end for the same classes. This page is the map: the object model, the four ways to run a pipeline, and the conventions every part of the code follows.

```matlab
addpath_nogit('C:\src\ephys_analysis')   % once per MATLAB session (adds the repo and its subfolders)
```

## The object model

```mermaid
flowchart TD
    CFG["EphysPipelineConfig<br/>value class, JSON<br/>every step's settings"]
    PIPE["EphysPipeline<br/>plan / run / cancel"]
    PRJ["EphysProject<br/>many recordings under a root"]
    DS["EphysDataset<br/>one recording"]
    RD["EphysReader<br/>IntanReader · OpenEphysReader · TDTReader · BinaryReader"]
    OUT["DatasetOutputs<br/>the files a dataset produced"]
    CX["ChronuxDataset"]
    FT["FieldTripExport"]
    KX["KCSDExport"]
    APP["EphysPipelineApp<br/>GUI"]
    SCR["EphysPipelineScript<br/>generated .m scripts"]
    DG["PipelineDiagram<br/>a config as an HTML diagram"]
    ANA["analysis/<br/>EphysAnalysisConfig · Runner · App"]
    APP --> CFG
    SCR -.generates.-> PIPE
    CFG --> PIPE
    CFG --> DG
    PIPE --> PRJ
    PRJ --> DS
    DS --> RD
    DS --> OUT
    DS --> CX
    DS --> FT
    DS --> KX
    OUT --> ANA
```

| Class | Kind | Use it for |
| --- | --- | --- |
| [`EphysPipelineConfig`](API-EphysPipelineConfig) | value | every setting of every step, saved as JSON |
| [`EphysPipeline`](API-EphysPipeline) | handle | running a config over a project: `plan`, `run`, per-step methods, progress, cancel, run records |
| [`EphysProject`](API-EphysProject) | handle | finding recordings under a root, refreshing metadata and manifests, dataset keys |
| [`EphysDataset`](API-EphysDataset) | handle | one recording: reading, the common reference, filtering, artifacts, spike detection, sorting (Kilosort4, or a SpikeInterface sorter), unit quality, derived signals, exports, its manifest |
| [`EphysReader`](API-Readers) and its subclasses | handle | the acquisition layer: Intan RHD, Open Ephys GUI sessions (Binary, Open Ephys and NWB formats), TDT Synapse blocks, the universal binary format, or your own |
| [`DatasetOutputs`](API-DatasetOutputs) | handle | finding and loading a dataset's processed files |
| [`DatasetTracker`](API-DatasetTracker) | handle | a read-only inventory of a folder: recordings, probes, `.bin` files, sort runs (Kilosort4 and SpikeInterface) |
| [`ChronuxDataset`](API-ChronuxDataset) | handle | handing data to Chronux functions |
| [`FieldTripExport`](API-FieldTripExport) | static | building FieldTrip structures |
| [`KCSDExport`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@KCSDExport/KCSDExport.m) | static | building kCSD-python inputs (electrode positions and LFP) |
| [`EphysPipelineScript`](API-EphysPipelineScript) | static | generating scripts from a config |
| [`PipelineDiagram`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@PipelineDiagram/PipelineDiagram.m) | static | drawing a config as an HTML page, the app's Diagram tab without the app ([Pipeline configs](Pipeline-Configs#drawing-a-config)) |
| [`EphysAnalysisConfig`](API-EphysAnalysisConfig), [`EphysAnalysisRunner`](API-EphysAnalysisRunner), [`EphysAnalysisScript`](API-EphysAnalysisScript) | value / handle / static | quick-look figures and reports drawn from the pipeline's outputs (the `analysis/` folder; [Analysis scripting](Analysis-Scripting)) |

## Four ways to run the same processing

### 1. A saved config, headless

The most common: set everything up once in the GUI, save the config, then run it from a script or on another machine.

```matlab
cfg  = EphysPipelineConfig.load("D:\EPHYS\my_pipeline.json");
cfg.Project.Root = "D:\EPHYS\SUBJ-ID-1255";      % override anything you like
pipe = EphysPipeline(cfg);
disp(pipe.plan())                                 % what would happen; writes nothing
R = pipe.run();                                   % every enabled step, in order
```

Each run also leaves a record of itself: a run record in `pipeline_runs/` under the output root (else the project root), and, while `Project.SaveScript` is on, the config written out as a standalone script, `<Root>/pipeline_<name>.m` ([Run records and the saved script](Running-Pipelines-from-Scripts#run-records-and-the-saved-script)).

### 2. A config built in code

No GUI at any point:

```matlab
cfg = EphysPipelineConfig();
cfg.Name                = "LFP + spikes";
cfg.Project.Root        = "D:\EPHYS\SUBJ-ID-1255";
cfg.Project.OutputRoot  = "D:\EPHYS\out";
cfg.Reference.Mode      = "cmr";  % common median reference, for every step that reads the recording
cfg.Signals.Enabled     = true;
cfg.Spikes.Enabled      = true;   % threshold detection; sorted units stay in the sorting folder
cfg.Export.Enabled      = true;   cfg.Export.Formats = ["chronux" "fieldtrip" "epochs"];
cfg = cfg.save("D:\EPHYS\out\lfp_spikes.json");
R = EphysPipeline(cfg).run();
```

See [Pipeline configs](Pipeline-Configs) for every section and field.

### 3. A generated script

**File → Generate script** in the GUI, or:

```matlab
EphysPipelineScript.compact(cfg, ConfigFile="D:\EPHYS\out\lfp_spikes.json", File="run_1255.m");
EphysPipelineScript.standalone(cfg, File="run_1255_standalone.m");
```

The *compact* script loads the config, makes `run()`'s checks and calls each step. The *standalone* script writes every parameter as MATLAB literals and calls `EphysDataset` methods directly, so it shows exactly what a run does. Both are editable starting points ([Running pipelines from scripts](Running-Pipelines-from-Scripts#generated-scripts)). Each pipeline run saves the standalone form of its config in the project root while `Project.SaveScript` is on (the default).

A config can also be drawn as an HTML diagram, the app's Diagram tab without the app: `writelines(PipelineDiagram.overview(cfg, []), "pipeline.html")` ([Drawing a config](Pipeline-Configs#drawing-a-config)).

### 4. Directly on datasets

For one-off work, custom steps or new analyses, skip the config and call `EphysDataset` methods:

```matlab
ds = EphysDataset("D:\EPHYS\SUBJ-ID-1255\SUBJ-ID-1255_260908_103949");
d  = ds.readData();                       % the whole recording in microvolts
ts = ds.detectSpikes();                   % threshold-detected spike times per channel
U  = ds.readSortedUnits();                % the sorted units, from the sorting folder
```

See [Working with datasets](Working-with-Datasets).

## Where settings live

| Kind of setting | Lives in | Reached from code by |
| --- | --- | --- |
| Step settings, enabled steps, project root and output root, dataset selection, name pattern, reader options (`Acquisition`), the common reference (`Reference`), the default probe and the probe rules, digital-line names | the **config** (`.json`) | `EphysPipelineConfig` |
| Per-recording state: probe map, excluded channels, channels left out of the common reference, manual artifact periods and hand-moved artifact bounds, sorted-output folder, Epsych2 session, approved trial cuts | each dataset's **manifest** (`<Name>_manifest.json`, in the recording folder) | `EphysDataset` properties; restored by `EphysProject.refresh` |
| GUI-only preferences | the apps' preference store (`AppPrefs`: MATLAB preferences by default) | not used by scripts |

A script that builds an `EphysProject` (directly or through `EphysPipeline`) and calls `refresh()` sees the same per-recording state as the GUI.

## Conventions

These hold throughout the code.

**Units.** Amplifier data is in **microvolts** everywhere in MATLAB (AUX inputs in volts). `toBin` multiplies by the `.bin`'s units per µV: the recording's own resolution when one stored unit maps onto one int16 unit (Intan and Open Ephys headstage data: `1/0.195`, so the `.bin` holds the ADC counts), else `1/0.195` (`EphysDataset.binScale`, with `Scale = NaN`, the default; the sidecar's `scale_source` says which). Out-of-range values are clipped, counted and warned about.

**Time.**

| Quantity | Rule |
| --- | --- |
| `readData`'s `t`, row *k* of a derived signal, detected and sorted spike times | `t = (row − 1) / Fs` |
| digital-input events | `t = row / Fs` (one sample later for the same row) |
| artifact periods (manual, detected, `artifactIntervals`) | half-open `[t0, t1)` on the `(row − 1) / Fs` clock: flagged rows *a*..*b* are `[a − 1, b) / Fs` |

All times are **recording-relative**: the first sample of the first file is `t = 0`. A digital event at `t = row / origFs` falls on row `round((t − 1/origFs)·Fs) + 1` of a signal at `Fs`, the rule every epoching function uses ([time and indexing conventions](https://github.com/dstolz/ephys_analysis/blob/main/documentation/README.md#time-and-indexing-conventions)).

**Channel indexing.**

| Where | Base |
| --- | --- |
| MATLAB channel lists (`ExcludeChannels`, `KeepChannels`, `ChannelOrder`, `units.channel`) | 1-based, in header order |
| `ChannelNumbers`, `units.channelNumber` (hardware numbers: `A-012` → 12, Open Ephys `CH13` → 12; not `chanMap` values) | 0-based |
| probe `chanMap` (`.bin` rows: recording channel *c* sits at the site whose `chanMap` is *c* − 1, whatever its hardware number) | 0-based |
| `units.ksChannel` | 1-based among the channels that were sorted |

**Files.** Source recordings are never modified. The pipeline writes into a recording folder only its manifest and, for Open Ephys sessions in `"separate"` mode, the part folders (Clean up adds its `<Name>_cleanup.json` record there). `toBin` refuses a `.bin` path that is one of the recording's own files, which is why a universal-format recording whose data file is `<Name>.bin` is sorted from `<Name>_ks4.bin`. `.mat` outputs are written to `~<name>.partial.mat` (an NWB file to `~<name>.partial.nwb`) and renamed only after a clean save, so an interrupted run leaves no complete-looking file.

**Provenance.** Every output records the code that wrote it (the release, the git commit and whether the checkout had uncommitted changes), MATLAB, host and user (`ephysProvenance`); one written in a pipeline run also records the config and the run's id. `.mat` outputs keep it as the `provenance` field of their `conversion` or `export` struct, JSON outputs as an object ([File formats](File-Formats#provenance)).

**Errors** use identifiers you can catch: `Class:method:Reason` for methods in their own file (`EphysDataset:detectSpikes:BandAboveNyquist`), `Class:Reason` otherwise (`EphysPipeline:Cancelled`).

**Progress callbacks** appear throughout. Three shapes are used:

| Signature | Used by |
| --- | --- |
| `fcn(evt)` with fields `step`, `dataset`, `index`, `count`, `done`, `total`, `message`; one event with `dataset = ""`, `index = 0` as each step starts | `EphysPipeline.ProgressFcn` |
| `fcn(i, n, name)` before item *i* | `EphysProject.refresh`, `readData`, `detectSpikes`, `artifactIntervals`, `analyzeArtifacts` |
| `fcn(nDone, nTotal, message)` | `deriveSignals`, `toMat`, `spikesToMat` |

Throwing from a progress function aborts the operation, which is how **Cancel** works.

**Parallel.** Artifact detection and spike detection can process chunks on a process pool (`Parallel.Enabled`, or `UseParallel=true` on the methods). Results are identical to a serial run. The worker count is capped by free memory, so a large pool does not help.

## Where to go next

| Task | Page |
| --- | --- |
| Build, edit and validate configs; every field and its default | [Pipeline configs](Pipeline-Configs) |
| Run pipelines, batch over subjects, handle progress and errors | [Running pipelines from scripts](Running-Pipelines-from-Scripts) |
| Read recordings, detect spikes, write your own step | [Working with datasets](Working-with-Datasets) |
| Load what the pipeline wrote; unit tables; trial-aligned analysis | [Loading outputs](Loading-Outputs) |
| Epsych2 sessions and trial pairing | [Behavior and trial pairing](Behavior-and-Trial-Pairing) |
| Analysis-toolbox exports and event-organized (epoch) data | [Analysis toolbox exports](Analysis-Toolbox-Exports) |
| Open Ephys sessions, or data from another acquisition system | [Custom recording formats](Custom-Recording-Formats) |
| Test data without a rig | [Synthetic test data](Synthetic-Test-Data) |
| Quick-look figures and reports from the outputs | [Analysis scripting](Analysis-Scripting), [Analysis configs](Analysis-Configs) |
| What works on macOS and Linux | [Platforms](Platforms) |
| How the code is organized, and how to extend it | [Architecture](Architecture), [Extending the pipeline](Extending-the-Pipeline) |
