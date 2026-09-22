Every file the pipeline reads or writes, with its path, its writer and its schema. For a user-level view of what lands where, see [Output files](Output-Files).

JSON is written through `writeJsonFile`: pretty-printed, to a temporary file, then renamed, so a reader never sees half a file. `NaN` and `Inf` are written as `null` except where a schema says they are the strings `"NaN"` / `"Inf"`. MATLAB's `jsonencode` unwraps single-element arrays, so a one-element list is written as a scalar (`"files": "info.rhd"`, `"manual_artifacts": [t0, t1]`); the readers handle both.

## Folder layout

```text
<recording folder>/                      recording files are never modified
├─ *.rhd                                 Intan traditional, or
├─ info.rhd + amplifier.dat + ...        Intan one-file-per-signal, or
├─ info.rhd + amp-<native>.dat ...       Intan one-file-per-channel, or
├─ recording.json + <data>.bin           the universal binary format, or
├─ Record Node <id>/                     an Open Ephys GUI session (the session folder is the dataset)
├─ <part name>/openephys-part.json       Open Ephys "separate" mode: one part folder per recording
├─ <session>.mat, or <first>_stitched.mat   the Epsych2 session the Copy tab put here
├─ session_manifest.json                 where the Copy tab copied the session from
├─ session_copy_robocopy.log             the copy engine's robocopy log
├─ <Name>_manifest.json                  dataset manifest
└─ <Name>_cleanup.json                   what the Clean up tab removed

<output folder>/                         = <OutputRoot>/<Name>, or the recording folder
├─ <Name>_events.mat                     digital-line cache
├─ <Name>_behavior.mat                   Epsych2 session + trial pairing
├─ <Name>_artifacts.json                 artifact-interval cache
├─ <Name>_extract_<TYPE>.mat             derived signals (or one <Name>_extract.mat)
├─ <Name>_spikes.mat                     detected spikes and sorted units
├─ <Name>_chronux.mat                    Chronux export
├─ <Name>_fieldtrip.mat                  FieldTrip export
├─ <Name>_epochs.mat                     event-organized (epoch) export
├─ <Name>.bin + <Name>.json              the native Kilosort4 engine only
├─ analysis/                             analysis figures (default Export.Folder of an analysis config)
└─ kilosort4/
   ├─ si_config.json, run_si_ks4.py      SpikeInterface engine: config + the driver used
   ├─ ks4_run.log, ks4_status.json       output and final state
   ├─ ks4_exit.txt                       background runs: the process has exited
   ├─ si/sorter_output/                  phy output (wiped and rewritten on every run)
   ├─ settings.json, run_ks4.py          native engine instead (deletes si/ first)
   └─ <probe>_excluded.json              native engine: derived probe without excluded sites

<OutputRoot>/analysis/                   analysis reports (default Report.Folder)

<probe folder>/                          pipeline/probes by default
├─ <probe>.json                          Kilosort4 probe map
└─ <probe>.ks4.json                      its Kilosort4 parameters

<anywhere>/
├─ <config>.json                         pipeline config, or analysis config
└─ <script>.m                            generated script
```

The Signals, Spikes and Export steps can each redirect their files with their section's `OutputDir`. Besides its manifest, the pipeline writes into a recording folder only the Open Ephys part folders (in `"separate"` mode); the Copy tab and the Clean up tab write their own records there.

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
| `channel_numbers` | no | each channel's 0-based hardware number (what a probe `chanMap` refers to); default `0..n_chan-1` |
| `dig_in_file` | no | one `uint16` per sample, bit *k* = line *k*. **Takes precedence over `events`** |
| `events` | no | `{"line": [[t_on, t_off], …]}` seconds, `t = row/Fs` |
| `acq_date`, `source` | no | acquisition time; free-form provenance |

`RecordingFormat` is `"binary"` and the manifest's `reader` is `"binary"`. In `si_config.json`, such a recording's `files` are `["recording.json", <data_file>]`.

## Open Ephys GUI sessions

Read by `OpenEphysReader`, never modified. The session folder (named by the GUI from its prepend text, start time and append text) is the dataset and holds one folder per Record Node:

