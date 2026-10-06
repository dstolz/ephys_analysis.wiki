`EphysAnalysisApp` is the quick-look analysis GUI: it edits one [`EphysAnalysisConfig`](API-EphysAnalysisConfig) and draws it with an [`EphysAnalysisRunner`](API-EphysAnalysisRunner). It computes nothing itself: previews, plans and runs all go through the runner (`computePlot`, `renderPlotFigures`, `plan`, `run`), so what the app shows is what a generated script writes.

Source: [analysis/@EphysAnalysisApp/EphysAnalysisApp.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/EphysAnalysisApp.m), with one file per method in the same folder. The user guide is [Analysis app](Analysis-App).

## Opening it

```matlab
EphysAnalysisApp                         % the last config, or defaults
EphysAnalysisApp("D:\EPHYS")             % a pipeline project root
EphysAnalysisApp("D:\EPHYS", OutputRoot="E:\out", NamePattern="...", Recordings="separate")
EphysAnalysisApp("D:\EPHYS", Datasets=["subj1/day1" "subj1/day2"])   % only these ticked (root-relative keys)
EphysAnalysisApp("D:\out\subj1_day1")    % one dataset's output folder
EphysAnalysisApp("am_quicklook.json")    % an analysis config
app = EphysAnalysisApp(...);             % keep a handle
```

`openSource(source, ...)` decides what `source` is. `OutputRoot`, `NamePattern` and `Recordings` (the Open Ephys recording mode) fill the Data tab's project settings; `Datasets` ticks only those datasets (the config's selection). The [pipeline app](API-EphysPipelineApp) opens this one from **File → Open analysis app** and from its Project tab's Tools panel (the ticked datasets), and this app's **File → Open pipeline app** (`onOpenPipelineApp`) goes the other way.

## Tabs

| Tab | Holds |
| --- | --- |
| Data | where the datasets are: a pipeline project (root + output root) or a list of output folders; **Scan**; a table of what each dataset holds (signals, units, detections, behavior, trials, pairing); the active dataset's files, digital lines, behavior and units |
| Alignment | the config's `Defaults`: the event reference (any digital line or `Trial`; onset / offset; first / last / all / nth; trial or recording scope), the epoch window (fixed, or between the event and a stop event) and the trial selection (filter, response words, pairing flags, up to two `groupBy` parameters), with a live count of epochs and groups on the active dataset (and of those dropped for touching an artifact period) |
| Plots | add (psth, raster, evoked, rate, tuning, heatmap, probemap, corrmap), remove, duplicate, reorder and enable plots; an editor in collapsible sections whose rows follow the kind (units and channels with **Good units only** and **Responsive only**, the auROC baseline, the raster sort, unit waveforms, appearance); the plot's own event / window / selection when **Use default** is off; a preview on the active dataset (auto-preview while a preview takes under `AutoPreviewSeconds` = 2 s), whose right-click **Edit aesthetics...** opens `PlotAestheticsDialog` |
| Export | figure formats, folder and file-name pattern, the report (HTML / PDF / both), **Validate**, **Plan**, **Run** over the ticked datasets (cancelable), results, open the report or the folder |
| Log | what the runner reported |

