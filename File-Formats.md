Every file the pipeline reads or writes, with its path, its writer and its schema. For a user-level view of what lands where, see [Output files](Output-Files).

JSON is written through `writeJsonFile`: pretty-printed, to a temporary file, then renamed, so a reader never sees half a file. `NaN` and `Inf` are written as `null` except where a schema says they are the strings `"NaN"` / `"Inf"`. MATLAB's `jsonencode` unwraps single-element arrays, so a one-element list is written as a scalar (`"files": "info.rhd"`, `"manual_artifacts": [t0, t1]`); the readers handle both.

## Folder layout

```text
<recording folder>/                      never modified except for the manifest
├─ *.rhd                                 Intan traditional, or
├─ info.rhd + amplifier.dat + ...        Intan one-file-per-signal, or
├─ info.rhd + amp-<native>.dat ...       Intan one-file-per-channel, or
├─ recording.json + <data>.bin           the universal binary format
└─ <Name>_manifest.json                  dataset manifest

<output folder>/                         = <OutputRoot>/<Name>, or the recording folder
├─ <Name>_events.mat                     digital-line cache
├─ <Name>_behavior.mat                   Epsych2 session + trial pairing
├─ <Name>_artifacts.json                 artifact-interval cache
├─ <Name>_extract_<TYPE>.mat             derived signals (or one <Name>_extract.mat)
├─ <Name>_spikes.mat                     detected spikes and sorted units
├─ <Name>_chronux.mat                    Chronux export
├─ <Name>_fieldtrip.mat                  FieldTrip export
├─ <Name>.bin + <Name>.json              the .bin engine only
└─ kilosort4/
   ├─ si_config.json, run_si_ks4.py      SpikeInterface engine: config + the driver used
   ├─ ks4_run.log, ks4_status.json       output and final state
   ├─ si/sorter_output/                  phy output (wiped and rewritten on every run)
   ├─ settings.json, run_ks4.py          .bin engine instead
   └─ <probe>_excluded.json              .bin engine: derived probe without excluded sites

<probe folder>/                          pipeline/probes by default
├─ <probe>.json                          Kilosort4 probe map
└─ <probe>.ks4.json                      its Kilosort4 parameters

<anywhere>/
├─ <config>.json                         pipeline config
└─ <script>.m                            generated script
```

The Signals, Spikes and Export steps can each redirect their files with their section's `OutputDir`.

## `recording.json`

Written by `BinaryReader.writeDescriptor`, read by `BinaryReader` and, for sorting, by `run_si_ks4.py` through `read_binary`. The data file is **channel-major per sample** (all channels of sample 1, then sample 2, …), the same layout `EphysDataset.toBin` writes.

```json
{
  "schema":        "ephys-recording/1",
  "name":          "SUBJ-ID-1255_260908_103949",
  "data_file":     "SUBJ-ID-1255_260908_103949.bin",
  "dtype":         "int16",
  "n_chan":        64,
  "fs":            30000,
  "n_samples":     18000000,
  "byte_order":    "little-endian",
  "gain_to_uV":    0.195,
  "offset":        0,
  "channel_names": ["ch1", "ch2"],
  "native_names":  ["A-000", "A-001"],
  "dig_in_names":  ["InTrial"],
  "dig_in_file":   "digitalin.dat",
  "events":        {"InTrial": [[1.0, 2.0]]},
  "acq_date":      "2026-09-08 10:39:49",
  "source":        {}
}
```

| Field | Required | Notes |
| --- | --- | --- |
| `schema` | yes | must be exactly `"ephys-recording/1"`; this is what marks the folder as a recording |
| `data_file`, `dtype`, `n_chan`, `fs` | yes | `dtype`: `int16`, `uint16`, `int32`, `uint32`, `single`/`float32`, `double`/`float64` |
| `n_samples` | no | otherwise from the file size |
| `byte_order` | no | default little-endian |
| `gain_to_uV`, `offset` | no | µV = `(raw − offset) × gain_to_uV`; defaults 1 and 0 |
| `name`, `channel_names`, `native_names`, `dig_in_names` | no | defaults: the folder leaf, `ch1`…`chN`, the channel names, none |
| `dig_in_file` | no | one `uint16` per sample, bit *k* = line *k*. **Takes precedence over `events`** |
| `events` | no | `{"line": [[t_on, t_off], …]}` seconds, `t = row/Fs` |
| `acq_date`, `source` | no | acquisition time; free-form provenance |

