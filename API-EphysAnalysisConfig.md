`EphysAnalysisConfig` is a **value class** holding one analysis config: which datasets to read, how to align them, which quick-look figures to draw, and how to export and report them. It has no GUI dependency: [`EphysAnalysisApp`](API-EphysAnalysisApp) edits one, [`EphysAnalysisRunner`](API-EphysAnalysisRunner) runs one, and [`EphysAnalysisScript`](API-EphysAnalysisScript) writes scripts from one. It round-trips through JSON exactly, `Inf`, `NaN` and empty values included.

Source: [analysis/@EphysAnalysisConfig/EphysAnalysisConfig.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/EphysAnalysisConfig.m). The settings, field by field, are on [Analysis configs](Analysis-Configs); this page is the class reference.

<!-- toc -->
**Contents**

- [Value semantics](#value-semantics)
- [Sections](#sections)
- [Normalization](#normalization)
- [Figures](#figures)
- [Validation and JSON](#validation-and-json)
- [Error identifiers](#error-identifiers)
- [Reference](#reference)

<!-- /toc -->

## Value semantics

Like [`EphysPipelineConfig`](API-EphysPipelineConfig), a config is a value: every method that changes it returns the changed copy.

```matlab
cfg = EphysAnalysisConfig();
cfg.Source.Root = "D:\EPHYS";
cfg.Defaults.EventRef.line = "Stim";
cfg.Defaults.Selection.groupBy = "Depth";
cfg = cfg.addFigure("rasterPsth", Id="unit_card");    % a template, with its panels and layers
cfg.save("am_quicklook.json");
cfg = EphysAnalysisConfig.load("am_quicklook.json");
```

## Sections

| Property | Contents | Defaults |
| --- | --- | --- |
| `Name`, `Description` | free text | `"Untitled"`, `""` |
| `Source` | `Mode` `"project"` (a pipeline project: `Root`, `OutputRoot`, `NamePattern`, `Recordings` — the Open Ephys recording mode, as the pipeline config's `Acquisition.OpenEphys.Recordings` — `Selection` `"all"` \| `"list"`, `Datasets`) or `"folders"` (`Folders`: the output folders themselves) | `defaults("Source")` |
| `Defaults` | `EventRef`, `Window` and `Selection`, used by every figure (and panel) whose `ref` / `window` / `selection` is `"default"` | `defaults("Defaults")` |
| `Figures` | struct array, one entry per figure (`defaults("Figure")`): `id`, `autoId`, `enabled`, `title`, `size` (the exported page), `observe` (what it is drawn for: units, detection channels, a signal's channels or the dataset), `grid`, `panels` (each with a type, options, `layers` that follow the observation or name fixed items, a text note and overlays), `ref` / `window` / `selection`, `sessions` (drawn across datasets), `probe` (laid out on the probe), `latency`, `style` and `aesthetics` | `emptyFigures()` |
| `Export` | figure files: `Formats` (png / eps / svg / pdf), `Folder` and `FilenamePattern` with `{Token}` placeholders ([`figureFileName`](API-Analysis-Functions#figurefilename)), `Dpi`, `FigureSizeCm` | `defaults("Export")` |
| `Report` | one HTML and / or multi-page PDF report per run, or per dataset | `defaults("Report")` |
| `File`, `LoadWarnings` | transient: where the config was loaded from or saved to, and the unknown fields `load` dropped | |

`defaults(section)` also returns the building blocks: `"EventRef"`, `"EpochWindow"`, `"TrialSelection"`, `"UnitSelection"`, `"Style"`, `"Auroc"`, `"Waveform"`, `"Latency"`, `"Observe"`, `"FigureSessions"`, `"FigureProbe"`, `"Panel"`, `"Layer"` and the rest.

The constants name the allowed values: `SpikeSources` (`units`, `detected`), `SignalSources` (`LFP`, `MUA`, `SPIKE`, `AUX`), `FigureSources`, `ObserveData`, `YLimModes`, the waveform, grid, size, session and probe choices, `Sections`, and `Schema` / `Version` (`"ephys-analysis-config"`, 2). `EphysAnalysisConfig.panelTypes()` is a table of the panel types (`raster`, `psth`, `continuous`, `heatmap`, `waveforms`, `probemap`, `corrmap`, `rate`, `tuning` and the spectral types): the data each draws, its options, and whether it is aligned to events; `figureTemplates()` lists the figures `addFigure` starts from.

## Normalization

Assigning a section coerces every value to the type and shape of its default (`normalizeSection`, `normalizeFigure`, `normalizePanel`, `normalizeLayer`, `coerceStruct`), so what JSON gives back comes out right: a one-element list as a scalar, `"Inf"` as text, a heterogeneous `Figures` array as a cell. Fields listed in `ListFields` stay string lists even with one element. Unknown fields are dropped and listed in `LoadWarnings` after `load`. A figure without an `id` gets an automatic one that follows its panels and data (`autoFigureId`); ids must be unique.

## Figures

| Call | Does |
| --- | --- |
| `[cfg, id] = cfg.addFigure(template, Id=)` | appends a figure: a template name (`"rasterPsth"`, one per panel type, `"blank"`) or a partial figure struct |
| `[cfg, id] = cfg.duplicateFigure(from)` | copies a figure right after itself |
| `cfg = cfg.removeFigure(id)` | drops a figure (`EphysAnalysisConfig:NoFigure` when there is none) |
| `cfg.figureIds()`, `cfg.enabledFigures()`, `cfg.enabledSessionFigures()`, `cfg.figureIndex(id)` | ids in order, the enabled per-dataset and session figures, an index (0 = none) |
| `cfg.isSessionFigure(id)`, `cfg.isProbeFigure(id)` | a figure drawn across datasets, or laid out on the probe |
| `spec = cfg.figureFor(id)` | the figure with every `"default"` resolved from `Defaults`: what the runner draws |

The static methods `placePanel`, `removePanel`, `movePanel` and `relinkPanels` edit a figure's panels the way the app's Figures tab does, and [`FigureTemplate`](API-FigureTemplate) keeps a figure's settings under a name.

## Validation and JSON

`issues = cfg.validate()` returns a table (`Section`, `Field`, `Severity`, `Message`); `"error"` means the run cannot start. It checks the source (folders exist unless `CheckPaths=false`, the name pattern parses), the defaults, every figure, panel and layer (source, observe, grid, options, alignment, sessions, probe layout) and the export and report settings, including the tokens their patterns use. [Analysis configs](Analysis-Configs) lists the checks.

`save` writes pretty JSON atomically (`toJson` returns the same text), `load` reads it back and refuses another schema or a newer version, `fromStruct` builds a config from a decoded struct, and `isequalConfig` compares two configs value by value (`NaN == NaN`).

## Error identifiers

| Identifier | Raised when |
| --- | --- |
| `EphysAnalysisConfig:BadSchema` | `load` / `fromStruct` on a file of another schema or a newer version |
| `EphysAnalysisConfig:BadSection` | an unknown section name |
| `EphysAnalysisConfig:BadValue` | a value that cannot be coerced to its default's type, or an unknown template |
| `EphysAnalysisConfig:DuplicateFigureId` | two figures with the same `id` |
| `EphysAnalysisConfig:DuplicatePanelId` | two panels of one figure with the same `id` |
| `EphysAnalysisConfig:NoFigure` | `removeFigure` / `figureFor` with an id no figure has |
| `EphysAnalysisConfig:NoPanel` | a panel edit (`removePanel`, `movePanel`, ...) with an id the figure lacks |

Tested by [`test_EphysAnalysisConfig.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/test_EphysAnalysisConfig.m).

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [analysis/@EphysAnalysisConfig/EphysAnalysisConfig.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/EphysAnalysisConfig.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Name` | `(1,1) string` = `"Untitled"` |  |  |
| `Description` | `(1,1) string` = `""` |  |  |
| `Source` | `struct` = `EphysAnalysisConfig.defaults("Source")` |  |  |
| `Defaults` | `struct` = `EphysAnalysisConfig.defaults("Defaults")` |  |  |
| `Figures` | = `EphysAnalysisConfig.emptyFigures()` |  | struct array; set.Figures also takes a cell (jsondecode) |
| `Export` | `struct` = `EphysAnalysisConfig.defaults("Export")` |  |  |
| `Report` | `struct` = `EphysAnalysisConfig.defaults("Report")` |  |  |
| `File` | `(1,1) string` = `""` | Transient | where it was loaded from / saved to |
| `LoadWarnings` | `(1,:) string` = `string.empty(1,0)` | Transient |  |
| `Schema` | = `"ephys-analysis-config"` | Constant |  |
| `Version` | = `2` | Constant | version 1 files (Plots, SessionPlots) are migrated on load (private/legacyMigrate) |
| `Sections` | = `["Source" "Defaults" "Export" "Report"]` | Constant |  |
| `SpikeSources` | = `["units" "detected"]` | Constant |  |
| `SignalSources` | = `["LFP" "MUA" "SPIKE" "AUX"]` | Constant |  |
| `FigureSources` | = `["units" "detected" "events" "LFP" "MUA" "SPIKE" "AUX"]` | Constant | What a figure layer reads (Layer.source): spike times, a digital / derived line's events, or a signal; sourceCategories groups them, panelTypes says which categories each panel type draws. |
| `ObserveData` | = `["units" "detected" "LFP" "MUA" "SPIKE" "AUX" "dataset"]` | Constant | What a figure is drawn for (Figure.observe.data): each sorted unit, each channel's detections, each channel of a signal's extract, or the dataset once (observeKind: |
| `WaveformLocations` | = `["northeast" "north" "northwest" "west" "southwest" "south" "southeast" "east"]` | Constant | Where in a unit's tile its waveform box sits (a panel's waveform.location). |
| `WaveformInsetTypes` | = `["raster" "psth" "rate" "tuning"]` | Constant | The panel types that draw the unit's waveform as an inset (options.waveform, mode not "off"); a waveforms panel's waveform is the panel itself. |
| `WaveformAmpScales` | = `["unit" "common" "fixed"]` | Constant | How a waveform's amplitude axis is scaled (options.waveform.ampScale): each unit its own range, one range for the units drawn together, or the range ampLim. |
| `WaveformModes` | = `["off" "mean" "subsample" "both" "template"]` | Constant | What a panel's waveform shows (options.waveform.mode): none, the mean, individual spikes, both, or a sorted unit's template; and the mean's error band (options.waveform.band): none, mean +/- SD, mean +/- SEM. |
| `WaveformBands` | = `["off" "std" "sem"]` | Constant |  |
| `ErrorTypes` | = `["sem" "std" "ci95"]` | Constant | The error a figure draws as bands or bars (Style.ErrorType): mean +/- SEM, mean +/- SD, bootstrap 95% CI of the mean. |
| `AuxStatistics` | = `["mean" "median"]` | Constant | What a continuous panel shows at each sample over the epochs (options.statistic), and of what (options.transform): the signal as recorded, rectified (its absolute value, taken in each epoch before the statistic), or the vector magnitude of each layer's … |
| `AuxTransforms` | = `["none" "rectify" "magnitude"]` | Constant |  |
| `AuxErrorTypes` | = `["off" "sem" "std" "ci95" "iqr"]` | Constant | Its error band (options.errorType): off, mean +/- SEM, mean +/- SD, bootstrap 95% CI, or the interquartile range. |
| `YLimModes` | = `["auto" "rows" "batch" "fixed"]` | Constant | A panel's y limits (options.yLimMode, every type with options.yLim): each axis or stacked row fits itself, a stack's rows share one scale, one range for every observation of a run, or options.yLim (panelTypes). |
| `NotePlacements` | = `["below" "above" "right" "left" "northwest" "north" "northeast" "west" "center" "east" "southwest" "south" "southeast" " …` | Constant | Where a panel's note sits (note.placement): outside the panel, over it, or at a point. |
| `GridSpacings` | = `["loose" "compact" "tight" "none" "custom"]` | Constant | The gap between a figure's panels (grid.spacing): a named gap of GridSpacingPx px (in that order), or custom (grid.rowGap / colGap, or the lists rowGaps / colGaps, in grid.gapUnits); and where a panel smaller than its cell sits in it (panel.align, … |
| `GridSpacingPx` | = `[24 12 6 0]` | Constant |  |
| `GridGapUnits` | = `["px" "%"]` | Constant |  |
| `FigureSizeSources` | = `["export" "own"]` | Constant | A figure's page when exported (size.source, size.units): the Export section's size, or its own, in px (at the Export dpi), in or cm. |
| `FigureSizeUnits` | = `["px" "in" "cm"]` | Constant |  |
| `PanelAligns` | = `["left" "center" "right"]` | Constant |  |
| `PanelVAligns` | = `["top" "middle" "bottom"]` | Constant |  |
| `PanelXSides` | = `["bottom" "top"]` | Constant | The sides a panel's x and y axes take, their ticks and label (panel.xSide, panel.ySide). |
| `PanelYSides` | = `["left" "right"]` | Constant |  |
| `OverlayLayers` | = `["over" "under"]` | Constant | What a panel's overlays (defaults("Overlay")) choose from: the layer, a line's style. |
| `OverlayLineStyles` | = `["-" "--" ":" "-."]` | Constant |  |
| `SessionSeries` | = `["session" "subject" "all"]` | Constant | Session figures (Figure.sessions): what gets a color (series), the band across sessions (error), the figure's trial groups (trialGroups), the figures per subject (facet) and the colors' order. |
| `SessionErrors` | = `["sem" "sd" "ci95" "none"]` | Constant |  |
| `SessionTrialGroups` | = `["pool" "each" "combine"]` | Constant |  |
| `SessionFacets` | = `["none" "subject"]` | Constant |  |
| `SessionColorOrders` | = `["palette" "sequential"]` | Constant |  |
| `LatencyMethods` | = `["first" "surprise" "poisson"]` | Constant | a figure's latency block (defaults("Latency")): the per-trial rule, its baseline window and rate; a raster's or PSTH's onsetLine (the unit's response onset) |
| `LatencyBaselines` | = `["pre" "window"]` | Constant |  |
| `LatencyRates` | = `["unit" "trial"]` | Constant |  |
| `OnsetLines` | = `["off" "unit" "groups"]` | Constant |  |
| `FigureSessionMatches` | = `["site" "mapping"]` | Constant | How the observed unit is matched across sessions (a figure observes one matched unit), and the panel types combineSessions does not merge (a session figure holds none). |
| `FigureSessionUnmerged` | = `["probemap" "corrmap" "spectrum" "spectrogram" "coherence"]` | Constant |  |
| `ProbeLayouts` | = `["schematic" "physical"]` | Constant | Probe figures (Figure.probe): how the tiles are laid out (layout), how a physical layout keeps them apart (overlap) and what labels each tile (labels). |
| `ProbeOverlaps` | = `["nudge" "lanes" "shrink" "allow"]` | Constant |  |
| `ProbeTileLabels` | = `["short" "full" "none"]` | Constant |  |
| `ListFields` | = `["response" "pairingFlags" "groupBy" "classes" "groups" "Formats" "Datasets" "Folders" "datasetKeys"]` | Constant | String fields that are lists even when their default has one element. |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = EphysAnalysisConfig(s)`](#ephysanalysisconfigephysanalysisconfig) | A set of quick-look figures, described in one value. |

#### Public methods

| Method | Description |
| --- | --- |
| [`[obj, id] = addFigure(obj, template, opts)`](#ephysanalysisconfigaddfigure) | Append a figure: a template's name ("rasterPsth") or a (partial) figure struct. |
| [`[obj, id] = duplicateFigure(obj, from)`](#ephysanalysisconfigduplicatefigure) | Copy figure FROM (an id or an index) right after it, as "&lt;base&gt; (n)". |
| [`ids = enabledFigures(obj)`](#ephysanalysisconfigenabledfigures) | Ids of the enabled figures drawn per dataset, in order (session figures apart). |
| [`ids = enabledSessionFigures(obj)`](#ephysanalysisconfigenabledsessionfigures) | Ids of the enabled session figures, in order: drawn across the datasets after them. |
| [`spec = figureFor(obj, id)`](#ephysanalysisconfigfigurefor) | A figure with every "default" resolved: what the compute draws. |
| [`ids = figureIds(obj)`](#ephysanalysisconfigfigureids) | Ids of every figure, in order (a string row). |
| [`k = figureIndex(obj, id)`](#ephysanalysisconfigfigureindex) | Index of the figure with this id in Figures (0 = none). |
| [`tf = isequalConfig(obj, other)`](#ephysanalysisconfigisequalconfig) | True when two configs hold the same values (NaN == NaN). |
| [`tf = isProbeFigure(obj, id)`](#ephysanalysisconfigisprobefigure) | True when figure ID (an id or an index) is laid out on the probe (probe.enabled): a tile per observation, a page per dataset. |
| [`tf = isSessionFigure(obj, id)`](#ephysanalysisconfigissessionfigure) | True when figure ID (an id or an index) is drawn across datasets (sessions.enabled). |
| [`ids = probeFigureIds(obj)`](#ephysanalysisconfigprobefigureids) | Ids of the probe figures (probe.enabled), enabled or not, in order. |
| [`obj = removeFigure(obj, id)`](#ephysanalysisconfigremovefigure) | Drop the figure with this id (error when there is none). |
| [`obj = save(obj, file)`](#ephysanalysisconfigsave) | Write the config as pretty JSON (atomic; Inf/NaN as strings). |
| [`ids = sessionFigureIds(obj)`](#ephysanalysisconfigsessionfigureids) | Ids of the session figures (sessions.enabled), enabled or not, in order. |
| [`txt = toJson(obj, opts)`](#ephysanalysisconfigtojson) | The JSON text save() writes (Inf / NaN as "Inf" / "NaN"). |
| [`s = toStruct(obj)`](#ephysanalysisconfigtostruct) | Plain struct (schema, version, name, description, sections, Figures). |
| [`issues = validate(obj, opts)`](#ephysanalysisconfigvalidate) | Check an analysis config for problems before it runs. |

#### Static methods

| Method | Description |
| --- | --- |
| [`fig = adoptPanelAlignment(fig, panelId)`](#ephysanalysisconfigadoptpanelalignment) | Make one panel's alignment the figure's, and every panel follow it. |
| [`[fig, changed] = adoptPanelOptions(fig, panelId)`](#ephysanalysisconfigadoptpaneloptions) | Copy one panel's options and axis sides to the other panels of its figure. |
| [`a = aggregates(type, source)`](#ephysanalysisconfigaggregates) | How a panel type draws a fixed layer's several items (a string row of Layer.aggregate values). |
| [`F = applyChanges(F, D, T, changes)`](#ephysanalysisconfigapplychanges) | Give the targets T (changeTargets' rows) the changed values. |
| [`id = autoFigureId(fig)`](#ephysanalysisconfigautofigureid) | The id a figure's content gives it: its active panel types, then the data it draws. |
| [`modes = baselineModes(type, source)`](#ephysanalysisconfigbaselinemodes) | The options.baseline Modes a panel type takes (a string row; "none" for a type without a baseline). |
| [`cat = categoryOf(source, type)`](#ephysanalysisconfigcategoryof) | The category in which a panel type draws a layer source ("" = it does not). |
| [`T = changeTargets(F, D, k, j, changes)`](#ephysanalysisconfigchangetargets) | The other figures (or panels) that can take the changes made to figure K, with their values now. |
| [`L = defaultLayer(type)`](#ephysanalysisconfigdefaultlayer) | A new layer for a panel type: its first source, bound as the type's DefaultBinding. |
| [`s = defaults(section)`](#ephysanalysisconfigdefaults) | Default settings of one analysis-config section (config version 2). |
| [`F = emptyFigures()`](#ephysanalysisconfigemptyfigures) | A 1x0 struct array with the figure fields. |
| [`[cells, overlap] = figureCells(fig)`](#ephysanalysisconfigfigurecells) | Which panel holds each cell of a figure's grid. |
| [`changes = figureEditChanges(before, after, panel)`](#ephysanalysisconfigfigureeditchanges) | The settings an edit of one figure changed that other figures (or panels) could take too. |
| [`T = figureTemplates()`](#ephysanalysisconfigfiguretemplates) | The figures addFigure starts from. |
| [`d = followedData(fig)`](#ephysanalysisconfigfolloweddata) | The data a figure's following layers read: what addFigure observes when not told. |
| [`obj = fromStruct(s)`](#ephysanalysisconfigfromstruct) | Build a config from a struct (e.g. decoded JSON). |
| [`obj = load(file)`](#ephysanalysisconfigload) | Read a config JSON; errors on a wrong schema or version. |
| [`[fig, moved] = movePanel(fig, id, direction)`](#ephysanalysisconfigmovepanel) | Swap a panel with its same-shaped neighbor above, below, left or right. |
| [`[fig, unknown] = normalizeFigure(in, path)`](#ephysanalysisconfignormalizefigure) | Coerce one figure entry to defaults("Figure"). |
| [`[F, unknown] = normalizeFigures(v)`](#ephysanalysisconfignormalizefigures) | Figures from a struct array, a cell array (jsondecode) or []. |
| [`[L, unknown] = normalizeLayer(in, path)`](#ephysanalysisconfignormalizelayer) | Coerce one figure layer to defaults("Layer"). |
| [`[p, unknown] = normalizePanel(in, path)`](#ephysanalysisconfignormalizepanel) | Coerce one figure panel to defaults("Panel"). |
| [`[s, unknown] = normalizeSection(section, in)`](#ephysanalysisconfignormalizesection) | Coerce a section struct to the type/shape of its defaults. |
| [`kind = observeKind(fig)`](#ephysanalysisconfigobservekind) | What a figure is drawn for: "unit", "channel" or "dataset". |
| [`[tf, kept] = panelTakes(P, Q, path)`](#ephysanalysisconfigpaneltakes) | Whether panel Q can take panel P's option at PATH. |
| [`T = panelTypes()`](#ephysanalysisconfigpaneltypes) | The panel types of a figure: the data each draws and its options. |
| [`fig = placePanel(fig, panel, where, anchorId)`](#ephysanalysisconfigplacepanel) | Add a panel to a figure above, below, left or right of another. |
| [`fig = relinkPanels(fig)`](#ephysanalysisconfigrelinkpanels) | Link every panel of a figure to the figure's alignment again. |
| [`fig = removePanel(fig, id)`](#ephysanalysisconfigremovepanel) | Drop a panel from a figure, and the rows and columns it leaves without a panel. |
| [`f = sharedFieldsOf(type)`](#ephysanalysisconfigsharedfieldsof) | The options a panel type shares with other types (a string row; none for an unknown type). |
| [`T = sourceCategories()`](#ephysanalysisconfigsourcecategories) | The data categories a figure panel's layers draw, and the sources in each. |
| [`modes = stackModes(type)`](#ephysanalysisconfigstackmodes) | The options.stack values a panel type takes (a string row; empty for a type that does not stack). |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `A = alignmentOf(fig, p, D)` | private folder | The event reference, window and trial selection figure FIG (its panel P, [] for the figure) is drawn with. |
| `[out, unknown] = coerceStruct(def, in, path)` | Hidden, Static | Coerce struct IN to the fields, classes and shapes of DEF. |
| `id = freeId(kind, used)` | Hidden, Static | "&lt;kind&gt;_&lt;n&gt;" with the smallest n not in USED. |
| `[R, notes] = legacyLooks(R)` | private folder | A version-1 plot's or session plot's looks for a figure: aux roles renamed, retired roles dropped. |
| `[s, warn] = legacyMigrate(s)` | private folder | Turn a version-1 config struct into a version-2 one: its plots and session plots become figures. |
| `[p, unknown] = legacyNormalizePlot(in, path, section)` | private folder | Read one entry of a version-1 config's Plots or SessionPlots, for its migration only. |
| `s = legacyPlotDefaults(section)` | private folder | The defaults of a version-1 config's plot sections, for its migration only. |
| `T = legacyPlotKinds()` | private folder | The plot kinds of a version-1 config, for its migration only. |
| `[fig, notes] = legacyPlotToFigure(p, defaults, layout)` | private folder | The figure that draws what one plot of a version-1 config drew, for its migration only. |
| `id = nextFreeId(base, used, opts)` | Hidden, Static | BASE, or "BASE (n)" with the smallest free n &gt;= 2: a figure id that names other files than USED. |

#### Method details

##### EphysAnalysisConfig.EphysAnalysisConfig

```matlab
obj = EphysAnalysisConfig(s)
```

A set of quick-look figures, described in one value.

Source: [analysis/@EphysAnalysisConfig/EphysAnalysisConfig.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/EphysAnalysisConfig.m)

<details><summary>Help text</summary>

```text
  An analysis config says which datasets to read, how to align them
  (an event reference, an epoch window and a trial selection shared by
  every figure unless a figure or panel overrides them), which figures
  to draw and how to export them and report on them. It has no GUI
  dependency: EphysAnalysisApp edits one, EphysAnalysisRunner runs
  one, and EphysAnalysisScript writes scripts from one. It round-trips
  through JSON exactly (Inf / NaN / empty values included).

  Sections (see defaults(section))
    Source    Mode "project" (a pipeline project: Root, OutputRoot,
              NamePattern, Selection "all"|"list", Datasets keys) or
              "folders" (Folders: the output folders themselves)
    Defaults  EventRef, Window (EpochWindow) and Selection
              (TrialSelection) used by every figure whose ref / window /
              selection is "default"
    Figures   struct array, one entry per figure (defaults("Figure")):
              one observation's panels (a unit, a channel or the
              dataset: observe) on a grid with spans (grid), each
              panel of a type (panelTypes) drawing one or more layers,
              each layer bound to a source (FigureSources) that either
              follows the observation or names fixed items: id,
              autoId, enabled, title, observe, grid, panels, ref,
              window, selection, sessions, probe, style, aesthetics.
              sessions (defaults("FigureSessions")) with enabled true
              makes it a session figure: drawn once across the ticked
              (or listed) datasets, each layer merged across them
              (figureSessionCompute, EphysAnalysisRunner.runSessionFigure),
              never per dataset. probe (defaults("FigureProbe")) with
              enabled true makes it a probe figure: the whole figure
              drawn once per unit or channel as a tile at its site on
              the probe, every tile on one page per dataset
              (figureProbeTiles, figureProbeCompute,
              EphysAnalysisRunner.computeProbeFigure); not also a
              session figure. Each panel holds all of its own
              options; adoptPanelOptions copies one panel's to the
              others (sharedFieldsOf: the options several types
              have), with its axis sides, adoptPanelAlignment and relinkPanels spread one
              panel's alignment or re-link every panel's.
              figureEditChanges names what an edit of a figure
              changed, changeTargets the other figures and panels
              that can take it (panelTakes: the rule both use) and
              applyChanges gives it to those picked.
              observe.perGroup draws each observation once
              per trial group of the figure's selection;
              observe.starred keeps only the starred observations
              (DatasetFavorites). A panel
              (defaults("Panel")): id, type, title, box (the axes'
              box: "auto" = the design's, "on", "off"), xLabel and
              yLabel ("" = automatic), xSide ("bottom" | "top") and
              ySide ("left" | "right"), row, col,
              rowSpan, colSpan, ref, window, selection (its own:
              its own groups, colors and legend), layers, options
              (the type's DefaultOptions), note
              (a Note) and overlays (Overlays drawn on
              its own axes: their panel is always "all"); a layer
              (defaults("Layer")): name, enabled, source, binding,
              units, channels, aggregate, event, eventsAs, color,
              lineStyle. Figure ids are a
              namespace of their own (DuplicateFigureId), panel ids
              one per figure (DuplicatePanelId); figureFor(id) is the
              spec the compute draws. The run draws each enabled
              figure once per observation on each dataset (a probe
              figure once per dataset: every observation a tile)
              (EphysAnalysisRunner.runDataset), a file each named by
              figureOutputName ({Plot} its id, {Unit} the observation,
              {Group} its trial group per group)
    Export    figure files: Formats (png / eps / svg / pdf), Folder and
              FilenamePattern with tokens, Dpi, FigureSizeCm;
              SessionsFolder (the session figures' files) and Data
              (the session figures' .mat data files: Enabled, Folder,
              FilenamePattern, MatVersion)
    Report    one HTML and / or multi-page PDF report per run (or per
              dataset)

  Usage
    cfg = EphysAnalysisConfig();
    cfg.Source.Root = "D:\EPHYS";
    cfg.Defaults.EventRef.line = "Stim";
    cfg.Defaults.Selection.groupBy = "Depth";
    cfg = cfg.addFigure("rasterPsth");   % "Raster+PSTH units": a unit's raster over its PSTH
    cfg = cfg.addFigure("continuous");   % "Continuous LFP": a channel's LFP
    cfg.save("am_quicklook.json");
    r = EphysAnalysisRunner(EphysAnalysisConfig.load("am_quicklook.json"));
    r.run();

  Values are coerced to the type and shape of the default whenever a
  section is assigned, so what JSON gives back (a one-element list as a
  scalar, "Inf" as text, a heterogeneous Figures array as a cell) comes
  out right. Unknown fields are dropped (LoadWarnings lists them after
  load). Figure ids must be unique (EphysAnalysisConfig:DuplicateFigureId).
  A figure's id is automatic while its autoId is true (a new figure's,
  until an id of the user's own is given): it follows the figure's
  panels and data (autoFigureId: "Raster+PSTH units"), made unique by
  " (2)", " (3)", ... (nextFreeId), whenever Figures is assigned (every
  edit, load). A figure with autoId false and no id gets "figure_<n>";
  a figure's panel without an id gets "<type>_<n>".

  Version 2 (this one) has no plots: config version 1's Plots and
  SessionPlots sections are migrated once, when a version-1 file is
  loaded (load, fromStruct): every plot becomes a figure of the same id
  and every session plot a session figure (Figure.sessions), each note
  of what could not be carried a LoadWarnings line ("plot psth_1
  migrated to figure psth_1: ..."); save writes version 2. The
  migration lives in private/legacy*.m (legacyMigrate,
  legacyPlotToFigure, legacyNormalizePlot, legacyPlotDefaults,
  legacyPlotKinds) and is used for nothing else.

  See also EphysAnalysisRunner, EphysAnalysisScript, EphysAnalysisApp,
  EphysAnalysisConfig.defaults, EphysAnalysisConfig.validate.

Constructor:
  Defaults, or from a struct (see fromStruct).
```

</details>

##### EphysAnalysisConfig.addFigure

```matlab
[obj, id] = addFigure(obj, template, opts)
```

Append a figure: a template's name ("rasterPsth") or a (partial) figure struct.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `template` |  | `"rasterPsth"` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Id` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  [CFG, ID] = cfg.addFigure("rasterPsth", Id="unit_card")
  returns the new config and the figure's id. An id given
  (Id=, or the struct's id) is the figure's own (autoId
  false); without one the id is automatic (autoId true):
  autoFigureId's, "Raster+PSTH units", or "<that> (n)" when
  another figure has it, and it follows the figure's panels
  and data from then on. The templates (figureTemplates):
  "rasterPsth" (the default: a 2 x 1 grid, a raster flush over
  a PSTH, each with a units layer following the observed
  unit), one per panel type ("psth", "raster", "continuous",
  "heatmap", "waveforms", "probemap", "corrmap":
  one panel holding defaultLayer(type)) and "blank" (an
  empty 1 x 1 grid). A figure that names no observe.data
  (every template) observes what its following layers read
  (followedData: units for the unit templates, LFP for
  continuous and spectrogram, the dataset for a heat map, a
  probe map, a correlation map or a blank figure). Errors: EphysAnalysisConfig:BadValue
  (an unknown template), EphysAnalysisConfig:DuplicateFigureId.
```

</details>

##### EphysAnalysisConfig.adoptPanelAlignment

```matlab
fig = adoptPanelAlignment(fig, panelId)
```

Make one panel's alignment the figure's, and every panel follow it.

Source: [analysis/@EphysAnalysisConfig/adoptPanelAlignment.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/adoptPanelAlignment.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `fig` | `(1,1) struct` | *(required)* |  |
| `panelId` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  FIG = EphysAnalysisConfig.adoptPanelAlignment(FIG, PANELID), for
  figure FIG (a Figures entry): when the panel's ref / window / selection
  are its own (structs), they become the figure's ref / window /
  selection (a "default" part leaves the figure's as it is); then every
  panel's ref, window and selection are set to "default", so every panel
  takes the figure's alignment and trial groups.
  Error: EphysAnalysisConfig:NoPanel.

  See also EphysAnalysisConfig.adoptPanelOptions, EphysAnalysisConfig.relinkPanels.
```

</details>

##### EphysAnalysisConfig.adoptPanelOptions

```matlab
[fig, changed] = adoptPanelOptions(fig, panelId)
```

Copy one panel's options and axis sides to the other panels of its figure.

Source: [analysis/@EphysAnalysisConfig/adoptPanelOptions.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/adoptPanelOptions.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `fig` | `(1,1) struct` | *(required)* |  |
| `panelId` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  FIG = EphysAnalysisConfig.adoptPanelOptions(FIG, PANELID), for figure
  FIG (a Figures entry):
  - the panel's values of the options several types share
    (sharedFieldsOf: bins, measure, baseline, auroc, maskAfterStop,
    the waveform inset, stack, stackSpacing and yLimMode) go to every
    other panel whose type has them (yLim, in the type's units, only to
    the panels of its type: a panel of another type taking "fixed" keeps
    its own yLim; one with no yLim keeps its own yLimMode instead). The baseline (with its auroc settings)
    goes only where the type takes its Mode: a PSTH or a heat map of
    spikes none, subtract, zscore, percent or auroc; a rate or tuning
    panel none, subtract, ratio or zscore; a continuous, unit
    correlation or signal heat map panel none or subtract (a heat map
    is of a signal when its first enabled layer reads one). Elsewhere
    the panel keeps its own. The stack goes only where the type takes
    its value (stackModes: "items" is a continuous panel's alone);
    elsewhere the panel keeps its own stack and stackSpacing
  - the panel's other options (the type-specific ones, e.g. a PSTH's
    histStyle, fill, normalize, yLim; a waveforms panel's waveform) go
    to every other panel of the same type
  Panels of other types keep their other options.
  - the panel's axis sides (xSide, ySide: layout, not options) go to
    every other panel; its label texts (xLabel, yLabel), like its title,
    stay each panel's own

  [FIG, CHANGED] = ... also says what changed: a struct array, one entry
  per other panel whose options or sides changed or that kept its
  baseline, with
    id      the panel's id
    fields  the options (and xSide, ySide) whose values changed (a
            string row)
    kept    "baseline", "stack" and / or "yLimMode" when the panel
            kept its own because its type does not take the value (a
            "fixed" yLimMode: it has no yLim of its own), else empty
            (a string row)
  Error: EphysAnalysisConfig:NoPanel.

  Whether a panel takes a value is panelTakes' rule.

  See also EphysAnalysisConfig.sharedFieldsOf, EphysAnalysisConfig.panelTakes, EphysAnalysisConfig.relinkPanels,
  EphysAnalysisConfig.adoptPanelAlignment.
```

</details>

##### EphysAnalysisConfig.aggregates

```matlab
a = aggregates(type, source)
```

How a panel type draws a fixed layer's several items (a string row of Layer.aggregate values).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `type` | `(1,1) string` | *(required)* |  |
| `source` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  A = EphysAnalysisConfig.aggregates(TYPE, SOURCE): a raster,
  PSTH, continuous, rate or tuning panel "each" (an item each)
  or "mean" (their mean, a band across them); a spectrum,
  spectrogram or coherence panel, SOURCE a signal (SignalSources),
  "each" or "magnitude" (the channels as one: their vector
  magnitude, each channel's static part out first, as
  figureChronuxLayer reads it, e.g. a 3-axis accelerometer's
  AUX channels); any other "each". One list for validate and
  the figure editor (figureEditorChoices).
```

</details>

##### EphysAnalysisConfig.applyChanges

```matlab
F = applyChanges(F, D, T, changes)
```

Give the targets T (changeTargets' rows) the changed values.

Source: [analysis/@EphysAnalysisConfig/applyChanges.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/applyChanges.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `F` | `struct` | *(required)* |  |
| `D` | `(1,1) struct` | *(required)* |  |
| `T` | `struct` | *(required)* |  |
| `changes` | `struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  F = EphysAnalysisConfig.applyChanges(F, D, T, CHANGES): each row's
  figure takes the figure settings of CHANGES (figureEditChanges'
  entries), once, and its panel (row.panel) the panel settings. A
  field of an alignment the figure or panel uses but does not have of
  its own makes it its own first, from the one it uses (the figure's,
  else the Defaults D's), as the editor does when one of its rows is
  edited. The figures are not normalized here: assigning them to a
  config's Figures does that.

  See also EphysAnalysisConfig.changeTargets, EphysAnalysisConfig.figureEditChanges.
```

</details>

##### EphysAnalysisConfig.autoFigureId

```matlab
id = autoFigureId(fig)
```

The id a figure's content gives it: its active panel types, then the data it draws.

Source: [analysis/@EphysAnalysisConfig/autoFigureId.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/autoFigureId.m)

<details><summary>Help text</summary>

```text
  ID = EphysAnalysisConfig.autoFigureId(FIG) names the figure entry FIG
  by what it holds, as "<types> <data>", e.g. "Raster+PSTH units",
  "Continuous LFP", "Raster+PSTH+Continuous units+LFP":
  - <types>: the Short name (panelTypes) of each active panel's type (a
    panel with an enabled layer), in grid order (by row, then column),
    each once, joined by "+"; "Blank" when no panel is active. A type
    panelTypes does not know is named by its type, first letter upper
    case
  - <data>: observe.data (unless "dataset"), then each source the
    active panels' enabled layers read, in that order, each once,
    joined by "+"; an events layer counts only where it is the data
    (on an event-trace panel, or drawn as a spike train: eventsAs
    "train"), not as marks or spans. "dataset" when there is none
  Only letters, digits, "+" and single spaces are used, so the id is
  file-name safe. The id is not made unique here: normalizeFigures
  gives every figure whose autoId is true this id, or "<id> (n)" with
  the next free n when another figure has it (a figure keeps an id
  that still fits its content, so an edit elsewhere renames no other
  figure).

  See also EphysAnalysisConfig.normalizeFigures, EphysAnalysisConfig.duplicateFigure,
  EphysAnalysisConfig.panelTypes.
```

</details>

##### EphysAnalysisConfig.baselineModes

```matlab
modes = baselineModes(type, source)
```

The options.baseline Modes a panel type takes (a string row; "none" for a type without a baseline).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `type` | `(1,1) string` | *(required)* |  |
| `source` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  MODES = EphysAnalysisConfig.baselineModes(TYPE, SOURCE): a
  PSTH or a heat map of spikes none, subtract, zscore,
  percent or auroc; a heat map whose first enabled layer
  reads a signal (SOURCE in SignalSources), a continuous
  panel or a unit correlation map none or subtract; a rate or
  tuning panel firingRate's none, subtract, ratio or zscore;
  a spectrogram chronuxNormalize's none, db, percent, zscore
  or ratio (adoptPanelOptions copies that one as is). SOURCE
  (default "") only matters to a heat map.
  One list for validate, the figure editor (figureEditorChoices)
  and adoptPanelOptions.
```

</details>

##### EphysAnalysisConfig.categoryOf

```matlab
cat = categoryOf(source, type)
```

The category in which a panel type draws a layer source ("" = it does not).

<details><summary>Help text</summary>

```text
  CAT = EphysAnalysisConfig.categoryOf(SOURCE, TYPE) is the
  category of SOURCE (sourceCategories) that panel type TYPE
  accepts (panelTypes().Categories): "point", "continuous",
  "unit" or "". units / detected are "point" in a
  raster, PSTH, heat map, rate, tuning, spectrum, spectrogram or
  coherence panel and "unit" in a waveforms panel,
  probe map or correlation map. An events layer is "point" in
  every panel that shares the time axis (raster, psth,
  continuous, heatmap, spectrogram: marks or latency lines), whatever its
  categories, and "" elsewhere. An event-trace panel draws
  events layers only: any other source is "" there.
```

</details>

##### EphysAnalysisConfig.changeTargets

```matlab
T = changeTargets(F, D, k, j, changes)
```

The other figures (or panels) that can take the changes made to figure K, with their values now.

Source: [analysis/@EphysAnalysisConfig/changeTargets.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/changeTargets.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `F` | `struct` | *(required)* |  |
| `D` | `(1,1) struct` | *(required)* |  |
| `k` | `(1,1) double` | *(required)* |  |
| `j` | `(1,1) double` | *(required)* |  |
| `changes` | `struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  T = EphysAnalysisConfig.changeTargets(F, D, K, J, CHANGES), F the
  figures (Config.Figures) after an edit of figure K with its panel J
  selected, D the Defaults, CHANGES figureEditChanges' entries: a
  struct array, one row per target:
    figure     its index in F
    panel      its panel's index (0: the changes are the figure's)
    figureId   F(figure).id
    panelId    the panel's id ("" for a figure)
    panelType  the panel's type ("" for a figure)
    current    its values now, a cell per change (an alignment it
               uses but does not have of its own: the one it uses,
               the figure's or the Defaults')
    same       true when it has every changed value already
  With only figure settings changed, every other figure is a row. With
  a panel setting among them, every other panel of every figure is a
  row, figure K's too, when it takes each of them: an option it has
  and its type takes (panelTakes); the figure settings go to the
  panel's figure with it. A target without one of the paths (a
  panel of another type) is not a row.

  See also EphysAnalysisConfig.figureEditChanges, EphysAnalysisConfig.applyChanges,
  EphysAnalysisConfig.panelTakes.
```

</details>

##### EphysAnalysisConfig.defaultLayer

```matlab
L = defaultLayer(type)
```

A new layer for a panel type: its first source, bound as the type's DefaultBinding.

<details><summary>Help text</summary>

```text
  L = EphysAnalysisConfig.defaultLayer(TYPE) is defaults("Layer")
  with the first source of the type's first category (units
  for raster / psth / heatmap / waveforms / probemap /
  corrmap, LFP for continuous; an events layer, fixed, for
  eventTrace) and the
  type's DefaultBinding, so a new panel draws at once.
  Error: EphysAnalysisConfig:BadValue (an unknown type).
```

</details>

##### EphysAnalysisConfig.defaults

```matlab
s = defaults(section)
```

Default settings of one analysis-config section (config version 2).

Source: [analysis/@EphysAnalysisConfig/defaults.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/defaults.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `section` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  S = EphysAnalysisConfig.defaults(SECTION) is the single source of truth
  for field names, types and shapes: normalizeSection coerces every
  assigned value to match them, and eventRef / epochWindow /
  trialSelection / selectUnits / renderFigure fill what a caller leaves
  out from here. (Version 1's Plot, SessionPlot and Aux sections live on
  only to migrate a version-1 file: private/legacyPlotDefaults.)

  Config sections   Source, Defaults, Export, Report, Figure (one entry
                    of Figures)
  Building blocks   EventRef, SequenceStep (one step of an EventRef's
                    sequence), EpochWindow, TrialSelection, UnitSelection,
                    Style, Auroc, Waveform, Latency (a figure's
                    first-spike latency and response onset: how they are
                    found, once for all its panels), FirstSpike (a
                    raster's first-spike latency marks: their look),
                    LatencyBox (a PSTH's box plot of the first-spike
                    latencies: its look), Note, Overlay (one
                    entry of a panel's overlays), EventMark (an events
                    layer's event: an EventRef and its mark's look);
                    a figure's Observe (what it is drawn for),
                    FigureSessions (drawn across datasets), FigureProbe
                    (laid out on the probe), Panel (one entry
                    of its panels; options from panelTypes) and Layer
                    (one entry of a panel's layers)

  See also EphysAnalysisConfig, EphysAnalysisConfig.normalizeSection.
```

</details>

##### EphysAnalysisConfig.duplicateFigure

```matlab
[obj, id] = duplicateFigure(obj, from)
```

Copy figure FROM (an id or an index) right after it, as "&lt;base&gt; (n)".

<details><summary>Help text</summary>

```text
  [CFG, ID] = cfg.duplicateFigure("Raster+PSTH units") inserts
  a copy of the figure, every setting kept, after it and
  returns its id: "<base> (n)" with the smallest n >= 2 that
  no figure has (nextFreeId), where <base> is the figure's
  automatic id (autoFigureId) when its id is automatic, else
  its own id without a " (n)" it ends in ("unit_card (2)"
  copies as "unit_card (3)" while "unit_card (2)" is taken).
  The copy's autoId is the figure's: an automatic copy
  follows its own panels from then on. Error:
  EphysAnalysisConfig:NoFigure.
```

</details>

##### EphysAnalysisConfig.emptyFigures

```matlab
F = emptyFigures()
```

A 1x0 struct array with the figure fields.

##### EphysAnalysisConfig.enabledFigures

```matlab
ids = enabledFigures(obj)
```

Ids of the enabled figures drawn per dataset, in order (session figures apart).

##### EphysAnalysisConfig.enabledSessionFigures

```matlab
ids = enabledSessionFigures(obj)
```

Ids of the enabled session figures, in order: drawn across the datasets after them.

##### EphysAnalysisConfig.figureCells

```matlab
[cells, overlap] = figureCells(fig)
```

Which panel holds each cell of a figure's grid.

Source: [analysis/@EphysAnalysisConfig/figureCells.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/figureCells.m)

<details><summary>Help text</summary>

```text
  [CELLS, OVERLAP] = EphysAnalysisConfig.figureCells(FIG) is a rows x
  cols matrix of FIG.grid: 0 for an empty cell, k for a cell that panel
  FIG.panels(k) covers (its row / col and spans). A cell two panels
  cover holds the first; OVERLAP lists each such pair once, an n x 2
  matrix of panel indices [first second] (n = 0 when none overlap). The
  parts of a panel outside the grid are left out (validate reports them).

  See also EphysAnalysisConfig.placePanel, EphysAnalysisConfig.removePanel.
```

</details>

##### EphysAnalysisConfig.figureEditChanges

```matlab
changes = figureEditChanges(before, after, panel)
```

The settings an edit of one figure changed that other figures (or panels) could take too.

Source: [analysis/@EphysAnalysisConfig/figureEditChanges.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/figureEditChanges.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `before` | `(1,1) struct` | *(required)* |  |
| `after` | `(1,1) struct` | *(required)* |  |
| `panel` | `(1,1) double` | `0` |  |

<details><summary>Help text</summary>

```text
  CHANGES = EphysAnalysisConfig.figureEditChanges(BEFORE, AFTER, PANEL)
  compares a figure (a Figures entry) before and after an edit made with
  its panel PANEL (an index; 0 = none) selected, and returns a struct
  array, one entry per value that changed:
    scope   "figure" (a setting of the figure) or "panel" (of the panel)
    path    where, from the figure or the panel: "style.FontSize",
            "options.stack", "options.bins.BinSec", "ref.line"
    value   its value after the edit
  A path goes down into a struct while both sides are scalar structs of
  the same fields, so an edit of one field names that field; a value
  that changes shape (an alignment of its own instead of "default", a
  struct array) is one entry.
  What belongs to one figure is left out: the figure's id, autoId,
  title, enabled, panels and remembered looks (aesthetics), its grid
  but for the spacing and the custom gaps (spacing, gapUnits, rowGap,
  colGap); the panel's id, type, title, axis labels, place, spans and
  size, layers, overlays and note text. The panel is compared only when
  the edit kept the figure's panels (the same ids) and the panel's type.
  None: an edit of something left out only (a layer, the title).

  See also EphysAnalysisConfig.changeTargets, EphysAnalysisConfig.applyChanges.
```

</details>

##### EphysAnalysisConfig.figureFor

```matlab
spec = figureFor(obj, id)
```

A figure with every "default" resolved: what the compute draws.

Source: [analysis/@EphysAnalysisConfig/figureFor.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/figureFor.m)

<details><summary>Help text</summary>

```text
  SPEC = cfg.figureFor(ID) (ID a figure id or an index) is the Figures
  entry with
  - ref / window / selection taken from Defaults where "default"
  - observe.kind added (observeKind of observe.data: "unit", "channel"
    or "dataset"), and observe.units.source set to observe.data for
    units or detected (else "units"; a complete UnitSelection, for
    selectUnits)
  - each panel's ref / window / selection taken from the figure's
    (resolved) where "default", and two fields added: aligned
    (panelTypes().Aligned of its type) and sharesTime (the type shares
    time and both its ref and window were "default": it takes the
    figure's time axis; a selection of its own does not change that; a
    coherence panel shares it only over time, options.overTime, on the
    aligned time base). A
    panel whose selection differs from the figure's computes its own
    epochs and groups (figureCompute)
  - each panel's options completed against its type's DefaultOptions
  - each layer's category added (categoryOf: "point", "continuous",
    "unit", or "" where the type does not draw the source) and
    its units.source set to its source (a complete UnitSelection)
  A panel of an unknown type keeps its empty options, with aligned and
  sharesTime false. Error: EphysAnalysisConfig:NoFigure.

  See also EphysAnalysisConfig.observeKind,
  EphysAnalysisConfig.panelTypes.
```

</details>

##### EphysAnalysisConfig.figureIds

```matlab
ids = figureIds(obj)
```

Ids of every figure, in order (a string row).

##### EphysAnalysisConfig.figureIndex

```matlab
k = figureIndex(obj, id)
```

Index of the figure with this id in Figures (0 = none).

##### EphysAnalysisConfig.figureTemplates

```matlab
T = figureTemplates()
```

The figures addFigure starts from.

Source: [analysis/@EphysAnalysisConfig/figureTemplates.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/figureTemplates.m)

<details><summary>Help text</summary>

```text
  T = EphysAnalysisConfig.figureTemplates() has one row per template:
    Template     its name, as addFigure takes it
    Label        name shown in the app
    Description  one line
    Figure       the partial figure struct addFigure normalizes

  "rasterPsth" (first, addFigure's default) is a 2 x 1 grid of equal
  rows drawn flush (spacing "none"): raster_1 over psth_1, each with one
  units layer following the observed unit. Each panel type has a
  template of its own: one panel ("<type>_1") holding
  defaultLayer(type) (a coherence panel two: the observed unit, then the
  LFP of its channel, a spike-field coherence). "blank" is an empty 1 x
  1 grid.

  See also EphysAnalysisConfig.addFigure, EphysAnalysisConfig.panelTypes.
```

</details>

##### EphysAnalysisConfig.followedData

```matlab
d = followedData(fig)
```

The data a figure's following layers read: what addFigure observes when not told.

<details><summary>Help text</summary>

```text
  D = EphysAnalysisConfig.followedData(FIG) is "units" when an
  enabled layer following the observation reads sorted units,
  else "detected" when one reads detections, else the signal
  of the first one that reads a signal (LFP / MUA / SPIKE /
  AUX), else "dataset" (no layer follows).
```

</details>

##### EphysAnalysisConfig.fromStruct

```matlab
obj = fromStruct(s)
```

Build a config from a struct (e.g. decoded JSON).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `s` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  Missing sections take their defaults; unknown fields are dropped
  and listed in LoadWarnings (a version-2 struct holding Plots or
  SessionPlots too: unknown top-level fields). A struct of
  version 1 (its version field 1) is migrated first
  (private/legacyMigrate): its plots become figures and its
  session plots session figures, of the same ids, every note of
  the conversion a LoadWarnings line ("plot <id> migrated to
  figure <id>: ...").
```

</details>

##### EphysAnalysisConfig.isequalConfig

```matlab
tf = isequalConfig(obj, other)
```

True when two configs hold the same values (NaN == NaN).

##### EphysAnalysisConfig.isProbeFigure

```matlab
tf = isProbeFigure(obj, id)
```

True when figure ID (an id or an index) is laid out on the probe (probe.enabled): a tile per observation, a page per dataset.

##### EphysAnalysisConfig.isSessionFigure

```matlab
tf = isSessionFigure(obj, id)
```

True when figure ID (an id or an index) is drawn across datasets (sessions.enabled).

##### EphysAnalysisConfig.load

```matlab
obj = load(file)
```

Read a config JSON; errors on a wrong schema or version.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  Reads version 2, and version 1 once by migrating it (its plots
  and session plots become figures: fromStruct); any other
  version, or another schema, raises EphysAnalysisConfig:BadSchema.
  save always writes version 2.
```

</details>

##### EphysAnalysisConfig.movePanel

```matlab
[fig, moved] = movePanel(fig, id, direction)
```

Swap a panel with its same-shaped neighbor above, below, left or right.

Source: [analysis/@EphysAnalysisConfig/movePanel.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/movePanel.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `fig` | `(1,1) struct` | *(required)* |  |
| `id` | `(1,1) string` | *(required)* |  |
| `direction` | `(1,1) string` | *(required)* | `mustBeMember(direction, ["up" "down" "left" "right"])` |

<details><summary>Help text</summary>

```text
  [FIG, MOVED] = EphysAnalysisConfig.movePanel(FIG, ID, DIRECTION) swaps
  the places (row, col) of panel ID of figure FIG (a Figures entry) and
  the panel next to it in DIRECTION ("up", "down", "left" or "right")
  when that panel has the same spans and lines up with it (the same
  column for up / down, the same row for left / right). Otherwise FIG is
  returned unchanged and MOVED is false.

  Error: EphysAnalysisConfig:NoPanel.

  See also EphysAnalysisConfig.placePanel, EphysAnalysisConfig.removePanel.
```

</details>

##### EphysAnalysisConfig.normalizeFigure

```matlab
[fig, unknown] = normalizeFigure(in, path)
```

Coerce one figure entry to defaults("Figure").

Source: [analysis/@EphysAnalysisConfig/normalizeFigure.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/normalizeFigure.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `in` |  | `struct()` |  |
| `path` | `(1,1) string` | `"Figure"` |  |

<details><summary>Help text</summary>

```text
  [FIG, UNKNOWN] = EphysAnalysisConfig.normalizeFigure(IN, PATH) fills the
  fields IN leaves out, coerces the rest (see normalizeSection) and drops
  unknown fields (their paths, prefixed by PATH, in UNKNOWN):
  - autoId, when IN does not give it, is true for a blank id and false
    for an id IN names (that id is then the figure's own); the
    automatic id itself is given when the figure is stored in a config
    (normalizeFigures: autoFigureId, unique among the figures)
  - ref, window and selection are the string "default" (the config's
    Defaults, see figureFor) or a struct, normalized as an EventRef /
    EpochWindow / TrialSelection; an empty value means "default"
  - observe and grid are coerced to their defaults
    (grid.rowHeights and grid.colWidths stay vectors: [] = equal;
    grid.rowGaps and grid.colGaps too: [] = rowGap / colGap each)
  - panels is a list of panels (a struct array, a cell from jsondecode,
    one struct or [] for none), each normalizePanel'd; a panel without
    an id gets "<type>_<n>", and two panels with one id raise
    EphysAnalysisConfig:DuplicatePanelId
  - aesthetics is a list of rules, normalized by
    PlotAesthetics.normalizeRules

  See also EphysAnalysisConfig.normalizePanel, EphysAnalysisConfig.figureFor.
```

</details>

##### EphysAnalysisConfig.normalizeFigures

```matlab
[F, unknown] = normalizeFigures(v)
```

Figures from a struct array, a cell array (jsondecode) or [].

<details><summary>Help text</summary>

```text
  Every entry is normalized (normalizeFigure); an entry with
  autoId false and no id gets "figure_<n>"; two such entries
  with one id raise EphysAnalysisConfig:DuplicateFigureId.
  Every entry with autoId true gets its automatic id
  (autoFigureId), unique among the figures by the next free
  " (n)" (nextFreeId; ids compared as {Plot} writes them,
  case-blind): an entry keeps the id it has while that is the
  automatic id or "<it> (n)" and no figure before it (or with
  an id of its own) has it, so only the figures whose content
  changed are renamed; the others take the next free id.
```

</details>

##### EphysAnalysisConfig.normalizeLayer

```matlab
[L, unknown] = normalizeLayer(in, path)
```

Coerce one figure layer to defaults("Layer").

Source: [analysis/@EphysAnalysisConfig/normalizeLayer.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/normalizeLayer.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `in` |  | `struct()` |  |
| `path` | `(1,1) string` | `"Layer"` |  |

<details><summary>Help text</summary>

```text
  [L, UNKNOWN] = EphysAnalysisConfig.normalizeLayer(IN, PATH) fills the
  fields IN leaves out, coerces the rest (see normalizeSection) and drops
  unknown fields (their paths, prefixed by PATH, in UNKNOWN). The nested
  units (a UnitSelection without its source), event (an EventMark) and
  event.sequence (SequenceStep each) are coerced as normalizeSection does.

  See also EphysAnalysisConfig.normalizePanel, EphysAnalysisConfig.defaults.
```

</details>

##### EphysAnalysisConfig.normalizePanel

```matlab
[p, unknown] = normalizePanel(in, path)
```

Coerce one figure panel to defaults("Panel").

Source: [analysis/@EphysAnalysisConfig/normalizePanel.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/normalizePanel.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `in` |  | `struct()` |  |
| `path` | `(1,1) string` | `"Panel"` |  |

<details><summary>Help text</summary>

```text
  [P, UNKNOWN] = EphysAnalysisConfig.normalizePanel(IN, PATH) fills the
  fields IN leaves out, coerces the rest (see normalizeSection) and drops
  unknown fields (their paths, prefixed by PATH, in UNKNOWN):
  - ref, window and selection are the string "default" (the figure's)
    or a struct, normalized as an EventRef / EpochWindow /
    TrialSelection; an empty value means "default"
  - layers is a list of layers (a struct array, a cell from jsondecode,
    one struct or [] for none), each normalizeLayer'd
  - note is a Note (defaults("Note")) and overlays a list of Overlays
    (defaults("Overlay")); an overlay's panel is always
    "all" (it is drawn on the panel's own axes)
  - options are coerced to the type's DefaultOptions (panelTypes), so a
    changed type re-seeds them: fields the type knows keep their values,
    the others are dropped. An unknown type keeps an empty options
    struct (validate reports the type).

  See also EphysAnalysisConfig.normalizeFigure, EphysAnalysisConfig.panelTypes.
```

</details>

##### EphysAnalysisConfig.normalizeSection

```matlab
[s, unknown] = normalizeSection(section, in)
```

Coerce a section struct to the type/shape of its defaults.

Source: [analysis/@EphysAnalysisConfig/normalizeSection.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/normalizeSection.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `section` | `(1,1) string` | *(required)* |  |
| `in` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  [S, UNKNOWN] = EphysAnalysisConfig.normalizeSection(SECTION, IN) follows
  EphysPipelineConfig.normalizeSection:
  - fills missing fields from defaults(SECTION)
  - coerces each present value to the class and shape of the default:
    logical scalars, double scalars / rows, string scalars / lists, nested
    structs recursively; the strings "Inf", "-Inf", "NaN" (writeJsonFile
    NonFinite="string") and JSON null ([]) become numbers
  - drops fields the defaults do not have and returns their paths
  and adds what the analysis config needs on top:
  - list fields (a string default of one element, such as pairingFlags
    "ok") stay lists: ListFields names them
  - an EpochWindow's stop, and a raster or heat map panel's
    rasterSortEvent, is [] or an EventRef (normalized in turn; a line
    name is short for one)
  - an EventRef's sequence is a list of SequenceStep structs, a panel's
    overlays a list of Overlays (a struct array, a cell or one struct in;
    a 1 x n struct array out)

  See also EphysAnalysisConfig.defaults, EphysAnalysisConfig.normalizeFigure.
```

</details>

##### EphysAnalysisConfig.observeKind

```matlab
kind = observeKind(fig)
```

What a figure is drawn for: "unit", "channel" or "dataset".

<details><summary>Help text</summary>

```text
  KIND = EphysAnalysisConfig.observeKind(FIG) follows
  FIG.observe.data: "unit" for units or detected (a sorted
  unit, or a channel's detections), "channel" for a signal
  (LFP / MUA / SPIKE / AUX), "dataset" for the dataset (and
  for a value that is none of ObserveData: validate says so).
```

</details>

##### EphysAnalysisConfig.panelTakes

```matlab
[tf, kept] = panelTakes(P, Q, path)
```

Whether panel Q can take panel P's option at PATH.

Source: [analysis/@EphysAnalysisConfig/panelTakes.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/panelTakes.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `P` | `(1,1) struct` | *(required)* |  |
| `Q` | `(1,1) struct` | *(required)* |  |
| `path` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  [TF, KEPT] = EphysAnalysisConfig.panelTakes(P, Q, PATH), PATH an
  option ("stack") or a field of one ("baseline.Mode", "bins.BinSec"):
  TF is true when Q has the option and its type takes P's value:
  - Q's type is P's, or the option is one both types share
    (sharedFieldsOf); a type's own options (a PSTH's histStyle, yLim
    in the type's units) go only to panels of that type
  - the baseline Mode (PATH "baseline", "baseline.Mode" or "auroc":
    the auroc settings go with it) is one of Q's (baselineModes, by
    its first enabled layer's source), where Q's type shares the
    baseline
  - the stack (PATH "stack" or "stackSpacing") is one of Q's type's
    (stackModes: "items" is a continuous panel's alone)
  - a "fixed" yLimMode goes to a panel of another type only when it
    has limits of its own (its yLim, in its type's units)
  KEPT names the rule that refused it ("baseline", "stack" or
  "yLimMode"; "" when Q lacks the option or does not share it).
  One rule for Apply to all panels (adoptPanelOptions) and for the
  changes applied to other figures (changeTargets).

  See also EphysAnalysisConfig.adoptPanelOptions, EphysAnalysisConfig.changeTargets.
```

</details>

##### EphysAnalysisConfig.panelTypes

```matlab
T = panelTypes()
```

The panel types of a figure: the data each draws and its options.

Source: [analysis/@EphysAnalysisConfig/panelTypes.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/panelTypes.m)

<details><summary>Help text</summary>

```text
  T = EphysAnalysisConfig.panelTypes() has one row per type of the
  panels of a figure (the Figures section):
    Type            "raster" | "psth" | "continuous" | "heatmap" |
                    "waveforms" | "probemap" | "corrmap" | "rate" |
                    "tuning" | "spectrum" | "spectrogram" | "coherence" |
                    "eventTrace"
    Label           name shown in the app
    Short           one word: the type's part of an automatic figure id
                    (autoFigureId: "Raster+PSTH units")
    Categories      the source categories its layers draw
                    (sourceCategories: point, continuous, unit)
    Aligned         true when it is cut into epochs around events (its
                    ref and window are used)
    SharesTime      its x axis is time from the event: while its ref and
                    window are "default" it takes the figure's time axis,
                    and it takes events layers (marks or a train)
    OneGroup        it draws one trial group (options.group)
    MultiLayer      it draws every enabled layer (else the first only)
    DefaultBinding  what a new layer of the type binds to: "observation"
                    (the previewed / generated unit or channel) or
                    "fixed" (the units / channels / line it names)
    Description     one line
    DefaultOptions  the type's options struct (Panel.options): the
                    fields and defaults normalizePanel coerces to. Field
                    names repeat the Plot's where the meaning is the same
                    (bins, measure, baseline, histStyle, rasterSort, ...)

  Per-panel y and color limits (options.yLim, options.cLim: [] =
  automatic, else [lo hi]) live in the options because one figure holds
  different axes; a figure's Style.YLim / Style.CLim are not used. Every
  type with a y axis of values (PSTH, continuous, waveforms, rate,
  tuning, spectrum, coherence) takes options.yLimMode, one vocabulary
  (EphysAnalysisConfig.YLimModes):
    "auto"   (default) each axis fits its data (the type's own: an auROC
             and a coherence 0 to 1); in a stack each row fits itself,
             scaled to its own reach (its top named on the right axis)
    "rows"   a stack's rows share one scale, the reach of them all (an
             axis without rows: as "auto", its groups share it already)
    "batch"  one range for every observation of a run of the figure
             (EphysAnalysisRunner.run: Generate, Export): the union of
             their extents (figureYExtents, figureBatchYLim), a stack's
             rows on that one scale; drawn alone (the preview) a panel
             takes its own range, as "rows"
    "fixed"  options.yLim ([lo hi]; a stack: every row's range)

  A PSTH or a heat map of spikes takes baseline Mode "auroc" (each bin's
  auROC against the baseline window, spikePSTH's BaselineMode "auroc")
  with its auroc settings (defaults("Auroc")).
  Stacks, one vocabulary for every type that takes them
  (EphysAnalysisConfig.stackModes): a PSTH, continuous, heat map (rows
  "items"), tuning, spectrum, spectrogram or coherence panel with stack
  "groups" draws one row per trial group (a tuning panel's series), the
  first on top as a raster lists its groups, instead of the groups
  overlaid (a heat map, a spectrogram, a coherogram: instead of the one
  group options.group names); a continuous panel's stack "items" draws a
  row per channel (or layer mean), the groups overlaid in each.
  stackSpacing is the row step as a multiple of the row height, the
  tallest row's (1: the rows touch; below 1 they overlap; an image's
  rows never overlap). Line rows name their groups on the left axis and
  each row's top (a PSTH's peak) on the right; image rows (a
  spectrogram's, a coherogram's, a heat map's block of units) share the
  time axis and one color scale and color bar, each with its group's
  color strip at the left. A raster panel above a stacked PSTH draws
  the rasters (a raster lists its groups in blocks already: it takes no
  stack). The first-spike latencies and response onsets are the
  figure's: its latency block (Figure.latency, defaults("Latency"):
  the method, window, baseline and CUSUM) finds them once per unit and
  alignment (figureLatencies), and the panels keep only how they are
  drawn. A raster's firstSpike (defaults("FirstSpike")) marks each
  epoch's first spike, a PSTH's latencyBox (defaults("LatencyBox"))
  draws a box plot of those latencies per trial group in a band above
  its traces (in each row when stacked, outside every row's y range
  whatever its yLimMode). A raster's or PSTH's onsetLine draws the
  unit's response onset as a vertical line: "unit" one over every
  epoch, "groups" each trial group's in its color ("off": none). A
  rasterSort "latency" (a raster, a heat map of trials; an event trace
  has no spikes: time order) orders the epochs by those latencies
  (epochs with none last).
  A PSTH's trialCount says how many trials each group holds: "text"
  writes "n = 24" per group in the group's color (a stack: at the right
  end of each row; a heat map: beside each row), "legend" appends
  "(n = 24)" to the group's legend entry (a heat map: to its row label).
  A PSTH's display "heatmap"
  draws its first item (unit or mean) as an image instead: a row per
  trial group, the first on top, colored on that item's own range
  (cLim, else its rows' range; an auROC: 0 to 1) in colormap ("" = the
  design's heat colormap); histStyle, fill, fillAlpha, stack,
  stackSpacing and yLim are not used then. A rate panel shows each epoch window's rate per
  trial group (firingRate), a tuning panel the rate against a trial
  parameter (tuningCurve: param, "" = the figure's first groupBy
  parameter, else the trials' first numeric one; seriesParam, "" = one
  curve). Their baseline Modes are firingRate's: none, subtract, ratio,
  zscore. A waveforms panel's layout "probe" draws every unit of its
  first layer at its place on the probe; a further layer (e.g. one
  following the observation) rings its units there. A probe map draws
  each unit as a circle colored by its value (options.value "rate" or
  "nSpikes"; "nUnits" colors the sites), or, with a waveform mode other
  than "off", as its waveform (a glyph sized by the waveform's width
  and height: the mean, with or without its band, spikes, both, or the
  template), colored by its unit's value when waveColor is true;
  unitLabels writes each unit's id beside it, clear of the
  units, with an arrow to it.
  A raster, PSTH, rate or tuning panel's waveform (defaults("Waveform"),
  EphysAnalysisConfig.WaveformInsetTypes) with a mode other than "off"
  draws its first unit's waveform as an inset (waveformInset): its time
  span (timeMs), width and height, amplitude scale (ampScale, ampLim),
  error band (band), place, box and label; a waveforms panel's waveform
  is the panel's own drawing (its mode never "off"; width and height
  size its probe glyphs). Mode "template" draws a sorted unit's template
  (no spikes read; detected spikes have none).
  A continuous panel draws each epoch's trace with trials "faint"
  (behind the mean, pale and thin) or "only" (no mean), at most
  maxTrials epochs (default 100; Inf = every one) picked evenly over
  their order. A heat map's rows
  "trials" draw one unit's epochs (a layer following the observation, or
  fixed to one unit), binned as its PSTH, sorted as a raster
  (rasterSort, rasterSortOrder, rasterByGroup); its group is not used.
  Every aligned panel may take a trial selection of its own
  (Panel.selection): its own groups, colors and legend.
  The spectral types draw Chronux analyses (Chronux must be on the
  MATLAB path: toolboxes/chronux; without it they are skipped with
  "Chronux is not on the path"). Their options are chronuxSettings'
  (figureChronuxSettings builds the settings from them; none is a shared
  option, sharedFieldsOf). A "spectrum" panel draws each layer's power spectra
  (chronuxSpectrum of a signal's channels, chronuxSpikeSpectrum of spike
  trains), the groups overlaid. A "spectrogram" draws one channel's or
  unit's power over time and frequency (chronuxSpecgram of a signal,
  chronuxSpikeSpecgram of a spike train) for one trial group, on the
  figure's time axis; its baseline Modes are chronuxNormalize's (none,
  db, percent, zscore, ratio), its Window inside the panel's window. A
  "coherence" panel takes exactly two layers, the seed then its partner,
  and pairs the seed's first item with each partner item: signal x
  signal (chronuxCoherence), spikes x signal or signal x spikes
  (chronuxSpikeField) or spikes x spikes (chronuxUnitCoherence); with
  overTime a coherogram over the moving window,
  which on the epochs shares the figure's time axis; showPhase draws the
  phase under the magnitude. Spectrum and coherence take timeBase "range":
  segments of the whole recording clear of its artifact periods, not
  the figure's epochs.
  An "eventTrace" panel draws digital or derived lines as a logic
  analyzer does, on the figure's time axis: each events layer (one line)
  a row of its own, its intervals from onset to offset, clipped at the
  window's edges, as solid bars or a logic-level trace (display "bars" |
  "line"); every epoch overlaid in the row, translucent (trials
  "overlay"), or a sub-row per epoch sorted as a raster's rows (trials
  "rows": rasterSort, rasterSortOrder, rasterByGroup, as a heat map of
  trials sorts them); colored per line (colorBy "layer": the layer's
  color, else a palette color) or by trial group; with a baseline per
  row. A bar narrower than minWidth points (a zero-length interval too)
  also gets a tick minWidth wide through its middle, so it shows at any
  size. It takes events layers only (categoryOf) and their eventsAs is
  not used. A session figure draws every session's epochs in it, as a
  raster does, its series (sessions, subjects or all) as the groups.

  See also EphysAnalysisConfig.sourceCategories, EphysAnalysisConfig.categoryOf,
  EphysAnalysisConfig.defaultLayer.
```

</details>

##### EphysAnalysisConfig.placePanel

```matlab
fig = placePanel(fig, panel, where, anchorId)
```

Add a panel to a figure above, below, left or right of another.

Source: [analysis/@EphysAnalysisConfig/placePanel.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/placePanel.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `fig` | `(1,1) struct` | *(required)* |  |
| `panel` |  | `struct()` |  |
| `where` | `(1,1) string` | `"below"` | `mustBeMember(where, ["above" "below" "left" "right"])` |
| `anchorId` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  FIG = EphysAnalysisConfig.placePanel(FIG, PANEL, WHERE, ANCHORID) adds
  PANEL (a partial panel struct, normalizePanel'd; an empty id becomes
  "<type>_<n>") next to the panel ANCHORID of figure FIG (a Figures
  entry), WHERE being:
    "below"  a new row right after the anchor's last row; its rowHeights
             entry (when the heights are given) copies that row's
    "above"  a new row right before the anchor's first row (copying its
             height)
    "right"  a new column after the anchor's last column (copying its
             colWidths entry)
    "left"   a new column before the anchor's first column
  A gap list (grid.rowGaps / colGaps, when given) gets the gap where the
  new row (column) goes on both sides of it (at an edge, the outermost
  gap again).
  The panels after the new row (column) move down (right) by one; those
  whose span crosses it grow by one; the new panel takes the anchor's
  columns (rows) and one row (column). removePanel undoes it exactly.
  The first panel of a figure without panels goes to (1, 1), the grid
  unchanged; ANCHORID is then not needed.

  Errors: EphysAnalysisConfig:NoPanel (no anchor, or no such panel),
  EphysAnalysisConfig:DuplicatePanelId.

  See also EphysAnalysisConfig.removePanel, EphysAnalysisConfig.movePanel,
  EphysAnalysisConfig.figureCells.
```

</details>

##### EphysAnalysisConfig.probeFigureIds

```matlab
ids = probeFigureIds(obj)
```

Ids of the probe figures (probe.enabled), enabled or not, in order.

##### EphysAnalysisConfig.relinkPanels

```matlab
fig = relinkPanels(fig)
```

Link every panel of a figure to the figure's alignment again.

Source: [analysis/@EphysAnalysisConfig/relinkPanels.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/relinkPanels.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `fig` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  FIG = EphysAnalysisConfig.relinkPanels(FIG), for figure FIG (a Figures
  entry), sets every panel's ref, window and selection to "default" (the
  figure's event reference, epoch window and trial selection). The
  panels' options are their own and stay as they are.

  See also EphysAnalysisConfig.adoptPanelOptions, EphysAnalysisConfig.adoptPanelAlignment.
```

</details>

##### EphysAnalysisConfig.removeFigure

```matlab
obj = removeFigure(obj, id)
```

Drop the figure with this id (error when there is none).

##### EphysAnalysisConfig.removePanel

```matlab
fig = removePanel(fig, id)
```

Drop a panel from a figure, and the rows and columns it leaves without a panel.

Source: [analysis/@EphysAnalysisConfig/removePanel.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/removePanel.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `fig` | `(1,1) struct` | *(required)* |  |
| `id` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  FIG = EphysAnalysisConfig.removePanel(FIG, ID) removes panel ID from
  figure FIG (a Figures entry), then drops every row in which no
  remaining panel starts, and every column likewise: the panels below
  (right of) a dropped row (column) move up (left), and the spans that
  crossed it shrink by one, as do its rowHeights / colWidths entries and
  a gap list (the gap under it; under the last row, the one over it). So
  it undoes placePanel exactly (a row merely crossed by a span is
  dropped too, rather than leave an empty cell behind). Removing the
  last panel leaves a 1 x 1 grid.

  Error: EphysAnalysisConfig:NoPanel.

  See also EphysAnalysisConfig.placePanel, EphysAnalysisConfig.figureCells.
```

</details>

##### EphysAnalysisConfig.save

```matlab
obj = save(obj, file)
```

Write the config as pretty JSON (atomic; Inf/NaN as strings).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |

##### EphysAnalysisConfig.sessionFigureIds

```matlab
ids = sessionFigureIds(obj)
```

Ids of the session figures (sessions.enabled), enabled or not, in order.

##### EphysAnalysisConfig.sharedFieldsOf

```matlab
f = sharedFieldsOf(type)
```

The options a panel type shares with other types (a string row; none for an unknown type).

<details><summary>Help text</summary>

```text
  Among bins, measure, baseline, auroc, maskAfterStop,
  waveform, stack, stackSpacing and yLimMode, in that order,
  those the type's options have, the rows adoptPanelOptions
  (Apply to all panels) copies across types: raster:
  maskAfterStop, waveform; psth: bins, measure, baseline,
  auroc, maskAfterStop, waveform, stack, stackSpacing,
  yLimMode; continuous: baseline, stack, stackSpacing,
  yLimMode; heatmap: bins, measure, baseline, auroc,
  maskAfterStop, stack, stackSpacing; corrmap: bins,
  baseline; rate: measure, baseline, waveform, yLimMode; tuning:
  measure, baseline, waveform, stack, stackSpacing, yLimMode;
  waveforms: yLimMode (its waveform is its own settings, not
  an inset); probemap: none (its waveform draws its units, not
  an inset). The spectral types (spectrum,
  spectrogram, coherence): stack, stackSpacing and (spectrum,
  coherence) yLimMode only (their Chronux settings are their
  own; a spectrogram's baseline is chronuxNormalize's). The
  stack options and yLimMode mean the same on every type
  (stackModes, YLimModes); yLim itself (in the type's units)
  goes only to panels of the same type.
```

</details>

##### EphysAnalysisConfig.sourceCategories

```matlab
T = sourceCategories()
```

The data categories a figure panel's layers draw, and the sources in each.

Source: [analysis/@EphysAnalysisConfig/sourceCategories.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/sourceCategories.m)

<details><summary>Help text</summary>

```text
  T = EphysAnalysisConfig.sourceCategories() has one row per category:
    Category     "point" | "continuous" | "unit"
    Label        name shown in the app
    Sources      the layer sources (FigureSources) of the category
    Aligned      true when the category is cut into epochs around events
    Description  one line

  units and detected belong to two categories, point (spike trains
  around events) and unit (per-unit summaries: waveforms, probe maps,
  correlations); the panel type decides which (categoryOf). panelTypes
  names the categories each panel type accepts.

  See also EphysAnalysisConfig.panelTypes, EphysAnalysisConfig.categoryOf.
```

</details>

##### EphysAnalysisConfig.stackModes

```matlab
modes = stackModes(type)
```

The options.stack values a panel type takes (a string row; empty for a type that does not stack).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `type` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  MODES = EphysAnalysisConfig.stackModes(TYPE): "off" (the
  trial groups overlaid, or the one group options.group names)
  and "groups" (a row per trial group, the first on top: its
  stackSpacing the row step x the row height) on a PSTH, heat
  map, tuning curve (a row per series), spectrum, spectrogram
  and coherence panel; a continuous panel also "items" (a row
  per channel or layer mean, the groups overlaid in each).
  None on a raster (it lists its groups in blocks already), a
  firing rate panel (its groups go along x), a waveforms, probe
  map or unit correlation panel (no trial groups over a shared
  axis) or an event-trace panel (a row per line already). One
  list for validate, the figure editor (syncFigureEditor,
  figureRowReason) and adoptPanelOptions.
```

</details>

##### EphysAnalysisConfig.toJson

```matlab
txt = toJson(obj, opts)
```

The JSON text save() writes (Inf / NaN as "Inf" / "NaN").

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Pretty` | `(1,1) logical` | `true` |  |

##### EphysAnalysisConfig.toStruct

```matlab
s = toStruct(obj)
```

Plain struct (schema, version, name, description, sections, Figures).

##### EphysAnalysisConfig.validate

```matlab
issues = validate(obj, opts)
```

Check an analysis config for problems before it runs.

Source: [analysis/@EphysAnalysisConfig/validate.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/validate.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `CheckPaths` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  ISSUES = cfg.validate() returns a table (Section, Field, Severity,
  Message); Severity "error" means the run cannot start, "warning" that
  part of it may not do what is meant. An empty table means clean.

  Checked
    Source    Mode; Root exists (project) or every folder does (folders);
              NamePattern parses; a "list" selection names datasets
    Defaults  the event reference, window and selection are valid (a
              filter that does not parse is a warning: it is checked
              against each dataset's trials when it runs)
    Figures   at least one figure or session figure enabled ("No figure
              is enabled.", Field "enabled"); (Field "<figure>.<field>",
              "<figure>.<panel>.<field>" or
              "<figure>.<panel>.layers(<j>).<field>") ids distinct as file
              names ({Plot} replaces characters outside A-Z a-z 0-9 _ - .
              by "_", and Windows ignores case) and file-name safe; the
              figure's ref, window and
              selection (groupBy <= 2); observe: data (ObserveData),
              channels, maxUnits, on a figure observing units an enabled units.response test (test,
              param, windows, direction, correction, alpha, test
              "auroc"'s settings, and the Statistics and Machine Learning
              Toolbox it needs; each spike layer's units.response alike),
              no layer following a "dataset" observation, a
              warning when a unit / channel observation has no
              following layer, a warning for perGroup while the figure's
              selection groups by nothing (not on a session or probe
              figure, which ignore it); size: source and units, an own
              width and height above 0; grid: whole rows and cols >= 1,
              rowHeights / colWidths [] or one positive size each,
              spacing, gapUnits, rowGap / colGap >= 0, rowGaps / colGaps
              [] or one gap >= 0 between every two rows / columns;
              latency ("<figure>.latency.<field>": method, baseline and
              baselineRate known values, the window minSec <= maxSec --
              a warning when it misses the figure's window --, the
              baseline window lo < hi, alpha in (0, 1), surprise > 0,
              whole minSpikes >= 2, the CUSUM's bin and threshold > 0,
              drift and sustain >= 0; a warning when a rule that needs a
              baseline rate has none in the figure's window);
              panels: a known type, whole row / col / spans inside the
              grid, a size in (0, 1] each way, align and valign, no
              overlaps, ids of their own (warnings:
              no panels, cells no panel covers); a panel's own ref /
              window / selection only on aligned types (its selection
              checked as the figure's), a "between" window only on a
              unit correlation, firing rate or tuning curve panel;
              layers: a source the type draws
              (categoryOf), the binding ("observation" only for spikes
              and signals, never on heatmap / probemap / corrmap but a
              heat map of trials' spike layer; AUX
              cannot follow a unit; a warning for a signal following
              another signal's channel), aggregate ("magnitude" only
              where aggregates() offers it, on a fixed layer), maxUnits (a
              warning above 8 units drawn each in a raster / PSTH /
              rate / tuning panel),
              channels, events layers only on time panels, a train only
              on raster / psth / heatmap, the mark's event reference,
              marker, size and color, a span's style, width and
              opacity, events layers only on an event-trace panel, a
              layer's color and line style, a
              raster of marks alone (an error: no rows); warnings for a
              panel without enabled layers and for several layers on a
              one-layer type (but a waveforms panel in the probe
              layout, whose further layers ring their units); the
              type's options (bins, measure, baseline modes and window
              -- "auroc" only on a PSTH or a heat map of spikes, its
              auroc settings (method, windows, whole-bin window and step,
              modulation window, cutoff, threshold, test, nResamples,
              correction, alpha, modulatedOnly with a cutoff, the
              toolbox); a signal's baseline, in a
              continuous panel or a heat map of a signal, overlapping
              the panel's window --, histStyle, normalize, fillAlpha,
              a PSTH's display (trace / heatmap),
              colormap (a warning for no colormap function) and color
              limits, the raster sort, a raster's first-spike marks
              and a PSTH's latency box plot while enabled (marker,
              size, color -- a warning for not groups or a color --, the
              box's line style and width, boxHeight 0.02-0.5, fillAlpha,
              the outliers), a raster's or PSTH's onsetLine (off, unit,
              groups), continuous
              statistic / transform / errorType and its
              toolbox, trials (off / faint / only) and
              maxTrials (whole, >= 1), heatmap rows (items / trials:
              one unit's epochs -- a spike or train layer, following
              the observation or fixed to one unit, no auROC baseline,
              the raster sort --), order ("modulation" only
              with the auROC baseline), group, the waveforms layout (a
              warning for a probe layout whose first layer follows the
              observation), probemap value, corrmap metric /
              correlation, the rate display, the tuning param /
              seriesParam (names, not the same one), the waveform
              settings (a raster's, PSTH's, rate's or tuning panel's
              inset, a waveforms panel's own: mode; while drawn its
              location, width and height, maxSpikes, time span, and
              ampLim with the fixed amplitude scale), y / color limits, the stack (stackModes:
              off, groups, a continuous panel's items; a warning on a
              heat map of trials, which does not use it) and a
              positive stackSpacing on every type that stacks, the
              yLimMode (YLimModes; "fixed" needs a yLim) on every type
              with y limits; the spectral panels'
              (spectrum, spectrogram, coherence) options by
              chronuxSettings' rules (figureChronuxSettings: tapers,
              fpass, err, errP, detrend, scale, spikeFs, the moving
              window, the range time base's range and segment, a
              spectrogram's baseline Mode and its window inside the
              panel's), a coherence panel's two enabled layers (seed,
              partner; a warning for a fixed seed of several items), a
              spectrogram's signal or spike layer; an event-trace
              panel's display, trials, colorBy,
              height, alpha, line styles and positive widths and
              rowSpacing, with warnings for an edge or baseline color
              that is not one); each panel's text note
              ("<figure>.<panel>.note.<field>": placement, alignment,
              rotation, font size and interpreter; a color that is not
              one is a warning) and overlays
              ("<figure>.<panel>.overlays(<k>).<field>": shape, axis,
              finite position (line) or edges (region, which must
              differ), layer, line style and width, opacities (0-1),
              colors (one that is not a color is a warning); two
              overlays of one name anywhere in the figure warn); the
              style (the error: ErrorType sem / std / ci95, ci95 with
              the Statistics and Machine Learning Toolbox where a PSTH,
              rate or tuning panel draws it, whole ErrorResamples >= 1,
              the bands' opacity (0-1 or NaN), edge style and width; a
              face or edge color that is not one is a warning); sessions
              (a session figure, "<figure>.sessions.<field>"): datasets,
              facet, series, colorOrder, error, match (site / mapping)
              and trialGroups known values, minSessions a whole number
              >= 1, match "mapping" a mapping file that exists
              (CheckPaths), reads and has a cell column (a listed dataset
              key without a column is a warning) and a unit observation (a channel observation matches by
              recording channel, a dataset one needs no match); with
              sessions.enabled no probe map, unit
              correlation or spectral panel and no auROC baseline
              (combineSessions merges neither). Warnings: "list"
              without keys; showMembers with series "session";
              trialGroups "pool" while the selection groups trials;
              "combine" with a PSTH panel drawn as bars (drawn as
              lines); a heat map of trials (not merged: skipped); probe
              (a probe figure, "<figure>.probe.<field>"): layout
              (ProbeLayouts), overlap (ProbeOverlaps) and labels
              (ProbeTileLabels) known values, lanes, maxTiles and
              maxPerSite whole numbers >= 1, tileWidth and tileHeight in
              (0, 1], tileScale finite and > 0, shanks and channels
              whole numbers (channels >= 1; [] = all), depthRange [] or
              [lo hi] with lo < hi; with probe.enabled not also
              sessions.enabled and not a dataset observation (errors at
              probe.enabled). Warnings: perGroup on a probe figure
              (ignored), a probe map panel or a waveforms panel in the
              probe layout (a probe drawn inside each tile)
    Export   formats are png / eps / svg / pdf; Dpi, FigureSizeCm; the
              folder and file-name patterns use known tokens; a warning
              when the files of two enabled figures, or of two datasets,
              would get the same names (no {Plot}: every figure's {Kind}
              is "figure"; no {Name} / {OutputFolder});
              SessionsFolder and Data.Folder (folder patterns; a warning
              for {OutputFolder}), Data.FilenamePattern (a file pattern)
              and Data.MatVersion (-v7.3 or -v7)
    Report    Format html / pdf / both; EmbedFormat png / svg; Order
              figure / unit; FiguresPerPage a whole number 1-16;
              PageSize letter / a4; PageOrientation auto / portrait /
              landscape; Dpi; FileName; the folder pattern

  Options: CheckPaths (default true) also checks that folders exist.

  See also EphysAnalysisConfig, EphysAnalysisRunner.plan, figureFileName.
```

</details>
