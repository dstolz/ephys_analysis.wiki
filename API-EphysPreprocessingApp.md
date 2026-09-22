`EphysPreprocessingApp` is the GUI: a programmatic `uifigure` handle class (not an App Designer `.mlapp`). It edits one [`EphysPipelineConfig`](API-EphysPipelineConfig) and runs it with [`EphysPipeline`](API-EphysPipeline) over an [`EphysProject`](API-EphysProject). It duplicates no processing logic: every action calls the same methods a script would.

This page is for people changing the app. The tab-by-tab user guide starts at [App overview](App-Overview).

**Source:** [`pipeline/@EphysPreprocessingApp/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline/%40EphysPreprocessingApp) — the classdef plus about 250 method files. Two PowerShell helpers sit beside it in `pipeline/`: `copy_engine.ps1` (the Copy tab's detached copy) and `resource_monitor.ps1` (the Run tab's resource sampler).

## File-naming conventions

| Pattern | Role |
| --- | --- |
| `buildUI.m`, `buildMenus.m`, `build<Tab>Tab.m` | construct the window, the menus and each tab |
| `gather<Section>.m` / `apply<Section>.m`, `gatherConfig.m` / `applyConfig.m` | move values between the controls and the config |
| `on<Thing>.m` | callbacks: buttons, menus, table edits, plot interaction |
| `refresh<Thing>.m`, `sync<Thing>.m` | redraw a table or plot; make dependent controls agree |
| `<thing>.m` (e.g. `currentDataset`, `selectedProbeFile`) | small queries used by several callbacks |

## Startup and shutdown

The constructor runs `buildUI`, `loadPreferences`, `refreshCopySchedule(Fill=true)`, `refreshProbeList` and `updateTitle`. `buildUI` creates the figure (default 1240×800), builds the menus, then **hides the tab group's own headers** and draws a strip of buttons in their place, because tab headers cannot be coloured. `obj.Tabs.SelectedTab` stays the source of truth; `selectTab(tab)` switches and fires `onTabChanged`, which assigning `SelectedTab` directly does not.

The 14 tabs, in strip order (`obj.TabList`): Copy, Project, Trials, Probe, Artifacts, Sorting, Signals, Spikes, Export, Diagram, Run, Visualize, Review, Clean up. The Diagram tab's property is still `TabFlow` (built by `buildFlowTab`); Clean up is `TabCleanup`. They are *built* in a different order (Visualize before Artifacts, which links to it), and the app opens on Project.

`onClose` asks about unsaved changes and, while a copy runs, whether to close anyway (the copy engine finishes on its own, but nothing verifies it or writes its manifest). It then cancels a running pipeline, stops the Kilosort4, copy and resource-monitor timers and the scheduled-copy timer, saves preferences and deletes the figure. Headless code should instead call `stopKSMonitor()`, `stopResourceMonitor()` and `delete(app.Fig)`, which skips the prompts and leaves preferences alone.

## The config model

```text
control callback ─► onConfigChanged ─► gatherConfig ─► applyConfigToProject
                                         │                   │
                                         ▼                   ▼
                                   obj.Config          datasets updated
                                         │
                       syncStepEnableStates ─► syncTabStrip ─► updateTitle
```

- `gatherConfig` starts from `obj.Config` (so `File` and `LoadWarnings` survive) and calls one `gather<Section>` per config section (the Project tab fills two: Project and Acquisition, which holds the Open Ephys reader options). A gather error goes to the status bar rather than a dialog.
- `applyConfig(cfg)` goes the other way. It sets `obj.Applying = true` under an `onCleanup` guard, so the callbacks fired while controls are filled return immediately. `syncStepEnableStates` does the same while it mirrors the Enable boxes, and the Run tab's mirror helper checks the flag too.
- **Unsaved marker.** `SavedConfigStruct` holds the last saved or opened state. `updateTitle` shows `* ` while `cfg.toStruct()` differs from it; `confirmDiscard` and `onGenerateScript` use the same comparison. `applyConfig(..., MarkSaved=true)` (used by open, new and preference restore) resets it.
- **Tab colours.** `syncTabStrip` runs `cfg.validate(CheckPaths=false)` and maps each issue to the tab that edits that field (behavior issues split between Project and Trials), then colours: off, ok, warn, error, busy or neutral. The utility tabs (Copy, Diagram, Run, Visualize, Review, Clean up) are neutral; Copy and Run turn busy while a copy or a run is under way.

Controls that are **not** config-bound: the probe folder, phy command, the Copy tab's settings, the Run tab's two switches and the Clean up tab's file kinds (preferences), the scheduled copy (its own settings file, [CopySchedule](API-CopySchedule)), channel exclusions and trial cuts (the dataset's manifest), and a few view-only controls.

## The active dataset

`SelectedDatasetIdx` (an index into `Project.Datasets`, 0 = none) is set **only** by `selectDataset(idx)`, which:

1. checks the matching item in the Dataset menu;
2. updates every tab's Dataset box (`DatasetPickers`, built by `datasetPicker(parent)` — seven tabs use one);
3. highlights the row in the Project table;
4. on a change, clears what belonged to the previous dataset (the loaded trial pairing, the artifact and spikes previews), flags the Visualize plot, and has the Review tab load the new dataset's sorted output (at once if it is open, else when it is next opened).

`currentDataset()` returns the active dataset; `tickedDatasetIndices()` and `selectedDatasetIndices()` return the ticked rows (the latter falling back to every dataset), which is what runs and plans use.

## Running

`runPipeline(Steps=, DryRun=)` guards against a second run, re-gathers and validates the config, builds an `EphysPipeline` over the app's project (`buildPipeline`, with `Refresh=false` and `LogFcn` → `runLog`), sets `ProgressFcn` → `onPipelineProgress`, flips `RunActive`, and runs **synchronously**. `drawnow limitrate` inside the progress handler and the log is what lets **Cancel** be clicked; `onCancelRun` calls `Pipe.cancel()`, and the next progress notification throws. An `onCleanup` restores the buttons and state whatever happens.

`onRunStep(step)` is `runPipeline(Steps=step)`, so a step tab's **Run this step** runs that step even when it is disabled.

The optional run diagram follows the same events: `runPipeline` calls `resetRunDiagram(steps, dryRun)`, `onPipelineProgress` calls `updateRunDiagram(evt)`, and `finishRunDiagram` closes it as done, cancelled or error. The model lives in `obj.RunDiagram` and is kept while the diagram is hidden; `refreshRunDiagram` sends it as the `Data` of `RunDiagramHTML` (page from `runDiagramHTML`).

## Diagram tab

`refreshFlowChart` redraws `FlowHTML` from `flowChartHTML()` whenever the working config changes while the tab is shown. Every box names the control(s) behind it (a property name, or `ks4.<parameter>` for a Kilosort4 field); a click sends them to `onFlowNavigate`, which resolves them with `flowNavControls`, shows the first control's tab, focuses it and highlights all of them until the next tab change (`clearFlowHighlight`). **Save as HTML** is `onSaveFlowChart`; **Open in browser** (`onOpenFlowChartInBrowser`) writes a temp file and opens it.

## Background Kilosort4 runs

`pipe.LaunchedRuns` has the same shape as `obj.KSRuns`, whichever sorting engine launched them (SpikeInterface + Kilosort4, or the native Kilosort4 engine; `Sorting.Engine`). After a run, `runPipeline` appends them and calls `startKSMonitor`, which starts a 3 s fixed-spacing timer (`BusyMode = "drop"`) running `pollKSRuns`:

- tails each run's `ks4_run.log` into the log area;
- reads `ks4_status.json`, logs `[done]` / `[error]`, rewrites that dataset's manifest and refreshes the table;
- updates the progress label and stops the timer once nothing is pending.

`stopKSMonitor` stops it. Runs launched from scripts are not watched; they are listed in `pipe.LaunchedRuns`.

## Other timers

Every timer uses `BusyMode = "drop"` and only reads what a process outside MATLAB reports, so none of them blocks the app.

| Timer | Started by | Period | Does |
| --- | --- | --- | --- |
| `CopyMonitorTimer` | `onCopyRun` → `startCopyMonitor` | 0.5 s | `pollCopyJob`: `copySessions(job)` reads what the detached `copy_engine.ps1` has reported, updates the progress panel and table; when the batch ends, `finishCopyRun` reports it and, if asked, opens the copied sessions as the project. `obj.CopyJob` is non-empty while it runs; `onCopyCancel` cancels it |
| `ResourceMonitorTimer` | the Run tab's **Monitor CPU, memory, disk and GPU** (`onResourceMonitorToggled` → `startResourceMonitor`) | 2 s | `pollResourceMonitor`: reads the `sample.json` that `resource_monitor.ps1` (idle priority, one `nvidia-smi` for the GPU) rewrites every 2 s and shows it (`showResourceSample`). Idle while another tab is showing; restarts the sampler after 15 s without a fresh sample |
| `CopyScheduleTimer` | `refreshCopySchedule`, while a scheduled copy is under way | 5 s | refreshes the Copy tab's schedule status. The scheduled copy itself is a Windows task ([CopySchedule](API-CopySchedule)) and needs no app |

## Help menu

`helpURL(page)` appends a wiki page name to `WikiURL`; `helpURL("tab")` maps the selected tab to its page (the Diagram and Run tabs to anchors of [Run-and-Flow-Tabs](Run-and-Flow-Tabs), Clean up to `Clean-Up-Tab`). `onHelp(page)` opens it in the browser, or shows the address when no browser opens.

**Report an issue** and **Request a feature** call `onReportIssue("bug" | "feature")`, a modal `uifigure` (it does not block code) that previews `issueReport(kind, ...)` — system info, the working config, the log tails and `LastError`, each optional — then copies it to the clipboard and opens `issueURL(kind, title, body)`, GitHub's new-issue form against `RepoURL` with the `bug` or `enhancement` label. Nothing is filed until the user submits the form; a report past about 8 kB is cut in the URL and stays whole on the clipboard.

**File > Open analysis app...** (`onOpenAnalysisApp`) opens `EphysAnalysisApp` on the project root, output root, name pattern and Open Ephys recording mode (with no project root, on its own last config). Without the `analysis/` folder on the path it only says so.

## Preferences

`loadPreferences` / `savePreferences` handle the preference group `EphysPreprocessingApp` (the `PrefGroup` constant) and nothing that belongs in a config:

| Key | Contents |
| --- | --- |
| `FigurePosition` | window geometry, clamped to the screen |
| `ProbeFolder`, `PhyCmd`, `ReviewFolder`, `ScriptFolder` | paths |
| `LastConfigFile`, `RecentConfigs` | reopened at launch; the **Open recent** list |
| `DatasetsColumnOrder` | Project table column order |
| `TrialsParamColumns`, `TrialsColumnOrder`, `TrialsLabelParams` | Trials table columns and plot labels |
| `VizOptions` | Visualize channels, window, filters, reference, detrend and trace spacing |
| `CopyOptions` | the Copy tab's subject, roots, pairing and copy options (not the dates). The scheduled copy is not a preference: it keeps its own settings file ([CopySchedule](API-CopySchedule)) |
| `ShowRunDiagram`, `MonitorResources` | the Run tab's **Show the run diagram** and **Monitor CPU, memory, disk and GPU** switches |
| `CleanupOptions` | the kinds of file the Clean up tab removes (raw recording, Kilosort4's filtered copy, sorting-input `.bin`) and **Show the files that remain** |

`savePreferences` is called on close and by several actions (opening or saving a config, scanning, generating a script), which is why tests must back the group up.

## Dialogs, and driving the app headlessly

Blocking dialogs are the one thing that breaks batch use:

- `uiconfirm`: `confirmDiscard` (unsaved changes), `onCreateSyntheticProject`, `onImportProbe`, `onGenerateScript`, `onOptimizeKS4ForProbe`, `onClose` (while a copy runs), `onCopyScheduleSave` (only for a schedule that runs while signed out, which then also waits for the password window), `onCleanupRun` (the list of files to delete);
- `uigetdir` / `uigetfile` / `uiputfile`: every **Browse...**, **Associate file...**, **Use folder...**, open/save config, generate script, the Diagram's **Save as HTML**.

The issue dialog (`onReportIssue`) is a separate modal figure and does not block; headless code calls `issueReport` and `issueURL` directly.

Two ways around them: keep the state clean (a saved config never prompts), and use the explicit-choice arguments where they exist — `onOptimizeKS4ForProbe("ask" | "generate" | "derive" | "cancel")`.

```matlab
app = EphysPreprocessingApp;
app.openConfigFile("D:\EPHYS\pipeline.json");
app.onScan();
app.selectDataset(2);
app.onTrialsLoad("recorded");
app.onTrialsApprove("approved");
app.runPipeline(Steps="spikes");
ctrl = app.SpkSourceDropDown;  ctrl.Value = "both";  ctrl.ValueChangedFcn(ctrl, []);
item = app.DatasetMenuItems(1);  item.MenuSelectedFcn(item, []);
```

See [Testing](Testing#testing-the-app-headlessly) for the preference backup pattern the suites use.

## Python from the app

`runProbeTool(varargin)` runs [`probe_tool.py`](Python-Drivers#probe_toolpy) with the Sorting tab's Python executable and conda environment, decodes the last line of output that parses as JSON, and raises `EphysPreprocessingApp:runProbeTool:NoSubcommand`, `:NoPython`, `:ScriptMissing` or `:Failed`. The [probe designer](API-ProbeDesignerApp) uses it.

`launchPhy(resultsDir, label)` starts phy with the **Phy command** preference (blank = `conda run -n phy phy`).

## Tests

[`test_EphysPreprocessingApp.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_EphysPreprocessingApp.m) and [`test_SyntheticDataset.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_SyntheticDataset.m) drive the app headlessly, and [`test_CopySessions.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_CopySessions.m) drives the Copy tab. `test_EphysPreprocessingApp` hard-codes the number of tabs (14) and dataset pickers (7), the Help menu's 11 items, one distinct wiki page per tab (`helpURL`) and the Diagram's six section headers, so adding a tab means updating it (and `helpURL`).

