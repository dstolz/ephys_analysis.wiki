The analysis app (`EphysAnalysisApp`) draws quick-look figures from datasets the preprocessing pipeline has already processed: PSTHs with rasters, rasters, evoked potentials, firing rates, tuning curves, heatmaps, probe maps and unit-by-unit correlation matrices. Every figure can be aligned to any digital line, and trials can be filtered and grouped by Epsych2 parameters such as `Depth`. Figures are written as PNG / EPS / SVG / PDF files and collected into an HTML and / or PDF report.

The app edits one [analysis config](Analysis-Configs) (`EphysAnalysisConfig`, saved as JSON) and draws it with an `EphysAnalysisRunner`. It computes nothing itself. Its previews, plans and runs are the runner's `computePlot`, `renderPlotFigures`, `plan` and `run`, so a preview shows what a run or a [generated script](Analysis-Scripting#generated-scripts) draws.

It is for quick looks. Spectra, coherence and similar analyses belong in [Chronux or FieldTrip](Analysis-Toolbox-Exports).

![The analysis app, Plots tab, previewing a PSTH grouped by Depth](images/analysis-plots-tab.png)

## Quick start

On the [synthetic test project](Synthetic-Test-Data) after a pipeline run (the [Quick start](Quick-Start) makes one):

```matlab
addpath_nogit('C:\src\ephys_analysis')          % pipeline + analysis
EphysAnalysisApp("D:\scratch\synthetic_ephys")  % a project root processed by the pipeline
```

1. **Data**: the project is scanned when the app opens. Click a row in the datasets table to make it the **active dataset**.
2. **Alignment**: leave the event at `Stim` onset (first per trial) and set **Group by** to `Depth`. The summary on the right counts the epochs in each group.
3. **Plots**: pick **PSTH** in the drop-down under the plot list and press **Add**. The preview draws it on the active dataset. Add an **Evoked potential** and set its **Source** to `LFP`. Add a **Unit correlation** as well.
4. **Export**: tick `png` and `svg`, press **Run**, then **Open report**.
5. **File → Save config** keeps the setup. **File → Generate script → Standalone** writes a script that draws the same figures without the app.

