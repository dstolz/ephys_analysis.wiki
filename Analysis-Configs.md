An analysis config describes a set of quick-look figures: which datasets to read, how to align them, which plots to draw, and how to export and report them. It is a MATLAB value object (`EphysAnalysisConfig`) saved as JSON with the schema `ephys-analysis-config`, version 1. The [analysis app](Analysis-App) edits one, `EphysAnalysisRunner` runs one and `EphysAnalysisScript` writes scripts from one ([Analysis scripting](Analysis-Scripting)).

It is separate from the [pipeline config](Pipeline-Configs): the analysis never changes what the pipeline wrote, and the pipeline never reads an analysis config.

## Creating, loading, saving

```matlab
cfg = EphysAnalysisConfig();                                     % defaults: no plots yet
cfg.Name = "AM quick look";
cfg.Source.Root = "D:\EPHYS";
cfg.Defaults.EventRef.line = "Stim";
cfg.Defaults.Selection.groupBy = "Depth";
cfg = cfg.addPlot("psth");                                       % id "psth_1"
cfg = cfg.addPlot(struct('kind', "evoked", 'source', "LFP"), Id="lfp_stim");
issues = cfg.validate();                                         % table: Section, Field, Severity, Message
cfg = cfg.save("D:\EPHYS\am_quicklook.json");                    % sets cfg.File
cfg = EphysAnalysisConfig.load("D:\EPHYS\am_quicklook.json");
```

It is a **value** class, like the pipeline config: every assignment returns a new object, so keep the result (`cfg = cfg.addPlot(...)`, `cfg = cfg.save(...)`).

Assigning a section normalizes it. Every value is coerced to the class and shape of its default, missing fields are filled in and unknown fields are dropped, so a section read back from JSON is always a full, typed struct: a one-element list is a list again, `"Inf"` is `Inf`, `[]` is an empty list or number. Text where a number belongs raises `EphysAnalysisConfig:BadValue`. `EphysAnalysisConfig.defaults(section)` is the single source of truth for the field names, types and shapes; `EphysAnalysisConfig.plotKinds()` lists the plot kinds.