`RecordingFormat` is `"binary"` and the manifest's `reader` is `"binary"`. In `si_config.json`, such a recording's `files` are `["recording.json", <data_file>]`.

## Dataset manifest

Path: `<recording folder>/<Name>_manifest.json`. Written by `EphysDataset.writeManifest` (on scan, and whenever the GUI changes an association), read by `applyManifest`.

```text
{
  "schema":           "intan-dataset-manifest/2",
  "name":             <dataset Name>,
  "folder":           <recording folder>,
  "recording_format": "traditional" | "one-file-per-signal" | "one-file-per-channel" | "binary" | "unknown",
  "reader":           "intan" | "binary",
  "updated":          "yyyy-MM-dd HH:mm:ss",
  "metadata": { "fs", "num_channels", "duration_s", "num_files", "acq_date", "files" },
  "probe":    { "file", "num_channels", "num_shanks", "depth_um", "notes" },
  "exclude_channels": "5,17-18",
  "manual_artifacts": [[t0, t1], ...],
  "bin":      { "file", "exists" },
  "kilosort": { "has_results", "results_dir", "num_units", "state" },
  "sorting":  { "results_dir", "source": "auto"|"manual", "curated", "num_units", "updated" },
  "behavior": { "file", "subject", "start_time", "n_trials",
                "pairing": [] | { "status": "unreviewed"|"approved",
                                  "cut_trials": [fromStart, fromEnd],
                                  "cut_intervals": [fromStart, fromEnd],
                                  "fingerprint", "trial_line", "summary", "updated" } },
  "engine":   "spikeinterface",
  "preprocessing": { <the dataset's SIConfig fields> }
}
```

- `applyManifest` restores `ProbeFile` (when the file exists), `ExcludeChannels`, `ManualArtifacts`, a `"manual"` `sorting.results_dir` (while its `params.py` exists), `BehaviorFile` (when it exists) and `behavior.pairing` → `TrialPairing`. Header metadata is always re-read.
- `preprocessing` records the SpikeInterface settings a run used, but is **not** restored: those settings belong to the config.
- `sorting` is the association used by every consumer. `kilosort` is the tracker's view of the latest run; its `state` is the fallback `"done"` whenever results exist, so read `kilosort4/ks4_status.json` for the real state.
- With no pairing recorded, `"pairing"` is written as `[]`.

## Pipeline config JSON

