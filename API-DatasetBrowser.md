`DatasetBrowser` is a window over a project's datasets: filter them by subject and tag, tick the ones to use, set the event, window and trials to cut around, and press **Compute**. The result is one matrix over every ticked dataset, `data(row, time, group)`, with a row per unit or channel. A script waits for the window and reads the result from the handle, or runs the same steps with no window, since every control is also a method. The compute itself is [`epochMatrix`](API-Analysis-Functions#epochmatrix), which also runs on its own, and each dataset's part is kept in a [`DatasetRuns`](API-DatasetRuns) so that ticking one more dataset computes only that one. The window is described on [Dataset browser](Dataset-Browser) and the scripted use on [Dataset browser scripting](Dataset-Browser-Scripting).

```matlab
B = DatasetBrowser("D:\EPHYS", Settings="ofc_hit_depth.json");   % scans the project, opens the window
B.wait();                                  % tick datasets, adjust the settings, Compute
R = B.Result;                              % R.data(row, time, group), R.rows, R.t, R.groupLabels, R.settings

B = DatasetBrowser(root, Visible=false);   % no window: the same steps as methods
B.setFilter(Tags="ofc");  B.tickShown();
B.Settings = epochMatrixSettings(B.Settings, data=["units" "LFP"]);   % several kinds of data at once
[R, Rs] = B.compute();                     % Rs.units, Rs.LFP: a result per kind
```