| Member | Meaning |
| --- | --- |
| `Name`, `Description` | text; the name defaults to `"Untitled"` and fills `{Name}` in the report title |
| `Source`, `Defaults`, `Export`, `Report` | the sections below (structs, normalized on assignment) |
| `Plots` | struct array, one entry per plot. A cell array (what `jsondecode` gives when plots differ) is accepted too |
| `File`, `LoadWarnings` | transient: where it was loaded from or saved to; the unknown fields `load` dropped |
| `addPlot(kindOrStruct, Id=)`, `removePlot(id)`, `plotIndex(id)`, `plotIds()`, `enabledPlots()` | the plot list. Ids must be unique (`EphysAnalysisConfig:DuplicatePlotId`); a plot without one gets `<kind>_<n>` |
| `plotFor(id)` | a plot with every `"default"` resolved from `Defaults`, `units.source` set to the plot's source and an empty layout replaced by the kind's default: what the runner draws |
| `validate(CheckPaths=true)` | the issues table ([Validation](#validation)) |
| `toStruct()`, `toJson()`, `fromStruct(s)`, `isequalConfig(other)` | plain-struct and JSON forms; compare two configs |

## On disk

Pretty-printed JSON. `save` writes every field of every section and plot; a file written by hand may leave fields out, and they take their defaults when it is loaded. `Inf` and `NaN` are written as the strings `"Inf"` / `"NaN"` and read back as numbers. A file with another schema or version raises `EphysAnalysisConfig:BadSchema`; unknown fields are dropped on load, listed in `cfg.LoadWarnings` and reported with the warning `EphysAnalysisConfig:LoadWarnings`.

A saved config with one plot, some fields left out (`"..."`):

```json
{
  "schema": "ephys-analysis-config",
  "version": 1,
  "name": "AM quick look",
  "description": "",
  "Source": {
    "Mode": "project", "Root": "D:\\EPHYS", "OutputRoot": "",
    "NamePattern": "{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}", "Recordings": "concatenate",
    "Selection": "all", "Datasets": [], "Folders": []
  },
  "Defaults": {
    "EventRef": { "line": "Stim", "edge": "onset", "which": "first", "n": 1, "scope": "auto",
                  "minDurationSec": 0, "maxDurationSec": "Inf", "timeRange": ["-Inf", "Inf"], "offsetSec": 0 },
    "Window": { "mode": "fixed", "pre": -0.2, "post": 0.8, "stop": [] },
    "Selection": { "filter": "", "response": [], "pairingFlags": "ok", "trials": [],
                   "groupBy": "Depth", "groupOrder": "ascending", "maxGroups": 12 }
  },
  "Plots": {
    "id": "psth_stim", "kind": "psth", "enabled": true, "title": "", "source": "units",
    "units": { "classes": ["su", "mua"], "groups": [], "ids": [], "channels": [], "shanks": [], "maxUnits": "Inf" },
    "channels": [], "ref": "default", "window": "default", "selection": "default",
    "bins": { "BinSec": 0.01, "SmoothSec": 0.01 },
    "baseline": { "Mode": "none", "Window": [-0.2, 0] },
    "layout": "", "withRaster": true, "histStyle": "bar", "maskAfterStop": false,
    "param": "", "seriesParam": "", "value": "rate", "order": "depth",
    "metric": "mean", "correlation": "pearson",
    "style": { "LineWidth": 1.2, "ShowSEM": true, "MaxTiles": 16, "StackSpacing": "NaN", "...": "..." }
  },
  "Export": {
    "Enabled": true, "Formats": ["png", "svg"], "Folder": "{OutputFolder}\\analysis",
    "FilenamePattern": "{Name}_{Plot}", "Dpi": 150, "FigureSizeCm": [18, 12], "Overwrite": true
  },
  "Report": {
    "Enabled": true, "Format": "html", "Title": "{Name} quick look", "Folder": "{OutputRoot}\\analysis",
    "FileName": "analysis_report", "PerDataset": false, "EmbedFormat": "png", "Dpi": 110,
    "IncludeSummary": true, "IncludeParameters": true, "IncludeConfig": true
  }
}
```

Two things the JSON encoder does that a hand-written file need not copy:

- A one-element list is written as a scalar (`"pairingFlags": "ok"`, `"groupBy": "Depth"`), and a config with a single plot writes `Plots` as one object instead of an array of one. Both read back correctly. The list fields are `response`, `pairingFlags`, `groupBy`, `classes`, `groups`, `Formats`, `Datasets` and `Folders`.
- `ref`, `window` and `selection` of a plot are either the string `"default"` or a full object of their own (an empty value also means `"default"`).

## Top level

| Field | Type | Meaning |
| --- | --- | --- |
| `schema`, `version` | text, number | `"ephys-analysis-config"`, `1` |
| `name`, `description` | text | the config's name and a free-text description |
| `Source` | object | where the datasets are |
| `Defaults` | object | the event reference, epoch window and trial selection shared by the plots |
| `Plots` | array of objects | the plots, in run and report order |
| `Export` | object | figure files |
| `Report` | object | the HTML / PDF report |

## Source

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `Mode` | text | `"project"` | `"project"`: a pipeline project root; `"folders"`: the listed output folders |
| `Root` | text | `""` | project root: the folder the preprocessing app scans (project mode) |
| `OutputRoot` | text | `""` | the project's output root; `""` = outputs next to each recording |
| `NamePattern` | text | `"{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}"` | dataset-name tokens, as in the pipeline config (`EphysDataset.DefaultNamePattern`) |
| `Recordings` | text | `"concatenate"` | what an Open Ephys session with several recordings is: `"concatenate"`, `"separate"` (the datasets are the part folders) or `"single"`, as in the pipeline config's `Acquisition.OpenEphys.Recordings` |
| `Selection` | text | `"all"` | project mode: `"all"` datasets under the root, or the `"list"` in `Datasets` |
| `Datasets` | text list | `[]` | root-relative [dataset keys](Home#key-terms) for `"list"`. Keys not found are warned about (`EphysAnalysisRunner:UnknownDataset`) and skipped |
| `Folders` | text list | `[]` | the datasets' output folders (folders mode) |

Project mode builds an `EphysProject` that only lists the recording folders: no header is read and nothing is written. Each dataset's files are then found under its output folder and recording folder by `DatasetOutputs` ([Loading outputs](Loading-Outputs)). Use the same `Root`, `OutputRoot`, `NamePattern` and `Recordings` as the pipeline config that produced the outputs. Folders mode suits a machine that holds only processed files: each folder must hold one dataset's `<Name>_*` files.

## Defaults

| Field | Type | Meaning |
| --- | --- | --- |
| `EventRef` | [event reference](#event-references) | what each epoch is aligned to |
| `Window` | [epoch window](#epoch-windows) | the span of each epoch |
| `Selection` | [trial selection](#trial-selection) | which trials, in which groups |

Every plot whose `ref`, `window` or `selection` is `"default"` uses these. The app's [Alignment tab](Analysis-App#alignment-tab) edits them.

## Event references

An event reference says which event of which digital line each epoch is aligned to (`EphysAnalysisConfig.defaults("EventRef")`; `eventRef(...)` builds and checks one in a script).

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `line` | text | `"Stim"` | the digital line. `"Trial"` is the paired trial line: each trial's own `[TrialOnset TrialOffset]` |
| `edge` | text | `"onset"` | `"onset"` or `"offset"` of each interval |
| `which` | text | `"first"` | `"first"`, `"last"`, `"all"` or `"nth"` interval: per trial in trial scope, over the recording otherwise |
| `n` | number | `1` | the interval `"nth"` takes (a whole number ≥ 1) |
| `scope` | text | `"auto"` | `"trial"`: the line's intervals that overlap each selected trial (the trial's `TrialEvents`); `"recording"`: every interval of the line; `"auto"`: trial scope when the dataset has paired trials |
| `minDurationSec`, `maxDurationSec` | number | `0`, `Inf` | keep intervals whose length is in this range |
| `timeRange` | `[a b]` | `[-Inf Inf]` | keep events in this range, in s from the trial onset (trial scope) or the recording start |
| `offsetSec` | number | `0` | added to every event time |

Event times are seconds on the recording's clock, with line polarity (the pipeline's `Signals.InvertedLines`) already applied. In recording scope each event is assigned the trial that contains it, if any; with a restrictive trial selection, events outside the kept trials are dropped.

Examples:

| To align to | Set |
| --- | --- |
| the first stimulus of each trial | `line "Stim"`, `edge "onset"`, `which "first"` |
| every stimulus in the recording, with or without trials | `line "Stim"`, `which "all"`, `scope "recording"` |
| the trial start | `line "Trial"` |
| the end of the response window | `line "RespWindow"`, `edge "offset"` |
| 50 ms before each platform entry | `line "Platform"`, `offsetSec -0.05` |
| only long platform visits | `line "Platform"`, `minDurationSec 1` |

## Epoch windows

An epoch window says how much time around each event is used (`defaults("EpochWindow")`; `epochWindow(...)` in a script).

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `mode` | text | `"fixed"` | `"fixed"`: `[t0 + pre, t0 + post]`; `"between"`: `[t0 + pre, t1 + post]`, where `t1` is the stop event |
| `pre`, `post` | number | `-0.2`, `0.8` | seconds. A fixed window needs `pre <= post` |
| `stop` | `[]` or an event reference | `[]` | the event that ends each epoch. Required for `"between"`. In `"fixed"` mode it still sets `t1`, so PSTHs and rasters mark it and a PSTH can mask the bins after it (`maskAfterStop`) |

Each epoch's stop event is the first (or `stop.which`) stop event at or after `t0`, in the same trial when the epoch has one. Epochs without a stop event, and epochs whose window leaves the recording, are dropped; the app's Alignment tab counts both. Use `"between"` for a variable-length period, for example `Platform` onset to `Platform` offset:

```json
"window": { "mode": "between", "pre": 0, "post": 0,
            "stop": { "line": "Platform", "edge": "offset", "which": "first", "scope": "trial" } }
```

Only `rate`, `tuning` and `corrmap` plots accept a `"between"` window.

## Trial selection

A trial selection says which trials take part and how they are grouped (`defaults("TrialSelection")`; `trialSelection(...)` in a script). It acts on the paired trials in `<Name>_behavior.mat` ([Behavior and trial pairing](Behavior-and-Trial-Pairing)).

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `filter` | text | `""` | an expression over the trials table (below) |
| `response` | text list | `[]` | keep trials that are **any** of these response words |
| `pairingFlags` | text list | `"ok"` | keep trials whose `PairingFlag` is one of `ok`, `partial`, `cut`, `unpaired`. `[]` keeps every flag, including unpaired trials, which have no events |
| `trials` | number list | `[]` | explicit rows of the trials table (`[]` = all) |
| `groupBy` | text list | `[]` | 0, 1 or 2 trial parameters; one group per value, or per pair of values |
| `groupOrder` | text | `"ascending"` | `"ascending"`, `"descending"` or `"appearance"` |
| `maxGroups` | number | `12` | more groups than this is an error (`selectTrials:TooManyGroups`) |

**Response words** are bits of the trials' `RespCode` (or `ResponseCode`): `Hit` 1, `Miss` 2, `CR` 4, `FA` 8, `Reward` 32, `Punish` 64, `NoResponse` 128, `Response` 256. A trial "is" a word when `bitand(RespCode, bit) > 0`.

**Filters** are compiled from an allow-list and never passed to `eval`:

- column names of the trials table are used as they are, e.g. `Depth > 0 & RespLatency < 500`; text columns compare with `==`, e.g. `TrialType == "catch"`;
- the response words stand for their bit test (a column of the same name wins), so `Hit | Miss` works;
- `!` means `~`, `!=` means `~=`, a single `=` means `==`, and `&&` / `||` act row-wise like `&` / `|`;
- the functions `abs round floor ceil fix mod rem min max isnan isfinite ismissing ismember any all strcmp strcmpi contains startsWith endsWith lower upper string double bitand` and the constants `true false pi NaN Inf` are allowed;
- anything else (other names, field access, `;`, `@`) is rejected with `trialSelection:BadFilter`. A column whose name is not a valid MATLAB identifier can only be grouped by, not filtered on.

A filter is checked for syntax when the config is validated (a warning) and against each dataset's trial columns when it runs.

**Groups** are labelled like `Depth = 0.5` (or `Depth = 0.5, TrialType = 1` for two parameters). A numeric parameter with more than two values is coloured through `parula`, otherwise the `lines` colours; one ungrouped set is dark grey. Without paired trials there is one group, `all`, and a filter, response, trial list or `groupBy` makes the plot skip with *no paired trials*.

## Plots

`Plots` is a list of plot entries (`defaults("Plot")`). Every field exists on every entry; a kind ignores the fields it does not use.

| Field | Type | Default | Used by | Meaning |
| --- | --- | --- | --- | --- |
| `id` | text | `<kind>_<n>` | all | unique; names the exported files (`{Plot}`) |
| `kind` | text | `"psth"` | all | one of the [kinds](#plot-kinds) |
| `enabled` | logical | `true` | all | a disabled plot is kept but not run |
| `title` | text | `""` | all | `""` = automatic: `<Label>: <line> <edge> (<n> epochs)` |
| `source` | text | `"units"` | all | `"units"` (sorted units), `"detected"` (threshold detections, one "unit" per channel) or `"LFP"`, `"MUA"`, `"SPIKE"`, `"AUX"`; must fit the kind |
| `units` | [unit selection](#unit-selection) | | spike sources | which units |
| `channels` | number list | `[]` | signal sources | the extract's columns drawn (`[]` = all) |
| `ref` | `"default"` or event reference | `"default"` | aligned kinds | what each epoch is aligned to |
| `window` | `"default"` or epoch window | `"default"` | aligned kinds | the span of each epoch |
| `selection` | `"default"` or trial selection | `"default"` | aligned kinds | which trials, in which groups |
| `bins.BinSec` | number | `0.01` | psth, raster, spike heatmap, corrmap `"peak"` | bin width, s |
| `bins.SmoothSec` | number | `0.01` | as `BinSec` | Gaussian SD, s, applied to each epoch before averaging (0 = none) |
| `baseline.Mode` | text | `"none"` | all but raster, probemap | see the kinds table |
| `baseline.Window` | `[b0 b1]` | `[-0.2 0]` | as `Mode` | s from the event; `b0 < b1` when a mode is set |
| `layout` | text | `""` | all | `""` = the kind's default layout |
| `withRaster` | logical | `true` | psth | a raster above each unit's PSTH |
| `histStyle` | text | `"bar"` | psth | `"bar"` (one bar per bin, half-transparent when groups overlap) or `"line"` (a trace through the bin centres) |
| `maskAfterStop` | logical | `false` | psth, raster, spike heatmap | drop each epoch's bins from its stop event on |
| `param` | text | `""` | tuning | the trial parameter on the x axis (required) |
| `seriesParam` | text | `""` | tuning | one curve per value of this parameter (`""` = one curve) |
| `value` | text | `"rate"` | probemap | `"rate"` (summed Hz), `"nSpikes"` or `"nUnits"` per site |
| `order` | text | `"depth"` | heatmap, corrmap | heatmap rows: `"depth"`, `"channel"`, `"peak"`; corrmap rows and columns: `"depth"`, `"channel"` |
| `metric` | text | `"mean"` | corrmap | each epoch's `"mean"` rate over its window, or its `"peak"` binned rate (`bins`) |
| `correlation` | text | `"pearson"` | corrmap | `"pearson"` or `"spearman"` |
| `style` | [style](#style) | | all | appearance |

### Plot kinds

From `EphysAnalysisConfig.plotKinds()`; the first layout is the default. The [analysis app page](Analysis-App#plot-kinds) shows an example of each and explains the options.

| Kind | Label | Sources | Layouts | Windows | Baseline modes | Draws |
| --- | --- | --- | --- | --- | --- | --- |
| `psth` | PSTH | units, detected | grid, overlay | fixed | none, subtract, zscore, percent | peri-event firing rate per unit (with a raster), groups overlaid |
| `raster` | Raster | units, detected | grid | fixed | none | spike rasters per unit, epochs sorted by group |
| `evoked` | Evoked potential | LFP, MUA, SPIKE, AUX | stack, butterfly, grid | fixed | none, subtract | event-locked average of the channels |
| `rate` | Firing rate | units, detected | bar, box, points | fixed, between | none, subtract, ratio, zscore | mean rate per unit and group in each epoch window |
| `tuning` | Tuning curve | units, detected | grid, overlay | fixed, between | none, subtract, ratio, zscore | rate against a trial parameter, one curve per series |
| `heatmap` | Heatmap | all six | groups | fixed | spikes: as psth; signals: none, subtract | units or channels by time, one tile per group |
| `probemap` | Probe map | units, detected | shanks | none (not aligned) | none | a per-channel value on the probe sites |
| `corrmap` | Unit correlation | units, detected | groups | fixed, between | none, subtract | pairwise correlation of the units' per-epoch mean or peak rates, one matrix per group |

What the baseline modes do:

| Kind | `subtract` | `zscore` | `percent` / `ratio` |
| --- | --- | --- | --- |
| psth, spike heatmap | rate − baseline rate | (rate − mean) / SD over the group's epochs | `percent`: 100 (rate − mean) / mean |
| rate, tuning | the epoch's rate − its own baseline rate | (rate − the unit's mean baseline) / SD of its baseline over all epochs | `ratio`: rate / the unit's mean baseline rate |
| evoked, signal heatmap | each epoch's mean over the baseline window, per channel | | |
| corrmap | each epoch's response − its own baseline rate | | |

The spike baselines are counted directly from the spikes in `[t0 + b0, t0 + b1)`, so the baseline window may lie outside the plotted window. A signal baseline must hold samples of the plotted window.

### Unit selection

A plot's `units` (`defaults("UnitSelection")`, without `source`, which is the plot's own `source`):

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `classes` | text list | `["su" "mua"]` | sorted-unit classes kept (`su`, `mua`, `uns`, `noise`; `[]` = all) |
| `groups` | text list | `[]` | phy groups kept (`[]` = all) |
| `ids` | number list | `[]` | unit ids (sorted units) or channels (detections) kept |
| `channels` | number list | `[]` | 1-based recording channels kept |
| `shanks` | number list | `[]` | shanks kept, as the probe map's `kcoords` values for both sorted units and detections (a sorted unit on a mapped channel takes its channel's shank; single-shank maps usually use 0) |
| `maxUnits` | number | `Inf` | at most this many units, in order (≥ 1) |

Sorted units come from the spikes file's `units` when it has them, else from the sorting folder. Classes and groups apply to sorted units only.

### Style

A plot's `style` (`defaults("Style")`):

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `LineWidth` | number | `1.2` | traces |
| `ShowSEM` | logical | `true` | SEM bands and error bars |
| `ShowStop` | logical | `true` | stop-event marks: the mean per group, and a dot per raster row |
| `ShowZeroLine` | logical | `true` | a dotted line at the event |
| `Colormap` | text | `"lines"` | group colours: `"lines"` keeps the trial selection's colours; any colormap function name resamples them |
| `HeatColormap` | text | `""` | heatmaps, probe maps and unit correlations; `""` = `parula`, or `blueWhiteRed` for a corrmap |
| `FontSize` | number | `9` | |
| `YLim`, `XLim`, `CLim` | `[]` or `[lo hi]` | `[]` | fixed limits (`[]` = automatic; a corrmap's automatic `CLim` is `[-1 1]`) |
| `Grid`, `Legend` | logical | `true` | |
| `MaxTiles` | number | `16` | tiles per page in paged grids (psth, raster, tuning and evoked grid) |
| `StackSpacing` | number | `NaN` | evoked `"stack"` offset between channels (`NaN` = 1.2 × the 90th percentile of the channels' ranges) |

## Export

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `Enabled` | logical | `true` | write figure files |
| `Formats` | text list | `["png" "svg"]` | any of `png`, `eps`, `svg`, `pdf` |
| `Folder` | text | `{OutputFolder}\analysis` | a [folder pattern](#file-name-tokens) |
| `FilenamePattern` | text | `{Name}_{Plot}` | a [file-name pattern](#file-name-tokens) |
| `Dpi` | number | `150` | PNG resolution |
| `FigureSizeCm` | `[w h]` | `[18 12]` | figure size in cm |
| `Overwrite` | logical | `true` | `false`: pages whose files all exist are not written again |

PNG is written with `exportgraphics` at `Dpi`, PDF and EPS as vector graphics, SVG with `print -dsvg -vector`.

## Report

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `Enabled` | logical | `true` | write a report |
| `Format` | text | `"html"` | `"html"`, `"pdf"` or `"both"` |
| `Title` | text | `"{Name} quick look"` | `{Name}` = the config's name, `{Date}` = today (yyyy-MM-dd) |
| `Folder` | text | `{OutputRoot}\analysis` | a [folder pattern](#file-name-tokens) |
| `FileName` | text | `"analysis_report"` | a plain file name; `.html` / `.pdf` is added |
| `PerDataset` | logical | `false` | one report per dataset, named `<FileName>_<dataset>` (the folder may then use `{OutputFolder}`) |
| `EmbedFormat` | text | `"png"` | HTML images: `"png"` (base64) or `"svg"` (inline) |
| `Dpi` | number | `110` | report PNG resolution |
| `IncludeSummary` | logical | `true` | summary tables per dataset |
| `IncludeParameters` | logical | `true` | each plot's parameters (folded in the HTML) |
| `IncludeConfig` | logical | `true` | the config JSON at the end |

## File-name tokens

Patterns are filled by `figureFileName`. Two kinds:

| Pattern | Tokens |
| --- | --- |
| folder (`Export.Folder`, `Report.Folder`) | `{OutputFolder}` the dataset's output folder, `{OutputRoot}`, `{Root}` (`Source.Root`), `{Name}` (the dataset), `{Date}` (yyyyMMdd) |
| file name (`Export.FilenamePattern`) | `{Name}` (the dataset), `{Plot}` (the plot id), `{Kind}`, `{Group}`, `{Unit}` (the first unit on the page), `{Index}` (the page), `{Date}` (yyyyMMdd) |

- `{OutputRoot}` is `Source.OutputRoot`, else `Source.Root`, else the folder above the first dataset's output folder.
- In a file name, every character of a token's value outside `[A-Za-z0-9_.-]` becomes `_`; path tokens in folders are used as they are.
- A plot with several pages (a grid with more units or channels than `style.MaxTiles`) gets `_p<page>` added, unless the pattern uses `{Index}` or `{Unit}`.
- An unknown token is `figureFileName:UnknownToken`, a brace without its pair `figureFileName:BadPattern`.
- A report over every dataset with `{OutputFolder}` in its folder goes to the first dataset's folder (a validation warning).

With the defaults, a PSTH `psth_stim` of dataset `SYNTH-01_260918_101500` with 20 units and 16 tiles per page is written as `<output folder>\analysis\SYNTH-01_260918_101500_psth_stim_p1.png` and `..._p2.png`, and the report as `<output root>\analysis\analysis_report.html`.

## Validation

`issues = cfg.validate()` returns a table `Section`, `Field`, `Severity`, `Message`; empty means clean. Errors stop a run from the app; warnings do not. `CheckPaths=false` skips the checks that folders exist.

| Section | Rule | Severity |
| --- | --- | --- |
| Source | `Mode` is project / folders; in project mode `Root` is set and exists, `NamePattern` parses, `Recordings` and `Selection` are known values; in folders mode at least one folder is listed and each exists | error |
| Source | a `"list"` selection with no datasets; an `OutputRoot` that does not exist | warning |
| Defaults, Plots | the event reference, window and selection are valid: known values, `n` a whole number ≥ 1, `minDurationSec <= maxDurationSec`, `timeRange` ordered, fixed windows with `pre <= post`, a `"between"` window with a stop event, known response words and pairing flags, at most 2 `groupBy` parameters, `maxGroups` a whole number ≥ 1 | error |
| Defaults, Plots | a filter that does not parse | warning |
| Plots | at least one plot enabled; the kind exists; the source, layout, window mode and baseline mode fit the kind; a baseline window `[b0 b1]` with `b0 < b1`; tuning names its `param`; `BinSec > 0` and `SmoothSec >= 0` where bins are used; `histStyle` bar / line; probemap `value`; heatmap and corrmap `order`; corrmap `metric` and `correlation`; `maxUnits >= 1`; `MaxTiles`, `FontSize`, `LineWidth` positive | error |
| Plots | a `Colormap` or `HeatColormap` that is not a function (the default is used) | warning |
| Export | formats are png / eps / svg / pdf, and at least one when enabled; `Dpi` positive; `FigureSizeCm` two positive numbers; the folder and file-name patterns use known tokens and the file name is not empty | error |
| Report | `Format` html / pdf / both; `EmbedFormat` png / svg; `Dpi` positive; a plain `FileName`; the folder pattern | error |
| Report | `{OutputFolder}` in the folder of a report over every dataset | warning |

Whether a dataset can draw a plot (units, signals, trials, lines, parameters, probe) is not a config error: the runner skips that plot on that dataset and says why ([skip reasons](Analysis-App#why-is-my-plot-skipped)).

## Related

- [Analysis app](Analysis-App): the GUI that edits a config
- [Analysis scripting](Analysis-Scripting): running configs from scripts, generated scripts, the functions
- [Pipeline configs](Pipeline-Configs): the preprocessing config, whose project settings `Source` mirrors
- API: [EphysAnalysisConfig](API-EphysAnalysisConfig), [EphysAnalysisRunner](API-EphysAnalysisRunner), [Analysis functions](API-Analysis-Functions)