The File menu has New / Open / Open recent / Save / Save As / Generate script (compact \| standalone, through [`EphysAnalysisScript`](API-EphysAnalysisScript)) / Open pipeline app / Close. The Help menu opens the wiki page of the tab shown (`WikiURL`, `helpURL`: the tabs' headings of [Analysis app](Analysis-App)), the documentation home, the analysis quick start, [Analysis configs](Analysis-Configs) and About (`showAbout`).

## The config model

As in the pipeline app, every tab has a `gather…` / `apply…` pair: `gatherConfig` builds the config from the controls, `applyConfig` pushes one into them, and `onConfigChanged` re-gathers after an edit and marks the title with `*` while there are unsaved changes (`confirmDiscard` asks before they are lost). The Alignment controls are built by `buildAlignControls` and reused by the plot editor for a plot's own event, window and selection; `syncPlotEditor` decides which rows a plot shows and which are greyed out.

## Preferences

Group `EphysAnalysisApp` (`PrefGroup`), kept through [`AppPrefs`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/AppPrefs.m) (a temporary file during the tests): `FigurePosition`, `LastConfigFile`, `RecentConfigs`, `ScriptFolder`, `AutoPreview`, `PreviewMaxMB` (signal previews of larger extracts wait for the **Preview** button) and `PlotSectionsCollapsed` (the plot editor's collapsed sections). The aesthetics editor keeps two more groups: `PlotAesthetics` (the remembered rules, one per plot kind) and `PlotAestheticsDialog`. The config itself is never a preference.

## Tests

[`test_EphysAnalysisApp.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/test_EphysAnalysisApp.m) drives the app headlessly on a fixture; [`test_PlotAesthetics.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/test_PlotAesthetics.m) covers the aesthetics editor.

## Reference

Properties and methods grouped as they are declared in the class file.

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [analysis/@EphysAnalysisApp/EphysAnalysisApp.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/EphysAnalysisApp.m)

#### Properties, by group

UI handles are listed by name; their types are `matlab.ui.*` components. State properties carry a description.

**Figure and tabs**

`Fig`, `Tabs`, `TabData`, `TabAlign`, `TabPlots`, `TabExport`, `TabLog`, `FileMenu`, `RecentMenu`, `HelpMenu`, `StatusBar`

**Data tab**

`ConfigNameField`, `ConfigDescField`, `SourceModeDropDown`, `RootField`, `BrowseRootButton`, `OutputRootField`, `BrowseOutputButton`, `NamePatternField`, `FoldersArea`, `AddFolderButton`, `ScanButton`, `ScanLabel`, `DatasetsTable`, `InventoryTable`, `LinesTable`, `BehaviorLabel`, `ParamsTable`, `UnitsTable`, `MemoryLabel`

| Property | Type / default | Description |
| --- | --- | --- |
| `RecordingsDropDown` | `matlab.ui.control.DropDown` | Source.Recordings (Open Ephys recording mode) |

**Alignment tab (Config.Defaults)**

`AlignDatasetDropDown`, `AlignSummaryLabel`, `AlignAxes`, `AlignTrialsTable`

| Property | Type / default | Description |
| --- | --- | --- |
| `AlignControls` | `struct` = `struct()` | buildAlignControls handles |

**Plots tab**

`PlotsListBox`, `AddKindDropDown`, `AddPlotButton`, `RemovePlotButton`, `DuplicatePlotButton`, `UpPlotButton`, `DownPlotButton`, `PlotsDatasetDropDown`, `PreviewPanel`, `PreviewButton`, `AutoPreviewCheckBox`, `PrevPageButton`, `NextPageButton`, `PageLabel`, `PreviewLabel`

| Property | Type / default | Description |
| --- | --- | --- |
| `PlotEditorGrid` | `matlab.ui.container.GridLayout` | the editor's column of sections |
| `PlotSections` | `struct` = `struct([])` | the editor's sections (formSection), top to bottom |
| `PlotEditor` | `struct` = `struct()` | plot-editor controls by field |
| `PlotAlignControls` | `struct` = `struct()` | the plot's event / window / selection (buildAlignControls) |

**Export tab**

`ValidateButton`, `PlanButton`, `RunButton`, `CancelButton`, `OpenReportButton`, `OpenFolderButton`, `IssuesTable`, `ResultsTable`, `RunLabel`

| Property | Type / default | Description |
| --- | --- | --- |
| `ExportControls` | `struct` = `struct()` |  |
| `ReportControls` | `struct` = `struct()` |  |

**Log tab**

`LogArea`

**State**

| Property | Type / default | Description |
| --- | --- | --- |
| `Config` | `EphysAnalysisConfig` = `EphysAnalysisConfig()` | working copy |
| `SavedConfigStruct` | `struct` = `struct()` | last saved / opened state |
| `Applying` | `(1,1) logical` = `false` | applyConfig is pushing values (suppresses onConfigChanged) |
| `RecentConfigs` | `(1,:) string` = `string.empty(1,0)` |  |
| `ScriptFolder` | `(1,1) string` = `""` |  |
| `PreviewMaxMB` | `(1,1) double` = `500` | larger signal extracts are previewed only on request |
| `Runner` | = `[]` | the EphysAnalysisRunner (rebuilt by Scan; owns the caches) |
| `ScannedSource` | `struct` = `struct()` | Config.Source when the runner last scanned |
| `ActiveIdx` | `(1,1) double` = `0` | the active dataset (index into Runner.Outputs) |
| `Ticked` | `(1,:) logical` = `logical.empty(1, 0)` | datasets ticked to run |
| `SelectedPlot` | `(1,1) double` = `0` | the plot in the editor (index into Config.Plots) |
| `PreviewResult` | = `[]` | last preview's result |
| `PreviewPage` | `(1,1) double` = `1` |  |
| `PreviewPages` | `(1,1) double` = `1` |  |
| `PreviewSeconds` | `(1,1) double` = `Inf` | time the last preview took (auto-preview under 2 s) |
| `Running` | `(1,1) logical` = `false` |  |
| `LastReportFiles` | `(1,:) string` = `string.empty(1,0)` |  |
| `LastExportFolder` | `(1,1) string` = `""` |  |

**Constants**

| Property | Type / default | Description |
| --- | --- | --- |
| `PrefGroup` | = `'EphysAnalysisApp'` |  |
| `WikiURL` | = `"https://github.com/dstolz/ephys_analysis/wiki"` |  |
| `AutoPreviewSeconds` | = `2` |  |

#### Methods, by group

Every method is public unless marked. The constructor is defined in the class file; every other method in its own file under `@EphysAnalysisApp/`.

**Constructor**

| Method | Description |
| --- | --- |
| `obj = EphysAnalysisApp(source, opts)` | Build the app; open SOURCE (config, project root or output folder). |

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `source` | `(1,1) string` | `""` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `OutputRoot` | `(1,1) string` | `""` |  |
| `NamePattern` | `(1,1) string` | `""` |  |
| `Recordings` | `(1,1) string` | `""` |  |
| `Datasets` | `(1,:) string` | `string.empty(1,0)` |  |

**UI construction**

| Method | Description |
| --- | --- |
| [`buildUI(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/buildUI.m) | The figure, menus, the five tabs and the status bar; every button |
| [`buildMenus(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/buildMenus.m) | File and Help menus. |
| [`buildDataTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/buildDataTab.m) | Config name, where the datasets are, the datasets table and the active dataset. |
| [`buildAlignTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/buildAlignTab.m) | The config's Defaults (event, window, selection) and a live epoch count. |
| [`buildPlotsTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/buildPlotsTab.m) | Plot list, plot editor (collapsible sections) and the preview. |
| [`buildExportTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/buildExportTab.m) | Export and Report sections; Validate, Plan, Run, results. |
| [`buildLogTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/buildLogTab.m) | What the runner and the app reported, one line each. |
| [`C = buildAlignControls(obj, parents, changed)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/buildAlignControls.m) | Event-reference, window and trial-selection controls in three containers. |
| [`applyAlignControls(~, C, ref, win, sel)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/applyAlignControls.m) | Show an event reference, window and selection in a control set. |
| [`[ref, win, sel] = gatherAlignControls(~, C, ref, win, sel)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/gatherAlignControls.m) | The event reference, window and selection a control set shows. |
| [`fillAlignItems(obj, C)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/fillAlignItems.m) | List the active dataset's lines and trial parameters in a control set. |

**Config model**

| Method | Description |
| --- | --- |
| [`cfg = gatherConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/gatherConfig.m) | The config the controls show: name, Source, Defaults, the edited plot, Export, Report. |
| [`applyConfig(obj, cfg, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/applyConfig.m) | Show a config in every control (MarkSaved=true: it is the saved state). |
| [`onConfigChanged(obj, what)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onConfigChanged.m) | A control changed: re-gather the config and refresh what depends on it. |
| [`updateTitle(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/updateTitle.m) | Figure title: app, config name, file, and "\*" while unsaved. |
| [`ok = confirmDiscard(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/confirmDiscard.m) | Ask Save / Discard / Cancel when the config has unsaved changes. |
| [`S = gatherSourceSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/gatherSourceSection.m) | Config Source from the Data tab. |
| [`applySourceSection(obj, S)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/applySourceSection.m) | Show config Source on the Data tab. |
| [`syncSourceEnable(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/syncSourceEnable.m) | Project fields for a project source, the folder list for folders. |
| [`X = gatherExportSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/gatherExportSection.m) | Config Export from the Export tab. |
| [`applyExportSection(obj, X)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/applyExportSection.m) | Show config Export on the Export tab. |
| [`P = gatherReportSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/gatherReportSection.m) | Config Report from the Export tab. |
| [`applyReportSection(obj, P)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/applyReportSection.m) | Show config Report on the Export tab. |
| [`p = gatherPlotEditor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/gatherPlotEditor.m) | The selected plot as the editor shows it (normalized). |
| [`applyPlotEditor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/applyPlotEditor.m) | Show the selected plot in the editor (items follow its kind). |
| [`applyPlotEditorDefaults(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/applyPlotEditorDefaults.m) | Show the Defaults in the plot's alignment panels that use them. |
| [`syncPlotEditor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/syncPlotEditor.m) | Show, enable and list the plot editor's rows for the selected plot. |
| [`layoutPlotEditor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/layoutPlotEditor.m) | Pack the plot editor's shown sections to the top and size them. |
| [`refreshPlotList(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/refreshPlotList.m) | The plot list: "&lt;id&gt;  (&lt;kind&gt;)", disabled plots marked "(off)". |

**File menu**

| Method | Description |
| --- | --- |
| [`onNewConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onNewConfig.m) | Start from a default config (asks to save unsaved changes). |
| [`onOpenConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onOpenConfig.m) | Pick an analysis config JSON and open it. |
| [`ok = openConfigFile(obj, file)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/openConfigFile.m) | Load an analysis config JSON (no save prompt) and scan its source. |
| [`ok = onSaveConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onSaveConfig.m) | Save the working config to its file (Save As when it has none). |
| [`ok = onSaveConfigAs(obj, file)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onSaveConfigAs.m) | Save the working config to a file picked (or given as FILE). |
| [`addRecentConfig(obj, file)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/addRecentConfig.m) | Put FILE at the top of the recent list and rebuild the menu. |
| [`refreshRecentMenu(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/refreshRecentMenu.m) | Rebuild File &gt; Open recent from RecentConfigs (files that still exist). |
| [`onGenerateScript(obj, kind, file)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onGenerateScript.m) | Write a compact or standalone script for the working config. |
| [`onOpenPipelineApp(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onOpenPipelineApp.m) | Launch EphysPipelineApp (the pipeline GUI). |
| [`openSource(obj, source, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/openSource.m) | Open what the app was launched with: a config, a project root or an output folder. |
| [`p = defaultConfigFolder(~)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/defaultConfigFolder.m) | Where analysis configs are offered by default: analysis/analysis_configs. |

**Data tab**

| Method | Description |
| --- | --- |
| [`onSourceModeChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onSourceModeChanged.m) | Project root or output folders: enable the matching fields. |
| [`onBrowseRoot(obj, which)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onBrowseRoot.m) | Pick the project root ("root") or the output root ("output"). |
| [`onAddFolder(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onAddFolder.m) | Add a dataset output folder to the folder list. |
| [`onScan(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onScan.m) | Find the datasets (a new EphysAnalysisRunner) and list them. |
| [`refreshDatasetsTable(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/refreshDatasetsTable.m) | One row per dataset: Run tick and what it holds. |
| [`onDatasetsTableEdited(obj, ~)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onDatasetsTableEdited.m) | A Run tick changed: the datasets a run (and, in project mode, the config) uses. |
| [`onDatasetCellSelection(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onDatasetCellSelection.m) | A click on a datasets-table row (not its Run box) makes it active. |
| [`selectDataset(obj, idx)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/selectDataset.m) | Make dataset IDX the active one: load its source and refresh what shows it. |
| [`refreshDatasetInfo(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/refreshDatasetInfo.m) | The Data tab's panes for the active dataset. |
| [`idx = tickedDatasetIndices(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/tickedDatasetIndices.m) | The datasets ticked to run (indices into the runner's datasets). |

**Alignment tab**

| Method | Description |
| --- | --- |
| [`refreshAlignPreview(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/refreshAlignPreview.m) | Epochs the Defaults give on the active dataset: count, groups, trials. |
| [`onFilterHelp(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFilterHelp.m) | What a trial filter can use: the columns, the response words, the functions. |

**Plots tab**

| Method | Description |
| --- | --- |
| [`onAddPlot(obj, kind)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onAddPlot.m) | Add a plot of KIND (a kind name, or a partial plot struct) and edit it. |
| [`onRemovePlot(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onRemovePlot.m) | Remove the selected plot. |
| [`onDuplicatePlot(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onDuplicatePlot.m) | Copy the selected plot under a new id, right after it. |
| [`onMovePlot(obj, step)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onMovePlot.m) | Move the selected plot up (-1) or down (+1) the list (the run and report order). |
| [`onPlotSelected(obj, k)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onPlotSelected.m) | Edit plot K (its edits so far are already in the config). |
| [`onPlotSectionToggled(obj, name)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onPlotSectionToggled.m) | Collapse the plot editor's section NAME, or expand it again. |
| [`onPlotAlignEdited(obj, part)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onPlotAlignEdited.m) | A value of the plot's event reference, window or selection was edited. |
| [`onPlotDefaultToggled(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onPlotDefaultToggled.m) | A "Use default" box of the plot's event, window or selection was toggled. |
| [`refreshPreview(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/refreshPreview.m) | Compute and draw the selected plot on the active dataset. |
| [`onPreviewPage(obj, step)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onPreviewPage.m) | Show the previous (-1) or next (+1) page of the preview (no recompute). |
| [`rememberAesthetics(obj, id, rules)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/rememberAesthetics.m) | Keep the aesthetics editor's rules with plot ID (its aesthetics field). |
| [`onAutoPreviewToggled(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onAutoPreviewToggled.m) | Auto-preview on: draw now. |
| [`autoPreview(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/autoPreview.m) | Redraw the preview when the Plots tab shows, Auto is on and the last one was quick. |

**Export tab**

| Method | Description |
| --- | --- |
| [`issues = onValidate(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onValidate.m) | Check the working config and list its problems. |
| [`T = onPlan(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onPlan.m) | Which plot runs on which ticked dataset, and why one is skipped (EphysAnalysisRunner.plan). |
| [`R = onRunExport(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onRunExport.m) | Run the enabled plots on the ticked datasets: figures and report. |
| [`onCancelRun(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onCancelRun.m) | Stop a run before its next plot. |
| [`onOpenReport(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onOpenReport.m) | Open the last run's report (the HTML one when there is one). |
| [`onOpenExportFolder(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onOpenExportFolder.m) | Open the first dataset's figure folder of the last run. |

**App-wide**

| Method | Description |
| --- | --- |
| [`loadPreferences(obj, openLast)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/loadPreferences.m) | Restore the app's preferences; OPENLAST: reopen the last config. |
| [`savePreferences(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/savePreferences.m) | Persist the app's preferences (not the config; see loadPreferences). |
| [`onClose(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onClose.m) | Ask about unsaved changes, stop a run, save the preferences, close. |
| [`setStatus(obj, message)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/setStatus.m) | Show MESSAGE in the status bar. |
| [`log(obj, message)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/log.m) | Add a time-stamped line to the Log tab (the last 2000 lines are kept). |
| [`selectTab(obj, tab)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/selectTab.m) | Switch to TAB from code (setting SelectedTab fires no callback; this does). |
| [`onTabChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onTabChanged.m) | Refresh what the shown tab draws; a hint in the status bar. |
| [`url = helpURL(obj, page)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/helpURL.m) | Address of a wiki page (EphysAnalysisApp.WikiURL); "tab" = the shown tab's section. |
| [`onHelp(obj, page)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onHelp.m) | Open a wiki page (helpURL) in the system browser. |