## Reference

Properties and methods grouped as they are declared in the class file.

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [pipeline/@EphysPreprocessingApp/EphysPreprocessingApp.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/EphysPreprocessingApp.m)

#### Properties, by group

UI handles are listed by name; their types are `matlab.ui.*` components. State properties carry a description.

**Figure and tab strip**

`Fig`, `Tabs`

| Property | Type / default | Description |
| --- | --- | --- |
| `TabHost` | `matlab.ui.container.Panel` | clips the tab group's own headers |
| `TabList` | `matlab.ui.container.Tab` | tabs in strip order |
| `TabButtons` | `matlab.ui.control.Button` | coloured status strip (one per tab) |
| `TabMarks` | `matlab.ui.container.Panel` | selected-tab underline (one per tab) |

**Menu bar**

`FileMenu`, `RecentMenu`, `RunMenu`

| Property | Type / default | Description |
| --- | --- | --- |
| `DatasetMenu` | `matlab.ui.container.Menu` | chooses the active dataset (selectDataset) |
| `DatasetTickedItems` | `matlab.ui.container.Menu` | top of the menu: the ticked datasets (UserData = dataset index) |
| `DatasetAllMenu` | `matlab.ui.container.Menu` | "All datasets" submenu |
| `DatasetMenuItems` | `matlab.ui.container.Menu` | its items, one per dataset (index = dataset index) |
| `HelpMenu` | `matlab.ui.container.Menu` | wiki pages (helpURL, onHelp) + the issue items (onReportIssue) |

**Global status bar**

`StatusBar`, `StatusHint`, `TabCopy`, `TabProject`, `TabTrials`, `TabProbe`, `TabArtifacts`, `TabSorting`, `TabSignals`, `TabSpikes`, `TabExport`, `TabRun`, `TabFlow`, `TabVisualize`, `TabReview`, `TabCleanup`

**Copy tab (settings are preferences; findCopySessions / copySessions)**

`CopySubjectField`, `CopyFromDatePicker`, `CopyToDatePicker`, `CopyFindButton`, `CopyEpsychRootField`, `CopyDestRootField`, `CopyVerifyDropDown`, `CopyIfExistsDropDown`, `CopyPreviewButton`, `CopyRunButton`, `CopyStitchButton`, `CopyUnstitchButton`, `CopySummaryLabel`, `CopyScanAfterCheckBox`, `CopyTable`, `CopyLogArea`, `CopyProgressFill`, `CopyProgressRest`, `CopyPercentLabel`, `CopyScheduleSaveButton`, `CopyScheduleRemoveButton`, `CopyScheduleRunNowButton`, `CopyScheduleLogButton`

| Property | Type / default | Description |
| --- | --- | --- |
| `CopyRecordingRootsField` | `matlab.ui.control.EditField` | one or more roots, separated by ";" |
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

**Project tab**

`ConfigNameField`, `ConfigDescField`, `RootPathField`, `BrowseRootButton`, `RecursiveCheckBox`, `ScanButton`, `RefreshMetaButton`, `LaunchPhyButton`, `SelectAllButton`, `SelectNoneButton`, `OutputRootField`, `BrowseOutputButton`, `NamePatternField`, `NameTokenGrid`, `NameTokenStatusLabel`, `NameTokenFilterGrid`, `DatasetsTable`, `ScanStatusLabel`, `BehEnableCheckBox`, `BehSearchDirsField`, `BehBrowseButton`, `BehMatchDropDown`, `BehMaxOffsetField`, `BehFindButton`, `BehStatusLabel`, `BehOverwriteCheckBox`, `BehWriteFileCheckBox`, `BehAssociateButton`, `BehClearButton`

