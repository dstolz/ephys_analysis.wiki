The **Run** tab validates the config, shows what a run would do, runs it and reports the results. The **Flow** tab draws what the config does to the data, from the raw recording to every file written.

## Run tab

![Run tab after a run](images/app-run-results.png)

### Steps and selection

The **Steps (same switches as on each tab)** panel lists the pipeline steps in the order they run. Each checkbox is the same switch as the **Enable** box on that step's tab.

| Step | Checkbox | What it does |
| --- | --- | --- |
| `probe` | **Probe check (always)** | assigns the default probe to datasets without one; checks channel counts |
| `behavior` | **Behavior: match Epsych2 sessions** | matches sessions, pairs trials, writes `<Name>_behavior.mat` ([Project tab](Project-Tab#behavior-epsych2-sessions), [Trials tab](Trials-Tab)) |
| `artifacts` | **Artifacts: automatic detection** | computes and caches artifact periods ([Artifacts tab](Artifacts-Tab)) |
| `sorting` | **Sorting: SpikeInterface + Kilosort4** | sorts ([Sorting tab](Sorting-Tab)) |
| `signals` | **Signals: LFP / MUA / SPIKE / AUX .mat** | derives continuous signals ([Signals tab](Signals-Tab)) |
| `spikes` | **Spikes: detected / sorted .mat** | detects spikes and collects units ([Spikes tab](Spikes-Tab)) |
| `export` | **Export: analysis-toolbox files** | writes toolbox files ([Export tab](Export-Tab)) |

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

- **Overall** and **Current** show progress, and the line under them names the step and dataset;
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
| behavior:pairing: `approved`, `needs review`, `count mismatch`, `no trial line`, `error` | trial pairing |

**Cancel.**

- The dataset being processed is marked `cancelled` and nothing is written for it: every `.mat` output is saved to a temporary file and renamed only when complete.
- The remaining datasets of that step are marked `cancelled`, and later steps do not run.
- Cancelling does not stop background Kilosort4 processes that were already launched.

**Background Kilosort4 runs** at the bottom summarizes sorting runs still in progress. They are watched as on the [Sorting tab](Sorting-Tab#watching-background-runs).

### Parallel execution

With **Parallel** on, the two steps that stream the recording chunk by chunk, artifact detection and spike detection, process chunks on a process pool: the open pool, or a new one. The other steps are unaffected:

- signals holds the whole recording in memory, and its filters are already multithreaded;
- sorting runs in Python;
- export is limited by file writes.

Results are **identical** with and without the pool, so the artifact cache is shared between modes.

- **Worker cap.** The number of chunks in flight is capped by **free memory**: each chunk needs about five (artifacts) or six (spikes) copies of itself in double precision, and a reserve is kept for MATLAB itself. On a 32 GB machine with 60 s, 64-channel files that is 4–5 workers, whatever the pool size.
- **Disk speed.** Every worker reads the disk. On an internal SSD the steps scale with the worker cap. On a slow external disk, parallel reads can be no faster than serial ones. Compare the **Seconds** column before relying on it.
- **Serial fallback.** When a pool cannot be used, the step runs serially and warns with the reason. That happens without the Parallel Computing Toolbox, with a thread pool open, when memory allows fewer than two workers, or with **Max workers** = 1.

## Flow tab

The **Flow** tab is a flow chart of what the working config does, redrawn when you open the tab and on every config edit while it is open.

![Flow tab](images/app-flow-tab.png)

Each step that reads the raw recording gets its own tree, from the recording at the top to the file it writes at the bottom:

| Tree | Stages drawn |
| --- | --- |
| **Artifacts** | chunked reading, the detection filter, the detector (method, window, threshold), channel coincidence, merging and padding, the automatic intervals and the manual periods, and where they go (Sorting, Spikes) |
| **Sorting** | the SpikeInterface recording, cropping, the probe map, band-pass, bad channels (manifest exclusions plus detection, removed or interpolated), common reference, silenced artifact periods, then Kilosort4's own stages: high-pass, CAR, artifact threshold, whitening, drift correction, template matching, clustering |
| **Signals** | reading and channel selection, then one branch each for LFP, MUA, SPIKE, AUX and the digital inputs, down to each output file |
| **Spikes** | chunks, channels, band-pass, threshold, alignment, minimum period, amplitude cap, waveforms, artifact rejection, the spikes file |
| **Downstream** | steps that read other steps' outputs: *Spikes: sorted units* and *Export* |

How to read it:

- Stages the config leaves off are dashed.
- Disabled steps are faded.
- Artifact periods feeding another step are orange.
- With a scanned project, the recording box names the active dataset with its rate and channel count, and the Sorting tree shows its probe and exclusions.

**Refresh** redraws the chart. **Save as HTML...** writes it as a standalone page to keep with a project. The summary line says how many of the four raw-data steps are enabled.

The full chart for the synthetic project's config:

![Full flow chart of the synthetic project config](images/flow-full.png)
