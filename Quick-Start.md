A 15-minute tour of the app on a synthetic project. You need MATLAB and this repository on the path ([Installation](Installation), steps 1–2). No real data and no Python are needed.

## 1. Start the app

```matlab
addpath_nogit('C:\src\ephys_analysis')   % once per MATLAB session
EphysPipelineApp
```

The window opens on the **Project** tab with a new, *Untitled* config. The strip of buttons across the top holds the tabs, in workflow order. Their colours show each step's state; see [App overview](App-Overview#the-tab-strip).

## 2. Create a synthetic test project

1. **File → Create synthetic test project...**
2. Choose a parent folder. The project is written into a `synthetic_ephys` subfolder there.
3. Choose a size:
   - **Standard**: 30 kHz, 16 channels, 12 trials per session, about 250 MB;
   - **Small**: 20 kHz, 8 channels, 6 trials per session, about 40 MB.
4. Choose a recording format: **Intan RHX** (used below) or **Open Ephys**, a GUI session; for Open Ephys a second question picks its record format, **Binary**, **Open Ephys format** or **NWB**. An Open Ephys project comes with the Open Ephys name pattern and its TTL lines already named (`TTL4=InTrial`, …), so the rest of this tour works the same. (`makeSyntheticProject` also writes TDT Synapse blocks and the universal binary format from a script; the [Synthetic tab](Synthetic-Tab) designs datasets of your own.)

The app writes four recordings, opens the config it wrote (`synthetic_pipeline.json`) and scans the project. Each recording has the pieces a real session would have:

- Intan RHX `*.rhd` files with LFP, spiking units, 60 Hz noise and two artifacts (one saturating the ADC);
- six digital lines, including `InTrial`, the trial line;
- three accelerometer inputs;
- an Epsych2 behavior session;
- ground-truth sorted output where Kilosort4 would put it.

![Project tab after creating the synthetic project](images/app-project-tab.png)

The **Datasets** table has one row per recording:

- **Select**: tick rows to choose what a run processes. With nothing ticked, every dataset runs.
- A click on a row makes it the **active dataset** (bold, light blue). Single-dataset controls on the other tabs work on the active dataset.
- **Probe**, **Sorting** and **Behavior** show what is already associated: the probe map, the sorted output (`auto: 9 units`) and the Epsych2 session.

The four recordings differ in how the recording covers its behavior session, so the next step has one case of each kind to review:

| Dataset | Scenario | What happened | How to resolve it on the Trials tab |
| --- | --- | --- | --- |
| 1 | clean | recording covers every trial | approve as is |
| 2 | late-start | recording started during trial 3 | cut 3 trials and 1 interval from the start |
| 3 | early-stop | recording stopped during trial 10 | cut 3 trials and 1 interval from the end |
| 4 | spurious | an extra 40 ms `InTrial` pulse before trial 1 | cut 1 interval from the start |

## 3. Review the trial pairing

Epsych2 records one row per trial. The recording has one `InTrial` interval per trial. The pipeline pairs them **in order** (trial 1 with the first interval, and so on). You check that the counts agree and approve.

1. Open the **Trials** tab. In **Dataset**, choose the first dataset and press **Load**.
2. The summary says `12 of 12 trial(s) paired in order with 12 InTrial interval(s)`. Press **Approve pairing**.
3. Choose the second dataset and press **Load**. The summary turns red:

![Trials tab: count mismatch on the late-start dataset](images/app-trials-mismatch.png)

The session has 12 trials but the recording has only 10 `InTrial` intervals:

- the first interval is **partial** (orange), because it begins at the first sample of the recording;
- the last two trials have nothing left to pair with (**unpaired**, red).

The recording started during trial 3.

4. Under **Resolve a count mismatch (this dataset)**, set **Epsych2 trials / start** to `3` and **InTrial intervals / start** to `1`. The pairing is redone at once: trials 1–3 are **cut** (grey), and trial 4 pairs with interval 2.
5. Press **Approve pairing**. The cuts are saved in the dataset's manifest, not in the config.

![Trials tab: the mismatch resolved by cutting from the start](images/app-trials-resolved.png)

The bars under the table show every digital line over the recording. Right-click the table to add Epsych2 parameters as columns (here `TrialType` and `RespCode`), or the plot to label each trial.

