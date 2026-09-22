`EphysPreprocessingApp` is a MATLAB GUI for preprocessing a project of recordings. It edits **one pipeline config** at a time and runs it over the scanned recordings. This page explains the pieces that every tab shares. The tab pages (listed in the sidebar) cover each tab's controls.

```matlab
EphysPreprocessingApp            % open the window

Or ...

app = EphysPreprocessingApp;     % ... and keep a handle for scripting (app.Config, app.Project)
```

At launch the app restores its preferences and reopens the last config file you used (or starts an *Untitled* config) on the Project tab.

## Window layout

![Main window](images/app-project-tab.png)

| Part | What it is |
| --- | --- |
| **Title bar** | `Ephys preprocessing - <config name>  [<file>.json]`. A leading `* ` means the config has unsaved changes. |
| **Menu bar** | **File**, **Dataset**, **Run** and **Help** menus, below. |
| **Tab strip** | One button per tab, coloured by the tab's state. The open tab is bold and underlined in blue. |
| **Tab page** | The controls of the open tab. |
| **Status bar** | The last action on the left, and a suggested next step (*Next: ...*) on the right. |

### Menus

| Menu | Items |
| --- | --- |
| **File** | **New config** (Ctrl+N), **Open config...** (Ctrl+O), **Open recent** (last 8 files), **Save config** (Ctrl+S), **Save config as...**, **Export copy of config...**, **Generate script** → *Compact (loads the saved config)...* or *Standalone (every parameter written out)...*, **Create synthetic test project...**, **Open analysis app...** (see [below](#the-analysis-app)), **Close** |
| **Dataset** | Chooses the [active dataset](#the-active-dataset-and-the-ticked-datasets). The top of the menu lists the datasets ticked in the Project table, with the active one checked. **All datasets** lists every scanned dataset. |
| **Run** | **Validate config**, **Plan**, **Run pipeline** (Ctrl+R), **Dry run**, **Cancel**: the same as the buttons on the [Run tab](Run-and-Flow-Tabs#run-tab) |
| **Help** | Pages of this wiki, opened in your browser: **Help for this tab** (the page of the tab that is shown), **Documentation home**, **Quick start**, **App overview**, **Output files**, **Troubleshooting and FAQ**, **Scripting guide**, **Pipeline configs**, **Developer reference**. Then **Report an issue on GitHub...** and **Request a feature on GitHub...** ([below](#reporting-an-issue)). If no browser opens, an alert shows the address |

Opening another config, New config and Close ask first when there are unsaved changes (**Save** / **Discard** / **Cancel**). Closing the window also cancels a running pipeline, stops the resource monitor and saves the app preferences. Python processes that are sorting in the background keep running. So does a copy in progress: the app asks first (**Close anyway** / **Stay open**), because nothing is then left to verify the copy or write its `session_manifest.json`; **Copy selected** again later completes and checks it.

### The tab strip

The tabs are in workflow order:

| Tab | Use it to |
| --- | --- |
| [Copy](Copy-Tab) | copy a subject's sessions (Intan or Open Ephys recording + Epsych2 file) from the source (the NAS) to local folders, by hand or automatically at an interval ([scheduled copy](Copy-Tab#scheduled-copy)); stitch restarted ePsych sessions |
| [Project](Project-Tab) | name the config, scan a folder for recordings (Intan, Open Ephys, binary), choose datasets, set the output root, match Epsych2 sessions |
| [Trials](Trials-Tab) | review and approve how Epsych2 trials pair with the trial digital line, name the digital lines, prefetch the lines of many datasets |
| [Probe](Probe-Tab) | pick probe maps, assign them, exclude bad channels |
| [Artifacts](Artifacts-Tab) | set up automatic artifact detection, preview it, list manual periods |
| [Sorting](Sorting-Tab) | configure Kilosort4 (through SpikeInterface, or natively), associate sorted output, open phy |
| [Signals](Signals-Tab) | derive LFP / MUA / SPIKE / AUX signals |
| [Spikes](Spikes-Tab) | detect spikes by threshold and/or collect sorted units |
| [Export](Export-Tab) | write files for analysis toolboxes (Chronux and FieldTrip so far), and the same data cut into event epochs |
| [Diagram](Run-and-Flow-Tabs#flow-tab) | see a diagram of what the config does; click a box to open its settings |
| [Run](Run-and-Flow-Tabs#run-tab) | validate, plan, run, watch progress, results and the computer's load |
| [Visualize](Visualize-Tab) | plot the raw data, mark artifact periods by hand |
| [Review](Review-Tab) | inspect sorted units, add notes, open phy |
| [Clean up](Clean-Up-Tab) | free local disk space once datasets are preprocessed: raw recordings that still have a copy on the source, sorter copies of the recording |

Each button's colour sums up its tab's state. Hover over a button for the reason.

| Colour | State | When |
| --- | --- | --- |
| green | ready | step enabled with no config issues. Project: datasets scanned. Probe: every selected dataset has a probe, or a default probe will be used. Trials: every pairing approved |
| amber | needs attention | config warnings for that tab. Project: nothing scanned. Probe: selected datasets without a probe and no default probe. Trials: some pairings not approved yet |
| red | error | config errors for that tab. A run refuses to start |
| grey | disabled | Artifacts, Sorting, Signals, Spikes, Export: the step is switched off |
| blue | busy | Run, while the pipeline is running. Copy, while a copy runs in the background |
| white | neutral | Copy (when no copy runs), Diagram, Visualize, Review and Clean up. Probe and Trials when there is nothing to judge |

## Two kinds of state: the config and the manifests

Everything you set in the app is stored in one of three places. Knowing which explains what gets saved and what gets shared.

| Where | What | Saved by |
| --- | --- | --- |
| **The pipeline config** (a `.json` file) | Every step's settings, which steps are enabled, the project root and output root, the name pattern, the Open Ephys reading options, the digital-line names, the dataset selection | **File → Save config**. `*` in the title bar means unsaved changes |
| **Each dataset's manifest** (`<Name>_manifest.json` in the recording folder) | Things that belong to one recording: its probe map, excluded channels, manual artifact periods, the associated sorted-output folder, the associated Epsych2 session, the approved trial cuts | Immediately, when you change them. A config never holds them |
| **App preferences** (MATLAB `setpref`, group `EphysPreprocessingApp`) | Window position, probe folder, phy command, recent configs, table column orders, Trials parameter columns and labels, Visualize display options, Copy tab settings, the Run tab's diagram and monitor switches, Clean up choices | On close and on several actions |

So the same config can run on another project, and per-recording decisions survive a rescan, a new config, or a script that runs the same recordings. The manifest is the only file the pipeline writes into a raw recording folder, apart from the Open Ephys part folders a scan creates in **one dataset per recording** mode ([Project tab](Project-Tab#open-ephys-sessions)) and the record the [Clean up tab](Clean-Up-Tab) leaves. Recording files themselves are never modified; only the Clean up tab deletes any, and only local copies whose source still holds them.

Controls are bound to the config as you edit them. A few are not:

| Not in the config | Stored in |
| --- | --- |
| **Probe folder**, **Phy command** | preferences |
| **Exclude channels**, the trial-cut spinners, manual artifact periods | the dataset's manifest |
| **Show channel numbers**, the Spikes preview length, the Dataset boxes | nowhere |

## The active dataset and the ticked datasets

Controls act on one of two targets:

- **The ticked datasets** are the rows ticked in the **Select** column of the Project table. Runs, plans and step tables act on them. **With nothing ticked, they act on every dataset.** The ticks are saved in the config (`Project.Selection` / `Project.Datasets`).
- **The active dataset** is the one dataset that single-dataset controls act on. Once a project is scanned, there is always exactly one.

You choose the active dataset in any of three places, and all of them always show the same one:

1. click a row of the **Project** table (the active row is bold on light blue);
2. the **Dataset** menu (ticked datasets at the top, every dataset under **All datasets**);
3. the **Dataset** box on the Trials, Probe, Artifacts, Sorting, Spikes, Visualize and Review tabs. The box lists the ticked datasets (every dataset when none are ticked), plus the active one if it is not ticked.

| Acts on the **active dataset** | Acts on the **ticked datasets** (all when none) |
| --- | --- |
| everything on the Trials tab except **Prefetch ticked** | **Run pipeline**, **Dry run**, **Plan** |
| Probe: **Exclude channels**, the channel-count check | **Run this step** on any tab |
| Artifacts: **Detect / Preview**, the manual periods table | the Signals and Export target tables |
| Sorting: **Use folder...**, **Use auto**, **Open in phy**, **Optimize for probe** | Probe: **Assign to selected datasets** (the active dataset when none are ticked) |
| Spikes: **Preview** | Project: **Find sessions for selected** |
| Export: **Epochs to workspace** | Trials: **Prefetch ticked** (ticked only: with none ticked it asks you to tick some) |
| Visualize: **Plot**; Review | Clean up: **Preview** and **Remove files...** |
| Project: **Associate file...**, **Clear**, **Open in phy** | |

When the active dataset changes, the app clears what it showed for the previous one: a loaded trial pairing, the artifact preview and the spikes preview. The Review tab loads the new dataset's sorted output. A Visualize plot stays on screen, but the status line says it shows another dataset, and artifact marking is off until you press **Plot** again.

## A typical session

1. **Copy** (if the recordings are still on the NAS): find the subject's sessions, **Preview (dry run)**, **Copy selected**. The copy runs in the background, and the copied sessions open as the project. Or save a **scheduled copy** once, and new sessions arrive on their own.
2. **File → New config** (or open a saved one) and name it on the **Project** tab.
3. **Project**: set **Project root**, press **Scan**, set **Output root** and **Name pattern** (and the Open Ephys options, for Open Ephys sessions). Tick the datasets to process.
4. **Behavior**: a copied session's Epsych2 file is associated at the scan. Otherwise point the **Project → Behavior** panel at the Epsych2 files and match sessions. **Trials**: name the digital lines if needed (Open Ephys `TTL4` → `InTrial`), then review and approve each dataset's pairing, or let **Auto approve when the counts match** approve the clean ones.
5. **Probe**: choose a probe map. Assign it or make it the default, and enter each recording's bad channels.
6. **Artifacts** (optional): tune and preview detection. Mark periods by hand on **Visualize**.
7. Enable and set up the steps you need: **Sorting**, **Signals**, **Spikes**, **Export**. The **Diagram** tab shows what the config will do.
8. **Run**: **Validate config**, **Plan (writes nothing)**, **Run pipeline**.
9. **File → Save config**. Generate a script too if you want one.
10. **Review**: inspect the sorted units, curate in phy, then rerun **Spikes** / **Export** to pick up the curation.
11. **Clean up** (optional): once the outputs are written, free the local disk space the raw recordings and sorter copies take.

Each step tab also has **Run this step**, which runs just that step over the ticked datasets.

## The status bar's suggestions

The right side of the status bar suggests a next action from the project state:

- scan a project;
- assign probes (when some datasets have none and no default probe is set);
- run the pipeline (with the count of sorted datasets);
- once every dataset has sorted output, run the remaining steps or open Review.

Tabs also post their own hints there. After a scan that found Open Ephys sessions whose names do not match **Name pattern**, it suggests `{SubjectID}_{Date:yyyy-MM-dd}_{Time:HH-mm-ss}*`.

## The analysis app

**File → Open analysis app...** opens `EphysAnalysisApp`, a separate window for quick-look figures of this project's outputs (PSTHs, evoked potentials, rates, tuning, probe maps). With a project root set, it opens on that root, output root, name pattern and Open Ephys recording mode; otherwise on its own last config. It reads the files the pipeline wrote and changes nothing here. It lives in the repository's `analysis` folder: if that folder is not on the path, the menu item says so. See [Analysis app](Analysis-App).

## Reporting an issue

**Help → Report an issue on GitHub...** and **Help → Request a feature on GitHub...** compose a GitHub issue from the session you are in. Both open one dialog: a title, a box for what happened (or what you would like the app to do), tick boxes for what to send, and a preview of the report exactly as it will be sent.

| Ticked | What it sends |
| --- | --- |
| **System info** | MATLAB release and platform, OS, threads, memory, GPUs, the Python interpreters (`pyenv` and the Sorting tab's), installed toolboxes, and the repository folder with its git commit, branch and whether it has uncommitted changes |
| **Pipeline options** | the working config as the controls hold it now (name, file, unsaved edits, enabled steps, roots, dataset counts, active dataset, selected tab, whether a run is going), and the whole config as JSON. **This carries your file paths** |
| **Logs and last error** | the last 60 lines of the Run, Kilosort and Copy logs, and the error the last run stopped on, with its stack |

A bug report starts with all three ticked, a feature request with only the system info. Untick anything you would rather not send. Nothing leaves the app until you press a button:

- **Open on GitHub** puts the whole report on the clipboard and opens the repository's new-issue form with the title, the report and the label (`bug` or `enhancement`) filled in. Nothing is filed until you submit it there. A report too long for the address is cut at a line boundary and says so: paste the whole of it from the clipboard.
- **Copy report** puts the report on the clipboard and leaves the dialog open, for filing it elsewhere.

## Preferences

Preferences hold only what is not part of a config. They live in the MATLAB preference group `EphysPreprocessingApp`:

| Key | Contents |
| --- | --- |
| `FigurePosition` | window position and size (clamped to the screen) |
| `ProbeFolder`, `PhyCmd`, `ReviewFolder`, `ScriptFolder` | paths used by the Probe, Sorting, Review tabs and **Generate script** |
| `LastConfigFile`, `RecentConfigs` | reopened at launch; **File → Open recent** |
| `DatasetsColumnOrder` | Project table column order |
| `TrialsParamColumns`, `TrialsColumnOrder`, `TrialsLabelParams` | Trials table parameter columns, column order, plot labels |
| `VizOptions` | Visualize settings: channels, window, filters, reference, detrend, trace spacing |
| `CopyOptions` | Copy tab settings (subject, roots, pairing and copy options; not the dates) |
| `ShowRunDiagram`, `MonitorResources` | the Run tab's **Show the run diagram** and **Monitor CPU, memory, disk and GPU** switches |
| `CleanupOptions` | the Clean up tab's kinds of file to remove and **Show the files that remain** |

To reset them, close the app and run `rmpref('EphysPreprocessingApp')`. The scheduled copy is not a preference: it keeps its own settings file, which its Windows task reads.

## What the app writes

| File | Written when |
| --- | --- |
| pipeline config `.json` | **File → Save config / Save config as... / Export copy of config...** (dialogs start in `pipeline/pipeline_configs`) |
| generated `.m` script | **File → Generate script** |
| `<recording folder>/<Name>_manifest.json` | scan, probe assignment, exclusions, manual artifact edits, sorted-output and Epsych2 associations, **Approve pairing** / **Mark unreviewed** (and an automatic approval), sorting launch and completion |
| Open Ephys part folders (`openephys-part.json`) inside a session folder | a scan with **one dataset per recording** |
| `<output folder>/<Name>_events.mat` | Trials **Load** or **Prefetch ticked** (a cache of the digital lines) |
| `<output folder>/<Name>_behavior.mat` | behavior step, or Trials **Write behavior .mat** |
| `<output folder>/<Name>_artifacts.json` | artifacts step (cache) |
| `<output folder>/kilosort4/...`; with the native engine also `<output folder>/<Name>.bin` + `.json` | Sorting step |
| `<Name>_extract_<TYPE>.mat`, `<Name>_spikes.mat`, `<Name>_chronux.mat`, `<Name>_fieldtrip.mat`, `<Name>_epochs.mat` | Signals, Spikes, Export steps |
| `cluster_notes.tsv` next to the sorted output | a Review **Notes** edit |
| probe `.json` / `<probe>.ks4.json` in the probe folder | Import, the probe designer, a Notes edit; **Optimize for probe** |
| a diagram `.html` | Diagram **Save as HTML...**; **Open in Browser** writes one to a temporary file |
| `<Destination>/<SUBJ>/<recording folder>/...` | Copy **Copy selected**, and each scheduled run |
| `%LOCALAPPDATA%\ephys_analysis\copy_jobs\<batch>\` | while a copy batch is in flight; removed when it ends |
| `%LOCALAPPDATA%\ephys_analysis\copy_schedule\...` (the settings, the log, the last run) and the Windows task `\ephys_analysis\Copy sessions (<user>)` | Copy **Save schedule**; each scheduled run |
| `<recording folder>/<Name>_cleanup.json`, and **deletes** the files the preview marks Remove | Clean up **Remove files...**, after its confirmation |
| `<parent>/synthetic_ephys/...` | **File → Create synthetic test project...** |

The **output folder** of a dataset is `<Output root>/<Name>` when an output root is set, otherwise the recording folder. Raw recording files, and the NAS, are only ever read, except that the Clean up tab deletes local copies of raw files whose source still holds them.

## Driving the app from the command line

```matlab
app = EphysPreprocessingApp;
app.openConfigFile("D:\EPHYS\my_pipeline.json");
app.onScan();                        % same as the Scan button
cfg = app.Config;                    % the working EphysPipelineConfig
P   = app.Project;                   % the scanned EphysProject
app.selectDataset(2);                % make dataset 2 active
app.runPipeline(Steps="spikes");     % same as Run this step on the Spikes tab
```

The internals are covered in [API: EphysPreprocessingApp](API-EphysPreprocessingApp).
