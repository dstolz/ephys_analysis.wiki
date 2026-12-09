Everything the GUIs do can be scripted, and each GUI is only a front end for the same classes. The repository has three tools, and each one is usable from scripts:

| Tool | Use it to | Scripting guide |
| --- | --- | --- |
| **The pipeline** (`EphysPipeline`) | turn raw recordings into processed files: sort spikes, derive LFP and MUA, detect spikes, pair behavior trials, write NWB files, copy the outputs elsewhere | this page and the pages below it |
| **The analysis module** (`EphysAnalysisConfig`, `EphysAnalysisRunner`) | draw figures and write reports from the processed files, dataset by dataset, from one saved analysis config | [Analysis scripting](Analysis-Scripting), [Analysis configs](Analysis-Configs) |
| **The dataset browser** (`DatasetBrowser`) | pick datasets by subject and tag, compute one trial-aligned result over many of them, and hand it to your own code or to Chronux, FieldTrip, NeuroGLM, mTRF or a current-source-density estimate | [Dataset browser scripting](Dataset-Browser-Scripting) |

The usual order is the pipeline first: the other two read the files it wrote. The windows are described in the [Pipeline app guide](Pipeline-App-Guide), the [Analysis app guide](Analysis-App-Guide) and the [Dataset browser guide](Dataset-Browser-Guide). The rest of this page is the map of the pipeline's scripting branch: the object model, the four ways to run a pipeline, and the conventions every part of the code follows.

```matlab
addpath_nogit('C:\src\ephys_analysis')   % once per MATLAB session (adds the repo and its subfolders)
```

<!-- toc -->
**Contents**

