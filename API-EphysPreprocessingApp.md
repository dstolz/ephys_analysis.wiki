`EphysPreprocessingApp` is the GUI: a programmatic `uifigure` handle class (not an App Designer `.mlapp`). It edits one [`EphysPipelineConfig`](API-EphysPipelineConfig) and runs it with [`EphysPipeline`](API-EphysPipeline) over an [`EphysProject`](API-EphysProject). It duplicates no processing logic: every action calls the same methods a script would.

This page is for people changing the app. The tab-by-tab user guide starts at [App overview](App-Overview).

**Source:** [`pipeline/@EphysPreprocessingApp/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline/%40EphysPreprocessingApp) — the classdef plus about 200 method files.

## File-naming conventions

| Pattern | Role |
| --- | --- |
| `buildUI.m`, `buildMenus.m`, `build<Tab>Tab.m` | construct the window, the menus and each tab |
| `gather<Section>.m` / `apply<Section>.m`, `gatherConfig.m` / `applyConfig.m` | move values between the controls and the config |
| `on<Thing>.m` | callbacks: buttons, menus, table edits, plot interaction |
| `refresh<Thing>.m`, `sync<Thing>.m` | redraw a table or plot; make dependent controls agree |
| `<thing>.m` (e.g. `currentDataset`, `selectedProbeFile`) | small queries used by several callbacks |

## Startup and shutdown

The constructor runs `buildUI`, `loadPreferences`, `refreshProbeList` and `updateTitle`. `buildUI` creates the figure (default 1240×800), builds the menus, then **hides the tab group's own headers** and draws a strip of buttons in their place, because tab headers cannot be coloured. `obj.Tabs.SelectedTab` stays the source of truth; `selectTab(tab)` switches and fires `onTabChanged`, which assigning `SelectedTab` directly does not.

`onClose` asks about unsaved changes, cancels a running pipeline, stops the background-sorting timer, saves preferences and deletes the figure. Headless code should instead call `stopKSMonitor()` and `delete(app.Fig)`, which skips the prompt and leaves preferences alone.

## The config model

```text
control callback ─► onConfigChanged ─► gatherConfig ─► applyConfigToProject
                                         │                   │
                                         ▼                   ▼
                                   obj.Config          datasets updated
                                         │
                       syncStepEnableStates ─► syncTabStrip ─► updateTitle
```

- `gatherConfig` starts from `obj.Config` (so `File` and `LoadWarnings` survive) and calls one `gather<Section>` per tab. A gather error goes to the status bar rather than a dialog.
- `applyConfig(cfg)` goes the other way. It sets `obj.Applying = true` under an `onCleanup` guard, so the callbacks fired while controls are filled return immediately. `syncStepEnableStates` does the same while it mirrors the Enable boxes, and the Run tab's mirror helper checks the flag too.
- **Unsaved marker.** `SavedConfigStruct` holds the last saved or opened state. `updateTitle` shows `* ` while `cfg.toStruct()` differs from it; `confirmDiscard` and `onGenerateScript` use the same comparison. `applyConfig(..., MarkSaved=true)` (used by open, new and preference restore) resets it.
- **Tab colours.** `syncTabStrip` runs `cfg.validate(CheckPaths=false)` and maps each issue to the tab that edits that field (behavior issues split between Project and Trials), then colours: off, ok, warn, error, busy or neutral.

Controls that are **not** config-bound: the probe folder and phy command (preferences), channel exclusions and trial cuts (the dataset's manifest), and a few view-only controls.

## The active dataset

`SelectedDatasetIdx` (an index into `Project.Datasets`, 0 = none) is set **only** by `selectDataset(idx)`, which:

1. checks the matching item in the Dataset menu;
2. updates every tab's Dataset box (`DatasetPickers`, built by `datasetPicker(parent)` — seven tabs use one);
3. highlights the row in the Project table;
4. on a change, clears what belonged to the previous dataset (the loaded trial pairing, the artifact and spikes previews), flags the Visualize plot, and reloads the Review tab when it is open.

`currentDataset()` returns the active dataset; `tickedDatasetIndices()` and `selectedDatasetIndices()` return the ticked rows (the latter falling back to every dataset), which is what runs and plans use.

## Running

`runPipeline(Steps=, DryRun=)` guards against a second run, re-gathers and validates the config, builds an `EphysPipeline` over the app's project (`buildPipeline`, with `Refresh=false` and `LogFcn` → `runLog`), sets `ProgressFcn` → `onPipelineProgress`, flips `RunActive`, and runs **synchronously**. `drawnow limitrate` inside the progress handler and the log is what lets **Cancel** be clicked; `onCancelRun` calls `Pipe.cancel()`, and the next progress notification throws. An `onCleanup` restores the buttons and state whatever happens.

`onRunStep(step)` is `runPipeline(Steps=step)`, so a step tab's **Run this step** runs that step even when it is disabled.

## Background Kilosort4 runs

`pipe.LaunchedRuns` has the same shape as `obj.KSRuns`. After a run, `runPipeline` appends them and calls `startKSMonitor`, which starts a 3 s fixed-spacing timer (`BusyMode = "drop"`) running `pollKSRuns`:

- tails each run's `ks4_run.log` into the log area;
- reads `ks4_status.json`, logs `[done]` / `[error]`, rewrites that dataset's manifest and refreshes the table;
- updates the progress label and stops the timer once nothing is pending.

`stopKSMonitor` stops it. Runs launched from scripts are not watched; they are listed in `pipe.LaunchedRuns`.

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

`savePreferences` is called on close and by several actions (opening or saving a config, scanning, generating a script), which is why tests must back the group up.

## Dialogs, and driving the app headlessly

Blocking dialogs are the one thing that breaks batch use:

- `uiconfirm`: `confirmDiscard` (unsaved changes), `onCreateSyntheticProject`, `onImportProbe`, `onGenerateScript`, `onOptimizeKS4ForProbe`, `onClose` (while a copy runs), `onCopyScheduleSave` (only for a schedule that runs while signed out, which then also waits for the password window);
- `uigetdir` / `uigetfile` / `uiputfile`: every **Browse...**, **Associate file...**, **Use folder...**, open/save config, generate script.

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

[`test_EphysPreprocessingApp.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_EphysPreprocessingApp.m) and [`test_SyntheticDataset.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_SyntheticDataset.m) drive the app headlessly. They hard-code the number of tabs, dataset pickers and flow-chart cards, so adding a tab means updating them.

## Reference

Properties and methods grouped as they are declared in the class file.

**Kind:** handle class &nbsp;·&nbsp; **Source:** [pipeline/@EphysPreprocessingApp/EphysPreprocessingApp.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/EphysPreprocessingApp.m)

#### Properties, by group

UI handles are listed by name; their types are `matlab.ui.*` components. State properties carry a description.

**Figure and tab strip**

`Fig`, `Tabs`

| Property | Type | Description |
| --- | --- | --- |
| `TabHost` | `matlab.ui.container.Panel` | clips the tab group's own headers |
| `TabList` | `matlab.ui.container.Tab` | tabs in strip order |
| `TabButtons` | `matlab.ui.control.Button` | coloured status strip (one per tab) |
| `TabMarks` | `matlab.ui.container.Panel` | selected-tab underline (one per tab) |

**Menu bar**

`FileMenu`, `RecentMenu`, `RunMenu`

| Property | Type | Description |
| --- | --- | --- |
| `DatasetMenu` | `matlab.ui.container.Menu` | chooses the active dataset (selectDataset) |
| `DatasetTickedItems` | `matlab.ui.container.Menu` | top of the menu: the ticked datasets (UserData = dataset index) |
| `DatasetAllMenu` | `matlab.ui.container.Menu` | "All datasets" submenu |
| `DatasetMenuItems` | `matlab.ui.container.Menu` | its items, one per dataset (index = dataset index) |

**Global status bar**

`StatusBar`, `StatusHint`, `TabCopy`, `TabProject`, `TabTrials`, `TabProbe`, `TabArtifacts`, `TabSorting`, `TabSignals`, `TabSpikes`, `TabExport`, `TabRun`, `TabFlow`, `TabVisualize`, `TabReview`

**Copy tab (settings are preferences; findCopySessions / copySessions)**

`CopySubjectField`, `CopyFromDatePicker`, `CopyToDatePicker`, `CopyFindButton`, `CopyEpsychRootField`, `CopyIntanRootField`, `CopyDestRootField`, `CopyVerifyDropDown`, `CopyIfExistsDropDown`, `CopyPreviewButton`, `CopyRunButton`, `CopyStitchButton`, `CopyUnstitchButton`, `CopySummaryLabel`, `CopyScanAfterCheckBox`, `CopyTable`, `CopyLogArea`, `CopyProgressFill`, `CopyProgressRest`, `CopyPercentLabel`, `CopyScheduleSaveButton`, `CopyScheduleRemoveButton`, `CopyScheduleRunNowButton`, `CopyScheduleLogButton`

| Property | Type | Description |
| --- | --- | --- |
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

`ConfigNameField`, `ConfigDescField`, `RootPathField`, `BrowseRootButton`, `ScanButton`, `RefreshMetaButton`, `LaunchPhyButton`, `SelectAllButton`, `SelectNoneButton`, `OutputRootField`, `BrowseOutputButton`, `NamePatternField`, `NameTokenGrid`, `NameTokenStatusLabel`, `NameTokenFilterGrid`, `DatasetsTable`, `ScanStatusLabel`, `BehEnableCheckBox`, `BehSearchDirsField`, `BehBrowseButton`, `BehMatchDropDown`, `BehMaxOffsetField`, `BehFindButton`, `BehStatusLabel`, `BehOverwriteCheckBox`, `BehWriteFileCheckBox`, `BehAssociateButton`, `BehClearButton`

| Property | Type | Description |
| --- | --- | --- |
| `NameTokenChecks` | `matlab.ui.control.CheckBox` | one per pattern token: show as a table column |
| `NameTokenFilters` | `matlab.ui.control.DropDown` | one per pattern token: row filter (UserData = token name) |

**Trials tab**

`TrialsDatasetDropDown`, `TrialsLoadButton`, `TrialsResetButton`, `TrialsApproveButton`, `TrialsRevokeButton`, `TrialsWriteButton`, `TrialsEpsychToWorkspaceButton`, `TrialsBehaviorToWorkspaceButton`, `TrialsSummaryLabel`, `TrialsPairCheckBox`, `TrialsLineDropDown`, `TrialsLinesTable`, `TrialsCutIntervalsLabel`, `TrialsTable`, `TrialsAxes`

| Property | Type | Description |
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

`SortEnableCheckBox`, `SortSkipExistingCheckBox`, `PythonExeField`, `BrowsePythonButton`, `CondaEnvField`, `PhyCmdField`, `ExecModeDropDown`, `DryRunCheckBox`, `SIFilterCheckBox`, `SIFilterMinField`, `SIFilterMaxField`, `SICommonRefCheckBox`, `SIRefOperatorDropDown`, `SIDetectBadCheckBox`, `SIBadMethodDropDown`, `SIBadActionDropDown`, `KSOptimizeButton`, `KSResetButton`, `ExtraSettingsArea`, `KSDocsLink`, `SIDocsLink`, `SortDatasetDropDown`, `SortResultsLabel`, `SortUseFolderButton`, `SortUseAutoButton`, `SortPhyButton`, `RunStepSortingButton`, `KSProgressLabel`, `KSLogArea`

| Property | Type | Description |
| --- | --- | --- |
| `ParamControls` | `struct` |  |

**Review tab**

`ReviewFolderField`, `BrowseReviewButton`, `ReviewDatasetDropDown`, `LoadReviewButton`, `OpenReviewFolderButton`, `ReviewPhyButton`, `ReviewSummaryLabel`, `ReviewUnitsTable`, `ReviewAllUnitsButton`, `ReviewShankAxes`, `ReviewWaveAxes`, `ReviewAmpAxes`, `ReviewRateAxes`

**Signals tab (config Signals; gather/applyConvertConfig)**

`SigEnableCheckBox`, `ConvOutputDirField`, `ConvBrowseOutputButton`, `ConvSuffixField`, `ConvMatVersionDropDown`, `ConvOverwriteCheckBox`, `ConvSeparateFilesCheckBox`, `ConvLFPCheckBox`, `ConvMUACheckBox`, `ConvSPIKECheckBox`, `ConvAUXCheckBox`, `ConvLFPFsField`, `ConvLFPHighpassCheckBox`, `ConvLFPHighpassField`, `ConvLFPLowpassCheckBox`, `ConvLFPLowpassField`, `ConvLFPNotchCheckBox`, `ConvLFPNotchField`, `ConvLFPNotchBWField`, `ConvMUAFsField`, `ConvMUAIntegrationField`, `ConvMUALoField`, `ConvMUAHiField`, `ConvSpikeOrigCheckBox`, `ConvSpikeFsField`, `ConvSpikeLoField`, `ConvSpikeHiField`, `ConvLabelFieldDropDown`, `ConvExcludeHandlingDropDown`, `ConvKeepChannelsField`, `ConvBadModeDropDown`, `ConvBadThresholdField`, `ConvBadListField`, `ConvRemapField`, `ConvResetButton`, `ConvTargetsTable`, `RunStepSignalsButton`, `ConvRefreshButton`

**Spikes tab**

`SpkEnableCheckBox`, `SpkSourceDropDown`, `SpkFilterCheckBox`, `SpkBandLoField`, `SpkBandHiField`, `SpkFilterOrderField`, `SpkPolarityDropDown`, `SpkThreshMethodDropDown`, `SpkThresholdField`, `SpkMaxAmpField`, `SpkAlignDropDown`, `SpkAlignWindowField`, `SpkMinPeriodField`, `SpkWaveformsCheckBox`, `SpkWinBeforeField`, `SpkWinAfterField`, `SpkWaveSourceDropDown`, `SpkEdgeDropDown`, `SpkChannelsDropDown`, `SpkChannelListField`, `SpkRejectArtifactsCheckBox`, `SpkChunkField`, `SpkEdgePadField`, `SpkGroupsField`, `SpkIncludeNoiseCheckBox`, `SpkTemplatesCheckBox`, `SpkOutputDirField`, `SpkBrowseOutputButton`, `SpkSuffixField`, `SpkOverwriteCheckBox`, `SpkMatVersionDropDown`, `SpkDatasetDropDown`, `SpkPreviewButton`, `SpkPreviewSecondsField`, `SpkPreviewLabel`, `SpkPreviewTable`, `RunStepSpikesButton`

**Export tab**

`ExpEnableCheckBox`, `ExpChronuxCheckBox`, `ExpFieldTripCheckBox`, `ExpSignalsField`, `ExpUnitsCheckBox`, `ExpGroupsField`, `ExpDetectedCheckBox`, `ExpEventsCheckBox`, `ExpValidateCheckBox`, `ExpOutputDirField`, `ExpBrowseOutputButton`, `ExpOverwriteCheckBox`, `ExpMatVersionDropDown`, `ExpTargetsTable`, `RunStepExportButton`, `ExpRefreshButton`

**Flow tab**

`FlowRefreshButton`, `FlowSaveButton`, `FlowSummaryLabel`, `FlowHTML`

**Run tab**

`RunBehaviorCheckBox`, `RunArtifactsCheckBox`, `RunSortingCheckBox`, `RunSignalsCheckBox`, `RunSpikesCheckBox`, `RunExportCheckBox`, `RunParallelCheckBox`, `RunMaxWorkersField`, `RunSelectionLabel`, `RunValidateButton`, `RunPlanButton`, `RunButton`, `RunDryButton`, `RunCancelButton`, `RunIssuesTable`, `RunOverallText`, `RunStepBar`, `RunStepText`, `RunStepLabel`, `RunResultsTable`, `RunLogArea`, `RunKSLabel`

| Property | Type | Description |
| --- | --- | --- |
| `RunOverallBar` | `matlab.ui.container.GridLayout` | see setRunBar |
| `Project` | `EphysProject` |  |
| `SelectedDatasetIdx` | `(1,1) double` |  |
| `DatasetPickers` | `matlab.ui.control.DropDown` | every tab's Dataset box (datasetPicker) |
| `HiddenSelectedKeys` | `(1,:) string` | ticked dataset keys hidden by the token filters |
| `DatasetsColumnOrder` | `(1,:) string` | datasets-table variables in display order (a preference) |

**config model**

| Property | Type | Description |
| --- | --- | --- |
| `Config` | `EphysPipelineConfig` | working copy |
| `SavedConfigStruct` | `struct` | last saved / opened state |
| `Applying` | `(1,1) logical` | true while applyConfig pushes values (suppresses onConfigChanged) |
| `RecentConfigs` | `(1,:) string` |  |
| `ScriptFolder` | `(1,1) string` |  |

**run state**

| Property | Type | Description |
| --- | --- | --- |
| `Pipe` |  | the EphysPipeline being run (for Cancel) |
| `RunActive` | `(1,1) logical` |  |
| `ProbePaths` | `(1,:) string` |  |
| `SelectedProbeRow` | `(1,1) double` |  |
| `KSRuns` | `struct` |  |
| `KSMonitorTimer` |  |  |

**Visualize interaction state (display-only, in-memory)**

| Property | Type | Description |
| --- | --- | --- |
| `Viewer` |  |  |
| `VizDetectedIntervals` |  |  |
| `VizTimeOffset` | `(1,1) double` |  |
| `VizDatasetIndex` | `(1,1) double` | dataset the plot shows (may differ from the active one) |
| `VizChannels` | `(1,:) double` |  |
| `VizMemoryBudget` | `(1,1) double` |  |
| `VizArtMode` | `(1,1) logical` |  |
| `VizArtDrag` |  |  |
| `VizArtPatches` |  |  |
| `VizArtPreview` |  |  |

**Trials tab state (in memory; the pairing is saved via Approve)**

| Property | Type | Description |
| --- | --- | --- |
| `TrialsEvents` |  | EphysDataset.digitalEvents of the loaded dataset |
| `TrialsEventsIdx` | `(1,1) double` | dataset index TrialsEvents belongs to |
| `TrialsPairing` |  | EphysDataset.pairTrials result shown |
| `TrialsSession` |  | EphysDataset.readBehavior trials of the loaded dataset |
| `TrialsParamColumns` | `(1,:) string` | Epsych2 parameters shown as Trials-table columns (a preference) |
| `TrialsLabelParams` | `(1,:) string` | Epsych2 parameters shown as trial labels in the Trials plot (a preference) |
| `TrialsColumnOrder` | `(1,:) string` | Trials-table variables in display order (a preference) |

**Copy tab state (in memory)**

| Property | Type | Description |
| --- | --- | --- |
| `CopyFound` |  | findCopySessions table as found (Unstitch restores rows from it) |
| `CopySessions` |  | the table shown: CopyFound after stitching (DestDir updated by a copy) |
| `CopyTicked` | `(:,1) logical` | Copy ticks, one per row |
| `CopyStatus` | `(:,1) string` | last copySessions CopyStatus per row |
| `CopyMessage` | `(:,1) string` | ... and its Message |
| `CopyJob` |  | copySessions job while a background copy runs ([] when idle) |
| `CopyRows` | `(:,1) double` | CopySessions rows that job was made from, in order |
| `CopyMonitorTimer` |  | timer polling CopyJob (startCopyMonitor) |
| `CopyCancelRequested` | `(1,1) logical` | Cancel copy was pressed; the engine stops between files |
| `CopyStarted` |  | tic when the running batch was launched (rate and time left) |
| `CopyRateHistory` | `(:,2) double` | [seconds, bytes] over the last few seconds |
| `CopyLiveRow` | `(1,1) double` | CopySessions row the engine is inside (0: none) |
| `CopyLiveFrac` | `(1,1) double` | how far through that row it is |
| `CopyLivePos` | `(1,1) double` | its place in the batch: later rows are still waiting |
| `CopyLivePhase` | `(1,1) string` | "copying" \| "verifying" \| "stitching" \| "done" |
| `CopyScheduler` | `CopySchedule` | this user's scheduled copy (a test points it elsewhere) |
| `CopyScheduleTimer` |  | refreshes its state while a scheduled run is under way |

**Review (Kilosort4 output) state**

| Property | Type | Description |
| --- | --- | --- |
| `ReviewData` |  |  |
| `ReviewSelectedUnit` | `(1,1) double` |  |
| `ReviewDatasetIdx` | `(1,1) double` | dataset the tab last showed (-1 = reload; syncReviewDataset) |
| `PrefGroup` |  |  |

#### Methods, by group

Every method is public (declared in the class file, defined in its own file under `@EphysPreprocessingApp/`).

**UI construction**

| Method | Description |
| --- | --- |
| [`buildUI(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildUI.m) | Create the figure, menus, tabs (workflow order) and the status bar. |
| [`buildMenus(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildMenus.m) | File / Dataset / Run menus. |
| [`buildCopyTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildCopyTab.m) | Copy tab: find one subject's sessions on the source, pair each Intan |
| [`buildProjectTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildProjectTab.m) | Config name, project root / output root, dataset table, |
| [`buildTrialsTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildTrialsTab.m) | Review the pairing of Epsych2 trials with the trial digital line. |
| [`buildProbeTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildProbeTab.m) | Pick a probe .json, channel-count check, assign to datasets, |
| [`buildArtifactsTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildArtifactsTab.m) | Artifacts step: automatic detection settings + preview, |
| [`buildSortingTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildSortingTab.m) | Sorting step: SpikeInterface preprocessing + Kilosort4. |
| [`buildSignalsTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildSignalsTab.m) | Signals step: derived LFP / MUA / SPIKE / AUX -> .mat (toMat). |
| [`buildSpikesTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildSpikesTab.m) | Spikes step: threshold detection and/or sorted units -> .mat. |
| [`buildExportTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildExportTab.m) | Export step: files for external analysis toolboxes. |
| [`buildRunTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildRunTab.m) | Run the whole pipeline: step checklist, validate / plan, |
| [`buildFlowTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildFlowTab.m) | Flow tab: a flow chart of the processing the working config does. |
| [`buildVisualizeTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildVisualizeTab.m) | Controls + axes for fast, display-only time-domain plots. |
| [`buildReviewTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildReviewTab.m) | Summary stats + plots for a Kilosort4 results folder. |

**config model**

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
| [`applyProjectSection(obj, P)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyProjectSection.m) | Project section -> Project tab (root, output root, |
| [`applySelectionToTable(obj, P)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applySelectionToTable.m) | Tick the dataset rows named in a Project section. |
| [`S = gatherProbeSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/gatherProbeSection.m) | Probe section from the Probe tab. |
| [`applyProbeSection(obj, S)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyProbeSection.m) | Probe section -> Probe tab. |
| [`B = gatherBehaviorSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/gatherBehaviorSection.m) | Behavior section from the Project tab's panel. |
| [`applyBehaviorSection(obj, B)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyBehaviorSection.m) | Behavior section -> Project tab's panel. |
| [`A = gatherArtifactsSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/gatherArtifactsSection.m) | Artifacts section from the Artifacts tab. |
| [`applyArtifactsSection(obj, A)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyArtifactsSection.m) | Artifacts section -> Artifacts tab. |
| [`[S, errMsg] = gatherSortingSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/gatherSortingSection.m) | The Kilosort tab as a config Sorting section. |
| [`applySortingSection(obj, S)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applySortingSection.m) | Push a config Sorting section into the Kilosort tab. |
| [`cfg = gatherConvertConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/gatherConvertConfig.m) | The Signals tab as the config's Signals section. |
| [`applyConvertConfig(obj, cfg)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyConvertConfig.m) | Push a config Signals section into the Signals tab. |
| [`K = gatherSpikesSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/gatherSpikesSection.m) | Spikes section from the Spikes tab. |
| [`applySpikesSection(obj, K)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applySpikesSection.m) | Spikes section -> Spikes tab. |
| [`P = gatherParallelSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/gatherParallelSection.m) | Parallel section from the Run tab's controls. |
| [`applyParallelSection(obj, P)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyParallelSection.m) | Parallel section -> Run tab controls. |
| [`E = gatherExportSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/gatherExportSection.m) | Export section from the Export tab. |
| [`applyExportSection(obj, E)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/applyExportSection.m) | Export section -> Export tab. |
| [`onNewConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onNewConfig.m) | Start from a default config (asks to save unsaved changes). |
| [`onOpenConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onOpenConfig.m) | Pick a config JSON and open it. |
| [`ok = openConfigFile(obj, file)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/openConfigFile.m) | Load a config JSON into the app (no save prompt). |
| [`ok = onSaveConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onSaveConfig.m) | Save the working config to its file (Save As when it has none). |
| [`ok = onSaveConfigAs(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onSaveConfigAs.m) | Pick a file and save the working config there. |
| [`onExportConfigCopy(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onExportConfigCopy.m) | Write a copy of the working config without changing its file. |
| [`onGenerateScript(obj, kind)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onGenerateScript.m) | Write a compact or standalone script for the working config. |
| [`onCreateSyntheticProject(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCreateSyntheticProject.m) | File > Create synthetic test project... |
| [`S = createSyntheticProject(obj, root, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/createSyntheticProject.m) | Write a synthetic test project and open it in the app. |
| [`ok = confirmDiscard(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/confirmDiscard.m) | Ask Save / Discard / Cancel when the config has unsaved changes. |
| [`addRecentConfig(obj, file)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/addRecentConfig.m) | Put FILE at the top of the recent list and rebuild the menu. |
| [`refreshRecentMenu(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshRecentMenu.m) | Rebuild File > Open recent from RecentConfigs. |
| [`p = defaultConfigFolder(~)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/defaultConfigFolder.m) | Repository folder for pipeline configs: pipeline/pipeline_configs. |

**running**

| Method | Description |
| --- | --- |
| [`pipe = buildPipeline(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/buildPipeline.m) | An EphysPipeline over the scanned project with the working config. |
| [`runPipeline(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/runPipeline.m) | Run the pipeline (all enabled steps, or Steps=...) on the Run tab. |
| [`onPipelineProgress(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onPipelineProgress.m) | Update the Run-tab bars from an EphysPipeline event. |
| [`onRunStep(obj, step)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onRunStep.m) | Run one step (even if it is disabled in the config). |
| [`onCancelRun(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCancelRun.m) | Ask the running pipeline to stop at the next boundary. |
| [`onParallelControlsChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onParallelControlsChanged.m) | A Run-tab parallel control changed: the worker |
| [`onValidate(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onValidate.m) | Validate the working config and show the issues on the Run tab. |
| [`showIssues(obj, issues)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/showIssues.m) | Fill the Run-tab issues table. |
| [`onPlan(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onPlan.m) | Show what a run would do (writes nothing) on the Run tab. |
| [`refreshStepPlan(obj, step)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshStepPlan.m) | Fill a step tab's targets table from the pipeline plan. |
| [`runLog(obj, fmt, varargin)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/runLog.m) | Append a timestamped line to the Run-tab log. |
| [`setRunBar(~, bar, frac)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/setRunBar.m) | Show FRAC (0..1) on a Run-tab progress bar (two weighted columns). |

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
| [`s = copySummaryText(obj, title, R)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/copySummaryText.m) | One line counting how a copySessions result came out. |
| [`refreshCopyTable(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshCopyTable.m) | Show CopySessions with the Copy ticks, the last copy results and row colours. |
| [`onCopyTableEdited(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCopyTableEdited.m) | A Copy tick changed in the source sessions table. |
| [`onCopyStitch(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCopyStitch.m) | Merge the selected source rows into one recording with stitched ePsych files (stitchCopySessions). |
| [`onCopyUnstitch(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onCopyUnstitch.m) | Put the selected stitched source rows back as findCopySessions found them. |
| [`onBrowseCopyFolder(obj, field)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onBrowseCopyFolder.m) | Pick a folder for one of the Copy tab's root fields. |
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

**the active dataset (Dataset menu, every tab's Dataset box, Project-table row)**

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
| [`repairTrials(obj, cuts)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/repairTrials.m) | Pair the Trials-tab dataset from the in-memory events and show it. |
| [`refreshTrialsView(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshTrialsView.m) | Summary, trials table, cut spinners and lines plot from TrialsPairing. |
| [`refreshTrialsTable(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshTrialsTable.m) | The Trials table from TrialsPairing and the loaded session. |
| [`refreshTrialsPlot(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshTrialsPlot.m) | The Trials tab's plot of the digital lines from TrialsPairing. |
| [`order = trialsColumnOrder(obj, shown)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/trialsColumnOrder.m) | The Trials-table column order to remember. |
| [`onTrialsTableMenu(obj, menu, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onTrialsTableMenu.m) | Build the Trials table's context menu as it opens. |
| [`onTrialsPlotMenu(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onTrialsPlotMenu.m) | Rebuild the Trials plot's "Trial labels" list as its context menu opens. |
| [`clearTrialsView(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/clearTrialsView.m) | Forget the loaded events / session / pairing (dataset changed or rescanned). |
| [`fillTrialsLines(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/fillTrialsLines.m) | One row per digital line of the loaded events (or the |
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
| [`onVizModeChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onVizModeChanged.m) | Switch traces <-> heatmap without re-reading/re-filtering. |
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
| [`onProbeRowSelected(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onProbeRowSelected.m) | ProbeTable row click -> update the active probe and its info/plot. |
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
| [`pollKSRuns(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/pollKSRuns.m) | Timer callback: stream each background Kilosort4 run's log and |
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

**Flow tab**

| Method | Description |
| --- | --- |
| [`refreshFlowChart(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/refreshFlowChart.m) | Redraw the Flow tab's chart from the working config. |
| [`[html, summary] = flowChartHTML(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/flowChartHTML.m) | Flow chart of the working config as a standalone HTML page. |
| [`onSaveFlowChart(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onSaveFlowChart.m) | Write the Flow tab's chart as a standalone .html file. |

**Review tab**

| Method | Description |
| --- | --- |
| [`loadReviewResults(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/loadReviewResults.m) | Parse a Kilosort4 results folder and populate the Review tab. |
| [`renderReviewPlots(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/renderReviewPlots.m) | Draw the four Review-tab axes from cached ReviewData. |
| [`onBrowseReviewFolder(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onBrowseReviewFolder.m) | Prompt for a Kilosort4 results folder to review. |
| [`onOpenReviewFolder(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onOpenReviewFolder.m) | Open the current results folder in the system file browser. |
| [`onReviewOpenPhy(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onReviewOpenPhy.m) | Open the Review tab's results folder in phy's template-gui. |
| [`syncReviewDataset(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/syncReviewDataset.m) | Show the active dataset's sorted output on the Review tab. |
| [`onReviewUnitSelected(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onReviewUnitSelected.m) | Table row click -> focus the plots on that single unit. |
| [`onReviewNoteEdited(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onReviewNoteEdited.m) | Save a Notes cell of the Review units table. |
| [`onReviewAllUnits(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onReviewAllUnits.m) | Clear the unit selection and show all units again. |

**app-wide**

| Method | Description |
| --- | --- |
| [`loadPreferences(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/loadPreferences.m) | Restore app preferences and open the last config. |
| [`savePreferences(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/savePreferences.m) | Persist app preferences (not the pipeline config). |
| [`onClose(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onClose.m) | Ask about unsaved changes, stop background work, persist prefs, close. |
| [`setStatus(obj, message, hint)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/setStatus.m) | Update the bottom status bar. MESSAGE describes the last action or |
| [`hint = suggestNextStep(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/suggestNextStep.m) | Next useful action from the project / config state. |
| [`onTabChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPreprocessingApp/onTabChanged.m) | Refresh the tab strip, the status hint and per-tab previews on tab change. |
