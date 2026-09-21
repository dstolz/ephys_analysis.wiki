Everything the [analysis app](Analysis-App) does can be done from a script, at three levels. Each is usable without the next:

| Level | What you write | Use it to |
| --- | --- | --- |
| [Config + runner](#running-a-config) | load or build an `EphysAnalysisConfig`, run it with `EphysAnalysisRunner` | draw a saved set of figures over many datasets, e.g. after every pipeline run |
| [Generated scripts](#generated-scripts) | `EphysAnalysisScript.compact` / `.standalone` | reproduce an app session exactly, or see every call a run makes |
| [The functions](#calling-the-functions-directly) | `loadAnalysisSource`, `epochTable`, `spikePSTH`, `renderPSTH`, ... | your own alignment, your own figure layout, or numbers instead of figures |

The analysis module lives in the repository's `analysis` folder. It depends on the pipeline (it reads outputs through [`DatasetOutputs`](Loading-Outputs)); the pipeline never depends on it. `addpath_nogit('C:\src\ephys_analysis')` puts both on the path.

## Running a config

```matlab
cfg = EphysAnalysisConfig.load("D:\EPHYS\am_quicklook.json");   % saved from the app
r = EphysAnalysisRunner(cfg);      % finds the datasets (no data is loaded yet)
disp(r.plan())                     % dataset x plot, and why any plot is skipped
R = r.run();                       % compute, render, export, report
R(R.Status ~= "done", :)           % what was skipped or failed, and why
r.ReportFiles                      % the report(s) written
```

`EphysAnalysisRunner(cfg, ProgressFcn=, LogFcn=, Scan=true)` finds the config's datasets from `cfg.Source`: in project mode an `EphysProject` lists the recording folders (no header is read), in folders mode each folder becomes a `DatasetOutputs`. Every `DatasetOutputs` has `CacheData=true`, so a dataset's spikes and signals are read once and cleared after its plots.

| Member | Meaning |
| --- | --- |
| `plan(Datasets=, Plots=)` | table `Dataset`, `Plot`, `Kind`, `Source`, `Enabled`, `Reason`. Reads only each dataset's events and trials. `Reason` is a [skip reason](Analysis-App#why-is-my-plot-skipped) |
| `run(Datasets=, Plots=, Export=, Report=)` | runs, and returns (and keeps in `Results`) a table `Dataset`, `Plot`, `Kind`, `Status` (`done`, `skipped`, `error`, `cancelled`), `Message`, `Files`, `Seconds`. `Datasets` takes indices, keys or names; `Plots` takes plot ids (default: the enabled plots); `Export` / `Report` override `cfg.Export.Enabled` / `cfg.Report.Enabled` |
| `Outputs`, `Keys`, `Names` | one `DatasetOutputs`, key and name per dataset |
| `source(k)` | `loadAnalysisSource` of dataset `k` (index, key or name), loaded once and kept |
| `computePlot(src, spec)` | the one compute path: `[R, E, G]` for one plot on one dataset |
| `renderPlotFigures(R, spec, Target=, Page=)` | draws into a target, or returns one invisible export figure per page |
| `runDataset(k, Plots=, Export=, Report=)` | every plot on one dataset |
| `cancel()` | stop before the next plot; the rest are `cancelled` |
| `Report`, `ReportFiles` | the last run's report struct and the files written |
| `ProgressFcn`, `LogFcn` | `ProgressFcn(fraction, message)` before each plot; `LogFcn(message)` per line (default: print; `[]` = quiet) |

A plot that fails on one dataset is an `error` row; the other plots and datasets still run. `run` does not validate the config (the app does): call `cfg.validate()` first when the config was edited by hand.

### Changing a config in code

`EphysAnalysisConfig` is a value class: keep the result of every call. The fields are listed on [Analysis configs](Analysis-Configs).

```matlab
cfg = EphysAnalysisConfig.load("D:\EPHYS\am_quicklook.json");
cfg.Source.Selection = "list";
cfg.Source.Datasets = "SYNTH-01/SYNTH-01_260918_101500";        % one dataset key
cfg.Defaults.Selection = trialSelection(filter="Hit | Miss", groupBy="Depth");

% a firing-rate plot over each platform visit, baseline-subtracted
cfg = cfg.addPlot(struct( ...
    'kind', "rate", 'layout', "box", ...
    'ref', eventRef(line="Platform", edge="onset", scope="trial"), ...
    'window', epochWindow(mode="between", pre=0, post=0, ...
                          stop=eventRef(line="Platform", edge="offset", scope="trial")), ...
    'baseline', struct('Mode', "subtract", 'Window', [-0.5 0])), Id="rate_platform");

% a unit correlation of the peak rate, Spearman
cfg = cfg.addPlot(struct('kind', "corrmap", 'metric', "peak", 'correlation', "spearman"), Id="corr_peak");

k = cfg.plotIndex("psth_1");
cfg.Plots(k).histStyle = "line";          % PSTH drawn as a line
cfg.Plots(k).bins.SmoothSec = 0.005;      % 5 ms Gaussian (0 = none)

issues = cfg.validate();
assert(~any(issues.Severity == "error"))
R = EphysAnalysisRunner(cfg).run(Report=false);
```

`eventRef`, `epochWindow` and `trialSelection` fill every field you leave out from the defaults and check the rest, so they are the safe way to build those parts. A plot entry keeps `"default"` for `ref`, `window` or `selection` when you do not set them.

## Generated scripts

Two forms, as for pipeline configs ([Running pipelines from scripts](Running-Pipelines-from-Scripts)). In the app: **File → Generate script**. In code:

```matlab
EphysAnalysisScript.compact(cfg, File="D:\EPHYS\run_am_compact.m");        % cfg saved: uses cfg.File
EphysAnalysisScript.compact(cfg, ConfigFile="D:\EPHYS\am.json", File="run_am_compact.m");
txt = EphysAnalysisScript.standalone(cfg, File="D:\EPHYS\run_am_standalone.m");
```

Both return the script text; `File=` also writes it.

| Form | Contains | Needs |
| --- | --- | --- |
| **compact** | `cfg = EphysAnalysisConfig.load(...)`, a few commented overrides (formats, report format, group-by), then `EphysAnalysisRunner(cfg)`, `plan`, `run` and the report files | the saved config next to it. `compact` raises `EphysAnalysisScript:NoConfigFile` for a config that was never saved |
| **standalone** | the config JSON as a comment; the datasets (`EphysProject` and its keys, or the folder list); one fully resolved spec per plot (`spec1`, `spec2`, ... with `ref`, `window` and `selection` written out); the export and report settings; then, per dataset and plot, the calls `computePlot` makes, the export loop and the report calls | nothing but the repository. It never uses the runner, so it documents exactly what a run does |

A standalone script's loop body for a PSTH looks like this:

```matlab
    % --- psth_stim (psth) ---
    spec = spec1;
    reason = plotSkipReason(src, spec);   % what the dataset lacks for this plot
    if reason == ""
        try
            [E, G] = epochTable(src, spec.ref, Window=spec.window, Selection=spec.selection);
            [st, meta] = selectUnits(src, spec.units);
            R = spikePSTH(st, E, Window=[-0.2 0.8], BinSec=0.01, SmoothSec=0.01, Baseline=[], BaselineMode="none", ...
                MaskAfterStop=false, Raster=true, Groups=G, Meta=meta);
            R.epochs = E;
            ...
```

The test suite runs a compact and a standalone script of the same config into separate folders and requires pixel-identical figures and equivalent HTML reports. Run a generated script in a fresh MATLAB session with the repository on the path.

## Calling the functions directly

The runner is a thin sequence of public functions. Call them yourself to align differently, draw into your own figures, or keep the numbers.

```mermaid
flowchart LR
    OUT["DatasetOutputs<br/>(or an output folder)"] --> SRC["loadAnalysisSource<br/>events, trials, what exists"]
    SRC --> EP["epochTable<br/>eventRef + epochWindow<br/>+ trialSelection"]
    SRC --> SEL["selectUnits /<br/>selectChannels"]
    EP --> CMP["spikePSTH, evokedPotential,<br/>firingRate, tuningCurve,<br/>unitCorrelation, probeMapValues"]
    SEL --> CMP
    CMP --> RND["render* / renderPlot<br/>into any axes, panel or figure"]
    RND --> EXP["exportFigure<br/>png / eps / svg / pdf"]
    CMP --> REP["addReportFigure →<br/>writeHtmlReport / writePdfReport"]
```

The compute functions are pure (no file reading, no graphics); the renderers draw into a target you give them and never create figures. Their full signatures are on [Analysis functions](API-Analysis-Functions).

### Load a dataset and make epochs

```matlab
out = DatasetOutputs("E:\out\SYNTH-01_260918_101500", CacheData=true);   % or P.Datasets(k).outputs('CacheData', true)
src = loadAnalysisSource(out);          % a folder works too: loadAnalysisSource("E:\out\...")

src.lines                               % the digital lines: Line, Count, MeanDurationSec, First, Last, Inverted
src.paramNames                          % the Epsych2 parameters you can group and filter by

ref = eventRef(line="Stim", edge="onset", which="first", scope="trial");
win = epochWindow(pre=-0.2, post=0.8);
sel = trialSelection(filter="Hit | Miss", groupBy="Depth");
[E, G] = epochTable(src, ref, Window=win, Selection=sel);
```

`loadAnalysisSource` reads only what every analysis needs: the digital events (`src.events`, line → `[t_on t_off]` s, polarity applied), the paired trials (`src.trials`, `src.hasTrials`), the rate and duration, which signals and spikes exist (`src.signals`, `src.hasUnits`, `src.hasDetected`) and the probe map (`src.probe`). No signal and no spike time is loaded.

`E` has one row per epoch, in time order: `epoch`, `trial` (row of `src.trials`, `NaN` outside trials), `t0` (the event), `t1` (the stop event), `tStart`, `tStop`, `duration`, `complete`, `groupIndex`, `group`, and the `groupBy` parameters (plus any `Columns=`). `E.Properties.UserData` records the alignment and how many events were dropped. `G` has one row per group: `index`, `label`, `color`, `n` (epochs), `nTrials` and the parameter values. Pass `Incomplete="keep"` to keep epochs whose window leaves the recording.

### Units and channels

```matlab
[st, meta] = selectUnits(src, struct('source', "units", 'classes', "su"));   % sorted single units
[sd, md]   = selectUnits(src, struct('source', "detected", 'maxUnits', 8)); % threshold detections, one "unit" per channel
[Y, fs, cm] = selectChannels(src, "LFP");                                    % [nSamples x nChannels] single, µV
```

`st` is `{nUnits x 1}` spike times in seconds on the same clock as the events; `meta` has `label`, `unitId`, `class`, `channel`, `channelName`, `shank`, `x`, `y`, `nSpikes`. `cm` has `label`, `channel` (extract column), `recordingChannel`, `shank`, `x`, `y`, `units`. A whole signal is read at once (a MUA at 2 kHz × 64 channels × 1 h is about 1.8 GB), so load one signal at a time and call `out.clearCache()` between datasets.

### PSTH and raster

```matlab
R = spikePSTH(st, E, Window=[win.pre win.post], BinSec=0.01, SmoothSec=0.01, Groups=G, Meta=meta);

fig = figure;
renderPSTH(R, fig);                                   % grid: a tile per unit, raster above, groups as bars
fig2 = figure;
renderPSTH(R, fig2, HistStyle="line", Style=struct('MaxTiles', 9), Page=2);
figure; renderRaster(R, gcf);
```

`spikePSTH` options: `Window` (default `[-0.2 0.5]`), `BinSec` (0.01), `SmoothSec` (**0** here; the config's default is 0.01), `Baseline` `[b0 b1]`, `BaselineMode` (`none`, `subtract`, `zscore`, `percent`), `MaskAfterStop`, `Raster` (keep spike times for rasters, default true). `R.rate`, `R.sem` and `R.count` are `[nBins x nUnits x nGroups]` at bin centres `R.t`; `R.raster` holds every spike's time relative to its event.

### Evoked potential

```matlab
[Y, fs, cm] = selectChannels(src, "LFP");
V = evokedPotential(Y, fs, E, Window=[-0.1 0.5], Baseline=[-0.1 0], Groups=G, Meta=cm, Units=cm.units(1));
figure; renderEvoked(V, gcf, Layout="stack");         % or "butterfly", "grid"
```

`V.mean` and `V.sem` are `[nTime x nChannels x nGroups]` at `V.t`. `KeepEpochs=true` also returns every epoch (`V.data`).

### Firing rate and tuning

```matlab
F = firingRate(st, E, Baseline=[-0.2 0], Normalize="subtract", Groups=G, Meta=meta);
figure; renderRates(F, gcf, Layout="points");

[Et, Gt] = epochTable(src, ref, Window=win, Columns="Depth");   % Depth on every epoch
Ft = firingRate(st, Et, Groups=Gt, Meta=meta);
T = tuningCurve(Ft.rate, Et.Depth, Param="Depth", Meta=meta, Units=Ft.units);
figure; renderTuning(T, gcf, Layout="overlay");
```

`firingRate` counts spikes in each epoch's `[tStart, tStop)`, so it works with between windows. `F.rate` is `[nEpochs x nUnits]`; `F.meanRate` and `F.sem` are `[nUnits x nGroups]`.

### Unit correlation

```matlab
C = unitCorrelation(st, E, Metric="mean", Type="pearson", Groups=G, Meta=meta);
C.r(:, :, 1)                 % [nUnits x nUnits] correlation matrix of the first group
C.meanR                      % mean pairwise r per group
figure; renderCorrMap(C, gcf, Order="depth");

% peak binned rate, Spearman, baseline-subtracted, another colour map
C2 = unitCorrelation(st, E, Metric="peak", BinSec=0.01, SmoothSec=0.01, Type="spearman", ...
    Baseline=[-0.2 0], BaselineMode="subtract", Groups=G, Meta=meta);
figure; renderCorrMap(C2, gcf, Style=struct('HeatColormap', "turbo", 'CLim', [-0.5 0.5]));
```

`C.r` and `C.p` (two-sided, from the t distribution) are `[nUnits x nUnits x nGroups]`; `C.response` is the `[nEpochs x nUnits]` response that was correlated. A constant unit, or a group with fewer than 3 epochs, gives `NaN`. `blueWhiteRed(n)` is the diverging colour map `renderCorrMap` uses by default; use it anywhere, e.g. `colormap(gca, blueWhiteRed(256))`.

### Probe map

```matlab
U = unitSummary(src, Source="units");            % label, class, channel, shank, x, y, nSpikes, rateHz
P = probeMapValues(U, src.probe, Value="rate");  % one value per probe site
figure; renderProbeMap(P, [], gcf);
```

`rateHz` is `nSpikes / src.durationSec`: rates divide by the recording length, never by the time of the last spike.

### One call for any kind: renderPlot

`renderPlot(R, spec, target, Page=p)` picks the renderer from `spec.kind`, applies `spec.layout` and `spec.style`, and adds the title the app and the runner use. A partial spec is filled from the defaults:

```matlab
h = renderPlot(R, struct('kind', "psth", 'layout', "overlay", 'histStyle', "line"), figure);
n = plotPageCount(R, struct('kind', "psth"));     % pages of a grid (style.MaxTiles units per page)
```

To draw exactly what a config's plot draws, use the runner's compute path with that plot's spec:

```matlab
r = EphysAnalysisRunner(cfg);
spec = cfg.plotFor("psth_stim");            % every "default" resolved
[R, E, G] = r.computePlot(r.source(1), spec);
figs = r.renderPlotFigures(R, spec);        % one invisible export figure per page
```

### Export

```matlab
fig = newExportFigure(struct('FigureSizeCm', [18 12]));   % invisible, white, classic figure
renderPlot(R, struct('kind', "psth"), fig);
files = exportFigure(fig, "E:\out\figs\psth_stim", Format=["png" "svg" "pdf"], Dpi=150);
close(fig)
```

`exportFigure` writes `png` with `exportgraphics` at `Dpi`, `pdf` and `eps` as vector graphics (`Append=true` adds a page to an existing PDF) and `svg` with `print -dsvg -vector`, creating the folder. `figureFileName(pattern, tokens)` fills the [file-name tokens](Analysis-Configs#file-name-tokens) the runner uses.

## Reports

A report collects datasets and figures, then is written as one self-contained HTML file and / or a multi-page PDF. The MATLAB Report Generator is not needed.

```matlab
cfg = EphysAnalysisConfig.load("D:\EPHYS\am_quicklook.json");
r = EphysAnalysisRunner(cfg);
opts = cfg.Report;
opts.Format = "both";                        % keep results so the PDF can redraw them
report = newAnalysisReport(Title="Stim responses", Config=cfg.toStruct(), Export=cfg.Export, Options=opts);
for k = 1:numel(r.Outputs)
    src = r.source(k);
    report = addReportDataset(report, src);  % the dataset's summary tables
    for id = cfg.enabledPlots()
        spec = cfg.plotFor(id);
        reason = plotSkipReason(src, spec);
        if reason ~= ""
            report = addReportFigure(report, spec, [], Status="skipped", Message=reason);
            continue
        end
        report = addReportFigure(report, spec, r.computePlot(src, spec));
    end
    src.outputs.clearCache();
end
writeHtmlReport(report, "E:\out\stim_report.html");
writePdfReport(report, "E:\out\stim_report.pdf");
```

| Function | Does |
| --- | --- |
| `newAnalysisReport(Title=, Config=, Export=, Options=)` | an empty report. `Options` is a `Report` section (`Format`, `EmbedFormat`, `Dpi`, `Include*`); `Export.FigureSizeCm` sizes the figures |
| `addReportDataset(report, src)` | a section for one dataset with its summary tables (`reportSummaryTables`: recording, digital lines, trials, units, the ten highest-rate units) |
| `addReportFigure(report, spec, R, Files=, Status=, Message=)` | one plot in the last dataset: its caption (`plotCaption`), its pages, and links to exported `Files`. `R = []` with `Status="skipped"` or `"error"` lists a plot that was not drawn. `spec` needs an `id`: use `cfg.plotFor(id)` |
| `writeHtmlReport(report, file, EmbedFormat=, Dpi=)` | one HTML file: contents, a section per dataset, every page as base64 PNG or inline SVG, captions, the parameters (folded), the config (folded) |
| `writePdfReport(report, file)` | a title page, a summary page per dataset, and every plot drawn again as vector pages |

A report whose `Options.Format` is `"html"` keeps the rendered images and drops each result, so a long run does not hold every result in memory; such a report cannot be written as PDF. Set `Format` to `"pdf"` or `"both"` before adding figures if you want the PDF.

## Time base

- Continuous signals: row `k` of `Y` is at `t = (k-1)/fs`.
- Digital events and spike times are seconds on the same clock and compare directly.
- A signal is indexed at an event time with the event rule, `round(t * fs)`: offset 0 is the sample that produced the event, as in the Chronux export (`OnsetRule="event"`) and the pairing's `TrialOnsetSample_<SIG>` columns.
- PSTH bins are half-open `[a, b)` from `pre`: a spike exactly at `t0 + post` is not counted.

See [Output files](Output-Files#time-and-channel-conventions) for the conventions of the files themselves.

## Related

- [Analysis app](Analysis-App) and [Analysis configs](Analysis-Configs)
- [Loading outputs](Loading-Outputs): `DatasetOutputs`, units tables and trial-aligned analysis without this module
- [Synthetic test data](Synthetic-Test-Data): a project to try these examples on
- API: [EphysAnalysisConfig](API-EphysAnalysisConfig), [EphysAnalysisRunner](API-EphysAnalysisRunner), [EphysAnalysisScript](API-EphysAnalysisScript), [EphysAnalysisApp](API-EphysAnalysisApp), [Analysis functions](API-Analysis-Functions)