With many recordings, two shortcuts save most of this: tick **Auto approve when the counts match** and the first dataset is approved as soon as it is loaded; **Prefetch ticked** reads the digital lines of every ticked dataset in one go (and, with auto approval, approves each one that needs no cuts), so only the mismatches are left to open. See [Trials tab](Trials-Tab#auto-approval).

## 4. Run the pipeline

1. On the **Project** tab, tick the first two datasets.
2. Open the **Diagram** tab to see what the config will do to the data, step by step. Click any box to jump to its setting.
3. Open the **Run** tab. The **Steps** list shows which steps the synthetic config enables:
   - behavior, artifacts, signals, spikes and export are on;
   - sorting is off, because it needs Python;
   - analysis is off, because it needs an analysis config saved from the [analysis app](Analysis-App).
4. Press **Validate config**. One warning appears (no output root, so outputs go next to each recording). Warnings don't block a run; errors do.
5. Press **Plan (writes nothing)** to see what each step would do for each dataset.
6. Tick **Show the run diagram** if you want to watch the steps go by, then press **Run pipeline**.

![Run tab after the pipeline finished](images/app-run-results.png)

The results table has one row per step and dataset:

- behavior gives three rows: `behavior`, `behavior:pairing` and `behavior:file`;
- signals gives one row per file written;
- export gives one row per format.

A failure on one dataset is recorded and the run goes on with the next. In each recording folder you now have:

| File | From step | Contents |
| --- | --- | --- |
| `<Name>_behavior.mat` | behavior | the Epsych2 trials, with the paired onsets and offsets |
| `<Name>_artifacts.json` | artifacts | cached artifact periods |
| `<Name>_extract_LFP.mat`, `_MUA.mat`, `_AUX.mat` | signals | derived signals |
| `<Name>_spikes.mat` | spikes | threshold detections (the sorted units stay in the sort's `kilosort4` folder) |
| `<Name>_chronux.mat`, `<Name>_fieldtrip.mat` | export | toolbox-shaped files, with the sorted units and the detections |

The project folder gains two files too: `pipeline_runs/<runId>_Synthetic_test_project.json`, the run's record (its steps, datasets, config, code version and results), and `pipeline_Synthetic_test_project.m`, the config as a standalone script, which each run saves (**Save the pipeline script on each run** on the Project tab). See [Output files](Output-Files) for what is inside each file.

## 5. Look at the sorted units

Open the **Review** tab. It loads the active dataset's sorted output:
- a summary, with how many units meet the good-unit criteria;
- a units table (group, shank, peak channel, position, spike count, firing rate, amplitude, contamination, the quality metrics with a **QC** column, notes);
- the selected unit's inter-spike intervals, autocorrelogram and amplitudes over time, its spikes at every site of its shank, and units per shank and firing rates.

Click a unit row to focus the plots on it. Type in its **Notes** cell to save a note next to the sort (phy reads the same file). **QC report** writes the sort's unit-quality page. See [Review tab](Review-Tab).

![Review tab with a unit selected](images/app-review-tab.png)

## 6. Save the config, or generate a script

- **File → Save config** (Ctrl+S) writes the config JSON. **File → Open config...** reopens it; so does `EphysPipelineConfig.load` in a script.
- **File → Generate script → Compact (loads the saved config)...** writes a short `.m` file that loads the config and runs each step.
- **File → Generate script → Standalone (every parameter written out)...** writes every parameter as MATLAB literals instead.

See [Running pipelines from scripts](Running-Pipelines-from-Scripts).

## 7. Use the results in MATLAB

```matlab
P = EphysProject("D:\scratch\synthetic_ephys");   % the folder you chose + synthetic_ephys
P.refresh();
out = P.Datasets(1).outputs();    % finds this dataset's files wherever they were written

lfp   = out.LFP;         % lfp.Y.LFP is [nSamples x nChan], lfp.info.LFP.Fs the rate
beh   = out.Behavior;    % beh.trials: one row per trial, with TrialOnset / TrialOffset (s)
units = out.Units;       % sorted units: label, class, channel, times, ...
T = unitTable(units);    % one table row per unit
```

[Loading outputs](Loading-Outputs) covers this in depth. For quick-look figures instead (PSTHs, evoked potentials, rates, tuning), open **File → Open analysis app...**; see [Analysis app](Analysis-App).

## Next: your own recordings

1. Recordings still on the NAS? Copy them with the [Copy tab](Copy-Tab), by hand or with a scheduled copy that brings new sessions over on its own. Otherwise set **Project root** on the [Project tab](Project-Tab) and press **Scan**. Intan RHX, Open Ephys and TDT Synapse recordings are all read; for Open Ephys, see [Open Ephys sessions](Project-Tab#open-ephys-sessions).
2. Set the **Name pattern** so each dataset name splits into subject, date and time. Sorted units are labelled from it.
3. Assign a probe map (by hand, or by rules that match subjects) and exclude bad channels on the [Probe tab](Probe-Tab).
4. Sessions copied by the Copy tab come with their Epsych2 file associated. Otherwise match them (Project tab, **Behavior** panel). Then review the pairings on the [Trials tab](Trials-Tab).
5. Turn on the steps you want on their tabs, check them on the [Run tab](Run-and-Flow-Tabs#run), and save the config.
6. For spike sorting, set up Python ([Installation](Installation), steps 3–6) and use the [Sorting tab](Sorting-Tab).
7. Once the outputs are written, free the disk space the local raw recordings take on the [Clean up tab](Clean-Up-Tab).
