`EphysAnalysisConfig` is a **value class** holding one analysis config: which datasets to read, how to align them, which quick-look plots to draw, and how to export and report them. It has no GUI dependency: [`EphysAnalysisApp`](API-EphysAnalysisApp) edits one, [`EphysAnalysisRunner`](API-EphysAnalysisRunner) runs one, and [`EphysAnalysisScript`](API-EphysAnalysisScript) writes scripts from one. It round-trips through JSON exactly, `Inf`, `NaN` and empty values included.

Source: [analysis/@EphysAnalysisConfig/EphysAnalysisConfig.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/EphysAnalysisConfig.m). The settings, field by field, are on [Analysis configs](Analysis-Configs); this page is the class reference.

## Value semantics

Like [`EphysPipelineConfig`](API-EphysPipelineConfig), a config is a value: every method that changes it returns the changed copy.

```matlab
cfg = EphysAnalysisConfig();
cfg.Source.Root = "D:\EPHYS";
cfg.Defaults.EventRef.line = "Stim";
cfg.Defaults.Selection.groupBy = "Depth";
cfg = cfg.addPlot("psth");                                   % a kind, with its defaults
cfg = cfg.addPlot(struct('kind', "evoked", 'source', "LFP")); % or a partial plot struct
cfg.save("am_quicklook.json");
cfg = EphysAnalysisConfig.load("am_quicklook.json");
```

## Sections

