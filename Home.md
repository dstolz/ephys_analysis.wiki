# ephys_analysis

A config-driven preprocessing pipeline for extracellular electrophysiology, written in MATLAB, plus a quick-look analysis app for its outputs. It takes raw recordings to analysis-ready files:

- reads recordings through an acquisition-agnostic reader layer (Intan RHD, Open Ephys GUI sessions (binary, legacy and NWB) and TDT Synapse blocks out of the box, and any other system through a [universal binary format](Custom-Recording-Formats));
- copies sessions from a lab NAS, by hand or on a schedule that runs without MATLAB open, stitches split ePsych sessions, and scans a folder tree for recordings;
- assigns probe maps, by hand or by subject-pattern rules, maps probe sites through the probe package and headstage to recording rows ([channel mapper](API-ChannelMapperApp)), and keeps per-recording channel exclusions;
- pairs **Epsych2** behavior trials with the trial digital line, with a review-and-approve step (or automatic approval when the counts match);
- detects artifacts automatically and lets you mark them by hand; every step derived from the recording erases or drops them, and an optional common reference (CAR / CMR) is subtracted once as each step reads the recording;
- sorts spikes natively with **Kilosort4**, or with a sorter that [SpikeInterface](https://spikeinterface.readthedocs.io) runs (optional; runs in a separate Python environment), with **phy** for curation, and measures each unit's quality (SpikeInterface's metric definitions, with good-unit criteria);
- derives LFP, MUA, spike-band and accelerometer (AUX) signals;
- detects spikes by threshold, and labels every sorted unit with its subject and recording;
- exports files shaped for external analysis tools, one file per format: [Chronux](http://chronux.org), [FieldTrip](https://www.fieldtriptoolbox.org/), an event-organized epoch file, [kCSD-python](https://github.com/Neuroinflab/kCSD-python) and [NWB 2](https://www.nwb.org/);
- records the code version and the config in every output, and writes a record of every run;
- plots PSTHs, rasters, evoked potentials, firing rates, tuning curves, heatmaps, probe maps and unit correlations from those outputs in a separate [analysis app](Analysis-App) (`EphysAnalysisApp`), with response statistics, auROC, a population analysis over every unit of every dataset, and HTML / PDF reports.

One JSON config drives the pipeline app (`EphysPipelineApp`), the headless runner (`EphysPipeline`) and generated scripts (`EphysPipelineScript`). A run from the app, from a saved config or from a generated script does the same thing.

![The pipeline app, Project tab, with a scanned synthetic project](images/app-project-tab.png)

## Start here

| If you want to… | Read |
| --- | --- |
| **Preprocess your recordings with the app** | [Installation](Installation) → [Quick start](Quick-Start) (a 15-minute tour on synthetic data) → [App overview](App-Overview), then the page for each tab as you use it |
| **Write scripts or build your own pipelines** (batch many subjects, customize steps, analyze the outputs) | [Scripting overview](Scripting-Overview) → [Pipeline configs](Pipeline-Configs) → [Running pipelines from scripts](Running-Pipelines-from-Scripts) → [Loading outputs](Loading-Outputs) |
| **Look at the results** (PSTHs, rasters, tuning, reports) | [Analysis app](Analysis-App) → [Analysis configs](Analysis-Configs) → [Analysis scripting](Analysis-Scripting) |
| **Work on the code** (fix bugs, add a reader, a step, an export, a tab) | [Architecture](Architecture) → [Extending the pipeline](Extending-the-Pipeline) → [Testing](Testing) and the API pages, starting with [EphysDataset](API-EphysDataset) |

## The pipeline at a glance

A run executes the enabled **steps** in a fixed order over the selected **datasets** (one dataset = one recording folder): `probe` → `behavior` → `artifacts` → `sorting` → `signals` → `spikes` → `export` → `analysis`. Each step reads the recording or an earlier step's output and writes its own files.

Every step except `probe` can be switched off. `sorting` needs Python (and the NWB export a Python with pynwb); everything else runs in MATLAB alone.

## Key terms

| Term | Meaning |
| --- | --- |
| **Project** | A root folder scanned for recordings (`EphysProject`). Every folder that a reader recognizes becomes a dataset. |
| **Dataset** | One recording folder, recorded contiguously (`EphysDataset`). Its name is the folder name. |
| **Dataset key** | The dataset folder relative to the project root, with forward slashes (`SYNTH-01/SYNTH-01_260914_131653`). Configs select datasets by key, because folder names need not be unique. |
| **Config** | Every setting of every step, which steps run, the project root and the dataset selection (`EphysPipelineConfig`, saved as JSON). |
| **Manifest** | `<Name>_manifest.json` in each recording folder: per-dataset state that is *not* in the config, such as the probe, excluded channels, the channels left out of the common reference, manual artifact periods and moved artifact bounds, the sorted-output folder, the Epsych2 session and the approved trial cuts. |
| **Active dataset** | In the app, the one dataset that single-dataset controls act on (previews, trials, exclusions, Visualize, Review). |
| **Ticked datasets** | In the app, the rows ticked in the Project table: what runs and plans act on (all datasets when none are ticked). |
| **Output folder** | Where a dataset's files go: `<OutputRoot>/<Name>`, or the recording folder when no output root is set. |
| **Unit label** | The name every sorted unit carries, e.g. `su042_1255_260908T1039` = class + cluster id, subject, recording start. |

## Requirements

| Needed for | Requirement |
| --- | --- |
| Everything | MATLAB R2023a or later (developed on R2025a, on Windows; [Platforms](Platforms) says what runs on macOS and Linux) with the **Signal Processing Toolbox** |
| Response statistics, auROC, automatic bad-channel detection (optional) | Statistics and Machine Learning Toolbox |
| Parallel chunk processing (optional) | Parallel Computing Toolbox |
| Spike sorting and the probe designer | A conda environment with Kilosort4, probeinterface and PyTorch (GPU recommended); `spikeinterface[full]` in it for the SpikeInterface sorters |
| Manual curation (optional) | A separate `phy` conda environment |
| NWB export (optional) | A Python with pynwb and nwbinspector |
| Analysis of the exports (optional) | the tool for each format you export: [Chronux](http://chronux.org) (bundled in `toolboxes/chronux`), [FieldTrip](https://www.fieldtriptoolbox.org/), kCSD-python |

See [Installation](Installation) for the step-by-step setup.

## Repository layout

| Path | Contents |
| --- | --- |
| [`analysis/`](https://github.com/dstolz/ephys_analysis/tree/main/analysis) | The quick-look analysis module: `EphysAnalysisConfig`, `EphysAnalysisRunner`, `EphysAnalysisScript`, `EphysAnalysisApp`, compute and render functions, response statistics, auROC, population analysis, reports, tests |
| [`pipeline/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline) | All pipeline classes (one `@Class` folder each), helper functions, the Python drivers, probe maps, starting-point configs, tests |
| [`pipeline/probes/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline/probes) | Kilosort4 probe maps (`*.json`) and their Kilosort4 parameter files (`*.ks4.json`) |
| [`pipeline/hardware/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline/hardware) | The channel mapper's hardware bank: connectors, headstages, probe packages, probe designs and saved mappings, one JSON each |
| [`pipeline/pipeline_configs/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline/pipeline_configs) | Starting-point pipeline configs, e.g. `H64LP_4x16.json` |
| [`documentation/`](https://github.com/dstolz/ephys_analysis/tree/main/documentation) | Reference docs kept next to the code; most of this wiki's prose pages are generated from them |
| [`tools/`](https://github.com/dstolz/ephys_analysis/tree/main/tools) | `tools/wiki` (the tools that update this wiki) and `tools/golden` (the Python scripts behind the tests' golden values) |
| [`vendor/`](https://github.com/dstolz/ephys_analysis/tree/main/vendor) | Snapshots of a few utilities from `helper_fnc` (`Manifest`, `parfor_progress`, `ternary`) |
| [`toolboxes/chronux/`](https://github.com/dstolz/ephys_analysis/tree/main/toolboxes/chronux) | A bundled copy of Chronux |
| `S_ExampleAnalysis.m` | A walkthrough that runs on any machine, on a synthetic project it writes to `tempdir`: pairing, the pipeline, its outputs, unit quality, a PSTH, response statistics and a population summary |
| `extract_trials.m`, `matrix2kilosort.m`, `addpath_nogit.m` | Top-level helpers |
| `VERSION`, `CHANGELOG.md`, `LICENSE`, `CITATION.cff`, `THIRD_PARTY_NOTICES.md` | The release number (which every output records), the changes, the MIT license, how to cite, and the terms of bundled code |

## Quick start in four lines

```matlab
addpath_nogit('C:\src\ephys_analysis')          % once per MATLAB session
EphysPipelineApp                                % the GUI
EphysAnalysisApp                                % quick-look plots of the outputs

cfg  = EphysPipelineConfig.load("D:\EPHYS\my_pipeline.json");   % a config saved from the GUI
pipe = EphysPipeline(cfg);  disp(pipe.plan());  pipe.run();     % the same run, headless
```

No data yet? In the app choose **File → Create synthetic test project...**, or run `makeSyntheticProject("D:\scratch\synthetic_ephys")`. You get recordings, Epsych2 sessions, ground-truth sorted output and a ready config. The [Quick start](Quick-Start) walks through it, and the app's [Synthetic tab](Synthetic-Tab) designs datasets of your own.
