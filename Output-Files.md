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
│  | *.tsq + *.tev (+ *.sev)              a TDT Synapse block,
│  | recording.json + data file           or the universal binary format
├─ <Name>_manifest.json                  per-dataset state: probe, exclusions, channels left out of the
│                                        common reference, manual artifacts and moved bounds,
│                                        sorted-output and Epsych2 associations, trial cuts
└─ <Name>_cleanup.json                   what the Clean up tab removed (only after a clean up)

<output folder>/
├─ <Name>_behavior.mat                   behavior step: Epsych2 trials + trial pairing
├─ <Name>_events.mat                     cache of the raw digital lines (Trials tab, pairing)
├─ <Name>_artifacts.json                 artifacts step: cached automatic artifact periods
├─ <Name>_extract_LFP.mat                signals step, one file per signal type
├─ <Name>_extract_MUA.mat                   (or one <Name>_extract.mat with "Save one file
├─ <Name>_extract_SPIKE.mat                  per signal type" off)
├─ <Name>_extract_AUX.mat
├─ <Name>_spikes.mat                     spikes step: threshold detections (no sorted units)
├─ <Name>_chronux.mat                    export step, Chronux format
├─ <Name>_fieldtrip.mat                  export step, FieldTrip format
├─ <Name>_epochs.mat                     export step, event epochs
├─ <Name>_kcsd.npz                       export step, kCSD-python (a NumPy archive)
├─ <Name>.nwb, <Name>_nwbinspector.json  export step, NWB 2, and nwbinspector's findings
├─ <Name>_envelope_<what>.dat            the Visualize tab's min / max envelope of one signal
├─ <Name>.bin, <Name>.json               sorting step: the recording the sorter sorts, and its sidecar
│                                        (<Name>_ks4.bin / _ks4.json when <Name>.bin is the recording's own)
├─ kilosort4/                            sorting step: the sorted output of Kilosort4
│  ├─ settings.json, run_ks4.py          what the run used, and a copy of the driver
│  ├─ ks4_launch.cmd                     the batch file a background run starts through (Windows)
│  ├─ ks4_run.log, ks4_status.json       its log and final state
│  ├─ ks4_exit.txt                       left by a background run once its process has exited
│  ├─ <probe>_excluded.json,             the probe Kilosort4 sorted with, when channels were excluded
│  │  <probe>_spaced.json                  or the shanks moved apart (shank_spacing)
│  ├─ dryrun/                            a dry run's settings.json and run_ks4.py
│  ├─ previous_<yyyyMMdd_HHmmss>/        an earlier sort's curation, moved aside by a new sort
│  ├─ params.py, spike_*.npy,            Kilosort4 / phy output (cluster_notes.tsv for unit notes,
│  │  templates.npy, cluster_*.tsv, ...    temp_wh.dat: Kilosort4's filtered copy of the recording)
│  └─ quality_metrics.json,              unit quality metrics (a cache) and the Review tab's QC page
│     quality_report.html
└─ si_<sorter>/                          sorting step with a SpikeInterface sorter (Sorting.Sorter)
   ├─ settings.json, si_params.json,     what the run used, the sorter's parameters as edited,
   │  run_si.py                            and a copy of the driver
   ├─ si_launch.cmd, si_run.log,         as in kilosort4/ (the same ks4_exit.txt marker,
   │  si_status.json, ks4_exit.txt         dryrun/, previous_*/ and excluded-channel probe)
   └─ params.py, spike_*.npy, ...        phy output in Kilosort4's layout; cluster_SILabel.tsv
                                           labels each unit good or mua by the good-unit criteria

<Output root, else Project root>/
└─ pipeline_runs/<runId>_<name>.json     a record of each pipeline run

<Project root>/
└─ pipeline_<name>.m                     the standalone script of the last run's config (Project.SaveScript)
```

In **one dataset per recording** mode ([Open Ephys sessions](Project-Tab#open-ephys-sessions)), each recording of an Open Ephys session is a part folder inside the session folder, holding an `openephys-part.json` written by the scan; it is the recording folder of that dataset.

`<Name>` is the dataset (folder) name, and the suffixes `_extract` and `_spikes` can be changed on their tabs. Every `.mat` output is written to a temporary `~<name>.partial.mat` (the kCSD and NWB files to `~<name>.partial.npz` / `.nwb`) and renamed only when complete, so a failed or cancelled run never leaves a complete-looking file.

## Time and channel conventions

These matter when you line up events, spikes and signals (the full list: [Time and indexing conventions](https://github.com/dstolz/ephys_analysis/blob/main/documentation/README.md#time-and-indexing-conventions)):

| Quantity | Convention |
| --- | --- |
| Continuous signals (row k of `Y.<SIG>`), spike times (detected and sorted), manual artifact periods | seconds from the first sample of the recording: `t = (row − 1) / Fs`. The extract files carry no time vectors, only `info.<SIG>.Fs` and `nSamples` |
| Digital-line events (`events`, trial onsets in seconds) | `t = row / Fs` (1-based row), one sample later than the rule above for the same row |
| Artifact periods | `[t0, t1)` seconds, half-open on the continuous clock |
| Trial onset / offset samples (`TrialOnsetSample`) | 1-based rows at the recording rate |
| Trial samples at a derived rate (`TrialOnsetSample_LFP`) | `round((t − 1/Fs) × Fs_LFP) + 1`: the LFP row nearest the onset's recording row |
| Amplifier values | microvolts (AUX in volts) |
| Channel numbers (`units.channel`, detected `channels`) | 1-based recording channels in header order |
| Probe `chanMap` | 0-based `.bin` rows: recording channel `c` is the site whose `chanMap` is `c − 1` (never the hardware number) |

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
| `TrialOnset`, `TrialOffset` | seconds on the recording clock, `t = row / Fs` |
| `TrialOnsetSample`, `TrialOffsetSample` | 1-based rows at the recording rate |
| `TrialOnsetSample_<SIG>`, `TrialOffsetSample_<SIG>` | rows at each enabled derived signal's rate (LFP, MUA, resampled SPIKE): the row nearest the recording row |
| `PairingFlag` | `ok`, `partial`, `cut` or `unpaired` |
| `TrialEvents`, `TrialEventSamples` | per trial, the intervals of every other digital line that overlap it (seconds / samples) |

`behavior.pairing` holds:

- `status` (`approved` only after review or [auto approval](Trials-Tab#auto-approval)), `autoApproved`, `trialLine`, `invertedLines`;
- `Fs`, `nSamples`, `signalFs`;
- `nTrials`, `nIntervals`, `nPaired`, `cutTrials`, `cutIntervals`;
- `countMismatch`, `warnings`, `partialIntervals`, `unpairedTrials`, `unpairedIntervals`;
- `fingerprint`, `summary`, `conventions`.

The file also holds `conversion` (the session file and the [provenance](#provenance-and-run-records)).

## Derived signals

`<Name>_extract_<TYPE>.mat`, written by the Signals step:

| Variable | Contents |
| --- | --- |
| `Y` | struct with the signal as `[nSamples x nChannels]` single: `Y.LFP`, `Y.MUA`, `Y.SPIKE` in µV, or `Y.AUX` in volts. In a per-type file the other fields are empty |
| `events` | one field per digital line: `[k x 2]` onset / offset seconds (polarity applied) |
| `info` | `labels` (channel names in column order), `origFs`, `recordingFormat`, `filenames`, `invertedLines`, `importOptions` (the options used), per signal a struct (`info.LFP.Fs`, `nSamples`, its filters, `reference`), `badChannels` (the channels interpolated, and how), `reference` (the common reference and the signals it was subtracted from) and `artifacts` (the periods erased before any signal was derived) |
| `conversion` | tool, date, dataset, source folder, recording format, MAT and MATLAB versions, provenance |

## Spikes

`<Name>_spikes.mat`, written by the Spikes step, holds threshold detections only:

| Variable | Contents |
| --- | --- |
| `detected` | `ts` (`{1 x nChannels}` spike times, s), `wf` (waveforms `[nSpikes x nSamples]` µV, or `[]`), `channels` (1-based), `channelNames`, `info` (thresholds and how the noise was measured, counts, rates, amplitudes, the options), `detection` (options used, `artifactMode` (`Spikes.ArtifactMode`: `reject`, `erase` or `none`), artifact periods applied, events rejected per channel) |
| `conversion` | provenance |

Sorted units are not in it: they stay in the sort folder (below), and everything that uses them reads them from there.

## Sorted units

Kilosort4 writes its phy-format output into `kilosort4/`, and a [SpikeInterface sorter](Sorting-Tab#spikeinterface-sorters) (`Sorting.Sorter`) into `si_<sorter>/`, in the same layout; the dataset's sorted output is the folder of the config's sorter, or a sort folder of your choice ([Sorted output](Sorting-Tab#sorted-output)). Units are read from that folder each time they are needed, so phy curation and unit notes reach the Review tab, the analysis and the next export without any other step: `ds.readSortedUnits()`, or `out.Units` from [`DatasetOutputs`](Loading-Outputs). They come as one struct with one row per unit in each field:

| Field | Contents |
| --- | --- |
| `unitId`, `label`, `class`, `group`, `notes` | cluster id; label such as `su042_1255_260908T1039`; class (`su`, `mua`, `noise`, `uns`, `other`); the phy / Kilosort4 (or `SILabel`) label; your note |
| `subject`, `recordingStart`, `datasetKey` | the recording the unit came from |
| `channel`, `channelName`, `channelNumber`, `ksChannel`, `shank` | peak channel (1-based recording channel, its name, its hardware number, its index among sorted channels) and shank |
| `peakX`, `peakY`, `x`, `y` | peak site position and template centre (µm) |
| `nSpikes`, `samples`, `times` | spike count, sample indices (0-based, as Kilosort4 writes them), times in seconds |
| `amplitude`, `contamPct` | Kilosort4 amplitude and contamination |
| `templateWaveform`, `templateTimeMs`, `templateUnits` | peak-channel template (not a raw-spike average), its time axis, and its units (`uV` when the run's `settings.json` has `bin_scale`) |
| `firingRate`, `isiViolationsRatio`, `isiViolationsCount`, `presenceRatio`, `amplitudeCutoff`, `snr`, `driftPtp`, `driftStd`, `driftMad`, `quality` | the unit quality metrics (SpikeInterface's definitions), with `readSortedUnits(Quality=true)` or `ds.unitQuality()` |

It also has the run's details: `fs`, `resultsDir`, `groupSource`, `curated`, `channelMap`, … `unitTable(units)` turns the struct into a table ([Loading outputs](Loading-Outputs#all-units-in-one-table)).

The quality metrics are cached in the sort folder's `quality_metrics.json`, which a merge or split in phy makes stale; the Review tab's **QC report** writes `quality_report.html` beside it ([format](File-Formats#unit-quality-metrics-quality_metricsjson)). `sortSweep`, which sorts one dataset with several Kilosort4 settings, writes each variant to `<output folder>/kilosort4_sweep/<name>/`.

## Exports

The Export step writes one file per format in `Export.Formats`: `<Name>_chronux.mat` and `<Name>_fieldtrip.mat` hold the signals, units, detections and events in the shapes those toolboxes expect; `<Name>_epochs.mat` holds the same data cut into one epoch per event (a digital pulse or a paired behavior trial), with a trial table and per-epoch spike times; `<Name>_kcsd.npz` holds the LFP and its channels' probe positions for kCSD-python; `<Name>.nwb` is an NWB 2 file of the signals, the electrodes on the probe, the sorted units, the paired trials, the digital lines and the erased artifact periods, with nwbinspector's findings in `<Name>_nwbinspector.json`. With `Export.UnitQuality` (on by default) the exported units carry their quality metrics. All are described on the [Export tab](Export-Tab#what-is-in-the-files) page and in [File formats](File-Formats#chronux-export-ephysdatasetexportchronux-the-export-step), with worked examples on [Analysis toolbox exports](Analysis-Toolbox-Exports).

## Provenance and run records

Every output records the code and the run that wrote it: the release, the git commit and branch, whether the checkout had uncommitted changes, MATLAB, the machine, the user and the time, plus the run's id and the whole pipeline config when a pipeline run wrote it. The `.mat` files keep it in `conversion.provenance` or `export.provenance`; the `.bin` sidecar, `settings.json`, the kCSD `meta` and the NWB file's `/general/notes` keep it as JSON. `EphysPipelineConfig.fromStruct(p.config)` rebuilds the config from it ([Provenance](File-Formats#provenance)).

| File | Written |
| --- | --- |
| `<Output root, else Project root>/pipeline_runs/<runId>_<name>.json` | at the end of each pipeline run (finished, cancelled or failed; not a dry run): the steps, datasets, config, code, machine and every Results row ([Run records](File-Formats#run-records)) |
| `<Project root>/pipeline_<name>.m` | at the start of each pipeline run while **Save the pipeline script on each run** (`Project.SaveScript`) is on: the config's standalone script, replacing the one the previous run saved |
| `<report folder>/analysis_runs/<runId>_<name>.json` | at the end of each analysis run (`EphysAnalysisRunner.run`) |

## Caches and bookkeeping

| File | Purpose |
| --- | --- |
| `<Name>_manifest.json` | per-dataset state restored at every scan. The one file the pipeline writes into a recording folder |
| `<Name>_events.mat` | the raw digital lines, so the Trials tab and the pairing don't re-read the recording |
| `<Name>_artifacts.json` | the automatic artifact periods, reused while the detection settings, the common reference, the excluded channels and the recording files are unchanged. Manual periods and moved bounds are applied on top each time, so they need no new detection |
| `<Name>_envelope_<what>.dat` | the Visualize tab's min / max envelope of one signal (`<what>`: `recording`, `recording_car` / `_cmr`, `bin`, `LFP`, `MUA`, `SPIKE` or `AUX`), built in the background and rebuilt when stale ([format](File-Formats#signal-envelope-name_envelope_whatdat)) |
| `kilosort4/settings.json` | exactly what the sorting run used: the `.bin`, the probe, the Kilosort4 settings, `bin_scale` and the provenance |
| `kilosort4/ks4_status.json` | `{"state": "done", ...}`, `{"state": "error", "message": ..., "traceback": ...}`, or `cancelled` for a run stopped with **Stop runs...**. A SpikeInterface sorter's run writes `si_<sorter>/si_status.json`, the same with `num_good` and `sorter` added |
| `kilosort4/ks4_exit.txt` | empty; a background run's process has exited. Without `ks4_status.json` beside it, the run failed before the driver could report (a missing Python or conda env, a crash) ([File formats](File-Formats#ks4_exittxt)) |
| `kilosort4/quality_metrics.json` | the unit quality metrics of every cluster, reused while the sort's files are unchanged |
| `<Name>.bin`, `<Name>.json` | the sorting step's copy of the recording (artifact periods erased, the common reference subtracted when one is set) and its sidecar, which records both ([format](File-Formats#bin-json-sidecar)). After sorting, only phy's trace view and the spike waveforms on the Review tab and the analysis plots need it; the [Clean up tab](Clean-Up-Tab) removes it |
| `kilosort4/temp_wh.dat` | Kilosort4's own filtered copy of the recording; the sorted units do not need it, and the Clean up tab removes it |
| `<Name>_cleanup.json` | written by the [Clean up tab](Clean-Up-Tab) in the recording folder: what it removed, how and where to, and, for raw files, where to copy them back from ([format](File-Formats#clean-up-record)) |

You can delete a cache: it is rebuilt when needed. Don't delete the manifest unless you want to lose the dataset's probe assignment, exclusions, manual artifact periods and moved bounds, associations and approved trial cuts.

## Copied sessions and the scheduled copy

The [Copy tab](Copy-Tab) copies each session from the source into a folder of its own, which is then an ordinary recording folder:

```text
<Destination>/<SUBJ>/<recording folder name>/
├─ info.rhd + *.dat | *.rhd              the recording as it is on the source: the Intan files,
│  | Record Node <id>/...                 the Open Ephys session's Record Nodes,
│  | *.tsq + *.tev ...                    or the TDT block's files
├─ <SUBJ>_<yyMMdd>T<HHmmss>.mat          the ePsych file under its own name
│                                        (<earliest file>_stitched.mat for a stitched session)
├─ session_manifest.json                 where each file came from, its size and checksums, the copy
└─ session_copy_robocopy.log             robocopy's log
```

Copying and the scheduled copy use robocopy, PowerShell and the Task Scheduler, so they run on Windows only ([Platforms](Platforms)). A [scheduled copy](Copy-Tab#scheduled-copy) keeps its own files in `%LOCALAPPDATA%\ephys_analysis\copy_schedule`:

| File | Contents |
| --- | --- |
| `schedule.json` | the settings |
| `copy_schedule.log` | every run's log, appended (the previous 5 MB in `copy_schedule.1.log`) |
| `last_run.json` | the last run: when, and what it did with each session |
| `matlab.log` | MATLAB's own output of the last run |
| `task.xml`, `startup.m` | the task definition as created, and the empty startup file MATLAB runs there instead of yours |

While a copy batch is in flight (from the app, a script or a scheduled run), its engine keeps a job folder in `%LOCALAPPDATA%\ephys_analysis\copy_jobs`, removed when the batch ends; it is how two copies see each other and never write one session at once. The fields of `session_manifest.json` are in [File formats](File-Formats#copied-session-folder), those of `schedule.json` and `last_run.json` in [CopySchedule](API-CopySchedule#files).