| Property | Contents | Defaults |
| --- | --- | --- |
| `Name`, `Description` | free text | `"Untitled"`, `""` |
| `Source` | `Mode` `"project"` (a pipeline project: `Root`, `OutputRoot`, `NamePattern`, `Recordings` — the Open Ephys recording mode, as the pipeline config's `Acquisition.OpenEphys.Recordings` — `Selection` `"all"` \| `"list"`, `Datasets`) or `"folders"` (`Folders`: the output folders themselves) | `defaults("Source")` |
| `Defaults` | `EventRef`, `Window` and `Selection`, used by every plot whose `ref` / `window` / `selection` is `"default"` | `defaults("Defaults")` |
| `Plots` | struct array, one entry per plot (`defaults("Plot")`): `id`, `kind`, `enabled`, `title`, `source`, `units` (with the `quality` and `response` filters), `channels`, `ref`, `window`, `selection`, `bins`, `measure`, `baseline`, `auroc`, `layout`, `withRaster`, `rasterSort`, `histStyle`, `fill`, `fillAlpha`, `normalize`, `stack`, `stackSpacing`, `maskAfterStop`, `param`, `seriesParam`, `value`, `order`, `metric`, `correlation`, `waveform`, `style`, `aesthetics` (rules remembered by the plot aesthetics editor) | `emptyPlots()` |
| `Export` | figure files: `Formats` (png / eps / svg / pdf), `Folder` and `FilenamePattern` with `{Token}` placeholders ([`figureFileName`](API-Analysis-Functions#figurefilename)), `Dpi`, `FigureSizeCm` | `defaults("Export")` |
| `Report` | one HTML and / or multi-page PDF report per run, or per dataset | `defaults("Report")` |
| `File`, `LoadWarnings` | transient: where the config was loaded from or saved to, and the unknown fields `load` dropped | |

`defaults(section)` also returns the building blocks: `"EventRef"`, `"EpochWindow"`, `"TrialSelection"`, `"UnitSelection"`, `"Style"`, `"Auroc"` (a plot's auROC baseline settings), `"Waveform"` (its unit waveform boxes) and `"Plot"`.

The constants name the allowed values: `Kinds` (`psth`, `raster`, `evoked`, `rate`, `tuning`, `heatmap`, `probemap`, `corrmap`), `SpikeSources` (`units`, `detected`), `SignalSources` (`LFP`, `MUA`, `SPIKE`, `AUX`), `Sections`, and `Schema` / `Version` (`"ephys-analysis-config"`, 1). `EphysAnalysisConfig.plotKinds()` is a table of what each kind accepts: its sources, layouts (the first is the default), window modes (`"fixed"`, and `"between"` for rate, tuning and corrmap) and whether it is aligned to events (probemap is not).

## Normalization

Assigning a section coerces every value to the type and shape of its default (`normalizeSection`, `normalizePlot`, `coerceStruct`), so what JSON gives back comes out right: a one-element list as a scalar, `"Inf"` as text, a heterogeneous `Plots` array as a cell. Fields listed in `ListFields` stay string lists even with one element. Unknown fields are dropped and listed in `LoadWarnings` after `load`. A plot without an `id` gets `<kind>_<n>`; ids must be unique.

## Plots

| Call | Does |
| --- | --- |
| `[cfg, id] = cfg.addPlot(p)` | appends a plot: a kind (`"psth"`) or a partial plot struct |
| `cfg = cfg.removePlot(id)` | drops a plot (`EphysAnalysisConfig:NoPlot` when there is none) |
| `cfg.plotIds()`, `cfg.enabledPlots()`, `cfg.plotIndex(id)` | ids in order, the enabled ones, an index (0 = none) |
| `spec = cfg.plotFor(id)` | the plot with every `"default"` resolved from `Defaults`: what the runner draws |

## Validation and JSON

`issues = cfg.validate()` returns a table (`Section`, `Field`, `Severity`, `Message`); `"error"` means the run cannot start. It checks the source (folders exist unless `CheckPaths=false`, the name pattern parses), the defaults, every plot against its kind (source, layout, window mode, baseline, the kind's own options) and the export and report settings, including the tokens their patterns use. [Analysis configs](Analysis-Configs) lists the checks.

`save` writes pretty JSON atomically (`toJson` returns the same text), `load` reads it back and refuses another schema or a newer version, `fromStruct` builds a config from a decoded struct, and `isequalConfig` compares two configs value by value (`NaN == NaN`).

## Error identifiers

| Identifier | Raised when |
| --- | --- |
| `EphysAnalysisConfig:BadSchema` | `load` / `fromStruct` on a file of another schema or a newer version |
| `EphysAnalysisConfig:BadSection` | an unknown section name |
| `EphysAnalysisConfig:BadValue` | a value that cannot be coerced to its default's type |
| `EphysAnalysisConfig:DuplicatePlotId` | two plots with the same `id` |
| `EphysAnalysisConfig:NoPlot` | `removePlot` / `plotFor` with an id no plot has |

Tested by [`test_EphysAnalysisConfig.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/test_EphysAnalysisConfig.m); see [Testing](Testing).

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [analysis/@EphysAnalysisConfig/EphysAnalysisConfig.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/EphysAnalysisConfig.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Name` | `(1,1) string` = `"Untitled"` |  |  |
| `Description` | `(1,1) string` = `""` |  |  |
| `Source` | `struct` = `EphysAnalysisConfig.defaults("Source")` |  |  |
| `Defaults` | `struct` = `EphysAnalysisConfig.defaults("Defaults")` |  |  |
| `Plots` | = `EphysAnalysisConfig.emptyPlots()` |  | struct array; set.Plots also takes a cell (jsondecode) |
| `Export` | `struct` = `EphysAnalysisConfig.defaults("Export")` |  |  |
| `Report` | `struct` = `EphysAnalysisConfig.defaults("Report")` |  |  |
| `File` | `(1,1) string` = `""` | Transient | where it was loaded from / saved to |
| `LoadWarnings` | `(1,:) string` = `string.empty(1,0)` | Transient |  |
| `Schema` | = `"ephys-analysis-config"` | Constant |  |
| `Version` | = `1` | Constant |  |
| `Sections` | = `["Source" "Defaults" "Export" "Report"]` | Constant |  |
| `Kinds` | = `["psth" "raster" "evoked" "rate" "tuning" "heatmap" "probemap" "corrmap"]` | Constant |  |
| `SpikeSources` | = `["units" "detected"]` | Constant |  |
| `SignalSources` | = `["LFP" "MUA" "SPIKE" "AUX"]` | Constant |  |
| `WaveformLocations` | = `["northeast" "north" "northwest" "west" "southwest" "south" "southeast" "east"]` | Constant | Where in a unit's tile its waveform box sits (a plot's waveform.location). |
| `ListFields` | = `["response" "pairingFlags" "groupBy" "classes" "groups" "Formats" "Datasets" "Folders"]` | Constant | String fields that are lists even when their default has one element. |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = EphysAnalysisConfig(s)`](#ephysanalysisconfigephysanalysisconfig) | A set of quick-look figures, described in one value. |

#### Public methods

| Method | Description |
| --- | --- |
| [`[obj, id] = addPlot(obj, p, opts)`](#ephysanalysisconfigaddplot) | Append a plot: a kind ("psth") or a (partial) plot struct. |
| [`ids = enabledPlots(obj)`](#ephysanalysisconfigenabledplots) | Ids of the enabled plots, in order. |
| [`tf = isequalConfig(obj, other)`](#ephysanalysisconfigisequalconfig) | True when two configs hold the same values (NaN == NaN). |
| [`spec = plotFor(obj, id)`](#ephysanalysisconfigplotfor) | A plot with every "default" resolved: what the runner draws. |
| [`ids = plotIds(obj)`](#ephysanalysisconfigplotids) | Ids of every plot, in order (a string row). |
| [`k = plotIndex(obj, id)`](#ephysanalysisconfigplotindex) | Index of the plot with this id in Plots (0 = none). |
| [`obj = removePlot(obj, id)`](#ephysanalysisconfigremoveplot) | Drop the plot with this id (error when there is none). |
| [`obj = save(obj, file)`](#ephysanalysisconfigsave) | Write the config as pretty JSON (atomic; Inf/NaN as strings). |
| [`txt = toJson(obj, opts)`](#ephysanalysisconfigtojson) | The JSON text save() writes (Inf / NaN as "Inf" / "NaN"). |
| [`s = toStruct(obj)`](#ephysanalysisconfigtostruct) | Plain struct (schema, version, name, description, sections, Plots). |
| [`issues = validate(obj, opts)`](#ephysanalysisconfigvalidate) | Check an analysis config for problems before it runs. |

#### Static methods

| Method | Description |
| --- | --- |
| [`s = defaults(section)`](#ephysanalysisconfigdefaults) | Default settings of one analysis-config section (schema v1). |
| [`p = emptyPlots()`](#ephysanalysisconfigemptyplots) | A 1x0 struct array with the plot fields. |
| [`obj = fromStruct(s)`](#ephysanalysisconfigfromstruct) | Build a config from a struct (e.g. decoded JSON). |
| [`obj = load(file)`](#ephysanalysisconfigload) | Read a config JSON; errors on a wrong schema or version. |
| [`[p, unknown] = normalizePlot(in, path)`](#ephysanalysisconfignormalizeplot) | Coerce one plot entry to defaults("Plot"). |
| [`[P, unknown] = normalizePlots(v)`](#ephysanalysisconfignormalizeplots) | Plots from a struct array, a cell array (jsondecode) or []. |
| [`[s, unknown] = normalizeSection(section, in)`](#ephysanalysisconfignormalizesection) | Coerce a section struct to the type/shape of its defaults. |
| [`T = plotKinds()`](#ephysanalysisconfigplotkinds) | The plot kinds: sources, layouts and window modes each accepts. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `[out, unknown] = coerceStruct(def, in, path)` | Hidden, Static | Coerce struct IN to the fields, classes and shapes of DEF. |
| `id = freeId(kind, used)` | Hidden, Static | "&lt;kind&gt;_&lt;n&gt;" with the smallest n not in USED. |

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
  every plot unless a plot overrides them), which plots to draw and
  how to export them and report on them. It has no GUI dependency:
  EphysAnalysisApp edits one, EphysAnalysisRunner runs one, and
  EphysAnalysisScript writes scripts from one. It round-trips through
  JSON exactly (Inf / NaN / empty values included).

  Sections (see defaults(section))
    Source    Mode "project" (a pipeline project: Root, OutputRoot,
              NamePattern, Selection "all"|"list", Datasets keys) or
              "folders" (Folders: the output folders themselves)
    Defaults  EventRef, Window (EpochWindow) and Selection
              (TrialSelection) used by every plot whose ref / window /
              selection is "default"
    Plots     struct array, one entry per plot (defaults("Plot")): id,
              kind (see Kinds / plotKinds), enabled, source, units,
              channels, ref, window, selection, bins, baseline, layout,
              withRaster, rasterSort, histStyle, fill, fillAlpha, normalize, stack,
              stackSpacing, maskAfterStop, param, seriesParam, value,
              order, metric, correlation, measure, auroc, waveform,
              aesthetics, style
    Export    figure files: Formats (png / eps / svg / pdf), Folder and
              FilenamePattern with tokens, Dpi, FigureSizeCm
    Report    one HTML and / or multi-page PDF report per run (or per
              dataset)

  Usage
    cfg = EphysAnalysisConfig();
    cfg.Source.Root = "D:\EPHYS";
    cfg.Defaults.EventRef.line = "Stim";
    cfg.Defaults.Selection.groupBy = "Depth";
    cfg = cfg.addPlot("psth");
    cfg = cfg.addPlot(struct('kind', "evoked", 'source', "LFP"));
    cfg.save("am_quicklook.json");
    r = EphysAnalysisRunner(EphysAnalysisConfig.load("am_quicklook.json"));
    r.run();

  Values are coerced to the type and shape of the default whenever a
  section is assigned, so what JSON gives back (a one-element list as a
  scalar, "Inf" as text, a heterogeneous Plots array as a cell) comes
  out right. Unknown fields are dropped (LoadWarnings lists them after
  load). Plot ids must be unique (EphysAnalysisConfig:DuplicatePlotId);
  a plot without an id gets "<kind>_<n>".

  See also EphysAnalysisRunner, EphysAnalysisScript, EphysAnalysisApp,
  EphysAnalysisConfig.defaults, EphysAnalysisConfig.validate.

Constructor:
  Defaults, or from a struct (see fromStruct).
```

</details>

##### EphysAnalysisConfig.addPlot

```matlab
[obj, id] = addPlot(obj, p, opts)
```

Append a plot: a kind ("psth") or a (partial) plot struct.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `p` |  | `"psth"` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Id` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  [CFG, ID] = cfg.addPlot("rate", Id="rate_platform") returns the
  new config and the plot's id (assigned when not given).
```

</details>

##### EphysAnalysisConfig.defaults

```matlab
s = defaults(section)
```

Default settings of one analysis-config section (schema v1).

Source: [analysis/@EphysAnalysisConfig/defaults.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/defaults.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `section` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  S = EphysAnalysisConfig.defaults(SECTION) is the single source of truth
  for field names, types and shapes: normalizeSection coerces every
  assigned value to match them, and eventRef / epochWindow /
  trialSelection / selectUnits / renderPlot fill what a caller leaves out
  from here.

  Config sections   Source, Defaults, Export, Report, Plot (one entry of
                    Plots)
  Building blocks   EventRef, EpochWindow, TrialSelection, UnitSelection,
                    Style, Auroc, Waveform

  See also EphysAnalysisConfig, EphysAnalysisConfig.normalizeSection.
```

</details>

##### EphysAnalysisConfig.emptyPlots

```matlab
p = emptyPlots()
```

A 1x0 struct array with the plot fields.

##### EphysAnalysisConfig.enabledPlots

```matlab
ids = enabledPlots(obj)
```

Ids of the enabled plots, in order.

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
  and listed in LoadWarnings.
```

</details>

##### EphysAnalysisConfig.isequalConfig

```matlab
tf = isequalConfig(obj, other)
```

True when two configs hold the same values (NaN == NaN).

##### EphysAnalysisConfig.load

```matlab
obj = load(file)
```

Read a config JSON; errors on a wrong schema or version.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |

##### EphysAnalysisConfig.normalizePlot

```matlab
[p, unknown] = normalizePlot(in, path)
```

Coerce one plot entry to defaults("Plot").

Source: [analysis/@EphysAnalysisConfig/normalizePlot.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/normalizePlot.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `in` |  | `struct()` |  |
| `path` | `(1,1) string` | `"Plot"` |  |

<details><summary>Help text</summary>

```text
  [P, UNKNOWN] = EphysAnalysisConfig.normalizePlot(IN) fills the fields IN
  leaves out, coerces the rest (see normalizeSection) and drops unknown
  fields (their paths in UNKNOWN). ref, window and selection are either
  the string "default" -- use the config's Defaults.EventRef /
  Defaults.Window / Defaults.Selection (see plotFor) -- or a struct,
  normalized as an EventRef / EpochWindow / TrialSelection. An empty value
  means "default". aesthetics is a list of rules (role, group, property,
  value), normalized by PlotAesthetics.normalizeRules.

  See also EphysAnalysisConfig.defaults, EphysAnalysisConfig.plotFor.
```

</details>

##### EphysAnalysisConfig.normalizePlots

```matlab
[P, unknown] = normalizePlots(v)
```

Plots from a struct array, a cell array (jsondecode) or [].

<details><summary>Help text</summary>

```text
  Every entry is normalized (normalizePlot); entries without an id
  get "<kind>_<n>"; duplicate ids raise
  EphysAnalysisConfig:DuplicatePlotId.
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
  - an EpochWindow's stop is [] or an EventRef (normalized in turn)
  - SECTION "Plot" is normalizePlot: ref / window / selection are
    "default" or a normalized EventRef / EpochWindow / TrialSelection

  See also EphysAnalysisConfig.defaults, EphysAnalysisConfig.normalizePlot.
```

</details>

##### EphysAnalysisConfig.plotFor

```matlab
spec = plotFor(obj, id)
```

A plot with every "default" resolved: what the runner draws.

<details><summary>Help text</summary>

```text
  SPEC = cfg.plotFor(ID) (ID a plot id or an index) is the plot
  entry with ref / window / selection taken from Defaults when they
  are "default", units.source set to the plot's source (spike
  kinds), and layout set to the kind's default when "".
```

</details>

##### EphysAnalysisConfig.plotIds

```matlab
ids = plotIds(obj)
```

Ids of every plot, in order (a string row).

##### EphysAnalysisConfig.plotIndex

```matlab
k = plotIndex(obj, id)
```

Index of the plot with this id in Plots (0 = none).

##### EphysAnalysisConfig.plotKinds

```matlab
T = plotKinds()
```

The plot kinds: sources, layouts and window modes each accepts.

Source: [analysis/@EphysAnalysisConfig/plotKinds.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisConfig/plotKinds.m)

<details><summary>Help text</summary>

```text
  T = EphysAnalysisConfig.plotKinds() has one row per kind (in the order
  of EphysAnalysisConfig.Kinds):
    Kind           "psth" | "raster" | "evoked" | "rate" | "tuning" |
                   "heatmap" | "probemap" | "corrmap"
    Label          name shown in the app
    Sources        sources it reads: "units" / "detected" (spike times)
                   and / or "LFP" / "MUA" / "SPIKE" / "AUX" (signals)
    Layouts        layouts it draws; the first is the default
    DefaultLayout  Layouts(1)
    WindowModes    "fixed", or "fixed" and "between"
    Aligned        false for probemap (no events, no trials)
    Description    one line

  See also EphysAnalysisConfig, renderPlot.
```

</details>

##### EphysAnalysisConfig.removePlot

```matlab
obj = removePlot(obj, id)
```

Drop the plot with this id (error when there is none).

##### EphysAnalysisConfig.save

```matlab
obj = save(obj, file)
```

Write the config as pretty JSON (atomic; Inf/NaN as strings).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |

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

Plain struct (schema, version, name, description, sections, Plots).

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
    Plots     at least one enabled; ids stay distinct as file names
              ({Plot} replaces characters outside A-Z a-z 0-9 _ - . by
              "_", and Windows ignores case); kind is one of Kinds; source fits the
              kind (units / detected for spike kinds, LFP / MUA / SPIKE /
              AUX for signal kinds); layout fits the kind; "between"
              windows only for rate / tuning / corrmap, and with a stop
              event; tuning names its parameter; groupBy <= 2; BinSec > 0;
              pre <= post; baseline mode fits the kind and its window is
              [b0 b1] with b0 < b1; psth histStyle, normalize,
              fillAlpha (0-1 or NaN) and stackSpacing (> 0); probemap value;
              heatmap order ("modulation" with an auROC baseline);
              corrmap metric and correlation; a baseline Mode "auroc"
              (psth and heatmap of spikes) and its auroc settings
              (method, windows, whole-bin window and step, modulation
              window, cutoff, threshold, test, nResamples, correction,
              alpha, modulatedOnly with a cutoff, the toolbox); an
              enabled units.response test (test, param, windows,
              direction, correction, alpha, test "auroc"'s settings, and
              the Statistics and Machine Learning Toolbox it needs);
              a waveform mode other than off: its location, scale (0-3)
              and maxSpikes, and a warning when the plot draws no unit
              tiles (a raster, a PSTH or tuning grid of spikes); style
              values
    Export    formats are png / eps / svg / pdf; Dpi, FigureSizeCm; the
              folder and file-name patterns use known tokens; a warning
              when the files of two enabled plots, or of two datasets,
              would get the same names (no {Plot} -- or {Kind} for plots
              of different kinds -- no {Name} / {OutputFolder})
    Report    Format html / pdf / both; EmbedFormat png / svg; Dpi;
              FileName; the folder pattern

  Options: CheckPaths (default true) also checks that folders exist.

  See also EphysAnalysisConfig, EphysAnalysisRunner.plan, figureFileName.
```

</details>
