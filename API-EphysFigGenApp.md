`EphysFigGenApp` is the analysis app: the window that draws quick-look figures of the datasets the pipeline has processed. It edits one [`EphysAnalysisConfig`](API-EphysAnalysisConfig) and draws it with an [`EphysAnalysisRunner`](API-EphysAnalysisRunner). It computes nothing itself: its previews, plans and runs all go through the runner (`computeFigure`, `computeSessionFigure`, `computeProbeFigure`, `plan`, `run`) and [`renderFigure`](API-Analysis-Functions#renderfigure), so what the app shows is what a run or a generated script draws. A *figure* is a page of panels, each placed freely on it (raster, PSTH, signal trace, heat map, probe map, spectra, phase coherence, STRF, trial measures, ...), drawn for one unit, one channel or the dataset. A run draws it for every observation of the ticked datasets, once across several datasets, or once per dataset with a tile at each site on the probe.

The class was called `EphysAnalysisApp` before; a script that opens the app by that name needs the new one.

Source: [analysis/@EphysFigGenApp/EphysFigGenApp.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/EphysFigGenApp.m), with one file per method in the same folder. New to the app? Start with the [Analysis app guide](Analysis-App-Guide). Every control is described on [Analysis app](Analysis-App).

<!-- toc -->
**Contents**

- [Opening it](#opening-it)
- [Tabs](#tabs)
- [The config model](#the-config-model)
- [Preferences](#preferences)
- [Reference](#reference)

<!-- /toc -->

## Opening it

```matlab
EphysFigGenApp                          % the last config, or defaults
EphysFigGenApp("D:\EPHYS")              % a pipeline project root, with the last config's figures
EphysFigGenApp("D:\EPHYS", OutputRoot="E:\out", NamePattern="...", Recordings="separate")
EphysFigGenApp("D:\EPHYS", Datasets=["subj1/day1" "subj1/day2"])   % only these ticked (root-relative keys)
EphysFigGenApp("D:\out\subj1_day1")     % one dataset's output folder
EphysFigGenApp("am_quicklook.json")     % an analysis config
EphysFigGenApp(..., Splash=false)       % no startup window
app = EphysFigGenApp(...);              % keep a handle
```

`openSource(source, ...)` decides what `source` is: a `.json` file is an analysis config, a folder holding `<Name>_manifest.json` or `<Name>_extract*.mat` is one dataset's output folder, and any other folder is a project root. Opened on a folder, the app takes the last config again (preference `LastConfigFile`), its figures as they are, with its source switched to that folder; the config is then marked unsaved. `OutputRoot`, `NamePattern` and `Recordings` (the Open Ephys recording mode) fill the Data tab's project settings, and `Datasets` ticks only those datasets. The [pipeline app](API-EphysPipelineApp) opens this one from **File → Open analysis app...** and from its Project tab's Tools panel, and this app's **File → Open pipeline app** goes the other way. The two apps share no state.

## Tabs

| Tab | Holds |
| --- | --- |
| Data | where the datasets are: a pipeline project (root, output root, name pattern, Open Ephys recording mode) or a list of output folders; **Downsample...** (the rate each signal is brought to before any figure reads it: `Source.Downsample`) and **Filter...** (the filter each signal is read through: `Source.SignalFilter`); **Scan**; the datasets table (the **Run** ticks, the ★ star and ✎ note, name, subject, date, tags, variables, which signals, units, detections and behavior exist, trials and pairing) with its filter by subject, tags and words; the active dataset's signals, files, digital lines, behavior, trial parameters and units |
| Alignment | the config's `Defaults`: the event reference (any digital line or `Trial`; onset or offset; first, last, all or nth; trial or recording scope; an event sequence), the epoch window (fixed, or from the event to a stop event) and the trial selection (filter, response words, pairing flags, up to two group-by parameters), with a live count of the epochs per group on the active dataset and the epoch diagram that draws how they are cut |
| Figures | the config's `Figures`: a tree of figures (add, duplicate, reorder, enable), an editor in sections under three supersections (*Figure*, *Panel*, *Look*) with a search field, and a preview of one observation. **New panel...** offers the panel types of `EphysAnalysisConfig.panelTypes()` (among them the spectra, phase coherence (ITPC), STRF, event traces and the three trial-measure panels) and saved figures; **Arrange** moves and resizes the panels on the page. Also figure templates, plot designs, the **Auto** redraw slider, **Sessions** (a figure across datasets), **Probe layout** (a figure on the probe), undo and redo, and **Export code** (the preview as a script) |
| Export | figure formats, folder and file-name pattern; the HTML and / or PDF report; **Validate**, **Plan**, **Test report** and **Run** over the ticked datasets (cancelable; **Workers** draw the pages in parallel), the results, **Open report** and **Open figure folder** |
| Log | what the scans, previews and runs reported |

The File menu has New config, Open config..., Open recent, Save config, Save config as..., Generate selected figure (Ctrl+G), Generate script (*Compact*, which loads the saved config, or *Standalone*, every setting written out: [`EphysAnalysisScript`](API-EphysAnalysisScript)), Open pipeline app, Database... and Open from database... (the lab database), and Close. The Edit menu has Undo and Redo of the figure editor's edits, Apply last change to figures... (Ctrl+Shift+A), Reset panel options to defaults and Forget remembered panel options. The Design menu picks a [plot design](API-PlotDesign), saves the preview's look as one, imports or deletes one, and sets the fields the data tips show. The Help menu opens the wiki page of the tab shown (`helpURL`: the tabs' headings on [Analysis app](Analysis-App)), the keyboard shortcuts and right-click menus, the label variables, the documentation home, the analysis [quick start](Analysis-App#quick-start), [Analysis configs](Analysis-Configs), the forms that report an issue or request a feature on GitHub (also for figure templates), and About. A toolbar under the menus holds the most used commands.

## The config model

The app holds one config, `app.Config`, the working copy every control reads and writes; the title shows `*` while it differs from its file. **File → Save config** writes it as JSON, which a script loads with `EphysAnalysisConfig.load` and runs with `EphysAnalysisRunner`, or **File → Generate script** writes that script for you. After a **Scan**, `app.Runner` is the `EphysAnalysisRunner` that found the datasets. The config holds no stars or notes (they are kept beside each dataset's outputs: [`DatasetFavorites`](API-DatasetFavorites), [`DatasetNotes`](API-DatasetNotes)), no plot design or figure template, and no preference.

## Preferences

Group `EphysFigGenApp` (`EphysFigGenApp.PrefGroup`), kept through [`AppPrefs`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/AppPrefs.m): the window's place (`FigurePosition`), the last and recent configs (`LastConfigFile`, `RecentConfigs`), where scripts are saved (`ScriptFolder`), `PreviewMaxMB` (signal extracts larger than this, 500 MB by default, are previewed only when **Preview** is pressed), the **Auto** redraw slider (`FigureAutoRedraw`), the run's process workers (`ReportWorkers`, 4 by default), the options last set on a panel of each type (`PanelOptions`), and how the Figures tab was left: the tree's grouping and collapsed groups, the editor's collapsed sections, sub-headings and supersections, the Layout section's units and snap, Arrange's align bar and the Apply to figures window's ticks. Set one before opening the app, for example `AppPrefs.setpref('EphysFigGenApp', 'PreviewMaxMB', 1000)`. Preferences saved under the old name, `EphysAnalysisApp`, are not read. The aesthetics editor, the plot designs, the figure templates and the data tips keep groups of their own (`PlotAesthetics`, `PlotAestheticsDialog`, `PlotDesign`, `FigureTemplate`, `FigureDataTips`).

## Reference

Properties and methods grouped as they are declared in the class file.

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [analysis/@EphysFigGenApp/EphysFigGenApp.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/EphysFigGenApp.m)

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
| `DownsampleLabel` | `matlab.ui.control.Label` | Source.Downsample in words ("LFP 250 Hz, AUX 100 Hz"; showDownsample) |
| `DownsampleButton` | `matlab.ui.control.Button` | Downsample... (onDownsample: DownsampleDialog); amber while a rate is set |
| `SignalFilterLabel` | `matlab.ui.control.Label` | Source.SignalFilter in words ("LFP Theta 4-8 Hz"; showSignalFilter) |
| `SignalFilterButton` | `matlab.ui.control.Button` | Filter... (onSignalFilter: FilterDialog); amber while a filter is on |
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
| `TrialMeasureDialog` | `matlab.ui.Figure` = `matlab.ui.Figure.empty` | the Trial measure window (trialMeasureDialog), when open |

**Figures tab (buildFiguresTab)**

`AddFigureButton`, `RemoveFigureButton`, `DuplicateFigureButton`, `UpFigureButton`, `DownFigureButton`, `FigureObsPrevButton`, `FigureObsNextButton`, `FigurePreviewButton`, `FigurePreviewLabel`

| Property | Type / default | Description |
| --- | --- | --- |
| `FiguresTree` | `matlab.ui.container.Tree` | the figures under groups (figureGroups); a figure's node holds its index in NodeData |
| `FigureGroupDropDown` | `matlab.ui.control.DropDown` | how the tree groups: what it observes, status, none |
| `SavePanelTypeButton` | `matlab.ui.control.Button` | Save as panel type...: the figure shown as a panel type of yours (onFigureTemplate "panel") |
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
| `FigureAutoSlider` | `matlab.ui.control.Slider` | Auto: the threshold 0-1 of the edits' redraw (autoRedrawLimit; pref FigureAutoRedraw, AutoRedrawDefault) |
| `FigureArrangeButton` | `matlab.ui.control.StateButton` | Arrange, on the template row: panels moved and resized over the preview (onArrangeToggled) |
| `DesignDropDown` | `matlab.ui.control.DropDown` | the design every figure is drawn in (PlotDesign; also the Design menu) |
| `SaveDesignButton` | `matlab.ui.control.Button` | Save look as design...: the figure preview's look (onSaveDesign); in the Look section Design and looks |
| `EditAestheticsButton` | `matlab.ui.control.Button` | Edit aesthetics..., in the Look section Design and looks beside Save look as design...: the aesthetics editor on the preview's selected panel (onEditAesthetics); the same handle as the editor's E.editAesthetics |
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
| `FigurePreviewHint` | `matlab.ui.control.Label` | the gray line under the preview: the right-click editor, or Arrange's keys while on (onArrangeToggled) |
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
| `Plots` | = `[]` | the figures from the command line (a PlotConsole, made with the window): app.Plots.Figure(id).Panel(id).rateFill.FaceColor = "red" |
| `Config` | `EphysAnalysisConfig` = `EphysAnalysisConfig()` | working copy |
| `SavedConfigStruct` | `struct` = `struct()` | last saved / opened state |
| `Applying` | `(1,1) logical` = `false` | applyConfig is pushing values (suppresses onConfigChanged) |
| `Closing` | `(1,1) logical` = `false` | onClose is under way: another close request is ignored |
| `CloseWhenRunEnds` | `(1,1) logical` = `false` | Close was asked while a run went: the run is canceled, the window hidden, and closed when the run has ended (onRunExport) |
| `RecentConfigs` | `(1,:) string` = `string.empty(1,0)` |  |
| `ScriptFolder` | `(1,1) string` = `""` |  |
| `PreviewMaxMB` | `(1,1) double` = `500` | larger signal extracts are previewed only on request |
| `Splash` | `AppSplash` = `AppSplash.empty` | the startup window (AppSplash; isActive while the app starts, closed once it shows) |
| `Runner` | = `[]` | the EphysAnalysisRunner (rebuilt by Scan; owns the caches) |
| `ScannedSource` | `struct` = `struct()` | Config.Source when the runner last scanned |
| `ActiveIdx` | `(1,1) double` = `0` | the active dataset (index into Runner.Outputs) |
| `Ticked` | `(1,:) logical` = `logical.empty(1, 0)` | datasets ticked to run |
| `TickedNotListed` | `(1,:) string` = `string.empty(1, 0)` | keys a config opened without its scan ticks that the datasets listed lack (tickConfigSelection): kept in its selection (gatherSourceSection) until a scan |
| `DatasetsSort` | `(1,1) struct` = `TableSort.none()` | the datasets table's header click (a TableSort state), kept as it is filled again |
| `HoldDatasetViews` | `(1,1) logical` = `false` | onScan: refreshDatasetsTable and refreshDatasetLabels do nothing (onScan fills both once, after the stars and notes) |
| `DatasetFileMarks` | = `[]` | which files each dataset has, read once per Runner (datasetFileMarks): struct Runner, Marks |
| `Favorites` | = `[]` | the scanned datasets' stars: a DatasetFavorites each, in Runner order (read on Scan) |
| `FavoriteEntries` | = `[]` | the Favorites drop-downs' entries: table dataset, level, id, label (refreshFavorites) |
| `Notes` | = `[]` | the scanned datasets' notes: a DatasetNotes each, in Runner order (read on Scan) |
| `NotePadWindow` | = `[]` | the notepad (NotePad), while open (openNotePad) |
| `VariableDialog` | = `[]` | the variable dialog (VariableDialog), while open (onEditVariables) |
| `DownsampleWindow` | = `[]` | the Downsample signals dialog (DownsampleDialog), while open (onDownsample) |
| `SignalFilterWindow` | = `[]` | the signals' Filter dialog (FilterDialog), while open (onSignalFilter) |
| `PanelFilterWindow` | = `[]` | a panel's Filter dialog (FilterDialog), while open (editPanelFilter; what it edits: PanelFilterTarget) |
| `PanelFilterTarget` | = `struct('FigureId', "", 'PanelId', "")` | the figure and panel the panel's Filter dialog edits |
| `ProbePickWindow` | = `[]` | a Channels row's Probe... window (ProbePickDialog), while open (pickChannels; what it picks for: ProbePickTarget) |
| `ProbePickTarget` | = `struct('Where', "", 'FigureId', "", 'PanelId', "", 'Layer', 0, 'Shanks', "", 'Channels', "")` | the rows the Probe... window picks for (pickChannels) |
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
| `FigurePreviewTried` | = `[]` | what the shown figure's last preview was for (figureViewKey as it began): its Cannot draw, Failed, Canceled or Press Preview, and an Inf FigurePreviewSeconds, hold for that key alone (previewFigureView, markStaleOutcome) |
| `FigurePreviewSeconds` | `(1,1) double` = `0` | time the shown figure's last preview took (0: forgotten, the next edit redraws; Inf: failed, canceled or waiting) |
| `FigurePreviewCost` | `(1,1) struct` = `struct('compute', 0, 'draw', 0, 'key', {[]})` | its two parts, s, and the data key computed (previewDataKey): what previewCost predicts from |
| `FigureViews` | `struct` = `struct([])` | one preview container per figure kept (syncFigureView): Id, Panel, State, Result, Drawn, Tried, Seconds, Cost, Sessions, Label, Used; "" = none selected |
| `FigureViewId` | `(1,1) string` = `""` | the figure whose container shows: its State, Result, ... are the FigurePreview* properties meanwhile |
| `FigureViewTick` | `(1,1) double` = `0` | counts the containers shown (FigureViews.Used: the least recently used goes over MaxFigureViews) |
| `FigurePreviewGeneration` | `(1,1) double` = `0` | a scan adds one: every preview drawn before is out of date (figureViewKey) |
| `FigureTreeMarks` | = `[]` | the figure tree's marks as applied (markFigureTree): nodes, look, current |
| `FigureEditorStates` | = `[]` | the editor as each figure left it: containers.Map, figure id -&gt; its sections, scroll, panel and layer (saveFigureEditorState) |
| `FigurePickers` | = `[]` | each figure's last observation list: containers.Map, figure id -&gt; the picker's items, key and table (keepFigurePicker) |
| `FigurePreviewWarm` | `(1,1) logical` = `false` | a figure was drawn already: the first one's time (graphics loading) is not counted |
| `FigureAutoLast` | `(1,1) double` = `0.5` | the Auto slider's last setting above 0: Ctrl+T turns Auto on again at it (pressFigureButton) |
| `FigurePreviewState` | `(1,1) string` = `"idle"` | what the figure preview's badge says (setFigurePreviewState) |
| `FigurePreviewRedo` | `(1,1) logical` = `false` | an edit or a Preview press came in while one computed: it ends Out of date |
| `FigurePreviewBusyCount` | `(1,1) double` = `0` | the busy card's showings: each time the state becomes "computing" (setFigurePreviewState); the tests read it |
| `FigureAddSource` | `(1,1) string` = `"units"` | the source Add layer adds, when the panel's type draws it |
| `FigureSessionResults` | = `[]` | a session figure's last preview: struct(res (figureSessionCompute's RES), spec, what, label, seconds) |
| `FigureProbeTiles` | = `[]` | a probe figure's tiles on the active dataset, counted once per key (private/probeTileCount: key, T, left, words) |
| `FigureGroupsCollapsed` | `(1,:) string` = `string.empty(1,0)` | keys of the figure tree's groups the user collapsed |
| `FigureDrag` | = `[]` | Arrange's drag (struct id) or Set corners' wait (the window's oldMotion and oldDown callbacks, back after it), else [] (cancelArrange) |
| `FigureArrange` | `(1,1) logical` = `false` | the preview's Arrange button is on: the panels are moved and resized over it (onArrangeToggled; session state, not a preference) |
| `FigureArrangeOverlay` | = `[]` | Arrange's overlay over the preview (syncArrangeOverlay): struct axes, panel (its container), widgets (id -&gt; box), legend (the floating legend's box), legendRect, guides (arrangeCues), band (Set corners' rectangle), timer (the nudge's cues); else [] |
| `FigureArrangeMode` | `(1,1) string` = `""` | what Arrange is doing: "" \| "drag" \| "canceled" (a drag Escape canceled, until its release) \| "corners" (Set corners: two clicks); cancelArrange ends it |
| `FigureCorners` | = `[]` | Set corners: struct what ("set", "new", "block"), payload (the panel's id, or onNewPanel's options) and first (the first corner, [] until clicked), else [] |
| `FigureArrangeFocus` | `(1,1) logical` = `false` | the overlay was clicked last: the arrow keys nudge the selected panel (cleared by an editor edit) |
| `FigurePanelExtra` | `(1,:) string` = `strings(1, 0)` | the panels selected with Shift+click (on the preview, or Arrange's boxes) besides SelectedPanel (the primary): the editor shows the rows they share, an edit goes to them all (spreadPanelEdit), Arrange moves, resizes, nudges and removes them with it (selectedPanelIds); cleared by a click selecting one panel, Escape, another figure, a panel added, removed or renamed |
| `FigurePanelIds` | `(1,:) string` = `strings(1, 0)` | the figure's id, its panel ids and their types when the editor last showed them (syncFigureEditor): a change lets FigurePanelExtra go |
| `FigureArrangeClick` | = `[]` | Arrange: a click on one of several selected boxes waiting for its release (id, the window's oldUp): no drag, and that one alone is selected (onArrangeClicked) |
| `FigureRectUnits` | `(1,1) string` = `"cm"` | the Layout section's units for a rect, padding and snap step (EphysAnalysisConfig.RectUnits; pref FigureRectUnits) |
| `FigureSnap` | `(1,1) logical` = `true` | Arrange snaps the panels to edges, centers and the step (pref FigureSnap) |
| `FigureSnapStep` | = `struct('value', 0.5, 'units', "cm")` | the snap step and the arrow keys' nudge: a value in its units (pref FigureSnapStep) |
| `FigureTemplateBar` | = `[]` | the template controls above the preview (Template:, Apply..., ...), hidden while Arrange is on (syncAlignBar) |
| `FigureAlignBar` | = `[]` | Arrange's align bar in their place: struct grid, by, to, buttons (onArrangeAlign's eight, by name), gap, gapUnits (buildFiguresTab's buildAlignBar; syncAlignBar) |
| `FigureAlignBy` | `(1,1) string` = `"box"` | what the align bar lines up: "box" (the panels' boxes) \| "axes" \| "labels" (axes and labels as drawn): figureAlign's Feature (pref FigureAlignBy) |
| `FigureAlignTo` | `(1,1) string` = `"selection"` | what with: "selection" \| "first" (the first selected) \| "page": figureAlign's To (pref FigureAlignTo) |
| `FigureAlignGap` | = `[]` | Space evenly's gap: [] (even gaps) or struct value, units (shown in the Panels section's units; pref FigureAlignGap) |
| `FigureSearchIndex` | `struct` = `struct([])` | the editor's searchable rows, as built (figureSearchIndex) |
| `FigureSearchState` | `(1,1) string` = `""` | "typing" (the search field), "list" (its matches), "" (Enter, arrows and Escape are left alone) |
| `FigureFlash` | = `[]` | the row gotoFigureRow highlights: struct(handles, saved, timer), else [] |
| `FigurePanelMark` | = `[]` | the preview's outlines of the selected panels (markFigurePanel): four strips per panel (a 4 x n array, the primary's first), else [] |
| `FigurePanelMarkAxes` | = `[]` | the preview's axes its listeners follow (re-laid out on a resize) |
| `FigurePanelMarkListeners` | = `[]` | those listeners (Position PostSet) |
| `FigureLayingOut` | `(1,1) logical` = `false` | the app lays the preview out itself (inPlaceFigurePreview, layoutPreview): the listeners above wait, and the caller brings the outline and Arrange's overlay up to date once after |
| `FigureSelectPending` | `(1,1) logical` = `false` | Arrange: a press selected a box lightly (its box blue, its Position fields), the editor's other rows still the previous panel's until the release fills them (finishPendingSelect; applyFigureEditor clears it) |
| `FigureSelectTimer` | = `[]` | Arrange: the one-shot timer that fills the editor's rows a moment after a release (fillSelectLater), else [] |
| `FigureArrangeDirty` | `(1,1) logical` = `false` | Arrange laid the preview out at places that change its labels (arrangedPreview): Arrange off draws it again when Auto may (onArrangeToggled) |
| `FigureSettleTimer` | = `[]` | Arrange off: the one-shot timer whose Auto redraw follows the toggle (onArrangeToggled), else [] |
| `FigureArrangeKept` | = `[]` | Arrange's overlay hidden while Arrange is off (syncArrangeOverlay), kept to be shown again with its boxes; else [] |
| `WarmTimer` | = `[]` | the one-shot timer that loads Arrange's box classes after startup (warmArrangeClasses), else [] |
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
| `PrefGroup` | = `'EphysFigGenApp'` |  |
| `WikiURL` | = `"https://github.com/dstolz/ephys_analysis/wiki"` |  |
| `RepoURL` | = `"https://github.com/dstolz/ephys_analysis"` | the repository the issue items file against |
| `AutoRedrawDefault` | = `0.5` | the Figures tab's Auto slider (autoRedrawLimit): an edit redraws the preview while that is predicted to take under AutoRedrawScale * T / (1 - T) s at the slider's threshold T (0 = off, 1 = always); the default, 0.5, is AutoRedrawScale itself: 2 s, most edits … |
| `AutoRedrawScale` | = `2` |  |
| `MaxFigureViews` | = `8` | the figure previews kept drawn (syncFigureView): each holds its computed result and its graphics, so a switch back shows it at once; beyond this many the least recently shown one is dropped (drawn again when it is shown). |
| `SelectionColor` | = `[0.04 0.40 0.85]` | several panels selected (Shift+click): the editor's banner and the Panel header take this blue, a darker one than the preview's outlines and Arrange's boxes, so white text reads on it (contrast 5.4) |

#### Methods, by group

Every method is public unless marked. The constructor is defined in the class file; every other method in its own file under `@EphysFigGenApp/`.

**Constructor**

| Method | Description |
| --- | --- |
| `obj = EphysFigGenApp(source, opts)` | Build the app; open SOURCE (config, project root or output folder). |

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
| [`buildUI(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/buildUI.m) | The figure, menus, toolbar, the five tabs and the status bar; every |
| [`buildMenus(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/buildMenus.m) | File, Edit, Design and Help menus. |
| [`buildToolbar(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/buildToolbar.m) | Toolbar under the menu bar: the app's most used commands as icons. |
| [`buildDataTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/buildDataTab.m) | Config name, where the datasets are, the rates and filters the signals are read at, the datasets table and the active dataset. |
| [`buildAlignTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/buildAlignTab.m) | The config's Defaults (event, window, selection), a live epoch count and the epoch diagram. |
| [`buildExportTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/buildExportTab.m) | Export and Report sections; Validate, Plan, Test report, Run, results. |
| [`buildLogTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/buildLogTab.m) | What the runner and the app reported, one line each. |
| [`C = buildAlignControls(obj, parents, changed)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/buildAlignControls.m) | Event-reference, window and trial-selection controls in three containers. |
| [`applyAlignControls(obj, C, ref, win, sel)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/applyAlignControls.m) | Show an event reference, window and selection in a control set. |
| [`fillAlignItems(obj, C)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/fillAlignItems.m) | List the active dataset's lines and trial parameters in a control set (AlignControls.fillItems). |
| [`editSequence(obj, holder, lineCtl, edgeCtl, done)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/editSequence.m) | Edit an event sequence in a window of its own. |

**Config model**

| Method | Description |
| --- | --- |
| [`cfg = gatherConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/gatherConfig.m) | The config the controls show: name, Source, Defaults, the edited figure, Export, Report. |
| [`applyConfig(obj, cfg, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/applyConfig.m) | Show a config in every control (MarkSaved=true: it is the saved state). |
| [`onConfigChanged(obj, what, src)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onConfigChanged.m) | A control changed: re-gather the config and refresh what depends on it. |
| [`updateTitle(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/updateTitle.m) | Figure title: app, config name, file, and "\*" while unsaved. |
| [`onUndoRedo(obj, how)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onUndoRedo.m) | Edit &gt; Undo (Ctrl+Z) or Redo (Ctrl+Y, Ctrl+Shift+Z): the figure editor's last edit taken back, or done again. |
| [`ok = confirmDiscard(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/confirmDiscard.m) | Ask Save / Discard / Cancel when the config has unsaved changes. |
| [`S = gatherSourceSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/gatherSourceSection.m) | Config Source from the Data tab. |
| [`applySourceSection(obj, S)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/applySourceSection.m) | Show config Source on the Data tab. |
| [`syncSourceEnable(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/syncSourceEnable.m) | Project fields for a project source, the folder list for folders. |
| [`X = gatherExportSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/gatherExportSection.m) | Config Export from the Export tab. |
| [`applyExportSection(obj, X)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/applyExportSection.m) | Show config Export on the Export tab. |
| [`P = gatherReportSection(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/gatherReportSection.m) | Config Report from the Export tab. |
| [`applyReportSection(obj, P)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/applyReportSection.m) | Show config Report on the Export tab. |

**File menu**

| Method | Description |
| --- | --- |
| [`onNewConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onNewConfig.m) | Start from a default config (asks to save unsaved changes). |
| [`onOpenConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onOpenConfig.m) | Pick an analysis config JSON and open it. |
| [`ok = openConfigFile(obj, file)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/openConfigFile.m) | Load an analysis config JSON (no save prompt) and scan its source. |
| [`ok = onSaveConfig(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onSaveConfig.m) | Save the working config to its file (Save As when it has none). |
| [`ok = onSaveConfigAs(obj, file)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onSaveConfigAs.m) | Save the working config to a file picked (or given as FILE). |
| [`addRecentConfig(obj, file)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/addRecentConfig.m) | Put FILE at the top of the recent list and rebuild the menu. |
| [`refreshRecentMenu(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/refreshRecentMenu.m) | Rebuild File &gt; Open recent from RecentConfigs. |
| [`onGenerateScript(obj, kind, file)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onGenerateScript.m) | Write a compact or standalone script for the working config. |
| [`onOpenPipelineApp(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onOpenPipelineApp.m) | Launch EphysPipelineApp (the pipeline GUI). |
| [`openSource(obj, source, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/openSource.m) | Open what the app was launched with: a config, a project root or an output folder. |
| [`openFolders(obj, folders)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/openFolders.m) | Show the datasets in output FOLDERS: the config's source in "folders" mode, its figures as they are. |
| [`p = defaultConfigFolder(~)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/defaultConfigFolder.m) | Where analysis configs are offered by default: analysis/analysis_configs. |

**Data tab**

| Method | Description |
| --- | --- |
| [`onSourceModeChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onSourceModeChanged.m) | Project root or output folders: enable the matching fields. |
| [`onBrowseRoot(obj, which)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onBrowseRoot.m) | Pick the project root ("root") or the output root ("output"). |
| [`onAddFolder(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onAddFolder.m) | Add a dataset output folder to the folder list. |
| [`onScan(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onScan.m) | Find the datasets (a new EphysAnalysisRunner) and list them. |
| [`refreshDatasetsTable(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/refreshDatasetsTable.m) | One row per dataset: Run tick, star and what it holds. |
| [`onDatasetsTableEdited(obj, ~)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onDatasetsTableEdited.m) | A Run tick changed: the datasets a run (and the config's selection, in either mode) uses; or a star (★). |
| [`onTickDatasets(obj, mode)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onTickDatasets.m) | Tick shown only / Untick all: set the Data tab's Run ticks from what the table shows. |
| [`onDatasetCellSelection(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onDatasetCellSelection.m) | A click on a datasets-table row (not its Run or ★ box, nor its ✎ cell) makes its dataset active. |
| [`onDatasetNoteClicked(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onDatasetNoteClicked.m) | A click on the Data tab's ✎ column: its dataset becomes the active one, and the notepad opens on it. |
| [`dlg = onEditVariables(obj, idx)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onEditVariables.m) | The variable dialog (VariableDialog) on datasets IDX (indices into Runner.Outputs). |
| [`sets = datasetVariableSets(obj, idx)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/datasetVariableSets.m) | The scanned datasets' variables (DatasetVariables sets), a cell with one per dataset in the Runner. |
| [`v = onViewManifest(obj, idx)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onViewManifest.m) | Open a dataset's manifest in the manifest viewer (the Data table's right-click View manifest...). |
| [`dlg = onDownsample(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onDownsample.m) | The Downsample signals dialog (DownsampleDialog): the rate each signal is brought to before any figure reads it. |
| [`showDownsample(obj, rates)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/showDownsample.m) | The Data tab's Signals row: the signals' rates in words, the Downsample... button amber while one is set. |
| [`dlg = onSignalFilter(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onSignalFilter.m) | The signals' Filter dialog (FilterDialog): the filter each signal is read through by every figure. |
| [`showSignalFilter(obj, filters)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/showSignalFilter.m) | The Data tab's Filters row: the signals' filters in words, the Filter... button amber while one is on. |
| [`dlg = editPanelFilter(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/editPanelFilter.m) | The selected panel's Filter dialog (FilterDialog): the filter its signal layers are read through. |
| [`dlg = pickChannels(obj, where)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/pickChannels.m) | The Probe... window (ProbePickDialog) of a Channels row in the figure editor: shanks and channels picked on the active dataset's probe. |
| [`onDatasetsSorted(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onDatasetsSorted.m) | Remember a header click in the Data tab's datasets table. |
| [`clearDatasetsSort(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/clearDatasetsSort.m) | Forget the datasets table's sort: the rows come in the order the scan found them. |
| [`selectDataset(obj, idx)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/selectDataset.m) | Make dataset IDX the active one: load its source and refresh what shows it. |
| [`refreshDatasetInfo(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/refreshDatasetInfo.m) | The Data tab's panes for the active dataset. |
| [`idx = tickedDatasetIndices(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/tickedDatasetIndices.m) | The datasets ticked to run (indices into the runner's datasets). |

**Favorites (stars: DatasetFavorites)**

| Method | Description |
| --- | --- |
| [`refreshFavorites(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/refreshFavorites.m) | Show the stars everywhere: the Favorites lists, the star toggles and the ★ marks. |
| [`onStarToggled(obj, what, tf)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onStarToggled.m) | A star toggle pressed: star (TF true) or unstar the active dataset or the observation picked. |
| [`onFavoritePicked(obj, which)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFavoritePicked.m) | A favorite picked from a Favorites drop-down: go to it. |
| [`onFavoritesFilter(obj, which, text)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFavoritesFilter.m) | The Favorites filter typed in: narrow that tab's Favorites list to the entries holding every word of TEXT. |

**Notes (DatasetNotes; the notepad NotePad, the Search notes window NoteSearch)**

| Method | Description |
| --- | --- |
| [`refreshNotes(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/refreshNotes.m) | Show the notes everywhere: the Data tab's ✎ column, the ✎ marks, the note buttons and the search window. |
| [`onNoteButton(obj, what)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onNoteButton.m) | A note button pressed: the notepad on the active dataset (WHAT "dataset") or on the observation previewed ("observation"). |
| [`onSearchNotes(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onSearchNotes.m) | The Search notes window (toolbar): every note of the scanned datasets, searched as you type; Go to opens a note's dataset. |

**Alignment tab**

| Method | Description |
| --- | --- |
| [`refreshAlignPreview(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/refreshAlignPreview.m) | Epochs the Defaults give on the active dataset: count, groups, trials. |
| [`onFilterHelp(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFilterHelp.m) | What a trial filter can use: the active dataset's columns, the response words, the functions. |

**The epoch diagram window (figure editor; the Alignment tab's is refreshAlignPreview's)**

| Method | Description |
| --- | --- |
| [`onShowEpochs(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onShowEpochs.m) | Open the epoch diagram window: how the figure's epochs are cut. |
| [`refreshEpochDiagram(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/refreshEpochDiagram.m) | Redraw the epoch diagram window (onShowEpochs), if it is open. |

**Plot designs (Design menu, the Figures tab's Design row)**

| Method | Description |
| --- | --- |
| [`onDesignChosen(obj, name)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onDesignChosen.m) | Draw every figure in design NAME (the Design menu or either of the Figures tab's Design lists). |
| [`onSaveDesign(obj, name, description)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onSaveDesign.m) | Keep the figure preview's look as a design of yours, and draw in it. |
| [`d = onEditAesthetics(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onEditAesthetics.m) | Open the aesthetics editor on the figure preview, the selected panel's axes picked. |
| [`onImportDesign(obj, file)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onImportDesign.m) | Copy a design file into your designs folder and draw in it. |
| [`onDeleteDesign(obj, name, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onDeleteDesign.m) | Delete design NAME of yours, after asking (Confirm=false: without). |
| [`onDesignsFolder(obj, action, folder)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onDesignsFolder.m) | Your designs folder: "open" it, or "choose" another (FOLDER, else asked). |
| [`refreshDesigns(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/refreshDesigns.m) | The Design menu and the Figures tab's two Design lists, from PlotDesign.list. |

**Export tab**

| Method | Description |
| --- | --- |
| [`issues = onValidate(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onValidate.m) | Check the working config and list its problems. |
| [`T = onPlan(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onPlan.m) | Which figure runs on which ticked dataset, and why one is skipped (EphysAnalysisRunner.plan). |
| [`R = onRunExport(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onRunExport.m) | Run the enabled figures on the ticked datasets, then the session figures: figure files and report. |
| [`onCancelRun(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onCancelRun.m) | Stop a run (or a figure's Generate) before its next figure observation, or Redraw All. |
| [`onIssueActivated(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onIssueActivated.m) | A double click on a row of the Export tab's issues, plan or results table: go to what it is about. |
| [`onOpenReport(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onOpenReport.m) | Open the last run's report (the HTML one when there is one). |
| [`onOpenExportFolder(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onOpenExportFolder.m) | Open the first dataset's figure folder of the last run. |

**Figures tab**

| Method | Description |
| --- | --- |
| [`buildFiguresTab(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/buildFiguresTab.m) | The Figures tab: the figures, their editor, and the preview of one observation. |
| [`refreshFigureList(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/refreshFigureList.m) | The figure tree: the figures under groups, as Group by says. |
| [`onAddFigure(obj, template)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onAddFigure.m) | Add a figure, edit it and preview it: a blank one and the New panel window, or one from TEMPLATE. |
| [`onRemoveFigure(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onRemoveFigure.m) | Remove the selected figure; the one taking its place is selected and shown. |
| [`onDuplicateFigure(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onDuplicateFigure.m) | Copy the selected figure right after it, as "&lt;id&gt; (2)" (the next free number), and select the copy. |
| [`onMoveFigure(obj, step)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onMoveFigure.m) | Move the selected figure up (STEP -1) or down (+1) its group of the tree (the run order). |
| [`onFigureSelected(obj, k)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureSelected.m) | Edit figure K (its edits so far are already in the config) and show its preview. |
| [`onCopyFigureSettings(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onCopyFigureSettings.m) | Copy a figure's settings, one by one, onto other figures or into a design. |
| [`onApplyToFigures(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onApplyToFigures.m) | Give an edit of one figure to other figures or panels, picked in a modal window. |
| [`refreshTemplates(obj, pick)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/refreshTemplates.m) | The Figures tab's Template list, from your templates folder (FigureTemplate.list). |
| [`onApplyTemplate(obj, name, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onApplyTemplate.m) | Copy a figure template's settings into figures picked in a window, or add it as a new figure. |
| [`onFigureTemplate(obj, action, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureTemplate.m) | The Figures tab's template row: save, update, remove, import, export a template; report an issue. |
| [`applyFigureEditor(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/applyFigureEditor.m) | Show the selected figure, its selected panel and that panel's selected layer in the editor. |
| [`fig = gatherFigureEditor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/gatherFigureEditor.m) | The selected figure as the editor shows it (normalized). |
| [`applyFigureEditorDefaults(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/applyFigureEditorDefaults.m) | Show the Defaults in the figure's alignment sections that use them, and the figure's in a panel that does. |
| [`syncFigureEditor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/syncFigureEditor.m) | Show, enable and list the figure editor's rows for the selected figure, panel and layer. |
| [`layoutFigureEditor(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/layoutFigureEditor.m) | Size the figure editor's sections, under their supersections' headers: what does not show gets no height. |
| [`onFigureSectionToggled(obj, name)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureSectionToggled.m) | Collapse the figure editor's section NAME, or expand it again. |
| [`onFigureSubheadingToggled(obj, name, key, collapsed)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureSubheadingToggled.m) | Fold away the rows under a collapsible sub-heading of the figure editor, or show them again. |
| [`gotoFigureSection(obj, name)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/gotoFigureSection.m) | Go to the figure editor's section NAME: open it and its supersection if collapsed, scroll to it, focus its header. |
| [`onFigureSuperToggled(obj, name)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureSuperToggled.m) | Collapse the figure editor's supersection NAME (every section under its header), or expand it again. |
| [`gotoFigureSuper(obj, name)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/gotoFigureSuper.m) | Go to the figure editor's supersection NAME: open it if collapsed, scroll to its header and focus it. |
| [`onFigureSearch(obj, text)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureSearch.m) | List the figure editor's settings that match TEXT under the search field: "Supersection &gt; Section &gt; Row". |
| [`ok = gotoFigureRow(obj, i, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/gotoFigureRow.m) | Go to a setting the figure editor's search found: open its supersection and section, scroll to it, focus its control, highlight it. |
| [`ok = gotoFigureSetting(obj, id, role, panel)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/gotoFigureSetting.m) | Go to the figure editor's setting that controls a part of a drawn figure, and focus its control. |
| [`stepFigurePanel(obj, how)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/stepFigurePanel.m) | Select another panel of the selected figure: the next or previous one, or the one above, below, left or right. |
| [`markFigurePanel(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/markFigurePanel.m) | Outline the selected panels in the figure preview: a colored frame round each one's axes and their labels, in the preview only. |
| [`focusFigurePane(obj, step)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/focusFigurePane.m) | Put the keyboard focus in the Figures tab's next (STEP 1) or previous (STEP -1) column: the figure list, the editor, the preview's controls. |
| [`pressFigureButton(obj, key)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/pressFigureButton.m) | The key of one of the Figures tab's preview buttons: do what pressing it does. |
| [`w = onFigureKeys(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureKeys.m) | A window listing every key of the Figures tab and the right-click menus: the "?" button over the editor, and Help &gt; Keyboard shortcuts and right-click menus. |
| [`w = onLabelVariables(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onLabelVariables.m) | A window listing the label variables ({Line}, {Response}, ...): what each means and its value on the figure previewed. |
| [`T = labelVariableValues(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/labelVariableValues.m) | The label variables (figureLabelVariables) with their values on the figure previewed: its selected panel's. |
| [`onFigureAlignEdited(obj, part)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureAlignEdited.m) | A value of the figure's event reference, window or selection was edited. |
| [`onFigureDefaultToggled(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureDefaultToggled.m) | A "Use default" box of the figure's event, window or selection was toggled. |
| [`onPanelAlignEdited(obj, part)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onPanelAlignEdited.m) | A value of the selected panel's own event reference, window or trial selection was edited. |
| [`onPanelDefaultToggled(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onPanelDefaultToggled.m) | The "Same as the figure" box of the selected panel's alignment was toggled. |
| [`onPanelSelected(obj, k)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onPanelSelected.m) | Pick panel K of the selected figure (Ctrl+Click on it in the preview, Ctrl+] and Ctrl+[, Ctrl+Alt+arrows): its rows fill the editor. |
| [`onNewPanel(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onNewPanel.m) | Add a panel to the selected figure: the one the New panel window describes, or the one OPTS do. |
| [`onRemovePanel(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onRemovePanel.m) | Remove the selected panel, or all the panels selected (Shift+click); the other panels keep their places (removePanel). |
| [`onPanelOrder(obj, step)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onPanelOrder.m) | Bring the selected panel forward or send it back: its place in the figure's drawing order. |
| [`onPanelRectEdited(obj, part)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onPanelRectEdited.m) | A field of the selected panel's rect typed: its x, y, width or height, in the Layout section's units. |
| [`onRectUnitsChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onRectUnitsChanged.m) | The Layout section's Units picked: the rect, padding and snap step shown and typed in them. |
| [`onSnapChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onSnapChanged.m) | The Layout section's Snap box or its step: Arrange's snapping and the arrow keys' nudge. |
| [`onArrangeToggled(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onArrangeToggled.m) | The preview's Arrange button: the panels moved and resized over the preview while it is on. |
| [`warmUp(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/warmUp.m) | Load and compile what Arrange's first use would, so the first Arrange on and the first drag of a session cost no more than the next. |
| [`cancelArrange(obj, msg)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/cancelArrange.m) | End what Arrange is doing over the preview without changing the figure: a drag, or Set corners' clicks. |
| [`[shown, why] = syncArrangeOverlay(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/syncArrangeOverlay.m) | Arrange's overlay over the preview: a move and resize box per panel at its rect, made, followed or taken away. |
| [`onArrangeMoving(obj, id, evt, alt)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onArrangeMoving.m) | A step of a drag of a panel's box over the preview (Arrange): the box snapped, the smart guides, the rect's fields; the figure untouched. |
| [`onArrangeMoved(obj, id, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onArrangeMoved.m) | A drag of a panel's box over the preview ended (Arrange): the panel takes the rect, one step of the undo history. |
| [`onArrangeClicked(obj, id, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onArrangeClicked.m) | A click on the Arrange overlay: on a panel's box it selects the panel (Shift+click: adds it or takes it out); anywhere it gives the arrow keys to the overlay. |
| [`onSetCorners(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onSetCorners.m) | The Layout section's Set corners (and a box's right-click menu): place the selected panel by two clicks on the preview. |
| [`ok = startCornerMode(obj, what, payload)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/startCornerMode.m) | Set corners: wait for two clicks on the preview, the corners of a panel's rect, then place what WHAT says there. |
| [`nudgePanel(obj, dx, dy, how)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/nudgePanel.m) | Move or resize the selected panel by a step, ten steps or a pixel: Arrange's arrow keys. |
| [`onArrangeAlign(obj, how)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onArrangeAlign.m) | Arrange's align bar: the selected panels lined up or spaced evenly, one step of Undo. |
| [`onPanelTypeChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onPanelTypeChanged.m) | The selected panel takes the type picked in the Panel section. |
| [`onResetPanelOptions(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onResetPanelOptions.m) | Edit &gt; Reset panel options to defaults: the selected panel takes its type's default options. |
| [`onForgetPanelOptions(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onForgetPanelOptions.m) | Edit &gt; Forget remembered panel options: new panels start from their types' defaults again. |
| [`onLayerSelected(obj, j)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onLayerSelected.m) | Pick layer J of the selected panel (the Layers list): its rows fill the section. |
| [`onAddLayer(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onAddLayer.m) | Add a layer of the source picked beside Add (FigureAddSource) to the selected panel, and pick it. |
| [`onRemoveLayer(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onRemoveLayer.m) | Remove the layer picked from the selected panel; the one taking its place is picked. |
| [`onMoveLayer(obj, step)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onMoveLayer.m) | Move the layer picked up (STEP -1) or down (+1) the selected panel's layers; it stays picked. |
| [`refreshFigureObservations(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/refreshFigureObservations.m) | List the selected figure's observations on the active dataset in the picker. |
| [`onFigureObservationChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureObservationChanged.m) | Another observation picked over the preview: remember it for the figure and draw it. |
| [`onFigureObservationStep(obj, step)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureObservationStep.m) | Draw the previous (STEP -1) or next (+1) observation: the &lt; and &gt; buttons, Page Up and Page Down. |
| [`refreshFigurePreview(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/refreshFigurePreview.m) | Compute and draw the selected figure for the observation picked, on the active dataset. |
| [`switched = syncFigureView(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/syncFigureView.m) | Show the selected figure's own preview container; the one it leaves keeps its drawing. |
| [`autoFigurePreview(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/autoFigurePreview.m) | Redraw the figure preview when the Figures tab shows and the redraw fits under the Auto slider's limit. |
| [`onFigureAutoRedrawChanged(obj, t)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureAutoRedrawChanged.m) | The Figures tab's Auto slider moved: the limit it gives said, an out-of-date preview drawn when it now may be; kept as a preference (FigureAutoRedraw). |
| [`onCancelFigurePreview(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onCancelFigurePreview.m) | Stop the figure the preview is computing, at its next checkpoint. |
| [`R = onGenerateFigure(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onGenerateFigure.m) | Draw the selected figure for every observation it selects, on every ticked dataset, into the Export folder. |
| [`S = onRedrawAllFigures(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onRedrawAllFigures.m) | Draw again the preview of every enabled figure that is out of date, the shown figure first. |
| [`[R, file] = onTestReport(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onTestReport.m) | A spot check: every enabled figure of the active dataset, for the observation picked and the dataset, as an HTML report. |
| [`h = onOpenFigureWindow(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onOpenFigureWindow.m) | Draw the figure as previewed into a new MATLAB figure window of its own. |
| [`onFigureSizeEdited(obj, part)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureSizeEdited.m) | The figure editor's Size rows were edited: the page the figure is exported on. |
| [`showFigureSize(obj, z)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/showFigureSize.m) | Show a figure's page size in the editor's Size rows. |
| [`fitFigureViews(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/fitFigureViews.m) | Shape each figure's preview container like its figure's export page, letterboxed in the preview's cell. |
| [`ok = redrawFigurePreview(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/redrawFigurePreview.m) | Draw the preview's computed figure again with the figure as it is now, computing nothing. |
| [`onFigurePanelClicked(obj, id, panel, ctrl, fromWindow, shift)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigurePanelClicked.m) | A Ctrl+Click on a drawn panel of figure ID: select that panel and go to its section in the figure editor (Shift+Click: add it to the selected panels, or take it out). |
| [`files = onExportPreview(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onExportPreview.m) | Write the selected figure for the observation picked as a run would, into a preview folder, and show it. |
| [`txt = onFigureCode(obj, file)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureCode.m) | The code behind the figure preview -- its data in its epochs, and the drawing -- opened in the MATLAB editor. |
| [`setFigurePreviewState(obj, state, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/setFigurePreviewState.m) | Show where the Figures tab's preview is: its badge, and a card over it while busy. |
| [`rememberFigureAesthetics(obj, id, rules, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/rememberFigureAesthetics.m) | Keep the aesthetics editor's rules with figure ID (its aesthetics field). |
| [`changed = changeFigures(obj, cfg, label)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/changeFigures.m) | Take CFG, the config with some figures changed from the command line, as one edit, and show it. |
| [`[k, id] = figureIndexOf(obj, id)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/figureIndexOf.m) | The index of the figure ID names now, following its renames; 0 when it is gone. |
| [`[P, look] = figureDrawing(obj, id)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/figureDrawing.m) | The preview container that holds figure ID's drawing, and whether that drawing is current. |
| [`onFigureAxisEdited(obj, id, panel, change)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureAxisEdited.m) | Keep a right-click axis edit of a drawn figure: its panels' new label text or axis side. |
| [`onPickFigureDatasets(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onPickFigureDatasets.m) | Pick the datasets the selected session figure is drawn across (Sessions: "These datasets"). |
| [`onBrowseFigureMapping(obj, file)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onBrowseFigureMapping.m) | Pick the selected session figure's unit-mapping file (a .csv). |
| [`T = onEditUnitMapping(obj, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onEditUnitMapping.m) | Edit the selected session figure's unit-mapping file (Sessions: match "mapping"). |
| [`onFigureSessionPicked(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureSessionPicked.m) | Another of a session figure's figures picked under the preview ("Figure:"): draw it, computing nothing. |
| [`onFigureTreeSelected(obj, nodes)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureTreeSelected.m) | A node of the figure tree was picked: that figure opens in the editor (onFigureSelected). |
| [`onFigureTreeClicked(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureTreeClicked.m) | A click on a node's check box in the figure tree ticks or unticks it. |
| [`onFigureGroupToggled(obj, node, collapsed)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureGroupToggled.m) | The user collapsed (COLLAPSED true) or expanded a group of the figure tree. |
| [`onFigureCheck(obj, how)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureCheck.m) | A button above the figure tree: tick or untick every figure (setFiguresEnabled). |
| [`setFiguresEnabled(obj, ks, how)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/setFiguresEnabled.m) | Enable or disable figures KS (indices into Config.Figures): the figure tree's check boxes. |
| [`onAddFigureOverlay(obj, shape)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onAddFigureOverlay.m) | Add a line ("line") or a patch ("region") to the selected panel's overlays and edit it. |
| [`onRemoveFigureOverlay(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onRemoveFigureOverlay.m) | Remove the overlay picked in the figure editor from the selected panel; the next one is picked. |
| [`onDuplicateFigureOverlay(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onDuplicateFigureOverlay.m) | Copy the overlay picked in the figure editor, with its look, right after it. |
| [`onFigureOverlayPicked(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onFigureOverlayPicked.m) | Show the overlay picked in the figure editor's overlay list in the rows below it. |

**App-wide**

| Method | Description |
| --- | --- |
| [`loadPreferences(obj, openLast)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/loadPreferences.m) | Restore the app's preferences; OPENLAST: reopen the last config. |
| [`savePreferences(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/savePreferences.m) | Persist the app's preferences (not the config; see loadPreferences). |
| [`onClose(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onClose.m) | Ask about unsaved changes, then hide the window, stop a run, save the preferences, write the note in the notepad, close. |
| [`setStatus(obj, message)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/setStatus.m) | Show MESSAGE in the status bar; its tooltip holds the whole text, for a message the bar clips. |
| [`log(obj, message)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/log.m) | Add a time-stamped line to the Log tab (the last 2000 lines are kept). |
| [`selectTab(obj, tab)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/selectTab.m) | Switch to TAB from code (setting SelectedTab fires no callback; this does). |
| [`onTabChanged(obj)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onTabChanged.m) | Refresh what the shown tab draws; a hint in the status bar; the Edit menu (on with the Figures tab). |
| [`onKeyPress(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onKeyPress.m) | The figure's key presses: on the Figures tab the editor's supersections and sections, the search field, the columns, the panels and the observations. |
| [`onKeyRelease(obj, evt)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onKeyRelease.m) | The figure's key releases: Ctrl (Cmd) let go, an edit of the figure editor applies to its figure only again. |
| [`url = helpURL(obj, page)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/helpURL.m) | Address of a wiki page (EphysFigGenApp.WikiURL); "tab" = the shown tab's section. |
| [`onHelp(obj, page)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onHelp.m) | Open a wiki page (helpURL) in the system browser. |
| [`onReportIssue(obj, kind)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/onReportIssue.m) | Compose a GitHub issue about this session and open it prefilled. |
| [`body = issueReport(obj, kind, opts)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/issueReport.m) | Markdown body of a GitHub issue about this session. |
| [`[url, truncated] = issueURL(obj, kind, title, body)`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysFigGenApp/issueURL.m) | Address of a prefilled "new issue" form on GitHub. |

**Other**

| Method | Description |
| --- | --- |
| `app = current()` | *(Static)* The analysis app open now, for the command line: app = EphysFigGenApp.current(). |
| `[rect, g] = snapRectFor(varargin)` | *(Static, Hidden)* Arrange's snapping, private/snapRect, reached from outside the class (the tests' unit cases). |