| Property | Type / default | Description |
| --- | --- | --- |
| `OERecordingsDropDown` | `matlab.ui.control.DropDown` | Acquisition.OpenEphys.Recordings |
| `OERecordNodeField` | `matlab.ui.control.EditField` | Acquisition.OpenEphys.RecordNode ("" = automatic) |
| `OEStreamField` | `matlab.ui.control.EditField` | Acquisition.OpenEphys.Stream ("" = automatic) |
| `NameTokenChecks` | `matlab.ui.control.CheckBox` | one per pattern token: show as a table column |
| `NameTokenFilters` | `matlab.ui.control.DropDown` | one per pattern token: row filter (UserData = token name) |

**Trials tab**

`TrialsDatasetDropDown`, `TrialsLoadButton`, `TrialsPrefetchButton`, `TrialsResetButton`, `TrialsApproveButton`, `TrialsRevokeButton`, `TrialsWriteButton`, `TrialsEpsychToWorkspaceButton`, `TrialsBehaviorToWorkspaceButton`, `TrialsSummaryLabel`, `TrialsPairCheckBox`, `TrialsAutoApproveCheckBox`, `TrialsLineDropDown`, `TrialsLinesTable`, `TrialsCutIntervalsLabel`, `TrialsTable`, `TrialsAxes`

| Property | Type / default | Description |
| --- | --- | --- |
| `TrialsCutSpinners` |  | 2 x 2 matlab.ui.control.Spinner: rows trials / intervals, columns start / end |
| `TrialsEdgesMenu` | `matlab.ui.container.Menu` | plot context menu: trial onset / offset lines (checked = shown) |
| `TrialsGridMenu` | `matlab.ui.container.Menu` | plot context menu: grid lines (checked = shown) |
| `TrialsLabelsMenu` | `matlab.ui.container.Menu` | plot context menu: Trial labels submenu (rebuilt as it opens) |

**Visualize tab**

`VizDatasetDropDown`, `VizFileDropDown`, `VizChannelsField`, `VizStartField`, `VizDurField`, `VizHighpassField`, `VizLowpassField`, `VizOrderField`, `VizRefDropDown`, `VizDetrendCheckBox`, `VizSpacingField`, `VizModeDropDown`, `VizColormapDropDown`, `VizSortByProbeCheckBox`, `VizColorByShankCheckBox`, `VizPlotButton`, `VizArtButton`, `VizArtClearButton`, `VizArtStatusLabel`, `VizAxes`, `VizStatusLabel`, `VizHelpLabel`

**Artifacts tab**

`ArtDatasetDropDown`, `ArtEnableCheckBox`, `ArtMethodDropDown`, `ArtThresholdField`, `ArtRmsWindowField`, `ArtMergeGapField`, `ArtMinChannelsField`, `ArtPadField`, `ArtFilterCheckBox`, `ArtHighpassField`, `ArtApplySortingCheckBox`, `ArtApplySpikesCheckBox`, `ArtCacheCheckBox`, `ArtDetectButton`, `ArtSummaryLabel`, `ArtChannelTable`, `ArtStatusLabel`, `ArtManualLabel`, `ArtEditVizButton`, `ArtManualClearButton`, `ArtManualTable`

**Probe tab**

`ProbeFolderField`, `BrowseProbeFolderButton`, `ImportProbeButton`, `EditProbeJSONButton`, `DesignProbeButton`, `RefreshProbesButton`, `ProbeTable`, `ProbeInfoLabel`, `ProbeCheckLabel`, `ProbePreviewAxes`, `AssignSelectedButton`, `AssignAllButton`, `ProbeDatasetDropDown`, `ExcludeChannelsField`, `ShowChanNumbersCheckBox`, `ProbeDefaultField`, `ProbeUseSelectedButton`, `ProbeWriteDefaultCheckBox`

**Sorting tab**

`SortEnableCheckBox`, `SortSkipExistingCheckBox`, `SortEngineDropDown`, `PythonExeField`, `BrowsePythonButton`, `CondaEnvField`, `PhyCmdField`, `ExecModeDropDown`, `DryRunCheckBox`, `SIFilterCheckBox`, `SIFilterMinField`, `SIFilterMaxField`, `SICommonRefCheckBox`, `SIRefOperatorDropDown`, `SIDetectBadCheckBox`, `SIBadMethodDropDown`, `SIBadActionDropDown`, `KSOptimizeButton`, `KSResetButton`, `ExtraSettingsArea`, `KSDocsLink`, `SIDocsLink`, `SortDatasetDropDown`, `SortResultsLabel`, `SortUseFolderButton`, `SortUseAutoButton`, `SortPhyButton`, `RunStepSortingButton`, `KSProgressLabel`, `KSLogArea`

| Property | Type / default | Description |
| --- | --- | --- |
| `ParamControls` | `struct` = `struct()` | Kilosort4 parameter controls keyed by settings name (kilosortParamSpec). |

**Review tab**

`ReviewFolderField`, `BrowseReviewButton`, `ReviewDatasetDropDown`, `LoadReviewButton`, `OpenReviewFolderButton`, `ReviewPhyButton`, `ReviewSummaryLabel`, `ReviewUnitsTable`, `ReviewAllUnitsButton`, `ReviewShankAxes`, `ReviewWaveAxes`, `ReviewAmpAxes`, `ReviewRateAxes`

**Clean up tab (planLocalCleanup / runLocalCleanup; the kinds ticked are a preference)**

`CleanupScopeLabel`, `CleanupRawCheckBox`, `CleanupSorterCopyCheckBox`, `CleanupBinCheckBox`, `CleanupPreviewButton`, `CleanupRunButton`, `CleanupSummaryLabel`, `CleanupSearchField`, `CleanupSubjectDropDown`, `CleanupTable`, `CleanupShowKeptCheckBox`, `CleanupShownLabel`, `CleanupLogArea`

| Property | Type / default | Description |
| --- | --- | --- |
| `CleanupSelectButtons` | `matlab.ui.control.Button` | All / None / Only / Invert visible |

**Signals tab (config Signals; gather/applyConvertConfig)**

`SigEnableCheckBox`, `ConvOutputDirField`, `ConvBrowseOutputButton`, `ConvSuffixField`, `ConvMatVersionDropDown`, `ConvOverwriteCheckBox`, `ConvSeparateFilesCheckBox`, `ConvLFPCheckBox`, `ConvMUACheckBox`, `ConvSPIKECheckBox`, `ConvAUXCheckBox`, `ConvLFPFsField`, `ConvLFPHighpassCheckBox`, `ConvLFPHighpassField`, `ConvLFPLowpassCheckBox`, `ConvLFPLowpassField`, `ConvLFPNotchCheckBox`, `ConvLFPNotchField`, `ConvLFPNotchBWField`, `ConvMUAFsField`, `ConvMUAIntegrationField`, `ConvMUALoField`, `ConvMUAHiField`, `ConvSpikeOrigCheckBox`, `ConvSpikeFsField`, `ConvSpikeLoField`, `ConvSpikeHiField`, `ConvLabelFieldDropDown`, `ConvExcludeHandlingDropDown`, `ConvKeepChannelsField`, `ConvBadModeDropDown`, `ConvBadThresholdField`, `ConvBadListField`, `ConvRemapField`, `ConvResetButton`, `ConvTargetsTable`, `RunStepSignalsButton`, `ConvRefreshButton`

**Spikes tab**

`SpkEnableCheckBox`, `SpkSourceDropDown`, `SpkFilterCheckBox`, `SpkBandLoField`, `SpkBandHiField`, `SpkFilterOrderField`, `SpkPolarityDropDown`, `SpkThreshMethodDropDown`, `SpkThresholdField`, `SpkMaxAmpField`, `SpkAlignDropDown`, `SpkAlignWindowField`, `SpkMinPeriodField`, `SpkWaveformsCheckBox`, `SpkWinBeforeField`, `SpkWinAfterField`, `SpkWaveSourceDropDown`, `SpkEdgeDropDown`, `SpkChannelsDropDown`, `SpkChannelListField`, `SpkRejectArtifactsCheckBox`, `SpkChunkField`, `SpkEdgePadField`, `SpkGroupsField`, `SpkIncludeNoiseCheckBox`, `SpkTemplatesCheckBox`, `SpkOutputDirField`, `SpkBrowseOutputButton`, `SpkSuffixField`, `SpkOverwriteCheckBox`, `SpkMatVersionDropDown`, `SpkDatasetDropDown`, `SpkPreviewButton`, `SpkPreviewSecondsField`, `SpkPreviewLabel`, `SpkPreviewTable`, `RunStepSpikesButton`