A plot the dataset cannot draw says why instead of drawing (no sorted units, no LFP extract, no paired trials, ...). See [Why is my plot skipped?](#why-is-my-plot-skipped)

## Opening the app

| Call | Opens |
| --- | --- |
| `EphysAnalysisApp` | the last config you had open (preference `LastConfigFile`), else an empty default config |
| `EphysAnalysisApp("D:\EPHYS")` | a new config in project mode on that project root, scanned |
| `EphysAnalysisApp("D:\EPHYS", OutputRoot="E:\out")` | the same, with the project's output root. `NamePattern=` and `Recordings=` (`"concatenate"`, `"separate"`, `"single"`) are accepted too |
| `EphysAnalysisApp("E:\out\SYNTH-01_260918_101500")` | a folder holding `<Name>_manifest.json` or `<Name>_extract*.mat` files is one dataset's output folder: a new config in folders mode with that folder, scanned |
| `EphysAnalysisApp("D:\EPHYS\am_quicklook.json")` | that analysis config; its datasets are scanned |
| `app = EphysAnalysisApp(...)` | the same, keeping a handle |

A new config made from a folder is named after it (`<folder> quick look`) and has no plots yet.

**From the preprocessing app**: **File → Open analysis app...** in `EphysPreprocessingApp` opens the analysis app on the project root, output root, name pattern and Open Ephys recording mode set there. Without a project root it opens the analysis app with its last config. The analysis app's **File → Open preprocessing app** goes the other way. The two apps share no state; each keeps its own config.

## Data tab

![Data tab: a scanned synthetic project and the active dataset's lines and parameters](images/analysis-data-tab.png)

The left side says where the datasets are. The right side describes the active dataset.

| Control | Effect | Config field |
| --- | --- | --- |
| **Config name**, description | the config's name (used in the report title) and a free-text description | `name`, `description` |
| **Datasets from** | *a pipeline project (root folder)* or *output folders* | `Source.Mode` |
| **Project root** | the folder the preprocessing app scans (project mode) | `Source.Root` |
| **Output root** | the project's output root; blank = outputs next to each recording | `Source.OutputRoot` |
| **Name pattern** | dataset-name tokens, as in the pipeline config | `Source.NamePattern` |
| Open Ephys drop-down | *join recordings*, *one dataset per recording* or *single recording*: what an Open Ephys session with several recordings is, as in the pipeline config's `Acquisition.OpenEphys.Recordings` | `Source.Recordings` |
| **Output folders**, **Add...** | one dataset output folder per line (folders mode), for a machine that holds only processed files | `Source.Folders` |
| **Scan** | builds a new runner, which finds the datasets. Project mode only lists the recording folders: no header is read and nothing is written | |

Match the project settings to the pipeline config that produced the outputs, or the datasets' files will not be found. Opening the app from the preprocessing app copies them for you.

### The datasets table

One row per dataset found:

| Column | Meaning |
| --- | --- |
| **Run** | tick the datasets a run uses. In project mode the ticks are saved in the config: all ticked is `Selection = "all"`, otherwise `"list"` with the ticked keys. In folders mode every listed folder is ticked after a scan and the ticks are not saved |
| **Name**, **Key** | the dataset name and its key (root-relative folder, or the output folder in folders mode) |
| **LFP**, **MUA**, **SPIKE**, **AUX** | a ✓ when that derived-signal extract exists |
| **Units**, **Detected** | sorted units exist (a spikes file with units, or a sorting folder); the spikes file holds threshold detections |
| **Behavior** | `<Name>_behavior.mat` exists |
| **Trials**, **Pairing**, **Duration (s)** | filled once the dataset has been loaded (making it active loads it): the number of trials, the pairing status (`paired`, the pairing's recorded status, or `not paired`) and the recording length |

Click a row to make it the **active dataset**. The Alignment and Plots tabs preview on it. After a scan the first ticked dataset is active.

### Active dataset panel

- **Memory line**: the size of each signal extract. An extract larger than `PreviewMaxMB` (default 500 MB) is only read for a preview when you press **Preview** on the Plots tab.
- **Files**: what `DatasetOutputs.inventory` found (kind, exists, source, file). See [Output files](Output-Files).
- **Digital lines**: every line with its interval count, mean length, first and last onset (s) and whether it is inverted. Alignment lines must be one of these, or `Trial`.
- **Behavior**: subject, trials, pairing flags and responses.
- **Parameters**: the Epsych2 parameters (`behavior.info.WriteParams` that are trial columns) with their values. These are what you can group, filter and tune by.
- **Units**: sorted units by class and shank, with their spike counts.

## Alignment tab

![Alignment tab: Stim onset, first per trial, grouped by Depth, with the epoch count per group](images/analysis-alignment-tab.png)

The Alignment tab edits the config's **Defaults**: the event reference, epoch window and trial selection that every plot uses unless it sets its own on the Plots tab. [Analysis configs](Analysis-Configs#event-references) explains every field; in short:

**Event reference (align to)**

| Control | Meaning |
| --- | --- |
| **Line** | the digital line to align to (the active dataset's lines are listed; you can also type one). `Trial` is the paired trial line (`TrialOnset` / `TrialOffset`) |
| **Edge** | `onset` or `offset` of each interval |
| **Which**, **n** | `first`, `last`, `all` or `nth` interval: per trial in trial scope, over the whole recording in recording scope |
| **Scope** | `trial`: the line's intervals inside each selected trial; `recording`: every interval; `auto`: trial when the dataset has paired trials |
| **Offset (s)** | added to every event time |
| **Length (s)** | keep intervals whose length is in this range (`0` to `Inf`) |
| **Time range (s)** | keep events in this range, measured from the trial onset (trial scope) or the recording start |

**Epoch window**

| Control | Meaning |
| --- | --- |
| **Mode** | `fixed: [t0+pre, t0+post]`, or `between: [t0+pre, stop+post]` for a variable-length period that ends at a stop event |
| **Pre (s)**, **Post (s)** | the window edges relative to the event (and, in between mode, `post` relative to the stop event) |
| **Stop event**, line, edge, **Stop which**, scope | the event that ends each epoch: the first (or chosen) stop event at or after the epoch's event, in the same trial. Required in between mode. In fixed mode it is still marked on PSTHs and rasters and can mask a PSTH |

**Trial selection**

| Control | Meaning |
| --- | --- |
| **Filter** | an expression over the trials table, e.g. `Depth > 0 & RespLatency < 500` or `Hit \| Miss`. **?** lists the trial columns, the response words and the functions a filter may use. The filter is never passed to `eval` |
| **Response** | keep trials that are any of the ticked response words (`Hit`, `Miss`, `CR`, `FA`, `Reward`, `Punish`, `NoResponse`, `Response`: bits of `RespCode`) |
| **Pairing** | keep trials with these `PairingFlag` values: `ok` (default), `partial`, `cut`, `unpaired`. None ticked keeps every flag |
| **Group by**, **and** | up to two trial parameters; one group per value (or pair of values) |
| **Order**, **Max groups** | group order (`ascending`, `descending`, `appearance`); more groups than the maximum (default 12) is an error |

On the right, for the active dataset (pick another in **Active dataset**):

- a summary: *N epochs from M of T trials (trial scope)*, the epochs dropped for having no stop event or for leaving the recording, and each group with its epoch count. When there are no epochs it says why;
- a bar of epochs per group, in the group colours the plots use;
- the kept trials with their group and number of epochs.

A filter, response, group-by or trial scope needs paired trials: approve the pairing on the preprocessing app's [Trials tab](Trials-Tab) and write the behavior file. Without paired trials, align in recording scope with no selection.

## Plots tab

![Plots tab: the plot list, the editor for a PSTH and its preview](images/analysis-plots-tab.png)

Three columns: the plot list, the editor for the selected plot, and the preview.

### The plot list

Each entry reads `<id> (<kind>)`; disabled plots are marked *(off)*. The list order is the run and report order.

| Button | Effect |
| --- | --- |
| kind drop-down + **Add** | adds a plot of that kind with the next free id (`psth_1`, `psth_2`, ...) and selects it |
| **Remove**, **Duplicate** | removes the selected plot; copies it with a new id |
| **Up**, **Down** | moves it in the list |

### The editor

The editor's rows follow the plot's kind and source: rows a kind does not use are disabled.

| Row | Used by | Config field |
| --- | --- | --- |
| **Enabled** | all; a disabled plot is kept but not run | `enabled` |
| **Id** | all; unique, names the exported files (`{Plot}`) | `id` |
| **Title** | all; blank = automatic, e.g. *PSTH: Stim onset (48 epochs)* | `title` |
| **Source** | `units` / `detected` for spike kinds; `LFP` / `MUA` / `SPIKE` / `AUX` for evoked; all six for heatmaps | `source` |
| **Layout** | the kind's layouts (below) | `layout` |
| **Unit classes** | sorted units: `su`, `mua`, `uns`, `noise` (none ticked = every class) | `units.classes` |
| **Unit ids**, **Max units** | spike sources: unit ids (sorted) or channels (detected), e.g. `3 5 8:12`; at most this many units | `units.ids`, `units.maxUnits` |
| **Channels** | spike sources: the recording channels kept. Signals: the extract's columns drawn | `units.channels` / `channels` |
| **Shanks** | spike sources | `units.shanks` |
| **Bin (ms)**, **Smooth (ms)** | PSTH, raster, spike heatmap, and a unit correlation's peak rate. Smooth is a Gaussian SD (default 10 ms; 0 = none) | `bins.BinSec`, `bins.SmoothSec` |
| **Baseline**, from, to | mode and window (s from the event); the modes depend on the kind | `baseline.Mode`, `baseline.Window` |
| **Raster above each PSTH** | PSTH | `withRaster` |
| **Mask after the stop event** | PSTH, raster, spike heatmap | `maskAfterStop` |
| **PSTH as** | PSTH: `bar` or `line` | `histStyle` |
| **Parameter**, **Series** | tuning: the trial parameter on the x axis; one curve per value of the series parameter (blank = one curve) | `param`, `seriesParam` |
| **Value** | probe map: `rate`, `nSpikes`, `nUnits` | `value` |
| **Row order** | heatmap: `depth`, `channel`, `peak`; unit correlation: `depth`, `channel` | `order` |
| **Epoch rate**, **Correlation** | unit correlation: `mean` or `peak`; `Pearson` or `Spearman` | `metric`, `correlation` |
| **Tiles / page** | paged grids (PSTH, raster, tuning, evoked grid) | `style.MaxTiles` |
| **Font size**, **SEM**, **Stop marks**, **Legend**, **Grid** | style | `style.*` |
| **Y limits** | blank = automatic, or two numbers, e.g. `0 40` | `style.YLim` |
| **Colours** | heatmap, probe map and unit correlation colour map: *auto* (parula; blueWhiteRed for unit correlations), `parula`, `turbo`, `hot`, `gray`, `jet`, `cool`, `blueWhiteRed` | `style.HeatColormap` |
| **Default event / window / selection** | ticked: use the Alignment tab's Defaults. Untick one to give this plot its own, in the panels below the editor (the same controls as the Alignment tab). Not for probe maps, which align to nothing | `ref`, `window`, `selection` |

### Plot kinds

The eight kinds come from `EphysAnalysisConfig.plotKinds()`. The first layout listed is the default.

| Kind (label) | Sources | Layouts | Windows | Baseline modes |
| --- | --- | --- | --- | --- |
| `psth` (PSTH) | units, detected | grid, overlay | fixed | none, subtract, zscore, percent |
| `raster` (Raster) | units, detected | grid | fixed | none |
| `evoked` (Evoked potential) | LFP, MUA, SPIKE, AUX | stack, butterfly, grid | fixed | none, subtract |
| `rate` (Firing rate) | units, detected | bar, box, points | fixed, between | none, subtract, ratio, zscore |
| `tuning` (Tuning curve) | units, detected | grid, overlay | fixed, between | none, subtract, ratio, zscore |
| `heatmap` (Heatmap) | all six | groups | fixed | spikes: as psth; signals: none, subtract |
| `probemap` (Probe map) | units, detected | shanks | no alignment | none |
| `corrmap` (Unit correlation) | units, detected | groups | fixed, between | none, subtract |

#### PSTH

Peri-event firing rate per unit, groups overlaid, with a raster above each unit.

![A PSTH grid: one tile per unit, a raster above each, groups by Depth](images/analysis-example-psth.png)

- Spikes are counted in half-open bins `[a, b)` from `pre`; a spike exactly at `t0 + post` is not counted. **Bin** is the width (default 10 ms).
- **Smooth** is the SD of a Gaussian applied to each epoch's rate before averaging, renormalized at the window edges. The default is 10 ms; 0 turns it off.
- **PSTH as** `bar` draws one bar per bin (half-transparent when several groups overlap); `line` draws a trace through the bin centres. The SEM band is drawn behind either.
- Layouts: `grid` is one tile per unit (**Tiles / page** per page); `overlay` is one panel with the mean over units (± SEM across units).
- Baseline: `subtract` (rate − baseline rate), `zscore` ((rate − mean) / SD over the group's epochs) or `percent` (100 (rate − mean) / mean). The baseline is counted directly from the spikes in `[t0 + b0, t0 + b1)`, so it may lie outside the plotted window.
- **Mask after the stop event** drops each epoch's bins from its stop event on, so the mean covers only the epochs still going. **Stop marks** shows the mean stop time per group, and a dot per raster row.

#### Raster

One raster per unit: epochs as rows, sorted by group and then time, each group on a pale band of its colour. Paged like the PSTH grid.

![Rasters of several units, epochs sorted by Depth](images/analysis-example-raster.png)

#### Evoked potential

The event-locked average of an LFP / MUA / SPIKE / AUX extract (µV; AUX in volts). Baseline `subtract` takes each epoch's mean over the baseline window off it, per channel; the baseline window must lie inside the plotted window.

- `stack`: one panel, channels stacked top of the probe first, groups in their colours.
- `butterfly`: one tile per group, every channel overlaid and coloured by depth.
- `grid`: one tile per channel (paged), groups overlaid with SEM bands.

The signal is indexed at each event with the event rule, `round(t * Fs)`, as in the Chronux export. Epochs whose window leaves the recording are dropped.

#### Firing rate

Each unit's rate in each epoch window, units along x (top of the probe first), groups side by side. `bar` is mean ± SEM, `box` a box plot of the epochs, `points` every epoch as a dot (with a fixed jitter) and the mean as a bar. This kind accepts **between** windows, e.g. `Platform` onset to `Platform` offset: untick **Default event** and **Default window** and set them below the editor. The baseline modes normalize: `subtract` takes each epoch's own baseline rate off its rate, `ratio` divides by the unit's mean baseline rate, and `zscore` is (rate − mean baseline) / SD of the unit's baseline over all epochs.

#### Tuning curve

Rate against a trial parameter (**Parameter**), one curve per value of **Series**. `grid` is one tile per unit; `overlay` the mean over units. A text parameter is spaced evenly with its values as tick labels. Needs paired trials and the named parameter.

#### Heatmap

Units (spike sources, from a PSTH) or channels (signal sources, from an evoked potential) by time, one tile per group, on one colour scale. **Row order** is `depth` (top of the probe first), `channel` or `peak` (the time of each row's maximum).

#### Probe map

One value per probe site on the probe's layout, one tile per shank: the summed firing rate (`rate`, spikes over the whole recording divided by its length), `nSpikes` or `nUnits`. Unit positions are drawn as black dots. It uses no events or trials, and needs a probe map in the dataset's manifest.

#### Unit correlation

The trial-to-trial covariation of the units' responses: every pair of units is correlated over the epochs of each group, giving one square units × units matrix per group.

![Unit correlation matrices, one per Depth group, on the blueWhiteRed scale](images/analysis-example-corrmap.png)

- **Epoch rate** `mean`: each epoch's response is its spike count over `[tStart, tStop)` divided by the window length. `peak`: its largest binned rate (bins of **Bin** from the window start, smoothed by **Smooth**; a bin that runs past the window end is not used).
- **Correlation** `Pearson`, or `Spearman` (Pearson of the ranks, ties averaged). No toolbox is needed.
- Baseline `subtract` takes each epoch's own baseline rate off its response.
- Fixed and between windows both work.
- The colour scale is `[-1 1]` in `blueWhiteRed` (negative blue, zero white, positive red) unless **Colours** or `style.CLim` say otherwise. Each tile's title gives the group, the epochs used and the mean pairwise r.
- A unit whose responses do not vary has NaN correlations, and so does every pair in a group with fewer than 3 epochs.

### The preview

The preview draws the selected plot on the active dataset through the runner, so it is exactly what a run exports.

| Control | Effect |
| --- | --- |
| **Active dataset** | the dataset previewed (the same one as on the other tabs) |
| **Preview** | always computes, even for a signal extract above `PreviewMaxMB` |
| **Auto** | redraw after every edit while a preview takes under 2 s. A slower preview says so and waits for **Preview** |
| **<**, **>** | pages of a paged grid (*page 2 of 3*) |

The line under the preview names the plot, the dataset and the time taken, or why the plot cannot be drawn or failed.

## Export tab

![Export tab: figure files, the report, and a finished run's results](images/analysis-export-tab.png)

**Figure files** (config `Export`):

| Control | Meaning | Default |
| --- | --- | --- |
| **Write figure files** | export each plot's pages | on |
| **Formats** | any of `png`, `eps`, `svg`, `pdf` | png, svg |
| **Folder** | a folder pattern with `{OutputFolder}` (each dataset's output folder), `{OutputRoot}`, `{Root}`, `{Name}`, `{Date}` | `{OutputFolder}\analysis` |
| **File names** | a file-name pattern with `{Name}` `{Plot}` `{Kind}` `{Group}` `{Unit}` `{Index}` `{Date}`. A paged plot adds `_p<page>` unless the pattern uses `{Index}` or `{Unit}` | `{Name}_{Plot}` |
| **Dpi (png)** | PNG resolution | 150 |
| **Overwrite existing** | off: pages whose files all exist are not written again | on |
| **Size (cm)** | figure width and height | 18 × 12 |

**Report** (config `Report`):

| Control | Meaning | Default |
| --- | --- | --- |
| **Write a report**, format | *HTML (one self-contained file)*, *PDF (multi-page)* or *HTML and PDF* | on, HTML |
| **Title** | `{Name}` = the config's name, `{Date}` = today | `{Name} quick look` |
| **Folder** | folder tokens as above | `{OutputRoot}\analysis` |
| **File name**, **One per dataset** | `.html` / `.pdf` is added; one report per dataset is named `<FileName>_<dataset>` | `analysis_report`, off |
| **HTML images**, **Dpi** | PNG (base64) or inline SVG in the HTML; the PNG resolution | png, 110 |
| **Summary tables**, **Plot parameters**, **The config** | what the report includes besides the figures | all on |

**Running**:

| Button | Effect |
| --- | --- |
| **Validate** | lists the config's issues (Section, Field, Severity, Message) in the table. Errors stop a run |
| **Plan** | one row per ticked dataset and plot: whether it will run, and why not (the [skip reasons](#why-is-my-plot-skipped)). Cheap: no signals or spikes are loaded |
| **Run** | validates, then runs every enabled plot on every ticked dataset with a cancelable progress dialog: compute, export, report. A failing plot is an error row and the rest still run |
| **Cancel** | stops before the next plot; the plots left are *cancelled* |
| **Open report**, **Open figure folder** | after a run: the report files written, and the first dataset's figure folder |

The results table has one row per dataset and plot: `Dataset`, `Plot`, `Kind`, `Status` (`done`, `skipped`, `error`, `cancelled`), `Message`, `Files`, `Seconds`. The label above it counts each status.

## Log tab

What the scans, previews and runs reported, one time-stamped line each (the last 2000 lines are kept): the datasets found, each plot done with its file count and time, skipped plots with the reason, failures with the error, and the report files written.

## Menus

| Menu | Item | Effect |
| --- | --- | --- |
| File | **New config** (Ctrl+N) | an empty default config |
| | **Open config...** (Ctrl+O), **Open recent** | an analysis config JSON; the last 8 are listed |
| | **Save config** (Ctrl+S), **Save config as...** | writes the config JSON. The first save offers `analysis/analysis_configs` when that folder exists, else the `analysis` folder |
| | **Generate script → Compact (loads the saved config)...** | a short script that loads the saved JSON and runs the runner. Unsaved changes are saved first (it asks) |
| | **Generate script → Standalone (every setting written out)...** | a script that needs no config file and never uses the runner. See [Analysis scripting](Analysis-Scripting#generated-scripts) |
| | **Open preprocessing app** | launches `EphysPreprocessingApp` |
| | **Close** | asks about unsaved changes, cancels a running run, closes |
| Help | **Help for this tab** | this page, at the section of the tab shown |
| | **Documentation home**, **Analysis quick start**, **Analysis configs** | the wiki home, [Quick start](#quick-start) on this page, [Analysis configs](Analysis-Configs) |

The window title shows `*` while the config has unsaved changes. Closing, opening another config or starting a new one asks to save them.

## Outputs

A run writes, for each ticked dataset and enabled plot:

- **Figure files**: one file per page and format in the Export folder, by default `<output folder>\analysis\<Name>_<plot id>.png` (and `.svg`). Paged grids (more units or channels than **Tiles / page**) get `_p1`, `_p2`, ... Each page is drawn into an invisible classic figure of the export size.
- **The report**, by default `<output root>\analysis\analysis_report.html`, over every dataset (or one per dataset):
  - **HTML**: one self-contained file that opens in any browser. A table of contents; a section per dataset with its summary tables (recording, digital lines, trials by response and pairing flag, units by class and shank, the ten highest-rate units); every plot with its pages embedded as PNG or inline SVG, a one-sentence caption, the parameters it was drawn with (folded) and links to its exported files. The config JSON is at the end (folded). Skipped and failed plots are listed with the reason.
  - **PDF**: a title page, a summary page per dataset, and every figure drawn again as vector pages. The MATLAB Report Generator is not needed.

The caption says what each figure shows, e.g. *PSTH, Stim onset, first per trial; window [-0.2 0.8] s; bins 10 ms, smooth 10 ms; trials: PairingFlag ok; groups by Depth (n = 6, 6); 8 sorted unit(s) (su, mua).*

The analysis app never changes the pipeline's outputs or manifests.

## Preferences

Stored with `setpref` in the group `EphysAnalysisApp`; everything else is in the config.

| Preference | Meaning |
| --- | --- |
| `FigurePosition` | window position and size |
| `LastConfigFile` | reopened when the app starts with no argument |
| `RecentConfigs` | **File → Open recent** (8) |
| `ScriptFolder` | where **Generate script** offers to save |
| `AutoPreview` | the Plots tab's **Auto** box |
| `PreviewMaxMB` | signal extracts larger than this (default 500 MB) are previewed only with **Preview**. Change it with `setpref('EphysAnalysisApp', 'PreviewMaxMB', 1000)` before opening the app |

## Why is my plot skipped?

The preview, **Plan** and the results give the same reason (`plotSkipReason`):

| Reason | Cause | Fix |
| --- | --- | --- |
| disabled | the plot's **Enabled** box is off | tick it |
| no sorted units | no spikes file with units and no sorting folder | run the Spikes step with sorted units, or sort ([Spikes tab](Spikes-Tab), [Sorting tab](Sorting-Tab)) |
| no detected spikes | the spikes file has no threshold detections | run the Spikes step with detection |
| no LFP extract (MUA, SPIKE, AUX) | the Signals step did not write that signal | enable it on the [Signals tab](Signals-Tab) and run it |
| no paired trials | trial scope, the `Trial` line, a filter / response / trial list / group-by, or a tuning plot on a dataset without paired trials | approve the pairing on the [Trials tab](Trials-Tab) and write the behavior file; or align in recording scope with no selection |
| no line X | the event or stop line is not among the dataset's lines (in trial scope: not among the lines seen in its trials) | check the line names on the Data tab |
| no trial parameter X | a group-by, tuning or series parameter the trials lack | pick one from the dataset's parameters |
| no probe map | the manifest names no probe file (probe maps only) | assign a probe on the [Probe tab](Probe-Tab) |

A plot that is not skipped can still fail when it runs, e.g. *no Stim onset event is left after the selection* or *none of the N events makes a usable epoch*. The message is in the results, on the Log tab and in the report.

## Related

- [Analysis configs](Analysis-Configs): every field of the config the app edits
- [Analysis scripting](Analysis-Scripting): the runner, generated scripts and the compute / render functions
- [Output files](Output-Files) and [Loading outputs](Loading-Outputs): what the analysis reads
- API: [EphysAnalysisApp](API-EphysAnalysisApp), [EphysAnalysisConfig](API-EphysAnalysisConfig), [EphysAnalysisRunner](API-EphysAnalysisRunner), [EphysAnalysisScript](API-EphysAnalysisScript), [Analysis functions](API-Analysis-Functions)