- [The object model](#the-object-model)
- [Four ways to run the same processing](#four-ways-to-run-the-same-processing)
  - [1. A saved config, headless](#1-a-saved-config-headless)
  - [2. A config built in code](#2-a-config-built-in-code)
  - [3. A generated script](#3-a-generated-script)
  - [4. Directly on datasets](#4-directly-on-datasets)
- [Where settings live](#where-settings-live)
- [Conventions](#conventions)
- [Select datasets by tag](#select-datasets-by-tag)
- [Where to go next](#where-to-go-next)

<!-- /toc -->

## The object model

```mermaid
flowchart TD
    CFG["EphysPipelineConfig<br/>value class, JSON<br/>every step's settings"]
    PIPE["EphysPipeline<br/>plan / run / cancel"]
    PRJ["EphysProject<br/>many recordings under a root"]
    DS["EphysDataset<br/>one recording"]
    RD["EphysReader<br/>IntanReader · OpenEphysReader · TDTReader · BinaryReader"]
    OUT["DatasetOutputs<br/>the files a dataset produced"]
    TX["OutputTransfer<br/>outputs copied or moved elsewhere"]
    APP["EphysPipelineApp<br/>GUI"]
    SCR["EphysPipelineScript<br/>generated .m scripts"]
    DG["PipelineDiagram<br/>a config as an HTML diagram"]
    ANA["analysis/<br/>EphysAnalysisConfig · Runner · Script · App"]
    BRW["DatasetBrowser · DatasetRuns<br/>one result over many datasets"]
    CON["connectors<br/>ChronuxDataset · FieldTripExport · NeuroGLMExport<br/>mTRFExport · icsdEstimate · kcsdEstimate"]
    APP --> CFG
    SCR -.generates.-> PIPE
    CFG --> PIPE
    CFG --> DG
    PIPE --> PRJ
    PIPE --> TX
    PIPE -.analysis step.-> ANA
    PRJ --> DS
    DS --> RD
    DS --> OUT
    OUT --> ANA
    OUT --> BRW
    BRW --> CON
```

| Class | Kind | Use it for |
| --- | --- | --- |
| [`EphysPipelineConfig`](API-EphysPipelineConfig) | value | every setting of every step, saved as JSON ([Pipeline configs](Pipeline-Configs)) |
| [`EphysPipeline`](API-EphysPipeline) | handle | running a config over a project: `plan`, `run`, per-step methods, progress, cancel, run records, copying the outputs |
| [`EphysProject`](API-EphysProject) | handle | finding recordings under a root, refreshing metadata and manifests, dataset keys |
| [`EphysDataset`](API-EphysDataset) | handle | one recording: reading, the common reference, bad channels, filtering, artifacts, spike detection, sorting (Kilosort4, or a SpikeInterface sorter), unit quality, derived signals, trials, NWB export, tags, its manifest |
| [`EphysReader`](API-Readers) and its subclasses | handle | the acquisition layer: Intan RHD, Open Ephys GUI sessions (Binary, Open Ephys and NWB formats), TDT Synapse blocks, the universal binary format, or your own |
| [`DatasetOutputs`](API-DatasetOutputs) | handle | finding and loading a dataset's processed files |
| [`DatasetTracker`](API-DatasetTracker) | handle | a read-only inventory of a folder: recordings, probes, `.bin` files, sort runs (Kilosort4 and SpikeInterface) |
| [`OutputTransfer`](API-OutputTransfer) | handle | copying or moving a run's outputs to another folder in the background; what the config's `Transfer` section drives |
| [`TagSet`](API-TagSet) | static | the rules for dataset tags: what a tag is, adding, removing, filtering |
| [`DatasetVariables`](API-DatasetVariables) | static | the rules for dataset variables, values you record on a dataset (a probe depth, a dose): names, values, the history, the `var_<name>` table columns ([Working with datasets](Working-with-Datasets#dataset-variables)) |
| [`SignalFilter`](API-SignalFilter) | static | a filter of a continuous signal (EEG bands, line-noise notches, your saved filters), as the analysis app applies it; `DatasetOutputs.prepared` reads a signal through one ([Loading outputs](Loading-Outputs#signals-at-a-lower-rate-or-filtered)) |
| [`EphysPipelineScript`](API-EphysPipelineScript) | static | generating scripts from a config |
| [`SyntheticDesign`](API-SyntheticDesign) | value | designing synthetic recordings and projects to test a pipeline without a rig ([Synthetic test data](Synthetic-Test-Data)) |
| [`CopySchedule`](API-CopySchedule) | value | copying new sessions from a source to local disk at an interval, as a Windows scheduled task |
| [`PipelineDiagram`](API-PipelineDiagram) | static | drawing a config as an HTML page, the app's Diagram tab without the app ([Pipeline configs](Pipeline-Configs#drawing-a-config)) |
| [`EphysAnalysisConfig`](API-EphysAnalysisConfig), [`EphysAnalysisRunner`](API-EphysAnalysisRunner), [`EphysAnalysisScript`](API-EphysAnalysisScript) | value / handle / static | figures and reports drawn from the pipeline's outputs (the `analysis/` folder; [Analysis scripting](Analysis-Scripting)). The pipeline's Analysis step runs one |
| [`DatasetBrowser`](API-DatasetBrowser), [`DatasetRuns`](API-DatasetRuns) | handle | choosing datasets and computing one result over many, with a cache ([Dataset browser scripting](Dataset-Browser-Scripting)) |
| [`ChronuxDataset`](API-ChronuxDataset), [`FieldTripExport`](API-FieldTripExport), [`NeuroGLMExport`](API-NeuroGLMExport), [`mTRFExport`](API-mTRFExport), and the CSD estimators `icsdEstimate` and `kcsdEstimate` | handle / static / functions | the dataset browser's connectors: they package epochs, signals and spikes as the inputs of Chronux, FieldTrip, neuroGLM and the mTRF-Toolbox, and estimate current source density with iCSD or kCSD-python ([Analysis toolbox exports](Analysis-Toolbox-Exports), [NeuroGLM](NeuroGLM-Connector), [mTRF](mTRF-Connector), [CSD](CSD-Connectors)) |

The pipeline's own Export step writes NWB 2 files only. The other toolboxes are fed from the dataset browser.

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
cfg.Artifacts.ExcludeBadChannels = true;   % leave dead and noisy channels out of every step
cfg.Signals.Enabled     = true;
cfg.Spikes.Enabled      = true;   % threshold detection; sorted units stay in the sorting folder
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
| Step settings, enabled steps, project root and output root, dataset selection, name pattern, reader options (`Acquisition`), the common reference (`Reference`), the default probe and the probe rules, digital-line names, derived events, tags for new datasets, where to copy the outputs (`Transfer`) | the **config** (`.json`) | `EphysPipelineConfig` |
| Per-recording state: probe map, excluded channels, channels left out of the common reference, bad channels, tags, dataset variables, manual artifact periods and hand-moved artifact bounds, sorted-output folder, Epsych2 session, approved trial cuts, and a record of how each output was made | each dataset's **manifest** (`<Name>_manifest.json`, in the recording folder) | `EphysDataset` properties (`ProbeFile`, `ExcludeChannels`, `ReferenceExclude`, `BadChannels`, `Tags`, `Variables` (set with `setVariables`), `ManualArtifacts`, `SortingDir`, `BehaviorFile`, `TrialPairing`, `Processing`); restored by `EphysProject.refresh` |
| GUI preferences | the apps' preference store (`AppPrefs`: MATLAB preferences by default) | not used by scripts, but for the signal filters you saved in the apps (`SignalFilter.saved()`) |
| The [lab database](Lab-Database) (optional): server, login, storage roots | this computer's database settings (the CarasLabDB client's, shared by the lab's toolboxes) | `labclient.Settings.load()`; see [Lab database](Lab-Database) |

A script that builds an `EphysProject` (directly or through `EphysPipeline`) and calls `refresh()` sees the same per-recording state as the GUI.

## Conventions

These hold throughout the code.

**Units.** Amplifier data is in **microvolts** everywhere in MATLAB (AUX inputs in volts). `toBin` multiplies by the `.bin`'s units per µV: the recording's own resolution when it is stored as integers at one resolution on every channel (Intan and Open Ephys headstage data: `1/0.195`, so the `.bin` holds the ADC counts), else `1/0.195` (`EphysDataset.DefaultScale`). That is `EphysDataset.binScale`, with `Scale = NaN`, the default; the sidecar's `scale_source` says which. Out-of-range values are clipped, counted and warned about.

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
| MATLAB channel lists (`ExcludeChannels`, `BadChannels`, `ReferenceExclude`, `KeepChannels`, `ChannelOrder`, `units.channel`) | 1-based, in header order |
| `ChannelNumbers`, `units.channelNumber` (hardware numbers: `A-012` → 12, Open Ephys `CH13` → 12; not `chanMap` values) | 0-based |
| probe `chanMap` (`.bin` rows: recording channel *c* sits at the site whose `chanMap` is *c* − 1, whatever its hardware number) | 0-based |
| `units.ksChannel` | 1-based among the channels that were sorted |

**Dataset keys.** A dataset is named by its **key**: its folder relative to the project root, with forward slashes (`SUBJ-ID-1255/SUBJ-ID-1255_260908_103949`). Folder names alone need not be unique. Configs select datasets by key, and `EphysProject.datasetKeys()` lists them.

**Files.** Source recordings are never modified. The pipeline writes into a recording folder only its manifest and, for Open Ephys sessions in `"separate"` mode, the part folders (Clean up adds its `<Name>_cleanup.json` record there, and the lab database, when it is used, `<Name>_labdb.json`, the session's id). `toBin` refuses a `.bin` path that is one of the recording's own files, which is why a universal-format recording whose data file is `<Name>.bin` is sorted from `<Name>_ks4.bin`. `.mat` outputs are written to `~<name>.partial.mat` (an NWB file to `~<name>.partial.nwb`) and renamed only after a clean save, so an interrupted run leaves no complete-looking file.

**Provenance.** Every output records the code that wrote it (the release, the git commit and whether the checkout had uncommitted changes), MATLAB, host and user (`ephysProvenance`); one written in a pipeline run also records the config and the run's id. `.mat` outputs keep it as the `provenance` field of their `conversion` or `export` struct, JSON outputs as an object ([File formats](File-Formats#provenance)). The manifest's `processing` block adds every option each output was made with.

**Errors** use identifiers you can catch: `Class:method:Reason` for methods in their own file (`EphysDataset:detectSpikes:BandAboveNyquist`), `Class:Reason` otherwise (`EphysPipeline:Canceled`).

**Progress callbacks** appear throughout. Three shapes are used:

| Signature | Used by |
| --- | --- |
| `fcn(evt)` with fields `step`, `dataset`, `index`, `count`, `done`, `total`, `message`; one event with `dataset = ""`, `index = 0` as each step starts | `EphysPipeline.ProgressFcn` |
| `fcn(i, n, name)` before item *i* | `EphysProject.refresh`, `readData`, `detectSpikes`, `artifactIntervals`, `analyzeArtifacts` |
| `fcn(nDone, nTotal, message)` | `deriveSignals`, `toMat`, `spikesToMat` |

Throwing from a progress function aborts the operation, which is how **Cancel** works.

**Parallel.** Artifact detection and spike detection can process chunks on a process pool (`Parallel.Enabled`, or `UseParallel=true` on the methods). Results are identical to a serial run. The worker count is capped by free memory, so a large pool does not help.

## Select datasets by tag

Tags are the easiest way to keep a script's choice of datasets readable and repeatable. Label the recordings once (`ofc`, `cohort-3`, `saline`, `pilot`), in the pipeline app or in code, and then select by label instead of by a hard-coded list of folders: a script that asks for "the `ofc` recordings without `pilot`" takes in next month's recordings by itself, and says in its own words what it analyzed. Tags never change any processing, so they cost nothing to add or change. The [pipeline app guide](Pipeline-App-Guide#tag-your-datasets) has the reasons and good habits; in code:

```matlab
% label: a dataset's tags live in its manifest
ds.Tags = TagSet.add(ds.Tags, "ofc");
ds.writeManifest();
writeManifestTags("S:\outputs\subjA_260101_120000", ["ofc" "cohort-3"]);   % or straight into a manifest, no dataset object needed

% tag every recording a scan finds for the first time (saved with the config)
cfg.Project.AutoTag = true;
cfg.Project.NewDatasetTags = ["cohort-3" "pilot"];

% select the project's datasets by tag
tags = {P.Datasets.Tags};
sel  = P.Datasets(TagSet.matches(tags, "ofc", "any") & ~TagSet.matches(tags, "pilot", "any"));

% the dataset browser: compute over one tagged group
B = DatasetBrowser("D:\EPHYS", Visible=false, Filter=struct('Tags', "ofc", 'ExcludeTags', "pilot"));
B.tickShown();
R = B.compute();
R.rows.Tags                                    % each row's dataset's tags, ";"-joined
```

`datasetFilter` is the filter all three tools use (subjects and excluded subjects, tags with *any* / *all*, excluded tags, a text search), for any list of datasets. The tags also reach the analysis module (`src.tags`, the reports' headers and tables, `populationAnalysis`' tables), the `conversion` struct of the Signals, Spikes and Behavior files, and the NWB file. More: [Working with datasets](Working-with-Datasets#tags), [Pipeline configs](Pipeline-Configs#tags-for-new-datasets), [`TagSet`](API-TagSet).

Where a tag says *which group* a recording is in, a **dataset variable** says *how much*: a probe depth, a dose, a cohort number. Variables are recorded the same way (`writeManifestVariables(ds, Name="probeDepth", Value=1200, Units="µm")`, or **Variables...** in the apps), and every output and table carries them beside the tags (a `var_probeDepth` column in `gatherMetadata`, `R.rows` and the analysis tables). See [Dataset variables](Working-with-Datasets#dataset-variables).

## Where to go next

| Task | Page |
| --- | --- |
| Build, edit and validate configs; every field and its default | [Pipeline configs](Pipeline-Configs) |
| Run pipelines, batch over subjects, handle progress and errors, copy the outputs | [Running pipelines from scripts](Running-Pipelines-from-Scripts) |
| Read recordings, detect spikes, sort, set bad channels, tags and variables from a script | [Working with datasets](Working-with-Datasets) |
| Load what the pipeline wrote; unit tables; trial-aligned analysis | [Loading outputs](Loading-Outputs) |
| Epsych2 sessions, trial pairing, derived events | [Behavior and trial pairing](Behavior-and-Trial-Pairing) |
| One trial-aligned result over many datasets; handing data to Chronux, FieldTrip, NeuroGLM, mTRF or a CSD estimate | [Dataset browser scripting](Dataset-Browser-Scripting), [Analysis toolbox exports](Analysis-Toolbox-Exports) |
| Open Ephys sessions, or data from another acquisition system | [Custom recording formats](Custom-Recording-Formats) |
| Test data without a rig | [Synthetic test data](Synthetic-Test-Data) |
| Figures and reports from the outputs | [Analysis scripting](Analysis-Scripting), [Analysis configs](Analysis-Configs) |
| What works on macOS and Linux | [Platforms](Platforms) |
| Record every step's files in the lab's database, and find files that moved | [Lab database](Lab-Database) |