**Export tab**

`ExpEnableCheckBox`, `ExpChronuxCheckBox`, `ExpFieldTripCheckBox`, `ExpEpochsCheckBox`, `ExpSignalsField`, `ExpUnitsCheckBox`, `ExpGroupsField`, `ExpDetectedCheckBox`, `ExpEventsCheckBox`, `ExpValidateCheckBox`, `ExpEpochSourceDropDown`, `ExpEpochLineField`, `ExpEpochPreField`, `ExpEpochPostField`, `ExpEpochOnsetRuleDropDown`, `ExpEpochIncompleteDropDown`, `ExpEpochNonFiniteDropDown`, `ExpEpochSpikeBaseDropDown`, `ExpEpochClassDropDown`, `ExpEpochsToWorkspaceButton`, `ExpOutputDirField`, `ExpBrowseOutputButton`, `ExpOverwriteCheckBox`, `ExpMatVersionDropDown`, `ExpTargetsTable`, `RunStepExportButton`, `ExpRefreshButton`

**Flow tab**

`FlowRefreshButton`, `FlowSaveButton`, `FlowOpenButton`, `FlowSummaryLabel`, `FlowHTML`

| Property | Type / default | Description |
| --- | --- | --- |
| `FlowHighlight` | `struct` = `struct('Control', {}, 'Saved', {})` | Controls a click in the Diagram marked, with the look to put back (onFlowNavigate / clearFlowHighlight). |

**Run tab**

`RunBehaviorCheckBox`, `RunArtifactsCheckBox`, `RunSortingCheckBox`, `RunSignalsCheckBox`, `RunSpikesCheckBox`, `RunExportCheckBox`, `RunParallelCheckBox`, `RunMaxWorkersField`, `RunSelectionLabel`, `RunValidateButton`, `RunPlanButton`, `RunButton`, `RunDryButton`, `RunCancelButton`, `RunIssuesTable`, `RunOverallText`, `RunStepBar`, `RunStepText`, `RunStepLabel`, `RunResultsTable`, `RunLogArea`, `RunKSLabel`, `RunDiagramPanel`, `RunMonitorNote`

| Property | Type / default | Description |
| --- | --- | --- |
| `RunKSAtOnceSpinner` | `matlab.ui.control.Spinner` | Sorting.MaxConcurrent |
| `RunKSDevicesField` | `matlab.ui.control.EditField` | Sorting.Devices ("cuda:0, cuda:1") |
| `RunKSQueueCheckBox` | `matlab.ui.control.CheckBox` | hand waiting runs to the monitor (a preference) |
| `RunOverallBar` | `matlab.ui.container.GridLayout` | see setRunBar |
| `RunKSStopRunsButton` | `matlab.ui.control.Button` | stop running Kilosort4 runs (onStopKSRuns) |
| `RunKSStopQueueButton` | `matlab.ui.control.Button` | drop the queued Kilosort4 runs (onStopKSQueue) |
| `RunDiagramCheckBox` | `matlab.ui.control.CheckBox` | Show the run diagram (a preference) |
| `RunSplitGrid` | `matlab.ui.container.GridLayout` | right side: progress / results / log \| diagram |
| `RunDiagramHTML` | `matlab.ui.control.HTML` | runDiagramHTML; Data from refreshRunDiagram |
| `RunLeftGrid` | `matlab.ui.container.GridLayout` | the tab's grid: Steps panel over Resource use |
| `RunMonitorCheckBox` | `matlab.ui.control.CheckBox` | Monitor CPU, memory, disk and GPU (a preference) |
| `RunMonitorPanel` | `matlab.ui.container.Panel` | Resource use, under the Steps panel |
| `RunMonitorBars` | `matlab.ui.container.GridLayout` | CPU, memory, disk, GPU (see setRunBar) |
| `RunMonitorTexts` | `matlab.ui.control.Label` | ... their figures |

**Project and the active dataset**

| Property | Type / default | Description |
| --- | --- | --- |
| `Project` | `EphysProject` = `EphysProject.empty` |  |
| `SelectedDatasetIdx` | `(1,1) double` = `0` | The active dataset (index into Project.Datasets, 0 = none): what the single-dataset controls on every tab work on. |
| `DatasetPickers` | `matlab.ui.control.DropDown` | every tab's Dataset box (datasetPicker) |
| `HiddenSelectedKeys` | `(1,:) string` = `string.empty(1,0)` | ticked dataset keys hidden by the token filters |
| `DatasetsColumnOrder` | `(1,:) string` = `string.empty(1,0)` | datasets-table variables in display order (a preference) |

**Config model**

| Property | Type / default | Description |
| --- | --- | --- |
| `Config` | `EphysPipelineConfig` = `EphysPipelineConfig()` | working copy |
| `SavedConfigStruct` | `struct` = `struct()` | last saved / opened state |
| `Applying` | `(1,1) logical` = `false` | true while applyConfig pushes values (suppresses onConfigChanged) |
| `RecentConfigs` | `(1,:) string` = `string.empty(1,0)` |  |
| `ScriptFolder` | `(1,1) string` = `""` |  |

**Run state**

| Property | Type / default | Description |
| --- | --- | --- |
| `Pipe` | = `[]` | the EphysPipeline being run (for Cancel) |
| `RunActive` | `(1,1) logical` = `false` |  |
| `RunDiagram` | `struct` = `struct('phase', "idle")` | The Run tab diagram's model: phase, times, results so far, one entry per step (resetRunDiagram / updateRunDiagram / finishRunDiagram). |
| `ResourceMonitor` | `struct` = `struct('dir', "", 'started', NaT, 'interval', 2)` | The resource sampler (resource_monitor.ps1) being shown: its folder ("" = none), launch time and interval, and the timer reading it. |
| `ResourceMonitorTimer` | = `[]` |  |
| `ProbePaths` | `(1,:) string` = `string.empty(1,0)` | Probe tab selection state. |
| `SelectedProbeRow` | `(1,1) double` = `0` |  |
| `KSRuns` | `struct` = `EphysPipeline.emptyRuns()` | Background Kilosort4 runs awaiting completion + the polling timer. |
| `KSQueue` | `struct` = `struct('Name', {}, 'dataset', {}, 'prepared', {})` | Runs whose files are written, waiting for the monitor to start them when a slot frees (queueKSRun): the dataset and the prepared result. |
| `KSMonitorTimer` | = `[]` |  |

**Visualize interaction state (display-only, in-memory)**

| Property | Type / default | Description |
| --- | --- | --- |
| `Viewer` | = `[]` |  |
| `VizDetectedIntervals` | = `zeros(0, 2)` |  |
| `VizTimeOffset` | `(1,1) double` = `0` |  |
| `VizDatasetIndex` | `(1,1) double` = `0` | dataset the plot shows (may differ from the active one) |
| `VizChannels` | `(1,:) double` = `double.empty(1,0)` |  |
| `VizMemoryBudget` | `(1,1) double` = `0` |  |
| `VizArtMode` | `(1,1) logical` = `false` |  |
| `VizArtDrag` | = `struct('active', false)` |  |
| `VizArtPatches` | = `gobjects(0,1)` |  |
| `VizArtPreview` | = `gobjects(0,1)` |  |

**Trials tab state (in memory; the pairing is saved via Approve)**

| Property | Type / default | Description |
| --- | --- | --- |
| `TrialsEvents` | = `[]` | EphysDataset.digitalEvents(Relabel=false) of the loaded dataset (native-keyed; see namedTrialsEvents) |
| `TrialsEventsIdx` | `(1,1) double` = `0` | dataset index TrialsEvents belongs to |
| `TrialsPairing` | = `[]` | EphysDataset.pairTrials result shown |
| `TrialsSession` | = `[]` | EphysDataset.readBehavior trials of the loaded dataset |
| `TrialsParamColumns` | `(1,:) string` = `string.empty(1,0)` | Epsych2 parameters shown as Trials-table columns (a preference) |
| `TrialsLabelParams` | `(1,:) string` = `string.empty(1,0)` | Epsych2 parameters shown as trial labels in the Trials plot (a preference) |
| `TrialsColumnOrder` | `(1,:) string` = `string.empty(1,0)` | Trials-table variables in display order (a preference) |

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
| `CopyCancelRequested` | `(1,1) logical` = `false` | Cancel copy was pressed; the engine stops between files |
| `CopyStarted` | = `[]` | tic when the running batch was launched (rate and time left) |
| `CopyRateHistory` | `(:,2) double` = `zeros(0, 2)` | [seconds, bytes] over the last few seconds |
| `CopyLiveRow` | `(1,1) double` = `0` | CopySessions row the engine is inside (0: none) |
| `CopyLiveFrac` | `(1,1) double` = `0` | how far through that row it is |
| `CopyLivePos` | `(1,1) double` = `0` | its place in the batch: later rows are still waiting |
| `CopyLivePhase` | `(1,1) string` = `""` | "copying" \| "verifying" \| "stitching" \| "done" |
| `CopyScheduler` | `CopySchedule` = `CopySchedule()` | this user's scheduled copy (a test points it elsewhere) |
| `CopyScheduleTimer` | = `[]` | refreshes its state while a scheduled run is under way |

