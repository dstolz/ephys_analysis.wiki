# ephys_analysis

A config-driven preprocessing pipeline for extracellular electrophysiology, written in MATLAB, plus a quick-look analysis app for its outputs. It takes raw recordings to analysis-ready files:

- reads recordings through an acquisition-agnostic reader layer (Intan RHD and Open Ephys GUI sessions (binary, legacy and NWB) out of the box, and any other system through a [universal binary format](Custom-Recording-Formats));
- copies sessions from a lab NAS, by hand or on a schedule that runs without MATLAB open, stitches split ePsych sessions, and scans a folder tree for recordings;
- assigns probe maps and per-recording channel exclusions;
- pairs **Epsych2** behavior trials with the trial digital line, with a review-and-approve step (or automatic approval when the counts match);
- detects artifacts automatically and lets you mark them by hand;
- sorts spikes with **Kilosort4**, through **SpikeInterface** or natively (optional; runs in a separate Python environment), with **phy** for curation;
- derives LFP, MUA, spike-band and accelerometer (AUX) signals;
- detects spikes by threshold and collects sorted units, each labelled with its subject and recording;
- exports files shaped for external analysis toolboxes, one file per format: [Chronux](http://chronux.org), [FieldTrip](https://www.fieldtriptoolbox.org/) and an event-organized epoch file so far, with more formats to come;
- plots PSTHs, rasters, evoked potentials, firing rates, tuning curves, heatmaps, probe maps and unit correlations from those outputs in a separate [analysis app](Analysis-App) (`EphysAnalysisApp`), with HTML / PDF reports.

One JSON config drives the preprocessing GUI (`EphysPreprocessingApp`), the headless runner (`EphysPipeline`) and generated scripts (`EphysPipelineScript`). A run from the app, from a saved config or from a generated script does the same thing.

![The preprocessing app, Project tab, with a scanned synthetic project](images/app-project-tab.png)

## Start here

| If you want to… | Read |
| --- | --- |
| **Preprocess your recordings with the app** | [Installation](Installation) → [Quick start](Quick-Start) (a 15-minute tour on synthetic data) → [App overview](App-Overview), then the page for each tab as you use it |
| **Write scripts or build your own pipelines** (batch many subjects, customize steps, analyze the outputs) | [Scripting overview](Scripting-Overview) → [Pipeline configs](Pipeline-Configs) → [Running pipelines from scripts](Running-Pipelines-from-Scripts) → [Loading outputs](Loading-Outputs) |
| **Look at the results** (PSTHs, rasters, tuning, reports) | [Analysis app](Analysis-App) → [Analysis configs](Analysis-Configs) → [Analysis scripting](Analysis-Scripting) |
| **Work on the code** (fix bugs, add a reader, a step, an export, a tab) | [Architecture](Architecture) → [Extending the pipeline](Extending-the-Pipeline) → [Testing](Testing) and the API pages, starting with [EphysDataset](API-EphysDataset) |

## The pipeline at a glance

A run executes the enabled **steps** in a fixed order over the selected **datasets** (one dataset = one recording folder). Each step reads the recording or an earlier step's output and writes its own files.

```mermaid
flowchart LR
    RAW[("Recording folder<br/>Intan *.rhd / info.rhd + *.dat,<br/>Open Ephys session,<br/>or recording.json + binary")]
    BEH[("Epsych2 session .mat")]
    RAW --> PROBE["probe<br/>assign default probe,<br/>check channel counts"]
    PROBE --> BEHAV["behavior<br/>match session,<br/>pair trials"]
    BEH --> BEHAV
    BEHAV --> ART["artifacts<br/>detect + cache<br/>artifact periods"]
    ART --> SORT["sorting<br/>Kilosort4 (SpikeInterface<br/>or native)"]
    SORT --> SIG["signals<br/>LFP / MUA /<br/>SPIKE / AUX"]
    SIG --> SPK["spikes<br/>threshold detection<br/>and/or sorted units"]
    SPK --> EXP["export<br/>one file per<br/>toolbox format"]
    BEHAV -.-> B1[/"_behavior.mat"/]
    ART -.-> A1[/"_artifacts.json"/]
    SORT -.-> S1[/"kilosort4/si/sorter_output<br/>(phy files)"/]
    SIG -.-> G1[/"_extract_LFP.mat …"/]
    SPK -.-> K1[/"_spikes.mat"/]
    EXP -.-> E1[/"_chronux.mat<br/>_fieldtrip.mat<br/>_epochs.mat …"/]
```

Every step except `probe` can be switched off. `sorting` needs Python; everything else runs in MATLAB alone.

## Key terms

| Term | Meaning |
| --- | --- |
| **Project** | A root folder scanned for recordings (`EphysProject`). Every folder that a reader recognizes becomes a dataset. |
| **Dataset** | One recording folder, recorded contiguously (`EphysDataset`). Its name is the folder name. |
| **Dataset key** | The dataset folder relative to the project root, with forward slashes (`SYNTH-01/SYNTH-01_260914_131653`). Configs select datasets by key, because folder names need not be unique. |
| **Config** | Every setting of every step, which steps run, the project root and the dataset selection (`EphysPipelineConfig`, saved as JSON). |
| **Manifest** | `<Name>_manifest.json` in each recording folder: per-dataset state that is *not* in the config, such as the probe, excluded channels, manual artifact periods, the sorted-output folder, the Epsych2 session and the approved trial cuts. |
| **Active dataset** | In the app, the one dataset that single-dataset controls act on (previews, trials, exclusions, Visualize, Review). |
| **Ticked datasets** | In the app, the rows ticked in the Project table: what runs and plans act on (all datasets when none are ticked). |
| **Output folder** | Where a dataset's files go: `<OutputRoot>/<Name>`, or the recording folder when no output root is set. |
| **Unit label** | The name every sorted unit carries, e.g. `su042_1255_260908T1039` = class + cluster id, subject, recording start. |

## Requirements

| Needed for | Requirement |
| --- | --- |
| Everything | MATLAB R2023a or later (developed on R2025a) with the **Signal Processing Toolbox** |
| Parallel chunk processing (optional) | Parallel Computing Toolbox |
| Spike sorting and the probe designer | A conda environment with SpikeInterface, Kilosort4, probeinterface, neo and PyTorch (GPU recommended) |
| Manual curation (optional) | A separate `phy` conda environment |
| Analysis of the exports (optional) | the toolbox for each format you export: [Chronux](http://chronux.org) (bundled in `toolboxes/chronux`), [FieldTrip](https://www.fieldtriptoolbox.org/) |

See [Installation](Installation) for the step-by-step setup.

## Repository layout

| Path | Contents |
| --- | --- |
| [`analysis/`](https://github.com/dstolz/ephys_analysis/tree/main/analysis) | The quick-look analysis module: `EphysAnalysisConfig`, `EphysAnalysisRunner`, `EphysAnalysisScript`, `EphysAnalysisApp`, compute and render functions, tests |
| [`pipeline/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline) | All pipeline classes (one `@Class` folder each), helper functions, the Python drivers, probe maps, starting-point configs, tests |
| [`pipeline/probes/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline/probes) | Kilosort4 probe maps (`*.json`) and their Kilosort4 parameter files (`*.ks4.json`) |
| [`pipeline/pipeline_configs/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline/pipeline_configs) | Starting-point pipeline configs, e.g. `H64LP_4x16.json` |
| [`documentation/`](https://github.com/dstolz/ephys_analysis/tree/main/documentation) | Reference docs kept next to the code |
| [`vendor/`](https://github.com/dstolz/ephys_analysis/tree/main/vendor) | Snapshots of a few utilities from `helper_fnc` (the Visualize tab's `MultiChannelViewer`, `Manifest`, `parfor_progress`, …) |
| [`toolboxes/chronux/`](https://github.com/dstolz/ephys_analysis/tree/main/toolboxes/chronux) | A bundled copy of Chronux |
| `extract_trials.m`, `matrix2kilosort.m`, `addpath_nogit.m` | Top-level helpers |

## Quick start in four lines

```matlab
addpath_nogit('C:\src\ephys_analysis')          % once per MATLAB session
EphysPreprocessingApp                           % the GUI
EphysAnalysisApp                                % quick-look plots of the outputs

cfg  = EphysPipelineConfig.load("D:\EPHYS\my_pipeline.json");   % a config saved from the GUI
pipe = EphysPipeline(cfg);  disp(pipe.plan());  pipe.run();     % the same run, headless
```

No data yet? In the app choose **File → Create synthetic test project...**, or run `makeSyntheticProject("D:\scratch\synthetic_ephys")`. You get recordings, Epsych2 sessions, ground-truth sorted output and a ready config. The [Quick start](Quick-Start) walks through it.
