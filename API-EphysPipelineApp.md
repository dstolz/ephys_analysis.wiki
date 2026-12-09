`EphysPipelineApp` is the pipeline app: a programmatic `uifigure` handle class (not an App Designer `.mlapp`). It edits one [`EphysPipelineConfig`](API-EphysPipelineConfig) and runs it with [`EphysPipeline`](API-EphysPipeline) over an [`EphysProject`](API-EphysProject). It duplicates no processing logic: every action calls the same methods a script would.

This page is for scripts that drive the app or read its state (see also [Scripting against a running app](App-Overview#scripting-against-a-running-app)). To use the app, start at the [Pipeline app guide](Pipeline-App-Guide); the tab-by-tab reference starts at [App overview](App-Overview).

**Source:** [`pipeline/@EphysPipelineApp/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline/%40EphysPipelineApp): the classdef plus about 380 method files, one per action. Two PowerShell helpers sit beside it in `pipeline/`: `copy_engine.ps1` (the Copy tab's detached copy) and `resource_monitor.ps1` (the Run tab's resource sampler); both are Windows-only ([Platforms](Platforms)).

<!-- toc -->
**Contents**

- [File-naming conventions](#file-naming-conventions)
- [Startup and shutdown](#startup-and-shutdown)
- [The config model](#the-config-model)
- [The active dataset](#the-active-dataset)
- [Running](#running)
- [Diagram tab](#diagram-tab)
- [Background Kilosort4 runs](#background-kilosort4-runs)
- [Other timers](#other-timers)
- [Help menu](#help-menu)
- [Preferences](#preferences)
- [Dialogs, and driving the app headlessly](#dialogs-and-driving-the-app-headlessly)
- [Python from the app](#python-from-the-app)
- [Reference](#reference)

<!-- /toc -->

## File-naming conventions

| Pattern | Role |
| --- | --- |
| `buildUI.m`, `buildMenus.m`, `build<Tab>Tab.m` | construct the window, the menus and each tab |
| `gather<Section>.m` / `apply<Section>.m`, `gatherConfig.m` / `applyConfig.m` | move values between the controls and the config |
| `on<Thing>.m` | callbacks: buttons, menus, table edits, plot interaction |
| `refresh<Thing>.m`, `sync<Thing>.m` | redraw a table or plot; make dependent controls agree |
| `<thing>.m` (e.g. `currentDataset`, `selectedProbeFile`) | small queries used by several callbacks |

A script presses a button by calling its `on<Thing>` method, as the examples below do.

## Startup and shutdown

The constructor runs behind a startup window (`AppSplash`: the name, the version with its commit and the commit's date and time, and a progress bar; `Splash=false` skips it, and it is off under `-batch`) and calls `buildUI`, `loadPreferences`, `refreshCopySchedule(Fill=true)`, `refreshProbeList`, `updateTitle`, `followKeptKSRuns` (the background Kilosort4 runs that were going when the app last closed) and, last, `startupScan` (the last config's project is scanned, so its datasets are there when the window shows, unless **File > Scan the project at startup** is off). `buildUI` creates the figure (default 1240×800), builds the menus, then **hides the tab group's own headers** and draws a strip of buttons in their place, because tab headers cannot be colored. `obj.Tabs.SelectedTab` stays the source of truth; `selectTab(tab)` switches and fires `onTabChanged`, which assigning `SelectedTab` directly does not.

The 16 tabs, in strip order (`obj.TabList`): Copy, Project, Trials, Probe, Artifacts, Sorting, Signals, Spikes, Export, Analysis, Diagram, Run, Review, Visualize, Synthetic, Clean up. The Diagram tab's property is still `TabFlow` (built by `buildFlowTab`); Clean up is `TabCleanup`. They are *built* in a different order (Visualize before Artifacts, which links to it), and the app opens on Project.

`onClose` asks about unsaved changes; while a copy runs, whether to close anyway (the copy engine finishes on its own, but nothing verifies it or writes its manifest); and, with Kilosort4 runs queued, whether to **Keep the queue for next time**, **Drop the queue** or **Cancel**. It then cancels a running pipeline, stops the app's timers (`stopTimers`: the Kilosort4, copy and resource monitors, the scheduled-copy refresh and the Visualize viewer), keeps the background runs still going and the kept queue (`keepKSRuns`: the `KeptSortingRuns` and `KeptSortingQueue` preferences), saves preferences, closes an open tag or variable window and deletes the figure. The figure's `DeleteFcn` also calls `stopTimers`, so headless code can simply `delete(app.Fig)`, which skips the prompts and leaves preferences alone.

## The config model

```text
control callback ─► onConfigChanged ─► gatherConfig ─► applyConfigToProject
                                         │                   │
                                         ▼                   ▼
                                   obj.Config          datasets updated
                                         │
                       syncStepEnableStates ─► syncTabStrip ─► updateTitle
```

- `gatherConfig` starts from `obj.Config` (so `File` and `LoadWarnings` survive) and calls one `gather<Section>` per config section (the Project tab fills two: Project and Acquisition, which holds the Open Ephys and TDT reader options; the Artifacts tab fills Artifacts and Reference, the common reference). A gather error goes to the status bar rather than a dialog.
- `applyConfig(cfg)` goes the other way. It sets `obj.Applying = true` under an `onCleanup` guard, so the callbacks fired while controls are filled return immediately. `syncStepEnableStates` does the same while it mirrors the Enable boxes, and the Run tab's mirror helper checks the flag too. `setControlValue` puts each value into its control and notes one the control cannot show (the config is then marked unsaved); numbers in text fields are written with `EphysPipelineConfig.numberText`.
- **Unsaved marker.** `SavedConfigStruct` holds the last saved or opened state. `updateTitle` shows `* ` while `cfg.toStruct()` differs from it; `confirmDiscard` and `onGenerateScript` use the same comparison. `applyConfig(..., MarkSaved=true)` (used by open, new and preference restore) resets it.
- **Tab colors.** `syncTabStrip` runs `cfg.validate(CheckPaths=false)` and maps each issue to the tab that edits that field (behavior issues split between Project and Trials; `reference` issues color the Artifacts tab even while detection is off), then colors: off, ok, warn, error, busy or neutral. The utility tabs (Copy, Diagram, Run, Visualize, Review, Synthetic, Clean up) are neutral; Copy and Run turn busy while a copy or a run is under way.

Controls that are **not** config-bound: the probe folder, phy command and Python executable, the Copy tab's settings, the Run tab's queue switch, the Artifacts viewer's options, the Diagram's view and layout, the Synthetic tab's settings and design, the Clean up tab's kinds and method, and the tables' sorts (preferences); the scheduled copy (its own settings file, [CopySchedule](API-CopySchedule)); channel exclusions and bad channels, manual artifact periods and moved bounds, the reference's left-out channels, trial cuts, tags and variables (the dataset's manifest); and a few view-only controls.

## The active dataset

`SelectedDatasetIdx` (an index into `Project.Datasets`, 0 = none) is set **only** by `selectDataset(idx)`, which:

1. checks the matching item in the Dataset menu;
2. updates every tab's Dataset box (`DatasetPickers`, built by `datasetPicker(parent)`: the Trials, Probe, Artifacts, Sorting, Spikes and Visualize tabs have one);
3. highlights the row in the Project table and shows its recording system's settings in the Project tab's Source settings panel;
4. on a change, clears what belonged to the previous dataset (the loaded trial pairing, the artifact and spikes previews), and has the Visualize and Review tabs load the new dataset (at once if open, else when next opened; a Visualize plot of the previous one is flagged until then).

`currentDataset()` returns the active dataset; `tickedDatasetIndices()` and `selectedDatasetIndices()` return the ticked rows (the latter falling back to every dataset), which is what runs and plans use.

## Running

`runPipeline(Steps=, DryRun=, Confirm=)` guards against a second run, asks "Run *steps* on *n* datasets?" (`confirmRun`, skipped for a dry run, with `Confirm=false`, or once *Don't ask again* was ticked), re-gathers and validates the config, builds an `EphysPipeline` over the app's project (`buildPipeline`, with `Refresh=false` and `LogFcn` → `runLog`; the runs the Kilosort4 monitor follows are its `PriorRuns`), sets `ProgressFcn` → `onPipelineProgress`, flips `RunActive`, and runs **synchronously**. `drawnow limitrate` inside the progress handler and the log is what lets **Cancel** be clicked; `onCancelRun` calls `Pipe.cancel()`, and the next progress notification throws. The results table gains each row as the pipeline records it. While the run is under way, Scan and per-dataset edits are refused (`refuseWhileRunning`). An `onCleanup` restores the buttons and state whatever happens.

`onRunStep(step)` is `runPipeline(Steps=step)`, so a step tab's **Run this step** runs that step even when it is disabled.

The optional run diagram follows the same events: `runPipeline` calls `resetRunDiagram(steps, dryRun)`, `onPipelineProgress` calls `updateRunDiagram(evt)`, and `finishRunDiagram` closes it as done, canceled or error. The model lives in `obj.RunDiagram` and is kept while the diagram is hidden; `refreshRunDiagram` sends it as the `Data` of `RunDiagramHTML` (page from `runDiagramHTML`).

## Diagram tab

`refreshFlowChart` redraws `FlowHTML` from `flowChartHTML()` whenever the working config changes while the tab is shown. The pages are drawn by [`PipelineDiagram`](API-PipelineDiagram), a plain class that needs no app (`detail`: every step with its parameters; `overview`: the data flow; `zoomFrame`: the zoom and pan), so `PipelineDiagram.overview(cfg, [])` draws a config's diagram from a script. Every box names the control(s) behind it (a property name, or `ks4.<parameter>` for a Kilosort4 field); a click sends them to `onFlowNavigate`, which resolves them with `flowNavControls`, shows the first control's tab, focuses it and highlights all of them until the next tab change (`clearFlowHighlight`). **Save as HTML** is `onSaveFlowChart`; **Open in browser** (`onOpenFlowChartInBrowser`) writes a temp file and opens it.

## Background Kilosort4 runs

A background run is Kilosort4's, or a SpikeInterface sorter's (`Sorting.Sorter`); the monitor follows both alike. `pipe.LaunchedRuns` has the same shape as `obj.KSRuns`. After a run, `runPipeline` appends them and calls `startKSMonitor`, which starts a 3 s fixed-spacing timer (`BusyMode = "drop"`) running `pollKSRuns`:

- tails each run's `ks4_run.log` (`si_run.log`) into the log area (`readNewLines`);
- reads `ks4_status.json` (`si_status.json`), logs `[done]` / `[error]`, rewrites that dataset's manifest, restates its row in the results table (`markKSResult`) and refreshes the table;
- starts the queued runs (`obj.KSQueue`, filled by `queueKSRun` when **Queue the waiting runs** is ticked) while fewer than `Sorting.MaxConcurrent` are going, each on the GPU of `Sorting.Devices` the fewest runs use (`sortingSlot`);
- updates the progress label and stops the timer once nothing is pending.

`stopKSMonitor` stops it; **Stop queue** and **Stop runs...** are `onStopKSQueue` and `onStopKSRuns` → `stopKSRuns`. Runs kept at Close are followed again at launch (`followKeptKSRuns`), and a kept queue is offered back once its project root is scanned (`offerKeptKSQueue` → `restoreKSQueue`). Runs launched from scripts are not watched; they are listed in `pipe.LaunchedRuns`.

## Other timers

Every timer uses `BusyMode = "drop"` and only reads what a process outside MATLAB reports, so none of them blocks the app.

| Timer | Started by | Period | Does |
| --- | --- | --- | --- |
| `CopyMonitorTimer` | `onCopyRun` → `startCopyMonitor` | 0.5 s | `pollCopyJob`: `copySessions(job)` reads what the detached `copy_engine.ps1` has reported, updates the progress panel and table; when the batch ends, `finishCopyRun` reports it and, if asked, opens the copied sessions as the project. `obj.CopyJob` is non-empty while it runs; `onCopyCancel` cancels it |
| `ResourceMonitorTimer` | the Run tab's resource monitor, always shown under the Steps panel (`startResourceMonitor`, from `onTabChanged` when the tab is first shown) | 2 s | `pollResourceMonitor`: reads the `sample.json` that `resource_monitor.ps1` (idle priority, one `nvidia-smi` for the GPU) rewrites every 2 s and shows it (`showResourceSample`). Idle while another tab is showing; restarts the sampler after 15 s without a fresh sample |
| `CopyScheduleTimer` | `refreshCopySchedule`, while a scheduled copy is under way | 5 s | refreshes the Copy tab's schedule status. The scheduled copy itself is a Windows task ([CopySchedule](API-CopySchedule)) and needs no app |

The Visualize tab's viewer ([`EphysTraceViewer`](API-EphysTraceViewer)) has a timer of its own that merges redraws, and builds its envelopes ([`EphysTraceEnvelope`](API-EphysTraceEnvelope)) on `backgroundPool` threads or a timer.

## Help menu

`helpURL(page)` appends a wiki page name to `WikiURL`; `helpURL("tab")` maps the selected tab to its page (the Diagram and Run tabs to `Run-and-Flow-Tabs#diagram` and `#run`, Synthetic to `Synthetic-Tab`, Clean up to `Clean-Up-Tab`). `onHelp(page)` opens it in the browser, or shows the address when no browser opens.

**Report an issue** and **Request a feature** call `onReportIssue("bug" | "feature")`, a modal `uifigure` (it does not block code) that previews `issueReport(kind, ...)` — system info, the working config, the log tails and `LastError`, each optional — then copies it to the clipboard and opens `issueURL(kind, title, body)`, GitHub's new-issue form against `RepoURL` with the `bug` or `enhancement` label. Nothing is filed until the user submits the form; a report past about 8 kB is cut in the URL and stays whole on the clipboard. **About EphysPipelineApp** is `showAbout` (the release in `VERSION` and the git commit, from `ephysVersion`).

**File > Open analysis app...** (`onOpenAnalysisApp`) opens [`EphysFigGenApp`](API-EphysFigGenApp) on the project root, output root, name pattern and Open Ephys recording mode (with no project root, on its own last config); `onOpenAnalysisApp(idx)` opens it with datasets `idx` selected. Without the `analysis/` folder on the path it only says so. **File > Channel mapper...** and the Probe tab's **Map channels...** open [`ChannelMapperApp`](API-ChannelMapperApp); **Dataset > View manifest...** opens [`ManifestViewerApp`](API-ManifestViewerApp).

**Dataset > Tags...** and **Dataset > Variables...** (`onEditTags(idx)`, `onEditVariables(idx)`) open the [`TagDialog`](API-TagDialog) and the [`VariableDialog`](API-VariableDialog) on datasets `idx` (by default the rows selected in the Project table, else the active dataset). **File > Database...** opens the [lab database](Lab-Database)'s window (`LabBridge.openWindow`), as a click on the lamp at the right end of the status bar does, and **File > Open from database...** (`onOpenFromDatabase(folders)`) scans the folder that holds the recordings found there and ticks them; a script passes the session folders and skips the search window.

## Preferences

`loadPreferences` / `savePreferences` handle the preference group `EphysPipelineApp` (the `PrefGroup` constant) through [`AppPrefs`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/AppPrefs.m), never `getpref` / `setpref` directly. They hold nothing that belongs in a config:

| Key | Contents |
| --- | --- |
| `FigurePosition` | window geometry, clamped to the screen |
| `ProbeFolder`, `PhyCmd`, `ReviewFolder`, `ScriptFolder` | paths |
| `PythonExe` | the Python last set on the Sorting tab, which a new config starts with |
| `LastConfigFile`, `RecentConfigs` | reopened at launch; the **Open recent** list |
| `DatasetsColumnOrder` | Project table column order |
| `TableSorts` | the column and direction each sortable table was last sorted by |
| `TrialsParamColumns`, `TrialsColumnOrder`, `TrialsLabelParams` | Trials table columns and plot labels |
| `VizOptions`, `ArtifactViewOptions` | the Visualize tab's and the Artifacts viewer's display settings |
| `CopyOptions` | the Copy tab's subject, roots, pairing and copy options (not the dates). The scheduled copy is not a preference: it keeps its own settings file ([CopySchedule](API-CopySchedule)) |
| `SynthOptions` | the Synthetic tab's settings and design |
| `DiagramView`, `DiagramLayout`, `DiagramDirection`, `DiagramHideUnused` | the Diagram tab's view, layout and direction |
| `AutoScan` | **File > Scan the project at startup** |
| `ConfirmRun` | `false` once *Don't ask again* was ticked in the question before a run (**Run > Ask before running** turns it back on) |
| `SISorters` | the SpikeInterface sorters last found, and the Python they were found with |
| `QueueSortingRuns` | the Run tab's **Queue the waiting runs; the Run goes on** switch |
| `KeptSortingQueue`, `KeptSortingRuns` | the Kilosort4 queue kept at Close (per project root) and the background runs going then |
| `CleanupOptions` | the Clean up tab's kinds and steps to remove, where removed files go, and **Show the files that remain** |

The full table is in [App overview → Preferences](App-Overview#preferences). `savePreferences` is called on close and by several actions (opening or saving a config, scanning, generating a script). A script that drives the app and must leave your preferences alone can point `AppPrefs` at a temporary file first: `restore = AppPrefs.useTemporary();` starts the app from no preferences, and `clear restore` deletes the temporary file and puts back your own.

## Dialogs, and driving the app headlessly

Blocking dialogs are the one thing that breaks batch use:

- `uiconfirm`: `confirmDiscard` (unsaved changes), `onCreateSyntheticProject`, `onImportProbe`, `onGenerateScript`, `onOptimizeKS4ForProbe`, `onClose` (while a copy runs, or with Kilosort4 runs queued), `offerKeptKSQueue` (a kept queue, after a scan), `onStopKSRuns`, `onStopTransfers`, `onOpenTool` (many ticked datasets), `onClearManualArtifacts`, `onReviewUseSort` (a sort outside the dataset's output folder), `onSynthGenerate`, `onCopyScheduleSave` (only for a schedule that runs while signed out, which then also waits for the password window), `onCleanupRun` (the list of files to remove);
- windows that wait for an answer: the question before a run (`confirmRun`) and the Copy tab's **Forget...** list (`onForgetCopyFolders`);
- `uigetdir` / `uigetfile` / `uiputfile`: every **Browse...**, **Associate file...**, **Use folder...**, open/save config, generate script, the Diagram's **Save as HTML**, the Visualize tab's **Save view as SVG...**.

The issue dialog (`onReportIssue`) is a separate modal figure and does not block; headless code calls `issueReport` and `issueURL` directly. The tag, variable and database windows do not block either.

Two ways around them: keep the state clean (a saved config never prompts), and use the explicit-choice arguments where they exist: `runPipeline(Confirm=false)`, `onClearManualArtifacts(Confirm=false)`, `onOptimizeKS4ForProbe("ask" | "generate" | "derive" | "cancel")`, `onVizSaveSVG(file)` and `onOpenFromDatabase(folders)`.

```matlab
app = EphysPipelineApp;
app.openConfigFile("D:\EPHYS\pipeline.json");
app.onScan();
app.selectDataset(2);
app.onTrialsLoad("recorded");
app.onTrialsApprove("approved");
app.runPipeline(Steps="spikes", Confirm=false);
ctrl = app.SpkArtifactModeDropDown;  ctrl.Value = "erase";  ctrl.ValueChangedFcn(ctrl, []);
item = app.DatasetMenuItems(1);  item.MenuSelectedFcn(item, []);
app.onVizSaveSVG("D:\figures\view.svg");      % the Visualize tab's view, as vectors
fig = app.onReviewUnitsFigure();              % the selected Review units on their shanks, in a new figure
[files, msg] = app.onCopyManifests(1:3);      % datasets 1-3's manifests on the clipboard, as files
```

## Python from the app

`runProbeTool(varargin)` runs [`probe_tool.py`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/python-drivers.md#probe_toolpy) with the Sorting tab's Python executable and conda environment (the command is built by the static `runProbeToolWith`, which `ChannelMapperApp` also uses on its own), decodes the last line of output that parses as JSON, and raises `EphysPipelineApp:runProbeTool:NoSubcommand`, `:NoPython`, `:ScriptMissing` or `:Failed`. The [probe designer](API-ProbeDesignerApp) and the [channel mapper](API-ChannelMapperApp) use it.

`ok = launchPhy(resultsDir, label, ds)` starts phy with the **Phy command** preference (blank = the `phy` conda env's phy, else `conda run -n phy phy`); `ok` is true once phy started. Given the dataset `ds`, the launch is noted for the [lab database](Lab-Database), so the next scan records what phy saved there as your curation.

## Reference

Properties and methods grouped as they are declared in the class file.

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [pipeline/@EphysPipelineApp/EphysPipelineApp.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/EphysPipelineApp.m)

#### Properties, by group

UI handles are listed by name; their types are `matlab.ui.*` components. State properties carry a description.

**Figure and tab strip**

`Fig`, `Tabs`

| Property | Type / default | Description |
| --- | --- | --- |
| `TabHost` | `matlab.ui.container.Panel` | clips the tab group's own headers |
| `TabList` | `matlab.ui.container.Tab` | tabs in strip order |
| `TabButtons` | `matlab.ui.control.Button` | colored status strip (one per tab) |
| `TabMarks` | `matlab.ui.container.Panel` | selected-tab underline (one per tab) |
| `TabState` | `(1,:) string` = `string.empty(1, 0)` | each tab's status: off / ok / warn / error / busy / neutral (syncTabStrip) |
| `TabReason` | `(1,:) string` = `string.empty(1, 0)` | why, one text per tab (showTabReason says the selected one's) |

**Menu bar**

`FileMenu`, `RecentMenu`, `RunMenu`

| Property | Type / default | Description |
| --- | --- | --- |
| `AutoScanMenu` | `matlab.ui.container.Menu` | check item: scan the last config's project at startup (startupScan) |
| `ConfirmRunMenu` | `matlab.ui.container.Menu` | check item: ask before a run (the preference ConfirmRun, confirmRun) |
| `ShortcutsFig` | = `[]` | the Help &gt; Keyboard shortcuts and right-click menus window (onShowShortcuts) |
| `DatasetMenu` | `matlab.ui.container.Menu` | chooses the active dataset (selectDataset) |
| `DatasetTickedItems` | `matlab.ui.container.Menu` | top of the menu: the ticked datasets (UserData = dataset index) |
| `DatasetAllMenu` | `matlab.ui.container.Menu` | "All datasets" submenu |
| `DatasetMenuItems` | `matlab.ui.container.Menu` | its items, one per dataset (index = dataset index) |
| `DatasetManifestItem` | `matlab.ui.container.Menu` | bottom of the menu: View manifest (onViewManifest) |
| `DatasetTagsItem` | `matlab.ui.container.Menu` | under it: Tags... (onEditTags) |
| `DatasetVariablesItem` | `matlab.ui.container.Menu` | under it: Variables... (onEditVariables) |
| `HelpMenu` | `matlab.ui.container.Menu` | wiki pages (helpURL, onHelp) + the issue items (onReportIssue) |

**Toolbar (buildToolbar): the menus' most used commands**

`Toolbar`

| Property | Type / default | Description |
| --- | --- | --- |
| `ToolbarRunTool` | `matlab.ui.container.toolbar.PushTool` | Run pipeline: off while a Run goes |
| `ToolbarDryRunTool` | `matlab.ui.container.toolbar.PushTool` | Dry run: off while a Run goes |
| `ToolbarCancelTool` | `matlab.ui.container.toolbar.PushTool` | Cancel: on only while a Run goes |

**Global status bar**

`StatusBar`, `StatusHint`, `TabCopy`, `TabProject`, `TabTrials`, `TabProbe`, `TabArtifacts`, `TabSorting`, `TabSignals`, `TabSpikes`, `TabExport`, `TabAnalysis`, `TabRun`, `TabFlow`, `TabVisualize`, `TabReview`, `TabSynthetic`, `TabCleanup`

**Copy tab (settings are preferences; findCopySessions / copySessions)**

`CopySubjectField`, `CopyFromDatePicker`, `CopyToDatePicker`, `CopyFindButton`, `CopyDestRootField`, `CopyVerifyDropDown`, `CopyIfExistsDropDown`, `CopyPreviewButton`, `CopyRunButton`, `CopyStitchButton`, `CopyUnstitchButton`, `CopySummaryLabel`, `CopyScanAfterCheckBox`, `CopyTable`, `CopyLogArea`, `CopyProgressFill`, `CopyProgressRest`, `CopyPercentLabel`, `CopyScheduleSaveButton`, `CopyScheduleRemoveButton`, `CopyScheduleRunNowButton`, `CopyScheduleLogButton`, `CopyPrecomputeStopButton`

| Property | Type / default | Description |
| --- | --- | --- |
| `CopyEpsychRootField` | `matlab.ui.control.DropDown` | The roots and the destination: editable drop-downs whose Items are the folders last entered in them (rememberCopyFolder). |
| `CopyRecordingRootsField` | `matlab.ui.control.DropDown` | one or more roots, separated by ";" |
| `CopyMaxLeadField` | `matlab.ui.control.NumericEditField` | minutes |
| `CopyMaxLagField` | `matlab.ui.control.NumericEditField` | minutes |
| `CopyMarginField` | `matlab.ui.control.NumericEditField` | seconds |
| `CopyMinDurationField` | `matlab.ui.control.NumericEditField` | minutes |
| `CopyGrid` | `matlab.ui.container.GridLayout` | the tab's rows (row 3 is the progress panel) |
| `CopyProgressPanel` | `matlab.ui.container.Panel` | only open while a copy runs |
| `CopyProgressHeadline` | `matlab.ui.control.Label` | what is being done to which session |
| `CopyProgressETA` | `matlab.ui.control.Label` | rate and time left |
| `CopyProgressTrack` | `matlab.ui.container.GridLayout` | the bar: its column weights are the fraction |
| `CopyProgressLabel` | `matlab.ui.control.Label` | the file the engine is on |
| `CopyScheduleSubjectsField` | `matlab.ui.control.EditField` | scheduled copy (CopySchedule) |
| `CopyScheduleEveryField` | `matlab.ui.control.NumericEditField` | minutes between runs |
| `CopyScheduleDaysField` | `matlab.ui.control.NumericEditField` | days each run looks back |
| `CopyScheduleQuietField` | `matlab.ui.control.NumericEditField` | minutes a source must be unchanged |
| `CopyScheduleRunWhenDropDown` | `matlab.ui.control.DropDown` | ItemsData "signed_in" \| "always" |
| `CopyScheduleStatusLabel` | `matlab.ui.control.Label` | refreshCopySchedule |
| `CopyPrecomputeStepBoxes` | `matlab.ui.control.CheckBox` | one per SessionPrecompute.Steps, in its order |
| `CopyPrecomputeConfigField` | `matlab.ui.control.EditField` | the pipeline config it uses ("": the app's config file) |
| `CopyPrecomputeMaxField` | `matlab.ui.control.NumericEditField` | minutes a scheduled run starts steps for |
| `CopyPrecomputeParallelCheckBox` | `matlab.ui.control.CheckBox` | artifact detection on the config's process pool |
| `CopyPrecomputeStatusLabel` | `matlab.ui.control.Label` | the precompute of Copy selected (pollPrecompute) |

**Project tab**

`ConfigNameField`, `ConfigDescField`, `RootPathField`, `BrowseRootButton`, `RecursiveCheckBox`, `SourceOEGrid`, `SourceTDTGrid`, `ScanButton`, `RefreshMetaButton`, `OutputRootField`, `BrowseOutputButton`, `NamePatternField`, `NameTokenGrid`, `NameTokenStatusLabel`, `NameTokenFilterGrid`, `DatasetsTable`, `ScanStatusLabel`, `ToolsManifestButton`, `ToolsAnalysisButton`, `ToolsPhyButton`, `ToolsFolderButton`, `BehEnableCheckBox`, `BehSearchCheckBox`, `BehSearchDirsField`, `BehBrowseButton`, `BehMatchDropDown`, `BehMaxOffsetField`, `BehFindButton`, `BehStatusLabel`, `BehOverwriteCheckBox`, `BehWriteFileCheckBox`, `BehAssociateButton`, `BehClearButton`

| Property | Type / default | Description |
| --- | --- | --- |
| `SaveScriptCheckBox` | `matlab.ui.control.CheckBox` | Project.SaveScript |
| `SourcePanel` | `matlab.ui.container.Panel` | Source settings panel (under the table): the active dataset's recording system (syncSourcePanel) |
| `SourceGrid` | `matlab.ui.container.GridLayout` | rows: note, Open Ephys, TDT |
| `SourceNoteLabel` | `matlab.ui.control.Label` | no active dataset, or a system without settings |
| `OERecordingsDropDown` | `matlab.ui.control.DropDown` | Acquisition.OpenEphys.Recordings |
| `OERecordNodeField` | `matlab.ui.control.EditField` | Acquisition.OpenEphys.RecordNode ("" = automatic) |
| `OEStreamField` | `matlab.ui.control.EditField` | Acquisition.OpenEphys.Stream ("" = automatic) |
| `OEEventStreamField` | `matlab.ui.control.EditField` | Acquisition.OpenEphys.EventStream ("" = the continuous stream's own) |
| `TDTStreamDropDown` | `matlab.ui.control.DropDown` | Acquisition.TDT.Stream (editable; "automatic" = "") |
| `TDTGainField` | `matlab.ui.control.EditField` | Acquisition.TDT.GainToMicrovolts ("" = automatic, NaN) |
| `TDTStatusLabel` | `matlab.ui.control.Label` | the stream the active block reads |
| `SelectAllButton` | `matlab.ui.control.Button` | Tick Datasets: All Visible |
| `SelectSelectedButton` | `matlab.ui.control.Button` | Tick Datasets: All Selected |
| `SelectNoneButton` | `matlab.ui.control.Button` | Tick Datasets: Clear all ticks |
| `NameTokenChecks` | `matlab.ui.control.CheckBox` | one per pattern token: show as a table column |
| `NameTokenFilters` | `matlab.ui.control.DropDown` | one per pattern token: row filter (UserData = token name) |
| `TagsButton` | `matlab.ui.control.Button` | Tags...: the ticked datasets, the active one when none is ticked |
| `TagFilterDropDown` | `matlab.ui.control.DropDown` | editable: '(any)', a tag, or several typed, comma-separated |
| `TagFilterModeDropDown` | `matlab.ui.control.DropDown` | ItemsData "any" \| "all": of the tags picked |
| `NotTagFilterDropDown` | `matlab.ui.control.DropDown` | editable, as the tag filter: leave out the datasets holding any of these |
| `DatasetSearchField` | `matlab.ui.control.EditField` | words that must all appear in a shown dataset's name, key or tags |
| `StatusFilterChecks` | `matlab.ui.control.CheckBox` | the status filter: a box per state (UserData: its key, datasetStatus) |
| `TagDialog` | = `[]` | the open TagDialog ([] when none) |
| `TagPolicy` | `(1,1) string` = `"all"` | the bulk policy last chosen this session ("all" \| "skip") |
| `VariablesButton` | `matlab.ui.control.Button` | Variables...: the selected rows' datasets, the active one when none is selected |
| `VariableDialog` | = `[]` | the open VariableDialog ([] when none) |
| `AutoTagCheckBox` | `matlab.ui.control.CheckBox` | Project.AutoTag |
| `AutoTagField` | `matlab.ui.control.EditField` | Project.NewDatasetTags, comma-separated (onAutoTags) |
| `AutoTagButton` | `matlab.ui.control.Button` | Choose...: the tag dialog over them (onAutoTags "choose") |
| `ProjectEmptyPanel` | `matlab.ui.container.Panel` | the card shown in place of the datasets table until a project is scanned |
| `ProjectEmptyButtons` | `matlab.ui.control.Button` | its two buttons (styled in buildUI) |
| `ToolsScopeDropDown` | `matlab.ui.control.DropDown` | ItemsData "active" \| "ticked" (toolTargets) |
| `ToolsTargetLabel` | `matlab.ui.control.Label` | names what the buttons open (syncToolsPanel) |
| `ToolsCopyManifestsButton` | `matlab.ui.control.Button` | the manifests onto the clipboard as files (onCopyManifests) |
| `NotesPanel` | `matlab.ui.container.Panel` | Notes panel (under Tools): the active dataset's note in &lt;Name&gt;_notes.json (DatasetNotes, the analysis app's notepad's) |
| `NotesArea` | `matlab.ui.control.TextArea` | UserData = struct(dataset, text): the dataset shown and its note as read (syncNotesPanel) |

**Trials tab**

`TrialsDatasetDropDown`, `TrialsLoadButton`, `TrialsPrefetchButton`, `TrialsResetButton`, `TrialsApproveButton`, `TrialsRevokeButton`, `TrialsWriteButton`, `TrialsEpsychToWorkspaceButton`, `TrialsBehaviorToWorkspaceButton`, `TrialsSummaryLabel`, `TrialsPairCheckBox`, `TrialsAutoApproveCheckBox`, `TrialsLineDropDown`, `TrialsLinesTable`, `TrialsCutIntervalsLabel`, `TrialsTable`, `TrialsAxes`

| Property | Type / default | Description |
| --- | --- | --- |
| `TrialsApproveNextButton` | `matlab.ui.control.Button` | approve, then load the next dataset whose pairing needs review |
| `TrialsDerivedButton` | `matlab.ui.control.Button` | opens the Derived events window |
| `TrialsDerivedLabel` | `matlab.ui.control.Label` | the derived events, with their counts on the loaded dataset |
| `TrialsCutSpinners` |  | 2 x 2 matlab.ui.control.Spinner: rows trials / intervals, columns start / end |
| `TrialsEdgesMenu` | `matlab.ui.container.Menu` | plot context menu: trial onset / offset lines (checked = shown) |
| `TrialsGridMenu` | `matlab.ui.container.Menu` | plot context menu: grid lines (checked = shown) |
| `TrialsLabelsMenu` | `matlab.ui.container.Menu` | plot context menu: Trial labels submenu (rebuilt as it opens) |

**Visualize tab**

`VizDatasetDropDown`, `VizChannelsField`, `VizRefDropDown`, `VizHighpassField`, `VizLowpassField`, `VizOrderField`, `VizUnitsCheckBox`, `VizDetectedCheckBox`, `VizDetectedStyleDropDown`, `VizSpikesLabel`, `VizStartField`, `VizDurField`, `VizSpacingField`, `VizModeDropDown`, `VizColormapDropDown`, `VizSortByProbeCheckBox`, `VizTraceColorDropDown`, `VizShadingCheckBox`, `VizArtStatusLabel`, `VizStatusLabel`, `VizAxes`

| Property | Type / default | Description |
| --- | --- | --- |
| `VizSourceDropDown` | `matlab.ui.control.DropDown` | the signal shown (Show) |
| `VizSourceNoteLabel` | `matlab.ui.control.Label` | what that signal is |
| `VizLanesField` | `matlab.ui.control.NumericEditField` | lanes shown at once |
| `VizOffsetCheckBox` | `matlab.ui.control.CheckBox` | center each lane on its median |
| `VizPlotButton` | `matlab.ui.control.Button` | Reload data |
| `VizUnitStyleDropDown` | `matlab.ui.control.DropDown` | ticks / waveforms |
| `VizUnitGroupsDropDown` | `matlab.ui.control.DropDown` | which units by label |
| `VizFootprintCheckBox` | `matlab.ui.control.CheckBox` | units' waveforms on every channel they reach |
| `VizPlacementDropDown` | `matlab.ui.control.DropDown` | spikes on their channel's lane / lanes of their own |
| `VizSaveSVGButton` | `matlab.ui.control.Button` | save the view as an SVG (onVizSaveSVG) |
| `VizArtEditButton` | `matlab.ui.control.Button` | go to the Artifacts tab, where the periods are marked |
| `VizEventsDropDown` | `matlab.ui.control.DropDown` | events: off / over the traces / above them / both |
| `VizEventLinesListBox` | `matlab.ui.control.ListBox` | the event lines drawn |
| `VizEventsLabel` | `matlab.ui.control.Label` | where the events came from |
| `VizEventsReadButton` | `matlab.ui.control.Button` | read the recording's digital inputs |
| `VizEventJumpDropDown` | `matlab.ui.control.DropDown` | the event line the jump buttons step through |
| `VizEventPrevButton` | `matlab.ui.control.Button` | its previous onset (onVizEventJump) |
| `VizEventNextButton` | `matlab.ui.control.Button` | its next onset |
| `VizHelpButton` | `matlab.ui.control.Button` | "?": showVizHelp |
| `VizToolbarButtons` |  | 1 x 8 matlab.ui.control.Button: page, zoom, scale, auto scale, reset |
| `VizOverviewAxes` | `matlab.ui.control.UIAxes` | the whole recording under the plot |

**Artifacts tab**

`ArtDatasetDropDown`, `ArtBadSuggestButton`, `ArtBadStatusLabel`, `ArtRefHighField`, `ArtRefSuggestButton`, `ArtRefStatusLabel`, `ArtEnableCheckBox`, `ArtMethodDropDown`, `ArtThresholdField`, `ArtRmsWindowField`, `ArtMergeGapField`, `ArtMinChannelsField`, `ArtPadField`, `ArtFilterCheckBox`, `ArtHighpassField`, `ArtApplySortingCheckBox`, `ArtApplySpikesCheckBox`, `ArtApplySignalsCheckBox`, `ArtCacheCheckBox`, `ArtDetectButton`, `ArtSummaryLabel`, `ArtChannelTable`, `ArtStatusLabel`, `ArtSelectionTab`, `ArtViewSpinner`, `ArtViewCountLabel`, `ArtViewNextButton`, `ArtViewContextField`, `ArtViewChannelsField`, `ArtViewScaleDropDown`, `ArtViewShankColorCheckBox`, `ArtViewResetButton`, `ArtViewAxes`

| Property | Type / default | Description |
| --- | --- | --- |
| `ArtSettingsTabs` | `matlab.ui.container.TabGroup` | left column: Bad channels \| ICA \| Reference \| Detection (syncArtSettingsTabs) |
| `ArtBadCheckBox` | `matlab.ui.control.CheckBox` | Artifacts.ExcludeBadChannels |
| `ArtBadField` | `matlab.ui.control.EditField` | active dataset's bad channels |
| `ArtBadTickedButton` | `matlab.ui.control.Button` | Apply to ticked datasets: the Bad list on every ticked dataset |
| `ArtRefDropDown` | `matlab.ui.control.DropDown` | common reference (Reference.Mode): none / car / cmr |
| `ArtRefLowField` | `matlab.ui.control.NumericEditField` | good-noise band (x median) of the suggestion (Reference.BadLow / BadHigh) |
| `ArtRefExcludeField` | `matlab.ui.control.EditField` | active dataset's channels left out of the reference |
| `ArtRefLocalCheckBox` | `matlab.ui.control.CheckBox` | Reference.Local: the local reference first |
| `ArtRefLocalAutoCheckBox` | `matlab.ui.control.CheckBox` | Reference.LocalAutoAssign: a dataset without a map takes its probe's default |
| `ArtRefLocalButton` | `matlab.ui.control.Button` | Local reference...: the active dataset's map (LocalReferenceDialog) |
| `ArtRefLocalLabel` | `matlab.ui.control.Label` | the active dataset's map in words, and what a run would say of it |
| `ArtRefLocalDialog` | = `[]` | the open LocalReferenceDialog ([] when none) |
| `ICAEnableCheckBox` | `matlab.ui.control.CheckBox` | ICA.Enabled: ICA denoising of every read |
| `ICAMethodDropDown` | `matlab.ui.control.DropDown` | ICA.Method: picard / rica |
| `ICAComponentsAutoCheckBox` | `matlab.ui.control.CheckBox` | ICA.NumComponents NaN = automatic (the rank) |
| `ICAComponentsField` | `matlab.ui.control.NumericEditField` | ICA.NumComponents when not automatic |
| `ICAHighpassField` | `matlab.ui.control.NumericEditField` | ICA.FitHighpassHz |
| `ICAToleranceDefaultCheckBox` | `matlab.ui.control.CheckBox` | ICA.Tolerance NaN = the method's own |
| `ICAToleranceField` | `matlab.ui.control.NumericEditField` | ICA.Tolerance when not the method's own |
| `ICAMaxIterDefaultCheckBox` | `matlab.ui.control.CheckBox` | ICA.MaxIterations NaN = the method's own |
| `ICAMaxIterField` | `matlab.ui.control.NumericEditField` | ICA.MaxIterations when not the method's own |
| `ICADeviceDropDown` | `matlab.ui.control.DropDown` | ICA.Device: cpu / gpu (Picard only) |
| `ICASelectionDropDown` | `matlab.ui.control.DropDown` | ICA.Selection: manual / auto |
| `ICAStatusLabel` | `matlab.ui.control.Label` | the active dataset's components, or what a run would stop on |
| `ICAComponentsButton` | `matlab.ui.control.Button` | ICA components...: the active dataset's components (onICAComponents) |
| `ICAFitTickedButton` | `matlab.ui.control.Button` | Fit ticked: the ticked datasets' models fitted ahead of their review (onICAFitTicked) |
| `ICADialog` | = `[]` | the open ICAComponentsDialog ([] when none) |
| `ICADialogDataset` | = `[]` | the dataset ICADialog was opened on |
| `ArtCommonModeUnrefCheckBox` | `matlab.ui.control.CheckBox` | Artifacts.CommonModeUnreferenced |
| `ArtFillDropDown` | `matlab.ui.control.DropDown` | what replaces the artifact samples |
| `ArtProbeOrderCheckBox` | `matlab.ui.control.CheckBox` | plot / table in probe order (syncArtProbeControls) |
| `ArtManualButton` | `matlab.ui.control.Button` | Manual periods (N)...: opens the Manual periods window (onManualArtifacts) |
| `ArtManualDialog` | = `[]` | the Manual periods window, a uifigure ([] when closed) |
| `ArtManualOnTopCheckBox` | `matlab.ui.control.CheckBox` | in the window: Keep on top of the app (WindowStyle alwaysontop) |
| `ArtManualLabel` | `matlab.ui.control.Label` | in the window: whose periods, how many |
| `ArtMarkButton` | `matlab.ui.control.StateButton` | in the window: Mark artifacts: drag over the plot to mark a manual period |
| `ArtMeasureButton` | `matlab.ui.control.StateButton` | Measure: drag over the plot to score a stretch (measureArtifactSelection) |
| `ArtResultTabs` | `matlab.ui.container.TabGroup` | right column: Preview \| Selection (hidden at the start: showArtResults) |
| `ArtResultsButton` | `matlab.ui.control.StateButton` | Preview / Selection: shows / hides the right column |
| `ArtSelectionLabel` | `matlab.ui.control.Label` | the selection scored by every method |
| `ArtSelectionMethodTable` | `matlab.ui.control.Table` | ... per method |
| `ArtSelectionTable` | `matlab.ui.control.Table` | ... per channel |
| `ArtManualClearButton` | `matlab.ui.control.Button` | in the window: Clear all |
| `ArtManualTable` | `matlab.ui.control.Table` | in the window: the periods |
| `ArtViewPrevButton` | `matlab.ui.control.Button` | artifact viewer (showArtifactView) |
| `ArtViewGotoField` | `matlab.ui.control.NumericEditField` | show the recording from this time (s) |
| `ArtViewRestoreButton` | `matlab.ui.control.Button` | the chosen artifact's bounds back as detected |
| `ArtViewLanesField` | `matlab.ui.control.NumericEditField` | uV between lanes (Scale: Manual) |
| `ArtViewShankGrid` | `matlab.ui.container.GridLayout` | holds the Shanks toggles (setShankButtons) |
| `ArtViewShankButtons` | `matlab.ui.control.StateButton` | one per shank, in its color: the shanks drawn (the plot's legend) |
| `ArtViewShankAllButton` | `matlab.ui.control.Button` | All, after them (two shanks or more): every shank shown |
| `ArtViewICADropDown` | `matlab.ui.control.DropDown` | ICA view: original / after / overlay / removed (drawArtifactView); UserData: the view I goes back to |
| `ArtViewICAFollowCheckBox` | `matlab.ui.control.CheckBox` | lanes follow the ICA component picked in ICA components... |
| `ArtViewHeatDropDown` | `matlab.ui.control.DropDown` | Heatmap under the lanes: off / component / removed / signal (drawArtifactView) |
| `ArtViewHeatTracesCheckBox` | `matlab.ui.control.CheckBox` | Traces on top: unticked, the heatmap alone, every channel on the shanks shown |
| `ArtViewShadeButton` | `matlab.ui.control.StateButton` | shade the artifacts over the signal (S) |
| `ArtViewHelpButton` | `matlab.ui.control.Button` | "?": the plot's colors, mouse and keys |
| `ArtViewNoteLabel` | `matlab.ui.control.Label` | what red / black mean on a run |
| `ArtOverviewAxes` | `matlab.ui.control.UIAxes` | the whole recording under the plot: click to show a time (drawArtifactOverview) |

**Probe tab**

`ProbeFolderField`, `BrowseProbeFolderButton`, `ImportProbeButton`, `EditProbeJSONButton`, `DesignProbeButton`, `RefreshProbesButton`, `ProbeTable`, `ProbeInfoLabel`, `ProbeCheckLabel`, `ProbePreviewAxes`, `AssignSelectedButton`, `AssignAllButton`, `ProbeDatasetDropDown`, `ExcludeChannelsField`, `ShowChanNumbersCheckBox`, `ProbeDefaultField`, `ProbeUseSelectedButton`, `ProbeWriteDefaultCheckBox`, `AddProbeRuleButton`, `RemoveProbeRuleButton`, `ApplyProbeRulesButton`

| Property | Type / default | Description |
| --- | --- | --- |
| `ChannelMapperButton` | `matlab.ui.control.Button` | Map channels...: ChannelMapperApp (onOpenChannelMapper) |
| `ExcludeTickedButton` | `matlab.ui.control.Button` | Apply to ticked datasets: the field's list on every ticked dataset |
| `ShowKCoordsCheckBox` | `matlab.ui.control.CheckBox` | Probe info plot: label each site with its kcoords group |
| `ProbeRulesTable` | `matlab.ui.control.Table` | Probe.RuleSubjects / RuleProbes |
| `ProbeAutoAssignCheckBox` | `matlab.ui.control.CheckBox` | Probe.AutoAssign |

**Sorting tab**

`SortEnableCheckBox`, `SortSkipExistingCheckBox`, `PythonExeField`, `BrowsePythonButton`, `CondaEnvField`, `PhyCmdField`, `BrowseBinDirButton`, `ExecModeDropDown`, `DryRunCheckBox`, `KSOptimizeButton`, `KSResetButton`, `ExtraSettingsArea`, `KSDocsLink`, `SortDatasetDropDown`, `SortResultsLabel`, `SortPhyLabel`, `SortPhyRefreshButton`, `SortUseFolderButton`, `SortUseAutoButton`, `SortPhyButton`, `RunStepSortingButton`, `KSProgressLabel`, `KSLogArea`, `KSLogPanel`, `SortNoteLabel`, `SIFindSortersButton`, `SIPanel`, `SIParamsTitle`, `SIResetButton`, `SIInfoLabel`, `SIParamsArea`, `SIParamsHelpArea`, `SIDocsLink`

| Property | Type / default | Description |
| --- | --- | --- |
| `SortBinDirField` | `matlab.ui.control.EditField` | Sorting.BinDir |
| `ParamControls` | `struct` = `struct()` | Kilosort4 parameter controls keyed by settings name (kilosortParamSpec). |
| `SortPhyLamp` | `matlab.ui.control.Lamp` | What phy did in the active dataset's sorted output (EphysDataset.phyStatus). |
| `SortSorterDropDown` | `matlab.ui.control.DropDown` | Sorting.Sorter: |
| `KS4ParamWidgets` | = `gobjects(0)` | The Kilosort4 parameter rows, hidden for a SpikeInterface sorter, whose parameters (SIPanel) then take their place. |
| `SISorters` | `struct` = `struct('name', {}, 'version', {}, 'params', {}, 'descriptions', {})` | SpikeInterface sorters found in the Python env (EphysDataset.spikeInterfaceSorters; cached in the preference SISorters), and the version of SpikeInterface they came with. |
| `SIVersion` | `(1,1) string` = `""` |  |
| `SIParamsShown` | `(1,1) string` = `""` | The sorter whose parameters SIParamsArea shows ("" for Kilosort4). |

**Review tab**

`ReviewFolderField`, `BrowseReviewButton`, `LoadReviewButton`, `OpenReviewFolderButton`, `ReviewPhyButton`, `ReviewSummaryLabel`, `ReviewUnitsTable`, `ReviewAllUnitsButton`, `ReviewShankAxes`, `ReviewAmpAxes`, `ReviewRateAxes`, `ReviewShankSpikesCheckBox`, `ReviewShankCountSpinner`, `ReviewShankMeanCheckBox`, `ReviewShankBandDropDown`

| Property | Type / default | Description |
| --- | --- | --- |
| `ReviewDatasetTable` | `matlab.ui.control.Table` | the datasets with their sorts' state; its row picks the active dataset (refreshReviewDatasets) |
| `ReviewUseSortButton` | `matlab.ui.control.Button` | make the sort shown the dataset's own (onReviewUseSort) |
| `ReviewRefreshButton` | `matlab.ui.control.Button` | read the dataset's row, sorts and the sort shown again (onReviewRefresh) |
| `ReviewQCButton` | `matlab.ui.control.Button` | the loaded sort's QC report (writeUnitQualityReport) |
| `ReviewFigureButton` | `matlab.ui.control.Button` | the selected units on their shanks in a new figure (onReviewUnitsFigure) |
| `ReviewCriteriaFields` | `struct` = `struct()` | Sorting.Quality: one text field per threshold |
| `ReviewISIAxes` | `matlab.ui.control.UIAxes` | the selected unit's inter-spike intervals |
| `ReviewACGAxes` | `matlab.ui.control.UIAxes` | the selected unit's autocorrelogram |
| `ReviewUnitShankAxes` | `matlab.ui.control.UIAxes` | the selected unit's spikes on its shank |
| `ReviewShankGrid` | `matlab.ui.container.GridLayout` | holds the Shanks toggles (syncReviewShanks) |
| `ReviewShankButtons` | `matlab.ui.control.StateButton` | one per shank of the sort, in its color: the units shown |
| `ReviewShankAllButton` | `matlab.ui.control.Button` | All, after them (two shanks or more): every shank shown |
| `ReviewWaveModeDropDown` | `matlab.ui.control.DropDown` | waveform inset on the timing plots: off \| mean \| sample \| both |
| `ReviewWaveLocDropDown` | `matlab.ui.control.DropDown` | where it sits: N NE E SE S SW W NW C |
| `ReviewWaveScaleSpinner` | `matlab.ui.control.Spinner` | its size, a factor |

**Synthetic tab (makeSyntheticRecording; every setting is a preference)**

`SynthPreviewButton`, `SynthGenerateButton`, `SynthStatusLabel`, `SynthFormatDropDown`, `SynthFsField`, `SynthChannelsField`, `SynthSeedField`, `SynthSubjectField`, `SynthFileSecondsField`, `SynthSortedCheckBox`, `SynthArtifactsCheckBox`, `SynthAddUnitButton`, `SynthRemoveUnitButton`, `SynthBuiltInButton`, `SynthClearButton`, `SynthAddEvokedButton`, `SynthRemoveLFPButton`, `SynthBrowseOutputButton`, `SynthLoadDesignButton`, `SynthSaveDesignButton`, `SynthTimelineStartField`, `SynthTimelineSpanField`, `SynthTimelineAxes`, `SynthRasterAxes`, `SynthPSTHAxes`, `SynthLFPAxes`

| Property | Type / default | Description |
| --- | --- | --- |
| `SynthTrialsSpinner` | `matlab.ui.control.Spinner` | built-in task: trials |
| `SynthScenarioDropDown` | `matlab.ui.control.DropDown` | built-in task: scenario |
| `SynthNoiseField` | `matlab.ui.control.NumericEditField` | SyntheticDesign.NoiseUV |
| `SynthSineField` | `matlab.ui.control.NumericEditField` | SyntheticDesign.SineUV |
| `SynthUnitsTable` | `matlab.ui.control.Table` | SyntheticDesign.Units (synthColumns order) |
| `SynthLFPTable` | `matlab.ui.control.Table` | SyntheticDesign.LFP (synthColumns order) |
| `SynthOutputField` | `matlab.ui.control.EditField` | output root ("" = &lt;project root&gt;_synthetic) |
| `SynthUnitDropDown` | `matlab.ui.control.DropDown` | preview: the unit shown (ItemsData = index) |
| `SynthLFPDropDown` | `matlab.ui.control.DropDown` | preview: the evoked potential shown |

**Clean up tab (planLocalCleanup / runLocalCleanup; the kinds ticked and where files go are preferences)**

`CleanupScopeLabel`, `CleanupRawCheckBox`, `CleanupSorterCopyCheckBox`, `CleanupBinCheckBox`, `CleanupDestButton`, `CleanupIfExistsLabel`, `CleanupMethodNote`, `CleanupPreviewButton`, `CleanupRunButton`, `CleanupSummaryLabel`, `CleanupSearchField`, `CleanupSubjectDropDown`, `CleanupTable`, `CleanupShowKeptCheckBox`, `CleanupShownLabel`, `CleanupLogArea`

| Property | Type / default | Description |
| --- | --- | --- |
| `CleanupEnvelopeCheckBox` | `matlab.ui.control.CheckBox` | Visualize's envelopes (display caches) |
| `CleanupStepCheckBoxes` | `matlab.ui.control.CheckBox` | one per step that writes files; Tag = the step name |
| `CleanupMethodDropDown` | `matlab.ui.control.DropDown` | where removed files go: "delete" \| "recycle" \| "move" |
| `CleanupDestField` | `matlab.ui.control.EditField` | the folder for "move" |
| `CleanupIfExistsDropDown` | `matlab.ui.control.DropDown` | a file already at its place in the folder: "skip" \| "overwrite" \| "version" |
| `CleanupSelectButtons` | `matlab.ui.control.Button` | All / None / Only / Invert visible |

**Signals tab (config Signals; gather/applyConvertConfig)**

`SigEnableCheckBox`, `ConvOutputDirField`, `ConvBrowseOutputButton`, `ConvSuffixField`, `ConvMatVersionDropDown`, `ConvSeparateFilesCheckBox`, `ConvMUACheckBox`, `ConvSPIKECheckBox`, `ConvAUXCheckBox`, `SigMUATab`, `SigSPIKETab`, `SigAUXTab`, `ConvLFPFsField`, `ConvLFPHighpassCheckBox`, `ConvLFPHighpassField`, `ConvLFPLowpassCheckBox`, `ConvLFPLowpassField`, `ConvLFPNotchCheckBox`, `ConvLFPNotchField`, `ConvLFPNotchBWField`, `ConvMUAFsField`, `ConvMUAIntegrationField`, `ConvMUALoField`, `ConvMUAHiField`, `ConvSpikeOrigCheckBox`, `ConvSpikeFsField`, `ConvSpikeLoField`, `ConvSpikeHiField`, `ConvLabelFieldDropDown`, `ConvExcludeHandlingDropDown`, `ConvKeepChannelsField`, `ConvBadModeDropDown`, `ConvBadThresholdField`, `ConvBadListField`, `ConvRemapField`, `ConvResetButton`, `ConvTargetsTable`, `RunStepSignalsButton`, `ConvRefreshButton`

| Property | Type / default | Description |
| --- | --- | --- |
| `ConvLFPCheckBox` | `matlab.ui.control.CheckBox` | Compute: (always in view, above the settings tabs) |
| `SigOverwriteLFPCheckBox` | `matlab.ui.control.CheckBox` | Overwrite existing: Signals.LFP_Overwrite (always in view) |
| `SigOverwriteMUACheckBox` | `matlab.ui.control.CheckBox` | ... MUA_Overwrite |
| `SigOverwriteSPIKECheckBox` | `matlab.ui.control.CheckBox` | ... SPIKE_Overwrite |
| `SigOverwriteAUXCheckBox` | `matlab.ui.control.CheckBox` | ... AUX_Overwrite |
| `SigSummaryLabel` | `matlab.ui.control.Label` | one line: computed, replaced, kept (syncConvertEnableStates) |
| `SigSettingsTabs` | `matlab.ui.container.TabGroup` | LFP \| MUA \| SPIKE \| AUX \| Channels &amp; artifacts \| Output |
| `SigLFPTab` | `matlab.ui.container.Tab` | a signal's tab: "(off)" while it is not computed |
| `SigBlankArtifactsCheckBox` | `matlab.ui.control.CheckBox` | erase the artifact periods before deriving |
| `SigRefLFPCheckBox` | `matlab.ui.control.CheckBox` | the common reference subtracted from the LFP |
| `SigRefMUACheckBox` | `matlab.ui.control.CheckBox` | ... from the MUA |
| `SigRefSPIKECheckBox` | `matlab.ui.control.CheckBox` | ... from the SPIKE band |
| `SigICALFPCheckBox` | `matlab.ui.control.CheckBox` | the ICA components removed from the LFP (Signals.LFP_ICA) |
| `SigICAMUACheckBox` | `matlab.ui.control.CheckBox` | ... from the MUA |
| `SigICASPIKECheckBox` | `matlab.ui.control.CheckBox` | ... from the SPIKE band |

**Spikes tab**

`SpkEnableCheckBox`, `SpkFilterCheckBox`, `SpkBandLoField`, `SpkBandHiField`, `SpkFilterOrderField`, `SpkPolarityDropDown`, `SpkThreshMethodDropDown`, `SpkThresholdField`, `SpkMaxAmpField`, `SpkAlignDropDown`, `SpkAlignWindowField`, `SpkMinPeriodField`, `SpkWinBeforeField`, `SpkWinAfterField`, `SpkWaveSourceDropDown`, `SpkEdgeDropDown`, `SpkChannelsDropDown`, `SpkChannelListField`, `SpkChunkField`, `SpkEdgePadField`, `SpkOutputDirField`, `SpkBrowseOutputButton`, `SpkSuffixField`, `SpkOverwriteCheckBox`, `SpkMatVersionDropDown`, `SpkDatasetDropDown`, `SpkPreviewButton`, `SpkPreviewSecondsField`, `SpkPreviewLabel`, `SpkPreviewTable`, `RunStepSpikesButton`

| Property | Type / default | Description |
| --- | --- | --- |
| `SpkThresholdLabel` | `matlab.ui.control.Label` | "Threshold (x noise MAD)", follows the method |
| `SpkThreshScopeDropDown` | `matlab.ui.control.DropDown` | Spikes.ThresholdScope |
| `SpkCoincModeDropDown` | `matlab.ui.control.DropDown` | Spikes.Coincidence: remove / tag / none |
| `SpkCoincRadiusField` | `matlab.ui.control.NumericEditField` | Spikes.CoincidenceRadiusUm |
| `SpkCoincJitterField` | `matlab.ui.control.NumericEditField` | Spikes.CoincidenceJitterMs |
| `SpkNeighborsButton` | `matlab.ui.control.Button` | opens the SpikeNeighborsDialog |
| `SpkWaveformsCheckBox` | `matlab.ui.control.CheckBox` | its text names the sample the window is centered on (Align) |
| `SpkArtifactModeDropDown` | `matlab.ui.control.DropDown` | artifact periods: reject / erase / none |
| `SpkNeighborsDialog` | = `[]` | the open SpikeNeighborsDialog ([] when none) |

**Export tab**

`ExpEnableCheckBox`, `ExpNWBCheckBox`, `ExpNWBLocationField`, `ExpNWBSpeciesField`, `ExpNWBSexDropDown`, `ExpNWBAgeField`, `ExpNWBTimeZoneField`, `ExpNWBExperimenterField`, `ExpNWBLabField`, `ExpNWBInstitutionField`, `ExpNWBPythonField`, `ExpNWBCondaField`, `ExpNWBInspectCheckBox`, `ExpSignalsField`, `ExpUnitsCheckBox`, `ExpGroupsField`, `ExpEventsCheckBox`, `ExpOutputDirField`, `ExpBrowseOutputButton`, `ExpOverwriteCheckBox`, `ExpTargetsTable`, `RunStepExportButton`, `ExpRefreshButton`

**Analysis tab (config Analysis; the analysis config is read from its file)**

`AnaEnableCheckBox`, `AnaBrowseButton`, `RunStepAnalysisButton`, `AnaRefreshButton`

| Property | Type / default | Description |
| --- | --- | --- |
| `AnaConfigField` | `matlab.ui.control.EditField` | Analysis.ConfigFile |
| `AnaOpenAppButton` | `matlab.ui.control.Button` | open it in EphysFigGenApp (onOpenAnalysisConfig) |
| `AnaReloadButton` | `matlab.ui.control.Button` | read the file again (refreshAnalysisSummary) |
| `AnaSummaryLabel` | `matlab.ui.control.Label` | name, alignment, figures, report, checks |
| `AnaFiguresTable` | `matlab.ui.control.Table` | its figures: id, what each observes (or "across sessions"), panel types, enabled |
| `AnaFiguresCheckBox` | `matlab.ui.control.CheckBox` | Analysis.Figures |
| `AnaReportCheckBox` | `matlab.ui.control.CheckBox` | Analysis.Report |
| `AnaTargetsTable` | `matlab.ui.control.Table` | the step's plan |
| `AnaOpenReportButton` | `matlab.ui.control.Button` | onOpenAnalysisOutput("report") |
| `AnaOpenFiguresButton` | `matlab.ui.control.Button` | onOpenAnalysisOutput("figures") |

**Flow tab**

`FlowRefreshButton`, `FlowSaveButton`, `FlowOpenButton`, `FlowLayoutDropDown`, `FlowSummaryLabel`, `FlowHTML`

| Property | Type / default | Description |
| --- | --- | --- |
| `FlowViewDropDown` | `matlab.ui.control.DropDown` | every parameter \| data-flow overview (a preference) |
| `FlowDirectionDropDown` | `matlab.ui.control.DropDown` | top to bottom \| left to right (a preference) |
| `FlowHideCheckBox` | `matlab.ui.control.CheckBox` | Hide unused (a preference) |
| `FlowHighlight` | `struct` = `struct('Control', {}, 'Saved', {})` | Controls a click in the Diagram marked, with the look to put back (onFlowNavigate / clearFlowHighlight). |
| `FlowZoom` | `struct` = `struct()` | The zoom each Diagram view was left in (a field per view: overview, detail_tree, detail_steps), handed back to its page on a redraw (onFlowNavigate / refreshFlowChart, flowZoom). |

**Run tab**

`RunBehaviorCheckBox`, `RunArtifactsCheckBox`, `RunSortingCheckBox`, `RunKSAtOnceLabel`, `RunSignalsCheckBox`, `RunSpikesCheckBox`, `RunExportCheckBox`, `RunAnalysisCheckBox`, `RunParallelCheckBox`, `RunMaxWorkersField`, `RunTransferBrowseButton`, `RunSelectionLabel`, `RunValidateButton`, `RunButton`, `RunDryButton`, `RunCancelButton`, `RunIssuesTable`, `RunOverallText`, `RunStepBar`, `RunStepText`, `RunStepLabel`, `RunResultsTable`, `RunLogArea`, `RunKSLabel`, `RunDiagramPanel`, `RunMonitorNote`

| Property | Type / default | Description |
| --- | --- | --- |
| `RunKSAtOnceSpinner` | `matlab.ui.control.Spinner` | Sorting.MaxConcurrent |
| `RunKSDevicesField` | `matlab.ui.control.EditField` | Sorting.Devices ("cuda:0, cuda:1") |
| `RunKSQueueCheckBox` | `matlab.ui.control.CheckBox` | hand waiting runs to the monitor (a preference) |
| `RunTransferCheckBox` | `matlab.ui.control.CheckBox` | Transfer.Enabled |
| `RunTransferDestField` | `matlab.ui.control.EditField` | Transfer.Destination |
| `RunTransferMethodDropDown` | `matlab.ui.control.DropDown` | Transfer.Method: "copy" \| "move" |
| `RunTransferWhenDropDown` | `matlab.ui.control.DropDown` | Transfer.When: "step" \| "run" |
| `RunTransferIfExistsDropDown` | `matlab.ui.control.DropDown` | Transfer.IfExists: "version" \| "overwrite" \| "skip" |
| `RunTransferHashCheckBox` | `matlab.ui.control.CheckBox` | Transfer.Verify "hash" |
| `RunAnalysisCopyCheckBox` | `matlab.ui.control.CheckBox` | AnalysisCopy.Enabled |
| `RunPlanButton` | `matlab.ui.control.Button` | Show plan |
| `RunBanner` | `matlab.ui.control.Label` | red: Sorting.DryRun is ticked (syncRunBanner) |
| `RunOverallBar` | `matlab.ui.container.GridLayout` | see setRunBar |
| `RunTimeLabel` | `matlab.ui.control.Label` | the time left and elapsed, beside RunStepLabel (onPipelineProgress) |
| `RunKSStopRunsButton` | `matlab.ui.control.Button` | stop running sorting runs (onStopKSRuns) |
| `RunKSStopQueueButton` | `matlab.ui.control.Button` | drop the queued sorting runs (onStopKSQueue) |
| `RunTransferLabel` | `matlab.ui.control.Label` | where the output copies are (showTransferProgress) |
| `RunTransferBar` | `matlab.ui.container.GridLayout` | see setRunBar |
| `RunTransferStopButton` | `matlab.ui.control.Button` | stop the output copies (onStopTransfers) |
| `RunSplitGrid` | `matlab.ui.container.GridLayout` | right side: progress / results / log \| diagram |
| `RunDiagramHTML` | `matlab.ui.control.HTML` | runDiagramHTML; Data from refreshRunDiagram |
| `RunLeftGrid` | `matlab.ui.container.GridLayout` | the tab's grid: Steps panel over Resource use |
| `RunMonitorPanel` | `matlab.ui.container.Panel` | Resource use, under the Steps panel |
| `RunMonitorBars` | `matlab.ui.container.GridLayout` | CPU, memory, disk, GPU (see setRunBar) |
| `RunMonitorTexts` | `matlab.ui.control.Label` | ... their figures |

**Project and the active dataset**

| Property | Type / default | Description |
| --- | --- | --- |
| `Project` | `EphysProject` = `EphysProject.empty` |  |
| `SelectedDatasetIdx` | `(1,1) double` = `0` | The active dataset (index into Project.Datasets, 0 = none): what the single-dataset controls on every tab work on. |
| `RunningDatasetIdx` | `(1,1) double` = `0` | The dataset the running pipeline is on (index into Project.Datasets, 0 = none): its Project-table row is marked and scrolled to (onPipelineProgress, highlightDatasetRow). |
| `DatasetPickers` | `matlab.ui.control.DropDown` | every tab's Dataset box (datasetPicker) |
| `HiddenSelectedKeys` | `(1,:) string` = `string.empty(1,0)` | ticked dataset keys hidden by the token filters |
| `DatasetsColumnOrder` | `(1,:) string` = `string.empty(1,0)` | datasets-table variables in display order (a preference) |
| `TableSorts` | `(1,1) struct` = `struct()` | each sortable table's remembered sort, a TableSort state by table id (a preference; tableSort) |

**Config model**

| Property | Type / default | Description |
| --- | --- | --- |
| `Config` | `EphysPipelineConfig` = `EphysPipelineConfig()` | working copy |
| `SavedConfigStruct` | `struct` = `struct()` | last saved / opened state |
| `Applying` | `(1,1) logical` = `false` | true while applyConfig pushes values (suppresses onConfigChanged) |
| `ApplyRejected` | `(1,:) string` = `string.empty(1,0)` | Config values a control could not show while applyConfig pushed a config ("Section.Field = value (shown as ...)"; setControlValue). |
| `RecentConfigs` | `(1,:) string` = `string.empty(1,0)` |  |
| `ScriptFolder` | `(1,1) string` = `""` |  |

**Run state**

| Property | Type / default | Description |
| --- | --- | --- |
| `Pipe` | = `[]` | the EphysPipeline being run (for Cancel) |
| `RunResults` | `table` = `EphysPipeline.emptyResults()` | The last Run's Results table (Step, Dataset, Status, Message, Output, Seconds), kept while a Plan fills the results table: the monitor restates a background run's row here as the run ends. |
| `RunActive` | `(1,1) logical` = `false` |  |
| `RunDiagram` | `struct` = `struct('phase', "idle")` | The Run tab diagram's model: phase, times, results so far, one entry per step (resetRunDiagram / updateRunDiagram / finishRunDiagram). |
| `RunStepClock` | = `[]` | The time left of the step under way (onPipelineProgress): a ProgressClock started at the step's first event, and that step. |
| `RunClockStep` | `(1,1) string` = `""` |  |
| `ResourceMonitor` | `struct` = `struct('dir', "", 'started', NaT, 'interval', 2)` | The resource sampler (resource_monitor.ps1) being shown: its folder ("" = none), launch time and interval, and the timer reading it. |
| `ResourceMonitorTimer` | = `[]` |  |
| `ProbePaths` | `(1,:) string` = `string.empty(1,0)` | Probe tab selection state. |
| `SelectedProbeRow` | `(1,1) double` = `0` |  |
| `KSRuns` | `struct` = `EphysPipeline.emptyRuns()` | Background Kilosort4 runs awaiting completion + the polling timer. |
| `KSQueue` | `struct` = `struct('Name', {}, 'dataset', {}, 'prepared', {}, 'root', {})` | Runs whose files are written, waiting for the monitor to start them when a slot frees (queueKSRun): the dataset, the prepared result and the root of the project it was queued in (keepKSRuns keeps it there). |
| `KSMonitorTimer` | = `[]` |  |
| `KSPolling` | `(1,1) logical` = `false` | pollKSRuns is under way: a timer tick that comes in meanwhile does nothing |
| `Transfers` | `OutputTransfer` = `OutputTransfer.empty(1, 0)` | Output transfers (OutputTransfer) the Run tab follows: each Run's copies of its outputs, until they are done (followTransfer), the timer that polls them, and the rate history of their progress row. |
| `TransferMonitorTimer` | = `[]` |  |
| `TransferRateHistory` | `(:,2) double` = `zeros(0, 2)` | [seconds bytes] samples (showTransferProgress) |
| `TransferClock` | = `[]` | ProgressClock from the first sample (time left) |
| `AnalysisCopyWaiting` | `struct` = `struct('dataset', {}, 'resultsDir', {})` | Datasets whose files for the analysis app wait for a background sort to end (AnalysisCopy; copyAnalysisFilesAfterRun): the dataset and the results folder of the sort it waits for. analysisCopySortEnded copies them when it ends. |

**Visualize interaction state (display-only, in-memory)**

| Property | Type / default | Description |
| --- | --- | --- |
| `Viewer` | = `[]` | EphysTraceViewer on VizAxes |
| `VizDataset` | `EphysDataset` = `EphysDataset.empty` | The dataset the plot shows (may differ from the active one). |
| `VizData` | = `[]` | What was loaded for it (onPlotVisualization): sources (its EphysTraceSource array), units, detected, layers, notes, events (EphysTraceViewer.eventLines) and eventsNote (where they came from). |
| `VizHelpFig` | = `[]` | the "?" window (showVizHelp) |
| `VizSourceKind` | `(1,1) string` = `"recording"` | the kind shown, kept across datasets |
| `VizGesture` | `(1,1) string` = `""` | "pan" \| "seek" while a button is held |
| `VizSVGFolder` | `(1,1) string` = `""` | where the last SVG of the view was saved |

**Artifacts tab viewer (in memory; showArtifactView / drawArtifactView)**

| Property | Type / default | Description |
| --- | --- | --- |
| `ArtView` | `struct` = `struct('intervals', zeros(0, 2), 'previewed', false, 'settings', struct(), 'summary', [], 'chunk', [ …` | intervals: the last preview's detected artifacts (recording-relative s) and previewed: whether a preview ran for the active dataset; settings: the detection settings it ran with (a change makes it stale); summary: its analyzeArtifacts result (the per-channel … |
| `ArtOverview` | = `[]` | The strip under the Artifacts tab's plot (drawArtifactOverview): an EphysTraceOverview on ArtOverviewAxes, and the EphysTraceEnvelope of the active dataset's recording as stored that it draws the signal from ([] = none yet). |
| `ArtEnvelope` | = `[]` |  |
| `ArtICAEnvelope` | = `[]` | Where the ICA components are active, on that strip: the EphysTraceEnvelope of EphysTraceSource.components of the active dataset's ICA model (the ICA components window's while it is open; [] = none), and what it gives for the strip's pixel columns … |
| `ArtICAActivity` | = `[]` |  |
| `FigInput` | `struct` = `struct('scroll', [], 'key', [], 'release', [], 'down', [], 'up', [])` | Figure wheel / key / button handlers installed before routeFigureInput: they get the events when neither the Artifacts nor the Visualize tab is showing (the buttons: when the Artifacts tab is not). |

**Trials tab state (in memory; the pairing is saved via Approve)**

| Property | Type / default | Description |
| --- | --- | --- |
| `TrialsEvents` | = `[]` | EphysDataset.digitalEvents(Relabel=false) of the loaded dataset (native-keyed; see namedTrialsEvents) |
| `TrialsEventsIdx` | `(1,1) double` = `0` | dataset index TrialsEvents belongs to |
| `TrialsPairing` | = `[]` | EphysDataset.pairTrials result shown |
| `TrialsSession` | = `[]` | EphysDataset.readBehavior trials of the loaded dataset |
| `TrialsParamColumns` | `(1,:) string` = `string.empty(1,0)` | trial parameters shown as Trials-table columns (a preference) |
| `TrialsLabelParams` | `(1,:) string` = `string.empty(1,0)` | trial parameters shown as trial labels in the Trials plot (a preference) |
| `TrialsColumnOrder` | `(1,:) string` = `string.empty(1,0)` | Trials-table variables in display order (a preference) |
| `TrialsDerivedEvents` | = `repmat(EphysPipelineConfig.defaults("DerivedEvent"), 1, 0)` | Behavior.DerivedEvents as edited (gatherBehaviorSection) |
| `TrialsDerivedDialog` | = `[]` | the open DerivedEventsDialog ([] when none) |

**Copy tab state (in memory)**

| Property | Type / default | Description |
| --- | --- | --- |
| `CopyFound` | = `[]` | findCopySessions table as found (Unstitch restores rows from it) |
| `CopySessions` | = `[]` | the table shown: CopyFound after stitching (DestDir updated by a copy) |
| `CopyTicked` | `(:,1) logical` = `false(0, 1)` | Copy ticks, one per row |
| `CopyStatus` | `(:,1) string` = `strings(0, 1)` | last copySessions CopyStatus per row |
| `CopyMessage` | `(:,1) string` = `strings(0, 1)` | ... and its Message |
| `CopyJob` | = `[]` | copySessions job while a background copy runs ([] when idle) |
| `CopyRows` | `(:,1) double` = `zeros(0, 1)` | CopySessions rows that job was made from, in order |
| `CopyMonitorTimer` | = `[]` | timer polling CopyJob (startCopyMonitor) |
| `CopyCancelRequested` | `(1,1) logical` = `false` | Cancel copy was pressed; the engine stops at once |
| `CopyClock` | = `[]` | ProgressClock from when the running batch was launched (rate and time left) |
| `CopyRateHistory` | `(:,2) double` = `zeros(0, 2)` | [seconds, bytes] over the last few seconds |
| `CopyLiveRow` | `(1,1) double` = `0` | CopySessions row the engine is inside (0: none) |
| `CopyLiveFrac` | `(1,1) double` = `0` | how far through that row it is |
| `CopyLivePos` | `(1,1) double` = `0` | its place in the batch: later rows are still waiting |
| `CopyLivePhase` | `(1,1) string` = `""` | "copying" \| "verifying" \| "stitching" \| "done" |
| `CopyScheduler` | `CopySchedule` = `CopySchedule()` | this user's scheduled copy (a test points it elsewhere) |
| `CopyScheduleTimer` | = `[]` | refreshes its state while a scheduled run is under way |
| `PrecomputeJob` | = `[]` | SessionPrecompute job after Copy selected ([] when none runs) |
| `PrecomputeQueue` | `(1,:) string` = `strings(1, 0)` | session folders waiting for that job to end |
| `PrecomputeTimer` | = `[]` | polls PrecomputeJob (pollPrecompute) |

**Review (sorted output) state**

| Property | Type / default | Description |
| --- | --- | --- |
| `ReviewData` | = `struct([])` |  |
| `ReviewSelectedUnit` | `(1,1) double` = `0` |  |
| `ReviewDatasetIdx` | `(1,1) double` = `0` | dataset the tab last showed (-1 = reload; syncReviewDataset) |
| `ReviewSorts` | `struct` = `struct('dir', {}, 'name', {}, 'label', {})` | that dataset's sorted-output folders (syncReviewDataset) |
| `ReviewDatasetRows` | `(1,:) double` = `zeros(1, 0)` | the dataset (index into Project.Datasets) of each row of ReviewDatasetTable.Data |
| `ReviewDatasetStats` | `struct` = `struct('key', {}, 'folder', {}, 'cells', {}, 'sorts', {}, 'list', {}, 'choice', {})` | What the Datasets table shows of each dataset's sort, by dataset key, read once and again only when asked (refreshReviewDatasets). list: the dataset's sorts (reviewSorts); choice: the folder of the one its Sort cell picked for review ("" = the one in use). |
| `ReviewSpikeWaves` | = `struct([])` | the last unit's spikes read for the shank plot (renderReviewUnitShank) |
| `ReviewShankKey` | `(1,1) string` = `""` | the probe file and shanks the Shanks row is for: the same keeps its selection (syncReviewShanks) |
| `EpsychMetaCache` | = `[]` | Epsych2 session summaries for the Project table's Behavior column, by file (epsychSessionMeta, read again when the file changes; refreshDatasetsTable). |

**Synthetic tab state (in memory)**

| Property | Type / default | Description |
| --- | --- | --- |
| `SynthModel` | = `[]` | the last preview: makeSyntheticRecording(PreviewOnly=true) |

**Clean up tab state (in memory)**

| Property | Type / default | Description |
| --- | --- | --- |
| `CleanupPlan` | = `[]` | planLocalCleanup table + Subject, Include ([] = no preview) |
| `CleanupPlanKeys` | `(1,:) string` = `string.empty(1, 0)` | dataset keys it was made for |
| `CleanupRowMap` | `(:,1) double` = `zeros(0, 1)` | CleanupPlan row of each CleanupTable.Data row |
| `CleanupMove` | = `[]` | cleanupMoveTargets for CleanupPlan's rows ([] = no move, folder or preview) |

**The last run error (Help &gt; Report an issue sends it; issueReport)**

| Property | Type / default | Description |
| --- | --- | --- |
| `LastError` | `MException` = `MException.empty(0, 1)` | what a run stopped on ([] when none) |
| `LastErrorTime` | `(1,1) datetime` = `NaT` | when it was caught |

**Startup**

| Property | Type / default | Description |
| --- | --- | --- |
| `Splash` | `AppSplash` = `AppSplash.empty` | the startup window (AppSplash; isActive while the app starts, closed once it shows) |

**Constants**

| Property | Type / default | Description |
| --- | --- | --- |
| `PrefGroup` | = `'EphysPipelineApp'` |  |
| `RepoURL` | = `"https://github.com/dstolz/ephys_analysis"` | the repository the issue items file against |
| `WikiURL` | = `"https://github.com/dstolz/ephys_analysis/wiki"` | the Help menu's pages |

#### Methods, by group

Every method is public unless marked. The constructor is defined in the class file; every other method in its own file under `@EphysPipelineApp/`.

**Constructor**

| Method | Description |
| --- | --- |
| `obj = EphysPipelineApp(opts)` | Construct behind the startup window (AppSplash): build the UI |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Splash` | `(1,1) logical` | `~batchStartupOptionUsed()` | no one watches a -batch run |

**UI construction**

| Method | Description |
| --- | --- |
| [`buildUI(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/buildUI.m) | Create the figure, menus, toolbar, tabs (workflow order) and the status bar. |
| [`buildMenus(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/buildMenus.m) | File / Dataset / Run / Help menus. |
| [`buildToolbar(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/buildToolbar.m) | Toolbar under the menu bar: the menus' most used commands as icons. |
| [`buildCopyTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/buildCopyTab.m) | Copy tab: find subjects' sessions on the source, pair each |
| [`buildProjectTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/buildProjectTab.m) | Config name, project root / output root, the tags for |
| [`buildTrialsTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/buildTrialsTab.m) | Review the pairing of the trials with the trial digital line. |
| [`buildProbeTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/buildProbeTab.m) | Pick a probe .json, channel-count check, assign to datasets, |
| [`buildArtifactsTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/buildArtifactsTab.m) | Artifacts step: automatic detection settings + preview, |
| [`buildSortingTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/buildSortingTab.m) | Sorting step: Kilosort4, or a SpikeInterface sorter, on a .bin of the recording. |
| [`buildSignalsTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/buildSignalsTab.m) | Signals step: derived LFP / MUA / SPIKE / AUX -&gt; .mat (toMat). |
| [`buildSpikesTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/buildSpikesTab.m) | Spikes step: threshold detection -&gt; .mat. |
| [`buildExportTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/buildExportTab.m) | Export step: an NWB 2 file per dataset. |
| [`buildAnalysisTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/buildAnalysisTab.m) | Analysis step: an EphysFigGenApp config's figures and report. |
| [`buildRunTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/buildRunTab.m) | Run the whole pipeline: step checklist (with how many |
| [`buildFlowTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/buildFlowTab.m) | Flow tab: a flow chart of the processing the working config does. |
| [`buildVisualizeTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/buildVisualizeTab.m) | Controls, toolbar, plot and overview strip of the Visualize tab. |
| [`buildReviewTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/buildReviewTab.m) | Summary stats + plots for a sorted-output folder. |
| [`buildSyntheticTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/buildSyntheticTab.m) | Design, preview and write a synthetic dataset (makeSyntheticRecording). |
| [`buildCleanupTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/buildCleanupTab.m) | Clean up tab: free local disk space, or remove what preprocessing steps wrote. |

**Config model**

| Method | Description |
| --- | --- |
| [`cfg = gatherConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/gatherConfig.m) | The current state of every tab as an EphysPipelineConfig. |
| [`rejected = applyConfig(obj, cfg, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applyConfig.m) | Push a config into every tab and make it the working config. |
| [`setControlValue(obj, ctrl, value, name)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/setControlValue.m) | Show a config value in a control (the apply*Section helpers). |
| [`onConfigChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onConfigChanged.m) | A control changed: re-gather the config, push it to the |
| [`updateTitle(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/updateTitle.m) | Figure title: app name, config name, file and the unsaved marker. |
| [`syncStepEnableStates(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/syncStepEnableStates.m) | The tab strip colors (syncTabStrip), the Run-tab |
| [`syncTabStrip(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/syncTabStrip.m) | Color each tab button by its status and underline the selected tab. |
| [`syncArtSettingsTabs(obj, issues)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/syncArtSettingsTabs.m) | Sign the Artifacts tab's settings tabs that need attention. |
| [`selectTab(obj, tab)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/selectTab.m) | Switch to TAB from the tab strip or from code. |
| [`P = gatherProjectSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/gatherProjectSection.m) | Project section from the Project tab. |
| [`applyProjectSection(obj, P)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applyProjectSection.m) | Project section -&gt; Project tab (root, recursive, save script, |
| [`A = gatherAcquisitionSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/gatherAcquisitionSection.m) | Acquisition section (reader options) from the Source settings panel. |
| [`applyAcquisitionSection(obj, A)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applyAcquisitionSection.m) | Acquisition section (reader options) -&gt; Source settings panel. |
| [`onAcquisitionChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onAcquisitionChanged.m) | A source setting (reader option) changed: update the |
| [`applySelectionToTable(obj, P)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applySelectionToTable.m) | Tick the dataset rows named in a Project section. |
| [`S = gatherProbeSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/gatherProbeSection.m) | Probe section from the Probe tab. |
| [`applyProbeSection(obj, S)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applyProbeSection.m) | Probe section -&gt; Probe tab. |
| [`R = gatherReferenceSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/gatherReferenceSection.m) | Reference section from the Artifacts tab's common-reference panel. |
| [`applyReferenceSection(obj, R)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applyReferenceSection.m) | Reference section -&gt; the Artifacts tab's common-reference panel. |
| [`I = gatherICASection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/gatherICASection.m) | ICA section from the Artifacts tab's ICA settings tab. |
| [`applyICASection(obj, I)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applyICASection.m) | ICA section -&gt; the Artifacts tab's ICA settings tab. |
| [`B = gatherBehaviorSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/gatherBehaviorSection.m) | Behavior section from the Project tab's panel. |
| [`applyBehaviorSection(obj, B)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applyBehaviorSection.m) | Behavior section -&gt; Project tab's panel. |
| [`A = gatherArtifactsSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/gatherArtifactsSection.m) | Artifacts section from the Artifacts tab. |
| [`applyArtifactsSection(obj, A)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applyArtifactsSection.m) | Artifacts section -&gt; Artifacts tab. |
| [`[S, errMsg] = gatherSortingSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/gatherSortingSection.m) | The Sorting tab as a config Sorting section. |
| [`applySortingSection(obj, S)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applySortingSection.m) | Push a config Sorting section into the Sorting tab. |
| [`cfg = gatherConvertConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/gatherConvertConfig.m) | The Signals tab as the config's Signals section. |
| [`applyConvertConfig(obj, cfg)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applyConvertConfig.m) | Push a config Signals section into the Signals tab. |
| [`K = gatherSpikesSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/gatherSpikesSection.m) | Spikes section from the Spikes tab. |
| [`applySpikesSection(obj, K)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applySpikesSection.m) | Spikes section -&gt; Spikes tab. |
| [`P = gatherParallelSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/gatherParallelSection.m) | Parallel section from the Run tab's controls. |
| [`applyParallelSection(obj, P)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applyParallelSection.m) | Parallel section -&gt; Run tab controls. |
| [`X = gatherTransferSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/gatherTransferSection.m) | Transfer section (copy the outputs elsewhere) from the Run tab's controls. |
| [`applyTransferSection(obj, X)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applyTransferSection.m) | Transfer section -&gt; the Run tab's Copy outputs controls. |
| [`onTransferControlsChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onTransferControlsChanged.m) | A Copy outputs control changed: the settings |
| [`onBrowseTransferDest(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onBrowseTransferDest.m) | Choose the folder the Run copies the outputs to (Transfer.Destination). |
| [`X = gatherAnalysisCopySection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/gatherAnalysisCopySection.m) | AnalysisCopy section (copy the files for the analysis app after a Run) from the Run tab's box. |
| [`applyAnalysisCopySection(obj, X)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applyAnalysisCopySection.m) | AnalysisCopy section -&gt; the Run tab's box. |
| [`X = copyAnalysisFiles(obj, datasets)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/copyAnalysisFiles.m) | Copy DATASETS' files for the analysis app, with the copy window's settings. |
| [`copyAnalysisFilesAfterRun(obj, pipe)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/copyAnalysisFilesAfterRun.m) | A Run is over: copy the files for the analysis app of the datasets it made them for. |
| [`analysisCopySortEnded(obj, run, state)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/analysisCopySortEnded.m) | A background sort ended: copy the files for the analysis app of the datasets that waited for it. |
| [`E = gatherExportSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/gatherExportSection.m) | Export section from the Export tab. |
| [`applyExportSection(obj, E)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applyExportSection.m) | Export section -&gt; Export tab. |
| [`A = gatherAnalysisSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/gatherAnalysisSection.m) | Analysis section from the Analysis tab. |
| [`applyAnalysisSection(obj, A)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applyAnalysisSection.m) | Analysis section -&gt; Analysis tab (and the summary of its config file). |
| [`onNewConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onNewConfig.m) | Start from a default config (asks to save unsaved changes). |
| [`onOpenConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onOpenConfig.m) | Pick a config JSON and open it. |
| [`ok = openConfigFile(obj, file)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/openConfigFile.m) | Load a config JSON into the app (no save prompt). |
| [`ok = onSaveConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onSaveConfig.m) | Save the working config to its file (Save As when it has none). |
| [`ok = onSaveConfigAs(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onSaveConfigAs.m) | Pick a file and save the working config there. |
| [`onExportConfigCopy(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onExportConfigCopy.m) | Write a copy of the working config without changing its file. |
| [`onGenerateScript(obj, kind)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onGenerateScript.m) | Write a compact or standalone script for the working config. |
| [`onCreateSyntheticProject(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCreateSyntheticProject.m) | File &gt; Create synthetic test project... |
| [`a = onOpenAnalysisApp(obj, idx)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onOpenAnalysisApp.m) | Open the analysis app (EphysFigGenApp) on this project's outputs. |
| [`dlg = onCopyForAnalysis(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCopyForAnalysis.m) | Open the window that copies the files EphysFigGenApp needs to another folder. |
| [`S = createSyntheticProject(obj, root, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/createSyntheticProject.m) | Write a synthetic test project and open it in the app. |
| [`ok = confirmDiscard(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/confirmDiscard.m) | Ask Save / Discard / Cancel when the config has unsaved changes. |
| [`addRecentConfig(obj, file)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/addRecentConfig.m) | Put FILE at the top of the recent list and rebuild the menu. |
| [`refreshRecentMenu(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshRecentMenu.m) | Rebuild File &gt; Open recent from RecentConfigs. |
| [`p = defaultConfigFolder(~)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/defaultConfigFolder.m) | Repository folder for pipeline configs: pipeline/pipeline_configs. |

**Running**

| Method | Description |
| --- | --- |
| [`pipe = buildPipeline(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/buildPipeline.m) | An EphysPipeline over the scanned project with the working config. |
| [`tf = projectAtRoot(obj, root)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/projectAtRoot.m) | Whether the scanned project is the one under ROOT. |
| [`tf = refuseWhileRunning(obj, what)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refuseWhileRunning.m) | Refuse an action that changes the datasets a run holds. |
| [`runPipeline(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/runPipeline.m) | Run the pipeline (all enabled steps, or Steps=...) on the Run tab. |
| [`choice = confirmRun(obj, steps, n)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/confirmRun.m) | Before a run, ask "Run &lt;steps&gt; on &lt;n&gt; datasets?": Run, Show plan or Cancel. |
| [`alertFailedDatasets(obj, R)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/alertFailedDatasets.m) | End a run that had failures: which datasets failed and why, and a way to the results and the log. |
| [`reportFailure(obj, title, action, subject, cause, tryText, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/reportFailure.m) | Tell the user an action failed, in the apps' one wording, and keep it in a log. |
| [`alertNoProject(obj, title)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/alertNoProject.m) | Say there is no project yet, in the apps' one wording, with a button to the Project tab. |
| [`onIssueActivated(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onIssueActivated.m) | A double-click on a row of the Run tab's issues table: go to the setting it is about. |
| [`[ok, tab] = openSetting(obj, target)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/openSetting.m) | Show the setting(s) named by TARGET: their tab, scrolled into view, focused and highlighted. |
| [`syncRunBanner(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/syncRunBanner.m) | Show the Run tab's red banner while the Sorting tab's "Dry run" box is ticked. |
| [`showTabReason(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/showTabReason.m) | Say in the status bar why the selected tab is amber or red. |
| [`syncProjectEmptyState(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/syncProjectEmptyState.m) | Show the "No project is loaded yet" card until a project is scanned, the datasets table after. |
| [`onShowShortcuts(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onShowShortcuts.m) | Help &gt; Keyboard shortcuts and right-click menus: a small window that lists them. |
| [`onPipelineProgress(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onPipelineProgress.m) | Update the Run-tab bars, results and diagram from an EphysPipeline event. |
| [`onRunStep(obj, step)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onRunStep.m) | Run one step (even if it is disabled in the config). |
| [`onCancelRun(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCancelRun.m) | Ask the running pipeline to stop at its next progress report (after the current dataset). |
| [`onParallelControlsChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onParallelControlsChanged.m) | A Run-tab parallel control changed: the worker |
| [`onValidate(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onValidate.m) | Validate the working config and show the issues on the Run tab. |
| [`showIssues(obj, issues)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/showIssues.m) | Fill the Run-tab issues table. |
| [`showRunResults(obj, T)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/showRunResults.m) | Fill the Run tab's results table with a plan or a run's results T. |
| [`onPlan(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onPlan.m) | Show what a run would do (writes nothing) on the Run tab: the Show plan button. |
| [`refreshStepPlan(obj, step)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshStepPlan.m) | Fill a step tab's targets table from the pipeline plan. |
| [`runLog(obj, fmt, varargin)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/runLog.m) | Append a timestamped line to the Run-tab log. |
| [`setRunBar(~, bar, frac)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/setRunBar.m) | Show FRAC (0..1) on a Run-tab progress bar (two weighted columns). |
| [`resetRunDiagram(obj, steps, dryRun)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/resetRunDiagram.m) | Start the Run tab's diagram afresh. |
| [`updateRunDiagram(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/updateRunDiagram.m) | Move the Run tab's diagram on with one EphysPipeline event. |
| [`finishRunDiagram(obj, R, outcome, note)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/finishRunDiagram.m) | Close the Run tab's diagram when a run ends. |
| [`refreshRunDiagram(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshRunDiagram.m) | Send the run diagram's model to its page. |
| [`html = runDiagramHTML(~)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/runDiagramHTML.m) | The page behind the Run tab's diagram of the run. |
| [`startResourceMonitor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/startResourceMonitor.m) | Launch the resource sampler and the timer that shows it. |
| [`stopResourceMonitor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/stopResourceMonitor.m) | Stop the resource timer and tell the sampler to exit. |
| [`pollResourceMonitor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/pollResourceMonitor.m) | Timer callback: show the sampler's latest sample. |
| [`showResourceSample(obj, S)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/showResourceSample.m) | Show one resource_monitor.ps1 sample in the Resource use panel. |

**Copy tab**

| Method | Description |
| --- | --- |
| [`onCopyFind(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCopyFind.m) | List and pair the subjects' source sessions for the chosen days (findCopySessions). |
| [`onCopyRun(obj, dryRun)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCopyRun.m) | Preview (DRYRUN true) or copy the ticked Copy-tab sessions (copySessions). |
| [`onCopyCancel(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCopyCancel.m) | Ask the running copy engine to stop. |
| [`startCopyMonitor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/startCopyMonitor.m) | Start (or leave running) the timer that follows the copy engine. |
| [`stopCopyMonitor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/stopCopyMonitor.m) | Stop and delete the copy-polling timer if present. |
| [`pollCopyJob(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/pollCopyJob.m) | Timer callback: advance the background copy and show where it is. |
| [`setCopyRunning(obj, running)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/setCopyRunning.m) | Put the Copy tab into (or out of) "a copy is in flight" mode. |
| [`applyCopyResult(obj, sel, R)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applyCopyResult.m) | Write a copySessions result back into the Copy tab's rows. |
| [`finishCopyRun(obj, R)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/finishCopyRun.m) | Report a finished copy batch and, if asked, open what it copied. |
| [`showCopyProgress(obj, frac, msg, info)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/showCopyProgress.m) | Draw where the background copy has got to. |
| [`s = copySummaryText(~, title, R)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/copySummaryText.m) | One line counting how a copySessions result came out. |
| [`refreshCopyTable(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshCopyTable.m) | Show CopySessions with the Copy ticks, the last copy results and row colors. |
| [`onCopyTableEdited(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCopyTableEdited.m) | A Copy tick changed in the source sessions table. |
| [`onCopySorted(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCopySorted.m) | Remember a header click in the Copy tab's table and put the sessions in its order. |
| [`onCopyStitch(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCopyStitch.m) | Merge the selected source rows into one recording with stitched ePsych files (stitchCopySessions). |
| [`onCopyUnstitch(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCopyUnstitch.m) | Put the selected stitched source rows back as findCopySessions found them. |
| [`onBrowseCopyFolder(obj, field)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onBrowseCopyFolder.m) | Pick a folder for one of the Copy tab's root boxes. |
| [`rememberCopyFolder(obj, field)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/rememberCopyFolder.m) | Put the folder a Copy tab root or destination box shows at the top of its list. |
| [`forgetCopyFolders(obj, field, folders)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/forgetCopyFolders.m) | Remove FOLDERS from the list of a Copy tab root or destination box. |
| [`onForgetCopyFolders(obj, field)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onForgetCopyFolders.m) | Ask which entries to remove from a Copy tab root or destination list. |
| [`roots = copyRecordingRoots(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/copyRecordingRoots.m) | The Copy tab's recording roots, as a row of strings. |
| [`copyLog(obj, msg)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/copyLog.m) | Append a timestamped line to the Copy-tab log. |
| [`refreshCopySchedule(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshCopySchedule.m) | Show the scheduled copy's state on the Copy tab. |
| [`onCopyScheduleSave(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCopyScheduleSave.m) | Save the scheduled copy and create its Windows task (CopySchedule.save). |
| [`onCopyScheduleRemove(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCopyScheduleRemove.m) | Delete the scheduled copy's Windows task (CopySchedule.remove). |
| [`onCopyScheduleRunNow(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCopyScheduleRunNow.m) | Start a scheduled run now, in the background (CopySchedule.startNow). |
| [`onCopyScheduleLog(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCopyScheduleLog.m) | Open the scheduled copy's log in the system's text editor. |
| [`steps = copyPrecomputeSteps(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/copyPrecomputeSteps.m) | The steps the Copy tab's Precompute panel ticks (SessionPrecompute.Steps), in their order. |
| [`[file, why] = copyPrecomputeConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/copyPrecomputeConfig.m) | The pipeline config file the precompute uses, or why there is none. |
| [`onCopyPrecomputeBrowse(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCopyPrecomputeBrowse.m) | Pick the pipeline config (.json) the precompute uses. |
| [`startPrecompute(obj, folders)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/startPrecompute.m) | Precompute the session FOLDERS for curation in a hidden MATLAB (SessionPrecompute.start). |
| [`pollPrecompute(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/pollPrecompute.m) | Timer callback: follow the precompute of Copy selected (SessionPrecompute.poll). |
| [`onCopyPrecomputeStop(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCopyPrecomputeStop.m) | Stop the precompute of Copy selected (SessionPrecompute.cancel). |
| [`stopPrecomputeMonitor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/stopPrecomputeMonitor.m) | Stop and delete the timer that follows the precompute job. |

**Project tab**

| Method | Description |
| --- | --- |
| [`onScan(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onScan.m) | Build an EphysProject from the parent dir, gather metadata. |
| [`refreshDatasetsTable(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshDatasetsTable.m) | Rebuild the datasets table from project metadata. |
| [`onNameTokensChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onNameTokensChanged.m) | Name pattern or a token-column tick changed. |
| [`setNameTokenChecks(obj, tokenNames, shown)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/setNameTokenChecks.m) | One "show as column" checkbox per name-pattern token. |
| [`syncTokenFilters(obj, tokenNames, values)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/syncTokenFilters.m) | One filter dropdown per name-pattern token. |
| [`idx = tickedDatasetIndices(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/tickedDatasetIndices.m) | Indices into obj.Project.Datasets that are ticked: |
| [`onDatasetCellSelection(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onDatasetCellSelection.m) | Clicking a Project-table row makes its dataset the active one. |
| [`onDatasetsTableClicked(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onDatasetsTableClicked.m) | A click on a Project-table Tags or Variables cell: edit that one dataset's. |
| [`onEditTags(obj, idx)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onEditTags.m) | Open the tag dialog on datasets IDX (indices into Project.Datasets). |
| [`onEditVariables(obj, idx)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onEditVariables.m) | Open the variable dialog on datasets IDX (indices into Project.Datasets). |
| [`onAutoTags(obj, action, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onAutoTags.m) | The tags for new datasets, beside Scan: "Tag new datasets:", its field and Choose... |
| [`onRefreshMetadata(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onRefreshMetadata.m) | Force re-parse of headers for all datasets, then refresh. |
| [`onSelectDatasets(obj, mode)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onSelectDatasets.m) | Tick dataset rows: all shown, the selected ones, or none (none = run everything). |
| [`onBrowseRoot(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onBrowseRoot.m) | Prompt for the parent directory to scan. |
| [`onOpenFromDatabase(obj, folders)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onOpenFromDatabase.m) | Recordings found in the lab database, as the Project tab's ticked datasets. |
| [`onBrowseOutput(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onBrowseOutput.m) | Prompt for the output root for .bin / Kilosort4 results. |
| [`onBrowseBehaviorDir(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onBrowseBehaviorDir.m) | Add a folder to the Epsych2 session search list. |
| [`onAssociateBehavior(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onAssociateBehavior.m) | Pick an Epsych2 session file for the active dataset. |
| [`onClearBehavior(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onClearBehavior.m) | Remove the active dataset's Epsych2 association. |
| [`idx = selectedDatasetIndices(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/selectedDatasetIndices.m) | Indices into obj.Project.Datasets ticked in the table's "Select" |
| [`applyConfigToProject(obj, P)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applyConfigToProject.m) | Push the working config's shared settings onto a project. |
| [`applyArtifactConfigToProject(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applyArtifactConfigToProject.m) | Push the Artifacts, Reference and ICA sections onto every dataset. |
| [`ok = saveManifests(obj, ds)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/saveManifests.m) | Write the manifests of datasets DS after a per-dataset edit. |

**The active dataset (Dataset menu, every tab's Dataset box, Project-table row)**

| Method | Description |
| --- | --- |
| [`selectDataset(obj, idx, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/selectDataset.m) | Make dataset IDX (into Project.Datasets) the active dataset. |
| [`d = currentDataset(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/currentDataset.m) | The active dataset (see selectDataset), [] when none. |
| [`populateDatasetPickers(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/populateDatasetPickers.m) | Fill the Dataset menu and every tab's Dataset box from the scanned project. |
| [`refreshDatasetMenu(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshDatasetMenu.m) | List the ticked datasets at the top of the Dataset menu. |
| [`refreshDatasetPickers(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshDatasetPickers.m) | List the Project tab's selected datasets in every tab's Dataset box. |
| [`onViewManifest(obj, idx)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onViewManifest.m) | Open datasets' manifests in ManifestViewerApp windows. |
| [`dd = datasetPicker(obj, parent)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/datasetPicker.m) | A tab's Dataset dropdown, bound to the active dataset. |
| [`highlightDatasetRow(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/highlightDatasetRow.m) | Mark the active dataset's row in the Project table. |

**Tools panel (Project tab): the datasets in other programs**

| Method | Description |
| --- | --- |
| [`idx = toolTargets(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/toolTargets.m) | The datasets the Tools panel opens (indices into Project.Datasets). |
| [`syncToolsPanel(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/syncToolsPanel.m) | Name what the Tools panel opens and enable its buttons. |
| [`syncNotesPanel(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/syncNotesPanel.m) | Show the active dataset's note in the Project tab's Notes panel. |
| [`onNotesEdited(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onNotesEdited.m) | Save the Notes box as the note on the dataset it shows. |
| [`syncSourcePanel(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/syncSourcePanel.m) | Show the settings of the active dataset's recording system. |
| [`onOpenTool(obj, tool)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onOpenTool.m) | Open the Tools panel's datasets (toolTargets) in another program. |
| [`[copied, msg] = onCopyManifests(obj, idx, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCopyManifests.m) | Put datasets' manifest files on the clipboard (Tools panel: Copy manifests). |
| [`onOpenOutputFolder(obj, idx)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onOpenOutputFolder.m) | Open datasets' output folders in the system file browser. |

**Trials tab**

| Method | Description |
| --- | --- |
| [`onTrialsLoad(obj, mode)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onTrialsLoad.m) | Read the digital lines of the active dataset and pair its trials. |
| [`onTrialsPrefetch(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onTrialsPrefetch.m) | Read and cache the digital lines of every ticked dataset. |
| [`repairTrials(obj, cuts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/repairTrials.m) | Pair the Trials-tab dataset from the in-memory events and show it. |
| [`refreshTrialsView(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshTrialsView.m) | Summary, trials table, cut spinners and lines plot from TrialsPairing. |
| [`refreshTrialsTable(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshTrialsTable.m) | The Trials table from TrialsPairing and the loaded session. |
| [`refreshTrialsPlot(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshTrialsPlot.m) | The Trials tab's plot of the digital lines from TrialsPairing. |
| [`order = trialsColumnOrder(obj, shown)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/trialsColumnOrder.m) | The Trials-table column order to remember. |
| [`onTrialsTableMenu(obj, menu, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onTrialsTableMenu.m) | Build the Trials table's context menu as it opens. |
| [`onTrialsPlotMenu(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onTrialsPlotMenu.m) | Rebuild the Trials plot's "Trial labels" list as its context menu opens. |
| [`clearTrialsView(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/clearTrialsView.m) | Forget the loaded events / session / pairing (dataset changed or rescanned). |
| [`fillTrialsLines(obj, S)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/fillTrialsLines.m) | One row per digital line of the loaded events: Native \| |
| [`E = namedTrialsEvents(obj, S)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/namedTrialsEvents.m) | The loaded (native-keyed) events named by the Signals |
| [`onTrialsLinesEdited(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onTrialsLinesEdited.m) | A Name or Inverted cell of the Trials lines table changed. |
| [`setTrialsLineItems(obj, names, trialLine)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/setTrialsLineItems.m) | Trial-line dropdown: the given line names plus TRIALLINE (selected). |
| [`syncTrialsButtons(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/syncTrialsButtons.m) | Enable the pairing actions only when a pairing is shown. |
| [`syncTrialsCuts(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/syncTrialsCuts.m) | Cut spinners (limits, values, enable) and their labels from TrialsPairing. |
| [`onTrialsCutsChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onTrialsCutsChanged.m) | A cut spinner changed: re-pair with the cuts shown. |
| [`ok = onTrialsApprove(obj, status)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onTrialsApprove.m) | Save the shown pairing in the manifest as approved / unreviewed. |
| [`onTrialsApproveNext(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onTrialsApproveNext.m) | Approve the shown pairing, then load the next one to review. |
| [`onTrialsWriteBehavior(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onTrialsWriteBehavior.m) | Write &lt;name&gt;_behavior.mat with the shown pairing. |
| [`onTrialsToWorkspace(obj, source)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onTrialsToWorkspace.m) | Put the active dataset's behavior data in the base workspace. |
| [`onTrialsSettingsChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onTrialsSettingsChanged.m) | A pairing setting changed: update the config, re-pair. |
| [`onTrialsDerivedEvents(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onTrialsDerivedEvents.m) | Open the Derived events window (or bring it to the front). |
| [`syncTrialsDerived(obj, preview)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/syncTrialsDerived.m) | The Trials tab's derived-events line and the open Derived events window. |
| [`[E, D, failed, T] = trialsDerived(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/trialsDerived.m) | The loaded pairing's events with the derived events cut from them. |

**Artifacts tab**

| Method | Description |
| --- | --- |
| [`onDetectArtifacts(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onDetectArtifacts.m) | Run the artifact detector over a dataset and show the summary. |
| [`tf = showCachedArtifacts(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/showCachedArtifacts.m) | Show the active dataset's kept artifact detection on the Artifacts tab, without reading the recording. |
| [`onArtifactControlsChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onArtifactControlsChanged.m) | Sync enable states, then the config and the viewer |
| [`refreshManualArtifactsTable(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshManualArtifactsTable.m) | Show the active dataset's manual periods: their count, and their list in the Manual periods window. |
| [`onManualArtifacts(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onManualArtifacts.m) | Open the Manual periods window: the active dataset's manual periods, marked on the Artifacts plot. |
| [`refreshReferencePanel(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshReferencePanel.m) | The Artifacts tab's Reference settings tab for the |
| [`refreshICAPanel(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshICAPanel.m) | The Artifacts tab's ICA settings tab for the active dataset. |
| [`onICAComponents(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onICAComponents.m) | Open the ICA components window on the active dataset. |
| [`refreshArtifactICA(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshArtifactICA.m) | The Artifacts plot follows the ICA components window: its ticks, the component it shows, its model. |
| [`onICAFitTicked(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onICAFitTicked.m) | Fit the ICA model of every ticked dataset now, so their review needs no fit. |
| [`onSuggestReferenceExclude(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onSuggestReferenceExclude.m) | Suggest the active dataset's channels to leave out |
| [`onReferenceExcludeEdited(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onReferenceExcludeEdited.m) | Set the active dataset's channels left out of the |
| [`onLocalReference(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onLocalReference.m) | Open the Local reference window on the active dataset's probe. |
| [`why = saveLocalReference(obj, d, map, probeFile, ticked)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/saveLocalReference.m) | Keep a local reference map on dataset D, or on the ticked datasets. |
| [`why = saveLocalReferenceDefault(obj, d, map, probeFile)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/saveLocalReferenceDefault.m) | Keep a local reference map on dataset D and as its probe's default. |
| [`onSuggestBadChannels(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onSuggestBadChannels.m) | Suggest the active dataset's bad channels: a noise |
| [`onBadChannelsEdited(obj, scope)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onBadChannelsEdited.m) | Set bad channels from the Artifacts tab's Bad field |
| [`onClearManualArtifacts(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onClearManualArtifacts.m) | Remove the active dataset's manual periods (manifest too), after a confirmation. |
| [`showArtifactView(obj, span)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/showArtifactView.m) | Read the signal around one detected artifact, or a stretch of the recording, and draw it. |
| [`drawArtifactView(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/drawArtifactView.m) | Draw one detected artifact, or a stretch: what a run removes and keeps. |
| [`drawArtifactOverview(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/drawArtifactOverview.m) | The strip under the Artifacts tab's plot: the active dataset's whole recording. |
| [`tf = onArtViewInput(obj, kind, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onArtViewInput.m) | The Artifacts tab's plot: scale it, shade it, move a bound, mark a period. |
| [`syncArtProbeControls(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/syncArtProbeControls.m) | Fit the Artifacts tab's probe controls to the active |
| [`refreshArtChannelTable(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshArtChannelTable.m) | The last preview's per-channel counts, in the |
| [`measureArtifactSelection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/measureArtifactSelection.m) | Score the stretch selected on the Artifacts plot with every method. |
| [`showArtResults(obj, on)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/showArtResults.m) | Show or hide the Artifacts tab's right column. |
| [`routeFigureInput(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/routeFigureInput.m) | Share the figure's wheel, key and button callbacks between |

**Visualize tab**

| Method | Description |
| --- | --- |
| [`onPlotVisualization(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onPlotVisualization.m) | Load the active dataset into the Visualize tab and draw it. |
| [`applyVizSettings(obj, what)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applyVizSettings.m) | Hand the Visualize controls to the viewer (without drawing). |
| [`onVizControlsChanged(obj, what)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onVizControlsChanged.m) | A Visualize control changed: apply it and draw. |
| [`onVizViewChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onVizViewChanged.m) | The viewer moved: show its view in the fields and the status line. |
| [`tf = onVizInput(obj, kind, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onVizInput.m) | The wheel and the keys on the Visualize plot. |
| [`onVizButtonDown(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onVizButtonDown.m) | Begin a gesture on the Visualize plot. |
| [`onVizButtonUp(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onVizButtonUp.m) | End the Visualize gesture in progress (pan or seek). |
| [`refreshVizShading(obj, draw)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshVizShading.m) | Give the viewer the artifact periods to shade (and draw). |
| [`[iv, why, source] = vizDetectedIntervals(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/vizDetectedIntervals.m) | The detected artifacts the Visualize plot shades orange. |
| [`tf = vizActive(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/vizActive.m) | True when the Visualize tab is showing a loaded dataset. |
| [`d = currentVizDataset(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/currentVizDataset.m) | Dataset handle backing the currently cached Visualize data ([] none). |
| [`updateVizArtStatus(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/updateVizArtStatus.m) | Refresh the artifact-count label under the Visualize controls, |
| [`syncVizDataset(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/syncVizDataset.m) | Flag a Visualize plot of a dataset other than the active one. |
| [`loadVizEvents(obj, out, read)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/loadVizEvents.m) | The plotted dataset's digital-input events, for the Visualize plot. |
| [`onVizReadEvents(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onVizReadEvents.m) | Read events: the plotted dataset's digital inputs from the recording. |
| [`onVizEventJump(obj, direction)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onVizEventJump.m) | The toolbar's arrows: the chosen event line's next (1) or previous (-1) onset. |
| [`onVizSaveSVG(obj, file)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onVizSaveSVG.m) | Save the Visualize plot's view as an SVG of vectors. |
| [`showVizHelp(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/showVizHelp.m) | A small window listing the Visualize plot's mouse and key controls. |

**Probe tab**

| Method | Description |
| --- | --- |
| [`refreshProbeList(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshProbeList.m) | Populate the probe table from the probe folder. |
| [`onProbeSelected(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onProbeSelected.m) | Show probe metadata, whether Kilosort4 can read the probe |
| [`onImportProbe(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onImportProbe.m) | Copy an external probe .json into the probe folder. |
| [`onDesignProbe(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onDesignProbe.m) | Open the probeinterface-backed probe designer. |
| [`m = onOpenChannelMapper(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onOpenChannelMapper.m) | Open the channel mapper (probe sites -&gt; headstage channels). |
| [`result = runProbeTool(obj, varargin)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/runProbeTool.m) | Invoke probe_tool.py (probeinterface front-door) via system(). |
| [`onAssignProbe(obj, scope)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onAssignProbe.m) | Assign the selected probe .json to one or all datasets. |
| [`onAddProbeRule(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onAddProbeRule.m) | Add a probe rule: the active dataset's subject -&gt; the selected probe. |
| [`onRemoveProbeRule(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onRemoveProbeRule.m) | Remove the rule rows selected in the probe rules table. |
| [`onApplyProbeRules(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onApplyProbeRules.m) | Assign the probe rules to the datasets without a probe of their own. |
| [`onApplyExclude(obj, scope)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onApplyExclude.m) | Set per-recording channel exclusions from the Probe tab field. |
| [`onBrowseProbeFolder(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onBrowseProbeFolder.m) | Prompt for the folder that holds probe .json files. |
| [`pf = selectedProbeFile(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/selectedProbeFile.m) | Full path of the probe in the currently selected ProbeTable row |
| [`onProbeRowSelected(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onProbeRowSelected.m) | ProbeTable row click -&gt; update the active probe and its info/plot. |
| [`onEditProbeJSON(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onEditProbeJSON.m) | Open the selected probe .json in the MATLAB editor (or system default). |
| [`syncExcludeField(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/syncExcludeField.m) | Mirror the active dataset's ExcludeChannels into the edit field. |
| [`selectProbeRow(obj, row)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/selectProbeRow.m) | Programmatically focus a ProbeTable row (highlight + info panel). |
| [`onProbeNotesEdited(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onProbeNotesEdited.m) | Persist an edited Notes cell back into the probe .json file. |
| [`saveProbeNotes(obj, pf, notes)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/saveProbeNotes.m) | Write the optional "notes" field into a probe .json with a minimal |
| [`p = defaultProbeFolder(~)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/defaultProbeFolder.m) | Repository probe folder: pipeline/probes (next to this @-folder). |
| [`onUseSelectedProbeAsDefault(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onUseSelectedProbeAsDefault.m) | Copy the selected probe file into the config's default. |

**Sorting tab**

| Method | Description |
| --- | --- |
| [`onBrowsePython(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onBrowsePython.m) | Prompt for the python/conda executable. |
| [`onBrowseBinDir(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onBrowseBinDir.m) | Pick the folder the sorting .bin is written to (Sorting.BinDir). |
| [`setDropIfMember(obj, dd, value, name)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/setDropIfMember.m) | Set a dropdown's Value only if VALUE is one of its ItemsData (or Items |
| [`onOptimizeKS4ForProbe(obj, ifMissing)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onOptimizeKS4ForProbe.m) | Load the Kilosort4 parameters saved for a probe. |
| [`onResetKS4Params(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onResetKS4Params.m) | Put every Kilosort4 parameter back to its default. |
| [`p = defaultPythonExe(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/defaultPythonExe.m) | Best-guess python for the Kilosort4 sorting step, used to seed the |
| [`onUseSortingFolder(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onUseSortingFolder.m) | Pin a sorted (phy) results folder to the active dataset. |
| [`onUseAutoSorting(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onUseAutoSorting.m) | Back to the auto-discovered run under the output folder. |
| [`refreshSortingLabel(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshSortingLabel.m) | Describe the active dataset's sorted-output association |
| [`onSorterChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onSorterChanged.m) | The Sorter drop-down changed: Kilosort4 &lt;-&gt; a SpikeInterface sorter. |
| [`showSorterControls(obj, S)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/showSorterControls.m) | Show the parameters of the sorter the Sorter drop-down names. |
| [`refreshSorterItems(obj, want)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshSorterItems.m) | Fill the Sorter drop-down: Kilosort4, then the SpikeInterface sorters. |
| [`onFindSorters(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onFindSorters.m) | List the SpikeInterface sorters installed in the Python env. |
| [`onResetSIParams(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onResetSIParams.m) | Put the SpikeInterface sorter's parameters back to its defaults. |
| [`txt = siDefaultParams(obj, sorter)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/siDefaultParams.m) | SORTER's default parameters as JSON text, as SpikeInterface gives them. |
| [`onLaunchPhy(obj, idx)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onLaunchPhy.m) | Open phy's template-gui on datasets' KS4 results. |
| [`ok = launchPhy(obj, resultsDir, label, ds)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/launchPhy.m) | Run `phy template-gui params.py` detached in RESULTSDIR. |
| [`startKSMonitor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/startKSMonitor.m) | Start (or leave running) the timer that polls background sorting runs. |
| [`stopKSMonitor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/stopKSMonitor.m) | Stop and delete the polling timer if present. |
| [`pollKSRuns(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/pollKSRuns.m) | Timer callback: stream each background sort run's log, |
| [`queueKSRun(obj, d, res)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/queueKSRun.m) | The pipeline's QueueFcn: hold a prepared sorting run for the monitor. |
| [`onStopKSQueue(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onStopKSQueue.m) | Drop the queued Kilosort4 runs that have not started. |
| [`onStopKSRuns(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onStopKSRuns.m) | Ask which running sorting runs to stop, then stop them. |
| [`stopKSRuns(obj, names)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/stopKSRuns.m) | Stop background sort runs (Kilosort4, SpikeInterface) that are going. |
| [`markKSResult(obj, name, output, status, message, addSeconds)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/markKSResult.m) | Restate the Run tab's result row of a background Kilosort4 run. |
| [`keepKSRuns(obj, withQueue)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/keepKSRuns.m) | Keep the background Kilosort4 runs for the app's next launch. |
| [`followKeptKSRuns(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/followKeptKSRuns.m) | Follow again the Kilosort4 runs going when the app last closed. |
| [`offerKeptKSQueue(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/offerKeptKSQueue.m) | After a scan, offer back the Kilosort4 queue kept for its root. |
| [`T = restoreKSQueue(obj, action)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/restoreKSQueue.m) | Queue again, or drop, the sorting runs kept for the scanned project's root. |
| [`followTransfer(obj, X)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/followTransfer.m) | Follow a Run's output transfer on the Run tab until it is done. |
| [`pollTransfers(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/pollTransfers.m) | Timer callback: advance every output transfer and show where they are. |
| [`showTransferProgress(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/showTransferProgress.m) | The Run tab's last row: where the output copies have got to. |
| [`markTransferResult(obj, X, b)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/markTransferResult.m) | Restate the Run tab's "transfer" row of batch B's dataset. |
| [`onStopTransfers(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onStopTransfers.m) | Stop copying the outputs (Stop copying..., after a confirmation). |
| [`stopTransferMonitor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/stopTransferMonitor.m) | Stop and delete the timer polling the output transfers. |
| [`log(obj, fmt, varargin)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/log.m) | Append a timestamped line to the sorting log area. |
| [`appendLogLines(obj, lines)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/appendLogLines.m) | Append a block of pre-formatted lines to the sorting log area in |

**Signals tab**

| Method | Description |
| --- | --- |
| [`syncConvertEnableStates(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/syncConvertEnableStates.m) | Enable each option only when the signal/mode it belongs to is on (an |
| [`onConvertControlsChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onConvertControlsChanged.m) | Sync enable states, the config and the plan preview. |
| [`onResetConvertConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onResetConvertConfig.m) | Restore the Signals tab to the section defaults (step stays as is). |
| [`onBrowseConvertOutput(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onBrowseConvertOutput.m) | Prompt for the folder that receives the derived-signal .mat files. |

**Spikes / Export tabs**

| Method | Description |
| --- | --- |
| [`syncSpikesEnableStates(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/syncSpikesEnableStates.m) | Enable Spikes-tab controls per mode. |
| [`onSpikesControlsChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onSpikesControlsChanged.m) | Sync enable states, then the config. |
| [`onSpikesPreview(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onSpikesPreview.m) | Detect on the first seconds of the active dataset. |
| [`onSpikesNeighbors(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onSpikesNeighbors.m) | Open the Spike neighbors window on the active dataset's probe. |
| [`onBrowseSpikesOutput(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onBrowseSpikesOutput.m) | Pick the folder for the spikes .mat files. |
| [`onBrowseExportOutput(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onBrowseExportOutput.m) | Pick the folder for the export files. |

**Analysis tab**

| Method | Description |
| --- | --- |
| [`onAnalysisControlsChanged(obj, what)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onAnalysisControlsChanged.m) | An Analysis-tab control changed. |
| [`onBrowseAnalysisConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onBrowseAnalysisConfig.m) | Choose the analysis config (Analysis.ConfigFile). |
| [`a = onOpenAnalysisConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onOpenAnalysisConfig.m) | Open the Analysis step's config in the analysis app (EphysFigGenApp). |
| [`refreshAnalysisSummary(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshAnalysisSummary.m) | Show what the Analysis step's config holds (Analysis tab). |
| [`onOpenAnalysisOutput(obj, what)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onOpenAnalysisOutput.m) | Open what the Analysis step writes: its report or a figure folder. |

**Flow tab**

| Method | Description |
| --- | --- |
| [`refreshFlowChart(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshFlowChart.m) | Redraw the Flow tab's chart from the working config. |
| [`[html, summary] = flowChartHTML(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/flowChartHTML.m) | Flow chart of the working config as a standalone HTML page. |
| [`[html, summary, model] = flowOverviewHTML(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/flowOverviewHTML.m) | The Diagram's overview: how data flows through the pipeline. |
| [`tf = hideUnused(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/hideUnused.m) | Whether the Diagram leaves out what the config does not use (false before the tab is built). |
| [`onFlowHideChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onFlowHideChanged.m) | Redraw the Diagram with or without what the config does not use. |
| [`onSaveFlowChart(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onSaveFlowChart.m) | Write the Flow tab's chart as a standalone .html file. |
| [`onOpenFlowChartInBrowser(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onOpenFlowChartInBrowser.m) | Write the Flow tab's chart to a temp file and open it in the default browser. |
| [`onFlowViewChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onFlowViewChanged.m) | Redraw the Diagram in the view just picked. |
| [`onFlowLayoutChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onFlowLayoutChanged.m) | Redraw the Diagram in the layout or direction just picked. |
| [`onFlowNavigate(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onFlowNavigate.m) | Open the setting a box in the Diagram draws. |
| [`ctrls = flowNavControls(obj, target)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/flowNavControls.m) | The controls one Diagram box stands for. |
| [`clearFlowHighlight(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/clearFlowHighlight.m) | Put back the look of the controls a Diagram click marked. |

**Review tab**

| Method | Description |
| --- | --- |
| [`loadReviewResults(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/loadReviewResults.m) | Parse a sorted-output folder and populate the Review tab. |
| [`renderReviewPlots(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/renderReviewPlots.m) | Draw the Review-tab axes from cached ReviewData. |
| [`renderReviewUnitShank(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/renderReviewUnitShank.m) | Draw the selected unit's spikes on the shank it was detected on. |
| [`C = reviewSpikeWaves(obj, chans, u)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/reviewSpikeWaves.m) | A unit's spikes on CHANS, the selected unit's read once and kept. |
| [`onBrowseReviewFolder(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onBrowseReviewFolder.m) | Prompt for a sorted-output folder to review (any sorter's phy files). |
| [`onOpenReviewFolder(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onOpenReviewFolder.m) | Open the current results folder in the system file browser. |
| [`onReviewOpenPhy(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onReviewOpenPhy.m) | Open the Review tab's results folder in phy's template-gui. |
| [`syncReviewDataset(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/syncReviewDataset.m) | Show the active dataset's sorted output on the Review tab. |
| [`refreshReviewDatasets(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshReviewDatasets.m) | Fill the Review tab's Datasets table, the tab's choice of dataset. |
| [`onReviewDatasetSelected(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onReviewDatasetSelected.m) | A click on a row of the Review tab's Datasets table makes its dataset active. |
| [`showReviewSorts(obj, folder)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/showReviewSorts.m) | Set whether the Review tab's Use this sort is on for the sort shown. |
| [`onReviewSortEdited(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onReviewSortEdited.m) | A Sort cell of the Review tab's Datasets table was edited: remember the sort picked for that dataset. |
| [`folder = reviewSortChoice(obj, idx)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/reviewSortChoice.m) | The folder of the sort picked for dataset IDX in the Datasets table's Sort cell. |
| [`onReviewRefresh(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onReviewRefresh.m) | Read the active dataset's row, its sorts and the loaded sort again. |
| [`onReviewUseSort(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onReviewUseSort.m) | Make the sort the Review tab shows the active dataset's sorted output. |
| [`onReviewUnitSelected(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onReviewUnitSelected.m) | Table row click -&gt; focus the plots on that single unit. |
| [`onReviewNoteEdited(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onReviewNoteEdited.m) | Save a Notes cell of the Review units table. |
| [`onReviewAllUnits(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onReviewAllUnits.m) | Clear the unit selection and show all units again. |
| [`onReviewCriteriaChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onReviewCriteriaChanged.m) | A good-unit criterion was edited: the config, then the QC column. |
| [`onReviewQCReport(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onReviewQCReport.m) | Write the loaded sort's unit-quality page and open it. |
| [`fig = onReviewUnitsFigure(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onReviewUnitsFigure.m) | Draw the selected units on their shanks in a new figure, side by side. |
| [`showReviewUnits(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/showReviewUnits.m) | Fill the Review units table from ReviewData, in the table's sort. |

**Synthetic tab**

| Method | Description |
| --- | --- |
| [`ok = onSynthPreview(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onSynthPreview.m) | Preview: build what Generate would write and plot it. |
| [`renderSynthPreview(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/renderSynthPreview.m) | Draw the Synthetic tab's preview from SynthModel (onSynthPreview). |
| [`onSynthGenerate(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onSynthGenerate.m) | Generate...: confirm where and how much, then write (generateSynthetic). |
| [`T = generateSynthetic(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/generateSynthetic.m) | Write the Synthetic tab's dataset (the core of Generate..., no questions asked). |
| [`onSynthDesign(obj, action)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onSynthDesign.m) | The Synthetic tab's editing buttons. |
| [`onSynthControlsChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onSynthControlsChanged.m) | A Synthetic-tab setting changed: resync, and flag the preview as old. |
| [`syncSynthControls(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/syncSynthControls.m) | Fill the Synthetic tab's table lists from the task's lines and parameters. |
| [`D = gatherSynthDesign(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/gatherSynthDesign.m) | The SyntheticDesign the Synthetic tab's tables and noise fields describe. |
| [`applySynthDesign(obj, D)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/applySynthDesign.m) | Show SyntheticDesign D in the Synthetic tab's tables and noise fields. |
| [`[vars, names, widths] = synthColumns(~, kind)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/synthColumns.m) | The Synthetic tab's units / evoked-potential table columns, in display order. |
| [`[lines, params, trialLine] = synthSourceLists(~)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/synthSourceLists.m) | The digital lines and numeric Epsych2 parameters of the built-in task. |
| [`[args, acq] = synthGeneratorArgs(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/synthGeneratorArgs.m) | The makeSyntheticRecording options the Synthetic tab describes. |
| [`root = synthOutputRoot(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/synthOutputRoot.m) | Where the Synthetic tab writes: the Folder box, else &lt;project root&gt;_synthetic. |
| [`[folder, why] = synthOutputFolder(obj, acq)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/synthOutputFolder.m) | The recording folder Generate writes: &lt;root&gt;\&lt;Subject&gt;\&lt;Subject&gt;_&lt;start&gt;. |

**Clean up tab**

| Method | Description |
| --- | --- |
| [`onCleanupPreview(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCleanupPreview.m) | List the selected datasets' files as Remove or Keep (planLocalCleanup). |
| [`onCleanupRun(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCleanupRun.m) | Confirm, then remove the ticked Remove rows of the Clean up preview (runCleanup). |
| [`R = runCleanup(obj, T)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/runCleanup.m) | Remove T's Remove rows the way the Clean up tab says (runLocalCleanup), then show what is left. |
| [`onCleanupMethodChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCleanupMethodChanged.m) | Show what the chosen Removed files go method does; the folder and If a file is already there only for a move. |
| [`onCleanupBrowseDest(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCleanupBrowseDest.m) | Pick the folder the Clean up tab moves removed files into. |
| [`onCleanupSettingsChanged(obj, why)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCleanupSettingsChanged.m) | Drop the Clean up preview when what it was made for has changed. |
| [`onCleanupFileTicked(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCleanupFileTicked.m) | Include or exclude one file of the Clean up preview (Include column). |
| [`onCleanupSelect(obj, how)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onCleanupSelect.m) | Tick or untick the Remove files shown in the Clean up table. |
| [`refreshCleanupScope(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshCleanupScope.m) | Say which datasets the Clean up tab acts on; drop a preview made for others. |
| [`refreshCleanupTable(obj, part)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshCleanupTable.m) | Show the Clean up preview (CleanupPlan): its rows and the totals. |
| [`changed = refreshCleanupMove(obj, look)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/refreshCleanupMove.m) | Check the Move folder for the Clean up preview's files and decide what each would do (cleanupMoveTargets). |

**App-wide**

| Method | Description |
| --- | --- |
| [`loadPreferences(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/loadPreferences.m) | Restore app preferences and open the last config. |
| [`savePreferences(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/savePreferences.m) | Persist app preferences (not the pipeline config). |
| [`s = tableSort(obj, id)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/tableSort.m) | The remembered sort of one of the app's sortable tables. |
| [`onTableSorted(obj, id, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onTableSorted.m) | Remember a header click in sortable table ID (its DisplayDataChangedFcn). |
| [`onTableSortMenu(obj, menu, id)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onTableSortMenu.m) | Build sortable table ID's context menu as it opens. |
| [`clearTableSort(obj, id)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/clearTableSort.m) | Forget sortable table ID's sort and show its rows in the app's own order. |
| [`onClose(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onClose.m) | Ask about unsaved changes, stop background work, persist prefs, close. |
| [`stopTimers(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/stopTimers.m) | Stop and delete the app's timers: the Kilosort4 monitor, the |
| [`setStatus(obj, message, hint)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/setStatus.m) | Update the bottom status bar. MESSAGE describes the last action or |
| [`hint = suggestNextStep(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/suggestNextStep.m) | Next useful action from the project / config state. |
| [`onTabChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onTabChanged.m) | Refresh the tab strip, the status hint and per-tab previews on tab change. |
| [`url = helpURL(obj, page)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/helpURL.m) | Address of a page of the GitHub wiki (EphysPipelineApp.WikiURL). |
| [`onHelp(obj, page)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onHelp.m) | Open a wiki page (see helpURL) in the system browser. |
| [`onReportIssue(obj, kind)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/onReportIssue.m) | Compose a GitHub issue about this session and open it prefilled. |
| [`body = issueReport(obj, kind, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/issueReport.m) | Markdown body of a GitHub issue about this session. |
| [`[url, truncated] = issueURL(obj, kind, title, body)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/issueURL.m) | Address of a prefilled "new issue" form on GitHub. |

**Methods defined in separate files**

| Method | Description |
| --- | --- |
| [`result = runProbeToolWith(pythonExe, condaEnv, varargin)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineApp/runProbeToolWith.m) | *(Static)* Run probe_tool.py with a given Python (and conda env) via system(). |
