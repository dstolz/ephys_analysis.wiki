# ephys_analysis

MATLAB tools for extracellular electrophysiology: from raw recordings to sorted units, derived signals, figures and analysis-ready data. There are three tools, each a window you can use without programming, and each usable from scripts.

| Tool | What it is for | Open it with |
| --- | --- | --- |
| **[Pipeline app](Pipeline-App-Guide)** | Process raw recordings: copy them from the lab's storage, pair the behavior trials, assign the probe, find artifacts, sort spikes (Kilosort4), make LFP / MUA signals, detect spikes, write NWB. One saved config processes every recording the same way. | `EphysPipelineApp` |
| **[Analysis app](Analysis-App-Guide)** | Look at the processed recordings: rasters, PSTHs, evoked potentials, tuning curves, heat maps, probe maps, spectra, and a time or a count per trial compared across groups, one unit at a time or for all of them, with HTML / PDF reports. | `EphysFigGenApp` |
| **[Dataset browser](Dataset-Browser-Guide)** | Pool many recordings into one table: every unit's or channel's response around an event, by group of trials, ready for your statistics or for an analysis toolbox (FieldTrip, Chronux, neuroGLM, mTRF, current source density). | `DatasetBrowser` |

You usually use them in that order: the pipeline makes the files the other two read.

If your lab runs its CarasLabDB database, all three can also record there what they do and find recordings through it. It is optional: without it, everything works the same ([Lab database](Lab-Database)).

![The pipeline app, Project tab, with a scanned project of four recordings](images/app-project-tab.png)

<!-- toc -->
**Contents**

