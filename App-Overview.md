<!-- Generated from documentation/EphysPipelineApp.md ("## Launching", "## Window layout", "## Typical workflow", "## Reporting an issue", "## Sorted tables", "## Preferences", "## What the app writes to disk", "## Scripting against a running app") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

<!-- toc -->
**Contents**

- [Launching](#launching)
- [Window layout](#window-layout)
  - [The tab strip](#the-tab-strip)
  - [The status bar](#the-status-bar)
  - [The analysis app](#the-analysis-app)
  - [Copying files for the analysis app](#copying-files-for-the-analysis-app)
  - [The config model](#the-config-model)
  - [Which dataset does an action act on?](#which-dataset-does-an-action-act-on)
- [Typical workflow](#typical-workflow)
- [Reporting an issue](#reporting-an-issue)
- [Sorted tables](#sorted-tables)
- [Preferences](#preferences)
- [What the app writes to disk](#what-the-app-writes-to-disk)
- [Scripting against a running app](#scripting-against-a-running-app)

<!-- /toc -->

# Launching

This page and the tab pages are the reference for every control. New to the app? Start with the [pipeline app guide](Pipeline-App-Guide).

```matlab
EphysPipelineApp                 % open the window
app = EphysPipelineApp;          % open and keep a handle (app.Config, app.Project, ...)
EphysPipelineApp(Splash=false)   % no startup window
```

The constructor builds the UI, restores preferences, opens the last config
file if it still exists (else starts from defaults, "Untitled"), lists the
probe folder and scans the config's project when its root is there. The app
opens on the Project tab.

**Startup window.** While the app starts, a small window in the middle of
the screen shows its name, its version (the release, the commit and the
commit's date and time), whether a newer version is on GitHub, the step
under way (each tab built, the preferences, the config opened, the scan's
datasets) and a progress bar. It stays above all other windows, MATLAB's
included, without taking the focus. The main window is built hidden and
shows when it is ready;
the small one then closes. Alerts raised meanwhile (a config that cannot
be opened, datasets scanned with a problem) show on the main window once it
is up, and a [sorting queue kept](Run-and-Flow-Tabs#queued-sorting-runs) for the scanned
root is offered then. `Splash=false` starts without the small window; that
is the default under `matlab -batch` (the test runs). The class is
`AppSplash` (`pipeline/AppSplash.m`), shared with the analysis app and the
channel mapper: on Windows a Windows Forms window on a thread of its own
(`pipeline/private/AppSplashHost.cs`, compiled once into `tempdir`; it
paints without `drawnow`, so the hidden main window is not pushed to the
screen piece by piece, and it answers Windows while MATLAB is busy),
elsewhere a uifigure kept on top (`WindowStyle` `"alwaysontop"`).

**Newer version.** The first startup window of a MATLAB session asks GitHub,
in the background (`backgroundPool`), whether the repository's `main` has
commits this copy lacks (`ephysUpdateCheck`, GitHub's compare API; a copy
without git compares the `VERSION` release numbers). The line under the
version reads *Checking GitHub for a newer version ...* until the answer is
in, then *This is the latest version on GitHub.* or *A newer version is on
GitHub: N commits newer. Update with git pull.*; offline it says GitHub
could not be reached. A newer version is also written in the Command Window,
with the `git pull` command for this folder. Later startups in the session
reuse the answer. Nothing is fetched or changed. `Splash=false` asks nothing.

Most of a start is MATLAB making the window's
components, so the hidden window is laid out once, when it shows (the
status bar is not painted before), with the Project tab's contents alone:
each other tab is laid out the first time it is shown.

**Startup scan.** The reopened config's project root is scanned as **Scan**
does, its progress on the startup window. **File > Scan the project at
startup** turns this on or off (on by default, remembered between launches);
off, the window opens at once and **Scan** is left to the Project tab. A root that is not there is not
scanned, and neither is one on a network share (a `\\server` path or a
mapped network drive) that does not answer within 5 s (`folderReachable`):
the status bar says which and why, and **Scan** waits for when it can be
reached. The config reopened is the last file opened or saved: after **New
config** (no file yet) the next launch still reopens that file. A scan opens
only the recording files that are new or changed since this computer last
read them ([What Scan does](Project-Tab#what-scan-does)), so the first scan of a
project on a computer is the slow one.

**New config**, **Open config...**, **Open recent**, **Create synthetic test
project...** and closing the window ask first when the config has unsaved
changes (**Save** / **Discard** / **Cancel**). Closing also asks before it
leaves a copy running (**Close anyway** / **Stay open**): the copy finishes on
its own, but nothing is left to verify it or write its `session_manifest.json`;
**Copy selected** again later completes and checks it. It asks the same when
Kilosort4 runs are queued and not started, because closing drops them. Then it
cancels a running pipeline, stops the app's timers (the Kilosort4 and copy
monitors, the resource monitor) and saves the preferences. Python processes
that are already sorting keep running.

# Window layout

![The Project tab of a scanned project](images/app-project-tab.png)

- **Menu bar**
  - **File**: New config (Ctrl+N), Open config... (Ctrl+O), Open recent (the
    last 8 files), Save config (Ctrl+S), Save config as..., Export copy of
    config..., Generate script (Compact (loads the saved config)... |
    Standalone (every parameter written out)...), Create synthetic test
    project... (see [Synthetic test project](Synthetic-Tab#synthetic-test-project)), Open
    analysis app... (see [The analysis app](#the-analysis-app)), Channel
    mapper... ([`ChannelMapperApp`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/ChannelMapperApp.md), as the Probe tab's
    **Map channels...**), Close.
  - **Dataset**: one checkable item per scanned dataset; the checked one is
    the [active dataset](#which-dataset-does-an-action-act-on). **View
    manifest...** at the bottom opens the active dataset's manifest in the
    [manifest viewer](https://github.com/dstolz/ephys_analysis/blob/main/documentation/ManifestViewerApp.md).
  - **Run**: Validate config, Show plan, Run pipeline (Ctrl+R), Rehearse (no
    files), Cancel, and the check item **Ask before running** (on by default:
    a run asks first, see [Validate, plan, run](Run-and-Flow-Tabs#validate-plan-run)).
  - **Help**: opens the [GitHub wiki](https://github.com/dstolz/ephys_analysis/wiki)
    in the browser. Help for this tab (the page for the tab that is shown),
    Documentation home, **Keyboard shortcuts and right-click menus** (a window,
    not a wiki page: the menu shortcuts, the keys of the Visualize and
    Artifacts plots and the right-click menus), App guide, Quick start, App overview, Output files,
    Troubleshooting and FAQ, Scripting guide, Pipeline configs. If no
    browser opens, an alert shows the address.
    Its last two items file against the
    [repository](https://github.com/dstolz/ephys_analysis/issues) instead:
    **Report an issue on GitHub...** and **Request a feature on GitHub...**
    (see [Reporting an issue](#reporting-an-issue)). The very last,
    **About EphysPipelineApp**, shows the version and git commit of the
    code, the repository folder and the MATLAB release; **Copy** puts them
    on the clipboard.
- **Toolbar**, under the menu bar: the menus' most used commands as icons,
  each calling the same method as its menu item. Its tooltip names the
  item's shortcut, if it has one (Ctrl, or Cmd on a Mac). In groups:

  | Tool | Menu item |
  | --- | --- |
  | New config, Open config, Save config | File (Ctrl+N, Ctrl+O, Ctrl+S) |
  | Validate config, Show plan (runs nothing), Run pipeline, Rehearse (no files), Cancel run | Run (Run pipeline: Ctrl+R) |
  | View the active dataset's manifest | Dataset → View manifest... |
  | Open analysis app, Copy files for the analysis app, Channel mapper | File |
  | Help for this tab | Help |

  Run pipeline and Rehearse are off while a Run goes, and Cancel run is on
  only then, as on the Run tab. The icons are
  `pipeline/icons/toolbar/<Tag>.svg`.
- **Title**: `Ephys pipeline - <config name>  [<file>]`, with `*` in
  front while the config has unsaved changes.
- **Tab strip**: one button per tab, colored by the tab's state
  ([The tab strip](#the-tab-strip)), with a short bar between groups of tabs.
  The open tab's title is bold, with a blue underline.
- **Status bar** (bottom): the last action on the left, a suggested next step
  on the right ([The status bar](#the-status-bar)).

## The tab strip

The tabs, in workflow order:

| Tab | Use it to |
| --- | --- |
| [Copy](Copy-Tab#copy) | copy subjects' sessions (a recording and its Epsych2 file) from the source to local session folders, by hand or at an interval ([scheduled copy](Copy-Tab#scheduled-copy)); stitch restarted ePsych sessions |
| [Project](Project-Tab#project) | name the config, scan a folder for recordings, tick the datasets to process, set the output root and the source settings, associate Epsych2 sessions |
| [Trials](Trials-Tab#trials) | review and approve how the trials pair with the trial digital line, name the digital lines, prefetch the lines of many datasets |
| [Probe](Probe-Tab#probe) | pick probe maps, assign them, exclude bad channels |
| [Artifacts](Artifacts-Tab#artifacts) | set the common reference, set up and preview automatic artifact detection, mark manual periods |
| [Sorting](Sorting-Tab#sorting) | configure Kilosort4, associate sorted output, open phy |
| [Signals](Signals-Tab#signals) | derive LFP / MUA / SPIKE / AUX signals |
| [Spikes](Spikes-Tab#spikes) | detect spikes by threshold |
| [Export](Export-Tab#export) | write an NWB 2 file |
| [Analysis](Analysis-Tab#analysis) | run an analysis config from the analysis app over the selected datasets: its figures and report |
| [Diagram](Run-and-Flow-Tabs#diagram) | see a diagram of what the config does; click a box to open its settings |
| [Run](Run-and-Flow-Tabs#run) | validate, plan and run; watch progress, results and the computer's load |
| [Review](Review-Tab#review) | inspect sorted units and their quality metrics, add notes, open phy |
| [Visualize](Visualize-Tab#visualize) | plot the recording, the sorting `.bin` or a derived signal, with sorted units and detected spikes over it; open the Artifacts tab's plot to mark periods by hand |
| [Synthetic](Synthetic-Tab#synthetic) | design, preview and write a synthetic dataset |
| [Clean up](Clean-Up-Tab#clean-up) | free local disk space once datasets are preprocessed, or remove what chosen steps wrote |

Each tab button shows an icon above its title
(`pipeline/icons/tabs/<title>.svg`, lower case without spaces) and is colored
by the tab's state. Its tooltip says why. A tab that needs attention also
carries a sign after its name, so the color is not the only cue: `!` for amber
(**Probe !**) and `x` for red (**Run x**), and while that tab is shown the
status bar's right side gives the first reason in place of the suggested next
step (`TabState`, `TabReason`; `syncTabStrip`, `showTabReason`). A short vertical bar separates the
groups: Copy | Project to Analysis | Diagram, Run | Review, Visualize |
Synthetic | Clean up.

| Color | State | When |
| --- | --- | --- |
| gray | disabled | Artifacts, Sorting, Signals, Spikes, Export, Analysis: the step is switched off. The Artifacts tab still turns amber or red for the common reference's (`Reference` section's) and ICA denoising's (`ICA` section's) problems, since every step reads them |
| green | ready | the step is enabled and its settings raise no issue. Project: datasets are scanned. Trials: every selected pairing is approved. Probe: every selected dataset has a probe, its own or the default |
| amber | needs attention | config warnings for the tab. Project: no datasets scanned. Trials: some selected pairings are not approved. Probe: selected datasets without a probe, or whose probe file is not there |
| red | error | config errors for the tab; a run refuses to start |
| blue | busy | Run while the pipeline runs; Copy while a copy runs in the background |
| white | neutral | Copy, Diagram, Run, Review, Visualize, Synthetic and Clean up otherwise; Probe and Trials when there is nothing to judge |

## The status bar

The left side of the status bar shows the last action. The right side
suggests the next one from the project's state: scan a project; assign probes
(while some datasets have none, their own or the default); enable steps; run
the pipeline (with the count of sorted datasets); once every dataset has
sorted output, run the remaining steps or open Review. Tabs post their own
hints there too.

## The analysis app

**File → Open analysis app...** opens [`EphysFigGenApp`](Analysis-App),
a separate window for quick-look figures of this project's outputs (PSTHs,
rasters, evoked potentials, rates, tuning, probe maps). With a project root
set it opens on that root, output root, name pattern and Open Ephys recording
mode, with the analysis app's own last config and its figures, that config's
source switched to this project (so it is unsaved there, as its status bar
says); with no last config, on a new quick look config. Without a project
root it opens its own last config as it is. The Project tab's **Tools**
panel opens it on chosen datasets the same way. It reads the files the pipeline wrote and
changes nothing here. It lives in the repository's `analysis` folder: when
that folder is not on the path, an alert says so.

## Copying files for the analysis app

**File → Copy files for the analysis app...** (the folder-arrow tool on the
toolbar) copies just the files [`EphysFigGenApp`](Analysis-App)
reads, for the ticked datasets (every dataset when none is ticked), to
another folder, so the analysis runs on another computer without the
recordings or the rest of the pipeline's outputs. The window
([`AnalysisCopyDialog`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/AnalysisCopyDialog.m)) has the
destination, the choices below, and a table with a row per dataset (untick a
row to leave it out) showing its file count and size, the progress of the
copy and what is missing (no behavior file, no sorted units, ...).

| Choice | Copies |
| --- | --- |
| always | `<Name>_manifest.json`, `<Name>_behavior.mat`, `<Name>_favorites.json` (when the dataset has stars), and the smallest extract file (the digital events are in it) |
| Signal files | the extract files holding LFP, MUA, SPIKE and / or AUX (a file with several is copied once). Default: LFP, MUA and AUX |
| Detected spikes | `<Name>_spikes.mat`, for figures that observe or read detected spikes |
| Sorted units | *Essential files* (default): spike times, clusters and templates, the channel files, `params.py`, `settings.json` and the `cluster_*.tsv` tables, without the large feature files; *Whole folder*; or *None* |
| Sorted binary | the `.bin` / `temp_wh.dat` the sort read (large). Without it the unit waveforms are drawn from the templates |
| Probe file | the probe `.json` the manifest names, put beside the manifest |
| If the folder has files | *Replace changed files* (default), *Keep existing files* (copy only the missing ones) or *Make a new `_v2` folder* |

Each dataset goes to `<folder>\<subject>\<session>` (its key, as the
[Transfer section](Run-and-Flow-Tabs#copying-the-outputs-elsewhere) lays out), copied in the
background by `OutputTransfer` (robocopy, Windows only), so the window can
stay open while the copy runs; **Stop** ends it and keeps what is copied.
**Check the copies by checksum** adds a SHA-256 pass. The choices and the
destination are remembered (preference group `AnalysisCopyDialog`).

**After a Run.** The Run tab's **Copy files for the analysis app** box (the
config's `AnalysisCopy` section, saved with the config) does the same copy
without the window once a Run has made the files. It uses the choices and
the destination last used in the window, so choose them there once and close
the window (or press **Copy**) to keep them; a Run with the box ticked and no
destination ever chosen is refused up front. The box is read by the app, not
by `EphysPipeline.run`. A Run that ran to its end and was not a dry run
copies the datasets it processed, in the background, with their progress in
the last row of the Run tab and the details in the Run log (lines starting
`[analysis copy]`):

- a dataset with an error among its results is left out (its files may be
  incomplete);
- a dataset whose background sort is still going (`launched` or `queued`) is
  copied when that sort ends, and not at all when it fails or is stopped.
  This wait is lost when the app is closed, which asks first;
- what the window would list as missing (no behavior file, no sorted units,
  ...) is logged per dataset.

The config does not validate with **Copy outputs to** set to **move**: the
move removes the outputs here once they are copied, while the files for the
analysis app are read from them.

On the other computer, `EphysFigGenApp("<folder>")` finds the datasets
(a root of outputs without recordings is read as its datasets). The manifest
names the probe file by its path on the pipeline computer; the analysis uses
the file of the same name beside the manifest when that path is not there
(`DatasetOutputs.probeFile`), so probe maps and depth order work from the
copy. The list of files for a dataset is
[`DatasetOutputs.analysisFiles`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/DatasetOutputs.md#files-for-the-analysis-app).

## The config model

Every control on the Project through Analysis tabs is bound to a section of
`app.Config`. Editing a control re-gathers the config
(`gatherConfig`), pushes the new settings into the scanned datasets, syncs the
enable states (tab strip colors and the Run tab's checklist) and updates the
unsaved marker. **Open** / **New** push a config into the controls
(`applyConfig`). Each step has an **Enabled** box on its own tab; the Run
tab's checklist shows the same boxes.

What the app holds lives in one of three places:

| Where | What | Saved |
| --- | --- | --- |
| the pipeline config (a `.json` file) | every step's settings and which steps are enabled, the project root, output root and name pattern, the source settings, the digital-line names and polarity, the dataset selection | by **File → Save config**; `*` in the title marks unsaved changes |
| each dataset's manifest (`<Name>_manifest.json` in its recording folder) | what belongs to one recording: its probe, excluded channels, manual artifact periods, ICA components, sorted-output folder, Epsych2 session and trial-pairing cuts | at once, when they change; a config never holds them |
| the app preferences ([Preferences](#preferences)) | what belongs to neither: the window, the probe folder, the phy command, recent configs, table layouts and sorts, display options, the Copy, Synthetic and Clean up tabs' settings | on close, and when some of them change |

So one config can run on another project, and what was decided about one
recording survives a rescan, a new config and a script that runs the same
recordings.

Opening a config whose values some fields cannot show (a number outside a
field's limits, an unknown dropdown value) lists them in an alert: those
fields show another value, the working config is what the controls show, and
the title marks it unsaved. A config the controls cannot show at all is
refused, and the one shown before stays (at startup: the defaults). A config
for another project root drops the scanned project, whose ticks do not become
the config's selection: **Run** and **Show plan** then need a **Scan** of the
config's root (`EphysPipelineApp:NoProject` /
`EphysPipelineApp:OtherProject`).

Text fields that hold channel lists and notch frequencies are kept as typed;
they are parsed when a run starts, and a run reports the first field it
cannot parse. The Kilosort4 parameter fields are parsed on every edit: while
one does not parse, the working config keeps its last good values, the status
bar says why (`EphysPipelineApp:SortingNumber`), and **Run**, **Save**,
**Save as**, **Export copy**, **Validate** and **Generate script** refuse.

While a run is under way, config edits are not pushed onto the datasets it is
processing (they are when it ends), **Scan** and **Refresh metadata** are
off, and the edits that change the datasets are refused: probe, exclusions,
**Left out** and **Suggest**, **Detect / Preview**, behavior **Associate
file** / **Clear**, manual periods, the sorted-output folder, the Trials
tab's approve, prefetch and write, and the Source settings (a rescan).

## Which dataset does an action act on?

There are two kinds of target. Batch work uses the **ticked** rows of the
Project table. Everything that works on one dataset uses the **active
dataset**. There is always exactly one active dataset once a project is
scanned (after a rescan, the one that was active, found again by its folder
when it is still there; else the first). You choose it in any of three
places, and all of them always show the same one:

- the **Dataset menu** (the active dataset is checked). It lists the datasets
  ticked in the Project table, including ticked rows the filters hide;
  every dataset, ticked or not, is under its **All datasets** submenu;
- a **Dataset** box on the Trials, Probe, Artifacts, Sorting, Spikes and
  Visualize tabs. It lists the same ticked datasets (every dataset
  when none is ticked), plus the active dataset if it is not ticked;
- a click on a row of the Review tab's **Datasets** table, which lists the
  same datasets with the state of their sorts (see [Review](Review-Tab#review));
- a click on a row of the **Project table** (the active row is bold on light
  blue; no row is highlighted while the filters hide it, but it stays
  active).

When the active dataset changes, results shown for the previous one are
cleared: a loaded trial pairing, the Artifacts preview and the Spikes
preview. The Review tab loads the new dataset's sorted output (at once when
the tab is open, else when you open it), and so does the Visualize tab. Until
it does, a Visualize plot of the previous dataset stays on screen, the status
line names the dataset it shows. A plot stays tied to the dataset it was drawn from: a rescan finds
that recording again by its folder.

| Action | Target |
| --- | --- |
| Trials: every control but Prefetch ticked; Probe: Exclude channels, the channel-count check; Artifacts: Detect / Preview, Manual periods...; Sorting: Use folder / Use auto / Open in phy, Optimize for probe (the default probe when the dataset has none); Spikes: Preview; Analysis: Open report / Open figures folder (the active dataset's first); Visualize; Review; Project: Associate file / Clear, the Tools panel set to **Active dataset** | the **active dataset** |
| Run pipeline, Dry run, Run this step, Plan, Signals / Export / Analysis target tables; Project: Find sessions for selected, the Tools panel set to **Ticked datasets**; Clean up: Preview and the files it lists | the rows **ticked** in the Project table (`Project.Selection = "list"`), or **all** datasets when none are ticked (`"all"`) |
| Trials: Prefetch ticked; Probe and Artifacts: Apply to ticked datasets | the rows **ticked** in the Project table; with none ticked it asks you to tick some |
| Probe: Assign to selected datasets | the rows **ticked** in the Project table, or the **active dataset** when none are ticked |
| Project: Tags... (and Dataset → Tags...) | the rows **selected** (highlighted) in the Project table, ticked or not, or the **active dataset** when none is selected |
| Project: a click on a Tags cell | that row's dataset (it becomes the active one) |
| Probe: Assign to all datasets | every dataset |

# Typical workflow

0. **Copy** (when the recordings are still on the source): find the subjects'
   sessions for the day, check the pairing, **Preview (dry run)**, then
   **Copy selected**. The copy runs in the background, so the rest of the app
   stays usable; the copied sessions open as the project when it finishes. If
   it is canceled or interrupted, **Copy selected** again completes it. A
   [Scheduled copy](Copy-Tab#scheduled-copy) does the copying by itself, at an
   interval, without MATLAB open.
1. **File → New** (or open a saved config). Name it on the Project tab.
2. **Project**: set the project root, press **Scan**; set an output root and
   the name pattern (and the source settings, for Open Ephys or TDT
   recordings). Tick the datasets to process.
3. **Behavior** and **Trials**: a copied session's Epsych2 file is associated
   at the scan; otherwise point the Project tab's **Behavior files (Epsych2)** panel at the
   Epsych2 files. On the Trials tab, name the digital lines if needed (Open
   Ephys `TTL4` → `InTrial`), then review and approve each dataset's pairing,
   or let **Auto approve when the counts match** approve the clean ones.
4. **Probe**: pick a probe map, **Assign to all datasets** or set it as the
   config's default probe. Enter per-recording **Exclude channels**.
5. **Artifacts** (optional): set the common reference, and ICA denoising if
   many channels share noise ([ICA components](Artifacts-Tab#ica-components)); tune and
   preview the detector; mark manual periods on its plot (**Manual periods...**).
6. Enable the steps you want on their tabs (**Sorting**, **Signals**,
   **Spikes**, **Export**, **Analysis**) and set their options. Each tab has **Run this
   step** for a single step over the selected datasets. For **Analysis**,
   make an analysis config in the analysis app first (**Open in the
   analysis app**) and choose it. The **Diagram** tab shows what the config
   does.
7. **Run**: **Validate**, **Show plan**, then **Run** (or **Rehearse (no files)**).
8. **File → Save config**. Each run has already saved its standalone script
   in the project root (**Save the pipeline script on each run**, Project
   tab); **Generate script** writes either form wherever you choose.
9. **Review**: inspect sorted units, or open them in phy. After curating in
   phy, run **Export** again (with **Overwrite**) so the NWB file carries the
   curated labels.
10. **Clean up** (optional): once the outputs are written, free the local
    disk space the raw recordings, the sorting copies of them and the
    Visualize tab's envelopes take.

No data at hand? **File → Create synthetic test project...** writes a
complete test project (recordings, Epsych2 sessions, sorted output, a
config) and opens it; see [Synthetic test project](Synthetic-Tab#synthetic-test-project).

---

# Reporting an issue

**Help → Report an issue on GitHub...** and **Help → Request a feature on
GitHub...** compose a GitHub issue from the session you are in. Both open the
same dialog: a title, a box for what happened (or what you would like the app
to do), tick boxes for what to send with it, and a preview of the whole report
exactly as it will be sent.

| Ticked | What it sends |
| --- | --- |
| System info | MATLAB release and platform, OS, compute threads, memory, GPUs, the Python interpreter (`pyenv` and the Sorting tab's), the installed toolboxes, the version of the code with its git commit, branch and whether it has uncommitted changes, and the repository folder |
| Pipeline options | the working config as the controls hold it now (name, file, unsaved edits, enabled steps, roots, dataset counts, active dataset, selected tab, whether a run is going) and the whole config as JSON, written the way **Save config** writes it — **this carries your file paths** |
| Logs and last error | the last 60 lines of the Run, Kilosort and Copy logs, each saying how many lines it had, and the error the last run stopped on with its stack |

A bug report starts with all three ticked and a feature request with only the
system info; untick anything you would rather not send. Nothing leaves the app
until you press a button:

- **Open on GitHub** puts the whole report on the clipboard and opens the
  repository's new-issue form with the title, the report and the label (`bug`
  or `enhancement`) filled in. Nothing is filed until you submit it there, and
  you can edit it further on the page. A report longer than the address bar
  holds is cut at a line boundary and says so in the body: paste the whole of
  it from the clipboard. If no browser opens, an alert shows the address.
- **Copy report** puts the report on the clipboard and leaves the dialog open,
  for filing it somewhere else (email, an existing issue).

Scripted, `app.issueReport("bug")` returns the same report (name-value
`Description`, `System`, `Config`, `Logs`, `MaxLogLines`) and
`app.issueURL("bug", title, body)` the prefilled address.

The dialog, the address and the system lines are
[`IssueReport`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/IssueReport.m), which the analysis app's Help menu
uses too ([Reporting an issue](Analysis-App#reporting-an-issue) there);
each app writes only its own report.

# Sorted tables

Every table that lists things sorts on a header click: the Project, Trials,
Review Datasets and units, Clean up, Copy, Run results and Artifacts Selection tables, the
plan tables of the Signals, Export and Analysis tabs, and the issue, preview,
probe, line, artifact and channel tables. (The tables that are settings to
edit, where the row order is the setting, do not: the probe rules, the
synthetic design, the probe designer and the channel mapper.) A uitable sorts
only what it shows, and the app fills a table again whenever its data changes
(another dataset, a reload, an edit, a new preview). So for the Project, Trials,
Review Datasets and units, Clean up, Copy, Run results, Selection and plan tables the app keeps the click itself, the column and the direction the rows
show ([`TableSort`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/TableSort.m)), puts every new set of rows in
that order, and saves it as the `TableSorts` preference at once: the sort
holds for every dataset and the next session. Right-click one of them for
**Clear sort**, which names the sort it clears and returns the rows to the
app's own order (the project's datasets, trial order, cluster id, Remove rows
first and largest first, the chosen method's statistic, the pipeline's own
order of the plan, sessions in time order). A column the rows do not have (a
trial parameter another session lacks) leaves them in that order, and the sort
applies again where the column is. The other tables sort the display only, and
show the app's order again when they are filled again. The Project table's hint
line says this; the Review, Clean up and Run results tables, whose grids have no
room for a line, say it in their tooltips.

The Copy table is sorted by sorting the sessions themselves (`CopySessions` and
its ticks, results and messages move together), so the selection, the ticks and
Stitch go by the rows shown. While a background copy runs the sessions keep their
order, a click shows its sort only, and the table takes the remembered sort again
when the copy ends. The Run results table has a hidden last column, `Order`, the
pipeline's own order of the rows, which **Clear sort** returns to.

The rows are sorted by that column alone, ties in the app's order. Numbers,
dates and categories sort by value and text ignoring case; empty cells, NaN
and missing values go last in either direction. Until the next refresh the
rows are in the uitable's own sort, which may order missing values or
mixed-case text differently. Every row keeps its link to its data in any order:
datasets through their index, units through the cluster id, files through
the plan row, trials and the flag colors through the trial number.

# Preferences

Stored under the group `'EphysPipelineApp'` through [`AppPrefs`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/AppPrefs.m), which keeps
them as MATLAB preferences unless the environment variable `EPHYS_APP_PREFS_FILE` names a file (the test
suites and screenshot scripts use a temporary one, so they never change yours). Only what is **not** part
of a config lives here:

| Key | Contents |
| --- | --- |
| `FigurePosition` | window position/size (clamped to the screen on restore) |
| `ProbeFolder`, `PhyCmd`, `ReviewFolder`, `ScriptFolder` | paths |
| `PythonExe` | the Python exe last set on the Sorting tab, which a new config starts with |
| `LastConfigFile`, `RecentConfigs` | the last config file opened or saved, reopened (and its project scanned) on launch; **New config** leaves it. The File → Open recent list |
| `DatasetsColumnOrder` | the Project table's column order (table variable names) |
| `TableSorts` | the sort of each [sorted table](#sorted-tables): one field per table (`Datasets`, `Trials`, `Review`, `ReviewDatasets`, `Cleanup`, `ArtSelection`, `Copy`, `RunResults`, `SignalsPlan`, `ExportPlan`, `AnalysisPlan`), each the column last clicked (a table variable name; the header for the Review, Review Datasets and Clean up tables) and its direction (`ascend` / `descend`) |
| `TrialsParamColumns`, `TrialsColumnOrder` | the trial parameters shown in the Trials table, and its column order (table variable names; a parameter column is `Param_<name>`) |
| `TrialsLabelParams` | the trial parameters written as trial labels in the Trials plot |
| `VizOptions` | the Visualize tab's display settings |
| `ArtifactViewOptions` | the Artifacts tab's viewer options: Context, Channels, Scale (and Lanes when Manual), Color by shank, Shade artifacts, ICA, Follow component, Heatmap, Traces on top. The detection settings and the reference are the config's; Order by probe and the Shanks buttons follow the dataset's probe |
| `ReviewShankOptions` | the Review tab's shank plot: Spikes (`spikes`), the count of spikes read (`count`), Mean ± (`mean`) and its band (`band`: `SD`, `SEM` or `none`). The Shanks buttons follow the sort's shanks |
| `CopyOptions` | the Copy tab's subject, roots, pairing and copy options (not the dates) |
| `SynthOptions` | the Synthetic tab's settings and its design (as `SyntheticDesign` JSON in `design`; a design saved by an older generator is not restored) |
| `DiagramView`, `DiagramLayout`, `DiagramDirection` | the Diagram tab's **View** (`detail` \| `overview`), **Layout** (`tree` \| `steps`) and **Direction** (`vertical` \| `horizontal`) |
| `QueueSortingRuns` | the Run tab's **Queue the waiting runs; the Run goes on** switch |
| `ConfirmRun` | `false` once *Don't ask again* was ticked in the question before a run (**Run → Ask before running** turns it back on) |
| `KeptSortingQueue` | the sorting queues kept at Close (**Keep the queue for next time**), one element per project root: `root`, `saved` (when), `runs` (`Name`, `key`: the dataset's folder relative to the root, `prepared`: the run `launchSorting` starts). Offered back, then removed, once that root is scanned ([Run](Run-and-Flow-Tabs#run)) |
| `KeptSortingRuns` | the background Kilosort4 runs going at Close (`EphysPipeline.emptyRuns` shape), followed again, then removed, at the next launch |
| `CleanupOptions` | the Clean up tab's kinds of file and steps to remove, **Removed files go** and its folder, and **Show the files that remain** |

To reset: `AppPrefs.rmpref('EphysPipelineApp')` with the app closed. Older
preference groups are not read. The [scheduled copy](Copy-Tab#scheduled-copy) is not a
preference: its settings live in its own file, which its Windows task reads.

# What the app writes to disk

| File | When |
| --- | --- |
| pipeline config `.json` | File → Save / Save as / Export copy (default folder `pipeline/pipeline_configs`) |
| generated `.m` script | File → Generate script |
| `<project root>/pipeline_<config name>.m` | each run with **Save the pipeline script on each run** ticked (not a dry run) |
| `<output root, else project root>/pipeline_runs/<runId>_<config name>.json` | each run (not a dry run): its run record |
| `<Folder>/<Name>_manifest.json` | scan, probe assignment, exclusion change, manual artifact edit, **ICA components...** **Save** (its `ica` block: the components removed, who chose them and the model they were chosen on; also written when a suggestion is made or a choice voided), sorting / behavior association, **Approve pairing** / **Mark unreviewed** (and an automatic approval), each sorting launch and completion |
| `%LOCALAPPDATA%\ephys_analysis\recording_index.mat`: what was read from each recording file, so the next scan does not open it ([What Scan does](Project-Tab#what-scan-does)) | scan and **Refresh metadata**, when a file was read that the index did not hold |
| Open Ephys part folders (`openephys-part.json`) inside a session folder | a scan with **one dataset per recording** |
| `<outputFolder>/<Name>_events.mat` | Trials **Load** or **Prefetch ticked** (a cache of the digital lines) |
| `<outputFolder>/<Name>_behavior.mat` | the behavior step, or Trials **Write behavior .mat** |
| `<outputFolder>/<Name>.bin` (or `<Name>_ks4.bin`; in `Sorting.BinDir` instead of the output folder when that is set) + `.json`, `<outputFolder>/kilosort4/{settings.json, run_ks4.py, ks4_launch.cmd, ks4_run.log, ks4_status.json, ks4_exit.txt}` and the phy files (plus `<probe>_excluded.json` with excluded channels, `<probe>_spaced.json` with `shank_spacing`, and `previous_<yyyyMMdd_HHmmss>/` holding an earlier sort's curation) | Sorting (a dry run writes only `settings.json` and `run_ks4.py`, into `kilosort4/dryrun/`) |
| `<outputFolder>/<Name>_artifacts.json` | Artifacts (cache), and the precompute after a copy ([Precompute for curation](Copy-Tab#precompute-for-curation)), which also writes `<Name>_events.mat`, `<Name>_ica.mat` and the recording's envelope (and, with the ICA model there, the ICA components' activity) |
| `<outputFolder>/<Name>_ica.mat` | ICA denoising: the fitted model, written by the first read of the recording with ICA on (**ICA components...**, **Fit ticked**, **Detect / Preview**, a run). It is a record of what the components were taken from, not a disposable cache, and is kept with the manifest |
| `<outputFolder>/<Name>_envelope_<what>.dat` (a `.partial` file while it is built) | Visualize, in the background, the first time it shows a signal, and the Artifacts tab (the recording as stored, and with an ICA model the ICA components' activity, `<Name>_envelope_components.dat`) the first time it shows a dataset: the min / max that wide views and the overview strips draw ([format](File-Formats#signal-envelope-name_envelope_whatdat)) |
| `<Name>_extract_<TYPE>.mat` (or `<Name>_extract.mat`), `<Name>_spikes.mat`, `<Name>.nwb` (+ `<Name>_nwbinspector.json`) | Signals, Spikes, Export |
| the analysis config's figure files (by default `<output root, else project root>/analysis/<Name>_<Plot>.png` / `.svg`), its report beside them (by default `<output root, else project root>/analysis/analysis_report.html`) and `<report folder>/analysis_runs/<runId>_<name>.json` | Analysis (a dry run writes nothing) |
| `cluster_notes.tsv`, `quality_metrics.json`, `quality_report.html` in the sorted-output folder | a Review **Notes** edit; loading a sort on the Review tab (the metrics' cache); Review **QC report** |
| probe `.json` in the probe folder | Import, Designer save, Notes edit |
| `<probe>.ks4.json` next to a probe map | **Optimize for probe**, when it generates the file |
| a diagram `.html` | Diagram **Save as HTML...**; **Open in Browser** writes one to a temporary file |
| `<parent>/synthetic_ephys/...` | File → Create synthetic test project (recordings, sessions, sorted output, probe, config, README) |
| `<Folder>/<Subject>/<Subject>_<start>/`: the recording, its Epsych2 session, `kilosort4/` (ground truth), `<Name>_manifest.json`, `<Name>_synthetic.json` and, with a synthetic probe, `<Name>_probe.json`; a design `.json` | Synthetic → Generate... (Preview writes nothing); Save design... |
| `<Destination>/<SUBJ>/<recording folder>/`: the copied files (for a stitched session, `<earliest ePsych file>_stitched.mat` instead of the ePsych files), `session_manifest.json`, `session_copy_robocopy.log` | Copy → Copy selected, in the background (Preview writes nothing); each scheduled run |
| `%LOCALAPPDATA%\ephys_analysis\copy_jobs\<batch>\`: the copy engine's job, progress and heartbeat files | while a copy batch is in flight; removed when it ends |
| `%LOCALAPPDATA%\ephys_analysis\copy_schedule\`: `schedule.json`, `task.xml`, `startup.m`; the Windows task `\ephys_analysis\Copy sessions (<user>)` | Copy → Save schedule (Remove deletes the task and the first two) |
| the same folder: `copy_schedule.log` (appended; the previous 5 MB in `copy_schedule.1.log`), `last_run.json`, `matlab.log` | each scheduled run |
| `%LOCALAPPDATA%\ephys_analysis\precompute_jobs\<job>\`: `job.json`, `status.json`, `log.txt`, `matlab.log`, `startup.m`, `cancel` | Copy selected with a step ticked on the Precompute panel ([Precompute for curation](Copy-Tab#precompute-for-curation)); deleted after a week |
| `<Folder>/<Name>_cleanup.json`; **deletes**, recycles or moves (to `<folder>\<dataset key>\...`) the files the Clean up preview marks Remove | Clean up → Delete / Recycle / Move files..., after its confirmation |

A dataset's output folder (`<outputFolder>`) is `<Output root>/<Name>` when an
output root is set, else the recording folder (`<Folder>`). Raw recording
files are only read, except that Clean up removes local copies whose source
still holds them. The source tree is only read.

# Scripting against a running app

```matlab
app = EphysPipelineApp;
% ... scan in the GUI ...
cfg = app.Config;                 % the working EphysPipelineConfig
P   = app.Project;                % EphysProject
ds  = P.Datasets(1);              % EphysDataset (probe, exclusions, manual artifacts, SortingDir, BehaviorFile)
app.openConfigFile("D:\EPHYS\pipeline.json");
app.onScan();                     % same as the Scan button
app.selectDataset(2);             % make dataset 2 the active dataset
app.runPipeline(Steps="spikes");  % same as Run this step
app.KSRuns                        % background runs being monitored
app.KSQueue                       % prepared runs waiting for a slot (Queue the waiting runs)
```
