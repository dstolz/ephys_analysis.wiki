The standalone functions of the analysis module in [`analysis/`](https://github.com/dstolz/ephys_analysis/tree/main/analysis), plus its private helpers. [`EphysAnalysisRunner`](API-EphysAnalysisRunner) is built from them, and the standalone script [`EphysAnalysisScript`](API-EphysAnalysisScript) writes calls them directly, so everything a run does can be done from a script one call at a time ([Analysis scripting](Analysis-Scripting)). The settings they take are the sections of an [analysis config](Analysis-Configs). The dataset browser's functions (`epochMatrix`, `sessionData` and the toolbox connectors) are here too ([Dataset browser scripting](Dataset-Browser-Scripting)). The reference at the end lists every signature, option and help text.

<!-- toc -->
**Contents**

- [The chain](#the-chain)
- [By purpose](#by-purpose)
- [Notes on individual functions](#notes-on-individual-functions)
- [Private helpers](#private-helpers)
- [Reference](#reference)
  - [loadAnalysisSource](#loadanalysissource)
  - [outputTags](#outputtags)
  - [outputVariables](#outputvariables)
  - [outputsStamp](#outputsstamp)
  - [eventRef](#eventref)
  - [resolveEvents](#resolveevents)
  - [eventRefLabel](#eventreflabel)
  - [trialSelection](#trialselection)
  - [selectTrials](#selecttrials)
  - [epochWindow](#epochwindow)
  - [epochTable](#epochtable)
  - [epochSpikes](#epochspikes)
  - [epochEvents](#epochevents)
  - [eventMarkRef](#eventmarkref)
  - [rasterMarkLabels](#rastermarklabels)
  - [rasterMarkLooks](#rastermarklooks)
  - [selectUnits](#selectunits)
  - [selectChannels](#selectchannels)
  - [unitWaveforms](#unitwaveforms)
  - [probeOrder](#probeorder)
  - [groupDetected](#groupdetected)
  - [parseNumbers](#parsenumbers)
  - [numbersText](#numberstext)
  - [readUnitMapping](#readunitmapping)
  - [writeUnitMapping](#writeunitmapping)
  - [spikePSTH](#spikepsth)
  - [firingRate](#firingrate)
  - [tuningCurve](#tuningcurve)
  - [evokedPotential](#evokedpotential)
  - [unitCorrelation](#unitcorrelation)
  - [unitSummary](#unitsummary)
  - [probeMapValues](#probemapvalues)
  - [eventLatency](#eventlatency)
  - [firstSpikeLatency](#firstspikelatency)
  - [responseOnset](#responseonset)
  - [latencyMethodText](#latencymethodtext)
  - [trialMeasure](#trialmeasure)
  - [trialMeasureLabel](#trialmeasurelabel)
  - [trialStatsText](#trialstatstext)
  - [responseEpochs](#responseepochs)
  - [responseStats](#responsestats)
  - [pAdjust](#padjust)
  - [aurocCurves](#auroccurves)
  - [aurocCall](#auroccall)
  - [populationAnalysis](#populationanalysis)
  - [populationSummary](#populationsummary)
  - [renderPopulation](#renderpopulation)
  - [writePopulation](#writepopulation)
  - [chronuxSettings](#chronuxsettings)
  - [chronuxTimeBase](#chronuxtimebase)
  - [chronuxSpectrum](#chronuxspectrum)
  - [chronuxSpecgram](#chronuxspecgram)
  - [chronuxCoherence](#chronuxcoherence)
  - [chronuxSpikeSpectrum](#chronuxspikespectrum)
  - [chronuxSpikeSpecgram](#chronuxspikespecgram)
  - [chronuxUnitCoherence](#chronuxunitcoherence)
  - [chronuxSpikeField](#chronuxspikefield)
  - [chronuxNormalize](#chronuxnormalize)
  - [phaseCoherence](#phasecoherence)
  - [rippleStimuli](#ripplestimuli)
  - [rippleStrf](#ripplestrf)
  - [epochMatrix](#epochmatrix)
  - [epochMatrixSettings](#epochmatrixsettings)
  - [epochMatrixLabels](#epochmatrixlabels)
  - [epochMatrixNormalize](#epochmatrixnormalize)
  - [epochMatrixRaster](#epochmatrixraster)
  - [sessionData](#sessiondata)
  - [epochMatrixFieldTrip](#epochmatrixfieldtrip)
  - [sessionDataFieldTrip](#sessiondatafieldtrip)
  - [epochMatrixMTRF](#epochmatrixmtrf)
  - [sessionDataMTRF](#sessiondatamtrf)
  - [sessionDataNeuroGLM](#sessiondataneuroglm)
  - [splitTrials](#splittrials)
  - [laminarColumns](#laminarcolumns)
  - [epochMatrixCSD](#epochmatrixcsd)
  - [sessionDataCSD](#sessiondatacsd)
  - [icsdEstimate](#icsdestimate)
  - [kcsdEstimate](#kcsdestimate)
  - [figureObservations](#figureobservations)
  - [figureSkipReason](#figureskipreason)
  - [figureSkipRemedy](#figureskipremedy)
  - [figureEpochs](#figureepochs)
  - [figurePanelRegistry](#figurepanelregistry)
  - [figurePanelLayers](#figurepanellayers)
  - [figureCompute](#figurecompute)
  - [figureDataSpec](#figuredataspec)
  - [figureChronuxSettings](#figurechronuxsettings)
  - [figureAurocCalls](#figureauroccalls)
  - [renderFigure](#renderfigure)
  - [figureCaption](#figurecaption)
  - [figureOutputName](#figureoutputname)
  - [figureLabelVariables](#figurelabelvariables)
  - [figureNeighbors](#figureneighbors)
  - [figureRectConvert](#figurerectconvert)
  - [figureAlign](#figurealign)
  - [figureProbeTiles](#figureprobetiles)
  - [figureProbeCompute](#figureprobecompute)
  - [renderProbeFigure](#renderprobefigure)
  - [figureBatchPanels](#figurebatchpanels)
  - [figureYExtents](#figureyextents)
  - [figureBatchYLim](#figurebatchylim)
  - [sessionTable](#sessiontable)
  - [figureSessionObservations](#figuresessionobservations)
  - [figureSessionSkipReason](#figuresessionskipreason)
  - [figureSessionSpec](#figuresessionspec)
  - [figureSessionCompute](#figuresessioncompute)
  - [combineSessions](#combinesessions)
  - [writeAnalysisData](#writeanalysisdata)
  - [figureSettingParts](#figuresettingparts)
  - [figureSettingItems](#figuresettingitems)
  - [figureRoleSettings](#figurerolesettings)
  - [copyFigureSettings](#copyfiguresettings)
  - [figureLookToDesign](#figurelooktodesign)
  - [figureExportSize](#figureexportsize)
  - [figureSizePresets](#figuresizepresets)
  - [figureSizeParse](#figuresizeparse)
  - [figureSizeText](#figuresizetext)
  - [figureSizeConvert](#figuresizeconvert)
  - [pageItems](#pageitems)
  - [reportPageLayout](#reportpagelayout)
  - [renderHeatmap](#renderheatmap)
  - [renderProbeMap](#renderprobemap)
  - [renderCorrMap](#rendercorrmap)
  - [renderWaveforms](#renderwaveforms)
  - [renderChronux](#renderchronux)
  - [blueWhiteRed](#bluewhitered)
  - [namedColor](#namedcolor)
  - [colorLimits](#colorlimits)
  - [newExportFigure](#newexportfigure)
  - [drawExportPage](#drawexportpage)
  - [exportFigure](#exportfigure)
  - [figureFileName](#figurefilename)
  - [figureFileTokens](#figurefiletokens)
  - [newAnalysisReport](#newanalysisreport)
  - [addReportDataset](#addreportdataset)
  - [addReportSection](#addreportsection)
  - [addReportFigure](#addreportfigure)
  - [reportSummaryTables](#reportsummarytables)
  - [reportImage](#reportimage)
  - [reportPdfPage](#reportpdfpage)
  - [writeHtmlReport](#writehtmlreport)
  - [writePdfReport](#writepdfreport)
  - [buttonIcon](#buttonicon)
  - [toolboxAvailable](#toolboxavailable)
- [Private helpers](#private-helpers-1)

<!-- /toc -->

## The chain

One figure on one dataset is always this chain:

```matlab
src = loadAnalysisSource(out);                       % out: a DatasetOutputs or an output folder
spec = cfg.figureFor("unit_card");                   % the figure with every "default" resolved
T = figureObservations(src, spec);                   % what it is drawn for: units, channels or the dataset
F = figureCompute(src, spec, Observation=T(1, :));   % every panel's layers; no graphics
fig = newExportFigure(cfg.Export, F, spec);
renderFigure(F, spec, fig);                          % the panels at their places on the page
exportFigure(fig, fullfile(folder, "unit_card_su12"), Format=["png" "svg"]);
```

`figureCompute` calls the compute functions panel by panel, and they can be called alone when a script wants a result without a config:

```matlab
ref = eventRef(line="Stim");                     % which event each epoch is aligned to
win = epochWindow(pre=-0.2, post=0.8);           % the time each epoch covers
sel = trialSelection(groupBy="Depth");           % which trials take part, and how they are grouped
[E, G] = epochTable(src, ref, Window=win, Selection=sel);   % one row per epoch
[st, meta] = selectUnits(src, units);            % spike trains (or selectChannels for a signal)
R = spikePSTH(st, E, Window=[-0.2 0.8], Groups=G, Meta=meta);
```

The compute functions are pure: no file I/O and no graphics. The renderers only draw. Times are in seconds on the digital-event clock, `t = row/Fs`.

## By purpose

| Group | Functions | What for |
| --- | --- | --- |
| Loading | `loadAnalysisSource`, `outputTags`, `outputVariables`, `outputsStamp` | what one dataset offers (events, paired trials, rate and duration, which signals, spikes and units exist) without its bulk data; its tags and recorded variables; a stamp that changes when its outputs do |
| Events, trial selection and epochs | `eventRef`, `resolveEvents`, `eventRefLabel`, `trialSelection`, `selectTrials`, `epochWindow`, `epochTable`, `epochSpikes` | the three alignment settings (`eventRef`, `epochWindow`, `trialSelection` each return a complete, checked struct from defaults, a struct and name-value options), the table of epochs they produce, and the spikes inside each |
| Raster event marks | `epochEvents`, `eventMarkRef`, `rasterMarkLabels`, `rasterMarkLooks` | the digital-line events inside each epoch, drawn as marks on a raster |
| Units and channels | `selectUnits`, `selectChannels`, `unitWaveforms`, `probeOrder`, `groupDetected` | spike trains of sorted units (by class: `su`, `mua`, ...) or detection channels, optionally only those meeting the quality criteria or responding to the event; one derived signal (LFP / MUA / SPIKE / AUX), some or all channels, at a lower rate (`Rate=`) or through a filter (`Filter=`); each unit's waveform; probe order; which detection channels hold one neuron's spikes |
| Lists of numbers as typed | `parseNumbers`, `numbersText` | channels, shanks or ids typed as `"1:4 7"`, and back |
| Unit mapping across datasets | `readUnitMapping`, `writeUnitMapping` | the CSV that says which unit is the same cell in each dataset, for a session figure |
| Compute | `spikePSTH`, `firingRate`, `tuningCurve`, `evokedPotential`, `unitCorrelation`, `unitSummary`, `probeMapValues` | the result structs the renderers draw. `spikePSTH` is not called `psth` so it does not shadow Chronux's |
| Latency and onset | `eventLatency`, `firstSpikeLatency`, `responseOnset`, `latencyMethodText` | each epoch's latency to an event, first-spike latencies by three rules, a unit's response onset by CUSUM |
| Trial measures | `trialMeasure`, `trialMeasureLabel`, `trialStatsText` | one number per trial from its events or parameters (a delay, a duration, a count), what the trial panels draw, and their statistics in words; [`TrialDataExport`](API-TrialDataExport) puts the values in a table |
| Response tests and auROC | `responseEpochs`, `responseStats`, `pAdjust`, `aurocCurves`, `aurocCall` | per unit: does it respond to the event (`signrank`), is the response tuned to a trial parameter (`kruskalwallis`), p values adjusted over the units (Benjamini-Hochberg, Holm, Bonferroni); the auROC of each unit's firing against its baseline over time, and which units are modulated up or down (the 95% CI cutoff of Macedo-Lima et al. 2024, a fixed threshold or a per-unit test). The tests need the Statistics and Machine Learning Toolbox |
| Population analysis | `populationAnalysis`, `populationSummary`, `renderPopulation`, `writePopulation` | every unit of every dataset of an analysis config in one table (PSTH, response tests, auROC called over the whole family with one pooled cutoff, tuning, quality metrics), summed up by subject, dataset, class, shank, depth or test outcome; its figures and CSV / JSON files |
| Chronux analyses and phase coherence | `chronuxSettings`, `chronuxTimeBase`, `chronuxSpectrum`, `chronuxSpecgram`, `chronuxCoherence`, `chronuxSpikeSpectrum`, `chronuxSpikeSpecgram`, `chronuxUnitCoherence`, `chronuxSpikeField`, `chronuxNormalize`, `phaseCoherence` | multitaper spectra, spectrograms and coherence of signals and spike trains with Chronux, straight from the extracts and units (the spectral panels of a figure); a spectrogram against its baseline; the inter-trial phase coherence (ITPC) of a signal, which needs no Chronux |
| Spectrotemporal receptive fields | `rippleStimuli`, `rippleStrf` | which TORC or dynamic moving ripple each epoch presented (stimgen's records), and a unit's STRF from them (the STRF panel) |
| Dataset browser: epochs of every dataset | `epochMatrix`, `epochMatrixSettings`, `epochMatrixLabels`, `epochMatrixNormalize`, `epochMatrixRaster` | every dataset's units or channels around an event in one matrix, `data(row, time, group)`, and its settings, labels, normalization and trial rasters ([`DatasetBrowser`](API-DatasetBrowser)) |
| Dataset browser: whole sessions | `sessionData` | one dataset on its own clock, not cut into epochs (the browser's **Raw Data**) |
| Toolbox connectors | `epochMatrixFieldTrip`, `sessionDataFieldTrip`, `epochMatrixMTRF`, `sessionDataMTRF`, `sessionDataNeuroGLM`, `splitTrials`, `laminarColumns`, `epochMatrixCSD`, `sessionDataCSD`, `icsdEstimate`, `kcsdEstimate` | the browser's epochs and sessions as the inputs of FieldTrip, the mTRF-Toolbox, neuroGLM and the current source density estimators ([`FieldTripExport`](API-FieldTripExport), [`mTRFExport`](API-mTRFExport), [`NeuroGLMExport`](API-NeuroGLMExport)); cross-validation folds in blocks of consecutive trials |
| Figures | `figureObservations`, `figureSkipReason`, `figureSkipRemedy`, `figureEpochs`, `figurePanelRegistry`, `figurePanelLayers`, `figureCompute`, `figureDataSpec`, `figureChronuxSettings`, `figureAurocCalls`, `renderFigure`, `figureCaption`, `figureOutputName`, `figureLabelVariables` | a figure's observations, why it cannot be drawn on a dataset and what to do about it, its computed layers and its drawing, caption, file names and the variables its labels may use (`{Line}`, `{probeDepth}`) |
| Panel places | `figureNeighbors`, `figureRectConvert`, `figureAlign` | how the panels' rects lie on the page, a place in other units (0-1, %, cm, in, px), and lining panels up or spacing them evenly |
| Probe figures, shared y ranges | `figureProbeTiles`, `figureProbeCompute`, `renderProbeFigure`, `figureBatchPanels`, `figureYExtents`, `figureBatchYLim` | a figure laid out on the probe; the y range every observation of a run shares |
| Session figures (across datasets) | `sessionTable`, `figureSessionObservations`, `figureSessionSkipReason`, `figureSessionSpec`, `figureSessionCompute`, `combineSessions`, `writeAnalysisData` | a figure drawn once over several datasets, and the data file it can write |
| Figure settings, sizes and pages | `figureSettingParts`, `figureSettingItems`, `figureRoleSettings`, `copyFigureSettings`, `figureLookToDesign`, `figureExportSize`, `figureSizePresets`, `figureSizeParse`, `figureSizeText`, `figureSizeConvert`, `pageItems`, `reportPageLayout` | the settings that copy from one figure to others (or into a [design](API-PlotDesign)), and the page a figure is exported on |
| Renderers and colors | `renderHeatmap`, `renderProbeMap`, `renderCorrMap`, `renderWaveforms`, `renderChronux`, `blueWhiteRed`, `namedColor`, `colorLimits` | draw into an axes, figure, uifigure, panel, tab or layout; the diverging colormap; a color name as RGB; a map's color limits, fixed or from the data drawn |
| Figure export and reports | `newExportFigure`, `drawExportPage`, `exportFigure`, `figureFileName`, `figureFileTokens`, `newAnalysisReport`, `addReportDataset`, `addReportSection`, `addReportFigure`, `reportSummaryTables`, `reportImage`, `reportPdfPage`, `writeHtmlReport`, `writePdfReport` | figure files (PNG, EPS, SVG, PDF) named from `{Token}` patterns, and one self-contained HTML report or one multi-page PDF report, joined from the pages the run drew (MATLAB's own PDFBox; no Report Generator) |

Which panel types exist, and what each accepts, is `EphysAnalysisConfig.panelTypes()` ([API: EphysAnalysisConfig](API-EphysAnalysisConfig#sections)). `buttonIcon`, the last in the reference, only finds the apps' button icons.

Classes beside these functions have pages of their own: [`PlotDesign`](API-PlotDesign), [`FigureTemplate`](API-FigureTemplate), [`TrialDataExport`](API-TrialDataExport), [`DatasetFavorites`](API-DatasetFavorites), [`DatasetNotes`](API-DatasetNotes), [`DatasetBrowser`](API-DatasetBrowser) and [`DatasetRuns`](API-DatasetRuns). Two more are not in the reference below: [`PlotAesthetics`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/PlotAesthetics.m) (the rules, role, group, property and value, that recolor or restyle what a renderer drew; the user's rules are preferences per panel type, a figure's own are its `aesthetics` field) and [`PlotAestheticsDialog`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/PlotAestheticsDialog.m) (the window that a right-click on a drawn plot, **Edit aesthetics...**, opens). `help PlotAesthetics` lists their methods.

## Notes on individual functions

**`exportFigure`** wants a classic figure (`newExportFigure` makes an invisible one of the export size; a page grows taller when its panels need it). In R2025a a uifigure exports alike; earlier releases raise `exportFigure:UIFigure`. PNG bytes differ from run to run, so compare two exports pixel by pixel, not byte by byte.

**`epochTable`** marks an epoch `complete` only when its window lies inside the recording and, for a `"between"` window, it has its stop event. With a restrictive selection in recording scope, events outside the kept trials are dropped. Epochs that touch an artifact period are dropped by default.

**`spikePSTH`** bins are half-open, `[a, b)` from the window start (a spike within 1e-9 s of a bin edge counts in the bin that starts there), and smoothing (`SmoothSec`, a Gaussian applied to each epoch's rate before averaging) is renormalized at the edges. With `BaselineMode="auroc"` its curves are auROCs on a 0-1 scale.

**`aurocCurves`** calls the units it measured; `Call=false` measures only, so the results of several datasets can be stacked and called together by `aurocCall`, which is what `populationAnalysis` does. A unit with no spike over a group's epochs has no auROC (NaN) and stays out of the cutoff.

**`pAdjust`** (Benjamini-Hochberg, Holm, Bonferroni) gives R's `p.adjust` results.

## Private helpers

`analysis/private/` holds the helpers the public functions share: binning, smoothing and SEM, the panel types' own `compute<Type>Panel` and `draw<Type>Panel` functions, the drawing helpers the renderers share, and the report's HTML helpers. MATLAB lets only the files of `analysis/` call them, so a script cannot; they are listed at the end of the reference for reading, and they are not part of the public API.

## Reference

| Function | Description |
| --- | --- |
| **Loading** | |
| [`loadAnalysisSource`](#loadanalysissource) | What one dataset offers for analysis, without its bulk data. |
| [`outputTags`](#outputtags) | A dataset's tags from its manifest, without loading a source. |
| [`outputVariables`](#outputvariables) | A dataset's variables from its manifest, without loading a source. |
| [`outputsStamp`](#outputsstamp) | Text that changes when a dataset's outputs change: the names, sizes and times of its files. |
| **Events, trial selection and epochs** | |
| [`eventRef`](#eventref) | Which digital-line event each epoch is aligned to. |
| [`resolveEvents`](#resolveevents) | The event times an event reference picks out. |
| [`eventRefLabel`](#eventreflabel) | An event reference's event in words, e.g. "Trial offset then Trough onset". |
| [`trialSelection`](#trialselection) | Which trials take part and how they are grouped. |
| [`selectTrials`](#selecttrials) | Apply a trial selection to a dataset's paired trials. |
| [`epochWindow`](#epochwindow) | The stretch of time each epoch covers around its event. |
| [`epochTable`](#epochtable) | One row per epoch: its event, window, trial and group. |
| [`epochSpikes`](#epochspikes) | The spikes inside each epoch's window, s from its event. |
| **Raster event marks** | |
| [`epochEvents`](#epochevents) | The events of digital lines inside each epoch: raster marks. |
| [`eventMarkRef`](#eventmarkref) | The event references of raster event marks, without their look. |
| [`rasterMarkLabels`](#rastermarklabels) | The labels of a plot's raster event marks, in drawing order. |
| [`rasterMarkLooks`](#rastermarklooks) | How each raster event mark is drawn. |
| **Units and channels** | |
| [`selectUnits`](#selectunits) | Spike trains of the chosen sorted units or detection channels. |
| [`selectChannels`](#selectchannels) | One derived signal of a dataset, some or all of its channels. |
| [`unitWaveforms`](#unitwaveforms) | Each unit's spike waveform on its peak channel, for a plot's waveform boxes. |
| [`probeOrder`](#probeorder) | Row order of N units or channels from the probe: shank, then depth. |
| [`groupDetected`](#groupdetected) | Which detection channels hold the spikes of one neuron. |
| **Lists of numbers as typed (channels, shanks, ids)** | |
| [`parseNumbers`](#parsenumbers) | Numbers typed in a field: "1:4", "1 3", "[-1 -0.5]", "1, 2", "1:2:7" (blank = []); never eval. |
| [`numbersText`](#numberstext) | Numbers as a field shows them: each run of 3 or more whole numbers as "a:b" ("1:16 33:48", "1:4 7"), the rest "1 3"; "" for none. |
| **Unit mapping across datasets** | |
| [`readUnitMapping`](#readunitmapping) | Read a unit-mapping CSV: which unit is the same cell in each dataset. |
| [`writeUnitMapping`](#writeunitmapping) | Write a unit-mapping table as the CSV readUnitMapping reads. |
| **Compute** | |
| [`spikePSTH`](#spikepsth) | Peri-event time histograms of spike trains, per group. |
| [`firingRate`](#firingrate) | Firing rate of each unit in each epoch window, and per group. |
| [`tuningCurve`](#tuningcurve) | Rate against a trial parameter, one curve per series. |
| [`evokedPotential`](#evokedpotential) | Event-locked average of continuous channels, per group. |
| [`unitCorrelation`](#unitcorrelation) | Correlation of every pair of units' per-epoch responses, per group. |
| [`unitSummary`](#unitsummary) | Spike counts and mean rates of a dataset's units or channels. |
| [`probeMapValues`](#probemapvalues) | The unitSummary table's values on the probe, ready for renderProbeMap. |
| **Latency and onset** | |
| [`eventLatency`](#eventlatency) | Each epoch's latency to an event: e.g. a raster's sort key. |
| [`firstSpikeLatency`](#firstspikelatency) | Each epoch's first-spike latency from a spikePSTH result's raster rows, by one of three rules. |
| [`responseOnset`](#responseonset) | A unit's response onset from its PSTH by CUSUM: when its rate departs from the baseline and stays there. |
| [`latencyMethodText`](#latencymethodtext) | A figure's latency block in words: how its first-spike latencies or its response onset are found. |
| **Trial measures** | |
| [`trialMeasure`](#trialmeasure) | One number per trial (or per event) from a trial's events or parameters. |
| [`trialMeasureLabel`](#trialmeasurelabel) | A trial measure in words, e.g. "Stim onset → Platform offset (ms)". |
| [`trialStatsText`](#trialstatstext) | A figure's trial panels' statistics in words: one line per panel, for a caption or a report. |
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
| **Chronux analyses** | |
| [`chronuxSettings`](#chronuxsettings) | Complete, checked settings of a Chronux analysis (the analysis app's Chronux tab). |
| [`chronuxTimeBase`](#chronuxtimebase) | The trials a Chronux analysis averages over: epochs around events, or segments of a stretch. |
| [`chronuxSpectrum`](#chronuxspectrum) | Multitaper power spectra of a signal's channels over trials (Chronux mtspectrumc). |
| [`chronuxSpecgram`](#chronuxspecgram) | Multitaper spectrograms of a signal's channels (Chronux mtspecgramc). |
| [`chronuxCoherence`](#chronuxcoherence) | Multitaper coherence between pairs of a signal's channels (Chronux coherencyc, cohgramc). |
| [`chronuxSpikeSpectrum`](#chronuxspikespectrum) | Multitaper spectra of spike trains over trials (Chronux mtspectrumpt). |
| [`chronuxSpikeSpecgram`](#chronuxspikespecgram) | Multitaper spectrograms of spike trains over aligned trials (Chronux mtspectrumpt, window by window). |
| [`chronuxUnitCoherence`](#chronuxunitcoherence) | Coherence between pairs of spike trains (Chronux coherencypt). |
| [`chronuxSpikeField`](#chronuxspikefield) | Spike-field coherence of spike trains with a signal's channel (Chronux coherencycpt, cohgramcpt). |
| [`chronuxNormalize`](#chronuxnormalize) | A spectrogram against its baseline, frequency by frequency. |
| [`phaseCoherence`](#phasecoherence) | Inter-trial phase coherence (ITPC) of a signal's channels: how alike each frequency's phase is from trial to trial. |
| **Spectrotemporal receptive fields (TORC, DMR)** | |
| [`rippleStimuli`](#ripplestimuli) | Which TORC or DMR each epoch presented: its stimgen generation record. |
| [`rippleStrf`](#ripplestrf) | Spectrotemporal receptive fields from responses to TORCs or dynamic moving ripples. |
| **Dataset browser: epochs of every dataset** | |
| [`epochMatrix`](#epochmatrix) | Every dataset's units or channels around an event, in one matrix: data(row, time, group). |
| [`epochMatrixSettings`](#epochmatrixsettings) | The settings of epochMatrix: defaults, overlay, checks, and the cache identity. |
| [`epochMatrixLabels`](#epochmatrixlabels) | Axis labels, legend text and a description of an epochMatrix result, in words. |
| [`epochMatrixNormalize`](#epochmatrixnormalize) | Normalize an epochMatrix result: each row's trace against its baseline, or to 0 to 1. |
| [`epochMatrixRaster`](#epochmatrixraster) | One row's epochs of an epochMatrix result, trial by trial: its raster, or its signal per epoch. |
| **Dataset browser: whole sessions** | |
| [`sessionData`](#sessiondata) | One dataset on its own clock, not cut into epochs: its spike trains or signal, every trial and digital line. |
| **Toolbox connectors: FieldTrip, mTRF, neuroGLM** | |
| [`epochMatrixFieldTrip`](#epochmatrixfieldtrip) | FieldTrip structures of a result's epochs: raw for a signal, spike for spikes. |
| [`sessionDataFieldTrip`](#sessiondatafieldtrip) | FieldTrip structures of whole sessions: raw for a signal, spike for spikes. |
| [`epochMatrixMTRF`](#epochmatrixmtrf) | mTRF-Toolbox stimulus / response pairs of a result's epochs. |
| [`sessionDataMTRF`](#sessiondatamtrf) | mTRF-Toolbox stimulus / response pairs of whole sessions. |
| [`sessionDataNeuroGLM`](#sessiondataneuroglm) | A neuroGLM experiment struct of one whole-session dataset's spike trains. |
| [`splitTrials`](#splittrials) | Assign trials to cross-validation folds (or a train/test split) in blocks of consecutive trials. |
| **Toolbox connectors: current source density** | |
| [`laminarColumns`](#laminarcolumns) | The laminar columns of a channel table: each shank's sites ordered top to bottom, with depths. |
| [`epochMatrixCSD`](#epochmatrixcsd) | Laminar potentials of a signal result's epochs, by dataset and shank column, for a CSD estimate. |
| [`sessionDataCSD`](#sessiondatacsd) | Laminar potentials of whole sessions, by dataset and shank column, for a CSD estimate. |
| [`icsdEstimate`](#icsdestimate) | Inverse current source density of laminar potentials with the iCSD toolbox. |
| [`kcsdEstimate`](#kcsdestimate) | Kernel current source density of laminar (or planar) potentials with kCSD-python. |
| **Figures** | |
| [`figureObservations`](#figureobservations) | The observations a dataset offers for a figure: its units, its channels, or itself. |
| [`figureSkipReason`](#figureskipreason) | Why a figure, or one of its panels or layers, cannot be computed for a dataset ("" = it can). |
| [`figureSkipRemedy`](#figureskipremedy) | A skip reason in plain words with what to do about it ("" when it has no remedy to give). |
| [`figureEpochs`](#figureepochs) | A figure's own epochs and trial groups, as figureCompute aligns them. |
| [`figurePanelRegistry`](#figurepanelregistry) | How each figure panel type is computed and drawn. |
| [`figurePanelLayers`](#figurepanellayers) | A figure panel's layer results before compute: one per layer of the spec, in order. |
| [`figureCompute`](#figurecompute) | Compute one figure for one observation of one dataset: every panel's layers, no graphics. |
| [`figureDataSpec`](#figuredataspec) | A figure spec without what only its drawing reads: what figureCompute's results depend on. |
| [`figureChronuxSettings`](#figurechronuxsettings) | The Chronux settings of a spectral figure panel, from its options, checked. |
| [`figureAurocCalls`](#figureauroccalls) | The auROC result of a computed figure, for its caption: how it was made and the calls. |
| [`renderFigure`](#renderfigure) | Draw one computed figure: its panels at their places on the page, with one legend and the figure's title. |
| [`figureCaption`](#figurecaption) | One sentence saying what a figure shows over a dataset's observations. |
| [`figureOutputName`](#figureoutputname) | The file name (no extension) of one observation of an exported figure. |
| [`figureLabelVariables`](#figurelabelvariables) | The variables a figure's text may name, such as {Line} or {Response}: what each means, and its value for one figure. |
| **Panel places (free placement)** | |
| [`figureNeighbors`](#figureneighbors) | How a figure's panel rects lie to one another: shared extents, gaps, and which touch which. |
| [`figureRectConvert`](#figurerectconvert) | Places on a figure's page from one unit to another: 0-1 of the page, %, cm, in or px. |
| [`figureAlign`](#figurealign) | Line up some of a figure's panels, or space them evenly: by their boxes, their axes, or their axes with their labels (pure). |
| **Probe figures** | |
| [`figureProbeTiles`](#figureprobetiles) | The tiles of a probe figure on one dataset: its units or channels at their sites on the probe. |
| [`figureProbeCompute`](#figureprobecompute) | Compute a probe figure on one dataset: the whole figure for every tile laid out on the probe, no graphics. |
| [`renderProbeFigure`](#renderprobefigure) | Draw a probe figure: the figure's panels as a small tile at every unit's (or channel's) site on the probe, one page. |
| **Y ranges shared across a run** | |
| [`figureBatchPanels`](#figurebatchpanels) | The ids of a figure's panels whose y range is shared by every observation of a run (yLimMode "batch"). |
| [`figureYExtents`](#figureyextents) | One computed figure's y extents on its panels with a run's shared range (yLimMode "batch"). |
| [`figureBatchYLim`](#figurebatchylim) | The y range every observation of a run shares on each "batch" panel: the union of their extents. |
| **Session figures (across datasets)** | |
| [`sessionTable`](#sessiontable) | One row per dataset of a session figure: who, when, and the label it is drawn with. |
| [`figureSessionObservations`](#figuresessionobservations) | The observations a session figure is drawn for: matched across several datasets. |
| [`figureSessionSkipReason`](#figuresessionskipreason) | Why a session figure cannot be drawn across the sessions ("" = it can). |
| [`figureSessionSpec`](#figuresessionspec) | A session figure's spec as it is computed and drawn: the sessions' rules on trial groups. |
| [`figureSessionCompute`](#figuresessioncompute) | Compute a session figure for one matched observation: per session, then each layer merged. |
| [`combineSessions`](#combinesessions) | Merge one layer's per-session results into one result of the same kind. |
| [`writeAnalysisData`](#writeanalysisdata) | Save a data struct (a session figure's: EphysAnalysisRunner.runSessionFigure) as a .mat file. |
| **Figure settings** | |
| [`figureSettingParts`](#figuresettingparts) | The parts of a figure's settings that copy from one figure to others: the top of the Copy figure settings tree. |
| [`figureSettingItems`](#figuresettingitems) | Every setting of a figure that copies to other figures (or into a design), one by one. |
| [`figureRoleSettings`](#figurerolesettings) | The figure editor's settings that control a drawn part, most likely first. |
| [`copyFigureSettings`](#copyfiguresettings) | Give figures TO the settings KEYS of figure FROM, setting by setting. |
| [`figureLookToDesign`](#figurelooktodesign) | Give plot design D the look settings KEYS of figure FIG. |
| **Figure sizes and pages** | |
| [`figureExportSize`](#figureexportsize) | The page a figure is exported on: [width height] in cm. |
| [`figureSizePresets`](#figuresizepresets) | The suggested page sizes of the Figures tab's Size drop-down. |
| [`figureSizeParse`](#figuresizeparse) | A page size typed or picked: "6 x 4 in", "1200x800 px", "15 x 10", a suggestion's label. |
| [`figureSizeText`](#figuresizetext) | A page size as the Size drop-down shows it: "7 x 4.5 in". |
| [`figureSizeConvert`](#figuresizeconvert) | Page lengths from one unit to another: "px", "in" or "cm". |
| [`pageItems`](#pageitems) | The items on one page of a grid, and a near-square grid for them. |
| [`reportPageLayout`](#reportpagelayout) | Where figure pages of given sizes go on one report sheet. |
| **Renderers and colors** | |
| [`renderHeatmap`](#renderheatmap) | Units or channels by time, one tile per group. |
| [`renderProbeMap`](#renderprobemap) | Draw values on the probe: one per unit, or one per site. |
| [`renderCorrMap`](#rendercorrmap) | Unit-by-unit correlation matrices, one tile per group. |
| [`renderWaveforms`](#renderwaveforms) | Draw each unit's waveform: a tile per unit, or at its place on the probe. |
| [`renderChronux`](#renderchronux) | Draw a Chronux analysis (the analysis app's Chronux tab). |
| [`blueWhiteRed`](#bluewhitered) | Diverging colormap: blue through white to red. |
| [`namedColor`](#namedcolor) | The RGB row of a color name or #RRGGBB code; an error for anything else. |
| [`colorLimits`](#colorlimits) | A map's color limits: fixed numbers, or ends taken from the data drawn (min, max, a percentage of either). |
| **Figure export and reports** | |
| [`newExportFigure`](#newexportfigure) | An invisible classic figure of the export size, to render into. |
| [`drawExportPage`](#drawexportpage) | Draw one page and write what a run needs of it: figure files, the HTML image, the PDF page. |
| [`exportFigure`](#exportfigure) | Write a figure as PNG, EPS, SVG and / or PDF. |
| [`figureFileName`](#figurefilename) | Fill the {Token} placeholders of a file-name or folder pattern. |
| [`figureFileTokens`](#figurefiletokens) | The tokens an export pattern may name, such as {Name} or {Plot}: what each means. |
| [`newAnalysisReport`](#newanalysisreport) | An empty report to collect datasets and figures into. |
| [`addReportDataset`](#addreportdataset) | Start a dataset's section of a report. |
| [`addReportSection`](#addreportsection) | Start a section of a report that is not one dataset's (e.g. "Across sessions"). |
| [`addReportFigure`](#addreportfigure) | Add one figure to the current dataset of a report. |
| [`reportSummaryTables`](#reportsummarytables) | The tables a report shows at the top of a dataset. |
| [`reportImage`](#reportimage) | One drawn page as the HTML report embeds it. |
| [`reportPdfPage`](#reportpdfpage) | One drawn page as the PDF report holds it: a vector PDF file. |
| [`writeHtmlReport`](#writehtmlreport) | Write a report as one self-contained HTML file. |
| [`writePdfReport`](#writepdfreport) | Write a report as one multi-page PDF. |
| **App helpers** | |
| [`buttonIcon`](#buttonicon) | The file of a button's or a section header's icon: analysis/icons/buttons/&lt;NAME&gt;.svg. |
| [`toolboxAvailable`](#toolboxavailable) | Whether a MathWorks toolbox is installed and licensed. |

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
                      there is none), plus every derived event of the
                      behavior file (derivedEvents)
    derivedEvents     the behavior file's derived events (deriveEvents'
                      D: name, line, conditions, combine, expression,
                      description, intervals, ...; 1 x 0 without). Each
                      is a line of events and of every trial's
                      TrialEvents, so it aligns like a recorded line; one
                      marked InDataset is also a logical trial column
    artifacts         [k x 2] [tStart tEnd) s on the continuous clock (row
                      r at (r-1)/Fs): the artifact periods the Signals
                      step erased (the extract's info.artifacts.intervals;
                      zeros(0,2) when none). epochTable drops the epochs
                      that touch one, for spike plots too. Only these
                      periods count: with Signals.BlankArtifacts off the
                      periods erased before sorting or detection are not
                      here
    tags              the dataset's tags (the manifest's tags, TagSet): a
                      1 x N cellstr, sorted, lowercase; {} when none or
                      without a manifest
    variables         the dataset's variables (the manifest's variables,
                      DatasetVariables.values): a struct with a field per
                      variable holding its value, S.probeDepth = 1200;
                      struct() when none
    variableInfo      table, a row per variable: Name, Label, Value (a
                      cell), Units, Description, Created, Updated
                      (DatasetVariables.info); no rows when none
    invertedLines     lines whose polarity was inverted
    lines             table: Line, Count, MeanDurationSec, First, Last,
                      Inverted, Derived (a derived event's description,
                      "" for a recorded line)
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
                      kcoords) from the manifest's probe.file (DatasetOutputs.probeFile);
                      without one, the map the sort used (its
                      channel_map.npy, channel_positions.npy and
                      channel_shanks.npy, the same fields); else []
    probeSource       "manifest" | "sorting" | "": where probe came from
    hasUnits          the sorting folder holds sorted units
    hasDetected       the spikes file holds threshold detections
    spikesFile        the spikes file ("" when none)

  See also DatasetOutputs, selectTrials, resolveEvents, epochTable,
  selectUnits, selectChannels.
```

</details>

### outputTags

```matlab
tags = outputTags(out)
```

A dataset's tags from its manifest, without loading a source.

Source: [analysis/outputTags.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/outputTags.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `out` | `(1,1) DatasetOutputs` | *(required)* |  |

<details><summary>Help text</summary>

```text
  TAGS = outputTags(OUT) for a DatasetOutputs reads the manifest's tags
  key (TagSet.parse) and returns the tag set: a 1 x N cellstr, sorted,
  lowercase; {} when the manifest has no tags, there is no manifest or
  it cannot be read. It is what loadAnalysisSource puts in SRC.tags,
  for callers that list many datasets and must not load each one's
  events (the Data tab, EphysAnalysisRunner.sessionTable). The manifest
  is read once per DatasetOutputs with CacheData.

  See also loadAnalysisSource, TagSet, DatasetOutputs.
```

</details>

### outputVariables

```matlab
vars = outputVariables(out)
```

A dataset's variables from its manifest, without loading a source.

Source: [analysis/outputVariables.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/outputVariables.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `out` | `(1,1) DatasetOutputs` | *(required)* |  |

<details><summary>Help text</summary>

```text
  VARS = outputVariables(OUT) for a DatasetOutputs reads the manifest's
  variables key (DatasetVariables.parse) and returns the set: a struct
  with a field per variable, each an entry (label, value, units,
  description, created, updated); struct() when the manifest has no
  variables, there is no manifest or it cannot be read. DatasetVariables
  .values(VARS) gives the values alone (VARS.probeDepth = 1200) and
  DatasetVariables.columns({VARS1, VARS2, ...}) a table column per
  variable. It is what loadAnalysisSource puts in SRC.variables and
  SRC.variableInfo, for callers that list many datasets and must not
  load each one's events (the Data tab, EphysAnalysisRunner.sessionTable).
  The manifest is read once per DatasetOutputs with CacheData.

  See also outputTags, loadAnalysisSource, DatasetVariables, DatasetOutputs.
```

</details>

### outputsStamp

```matlab
[stamp, sorted] = outputsStamp(out)
```

Text that changes when a dataset's outputs change: the names, sizes and times of its files.

Source: [analysis/outputsStamp.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/outputsStamp.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `out` | `(1,1) DatasetOutputs` | *(required)* |  |

<details><summary>Help text</summary>

```text
  STAMP = outputsStamp(OUT) for a DatasetOutputs is one line per file,
  "<kind> <name> <bytes> <modified>", sorted and joined by newlines, of
    - the files refresh found (OUT.Candidates, kept in memory) of the
      kinds extract (the signal files), spikes, behavior
      (<Name>_behavior.mat), manifest and artifacts, plus the names of
      the spikes and extract files in effect (a pinned path too);
    - the files of the sorting folder (OUT.SortingDir) that a new sort
      or phy curation rewrites: params.py, spike_times.npy,
      spike_clusters.npy, spike_templates.npy, channel_map.npy,
      channel_positions.npy, channel_shanks.npy and every cluster_*.tsv
      (cluster_group.tsv, cluster_info.tsv, cluster_KSLabel.tsv, ...).
  Only file names go in, not their folders, so the stamp stays the same
  when the outputs are copied or moved with their times (robocopy,
  OutputTransfer). DatasetRuns keeps the stamp with each result (run's
  StampFcn): a result whose stamp differs is computed again, and a
  dataset kept as skipped is tried again. The pipeline rewrites the
  manifest after each output, so any step run again changes the stamp;
  so does a tag edit, which is written to the manifest too.

  [STAMP, SORTED] = outputsStamp(OUT) also says whether the sorting
  folder holds params.py: OUT.has("sorting"), from the same listing.

  I/O: the candidates cost nothing (OUT is refreshed first only when it
  never has been). The sorting folder costs finding it (OUT.SortingDir:
  nothing when the dataset names its sort folder, else the checks
  OUT.has("sorting") makes too) and one listing of it (two when it is a
  run folder holding kilosort4\, as EphysDataset.resolvePhyDir reads
  it), which replaces the params.py checks of has("sorting").

  Not seen: a change after OUT was refreshed to a file of the first list
  (refresh, or scan again), a file outside the outputs (the probe map's
  .json edited in place; processing the dataset again with a new map
  rewrites the manifest, which is seen), and a file rewritten with the
  same size and modification time.

  See also DatasetRuns, DatasetOutputs, epochMatrix, DatasetBrowser.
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
| `stitchGapSec` | `(1,1) double` | *(none: absent unless given)* |  |
| `refractorySec` | `(1,1) double` | *(none: absent unless given)* |  |
| `timeRange` | `(1,2) double` | *(none: absent unless given)* |  |
| `offsetSec` | `(1,1) double` | *(none: absent unless given)* |  |
| `offsetParam` | `(1,1) string` | *(none: absent unless given)* |  |
| `offsetParamUnit` | `(1,1) string` | *(none: absent unless given)* |  |
| `sequence` |  | *(none: absent unless given)* |  |
| `alignStep` | `(1,1) double` | *(none: absent unless given)* |  |

<details><summary>Help text</summary>

```text
  REF = eventRef(Name=Value) or eventRef(S, Name=Value) returns a complete,
  checked event reference: the fields of EphysAnalysisConfig.defaults
  ("EventRef"), overlaid with struct S (e.g. from a config) and then with
  the Name=Value options. eventRef("Platform") is short for
  eventRef(line="Platform").

  An event can be a sequence of events:
    eventRef(line="Trial", edge="offset", sequence=struct('line', "Trough"))
  aligns to the first Trough onset after each trial's end (before the next
  trial), and
    eventRef(line="Stim", sequence=struct('line', "Trough", 'maxGapSec', 1), alignStep=0)
  to the stimuli that a Trough onset follows within 1 s.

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
    stitchGapSec    intervals of the line at most this far apart (the end
                    of one to the start of the next) become one interval,
                    first onset to last offset: a sensor's dropouts in
                    one visit (default 0: none)
    refractorySec   an interval that starts less than this after the
                    interval before it ends is dropped: a brief re-entry
                    is not a new event, and the interval before keeps
                    its offset (default 0: none). Stitching comes first,
                    and both come before the length filter and
                    everything else, over the whole recording
                    (resolveEvents)
    timeRange      [a b] s: keep intervals whose chosen edge lies in this
                    range, relative to the trial onset in trial scope and to
                    the recording start in recording scope
    offsetSec       added to every resulting event time
    offsetParam     "" (default) or a numeric trial parameter, e.g.
                    "RespLatency": each event is moved by its trial's
                    value of it (in offsetParamUnit), so epochs can be
                    aligned to a per-trial time such as the response
                    (RespWindow onset + RespLatency). Needs paired trials;
                    an event outside the trials, or whose trial has no
                    finite value (a miss's RespLatency), is dropped
    offsetParamUnit "ms" (default, as Epsych2 stores times) or "s"
    sequence        steps that must follow each event of line / edge
                    (default none): a struct array of
                    EphysAnalysisConfig.defaults("SequenceStep"), each
                      relation   "followedBy" (default): the step's event
                                 must come; "notFollowedBy": it must not
                      line, edge the step's line ("Trial" = the trial
                                 line) and edge
                      n          followedBy: the nth such event (default 1)
                      maxGapSec  within this long after the event before
                                 (default Inf)
                      minDurationSec, maxDurationSec   count only
                                 intervals of this length
                      stitchGapSec, refractorySec   the step's line
                                 stitched and past its refractory period
                                 first, as the two fields above
                    Each step searches from the event before it (the line's
                    own, or the last followedBy step's), never past the
                    next trial's onset when the dataset has paired trials.
                    An event whose sequence does not complete is left out
                    before which picks, so which "first" is the first
                    event that the sequence follows (see resolveEvents)
    alignStep       which event of the sequence is the epoch's: 0 = the
                    line's own (the steps are then conditions), k =
                    sequence(k) (a followedBy step), Inf (default) = the
                    last followedBy step. The trial is always the one
                    holding the line's own event

  Event times are the digital-event convention t = row/Fs, polarity
  applied (see pairEpsychTrials); epochTable adds each event's time on
  the continuous clock of the signals and spikes (t0Continuous). Errors:
  eventRef:BadValue, eventRef:UnknownField.

  See also resolveEvents, epochTable, epochWindow, trialSelection.
```

</details>

### resolveEvents

```matlab
[t, trial, k, shift, nNoValue, nNoSequence] = resolveEvents(src, ref, mask)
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
  [T, TRIAL, K, SHIFT, NNOVALUE, NNOSEQUENCE] = resolveEvents(SRC, REF, MASK)
  returns, for the dataset SRC (loadAnalysisSource) and the eventRef REF,
    T      [n x 1] event times, s (the digital-event convention t = row/Fs
           of the recording, src.fs; polarity applied, plus
           REF.offsetSec and SHIFT), ascending
    TRIAL  [n x 1] row of src.trials each event belongs to (NaN outside
           any trial)
    K      [n x 1] which interval of its trial (trial scope) or of the
           recording (recording scope) the event came from, 1-based,
           counted after the duration / time-range filters
    SHIFT  [n x 1] what REF.offsetParam added to each event, s (its
           trial's value of the parameter; 0 without offsetParam)
    NNOVALUE  how many events REF.offsetParam dropped: outside the
           trials, or on a trial without a finite value
    NNOSEQUENCE  how many events REF.sequence cost (below)

  An interval belongs to the trial whose [TrialOnset, TrialOffset + 1/Fs]
  holds its REF.edge (the edge before REF.offsetSec), in both scopes:
  TrialOffset is the last high row of the trial line, so an edge on the
  first low row after it (TrialOffset + 1/Fs) is still the trial's own.
  An interval that spans several trials counts once, for the trial holding
  its onset (or offset), never for every trial it overlaps; an edge on
  the boundary of two touching trials belongs to the earlier one
  (containingTrial).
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

  With REF.stitchGapSec or REF.refractorySec above 0 the line is cleaned
  first, over the whole recording in both scopes (cleanIntervals):
  intervals at most stitchGapSec apart become one, then an interval that
  starts less than refractorySec after the one before ends is dropped.
  The duration filter and everything after see the cleaned intervals. A
  sequence step's own two settings clean that step's line the same way.

  With REF.sequence, the line's events are found as above and each is
  kept only when its sequence completes: every followedBy step's event
  comes after the event before it (within the step's maxGapSec) and no
  notFollowedBy step's does, never looking past the next trial's onset
  (paired trials). Steps read the whole recording's intervals, so a step
  after the trial's end (a Trough onset after TrialOffset) is found. The
  duration / time-range filters and REF.which apply to the line's own
  events, REF.which after the sequence: which "first" is the first event
  the sequence follows. The time returned is the event REF.alignStep
  names (the last followedBy step's by default); TRIAL and K stay those
  of the line's own event. NNOSEQUENCE counts the picks the sequence
  cost: per trial (trial scope) or over the recording, those REF.which
  would have made without it less those it made; with which "all", every
  event the sequence does not follow (in recording scope, of the kept
  trials when MASK is given).

  With REF.offsetParam (e.g. "RespLatency", REF.offsetParamUnit "ms")
  each event is then moved by its trial's value of that parameter: the
  trial is still the one holding the unshifted edge, and the events
  without a value are dropped (NNOVALUE). The events are sorted after the
  shift.

  Errors: resolveEvents:NoTrials (trial scope, or offsetParam, without
  paired trials), resolveEvents:NoLine (no such line),
  resolveEvents:NoParam / resolveEvents:BadParam (offsetParam is not a
  numeric trial column), resolveEvents:NoEvents (nothing left).

  See also eventRef, epochTable, selectTrials.
```

</details>

### eventRefLabel

```matlab
s = eventRefLabel(ref, opts)
```

An event reference's event in words, e.g. "Trial offset then Trough onset".

Source: [analysis/eventRefLabel.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/eventRefLabel.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `ref` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Detail` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  S = eventRefLabel(REF) names the line and edge of the eventRef REF
  ("Stim onset") and, with a sequence, each step after it: "then
  <line> <edge>" for a followedBy step ("then 2nd Trough onset within
  1 s"), "with no <line> <edge>" for a notFollowedBy one. When the epoch
  is aligned to another event than the last step's, the label says
  which: "Stim onset then Trough onset within 1 s (aligned to Stim
  onset)". Captions, titles, raster-mark legends and the app use it.

  S = eventRefLabel(REF, Detail=true) also says which of the events
  (REF.which "last" or "nth": "last Platform offset", "2nd Trough
  onset") and its shifts (" + RespLatency (ms)", " +0.05 s"):
  eventLatency's and trialMeasureLabel's words.

  See also eventRef, figureCaption, renderFigure, eventLatency, trialMeasureLabel.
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
| `excludeArtifacts` | `(1,1) logical` | *(none: absent unless given)* |  |
| `minArtifactSec` | `(1,1) double` | *(none: absent unless given)* |  |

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
                  Miss, CR, FA, Abort, Reward, Punish, NoResponse, Response)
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
    maxGroups     more groups than this is an error (default 100)
    excludeArtifacts   true (default): leave out the epochs whose window
                  touches an artifact period (src.artifacts, the periods
                  the Signals step erased); false: keep them (epochTable
                  flags them in its artifact column)
    minArtifactSec   only artifact periods at least this long count
                  (default 0: every one), for excludeArtifacts and the
                  artifact column alike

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
  it is one of the listed rows. Groups follow groupOrder; colors come
  from groupColors (a numeric parameter with more than two values runs
  through parula, anything else uses lines; one ungrouped set is dark
  gray).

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
                 computed as (r-1)/Fs (+ REF.offsetSec and the
                 REF.offsetParam shift) so that it equals the time of a
                 spike in that sample exactly. The compute functions
                 align signals and spikes to it
    t1           the stop event (WIN.stop), s; NaN without one
    tStart, tStop   the window, on the clock of t0: [t0+pre, t0+post]
                 ("fixed") or [t0+pre, t1+post] ("between")
    duration     tStop - tStart
    complete     the window lies inside the recording (0 .. durationSec)
                 and, in "between" mode, has its stop event
    artifact     the window, on the continuous clock (shifted by
                 t0Continuous - t0), touches one of src.artifacts, the
                 periods the Signals step erased, at least
                 SEL.minArtifactSec long (always false when those epochs
                 are left out: SEL.excludeArtifacts and Artifacts="drop")
    groupIndex, group   the epoch's group (row / label of G)
    <groupBy parameters and Columns>   the trial's values
  G is selectTrials' groups table with n replaced by the number of epochs
  in each group and nTrials added (the kept trials of the group).

  The events are those of resolveEvents: an interval belongs to the trial
  that holds its edge, and REF.offsetParam moves each event by its
  trial's value of that parameter (events without one are dropped:
  nDroppedNoValue), and REF.sequence keeps the events its steps follow,
  at the step REF.alignStep names (the others: nDroppedNoSequence). The
  stop event of an epoch is the first
  (REF.which of WIN.stop) stop event at or after t0: in the same trial
  when the epoch has one (stop scope "trial" or "auto"), among the
  intervals overlapping that trial (its TrialEvents), so the offset of an
  interval that runs on past the trial still ends the epoch; else over
  the recording. A stop event with its own offsetParam is moved by the
  epoch's trial's value (none, t1 NaN, when that trial has no value). A
  stop event with a sequence is the first of its line's events at or
  after t0 whose sequence follows, at its alignStep.
  In recording scope the selection applies as follows. The pairing flags
  (SEL.pairingFlags, default "ok") always apply to an event inside a
  trial: one in a trial whose PairingFlag is not listed (unpaired,
  partial, cut) is dropped. An event outside every trial (a line that
  fires between trials) has no flag, so it is kept, unless the selection
  also has a filter, response, trials or groupBy: those need the trial's
  values, and then only events in the kept trials remain. In trial scope
  only the kept trials have events.

  Options
    Window       epochWindow (default epochWindow())
    Selection    trialSelection (default trialSelection())
    Incomplete   "drop" (default): drop epochs that are not complete;
                 "keep": keep them (evokedPotential then pads with NaN)
    Artifacts    "drop" (default): drop the epochs that touch an
                 artifact period (src.artifacts) when the selection says
                 so (SEL.excludeArtifacts), for signal and spike plots
                 alike; "keep": keep them whatever the selection says,
                 flagged in the artifact column
    Baseline     [b0 b1] s from t0 ([] = none, the default): the baseline
                 window the compute functions read. Where it reaches
                 outside the window, the recording-edge and artifact
                 tests cover it too: an epoch whose baseline starts
                 before 0 s or ends after the recording is incomplete
    Columns      further trial columns to copy onto each epoch (e.g. the
                 tuning parameter)

  E.Properties.UserData holds ref, window, selection, scope, nEvents,
  nDroppedNoValue (events REF.offsetParam dropped: no value on their
  trial; not in nEvents), nDroppedNoSequence (events REF.sequence cost,
  resolveEvents; not in nEvents), nDroppedNoStop, nDroppedEdge, nDroppedArtifact,
  nTrials, nTrialsSelected and dataset.
  Errors: epochTable:NoEpochs (every event dropped), epochTable:NoColumn,
  epochTable:NoRate (src.fs unknown), and those of resolveEvents /
  selectTrials.

  See also eventRef, epochWindow, trialSelection, resolveEvents, spikePSTH,
  evokedPotential, firingRate.
```

</details>

### epochSpikes

```matlab
S = epochSpikes(spikeTimes, E)
```

The spikes inside each epoch's window, s from its event.

Source: [analysis/epochSpikes.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/epochSpikes.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `spikeTimes` |  | *(required)* |  |
| `E` | `table` | *(required)* |  |

<details><summary>Help text</summary>

```text
  S = epochSpikes(ST, E) cuts the spike trains ST ({nUnits x 1} spike
  times, s, on the continuous clock: selectUnits; or one vector) into the
  epochs of E (epochTable): S{e, u} is unit u's spikes inside epoch e's
  window [tStart, tStop], s from the epoch's event, a column, in time
  order. As spikePSTH's raster, the spikes are taken relative to
  t0Continuous, the event on the spikes' clock, so a spike in the
  event's own sample is at 0; the window, given on the clock of t0, is
  moved there by the same shift. Both ends are in (a spike within 1e-9 s
  of an end counts), and a spike inside two overlapping windows is in
  both. Pure: no I/O, no graphics.

  See also epochTable, figureEpochs, selectUnits, spikePSTH, epochEvents.
```

</details>

### epochEvents

```matlab
M = epochEvents(src, E, opts)
```

The events of digital lines inside each epoch: raster marks.

Source: [analysis/epochEvents.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/epochEvents.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `E` | `table` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Lines` | `(1,:) string` | `string.empty(1, 0)` |  |
| `Edge` | `(1,1) string` | `"onset"` | `mustBeMember(opts.Edge, ["onset" "offset" "both"])` |
| `Scope` | `(1,1) string` | `"window"` | `mustBeMember(opts.Scope, ["window" "trial"])` |
| `Sequences` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  M = epochEvents(SRC, E, Lines=, Edge=, Scope=) finds, for every epoch of
  E (epochTable) of the dataset SRC (loadAnalysisSource), the onsets
  and / or offsets of each line in Lines that fall in the epoch's window
  [tStart, tStop]: every one of them, so a trial with several beam
  crossings or licks gets a mark for each. Pure: no I/O, no graphics.

  Options
    Lines   digital lines (src.events; "Trial" = the paired trial line)
    Edge    "onset" (default) | "offset" | "both"
    Scope   "window" (default): every event in the epoch's window;
            "trial": only those inside the epoch's own trial,
            [TrialOnset, TrialOffset] (an epoch outside the trials gets
            none); a sequence's events: those whose own trial (the one
            holding the sequence's first event) is the epoch's
    Sequences  event references with sequences (eventRef, a struct
            array or a cell of them): each one's events (resolveEvents
            over every trial, at its alignStep) are marked like a line's,
            e.g. the first Trough onset after each trial's end. Edge does
            not apply to them

  M is a 1 x (lines x edges + sequences) struct array, line by line,
  onset before offset, then the sequences, with fields
    line    the line (a sequence: its aligned step's line)
    edge    "onset" | "offset" (a sequence: its aligned step's edge)
    label   "<line> <edge>", e.g. "Trough onset" (the aesthetics group);
            a sequence's eventRefLabel, e.g. "Trial offset then Trough
            onset"
    epoch   [k x 1] the epoch (row of E) of each event
    t       [k x 1] its time from the epoch's event t0, s
  Times are the digital-event times of src.events (t = row/Fs, polarity
  applied), on the clock of E.t0, so a mark sits where the spikes of
  that sample sit in the raster (spikePSTH aligns them to
  t0Continuous). Errors: epochEvents:NoLine, epochEvents:NoTrials (scope
  "trial", or "Trial", without paired trials).

  See also epochTable, spikePSTH, figureCompute.
```

</details>

### eventMarkRef

```matlab
ref = eventMarkRef(marks)
```

The event references of raster event marks, without their look.

Source: [analysis/eventMarkRef.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/eventMarkRef.m)

<details><summary>Help text</summary>

```text
  REF = eventMarkRef(MARKS) is the 1 x n EventRef struct array of the
  EventMark structs MARKS (Plot.rasterEvents): each mark's fields but its
  look (marker, size, color and the span's spanStyle, spanWidth,
  spanAlpha), so eventRef, eventRefLabel and epochEvents take them.

  See also epochEvents, rasterMarkLabels, rasterMarkLooks.
```

</details>

### rasterMarkLabels

```matlab
labels = rasterMarkLabels(marks)
```

The labels of a plot's raster event marks, in drawing order.

Source: [analysis/rasterMarkLabels.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/rasterMarkLabels.m)

<details><summary>Help text</summary>

```text
  LABELS = rasterMarkLabels(MARKS) names each mark of Plot.rasterEvents
  MARKS (EventMark structs) by its eventRefLabel, as epochEvents labels it
  (and R.rasterEvents holds it): "Trough onset", "Trial offset then
  Trough onset", ... A 1 x n string. The legend and the aesthetics
  editor's groups go by these labels.

  See also epochEvents, rasterMarkLooks, eventRefLabel.
```

</details>

### rasterMarkLooks

```matlab
L = rasterMarkLooks(marks, labels)
```

How each raster event mark is drawn.

Source: [analysis/rasterMarkLooks.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/rasterMarkLooks.m)

<details><summary>Help text</summary>

```text
  L = rasterMarkLooks(MARKS, LABELS) gives, for the M-th mark LABELS(M)
  (R.rasterEvents' labels, in their order), a struct with marker, size
  and color ([r g b]): those of the EventMark in MARKS (Plot.rasterEvents)
  with that label (rasterMarkLabels), the first if several share it. A
  color "" is the mark's automatic color (rasterMarkColor's M-th). A
  label no mark has gets EventMark's default marker and size and its
  automatic color.

  See also rasterMarkLabels, epochEvents, renderFigure.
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
    merge     source "detected": with enabled, the channels of neighboring
              sites that hold one neuron's spikes are joined into one
              "unit" (groupDetected: the refractory gap between two
              channels' events; radiusUm, refractoryMs, flankMs,
              minExpected, maxRatio and alpha are its options). A unit is
              named for its channel with the largest waveform (channel,
              unitId, label, with "+n" for the n channels joined to it)
              and holds every spike of the group once. META gains nSites
              (channels joined) and sites (their recording channels,
              "3,4,12"). The ids / channels / shanks filters then see the
              unit's own channel. Needs the Spikes step's Coincidence
              "remove" or "tag" (groupDetected:NoCoincidence otherwise)
    quality  good-unit criteria (unitQualityCriteria's fields) and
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
  selectUnits:BadSource, selectUnits:BadResponse, and groupDetected's, responseStats', aurocCurves' and epochTable's.

  See also loadAnalysisSource, spikePSTH, firingRate, unitSummary, responseStats, responseEpochs, aurocCurves, groupDetected.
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
| `Rate` | `double` | `[]` | `mustBeScalarOrEmpty, mustBePositive` |
| `Filter` |  | `[]` |  |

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

  Rate=R (Hz; [] = the rate on file, the default) brings the columns to
  the lower rate R first (DatasetOutputs.resampled: resampleSignal's
  anti-aliasing low-pass, zero phase, so content up to 0.38 x FS passes
  unchanged and nothing above the new Nyquist folds back into it); FS is
  then the rate reached and Y a new array of those columns. With the
  outputs' CacheData each column is resampled once and kept. R at or
  above the rate on file changes nothing. The figures read their
  signals so (EphysAnalysisConfig's Source.Downsample).

  Filter=F (a SignalFilter, or a list applied in order; [] = none, the
  default) filters each column over the whole recording, at the rate
  read (after Rate), before anything is cut into epochs
  (DatasetOutputs.prepared: SignalFilter.apply). Y is then a new array
  of those columns; with the outputs' CacheData each column is filtered
  once and kept. A filter that cannot run at that rate (a cutoff at or
  above its Nyquist frequency) raises SignalFilter:Unusable. The
  figures read their signals so (the config's Source.SignalFilter, then
  a panel's options.filter).

  The whole signal is read once per dataset (a MUA at 2 kHz x 64 channels
  x 1 h is ~1.8 GB in single), so load one signal at a time and clear the
  outputs' cache between datasets (EphysAnalysisRunner does). With every
  channel in order (CH [] or 1:nChannels) Y is the cached signal itself,
  not a copy; only a subset or a new order makes one.

  Errors: selectChannels:NoSignal, selectChannels:BadChannels.

  See also loadAnalysisSource, evokedPotential, DatasetOutputs, resampleSignal, SignalFilter.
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
| `Template` | `(1,1) logical` | `false` |  |
| `Check` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  W = unitWaveforms(SRC, META, Source=, MaxSpikes=, Template=, Check=) takes the dataset SRC
  (loadAnalysisSource) and the units META (selectUnits' table, one row
  per unit, in the plot's order) and gives each unit's waveform:
    Source "units" (sorted units, by META.unitId): at most MaxSpikes of
      the unit's spikes, picked at random (the same ones each time), cut
      on its peak channel from the data the sort read and prepared as
      Kilosort4 saw them (DatasetOutputs.readWaveforms,
      EphysDataset.readPhyWaveforms), and their mean. When they cannot be
      read (the sorted .bin is not there) the unit's template
      (units.templateWaveform) is its mean, with no spikes; the warning
      unitWaveforms:Templates and W.note say why. With Template=true
      (a waveform setting's mode "template") only the templates are
      read, no spikes.
    Source "detected" (a channel's threshold detections, by
      META.unitId = the channel): the waveforms the spikes file keeps
      (the Spikes step's Waveforms option), MaxSpikes of them at random,
      and the mean of them all. A spikes file without waveforms gives
      none: the warning unitWaveforms:NoWaveforms and W.note say so.
      Detections have no template: Template=true gives none, and W.note
      says so.
  With SRC.outputs' CacheData (loadAnalysisSource's) the spikes are read
  once per unit and count, so a redraw does not read them again. Check is
  a function handle called with no input before each unit (default []); it
  may throw to stop (the app's Cancel button).

  W fields (one row per unit of META)
    timeMs     {nU x 1} [nt x 1] ms from the spike (0 = its sample)
    mean       {nU x 1} [nt x 1] the mean waveform ([] when none)
    sd         {nU x 1} [nt x 1] the SD of the spikes the mean is over
               ([] for a template, or none)
    nMean      [nU x 1] how many spikes the mean is over (0 for a
               template, or none)
    spikes     {nU x 1} [nt x k] the spikes, k <= MaxSpikes ([] for a
               template, or none)
    from       [nU x 1] "spikes" | "template" | "none"
    units      [nU x 1] what the values are: "uV", "bin" (the sorted
               .bin's units), "whitened" (see readPhyWaveforms), "" (none)
    total      [nU x 1] the unit's spikes in the whole recording (0 for none),
               however few of them are drawn
    note       "" or why some units have no spikes
    maxSpikes  MaxSpikes

  See also selectUnits, DatasetOutputs.readWaveforms,
  EphysDataset.readPhyWaveforms, renderWaveforms, renderFigure.
```

</details>

### probeOrder

```matlab
order = probeOrder(meta, n, style)
```

Row order of N units or channels from the probe: shank, then depth.

Source: [analysis/probeOrder.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/probeOrder.m)

<details><summary>Help text</summary>

```text
  ORDER = probeOrder(META, N, STYLE) sorts by shank (ascending) when
  STYLE.SortShank, then, within a shank, top of the probe first (y
  descending) when STYLE.SortDepth, then by channel. With neither, or
  without the column a key needs (shank, y), ORDER is 1..N as listed; so it
  is when META is no table of N rows.
```

</details>

### groupDetected

```matlab
G = groupDetected(D, opts)
```

Which detection channels hold the spikes of one neuron.

Source: [analysis/groupDetected.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/groupDetected.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `D` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Positions` |  | `[]` |  |
| `RadiusUm` | `(1,1) double` | `NaN` | NaN: the file's Coincidence radius |
| `RefractoryMs` | `(1,1) double` | `1.5` | `mustBePositive` |
| `FlankMs` | `(1,2) double` | `[5 30]` | `mustBeNonnegative` |
| `MinExpected` | `(1,1) double` | `20` | `mustBeNonnegative` |
| `MaxRatio` | `(1,1) double` | `0.25` | `mustBeNonnegative` |
| `Alpha` | `(1,1) double` | `0.001` | `mustBeNonnegative` |

<details><summary>Help text</summary>

```text
  G = groupDetected(D) takes the Spikes step's detected struct D (ts, info,
  channels) and joins the channels of neighboring sites whose events behave
  as one spike train: the spikes of one neuron that landed on different
  sites, because the deepest site changes from spike to spike. The Spikes
  step keeps a spike once (Coincidence "remove" or "tag", spikes within its
  jitter on sites within its radius are copies of one) but cannot say which
  channel a neuron belongs to.

  The test is the refractory period. Two trains of one neuron, cut in two
  by the site that won, hold no pair of events closer than the neuron's
  refractory period, however busy they are. For each pair of neighboring
  sites the events of one that follow an event of the other by more than
  the Coincidence jitter (shorter lags were taken out by the step) and at
  most RefractoryMs are counted, and compared with the count that lags
  FlankMs from the event would give for the same width (the flank: the
  rates, not the neuron, set it). Two neurons fire close together by
  chance at the flank's rate. The pair is joined when
    expected >= MinExpected     enough events to see a gap
    observed <= MaxRatio * expected
    poisscdf(observed, expected) <= Alpha
  Joined pairs make a graph; its connected components are the groups.
  Channels that are no one's neighbor, or too sparse to test, stay alone.

  A group's channel is the one whose events have the largest mean |amplitude|
  (D.info.amplitude, the trough's: the largest waveform); its spikes are the
  events of all the group's channels, each once. With the tags of
  Coincidence "tag" (info.primary), the copies are left out first, for every
  channel.

  Options
    Positions       [nChan x 2] site x, y in um, NaN off the probe
                    (default: D.info.coincidence.positions)
    RadiusUm        sites this close on the probe are neighbors (default:
                    the Coincidence radius of the file,
                    D.info.coincidence.radiusUm, else 50)
    RefractoryMs    longest lag counted in the gap (1.5)
    FlankMs         [from to] ms, the lags that give the expected count ([5 30])
    MinExpected     fewest expected events in the gap to test a pair (20)
    MaxRatio        largest observed / expected of a joined pair (0.25)
    Alpha           largest Poisson p of a joined pair (0.001)

  G fields
    group       [nChan x 1] group number of each channel
    members     {nGroups x 1} channel positions (in D.channels) of each group
    best        [nGroups x 1] each group's channel position (its largest)
    times       {nGroups x 1} the group's spike times, s, ascending
    pairs       table, one row per tested pair: A, B (channel positions), nA, nB,
                observed, expected, ratio, p and joined
    keep        {nChan x 1} logical per event of D.ts: the events used (the
                primaries with tags, else all)
    jitterMs    the Coincidence jitter of the file

  Errors: groupDetected:NoCoincidence (the file's Coincidence was "none", or
  it predates it: copies of a spike sit on several channels, and no gap
  can be told from them), groupDetected:NoGap (the Coincidence jitter is
  at least RefractoryMs, so no lag is left to count), groupDetected:NoPositions,
  groupDetected:BadDetected, groupDetected:NoToolbox (the Poisson p needs the
  Statistics and Machine Learning Toolbox).

  See also selectUnits, siteNeighbors, EphysDataset.detectSpikes.
```

</details>

### parseNumbers

```matlab
v = parseNumbers(txt, name, opts)
```

Numbers typed in a field: "1:4", "1 3", "[-1 -0.5]", "1, 2", "1:2:7" (blank = []); never eval.

Source: [analysis/parseNumbers.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/parseNumbers.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `txt` |  | *(required)* |  |
| `name` | `(1,1) string` | `"Value"` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `ErrorId` | `(1,1) string` | `"parseNumbers:BadValue"` |  |

<details><summary>Help text</summary>

```text
  V = parseNumbers(TXT, NAME) reads TXT as a row of numbers: single
  values and ranges a:b or a:step:b, apart by spaces, commas or
  semicolons, brackets ignored. Blank text gives [] (= all, or none, as
  a settings file gives it back). Anything else raises
  parseNumbers:BadValue, its message starting with NAME (the field's
  name), e.g. 'Channels: "x" is not a number or a range a:b.'.
  ErrorId=ID raises ID instead (the dataset browser's
  DatasetBrowser:BadValue).

  numbersText writes a row back so that parseNumbers reads it again.

  See also numbersText, DatasetBrowser, ProbePickDialog.
```

</details>

### numbersText

```matlab
s = numbersText(v)
```

Numbers as a field shows them: each run of 3 or more whole numbers as "a:b" ("1:16 33:48", "1:4 7"), the rest "1 3"; "" for none.

Source: [analysis/numbersText.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/numbersText.m)

<details><summary>Help text</summary>

```text
  S = numbersText(V) writes the row V as text that parseNumbers reads
  back to V, in V's order: a run of 3 or more consecutive whole numbers
  as "a:b", every other value as itself, apart by spaces ("1 3 7",
  "0.5 2", "1:4 7"). [] gives "" (a blank field: all).

  See also parseNumbers, DatasetBrowser, ProbePickDialog.
```

</details>

### readUnitMapping

```matlab
T = readUnitMapping(file)
```

Read a unit-mapping CSV: which unit is the same cell in each dataset.

Source: [analysis/readUnitMapping.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/readUnitMapping.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  T = readUnitMapping(FILE) reads the CSV a session figure with match
  "mapping" names (combineSessions Mapping=): one row per cell, the first
  column "cell" (the cell's name, text), then one column per dataset key
  (the Data tab's Key column, e.g. SYNTH-01/260908_103000; names kept as
  they are, since keys hold "/") holding that dataset's unit id(s):

    cell,SYNTH-01/260908_103000,SYNTH-01/260909_101500
    cellA,42,17
    cellB,8,

  A unit id is a number, or text such as "3 7" for two units that are
  averaged; an empty field means the cell was not found in that dataset.
  A key column holding only numbers (and empty fields) is read as a
  numeric column with NaN for an empty field; one with any text such as
  "2 3" is a string column with missing for an empty field. The column
  "cell" is found whatever its case. T is a table whose variable names
  are the header's own (VariableNamingRule "preserve").

  Errors: readUnitMapping:NoFile (the file does not exist),
  readUnitMapping:NoCell (no column "cell").

  See also writeUnitMapping, combineSessions, figureSessionObservations.
```

</details>

### writeUnitMapping

```matlab
file = writeUnitMapping(file, T, opts)
```

Write a unit-mapping table as the CSV readUnitMapping reads.

Source: [analysis/writeUnitMapping.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/writeUnitMapping.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |
| `T` | `table` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Overwrite` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  FILE = writeUnitMapping(FILE, T) writes the table T (a variable "cell",
  the cells' names, then one variable per dataset key holding that
  dataset's unit id(s): numbers, or text such as "3 7") to the CSV FILE,
  header first. A NaN or missing value is an empty field; a field with a
  comma, a quote or a line break is quoted. The file is written to a
  temporary name and moved into place, so a failed write never leaves half
  a mapping behind; the folder is made when it is not there. Returns FILE.

  Options
    Overwrite  true (default): replace FILE if it is there; false:
               writeUnitMapping:Exists then

  Errors: writeUnitMapping:NoCell (T has no variable "cell"),
  writeUnitMapping:Exists, writeUnitMapping:CannotWrite.

  See also readUnitMapping, combineSessions, figureSessionObservations.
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
| `Check` |  | `[]` |  |
| `ErrorType` | `(1,1) string` | `"sem"` | `mustBeMember(opts.ErrorType, ["sem" "std" "ci95"])` |
| `ErrorResamples` | `(1,1) double` | `1000` | `mustBePositive, mustBeInteger` |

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
                   "zscore" ((rate - mean) / SD, both over the baseline's
                   whole BinSec bins of the group's trial-averaged PSTH,
                   the definition of epochMatrixNormalize's "zscore": the
                   SD does not depend on the baseline's length; the
                   baseline needs at least two whole bins) |
                   "percent" (100 (rate - mean) / mean) | "auroc" (each
                   window's auROC against the baseline, 0 to 1:
                   aurocCurves with Auroc's settings; see below)
    Auroc          BaselineMode "auroc": EphysAnalysisConfig.defaults(
                   "Auroc") fields (method, windows, windowSec, stepSec,
                   modulationWindow, cutoff, threshold, test, nResamples,
                   correction, alpha, modulatedOnly; marks is for the
                   renderers); missing ones take their defaults
    MaskAfterStop  drop each epoch's bins from its stop event t1 on, the
                   bin the stop falls inside included (its count covers
                   only part of the bin, so its rate would read low), and
                   the raster's spikes from the stop on (the mean then
                   covers only the epochs still going)
    Raster         keep every spike's time for rasters (default true)
    Groups         the groups table from epochTable (labels, colors);
                   default: built from E.groupIndex / E.group
    Meta           unit table (selectUnits); its label names the units
    Labels         unit labels (default Meta.label, else "u1", ...)
    Check          a function handle called with no input before each unit
                   (default []); it may throw to stop (the app's Cancel
                   button). Passed on to aurocCurves
    ErrorType      the error band around each PSTH, over the group's
                   epochs (errorBounds): "sem" (default, mean +/- SEM),
                   "std" (mean +/- SD) or "ci95" (a bootstrap 95% CI of
                   the mean, percentile; ErrorResamples resamples of the
                   epochs, default 1000). A baseline mode turns the band's
                   edges as it turns the mean (the baseline itself is not
                   resampled)

  R fields: kind "psth", t (bin centers, column), edges, window (the span
  the bins cover, edges([1 end]); params.Window is the one asked for),
  rate / sem / count [nBins x nUnits x nGroups] (rate and sem in the
  Measure's unit, or the baseline's; count = spikes summed over the
  epochs), rateUnsmoothed [nBins x nUnits x nGroups] (rate without
  SmoothSec: the mean of the unsmoothed epochs, turned by the baseline as
  rate is; rate itself when SmoothSec is 0 or with "auroc"; a PSTH
  panel's smoothed line smooths it on its own), measure, nEpochs
  [nGroups x 1], raster (1 x nUnits struct: times relative to the event,
  epoch = row of E, group), epochGroup / epochStop [nEpochs x 1] (group
  and t1 - t0 of every epoch), stopMean [nGroups x 1] mean t1 - t0,
  baselineRate [nUnits x nGroups] (the baseline's mean: spikes counted in
  [b0, b1), for "zscore" the mean of the whole bins) and baselineSD
  (the SD of the group's trial-averaged baseline bins, unsmoothed; NaN
  with fewer than two whole bins), groups, labels, meta, n
  (= nEpochs), units, params, auroc ([] but with BaselineMode "auroc"),
  err (the error band: type, lo / hi [nBins x nUnits x nGroups], over
  "epochs", nBoot; R.rate +/- R.sem for "sem"), created.

  With BaselineMode "auroc" the curves are aurocCurves': t, edges and
  window are the auROC windows' (centers; boundaries; the span they
  cover), rate is the auROC [nWindows x nUnits x nGroups] (units
  "auROC"), sem and err's lo / hi are NaN, count the spikes in each window, and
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

  See also epochTable, selectUnits, firingRate, figureCompute, renderFigure.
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
| `ErrorType` | `(1,1) string` | `"sem"` | `mustBeMember(opts.ErrorType, ["sem" "std" "ci95"])` |
| `ErrorResamples` | `(1,1) double` | `1000` | `mustBePositive, mustBeInteger` |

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
                epoch ([] = none). R.baseline holds the window's own
                value (its count with Measure "count"); for Normalize a
                count is first scaled to the epoch window's length (the
                count the baseline rate would give there), so the two
                compare, and "probability" needs windows as long as the
                baseline (firingRate:BadBaseline otherwise)
    Normalize   "none" (default) | "subtract" (value - that epoch's
                baseline) | "ratio" (value / the unit's mean baseline) |
                "zscore" ((value - mean baseline) / SD of the baseline over
                all epochs)
    Groups, Meta, Labels   as in spikePSTH
    ErrorType   the error of each unit's mean per group, over the group's
                epochs (errorBounds): "sem" (default, mean +/- SEM), "std"
                (mean +/- SD) or "ci95" (a bootstrap 95% CI of the mean,
                percentile, ErrorResamples resamples of the epochs,
                default 1000)

  R fields: kind "rate", measure, rate / count [nEpochs x nUnits] (the
  Measure's value after Normalize, count raw), rawRate (before Normalize),
  duration [nEpochs x 1], baseline [nEpochs x nUnits] (the baseline's
  value per epoch, NaN without Baseline),
  meanRate / sem / median [nUnits x nGroups], baselineRate [nUnits x
  nGroups], epochIndex (E.epoch), groupIndex, groups, labels, meta, n
  (epochs per group), units, err (type, lo / hi [nUnits x nGroups], over
  "epochs", nBoot), params, created.

  See also epochTable, selectUnits, tuningCurve, renderFigure.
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
| `ErrorType` | `(1,1) string` | `"sem"` | `mustBeMember(opts.ErrorType, ["sem" "std" "ci95"])` |
| `ErrorResamples` | `(1,1) double` | `1000` | `mustBePositive, mustBeInteger` |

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
    ErrorType     the error of each mean, over the epochs of its value
                  (errorBounds): "sem" (default), "std" or "ci95" (a
                  bootstrap 95% CI of the mean, percentile,
                  ErrorResamples resamples, default 1000)

  Epochs whose X (or Series) is missing are left out; when that leaves
  none (e.g. recording-scope events that all fall outside the trials) it
  is tuningCurve:NoValues. R fields: kind "tuning", x (sorted unique
  values: numeric ascending, text alphabetical), xIsNumeric, series
  (labels), seriesValues, mean / sem [nX x nUnits x nSeries], n [nX x
  nSeries] (the epochs having the value, a NaN rate included), nValid
  [nX x nUnits x nSeries] (the epochs with a rate for that unit: the n
  of its mean, sem and err; n where no rate is NaN), groups (one row per
  series: index, label, color, n = the epochs of the series), param,
  seriesParam, labels, meta, units, err (type, lo / hi [nX x nUnits x
  nSeries], over "epochs", nBoot), params, created.

  See also firingRate, epochTable, renderFigure.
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
| `Magnitude` | `(1,1) logical` | `false` |  |
| `Groups` |  | `[]` |  |
| `Meta` |  | `[]` |  |
| `Units` | `(1,1) string` | `"uV"` |  |
| `Check` |  | `[]` |  |
| `Rectify` | `(1,1) logical` | `false` |  |
| `Statistic` | `(1,1) string` | `"mean"` | `mustBeMember(opts.Statistic, ["mean" "median"])` |
| `ErrorType` | `(1,1) string` | `"sem"` | `mustBeMember(opts.ErrorType, ["sem" "std" "ci95" "iqr"])` |
| `ErrorResamples` | `(1,1) double` | `1000` | `mustBePositive, mustBeInteger` |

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
    Magnitude   false (default); true: each epoch's channels become one,
                their vector magnitude sqrt(sum of squares) at every
                sample, taken after Detrend and Baseline and before the
                average (the mean of the magnitudes, not the magnitude of
                the means). A sample missing in any channel is missing in
                the magnitude. R then has one channel, labeled
                "|<label 1>, <label 2>, ...|"; R.channelLabels names the
                channels combined and R.meta is []
    Groups      groups table (epochTable); default from E
    Meta        channel table (selectChannels)
    Units       unit of Y (default "uV")
    Check       a function handle called with no input before every 16th
                epoch (default []); it may throw to stop (the app's Cancel
                button)
    Rectify     false (default); true: each epoch's samples become their
                absolute value, after Detrend, Baseline and Magnitude and
                before the average (the mean of the rectified signal, not
                the rectified mean)
    Statistic   "mean" (default) or "median": what R.mean holds, over the
                group's epochs at each sample (the epochs are held in
                single precision for the median, as KeepEpochs holds
                them). R.sem is the standard error of the mean either way
    ErrorType   the error band around each mean, over the group's epochs
                (errorBounds): "sem" (default, mean +/- SEM), "std" (mean
                +/- SD), "ci95" (a bootstrap 95% CI of the mean,
                percentile, ErrorResamples resamples of the epochs,
                default 1000; the epochs are held in single precision for
                it, as KeepEpochs holds them) or "iqr" (the 25th to the
                75th percentile of the epochs). With Statistic "median",
                "sem" and "std" are centered on the median and "ci95" is
                the bootstrap CI of the median

  R fields: kind "evoked", t, mean / sem [nTime x nChan x nGroups],
  nEpochs [nGroups x 1] (kept), data, channels, labels, channelLabels
  (the used channels' labels), magnitude, statistic, rectified, fs, units, sampleOffsets
  [s0 s1], onsetRule "event" (offset 0 is the sample nearest the one that
  produced the event, above), keptEpochs (rows of E), droppedEdge,
  droppedNonFinite, groups, meta, n (= nEpochs), err (the error band:
  type, lo / hi [nTime x nChan x nGroups], over "epochs", nBoot; mean +/-
  sem for "sem"), params, created.

  Only the epochs' rows of the used channels are read from Y, so Y (e.g.
  the outputs' cached signal) is never copied whole.

  See also epochTable, selectChannels, renderFigure, renderHeatmap.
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
| `FisherZ` | `(1,1) logical` | `false` |  |
| `Detrend` | `(1,1) logical` | `true` |  |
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
                   runs past tStop is not used). With windows of different
                   lengths ("between" epochs) only the first nB bins of
                   every window are searched, nB the whole bins of the
                   shortest window that holds one (R.peakBins): a longer
                   window has more bins to take a maximum over, so its
                   peak would grow with its length
    Type           "pearson" (default) | "spearman" (Pearson of the ranks,
                   ties averaged)
    Detrend        true (default) | false: before correlating, subtract
                   from each unit's responses their moving mean over k
                   epochs of the group in time order (movmean, k about 20%
                   of the group's epochs, odd, at least 5; omitting NaN),
                   so two units whose rates drift slowly over the session
                   (anesthesia, adaptation) do not correlate through the
                   drift. R.response keeps the responses as measured; r, p
                   and q are those of the detrended ones (p assumes n-2
                   degrees of freedom, which the detrending lowers a bit)
    FisherZ        false (default) | true: also give Fisher's z = atanh(r)
                   (R.z) and take the mean over the pairs in z, back-
                   transformed (meanR = tanh(mean z)): r is bounded and
                   skewed near +-1, z is not. Diagonals of z are NaN.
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

  R fields: kind "corrmap", r / p / q [nUnits x nUnits x nGroups] (z, with
  FisherZ; fisherZ: the option; p: two-sided,
  from t = r sqrt((n-2) / (1-r^2)) with n-2 degrees of freedom; for
  Spearman an approximation; q: p adjusted for the group's pairs of units
  by Benjamini-Hochberg, pAdjust(p, "bh") over each group's off-diagonal
  pairs, each pair once; the diagonal is NaN), detrend (the option),
  peakBins (nB, "peak" only, else NaN), meanR [nGroups x 1] (mean over the pairs),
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
  selectUnits): label, unitId, class, channel, shank, x, y, nSpikes and rateHz =
  nSpikes / SRC.durationSec -- the recording's length, not the time of
  the last spike (NaN when the duration is unknown) -- and starred: the
  unit's star on the sort in use, a detection channel's its channel's
  star (DatasetFavorites: <Name>_favorites.json in the output folder;
  false without it). Ref and Selection are selectUnits' options: the
  events of a response test in USEL.

  See also selectUnits, probeMapValues, reportSummaryTables,
  DatasetFavorites.
```

</details>

### probeMapValues

```matlab
R = probeMapValues(T, probe, opts)
```

The unitSummary table's values on the probe, ready for renderProbeMap.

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
  R = probeMapValues(T, PROBE, Value="rate") places the unitSummary table
  T on the sites of the probe map PROBE (chanMap 0-based, xc, yc,
  kcoords). A unit's value is its own, drawn on the unit:
    "rate"     its rate, Hz
    "nSpikes"  its spike count
  and a count is the site's, drawn on the site:
    "nUnits"   how many rows (units) sit on its recording channel
               (chanMap + 1; 0 where none)

  R fields: kind "probemap", channel, x, y, shank (one per site), on
  ("units" | "sites": what value is one per), value (one per row of T,
  or one per site), valueName, units ("Hz" | "spikes" | "units"),
  unitX / unitY (T.x / T.y, the units' own positions; a unit without
  one at the site of its channel), table (T), labels (site labels
  "ch<N>"), groups (one "all" row), n (rows of T), params, created.
  Error: probeMapValues:NoProbe.

  See also unitSummary, renderProbeMap.
```

</details>

### eventLatency

```matlab
[lat, label] = eventLatency(src, E, ref)
```

Each epoch's latency to an event: e.g. a raster's sort key.

Source: [analysis/eventLatency.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/eventLatency.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `E` | `table` | *(required)* |  |
| `ref` |  | *(required)* |  |

<details><summary>Help text</summary>

```text
  [LAT, LABEL] = eventLatency(SRC, E, REF) is, for every epoch of E
  (epochTable) of the dataset SRC (loadAnalysisSource), the time in s
  from the epoch's event t0 to the event of the eventRef REF (a struct or
  a line name) that follows it, found as epochTable finds a stop event:
  the first (REF.which) event of REF at or after t0, in the epoch's own
  trial (its TrialEvents, so the offset of an interval that runs on past
  the trial still counts) when the epoch has one and REF's scope is
  "trial" or "auto", else over the recording. REF.offsetSec,
  REF.offsetParam and REF.sequence apply as they do to a stop event. LAT
  is [height(E) x 1], NaN where no such event follows. LABEL names the
  event: its eventRefLabel with Detail=true, REF.which when it is
  "last" or "nth" ("last Platform offset") and its shifts ("RespWindow
  onset + RespLatency (ms)", " +0.05 s"). Pure: no I/O, no graphics.

  E.g. eventLatency(src, E, eventRef(line="Platform", edge="offset")) is
  how long after each epoch's event the animal left the platform;
  a raster panel with rasterSort "event" sorts its rows by it
  (R.rasterSortEvent, with fields label and t).

  Errors: resolveEvents:NoLine (a line the recording lacks), eventRef's.

  See also epochTable, epochWindow, epochEvents, figureCompute.
```

</details>

### firstSpikeLatency

```matlab
L = firstSpikeLatency(R, opts)
```

Each epoch's first-spike latency from a spikePSTH result's raster rows, by one of three rules.

Source: [analysis/firstSpikeLatency.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/firstSpikeLatency.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `R` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Units` | `double` | `[]` |  |
| `MinSec` | `(1,1) double` | `0` |  |
| `MaxSec` | `(1,1) double` | `Inf` |  |
| `Method` | `(1,1) string` | `"first"` | `mustBeMember(opts.Method, ["first" "surprise" "poisson"])` |
| `Baseline` | `double` | `[]` |  |
| `BaselineRate` | `(1,1) string` | `"unit"` | `mustBeMember(opts.BaselineRate, ["unit" "trial"])` |
| `Alpha` | `(1,1) double` | `0.01` | `mustBePositive, mustBeLessThan(opts.Alpha, 1)` |
| `Surprise` | `(1,1) double` | `3` | `mustBePositive` |
| `MinSpikes` | `(1,1) double` | `3` | `mustBeInteger, mustBeGreaterThanOrEqual(opts.MinSpikes, 2)` |

<details><summary>Help text</summary>

```text
  L = firstSpikeLatency(R, Name=Value) finds, for every epoch (row of
  R.epochs; R.epochGroup gives each one's trial group) and every unit
  asked for, the latency of its first response spike in the window
  [MinSec, MaxSec], in s from the epoch's aligned event. It reads R.raster
  (spikePSTH with Raster=true, or a result merged across sessions by
  combineSessions): the very spike times the raster draws, already taken
  relative to each epoch's event on the spikes' clock (spikePSTH: spike k
  at (k-1)/Fs, the event at its t0Continuous, so a spike in the event's
  own sample is at 0), with the stop mask applied when the panel masks
  after the stop event. Nothing is aligned again here, so a latency and
  the tick it marks agree. Epochs an artifact period dropped are not in R
  (epochTable left them out); an epoch with no response spike in the
  window has NaN. Pure: no I/O, no graphics. A figure computes it once per
  unit and alignment for every panel that reads it (figureLatencies, from
  the figure's latency block, defaults("Latency")).

  The search window is [MinSec, MaxSec] with both ends included (within
  1e-9 s, the rounding of a spike and an event on one sample grid, as
  binCounts), clipped to the span the raster holds, R.edges([1 end]):
  the raster keeps spikes in [edges(1), edges(end)), so a MaxSec at or
  past the window's end means "up to the window's end" (Inf, the
  default, says so).

  Methods (Method=)
    "first"     the first spike in the window (the default): exact on a
                clean unit, but a spontaneous spike before the response
                is taken as the latency
    "surprise"  the first spike of the first burst in the window whose
                Poisson surprise passes Surprise (Legendy & Salcman 1985,
                J Neurophysiol 53:926-939). The surprise of n spikes in
                the time T from the first to the last is
                S = -log10 P(N >= n), N Poisson with mean r*T at the
                baseline rate r. A burst starts as MinSpikes consecutive
                spikes whose intervals are each under half the baseline's
                mean interval (1/(2r)); it takes the following spikes on
                while that raises S (looking up to 10 spikes ahead), then
                sheds spikes from its start while that raises S. The
                scan goes from the window's first spike on, every spike a
                possible start, and stops at the first burst with
                S >= Surprise; its first spike is the latency
    "poisson"   the first spike at which the spikes counted since the
                window's start are improbable under the baseline rate, in
                the manner of Chase & Young 2007 (PNAS 104:5175-5180):
                the k-th spike in the window, at t_k, is the latency when
                P(N >= k) < Alpha, N Poisson with mean
                r*(t_k - MinSec) (MinSec clipped to the raster's span).
                This significance spike is L.lat: it lags the response's
                first spike by the few spikes the count needs. L.latFirst
                is the first spike of the run that made it significant:
                from the significance spike back, each earlier spike joins
                while the interval after it is under half the baseline's
                mean interval, 1/(2r), as in the seed of a "surprise" burst
                (at r = 0 every interval is short: the run reaches the
                window's first spike). The probabilities are gammainc(mean,
                n, "lower"), P(N >= n) for a Poisson N, over all of an
                epoch's spikes at once
  The baseline rate r (spikes/s) of "surprise" and "poisson" is the
  spike count in the Baseline window over its length: every epoch's
  counted together (BaselineRate "unit", the default) or each epoch's own
  ("trial": an epoch with no baseline spike has r = 0, and then any
  spike, or any MinSpikes spikes, are improbable: S = Inf, P = 0). The
  Baseline window is [lo hi) s from the event (lo included), clipped to
  the raster's span; [] (the default) is the part of the window before
  the event, [edges(1) 0).

  Options
    Units         the raster's units (indices into R.raster), default
                  every one
    MinSec        the earliest latency, s from the event (default 0)
    MaxSec        the latest, s (default Inf: the window's end)
    Method        "first" (default) | "surprise" | "poisson"
    Baseline      [] (default: before the event) or [lo hi] s
    BaselineRate  "unit" (default) | "trial"
    Alpha         "poisson": the improbability a count must reach
                  (default 0.01)
    Surprise      "surprise": the least surprise of a burst, -log10 P
                  (default 3)
    MinSpikes     "surprise": the fewest spikes a burst starts with
                  (default 3; at least 2)

  L fields
    lat         [nEpochs x nUnits] the latency, s (NaN: none): the first
                response spike's ("first"; "surprise": the first spike of
                the burst), or with "poisson" the significance spike's
    latFirst    [nEpochs x nUnits] the first spike of the response: the
                same as lat for "first" and "surprise", with "poisson" the
                first spike of the run that made the count improbable (at
                or before lat; see the method)
    spikeTime   [nEpochs x nUnits] that spike's time on the continuous
                clock, lat + R.epochs.t0Continuous (NaN where lat is, or
                everywhere when R.epochs has no t0Continuous, as a result
                merged across sessions)
    rate        [nEpochs x nUnits] the baseline rate each epoch was
                tested against, spikes/s (NaN with "first")
    window      [lo hi] the window searched, after clipping
    baseline    [lo hi] the baseline window counted, after clipping ([]
                with "first")
    method      the method; settings: a struct of Method, MinSec, MaxSec
                and the rule's own options as asked (Baseline,
                BaselineRate, Alpha or Surprise and MinSpikes)
    units       the units, as asked (a row)
    labels      their labels (R.labels; "" without them)
    epochGroup  [nEpochs x 1] each epoch's group (R.epochGroup)
    groups      R.groups
    n           [nGroups x nUnits] the epochs of each group with a
                latency
    nEpochs     [nGroups x 1] the epochs of each group

  Errors: firstSpikeLatency:NoRaster (R holds no raster rows: spikePSTH
  with Raster=false, or a merged result whose sessions had none),
  firstSpikeLatency:BadWindow (MinSec > MaxSec, or either not a number),
  firstSpikeLatency:NoBaseline ("surprise" or "poisson" with a baseline
  window that holds none of the raster's span, as "before the event"
  with a window starting at or after it), firstSpikeLatency:BadUnit.

  See also responseOnset, figureLatencies, spikePSTH, rasterInto,
  drawPsthPanel, combineSessions, gammainc.
```

</details>

### responseOnset

```matlab
O = responseOnset(R, opts)
```

A unit's response onset from its PSTH by CUSUM: when its rate departs from the baseline and stays there.

Source: [analysis/responseOnset.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/responseOnset.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `R` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Units` | `double` | `[]` |  |
| `MinSec` | `(1,1) double` | `0` |  |
| `MaxSec` | `(1,1) double` | `Inf` |  |
| `Baseline` | `double` | `[]` |  |
| `BinSec` | `(1,1) double` | `0.002` | `mustBePositive, mustBeFinite` |
| `Threshold` | `(1,1) double` | `5` | `mustBePositive` |
| `Drift` | `(1,1) double` | `1` | `mustBeNonnegative` |
| `SustainSec` | `(1,1) double` | `0.005` | `mustBeNonnegative` |
| `Direction` | `(1,1) string` | `"up"` | `mustBeMember(opts.Direction, ["up" "down" "both"])` |
| `Gate` | `(1,1) string` | `"evoked"` | `mustBeMember(opts.Gate, ["evoked" "none"])` |
| `GateAlpha` | `(1,1) double` | `0.05` | `mustBePositive, mustBeLessThan(opts.GateAlpha, 1)` |

<details><summary>Help text</summary>

```text
  O = responseOnset(R, Name=Value) finds, for every unit asked for, the
  time its peri-event histogram departs from its baseline (upward, by
  default; Direction): once over every epoch of R (the unit's onset) and
  once over each trial group's epochs, and only for a unit that responds
  at all (Gate). It reads R.raster (spikePSTH with Raster=true, or a
  result merged across sessions by combineSessions), the spike times the
  raster draws, relative to each epoch's event, so the onset and the
  raster agree. Pure: no I/O, no graphics. A figure computes it once per
  unit and alignment for every panel that draws it (figureLatencies,
  from the figure's latency block, defaults("Latency")).

  The histogram: the spikes counted in bins of BinSec on a grid through
  the event (a bin edge at 0; a spike on an edge in the bin that starts
  there, as binCounts), inside the raster's span R.edges([1 end]), as a
  rate x_i over the epochs counted (spikes/s). Its baseline: the bins
  inside the Baseline window (default: the part before the event), their
  mean m and standard deviation s (a baseline without a spike has s = 0:
  s is then the rate one spike in one bin makes, 1 / (nEpochs x BinSec)).
  The cumulative sum (CUSUM) of the bins in the search window
  [MinSec, MaxSec] is Page's one-sided form (Page 1954, Biometrika
  41:100-115), as Ellaway (1978, Electroencephalogr Clin Neurophysiol
  45:302-304) applied the cumulative sum to a PSTH: each bin adds its
  departure from the baseline in baseline SDs less an allowance,
  C_i = max(0, C_(i-1) + z_i - Drift), C_0 = 0, z_i = (x_i - m) / s
  (Direction "down": (m - x_i) / s; "both": |x_i - m| / s), so it stays
  near zero while the rate is the baseline's (Drift 0: the plain cumulative
  excess over the baseline mean, floored at zero). It is computed as
  Z = cumsum(z - Drift), C = Z - min(0, cummin(Z)). The onset is found
  where C first reaches Threshold (in baseline SDs) and stays up and
  rising: over the next SustainSec C never falls under Threshold and ends
  higher than it was. A crossing that does not last is passed over, and
  the scan goes on. The onset is then the start of the rise: the left
  edge of the bin after the last bin before the crossing where C was 0
  (Page's estimate of the change point; the search window's start when C
  never was). No crossing that lasts: NaN.

  The gate (Gate "evoked", the default): the CUSUM alone finds a
  crossing in a unit that does not respond, most easily in a sparse one,
  whose baseline SD s is tiny (a clustered pair of spontaneous spikes in
  one epoch is then many SDs, though a single epoch shows no response).
  A found onset is kept only when the unit responds, by the test of
  responseStats' evoked response: across the epochs (every epoch of R for
  the unit's onset, each group's for its onset), each epoch's rate in the
  search window against its rate in the baseline window, Wilcoxon's signed
  rank test (signrank, Statistics and Machine Learning Toolbox), two-sided,
  p at most GateAlpha, the rate moving the way Direction says (the median of
  the epochs' changes above 0 for "up", below for "down"). Otherwise the
  onset is NaN (the curve C is still returned). p is not corrected for the
  number of units asked for. Gate "none" gives the onset of the CUSUM
  alone.

  Options
    Units       the raster's units (indices into R.raster), default every
                one
    MinSec      the search window's start, s from the event (default 0)
    MaxSec      its end, s (default Inf: the window's end); both clipped
                to the raster's span
    Baseline    [] (default: before the event) or [lo hi] s, clipped to
                the raster's span; the bins wholly inside it are counted
    BinSec      the histogram's bins, s (default 0.002)
    Threshold   the CUSUM's threshold, baseline SDs (default 5)
    Drift       the allowance taken from each bin, baseline SDs
                (default 1: on a synthetic Poisson baseline it keeps C at
                zero, where 0.5 lets it wander up and the onset comes
                early)
    SustainSec  how long the CUSUM must stay over the threshold and
                rising, s (default 0.005; rounded to whole bins, 0 = the
                crossing alone)
    Direction   "up" (default): the rate rises above the baseline |
                "down": it falls below it (a baseline rate near zero
                leaves no room to fall) | "both": either (the CUSUM of
                |x - m| / s, so it is the first departure either way)
    Gate        "evoked" (default): keep an onset only for a unit that
                responds, by the signed rank test above | "none"
    GateAlpha   the gate's p value (default 0.05)

  O fields
    onset          [1 x nUnits] the onset over every epoch, s from the
                   event (NaN: none)
    groupOnset     [nGroups x nUnits] the onset over each group's epochs
                   (NaN: none, or a group without epochs)
    t              [nBins x 1] the left edge of each bin searched, s
    cusum          [nBins x nUnits] C over every epoch, in those bins
    baselineMean   [1 x nUnits] m over every epoch, spikes/s
    baselineSD     [1 x nUnits] s over every epoch, spikes/s
    gateP          [1 x nUnits] the gate's p over every epoch; groupGateP
                   [nGroups x nUnits] over each group's (NaN: Gate "none",
                   or no onset to test, or a group without epochs)
    window         [lo hi] the search window, after clipping
    baseline       [lo hi] the baseline window, after clipping
    settings       a struct of MinSec, MaxSec, Baseline, BinSec,
                   Threshold, Drift, SustainSec, Direction, Gate and
                   GateAlpha, as asked
    units, labels, groups   as firstSpikeLatency's

  Errors: responseOnset:NoRaster (R holds no raster rows),
  responseOnset:BadWindow (MinSec > MaxSec, either not a number, or a
  window that holds no whole bin), responseOnset:NoBaseline (no whole
  bin inside the baseline window), responseOnset:BadUnit.

  See also firstSpikeLatency, figureLatencies, spikePSTH, binCounts,
  responseStats.
```

</details>

### latencyMethodText

```matlab
s = latencyMethodText(L, form)
```

A figure's latency block in words: how its first-spike latencies or its response onset are found.

Source: [analysis/latencyMethodText.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/latencyMethodText.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `L` | `(1,1) struct` | *(required)* |  |
| `form` | `(1,1) string` | `"long"` | `mustBeMember(form, ["long" "short" "onset"])` |

<details><summary>Help text</summary>

```text
  S = latencyMethodText(L) for L, a figure's latency block
  (defaults("Latency"); missing fields take their defaults), is the
  per-trial rule as a caption says it, with its window and baseline:
    "first"     "the first spike in [0 50] ms"
    "surprise"  "the first spike of the first burst with a Poisson
                surprise of at least 3 (from 3 spikes; Legendy & Salcman
                1985) in [0 ms to the window's end], against the unit's
                baseline rate before the event"
    "poisson"   "the spike at which the count of spikes since 0 ms first
                becomes improbable (p < 0.01) at the unit's baseline rate
                before the event (Chase & Young 2007), in [0 50] ms": the
                significance spike, which lags the response's first spike
                (firstSpikeLatency's latFirst)
  S = latencyMethodText(L, "short") is the rule alone, for a data tip or
  a row: "first spike", "Poisson surprise >= 3", "Poisson count
  p < 0.01".
  S = latencyMethodText(L, "onset") is the CUSUM onset's: "the CUSUM of
  the PSTH in 2 ms bins over the baseline before the event (Page 1954;
  Ellaway 1978), past 5 SD (an allowance of 1 SD a bin) for 5 ms, in
  [0 ms to the window's end], kept where the unit's rate differs from its
  baseline (signed rank test, p < 0.05)"; a fall ("down") or either way
  ("both") is said after the bins.

  See also figureCaption, figureLatencies, firstSpikeLatency, responseOnset.
```

</details>

### trialMeasure

```matlab
[T, info] = trialMeasure(src, m, mask)
```

One number per trial (or per event) from a trial's events or parameters.

Source: [analysis/trialMeasure.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/trialMeasure.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `m` | `(1,1) struct` | *(required)* |  |
| `mask` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  [T, INFO] = trialMeasure(SRC, M, MASK) measures the trial measure M
  (EphysAnalysisConfig.defaults("TrialMeasure"): kind, from, to,
  direction, maxGapSec, param, unit, label) on the dataset SRC
  (loadAnalysisSource), over the trials MASK keeps (logical over
  src.trials, as selectTrials returns it; [] = every paired trial).
  Pure: no I/O, no graphics.

  T is a table with one row per value:
    trial   row of src.trials the value belongs to (NaN: none, a
            recording-scope event outside the trials of a dataset
            without paired trials)
    value   the measure, in M.unit for the time kinds ("ms" = s x 1000,
            the default; "s"), a count for "count", the column's own
            values for "param"
    tA, tB  the A and B events, s on the digital clock (tB NaN for
            "duration" and "param"; for "count" the first B counted, NaN
            when none; tA is TrialOnset for "param")
    k       which interval of its trial (or of the recording) A is, as
            resolveEvents' K (1 for "param")
  INFO has kind, label (M.label, else trialMeasureLabel's automatic
  text), unit ("" for count and param), nA (A events found; trials
  considered for param), nNoB (A events with no B, or none within
  M.maxGapSec: delay only) and nNoValue (A events M.from's offsetParam
  dropped, plus: duration events with no interval, param trials with a
  non-finite value).

  Kinds
    delay     A = resolveEvents(SRC, M.from, MASK); for each A the B
              events of M.to after it (M.direction "after": at or after
              A, nearest first) or before it ("before": at or before A,
              nearest first; the values are negative), found as a stop
              event is (eventsNear: A's own trial's TrialEvents in trial
              or auto scope, else the recording; M.to's offsetParam by
              A's trial). M.to.which picks: "first" the nearest, "last"
              the farthest, "nth" the n-th nearest, "all" every one
              (several rows per A). value = tB - tA. A B farther than
              M.maxGapSec from A is dropped; an A left without one counts
              in nNoB. Invariant (test_TrialMeasure): with "after" and
              which "first", tB == stopTimes(SRC, M.to, tA, trial), so
              eventLatency is the same delay.
    duration  A as above; value = offset - onset of the interval each A
              is an edge of (eventIntervals: the line, or the aligned
              step's line of a sequence; "Trial" is the trial).
    count     A as above; value = how many events of M.to (resolveEvents
              with which "all", every trial) lie in [tA, tA +
              M.maxGapSec) and, when A has a trial, no later than its
              TrialOffset + 1/fs (the first low row, still the trial's
              own: containingTrial's rule; trials do not overlap, so the
              next trial's onset never comes first); without a trial, the
              window ends before the next A. A line with no event of
              M.to counts 0.
    param     the numeric trial column M.param on the kept trials;
              non-finite values are left out (nNoValue).

  Errors: trialMeasure:NoValues (no value is left; resolveEvents:NoEvents
  for the A events is let through as it is, with its own hint),
  trialMeasure:NoParam (kind "param" without paired trials, without a
  parameter or with one the trials lack), trialMeasure:BadParam (the
  column is not one number per trial), trialMeasure:BadKind;
  resolveEvents' (NoLine, NoTrials, NoParam, BadParam, NoEvents) are
  rethrown.

  See also eventLatency, resolveEvents, selectTrials, computeTrialDistPanel.
```

</details>

### trialMeasureLabel

```matlab
s = trialMeasureLabel(m)
```

A trial measure in words, e.g. "Stim onset → Platform offset (ms)".

Source: [analysis/trialMeasureLabel.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/trialMeasureLabel.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `m` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  S = trialMeasureLabel(M) is M.label when it is set (its TeX character
  names as the characters they name: "\Deltat (ms)" is "Δt (ms)",
  figureLabelSymbols), else built from the
  TrialMeasure M (EphysAnalysisConfig.defaults("TrialMeasure"); a partial
  struct is completed from it) by its kind:
    delay     after:  "<A> → <B> (<unit>)", e.g. "Stim onset → Platform
                      offset (ms)"
              before: "<B> before <A> (<unit>)", e.g. "Platform offset
                      before Stim onset (ms)"
    duration  "<A's line> duration (<unit>)", e.g. "Platform duration
              (ms)"; with a sequence the whole reference follows in
              parentheses
    count     "<B line> <B edge>s after <A>", e.g. "Trough onsets after
              Stim onset" (" within 2 s" with a finite maxGapSec)
    param     the parameter, e.g. "RespLatency"
  where A and B are eventRefLabel(..., Detail=true) of M.from and M.to:
  the event with its sequence, "last " / "2nd " for which "last" / "nth"
  and its shifts, as eventLatency names an event; a delay to every B
  (which "all") reads "every <B>". The figure panels' trials layers
  (their automatic names), the label variable {Measure} and the app use
  it.

  See also trialMeasure, eventRefLabel, eventLatency, figureLabelVariables.
```

</details>

### trialStatsText

```matlab
lines = trialStatsText(F)
```

A figure's trial panels' statistics in words: one line per panel, for a caption or a report.

Source: [analysis/trialStatsText.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/trialStatsText.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `F` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  LINES = trialStatsText(F) for a computed figure F (figureCompute,
  figureSessionCompute; any struct with panels(k).id, .type and
  .layers(j).R) is a string column, one line per trial panel
  (EphysAnalysisConfig.TrialPanelTypes) with a computed layer, in panel
  order, read from the layers' R (computeTrialPanel, trialPanelStats:
  R.stats, R.categories, R.series, R.drops), e.g.
    "trialDist_1: Hit 412 ± 18.3 ms (n = 12), Miss 655 ± 40.1 ms (n = 9);
     Rank-sum p = 0.000123; Hit vs Miss p = 0.000123 (holm)***;
     3 trials without a Platform offset"
  The parts, joined by "; ":
    the summary  per category and series with values: its label (the
                 category's, the series', "<category> · <series>" when
                 both have several levels, else the measure's), the
                 center (mean or median, the panel's summary) ± the half
                 width of its error (or "[lo, hi]" when the error is not
                 symmetric: iqr, ci95), the measure's unit and n
    the tests    each omnibus test with a p value: "<test> p = <p>"
                 ("<series>: " first when there is one per series)
    the pairs    each pair with a p value: "<a> vs <b> p = <adjusted p>
                 (<adjustment>)<stars>" (no adjustment named for "none";
                 no stars for n.s.)
    a scatter    each series' correlation and fit: "Pearson r = 0.61,
                 p = 0.004; linear fit R² = 0.37" ("<series>: " first
                 with several series)
    the drops    of each computed layer, when any: "<k> trials without a
                 <B>" (the measure's B event; the x measure's too),
                 "<k> without a value", "<k> unpaired" (a scatter's
                 values without a partner); "<layer>: " first with
                 several layers
  Numbers have 3 significant digits (no exponent from 1000 to 10^7);
  a NaN p (too few values, test "none") is left out. Empty when F has no
  trial panel computed.
  figureCaption(..., Results=) appends these lines; the runner passes
  each observation's F there.

  See also figureCaption, trialStats, trialPanelStats, latencyMethodText.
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
| `Check` |  | `[]` |  |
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
              of StepSec from the event); neighbors share bins
  Only windows wholly inside Window are used. The curve's time of a
  window is its center.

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
    "shuffle" the rule of "ci" with a cutoff calibrated by shuffling: c is
              the (1 - Alpha) quantile (quantile; the 95th percentile at
              the default Alpha 0.05) of the phasic modulation of the
              shuffled data, pooled over every unit and group (the draws
              of Test "shuffle", NResamples per unit and group, whatever
              Test is). The "ci" cutoff sits barely above the mean phasic
              modulation, so many units with no response exceed it; the
              phasic modulation of only about Alpha of such units
              exceeds this one, and a mean auROC's distance from 0.5
              never exceeds the phasic modulation. A unit is modulated
              upwards when its mean auROC is above 0.5 + c, downwards when
              below 0.5 - c. c depends on the units passed in, as the
              "ci" cutoff does. p is the share of shuffles (+1 smoothed)
              reaching the unit's phasic modulation
    "test"    a p value per unit and group (Test), adjusted over every
              unit and group tested (pAdjust, Correction); modulated
              when it is at most Alpha, upwards when the mean auROC is
              above 0.5, downwards when below
    "none"    no call
  With Call=false the units are measured (and, with Cutoff "test" or
  "shuffle", tested) but not called: to call them with the units of other
  calls, their mean, phasic and p (and, for "shuffle", null) stacked, in
  one aurocCall (populationAnalysis pools every dataset's units so).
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
  reproduced and the global generator is left alone; each unit and group
  draws from its own substream, so a unit's p does not change when other
  units are added or taken out.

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
    Cutoff          "ci" (default) | "fixed" | "shuffle" | "test" | "none"
    Threshold       fixed: |mean auROC - 0.5| above this (default 0.1)
    Test            "bootstrap" (default) | "ranksum" | "shuffle"
    NResamples      bootstrap / shuffle (Test, or Cutoff "shuffle"): how
                    many (default 1000)
    Correction      test: "bh" (default) | "holm" | "bonferroni" | "none"
    Alpha           test: 0.05; Cutoff "shuffle": the cutoff is the
                    (1 - Alpha) quantile of the shuffled phasic modulation
    Call            true (default): call the units here; false: leave
                    the call fields as Cutoff "none" gives them, for
                    aurocCall over a larger pool
    Seed            the random stream's seed (default 0)
    Check           a function handle called with no input before each unit
                    and group (default []); it may throw to stop (the app's
                    Cancel button)
    Groups          the groups table from epochTable (default: built
                    from E.groupIndex / E.group)

  A fields: t [nWindows x 1] (window centers, s), starts, stops (the
  windows, s), edges (row: the boundaries a bar plot draws, half a step
  either side of each center; for tiled windows their edges), window
  (the span the windows cover), auroc [nWindows x nUnits x nGroups],
  count (spikes in each window summed over the group's epochs, same
  size), inModulation [nWindows x 1], mean, phasic, p, q [nUnits x
  nGroups] (NaN where not computed), direction [nUnits x nGroups]
  ("increase" | "decrease" | "none"; "" without a call), modulated
  [nUnits x nGroups], cutoff (the Cutoff), cutoffValue (c; NaN for
  "test" and "none"), nModulated / nIncrease / nDecrease [nGroups x 1],
  null ([nResamples x nUnits x nGroups] single, the shuffled phasic
  modulations, NaN where a unit has none: only with Cutoff "shuffle" and
  Call=false, for aurocCall over a larger pool), nUnits, baseline,
  modulationWindow, method, windows, groups, params
  (every option as used), toolbox (the Statistics and Machine Learning
  Toolbox's version), created.

  Needs the Statistics and Machine Learning Toolbox (tiedrank; tinv for
  "ci"; quantile for "shuffle"; ranksum for the ranksum test).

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
  over the windows inside the modulation window, and the test's p), and
  for Cutoff "shuffle" its null.
    "ci"      (default) as in Macedo-Lima, Hamlette & Caras 2024: c is the
              upper bound of the 95% confidence interval of the mean
              phasic modulation over every unit and group of A,
              mean + t(0.975, n-1) x SD / sqrt(n) (tinv). A unit is
              modulated upwards when its mean auROC is above 0.5 + c,
              downwards when below 0.5 - c
    "fixed"   the same with c = Threshold
    "shuffle" the same with c calibrated by shuffling: c is the (1 - Alpha)
              quantile (quantile) of A.null, the phasic modulations of the
              shuffled data (aurocCurves, Cutoff "shuffle"; [nDraws x
              nUnits x nGroups], NaN where there is none) pooled over every
              unit and group of A. The "ci" cutoff sits barely above the
              mean phasic modulation, so many units with no response exceed
              it; the phasic modulation of only about Alpha of such units
              exceeds this cutoff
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

  Errors: aurocCall:BadOption, aurocCall:NoToolbox ("ci" needs tinv and
  "shuffle" quantile, of the Statistics and Machine Learning Toolbox),
  aurocCall:NoNull ("shuffle" and A holds no null). Warnings (the "ci"
  cutoff): aurocCall:NoCutoff (fewer than two units and groups with a
  phasic modulation; "shuffle": no shuffled value), aurocCall:WideCutoff
  (c >= 0.5, so no unit can be called: too few units for the interval).

  See also aurocCurves, populationAnalysis, pAdjust, tinv, quantile.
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
| `Workers` | `(1,1) double` | `0` | `mustBeInteger, mustBeNonnegative` |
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
  units; the "shuffle" cutoff is the (1 - Alpha) quantile of the shuffled
  phasic modulations of all of them; a "test" cutoff's p values (per
  curve) are adjusted with Correction over the family and called at
  Alpha. It returns
  S = populationSummary(P, GroupBy=, DepthBinUm=, TuningNormalize=).
  With Folder, [P, S, FILES] = ... also writes the tables, figures and a
  JSON record there (writePopulation).

  The selection's groupBy is not used: each unit's PSTH pools every epoch
  the selection keeps, Param gives the dependence on a trial parameter
  and AurocGroupBy splits the auROC's epochs. Units.response is not used either, since every unit is
  tested here with one correction over the family. Filter P.units by
  responsive / tuned instead; passing an enabled Units.response is
  populationAnalysis:ResponseSelection. A dataset that cannot be analyzed
  is left out and listed in P.datasets, with the warning
  populationAnalysis:DatasetSkipped when it has nothing to analyze (no
  units, events or epochs), else populationAnalysis:DatasetFailed.

  P fields
    units     table, one row per unit: dataset, datasetKey, subject (the
              name pattern's SubjectID, else the behavior's), tags (the
              dataset's tags, ";"-joined), a column per dataset variable
              (var_probeDepth: its dataset's value; a number column when
              every dataset's is a number, else a string column; the
              label and units are in VariableDescriptions and
              VariableUnits: DatasetVariables.columns), then
              selectUnits' columns (label, unitId, class, channel,
              channelName, shank, x, y, nSpikes and, with
              Units.quality, the quality metrics), rateHz (nSpikes /
              durationSec), starred (the unit's star on the sort in use,
              a detection channel's its channel's: DatasetFavorites),
              responseStats' columns (nEpochs, baselineRate,
              responseRate, pEvoked, qEvoked, direction, responsive and,
              with Param, nLevels, pTuning, qTuning, tuned, bestLevel,
              bestRate; q over the family), psthPeak (the highest PSTH
              bin whose center lies in the response window, in the PSTH's
              unit), psthLatency (that bin's center, s; NaN when every
              such bin is equal), and the auROC's (P.auroc.calls per
              group): aurocGroup, aurocMean, aurocPhasic, aurocPeak,
              aurocPeakTime, aurocP and aurocQ of the unit's group whose
              mean auROC is farthest from 0.5 (its only group without
              AurocGroupBy), aurocDirection ("increase" | "decrease" when
              called so in some group and never the other way, "mixed"
              when both, "none"; "" without Tests or a call) and
              aurocModulated (in any group)
    psth      t [nBins x 1] (bin centers, s), rate [nBins x nUnits] (each
              unit's PSTH, the rows of P.units), units (its measurement
              unit), window, binSec, smoothSec, measure, baselineMode
    auroc     ([] without Tests) t [nWindows x 1] (window centers, s),
              calls (table, one row per unit and group, a unit's groups
              together: dataset, datasetKey, subject, tags, the
              var_ columns, label, unitId,
              unit (its row of P.units), group, nEpochs, mean and phasic
              (the mean auROC and mean |auROC - 0.5| over the windows
              inside Auroc.modulationWindow; NaN for a unit silent over
              the group's epochs), peak (the auROC there farthest from
              0.5) and peakTime (its window's center, s; both NaN when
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
    datasets  table: datasetKey, dataset, subject, starred (the
              dataset's star: DatasetFavorites), tags (its tags,
              ";"-joined: TagSet.ExportDelimiter), its variables (the
              same var_ columns as in units), status ("done" |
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
    Workers        0 (default): the datasets one after the other here, or,
                   when a process pool is open, on its workers (parfor).
                   N >= 1: on the open process pool, else on one of N
                   workers started (Parallel Computing Toolbox; a worker
                   loads each dataset itself). With a single dataset, or
                   without the toolbox or a pool, they are analyzed here.
                   The results are the same either way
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
| `ErrorType` | `(1,1) string` | `"sem"` | `mustBeMember(opts.ErrorType, ["sem" "std" "ci95"])` |
| `ErrorResamples` | `(1,1) double` | `1000` | `mustBePositive, mustBeInteger` |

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
    starred      starred / not starred (P.units.starred: DatasetFavorites)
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
               psth and tuning also hold lo / hi, the error band of
               each group's mean across its units (errorBounds:
               ErrorType "sem" (default), "std" or "ci95", a bootstrap 95%
               CI with ErrorResamples resamples of the units, default
               1000), and errorType
    params     GroupBy, DepthBinUm, TuningNormalize, ErrorType,
               ErrorResamples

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
| `ShowError` | `(1,1) logical` | `true` |  |
| `Band` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  H = renderPopulation(P, S, KIND, TARGET) draws populationAnalysis' P and
  populationSummary's S into TARGET (an axes, a figure, a panel or a
  tiled layout):
    "psth"       each group's mean PSTH with its error band across its
                 units (S.psth.lo / hi: +/- SEM or SD, or a bootstrap 95%
                 CI, populationSummary's ErrorType)
    "fractions"  per group, the share of the units tested that are
                 excited and suppressed (responsive, by direction) and
                 tuned, and of the units the auROC called, those called
                 up and down (the cutoff, pooled over the family's unit x
                 group curves, in the subtitle)
    "tuning"     each group's mean tuning curve with its error band across
                 its units (S.tuning.lo / hi)
                 (S.tuning.normalize); a text parameter is spaced evenly
    "depth"      every unit at its probe y against its response
                 (responseRate - baselineRate, spikes/s), colored by
                 direction
  Groups take the lines colors in the order of S.groups and are named
  with their unit counts. H: layout ([] when TARGET is an axes), axes.

  Options: Style (an EphysAnalysisConfig Style: FontSize, Grid,
  LineWidth, Legend, LegendLocation, LegendOrientation, LegendBox),
  ShowError (default true: draw the error bands) and Band (the bands'
  look: errorPatch, EphysAnalysisConfig.defaults("ErrorBand"); default
  struct(): the defaults). The error type is S's
  (what populationSummary computed); a summary without lo / hi has its
  mean +/- SEM.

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

### chronuxSettings

```matlab
S = chronuxSettings(s)
```

Complete, checked settings of a Chronux analysis (the analysis app's Chronux tab).

Source: [analysis/chronuxSettings.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/chronuxSettings.m)

<details><summary>Help text</summary>

```text
  S = chronuxSettings() returns the defaults; S = chronuxSettings(S0)
  overlays the struct S0 on them (S0.display on S.display) and checks
  the result. What is analyzed:
    analysis      "spectrum" (mtspectrumc) | "specgram" (mtspecgramc) |
                  "coherence" (coherencyc; cohgramc when overTime) |
                  "spikeSpectrum" (mtspectrumpt) | "spikeSpecgram"
                  (mtspectrumpt over the moving window) | "spikeField"
                  (coherencycpt) | "unitCoherence" (coherencypt) |
                  "itpc" (inter-trial phase coherence: phaseCoherence;
                  over the moving window when overTime)
    signal       the continuous signal: "LFP" (default) | "MUA" |
                  "SPIKE" | "AUX"
    channels      columns of the signal ([] = all)
    pairMode      coherence: "seed" (seed against every other channel
                  or unit picked) | "pair" (seed against partner)
    seed, partner coherence: channels (columns of the signal)
    overTime      coherence, itpc: over time (cohgramc; phaseCoherence
                  over the moving window) instead of one spectrum
    spikeSource   spike analyses: "units" (sorted units) | "detected"
    units         spike analyses: indices into the file's spike trains
                  ([] = all)
    unitSeed, unitPartner   unit-unit coherence: indices of the pair
    fieldChannel  spike-field coherence: the signal's column
  Over which time:
    timeBase      "aligned" (epochs around the Alignment tab's event) |
                  "range" (a stretch of the recording)
    window        aligned: [pre post] s around the event (a fixed window:
                  Chronux takes trials of one length)
    useGroups     aligned: one result per trial group (else all epochs
                  as one)
    range         range: [from to] s on the continuous clock (to Inf =
                  the end)
    segmentSec    range: the artifact-free stretches are cut into
                  back-to-back segments this long, taken as trials
  Chronux params:
    taperMode     "TWK": tapers [TW K] as given | "Wp": the half
                  bandwidth W (Hz) and p, over the trial's (or moving
                  window's) length T: [W*T, floor(2*W*T)-p]
                  (ChronuxDataset.tapersFor)
    TW, K, W, p   the tapers
    pad           FFT padding (-1, 0, 1, ...)
    fpass         [fmin fmax] Hz (fmax Inf = Nyquist)
    err           "none" | "theoretical" | "jackknife" error bars
    errP          their p (0.05: 95%)
    fscorr        spike analyses: the finite-size correction
    spikeFs       spike analyses: the rate of the time grid (Hz)
    movingwin     spectrograms, coherence over time: [window step] s
    detrend       each trial's "none" | "constant" (default: its mean
                  removed) | "linear" trend removed before the spectra
    baseline      aligned spectrograms: "none" | "db" | "percent" |
                  "zscore" | "ratio" against baselineWindow
    baselineWindow  [b0 b1] s from the event: inside window, and at least
                  one moving window long
  How it is drawn (display): scale ("db" | "log" | "linear"), freqScale
  (a spectrogram's frequency axis: "linear" | "log"), layout
  ("grid": a tile per channel, groups overlaid; "overlay": a tile per
  group, channels overlaid), showErr, showPhase, maxTiles, ylim, clim
  ([] = automatic), page.

  Errors: chronuxSettings:BadValue, chronuxSettings:UnknownField,
  chronuxSettings:Baseline (an aligned spectrogram's baseline outside
  the window, or shorter than the moving window).

  See also chronuxTimeBase, chronuxSpectrum, chronuxSpecgram, renderChronux.
```

</details>

### chronuxTimeBase

```matlab
TB = chronuxTimeBase(mode, opts)
```

The trials a Chronux analysis averages over: epochs around events, or segments of a stretch.

Source: [analysis/chronuxTimeBase.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/chronuxTimeBase.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `mode` | `(1,1) string` | *(required)* | `mustBeMember(mode, ["aligned" "range"])` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `E` |  | `[]` |  |
| `Groups` |  | `[]` |  |
| `Window` | `double` | `[]` |  |
| `UseGroups` | `(1,1) logical` | `true` |  |
| `Label` | `(1,1) string` | `""` |  |
| `Range` | `double` | `[0 Inf]` |  |
| `Artifacts` | `double` | `zeros(0, 2)` |  |
| `Duration` | `(1,1) double` | `NaN` |  |
| `Fs` | `(1,1) double` | `NaN` |  |
| `NRows` | `(1,1) double` | `NaN` |  |
| `Segment` | `(1,1) double` | `NaN` |  |

<details><summary>Help text</summary>

```text
  Chronux averages over trials of one length. TB says where each trial
  starts on the continuous clock (row k of a signal at (k-1)/Fs, the
  clock of spike times too), its window, and which group it belongs to.
  Pure: no I/O.

  TB = chronuxTimeBase("aligned", E=E, Groups=G, Window=[pre post])
  takes the epochs of an epochTable E (and its groups table G): trial e
  covers [pre post] s around E.t0Continuous(e), the event on the
  continuous clock. epochTable has already left out the epochs that
  leave the recording or touch an artifact period (for this window: pass
  it the same one). UseGroups=false puts every epoch in one group.

  TB = chronuxTimeBase("range", Range=[from to], Artifacts=IV,
  Duration=D, Segment=SEG) cuts the stretch [from to) s (to Inf = the
  end, D s) into back-to-back segments SEG s long, each a trial, inside
  the stretches clear of the artifact periods IV ([k x 2] [tStart tEnd)
  s): a segment never touches one. What is left at the end of a clear
  stretch, too short for a segment, is left out (secondsShort). With
  Fs=FS (a signal's rate) and NRows the segments are cut on its rows:
  the rows the periods touch are EphysDataset.intervalRows', a segment
  is round(SEG*FS) rows, and TB.window [0 (rows-1)/FS], so a trial is
  exactly that many samples; without Fs (spike trains) on the clock
  itself, TB.window [0 SEG].

  TB fields: mode, starts [n x 1] s (each trial's time 0 on the
  continuous clock: the event, or the segment's first sample), window
  [a b] s from it, span [t0 t1] s (what has to be read: from the first
  trial's start to the last one's end; range: the clear stretches), groupIndex [n x 1], groups
  (index, label, color, n: trials per group), nTrials, runs [k x 2] s
  (range: the clear stretches, [start end)), runRows [k x 2] (range
  with Fs: their rows), secondsUsed, secondsArtifact, secondsShort,
  nDroppedEdge, nDroppedArtifact (aligned: epochTable's counts), label
  (what was asked: Label=, else the range), text (a sentence saying it).

  Errors: chronuxTimeBase:NoTrials (no trial fits), chronuxTimeBase:BadValue.

  See also epochTable, chronuxSettings, chronuxSpectrum.
```

</details>

### chronuxSpectrum

```matlab
R = chronuxSpectrum(D, TB, S, opts)
```

Multitaper power spectra of a signal's channels over trials (Chronux mtspectrumc).

Source: [analysis/chronuxSpectrum.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/chronuxSpectrum.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `D` | `(1,1) struct` | *(required)* |  |
| `TB` | `(1,1) struct` | *(required)* |  |
| `S` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Check` |  | `[]` |  |
| `Provenance` |  | `struct()` |  |
| `Dataset` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  R = chronuxSpectrum(D, TB, S, Name=Value): D a block of a signal
  (chronuxBlockOf, holding the rows TB.span needs), TB a
  chronuxTimeBase, S chronuxSettings. For every column of D and every
  group of TB, the group's trials (chronuxCut: S.detrend removed from
  each) go to mtspectrumc with trialave = 1: the spectrum averaged over
  the trials and the tapers, with jackknife or theoretical error bars
  (S.err). Pure: no I/O, no graphics. Needs Chronux on the path.

  Options
    Check       called with no input after each channel's spectra
                (default []); it may throw to stop (Cancel)
    Provenance  a struct kept as R.provenance (the file, its export)
    Dataset     the dataset's name, kept as R.dataset

  R fields: kind "chronuxSpectrum", f [nF x 1] Hz, S [nF x nCh x nG]
  power (units^2/Hz, e.g. µV^2/Hz), Slo / Shi (the error bars, [] with
  err "none"), labels, channels (D's), nTrials [nCh x nG] (the trials
  each spectrum averages), droppedEdge / droppedNonFinite [nCh x 1],
  groups, params (the exact Chronux params), tapers (TW, K,
  halfBandwidthHz, T, notes), settings, timeBase (TB without its
  per-trial vectors), signal, fs, units, dataset, provenance, created.

  See also chronuxSpecgram, chronuxTimeBase, renderChronux, mtspectrumc.
```

</details>

### chronuxSpecgram

```matlab
R = chronuxSpecgram(D, TB, S, opts)
```

Multitaper spectrograms of a signal's channels (Chronux mtspecgramc).

Source: [analysis/chronuxSpecgram.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/chronuxSpecgram.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `D` | `(1,1) struct` | *(required)* |  |
| `TB` | `(1,1) struct` | *(required)* |  |
| `S` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Check` |  | `[]` |  |
| `MaxMB` | `(1,1) double` | `1000` |  |
| `Provenance` |  | `struct()` |  |
| `Dataset` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  R = chronuxSpecgram(D, TB, S, Name=Value): D a block of a signal
  (chronuxBlockOf), TB a chronuxTimeBase, S chronuxSettings. Each
  spectrum is computed over a window S.movingwin(1) s long, stepped by
  S.movingwin(2) s (the tapers' T is the window). Pure: no I/O, no
  graphics. Needs Chronux on the path.
    aligned  every group's epochs (chronuxCut, S.detrend removed) go to
             mtspecgramc with trialave = 1, then S.baseline compares
             each frequency with its mean over S.baselineWindow
             (chronuxNormalize). R.t is each window's center, s from
             the event: rows w0 .. w0+n-1 of an epoch are centered at
             its time window(1) + (w0-1 + (n-1)/2)/fs
    range    each stretch clear of artifact periods (TB.runs) is one
             spectrogram (S.detrend removed from it first); each window
             goes to the nearest step of one grid of S.movingwin(2) s
             steps over the range, NaN where no window was (the artifact
             periods, and stretches shorter than a window). R.t is s on
             the recording's continuous clock. TB needs the signal's
             rows (chronuxTimeBase Fs=); its segments do not matter
             here, so make them a window long (Segment=movingwin(1))
  Errors chronuxSpecgram:TooLarge when the result would hold more than
  MaxMB, chronuxSpecgram:Short when the window is longer than a trial.

  Options
    Check       called with no input after each channel (default [])
    MaxMB       the result's limit (default 1000)
    Provenance, Dataset   kept in R

  R fields: kind "chronuxSpecgram", t [nT x 1] s, f [nF x 1] Hz, S [nT x
  nF x nCh x nG] (power, or the baseline's units), labels, channels,
  nTrials [nCh x nG], groups, params, tapers, movingwin, baseline (mode,
  window, units: what S holds when normalized), aligned (true / false),
  settings, timeBase, signal, fs, units (of power), dataset,
  provenance, created.

  See also chronuxSpectrum, chronuxTimeBase, renderChronux, mtspecgramc.
```

</details>

### chronuxCoherence

```matlab
R = chronuxCoherence(D, TB, S, opts)
```

Multitaper coherence between pairs of a signal's channels (Chronux coherencyc, cohgramc).

Source: [analysis/chronuxCoherence.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/chronuxCoherence.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `D` | `(1,1) struct` | *(required)* |  |
| `TB` | `(1,1) struct` | *(required)* |  |
| `S` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Check` |  | `[]` |  |
| `MaxMB` | `(1,1) double` | `1000` |  |
| `Provenance` |  | `struct()` |  |
| `Dataset` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  R = chronuxCoherence(D, TB, S, Name=Value): D a block of a signal
  (chronuxBlockOf) holding the channels of every pair, TB a
  chronuxTimeBase, S chronuxSettings. The pairs are S.seed against
  S.partner (pairMode "pair"), or S.seed against every other channel
  of S.channels (all when empty; "seed"), all as columns of the
  signal. For each pair and group the trials of both channels
  (chronuxCut, together, so a trial dropped from one is dropped from
  both) go to coherencyc with trialave = 1: the coherence magnitude C
  (0 to 1) and phase phi (radians: the angle of the cross-spectrum of a
  and b, Chronux's convention) averaged over the trials and tapers, with confC (the magnitude a pair
  of independent signals stays under at 1-p, err "theoretical" or
  "jackknife"), phistd and, jackknife, the bars Clo / Chi. S.overTime:
  cohgramc over the moving window instead, as chronuxSpecgram does (over
  epochs: R.t from the event; over a stretch: one per clear stretch on
  one time grid, NaN in between, no bars). Pure: no I/O, no graphics.
  Needs Chronux on the path.

  Options: Check (called after each pair), MaxMB (a coherogram's limit,
  default 1000), Provenance, Dataset.

  R fields: kind "chronuxCoherence" (or "chronuxCohgram"), f [nF x 1],
  t [nT x 1] (cohgram), C and phi [nF x nP x nG] ([nT x nF x nP x nG]),
  Clo / Chi ([] without jackknife bars), confC [nP x nG] (NaN without
  bars), phistd ([] without), pairs (a table: a, b the signal's columns,
  labelA, labelB, label "a-b"), labels (one per pair), nTrials [nP x nG],
  groups, params, tapers, movingwin, aligned, settings, timeBase,
  signal, fs, dataset, provenance, created.

  See also chronuxSpectrum, chronuxSpecgram, renderChronux, coherencyc, cohgramc.
```

</details>

### chronuxSpikeSpectrum

```matlab
R = chronuxSpikeSpectrum(SP, TB, S, opts)
```

Multitaper spectra of spike trains over trials (Chronux mtspectrumpt).

Source: [analysis/chronuxSpikeSpectrum.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/chronuxSpikeSpectrum.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `SP` | `(1,1) struct` | *(required)* |  |
| `TB` | `(1,1) struct` | *(required)* |  |
| `S` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Check` |  | `[]` |  |
| `Provenance` |  | `struct()` |  |
| `Dataset` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  R = chronuxSpikeSpectrum(SP, TB, S, Name=Value): SP spike trains
  (chronuxTrainsOf), TB a chronuxTimeBase (made without Fs over a
  stretch: segments on the spike clock), S chronuxSettings. Each
  train's spikes are cut into TB's trials (chronuxSpikeCut, stamped from
  the window's start) and, per group, go to mtspectrumpt with trialave
  = 1 on a grid of S.spikeFs Hz over the trial (params.Fs = S.spikeFs),
  S.fscorr its finite-size correction. A point process's spectrum tends
  to its mean rate at high frequencies (R.rate); a dip below it at low
  frequencies is a refractory period, a peak a rhythm. Pure: no I/O, no
  graphics. Needs Chronux on the path.

  Options: Check (called after each train), Provenance, Dataset.

  R fields: kind "chronuxSpikeSpectrum", f [nF x 1], S [nF x nU x nG]
  (spikes/s), Slo / Shi (the error bars, [] with err "none"), rate
  [nU x nG] (spikes/s over the trials), labels (the trains'), index
  (into the file's trains), source, nTrials [nU x nG], zerosp [nU x nG]
  (trials without a spike), groups, params, tapers, settings, timeBase,
  units, dataset, provenance, created.

  See also chronuxSpikeField, chronuxUnitCoherence, renderChronux, mtspectrumpt.
```

</details>

### chronuxSpikeSpecgram

```matlab
R = chronuxSpikeSpecgram(SP, TB, S, opts)
```

Multitaper spectrograms of spike trains over aligned trials (Chronux mtspectrumpt, window by window).

Source: [analysis/chronuxSpikeSpecgram.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/chronuxSpikeSpecgram.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `SP` | `(1,1) struct` | *(required)* |  |
| `TB` | `(1,1) struct` | *(required)* |  |
| `S` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Check` |  | `[]` |  |
| `MaxMB` | `(1,1) double` | `1000` |  |
| `Provenance` |  | `struct()` |  |
| `Dataset` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  R = chronuxSpikeSpecgram(SP, TB, S, Name=Value): SP spike trains
  (chronuxTrainsOf), TB an aligned chronuxTimeBase, S chronuxSettings.
  Each train's spikes are cut into TB's trials (chronuxSpikeCut, stamped
  from the window's start) and, per group, each moving window of
  S.movingwin(1) s, stepped by S.movingwin(2) s on a grid of S.spikeFs Hz
  (params.Fs = S.spikeFs; the tapers' T is the window), goes to
  mtspectrumpt with trialave = 1, S.fscorr its finite-size correction.
  The windows are one grid over the epoch, as chronuxSpecgram's: Chronux's
  own mtspecgrampt spans the first to the last spike, so its times would
  differ from group to group. S.baseline then compares each frequency
  with its mean over S.baselineWindow (chronuxNormalize). R.t is each
  window's center, s from the event. Pure: no I/O, no graphics. Needs
  Chronux on the path.
  Errors chronuxSpikeSpecgram:Short when the window is under two grid
  points or longer than a trial, chronuxSpikeSpecgram:TooLarge when the
  result would hold more than MaxMB, chronuxSpikeSpecgram:Aligned for a
  time base other than "aligned".

  Options
    Check       called with no input after each train (default [])
    MaxMB       the result's limit (default 1000)
    Provenance, Dataset   kept in R

  R fields: kind "chronuxSpikeSpecgram", t [nT x 1] s, f [nF x 1] Hz, S
  [nT x nF x nU x nG] (spikes/s, or the baseline's units), rate [nU x nG]
  (spikes/s over the trials), labels (the trains'), index (into the
  file's trains), source, nTrials [nU x nG], zerosp [nU x nG] (trials
  without a spike), groups, params, tapers, movingwin, baseline (mode,
  window, units), aligned (true), settings, timeBase, signal "spikes",
  fs (S.spikeFs), units, dataset, provenance, created: chronuxSpecgram's
  shape, a train in place of a channel.

  See also chronuxSpecgram, chronuxSpikeSpectrum, renderChronux, mtspectrumpt.
```

</details>

### chronuxUnitCoherence

```matlab
R = chronuxUnitCoherence(SP, TB, S, opts)
```

Coherence between pairs of spike trains (Chronux coherencypt).

Source: [analysis/chronuxUnitCoherence.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/chronuxUnitCoherence.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `SP` | `(1,1) struct` | *(required)* |  |
| `TB` | `(1,1) struct` | *(required)* |  |
| `S` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Check` |  | `[]` |  |
| `MaxMB` | `(1,1) double` | `1000` |  |
| `Provenance` |  | `struct()` |  |
| `Dataset` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  R = chronuxUnitCoherence(SP, TB, S, Name=Value): SP spike trains
  (chronuxTrainsOf; SP.index their numbers), TB a
  chronuxTimeBase (made without Fs over a stretch), S chronuxSettings.
  The pairs are train S.unitSeed against S.unitPartner (pairMode
  "pair"), or against every other train of SP ("seed"), by their
  numbers. Both trains' spikes are cut into TB's trials
  (chronuxSpikeCut, stamped from the window's start) and, per group, go
  to coherencypt with trialave = 1 on a grid of S.spikeFs Hz: the
  coherence magnitude C and phase phi (the angle of the cross-spectrum
  of the seed and the other train, Chronux's convention), confC, phistd and, jackknife, Clo / Chi.
  S.overTime: a coherogram instead, coherencypt over each moving window
  of S.movingwin(1) s stepped by S.movingwin(2) s (the tapers' T is the
  window; no bars): over epochs one grid over the epoch, R.t its
  windows' centers from the event; over a stretch each clear stretch
  (TB.runs) one trial, its windows on one time grid, NaN in between.
  Chronux's own cohgrampt spans the first to the last spike instead, so
  its times would differ from group to group. Pure: no I/O, no graphics.
  Needs Chronux on the path.

  Options: Check (called after each pair), MaxMB (a coherogram's limit,
  default 1000), Provenance, Dataset.

  R fields: kind "chronuxUnitCoherence" (or "chronuxCohgram"), f, t [nT
  x 1] (cohgram), C and phi [nF x nP x nG] ([nT x nF x nP x nG]), Clo /
  Chi, confC [nP x nG], phistd, pairs (a table: a, b the trains'
  numbers, labelA, labelB, label), labels, nTrials (a coherogram over a
  stretch: its windows), zerosp [nP x nG] (trials where either train has
  no spike), groups, params, tapers, movingwin, aligned, settings,
  timeBase, source, signal, fs (S.spikeFs), dataset, provenance, created.

  Errors chronuxUnitCoherence:BadPair (a train not in SP, or a train
  with itself), chronuxUnitCoherence:Short (a moving window under two
  points or longer than the epoch), chronuxUnitCoherence:TooLarge (a
  coherogram over MaxMB).

  See also chronuxSpikeSpectrum, chronuxSpikeField, coherencypt.
```

</details>

### chronuxSpikeField

```matlab
R = chronuxSpikeField(D, SP, TB, S, opts)
```

Spike-field coherence of spike trains with a signal's channel (Chronux coherencycpt, cohgramcpt).

Source: [analysis/chronuxSpikeField.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/chronuxSpikeField.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `D` | `(1,1) struct` | *(required)* |  |
| `SP` | `(1,1) struct` | *(required)* |  |
| `TB` | `(1,1) struct` | *(required)* |  |
| `S` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Check` |  | `[]` |  |
| `MaxMB` | `(1,1) double` | `1000` |  |
| `Provenance` |  | `struct()` |  |
| `Dataset` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  R = chronuxSpikeField(D, SP, TB, S, Name=Value): D a block of a signal
  (chronuxBlockOf) holding S.fieldChannel, SP spike trains
  (chronuxTrainsOf), TB a chronuxTimeBase (with the signal's rows
  over a stretch), S chronuxSettings. The field's trials are cut once
  (chronuxCut, S.detrend removed); each train's spikes are cut to the
  very same samples -- trial i spans the field's rows r .. r+n-1, so its
  spikes are those within half a sample of them, stamped from row r's
  time (r-1)/fs -- and, per group, both go to coherencycpt with trialave
  = 1 on the field's time grid (params.Fs = the signal's rate): the
  coherence magnitude C and phase phi (the angle of the cross-spectrum
  of the field and the spikes, Chronux's convention), confC, phistd and, jackknife, Clo / Chi.
  S.overTime: cohgramcpt over the moving window instead, as
  chronuxCoherence does (over epochs: R.t from the event; over a
  stretch: each clear stretch one trial, its windows on one time grid of
  S.movingwin(2) s steps, NaN in between; no bars). Pure: no I/O, no
  graphics. Needs Chronux on the path.

  Options: Check (called after each train), MaxMB (a coherogram's limit,
  default 1000), Provenance, Dataset.

  R fields: kind "chronuxSpikeField" (or "chronuxCohgram"), f, t [nT x 1]
  (cohgram), C and phi [nF x nU x nG] ([nT x nF x nU x nG]), Clo / Chi,
  confC [nU x nG], phistd, pairs (a table: the train's index, labelA
  (the train), labelB (the field channel), label), labels, field (the
  channel's column and label), nTrials (a coherogram over a stretch: its
  windows), zerosp [nU x nG] (trials without a spike), groups, params,
  tapers, movingwin, aligned, settings, timeBase, signal, fs, dataset,
  provenance, created.
  Errors chronuxSpikeField:NoField, chronuxSpikeField:Short (a moving
  window under two samples or longer than the epoch),
  chronuxSpikeField:TooLarge (a coherogram over MaxMB).

  See also chronuxSpikeSpectrum, chronuxUnitCoherence, chronuxCoherence, coherencycpt, cohgramcpt.
```

</details>

### chronuxNormalize

```matlab
[S, units] = chronuxNormalize(S, t, mode, window, winSec, fs)
```

A spectrogram against its baseline, frequency by frequency.

Source: [analysis/chronuxNormalize.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/chronuxNormalize.m)

<details><summary>Help text</summary>

```text
  [S, UNITS] = chronuxNormalize(S, T, MODE, WINDOW, WINSEC, FS): S is
  [nT x nF x ...] power on the times T (s from the event, the centers of
  moving windows WINSEC long; 0 when left out); each frequency (and
  channel, group) is compared with its mean power B over the moving
  windows that lie wholly inside WINDOW [b0 b1] s (a window reaching past
  the baseline's end holds post-event power, which would dilute the
  change it is compared with). With FS, a window is round(WINSEC*FS)
  samples at FS Hz, and it lies inside when its first and last samples
  do (they are (n-1)/FS s apart, so a window starting on b0 and as long
  as the baseline counts); without it, a window spans WINSEC.
    "db"       10*log10(S ./ B)   (dB change)
    "percent"  100 * (S - B) ./ B (% change)
    "zscore"   (S - B) ./ SD      (z; SD over the baseline's times)
    "ratio"    S ./ B
    "none"     S as it is
  UNITS names what S then holds. Errors chronuxNormalize:NoBaseline when
  no moving window lies inside WINDOW (a "zscore": fewer than two),
  chronuxNormalize:BadMode for a
  MODE not listed. NaN windows are left out of B (and SD).

  chronuxSpecgram and chronuxSpikeSpecgram normalize with it (their
  windows are samples: FS given); so does a script of its own Chronux
  spectrograms, for the analysis app's rule (S_ExampleChronuxSpikes:
  mtspecgrampt's windows span WINSEC around each time, no FS).

  See also chronuxSpecgram, chronuxSpikeSpecgram, chronuxSettings.
```

</details>

### phaseCoherence

```matlab
R = phaseCoherence(D, TB, S, opts)
```

Inter-trial phase coherence (ITPC) of a signal's channels: how alike each frequency's phase is from trial to trial.

Source: [analysis/phaseCoherence.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/phaseCoherence.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `D` | `(1,1) struct` | *(required)* |  |
| `TB` | `(1,1) struct` | *(required)* |  |
| `S` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Check` |  | `[]` |  |
| `MaxMB` | `(1,1) double` | `1000` |  |
| `Provenance` |  | `struct()` |  |
| `Dataset` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  R = phaseCoherence(D, TB, S, Name=Value): D a block of a signal
  (chronuxBlockOf), TB an aligned chronuxTimeBase (the epochs around an
  event and their trial groups), S chronuxSettings (the multitaper
  settings the spectral figure panels share: taperMode, TW, K, W, p,
  pad, fpass, detrend, err, errP, overTime, movingwin). For each channel
  and trial group, each trial (chronuxCut, S.detrend removed) is
  multiplied by each Slepian taper (dpss) and Fourier transformed; each
  coefficient is kept as its phase alone (a unit phasor), and
      ITPC(f) = mean over the K tapers of |mean over the N trials of exp(i*phase)|
  0 when the phases are random from trial to trial, 1 when every trial
  has the same phase. One taper (TW 1, K 1) gives the usual single-taper
  ITPC; several average independent estimates, a smoother ITPC with
  less variance (each taper's phase is consistent across the trials,
  so they are averaged after the magnitude, never pooled).
    S.overTime false   one ITPC over the whole epoch (TB.window)
    S.overTime true    an ITPC over each moving window S.movingwin
                       ([window step] s) along the epoch: an image over
                       time and frequency, R.t each window's center, s
                       from the event (as chronuxSpecgram places them)
  The 0 Hz and Nyquist bins are left out (their coefficients are real:
  their phase is 0 or pi whatever the signal).
  With S.err "theoretical" or "jackknife", R.confC is the level the ITPC
  of N trials of random phases stays under with probability 1 - S.errP,
  the same statistic over 4000 draws of uniform random phases (a fixed
  seed: the same level on every call; for many trials, Rayleigh's
  asymptotic law of each taper's resultant). With one taper it is close
  to Rayleigh's sqrt(-log(errP) / N); the ITPC is biased up by about
  sqrt(pi / (4N)) with few trials, which this level accounts for. With
  "jackknife" (not over time) R.Clo / R.Chi are the confidence bars at
  1 - S.errP: the leave-one-trial-out jackknife's standard error times
  the t quantile (tinv, Statistics and Machine Learning Toolbox), within
  0 to 1. Pure: no I/O, no graphics. Needs no Chronux (the tapers are the
  Signal Processing Toolbox's dpss).

  Options: Check (called with no input after each channel), MaxMB (the
  result's limit, default 1000), Provenance, Dataset.
  Errors phaseCoherence:Aligned (TB is not aligned), phaseCoherence:Short
  (a moving window under two samples or longer than the epoch),
  phaseCoherence:Fpass (no frequency left in fpass), phaseCoherence:TooLarge.

  R fields: kind "phaseCoherence", f [nF x 1] Hz, t [nT x 1] s (over
  time; else 0 x 1), C [nF x nCh x nG] (over time [nT x nF x nCh x nG]),
  Clo / Chi ([] without jackknife bars), confC [nCh x nG] (NaN without
  a level), labels, channels, nTrials [nCh x nG], groups, params,
  tapers, movingwin, overTime, aligned (true), settings, timeBase,
  signal, fs, dataset, provenance, created.

  Example: the ITPC of an LFP channel over the epochs around Stim onset
    TB = chronuxTimeBase("aligned", E=E, Window=[-0.2 0.8]);
    S = chronuxSettings(struct('analysis', "itpc", 'TW', 2, 'K', 3, 'fpass', [2 80]));
    R = phaseCoherence(chronuxBlockOf(Y, fs, meta, "LFP", meta.label), TB, S);
    plot(R.f, R.C(:, 1, 1)); yline(R.confC(1, 1), '--');

  See also chronuxSettings, chronuxSpecgram, chronuxCoherence, chronuxTimeBase, dpss.
```

</details>

### rippleStimuli

```matlab
S = rippleStimuli(src, E, ref, stim)
```

Which TORC or DMR each epoch presented: its stimgen generation record.

Source: [analysis/rippleStimuli.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/rippleStimuli.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `E` | `table` | *(required)* |  |
| `ref` | `(1,1) struct` | *(required)* |  |
| `stim` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  S = rippleStimuli(SRC, E, REF, STIM) finds, for every epoch of E
  (epochTable of the dataset SRC, aligned to the eventRef REF), the
  stimgen generation record of the stimulus it presented, as STIM says
  (an STRF panel's options.stim, EphysAnalysisConfig.defaults("RippleStim")):

  STIM.source "log": a stimgen presentation log (STIM.file, a
    stimgen_run_*.mat written by StimPlayer, FormatVersion 1). The k-th
    onset of REF.line is presentation k of the log: the line's onsets are
    every interval of the line over the recording, cleaned and filtered as
    REF says (stitchGapSec, refractorySec, min/maxDurationSec, timeRange
    in recording time), whatever REF.which and scope pick for the epochs.
    Refused (rippleStimuli:Count) unless there are as many onsets as
    presentations, and (rippleStimuli:Timing) unless every interval
    between two onsets is within STIM.tolerance s of the interval between
    the two presentations' StimOrderTime. Each epoch is the presentation
    whose onset is its event (E.t0 - REF.offsetSec, to within half a
    sample), so REF must align to the line's onsets (edge "onset", no
    offsetParam, no sequence: rippleStimuli:Ref). Its record is the log's
    StimRecord of that presentation. STIM.item (a bank item's name or
    number, "" = every item) keeps the presentations of one bank item.
  STIM.source "parameter": each epoch's trial holds the variant
    (combination) index the stimulus played in the trial column
    STIM.parameter, a positive whole number; STIM.file names where the
    variant's record comes from: a presentation log (the StimRecord of a
    presentation of that item and variant), a stimgen bank (.spl: the
    item regenerated at that variant) or a stimgen.DMR envelope export
    (DMR.export_envelope: the combination's Record). STIM.item names the
    bank item of a log or bank ("" = its only item).

  A record that does not carry what makes the envelope -- a TORC logged
  before stimgen recorded its ripple phases -- is regenerated from the
  log's bank at the variant played (stimgen.StimType.fromStruct and
  set_variant_index), and refused unless its variant values and length
  match the logged record and its Seed is not negative (a negative Seed
  drew random phases that were never recorded). Regenerating needs
  stimgen on the MATLAB path (rippleStimuli:NoStimgen); a record logged
  with everything needs nothing.
  STIM.file is an absolute path or one relative to the dataset's output
  folder (SRC.folder).

  S fields
    records       1 x nU cell: the distinct generation records (stimgen.TORC
                  or stimgen.DMR, Generated true)
    kinds         1 x nU "TORC" | "DMR" | "RN" (a DMR record whose
                  EnvelopeMode is "RippleNoise")
    index         nE x 1: each epoch's record in records (NaN: none: not a
                  ripple stimulus, another item, no record, no value)
    item          nE x 1: each epoch's bank item (NaN: unknown)
    itemNames     the bank's item names (string row; "" without a bank)
    presentation  nE x 1: the presentation of the log ("log"; else NaN)
    variant       nE x 1: the variant index played (NaN: unknown)
    file          the file read
    source        STIM.source
    check         the log's match ("log"; else []): nOnsets, nPresented,
                  maxIntervalError (s), tolerance (s)
    dropped       counts of epochs left without a record, by reason:
                  noPresentation, otherItem, notRipple, noRecord, noValue
  Errors: rippleStimuli:NoFile, rippleStimuli:BadFile, rippleStimuli:Ref,
  rippleStimuli:Count, rippleStimuli:Timing, rippleStimuli:Item,
  rippleStimuli:NoParam, rippleStimuli:NoStimgen,
  rippleStimuli:Regenerated (a regenerated stimulus that is not the one
  logged), and resolveEvents' for REF.line.

  See also rippleStrf, epochTable, resolveEvents.
```

</details>

### rippleStrf

```matlab
R = rippleStrf(spikes, records, index, sets, opts)
```

Spectrotemporal receptive fields from responses to TORCs or dynamic moving ripples.

Source: [analysis/rippleStrf.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/rippleStrf.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `spikes` | `cell` | *(required)* |  |
| `records` | `cell` | *(required)* |  |
| `index` | `double` | *(required)* |  |
| `sets` | `double` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `SetLabels` | `string` | `strings(1, 0)` |  |
| `Rate` | `(1,1) double` | `4000` | `mustBePositive, mustBeFinite` |
| `MaxLag` | `(1,1) double` | `0.1` | `mustBePositive, mustBeFinite` |
| `Skip` | `(1,1) double` | `NaN` |  |
| `Alpha` | `(1,1) double` | `0.002` | `mustBeGreaterThan(opts.Alpha, 0), mustBeLessThan(opts.Alpha, 1)` |
| `RtfPad` | `(1,1) double` | `1` | `mustBeInteger, mustBePositive` |
| `CrhBins` | `(1,2) double` | `[25 0.25]` | `mustBePositive, mustBeFinite` |
| `CrhLag` | `(1,1) double` | `0` | `mustBeNonnegative, mustBeFinite` |
| `SnrSpikes` | `(1,1) double` | `100` | `mustBeInteger, mustBePositive` |
| `Envelope` |  | `[]` |  |
| `Trajectory` |  | `[]` |  |
| `Check` |  | `[]` |  |
| `MaxPoints` | `(1,1) double` | `32768` | `mustBeInteger, mustBePositive` |

<details><summary>Help text</summary>

```text
  R = rippleStrf(SPIKES, RECORDS, INDEX, SETS) estimates, for each set of
  epochs, the spectrotemporal receptive field (STRF) of a spike train
  from the stimuli the epochs presented, with its significance, ripple
  transfer function, conditioned response histogram and statistics:
    SPIKES   nE x 1 cell: each epoch's spike times, s from its stimulus
             onset (epochSpikes of a window covering the stimulus)
    RECORDS  1 x nU cell: stimgen generation records (stimgen.TORC or
             stimgen.DMR, Generated true: rippleStimuli's records)
    INDEX    nE x 1: each epoch's record (NaN: the epoch is not used)
    SETS     nE x 1: each epoch's set, 1..nS (NaN: not used), e.g. its
             trial group or bank item. Each set gets its own STRF

  Every set holds one kind of stimulus (a set mixing TORCs, DMRs and
  ripple noise is refused: rippleStrf:MixedStimuli) on one carrier grid
  (rippleStrf:Grid). Times are on a grid of Rate Hz (default 4000, the
  rate Escabi & Schreiner sampled their envelopes at): each spike is
  placed at the nearest grid time, and the STRF is read at lags
  0:1/Rate:MaxLag (default 0.1 s, their 0-100 ms). Each presentation is
  analyzed from Skip s after its onset to its end; the spikes in the
  first Skip s are left out (default NaN = automatic: MaxLag for a DMR or
  ripple noise, so every lag reads the stimulus; for a TORC one ripple
  period when it holds two or more, else 0). The envelope is the one
  each presentation played: stimgen.TORC.envelope_from_record and
  stimgen.DMR.envelope_from_record (stimgen on the MATLAB path), or the
  function Envelope= names.

  The STRF (Escabi MA, Schreiner CE 2002, J Neurosci 22:4114-4131;
  Klein DJ, Depireux DA, Simon JZ, Shamma SA 2000, J Comput Neurosci
  9:85-111) is a sum of the envelope S (dB) at each spike's lags,
  divided by a normalizer and the time analyzed:
    DMR, ripple noise   STRF(tau,x) = 1/(sigma^2 T) sum_n S(t_n - tau, x)
                        (Escabi & Schreiner Eq. 10): sigma^2 the mean
                        square of the envelope over the time analyzed (dB^2;
                        M^2/8 for a DMR), T that time (s). Units: spikes/s
                        per dB. strfRate = sigma * STRF (their rate-normalized
                        STRF, spikes/s) is what is drawn
    TORC                C(tau,x) = 1/T sum_n S(t_n - tau, x) of each TORC
                        (Klein et al. Eq. 19, the period-averaged
                        response against one period: the envelope is
                        periodic, so lags before the onset read the
                        period before), STRF = C / a^2 (Eq. 38), a the
                        TORC's RippleAmplitude; TORCs of one ripple set
                        (the same rates and densities: phase averaging,
                        Eq. 33-34) averaged, different sets (method I)
                        summed (Eq. 39). Sets that share a ripple
                        component are refused (rippleStrf:Overlap): the
                        sum would count it twice. Units: spikes/s per
                        dB; strfRate = STRF
  Significance (Escabi & Schreiner, "Statistically significant STRF"):
  with spike times unrelated to the stimulus, each pixel is normal with
  mean 0 and variance sum_u w_u^2 N_u sigma_u^2 (w_u the weight of
  stimulus u above, N_u its spikes, sigma_u^2 its envelope's mean
  square): pixels beyond z = sqrt(2) erfcinv(Alpha) times that SD are
  significant (Alpha 0.002: 3.09 SD). For a TORC this is the same null
  applied to the TORC's envelope (Klein et al. state none). R.sets.sig
  is that mask; strfSig the drawn STRF with the other pixels 0.

  R.sets(s), for each set:
    label, kind ("TORC" | "DMR" | "RN"), nEpochs, nStimuli, nSpikes (the
    spikes analyzed), duration (T, s), rate (nSpikes / T, spikes/s), skip
    (s; a TORC's per stimulus), lags (1 x nL, s), x (nX x 1, octaves above
    the lowest carrier), freq (nX x 1, Hz), strf, strfRate, strfSig
    (nX x nL), units (of strfRate), sigma2 (DMR, RN: dB^2; TORC: NaN),
    amplitude (TORC: each stimulus's a, dB), threshold (the SD times z,
    in STRF units), sig (logical nX x nL), rippleSets (TORC: how many),
    droppedSpikes (in the stimulus but off the grid's end, or, for a DMR,
    too early for every lag to read the stimulus)
    rtf (nOmega x nFm), rtfFm (1 x nFm, Hz), rtfOmega (nOmega x 1, c/o):
      the ripple transfer function, |H(w, Omega)| of the significant
      STRF (strfSig), Klein et al. Eq. 14: H(w, Omega) = 1/(TX) sum over
      tau, x of STRF(tau, x) exp(-i 2 pi (w tau - Omega x)), on
      Omega >= 0 (the rest is its mirror). H is indexed by the stimulus
      ripple: w > 0 with Omega > 0 is a downward-moving ripple (the TORC's
      positive RippleDensity, the DMR's positive Fm), as the CRH's axes.
      Escabi & Schreiner draw their RTFs with the opposite sign of Fm
      (positive = upward sweep). RtfPad (default 1) zero-pads the
      transform RtfPad times in each dimension (a finer grid, the same
      transform)
    best: the best ripple, struct with fm, omega (Hz, c/o: |H|'s peak;
      Escabi & Schreiner's bTM, bRD), magnitude, and the peaks of each
      half (fmPos, omegaPos, magPos for w >= 0; fmNeg, omegaNeg, magNeg
      for w <= 0); secondary true when the other half's peak is at least
      half the best's (their rule for a second best); NaN with no
      significant pixel
    crh (nOmega x nFm counts), crhRate (spikes/s: counts / crhOccupancy),
      crhOccupancy (s the stimulus spent in each bin over the time
      analyzed), crhFmEdges, crhOmegaEdges: the conditioned response
      histogram of a DMR (Escabi & Schreiner Eq. 15): each spike counted
      at the Fm and Omega its stimulus had CrhLag s (default 0) before
      it, in bins CrhBins = [dFm dOmega] (default [25 0.25]); [] for a
      TORC or ripple noise (its envelope is a sum of NumEnvelopes ripples)
    energy   DMR, RN: Eq. 13, sqrt(sum over x and tau of strfSig^2 dtau)
             (strfSig of the rate-normalized STRF, dtau in s); NaN for
             a TORC
    pli      DMR, RN: Eq. 14, (max - min of strfSig) / rate / Delta,
             Delta = (max S - min S) / sigma of the envelopes played
             (Appendix C: sqrt(8) for a DMR, sqrt(12) for uniform ripple
             noise); NaN for a TORC
    delta    that Delta
    snrMean, snrMax   with SnrSpikes (default 100) spikes chosen at
             random (a fixed seed: the same each time; the global stream
             is not touched), their STRF's significant pixels' rms and
             maximum |value| in SDs of the null (Escabi & Schreiner); NaN
             with fewer spikes or no significant pixel
    notes    lines worth saying (what was left out, the normalizer)
  R.compare: a table, a row per pair of sets (a, b: labels; ia, ib):
    si   similarity index (Eq. 11), the correlation of the two STRFs over
         the pixels significant in either (NaN: other grids, no pixel)
    rdi  rate disparity index (Eq. 12), percent: s((ra/rb)^s - 1) 100,
         s = sign(ra - rb)
    mdi  magnitude disparity index, as rdi with the energies (NaN for TORCs)
  R.settings: rate, maxLag, skip, alpha, z, rtfPad, crhBins, crhLag,
  snrSpikes. R.kind "rippleStrf".

  Options: SetLabels (string, one per set), Rate, MaxLag, Skip, Alpha,
  RtfPad, CrhBins, CrhLag, SnrSpikes, Envelope (@(rec, t) -> [S, x]),
  Trajectory (@(rec, t) -> struct Omega, Fm), Check (called between
  blocks: a checkpoint that may throw), MaxPoints (grid times per
  envelope block, default 32768).
  Errors: rippleStrf:NoStimgen, rippleStrf:MixedStimuli, rippleStrf:Grid,
  rippleStrf:Skip, rippleStrf:MaxLag, rippleStrf:Overlap.

  See also rippleStimuli, epochSpikes.
```

</details>

### epochMatrix

```matlab
[R, T] = epochMatrix(source, S, opts)
```

Every dataset's units or channels around an event, in one matrix: data(row, time, group).

Source: [analysis/epochMatrix.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/epochMatrix.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `source` |  | *(required)* |  |
| `S` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Datasets` |  | `[]` |  |
| `Info` |  | `[]` |  |
| `Runs` |  | `[]` |  |
| `Recompute` | `(1,1) logical` | `false` |  |
| `ProgressFcn` |  | `[]` |  |
| `CheckFcn` |  | `[]` |  |
| `LogFcn` |  | `@(msg) fprintf('%s\n', msg)` |  |
| `StampFcn` |  | `[]` |  |
| `Workers` | `(1,1) double` | `0` | `mustBeInteger, mustBeNonnegative` |
| `ReleaseFcn` |  | `[]` |  |
| `LocalFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  [R, T] = epochMatrix(RUNNER, S) computes, for each dataset of RUNNER (an
  EphysAnalysisRunner that has found its datasets; or an
  EphysAnalysisConfig, whose datasets are found first, as
  populationAnalysis does), one part with the settings S
  (epochMatrixSettings: a struct, [] for the defaults, or a settings
  file), and assembles the parts into R. T is DatasetRuns.run's table:
  key, name, status ("done", "cached", "skipped", "error"), message,
  seconds. R = epochMatrix(PARTS, S, Info=) only assembles PARTS (below).

  A part is one dataset's result. For spikes (S.data "units" or
  "detected") it is the per-dataset loop of the OFC analysis script:
    [st, u] = selectUnits(src, S.units, Ref=S.ref, Selection=S.selection)
    [E, G]  = epochTable(src, S.ref, Window=S.window, Selection=S.selection)
    P = spikePSTH(st, E, Window=[pre post], BinSec=S.binSec, Raster=false,
          Meta=u, Groups=G, Check=, Measure=S.measure)
    (measure "auroc": BaselineMode="auroc", Baseline=S.baseline,
          Auroc=S.auroc instead of Measure)
  with the rows from P.meta (Auroc.modulatedOnly may drop units). No
  Baseline= is passed to epochTable, as in the script. For signals
  (S.data "LFP", "MUA", "SPIKE" or "AUX"):
    [Y, fs, meta] = selectChannels(src, S.data)   (AUX: Channels=S.signal.channels)
    [Y, fs] = resampleSignal(Y(:, <the columns below>), fs, S.signal.downsample.(S.data))
          (only when that rate is set and below fs: anti-aliased, then
          every step below works at the new rate; R.t is its sample times)
    [E, G] = epochTable(src, S.ref, Window=S.window, Selection=S.selection)
    P = evokedPotential(Y, fs, E, Window=[pre post], Channels=<the columns
          whose meta.recordingChannel is in S.signal.channels and whose
          meta.shank is in S.signal.shanks>, Groups=G, Meta=, Baseline=,
          Detrend=, Rectify=, Magnitude=, Statistic=, Units=, Check=)
  using P.mean, one row per channel (one row with signal.magnitude, the
  channels' vector magnitude, e.g. AUX's accelerometer). Only the group
  means are kept, and the epochs only with S.keepEpochs (Raster=true for
  spikes, KeepEpochs=true for signals). signal.channels are recording
  channels, as units.channels are (AUX: its columns); signal.shanks is
  not used for AUX.
  A part is a struct: values [time x row x group], t (column), labels
  (one per group, column), groupValues (table: one row per group, one
  column per groupBy parameter, the group's value; no columns without
  groupBy), rows (table), nEpochs (per group), valueUnits, and with
  S.keepEpochs epochs (struct: E, the epochs (epochTable's rows; for
  signals only those evokedPotential kept, in data's order); spikes, one
  per row, times and epoch from P.raster; data, signals' P.data as [row
  x time x epoch]). With one
  groupBy parameter a label is the group's bare value: a number (double)
  for a numeric parameter, else its text ("<missing>" for a missing
  value); with several, G.label ("Depth = 3, Level = 2"); without
  groupBy, "all".

  The parts are kept in a DatasetRuns (Runs=) under the name
  "epochMatrix/" + S.data with the id of epochMatrixSettings and the
  stamp of the dataset's outputs (StampFcn; default outputsStamp), so a
  dataset is computed again only when the settings that apply to S.data
  change (a change to an LFP option keeps the spike parts), when its
  outputs change (a new sort, phy curation, a new spikes, signal,
  behavior or manifest file), with Recompute, or when it is new. A
  dataset with nothing to compute is "skipped" (the error ids of
  populationAnalysis, plus selectChannels:NoSignal,
  spikePSTH:NoneModulated and epochMatrix:NoChannels) and kept so until
  its stamp changes; any other error leaves it out with the warning
  DatasetRuns:DatasetFailed.

  Assembly matches the script: the rows are stacked in dataset order
  (the union of their columns; a column some datasets lack is missing,
  NaN, NaT or <missing>, in their rows, and an integer column becomes
  double); groups are matched across datasets and ordered by
  S.selection.groupOrder ("ascending", "descending" reverses it,
  "appearance": as first met, dataset by dataset):
    one parameter    matched by label. Numbers stay numbers when every
                     dataset's are (ascending: up, NaN last; NaN is one
                     label); otherwise every label is text, string(value)
                     for a number ("3", "0.5", "NaN"), so a dataset whose
                     Depth is numeric and one whose Depth is text line up.
                     Text sorts alphabetically, as selectTrials sorts a
                     text parameter; with numbers and text mixed, the
                     labels that read as numbers come first, by value.
    several          matched by their values (groupValues), each
                     parameter as above (numbers by value, text
                     alphabetically), the first parameter first, as
                     selectTrials orders a dataset's groups (Depth 9
                     before Depth 10 ascending). The labels are text,
                     "Depth = 9, Level = 2" (numbers "%.10g").
  Last, the values are normalized as S.normalize asks
  (epochMatrixNormalize; none by default): a change to it computes no
  dataset again.

  R fields (size(R.data) = [height(R.rows), numel(R.t), numel(R.groupLabels)])
    R.data         double [nRows x nTime x nGroups]
                   The values: data(row, time, group). It holds the
                   measure (rate, count or auROC) for spikes, and the
                   group mean or median for signals. Wherever a row's
                   dataset has no epochs in a group, the value is NaN.
                   With settings.normalize.method other than "none" the
                   values are normalized (R.raw holds them before).
    R.rows         table, nRows rows
                   One row per unit (spikes) or channel (signals), in
                   data's first-dimension order. Columns for every kind:
                   label, Dataset (key), Subject, Date (day),
                   Tags (";"-joined), then a column per dataset variable
                   (var_probeDepth, DatasetVariables.columns: a number
                   column when every dataset's value is a number, else a
                   string column; the label and units are in the table's
                   VariableDescriptions and VariableUnits). Units add unitId, class ("su",
                   "mua", "det", ...), channel, channelName, shank, x, y,
                   nSpikes, and nSites/sites when merged. Channels add
                   channel, shank, x, y, units. A column that some
                   datasets lack is missing (missing/NaN) in their rows.
    R.t            double column, nTime
                   Times along data's second dimension, in s from the
                   event. For spikes these are bin centers (auROC window
                   centers for auroc); for signals, sample times.
    R.groupLabels  column, nGroups
                   Labels along data's third dimension, in
                   settings.selection.groupOrder. Numeric when grouped by
                   one parameter that is numeric in every dataset (e.g.
                   Depth), otherwise string: the value's text for one
                   parameter, "Depth = 3, Level = 2" for several.
    R.rowKind      string
                   "unit" or "channel".
    R.valueUnits   string
                   The unit of data: "spikes/s", "spikes/bin", "auROC",
                   "uV" or "V"; normalized: "z", "%", "x baseline" or
                   "0-1" ("subtract" keeps the unit). Use it for axis
                   labels.
    R.settings     struct
                   The settings that made R (see the table above), e.g.
                   R.settings.measure, R.settings.data,
                   R.settings.window.pre.
    R.datasets     table, one row per ticked dataset
                   key, name, subject, date, tags (";"-joined), the
                   dataset variables (a var_<name> column each, as in
                   R.rows), status ("done", "cached", "skipped" or
                   "error"), message, nRows, nEpochs, nGroups, seconds.
                   This table answers "why is dataset X missing".
    R.keys         string column
                   The datasets whose rows are in R, in row order.
    R.created      datetime
                   When the result was assembled.
    R.raw          double, the size of R.data, or []
                   The values before normalization ([] when
                   settings.normalize.method is "none").
    R.normalization struct
                   How R.data was normalized (epochMatrixNormalize):
                   method, baseline, scope, rawUnits, center and scale
                   (R.data = (R.raw - center) ./ scale), undefined
                   (logical [nRows x nGroups]: NaN for a zero or flat
                   baseline), nBaseline.
    R.labels       struct
                   Labels and a description in words (epochMatrixLabels):
                   value (R.data's axis label), measure, time (R.t's),
                   event, group, groups (one per group), rows, trials,
                   window, bins, baseline, normalization, description.
    R.epochs       struct column, one per dataset of R.keys, or []
                   Each epoch before any average, with
                   settings.keepEpochs ([] without). Fields: key, name,
                   rows (its rows of R.rows and R.data), E (its epochs,
                   epochTable's table, plus resultGroup: the epoch's
                   group in R.groupLabels, data's third dimension),
                   spikes and data. Spikes: spikes(k) for its k-th row
                   holds times (s from the event, inside the window's
                   whole bins) and epoch (each spike's row of E); data is
                   []. Signals: data single [nRows x nTime x nEpochs],
                   data(row, time, epoch) at R.t, each epoch after
                   detrend, baseline, magnitude and rectify (what is
                   averaged), E's rows in its third dimension's order
                   (the epochs off the signal or not finite are left
                   out); spikes is []. Never normalized.
  Notes on the fields:
    Subject and Date come from subjectAndDate: the subject from the
    dataset's name (the project's name pattern); the date is the day
    the recording started (the project's AcqDate) when that is known,
    else the date in the name. DatasetBrowser's table gives the same
    (both use one function with the same inputs).
    Group labels: NaN is treated as one label, and groups are matched
    across datasets as described above.
  ("The table above" is epochMatrixSettings' list of the fields of S.)

  Options
    Datasets     the datasets to use: keys, names or indices of the
                 runner ([] = all of them)
    Info         table: key, name, subject, date (datetime, the day),
                 tags (";"-joined) and, optionally, a var_<name> column
                 per dataset variable (DatasetVariables.columns), one
                 row per dataset; default: from the runner without
                 loading a source (subject and date as described above,
                 outputTags, outputVariables). Its rows give R.rows'
                 Subject, Date, Tags and var_ columns
    Runs         a DatasetRuns that keeps the parts (default: a new one,
                 dropped afterwards). Pass one to reuse parts across
                 calls; after a cancel it holds the parts finished
    StampFcn     STAMP = StampFcn(key), the stamp of the dataset's
                 outputs a kept part must match (DatasetRuns.run).
                 Default: outputsStamp of the runner's DatasetOutputs
                 (no file opened; one listing of the sorting folder per
                 dataset, cached ones included). DatasetBrowser passes
                 the stamps of its scan. @(key) "" ignores the outputs
    Recompute    true: compute every dataset again (default false); the
                 kept parts of the datasets are dropped first
    ProgressFcn  ProgressFcn(fraction, message) before each dataset
    CheckFcn     CheckFcn() before each dataset and between units (every
                 16 epochs for signals); it may throw an error whose id
                 ends in ":Canceled" to stop
    LogFcn       LogFcn(message) per dataset (default: print; [] = quiet)
    Workers      0 (default): the datasets one after the other, here;
                 N >= 1: up to N at once on process workers
                 (DatasetRuns.run's Workers; CheckFcn then stops between
                 datasets, not inside one)
    ReleaseFcn   ReleaseFcn(SRC) after each dataset computed here
                 (DatasetRuns.run's). [] (default): its outputs' cache is
                 cleared, so one dataset's spikes and signals are held at a
                 time; DatasetBrowser passes its DatasetCache's, which keeps
                 them for the next compute
    LocalFcn     TF = LocalFcn(key): with Workers, true computes the
                 dataset here (DatasetRuns.run's; [] = none)

  PARTS (assembly only) is a struct array or a cell array of part
  structs; each may hold key (default "part<k>"); nEpochs, valueUnits and
  groupValues are optional (without groupValues of two or more columns,
  the groups are matched by label). Info (optional) names the keys'
  datasets.

  Errors: epochMatrix:NoData (no dataset gave rows; the message lists
  why), epochMatrix:TimeBase (the datasets' t differ, e.g. different bins
  or signal rates; named), epochMatrix:Canceled (the finished parts stay
  in Runs), epochMatrix:UnknownDataset, epochMatrix:BadSource,
  epochMatrix:BadPart, and epochMatrixSettings' (SeveralData: S.data
  holds several kinds; compute each with epochMatrixSettings(S, Kind=K),
  as DatasetBrowser does).

  Example
    cfg = EphysAnalysisConfig(); cfg.Source.Root = "D:\EPHYS";
    r = EphysAnalysisRunner(cfg);
    S = epochMatrixSettings(ref=eventRef(line="Stim"), window=epochWindow(pre=-1, post=1), ...
        selection=trialSelection(response="Hit", groupBy="Depth", groupOrder="descending"), ...
        data="detected", units=struct('shanks', 1:4, 'merge', struct('enabled', true)));
    runs = DatasetRuns();
    R = epochMatrix(r, S, Runs=runs);
    imagesc(R.t, 1:height(R.rows), R.data(:, :, 1));

  See also epochMatrixSettings, DatasetRuns, outputsStamp, spikePSTH,
  evokedPotential, selectUnits, selectChannels, epochTable, selectTrials,
  subjectAndDate, populationAnalysis.
```

</details>

### epochMatrixSettings

```matlab
[S, ID, name] = epochMatrixSettings(S0, opts)
```

The settings of epochMatrix: defaults, overlay, checks, and the cache identity.

Source: [analysis/epochMatrixSettings.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/epochMatrixSettings.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `S0` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `data` |  | *(none: absent unless given)* |  |
| `ref` |  | *(none: absent unless given)* |  |
| `window` |  | *(none: absent unless given)* |  |
| `selection` |  | *(none: absent unless given)* |  |
| `units` |  | *(none: absent unless given)* |  |
| `signal` |  | *(none: absent unless given)* |  |
| `measure` |  | *(none: absent unless given)* |  |
| `binSec` |  | *(none: absent unless given)* |  |
| `baseline` |  | *(none: absent unless given)* |  |
| `auroc` |  | *(none: absent unless given)* |  |
| `normalize` |  | *(none: absent unless given)* |  |
| `keepEpochs` |  | *(none: absent unless given)* |  |
| `Kind` | `(1,1) string` | `""` |  |
| `SaveAs` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  S = epochMatrixSettings() gives the default settings; S =
  epochMatrixSettings(S0, Name=Value) overlays the struct S0 (or [], the
  defaults; or the path of a settings file, below) on the defaults, then
  the options, and checks the result. A struct option (ref, window,
  selection, units, signal, auroc) is merged field by field over the
  value it replaces, so units=struct('shanks', 1:2) keeps the other unit
  fields; any other option replaces its field. [S, ID] = ... also gives
  the cache identity (below), and [S, ID, NAME] = ... the DatasetRuns
  name epochMatrix keeps the parts under: "epochMatrix/" + data, with
  "/epochs" added when keepEpochs is on (such parts hold the epochs, so
  they are kept apart from those without). ID and NAME are those of one
  kind of data: with several kinds in data, ask for each with Kind=.

  [S, ID, NAME] = epochMatrixSettings(S0, Kind=K) gives the settings of
  kind K of S0's data alone (data = K; units.source = K for spikes), its
  ID and NAME: what epochMatrix computes for K. Among other kinds, AUX
  (no probe) takes all its columns: signal.channels and signal.shanks
  are the probe's pick then, so K = "AUX" clears them; and
  signal.magnitude is AUX's, so a probe signal K clears it when AUX is
  in data. A signal K keeps only its own signal.downsample rate (the
  others become []).

  Fields of S, in this order
    data       what is computed, one kind or several (a string row, each
               kind once, in the order given; epochMatrix computes one
               at a time: Kind=): "units" (default; the sorted units of
               the sorting folder) | "detected" (the Spikes step's
               threshold detections, one train per channel) | "LFP" |
               "MUA" | "SPIKE" | "AUX" (a derived signal). The fields
               of every kind in data are checked
    ref        eventRef: the event each epoch is aligned to
    window     epochWindow; its mode must be "fixed" (default [-1 1] s)
    selection  trialSelection: the trials kept and their groups
  Spikes (data "units" or "detected")
    units      UnitSelection (selectUnits): its source is set from data;
               classes defaults to empty, meaning every class (not
               UnitSelection's ["su" "mua"])
    measure    "rate" (default; spikes/s) | "count" (spikes per bin per
               epoch) | "auroc" (each auROC window against the baseline)
    binSec     the bin width, s (default 0.01); at least one whole bin,
               edged at the event, must fit in [pre post] (spikePSTH)
    baseline   [b0 b1] s from the event: the auROC's baseline (default
               [-0.5 0]; b0 < b1 with measure "auroc")
    auroc      the Auroc section (aurocCurves' settings), with cutoff
               "none" by default
  Signals (data "LFP", "MUA", "SPIKE" or "AUX")
    signal     struct:
                 channels   recording channels kept, 1-based (the probe
                            map's chanMap + 1, as units.channels; AUX:
                            its 1-based columns) ([] = all)
                 shanks     probe shanks kept ([] = all; selectChannels'
                            meta.shank, the probe map's kcoords; not used
                            for AUX)
                 baseline   [b0 b1] s: each epoch's mean over it is
                            subtracted, per channel ([] = none)
                 detrend    remove each epoch's linear trend (false)
                 rectify    the absolute value before the average (false)
                 magnitude  the channels' vector magnitude, one row
                            (AUX's accelerometer; false)
                 statistic  "mean" (default) | "median" over the epochs
                 downsample struct, one field per signal (LFP, MUA,
                            SPIKE, AUX): the rate, Hz, that signal is
                            brought to before anything else is done
                            with it ([] = the rate on file, the
                            default for each). Anti-aliased
                            (resampleSignal: flat and free of aliases
                            up to 0.38 x the new rate, so pick a rate
                            at least 2.6 x the highest frequency
                            studied); a rate at or above the one on
                            file leaves the signal as it is. Fields
                            left out are []: struct('LFP', 250)
  Every kind
    normalize  struct, applied to the assembled matrix (epochMatrixNormalize),
               each row's trace in each group against its own values:
                 method    "none" (default) | "subtract" (x - b) |
                           "ratio" (x / b) | "percent" (100 (x - b) / |b|)
                           | "zscore" ((x - b) / SD) | "minmax" ((x -
                           min) / (max - min), 0 to 1 over the window).
                           b and SD are the mean and SD of the trace's
                           values at the times of R.t in baseline (the
                           bins of the mean trace, not the epochs). Not
                           applied to measure "auroc"
                 baseline  [b0 b1] s from the event (default [-0.5 0]);
                           must overlap the window for a method that
                           uses it
                 scope     "row" (default): one baseline (or range) per
                           row, from all its groups, so the groups keep
                           their differences | "group": each group its own
    keepEpochs false (default); true: the result keeps each epoch, before
               any average (epochMatrix's R.epochs): spikes, every spike's
               time from the event and its epoch; signals, every epoch's
               trace [row x time x epoch], single. Signal epochs are large
               (they go into the result file's kept parts)
  Fields that do not apply to data are kept in S, unchecked beyond their
  form, and left out of ID, so a change to an LFP option keeps the
  cached spike results. normalize is left out of ID too: it is applied
  after the parts are assembled, so a change to it computes nothing again.

  ID is the cache identity of the results S gives: a struct holding data,
  ref, window, selection, the fields that apply to data (spikes: units,
  measure, binSec, baseline, auroc; signals: signal, with downsample
  only the rate of data, and only when it is set, so a new MUA rate
  keeps the cached LFP parts and no rate keeps the identity the code
  had before downsample existed), keepEpochs (only
  when true, so the identity without it is unchanged) and version,
  epochMatrixSettings' version of the part builders (see below).
  DatasetRuns.idText(ID) is its text, which is the same after a JSON
  round trip and for row or column vectors.

  Settings files are JSON: {"schema": "epoch-matrix-settings",
  "version": 1, "settings": {...}}, with non-finite numbers written as
  the strings "Inf", "-Inf" and "NaN". Other top-level fields (DatasetBrowser
  writes "definitions" beside "settings") are left alone.

  Options
    data, ref, window, selection, units, signal, measure, binSec,
    baseline, auroc, normalize, keepEpochs   the fields above
    Kind       one kind of data: S, ID and NAME of that kind alone (above)
    SaveAs     a .json file: write the checked settings returned there

  Errors: epochMatrixSettings:UnknownField (a field S has no place for, at
  the top or inside units, signal, signal.downsample, auroc or normalize; ref, window and
  selection raise theirs as this too), epochMatrixSettings:BadValue (any
  value that does not fit, a Kind not in data, or a file that is not a
  settings file), epochMatrixSettings:SeveralData (ID or NAME asked for
  with several kinds in data and no Kind).

  The version constant (PartVersion below) goes into ID. Bump it whenever
  what a part builder of epochMatrix computes changes (spikePart,
  signalPart, or what they call with which options), so cached results
  of the old code are computed again.

  See also epochMatrix, DatasetRuns, eventRef, epochWindow, trialSelection,
  selectUnits, spikePSTH, evokedPotential.
```

</details>

### epochMatrixLabels

```matlab
L = epochMatrixLabels(R)
```

Axis labels, legend text and a description of an epochMatrix result, in words.

Source: [analysis/epochMatrixLabels.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/epochMatrixLabels.m)

<details><summary>Help text</summary>

```text
  L = epochMatrixLabels(R) describes the result R of epochMatrix (or of
  DatasetBrowser, B.Result) from its settings, group labels and value
  unit, so a script need not spell them out. epochMatrix stores it as
  R.labels; DatasetBrowser refreshes it on a result it restores.

  Fields of L (strings; groups is a column)
    value        the axis or color-bar label of R.data: "Firing rate
                 (spikes/s)", "Spike count (spikes/bin)", "auROC vs.
                 baseline"; signals "LFP, mean over epochs (uV)", with
                 "Rectified " or " magnitude" when those options are on
    measure      the quantity without its unit, for titles: "Firing
                 rate", "Spike count", "auROC", "LFP mean", ...
    time         the label of R.t: "Time from Stim onset (s)", from the
                 event the epochs are aligned to (eventRef.alignStep)
    aligned      that event alone: "Stim onset"
    event       the whole event reference (eventRefLabel): "Stim onset
                 then Platform offset"
    group        the groupBy parameters, "Depth" or "Depth, Level" (""
                 without groupBy)
    groups       a label per group of R.groupLabels, in its order:
                 "Depth 3" for one parameter, the label itself ("Depth =
                 3, Level = 2") for several, "All trials" without groupBy
    rows         what a row of R.data is, plural: "units", "detected
                 channels", "LFP channels", "AUX magnitudes"
    trials       the trials kept: "Hit trials", "Hit or Miss trials
                 where Depth > 0", "all trials"
    window       the epoch window: "-1 to 1 s"
    bins         "10 ms bins" (spikes; "" for signals)
    baseline     the auROC's baseline or the signal's subtracted one:
                 "baseline -1 to -0.5 s" ("" without one)
    normalization  R.normalization's method in words (epochMatrixNormalize):
                 "z-scored against the baseline -0.5 to 0 s", "scaled 0
                 to 1 over the window", with ", per group" for scope
                 "group" ("" without one). value then names it too:
                 "Firing rate (z-score vs. baseline)", "Firing rate -
                 baseline (spikes/s)"
    description  one line of the above, for a subtitle or a caption:
                 "Firing rate of units in 10 ms bins, -1 to 1 s from Stim
                 onset; Hit trials by Depth (descending)"

  Example
    R = B.Result;
    imagesc(R.t, 1:height(R.rows), R.data(:, :, 1));
    xlabel(R.labels.time); title(R.labels.groups(1)); subtitle(R.labels.description)
    cb = colorbar; cb.Label.String = R.labels.value;

  See also epochMatrix, epochMatrixSettings, eventRefLabel, DatasetBrowser.
```

</details>

### epochMatrixNormalize

```matlab
R = epochMatrixNormalize(R, N)
```

Normalize an epochMatrix result: each row's trace against its baseline, or to 0 to 1.

Source: [analysis/epochMatrixNormalize.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/epochMatrixNormalize.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `R` |  | *(required)* |  |
| `N` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  R = epochMatrixNormalize(R) applies R.settings.normalize to R (an
  epochMatrix result, or DatasetBrowser's B.Result); epochMatrix does this
  when it assembles R. R = epochMatrixNormalize(R, N) applies N instead: a
  struct of normalize fields, merged over R.settings.normalize and
  checked by epochMatrixSettings (e.g. struct('method', "zscore")). A
  result normalized before is normalized again from its raw values
  (R.raw), so the methods do not stack; method "none" gives the raw
  values back.

  Methods (normalize.method), per row of R.data and, with scope "group",
  per group (scope "row", the default: one value per row from all its
  groups, so the groups keep their differences). b is the mean and SD
  the standard deviation of the trace's values at the times of R.t inside
  normalize.baseline (missing values ignored):
    "none"      the values as computed
    "subtract"  x - b                        (R.data's unit)
    "ratio"     x / b                        ("x baseline")
    "percent"   100 (x - b) / |b|            ("%")
    "zscore"    (x - b) / SD                 ("z")
    "minmax"    (x - min) / (max - min)      ("0-1"; over the whole window)
  The SD is over the baseline's bins (spikes) or samples (signals) of the
  group's mean trace, not over the epochs, so it shrinks with more epochs
  and grows with narrower bins. (spikePSTH's BaselineMode "zscore", which
  the analysis app's PSTH panels use, takes the same mean and SD of the
  group's trial-averaged baseline bins, so scope "group" gives the same z.)
  Where b is 0 (ratio, percent), SD is 0 (zscore) or the trace is flat
  (minmax), or no baseline value is finite, the row's values are NaN in
  that group (with scope "row": in every group); R.normalization.undefined
  marks them. A result of measure "auroc" is not normalized (method
  "none" is used; R.settings.normalize keeps what was asked).

  Fields of R it sets
    R.data           the normalized values (the raw ones with "none")
    R.raw            the values before normalization ([] with "none")
    R.valueUnits     the unit of R.data: the raw unit for "none" and
                     "subtract", "x baseline", "%", "z" or "0-1"
    R.settings       with normalize = N (checked)
    R.normalization  struct: method (the one applied), baseline ([b0 b1],
                     [] for "none" and "minmax"), scope, rawUnits, center
                     and scale (R.data = (R.raw - center) ./ scale;
                     [nRows x 1] for scope "row", [nRows x 1 x nGroups]
                     for "group"; [] for "none"), undefined (logical
                     [nRows x nGroups]: a row with values in the group
                     whose normalization is undefined, so NaN), nBaseline
                     (the times of R.t inside the baseline)
    R.labels         made again (epochMatrixLabels)

  Errors: epochMatrixNormalize:NoBaseline (no time of R.t lies inside
  the baseline), epochMatrixNormalize:BadResult (R is not an epochMatrix
  result), and epochMatrixSettings'.

  Example
    Rz = epochMatrixNormalize(B.Result, struct('method', "zscore", 'baseline', [-1 0]));
    imagesc(Rz.t, 1:height(Rz.rows), Rz.data(:, :, 1));
    cb = colorbar; cb.Label.String = Rz.labels.value;

  See also epochMatrix, epochMatrixSettings, epochMatrixLabels, DatasetBrowser.
```

</details>

### epochMatrixRaster

```matlab
X = epochMatrixRaster(R, row, opts)
```

One row's epochs of an epochMatrix result, trial by trial: its raster, or its signal per epoch.

Source: [analysis/epochMatrixRaster.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/epochMatrixRaster.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `R` |  | *(required)* |  |
| `row` | `(1,1) double` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Order` | `(1,1) string` | `"group"` | `mustBeMember(opts.Order, ["group" "time"])` |

<details><summary>Help text</summary>

```text
  X = epochMatrixRaster(R, ROW) takes row ROW of R.data (an index into
  R.rows) of an epochMatrix result made with settings.keepEpochs (the
  dataset browser's "Keep single trials"), and gives that row's epochs one
  by one from R.epochs, in the order a raster draws them: by group (in
  R.groupLabels' order), each group's epochs in time order. Nothing is
  computed again and nothing is normalized: the spike times and the
  signal traces are the ones R.epochs holds.

  X = epochMatrixRaster(R, ROW, Order=ORDER)
    Order  "group" (default): by group, then by time; "time": every
           epoch in time order, whatever its group

  Fields of X
    row, label     ROW and its R.rows.label
    key, name      its dataset (R.epochs(k).key and name)
    variables      the dataset's variables, a struct of values
                   (X.variables.probeDepth = 1200; R.datasets' var_ columns)
    rowKind        "unit" or "channel" (R.rowKind)
    order          the Order used
    t              R.t (column, s from the event)
    window         [pre post] s (R.settings.window)
    groupLabels    R.groupLabels; groupNames: a label per group, as text
                   (R.labels.groups when R has its labels)
    E              the dataset's epochs (R.epochs(k).E: epochTable's
                   columns plus resultGroup, the epoch's group in
                   R.groupLabels) in X's order, plus epochRow: its row
                   of R.epochs(k).E. Row j of E is trial j of the raster
    nPerGroup      the epochs in each group of R.groupLabels (column)
    times, trial   spikes: each spike's time from the event (s) and its
                   row of X.E (both columns); [] for signals
    counts         spikes: the spike count of each epoch in each bin of
                   R.t, [nEpochs x nTime], binned as spikePSTH bins them
                   (whole binSec bins with an edge at the event; a spike
                   on an edge in the bin that starts there). For measure
                   "count" the mean of a group's rows is its trace in
                   R.data before normalization. [] for measure "auroc"
                   (R.t is no bin center then) and for signals
    data           signals: [nEpochs x nTime], row j the trace of epoch
                   X.E(j) at R.t (each epoch after Detrend, Baseline,
                   Magnitude and Rectify: what is averaged; the mean of a
                   group's rows is R.data for statistic "mean" without
                   normalization); [] for spikes
    units          the unit of data ("uV", "V", ...); "s" for spikes

  Errors: epochMatrixRaster:BadResult (R is no epochMatrix result),
  epochMatrixRaster:NoEpochs (R keeps no epochs: compute with
  keepEpochs=true), epochMatrixRaster:BadRow (ROW is no row of R).

  Example: a unit's raster, group by group
    R = B.Result;                       % computed with "Keep single trials"
    X = epochMatrixRaster(R, 12);
    plot([X.times X.times].', [X.trial - 0.4 X.trial + 0.4].', 'k');
    set(gca, 'YDir', 'reverse'); xlabel(R.labels.time); ylabel("Epoch");

  See also epochMatrix, epochMatrixSettings, TrialRaster, DatasetBrowser.
```

</details>

### sessionData

```matlab
D = sessionData(src, S, opts)
```

One dataset on its own clock, not cut into epochs: its spike trains or signal, every trial and digital line.

Source: [analysis/sessionData.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/sessionData.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `S` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `TrialsOnly` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  D = sessionData(SRC, S) takes the dataset SRC (loadAnalysisSource) and
  epochMatrixSettings' S (a struct, a settings file or [] for the
  defaults) and loads what epochMatrix would align, without aligning
  anything: the spike trains of the units S picks (S.data "units" or
  "detected", S.units; selectUnits with S.ref and S.selection, so the
  units are those Compute uses) or the signal S.data with the channels
  S.signal picks (selectChannels), whole. Every trial and every digital
  line come along, with the trials S.selection keeps marked. Nothing is
  computed. DatasetBrowser.loadSessions calls it for each ticked dataset.

  With several kinds in S.data (["units" "LFP"]), D is a struct column,
  one per kind in S.data's order, each as above (the settings of that
  kind: epochMatrixSettings(S, Kind=K), so AUX among other kinds has all
  its columns); the trials, lines and the rest are the same in each. A
  kind the dataset lacks (no sorting, no such signal, no channel left) is
  left out; when it lacks every kind, the first kind's error is raised.

  D = sessionData(SRC, S, TrialsOnly=true) reads neither spikes nor
  signal: D (one) has data "trials", spikes, units, signal and channels
  are empty, and the rest (trials, events, lines, ...) is as above.

  Two clocks. Spike times and signal samples are on the continuous
  clock: sample k at (k-1)/fs. Digital events (events, lines, the
  trials' TrialOnset, TrialEvents, ...) are on the digital clock: t =
  row/fs. The same recording sample is 1/fs apart on the two;
  eventsContinuous holds the events moved to the continuous clock, and
  toContinuous(t) moves any digital-clock time (a trial column) there,
  bit for bit as epochTable does: (round(t*fs) - 1)/fs.

  D fields
    key, name, folder, subject, startTime, tags
    variables         the dataset's variables as a struct of values
                      (D.variables.probeDepth = 1200; src.variables)
    variableInfo      table of them with label and units (src.variableInfo)
    fs, durationSec   the recording's rate and length (NaN when unknown)
    data              the kind: "units" | "detected" | "LFP" | "MUA" |
                      "SPIKE" | "AUX"; "trials" with TrialsOnly
    spikes            {nUnits x 1} spike times, s, continuous clock
                      (spike data; {} for a signal)
    units             table, one row per spike train (selectUnits' META;
                      table() for a signal)
    signal            [nSamples x nChannels] single, uV (AUX: V), row k
                      at (k-1)/signalFs ([] for spike data). Whole: a MUA
                      at 2 kHz x 64 channels x 1 h is ~1.8 GB. With a
                      rate in S.signal.downsample.(data) below the one
                      on file, it is brought to that rate first
                      (resampleSignal: anti-aliased, flat to 0.38 x
                      the new rate, t = 0 kept on row 1)
    signalFs          its rate, Hz (NaN for spike data)
    signalFsFile      the signal's rate on file, Hz: signalFs unless
                      downsampled (NaN for spike data)
    channels          table, one row per column of signal
                      (selectChannels' META; table() for spike data)
    events            struct: line -> [k x 2] [t_on t_off] s, digital
                      clock (src.events: polarity applied, derived events
                      included)
    eventsContinuous  the same on the continuous clock
    toContinuous      function: T -> T on the continuous clock
    lines             table: Line, Count, MeanDurationSec, First, Last,
                      Inverted, Derived (src.lines)
    trials            every paired trial (src.trials; table() without)
    kept              [nTrials x 1] logical: the trials S.selection keeps
    group             [nTrials x 1] each trial's row of groups (0 = not kept)
    groups            selectTrials' groups table: index, label, color, n,
                      the groupBy parameters
    hasTrials, trialLine, respField, paramNames, pairing, derivedEvents,
    invertedLines     as in SRC
    artifacts         [k x 2] s, continuous clock: the periods the
                      Signals step erased
    probe, labels     the probe map and the amplifier channel labels

  Errors: those of selectUnits, selectChannels and selectTrials, plus
  epochMatrix:NoChannels (no channel left by S.signal).

  See also DatasetBrowser, epochMatrix, loadAnalysisSource, selectUnits,
  selectChannels, selectTrials, epochTable.
```

</details>

### epochMatrixFieldTrip

```matlab
data = epochMatrixFieldTrip(R, opts)
```

FieldTrip structures of a result's epochs: raw for a signal, spike for spikes.

Source: [analysis/epochMatrixFieldTrip.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/epochMatrixFieldTrip.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `R` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Class` | `(1,1) string` | `"double"` | `mustBeMember(opts.Class, ["double","single"])` |
| `Fs` | `double` | `[]` |  |

<details><summary>Help text</summary>

```text
  DATA = epochMatrixFieldTrip(R) turns the epochs of an epochMatrix result
  (computed with keepEpochs=true) into FieldTrip structures, a cell
  column, one per dataset of R.keys: DATA{k} is R.epochs(k)'s.

  A signal (data "LFP", "MUA", "SPIKE" or "AUX") gives raw structures
  (ft_datatype_raw), built by FieldTripExport.epochs:
    trial{j}    [nChan x nTime], epoch j after Detrend, Baseline, Magnitude
                and Rectify (what R.data averages; never normalized)
    time{j}     R.t, s from the event
    sampleinfo  each epoch's samples on the dataset's continuous signal
    elec        the channels' probe positions, um (when every one is known)

  Spikes (data "units" or "detected") give spike structures
  (ft_datatype_spike), built by FieldTripExport.spikeTrials, as
  ft_spike_maketrials leaves them:
    time{u}     unit u's spike times, s from the event, inside the
                window's whole bins (the span the PSTH counts)
    trial{u}    each spike's epoch (a row of trialinfo)
    trialtime   that span, [pre post] s, for every epoch
    timestamp{u} the spikes' 0-based samples at the recording rate,
                with Fs= (one rate, or one per dataset); without it,
                microseconds from each epoch's event

  Both carry
    trialinfo   [resultGroup trial]: the epoch's group in R.groupLabels
                (the same across datasets) and its trial in the session
    cfg         dataset, name, variables (the dataset's variables, a struct
                of values: R.datasets' var_ columns), description, event,
                window, groupLabels, groups (R.labels.groups),
                trialinfoColumns and epochs (the epochs' table,
                R.epochs(k).E)
  Class="single" keeps a signal's data single.

  Errors: epochMatrixFieldTrip:NoEpochs, epochMatrixFieldTrip:BadFs.

  See also FieldTripExport, sessionDataFieldTrip, epochMatrix.
```

</details>

### sessionDataFieldTrip

```matlab
data = sessionDataFieldTrip(D, opts)
```

FieldTrip structures of whole sessions: raw for a signal, spike for spikes.

Source: [analysis/sessionDataFieldTrip.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/sessionDataFieldTrip.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `D` | `struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Window` | `double` | `[]` |  |
| `Align` | `(1,1) string` | `"TrialOnset"` |  |
| `Class` | `(1,1) string` | `"double"` | `mustBeMember(opts.Class, ["double","single"])` |

<details><summary>Help text</summary>

```text
  DATA = sessionDataFieldTrip(D) turns sessionData structs (DatasetBrowser's
  B.Sessions after Load whole sessions) into FieldTrip structures, a cell
  column, one per element of D.

  A signal (data LFP, MUA, SPIKE or AUX) gives a raw structure
  (ft_datatype_raw), built by FieldTripExport.continuous:
    trial{1}    [nChan x nSamples], the whole signal, sample k at (k-1)/fs
    elec        the channels' probe positions, um (when every one is known)
    hdr         TimeStampPerSample = the recording rate / the signal's, so
                the spike structures' timestamps line up
    cfg.event   every digital line's pulses (derived events included) at
                the signal's rate (FieldTripExport.event), for
                ft_definetrial
    cfg.artfctdef.preprocessing.artifact   the periods the Signals step
                erased, [begsample endsample], for ft_rejectartifact

  Spikes (data units or detected) give a spike structure
  (ft_datatype_spike), built by FieldTripExport.spikeTimes:
    timestamp{u} unit u's spikes, 0-based samples at the recording rate
                (hdr.Fs = D.fs), label = D.units.label
    cfg.event   the pulses at the recording rate (sample = timestamp + 1)
    cfg.artifact the erased periods, [tStart tEnd] s

  Both carry cfg.dataset, cfg.name, cfg.groups (the session's groups
  table) and cfg.variables (the dataset's variables, a struct of values:
  cfg.variables.probeDepth = 1200). Window=[pre post] (s) adds cfg.trl, the trials the Trials tab
  keeps around Align (a column of D.trials on the digital clock,
  "TrialOnset" by default), as [beg end offset group trial]: group is the
  trial's row of cfg.groups, trial its row of D.trials; trials that run off
  the recording are left out. For a signal, beg and end are samples, for
  ft_redefinetrial; for spikes, timestamps, for ft_spike_maketrials with
  cfg.timestampspersecond = hdr.Fs.
  Class="single" keeps a signal's data single.

  Errors: sessionDataFieldTrip:NoData, sessionDataFieldTrip:NoTrials.

  See also FieldTripExport, epochMatrixFieldTrip, sessionData.
```

</details>

### epochMatrixMTRF

```matlab
M = epochMatrixMTRF(R, opts)
```

mTRF-Toolbox stimulus / response pairs of a result's epochs.

Source: [analysis/epochMatrixMTRF.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/epochMatrixMTRF.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `R` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Fs` | `double` | `[]` |  |
| `Stimulus` |  | `"onset"` |  |
| `Values` |  | `[]` |  |
| `ImpulseHeight` | `double` | `[]` |  |
| `SpikeUnits` | `(1,1) string` | `"rate"` | `mustBeMember(opts.SpikeUnits, ["rate" "count"])` |

<details><summary>Help text</summary>

```text
  M = epochMatrixMTRF(R) turns the epochs of an epochMatrix result
  computed with keepEpochs=true ("Keep single trials") into the inputs
  the mTRF-Toolbox fits, a cell column, one mTRFExport.package per
  dataset of R.keys (DATA{k} is R.epochs(k)'s): each epoch is a trial.
    resp   a signal's epochs (data LFP, MUA, SPIKE or AUX: what R.data
           averages, after Detrend, Baseline, Magnitude and Rectify, never
           normalized) resampled to Fs ([] = the result's own rate, the
           default); spike epochs (data units or detected) binned at Fs
           (128 Hz by default) as rates, spikes/s (SpikeUnits="count"
           for counts per bin). M{k}.t is the epochs' sample times, s
           from the event (M{k}.fs the rate reached)
    stim   one of
      "onset" (default): an impulse on the sample nearest the epoch's
        event (t = 0), ImpulseHeight tall (fs by default: unit area, the
        discrete delta, so the forward model's weights, which the
        toolbox scales by fs, are in the response's units per event;
        1 for a plain 0/1 feature), scaled by Values= (a function of the
        epochs table E returning one value per epoch, e.g. @(E)
        E.groupIndex, or an [nEpochs x 1] vector per dataset in a cell).
        A forward model fit on this with (almost) no regularization is
        the mean evoked response, lag by lag: the check that the
        pipeline and the toolbox agree
      a function handle f(E(j, :), t) returning [nTime x nFeatures] for
        epoch j (E its row of the epochs table, t the sample times):
        the stimulus of each trial from its number, group or your own
        files
  trialinfo is [resultGroup trial] (the epoch's group in R.groupLabels
  and its trial in the session) as a table; start each epoch's first
  sample on the dataset's continuous clock; cfg holds dataset, name,
  variables (the dataset's variables, a struct of values: R.datasets'
  var_ columns), data, description, event, window, groupLabels, groups
  and the epochs table.

  Each epoch of a signal is resampled with the others in one call and
  mirrored past its ends (mTRFExport.resample), so its first and last
  samples are not pulled toward zero. Epochs whose windows overlap (events
  closer than the window is long) share samples, which inflates a
  leave-one-epoch-out cross-validation: a warning (mTRFExport:Overlap)
  says so, and mTRFExport.folds(M{k}, K) regroups the epochs into blocks
  with overlapping epochs together (splitTrials).

  Errors: epochMatrixMTRF:NoEpochs, epochMatrixMTRF:BadStimulus, plus
  mTRFExport's.

  See also mTRFExport, sessionDataMTRF, splitTrials, epochMatrix, epochMatrixFieldTrip.
```

</details>

### sessionDataMTRF

```matlab
M = sessionDataMTRF(D, opts)
```

mTRF-Toolbox stimulus / response pairs of whole sessions.

Source: [analysis/sessionDataMTRF.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/sessionDataMTRF.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `D` | `struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Stimulus` |  | `[]` |  |
| `Fs` | `(1,1) double` | `128` | `mustBePositive` |
| `Kind` | `string` | `"onset"` |  |
| `ImpulseHeight` | `double` | `[]` |  |
| `StimulusChannels` | `(1,:) double` | `[]` |  |
| `Envelope` | `(1,1) logical` | `true` |  |
| `EnvelopeMethod` | `(1,1) string` | `"rms"` | `mustBeMember(opts.EnvelopeMethod, ["rms" "hilbert"])` |
| `Compression` | `(1,1) double` | `log10(2)` | `mustBeNonnegative` |
| `Mode` | `(1,1) string` | `"segments"` | `mustBeMember(opts.Mode, ["segments" "trials"])` |
| `Window` | `double` | `[]` |  |
| `Align` | `(1,1) string` | `"TrialOnset"` |  |
| `MinSeconds` | `(1,1) double` | `2` | `mustBeNonnegative` |
| `MaxSeconds` | `(1,1) double` | `60` | `mustBePositive` |
| `SpikeUnits` | `(1,1) string` | `"rate"` | `mustBeMember(opts.SpikeUnits, ["rate" "count"])` |

<details><summary>Help text</summary>

```text
  M = sessionDataMTRF(D, Stimulus=...) turns sessionData structs
  (DatasetBrowser's B.Sessions after Load whole sessions) into the
  inputs the mTRF-Toolbox fits (mTRFtrain, mTRFcrossval, mTRFpredict), a
  cell column, one mTRFExport.package per element of D:
    resp   the dataset's signal (Data LFP, MUA, SPIKE or AUX: the
           channels the browser kept) resampled to Fs (128 Hz by
           default; the rate reached is M{k}.fs), or its spike trains
           (Data units or detected) binned at Fs as rates, spikes/s
           (SpikeUnits="count" for counts per bin)
    stim   the stimulus features at the same rate, from Stimulus:
      a string array of line names and trial columns, one feature each:
        a digital line ("Stim", a derived event): its pulses as
          mTRFExport.pulses makes them, Kind= "onset" (an impulse on each
          onset's sample, the default), "offset" or "boxcar"
        a numeric column of D.trials ("Depth", "Level"): an impulse of
          that value on each trial's Align sample (every trial, kept or
          not: the stimulus happened; a missing value counts as 0)
      An impulse is ImpulseHeight tall: fs by default (unit area, the
        discrete delta), so a forward model's weights, which the toolbox
        scales by fs, are the response per pulse (per unit of the trial
        column) in the signal's units; ImpulseHeight=1 for the toolbox's
        plain 0/1 features. A boxcar is 1.
      a struct array of sessionData of a signal (B.Sessions loaded with
        Data AUX in another browser, or sessionData(src, S) with
        S.data = "AUX"), matched to D by key: its channels
        (StimulusChannels=, columns of its signal; all by default) as
        the stimulus, each column's amplitude envelope (Envelope=true,
        the default; mTRFExport.envelope with EnvelopeMethod= and
        Compression=) or the signal itself resampled
      a function handle f(D(k)) returning a struct with x ([n x nFeat]
        at fs, row j at (j-1)/fs on the dataset's continuous clock),
        fs and labels (optional): a feature of your own (a sound's
        spectrogram, a stimulus file's envelope, ...), resampled to Fs
    the trials (the toolbox's folds), from Mode:
      "segments" (default): the artifact-free stretches of the session,
        split into pieces no longer than MaxSeconds (60 s by default)
        and no shorter than MinSeconds (2 s): continuous data for
        cross-validation (mTRFExport.segments)
      "trials": the kept trials cut in Window ([pre post] s) around
        Align (a column of D.trials on the digital clock, "TrialOnset"
        by default, or a digital line: every pulse of it), trials off
        the signal or touching an erased period left out
        (mTRFExport.trials)
  Each package carries the channel labels and probe positions
  (respLabels, pos), the feature names (stimLabels), each trial's start
  on the continuous clock (start), trialinfo (segments: first and last
  sample at fs; trials: the trial's row of D.trials and its group, or
  the pulse's index) and cfg (dataset, name, variables (the dataset's
  variables, a struct of values), data, mode, window, align,
  stimulus, the options).

  A stimulus shorter than the response is padded with zeros (silence
  after it), a longer one trimmed to the response (resampling two rates
  can differ by a sample at the end).

  Errors: sessionDataMTRF:NoData, sessionDataMTRF:NoStimulus,
  sessionDataMTRF:BadStimulus, sessionDataMTRF:NoTrials, plus
  mTRFExport's.

  See also mTRFExport, epochMatrixMTRF, sessionData, sessionDataFieldTrip.
```

</details>

### sessionDataNeuroGLM

```matlab
[expt, info] = sessionDataNeuroGLM(D, opts)
```

A neuroGLM experiment struct of one whole-session dataset's spike trains.

Source: [analysis/sessionDataNeuroGLM.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/sessionDataNeuroGLM.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `D` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Window` | `(1,2) double` | `[-0.5 Inf]` |  |
| `Align` | `(1,1) string` | `"TrialOnset"` |  |
| `Trials` | `(1,1) string` | `"kept"` | `mustBeMember(opts.Trials, ["kept" "all"])` |
| `BinMs` | `(1,1) double` | `1` | `mustBePositive` |
| `Lines` | `string` | `string.empty` |  |
| `Units` | `double` | `[]` |  |
| `Signal` |  | `[]` |  |
| `DropArtifacts` | `(1,1) logical` | `true` |  |
| `MinArtifactSec` | `(1,1) double` | `0` | `mustBeNonnegative` |
| `Responses` | `string` | `["Hit" "Miss" "CR" "FA" "Abort"]` |  |
| `ResponseLine` | `(1,1) string` | `""` |  |
| `ResponseEdge` | `(1,1) string` | `"onset"` | `mustBeMember(opts.ResponseEdge, ["onset" "offset"])` |
| `ResponseAfter` | `(1,1) string` | `"Trial"` |  |

<details><summary>Help text</summary>

```text
  [EXPT, INFO] = sessionDataNeuroGLM(D) turns a sessionData struct holding
  spike trains (DatasetBrowser's B.Sessions after Load whole sessions with
  Data units or detected) into neuroGLM's experiment struct
  (NeuroGLMExport.experiment), one trial per kept trial of D.trials:
    spike trains   every element of D.spikes, labeled "sp_<unit label>"
    timing         every digital line's pulses, "<line>_on" and
                   "<line>_off" (D.eventsContinuous: the pulses are on the
                   spikes' clock)
                   with ResponseLine=, "response_time": the first
                   ResponseLine ResponseEdge after each ResponseAfter
                   onset, from the digital lines alone
    periods        every digital line's pulses whole, "<line>_box": the
                   [m x 2] [start stop] ms, from the trial's start, of
                   the periods the line is on inside the trial, cut at
                   its edges (NeuroGLMExport.designSpec's Boxcars: a
                   kernel on the line's boxcar, not on its edges)
    values        trialIndex (the row of D.trials), group (the trial's
                   row of D.groups), the response code (D.respField),
                   every trial parameter (D.paramNames) and, with a
                   response code, "response": the trial's response word
    continuous     with Signal=, that signal's channels as one variable
                   named after its data ("LFP", ...), dim nChannels
  Labels are made valid and unique field names; INFO maps them back.

  Options
    Window      [pre post] s around Align: each trial spans
                [onset + pre, onset + post). post = Inf (the default,
                with pre = -0.5) ends a trial where the next trial of
                D.trials begins (its onset + pre), the last at the end of
                the recording, so trials tile the session without
                overlap. Trials running off the recording are dropped
    Align       the column of D.trials the trials start from ("TrialOnset")
    Trials      "kept" (D.kept, the browser's selection; default) | "all"
    BinMs       neuroGLM's bin, ms (1)
    Lines       the digital lines included (all)
    Units       indices into D.spikes (all)
    Signal      a sessionData struct of the same dataset holding a signal
                (B.Settings with data="LFP" through sessionData, or a
                second Load whole sessions), its channels as a continuous
                variable ([])
    DropArtifacts   drop the trials whose span touches an erased period
                (D.artifacts; true). The browser's trial selection
                (Artifacts: Exclude epochs) is selection.excludeArtifacts
    MinArtifactSec  only erased periods at least this long count for
                DropArtifacts (0: every one; the selection's
                minArtifactSec, "at least (s)")
    Responses   the response words (respCodeBits) a trial's "response" can
                be, the first that matches wins; "" on a trial with none
                (["Hit" "Miss" "CR" "FA" "Abort"])
    ResponseLine     the digital line whose edge is the response, e.g.
                "Platform" ("": no response_time)
    ResponseEdge     that line's "onset" (default) or "offset"
    ResponseAfter    the digital line whose onsets the search starts
                from, e.g. "RespWindow" ("Trial", the default: each
                trial's onset). The search stops at the next trial's
                onset: a trial without the edge before then has no
                response_time. No trial column is read

  INFO fields: trialIndex (the row of D.trials of each expt.trial), spans
  ([start stop] s on the continuous clock), units (D.units' rows kept,
  plus variable), lines (table: line, on, off, box: the variable names), values
  (table: column, variable), signal (the continuous variable's name, ""),
  response, responseTime (those variables' names, ""), nDroppedEdge,
  nDroppedArtifact, nDroppedSignal (trials the signal does not cover, or
  shorter than one bin). expt.param holds key, name, variables (D.variables, the
  dataset's variables as a struct of values), fs, binMs, window, align,
  trialLine, groups (D.groups) and the same tables and names.

  Errors: sessionDataNeuroGLM:NoSpikes, :NoTrials, :NoColumn, :NoLine,
  :SignalMismatch, :BadResponse, those of resolveEvents and
  NeuroGLMExport's.

  See also NeuroGLMExport, sessionData, DatasetBrowser.
```

</details>

### splitTrials

```matlab
S = splitTrials(T, K, opts)
```

Assign trials to cross-validation folds (or a train/test split) in blocks of consecutive trials.

Source: [analysis/splitTrials.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/splitTrials.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `T` | `double` | *(required)* |  |
| `K` | `double` | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Blocked` | `(1,1) logical` | `true` |  |
| `Seed` | `(1,1) double` | `0` |  |
| `TestFraction` | `double` | `[]` |  |
| `Tolerance` | `(1,1) double` | `1e-9` | `mustBeNonnegative` |

<details><summary>Help text</summary>

```text
  S = splitTrials(T, K) splits the trials into K folds that hold out
  neighboring trials together. Trials next to each other in time share
  slow drift, spike history and (for windows that overlap) the very same
  samples, so folds of randomly picked trials are tested on data they
  were trained on and the prediction is inflated. Here:
    - trials whose windows overlap (each chained to the next that
      starts before it ends) form one group, and a group is never split
      between folds
    - the groups, in time order, are cut into K blocks of consecutive
      trials holding about the same number of trials each
  T is [nTrials x 2] [tStart tStop) windows, one row per trial, in any
  one unit (s on the continuous clock; sample rows as [first last+1]); or
  an integer nTrials (no windows: trials in order, none overlapping). Rows
  may be in any order: the blocks follow the windows' starts. K is an
  integer >= 2, or Inf for as many folds as there are groups (leave one
  trial, or one group of overlapping trials, out). A K above the number of
  groups is cut down to it with a warning.

  S = splitTrials(T, TestFraction=0.2) is a train/test split instead: two
  folds, the test fold (2) holding the last groups worth about
  TestFraction of the trials (a block at the end of the session, not trials
  picked from all over it).

  Options
    Blocked        true (default): blocks of consecutive trials, as above.
                   false: whole groups dealt out at random to the folds
                   (the usual shuffled cross-validation, still without
                   splitting a group); Seed makes it repeatable
    Seed           the seed of that shuffle (0); a private random stream:
                   MATLAB's global one is left alone
    TestFraction   see above (K must then be left out)
    Tolerance      windows closer than this overlap by nothing (1e-9: a
                   stop that equals the next start by one rounding)

  S has
    fold      [nTrials x 1] the fold of each trial (1 .. nFolds), in the
              order of T
    nFolds    the folds made (K, or fewer when groups were too few or too big)
    group     [nTrials x 1] the overlap group of each trial (numbered in
              time order; a trial that overlaps none is its own group)
    nGroups, nMerged   the groups, and the trials sharing a group with another
    train, test   [nTrials x nFolds] logical; column f holds fold f out
    blocked   as given

  Errors: splitTrials:BadWindows (NaN, or a stop before its start),
  splitTrials:NoFolds (neither K nor TestFraction), splitTrials:BadFolds,
  splitTrials:OneGroup (fewer than two groups: nothing to hold out).

  See also mTRFExport.folds, NeuroGLMExport, selectTrials.
```

</details>

### laminarColumns

```matlab
C = laminarColumns(channels, opts)
```

The laminar columns of a channel table: each shank's sites ordered top to bottom, with depths.

Source: [analysis/laminarColumns.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/laminarColumns.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `channels` | `table` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Columns` | `(1,1) string` | `"auto"` | `mustBeMember(opts.Columns, ["auto" "separate" "merged" "2d"])` |
| `Shanks` | `double` | `[]` |  |
| `MinChannels` | `(1,1) double` | `3` | `mustBeInteger, mustBePositive` |
| `Tolerance` | `(1,1) double` | `1` | `mustBePositive` |

<details><summary>Help text</summary>

```text
  C = laminarColumns(CHANNELS) groups the rows of CHANNELS (a table with
  x, y and shank in um, as selectChannels' META, R.rows of a signal
  result or a session's D.channels) into the columns a current source
  density is estimated along: a struct array, one per column, with
    shank      the shank
    x_um       the column's x position(s) on the shank, um
    rows       the channels' rows of CHANNELS, from the top of the shank
               (largest y) down
    depth_mm   [n x 1] each channel's distance below the column's top
               channel, mm, ascending (0 for the top one): the positions
               the CSD toolboxes take
    y_um       [n x 1] their y, um
    h_mm       the spacing, mm (the median of the steps)
    uniform    true when every step is within 1% of h_mm
    label, channel   [n x 1] from CHANNELS (label, channel; when present)
    dim        1 (positions are depths) or 2 (Columns="2d": x and depth)
    pos_mm     [n x dim] the positions for a 2-D estimate: x from the
               column's leftmost channel and depth, mm (dim 2), else
               depth_mm
  Channels without a position (NaN x or y) are left out, and columns of
  fewer than MinChannels (default 3) channels are dropped. The columns
  come in shank order, then by x.

  Columns decides how a shank with several x positions is treated:
    "auto" (default)  one column per shank when no two of its channels
                      share a depth (a staggered design: the x offset is
                      ignored and the depths interleave into one
                      profile), else one column per x
    "separate"        one column per x on each shank
    "merged"          one column per shank, whatever the x
    "2d"              one column per shank, dim 2: pos_mm is [x depth]
  Shanks limits the shanks ([] = all). Tolerance (um, default 1) decides
  when two channels share a depth or an x.

  See also epochMatrixCSD, sessionDataCSD, icsdEstimate, kcsdEstimate.
```

</details>

### epochMatrixCSD

```matlab
P = epochMatrixCSD(R, opts)
```

Laminar potentials of a signal result's epochs, by dataset and shank column, for a CSD estimate.

Source: [analysis/epochMatrixCSD.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/epochMatrixCSD.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `R` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Columns` | `(1,1) string` | `"auto"` |  |
| `Shanks` | `double` | `[]` |  |
| `MinChannels` | `(1,1) double` | `3` |  |
| `Tolerance` | `(1,1) double` | `1` |  |

<details><summary>Help text</summary>

```text
  P = epochMatrixCSD(R) takes an epochMatrix result of a signal (data
  "LFP", the usual; "MUA", "SPIKE" or "AUX" work the same) computed with
  keepEpochs=true ("Keep single trials") and arranges its epochs along
  the probe: a struct array, one element per laminar column of each
  dataset of R.keys (laminarColumns of R.rows: a shank, or one x column of
  a shank), in dataset then column order, with
    key, name       the dataset
    shank, x_um, depth_mm, h_mm, uniform, dim, pos_mm, label, channel
                    the column (laminarColumns): depth_mm is each
                    channel's distance below the column's top channel, mm,
                    ascending; pos_mm the positions a 2-D estimate takes
    rows            the channels' rows of R.rows (top down)
    t               R.t, s from the event (a column)
    fs              the epochs' rate, Hz
    pots            [nChan x nTime x nGroups] double, V: the evoked
                    potential of each group in R.groupLabels, the group's
                    epochs averaged as R.data is (R.settings.signal.statistic:
                    mean or median), channels top down. NaN where the
                    dataset has no epochs in a group. These are R.data's
                    rows before normalization, in V
    epochs          [nChan x nTime x nEpochs] single, V: every epoch
                    (R.epochs(k).data for the column's rows), for a
                    single-trial estimate; E its epochs table, group each
                    epoch's group (E.resultGroup)
    groupLabels     R.groupLabels; nEpochs [nGroups x 1] the epochs per group
    units           "V"
    cfg             dataset, name, variables (the dataset's variables, a
                    struct of values; R.datasets' var_ columns), data,
                    description, event, window, groupLabels, groups
                    (R.labels.groups), scale (what divided the result's
                    values to give V)
  The potentials are what R.data averages: each epoch after Detrend,
  Baseline, Magnitude and Rectify, never normalized, scaled from the
  result's unit (uV, mV or V in R.rows.units, else R.valueUnits) to V.
  Columns=, Shanks=, MinChannels= and Tolerance= go to laminarColumns.

  The CSD of P(i) is then, with the toolboxes on the path,
    [csd, z] = icsdEstimate(P(i).pots, P(i).depth_mm, Method="spline");
    [csd, G] = kcsdEstimate(P(i).pos_mm, P(i).pots);
  both in uA/mm^3 with z (G.x) in mm below the top channel.

  Errors: epochMatrixCSD:NoEpochs, epochMatrixCSD:NotSignal (a spike
  result), epochMatrixCSD:NoPositions (R.rows has no x, y),
  epochMatrixCSD:NoColumn (no column of MinChannels placed channels),
  epochMatrixCSD:Units (a unit that is not uV, mV or V).

  See also laminarColumns, sessionDataCSD, icsdEstimate, kcsdEstimate,
  epochMatrix, epochMatrixFieldTrip.
```

</details>

### sessionDataCSD

```matlab
P = sessionDataCSD(D, opts)
```

Laminar potentials of whole sessions, by dataset and shank column, for a CSD estimate.

Source: [analysis/sessionDataCSD.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/sessionDataCSD.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `D` | `struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Window` | `double` | `[]` |  |
| `Align` | `(1,1) string` | `"TrialOnset"` |  |
| `Statistic` | `(1,1) string` | `"mean"` | `mustBeMember(opts.Statistic, ["mean" "median"])` |
| `Columns` | `(1,1) string` | `"auto"` |  |
| `Shanks` | `double` | `[]` |  |
| `MinChannels` | `(1,1) double` | `3` |  |
| `Tolerance` | `(1,1) double` | `1` |  |

<details><summary>Help text</summary>

```text
  P = sessionDataCSD(D) takes sessionData structs of a signal
  (DatasetBrowser's B.Sessions after Load whole sessions with data LFP,
  MUA, SPIKE or AUX) and arranges each session's signal along the probe:
  a struct array, one element per laminar column of each session
  (laminarColumns of D.channels), in session then column order, with
    key, name       the dataset
    shank, x_um, depth_mm, h_mm, uniform, dim, pos_mm, label, channel
                    the column (laminarColumns): depth_mm is each
                    channel's distance below the column's top channel, mm
    rows            the channels' columns of D.signal (top down)
    fs              the signal's rate, Hz
    signal          [nChan x nSamples] single, V: the whole signal of the
                    column's channels, sample k at (k-1)/fs on the
                    continuous clock
    artifacts       [k x 2] s, the periods the Signals step erased
    events          the session's events on the continuous clock
                    (D.eventsContinuous: line -> [t_on t_off])
    units           "V"
    cfg             dataset, name, data, groups (the session's groups
                    table), variables (the dataset's variables, a struct
                    of values), scale (what multiplied the signal to give V)
  and, with Window=[pre post] (s), the kept trials cut around Align (a
  column of D.trials on the digital clock, "TrialOnset" by default) as
  epochMatrixCSD gives a result's epochs:
    t               s from the event (a column)
    epochs          [nChan x nTime x nTrials] single, V: each kept trial
                    whose window lies on the signal and touches no
                    artifact (mTRFExport.trials)
    trial, group    [nTrials x 1] each epoch's row of D.trials and its
                    row of cfg.groups
    pots            [nChan x nTime x nGroups] double, V: the trials of
                    each group averaged (Statistic "mean", default, or
                    "median"); NaN for a group without trials
    groupLabels     cfg.groups.label; nEpochs [nGroups x 1]
  Columns=, Shanks=, MinChannels= and Tolerance= go to laminarColumns.

  A kCSD of a stretch of the whole signal, e.g. the first 2 s:
    p = P(1); i = 1:round(2 * p.fs);
    [csd, G] = kcsdEstimate(p.pos_mm, p.signal(:, i));

  Errors: sessionDataCSD:NoSignal (spike data or "Trials Only"),
  sessionDataCSD:NoPositions, sessionDataCSD:NoColumn,
  sessionDataCSD:NoTrials (Window given, no trials with an Align column),
  sessionDataCSD:Units.

  See also laminarColumns, epochMatrixCSD, icsdEstimate, kcsdEstimate,
  sessionData, sessionDataFieldTrip.
```

</details>

### icsdEstimate

```matlab
[csd, z, info] = icsdEstimate(pots, depthMm, opts)
```

Inverse current source density of laminar potentials with the iCSD toolbox.

Source: [analysis/icsdEstimate.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/icsdEstimate.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `pots` |  | *(required)* | `mustBeNumeric` |
| `depthMm` | `(:,1) double` | *(required)* | `mustBeFinite` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Method` | `(1,1) string` | `"spline"` | `mustBeMember(opts.Method, ["spline" "delta" "step" "standard"])` |
| `Cond` | `(1,1) double` | `0.3` | `mustBePositive` |
| `CondTop` | `double` | `[]` |  |
| `Diam` | `(1,1) double` | `0.5e-3` | `mustBePositive` |
| `GaussSigma` | `(1,1) double` | `0.1e-3` | `mustBeNonnegative` |
| `NumOut` | `(1,1) double` | `50` | `mustBeInteger, mustBePositive` |
| `B0` | `(1,1) double` | `0.54` |  |
| `B1` | `(1,1) double` | `0.23` |  |
| `Vaknin` | `(1,1) logical` | `true` |  |
| `Surface` | `double` | `[]` |  |

<details><summary>Help text</summary>

```text
  [CSD, Z] = icsdEstimate(POTS, DEPTH) estimates the CSD along a linear
  array from POTS, [nChan x nTime] potentials in V (or [nChan x nTime x
  nGroups]: every page at once, the methods are linear), the channels at
  DEPTH (mm below the top channel, ascending; epochMatrixCSD's depth_mm),
  with one of the iCSD toolbox's methods (Pettersen, Devor, Ulbert, Dale
  & Einevoll 2006, J Neurosci Methods 154:116, the CSDplotter methods as
  https://github.com/dstolz/iCSD packages them; add its folder, with
  methods/, to the path):
    Method "spline" (default)  cubic-spline iCSD (iCSD_spline): the CSD
                     continuous between the channels, Gaussian-smoothed,
                     on NumOut points (50)
           "delta"   delta-source iCSD (iCSD_delta): a sheet source at
                     each channel; 3-point smoothing with B0, B1; equal
                     spacing required
           "step"    step iCSD (iCSD_step): a constant source between
                     channels, Gaussian-smoothed, on a fine grid; equal
                     spacing required
           "standard" the second spatial difference (iCSD_standard, with
                     Vaknin's duplicated end channels), 3-point smoothed;
                     equal spacing required (the difference assumes it)
  CSD is [nZ x nTime (x nGroups)] in uA/mm^3 (the toolbox's A/m^3 / 1000),
  positive = source, Z the nZ depths, mm below the top channel (the
  channels' own for delta and standard; the inner channels for standard
  with Vaknin false).

  Options (SI, as the toolbox): Cond 0.3 S/m (the tissue), CondTop (the
  medium above the surface; Cond by default: one layer), Diam 0.5e-3 m
  (the active column, delta / step / spline), GaussSigma 0.1e-3 m (the
  smoothing of spline and step; 0 for none), NumOut 50 (spline's points),
  B0 0.54 and B1 0.23 (delta's and standard's 3-point filter; B1 = 0 for
  none), Vaknin true (standard). Surface is the depth of the top channel
  below the surface, mm (default: one channel spacing); it matters only
  when CondTop differs from Cond (the mirror sources), and Z stays
  relative to the top channel. The spline's imaginary top node sits at
  the surface, so Surface must be > 0 for "spline".

  INFO: method, the options used, h_mm (the spacing), uniform (all steps
  within 1%; "step" and "delta" refuse otherwise, "standard" uses the
  mean), and units.

  Errors: icsdEstimate:NoToolbox (iCSD_<method> not on the path),
  icsdEstimate:Size (rows of POTS and DEPTH differ), icsdEstimate:Depths
  (not ascending), icsdEstimate:NotUniform (Method "step", "delta" or
  "standard" on unequal spacing), icsdEstimate:Surface (Method "spline" with Surface
  <= 0).

  See also epochMatrixCSD, sessionDataCSD, kcsdEstimate, laminarColumns.
```

</details>

### kcsdEstimate

```matlab
[csd, G, info] = kcsdEstimate(posMm, pots, opts)
```

Kernel current source density of laminar (or planar) potentials with kCSD-python.

Source: [analysis/kcsdEstimate.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/kcsdEstimate.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `posMm` |  | *(required)* | `mustBeA(posMm, ["double" "cell"])` |
| `pots` |  | *(required)* | `mustBeA(pots, ["numeric" "cell"])` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `PerProfile` | `struct` | `struct([])` |  |
| `Sigma` | `(1,1) double` | `0.3` | `mustBePositive` |
| `H` | `double` | `[]` |  |
| `NSources` | `double` | `[]` |  |
| `RInit` | `double` | `[]` |  |
| `Gdx` | `double` | `[]` |  |
| `Gdy` | `double` | `[]` |  |
| `ExtX` | `double` | `[]` |  |
| `ExtY` | `double` | `[]` |  |
| `XMin` | `double` | `[]` |  |
| `XMax` | `double` | `[]` |  |
| `YMin` | `double` | `[]` |  |
| `YMax` | `double` | `[]` |  |
| `Lambda` | `double` | `[]` |  |
| `SrcType` | `(1,1) string` | `"gauss"` | `mustBeMember(opts.SrcType, ["gauss" "step" "gauss_lim"])` |
| `Lambdas` | `double` | `[]` |  |
| `Rs` | `double` | `[]` |  |
| `CrossValidate` | `(1,1) logical` | `false` |  |
| `LCurve` | `(1,1) logical` | `false` |  |
| `Python` | `(1,1) string` | `""` |  |
| `Source` | `(1,1) string` | `""` |  |
| `Verbose` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  [CSD, G] = kcsdEstimate(POS, POTS) estimates the CSD from POTS, [nChan x
  nTime] potentials in V (or [nChan x nTime x nGroups]: every page at
  once), recorded at POS, [nChan x 1] depths in mm (KCSD1D: a laminar
  column, epochMatrixCSD's depth_mm) or [nChan x 2] (x, depth) positions
  in mm (KCSD2D: a shank's whole layout, pos_mm with Columns="2d"), with
  kCSD-python (Potworowski, Jakuczun, Łęski & Wójcik 2012, Neural Comput
  24:541; https://github.com/Neuroinflab/kCSD-python). The estimator runs
  in a Python with kcsd (kcsd_estimate.py beside this file, through
  system; nothing needs MATLAB's pyenv): the arrays go out and come back
  in .npz files (writeNPZ, readNPZ).

  Several profiles in one Python run: POS and POTS as cell arrays of the
  same size ({POS1, POS2, ...}, {POTS1, POTS2, ...}) give CSD, G and INFO as
  cell arrays, profile for profile. Python starts and imports kcsd once
  instead of once per profile (a shank each, in the browser scripts). The
  options apply to all of them; PerProfile=P, a struct array with one
  element per profile whose fields are option names (Rs, RInit, Gdx, ...),
  sets them for one profile (a basis width per channel spacing, say).

  CSD is the estimate on kCSD's grid in uA/mm^3 (kCSD's own unit for mm,
  mV and S/m), positive = source: [nX x nTime (x nGroups)] for depths,
  [nX x nY x nTime (x nGroups)] for positions. G has the grid: x (mm, a
  column; depth below the top channel for a laminar column) and, in 2-D,
  y. INFO has lambd and R (as used, after a cross-validation), nSources,
  potEst [nChan x nTime (x nGroups)] V (the potentials the estimate
  reproduces at the channels), cv (lambdas, Rs, errors [nRs x nLambdas],
  when cross-validated), params (the keyword arguments passed), python,
  seconds (the profile's own time in kCSD, Python's start left out).

  Options (kCSD's keyword arguments, in its units: mm, S/m)
    Sigma        tissue conductivity, S/m (0.3)
    H            thickness of the slice / column the sources fill, mm
                 (kCSD's 1)
    NSources     basis sources requested (kCSD's default, 1000)
    RInit        basis width R, mm (kCSD's 0.23); cross-validate Rs to
                 pick one for the channel spacing
    Gdx, Gdy     grid steps, mm (kCSD's 1% of the span)
    ExtX, ExtY   how far the estimate extends past the channels, mm (0)
    XMin, XMax, YMin, YMax   the grid's bounds, mm (the channels' span)
    Lambda       ridge (0): overridden by a cross-validation
    SrcType      "gauss" (default) | "step" | "gauss_lim"
    Lambdas, Rs  cross-validate over them (leave-one-electrode-out,
                 k.cross_validate) and use the best: either alone takes
                 kCSD's default for the other (lambdas 1e-2 .. 1e-25 and
                 0; R = RInit)
    CrossValidate  true: cross-validate with kCSD's defaults when no
                 Lambdas or Rs are given (false)
    LCurve       true: pick lambda and R by kCSD's L-curve instead
                 (k.L_curve, over Lambdas / Rs or its defaults)
    Python       the python.exe to run ("" = KCSD_PYTHON, then MATLAB's
                 pyenv Executable, a miniconda3 base install, then python
                 on the PATH: the first that imports numpy, scipy and
                 kcsd; remembered for the session)
    Source       a folder to import kcsd from (a kCSD-python checkout)
                 when it is not installed in that Python
    Verbose      true: print kCSD's output (false)

  Errors: kcsdEstimate:Size, kcsdEstimate:Dim (POS has more than two
  columns), kcsdEstimate:NoPython (no Python imports kcsd),
  kcsdEstimate:Python (the estimator failed; its output is in the
  message).

  See also epochMatrixCSD, sessionDataCSD, icsdEstimate, laminarColumns,
  writeNPZ, readNPZ.
```

</details>

### figureObservations

```matlab
[T, why] = figureObservations(src, spec, opts)
```

The observations a dataset offers for a figure: its units, its channels, or itself.

Source: [analysis/figureObservations.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureObservations.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `spec` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Observation` |  | `[]` | a struct: only the rows matching it (see above) |
| `Favorites` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  T = figureObservations(SRC, SPEC) lists what the figure SPEC
  (EphysAnalysisConfig.figureFor: observe.kind added) can be drawn
  for on the dataset SRC (loadAnalysisSource), one row each: the preview's
  observation picker, and what Generate repeats the figure over. By
  SPEC.observe.kind (of observe.data):
    "unit"     the sorted units ("units") or detection channels
               ("detected") observe.units keeps: selectUnits(src,
               observe.units, Ref=spec.ref, Selection=spec.selection)
               (only their table is used; the spike trains stay in the
               outputs' cache)
    "channel"  the columns observe.channels names ([] = all) of the
               observe.data extract (LFP, MUA, SPIKE, AUX):
               selectChannels' table
    "dataset"  one row, the dataset itself
  Units and channels are in probe order (probeOrder with spec.style:
  SortShank, SortDepth), so stepping through them walks the probe.

  T columns
    kind      "unit" | "channel" | "dataset"
    label     the picker's text: "<unit>  <class>  ch <N>  <y> µm" for a
              unit (the unit's short label, its class unless the label
              starts with it, its recording channel, its probe y), "<SIG>
              ch <N>  <y> µm" for a channel (an AUX channel: "AUX
              <label>"), the dataset's name for the dataset
    unitId    the unit's id (selectUnits' unitId: the sorter's id, the
              channel of a detection); NaN for a channel or the dataset
    channel   the 1-based recording channel (NaN: none, e.g. AUX, or the
              dataset)
    column    the extract's column (a channel observation; NaN otherwise)
    shank     the probe shank (NaN for the dataset)
    depth     the probe y, µm (NaN when unknown)
    meta      {1 x 1} cell: the unit's selectUnits row, the channel's
              selectChannels row, or a one-row table of the dataset's
              name
    group     the trial group drawn (a row of epochTable's groups over
              the figure's alignment): NaN = every group
    groupLabel  that group's label ("" = every group)
    starred   the observation is starred (DatasetFavorites of SRC: a
              sorted unit on the sort in use, a detection channel or a
              channel as its recording channel, the dataset by its own
              star); figureCaption counts them
  With SPEC.observe.starred only the starred rows are kept ("Starred
  only"): no star, no observation.
  With SPEC.observe.perGroup and a selection that groups trials
  (selection.groupBy), each observation is listed once per trial group
  with epochs (epochTable over SPEC.ref / window / selection, with the
  baseline hull of the panels on it, as figureCompute reads them), the
  observation's rows together in group order, its label ending in
  " · <group label>"; figureCompute then keeps only that group's epochs.
  A dataset that lacks the observed source (no sorted units, no
  detections, no such extract) or keeps no unit gives an empty T with
  these columns. EphysAnalysisRunner.computeFigure takes a row
  (Observation=T(k,:)).

  [T, WHY] = figureObservations(SRC, SPEC, Observation=OBS) keeps only
  the rows that match one observation picked on another figure (the
  app's Test report): OBS is a struct with kind ("unit" | "channel" |
  "dataset"), data (that figure's observe.data), unitId, channel and
  label. A unit figure on the same data keeps the unit of that id;
  otherwise the match is by recording channel (a unit's channel figures,
  a channel's units, a detection's sorted units and back). A figure of
  the dataset keeps its one row whatever was picked: the dataset is the
  picked observation's too. With the dataset picked, a unit or channel
  figure keeps nothing. Every trial group of a match is kept. Starred
  only does not apply: the observation picked is drawn, starred or not.
  When nothing is kept, WHY says why (else "").

  Options
    Observation  a struct: only the rows matching it (above); default []
    Favorites    the DatasetFavorites of SRC (the app's, in memory);
                 default [] reads them from SRC's output folder (no file,
                 or a source without outputs: no star)

  See also EphysAnalysisRunner.computeFigure, figureSkipReason, probeOrder,
  selectUnits, selectChannels, DatasetFavorites.
```

</details>

### figureSkipReason

```matlab
[reason, layerReasons] = figureSkipReason(src, spec)
```

Why a figure, or one of its panels or layers, cannot be computed for a dataset ("" = it can).

Source: [analysis/figureSkipReason.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureSkipReason.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `spec` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  [REASON, LAYERREASONS] = figureSkipReason(SRC, SPEC) checks what the
  figure SPEC (EphysAnalysisConfig.figureFor) needs against what
  loadAnalysisSource found in SRC.

  REASON is the figure's own: "disabled"; what it observes is missing
  ("no sorted units", "no detected spikes" for a unit observation, "no
  <SIGNAL> extract" for a channel observation); a probe figure's
  (probe.enabled): "a probe figure observes units or channels, not the
  dataset" and "no probe map" (SRC.probe empty: no site to lay a tile
  at); and, when any panel with
  an enabled layer is aligned to events, what the figure's alignment
  needs: "no paired trials" (trial scope, "Trial", a selection that
  filters or groups trials, an event or stop shifted by a trial
  parameter), "no line X" (the aligned or stop line, or a line of their
  sequences) and "no trial parameter X" (groupBy, offsetParam). With a
  figure-level reason LAYERREASONS is empty.

  LAYERREASONS is a 1 x n struct array with fields panel (the panel's id),
  layer (the layer's index in the panel; 0 = the panel itself) and
  reason ("" = it can be computed): one entry per panel, then one per
  enabled layer of it. A panel's own reasons: an unknown type; its own
  ref / window / selection (as the figure's above); a raster (or a heat
  map of trials, or an event trace's sub-rows) sorted by a
  trial parameter the trials lack, or by an event (rasterSort "event")
  that names none or whose line is missing; a probe map without a probe
  map ("no probe map"); a tuning panel without paired trials, without a
  parameter to tune over (options.param "" with no groupBy parameter and
  no numeric trial parameter), or whose param or seriesParam the trials
  lack ("no trial parameter X"); a spectrum, spectrogram or coherence
  panel without the Chronux toolbox on the path ("Chronux is not on the
  path"); a trial panel (trialDist, trialHist, trialScatter) without
  paired trials ("no paired trials") or whose selection's groupBy, or
  categoryParam / seriesParam (categories / series "param"), the trials
  lack ("no trial parameter X"). A spectrum or coherence panel on timeBase "range" is not
  aligned to events: it needs none of the alignment's lines, trials or
  parameters. A layer's: "no sorted units", "no detected
  spikes", "no <SIGNAL> extract"; events: "no line X" (or of its
  sequence), "no paired trials" (trial scope or "Trial"), "no trial
  parameter X" (offsetParam); trials: what its measure (and a scatter's
  x measure) needs, for the A event (from) and, for a delay or a count,
  the B event (to): "no paired trials" (trial scope or "Trial"), "no
  line X", "no trial parameter X" (offsetParam), and a param measure's
  column ("no trial parameter X"); a following layer: "AUX has no recording channel: bind
  it to fixed channels" (an AUX layer following a unit, or a channel of
  another signal), "no unit or channel observed" (a dataset figure); a
  source the panel type does not draw, or events drawn as a train on a
  continuous panel. A figure that passes may still fail for one
  observation or when it runs (EphysAnalysisRunner.computeFigure keeps
  such a layer with its reason).

  The line checks are the private hasLine and missingStepLine. The
  reasons are short and exact (the runner's plan, the tests and the
  generated scripts compare them); figureSkipRemedy words each of them,
  and what to do about it, for the apps.

  See also figureSkipRemedy, figureObservations, EphysAnalysisRunner.computeFigure.
```

</details>

### figureSkipRemedy

```matlab
text = figureSkipRemedy(reason)
```

A skip reason in plain words with what to do about it ("" when it has no remedy to give).

Source: [analysis/figureSkipRemedy.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureSkipRemedy.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `reason` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  TEXT = figureSkipRemedy(REASON) takes a reason of figureSkipReason or
  figureSessionSkipReason, or the plan's "cannot read the dataset: ...",
  and returns one sentence: what the dataset lacks and the step that
  supplies it, the way the apps show it to someone who does not read
  code:
    "no LFP extract"         "No LFP signal: switch on LFP in the pipeline's Signals tab and run it."
    "no paired trials"       "No paired trials: approve the pairing on the pipeline's Trials tab."
    "no sorted units"        "No sorted units: run the pipeline's Sorting step on this dataset, or observe another kind of data."
    "no line Stim"           "No line Stim in this dataset: pick a line it has (Alignment tab), or check its lines on the Data tab."
  A reason it does not know (and "") gives "". The reasons themselves stay
  as figureSkipReason words them: the runner's plan, the tests and the
  generated scripts compare them.

  The Export tab's plan has the sentence in its "What to do" column, and
  the Figures tab's preview says it when the dataset cannot draw the
  figure.

  See also figureSkipReason, figureSessionSkipReason, EphysAnalysisRunner.plan.
```

</details>

### figureEpochs

```matlab
[E, G] = figureEpochs(src, spec)
```

A figure's own epochs and trial groups, as figureCompute aligns them.

Source: [analysis/figureEpochs.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureEpochs.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `spec` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  [E, G] = figureEpochs(SRC, SPEC) for the figure SPEC
  (EphysAnalysisConfig.figureFor) on the dataset SRC (loadAnalysisSource)
  is epochTable(SRC, SPEC.ref, Window=SPEC.window,
  Selection=SPEC.selection, Baseline=, Columns=) with the inputs
  figureCompute gives it: the hull of the baseline windows of the panels
  on the figure's alignment (an epoch whose baseline leaves the
  recording is dropped) and their rasters' sort and tuning curves'
  parameters (copied onto E). So E holds the epochs the figure preview
  draws, every trial group of them: a per-group observation
  (observe.perGroup) keeps one group's rows (E.groupIndex). A panel with
  its own ref, window or selection has epochs of its own (figureCompute's
  F.panels(k).epochs), not these. A figure with no aligned panel gets
  the epochs of its ref, window and selection, with no baseline or
  column.

  Errors: EphysAnalysisRunner:FigureSkipped (figureSkipReason: what the
  dataset lacks for the figure), and epochTable's.

  See also figureCompute, epochTable, epochSpikes, epochEvents,
  EphysAnalysisScript.preview.
```

</details>

### figurePanelRegistry

```matlab
reg = figurePanelRegistry()
```

How each figure panel type is computed and drawn.

Source: [analysis/figurePanelRegistry.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figurePanelRegistry.m)

<details><summary>Help text</summary>

```text
  REG = figurePanelRegistry() is a struct with one field per panel type
  of EphysAnalysisConfig.panelTypes() (raster, psth, continuous, heatmap,
  waveforms, probemap, corrmap, rate, tuning, spectrum, spectrogram,
  coherence, itpc, eventTrace, trialDist, trialHist, trialScatter, strf,
  legend),
  each a struct with
    compute  @(src, panel, E, G, ctx) -> P, the panel's result: P.layers,
             one entry per layer of the panel (figurePanelLayers: name,
             source, binding, category, eventsAs, skip, R, meta). SRC is
             loadAnalysisSource's, PANEL one of figureFor's resolved
             panels, E / G the panel's epochs and groups (epochTable; []
             for a panel that is not aligned) and CTX what
             EphysAnalysisRunner.computeFigure passes: check (the
             checkpoint handle for Check=, or []), checkpoint, observation,
             observe, ref (the panel's), window, selection (the
             figure's), style, errorType / nBoot (figureErrorType) and
             skips (figureSkipReason's reason per layer)
    draw     @(ax, P, look) -> hk, the panel drawn into the axes AX:
             P is the panel's result (F.panels(k) of computeFigure),
             LOOK what renderFigure passes (style, colors: the trial
             groups' palette, W: the panel's [pre post], spec, panel: the
             spec's panel, panelId, epochs, groups, observation, isTime)
             and HK figDrawResult's struct: axes, legendHandles,
             legendLabels, legendGroup, yName, extraAxes (a coherence
             panel's phase axes under its magnitude)
  EphysAnalysisRunner.computeFigure and renderFigure dispatch through it
  (no switch on the type). The functions live in analysis/private:
  computeRasterPanel, computePsthPanel, computeContinuousPanel,
  computeHeatmapPanel, computeWaveformsPanel, computeProbeMapPanel,
  computeCorrMapPanel, computeRatePanel, computeTuningPanel,
  computeSpectrumPanel, computeSpectrogramPanel, computeCoherencePanel,
  computeItpcPanel, computeEventTracePanel, computeTrialDistPanel, computeTrialHistPanel,
  computeTrialScatterPanel, computeStrfPanel, computeLegendPanel,
  and drawRasterPanel, drawPsthPanel, drawContinuousPanel,
  drawHeatmapPanel, drawWaveformsPanel, drawProbeMapPanel,
  drawCorrMapPanel, drawRatePanel, drawTuningPanel, drawSpectrumPanel,
  drawSpectrogramPanel, drawCoherencePanel, drawItpcPanel, drawEventTracePanel,
  drawTrialDistPanel, drawTrialHistPanel, drawTrialScatterPanel,
  drawStrfPanel, drawLegendPanel. A legend panel computes and draws nothing: renderFigure
  puts the figure's legend on its hidden axes.

  See also EphysAnalysisRunner.computeFigure, renderFigure, EphysAnalysisConfig.panelTypes.
```

</details>

### figurePanelLayers

```matlab
layers = figurePanelLayers(panel, skips)
```

A figure panel's layer results before compute: one per layer of the spec, in order.

Source: [analysis/figurePanelLayers.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figurePanelLayers.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `panel` | `(1,1) struct` | *(required)* |  |
| `skips` | `(1,:) string` | `string.empty(1, 0)` |  |

<details><summary>Help text</summary>

```text
  LAYERS = figurePanelLayers(PANEL, SKIPS) is a 1 x numel(PANEL.layers)
  struct array, the shape of EphysAnalysisRunner.computeFigure's
  F.panels(k).layers: every panel compute (figurePanelRegistry) starts
  from it and fills R, meta and name, and computeFigure gives it as is to
  a panel it skips. Fields
    name      the layer's name ("" = automatic: the compute fills it in)
    source, binding, category   as in the spec (figureFor)
    eventsAs  "marks" | "train" for an events layer, else ""
    skip      "" or why the layer is not computed: "disabled" for an
              unticked layer, else SKIPS(j) (figureSkipReason's reason,
              "" = compute it)
    R         [] (the compute's result)
    meta      [] (the units' or channels' table)
  Layer j stays at index j whether or not it is computed, so a draw
  function finds its look in PANEL.layers(j).

  See also EphysAnalysisRunner.computeFigure, figurePanelRegistry.
```

</details>

### figureCompute

```matlab
[F, K] = figureCompute(src, spec, opts)
```

Compute one figure for one observation of one dataset: every panel's layers, no graphics.

Source: [analysis/figureCompute.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureCompute.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `spec` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Observation` |  | `[]` |  |
| `Check` |  | `[]` |  |
| `Reuse` |  | `[]` |  |
| `Latency` | `(1,1) logical` | `true` |  |
| `CacheOnly` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  F = figureCompute(SRC, SPEC, Observation=OBS, Check=CHK) with SRC from
  loadAnalysisSource (EphysAnalysisRunner.source), SPEC from
  Config.figureFor(id) and OBS one row of
  figureObservations(SRC, SPEC) (a table row or a struct with kind,
  unitId, channel, column; default: the first row) computes what
  renderFigure draws: each panel's layers for that one observation (the
  observed unit's spike train, the observed channel's column), the
  panels' fixed layers as they name them. The steps:
    [reason, layerReasons] = figureSkipReason(src, spec)   (a figure-level
        reason throws EphysAnalysisRunner:FigureSkipped; a panel's or a
        layer's is kept as its skip; Enabled is not checked: a disabled
        figure is still computed when asked)
    figure epochs, when any panel with an enabled layer is aligned:
        [E, G] = epochTable(src, spec.ref, Window=spec.window,
            Selection=spec.selection, Baseline=bFig, Columns=colsFig)
        bFig: the hull of the baseline windows of the panels on the
        figure's alignment, colsFig: their rasters' sort parameters and
        their tuning curves' parameters (figureTuningParam)
        An observation of one trial group (a figureObservations row of
        a perGroup figure: group, groupLabel) keeps that group's epochs
        only: E's rows of it, G that one row with n recounted. A group
        with no epoch here is no error: F.skip says so and the panels on
        the figure's selection are skipped with that reason
    a panel with its own ref or window: its own epochTable with the
        figure's selection; its groups are matched to G by label (each
        epoch's groupIndex then indexes G; a per-group observation
        keeps that group's epochs), or the panel is skipped
    a panel with a selection of its own (Panel.selection): its own
        epochTable and its own groups, not matched to G and not cut to
        a per-group observation's group
    a spectral panel on timeBase "range" takes no epochs (Ep = Gp = []):
        it reads segments of the recording
    each panel: figurePanelRegistry().(type).compute(src, panel, Ep, Gp,
        ctx), every layer resolved for OBS by figureLayerItems and
        computed as the panel type says (spikePSTH, epochEvents,
        evokedPotential, unitWaveforms, unitSummary + probeMapValues,
        unitCorrelation, firingRate, tuningCurve, and Chronux's
        chronuxSpectrum, chronuxSpikeSpectrum, chronuxSpecgram,
        chronuxSpikeSpecgram, chronuxCoherence, chronuxSpikeField,
        chronuxUnitCoherence); errors from data the dataset
        lacks for one layer or panel (no unit left, no event, no usable
        epoch) skip only it
    the latencies, when Latency (default true) and a panel reads them:
        figureLatencies(SPEC, panels) takes each epoch's first-spike
        latency (firstSpikeLatency) and each unit's response onset
        (responseOnset) by the figure's latency block, SPEC.latency,
        once per unit and alignment (the raster rows of a unit, as the
        panels on it hold them), and hands them to every panel layer on
        those rows (R.latency, R.onset); a heat map of trials sorted by
        latency is sorted by them there
  The error each panel draws as a band comes from figureErrorType
  (by panel type).

  F fields
    kind "figure", id, spec (SPEC), dataset (SRC.name), subject (SRC.subject;
    "" without), variables (SRC.variables, the dataset's variables as a
    struct of values; struct() without), observation (OBS
    as a struct: kind, label, unitId, channel, column, shank, depth,
    meta, group, groupLabel), epochs (E; [] when no panel is aligned), groups (G; []
    likewise), skip ("" or why a per-group observation has no epoch),
    created, and panels (one per SPEC.panels, in order):
      id, type, sharesTime   as in SPEC
      epochs   the panel's own epochs (a table), or [] = F.epochs (and []
               for a panel that is not aligned)
      groups   its groups: G (with n counting its own epochs when it has
               them), or its own with a selection of its own; [] for a
               panel that is not aligned
      ownSelection  true when its groups are its own selection's
               (renderFigure colors them apart, with a legend inside it)
      skip     "" or why the panel is not computed (every layer then
               carries the same reason)
      layers   one per SPEC.panels(k).layers, same order: name (the
               layer's, or automatic: the unit's label, "LFP ch 7", the
               event's label), source, binding, category, eventsAs, skip
               ("" = computed; "disabled"; a reason), R (the result; []
               when skipped) and meta (the units' or channels' table)
  A skipped layer stays with its reason and R = []; the panel's other
  layers are drawn. F.latency is figureLatencies' summary (the block and
  one entry per unit and alignment: its latencies and onsets, the panels
  that read them), [] with Latency false.

  It is pure: no runner, no graphics, nothing kept between calls, so a
  standalone script (EphysAnalysisScript.standalone) calls it as the
  runner does. What it may reuse is handed to it:
  [F, K] = figureCompute(..., Reuse=K0) also returns K, what this compute
  found or made (a struct row: kind "skip" | "epochs" | "panel", dataset
  (SRC.key | SRC.folder), key, value, bytes, from: the index of the entry
  of K0 it came from, 0 = made now), and takes from K0 (an earlier call's
  K, or many of them joined: EphysAnalysisRunner.computeFigure keeps
  them for the app's preview) every step whose inputs are the same:
    skip    figureSkipReason's reasons, keyed by the figure's data spec
    epochs  epochTable's E and G, keyed by its inputs (the figure's, or
            a panel's own)
    panel   a panel's computed layers, keyed by its data spec, its epochs
            and groups, the observation, Observe, its selection and the
            error its band takes (figureErrorType)
    latency, onset  a unit's latencies and onset (figureLatencies), keyed
            by its raster rows and the latency block's settings the rule
            reads: an edit of the block computes them again, and nothing
            else
  A data spec (figureDataSpec) leaves out what only the drawing reads
  (titles, places, labels, notes, overlays, the grid, the aesthetics, a
  layer's color and line style, the style but its error settings, the
  options figureDataSpec lists): an edit of those reuses every step, an
  edit of one panel's data computes that panel only. The skip reasons
  are keyed without the latency block. With no Reuse and
  one output nothing is keyed. CHK (default [] = none) is a checkpoint: called with no
  arguments between the steps, panels and layers, and passed as Check=
  into spikePSTH, evokedPotential and unitWaveforms, so whatever it
  throws stops the compute there (EphysAnalysisRunner.computeFigure
  passes its own checkpoint while PollFcn is set, the app's preview:
  after cancel() it throws EphysAnalysisRunner:Canceled). Latency=false
  leaves the latencies out (figureSessionCompute takes them once, on the
  rows merged across the sessions). CacheOnly=true (with Reuse) computes
  nothing: a step the cache lacks (the epochs, a panel's layers, a
  unit's latency or onset) throws figureCompute:CacheMiss, naming it
  (the skip reasons, cheap, are still taken); the app tries it first, so
  an edit that needs no compute shows at once. Errors:
  EphysAnalysisRunner:FigureSkipped, EphysAnalysisRunner:NoObservation
  (OBS omitted and the dataset offers none), and epochTable's for the
  figure's own epochs.

  See also EphysAnalysisRunner.computeFigure, figureLatencies,
  figureObservations, figureSkipReason, figurePanelRegistry,
  EphysAnalysisConfig.figureFor, renderFigure.
```

</details>

### figureDataSpec

```matlab
d = figureDataSpec(spec)
```

A figure spec without what only its drawing reads: what figureCompute's results depend on.

Source: [analysis/figureDataSpec.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureDataSpec.m)

<details><summary>Help text</summary>

```text
  D = figureDataSpec(SPEC) for a spec of EphysAnalysisConfig.figureFor
  is SPEC without
    the figure's   id, autoId, enabled, title, layout, aesthetics and
                   style (the error a band takes is each panel's:
                   figureErrorType)
    each panel's   title, box, xLabel, yLabel, xSide, ySide, xShow, yShow,
                   rect, note and overlays, and the options of LookOptions (the draw
                   functions' alone: the compute functions read none of
                   them; a trial panel keeps its testAlpha, xScale, yScale
                   and display: the stars are computed, a scatter fits in
                   the scale drawn, and a display change computes again,
                   cheaply); a PSTH's latencyBox
                   and onsetLine count only as
                   on or off (they keep its raster rows: their looks are
                   the drawing's), a raster's onsetLine not at all
    each layer's   color and lineStyle
  and with the probe block (probe) as its enabled alone: how the tiles of
  a probe figure are picked and laid out changes no tile's compute.
  The figure's latency block (latency) stays: the latencies are computed
  from it (figureLatencies, keyed by the settings each rule reads).
  figureCompute keys what it keeps with it (its Reuse): two specs with
  the same D compute the same results, so an edit of the looks alone
  computes nothing again. An option a compute function starts to read
  leaves LookOptions; one left in it that only the drawing reads costs a
  compute again, never a wrong figure.

  See also figureCompute, figureErrorType, EphysAnalysisRunner.computeFigure.
```

</details>

### figureChronuxSettings

```matlab
S = figureChronuxSettings(type, op, W, analysis)
```

The Chronux settings of a spectral figure panel, from its options, checked.

Source: [analysis/figureChronuxSettings.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureChronuxSettings.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `type` | `(1,1) string` | *(required)* |  |
| `op` | `(1,1) struct` | *(required)* |  |
| `W` | `double` | `[]` |  |
| `analysis` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  S = figureChronuxSettings(TYPE, OP, W, ANALYSIS) overlays the options OP
  of a panel of TYPE ("spectrum", "spectrogram", "coherence" or "itpc";
  panelTypes().DefaultOptions) on chronuxSettings() and checks them
  there: S.analysis = ANALYSIS (default: "spectrum", "specgram",
  "coherence" or "itpc" by TYPE; the compute passes "spikeSpectrum",
  "spikeSpecgram", "spikeField" or "unitCoherence" for spike layers),
  S.window = W ([pre post] s, the
  panel's window; [] keeps the default), and from OP: timeBase, range,
  segmentSec, taperMode, TW, K, W, p, pad, fpass, err, errP, detrend,
  spikeFs, movingwin, overTime, the baseline (OP.baseline.Mode and
  .Window as baseline / baselineWindow) and display.scale / showPhase.
  A spectrogram and a phase coherence (itpc) are always on the aligned
  time base. Errors are
  chronuxSettings' (chronuxSettings:BadValue, chronuxSettings:Baseline):
  validate reports their message as the panel's options error.

  See also chronuxSettings, EphysAnalysisConfig.panelTypes, computeSpectrumPanel.
```

</details>

### figureAurocCalls

```matlab
A = figureAurocCalls(F)
```

The auROC result of a computed figure, for its caption: how it was made and the calls.

Source: [analysis/figureAurocCalls.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureAurocCalls.m)

<details><summary>Help text</summary>

```text
  A = figureAurocCalls(F) takes F from figureCompute (one observation of
  a figure) and returns the first auROC result its panels hold (a PSTH or
  a heat map of spikes with the baseline Mode "auroc": a layer's
  R.auroc, spikePSTH's), as a struct with fields method, windows,
  baseline ([b0 b1] s), modulationWindow, cutoff, cutoffValue, settings
  (the Auroc settings), labels (the trial groups', a column), nIncrease
  and nDecrease (per group) and nUnits (the units tested), or [] when no
  panel holds one. The run collects one per observation and figureCaption
  (Auroc=) sums their calls.

  See also figureCaption, spikePSTH, aurocCall, EphysAnalysisRunner.runDataset.
```

</details>

### renderFigure

```matlab
[h, how] = renderFigure(F, spec, target, opts)
```

Draw one computed figure: its panels at their places on the page, with one legend and the figure's title.

Source: [analysis/renderFigure.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/renderFigure.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `F` | `(1,1) struct` | *(required)* |  |
| `spec` | `(1,1) struct` | *(required)* |  |
| `target` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Design` |  | `""` |  |
| `UserAesthetics` | `(1,1) logical` | `true` |  |
| `UserRules` |  | `[]` |  |
| `Editable` |  | `"auto"` |  |
| `OnRemember` |  | `[]` |  |
| `OnGoto` |  | `[]` |  |
| `OnAxisEdit` |  | `[]` |  |
| `OnSelect` |  | `[]` |  |
| `DataTips` |  | `"auto"` |  |
| `BatchYLim` |  | `[]` |  |
| `Reuse` | `(1,1) logical` | `false` |  |
| `InPlaceOnly` | `(1,1) logical` | `false` |  |
| `KeptOnly` | `(1,1) logical` | `false` |  |
| `LayoutOnly` | `(1,1) logical` | `false` |  |
| `PlaceMoved` | `(1,1) logical` | `false` |  |
| `RectsOnly` | `(1,1) logical` | `false` |  |
| `Scale` | `(1,1) double` | `1` | `mustBePositive, mustBeFinite` |

<details><summary>Help text</summary>

```text
  [H, HOW] = renderFigure(F, SPEC, TARGET, Name=Value) draws F, the result of
  EphysAnalysisRunner.computeFigure (one observation of a figure: a unit,
  a channel or the dataset), as SPEC says (Config.figureFor(id): the spec
  F was computed with, its aesthetics free to differ, as when the
  aesthetics editor redraws it). TARGET is an axes, uiaxes, figure,
  uifigure, panel, tab or grid layout: renderers never create figures.

  Layout   its own engine, not MATLAB's tiled layout: TARGET (emptied;
           a grid layout gets a panel: figureCanvas) holds one axes per
           panel, which figureLayout places in pixels once everything
           is drawn and dressed, and again whenever TARGET changes size:
           each panel at its rect (SPEC.panels(k).rect, 0-1 of the page
           inside a margin, from its bottom-left corner), the title over
           the page (figureArea), each plot area moved in only as far as
           its labels need to keep SPEC.layout.padding clear of its
           neighbors' labels and the page's edge (figurePlace; with
           layout.boxesMean "outer" a rect holds the panel with its
           labels). Panels put flush stay flush; plot edges that line up
           stay lined up. An axes TARGET draws panel 1 only.
  Panels   each panel type's draw function (figurePanelRegistry: no
           switch on the type here) draws its layers. A panel with
           nothing to draw shows a "cannot draw" sign in its middle (a
           gray square struck through in red), one that skipped some of
           its layers a small one at its bottom left (figLayerNotes,
           brokenGraphic): the reasons are never written in the panel;
           they show on a click on the sign, and on hover in an app's
           panel or tab (brokenGraphicTips: a clear image over the sign
           with the reasons as its tooltip). SPEC.panels(k).title, when set, titles the panel;
           with a title of the figure's own (SPEC.title, which names no
           observation), the top-left panel names the observation.
  Axes     once the type has drawn, the panel's own axis sides and labels
           (panelAxes): its x axis' ticks and label on the bottom or the
           top (SPEC.panels(k).xSide; a coherence panel's on top of its
           magnitude, its phase strip dropping them), its y axis' on the
           left or the right (ySide; not a stacked line panel's -- a
           PSTH, continuous, spectrum, coherence or tuning panel with
           options.stack -- which has one on each side); xLabel and yLabel, when set, replace the labels
           drawn. A color bar outside on the side an axis moves to goes
           to the opposite side. Last of all (after the time stack),
           xShow and yShow blank what the panel leaves out: "ticks" its
           label, "label" its ticks (marks and numbers), "none" both
           (blankAxes; every y axis of a yyaxis). A trial scatter's
           marginal strips (its draw's extraLayout "marginals") take
           none of this but the plot's sides (they show no tick labels);
           its title goes on the x strip when that is over the plot,
           and the x overlays stay on the plot.
  Time     every panel sharing the figure's time axis (sharesTime; a
           spectrogram, a coherogram on the epochs too) shows
           [SPEC.window.pre post] (set on each: no linkaxes);
           figureTimeStack labels a stack of time panels put flush one
           on the other once, at its bottom (at its top when their x
           axes are on top), and drops the inner x tick labels; panels
           with a gap between them keep theirs.
  Title    SPEC.title, else "<id>: <observation> — <event> (<n> epochs)"
           (a dataset figure names no observation; a figure with no
           aligned panel no event; a figure merged across sessions,
           figureSessionCompute, "(<N> sessions, <n> epochs)"); the
           dataset as its subtitle ("3 sessions (SYNTH-01)" across
           sessions). With Style.ShowArtifactNote, a line under the
           subtitle when drawn epochs touch an artifact period (a
           selection with excludeArtifacts off keeps them): "3 of 40
           epochs touch an artifact period", by panel when the panels'
           epochs differ. A merged F draws as one dataset's: its groups are
           the series (sessions, subjects or all; "<series> · <group>"
           with trialGroups "combine", told apart by line style), the
           draw functions add each member session's pale line
           (memberLines) and a heat map's session dividers; SPEC is
           taken as figureSessionSpec gives it (as it was computed). An
           observation of one trial group (a perGroup figure) names its
           group: in the observation's label, else appended ("· <group>").
  Variables  the label variables (figureLabelVariables: {Line},
           {Response}, {Unit}, ...) in SPEC.title, a panel's title, xLabel,
           yLabel and note text and a layer's name are filled in for F
           (figureLabelFill; each panel's with its own alignment and trial
           selection) before anything is drawn. A title of the figure's
           own that names {Unit} or {Observation} is not followed by the
           observation on the top-left panel; one that names {Group}
           gets no "· <group>". The right-click editor edits the texts as
           typed, with their variables.
  Notes and overlays  each panel's (SPEC.panels(k).note, .overlays, as a
           plot's): the overlays drawn on the panel's axes (drawOverlays,
           every one on them: a panel has no raster / data choice; a
           coherence panel's x overlays on its phase strip too, which
           takes the bottom third of its plot area); the note (drawNote)
           placed below, above, left or right takes a band of the
           panel's area beside its axes (a hidden axes, Tag "noteHost",
           holding the text and the panel's labels on that side; fitted
           to the text once its looks are final, at most half the area;
           a band below or above keeps the axes' left edge and width
           those of a plain panel; a panel with a band left or right
           keeps its own time tick labels: figureTimeStack), placed over
           the panel or at x, y it sits in
           the axes (placeNote). Their own looks are rules after the
           design's and the user's and before SPEC.aesthetics.
  Legend   one (none with Style.LegendLocation "none"): the trial groups
           once (as a PSTH panel draws them, else a continuous one, else
           a raster's bands), then the panels' layer, unit, channel and
           mark entries, each label once. It never shrinks a plot area.
           "auto": in the figure's legend panel (type "legend": its axes
           hidden, Tag "legendHost"; the legend at its natural size,
           aligned in the panel's box by the panel's options), else
           floating, centered in the page's largest free space when it
           fits there, else inside the first panel (figureLayout: again
           at every layout); "inside": in the first panel (placeLegend).
           A legend panel holding no legend says so in small gray text
           in a preview (a visible figure, or Reuse), nothing in an
           export. A
           panel with a trial selection of its own (F.panels(k).
           ownSelection) colors its own groups (groupPalette of its
           groups) and lists its entries in a legend of its own inside
           it (placeLegend, "inside"); its title then says its grouping
           ("by <parameter>", "all trials") when it is not the figure's.
  Style    SPEC.style: FontSize, LineWidth, ShowZeroLine, ShowStop,
           ShowArtifactNote, Grid, Legend*, Colormap, HeatColormap,
           SortShank / SortDepth, LabelShank / LabelDepth, SiteSize
           (the error a panel draws and its bands' look are the
           panel's: options.errorType, errorResamples, band). Its
           XLim, YLim and CLim are not used: the time panels show the
           window, and each panel has its own options.yLimMode /
           yLim / cLim (panelYLimits: a panel with yLimMode "batch"
           takes the range BatchYLim gives it, else its own).
  Aesthetics  by panel type: the design's (PlotDesign)
           common rules on everything; on each panel's axes the design's
           rules for its type and the user's remembered rules for that
           kind of plot (PlotAesthetics.userRules: a look remembered for
           PSTH plots also dresses PSTH panels); then on the whole figure
           the design's and the user's "figure" rules and SPEC.aesthetics
           (the figure's own), the later winning. In a visible figure
           (Editable) a right-click on any component opens the aesthetics
           editor on the figure (context kind "figure"; its redraw draws
           F again with the new SPEC.aesthetics). A rule of
           SPEC.aesthetics that names a panel (its panel field: a
           panel's id) reaches that panel's components alone
           (PlotAesthetics.apply). A panel's box ("on" /
           "off"; "auto" leaves the looks' Box) is set last, over all of them.
           The trial panels' right-click menus also get "Copy data table"
           and "Export data (CSV)..." (TrialDataExport.attach: their
           per-trial values).
           No panel shows the axes toolbar (hideAxesToolbars).
  Probe figures  F of kind "probeFigure" (figureProbeCompute's PF: the
           figure computed for every unit or channel at its site on the
           probe) is drawn by renderProbeFigure with the same options,
           before anything is cleared, and its H and HOW are returned
           (H: renderProbeFigure's fields; data tips there only with
           DataTips=true; Reuse ignored, InPlaceOnly and KeptOnly drawing
           nothing).

  Options
    Design          "" (default): the user's design (PlotDesign.current;
                    none when UserAesthetics is false); a name; a design
    UserAesthetics  the user's design and remembered rules (default true)
    UserRules       the user's remembered rules to draw with instead of
                    the preferences: a struct, a field per kind, as
                    PlotAesthetics' preference group reads whole
                    (PlotAesthetics.userRules FROM); [] (default) = the
                    preferences. EphysAnalysisRunner draws every page of
                    a run with the rules (and the Design) as they were
                    when it started, so a look remembered meanwhile is
                    the next run's
    Editable        "auto" (default: in a visible figure), true or false
    OnRemember      called with the figure's new aesthetics rules when the
                    editor saves them with the figure (the app puts them
                    in its config); [] (default): the editor can remember
                    them only in the user's preferences
    OnGoto          called with a right-clicked part's role and its panel's id
                    ("" for the figure's own parts) by the menu's "Go to
                    setting" (the app goes to the figure editor's setting
                    that controls the part: figureRoleSettings); [] (default):
                    the menu has no such item
    OnAxisEdit      called with the ids of the panels to change (a string
                    row: the right-clicked one, or every panel of the
                    figure for "Move every panel's X axis to top", ...)
                    and the panel fields the right-click menu of an axis
                    label or a panel's axes changed (a struct of xLabel,
                    yLabel, xSide or ySide: "Edit label text...", "Move
                    to top", "Edit X label text...", ...); the app keeps
                    them in its config and draws the figure again. []
                    (default): the figure is drawn again here with them
                    (they are not kept)
    OnSelect        called with a panel's id, whether Ctrl (Cmd on a
                    Mac) was down and whether Shift was, when the panel
                    is clicked with Ctrl, with Shift or with the "alt"
                    button (a Ctrl+Click reports "alt", as a right-click
                    does, so the caller tells them apart: the figure's
                    CurrentModifier is the second argument, and the app
                    also has its own record of the key; a Shift+Click
                    reports "extend"). On the panel's axes, labels and
                    anything drawn in them; the app makes the panel the
                    selected one of its figure editor (Shift: adds it to
                    the panels selected, or takes it out). []
                    (default): the panels take no such click
    DataTips        "auto" (default: in a visible figure), true or false:
                    data tips that name the point's quantities, trial,
                    unit or channel, panel and dataset (FigureDataTips;
                    the fields are the user's preference)
    BatchYLim       a run's shared y ranges (figureBatchYLim: a struct
                    array of id, lim, n): a panel of that id with
                    options.yLimMode "batch" draws at lim; [] (default) =
                    none, each such panel takes its own range
    Reuse           false (default) or true (the app's preview): TARGET (a
                    figure, panel or tab) keeps what was drawn (appdata
                    FigureDrawing), and the next drawing with Reuse keeps
                    each panel of the last one that would be drawn alike,
                    found by its id (a panel removed or moved up the list
                    leaves the others kept): the same result (F.panels(k),
                    with the latencies it reads: an edit of the latency
                    block draws again only the panels that read them),
                    panel spec, group colors, batch range, the user's
                    remembered looks of its kind, whether another time
                    panel shares its column (inTimeColumn: a heat map's
                    color bar goes inside it then) and the place where a
                    new drawing of it starts (its plot area before the
                    layout, from the rects: a panel moved or resized by
                    an edit that is not inPlace's is drawn again), while
                    what every panel depends on is the same too (F but
                    its panels, SPEC but its panels' contents and its
                    layout, neither one's id: an automatic id that
                    follows a panel removed keeps the others; the
                    style, the design, the remembered
                    "figure" looks, the size of TARGET). Only the other
                    panels are drawn again; the kept ones go back to
                    where a new panel starts, as it was drawn (their tick
                    values, tick labels, fonts, titles and labels as
                    their type and panelAxes left them: dressState,
                    restoreDress), and everything drawn across the panels
                    (tick sizes, the time stack, blanked axes, the
                    top-left panel's observation, the legend, the title,
                    the looks, the layout) is done again over all of
                    them, so the figure is the one a whole drawing makes
                    whichever panels went or moved. A time panel drawn
                    again whose x limits are not the figure's window (it
                    could change its neighbors' time axis) draws
                    everything; so does any other change. Kept parts keep
                    their right-click menus and data tips.
                    An edit of text only -- a panel's xLabel, yLabel or
                    title, the figure's own title -- draws nothing: the
                    new text is set on the label or title drawn and the
                    layout done again from where a new drawing starts
                    (inPlace), with the parts' data tips (they name their
                    quantities after the labels) and the right-click
                    editor's context (its redraw draws the new SPEC)
                    following. Only text that shows something before and
                    after (an empty label or title has no looks set and
                    no menu) and that nothing else decides (a time panel
                    with further axes; a title that is the type's own or
                    names the observation) is set so. An edit of the
                    panels' rects or of SPEC.layout alone (or with such
                    text) draws nothing either: the parts go back to
                    where a new drawing starts and figureLayout lays
                    them out at the new rects (inPlace); one that
                    changes which panels touch which (a time stack's
                    labels change), the top-left panel, or the panels or
                    their order is drawn as above. Any other edit is
                    drawn as above.
    InPlaceOnly     false (default) or true: with Reuse (implied), only
                    an edit inPlace can set is made; nothing is drawn
                    when it cannot be (HOW is "", H []), so the caller
                    can compute and draw as for any other edit (the app:
                    autoFigurePreview, with no busy card for a label)
    KeptOnly        false (default) or true: with Reuse (implied), only a
                    drawing that keeps every panel (HOW "kept", or
                    "inplace") is made; when any panel would be drawn
                    again, nothing is done (HOW "", H []; TARGET as it
                    was), so the caller can compute and draw as for any
                    other edit (the app: a panel removed or moved up the
                    list settles so, with no busy card). A probe figure
                    draws nothing with it
    LayoutOnly      false (default) or true: lay the drawing TARGET keeps
                    (from a drawing with Reuse) out at SPEC's rects and
                    layout, whatever else differs: its parts go back to
                    where a new drawing starts and figureLayout lays them
                    out at the new places, the legend and the title
                    with them; no text is set and nothing is drawn, so a
                    time stack's labels and the top-left panel's title
                    stay as drawn (HOW "layout"). SPEC may leave panels
                    of the drawing out and give the rest in another
                    order (by id): the panels left out are deleted (the
                    figure's legend with its legend panel), the rest
                    stacked in SPEC's order, and the drawing kept loses
                    them, so the next drawing with Reuse keeps the rest by
                    id and dresses them anew (else the drawing kept is
                    unchanged, so the next drawing with Reuse compares
                    with what it shows). Done only when every panel of
                    SPEC is in the drawing with all its parts; else
                    nothing (HOW "", H []). F is not read. The app's
                    Arrange lays its preview out so after a drag
                    (arrangedPreview), out of date or not, and a panel
                    removed goes from the preview at once
    PlaceMoved      false (default) or true: with InPlaceOnly or
                    LayoutOnly, an edit of the panels' rects alone (no
                    text set, the layout settings as they were) lays
                    out only the panels whose rects changed since the
                    last layout: their parts alone go back to where a new
                    drawing starts, they alone are measured, and the
                    others keep their places unless figurePlace moves
                    them (a neighbor flush with a moved panel), with
                    their last measures (figureLayout's Moved). Anything
                    else, or a layout that does not fit the last one, is
                    laid out whole as above. The app's Arrange places
                    its panels so (arrangedPreview): a release takes a
                    fraction of a second on a figure of many panels
    RectsOnly       false (default) or true: with InPlaceOnly (and
                    PlaceMoved implied), the caller says SPEC differs
                    from the drawing TARGET keeps in its panels' rects
                    alone (the app's Arrange, which knows it: only rects
                    were set), so nothing else is compared or filled in
                    (no label variables, no drawing keys): when which
                    panels touch which and the top-left panel are as
                    drawn (the arrange key), the panels moved are laid
                    out as PlaceMoved lays them out, the drawing kept
                    records the new rects and the right-click editor's
                    context takes SPEC (HOW "inplace"); else nothing is
                    done (HOW "", H []). F is read for that context only
    Scale           1 (default): the drawing at the sizes it is exported
                    at. S: a drawing shown S times as wide as its export
                    page at 96 dpi (the app's preview, drawn to fit its
                    area): drawn as the export is (its axes first laid
                    out on TARGET's size over S, so a draw function sees
                    them against its fonts as the export's, and picks
                    the same automatic ticks and limits), then every font size,
                    line width, marker size, error bar cap and legend
                    token times S (a scatter's marker area times S^2;
                    PlotAesthetics.scaleSizes) and the layout's px
                    (margin, padding, note spacing) too, before
                    the layout. So everything keeps the proportion to the
                    page it has in the export: whatever set the size (the
                    style, a draw function, the design, the remembered
                    looks, the figure's own) and however it was derived
                    (the tick labels' FontSize - 2). The root keeps S
                    (PlotAesthetics.drawScale): the aesthetics editor
                    reads and sets the exported sizes

  HOW: "drawn" (drawn, all of it or the panels Reuse could not keep),
  "kept" (Reuse kept every panel: only what is drawn across the panels
  done again), "inplace" (only text set on the drawn handles, and the
  parts laid out again), "layout" (LayoutOnly: laid out at SPEC's
  places), or "" (InPlaceOnly, KeptOnly or LayoutOnly and nothing done).

  H fields
    layout  what the figure is laid out on (TARGET, or the panel made in
            a grid layout): its axes, the hidden axes of its title (Tag
            "titleHost") and note bands, its legend ([] for an axes
            TARGET). It keeps where everything went (appdata
            FigureLayoutResult: figureLayout)
    axes    the panels' axes drawn, in panel order
    panels  one per SPEC.panels: id, type, axes (empty when not drawn),
            extraAxes (a coherence panel's phase axes, drawn under its
            magnitude; a trial scatter's marginal strips, the x strip
            then the y strip; dressed with the panel type's looks),
            note (its text, empty without one), overlays (the lines
            and patches drawn) and yExtent (a panel with yLimMode: its
            y extent in its values' units, [lo hi], the draw function's
            (a stack's rows) else its axes' y limits as drawn; [NaN NaN]
            otherwise), which figureYExtents reads for a run's range
    title   the figure's title text
  Errors: renderFigure:Mismatch (F's panels are not SPEC's),
  renderFigure:BadTarget.

  See also EphysAnalysisRunner.computeFigure, figurePanelRegistry,
  EphysAnalysisConfig.figureFor, figureLayout, renderChronux, renderProbeFigure,
  PlotAesthetics.
```

</details>

### figureCaption

```matlab
txt = figureCaption(spec, T, opts)
```

One sentence saying what a figure shows over a dataset's observations.

Source: [analysis/figureCaption.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureCaption.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `spec` | `(1,1) struct` | *(required)* |  |
| `T` | `table` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Dataset` | `(1,1) string` | `""` |  |
| `Sessions` |  | `[]` |  |
| `Auroc` |  | `[]` |  |
| `YShared` | `(1,1) double` | `NaN` |  |
| `Results` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  TXT = figureCaption(SPEC, T, Dataset=NAME) describes the figure SPEC
  (figureFor) drawn for each row of T (figureObservations: the
  observations of one dataset), e.g.
    "rp: 12 observations (sorted units: su, mua) of RAT1_260918; panels:
     raster, PSTH; aligned to Stim onset; window [-0.2 0.8] s; groups by
     Depth."
  Parts: the figure's id (and its title, when it has one), how many
  observations of what kind (sorted units or detections and the unit
  filter's classes, the observed extract's channels, or the dataset
  itself), the panels' types in order (each type once), and, when a
  panel with an enabled layer is aligned to events, the event
  (eventRefLabel), the window ("from <event> to <stop>" for a "between"
  window) and the trial grouping, and "one figure per trial group" for a
  perGroup figure (T then has a row per observation and group, each
  counted as an observation). The stars follow the count: "starred
  only" for a figure that keeps only the starred observations
  (observe.starred), else how many of them are starred (T.starred,
  figureObservations' and figureSessionObservations' column) when any
  are: "12 observations (sorted units: su, mua; 3 starred)"; one
  observation of a session figure: "site ch 7 (starred) across 3
  sessions". NAME (default "") is left out when
  empty. The reports print it under the figure's pages
  (addReportFigure Caption=).
  A figure with an auROC PSTH or heat map (baseline Mode "auroc") says how
  the auROC is made (the baseline window, from the PSTH's bins or each
  epoch's count, the window length, tiled or sliding); Auroc=CALLS (one
  figureAurocCalls result per observation, a struct array or a cell) adds
  what the cutoff called, summed over the observations: "units called
  over [0 0.5] s by a fixed cutoff (+/-0.2): Hit 2 up, 1 down; ... (of 6
  units)" (none with the cutoff "none").
  A raster with its first-spike marks on (options.firstSpike) and a PSTH
  with its latency box plot on (options.latencyBox) say so, and how the
  figure's latency block finds each epoch's latency (latencyMethodText:
  its rule, window and baseline): "each epoch's first-spike latency
  (the first spike in [0 50] ms) marked on the raster"; "a box plot of
  the first-spike latencies (...) per trial group over the PSTH (median,
  quartiles, whiskers to 1.5 IQR, outliers)". A raster or PSTH with its
  onset line on (options.onsetLine) says how the onset is found: "the
  unit's response onset (the CUSUM of the PSTH in 2 ms bins ...) drawn
  on the raster" ("each trial group's" with "groups").
  TXT = figureCaption(SPEC, T, Sessions=S) describes a session figure
  drawn for each row of T (figureSessionObservations) across the sessions
  S (sessionTable rows; those with status other than "done" are left
  out): "rp: site ch 7 across 3 sessions (1 subject); panels: ...", or
  "rp: 12 observations (sorted units, matched by site) across 3 sessions
  (2 subjects); ...", then the panels, alignment and grouping as above,
  and the series ("a color per session", "per subject", "all sessions
  averaged") and the trial groups' handling ("trial groups pooled", "one
  figure per trial group", "trial groups by line style").
  A trial panel (trialDist, trialHist, trialScatter) says what it draws:
  "a distribution of Stim onset -> Platform offset (ms) per trial by
  TrialType (mean +/- SEM); rank-sum (2 levels) or Kruskal-Wallis tests
  across the categories in each series, all pairs adjusted by Holm,
  alpha 0.05" (its measures' labels, trialMeasureLabel; its categories
  and, unless one layer is its one series, its series: "a color per
  Depth (3 bins)"; summary and error; test, pairs, adjustment and
  testAlpha; a scatter's x measure, fit and correlation; log axes).
  A figure with a panel whose options.yLimMode is "batch" adds "y shared
  across <N> observations" (YShared=N, the run's count: figureBatchYLim's
  n), or "y shared across the run's observations" without it.
  A probe figure (SPEC.probe.enabled; T its tiles, figureProbeTiles)
  is one page: "rp: 23 units laid out at their sites on the probe (2
  shanks) of RAT1_260918; panels: ...; aligned to ...", the shanks
  counted from T.shank, then the panels, alignment and grouping as
  above, and "each panel's y shared across the tiles" with
  probe.sharedY (no batch range, no trial group per figure: a probe
  figure shares y across its tiles itself and ignores perGroup).
  A figure with trial panels (trial distribution, histogram, scatter)
  says, per such panel ("<panel id>: " first when there are several),
  what its SPEC asks: "trial measures: Stim onset → Platform offset (ms)"
  (each enabled layer's measure, trialMeasureLabel; a scatter's "<y> vs
  <x>"), "categories by TrialType; series by measure" (the figure's
  trial groups by their groupBy parameters, a parameter (binned), the
  session or the measure; series by measure only with several layers),
  "mean ± SEM" (summary ± errorType), "rank-sum or Kruskal-Wallis test
  (all pairs, holm, alpha 0.05)" (test, testPairs, adjust, testAlpha;
  "no test" for test "none") and, on a scatter, "linear fit, Pearson
  correlation". Results=FS (each observation's computed figure, a cell
  or a struct array) appends what they found: trialStatsText's line per
  trial panel, each line once (a trial panel's layers are fixed, so
  every observation's lines are alike).

  See also figureObservations, addReportFigure,
  EphysAnalysisRunner.runDataset.
```

</details>

### figureOutputName

```matlab
f = figureOutputName(pattern, name, spec, obs, i, n)
```

The file name (no extension) of one observation of an exported figure.

Source: [analysis/figureOutputName.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureOutputName.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `pattern` | `(1,1) string` | *(required)* |  |
| `name` | `(1,1) string` | *(required)* |  |
| `spec` | `(1,1) struct` | *(required)* |  |
| `obs` |  | *(required)* |  |
| `i` | `(1,1) double` | *(required)* |  |
| `n` | `(1,1) double` | *(required)* |  |

<details><summary>Help text</summary>

```text
  F = figureOutputName(PATTERN, NAME, SPEC, OBS, I, N) fills
  Export.FilenamePattern (figureFileName) for observation I of the N a
  figure (SPEC, figureFor) is drawn for on the dataset NAME: Name = NAME,
  Plot = SPEC.id, Kind = "figure", Group = the observation's trial group
  (a perGroup figure's: its groupLabel; else "all"), Unit = the
  observation's short label, Index = I and Date = today. OBS is one row
  of figureObservations (a table row or a struct with kind, label,
  unitId, channel, meta and groupLabel). Its short label:
    a unit      a sorted unit's label before the recording suffix
                ("su12" of "su12_RAT1_260918T1015", shortUnitLabels); a
                detection's (class "det") whole label, its channel's
                name ("Shank_1"), so channels never share a name; else
                "u<unitId>"
    a channel   "ch<N>", N its recording channel (an AUX channel: its
                label)
    the dataset "dataset"
    the probe   "probe" (a probe figure's one page per dataset: OBS of
                kind "probe")
  with every character outside [A-Za-z0-9_-.] replaced by "_". With N > 1
  and a pattern that names neither {Unit} nor {Index}, "_<Unit>" is
  appended (not for the dataset or the probe), and for a trial group's observation
  with a pattern that names neither {Group} nor {Index}, "_<Group>", so
  the observations never overwrite each other. Every figure fills
  {Plot} with its id: EphysAnalysisConfig.validate checks that two
  figure ids never name the same files.

  See also figureFileName, figureObservations,
  EphysAnalysisRunner.runDataset.
```

</details>

### figureLabelVariables

```matlab
[T, V] = figureLabelVariables(spec, F, opts)
```

The variables a figure's text may name, such as {Line} or {Response}: what each means, and its value for one figure.

Source: [analysis/figureLabelVariables.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureLabelVariables.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `spec` |  | `[]` |  |
| `F` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Panel` | `(1,1) double` | `0` | `mustBeInteger, mustBeNonnegative` |
| `PerObservation` | `(1,1) logical` | `true` |  |
| `Variables` |  | `{}` | a cell of sets ([]: none) |

<details><summary>Help text</summary>

```text
  T = figureLabelVariables() lists them: a table with a row per variable,
  Name ("Line"), Topic ("Alignment", "Trials", "Observation", "Data",
  "Figure"), Meaning and Example. A figure's title, a panel's title, its
  X and Y axis labels, its layers' names (the legend) and its note may
  name any of them in braces: "Time (s) re {Line} {Edge}", "{Response}
  trials". renderFigure fills them in for each figure it draws
  (figureLabelFill), so one text serves every unit, channel, trial group
  and dataset. A name not on the list is left as typed (TeX braces, as in
  x^{2}, are safe); names are case-sensitive. The same texts print TeX
  character names as their characters ("\muV" is "µV":
  figureLabelSymbols).

  [T, V] = figureLabelVariables(SPEC, F, Panel=K) also gives each one's
  value: T gets a Value column, V holds the values as a struct (a field
  per Name, each a string) for figureFileName(TEXT, V, Kind="label").
  SPEC is the figure (EphysAnalysisConfig.figureFor's: its ref, window
  and selection resolved); F its computed result (figureCompute's, a
  figure merged across sessions or a probe figure), or [] when there is
  none: the variables that need it (the observation's, the dataset's, the
  epochs) are then "<Name>". K is the panel whose alignment, trial
  selection, id and bins the values follow (an index into SPEC.panels;
  0, the default, is the figure's own: its title).
  PerObservation=false leaves the observation's variables (Group,
  Epochs, Unit, Observation, Channel, Shank, Depth) "<Name>" even with
  F: a report's heading for a figure drawn for many observations.

  Dataset variables (DatasetVariables: values recorded on a dataset, such
  as probeDepth = 1200) are label variables too, named as themselves:
  {probeDepth} prints the figure's dataset's value ("1200"; a number as
  DatasetVariables.valueText writes it, without its units). One whose
  name is a variable's below (a dataset variable named Depth) is
  {var_Depth}. F holds them: F.variables (figureCompute's, a probe
  figure's) or, for a figure merged across sessions, the var_ columns of
  F.sessions, the values of the sessions merged joined ", " ("1200,
  1400"). A dataset without the variable leaves its name as typed, as a
  name not on the list. T lists them (Topic "Dataset variables", Meaning
  the label and units, Example the values in use) with Variables=SETS,
  a cell of the datasets' sets (DatasetVariables; outputVariables reads
  one from a manifest), and with F those F holds.

  The variables
    Alignment    Line, Edge (the event the epochs are aligned to; with a
                 sequence, the step aligned to), Event (eventRefLabel:
                 the whole reference in words), Window ("-1 to 1 s")
    Trials       Response (the response words kept, "Hit or FA"; "all"
                 without), Filter (the filter expression; blank without),
                 GroupBy (the grouping parameters; blank without), Group
                 (the trial group of a figure drawn once per group; "all"
                 otherwise), Epochs (how many are drawn)
    Observation  Unit (its short label, as the files' {Unit}: "su12",
                 "ch7", "dataset"), Observation (its full label), Channel,
                 Shank, Depth (µm; blank where unknown)
    Data         Name (the dataset; across sessions "3 sessions
                 (SYNTH-01)"), Subject, Sessions (how many are merged; 1
                 for one dataset)
    Figure       Figure (its id), Panel (the panel's id), Bin and Smooth
                 (the panel's bin width and smoothing, ms; blank for a
                 type without bins), Measure and MeasureX (a trial
                 panel's measure and a trial scatter's x measure,
                 trialMeasureLabel of its first enabled trials layer's;
                 for the figure's own text, K = 0, its first trial
                 panel's; blank without one), Date (today, yyyy-MM-dd)
    Dataset variables  one per variable recorded on the datasets
                 (probeDepth, cohort, ...: see above)

  See also figureFileName, renderFigure, eventRefLabel, DatasetVariables.
```

</details>

### figureNeighbors

```matlab
N = figureNeighbors(rects, tol)
```

How a figure's panel rects lie to one another: shared extents, gaps, and which touch which.

Source: [analysis/figureNeighbors.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureNeighbors.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `rects` | `(:,4) double` | *(required)* |  |
| `tol` | `(1,1) double` | `EphysAnalysisConfig.RectTol` | `mustBeNonnegative` |

<details><summary>Help text</summary>

```text
  N = figureNeighbors(RECTS, TOL), RECTS an n x 4 array of rects
  ([x y width height] per row, y up: a panel's rect, 0-1 of the page,
  or a layout's boxes in px) and TOL how near two edges must be to touch
  (in RECTS' units; default EphysAnalysisConfig.RectTol), is a struct of
  n x n arrays, row j about rect j and column k about rect k:
    xShare   the share of the narrower of the two widths that their x
             extents have in common (0: none; 1: one spans the other's
             width); symmetric
    yShare   the same of their heights
    gapX     the space between their x extents: > 0 apart side by side,
             0 flush, < 0 overlapping (minus the width they share);
             symmetric
    gapY     the same up the page
    below    k touches j's bottom edge (k's top within TOL of j's
             bottom) and xShare(j, k) >= 0.5: k is the panel under j
    above    k's bottom within TOL of j's top, xShare >= 0.5: k over j
    left     k's right edge within TOL of j's left, yShare >= 0.5
    right    k's left edge within TOL of j's right, yShare >= 0.5
    inColumn xShare(j, k) >= 0.5 (one column of the page, apart or not)
    flushV   |gapY| <= TOL and their x extents share more than TOL:
             stacked flush, one on the other (either order)
    flushH   |gapX| <= TOL and their y extents share more than TOL:
             side by side, flush
  below(j, k) == above(k, j) and left(j, k) == right(k, j). On the
  diagonal (a rect with itself) every logical is false, xShare and
  yShare 1 and gapX and gapY NaN. A row that is not 4 finite numbers
  (or a width or height <= 0) is nobody's neighbor: logicals false,
  shares 0, gaps NaN.

  See also EphysAnalysisConfig.rectOverlaps, EphysAnalysisConfig.panelOrder.
```

</details>

### figureRectConvert

```matlab
v = figureRectConvert(v, from, to, pageCm, dpi, axis)
```

Places on a figure's page from one unit to another: 0-1 of the page, %, cm, in or px.

Source: [analysis/figureRectConvert.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureRectConvert.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `v` | `double` | *(required)* |  |
| `from` | `(1,1) string` | *(required)* | `mustBeMember(from, ["normalized" "%" "cm" "in" "px"])` |
| `to` | `(1,1) string` | *(required)* | `mustBeMember(to, ["normalized" "%" "cm" "in" "px"])` |
| `pageCm` | `double` | `[]` |  |
| `dpi` | `double` | `150` |  |
| `axis` | `(1,1) string` | `"rect"` | `mustBeMember(axis, ["x" "y" "rect"])` |

<details><summary>Help text</summary>

```text
  V = figureRectConvert(V, FROM, TO, PAGECM, DPI, AXIS) converts the
  values V from the units FROM to TO, each one of
  EphysAnalysisConfig.RectUnits:
    "normalized"  0-1 of the page (a panel's rect is stored so)
    "%"           percent of the page (normalized x 100)
    "cm", "in", "px"  a length on the page of PAGECM ([width height]
                  cm, figureExportSize), from its bottom-left corner;
                  a pixel is 1 / DPI inch (figureSizeConvert; DPI
                  default 150, the Export section's)
  AXIS says which side of the page a value is measured along:
    "x"     every value along the width (an x or a width)
    "y"     every value along the height (a y or a height)
    "rect"  V holds rects, [x y width height] per row (n x 4): x and
            width along the width, y and height along the height
  "normalized" and "%" need no page (PAGECM may be []); a physical unit
  does. Values are converted as they are, not clipped to the page:
  converting there and back gives V again (to rounding).
    figureRectConvert([0 0.5 1 0.5], "normalized", "cm", [18 12], 150, "rect")
      = [0 6 18 6]

  See also figureSizeConvert, figureExportSize, EphysAnalysisConfig.RectUnits.
```

</details>

### figureAlign

```matlab
[rects, info] = figureAlign(rects, which, how, opts)
```

Line up some of a figure's panels, or space them evenly: by their boxes, their axes, or their axes with their labels (pure).

Source: [analysis/figureAlign.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureAlign.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `rects` | `(:,4) double` | *(required)* |  |
| `which` | `(1,:) double` | *(required)* | `mustBeInteger, mustBePositive` |
| `how` | `(1,1) string` | *(required)* | `mustBeMember(how, ["left" "center" "right" "top" "middle" "bottom" "spaceX" "spaceY"])` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Feature` | `(1,1) string` | `"box"` | `mustBeMember(opts.Feature, ["box" "axes" "labels"])` |
| `To` | `(1,1) string` | `"selection"` | `mustBeMember(opts.To, ["selection" "first" "page"])` |
| `Gap` | `double` | `[]` |  |
| `Layout` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  RECTS = figureAlign(RECTS, WHICH, HOW) moves the panels WHICH of a
  figure whose panels' rects are RECTS (a row each, [x y width height],
  0-1 of the page from its bottom-left corner, as Panel.rect) and gives
  all the rects back. WHICH: indices into the rows of RECTS, the first
  the panel others can be lined up with (To "first"). Only those panels
  move, only along one axis, and none changes size. HOW:
    "left" "center" "right"   their left edges, centers or right edges
                              lined up (they move across the page)
    "top" "middle" "bottom"   their top edges, middles or bottom edges
                              lined up (they move up or down)
    "spaceX"   equal gaps between them across the page
    "spaceY"   equal gaps between them up the page
  For spacing, panels whose extents across overlap (a column, for
  "spaceX"; a row, for "spaceY") move as one: in a grid of panels each
  column (row) keeps its shape and the gaps between the columns (rows)
  are made equal.

  Options
    Feature  what is lined up or spaced (default "box"):
             "box"     the panels' boxes: their rects
             "axes"    their plot areas as the layout draws them (the
                       axes; a panel of several axes, all of them)
             "labels"  their axes with the tick labels, axis labels,
                       title and note band round them, as drawn
             "axes" and "labels" need Layout.
    To       what they are lined up with (default "selection"):
             "selection"  the extent of all of them (left: the leftmost;
                          center: the middle of their extent)
             "first"      the first of WHICH, which does not move
             "page"       the page (Feature "axes": the area under the
                          figure's title, inside its margin, where the
                          layout keeps them; "labels": that area less
                          the layout's padding, the room it keeps
                          between the labels and the page's edge)
             Spacing with an even gap (Gap []): "selection" and "first"
             keep the outermost where they are and space the ones
             between (three or more needed); "page" spreads them from
             one edge of the page to the other (two or more). With a
             Gap: "selection" keeps the first in reading order where it
             is (the leftmost; for spaceY the topmost), "first" keeps
             the first of WHICH, "page" centers them all on the page.
    Gap      [] (default: even gaps) or the gap between them, 0-1 of the
             page along the axis spaced (figureRectConvert converts a
             length)
    Layout   [] or the layout of the figure as drawn (figureLayout keeps
             it on the canvas: appdata FigureLayoutResult) with its
             panels in the order of RECTS: its page, size, top, margin,
             scale, the settings the panels were placed with (how) and
             what each panel's labels take (cells). The panels' places
             are worked out again from it for each try (figurePlace), so
             a panel's labels moving it in from its rect are counted:
             the rects are moved until the axes (or labels) line up,
             within a quarter of a pixel.

  A panel moves only as far as the page allows (its rect stays on it).
  A panel whose axes cannot get where they should -- its labels need the
  room by the page's edge or by a neighbor, so its plot area stays put
  however its rect moves -- is left where its axes got as far as they
  could and reported held.

  INFO: moved (logical, one per row of RECTS: its rect changed), held
  (logical, one per row: one of WHICH that did not get where it should,
  by more than half a pixel), groups (spacing: how many columns or rows
  were spaced; aligning: the number of panels), room (false when spacing
  with a Gap or across the page does not fit: nothing moved), gap
  (spacing: the gap left between them, 0-1 of the page along the axis;
  NaN when nothing was spaced).

  Example
    r = [0.05 0.55 0.4 0.4; 0.5 0.6 0.4 0.35; 0.1 0.05 0.8 0.4];
    r = figureAlign(r, [1 2], "top")              % the two upper panels' tops lined up
    r = figureAlign(r, 1:3, "left", To="page")    % every left edge at the page's
    r = figureAlign(r, [1 2], "spaceX", Gap=0.05) % 5% of the page's width between them

  See also figureRectConvert, figureNeighbors, figurePlace, figureLayout.
```

</details>

### figureProbeTiles

```matlab
[T, left, sites] = figureProbeTiles(src, spec)
```

The tiles of a probe figure on one dataset: its units or channels at their sites on the probe.

Source: [analysis/figureProbeTiles.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureProbeTiles.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `spec` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  [T, LEFT] = figureProbeTiles(SRC, SPEC) lists the observations the
  probe figure SPEC (EphysAnalysisConfig.figureFor of a figure whose
  probe.enabled is true) lays out on the probe of the dataset SRC
  (loadAnalysisSource), a tile each, in probe order:
    1. figureObservations(SRC, SPEC) with observe.perGroup off (a probe
       figure draws each observation once); observe.units and
       observe.starred filter as for every figure
    2. the rows with a finite position: a unit's meta{1}.x and .y
       (selectUnits: its site on the probe map), a channel's
       (selectChannels); T.shank and T.depth as figureObservations gives
       them
    3. the sites probe.shanks (kcoords shank numbers), probe.channels
       (recording channels) and probe.depthRange ([lo hi] µm of y) keep
       ([] = all)
    4. at most probe.maxPerSite rows on one recording channel, the first
       in probe order
    5. at most probe.maxTiles rows: more keep every k-th in probe order,
       round(linspace(1, n, maxTiles))
  T has figureObservations' columns plus x and y (µm). LEFT counts them:
  total (the figure's observations), noPosition, filtered (by shanks,
  channels, depthRange), overSite (beyond maxPerSite), overMax (beyond
  maxTiles) and kept (height(T)); total is the sum of the others. A
  dataset with no observation, or none with a position, gives an empty T
  with these columns.

  [T, LEFT, SITES] = figureProbeTiles(...) also gives every site of the
  probe map (SRC.probe: chanMap 0-based, xc, yc, kcoords), a row each:
  channel (1-based), x, y, shank (kcoords; 0 without) and included (it
  passes shanks, channels and depthRange). No probe map: no row.

  It is pure: figureProbeCompute, EphysAnalysisRunner.runDataset and the
  app's Probe layout section call it.

  See also figureProbeCompute, figureObservations, probeOrder,
  EphysAnalysisRunner.computeProbeFigure.
```

</details>

### figureProbeCompute

```matlab
[PF, K] = figureProbeCompute(src, spec, opts)
```

Compute a probe figure on one dataset: the whole figure for every tile laid out on the probe, no graphics.

Source: [analysis/figureProbeCompute.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureProbeCompute.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `spec` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Check` |  | `[]` |  |
| `Reuse` |  | `[]` |  |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  PF = figureProbeCompute(SRC, SPEC) with SRC from loadAnalysisSource
  (EphysAnalysisRunner.source) and SPEC from Config.figureFor(id) of a
  figure whose probe.enabled is true computes what renderFigure draws
  (renderProbeFigure): the figure's panels for each observation
  figureProbeTiles(SRC, SPEC) lays out on the probe, a tile each:
    [reason, ~] = figureSkipReason(SRC, SPEC)   (a figure-level reason
        -- no probe map, the dataset observed, what the figure observes
        missing -- throws EphysAnalysisRunner:FigureSkipped, as
        figureCompute does)
    [T, left, sites] = figureProbeTiles(SRC, SPEC)
    for each row i of T, in T's order: Check, ProgressFcn(i, n, label),
        [F, Ki] = figureCompute(SRC, SPEC, Observation=T(i, :), Check=,
        Reuse=POOL), POOL being Reuse plus what the tiles before it found
        or made: the figure's epochs are one step every tile takes from
        the first, and a tile computes only its own panels
  A tile whose compute throws (but EphysAnalysisRunner:Canceled, which is
  rethrown) is kept with its skip set to the error's message and F [].
  No observation with a position: PF.tiles is empty, no error.

  PF fields
    kind         "probeFigure"
    id, spec, dataset (SRC.name), subject (SRC.subject), variables
    (SRC.variables, a struct of values), created
    observation  as figureCompute's F.observation: kind "probe", label
                 what the tiles are ("23 units at their sites", "16 LFP
                 channels at their sites"; "detections" for detected),
                 unitId, channel, column, shank, depth and group NaN,
                 meta {}, groupLabel ""
    probe        SRC.probe (chanMap, xc, yc, kcoords)
    sites        every site of the probe map, a row each: channel
                 (1-based), x, y, shank (kcoords), included (it passes
                 probe.shanks, channels and depthRange)
    tiles        struct array, one per row of T in T's order:
                 observation (the tile's F.observation), x, y (µm),
                 shank, channel, F (figureCompute's result; [] when skip
                 is set) and skip ("" or the error's message)
    left         figureProbeTiles' counts (total, noPosition, filtered,
                 overSite, overMax, kept)
    nTiles       numel(tiles)
    epochs, groups  the first computed tile's F.epochs and F.groups ([]
                 when none): the figure's groups, for the page's legend

  [PF, K] = figureProbeCompute(..., Reuse=K0) also returns every tile's
  steps (figureCompute's K rows, each once: made now, from 0, or taken
  from K0, from its index there), and takes from K0 every step whose
  inputs are the same: EphysAnalysisRunner.computeProbeFigure keeps them
  in its FigureCache, so the preview's look-only edit computes nothing.
  The probe block counts only as on or off in each step's key
  (figureDataSpec): the tiles' choice and layout compute no tile again.

  Options
    Check        a checkpoint ([] = none), called between the tiles and
                 passed into figureCompute
    Reuse        figureCompute K rows to take steps from ([] = none)
    ProgressFcn  ProgressFcn(i, n, label) before tile i of n ([] = none)

  It is pure: no runner, no graphics. Errors:
  EphysAnalysisRunner:FigureSkipped, EphysAnalysisRunner:Canceled from
  CHK.

  See also figureProbeTiles, figureCompute, renderFigure,
  EphysAnalysisRunner.computeProbeFigure, EphysAnalysisRunner.runDataset.
```

</details>

### renderProbeFigure

```matlab
[h, how] = renderProbeFigure(PF, spec, target, opts)
```

Draw a probe figure: the figure's panels as a small tile at every unit's (or channel's) site on the probe, one page.

Source: [analysis/renderProbeFigure.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/renderProbeFigure.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `PF` | `(1,1) struct` | *(required)* |  |
| `spec` | `(1,1) struct` | *(required)* |  |
| `target` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Design` |  | `""` |  |
| `UserAesthetics` | `(1,1) logical` | `true` |  |
| `UserRules` |  | `[]` |  |
| `Editable` |  | `"auto"` |  |
| `OnRemember` |  | `[]` |  |
| `OnGoto` |  | `[]` |  |
| `OnAxisEdit` |  | `[]` |  |
| `OnSelect` |  | `[]` |  |
| `DataTips` |  | `false` |  |
| `BatchYLim` |  | `[]` |  |
| `Reuse` | `(1,1) logical` | `false` |  |
| `InPlaceOnly` | `(1,1) logical` | `false` |  |
| `Scale` | `(1,1) double` | `1` | `mustBePositive, mustBeFinite` |

<details><summary>Help text</summary>

```text
  [H, HOW] = renderProbeFigure(PF, SPEC, TARGET, Name=Value) draws PF
  (figureProbeCompute's result: PF.tiles, one figureCompute result per
  unit or channel with its site; PF.sites, the probe map) as SPEC says
  (Config.figureFor(id) of a figure with probe.enabled; SPEC.probe is
  the layout, probeOptions filling what it lacks). TARGET is a figure,
  uifigure, panel, tab or grid layout (figureCanvas: emptied; a grid
  layout gets a panel); an axes is refused. renderFigure forwards a PF
  here.

  Layout   probeTileLayout (pure): "schematic" rows of sites or
           "physical" µm, with the overlap strategy (nudge, lanes,
           shrink, allow), in normalized units over the drawing area:
           the page under the title (figureArea), less a band east of it
           for the legend and room for the scale tile's labels left of
           and under it and for the depth ticks right of it. Every
           position is arithmetic: no TightInset is read, no drawnow
           made.
  Title    the figure's (figureAutoTitle: SPEC.title, else "<id>: <n>
           units at their sites — <event> (<n> epochs)") on a hidden
           titleHost axes; the dataset as its subtitle, and a line
           "<k> of <n> drawn; left out: ..." when PF.left counts any.
  Probe    the probe axes (Tag and role "probeAxes", appdata ProbeAxes
           true) fill the area, x and y 0 to 1, no x axis; the depth
           ticks (L.depthTicks) on the right, labeled "Probe y (µm)".
           With probe.showSites each column a pale body (role
           "probeBody") with a pointed tip, every site a dot (role
           "probeSites", group "included" darker, "excluded" paler: a
           site outside the shanks, channels or depth range kept), "Shank
           k" over each column (role "shankLabels"); with probe.leaders
           (physical) a line from each moved tile's nearest edge to its
           site (role "tileLeaders"). They take no clicks (HitTest off,
           PickableParts none); the tiles' axes are made after the probe
           axes, so they are on top.
  Tiles    tile i at L.box(i, :) of the area; its panels at their
           rects scaled into the tile (figurePlace: no insets, no
           padding, no margin; flush panels stay flush). The tile's label
           goes on its top-left panel (EphysAnalysisConfig.panelOrder).
           One axes per panel (appdata FigurePanel:
           its id; ProbeTile: i; role "axes", or its type's axes role,
           named by panel id as renderFigure's), drawn by the type's draw
           function (figurePanelRegistry) with figureLookFor's LOOK; a
           time panel shows the window. Then stripped: no ticks, tick
           labels, axis labels, panel title or color bar. A panel's own
           box is set last. Each tile's label (role "tileLabels", one
           text per tile, at the top left of its top-left panel, Style.
           FontSize - 2): probe.labels "short" (the observation label's
           first part: the unit, "LFP ch 7"), "full" (its label), "none".
           A tile whose compute was skipped (PF.tiles(i).skip) or whose
           every panel is skipped is one empty axes with a "cannot draw"
           sign (brokenGraphic, role "layerNote") whose message says
           why, on hover (brokenGraphicTips, in an app's panel) and on a
           click; so is the probe axes when no tile has a position. A
           tile without a position is not drawn. The panels'
           notes and overlays and their own legends are not drawn in
           tiles.
  Shared y with probe.sharedY (default), each panel id whose y is a
           value axis -- every type but raster, heatmap, eventTrace,
           waveforms, probemap, corrmap and spectrogram; not a PSTH drawn
           as a heat map, a coherogram, a panel with options.yLimMode
           "fixed", nor a stack (a yyaxis, or a draw function's own
           yExtent: its rows are drawn on each tile's own scale) -- is set
           to one y range on every tile: BatchYLim's range for that id
           (figureBatchYLim; it wins), else the union of the tiles' y
           limits as drawn. So one tile's axes tell every tile's.
  Scale tile with probe.scaleTile (default), the drawn tile lowest on
           the page (leftmost of those) keeps its ticks (tileTicks'
           sizes), color bars, its time panels' x label where
           figureTimeStack puts it ("Time (s)" or the panel's xLabel; a
           panel of another x axis keeps its own), each panel's y name
           (the type's, or the panel's yLabel), in Style.FontSize - 1.
  Legend   one, from the first drawn tile's panels (figureLegendEntries),
           in a band east of the area on a hidden legendHost axes
           (Style.LegendLocation "auto" or "inside": a probe page has no
           legend panel and no room inside a tile; "none": no legend).
  Aesthetics  the design's common rules once over the page; each panel's
           kind rules (figureKindRules, the user's PlotAesthetics.
           userRules of the type, a raster's tickWidth) applied once per
           panel id to every tile's axes of that panel in one call
           (PlotAesthetics.apply takes an array of axes as its target:
           one components pass per panel, not per tile); PlotDesign.
           paint; then the "figure" rules and SPEC.aesthetics over the
           page; the panels' own box; Scale through PlotAesthetics.
           scaleSizes, the root keeping it (drawScale).
  Resize   the canvas keeps what places everything (appdata
           ProbeFigureLayout: L, the panels' rects, the parts) and figureLayout
           chains its SizeChangedFcn as for any figure (appdata
           FigureLayout's layoutFcn): a new size places the probe axes,
           the tiles' axes, the title and the legend again. Nothing is
           redrawn.

  Options: renderFigure's -- Design, UserAesthetics, UserRules, Editable,
  OnRemember, OnGoto, OnAxisEdit, OnSelect, BatchYLim, Reuse, InPlaceOnly,
  Scale -- and DataTips, here false by default ("auto" too: a page of
  tiles gets data tips only when asked with true). Reuse is accepted and
  ignored (every drawing is whole); InPlaceOnly draws nothing (HOW "", H
  []). Editable puts the aesthetics editor on the page (figureEditContext:
  its redraw draws PF again through renderFigure), its right-click menus
  on the probe axes, one tile (the scale tile, else the first drawn), the
  title and the legend only (context.menuRoot: a menu is a web component
  each in a uifigure, and a page of tiles has many parts); an edit made
  there applies to every tile. OnSelect is called
  with a panel's id when any tile's axes of that panel is Ctrl+Clicked
  (or Shift+Clicked), as renderFigure's is.

  H fields
    canvas     what the page is drawn on (TARGET, or the panel made in a
               grid layout)
    title      the title's text; titleHost its hidden axes
    legend     the legend ([] = none)
    probeAxes  the probe axes
    axes       every tile's panel axes, in tile and panel order
    tiles      one per PF.tiles: axes (1 x np, not drawn: no graphics
               object), note (a skipped tile's axes), box (px on the
               canvas, [x y w h]; NaN without a position), observation,
               skipped
    layout     probeTileLayout's L
    how        "drawn"
  Errors: renderProbeFigure:BadTarget, renderProbeFigure:Mismatch (a
  tile's panels are not SPEC's).

  See also renderFigure, probeTileLayout, figureProbeCompute, figurePlace,
  figureArea, figureLayout, PlotAesthetics.
```

</details>

### figureBatchPanels

```matlab
ids = figureBatchPanels(spec)
```

The ids of a figure's panels whose y range is shared by every observation of a run (yLimMode "batch").

Source: [analysis/figureBatchPanels.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureBatchPanels.m)

<details><summary>Help text</summary>

```text
  IDS = figureBatchPanels(SPEC) for a figure spec (EphysAnalysisConfig.
  figureFor, or a Figures entry) is a string row: the panels whose
  options.yLimMode is "batch" (empty: none). A run of the figure
  (EphysAnalysisRunner.run, runSessionFigure; the standalone script)
  measures those panels' y extents over every observation first
  (figureYExtents, figureBatchYLim) and draws them at the union.

  See also figureYExtents, figureBatchYLim, renderFigure.
```

</details>

### figureYExtents

```matlab
E = figureYExtents(F, spec)
```

One computed figure's y extents on its panels with a run's shared range (yLimMode "batch").

Source: [analysis/figureYExtents.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureYExtents.m)

<details><summary>Help text</summary>

```text
  E = figureYExtents(F, SPEC) draws F (EphysAnalysisRunner.computeFigure,
  figureCompute or a figure merged across sessions, figureSessionCompute)
  with SPEC into a hidden figure, as renderFigure draws it (no user
  aesthetics, no editing or data tips: the extents do not depend on
  looks), each "batch" panel on its own range, and reads each one's y
  extent (renderFigure's H.panels(k).yExtent: a stack's reach in its
  values' units, else the axes' y limits MATLAB picked for the data, or
  the type's own, 0 to 1 for an auROC or a coherence). E is a struct row
  (id, lim): one per panel of figureBatchPanels(SPEC), lim [lo hi] or
  [NaN NaN] where the panel drew nothing. A spec without such panels
  draws nothing and gives an empty E.
  The hidden figure is the export page's size (Export.FigureSizeCm is not
  known here: 700 x 800 px), so the axes' automatic limits are the ones
  a page picks.

  See also figureBatchYLim, figureBatchPanels, EphysAnalysisRunner.run.
```

</details>

### figureBatchYLim

```matlab
B = figureBatchYLim(E)
```

The y range every observation of a run shares on each "batch" panel: the union of their extents.

Source: [analysis/figureBatchYLim.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureBatchYLim.m)

<details><summary>Help text</summary>

```text
  B = figureBatchYLim(E) for E, the observations' figureYExtents results
  (a cell array of struct rows, or one struct array of id / lim), is a
  struct row (id, lim, n), one per panel id met: lim [lo hi] the
  smallest lo and largest hi of the finite extents (a flat union widened
  by +/-0.5), n how many observations gave a finite extent (lim [NaN
  NaN], n 0: none did). renderFigure(..., BatchYLim=B) draws each such
  panel at its lim, so every observation of the run is on the one scale;
  figureCaption(..., YShared=n) says so. The scope is what E covers: a
  run's every observation on every dataset of one figure
  (EphysAnalysisRunner.run), a session figure's matched observations
  (runSessionFigure), or the datasets of a standalone script.

  See also figureYExtents, figureBatchPanels, renderFigure, figureCaption.
```

</details>

### sessionTable

```matlab
S = sessionTable(names, keys, opts)
```

One row per dataset of a session figure: who, when, and the label it is drawn with.

Source: [analysis/sessionTable.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/sessionTable.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `names` | `(:,1) string` | *(required)* |  |
| `keys` | `(:,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `NamePattern` | `(1,1) string` | `EphysDataset.DefaultNamePattern` |  |
| `AcqDates` | `(:,1) datetime` | `NaT` |  |
| `Folders` | `(:,1) string` | `""` |  |
| `Tags` | `(:,1) string` | `""` |  |
| `Variables` | `(:,1) cell` | `{}` |  |
| `Index` | `(:,1) double` | `[]` |  |
| `Sort` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  S = sessionTable(NAMES, KEYS, NamePattern=, AcqDates=, Folders=, Tags=, Variables=) has one
  row per dataset (NAMES and KEYS: string vectors of one length), in the
  order given:
    index     Index= (default 1..n): the runner passes its dataset indices
    key       the dataset key (the Data tab's Key column)
    name      the dataset name
    folder    its output folder (Folders=; "" when not given)
    starred   the dataset is starred: its folder's favorites file
              (DatasetFavorites); false without a folder
    tags      the dataset's tags as text (Tags=; TagSet.toText with the
              export delimiter ";", "" when none)
    var_<name> one column per dataset variable (Variables=;
              DatasetVariables.columns), right after tags: a number
              column when every dataset's value is a number, else a
              string column, missing for a dataset without it; the
              label and units are in VariableDescriptions and
              VariableUnits. No such column without Variables=
    subject   the SubjectID token of NamePattern (subjectAndDate), "" when
              unknown
    date      datetime: AcqDates (the recording's own start) where given,
              else the Date and Time tokens of the name
              (EphysDataset.nameIdentity); NaT when unknown
    dateText  "yyyy-MM-dd" ("" when unknown)
    label     "<subject> <dateText>", else the name; made unique with
              " (2)", " (3)" in table order
  Sort=true orders the rows by date (NaT last), then name, before the
  labels are made unique (EphysAnalysisRunner.sessionTable does). The only
  I/O is each folder's favorites file (a dataset's star). AcqDates and
  Folders may be one value for every row. Tags= is the text of each row's
  tags (a string vector, "" for none; one value or one per row), as the
  runner reads them from the manifests (loadAnalysisSource). Variables=
  is a cell with one dataset's variables per row, in the order of NAMES
  (the set, as outputVariables reads it from a manifest; {} for none).

  See also combineSessions, figureSessionCompute, subjectAndDate,
  EphysAnalysisRunner.sessionTable.
```

</details>

### figureSessionObservations

```matlab
T = figureSessionObservations(sources, spec, opts)
```

The observations a session figure is drawn for: matched across several datasets.

Source: [analysis/figureSessionObservations.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureSessionObservations.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sources` | `cell` | *(required)* |  |
| `spec` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Mapping` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  T = figureSessionObservations(SOURCES, SPEC) lists what the session
  figure SPEC (EphysAnalysisConfig.figureFor of a figure whose
  sessions.enabled is true) can be drawn for across the datasets SOURCES
  (a cell {1 x nSessions} of loadAnalysisSource structs, in session
  order: EphysAnalysisRunner.source of each dataset of sessionTable(IDX);
  [] for a session that could not be read), one row each. Each dataset's
  own observations come from figureObservations(SRC, SPEC) (perGroup
  off: a session figure's trial groups follow sessions.trialGroups), and
  are matched across the sessions by SPEC.observe.kind and
  SPEC.sessions.match:
    unit, match "site"     one row per recording channel that has a kept
                           unit in at least sessions.minSessions
                           sessions, labeled "site ch 7  -320 µm"; a
                           session with several units on it draws the
                           first (probe order); unitIds lists them all
    unit, match "mapping"  one row per cell of the mapping file
                           (sessions.mappingFile, readUnitMapping; or
                           Mapping=) held by at least minSessions
                           sessions, labeled with the cell; a session's
                           ids are looked up in its column (its dataset
                           key, SRC.key) among the units it keeps
    channel                one row per recording channel of the observed
                           extract present in at least minSessions
                           sessions (an AUX channel, which has none, by
                           its label), labeled as the first holder's
    dataset                one row, labeled "<n> sessions"
  Rows follow the first session's probe order, then the channels or
  cells the later sessions add (mapping: the file's order).

  T columns: those of figureObservations (kind, label, unitId (NaN but
  for one session), channel, column, shank, depth, meta (the first
  holder's row), group NaN, groupLabel "", starred: starred on any of
  its sessions -- for a site, any of the units on it), plus
    nSessions  how many sessions hold it
    unitIds    {1 x 1} cell holding a 1 x nSessions cell: each session's
               unit id(s) on it ([] = none; channels and the dataset: [])
    perSession {1 x 1} cell holding a table of nSessions rows, the
               figureObservations row each session draws (column present
               false, kind "", where it has none):
               figureSessionCompute passes row k to figureCompute for
               session k
  A session without the observed source gives no row and holds none.
  With SPEC.observe.starred ("Starred only") the matching is done on
  every observation, starred or not, and then only the rows starred on
  at least one of their sessions are kept, each still drawn on every
  session that holds it: a unit starred on day 1 is followed to day 2
  without being starred there too.

  Options
    Mapping  match "mapping": the unit-mapping table (default: read from
             sessions.mappingFile); its columns are named by dataset key

  Errors: figureSessionObservations:Mapping (match "mapping" with no
  readable mapping file).

  See also figureObservations, figureSessionCompute, readUnitMapping,
  EphysAnalysisRunner.computeSessionFigure.
```

</details>

### figureSessionSkipReason

```matlab
reason = figureSessionSkipReason(spec, reasons, opts)
```

Why a session figure cannot be drawn across the sessions ("" = it can).

Source: [analysis/figureSessionSkipReason.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureSessionSkipReason.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `spec` | `(1,1) struct` | *(required)* |  |
| `reasons` | `(1,:) string` | `string.empty(1, 0)` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Labels` | `(1,:) string` | `string.empty(1, 0)` |  |

<details><summary>Help text</summary>

```text
  REASON = figureSessionSkipReason(SPEC, REASONS, Labels=L) checks the
  figure SPEC (EphysAnalysisConfig.figureFor) against REASONS, each
  session's figureSkipReason for it ("" = that session can draw it;
  "cannot read ..." for a dataset that cannot be read), and gives the
  first that applies:
    "disabled"
    "not a session figure" (sessions.enabled is false: it is drawn per
                 dataset)
    "<type> panels are not merged across sessions" (a panel type in
                 EphysAnalysisConfig.FigureSessionUnmerged, named as
                 panelTypeWords names it: "probe map panels ...")
    "an auROC baseline is not merged across sessions"
    "no mapping file" / "mapping file not found: F" (a unit observation
                 with match "mapping")
    "fewer than N session(s) can draw it (<label>: <reason>; ...)"
                 N = max(1, sessions.minSessions), the sessions' own
                 reasons listed with their labels L (default "session <k>")
  A session figure that passes may still draw nothing when it runs (no
  unit, site or cell matched across enough sessions).

  See also figureSkipReason, EphysAnalysisRunner.plan,
  figureSessionCompute.
```

</details>

### figureSessionSpec

```matlab
s = figureSessionSpec(spec)
```

A session figure's spec as it is computed and drawn: the sessions' rules on trial groups.

Source: [analysis/figureSessionSpec.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureSessionSpec.m)

<details><summary>Help text</summary>

```text
  S = figureSessionSpec(SPEC) for a figure spec (EphysAnalysisConfig.
  figureFor) with a sessions block is SPEC with
    observe.perGroup off (the trial groups follow sessions.trialGroups)
    trialGroups "pool"     the figure's and every panel's
                           selection.groupBy cleared, a tuning panel's
                           seriesParam "" (the sessions are the series)
    trialGroups "combine"  a PSTH panel's histStyle "line" (sessions x
                           trial groups are told apart by line style)
  figureSessionCompute computes each session's figure with it and
  renderFigure draws a merged figure (F.nSessions) with it, so the
  runner, the app and the standalone script pass the figure's own spec.
  It changes nothing a second time (idempotent).

  See also figureSessionCompute, EphysAnalysisConfig.figureFor.
```

</details>

### figureSessionCompute

```matlab
[res, sessions, Fs] = figureSessionCompute(sources, sessions, spec, opts)
```

Compute a session figure for one matched observation: per session, then each layer merged.

Source: [analysis/figureSessionCompute.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureSessionCompute.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sources` | `cell` | *(required)* |  |
| `sessions` | `table` | *(required)* |  |
| `spec` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Observation` |  | `[]` |  |
| `Check` |  | `[]` |  |
| `Mapping` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  [RES, SESSIONS, FS] = figureSessionCompute(SOURCES, SESSIONS, SPEC,
  Observation=OBS, Check=CHK) draws the session figure SPEC
  (EphysAnalysisConfig.figureFor of a figure with sessions.enabled)
  across the datasets SOURCES (a cell {1 x n} of loadAnalysisSource
  structs, [] where one could not be read) of the sessions SESSIONS
  (sessionTable rows, same order) for OBS, one row of
  figureSessionObservations(SOURCES, SPEC) (default: its first row):
    the session spec   SPEC with the sessions' rules (figureSessionSpec):
                       observe.perGroup off; trialGroups "pool" clears
                       the figure's and every panel's selection.groupBy
                       and a tuning panel's seriesParam (the sessions are
                       the series); "combine" draws PSTH bars as lines
    per session k      figureCompute(SOURCES{k}, that spec,
                       Observation=OBS.perSession{1}(k, :), Latency=false) where the
                       session holds the observation (a session without
                       it, or one figureCompute skips, is "skipped" with
                       the reason; an error is "error"); FS{k} its F
    per facet and trial group (sessions.facet "none"
                       | "subject"; trialGroups "each": a figure per
                       trial group label, in first-seen order, at most
                       selection.maxGroups), each panel's layers merged
                       across the facet's sessions: combineSessions(RS,
                       SESSIONS, Series=, Error=, ShowMembers=,
                       MinSessions=sessions.minSessions, ColorOrder=,
                       Group=, TrialGroups=, Kind=) with sessions.* and
                       Kind "heatmap" for a
                       heat map panel. A layer that holds one unit or
                       channel in every session (the observed one, a
                       line's events as a train) is merged into one tile
                       (Match "mapping" on a one-row mapping), a layer of
                       several (fixed units) pools them (Match "pool"),
                       a signal's channels match by recording channel.
                       A layer's aggregate "mean" is taken again over the
                       merged tiles (figureLayerMean). An event-trace
                       layer holds every session's epochs, as a raster
                       does, each in its series. A trial panel's layers
                       (trialDist, trialHist, trialScatter) hold every
                       session's per-trial values, each in its series
                       (no tiles); then trialPanelStats runs again over
                       the panel's merged layers: the categories, series
                       and tests are over every session's values, and
                       the "session" grouping has the sessions
                       (R.sessions) as its levels. trialPanelStats thus
                       runs twice for a session figure (per session in
                       computeTrialPanel, then here); keep both
  Not merged, with the reason as the layer's (or panel's) skip: events
  drawn as marks ("event marks are not drawn across sessions"), the
  rings of a waveforms panel's probe layout, a heat map of trials, and
  the panel types combineSessions cannot merge
  (EphysAnalysisConfig.FigureSessionUnmerged: probe map, unit
  correlation, spectrum, spectrogram, coherence). A merge that fails
  (combineSessions:TooFew, :Bins, ...) skips that layer with its message.
  The figure's first-spike latencies and response onsets are taken once,
  on the merged rows (figureLatencies: F.latency, each layer's R.latency
  and R.onset), not per session.

  RES  struct array, one per figure: facet ("all" or the subject), group
       ("" or the trial group), label ("all", the subject, or "<facet> /
       <group>"), F (the merged figure, [] when not made), status ("done"
       | "skipped" | "error"), message. F is shaped as figureCompute's
       (renderFigure draws it as it draws one dataset's), with
         panels(k).layers(j).R  the merged result (R.sessions,
                    R.sessionSeries, R.members, R.groups = the series)
         panels(k).groups / epochs  its first merged layer's
         groups, epochs  the first merged layer's on the figure's
                    selection (the series; the epochs of every session)
         observation  OBS as a struct (figureCompute's fields; a trial
                    group's figure: groupLabel the group)
         sessions   the facet's SESSIONS rows with status / message /
                    nEpochs as the first merged layer's R.sessions says:
                    a session computed but without the trial group (or
                    the observation) is "missing", nEpochs counts the
                    group's epochs only
         nSessions  how many of them were merged (status "done"); a
                    figure merged from fewer than sessions.minSessions
                    (or with no layer merged: mergeWhy says why) is
                    "skipped" in RES
         sessionSeries  the first merged layer's (mode, error, match, ...)
         dataset    "3 sessions (SYNTH-01)" (combineSessions' subtitle)
         perSession the facet's session indices into SESSIONS
  SESSIONS  gains status ("done" | "skipped" | "error") and message.
  FS        {1 x n}: each session's figureCompute result ([] where none).

  Options
    Observation  a figureSessionObservations row ([] = the first)
    Check        a checkpoint ([] = none), called between sessions and
                 passed into figureCompute
    Mapping      sessions.match "mapping": the unit mapping (passed to
                 figureSessionObservations when OBS is not given)

  Pure: no runner, no graphics. EphysAnalysisRunner.computeSessionFigure
  and EphysAnalysisScript.standalone call it alike. Errors:
  EphysAnalysisRunner:NoObservation (no OBS and none matched),
  EphysAnalysisRunner:Canceled from CHK.

  See also figureSessionObservations, figureCompute, combineSessions,
  renderFigure, EphysAnalysisRunner.runSessionFigure.
```

</details>

### combineSessions

```matlab
R = combineSessions(Rs, sessions, opts)
```

Merge one layer's per-session results into one result of the same kind.

Source: [analysis/combineSessions.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/combineSessions.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `Rs` | `cell` | *(required)* |  |
| `sessions` | `table` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Series` | `(1,1) string` | `"session"` | `mustBeMember(opts.Series, ["session" "subject" "all"])` |
| `Match` | `(1,1) string` | `"pool"` | `mustBeMember(opts.Match, ["pool" "site" "mapping"])` |
| `Mapping` |  | `[]` |  |
| `Error` | `(1,1) string` | `"sem"` | `mustBeMember(opts.Error, ["sem" "sd" "ci95" "none"])` |
| `ShowMembers` | `(1,1) logical` | `false` |  |
| `MinSessions` | `(1,1) double` | `1` | `mustBePositive, mustBeInteger` |
| `ColorOrder` | `(1,1) string` | `"palette"` | `mustBeMember(opts.ColorOrder, ["palette" "sequential"])` |
| `Group` |  | `0` |  |
| `TrialGroups` | `(1,1) string` | `"pool"` | `mustBeMember(opts.TrialGroups, ["pool" "each" "combine"])` |
| `Kind` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  R = combineSessions(RS, SESSIONS, Name=Value) merges the results RS (a
  cell {1 x nSessions} of compute-function results (a figure layer's) of one
  kind, made with the same effective spec; [] = that session has none)
  of the sessions SESSIONS (sessionTable rows, in the same order) into
  one result R of the same kind. The series (sessions, subjects or all
  sessions) are R.groups and the matched tiles (units, sites, cells or
  channels) are R's units / channels, so every renderer draws R as it
  draws one session's result. Nothing is computed from spike or event
  times: epochs are renumbered and concatenated, arrays are copied,
  averaged or summed. Pure: no I/O, no graphics.

  Options
    Series       "session" (default; one series per session) | "subject"
                 (one per subject, its sessions averaged) | "all" (one,
                 every session averaged)
    Match        spike results: how units are matched across sessions
                 into tiles. "pool" (default): every session-unit is its
                 own tile; "site": one tile per recording channel, a
                 session's units on it averaged; "mapping": one tile per
                 row of Mapping. Signal results match channels by
                 recording channel; heatmap and waveforms results always
                 pool; eventTrace and the trial kinds (trialDist,
                 trialHist, trialScatter) have no tiles
    Mapping      Match "mapping": a table with a column "cell" (the tile
                 names) and one column per session key (SESSIONS.key,
                 names kept as they are) holding that session's unit
                 id(s): a number, or text such as "3 7" (two units,
                 averaged); missing / empty / NaN = no unit there
    Error        Series subject / all: the band across sessions, "sem"
                 (default) | "sd" | "ci95" (t quantile, tinv, from the
                 Statistics and Machine Learning Toolbox; 1.96 x SEM
                 without it) | "none"
    ShowMembers  Series subject / all: keep each member session's values
                 (R.members) to draw faintly under its summary
    MinSessions  site / mapping / signal channels: a tile is kept only
                 when at least this many sessions have data on it; other
                 matchings (and eventTrace, the trial kinds): at least this many sessions
                 must have a result (default 1)
    ColorOrder   "palette" (default; groupColors(1:n, false)) |
                 "sequential" (groupColors(1:n, true): in table order,
                 i.e. by date; a design's sequential map follows,
                 isOrdinalGroups)
    Group        0 (default): each result must hold one trial group
                 (combineSessions:Groups otherwise); a label: that trial
                 group, matched by R.groups.label (not by index), is
                 sliced from each result (sliceGroup: every epoch-indexed
                 field follows); a session without it counts as missing
    TrialGroups  "pool" (default) | "each" (the caller passes Group= per
                 group; a heatmap keeps every group as its tiles) |
                 "combine" (every trial group kept: a series per session
                 (or subject / all) and trial group, labeled
                 "<series> · <group>", colored by the session, line style
                 by the group)
    Kind         the plot kind ("" = RS' spec.kind, else R.kind): a
                 heatmap's results are psth / evoked results

  Output contract (every kind)
    kind, units, params, measure   from the first result (a merged
                 heatmap keeps "psth" or "evoked")
    groups       table, one row per series (nS rows): index (1..nS),
                 label (session labels | subject ids ("(no subject)" for
                 "") | "All sessions" | "<series> · <trial group>" for
                 combine | a heatmap's trial-group labels), color [nS x 3]
                 (palette groupColors((1:nB)', false), sequential
                 groupColors((1:nB)', true), [0.15 0.15 0.15] for one
                 series; nB = the number of session / subject / all
                 series; combine: the color of its session series; a
                 heatmap's groups: the first session's group colors), n
                 (epochs; waveforms: units), nSessions (sessions in it),
                 nTrials (summed over its members; NaN when the results
                 have none), and for combine lineStyle ("-" "--" ":" "-."
                 cycling by trial group), group (the trial group's label)
                 and base (the index of its session / subject / all
                 series: color the series by base, not by row)
    sessions     SESSIONS plus series (the base series of the session, NaN
                 when it has no result), status ("done" | "missing"; a
                 status SESSIONS already holds is kept for a session
                 without a result), nItems (units or channels of its
                 result; the trial kinds: its values; 0 when
                 missing) and nEpochs (rows of its epochs, after Group
                 slicing; the trial kinds: its trials with a value; 0
                 when missing)
    sessionSeries  struct (named so, not "series", which tuning results
                 hold as their series labels): mode (the
                 series used: "all" for a heatmap,
                 "session" for waveforms), error (Error), errorNote ("95%
                 CI, t" | "1.96 × SEM" for ci95 across sessions, else ""),
                 match (the matching used: "pool" | "site" | "mapping" |
                 "channel" (signals) | "none" (eventTrace, the trial kinds)), minSessions,
                 group (Group's label, "" for none), trialGroups
    epochs       vertcat of each session's epochs (session order) with
                 epoch renumbered 1..N and new columns session (the row of
                 R.sessions) and sessionKey; trial stays the session's own
                 trial row; groupIndex / group the session's own trial
                 group; trial columns are unioned (a column a session
                 lacks is NaN / ""). UserData: the first session's, with
                 nEvents, nDroppedNoValue, nDroppedNoSequence,
                 nDroppedNoStop, nDroppedEdge, nDroppedArtifact, nTrials
                 and nTrialsSelected summed, sessions (the count with a
                 result) and dataset (R.dataset). A waveforms result and
                 the trial kinds have epochs []. Tuning keeps every epoch
                 of each session even when Group slices its series
    tiles        struct: match, key [nT x 1] ("<sessionKey>|<unitId>" for
                 pool, "ch<channel>" for site and signals, the cell for
                 mapping, "all" for eventTrace and the trial kinds), units {nT x nSessions} (row
                 indices into each session's meta, i.e. its result's
                 unit / channel columns; [] where the session has none
                 there), nUnits [nT x nSessions], labels and meta (as R's),
                 channel (site / signals / mapping: each tile's recording
                 channel; pool: empty)
    labels, meta one row per tile (eventTrace, trial kinds: none). labels: pool
                 "<label before its first _> · <session label>" (e.g. "su12
                 · SYNTH-01 2026-09-08"); site the channel name, else
                 "ch<channel>"; mapping the cell; signals the first
                 holder's channel label. meta: pool, each session's meta
                 rows stacked (variables unioned) with a session column
                 (the row of R.sessions) and the full label; site /
                 mapping / signals, the row of the first session holding
                 the tile (its first unit), label replaced, plus
                 nSessions and nUnits (and cell for mapping; unitId NaN
                 for site)
    members      only with ShowMembers and series subject / all (psth,
                 evoked, tuning): series [nM x 1] (the series of each
                 member), session (its row of R.sessions), group (its
                 trial group label), label (the session label; combine:
                 "<session> · <group>"), and rate (psth) / mean (evoked,
                 tuning) [nRows x nT x nM], the member's own values (NaN
                 where it has no data on the tile)
    dataset      the subtitle: "3 sessions (SYNTH-01)", "5 sessions, 2
                 subjects" or "3 sessions" (+ ", <group>" with Group)
    spec         the first result's spec
    err          type (series session: the results' own type, over
                 "epochs", their nBoot; series subject / all: "sem" |
                 "std" | "ci95" | "none", over "sessions", nBoot NaN), lo,
                 hi (the band's edges, shaped like the mean)
  NaN rules: a series has NaN on a tile where none of its member sessions
  has data there (pool: every series but the tile's own session's); the
  across-session mean ignores NaN; its band is NaN where fewer than two
  sessions have a value; a site's units are averaged with their SEM
  (and the band's half widths) combined as sqrt(sum(sem.^2)) / k.

  Per kind (nB bins / samples / levels, nT tiles, nS series, nE epochs)
    psth / raster  t, edges, window (from the first; the bins must agree,
                 combineSessions:Bins); rate / sem / count [nB x nT x nS]
                 (series session: copies of each session's own; subject /
                 all: the mean over member sessions and the across-session
                 half width; count summed); rateUnsmoothed [nB x nT x
                 nS] (as rate's mean, when every result has it: a PSTH
                 panel's smoothed line); nEpochs, n [nS x 1];
                 raster (1 x nT: times, epoch (rows of R.epochs), group
                 (the epoch's series); site: the units' spikes pooled);
                 epochGroup [nE x 1] (the series of each epoch),
                 epochStop [nE x 1]; stopMean [nS x 1] (over the series'
                 epochs); baselineRate / baselineSD [nT x nS] (mean over
                 the members); rasterEvents (by label: epoch offset, t
                 concatenated) and rasterSortEvent (label, t [nE x 1],
                 NaN for a session without) when any session has them;
                 waveforms (pool: per tile, concatenated; dropped for site
                 / mapping); auroc []; aux is not merged
    evoked       t, fs, sampleOffsets, onsetRule (the time base must
                 agree, combineSessions:TimeBase; no resampling); channels
                 [nT x 1] (recording channels: meta.channel); mean / sem
                 [nTime x nT x nS] as psth's rate / sem; nEpochs, n [nS];
                 keptEpochs (rows of R.epochs); data []; droppedEdge,
                 droppedNonFinite summed; labels / channelLabels
    rate         series session: rate / count / rawRate / baseline
                 [nE x nT] (NaN where the epoch's session has no unit on
                 the tile; a site's units averaged, their counts summed),
                 duration [nE x 1], epochIndex (rows of R.epochs),
                 groupIndex (the epoch's series), rowsAre "epochs";
                 series subject / all: one row per member session (and
                 trial group): rate / rawRate = its meanRate, count its
                 spikes summed over its epochs, baseline its baselineRate,
                 duration NaN, epochIndex its row of R.sessions,
                 groupIndex its series, rowsAre "sessions". Either way
                 meanRate / sem / median / baselineRate [nT x nS] (subject
                 / all: mean, across-session half width, median over the
                 members' means, mean)
    tuning       x (the union of every session's levels, sorted; numeric
                 or text in all, combineSessions:MixedLevels), xIsNumeric,
                 mean / sem [nX x nT x nS], n [nX x nS] (epochs, summed),
                 series / seriesValues (the series labels), seriesParam
                 ("session" | "subject" | ""; combine: "<that>, <the base
                 plot's seriesParam>"), param
    heatmap      (Kind "heatmap") a psth result: pool matching and one
                 series ("All sessions"; with TrialGroups "each" or
                 "combine" the trial groups, by label, are the series, so
                 the base plot's groups are its tiles); rows are the
                 session-units in session order (meta.session). An
                 evoked result: the evoked merge, channels averaged over
                 the sessions, the same series
    waveforms    pool only: meta stacked with session, waveforms
                 concatenated (timeMs, mean, spikes, from, units, total
                 per tile; note joined), n = nT, probe from the first;
                 groups = the sessions (series session), so meta.session
                 picks a tile's color
    eventTrace   no tiles (match "none"): line, label from
                 the first; every session's intervals (epoch offset to
                 rows of R.epochs, on, off) and epochs (window [nE x 2],
                 epochStop, rasterSortEvent as psth's) concatenated,
                 nEpochs their count, epochGroup [nE x 1] each epoch's
                 series; nothing averaged
    trialDist, trialHist, trialScatter   no tiles (match "none"):
                 values (computeTrialPanel's table) of every session
                 stacked (columns unioned), with session (the row of
                 R.sessions), sessionKey, layer kept, and group the
                 merged series of the value's (session, trial group):
                 the session's series (pool), the group's own (Group:
                 the sliced group, each), "<session> · <group>"
                 (combine); 0 for a value in no trial group. kind,
                 measure, label, unit, xMeasure, xLabel, xUnit,
                 options, params from the first; groupIndex =
                 values.group; n = height(values); drops summed field
                 by field, plus nNoSeries (values in no series).
                 categories, series and stats are left out:
                 figureSessionCompute runs trialPanelStats again over
                 the merged values (the "session" grouping reads
                 R.sessions)

  Errors: combineSessions:Kind (results of different kinds),
  combineSessions:Bins (PSTH bins differ), combineSessions:TimeBase
  (evoked t / fs differ), combineSessions:MixedLevels (a tuning
  x numeric in some sessions, text in others), combineSessions:Mapping
  (no Mapping, no cell column, or no column for a session key),
  combineSessions:TooFew (no session has a result, or no tile reaches
  MinSessions), combineSessions:Groups (several trial groups and no
  Group), combineSessions:Auroc (an auROC result), combineSessions:Size
  (SESSIONS and RS differ in length).

  See also figureSessionCompute, sessionTable, EphysAnalysisRunner.computeSessionFigure,
  populationAnalysis.
```

</details>

### writeAnalysisData

```matlab
file = writeAnalysisData(file, S, opts)
```

Save a data struct (a session figure's: EphysAnalysisRunner.runSessionFigure) as a .mat file.

Source: [analysis/writeAnalysisData.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/writeAnalysisData.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |
| `S` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `MatVersion` | `(1,1) string` | `"-v7.3"` | `mustBeMember(opts.MatVersion, ["-v7.3" "-v7"])` |
| `Overwrite` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  FILE = writeAnalysisData(FILE, S, MatVersion="-v7.3", Overwrite=false)
  writes the fields of S as the variables of the MAT-file FILE (".mat" is
  added when FILE has no extension), so load(FILE) gives S's fields back
  and S = load(FILE) the struct: for a session figure's data the
  variables schema, figure, spec, sessions, observations, results,
  perSession, config, created and values (the trial panels' per-trial
  table of every merged figure, TrialDataExport.resultsTable; empty
  without trial panels). EphysDataset.saveAtomically writes it:
  to "~<name>.partial.mat" next to FILE, checked (no save warning, every
  field present) and then renamed, so a failed or canceled save never
  leaves a complete-looking file. The folder is made when it is not
  there. Returns the file name written.

  Options
    MatVersion  "-v7.3" (default; HDF5, no 2 GB limit, h5read-able) or
                "-v7"
    Overwrite   false (default): writeAnalysisData:Exists when FILE is
                there; true: replace it

  See also EphysAnalysisRunner.runSessionFigure, EphysDataset.saveAtomically.
```

</details>

### figureSettingParts

```matlab
T = figureSettingParts()
```

The parts of a figure's settings that copy from one figure to others: the top of the Copy figure settings tree.

Source: [analysis/figureSettingParts.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureSettingParts.m)

<details><summary>Help text</summary>

```text
  T = figureSettingParts() has one row per part, in the figure editor's
  order (figureSettingItems lists each part's settings, copyFigureSettings
  copies them):
    Part         "observe", "alignment", "latency", "arrangement",
                 "panel", "style", "looks", "sessions" or "probe"
    Label        name shown in the app
    Description  one line
  A figure's id (and autoId), title and enabled are never copied.

  See also figureSettingItems, copyFigureSettings.
```

</details>

### figureSettingItems

```matlab
T = figureSettingItems(fig)
```

Every setting of a figure that copies to other figures (or into a design), one by one.

Source: [analysis/figureSettingItems.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureSettingItems.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `fig` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  T = figureSettingItems(FIG), FIG a figure (a Figures entry), has one
  row per setting, grouped under figureSettingParts' parts in the
  editor's order (the Copy figure settings window's tree):
    Key      unique: "<part>.<name>" ("observe.data", "style.LineWidth",
             "arrangement.panels", "looks.2"), a panel's
             "panel.<panel id>.<name>" ("panel.psth_1.options.yLim")
    Part     figureSettingParts' Part
    Groups   the tree's levels between the part and the setting (a
             string row): a Style group ("Colors"), or the panel
             ("psth_1  (PSTH)") and its group ("Axes and limits")
    Label    name shown in the app
    Value    FIG's value, as text
    Scope    "figure" (Paths from the figure), "panel" (Paths from the
             panel Index) or "looks" (the rule Index of FIG.aesthetics)
    Index    the panel's index (Scope "panel"), the rule's (Scope
             "looks"); else 0
    Paths    the fields it copies, from the figure or the panel (a
             string row): "style.FontSize", "options.yLim", "ref"
    Generic  the setting whatever the figure: a panel's
             "panel:<type>.<name>", every look "looks", else the Key (the
             window remembers ticks by it)
    Design   true when it goes into a plot design too
             (figureLookToDesign): the group colors (but "lines"), the
             heat colors (when set) and each remembered look
  Observations: each field of observe. Alignment: ref, window,
  selection. First-spike latency: each field of the latency block (the
  baseline window with the baseline). Arrangement: "panels" (every
  panel, its place on the page with it: "3 panels: raster, psth,
  continuous"), "layout" (what the panels' boxes mean and the padding
  between them, layout.boxesMean and layout.padding) and "page" (the
  figure's page size, figureExportSize). Panel settings, per panel:
  Axes and limits (box, axis sides, what the axes show, yLimMode, yLim, cLim, yTicks,
  scale, a spectrogram's freqScale, a trial panel's xScale, yScale and xLim), Colors and lines,
  Display and stacks, Marks and insets (first spike, latency box, onset
  line, waveform, a trial panel's summary mark, counts and tests), Data
  and analysis (every other option),
  Alignment and note (its own event reference / window / selection,
  its note's look but not its text; its place goes with the panels).
  Style: the Style fields a figure draws with, grouped (Lines,
  Colors, Text and legend, Marks, Sorting and labels; Other
  for a field not named here), not YLim, XLim, CLim, MaxTiles,
  TileSpacing and StackSpacing (a figure does not use them). Remembered
  looks: each rule. Across sessions: each field (the dataset keys with
  the datasets, the mapping file with the matching). On the probe: each
  field of the probe block.

  See also figureSettingParts, copyFigureSettings, figureLookToDesign.
```

</details>

### figureRoleSettings

```matlab
keys = figureRoleSettings(role)
```

The figure editor's settings that control a drawn part, most likely first.

Source: [analysis/figureRoleSettings.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureRoleSettings.m)

<details><summary>Help text</summary>

```text
  KEYS = figureRoleSettings(ROLE) names, for a part's role (the roles of
  PlotAesthetics.roles), the figure editor's rows that decide how it
  looks or whether it is drawn, as a string row. A key is a formRow key
  of buildFiguresTab ("errorType", "fontSize"), or "@" and a section's name
  ("@style") for a part with no row of its own. The right-click menu's
  "Go to setting" goes to the first one the figure shows for the panel
  (EphysFigGenApp.gotoFigureSetting), the next when a row is hidden
  (an option of another panel type). A role with no entry gives "@style"
  (the Style section).

  See also PlotAesthetics.roles, EphysFigGenApp.gotoFigureSetting.
```

</details>

### copyFigureSettings

```matlab
[F, changed, copied] = copyFigureSettings(F, D, from, to, keys)
```

Give figures TO the settings KEYS of figure FROM, setting by setting.

Source: [analysis/copyFigureSettings.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/copyFigureSettings.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `F` | `struct` | *(required)* |  |
| `D` | `(1,1) struct` | *(required)* |  |
| `from` | `(1,1) double` | *(required)* | `mustBeInteger` |
| `to` | `(1,:) double` | *(required)* | `mustBeInteger` |
| `keys` | `string` | `string(missing)` |  |

<details><summary>Help text</summary>

```text
  [F, CHANGED, COPIED] = copyFigureSettings(F, D, FROM, TO, KEYS), F the
  figures (Config.Figures), D the Defaults, FROM the index of the figure
  copied from and TO the indices of the figures copied onto (FROM among
  them is left out), copies FROM's settings KEYS (figureSettingItems'
  Keys; a part's name, "panel.<panel id>" or any key's start before a
  dot names every setting under it; default: every setting) onto each
  figure of TO. The rest of each figure stays as it is, its id (an
  automatic one follows once the figures are stored in a config, which
  normalizes them too), title and enabled always. CHANGED are the
  indices of the figures that changed (one that had every value already
  did not), COPIED the keys copied (in figureSettingItems' order).

  The copy is Apply to figures' (EphysAnalysisConfig.changeTargets,
  applyChanges), so a field of an alignment a figure or panel uses but
  does not have of its own becomes its own first:
  - the figure's settings, in one go; "arrangement.panels" gives every
    panel as it is, its place on the page (rect) and id included, and
    "arrangement.layout" what the boxes mean and the padding
  - the remembered looks picked are added to each figure's own
    (PlotAesthetics.mergeRules: each replaces the rules it covers); a
    look of one panel keeps its panel's id, so it reaches the panel of
    that id in the figure copied onto (none: it shows on nothing there)
  - then each panel setting goes to the panels of each figure (after the
    panels, when copied) that take it: an option the panel has and its
    type takes (EphysAnalysisConfig.panelTakes). A panel takes them from
    the panel of FROM with its id and type, else the first of its type,
    else from the first panel of FROM that gives it a setting
  Error: copyFigureSettings:BadSetting (an unknown key),
  copyFigureSettings:BadFigure (an index out of range).

  See also figureSettingItems, figureSettingParts, figureLookToDesign,
  EphysAnalysisConfig.changeTargets, EphysAnalysisConfig.applyChanges.
```

</details>

### figureLookToDesign

```matlab
[D, copied] = figureLookToDesign(D, fig, keys)
```

Give plot design D the look settings KEYS of figure FIG.

Source: [analysis/figureLookToDesign.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureLookToDesign.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `D` | `(1,1) struct` | *(required)* |  |
| `fig` | `(1,1) struct` | *(required)* |  |
| `keys` | `string` | `string(missing)` |  |

<details><summary>Help text</summary>

```text
  [D, COPIED] = figureLookToDesign(D, FIG, KEYS), D a design
  (PlotDesign.load, PlotDesign.none), FIG a figure (a Figures entry),
  copies FIG's settings KEYS that a design holds (figureSettingItems'
  rows with Design true; KEYS as copyFigureSettings takes them, a part's
  name too; default: every one) into D:
    style.Colormap      a colormap function's name ("turbo"): the
                        sequential colors (that name) and a palette of 7
                        colors sampled from it; one color ("black",
                        "#1f77b4"): the single color and a palette of it.
                        "lines" (the design's own colors) is not offered
    style.HeatColormap  the heat colors (heat map, probe map); blank (the
                        design's) is not offered
    looks.<n>           each remembered look picked, added to the
                        design's common rules (PlotAesthetics.mergeRules:
                        it replaces the rules it covers); a look of one
                        panel goes in for every panel (a design names none)
  COPIED are the keys copied. A key FIG has that a design does not hold
  (a panel's option, the font size) is left out; an unknown key raises
  figureLookToDesign:BadSetting. D is not saved (PlotDesign.save).

  See also figureSettingItems, copyFigureSettings, PlotDesign.
```

</details>

### figureExportSize

```matlab
sz = figureExportSize(exportSection, F, spec)
```

The page a figure is exported on: [width height] in cm.

Source: [analysis/figureExportSize.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureExportSize.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `exportSection` |  | `struct()` |  |
| `F` |  | `[]` |  |
| `spec` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  SZ = figureExportSize(EXPORT, F, SPEC) for a figure of the Figures
  section (SPEC from figureFor, with panels; F from figureCompute, F.kind
  "figure", or [] when only SPEC is at hand) and EXPORT, the Export
  section of an EphysAnalysisConfig (or any struct with FigureSizeCm and
  Dpi; the defaults [18 12] cm and 150 dpi where it has none):
    SPEC.size.source "export" (the default)  EXPORT.FigureSizeCm as it
        is: the panels' rects are parts of the page, however many there
        are
    SPEC.size.source "own"   SPEC.size.width x height as they are, in
        SPEC.size.units: "px" (pixels of the exported PNG, so inches at
        EXPORT.Dpi), "in" or "cm"
  A probe figure's page (F from figureProbeCompute, F.kind
  "probeFigure") with SPEC.size.source "export" is FigureSizeCm(1) wide
  and max(FigureSizeCm(2), min(80, 2 + nRows * nLevels * 1.5)) cm
  tall, nRows the rows of its tiles (probeTileLayout(F, SPEC.probe);
  0 without a tile) and nLevels the panels' levels in a tile (the
  distinct top edges of their rects, to 0.01 of the page): 1.5 cm a
  panel level of each row of tiles, 2 cm for the title, at most 80 cm.
  SPEC is F.spec when not given.
  newExportFigure sizes the export page with it, and the Figures tab
  draws the preview at the same shape (the aspect ratio of SZ).

  See also newExportFigure, figureSizePresets, figureSizeParse, figureSizeConvert.
```

</details>

### figureSizePresets

```matlab
T = figureSizePresets()
```

The suggested page sizes of the Figures tab's Size drop-down.

Source: [analysis/figureSizePresets.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureSizePresets.m)

<details><summary>Help text</summary>

```text
  T = figureSizePresets() has one row per suggestion, in the drop-down's
  order:
    Label    the text the drop-down shows (and takes back)
    Width    the page's width in Units (NaN: no size of its own)
    Height   its height
    Units    "px" (pixels of the exported PNG, at the Export dpi), "in"
             or "cm"; "" for the two rows without a size
  "Export tab size" is a figure's size.source "export" (the Export tab's
  Width and Height); "Fit preview" takes the shape and size of the
  preview area as it is (the app fills Width and Height in). The others
  are own sizes: 700 x 800 px is the page the shared y range of a run
  is measured on (figureYExtents), the journal columns are the common
  single, 1.5 and double column widths, and the slide is 16:9.

  See also figureSizeParse, figureExportSize.
```

</details>

### figureSizeParse

```matlab
[sz, ok] = figureSizeParse(txt, units)
```

A page size typed or picked: "6 x 4 in", "1200x800 px", "15 x 10", a suggestion's label.

Source: [analysis/figureSizeParse.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureSizeParse.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `txt` | `(1,1) string` | *(required)* |  |
| `units` | `(1,1) string` | `"cm"` |  |

<details><summary>Help text</summary>

```text
  [SZ, OK] = figureSizeParse(TXT, UNITS) reads TXT as the Figures tab's
  Size drop-down takes it: one of figureSizePresets' labels (a size of
  its own), else "<width> x <height> [unit]" -- the separator x, X, the
  multiplication sign or *, the unit px, in (inch, inches, "), cm or mm
  (kept in cm), UNITS (default "cm") when none is typed. SZ is a struct
  of width, height and units ("px", "in" or "cm"), OK true; for text it
  cannot read SZ is [] and OK false. The labels "Export tab size" and
  "Fit preview" have no size of their own: not read here (OK false).

  See also figureSizePresets, figureSizeText, figureExportSize.
```

</details>

### figureSizeText

```matlab
txt = figureSizeText(width, height, units)
```

A page size as the Size drop-down shows it: "7 x 4.5 in".

Source: [analysis/figureSizeText.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureSizeText.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `width` | `(1,1) double` | *(required)* |  |
| `height` | `(1,1) double` | *(required)* |  |
| `units` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  TXT = figureSizeText(WIDTH, HEIGHT, UNITS) is a figureSizePresets label
  when an own size matches one (a row with a size), else the numbers to
  four significant digits and the units ("px", "in" or "cm").
  figureSizeParse reads it back.

  See also figureSizeParse, figureSizePresets.
```

</details>

### figureSizeConvert

```matlab
v = figureSizeConvert(v, from, to, dpi)
```

Page lengths from one unit to another: "px", "in" or "cm".

Source: [analysis/figureSizeConvert.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureSizeConvert.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `v` | `double` | *(required)* |  |
| `from` | `(1,1) string` | *(required)* | `mustBeMember(from, ["px" "in" "cm"])` |
| `to` | `(1,1) string` | *(required)* | `mustBeMember(to, ["px" "in" "cm"])` |
| `dpi` | `(1,1) double` | `150` | `mustBePositive` |

<details><summary>Help text</summary>

```text
  V = figureSizeConvert(V, FROM, TO, DPI) converts the lengths V (an
  array) from the units FROM to TO. A pixel is a pixel of the exported
  PNG, 1 / DPI inch (the Export section's Dpi; default 150).

  See also figureExportSize, figureSizeParse.
```

</details>

### pageItems

```matlab
[idx, nr, nc] = pageItems(n, page, maxTiles)
```

The items on one page of a grid, and a near-square grid for them.

Source: [analysis/pageItems.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/pageItems.m)

<details><summary>Help text</summary>

```text
  [IDX, NR, NC] = pageItems(N, PAGE, MAXTILES): items (PAGE-1)*MAXTILES+1 ..
  PAGE*MAXTILES of 1..N and an NR x NC grid that holds them.
```

</details>

### reportPageLayout

```matlab
L = reportPageLayout(sizes, opts)
```

Where figure pages of given sizes go on one report sheet.

Source: [analysis/reportPageLayout.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/reportPageLayout.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sizes` | `(:,2) double` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `PageSize` | `(1,1) string` | `"letter"` | `mustBeMember(opts.PageSize, ["letter" "a4"])` |
| `Orientation` | `(1,1) string` | `"auto"` | `mustBeMember(opts.Orientation, ["auto" "portrait" "landscape"])` |
| `MarginCm` | `(1,1) double` | `1` | `mustBeNonnegative` |
| `GapCm` | `(1,1) double` | `0.5` | `mustBeNonnegative` |

<details><summary>Help text</summary>

```text
  L = reportPageLayout(SIZES, PageSize=, Orientation=, MarginCm=, GapCm=)
  arranges n pages (SIZES, n x 2: each page's width and height in cm, in
  reading order) on one sheet of paper, in rows: the first row's pages
  left to right, then the next row's. Every arrangement of c pages a row
  (c = 1..n; the last row may hold fewer), on each orientation allowed,
  is tried, and the one that draws the pages largest is kept. Every page
  of a sheet is drawn at one scale, so the text of every page keeps the
  same size relative to the others, and never larger than it was drawn
  (scale <= 1). Pages of different sizes share rows: a row is as tall as
  its tallest page and each page is centred in it; each row is centred
  across the sheet, and the rows together are centred down it.

  Arrangements within 2% of the largest scale count as equal: of those
  the first orientation of the list (portrait, then landscape), then the
  fewest rows, then the largest scale wins, so pages of similar sizes get
  the same arrangement on every sheet.

    PageSize     "letter" (21.59 x 27.94 cm, the default) | "a4" (21.0 x
                 29.7 cm)
    Orientation  "auto" (the default: portrait or landscape, whichever
                 draws the pages larger) | "portrait" | "landscape"
    MarginCm     the blank border around the sheet (default 1)
    GapCm        the space between two pages, across and down (default
                 0.5), not scaled

  L is a struct:
    sheetCm      [width height] of the sheet, cm
    orientation  "portrait" | "landscape"
    cols         pages a row (the last row may hold fewer)
    rows         the number of rows
    scale        the scale every page is drawn at (<= 1)
    row          n x 1: each page's row (1 = top)
    pos          n x 4: each page's place on the sheet, [x y width
                 height] in cm from the sheet's lower-left corner (the
                 PDF's origin), its scaled size
    contentCm    [width height] of the sheet inside the margins

  writePdfReport tiles the figure pages with it (Report.FiguresPerPage),
  and writeHtmlReport sizes its tiles from it.

  Errors: reportPageLayout:Sizes.

  See also writePdfReport, writeHtmlReport.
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
| `Stack` | `(1,1) logical` | `false` |  |
| `Spacing` | `(1,1) double` | `1.1` |  |
| `Colors` | `double` | `[]` |  |

<details><summary>Help text</summary>

```text
  H = renderHeatmap(R, TARGET, Order=, Style=) draws a spikePSTH result
  (rows = units, rate) or an evokedPotential result (rows = channels, mean)
  as an image per group, on one color scale (Style.CLim, else the range
  of every tile) with Style.HeatColormap ("" = parula). Style.CLim is
  [lo hi] or text whose ends name the data ("0 max", "min 80%max":
  colorLimits).

  Order
    "probe"    (default) as Style.SortShank / Style.SortDepth say: by shank,
               then top of the probe first (probe y); neither = as listed
    "peak"     by the time of each row's maximum (over the groups' mean)
    "modulation"  an auROC result's units by their mean auROC in the
               modulation window in the first group, highest first; the
               other tiles keep that order (as the paper's Fig 3A). Other
               results: as "probe"
  Style.LabelShank / Style.LabelDepth append the shank / depth to the row
  labels. A result merged across sessions (combineSessions: R.sessions,
  R.meta.session) keeps each session's rows together, in session order,
  each session's rows in the Order chosen, with a thin line in the
  ground's color between sessions (role "sessionDivider"); its row
  labels name the session ("su12 · SYNTH-01 2026-09-08").

  An auROC result (spikePSTH BaselineMode "auroc") is colored on [0 1]
  unless Style.CLim says otherwise. With a cutoff and
  R.auroc.settings.marks, a bar along each tile's top spans the
  modulation window, and a red up or blue down triangle right of the
  image marks each unit the group's call finds modulated.

  The x and y labels and the color bar are the tiled layout's, once for
  every tile.

  Stack=true draws every group into one axes instead (TARGET an axes):
  a block of rows per group, the first on top (as a raster lists its
  groups), the blocks Spacing x a block's height apart (never
  overlapping: below 1 counts as 1; stackLayout), every block in the
  same row order and on the one color scale; a thin strip of each
  group's color (Colors, one row per group; [] = groupPalette) along its
  left edge (role "rasterBand") and a gray line between blocks (role
  "stackBase"); the y axis names the groups at their blocks' middles
  (the row labels are left out), the title names none. An auROC
  result's modulation bar sits over the top block, each block's calls
  right of its rows. H.groupHandles: a color swatch per group for a
  legend (role "rasterBand").

  H: layout (tiled layout or []), axes, colorbar (and with Stack,
  groupHandles).

  See also spikePSTH, evokedPotential, renderFigure.
```

</details>

### renderProbeMap

```matlab
h = renderProbeMap(values, probe, target, opts)
```

Draw values on the probe: one per unit, or one per site.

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
| `UnitLabels` | `(1,1) logical` | `false` |  |
| `Waveforms` |  | `[]` |  |
| `Waveform` |  | `struct()` |  |
| `ColorWaveforms` | `(1,1) logical` | `false` |  |
| `Style` |  | `struct()` |  |
| `Band` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  H = renderProbeMap(VALUES, PROBE, TARGET, Name=Value) draws the probe
  map PROBE (chanMap 0-based, xc, yc, kcoords) with VALUES in one color
  scale, all shanks on one axis. VALUES is either a numeric vector
  indexed by 1-based recording channel (each site colored by its
  channel's), or a probeMapValues result (then PROBE may be []; its
  units are drawn as dots at their own positions, colored by their own
  value where the result is one per unit, R.on "units", else ink dots
  over sites colored by theirs).

  Every site is drawn where the map puts it (xc, yc): no shank is moved.
  The probe is drawn behind its sites, each shank (probeColumns: sites a
  wide gap in x apart, so a site a Kilosort map parks on a kcoords group
  of its own above a shank is on that shank) a pale body with a pointed
  tip, named under the tip by the kcoords group holding most of its sites
  (a probe of more than one shank), with an x tick at each shank. Sites
  with a value are filled circles in the color scale, sites without one
  (every site, where the values are the units') open circles; units with
  a value filled circles in the color scale, those without one open.
  Units per site (a result's units "units") draw a site with none as one
  without a value, and a few counts get a color step each.

  With Waveforms (unitWaveforms, a row per unit of the result's table)
  and a Waveform mode other than "off", each unit is drawn as its
  waveform instead of a dot: a glyph centered on its position, as a unit
  waveforms panel's probe layout draws it (waveformGlyphs; the mean,
  with its band, the spikes, both, or the template; width and height:
  1 = about a twelfth of the probe's length tall, 1.6 times as wide).
  The units' values then color nothing, and there is no color bar (units
  per site still color the sites), unless ColorWaveforms is true: each
  glyph (mean, band and spikes) then takes the color of its unit's value
  (rate or spike count) in the color scale, a unit without one gray, and
  the color bar is drawn (their means are parts "trace" and bands "sem",
  one group per unit, not waveMean / waveBand).

  UnitLabels writes each unit's name (shortUnitLabels of the table's
  label) in a column beside its shank, clear of the units, each with a
  leader and an arrowhead stopping short of its unit (dot or glyph). One
  shank: the units right of its middle labeled on the right, the others
  on the left; several: the first shank's on its left, every other's on
  its right, so each gap between shanks holds one column. A column's
  labels keep the height of their units where they can, spread apart
  (in points: they do not overlap at the size drawn) where they cannot.
  The x limits widen to hold them.

  Options
    Title       text over the tiles
    ValueName   color-bar label (default from the result: "Firing rate
                (Hz)", "Spikes", "Units"; else "value")
    SiteLabels  write the channel number next to each site, on the outer
                side of its shank (default: when no shank has more than
                64 sites, UnitLabels is off and the units are dots)
    UnitLabels  each unit's name beside it, with an arrow (default false)
    Waveforms   unitWaveforms of the result's units (default [] = dots)
    Waveform    the glyphs' settings (EphysAnalysisConfig.defaults(
                "Waveform"): mode, band, timeMs, ampScale, ampLim, width,
                height); mode "off" (default) draws dots
    ColorWaveforms  color each glyph by its unit's value (default false)
    Band        the look of the glyphs' bands (errorPatch,
                EphysAnalysisConfig.defaults("ErrorBand"); default struct():
                the defaults)
    Style       EphysAnalysisConfig.defaults("Style") fields (HeatColormap, SiteSize,
                CLim, FontSize); CLim [lo hi] or text whose ends name
                the values drawn ("0 max", "min 80%max": colorLimits)

  H: layout (tiled layout or []), axes, colorbar (empty when none),
  glyph ([width height] of a unit's glyph, um; [0 0] for dots).
  Parts: probeShank, emptySites, sites, siteLabels, unitDots, waveBand,
  waveSpikes, waveMean, unitLeaders, unitArrows, unitLabels,
  shankLabels.

  See also probeMapValues, unitSummary, renderFigure, probeColumns, waveformGlyphs.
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
  result as a square image per group on one color scale (Style.CLim,
  else [-1 1]) with Style.HeatColormap ("" = blueWhiteRed). Each tile's
  title gives its group, the epochs used and the mean pairwise r. A
  result made with FisherZ draws Fisher's z (R.z) instead, its color
  scale +-the largest |z| (at least 1) unless Style.CLim is set.
  Style.CLim is [lo hi] or text whose ends name the data ("-max max",
  "min 80%max": colorLimits), whose min and max are the unit pairs'
  (the diagonal left out).

  Units are ordered by Style.SortShank / Style.SortDepth (by shank, then
  top of the probe first; neither = as listed) and labeled with their
  shank / depth when Style.LabelShank / Style.LabelDepth say so: on the
  outer tiles only, as every tile shares one order. The x and y labels
  and the color bar are the tiled layout's, once for every tile.

  H: layout (tiled layout or []), axes, colorbar.

  See also unitCorrelation, renderHeatmap, renderFigure.
```

</details>

### renderWaveforms

```matlab
h = renderWaveforms(R, target, opts)
```

Draw each unit's waveform: a tile per unit, or at its place on the probe.

Source: [analysis/renderWaveforms.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/renderWaveforms.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `R` | `(1,1) struct` | *(required)* |  |
| `target` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Layout` | `(1,1) string` | `"grid"` | `mustBeMember(opts.Layout, ["grid" "probe"])` |
| `Page` | `(1,1) double` | `1` | `mustBePositive, mustBeInteger` |
| `Waveform` |  | `struct()` |  |
| `Style` |  | `struct()` |  |
| `Band` |  | `struct()` |  |
| `Highlight` | `(1,:) double` | `[]` |  |

<details><summary>Help text</summary>

```text
  H = renderWaveforms(R, TARGET, Layout=, Page=, Waveform=, Style=,
  Band=, Highlight=) draws
  the waveforms of R.waveforms (unitWaveforms) for the units R.meta
  (selectUnits' table) as the waveform settings say
  (EphysAnalysisConfig.defaults("Waveform")):
    mode       "mean" (the mean waveform), "subsample" (maxSpikes of the
               unit's spikes, thin), "both" or "template" (the unit's
               template: unitWaveforms Template=true); "off" is read as
               "both". A template (no spikes read) is drawn as the mean
               whatever the mode, and says so
    band       the mean's error band (role "waveBand", in the look of the
               Band option: errorPatch, defaults("ErrorBand")):
               "off", "std" (the SD of the spikes the mean is over) or
               "sem"; none on a template
    timeMs     the x scale: the span drawn, [from to] ms from the spike
               (-Inf / Inf: the cut's edge; [] = the whole cut:
               waveformSpan)
    ampScale   the y scale: "unit": each waveform fills its tile / glyph;
               "common": one amplitude scale for all units whose values
               are of the same kind (R.waveforms.units), so their sizes
               can be compared; "fixed": ampLim ([lo hi], in the
               waveforms' units) for every unit (a glyph clips at it)
    showPP, showCount   the mean's peak-to-peak amplitude (over the
               whole cut), the unit's number of spikes, in the label
    width, height   the probe layout's glyph size: 1 = its default (about
               a twelfth of the probe's length tall, 1.6 times as wide)
    showSites, showNames   the probe's sites behind the glyphs, each
               unit's name (and label) beside its glyph

  Layout
    "grid"   (default) one tile per unit (MaxTiles per page), titled by
             unit and ordered by Style.SortShank / Style.SortDepth like
             the other grids; time (ms from the spike) against amplitude,
             with the spike's time marked; a label in the tile's corner
    "probe"  one panel, the probe's x and y (um): each unit's waveform as
             a glyph centered on its position (R.meta.x, y), the sites in
             gray behind, each where the probe map puts it, except that
             a shank (probeColumns) is moved sideways where its glyphs
             would overlap the one beside it. In the
             common or fixed scale a bar says how much amplitude a bar's length is.
             Units without a position are left out, and the panel says so.
             Highlight (rows of R.meta; default none) frames those units'
             glyphs in red (role "unitDots", group "observed"): a
             figure's waveforms panel rings the observed unit so

  A result merged across sessions (combineSessions: R.sessions) draws
  each unit in its session's color (R.groups through R.meta.session): its
  mean tagged "trace" with the session's label, its spikes paler.

  H: layout (tiled layout or []), axes.

  See also unitWaveforms, renderFigure, renderProbeMap.
```

</details>

### renderChronux

```matlab
h = renderChronux(R, target, opts)
```

Draw a Chronux analysis (the analysis app's Chronux tab).

Source: [analysis/renderChronux.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/renderChronux.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `R` | `(1,1) struct` | *(required)* |  |
| `target` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Display` |  | `[]` |  |
| `Page` | `double` | `[]` |  |
| `Style` |  | `struct()` |  |
| `Band` |  | `struct()` |  |
| `Design` |  | `""` |  |
| `Rules` |  | `[]` |  |
| `Editable` |  | `"auto"` |  |

<details><summary>Help text</summary>

```text
  H = renderChronux(R, TARGET, Name=Value) draws R from chronuxSpectrum,
  chronuxSpecgram, chronuxCoherence, chronuxSpikeSpectrum,
  chronuxSpikeSpecgram, chronuxSpikeField or chronuxUnitCoherence into TARGET (an axes, uiaxes,
  figure, uifigure, panel, tab, grid or tiled layout; never a new
  figure), as its display settings say (chronuxSettings' display):
    chronuxSpectrum  layout "grid": a tile per channel, the groups
                     overlaid in their colors, each with its error bars
                     (R.Slo / R.Shi, showErr) as a band; "overlay": a tile
                     per group, its channels overlaid, colored from the
                     top of the list to its end. scale "db" (10 log10),
                     "log" (a log y axis) or "linear"
    chronuxSpikeSpectrum  the same, a spike train in place of a channel,
                     each marking its mean rate (what a spike spectrum
                     tends to at high frequencies; scaled as the spectrum)
    chronuxSpecgram  a tile per channel and group: the power over time
                     and frequency as an image, in dB ("db" or "log"
                     scale) or as is ("linear"); a baseline-normalized
                     one in its own units on a diverging colormap
                     centered on no change. One color scale for the
                     page (clim, else from its tiles), the event at 0.
                     freqScale "log": a logarithmic frequency axis (the
                     0 Hz bin left out; ticks at 2, 5, 10, 20 ... Hz)
    chronuxSpikeSpecgram  the same, a spike train in place of a channel
    chronuxCoherence, chronuxSpikeField, chronuxUnitCoherence
                     layout "grid": a tile per pair, the groups overlaid,
                     the coherence magnitude 0 to 1 with its jackknife
                     bars (showErr) as a band and the level independent
                     signals stay under (R.confC) as a dashed line;
                     "overlay": a tile per group, its pairs overlaid.
                     showPhase: a panel under each tile with the phase,
                     -pi to pi, at the frequencies where the coherence
                     is over that level (every frequency without one)
    chronuxCohgram   a tile per pair and group: the coherence over time
                     and frequency as an image, 0 to 1 (clim); of
                     signals, a spike train and a field, or two trains
  maxTiles tiles a page; H.pages says how many pages there are.

  Everything drawn is named for the aesthetics editor (tagPart), drawn
  in a plot design (PlotDesign) and the user's remembered looks for
  R.kind (PlotAesthetics.userRules); in a visible figure a right-click
  on it opens the editor.

  Options
    Display   chronuxSettings display fields ([] = R.settings.display)
    Page      the page (default: Display.page)
    Style     EphysAnalysisConfig Style fields (FontSize, LineWidth,
              Grid, Legend, ShowZeroLine ...)
    Band      the error bands' look (errorPatch,
              EphysAnalysisConfig.defaults("ErrorBand"); default struct():
              the defaults)
    Design    "" (default): the user's design (PlotDesign.current; a
              new choice redraws the plot), a design's name, or a design
    Rules     the plot's own aesthetics rules, applied last
    Editable  "auto" (default: in a visible figure), true or false

  H: layout, axes, title, page, pages.

  See also chronuxSpectrum, chronuxSpecgram, renderFigure, PlotAesthetics.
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
  colormap length, else 256) for values centerd on zero, such as
  correlations on [-1 1]: the default colors of renderCorrMap.

  See also renderCorrMap, colormap.
```

</details>

### namedColor

```matlab
c = namedColor(spec)
```

The RGB row of a color name or #RRGGBB code; an error for anything else.

Source: [analysis/namedColor.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/namedColor.m)

<details><summary>Help text</summary>

```text
  Like validatecolor, which knows only red, green, blue, cyan, magenta,
  yellow, black and white (and their letters) and the hex codes, plus
  "gray" and "grey" ([0.5 0.5 0.5]), which the figure editor's color lists
  offer. A color field that is not a name or code is the caller's to catch.
```

</details>

### colorLimits

```matlab
[out, msg] = colorLimits(spec, values, auto)
```

A map's color limits: fixed numbers, or ends taken from the data drawn (min, max, a percentage of either).

Source: [analysis/colorLimits.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/colorLimits.m)

<details><summary>Help text</summary>

```text
  CL = colorLimits(SPEC, VALUES, AUTO) is the color scale [lo hi] a map
  is drawn at. SPEC is a panel's options.cLim (or a renderer's
  Style.CLim):
    []         automatic: AUTO, the map's own scale
    [lo hi]    those two numbers (lo < hi)
    "lo hi"    text: two ends, low then high, each a number or a word
               for the data drawn (VALUES):
                 min, max      the smallest / largest finite value
                 P%min, P%max  P percent of it (80%max: 0.8 x the largest)
                 -min, -max    its negative (-max max: symmetric about 0)
               for example "0 max", "min 0.5", "min 80%max", "-max max".
               Letter case, a comma between the ends, and a space or
               "of" after the % ("80% of max") do not matter. Text of
               two numbers ("0 30") is [0 30].
  VALUES are the values the map draws (any shape; NaN and Inf are left
  out). CL is AUTO when SPEC is automatic or not valid, when it names
  the data and VALUES has no finite value, or when its ends do not come
  out ascending (say "min 0" on data all above 0). AUTO may be [] (the
  caller then picks its own scale).

  [SPEC, MSG] = colorLimits(SPEC) checks and tidies SPEC as a config
  keeps it: [] (or blank text) is [], two numbers (as numbers or as
  text) are a 1 x 2 double, and text naming the data is a string of its
  two ends, lowercase, a space between them and none inside an end
  ("min 80%max"). MSG is "" for a valid SPEC, else the reason it is
  not; an invalid SPEC comes back as given (text as one string), for
  EphysAnalysisConfig.validate to report.

  See also EphysAnalysisConfig.validate, renderHeatmap, renderProbeMap,
  renderCorrMap, chronuxAutoLimits.
```

</details>

### newExportFigure

```matlab
fig = newExportFigure(exportSection, F, spec)
```

An invisible classic figure of the export size, to render into.

Source: [analysis/newExportFigure.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/newExportFigure.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `exportSection` |  | `struct()` |  |
| `F` |  | `[]` |  |
| `spec` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  FIG = newExportFigure(EXPORT) makes figure('Visible', 'off') with a white
  background, EXPORT.FigureSizeCm ([width height] cm; the Export section
  of an EphysAnalysisConfig, or any struct with that field; default
  [18 12]) and paper size to match. Always a classic figure, never a
  uifigure: EPS and SVG export, and print, need one. Close it when done.

  FIG = newExportFigure(EXPORT, F, SPEC) sizes it for a figure of the
  Figures section (SPEC from figureFor, with panels; F from
  figureCompute, F.kind "figure"): figureExportSize's page -- the
  figure's own size when SPEC.size.source is "own" (px at the Export dpi,
  in or cm), else the FigureSizeCm above. A probe figure (F from
  figureProbeCompute, F.kind "probeFigure") gets a page as tall as its
  rows of tiles need (figureExportSize: 1.5 cm a level of panels of each
  row of tiles and 2 cm, at most 80 cm).

  See also exportFigure, renderFigure, EphysAnalysisRunner.runDataset.
```

</details>

### drawExportPage

```matlab
out = drawExportPage(F, spec, opts)
```

Draw one page and write what a run needs of it: figure files, the HTML image, the PDF page.

Source: [analysis/drawExportPage.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/drawExportPage.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `F` | `(1,1) struct` | *(required)* |  |
| `spec` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Export` |  | `struct()` |  |
| `Base` | `(1,1) string` | `""` |  |
| `Formats` | `(1,:) string` | `"png"` |  |
| `Dpi` | `(1,1) double` | `150` | `mustBePositive` |
| `BatchYLim` |  | `[]` |  |
| `Report` |  | `[]` |  |
| `Images` | `(1,1) logical` | `false` |  |
| `Pages` | `(1,1) logical` | `false` |  |
| `Design` |  | `""` |  |
| `UserRules` |  | `[]` |  |
| `Partial` | `(1,1) logical` | `false` |  |
| `PrefsFile` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  OUT = drawExportPage(F, SPEC, Name=Value) draws F (figureCompute's
  result for one observation of the figure SPEC) into a hidden page
  (newExportFigure, renderFigure), writes it and closes it. OUT has
    files   the figure files written (exportFigure; none without Base)
    image   the HTML report's image (reportImage; [] without Images)
    page    the PDF report's page file (reportPdfPage; "" without Pages)
    title   the page's title (renderFigure's H.title)
    error   [] ; with Partial=true, the error of a report image or PDF
            page that failed after the figure files were written (FILES:
            those, finished), instead of throwing it
  The report reuses a file just written (Base): an Export PNG is the
  HTML image (at the Export Dpi), an Export PDF the PDF page, so no page
  is written twice. A page whose files were kept (Export.Overwrite off:
  no Base, its files left as they are) is put in the report as drawn
  here, never as the file on disk: an earlier run drew that, maybe with
  other settings, and the report's caption and config are this run's.

  EphysAnalysisRunner draws every page of a run through it, in this
  MATLAB or on the process workers that draw the pages (Workers), and
  passes the user's design (Design=, a PlotDesign struct) and remembered
  plot rules (UserRules=, the PlotAesthetics preference group as a
  struct) as they were when the run started: every page, here or on a
  worker, is drawn in them, though the design or a remembered look may
  change while the run goes (the analysis app's window stays usable),
  and a worker reads none of the user's preferences.

  Options
    Export     the config's Export section (newExportFigure: the page size)
    Base       the figure files' path without extension ("" = none written)
    Formats    their formats (exportFigure Format=), Dpi their PNG dpi
    BatchYLim  renderFigure's BatchYLim=
    Report     the report (newAnalysisReport; its options and pageFolder
               are all that is read)
    Images     make the HTML report's image; Pages: the PDF report's page
    Design     renderFigure's Design= ("" = the user's design)
    UserRules  renderFigure's UserRules= ([] = the user's remembered plot
               rules, read from the preferences while the page is drawn)
    Partial    true: a report image or PDF page that fails after
               exportFigure has written the page's files does not throw:
               OUT.error holds the error and OUT.files the files written
               (EphysAnalysisRunner.submitPage and pageOutput then name
               them in the figure's row before the error goes on); false
               (the default): it throws
    PrefsFile  an AppPrefs store to read the user's plot rules from ("" =
               the store in use): the whole store is switched while the
               page is drawn, so pass it only where nothing else reads
               preferences meanwhile (a worker); UserRules does not
               touch the store

  See also EphysAnalysisRunner.runDataset, exportFigure, reportImage,
  reportPdfPage.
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
    pdf  print(..., "-dpdf", "-vector") on a page of the figure's size
         (a third faster than exportgraphics); with Append,
         exportgraphics(..., ContentType="vector", Append=true)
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
| `Kind` | `(1,1) string` | `"file"` | `mustBeMember(opts.Kind, ["file" "folder" "label"])` |

<details><summary>Help text</summary>

```text
  NAME = figureFileName(PATTERN, TOKENS) replaces each {Token} of PATTERN
  by TOKENS.(Token) (text or a number) for a figure's file name (no
  extension): tokens Name (dataset), Plot (figure id), Kind, Group, Unit,
  Index (page) and Date (default: today, yyyyMMdd). Each value has every
  character outside [A-Za-z0-9_-.] replaced by "_", e.g.
    figureFileName("{Name}_{Plot}_{Index}", struct('Name', "SYNTH-01_260918_101500", ...
        'Plot', "psth_stim", 'Index', 2))   % "SYNTH-01_260918_101500_psth_stim_2"

  NAME = figureFileName(PATTERN, TOKENS, Kind="folder") fills a folder
  pattern instead: tokens OutputFolder (the dataset's output folder),
  OutputRoot, Root, Name and Date; path values are used as they are.

  TEXT = figureFileName(TEXT, VALUES, Kind="label") fills a figure's
  label text (a title, an axis label, a layer's name, a note) with the
  label variables (figureLabelVariables' V): each {Name} that is a field
  of VALUES becomes its value as it is; any other brace (a name not on
  the list, TeX's x^{2}) is left as typed, and nothing is an error.

  figureFileTokens lists the tokens of each kind, with what each means.

  Errors: figureFileName:UnknownToken (a token this kind does not have),
  figureFileName:MissingToken (no value given), figureFileName:BadPattern
  (an unmatched brace, or a file name holding \ / : * ? " < > |).

  See also figureFileTokens, exportFigure, EphysAnalysisConfig.validate, figureLabelVariables.
```

</details>

### figureFileTokens

```matlab
T = figureFileTokens(kind)
```

The tokens an export pattern may name, such as {Name} or {Plot}: what each means.

Source: [analysis/figureFileTokens.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/figureFileTokens.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `kind` | `(1,1) string` | *(required)* | `mustBeMember(kind, ["file" "folder" "title"])` |

<details><summary>Help text</summary>

```text
  T = figureFileTokens(KIND) lists the tokens of one kind of pattern: a
  table with a row per token, Name ("Plot"), Meaning, Example and Path
  (true for a token whose value is a whole folder, used as it is).
    "file"    a figure's file name (Export.FilenamePattern,
              Export.Data.FilenamePattern): Name, Plot, Kind, Group,
              Unit, Index, Date (figureOutputName fills them)
    "folder"  a folder (Export.Folder, Export.SessionsFolder,
              Export.Data.Folder, Report.Folder): OutputFolder,
              OutputRoot, Root, Name, Date
    "title"   the report's title (Report.Title): Name (the config's
              name), Date
  figureFileName fills the file and folder patterns and takes no other
  token. The analysis app's "{x}" buttons on the Export tab list them.
    T = figureFileTokens("folder");
    "{" + T.Name(T.Path) + "}"   % "{OutputFolder}" "{OutputRoot}" "{Root}"

  See also figureFileName, figureOutputName, figureLabelVariables.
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
    datasets  struct array: name, key, folder, summary, entries, kind --
              "dataset" (addReportDataset) or "section" (addReportSection:
              a part that is not one dataset's, such as "Across
              sessions", whose summary is a struct of tables of its own)
              -- and starred (the dataset is starred: DatasetFavorites;
              false for a section) -- and tags (the dataset's tags, a
              cellstr: loadAnalysisSource's tags; {} for a section) --
              and variables (the dataset's variables as a
              DatasetVariables set, with labels and units, from
              loadAnalysisSource's variableInfo; struct() for a section)
    pageFolder  where the PDF report's pages are kept (reportPdfPage): a
              folder under tempdir, removed when the last copy of the
              report is cleared (pageCleanup); "" for an HTML report

  See also addReportDataset, addReportSection, addReportFigure,
  writeHtmlReport, writePdfReport, EphysAnalysisRunner.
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
  the report's IncludeSummary is on) and its star (starred: the
  dataset's own star, DatasetFavorites; the reports mark it) and its
  tags (tags: SRC.tags, a cellstr; the reports show them) and its
  variables (variables: the set DatasetVariables.fromInfo makes of
  SRC.variableInfo; the reports show them beside the tags). Figures
  added next with addReportFigure go into this section.

  See also newAnalysisReport, addReportFigure, reportSummaryTables,
  DatasetFavorites.
```

</details>

### addReportSection

```matlab
report = addReportSection(report, name, opts)
```

Start a section of a report that is not one dataset's (e.g. "Across sessions").

Source: [analysis/addReportSection.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/addReportSection.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `report` | `(1,1) struct` | *(required)* |  |
| `name` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Summary` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  REPORT = addReportSection(REPORT, NAME, Summary=S) appends a section
  titled NAME to REPORT.datasets (kind "section"; key and folder "") with
  the summary tables S, a struct of tables (e.g. struct('sessions', T)),
  shown when the report's IncludeSummary is on: writeHtmlReport and
  writePdfReport print each field of a summary with its label
  ("sessions" -> "Sessions"; an unknown field by its name). Figures added
  next with addReportFigure go into this section.

  See also newAnalysisReport, addReportDataset, addReportFigure.
```

</details>

### addReportFigure

```matlab
report = addReportFigure(report, spec, F, opts)
```

Add one figure to the current dataset of a report.

Source: [analysis/addReportFigure.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/addReportFigure.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `report` | `(1,1) struct` | *(required)* |  |
| `spec` | `(1,1) struct` | *(required)* |  |
| `F` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Files` | `(1,:) string` | `string.empty(1,0)` |  |
| `Kept` | `(1,:) string` | `string.empty(1, 0)` | those of Files kept from an earlier run (Export.Overwrite off) |
| `Images` | `(1,:) cell` | `cell(1, 0)` |  |
| `Pages` | `(1,:) string` | `string.empty(1, 0)` |  |
| `Observations` |  | `[]` | figureObservations rows, one per page |
| `Status` | `(1,1) string` | `"done"` |  |
| `Message` | `(1,1) string` | `""` |  |
| `Caption` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  REPORT = addReportFigure(REPORT, SPEC, F, Files=, Kept=, Images=, Pages=,
  Observations=, Caption=) adds the figure SPEC (figureFor's spec; its kind "figure",
  given or assumed) to the last dataset added with addReportDataset, as
  one entry for all its observations: F is a figureCompute result of it
  (any one observation's: it is not kept), Caption its caption
  (figureCaption), Files the figure files exported for it (linked from
  the HTML report), Images the HTML report's image of each page (a cell
  of reportImage structs) and Pages the PDF report's page of each page
  (reportPdfPage's files), all made by the caller from the pages it drew,
  so nothing is drawn here and a run over many datasets holds only
  images and page files, never every result. Observations is the
  figureObservations table of the pages, a row per page in their order:
  the entry keeps each page's observation (obsKeys: "unit|<data>|<id>",
  "channel|<data>|<channel>" or "dataset"; obsLabels: its picker label
  without the trial group), which the reports group the pages by when
  Report.Order is "unit". Without it, or when its rows do not match the
  pages, the entry keeps none and is reported whole, in figure order.
  Kept lists the files among Files that were on disk already and were
  not written again (Export.Overwrite off): an earlier run drew them,
  while the entry's images and pages are this run's drawing. The entry
  keeps them (kept) and the HTML report names them apart ("kept from an
  earlier run", writeHtmlReport).

  REPORT = addReportFigure(REPORT, SPEC, [], Status="error", Message=M)
  records a figure that could not be drawn (or Status="skipped": one
  that was not), listed in the report with M.

  See also newAnalysisReport, figureCaption, reportImage, reportPdfPage,
  writeHtmlReport, writePdfReport.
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
    recording  Field / Value: name, key, starred, tags, the dataset's
               variables (a row each: "Probe Depth (um)" and its value),
               folder, rate, duration, subject, session start, probe, signals, units,
               detections, pairing, and the starred channels and units
               (DatasetFavorites) when there are any
    lines      the digital lines (SRC.lines): Line, Count, Mean duration
               (s), First (s), Last (s), Inverted
    trials     Trials / Count: all, paired "ok", each response word, each
               PairingFlag (empty without behavior)
    units      Class / Shank / Units / Spikes: sorted units by class and
               shank (empty without units)
    topRates   the ten highest-rate units (else detection channels):
               Unit (shortened as in the plots), Class, Channel, Shank,
               Spikes, Rate (Hz), Starred ("yes": unitSummary's starred)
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
  (one page drawn by renderFigure) the way REPORT (newAnalysisReport)
  embeds images: with EmbedFormat "png" a PNG at REPORT.options.Dpi,
  base64; with "svg" the SVG text. F lists the files just exported from
  FIG (exportFigure): an .svg (or, for "png", a .png, at the dpi it was
  written at) among them is read instead of printing FIG again. The
  runner never passes a file it kept from an earlier run (Export.Overwrite
  off): that page is embedded as FIG draws it now. IM is a struct (format, data, title, sizeCm) for
  addReportFigure(..., Images=); T is the PNG's alt text (renderFigure's
  H.title) and sizeCm FIG's [width height] in cm, which the HTML report
  sizes its tiles by (Report.FiguresPerPage).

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
  page drawn by renderFigure) as a one-page vector PDF (exportFigure,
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
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  FILE = writeHtmlReport(REPORT, FILE) writes the report built with
  newAnalysisReport / addReportDataset / addReportFigure: a title, a table
  of contents, then one section per dataset (and per addReportSection
  section, such as "Across sessions") with its summary tables
  (IncludeSummary: every table of the summary struct, under its label --
  recording "Recording" (field / value rows, always shown), lines
  "Digital lines", trials, units, topRates "Highest rates", sessions
  "Sessions", any other by its name -- when it has rows) and every figure
  -- its pages embedded as PNG
  (data:image/png;base64) or inline SVG, its caption, the parameters it
  was drawn with (IncludeParameters, folded) and links to its exported
  files (those kept from an earlier run, addReportFigure Kept=, on a line
  of their own: "Kept from an earlier run (on disk already, not
  overwritten ...)") -- and the config JSON at the end (IncludeConfig, folded). A starred
  dataset (its starred field: DatasetFavorites) has a ★ after its name,
  in the contents and over its section. No file beside it is needed;
  opening it needs only a browser.

  The images are those each figure was added with (addReportFigure: made
  from its pages as they were drawn, at the report's Dpi in its
  EmbedFormat); nothing is drawn here. Every link to an exported file is
  relative to FILE's folder (a file:// URL on another drive) and
  percent-encoded.

  Report.Order (REPORT.options.Order) sets the order within a section:
  "figure" (the default) a figure at a time, all its observations'
  pages together; "unit" an observation at a time (reportGroups): under
  a heading per unit, channel or the dataset, each figure's pages of it,
  in the figures' order -- the caption under each, the figure's file
  links and parameters at its first appearance -- and the contents list
  the observations. A figure not drawn, or one added without its pages'
  observations (a session figure), follows the groups whole.

  writeHtmlReport(..., ProgressFcn=F) calls F(done, total, message)
  before each dataset's (or section's) part ("Writing the report: section
  3/12"): a report of many figures embeds many images.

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
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  FILE = writePdfReport(REPORT, FILE) writes a title page (the report's
  title, when it was made, its datasets and figures), then for each dataset
  (and each addReportSection section, such as "Across sessions") a
  summary page (IncludeSummary: a dataset's recording, trials and units;
  a section's tables, e.g. "Sessions") and the vector pages of every figure
  (a page per observation). The title and summary pages are drawn here; the
  figures' pages are those they were added with (addReportFigure: the
  reportPdfPage files made from the pages as they were drawn), so
  no figure is drawn again. The pages are joined in that order with the
  Apache PDFBox library MATLAB ships (PDFMergerUtility, on its Java class
  path); no Report Generator is needed. Figures that failed are listed on
  their dataset's summary page. A starred dataset (its starred field:
  DatasetFavorites) is named "<name> (starred)" on the title page and its
  summary page. A report started for HTML only keeps no pages: start it
  with Format "pdf" or "both".

  Report.Order (REPORT.options.Order) sets the order of a section's
  figure pages: "figure" (the default) a figure at a time, all its
  observations' pages together; "unit" an observation at a time
  (reportGroups): each unit's, channel's or the dataset's pages of every
  figure, in the figures' order, the summary page listing each
  observation's pages ("Pages by observation:  u12  ch 5  300 µm: pages
  4-6 (rp, wf)"). A figure added without its pages' observations (a
  session figure) follows the groups whole.

  Report.FiguresPerPage (1, the default: every figure page a page of its
  own, at the size it was drawn) puts up to that many figure pages on one
  sheet of Report.PageSize ("letter" | "a4"), Report.PageOrientation
  ("auto" | "portrait" | "landscape"). Each section's pages are grouped
  by reportSheets -- in order, a figure's pages (by unit: an
  observation's) kept on one sheet when they fit what is left of it,
  else started on the next; a figure of more pages than a sheet holds
  spread evenly over as few sheets as hold it -- and each sheet is laid
  out by reportPageLayout: the rows and orientation that draw its pages
  largest, every page at one scale and never enlarged. The pages stay
  vector (imported whole, PDFBox LayerUtility). The summary page's
  "Pages by observation" then counts sheets.

  writePdfReport(..., ProgressFcn=F) calls F(done, total, message)
  before each page it draws ("Writing the report: page 3/12") and before
  the pages are joined.

  Errors: writePdfReport:NoPages, writePdfReport:Tile, writePdfReport:Merge.

  See also writeHtmlReport, newAnalysisReport, reportPdfPage, exportFigure,
  reportPageLayout.
```

</details>

### buttonIcon

```matlab
p = buttonIcon(name, variant)
```

The file of a button's or a section header's icon: analysis/icons/buttons/&lt;NAME&gt;.svg.

Source: [analysis/buttonIcon.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/buttonIcon.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |
| `variant` | `(1,1) string` | `"dark"` | `mustBeMember(variant, ["dark" "light"])` |

<details><summary>Help text</summary>

```text
  P = buttonIcon(NAME) is the dark icon, for a light button or a section's
  pale header ("Icon", buttonIcon("add")). P = buttonIcon(NAME, "light")
  is its white twin, light/<NAME>.svg, for a dark face. A colored button
  (styleButton "primary", "confirm" or "danger") takes the white twin by
  itself, and goes back to the dark one when it loses the color, so a
  builder always passes the dark one.

  EphysFigGenApp, DatasetBrowser, AlignControls and EphysPipelineApp
  (the Project tab's Tick Datasets buttons, the Artifacts plot's "?") use them.
  tools/makeButtonIcons.py draws every icon (16 px, as the toolbar's);
  edit them there, not the files. An unknown NAME is an error.

  See also styleButton.
```

</details>

### toolboxAvailable

```matlab
tf = toolboxAvailable(name, feature)
```

Whether a MathWorks toolbox is installed and licensed.

Source: [analysis/toolboxAvailable.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/toolboxAvailable.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |
| `feature` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  TF = toolboxAvailable(NAME, FEATURE) is true when ver(NAME) finds the
  toolbox (NAME as ver names it: "images", "parallel", "stats") and
  license('test', FEATURE) says it is licensed (FEATURE as license names
  it: "Image_Toolbox", "Distrib_Computing_Toolbox",
  "Statistics_Toolbox"). Both are needed: license('test') reports a
  license the user holds, whether or not the toolbox is installed here,
  so a function of it can still be missing. The answer is kept for the
  session (ver reads every toolbox's folder: it is slow).

  Example: toolboxAvailable("images", "Image_Toolbox")
```

</details>

## Private helpers

| Helper | Folder | Description |
| --- | --- | --- |
| `[name, description, ok] = askDesignName(fig, name, description)` | `analysis/private` | Ask for a new plot design's name and description in a small modal window over FIG. |
| `[txt, ok] = askLabelText(fig, axisName, panel, txt)` | `analysis/private` | Ask for a panel's own x or y label in a small modal window over FIG. |
| `a = aucOf(A, B)` | `analysis/private` | Area under the ROC curve of A against B, per column: P(a &gt; b) + P(a = b) / 2. |
| `[counts, rel, ep] = binCounts(s, t0, edges)` | `analysis/private` | Spike counts in bins around each event, and the raster. |
| `S = brokenGraphic(ax, msg, opts)` | `analysis/private` | A "cannot draw" sign in a figure panel, in place of a message: the message shows on hover and on a click. |
| `n = brokenGraphicTips(root)` | `analysis/private` | Over each "cannot draw" sign in ROOT, a clear image whose tooltip is the sign's message, so hovering shows why. |
| `callMarks(ax, R, u, colors, style)` | `analysis/private` | Unit U's auROC call in each group, at the top right of AX (the title's line), in the group's color. |
| `cl = chronuxAutoLimits(v, signed)` | `analysis/private` | The color limits of a Chronux image: the 1st to the 99th percentile of its values. |
| `D = chronuxBlockOf(Y, fs, meta, signal, labels)` | `analysis/private` | A signal's columns (selectChannels' output) as the block the Chronux analyses take. |
| `[X, kept, info] = chronuxCut(D, TB, cols, detrendMode)` | `analysis/private` | The trials of time base TB cut out of a signal block D, as Chronux takes them. |
| `sp = chronuxOntoGrid(sp, tEnd)` | `analysis/private` | Cut spike trials moved onto the analysis grid [0, tEnd]. |
| `[params, info] = chronuxParams(S, fs, T)` | `analysis/private` | The Chronux params of settings S (chronuxSettings) for data at FS Hz, trials T s long. |
| `u = chronuxPowerUnits(u)` | `analysis/private` | The units of power of a signal in units U: µV²/Hz, V²/Hz, ... |
| `[Y, lo, hi] = chronuxScaled(S, lo, hi, scale)` | `analysis/private` | A Chronux power spectrum and its error bars in the scale drawn. |
| `[data, counts] = chronuxSpikeCut(train, onsets, twin, timeBase)` | `analysis/private` | One spike train cut into Chronux trials (ChronuxDataset.spikeTrials). |
| `TB = chronuxTimeBaseOf(src, E, G, panel, opts)` | `analysis/private` | The trials a spectral figure panel averages over: its epochs, or segments of the recording. |
| `s = chronuxTimeSummary(TB)` | `analysis/private` | A chronuxTimeBase without its per-trial vectors, as a result keeps it. |
| `SP = chronuxTrainsOf(st, meta, source, labels)` | `analysis/private` | Spike trains (selectUnits' output) as the trains the Chronux spike analyses take. |
| `[out, map] = cleanIntervals(iv, stitchGapSec, refractorySec)` | `analysis/private` | A line's intervals with short gaps stitched and re-entries inside a refractory period dropped. |
| `P = computeCoherencePanel(src, panel, E, G, ctx)` | `analysis/private` | A figure's coherence panel: a seed layer's coherence with its partner layer (Chronux). |
| `P = computeContinuousPanel(src, panel, E, G, ctx)` | `analysis/private` | A figure's continuous signal panel: each signal layer's epoch mean. |
| `P = computeCorrMapPanel(src, panel, E, G, ctx)` | `analysis/private` | A figure's unit correlation panel: pairwise correlation of the layer's units' per-epoch rates. |
| `P = computeEventTracePanel(src, panel, E, G, ctx)` | `analysis/private` | A figure's event-trace panel: each events layer's intervals, onset to offset, in each epoch. |
| `P = computeHeatmapPanel(src, panel, E, G, ctx)` | `analysis/private` | A figure's heat map panel: one layer's units or channels by time. |
| `P = computeItpcPanel(src, panel, E, G, ctx)` | `analysis/private` | A figure's phase coherence panel: the inter-trial phase coherence (ITPC) of a signal over the epochs. |
| `P = computeLegendPanel(src, panel, E, G, ctx)` | `analysis/private` | A figure's legend panel: nothing to compute (it holds the figure's legend). |
| `P = computeProbeMapPanel(src, panel, E, G, ctx)` | `analysis/private` | A figure's probe map panel: the layer's units on the probe, colored by their value (units per site: the sites). |
| `P = computePsthPanel(src, panel, E, G, ctx)` | `analysis/private` | A figure's PSTH panel: each point layer's peri-event rate. |
| `P = computeRasterPanel(src, panel, E, G, ctx)` | `analysis/private` | A figure's raster panel: each point layer's spike trains over the epochs. |
| `P = computeRatePanel(src, panel, E, G, ctx)` | `analysis/private` | A figure's firing rate panel: each point layer's rate in every epoch window, per trial group. |
| `P = computeSpectrogramPanel(src, panel, E, G, ctx)` | `analysis/private` | A figure's spectrogram panel: one channel's or unit's multitaper power over time from the event (Chronux). |
| `P = computeSpectrumPanel(src, panel, E, G, ctx)` | `analysis/private` | A figure's power spectrum panel: each layer's multitaper spectra (Chronux). |
| `P = computeStrfPanel(src, panel, E, G, ctx)` | `analysis/private` | A figure's STRF panel: the spectrotemporal receptive field of a spike train from TORC or DMR stimuli. |
| `P = computeTrialDistPanel(src, panel, E, G, ctx)` | `analysis/private` | A figure's trial distribution panel: a trial measure per category and series. |
| `P = computeTrialHistPanel(src, panel, E, G, ctx)` | `analysis/private` | A figure's trial histogram panel: a trial measure's distribution per series. |
| `P = computeTrialPanel(src, panel, ctx, kind)` | `analysis/private` | A trial panel's layers: each trials layer's measure per trial, grouped, with its statistics. |
| `P = computeTrialScatterPanel(src, panel, E, G, ctx)` | `analysis/private` | A figure's trial scatter panel: one trial measure against another, per trial. |
| `P = computeTuningPanel(src, panel, E, G, ctx)` | `analysis/private` | A figure's tuning curve panel: each point layer's rate against a trial parameter. |
| `P = computeWaveformsPanel(src, panel, E, G, ctx)` | `analysis/private` | A figure's unit waveforms panel: the layer's units' mean waveforms and spikes. |
| `c = countBelow(s, x)` | `analysis/private` | Number of elements of sorted S strictly below each X. |
| `M = designColormap(style, fields, default, n)` | `analysis/private` | N colors of the plot design's colormap, else of a default one. |
| `hk = drawCoherencePanel(ax, P, look)` | `analysis/private` | Draw a figure's coherence panel: each pair's coherence per trial group, its phase under it. |
| `hk = drawContinuousPanel(ax, P, look)` | `analysis/private` | Draw a figure's continuous signal panel: each layer's epoch mean per trial group. |
| `hk = drawCorrMapPanel(ax, P, look)` | `analysis/private` | Draw a figure's unit correlation panel: one layer's pairwise correlations, for one trial group. |
| `hk = drawEventTracePanel(ax, P, look)` | `analysis/private` | Draw a figure's event-trace panel: a row per line, its intervals as bars or a logic level. |
| `hk = drawHeatmapPanel(ax, P, look)` | `analysis/private` | Draw a figure's heat map panel: one layer's units or channels by time, for one trial group. |
| `[L, hLegend] = drawImageStack(ax, x, y, Z, names, colors, spacing, role)` | `analysis/private` | Images over one x axis stacked as rows, the first on top, each with its group's color strip. |
| `hk = drawItpcPanel(ax, P, look)` | `analysis/private` | Draw a figure's phase coherence panel: the inter-trial phase coherence (ITPC) by frequency, or over time and frequency. |
| `hk = drawLegendPanel(ax, P, look)` | `analysis/private` | A figure's legend panel: its axes hidden, nothing drawn (renderFigure puts the figure's legend on them). |
| `N = drawNote(h, note, style)` | `analysis/private` | A panel's descriptive text: create it, tagged "note" (renderFigure). |
| `h = drawOnsetLines(ax, O, u, mode, colors, style, spans)` | `analysis/private` | A unit's response onset as vertical lines: one over every epoch, or each trial group's in its color. |
| `O = drawOverlays(h, overlays)` | `analysis/private` | A panel's overlay graphics: lines and patches in data units (renderFigure). |
| `hk = drawProbeMapPanel(ax, P, look)` | `analysis/private` | Draw a figure's probe map panel: the units' values on the probe, the observation ringed. |
| `hk = drawPsthPanel(ax, P, look)` | `analysis/private` | Draw a figure's PSTH panel: each layer's peri-event rate per trial group, events as latency lines. |
| `hk = drawRasterPanel(ax, P, look)` | `analysis/private` | Draw a figure's raster panel: a row per epoch for each unit, train or layer, events as marks. |
| `hk = drawRatePanel(ax, P, look)` | `analysis/private` | Draw a figure's firing rate panel: the trial groups along x, a bar, box or point cloud each. |
| `[hs, yTop] = drawSigBrackets(ax, pairs, xOf, yBase, step, style, color, opts)` | `analysis/private` | Brackets over pairs of levels, each with its stars, stacked so no two on one level overlap. |
| `hk = drawSpectrogramPanel(ax, P, look)` | `analysis/private` | Draw a figure's spectrogram panel: one channel's or unit's power over time and frequency, one trial group. |
| `hk = drawSpectrumPanel(ax, P, look)` | `analysis/private` | Draw a figure's power spectrum panel: each layer's spectra per trial group, overlaid. |
| `[step, base] = drawStack(ax, P, R, colors, style, look, show)` | `analysis/private` | One rate panel's groups in rows, the first on top, in the rows of a stackLayout. |
| `hk = drawStrfPanel(ax, P, look)` | `analysis/private` | Draw a figure's STRF panel: a spectrotemporal receptive field, its ripple transfer function or a DMR's CRH. |
| `hk = drawTrialDistPanel(ax, P, look)` | `analysis/private` | Draw a figure's trial distribution panel: one value per trial by category, as a swarm, boxes, violins, points or a line per series, with its group tests. |
| `hk = drawTrialHistPanel(ax, P, look)` | `analysis/private` | Draw a figure's trial histogram panel: the distribution of one value per trial, per series, as bars, an outline or the cumulative distribution. |
| `hk = drawTrialScatterPanel(ax, P, look)` | `analysis/private` | Draw a figure's trial scatter panel: one point per trial, its y measure against its x measure, per series, with fits and marginal histograms. |
| `hk = drawTuningPanel(ax, P, look)` | `analysis/private` | Draw a figure's tuning curve panel: the rate against a trial parameter, one curve per series. |
| `hk = drawWaveformsPanel(ax, P, look)` | `analysis/private` | Draw a figure's unit waveforms panel: the observed unit's waveform, or several units' means overlaid. |
| `I = epochIntervals(src, E, ref)` | `analysis/private` | The intervals (onset to offset) of an event reference's events in each epoch. |
| `[X, inside] = epochSamples(Y, base, s0, s1, cols)` | `analysis/private` | Cut one epoch of a signal, NaN where it leaves the recording. |
| `[lo, hi] = errorBounds(X, dim, type, nBoot, stat)` | `analysis/private` | The edges of an error band around the mean (or median) of X along DIM. |
| `hs = errorPatch(ax, t, lo, hi, color, group, style, role, band)` | `analysis/private` | An error band between LO and HI behind a trace, drawn as patches in the plot's look. |
| `[on, off, hit, line] = eventIntervals(src, ref, t, shift)` | `analysis/private` | The interval (onset and offset) of each event an event reference picked. |
| `C = eventsNear(src, ref, tA, trialA, direction, opts)` | `analysis/private` | The events of a reference after (or before) each of a set of events, nearest first. |
| `hk = figDrawResult(ax)` | `analysis/private` | What a figure panel's draw function returns, before it draws. |
| `[order, name] = figEpochOrder(R, o, u)` | `analysis/private` | A result's epochs in a raster's row order, top row first, and the rows' y label. |
| `[hs, labels] = figEventMarks(ax, P, look, groups, colorBy)` | `analysis/private` | A figure panel's events-marks layers as latency lines and a rug along the top edge. |
| `[color, ls] = figLayerLook(L, i, groupColor)` | `analysis/private` | The color and line style of one trace of a figure panel's layer. |
| `figLayerNotes(ax, P, look, drew, emptyText)` | `analysis/private` | Show in a figure panel that a layer, or the whole panel, is not drawn: a sign whose message says why. |
| `ls = figSeriesStyle(R, g, ls, L)` | `analysis/private` | A figure trace's line style when its result is merged across sessions with trial groups combined. |
| `R = figSliceGroup(R, g)` | `analysis/private` | A compute result cut to one trial group, for a renderer that draws its first group. |
| `[M, order, grp, name] = figTrialMatrix(R, o)` | `analysis/private` | One unit's epochs by time: its raster binned as its PSTH, and the epochs in a raster's order. |
| `A = figureArea(sz, opts)` | `analysis/private` | The page of a figure drawn on SZ pixels: inside its margin, and the area under its title band (pure). |
| `[txt, named] = figureAutoTitle(F, spec, titleVars)` | `analysis/private` | The figure's title: SPEC.title, else what it shows (autoTitle); an observation of one trial group adds its group. NAMED: it observes something with a label (not the dataset). |
| `b = figureBaselineHull(panels)` | `analysis/private` | [b0 b1] spanning the baseline windows of figure PANELS ([] = none): what epochTable must read. |
| `lim = figureBatchFor(B, id)` | `analysis/private` | The run's shared y range for panel ID (BatchYLim: id, lim), [] when it has none. |
| `[canvas, ax] = figureCanvas(target)` | `analysis/private` | What renderFigure lays a figure out on: TARGET emptied, or TARGET itself when it is an axes. |
| `[X, lay] = figureChronuxLayer(src, L, lay, ctx)` | `analysis/private` | One layer of a spectral figure panel read for the Chronux analyses: a signal's columns or spike trains. |
| `[D, follows] = figureDesignFor(design, userAesthetics)` | `analysis/private` | The design to draw in, and whether it is the user's choice (a new choice redraws it). |
| `tf = figureEditable(mode, target)` | `analysis/private` | Whether the right-click aesthetics editor goes on: "auto" = in a visible figure. |
| `ctx = figureEditContext(F, spec, target, opts, root, design, follows, txt)` | `analysis/private` | The right-click aesthetics editor's context of F drawn with SPEC on TARGET (PlotAesthetics.enableEditing): its redraw draws them again. |
| `P = figureEpochPlan(src, spec, LR)` | `analysis/private` | Which panels of a figure are aligned, and what their epochTable calls read. |
| `[type, nBoot] = figureErrorType(panel)` | `analysis/private` | The error a figure panel's compute makes for the bands or bars it draws. |
| `e = figureExtentOf(hk, ax, p)` | `analysis/private` | A panel's y extent as drawn (yLimMode panels only): the draw function's yExtent, else its axes' y limits. |
| `[j, layers] = figureFirstLayer(layers, label)` | `analysis/private` | The one layer a single-layer panel draws: its first enabled layer. |
| `W = figureFixedWindow(w)` | `analysis/private` | [pre post] of a fixed epoch window W, [] for any other (between events, or none). |
| `C = figureKeep(C, kind, key, v)` | `analysis/private` | Note in a figure compute's C.K what it made now: its KIND, KEY and value V (and its size), for figureReuse. |
| `R = figureKindRules(D, kind)` | `analysis/private` | A design's own rules for one kind of plot (its common rules apart). |
| `[spec, F, titleVars] = figureLabelFill(F, spec)` | `analysis/private` | A figure's texts with their special characters and label variables filled in for the result F: what renderFigure draws. |
| `txt = figureLabelSymbols(txt)` | `analysis/private` | A figure's text with its TeX character names, such as \mu or \pm, as the characters they name: "Amplitude (\muV)" is "Amplitude (µV)". |
| `[panels, S, C] = figureLatencies(spec, panels, C)` | `analysis/private` | A figure's first-spike latencies and response onsets: once per unit and alignment, handed to every panel that reads them. |
| `reason = figureLayerError(ME)` | `analysis/private` | A figure layer's skip reason from an error its data raised, or the error again. |
| `F = figureLayerFilters(L)` | `analysis/private` | The filters (a SignalFilter chain) a figure layer reads its signal through: 1x0 for none. |
| `it = figureLayerItems(L, obs, observe, chanMeta)` | `analysis/private` | What a figure layer reads for one observation: its units or its extract's columns. |
| `M = figureLayerMean(X, t, type, nBoot, over)` | `analysis/private` | A layer's mean over its units or channels, with a band across them (aggregate "mean"). |
| `r = figureLayerRate(L)` | `analysis/private` | The rate (Hz) a figure layer reads its signal at: its downsample, [] = the rate on file. |
| `figureLayout(canvas, S, opts)` | `analysis/private` | Lay out a figure renderFigure drew on CANVAS: each panel's axes and note band at its rect, the title and the legend; again whenever CANVAS changes size. |
| `[lh, ll] = figureLegendEntries(hks, types, G)` | `analysis/private` | The figure's legend: each group once (from the panel that draws the groups best), then the rest, each label once. |
| `look = figureLookFor(F, spec, p, P, style, colors, isTime)` | `analysis/private` | What a panel's draw function is given besides its result (figurePanelRegistry's LOOK). |
| `tf = figureOverEpochs(p)` | `analysis/private` | A coherence or phase coherence (itpc) panel drawn over time from the event (a coherogram on the aligned time base): a time panel. |
| `figurePickable(axs, fcn)` | `analysis/private` | A Ctrl+Click, Shift+Click (or right-click) on AXS or anything drawn in them calls FCN(CTRL, SHIFT): whether Ctrl and Shift were down. |
| `L = figurePlace(A, panels, opts)` | `analysis/private` | Where a figure's panels go in pixels: each rect's plot area, its labels kept clear of the neighbors and the page edge (pure). |
| `lay = figurePointLayer(src, L, lay, E, G, ctx, opts)` | `analysis/private` | One point-process layer of a raster, PSTH or heat map panel: units, detections or a line's events. |
| `[hit, v, C] = figureReuse(C, kind, key)` | `analysis/private` | The value a figure's compute keeps for this KIND and KEY, made earlier in this compute or in an earlier one (Reuse). |
| `lay = figureSignalLayer(src, L, lay, E, G, ctx, opts)` | `analysis/private` | One continuous layer of a continuous or heat map panel: LFP, MUA, SPIKE or AUX channels. |
| `[C, fx] = figureTestCases(root)` | `analysis/private` | Figures computed on a small synthetic dataset, one per panel type and per layout that matters (test data). |
| `hidden = figureTimeStack(axs, panels, isTime, labelSize, sided)` | `analysis/private` | One time axis for the time panels stacked flush on the page. |
| `[param, series] = figureTuningParam(options, selection, src)` | `analysis/private` | The trial parameters a figure's tuning panel draws: its x parameter and its series. |
| `name = figureUnitsName(meta, L)` | `analysis/private` | A point layer's automatic name: the unit's label, or how many units it holds. |
| `[ok, t] = followSequence(src, ref, x, prep)` | `analysis/private` | Which events an event reference's sequence follows, and the event aligned to. |
| `Y = gaussianSmooth(X, sigmaBins)` | `analysis/private` | Gaussian smoothing down the rows, renormalized at the edges. |
| `gridLabels(tl, axs, x, y, style)` | `analysis/private` | A grid's x and y labels, once for all its tiles: on its tiled layout. |
| `C = groupColors(values, ordinal)` | `analysis/private` | One RGB row per group. |
| `ls = groupLineStyles(R)` | `analysis/private` | Each group's line style: R.groups.lineStyle, else "-" for every group. |
| `C = groupPalette(G, style)` | `analysis/private` | Group colors: G.color, sampled from Style.Colormap, or one color. |
| `G = groupsFor(E, G)` | `analysis/private` | The groups table for epochs E: the one given, or one built from E. |
| `tf = hasLine(src, ref)` | `analysis/private` | The line of an event reference exists where the reference's scope looks for it. |
| `hideAxesToolbars(root)` | `analysis/private` | Turn off the axes toolbar (the icons shown over a plot on hover) of every axes under ROOT. |
| `hMain = histTrace(ax, t, e, m, base, color, look, lw, group, ls)` | `analysis/private` | One PSTH from BASE up: bars or a line, filled or not. |
| `s = htmlEscape(s)` | `analysis/private` | Text made safe to put inside HTML (&amp; &lt; &gt; " '). |
| `h = htmlTable(T, cls)` | `analysis/private` | A table as an HTML &lt;table&gt; (numbers to 6 significant digits, NaN as an empty cell). |
| `tf = inTimeColumn(look)` | `analysis/private` | True when another time panel (raster, PSTH, continuous, heat map, ...) shares a column of the page with this one. |
| `tf = isAuroc(R)` | `analysis/private` | True for a spikePSTH result whose curves are auROCs (BaselineMode "auroc": R.auroc set). |
| `tf = isOrdinalGroups(G)` | `analysis/private` | True when groups G have groupColors' ordered colors. |
| `B = latencyBoxStats(v)` | `analysis/private` | A box plot's statistics of latencies: quartiles, median, Tukey's whiskers and the outliers. |
| `fix = lineCleaner(src, r)` | `analysis/private` | A function that stitches and drops a line's intervals as an event reference asks. |
| `ref = lineCleanupFrom(ref, E, alignRef)` | `analysis/private` | An events layer's reference with its panel's stitching and refractory period for the same line. |
| `iv = lineIntervals(src, line, what)` | `analysis/private` | The [on off] intervals of a digital line over the whole recording. |
| `[y, Z, fRow] = logFrequencyRows(f, Z, maxRows)` | `analysis/private` | A map over frequency on rows evenly spaced in log10 frequency, for a log frequency axis. |
| `logFrequencyTicks(ax)` | `analysis/private` | Label a y axis of log10 frequency (logFrequencyRows' rows) in Hz, as a log axis is labeled. |
| `F = makeAnalysisFixture(root, opts)` | `analysis/private` | A small synthetic project run through the pipeline (test data). |
| `h = memberLines(ax, x, M, R, colors, style, labels)` | `analysis/private` | Each member session of a merged result (R.members) as a thin pale line, under its series' summary. |
| `M = memberRates(R, norm, p)` | `analysis/private` | The member sessions' rates (R.members.rate [nBins x nTiles x nMembers]) divided as normalizeRates divided the series. |
| `reason = missingStepLine(src, ref)` | `analysis/private` | "no line X" for the first step of an event reference's sequence whose line the recording lacks. |
| `modulationWindow(ax, R)` | `analysis/private` | Shade the auROC modulation window: the windows that decide each unit's call. |
| `[rate, sem, label, lo, hi, p] = normalizeRates(R, mode)` | `analysis/private` | R.rate / R.sem and the error band's edges divided per unit ("unitPeak") or per PSTH ("groupPeak"). |
| `s = observationShortLabel(obs)` | `analysis/private` | An observation's short label: "su12", "ch7", "dataset", "probe". |
| `c = paleColor(c, k, style)` | `analysis/private` | Color C taken share K of the way to the plot's ground. |
| `s = panelTypeWords(type)` | `analysis/private` | A panel type's name in running text, before "panel(s)": "probe map", "PSTH", "event-trace". |
| `[mode, lim] = panelYLimits(look)` | `analysis/private` | A figure panel's y-limit mode and the limits it draws at: options.yLimMode, its yLim, a run's batch range. |
| `[e, k, r, nNoSeq, failRows] = pickEvents(iv, ref, origin, after, src, prep)` | `analysis/private` | Apply an event reference to one set of intervals. |
| `pick = pickSettingItems(I, keys, id)` | `analysis/private` | The rows of I (figureSettingItems) that KEYS name. |
| `lgd = placeLegend(ax, handles, labels, style, tl, auto)` | `analysis/private` | A plot's legend, placed and dressed by Style. |
| `placeNote(N, note)` | `analysis/private` | Put a plot's note where its settings say, once its looks are final (renderFigure). |
| `[col, C, colQ] = probeColumns(x, shank, xq)` | `analysis/private` | The probe's physical shanks: its sites grouped by x, whatever their kcoords. |
| `o = probeOptions(popts)` | `analysis/private` | A probe figure's layout settings (Figure.probe) with every field: those POPTS lacks from the defaults. |
| `[shank, x, y] = probeSites(probe, ch)` | `analysis/private` | Shank and site position of recording channels from a probe map. |
| `L = probeTileLayout(PF, popts)` | `analysis/private` | Where a probe figure's tiles go on the page: each unit's (or channel's) tile at its site, in normalized units (pure). |
| `rows = rasterInto(ax, R, u, style, colors, sortBy, look)` | `analysis/private` | Draw unit U's raster from a spikePSTH result into AX. |
| `c = rasterMarkColor(color, m)` | `analysis/private` | The color of a raster's M-th event mark (rasterEvents.color). |
| `r = relativePath(fromFolder, file)` | `analysis/private` | A link from FROMFOLDER to FILE: relative, "/" separated, percent-encoded. |
| `[tl, ax] = renderLayout(target, nr, nc, style)` | `analysis/private` | A fresh nr x nc tiled layout in TARGET, or TARGET itself. |
| `style = renderStyle(s)` | `analysis/private` | A renderer's Style: the config's Style fields, normalized, and the plot design. |
| `[G, rest] = reportGroups(D)` | `analysis/private` | A report section's figures grouped by observation, for Report.Order "unit". |
| `sheets = reportSheets(counts, perSheet)` | `analysis/private` | Which pages share a sheet, for Report.FiguresPerPage. |
| `[lo, hi, E] = resultBounds(R, meanField)` | `analysis/private` | A compute result's error band: the edges R.err holds, or R.(MEANFIELD) +/- R.sem. |
| `v = resultVariables(R, key)` | `analysis/private` | The variables of dataset KEY in an epochMatrix result R, a struct of values (struct() when none). |
| `[labels, name] = rowLabels(R)` | `analysis/private` | Each group's value (its groupBy columns) and the parameter names: a stack's row labels. |
| `v = rowVariables(T, k)` | `analysis/private` | A dataset's variable values from row K of a table with var_&lt;name&gt; columns: a struct (probeDepth = 1200). |
| `[subject, day] = runnerIdentity(runner, keys)` | `analysis/private` | Each dataset's subject and recording day, as epochMatrix and DatasetBrowser list them. |
| `s = semOf(X, dim)` | `analysis/private` | Standard error of the mean along DIM, ignoring NaN (NaN when n &lt; 2). |
| `labels = shortUnitLabels(labels)` | `analysis/private` | Unit labels without the recording suffix they all share. |
| `labels = siteLabels(labels, meta, style)` | `analysis/private` | Unit or channel labels with their shank and / or depth appended. |
| `[s, out] = sortIdentity(out, folder, name)` | `analysis/private` | The sort a dataset uses now: its phy folder (relative to its output folder when inside it) and spike_times.npy's size. |
| `stackAxes(ax, L, labels, rightName)` | `analysis/private` | A line stack's y axes: each row named on the left, its top value on the right, the limits. |
| `h = stackBaseLines(ax, x, L, names, opts)` | `analysis/private` | A stack's row lines: a thin gray line along each row, behind its traces (role "stackBase"). |
| `L = stackLayout(lo, hi, spacing, opts)` | `analysis/private` | Where a panel's stacked rows go, the first on top, and how each row's values map onto the axis. |
| `h = stackMark(h, offset, scale)` | `analysis/private` | Note on what a stack's row drew how its values map onto the axis (appdata 'StackMap'). |
| `s = stackYName(what, L, units)` | `analysis/private` | A line stack's y label: what its rows are, and their scale. |
| `h = statText(ax, S, style, colors, labels, opts)` | `analysis/private` | A trial panel's group tests as text in a corner of its axes: a line per test, in its series' color. |
| `t1 = stopTimes(src, stop, t0, trial)` | `analysis/private` | The event of STOP following each epoch event (NaN when none). |
| `styleAxes(ax, style)` | `analysis/private` | Font size, box, grid and axis limits from a Style struct. |
| `s = svgText(txt, prefix)` | `analysis/private` | SVG text ready to inline in HTML, its ids made unique. |
| `h = tagPart(h, role, group, tile)` | `analysis/private` | Name what a renderer drew, for remembered aesthetics (PlotAesthetics). |
| `tileTicks(axs, style)` | `analysis/private` | Small tiles of a grid: smaller tick labels, at most three y ticks. |
| `edges = trialBinEdges(v, opts)` | `analysis/private` | One set of bin edges for a trial panel's values: histcounts' rule, a number of bins or a width; log-spaced on a log axis. |
| `h = trialBins(ax, edges, counts, color, opacity, role, group, opts)` | `analysis/private` | A histogram's bins drawn as bars: a bar of width 1 per bin on a linear axis, rectangles on a log one. |
| `D = trialDrawData(P, look)` | `analysis/private` | What a trial panel's draw function draws from: its computed layers' values stacked, the levels and their colors. |
| `[idx, G] = trialGrouping(how, src, V, G0, opts)` | `analysis/private` | The levels of one grouping dimension of a trial panel, and each value's level. |
| `trialNote(ax, notes, style)` | `analysis/private` | What a trial panel left out, in small gray text at its bottom right (role "layerNote"). |
| `layers = trialPanelStats(layers, panel)` | `analysis/private` | A trial panel's grouping and statistics over all its computed layers. |
| `s = trialParamShift(src, ref, trial)` | `analysis/private` | Each event's shift by its trial's value of REF.offsetParam, s. |
| `S = trialStats(V, cat, ser, opts)` | `analysis/private` | A trial panel's summary statistics, group tests, fits and correlations. |
| `labels = unitLabels(n, labels, meta)` | `analysis/private` | N labels: the ones given, else META.label, else "u1".."uN". |
| `V = variableColumns(T, idx)` | `analysis/private` | The dataset-variable columns (var_&lt;name&gt;) of table T at rows IDX; missing where IDX is 0. |
| `G = waveformGlyphs(W, P, X, Y, gw, gh, wave)` | `analysis/private` | Units' waveforms as glyphs centered on points: the coordinates of their lines, for a drawing on the probe. |
| `waveformInset(ax, W, u, opt, style, band)` | `analysis/private` | Unit U's waveform as a box at a compass point of AX. |
| `p = waveformParts(W, u, wave)` | `analysis/private` | What a waveform drawing shows of one unit: its mean, spikes and error band, in the time span drawn. |
| `[t, m, S] = waveformSpan(t, m, S, timeMs)` | `analysis/private` | A waveform's samples inside a time span: the x scale of a panel's waveform (options.waveform.timeMs). |