Besides **Compute**: **Raw Data** (`B.loadSessions()`) hands over each ticked dataset whole, not cut into epochs, in `B.Sessions`, and **Trials Only** its trials and digital lines alone; the **Unit classes** boxes keep single units (`su`) or any other class; **Downsample...** brings each signal to a lower rate first (`signal.downsample`). The data a run reads stay in memory, so another event, window or trial selection reads no file again: the **Cache** menu, or `B.Caching` from a script, says what is kept and how much memory it may take, and **Workers** computes datasets on process workers. Tags and [variables](Analysis-Scripting#dataset-variables) are edited from the table (`B.setTags`, `B.setVariables`), and every row of `R.rows` carries them.

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [analysis/DatasetBrowser.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/DatasetBrowser.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Public methods](#public-methods)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [DatasetBrowser.DatasetBrowser](#datasetbrowserdatasetbrowser)
  - [DatasetBrowser.aboutText](#datasetbrowserabouttext)
  - [DatasetBrowser.addDefinition](#datasetbrowseradddefinition)
  - [DatasetBrowser.addScript](#datasetbrowseraddscript)
  - [DatasetBrowser.cancel](#datasetbrowsercancel)
  - [DatasetBrowser.checkCancel](#datasetbrowsercheckcancel)
  - [DatasetBrowser.clearFilter](#datasetbrowserclearfilter)
  - [DatasetBrowser.clearLoadedData](#datasetbrowserclearloadeddata)
  - [DatasetBrowser.clearRecent](#datasetbrowserclearrecent)
  - [DatasetBrowser.clearSort](#datasetbrowserclearsort)
  - [DatasetBrowser.close](#datasetbrowserclose)
  - [DatasetBrowser.compute](#datasetbrowsercompute)
  - [DatasetBrowser.delete](#datasetbrowserdelete)
  - [DatasetBrowser.done](#datasetbrowserdone)
  - [DatasetBrowser.editDownsample](#datasetbrowsereditdownsample)
  - [DatasetBrowser.editScript](#datasetbrowsereditscript)
  - [DatasetBrowser.editTags](#datasetbrowseredittags)
  - [DatasetBrowser.editVariables](#datasetbrowsereditvariables)
  - [DatasetBrowser.exportScript](#datasetbrowserexportscript)
  - [DatasetBrowser.fillLists](#datasetbrowserfilllists)
  - [DatasetBrowser.forEach](#datasetbrowserforeach)
  - [DatasetBrowser.forget](#datasetbrowserforget)
  - [DatasetBrowser.forgetTicked](#datasetbrowserforgetticked)
  - [DatasetBrowser.formEdit](#datasetbrowserformedit)
  - [DatasetBrowser.loadSessions](#datasetbrowserloadsessions)
  - [DatasetBrowser.loadSettings](#datasetbrowserloadsettings)
  - [DatasetBrowser.notComputedText](#datasetbrowsernotcomputedtext)
  - [DatasetBrowser.noteInManifest](#datasetbrowsernoteinmanifest)
  - [DatasetBrowser.open](#datasetbrowseropen)
  - [DatasetBrowser.openFromDatabase](#datasetbrowseropenfromdatabase)
  - [DatasetBrowser.pickProbe](#datasetbrowserpickprobe)
  - [DatasetBrowser.progress](#datasetbrowserprogress)
  - [DatasetBrowser.progressFinish](#datasetbrowserprogressfinish)
  - [DatasetBrowser.progressStart](#datasetbrowserprogressstart)
  - [DatasetBrowser.progressStep](#datasetbrowserprogressstep)
  - [DatasetBrowser.raster](#datasetbrowserraster)
  - [DatasetBrowser.reasonText](#datasetbrowserreasontext)
  - [DatasetBrowser.removeDefinition](#datasetbrowserremovedefinition)
  - [DatasetBrowser.removeRecent](#datasetbrowserremoverecent)
  - [DatasetBrowser.removeScript](#datasetbrowserremovescript)
  - [DatasetBrowser.restore](#datasetbrowserrestore)
  - [DatasetBrowser.runDetails](#datasetbrowserrundetails)
  - [DatasetBrowser.runScript](#datasetbrowserrunscript)
  - [DatasetBrowser.save](#datasetbrowsersave)
  - [DatasetBrowser.saveSettings](#datasetbrowsersavesettings)
  - [DatasetBrowser.saveSettingsAs](#datasetbrowsersavesettingsas)
  - [DatasetBrowser.scan](#datasetbrowserscan)
  - [DatasetBrowser.setFilter](#datasetbrowsersetfilter)
  - [DatasetBrowser.setListSource](#datasetbrowsersetlistsource)
  - [DatasetBrowser.setTags](#datasetbrowsersettags)
  - [DatasetBrowser.setVariables](#datasetbrowsersetvariables)
  - [DatasetBrowser.showDetails](#datasetbrowsershowdetails)
  - [DatasetBrowser.showEpochs](#datasetbrowsershowepochs)
  - [DatasetBrowser.showGroupCounts](#datasetbrowsershowgroupcounts)
  - [DatasetBrowser.showProbe](#datasetbrowsershowprobe)
  - [DatasetBrowser.showRasters](#datasetbrowsershowrasters)
  - [DatasetBrowser.showShortcuts](#datasetbrowsershowshortcuts)
  - [DatasetBrowser.sortBy](#datasetbrowsersortby)
  - [DatasetBrowser.source](#datasetbrowsersource)
  - [DatasetBrowser.tick](#datasetbrowsertick)
  - [DatasetBrowser.tickShown](#datasetbrowsertickshown)
  - [DatasetBrowser.untickAll](#datasetbrowseruntickall)
  - [DatasetBrowser.useDefinition](#datasetbrowserusedefinition)
  - [DatasetBrowser.viewManifest](#datasetbrowserviewmanifest)
  - [DatasetBrowser.wait](#datasetbrowserwait)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Root` | `(1,1) string` = `""` | SetAccess=private | the project root |
| `OutputRoot` | `(1,1) string` = `""` | SetAccess=private |  |
| `NamePattern` | `(1,1) string` = `""` | SetAccess=private |  |
| `Recordings` | `(1,1) string` = `"concatenate"` | SetAccess=private |  |
| `Runner` | = `[]` | SetAccess=private | the EphysAnalysisRunner of the last scan ([] before one) |
| `Datasets` | `table` | SetAccess=private | every dataset found: key, name, subject, date, tags (";"-joined), tagSet, variables (DatasetVariables.toText), varSet (its DatasetVariables set), units, detected, behavior, signals, stamp (outputsStamp at the scan) |
| `Results` | = `[]` | SetAccess=private | the last compute's results, one per kind of data, by kind ([] before one): |
| `Sessions` | = `[]` | SetAccess=private | the last loadSessions' datasets ([] before one): a struct column of sessionData's D, on their own clock, one per dataset and kind of data (D.data) |
| `Runs` |  | SetAccess=private | the DatasetRuns holding every dataset's parts and forEach values |
| `LoadedData` |  | SetAccess=private | the DatasetCache holding each dataset's loaded data between runs (Caching) |
| `Busy` | `(1,1) logical` = `false` | SetAccess=private | the progress strip is running (progressStart .. progressFinish) |
| `CancelRequested` | `(1,1) logical` = `false` | SetAccess=private | Cancel was pressed (or cancel() called) since progressStart |
| `Fig` | = `[]` | SetAccess=private | the uifigure |
| `Ctl` | = `struct()` | SetAccess=private | the controls |
| `Sort` | = `TableSort.none()` | SetAccess=private | the table's sort (a header click; TableSort state) |
| `SettingsFile` | `(1,1) string` = `""` | SetAccess=private | the settings file last loaded or saved ("" = none): saveSettings() writes it |
| `RecentSettings` | `(:,1) string` = `strings(0, 1)` | SetAccess=private | the settings files last loaded or saved, newest first (File &gt; Recent settings) |
| `Scripts` | `(:,1) string` = `strings(0, 1)` | SetAccess=private | the post-processing scripts listed (full paths; the Script drop-down) |
| `Definitions` | = `reshape(struct('name', {}, 'ref', {}, 'window', {}, 'selection', {}), 0, 1)` | SetAccess=private | the named event, window and trials (struct column: name, ref, window, selection; the definitions drop-down) |
| `OnChange` | = `[]` |  | OnChange(B, what): "scan" \| "filter" \| "ticks" \| "tags" \| "variables" \| "settings" \| "definitions" \| "result" \| "sessions" \| "script" \| "done" \| "closed" |
| `ProgressHook` | = `[]` | Hidden | ProgressHook(B, fraction, message) after each progress call (tests) |
| `SequenceDialog` | = `[]` | Hidden, SetAccess=private | the Event sequence window (AlignControls.editSequence), when open |
| `EpochWindow` | = `[]` | Hidden, SetAccess=private | the Epoch Diagram window (showEpochs), when open |
| `CountsWindow` | = `[]` | Hidden, SetAccess=private | the Epochs per group window (showGroupCounts), when open |
| `RasterWindow` | = `[]` | Hidden, SetAccess=private | the Trial rasters window (showRasters), when open |
| `DetailsWindow` | = `[]` | Hidden, SetAccess=private | the Details window (showDetails), when open |
| `TagWindow` | = `[]` | Hidden, SetAccess=private | the tag dialog (editTags: TagDialog), when open |
| `VariableWindow` | = `[]` | Hidden, SetAccess=private | the variable dialog (editVariables: VariableDialog), when open |
| `DownsampleWindow` | = `[]` | Hidden, SetAccess=private | the Downsample signals dialog (editDownsample: DownsampleDialog), when open |
| `LastRun` | `table` = `table()` | Hidden, SetAccess=private | what the last compute, forEach or load did, a row per dataset and kind: kind, key, name, status, message, seconds (runDetails) |
| `Settings` |  | Dependent | epochMatrixSettings' struct (set: the whole struct, checked by epochMatrixSettings) |
| `Filter` |  | Dependent | struct: Subjects, ExcludeSubjects, Tags, TagMode, ExcludeTags, Search |
| `Selected` |  | Dependent | the ticked dataset keys (string column, in the datasets' order) |
| `ResultFile` |  | Dependent | the result file ("" = none) |
| `Table` |  | Dependent | the rows shown (the filter's, in the table's sort) |
| `Shown` |  | Dependent | their keys |
| `ResultCurrent` |  | Dependent | Result was computed with these settings on these ticks |
| `Computed` |  | Dependent | when Result was computed (Result.created; NaT before a compute): the last compute, or the result file's |
| `Workers` |  | Dependent | process workers compute and forEach use (0 = here; DatasetRuns.run's Workers) |
| `OnTop` |  | Dependent | the window stays above the other windows (WindowStyle "alwaysontop") |
| `Script` |  | Dependent | the post-processing script picked ("" = none; set: a file, added to Scripts) |
| `ScriptAfterCompute` |  | Dependent | Compute in the window runs Script after (the "After Compute, run" box) |
| `Caching` |  | Dependent | struct, what is kept between runs (the Cache menu; see the class help): |
| `Result` |  | Dependent, SetAccess=private | the first kind's result of the last compute (Results' first field; [] before one) |
| `ResultName` |  | Dependent, SetAccess=private | Result's default name (Result.name; "" before a compute): tags, event, trials, measure |
| `SettingsS` | = `[]` | Access=private | the full settings struct |
| `Ids` | = `struct()` | Access=private | its cache identity per kind of data (epochMatrixSettings' ID with Kind=), by kind |
| `IdText` | `(1,1) string` = `""` | Access=private | DatasetRuns.idText(Ids) |
| `PartNames` | `(1,:) string` = `strings(1, 0)` | Access=private | the Runs name of each kind's parts (epochMatrixSettings' NAME), in data's order |
| `ResultIdText` | `(1,1) string` = `""` | Access=private | ... of Results' |
| `FilterS` | = `struct()` | Access=private |  |
| `SelectedKeys` | `(:,1) string` = `strings(0, 1)` | Access=private |  |
| `HasTicks` | `(1,1) logical` = `false` | Access=private | the ticks were set (restored, given, or by a scan) |
| `ResultFileS` | `(1,1) string` = `""` | Access=private |  |
| `DefaultFile` | `(1,1) logical` = `true` | Access=private | ResultFile follows Root |
| `SavedSig` | `(1,1) string` = `""` | Access=private | the state last written to (or read from) the result file |
| `NotSavedWarned` | `(1,1) logical` = `false` | Access=private |  |
| `Failed` | = `struct('kind', {}, 'key', {}, 'stamp', {}, 'idText', {})` | Access=private | datasets whose last compute failed (an error keeps no part): kind of data, key, outputs stamp and settings id then; the Cached column says "error" while both hold |
| `Clock` | = `[]` | Access=private | ProgressClock of the strip's run |
| `RunStart` | = `[]` | Access=private | tic of the strip's run |
| `RunTitle` | `(1,1) string` = `""` | Access=private |  |
| `RunTotal` | = `[]` | Access=private |  |
| `RunFraction` | `(1,1) double` = `0` | Access=private |  |
| `LastPrint` | `(1,1) double` = `-Inf` | Access=private | seconds into the run of the last printed line |
| `ListKey` | `(1,1) string` = `""` | Access=private | the clicked row's dataset: the lists load its source |
| `TagPolicy` | `(1,1) string` = `"all"` | Access=private | the tag dialog's bulk policy last chosen ("all" \| "skip"), kept for the session |
| `ProbeKey` | `(1,1) string` = `""` | Access=private | the dataset whose probe the Channels tab draws ("" = none drawn) |
| `SettingsFolder` | `(1,1) string` = `""` | Access=private |  |
| `DoneFlag` | `(1,1) logical` = `false` | Access=private |  |
| `OwnRun` | `(1,1) logical` = `false` | Access=private | the strip's run is the browser's own scan, compute or forEach (they end it themselves) |
| `WorkersN` | `(1,1) double` = `0` | Access=private | Workers |
| `OnTopS` | `(1,1) logical` = `false` | Access=private | OnTop |
| `ScriptS` | `(1,1) string` = `""` | Access=private | Script |
| `AfterS` | `(1,1) logical` = `false` | Access=private | ScriptAfterCompute |
| `ScriptFolder` | `(1,1) string` = `""` | Access=private | the folder of the last script added (the + dialog starts there) |
| `DefinitionName` | `(1,1) string` = `""` | Access=private | the definition shown in the drop-down ("" = none): − drops it |
| `DefinitionTyped` | `(1,1) logical` = `false` | Access=private | DefinitionName was typed in the drop-down: + keeps the settings under it (replacing one of that name) |
| `Splash` | `AppSplash` = `AppSplash.empty` | Access=private | the startup window (AppSplash; open while the window is built and the root scanned) |
| `CacheS` | = `struct()` | Access=private | Caching's fields kept here (Spikes, Signals and LimitGB live in LoadedData) |
| `EarlierSettings` | = `5` | Constant | Caching.Earlier: the settings whose results are kept per dataset (DatasetRuns' MaxIds) |
| `LimitChoicesGB` | = `[1 2 4 8 16 32 64]` | Constant | the Cache menu's Memory for loaded data |
| `PrefGroup` | = `"DatasetBrowser"` | Constant |  |
| `WikiURL` | = `"https://github.com/dstolz/ephys_analysis/wiki"` | Constant | the Help menu's pages |
| `Schema` | = `"dataset-browser-results"` | Constant |  |
| `Version` | = `2` | Constant | 2: "results", one per kind of data (1: "result") |
| `DataItems` | = `["units" "detected" "LFP" "MUA" "SPIKE" "AUX"]` | Constant, Access=private |  |
| `Controls` | = `["Root" "Browse" "Pattern" "Scan" "Subject" "NotSubject" "Search" "Tags" "TagMode" "NotTags" "TickShown" "UntickAll" "Ta …` | Constant, Access=private |  |
| `MaxRecent` | = `10` | Constant, Access=private | RecentSettings' length |
| `ErrorColor` | = `[0.75 0.1 0.1]` | Constant, Access=private |  |
| `TextColor` | = `[0.25 0.25 0.25]` | Constant, Access=private |  |

#### Constructor

| Method | Description |
| --- | --- |
| [`B = DatasetBrowser(root, opts)`](#datasetbrowserdatasetbrowser) | Pick a project's datasets in a window, set the epoch settings, compute; read the result from a script. |

#### Public methods

| Method | Description |
| --- | --- |
| [`L = aboutText(B)`](#datasetbrowserabouttext) | What the About item shows besides the code's version: its git describe, the last commits of the files behind the browser, the file versions, what is loaded (a string column). |
| [`addDefinition(B, name)`](#datasetbrowseradddefinition) | Keep the settings' event, window and trials under NAME in Definitions (the + button). |
| [`addScript(B, file)`](#datasetbrowseraddscript) | List a post-processing script (a .m file) and pick it; no FILE: a file dialog (the + button). |
| [`cancel(B)`](#datasetbrowsercancel) | Ask the running scan, compute, forEach or script loop to stop (the Cancel button). |
| [`checkCancel(B)`](#datasetbrowsercheckcancel) | Throw DatasetBrowser:Canceled once Cancel was pressed. |
| [`clearFilter(B)`](#datasetbrowserclearfilter) | Show every dataset. |
| [`clearLoadedData(B)`](#datasetbrowserclearloadeddata) | Free the data held in memory (LoadedData): the next run reads its datasets from disk again. |
| [`clearRecent(B)`](#datasetbrowserclearrecent) | Empty RecentSettings; the files stay. |
| [`clearSort(B)`](#datasetbrowserclearsort) | The rows in the scan's order again. |
| [`close(B)`](#datasetbrowserclose) | Close the window (its preferences and, when changed, the result file are saved; the loaded data freed); B stays. |
| [`[R, Rs] = compute(B, opts)`](#datasetbrowsercompute) | epochMatrix over the ticked datasets with Settings, once per kind of data; the parts kept in Runs. |
| [`delete(B)`](#datasetbrowserdelete) |  |
| [`done(B)`](#datasetbrowserdone) | Let wait return (a Compute from the window calls it): the state is saved (when it changed) and wait returns; the window stays. |
| [`dlg = editDownsample(B)`](#datasetbrowsereditdownsample) | The Downsample signals dialog (DownsampleDialog): the rate each signal is brought to before Compute or Raw Data. |
| [`editScript(B, file)`](#datasetbrowsereditscript) | Open a script (default Script) in the MATLAB editor. |
| [`dlg = editTags(B, keys)`](#datasetbrowseredittags) | Edit datasets' tags in the tag dialog (TagDialog); OK writes them to the datasets' manifests. |
| [`dlg = editVariables(B, keys)`](#datasetbrowsereditvariables) | Edit datasets' variables in the variable dialog (VariableDialog); OK writes them to the datasets' manifests. |
| [`txt = exportScript(B, file)`](#datasetbrowserexportscript) | A script that computes Settings on the ticked datasets without the window; no FILE: a file dialog. |
| [`fillLists(B)`](#datasetbrowserfilllists) | Offer the lines and trial parameters of one dataset in the form's lists. |
| [`[values, T] = forEach(B, fn, opts)`](#datasetbrowserforeach) | FN(SRC) or FN(SRC, INFO) over datasets, each value kept in Runs (DatasetRuns.run). |
| [`forget(B, varargin)`](#datasetbrowserforget) | Drop kept parts: forget(B), forget(B, NAME) or forget(B, NAME, KEYS) (DatasetRuns.forget). |
| [`forgetTicked(B)`](#datasetbrowserforgetticked) | Drop the ticked datasets' parts for the current Data, every kind of it (the table's context menu). |
| [`formEdit(B, control, value)`](#datasetbrowserformedit) | Put VALUE in the form control CONTROL (a field of Ctl or of Ctl.Align) and apply it, as an edit there. |
| [`[D, T] = loadSessions(B, opts)`](#datasetbrowserloadsessions) | The ticked datasets on their own clock, not cut into epochs (sessionData), in B.Sessions. |
| [`loadSettings(B, file)`](#datasetbrowserloadsettings) | Settings from a .json settings file (epochMatrixSettings(FILE)); no FILE: a file dialog. |
| [`s = notComputedText(B)`](#datasetbrowsernotcomputedtext) | "2 not computed: recA (no sorted units), recB (error: ...)" for the last run; "" when every dataset gave something. |
| [`noteInManifest(B, keys, tool, details, varargin)`](#datasetbrowsernoteinmanifest) | Record in the manifest of each dataset in KEYS that a script processed it (addToManifest). |
| [`msg = openFromDatabase(B, folders)`](#datasetbrowseropenfromdatabase) | Recordings found in the lab database, as the ticked datasets (File &gt; Open from database...). |
| [`pickProbe(B, kind, value)`](#datasetbrowserpickprobe) | A click on the probe: KIND "site" toggles recording channel VALUE, "shank" shank VALUE; applied. |
| [`progress(B, fraction, message)`](#datasetbrowserprogress) | Show FRACTION (0..1) done and MESSAGE; Cancel clicks are taken here (drawnow limitrate). |
| [`progressFinish(B, message)`](#datasetbrowserprogressfinish) | End the run: the bar full, "done in ...", Cancel off, Busy false. |
| [`progressStart(B, title, opts)`](#datasetbrowserprogressstart) | Start a run on the strip: clock reset, Cancel on, Busy, the other controls off. |
| [`progressStep(B, i, message)`](#datasetbrowserprogressstep) | Step I of Total: fraction I/Total, MESSAGE prefixed "I/Total" (without Total: "I"). |
| [`X = raster(B, row, opts)`](#datasetbrowserraster) | Row ROW of Result trial by trial (epochMatrixRaster): its epochs, spikes or traces. |
| [`removeDefinition(B, name)`](#datasetbrowserremovedefinition) | Drop definition NAME (no NAME: the one shown) from Definitions; the settings stay (the − button). |
| [`removeRecent(B, file)`](#datasetbrowserremoverecent) | Drop FILE (one or several) from RecentSettings (case ignored); the files stay. |
| [`removeScript(B, file)`](#datasetbrowserremovescript) | Take a script (default Script) off the list; the file stays. The next one listed is picked. |
| [`restore(B, file)`](#datasetbrowserrestore) | Take the ticks, filter, settings, results and Runs from a result file (default ResultFile). |
| [`T = runDetails(B)`](#datasetbrowserrundetails) | What the last compute, forEach or load did, a row per dataset and kind of data: Dataset, Data, Status, Reason, Seconds. |
| [`runScript(B, file)`](#datasetbrowserrunscript) | Run a post-processing script (default Script) in the base workspace, with this browser there as B. |
| [`tf = save(B, file)`](#datasetbrowsersave) | Write the result file (default ResultFile): the state, Results and Runs (Runs only with Caching.SaveResults). TF: written. |
| [`saveSettings(B, file)`](#datasetbrowsersavesettings) | Write Settings and Definitions to a .json settings file; no FILE: SettingsFile, else a file dialog. |
| [`saveSettingsAs(B)`](#datasetbrowsersavesettingsas) | Write Settings to a .json settings file picked in a file dialog. |
| [`scan(B, opts)`](#datasetbrowserscan) | Find the root's datasets: which outputs each has and its tags (no source is loaded). |
| [`setFilter(B, opts)`](#datasetbrowsersetfilter) | Set some of the filter's terms (datasetFilter's options); the others stay. |
| [`setListSource(B, key)`](#datasetbrowsersetlistsource) | The dataset whose lines and parameters the form's lists offer (a clicked row). |
| [`setTags(B, keys, opts)`](#datasetbrowsersettags) | Change datasets' tags from a script: B.setTags(KEYS, Set=, Add=, Remove=). |
| [`setVariables(B, keys, opts)`](#datasetbrowsersetvariables) | Set or remove datasets' variables from a script: B.setVariables(KEYS, Name=, Value=, ...). |
| [`w = showDetails(B)`](#datasetbrowsershowdetails) | The Details window: runDetails in a table, errors and skips in red (Details..., the table's right-click menu). |
| [`showEpochs(B)`](#datasetbrowsershowepochs) | The Epoch Diagram window (EpochDiagram): how the settings cut one dataset into epochs. |
| [`showGroupCounts(B)`](#datasetbrowsershowgroupcounts) | The Epochs per group window (EpochGroupCounts): one dataset's epochs counted by group. |
| [`showProbe(B)`](#datasetbrowsershowprobe) | The Channels tab shown, the probe of one dataset drawn (the clicked row's, else the first ticked). |
| [`showRasters(B, row)`](#datasetbrowsershowrasters) | The Trial rasters window (TrialRaster): row ROW of Result trial by trial. |
| [`w = showShortcuts(B)`](#datasetbrowsershowshortcuts) | A small window that lists the keys and the right-click menus (Help &gt; Keyboard shortcuts and right-click menus). |
| [`sortBy(B, column, direction)`](#datasetbrowsersortby) | Sort the table by COLUMN (a column name), "ascend" (default) or "descend", as a header click. |
| [`src = source(B, key)`](#datasetbrowsersource) | The analysis source of dataset KEY (a key, name or index), loaded once by the runner. |
| [`tick(B, keys, tf)`](#datasetbrowsertick) | Tick (TF true, the default) or untick the datasets KEYS (keys or names). |
| [`tickShown(B)`](#datasetbrowsertickshown) | Tick the datasets shown, untick those the filter hides. |
| [`untickAll(B)`](#datasetbrowseruntickall) | Untick every dataset, shown or hidden. |
| [`useDefinition(B, name)`](#datasetbrowserusedefinition) | Definition NAME's event, window and trials into Settings; the other settings stay (a pick in the drop-down). |
| [`v = viewManifest(B, key)`](#datasetbrowserviewmanifest) | Open a dataset's manifest in a ManifestViewerApp window (the table's right-click menu, File menu). |
| [`wait(B, opts)`](#datasetbrowserwait) | Block until a Compute from the window finishes, done() is called or the window closes (returns at once when hidden or closed). |

#### Static methods

| Method | Description |
| --- | --- |
| [`B = open(root, varargin)`](#datasetbrowseropen) | The browser whose window is open on ROOT, else DatasetBrowser(ROOT, ...). |
| [`r = reasonText(status, message, name)`](#datasetbrowserreasontext) | A short reason for a dataset that gave nothing: "no sorted units" (skipped), "error: ..." (failed), "no rows". |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `about(B)` | private | The About dialog (showAbout) with aboutText. |
| `afterRun(B, t0)` | private | After a compute or forEach: the table's Cached column; the result file when parts were added. |
| `applyCaching(B, c)` | private | Take the fields of C (some of Caching's): checked, then set (LoadedData, Runs' MaxIds, the menu). |
| `S = applyControl(~, S, name, v)` | private | S with control NAME's value V put in its field (the other fields as they were). |
| `applyEnable(B)` | private | Only the blocks matching the kinds of Data are on (and within them what applies); all off while Busy. |
| `c = beginOwnRun(B)` | private | Mark the strip's run as the browser's own until C is cleared (scan, compute, forEach). |
| `s = browserState(B)` | private |  |
| `build(B, prefs)` | private |  |
| `T = buildTable(B)` | private | The rows shown: the filter's, in the table's sort, Idx the dataset's row of Datasets. |
| `changed(B, what)` | private |  |
| `f = checkFilter(in, f)` | private, Static | F with the terms of IN (a struct of setFilter's options) put in, as text. |
| `closeSequenceDialog(B)` | private |  |
| `closeWindows(B)` | private | The Event sequence, Epoch Diagram, Epochs per group and Trial rasters windows and the tag dialog go (the dialog as canceled). |
| `colorRows(tbl, cached)` | private, Static | Tint each row by its Cached text: green cached, yellow old, red skipped or error; others plain. |
| `s = dataStamp(stamp)` | private, Static | A dataset's stamp (outputsStamp) without its manifest's line: what tells whether its data files changed. |
| `c = defaultCaching()` | private, Static | Caching's defaults but Spikes, Signals and LimitGB (LoadedData's): everything kept, but Raw Data's loads. |
| `file = defaultFile(root)` | private, Static |  |
| `gb = defaultLimitGB()` | private, Static | The default memory for loaded data: a quarter of this machine's RAM, among LimitChoicesGB (4 when unknown). |
| `k = definitionIndex(B, name)` | private |  |
| `editSequence(B, holder, lineCtl, edgeCtl, done)` | private | The Event sequence window on HOLDER's steps, its lines from one dataset (fillLists). |
| `D = emptyDatasets()` | private, Static |  |
| `endOwnRun(B, prev)` | private |  |
| `endRun(B, message)` | private | A run that ends early (an error, a cancel): its bar stays, Busy off. |
| `keys = failedKeys(B)` | private | The keys of the datasets whose last compute failed with the current settings and outputs. |
| `keep = filterKeep(B, D)` | private |  |
| `finishRun(B, message, full)` | private | End the strip's run: FULL fills the bar; the time taken; Busy off. |
| `forgetAll(B)` | private | Drop every kept result (Cache &gt; Forget all computed results). |
| `tf = headless(B)` | private |  |
| `I = info(B, keys)` | private |  |
| `tf = isBundledScript(files)` | private, Static | True for each file in scriptsFolder itself (always listed, never removed). |
| `tf = isCurrent(B, d)` | private | Definition D's event, window and trials are the settings' (as their cache identity's text). |
| `keepLoaded(B, r, D)` | private | A new scan's runner R and datasets D: the unchanged datasets' loaded data (and sources) move to R. |
| `tf = keeps(B, situation)` | private | The runs of SITUATION ("Compute", "RawData", "Scripts") keep the data they load. |
| `keys = keysOf(B, keys)` | private | Dataset keys of KEYS (keys, names or indices of Datasets); unknown ones raise UnknownDataset once scanned. |
| `s = lastCommit(folder, file)` | private, Static | "hash date subject" of the last commit that touched FILE (under FOLDER); "unknown" when git cannot tell. |
| `key = listKey(B)` | private |  |
| `fn = localFcn(B, situation)` | private | The LocalFcn of a run of SITUATION with Workers: a dataset held here is computed here, and with Here the others while the data fit. |
| `s = nameOf(B, R)` | private | Result R's default name (R.name, ResultName): tags, event, trials and measure, as one identifier. |
| `needRunner(B)` | private |  |
| `f = noFilter()` | private, Static |  |
| `noteRun(B, kind, T)` | private | Add what a run did to LastRun: one row per dataset of T (key, name, status, message, seconds; a result's datasets table also has nRows). |
| `onAlignEdit(B)` | private | The event, window and selection the controls show into the settings, checked; undone when they do not fit. |
| `onBrowse(B)` | private |  |
| `onCompute(B)` | private | The Compute button: compute (and run the script), then let wait return; the window stays. |
| `onDefinitionAdd(B)` | private | The + button: a new definition, or the settings under a name typed in the box. |
| `onDefinitionPick(B, evt)` | private | A name picked from the drop-down is applied; a typed one waits for + (it may be new). |
| `onDownsampleDone(B, r)` | private | The Downsample signals dialog closed: OK's rates into the settings (R = [], Cancel: nothing changes). |
| `onEditTagsTicked(B)` | private | The right-click menu's Edit tags (ticked)...: the tag dialog on the ticked datasets. |
| `onEditVariablesTicked(B)` | private | The right-click menu's Edit variables (ticked)...: the variable dialog on the ticked datasets. |
| `onFilterControls(B)` | private |  |
| `onFormEdit(B, name)` | private | Merge one control's value into the settings and check them; undo it when they do not fit. |
| `onLoadSessions(B, trialsOnly)` | private | The Raw Data (Trials Only) button: load (and run the script), then let wait return; the window stays. |
| `onProbePick(B, channels, shanks)` | private | The probe's picks (or All: both blank) into the settings of the data computed; undone when they do not fit. |
| `onSearchTyping(B, text)` | private | The search as typed (the field itself is left alone while it is being edited). |
| `onTableClicked(B, evt)` | private | A click on a Tags or Variables cell: the tag (editTags) or variable dialog (editVariables) on that row's dataset alone. |
| `onTableEdit(B, evt)` | private | A Use tick: the row's dataset (through Idx), whatever the sort. |
| `onTableSelect(B, evt)` | private |  |
| `onTableSorted(B, evt)` | private |  |
| `onTagsDone(B, keys, r)` | private | The tag dialog closed: write the new sets (KEYS(k) gets R.sets{k} where R.applied(k)) and say what was done. |
| `onVariablesDone(B, keys, r)` | private | The variable dialog closed: write each changed dataset's new set and say what was done. |
| `onWorkers(B, n)` | private |  |
| `openHelp(B, page)` | private | Open a wiki page ("" = the front page) in the system browser. |
| `n = openPoolWorkers()` | private, Static | Workers of the open process pool (0 when none is open or the toolbox is missing). |
| `file = pickFile(B, how)` | private |  |
| `file = pickScript(B)` | private | A .m file from a dialog, starting in the folder of the last one added ("" when canceled). |
| `file = pickScriptFile(B)` | private | A .m file to write (exportScript), named after the result when it is current ("" when canceled). |
| `pickScriptFrom(B, file)` | private |  |
| `D = readDatasets(B, r)` | private | One row per dataset of the runner: which outputs it has, its subject, day, tags, variables and outputs' stamp. |
| `p = readPrefs()` | private, Static |  |
| `readScriptPrefs(B, prefs)` | private | Scripts, Script, ScriptAfterCompute and the folder from the preferences. |
| `recordFailures(B, kind, keys, T)` | private | Remember which of KEYS failed in compute's run T for data KIND (the Cached column's "error"). |
| `refreshAll(B)` | private |  |
| `refreshCacheMenu(B)` | private | The Cache menu's checks and the memory the loaded data take. |
| `refreshDataNote(B)` | private | For each kind of Data: how many ticked datasets lack it (they are skipped for it). |
| `refreshDefinitions(B)` | private | The definitions drop-down from Definitions: the one the settings match shown, else "changed". |
| `refreshDownsample(B)` | private | The Downsample... button: amber, with the rates in its tooltip, while any signal has a rate. |
| `refreshEpochs(B)` | private | Redraw the Epoch Diagram window, when open, with the settings and the lists' dataset. |
| `refreshFileMenu(B)` | private | File &gt; Recent settings from RecentSettings (a missing file grayed), and the settings file's label. |
| `refreshFilterControls(B)` | private |  |
| `refreshForm(B)` | private | Every form control from Settings. |
| `refreshGroupCounts(B)` | private | Redraw the Epochs per group window, when open, with the settings and the lists' dataset. |
| `refreshProbe(B)` | private | The Channels tab, when shown: the probe of the lists' dataset drawn (read once per dataset), with a note. |
| `refreshRasters(B)` | private | Redraw the Trial rasters window, when open, with Result (its row kept when Result has it). |
| `refreshScripts(B)` | private | The post-processing row from Scripts (a missing file marked), Script and ScriptAfterCompute. |
| `refreshSummary(B)` | private |  |
| `refreshTable(B)` | private |  |
| `fn = releaseFcn(B, situation)` | private | The ReleaseFcn of a run of SITUATION: LoadedData keeps what it loaded (or only what it held). |
| `tf = renormalize(B)` | private | Results of these settings but for normalize: each normalized again in place (nothing computed). |
| `reportNotComputed(B)` | private | Name the datasets the last run did not compute in the status line (red when one failed). |
| `R = restoreEpochs(B, R, file)` | private | R.epochs again from the kept parts (save leaves them out of the result, as the parts hold them). |
| `restoreFile(B, file, takeRoot)` | private | Read a result file; TAKEROOT: also its root when B has none. |
| `[tf, why] = resultState(B)` | private | Whether Results match the settings (every kind of Data) and the ticks, and what differs. |
| `tf = sameRoot(a, b)` | private, Static | A and B name one folder: / or \, a trailing separator and (on Windows) case ignored. |
| `saveIfChanged(B)` | private |  |
| `savePrefs(B)` | private |  |
| `say(B, msg)` | private | epochMatrix's line per dataset: the status line. |
| `scanProgress(B, f, m)` | private |  |
| `d = scriptsFolder()` | private, Static | analysis\browser_scripts: the post-processing scripts that come with the browser. |
| `keys = selectedRowKeys(B)` | private | The datasets of the rows selected in the table, in its order; none without a window. |
| `setAfterFrom(B, tf)` | private |  |
| `setBar(B, f)` | private | The bar: two weighted columns (setRunBar's drawing). |
| `setBusyUI(B, tf)` | private |  |
| `setOnTopFrom(B, tf)` | private |  |
| `setResults(B, Rs)` | private | Rs (a result per kind, by kind) as Results, with their cache identity (to tell whether they are current). |
| `setSettings(B, S, announce)` | private | Check S (epochMatrixSettings) and take it: the form, the Cached column, the summary. |
| `setStatus(B, text, isError)` | private |  |
| `setTicks(B, keys)` | private |  |
| `L = settingsCode(S)` | private, Static | Lines "S = epochMatrixSettings([], ...);" with only what S changes from the defaults. |
| `showFilterHelp(B)` | private | What a trial filter can use, with the trial columns of the lists' dataset. |
| `tf = skipAsked(splash)` | private, Static | The startup window's "Skip scan" button was pressed (AppSplash.skipRequested, when it has one). |
| `s = stampOf(B, key)` | private | The stamp of dataset KEY's outputs at the last scan ("" for a key not listed). |
| `sig = stateSig(B)` | private | The text of what the result file holds, to tell whether it changed. |
| `styleDetails(tbl, T)` | private, Static | The Details table: errors in red, skipped and no-rows datasets in dark amber. |
| `s = summaryText(B)` | private | "812 units × 200 bins × 5 groups from 32 of 34 datasets; 1 computed, 33 reused", or why it is out of date. |
| `switchRoot(B, root)` | private | Take another root: its own result file when ResultFile follows the root. |
| `takeRuns(B, runs)` | private | RUNS as Runs, keeping as many settings' results per dataset as Caching.Earlier asks. |
| `takeSettings(B, S)` | private | S (checked) as Settings, with each kind's cache identity and parts' name (epochMatrixSettings with Kind=). |
| `keys = tickedKeys(B)` | private |  |
| `tookFile(B, file)` | private | FILE was loaded or saved: SettingsFile, its folder, the top of RecentSettings. |
| `tf = uiOk(B)` | private |  |
| `uiRun(B, fcn)` | private | Run a control's action; its error goes to the status line. |
| `failed = writeTags(B, keys, sets)` | private | Write each dataset's new tag set (KEYS(j) gets SETS{j}) to its manifest; Datasets, the table and loaded sources follow. |
| `[failed, added] = writeVariables(B, keys, sets, renamed)` | private | Write each dataset's new set (KEYS(j) gets SETS{j}, renames RENAMED{j}) to its manifest; Datasets, the table and loaded sources follow. |

#### Method details

##### DatasetBrowser.DatasetBrowser

```matlab
B = DatasetBrowser(root, opts)
```

Pick a project's datasets in a window, set the epoch settings, compute; read the result from a script.

Source: [analysis/DatasetBrowser.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/DatasetBrowser.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `root` | `(1,1) string` | `""` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `NamePattern` | `(1,1) string` | *(none: absent unless given)* |  |
| `OutputRoot` | `(1,1) string` | *(none: absent unless given)* |  |
| `Recordings` | `(1,1) string` | *(none: absent unless given)* |  |
| `Settings` |  | `[]` |  |
| `Filter` |  | `[]` |  |
| `ResultFile` | `(1,1) string` | `""` |  |
| `Visible` | `(1,1) logical` | `true` |  |
| `Scan` | `(1,1) logical` | `true` |  |
| `Workers` | `(1,1) double` | *(none: absent unless given)* | `mustBeInteger, mustBeNonnegative` |
| `Splash` | `(1,1) logical` | `~batchStartupOptionUsed()` | no one watches a -batch run |

<details><summary>Help text</summary>

```text
  B = DatasetBrowser(ROOT) scans the project ROOT (an EphysProject root,
  or a copy of its output root), lists its datasets in a window where
  they are filtered, searched and ticked, holds the settings of
  epochMatrix in a form (the event, its sequence, the window and the
  trial selection in the analysis app's controls, AlignControls), and
  computes data(row, time, group) over the ticked datasets. A script
  waits for the window and reads the
  result through the handle:

    B = DatasetBrowser(root, Settings="ofc_hit_depth.json");
    B.wait();          % tick, adjust, Compute
    R = B.Result;      % R.data, R.rows, R.t, R.groupLabels, R.settings

  Or it goes on with the result it has and leaves the window open for
  later changes: DatasetBrowser.open returns the window already open
  on ROOT (whatever the script's variables), else opens one.

    B = DatasetBrowser.open(root);
    if isempty(B.Result), B.wait(); end   % nothing computed yet
    R = B.Result;      % after a Compute in the window, run again

  Without a window the same methods work:

    B = DatasetBrowser(root, Visible=false);
    B.setFilter(ExcludeSubjects="SUBJ-ID-1255", Tags=["ofc" "perceptual_training"], TagMode="all");
    B.tickShown();
    B.Settings = epochMatrixSettings(B.Settings, data="detected", binSec=0.01);
    R = B.compute();

  Options
    NamePattern  the project's name pattern (default: the result
                 file's, else the last one used, else
                 EphysDataset.DefaultNamePattern)
    OutputRoot   the project's output root ("" = outputs beside the
                 recordings)
    Recordings   Open Ephys sessions with several recordings:
                 "concatenate" (default) | "separate" | "single"
    Settings     epochMatrixSettings' settings: a struct or a .json file
    Filter       a struct of setFilter's options
    ResultFile   default <ROOT>\DatasetBrowser_results.mat
    Visible      false: no window shows (tests, scripts)
    Scan         false: only restore the result file (B.Result) without
                 touching the share
    Workers      process workers compute and forEach compute the
                 datasets on (B.Workers; the Workers field beside
                 Cancel): 0 = here, one after the other; N >= 1 = up to
                 N datasets at once (Parallel Computing Toolbox;
                 DatasetRuns.run's Workers). Default: all workers of a
                 process pool already open, else the last one set,
                 else 0
  On opening, the ticks, filter, settings and result saved in the result
  file are restored, unless the options set them. With no saved state,
  the first scan ticks what the filter shows.

  Scanning reads each dataset's outputs (which files exist, the manifest's
  tags, the stamp of its outputs: outputsStamp, whose one listing of
  the sorting folder replaces the check for a sort) but loads no
  source; the line and parameter lists of the form load one source
  when opened (the clicked row's, else the first ticked dataset's).
  Every dataset's part is kept in Runs (DatasetRuns,
  "epochMatrix/<data>", or "epochMatrix/<data>/epochs" with Keep each
  epoch; one per kind of data) with the stamp of the scan: ticking a new
  dataset computes only that one, a settings change computes all
  again (but Normalize: it normalizes the result again in place,
  epochMatrixNormalize, and computes nothing), and a dataset whose
  outputs changed (a new sort, phy curation, a new spikes file, ...;
  seen at the next Scan) is computed again, a skipped one tried again. The Cached column says
  "✓ <n> units" (or "<n> channels" for signals: the rows the dataset adds to the result), "skipped", "old" (another settings id or another
  stamp: Compute computes it again) or nothing; with several kinds of
  data, "✓ 12 units, 32 LFP" once every kind is cached (a kind the
  dataset lacks: "AUX skipped"), "old" when one is old. The result file (-v7.3,
  written through a temporary file) holds the browser's state, the
  result and Runs; it is written after a compute or forEach that added
  parts (a canceled one too), on done and on close when the state
  changed. A root that cannot be written keeps them in memory, with
  the warning DatasetBrowser:NotSaved. Kept parts of an older
  DatasetRuns version are not restored (DatasetRuns:OldVersion): they
  are computed again.

  Caching (the Cache menu; Caching from a script) keeps two things, so
  that a change of settings reads nothing from disk again:
    Computed results: each dataset's part (above) is reused while the
      settings and its outputs are the same (Results: "Reuse computed
      results"; off, every Compute and forEach computes every dataset
      again). Earlier: "Keep results of earlier settings" keeps the
      parts of the last EarlierSettings settings per dataset (DatasetRuns'
      MaxIds), so switching back (Hit, Miss, then Hit again) computes
      nothing. SaveResults: "Save computed results in the result
      file" (off: a smaller file; computed again after a restart).
    Loaded data (LoadedData, a DatasetCache): what a run reads from
      disk for a dataset (the spikes file, the sorting, the signals)
      stays in memory, so the next Compute with another event,
      window, trial selection, bin or measure reads no file. Spikes,
      Signals: which data are kept; LimitGB: the most they may take
      (the datasets used least recently go first); Compute, RawData,
      Scripts: which runs keep what they load (Compute, Raw Data,
      forEach; a run that does not still uses the data held). With
      Workers, Compute and Raw Data compute a dataset whose data are
      held here, not on a worker; and with Here ("Compute here while
      the data fit") they load the others here too until LimitGB is
      reached, so their data stay for the next run (what a worker
      loads stays on the worker). A new Scan keeps the data of the
      datasets whose files did not change (a tag edit included);
      another root, Clear loaded data (clearLoadedData) and closing
      the window free them.

  The progress strip at the bottom is the browser's and a script's:
    B.progressStart("Histograms", Total=nS);
    for si = 1:nS
        B.progressStep(si, sprintf("Session %d", si));
        if B.CancelRequested, break, end     % or B.checkCancel()
        ...
    end
    B.progressFinish("Histograms done");
  Scan, compute and forEach drive it too (a compute inside a script's
  run takes the strip over). While Busy, every control but Cancel is
  off. checkCancel, once Cancel was pressed, ends a script's run as
  "Canceled" (the bar as it was, the controls on) before it throws. A
  script that stopped on an error leaves its run open: pressing
  Cancel a second time ends it ("Canceled"). The browser's own scan,
  compute and forEach end their runs themselves; a second Cancel does
  not end them early. With Visible=false, or once the window is
  closed, the same calls print a line to the command window at most
  every 2 s, and one at the finish.

  Startup: a small window (AppSplash) shows the name, version and a
  progress bar while the window is built hidden, the last session
  restored and the root scanned; then the window shows. Splash=false
  starts without it (the default under -batch and with Visible=false).

  Methods (each control's action has one)
    scan(B, Root=, NamePattern=)       find the datasets (the Scan button)
    MSG = openFromDatabase(B, FOLDERS) recordings found in the lab database (their output
                                       folders): the folder holding them as the root, scanned,
                                       them ticked (File > Open from database...: LabLocatorDialog)
    setFilter(B, Subjects=, ExcludeSubjects=, Tags=, TagMode=, ExcludeTags=, Search=)
    clearFilter(B); tick(B, KEYS, TF); tickShown(B); untickAll(B)
    sortBy(B, COLUMN, DIRECTION); clearSort(B); setListSource(B, KEY)
    formEdit(B, CONTROL, VALUE)        a form control edited (Ctl.<CONTROL>, or Ctl.Align.<CONTROL>)
    fillLists(B)                       fill the line / parameter lists
    DLG = editDownsample(B)            the Downsample signals dialog (DownsampleDialog): the rate
                                       each signal (LFP, MUA, SPIKE, AUX) is brought to, anti-
                                       aliased, before Compute or Raw Data (Settings.signal.downsample;
                                       the Downsample... button beside the Data boxes)
    showEpochs(B)                      the Epoch Diagram window (EpochDiagram) of one dataset
    showGroupCounts(B)                 the Epochs per group window (EpochGroupCounts) of one dataset:
                                       a bar per group (Group by) with its epochs, its trials
    showProbe(B)                       the Channels tab, its probe drawn (one dataset's)
    pickProbe(B, KIND, VALUE)          a click on the probe: KIND "site" (a recording
                                       channel) or "shank"; the click's toggle, applied
    showRasters(B, ROW)                the Trial rasters window (TrialRaster) on row ROW of
                                       Result (needs Keep single trials)
    X = raster(B, ROW, Order=)         row ROW of Result trial by trial (epochMatrixRaster)
    SRC = source(B, KEY)
    [R, Rs] = compute(B, Recompute=false, RunScript=false)   R: Result, Rs: Results (a result per
                 kind of data); RunScript: then runScript (the Compute button passes
                 ScriptAfterCompute)
    [D, T] = loadSessions(B, RunScript=false, TrialsOnly=false)   the ticked datasets on their own
                 clock, not cut into epochs, in B.Sessions (sessionData; one per dataset and kind
                 of data; the Raw Data button); TrialsOnly: trials and digital lines,
                 no spikes or signal (Trials Only)
    [VALUES, T] = forEach(B, FN, Name=, Id=, Datasets=, Recompute=, SkipIds=)
                 FN(SRC) or FN(SRC, INFO) per dataset, kept in Runs
                 (DatasetRuns.run); Name defaults to "forEach/" + func2str(FN)
    forget(B, NAME, KEYS); forgetTicked(B)   (nothing ticked: nothing dropped; forget(B): every
                 computed result, Cache > Forget all computed results)
    clearLoadedData(B)                 free the data held in memory (Cache > Clear loaded data)
    DLG = editTags(B, KEYS)            the tag dialog (TagDialog) on datasets (default: the rows
                                       selected, else the clicked one; a click on a Tags cell,
                                       the right-click menu); OK writes them to the manifests
    setTags(B, KEYS, Set=, Add=, Remove=)   the same from a script (writeManifestTags)
    DLG = editVariables(B, KEYS)       the variable dialog (VariableDialog: a row per dataset, a
                                       column per variable) on datasets (default: the rows selected,
                                       else the clicked one; a click on a Variables cell, the
                                       right-click menu); OK writes them to the manifests, logged
    setVariables(B, KEYS, Name=, Value=, Label=, Units=, Description=, Remove=)
                                       the same from a script (writeManifestVariables)
    loadSettings(B, FILE)              (no FILE: a file dialog; File > Load settings)
    saveSettings(B, FILE)              (no FILE: SettingsFile, else a file dialog; File > Save settings)
    saveSettingsAs(B)                  a file dialog (File > Save settings as)
    TXT = exportScript(B, FILE)        a script computing Settings on the ticked datasets
                                       without the window: EphysAnalysisConfig (the keys),
                                       epochMatrixSettings (what differs from the defaults),
                                       epochMatrix (no FILE: a file dialog; "": text only;
                                       File > Export compute script)
    removeRecent(B, FILE); clearRecent(B)   File > Recent settings' list (RecentSettings)
    addDefinition(B, NAME); useDefinition(B, NAME); removeDefinition(B, NAME)
                                       Definitions: named event, window and trials (the
                                       Event & trial definitions panel: +, the drop-down, −)
    save(B, FILE); restore(B, FILE)    the result file
    runScript(B, FILE)                 a post-processing script (default Script) in the base
                                       workspace, with B there (the Run now button)
    addScript(B, FILE); removeScript(B, FILE); editScript(B, FILE)   the Scripts list (+, −, Edit;
                                       addScript with no FILE: a file dialog; a script of
                                       analysis\browser_scripts cannot be removed)
    progressStart, progress, progressStep, checkCancel, progressFinish, cancel
    wait(B, Timeout=Inf); done(B); close(B)
    B = DatasetBrowser.open(ROOT, ...)   the window open on ROOT, else a new browser
  Closing the window keeps the object: Result, compute and forEach work.

  Post-processing scripts: the "Post-processing script" box under
  Compute lists scripts (Scripts; + adds one, − takes the one shown
  off the list, Edit opens it). With "Run it after each Compute or
  Load" (ScriptAfterCompute) ticked, Compute and Raw Data
  run the picked one (Script) in the base workspace once the data are
  in, with this browser put there as B (the script reads R = B.Result
  or S = B.Sessions); "Run now" runs it on them as they are. Its
  variables stay in the workspace. Every script in
  analysis\browser_scripts is always listed, first (found again at
  each start; − cannot take one off); + and − add and remove scripts
  from anywhere else, and those are what the Scripts preference keeps.

  Event & trial definitions: the panel under the tabs keeps named
  sets of the Event and Trials tabs' settings (the event and its
  sequence, the epoch window, the trial selection) to switch between
  (Definitions). + adds the tabs' settings as a new definition, named
  from the event and trials part of ResultName ("StimOnset_Hit",
  numbered when taken); with a
  name typed in the drop-down, under that name, replacing a definition
  of that name. Picking a name from the drop-down puts its
  event, window and trials in the settings; data, channels, measure and
  normalization stay as they are. − drops the definition shown. The
  drop-down shows the definition the settings match, and "changed" once
  they differ from the one shown. The definitions are saved in the
  settings file ("definitions" beside "settings"; File > Save settings)
  and come back with File > Load settings (a file without them: none),
  and in the result file with the rest of the state.

  Several kinds of data: Data is a box per kind (Settings.data a
  string row, e.g. ["units" "LFP"]); tick one or more. Compute gives
  a result per kind, each computed on its own (epochMatrixSettings(S,
  Kind=K)) with the same event, window, trials and normalization, in
  B.Results by kind (B.Results.LFP); B.Result is the first kind's.
  The Measure tab's Spikes block applies to units and detected, its
  Signals block to the signals; the Channels tab's shanks and
  channels are one pick for every probe kind (units.* and signal.*
  set together), and AUX, which has no probe, keeps all its columns
  (and Magnitude is AUX's) when other kinds are ticked. Load whole
  recordings gives an entry per dataset and kind.

  Whole recordings: Raw Data (loadSessions) is the browser
  as a way in to the data, not a compute. Each ticked dataset's
  spike trains (Data units or detected: the units Compute uses) or
  its whole signal (LFP, MUA, SPIKE, AUX: the channels the Channels
  tab keeps) comes on the recording's own clock, with every trial
  (the Trials tab's selection marked: kept, group, groups) and every
  digital line (events, and eventsContinuous on the clock of the
  spikes), into B.Sessions, one struct per dataset and kind of Data
  (sessionData's fields; D.data the kind; pair a dataset's kinds by
  D.key). A dataset that lacks one of the kinds has no entry for it.
  The event window, the measure and normalization are not
  used. No result is kept or saved in the result file (the data read
  are kept in memory only with Caching.RawData); signals are
  whole (GBs per dataset). Trials Only (TrialsOnly=true) brings
  the same without the spikes or signal: only the trials and the
  digital lines (D.data "trials"), one per dataset.

  Trial rasters: with "Keep single trials, not just averages"
  (Measure tab) ticked, Compute keeps every epoch, and showRasters(B)
  opens a window on one row of Result (the first kind's; for another,
  epochMatrixRaster(B.Results.LFP, ROW)) at a time: a unit's raster
  (a line of spikes per epoch) or a channel's epochs as an image, by
  group or by time, over the row's trace per group. It follows each
  new result and closes with the browser. raster(B, ROW) gives the
  same to a script (epochMatrixRaster: the epochs, each spike's time
  and epoch, the counts per bin, or each epoch's trace).

  Epochs per group: the button under the Trials tab (showGroupCounts)
  opens a window that counts the epochs of one dataset (the clicked
  row's, else the first ticked) by group, as Compute cuts them
  (epochTable with the Event and Trials tabs' settings): a bar per
  group (e.g. per Depth with Group by Depth) in its color, its count
  on top, and a table of each group's trials and epochs; "Show the
  epochs Pairing and Artifacts exclude" stacks those on the kept ones.
  It is redrawn on every settings edit and row click until closed,
  and closes with the browser (EpochGroupCounts; the analysis app's
  Alignment tab draws the same bars).

  Shanks and channels: the Channels tab picks what is computed with.
  Its Shanks field (kcoords values) and Channels field (recording
  channels, 1-based: the probe map's chanMap + 1; AUX: the AUX
  columns) are the settings of the data computed: units.shanks /
  units.channels for units and detected, signal.shanks /
  signal.channels for a signal (blank = all). Beside them the probe
  of one dataset (the clicked row's, else the first ticked) is drawn
  (ProbePicker), the sites kept filled: a click on a site picks or
  drops its channel, a click on a shank picks or drops the shank, and
  the fields follow; a field typed redraws the probe. All clears both.
  The probe is read when the tab is shown (showProbe).

  Errors: DatasetBrowser:NoRoot, DatasetBrowser:NotScanned,
  DatasetBrowser:NoneTicked, DatasetBrowser:UnknownDataset,
  DatasetBrowser:BadValue, DatasetBrowser:BadFilter,
  DatasetBrowser:NoFile, DatasetBrowser:Canceled (checkCancel; a scan),
  DatasetBrowser:NoDefinition (useDefinition, removeDefinition),
  DatasetBrowser:NoScript, DatasetBrowser:ScriptFailed (runScript),
  DatasetBrowser:NoResult (showRasters, raster before a compute),
  epochMatrixRaster:NoEpochs (a result without epochs);
  compute raises epochMatrix's (epochMatrix:Canceled after a Cancel)
  and forEach DatasetRuns' (DatasetRuns:Canceled). Warnings:
  DatasetBrowser:BadResultFile, DatasetBrowser:NotSaved,
  DatasetBrowser:BadDefinition (one a settings file holds that does not
  check: left out), and with
  Workers DatasetRuns:Serial (no process pool: computed here).
  Preferences (AppPrefs group DatasetBrowser, saved on close): Root,
  NamePattern, Position, Sort, SettingsFolder, RecentSettings, Workers,
  OnTop, Scripts, Script, ScriptAfterCompute, ScriptFolder, Caching.

  See also epochMatrix, epochMatrixSettings, epochMatrixRaster,
  TrialRaster, DatasetRuns, outputsStamp, datasetFilter,
  EphysAnalysisRunner.

Constructor:
  The browser of ROOT (see the class help).
```

</details>

##### DatasetBrowser.aboutText

```matlab
L = aboutText(B)
```

What the About item shows besides the code's version: its git describe, the last commits of the files behind the browser, the file versions, what is loaded (a string column).

##### DatasetBrowser.addDefinition

```matlab
addDefinition(B, name)
```

Keep the settings' event, window and trials under NAME in Definitions (the + button).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `B` |  | *(required)* |  |
| `name` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  A definition of that name is replaced. No NAME (or ""): a new
  definition under the event and trials part of ResultName
  ("StimOnset_Hit"), numbered when taken.
```

</details>

##### DatasetBrowser.addScript

```matlab
addScript(B, file)
```

List a post-processing script (a .m file) and pick it; no FILE: a file dialog (the + button).

##### DatasetBrowser.cancel

```matlab
cancel(B)
```

Ask the running scan, compute, forEach or script loop to stop (the Cancel button).

<details><summary>Help text</summary>

```text
  Pressed again while a script's run is still open (the script
  stopped on an error, or never calls checkCancel), it ends
  that run ("Canceled") and turns the controls back on. The
  browser's own scan, compute and forEach are left to stop at
  their next check.
```

</details>

##### DatasetBrowser.checkCancel

```matlab
checkCancel(B)
```

Throw DatasetBrowser:Canceled once Cancel was pressed.

<details><summary>Help text</summary>

```text
  A script's run on the strip is ended first ("Canceled", the
  bar as it was, Busy off, the controls on); the browser's own
  scan, compute and forEach end theirs as they unwind.
```

</details>

##### DatasetBrowser.clearFilter

```matlab
clearFilter(B)
```

Show every dataset.

##### DatasetBrowser.clearLoadedData

```matlab
clearLoadedData(B)
```

Free the data held in memory (LoadedData): the next run reads its datasets from disk again.

##### DatasetBrowser.clearRecent

```matlab
clearRecent(B)
```

Empty RecentSettings; the files stay.

##### DatasetBrowser.clearSort

```matlab
clearSort(B)
```

The rows in the scan's order again.

##### DatasetBrowser.close

```matlab
close(B)
```

Close the window (its preferences and, when changed, the result file are saved; the loaded data freed); B stays.

##### DatasetBrowser.compute

```matlab
[R, Rs] = compute(B, opts)
```

epochMatrix over the ticked datasets with Settings, once per kind of data; the parts kept in Runs.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `B` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Recompute` | `(1,1) logical` | `false` |  |
| `RunScript` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  R is the first kind's result (Result), Rs every kind's by
  kind (Results). A kind no dataset gives rows for raises
  epochMatrix:NoData (its kind named) and leaves Results as it
  was. RunScript=true then runs Script (runScript) when one is
  picked; the Compute button passes ScriptAfterCompute.
```

</details>

##### DatasetBrowser.delete

```matlab
delete(B)
```

##### DatasetBrowser.done

```matlab
done(B)
```

Let wait return (a Compute from the window calls it): the state is saved (when it changed) and wait returns; the window stays.

##### DatasetBrowser.editDownsample

```matlab
dlg = editDownsample(B)
```

The Downsample signals dialog (DownsampleDialog): the rate each signal is brought to before Compute or Raw Data.

<details><summary>Help text</summary>

```text
  DLG = B.editDownsample() opens it (the Downsample... button
  beside the Data boxes) on the settings' signal.downsample: a
  rate per signal (LFP, MUA, SPIKE, AUX; blank = the rate on
  file), with each signal's rate on file in the dataset the
  lists come from (the clicked row's, else the first ticked)
  once the root is scanned. On OK the rates go into Settings
  (the form, the Cached column and the summary follow; OnChange
  gets "settings"), and Compute and Raw Data bring each signal
  to its rate (resampleSignal: low-pass filtered first, zero
  phase, flat to 0.38 x the new rate) before anything else. A
  new rate for one signal keeps the cached parts of the
  others. Cancel changes nothing. DLG is the DownsampleDialog:
  setRate, clearRates, ok and cancel drive it as the clicks
  do. With the dialog open already, that one comes to the
  front and is returned. Refused while Busy. In a script, set
  the rates directly (signals left out keep their rate on file):
    B.Settings = epochMatrixSettings(B.Settings, signal=struct('downsample', struct('LFP', 250)));
```

</details>

##### DatasetBrowser.editScript

```matlab
editScript(B, file)
```

Open a script (default Script) in the MATLAB editor.

##### DatasetBrowser.editTags

```matlab
dlg = editTags(B, keys)
```

Edit datasets' tags in the tag dialog (TagDialog); OK writes them to the datasets' manifests.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `B` |  | *(required)* |  |
| `keys` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  DLG = B.editTags() opens it on the rows selected in the
  table (click, Shift+click, Ctrl+click: the right-click
  menu's Edit tags...), else on the clicked row's dataset
  (else the first ticked, else the first). B.editTags(KEYS)
  opens it on those datasets (keys, names or indices of
  Datasets); the menu's Edit tags (ticked)... passes the
  ticked ones. A click on a Tags cell opens it on that row's
  dataset alone.
  One dataset: the dialog edits its set. Several: it adds
  tags to all of them or removes tags from all of them; a
  dataset an Add would take past TagSet.MaxTags either cancels
  the edit or is left out (the dialog's policy, kept for the
  session). It offers the tags in use on the root's datasets.
  On OK each new set is written as setTags writes it
  (writeManifestTags), and the status line says what was
  done; Cancel writes nothing. DLG is the TagDialog: its
  methods (pick, addTyped, removeCurrent, setMode, setPolicy,
  ok, cancel) drive it as the clicks do. With the dialog open
  already, that one comes to the front and is returned.
  Hidden with the browser. Refused while Busy.
```

</details>

##### DatasetBrowser.editVariables

```matlab
dlg = editVariables(B, keys)
```

Edit datasets' variables in the variable dialog (VariableDialog); OK writes them to the datasets' manifests.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `B` |  | *(required)* |  |
| `keys` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  DLG = B.editVariables() opens it on the rows selected in the
  table (the right-click menu's Edit variables...), else on the
  clicked row's dataset (else the first ticked, else the
  first). B.editVariables(KEYS) opens it on those datasets
  (keys, names or indices of Datasets); the menu's Edit
  variables (ticked)... passes the ticked ones. A click on a
  Variables cell opens it on that row's dataset alone.
  The dialog has a row per dataset and a column per variable,
  and offers the variables in use on the root's datasets. On
  OK each changed dataset's set is written to its manifest
  (writeManifestVariables, which logs every change with the
  time and the user) and the status line says what was done;
  Cancel writes nothing. DLG is the VariableDialog: its
  methods (newVariable, setLabel, setValue, fillColumn, ok,
  cancel, ...) drive it as the clicks do. With the dialog open
  already, that one comes to the front and is returned.
  Hidden with the browser. Refused while Busy.
```

</details>

##### DatasetBrowser.exportScript

```matlab
txt = exportScript(B, file)
```

A script that computes Settings on the ticked datasets without the window; no FILE: a file dialog.

<details><summary>Help text</summary>

```text
  The script names the project and the ticked datasets
  (EphysAnalysisConfig, Selection "list"), the settings that
  differ from the defaults (epochMatrixSettings; the trials are
  its selection), and calls epochMatrix: R is the result
  compute gives, but R.name and the kept parts (each run
  computes every dataset). TXT is the script's text; FILE ""
  (headless: always) only returns it.
```

</details>

##### DatasetBrowser.fillLists

```matlab
fillLists(B)
```

Offer the lines and trial parameters of one dataset in the form's lists.

<details><summary>Help text</summary>

```text
  One source is loaded (B.source): the clicked row's dataset,
  else the first ticked one, else the first. Values typed or
  loaded that the dataset lacks stay.
```

</details>

##### DatasetBrowser.forEach

```matlab
[values, T] = forEach(B, fn, opts)
```

FN(SRC) or FN(SRC, INFO) over datasets, each value kept in Runs (DatasetRuns.run).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `B` |  | *(required)* |  |
| `fn` | `(1,1) function_handle` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Name` | `(1,1) string` | `"forEach/" + string(func2str(fn))` |  |
| `Id` |  | `[]` |  |
| `Datasets` |  | `[]` |  |
| `Recompute` | `(1,1) logical` | `false` |  |
| `SkipIds` | `(1,:) string` | `string.empty(1, 0)` |  |
| `Workers` | `(1,1) double` | `B.Workers` | `mustBeInteger, mustBeNonnegative` |

<details><summary>Help text</summary>

```text
  Name (default "forEach/" + func2str(FN)) names the cache, Id
  the identity of what FN computes (default: FN's text and what
  it captured; edits to code FN calls need Recompute=true),
  Datasets the keys (default: the ticked ones), SkipIds the error
  ids that mean "nothing to compute", Workers the process
  workers (default B.Workers; FN and what it captures are
  copied to them, a handle as a copy). A Cancel raises
  DatasetRuns:Canceled; the values finished stay in Runs.
```

</details>

##### DatasetBrowser.forget

```matlab
forget(B, varargin)
```

Drop kept parts: forget(B), forget(B, NAME) or forget(B, NAME, KEYS) (DatasetRuns.forget).

##### DatasetBrowser.forgetTicked

```matlab
forgetTicked(B)
```

Drop the ticked datasets' parts for the current Data, every kind of it (the table's context menu).

<details><summary>Help text</summary>

```text
  With nothing ticked nothing is dropped.
```

</details>

##### DatasetBrowser.formEdit

```matlab
formEdit(B, control, value)
```

Put VALUE in the form control CONTROL (a field of Ctl or of Ctl.Align) and apply it, as an edit there.

<details><summary>Help text</summary>

```text
  The edit is merged into the whole settings struct and checked
  (epochMatrixSettings); an edit that does not fit is undone in
  the control and its reason shown in the status line.
```

</details>

##### DatasetBrowser.loadSessions

```matlab
[D, T] = loadSessions(B, opts)
```

The ticked datasets on their own clock, not cut into epochs (sessionData), in B.Sessions.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `B` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `RunScript` | `(1,1) logical` | `false` |  |
| `TrialsOnly` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  Each ticked dataset's spike trains (Data units or detected:
  the units Compute uses) or whole signal (Data LFP, MUA,
  SPIKE or AUX: the channels the Channels tab keeps), every
  trial and every digital line; nothing is computed. D is a
  struct column, one per dataset loaded and kind of Data
  (sessionData's fields; D.data the kind; dataset by dataset,
  the kinds in Data's order), also kept in B.Sessions; T the
  status of each ticked dataset (DatasetRuns.run's T: a
  dataset without any of the kinds is "skipped"; one without
  some has no entry for them). No result is kept or written to
  the result file; the data come from memory when held there
  (LoadedData), else from disk, and are kept for the next run
  only with Caching.RawData. Signals are
  whole (GBs per dataset). RunScript=true then runs Script
  (runScript); the Load sessions button passes
  ScriptAfterCompute. TrialsOnly=true reads no spikes or
  signal: only the trials and digital lines (the Load trials
  only button). A dataset whose behavior file names no
  subject gets the table's Subject (from the name pattern).
```

</details>

##### DatasetBrowser.loadSettings

```matlab
loadSettings(B, file)
```

Settings from a .json settings file (epochMatrixSettings(FILE)); no FILE: a file dialog.

##### DatasetBrowser.notComputedText

```matlab
s = notComputedText(B)
```

"2 not computed: recA (no sorted units), recB (error: ...)" for the last run; "" when every dataset gave something.

<details><summary>Help text</summary>

```text
  A dataset counts when it was skipped (the reason), failed (the
  error's first line) or gave no rows. With several kinds of
  data each is named by its kind first ("LFP: recA (no LFP
  extract)"). Details... lists them all with the whole messages.
```

</details>

##### DatasetBrowser.noteInManifest

```matlab
noteInManifest(B, keys, tool, details, varargin)
```

Record in the manifest of each dataset in KEYS that a script processed it (addToManifest).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `B` |  | *(required)* |  |
| `keys` | `(1,:) string` | *(required)* |  |
| `tool` | `(1,1) string` | *(required)* |  |
| `details` | `(1,1) struct` | `struct()` |  |

| Repeating argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `varargin` |  | *(required)* |  |

<details><summary>Help text</summary>

```text
  B.noteInManifest(KEYS, TOOL, DETAILS) adds the field
  browser_<tool> (TOOL lower-cased: "neuroglm" gives
  browser_neuroglm) to the "custom" block of each dataset's
  <Name>_manifest.json: the time ("processed"), then the
  fields of the scalar struct DETAILS (the settings used).
  B.noteInManifest(KEYS, TOOL, DETAILS, Name=Value, ...) adds
  the pairs to them (the file written); a pair wins over a
  field of DETAILS with its name. A second run replaces the
  field. A dataset whose manifest cannot be written warns
  (DatasetBrowser:noteInManifest) and the rest go on.
  The manifest counts in a dataset's cache stamp, so Compute
  works the noted datasets out again.
```

</details>

##### DatasetBrowser.open

```matlab
B = open(root, varargin)
```

The browser whose window is open on ROOT, else DatasetBrowser(ROOT, ...).

<details><summary>Help text</summary>

```text
  An open window's browser is returned as it is (its ticks,
  settings and result); the options are only for a new one.
  ROOT "" takes any open window. Hidden browsers
  (Visible=false) are never returned. A script that calls it
  on every run keeps one window, even after a clear:

    B = DatasetBrowser.open(root, NamePattern=namePattern);
    if isempty(B.Result), B.wait(); end
    R = B.Result;
```

</details>

##### DatasetBrowser.openFromDatabase

```matlab
msg = openFromDatabase(B, folders)
```

Recordings found in the lab database, as the ticked datasets (File &gt; Open from database...).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `B` |  | *(required)* |  |
| `folders` | `(1,:) string` | `strings(1, 0)` |  |

<details><summary>Help text</summary>

```text
  openFromDatabase(B) opens LabLocatorDialog; the output folders
  of the recordings picked come back here. MSG =
  openFromDatabase(B, FOLDERS) takes the output folders FOLDERS
  (scripts, tests). The root becomes the folder that holds them
  all (LabLocator.commonFolder: the copy of an output root they
  are in, or the project root when the outputs are beside the
  recordings), it is scanned (scan), and those datasets are
  ticked, every other one unticked. MSG, also on the status
  line, names a folder the scan did not find as a dataset.
  Folders with no folder in common change nothing
  (DatasetBrowser:NoCommonFolder).
```

</details>

##### DatasetBrowser.pickProbe

```matlab
pickProbe(B, kind, value)
```

A click on the probe: KIND "site" toggles recording channel VALUE, "shank" shank VALUE; applied.

##### DatasetBrowser.progress

```matlab
progress(B, fraction, message)
```

Show FRACTION (0..1) done and MESSAGE; Cancel clicks are taken here (drawnow limitrate).

##### DatasetBrowser.progressFinish

```matlab
progressFinish(B, message)
```

End the run: the bar full, "done in ...", Cancel off, Busy false.

##### DatasetBrowser.progressStart

```matlab
progressStart(B, title, opts)
```

Start a run on the strip: clock reset, Cancel on, Busy, the other controls off.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `B` |  | *(required)* |  |
| `title` | `(1,1) string` | `""` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Total` |  | `[]` |  |

##### DatasetBrowser.progressStep

```matlab
progressStep(B, i, message)
```

Step I of Total: fraction I/Total, MESSAGE prefixed "I/Total" (without Total: "I").

##### DatasetBrowser.raster

```matlab
X = raster(B, row, opts)
```

Row ROW of Result trial by trial (epochMatrixRaster): its epochs, spikes or traces.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `B` |  | *(required)* |  |
| `row` | `(1,1) double` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Order` | `(1,1) string` | `"group"` |  |

<details><summary>Help text</summary>

```text
  Order "group" (default) or "time". Needs a result computed
  with Keep single trials (epochMatrixRaster:NoEpochs otherwise).
```

</details>

##### DatasetBrowser.reasonText

```matlab
r = reasonText(status, message, name)
```

A short reason for a dataset that gave nothing: "no sorted units" (skipped), "error: ..." (failed), "no rows".

<details><summary>Help text</summary>

```text
  The message is cut to what a table cell holds: the leading
  dataset name and "has" go ("recA has no sorted units (no
  sorting folder)." gives "no sorted units"), the first line
  only, at most 60 characters.
```

</details>

##### DatasetBrowser.removeDefinition

```matlab
removeDefinition(B, name)
```

Drop definition NAME (no NAME: the one shown) from Definitions; the settings stay (the − button).

##### DatasetBrowser.removeRecent

```matlab
removeRecent(B, file)
```

Drop FILE (one or several) from RecentSettings (case ignored); the files stay.

##### DatasetBrowser.removeScript

```matlab
removeScript(B, file)
```

Take a script (default Script) off the list; the file stays. The next one listed is picked.

##### DatasetBrowser.restore

```matlab
restore(B, file)
```

Take the ticks, filter, settings, results and Runs from a result file (default ResultFile).

<details><summary>Help text</summary>

```text
  A file that cannot be read, or a part of it that does not
  check, warns (DatasetBrowser:BadResultFile) and leaves that
  part at its default.
```

</details>

##### DatasetBrowser.runDetails

```matlab
T = runDetails(B)
```

What the last compute, forEach or load did, a row per dataset and kind of data: Dataset, Data, Status, Reason, Seconds.

<details><summary>Help text</summary>

```text
  The datasets that gave nothing come first (errors, then
  skipped, then those with no rows), each with the whole
  message (Reason) the run kept: "(no sorting folder)" and
  the like, or the error's text. It is the table the Details...
  button shows; for a compute, B.Result.datasets holds the same
  (and more: subject, date, rows, epochs, groups).
```

</details>

##### DatasetBrowser.runScript

```matlab
runScript(B, file)
```

Run a post-processing script (default Script) in the base workspace, with this browser there as B.

<details><summary>Help text</summary>

```text
  The script runs as RUN runs it, in the base workspace, after
  B (this browser) is put there; the variables it makes stay
  there. Its error is raised again as DatasetBrowser:ScriptFailed
  with the script's name and line (a Cancel's as it is).
```

</details>

##### DatasetBrowser.save

```matlab
tf = save(B, file)
```

Write the result file (default ResultFile): the state, Results and Runs (Runs only with Caching.SaveResults). TF: written.

##### DatasetBrowser.saveSettings

```matlab
saveSettings(B, file)
```

Write Settings and Definitions to a .json settings file; no FILE: SettingsFile, else a file dialog.

<details><summary>Help text</summary>

```text
  The file is epochMatrixSettings' (it reads the settings and
  leaves "definitions" alone), with Definitions beside the settings.
```

</details>

##### DatasetBrowser.saveSettingsAs

```matlab
saveSettingsAs(B)
```

Write Settings to a .json settings file picked in a file dialog.

##### DatasetBrowser.scan

```matlab
scan(B, opts)
```

Find the root's datasets: which outputs each has and its tags (no source is loaded).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `B` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Root` | `(1,1) string` | *(none: absent unless given)* |  |
| `NamePattern` | `(1,1) string` | *(none: absent unless given)* |  |

<details><summary>Help text</summary>

```text
  scan(B, Root=, NamePattern=) first takes a new root (its result
  file, when ResultFile follows the root) or name pattern, as
  the Scan button does with the fields above the table.
```

</details>

##### DatasetBrowser.setFilter

```matlab
setFilter(B, opts)
```

Set some of the filter's terms (datasetFilter's options); the others stay.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `B` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Subjects` |  | *(none: absent unless given)* |  |
| `ExcludeSubjects` |  | *(none: absent unless given)* |  |
| `Tags` |  | *(none: absent unless given)* |  |
| `TagMode` |  | *(none: absent unless given)* |  |
| `ExcludeTags` |  | *(none: absent unless given)* |  |
| `Search` |  | *(none: absent unless given)* |  |

##### DatasetBrowser.setListSource

```matlab
setListSource(B, key)
```

The dataset whose lines and parameters the form's lists offer (a clicked row).

##### DatasetBrowser.setTags

```matlab
setTags(B, keys, opts)
```

Change datasets' tags from a script: B.setTags(KEYS, Set=, Add=, Remove=).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `B` |  | *(required)* |  |
| `keys` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Set` |  | *(none: absent unless given)* |  |
| `Add` |  | *(none: absent unless given)* |  |
| `Remove` |  | *(none: absent unless given)* |  |

<details><summary>Help text</summary>

```text
  KEYS are keys, names or indices of Datasets. Set= is each
  dataset's whole new set ("" or {} for none), Add= tags added
  to each set, Remove= tags taken off each; given together:
  Set, then Add, then Remove. Tags are a string array, a
  cellstr or text separated by commas ("ofc, cohort-3"),
  trimmed and lowercased (TagSet). Every new set is checked
  first, and nothing is written unless all fit: a tag that
  breaks the rules errors TagSet:Invalid, a set past
  TagSet.MaxTags TagSet:TooMany (the dataset named).
  Each set is then written to the dataset's manifest
  (writeManifestTags: only its "tags" and "updated" change;
  a dataset without one, but with its recording, gets one).
  The table, the tag filter's lists and the sources already
  loaded follow; OnChange gets "tags". A dataset whose manifest
  cannot be written is named in the error
  DatasetBrowser:TagsNotWritten, after the others are written.
  The manifest counts in each dataset's stamp, so the next
  Scan marks a retagged dataset's parts "old", as after a tag
  edit in the pipeline app; until then they stay cached.
```

</details>

##### DatasetBrowser.setVariables

```matlab
setVariables(B, keys, opts)
```

Set or remove datasets' variables from a script: B.setVariables(KEYS, Name=, Value=, ...).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `B` |  | *(required)* |  |
| `keys` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Name` | `string` | `strings(0, 1)` |  |
| `Value` |  | `[]` |  |
| `Label` | `string` | `strings(0, 1)` |  |
| `Units` | `string` | `strings(0, 1)` |  |
| `Description` | `string` | `strings(0, 1)` |  |
| `Remove` | `string` | `strings(0, 1)` |  |

<details><summary>Help text</summary>

```text
  KEYS are keys, names or indices of Datasets. Name= and
  Value= set one variable on each (a number or text), with
  Label=, Units= and Description= for a new one or to change
  them; Remove= takes variables off each (applied first). As
  writeManifestVariables does it: every change is logged in
  the manifest's variable_history, and a request that changes
  nothing writes nothing. Every dataset's new set is checked
  first, and nothing is written unless all are valid
  (DatasetVariables:BadName, :BadValue, ...). The table and
  the sources already loaded follow; OnChange gets
  "variables". A dataset whose manifest cannot be written is
  named in the error DatasetBrowser:VariablesNotWritten,
  after the others are written.
  Example
    B.setVariables("subjA_260101_120000", Name="probeDepth", Value=1200, ...
        Label="Probe Depth", Units="µm");
```

</details>

##### DatasetBrowser.showDetails

```matlab
w = showDetails(B)
```

The Details window: runDetails in a table, errors and skips in red (Details..., the table's right-click menu).

<details><summary>Help text</summary>

```text
  With nothing run yet the status line says so and no window
  opens (W is empty). One window at a time: a second call
  refreshes it. It stays hidden while the browser is (the tests).
```

</details>

##### DatasetBrowser.showEpochs

```matlab
showEpochs(B)
```

The Epoch Diagram window (EpochDiagram): how the settings cut one dataset into epochs.

<details><summary>Help text</summary>

```text
  The dataset is the one the lists come from (the clicked row's,
  else the first ticked). The window is redrawn on every
  settings edit and row click until it is closed; it closes
  with the browser. A second call raises it.
```

</details>

##### DatasetBrowser.showGroupCounts

```matlab
showGroupCounts(B)
```

The Epochs per group window (EpochGroupCounts): one dataset's epochs counted by group.

<details><summary>Help text</summary>

```text
  A bar per group of the Trials tab's selection (Group by: e.g.
  a bar per depth) with its number of epochs, and a table of
  each group's trials and epochs, as Compute cuts them, for the
  dataset the lists come from (the clicked row's, else the
  first ticked). The window is redrawn on every settings edit
  and row click until it is closed; it closes with the browser.
  A second call raises it.
```

</details>

##### DatasetBrowser.showProbe

```matlab
showProbe(B)
```

The Channels tab shown, the probe of one dataset drawn (the clicked row's, else the first ticked).

##### DatasetBrowser.showRasters

```matlab
showRasters(B, row)
```

The Trial rasters window (TrialRaster): row ROW of Result trial by trial.

<details><summary>Help text</summary>

```text
  A unit's raster or a channel's epochs, from Result.epochs
  (Keep single trials), over the row's trace per group. ROW (an
  index into Result.rows) defaults to the row shown, else 1.
  The window follows each new result until it is closed; it
  closes with the browser. A second call raises it.
```

</details>

##### DatasetBrowser.showShortcuts

```matlab
w = showShortcuts(B)
```

A small window that lists the keys and the right-click menus (Help &gt; Keyboard shortcuts and right-click menus).

##### DatasetBrowser.sortBy

```matlab
sortBy(B, column, direction)
```

Sort the table by COLUMN (a column name), "ascend" (default) or "descend", as a header click.

##### DatasetBrowser.source

```matlab
src = source(B, key)
```

The analysis source of dataset KEY (a key, name or index), loaded once by the runner.

##### DatasetBrowser.tick

```matlab
tick(B, keys, tf)
```

Tick (TF true, the default) or untick the datasets KEYS (keys or names).

##### DatasetBrowser.tickShown

```matlab
tickShown(B)
```

Tick the datasets shown, untick those the filter hides.

##### DatasetBrowser.untickAll

```matlab
untickAll(B)
```

Untick every dataset, shown or hidden.

##### DatasetBrowser.useDefinition

```matlab
useDefinition(B, name)
```

Definition NAME's event, window and trials into Settings; the other settings stay (a pick in the drop-down).

##### DatasetBrowser.viewManifest

```matlab
v = viewManifest(B, key)
```

Open a dataset's manifest in a ManifestViewerApp window (the table's right-click menu, File menu).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `B` |  | *(required)* |  |
| `key` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  V = B.viewManifest() opens the clicked row's dataset (else
  the first ticked, else the first); B.viewManifest(KEY) the
  dataset with that key. The viewer is read-only. A dataset
  without a manifest on disk is named in the status line and
  V is empty. The window stays hidden when the browser is.
```

</details>

##### DatasetBrowser.wait

```matlab
wait(B, opts)
```

Block until a Compute from the window finishes, done() is called or the window closes (returns at once when hidden or closed).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `B` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Timeout` | `(1,1) double` | `Inf` | `mustBePositive` |