**Review (Kilosort4 output) state**

| Property | Type / default | Description |
| --- | --- | --- |
| `ReviewData` | = `struct([])` |  |
| `ReviewSelectedUnit` | `(1,1) double` = `0` |  |
| `ReviewDatasetIdx` | `(1,1) double` = `0` | dataset the tab last showed (-1 = reload; syncReviewDataset) |

**Clean up tab state (in memory)**

| Property | Type / default | Description |
| --- | --- | --- |
| `CleanupPlan` | = `[]` | planLocalCleanup table + Subject, Include ([] = no preview) |
| `CleanupPlanKeys` | `(1,:) string` = `string.empty(1, 0)` | dataset keys it was made for |
| `CleanupRowMap` | `(:,1) double` = `zeros(0, 1)` | CleanupPlan row of each CleanupTable.Data row |

**The last run error (Help &gt; Report an issue sends it; issueReport)**

| Property | Type / default | Description |
| --- | --- | --- |
| `LastError` | `MException` = `MException.empty(0, 1)` | what a run stopped on ([] when none) |
| `LastErrorTime` | `(1,1) datetime` = `NaT` | when it was caught |

**Constants**

| Property | Type / default | Description |
| --- | --- | --- |
| `PrefGroup` | = `'EphysPreprocessingApp'` |  |
| `RepoURL` | = `"https://github.com/dstolz/ephys_analysis"` | the repository the issue items file against |
| `WikiURL` | = `"https://github.com/dstolz/ephys_analysis/wiki"` | the Help menu's pages |

#### Methods, by group

Every method is public unless marked. The constructor is defined in the class file; every other method in its own file under `@EphysPreprocessingApp/`.

**Constructor**

| Method | Description |
| --- | --- |
| `obj = EphysPreprocessingApp()` | Construct, build the UI, restore preferences and the last config. |

**UI construction**

