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
    RD["EphysReader<br/>IntanReader · OpenEphysReader · BinaryReader"]
    OUT["DatasetOutputs<br/>the files a dataset produced"]
    CX["ChronuxDataset"]
    FT["FieldTripExport"]
    APP["EphysPreprocessingApp<br/>GUI"]
    SCR["EphysPipelineScript<br/>generated .m scripts"]
    ANA["analysis/<br/>EphysAnalysisConfig · Runner · App"]
    APP --> CFG
    SCR -.generates.-> PIPE
    CFG --> PIPE
    PIPE --> PRJ
    PRJ --> DS
    DS --> RD
    DS --> OUT
    DS --> CX
    DS --> FT
    OUT --> ANA
```

| Class | Kind | Use it for |
| --- | --- | --- |
| [`EphysPipelineConfig`](API-EphysPipelineConfig) | value | every setting of every step, saved as JSON |
| [`EphysPipeline`](API-EphysPipeline) | handle | running a config over a project: `plan`, `run`, per-step methods, progress, cancel |
| [`EphysProject`](API-EphysProject) | handle | finding recordings under a root, refreshing metadata and manifests, dataset keys |
| [`EphysDataset`](API-EphysDataset) | handle | one recording: reading, filtering, artifacts, spike detection, sorting, derived signals, exports, its manifest |
| [`EphysReader`](API-Readers) and its subclasses | handle | the acquisition layer: Intan RHD, Open Ephys GUI sessions (Binary, Open Ephys and NWB formats), the universal binary format, or your own |
| [`DatasetOutputs`](API-DatasetOutputs) | handle | finding and loading a dataset's processed files |
| [`DatasetTracker`](API-DatasetTracker) | handle | a read-only inventory of a folder: recordings, probes, `.bin` files, Kilosort4 runs |
| [`ChronuxDataset`](API-ChronuxDataset) | handle | handing data to Chronux functions |
| [`FieldTripExport`](API-FieldTripExport) | static | building FieldTrip structures |
| [`EphysPipelineScript`](API-EphysPipelineScript) | static | generating scripts from a config |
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

### 2. A config built in code

No GUI at any point:

```matlab
cfg = EphysPipelineConfig();
cfg.Name                = "LFP + spikes";
cfg.Project.Root        = "D:\EPHYS\SUBJ-ID-1255";
cfg.Project.OutputRoot  = "D:\EPHYS\out";
cfg.Signals.Enabled     = true;
cfg.Spikes.Enabled      = true;   cfg.Spikes.Source  = "both";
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

The *compact* script loads the config and calls each step. The *standalone* script writes every parameter as MATLAB literals and calls `EphysDataset` methods directly, so it shows exactly what a run does. Both are editable starting points ([Running pipelines from scripts](Running-Pipelines-from-Scripts#generated-scripts)).

### 4. Directly on datasets

For one-off work, custom steps or new analyses, skip the config and call `EphysDataset` methods:

```matlab
ds = EphysDataset("D:\EPHYS\SUBJ-ID-1255\SUBJ-ID-1255_260908_103949");
d  = ds.readData();                       % the whole recording in microvolts
ts = ds.detectSpikes();                   % spike times per channel
U  = ds.readSortedUnits();                % the sorted units
```

See [Working with datasets](Working-with-Datasets).

## Where settings live

| Kind of setting | Lives in | Reached from code by |
| --- | --- | --- |
| Step settings, enabled steps, project root and output root, dataset selection, name pattern, reader options (`Acquisition`), digital-line names | the **config** (`.json`) | `EphysPipelineConfig` |
| Per-recording state: probe map, excluded channels, manual artifact periods, sorted-output folder, Epsych2 session, approved trial cuts | each dataset's **manifest** (`<Name>_manifest.json`, in the recording folder) | `EphysDataset` properties; restored by `EphysProject.refresh` |
| GUI-only preferences | MATLAB preferences | not used by scripts |

A script that builds an `EphysProject` (directly or through `EphysPipeline`) and calls `refresh()` sees the same per-recording state as the GUI.

## Conventions

These hold throughout the code.

**Units.** Amplifier data is in **microvolts** everywhere in MATLAB (AUX inputs in volts). `toBin` multiplies by `Scale` (default `1/0.195`) to write int16 ADC counts; out-of-range values are clipped, counted and warned about.

**Time.**

| Quantity | Rule |
| --- | --- |
| `readData`'s `t`, derived-signal time vectors, detected and sorted spike times, manual artifact periods | `t = (row − 1) / Fs` |
| digital-input events, `detectArtifacts` intervals | `t = row / Fs` (one sample later for the same row) |

All times are **recording-relative**: the first sample of the first file is `t = 0`.

**Channel indexing.**

| Where | Base |
| --- | --- |
| MATLAB channel lists (`ExcludeChannels`, `KeepChannels`, `ChannelOrder`, `units.channel`) | 1-based, in header order |
| `ChannelNumbers`, `units.channelNumber` (hardware numbers: `A-012` → 12, Open Ephys `CH13` → 12) | 0-based |
| probe `chanMap` (matched to channel numbers), `si_config.json` `exclude_channels` (positions) | 0-based |
| `units.ksChannel` | 1-based among the channels that were sorted |

**Files.** Source recordings are never modified. The pipeline writes into a recording folder only its manifest and, for Open Ephys sessions in `"separate"` mode, the part folders. `.mat` outputs are written to `~<name>.partial.mat` and renamed only after a clean save, so an interrupted run leaves no complete-looking file.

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
| How the code is organized, and how to extend it | [Architecture](Architecture), [Extending the pipeline](Extending-the-Pipeline) |
