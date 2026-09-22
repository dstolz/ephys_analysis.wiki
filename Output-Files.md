What the pipeline writes, where, and what is inside each file. For the exact schemas of every JSON and `.mat` file, see [File formats](File-Formats). To load files without remembering their names, use [`DatasetOutputs`](Loading-Outputs).

## Where files go

Each dataset (recording folder) has an **output folder**:

- `<Output root>/<Name>` when **Output root** is set on the [Project tab](Project-Tab);
- otherwise the **recording folder** itself.

The Signals, Spikes and Export steps can each send their files to their own **Output folder** instead.

```text
<recording folder>/
├─ *.rhd | info.rhd + *.dat              the recording (only ever read): Intan RHX,
│  | Record Node <id>/...                 an Open Ephys GUI session,
│  | recording.json + data file           or the universal binary format
├─ <Name>_manifest.json                  per-dataset state: probe, exclusions, manual artifacts,
│                                        sorted-output and Epsych2 associations, trial cuts
└─ <Name>_cleanup.json                   what the Clean up tab removed (only after a clean up)

<output folder>/
├─ <Name>_behavior.mat                   behavior step: Epsych2 trials + trial pairing
├─ <Name>_events.mat                     cache of the raw digital lines (Trials tab, pairing)
├─ <Name>_artifacts.json                 artifacts step: cached artifact periods
├─ <Name>_extract_LFP.mat                signals step, one file per signal type
├─ <Name>_extract_MUA.mat                   (or one <Name>_extract.mat with "Save one file
├─ <Name>_extract_SPIKE.mat                  per signal type" off)
├─ <Name>_extract_AUX.mat
├─ <Name>_spikes.mat                     spikes step: detected spikes and sorted units
├─ <Name>_chronux.mat                    export step, Chronux format
├─ <Name>_fieldtrip.mat                  export step, FieldTrip format
├─ <Name>_epochs.mat                     export step, event epochs
├─ <Name>.bin, <Name>.json               sorting step, native engine: the recording Kilosort4 sorts
└─ kilosort4/                            sorting step
   ├─ si_config.json, run_si_ks4.py      what the run used (SpikeInterface engine)
   ├─ settings.json, run_ks4.py          what the run used (native engine)
   ├─ ks4_run.log, ks4_status.json       its log and final state
   ├─ ks4_exit.txt                       left by a background run once its process has exited
   ├─ si/sorter_output/                  Kilosort4 / phy output of the SpikeInterface engine
   │                                     (params.py, *.npy, *.tsv, cluster_notes.tsv for unit notes)
   └─ params.py, *.npy, *.tsv            Kilosort4 / phy output of the native engine
```