| Method | Description |
| --- | --- |
| [`buildUI(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildUI.m) | Create the figure, menus, tabs (workflow order) and the status bar. |
| [`buildMenus(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildMenus.m) | File / Dataset / Run / Help menus. |
| [`buildCopyTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildCopyTab.m) | Copy tab: find one subject's sessions on the source, pair each |
| [`buildProjectTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildProjectTab.m) | Config name, project root / output root, name pattern, |
| [`buildTrialsTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildTrialsTab.m) | Review the pairing of Epsych2 trials with the trial digital line. |
| [`buildProbeTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildProbeTab.m) | Pick a probe .json, channel-count check, assign to datasets, |
| [`buildArtifactsTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildArtifactsTab.m) | Artifacts step: automatic detection settings + preview, |
| [`buildSortingTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildSortingTab.m) | Sorting step: Kilosort4, through SpikeInterface or natively. |
| [`buildSignalsTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildSignalsTab.m) | Signals step: derived LFP / MUA / SPIKE / AUX -&gt; .mat (toMat). |
| [`buildSpikesTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildSpikesTab.m) | Spikes step: threshold detection and/or sorted units -&gt; .mat. |
| [`buildExportTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildExportTab.m) | Export step: files for external analysis toolboxes, and |
| [`buildRunTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildRunTab.m) | Run the whole pipeline: step checklist (with how many |
| [`buildFlowTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildFlowTab.m) | Flow tab: a flow chart of the processing the working config does. |
| [`buildVisualizeTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildVisualizeTab.m) | Controls + axes for fast, display-only time-domain plots. |
| [`buildReviewTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildReviewTab.m) | Summary stats + plots for a Kilosort4 results folder. |
| [`buildCleanupTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildCleanupTab.m) | Clean up tab: free local disk space once datasets are preprocessed. |

**Config model**

| Method | Description |
| --- | --- |
| [`cfg = gatherConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/gatherConfig.m) | The current state of every tab as an EphysPipelineConfig. |
| [`applyConfig(obj, cfg, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyConfig.m) | Push a config into every tab and make it the working config. |
| [`onConfigChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onConfigChanged.m) | A control changed: re-gather the config, push it to the |
| [`updateTitle(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/updateTitle.m) | Figure title: app name, config name, file and the unsaved marker. |
| [`syncStepEnableStates(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/syncStepEnableStates.m) | The tab strip colours (syncTabStrip), the Run-tab |
| [`syncTabStrip(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/syncTabStrip.m) | Colour each tab button by its status and underline the selected tab. |
| [`selectTab(obj, tab)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/selectTab.m) | Switch to TAB from the tab strip or from code. |
| [`P = gatherProjectSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/gatherProjectSection.m) | Project section from the Project tab. |
| [`applyProjectSection(obj, P)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyProjectSection.m) | Project section -&gt; Project tab (root, recursive, |
| [`A = gatherAcquisitionSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/gatherAcquisitionSection.m) | Acquisition section (reader options) from the Project tab. |
| [`applyAcquisitionSection(obj, A)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyAcquisitionSection.m) | Acquisition section (reader options) -&gt; Project tab. |
| [`onAcquisitionChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onAcquisitionChanged.m) | An Open Ephys reader option changed: update the config |
| [`applySelectionToTable(obj, P)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applySelectionToTable.m) | Tick the dataset rows named in a Project section. |
| [`S = gatherProbeSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/gatherProbeSection.m) | Probe section from the Probe tab. |
| [`applyProbeSection(obj, S)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyProbeSection.m) | Probe section -&gt; Probe tab. |
| [`B = gatherBehaviorSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/gatherBehaviorSection.m) | Behavior section from the Project tab's panel. |
| [`applyBehaviorSection(obj, B)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyBehaviorSection.m) | Behavior section -&gt; Project tab's panel. |
| [`A = gatherArtifactsSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/gatherArtifactsSection.m) | Artifacts section from the Artifacts tab. |
| [`applyArtifactsSection(obj, A)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyArtifactsSection.m) | Artifacts section -&gt; Artifacts tab. |
| [`[S, errMsg] = gatherSortingSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/gatherSortingSection.m) | The Kilosort tab as a config Sorting section. |
| [`applySortingSection(obj, S)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applySortingSection.m) | Push a config Sorting section into the Kilosort tab. |
| [`cfg = gatherConvertConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/gatherConvertConfig.m) | The Signals tab as the config's Signals section. |
| [`applyConvertConfig(obj, cfg)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyConvertConfig.m) | Push a config Signals section into the Signals tab. |
| [`K = gatherSpikesSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/gatherSpikesSection.m) | Spikes section from the Spikes tab. |
| [`applySpikesSection(obj, K)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applySpikesSection.m) | Spikes section -&gt; Spikes tab. |
| [`P = gatherParallelSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/gatherParallelSection.m) | Parallel section from the Run tab's controls. |
| [`applyParallelSection(obj, P)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyParallelSection.m) | Parallel section -&gt; Run tab controls. |
| [`E = gatherExportSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/gatherExportSection.m) | Export section from the Export tab. |
| [`applyExportSection(obj, E)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyExportSection.m) | Export section -&gt; Export tab. |
| [`onNewConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onNewConfig.m) | Start from a default config (asks to save unsaved changes). |
| [`onOpenConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onOpenConfig.m) | Pick a config JSON and open it. |
| [`ok = openConfigFile(obj, file)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/openConfigFile.m) | Load a config JSON into the app (no save prompt). |
| [`ok = onSaveConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onSaveConfig.m) | Save the working config to its file (Save As when it has none). |
| [`ok = onSaveConfigAs(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onSaveConfigAs.m) | Pick a file and save the working config there. |
| [`onExportConfigCopy(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onExportConfigCopy.m) | Write a copy of the working config without changing its file. |
| [`onGenerateScript(obj, kind)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onGenerateScript.m) | Write a compact or standalone script for the working config. |
| [`onCreateSyntheticProject(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCreateSyntheticProject.m) | File &gt; Create synthetic test project... |
| [`onOpenAnalysisApp(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onOpenAnalysisApp.m) | Open the analysis app (EphysAnalysisApp) on this project's outputs. |
| [`S = createSyntheticProject(obj, root, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/createSyntheticProject.m) | Write a synthetic test project and open it in the app. |
| [`ok = confirmDiscard(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/confirmDiscard.m) | Ask Save / Discard / Cancel when the config has unsaved changes. |
| [`addRecentConfig(obj, file)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/addRecentConfig.m) | Put FILE at the top of the recent list and rebuild the menu. |
| [`refreshRecentMenu(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshRecentMenu.m) | Rebuild File &gt; Open recent from RecentConfigs. |
| [`p = defaultConfigFolder(~)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/defaultConfigFolder.m) | Repository folder for pipeline configs: pipeline/pipeline_configs. |

**Running**

| Method | Description |
| --- | --- |
| [`pipe = buildPipeline(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildPipeline.m) | An EphysPipeline over the scanned project with the working config. |
| [`runPipeline(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/runPipeline.m) | Run the pipeline (all enabled steps, or Steps=...) on the Run tab. |
| [`onPipelineProgress(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onPipelineProgress.m) | Update the Run-tab bars and the run diagram from an EphysPipeline event. |
| [`onRunStep(obj, step)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onRunStep.m) | Run one step (even if it is disabled in the config). |
| [`onCancelRun(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCancelRun.m) | Ask the running pipeline to stop at the next boundary. |
| [`onParallelControlsChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onParallelControlsChanged.m) | A Run-tab parallel control changed: the worker |
| [`onValidate(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onValidate.m) | Validate the working config and show the issues on the Run tab. |
| [`showIssues(obj, issues)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/showIssues.m) | Fill the Run-tab issues table. |
| [`onPlan(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onPlan.m) | Show what a run would do (writes nothing) on the Run tab. |
| [`refreshStepPlan(obj, step)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshStepPlan.m) | Fill a step tab's targets table from the pipeline plan. |
| [`runLog(obj, fmt, varargin)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/runLog.m) | Append a timestamped line to the Run-tab log. |
| [`setRunBar(~, bar, frac)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/setRunBar.m) | Show FRAC (0..1) on a Run-tab progress bar (two weighted columns). |
| [`onRunDiagramToggled(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onRunDiagramToggled.m) | Show or hide the Run tab's diagram of the run. |
| [`resetRunDiagram(obj, steps, dryRun)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/resetRunDiagram.m) | Start the Run tab's diagram afresh. |
| [`updateRunDiagram(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/updateRunDiagram.m) | Move the Run tab's diagram on with one EphysPipeline event. |
| [`finishRunDiagram(obj, R, outcome, note)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/finishRunDiagram.m) | Close the Run tab's diagram when a run ends. |
| [`refreshRunDiagram(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshRunDiagram.m) | Send the run diagram's model to its page while it is shown. |
| [`html = runDiagramHTML(~)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/runDiagramHTML.m) | The page behind the Run tab's diagram of the run. |
| [`onResourceMonitorToggled(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onResourceMonitorToggled.m) | Start or stop watching CPU, memory, disk and GPU use. |
| [`startResourceMonitor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/startResourceMonitor.m) | Launch the resource sampler and the timer that shows it. |
| [`stopResourceMonitor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/stopResourceMonitor.m) | Stop the resource timer and tell the sampler to exit. |
| [`pollResourceMonitor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/pollResourceMonitor.m) | Timer callback: show the sampler's latest sample. |
| [`showResourceSample(obj, S)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/showResourceSample.m) | Show one resource_monitor.ps1 sample in the Resource use panel. |

**Copy tab**

| Method | Description |
| --- | --- |
| [`onCopyFind(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCopyFind.m) | List and pair the subject's source sessions for the chosen days (findCopySessions). |
| [`onCopyRun(obj, dryRun)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCopyRun.m) | Preview (DRYRUN true) or copy the ticked Copy-tab sessions (copySessions). |
| [`onCopyCancel(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCopyCancel.m) | Ask the running copy engine to stop. |
| [`startCopyMonitor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/startCopyMonitor.m) | Start (or leave running) the timer that follows the copy engine. |
| [`stopCopyMonitor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/stopCopyMonitor.m) | Stop and delete the copy-polling timer if present. |
| [`pollCopyJob(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/pollCopyJob.m) | Timer callback: advance the background copy and show where it is. |
| [`setCopyRunning(obj, running)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/setCopyRunning.m) | Put the Copy tab into (or out of) "a copy is in flight" mode. |
| [`applyCopyResult(obj, sel, R)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyCopyResult.m) | Write a copySessions result back into the Copy tab's rows. |
| [`finishCopyRun(obj, R)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/finishCopyRun.m) | Report a finished copy batch and, if asked, open what it copied. |
| [`showCopyProgress(obj, frac, msg, info)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/showCopyProgress.m) | Draw where the background copy has got to. |
| [`s = copySummaryText(~, title, R)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/copySummaryText.m) | One line counting how a copySessions result came out. |
| [`refreshCopyTable(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshCopyTable.m) | Show CopySessions with the Copy ticks, the last copy results and row colours. |
| [`onCopyTableEdited(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCopyTableEdited.m) | A Copy tick changed in the source sessions table. |
| [`onCopyStitch(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCopyStitch.m) | Merge the selected source rows into one recording with stitched ePsych files (stitchCopySessions). |
| [`onCopyUnstitch(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCopyUnstitch.m) | Put the selected stitched source rows back as findCopySessions found them. |
| [`onBrowseCopyFolder(obj, field)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onBrowseCopyFolder.m) | Pick a folder for one of the Copy tab's root fields. |
| [`roots = copyRecordingRoots(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/copyRecordingRoots.m) | The Copy tab's recording roots, as a row of strings. |
| [`copyLog(obj, msg)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/copyLog.m) | Append a timestamped line to the Copy-tab log. |
| [`refreshCopySchedule(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshCopySchedule.m) | Show the scheduled copy's state on the Copy tab. |
| [`onCopyScheduleSave(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCopyScheduleSave.m) | Save the scheduled copy and create its Windows task (CopySchedule.save). |
| [`onCopyScheduleRemove(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCopyScheduleRemove.m) | Delete the scheduled copy's Windows task (CopySchedule.remove). |
| [`onCopyScheduleRunNow(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCopyScheduleRunNow.m) | Start a scheduled run now, in the background (CopySchedule.startNow). |
| [`onCopyScheduleLog(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCopyScheduleLog.m) | Open the scheduled copy's log in the system's text editor. |

**Project tab**

| Method | Description |
| --- | --- |
| [`onScan(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onScan.m) | Build an EphysProject from the parent dir, gather metadata. |
| [`refreshDatasetsTable(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshDatasetsTable.m) | Rebuild the datasets table from project metadata. |
| [`onNameTokensChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onNameTokensChanged.m) | Name pattern or a token-column tick changed. |
| [`setNameTokenChecks(obj, tokenNames, shown)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/setNameTokenChecks.m) | One "show as column" checkbox per name-pattern token. |
| [`syncTokenFilters(obj, tokenNames, values)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/syncTokenFilters.m) | One filter dropdown per name-pattern token. |
| [`idx = tickedDatasetIndices(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/tickedDatasetIndices.m) | Indices into obj.Project.Datasets that are ticked: |
| [`onDatasetCellSelection(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onDatasetCellSelection.m) | Clicking a Project-table row makes its dataset the active one. |
| [`onRefreshMetadata(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onRefreshMetadata.m) | Force re-parse of headers for all datasets, then refresh. |
| [`onSelectDatasets(obj, mode)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onSelectDatasets.m) | Tick all / no dataset rows (none = run everything). |
| [`onBrowseRoot(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onBrowseRoot.m) | Prompt for the parent directory to scan. |
| [`onBrowseOutput(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onBrowseOutput.m) | Prompt for the output root for .bin / Kilosort4 results. |
| [`onBrowseBehaviorDir(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onBrowseBehaviorDir.m) | Add a folder to the Epsych2 session search list. |
| [`onAssociateBehavior(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onAssociateBehavior.m) | Pick an Epsych2 session file for the active dataset. |
| [`onClearBehavior(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onClearBehavior.m) | Remove the active dataset's Epsych2 association. |
| [`updatePhyButtonState(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/updatePhyButtonState.m) | Enable "Open in phy" only when the active dataset has Kilosort4 |
| [`idx = selectedDatasetIndices(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/selectedDatasetIndices.m) | Indices into obj.Project.Datasets ticked in the table's "Select" |
| [`applyConfigToProject(obj, P)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyConfigToProject.m) | Push the working config's shared settings onto a project. |
| [`applyArtifactConfigToProject(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyArtifactConfigToProject.m) | Push the Artifacts section onto every dataset. |

**The active dataset (Dataset menu, every tab's Dataset box, Project-table row)**

| Method | Description |
| --- | --- |
| [`selectDataset(obj, idx, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/selectDataset.m) | Make dataset IDX (into Project.Datasets) the active dataset. |
| [`d = currentDataset(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/currentDataset.m) | The active dataset (see selectDataset), [] when none. |
| [`populateDatasetPickers(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/populateDatasetPickers.m) | Fill the Dataset menu and every tab's Dataset box from the scanned project. |
| [`refreshDatasetMenu(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshDatasetMenu.m) | List the ticked datasets at the top of the Dataset menu. |
| [`refreshDatasetPickers(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshDatasetPickers.m) | List the Project tab's selected datasets in every tab's Dataset box. |
| [`dd = datasetPicker(obj, parent)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/datasetPicker.m) | A tab's Dataset dropdown, bound to the active dataset. |
| [`highlightDatasetRow(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/highlightDatasetRow.m) | Mark the active dataset's row in the Project table. |

**Trials tab**

| Method | Description |
| --- | --- |
| [`onTrialsLoad(obj, mode)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onTrialsLoad.m) | Read the digital lines of the active dataset and pair its trials. |
| [`onTrialsPrefetch(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onTrialsPrefetch.m) | Read and cache the digital lines of every ticked dataset. |
| [`repairTrials(obj, cuts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/repairTrials.m) | Pair the Trials-tab dataset from the in-memory events and show it. |
| [`refreshTrialsView(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshTrialsView.m) | Summary, trials table, cut spinners and lines plot from TrialsPairing. |
| [`refreshTrialsTable(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshTrialsTable.m) | The Trials table from TrialsPairing and the loaded session. |
| [`refreshTrialsPlot(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshTrialsPlot.m) | The Trials tab's plot of the digital lines from TrialsPairing. |
| [`order = trialsColumnOrder(obj, shown)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/trialsColumnOrder.m) | The Trials-table column order to remember. |
| [`onTrialsTableMenu(obj, menu, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onTrialsTableMenu.m) | Build the Trials table's context menu as it opens. |
| [`onTrialsPlotMenu(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onTrialsPlotMenu.m) | Rebuild the Trials plot's "Trial labels" list as its context menu opens. |
| [`clearTrialsView(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/clearTrialsView.m) | Forget the loaded events / session / pairing (dataset changed or rescanned). |
| [`fillTrialsLines(obj, S)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/fillTrialsLines.m) | One row per digital line of the loaded events: Native \| |
| [`E = namedTrialsEvents(obj, S)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/namedTrialsEvents.m) | The loaded (native-keyed) events named by the Signals |
| [`onTrialsLinesEdited(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onTrialsLinesEdited.m) | A Name or Inverted cell of the Trials lines table changed. |
| [`setTrialsLineItems(obj, names, trialLine)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/setTrialsLineItems.m) | Trial-line dropdown: the given line names plus TRIALLINE (selected). |
| [`syncTrialsButtons(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/syncTrialsButtons.m) | Enable the pairing actions only when a pairing is shown. |
| [`syncTrialsCuts(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/syncTrialsCuts.m) | Cut spinners (limits, values, enable) and their labels from TrialsPairing. |
| [`onTrialsCutsChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onTrialsCutsChanged.m) | A cut spinner changed: re-pair with the cuts shown. |
| [`onTrialsApprove(obj, status)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onTrialsApprove.m) | Save the shown pairing in the manifest as approved / unreviewed. |
| [`onTrialsWriteBehavior(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onTrialsWriteBehavior.m) | Write &lt;name&gt;_behavior.mat with the shown pairing. |
| [`onTrialsToWorkspace(obj, source)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onTrialsToWorkspace.m) | Put the active dataset's behavior data in the base workspace. |
| [`onTrialsSettingsChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onTrialsSettingsChanged.m) | A pairing setting changed: update the config, re-pair. |

**Artifacts tab**

| Method | Description |
| --- | --- |
| [`onDetectArtifacts(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onDetectArtifacts.m) | Run the artifact detector over a dataset and show the summary. |
| [`onArtifactControlsChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onArtifactControlsChanged.m) | Sync enable states, then the config. |
| [`refreshManualArtifactsTable(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshManualArtifactsTable.m) | List the active dataset's manual periods. |
| [`onClearManualArtifacts(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onClearManualArtifacts.m) | Remove the active dataset's manual periods (manifest too). |

**Visualize tab**

| Method | Description |
| --- | --- |
| [`onPlotVisualization(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onPlotVisualization.m) | Stream the selected data, preprocess it, and cache it. |
| [`onVizButtonDown(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onVizButtonDown.m) | Begin a drag gesture on the Visualize axes. |
| [`onVizButtonUp(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onVizButtonUp.m) | End an in-progress drag gesture (artifact marking or pan). |
| [`drawVizArtifacts(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/drawVizArtifacts.m) | Redraw the artifact regions on the Visualize axes. |
| [`applyVizChannelOrder(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyVizChannelOrder.m) | Apply or clear the Viewer's channel display order per |
| [`applyVizChannelColor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyVizChannelColor.m) | Apply or clear the Viewer's "color by shank" trace |
| [`onVizModeChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onVizModeChanged.m) | Switch traces &lt;-&gt; heatmap without re-reading/re-filtering. |
| [`onVizColormapChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onVizColormapChanged.m) | Re-render so a new heatmap colormap takes effect immediately. |
| [`tf = vizActive(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/vizActive.m) | True when there is a cached viewer and the Visualize tab is showing. |
| [`tf = cursorOverAxes(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/cursorOverAxes.m) | True when the pointer is inside the Visualize axes (pixel coords). |
| [`d = currentVizDataset(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/currentVizDataset.m) | Dataset handle backing the currently cached Visualize data ([] none). |
| [`onVizArtToggle(obj, val)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onVizArtToggle.m) | Enter/leave artifact-marking mode (drives the left-drag gesture). |
| [`onVizArtClear(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onVizArtClear.m) | Remove all manual artifact periods for the current dataset. |
| [`onVizArtMotion(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onVizArtMotion.m) | Stretch the rubber-band region while an artifact drag is active. |
| [`finishVizArtDrag(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/finishVizArtDrag.m) | End an artifact gesture: a drag defines a period, a click deletes one. |
| [`updateVizArtStatus(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/updateVizArtStatus.m) | Refresh the artifact-count label under the Visualize controls, |
| [`populateVizFiles(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/populateVizFiles.m) | Fill the Visualize file dropdown for the chosen dataset. |
| [`syncVizDataset(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/syncVizDataset.m) | Flag a Visualize plot of a dataset other than the active one. |

**Probe tab**

| Method | Description |
| --- | --- |
| [`refreshProbeList(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshProbeList.m) | Populate the probe table from the probe folder. |
| [`onProbeSelected(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onProbeSelected.m) | Show probe metadata and run the simple channel-count check. |
| [`onImportProbe(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onImportProbe.m) | Copy an external probe .json into the probe folder. |
| [`onDesignProbe(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onDesignProbe.m) | Open the probeinterface-backed probe designer. |
| [`result = runProbeTool(obj, varargin)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/runProbeTool.m) | Invoke probe_tool.py (probeinterface front-door) via system(). |
| [`onAssignProbe(obj, scope)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onAssignProbe.m) | Assign the selected probe .json to one or all datasets. |
| [`onApplyExclude(obj, scope)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onApplyExclude.m) | Set per-recording channel exclusions from the Probe tab field. |
| [`onBrowseProbeFolder(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onBrowseProbeFolder.m) | Prompt for the folder that holds probe .json files. |
| [`pf = selectedProbeFile(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/selectedProbeFile.m) | Full path of the probe in the currently selected ProbeTable row |
| [`onProbeRowSelected(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onProbeRowSelected.m) | ProbeTable row click -&gt; update the active probe and its info/plot. |
| [`onEditProbeJSON(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onEditProbeJSON.m) | Open the selected probe .json in the MATLAB editor (or system default). |
| [`syncExcludeField(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/syncExcludeField.m) | Mirror the active dataset's ExcludeChannels into the edit field. |
| [`selectProbeRow(obj, row)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/selectProbeRow.m) | Programmatically focus a ProbeTable row (highlight + info panel). |
| [`onProbeNotesEdited(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onProbeNotesEdited.m) | Persist an edited Notes cell back into the probe .json file. |
| [`saveProbeNotes(obj, pf, notes)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/saveProbeNotes.m) | Write the optional "notes" field into a probe .json with a minimal |
| [`p = defaultProbeFolder(~)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/defaultProbeFolder.m) | Repository probe folder: pipeline/probes (next to this @-folder). |
| [`onUseSelectedProbeAsDefault(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onUseSelectedProbeAsDefault.m) | Copy the selected probe file into the config's default. |

**Sorting tab**

| Method | Description |
| --- | --- |
| [`onBrowsePython(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onBrowsePython.m) | Prompt for the python/conda executable. |
| [`cfg = gatherSIConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/gatherSIConfig.m) | Build an EphysDataset SIConfig struct from the Kilosort-tab |
| [`applySIConfig(obj, cfg)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applySIConfig.m) | Push an SIConfig struct into the preprocessing controls. |
| [`setDropIfMember(~, dd, value)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/setDropIfMember.m) | Set a dropdown's Value only if VALUE is one of its ItemsData (or Items |
| [`syncSIEnableStates(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/syncSIEnableStates.m) | Enable the filter-band + reference-operator + bad-channel controls |
| [`onSIControlsChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onSIControlsChanged.m) | Sync enable states, then the config. |
| [`onOptimizeKS4ForProbe(obj, ifMissing)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onOptimizeKS4ForProbe.m) | Load the Kilosort4 parameters saved for a probe. |
| [`onResetKS4Params(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onResetKS4Params.m) | Put every Kilosort4 parameter back to its default. |
| [`p = defaultPythonExe(~)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/defaultPythonExe.m) | Best-guess python for the SpikeInterface + Kilosort4 pipeline: the |
| [`onUseSortingFolder(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onUseSortingFolder.m) | Pin a Kilosort4 / phy results folder to the active dataset. |
| [`onUseAutoSorting(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onUseAutoSorting.m) | Back to the auto-discovered run under the output folder. |
| [`refreshSortingLabel(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshSortingLabel.m) | Describe the active dataset's sorted-output association. |
| [`onLaunchPhy(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onLaunchPhy.m) | Open phy's template-gui on the active dataset's KS4 results. |
| [`launchPhy(obj, resultsDir, label)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/launchPhy.m) | Run `phy template-gui params.py` detached in RESULTSDIR. |
| [`startKSMonitor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/startKSMonitor.m) | Start (or leave running) the timer that polls background KS4 runs. |
| [`stopKSMonitor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/stopKSMonitor.m) | Stop and delete the polling timer if present. |
| [`pollKSRuns(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/pollKSRuns.m) | Timer callback: stream each background Kilosort4 run's log, |
| [`queueKSRun(obj, d, res)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/queueKSRun.m) | The pipeline's QueueFcn: hold a prepared Kilosort4 run for the monitor. |
| [`onStopKSQueue(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onStopKSQueue.m) | Drop the queued Kilosort4 runs that have not started. |
| [`onStopKSRuns(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onStopKSRuns.m) | Ask which running Kilosort4 runs to stop, then stop them. |
| [`stopKSRuns(obj, names)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/stopKSRuns.m) | Stop background Kilosort4 runs that are going. |
| [`markKSResult(obj, name, output, status, message, addSeconds)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/markKSResult.m) | Restate the Run tab's result row of a background Kilosort4 run. |
| [`log(obj, fmt, varargin)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/log.m) | Append a timestamped line to the Kilosort log area. |
| [`appendLogLines(obj, lines)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/appendLogLines.m) | Append a block of pre-formatted lines to the Kilosort log area in |

**Signals tab**

| Method | Description |
| --- | --- |
| [`syncConvertEnableStates(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/syncConvertEnableStates.m) | Enable each option only when the signal/mode it belongs to is on. |
| [`onConvertControlsChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onConvertControlsChanged.m) | Sync enable states, the config and the plan preview. |
| [`onResetConvertConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onResetConvertConfig.m) | Restore the Signals tab to the section defaults (step stays as is). |
| [`onBrowseConvertOutput(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onBrowseConvertOutput.m) | Prompt for the folder that receives the derived-signal .mat files. |

**Spikes / Export tabs**

| Method | Description |
| --- | --- |
| [`syncSpikesEnableStates(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/syncSpikesEnableStates.m) | Enable Spikes-tab controls per source / mode. |
| [`onSpikesControlsChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onSpikesControlsChanged.m) | Sync enable states, then the config. |
| [`onSpikesPreview(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onSpikesPreview.m) | Detect on the first seconds of the active dataset. |
| [`onBrowseSpikesOutput(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onBrowseSpikesOutput.m) | Pick the folder for the spikes .mat files. |
| [`onBrowseExportOutput(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onBrowseExportOutput.m) | Pick the folder for the export files. |
| [`onExportEpochsToWorkspace(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onExportEpochsToWorkspace.m) | Put the active dataset's event-organized data in the |

**Flow tab**

| Method | Description |
| --- | --- |
| [`refreshFlowChart(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshFlowChart.m) | Redraw the Flow tab's chart from the working config. |
| [`[html, summary] = flowChartHTML(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/flowChartHTML.m) | Flow chart of the working config as a standalone HTML page. |
| [`onSaveFlowChart(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onSaveFlowChart.m) | Write the Flow tab's chart as a standalone .html file. |
| [`onOpenFlowChartInBrowser(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onOpenFlowChartInBrowser.m) | Write the Flow tab's chart to a temp file and open it in the default browser. |
| [`onFlowNavigate(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onFlowNavigate.m) | Open the setting a box in the Diagram draws. |
| [`ctrls = flowNavControls(obj, target)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/flowNavControls.m) | The controls one Diagram box stands for. |
| [`clearFlowHighlight(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/clearFlowHighlight.m) | Put back the look of the controls a Diagram click marked. |

**Review tab**

| Method | Description |
| --- | --- |
| [`loadReviewResults(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/loadReviewResults.m) | Parse a Kilosort4 results folder and populate the Review tab. |
| [`renderReviewPlots(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/renderReviewPlots.m) | Draw the four Review-tab axes from cached ReviewData. |
| [`onBrowseReviewFolder(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onBrowseReviewFolder.m) | Prompt for a Kilosort4 results folder to review. |
| [`onOpenReviewFolder(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onOpenReviewFolder.m) | Open the current results folder in the system file browser. |
| [`onReviewOpenPhy(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onReviewOpenPhy.m) | Open the Review tab's results folder in phy's template-gui. |
| [`syncReviewDataset(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/syncReviewDataset.m) | Show the active dataset's sorted output on the Review tab. |
| [`onReviewUnitSelected(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onReviewUnitSelected.m) | Table row click -&gt; focus the plots on that single unit. |
| [`onReviewNoteEdited(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onReviewNoteEdited.m) | Save a Notes cell of the Review units table. |
| [`onReviewAllUnits(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onReviewAllUnits.m) | Clear the unit selection and show all units again. |

**Clean up tab**

| Method | Description |
| --- | --- |
| [`onCleanupPreview(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCleanupPreview.m) | List the selected datasets' files as Remove or Keep (planLocalCleanup). |
| [`onCleanupRun(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCleanupRun.m) | Confirm, then delete the ticked Remove rows of the Clean up preview (runLocalCleanup). |
| [`onCleanupSettingsChanged(obj, why)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCleanupSettingsChanged.m) | Drop the Clean up preview when what it was made for has changed. |
| [`onCleanupFileTicked(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCleanupFileTicked.m) | Include or exclude one file of the Clean up preview (Include column). |
| [`onCleanupSelect(obj, how)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCleanupSelect.m) | Tick or untick the Remove files shown in the Clean up table. |
| [`refreshCleanupScope(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshCleanupScope.m) | Say which datasets the Clean up tab acts on; drop a preview made for others. |
| [`refreshCleanupTable(obj, part)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshCleanupTable.m) | Show the Clean up preview (CleanupPlan): its rows and the totals. |

**App-wide**

| Method | Description |
| --- | --- |
| [`loadPreferences(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/loadPreferences.m) | Restore app preferences and open the last config. |
| [`savePreferences(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/savePreferences.m) | Persist app preferences (not the pipeline config). |
| [`onClose(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onClose.m) | Ask about unsaved changes, stop background work, persist prefs, close. |
| [`setStatus(obj, message, hint)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/setStatus.m) | Update the bottom status bar. MESSAGE describes the last action or |
| [`hint = suggestNextStep(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/suggestNextStep.m) | Next useful action from the project / config state. |
| [`onTabChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onTabChanged.m) | Refresh the tab strip, the status hint and per-tab previews on tab change. |
| [`url = helpURL(obj, page)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/helpURL.m) | Address of a page of the GitHub wiki (EphysPreprocessingApp.WikiURL). |
| [`onHelp(obj, page)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onHelp.m) | Open a wiki page (see helpURL) in the system browser. |
| [`onReportIssue(obj, kind)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onReportIssue.m) | Compose a GitHub issue about this session and open it prefilled. |
| [`body = issueReport(obj, kind, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/issueReport.m) | Markdown body of a GitHub issue about this session. |
| [`[url, truncated] = issueURL(obj, kind, title, body)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/issueURL.m) | Address of a prefilled "new issue" form on GitHub. |