Written by `EphysPipelineConfig.save`. Every field is listed on [Pipeline configs](Pipeline-Configs#every-section-and-field).

```text
{
  "schema":      "ephys-pipeline-config",
  "version":     1,
  "name":        <string>,
  "description": <string>,
  "Project":   { "Root", "OutputRoot", "Selection", "Datasets", "NamePattern", "TokenColumns" },
  "Parallel":  { "Enabled", "MaxWorkers" },
  "Probe":     { "DefaultProbeFile", "WriteDefaultToManifest" },
  "Behavior":  { "Enabled", "SearchDirs", "Match", "MaxStartOffsetMin", "Overwrite", "WriteFile",
                 "PairTrials", "TrialLine" },
  "Artifacts": { "Enabled", "Method", "Threshold", "RmsWindowMs", "MergeGapMs", "MinChannels", "PadMs",
                 "Filter", "FilterType", "FilterCutoff", "FilterOrder",
                 "ApplyToSorting", "ApplyToSpikes", "CacheIntervals" },
  "Sorting":   { "Enabled", "PythonExe", "CondaEnv", "Execution", "DryRun", "SkipExisting",
                 "SI": {...}, "KS4": {...}, "KS4ExtraJSON" },
  "Signals":   { "Enabled", "OutputDir", "Suffix", "SeparateFiles", ... , "ExcludeHandling" },
  "Spikes":    { "Enabled", "Source", ... , "Groups", "IncludeNoise", "Templates", ... },
  "Export":    { "Enabled", "Formats", "Signals", "IncludeUnits", "IncludeDetected", "IncludeEvents",
                 "Groups", "Validate", "OutputDir", "MatVersion", "Overwrite" }
}
```

`Inf` and `NaN` are written as `"Inf"` / `"NaN"`; empty lists as `[]`; `KS4` holds one typed value per Kilosort4 parameter, with `[]` for "use Kilosort4's default". Any other `schema` or `version` raises `EphysPipelineConfig:BadSchema`. Unknown fields are dropped and listed in `LoadWarnings`.

## `<Name>_artifacts.json`

Written by the `artifacts` step when `Artifacts.CacheIntervals` **and** `Artifacts.Enabled` are on (a manual-only run writes nothing).

```json
{ "schema": "ephys-artifacts/1", "dataset": "<Name>", "fingerprint": "...",
  "intervals": [[0.5, 0.62]], "nIntervals": 1, "created": "2026-09-17 13:22:41" }
```

The fingerprint covers the artifact settings, the manual periods, the recording's file list and its sample count. A cache whose fingerprint differs is recomputed.

## `<Name>_events.mat`

Written by `EphysDataset.digitalEvents` with a plain `save`. One variable, `digitalEvents`, with:

| Field | Contents |
| --- | --- |
| `events` | one field per line, `[k x 2]` onset/offset seconds of the **high runs** (polarity is applied later) |
| `Fs`, `nSamples` | the recording rate and length |
| `digInNames` | the line names |
| `fingerprint` | the files, sample count and label field the cache was built from |

Delete it to force a re-read, or call `digitalEvents(Refresh=true)`.

## Kilosort4 probe map

```json
{ "notes": "optional", "chanMap": [0, 1, 2, 3], "xc": [0, 0, 0, 0],
  "yc": [0, 20, 40, 60], "kcoords": [0, 0, 0, 0], "n_chan": 4 }
```

`chanMap` is **0-based**: site *k* is recording channel `chanMap(k)+1`. `xc`/`yc` are µm, `kcoords` the shank per site (all zeros when absent). Channel-count checks use `max(n_chan, numel(chanMap))`. The Probe tab edits `notes` in place, leaving the rest of the file's formatting alone.

## `<probe>.ks4.json` — Kilosort4 parameters for a probe

Next to the probe map. Written by `EphysPipelineConfig.writeKS4Params`, read by `ks4ForProbe`.

```json
{
  "schema":      "ephys-ks4-params/1",
  "probe":       "H64LP_4x16lin_probemap.json",
  "description": "Good defaults derived from the probe layout ...",
  "KS4": { "nblocks": 0, "dmin": 10, "dminx": 17.32, "nearest_chans": 10,
           "nearest_templates": 58, "min_template_size": 15, "x_centers": 4 },
  "reasons": { "nblocks": "64 sites, at most 64: drift estimates are unreliable ..." }
}
```

`schema` is required. `KS4` may hold any subset of the Kilosort4 parameters, named as in `kilosortParamSpec`; `[]` or `null` means "blank" (Kilosort4's own default) and `"Inf"` is `Inf`. Unknown names are refused. `probe`, `description` and `reasons` are informational. These files are not listed as probes in the GUI.

## `<Name>.json` — `.bin` sidecar

Written next to a `.bin` by `EphysDataset.toBin` (not by Kilosort4, which ignores it). `runKilosort` reads `n_chan_bin` and `fs` from it; `DatasetTracker` reads `n_chan_bin`, `fs`, `n_samples` and `source_folder`.

| Field | Contents |
| --- | --- |
| `n_chan_bin`, `fs`, `dtype`, `n_samples`, `byte_order`, `scale`, `offset` | what was written |
| `bin_file`, `source_folder` | paths |
| `manual_artifacts`, `n_manual_blanked` | the periods zeroed and how many samples |
| `auto_artifacts` | the detector settings used and what it flagged |
| `created` | timestamp |

## `si_config.json`

Path `<kilosort4>/si_config.json`, written by `runSpikeInterface`, consumed by `run_si_ks4.py`. Paths use forward slashes.

```text
{
  "schema":           "intan-si-ks4/1",
  "folder":           <recording folder>,
  "recording_format": <RecordingFormat>,
  "files":            [<the recording's files>],
  "fs":               <Hz>,
  "n_chan":           <amplifier channels>,
  "recording":        <the reader's siRecordingSpec()>,
  "probe":            <absolute probe .json path>,
  "exclude_channels": [<0-based positions>],
  "results_dir":      <kilosort4>/si,
  "status_path":      <kilosort4>/ks4_status.json,
  "log_path":         <kilosort4>/ks4_run.log,
  "preprocessing": {
    "filter":              { "enabled", "freq_min", "freq_max" },
    "common_reference":    { "enabled", "operator" },
    "detect_bad_channels": { "enabled", "method", "action" },
    "silence_periods":     { "enabled", "periods_s": [[t0, t1], ...] }
  },
  "ks4": { <Kilosort4 settings> }
}
```

- `recording` is `{"reader": "intan", "folder", "recording_format", "files"}` or `{"reader": "binary", "file", "dtype", "n_chan", "fs", "gain_to_uV", "offset", ...}`.
- `silence_periods.periods_s` is the merged manual + automatic list in recording seconds: this file is the record of what a run actually silenced.
- `do_CAR: false` is added to `ks4` when the common reference is enabled and `do_CAR` was not set explicitly.

This file is written with a plain write, not atomically.

## `settings.json`

Path `<ResultsDir>/settings.json`. Fields: `n_chan_bin`, `fs`, `data_dtype` (the dataset's `Dtype`), `filename` (the `.bin`), `probe` (the map, or the derived `<probe>_excluded.json` when channels are excluded), `results_dir`, plus any extra settings. Also written non-atomically.

## `ks4_status.json`

Written by whichever driver ran, in the run folder. A stale file is deleted before each launch.

| Engine | Success | Failure |
| --- | --- | --- |
| SpikeInterface | `{"state":"done","num_units":N,"bad_channels":[...],"dropped_params":[...]}` | `{"state":"error","message":"...","traceback":"..."}` |
| `.bin` | `{"state":"done"}` | `{"state":"error","message":"...","traceback":"..."}` |

## Kilosort4 / phy output

Read by `EphysDataset.readPhyUnits` from the folder holding `params.py`:

- required: `spike_times.npy`, `spike_clusters.npy`;
- optional: `amplitudes.npy`, `templates.npy`, `spike_templates.npy`, `channel_map.npy`, `channel_shanks.npy`, `channel_positions.npy`, `whitening_mat_inv.npy`, `cluster_group.tsv` (phy's curated labels, preferred) or `cluster_KSLabel.tsv`, `cluster_Amplitude.tsv`, `cluster_ContamPct.tsv`;
- the sample rate comes from `params.py`; without it the call errors unless `FsFallback` is given.

`.npy` files are read with the repository's own `readNPY` and written with `writeNPY`; no toolbox is needed.

### `cluster_notes.tsv`

Written by `EphysDataset.writeUnitNotes` (the Review tab's Notes column) and by phy, whose custom cluster labels use the same format. Read into `units.notes`.

```text
cluster_id<TAB>notes
17<TAB>possibly two cells
42<TAB>clear refractory period; drifts after 40 min
```

One row per cluster with a note, sorted by id. Tabs and line breaks inside a note become spaces; an empty note removes its row. In phy, name the cluster label `notes` to edit the same text.

## Derived signals

`<Name>_extract_<TYPE>.mat`, written by `EphysDataset.toMat` (the Signals step). With `SeparateFiles` (the default) there is one file per signal type, each holding only its own signal; otherwise one `<Name>_extract.mat` holds them all.

| Variable | Contents |
| --- | --- |
| `Y` | struct with `LFP`, `MUA`, `SPIKE` (`single`, `[nSamples x nChannels]`, µV) and `AUX` (volts). Types not computed are `single([])` |
| `events` | one field per digital line, `[k x 2]` `[t_on t_off]` seconds, with polarity applied (`info.invertedLines` lists the inverted ones) |
| `info` | `RHDroot`, `filenames`, `recordingFormat`, `labels`, `origFs`, `invertedLines`, `importOptions`, and one struct per signal: `Fs`, its filter settings and description, and `time`. `info.AUX` also carries `labels` and `units` (`"volts"`) |
| `conversion` | `tool`, `created`, `dataset`, `sourceFolder`, `recordingFormat`, `matFileVersion`, `matlabVersion` |

## Spikes

`<Name>_spikes.mat`, written by `EphysDataset.spikesToMat` (the Spikes step). The file is rewritten as a whole; a source that was not requested is `[]`.

| Variable | Contents |
| --- | --- |
| `detected` | `ts` `{1 x nChan}` spike times (s, `(index−1)/Fs`); `wf` `{1 x nChan}` `[nSpikes x nWin]` µV or `[]`; `info` (the `detectSpikes` info for the kept events); `channels` (1-based); `channelNames`; `detection` (the options used, the artifact intervals applied, `nRejectedArtifact` per channel) |
| `units` | the `readSortedUnits` struct: `unitId`, `label`, `class`, `group`, `notes`, `subject`, `recordingStart`, `datasetKey`, `channel`, `channelName`, `ksChannel`, `shank`, `peakX`, `peakY`, `x`, `y`, `nSpikes`, `samples`, `times`, `amplitude`, `contamPct`, `templateWaveform`, `templateTimeMs`, plus `fs`, `resultsDir`, `engine`, `groupSource`, `curated`, `channelMap`, `channelMapSource` |
| `conversion` | provenance |

## Behavior

`<Name>_behavior.mat`, written by `EphysDataset.behaviorToMat` (the behavior step). The only output that carries behavior data.

| Variable | Contents |
| --- | --- |
| `behavior` | `trials` (table, one row per trial), `info` (the Epsych2 `Info`), `meta`, `file`, `subject`, `startTime`, `nTrials`, `pairing` (`[]` when trials were not paired) |
| `conversion` | `tool`, `created`, `dataset`, `sourceFolder`, `behaviorFile` |

With a pairing, `behavior.trials` also has:

| Column | Contents |
| --- | --- |
| `TrialInterval` | index into the trial line's intervals (`NaN` when cut or unpaired) |
| `TrialOnset`, `TrialOffset` | seconds on the recording clock (`t = row/Fs`) |
| `TrialOnsetSample`, `TrialOffsetSample` | 1-based rows at the recording rate |
| `TrialOnsetSample_<SIG>`, `TrialOffsetSample_<SIG>` | `round(t × Fs_SIG)` per enabled derived signal |
| `PairingFlag` | `"ok"`, `"partial"`, `"cut"`, `"unpaired"` |
| `TrialEvents`, `TrialEventSamples` | per trial, the other lines' overlapping intervals in seconds and rows |

`behavior.pairing` holds `status`, `trialLine`, `invertedLines`, `Fs`, `nSamples`, `signalFs`, `nTrials`, `nIntervals`, `nPaired`, `cutTrials`, `cutIntervals`, `countMismatch`, `warnings`, `partialIntervals`, `unpairedTrials`, `unpairedIntervals`, `fingerprint`, `summary` and `conventions`.

## Chronux export

`<Name>_chronux.mat`, written by `EphysDataset.exportChronux`. Everything is in the shapes Chronux takes; no Chronux function is called to produce it.

| Variable | Contents |
| --- | --- |
| `LFP`, `MUA`, `SPIKE`, `AUX` | per exported signal: `data` `[nSamples x nChan]` double (µV; volts for AUX), `params` (Chronux params with that signal's `Fs`), `t` (`(k−1)/Fs`), `labels`, `info` |
| `sp` | `1 x nUnits` struct array with field `times` — the `mtspectrumpt` input — or `[]` |
| `spDetected` | the same for threshold detections, one element per channel, or `[]` |
| `units`, `detected` | the source structs (`units` in the same order as `sp`), or `[]` |
| `events` | digital lines → `[k x 2]` seconds |
| `export` | `tool`, `created`, `dataset`, `sourceFolder`, `sources`, `signals`, `nUnits`, `nDetectedChannels`, `timeConventions` |

## FieldTrip export

`<Name>_fieldtrip.mat`, written by `EphysDataset.exportFieldTrip` from structures built by `FieldTripExport`.

| Variable | Contents |
| --- | --- |
| `data_LFP`, `data_MUA`, `data_SPIKE`, `data_AUX` | `ft_datatype_raw`: one trial spanning the signal, `trial{1}` `[nChan x N]`, `time{1}` = `(k−1)/Fs`, `hdr` (with `TimeStampPerSample` = `origFs/Fs` and `orig`), `cfg.event` at that signal's rate. Signals that were not exported are simply absent |
| `spike` | `ft_datatype_spike`: `label` = unit labels, `timestamp{u}` = 0-based recording samples, `hdr.Fs` = the sorting rate, `TimeStampPerSample` = 1. `[]` when units were not exported |
| `spikeDetected` | the same, one "unit" per detected channel, or `[]` |
| `event` | event struct array at the recording rate: `type` (line name), `sample` (`round(t_on × Fs)`), `value`, `offset`, `duration` |
| `export` | `tool`, `created`, `dataset`, `sourceFolder`, `sources`, `signals`, `nUnits`, `nEvents`, `eventFs`, `fieldtripOnPath`, `validation` |

## Copied session folder

`copySessions` (the [Copy tab](Copy-Tab)) writes two files into each copied session folder: `session_copy_robocopy.log`, robocopy's log, and `session_manifest.json`:

| Field | Contents |
| --- | --- |
| `manifestVersion` | 2 |
| `subject`, `pairingStatus` | the subject, and `paired` \| `stitched` \| `intan_only` \| `epsych_only` |
| `deltaT_s` | ePsych start − Intan start, in seconds (negative: behavior started first) |
| `intan` | `sourceDir`, `destDir`, `time` (ISO 8601, from the folder name), `files` |
| `epsych` | `sourceFile`, `destFile`, `time`, `files`. For a stitched session `sourceFile` is empty and `stitch` has `file`, `sizeBytes`, `nTrials`, `sha256` and `parts`, one per source file: `source`, `name`, `sizeBytes`, `sourceSizeBytes`, `nTrials`, `sha256Source` |
| `copy` | `status`, `message`, `verify`, `ifExists`, `numFiles`, `totalBytes`, `filesAlreadyPresent`, `startedAt`, `finishedAt`, `host`, `user`, `robocopyLog` |
| `tool` | `name` (`copySessions`), `version`, `gitCommit` |

Each entry of `files` has `relativePath`, `source`, `destination`, `sizeBytes` (as listed when the copy was planned), `sourceSizeBytes` and `destSizeBytes` (as checked after the copy), and `sha256Source` and `sha256Destination` (with `Verify="hash"`; empty otherwise). A folder that already holds a complete copy keeps its manifest: a later copy that finds it `already_present` does not replace it.

## Scheduled copy

[`CopySchedule`](API-CopySchedule) keeps two JSON files in `%LOCALAPPDATA%\ephys_analysis\copy_schedule`.

`schedule.json` holds the settings: `Subjects`, `EpsychRoot`, `IntanRoot`, `DestRoot`, `MaxLeadMin`, `MaxLagMin`, `MarginSec`, `MinDurationMin`, `Verify`, `IfExists`, `IncludeUnpaired`, `EveryMin`, `LookBackDays`, `QuietMin`, `RunWhen` (see [CopySchedule](API-CopySchedule#settings)). When it is saved, `Start` (the first run), `Code` (the pipeline folder the task runs), `Matlab` (the MATLAB it starts), `Saved` and `SavedBy` are filled in. A single subject comes back from JSON as a string rather than a list; `CopySchedule.normalize` turns it back.

`last_run.json` describes the last run. It is written when the run starts and again when it ends:

| Field | Contents |
| --- | --- |
| `State` | `running` while the run is under way; then `done`, or `failed` when a session failed or the run could not do its work |
| `Started`, `Finished` | local times, `yyyy-MM-ddTHH:mm:ss` |
| `Host`, `User`, `Pid` | where the run happened |
| `Days` | the first and last day searched, `yyyy-MM-dd` |
| `Errors` | what stopped a subject or the whole run (a destination or source that is not there) |
| `Sessions` | one entry per session found: `Subject`, `Session` (its folder name), `DestDir`, `Status` (one of `CopySchedule.Statuses`), `Message` |

A `last_run.json` that still says `running` after the task has stopped belongs to a run that was killed; `matlab.log` next to it has MATLAB's own output of that run.

## Which writes are atomic

| Written atomically (temp file + rename) | Written directly |
| --- | --- |
| every `.mat` output (`toMat`, `spikesToMat`, `behaviorToMat`, `exportChronux`, `exportFieldTrip`) via `EphysDataset.saveAtomically` | `si_config.json`, `settings.json`, `<probe>_excluded.json`, the `.bin` sidecar |
| the dataset manifest, the artifact cache, probe parameter files and configs via `writeJsonFile` | `<Name>_events.mat`, generated scripts, and everything Python writes (`ks4_status.json`, `ks4_run.log`, the sorter output) |
| `session_manifest.json`, and the scheduled copy's `schedule.json` and `last_run.json`, via `writeJsonFile` | the scheduled copy's `copy_schedule.log`, one line appended at a time |
