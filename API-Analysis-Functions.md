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
| Units and channels | `selectUnits`, `selectChannels`, `unitWaveforms` | spike trains of sorted units or detection channels, optionally only those meeting the quality criteria or responding to the event; one derived signal (LFP / MUA / SPIKE / AUX), some or all channels; each unit's waveform for a plot's waveform boxes |
| Compute | `spikePSTH`, `firingRate`, `tuningCurve`, `evokedPotential`, `unitCorrelation`, `unitSummary`, `probeMapValues` | the result structs the renderers draw. `spikePSTH` is not called `psth` so it does not shadow Chronux's |
| Response tests and auROC | `responseEpochs`, `responseStats`, `pAdjust`, `aurocCurves`, `aurocCall` | per unit: does it respond to the event (`signrank`), is the response tuned to a trial parameter (`kruskalwallis`), p values adjusted over the units (Benjamini-Hochberg, Holm, Bonferroni); the auROC of each unit's firing against its baseline over time, and which units are modulated up or down (the 95% CI cutoff of Macedo-Lima et al. 2024, a fixed threshold or a per-unit test). The tests need the Statistics and Machine Learning Toolbox |
| Population analysis | `populationAnalysis`, `populationSummary`, `renderPopulation`, `writePopulation` | every unit of every dataset of an analysis config in one table (PSTH, response tests, auROC called over the whole family with one pooled cutoff, tuning, quality metrics), summed up by subject, dataset, class, shank, depth or test outcome; its figures and CSV / JSON files |
| Renderers | `renderPlot` and `renderPSTH`, `renderRaster`, `renderRates`, `renderHeatmap`, `renderTuning`, `renderEvoked`, `renderProbeMap`, `renderCorrMap` | draw into an axes, figure, uifigure, panel, tab or layout. `renderPlot` dispatches on the plot kind, handles pages and the title, and applies the plot's remembered aesthetics |
| Plot helpers | `plotCaption`, `plotSkipReason`, `plotPageCount`, `plotFileName`, `blueWhiteRed` | a plot's caption, why it cannot be drawn on a dataset, how many pages it takes, a page's file name, the diverging colormap of `corrmap` |
| Figure export and reports | `newExportFigure`, `exportFigure`, `figureFileName`, `newAnalysisReport`, `addReportDataset`, `addReportFigure`, `reportSummaryTables`, `reportImage`, `reportPdfPage`, `writeHtmlReport`, `writePdfReport` | figure files (PNG, EPS, SVG, PDF) named from `{Token}` patterns, and one self-contained HTML report or one multi-page PDF report, joined from the pages the run drew (MATLAB's own PDFBox; no Report Generator) |

Which kinds of plot exist, and what each accepts, is `EphysAnalysisConfig.plotKinds()` ([API: EphysAnalysisConfig](API-EphysAnalysisConfig#sections)).

Two classes sit beside these functions and are not in the reference below: [`PlotAesthetics`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/PlotAesthetics.m) (the rules, role, group, property and value, that recolour or restyle what a renderer drew; the user's rules are preferences per plot kind, a plot's own are its `aesthetics` field) and [`PlotAestheticsDialog`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/PlotAestheticsDialog.m) (the window that a right-click on a drawn plot, **Edit aesthetics...**, opens). `help PlotAesthetics` lists their methods.

## Notes on individual functions

**`exportFigure`** wants a classic figure (`newExportFigure` makes an invisible one of the export size; a grid page grows taller when its rows need it, `Page=`). In R2025a a uifigure exports alike; earlier releases raise `exportFigure:UIFigure`. PNG bytes differ from run to run, so the tests compare figures pixel by pixel.

**`epochTable`** marks an epoch `complete` only when its window lies inside the recording and, for a `"between"` window, it has its stop event. With a restrictive selection in recording scope, events outside the kept trials are dropped. Epochs that touch an artifact period are dropped by default.

**`spikePSTH`** bins are half-open, `[a, b)` from the window start (a spike within 1e-9 s of a bin edge counts in the bin that starts there), and smoothing (`SmoothSec`, a Gaussian applied to each epoch's rate before averaging) is renormalized at the edges. With `BaselineMode="auroc"` its curves are auROCs on a 0-1 scale.

**`aurocCurves`** calls the units it measured; `Call=false` measures only, so the results of several datasets can be stacked and called together by `aurocCall`, which is what `populationAnalysis` does. A unit with no spike over a group's epochs has no auROC (NaN) and stays out of the cutoff.

**`pAdjust`** (Benjamini-Hochberg, Holm, Bonferroni) gives R's `p.adjust` results.

## Private helpers

`analysis/private/` holds the binning, smoothing and SEM helpers the compute functions share (`binCounts`, `countBelow`, `gaussianSmooth`, `semOf`, `semBand`, `epochSamples`, `pickEvents`, `groupsFor`, `aucOf`, `isAuroc`), the drawing helpers the renderers share (`renderLayout`, `rasterInto`, `waveformInset`, `styleAxes`, `tileTicks`, `cornerLabels`, `groupColors`, `groupPalette`, `probeSites`, `probeOrder`, `depthOrder`, `siteLabels`, `unitLabels`, `shortUnitLabels`, `gridItems`, `pageItems`, `plotSpecFor`, and `tagPart`, which names every part drawn for the aesthetics editor), the trial-filter compiler `tableFilterFcn`, the report helpers (`drawReportPages`, `htmlEscape`, `htmlTable`, `svgText`, `relativePath`) and `makeAnalysisFixture`, the test fixture. They are listed at the end of the reference; they are not part of the public API.

Tested by [`test_EphysAnalysisEpochs.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/test_EphysAnalysisEpochs.m) (events, selection, epochs, the response and auROC unit selections), [`test_EphysAnalysisCompute.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/test_EphysAnalysisCompute.m) (compute, render), [`test_EphysAnalysisRunner.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/test_EphysAnalysisRunner.m) (export, reports), [`test_ResponseStats.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/test_ResponseStats.m), [`test_Auroc.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/test_Auroc.m), [`test_PopulationAnalysis.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/test_PopulationAnalysis.m) and [`test_PlotAesthetics.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/test_PlotAesthetics.m); see [Testing](Testing).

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
| [`unitWaveforms`](#unitwaveforms) | Each unit's spike waveform on its peak channel, for a plot's waveform boxes. |
| **Compute** | |
| [`spikePSTH`](#spikepsth) | Peri-event time histograms of spike trains, per group. |
| [`firingRate`](#firingrate) | Firing rate of each unit in each epoch window, and per group. |
| [`tuningCurve`](#tuningcurve) | Rate against a trial parameter, one curve per series. |
| [`evokedPotential`](#evokedpotential) | Event-locked average of continuous channels, per group. |
| [`unitCorrelation`](#unitcorrelation) | Correlation of every pair of units' per-epoch responses, per group. |
| [`unitSummary`](#unitsummary) | Spike counts and mean rates of a dataset's units or channels. |
| [`probeMapValues`](#probemapvalues) | One value per probe site, ready for renderProbeMap. |
| **Response tests and auROC** | |
| [`responseEpochs`](#responseepochs) | The epochs of a response test: one fixed window holding its baseline and response windows. |
| [`responseStats`](#responsestats) | Per unit: does it respond to the event, and is the response tuned to a trial parameter? |
| [`pAdjust`](#padjust) | P values adjusted for multiple comparisons, as R's p.adjust. |
| [`aurocCurves`](#auroccurves) | auROC of each unit's firing against its baseline over time, and which units are modulated. |
| [`aurocCall`](#auroccall) | Call units modulated up, down or not from their auROC, the cutoff taken over every unit given. |
| **Population analysis** | |
| [`populationAnalysis`](#populationanalysis) | Every unit of every dataset in one table: PSTH, response tests, auROC, tuning, metrics; summed up by group. |
| [`populationSummary`](#populationsummary) | populationAnalysis' units summed up by group: counts, fractions, rates, mean PSTH and tuning. |
| [`renderPopulation`](#renderpopulation) | Draw one population figure: mean PSTH, shares responsive, tuning or depth. |
| [`writePopulation`](#writepopulation) | Write a population analysis: its tables as CSV, its figures, a JSON record. |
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
| [`reportImage`](#reportimage) | One drawn page as the HTML report embeds it. |
| [`reportPdfPage`](#reportpdfpage) | One drawn page as the PDF report holds it: a vector PDF file. |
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
                      else the extract: info.origFs and info.<SIG>.nSamples
                      / Fs, else the pairing), NaN when unknown. Rates and
                      counts use durationSec, never the time of the last
                      spike. fs is also the rate the digital-event times
                      count rows of (t = row/fs), which epochTable uses to
                      place events on the clock of the signals and spikes
    events            struct: line -> [k x 2] [t_on t_off] s, t = row/Fs,
                      polarity applied (from the extract; struct() when
                      there is none)
    artifacts         [k x 2] [tStart tEnd) s on the continuous clock (row
                      r at (r-1)/Fs): the artifact periods the Signals
                      step erased (the extract's info.artifacts.intervals;
                      zeros(0,2) when none). epochTable drops the epochs
                      that touch one, for spike plots too. Only these
                      periods count: with Signals.BlankArtifacts off the
                      periods erased before sorting or detection are not
                      here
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
    paramNames        every trial column but the pairing's times and
                      samples (TrialOnset, TrialEvents, ...), in
                      alphabetical order (ignoring case)
    respField         "RespCode" | "ResponseCode" | ""
    trialLine         the pairing's trial line ("" without pairing)
    subject, startTime   from the behavior ("" / NaT without)
    probe, probeFile  the probe map (decoded JSON: chanMap 0-based, xc, yc,
                      kcoords) from the manifest's probe.file, or []
    hasUnits          the sorting folder holds sorted units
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
    scope           "trial": the intervals of the line whose edge lies
                    inside each selected trial, [TrialOnset, TrialOffset]
                    (an interval spanning several trials counts once, for
                    the trial holding its edge); "recording": every
                    interval of the line (the extract's events); "auto"
                    (default): trial when the dataset has paired trials,
                    else recording
    minDurationSec, maxDurationSec   keep intervals whose length lies in
                    this range (default 0 .. Inf)
    timeRange       [a b] s: keep intervals whose chosen edge lies in this
                    range, relative to the trial onset in trial scope and to
                    the recording start in recording scope
    offsetSec       added to every resulting event time

  Event times are the digital-event convention t = row/Fs, polarity
  applied (see pairEpsychTrials); epochTable adds each event's time on
  the continuous clock of the signals and spikes (t0Continuous). Errors:
  eventRef:BadValue, eventRef:UnknownField.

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
    T      [n x 1] event times, s (the digital-event convention t = row/Fs
           of the recording, src.fs; polarity applied, plus
           REF.offsetSec), ascending
    TRIAL  [n x 1] row of src.trials each event belongs to (NaN outside
           any trial)
    K      [n x 1] which interval of its trial (trial scope) or of the
           recording (recording scope) the event came from, 1-based,
           counted after the duration / time-range filters

  An interval belongs to the trial whose [TrialOnset, TrialOffset] holds
  its REF.edge (the edge before REF.offsetSec), in both scopes: an
  interval that spans several trials counts once, for the trial holding
  its onset (or offset), never for every trial it overlaps; an edge on
  the boundary of two touching trials belongs to the earlier one.
  Trial scope (REF.scope "trial", or "auto" with paired trials): for every
  trial in MASK (logical over src.trials; [] = every paired trial) the
  intervals of REF.line that belong to it (taken from its TrialEvents, the
  intervals overlapping it) are filtered by duration and by timeRange
  (relative to the trial onset) and REF.which picks among them. line
  "Trial" (or the trial line itself) is the trial's own [TrialOnset
  TrialOffset].
  Recording scope: every interval of REF.line in src.events, filtered by
  duration and timeRange (recording time), and REF.which picks over the
  whole recording. Each event is assigned the trial it belongs to; when
  MASK is given (a restrictive trial selection), events outside the kept
  trials are dropped. line "Trial" is the pairing's trial line.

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
           variable-length period, e.g. RespWindow onset -> offset (a
           line whose intervals span trials, such as Platform, in
           recording scope)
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
| `Artifacts` | `(1,1) string` | `"drop"` | `mustBeMember(opts.Artifacts, ["drop" "keep"])` |
| `Baseline` | `double` | `[]` |  |
| `Columns` | `(1,:) string` | `string.empty(1,0)` |  |

<details><summary>Help text</summary>

```text
  [E, G] = epochTable(SRC, REF, Window=WIN, Selection=SEL) aligns the
  dataset SRC (loadAnalysisSource) to the eventRef REF, over the
  epochWindow WIN, keeping and grouping trials by the trialSelection SEL
  (structs or [] for the defaults). E has one row per epoch, by time:
    epoch        1..n
    trial        row of src.trials the epoch belongs to (NaN: none)
    t0           the event, s: a digital-event time, t = row/Fs of the
                 recording (Fs = src.fs), as src.events and TrialOnset
    t0Continuous the same event on the continuous clock of the signals
                 and spike times (row k at (k-1)/Fs): t0 - 1/src.fs, the
                 time of the recording sample r that produced it,
                 computed as (r-1)/Fs (+ REF.offsetSec) so that it equals
                 the time of a spike in that sample exactly. The compute
                 functions align signals and spikes to it
    t1           the stop event (WIN.stop), s; NaN without one
    tStart, tStop   the window, on the clock of t0: [t0+pre, t0+post]
                 ("fixed") or [t0+pre, t1+post] ("between")
    duration     tStop - tStart
    complete     the window lies inside the recording (0 .. durationSec)
                 and, in "between" mode, has its stop event
    artifact     the window, on the continuous clock (shifted by
                 t0Continuous - t0), touches one of src.artifacts, the
                 periods the Signals step erased (always false with the
                 default Artifacts="drop", which leaves those epochs out)
    groupIndex, group   the epoch's group (row / label of G)
    <groupBy parameters and Columns>   the trial's values
  G is selectTrials' groups table with n replaced by the number of epochs
  in each group and nTrials added (the kept trials of the group).

  The events are those of resolveEvents: an interval belongs to the trial
  that holds its edge. The stop event of an epoch is the first
  (REF.which of WIN.stop) stop event at or after t0: in the same trial
  when the epoch has one (stop scope "trial" or "auto"), among the
  intervals overlapping that trial (its TrialEvents), so the offset of an
  interval that runs on past the trial still ends the epoch; else over
  the recording.
  With a restrictive selection (filter, response, trials or groupBy) in
  recording scope, events outside the kept trials are dropped.

  Options
    Window       epochWindow (default epochWindow())
    Selection    trialSelection (default trialSelection())
    Incomplete   "drop" (default): drop epochs that are not complete;
                 "keep": keep them (evokedPotential then pads with NaN)
    Artifacts    "drop" (default): drop epochs that touch an artifact
                 period (src.artifacts), for signal and spike plots
                 alike; "keep": keep them, flagged in the artifact column
    Baseline     [b0 b1] s from t0 ([] = none, the default): the baseline
                 window the compute functions read. Where it reaches
                 outside the window, the recording-edge and artifact
                 tests cover it too: an epoch whose baseline starts
                 before 0 s or ends after the recording is incomplete
    Columns      further trial columns to copy onto each epoch (e.g. the
                 tuning parameter)

  E.Properties.UserData holds ref, window, selection, scope, nEvents,
  nDroppedNoStop, nDroppedEdge, nDroppedArtifact, nTrials,
  nTrialsSelected and dataset.
  Errors: epochTable:NoEpochs (every event dropped), epochTable:NoColumn,
  epochTable:NoRate (src.fs unknown), and those of resolveEvents /
  selectTrials.

  See also eventRef, epochWindow, trialSelection, resolveEvents, spikePSTH,
  evokedPotential, firingRate.
```

</details>

### selectUnits

```matlab
[st, meta] = selectUnits(src, usel, opts)
```

Spike trains of the chosen sorted units or detection channels.

Source: [analysis/selectUnits.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/selectUnits.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `usel` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Ref` |  | `[]` |  |
| `Selection` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  [ST, META] = selectUnits(SRC, USEL) loads spike times for the dataset SRC
  (loadAnalysisSource) through SRC.outputs (cached when it has CacheData)
  and returns
    ST     {nUnits x 1} spike times, s (recording-relative, on the
           continuous clock of the signals: (sample-1)/Fs; see epochTable's
           t0Continuous for the digital events on that clock)
    META   table, one row per unit: label, unitId, class, channel (1-based
           recording channel), channelName, shank, x, y (probe position,
           um; NaN when unknown), nSpikes
  Shanks are numbered as in the probe map (kcoords) for both sources: a
  sorted unit on a mapped channel takes its channel's shank, because the
  sorter's own shank numbers (channel_shanks.npy) need not match them.
  Sorted units ("units") and threshold detections ("detected", one
  "unit" per channel, class "det") share every later step.

  USEL fields (EphysAnalysisConfig.defaults("UnitSelection"); a struct or
  [] for the defaults)
    source    "units": the sorted units in the sorting folder
              (DatasetOutputs.load("sorting"), read once per dataset when
              the outputs cache data); "detected": the spikes file's
              threshold detections
    classes   sorted-unit classes kept, e.g. ["su" "mua"] ([] = all)
    groups    phy groups kept ([] = all)
    ids       unit ids (units) or channels (detected) kept ([] = all)
    channels  1-based recording channels kept ([] = all)
    shanks    shanks kept ([] = all): the probe map's kcoords values
    maxUnits  at most this many, in order
    quality   good-unit criteria (unitQualityCriteria's fields) and
              enabled: with enabled, the sorted units get their quality
              metrics (EphysDataset.unitQuality with the dataset, else
              unitQualityOf on the recording's length, without SNR; the
              sort folder's cache when current), only those that meet the
              criteria are kept (unitQualityPass), and META gains
              firingRate, isiViolationsRatio, presenceRatio,
              amplitudeCutoff, snr, driftPtp, qualityPass, qualityFails
              and qualityUnknown
    response  responsiveness (responseStats) and enabled: with enabled,
              the units the selections above leave are tested over the
              events of the Ref option in the trials its Selection keeps.
              The epochs come from responseEpochs: one fixed window that
              holds both test windows, so epochs whose window leaves the
              recording or touches an artifact period are dropped. Only
              the units that pass are kept. META gains baselineRate,
              responseRate, pEvoked, qEvoked, direction and responsive
              and, with a param, nLevels, pTuning, qTuning, tuned,
              bestLevel and bestRate. maxUnits applies after it. Fields:
                test        "evoked" (responsive), "tuning" (tuned),
                            "either", "both", or "auroc": the units the
                            auROC calls modulated (aurocCurves, over
                            every epoch as one group; window is the
                            modulation window, and the auROC windows
                            span [min(baseline, window) max(...)]).
                            META then gains aurocMean, aurocPhasic,
                            aurocP, aurocQ, aurocDirection
                            ("increase" | "decrease" | "none") and
                            aurocModulated instead
                auroc       test "auroc": method, windows, windowSec,
                            stepSec, binSec (its bins), cutoff (not
                            "none"), threshold, test, nResamples
                            (aurocCurves' options of those names)
                baseline, window   [from to], s from the event
                param       the trial parameter of the tuning test
                direction   evoked and auroc: "any" | "excited" |
                            "suppressed" (auroc: increase / decrease)
                correction  pAdjust's method over the units tested
                alpha       a unit passes when its adjusted p is at
                            most alpha
              It needs the Statistics and Machine Learning Toolbox.

  Options (the response test's events; unused without it)
    Ref        eventRef: the events tested ([] = eventRef's defaults)
    Selection  trialSelection: the trials tested ([] = the defaults)
  EphysAnalysisRunner passes the plot's own.

  Errors: selectUnits:NoUnits, selectUnits:NoDetected, selectUnits:NoneLeft, selectUnits:NoQuality,
  selectUnits:BadSource, selectUnits:BadResponse, and responseStats', aurocCurves' and epochTable's.

  See also loadAnalysisSource, spikePSTH, firingRate, unitSummary, responseStats, responseEpochs, aurocCurves.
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
  outputs' cache between datasets (EphysAnalysisRunner does). With every
  channel in order (CH [] or 1:nChannels) Y is the cached signal itself,
  not a copy; only a subset or a new order makes one.

  Errors: selectChannels:NoSignal, selectChannels:BadChannels.

  See also loadAnalysisSource, evokedPotential, DatasetOutputs.
```

</details>

### unitWaveforms

```matlab
W = unitWaveforms(src, meta, opts)
```

Each unit's spike waveform on its peak channel, for a plot's waveform boxes.

Source: [analysis/unitWaveforms.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/unitWaveforms.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `meta` | `table` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Source` | `(1,1) string` | `"units"` | `mustBeMember(opts.Source, ["units" "detected"])` |
| `MaxSpikes` | `(1,1) double` | `100` | `mustBePositive, mustBeInteger` |

<details><summary>Help text</summary>

```text
  W = unitWaveforms(SRC, META, Source=, MaxSpikes=) takes the dataset SRC
  (loadAnalysisSource) and the units META (selectUnits' table, one row
  per unit, in the plot's order) and gives each unit's waveform:
    Source "units" (sorted units, by META.unitId): at most MaxSpikes of
      the unit's spikes, picked at random (the same ones each time), cut
      on its peak channel from the data the sort read and prepared as
      Kilosort4 saw them (DatasetOutputs.readWaveforms,
      EphysDataset.readPhyWaveforms), and their mean. When they cannot be
      read (the sorted .bin is not there) the unit's template
      (units.templateWaveform) is its mean, with no spikes; the warning
      unitWaveforms:Templates and W.note say why.
    Source "detected" (a channel's threshold detections, by
      META.unitId = the channel): the waveforms the spikes file keeps
      (the Spikes step's Waveforms option), MaxSpikes of them at random,
      and the mean of them all. A spikes file without waveforms gives
      none: the warning unitWaveforms:NoWaveforms and W.note say so.
  With SRC.outputs' CacheData (loadAnalysisSource's) the spikes are read
  once per unit and count, so a redraw does not read them again.

  W fields (one row per unit of META)
    timeMs     {nU x 1} [nt x 1] ms from the spike (0 = its sample)
    mean       {nU x 1} [nt x 1] the mean waveform ([] when none)
    spikes     {nU x 1} [nt x k] the spikes, k <= MaxSpikes ([] for a
               template, or none)
    from       [nU x 1] "spikes" | "template" | "none"
    units      [nU x 1] what the values are: "uV", "bin" (the sorted
               .bin's units), "whitened" (see readPhyWaveforms), "" (none)
    note       "" or why some units have no spikes
    maxSpikes  MaxSpikes

  See also selectUnits, DatasetOutputs.readWaveforms,
  EphysDataset.readPhyWaveforms, renderPSTH, renderRaster, renderTuning.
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
| `Measure` | `(1,1) string` | `"rate"` | `mustBeMember(opts.Measure, ["rate" "count" "probability"])` |
| `SmoothSec` | `(1,1) double` | `0` | `mustBeNonnegative` |
| `Baseline` | `double` | `[]` |  |
| `BaselineMode` | `(1,1) string` | `"none"` | `mustBeMember(opts.BaselineMode, ["none" "subtract" "zscore" "percent" "auroc"])` |
| `Auroc` |  | `struct()` |  |
| `MaskAfterStop` | `(1,1) logical` | `false` |  |
| `Raster` | `(1,1) logical` | `true` |  |
| `Groups` |  | `[]` |  |
| `Meta` |  | `[]` |  |
| `Labels` | `(1,:) string` | `string.empty(1,0)` |  |

<details><summary>Help text</summary>

```text
  R = spikePSTH(ST, E, Name=Value) bins the spike trains ST ({nUnits x 1}
  of spike times in s, or one vector) around the epochs of E (epochTable:
  t0, t0Continuous, t1, groupIndex, group) and averages them per group.
  Spike times are on the continuous clock ((sample-1)/Fs) and are taken
  relative to each epoch's t0Continuous, the event on that clock, so a
  spike in the event's own sample is at 0. Pure: no I/O, no graphics.
  (Named spikePSTH so it does not shadow Chronux's psth.)

  Options
    Window         [pre post] s around the event (default [-0.2 0.5])
    BinSec         bin width, s (default 0.01). Bins are whole multiples
                   of BinSec from the event, [k, k+1) x BinSec, so the
                   event is always an edge and no bin mixes spikes from
                   before and after it; they are half-open (a spike
                   exactly at a bin's end is in the next one). Window
                   shrinks to the whole bins inside it (R.window): [-0.25
                   0.5] in 0.1 s bins is [-0.2 0.5]
    SmoothSec      Gaussian SD, s, applied to each epoch's rate before
                   averaging (0 = none; renormalized at the edges)
    Measure        what each bin holds: "rate" (default, spikes/s) |
                   "count" (spikes per bin per epoch) | "probability" (the
                   share of epochs with at least one spike in the bin)
    Baseline       [b0 b1] s around the event whose measure is the baseline
                   (spikes in [b0, b1) from the event, counted directly,
                   so it may lie outside Window; "probability" uses whole
                   BinSec bins from b0)
    BaselineMode   "none" (default) | "subtract" (rate - baseline) |
                   "zscore" ((rate - mean) / SD over the group's epochs) |
                   "percent" (100 (rate - mean) / mean) | "auroc" (each
                   window's auROC against the baseline, 0 to 1:
                   aurocCurves with Auroc's settings; see below)
    Auroc          BaselineMode "auroc": EphysAnalysisConfig.defaults(
                   "Auroc") fields (method, windows, windowSec, stepSec,
                   modulationWindow, cutoff, threshold, test, nResamples,
                   correction, alpha, modulatedOnly; marks is for the
                   renderers); missing ones take their defaults
    MaskAfterStop  drop each epoch's bins from its stop event t1 on (the
                   mean then covers only the epochs still going)
    Raster         keep every spike's time for rasters (default true)
    Groups         the groups table from epochTable (labels, colours);
                   default: built from E.groupIndex / E.group
    Meta           unit table (selectUnits); its label names the units
    Labels         unit labels (default Meta.label, else "u1", ...)

  R fields: kind "psth", t (bin centres, column), edges, window (the span
  the bins cover, edges([1 end]); params.Window is the one asked for),
  rate / sem / count [nBins x nUnits x nGroups] (rate and sem in the
  Measure's unit, or the baseline's; count = spikes summed over the
  epochs), measure, nEpochs
  [nGroups x 1], raster (1 x nUnits struct: times relative to the event,
  epoch = row of E, group), epochGroup / epochStop [nEpochs x 1] (group
  and t1 - t0 of every epoch), stopMean [nGroups x 1] mean t1 - t0,
  baselineRate / baselineSD [nUnits x nGroups], groups, labels, meta, n
  (= nEpochs), units, params, auroc ([] but with BaselineMode "auroc"),
  created.

  With BaselineMode "auroc" the curves are aurocCurves': t, edges and
  window are the auROC windows' (centres; boundaries; the span they
  cover), rate is the auROC [nWindows x nUnits x nGroups] (units
  "auROC"), sem is NaN, count the spikes in each window, and
  baselineRate / baselineSD are NaN. SmoothSec is not used: the auROC
  compares the bins as counted. R.auroc holds the rest of aurocCurves'
  result (starts, stops, inModulation, mean, phasic, p, q, direction,
  modulated, cutoff, cutoffValue, nModulated, nIncrease, nDecrease,
  nUnits (the units tested), baseline, modulationWindow, method,
  windows, params, toolbox) and settings (Auroc, normalized). With
  Auroc.modulatedOnly only the units modulated in at least one group are
  kept (every per-unit field follows; the counts stay those of every
  unit tested).

  Errors: spikePSTH:BadWindow (pre >= post, or no whole bin fits),
  spikePSTH:BadBaseline, spikePSTH:NoneModulated (modulatedOnly and no
  unit is), and aurocCurves'.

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
| `Measure` | `(1,1) string` | `"rate"` | `mustBeMember(opts.Measure, ["rate" "count" "probability"])` |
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
  divides by the window's length. The windows are moved to the spikes'
  continuous clock first, by t0Continuous - t0 (see epochTable), so a
  spike in the event's own sample is at the event. Pure: no I/O, no
  graphics.

  Options
    Measure     "rate" (default, spikes/s) | "count" (spikes per epoch
                window) | "probability" (1 for an epoch with at least one
                spike in its window, else 0: a group's mean is the share of
                its epochs with a spike). The baseline window is measured
                the same way
    Baseline    [b0 b1] s around the event: the baseline window of each
                epoch ([] = none)
    Normalize   "none" (default) | "subtract" (value - that epoch's
                baseline) | "ratio" (value / the unit's mean baseline) |
                "zscore" ((value - mean baseline) / SD of the baseline over
                all epochs)
    Groups, Meta, Labels   as in spikePSTH

  R fields: kind "rate", measure, rate / count [nEpochs x nUnits] (the
  Measure's value after Normalize, count raw), rawRate (before Normalize),
  duration [nEpochs x 1], baseline [nEpochs x nUnits] (the baseline's
  value per epoch, NaN without Baseline),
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

  Epochs whose X (or Series) is missing are left out; when that leaves
  none (e.g. recording-scope events that all fall outside the trials) it
  is tuningCurve:NoValues. R fields: kind "tuning", x (sorted unique
  values: numeric ascending, text alphabetical), xIsNumeric, series
  (labels), seriesValues, mean / sem [nX x nUnits x nSeries], n [nX x
  nSeries], groups (one row per series: index, label, color), param,
  seriesParam, labels, meta, units, params, created.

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

  Epoch e covers rows base(e) + (s0:s1) with s0 = round(pre*FS), s1 =
  round(post*FS) and base(e) = round(E.t0Continuous(e) * FS) + 1: the row
  of Y nearest the event's time on the continuous clock (the digital
  event t0 = r/Fs at recording row r happened at (r-1)/Fs, see
  epochTable), so at every rate offset 0 is the sample nearest the one
  that produced the event -- at the recording's own rate, that very
  sample. R.t = (s0:s1)'/FS.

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
  sampleOffsets [s0 s1], onsetRule "event" (offset 0 is the sample
  nearest the one that produced the event, above), keptEpochs (rows of
  E), droppedEdge, droppedNonFinite, groups, meta, n (= nEpochs), params,
  created.

  Only the epochs' rows of the used channels are read from Y, so Y (e.g.
  the outputs' cached signal) is never copied whole.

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
  spike times, s, on the continuous clock; the windows are moved to it
  by t0Continuous - t0 (see epochTable). Pure: no I/O, no graphics.

  Options
    Metric         "mean" (default): spikes in the window / its length |
                   "peak": the largest binned rate in the window (bins of
                   BinSec from tStart, smoothed by SmoothSec; a bin that
                   runs past tStop is not used)
    Type           "pearson" (default) | "spearman" (Pearson of the ranks,
                   ties averaged)
    BinSec         bin width for "peak", s (default 0.01)
    SmoothSec      Gaussian SD for "peak", s (0 = none, the default)
    Baseline       [b0 b1] s around the event: the baseline window of
                   each epoch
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
| `Ref` |  | `[]` |  |
| `Selection` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  T = unitSummary(SRC, Source="units", Units=USEL) returns one row per
  sorted unit ("units") or detection channel ("detected") of the dataset
  SRC (loadAnalysisSource), chosen by the unit selection USEL (see
  selectUnits): label, class, channel, shank, x, y, nSpikes and rateHz =
  nSpikes / SRC.durationSec -- the recording's length, not the time of
  the last spike (NaN when the duration is unknown). Ref and Selection
  are selectUnits' options: the events of a response test in USEL.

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

### responseEpochs

```matlab
E = responseEpochs(src, ref, sel, opts)
```

The epochs of a response test: one fixed window holding its baseline and response windows.

Source: [analysis/responseEpochs.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/responseEpochs.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `ref` |  | `[]` |  |
| `sel` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Baseline` | `double` | `[-0.2 0]` |  |
| `Window` | `double` | `[0 0.2]` |  |
| `Param` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  E = responseEpochs(SRC, REF, SEL, Baseline=[b0 b1], Window=[w0 w1], Param=P)
  is epochTable(SRC, REF, Window=[min(b0, w0) max(b1, w1)] (fixed),
  Selection=SEL, Columns=P). That gives the events of the eventRef REF in
  the trials the trialSelection SEL keeps, without the epochs whose
  window leaves the recording or touches an artifact period, and with
  the trial parameter P on each epoch. responseStats then uses every one
  of them. REF and SEL may be [] for their defaults.

  Errors: responseEpochs:BadWindow, and epochTable's.

  See also responseStats, selectUnits, populationAnalysis, epochTable.
```

</details>

### responseStats

```matlab
[T, info] = responseStats(spikeTimes, E, opts)
```

Per unit: does it respond to the event, and is the response tuned to a trial parameter?

Source: [analysis/responseStats.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/responseStats.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `spikeTimes` |  | *(required)* |  |
| `E` | `table` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Baseline` | `double` | `[-0.2 0]` |  |
| `Window` | `double` | `[0 0.2]` |  |
| `Param` | `(1,1) string` | `""` |  |
| `Correction` | `(1,1) string` | `"bh"` |  |
| `Alpha` | `(1,1) double` | `0.05` |  |
| `Meta` |  | `[]` |  |
| `Tests` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  [T, INFO] = responseStats(ST, E, Baseline=[b0 b1], Window=[w0 w1])
  tests every spike train of ST ({nUnits x 1} spike times, s, on the
  continuous clock: selectUnits) over the epochs of E (epochTable). It
  counts each unit's spikes per epoch in the baseline window
  [t0 + b0, t0 + b1) and the response window [t0 + w0, t0 + w1)
  (firingRate, so on the spikes' clock from E.t0Continuous). Then, per
  unit, with the Statistics and Machine Learning Toolbox:
    evoked   p = signrank(response, baseline): the Wilcoxon signed-rank
             test of the paired rates over the epochs, two-sided, with
             signrank's default method. direction is "excited" when the
             one-sided test for response > baseline (tail "right") gives
             the smaller p, "suppressed" when the one for response <
             baseline (tail "left") does, and "none" when the two agree
             to 1e-12 (equal rank sums)
    tuning   with Param: p = kruskalwallis(response, E.(Param), "off"):
             the Kruskal-Wallis test of the response window's rates
             across the parameter's levels. Epochs without a level are
             left out, and a unit with fewer than two levels is not
             tested
  When the two windows are equally long, both tests run on the spike
  counts. Rates are the counts divided by one constant, so the result is
  the same, but the differences have no rounding error. Otherwise they
  run on the rates.
  Each test's p values are then adjusted over the units tested (pAdjust,
  Correction). A unit is responsive (tuned) when its adjusted p is at
  most Alpha.

  Only epochs whose window [tStart, tStop] holds both test windows are
  used, because there epochTable checked the recording's ends and the
  artifact periods. The others are left out with the warning
  responseStats:EpochsLeftOut: epochs flagged incomplete or artifact
  (epochTable Incomplete / Artifacts "keep"), and epochs too short for
  the windows. An epoch table made for the test:
    E = epochTable(src, ref, Window=struct('pre', min(b0, w0), 'post', max(b1, w1)), ...
            Selection=sel, Columns=param);
  (responseEpochs makes exactly this one; selectUnits' response selection
  uses it.)

  T, one row per unit:
    unit           1..nUnits (the row of ST)
    label          Meta.label when Meta has one, else "unit <k>"
    nEpochs        the epochs tested
    baselineRate, responseRate   mean rates over those epochs, spikes/s
    pEvoked, qEvoked (adjusted), direction, responsive
    with Param: nLevels (the levels the unit has epochs of), pTuning,
    qTuning (adjusted), tuned, bestLevel (the level with the highest mean
    response rate; on a tie, the first in sorted order) and bestRate
    (that mean, spikes/s)
  A unit that is not tested has NaN p and q, direction "", and is
  neither responsive nor tuned.
  INFO: baseline, window, param, correction, alpha, tests, nEpochs,
  nEpochsLeftOut, nTestedEvoked, nTestedTuning, counts (true: the tests
  ran on counts), levels (Param's levels, sorted), levelRate and levelN
  ([nLevels x nUnits]: the mean response rate, spikes/s, and the epochs,
  per level; NaN / 0 where a unit has none), toolbox (the Statistics and
  Machine Learning Toolbox's version), created.

  Tests=false computes everything but the tests (no toolbox needed): the
  rates, the per-level rates and bestLevel, with every p NaN.

  Errors: responseStats:NoToolbox, responseStats:BadWindow,
  responseStats:BadOption, responseStats:NoColumn,
  responseStats:NoEpochs.

  See also selectUnits, pAdjust, firingRate, epochTable, signrank,
  kruskalwallis.
```

</details>

### pAdjust

```matlab
q = pAdjust(p, method)
```

P values adjusted for multiple comparisons, as R's p.adjust.

Source: [analysis/pAdjust.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/pAdjust.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `p` | `double` | *(required)* |  |
| `method` | `(1,1) string` | `"bh"` | `mustBeMember(method, ["bh" "holm" "bonferroni" "none"])` |

<details><summary>Help text</summary>

```text
  Q = pAdjust(P, METHOD) over the finite values of P (NaN stays NaN and
  does not count as a test):
    "bh"          Benjamini-Hochberg false discovery rate (default):
                  q(i) = min over j >= i of m p(j) / j, sorted ascending
    "holm"        Holm's step-down family-wise error rate:
                  q(i) = max over j <= i of (m - j + 1) p(j)
    "bonferroni"  m p
    "none"        P
  capped at 1, in the order of P. The same as statsmodels' multipletests
  (fdr_bh, holm, bonferroni); test_ResponseStats checks them against it
  (pipeline/testdata/padjust_golden.json, from
  tools/golden/padjust_golden.py).

  See also responseStats.
```

</details>

### aurocCurves

```matlab
A = aurocCurves(spikeTimes, E, opts)
```

auROC of each unit's firing against its baseline over time, and which units are modulated.

Source: [analysis/aurocCurves.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/aurocCurves.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `spikeTimes` |  | *(required)* |  |
| `E` | `table` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Window` | `(1,2) double` | `[-0.5 1]` |  |
| `Baseline` | `double` | `[-0.5 0]` |  |
| `BinSec` | `(1,1) double` | `0.01` | `mustBePositive` |
| `Measure` | `(1,1) string` | `"rate"` | `mustBeMember(opts.Measure, ["rate" "count" "probability"])` |
| `Method` | `(1,1) string` | `"psth"` |  |
| `Windows` | `(1,1) string` | `"tiled"` |  |
| `WindowSec` | `(1,1) double` | `0.1` |  |
| `StepSec` | `(1,1) double` | `0.01` |  |
| `MaskAfterStop` | `(1,1) logical` | `false` |  |
| `ModulationWindow` | `double` | `[0 0.5]` |  |
| `Cutoff` | `(1,1) string` | `"ci"` |  |
| `Threshold` | `(1,1) double` | `0.1` |  |
| `Test` | `(1,1) string` | `"bootstrap"` |  |
| `NResamples` | `(1,1) double` | `1000` |  |
| `Correction` | `(1,1) string` | `"bh"` |  |
| `Alpha` | `(1,1) double` | `0.05` |  |
| `Call` | `(1,1) logical` | `true` |  |
| `Seed` | `(1,1) double` | `0` |  |
| `Groups` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  A = aurocCurves(ST, E, Name=Value) measures, for every spike train of ST
  ({nUnits x 1} spike times, s, on the continuous clock: selectUnits) and
  every group of the epochs E (epochTable), how far the firing in each
  window around the event stands apart from the firing in the baseline:
  the area under the receiver operating characteristic curve, auROC
  (Cohen et al. 2012, Nature 482:85; Macedo-Lima, Hamlette & Caras 2024,
  Curr Biol 34:3354). 0.5 is no difference, above 0.5 more firing than in
  the baseline, below 0.5 less. Pure: no I/O, no graphics.

  Spikes are counted in BinSec bins on a grid from the event (bin k is
  [k, k+1) x BinSec, half-open, as in spikePSTH; a spike on an edge, to
  within 1e-9 s, is in the bin that starts there), relative to each
  epoch's t0Continuous. Every auROC window is a whole number of bins.

  The values compared (Method)
    "psth"    (default) the trial-averaged PSTH's bins: the bins inside a
              window against the bins inside the baseline, as the Caras
              lab's calculate_auROC.py does for the paper (10 ms bins,
              100 ms windows)
    "epochs"  the epochs: each epoch's spike count in the window against
              every epoch's counts in the baseline's window-long pieces
              (back to back from the baseline's start; a remainder at
              its end is not used)
  The auROC is P(window value > baseline value) + P(equal) / 2 over all
  pairs. That is the area under the ROC curve that a criterion swept
  from 0 to the largest value draws, computed exactly from ranks (aucOf).
  Measure "rate" and "count" give the same auROC, since only the order
  of the values counts. "probability" compares spike / no spike (psth:
  the share of epochs with a spike in each bin). A unit with no spike at
  all in the span counted (Window and Baseline) over a group's epochs
  has no auROC there: its curve, mean and phasic modulation are NaN, so
  it is not called and stays out of the 95% CI cutoff
  (calculate_auROC.py gives such a unit NaN too).

  The windows (Windows)
    "tiled"   (default) back to back, WindowSec long, edges at whole
              multiples of WindowSec from the event (the event is an
              edge)
    "sliding" WindowSec long, one starting every StepSec (whole multiples
              of StepSec from the event); neighbours share bins
  Only windows wholly inside Window are used. The curve's time of a
  window is its centre.

  Each unit's call, per group (Cutoff; made by aurocCall), from the
  windows wholly inside ModulationWindow: their mean auROC ("mean") and
  mean |auROC - 0.5| ("phasic", the paper's phasic modulation)
    "ci"      (default) as in the paper: c is the upper bound of the 95%
              confidence interval of the mean phasic modulation over
              every unit and group, mean + t(0.975, n-1) x SD / sqrt(n)
              (tinv). A unit is modulated upwards when its mean auROC
              is above 0.5 + c, downwards when below 0.5 - c. c depends
              on the units passed in, and it narrows as more are added
    "fixed"   the same with c = Threshold
    "test"    a p value per unit and group (Test), adjusted over every
              unit and group tested (pAdjust, Correction); modulated
              when it is at most Alpha, upwards when the mean auROC is
              above 0.5, downwards when below
    "none"    no call
  With Call=false the units are measured (and, with Cutoff "test",
  tested) but not called: to call them with the units of other calls,
  their mean, phasic and p stacked, in one aurocCall (populationAnalysis
  pools every dataset's units so).
  Test
    "bootstrap" (default) the epochs are resampled with replacement
              NResamples times and the mean auROC recomputed each time.
              p = 2 x the share of resamples on the far side of 0.5
              (+1 smoothed, capped at 1)
    "ranksum" ranksum of the window values inside ModulationWindow
              (pooled) against the baseline values: the test behind the
              auROC. Values from the same epochs are not independent,
              so its p values tend to be too small
    "shuffle" each epoch's bins are shifted circularly by a random
              amount over the span counted (Window and Baseline
              together), NResamples times, which breaks the lock to the
              event. p is the share of shuffles (+1 smoothed) whose
              phasic modulation reaches the observed one
  The random draws come from their own stream (Seed), so a result can be
  reproduced and the global generator is left alone.

  Options
    Window          [pre post] s around the event (default [-0.5 1])
    Baseline        [b0 b1] s from the event (default [-0.5 0]), cut to
                    the whole bins inside it (A.baseline); it may lie
                    outside Window
    BinSec          bin width, s (default 0.01)
    Measure         "rate" (default) | "count" | "probability"
    Method          "psth" (default) | "epochs"
    Windows         "tiled" (default) | "sliding"
    WindowSec       auROC window, s (default 0.1): a whole number of bins
    StepSec         sliding: the step, s (default 0.01): a whole number
                    of bins
    MaskAfterStop   leave out each epoch's bins from its stop event t1 on
                    (epochs: an epoch's window or piece that has any)
    ModulationWindow  [m0 m1] s from the event (default [0 0.5])
    Cutoff          "ci" (default) | "fixed" | "test" | "none"
    Threshold       fixed: |mean auROC - 0.5| above this (default 0.1)
    Test            "bootstrap" (default) | "ranksum" | "shuffle"
    NResamples      bootstrap / shuffle: how many (default 1000)
    Correction      test: "bh" (default) | "holm" | "bonferroni" | "none"
    Alpha           test: 0.05
    Call            true (default): call the units here; false: leave
                    the call fields as Cutoff "none" gives them, for
                    aurocCall over a larger pool
    Seed            the random stream's seed (default 0)
    Groups          the groups table from epochTable (default: built
                    from E.groupIndex / E.group)

  A fields: t [nWindows x 1] (window centres, s), starts, stops (the
  windows, s), edges (row: the boundaries a bar plot draws, half a step
  either side of each centre; for tiled windows their edges), window
  (the span the windows cover), auroc [nWindows x nUnits x nGroups],
  count (spikes in each window summed over the group's epochs, same
  size), inModulation [nWindows x 1], mean, phasic, p, q [nUnits x
  nGroups] (NaN where not computed), direction [nUnits x nGroups]
  ("increase" | "decrease" | "none"; "" without a call), modulated
  [nUnits x nGroups], cutoff (the Cutoff), cutoffValue (c; NaN for
  "test" and "none"), nModulated / nIncrease / nDecrease [nGroups x 1],
  nUnits, baseline, modulationWindow, method, windows, groups, params
  (every option as used), toolbox (the Statistics and Machine Learning
  Toolbox's version), created.

  Needs the Statistics and Machine Learning Toolbox (tiedrank; tinv for
  "ci"; ranksum for the ranksum test).

  Errors: aurocCurves:BadOption, aurocCurves:BadWindow,
  aurocCurves:BadBaseline, aurocCurves:BadModulation,
  aurocCurves:NoToolbox. Warnings (the "ci" cutoff, aurocCall's):
  aurocCall:NoCutoff (fewer than two units and groups with a phasic
  modulation), aurocCall:WideCutoff (c >= 0.5, so no unit can be called:
  too few units for the interval).

  See also aurocCall, spikePSTH, selectUnits, populationAnalysis,
  responseStats, pAdjust, tiedrank.
```

</details>

### aurocCall

```matlab
A = aurocCall(A, opts)
```

Call units modulated up, down or not from their auROC, the cutoff taken over every unit given.

Source: [analysis/aurocCall.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/aurocCall.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `A` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Cutoff` | `(1,1) string` | `"ci"` |  |
| `Threshold` | `(1,1) double` | `0.1` |  |
| `Correction` | `(1,1) string` | `"bh"` |  |
| `Alpha` | `(1,1) double` | `0.05` |  |

<details><summary>Help text</summary>

```text
  A = aurocCall(A, Cutoff=, Threshold=, Correction=, Alpha=) calls every
  unit and group of A: aurocCurves' result, or any struct with its mean,
  phasic and p [nUnits x nGroups] (the mean auROC, the mean |auROC - 0.5|
  over the windows inside the modulation window, and the test's p).
    "ci"      (default) as in Macedo-Lima, Hamlette & Caras 2024: c is the
              upper bound of the 95% confidence interval of the mean
              phasic modulation over every unit and group of A,
              mean + t(0.975, n-1) x SD / sqrt(n) (tinv). A unit is
              modulated upwards when its mean auROC is above 0.5 + c,
              downwards when below 0.5 - c
    "fixed"   the same with c = Threshold
    "test"    p adjusted over every unit and group of A (pAdjust,
              Correction); modulated when q is at most Alpha, upwards when
              the mean auROC is above 0.5, downwards when below
    "none"    no call
  So the units of A are the pool. aurocCurves calls the units it measured;
  to pool more (the paper pooled its 533 units), stack the mean, phasic
  and p rows of several aurocCurves(..., Call=false) results and call them
  together, as populationAnalysis does over its Family.

  A gains (or has replaced) q, direction ("increase" | "decrease" |
  "none"; "" for a unit and group with no mean auROC, or without a call),
  modulated, cutoff (the Cutoff), cutoffValue (c; NaN for "test" and
  "none") and nModulated / nIncrease / nDecrease [nGroups x 1].

  Errors: aurocCall:BadOption, aurocCall:NoToolbox ("ci" needs tinv, of
  the Statistics and Machine Learning Toolbox). Warnings (the "ci"
  cutoff): aurocCall:NoCutoff (fewer than two units and groups with a
  phasic modulation), aurocCall:WideCutoff (c >= 0.5, so no unit can be
  called: too few units for the interval).

  See also aurocCurves, populationAnalysis, pAdjust, tinv.
```

</details>

### populationAnalysis

```matlab
[P, S, files] = populationAnalysis(source, opts)
```

Every unit of every dataset in one table: PSTH, response tests, auROC, tuning, metrics; summed up by group.

Source: [analysis/populationAnalysis.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/populationAnalysis.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `source` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Units` |  | `[]` |  |
| `Ref` |  | `[]` |  |
| `Window` |  | `[]` |  |
| `Selection` |  | `[]` |  |
| `BinSec` | `(1,1) double` | `0.01` | `mustBePositive` |
| `SmoothSec` | `(1,1) double` | `0` | `mustBeNonnegative` |
| `Measure` | `(1,1) string` | `"rate"` |  |
| `BaselineMode` | `(1,1) string` | `"none"` |  |
| `Baseline` | `double` | `[-0.2 0]` |  |
| `Response` | `double` | `[0 0.2]` |  |
| `Param` | `(1,1) string` | `""` |  |
| `Auroc` |  | `struct()` |  |
| `AurocGroupBy` | `(1,:) string` | `string.empty(1, 0)` |  |
| `Tests` | `(1,1) logical` | `true` |  |
| `Correction` | `(1,1) string` | `"bh"` |  |
| `Family` | `(1,1) string` | `"all"` |  |
| `Alpha` | `(1,1) double` | `0.05` |  |
| `GroupBy` | `(1,:) string` | `["subject" "class"]` |  |
| `DepthBinUm` | `(1,1) double` | `100` | `mustBePositive` |
| `TuningNormalize` | `(1,1) string` | `"peak"` |  |
| `Datasets` |  | `[]` |  |
| `Folder` | `(1,1) string` | `""` |  |
| `Formats` | `(1,:) string` | `"png"` |  |
| `Dpi` | `(1,1) double` | `150` | `mustBePositive` |
| `FigureSizeCm` | `(1,2) double` | `[18 12]` | `mustBePositive` |
| `LogFcn` |  | `@(msg) fprintf('%s\n', msg)` |  |

<details><summary>Help text</summary>

```text
  [P, S] = populationAnalysis(CFG) runs over the datasets of the analysis
  config CFG (an EphysAnalysisConfig, or an EphysAnalysisRunner that has
  found its datasets). Ref, Window and Selection default to the config's
  Defaults. Per dataset it calls:
    [st, meta] = selectUnits(src, Units, Ref=, Selection=)
    E  = epochTable(src, Ref, Window=, Selection=, Baseline=)
    R  = spikePSTH(st, E, Window=[pre post], BinSec=, SmoothSec=, Measure=,
             Baseline=, BaselineMode=)               each unit's PSTH
    Er = responseEpochs(src, Ref, Selection, Baseline=, Window=Response,
             Param=)
    T  = responseStats(st, Er, Baseline=, Window=Response, Param=,
             Correction="none", Tests=)
    A  = aurocCurves(st, Ea, Window=[pre post], Baseline=, BinSec=,
             Measure=, <Auroc's settings>, Call=false, Groups=)
             each unit's auROC per group (with Tests; Ea = E, or E's
             epochs grouped by AurocGroupBy)
  Then it adjusts the p values once (pAdjust with Correction) over the
  family: every unit tested (Family "all", the default) or each
  dataset's units on their own (Family "dataset"). The auROC calls are
  made over the family too, in one aurocCall over every unit x group
  curve of the family: the 95% CI cutoff (Auroc cutoff "ci") is taken
  over all of them, as Macedo-Lima, Hamlette & Caras (2024) pooled every
  unit's hit and false-alarm curves, rather than over one dataset's few
  units; a "test" cutoff's p values (per curve) are adjusted with
  Correction over the family and called at Alpha. It returns
  S = populationSummary(P, GroupBy=, DepthBinUm=, TuningNormalize=).
  With Folder, [P, S, FILES] = ... also writes the tables, figures and a
  JSON record there (writePopulation).

  The selection's groupBy is not used: each unit's PSTH pools every epoch
  the selection keeps, Param gives the dependence on a trial parameter
  and AurocGroupBy splits the auROC's epochs. Units.response is not used either, since every unit is
  tested here with one correction over the family. Filter P.units by
  responsive / tuned instead; passing an enabled Units.response is
  populationAnalysis:ResponseSelection. A dataset that cannot be analysed
  is left out and listed in P.datasets, with the warning
  populationAnalysis:DatasetSkipped when it has nothing to analyse (no
  units, events or epochs), else populationAnalysis:DatasetFailed.

  P fields
    units     table, one row per unit: dataset, datasetKey, subject (the
              name pattern's SubjectID, else the behavior's), then
              selectUnits' columns (label, unitId, class, channel,
              channelName, shank, x, y, nSpikes and, with
              Units.quality, the quality metrics), rateHz (nSpikes /
              durationSec), responseStats' columns (nEpochs, baselineRate,
              responseRate, pEvoked, qEvoked, direction, responsive and,
              with Param, nLevels, pTuning, qTuning, tuned, bestLevel,
              bestRate; q over the family), psthPeak (the highest PSTH
              bin whose centre lies in the response window, in the PSTH's
              unit), psthLatency (that bin's centre, s; NaN when every
              such bin is equal), and the auROC's (P.auroc.calls per
              group): aurocGroup, aurocMean, aurocPhasic, aurocPeak,
              aurocPeakTime, aurocP and aurocQ of the unit's group whose
              mean auROC is farthest from 0.5 (its only group without
              AurocGroupBy), aurocDirection ("increase" | "decrease" when
              called so in some group and never the other way, "mixed"
              when both, "none"; "" without Tests or a call) and
              aurocModulated (in any group)
    psth      t [nBins x 1] (bin centres, s), rate [nBins x nUnits] (each
              unit's PSTH, the rows of P.units), units (its measurement
              unit), window, binSec, smoothSec, measure, baselineMode
    auroc     ([] without Tests) t [nWindows x 1] (window centres, s),
              calls (table, one row per unit and group, a unit's groups
              together: dataset, datasetKey, subject, label, unitId,
              unit (its row of P.units), group, nEpochs, mean and phasic
              (the mean auROC and mean |auROC - 0.5| over the windows
              inside Auroc.modulationWindow; NaN for a unit silent over
              the group's epochs), peak (the auROC there farthest from
              0.5) and peakTime (its window's centre, s; both NaN when
              every such window is equal), p and q (cutoff "test"; q
              over the family), direction ("increase" | "decrease" |
              "none"; "" without a call), modulated), auroc [nWindows x
              height(calls)] (each row's curve), inModulation, baseline,
              modulationWindow, method, windows, groupBy (AurocGroupBy),
              cutoff, settings (Auroc as used), families (table: family
              ("all" or the datasetKey), nUnits, nCurves (the unit x
              group curves with an auROC: the n of the 95% CI),
              cutoffValue (c, the cutoff pooled over them; NaN for
              "test" and "none"), nModulated, nIncrease, nDecrease (of
              the curves))
    tuning    param, levels [nLevels x 1] (every dataset's, sorted),
              rate [nLevels x nUnits] (mean response rate per level,
              spikes/s; NaN where a unit has no epoch of a level), n
              (the epochs)
    datasets  table: datasetKey, dataset, subject, status ("done" |
              "skipped" | "error"), message, nUnits, nEpochs (the PSTH's),
              nTestEpochs, nTestEpochsLeftOut
    params    every option as used (ref, window and selection resolved)
    provenance, created

  Options
    Units          UnitSelection (default: its defaults, sorted su + mua)
    Ref, Window, Selection   eventRef / epochWindow (fixed) /
                   trialSelection; [] = the config's Defaults
    BinSec (0.01), SmoothSec (0), Measure ("rate")   the PSTH's
    BaselineMode   the PSTH's: "none" (default) | "subtract" | "zscore" |
                   "percent" (spikePSTH), over Baseline
    Baseline       [b0 b1] s from the event (default [-0.2 0]): the
                   test's baseline window, the PSTH's and the auROC's
                   (the epochs leave out any whose baseline touches an
                   artifact period)
    Response       [w0 w1] s from the event (default [0 0.2])
    Param          the trial parameter of the tuning test and curves
    Auroc          the auROC's settings, as a plot's auroc
                   (EphysAnalysisConfig.defaults("Auroc"): method,
                   windows, windowSec, stepSec, modulationWindow, cutoff,
                   threshold, test, nResamples; the fields left out take
                   the defaults: the 95% CI cutoff over [0 0.5] s). Its
                   correction and alpha are not used: Correction and
                   Alpha below are, as for the response tests
    AurocGroupBy   0-2 trial parameters: each unit's epochs split by them
                   (the selection's groups, e.g. "TrialType" with
                   Selection.response keeping hits and false alarms), a
                   curve and a call per group, every unit x group curve
                   pooled for the cutoff (default []: one curve per unit
                   over every epoch)
    Tests          true (default): the toolbox's tests and the auROC
                   (Statistics and Machine Learning Toolbox); false:
                   rates and tuning curves only, every p NaN
    Correction     "bh" (default) | "holm" | "bonferroni" | "none"
    Family         "all" (default) | "dataset"
    Alpha          0.05: responsive / tuned (auROC test: modulated) when
                   the adjusted p is at most Alpha
    GroupBy, DepthBinUm, TuningNormalize   populationSummary's
    Datasets       the datasets to use (keys, names or indices; [] = all)
    Folder, Formats (["png"]), Dpi (150), FigureSizeCm ([18 12])
                   writePopulation's ("" = write nothing)
    LogFcn         LogFcn(message) per dataset (default: print; [] = quiet)

  Errors: populationAnalysis:BadSource, populationAnalysis:BadOption,
  populationAnalysis:BadWindow, populationAnalysis:ResponseSelection,
  populationAnalysis:MixedLevels, populationAnalysis:NoUnits,
  populationAnalysis:Bins (the datasets' PSTH bins differ),
  responseStats:NoToolbox (Tests without the toolbox). Warnings:
  aurocCall's, for the cutoff of a family.

  See also populationSummary, renderPopulation, writePopulation,
  responseStats, aurocCurves, aurocCall, spikePSTH, selectUnits,
  EphysAnalysisRunner.
```

</details>

### populationSummary

```matlab
S = populationSummary(P, opts)
```

populationAnalysis' units summed up by group: counts, fractions, rates, mean PSTH and tuning.

Source: [analysis/populationSummary.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/populationSummary.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `P` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `GroupBy` | `(1,:) string` | `["subject" "class"]` |  |
| `DepthBinUm` | `(1,1) double` | `100` | `mustBePositive` |
| `TuningNormalize` | `(1,1) string` | `"peak"` |  |

<details><summary>Help text</summary>

```text
  S = populationSummary(P, GroupBy=["subject" "class"]) groups the rows of
  P.units by any of
    subject      P.units.subject ("(none)" when unknown)
    dataset      the dataset's name
    class        su / mua / ... (det for detections)
    shank        the probe map's shank
    depth        probe y, in bins of DepthBinUm um ("y 200-300 um";
                 "y unknown" without a site)
    direction    excited / suppressed / none / untested
    responsive, tuned   yes / no / untested
    auroc        the auROC's call: increase / decrease / mixed / none /
                 uncalled
  (GroupBy [] = one group, "all"). Groups go in the order of their
  values (numbers ascending, text alphabetically).

  S fields
    groups     table, one row per group: group (its label), one column
               per GroupBy key, nUnits, nDatasets, meanRateHz /
               medianRateHz (rateHz over the group's units), nTested
               (units with an evoked p), nResponsive, fracResponsive (of
               nTested), nExcited and nSuppressed (responsive units by
               direction), nTuningTested, nTuned, fracTuned (of
               nTuningTested), nAurocCalled (units the auROC called),
               nAurocModulated (in any of their groups),
               fracAurocModulated (of nAurocCalled), nAurocIncrease and
               nAurocDecrease (P.units.aurocDirection), medianLatency
               (psthLatency, s, of the responsive excited units) and,
               when the units carry them, the medians of
               isiViolationsRatio, presenceRatio, amplitudeCutoff and
               snr. A fraction with no unit tested is NaN
    auroc      how the auROC calls were made ([] without them): cutoff
               (P.auroc.cutoff), groupBy and families (P.auroc.families:
               the cutoff c pooled over each family's unit x group
               curves)
    unitGroup  [nUnits x 1] the group of each row of P.units
    psth       t, mean / sem [nBins x nGroups] (over the group's units,
               NaN ignored; sem NaN below 2 units), units
    tuning     param, levels, mean / sem [nLevels x nGroups], normalize:
               TuningNormalize "peak" (default) divides each unit's
               curve by its highest level first (a unit whose highest
               level is not above 0 is left out); "none" keeps spikes/s
    params     GroupBy, DepthBinUm, TuningNormalize

  See also populationAnalysis, renderPopulation, writePopulation.
```

</details>

### renderPopulation

```matlab
h = renderPopulation(P, S, kind, target, opts)
```

Draw one population figure: mean PSTH, shares responsive, tuning or depth.

Source: [analysis/renderPopulation.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/renderPopulation.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `P` | `(1,1) struct` | *(required)* |  |
| `S` | `(1,1) struct` | *(required)* |  |
| `kind` | `(1,1) string` | *(required)* | `mustBeMember(kind, ["psth" "fractions" "tuning" "depth"])` |
| `target` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Style` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  H = renderPopulation(P, S, KIND, TARGET) draws populationAnalysis' P and
  populationSummary's S into TARGET (an axes, a figure, a panel or a
  tiled layout):
    "psth"       each group's mean PSTH +/- SEM across its units
    "fractions"  per group, the share of the units tested that are
                 excited and suppressed (responsive, by direction) and
                 tuned, and of the units the auROC called, those called
                 up and down (the cutoff, pooled over the family's unit x
                 group curves, in the subtitle)
    "tuning"     each group's mean tuning curve +/- SEM across its units
                 (S.tuning.normalize); a text parameter is spaced evenly
    "depth"      every unit at its probe y against its response
                 (responseRate - baselineRate, spikes/s), coloured by
                 direction
  Groups take the lines colours in the order of S.groups and are named
  with their unit counts. H: layout ([] when TARGET is an axes), axes.

  Options: Style (an EphysAnalysisConfig Style: FontSize, Grid,
  LineWidth, ShowSEM, Legend).

  See also populationAnalysis, populationSummary, writePopulation.
```

</details>

### writePopulation

```matlab
files = writePopulation(P, S, folder, opts)
```

Write a population analysis: its tables as CSV, its figures, a JSON record.

Source: [analysis/writePopulation.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/writePopulation.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `P` | `(1,1) struct` | *(required)* |  |
| `S` | `(1,1) struct` | *(required)* |  |
| `folder` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Formats` | `(1,:) string` | `"png"` |  |
| `Dpi` | `(1,1) double` | `150` | `mustBePositive` |
| `FigureSizeCm` | `(1,2) double` | `[18 12]` | `mustBePositive` |
| `Style` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  FILES = writePopulation(P, S, FOLDER) writes populationAnalysis' P and
  populationSummary's S into FOLDER (created when missing):
    population_units.csv     P.units, one row per unit (its auROC call
                             and peak among them)
    population_auroc.csv     P.auroc.calls, one row per unit and auROC
                             group: its auROC, peak and call (with the
                             auROC)
    population_groups.csv    S.groups, one row per group
    population_psth.csv      t and each group's mean and SEM PSTH
    population_tuning.csv    the levels and each group's mean and SEM
                             tuning (with a Param)
    population_<kind>.<fmt>  renderPopulation's figures: psth and depth;
                             fractions when the units were tested;
                             tuning with a Param
    population.json          P.params, P.datasets, S.params, the auROC
                             calls' cutoff and families (S.auroc: the
                             cutoff pooled over each family),
                             P.provenance, P.created and the files
                             written (non-finite numbers as strings)
  and returns the files written. A file of the same name is replaced.

  Options: Formats (["png"]; exportFigure's png / eps / svg / pdf), Dpi
  (150), FigureSizeCm ([18 12]), Style (renderPopulation's).

  See also populationAnalysis, populationSummary, renderPopulation.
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
| `UserAesthetics` | `(1,1) logical` | `true` |  |
| `Editable` |  | `"auto"` |  |
| `OnRemember` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  H = renderPlot(R, SPEC, TARGET, Page=P) dispatches on SPEC.kind (a plot
  entry, e.g. from EphysAnalysisConfig.plotFor; [] = the defaults for
  R.kind) to renderPSTH, renderRaster, renderEvoked, renderRates,
  renderTuning, renderHeatmap, renderProbeMap or renderCorrMap, with SPEC.style, the
  layout, SPEC.waveform (psth, raster and tuning: each unit's waveform
  from R.waveforms in its tile), and page P of a grid (plotPageCount
  pages). TARGET is an axes,
  uiaxes, figure, uifigure, panel, tab, grid layout or tiled layout: the
  app draws its previews into a panel, the runner into an invisible
  classic figure (newExportFigure). It adds a title -- SPEC.title, else
  "<Kind>: <line> <edge> (<n> epochs)" -- with the dataset and page as a
  subtitle.

  Aesthetics: every component drawn is named by its role and group
  (tagPart), and the remembered rules are applied after drawing: the
  user's for SPEC.kind (PlotAesthetics.userRules), then the plot's own
  (SPEC.aesthetics), so the plot's win. In a visible figure a right-click
  on any component opens PlotAestheticsDialog, which edits the plot live.

  Options
    Page            page of a grid (default 1)
    UserAesthetics  apply the user's remembered rules (default true;
                    false: only SPEC.aesthetics)
    Editable        "auto" (default: when TARGET's figure is visible),
                    true or false: the right-click aesthetics editor
    OnRemember      called with the plot's new aesthetics rules when the
                    editor saves them with the plot (the app puts them in
                    its config); [] (default): the editor can remember
                    them only in the user's preferences

  H: what the renderer returned plus title (the text used) and page.

  See also plotPageCount, plotCaption, EphysAnalysisRunner.renderPlotFigures,
  PlotAesthetics, PlotAestheticsDialog.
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
| `SortBy` | `(1,1) string` | `""` |  |
| `HistStyle` | `(1,1) string` | `"bar"` | `mustBeMember(opts.HistStyle, ["bar" "line"])` |
| `Fill` | `(1,1) logical` | `true` |  |
| `FillAlpha` | `(1,1) double` | `NaN` |  |
| `Normalize` | `(1,1) string` | `"none"` | `mustBeMember(opts.Normalize, ["none" "unitPeak" "groupPeak"])` |
| `Stack` | `(1,1) logical` | `false` |  |
| `Spacing` | `(1,1) double` | `1.1` | `mustBePositive, mustBeFinite` |
| `Page` | `(1,1) double` | `1` | `mustBePositive, mustBeInteger` |
| `Waveform` |  | `struct()` |  |
| `Style` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  H = renderPSTH(R, TARGET, Name=Value) draws into TARGET: an axes or
  uiaxes (one panel: the first unit of the page, no raster), or a figure,
  uifigure, panel, tab, grid layout or tiled layout (a tiled layout of
  panels is made inside). Renderers never create figures.

  Options
    Layout      "grid" (default): one tile per unit;
                "overlay": one panel with the mean over units (+/- SEM
                across units); a single unit is shown as itself
    WithRaster  a raster above each rate panel (default true; grid, or
                overlay of one unit), flush on the same time axis: the
                two are a 2 x 1 tiled layout in the unit's tile
    SortBy      the raster's epoch order within a group: "" (default)
                time order, "stop" stop event latency, or a column of
                R.epochs (see renderRaster)
    HistStyle   "bar" (default): one bar per bin; "line": a trace through
                the bin centres. SEM is a band behind either
    Fill        true (default): the bars, or the area under the line,
                filled; false: the bars' outline, or the line alone
    FillAlpha   fill opacity 0-1; NaN (default) = 0.5 where groups are
                overlaid, else 1
    Normalize   "none" (default); "unitPeak": each unit's PSTHs divided by
                their largest absolute value over every group (the groups
                keep their sizes); "groupPeak": each PSTH divided by its
                own. The overlay layout normalizes each unit before the
                mean
    Stack       false (default): groups overlaid; true: one row per
                group, the first at the bottom, a row's baseline labelled
                with its group's value on the left axis and its peak with
                the peak's value on the right axis (in R.units; the
                overlay layout's normalized mean in its own units). The
                raster above is flipped to match (first group at the
                bottom). A single group is not stacked
    Spacing     stack: the row step as a multiple of the panel's tallest
                PSTH (default 1.1; below 1 the rows overlap, the lower in
                front)
    Page        page of units in grid layout (MaxTiles per page)
    Waveform    EphysAnalysisConfig.defaults("Waveform") fields: grid
                layout, each unit's waveform from R.waveforms
                (unitWaveforms) as a box in its rate panel -- its mean,
                a subsample of its spikes, or both -- at a compass point
                (location), with or without the box's outline (box), sized
                by scale (default mode "off": none)
    Style       EphysAnalysisConfig.defaults("Style") fields (LineWidth,
                ShowSEM, ShowStop, ShowZeroLine, Colormap, FontSize, XLim,
                YLim, Grid, Legend, MaxTiles, SortShank, SortDepth,
                LabelShank, LabelDepth: the grid's units go by shank, then
                top of the probe first, and are titled with their shank /
                depth); YLim is for the rate
                panels (the rasters show every epoch), and a stack
                ignores YLim and Legend (its rows are labelled)

  An auROC result (spikePSTH BaselineMode "auroc") is drawn from 0.5, a
  dotted line, on a 0-1 axis unless Style.YLim says otherwise; Normalize
  does not apply. With a cutoff and R.auroc.settings.marks, the
  modulation window is shaded and each unit's call sits at the right of
  its title, one per group in the group's colour: an up arrow, a down
  arrow or n.s. (overlay: each group's count of units called up and
  down).

  H: layout (tiled layout or []), axes (rate panels), rasterAxes, step
  (each rate panel's row step in its y units; NaN when not stacked). A
  raster and its rate panel get the same x limits; the axes are not
  linked (a caller that wants linked zoom can link them).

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
| `SortBy` | `(1,1) string` | `""` |  |
| `Waveform` |  | `struct()` |  |
| `Style` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  H = renderRaster(R, TARGET, Page=, SortBy=, Waveform=, Style=) draws one raster per unit of
  the page (MaxTiles per page; units by Style.SortShank / Style.SortDepth,
  titled with their shank / depth for Style.LabelShank / Style.LabelDepth):
  epochs as rows, sorted by group, then by SortBy, then by time,
  each group on a pale band of its colour; all ticks of a tile are one
  line object. An axes TARGET gets the first unit of the page. Every row
  is shown: Style.YLim does not apply to rasters.

  SortBy  "" (default): the epochs of a group in time (trial) order;
          "stop": by their stop event's latency (R.epochStop); else the
          name of a column of R.epochs, e.g. a trial parameter (compute
          the epochs with epochTable(..., Columns=SortBy)). Missing
          values sort last; ties stay in time order
  Waveform  EphysAnalysisConfig.defaults("Waveform") fields: each unit's
          waveform from R.waveforms (unitWaveforms) as a box in its
          tile -- its mean, a subsample of its spikes, or both -- at a
          compass point (location), with or without the box's outline
          (box), sized by scale (default mode "off": none)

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
  x (by Style.SortShank / Style.SortDepth: by shank, then top of the probe
  first; neither = as listed), groups side by side in their colours.
  Style.LabelShank / Style.LabelDepth append the shank / depth to the unit
  labels.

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
| `Order` | `(1,1) string` | `"probe"` | `mustBeMember(opts.Order, ["probe" "peak" "modulation"])` |
| `Style` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  H = renderHeatmap(R, TARGET, Order=, Style=) draws a spikePSTH result
  (rows = units, rate) or an evokedPotential result (rows = channels, mean)
  as an image per group, on one colour scale (Style.CLim, else the range
  of every tile) with Style.HeatColormap ("" = parula).

  Order
    "probe"    (default) as Style.SortShank / Style.SortDepth say: by shank,
               then top of the probe first (probe y); neither = as listed
    "peak"     by the time of each row's maximum (over the groups' mean)
    "modulation"  an auROC result's units by their mean auROC in the
               modulation window in the first group, highest first; the
               other tiles keep that order (as the paper's Fig 3A). Other
               results: as "probe"
  Style.LabelShank / Style.LabelDepth append the shank / depth to the row
  labels.

  An auROC result (spikePSTH BaselineMode "auroc") is coloured on [0 1]
  unless Style.CLim says otherwise. With a cutoff and
  R.auroc.settings.marks, a bar along each tile's top spans the
  modulation window, and a red up or blue down triangle right of the
  image marks each unit the group's call finds modulated.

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
| `Waveform` |  | `struct()` |  |
| `Style` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  H = renderTuning(R, TARGET, Layout=, Page=, Waveform=, Style=)

  Layout
    "grid"     (default) one tile per unit (MaxTiles per page), one curve
               per series, mean +/- SEM over the epochs of each value; units
               go by Style.SortShank / Style.SortDepth and are titled with
               their shank / depth for Style.LabelShank / Style.LabelDepth
    "overlay"  one panel: the mean over units, +/- SEM across units
  A text parameter is spaced evenly with its values as tick labels.

  Waveform (EphysAnalysisConfig.defaults("Waveform") fields): grid
  layout, each unit's waveform from R.waveforms (unitWaveforms) as a box
  in its tile -- its mean, a subsample of its spikes, or both -- at a
  compass point (location), with or without the box's outline (box),
  sized by scale (default mode "off": none).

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
    Layout  "stack" (default): one panel, channels stacked in probe order
            (Style.SortShank / Style.SortDepth: by shank, then top of the
            probe first; neither = as listed), groups in their colours;
            "butterfly": one tile per group, every channel overlaid,
            coloured by that order; "grid": one tile per channel in that
            order (MaxTiles per page), groups overlaid with SEM bands.
            Style.LabelShank / Style.LabelDepth append the shank / depth
            to the channel labels
    Page    page of channels in grid layout
    Style   EphysAnalysisConfig.defaults("Style") fields; StackSpacing
            (NaN = 1.2 x the 90th percentile of the channels' ranges).
            YLim sets the amplitude axis of the butterfly and grid
            layouts; a stack ignores it (its offsets set the y axis, so
            every channel stays in view)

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
  of the probe map PROBE (chanMap 0-based, xc, yc, kcoords) by VALUES, all
  shanks on one axis and one colour scale. VALUES is either a numeric vector
  indexed by 1-based recording channel, or a probeMapValues result (then
  PROBE may be []; its units' own positions are drawn as black dots).
  Sites without a value are open grey squares.

  Options
    Title       text over the tiles
    ValueName   colour-bar label (default the result's units, else "value")
    SiteLabels  write the channel number next to each site (default: when
                no shank has more than 64 sites)
    Style       EphysAnalysisConfig.defaults("Style") fields (HeatColormap, SiteSize,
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
| `Style` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  H = renderCorrMap(R, TARGET, Style=) draws a unitCorrelation
  result as a square image per group on one colour scale (Style.CLim,
  else [-1 1]) with Style.HeatColormap ("" = blueWhiteRed). Each tile's
  title gives its group, the epochs used and the mean pairwise r.

  Units are ordered by Style.SortShank / Style.SortDepth (by shank, then
  top of the probe first; neither = as listed) and labelled with their
  shank / depth when Style.LabelShank / Style.LabelDepth say so.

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
  A tuning curve ignores the trial groups: its caption counts the epochs
  of each curve instead ("n = 12 epochs", or "one curve per TrialType
  (n = 5, 7 epochs)"). Epochs left out for touching an artifact period
  are counted ("3 epoch(s) touching an artifact period left out"). A
  spikePSTH result whose whole bins (counted from
  the event, R.window) span less than the window says so: "window
  [-0.2 0.8] s (whole bins: [-0.18 0.78] s)". An auROC result (spikePSTH
  BaselineMode "auroc") says how the auROC was made and, with a cutoff,
  how many units each group's call finds modulated up and down. A plot
  with unit waveforms (R.waveforms) says what its boxes show ("each
  unit's mean waveform and up to 100 of its spikes on its peak channel")
  and how many units fell back to their template. The reports print it
  under each figure.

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

  See also renderPlot, EphysAnalysisRunner.runDataset.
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
  PAGE and Date = today, and appends "_p<PAGE>" when NPAGES > 1 unless the
  pattern already tells the pages apart: it names {Index}, or {Unit} with
  a unit filled in (a paged evoked grid's {Unit} is "all" on every page),
  so pages never overwrite each other. Plots are told apart by {Plot}:
  EphysAnalysisConfig.validate checks that the ids stay distinct once
  sanitized and that a pattern without {Plot} serves one plot only.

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
fig = newExportFigure(exportSection, R, spec, opts)
```

An invisible classic figure of the export size, to render into.

Source: [analysis/newExportFigure.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/newExportFigure.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `exportSection` |  | `struct()` |  |
| `R` |  | `[]` |  |
| `spec` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Page` | `(1,1) double` | `1` | `mustBePositive, mustBeInteger` |

<details><summary>Help text</summary>

```text
  FIG = newExportFigure(EXPORT) makes figure('Visible', 'off') with a white
  background, EXPORT.FigureSizeCm ([width height] cm; the Export section
  of an EphysAnalysisConfig, or any struct with that field; default
  [18 12]) and paper size to match. Always a classic figure, never a
  uifigure: EPS and SVG export, and print, need one. Close it when done.

  FIG = newExportFigure(EXPORT, R, SPEC, Page=P) sizes it for page P of
  the plot SPEC computed as R (what renderPlot draws there): a grid page
  (plotPageCount) is made taller when its rows of tiles need it, 3 cm a
  row (4.5 cm for a PSTH with a raster over each panel) and 1.5 cm for
  the title and x label, so a page of many units stays legible. The
  width stays FigureSizeCm(1), and the height is never below
  FigureSizeCm(2).

  See also exportFigure, renderPlot, EphysAnalysisRunner.runDataset.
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
    provenance  ephysProvenance(): the code version, MATLAB and machine,
              printed under the title
    config    the config as a plain struct (EphysAnalysisConfig.toStruct),
              printed at the end when Options.IncludeConfig
    options   the Report section (Format, EmbedFormat, Dpi, Include*)
    export    the Export section (FigureSizeCm sizes the figures)
    datasets  struct array: name, key, folder, summary, entries
    pageFolder  where the PDF report's pages are kept (reportPdfPage): a
              folder under tempdir, removed when the last copy of the
              report is cleared (pageCleanup); "" for an HTML report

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
| `Images` | `(1,:) cell` | `cell(1, 0)` |  |
| `Pages` | `(1,:) string` | `string.empty(1, 0)` |  |
| `Status` | `(1,1) string` | `"done"` |  |
| `Message` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  REPORT = addReportFigure(REPORT, SPEC, R, Files=F, Images=I, Pages=P)
  adds the plot SPEC (plotFor) and its result R to the last dataset added
  with addReportDataset, with its caption (plotCaption), the figure files
  exported for it (F, linked from the HTML report), the HTML report's
  image of each page (I: a cell of reportImage structs) and the PDF
  report's page of each page (P: reportPdfPage's files), both made from
  the figures that were exported, so nothing is drawn again.

  What the report's Format needs and was not given is drawn now, every
  page once: the images of an HTML report ("html" / "both", at the
  report's Dpi, in its EmbedFormat) and the pages of a PDF report ("pdf"
  / "both"). R itself is not kept, so a run over many datasets holds
  only images and page files, never every result.

  REPORT = addReportFigure(REPORT, SPEC, [], Status="error", Message=M)
  records a plot that could not be drawn (listed in the report).

  See also newAnalysisReport, reportImage, reportPdfPage, writeHtmlReport,
  writePdfReport.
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
    lines      the digital lines (SRC.lines): Line, Count, Mean duration
               (s), First (s), Last (s), Inverted
    trials     Trials / Count: all, paired "ok", each response word, each
               PairingFlag (empty without behavior)
    units      Class / Shank / Units / Spikes: sorted units by class and
               shank (empty without units)
    topRates   the ten highest-rate units (else detection channels):
               Unit (shortened as in the plots), Class, Channel, Shank,
               Spikes, Rate (Hz)
  A table that cannot be made (no units, no behavior) is empty.

  See also addReportDataset, unitSummary, writeHtmlReport.
```

</details>

### reportImage

```matlab
im = reportImage(fig, report, opts)
```

One drawn page as the HTML report embeds it.

Source: [analysis/reportImage.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/reportImage.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `fig` | `(1,1) matlab.ui.Figure` | *(required)* |  |
| `report` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Title` | `(1,1) string` | `""` |  |
| `Files` | `(1,:) string` | `string.empty(1, 0)` |  |

<details><summary>Help text</summary>

```text
  IM = reportImage(FIG, REPORT, Title=T, Files=F) exports the figure FIG
  (one page drawn by renderPlot) the way REPORT (newAnalysisReport)
  embeds images: with EmbedFormat "png" a PNG at REPORT.options.Dpi,
  base64; with "svg" the SVG text. F lists the files just exported from
  FIG (exportFigure): an .svg among them is read instead of printing FIG
  again. IM is a struct (format, data, title) for
  addReportFigure(..., Images=); T is the PNG's alt text (renderPlot's
  H.title).

  The runner and the standalone script make the images from the figures
  they export, so an HTML report draws nothing again.

  See also addReportFigure, exportFigure, writeHtmlReport.
```

</details>

### reportPdfPage

```matlab
file = reportPdfPage(fig, report, opts)
```

One drawn page as the PDF report holds it: a vector PDF file.

Source: [analysis/reportPdfPage.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/reportPdfPage.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `fig` | `(1,1) matlab.ui.Figure` | *(required)* |  |
| `report` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Files` | `(1,:) string` | `string.empty(1, 0)` |  |

<details><summary>Help text</summary>

```text
  FILE = reportPdfPage(FIG, REPORT, Files=F) writes the figure FIG (one
  page drawn by renderPlot) as a one-page vector PDF (exportFigure,
  Format "pdf") into REPORT's page folder (newAnalysisReport; it goes
  when the report does) and returns its path, for
  addReportFigure(..., Pages=). F lists the files just exported from FIG
  (exportFigure): a .pdf among them is copied instead of exporting FIG
  again.

  The runner and the standalone script make the pages from the figures
  they export, so a PDF report draws nothing again: writePdfReport puts
  these pages together.

  Errors: reportPdfPage:NoPages (a report started for HTML only).

  See also reportImage, addReportFigure, writePdfReport, exportFigure.
```

</details>

### writeHtmlReport

```matlab
file = writeHtmlReport(report, file)
```

Write a report as one self-contained HTML file.

Source: [analysis/writeHtmlReport.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/writeHtmlReport.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `report` | `(1,1) struct` | *(required)* |  |
| `file` | `(1,1) string` | *(required)* |  |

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

  The images are those each plot was added with (addReportFigure: made
  from its exported figures, or drawn then at the report's Dpi in its
  EmbedFormat); nothing is drawn here. Every link to an exported file is
  relative to FILE's folder (a file:// URL on another drive) and
  percent-encoded.

  See also writePdfReport, newAnalysisReport, EphysAnalysisRunner.run.
```

</details>

### writePdfReport

```matlab
file = writePdfReport(report, file)
```

Write a report as one multi-page PDF.

Source: [analysis/writePdfReport.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/writePdfReport.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `report` | `(1,1) struct` | *(required)* |  |
| `file` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  FILE = writePdfReport(REPORT, FILE) writes a title page (the report's
  title, when it was made, its datasets and plots), then for each dataset
  a summary page (IncludeSummary) and the vector pages of every plot (each
  page of a paged grid). The title and summary pages are drawn here; the
  plots' pages are those they were added with (addReportFigure: the
  reportPdfPage files made from the exported figures, or drawn then), so
  no plot is drawn again. The pages are joined in that order with the
  Apache PDFBox library MATLAB ships (PDFMergerUtility, on its Java class
  path); no Report Generator is needed. Plots that failed are listed on
  their dataset's summary page. A report started for HTML only keeps no
  pages: start it with Format "pdf" or "both".

  Errors: writePdfReport:NoPages, writePdfReport:Merge.

  See also writeHtmlReport, newAnalysisReport, reportPdfPage, exportFigure.
```

</details>

## Private helpers

| Helper | Folder | Description |
| --- | --- | --- |
| `a = aucOf(A, B)` | `analysis/private` | Area under the ROC curve of A against B, per column: P(a &gt; b) + P(a = b) / 2. |
| `[counts, rel, ep] = binCounts(s, t0, edges)` | `analysis/private` | Spike counts in bins around each event, and the raster. |
| `cornerLabels(axs, nr, nc, style)` | `analysis/private` | With Style.CornerLabelsOnly, keep axis labels on the bottom-left tile only. |
| `c = countBelow(s, x)` | `analysis/private` | Number of elements of sorted S strictly below each X. |
| `order = depthOrder(meta, n)` | `analysis/private` | Rows ordered top of the probe first: y descending, then channel. |
| `[images, pages] = drawReportPages(R, spec, report, opts)` | `analysis/private` | Every page of a plot drawn once for the report: its HTML images and / or its PDF pages. |
| `[X, inside] = epochSamples(Y, base, s0, s1, cols)` | `analysis/private` | Cut one epoch of a signal, NaN where it leaves the recording. |
| `Y = gaussianSmooth(X, sigmaBins)` | `analysis/private` | Gaussian smoothing down the rows, renormalized at the edges. |
| `n = gridItems(R, spec)` | `analysis/private` | How many tiles a plot's grid has over all its pages (0: not a grid). |
| `C = groupColors(values, ordinal)` | `analysis/private` | One RGB row per group. |
| `C = groupPalette(G, style)` | `analysis/private` | Group colours: G.color, sampled from Style.Colormap, or one colour. |
| `G = groupsFor(E, G)` | `analysis/private` | The groups table for epochs E: the one given, or one built from E. |
| `s = htmlEscape(s)` | `analysis/private` | Text made safe to put inside HTML (&amp; &lt; &gt; " '). |
| `h = htmlTable(T, cls)` | `analysis/private` | A table as an HTML &lt;table&gt; (numbers to 6 significant digits, NaN as an empty cell). |
| `tf = isAuroc(R)` | `analysis/private` | True for a spikePSTH result whose curves are auROCs (BaselineMode "auroc": R.auroc set). |
| `F = makeAnalysisFixture(root, opts)` | `analysis/private` | A small synthetic project run through the pipeline (test data). |
| `[idx, nr, nc] = pageItems(n, page, maxTiles)` | `analysis/private` | The items on one page of a grid, and a near-square grid for them. |
| `[e, k, r] = pickEvents(iv, ref, origin, after)` | `analysis/private` | Apply an event reference to one set of intervals. |
| `spec = plotSpecFor(R, spec)` | `analysis/private` | A complete plot spec: the one given (normalized) or R.kind's defaults. |
| `order = probeOrder(meta, n, style)` | `analysis/private` | Row order of N units or channels from the probe: shank, then depth. |
| `[shank, x, y] = probeSites(probe, ch)` | `analysis/private` | Shank and site position of recording channels from a probe map. |
| `rasterInto(ax, R, u, style, colors, sortBy)` | `analysis/private` | Draw unit U's raster from a spikePSTH result into AX. |
| `r = relativePath(fromFolder, file)` | `analysis/private` | A link from FROMFOLDER to FILE: relative, "/" separated, percent-encoded. |
| `[tl, ax] = renderLayout(target, nr, nc, style)` | `analysis/private` | A fresh nr x nc tiled layout in TARGET, or TARGET itself. |
| `semBand(ax, t, m, s, color, group)` | `analysis/private` | Shaded mean +/- SEM behind a trace (opaque, so vector exports stay vector). |
| `s = semOf(X, dim)` | `analysis/private` | Standard error of the mean along DIM, ignoring NaN (NaN when n &lt; 2). |
| `labels = shortUnitLabels(labels)` | `analysis/private` | Unit labels without the recording suffix they all share. |
| `labels = siteLabels(labels, meta, style)` | `analysis/private` | Unit or channel labels with their shank and / or depth appended. |
| `styleAxes(ax, style)` | `analysis/private` | Font size, box, grid and axis limits from a Style struct. |
| `s = svgText(txt, prefix)` | `analysis/private` | SVG text ready to inline in HTML, its ids made unique. |
| `[fcn, names] = tableFilterFcn(expr, columns, opts)` | `analysis/private` | Compile a trial-filter expression into @(T) logical rows. |
| `h = tagPart(h, role, group, tile)` | `analysis/private` | Name what a renderer drew, for remembered aesthetics (PlotAesthetics). |
| `tileTicks(axs, style)` | `analysis/private` | Small tiles of a grid: smaller tick labels, at most three y ticks. |
| `labels = unitLabels(n, labels, meta)` | `analysis/private` | N labels: the ones given, else META.label, else "u1".."uN". |
| `waveformInset(ax, W, u, opt, style)` | `analysis/private` | Unit U's waveform as a box at a compass point of AX. |
