The standalone functions of the analysis module in [`analysis/`](https://github.com/dstolz/ephys_analysis/tree/main/analysis), plus its private helpers. [`EphysAnalysisRunner`](API-EphysAnalysisRunner) is built from them, and the standalone script [`EphysAnalysisScript`](API-EphysAnalysisScript) writes calls them directly, so everything a run does can be done from a script one call at a time ([Analysis scripting](Analysis-Scripting)). The settings they take are the sections of an [analysis config](Analysis-Configs). The reference at the end lists every signature, option and help text.

## The chain

One plot on one dataset is always this chain:

```matlab
src = loadAnalysisSource(out);                   % out: a DatasetOutputs or an output folder
ref = eventRef(line="Stim");                     % which event each epoch is aligned to
win = epochWindow(pre=-0.2, post=0.8);           % the time each epoch covers
sel = trialSelection(groupBy="Depth");           % which trials take part, and how they are grouped
[E, G] = epochTable(src, ref, Window=win, Selection=sel);   % one row per epoch
[st, meta] = selectUnits(src, units);            % spike trains (or selectChannels for a signal)
R = spikePSTH(st, E, Window=[-0.2 0.8], Groups=G, Meta=meta);
fig = newExportFigure(exportSettings);
renderPlot(R, spec, fig);                        % or renderPSTH(R, ...) directly
exportFigure(fig, fullfile(folder, "psth"), Format=["png" "svg"]);
```

The compute functions are pure: no file I/O and no graphics. The renderers only draw. Times are in seconds on the digital-event clock, `t = row/Fs`.

## By purpose

| Group | Functions | What for |
| --- | --- | --- |
| Loading | `loadAnalysisSource` | what one dataset offers (events, paired trials, rate and duration, which signals, spikes and units exist) without its bulk data |
| Events, trial selection and epochs | `eventRef`, `resolveEvents`, `respCodeBits`, `trialSelection`, `selectTrials`, `epochWindow`, `epochTable` | the three alignment settings (`eventRef`, `epochWindow`, `trialSelection` each return a complete, checked struct from defaults, a struct and name-value options), and the table of epochs they produce |
| Units and channels | `selectUnits`, `selectChannels` | spike trains of sorted units or detection channels; one derived signal (LFP / MUA / SPIKE / AUX), some or all channels |
| Compute | `spikePSTH`, `firingRate`, `tuningCurve`, `evokedPotential`, `unitCorrelation`, `unitSummary`, `probeMapValues` | the result structs the renderers draw. `spikePSTH` is not called `psth` so it does not shadow Chronux's |
| Renderers | `renderPlot` and `renderPSTH`, `renderRaster`, `renderRates`, `renderHeatmap`, `renderTuning`, `renderEvoked`, `renderProbeMap`, `renderCorrMap` | draw into an axes, figure, uifigure, panel, tab or layout. `renderPlot` dispatches on the plot kind and handles pages and the title |
| Plot helpers | `plotCaption`, `plotSkipReason`, `plotPageCount`, `plotFileName`, `blueWhiteRed` | a plot's caption, why it cannot be drawn on a dataset, how many pages it takes, a page's file name, the diverging colormap of `corrmap` |
| Figure export and reports | `newExportFigure`, `exportFigure`, `figureFileName`, `newAnalysisReport`, `addReportDataset`, `addReportFigure`, `reportSummaryTables`, `writeHtmlReport`, `writePdfReport` | figure files (PNG, EPS, SVG, PDF) named from `{Token}` patterns, and one self-contained HTML or multi-page PDF report |

Which kinds of plot exist, and what each accepts, is `EphysAnalysisConfig.plotKinds()` ([API: EphysAnalysisConfig](API-EphysAnalysisConfig#sections)).

## Notes on individual functions

**`exportFigure`** wants a classic figure (`newExportFigure` makes an invisible one of the export size). In R2025a a uifigure exports alike; earlier releases raise `exportFigure:UIFigure`. PNG bytes differ from run to run, so the tests compare figures pixel by pixel.

**`epochTable`** marks an epoch `complete` only when its window lies inside the recording and, for a `"between"` window, it has its stop event. With a restrictive selection in recording scope, events outside the kept trials are dropped.

**`spikePSTH`** bins are half-open, `[a, b)` from the window start, and smoothing (`SmoothSec`, a Gaussian applied to each epoch's rate before averaging) is renormalized at the edges.

## Private helpers

`analysis/private/` holds the binning, smoothing and SEM helpers the compute functions share (`binCounts`, `gaussianSmooth`, `semOf`, `semBand`, `epochSamples`), the drawing helpers the renderers share (`renderLayout`, `rasterInto`, `styleAxes`, `groupColors`, `groupPalette`, `probeSites`, `depthOrder`), the HTML helpers of the report (`htmlEscape`, `htmlTable`, `svgText`, `reportImages`, `relativePath`) and `makeAnalysisFixture`, the test fixture. They are listed at the end of the reference; they are not part of the public API.

Tested by [`test_EphysAnalysisEpochs.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/test_EphysAnalysisEpochs.m) (events, selection, epochs) and [`test_EphysAnalysisCompute.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/test_EphysAnalysisCompute.m) (compute, render, export, reports); see [Testing](Testing).

## Reference

| Function | Description |
| --- | --- |
| **Loading** | |
| [`loadAnalysisSource`](#loadanalysissource) | What one dataset offers for analysis, without its bulk data. |
| **Events, trial selection and epochs** | |
| [`eventRef`](#eventref) | Which digital-line event each epoch is aligned to. |
| [`resolveEvents`](#resolveevents) | The event times an event reference picks out. |
| [`respCodeBits`](#respcodebits) | Epsych2 response-code bit of each response word. |
| [`trialSelection`](#trialselection) | Which trials take part and how they are grouped. |
| [`selectTrials`](#selecttrials) | Apply a trial selection to a dataset's paired trials. |
| [`epochWindow`](#epochwindow) | The stretch of time each epoch covers around its event. |
| [`epochTable`](#epochtable) | One row per epoch: its event, window, trial and group. |
| **Units and channels** | |
| [`selectUnits`](#selectunits) | Spike trains of the chosen sorted units or detection channels. |
| [`selectChannels`](#selectchannels) | One derived signal of a dataset, some or all of its channels. |
| **Compute** | |
| [`spikePSTH`](#spikepsth) | Peri-event time histograms of spike trains, per group. |
| [`firingRate`](#firingrate) | Firing rate of each unit in each epoch window, and per group. |
| [`tuningCurve`](#tuningcurve) | Rate against a trial parameter, one curve per series. |
| [`evokedPotential`](#evokedpotential) | Event-locked average of continuous channels, per group. |
| [`unitCorrelation`](#unitcorrelation) | Correlation of every pair of units' per-epoch responses, per group. |
| [`unitSummary`](#unitsummary) | Spike counts and mean rates of a dataset's units or channels. |
| [`probeMapValues`](#probemapvalues) | One value per probe site, ready for renderProbeMap. |
| **Renderers** | |
| [`renderPlot`](#renderplot) | Draw a computed result the way its plot spec says. |
| [`renderPSTH`](#renderpsth) | Draw a spikePSTH result: rate traces per group, with rasters. |
| [`renderRaster`](#renderraster) | Draw the spike rasters of a spikePSTH result, one tile per unit. |
| [`renderRates`](#renderrates) | Draw a firingRate result: rate per unit and group. |
| [`renderHeatmap`](#renderheatmap) | Units or channels by time, one tile per group. |
| [`renderTuning`](#rendertuning) | Draw a tuningCurve result: rate against the parameter. |
| [`renderEvoked`](#renderevoked) | Draw an evokedPotential result. |
| [`renderProbeMap`](#renderprobemap) | Draw one value per channel on the probe's sites. |
| [`renderCorrMap`](#rendercorrmap) | Unit-by-unit correlation matrices, one tile per group. |
| **Plot helpers** | |
| [`plotCaption`](#plotcaption) | One sentence saying what a plot shows and how it was made. |
| [`plotSkipReason`](#plotskipreason) | Why a plot cannot be drawn for a dataset ("" = it can). |
| [`plotPageCount`](#plotpagecount) | How many pages renderPlot draws a result on. |
| [`plotFileName`](#plotfilename) | The file name (no extension) of one page of an exported plot. |
| [`blueWhiteRed`](#bluewhitered) | Diverging colormap: blue through white to red. |
| **Figure export and reports** | |
| [`newExportFigure`](#newexportfigure) | An invisible classic figure of the export size, to render into. |
| [`exportFigure`](#exportfigure) | Write a figure as PNG, EPS, SVG and / or PDF. |
| [`figureFileName`](#figurefilename) | Fill the {Token} placeholders of a file-name or folder pattern. |
| [`newAnalysisReport`](#newanalysisreport) | An empty report to collect datasets and figures into. |
| [`addReportDataset`](#addreportdataset) | Start a dataset's section of a report. |
| [`addReportFigure`](#addreportfigure) | Add one plot to the current dataset of a report. |
| [`reportSummaryTables`](#reportsummarytables) | The tables a report shows at the top of a dataset. |
| [`writeHtmlReport`](#writehtmlreport) | Write a report as one self-contained HTML file. |
| [`writePdfReport`](#writepdfreport) | Write a report as one multi-page PDF. |

### loadAnalysisSource

```matlab
src = loadAnalysisSource(out, opts)
```

What one dataset offers for analysis, without its bulk data.

Source: [analysis/loadAnalysisSource.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/loadAnalysisSource.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `out` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Key` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  SRC = loadAnalysisSource(OUT) takes a DatasetOutputs (or a folder, which
  becomes DatasetOutputs(folder, CacheData=true)) and reads the small
  things every analysis needs: the digital events, the paired trials, the
  recording's rate and duration, which signals / spikes / units exist and
  the probe map. No signal (Y) and no spike times are loaded; selectUnits
  and selectChannels load those through SRC.outputs when a plot needs
  them.

  SRC fields
    name, key         dataset name; key (Key= option, else the name)
    folder            the dataset's output folder
    outputs           the DatasetOutputs
    fs, durationSec   recording rate and length (the manifest's metadata,
                      else the extract), NaN when unknown. Rates and counts
                      use durationSec, never the time of the last spike
    events            struct: line -> [k x 2] [t_on t_off] s, t = row/Fs,
                      polarity applied (from the extract; struct() when
                      there is none)
    invertedLines     lines whose polarity was inverted
    lines             table: Line, Count, MeanDurationSec, First, Last,
                      Inverted
    labels            amplifier channel labels (extract info.labels)
    signals           struct LFP / MUA / SPIKE / AUX -> logical: extract
                      file present
    signalFs          struct: signal -> Hz (from the extract's
                      importOptions / info; NaN when not known yet)
    hasBehavior       a behavior file (or Epsych2 session) was found
    hasTrials         the behavior carries the pairing (TrialOnset, ...)
    nTrials, trials   behavior.trials (text columns as string)
    pairing           behavior.pairing ([] without pairing): status,
                      trialLine, invertedLines, Fs, signalFs, countMismatch
    paramNames        the Epsych2 parameters (behavior.info.WriteParams
                      that are trial columns, else the non-bookkeeping
                      columns)
    respField         "RespCode" | "ResponseCode" | ""
    trialLine         the pairing's trial line ("" without pairing)
    subject, startTime   from the behavior ("" / NaT without)
    probe, probeFile  the probe map (decoded JSON: chanMap 0-based, xc, yc,
                      kcoords) from the manifest's probe.file, or []
    hasUnits, unitsFrom   sorted units exist: "spikes" (the spikes file's
                      units, preferred) | "sorting" (the sorting folder) | ""
    hasDetected       the spikes file holds threshold detections
    spikesFile        the spikes file ("" when none)

  See also DatasetOutputs, selectTrials, resolveEvents, epochTable,
  selectUnits, selectChannels.
```

</details>

### eventRef

```matlab
ref = eventRef(s, opts)
```

Which digital-line event each epoch is aligned to.

Source: [analysis/eventRef.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/eventRef.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `s` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `line` | `(1,1) string` | *(none: absent unless given)* |  |
| `edge` | `(1,1) string` | *(none: absent unless given)* |  |
| `which` | `(1,1) string` | *(none: absent unless given)* |  |
| `n` | `(1,1) double` | *(none: absent unless given)* |  |
| `scope` | `(1,1) string` | *(none: absent unless given)* |  |
| `minDurationSec` | `(1,1) double` | *(none: absent unless given)* |  |
| `maxDurationSec` | `(1,1) double` | *(none: absent unless given)* |  |
| `timeRange` | `(1,2) double` | *(none: absent unless given)* |  |
| `offsetSec` | `(1,1) double` | *(none: absent unless given)* |  |

<details><summary>Help text</summary>

```text
  REF = eventRef(Name=Value) or eventRef(S, Name=Value) returns a complete,
  checked event reference: the fields of EphysAnalysisConfig.defaults
  ("EventRef"), overlaid with struct S (e.g. from a config) and then with
  the Name=Value options. eventRef("Platform") is short for
  eventRef(line="Platform").

  Fields
    line            digital line, e.g. "Stim". "Trial" is the paired trial
                    line (behavior.pairing.trialLine): in trial scope its
                    onset / offset are TrialOnset / TrialOffset
    edge            "onset" | "offset" of each interval
    which           "first" | "last" | "all" | "nth" interval (per trial in
                    trial scope, over the whole recording otherwise)
    n               the interval taken when which = "nth"
    scope           "trial": the intervals of the line that overlap each
                    selected trial (behavior TrialEvents); "recording":
                    every interval of the line (the extract's events);
                    "auto" (default): trial when the dataset has paired
                    trials, else recording
    minDurationSec, maxDurationSec   keep intervals whose length lies in
                    this range (default 0 .. Inf)
    timeRange       [a b] s: keep intervals whose chosen edge lies in this
                    range, relative to the trial onset in trial scope and to
                    the recording start in recording scope
    offsetSec       added to every resulting event time

  Event times are the digital-event convention t = row/Fs, polarity
  applied (see pairEpsychTrials). Errors: eventRef:BadValue,
  eventRef:UnknownField.

  See also resolveEvents, epochTable, epochWindow, trialSelection.
```

</details>

### resolveEvents

```matlab
[t, trial, k] = resolveEvents(src, ref, mask)
```

The event times an event reference picks out.

Source: [analysis/resolveEvents.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/resolveEvents.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `ref` |  | *(required)* |  |
| `mask` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  [T, TRIAL, K] = resolveEvents(SRC, REF, MASK) returns, for the dataset
  SRC (loadAnalysisSource) and the eventRef REF,
    T      [n x 1] event times, s (t = row/Fs, polarity applied, plus
           REF.offsetSec), ascending
    TRIAL  [n x 1] row of src.trials each event belongs to (NaN outside
           any trial)
    K      [n x 1] which interval of its trial (trial scope) or of the
           recording (recording scope) the event came from, 1-based,
           counted after the duration / time-range filters

  Trial scope (REF.scope "trial", or "auto" with paired trials): for every
  trial in MASK (logical over src.trials; [] = every paired trial) the
  intervals of REF.line that overlap the trial (TrialEvents) are filtered
  by duration and by timeRange (relative to the trial onset) and REF.which
  picks among them. line "Trial" (or the trial line itself) is the
  trial's own [TrialOnset TrialOffset].
  Recording scope: every interval of REF.line in src.events, filtered by
  duration and timeRange (recording time), and REF.which picks over the
  whole recording. Each event is assigned the trial that contains it;
  when MASK is given (a restrictive trial selection), events outside the
  kept trials are dropped. line "Trial" is the pairing's trial line.

  Errors: resolveEvents:NoTrials (trial scope without paired trials),
  resolveEvents:NoLine (no such line), resolveEvents:NoEvents (nothing
  left).

  See also eventRef, epochTable, selectTrials.
```

</details>

### respCodeBits

```matlab
[bits, words] = respCodeBits()
```

Epsych2 response-code bit of each response word.

Source: [analysis/respCodeBits.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/respCodeBits.m)

<details><summary>Help text</summary>

```text
  [BITS, WORDS] = respCodeBits() returns a struct mapping each response
  word to its bit in the trials' RespCode (ResponseCode) bit mask, and the
  words in order:

    Hit 1, Miss 2, CR 4, FA 8, Reward 32, Punish 64, NoResponse 128,
    Response 256

  A trial "is" a word when bitand(RespCode, bit) > 0. trialSelection's
  response list and the words in a filter expression use these.

  See also trialSelection, selectTrials, makeSyntheticRecording.
```

</details>

### trialSelection

```matlab
sel = trialSelection(s, opts)
```

Which trials take part and how they are grouped.

Source: [analysis/trialSelection.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/trialSelection.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `s` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `filter` | `(1,1) string` | *(none: absent unless given)* |  |
| `response` | `(1,:) string` | *(none: absent unless given)* |  |
| `pairingFlags` | `(1,:) string` | *(none: absent unless given)* |  |
| `trials` | `(1,:) double` | *(none: absent unless given)* |  |
| `groupBy` | `(1,:) string` | *(none: absent unless given)* |  |
| `groupOrder` | `(1,1) string` | *(none: absent unless given)* |  |
| `maxGroups` | `(1,1) double` | *(none: absent unless given)* |  |

<details><summary>Help text</summary>

```text
  SEL = trialSelection(Name=Value) or trialSelection(S, Name=Value) returns
  a complete, checked trial selection: EphysAnalysisConfig.defaults
  ("TrialSelection") overlaid with struct S and then the options.

  Fields
    filter        expression over the columns of behavior.trials, e.g.
                  "Depth > 0 & RespLatency < 500" or "Hit | Miss". Column
                  names are used as they are (text columns compare with
                  == "text"); the response words of respCodeBits (Hit,
                  Miss, CR, FA, Reward, Punish, NoResponse, Response)
                  stand for bitand(RespCode, bit) > 0 unless a column has
                  that name; a single "=" means "=="; the functions abs,
                  round, floor, ceil, fix, mod, rem, min, max, isnan,
                  isfinite, ismissing, ismember, any, all, strcmp,
                  strcmpi, contains, startsWith, endsWith, lower, upper,
                  string, double, bitand, true, false, pi, NaN, Inf are
                  allowed; nothing else is (the expression is never
                  passed to eval). Columns whose names are not valid
                  MATLAB identifiers can only be grouped by
    response      any of the response words: keep trials that are any of
                  them
    pairingFlags  keep trials whose PairingFlag is one of these (default
                  "ok"; [] keeps every flag, including unpaired trials,
                  which have no events)
    trials        explicit rows of behavior.trials to keep ([] = all)
    groupBy       0, 1 or 2 trial parameters; one group per value (per
                  pair of values)
    groupOrder    "ascending" (default) | "descending" | "appearance"
    maxGroups     more groups than this is an error (default 12)

  The filter's syntax is checked here; its names are checked against the
  trials when it is applied (selectTrials). Errors: trialSelection:BadValue,
  trialSelection:BadFilter, trialSelection:UnknownField.

  See also selectTrials, respCodeBits, epochTable.
```

</details>

### selectTrials

```matlab
[mask, G, gi] = selectTrials(src, sel)
```

Apply a trial selection to a dataset's paired trials.

Source: [analysis/selectTrials.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/selectTrials.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `sel` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  [MASK, G, GI] = selectTrials(SRC, SEL) takes SRC from loadAnalysisSource
  and SEL from trialSelection (a struct or [] for the defaults) and
  returns
    MASK   [nTrials x 1] logical: the trials kept (rows of src.trials)
    G      groups table, one row per group: index, label ("Depth = 0.5";
           "Depth = 0.5, TrialType = 1"; "all" without groupBy), color
           [1 x 3], n (kept trials in the group), then one column per
           groupBy parameter holding the group's value
    GI     [nTrials x 1] group of each trial (0 = not kept)
  A trial is kept when its PairingFlag is one of pairingFlags, it is any of
  the response words, the filter is true for it and (when trials is set)
  it is one of the listed rows. Groups follow groupOrder; colours come
  from groupColors (a numeric parameter with more than two values runs
  through parula, anything else uses lines; one ungrouped set is dark
  grey).

  Without paired trials (src.hasTrials false) there is one group "all"
  and MASK is empty; a filter, response, trials or groupBy then raises
  selectTrials:NoTrials. Other errors: selectTrials:NoParam,
  selectTrials:NoRespCode, selectTrials:TooManyGroups,
  trialSelection:BadFilter.

  See also trialSelection, epochTable, loadAnalysisSource.
```

</details>

### epochWindow

```matlab
win = epochWindow(s, opts)
```

The stretch of time each epoch covers around its event.

Source: [analysis/epochWindow.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/epochWindow.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `s` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `mode` | `(1,1) string` | *(none: absent unless given)* |  |
| `pre` | `(1,1) double` | *(none: absent unless given)* |  |
| `post` | `(1,1) double` | *(none: absent unless given)* |  |
| `stop` |  | *(none: absent unless given)* |  |

<details><summary>Help text</summary>

```text
  WIN = epochWindow(Name=Value) or epochWindow(S, Name=Value) returns a
  complete, checked epoch window: EphysAnalysisConfig.defaults
  ("EpochWindow") overlaid with struct S and then the options.

  Fields
    mode   "fixed" (default): each epoch spans [t0 + pre, t0 + post]
           around its event t0 -- PSTHs, evoked potentials, heatmaps.
           "between": each epoch spans [t0 + pre, t1 + post], where t1 is
           the stop event that follows t0 -- rates and tuning over a
           variable-length period, e.g. Platform onset -> offset
    pre, post   seconds (fixed: pre <= post)
    stop   [] or an eventRef (struct or line name): the event that ends the
           epoch. Required in "between" mode. In "fixed" mode it still
           fills t1 in epochTable, so renderers can mark it and psth can
           drop the bins after it (MaskAfterStop)

  Errors: epochWindow:BadValue, epochWindow:NoStop, epochWindow:UnknownField.

  See also eventRef, epochTable.
```

</details>

### epochTable

```matlab
[E, G] = epochTable(src, ref, opts)
```

One row per epoch: its event, window, trial and group.

Source: [analysis/epochTable.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/epochTable.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `ref` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Window` |  | `[]` |  |
| `Selection` |  | `[]` |  |
| `Incomplete` | `(1,1) string` | `"drop"` | `mustBeMember(opts.Incomplete, ["drop" "keep"])` |
| `Columns` | `(1,:) string` | `string.empty(1,0)` |  |

<details><summary>Help text</summary>

```text
  [E, G] = epochTable(SRC, REF, Window=WIN, Selection=SEL) aligns the
  dataset SRC (loadAnalysisSource) to the eventRef REF, over the
  epochWindow WIN, keeping and grouping trials by the trialSelection SEL
  (structs or [] for the defaults). E has one row per epoch, by time:
    epoch        1..n
    trial        row of src.trials the epoch belongs to (NaN: none)
    t0           the event, s (t = row/Fs)
    t1           the stop event (WIN.stop), s; NaN without one
    tStart, tStop   the window: [t0+pre, t0+post] ("fixed") or
                 [t0+pre, t1+post] ("between")
    duration     tStop - tStart
    complete     the window lies inside the recording (0 .. durationSec)
                 and, in "between" mode, has its stop event
    groupIndex, group   the epoch's group (row / label of G)
    <groupBy parameters and Columns>   the trial's values
  G is selectTrials' groups table with n replaced by the number of epochs
  in each group and nTrials added (the kept trials of the group).

  The stop event of an epoch is the first (REF.which of WIN.stop) stop
  event at or after t0: in the same trial when the epoch has one (stop
  scope "trial" or "auto"), else over the recording.
  With a restrictive selection (filter, response, trials or groupBy) in
  recording scope, events outside the kept trials are dropped.

  Options
    Window       epochWindow (default epochWindow())
    Selection    trialSelection (default trialSelection())
    Incomplete   "drop" (default): drop epochs that are not complete;
                 "keep": keep them (evokedPotential then pads with NaN)
    Columns      further trial columns to copy onto each epoch (e.g. the
                 tuning parameter)

  E.Properties.UserData holds ref, window, selection, scope, nEvents,
  nDroppedNoStop, nDroppedEdge, nTrials, nTrialsSelected and dataset.
  Errors: epochTable:NoEpochs (every event dropped), epochTable:NoColumn,
  and those of resolveEvents / selectTrials.

  See also eventRef, epochWindow, trialSelection, resolveEvents, psth,
  evokedPotential, firingRate.
```

</details>

### selectUnits

```matlab
[st, meta] = selectUnits(src, usel)
```

Spike trains of the chosen sorted units or detection channels.

Source: [analysis/selectUnits.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/selectUnits.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `usel` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  [ST, META] = selectUnits(SRC, USEL) loads spike times for the dataset SRC
  (loadAnalysisSource) through SRC.outputs (cached when it has CacheData)
  and returns
    ST     {nUnits x 1} spike times, s (recording-relative, the clock of
           the digital events)
    META   table, one row per unit: label, unitId, class, channel (1-based
           recording channel), channelName, shank, x, y (probe position,
           um; NaN when unknown), nSpikes
  Shanks are numbered as in the probe map (kcoords) for both sources: a
  sorted unit on a mapped channel takes its channel's shank, because the
  sorter's own shank numbers depend on the engine (SpikeInterface writes
  0-based group indices).
  Sorted units ("units") and threshold detections ("detected", one
  "unit" per channel, class "det") share every later step.

  USEL fields (EphysAnalysisConfig.defaults("UnitSelection"); a struct or
  [] for the defaults)
    source    "units": the sorted units -- the spikes file's units when
              it has them, else the sorting folder (DatasetOutputs.
              readUnits); "detected": the spikes file's detections
    classes   sorted-unit classes kept, e.g. ["su" "mua"] ([] = all)
    groups    phy groups kept ([] = all)
    ids       unit ids (units) or channels (detected) kept ([] = all)
    channels  1-based recording channels kept ([] = all)
    shanks    shanks kept ([] = all): the probe map's kcoords values
    maxUnits  at most this many, in order

  Errors: selectUnits:NoUnits, selectUnits:NoDetected, selectUnits:NoneLeft,
  selectUnits:BadSource.

  See also loadAnalysisSource, psth, firingRate, unitSummary.
```

</details>

### selectChannels

```matlab
[Y, fs, meta] = selectChannels(src, signal, opts)
```

One derived signal of a dataset, some or all of its channels.

Source: [analysis/selectChannels.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/selectChannels.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `signal` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Channels` | `(1,:) double` | `[]` |  |

<details><summary>Help text</summary>

```text
  [Y, FS, META] = selectChannels(SRC, SIGNAL, Channels=CH) loads SIGNAL
  ("LFP" | "MUA" | "SPIKE" | "AUX") of the dataset SRC (loadAnalysisSource)
  through SRC.outputs -- the extract file holding it, cached when the
  outputs have CacheData -- and returns
    Y      [nSamples x nChannels] single, microvolts (AUX: volts); row k
           is at t = (k-1)/FS
    FS     its rate, Hz
    META   table, one row per column of Y: label, channel (1-based column
           of the signal), shank, x, y (probe position of that amplifier
           channel, um; NaN when unknown; AUX has none), units ("uV" |
           "V")
  CH lists 1-based columns of the signal ([] = all).

  The whole signal is read once per dataset (a MUA at 2 kHz x 64 channels
  x 1 h is ~1.8 GB in single), so load one signal at a time and clear the
  outputs' cache between datasets (EphysAnalysisRunner does).

  Errors: selectChannels:NoSignal, selectChannels:BadChannels.

  See also loadAnalysisSource, evokedPotential, DatasetOutputs.
```

</details>

### spikePSTH

```matlab
R = spikePSTH(spikeTimes, E, opts)
```

Peri-event time histograms of spike trains, per group.

Source: [analysis/spikePSTH.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/spikePSTH.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `spikeTimes` |  | *(required)* |  |
| `E` | `table` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Window` | `(1,2) double` | `[-0.2 0.5]` |  |
| `BinSec` | `(1,1) double` | `0.01` | `mustBePositive` |
| `SmoothSec` | `(1,1) double` | `0` | `mustBeNonnegative` |
| `Baseline` | `double` | `[]` |  |
| `BaselineMode` | `(1,1) string` | `"none"` | `mustBeMember(opts.BaselineMode, ["none" "subtract" "zscore" "percent"])` |
| `MaskAfterStop` | `(1,1) logical` | `false` |  |
| `Raster` | `(1,1) logical` | `true` |  |
| `Groups` |  | `[]` |  |
| `Meta` |  | `[]` |  |
| `Labels` | `(1,:) string` | `string.empty(1,0)` |  |

<details><summary>Help text</summary>

```text
  R = spikePSTH(ST, E, Name=Value) bins the spike trains ST ({nUnits x 1}
  of spike times in s, or one vector) around the epochs of E (epochTable:
  t0, t1, groupIndex, group) and averages them per group. Pure: no I/O,
  no graphics. (Named spikePSTH so it does not shadow Chronux's psth.)

  Options
    Window         [pre post] s around t0 (default [-0.2 0.5])
    BinSec         bin width, s (default 0.01). Bins are half-open [a, b)
                   from Window(1); a spike exactly at t0 + Window(2) is not
                   counted. When the window is not a whole number of bins
                   it is cut to the last whole bin
    SmoothSec      Gaussian SD, s, applied to each epoch's rate before
                   averaging (0 = none; renormalized at the edges)
    Baseline       [b0 b1] s around t0 whose rate is the baseline (spikes
                   in [t0+b0, t0+b1), counted directly, so it may lie
                   outside Window)
    BaselineMode   "none" (default) | "subtract" (rate - baseline) |
                   "zscore" ((rate - mean) / SD over the group's epochs) |
                   "percent" (100 (rate - mean) / mean)
    MaskAfterStop  drop each epoch's bins from its stop event t1 on (the
                   mean then covers only the epochs still going)
    Raster         keep every spike's time for rasters (default true)
    Groups         the groups table from epochTable (labels, colours);
                   default: built from E.groupIndex / E.group
    Meta           unit table (selectUnits); its label names the units
    Labels         unit labels (default Meta.label, else "u1", ...)

  R fields: kind "psth", t (bin centres, column), edges, rate / sem / count
  [nBins x nUnits x nGroups] (rate and sem in spikes/s or the baseline
  unit; count = spikes summed over the epochs), nEpochs [nGroups x 1],
  raster (1 x nUnits struct: times relative to t0, epoch = row of E,
  group), epochGroup / epochStop [nEpochs x 1] (group and t1 - t0 of
  every epoch), stopMean [nGroups x 1] mean t1 - t0, baselineRate / baselineSD
  [nUnits x nGroups], groups, labels, meta, n (= nEpochs), units, params,
  created.

  See also epochTable, selectUnits, firingRate, renderPSTH, renderRaster.
```

</details>

### firingRate

```matlab
R = firingRate(spikeTimes, E, opts)
```

Firing rate of each unit in each epoch window, and per group.

Source: [analysis/firingRate.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/firingRate.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `spikeTimes` |  | *(required)* |  |
| `E` | `table` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Baseline` | `double` | `[]` |  |
| `Normalize` | `(1,1) string` | `"none"` | `mustBeMember(opts.Normalize, ["none" "subtract" "ratio" "zscore"])` |
| `Groups` |  | `[]` |  |
| `Meta` |  | `[]` |  |
| `Labels` | `(1,:) string` | `string.empty(1,0)` |  |

<details><summary>Help text</summary>

```text
  R = firingRate(ST, E, Name=Value) counts the spikes of every train in ST
  ({nUnits x 1} spike times, s) inside each epoch window of E (epochTable:
  [tStart, tStop), so "between" epochs have their own lengths) and
  divides by the window's length. Pure: no I/O, no graphics.

  Options
    Baseline    [b0 b1] s around t0: the baseline window of each epoch
                ([] = none)
    Normalize   "none" (default) | "subtract" (rate - that epoch's
                baseline rate) | "ratio" (rate / the unit's mean baseline
                rate) | "zscore" ((rate - mean baseline) / SD of the
                baseline over all epochs)
    Groups, Meta, Labels   as in spikePSTH

  R fields: kind "rate", rate / count [nEpochs x nUnits] (rate after
  Normalize, count raw), rawRate, duration [nEpochs x 1], baseline
  [nEpochs x nUnits] (baseline rate per epoch, NaN without Baseline),
  meanRate / sem / median [nUnits x nGroups], baselineRate [nUnits x
  nGroups], epochIndex (E.epoch), groupIndex, groups, labels, meta, n
  (epochs per group), units, params, created.

  See also epochTable, selectUnits, tuningCurve, renderRates.
```

</details>

### tuningCurve

```matlab
R = tuningCurve(rates, x, opts)
```

Rate against a trial parameter, one curve per series.

Source: [analysis/tuningCurve.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/tuningCurve.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `rates` |  | *(required)* | `mustBeNumeric` |
| `x` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Series` |  | `[]` |  |
| `Param` | `(1,1) string` | `"x"` |  |
| `SeriesParam` | `(1,1) string` | `""` |  |
| `Meta` |  | `[]` |  |
| `Labels` | `(1,:) string` | `string.empty(1,0)` |  |
| `Units` | `(1,1) string` | `"spikes/s"` |  |

<details><summary>Help text</summary>

```text
  R = tuningCurve(RATES, X, Name=Value) averages RATES ([nEpochs x nUnits],
  e.g. firingRate's rate) over the epochs sharing each value of X
  ([nEpochs x 1], numeric or text, e.g. the Depth of each epoch's trial).
  Pure: no I/O, no graphics.

  Options
    Series        [nEpochs x 1] a second parameter: one curve per value
                  ([] = one curve)
    Param         name of X (axis label)
    SeriesParam   name of Series (legend)
    Meta, Labels  unit table / labels as in spikePSTH
    Units         unit of RATES (default "spikes/s")

  Epochs whose X (or Series) is missing are left out. R fields: kind
  "tuning", x (sorted unique values: numeric ascending, text
  alphabetical), xIsNumeric, series (labels), seriesValues, mean / sem
  [nX x nUnits x nSeries], n [nX x nSeries], groups (one row per series:
  index, label, color), param, seriesParam, labels, meta, units, params,
  created.

  See also firingRate, epochTable, renderTuning.
```

</details>

### evokedPotential

```matlab
R = evokedPotential(Y, fs, E, opts)
```

Event-locked average of continuous channels, per group.

Source: [analysis/evokedPotential.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/evokedPotential.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `Y` |  | *(required)* | `mustBeNumeric` |
| `fs` | `(1,1) double` | *(required)* | `mustBePositive` |
| `E` | `table` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Window` | `(1,2) double` | `[-0.1 0.5]` |  |
| `Channels` | `(1,:) double` | `[]` |  |
| `Labels` | `(1,:) string` | `string.empty(1,0)` |  |
| `Baseline` | `double` | `[]` |  |
| `Detrend` | `(1,1) logical` | `false` |  |
| `Incomplete` | `(1,1) string` | `"drop"` | `mustBeMember(opts.Incomplete, ["drop" "nan"])` |
| `KeepEpochs` | `(1,1) logical` | `false` |  |
| `Groups` |  | `[]` |  |
| `Meta` |  | `[]` |  |
| `Units` | `(1,1) string` | `"uV"` |  |

<details><summary>Help text</summary>

```text
  R = evokedPotential(Y, FS, E, Name=Value) cuts every epoch of E
  (epochTable) out of the signal Y ([nSamples x nChan], row k at
  t = (k-1)/FS) and averages them per group. Pure: no I/O, no graphics.

  Epoch e covers rows round(t0(e) * FS) + (s0:s1) with s0 = round(pre*FS)
  and s1 = round(post*FS): the "event" onset rule of
  ChronuxDataset.trials and the pairing's TrialOnsetSample_<SIG>, under
  which a digital-event time t = row/Fs maps back to the sample that
  produced it. R.t = (s0:s1)'/FS.

  Options
    Window      [pre post] s (default [-0.1 0.5])
    Channels    columns of Y to use (default all)
    Labels      one label per used channel
    Baseline    [b0 b1] s: subtract each epoch's mean over this span
                (per channel); [] = none
    Detrend     remove each epoch's linear trend (per channel) first
    Incomplete  "drop" (default): drop epochs that leave the signal or
                hold non-finite samples; "nan": keep them, NaN outside
                (the average then ignores the missing samples)
    KeepEpochs  keep the epochs in R.data [nTime x nChan x nKept] (single)
    Groups      groups table (epochTable); default from E
    Meta        channel table (selectChannels)
    Units       unit of Y (default "uV")

  R fields: kind "evoked", t, mean / sem [nTime x nChan x nGroups],
  nEpochs [nGroups x 1] (kept), data, channels, labels, fs, units,
  sampleOffsets [s0 s1], onsetRule "event", keptEpochs (rows of E),
  droppedEdge, droppedNonFinite, groups, meta, n (= nEpochs), params,
  created.

  See also epochTable, selectChannels, renderEvoked, renderHeatmap.
```

</details>

### unitCorrelation

```matlab
R = unitCorrelation(spikeTimes, E, opts)
```

Correlation of every pair of units' per-epoch responses, per group.

Source: [analysis/unitCorrelation.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/unitCorrelation.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `spikeTimes` |  | *(required)* |  |
| `E` | `table` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Metric` | `(1,1) string` | `"mean"` | `mustBeMember(opts.Metric, ["mean" "peak"])` |
| `Type` | `(1,1) string` | `"pearson"` | `mustBeMember(opts.Type, ["pearson" "spearman"])` |
| `BinSec` | `(1,1) double` | `0.01` | `mustBePositive` |
| `SmoothSec` | `(1,1) double` | `0` | `mustBeNonnegative` |
| `Baseline` | `double` | `[]` |  |
| `BaselineMode` | `(1,1) string` | `"none"` | `mustBeMember(opts.BaselineMode, ["none" "subtract"])` |
| `Groups` |  | `[]` |  |
| `Meta` |  | `[]` |  |
| `Labels` | `(1,:) string` | `string.empty(1,0)` |  |

<details><summary>Help text</summary>

```text
  R = unitCorrelation(ST, E, Name=Value) measures each unit's response in
  every epoch window of E (epochTable: [tStart, tStop), so "between"
  epochs have their own lengths) and correlates the units pairwise over
  the epochs of each group: an [nUnits x nUnits] matrix per group (the
  trial-to-trial covariation of the units' responses). ST is {nUnits x 1}
  spike times, s. Pure: no I/O, no graphics.

  Options
    Metric         "mean" (default): spikes in the window / its length |
                   "peak": the largest binned rate in the window (bins of
                   BinSec from tStart, smoothed by SmoothSec; a bin that
                   runs past tStop is not used)
    Type           "pearson" (default) | "spearman" (Pearson of the ranks,
                   ties averaged)
    BinSec         bin width for "peak", s (default 0.01)
    SmoothSec      Gaussian SD for "peak", s (0 = none, the default)
    Baseline       [b0 b1] s around t0: the baseline window of each epoch
    BaselineMode   "none" (default) | "subtract" (each epoch's response
                   minus its own baseline rate; scaling a unit's
                   responses would not change a correlation)
    Groups, Meta, Labels   as in spikePSTH

  An epoch whose response is not finite (a window shorter than one bin)
  is left out of its group. A unit whose responses do not vary has NaN
  correlations; so does every pair of a group with fewer than 3 epochs.

  R fields: kind "corrmap", r / p [nUnits x nUnits x nGroups] (p: two-sided,
  from t = r sqrt((n-2) / (1-r^2)) with n-2 degrees of freedom; for
  Spearman an approximation), meanR [nGroups x 1] (mean over the pairs),
  nEpochs [nGroups x 1] (epochs used), response [nEpochs x nUnits] (after
  BaselineMode), epochIndex (E.epoch), groupIndex, groups, labels, meta,
  n (= nEpochs), metric, type, units (of the response), params, created.

  See also epochTable, selectUnits, firingRate, spikePSTH, renderCorrMap.
```

</details>

### unitSummary

```matlab
T = unitSummary(src, opts)
```

Spike counts and mean rates of a dataset's units or channels.

Source: [analysis/unitSummary.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/unitSummary.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Source` | `(1,1) string` | `"units"` | `mustBeMember(opts.Source, ["units" "detected"])` |
| `Units` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  T = unitSummary(SRC, Source="units", Units=USEL) returns one row per
  sorted unit ("units") or detection channel ("detected") of the dataset
  SRC (loadAnalysisSource), chosen by the unit selection USEL (see
  selectUnits): label, class, channel, shank, x, y, nSpikes and rateHz =
  nSpikes / SRC.durationSec -- the recording's length, not the time of
  the last spike (NaN when the duration is unknown).

  See also selectUnits, probeMapValues, reportSummaryTables.
```

</details>

### probeMapValues

```matlab
R = probeMapValues(T, probe, opts)
```

One value per probe site, ready for renderProbeMap.

Source: [analysis/probeMapValues.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/probeMapValues.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `T` | `table` | *(required)* |  |
| `probe` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Value` | `(1,1) string` | `"rate"` | `mustBeMember(opts.Value, ["rate" "nSpikes" "nUnits"])` |

<details><summary>Help text</summary>

```text
  R = probeMapValues(T, PROBE, Value="rate") spreads the unitSummary table
  T over the sites of the probe map PROBE (chanMap 0-based, xc, yc,
  kcoords): each site takes the rows of T on its recording channel
  (chanMap + 1) and shows
    "rate"     the summed rate, Hz (NaN where T has no row)
    "nSpikes"  the summed spike count (NaN where T has no row)
    "nUnits"   how many rows (units) sit there (0 where none)

  R fields: kind "probemap", channel, x, y, shank (one per site), value,
  valueName, units ("Hz" | "spikes" | "units"), unitX / unitY (T.x / T.y,
  the units' own positions), table (T), labels (site labels "ch<N>"),
  groups (one "all" row), n (rows of T), params, created.
  Error: probeMapValues:NoProbe.

  See also unitSummary, renderProbeMap.
```

</details>

### renderPlot

```matlab
h = renderPlot(R, spec, target, opts)
```

Draw a computed result the way its plot spec says.

Source: [analysis/renderPlot.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/renderPlot.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `R` | `(1,1) struct` | *(required)* |  |
| `spec` |  | *(required)* |  |
| `target` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Page` | `(1,1) double` | `1` | `mustBePositive, mustBeInteger` |

<details><summary>Help text</summary>

```text
  H = renderPlot(R, SPEC, TARGET, Page=P) dispatches on SPEC.kind (a plot
  entry, e.g. from EphysAnalysisConfig.plotFor; [] = the defaults for
  R.kind) to renderPSTH, renderRaster, renderEvoked, renderRates,
  renderTuning, renderHeatmap, renderProbeMap or renderCorrMap, with SPEC.style, the
  layout, and page P of a grid (plotPageCount pages). TARGET is an axes,
  uiaxes, figure, uifigure, panel, tab, grid layout or tiled layout: the
  app draws its previews into a panel, the runner into an invisible
  classic figure (newExportFigure). It adds a title -- SPEC.title, else
  "<Kind>: <line> <edge> (<n> epochs)" -- with the dataset and page as a
  subtitle.

  H: what the renderer returned plus title (the text used) and page.

  See also plotPageCount, plotCaption, EphysAnalysisRunner.renderPlotFigures.
```

</details>

### renderPSTH

```matlab
h = renderPSTH(R, target, opts)
```

Draw a spikePSTH result: rate traces per group, with rasters.

Source: [analysis/renderPSTH.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/renderPSTH.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `R` | `(1,1) struct` | *(required)* |  |
| `target` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Layout` | `(1,1) string` | `"grid"` | `mustBeMember(opts.Layout, ["grid" "overlay"])` |
| `WithRaster` | `(1,1) logical` | `true` |  |
| `HistStyle` | `(1,1) string` | `"bar"` | `mustBeMember(opts.HistStyle, ["bar" "line"])` |
| `Page` | `(1,1) double` | `1` | `mustBePositive, mustBeInteger` |
| `Style` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  H = renderPSTH(R, TARGET, Name=Value) draws into TARGET: an axes or
  uiaxes (one panel: the first unit of the page, no raster), or a figure,
  uifigure, panel, tab, grid layout or tiled layout (a tiled layout of
  panels is made inside). Renderers never create figures.

  Options
    Layout      "grid" (default): one tile per unit, groups overlaid;
                "overlay": one panel with the mean over units (+/- SEM
                across units); a single unit is shown as itself
    WithRaster  a raster above each rate panel (default true; grid, or
                overlay of one unit)
    HistStyle   "bar" (default): one bar per bin (half-transparent when
                several groups overlap); "line": a trace through the bin
                centres. SEM is a band behind either
    Page       page of units in grid layout (MaxTiles per page)
    Style       EphysAnalysisConfig.defaults("Style") fields (LineWidth,
                ShowSEM, ShowStop, ShowZeroLine, Colormap, FontSize, XLim,
                YLim, Grid, Legend, MaxTiles)

  H: layout (tiled layout or []), axes (rate panels), rasterAxes.

  See also spikePSTH, renderRaster, renderPlot.
```

</details>

### renderRaster

```matlab
h = renderRaster(R, target, opts)
```

Draw the spike rasters of a spikePSTH result, one tile per unit.

Source: [analysis/renderRaster.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/renderRaster.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `R` | `(1,1) struct` | *(required)* |  |
| `target` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Page` | `(1,1) double` | `1` | `mustBePositive, mustBeInteger` |
| `Style` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  H = renderRaster(R, TARGET, Page=, Style=) draws one raster per unit of
  the page (MaxTiles per page): epochs as rows, sorted by group then time,
  each group on a pale band of its colour; all ticks of a tile are one
  line object. An axes TARGET gets the first unit of the page.

  H: layout (tiled layout or []), axes.

  See also spikePSTH, renderPSTH, renderPlot.
```

</details>

### renderRates

```matlab
h = renderRates(R, target, opts)
```

Draw a firingRate result: rate per unit and group.

Source: [analysis/renderRates.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/renderRates.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `R` | `(1,1) struct` | *(required)* |  |
| `target` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Layout` | `(1,1) string` | `"bar"` | `mustBeMember(opts.Layout, ["bar" "box" "points"])` |
| `Style` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  H = renderRates(R, TARGET, Layout=, Style=) draws one panel, units along
  x (top of the probe first: probe y, else channel), groups side by side
  in their colours.

  Layout
    "bar"     (default) mean +/- SEM over each group's epochs
    "box"     box plot of the epochs' rates
    "points"  every epoch's rate as a dot (a fixed, repeatable jitter)
              with the mean as a bar

  H: layout (tiled layout or []), axes.

  See also firingRate, renderTuning, renderPlot.
```

</details>

### renderHeatmap

```matlab
h = renderHeatmap(R, target, opts)
```

Units or channels by time, one tile per group.

Source: [analysis/renderHeatmap.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/renderHeatmap.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `R` | `(1,1) struct` | *(required)* |  |
| `target` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Order` | `(1,1) string` | `"depth"` | `mustBeMember(opts.Order, ["depth" "channel" "peak"])` |
| `Style` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  H = renderHeatmap(R, TARGET, Order=, Style=) draws a spikePSTH result
  (rows = units, rate) or an evokedPotential result (rows = channels, mean)
  as an image per group, on one colour scale (Style.CLim, else the range
  of every tile) with Style.HeatColormap ("" = parula).

  Order
    "depth"    (default) top of the probe first (probe y, else channel)
    "channel"  by channel
    "peak"     by the time of each row's maximum (over the groups' mean)

  H: layout (tiled layout or []), axes, colorbar.

  See also spikePSTH, evokedPotential, renderPlot.
```

</details>

### renderTuning

```matlab
h = renderTuning(R, target, opts)
```

Draw a tuningCurve result: rate against the parameter.

Source: [analysis/renderTuning.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/renderTuning.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `R` | `(1,1) struct` | *(required)* |  |
| `target` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Layout` | `(1,1) string` | `"grid"` | `mustBeMember(opts.Layout, ["grid" "overlay"])` |
| `Page` | `(1,1) double` | `1` | `mustBePositive, mustBeInteger` |
| `Style` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  H = renderTuning(R, TARGET, Layout=, Page=, Style=)

  Layout
    "grid"     (default) one tile per unit (MaxTiles per page), one curve
               per series, mean +/- SEM over the epochs of each value
    "overlay"  one panel: the mean over units, +/- SEM across units
  A text parameter is spaced evenly with its values as tick labels.

  H: layout (tiled layout or []), axes.

  See also tuningCurve, renderRates, renderPlot.
```

</details>

### renderEvoked

```matlab
h = renderEvoked(R, target, opts)
```

Draw an evokedPotential result.

Source: [analysis/renderEvoked.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/renderEvoked.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `R` | `(1,1) struct` | *(required)* |  |
| `target` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Layout` | `(1,1) string` | `"stack"` | `mustBeMember(opts.Layout, ["stack" "butterfly" "grid"])` |
| `Page` | `(1,1) double` | `1` | `mustBePositive, mustBeInteger` |
| `Style` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  H = renderEvoked(R, TARGET, Name=Value)

  Options
    Layout  "stack" (default): one panel, channels stacked top of the probe
            first (probe y, else channel order), groups in their colours;
            "butterfly": one tile per group, every channel overlaid,
            coloured by depth; "grid": one tile per channel (MaxTiles per
            page), groups overlaid with SEM bands
    Page    page of channels in grid layout
    Style   EphysAnalysisConfig.defaults("Style") fields; StackSpacing
            (NaN = 1.2 x the 90th percentile of the channels' ranges)

  An axes TARGET gets the stack (or the first tile of the other layouts).
  H: layout (tiled layout or []), axes, spacing (stack).

  See also evokedPotential, renderHeatmap, renderPlot.
```

</details>

### renderProbeMap

```matlab
h = renderProbeMap(values, probe, target, opts)
```

Draw one value per channel on the probe's sites.

Source: [analysis/renderProbeMap.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/renderProbeMap.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `values` |  | *(required)* |  |
| `probe` |  | *(required)* |  |
| `target` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Title` | `(1,1) string` | `""` |  |
| `ValueName` | `(1,1) string` | `""` |  |
| `SiteLabels` |  | `[]` |  |
| `Style` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  H = renderProbeMap(VALUES, PROBE, TARGET, Name=Value) colours every site
  of the probe map PROBE (chanMap 0-based, xc, yc, kcoords) by VALUES, one
  tile per shank on one colour scale. VALUES is either a numeric vector
  indexed by 1-based recording channel, or a probeMapValues result (then
  PROBE may be []; its units' own positions are drawn as black dots).
  Sites without a value are open grey squares.

  Options
    Title       text over the tiles
    ValueName   colour-bar label (default the result's units, else "value")
    SiteLabels  write the channel number next to each site (default: when
                a shank has at most 64 sites)
    Style       EphysAnalysisConfig.defaults("Style") fields (HeatColormap,
                CLim, FontSize)

  H: layout (tiled layout or []), axes, colorbar.

  See also probeMapValues, unitSummary, renderPlot.
```

</details>

### renderCorrMap

```matlab
h = renderCorrMap(R, target, opts)
```

Unit-by-unit correlation matrices, one tile per group.

Source: [analysis/renderCorrMap.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/renderCorrMap.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `R` | `(1,1) struct` | *(required)* |  |
| `target` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Order` | `(1,1) string` | `"depth"` | `mustBeMember(opts.Order, ["depth" "channel"])` |
| `Style` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  H = renderCorrMap(R, TARGET, Order=, Style=) draws a unitCorrelation
  result as a square image per group on one colour scale (Style.CLim,
  else [-1 1]) with Style.HeatColormap ("" = blueWhiteRed). Each tile's
  title gives its group, the epochs used and the mean pairwise r.

  Order
    "depth"    (default) top of the probe first (probe y, else channel)
    "channel"  by channel

  H: layout (tiled layout or []), axes, colorbar.

  See also unitCorrelation, renderHeatmap, renderPlot.
```

</details>

### plotCaption

```matlab
txt = plotCaption(spec, R)
```

One sentence saying what a plot shows and how it was made.

Source: [analysis/plotCaption.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/plotCaption.m)

<details><summary>Help text</summary>

```text
  TXT = plotCaption(SPEC, R) describes the plot SPEC (from plotFor) and its
  result R (computePlot / the compute functions, with R.epochs), e.g.
    "PSTH, Stim onset, first per trial; window [-0.2 0.8] s; bins 10 ms,
     smooth 20 ms; trials: PairingFlag ok & Hit; groups by Depth
     (n = 4, 5); 12 sorted units (su, mua)"
  The reports print it under each figure.

  See also renderPlot, writeHtmlReport, writePdfReport.
```

</details>

### plotSkipReason

```matlab
reason = plotSkipReason(src, spec)
```

Why a plot cannot be drawn for a dataset ("" = it can).

Source: [analysis/plotSkipReason.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/plotSkipReason.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `spec` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  REASON = plotSkipReason(SRC, SPEC) checks what the plot SPEC (plotFor)
  needs against what loadAnalysisSource found in SRC: "disabled", "no
  sorted units", "no detected spikes", "no <SIGNAL> extract", "no probe
  map", "no paired trials" (trial scope, "Trial", a selection that filters
  or groups trials, or a tuning plot), "no line X" (the aligned or stop
  line), "no trial parameter X". A plot that passes may still fail when it
  runs (e.g. no event survives the selection).

  See also EphysAnalysisRunner.plan, EphysAnalysisRunner.runDataset.
```

</details>

### plotPageCount

```matlab
n = plotPageCount(R, spec)
```

How many pages renderPlot draws a result on.

Source: [analysis/plotPageCount.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/plotPageCount.m)

<details><summary>Help text</summary>

```text
  N = plotPageCount(R, SPEC): grids of units (psth "grid", raster, tuning
  "grid") and of channels (evoked "grid") hold Style.MaxTiles tiles per
  page; every other plot is one page.

  See also renderPlot, EphysAnalysisRunner.renderPlotFigures.
```

</details>

### plotFileName

```matlab
f = plotFileName(pattern, name, spec, R, page, nPages)
```

The file name (no extension) of one page of an exported plot.

Source: [analysis/plotFileName.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/plotFileName.m)

<details><summary>Help text</summary>

```text
  F = plotFileName(PATTERN, NAME, SPEC, R, PAGE, NPAGES) fills
  Export.FilenamePattern (figureFileName) with Name = NAME (the dataset),
  Plot = SPEC.id, Kind = SPEC.kind, Group = "all", Unit = the first unit on
  the page of a paged psth / raster / tuning grid ("all" otherwise), Index =
  PAGE and Date = today, and appends "_p<PAGE>" when NPAGES > 1 and the
  pattern names neither {Index} nor {Unit}, so pages never overwrite each
  other.

  See also figureFileName, exportFigure, EphysAnalysisRunner.runDataset.
```

</details>

### blueWhiteRed

```matlab
c = blueWhiteRed(n)
```

Diverging colormap: blue through white to red.

Source: [analysis/blueWhiteRed.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/blueWhiteRed.m)

<details><summary>Help text</summary>

```text
  C = blueWhiteRed(N) is an N x 3 colormap (default: the current figure's
  colormap length, else 256) for values centred on zero, such as
  correlations on [-1 1]: the default colours of renderCorrMap.

  See also renderCorrMap, colormap.
```

</details>

### newExportFigure

```matlab
fig = newExportFigure(exportSection)
```

An invisible classic figure of the export size, to render into.

Source: [analysis/newExportFigure.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/newExportFigure.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `exportSection` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  FIG = newExportFigure(EXPORT) makes figure('Visible', 'off') with a white
  background, EXPORT.FigureSizeCm ([width height] cm; the Export section
  of an EphysAnalysisConfig, or any struct with that field; default
  [18 12]) and paper size to match. Always a classic figure, never a
  uifigure: EPS and SVG export, and print, need one. Close it when done.

  See also exportFigure, renderPlot, EphysAnalysisRunner.renderPlotFigures.
```

</details>

### exportFigure

```matlab
files = exportFigure(fig, fileBase, opts)
```

Write a figure as PNG, EPS, SVG and / or PDF.

Source: [analysis/exportFigure.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/exportFigure.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `fig` | `(1,1) matlab.ui.Figure` | *(required)* |  |
| `fileBase` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Format` | `(1,:) string` | `"png"` |  |
| `Dpi` | `(1,1) double` | `150` | `mustBePositive` |
| `Append` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  FILES = exportFigure(FIG, FILEBASE, Format=["png" "svg"], Dpi=150)
  writes FILEBASE + "." + format for each format and returns the paths
  written (the folder is created):
    png  exportgraphics(..., Resolution=Dpi)
    pdf  exportgraphics(..., ContentType="vector", Append=Append)
    eps  exportgraphics(..., ContentType="vector")
    svg  print(..., "-dsvg", "-vector")
  FIG should be a classic figure (newExportFigure); before R2025a a
  uifigure raises exportFigure:UIFigure (R2025a exports both alike). An
  unknown format raises exportFigure:BadFormat before anything is written.

  Options: Format, Dpi, Append (PDF only: add a page to an existing file).

  See also newExportFigure, figureFileName, writePdfReport.
```

</details>

### figureFileName

```matlab
name = figureFileName(pattern, tokens, opts)
```

Fill the {Token} placeholders of a file-name or folder pattern.

Source: [analysis/figureFileName.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureFileName.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `pattern` | `(1,1) string` | *(required)* |  |
| `tokens` | `(1,1) struct` | `struct()` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Kind` | `(1,1) string` | `"file"` | `mustBeMember(opts.Kind, ["file" "folder"])` |

<details><summary>Help text</summary>

```text
  NAME = figureFileName(PATTERN, TOKENS) replaces each {Token} of PATTERN
  by TOKENS.(Token) (text or a number) for a figure's file name (no
  extension): tokens Name (dataset), Plot (plot id), Kind, Group, Unit,
  Index (page) and Date (default: today, yyyyMMdd). Each value has every
  character outside [A-Za-z0-9_-.] replaced by "_", e.g.
    figureFileName("{Name}_{Plot}_{Index}", struct('Name', "SYNTH-01_260918_101500", ...
        'Plot', "psth_stim", 'Index', 2))   % "SYNTH-01_260918_101500_psth_stim_2"

  NAME = figureFileName(PATTERN, TOKENS, Kind="folder") fills a folder
  pattern instead: tokens OutputFolder (the dataset's output folder),
  OutputRoot, Root, Name and Date; path values are used as they are.

  Errors: figureFileName:UnknownToken (a token this kind does not have),
  figureFileName:MissingToken (no value given), figureFileName:BadPattern
  (an unmatched brace, or a file name holding \ / : * ? " < > |).

  See also exportFigure, EphysAnalysisConfig.validate.
```

</details>

### newAnalysisReport

```matlab
report = newAnalysisReport(opts)
```

An empty report to collect datasets and figures into.

Source: [analysis/newAnalysisReport.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/newAnalysisReport.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Title` | `(1,1) string` | `"Analysis report"` |  |
| `Config` |  | `struct()` |  |
| `Export` |  | `struct()` |  |
| `Options` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  REPORT = newAnalysisReport(Title=, Config=, Export=, Options=) starts
  the struct that addReportDataset / addReportFigure fill and
  writeHtmlReport / writePdfReport write:
    title     the report's title
    created   when it was started
    config    the config as a plain struct (EphysAnalysisConfig.toStruct),
              printed at the end when Options.IncludeConfig
    options   the Report section (Format, EmbedFormat, Dpi, Include*)
    export    the Export section (FigureSizeCm sizes the figures)
    datasets  struct array: name, key, folder, summary, entries

  See also addReportDataset, addReportFigure, writeHtmlReport,
  writePdfReport, EphysAnalysisRunner.
```

</details>

### addReportDataset

```matlab
report = addReportDataset(report, src)
```

Start a dataset's section of a report.

Source: [analysis/addReportDataset.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/addReportDataset.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `report` | `(1,1) struct` | *(required)* |  |
| `src` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  REPORT = addReportDataset(REPORT, SRC) appends the dataset SRC
  (loadAnalysisSource) with its summary tables (reportSummaryTables, when
  the report's IncludeSummary is on). Figures added next with
  addReportFigure go into this section.

  See also newAnalysisReport, addReportFigure, reportSummaryTables.
```

</details>

### addReportFigure

```matlab
report = addReportFigure(report, spec, R, opts)
```

Add one plot to the current dataset of a report.

Source: [analysis/addReportFigure.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/addReportFigure.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `report` | `(1,1) struct` | *(required)* |  |
| `spec` | `(1,1) struct` | *(required)* |  |
| `R` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Files` | `(1,:) string` | `string.empty(1,0)` |  |
| `Status` | `(1,1) string` | `"done"` |  |
| `Message` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  REPORT = addReportFigure(REPORT, SPEC, R, Files=F) adds the plot SPEC
  (plotFor) and its result R to the last dataset added with
  addReportDataset, with its caption (plotCaption) and the figure files
  exported for it (F, linked from the HTML report).

  A report written only as HTML keeps the rendered images (at the
  report's Dpi, in its EmbedFormat) and drops R, so a run over many
  datasets does not hold every result; a PDF report keeps R to draw it
  again as vector pages.

  REPORT = addReportFigure(REPORT, SPEC, [], Status="error", Message=M)
  records a plot that could not be drawn (listed in the report).

  See also newAnalysisReport, writeHtmlReport, writePdfReport.
```

</details>

### reportSummaryTables

```matlab
S = reportSummaryTables(src)
```

The tables a report shows at the top of a dataset.

Source: [analysis/reportSummaryTables.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/reportSummaryTables.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  S = reportSummaryTables(SRC) for a dataset SRC (loadAnalysisSource):
    recording  Field / Value: name, key, folder, rate, duration, subject,
               session start, probe, signals, units, detections, pairing
    lines      the digital lines (SRC.lines)
    trials     Trials / Count: all, paired "ok", each response word, each
               PairingFlag (empty without behavior)
    units      Class / Shank / Units / Spikes: sorted units by class and
               shank (empty without units)
    topRates   the ten highest-rate units (else detection channels):
               label, class, channel, shank, nSpikes, rateHz
  A table that cannot be made (no units, no behavior) is empty.

  See also addReportDataset, unitSummary, writeHtmlReport.
```

</details>

### writeHtmlReport

```matlab
file = writeHtmlReport(report, file, opts)
```

Write a report as one self-contained HTML file.

Source: [analysis/writeHtmlReport.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/writeHtmlReport.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `report` | `(1,1) struct` | *(required)* |  |
| `file` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `EmbedFormat` | `(1,1) string` | `""` |  |
| `Dpi` | `(1,1) double` | `NaN` |  |

<details><summary>Help text</summary>

```text
  FILE = writeHtmlReport(REPORT, FILE) writes the report built with
  newAnalysisReport / addReportDataset / addReportFigure: a title, a table
  of contents, then one section per dataset with its summary tables
  (IncludeSummary) and every plot -- its pages embedded as PNG
  (data:image/png;base64) or inline SVG, its caption, the parameters it
  was drawn with (IncludeParameters, folded) and links to its exported
  files -- and the config JSON at the end (IncludeConfig, folded). No
  file beside it is needed; opening it needs only a browser.

  Options: EmbedFormat ("png" | "svg"; default the report's), Dpi (PNG
  resolution; default the report's). Plots whose images were rendered
  when they were added (an HTML-only report) are used as they are.

  See also writePdfReport, newAnalysisReport, EphysAnalysisRunner.run.
```

</details>

### writePdfReport

```matlab
file = writePdfReport(report, file, opts)
```

Write a report as one multi-page PDF.

Source: [analysis/writePdfReport.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/writePdfReport.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `report` | `(1,1) struct` | *(required)* |  |
| `file` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Dpi` | `(1,1) double` | `NaN` | #ok&lt;INUSA&gt; |

<details><summary>Help text</summary>

```text
  FILE = writePdfReport(REPORT, FILE) writes a title page (the report's
  title, when it was made, its datasets and plots), then for each dataset
  a summary page (IncludeSummary) and every plot drawn again with
  renderPlot as vector pages (every page of a paged grid), appended with
  exportgraphics(..., Append=true). No Report Generator is needed. Plots
  that failed are listed on their dataset's summary page. A report built
  for HTML only keeps no results to draw: build it with Format "pdf" or
  "both".

  Options: Dpi (only used for the raster parts exportgraphics may embed).

  See also writeHtmlReport, newAnalysisReport, exportFigure.
```

</details>

## Private helpers

| Helper | Folder | Description |
| --- | --- | --- |
| `[counts, rel, ep] = binCounts(s, t0, edges)` | `analysis/private` | Spike counts in bins around each event, and the raster. |
| `c = countBelow(s, x)` | `analysis/private` | Number of elements of sorted S strictly below each X. |
| `order = depthOrder(meta, n)` | `analysis/private` | Rows ordered top of the probe first: y descending, then channel. |
| `[X, inside] = epochSamples(Y, base, s0, s1)` | `analysis/private` | Cut one epoch of a signal, NaN where it leaves the recording. |
| `Y = gaussianSmooth(X, sigmaBins)` | `analysis/private` | Gaussian smoothing down the rows, renormalized at the edges. |
| `C = groupColors(values, ordinal)` | `analysis/private` | One RGB row per group. |
| `C = groupPalette(G, style)` | `analysis/private` | Group colours: G.color, or sampled from Style.Colormap. |
| `G = groupsFor(E, G)` | `analysis/private` | The groups table for epochs E: the one given, or one built from E. |
| `s = htmlEscape(s)` | `analysis/private` | Text made safe to put inside HTML (&amp; &lt; &gt; " '). |
| `h = htmlTable(T, cls)` | `analysis/private` | A table as an HTML &lt;table&gt; (numbers to 6 significant digits). |
| `F = makeAnalysisFixture(root, opts)` | `analysis/private` | A small synthetic project run through the pipeline (test data). |
| `[idx, nr, nc] = pageItems(n, page, maxTiles)` | `analysis/private` | The items on one page of a grid, and a near-square grid for them. |
| `[e, k] = pickEvents(iv, ref, origin, after)` | `analysis/private` | Apply an event reference to one set of intervals. |
| `spec = plotSpecFor(R, spec)` | `analysis/private` | A complete plot spec: the one given (normalized) or R.kind's defaults. |
| `[shank, x, y] = probeSites(probe, ch)` | `analysis/private` | Shank and site position of recording channels from a probe map. |
| `rasterInto(ax, R, u, style, colors)` | `analysis/private` | Draw unit U's raster from a spikePSTH result into AX. |
| `r = relativePath(fromFolder, file)` | `analysis/private` | FILE relative to FROMFOLDER, with "/" separators (for links). |
| `[tl, ax] = renderLayout(target, nr, nc)` | `analysis/private` | A fresh nr x nc tiled layout in TARGET, or TARGET itself. |
| `images = reportImages(R, spec, report)` | `analysis/private` | Every page of a plot rendered for the HTML report. |
| `semBand(ax, t, m, s, color)` | `analysis/private` | Shaded mean +/- SEM behind a trace (opaque, so vector exports stay vector). |
| `s = semOf(X, dim)` | `analysis/private` | Standard error of the mean along DIM, ignoring NaN (NaN when n &lt; 2). |
| `labels = shortUnitLabels(labels)` | `analysis/private` | Unit labels without the recording suffix they all share. |
| `styleAxes(ax, style)` | `analysis/private` | Font size, box, grid and axis limits from a Style struct. |
| `s = svgText(txt, prefix)` | `analysis/private` | SVG text ready to inline in HTML, its ids made unique. |
| `[fcn, names] = tableFilterFcn(expr, columns, opts)` | `analysis/private` | Compile a trial-filter expression into @(T) logical rows. |
| `labels = unitLabels(n, labels, meta)` | `analysis/private` | N labels: the ones given, else META.label, else "u1".."uN". |