- [Which pages are for me?](#which-pages-are-for-me)
- [Getting started](#getting-started)
- [Tag your recordings](#tag-your-recordings)
- [Key terms](#key-terms)
- [Requirements](#requirements)
- [In four lines](#in-four-lines)
- [Where things are in the repository](#where-things-are-in-the-repository)

<!-- /toc -->

## Which pages are for me?

| | Pipeline app | Analysis app | Dataset browser |
| --- | --- | --- | --- |
| **I use the windows.** Start with the guide: what the tool does, a typical session, common tasks, in plain words. Then the reference pages, as you need them. | [Pipeline app guide](Pipeline-App-Guide) → [App overview](App-Overview) and a page per tab | [Analysis app guide](Analysis-App-Guide) → [Analysis app](Analysis-App) | [Dataset browser guide](Dataset-Browser-Guide) → [Dataset browser](Dataset-Browser) |
| **I write scripts.** Every window is a front end for classes and functions you can call yourself. | [Scripting overview](Scripting-Overview) → [Pipeline configs](Pipeline-Configs) → [Loading outputs](Loading-Outputs) | [Analysis scripting](Analysis-Scripting) → [Analysis configs](Analysis-Configs) | [Dataset browser scripting](Dataset-Browser-Scripting) → [Toolbox connectors](Analysis-Toolbox-Exports) |

The sidebar follows the same split: one branch per tool, each with *Using the app* and *Writing scripts*.

## Getting started

1. [Installation](Installation): MATLAB, the repository on the path, and (for spike sorting) a Python environment with Kilosort4.
2. [Quick start](Quick-Start): a 15-minute tour on a made-up project the pipeline app writes for you, from scan to figures. No data needed.
3. The guide of the tool you need, from the table above.

[Platforms](Platforms) says what runs on Windows, macOS and Linux.

## Tag your recordings

Put short tags on your recordings as soon as they are scanned: the brain area, the cohort, the condition, `pilot`. Every tool filters by them, so "the OFC recordings of cohort 3, without the pilots" is a couple of clicks in the analysis app and the dataset browser, or one line in a script. Tags travel with the data into results and reports, and they never change any processing, so tag freely. How, and good habits: [Tag your datasets](Pipeline-App-Guide#tag-your-datasets); in scripts: [Select datasets by tag](Scripting-Overview#select-datasets-by-tag).

Where a tag says which group a recording is in, a *variable* records a value on it: the probe's depth, a dose, a cohort number. Variables travel with the data too, into the output files, the result tables (a `var_probeDepth` column) and the reports: [Record values on your datasets](Pipeline-App-Guide#record-values-on-your-datasets).

## Key terms

| Term | Meaning |
| --- | --- |
| **Dataset** | One recording (one recording folder), and everything the pipeline made from it. |
| **Project** | A folder holding many recordings; the apps scan it for datasets. |
| **Config** | All the settings of a tool, saved as a `.json` file and opened again to repeat the same processing or figures on other recordings. The pipeline and the analysis app each have their own; the dataset browser saves *settings files*. |
| **Manifest** | `<Name>_manifest.json`, next to each recording: what was decided about that one recording (its probe, bad channels, artifact periods, sorted output, behavior file, trial cuts, tags, variables) and how every output file was made. |
| **Output folder** | Where a dataset's processed files go: `<output root>/<Name>`, or the recording's own folder when no output root is set. |
| **Unit** | A sorted neuron (from Kilosort4 or phy), named like `su042_1255_260908T1039`: class and cluster, subject, recording start. *Detected* spikes are threshold crossings per channel, without sorting. |
| **Epoch** | The stretch of time around one event (a stimulus onset, say) that a figure or the dataset browser uses. |
| **Tags** | Words you give datasets (a brain area, a cohort) to filter them in every app. |
| **Variables** | Values you record on datasets (a probe depth, a dose), each with a name, a label and optional units. |

## Requirements

| Needed for | Requirement |
| --- | --- |
| Everything | MATLAB R2023a or later (developed on R2025a, on Windows) with the **Signal Processing Toolbox** |
| Response statistics, auROC, error bands, the trial panels' tests, automatic bad channels, the neuroGLM fit | Statistics and Machine Learning Toolbox |
| Moving and resizing figure panels with the mouse (the analysis app's **Arrange**) | Image Processing Toolbox |
| Computing several datasets or figure pages at once (optional) | Parallel Computing Toolbox |
| Spike sorting and the probe designer | A conda environment with Kilosort4, probeinterface and PyTorch (GPU recommended); `spikeinterface[full]` in it for the SpikeInterface sorters |
| Manual curation (optional) | A separate `phy` conda environment |
| NWB export (optional) | A Python with pynwb and nwbinspector |
| Toolbox connectors (optional) | The toolbox itself: [Chronux](http://chronux.org) (bundled in `toolboxes/chronux`), [FieldTrip](https://www.fieldtriptoolbox.org/), [neuroGLM](https://github.com/pillowlab/neuroGLM), the [mTRF-Toolbox](https://github.com/mickcrosse/mTRF-Toolbox), [iCSD](https://github.com/dstolz/iCSD) or [kCSD-python](https://github.com/Neuroinflab/kCSD-python) |
| The analysis app's STRF panel (optional) | [stimgen](https://github.com/dstolz/stimgen) on the MATLAB path |
| The lab database (optional) | The [CarasLabDB](https://github.com/dstolz/CarasLabDB) repository on the MATLAB path, the Database Toolbox, and MATLAB R2024a or later |

[Installation](Installation) has the step-by-step setup.

## In four lines

```matlab
addpath_nogit('C:\src\ephys_analysis')   % once per MATLAB session: the repository and its folders
EphysPipelineApp                         % process recordings
EphysFigGenApp("D:\EPHYS")               % figures of the processed recordings
DatasetBrowser("D:\EPHYS")               % one matrix over many recordings
```

No data yet? In the pipeline app choose **File → Create synthetic test project...**, or run `makeSyntheticProject("D:\scratch\synthetic_ephys")`: recordings, behavior sessions, sorted units and a ready config, to try every tool on.

## Where things are in the repository

| Folder | Holds |
| --- | --- |
| [`pipeline/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline) | The pipeline app and its classes, probe maps (`pipeline/probes`), starting-point configs (`pipeline/pipeline_configs`) |
| [`analysis/`](https://github.com/dstolz/ephys_analysis/tree/main/analysis) | The analysis app, the dataset browser and the analysis functions |
| [`analysis/browser_scripts/`](https://github.com/dstolz/ephys_analysis/tree/main/analysis/browser_scripts) | The scripts the dataset browser runs on its result: a basic summary, FieldTrip, Chronux, neuroGLM, mTRF, iCSD, kCSD |
| [`analysis/scripts/`](https://github.com/dstolz/ephys_analysis/tree/main/analysis/scripts) | Worked example scripts |
| [`documentation/`](https://github.com/dstolz/ephys_analysis/tree/main/documentation) | The reference documents most of this wiki is made from |