```text
SUBJ01_2026-09-17_10-30-00/                  the session folder = the dataset
└─ Record Node 101/
   │  -- Binary (the GUI default) --
   ├─ settings.xml                           signal chain (settings_<E>.xml for later experiments)
   └─ experiment1/recording1/
      ├─ structure.oebin                     JSON: streams (sample_rate, channels with bit_volts and type),
      │                                      event channels (initial_state)
      ├─ sync_messages.txt                   "Software Time (...): <ms since 1970 UTC>", start samples
      ├─ continuous/<proc>-<id>.<stream>/    continuous.dat (int16, channels interleaved),
      │                                      sample_numbers.npy, timestamps.npy
      └─ events/<proc>-<id>.<stream>/TTL/    states.npy (+/- line), sample_numbers.npy,
                                             timestamps.npy, full_words.npy
   │  -- Open Ephys format --
   ├─ <proc>_<stream>_<channel>[_<E>].continuous   1024-byte text header, then 2070-byte records:
   │                                         int64 first sample, uint16 1024, uint16 recording,
   │                                         1024 big-endian int16, 10-byte marker
   ├─ <proc>_<stream>[_<E>].events           1024-byte header, then 16-byte TTL records
   ├─ messages[_<E>].events                  "<ms>, Software Time (...)" per recording
   │  (GUI 0.4 / 0.5: <proc>_<channel>[_<E>].continuous and all_channels[_<E>].events)
   │  -- NWB 2 --
   └─ experiment<E>.nwb                      /acquisition/<proc>-<id>.<stream>: data [samples x channels],
                                             sync, channel_conversion, channel_type; <...>.TTL; sync_messages
```

`RecordingFormat` is `"openephys-binary"`, `"openephys-legacy"` or `"openephys-nwb"`; the manifest's `reader` is `"openephys"`. Experiment 1 files have no suffix; experiment *E* > 1 adds `_<E>` (Open Ephys format) or has its own `experiment<E>` folder or file.

**Part folders.** With `Acquisition.OpenEphys.Recordings = "separate"`, the scan represents each recording of a multi-recording session by a part folder inside the session folder, named from the recording's own start time and holding `openephys-part.json`:

```json
{ "schema": "openephys-part/1", "record_node": "101", "experiment": 1, "recording": 2 }
```

A part folder is a dataset like any other: its manifest and (without an output root) its outputs are written into it, and its `Files` start with `..`. The scan creates missing part folders and warns (`OpenEphysReader:PartFolder`) when the session is read-only. The other modes ignore part folders.

## Dataset manifest

Path: `<recording folder>/<Name>_manifest.json`. Written by `EphysDataset.writeManifest` (on scan, and whenever the GUI changes an association), read by `applyManifest`.

```text
{
  "schema":           "intan-dataset-manifest/2",
  "name":             <dataset Name>,
  "folder":           <recording folder>,
  "recording_format": "traditional" | "one-file-per-signal" | "one-file-per-channel" | "binary" |
                      "openephys-binary" | "openephys-legacy" | "openephys-nwb" | "unknown",
  "reader":           "intan" | "binary" | "openephys",
  "updated":          "yyyy-MM-dd HH:mm:ss",
  "metadata": { "fs", "num_channels", "duration_s", "num_files", "acq_date", "files" },
  "probe":    { "file", "num_channels", "num_shanks", "depth_um", "notes" },
  "exclude_channels": "5,17-18",
  "manual_artifacts": [[t0, t1], ...],
  "bin":      { "file", "exists" },
  "kilosort": { "has_results", "results_dir", "num_units", "state" },
  "sorting":  { "results_dir", "source": "auto"|"manual", "curated", "num_units", "updated" },
  "behavior": { "file", "subject", "start_time", "n_trials",
                "pairing": [] | { "status": "unreviewed"|"approved", "auto_approved": true|false,
                                  "cut_trials": [fromStart, fromEnd],
                                  "cut_intervals": [fromStart, fromEnd],
                                  "fingerprint", "trial_line", "summary", "updated" } },
  "engine":   "spikeinterface" | "kilosort" | "",
  "preprocessing": { <the dataset's SIConfig fields> }
}
```

