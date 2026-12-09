<!-- Generated from documentation/EphysPipelineApp.md ("## Diagram", "## Run") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

<!-- toc -->
**Contents**

- [Diagram](#diagram)
  - [Data-flow overview](#data-flow-overview)
- [Run](#run)
  - [Steps and selection](#steps-and-selection)
  - [Validate, plan, run](#validate-plan-run)
  - [The plan](#the-plan)
  - [Progress and results](#progress-and-results)
  - [Queued sorting runs](#queued-sorting-runs)
  - [Stopping a run](#stopping-a-run)
  - [Copying the outputs elsewhere](#copying-the-outputs-elsewhere)
  - [The run diagram](#the-run-diagram)
  - [Resource use](#resource-use)

<!-- /toc -->

# Diagram

A diagram of what the working config does, redrawn whenever the tab is
shown and on every config edit while it is open. **View** picks one of two
drawings, and the choice is kept as a preference:

- **Every parameter**: every step's stages with their parameters, described
  next.
- **Data-flow overview** (the default): only the steps and the data passing
  between them (see [Data-flow overview](#data-flow-overview)).

**Direction** draws either view **Top to bottom** (the default) or **Left to
right**, which suits a wide screen. It is kept as a preference, and **Save as
HTML...** and **Open in Browser** write the direction shown. In a script:
`PipelineDiagram.overview(cfg, [], Direction="horizontal")`, and the same
option on `PipelineDiagram.detail`.

**Hide unused** (also kept as a preference) leaves out what the working config does
not use, in either view: disabled steps (the Artifacts step stays while its manual
periods are read), stages and files switched off, arrows not read, and inputs
nothing then reads. The overview closes the empty rows up and routes the arrows
afresh; the summary line counts what is hidden. In a script:
`PipelineDiagram.overview(cfg, [], HideUnused=true)`.

**Refresh** draws it again. The summary line beside the buttons counts the
steps enabled and, with an active dataset, names the recording drawn
(`| recording: <name>`). **Save as HTML...** and **Open in Browser** write
the drawing out ([below](#data-flow-overview)).

Both are drawn by `PipelineDiagram`, which needs no app, so a script can
write a config's diagram too:
`writelines(PipelineDiagram.overview(cfg, []), "overview.html")`
(`PipelineDiagram.detail(cfg, ds, Layout="steps")` for the other). These draw
what a config would do; to draw what was done to one dataset, see the manifest
viewer's [Flow chart](https://github.com/dstolz/ephys_analysis/blob/main/documentation/ManifestViewerApp.md#flow-chart).

Either drawing sits in a frame you can zoom and pan. The buttons at its top
right zoom out (**−**), back to actual size (the percentage shown), in
(**+**) and **Fit** the whole diagram in the frame. The mouse wheel zooms
about the pointer, and dragging the diagram pans it (a drag never opens a
box; a click still does). The overview opens fitted to the frame and
follows it as the window resizes; Every parameter opens at 100% from the
top, or from the recording at the left edge when it runs left to right. Once zoomed or panned, a view
keeps its place until you close the app, even as the diagram is redrawn (on a
config edit, or on leaving and coming back to the tab); each view, each layout
of Every parameter and each direction keeps its own.

![The Diagram tab, Every parameter view](images/app-diagram-tab.png)

**Every parameter** is one tree: the raw
recording at the top, then the channels left out, then the common reference,
drawn once, and under it the steps that read the recording, each drawn
top-down from its own colored step box to the files it writes:

- **Leave out channels**: the channels no step reads, drawn once above the
  reference since none of them takes part in it. With **Leave out bad
  channels** ticked (`Artifacts.ExcludeBadChannels`), the active dataset's
  bad channels and where they came from (*bad: 3 (set by hand), out of every
  step*; *worked out at the first read* while the list was never set); with
  it off, the bad channels that are still read. Then the Probe tab's
  exclusions, which the reference, artifact detection and sorting leave out.
  Dashed *every channel is read* when there are none. The box opens the
  Artifacts tab's bad-channel controls.
- **ICA denoising** (the `ICA` section, set on the Artifacts tab), drawn once
  between the channels left out and the common reference, only while ICA is
  enabled: the method and the number of components, the fit's high-pass,
  segments and sample size, whether the components are picked by hand or
  automatically (and by which rules), that they are taken out of each read as
  stored, before the references, and the Signals it does not reach (*not
  Signals' LFP*). For the active dataset it says what it removed (*removed:
  1,4 (set by hand)*, *removed: none*), that its choice was voided (*choice
  voided by a new fit: a run stops until components are picked*) or that it is
  *not reviewed* (*a run stops until components are picked*, or *suggested at the
  first read*). The
  box opens the ICA tab's controls. The Signals branches say *ICA denoised*
  or *no ICA (not ticked)* in their first box (a signal denoised without a
  common reference reads *no common reference*), the sorting `.bin` is *the
  recording, ICA denoised first*, and Spikes adds *ICA denoised, then the
  reference*.
- **Common reference** (`Reference.Mode`, set on the Artifacts tab): the one box for the
  whole pipeline, since every step subtracts it once from its own read of the
  recording. It lists what leaves it out: the Signals not ticked for it (*not Signals' LFP*
  by default), the common-mode artifact detector, which looks for the very
  mean it subtracts, the channels left out above, and the active dataset's own
  **Left out** list, with the number of channels it is taken over (*over 61
  of 64 channels*). Dashed *none (as recorded)* when it is off.
- **Artifacts**: chunked reading, the detection
  filter, the detector (method, window, threshold), channel coincidence,
  merge / pad, the automatic intervals, and the artifact periods
  (automatic and manual) that Sorting, Signals and Spikes read. Its boxes
  below the periods are Sorting, Signals and then Spikes when they hang
  there, else *Reject in Spikes* (or a dashed *Spikes: ignores the periods*).
- **Sorting**, **Signals** and **Spikes** hang from those artifact periods
  when they erase them from the recording before reading it: Sorting always
  (the `.bin`), Signals while `Signals.BlankArtifacts` is on (the amplifier
  data LFP / MUA / SPIKE are derived from), Spikes while
  `Spikes.ArtifactMode` is `"erase"` (the trace it detects on). Otherwise
  they hang from the common reference. Sorting: the blanked artifact
  periods (noise-filled or zeroed), the `.bin` write, the probe map
  (`chanMap` indexes `.bin` rows; manifest exclusions), then Kilosort4
  (`run_kilosort`): crop, its own high-pass, CAR (dashed *off (do_CAR =
  false)* while the `.bin` carries the common reference, so the recording is
  referenced once), artifact threshold,
  whitening, drift correction, template matching and clustering, ending in
  the phy-ready sorted units in `kilosort4/`.
- **Signals**: channel selection,
  then an *Erase artifact periods* box
  (orange: *manual + automatic* or *manual periods only*, *a line across each,
  before any filter*, *recorded in every file*; dashed *off (as recorded)*
  when `Signals.BlankArtifacts` is off) over the LFP (resample, band filter,
  notch), MUA (bandpass, rectify, resample, integrate) and SPIKE (resample,
  bandpass) branches, each of whose first box says whether it takes the
  common reference (*common CMR referenced*) or not (*as recorded (no common reference)*); the AUX and digital-event branches hang from the read
  beside the channel selection, since neither is referenced or
  channel-selected. The amplifier branches end with bad-channel
  interpolation, the channel remap and the output file. Export and Analysis
  hang from the first signal file (from the digital events when no amplifier
  signal is computed). Export shows its inputs, then the NWB branch.
  Analysis shows what it reads, the analysis
  config's figures and alignment, and its figure files and report.
- **Spikes**: chunking, channels, the erased artifact periods (with
  `ArtifactMode` `"erase"`: *NaN: out of the thresholds, a line across each
  for the filter*), bandpass, threshold, alignment, minimum period, amplitude
  cap, waveforms, artifact rejection (with `"reject"`; dashed *ignored* with
  `"none"`) and the spikes file.

Stages the config leaves off are dashed, a disabled step's branch is faded (a step hanging from it keeps its
own state, and so do the artifact periods: the manual ones apply with
detection off), and artifact periods feeding another step are marked orange.

**Layout** (this view only; it is off in the overview) switches to **Tree per step**: a tree of its own for Artifacts and
Spikes (Spikes only while it does not erase the periods, and Signals too
while `Signals.BlankArtifacts` is off), each from the recording box and its
common reference, then the steps hung from another step's output (Sorting,
Signals and Spikes from the artifact periods, Export and Analysis) under
**Downstream**, each under a box for what it reads (*Artifact periods, from
Artifacts*). The choice is kept as a preference. In either layout the tab's
summary line (`N of 4 raw-data step(s) enabled`) counts Artifacts, Sorting,
Signals and Spikes, wherever they hang.

With an active dataset the recording node shows its name, rate and channel
count, and the Sorting branch shows its probe and the channels dropped from
its `chanMap` (the Probe tab's exclusions and the bad channels left out).

**Click a box to open the setting it draws**: the app switches to the tab that
holds it, scrolls it into view, focuses it and colors it blue and bold until
you leave the tab. A box usually stands for several controls (the *Threshold*
box for the method, the threshold and the polarity; *Drift correction* for
`nblocks`, `sig_interp`, `binning_depth`, `dmin` and `dminx`) — all of them are
marked, and the first one decides the tab. A step box opens its **Enable**
box. Boxes lead where the setting lives rather than where they are drawn, so
*Blank artifact periods* in the Sorting tree opens the Artifacts tab,
*Erase artifact periods* in the Signals tree the Signals tab, *Read in
chunks* opens the Run tab's parallel settings, and the recording box opens the
project root. Keyboard: tab to a box and press Enter or Space.

## Data-flow overview

![The Diagram tab, Data-flow overview](images/app-diagram-overview.png)

Every pipeline step as one box in its color, with the files it writes hung
under it. The three inputs are above them: the raw recording, the Epsych2
sessions (their search folders and how they are matched, or, with
`Behavior.Search` off, the active dataset's associated session) and the probe map
(the active dataset's own, else the default). The recording box also stands
for the dataset's manifest (probe, channel exclusions, manual artifact
periods), names the common reference (and, with ICA enabled, *ICA denoising:
<method>* above it) and, with **Leave out bad channels** ticked, lists the bad
channels every step leaves out. The Signals box adds *ICA: LFP + MUA* for the
signals that take it. An arrow runs from each input or
written file to every step that reads it, in the color of whatever wrote
it:

| Step | Reads | Writes |
| --- | --- | --- |
| Probe check (always runs) | the recording's channel count, the probe map | nothing, a probe rule's probe (`Probe.AutoAssign`) or the default probe (`Probe.WriteDefaultToManifest`) into the manifest |
| Behavior | the Epsych2 sessions; the recording's trial line (`PairTrials`) | the trial pairing (in the manifest; reviewed on the Trials tab), `<Name>_behavior.mat` (`WriteFile`) |
| Artifacts | the recording, and the manual periods in its manifest | the artifact periods: automatic (cached in `<Name>_artifacts.json`) + manual |
| Sorting | the recording, the artifact periods (always blanked), the probe map | `kilosort4/`, the sorted units |
| Signals | the recording; the artifact periods (`BlankArtifacts`) | the signal files, `<Name>_extract_<TYPE>.mat` |
| Spikes | the recording and the artifact periods (threshold detection; the periods rejected or erased first, unless `ArtifactMode` is none) | `<Name>_spikes.mat` |
| Export | the signal files; the sorted units (`IncludeUnits`); the behavior file (the NWB file's trials, when the NWB file includes trials and Behavior writes its file) | `<Name>.nwb` |
| Analysis | the signal files; the behavior file; the sorted units and the spikes file (dashed when no enabled figure of the analysis config reads them) | the figure files (`Figures`), the report (`Report`) |
| Copy outputs (not a step: the Run tab's **Copy outputs to**) | every file a step writes: the behavior file, the artifact cache, the sort folder, the signal and spikes files, the exports, the figure files (each dashed while the config does not write it) | the copies, in `<folder>\<subject>\<session>` (a new `<session>_v2` when it is there, or as **If it is there** says) |

A read the config leaves off is drawn dashed and gray, and a file the config
does not write is a dashed box. A disabled step and the arrows into it are
faded. The arrows out of its files keep their color, since a file written
by an earlier run still feeds the steps after it. The artifact periods never
fade, because the manual ones apply with detection off. Copy outputs sits
alone in the last row, each arrow into it down a lane of its own; it is
faded, with its arrows, while copying is off. The summary line counts the
eight steps (`N of 8 steps enabled`), not Copy outputs.

The arrows run at right angles through the gaps between the boxes, never
through one. The arrows from one source share their first stretch, like the
branches of a tree, and two different sources never share a line (a few
arrows cross). Hover over a box (or tab to it) to light up its arrows and
the boxes at their other ends. In a browser (**Open in Browser**), hovering
over an arrow shows what it carries, or why it is off. As in the other view,
a click on a box opens the setting behind it. Use **Every parameter** for
the parameters themselves.

**Save as HTML...** writes the chart shown, in the view picked, as a
standalone page. Saved pages are not clickable: the boxes only come alive
when the app's HTML component calls the page's `setup()`. The overview's
hover highlighting, and the zoom and pan, work in a saved page too; a
printed page shows the whole diagram at 100%.

**Open in Browser** writes the chart to a temp file and opens it in your
default web browser, same as **Save as HTML...** but without the save dialog.

The synthetic project's config, every parameter, as **Save as HTML...** writes it:

![Every parameter of the synthetic project's config](images/flow-full.png)

# Run

The Run tab validates the config, shows what a run would do, runs it and
reports the results, step by step.

![The Run tab after a run](images/app-run-results.png)

## Steps and selection

The **Steps (same switches as on each tab)** panel lists the steps in the
order they run. Each box is the same switch as the **Enable** box on the
step's own tab.

| Step | Box | Does |
| --- | --- | --- |
| `probe` | *Probe check (always)* (a label: it always runs) | checks each dataset's probe against its channel count; with **Assign automatically**, first gives a dataset without one its probe rule's ([Probe](Probe-Tab#probe)) |
| `behavior` | *Behavior: match Epsych2 sessions* | matches the Epsych2 sessions, pairs the trials, writes `<Name>_behavior.mat` ([Behavior (Epsych2) sessions](Project-Tab#behavior-epsych2-sessions), [Trials](Trials-Tab#trials)) |
| `artifacts` | *Artifacts: automatic detection* | detects the artifact periods and caches them ([Artifacts](Artifacts-Tab#in-a-run)) |
| `sorting` | *Sorting: Kilosort4* | writes the `.bin` and runs Kilosort4 ([Sorting](Sorting-Tab#sorting)) |
| `signals` | *Signals: LFP / MUA / SPIKE / AUX .mat* | the derived signals ([Signals](Signals-Tab#signals)) |
| `spikes` | *Spikes: detected spikes .mat* | threshold spike detection ([Spikes](Spikes-Tab#spikes)) |
| `export` | *Export: NWB files* | the NWB file ([Export](Export-Tab#export)) |

The line under the panel's switches gives the selection:
`Selection: 2 of 4 dataset(s) ticked.` (the rows ticked on the Project tab)
or `Selection: all 4 dataset(s).` (none ticked).

- **<sorter> runs at once** (under the Sorting box, named for the sorter the Sorting tab picks; default 1):
  `Sorting.MaxConcurrent`. With background execution, a run sorts this many
  datasets at a time and starts the next as one finishes. It writes each
  dataset's run files first (the `.bin` included), so the next
  one is ready to go. With the Artifacts step in the Run, a dataset whose
  artifacts are found while every slot is taken waits as `queued`, and the
  next datasets' artifacts are found meanwhile; it starts when a slot frees.
  The run stays busy until the last dataset has started;
  **Cancel** stops the wait (runs already started carry on). The current-step
  line says how many are running, finished and still to start. Runs from an
  earlier Run that are still going count too. With two or more at once and
  no more than one GPU listed under it, every run goes on the same GPU, where
  several can run out of memory on a small card; **Validate config** (and the
  Run's own check) warns. Grayed out when Execution
  (Sorting tab) is blocking, which always goes one at a time. See
  [Background Kilosort4 runs](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#background-kilosort4-runs).
- **GPUs** (under it, blank by default): `Sorting.Devices`, torch devices
  separated by commas, such as `cuda:0, cuda:1`. Each background run gets the
  GPU the fewest running runs use, so on a two-GPU machine with two runs at
  once each run has its own. Blocking runs use the first. Blank leaves the
  choice to Kilosort4, which takes the first GPU. SpikeInterface sorters do
  not take a device.
- **Queue the waiting runs; the Run goes on** (a preference, off by
  default): see [Queued sorting runs](#queued-sorting-runs). Grayed out
  when Execution is blocking.
- **Parallel: chunks on the process pool** and **Max workers** (blank =
  automatic): `Parallel.Enabled` / `MaxWorkers`, used by the artifacts step,
  the Artifacts tab's **Detect / Preview** and spike detection, and, with
  background sorting next to the artifacts step, to write each sorting
  `.bin` on a worker while the next dataset's artifacts are found. The results
  are the same with and without the pool, and the number of chunks in flight
  is capped by free memory. Without the Parallel Computing Toolbox, or when
  memory allows fewer than two workers, the steps run serially and warn; see
  [Parallel execution](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#parallel-execution).
- **Copy outputs to** (off by default) and its folder: the config's
  `Transfer` section. A Run copies, or moves, each dataset's outputs to
  `<folder>\<subject>\<session>` in the background; see
  [Copying the outputs elsewhere](#copying-the-outputs-elsewhere).
- **Copy files for the analysis app** (off by default): the config's
  `AnalysisCopy` section. Once a Run has made the files, the ones the
  analysis app reads are copied; see
  [Copying files for the analysis app](App-Overview#copying-files-for-the-analysis-app).

## Validate, plan, run

| Button | Does |
| --- | --- |
| **Validate config** | checks the config (`cfg.validate()`) and fills **Issues (Validate)**, one row per problem: **Step**, **Field**, **Severity**, **Message**. Errors stop a run; warnings do not. The project, source, parallel, probe and reference settings are always checked, a step's own only while it is enabled |
| **Show plan** | fills the results table with `pipe.plan()`: what each step would do for each selected dataset ([The plan](#the-plan)). Nothing is run and nothing is written |
| **Run pipeline** | validates, plans, asks "Run *steps* on *n* datasets?" (**Run**, **Show plan**, **Cancel**; its *Don't ask again* box is the preference `ConfirmRun`, and **Run → Ask before running** turns the question back on; `confirmRun`), then runs every enabled step in order over the selected datasets (`EphysPipeline.run`) |
| **Rehearse (no files)** | not a plan: the steps do run, with `DryRun`, and write nothing; each reports what it would do in `dry run` rows. Sorting still writes its `settings.json` and `run_ks4.py` (into `kilosort4\dryrun`) and does not sort. No question is asked first |
| **Cancel** | stops the run after the current dataset: the pipeline looks for the request at each progress report ([Progress and results](#progress-and-results)). The status line says "Canceling after the current dataset..." |

A red banner at the top of the Steps panel says "Sorting is in dry-run mode"
while the Sorting tab's **Dry run** box (`Sorting.DryRun`) is ticked: that box
stays ticked from run to run, and a run with it ticked only writes the
sorting run files. Closing the app during a run asks "A run is in progress
(*step i/n*). Closing cancels it after the current dataset." (**Keep
running** or **Cancel run and close**).

A run that ends with datasets that failed shows "*k* of *n* datasets failed:"
with each one's step and message, and **Show results** / **Show log** buttons
(the Run tab's results table and its **Log**; `alertFailedDatasets`). A
failure of an action (not a dataset) reads "Could not *action* on *dataset*.",
the message, "Try: ..." and "Details: Run tab > Log" (`reportFailure`,
`AppDialog.failure`, see the [source map](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipelineApp.md#source-map)); an action that needs a scanned
project says the one message "No project is loaded. On the Project tab choose
the folder that holds your recordings (the project root) and press Scan." with
a **Go to Project tab** button (`alertNoProject`).

**Double-click** a row of **Issues (Validate)** to go to the setting it is
about: its tab is shown and the control scrolled into view, marked and
focused (`issueTarget`, `openSetting`; an issue with no control of its own
shows its tab).

The tab also always shows a diagram of the run beside the progress bars
([The run diagram](#the-run-diagram)) and the computer's load under the Steps
panel ([Resource use](#resource-use)).

The **Run** menu and the toolbar have the same commands, and **Run
pipeline** is Ctrl+R. Each step tab's **Run this step** runs just that step
over the selected datasets, even when it is switched off, here on the Run
tab.

A config with validation errors, or a plan with blocking rows (`checkRun`:
duplicate outputs, `error: ...`), stops the Run before it starts, with an
alert. **Scan** and **Refresh metadata** are off while it runs.

## The plan

**Show plan** puts one row per step and dataset in the results table (one per
file for Signals; Export's is `export:nwb`): **Step**,
**Dataset**, **Subject** and **Date** (the dataset's subject ID and the day it
was recorded, added by the app), **Key**, **Output** (the file or folder the step writes),
**Status** and **Note**. The status bar sums it up:
`Plan: N row(s), K blocking.`

| Status | Meaning |
| --- | --- |
| `ready` | will run; the note may say more, such as `cache present (reused when the settings match)` |
| `ok`, `associated` | nothing to do: the probe fits; the Epsych2 session is already associated |
| `exists: skip`, `exists: overwrite` | the output exists; the step's **Overwrite** decides |
| `exists: skip (SkipExisting)`, `exists: will re-sort` | sorted output exists; **Skip datasets already sorted** decides |
| `skip: Kilosort4 queued`, `skip: Kilosort4 running` | a Kilosort4 run of the dataset waits in the queue or is going |
| `no recording files` | the folder holds no readable recording |
| `no probe`, `probe file missing`, `probe-channel mismatch` | the probe check (a mismatch: the probe has more sites than the recording has channels; channels switched off during recording are not one: their sites are left out, and the Note says so) |
| `behavior file missing`, `no session` | the associated session file is not there; none is associated and **Search** is off |
| `no extract file` | Export needs the Signals files, which are not there, and Signals is not part of this run |
| `duplicate output` | another dataset of the project writes the same file |
| `exists: new version` (transfer) | with **Copy outputs to** on, the dataset's folder at the destination already holds a copy: this Run's go to the version folder **Output** names (`<session>_v2`, ...). `exists: overwrite` and `exists: skip` say what happens to the files already there; `ready`: the folder is not there yet |
| `error: ICA` | ICA denoising is on and the dataset's recording must not be read yet: with *By hand*, its components were never reviewed, or a refit voided them; they were chosen on another model; with *Automatically*, a choice made by hand was voided by a refit and no suggestion replaces it; or its recording cannot be read from any sample, which the fit needs. The Note says which. Open **ICA components...** on the Artifacts tab, or turn ICA off |
| `error: ...` | the dataset cannot run: a setting that cannot apply to it (`error: LFP_Fs above the recording rate`), an output folder shared with another dataset, its sorted-output folder missing, a name that gives no unit identity, unit labels that would clash with another recording's, a copy destination that is the dataset's own folder |

Rows whose status starts with `duplicate` or `error` block the run. The full
list is in [Plan](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#plan).

![The Run tab after Validate and Plan, with the run diagram and the resource monitor](images/app-run-plan.png)

## Progress and results

During a run:

- **Overall** shows how far the step underway is through its datasets
  (`spikes 2/3`: dataset 2 of 3), and **Current** how far it is on the
  dataset in hand. The line under them names the step, the dataset and what
  is being done, and on its right the time: the step's time left, from how
  far it is through its datasets, and the run's elapsed time (*about 3 min
  left in this step, then 2 more steps · 12 min elapsed*). Once the run's
  last step is under way its time left is the run's (*about 3 min left in
  the run*); before that the line says how many steps follow, since nothing
  tells how long they will take. No time left is shown until 1% of the step
  is done and 5 s have passed. The artifact detection a Sorting, Signals or
  Spikes step needs reports as that step, and the NWB export as the
  `export` step.
- The **Log** gets one timestamped line per event.
- The results table fills as the Run goes, one row per step and dataset:
  **Step**, **Dataset**, **Subject**, **Date**, **Status**, **Message**, **Output**,
  **Seconds**. A
  row shows at the pipeline's next progress event after it is recorded (the
  table is only touched when a row was added), and a row the Kilosort4
  monitor restates during the Run shows at once. Signals gives a row per
  file, Export one (`export:nwb`), and Behavior up to three: `behavior` (the
  match), `behavior:pairing` and `behavior:file`. The last Run's results stay
  in the table: the monitor goes on restating its background runs there.

| Status | Meaning |
| --- | --- |
| `done` | written |
| `skipped` | nothing to do: the output exists and **Overwrite** is off, the dataset has no recording files, or (sorting) it has no probe, a Kilosort4 run of it is queued or going, or it is already sorted with **Skip datasets already sorted** |
| `dry run` | what a dry run would have written |
| `launched` | a background Kilosort4 run started. The monitor turns the row into `done` or `error` when the run ends, adding the time it ran to **Seconds** |
| `queued` | a background sorting run handed to the monitor ([below](#queued-sorting-runs)); it turns `launched`, then `done` or `error` |
| `error` | failed on this dataset; the message says why. The run goes on with the next dataset |
| `canceled` | stopped by **Cancel**; for sorting also a run stopped with **Stop runs...** or dropped from the queue by **Stop queue** |

The probe and behavior rows carry their own statuses: `ok`, `no probe`,
`probe file missing`, `probe-channel mismatch` (probe); `associated`,
`matched (prefix)`, `matched (time)`, `ambiguous`, `unmatched` (behavior);
`approved`, `auto-approved`, `needs review`, `count mismatch`, `no trial line`
(behavior:pairing; `auto-approved`: approved just now by
[auto approval](Trials-Tab#auto-approval)).

**Cancel** takes effect at the next progress boundary. The dataset in hand
is marked `canceled`, and nothing is written for it: every output is
written to a temporary file and renamed only when complete. The rest of that
step's datasets are marked `canceled` (`not run`), and the later steps do not
run. Canceling does not stop the background sorting runs already
launched; while the sorting step waits for a free slot, it stops the wait.

**Background sorting runs** launched by a Run are handed to the same
monitor as the Sorting tab's
([Watching background runs](Sorting-Tab#watching-background-runs)) as each one starts.
The label under the log counts them, as in
`Background Kilosort4: 1 of 3 finished (1 running, 1 waiting to start).`,
where waiting to start means queued, or still in the Run's sorting step.
The label names the runs' sorter (`Background sorting: ...` when they are
by different sorters; the Sorting tab's sorter while none is followed).

## Queued sorting runs

With **Queue the waiting runs; the Run goes on** ticked, the sorting step
does not wait for a free slot. It writes each dataset's run files and hands
the run to the background monitor; its result row says `queued`. The Run
goes straight on to its next step and ends without waiting, which leaves the
app free. The monitor starts each queued run, in order, as a slot frees
(with the working config's runs at once and GPUs, so raising **<sorter>
runs at once** drains the queue faster), and the row turns `launched`.
While a Run that waits for its own slots is under way, the queue waits until
it ends. **Stop queue** (beside the background-runs label under the log) drops the
queued runs that have not started (their rows turn `canceled`; their run
files stay); the runs already going carry on. Clean up refuses to delete
files while runs are queued.

**Closing with background runs.** With runs queued, closing the app asks:
**Keep the queue for next time**, **Drop the queue** (running the Sorting
step again writes and starts them) or **Cancel**. A kept queue is stored
per project root (the `KeptSortingQueue` preference: each run's dataset key
and the prepared run `launchSorting` starts). Once that root is next
scanned, the app lists the kept runs: those that can go back in the queue,
and those that cannot, with why (the dataset is no longer in the project, a
run file such as the `.bin` is gone, or its sorter is already queued or
going in its folder). **Queue them again** puts the first back in the queue,
where the monitor starts them as slots free; **Drop them** does not. When
none can go back, an alert says why instead. Either way the kept queue of
that root is then forgotten; the log names each run. Runs that are going
when the app closes carry on as processes, and the next launch follows them
again (the `KeptSortingRuns` preference): their log streams on, they take
slots, and one that ended meanwhile is logged as done or failed. A run that
has not ended but has no process left (the computer restarted under it,
`EphysDataset.sortRunProcesses`) is not followed; the log says so, and
sorting its dataset again finishes it.

## Stopping a run

**Stop runs...** (beside **Stop queue**, on while background runs are
going) stops runs that are going. With one run it asks for a confirmation;
with several it lists them (dataset, GPU, minutes running), all selected,
to pick from. Each chosen run's `ks4_status.json` (`si_status.json` for a
SpikeInterface sorter) is set to `canceled`
(`stopped by the user`) and then its processes are ended
(`EphysDataset.stopSortRun`: Python, conda and the launcher, found by the run
folder in their command line); the log says `[stopped]` and its row turns
`canceled` ("stopped before it finished"). What the sorter wrote so far
stays in the run folder. The freed slot goes to the next queued run, so
press **Stop queue** too to stop everything. Blocking runs cannot be
stopped: MATLAB waits for them.

## Copying the outputs elsewhere

**Copy outputs to** (under the steps) copies each dataset's outputs to
another folder while the pipeline runs, such as a share where the analysis
happens. The copies are laid out as the raw data is:
`<folder>\<subject>\<session>`, the dataset's recording folder below the
project root (its key), with each file's path below the dataset's output
folder kept (`kilosort4\params.py`). It is the config's `Transfer` section,
saved with it; see
[Copying the outputs elsewhere](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#copying-the-outputs-elsewhere).

| Control | Setting | Choices |
| --- | --- | --- |
| **Copy outputs to:** box and folder (**...** browses) | `Enabled`, `Destination` | a full path; it is created when needed |
| first list | `Method` | **copy** (the outputs stay here too), **move** (once copied and checked, the outputs are removed here when the Run is over) |
| second list | `When` | **after each step**: each output as soon as its step has written it, while the next steps run; **after the run**: all of them once the Run is over |
| **If it is there:** | `IfExists` | **new version**: when the dataset's folder at the destination already holds anything, this Run's copies go to a new `<session>_v2` (`_v3`, ...), so the earlier copy stays whole; **overwrite**: the files already there are replaced; **skip**: they are left as they are and only the missing ones are copied |
| **Check each copy by SHA-256** | `Verify` | check each copy by its checksum (both files are read once more); off: by size and modified time |

What is copied: the files and folders each step recorded for a dataset (its
result rows' **Output**): the behavior file, the artifact cache, the sort
folder (without its hidden `.phy` cache; never the `.bin`), the derived
signals, the spikes file, the exports and the analysis figures, also when a
step kept an output that was already there (**Overwrite** off). The
dataset's manifest goes with them and is never removed. A background sort
is copied once it has finished (one that fails is not). The analysis report
over every dataset and the run record stay where they are.

The copying runs outside MATLAB, in the copy engine the Copy tab uses
(robocopy), so the Run never waits for it: it ends when its steps are done,
and the copies go on while the app is used. Each dataset has a `transfer`
row in the results, whose **Output** is its folder at the destination and
whose status follows the copies: `waiting` (for a background sort),
`queued`, `copying`, `copied` (a move, removed here once the Run is over),
`done`, `error`, `canceled`. The last row of the tab shows them all: a bar,
how much is copied, the rate and the time left, and the batch in flight, as
in `Copying outputs: 45%, 1.2 GB of 2.6 GB, 3 of 8 batch(es), 40.1 MB/s,
about 1 min left   SUBJ-1/SUBJ-1_260916_110907: signals (2 of 3 file(s))`.
The Run tab's button turns blue while they go.

**Stop copying...** (beside it) stops them after a confirmation: the files
being copied stop where they are, what is copied stays at the destination,
the rest is not copied and a move removes nothing more. While a move is
still going, a new Run is refused: the move would remove what the new Run
reads. Closing the app while copies go asks first: the files being copied
finish on their own, but nothing checks them or copies the rest. Running
again with **Copy outputs to** on copies what is missing.

With **move**, the outputs are removed here only once the Run is over and
only if they have not changed since they were copied. A sort folder moved
this way becomes the dataset's sorting folder (saved in its manifest), so
the Review tab, Export and the analysis read its units at the destination.

## The run diagram

The right side of the tab is split in two, 3:1: the progress bars, issues,
results and log keep the left three quarters and a diagram of the run takes
the right quarter. It draws every
step in execution order (Probe check, Behavior, Artifacts, Sorting, Signals,
Spikes, Export), in the Diagram tab's step colors, each with a line saying
what it does under the working config (with ICA on, the Signals line adds the
signals it denoises: *LFP + MUA ICA denoised*).

- The step underway is tinted, framed in its color with a pulsing ring, and
  shows `RUNNING`, its percentage, a moving bar, the dataset (*Dataset 2 of
  5: name*) and what it is doing; the diagram scrolls to it as the run moves
  on.
- Every step of the run has a percentage: how far it is through its
  datasets, (dataset − 1 + progress within the dataset) / datasets. Finished
  steps show `done` at 100 % with their result counts (done, in the
  background, dry run, skipped, to check, errors, canceled; a background
  Kilosort4 run moves from "in the background" to done or errors when the
  monitor sees it end), red when any row is an error.
- A cancel leaves its step at the percentage it reached and the later steps
  `not run`. Steps outside the run are dashed.
- With background sorting, Artifacts and Sorting run together, dataset by
  dataset: both are underway at once (the Sorting box says *each starts once
  its dataset's artifacts are found*), Artifacts is done once the last
  dataset's sort is being prepared, and the time left counts the two as one.
- The headline says which step of how many is underway (*Steps 3 and 4 of 5:
  Artifacts and Sorting* while the two run together) and for how long, or
  how the run ended.

Before the first run the diagram previews the ticked steps and follows the
checklist; afterwards it keeps the last run until the next one starts.

## Resource use

The **Resource use** panel under the Steps panel has a bar and figures for
each of:

| Row | Shows |
| --- | --- |
| CPU | all cores, as Task Manager counts them |
| Memory | memory in use, of the total |
| Disk | the busiest physical disk's active time, with the read + write rate over all disks |
| GPU | the busiest GPU's use and memory; `n/a` without an NVIDIA driver |

Tooltips give the detail (every GPU, say). A bar turns orange at 90 %. It
shows what limits a run: with a disk at 100 %, more workers will not help.
The sampling is done outside MATLAB by
[`resource_monitor.ps1`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/resource_monitor.ps1), a Windows
PowerShell script launched at idle priority that opens the performance
counters once, keeps one `nvidia-smi` running in loop mode for the GPU, and
every 2 s overwrites one small JSON file in its own temporary folder;
together they use well under 1 % of one core. The app only reads that file
on a 2 s timer, and not at all while another tab is showing, so a busy
MATLAB never stops the sampling itself. The sampler starts the first time the
Run tab is shown (also by **Validate config**, **Show plan** and **Run pipeline**)
and runs until the app closes, which stops it (it also stops by itself when
MATLAB exits) and it deletes its folder; if no sample comes for 15 s, the app
starts a new one.
