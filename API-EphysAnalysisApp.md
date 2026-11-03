`EphysAnalysisApp` is the quick-look analysis GUI: it edits one [`EphysAnalysisConfig`](API-EphysAnalysisConfig) and draws it with an [`EphysAnalysisRunner`](API-EphysAnalysisRunner). It computes nothing itself: previews, plans and runs all go through the runner (`computeFigure`, `computeSessionFigure`, `computeProbeFigure`, `plan`, `run`), so what the app shows is what a generated script writes. A *figure* is a grid of panels (raster, PSTH, signal traces, heat map, probe map, ...) drawn for one unit, one channel or the dataset, and generated for every observation of the ticked datasets, or once across several datasets.

Source: [analysis/@EphysAnalysisApp/EphysAnalysisApp.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/EphysAnalysisApp.m), with one file per method in the same folder. The user guide is [Analysis app](Analysis-App).

<!-- toc -->
**Contents**

- [Opening it](#opening-it)
- [Tabs](#tabs)
- [The config model](#the-config-model)
- [Preferences](#preferences)
- [Tests](#tests)
- [Reference](#reference)

<!-- /toc -->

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

`openSource(source, ...)` decides what `source` is. `OutputRoot`, `NamePattern` and `Recordings` (the Open Ephys recording mode) fill the Data tab's project settings; `Datasets` ticks only those datasets (the config's selection). The [pipeline app](API-EphysPipelineApp) opens this one from **File → Open analysis app...** and from its Project tab's Tools panel (the ticked datasets), and this app's **File → Open pipeline app** (`onOpenPipelineApp`) goes the other way.

## Tabs

| Tab | Holds |
| --- | --- |
| Data | where the datasets are: a pipeline project (root + output root) or a list of output folders; **Scan**; a table of what each dataset holds (signals, units, detections, behavior, trials, pairing, tags), with the filter, favorites (★) and notes (✎); the active dataset's files, digital lines, behavior and units |
| Alignment | the config's `Defaults`: the event reference (any digital line or `Trial`; onset / offset; first / last / all / nth; an event sequence; trial or recording scope), the epoch window (fixed, or between the event and a stop event) and the trial selection (filter, response words, pairing flags, up to two `groupBy` parameters), with a live count of epochs and groups on the active dataset (and of those dropped for touching an artifact period) |
| Figures | the config's `Figures`: a tree of figures (add, duplicate, reorder, enable, apply a [figure template](API-FigureTemplate)), an editor for the selected figure and its panels (observe, the figure's own event / window / selection, panel options and layers, the grid, text notes and overlays, appearance, sessions and probe layout), and a preview of one observation (auto-preview while a preview takes under `FigureAutoPreviewSeconds` = 2 s), whose right-click **Edit aesthetics...** opens `PlotAestheticsDialog` |
| Export | figure formats, folder and file-name pattern, the report (HTML / PDF / both), **Validate**, **Plan**, **Run** over the ticked datasets (cancelable), results, open the report or the folder |
| Log | what the runner reported |

The File menu has New / Open / Open recent / Save / Save As / Generate selected figure (Ctrl+G) / Generate script (compact \| standalone, through [`EphysAnalysisScript`](API-EphysAnalysisScript)) / Open pipeline app / Close. The Edit menu has Undo and Redo of the figure editor's edits, and the Design menu the [plot designs](API-PlotDesign). The Help menu opens the wiki page of the tab shown (`WikiURL`, `helpURL`: the tabs' headings of [Analysis app](Analysis-App)), the documentation home, the analysis quick start, [Analysis configs](Analysis-Configs) and About (`showAbout`).

## The config model

As in the pipeline app, every tab has a `gather…` / `apply…` pair: `gatherConfig` builds the config from the controls, `applyConfig` pushes one into them, and `onConfigChanged` re-gathers after an edit and marks the title with `*` while there are unsaved changes (`confirmDiscard` asks before they are lost). The Alignment controls are built by `buildAlignControls` (shared with the [dataset browser](API-DatasetBrowser)) and reused by the figure editor for a figure's or panel's own event, window and selection.

## Preferences

Group `EphysAnalysisApp` (`PrefGroup`), kept through [`AppPrefs`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/AppPrefs.m) (a temporary file during the tests): `FigurePosition`, `LastConfigFile`, `RecentConfigs`, `ScriptFolder`, `PreviewMaxMB` (signal previews of larger extracts wait for the **Preview** button), `FigureAutoPreview`, the figure tree's grouping and collapsed groups, and the figure editor's collapsed sections. The aesthetics editor, the plot designs, the figure templates and the data tips keep groups of their own (`PlotAesthetics`, `PlotAestheticsDialog`, `PlotDesign`, `FigureTemplate`, `FigureDataTips`). The config itself is never a preference.

## Tests

[`test_EphysAnalysisApp.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/test_EphysAnalysisApp.m) drives the app headlessly on a fixture; [`test_PlotAesthetics.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/test_PlotAesthetics.m) covers the aesthetics editor.

## Reference

Properties and methods grouped as they are declared in the class file.

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [analysis/@EphysAnalysisApp/EphysAnalysisApp.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/EphysAnalysisApp.m)

#### Properties, by group

UI handles are listed by name; their types are `matlab.ui.*` components. State properties carry a description.

**Figure and tabs**

`Fig`, `Tabs`, `TabData`, `TabAlign`, `TabFigures`, `TabExport`, `TabLog`, `FileMenu`, `RecentMenu`, `EditMenu`, `DesignMenu`, `HelpMenu`, `StatusBar`

| Property | Type / default | Description |
| --- | --- | --- |
| `GenerateFigureMenu` | `matlab.ui.container.Menu` | "Generate selected figure" (Ctrl+G: onGenerateFigure); off with no figure or while a run goes |
| `UndoMenu` | `matlab.ui.container.Menu` | "Undo &lt;edit&gt;" (refreshEditMenu) |
| `RedoMenu` | `matlab.ui.container.Menu` | "Redo &lt;edit&gt;" |
| `ApplyMenu` | `matlab.ui.container.Menu` | "Apply last change to figures..." (onApplyToFigures; refreshEditMenu) |
| `RunStrip` | `struct` = `struct()` | a run's progress in the status bar: Host (its grid), Track, Bar (the fill's two columns), Cancel (onRunExport) |

**Toolbar (buildToolbar): the most used commands**

`Toolbar`, `ToolbarRedoTool`

| Property | Type / default | Description |
| --- | --- | --- |
| `ToolbarValidateTool` | `matlab.ui.container.toolbar.PushTool` | off while a run goes |
| `ToolbarPlanTool` | `matlab.ui.container.toolbar.PushTool` | off while a run goes |
| `ToolbarRunTool` | `matlab.ui.container.toolbar.PushTool` | off while a run goes |
| `ToolbarCancelTool` | `matlab.ui.container.toolbar.PushTool` | on only while a run goes |
| `ToolbarReportTool` | `matlab.ui.container.toolbar.PushTool` | on once a run wrote a report |
| `ToolbarUndoTool` | `matlab.ui.container.toolbar.PushTool` | Undo / Redo as the Edit menu's (refreshEditMenu) |
| `ToolbarFolderTool` | `matlab.ui.container.toolbar.PushTool` | on once a run wrote figures |

**Data tab**

`ConfigNameField`, `ConfigDescField`, `SourceModeDropDown`, `RootField`, `BrowseRootButton`, `OutputRootField`, `BrowseOutputButton`, `NamePatternField`, `FoldersArea`, `AddFolderButton`, `ScanButton`, `ScanLabel`, `DatasetsTable`, `InventoryTable`, `LinesTable`, `BehaviorLabel`, `ParamsTable`, `UnitsTable`, `MemoryLabel`

| Property | Type / default | Description |
| --- | --- | --- |
| `RecordingsDropDown` | `matlab.ui.control.DropDown` | Source.Recordings (Open Ephys recording mode) |
| `SubjectFilterDropDown` | `matlab.ui.control.DropDown` | editable: '(any)', a subject, or several typed, comma-separated (* ? wildcards) |
| `NotSubjectFilterDropDown` | `matlab.ui.control.DropDown` | editable, as Subject: the subjects to leave out |
| `SearchFilterField` | `matlab.ui.control.EditField` | words that must all appear in the name, key, subject or tags |
| `TagFilterDropDown` | `matlab.ui.control.DropDown` | editable: '(any)', a tag, or several typed, comma-separated |
| `TagFilterModeDropDown` | `matlab.ui.control.DropDown` | ItemsData "any" \| "all": of the tags picked |
| `NotTagFilterDropDown` | `matlab.ui.control.DropDown` | editable, as Tags: leave out the datasets holding any of these |
| `TickShownButton` | `matlab.ui.control.Button` | Tick shown only (onTickDatasets "shown") |
| `UntickAllButton` | `matlab.ui.control.Button` | Untick all (onTickDatasets "none") |
| `FilterLabel` | `matlab.ui.control.Label` | "showing k of n (m ticked hidden)" while a filter is on |

**Alignment tab (Config.Defaults)**

`AlignDatasetDropDown`, `AlignSummaryLabel`, `AlignAxes`, `AlignTrialsTable`

| Property | Type / default | Description |
| --- | --- | --- |
| `AlignDatasetStar` | `matlab.ui.control.StateButton` | stars the active dataset (starButton) |
| `AlignDatasetNote` | `matlab.ui.control.Button` | the active dataset's note (noteButton) |
| `AlignFavorites` | `struct` = `struct()` | the Favorites row: Grid, Filter, DropDown (buildFavorites) |
| `AlignControls` | `struct` = `struct()` | buildAlignControls handles |
| `AlignEpochDiagram` | = `[]` | the epoch diagram of the Defaults, right of the count (EpochDiagram, refreshAlignPreview) |
| `AlignBarsExcluded` | `matlab.ui.control.CheckBox` | off: the bars leave out what Pairing and Artifacts exclude; on: stack it on |
| `SequenceDialog` | `matlab.ui.Figure` = `matlab.ui.Figure.empty` | the Event sequence window (editSequence), when open |

**Figures tab (buildFiguresTab)**

`AddFigureButton`, `RemoveFigureButton`, `DuplicateFigureButton`, `UpFigureButton`, `DownFigureButton`, `FigureObsPrevButton`, `FigureObsNextButton`, `FigurePreviewButton`, `FigurePreviewLabel`

| Property | Type / default | Description |
| --- | --- | --- |
| `FiguresTree` | `matlab.ui.container.Tree` | the figures under groups (figureGroups); a figure's node holds its index in NodeData |
| `FigureGroupDropDown` | `matlab.ui.control.DropDown` | how the tree groups: what it observes, status, none |
| `AddStarterButton` | `matlab.ui.control.Button` | Add Raster + PSTH: the ready-made starter figure (onAddFigure("rasterPsth")) |
| `CopyFigureButton` | `matlab.ui.control.Button` | Copy settings...: a figure's settings onto other figures or into a design (onCopyFigureSettings) |
| `FigureEditorPanel` | `matlab.ui.container.Panel` | the editor's panel (its title names the figure) |
| `FigureEditorGrid` | `matlab.ui.container.GridLayout` | the editor's column of sections |
| `FigureSections` | `struct` = `struct([])` | the editor's sections (formSection), top to bottom |
| `FigureSupers` | `struct` = `struct([])` | the editor's supersections: Name, Title, Sections, Header, Expanded, Key |
| `FigureSearchField` | `matlab.ui.control.EditField` | Find a setting (Ctrl+F): over every row's label (onFigureSearch) |
| `FigureSearchList` | `matlab.ui.control.ListBox` | its matches, "Supersection &gt; Section &gt; Row"; ItemsData = index rows |
| `FigureKeysButton` | `matlab.ui.control.Button` | "?": the Figures tab's keys (onFigureKeys) |
| `FigureEditor` | `struct` = `struct()` | figure-editor controls by field |
| `FigureAlignControls` | `struct` = `struct()` | the figure's event / window / selection (buildAlignControls) |
| `PanelAlignControls` | `struct` = `struct()` | the selected panel's own event / window (buildAlignControls; its selection hidden) |
| `FigureSchematic` | `matlab.ui.control.UIAxes` | the arrangement's schematic (drawFigureSchematic) |
| `FiguresDatasetDropDown` | `matlab.ui.control.DropDown` | the active dataset (as on the other tabs) |
| `FigureObservationDropDown` | `matlab.ui.control.DropDown` | the observation previewed; ItemsData = row of FigureObservations |
| `FiguresDatasetStar` | `matlab.ui.control.StateButton` | stars the active dataset (starButton) |
| `FigureObservationStar` | `matlab.ui.control.StateButton` | stars the observation previewed: its unit, channel or the dataset |
| `FiguresDatasetNote` | `matlab.ui.control.Button` | the active dataset's note (noteButton) |
| `FigureObservationNote` | `matlab.ui.control.Button` | the note on the observation previewed: its unit, channel or the dataset |
| `FigureFavorites` | `struct` = `struct()` | the Favorites row: Grid, Filter, DropDown (buildFavorites) |
| `FigureRedrawAllButton` | `matlab.ui.control.Button` | Redraw All: every enabled figure's preview drawn again where out of date (onRedrawAllFigures) |
| `FigureExportPreviewColumnButton` | `matlab.ui.control.Button` | Export preview in the column of buttons, as FigureExportPreviewButton (onExportPreview) |
| `FigureOpenButton` | `matlab.ui.control.Button` | Open in window: the figure as previewed in a figure() of its own (onOpenFigureWindow) |
| `FigureCodeButton` | `matlab.ui.control.Button` | Export code: the code behind the preview (its data in its epochs, the drawing), in the editor (onFigureCode) |
| `FigureExportPreviewButton` | `matlab.ui.control.Button` | Export preview under the preview: the observation picked written as a run writes it (onExportPreview) |
| `FigureAutoCheckBox` | `matlab.ui.control.CheckBox` | auto-preview (pref FigureAutoPreview, on by default) |
| `DesignDropDown` | `matlab.ui.control.DropDown` | the design every figure is drawn in (PlotDesign; also the Design menu) |
| `SaveDesignButton` | `matlab.ui.control.Button` | Save look as design...: the figure preview's look (onSaveDesign) |
| `FigureTemplateDropDown` | `matlab.ui.control.DropDown` | your figure templates (FigureTemplate.list; refreshTemplates), above the preview |
| `FigureTemplateApplyButton` | `matlab.ui.control.Button` | Apply...: the template into figures picked, or as a new one (onApplyTemplate) |
| `FigureTemplateSaveButton` | `matlab.ui.control.Button` | Save as...: the figure shown as a new template (onFigureTemplate "save") |
| `FigureTemplateUpdateButton` | `matlab.ui.control.Button` | Update: the template picked from the figure shown ("update") |
| `FigureTemplateRemoveButton` | `matlab.ui.control.Button` | Remove: the template picked ("remove") |
| `FigureTemplateImportButton` | `matlab.ui.control.Button` | Import...: template files into your folder ("import") |
| `FigureTemplateExportButton` | `matlab.ui.control.Button` | Export...: the template picked to a file ("export") |
| `FigureTemplateIssueLink` | `matlab.ui.control.Hyperlink` | Report issue: a GitHub issue about templates ("issue") |
| `FigureApplyLastButton` | `matlab.ui.control.Button` | Apply last change...: as Edit &gt; Apply last change to figures (refreshEditMenu) |
| `FigurePreviewPanel` | `matlab.ui.container.Panel` | the shown figure's own preview container (syncFigureView: one per figure, in FigurePreviewHost) |
| `FigurePreviewHost` | `matlab.ui.container.Panel` | the preview's cell: every figure's container stacked in it (fitFigureViews: shaped like its figure's export page), the shown one visible |
| `FigurePreviewBadge` | `struct` = `struct()` | the figure preview's state badge: Grid, Icon, Text (setFigurePreviewState) |
| `FigureCancelButton` | `matlab.ui.control.Button` | the busy card's Cancel while the figure preview computes (else empty) |
| `FigureSessionDropDown` | `matlab.ui.control.DropDown` | "Figure:" under the preview: which of a session figure's figures (facet / group) is drawn |

**Export tab**

`ValidateButton`, `PlanButton`, `RunButton`, `CancelButton`, `OpenReportButton`, `OpenFolderButton`, `IssuesTable`, `ResultsTable`, `RunLabel`

| Property | Type / default | Description |
| --- | --- | --- |
| `ExportControls` | `struct` = `struct()` |  |
| `ReportControls` | `struct` = `struct()` |  |
| `TestReportButton` | `matlab.ui.control.Button` | Test report: every enabled figure for the Figures tab's observation and the dataset, a temporary HTML report (onTestReport) |
| `WorkersSpinner` | `matlab.ui.control.Spinner` | the process workers a run draws its pages on (EphysAnalysisRunner.Workers; preference ReportWorkers) |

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
| `Splash` | `AppSplash` = `AppSplash.empty` | the startup window (AppSplash; isActive while the app starts, closed once it shows) |
| `Runner` | = `[]` | the EphysAnalysisRunner (rebuilt by Scan; owns the caches) |
| `ScannedSource` | `struct` = `struct()` | Config.Source when the runner last scanned |
| `ActiveIdx` | `(1,1) double` = `0` | the active dataset (index into Runner.Outputs) |
| `Ticked` | `(1,:) logical` = `logical.empty(1, 0)` | datasets ticked to run |
| `DatasetsSort` | `(1,1) struct` = `TableSort.none()` | the datasets table's header click (a TableSort state), kept as it is filled again |
| `HoldDatasetViews` | `(1,1) logical` = `false` | onScan: refreshDatasetsTable and refreshDatasetLabels do nothing (onScan fills both once, after the stars and notes) |
| `Favorites` | = `[]` | the scanned datasets' stars: a DatasetFavorites each, in Runner order (read on Scan) |
| `FavoriteEntries` | = `[]` | the Favorites drop-downs' entries: table dataset, level, id, label (refreshFavorites) |
| `Notes` | = `[]` | the scanned datasets' notes: a DatasetNotes each, in Runner order (read on Scan) |
| `NotePadWindow` | = `[]` | the notepad (NotePad), while open (openNotePad) |
| `NotePadFollows` | `(1,1) string` = `""` | what the notepad follows: "dataset" (the active one), "observation" (the one picked), "" (the note it was opened on) |
| `NoteSearchWindow` | = `[]` | the Search notes window (NoteSearch), while open (onSearchNotes) |
| `DatasetUnits` | = `[]` | sorted units per dataset, read when it is opened: containers.Map, "&lt;key&gt;\|&lt;sort folder&gt;" -&gt; table unitId, class, channel, depth (refreshDatasetLabels; labels the Favorites) |
| `EpochDiagramWindow` | = `[]` | the EpochDiagram window of the Figures tab's figure, while open (onShowEpochs) |
| `ExportPreviewWindow` | = `[]` | the Export preview window, while open (onExportPreview) |
| `ExportPreviewFolder` | `(1,1) string` = `string(fullfile(tempdir, "ephys_export_preview"))` | where Export preview writes (emptied each time; tests move it) |
| `Running` | `(1,1) logical` = `false` |  |
| `FigureRedrawing` | `(1,1) logical` = `false` | Redraw All goes (onRedrawAllFigures): the toolbar's Cancel stops it |
| `FigureRedrawCanceled` | `(1,1) logical` = `false` | ... and Cancel was pressed (onCancelRun): it stops after the figure drawing |
| `LastReportFiles` | `(1,:) string` = `string.empty(1,0)` |  |
| `LastExportFolder` | `(1,1) string` = `""` |  |
| `SelectedFigure` | `(1,1) double` = `0` | the figure in the editor (index into Config.Figures), the one previewed |
| `SelectedPanel` | `(1,1) double` = `0` | its panel in the editor (index into its panels; 0 = none) |
| `SelectedLayer` | `(1,1) double` = `0` | that panel's layer in the editor (index into its layers; 0 = none) |
| `FigureObservations` | = `[]` | the picker's observations: figureObservations' table on the active dataset |
| `FigureObservation` | = `[]` | the observation each figure last showed: containers.Map, figure id -&gt; its label |
| `FigureIdRenames` | = `[]` | figures renamed (an automatic id that followed an edit): containers.Map, old id -&gt; new (trackFigureIds) |
| `FigurePreviewResult` | = `[]` | the shown figure's last preview result (computeFigure's F) |
| `FigurePreviewDrawn` | = `[]` | what the shown figure's preview was drawn from (figureViewKey), once drawn |
| `FigurePreviewSeconds` | `(1,1) double` = `0` | time the shown figure's last preview took (auto-preview under AutoPreviewSeconds) |
| `FigureViews` | `struct` = `struct([])` | one preview container per figure kept (syncFigureView): Id, Panel, State, Result, Drawn, Seconds, Sessions, Label, Used; "" = none selected |
| `FigureViewId` | `(1,1) string` = `""` | the figure whose container shows: its State, Result, ... are the FigurePreview* properties meanwhile |
| `FigureViewTick` | `(1,1) double` = `0` | counts the containers shown (FigureViews.Used: the least recently used goes over MaxFigureViews) |
| `FigurePreviewGeneration` | `(1,1) double` = `0` | a scan adds one: every preview drawn before is out of date (figureViewKey) |
| `FigureTreeMarks` | = `[]` | the figure tree's marks as applied (markFigureTree): nodes, look, current |
| `FigureEditorStates` | = `[]` | the editor as each figure left it: containers.Map, figure id -&gt; its sections, scroll, panel and layer (saveFigureEditorState) |
| `FigurePickers` | = `[]` | each figure's last observation list: containers.Map, figure id -&gt; the picker's items, key and table (keepFigurePicker) |
| `FigurePreviewWarm` | `(1,1) logical` = `false` | a figure was drawn already: the first one's time (graphics loading) is not counted |
| `FigureAutoPreviewSeconds` | `(1,1) double` = `2` | edits redraw the figure preview while the last one took under this (AutoPreviewSeconds; tests raise it) |
| `FigurePreviewState` | `(1,1) string` = `"idle"` | what the figure preview's badge says (setFigurePreviewState) |
| `FigurePreviewRedo` | `(1,1) logical` = `false` | an edit or a Preview press came in while one computed: it ends Out of date |
| `FigureAddSource` | `(1,1) string` = `"units"` | the source Add layer adds, when the panel's type draws it |
| `FigureSessionResults` | = `[]` | a session figure's last preview: struct(res (figureSessionCompute's RES), spec, what, label, seconds) |
| `FigureProbeTiles` | = `[]` | a probe figure's tiles on the active dataset, counted once per key (private/probeTileCount: key, T, left, words) |
| `FigureGroupsCollapsed` | `(1,:) string` = `string.empty(1,0)` | keys of the figure tree's groups the user collapsed |
| `FigureDrag` | = `[]` | a panel dragged in the schematic (onSchematicPress): its state, else [] |
| `FigureSearchIndex` | `struct` = `struct([])` | the editor's searchable rows, as built (figureSearchIndex) |
| `FigureSearchState` | `(1,1) string` = `""` | "typing" (the search field), "list" (its matches), "" (Enter, arrows and Escape are left alone) |
| `FigureFlash` | = `[]` | the row gotoFigureRow highlights: struct(handles, saved, timer), else [] |
| `FigurePanelMark` | = `[]` | the preview's outline of the selected panel (markFigurePanel): four strips, else [] |
| `FigurePanelMarkAxes` | = `[]` | the preview's axes its listeners follow (re-laid out on a resize) |
| `FigurePanelMarkListeners` | = `[]` | those listeners (Position PostSet) |
| `FigureFocusPane` | `(1,1) double` = `0` | the column F6 last went to: 1 the figure list, 2 the editor, 3 the preview |
| `FigureHistory` | `FigureEditHistory` = `FigureEditHistory()` | the figure editor's undo and redo (recordFigureEdit, onUndoRedo); cleared by another config |
| `CtrlHeld` | `(1,1) logical` = `false` | Ctrl (Cmd) is down (onKeyPress, onKeyRelease): an editor edit made with it opens Apply to figures (onApplyToFigures) |
| `ApplyTicked` | `(1,:) string` = `string.empty(1, 0)` | Apply to figures: the targets ticked when last shown ("&lt;figure id&gt;" or "&lt;figure id&gt;/&lt;panel id&gt;") |
| `ApplySeen` | `(1,:) string` = `string.empty(1, 0)` | ... and every target it has shown (one not seen yet is ticked) |
| `ApplyReplot` | `(1,1) logical` = `false` | ... and its "Replot the changed figures now" box |
| `CopyUnticked` | `(1,:) string` = `string.empty(1, 0)` | Copy settings: the settings left unticked last time (figureSettingItems' Generic keys; the rest start ticked) |
| `CopyTargets` | `(1,:) string` = `string.empty(1, 0)` | ... and the ids of the figures ticked to copy onto |
| `PanelOptions` | `(1,1) struct` = `struct()` | the panel options last set, by panel type (rememberPanelOptions): a new panel starts from them (a preference) |
| `ColorPicker` | `(1,1) function_handle` = `@uisetcolor` | the color fields' swatches' chooser, RGB = F(RGB0, TITLE) (colorSwatch); the tests replace it |

**Constants**

| Property | Type / default | Description |
| --- | --- | --- |
| `PrefGroup` | = `'EphysAnalysisApp'` |  |
| `WikiURL` | = `"https://github.com/dstolz/ephys_analysis/wiki"` |  |
| `RepoURL` | = `"https://github.com/dstolz/ephys_analysis"` | the repository the issue items file against |
| `AutoPreviewSeconds` | = `2` |  |
| `MaxFigureViews` | = `8` | the figure previews kept drawn (syncFigureView): each holds its computed result and its graphics, so a switch back shows it at once; beyond this many the least recently shown one is dropped (drawn again when it is shown). |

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
| `Splash` | `(1,1) logical` | `~batchStartupOptionUsed()` | no one watches a -batch run |

**UI construction**

| Method | Description |
| --- | --- |
| [`buildUI(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/buildUI.m) | The figure, menus, toolbar, the five tabs and the status bar; every |
| [`buildMenus(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/buildMenus.m) | File, Edit, Design and Help menus. |
| [`buildToolbar(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/buildToolbar.m) | Toolbar under the menu bar: the app's most used commands as icons. |
| [`buildDataTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/buildDataTab.m) | Config name, where the datasets are, the datasets table and the active dataset. |
| [`buildAlignTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/buildAlignTab.m) | The config's Defaults (event, window, selection), a live epoch count and the epoch diagram. |
| [`buildExportTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/buildExportTab.m) | Export and Report sections; Validate, Plan, Test report, Run, results. |
| [`buildLogTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/buildLogTab.m) | What the runner and the app reported, one line each. |
| [`C = buildAlignControls(obj, parents, changed)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/buildAlignControls.m) | Event-reference, window and trial-selection controls in three containers. |
| [`applyAlignControls(obj, C, ref, win, sel)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/applyAlignControls.m) | Show an event reference, window and selection in a control set. |
| [`fillAlignItems(obj, C)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/fillAlignItems.m) | List the active dataset's lines and trial parameters in a control set (AlignControls.fillItems). |
| [`editSequence(obj, holder, lineCtl, edgeCtl, done)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/editSequence.m) | Edit an event sequence in a window of its own. |

**Config model**

| Method | Description |
| --- | --- |
| [`cfg = gatherConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/gatherConfig.m) | The config the controls show: name, Source, Defaults, the edited figure, Export, Report. |
| [`applyConfig(obj, cfg, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/applyConfig.m) | Show a config in every control (MarkSaved=true: it is the saved state). |
| [`onConfigChanged(obj, what, src)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onConfigChanged.m) | A control changed: re-gather the config and refresh what depends on it. |
| [`updateTitle(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/updateTitle.m) | Figure title: app, config name, file, and "\*" while unsaved. |
| [`onUndoRedo(obj, how)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onUndoRedo.m) | Edit &gt; Undo (Ctrl+Z) or Redo (Ctrl+Y, Ctrl+Shift+Z): the figure editor's last edit taken back, or done again. |
| [`ok = confirmDiscard(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/confirmDiscard.m) | Ask Save / Discard / Cancel when the config has unsaved changes. |
| [`S = gatherSourceSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/gatherSourceSection.m) | Config Source from the Data tab. |
| [`applySourceSection(obj, S)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/applySourceSection.m) | Show config Source on the Data tab. |
| [`syncSourceEnable(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/syncSourceEnable.m) | Project fields for a project source, the folder list for folders. |
| [`X = gatherExportSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/gatherExportSection.m) | Config Export from the Export tab. |
| [`applyExportSection(obj, X)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/applyExportSection.m) | Show config Export on the Export tab. |
| [`P = gatherReportSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/gatherReportSection.m) | Config Report from the Export tab. |
| [`applyReportSection(obj, P)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/applyReportSection.m) | Show config Report on the Export tab. |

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
| [`refreshDatasetsTable(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/refreshDatasetsTable.m) | One row per dataset: Run tick, star and what it holds. |
| [`onDatasetsTableEdited(obj, ~)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onDatasetsTableEdited.m) | A Run tick changed: the datasets a run (and, in project mode, the config) uses; or a star (★). |
| [`onTickDatasets(obj, mode)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onTickDatasets.m) | Tick shown only / Untick all: set the Data tab's Run ticks from what the table shows. |
| [`onDatasetCellSelection(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onDatasetCellSelection.m) | A click on a datasets-table row (not its Run or ★ box, nor its ✎ cell) makes its dataset active. |
| [`onDatasetNoteClicked(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onDatasetNoteClicked.m) | A click on the Data tab's ✎ column: its dataset becomes the active one, and the notepad opens on it. |
| [`onDatasetsSorted(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onDatasetsSorted.m) | Remember a header click in the Data tab's datasets table. |
| [`clearDatasetsSort(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/clearDatasetsSort.m) | Forget the datasets table's sort: the rows come in the order the scan found them. |
| [`selectDataset(obj, idx)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/selectDataset.m) | Make dataset IDX the active one: load its source and refresh what shows it. |
| [`refreshDatasetInfo(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/refreshDatasetInfo.m) | The Data tab's panes for the active dataset. |
| [`idx = tickedDatasetIndices(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/tickedDatasetIndices.m) | The datasets ticked to run (indices into the runner's datasets). |

**Favorites (stars: DatasetFavorites)**

| Method | Description |
| --- | --- |
| [`refreshFavorites(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/refreshFavorites.m) | Show the stars everywhere: the Favorites lists, the star toggles and the ★ marks. |
| [`onStarToggled(obj, what, tf)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onStarToggled.m) | A star toggle pressed: star (TF true) or unstar the active dataset or the observation picked. |
| [`onFavoritePicked(obj, which)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFavoritePicked.m) | A favorite picked from a Favorites drop-down: go to it. |
| [`onFavoritesFilter(obj, which, text)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFavoritesFilter.m) | The Favorites filter typed in: narrow that tab's Favorites list to the entries holding every word of TEXT. |

**Notes (DatasetNotes; the notepad NotePad, the Search notes window NoteSearch)**

| Method | Description |
| --- | --- |
| [`refreshNotes(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/refreshNotes.m) | Show the notes everywhere: the Data tab's ✎ column, the ✎ marks, the note buttons and the search window. |
| [`onNoteButton(obj, what)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onNoteButton.m) | A note button pressed: the notepad on the active dataset (WHAT "dataset") or on the observation previewed ("observation"). |
| [`onSearchNotes(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onSearchNotes.m) | The Search notes window (toolbar): every note of the scanned datasets, searched as you type; Go to opens a note's dataset. |

**Alignment tab**

| Method | Description |
| --- | --- |
| [`refreshAlignPreview(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/refreshAlignPreview.m) | Epochs the Defaults give on the active dataset: count, groups, trials. |
| [`onFilterHelp(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFilterHelp.m) | What a trial filter can use: the active dataset's columns, the response words, the functions. |

**The epoch diagram window (figure editor; the Alignment tab's is refreshAlignPreview's)**

| Method | Description |
| --- | --- |
| [`onShowEpochs(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onShowEpochs.m) | Open the epoch diagram window: how the figure's epochs are cut. |
| [`refreshEpochDiagram(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/refreshEpochDiagram.m) | Redraw the epoch diagram window (onShowEpochs), if it is open. |

**Plot designs (Design menu, the Figures tab's Design row)**

| Method | Description |
| --- | --- |
| [`onDesignChosen(obj, name)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onDesignChosen.m) | Draw every figure in design NAME (the Design menu or the Figures tab's Design list). |
| [`onSaveDesign(obj, name, description)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onSaveDesign.m) | Keep the figure preview's look as a design of yours, and draw in it. |
| [`onImportDesign(obj, file)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onImportDesign.m) | Copy a design file into your designs folder and draw in it. |
| [`onDeleteDesign(obj, name, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onDeleteDesign.m) | Delete design NAME of yours, after asking (Confirm=false: without). |
| [`onDesignsFolder(obj, action, folder)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onDesignsFolder.m) | Your designs folder: "open" it, or "choose" another (FOLDER, else asked). |
| [`refreshDesigns(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/refreshDesigns.m) | The Design menu and the Figures tab's Design list, from PlotDesign.list. |

**Export tab**

| Method | Description |
| --- | --- |
| [`issues = onValidate(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onValidate.m) | Check the working config and list its problems. |
| [`T = onPlan(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onPlan.m) | Which figure runs on which ticked dataset, and why one is skipped (EphysAnalysisRunner.plan). |
| [`R = onRunExport(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onRunExport.m) | Run the enabled figures on the ticked datasets, then the session figures: figure files and report. |
| [`onCancelRun(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onCancelRun.m) | Stop a run (or a figure's Generate) before its next figure observation, or Redraw All. |
| [`onIssueActivated(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onIssueActivated.m) | A double click on a row of the Export tab's issues, plan or results table: go to what it is about. |
| [`onOpenReport(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onOpenReport.m) | Open the last run's report (the HTML one when there is one). |
| [`onOpenExportFolder(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onOpenExportFolder.m) | Open the first dataset's figure folder of the last run. |

**Figures tab**

| Method | Description |
| --- | --- |
| [`buildFiguresTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/buildFiguresTab.m) | The Figures tab: the figures, their editor with the arrangement's schematic, and the preview of one observation. |
| [`refreshFigureList(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/refreshFigureList.m) | The figure tree: the figures under groups, as Group by says. |
| [`onAddFigure(obj, template)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onAddFigure.m) | Add a figure, edit it and preview it: a blank one and the New panel window, or one from TEMPLATE. |
| [`onRemoveFigure(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onRemoveFigure.m) | Remove the selected figure; the one taking its place is selected and shown. |
| [`onDuplicateFigure(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onDuplicateFigure.m) | Copy the selected figure right after it, as "&lt;id&gt; (2)" (the next free number), and select the copy. |
| [`onMoveFigure(obj, step)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onMoveFigure.m) | Move the selected figure up (STEP -1) or down (+1) its group of the tree (the run order). |
| [`onFigureSelected(obj, k)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigureSelected.m) | Edit figure K (its edits so far are already in the config) and show its preview. |
| [`onCopyFigureSettings(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onCopyFigureSettings.m) | Copy a figure's settings, one by one, onto other figures or into a design. |
| [`onApplyToFigures(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onApplyToFigures.m) | Give an edit of one figure to other figures or panels, picked in a modal window. |
| [`refreshTemplates(obj, pick)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/refreshTemplates.m) | The Figures tab's Template list, from your templates folder (FigureTemplate.list). |
| [`onApplyTemplate(obj, name, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onApplyTemplate.m) | Copy a figure template's settings into figures picked in a window, or add it as a new figure. |
| [`onFigureTemplate(obj, action, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigureTemplate.m) | The Figures tab's template row: save, update, remove, import, export a template; report an issue. |
| [`applyFigureEditor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/applyFigureEditor.m) | Show the selected figure, its selected panel and that panel's selected layer in the editor. |
| [`fig = gatherFigureEditor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/gatherFigureEditor.m) | The selected figure as the editor shows it (normalized). |
| [`applyFigureEditorDefaults(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/applyFigureEditorDefaults.m) | Show the Defaults in the figure's alignment sections that use them, and the figure's in a panel that does. |
| [`syncFigureEditor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/syncFigureEditor.m) | Show, enable and list the figure editor's rows for the selected figure, panel and layer. |
| [`layoutFigureEditor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/layoutFigureEditor.m) | Pack the figure editor's shown sections, under their supersections' headers, to the top and size them. |
| [`onFigureSectionToggled(obj, name)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigureSectionToggled.m) | Collapse the figure editor's section NAME, or expand it again. |
| [`gotoFigureSection(obj, name)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/gotoFigureSection.m) | Go to the figure editor's section NAME: open it and its supersection if collapsed, scroll to it, focus its header. |
| [`onFigureSuperToggled(obj, name)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigureSuperToggled.m) | Collapse the figure editor's supersection NAME (every section under its header), or expand it again. |
| [`gotoFigureSuper(obj, name)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/gotoFigureSuper.m) | Go to the figure editor's supersection NAME: open it if collapsed, scroll to its header and focus it. |
| [`onFigureSearch(obj, text)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigureSearch.m) | List the figure editor's settings that match TEXT under the search field: "Supersection &gt; Section &gt; Row". |
| [`ok = gotoFigureRow(obj, i, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/gotoFigureRow.m) | Go to a setting the figure editor's search found: open its supersection and section, scroll to it, focus its control, highlight it. |
| [`ok = gotoFigureSetting(obj, id, role, panel)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/gotoFigureSetting.m) | Go to the figure editor's setting that controls a part of a drawn figure, and focus its control. |
| [`stepFigurePanel(obj, how)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/stepFigurePanel.m) | Select another panel of the selected figure: the next or previous one, or the one above, below, left or right. |
| [`markFigurePanel(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/markFigurePanel.m) | Outline the selected panel in the figure preview: a colored frame round its axes and their labels, in the preview only. |
| [`focusFigurePane(obj, step)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/focusFigurePane.m) | Put the keyboard focus in the Figures tab's next (STEP 1) or previous (STEP -1) column: the figure list, the editor, the preview's controls. |
| [`pressFigureButton(obj, key)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/pressFigureButton.m) | The key of one of the Figures tab's preview buttons: do what pressing it does. |
| [`w = onFigureKeys(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigureKeys.m) | A window listing every key of the Figures tab and the right-click menus: the "?" button over the editor, and Help &gt; Keyboard shortcuts and right-click menus. |
| [`onFigureAlignEdited(obj, part)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigureAlignEdited.m) | A value of the figure's event reference, window or selection was edited. |
| [`onFigureDefaultToggled(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigureDefaultToggled.m) | A "Use default" box of the figure's event, window or selection was toggled. |
| [`onPanelAlignEdited(obj, part)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onPanelAlignEdited.m) | A value of the selected panel's own event reference, window or trial selection was edited. |
| [`onPanelDefaultToggled(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onPanelDefaultToggled.m) | The "Same as the figure" box of the selected panel's alignment was toggled. |
| [`onPanelSelected(obj, k)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onPanelSelected.m) | Pick panel K of the selected figure (a click on its patch in the schematic): its rows fill the editor. |
| [`onNewPanel(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onNewPanel.m) | Add a panel to the selected figure: the one the New panel window describes, or the one OPTS do. |
| [`onRemovePanel(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onRemovePanel.m) | Remove the selected panel; the rows and columns no panel starts in any more go too (removePanel). |
| [`onMovePanel(obj, direction)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onMovePanel.m) | Swap the selected panel with its same-shaped neighbor "up", "down", "left" or "right" (movePanel). |
| [`onPanelTypeChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onPanelTypeChanged.m) | The selected panel takes the type picked in the Panel section. |
| [`onResetPanelOptions(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onResetPanelOptions.m) | Edit &gt; Reset panel options to defaults: the selected panel takes its type's default options. |
| [`onForgetPanelOptions(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onForgetPanelOptions.m) | Edit &gt; Forget remembered panel options: new panels start from their types' defaults again. |
| [`drawFigureSchematic(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/drawFigureSchematic.m) | Draw the selected figure's arrangement in the editor's schematic (FigureSchematic). |
| [`onLayerSelected(obj, j)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onLayerSelected.m) | Pick layer J of the selected panel (the Layers list): its rows fill the section. |
| [`onAddLayer(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onAddLayer.m) | Add a layer of the source picked beside Add (FigureAddSource) to the selected panel, and pick it. |
| [`onRemoveLayer(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onRemoveLayer.m) | Remove the layer picked from the selected panel; the one taking its place is picked. |
| [`onMoveLayer(obj, step)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onMoveLayer.m) | Move the layer picked up (STEP -1) or down (+1) the selected panel's layers; it stays picked. |
| [`refreshFigureObservations(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/refreshFigureObservations.m) | List the selected figure's observations on the active dataset in the picker. |
| [`onFigureObservationChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigureObservationChanged.m) | Another observation picked over the preview: remember it for the figure and draw it. |
| [`onFigureObservationStep(obj, step)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigureObservationStep.m) | Draw the previous (STEP -1) or next (+1) observation: the &lt; and &gt; buttons, Page Up and Page Down. |
| [`refreshFigurePreview(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/refreshFigurePreview.m) | Compute and draw the selected figure for the observation picked, on the active dataset. |
| [`switched = syncFigureView(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/syncFigureView.m) | Show the selected figure's own preview container; the one it leaves keeps its drawing. |
| [`autoFigurePreview(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/autoFigurePreview.m) | Redraw the figure preview when the Figures tab shows, Auto is on and the last one was quick. |
| [`onFigureAutoPreviewToggled(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigureAutoPreviewToggled.m) | The Figures tab's Auto box: on, the figure is drawn now; kept as a preference (FigureAutoPreview). |
| [`onCancelFigurePreview(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onCancelFigurePreview.m) | Stop the figure the preview is computing, at its next checkpoint. |
| [`R = onGenerateFigure(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onGenerateFigure.m) | Draw the selected figure for every observation it selects, on every ticked dataset, into the Export folder. |
| [`S = onRedrawAllFigures(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onRedrawAllFigures.m) | Draw again the preview of every enabled figure that is out of date, the shown figure first. |
| [`[R, file] = onTestReport(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onTestReport.m) | A spot check: every enabled figure of the active dataset, for the observation picked and the dataset, as an HTML report. |
| [`h = onOpenFigureWindow(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onOpenFigureWindow.m) | Draw the figure as previewed into a new MATLAB figure window of its own. |
| [`onFigureSizeEdited(obj, part)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigureSizeEdited.m) | The figure editor's Size rows were edited: the page the figure is exported on. |
| [`showFigureSize(obj, z)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/showFigureSize.m) | Show a figure's page size in the editor's Size rows. |
| [`fitFigureViews(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/fitFigureViews.m) | Shape each figure's preview container like its figure's export page, letterboxed in the preview's cell. |
| [`ok = redrawFigurePreview(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/redrawFigurePreview.m) | Draw the preview's computed figure again with the figure as it is now, computing nothing. |
| [`onFigurePanelClicked(obj, id, panel, ctrl, fromWindow)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigurePanelClicked.m) | A Ctrl+Click on a drawn panel of figure ID: select that panel and go to its section in the figure editor. |
| [`files = onExportPreview(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onExportPreview.m) | Write the selected figure for the observation picked as a run would, into a preview folder, and show it. |
| [`txt = onFigureCode(obj, file)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigureCode.m) | The code behind the figure preview -- its data in its epochs, and the drawing -- opened in the MATLAB editor. |
| [`setFigurePreviewState(obj, state, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/setFigurePreviewState.m) | Show where the Figures tab's preview is: its badge, and a card over it while busy. |
| [`rememberFigureAesthetics(obj, id, rules)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/rememberFigureAesthetics.m) | Keep the aesthetics editor's rules with figure ID (its aesthetics field). |
| [`onFigureAxisEdited(obj, id, panel, change)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigureAxisEdited.m) | Keep a right-click axis edit of a drawn figure: its panels' new label text or axis side. |
| [`onPickFigureDatasets(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onPickFigureDatasets.m) | Pick the datasets the selected session figure is drawn across (Sessions: "These datasets"). |
| [`onBrowseFigureMapping(obj, file)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onBrowseFigureMapping.m) | Pick the selected session figure's unit-mapping file (a .csv). |
| [`T = onEditUnitMapping(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onEditUnitMapping.m) | Edit the selected session figure's unit-mapping file (Sessions: match "mapping"). |
| [`onFigureSessionPicked(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigureSessionPicked.m) | Another of a session figure's figures picked under the preview ("Figure:"): draw it, computing nothing. |
| [`onFigureTreeSelected(obj, nodes)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigureTreeSelected.m) | A node of the figure tree was picked: that figure opens in the editor (onFigureSelected). |
| [`onFigureTreeClicked(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigureTreeClicked.m) | A click on a node's check box in the figure tree ticks or unticks it. |
| [`onFigureGroupToggled(obj, node, collapsed)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigureGroupToggled.m) | The user collapsed (COLLAPSED true) or expanded a group of the figure tree. |
| [`onFigureCheck(obj, how)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigureCheck.m) | A button above the figure tree: tick or untick every figure (setFiguresEnabled). |
| [`setFiguresEnabled(obj, ks, how)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/setFiguresEnabled.m) | Enable or disable figures KS (indices into Config.Figures): the figure tree's check boxes. |
| [`onAddFigureOverlay(obj, shape)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onAddFigureOverlay.m) | Add a line ("line") or a patch ("region") to the selected panel's overlays and edit it. |
| [`onRemoveFigureOverlay(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onRemoveFigureOverlay.m) | Remove the overlay picked in the figure editor from the selected panel; the next one is picked. |
| [`onDuplicateFigureOverlay(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onDuplicateFigureOverlay.m) | Copy the overlay picked in the figure editor, with its look, right after it. |
| [`onFigureOverlayPicked(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onFigureOverlayPicked.m) | Show the overlay picked in the figure editor's overlay list in the rows below it. |
| [`onSchematicPress(obj, q, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onSchematicPress.m) | A press on panel Q in the arrangement's schematic: pick it, and drag it to a new place. |
| [`cancelSchematicDrag(obj, msg)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/cancelSchematicDrag.m) | Stop dragging a panel in the schematic without moving it (Escape, a release outside it). |
| [`p = schematicPixel(obj, xy)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/schematicPixel.m) | The window's pixel (as its CurrentPoint) of point XY in the schematic, while a panel is dragged. |

**App-wide**

| Method | Description |
| --- | --- |
| [`loadPreferences(obj, openLast)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/loadPreferences.m) | Restore the app's preferences; OPENLAST: reopen the last config. |
| [`savePreferences(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/savePreferences.m) | Persist the app's preferences (not the config; see loadPreferences). |
| [`onClose(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onClose.m) | Ask about unsaved changes, stop a run, save the preferences, write the note in the notepad, close. |
| [`setStatus(obj, message)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/setStatus.m) | Show MESSAGE in the status bar; its tooltip holds the whole text, for a message the bar clips. |
| [`log(obj, message)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/log.m) | Add a time-stamped line to the Log tab (the last 2000 lines are kept). |
| [`selectTab(obj, tab)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/selectTab.m) | Switch to TAB from code (setting SelectedTab fires no callback; this does). |
| [`onTabChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onTabChanged.m) | Refresh what the shown tab draws; a hint in the status bar; the Edit menu (on with the Figures tab). |
| [`onKeyPress(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onKeyPress.m) | The figure's key presses: on the Figures tab the editor's supersections and sections, the search field, the columns, the panels and the observations. |
| [`onKeyRelease(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onKeyRelease.m) | The figure's key releases: Ctrl (Cmd) let go, an edit of the figure editor applies to its figure only again. |
| [`url = helpURL(obj, page)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/helpURL.m) | Address of a wiki page (EphysAnalysisApp.WikiURL); "tab" = the shown tab's section. |
| [`onHelp(obj, page)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onHelp.m) | Open a wiki page (helpURL) in the system browser. |
| [`onReportIssue(obj, kind)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/onReportIssue.m) | Compose a GitHub issue about this session and open it prefilled. |
| [`body = issueReport(obj, kind, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/issueReport.m) | Markdown body of a GitHub issue about this session. |
| [`[url, truncated] = issueURL(obj, kind, title, body)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisApp/issueURL.m) | Address of a prefilled "new issue" form on GitHub. |