In **one dataset per recording** mode ([Open Ephys sessions](Project-Tab#open-ephys-sessions)), each recording of an Open Ephys session is a part folder inside the session folder, holding an `openephys-part.json` written by the scan; it is the recording folder of that dataset.

`<Name>` is the dataset (folder) name, and the suffixes `_extract` and `_spikes` can be changed on their tabs. Every `.mat` output is written to a temporary `~<name>.partial.mat` and renamed only when complete, so a failed or cancelled run never leaves a complete-looking file.

## Time and channel conventions

These matter when you line up events, spikes and signals:

| Quantity | Convention |
| --- | --- |
| Continuous signals (`info.<SIG>.time`), spike times (detected and sorted), manual artifact periods | seconds from the first sample of the recording: `t = (sample − 1) / Fs` |
| Digital-line events (`events`, trial onsets in seconds) | `t = sample / Fs` (1-based sample), one sample later than the rule above for the same sample |
| Trial onset / offset samples (`TrialOnsetSample`) | 1-based samples at the recording rate |
| Trial samples at a derived rate (`TrialOnsetSample_LFP`) | `round(t × Fs_LFP)` |
| Amplifier values | microvolts (AUX in volts) |
| Channel numbers (`units.channel`, detected `channels`) | 1-based recording channels in header order |

## Behavior

`<Name>_behavior.mat`, written by the behavior step (or **Write behavior .mat** on the Trials tab), is the only file with behavior data. It holds one variable, `behavior`:

| Field | Contents |
| --- | --- |
| `trials` | table, one row per Epsych2 trial: the session's parameters as saved (`TrialType`, response codes, `TrialIndex`, …) plus the pairing columns below |
| `info` | the Epsych2 `Info` snapshot (subject, start time, protocol, trial table, …) |
| `meta` | a summary: file, subject, start time, trial count, parameter names |
| `file`, `subject`, `startTime`, `nTrials` | the session |
| `pairing` | the pairing summary, or `[]` when trials were not paired |

Pairing columns added to `trials`:

| Column | Contents |
| --- | --- |
| `TrialInterval` | index of the paired trial-line interval (`NaN` when cut or unpaired) |
| `TrialOnset`, `TrialOffset` | seconds on the recording clock |
| `TrialOnsetSample`, `TrialOffsetSample` | 1-based samples at the recording rate |
| `TrialOnsetSample_<SIG>`, `TrialOffsetSample_<SIG>` | samples at each enabled derived signal's rate (LFP, MUA, resampled SPIKE) |
| `PairingFlag` | `ok`, `partial`, `cut` or `unpaired` |
| `TrialEvents`, `TrialEventSamples` | per trial, the intervals of every other digital line that overlap it (seconds / samples) |

`behavior.pairing` holds:

- `status` (`approved` only after review or [auto approval](Trials-Tab#auto-approval)), `autoApproved`, `trialLine`, `invertedLines`;
- `Fs`, `nSamples`, `signalFs`;
- `nTrials`, `nIntervals`, `nPaired`, `cutTrials`, `cutIntervals`;
- `countMismatch`, `warnings`, `partialIntervals`, `unpairedTrials`, `unpairedIntervals`;
- `fingerprint`, `summary`, `conventions`.

The file also holds `conversion` (provenance).

## Derived signals

`<Name>_extract_<TYPE>.mat`, written by the Signals step:

| Variable | Contents |
| --- | --- |
| `Y` | struct with the signal as `[nSamples x nChannels]` single: `Y.LFP`, `Y.MUA`, `Y.SPIKE` in µV, or `Y.AUX` in volts. In a per-type file the other fields are empty |
| `events` | one field per digital line: `[k x 2]` onset / offset seconds (polarity applied) |
| `info` | `labels` (channel names in column order), `origFs`, `recordingFormat`, `filenames`, `invertedLines`, `importOptions` (the options used), and per signal a struct: `info.LFP.Fs`, its filters, and its `time` vector |
| `conversion` | tool, date, dataset, source folder, recording format, MAT and MATLAB versions |

## Spikes

`<Name>_spikes.mat`, written by the Spikes step:

| Variable | Contents |
| --- | --- |
| `detected` | threshold detections: `ts` (`{1 x nChannels}` spike times, s), `wf` (waveforms `[nSpikes x nSamples]` µV, or `[]`), `channels` (1-based), `channelNames`, `info` (thresholds, counts, rates, amplitudes, the options), `detection` (options used, artifact periods applied, events rejected per channel) |
| `units` | sorted units, one row per unit (below) |
| `conversion` | provenance |

A source that was not requested is `[]`.

`units` is one struct with one row per unit in each field:

| Field | Contents |
| --- | --- |
| `unitId`, `label`, `class`, `group`, `notes` | cluster id; label such as `su042_1255_260908T1039`; class (`su`, `mua`, `noise`, `uns`, `other`); the phy / Kilosort4 label; your note |
| `subject`, `recordingStart`, `datasetKey` | the recording the unit came from |
| `channel`, `channelName`, `ksChannel`, `shank` | peak channel (1-based recording channel, its name, its index among sorted channels) and shank |
| `peakX`, `peakY`, `x`, `y` | peak site position and template centre (µm) |
| `nSpikes`, `samples`, `times` | spike count, sample indices (0-based, as Kilosort4 writes them), times in seconds |
| `amplitude`, `contamPct` | Kilosort4 amplitude and contamination |
| `templateWaveform`, `templateTimeMs` | peak-channel template (not a raw-spike average) and its time axis |

It also has the run's details: `fs`, `resultsDir`, `engine`, `groupSource`, `curated`, `channelMap`, … `unitTable(units)` turns the struct into a table ([Loading outputs](Loading-Outputs#all-units-in-one-table)).

## Exports

The toolbox export files, one per format (`<Name>_chronux.mat` and `<Name>_fieldtrip.mat` so far), hold the signals, units, detections and events in the shapes those toolboxes expect. `<Name>_epochs.mat` holds the same data cut into one epoch per event (a digital pulse or a paired behavior trial), with a trial table and per-epoch spike times. All are described on the [Export tab](Export-Tab#what-is-in-the-files) page, with worked examples on [Analysis toolbox exports](Analysis-Toolbox-Exports).

## Caches and bookkeeping

| File | Purpose |
| --- | --- |
| `<Name>_manifest.json` | per-dataset state restored at every scan. The one file the pipeline writes into a recording folder |
| `<Name>_events.mat` | the raw digital lines, so the Trials tab and the pairing don't re-read the recording |
| `<Name>_artifacts.json` | automatic artifact periods, reused while the artifact settings, manual periods and recording files are unchanged |
| `kilosort4/si_config.json`, `kilosort4/settings.json` | exactly what the sorting run used (SpikeInterface engine, native engine), including the artifact periods silenced |
| `kilosort4/ks4_status.json` | `{"state": "done", ...}` or `{"state": "error", "message": ..., "traceback": ...}` |
| `kilosort4/ks4_exit.txt` | empty; a background run's process has exited. Without `ks4_status.json` beside it, the run failed before the driver could report (a missing Python or conda env, a crash) ([File formats](File-Formats#ks4_exittxt)) |
| `<Name>.bin`, `<Name>.json` | the native engine's copy of the recording and its sidecar. Only phy's trace view needs it after sorting; the [Clean up tab](Clean-Up-Tab) removes it |
| `<Name>_cleanup.json` | written by the [Clean up tab](Clean-Up-Tab) in the recording folder: what it removed and, for raw files, where to copy them back from |

You can delete a cache: it is rebuilt when needed. Don't delete the manifest unless you want to lose the dataset's probe assignment, exclusions, manual artifact periods, associations and approved trial cuts.

## Copied sessions and the scheduled copy

The [Copy tab](Copy-Tab) copies each session from the source into a folder of its own, which is then an ordinary recording folder:

```text
<Destination>/<SUBJ>/<recording folder name>/
├─ info.rhd + *.dat | *.rhd              the recording as it is on the source: the Intan files,
│  | Record Node <id>/...                 or the Open Ephys session's Record Nodes
├─ <SUBJ>_<yyMMdd>T<HHmmss>.mat          the ePsych file under its own name
│                                        (<earliest file>_stitched.mat for a stitched session)
├─ session_manifest.json                 where each file came from, its size and checksums, the copy
└─ session_copy_robocopy.log             robocopy's log
```

A [scheduled copy](Copy-Tab#scheduled-copy) keeps its own files in `%LOCALAPPDATA%\ephys_analysis\copy_schedule`:

| File | Contents |
| --- | --- |
| `schedule.json` | the settings |
| `copy_schedule.log` | every run's log, appended (the previous 5 MB in `copy_schedule.1.log`) |
| `last_run.json` | the last run: when, and what it did with each session |
| `matlab.log` | MATLAB's own output of the last run |
| `task.xml`, `startup.m` | the task definition as created, and the empty startup file MATLAB runs there instead of yours |

While a copy batch is in flight (from the app, a script or a scheduled run), its engine keeps a job folder in `%LOCALAPPDATA%\ephys_analysis\copy_jobs`, removed when the batch ends; it is how two copies see each other and never write one session at once. The fields of `session_manifest.json`, `schedule.json` and `last_run.json` are in [File formats](File-Formats#copied-session-folder).
