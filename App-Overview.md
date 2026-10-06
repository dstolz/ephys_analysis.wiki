<!-- Generated from documentation/EphysPipelineApp.md ("## Launching", "## Window layout", "## Typical workflow", "## Reporting an issue", "## Sorted tables", "## Preferences", "## What the app writes to disk", "## Scripting against a running app") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

# Launching

```matlab
EphysPipelineApp            % open the window
app = EphysPipelineApp;     % open and keep a handle (app.Config, app.Project, ...)
```

The constructor builds the UI, restores preferences, opens the last config
file if it still exists (else starts from defaults, "Untitled"), and lists the
probe folder. The app opens on the Project tab.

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
  - **Run**: Validate config, Plan, Run pipeline (Ctrl+R), Dry run, Cancel.
  - **Help**: opens the [GitHub wiki](https://github.com/dstolz/ephys_analysis/wiki)
    in the browser. Help for this tab (the page for the tab that is shown),
    Documentation home, Quick start, App overview, Output files,
    Troubleshooting and FAQ, Scripting guide, Pipeline configs, Developer
    reference. If no browser opens, an alert shows the address.
    Its last two items file against the
    [repository](https://github.com/dstolz/ephys_analysis/issues) instead:
    **Report an issue on GitHub...** and **Request a feature on GitHub...**
    (see [Reporting an issue](#reporting-an-issue)). The very last,
    **About EphysPipelineApp**, shows the version and git commit of the
    code, the repository folder and the MATLAB release; **Copy** puts them
    on the clipboard.
- **Title**: `Ephys preprocessing - <config name>  [<file>]`, with `*` in
  front while the config has unsaved changes.
- **Tab strip**: one button per tab, coloured by the tab's state
  ([The tab strip](#the-tab-strip)). The open tab's title is bold, with a
  blue underline.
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
| [Export](Export-Tab#export) | write files for other tools (Chronux, FieldTrip, event epochs, kCSD-python, NWB) |
| [Analysis](Analysis-Tab#analysis) | run an analysis config from the analysis app over the selected datasets: its figures and report |
| [Diagram](Run-and-Flow-Tabs#diagram) | see a diagram of what the config does; click a box to open its settings |
| [Run](Run-and-Flow-Tabs#run) | validate, plan and run; watch progress, results and the computer's load |
| [Visualize](Visualize-Tab#visualize) | plot the recording, the sorting `.bin` or a derived signal, with sorted units and detected spikes over it; open the Artifacts tab's plot to mark periods by hand |
| [Review](Review-Tab#review) | inspect sorted units and their quality metrics, add notes, open phy |
| [Synthetic](Synthetic-Tab#synthetic) | design, preview and write a synthetic dataset |
| [Clean up](Clean-Up-Tab#clean-up) | free local disk space once datasets are preprocessed, or remove what chosen steps wrote |

Each tab button shows an icon above its title
(`pipeline/icons/tabs/<title>.svg`, lower case without spaces) and is coloured
by the tab's state. Its tooltip says why.

| Colour | State | When |
| --- | --- | --- |
| grey | disabled | Artifacts, Sorting, Signals, Spikes, Export, Analysis: the step is switched off. The Artifacts tab still turns amber or red for the common reference's (`Reference` section's) problems, since every step reads it |
| green | ready | the step is enabled and its settings raise no issue. Project: datasets are scanned. Trials: every selected pairing is approved. Probe: every selected dataset has a probe, its own or the default |
| amber | needs attention | config warnings for the tab. Project: no datasets scanned. Trials: some selected pairings are not approved. Probe: selected datasets without a probe, or whose probe file is not there |
| red | error | config errors for the tab; a run refuses to start |
| blue | busy | Run while the pipeline runs; Copy while a copy runs in the background |
| white | neutral | Copy, Diagram, Run, Visualize, Review, Synthetic and Clean up otherwise; Probe and Trials when there is nothing to judge |

## The status bar

The left side of the status bar shows the last action. The right side
suggests the next one from the project's state: scan a project; assign probes
(while some datasets have none, their own or the default); enable steps; run
the pipeline (with the count of sorted datasets); once every dataset has
sorted output, run the remaining steps or open Review. Tabs post their own
hints there too.

## The analysis app

**File → Open analysis app...** opens [`EphysAnalysisApp`](Analysis-App),
a separate window for quick-look figures of this project's outputs (PSTHs,
rasters, evoked potentials, rates, tuning, probe maps). With a project root
set it opens on that root, output root, name pattern and Open Ephys recording
mode; otherwise with its own last config. The Project tab's **Tools**
panel opens it on chosen datasets. It reads the files the pipeline wrote and
changes nothing here. It lives in the repository's `analysis` folder: when
that folder is not on the path, an alert says so.

## The config model

Every control on the Project through Analysis tabs is bound to a section of
`app.Config`. Editing a control re-gathers the config
(`gatherConfig`), pushes the new settings into the scanned datasets, syncs the
enable states (tab strip colours and the Run tab's checklist) and updates the
unsaved marker. **Open** / **New** push a config into the controls
(`applyConfig`). Each step has an **Enabled** box on its own tab; the Run
tab's checklist shows the same boxes.

What the app holds lives in one of three places:

| Where | What | Saved |
| --- | --- | --- |
| the pipeline config (a `.json` file) | every step's settings and which steps are enabled, the project root, output root and name pattern, the source settings, the digital-line names and polarity, the dataset selection | by **File → Save config**; `*` in the title marks unsaved changes |
| each dataset's manifest (`<Name>_manifest.json` in its recording folder) | what belongs to one recording: its probe, excluded channels, manual artifact periods, sorted-output folder, Epsych2 session and trial-pairing cuts | at once, when they change; a config never holds them |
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
the config's selection: **Run** and **Plan** then need a **Scan** of the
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
  ticked in the Project table, including ticked rows the token filters hide;
  every dataset, ticked or not, is under its **All datasets** submenu;
- a **Dataset** box on the Trials, Probe, Artifacts, Sorting, Spikes,
  Visualize and Review tabs. It lists the same ticked datasets (every dataset
  when none is ticked), plus the active dataset if it is not ticked;
- a click on a row of the **Project table** (the active row is bold on light
  blue; no row is highlighted while the token filters hide it, but it stays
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
| Trials: every control but Prefetch ticked; Probe: Exclude channels, the channel-count check; Artifacts: Detect / Preview, manual periods table; Sorting: Use folder / Use auto / Open in phy, Optimize for probe (the default probe when the dataset has none); Spikes: Preview; Export: Epochs to workspace; Analysis: Open report / Open figures folder (the active dataset's first); Visualize; Review; Project: Associate file / Clear, the Tools panel set to **Active dataset** | the **active dataset** |
| Run pipeline, Dry run, Run this step, Plan, Signals / Export / Analysis target tables; Project: Find sessions for selected, the Tools panel set to **Ticked datasets**; Clean up: Preview and the files it lists | the rows **ticked** in the Project table (`Project.Selection = "list"`), or **all** datasets when none are ticked (`"all"`) |
| Trials: Prefetch ticked | the rows **ticked** in the Project table; with none ticked it asks you to tick some |
| Probe: Assign to selected datasets | the rows **ticked** in the Project table, or the **active dataset** when none are ticked |
| Probe: Assign to all datasets | every dataset |

# Typical workflow

0. **Copy** (when the recordings are still on the source): find the subjects'
   sessions for the day, check the pairing, **Preview (dry run)**, then
   **Copy selected**. The copy runs in the background, so the rest of the app
   stays usable; the copied sessions open as the project when it finishes. If
   it is cancelled or interrupted, **Copy selected** again completes it. A
   [Scheduled copy](Copy-Tab#scheduled-copy) does the copying by itself, at an
   interval, without MATLAB open.
1. **File → New** (or open a saved config). Name it on the Project tab.
2. **Project**: set the project root, press **Scan**; set an output root and
   the name pattern (and the source settings, for Open Ephys or TDT
   recordings). Tick the datasets to process.
3. **Behavior** and **Trials**: a copied session's Epsych2 file is associated
   at the scan; otherwise point the Project tab's **Behavior** panel at the
   Epsych2 files. On the Trials tab, name the digital lines if needed (Open
   Ephys `TTL4` → `InTrial`), then review and approve each dataset's pairing,
   or let **Auto approve when the counts match** approve the clean ones.
4. **Probe**: pick a probe map, **Assign to all datasets** or set it as the
   config's default probe. Enter per-recording **Exclude channels**.
5. **Artifacts** (optional): set the common reference; tune and preview the
   detector; mark manual periods on its plot.
6. Enable the steps you want on their tabs (**Sorting**, **Signals**,
   **Spikes**, **Export**, **Analysis**) and set their options. Each tab has **Run this
   step** for a single step over the selected datasets. For **Analysis**,
   make an analysis config in the analysis app first (**Open in the
   analysis app**) and choose it. The **Diagram** tab shows what the config
   does.
7. **Run**: **Validate**, **Plan**, then **Run** (or **Dry run**).
8. **File → Save config**. Each run has already saved its standalone script
   in the project root (**Save the pipeline script on each run**, Project
   tab); **Generate script** writes either form wherever you choose.
9. **Review**: inspect sorted units, or open them in phy. After curating in
   phy, run **Export** again (with **Overwrite**) so its files carry the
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

# Sorted tables

Five tables sort on a header click: the Project table, the Trials table, the
Review units table, the Clean up preview and the Artifacts tab's per-channel
Selection table. A uitable sorts only what it shows, and the app fills a table
again whenever its data changes (another dataset, a reload, an edit, a new
preview). So the app keeps the click itself, the column and the direction the
rows show ([`TableSort`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/TableSort.m)), puts every new set of rows
in that order, and saves it as the `TableSorts` preference at once: the sort
holds for every dataset and the next session. Right-click a table for
**Clear sort**, which names the sort it clears and returns the rows to the
app's own order (the project's datasets, trial order, cluster id, Remove rows
first and largest first, the chosen method's statistic). A column the rows
do not have (a trial parameter another session lacks) leaves them in that
order, and the sort applies again where the column is.

The rows are sorted by that column alone, ties in the app's order. Numbers,
dates and categories sort by value and text ignoring case; empty cells, NaN
and missing values go last in either direction. Until the next refresh the
rows are in the uitable's own sort, which may order missing values or
mixed-case text differently. Every row keeps its link to its data in any order:
datasets through their index, units through the cluster id, files through
the plan row, trials and the flag colours through the trial number.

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
| `LastConfigFile`, `RecentConfigs` | reopened on launch; the File → Open recent list |
| `DatasetsColumnOrder` | the Project table's column order (table variable names) |
| `TableSorts` | the sort of each [sorted table](#sorted-tables): one field per table (`Datasets`, `Trials`, `Review`, `Cleanup`, `ArtSelection`), each the column last clicked (a table variable name; the header for the Review and Clean up tables) and its direction (`ascend` / `descend`) |
| `TrialsParamColumns`, `TrialsColumnOrder` | the trial parameters shown in the Trials table, and its column order (table variable names; a parameter column is `Param_<name>`) |
| `TrialsLabelParams` | the trial parameters written as trial labels in the Trials plot |
| `VizOptions` | the Visualize tab's display settings |
| `ArtifactViewOptions` | the Artifacts tab's viewer options: Context, Channels, Scale (and Lanes when Manual), Colour by shank, Shade artifacts. The detection settings and the reference are the config's; Order by probe and Shank follow the dataset's probe |
| `CopyOptions` | the Copy tab's subject, roots, pairing and copy options (not the dates) |
| `SynthOptions` | the Synthetic tab's settings and its design (as `SyntheticDesign` JSON in `design`) |
| `DiagramView`, `DiagramLayout` | the Diagram tab's **View** (`detail` \| `overview`) and **Layout** (`tree` \| `steps`) |
| `ShowRunDiagram` | the Run tab's **Show the run diagram** switch |
| `MonitorResources` | the Run tab's **Monitor CPU, memory, disk and GPU** switch |
| `QueueSortingRuns` | the Run tab's **Queue the waiting runs; the Run goes on** switch |
| `KeptSortingQueue` | the Kilosort4 queues kept at Close (**Keep the queue for next time**), one element per project root: `root`, `saved` (when), `runs` (`Name`, `key`: the dataset's folder relative to the root, `prepared`: the run `launchSorting` starts). Offered back, then removed, once that root is scanned ([Run](Run-and-Flow-Tabs#run)) |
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
| `<Folder>/<Name>_manifest.json` | scan, probe assignment, exclusion change, manual artifact edit, sorting / behavior association, **Approve pairing** / **Mark unreviewed** (and an automatic approval), each sorting launch and completion |
| Open Ephys part folders (`openephys-part.json`) inside a session folder | a scan with **one dataset per recording** |
| `<outputFolder>/<Name>_events.mat` | Trials **Load** or **Prefetch ticked** (a cache of the digital lines) |
| `<outputFolder>/<Name>_behavior.mat` | the behavior step, or Trials **Write behavior .mat** |
| `<outputFolder>/<Name>.bin` (or `<Name>_ks4.bin`) + `.json`, `<outputFolder>/kilosort4/{settings.json, run_ks4.py, ks4_launch.cmd, ks4_run.log, ks4_status.json, ks4_exit.txt}` and the phy files (plus `<probe>_excluded.json` with excluded channels, `<probe>_spaced.json` with `shank_spacing`, and `previous_<yyyyMMdd_HHmmss>/` holding an earlier sort's curation) | Sorting (a dry run writes only `settings.json` and `run_ks4.py`, into `kilosort4/dryrun/`) |
| `<outputFolder>/<Name>_artifacts.json` | Artifacts (cache) |
| `<outputFolder>/<Name>_envelope_<what>.dat` (a `.partial` file while it is built) | Visualize, in the background, the first time it shows a signal: the min / max that wide views and the overview strip draw ([format](File-Formats#signal-envelope-name_envelope_whatdat)) |
| `<Name>_extract_<TYPE>.mat` (or `<Name>_extract.mat`), `<Name>_spikes.mat`, `<Name>_chronux.mat`, `<Name>_fieldtrip.mat`, `<Name>_epochs.mat`, `<Name>_kcsd.npz`, `<Name>.nwb` (+ `<Name>_nwbinspector.json`) | Signals, Spikes, Export |
| the analysis config's figure files (by default `<outputFolder>/analysis/<Name>_<Plot>.png` / `.svg`), its report (by default `<output root, else project root>/analysis/analysis_report.html`) and `<report folder>/analysis_runs/<runId>_<name>.json` | Analysis (a dry run writes nothing) |
| `cluster_notes.tsv`, `quality_metrics.json`, `quality_report.html` in the sorted-output folder | a Review **Notes** edit; loading a sort on the Review tab (the metrics' cache); Review **QC report** |
| probe `.json` in the probe folder | Import, Designer save, Notes edit |
| `<probe>.ks4.json` next to a probe map | **Optimize for probe**, when it generates the file |
| a diagram `.html` | Diagram **Save as HTML...**; **Open in Browser** writes one to a temporary file |
| `<parent>/synthetic_ephys/...` | File → Create synthetic test project (recordings, sessions, sorted output, probe, config, README) |
| `<Folder>/<Subject>/<Subject>_<start>/`: the recording, the session copy, `kilosort4/` (ground truth), `<Name>_manifest.json`, `<Name>_synthetic.json` and, with a synthetic probe, `<Name>_probe.json`; a design `.json` | Synthetic → Generate... (Preview writes nothing); Save design... |
| `<Destination>/<SUBJ>/<recording folder>/`: the copied files (for a stitched session, `<earliest ePsych file>_stitched.mat` instead of the ePsych files), `session_manifest.json`, `session_copy_robocopy.log` | Copy → Copy selected, in the background (Preview writes nothing); each scheduled run |
| `%LOCALAPPDATA%\ephys_analysis\copy_jobs\<batch>\`: the copy engine's job, progress and heartbeat files | while a copy batch is in flight; removed when it ends |
| `%LOCALAPPDATA%\ephys_analysis\copy_schedule\`: `schedule.json`, `task.xml`, `startup.m`; the Windows task `\ephys_analysis\Copy sessions (<user>)` | Copy → Save schedule (Remove deletes the task and the first two) |
| the same folder: `copy_schedule.log` (appended; the previous 5 MB in `copy_schedule.1.log`), `last_run.json`, `matlab.log` | each scheduled run |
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