- `applyManifest` restores `ProbeFile` (when the file exists), `ExcludeChannels`, `ManualArtifacts`, a `"manual"` `sorting.results_dir` (while its `params.py` exists), `BehaviorFile` (when it exists) and `behavior.pairing` → `TrialPairing`. Header metadata is always re-read. A scan then associates the one Epsych2 file in the recording folder when no behavior file is set (`associateFolderBehavior`).
- `auto_approved` is true when `autoApproveTrialPairing` (`Behavior.AutoApprove`) approved the pairing rather than a review.
- `engine` is the engine of the sort on disk: `"spikeinterface"` when `kilosort4/si/sorter_output/params.py` exists, `"kilosort"` (native) when `kilosort4/params.py` does, else `""`.
- `preprocessing` records the dataset's SpikeInterface settings (only the SpikeInterface engine applies them), but is **not** restored: those settings belong to the config.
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
  "Project":   { "Root", "Recursive", "OutputRoot", "Selection", "Datasets", "NamePattern", "TokenColumns" },
  "Acquisition": { "OpenEphys": { "Recordings", "RecordNode", "Stream" } },
  "Parallel":  { "Enabled", "MaxWorkers" },
  "Probe":     { "DefaultProbeFile", "WriteDefaultToManifest" },
  "Behavior":  { "Enabled", "SearchDirs", "Match", "MaxStartOffsetMin", "Overwrite", "WriteFile",
                 "PairTrials", "AutoApprove", "TrialLine" },
  "Artifacts": { "Enabled", "Method", "Threshold", "RmsWindowMs", "MergeGapMs", "MinChannels", "PadMs",
                 "Filter", "FilterType", "FilterCutoff", "FilterOrder",
                 "ApplyToSorting", "ApplyToSpikes", "CacheIntervals" },
  "Sorting":   { "Enabled", "Engine", "PythonExe", "CondaEnv", "Execution", "MaxConcurrent", "Devices",
                 "DryRun", "SkipExisting",
                 "SI": {...}, "KS4": {...}, "KS4ExtraJSON" },
  "Signals":   { "Enabled", "OutputDir", "Suffix", "SeparateFiles", ... , "LabelField", "LineNames",
                 "InvertedLines", ... , "ExcludeHandling" },
  "Spikes":    { "Enabled", "Source", ... , "Groups", "IncludeNoise", "Templates", ... },
  "Export":    { "Enabled", "Formats", "Signals", "IncludeUnits", "IncludeDetected", "IncludeEvents",
                 "Groups", "Validate", "EpochSource", "EpochLine", "EpochWindow", "EpochOnsetRule",
                 "EpochIncomplete", "EpochNonFinite", "EpochSpikeTimeBase", "EpochClass",
                 "OutputDir", "MatVersion", "Overwrite" }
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
| `events` | one field per line, keyed by the line's **native** name, `[k x 2]` onset/offset seconds of the **high runs** (polarity is applied later) |
| `Fs`, `nSamples` | the recording rate and length |
| `digInNames`, `digInNativeNames` | the lines' custom and native names |
| `fingerprint` | the reader, the files and the sample count the cache was built from |

The lines are named (`LabelField`, `LineNames`) after loading, so renaming a line never invalidates the cache. Delete it to force a re-read, or call `digitalEvents(Refresh=true)`.

## Kilosort4 probe map

```json
{ "notes": "optional", "chanMap": [0, 1, 2, 3], "xc": [0, 0, 0, 0],
  "yc": [0, 20, 40, 60], "kcoords": [0, 0, 0, 0], "n_chan": 4 }
```

`chanMap` is **0-based** and refers to channel numbers: the SpikeInterface engine matches it to `ChannelNumbers` (hardware numbers, `A-012` → 12), while the native engine uses it as `.bin` rows (site *k* is row `chanMap(k)+1`). The two agree when the numbers run 0…n−1 without gaps. `xc`/`yc` are µm, `kcoords` the shank per site (all zeros when absent). Channel-count checks use `max(n_chan, numel(chanMap))`. The Probe tab edits `notes` in place, leaving the rest of the file's formatting alone.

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

- `recording` is the reader's `siRecordingSpec()`. Every spec has `channel_numbers` (the dataset's `ChannelNumbers`); the driver renames the channels to them, so the probe `chanMap` matches by number. Per reader:

  | `reader` | Fields |
  | --- | --- |
  | `"intan"` | `folder`, `recording_format`, `files` |
  | `"binary"` | `file`, `dtype`, `n_chan`, `fs`, `gain_to_uV`, `offset`, `byte_order`, `channel_names` |
  | `"openephys-binary"` | `fs`, `n_chan_stream`, `channel_indices` (0-based headstage positions), `gain_to_uV` (per channel), `parts` [{`file` (continuous.dat), `n_samples`}] |
  | `"openephys-legacy"` | as above, with `parts` [{`channel_files`, `first_record`, `n_records`, `n_samples`}] |
  | `"openephys-nwb"` | as above, with `parts` [{`file`, `dataset`, `row_start` (0-based), `n_samples`}] |

  The Open Ephys specs give the same rows as the MATLAB reader (stored samples, recordings end to end).
