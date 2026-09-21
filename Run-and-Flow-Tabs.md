The **Run** tab validates the config, shows what a run would do, runs it and reports the results, step by step. The **Diagram** tab draws what the config does to the data, from the raw recording to every file written, and takes you to the setting behind each box. It used to be called the Flow tab, hence this page's name. In the tab strip, **Diagram** comes just before **Run**.

## Run tab

![Run tab after a run](images/app-run-results.png)

### Steps and selection

The **Steps (same switches as on each tab)** panel lists the pipeline steps in the order they run. Each checkbox is the same switch as the **Enable** box on that step's tab.

| Step | Checkbox | What it does |
| --- | --- | --- |
| `probe` | **Probe check (always)** | assigns the default probe to datasets without one; checks channel counts |
| `behavior` | **Behavior: match Epsych2 sessions** | matches sessions, pairs trials, writes `<Name>_behavior.mat` ([Project tab](Project-Tab#behavior-epsych2-sessions), [Trials tab](Trials-Tab)) |
| `artifacts` | **Artifacts: automatic detection** | computes and caches artifact periods ([Artifacts tab](Artifacts-Tab)) |
| `sorting` | **Sorting: SpikeInterface + Kilosort4** | sorts with the engine chosen on the [Sorting tab](Sorting-Tab) (SpikeInterface or native Kilosort4, whatever the label says) |
| `signals` | **Signals: LFP / MUA / SPIKE / AUX .mat** | derives continuous signals ([Signals tab](Signals-Tab)) |
| `spikes` | **Spikes: detected / sorted .mat** | detects spikes and collects units ([Spikes tab](Spikes-Tab)) |
| `export` | **Export: analysis-toolbox files** | writes the export files: toolbox formats and event epochs ([Export tab](Export-Tab)) |

| Control | Meaning | Config field |
| --- | --- | --- |
| **Parallel: chunks on the process pool** | the artifacts step, spike detection and the Artifacts tab's preview process their chunks on a process pool | `Parallel.Enabled` |
| **Max workers** | cap on chunks processed at once; blank = automatic | `Parallel.MaxWorkers` |
| selection text | `Selection: 2 of 4 dataset(s) ticked.`, or `Selection: all N dataset(s).` | `Project.Selection`, `Project.Datasets` |

### Validate, plan, run

| Button | Effect |
| --- | --- |
| **Validate config** | checks the config and fills **Issues (Validate)** with one row per problem: **Step**, **Field**, **Severity**, **Message**. Errors block a run; warnings don't. Only enabled steps are checked |
| **Plan (writes nothing)** | fills the results table with what each step would do for each ticked dataset (below) |
| **Run pipeline** | validates, plans, then runs every enabled step in order over the ticked datasets |
| **Dry run** | the same, but the sorting, signals, spikes and export steps only report what they would write. The probe, behavior and artifacts steps still run as usual: they still update manifests, write `<Name>_behavior.mat` and fill the artifact cache |
| **Cancel** | stops the run at the next progress point |
| **Show the run diagram** | draws the steps of the run beside the progress bars ([below](#the-run-diagram)). Remembered between sessions |
| **Monitor CPU, memory, disk and GPU** | shows the computer's load under the Steps panel ([below](#resource-use)). Remembered between sessions |

The **Run** menu has the same commands, and **Run pipeline** is Ctrl+R. Each step tab's **Run this step** runs just that step (even if it is switched off) and switches here.

### The plan

| Column | Meaning |
| --- | --- |
| **Step**, **Dataset**, **Key** | step (`export:chronux`, `export:fieldtrip` for the export formats) and dataset |
| **Output** | the file or folder the step writes |
| **Status**, **Note** | see below |

| Status | Meaning |
| --- | --- |
| `ready` | will run. The note may say more, e.g. `default probe will be assigned`, `manual periods only (auto-detection off)`, `cache present (reused when the settings match)` |
| `ok`, `associated` | nothing to do: the probe is assigned; a behavior session is already associated |
| `exists: skip`, `exists: overwrite` | the output file exists; the step's **Overwrite** decides |
| `exists: skip (SkipExisting)`, `exists: will re-sort` | sorted output exists; **Skip datasets already sorted** decides |
| `no recording files` | the folder has no readable recording |
| `no probe`, `probe file missing`, `probe-channel mismatch` | probe problems (a mismatch means the probe has more sites than the recording has channels) |
| `no sorting output` | the Spikes step needs sorted units this dataset does not have |
| `no extract file` | the Export step needs the Signals files, and Signals is not part of this run |
| `duplicate output` | two ticked datasets would write the same file (same folder name under one output root) |
| `error: unit identity` | units are requested but the dataset name does not match the name pattern |
| `error: unit label collision` | two recordings of one subject start in the same minute, so their unit labels would clash |
| `error: …` | a setting cannot apply to this dataset, e.g. `error: LFP_Fs above the recording rate` |

**Rows starting with `duplicate` or `error` block the run.** The status bar shows `Plan: N row(s), K blocking.`

![Run tab showing the plan](images/app-run-plan.png)

### Progress and results

During a run:

- **Overall** shows how far the step underway is through its datasets (`spikes 2/3`: dataset 2 of 3), and **Current** how far it is on the dataset in hand. The line under them names the step, the dataset and what is being done. Each step reports its start and its own progress: artifact detection that the Sorting or Spikes step needs reports as that step, and the export formats report as one `export` step;
- the **Log** gets one timestamped line per event;
- the results table fills with one row per step and dataset: **Step**, **Dataset**, **Status**, **Message**, **Output**, **Seconds**.

Some steps give several rows. Signals gives one per file. Export gives one per format. Behavior gives up to three: `behavior` (the match), `behavior:pairing` and `behavior:file`.

| Status | Meaning |
| --- | --- |
| `done` | written |
| `skipped` | the output exists and **Overwrite** is off, or the dataset has no recording files |
| `dry run` | would have written the file |
| `launched` | a background sorting run started |
| `error` | failed on this dataset; the message says why. The run goes on with the next dataset |
| `cancelled` | stopped by **Cancel** |
| probe: `ok`, `no probe`, `probe file missing`, `probe-channel mismatch` | the probe check |
| behavior: `associated`, `matched (prefix)`, `matched (time)`, `ambiguous`, `unmatched` | session matching |
| behavior:pairing: `approved`, `auto-approved`, `needs review`, `count mismatch`, `no trial line`, `error` | trial pairing (`auto-approved`: approved just now by [auto approval](Trials-Tab#auto-approval)) |

**Cancel.**

- The dataset being processed is marked `cancelled` and nothing is written for it: every `.mat` output is saved to a temporary file and renamed only when complete.
- The remaining datasets of that step are marked `cancelled`, and later steps do not run.
- Cancelling does not stop background Kilosort4 processes that were already launched.

**Background Kilosort4 runs** at the bottom summarizes sorting runs still in progress. They are watched as on the [Sorting tab](Sorting-Tab#watching-background-runs).

### The run diagram

**Show the run diagram** splits the right side of the tab in two: the progress bars, issues, results and log keep the left half, and a diagram of the run takes the right half.

- It draws every step in the order it runs (Probe check, Behavior, Artifacts, Sorting, Signals, Spikes, Export), in the Diagram tab's step colours, each with a line saying what it does under the working config.
- The step underway is tinted and framed, with a pulsing ring, `RUNNING`, its percentage, a moving bar, the dataset (*Dataset 2 of 5: name*) and what it is doing. The diagram scrolls to it as the run moves on.
- Every step has a percentage: how far it is through its datasets. A finished step shows `done` at 100 % with its result counts (done, dry run, skipped, to check, errors, cancelled), in red when any row is an error. Steps outside the run are dashed.
- A cancel leaves its step at the percentage it reached and the later steps `not run`.
- The headline says which step of how many is underway and for how long, or how the run ended.

Before the first run, the diagram previews the ticked steps and follows the checklist. Afterwards it keeps the last run until the next one starts, also while it is hidden.

### Resource use

**Monitor CPU, memory, disk and GPU** opens a **Resource use** panel under the Steps panel, with a bar and figures for each:

| Row | Shows |
| --- | --- |
| CPU | all cores, counted as Task Manager counts them |
| Memory | memory in use, of the total |
| Disk | the busiest physical disk's active time, with the read + write rate over all disks |
| GPU | the busiest GPU's use and memory; `n/a` without an NVIDIA driver |

Tooltips give the detail (for example every GPU). A bar turns orange at 90 %. Use it to see what limits a run: a disk at 100 % means more workers will not help ([Parallel execution](#parallel-execution)).

The sampling runs outside MATLAB, in a small Windows PowerShell process at idle priority that writes a sample every 2 s; together with its `nvidia-smi` it uses well under 1 % of one core. The app reads the samples only while the Run tab is shown, so a busy MATLAB never stops the sampling. Unticking the box or closing the app stops the sampler; if no sample comes for 15 s, the app starts a new one.

### Parallel execution

With **Parallel** on, the two steps that stream the recording chunk by chunk, artifact detection and spike detection, process chunks on a process pool: the open pool, or a new one. The other steps are unaffected:

- signals holds the whole recording in memory, and its filters are already multithreaded;
- sorting runs in Python;
- export is limited by file writes.

Results are **identical** with and without the pool, so the artifact cache is shared between modes.

- **Worker cap.** The number of chunks in flight is capped by **free memory**: each chunk needs about five (artifacts) or six (spikes) copies of itself in double precision, and a reserve is kept for MATLAB itself. On a 32 GB machine with 60 s, 64-channel files that is 4–5 workers, whatever the pool size.
- **Disk speed.** Every worker reads the disk. On an internal SSD the steps scale with the worker cap. On a slow external disk, parallel reads can be no faster than serial ones. Compare the **Seconds** column before relying on it.
- **Serial fallback.** When a pool cannot be used, the step runs serially and warns with the reason. That happens without the Parallel Computing Toolbox, with a thread pool open, when memory allows fewer than two workers, or with **Max workers** = 1.

<a name="flow-tab"></a>

## Diagram tab

The tab titled **Diagram** (formerly **Flow**; the app's **Help for this tab** still opens this section) is a diagram of what the working config does, redrawn when you open the tab and on every config edit while it is open.

![Diagram tab](images/app-diagram-tab.png)

Each step that reads the raw recording gets its own tree, from the recording at the top to the file it writes at the bottom:

| Tree | Stages drawn |
| --- | --- |
| **Artifacts** | chunked reading, the detection filter, the detector (method, window, threshold), channel coincidence, merging and padding, the automatic intervals and the manual periods, and where they go (Sorting, Spikes) |
| **Sorting** | with the SpikeInterface engine: the SpikeInterface recording, cropping, the probe map, band-pass, bad channels (manifest exclusions plus detection, removed or interpolated), common reference, silenced artifact periods. With the native engine: the `.bin` written with the artifact periods zeroed, and the probe map. Then Kilosort4's own stages: high-pass, CAR, artifact threshold, whitening, drift correction, template matching, clustering |
| **Signals** | reading and channel selection, then one branch each for LFP, MUA, SPIKE, AUX and the digital inputs, down to each output file |
| **Spikes** | chunks, channels, band-pass, threshold, alignment, minimum period, amplitude cap, waveforms, artifact rejection, the spikes file |
| **Downstream** | steps that read other steps' outputs: *Spikes: sorted units* and *Export* |

How to read it:

- Stages the config leaves off are dashed.
- Disabled steps are faded.
- Artifact periods feeding another step are orange.
- With a scanned project, the recording box names the active dataset with its rate and channel count, and the Sorting tree shows its probe and exclusions.

### Click a box to open its setting

Every box leads to the controls it draws. Click one and the app switches to the tab that holds them, scrolls them into view, focuses the first and marks them all in bold blue until you leave that tab.

- A box often stands for several controls: the *Threshold* box for the method, the threshold and the polarity; *Drift correction* for `nblocks`, `sig_interp`, `binning_depth`, `dmin` and `dminx`. All of them are marked, and the first decides the tab.
- A step's header opens its **Enable** box.
- Boxes lead to where a setting lives, not to where they are drawn: *Silence artifact periods* in the Sorting tree opens the Artifacts tab, *Read in chunks* the Run tab's parallel settings, and the recording box the project root.
- From the keyboard: Tab to a box, then Enter or Space.

### Buttons

| Button | Effect |
| --- | --- |
| **Refresh** | redraws the diagram |
| **Save as HTML...** | writes it as a standalone page to keep with a project. A saved page is not clickable: the boxes only lead somewhere inside the app |
| **Open in Browser** | writes it to a temporary file and opens it in your default web browser, for a bigger view or to print; like **Save as HTML...** without the dialog |

The summary line says how many of the four raw-data steps are enabled and, with a scanned project, which recording the diagram describes.

The full diagram for the synthetic project's config:

![Full diagram of the synthetic project config](images/flow-full.png)
