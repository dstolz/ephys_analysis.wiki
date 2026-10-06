`EphysAnalysisRunner` is a `handle` class that runs an [`EphysAnalysisConfig`](API-EphysAnalysisConfig): it finds the config's datasets, and for every enabled plot on every dataset computes the result, draws it, exports the figure files and builds the report. It has no GUI: [`EphysAnalysisApp`](API-EphysAnalysisApp) drives one for its previews and runs, and [`EphysAnalysisScript`](API-EphysAnalysisScript) writes out the same steps as a script.

Source: [analysis/@EphysAnalysisRunner/EphysAnalysisRunner.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/EphysAnalysisRunner.m). How to use it from a script is on [Analysis scripting](Analysis-Scripting).

## Construction

```matlab
r = EphysAnalysisRunner(EphysAnalysisConfig.load("am.json"));   % finds the datasets at once
r = EphysAnalysisRunner(cfg, Scan=false);                        % call r.datasets() later
r = EphysAnalysisRunner(cfg, ProgressFcn=@(f, msg) ..., LogFcn=[]);
disp(r.plan());          % dataset x plot, and why a plot is skipped
R = r.run();             % compute, render, export, report
```

`datasets()` resolves `Config.Source`: in `"project"` mode an [`EphysProject`](API-EphysProject) over `Root` (with `OutputRoot`, `NamePattern` and the dataset selection), in `"folders"` mode the listed output folders. Each dataset becomes a [`DatasetOutputs`](API-DatasetOutputs) with `CacheData=true`, so a dataset's files are read once per run.

## Properties

