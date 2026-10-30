<!-- Generated from documentation/EphysPipelineApp.md ("## Analysis") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

# Analysis

The Analysis step (`Analysis.*`) runs an analysis config made in the
[analysis app](Analysis-App) over the selected datasets. It draws the
config's figures, writes their figure files and writes its HTML / PDF report,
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
  [EphysAnalysisApp](Analysis-App), to edit its figures. Save it there,
  then press **Reload** here. With no config chosen, the button opens the
  analysis app on this project's selected datasets, to make one.
- The summary under the buttons shows what the config holds: its name and
  description, the event the figures align to and their window, where its
  figure files and report go, and what its own checks find (red for an
  error). The table lists its figures, one row each: **Figure** (its id),
  **Observe** (what it is drawn for: `unit`, `channel`, `dataset`, or `across
  sessions` for a session figure), **Panels** (the panel types it holds, in order)
  and **On** (enabled). The figures themselves are edited in the analysis app. A
  config saved before version 2 (one that still holds plots) is migrated to figures
  every time it is read here, and the Run tab's Validate gives one
  warning, *analysis config <file> is version 1: open and save it in the analysis
  app to migrate it once*.
- **Write the figure files** (`Analysis.Figures`) and **Write the report**
  (`Analysis.Report`): the step writes these whatever the analysis config's
  own Export / Report **Enabled** says. Where they go, their formats and
  file names come from its Export and Report settings, for example
  `{OutputFolder}\analysis\{Name}_{Plot}.png` and
  `{OutputRoot}\analysis\analysis_report.html`. With both off, the plots are
  only drawn.
- The targets table lists one row per dataset and enabled figure
  (`analysis:<figure id>`, with its figure folder), one row per enabled session
  figure (`analysis:<figure id>`, no dataset, the sessions folder) and one row per report
  (`analysis:report`; no dataset for one report over every dataset).
  **Run this step** runs `EphysPipeline.runAnalysis`. **Open report** opens
  the report in the browser: the active dataset's own report with
  `Report.PerDataset`, else the one over every dataset. **Open figures
  folder** shows the active dataset's figure folder.

A figure a dataset cannot have (no sorted units, no paired trials, no LFP
extract, ...) is a *skipped* result row, with the reason, and the other
figures still run. A dataset whose outputs cannot be read is an *error* row;
the others still run. **Cancel** stops before the next figure observation. After a cancel,
a report over every dataset is not written. The analysis writes its own run
record next to the report (`analysis_runs/`), as in the analysis app.