- `silence_periods.periods_s` is the merged manual + automatic list in recording seconds: this file is the record of what a run actually silenced.
- `do_CAR: false` is added to `ks4` when the common reference is enabled and `do_CAR` was not set explicitly.

This file is written with a plain write, not atomically.

## `settings.json`

The native engine's config (`runKilosort`). Path `<ResultsDir>/settings.json`. Fields: `n_chan_bin`, `fs`, `data_dtype` (the dataset's `Dtype`), `filename` (the `.bin`), `probe` (the map, or the derived `<probe>_excluded.json` when channels are excluded), `results_dir`, plus any extra settings. Also written non-atomically. A `torch_device` among the extra settings picks the GPU; the `--device` a run gets from `Sorting.Devices` overrides it. The device a run used is logged in `ks4_run.log` and in the manifest's `launchSorting` entry.

## `ks4_status.json`

Written by whichever driver ran, in the run folder. A stale file is deleted before each launch (`EphysDataset.launchSorting`).

| Engine | Success | Failure |
| --- | --- | --- |
| SpikeInterface | `{"state":"done","num_units":N,"bad_channels":[<channel numbers as strings>],"dropped_params":[...]}` | `{"state":"error","message":"...","traceback":"..."}` |
| native | `{"state":"done","num_units":N,"dropped_params":[...]}` | `{"state":"error","message":"...","traceback":"..."}` |

