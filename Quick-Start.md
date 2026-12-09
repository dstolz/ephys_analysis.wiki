A 15-minute tour of the pipeline app on a synthetic project: made-up recordings with a known answer, so you can learn every step without real data. At the end you open the same project in the analysis app and the dataset browser to look at the results.

You need MATLAB and this repository on the MATLAB path ([Installation](Installation), steps 1–2). You do not need Python or any real data.

<!-- toc -->
**Contents**

- [1. Start the app](#1-start-the-app)
- [2. Create a synthetic test project](#2-create-a-synthetic-test-project)
- [3. Review the trial pairing](#3-review-the-trial-pairing)
- [4. Run the pipeline](#4-run-the-pipeline)
- [5. Look at the sorted units](#5-look-at-the-sorted-units)
- [6. Save the config, or write a script](#6-save-the-config-or-write-a-script)
- [Next: look at the results](#next-look-at-the-results)
  - [The analysis app: figures and reports](#the-analysis-app-figures-and-reports)
  - [The dataset browser: one table over many datasets](#the-dataset-browser-one-table-over-many-datasets)
- [Next: your own recordings](#next-your-own-recordings)

<!-- /toc -->

## 1. Start the app

```matlab
addpath_nogit('C:\src\ephys_analysis')   % once per MATLAB session
EphysPipelineApp
```

A small startup window shows the app's progress, then the main window opens on the **Project** tab. It reopens the config (the saved list of settings) you used last, or starts a new one called *Untitled*. If that config points at a project folder, the app scans it for you.

Across the top is a row of buttons, one per tab, in the order you work through them: Copy, Project, Trials, Probe, Artifacts, Sorting, Signals, Spikes, Export, Analysis, Diagram, Run, Review, Visualize, Synthetic, Clean up. Their colors show each step's state (green is ready, amber needs attention, red is an error, gray is switched off); see [App overview](App-Overview#the-tab-strip). The status bar at the bottom suggests what to do next.

Stuck on any tab? **Help → Help for this tab** opens its page of this wiki in your browser.

## 2. Create a synthetic test project

1. **File → Create synthetic test project...**
2. Choose a parent folder. The project is written into a `synthetic_ephys` subfolder there. (If the current config has unsaved changes, the app asks first whether to save or discard them.)
3. Choose a size:
   - **Standard**: 30 kHz, 16 channels, 12 trials per session, about 250 MB;
   - **Small**: 20 kHz, 8 channels, 6 trials per session, about 40 MB.
4. Choose a recording format: **Intan RHX** (used below) or **Open Ephys**, a GUI session. For Open Ephys a third question picks its record format: **Binary**, **Open Ephys format** or **NWB**. An Open Ephys project comes with the Open Ephys name pattern and its digital lines already named (`TTL4=InTrial`, …), so the rest of this tour works the same. (The [Synthetic tab](Synthetic-Tab) designs datasets of your own.)

A progress window follows. Then the app opens the config it wrote (`synthetic_pipeline.json`) and scans the project. The project holds four recordings. Each has the pieces a real session would have:

- raw recording files with brain-like signals, spiking units, 60 Hz noise and two artifacts (stretches of bad signal; one saturates the amplifier);
- six digital lines, including `InTrial`, which is on during each trial;
- three accelerometer inputs;
- an Epsych2 behavior session (the behavior program's own record of the trials);
- a ground-truth set of sorted units, where Kilosort4 would have put them.

The project folder also has a `README.txt` that lists what each dataset should show.

![Project tab after creating the synthetic project](images/quickstart-project-tab.png)

The **Datasets** table has one row per recording:

- **Select**: tick rows to choose what a run processes. With nothing ticked, every dataset runs.
- A click on a row makes it the **active dataset** (bold, on light blue). Controls on the other tabs that work on one dataset use the active one.
- **Probe**, **Sorting** and **Behavior** show what is already associated: the probe map, the sorted units (for example `auto: 9 good units`) and the behavior session with its pairing status.

The four recordings differ in how the recording covers its behavior session, so the next step has one case of each kind to review:

| Dataset | Scenario | What happened | How to resolve it on the Trials tab |
| --- | --- | --- | --- |
| 1 | clean | recording covers every trial | approve as is |
| 2 | late-start | recording started during trial 3 | cut 3 trials and 1 interval from the start |
| 3 | early-stop | recording stopped during trial 10 | cut 3 trials and 1 interval from the end |
| 4 | spurious | an extra 40 ms `InTrial` pulse before trial 1 | cut 1 interval from the start |

## 3. Review the trial pairing

The behavior program records one row per trial. The recording has one `InTrial` interval (one stretch where the line is on) per trial. The pipeline pairs them **in order**: trial 1 with the first interval, and so on. You check that the counts agree and approve.

1. Open the **Trials** tab. In **Dataset**, choose the first dataset and press **Load**.
2. The summary says `12 of 12 trial(s) paired in order with 12 InTrial interval(s)`. Press **Approve pairing**.
3. Choose the second dataset and press **Load**. The summary turns red and starts with a warning:

![Trials tab: count mismatch on the late-start dataset](images/quickstart-trials-mismatch.png)

The session has 12 trials but the recording has only 10 `InTrial` intervals:

- the first interval is **partial** (orange), because it begins at the first sample of the recording;
- the last two trials have nothing left to pair with (**unpaired**, red).

The recording started during trial 3.

4. Under **Resolve a count mismatch (this dataset)**, find the grid headed **Cut from the** with columns **start** and **end**. In the **Trials** row set **start** to `3`, and in the **InTrial intervals** row set **start** to `1`. The pairing is redone at once: trials 1–3 are **cut** (gray), and trial 4 pairs with interval 2.
5. Press **Approve pairing**. The cuts are saved with the dataset (its manifest file), not in the config.

![Trials tab: the mismatch resolved by cutting from the start](images/quickstart-trials-resolved.png)

The bars under the table show every digital line over the recording. Right-click the table to add behavior parameters as columns (here `TrialType` and `RespCode`), or the plot to label each trial.

With many recordings, two shortcuts save most of this. Tick **Auto approve when the counts match** and a pairing is approved as soon as it is loaded, if it needs no cuts. **Prefetch ticked** reads the digital lines of every ticked dataset in one go (and, with auto approval, approves each one that needs no cuts), so only the mismatches are left to open. See [Trials tab](Trials-Tab#auto-approval).

## 4. Run the pipeline

1. On the **Project** tab, tick the first two datasets.
2. Open the **Diagram** tab to see what the config will do to the data, step by step. Click any box to jump to its setting.
3. Open the **Run** tab. The **Steps** list shows which steps the synthetic config switches on:
   - behavior, artifacts, signals and spikes are on;
   - sorting is off, because it needs Python (the sorted units are already there);
   - analysis is off, because it needs an analysis config saved from the [analysis app](Analysis-App);
   - export writes NWB files, which also need Python; leave it unticked for this tour.
4. Press **Validate config**. The **Issues** table lists any problems. A warning that no output root is set (so outputs go next to each recording) is expected. Warnings don't block a run; errors do.
5. Press **Show plan** to see what each step would do for each dataset (it runs and writes nothing).
6. Press **Run pipeline**, then **Run** in the question that asks first which steps run on which datasets. The bars show how far the run is, the **Log** gets a line for each event, and the diagram on the right shows the step under way.

![Run tab after the pipeline finished](images/quickstart-run-results.png)

The results table has one row per step and dataset:

- behavior gives three rows: `behavior`, `behavior:pairing` and `behavior:file`;
- signals gives one row per file written.

A failure on one dataset is recorded and the run goes on with the next. In each recording folder you now have:

| File | From step | What it is |
| --- | --- | --- |
| `<Name>_behavior.mat` | behavior | the trials, with the paired onset and offset of each |
| `<Name>_artifacts.json` | artifacts | the artifact periods found (a cache) |
| `<Name>_extract_LFP.mat`, `_MUA.mat`, `_AUX.mat` | signals | the derived signals |
| `<Name>_spikes.mat` | spikes | spikes found by a simple threshold (the sorted units stay in the sorter's `kilosort4` folder) |
| `<Name>_events.mat` | Trials tab | the digital lines, saved so they are not read again |

The project folder gains two files too: `pipeline_runs/<runId>_Synthetic_test_project.json`, the record of this run (steps, datasets, settings, code version and results), and `pipeline_Synthetic_test_project.m`, the config written as a script, which each run saves (**Save the pipeline script on each run**, Project tab). [Output files](Output-Files) says what is in each file.

## 5. Look at the sorted units

Open the **Review** tab. It loads the active dataset's sorted units and shows:

- a **Datasets** table across the top, a row per dataset, showing where each one's sorting stands (its sorter, units, good units, and when phy last saved); a click on a row makes that dataset active;
- a summary, with how many units meet the good-unit criteria;
- a units table (group, shank, peak channel, position, spike count, firing rate, amplitude, contamination, the quality measures with a **QC** column, and **Notes**);
- the selected unit's inter-spike intervals, autocorrelogram and amplitude over time, its spikes at every site of its shank, and units per shank and firing rates.

Click a unit row to focus the plots on it. Type in its **Notes** cell to save a note next to the sort (the curation program phy reads the same file). **QC report** writes a quality page for the whole sort and opens it in your browser. **Plot in new figure** draws the selected units (Ctrl+click for more), each on every channel of its shank, in a figure of their own. See [Review tab](Review-Tab). To see the raw traces with the units over them, use the [Visualize tab](Visualize-Tab).

![Review tab with a unit selected](images/quickstart-review-tab.png)

## 6. Save the config, or write a script

- **File → Save config** (Ctrl+S) saves your settings as a config file. **File → Open config...** (Ctrl+O) reopens it; **Open recent** lists the last ones.
- **File → Generate script → Compact (loads the saved config)...** writes a short MATLAB script that loads the config and runs each step.
- **File → Generate script → Standalone (every parameter written out)...** writes every setting into the script instead.

You never have to use scripts, but they let you repeat a run without the app ([Running pipelines from scripts](Running-Pipelines-from-Scripts)).

## Next: look at the results

The pipeline has finished with the data. Two other windows show what it found. Both open on the same project folder, so give them the `synthetic_ephys` folder you chose in step 2.

### The analysis app: figures and reports

1. In the pipeline app, choose **File → Open analysis app...** (or the analysis-app tool on the toolbar). It opens on this project's folder, scans it and lists the datasets on its **Data** tab. Without the pipeline app open, type `EphysFigGenApp("D:\scratch\synthetic_ephys")`, with your own folder.
2. On the **Data** tab, the **Run** column ticks the datasets to draw. Click a row to make it the active dataset.
3. On the **Alignment** tab, align to the `Stim` onset and set **Group by** to `Depth`.
4. On the **Figures** tab, press **Add** to start a figure. A window asks for its first panel: pick *Raster over PSTH* under **Saved figures** (a unit's raster above its PSTH, a histogram of spike rate around the event). The preview draws it for the active dataset.
5. On the **Export** tab, tick the file types you want, press **Run**, then **Open report**. The figure files and the report go to an `analysis` folder in the project folder (**Open figure folder** opens it).

A figure the data cannot draw shows a gray square with a red cross instead; point at it to see why: see [Why is my figure skipped?](Analysis-App#why-is-my-figure-skipped). The full walk-through is in the [Analysis app quick start](Analysis-App#quick-start) and the [Analysis app guide](Analysis-App-Guide).

### The dataset browser: one table over many datasets

The dataset browser pools many datasets into one result: say, the average response of every unit across all of a subject's sessions. It has no menu entry in the pipeline app; open it from MATLAB:

```matlab
DatasetBrowser("D:\scratch\synthetic_ephys")   % your own folder
```

The window lists the project's datasets. Filter them by subject, tag or search words, tick the ones to use in the **Use** column, set the event and the time window on the **Event** tab of the **Settings** panel, and press **Compute**. A summary line says what you got, and the window remembers its choices for next time. The [Dataset browser guide](Dataset-Browser-Guide) walks through it; [Dataset browser](Dataset-Browser) is the full reference.

![The dataset browser after a Compute on the synthetic project](images/quickstart-dataset-browser.png)

The browser can also hand its result to other toolboxes (FieldTrip, Chronux, neuroGLM, mTRF, current source density) through its post-processing scripts; the guide says how.

## Next: your own recordings

1. Recordings still on the lab share? Copy them with the [Copy tab](Copy-Tab), by hand or with a scheduled copy that brings new sessions over on its own. Otherwise set **Project root** on the [Project tab](Project-Tab) and press **Scan**. Intan RHX, Open Ephys and TDT Synapse recordings are all read; for Open Ephys, see [Open Ephys sessions](Project-Tab#open-ephys-sessions).
2. Set the **Name pattern** so each dataset name splits into subject, date and time. Sorted units are labeled from it.
3. Assign a probe map (by hand, or by rules that match subjects) and exclude channels on the [Probe tab](Probe-Tab). Noisy or dead channels can be left out of every step with **Leave out bad channels** on the [Artifacts tab](Artifacts-Tab).
4. Sessions copied by the Copy tab come with their behavior file associated. Otherwise match them (Project tab, **Behavior** panel). Then review the pairings on the [Trials tab](Trials-Tab). Tags ([Project tab](Project-Tab#dataset-tags)) help you group and find datasets later, and variables record values such as a probe depth or a dose ([Dataset variables](Project-Tab#dataset-variables)).
5. Turn on the steps you want on their tabs, check them on the [Run tab](Run-and-Flow-Tabs#run), and save the config.
6. For spike sorting, set up Python ([Installation](Installation), steps 3–6) and use the [Sorting tab](Sorting-Tab).
7. Look at the results in the analysis app and the dataset browser, as above.
8. Once the outputs are written, free the disk space the local raw recordings take on the [Clean up tab](Clean-Up-Tab).

Something not working? See [Troubleshooting and FAQ](Troubleshooting-and-FAQ).
