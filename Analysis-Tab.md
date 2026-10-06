<!-- Generated from documentation/EphysPipelineApp.md ("## Analysis") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

# Analysis

The Analysis step (`Analysis.*`) runs an analysis config made in the
[analysis app](Analysis-App) over the selected datasets. It draws the
config's plots, writes their figure files and writes its HTML / PDF report,
as **Run** does in the analysis app. It is the last step, because it reads
what the others write: each dataset's extract (the events and the signals),
its spikes file, its sorted units and its behavior file. It needs the
repository's `analysis` folder on the path (`addpath_nogit` adds it); without
it, validation says so.

![The Analysis tab with an analysis config chosen and its plan](images/app-analysis-tab.png)

- **Config file** (`Analysis.ConfigFile`): an analysis config (`.json`). The
  file is read when the step runs, so changes saved in the analysis app apply
  to the next run. The step runs it over the datasets ticked on the Project
  tab, not over the source saved in it
  (`EphysPipelineConfig.analysisSource`). Each dataset's outputs are also
  looked for in the Signals / Spikes / Export output folders when those are
  set.
- **Open in the analysis app** opens the config in
  [EphysAnalysisApp](Analysis-App), to edit its plots. Save it there,
  then press **Reload** here. With no config chosen, the button opens the
  analysis app on this project's selected datasets, to make one.
- The summary under the buttons shows what the config holds: its name and
  description, the event the plots align to and their window, where its
  figure files and report go, and what its own checks find (red for an
  error). The table lists its plots (id, kind, source, enabled). The plots
  themselves are edited in the analysis app.
- **Write the figure files** (`Analysis.Figures`) and **Write the report**
  (`Analysis.Report`): the step writes these whatever the analysis config's
  own Export / Report **Enabled** says. Where they go, their formats and
  file names come from its Export and Report settings, for example
  `{OutputFolder}\analysis\{Name}_{Plot}.png` and
  `{OutputRoot}\analysis\analysis_report.html`. With both off, the plots are
  only drawn.
- The targets table lists one row per dataset and enabled plot
  (`analysis:<plot id>`, with its figure folder) and one row per report
  (`analysis:report`; no dataset for one report over every dataset).
  **Run this step** runs `EphysPipeline.runAnalysis`. **Open report** opens
  the report in the browser: the active dataset's own report with
  `Report.PerDataset`, else the one over every dataset. **Open figures
  folder** shows the active dataset's figure folder.

A plot a dataset cannot have (no sorted units, no paired trials, no LFP
extract, ...) is a *skipped* result row, with the reason, and the other
plots still run. A dataset whose outputs cannot be read is an *error* row;
the others still run. **Cancel** stops before the next plot. After a cancel,
a report over every dataset is not written. The analysis writes its own run
record next to the report (`analysis_runs/`), as in the analysis app.