| Property | Access | Meaning |
| --- | --- | --- |
| `Config` | public | the `EphysAnalysisConfig` |
| `ProgressFcn` | public | `ProgressFcn(fraction, message)`, called before each plot |
| `LogFcn` | public | `LogFcn(message)` per line; the default prints, `[]` is quiet |
| `Outputs`, `Keys`, `Names` | read-only | one `DatasetOutputs` per dataset, its key (root-relative, or the folder) and name |
| `Sources` | read-only | `containers.Map` from key to the [`loadAnalysisSource`](API-Analysis-Functions#loadanalysissource) struct, filled as datasets are used |
| `Project` | read-only | the `EphysProject` in project mode |
| `Results` | read-only | the last run: `Dataset`, `Plot`, `Kind`, `Status` (`done` \| `skipped` \| `error` \| `cancelled`), `Message`, `Files`, `Seconds` |
| `Report`, `ReportFiles` | read-only | the last run's report struct ([`newAnalysisReport`](API-Analysis-Functions#newanalysisreport)) and the files written |
| `RunRecordFile` | read-only | the run record the last run wrote (`""` = none) |
| `CancelRequested` | read-only | set by `cancel()` |

## One plot on one dataset

The runner has one compute path, and it is made of public functions, so a script can make the same calls ([API: Analysis functions](API-Analysis-Functions)):

```matlab
src = loadAnalysisSource(out);                                    % r.source(k)
[E, G] = epochTable(src, spec.ref, Window=spec.window, Selection=spec.selection);
[st, meta] = selectUnits(src, spec.units);                        % or selectChannels
R = spikePSTH(...);          % or evokedPotential / firingRate (+ tuningCurve) /
                             % unitCorrelation / unitSummary + probeMapValues
                             % (+ R.waveforms = unitWaveforms(...) when the plot shows them)
for p = 1:plotPageCount(R, spec)                                  % one page at a time
    fig = newExportFigure(cfg.Export, R, spec, Page=p);  renderPlot(R, spec, fig, Page=p);
    files = exportFigure(fig, fullfile(folder, plotFileName(cfg.Export.FilenamePattern, ...)), Format=..., Dpi=...);
    images{p} = reportImage(fig, report, Files=files);           % an HTML report
    pages(p)  = reportPdfPage(fig, report, Files=files);         % a PDF report
    close(fig)
end
report = addReportFigure(report, spec, R, Files=files, Images=images, Pages=pages);
```

and then `writeHtmlReport` / `writePdfReport`. Each page is drawn once: the PDF report is joined from the pages the run drew and exported (with the PDFBox library MATLAB ships), and no result is kept for it. `computePlot(src, spec)` is the compute half, `renderPlotFigures(R, spec)` the drawing half (into a given target, or one figure per page; a visible figure gets the right-click **Edit aesthetics...**), and `runDataset(k)` does both for every plot of dataset `k`, with export and the report entries.

## Methods

| Call | Does |
| --- | --- |
| `T = r.plan(...)` | which plot runs on which dataset, and why one is skipped ([`plotSkipReason`](API-Analysis-Functions#plotskipreason)); reads only the small parts of each dataset |
| `T = r.run(Datasets=, Plots=, Export=, Report=)` | runs `runDataset` on each dataset and returns (and keeps in `Results`) one row per dataset and plot. `Export` and `Report` default to `Config.Export.Enabled` and `Config.Report.Enabled`. One report over all datasets, or one per dataset with `Report.PerDataset` |
| `r.cancel()` | stops before the next plot: the next `progress` call throws `EphysAnalysisRunner:Cancelled` and the remaining rows are `cancelled` |
| `src = r.source(k)` | the analysis source of a dataset (index, key or name), loaded once |
| `r.index(key)` | a dataset's index from a key, name or index (0 = none) |
| `r.clearSources()` | forgets the loaded sources and every dataset's cached data |
| `r.outputRoot()`, `r.datasetFolder(k)` | the `{OutputRoot}` and `{OutputFolder}` tokens of the export and report folder patterns |

A plot that fails on one dataset is recorded as `error` with its message and the run goes on. The export folder is `Export.Folder` with its tokens filled (`{OutputFolder}`, `{OutputRoot}`, `{Root}`, `{Name}`, `{Date}`); with `Export.Overwrite` off, pages whose files all exist are not written again, nor drawn unless the report needs them. After each dataset its cached data is cleared. Every run that reaches a dataset ends by writing a run record (the config, the code version, the machine and `Results`) to `<report folder>/analysis_runs/<runId>_<name>.json` ([File formats](File-Formats#run-records)), and the reports show the code version.

For one table over every unit of every dataset (PSTHs, response tests, auROC called with one cutoff pooled over the whole family, tuning, quality metrics), pass the config or a runner that has found its datasets to [`populationAnalysis`](API-Analysis-Functions#populationanalysis).

## Error identifiers

| Identifier | Raised when |
| --- | --- |
| `EphysAnalysisRunner:BadSource` | `Source.Mode` is neither `"project"` nor `"folders"` |
| `EphysAnalysisRunner:NoRoot` | the project root does not exist |
| `EphysAnalysisRunner:NoFolder` | a listed output folder does not exist |
| `EphysAnalysisRunner:NoDataset` | `source` with a key, name or index no dataset has |
| `EphysAnalysisRunner:BadKind` | `computePlot` with an unknown plot kind |
| `EphysAnalysisRunner:Cancelled` | the run was cancelled |

Tested by [`test_EphysAnalysisRunner.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/test_EphysAnalysisRunner.m); see [Testing](Testing).

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [analysis/@EphysAnalysisRunner/EphysAnalysisRunner.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/EphysAnalysisRunner.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Config` | `EphysAnalysisConfig` = `EphysAnalysisConfig()` |  |  |
| `ProgressFcn` | = `[]` |  |  |
| `LogFcn` | = `@(msg) fprintf('%s\n', msg)` |  |  |
| `SearchDirs` | `(1,:) string` = `string.empty(1, 0)` |  |  |
| `CancelRequested` | `(1,1) logical` = `false` | SetAccess=protected |  |
| `Outputs` | = `DatasetOutputs.empty(1, 0)` | SetAccess=protected |  |
| `Keys` | `(1,:) string` = `string.empty(1, 0)` | SetAccess=protected |  |
| `Names` | `(1,:) string` = `string.empty(1, 0)` | SetAccess=protected |  |
| `Sources` | = `[]` | SetAccess=protected |  |
| `Project` | = `[]` | SetAccess=protected |  |
| `Results` | `table` = `EphysAnalysisRunner.emptyResults()` | SetAccess=protected |  |
| `Report` | = `[]` | SetAccess=protected |  |
| `ReportFiles` | `(1,:) string` = `string.empty(1, 0)` | SetAccess=protected |  |
| `RunRecordFile` | `(1,1) string` = `""` | SetAccess=protected | the run record the last run wrote ("" = none) |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = EphysAnalysisRunner(cfg, opts)`](#ephysanalysisrunnerephysanalysisrunner) | Draw, export and report an analysis config's plots. |

#### Public methods

| Method | Description |
| --- | --- |
| [`cancel(obj)`](#ephysanalysisrunnercancel) | Ask a running run() to stop before its next plot. |
| [`clearSources(obj)`](#ephysanalysisrunnerclearsources) | Forget the loaded sources and every dataset's cached data. |
| [`[R, E, G] = computePlot(obj, src, spec)`](#ephysanalysisrunnercomputeplot) | Compute one plot's result for one dataset: the one compute path. |
| [`f = datasetFolder(obj, k)`](#ephysanalysisrunnerdatasetfolder) | The {OutputFolder} token of dataset K: its output folder. |
| [`outs = datasets(obj)`](#ephysanalysisrunnerdatasets) | Find the config's datasets: one DatasetOutputs each. |
| [`k = index(obj, key)`](#ephysanalysisrunnerindex) | Dataset index of a key, a name or an index (0 = none). |
| [`log(obj, fmt, varargin)`](#ephysanalysisrunnerlog) | Send one formatted line to LogFcn (nothing when LogFcn is []). |
| [`root = outputRoot(obj)`](#ephysanalysisrunneroutputroot) | The {OutputRoot} token: Source.OutputRoot, else Root, |
| [`T = plan(obj, opts)`](#ephysanalysisrunnerplan) | Which plot runs on which dataset, and why one is skipped. |
| [`progress(obj, fraction, message)`](#ephysanalysisrunnerprogress) | Report progress; throw EphysAnalysisRunner:Cancelled after cancel(). |
| [`h = renderPlotFigures(obj, R, spec, opts)`](#ephysanalysisrunnerrenderplotfigures) | Draw one page of a computed plot into a target (the app's preview). |
| [`T = run(obj, opts)`](#ephysanalysisrunnerrun) | Run every enabled plot on every dataset; export and report. |
| [`rows = runDataset(obj, k, opts)`](#ephysanalysisrunnerrundataset) | Run the plots on one dataset: compute, render, export, report. |
| [`src = source(obj, k)`](#ephysanalysisrunnersource) | The analysis source of dataset K (an index, key or name), loaded once. |

#### Static methods

| Method | Description |
| --- | --- |
| [`T = emptyResults()`](#ephysanalysisrunneremptyresults) |  |
| [`files = reportFiles(cfg, tokens)`](#ephysanalysisrunnerreportfiles) | The report file(s) a run writes, for one dataset's folder tokens. |

#### Method details

##### EphysAnalysisRunner.EphysAnalysisRunner

```matlab
obj = EphysAnalysisRunner(cfg, opts)
```

Draw, export and report an analysis config's plots.

Source: [analysis/@EphysAnalysisRunner/EphysAnalysisRunner.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/EphysAnalysisRunner.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `cfg` | `(1,1) EphysAnalysisConfig` | `EphysAnalysisConfig()` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `ProgressFcn` |  | `[]` |  |
| `LogFcn` |  | `@(msg) fprintf('%s\n', msg)` |  |
| `SearchDirs` | `(1,:) string` | `string.empty(1, 0)` |  |
| `Scan` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  r = EphysAnalysisRunner(cfg) finds the config's datasets (an
  EphysProject's recordings, or a list of output folders) and runs its
  plots over them. It has no GUI: EphysAnalysisApp drives one for its
  previews and runs, and EphysAnalysisScript writes out the same steps
  as a script.

    r = EphysAnalysisRunner(EphysAnalysisConfig.load("am.json"));
    disp(r.plan());          % dataset x plot, and why a plot is skipped
    R = r.run();             % compute, render, export, report

  One plot on one dataset is always the same sequence of public calls
  (see computePlot, runDataset):
    src = loadAnalysisSource(out)
    [E, G] = epochTable(src, spec.ref, Window=, Selection=, Baseline=)
    [st, meta] = selectUnits(src, spec.units, Ref=, Selection=)   (or selectChannels)
    R = spikePSTH / evokedPotential / firingRate (+ tuningCurve) /
        unitSummary + probeMapValues
    per page, one at a time:
      fig = newExportFigure(cfg.Export, R, spec, Page=p); h = renderPlot(R, spec, fig, Page=p)
      exportFigure(fig, <folder>/<plotFileName(...)>, Format=, Dpi=)
      reportImage(fig, report, Title=h.title, Files=)   (HTML report)
      reportPdfPage(fig, report, Files=)                (PDF report)
    addReportFigure(report, spec, R, Files=, Images=, Pages=)
  and then writeHtmlReport / writePdfReport. The app previews a page
  with renderPlotFigures.

  Properties
    Config        the EphysAnalysisConfig
    ProgressFcn   ProgressFcn(fraction, message), called before each
                  dataset and plot; FRACTION is how far the whole run
                  is (dataset j of n spans [(j-1)/n, j/n], its plots
                  share it). cancel() makes the next call throw
                  EphysAnalysisRunner:Cancelled
    LogFcn        LogFcn(message) per line (default: print); [] = quiet
    SearchDirs    further folders each dataset's outputs are searched in
                  (DatasetOutputs SearchDirs), e.g. a pipeline's
                  Signals / Spikes OutputDir; set before datasets()
    Outputs       DatasetOutputs per dataset (CacheData=true)
    Keys, Names   dataset keys (root-relative, or the folder) and names
    Sources       containers.Map key -> loadAnalysisSource struct
    Results       last run: Dataset, Plot, Kind, Status (done |
                  skipped | error | cancelled), Message, Files, Seconds
    Report        the last run's report struct (newAnalysisReport)
    ReportFiles   the report files the last run wrote
    RunRecordFile the run record the last run wrote: the config, the code
                  version, MATLAB, host, user and the Results rows, in
                  <report folder>/analysis_runs (see run)

  See also EphysAnalysisConfig, EphysAnalysisScript, EphysAnalysisApp.

Constructor:
  Find the config's datasets (Scan=false: later, with datasets()).
```

</details>

##### EphysAnalysisRunner.cancel

```matlab
cancel(obj)
```

Ask a running run() to stop before its next plot.

Source: [analysis/@EphysAnalysisRunner/cancel.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/cancel.m)

<details><summary>Help text</summary>

```text
  The plot being drawn finishes; the next progress() call throws
  EphysAnalysisRunner:Cancelled and run() marks what is left "cancelled".
```

</details>

##### EphysAnalysisRunner.clearSources

```matlab
clearSources(obj)
```

Forget the loaded sources and every dataset's cached data.

##### EphysAnalysisRunner.computePlot

```matlab
[R, E, G] = computePlot(obj, src, spec)
```

Compute one plot's result for one dataset: the one compute path.

Source: [analysis/@EphysAnalysisRunner/computePlot.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/computePlot.m)

<details><summary>Help text</summary>

```text
  [R, E, G] = r.computePlot(SRC, SPEC) with SRC from source() and SPEC from
  Config.plotFor(id):
    psth / raster / heatmap of spikes
        [E, G] = epochTable(src, spec.ref, Window=spec.window, Selection=spec.selection,
            Baseline=, Columns=spec.rasterSort) (the artifact test covers a
            baseline outside the window; Columns only for a trial parameter)
        [st, meta] = selectUnits(src, spec.units, Ref=spec.ref, Selection=spec.selection)
            (Ref / Selection: the events of an enabled units.response test)
        R = spikePSTH(st, E, Window=[pre post], BinSec=, SmoothSec=, Measure=,
            Baseline=, BaselineMode=, MaskAfterStop=, Raster=, Groups=G, Meta=meta,
            Auroc=spec.auroc) (Auroc: baseline Mode "auroc")
    evoked / heatmap of a signal
        [E, G] = epochTable(...)
        [Y, fs, meta] = selectChannels(src, spec.source, Channels=spec.channels)
        R = evokedPotential(Y, fs, E, Window=[pre post], Baseline=, Groups=G,
            Meta=meta, Units=)
    rate      firingRate(st, E, Measure=, Baseline=, Normalize=spec.baseline.Mode, ...)
    tuning    epochTable(..., Columns=[param seriesParam]), firingRate, then
              tuningCurve(F.rate, E.(param), Series=E.(seriesParam), ...)
    corrmap   unitCorrelation(st, E, Metric=spec.metric, Type=spec.correlation,
              BinSec=, SmoothSec=, Baseline=, BaselineMode=, Groups=G, Meta=meta)
    probemap  probeMapValues(unitSummary(src, Source=, Units=, Ref=, Selection=), src.probe, Value=)
  A raster, or a PSTH or tuning grid, of spikes with spec.waveform.mode
  other than "off" also gets R.waveforms = unitWaveforms(src, R.meta,
  Source=spec.source, MaxSpikes=spec.waveform.maxSpikes): the units it
  kept, in its order.
  R also gets epochs (E), dataset (the name) and spec. EphysAnalysisScript
  writes these same calls out.

  See also EphysAnalysisRunner.renderPlotFigures, EphysAnalysisRunner.runDataset.
```

</details>

##### EphysAnalysisRunner.datasetFolder

```matlab
f = datasetFolder(obj, k)
```

The {OutputFolder} token of dataset K: its output folder.

##### EphysAnalysisRunner.datasets

```matlab
outs = datasets(obj)
```

Find the config's datasets: one DatasetOutputs each.

Source: [analysis/@EphysAnalysisRunner/datasets.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/datasets.m)

<details><summary>Help text</summary>

```text
  OUTS = r.datasets() reads Config.Source and sets Outputs, Keys and
  Names (and forgets any loaded source):
    "project"  EphysProject(Root, OutputRoot=, NamePattern=, ReaderOptions=)
               finds the recording folders (only their folders: no header is
               read; Recordings says whether an Open Ephys session with
               several recordings is one dataset or one per recording, as in
               the pipeline config); each dataset's outputs are found under
               its output folder and recording folder. Selection "list"
               keeps the Datasets keys (root-relative folders)
    "folders"  DatasetOutputs(folder) for each of Folders; the key is the
               folder, the name its last part
  Every DatasetOutputs has CacheData=true: a plot's spikes and signals
  are read once per dataset; runDataset clears them afterwards. Each also
  searches r.SearchDirs (a pipeline's step output folders).

  See also EphysAnalysisRunner.source, DatasetOutputs, EphysProject.
```

</details>

##### EphysAnalysisRunner.emptyResults

```matlab
T = emptyResults()
```

##### EphysAnalysisRunner.index

```matlab
k = index(obj, key)
```

Dataset index of a key, a name or an index (0 = none).

##### EphysAnalysisRunner.log

```matlab
log(obj, fmt, varargin)
```

Send one formatted line to LogFcn (nothing when LogFcn is []).

Source: [analysis/@EphysAnalysisRunner/log.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/log.m)

##### EphysAnalysisRunner.outputRoot

```matlab
root = outputRoot(obj)
```

The {OutputRoot} token: Source.OutputRoot, else Root,

<details><summary>Help text</summary>

```text
  else the folder above the first dataset's output folder.
```

</details>

##### EphysAnalysisRunner.plan

```matlab
T = plan(obj, opts)
```

Which plot runs on which dataset, and why one is skipped.

Source: [analysis/@EphysAnalysisRunner/plan.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/plan.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Datasets` |  | `[]` |  |
| `Plots` | `(1,:) string` | `string.empty(1, 0)` |  |

<details><summary>Help text</summary>

```text
  T = r.plan() has one row per dataset and plot: Dataset, Plot, Kind,
  Source, Enabled (it will run) and Reason (why not: "disabled", "no
  sorted units", "no LFP extract", "no paired trials", "no line X", "no
  trial parameter X", "no probe map", or a dataset that cannot be read).
  Reading each dataset's source is cheap (no signals or spikes).

  Options: Datasets (indices, keys or names; default all), Plots (ids;
  default every plot).

  See also plotSkipReason, EphysAnalysisRunner.run.
```

</details>

##### EphysAnalysisRunner.progress

```matlab
progress(obj, fraction, message)
```

Report progress; throw EphysAnalysisRunner:Cancelled after cancel().

Source: [analysis/@EphysAnalysisRunner/progress.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/progress.m)

<details><summary>Help text</summary>

```text
  Calls ProgressFcn(fraction, message) when set. The ProgressFcn may call
  cancel() itself (e.g. from a cancelable progress dialog).
```

</details>

##### EphysAnalysisRunner.renderPlotFigures

```matlab
h = renderPlotFigures(obj, R, spec, opts)
```

Draw one page of a computed plot into a target (the app's preview).

Source: [analysis/@EphysAnalysisRunner/renderPlotFigures.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/renderPlotFigures.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `R` | `(1,1) struct` | *(required)* |  |
| `spec` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Target` |  | `[]` |  |
| `Page` | `(1,1) double` | `1` | `mustBePositive, mustBeInteger` |
| `OnRemember` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  H = r.renderPlotFigures(R, SPEC, Target=T, Page=P) draws page P into T
  (an axes, uiaxes, panel, ...) with renderPlot and returns its H.
  OnRemember= is passed on to renderPlot (the aesthetics editor saves the
  plot's rules through it). Runs
  draw each page into its own newExportFigure instead, one at a time
  (runDataset). The axes are not linked: one linkaxes call over a PSTH
  page's rasters and rates adds about half its drawing time.

  See also renderPlot, plotPageCount, EphysAnalysisRunner.runDataset.
```

</details>

##### EphysAnalysisRunner.reportFiles

```matlab
files = reportFiles(cfg, tokens)
```

The report file(s) a run writes, for one dataset's folder tokens.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `cfg` | `(1,1) EphysAnalysisConfig` | *(required)* |  |
| `tokens` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  FILES = EphysAnalysisRunner.reportFiles(CFG, TOKENS):
  Report.Folder filled with TOKENS (OutputFolder, OutputRoot,
  Root, Name; figureFileName Kind "folder"), Report.FileName,
  "_<Name>" with Report.PerDataset, then ".html" and / or ".pdf"
  as Report.Format says. TOKENS are those of the first dataset
  for a report over all of them (run).
```

</details>

##### EphysAnalysisRunner.run

```matlab
T = run(obj, opts)
```

Run every enabled plot on every dataset; export and report.

Source: [analysis/@EphysAnalysisRunner/run.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/run.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Datasets` |  | `[]` |  |
| `Plots` | `(1,:) string` | `string.empty(1, 0)` |  |
| `Export` |  | `[]` |  |
| `Report` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  T = r.run(Datasets=, Plots=, Export=, Report=) runs runDataset on each
  dataset in turn and returns (and keeps in r.Results) one row per dataset
  and plot: Dataset, Plot, Kind, Status (done | skipped | error |
  cancelled), Message, Files, Seconds. With Report it builds the report
  (newAnalysisReport) and writes it (Report.Format: html, pdf or both)
  to Report.Folder / Report.FileName -- one report over all datasets, or
  one per dataset with Report.PerDataset. The written files are in
  r.ReportFiles. ProgressFcn hears how far the whole run is: dataset j of
  n starts at (j-1)/n and its plots share its 1/n. cancel() stops before
  the next plot; the rest are "cancelled". Every run that reaches a
  dataset ends by writing a run record (config, code version, machine, Results) to
  <report folder>/analysis_runs (r.RunRecordFile).

  Options
    Datasets  indices, keys or names (default all)
    Plots     plot ids (default Config.enabledPlots())
    Export    write figure files (default Config.Export.Enabled)
    Report    write the report (default Config.Report.Enabled)

  See also EphysAnalysisRunner.runDataset, EphysAnalysisRunner.plan,
  writeHtmlReport, writePdfReport.
```

</details>

##### EphysAnalysisRunner.runDataset

```matlab
rows = runDataset(obj, k, opts)
```

Run the plots on one dataset: compute, render, export, report.

Source: [analysis/@EphysAnalysisRunner/runDataset.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/runDataset.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `k` | `(1,1) double` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Plots` | `(1,:) string` | `string.empty(1, 0)` |  |
| `Export` | `(1,1) logical` | `true` |  |
| `Report` | `(1,1) logical` | `false` |  |
| `Span` | `(1,2) double` | `[0 1]` |  |

<details><summary>Help text</summary>

```text
  ROWS = r.runDataset(K, Plots=IDS, Export=TF, Report=TF) runs each plot on
  dataset K, appends a Results row per plot as it goes and returns them.
  After cancel() the plots left are "cancelled" rows and
  EphysAnalysisRunner:Cancelled is rethrown. For every plot that the dataset
  supports (plotSkipReason) it is always this sequence of public calls:
    R = r.computePlot(src, spec)
    for each page p of plotPageCount(R, spec), one figure at a time:  (Export)
      fig = newExportFigure(Export, R, spec, Page=p); h = renderPlot(R, spec, fig, Page=p)
      files = [files exportFigure(fig, <folder>/<name>, Format=, Dpi=)]
      images{p} = reportImage(fig, report, Title=h.title, Files=)   (an HTML report)
      pages(p) = reportPdfPage(fig, report, Files=)                 (a PDF report)
      close(fig)
    report = addReportFigure(report, spec, R, Files=files, Images=images, Pages=pages)  (Report)
  The folder is Export.Folder with {OutputFolder} (this dataset's output
  folder), {OutputRoot}, {Root}, {Name} and {Date} filled; the name is
  plotFileName(Export.FilenamePattern, ...) (the page's tokens, and
  "_p<page>" for a paged plot whose pattern does not tell its pages
  apart). With Export.Overwrite off, a page whose files all exist is not
  written again, nor drawn unless the report needs its image or page.
  Without Export the report draws its own (addReportFigure). A
  plot that fails is an "error" row (its open page is closed); the
  others still run. Afterwards the dataset's cached data is cleared.
  The report (Report) is r.Report, started by run(). Span=[a b] is the
  share of a longer run this dataset covers (run passes it): plot j of m
  reports progress a + (b - a) * (j-1)/m (default [0 1]).

  See also EphysAnalysisRunner.run, EphysAnalysisRunner.computePlot.
```

</details>

##### EphysAnalysisRunner.source

```matlab
src = source(obj, k)
```

The analysis source of dataset K (an index, key or name), loaded once.

Source: [analysis/@EphysAnalysisRunner/source.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/source.m)

<details><summary>Help text</summary>

```text
  SRC = r.source(K) is loadAnalysisSource(r.Outputs(K), Key=r.Keys(K)),
  kept in r.Sources until datasets() or clearSources().

  See also loadAnalysisSource, EphysAnalysisRunner.datasets.
```

</details>