A run stopped from MATLAB (`EphysDataset.stopSortRun`, the app's **Stop runs...**) gets `{"state":"cancelled","message":"stopped by the user"}`, written by MATLAB after it has ended the run's processes.

## `ks4_exit.txt`

An empty file next to `ks4_status.json`, written by a background run's launcher once the Python process has exited, however it ended (`EphysDataset.SortExitMarker`). `stopSortRun` writes it too, since the launcher it ends never gets to. A run with this file but no status file failed before the driver could report: a missing Python or conda env, or a crash. `EphysDataset.sortRunState(statusFile)` reads the two together and returns `"running"`, `"done"` or `"error"`, so such a run frees its slot instead of looking "running" for ever. Deleted before each launch.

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
| `events` | one field per digital line, named by `LineNames` or else `labelField`, `[k x 2]` `[t_on t_off]` seconds, with polarity applied (`info.invertedLines` lists the inverted ones) |
| `info` | `recordingFolder`, `filenames`, `recordingFormat`, `labels`, `origFs`, `invertedLines`, `importOptions`, and one struct per signal: `Fs`, its filter settings and description, and `time`. `info.AUX` also carries `labels` and `units` (`"volts"`) |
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

`behavior.pairing` holds `status` (`"approved"` after a review, or automatically with `Behavior.AutoApprove`), `autoApproved`, `trialLine`, `invertedLines`, `Fs`, `nSamples`, `signalFs`, `nTrials`, `nIntervals`, `nPaired`, `cutTrials`, `cutIntervals`, `countMismatch`, `warnings`, `partialIntervals`, `unpairedTrials`, `unpairedIntervals`, `fingerprint`, `summary` and `conventions`.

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

## Epoch export

`<Name>_epochs.mat`, written by `EphysDataset.exportEpochs` (the Export step's `epochs` format): the same recorded samples and spike times as the other exports, cut into one epoch per event by `EphysDataset.eventEpochs`. Nothing is averaged, smoothed or resampled.

| Variable | Contents |
| --- | --- |
| `epochs` | `event` (source `"line"` / `"behavior"` / `"times"`, name, window, onsets / offsets / durations, recording range, what was dropped), `trials` (table, one row per epoch: `EpochIndex`, `EpochOnset`, `EpochOffset`, `EpochDuration`, `EpochComplete`, plus `EventIndex` or `BehaviorRow` and the behavior trial columns), `signals` (per signal: `data` `[nTime x nEpochs x nChan]`, `t` relative to the onset, `fs`, `labels`, `units`, `info`), `units` (per unit: `id`, `label`, `class`, `group`, `channel`, `times` `{1 x nEpochs}`, `counts`), `detected`, `spikes` (the stamping rule), `behavior`, `meta` |
| `export` | `tool`, `created`, `dataset`, `sources`, `signals`, `eventSource`, `eventName`, `window`, `nEpochs`, the policies applied and the time conventions |

Epoch *i* of a signal holds rows `base(i)+round(tPre·Fs) … base(i)+round(tPost·Fs)` with `base(i) = round(onset·Fs)` (`EpochOnsetRule = "event"`); samples outside the recording are `NaN` and that row's `EpochComplete` is false. A spike belongs to epoch *i* when `t > onset+tPre` and `t <= onset+tPost`, stamped by `epochs.spikes.timeBase` (`"onset"`: 0 at the event). `DatasetOutputs` finds the file as the `epochs` kind (`out.Epochs`).

## Copied session folder

`copySessions` (the [Copy tab](Copy-Tab)) writes two files into each copied session folder: `session_copy_robocopy.log`, robocopy's log, and `session_manifest.json`:

| Field | Contents |
| --- | --- |
| `manifestVersion` | 3 |
| `subject`, `pairingStatus` | the subject, and `paired` \| `stitched` \| `recording_only` \| `epsych_only` |
| `deltaT_s` | ePsych start − recording start, in seconds (negative: behavior started first) |
| `recording` | `reader` (`intan`, `openephys`, `binary`, or `""`: the reader that recognized the source folder), `sourceDir`, `destDir`, `time` (ISO 8601, from the folder name), `files` |
| `epsych` | `sourceFile`, `destFile`, `time`, `files`. For a stitched session `sourceFile` is empty, `destFile` is the local `<first file name>_stitched.mat` that `stitchEpsychSessions` wrote (the sources are never changed), and `stitch` has `file`, `sizeBytes`, `nTrials`, `sha256` and `parts`, one per source file: `source`, `name`, `sizeBytes`, `sourceSizeBytes`, `nTrials`, `sha256Source` |
| `copy` | `status`, `message`, `verify`, `ifExists`, `numFiles`, `totalBytes`, `filesAlreadyPresent`, `startedAt`, `finishedAt`, `host`, `user`, `robocopyLog` |
| `tool` | `name` (`copySessions`), `version`, `gitCommit` |

Each entry of `files` has `relativePath` (below the folder, e.g. `Record Node 101\experiment1\...` for Open Ephys), `source`, `destination`, `sizeBytes` (as listed when the copy was planned), `sourceSizeBytes` and `destSizeBytes` (as checked after the copy), and `sha256Source` and `sha256Destination` (with `Verify="hash"`; empty otherwise). A folder that already holds a complete copy keeps its manifest: a later copy that finds it `already_present` does not replace it. The Clean up tab reads `recording.files`: a local file listed there is a raw recording file with a known source.

The stitched Epsych2 file holds `Data` (one element per trial, plus `StitchPart` and `StitchPartTrial`; `TrialIndex` renumbered `1..N`) and `Info` (the earliest session's, plus `Info.Stitch.Parts`: `File`, `Name`, `Bytes`, `StartTime`, `NTrials`, each session's own `Info`), saved `-v7`.

## Clean-up record

Path `<recording folder>/<Name>_cleanup.json`. Written by `runLocalCleanup` (the app's [Clean up tab](Clean-Up-Tab)) in each dataset folder it removed files from; a later clean up appends a run.

```text
{
  "schema":  "ephys-local-cleanup/1",
  "dataset": <dataset Name>,
  "folder":  <recording folder>,
  "runs": [
    { "time": "yyyy-MM-dd HH:mm:ss", "host", "user", "bytesRemoved": <n>,
      "removed": [ { "file": <local path>, "category": "raw" | "sorter_copy" | "bin",
                     "bytes": <n>, "source": <source path of a raw file, else ""> }, ... ] }, ...
  ]
}
```

A raw file is removed only while its `source` holds a file of the same size, so the record says where to copy each one back from.

## Scheduled copy

[`CopySchedule`](API-CopySchedule) keeps two JSON files in `%LOCALAPPDATA%\ephys_analysis\copy_schedule`.

`schedule.json` holds the settings: `Subjects`, `EpsychRoot`, `RecordingRoots` (one or more roots of recording folders, Intan or Open Ephys), `DestRoot`, `MaxLeadMin`, `MaxLagMin`, `MarginSec`, `MinDurationMin`, `Verify`, `IfExists`, `IncludeUnpaired`, `EveryMin`, `LookBackDays`, `QuietMin`, `RunWhen` (see [CopySchedule](API-CopySchedule#settings)). When it is saved, `Start` (the first run), `Code` (the pipeline folder the task runs), `Matlab` (the MATLAB it starts), `Saved` and `SavedBy` are filled in. A single subject comes back from JSON as a string rather than a list; `CopySchedule.normalize` turns it back.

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

## Analysis config JSON

Written by `EphysAnalysisConfig.save` (the [Analysis app](Analysis-App)'s **File → Save config**); any name, e.g. `am_quicklook.json`. Schema `ephys-analysis-config`, version 1; `Inf` / `NaN` are written as the strings `"Inf"` / `"NaN"` and read back as numbers. Another schema or version raises `EphysAnalysisConfig:BadSchema`; unknown fields are dropped and listed in `LoadWarnings`.

| Key | Contents |
| --- | --- |
| `schema`, `version`, `name`, `description` | identification |
| `Source` | `Mode` (`"project"` / `"folders"`), `Root`, `OutputRoot`, `NamePattern`, `Recordings` (the Open Ephys recording mode), `Selection`, `Datasets`, `Folders` |
| `Defaults` | `EventRef`, `Window` (its `stop` is `[]` or an event reference), `Selection` |
| `Plots` | array of plots: `id`, `kind`, `enabled`, `title`, `source`, `units`, `channels`, `ref` / `window` / `selection` (`"default"` or an object), `bins`, `baseline`, `layout`, `withRaster`, `histStyle`, `maskAfterStop`, `param`, `seriesParam`, `value`, `order`, `metric`, `correlation`, `style` |
| `Export` | `Enabled`, `Formats`, `Folder`, `FilenamePattern`, `Dpi`, `FigureSizeCm`, `Overwrite` |
| `Report` | `Enabled`, `Format`, `Title`, `Folder`, `FileName`, `PerDataset`, `EmbedFormat`, `Dpi`, `IncludeSummary`, `IncludeParameters`, `IncludeConfig` |

Every field, its type and default: [Analysis configs](Analysis-Configs) and [API-EphysAnalysisConfig](API-EphysAnalysisConfig).

## Analysis figures and reports

Written by `EphysAnalysisRunner` (the Analysis app's Export tab, or a generated analysis script).

**Figures**: `<Export.Folder>/<Export.FilenamePattern>.<format>`, one file per page and format (`png`, `eps`, `svg`, `pdf`). The folder takes `{OutputFolder}` (the dataset's output folder), `{OutputRoot}`, `{Root}`, `{Name}` and `{Date}`; the default is `{OutputFolder}\analysis`. The file name takes `{Name}`, `{Plot}` (the plot id), `{Kind}`, `{Group}`, `{Unit}`, `{Index}` (the page) and `{Date}`, cleaned to `[A-Za-z0-9_.-]`. A plot drawn on several pages whose pattern names neither `{Index}` nor `{Unit}` gets `_p<page>`:

```text
<output folder>/analysis/SYNTH-01_260918_101500_psth_stim_p1.png
<output folder>/analysis/SYNTH-01_260918_101500_psth_stim_p2.png
<output folder>/analysis/SYNTH-01_260918_101500_lfp_stim.svg
```

**Reports**: `<Report.Folder>/<Report.FileName>.html` and / or `.pdf` (`Report.Format`); with `Report.PerDataset`, one per dataset as `<FileName>_<dataset>`. The default folder is `{OutputRoot}\analysis`.

- **HTML**: one self-contained file: a contents list; per dataset its summary tables (recording, digital lines, trials, units, the highest rates) and every plot's pages as embedded PNG (or inline SVG with `EmbedFormat = "svg"`), with the caption, relative links to the exported files and the plot's parameters; skipped or failed plots with the reason; the config JSON at the end.
- **PDF**: a title page, a summary page per dataset and every plot's pages drawn again as vector pages (`exportgraphics(..., Append=true)`; no Report Generator needed).

## Which writes are atomic

| Written atomically (temp file + rename) | Written directly |
| --- | --- |
| every `.mat` output (`toMat`, `spikesToMat`, `behaviorToMat`, `exportChronux`, `exportFieldTrip`, `exportEpochs`) via `EphysDataset.saveAtomically`, and the stitched Epsych2 file | `si_config.json`, `settings.json`, `<probe>_excluded.json`, the `.bin` sidecar |
| the dataset manifest, the artifact cache, probe parameter files, pipeline and analysis configs, `openephys-part.json` and `<Name>_cleanup.json` via `writeJsonFile` | `<Name>_events.mat`, generated scripts, analysis figures and reports, and everything Python writes (`ks4_status.json`, `ks4_run.log`, the sorter output) |
| `session_manifest.json`, and the scheduled copy's `schedule.json` and `last_run.json`, via `writeJsonFile` | the scheduled copy's `copy_schedule.log`, one line appended at a time |
