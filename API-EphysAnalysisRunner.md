`EphysAnalysisRunner` is a `handle` class that runs an [`EphysAnalysisConfig`](API-EphysAnalysisConfig): it finds the config's datasets, and for every enabled figure on every dataset computes the result, draws it page by page, exports the figure files and builds the report; then it draws the session figures across the datasets. It has no GUI: the analysis app, [`EphysFigGenApp`](API-EphysFigGenApp), drives one for its previews and runs, and [`EphysAnalysisScript`](API-EphysAnalysisScript) writes out the same steps as a script.

Source: [analysis/@EphysAnalysisRunner/EphysAnalysisRunner.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/EphysAnalysisRunner.m). How to use it from a script is on [Analysis scripting](Analysis-Scripting#runner).

<!-- toc -->
**Contents**

- [Construction](#construction)
- [Properties](#properties)
- [One figure on one dataset](#one-figure-on-one-dataset)
- [Methods](#methods)
- [Error identifiers](#error-identifiers)
- [Reference](#reference)

<!-- /toc -->

## Construction

```matlab
r = EphysAnalysisRunner(EphysAnalysisConfig.load("am.json"));   % finds the datasets at once
r = EphysAnalysisRunner(cfg, Scan=false);                        % call r.datasets() later
r = EphysAnalysisRunner(cfg, ProgressFcn=@(f, msg) ..., LogFcn=[]);
disp(r.plan());          % dataset x figure, and why a figure is skipped
R = r.run();             % compute, render, export, report
```

`datasets()` resolves `Config.Source`: in `"project"` mode an [`EphysProject`](API-EphysProject) over `Root` (with `OutputRoot`, `NamePattern` and the dataset selection), in `"folders"` mode the listed output folders. Each dataset becomes a [`DatasetOutputs`](API-DatasetOutputs) with `CacheData=true`, so a dataset's files are read once per run. `SearchDirs` are further folders to look for a dataset's outputs in. Every figure reads its signals at the rates `Source.Downsample` sets and through the filters `Source.SignalFilter` sets.

## Properties

| Property | Access | Meaning |
| --- | --- | --- |
| `Config` | public | the `EphysAnalysisConfig` |
| `ProgressFcn` | public | `ProgressFcn(fraction, message)`, called before each dataset, figure and figure observation |
| `PollFcn` | public | called at `computeFigure`'s checkpoints, so a caller (the app's preview) can cancel a long compute |
| `LogFcn` | public | `LogFcn(message)` per line; the default prints, `[]` is quiet |
| `Workers` | public | process workers that draw and write the pages (0, the default = every page in this MATLAB; Parallel Computing Toolbox) |
| `SearchDirs` | public | further folders each dataset's outputs are searched in; set before `datasets()` |
| `Outputs`, `Keys`, `Names` | read-only | one `DatasetOutputs` per dataset, its key (root-relative, or the folder) and name |
| `Sources` | read-only | the [`loadAnalysisSource`](API-Analysis-Functions#loadanalysissource) struct of each dataset, by key, filled as datasets are used |
| `Project` | read-only | the `EphysProject` in project mode |
| `Results` | read-only | the last run: `Dataset`, `Plot` (the figure's id), `Kind`, `Status` (`done` \| `skipped` \| `error` \| `canceled`), `Message`, `Files`, `Seconds` |
| `Report`, `ReportFiles` | read-only | the last run's report struct ([`newAnalysisReport`](API-Analysis-Functions#newanalysisreport)) and the files written |
| `RunRecordFile` | read-only | the run record the last run wrote (`""` = none) |
| `BatchYLim` | read-only | the y ranges the last run shared across observations (panels with `yLimMode` `"batch"`) |
| `CancelRequested` | read-only | set by `cancel()` |

## One figure on one dataset

The runner has one compute path, and it is made of public functions, so a script can make the same calls ([API: Analysis functions](API-Analysis-Functions)):

```matlab
src = loadAnalysisSource(out);                                    % r.source(k)
spec = cfg.figureFor(id);                                         % every "default" resolved
T = figureObservations(src, spec);                                % its units, channels or the dataset
F = figureCompute(src, spec, Observation=T(1, :));                % every panel's layers, no graphics
fig = newExportFigure(cfg.Export, F, spec);  renderFigure(F, spec, fig);
files = exportFigure(fig, fullfile(folder, figureOutputName(...)), Format=..., Dpi=...);
images{1} = reportImage(fig, report, Files=files);                % an HTML report
pages(1)  = reportPdfPage(fig, report, Files=files);              % a PDF report
close(fig)
report = addReportFigure(report, spec, F, Files=files, Images=images, Pages=pages, Caption=figureCaption(...));
```

and then `writeHtmlReport` / `writePdfReport`. Each page is drawn once: the PDF report is joined from the pages the run drew and exported, and no result is kept for it. `computeFigure(src, spec, Observation=)` is the compute half (`figureCompute` with the runner's cancel checkpoint), `computeProbeFigure` and `computeSessionFigure` the probe and session variants, and `runDataset(k)` does the drawing, export and report entries for every figure of dataset `k`.

## Methods

| Call | Does |
| --- | --- |
| `T = r.plan(Datasets=, Figures=, SessionFigures=)` | which figure runs on which dataset, and why one is skipped ([`figureSkipReason`](API-Analysis-Functions#figureskipreason)); reads only the small parts of each dataset |
| `T = r.run(Datasets=, Figures=, SessionFigures=, Export=, Report=)` | runs `runDataset` on each dataset, then each session figure over the datasets, and returns (and keeps in `Results`) one row per dataset and figure. `Export` and `Report` default to `Config.Export.Enabled` and `Config.Report.Enabled`. One report over all datasets, or one per dataset with `Report.PerDataset` |
| `r.cancel()` | stops before the next figure observation: the next `progress` call throws `EphysAnalysisRunner:Canceled` and the remaining rows are `canceled` |
| `src = r.source(k)` | the analysis source of a dataset (index, key or name), loaded once |
| `r.index(key)` | a dataset's index from a key, name or index (0 = none) |
| `r.clearSources()` | forgets the loaded sources, every dataset's cached data and what the preview kept |
| `r.outputRoot()`, `r.datasetFolder(k)` | the `{OutputRoot}` and `{OutputFolder}` tokens of the export and report folder patterns |
| `S = r.sessionTable(idx)`, `r.runSessionFigure(id, idx)` | the datasets by date, with their subjects, tags, variables and stars; one session figure across them |

A figure that fails on one dataset is recorded as `error` with its message and the run goes on. The export folder is `Export.Folder` with its tokens filled (`{OutputFolder}`, `{OutputRoot}`, `{Root}`, `{Name}`, `{Date}`); with `Export.Overwrite` off, pages whose files all exist are not written again, nor drawn unless the report needs them. After each dataset its cached data is cleared. Every run that reaches a dataset ends by writing a run record (the config, the code version, the machine and `Results`) to `<report folder>/analysis_runs/<runId>_<name>.json` ([File formats](File-Formats#run-records)), and the reports show the code version. With the lab database set up on the computer, the run is also recorded there, with the files it read and wrote.

For one table over every unit of every dataset (PSTHs, response tests, auROC called with one cutoff pooled over the whole family, tuning, quality metrics), pass the config or a runner that has found its datasets to [`populationAnalysis`](API-Analysis-Functions#populationanalysis).

## Error identifiers

| Identifier | Raised when |
| --- | --- |
| `EphysAnalysisRunner:BadSource` | `Source.Mode` is neither `"project"` nor `"folders"` |
| `EphysAnalysisRunner:NoRoot` | the project root does not exist |
| `EphysAnalysisRunner:NoFolder` | a listed output folder does not exist |
| `EphysAnalysisRunner:NoDataset` | `source` with a key, name or index no dataset has |
| `EphysAnalysisRunner:NoObservation` | a session figure with no observation matched across the sessions, or `figureCompute` on a figure with none |
| `EphysAnalysisRunner:FigureSkipped` | `figureCompute` on a figure that cannot be computed for the dataset (its reason is the message) |
| `EphysAnalysisRunner:Canceled` | the run was canceled |

The warning `EphysAnalysisRunner:UnknownDataset` names a key in `Source.Datasets` that the project does not have; it is skipped.

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [analysis/@EphysAnalysisRunner/EphysAnalysisRunner.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/EphysAnalysisRunner.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Config` | `EphysAnalysisConfig` = `EphysAnalysisConfig()` |  |  |
| `ProgressFcn` | = `[]` |  |  |
| `PollFcn` | = `[]` |  |  |
| `LogFcn` | = `@(msg) fprintf('%s\n', msg)` |  |  |
| `SearchDirs` | `(1,:) string` = `string.empty(1, 0)` |  |  |
| `Workers` | `(1,1) double {mustBeInteger, mustBeNonnegative}` = `0` |  | process workers that draw the pages (0 = here) |
| `CancelRequested` | `(1,1) logical` = `false` | SetAccess=protected |  |
| `Outputs` | = `DatasetOutputs.empty(1, 0)` | SetAccess=protected |  |
| `Keys` | `(1,:) string` = `string.empty(1, 0)` | SetAccess=protected |  |
| `Names` | `(1,:) string` = `string.empty(1, 0)` | SetAccess=protected |  |
| `Sources` | = `[]` | SetAccess=protected |  |
| `Project` | = `[]` | SetAccess=protected |  |
| `Results` | `table` = `EphysAnalysisRunner.emptyResults()` | SetAccess=protected |  |
| `Report` | = `[]` | SetAccess=protected |  |
| `ReportFiles` | `(1,:) string` = `string.empty(1, 0)` | SetAccess=protected |  |
| `KeptFiles` | `(1,:) string` = `string.empty(1, 0)` | SetAccess=protected | the last run's figure files kept from an earlier run (Export.Overwrite off) |
| `WrittenFiles` | `(1,:) string` = `string.empty(1, 0)` | SetAccess=protected | the figure files the last run wrote (noteWritten): a page whose file is one of them is not written again |
| `RunRecordFile` | `(1,1) string` = `""` | SetAccess=protected | the run record the last run wrote ("" = none) |
| `BatchYLim` | = `struct('figure', cell(1, 0), 'id', cell(1, 0), 'lim', cell(1, 0), 'n', cell(1, 0))` | SetAccess=protected | the last run's shared y ranges |
| `BatchCache` | = `[]` | Hidden, SetAccess=protected | containers.Map 'k\|figure\|i' -&gt; F: figures computed while measuring, for their pages |
| `BatchCacheUsedMB` | `(1,1) double` = `0` | Hidden, SetAccess=protected |  |
| `FigureCache` | = `struct('kind', {}, 'dataset', {}, 'key', {}, 'value', {}, 'bytes', {}, 'from', {})` | Hidden, SetAccess=protected | what the preview's computes found or made (computeFigure Reuse), the most recent first |
| `PagesSeen` | `(1,1) double` = `0` | Hidden, SetAccess=protected | the pages the run has come to (usePagePool starts the workers at MinPoolPages) |
| `PoolFailed` | `(1,1) logical` = `false` | Hidden, SetAccess=protected | the workers could not start this run: its pages are drawn here |
| `PageLooks` | = `[]` | Hidden, SetAccess=protected | the design and plot rules every page draws in, here or on a worker (holdPageLooks: taken when a run starts) |
| `StrayFiles` | `(1,:) string` = `string.empty(1, 0)` | Hidden, SetAccess=protected | the files a page wrote before it failed (its report image or PDF page): the figure's row lists them (takeStrayFiles) |
| `LastFraction` | `(1,1) double` = `0` | Hidden, SetAccess=protected | the fraction last reported (progress) |
| `BatchCacheMB` | = `512` | Constant, Hidden | the most computed figures batchYLimits keeps for the drawing pass, MB |
| `FigureCacheMB` | = `256` | Constant, Hidden | the most FigureCache keeps, MB |
| `MinPoolPages` | = `20` | Constant, Hidden | the pages a run comes to before usePagePool starts the workers |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = EphysAnalysisRunner(cfg, opts)`](#ephysanalysisrunnerephysanalysisrunner) | Draw, export and report an analysis config's figures. |

#### Public methods

| Method | Description |
| --- | --- |
| [`B = batchYLimits(obj, idx, spec, opts)`](#ephysanalysisrunnerbatchylimits) | The y range a figure's "batch" panels share over every observation on the datasets IDX. |
| [`cancel(obj)`](#ephysanalysisrunnercancel) | Ask a running run() to stop before its next figure observation. |
| [`checkpoint(obj)`](#ephysanalysisrunnercheckpoint) | A place computeFigure can be stopped: PollFcn runs, then a cancel() throws. |
| [`clearBatchCache(obj, k, id)`](#ephysanalysisrunnerclearbatchcache) | Forget the figures batchYLimits kept: every one, or those of dataset K and figure ID. |
| [`clearCancel(obj)`](#ephysanalysisrunnerclearcancel) | Forget an earlier cancel(), before work that can be canceled starts. |
| [`clearSources(obj)`](#ephysanalysisrunnerclearsources) | Forget the loaded sources, every dataset's cached data and what the preview's computes kept (FigureCache). |
| [`F = computeFigure(obj, src, spec, opts)`](#ephysanalysisrunnercomputefigure) | Compute one figure for one observation of one dataset: every panel's layers, no graphics. |
| [`PF = computeProbeFigure(obj, src, spec, opts)`](#ephysanalysisrunnercomputeprobefigure) | Compute a probe figure on one dataset: the whole figure for every tile on the probe, no graphics. |
| [`[res, sessions, spec, Fs] = computeSessionFigure(obj, fig, idx, opts)`](#ephysanalysisrunnercomputesessionfigure) | Compute a session figure for one matched observation across the datasets. |
| [`f = datasetFolder(obj, k)`](#ephysanalysisrunnerdatasetfolder) | The {OutputFolder} token of dataset K: its output folder. |
| [`outs = datasets(obj)`](#ephysanalysisrunnerdatasets) | Find the config's datasets: one DatasetOutputs each. |
| [`back = holdPageLooks(obj)`](#ephysanalysisrunnerholdpagelooks) | Take the user's plot design and remembered plot rules once, for every page drawn until BACK is cleared. |
| [`k = index(obj, key)`](#ephysanalysisrunnerindex) | Dataset index of a key, a name or an index (0 = none). |
| [`keepFigureCache(obj, K)`](#ephysanalysisrunnerkeepfigurecache) | Keep what a compute found or made (figureCompute's K) first in FigureCache, the rest after it, up to FigureCacheMB. |
| [`log(obj, fmt, varargin)`](#ephysanalysisrunnerlog) | Send one formatted line to LogFcn (nothing when LogFcn is []). |
| [`root = outputRoot(obj, cfg)`](#ephysanalysisrunneroutputroot) | The {OutputRoot} token: Source.OutputRoot, else Root, |
| [`out = pageOutput(obj, job, fraction, message)`](#ephysanalysisrunnerpageoutput) | The result of a page submitPage drew or sent to a worker (drawExportPage's OUT). |
| [`T = plan(obj, opts)`](#ephysanalysisrunnerplan) | Which figure runs on which dataset, and why one is skipped. |
| [`progress(obj, fraction, message)`](#ephysanalysisrunnerprogress) | Report progress; throw EphysAnalysisRunner:Canceled after cancel(). |
| [`T = run(obj, opts)`](#ephysanalysisrunnerrun) | Run every enabled figure on every dataset, then the session figures; export and report. |
| [`rows = runDataset(obj, k, opts)`](#ephysanalysisrunnerrundataset) | Run the figures on one dataset: compute, render, export, report. |
| [`rows = runSessionFigure(obj, id, idx, opts)`](#ephysanalysisrunnerrunsessionfigure) | Run one session figure across the datasets: compute, render, export, report, per observation. |
| [`idx = sessionFigureIndices(obj, spec, idx)`](#ephysanalysisrunnersessionfigureindices) | The datasets a session figure is drawn across: IDX, or its listed keys. |
| [`[T, sessions, sources] = sessionFigureObservations(obj, fig, idx, opts)`](#ephysanalysisrunnersessionfigureobservations) | A session figure's matched observations over the datasets, with their sessions and sources. |
| [`S = sessionTable(obj, idx, cfg)`](#ephysanalysisrunnersessiontable) | The sessions of some datasets, by date: sessionTable over the runner's datasets. |
| [`src = source(obj, k, cfg)`](#ephysanalysisrunnersource) | The analysis source of dataset K (an index, key or name), loaded once. |
| [`[files, stopped] = stopPages(obj, jobs)`](#ephysanalysisrunnerstoppages) | A figure that stops before it is done (an error, cancel()): cancel its pages still on the workers, and list the files its finished pages wrote. |
| [`job = submitPage(obj, F, spec, onPool, page)`](#ephysanalysisrunnersubmitpage) | Draw one page now, or send it to a process worker (pageOutput collects it). |
| [`F = takeBatchFigure(obj, k, id, i)`](#ephysanalysisrunnertakebatchfigure) | The figure batchYLimits kept for dataset K, figure ID, observation I (and forget it); [] = none. |
| [`tf = usePagePool(obj, n)`](#ephysanalysisrunnerusepagepool) | Whether a figure's N pages go to the process workers that draw pages (Workers). |

#### Static methods

| Method | Description |
| --- | --- |
| [`T = emptyResults()`](#ephysanalysisrunneremptyresults) |  |
| [`ids = idList(sel, all)`](#ephysanalysisrunneridlist) | The ids a Figures= / SessionFigures= option names. |
| [`m = keptText(n)`](#ephysanalysisrunnerkepttext) | What a Results row's Message adds for N pages whose files were kept ("" for none). |
| [`m = overlapText(n)`](#ephysanalysisrunneroverlaptext) | What a Results row's Message adds for N pages not written because a file this run wrote is at their path ("" for none). |
| [`files = reportFiles(cfg, tokens)`](#ephysanalysisrunnerreportfiles) | The report file(s) a run writes, for one dataset's folder tokens. |
| [`[folders, missing, legacy] = selectedFolders(S)`](#ephysanalysisrunnerselectedfolders) | The output folders a folders-mode Source runs: Folders, or with Selection "list" those Datasets names. |
| [`f = sessionOutputName(pattern, spec, row, facet, group, i, n)`](#ephysanalysisrunnersessionoutputname) | The file name (no extension) of a session figure's observation. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `addFailureEntry(obj, rspec, status, message, label, id)` | Hidden | The report entry of a figure that failed or drew nothing (STATUS, MESSAGE); never throws. |
| `forgetPageLooks(obj)` | Hidden | Forget the looks holdPageLooks took (the next pages read them anew). |
| `keepStray(obj, files)` | Hidden | FILES a page wrote before it failed (drawExportPage Partial=: its report image or PDF page threw after exportFigure had written them): this run's (noteWritten), and the figure's row's (takeStrayFiles). |
| `logQuietly(obj, fmt, varargin)` | Hidden | log, but a LogFcn that throws is the warning EphysAnalysisRunner:LogFcn, never an error. |
| `noteWritten(obj, files)` | Hidden | Add FILES (figure files this run just wrote) to WrittenFiles, each once (EphysDataset.pathKey). |
| `L = pageLooksNow()` | Hidden, Static | The user's plot design and remembered plot rules as they are now: what a run's pages are drawn in. |
| `files = takeStrayFiles(obj)` | Hidden | The files pages that failed wrote since the last call (keepStray), and forget them: for the figure's row. |
| `tf = writtenByThisRun(obj, files)` | Hidden | Whether any of FILES is one this run wrote (WrittenFiles, compared as paths). |

#### Method details

##### EphysAnalysisRunner.EphysAnalysisRunner

```matlab
obj = EphysAnalysisRunner(cfg, opts)
```

Draw, export and report an analysis config's figures.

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
  figures over them. It has no GUI: EphysFigGenApp drives one for its
  previews and runs, and EphysAnalysisScript writes out the same steps
  as a script.

    r = EphysAnalysisRunner(EphysAnalysisConfig.load("am.json"));
    disp(r.plan());          % dataset x figure, and why a figure is skipped
    R = r.run();             % compute, render, export, report

  A figure (Config.Figures; one observation's panels) is drawn once
  per observation, a page each; run draws the enabled figures on each
  dataset (runDataset, Figures=), and plan lists them. One figure on
  one dataset is always the same sequence of public calls:
    src = loadAnalysisSource(out)
    spec = cfg.figureFor(id)
    [reason, layerReasons] = figureSkipReason(src, spec)
    T = figureObservations(src, spec)          (its units, channels, or the dataset)
    per observation, one at a time:
      F = r.computeFigure(src, spec, Observation=T(i,:))   (figureCompute)
      fig = newExportFigure(cfg.Export, F, spec); h = renderFigure(F, spec, fig)
      exportFigure(fig, <folder>/<figureOutputName(...)>, Format=, Dpi=)
      reportImage(fig, report, Title=h.title, Files=)   (HTML report)
      reportPdfPage(fig, report, Files=)                (PDF report)
    addReportFigure(report, spec, F, Files=, Images=, Pages=, Caption=figureCaption(spec, T, Auroc=<figureAurocCalls of each F>))
  and then writeHtmlReport / writePdfReport. computeFigure reads only
  the observation's data (one unit's spike train, one extract column)
  where a layer follows it, and stops at its checkpoints while PollFcn
  is set. Figures= and SessionFigures= of run and plan (Figures= of
  runDataset): [] (the default) = the enabled ones (plan: all of
  them), string.empty(1, 0) = none, else the ids (idList).

  Properties
    Config        the EphysAnalysisConfig. run() reads it once, when it
                  starts, and passes that config down to every step of
                  the run (runDataset, runSessionFigure, batchYLimits,
                  source, sessionTable, outputRoot, the report, the run
                  record and LabCapture.analysisRun: Config=), so Config
                  may be set while a run goes (EphysFigGenApp's edits, a
                  ProgressFcn) and the run still draws, writes and
                  records the config it started with; the new one is
                  the next run's. Each of those methods called alone
                  reads Config
    ProgressFcn   ProgressFcn(fraction, message), called before each
                  dataset, figure and observation; FRACTION is how far
                  the whole run is (dataset j of n spans [(j-1)/n,
                  j/n], its figures share it). cancel() makes the next
                  call throw EphysAnalysisRunner:Canceled
    PollFcn       PollFcn() called at computeFigure's checkpoints
                  (between its panels and inside the long ones;
                  computeProbeFigure's between its tiles too); the
                  app's preview sets it to let a Cancel button act
                  while a figure computes. cancel() then makes the
                  next checkpoint throw EphysAnalysisRunner:Canceled.
                  While it is empty (a run, a script) there are no
                  checkpoints
    LogFcn        LogFcn(message) per line (default: print); [] = quiet
    Workers       process workers that draw and write the pages (0, the
                  default = this MATLAB): a run's pages go to an open
                  process pool, or to one of Workers workers started
                  once the run has MinPoolPages (20) pages (usePagePool).
                  Each figure's observations are computed here, in turn;
                  their pages are drawn on the workers meanwhile and
                  put in the report in order (submitPage, pageOutput).
                  EphysFigGenApp sets it from its Workers preference.
                  Every page of a run, here or on a worker, is drawn
                  in the user's plot design and remembered plot rules
                  as they were when the run started (holdPageLooks):
                  a design chosen or a look remembered while it goes
                  is the next run's
    SearchDirs    further folders each dataset's outputs are searched in
                  (DatasetOutputs SearchDirs), e.g. a pipeline's
                  Signals / Spikes OutputDir; set before datasets()
    Outputs       DatasetOutputs per dataset (CacheData=true)
    Keys, Names   dataset keys (root-relative, or the folder) and names
    Sources       containers.Map key -> loadAnalysisSource struct
    Results       last run: Dataset ("sessions: <label>" for a session
                  figure), Plot (the figure's id), Kind ("figure"),
                  Status (done | skipped | error | canceled), Message,
                  Files (an error or canceled row's: the files its
                  figure's finished pages wrote, stopPages), Seconds
    Report        the last run's report struct (newAnalysisReport)
    ReportFiles   the report files the last run wrote (each one as it is
                  written: a run that throws lists those written before)
    KeptFiles     the figure files of the last run's Results that were on
                  disk already and kept (Export.Overwrite off): listed
                  in Files, not written by the run, so the lab
                  database's record does not make them its outputs
                  (LabCapture.analysisRun: kept_outputs). A file the
                  run itself wrote is never one of them
    WrittenFiles  the figure files the last run wrote, as each page's
                  are taken (also those of a figure that failed or was
                  canceled part way: stopPages). A page of the run
                  whose file is one of them (another dataset's or
                  figure's page at the same path: the file names do not
                  tell them apart) is not written over, whatever
                  Export.Overwrite says: its row's Message says so
                  (overlapText), and the file stays the first page's,
                  in that page's row
    RunRecordFile the run record the last run wrote: the config, the code
                  version, MATLAB, host, user and the Results rows, in
                  <report folder>/analysis_runs (see run)
    BatchYLim     the last run's shared y ranges: a struct row (figure,
                  id, lim, n) per panel with options.yLimMode "batch"
                  (batchYLimits: lim the union of the y extents of the
                  run's every observation of that figure, n how many;
                  a session figure's over its matched observations)

  A figure with a panel whose options.yLimMode is "batch" is measured
  first: run() computes and draws (hidden) every observation of the
  run on every dataset (batchYLimits: figureYExtents, figureBatchYLim)
  and then draws each page at the union (renderFigure BatchYLim=), so
  every observation of the run is on one scale; a figure computed
  while measuring is kept for its page while the kept ones stay under
  BatchCacheMB, else computed again. runDataset alone measures its own
  dataset.

  Session figures (a figure whose sessions.enabled is true) are drawn
  across the datasets, never per dataset: sessionFigureObservations
  matches the observed unit (site or mapping cell), channel or
  dataset across them, computeSessionFigure computes one observation
  per dataset and merges each layer (figureSessionCompute),
  runSessionFigure exports and reports every observation (and, with
  Export.Data.Enabled, writes its data file); run does it after the
  datasets.

  Probe figures (a figure whose probe.enabled is true) are drawn per
  dataset, one page each: figureProbeTiles picks the units or
  channels with a site on the probe, computeProbeFigure computes the
  whole figure for each of them, a tile each (figureProbeCompute:
  figureCompute per tile, the steps they share computed once), and
  runDataset draws the page (renderFigure dispatches to
  renderProbeFigure), exports it and reports it.

  See also EphysAnalysisConfig, EphysAnalysisScript, EphysFigGenApp.

Constructor:
  Find the config's datasets (Scan=false: later, with datasets()).
```

</details>

##### EphysAnalysisRunner.batchYLimits

```matlab
B = batchYLimits(obj, idx, spec, opts)
```

The y range a figure's "batch" panels share over every observation on the datasets IDX.

Source: [analysis/@EphysAnalysisRunner/batchYLimits.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/batchYLimits.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `idx` | `(1,:) double` | *(required)* |  |
| `spec` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Observation` |  | `[]` |  |
| `Fraction` | `(1,1) double` | `0` |  |
| `Config` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  B = r.batchYLimits(IDX, SPEC, Observation=, Fraction=) measures the figure SPEC
  (Config.figureFor) on each dataset of IDX (indices) that can draw it
  (figureSkipReason ""): every observation (figureObservations, with
  Observation= as runDataset takes it) is computed (computeFigure) and
  drawn hidden (figureYExtents), and B = figureBatchYLim of them all: a
  struct row (figure, id, lim, n) per panel of figureBatchPanels(SPEC),
  lim the union of the observations' y extents and n how many gave one.
  run() calls it for each figure with such a panel before the datasets,
  so the range spans the whole run; runDataset alone calls it for its
  own dataset. Each dataset's data cache is cleared after it is
  measured. Progress (which cancel() can stop) says "<name>: <id> y
  range (<i>/<n>)" at Fraction= (default 0: where the run's bar is).
  Computed figures are kept for the drawing pass (BatchCache, keyed by
  dataset, figure and observation) while their total stays under
  BatchCacheMB (512 MB): runDataset draws a kept one instead of
  computing it again, and drops it. A figure that fails to compute for
  an observation is left out of the range (runDataset reports it).
  A probe figure (SPEC.probe.enabled) gives no row: its panels share y
  across its tiles on its one page (probe.sharedY), not across a run.
  Config= (default [] = Config) is the config the sources are read with
  (source: the name pattern); run passes the one it started with.

  See also figureYExtents, figureBatchYLim, figureBatchPanels,
  EphysAnalysisRunner.run, EphysAnalysisRunner.runDataset.
```

</details>

##### EphysAnalysisRunner.cancel

```matlab
cancel(obj)
```

Ask a running run() to stop before its next figure observation.

Source: [analysis/@EphysAnalysisRunner/cancel.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/cancel.m)

<details><summary>Help text</summary>

```text
  The page being drawn finishes; the next progress() call throws
  EphysAnalysisRunner:Canceled and run() marks what is left "canceled".
```

</details>

##### EphysAnalysisRunner.checkpoint

```matlab
checkpoint(obj)
```

A place computeFigure can be stopped: PollFcn runs, then a cancel() throws.

Source: [analysis/@EphysAnalysisRunner/checkpoint.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/checkpoint.m)

<details><summary>Help text</summary>

```text
  Does nothing while PollFcn is empty (a run, a script), so only the
  app's preview, which sets PollFcn to let its Cancel button act, can
  stop a figure's compute part-way. Throws EphysAnalysisRunner:Canceled after cancel().

  See also EphysAnalysisRunner.cancel, EphysAnalysisRunner.progress.
```

</details>

##### EphysAnalysisRunner.clearBatchCache

```matlab
clearBatchCache(obj, k, id)
```

Forget the figures batchYLimits kept: every one, or those of dataset K and figure ID.

##### EphysAnalysisRunner.clearCancel

```matlab
clearCancel(obj)
```

Forget an earlier cancel(), before work that can be canceled starts.

Source: [analysis/@EphysAnalysisRunner/clearCancel.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/clearCancel.m)

<details><summary>Help text</summary>

```text
  run() does this itself; the app's preview calls it before computeFigure.
```

</details>

##### EphysAnalysisRunner.clearSources

```matlab
clearSources(obj)
```

Forget the loaded sources, every dataset's cached data and what the preview's computes kept (FigureCache).

##### EphysAnalysisRunner.computeFigure

```matlab
F = computeFigure(obj, src, spec, opts)
```

Compute one figure for one observation of one dataset: every panel's layers, no graphics.

Source: [analysis/@EphysAnalysisRunner/computeFigure.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/computeFigure.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `spec` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Observation` |  | `[]` |  |
| `Reuse` | `(1,1) logical` | `false` |  |
| `CacheOnly` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  F = r.computeFigure(SRC, SPEC, Observation=OBS) with SRC from source(),
  SPEC from Config.figureFor(id) and OBS one row of
  figureObservations(SRC, SPEC) (default: the first row) is
  figureCompute(SRC, SPEC, Observation=OBS, Check=CHK), which says what F
  holds and how each panel is computed. While PollFcn is set (the app's
  preview) CHK is the runner's checkpoint, so the compute can be stopped:
  after cancel() the next checkpoint throws
  EphysAnalysisRunner:Canceled. While it is empty (a run) there are no
  checkpoints.
  With Reuse=true (the app's preview) what an earlier preview computed
  on the same data is taken again (figureCompute's Reuse: the skip
  reasons, the epochs, each panel's layers, by their inputs): an edit of
  a figure's looks computes nothing, an edit of one panel computes that
  panel. The runner keeps them in FigureCache, the most recently used
  first, up to FigureCacheMB; clearSources (and datasets) forgets them.
  A run does not reuse: each observation's data is its own.
  CacheOnly=true (with Reuse=true) computes nothing and sets no
  checkpoint: a step FigureCache lacks throws figureCompute:CacheMiss
  and FigureCache stays as it was (the app's no-card pass tries it
  first, and takes the busy path on the error).

  See also figureCompute, figureObservations,
  figureSkipReason, renderFigure.
```

</details>

##### EphysAnalysisRunner.computeProbeFigure

```matlab
PF = computeProbeFigure(obj, src, spec, opts)
```

Compute a probe figure on one dataset: the whole figure for every tile on the probe, no graphics.

Source: [analysis/@EphysAnalysisRunner/computeProbeFigure.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/computeProbeFigure.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) struct` | *(required)* |  |
| `spec` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Reuse` | `(1,1) logical` | `false` |  |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  PF = r.computeProbeFigure(SRC, SPEC) with SRC from source() and SPEC
  from Config.figureFor(id) of a figure whose probe.enabled is true is
  figureProbeCompute(SRC, SPEC, Check=CHK, ProgressFcn=), which says what
  PF holds and how the tiles are picked (figureProbeTiles) and computed
  (figureCompute per tile, the steps the tiles share computed once).
  While PollFcn is set (the app's preview) CHK is the runner's
  checkpoint, so the compute can be stopped between the tiles and inside
  them: after cancel() the next checkpoint throws
  EphysAnalysisRunner:Canceled. While it is empty (a run) there are no
  checkpoints. ProgressFcn(i, n, label) (default [] = none) is called
  before tile i of n.
  With Reuse=true (the app's preview) what an earlier preview computed on
  the same data is taken again, as computeFigure does (FigureCache, the
  most recently used first, up to FigureCacheMB): every tile's steps are
  kept, so a look-only edit, or an edit of the probe layout, computes
  nothing. A run does not reuse across calls; its tiles still share the
  figure's epochs.

  See also figureProbeCompute, figureProbeTiles, EphysAnalysisRunner.computeFigure,
  renderFigure.
```

</details>

##### EphysAnalysisRunner.computeSessionFigure

```matlab
[res, sessions, spec, Fs] = computeSessionFigure(obj, fig, idx, opts)
```

Compute a session figure for one matched observation across the datasets.

Source: [analysis/@EphysAnalysisRunner/computeSessionFigure.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/computeSessionFigure.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `fig` |  | *(required)* |  |
| `idx` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Observation` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  [RES, SESSIONS, SPEC, FS] = r.computeSessionFigure(FIG, IDX,
  Observation=OBS) for the figure FIG (an id of Config.Figures or a
  figureFor spec) over the datasets IDX (indices, keys or names; [] =
  all) -- or, with sessions.datasets "list", over sessions.datasetKeys
  (keys not found are left out) -- is
    SPEC = Config.figureFor(FIG)
    [T, SESSIONS, SOURCES] = r.sessionFigureObservations(SPEC, IDX)
    [RES, SESSIONS, FS] = figureSessionCompute(SOURCES, SESSIONS, SPEC,
        Observation=OBS (default T(1, :)), Check=CHK)
  (figureSessionCompute says what RES and FS hold). While PollFcn is set
  (the app's preview) CHK is the runner's checkpoint: after cancel() the
  compute stops with EphysAnalysisRunner:Canceled.

  See also figureSessionCompute, EphysAnalysisRunner.sessionFigureObservations,
  EphysAnalysisRunner.runSessionFigure, EphysAnalysisRunner.computeFigure.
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
               its output folder and recording folder. A root without
               recordings gives its folders of pipeline outputs
               (EphysProject.findOutputFolders), so Root can be a copy of
               the output root. Selection "list" keeps the Datasets keys
               (root-relative folders)
    "folders"  DatasetOutputs(folder) for each of Folders; the key is the
               folder, the name its last part. Selection "list" keeps the
               folders Datasets names (selectedFolders: the app's Run
               ticks); one it names that is not in Folders is warned
               about (EphysAnalysisRunner:UnknownDataset). A list that
               names no folder and holds no absolute path, the Folders
               all absolute (as the app writes them), is a project's
               keys saved before folders mode had a selection of its own:
               every folder is kept, as such a config ran then, with the
               warning EphysAnalysisRunner:LegacySelection
  Every DatasetOutputs has CacheData=true: a figure's spikes and signals
  are read once per dataset; runDataset clears them afterwards. Each also
  searches r.SearchDirs (a pipeline's step output folders). While
  ProgressFcn is set, each dataset found reports ProgressFcn(i/n, "Reading
  dataset i/n: name"); a ProgressFcn that throws
  EphysAnalysisRunner:Canceled stops the scan (the app's scan dialog).

  See also EphysAnalysisRunner.source, DatasetOutputs, EphysProject.
```

</details>

##### EphysAnalysisRunner.emptyResults

```matlab
T = emptyResults()
```

##### EphysAnalysisRunner.holdPageLooks

```matlab
back = holdPageLooks(obj)
```

Take the user's plot design and remembered plot rules once, for every page drawn until BACK is cleared.

<details><summary>Help text</summary>

```text
  BACK = r.holdPageLooks() keeps them in PageLooks
  (pageLooksNow: PlotDesign.current and the PlotAesthetics
  preference group), unless they are held already, and
  returns an onCleanup that forgets them when this call took
  them ([] otherwise). run() takes them when it starts, so the
  runDataset and runSessionFigure it calls draw in the run's;
  called alone, each takes its own. submitPage draws every
  page in them, in this MATLAB and on the workers alike: a
  design chosen or a look remembered while the pages are
  drawn (EphysFigGenApp's window stays usable during a run)
  is the next run's.
```

</details>

##### EphysAnalysisRunner.idList

```matlab
ids = idList(sel, all)
```

The ids a Figures= / SessionFigures= option names.

<details><summary>Help text</summary>

```text
  IDS = EphysAnalysisRunner.idList(SEL, ALL): [] (an empty
  numeric, the options' default) = ALL() (e.g. the enabled
  ones); any empty string (string.empty(1, 0)) = none; else
  SEL's ids as a string row ("" dropped).
```

</details>

##### EphysAnalysisRunner.index

```matlab
k = index(obj, key)
```

Dataset index of a key, a name or an index (0 = none).

##### EphysAnalysisRunner.keepFigureCache

```matlab
keepFigureCache(obj, K)
```

Keep what a compute found or made (figureCompute's K) first in FigureCache, the rest after it, up to FigureCacheMB.

<details><summary>Help text</summary>

```text
  An entry K took from FigureCache (K.from) moves to the front;
  the oldest go once the entries pass FigureCacheMB.
```

</details>

##### EphysAnalysisRunner.keptText

```matlab
m = keptText(n)
```

What a Results row's Message adds for N pages whose files were kept ("" for none).

<details><summary>Help text</summary>

```text
  With Export.Overwrite off a page whose files all exist is
  not written again: its files are listed in the row's Files
  all the same, and the Message ("<n> observation(s)", "<n>
  tile(s)") gains "; <N> kept: files on disk from an earlier
  run, not overwritten (Export.Overwrite off)", so a reader can
  tell them from the files this run wrote.
```

</details>

##### EphysAnalysisRunner.log

```matlab
log(obj, fmt, varargin)
```

Send one formatted line to LogFcn (nothing when LogFcn is []).

Source: [analysis/@EphysAnalysisRunner/log.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/log.m)

##### EphysAnalysisRunner.outputRoot

```matlab
root = outputRoot(obj, cfg)
```

The {OutputRoot} token: Source.OutputRoot, else Root,

<details><summary>Help text</summary>

```text
  else the folder above the first dataset's output folder.
  ROOT = r.outputRoot(CFG) reads CFG's Source (run passes the
  config it started with); without CFG, Config's.
```

</details>

##### EphysAnalysisRunner.overlapText

```matlab
m = overlapText(n)
```

What a Results row's Message adds for N pages not written because a file this run wrote is at their path ("" for none).

<details><summary>Help text</summary>

```text
  Two datasets (or figures) whose pages the file name does not
  tell apart (an Export.FilenamePattern and Folder without {Name}
  or {OutputFolder}; validate warns of it) would write one file:
  the first page's is written, and a later page of the same run
  at that path is not written over, whatever Export.Overwrite
  says (nor is it "kept": the file is this run's, of another
  page). Its row's Message gains "; <N> not written: this run
  already wrote a file at that path (the file names do not tell
  the datasets or figures apart)", and its Files leave it out.
```

</details>

##### EphysAnalysisRunner.pageOutput

```matlab
out = pageOutput(obj, job, fraction, message)
```

The result of a page submitPage drew or sent to a worker (drawExportPage's OUT).

Source: [analysis/@EphysAnalysisRunner/pageOutput.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/pageOutput.m)

<details><summary>Help text</summary>

```text
  OUT = r.pageOutput(JOB, FRACTION, MESSAGE) returns JOB.out, or waits
  for JOB.future, reporting progress (FRACTION, MESSAGE) every quarter
  second, so cancel() stops the wait (EphysAnalysisRunner:Canceled). A
  page that failed on its worker rethrows the worker's error; one whose
  report image or PDF page failed after its figure files were written
  rethrows that error after keepStray has noted the files.

  See also EphysAnalysisRunner.submitPage, EphysAnalysisRunner.stopPages.
```

</details>

##### EphysAnalysisRunner.plan

```matlab
T = plan(obj, opts)
```

Which figure runs on which dataset, and why one is skipped.

Source: [analysis/@EphysAnalysisRunner/plan.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/plan.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Datasets` |  | `[]` |  |
| `Figures` |  | `[]` |  |
| `SessionFigures` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  T = r.plan() has one row per dataset and figure (Config.Figures):
  Dataset, Plot (the figure's id), Kind ("figure"), Source what it is
  drawn for (the observe kind: "unit", "channel" or "dataset"; "probe"
  for a probe figure, one page of tiles per dataset), Enabled
  (it will run) and Reason (why not: from figureSkipReason -- no units,
  detections or extract to observe, a missing line or parameter -- or a
  dataset that cannot be read). Reading each dataset's source is cheap
  (no signals or spikes), and nothing else is loaded: a unit filter or
  channel list that leaves no observation shows only when the figure
  runs ("skipped: no observation").
  Then one row per session figure (a figure whose sessions.enabled is
  true: never listed per dataset) and facet ("all", or one per subject
  with facet "subject"): Dataset "sessions: <facet>", Plot its id, Kind
  "figure", Source its observe kind, Reason from figureSessionSkipReason
  ("disabled", an unsupported panel or auROC baseline, "no mapping
  file", "fewer than N session(s) can draw it (...)" with each session's
  figureSkipReason).

  Options: Datasets (indices, keys or names; default all), Figures (ids;
  [] = default: every figure drawn per dataset, enabled or not;
  string.empty(1, 0) = none), SessionFigures (ids; default every session
  figure; string.empty = none).

  See also figureSkipReason, figureSessionSkipReason, EphysAnalysisRunner.run.
```

</details>

##### EphysAnalysisRunner.progress

```matlab
progress(obj, fraction, message)
```

Report progress; throw EphysAnalysisRunner:Canceled after cancel().

Source: [analysis/@EphysAnalysisRunner/progress.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/progress.m)

<details><summary>Help text</summary>

```text
  Calls ProgressFcn(fraction, message) when set. The ProgressFcn may call
  cancel() itself (e.g. from a cancelable progress dialog).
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

Run every enabled figure on every dataset, then the session figures; export and report.

Source: [analysis/@EphysAnalysisRunner/run.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/run.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Datasets` |  | `[]` |  |
| `Figures` |  | `[]` |  |
| `SessionFigures` |  | `[]` |  |
| `Export` |  | `[]` |  |
| `Report` |  | `[]` |  |
| `Observation` |  | `[]` |  |
| `Config` |  | `[]` | the config to run ([] = Config, read now) |

<details><summary>Help text</summary>

```text
  T = r.run(Datasets=, Figures=, SessionFigures=, Export=, Report=) runs
  runDataset on each dataset in turn (its figures, a page per
  observation) and returns (and keeps in r.Results) one row per dataset
  and figure: Dataset, Plot (the figure's id), Kind ("figure"), Status
  (done | skipped | error | canceled), Message, Files, Seconds. With
  Report it builds the report (newAnalysisReport) and writes it
  (Report.Format: html, pdf or both) to Report.Folder / Report.FileName
  -- one report over all datasets, or one per dataset with
  Report.PerDataset. The written files are in r.ReportFiles.
  ProgressFcn hears how far the whole run is: dataset j of n starts at
  (j-1)/n and its figures share its 1/n. cancel() stops before the next
  figure observation; the rest are "canceled". Every run that reaches a
  dataset ends by writing a run record (config, code version, machine,
  Results) to <report folder>/analysis_runs (r.RunRecordFile).

  Session figures (SessionFigures=: figures whose sessions.enabled is
  true; never drawn per dataset, whatever Figures= names) run after the
  datasets, unless the run was canceled: the report gets a section
  "Across sessions" (addReportSection, its summary the sessions table),
  then each session figure runs (runSessionFigure: a page per matched
  observation, rows "sessions: <label>" of Kind "figure"). With
  Report.PerDataset they get a report of their own,
  <FileName>_sessions. Progress spans the datasets and the session
  figures alike (each one 1 / (nDatasets + nSessionFigures) of the
  run, and the one report over them all a share of its own, after
  them); a cancel during the session figures marks it and the rest
  "canceled". Writing a report reports its pages ("Writing the report:
  page 3/12"), and a per-dataset report's pages at its dataset's end.

  A figure with a panel whose options.yLimMode is "batch" (and the run
  draws: Export or Report) is measured before the datasets: every
  observation of it on every dataset of the run (batchYLimits), so its
  pages share one y range across the whole run (r.BatchYLim; passed to
  runDataset, whose caption says "y shared across <n> observations").
  A session figure measures its own observations (runSessionFigure).

  With the lab database on here, the run is recorded as one analysis
  event (LabCapture.analysisRun): the files it read (each dataset's read
  ledger, DatasetOutputs.Reads) as its inputs, its reports, run record
  and figure files as its outputs (not the files kept from an earlier
  run, KeptFiles); status "succeeded", or "failed" when it was canceled,
  threw, or drew no figure because every one it tried failed. LogFcn
  hears what was noted (the event, its status, how many inputs and
  outputs) and which files were left out: those under no storage root
  mapped here, and the kept ones. A LogFcn that throws on those lines
  (or on the run record's) is the warning EphysAnalysisRunner:LogFcn: it
  neither hides the error that stopped the run nor fails one that
  finished.

  A run that throws (an error, not a cancel) still ends as every run
  does, with its run record (outcome "failed" and the error) and its lab
  database record, both listing the figure files and reports written
  before the error (ReportFiles grows as each report file is written);
  then the error is rethrown. Ctrl+C is no error: it stops MATLAB
  itself, and such a run has neither (cancel() stops a run that is
  recorded).

  The run reads Config once, when it starts (or takes Config=), and passes that config to
  every step (runDataset, runSessionFigure, batchYLimits: Config=; the
  report, the run record and LabCapture.analysisRun's record): Config
  may be set while the run goes (a ProgressFcn; EphysFigGenApp, whose
  window stays usable meanwhile) and the run still draws, writes and
  records the config it started with -- its figures (a figure renamed
  meanwhile is still found), folders and file names, and the config in
  the report, the run record and the database. The new Config is the
  next run's. So are the user's plot design and remembered plot rules
  (preferences, not the config): the run takes them when it starts
  (holdPageLooks) and draws every page in them, in this MATLAB or on a
  worker (submitPage), whatever design is chosen or look remembered
  while it goes.

  Each Results row lists in Files the figure files its figure wrote:
  also a figure that failed ("error") or was canceled part way, whose
  finished pages are on disk (stopPages). A page whose file this run
  wrote already, for another dataset or figure at the same path, is not
  written over, whatever Export.Overwrite says, nor counted as kept
  (WrittenFiles, overlapText).

  The run record (schema "ephys-analysis-run/2") holds the run id,
  outcome (finished | canceled | failed) and error ("<identifier>:
  <message>" of a failed run, the message alone when the error has no
  identifier, else ""), start, end and seconds, the
  datasets, figures and session
  figures, the report files, the Results rows, the code and machine
  (ephysProvenance) and the config.

  Options
    Datasets        indices, keys or names (default all)
    Figures         figure ids ([] = default: Config.enabledFigures();
                    string.empty(1, 0) = none)
    SessionFigures  session figure ids ([] = default:
                    Config.enabledSessionFigures(); string.empty = none),
                    e.g. one session figure alone: run(SessionFigures=id,
                    Figures=string.empty(1, 0))
    Export          write figure files (default Config.Export.Enabled)
    Report          write the report (default Config.Report.Enabled)
    Observation     one observation (a struct: kind "unit" | "channel"
                    | "dataset", data, unitId, channel, label; default
                    [] = all): each figure is drawn only for what
                    matches it (runDataset, figureObservations; a
                    figure of the dataset draws the dataset), a figure
                    with no match is "skipped" with the reason, and no
                    session figure runs: each is a "skipped" row
                    "sessions: all" (and, in the one report over the
                    run, an entry under "Across sessions") saying it is
                    drawn across the sessions, not for one dataset's
                    observation (the app's Test report)
    Config          the EphysAnalysisConfig to run (default [] =
                    Config as the run starts): the analysis app
                    passes the config it gathered when Run was
                    pressed, so an edit that reaches Config before
                    the run starts (a callback can run in between)
                    is the next run's too; Config itself is not set

  See also EphysAnalysisRunner.runDataset, EphysAnalysisRunner.runSessionFigure,
  EphysAnalysisRunner.plan, writeHtmlReport, writePdfReport.
```

</details>

##### EphysAnalysisRunner.runDataset

```matlab
rows = runDataset(obj, k, opts)
```

Run the figures on one dataset: compute, render, export, report.

Source: [analysis/@EphysAnalysisRunner/runDataset.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/runDataset.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `k` | `(1,1) double` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Figures` |  | `[]` |  |
| `Export` | `(1,1) logical` | `true` |  |
| `Report` | `(1,1) logical` | `false` |  |
| `Span` | `(1,2) double` | `[0 1]` |  |
| `Observation` |  | `[]` |  |
| `BatchYLim` |  | `[]` |  |
| `Config` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  ROWS = r.runDataset(K, Figures=FIDS, Export=TF, Report=TF) runs each
  figure on dataset K, appends a Results row per figure as it goes and
  returns them. Figures: [] (the default) = the enabled ones
  (Config.enabledFigures()); string.empty(1, 0) = none; else the ids.
  After cancel() the figures left are "canceled" rows and
  EphysAnalysisRunner:Canceled is rethrown (also when a compute throws it
  at a checkpoint, while PollFcn is set). The export folder is
  Export.Folder with {OutputFolder} (this dataset's output folder),
  {OutputRoot}, {Root}, {Name} and {Date} filled.

  A figure (Config.Figures; spec = Config.figureFor(id)) is drawn once
  per observation, one page each:
    reason = figureSkipReason(src, spec)   ("" = it can be drawn; else a
        "skipped" row and report entry)
    T = figureObservations(src, spec)      (none: skipped, "no observation", or
        "no starred observation" with observe.starred; a figure with
        observe.perGroup: a row per observation and trial group)
    for each observation i of n, one figure at a time:
      F = r.computeFigure(src, spec, Observation=T(i,:))
      out = drawExportPage(F, spec, Base=<folder>/<figureOutputName(...)>, ...)
        (newExportFigure, renderFigure, exportFigure (Export), reportImage
        and reportPdfPage (Report), close)
    report = addReportFigure(report, spec (kind "figure"), F, Files=, Images=, Pages=,
        Observations=T, Caption=figureCaption(spec, T, Dataset=name, Auroc=<each
        observation's figureAurocCalls(F)>))                                     (Report)
  one Results row per figure (Kind "figure", Files every observation's
  files, Message "<n> observation(s)") and one report entry holding every
  observation's page. The file name is figureOutputName's ({Plot} the
  figure's id, {Unit} the observation's short label, "_<Unit>" appended
  when the pattern tells the observations apart by neither {Unit} nor
  {Index}; {Group} a per-group observation's group, "_<Group>" appended
  likewise). With Export.Overwrite off an observation whose files all
  exist is kept: its files are not written again, nor is it computed or
  drawn unless the report needs its page, and then the report holds the
  page as this run draws it (drawExportPage never reads a kept file into
  the report: an earlier run drew it, maybe with other settings). Its
  files stay in the row's Files, the Message says how many were kept
  (EphysAnalysisRunner.keptText: "; <k> kept: files on disk from an
  earlier run, not overwritten (Export.Overwrite off)"), the report
  entry lists them as kept (addReportFigure Kept=) and so does
  r.KeptFiles (the lab database's record of the run leaves them out of
  its outputs: LabCapture.analysisRun). A file this run wrote is never
  kept, nor written over, whatever Export.Overwrite says (WrittenFiles:
  another dataset's or figure's page at the same path, the file names
  not telling them apart): the page is drawn only for the report, its
  file stays the first page's, in that page's row (also a page of the
  same figure whose file name another observation's took: on the
  workers too, before either page is written), and this row's
  Message says so (EphysAnalysisRunner.overlapText: "; <k> not written:
  this run already wrote a file at that path ..."). Without Export and
  Report each observation is computed only. A
  layer or panel that cannot be computed for one observation is drawn as
  its note, not a failure; a figure that fails is an "error" row, and
  one canceled part way a "canceled" row, each listing in Files the
  files its finished pages wrote (stopPages; never a page stopped on a
  worker while it drew: the Log says when one may have left a file
  partly written), so the run record and the lab database's record name
  them. Its report entry ("error") is added when it can be: one that
  cannot is said in the Log and the row's Message, never thrown (the
  row and the error that stopped the figure stay). Its Log lines are
  written quietly (logQuietly): a LogFcn that throws is a warning, so a
  figure done never gets a second, "error" row.
  Progress before each observation: "<name>: <id> (<i>/<n>)".

  With Workers the pages are drawn on process workers (usePagePool):
  each observation is computed here and its page sent to a worker
  (submitPage) while the next is computed; the pages are then taken in
  order (pageOutput: "<name>: <id> drawing page <j>/<n>"), the computing
  reporting the first half of the figure's progress and the drawing the
  second. A failure or cancel() cancels the pages still on the workers.

  Afterwards the dataset's cached data is cleared. The report (Report)
  is r.Report, started by run(). Span=[a b] is the share of a longer run
  this dataset covers (run passes it): its m figures share it evenly,
  figure j reporting progress a + (b - a) * (j-1)/m and its observations
  dividing its share (default [0 1]).
  A figure with a panel whose options.yLimMode is "batch" draws it at
  the run's shared range: BatchYLim= (run's batchYLimits rows: figure,
  id, lim, n), else (runDataset alone) this dataset's own, measured
  first (batchYLimits); a figure computed while measuring is drawn
  without computing it again (takeBatchFigure). Its caption says "y
  shared across <n> observations" (figureCaption YShared=).
  Observation= (a struct: kind, data, unitId, channel, label; default
  [] = every observation) draws each figure only for the rows that
  match it (figureObservations' Observation=): the unit picked, or what
  is on its channel; a figure of the dataset draws the dataset, and a
  probe figure the probe, whatever is picked. A
  figure with no match is "skipped", the reason (e.g. "no LFP channel on
  channel 12 (...)") its message.

  A probe figure (spec.probe.enabled) is one page per dataset, every
  observation a tile on it:
    T = figureProbeTiles(src, spec)        (none: skipped, "no
        observation with a probe position")
    PF = r.computeProbeFigure(src, spec)   (progress before each tile:
        "<name>: <id> tile <i>/<n>"; cancel() stops between them)
    out = drawExportPage(PF, spec, Base=<folder>/<figureOutputName(...,
        OBS, 1, 1)>, ...)   (OBS of kind "probe": {Unit} "probe"; drawn
        here, never on the workers: one page)
    report = addReportFigure(report, spec, PF, ..., Observations=T,
        Caption=figureCaption(spec, T, Dataset=name))
  one Results row, Message "<n> tile(s)", and Export.Overwrite as for an
  observation's page. It has no "batch" range (its panels share y
  across its tiles: probe.sharedY) and ignores observe.perGroup.

  Config= (an EphysAnalysisConfig; default [] = Config) is the config
  the figures are drawn, exported and reported with: run passes the one
  it started with, so an edit of Config while the run goes (the app's
  window stays usable) does not reach its later datasets. Every read of
  the config here is of that one (the figures, Export, the folder tokens:
  outputRoot; the source's name pattern: source). Likewise every page is
  drawn in the plot design and remembered plot rules the run took when it
  started (holdPageLooks; called alone, those of when runDataset starts).

  See also EphysAnalysisRunner.run, EphysAnalysisRunner.computeFigure,
  EphysAnalysisRunner.computeProbeFigure, renderFigure, figureOutputName.
```

</details>

##### EphysAnalysisRunner.runSessionFigure

```matlab
rows = runSessionFigure(obj, id, idx, opts)
```

Run one session figure across the datasets: compute, render, export, report, per observation.

Source: [analysis/@EphysAnalysisRunner/runSessionFigure.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/runSessionFigure.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `id` | `(1,1) string` | *(required)* |  |
| `idx` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Export` | `(1,1) logical` | `true` |  |
| `Report` | `(1,1) logical` | `false` |  |
| `Span` | `(1,2) double` | `[0 1]` |  |
| `Config` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  ROWS = r.runSessionFigure(ID, IDX, Export=TF, Report=TF, Span=[a b])
  draws the figure ID (Config.Figures, sessions.enabled; its enabled flag
  is not checked) across the datasets IDX (or sessions.datasetKeys with
  sessions.datasets "list"):
    [T, SESSIONS] = r.sessionFigureObservations(SPEC, IDX)  the matched
        observations (sites, cells, channels or the dataset)
    figureSessionSkipReason(SPEC, each session's figureSkipReason) or no
        observation: one "skipped" row ("sessions: all")
    per observation i of T (cancel() stops between them, through
        progress): figureSessionCompute -> one figure per facet and trial
        group (RES); each drawn exactly as runDataset draws a figure's
        page (drawExportPage; on the process workers with Workers, the
        pages taken in order after the observations are computed) and
        exported into
        Export.SessionsFolder (its folder tokens those of the first
        session's dataset) named figureOutputName(Export.FilenamePattern,
        <facet>, SPEC, OBS, i, nObs) -- {Name} the facet ("all" or the
        subject), {Plot} ID, {Unit} "site_ch7", the mapping's cell, "ch7"
        or "dataset", and "_<group>" for a trial group's figure; a name
        this run already wrote (two cells that sanitize alike) gets
        "_2", "_3", ...; with
        Export.Overwrite off a page whose files all exist is kept: not
        written again (the report holds the page as this run draws it)
  One Results row per figure label (facet / group): Dataset "sessions:
  <label>", Plot ID, Kind "figure", Status done (a page per observation)
  | skipped (no observation drew: the reasons) | error, Message "<n>
  observation(s)" (and EphysAnalysisRunner.keptText's note on the pages
  kept), Files (the kept pages' files too; the report entry lists them as
  kept, addReportFigure Kept=, and so does r.KeptFiles; a page whose
  file this run wrote already, for another page at that path, is
  neither kept nor written over: overlapText's note). With Report each label is one entry of r.Report
  (in the section run started, "Across sessions"), its pages the
  observations', captioned by figureCaption(SPEC, <its observations>,
  Sessions=<its facet's sessions, as merged>, Results=<its last page's
  trial panels (keptPart)>: their statistics, trialStatsText). With
  Export.Data.Enabled the computed figures are saved (writeAnalysisData:
  one .mat in Export.Data.Folder named by Data.FilenamePattern with
  {Name} "all", {Kind} "figure") holding schema, figure, spec, sessions,
  observations (T), results (a struct per observation and figure: index,
  observation, facet, group, label, status, message, F) and perSession
  ({nObs x nSessions}: each dataset's own figure), config and created;
  the file is added to the first row's Files. A failure is an "error"
  row; EphysAnalysisRunner:Canceled is rethrown, after a "canceled" row
  "sessions: all" listing the files the finished pages wrote (stopPages;
  run adds none for it then). A report entry that cannot be added is
  said in the Log and the row's Message, never thrown: a label whose
  entry fails is an "error" row listing the files its pages wrote. A
  page whose report image or PDF page fails after its figure files were
  written has them in its label's row (takeStrayFiles). Its Log lines
  are written quietly (logQuietly).
  A panel with options.yLimMode "batch" shares one y range over the
  figure's every matched observation: they are all computed first (held
  for their pages, as Export.Data holds them), measured (figureYExtents,
  figureBatchYLim; appended to r.BatchYLim) and then drawn at the union
  (renderFigure BatchYLim=), each caption saying "y shared across <n>
  observations".
  Config= (an EphysAnalysisConfig; default [] = Config) is the config
  the figure is drawn, exported and reported with: run passes the one it
  started with, so an edit of Config while the run goes does not reach
  it (the figure, Export, the folder tokens, the sessions' name pattern).
  Its pages are drawn in the plot design and remembered plot rules the
  run took when it started (holdPageLooks; alone, those of when it starts).

  See also figureSessionCompute, EphysAnalysisRunner.computeSessionFigure,
  EphysAnalysisRunner.run.
```

</details>

##### EphysAnalysisRunner.selectedFolders

```matlab
[folders, missing, legacy] = selectedFolders(S)
```

The output folders a folders-mode Source runs: Folders, or with Selection "list" those Datasets names.

<details><summary>Help text</summary>

```text
  [FOLDERS, MISSING] = EphysAnalysisRunner.selectedFolders(S)
  (a config's Source): every folder of S.Folders with Selection
  "all"; with "list" the folders of S.Folders that S.Datasets
  names (the analysis app's Run ticks, gatherSourceSection),
  compared as paths (EphysDataset.pathKey: "\" or "/", a
  trailing separator, and on Windows case, alike), in Folders'
  order. MISSING: the entries of S.Datasets that name no folder
  of S.Folders.

  [..., LEGACY] = ... is true for a "list" written before folders
  mode had a selection of its own: a project's dataset keys
  (root-relative, "Subj/Rec") that the analysis app carried into
  folders mode (File > Open from database..., the mode drop-down)
  and that folders mode then ignored, running every folder. Such
  a list is not empty, names no folder of S.Folders and holds no
  absolute path, and every entry of S.Folders is absolute (the app
  gives absolute folders: Open from database..., Add folder...;
  its folders-mode ticks are Folders entries themselves, so a
  folder ticked and then taken off Folders stays absolute). A
  config whose Folders are relative (a script's: "recA") is never
  read so: there a relative name that is no folder of Folders (one
  taken off since) is missing, as any. It runs as it ran then: FOLDERS is every
  folder of S.Folders, MISSING none. datasets() warns
  (EphysAnalysisRunner:LegacySelection), validate lists it as a
  warning, and the analysis app says it on its status bar and in
  its Log and ticks every folder.

  This is the one reading of a folders-mode selection: datasets(),
  EphysAnalysisScript.standalone, validate and the analysis app's
  ticks (selectionTicks) take it from here.
```

</details>

##### EphysAnalysisRunner.sessionFigureIndices

```matlab
idx = sessionFigureIndices(obj, spec, idx)
```

The datasets a session figure is drawn across: IDX, or its listed keys.

Source: [analysis/@EphysAnalysisRunner/sessionFigureIndices.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/sessionFigureIndices.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `spec` | `(1,1) struct` | *(required)* |  |
| `idx` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  IDX = r.sessionFigureIndices(SPEC, IDX) for a figure SPEC (figureFor:
  its sessions block) is, with sessions.datasets "list", the runner's
  indices of sessions.datasetKeys (keys not found are logged and left
  out); else IDX as indices (keys or names resolved; [] = every dataset).

  See also EphysAnalysisRunner.sessionFigureObservations, EphysAnalysisRunner.run.
```

</details>

##### EphysAnalysisRunner.sessionFigureObservations

```matlab
[T, sessions, sources] = sessionFigureObservations(obj, fig, idx, opts)
```

A session figure's matched observations over the datasets, with their sessions and sources.

Source: [analysis/@EphysAnalysisRunner/sessionFigureObservations.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/sessionFigureObservations.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `fig` |  | *(required)* |  |
| `idx` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Config` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  [T, SESSIONS, SOURCES] = r.sessionFigureObservations(FIG, IDX) for the
  figure FIG (an id of Config.Figures or a figureFor spec) over the
  datasets IDX (indices, keys or names; [] = all) -- or, with
  sessions.datasets "list", over sessions.datasetKeys (keys not found are
  logged and left out):
    SESSIONS = r.sessionTable(IDX)               by date, then name
    SOURCES  = {r.source(k) for each session}    [] where one cannot be read
    T = figureSessionObservations(SOURCES, SPEC) the preview's picker and
                                                 what runSessionFigure repeats
  SESSIONS gains status ("done" | "error") and message for a dataset that
  cannot be read. Config= (an EphysAnalysisConfig; default [] = Config)
  is the config the figure id, the sessions' name pattern and the sources
  are read with (runSessionFigure passes the one its run started with).

  See also figureSessionObservations, EphysAnalysisRunner.computeSessionFigure.
```

</details>

##### EphysAnalysisRunner.sessionOutputName

```matlab
f = sessionOutputName(pattern, spec, row, facet, group, i, n)
```

The file name (no extension) of a session figure's observation.

<details><summary>Help text</summary>

```text
  F = EphysAnalysisRunner.sessionOutputName(PATTERN, SPEC, ROW,
  FACET, GROUP, I, N): figureOutputName for observation I of N
  (ROW, a row of sessionFigureObservations' table) of the
  session figure SPEC, {Name} the FACET's label and {Group}
  GROUP. Its {Unit}: "site_ch<N>" (units matched by site), the
  mapping's cell, "ch<N>" or "dataset". runSessionFigure adds
  "_2", "_3", ... when two observations' names meet.
```

</details>

##### EphysAnalysisRunner.sessionTable

```matlab
S = sessionTable(obj, idx, cfg)
```

The sessions of some datasets, by date: sessionTable over the runner's datasets.

Source: [analysis/@EphysAnalysisRunner/sessionTable.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/sessionTable.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `idx` |  | `[]` |  |
| `cfg` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  S = r.sessionTable(IDX) (dataset indices, keys or names; left out:
  all; an empty IDX: none) is sessionTable(Names, Keys, NamePattern=Source.NamePattern,
  AcqDates=, Folders=, Tags=, Variables=, Index=, Sort=true): AcqDates from the project's
  datasets (each recording's own start; NaT in folders mode), Folders
  their output folders, Tags the ";"-joined tags (the manifest's, as
  loadAnalysisSource reads them, without loading a source), Variables
  the datasets' variables (outputVariables: a var_<name> column each,
  after the tags) and index the runner's dataset index; sorted by
  date, then name, before the labels are made unique.
  S = r.sessionTable(IDX, CFG) takes the name pattern from CFG instead of
  Config (run passes the config it started with).

  See also sessionTable, EphysAnalysisRunner.sessionFigureObservations.
```

</details>

##### EphysAnalysisRunner.source

```matlab
src = source(obj, k, cfg)
```

The analysis source of dataset K (an index, key or name), loaded once.

Source: [analysis/@EphysAnalysisRunner/source.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/source.m)

<details><summary>Help text</summary>

```text
  SRC = r.source(K) is loadAnalysisSource(r.Outputs(K), Key=r.Keys(K)),
  kept in r.Sources until datasets() or clearSources(). A source whose
  behavior file names no subject gets the SubjectID token of its name
  (subjectAndDate with Config.Source.NamePattern), so {Subject} in a
  figure's text and the Data tab's Subject column agree.
  SRC = r.source(K, CFG) takes the name pattern from CFG instead (run
  passes the config it started with).

  See also loadAnalysisSource, EphysAnalysisRunner.datasets.
```

</details>

##### EphysAnalysisRunner.stopPages

```matlab
[files, stopped] = stopPages(obj, jobs)
```

A figure that stops before it is done (an error, cancel()): cancel its pages still on the workers, and list the files its finished pages wrote.

Source: [analysis/@EphysAnalysisRunner/stopPages.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/stopPages.m)

<details><summary>Help text</summary>

```text
  [FILES, STOPPED] = r.stopPages(JOBS), JOBS a figure's pages
  (submitPage's JOB each, in order; runDataset, its probe page and
  runSessionFigure), cancels the pages still drawn or waiting on the
  workers and returns FILES, the figure files written by the pages that
  were finished:
    - a page drawn here: submitPage returned its JOB.out, so
      drawExportPage returned, after exportFigure had written and closed
      each of its files (a page that failed here threw out of submitPage
      and has no JOB);
    - a page taken from its worker (pageOutput; the caller then keeps its
      OUT in JOB.out and empties JOB.future);
    - a page a worker finished without an error before it could be
      canceled (its future "finished", Error empty: drawExportPage
      returned there too).
    - a page whose report image or PDF page failed after its figure
      files were written (drawExportPage Partial=; keepStray noted them:
      takeStrayFiles, here or on a worker).
  A page canceled, or failed, on its worker is not listed: it may have
  stopped while it wrote a file. STOPPED counts the pages that were being
  drawn on a worker when they were canceled (each may have left a file
  partly written: the caller says so in the Log). Files kept from an
  earlier run (Export.Overwrite off) are not a page's writing and are not
  listed; FILES are also noted in WrittenFiles. Never throws: a future
  that cannot be read or canceled is passed over.

  The figure's Results row ("error", or "canceled") lists FILES, so the
  run record and the lab database's record (LabCapture.analysisRun) name
  every file the run wrote.

  See also EphysAnalysisRunner.submitPage, EphysAnalysisRunner.pageOutput,
  EphysAnalysisRunner.runDataset, EphysAnalysisRunner.runSessionFigure.
```

</details>

##### EphysAnalysisRunner.submitPage

```matlab
job = submitPage(obj, F, spec, onPool, page)
```

Draw one page now, or send it to a process worker (pageOutput collects it).

Source: [analysis/@EphysAnalysisRunner/submitPage.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/submitPage.m)

<details><summary>Help text</summary>

```text
  JOB = r.submitPage(F, SPEC, ONPOOL, PAGE) draws F (one observation of
  the figure SPEC) with drawExportPage: here when ONPOOL is false (JOB.out
  is its result), else on the open process pool (parfeval; JOB.future).
  PAGE holds drawExportPage's options (Export, Base, Formats, Dpi,
  BatchYLim, Images, Pages); the report's options and page folder are
  added. Every page, here or on a worker, is drawn in the user's design
  and remembered plot rules as PageLooks holds them (Design=, UserRules=:
  taken when the run started, holdPageLooks), never as they are when the
  page is drawn: a design chosen or a look remembered while the run goes
  (the analysis app's window stays usable) is the next run's. A worker
  reads no preferences of its own. With no looks held (submitPage called
  by itself) the page takes them as they are now (pageLooksNow).
  A page whose report image or PDF page fails after its figure files
  were written (drawExportPage Partial=true) throws that error here (or
  in pageOutput, from a worker) after keepStray has noted the files: the
  figure's row lists them (takeStrayFiles), and a later page at their
  path is neither "kept" nor written over.

  See also EphysAnalysisRunner.pageOutput, EphysAnalysisRunner.usePagePool,
  EphysAnalysisRunner.holdPageLooks.
```

</details>

##### EphysAnalysisRunner.takeBatchFigure

```matlab
F = takeBatchFigure(obj, k, id, i)
```

The figure batchYLimits kept for dataset K, figure ID, observation I (and forget it); [] = none.

##### EphysAnalysisRunner.usePagePool

```matlab
tf = usePagePool(obj, n)
```

Whether a figure's N pages go to the process workers that draw pages (Workers).

Source: [analysis/@EphysAnalysisRunner/usePagePool.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisRunner/usePagePool.m)

<details><summary>Help text</summary>

```text
  TF = r.usePagePool(N) counts N pages toward the run's pages and is true
  when they are drawn on process workers: Workers is at least 1, N is at
  least 2 and the Parallel Computing Toolbox is there; and a process pool
  is open (gcp), or the run has come to MinPoolPages pages, when one of
  Workers workers is started (parpool "Processes"; it stays open for the
  next runs until its idle timeout). A pool that cannot start is logged
  and the run draws its pages here; a thread pool is not used (a thread
  worker cannot draw a figure). On a worker itself TF is false.

  See also EphysAnalysisRunner.submitPage, drawExportPage.
```

</details>
