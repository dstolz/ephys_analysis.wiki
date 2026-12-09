What the pipeline, the analysis app and the dataset browser write, where it goes, and what each file is for. Your recordings are only ever read. For the exact contents of every JSON and `.mat` file, see [File formats](File-Formats). To open the files from MATLAB without remembering their names, use [Loading outputs](Loading-Outputs).

<!-- toc -->
**Contents**

- [Where files go](#where-files-go)
- [Which step writes what](#which-step-writes-what)
- [The manifest](#the-manifest)
- [Time and channel conventions](#time-and-channel-conventions)
- [Behavior](#behavior)
- [Derived signals](#derived-signals)
- [Spikes](#spikes)
- [Sorted units](#sorted-units)
- [Exports](#exports)
- [Files of the analysis app](#files-of-the-analysis-app)
- [Files of the dataset browser](#files-of-the-dataset-browser)
- [Stars, notes and tags](#stars-notes-and-tags)
- [Provenance and run records](#provenance-and-run-records)
- [Caches and bookkeeping](#caches-and-bookkeeping)
- [Copies of outputs](#copies-of-outputs)
- [Other files the apps keep](#other-files-the-apps-keep)

<!-- /toc -->

## Where files go

Each dataset (recording folder) has an **output folder**:

- `<Output root>/<Name>` when **Output root** is set on the [Project tab](Project-Tab);
- otherwise the **recording folder** itself.

`<Name>` is the dataset's folder name. The Signals, Spikes and Export steps can each send their files to a folder of their own instead. Every output is written under a temporary name and renamed only when it is complete, so a run that fails or is canceled never leaves a file that looks finished.

```text
<recording folder>/                      what you recorded (only ever read)
├─ the recording files                   Intan RHX (*.rhd, or info.rhd + *.dat), an Open Ephys
│                                        session (Record Node <id>/...), a TDT Synapse block
│                                        (*.tsq + *.tev), or the universal binary format
│                                        (recording.json + a data file)
├─ <Name>_manifest.json                  what the app knows about this dataset (see below)
├─ <Name>_labdb.json                     the dataset's session in the lab database (only when it is used)
└─ <Name>_cleanup.json                   what the Clean up tab removed (only after a clean up)

<output folder>/
├─ <Name>_behavior.mat                   behavior step: the trials, paired with the recording
├─ <Name>_events.mat                     the digital lines, saved so they are not read again
├─ <Name>_artifacts.json                 artifacts step: the bad stretches found (a cache)
├─ <Name>_ica.mat                        the ICA model, when ICA denoising is on (keep it)
├─ <Name>_extract_LFP.mat                signals step: one file per signal type
├─ <Name>_extract_MUA.mat                   (or one <Name>_extract.mat when "one file per
├─ <Name>_extract_SPIKE.mat                  signal type" is off)
├─ <Name>_extract_AUX.mat
├─ <Name>_spikes.mat                     spikes step: spikes found by a threshold
├─ <Name>.nwb, <Name>_nwbinspector.json  export step: an NWB file, and the checker's findings
├─ <Name>_envelope_<what>.dat            the Visualize tab's overview of one signal (a cache)
├─ <Name>_favorites.json                 stars set in the analysis app
├─ <Name>_notes.json                     notes written in the analysis app
├─ <Name>.bin, <Name>.json               sorting step: the copy of the recording the sorter reads,
│                                        and a note about it
├─ kilosort4/                            sorting step: Kilosort4's results (see below)
└─ si_<sorter>/                          sorting step with a SpikeInterface sorter (same layout)

<Output root, else Project root>/
├─ pipeline_runs/<runId>_<name>.json     a record of each pipeline run
└─ analysis/                             the analysis app's figure files and report (see below)

<Project root>/
├─ pipeline_<name>.m                     the config of the last run, as a script
└─ DatasetBrowser_results.mat            the dataset browser's saved state and result
```

If **Bin folder** is set on the [Sorting tab](Sorting-Tab), the `.bin` goes there instead. When the recording already has a `<Name>.bin` of its own, the sorting copy is `<Name>_ks4.bin` (and `<Name>_ks4.json`).

In the **one dataset per recording** mode for Open Ephys sessions ([Open Ephys sessions](Project-Tab#open-ephys-sessions)), each recording of a session is a part folder inside the session folder, with an `openephys-part.json` the scan writes. That part folder is the dataset's recording folder.

## Which step writes what

| Where in the app | Writes | What it is for |
| --- | --- | --- |
| [Copy tab](Copy-Tab) | a session folder per session, with `session_manifest.json` | copies of a recording and its behavior file, checked against the source |
| [Project tab](Project-Tab) (Scan, tags, variables, associations) | `<Name>_manifest.json` | the dataset's settings and choices; see [The manifest](#the-manifest) |
| [Trials tab](Trials-Tab) (**Load**, **Prefetch ticked**) | `<Name>_events.mat` | the digital lines, read once |
| Trials tab (**Approve pairing**) | `<Name>_manifest.json` | the approved pairing and its cuts |
| Trials tab (**Write behavior .mat**) or the behavior step | `<Name>_behavior.mat` | [the trials, paired with the recording](#behavior) |
| [Probe tab](Probe-Tab) | the manifest; probe maps in the probe folder | the probe and the excluded channels, of the active dataset or, with **Apply to ticked datasets**, of the ticked ones; a probe map you import or design |
| [Artifacts tab](Artifacts-Tab) | `<Name>_artifacts.json`, `<Name>_ica.mat`, the manifest | automatic artifact periods (a cache); the ICA model, when ICA denoising is on; your manual periods, moved bounds and bad channels (**Apply to ticked datasets** gives the ticked datasets the same bad channels) |
| [Sorting tab](Sorting-Tab) | `<Name>.bin` and `.json`, `kilosort4/` or `si_<sorter>/` | the sorter's input, and [the sorted units](#sorted-units) |
| [Signals tab](Signals-Tab) | `<Name>_extract_<TYPE>.mat` | [the filtered signals](#derived-signals): LFP, MUA, SPIKE, AUX |
| [Spikes tab](Spikes-Tab) | `<Name>_spikes.mat` | [spikes found by a threshold](#spikes) |
| [Export tab](Export-Tab) | `<Name>.nwb`, `<Name>_nwbinspector.json` | [an NWB file](#exports) |
| [Analysis tab](Analysis-Tab) (a step of the pipeline), or the analysis app | figure files, a report, a run record | [the analysis app's files](#files-of-the-analysis-app) |
| [Review tab](Review-Tab) | `cluster_notes.tsv`, `quality_metrics.json`, `quality_report.html` in the sort folder | your unit notes; the unit quality numbers (a cache); the **QC report** page |
| [Visualize tab](Visualize-Tab) | `<Name>_envelope_<what>.dat`; `<Name>_<start>s.svg` where you choose | the overview of a signal, so wide views draw quickly (a cache); the view shown, as vectors (**Save view as SVG...**) |
| [Run tab](Run-and-Flow-Tabs#run) | `pipeline_runs/...json`, `pipeline_<name>.m` | [the record of a run](#provenance-and-run-records) and the config as a script |
| Run tab (**Copy outputs to**, **Copy files for the analysis app**) | copies of outputs in a folder you choose | [copies for another computer or share](#copies-of-outputs) |
| [Clean up tab](Clean-Up-Tab) | `<Name>_cleanup.json` | what was removed, and where the raw files can be copied back from. The tab can also remove what a step wrote so you can run it again: for Sorting the sort folders and the `.bin`, for Signals the extract files, for Spikes the spikes file, for Behavior the behavior and events files, for Artifacts the artifact cache, and for Export `<Name>.nwb` and `<Name>_nwbinspector.json` |
| [Synthetic tab](Synthetic-Tab) and **File → Create synthetic test project...** | recordings, behavior sessions, sorted units, a config | made-up test data |
| Any step, copy or clean up, while the [lab database](Lab-Database) is on | `<Name>_labdb.json` in the recording folder; a record in this computer's outbox | the dataset's session in the database; what each step read and wrote, sent when the database answers |

## The manifest

`<Name>_manifest.json` is the one file the pipeline writes into a recording folder (with the lab database on, `<Name>_labdb.json` too). It remembers everything you decided about that one recording, so a rescan, a new config or a script run finds it again:

- the probe map and the channels excluded on the Probe tab;
- the channels left out of the common reference, and the bad channels ([Artifacts tab](Artifacts-Tab));
- your manual artifact periods and any detected artifact whose edges you moved;
- the sorted-output folder and the behavior session associated with it;
- the approved trial pairing and its cuts;
- the dataset's tags ([Dataset tags](Project-Tab#dataset-tags));
- the dataset's variables, and when each was created, changed, renamed or removed ([Dataset variables](Project-Tab#dataset-variables));
- how each output was made (the settings and the reference of every step that wrote a file);
- any fields of your own that a script added ([`addToManifest`](Working-with-Datasets#add-your-own-fields-to-the-manifest)).

It also notes what the scan found, such as Intan channels left out because they were switched off during the recording. Open it in the manifest viewer with **Dataset → View manifest...** (in the analysis app, right-click the Data tab's table; in the dataset browser, **File → Open manifest viewer**). Don't delete it unless you want to lose all of that. The config, by contrast, holds only settings that apply to every dataset.

## Time and channel conventions

These matter when you line up events, spikes and signals (the full list: [Time and indexing conventions](https://github.com/dstolz/ephys_analysis/blob/main/documentation/README.md#time-and-indexing-conventions)):

| Quantity | Convention |
| --- | --- |
| Continuous signals (row k of a signal), spike times (detected and sorted), manual artifact periods | seconds from the first sample of the recording: `t = (row − 1) / Fs`. The signal files carry no time vector, only the sample rate and the number of samples |
| Digital-line events (trial onsets, event times) | `t = row / Fs` (1-based row), one sample later than the rule above for the same row |
| Artifact periods | `[t0, t1)` seconds, half-open on the same clock as the signals |
| Trial onset and offset samples | 1-based rows at the recording rate |
| Trial samples at a derived signal's rate | the row of that signal nearest the onset's recording row |
| Amplifier values | microvolts (AUX in volts) |
| Channel numbers | 1-based recording channels in header order |
| Probe map `chanMap` | 0-based rows of the `.bin`: recording channel `c` is the site whose `chanMap` is `c − 1` (never the hardware number) |

## Behavior

`<Name>_behavior.mat`, written by the behavior step (or **Write behavior .mat** on the Trials tab), is the only file with behavior data. It holds one variable, `behavior`:

| Field | Contents |
| --- | --- |
| `trials` | a table with one row per trial: the session's own columns (`TrialType`, response codes, `TrialIndex`, …) plus the pairing columns below |
| `info` | the behavior session's own header (subject, start time, protocol, …) |
| `meta` | a summary: file, subject, start time, trial count, parameter names |
| `file`, `subject`, `startTime`, `nTrials` | the session |
| `pairing` | the pairing summary, or `[]` when trials were not paired |
| `derivedEvents` | the [derived events](Trials-Tab#derived-events) you defined, and `derivedEventsFailed` for any that could not be made |

Pairing columns added to `trials`:

| Column | Contents |
| --- | --- |
| `TrialInterval` | the number of the paired trial-line interval (`NaN` when cut or unpaired) |
| `TrialOnset`, `TrialOffset` | seconds on the recording clock, `t = row / Fs` |
| `TrialOnsetSample`, `TrialOffsetSample` | 1-based rows at the recording rate |
| `TrialOnsetSample_<SIG>`, `TrialOffsetSample_<SIG>` | rows at each derived signal's rate (LFP, MUA, resampled SPIKE) |
| `PairingFlag` | `ok`, `partial`, `cut` or `unpaired` |
| `TrialEvents`, `TrialEventSamples` | per trial, the intervals of every other digital line that overlap it (seconds, and rows) |

A derived event marked **Include in the original dataset** is also a true/false column of its name in `trials`.

`behavior.pairing` holds:

- `status` (`approved` only after your review or [auto approval](Trials-Tab#auto-approval)), `autoApproved`, `trialLine`, `invertedLines`;
- `Fs`, `nSamples`, `signalFs`;
- `nTrials`, `nIntervals`, `nPaired`, `cutTrials`, `cutIntervals`, `dropIntervals` (single intervals dropped from the middle);
- `countMismatch`, `timingMismatch` (the first trial whose end disagrees with the behavior session's timestamps, 0 for none), `warnings`, `partialIntervals`, `unpairedTrials`, `unpairedIntervals`;
- `fingerprint`, `summary`, `conventions`.

The file also holds `conversion`: the behavior file it came from, the dataset's tags and variables, and the [provenance](#provenance-and-run-records).

## Derived signals

`<Name>_extract_<TYPE>.mat`, written by the Signals step:

| Variable | Contents |
| --- | --- |
| `Y` | the signal as a table of numbers, `[nSamples x nChannels]`: `Y.LFP`, `Y.MUA`, `Y.SPIKE` in microvolts, or `Y.AUX` in volts. In a per-type file the other fields are empty |
| `events` | one field per digital line: onset and offset seconds of each interval, with the line's polarity applied |
| `info` | the channel names, the sample rate and filters of each signal, the common reference used, the bad channels interpolated, and the artifact periods erased before any signal was made |
| `conversion` | the tool, date, dataset, its tags and variables, the source folder and the [provenance](#provenance-and-run-records) |

## Spikes

`<Name>_spikes.mat`, written by the Spikes step, holds spikes found by a simple threshold only:

| Variable | Contents |
| --- | --- |
| `detected` | per channel, the spike times (seconds) and optionally the waveforms (microvolts); the channel numbers and names; the thresholds and counts; what was done about artifacts and about the same spike appearing on neighboring sites |
| `conversion` | the dataset, its tags and variables, and the provenance |

Sorted units are not in it: they stay in the sort folder (next section), and everything that uses them reads them from there.

## Sorted units

Kilosort4 writes its results in the format the curation program phy reads, into `kilosort4/`; a [SpikeInterface sorter](Sorting-Tab#spikeinterface-sorters) writes into `si_<sorter>/`, in the same layout. The dataset's sorted output is the folder of the config's sorter, or a sort folder you pick ([Sorted output](Sorting-Tab#sorted-output)). The app reads the units from that folder each time it needs them, so phy curation and your notes reach the Review tab, the analysis app and the dataset browser without any other step.

```text
kilosort4/
├─ settings.json, run_ks4.py          what the run used, and a copy of the script that ran it
├─ ks4_run.log, ks4_status.json       the run's log, and how it ended (done, error or canceled)
├─ ks4_launch.cmd, ks4_exit.txt       how a background run was started, and a marker that it exited
├─ <probe>_excluded.json,             the probe it sorted with, when channels were excluded
│  <probe>_spaced.json                  or the shanks moved apart
├─ dryrun/                            what a dry run wrote
├─ previous_<yyyyMMdd_HHmmss>/        an earlier sort's curation, moved aside by a new sort
├─ params.py, spike_*.npy,            the sorted units, in phy's files
│  templates.npy, cluster_*.tsv, ...    (cluster_notes.tsv holds your unit notes)
├─ temp_wh.dat                        Kilosort4's own filtered copy of the recording
└─ quality_metrics.json,              the unit quality numbers (a cache) and the QC report
   quality_report.html
```

`si_<sorter>/` has the same files with `si_` names (`si_run.log`, `si_status.json`, `si_params.json`, `run_si.py`) and a `cluster_SILabel.tsv` that labels each unit good or MUA by the good-unit criteria. A sorting run that sweeps several Kilosort4 settings (`sortSweep`) writes each variant to `kilosort4_sweep/<name>/`.

In MATLAB the units come as one struct with one row per unit in each field (`ds.readSortedUnits()`, or `out.Units` from [Loading outputs](Loading-Outputs)):

| Field | Contents |
| --- | --- |
| `unitId`, `label`, `class`, `group`, `notes` | the cluster number; a full label such as `su042_1255_260908T1039` (class, number, subject, date and time); the class (`su`, `mua`, `noise`, `uns`, `other`); the phy or Kilosort4 label; your note |
| `subject`, `recordingStart`, `datasetKey` | the recording the unit came from |
| `channel`, `channelName`, `shank` | the unit's peak channel (1-based recording channel and its name) and shank |
| `peakX`, `peakY`, `x`, `y` | peak site position and template center (micrometers) |
| `nSpikes`, `samples`, `times` | spike count, sample numbers (0-based, as Kilosort4 writes them), times in seconds |
| `amplitude`, `contamPct` | Kilosort4's amplitude and contamination |
| `templateWaveform`, `templateTimeMs` | the template on the peak channel, and its time axis |
| `firingRate`, `isiViolationsRatio`, `presenceRatio`, `amplitudeCutoff`, `snr`, `driftPtp`, … | the unit quality numbers |

## Exports

The Export step writes an NWB 2 file, `<Name>.nwb`: the electrodes on the probe, the signals, the sorted units, the paired trials, the digital lines and the erased artifact periods, with the dataset's tags and variables in its notes. It also writes `<Name>_nwbinspector.json`, the findings of the NWB checker. Both need Python ([Export tab](Export-Tab); [Installation](Installation#optional-a-python-for-the-nwb-export)). The exact layout is in [File formats](File-Formats#nwb-export-ephysdatasetexportnwb-the-export-step).

Data for FieldTrip, Chronux, neuroGLM, mTRF and current source density is not a pipeline output. The [dataset browser](Dataset-Browser-Guide) builds it in MATLAB from the files above, with its post-processing scripts.

## Files of the analysis app

The analysis app ([Analysis app guide](Analysis-App-Guide)) reads the pipeline's files and never changes them. What it writes:

| File | Where | What it is |
| --- | --- | --- |
| figure files | `<Output root, else Project root>/analysis/<Name>_<figure id>_<unit>.png` (and `.svg`, `.eps`, `.pdf`, as you tick them), beside the report | one file per figure page (a unit, a channel or the dataset) and file type. The folder and the name pattern are on the app's **Export** tab. A config saved before this was the default keeps its own folder, often `{OutputFolder}\analysis`, each dataset's output folder |
| report | `<Output root, else Project root>/analysis/analysis_report.html` and/or `.pdf` | all the figures of the ticked datasets with their captions, summary tables and settings in one file. With **One per dataset** ticked, one file per dataset |
| figures across sessions | `<Output root, else Project root>/analysis/sessions/` | pages for figures that pool several datasets |
| data behind those figures | `<Output root, else Project root>/analysis/data/all_<figure id>.mat` | written only when the analysis config asks for it (`Export.Data`; the app has no box for it); can be large |
| run record | `<report folder>/analysis_runs/<runId>_<name>.json` | the settings, code version and results of each analysis run |
| analysis config | wherever you save it (**File → Save config**) | the figures and settings, as a JSON file |
| generated script | wherever you save it (**File → Generate script**) | a script that draws the same figures without the app |
| trial values | wherever you save them (right-click a trial panel: **Export data (CSV)...**) | the per-trial values of the trial panels, one row per trial, as a CSV file |
| stars and notes | `<output folder>/<Name>_favorites.json`, `<Name>_notes.json` | see [Stars, notes and tags](#stars-notes-and-tags) |
| plot designs, figure templates | `EphysPlotDesigns` and `EphysFigureTemplates` folders beside MATLAB's preferences folder (or a folder you choose, such as one the lab shares) | the looks and figure layouts you saved, and the figures saved as panel types (**Save as panel type...**), one JSON file each |

Besides its stars and notes, the analysis app writes beside the pipeline's outputs only the unit quality cache (`quality_metrics.json` in the sort folder), when a figure keeps good units only, and a dataset's manifest when you edit its variables on the Data tab (only the variables change).

## Files of the dataset browser

| File | Where | What it is |
| --- | --- | --- |
| `DatasetBrowser_results.mat` | the project root you opened | the browser's saved state (ticks, filter, settings), its last result, and each dataset's computed parts, so the next **Compute** only does what changed. It can be large; with **Cache → Save computed results in the result file** off, the computed parts are left out and it stays small. Delete it to start over |
| settings file | wherever you save it (**File → Save settings**) | the event, window, trial groups and other choices, as JSON, to reuse or share |
| compute script | wherever you save it (**File → Export compute script...**) | the shortest script that computes the same result without the window |

The browser also writes a dataset's manifest when you edit its tags or variables there (only those change). See [Dataset browser](Dataset-Browser) for the details.

## Stars, notes and tags

Your annotations live next to the data, so they move with it:

| What | Where | Set in |
| --- | --- | --- |
| tags | the dataset's `<Name>_manifest.json` | the pipeline app's Project tab ([Dataset tags](Project-Tab#dataset-tags)), or the dataset browser |
| variables | the dataset's `<Name>_manifest.json`, with when each changed | the pipeline app's Project tab ([Dataset variables](Project-Tab#dataset-variables)), the analysis app's Data tab, or the dataset browser |
| stars on a dataset, channels or units | `<Name>_favorites.json` in the output folder (deleted when the last star is cleared) | the analysis app |
| notes on a dataset, channels or units | `<Name>_notes.json` in the output folder (deleted when the last note is emptied) | the analysis app's notepad |
| unit notes shared with phy | `cluster_notes.tsv` in the sort folder | the Review tab's **Notes** column, or phy |

Unit stars and notes belong to the sort they were made on: if you re-sort, they wait in the file and come back if that sort does.

## Provenance and run records

Every output records the code and the run that wrote it: the release, the git commit, whether the code had uncommitted changes, MATLAB, the machine, the user and the time, plus the run's id and the whole pipeline config when a pipeline run wrote it. The `.mat` files keep it in `conversion.provenance`; the `.bin` note, `settings.json` and the NWB file's `/general/notes` keep it as JSON ([Provenance](File-Formats#provenance)).

| File | Written |
| --- | --- |
| `<Output root, else Project root>/pipeline_runs/<runId>_<name>.json` | at the end of each pipeline run (finished, canceled or failed; not a dry run): the steps, datasets, config, code, machine and every row of the results table ([Run records](File-Formats#run-records)) |
| `<Project root>/pipeline_<name>.m` | at the start of each pipeline run while **Save the pipeline script on each run** is ticked (Project tab): the config as a script, replacing the previous run's |
| `<report folder>/analysis_runs/<runId>_<name>.json` | at the end of each analysis run |

## Caches and bookkeeping

You can delete a cache: it is rebuilt when needed.

| File | Purpose |
| --- | --- |
| `<Name>_events.mat` | the raw digital lines, so the Trials tab and the pairing don't read the recording again |
| `<Name>_artifacts.json` | the automatic artifact periods, reused while the detection settings, the common reference, the excluded channels and the recording files are unchanged. Manual periods and moved edges are applied on top each time, so they need no new detection |
| `<Name>_ica.mat` | the ICA model, fitted once per recording when ICA denoising is on. Keep it with the manifest: the components chosen are numbered by it ([Files on disk](File-Formats#ica-model-name_icamat)). An old `<Name>_wcar.mat`, from the adaptive weighted CAR, since removed, can be deleted |
| `<Name>_envelope_<what>.dat` | the Visualize tab's overview of one signal (`<what>`: `recording`, `recording` with `_ica`, `_local`, `_car` or `_cmr` as read, `bin`, `LFP`, `MUA`, `SPIKE` or `AUX`), built in the background and rebuilt when stale |
| `kilosort4/settings.json` | exactly what the sorting run used |
| `kilosort4/ks4_status.json` | how the run ended: `done`, `error` (with the message and traceback) or `canceled` for a run stopped with **Stop runs...**. A SpikeInterface sorter's run writes `si_status.json`, the same with a few more details |
| `kilosort4/ks4_exit.txt` | empty; a background run's process has exited. With no `ks4_status.json` beside it, the run failed before Python could report (a missing Python or conda environment, a crash) |
| `kilosort4/quality_metrics.json` | the quality numbers of every cluster, reused while the sort's files are unchanged |
| `<Name>.bin`, `<Name>.json` | the sorting step's copy of the recording (artifacts erased, the common reference subtracted when one is set) and its note. After sorting, only phy's trace view and the spike waveforms on the Review tab and in the analysis need it; the [Clean up tab](Clean-Up-Tab) removes it |
| `kilosort4/temp_wh.dat` | Kilosort4's own filtered copy of the recording; the sorted units do not need it, and the Clean up tab removes it |
| `<Name>_cleanup.json` | written by the [Clean up tab](Clean-Up-Tab) in the recording folder: what it removed, how and where to, and, for raw files, where to copy them back from |
| `<Name>_labdb.json` | written in the recording folder when the [lab database](Lab-Database) is used: the dataset's session id in the database (the same from every computer), the subject it was assigned to, and when phy was opened and saved on its sort. Not a cache: keep it with the recording |
| `%LOCALAPPDATA%\ephys_analysis\output_index.mat` | on this computer: what each output file holds, so a scan of a network share opens each file only once. Deleting it only makes the next scan slower |

Don't delete the manifest unless you want to lose the dataset's probe, exclusions, bad channels, manual artifact periods, associations, tags, variables and approved trial cuts.

## Copies of outputs

**Copied sessions.** The [Copy tab](Copy-Tab) copies each session from the source into a folder of its own, which is then an ordinary recording folder:

```text
<Destination>/<SUBJ>/<recording folder name>/
├─ the recording                         as it is on the source: Intan files, an Open Ephys
│                                        session's Record Nodes, or the TDT block's files
├─ <SUBJ>_<yyMMdd>T<HHmmss>.mat          the behavior (ePsych) file under its own name
│                                        (<earliest file>_stitched.mat for a stitched session)
├─ session_manifest.json                 where each file came from, its size and checksums
└─ session_copy_robocopy.log             the copy tool's log
```

**Scheduled copy.** Copying and the scheduled copy use Windows tools (robocopy, PowerShell and the Task Scheduler), so they run on Windows only ([Platforms](Platforms)). A [scheduled copy](Copy-Tab#scheduled-copy) keeps its own files in `%LOCALAPPDATA%\ephys_analysis\copy_schedule`: `schedule.json` (the settings), `copy_schedule.log` (every run's log; the previous 5 MB in `copy_schedule.1.log`), `last_run.json` (when it last ran and what it did with each session), `matlab.log` (MATLAB's own output of the last run) and `task.xml` with an empty `startup.m` (the task definition, and the startup file MATLAB runs there instead of yours). While a copy is in flight, a job folder in `%LOCALAPPDATA%\ephys_analysis\copy_jobs` keeps two copies from writing one session at once; it is removed when the copy ends.

**Outputs copied elsewhere.** With **Copy outputs to** ticked on the [Run tab](Run-and-Flow-Tabs#copying-the-outputs-elsewhere), each dataset's outputs are copied (or moved) to `<folder>\<subject>\<session>` while the run goes on. If the dataset's folder is already there, a new `<session>_v2` folder is made by default, so the earlier copy stays whole.

**Files for another computer.** **File → Copy files for the analysis app...** (or **Copy files for the analysis app** on the Run tab) copies only what the analysis app reads, to `<folder>\<subject>\<session>`: the manifest, the behavior file, the signal and spikes files you choose, the sorted units (the essential files, or the whole folder), the probe file and your stars. Open that folder as the project in the analysis app on the other computer ([Analysis app guide](Analysis-App-Guide)).

## Other files the apps keep

| Where | What |
| --- | --- |
| a config `.json` (default folder `pipeline/pipeline_configs`) | your pipeline settings: **File → Save config** |
| a generated `.m` script | **File → Generate script** |
| your probe folder (default `pipeline/probes`) | probe maps (`<probe>.json`), their Kilosort4 settings (`<probe>.ks4.json`) and the channel mapper's chains (`<probe>.chanmap.json`) |
| MATLAB's preferences | the window position, recent files, table sorts, display choices, the filters you saved in the analysis app's **Filter...** window, and other things that belong to you rather than to a project |
| a synthetic test project | recordings, behavior sessions, `kilosort4/` ground truth, a probe map, `synthetic_pipeline.json` and a `README.txt` |
| `%LOCALAPPDATA%\caraslabdb\client` (lab database only) | the records waiting to be sent to the [lab database](Lab-Database) (`outbox`), and the checksums and caches behind them; shared with the lab's other toolboxes. The settings are in MATLAB's preferences, the password in your MATLAB vault, never in a file |
| `.caraslabdb-root.json` at the top of a storage root (lab database only) | the marker written when a root is registered in the Database window, so a folder mapped to the wrong root is refused |

You can delete a cache whenever you like. Never delete a recording folder's manifest by accident, and don't move outputs without their manifest.
