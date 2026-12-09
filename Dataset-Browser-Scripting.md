<!-- Generated from documentation/DatasetBrowser.md ("## From a script", "## The result", "## Settings", "## The cache and the result file", "## `forEach`") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

<!-- toc -->
**Contents**

- [From a script](#from-a-script)
  - [Without waiting](#without-waiting)
  - [Without a window](#without-a-window)
  - [Export a script](#export-a-script)
  - [A script's own progress](#a-scripts-own-progress)
  - [Noting a script's work in the manifests](#noting-a-scripts-work-in-the-manifests)
- [The result](#the-result)
  - [Each epoch (`R.epochs`)](#each-epoch-repochs)
  - [Trial rasters](#trial-rasters)
  - [Normalization](#normalization)
  - [Labels](#labels)
- [Settings](#settings)
- [The cache and the result file](#the-cache-and-the-result-file)
- [`forEach`](#foreach)

<!-- /toc -->

# From a script

The owner's main use: sections 2 to 4 of an analysis script (pick the
datasets, set the options, compute) become

```matlab
B = DatasetBrowser(root, Settings="ofc_hit_depth.json");
B.wait();          % tick, adjust, Compute
R = B.Result;
```

`wait` blocks until a **Compute** or **Raw Data** from the window finishes (and the
post-processing script, when ticked, has run), `B.done()` is called, or the
window is closed (it returns at once when the window is hidden or closed;
`Timeout=` limits the wait). The window stays open after Compute.
`R` is [the result](#the-result). Closing the window keeps the object:
`Result`, `compute` and `forEach` still work.

## Without waiting

A script need not wait. `DatasetBrowser.open` returns the browser whose window
is already open on the root, as it is, and opens one only when none is. The
script goes on with the result the browser holds (the result file's, when the
window has just opened) and the window stays open for later changes:

```matlab
B = DatasetBrowser.open(root, NamePattern=namePattern);
if isempty(B.Result), B.wait(); end   % nothing computed yet: tick, Compute
R = B.Result;
```

To use other datasets or settings, change them in the window, press
**Compute** and run the script again: it finds the same window and reads the
new result. `B.ResultCurrent` is false while the window's settings or ticks
differ from the result's. The options are only for a new browser; an open
one keeps its own. A root of `""` takes any open window, and a hidden browser
(`Visible=false`) is never returned. The script's variables do not matter: a
`clear` leaves the window, and its browser, open.

## Without a window

Every control's action is a method, so the same steps run headless:

```matlab
B = DatasetBrowser(root, Visible=false);
B.setFilter(ExcludeSubjects="SUBJ-ID-1255", Tags=["ofc" "perceptual_training"], TagMode="all");
B.tickShown();
B.Settings = epochMatrixSettings(B.Settings, data="detected", binSec=0.01);
R = B.compute();
```

| Method | Does |
| --- | --- |
| `scan(B, Root=, NamePattern=)` | find the datasets (the **Scan** button) |
| `setFilter(B, Subjects=, ExcludeSubjects=, Tags=, TagMode=, ExcludeTags=, Search=)` | set some of the filter's terms; the others stay. `clearFilter(B)` shows every dataset |
| `tick(B, KEYS, TF)`, `tickShown(B)`, `untickAll(B)` | tick or untick datasets by key, name or index; or set `B.Selected` |
| `sortBy(B, COLUMN, DIRECTION)`, `clearSort(B)` | sort the table |
| `setListSource(B, KEY)`, `fillLists(B)`, `source(B, KEY)` | the dataset the form's lists come from; fill them; its analysis source |
| `formEdit(B, CONTROL, VALUE)` | edit a control of `B.Ctl` (or of `B.Ctl.Align`, the Event and Trials tabs: `Line`, `Filter`, `Group1`, ...) as a click would |
| `showEpochs(B)` | the **Epoch Diagram** window of the lists' dataset |
| `showGroupCounts(B)` | the **Epochs per group** window of the lists' dataset ([Epochs per group](Dataset-Browser#epochs-per-group)) |
| `runDetails(B)`, `notComputedText(B)`, `showDetails(B)` | what the last compute, `forEach` or load did for each dataset (Dataset, Data, Status, Reason, Seconds), the status-line text that names the datasets that gave nothing, and the **Details...** window ([When a dataset gives nothing](Dataset-Browser#when-a-dataset-gives-nothing)) |
| `showProbe(B)`, `pickProbe(B, KIND, VALUE)` | the **Channels** tab with the lists' dataset's probe; a click on it: `KIND` `"site"` (a recording channel) or `"shank"`, toggled and applied ([Shanks and channels](Dataset-Browser#shanks-and-channels)) |
| `showRasters(B, ROW)`, `X = raster(B, ROW, Order=)` | the **Trial rasters** window on row `ROW` of the result; that row trial by trial ([Trial rasters](#trial-rasters)) |
| `[R, Rs] = compute(B, Recompute=false)` | `epochMatrix` over the ticked datasets with `B.Settings`, once per kind of data: `R` is `B.Result`, `Rs` is `B.Results` ([Several kinds of data](https://github.com/dstolz/ephys_analysis/blob/main/documentation/DatasetBrowser.md#several-kinds-of-data)) |
| `[D, T] = loadSessions(B, TrialsOnly=false)` | the ticked datasets whole, in `B.Sessions` ([Raw Data](Dataset-Browser#raw-data)) |
| `[VALUES, T] = forEach(B, FN, ...)` | [your own per-dataset code, cached](#foreach) |
| `forget(B, NAME, KEYS)`, `forgetTicked(B)` | drop kept parts (`forget(B)`: all of them) |
| `B.Caching = struct(...)`, `clearLoadedData(B)` | what is kept between runs, as the **Cache** menu sets it (a struct of some of its fields; the others stay); free the data held in memory, `B.LoadedData` ([Caching](https://github.com/dstolz/ephys_analysis/blob/main/documentation/DatasetBrowser.md#caching)) |
| `DLG = editTags(B, KEYS)`, `setTags(B, KEYS, Set=, Add=, Remove=)` | the tag window on datasets (no `KEYS`: the rows selected, else the clicked one); the same edit from a script, written to the manifests ([Editing tags](Dataset-Browser#editing-tags)) |
| `DLG = editVariables(B, KEYS)`, `setVariables(B, KEYS, Name=, Value=, Label=, Units=, Description=, Remove=)` | the variable window on datasets (a row per dataset, a column per variable); the same edit from a script, written to the manifests ([Editing variables](Dataset-Browser#editing-variables)) |
| `DLG = editDownsample(B)` | the *Downsample signals* window (**Downsample...**): a rate per signal into `Settings.signal.downsample`; its methods `setRate`, `clearRates`, `ok` and `cancel` drive it ([Downsampling the signals](Dataset-Browser#downsampling-the-signals)) |
| `loadSettings(B, FILE)` | read a [settings file](#settings) (no `FILE`: a file dialog) |
| `saveSettings(B, FILE)`, `saveSettingsAs(B)` | write one (no `FILE`: `B.SettingsFile`, else a file dialog; `saveSettingsAs`: always a dialog) |
| `TXT = exportScript(B, FILE)` | [a script](#export-a-script) that computes `B.Settings` on the ticked datasets without the browser (no `FILE`: a file dialog; `""`: the text only) |
| `removeRecent(B, FILE)`, `clearRecent(B)` | drop files from `B.RecentSettings` (**File > Recent settings**) |
| `addDefinition(B, NAME)`, `useDefinition(B, NAME)`, `removeDefinition(B, NAME)` | keep the settings' event, window and trials under `NAME` (blank: a name from them), put a definition's in the settings, drop one ([Event & trial definitions](Dataset-Browser#event--trial-definitions)) |
| `save(B, FILE)`, `restore(B, FILE)` | the [result file](#the-cache-and-the-result-file) |
| `wait(B, Timeout=Inf)`, `done(B)`, `close(B)` | the window |
| `B = DatasetBrowser.open(ROOT, ...)` | the browser of the window open on `ROOT`, else a new one ([without waiting](#without-waiting)) |

The properties: `Settings` (the whole struct; assigning checks it with
`epochMatrixSettings`), `Filter`, `Selected` (the ticked keys), `Table` and
`Shown` (the rows shown, and their keys), `Datasets` (every dataset found),
`Result` (the first kind's), `Results` (a result per kind of data, by
kind), `Sessions`, `ResultCurrent` (the results were computed with these
settings on these ticks), `Computed` (when the result was computed, a `datetime`: the
last Compute, or the one the result file holds; `NaT` before a result; a
change of `Normalize` alone does not move it), `ResultName` (read-only: the
result's default name, `R.name`; `""` before a result), `Definitions` (read-only: the [event & trial definitions](Dataset-Browser#event--trial-definitions)), `ResultFile`, `Workers` ([Workers](Dataset-Browser#workers)), `Runs` (the `DatasetRuns` with the kept parts),
`Runner`, `Busy`, `CancelRequested`, `Fig` and `Ctl` (the window and its
controls). `OnChange(B, what)` is called with `"scan"`, `"filter"`,
`"ticks"`, `"tags"`, `"settings"`, `"definitions"`, `"result"`, `"sessions"`, `"script"`, `"done"` or `"closed"`.

## Export a script

**File > Export compute script...** (`B.exportScript(file)`) writes the
least code that gives the window's Compute without the window or the
browser: the project and the ticked datasets' keys, the settings that
differ from the defaults (the trials kept and grouped are `selection`),
and `epochMatrix`:

```matlab
% The datasets: those ticked in the browser.
% (The browser's filter: Tags="ofc, perceptual_training", TagMode="all".)
cfg = EphysAnalysisConfig();
cfg.Source.Root = "D:\EPHYS";
cfg.Source.Selection = "list";
cfg.Source.Datasets = [
    "SUBJ-ID-1301/SUBJ-ID-1301_260302_101512"
    "SUBJ-ID-1302/SUBJ-ID-1302_260304_094730"
    ];

% The settings that differ from the defaults (epochMatrixSettings); the trials are selection.
S = epochMatrixSettings([], ...
    data="detected", ...
    ref=struct('line', "Stim"), ...
    selection=struct('response', "Hit", 'groupBy', "Depth"));

R = epochMatrix(cfg, S);
```

With several kinds of **Data** ticked, `data=["units" "LFP"]` and one
`epochMatrix` per kind:

```matlab
Results = struct();
for kind = S.data
    Results.(kind) = epochMatrix(cfg, epochMatrixSettings(S, Kind=kind));
end
R = Results.(S.data(1));
```

A struct setting lists only its fields that differ (`epochMatrixSettings`
merges them over the defaults), and settings that do not apply to the data
(`signal` for spikes; `units`, `measure`, `binSec`, `baseline`, `auroc` for
a signal; with several kinds, only those no kind uses) are left out. The filter is a comment: the keys are the
selection. `R` is what Compute gives, but for `R.name`, and nothing is
cached: each run computes every dataset (pass `Runs=` a `DatasetRuns` to
keep the parts between calls). With [Workers](Dataset-Browser#workers) set, the call
passes `Workers=`.

## A script's own progress

The progress strip is the browser's and the script's. A loop of your own can
drive it and be canceled from it:

```matlab
B.progressStart("Histograms", Total=nS);
for si = 1:nS
    B.progressStep(si, sprintf("Session %d", si));   % "3/12 Session 3", bar at 3/12
    if B.CancelRequested, break, end                 % or B.checkCancel()
    % ... the work
end
B.progressFinish("Histograms done");
```

`progressStart(title, Total=)` resets the clock and turns **Cancel** on.
`progressStep(i, message)` shows step `i` of `Total`; `progress(fraction,
message)` shows a fraction. `CancelRequested` becomes true when **Cancel** is
pressed (or `B.cancel()` is called) since `progressStart`; `checkCancel()`
ends the run first (the message *Canceled*, the bar as it was, the controls
on again) and then raises `DatasetBrowser:Canceled`, which a `try` can catch.
If the script stopped on an error and left its run open, a second press of
**Cancel** ends it. Neither applies to the browser's own scan, **Compute** and
`forEach`, which end their runs themselves.
`progressFinish(message)` ends the run. A `compute` inside the loop takes the
strip over for its time.

## Noting a script's work in the manifests

`B.noteInManifest(keys, tool, details)` records in the manifest of each
dataset in `keys` that a script processed it: it adds the field
`browser_<tool>` (`tool` lower-cased) to the manifest's `custom` block with
[`addToManifest`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#dataset-manifest). The field holds
`processed` (the time) and the fields of the scalar struct `details`, e.g.
the settings used. `Name=Value` pairs after it add to those fields, e.g. the
file written, and win over a field of `details` with their name. A second
call replaces the field; a dataset whose manifest cannot be written warns
(`DatasetBrowser:noteInManifest`) and the others go on.

Keep a script's settings in one struct, so that noting them takes one word.
The bundled scripts call it `opts`. Start it with `opts = struct();`, because
a script runs in the base workspace, where an earlier script's `opts` would
otherwise still hold its fields.

```matlab
opts = struct();
opts.binMs = 5;
opts.window = [-0.5 1];
% ... the fit, using opts.binMs and opts.window ...
B.noteInManifest(D.key, "myfit", opts, file=savedTo);
m = EphysDataset.readManifest(B.Runner.Outputs(B.Runner.index(D.key)).ManifestFile);
m.custom.browser_myfit
```

# The result

`B.compute()` returns, and `B.Result` holds, the result `R`. With several
kinds of **Data**, `B.Results` holds one such `R` per kind, by kind
(`B.Results.LFP`; `R.settings.data` is its kind), and `B.Result` is the
first kind's.
`size(R.data) = [height(R.rows), numel(R.t), numel(R.groupLabels)]`. Scripts
use the fields in place (`R.data`, `R.rows`, `R.t`, `R.groupLabels`,
`R.settings`) and need not copy them out. `imagesc(R.t, 1:height(R.rows),
R.data(:, :, 1))` draws the first group of every row, and `R.labels`
([Labels](#labels)) gives its axis labels and caption in words.

| Field | Type | Holds |
| --- | --- | --- |
| `R.data` | double [nRows x nTime x nGroups] | The values: data(row, time, group). It holds the measure (rate, count or auROC) for spikes, and the group mean or median for signals. Wherever a row's dataset has no epochs in a group, the value is NaN. With `settings.normalize.method` other than `"none"` the values are normalized ([Normalization](#normalization)). |
| `R.rows` | table, nRows rows | One row per unit (spikes) or channel (signals), in data's first-dimension order. Columns for every kind: label, Dataset (key), Subject, Date (day), Tags (";"-joined), then a `var_<name>` column per [variable](Dataset-Browser#editing-variables) (its label and units in `VariableDescriptions` and `VariableUnits`; NaN or missing where a dataset lacks it). Units add unitId, class ("su", "mua", "det", ...), channel, channelName, shank, x, y, nSpikes, and nSites/sites when merged. Channels add channel, shank, x, y, units. A column that some datasets lack is missing (missing/NaN) in their rows. |
| `R.t` | double column, nTime | Times along data's second dimension, in s from the event. For spikes these are bin centers (auROC window centers for auroc); for signals, sample times. |
| `R.groupLabels` | column, nGroups | Labels along data's third dimension, in settings.selection.groupOrder. Numeric when grouped by one parameter that is numeric in every dataset (e.g. Depth), otherwise string: the value's text for one parameter, "Depth = 3, Level = 2" for several. |
| `R.rowKind` | string | "unit" or "channel". |
| `R.valueUnits` | string | The unit of data: "spikes/s", "spikes/bin", "auROC", "uV" or "V"; normalized: "z", "%", "x baseline" or "0-1" ("subtract" keeps the unit). Use it for axis labels. |
| `R.settings` | struct | The settings that made R (see [Settings](#settings)), e.g. R.settings.measure, R.settings.data, R.settings.window.pre. |
| `R.datasets` | table, one row per ticked dataset | key, name, subject, date, tags, the `var_<name>` columns, status ("done", "cached", "skipped" or "error"), message, nRows, nEpochs, nGroups, seconds. This table answers "why is dataset X missing". |
| `R.keys` | string column | The datasets whose rows are in R, in row order. |
| `R.created` | datetime | When the result was assembled. |
| `R.name` | string | A default name for the result (`B.ResultName`), one identifier made by Compute and kept in the result file: the filter's tags (joined by `_`, by `_or_` with tag mode "any"; without filter tags, the tags every dataset of `R.keys` holds), the event the epochs are aligned to, the responses kept (`AllTrials` without any) and the measure, e.g. `ofc_perceptual_training_StimOnset_Hit_FiringRate`. |
| `R.raw` | double, the size of `R.data`, or `[]` | The values before normalization (`[]` when `settings.normalize.method` is `"none"`). |
| `R.normalization` | struct | How `R.data` was normalized: `method` (the one applied), `baseline`, `scope`, `rawUnits`, `center` and `scale` (`R.data = (R.raw - center) ./ scale`), `undefined` (logical [nRows x nGroups]: NaN for a zero or flat baseline), `nBaseline` (the times of `R.t` in the baseline). |
| `R.labels` | struct of strings | Axis labels, legend text and a one-line description of R, in words (see [Labels](#labels)). |
| `R.epochs` | struct column, one per dataset of `R.keys`, or `[]` | Each epoch before any average, with `settings.keepEpochs` (see [Each epoch](#each-epoch-repochs)); `[]` without. |

Notes on the fields:

- `Subject` and `Date` come from `subjectAndDate`: the subject from the
  dataset's name (the project's name pattern); the date is the day the
  recording started (the project's `AcqDate`) when that is known, else the
  date in the name. The browser's table gives the same.
- Group labels: NaN is treated as one label. The groups are ordered by
  `selection.groupOrder`: `"ascending"`, `"descending"` (reverses it) or
  `"appearance"` (as first met, dataset by dataset).
  - With one `groupBy` parameter, groups are matched by label, and the label
    is the bare value. It is numeric only when every dataset's values are
    numeric (ascending: up, NaN last). Otherwise every label is text,
    `string(value)` for a number (`"3"`, `"0.5"`, `"NaN"`), so a dataset
    whose Depth is numeric and one whose Depth is text line up. Text sorts
    alphabetically; with numbers and text mixed, the labels that read as
    numbers come first, by value.
  - With several parameters, groups are matched by their values and ordered
    parameter by parameter, the first parameter first (Depth 9 before Depth
    10, ascending). The labels are text, `"Depth = 9, Level = 2"`.
- `R.datasets` lists every ticked dataset, including those that gave no rows.
  A dataset with nothing to compute is `"skipped"` (no sorting, no such
  signal, no epochs, no modulated unit) and its `message` says why; any other
  error is `"error"`.
- A time base that differs between datasets (different bins or signal rates)
  raises `epochMatrix:TimeBase`, naming the datasets.

## Each epoch (`R.epochs`)

`R.data` holds averages. To work with single trials (decoding, trial-by-trial
variability, your own statistics), tick **Keep single trials, not just averages** above
**Compute**, or set `keepEpochs=true`, and compute. `R.epochs(k)` is
dataset `R.keys(k)`'s:

| Field | Holds |
| --- | --- |
| `key`, `name` | the dataset |
| `rows` | its rows of `R.rows` and `R.data` (indices) |
| `E` | its epochs: `epochTable`'s table (`trial`, `t0`, `t0Continuous`, `groupIndex`, `group`, the `groupBy` parameters, ...), plus `resultGroup`, the epoch's group in `R.groupLabels` (data's third dimension) |
| `spikes` | spikes: `spikes(i)` for the dataset's i-th row has `times` (s from the event, inside the window's whole bins) and `epoch` (each spike's row of `E`). `[]` for signals |
| `data` | signals: single `[nRows x nTime x nEpochs]`, `data(row, time, epoch)` at `R.t`, each epoch after **Detrend**, **Baseline**, **Magnitude** and **Rectify** (what is averaged). Its third dimension follows `E`'s rows; the epochs off the signal or not finite are left out of both. `[]` for spikes |

The values are never normalized. The mean of a group's epochs is `R.data` for
signals, and for measure `count` the spike counts binned per epoch average to
`R.data`:

```matlab
B.Settings = epochMatrixSettings(B.Settings, keepEpochs=true);
R = B.compute();
e = R.epochs(1);                               % the first dataset
% LFP: the epochs of the first group, rows x time x epochs
X = e.data(:, :, e.E.resultGroup == 1);
% spikes: a trials x bins count matrix of the dataset's first unit
edges = [R.t - R.settings.binSec/2; R.t(end) + R.settings.binSec/2];
sp = e.spikes(1);
C = zeros(height(e.E), numel(R.t));
for j = 1:height(e.E)
    C(j, :) = histcounts(sp.times(sp.epoch == j), edges);
end
```

## Trial rasters

With epochs kept, the result can be looked at row by row, trial by trial.
`B.showRasters(row)` opens a window on one row of the result:

| Part | Shows |
| --- | --- |
| the heading | the row's label and its dataset, the result in words (`R.labels.description`) and the epochs per group |
| **◀ Previous**, the row list, **Next ▶** | the row drawn: every row of `R.rows`, as *12  u37  (dataset name)* |
| **Order** | *by group* (default): each group's epochs together, in `R.groupLabels`' order, each group labeled at the left and banded in its color; *by time*: every epoch in time order, each one in its group's color |
| the upper axes | a unit: its raster, a tick for each spike on its epoch's line. A channel: its epochs as an image, one line per epoch, the raw unit on the color bar (the epochs are never normalized). Time 0 is dotted |
| the lower axes | the row's trace in each group, `R.data(row, :, g)`, in the groups' colors (normalized when the result is) |

The axes zoom and pan with their toolbar. The window follows every new result
(a **Compute**, a **Normalize** change, a restore) and keeps its row while the
result has it; a result without epochs is said in red. It closes with the
browser. Before a result it raises `DatasetBrowser:NoResult`; with a result that
keeps no epochs, it says to tick **Keep single trials** and compute.

A script gets the same, one row at a time, with `X = B.raster(row)`
(`epochMatrixRaster(R, row)`, [source](https://github.com/dstolz/ephys_analysis/blob/main/analysis/epochMatrixRaster.m); the
window is [`TrialRaster`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/TrialRaster.m)):

| Field of `X` | Holds |
| --- | --- |
| `row`, `label`, `key`, `name`, `rowKind` | the row, its dataset, `"unit"` or `"channel"` |
| `order` | `"group"` (default) or `"time"` (`B.raster(row, Order="time")`) |
| `t`, `window` | `R.t`; `[pre post]` s |
| `groupLabels`, `groupNames` | `R.groupLabels`; a label per group as text (`R.labels.groups`) |
| `E` | the dataset's epochs (`R.epochs(k).E`, with `resultGroup`) in `X`'s order, plus `epochRow`, the epoch's row of `R.epochs(k).E`. Row `j` of `E` is line `j` of the raster |
| `nPerGroup` | the epochs in each group |
| `times`, `trial` | spikes: each spike's time from the event and its row of `X.E` |
| `counts` | spikes: `[nEpochs x nTime]` spike counts in the bins of `R.t`, binned as `spikePSTH` bins them (whole `binSec` bins with an edge at the event); for measure `count`, a group's mean is its trace in `R.data` (before normalization). `[]` for measure `auroc` |
| `data` | signals: `[nEpochs x nTime]`, each epoch's trace at `R.t`, what is averaged (for statistic `mean`, a group's mean is its trace in `R.data` before normalization) |
| `units` | the unit of `data` (`"s"` for spikes) |

```matlab
X = B.raster(12);                     % row 12 of B.Result
plot([X.times X.times].', [X.trial - 0.4 X.trial + 0.4].', 'k');
set(gca, 'YDir', 'reverse'); xlabel(B.Result.labels.time); ylabel("Epoch")
```

Parts with epochs are kept under their own cache name
(`"epochMatrix/<data>/epochs"`), so turning the option on computes every
dataset once more, and turning it off again reuses the parts without epochs.
Signal epochs are large (2 s at 1 kHz over 32 channels and 300 trials is
about 77 MB per dataset) and go into the result file with the kept parts.
`R.epochs` itself is left out of the file's `result`, and a restore assembles
it again from the kept parts. If the parts are gone (`forget`), the result
comes back without its epochs, with the warning
`DatasetBrowser:BadResultFile`: compute again.

## Normalization

`settings.normalize` normalizes each row's trace in `R.data` against its own
values. It is applied after the parts are assembled, by
`epochMatrixNormalize` ([source](https://github.com/dstolz/ephys_analysis/blob/main/analysis/epochMatrixNormalize.m)), so
it is not in the cache identity: a change to it computes no dataset again,
and the browser normalizes its result again in place. In the formulas, `b`
and `SD` are the mean and standard deviation of the trace's values at the
times of `R.t` inside `normalize.baseline` (default [-0.5 0] s; missing
values ignored).

| `method` | `R.data` | `R.valueUnits` |
| --- | --- | --- |
| `"none"` (default) | the values as computed | the measure's |
| `"subtract"` | x - b | the measure's |
| `"ratio"` | x / b | "x baseline" |
| `"percent"` | 100 (x - b) / \|b\| | "%" |
| `"zscore"` | (x - b) / SD | "z" |
| `"minmax"` | (x - min) / (max - min), over the whole window | "0-1" |

`normalize.scope` is `"row"` (default: one baseline, or one range, per row
from all its groups, so the groups keep their differences) or `"group"` (each
group its own).

- The SD is over the baseline's bins (spikes) or samples (signals) of the
  group's mean trace, not over the epochs: it shrinks with more epochs and
  grows with narrower bins. `spikePSTH`'s `BaselineMode` `"zscore"`, which
  the analysis app's PSTH panels use, takes the same mean and SD (over the
  baseline's whole bins of the group's trial-averaged PSTH), so with scope
  `"group"` the two give the same z.
- Where `b` is 0 (ratio, percent), the SD is 0 (zscore), the trace is flat
  (minmax) or no baseline value is finite, the row is NaN in that group (with
  scope `"row"`, in every group) and `R.normalization.undefined` marks it.
  The browser's summary counts these rows.
- A result of measure `"auroc"` is not normalized: `R.normalization.method`
  is `"none"`, while `R.settings.normalize` keeps what was asked.
- `R.raw` holds the values before normalization, so normalizing again never
  stacks. A script can normalize any result itself:

```matlab
Rz = epochMatrixNormalize(B.Result, struct('method', "zscore", 'baseline', [-1 0]));
Rn = epochMatrixNormalize(Rz, struct('method', "none"));   % the raw values again
```

## Labels

`R.labels = epochMatrixLabels(R)`
([source](https://github.com/dstolz/ephys_analysis/blob/main/analysis/epochMatrixLabels.m)) describes the result from its
settings, group labels and value unit, so a script need not spell them out.
`epochMatrix` stores it on every result; the browser makes it again for a
result it restores from the [result file](#the-cache-and-the-result-file), so
a restored result has the current wording. Every field is a string; `groups`
is a column.

| Field | Holds | Example |
| --- | --- | --- |
| `value` | the axis or color-bar label of `R.data`. For signals, "Rectified " or " magnitude" is added when those options are on | "Firing rate (spikes/s)", "Spike count (spikes/bin)", "auROC vs. baseline", "LFP, mean over epochs (uV)" |
| `measure` | the quantity without its unit, for titles | "Firing rate", "auROC", "LFP mean" |
| `time` | the label of `R.t`, from the event the epochs are aligned to (`eventRef.alignStep`) | "Time from Stim onset (s)" |
| `aligned` | that event alone | "Stim onset" |
| `event` | the whole event reference (`eventRefLabel`) | "Stim onset then Platform offset (aligned to Stim onset)" |
| `group` | the `groupBy` parameters ("" without `groupBy`) | "Depth", "Depth, Level" |
| `groups` | a label per group of `R.groupLabels`, in its order | "Depth 3" for one parameter; the label itself ("Depth = 3, Level = 2") for several; "All trials" without `groupBy` |
| `rows` | what a row of `R.data` is, plural | "units", "detected channels", "LFP channels" |
| `trials` | the trials kept | "Hit trials", "Hit or Miss trials where Depth > 0", "all trials" |
| `window` | the epoch window | "-1 to 1 s" |
| `bins` | the bin width (spikes; "" for signals) | "10 ms bins" |
| `baseline` | the auROC's baseline, or the signal's subtracted one ("" without one) | "baseline -0.5 to 0 s", "baseline -0.2 to 0 s subtracted" |
| `normalization` | the [normalization](#normalization) in words, with ", per group" for scope `"group"` ("" without one). `value` then names it too: "Firing rate (z-score vs. baseline)", "Firing rate - baseline (spikes/s)", "Firing rate / baseline", "Firing rate (% change from baseline)", "Firing rate (min-max normalized)" | "z-scored against the baseline -0.5 to 0 s", "scaled 0 to 1 over the window" |
| `description` | one line of the above, for a subtitle or a caption | "Firing rate of units in 10 ms bins, -1 to 1 s from Stim onset; Hit trials by Depth (descending)" |

```matlab
R = B.Result;
imagesc(R.t, 1:height(R.rows), R.data(:, :, 1));
xlabel(R.labels.time); title(R.labels.groups(1)); subtitle(R.labels.description)
cb = colorbar; cb.Label.String = R.labels.value;
```

# Settings

`epochMatrixSettings` ([source](https://github.com/dstolz/ephys_analysis/blob/main/analysis/epochMatrixSettings.m)) holds the
defaults, overlays a struct or a file on them, checks the result and gives
its cache identity. `S = epochMatrixSettings()` gives the defaults;
`S = epochMatrixSettings(S0, Name=Value)` overlays the struct `S0` (or `[]`,
or the path of a settings file) and then the options. A struct option (`ref`,
`window`, `selection`, `units`, `signal`, `auroc`, `normalize`) is merged field by field
over the value it replaces, so `units=struct('shanks', 1:2)` keeps the other
unit fields; any other option replaces its field.

| Field | Meaning |
| --- | --- |
| `data` | what is computed, one kind or several (a string row, each kind once, in the order given; the fields of every kind are checked): `"units"` (default; the sorted units of the sorting folder), `"detected"` (the Spikes step's threshold detections, one train per channel), `"LFP"`, `"MUA"`, `"SPIKE"` or `"AUX"` (a derived signal) |
| `ref` | `eventRef`: the event each epoch is aligned to |
| `window` | `epochWindow`; its mode must be `"fixed"` (default [-1 1] s) |
| `selection` | `trialSelection`: the trials kept and their groups |
| `units` | spikes: `UnitSelection` (`selectUnits`); its source is set from `data`; `classes` defaults to empty, meaning every class (not `UnitSelection`'s `["su" "mua"]`) |
| `measure` | spikes: `"rate"` (default; spikes/s), `"count"` (spikes per bin per epoch) or `"auroc"` (each auROC window against the baseline) |
| `binSec` | spikes: the bin width, s (default 0.01); at least one whole bin, edged at the event, must fit in [pre post] (`spikePSTH`) |
| `baseline` | spikes: [b0 b1] s from the event, the auROC's baseline (default [-0.5 0]; b0 < b1 with measure `"auroc"`) |
| `auroc` | spikes: the Auroc section (`aurocCurves`' settings), with `cutoff` `"none"` by default |
| `normalize` | every kind: a struct of `method` (`"none"` default, `"subtract"`, `"ratio"`, `"percent"`, `"zscore"` or `"minmax"`), `baseline` ([b0 b1] s, b0 < b1; default [-0.5 0]; must overlap the window for a method that uses it) and `scope` (`"row"` default, or `"group"`). Applied after assembly, so not in the cache identity; see [Normalization](#normalization) |
| `keepEpochs` | every kind: `false` (default) or `true`, keep every epoch in `R.epochs` ([Each epoch](#each-epoch-repochs)). In the cache identity only when `true`, with parts kept under `"epochMatrix/<data>/epochs"` |
| `signal` | signals: a struct of `channels` (recording channels kept, 1-based: the probe map's `chanMap` + 1, as `units.channels`; for AUX its 1-based columns; `[]` = all), `shanks` (probe shanks kept; `[]` = all; not used for AUX), `baseline` ([b0 b1] s: each epoch's mean over it is subtracted per channel; `[]` = none), `detrend` (remove each epoch's linear trend; false), `rectify` (the absolute value before the average; false), `magnitude` (the channels' vector magnitude, one row, e.g. AUX's accelerometer; false), `statistic` (`"mean"` default, or `"median"`) and `downsample` (a struct with a field per signal, `LFP`, `MUA`, `SPIKE` and `AUX`: the rate in Hz that signal is brought to first, anti-aliased, or `[]` for the rate on file, the default; fields left out are `[]`; see [Downsampling the signals](Dataset-Browser#downsampling-the-signals)) |

Fields that do not apply to `data` are kept in `S`, unchecked beyond their
form, and left out of the cache identity, so a change to an LFP option keeps
the cached spike results. `normalize` is left out of it too.

**One kind of several.** `epochMatrix` computes one kind at a time.
`[S1, ID, NAME] = epochMatrixSettings(S, Kind="LFP")` gives the settings of
that kind of `S.data` alone (`data` = the kind; `units.source` = the kind for
spikes), with its cache identity and parts' name. Among other kinds, `AUX`
takes all its columns (its `signal.channels` and `signal.shanks` are cleared:
they are the probe's pick), and `signal.magnitude` is `AUX`'s (cleared for a
probe signal when `AUX` is in `data`). A signal keeps only its own
`signal.downsample` rate (the others become `[]`), and its cache identity
holds that rate only when it is set. Asking for `ID` or `NAME` with several
kinds and no `Kind` raises `epochMatrixSettings:SeveralData`.

**Settings files** are JSON: `{"schema": "epoch-matrix-settings", "version":
1, "settings": {...}}`, with non-finite numbers written as the strings
`"Inf"`, `"-Inf"` and `"NaN"`. The browser's files also hold its
[event & trial definitions](Dataset-Browser#event--trial-definitions) as `"definitions"`
beside `"settings"`, a list of `{name, ref, window, selection}`;
`epochMatrixSettings` reads the settings and leaves them alone. A definition
that does not check is left out with the warning
`DatasetBrowser:BadDefinition`. Write one with
`epochMatrixSettings(S, SaveAs="ofc_hit_depth.json")`, **File > Save
settings** or `B.saveSettings(file)`; read one with `epochMatrixSettings(file)`,
`DatasetBrowser(root, Settings=file)`, **File > Load settings** or
`B.loadSettings(file)`. The last file loaded or saved is `B.SettingsFile`
(kept in the result file); its folder is where the file dialogs open
(preference `SettingsFolder`), and it heads **File > Recent settings**.

`[S, ID] = epochMatrixSettings(...)` also returns the cache identity `ID`:
`data`, `ref`, `window`, `selection`, the fields that apply to `data` and a
`version` of the part builders. A change to what the part builders compute
bumps that version (`PartVersion` in `epochMatrixSettings`), so results
cached by old code are computed again.

# The cache and the result file

**Per-dataset parts.** `epochMatrix` computes one part per dataset and keeps
it in a `DatasetRuns` ([source](https://github.com/dstolz/ephys_analysis/blob/main/analysis/DatasetRuns.m), `B.Runs`) under
the name `"epochMatrix/" + data` (`+ "/epochs"` with `keepEpochs`; the third
output of `epochMatrixSettings`). A part is reused only while its identity is
unchanged. The identity is

- the settings: the cache identity above, so a dataset is computed again when
  a setting that applies to `data` changes; and
- a stamp of the dataset's output files, [`outputsStamp`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/outputsStamp.m):
  one line per file, "kind, name, size, modification time". It covers the
  files `DatasetOutputs.refresh` found of the kinds extract (the signal
  files), spikes, behavior, manifest and artifacts, the names of the spikes
  and extract files in effect, and, from one listing of the sorting folder,
  `params.py`, `spike_times.npy`, `spike_clusters.npy`, `spike_templates.npy`,
  `channel_map.npy`, `channel_positions.npy`, `channel_shanks.npy` and every
  `cluster_*.tsv`. Only file names go in, not folders, so copying or moving
  the outputs with their times keeps the stamp. Re-sorting a dataset or
  curating it in phy invalidates its cached parts. The pipeline rewrites the
  manifest after each output, so any step run again does too, and so does a
  tag edit (the manifest is rewritten): that dataset is computed again.

A part (or a "skipped" result) is reused only while both the settings and the
stamp are unchanged. If either differs, the **Cached** column shows `old` and
the dataset is computed again (a "skipped" one is tried again).

**The browser takes the stamps at Scan.** Press **Scan** again after
re-sorting or phy curation, or the browser does not see the change. The
stamp does not see a file rewritten with the same size and modification
time, or a file outside the outputs, such as a probe `.json` edited in place
(processing the dataset again with a new map rewrites the manifest, which is
seen).

A new dataset is computed; a ticked dataset already current is reused
(status `"cached"` in `R.datasets`, with no I/O). A dataset with nothing to
compute is kept as `"skipped"`. Any other error is not kept: the dataset
shows `"error"` with the warning `DatasetRuns:DatasetFailed`, and is tried
again next time.

**Earlier settings.** With **Cache > Keep results of earlier settings** (on by
default) each dataset keeps the parts of its last 5 settings
(`B.Runs.MaxIds`; `DatasetBrowser.EarlierSettings`), not only the last
one's: going back to settings computed before (Hit, Miss, then Hit again)
reuses their parts. The one used least recently goes first. A changed stamp
drops every settings' part of that dataset when it is computed again. Off,
a new settings' part replaces the old one.

**Recompute and Forget.**

- `B.compute(Recompute=true)` computes every ticked dataset again. It drops
  the old entries first, so a canceled or failed recompute never leaves old
  results to be reused.
- `B.forget(NAME, KEYS)` drops the kept parts of those datasets under that
  name; `B.forget(NAME)` all of a name; `B.forget()` everything. A call with
  an empty key list drops nothing. `B.forgetTicked()` (the table's context
  menu, **Forget cached (ticked)**) drops the ticked datasets' parts for the
  current **Data**; with nothing ticked it does nothing and the status line
  says so.

**The result file.** `<root>\DatasetBrowser_results.mat` (or `ResultFile=`).
It is a `-v7.3` MAT-file, written through a temporary file and then moved over
the old one. It holds

| Variable | Contents |
| --- | --- |
| `schema`, `version` | `"dataset-browser-results"`, 1 |
| `browser` | the browser's state: `root`, `outputRoot`, `namePattern`, `recordings`, `ticked` (keys), `filter` and `settings` |
| `results` | `B.Results` (`[]` before a compute): a result per kind of data, by kind; their `labels` are made again on restore, and their `epochs` are left out and assembled again from `runs`. A version 1 file's `result` is not read |
| `runs` | `B.Runs.toStruct()`: every kept part and `forEach` value, each with its identity, status, message, seconds and the time it was made. With **Cache > Save computed results in the result file** off, none (an empty `DatasetRuns`): a restored result then has no `epochs`, and its datasets are computed again |

It is written after a `compute` or `forEach` that added parts (a canceled one
too, so the finished parts survive), on `done`, and on close, when the state
changed. A root that cannot be written keeps everything in memory, with the
warning `DatasetBrowser:NotSaved` (once). A file that cannot be read, or a
part of it that does not check, warns `DatasetBrowser:BadResultFile` and
leaves that part at its default. A result file whose cache is from an older
`DatasetRuns` version restores with an empty cache and the warning
`DatasetRuns:OldVersion`: the parts are computed again.

`DatasetBrowser(root, Scan=false)` reads only this file, so `B.Result` is
available without the share being reachable. `B.restore(file)` takes the
state of another result file.

# `forEach`

`forEach` runs your own per-dataset function with the browser's progress,
cancel and cache:

```matlab
[values, T] = B.forEach(@(src) height(src.trials));
[values, T] = B.forEach(@(src, info) nnz(src.units.class == "su"), Name="nSU", Datasets=B.Shown);
```

`FN(SRC)` or `FN(SRC, INFO)` gets the dataset's analysis source (and its row
of the datasets table). `values` is a cell array, one value per dataset (`[]`
where skipped, failed or canceled); `T` has `key`, `name`, `status`
(`"done"`, `"cached"`, `"skipped"`, `"error"` or `"canceled"`), `message` and
`seconds`. The options:

| Option | Meaning |
| --- | --- |
| `Name` | the cache name (default `"forEach/" + func2str(FN)`) |
| `Id` | the identity of what `FN` computes |
| `Datasets` | keys (default: the ticked ones) |
| `Recompute` | true: compute every dataset again |
| `SkipIds` | error ids that mean "nothing to compute"; such a dataset is kept as skipped |

- **Caching.** A dataset's value is reused while the name and the identity
  are the same, as for the parts above. The values go into the result file.
- **When `Id=` is needed.** The default identity is `FN`'s text and, for an
  anonymous function, the values it captured. If `FN` captured a value that
  `jsonencode` cannot write (a handle, another function), the call raises
  `DatasetRuns:NeedId`: pass `Id=` (anything `jsonencode` takes), and change
  it when what `FN` computes changes.
- **After code edits.** Edits to code that `FN` calls do not change the
  identity. Pass `Recompute=true` once after such an edit.
- A cancel raises `DatasetRuns:Canceled`; the values finished stay.
