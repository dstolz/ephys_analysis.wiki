`EphysDataset` is the core class of the pipeline: one object is one recording folder, and every processing step (reading, filtering, the common reference, artifacts, spike detection, sorting, derived signals, the NWB export, behavior, manifest) is a method on it. Everything above it — `EphysProject`, `EphysPipeline`, the pipeline app, the tracker — acts on recordings through this class. This page explains its concepts and conventions for a script that uses it; the full property and option tables are in the [Reference](#reference) section at the end.

<!-- toc -->
**Contents**

- [One recording, one object](#one-recording-one-object)
  - [Typical use](#typical-use)
- [Construction and identity](#construction-and-identity)
  - [Properties by role](#properties-by-role)
- [Reading](#reading)
  - [The universal data struct](#the-universal-data-struct)
  - [readData](#readdata)
  - [Scaling to microvolts](#scaling-to-microvolts)
  - [Digital-line naming](#digital-line-naming)
  - [Streaming](#streaming)
  - [Time conventions](#time-conventions)
- [Filtering](#filtering)
- [Common reference](#common-reference)
- [Artifacts](#artifacts)
  - [detectArtifacts](#detectartifacts)
  - [measureArtifacts](#measureartifacts)
  - [blankArtifacts](#blankartifacts)
  - [noiseLevels](#noiselevels)
  - [analyzeArtifacts](#analyzeartifacts)
  - [artifactIntervals](#artifactintervals)
  - [Manual periods](#manual-periods)
  - [Moved bounds](#moved-bounds)
  - [Explicit interval lists and the silencing limit](#explicit-interval-lists-and-the-silencing-limit)
  - [Default artifact configuration](#default-artifact-configuration)
- [Spike detection](#spike-detection)
  - [Thresholds](#thresholds)
  - [Alignment and timestamps](#alignment-and-timestamps)
  - [Waveforms](#waveforms)
  - [Whole-recording mode](#whole-recording-mode)
  - [Parallel chunk processing](#parallel-chunk-processing)
  - [info fields](#info-fields)
- [Kilosort4](#kilosort4)
  - [Writing the `.bin`: `toBin`](#writing-the-bin-tobin)
  - [runKilosort](#runkilosort)
  - [launchSorting and background runs](#launchsorting-and-background-runs)
  - [Channel exclusions](#channel-exclusions)
  - [Shank spacing](#shank-spacing)
- [Sorted output](#sorted-output)
  - [Reading sorted units](#reading-sorted-units)
  - [readPhyWaveforms](#readphywaveforms)
  - [Unit labels and identity](#unit-labels-and-identity)
  - [Unit notes](#unit-notes)
  - [Unit quality](#unit-quality)
- [Derived signals](#derived-signals)
  - [toMat](#tomat)
  - [saveAtomically](#saveatomically)
- [Spikes file and exports](#spikes-file-and-exports)
  - [spikesToMat](#spikestomat)
  - [exportNWB](#exportnwb)
- [Behavior and trials](#behavior-and-trials)
- [Manifest](#manifest)
  - [Tags and variables](#tags-and-variables)
- [Probe layout](#probe-layout)
- [Helpers, statics and constants](#helpers-statics-and-constants)
- [Error identifiers](#error-identifiers)
- [Related](#related)
- [Reference](#reference)

<!-- /toc -->

## One recording, one object

- **One folder.** The constructor takes a folder of contiguously recorded data. `Name` defaults to the folder leaf and is what every output file is named after.
- **A handle class.** `EphysDataset` inherits `handle`, so a dataset passed to a function, stored in `EphysProject.Datasets` or captured in a callback is the same object, and setting a property on it is visible everywhere.
- **Acquisition-agnostic.** The class knows no file format. All raw access is delegated to a `Reader` — an [`EphysReader`](API-Readers) subclass (`IntanReader`, `BinaryReader`, `OpenEphysReader`, `TDTReader` or any registered reader) — chosen by the registry when the folder is scanned and built with `ReaderOptions`. `discoverFiles`, `refreshMetadata`, `readData`, `streamPlan`, `readChunkUV`, `readWindowUV`, `supportsRandomAccess` and `detectFormat` are thin wrappers over the reader; everything else works on the reader-independent structures those return.
- **Source files are never modified.** Every write goes to a new file: a `.bin`, a `.mat`, a NumPy archive, an NWB file, a JSON sidecar, a Kilosort4 run folder. `toBin` and `matrixToBin` refuse a target that is one of the recording's own files. The manifest, `<Name>_manifest.json`, always goes into the recording folder; every other output goes to `outputFolder()` (`OutputDir`, or the recording folder when that is `""`).

Source: [`pipeline/@EphysDataset/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline/@EphysDataset).

### Typical use

```matlab
ds = EphysDataset("D:\EPHYS\SUBJ-ID-1255\SUBJ-ID-1255_260908_103949");
ds.Fs, ds.NumChannels, ds.Duration, ds.NumSamples
ds.RecordingFormat          % "traditional" | "one-file-per-signal" | "one-file-per-channel" | "binary"
                            % | "openephys-binary" | "openephys-legacy" | "openephys-nwb" | "tdt"
ds.PerFile                  % per-file header summary

% --- Kilosort4 on a .bin ---
ds.ProbeFile       = "C:\src\ephys_analysis\pipeline\probes\H64LP_4x16lin_probemap.json";
ds.PythonExe       = "C:\Users\dstolz\miniconda3\envs\kilosort\python.exe";
ds.ExcludeChannels = [5 17];
res = ds.runKilosort(DryRun=true);         % settings.json + run_ks4.py in kilosort4\dryrun only
res = ds.runKilosort();                    % write the .bin (artifacts erased), run Kilosort4, wait

% --- derived signals, sorted units, spikes, the NWB export ---
out = ds.toMat(SignalOptions=struct('dataTypeOut', ["LFP" "MUA"]));
U   = ds.readSortedUnits(Groups=["good" "mua"], Quality=true);
out = ds.spikesToMat();                    % <Name>_spikes.mat: threshold detections only
out = ds.exportNWB(PythonExe="C:\Users\dstolz\miniconda3\envs\nwb\python.exe", ...
    Metadata=struct('Species', "Mus musculus", 'Sex', "F", 'Age', "P90D"));   % <Name>.nwb

ds.writeManifest();                        % persist probe, exclusions, artifacts, associations
```

The dataset name must match `NamePattern` for anything that reads sorted units (`readSortedUnits`, `unitQuality`, the NWB export with units). See [Unit labels and identity](#unit-labels-and-identity).

For many recordings with one set of settings use [`EphysPipeline`](API-EphysPipeline); for one-off work use this class directly ([Working with datasets](Working-with-Datasets)).

## Construction and identity

```matlab
ds = EphysDataset(folder)                       % discover files + parse headers
ds = EphysDataset(folder, AutoMetadata=false)   % discover files only (cheap)
ds = EphysDataset(folder, Name=..., ProbeFile=..., PythonExe=..., CondaEnv=..., Scale=..., ...
                  Dtype=..., OutputDir=..., Manifest=..., ReaderOptions=...)
ds = EphysDataset()                             % empty object, for arrays and preallocation
```

A folder that does not exist raises `EphysDataset:NoFolder`. An empty `folder` returns an empty object without touching the disk. The constructor always calls `discoverFiles`, and `refreshMetadata` as well unless `AutoMetadata=false`. Constructor options are in the [Reference](#reference).

`discoverFiles` asks `EphysReader.forFolder(Folder, Options=ReaderOptions)` for the first registered reader that claims the folder and copies its `RecordingFormat`, `Files`, `NumFiles` and `AcqDate`. `ReaderOptions` is the pipeline config's `Acquisition` section (`OpenEphys.Recordings` / `RecordNode` / `Stream`, `TDT.Stream` / `GainToMicrovolts`; see [API: Readers](API-Readers) and [Reader options](Pipeline-Configs#reader-options-acquisition)); each reader reads its own sub-struct. Setting it to a different value drops the reader, so the next access rebuilds it with the new options (call `refreshMetadata` for fresh metadata). When nothing claims the folder, `Reader` stays `[]` and `RecordingFormat` is `"unknown"`; any method that needs raw data then fails with `EphysDataset:NoReader` through the shared guard `requireReader(what)`.

`refreshMetadata` re-runs discovery and asks the reader for header-only metadata — no amplifier matrix is ever allocated. With no files it warns (`EphysDataset:refreshMetadata:NoFiles`) and returns.

### Properties by role

**Identity and files**

| Property | Type | Notes |
| --- | --- | --- |
| `Folder` | string | the recording folder |
| `Name` | string | dataset name; defaults to the folder leaf and names every output file. Its tokens label sorted units |
| `Files` | string row | the recording's files as the reader inventories them |
| `RecordingFormat` | string | `SetAccess=protected`; the reader's format, `"unknown"` when no reader claims the folder |
| `Reader` | `EphysReader` | `SetAccess=protected`; set by `discoverFiles`, `[]` when no reader claims the folder |

**Header metadata** (read-only, `SetAccess=protected`, filled by `refreshMetadata`)

| Property | Meaning |
| --- | --- |
| `Fs` | amplifier sample rate (Hz) |
| `NumChannels` | amplifier channel count (Intan traditional files: the channels every file holds, see `DroppedChannels`) |
| `ChannelNames` / `NativeNames` | custom / native (hardware) name per amplifier channel |
| `ChannelNumbers` | 0-based hardware number per amplifier channel (Intan `"A-012"` → 12, Open Ephys `"CH13"` → 12, TDT `Ch13` → 12), reported with the sorted units as `channelNumber`. Not what a probe `chanMap` indexes: its values are `.bin` rows (positions) |
| `DigInNames` / `DigInNativeNames` | digital-line custom / native names (`DIGITAL-IN-04`, `TTL4`, a TDT epoc store such as `PC0_`); formats without custom names (Open Ephys, TDT) repeat the native name. These are the reader's names, before [line naming](#digital-line-naming) |
| `Duration` | total duration (s) |
| `AcqDate` | recording start, from the reader: the time in the Intan RHX name (else worked back from a file's modification time), `recording.json`'s `acq_date`, the Open Ephys Software Time message, or the TDT block start |
| `NumFiles` | number of recording files or parts (1 for the split Intan layouts, a binary recording and a TDT block; one per recording for Open Ephys) |
| `PerFile` | struct array, one element per file or part: `name`, `bytesPerBlock`, `numDataBlocks`, `numAmplifierSamples`, `recordTime`, `numAmplifierChannels`, `numBoardDigIn`, `headerBytes`, `datenum`, `partialBlock`, `dataPresent` (Open Ephys adds `experiment`, `recording`, `numGaps`; a TDT block has one entry with `store`, `storage`, `numAmplifierSamples`) |
| `Gaps` | one element per jump of the acquisition clock the rows hide: `file`, `row` (the first row after the jump) and `samples` (positive when samples are missing, negative when the clock went back); empty when there is none. Written to the manifest's `metadata.gaps` |
| `DroppedChannels` | one element per amplifier channel left out of every read because the recording's files do not all hold it (Intan traditional files: a channel switched off, or on, in RHX during the recording): `native`, `name`, `file` (the first file that differs on it) and `row` (that file's first recording row); empty when the files agree. Written to the manifest's `metadata.dropped_channels`. See [API: Readers](API-Readers#intanreader) |

**Per-dataset state** — written to `<Name>_manifest.json` and restored by `applyManifest`, so a rescan recovers prior work

| Property | Default | Meaning |
| --- | --- | --- |
| `ProbeFile` | `""` | Kilosort4 probe `.json`. Validated, never generated here. Restored as recorded, even while the file is not there |
| `ExcludeChannels` | `[]` | 1-based amplifier channels to drop from sorting; they also stay out of the common reference and of artifact detection |
| `ReferenceExclude` | `[]` | 1-based channels left out of the common reference (they are still referenced); see [Common reference](#common-reference) |
| `ReferenceExcludeSource` | `""` | where `ReferenceExclude` came from: `""` (never set: the first referenced read suggests it), `"suggested"` or `"manual"` |
| `BadChannels`, `BadChannelsSource` | `[]`, `""` | 1-based bad channels, left out of every step while `ArtifactConfig.ExcludeBadChannels` is on, and where they came from (`""` never set: the first such read suggests them; `"suggested"`; `"manual"`); see [Common reference](#common-reference) |
| `Tags` | `{}` | the user's labels on the dataset (`pilot`, `2-shank`), at most 12; every assignment goes through [`TagSet.require`](API-TagSet). Metadata only: no step reads them |
| `Variables` | `struct()` | read-only; the user's [variables](#tags-and-variables) on the dataset (a probe's depth, a dose), a field per name. Set with `setVariables` or `writeManifestVariables` |
| `Custom` | `struct()` | the manifest's `custom` block, the fields a script added with `addToManifest` |
| `Processing` | empty records | how each output was made, as its writer recorded it: `artifacts`, `bin`, `sorting`, `signals`, `spikes`, `behavior`, `nwb` (each `[]` until written). Written to the manifest's `processing` block, never applied back; with the [lab database](Lab-Database) turned on, each record is also queued for it |
| `ManualArtifacts` | `zeros(0,2)` | `[tStart tEnd)` seconds, recording-relative, half-open |
| `ArtifactAdjustments` | `zeros(0,4)` | detected artifacts whose bounds were moved by hand, `[detStart detEnd tStart tEnd]` seconds ([Moved bounds](#moved-bounds)) |
| `SortingDir` | `""` | an explicit sorted-output folder; `""` = the Kilosort4 output under `kilosortDir()` |
| `BehaviorFile` | `""` | the associated Epsych2 session `.mat`; a project scan fills it from the recording folder when unset (`associateFolderBehavior`) |
| `TrialPairing` | `struct([])` | the recorded trial pairing (manifest `behavior.pairing`), including `auto_approved` |

**Pushed configuration** — set by hand, by `EphysProject.pushConfig` or by `EphysPipeline.applyConfigToDatasets`

| Property | Default | Meaning |
| --- | --- | --- |
| `PythonExe`, `CondaEnv` | `""` | how Kilosort4 is launched; also `exportNWB`'s default Python |
| `OutputDir` | `""` | output folder; `""` means `Folder` (`outputFolder()`). With a project `OutputRoot` it is `<OutputRoot>/<Name>` |
| `NamePattern` | `EphysDataset.DefaultNamePattern` | `parseNameTokens` pattern splitting `Name` into subject and recording start |
| `DatasetKey` | `""` | folder relative to the project root, saved with every unit (`""` = the absolute folder) |
| `ArtifactConfig` | `defaultArtifactConfig()` | the common reference, the automatic artifact detector and the artifact fill |
| `ArtifactHandling` | `[]` | how the pipeline's steps treat the artifact periods (`EphysPipelineConfig.artifactHandling`); written to the manifest's `artifacts` block, never read back |
| `TrialConfig` | `defaultTrialConfig()` | `TrialLine` (`"InTrial"`), `InvertedLines`, `SignalFs`, `LabelField` (`"custom"`), `LineNames` (`[]`); pushed from the config's Behavior and Signals sections |
| `Scale` | `NaN` | `.bin` units per microvolt. `NaN` = `binScale()`: the recording's own resolution when that is lossless, else `1/0.195` (`DefaultScale`) |
| `Dtype` | `"int16"` | `.bin` sample class: `int16`, `uint16`, `int32`, `single`, `float32` |
| `ReaderOptions` | `struct()` | the config's `Acquisition` section, passed to the reader; changing it drops `Reader` (see above) |
| `Manifest` | `[]` | optional provenance `Manifest` object; `refreshMetadata`, `toBin`, `matrixToBin`, `launchSorting`, `toMat` and `spikesToMat` add entries when set |

`ArtifactConfig` and `TrialConfig` live in the [pipeline config](Pipeline-Configs), not in the dataset manifest. The pipeline builds `ArtifactConfig` from its `Reference` and `Artifacts` sections (`EphysPipelineConfig.artifactConfig(A, R)`).

**Dependent**

| Property | Value |
| --- | --- |
| `BinFile` | `<outputFolder>/<Name>.bin`, or `<Name>_ks4.bin` when `<Name>.bin` or `<Name>.json` there is one of the recording's own files (a universal-format recording whose data file is `<Name>.bin`) |
| `NumSamples` | `sum([PerFile.numAmplifierSamples])`, `NaN` before metadata is parsed |

## Reading

### The universal data struct

Every reader's `readData` returns the same struct, so nothing downstream branches on the acquisition system.

| Field | Contents |
| --- | --- |
| `amplifier` | `[nSamples x nChan]` microvolts, double or single |
| `Fs` | amplifier sample rate (Hz) |
| `t` | `[nSamples x 1]`, `t = (row-1)/Fs` |
| `channelNames`, `nativeNames` | amplifier names for the columns kept |
| `channelOrder` | 1-based recording channels the columns came from |
| `events` | struct, one field per digital-input line, each `[k x 2]` `[t_on t_off]` seconds. Readers key it by each line's **native** name; `EphysDataset.readData` re-keys it by the final line names ([Digital-line naming](#digital-line-naming)) |
| `digInNames`, `digInNativeNames` | digital-input names / native names; after `EphysDataset.readData`, `digInNames` are the final names |
| `boardADC` | board ADC, or `[]` |
| `aux`, `auxFs` | aux (headstage accelerometer) inputs in volts and their rate, or `[]` / `NaN` |
| `auxNames`, `auxNativeNames` | aux input names (empty when there are none) |
| `files`, `fileSampleCounts` | the files read and their amplifier sample counts |
| `units` | `"microvolts"` |
| `source` | `struct('Folder', ..., 'Name', ...)`, overwritten by `EphysDataset.readData` with this dataset's folder and name |

### readData

`data = ds.readData(Name=Value)` reads the whole recording into memory, as stored (no common reference). It forwards `Files`, `KeepChannels`, `IncludeADC`, `IncludeAux`, `Concatenate`, `ProgressFcn` and `Precision` to the reader, then names the digital lines with `LabelField` (`""` = `TrialConfig.LabelField`) and `LineNames` (`[]` = `TrialConfig.LineNames`) through `relabelEvents`. With no files it errors `EphysDataset:readData:NoFiles` before reaching the reader.

Behavior that differs per reader:

| Option | Intan traditional | Intan split layouts | BinaryReader | OpenEphysReader | TDTReader |
| --- | --- | --- | --- | --- | --- |
| `Files` | subset / order of the `*.rhd` files | ignored (one recording) | ignored | ignored | ignored |
| `Precision="single"` | casts each file's kept channels as it is read | reads one window at a time into a preallocated single matrix of the kept channels | as the split layouts | casts each recording part as it is read | reads double, then casts: no memory saving |
| `Concatenate=false` | per-file cells; `events` is empty and `t` is `[]` | a cell of one element; `events` is still filled | ignored | per-part cells; `events` is empty and `t` is `[]` | a cell of one element; `events` is empty and `t` is `[]` |
| `IncludeADC` / `IncludeAux` | read when present | one-file-per-signal only; one-file-per-channel returns `[]` | ignored (always `[]`) | read when present (held aux samples decimated) | always `[]` |

Other points:

- A traditional file with no amplifier data is skipped with `IntanReader:readData:NoData`.
- The digital-input line count is fixed by the **first** file; extra lines in later files are ignored.
- Split-layout aux inputs (one-file-per-signal only) are `37.4e-6 x raw` volts, and `auxFs` is `Fs` when `auxiliary.dat` holds the amplifier sample count (within 4 samples, as RHX writes it) and `Fs/4` otherwise.
- Traditional `.rhd` files saved before version 3.0 with Intan's software notch on are filtered by `IntanReader.notchFilter` as one stream across the files, so whole reads, chunks and windows agree and no file boundary leaves a step.
- A `KeepChannels` index above the channel count raises `IntanReader:readData:BadKeepChannels`, `IntanReader:readSplitAll:BadKeepChannels`, `BinaryReader:BadKeepChannels`, `OpenEphysReader:BadKeepChannels` or `TDTReader:BadKeepChannels`.
- Open Ephys specifics (recording modes, record node and stream selection, gaps) and TDT specifics (stream choice, epocs) are on [API: Readers](API-Readers).

### Scaling to microvolts

| Reader | Microvolts |
| --- | --- |
| Intan traditional | 0.195 × (uint16 − 32768) |
| Intan split (`*.dat`) | 0.195 × int16 |
| `BinaryReader` | (stored − `offset`) × `gain_to_uV`, from `recording.json` |
| `OpenEphysReader` | int16 × `bit_volts` (0.195 for Intan headstages; NWB: `channel_conversion` × 1e6) |
| `TDTReader` | stored value × `Acquisition.TDT.GainToMicrovolts`; `NaN` (default) is 1e6 for float streams, which TDT stores in volts. An integer stream needs the gain (`TDTReader:NeedGain`) |

Each reader also says how its samples are stored (`EphysReader.storageFormat`: microvolts per stored unit, class, offset), which `binScale` uses to write the `.bin` at the recording's own resolution ([Writing the .bin](#writing-the-bin-tobin)).

### Digital-line naming

Every reader keys its events by the line's native name (`DIGITAL-IN-04`, `TTL4`, a TDT epoc store). The dataset renames them in one place, `EphysDataset.relabelEvents`, used by `readData`, `digitalEvents` and `deriveSignals`. A line's final name is:

1. its `LineNames` entry, when there is one: `"native=name"` strings such as `"TTL4=InTrial"` or `"DIGITAL-IN-04=InTrial"` (native names matched without case);
2. else its custom name (`LabelField="custom"`, the default) or its native name (`"native"`).

`TrialConfig.TrialLine` and `InvertedLines` refer to the **final** names. Because the cache holds native-keyed events, renaming a line never re-reads the recording.

| Member | Behavior |
| --- | --- |
| `E = EphysDataset.relabelEvents(E, labelField, lineNames)` | static; takes a struct with native-keyed `events`, `digInNames` and `digInNativeNames` and returns it with `events` re-keyed, `digInNames` = the final names, `digInNativeNames` unchanged and `digInDefaultNames` (the names without `LineNames`). Two lines ending with the same name raise `EphysDataset:relabelEvents:Duplicate`; an entry naming a line the recording does not have is ignored |
| `[natives, names] = EphysDataset.parseLineNames(lineNames)` | static; splits the entries (white space trimmed). Throws `EphysDataset:LineNames` for a missing `=`, an empty side, a name that is not a valid MATLAB identifier, or a native line or name given twice |
| `[labelField, lineNames] = ds.lineNaming(labelField, lineNames)` | the per-call values, falling back to `TrialConfig` for `""` / `[]` |

### Streaming

Long recordings are processed one bounded chunk at a time, so peak memory does not scale with duration. `toBin`, `noiseLevels`, `analyzeArtifacts`, `artifactIntervals`, `detectSpikes` in whole-recording mode and the app's views all use the same two primitives.

```matlab
plan = ds.streamPlan();                 % or streamPlan(Files=..., MaxChunkSamples=...)
for k = 1:numel(plan)
    X = ds.readChunkUV(plan(k));        % [nSamp x nChan] double microvolts, all channels, referenced
    % ...
end
```

- `plan` is a struct array with `kind` (`"rhd"`, `"split"` or `"window"`), `name`, `file`, `sampleOffset` and `nSamples`. Traditional Intan recordings give one chunk per `*.rhd` file; every other format gives fixed-size sample windows. A leftover last window shorter than 1 s joins the one before it (`EphysReader.planWindows`), so no chunk is too short for `filtfilt`.
- The default window is `max(round(Fs), floor(2.5e8 / (nChan*8)))` samples — about 250 MB of double, but never less than about one second. `MaxChunkSamples` caps it.
- `readChunkUV` returns every channel in header order with the [common reference](#common-reference) subtracted; `readChunkUV(chunk, Reference=false)` returns the recording as stored. An empty result means the chunk held no amplifier data.
- `X = ds.readWindowUV(sampleOffset, nSamp)` reads an arbitrary window, referenced the same way (`Reference=false` skips it), when `ds.supportsRandomAccess()` is true: every built-in reader (all Intan layouts, binary, Open Ephys, TDT). A short final window returns only the rows present.
- `streamPlan` refreshes metadata if needed and returns a 1x0 struct array when no reader claims the folder; `readChunkUV` and `readWindowUV` go through `requireReader`.

### Time conventions

| Quantity | Convention |
| --- | --- |
| `readData`'s `t`, derived-signal rows (`(k-1)/info.<type>.Fs`), `detectSpikes` timestamps, `readSortedUnits` times | `t = (row-1)/Fs` |
| digital-input events (`readData`'s `events`, `digitalEvents`) | `t = row/Fs`, one sample later |
| `detectArtifacts` intervals, manual periods, `artifactIntervals` | half-open `[t0, t1)` on the `(row-1)/Fs` clock: flagged rows a..b give `[a-1, b)/Fs`, so a one-sample artifact is one sample long, and a period covers rows `round(t0*Fs)+1` .. `round(t1*Fs)` (`artifactSamples`) |

All artifact periods and pairing times are recording-relative seconds: the first sample of the first file is t = 0. A digital-event time `t` lies on row `round((t - 1/Fs)*Fs2) + 1` of a signal at `Fs2`, the rule every epoching function uses. The full list is in [Time and indexing conventions](https://github.com/dstolz/ephys_analysis/blob/main/documentation/README.md#time-and-indexing-conventions).

## Filtering

```matlab
Y = ds.filterContinuous(X, Type="bandpass", Cutoff=[300 5000], Order=4, Fs=ds.Fs);
```

`filterContinuous` applies a zero-phase Butterworth filter (`butter` + `filtfilt`) column-wise to `[nSamples x nChan]` data. It filters in double precision but **returns the class of `X`**, so a single-precision block stays single. A cut-off below 0.5% of Nyquist (or `Order` > 4) is applied as second-order sections, which stay stable for a 1 Hz high-pass at 20-30 kHz; above that the transfer function is used, which is exact to about 1e-6 µV and faster. `Fs` defaults to `ds.Fs`. Every cutoff must be below Nyquist (`EphysDataset:filterContinuous:CutoffAboveNyquist`), and a missing rate or a malformed cutoff raises `:NoFs`, `:BadCutoff` or `:BadBand`. Requires the Signal Processing Toolbox.

## Common reference

`ArtifactConfig.Reference` subtracts one global reference from every channel, sample by sample, once, as each step reads the recording. The pipeline sets it, with `ReferenceBadLow` and `ReferenceBadHigh`, from its config's `Reference` section (`Mode`, `BadLow`, `BadHigh`; see [The common reference](Pipeline-Configs#the-common-reference-reference)).

| `Reference` | Subtracted |
| --- | --- |
| `"none"` (default) | nothing: the recording as stored |
| `"car"` | common average reference: the mean across the reference channels (Ludwig et al. 2009, *J Neurophysiol* 101:1679) |
| `"cmr"` | common median reference: their median, which a large spike or artifact on a few channels cannot drag along |
| any other (`"wcar"`, the adaptive weighted CAR, since removed) | an error that says so (`EphysDataset:applyReference:BadMode`), before anything is written; choose `"none"`, `"car"` or `"cmr"` |

- `readChunkUV` and `readWindowUV` apply it (`X = ds.applyReference(X)`), so artifact detection, `noiseLevels`, `toBin`, `detectSpikes` and the app's views all see the referenced signal. The `"commonmode"` artifact detector, which looks for the very mean the reference subtracts, measures each chunk before it. Each sample is referenced on its own, so chunk and window reads agree. `readData` returns the recording as stored.
- `toBin` writes the reference into the `.bin` (`info.reference` and the sidecar's `reference`: `mode`, `channels`), so `runKilosort` turns Kilosort4's own `do_CAR` off and the recording is referenced once.
- `deriveSignals` subtracts the same reference (`r = ds.referenceTrace(X)`, the `[nSamples x 1]` trace) from the signals its `referenceSignals` option names: MUA and SPIKE by default, the LFP taken as recorded (the pipeline's `Signals.LFP_Reference` / `MUA_Reference` / `SPIKE_Reference`).
- `ch = ds.referenceChannels()` is every channel except `excludedChannels()` and `ReferenceExclude`. A channel left out is still referenced; it only stays out of the average.
- `[ch, bad] = ds.excludedChannels()` is `ExcludeChannels` plus the bad channels in force: with `ArtifactConfig.ExcludeBadChannels` on, `BadChannels` stay out of the reference, artifact detection, spike detection, the sorter and the derived signals, as `ExcludeChannels` do; the recording is never changed. `ds.prepareBadChannels()` settles them the first time: it takes the channels `suggestReferenceExclude` finds, marks them `"suggested"` and writes the manifest. A list set by hand (`"manual"`) is never replaced.
- `[bad, info] = ds.suggestReferenceExclude(Name=Value)` suggests the channels to leave out: those whose noise floor lies outside `ReferenceBadLow` (0.3) to `ReferenceBadHigh` (2) times the **median** across the channels. The noise floor is the robust SD of the **unreferenced** signal above `CutoffHz` (default `NoiseBandHz`, 300 Hz), on `MaxChunks` (8) chunks spread over the recording. Options `Low`, `High`, `CutoffHz`, `MaxChunks`, `ProgressFcn`. It changes nothing.
- `tf = ds.prepareReference()` runs before any chunk is read (`toBin`, `artifactIntervals`, `analyzeArtifacts`, `noiseLevels`, `detectSpikes`, `deriveSignals`). With a reference on and `ReferenceExcludeSource` still `""`, it takes the suggestion, marks it `"suggested"` and writes the manifest. A suggestion that would leave fewer than `MinReferenceChannels` (5) channels is not applied (`EphysDataset:prepareReference:SuggestionNotApplied`) but still marked `"suggested"`. A `"manual"` list is never replaced. A reference over fewer than 5 channels warns (`:FewChannels`); over none it is an error (`EphysDataset:applyReference:NoChannels`).

## Artifacts

Artifact periods reach every signal derived from the recording: sorting erases them in the `.bin`, the derived signals are computed from data with them erased, spike detection rejects the events in them (or erases them first), and epochs that touch one are dropped. How each step treats them is set by the pipeline config and recorded in the manifest (`ArtifactHandling`).

### detectArtifacts

`[mask, intervals, stats] = ds.detectArtifacts(X, Name=Value)` flags samples of an in-memory `[nSamples x nChan]` microvolt block. `mask` is `[nSamples x 1]` logical, `intervals` is `[k x 2]` seconds, half-open on the `(row-1)/Fs` clock.

| `Method` | A sample is flagged on a channel when |
| --- | --- |
| `"rms"` (default) | the running RMS (window `RmsWindowMs`, `NaN` = about 1 ms) rises `Threshold` robust SDs (1.4826 x MAD of that RMS) above the channel's own baseline. Polarity-blind |
| `"mad"` | \|x − median\| / (1.4826 x MAD) > `Threshold` |
| `"microvolts"` | \|x\| > `Threshold` microvolts |
| `"commonmode"` | \|mean across channels\| > `Threshold` microvolts; flags all channels at once. The streaming callers measure it before the common reference, which subtracts that very mean |

`Channels` (default every column) lists the columns that take part: the others never flag a sample, never count toward `MinChannels` or enter the common mode, and report 0 in `channelExceedCounts`. The streaming callers (`artifactIntervals`, `analyzeArtifacts`, `toBin`) leave `ExcludeChannels` out this way, so a dead or broken site cannot erase a period on every channel (`EphysDataset:detectArtifacts:BadChannels` for an index out of range).

Combination, in order: a sample is flagged overall when at least `min(MinChannels, n)` of the `n` channels taking part exceed at the same time (`MinChannels` is ignored for `"commonmode"`); flagged runs separated by at most `MergeGapMs` of clean signal are stitched into one; each run is then padded by `PadMs` on both sides.

`Threshold` left at `NaN` defaults to 9 for `"rms"`, 8 for `"mad"` and 1500 for `"microvolts"` and `"commonmode"`. `Fs` defaults to `ds.Fs`; without a usable rate it errors `EphysDataset:detectArtifacts:NoFs`.

`stats` holds `method`, `threshold`, `rmsWindowMs` (the window after rounding to samples), `minChannels`, `mergeGapMs`, `padMs`, `fraction`, `numIntervals` and `channelExceedCounts` (per channel, counted **before** the `MinChannels` combination).

### measureArtifacts

`M = ds.measureArtifacts(X, rows, Name=Value)` scores a stretch of an in-memory block (`rows`: logical per row, or row indices) with **every** method at once, as `detectArtifacts` computes them, with the baselines taken over all of `X`. It writes nothing; the Artifacts tab's **Measure** uses it. Options `Fs`, `Thresholds` (`[rms mad microvolts commonmode]`, `NaN` = the defaults), `RmsWindowMs`, `MinChannels`, `Channels`, `CommonModeX` (the same samples unreferenced) and `CommonMode`. `M` holds the stretch's per-channel `rmsUV`, `peakUV` and `p2pUV`, and per method its `channelPeak`, `peak`, `channelsOver`, `fraction` and `flags`. Errors `EphysDataset:measureArtifacts:BadRows`, `:BadChannels`, `:BadCommonModeX`, `:NoFs`.

### blankArtifacts

`X = ds.blankArtifacts(X, mask, Fill=...)` replaces the flagged rows on every channel. `Fill` is `"zero"` (default), `"noise"`, `"hold"` (repeat the last clean sample, 0 when the run starts at row 1) or `"nan"`. A mask whose length does not match `X` raises `EphysDataset:blankArtifacts:SizeMismatch`. NaN-filled samples are excluded from `detectSpikes` noise estimates and never cross threshold.

`Fill="noise"` replaces each run, per channel, with a straight line from the mean of the 1 ms of clean samples before it to the mean of the 1 ms after it, plus Gaussian noise. It is the pipeline's fill (`ArtifactConfig.Fill`), for manual periods as much as detected ones: Kilosort4 reads a block of zeros across every channel as a signal discontinuity, and its whitening, thresholds and drift estimate assume continuous noise. Options:

| Option | Default | Meaning |
| --- | --- | --- |
| `NoiseSigma` | `[]` | scalar or `[1 x nChan]` SD of the noise (microvolts). Empty: the robust SD of the rows the mask leaves clean |
| `NoiseCenter` | `[]` | scalar or `[1 x nChan]` level of a run with no clean sample on either side. Empty: the median of those rows |
| `Context` | `[]` | `[k x nChan]` clean samples just before `X` (the end of the previous chunk of a stream), so a run at the first row starts from their mean |
| `Fs` | `ds.Fs` | the rate the 1 ms is counted in |
| `Stream` | `[]` | a `RandStream`, so a run repeats; empty = the global stream |

Errors `EphysDataset:blankArtifacts:BadNoiseLevels` (a level that is neither scalar nor one per channel), `:NoFs`, `:BadContext`.

### noiseLevels

`nl = ds.noiseLevels(Name=Value)` measures the level the noise fill uses, streaming the recording one chunk at a time and writing nothing: every chunk by default, or at most `MaxChunks` spread evenly over it. Each chunk contributes its per-channel median and robust SD; `nl.sigma` and `nl.center` (`[1 x nChan]` microvolts) are the medians over the chunks, so the artifacts about to be replaced cannot inflate them. Options `Files`, `ChannelOrder`, `Filter` / `FilterType` / `FilterCutoff` / `FilterOrder` (the band to measure in), `Reference` (`true`: the referenced signal the fill sits in), `MaxChunks`, `MaxChunkSamples`, `UseParallel` / `MaxWorkers`, `ProgressFcn`. `toBin` measures through its own write filter when it filters, and otherwise on a high-pass view at `ArtifactConfig.NoiseBandHz` (300 Hz, the band Kilosort4 works in; `0` = broadband).

### analyzeArtifacts

`summary = ds.analyzeArtifacts(Name=Value)` streams the whole recording, runs `detectArtifacts` on each chunk and accumulates statistics **without writing anything**. It is what the app's Artifacts tab previews. Detection parameters default to `ArtifactConfig`; per-call options override them. `ExcludeChannels` take no part (0 in `channelCounts`).

`summary` fields: `method`, `threshold`, `rmsWindowMs`, `mergeGapMs`, `minChannels`, `padMs`, `fs`, `nSamples`, `durationSec`, `nChan`, `channelNames`, `channelCounts`, `channelPct`, `nBlanked`, `fraction`, `pctDuration`, `nIntervals` (summed per chunk), `intervals` (those detections as recording-relative `[tStart tEnd)` seconds, neither merged nor combined with the manual periods: a run cut by a chunk boundary is two rows here) and `files`.

### artifactIntervals

`iv = ds.artifactIntervals(Name=Value)` returns the merged `[k x 2]` list of periods (seconds) that the pipeline passes to `runKilosort` (erased in the `.bin`), to `deriveSignals` (erased before any signal is derived) and to `spikesToMat` (events rejected, or the periods erased before detection):

- every period in `ManualArtifacts`, unless `IncludeManual=false` (the automatic detection alone, as found, which is what `EphysPipeline` caches), plus
- automatic intervals from the same chunked detector, each chunk shifted by the running sample offset, with the bounds moved by hand in `ArtifactAdjustments` applied ([Moved bounds](#moved-bounds); not with `IncludeManual=false`). `ExcludeChannels` take no part in the detection.

Whether the detector runs at all:

| `IncludeAuto` | Effect |
| --- | --- |
| omitted / `[]` | follows `ArtifactConfig.Enabled` |
| `true` | detector runs **even when** `ArtifactConfig.Enabled` is false |
| `false` | detector is skipped **even when** `ArtifactConfig.Enabled` is true |

Merging sorts the periods and joins any that overlap or touch, so an artifact that runs across a chunk boundary comes back as one period. Empty periods (`tEnd <= tStart`, possible only for manual ones) are dropped.

`Filter`, `FilterType`, `FilterCutoff` and `FilterOrder` default to the `ArtifactConfig` fields here and in `analyzeArtifacts`, so the preview and the run detect on the same signal. `UseParallel`, `MaxWorkers`, `MaxChunkSamples`, `Files` and `ProgressFcn` behave as in `detectSpikes`; the result is identical either way. The worker rules are under [Parallel chunk processing](#parallel-chunk-processing); the fall-back warnings here are `EphysDataset:artifactIntervals:SerialFallback` and `EphysDataset:analyzeArtifacts:SerialFallback`.

Detection is **per chunk**: the robust baseline (median / MAD) is computed inside each chunk and runs are not stitched across chunk boundaries.

### Manual periods

- `ds.addArtifact(t0, t1)` appends `[t0 t1]` seconds, clamps negatives to 0, ignores a zero-width period, then sorts and merges overlapping or touching periods so the list stays minimal.
- `mask = ds.manualArtifactMask(nSamp, sampleOffset, Fs)` returns the per-block logical mask `toBin` uses. A period `[a b)` covers the absolute 0-based samples `round(a*Fs)` … `round(b*Fs) - 1` (`EphysDataset.artifactSamples`), mapped into the block and clamped to it. A fifth argument `iv` masks that `[k x 2]` list instead of `ManualArtifacts`.
- Every route removes the same samples: `.bin` blanking, the data the derived signals are computed from, and spike rejection or erasure in `spikesToMat`.
- Manual periods survive a rescan through the manifest.

### Moved bounds

A detected artifact's onset or offset can be moved by hand (the Artifacts tab). `ArtifactAdjustments` keeps each as `[detStart detEnd tStart tEnd]`: the artifact as the detector found it (one row of `analyzeArtifacts`' `intervals`), then the bounds used instead.

- `ds.setArtifactAdjustment(detected, bounds)` records `bounds` for the detected artifact, replacing an earlier adjustment of it. The bounds are put on the sample grid and inside the recording and must keep a sample (`EphysDataset:setArtifactAdjustment:Empty`; `:Bounds` for a malformed one). Bounds equal to the detected ones, or `[]`, put it back as detected. The caller writes the manifest.
- `[iv, adjusted, row] = ds.adjustArtifacts(iv)` returns detected artifacts `iv` row for row, the moved ones with their new bounds (matched by their detected bounds to a quarter of a sample; nothing is merged).

`artifactIntervals`, `EphysPipeline.artifactIntervalsFor` (on the cached detection) and the Visualize overlay apply them. An adjustment whose artifact the detector no longer finds (other settings, another reference) is not applied, but stays in the list. `toBin`'s own chunk-by-chunk detection erases the detections as found and warns (`EphysDataset:toBin:AdjustmentsIgnored`); pass `ArtifactIntervals=ds.artifactIntervals()`, as `runKilosort` does.

### Explicit interval lists and the silencing limit

`toBin`, `runKilosort` and `spikesToMat` take an `ArtifactIntervals` option: the default `NaN` means "work it out from the dataset" (`artifactIntervals()`, or for `toBin` the manual periods plus its own detector), `[]` means "erase nothing", and anything else must be a `[k x 2]` list of seconds (`EphysDataset:BadArtifactIntervals`). `detectSpikes` and `deriveSignals` take a plain list (default none).

`[share, covered] = EphysDataset.silencedFraction(iv, duration)` (static) clips the intervals to `[0 duration]` and returns the covered seconds of their union and that as a share of `duration` (`NaN` when the duration is unknown). Sorting refuses to erase more than `EphysDataset.MaxSilencedFraction` (0.5) of a recording, because Kilosort4 then finds no spikes and fails deep inside its template SVD: `runKilosort` raises `EphysDataset:runKilosort:MostlySilenced` before it writes the `.bin`.

### Default artifact configuration

`EphysDataset.defaultArtifactConfig()`:

| Field | Default | Meaning |
| --- | --- | --- |
| `Reference` | `"none"` | the [common reference](#common-reference): `"none"`, `"car"` or `"cmr"` |
| `ReferenceBadLow`, `ReferenceBadHigh` | `0.3`, `2` | noise-floor band, as a multiple of the median across channels, outside which `suggestReferenceExclude` leaves a channel out of the reference |
| `ExcludeBadChannels` | `false` | leave `BadChannels` out of every step |
| `CommonModeUnreferenced`, `CommonModeThreshold` | `true`, `1500` | under a common reference, `artifactIntervals` also flags the samples where the unreferenced mean across the channels exceeds the threshold (µV) |
| `Enabled` | `false` | `toBin` blanks, and `artifactIntervals` includes auto detections, only when true |
| `Method` | `"rms"` | detector method |
| `Threshold` | `9` | robust SDs (microvolts for `"microvolts"` / `"commonmode"`) |
| `RmsWindowMs` | `NaN` | running-RMS window in ms; `NaN` = about 1 ms |
| `MergeGapMs` | `0` | stitch gaps up to this length |
| `MinChannels` | `2` | channels that must exceed at once |
| `PadMs` | `0` | expand each run by this much on both sides |
| `Filter` | `false` | detect on a filtered view of each chunk |
| `FilterType` / `FilterCutoff` / `FilterOrder` | `"highpass"` / `300` / `4` | the filter used when `Filter` is on |
| `Fill` | `"noise"` | what replaces the artifact samples, manual periods included: `"noise"` or `"zero"` |
| `NoiseBandHz` | `300` | the band the fill's noise level is measured in (`0` = broadband) |
| `NoiseSeed` | `0` | RNG seed for the fill, so a rerun writes the same `.bin`; `NaN` draws afresh each run |

`Fill`, `NoiseBandHz` and `NoiseSeed` say how the periods are erased rather than which ones they are, so they apply whether or not `Enabled` is on.

`EphysDataset.normalizeArtifactConfig(cfg)` fills missing fields from these defaults and drops unknown ones.

`EphysDataset.resolveFilterOptions` merges per-call filter options over a config. Its real signature takes the four values positionally:

```matlab
[useFilter, fType, fCut, fOrd] = EphysDataset.resolveFilterOptions(cfg, filt, fType, fCut, fOrd);
```

An empty `filt`, an empty `fType`, an empty `fCut` or a `NaN` `fOrd` takes the config's value. With filtering enabled, a non-positive or non-finite cutoff raises `EphysDataset:resolveFilterOptions:Cutoff` and a non-integer or non-positive order raises `:Order`.

> **`toBin` blanks on a different signal.** `toBin`'s automatic blanking takes the detection parameters (`Method`, `Threshold`, `RmsWindowMs`, `MergeGapMs`, `MinChannels`, `PadMs`) from `ArtifactConfig` but **ignores its `Filter*` fields**: it detects on whatever the chunk looks like after `toBin`'s own `Filter` option, which is off by default. With `ArtifactConfig.Filter=true`, the blanking of a direct `toBin()` call can therefore differ from the `analyzeArtifacts` preview and from `artifactIntervals`. Sorting is not affected: `runKilosort` passes `artifactIntervals()` to `toBin` as `ArtifactIntervals`, which replaces both the detector and the manual periods.

## Spike detection

`[ts, wf, info] = ds.detectSpikes(X, Name=Value)` detects in an in-memory `[nSamples x nChan]` microvolt block; `ds.detectSpikes()` (with `X` omitted or `[]`) detects over the whole recording by streaming it. Both run the same detector — simple voltage thresholding, each channel independently — with the same options, and neither modifies `X` or anything on disk.

- `ts` is a `{1 x nChan}` cell array of spike times in seconds, always a cell array even for one channel.
- `wf{c}` is `[nSpikes x nWin]` microvolts, rows in the same order as `ts{c}`.
- `info` reports the parameters actually used plus per-channel thresholds, noise estimates, indices, amplitudes and counts.

Pipeline, in order: band-pass filter (a copy; `Band` default `[500 5000]` Hz) → per-channel threshold → threshold crossings → align each crossing to its extremum → minimum detection period → optional amplitude ceiling → optional waveform extraction.

### Thresholds

Thresholds are computed per channel on the filtered trace and applied as a positive magnitude; `Polarity` (`"negative"` default, `"positive"`, `"both"`), not the sign of `Threshold`, sets the direction.

| `ThresholdMethod` | Threshold value | `Threshold` default |
| --- | --- | --- |
| `"mad"` (default) | `Threshold` x robust SD, `median(\|x − median(x)\|)/0.6745` | `4` |
| `"std"` | `Threshold` x `std(x)` | `4` |
| `"rms"` | `Threshold` x `sqrt(mean(x.^2))` | `4` |
| `"percentile"` | the `Threshold`-th percentile of \|x\|, in (0 100] | `99.9` |
| `"absolute"` | `Threshold` microvolts | none — required |

`"mad"` is the default because large spikes inflate `std` and `rms`, raising the threshold they should be measured against. A channel whose threshold works out non-positive or non-finite (flat or empty signal) gets `Inf`, so nothing is detected there rather than everything; it is listed in `info.degenerate` and warned about once (`EphysDataset:detectSpikes:DegenerateThreshold`). Non-finite samples are excluded from the noise estimates, and the band-pass runs a straight line across them so they do not ring into their neighbors.

### Alignment and timestamps

For each crossing the extremum is taken over the run of above-threshold samples, extended to at least `AlignWindowMs` from the crossing. That sample is both the timestamp and the waveform center, so two crossings that align to one extremum collapse into a single event (`MinPeriodMs` is floored at one sample, so exact duplicates always go). `MinPeriodMs` is then applied greedily, keeping the **earlier** of two events closer than the period. `Align` can also be `"peak"`, `"extremum"` (largest \|x\|, the partner of `Polarity="both"`) or `"none"` (the crossing sample itself).

Timestamps are `t = (row − 1)/Fs + TimeOffset` — the convention of `readData`'s `t` and of Kilosort / phy sample indices, and one sample earlier than the `t = row/Fs` used for digital events. `info.index` holds the 1-based rows.

### Waveforms

`Waveforms` defaults to `[]`, which means **extract when a second output is requested**:

| Call | Waveforms |
| --- | --- |
| `ts = ds.detectSpikes(...)` | not extracted |
| `[ts, wf] = ds.detectSpikes(...)` | extracted |
| `ds.detectSpikes(..., Waveforms=true)` | extracted, even with one output |
| `[ts, wf] = ds.detectSpikes(..., Waveforms=false)` | **not** extracted; `wf` comes back empty |

`WindowMs` (`[-0.5 1.5]` ms) is relative to the aligned sample with `before <= after`; `WaveformSource` cuts from the `"filtered"` (default) or `"raw"` trace, while alignment and thresholds always use the filtered one; `EdgeHandling` NaN-pads a window running past the ends (`"nan"`, default, so `ts` is unaffected) or drops the event from **both** `wf` and `ts` (`"drop"`).

### Whole-recording mode

`ds.detectSpikes()` streams the recording through `streamPlan` / `readChunkUV` (with the common reference), so every layout and reader works and only one chunk plus its context is in memory at a time — though the timestamps, and the waveforms when asked for, accumulate for the whole recording.

- **Chunk boundaries are not detection boundaries.** Each chunk is detected together with `EdgePadMs` of real data carried over from the previous chunk, and the last `EdgePadMs` of each chunk is held back and reported with the next. Every event therefore has at least that much genuine signal on both sides for filter settling, the extremum search and its waveform window (only the first and last samples of the recording can truncate one), the reported regions tile the recording exactly so nothing is detected twice, and `MinPeriodMs` is re-applied across the joins.
- `EdgePadMs` defaults to 10 ms and is always raised to at least the waveform window, the alignment window, the minimum detection period and, when filtering, 4 periods of `Band(1)`, over which the band-pass settles.
- **Thresholds are estimated per chunk by default** (`ThresholdScope="chunk"`): `info.threshold`, `info.noise` and `info.degenerate` are then `[nChunks x nChan]`, and the threshold follows each chunk's noise and how the recording is split into files.
- **`ThresholdScope="recording"`** gives each channel one threshold from its noise over the whole recording. A first pass streams the recording as detection does (the same chunks, context, artifact erasing and band-pass) and counts every sample once; detection then runs with those `[1 x nChan]` thresholds, so a session's thresholds compare with another's. `"std"` and `"rms"` are exact; `"mad"` and `"percentile"` come from a histogram of 0.05 µV bins over ±2000 µV (`info.noiseEstimate` says how; a statistic beyond the range warns `EphysDataset:detectSpikes:NoiseBeyondRange`). `ProgressFcn` then counts both passes. `"absolute"` thresholds are the same with either scope.
- `ArtifactIntervals` (`[k x 2]` seconds, half-open; default none) erases the periods before detection: the samples they cover are set to `NaN` in every chunk and its context, so they stay out of the thresholds and never cross one. `info.artifacts` reports the merged `intervals` and the `nSamples` erased. `spikesToMat(ArtifactMode="erase")` passes them.
- `info.index` holds recording-global 1-based sample indices and `ts` recording-relative seconds.
- `ThresholdScope`, `Files` (traditional format only), `ChannelOrder`, `MaxChunkSamples`, `EdgePadMs`, `ProgressFcn`, `UseParallel`, `MaxWorkers` and `ArtifactIntervals` apply only here; passing any of them with a data block raises `EphysDataset:detectSpikes:BlockOption`, and passing `Fs` without a block raises `:FsNotAllowed`.

How well detection finds spikes is measured against synthetic ground truth by [`benchmarkDetection`](API-Functions#benchmarkdetection).

### Parallel chunk processing

`UseParallel=true` runs the chunks on a process pool (the open one, else one sized to the cap). The result is identical to the serial run, because both go through the same per-chunk function. The worker cap comes from memory: roughly `copies` double-precision chunks per in-flight chunk (5 for artifact detection and noise levels, 6 for spike detection, which also reads context), reserving `max(2 GB, 10% of available)` for the client, then capped by `MaxWorkers` and by the pool size. On a 32 GB machine with 60-second 64-channel chunks that is 4-5 workers, well below a default 12-worker pool.

It falls back to serial, with `EphysDataset:<method>:SerialFallback` naming the reason, when a chunk's sample count is unknown, the channel count is unknown, `MaxWorkers < 2`, the Parallel Computing Toolbox is missing, memory allows fewer than two workers, no pool could be opened, the open pool is a thread pool (refused rather than run slowly), or the pool has one worker. A **single-chunk plan runs serially with no warning**: the callers only consult the pool helper when there is more than one chunk.

`ProgressFcn(i, nChunks, chunkName)` is called before each chunk when serial, and on the client as each chunk finishes when parallel (`i` is then the number done). Throwing from it aborts the run and cancels the outstanding chunks — how the pipeline implements Cancel.

### info fields

`fs`, `nSamples`, `nChan`, `durationSec`, `channelNames`, `filterApplied`, `band`, `filterOrder`, `polarity`, `thresholdMethod`, `thresholdInput`, `threshold`, `noise` (NaN for `"percentile"` / `"absolute"`), `degenerate`, `align`, `alignWindowMs`, `alignWindowSamples`, `minPeriodMs`, `minPeriodSamples`, `windowMs`, `windowSamples`, `waveformTimeMs`, `waveformSource`, `waveformsExtracted`, `edgeHandling`, `count`, `rate`, `index`, `amplitude` (signed filtered microvolts at each aligned sample), `rejectedIndex` / `droppedEdgeIndex`, `nEdgeWindows`, `nRejectedAmplitude`, `maxAmplitudeUV`, `timeOffset`. Millisecond fields report the values **after** rounding to samples.

Whole-recording mode drops `rejectedIndex` / `droppedEdgeIndex` (they are chunk-local) and adds `source` (`"recording"`), `thresholdScope` (`"chunk"` or `"recording"`), `noiseEstimate`, `edgePadMs` / `edgePadSamples`, `chunks` (name, sampleOffset, nSamples per chunk read), `files` and, with `ArtifactIntervals`, `artifacts`.

```matlab
ts = ds.detectSpikes();                                    % whole recording, timestamps only
[ts, wf, info] = ds.detectSpikes(ThresholdMethod="absolute", ...
    Threshold=60, ChannelOrder=1:16, UseParallel=true);
ts = ds.detectSpikes(ThresholdScope="recording");          % one threshold per channel

d = ds.readData();                                         % or one in-memory block
[ts, wf, info] = ds.detectSpikes(d.amplifier, Band=[300 6000], Threshold=4.5);
plot(info.waveformTimeMs, wf{1}(1:50,:).');

ts = EphysDataset().detectSpikes(X, Fs=30000);             % any microvolt matrix
```

This is a threshold detector, not a sorter: it does not cluster, and a spike seen on several channels is detected once per channel.

## Kilosort4

Sorting is Kilosort4, run natively on a `.bin`. `runKilosort` writes the recording with `toBin` (the common reference applied, the artifact periods erased), writes `settings.json` and a copy of [`run_ks4.py`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/%40EphysDataset/run_ks4.py) into `kilosortDir()` (`<outputFolder>/kilosort4`) and calls `kilosort.run_kilosort` there; the phy output lands directly in that folder. The pipeline passes its config's typed Kilosort4 settings as `ExtraSettings` ([pipeline config](API-EphysPipelineConfig), [Sorting tab](Sorting-Tab), [Kilosort4 notes](Kilosort4-Notes)). The Python environment needs `kilosort`, `probeinterface` and `torch` ([Installation](Installation)).

Python is launched through `system()` (never MATLAB's `pyenv`) as `"<PythonExe>" "<script>" "<config>"`, or `conda run -n <CondaEnv> "<PythonExe>" "<script>" "<config>"` when `CondaEnv` is set, with `--device <torch device>` appended when the run has a device. See [Python drivers](https://github.com/dstolz/ephys_analysis/blob/main/documentation/python-drivers.md#run_ks4py).

The run folder:

| File | What |
| --- | --- |
| `settings.json`, `run_ks4.py` | the run's settings and driver, written by `runKilosort` ([`settings.json`](File-Formats#settingsjson)) |
| `<probe>_excluded.json`, `<probe>_spaced.json` | derived probes for [channel exclusions](#channel-exclusions) and [shank spacing](#shank-spacing); the probe map itself is never modified |
| `ks4_launch.cmd` | the batch file a Windows background run is started through |
| `ks4_run.log` | the run's output |
| `ks4_status.json` | written by `run_ks4.py` when it finishes: `state` `"done"` or `"error"` (`"canceled"` after `stopSortRun`), `num_units`, `dropped_params` |
| `ks4_exit.txt` | `EphysDataset.SortExitMarker`: empty, left by a background run once its process has exited |
| `params.py`, `spike_times.npy`, `spike_clusters.npy`, `templates.npy`, `cluster_*.tsv`, ... | Kilosort4's phy output ([Kilosort4 / phy output](File-Formats#kilosort4--phy-output)) |
| `dryrun\` | a dry run's `settings.json` and `run_ks4.py` |
| `previous_<yyyyMMdd_HHmmss>\` | an earlier sort's curation, set aside by `launchSorting` |
| `quality_metrics.json`, `quality_report.html` | [unit quality](#unit-quality) cache and QC page |

### Writing the `.bin`: `toBin`

`info = ds.toBin(Name=Value)` streams the recording to `BinFile` (or a `BinFile=` override; a bare file name goes in `outputFolder()`): a headerless little-endian file with the channel index varying fastest, one chunk in RAM at a time. Per chunk, in order:

1. read microvolts (`readChunkUV`, with the common reference subtracted; for `"commonmode"` detection the mean of the channels taking part is taken before it);
2. check the channel count (`EphysDataset:toBin:ChannelMismatch` if it changes between chunks, because a flat `.bin` cannot represent a mid-recording change; an Intan recording whose files differ never gets here, as its reader returns the channels every file holds);
3. reorder / subset with `ChannelOrder` (`:BadChannelOrder` when out of range);
4. filter, if `Filter=true` — **off** by default, since Kilosort4 filters internally;
5. find the samples to erase: the automatic detector's, if `Blank=true` or `ArtifactConfig.Enabled` and no `ArtifactIntervals` is given (see the caveat above; `ExcludeChannels` take no part), and those of the `ArtifactIntervals` list when given, else of `ManualArtifacts`, mapped with the running sample offset;
6. erase them in one pass (`blankArtifacts`) with `ArtifactFill` (default `ArtifactConfig.Fill`, `"noise"`); a period cut by a chunk boundary is held at the level before it up to the boundary and continues from there in the next chunk;
7. compute `scale * x + Offset`, count out-of-range samples, cast, write.

A noise fill first measures the level (`noiseLevels` on up to 16 chunks spread over the recording, through the write filter when there is one, else above `NoiseBandHz`), but only when there is something to erase; pass `NoiseLevels` (`sigma`, `center`) to skip it. One seeded `RandStream` (`NoiseSeed`) draws every period, so the same recording and settings write the same `.bin` byte for byte.

**The scale.** Without `Scale=` the `.bin` gets `[scale, source] = ds.binScale(Dtype)`: `ds.Scale` when it is set, else the recording's own resolution, 1 / its microvolts per stored unit (`EphysReader.storageFormat`), when every channel shares one and one stored unit maps onto one unit of an int16 `.bin` without clipping (int16 samples, Intan's uint16 less 32768, or int8). The `.bin` then holds the recording's own integers: Intan and Open Ephys headstage data at 0.195 µV, a `recording.json` recording at its `gain_to_uV`. Otherwise (floating-point samples such as TDT's, mixed resolutions, wider integers, a float `.bin`, a reader that cannot tell) it is `DefaultScale`, `1/0.195`. `info.scaleSource` and the sidecar's `scale_source` say which, and why. Filtering, a common reference and an artifact fill change the values, so only an unprocessed `.bin` is lossless. For integer dtypes, values outside the class range are **clipped** by the cast; the count is `info.nClipped` and raises `EphysDataset:toBin:Clipping`.

`toBin` never writes over the recording: a `BinFile`, or its JSON sidecar, that is one of the recording's own files is refused before anything is opened (`EphysDataset:toBin:WouldOverwriteRecording`). That is why `BinFile` becomes `<Name>_ks4.bin` next to a universal-format recording whose data file is `<Name>.bin`.

`FilterEdgeMode="overlap"` prepends the previous chunk's last `OverlapSamples` **raw** samples before filtering and then discards them. `OverlapSamples` defaults to `0`, so `"overlap"` does nothing until you set it.

`info` fields: `filename`, `dtype`, `nChan`, `nSamples`, `fs`, `scale`, `scaleSource`, `offset`, `byteOrder`, `nClipped`, `nManualArtifacts`, `nManualBlanked`, `nAutoBlanked`, `artifactFill`, `noiseFill` (`bandHz`, `seed`, `sigma`, `center`; empty for a zero fill), `autoArtifact` (the settings used plus `nBlanked`, `fraction`, `pctDuration`, `nIntervals`, `channelCounts`), `nBytes`, `reference` (`mode`, `channels`), and `metaFile` when `WriteMeta` is true. The sidecar `<name>.json` records the scale, its source, the reference and the provenance ([`.bin` JSON sidecar](File-Formats#bin-json-sidecar)); Kilosort4 does not read it.

`info = ds.matrixToBin(X, Name=Value)` writes an in-memory `[nSamples x nChan]` microvolt matrix by delegating to [`matrix2kilosort`](API-Functions#matrix2kilosort) with the dataset's `binScale` / `Dtype` / `Fs`. For the same data and options it produces a file byte-identical to `toBin`, and it refuses the recording's own files the same way (`EphysDataset:matrixToBin:WouldOverwriteRecording`).

### runKilosort

`result = ds.runKilosort(Name=Value)` checks the prerequisites (`PythonExe`, an existing probe that Kilosort4 can read: `probeMapProblems`, else `EphysDataset:runKilosort:BadProbe` listing every reason). Unless `BinFile` names an existing `.bin` to sort as is (`EphysDataset:runKilosort:BinMissing` when it does not exist) or `DryRun=true`, it then writes `BinFile` from the recording: it resolves `ArtifactIntervals` (default `NaN` = `ds.artifactIntervals()`, `[]` = none), refuses a list covering more than `MaxSilencedFraction` of the recording (`EphysDataset:runKilosort:MostlySilenced`) and calls `toBin(ArtifactIntervals=iv)`. It writes `settings.json` and `run_ks4.py` into `ResultsDir` (default `kilosortDir()`) and, unless `DryRun` or `Launch=false`, starts the run with `launchSorting`.

- A dry run writes no `.bin` and puts its `settings.json` and `run_ks4.py` into `<ResultsDir>\dryrun` (`result.runDir`), never over the files of a run already there; its `settings.json` still names `ResultsDir` as `results_dir`. It is the cheapest way to check a configuration.
- Kilosort4's own reference (`do_CAR`, the median across the probe's channels) is turned off in `settings.json`, whatever `ExtraSettings` says, when the `.bin` carries the common reference (`ArtifactConfig.Reference` `"car"` or `"cmr"`; for a given `BinFile`, any reference but `"none"` its sidecar records). With `"none"` it is Kilosort4's to apply, on by default.
- `settings.json` records `bin_scale`, the `.bin`'s units per µV (`binScale()` when this call writes the `.bin`, else the sidecar's `scale`), which `readPhyUnits` needs to give templates in µV; a given `.bin` without a readable sidecar warns (`EphysDataset:runKilosort:BinMetaUnknown`). `run_ks4.py` does not pass it to Kilosort4.
- Computing `ArtifactIntervals` with `ArtifactConfig.Enabled` scans the **whole recording in MATLAB** before Python is launched, even for a background run.
- The probe's `chanMap` indexes `.bin` rows (0-based) directly; sites are not matched to channels by `ChannelNumbers`, so a recording with a channel disabled at acquisition (or switched off during it, `DroppedChannels`) needs a probe that already accounts for the gap.
- `n_chan_bin` and `fs` resolve in this order: options, then the `.bin` JSON sidecar, then `NumChannels` / `Fs` (`EphysDataset:runKilosort:UnknownBinMeta` when none gives them). A probe channel count that disagrees with `n_chan_bin` only warns (`:ProbeChannelMismatch`).
- `data_dtype` in `settings.json` is `ds.Dtype`, so a `.bin` written with a `Dtype=` override needs a matching dataset `Dtype`.
- `run_ks4.py` passes `run_kilosort` keyword arguments found in the settings (`do_CAR`, `invert_sign`, `bad_channels`, ...) as arguments, drops keys Kilosort4 does not recognize (logged, and listed as `dropped_params` in `ks4_status.json`) and records `num_units`. A `torch_device` in the settings, or `--device` (which wins), becomes `run_kilosort`'s `device`.
- Options: `PythonExe`, `CondaEnv`, `ProbeFile`, `ExcludeChannels`, `BinFile`, `ResultsDir`, `NChanBin`, `Fs`, `ExtraSettings`, `ArtifactIntervals`, `DryRun`, `Wait`, `Device`, `Launch`, `Provenance`.
- `result` fields: `status`, `command`, `driverCommand`, `stdoutLog`, `scriptPath`, `settingsPath`, `resultsDir` (where Kilosort4 writes), `runDir` (`resultsDir`, or its `dryrun` folder), `binFile`, `probeFile` (the probe Kilosort4 sorts with), `trueProbeFile` (the probe whose positions the output has), `shankSpacing`, `excludeChannels`, `nExcludedChannels`, `dryRun`, `wait`, `statusFile`, `background`, `device`, `launched`, `previousDir`.

### launchSorting and background runs

`result = ds.launchSorting(result, Wait=, Device=)` starts a run that `runKilosort(Launch=false)` prepared, once every file (the `.bin` included) is written. That is how `EphysPipeline.runSorting` waits for a free slot between writing a run and starting it, and how the app's monitor starts queued runs ([Watching background runs](Sorting-Tab#watching-background-runs)).

- **Curation set aside.** Kilosort4 overwrites its own output but not an earlier sort's curation, and its cluster ids start again at 0, so that sort's notes and phy labels would land on unrelated units. Before a run they are moved into `previous_<yyyyMMdd_HHmmss>` in the results folder (never deleted; `result.previousDir`): `cluster_notes.tsv`, phy's `cluster_group.tsv`, `cluster_info.tsv`, any other `cluster_*.tsv` but Kilosort4's `cluster_KSLabel` / `ContamPct` / `Amplitude`, and phy's `.phy` cache. When a file cannot be moved (phy has the folder open), those already moved go back and `EphysDataset:launchSorting:SetAsideFailed` is thrown before anything starts.
- Any stale `ks4_status.json` and `ks4_exit.txt` are deleted first.
- `Wait=true` (default) blocks; output is captured and written to `ks4_run.log` after the process exits, and a non-zero exit warns (`EphysDataset:launchSorting:NonZeroExit`). `Wait=false` detaches the process with its output redirected to `ks4_run.log` (`PYTHONUNBUFFERED=1`); `result.background` is true and `result.status` is the **launcher's** status, not Kilosort4's exit code. On Windows a background run starts through `ks4_launch.cmd`, so paths with `&` or `^` work; a launch that fails writes the exit marker and throws `EphysDataset:launchSorting:LaunchFailed`.
- `Device` (`"cuda:0"`, `"cuda:1"`, `"cpu"`) is passed to the driver as `--device` and overrides a `torch_device` in the settings. `EphysDataset.isTorchDevice(s)` accepts `cpu`, `mps`, `cuda` and `cuda:N`; anything else is `EphysDataset:launchSorting:BadDevice`. A dry run's result is refused (`:DryRun`).
- It returns the result with `command` (as run), `status`, `wait`, `background`, `device`, `launched` and `previousDir` set, and adds a `launchSorting` entry to `Manifest` when one is set.

Following and stopping background runs:

| Static | Behavior |
| --- | --- |
| `[state, message] = EphysDataset.sortRunState(statusFile)` | `"running"` until `ks4_status.json` is complete; then its `state` (`"done"`, `"error"`, `"canceled"`); `"error"` when the process exited (exit marker) without writing a status, as for a missing Python or conda env |
| `[stopped, message] = EphysDataset.stopSortRun(statusFile)` | writes `ks4_status.json` as `canceled`, then ends every process whose command line names the run folder's `run_ks4.py` with its children (`taskkill /T` on Windows, `pkill` elsewhere) and writes the exit marker. What Kilosort4 wrote so far stays. `stopped` is false when the run is not running. A blocking run cannot be stopped this way |
| `n = EphysDataset.sortRunProcesses(statusFiles)` | per run, the processes `stopSortRun` would end, in one search (`NaN` where it failed). A run whose launcher died with the computer leaves no exit marker and has 0 processes |

Background runs, `stopSortRun` and `sortRunProcesses` are tested on Windows only ([Platforms](Platforms)).

### Channel exclusions

`ExcludeChannels` holds 1-based indices into the recording's amplifier channels (the `.bin` row order). `runKilosort` writes a **derived probe** `<probe>_excluded.json` into the run folder with every site whose `chanMap + 1` is excluded removed from `chanMap`, `xc`, `yc` and `kcoords`. `n_chan` is unchanged, the channels stay in the `.bin`, and the original probe file is never modified. The derived probe is written by [`writeProbeMap`](API-Functions#writeprobemap), so a single site left is still a list Kilosort4 reads; excluding every site is refused (`EphysDataset:runKilosort:AllExcluded`). Excluded channels also stay out of the common reference and of artifact detection. With `ArtifactConfig.ExcludeBadChannels` on, the `BadChannels` are dropped from the sort the same way ([Common reference](#common-reference)).

### Shank spacing

`ExtraSettings.shank_spacing` (µm, from `Sorting.KS4.shank_spacing`; 0 = off) moves the probe's shanks apart for the sort only, so whitening and Kilosort4's other distance-based steps stay on one shank ([why and how much](Kilosort4-Notes#shank_spacing)). `runKilosort` writes `<probe>_spaced.json` into the run folder (the `_excluded.json` probe is the one spaced when channels are excluded), each shank moved by 0, 1, 2, ... × `shank_spacing` along x in order of its mean `xc`; a one-shank probe is sorted as it is. `settings.json`'s `probe` names the spaced copy, `true_probe` the probe it came from. After Kilosort4 finishes, `run_ks4.py` puts the true positions back in `channel_positions.npy` and `spike_positions.npy`. A negative or non-finite value is refused (`EphysDataset:runKilosort:BadShankSpacing`).

## Sorted output

| Method | Returns |
| --- | --- |
| `kilosortDir()` | `<outputFolder>/kilosort4`, where `runKilosort` writes its run files and Kilosort4 its phy output |
| `kilosortResultsDir()` | `kilosortDir()` (the phy files sit directly in it) |
| `sortingResultsDir()` | the folder **associated** with the dataset: `SortingDir` when set (a folder chosen anywhere, also while it is not there), else `kilosortResultsDir()` |
| `sortingMissing()` | `SortingDir` is set but holds no `params.py` now (a disk that is not connected): the steps that read sorted units report it missing instead of using another sort |
| `hasPhyOutput()` | that folder holds `params.py` |
| `hasKilosortResults()` | that folder holds `spike_clusters.npy` |
| `EphysDataset.resolvePhyDir(folder)` | static; `folder` when it holds `params.py`, else `folder/kilosort4` when that does, else `folder` |
| `EphysDataset.phyCurated(resultsDir)` | static; true when phy saved the unit labels: `cluster_group.tsv` with the header `cluster_id<TAB>group` (Kilosort4 also writes a `cluster_group.tsv`, a copy of `cluster_KSLabel.tsv` with a `KSLabel` header) |

`sortingStruct()` is the manifest block for the association: `results_dir`, `source` (`"manual"` when `SortingDir` is set, else `"auto"`), `exists` (`params.py` is there), `curated` (`phyCurated`), `num_units` (rows of the label table) and `updated` (the `spike_clusters.npy` timestamp). A manual folder is restored on the next scan as recorded, even while it is not there.

### Reading sorted units

`[units, info] = EphysDataset.readPhyUnits(resultsDir, Name=Value)` is the single reader of phy-format sorter output; `[units, info] = ds.readSortedUnits(Name=Value)` wraps it with the dataset's defaults. The Review tab, `ChronuxDataset.spikes` and the NWB export read through it, so they agree on labels, times, channels and notes. The `.tsv` tables are parsed directly and the spikes grouped by unit once, so a large sort reads quickly.

The two option sets differ:

| Option | `readSortedUnits` | `readPhyUnits` |
| --- | --- | --- |
| results folder | `ResultsDir` option, default `sortingResultsDir()` | the required first argument (or a folder above it, see `resolvePhyDir`) |
| `Groups` | `[]` = all | `[]` = all |
| `IncludeNoise`, `Templates`, `FullTemplates` | `false`, `true`, `false` | same |
| `ChannelMap` | `[]` = `channel_map.npy + 1`, else the identity | same |
| `ChannelNumbers` | not an option: always `ds.ChannelNumbers` | `[]`; only fills `channelNumber` |
| `ChannelNames` | not an option: always `ds.NativeNames` | `[]`; only fills `channelName` |
| `Identity` | not an option: always `ds.unitIdentity()` | `struct([])` = labels without the recording |
| `FsFallback` | `NaN` → `ds.Fs` | `NaN` = error rather than a silent 30 kHz |
| `Quality` | `false`; `true` adds the [quality metrics](#unit-quality) | not an option (`EphysDataset.unitQualityOf`) |

`readSortedUnits` calls `unitIdentity()` **before** reading anything, so a name that cannot label units fails fast and no unit is ever written without its recording.

`units` is one scalar struct with column-aligned fields, one row per unit:

| Field | Meaning |
| --- | --- |
| `unitId` | cluster id as in `spike_clusters.npy` |
| `label` | `<class><id>_<subject>_<yyMMdd>T<HHmm>`, e.g. `su042_1255_260908T1039`; just `<class><id>` without an `Identity` |
| `class` | `su` (phy `good`), `mua`, `noise`, `uns` (`unsorted` or blank), `other` (any other phy label; warning `EphysDataset:readPhyUnits:OtherGroup`) |
| `group` | the phy / Kilosort label as written |
| `notes` | text from `cluster_notes.tsv` next to the sort (`""` when none) |
| `subject`, `recordingStart`, `datasetKey` | the recording the unit came from (`""` / `NaT` / `""` without an `Identity`) |
| `channel`, `channelName`, `channelNumber` | 1-based peak **recording** channel, its native name (`""` without `ChannelNames`) and its hardware number (`NaN` without `ChannelNumbers`). The probe `chanMap` value is `channel − 1`, the `.bin` row |
| `ksChannel` | peak channel among the sorted channels |
| `shank` | from `channel_shanks.npy` (0 when absent) |
| `peakX`, `peakY` | site position of the peak channel in probe units (µm), from `channel_positions.npy` |
| `x`, `y` | template center: site positions weighted by the template's peak-to-peak amplitude, over the channels on the peak channel's shank with at least 25% of the peak amplitude (`NaN` without templates or positions) |
| `nSpikes`, `samples`, `times` | spike count, 0-based int64 samples, and `samples / fs` (recording-relative, the same clock as `readData`'s `t`) |
| `amplitude`, `contamPct` | `cluster_Amplitude.tsv` (else the median of `amplitudes.npy`; Kilosort4's units, from the whitened data), `cluster_ContamPct.tsv` |
| `templateWaveform`, `templateFull`, `templateTimeMs` | the peak-channel template (`templates.npy`, Kilosort4's mean of the unit's spikes in the data it sorted, unwhitened with `whitening_mat_inv.npy` and not scaled by the amplitude), every sorted channel's template (`FullTemplates`), and the time axis (ms; 0 is the sample Kilosort4 puts on the spike time, `nt0min`) |
| `templateUnits` | `"uV"` (unwhitened and divided by `bin_scale` from the run's `settings.json`), `"bin"` (unwhitened, `.bin` units: no `bin_scale`), `"whitened"` (no usable `whitening_mat_inv.npy`) or `""` (no templates read). Unwhitening also undoes Kilosort4's `scale` and `invert_sign` settings |

Per-run scalars on the same struct: `fs`, `resultsDir`, `groupSource` (`"phy"` when phy wrote `cluster_group.tsv`, header `cluster_id<TAB>group`; else `"kilosort"` from `cluster_KSLabel.tsv`; else `"none"`), `curated` (`groupSource` is `"phy"`), `labelFile`, `durationSec` (the last spike), `nChannelsSorted`, `channelMap`, `channelMapSource` (`"manual"` / `"channel_map.npy"` / `"identity"`) and `readAt`.

The second output `info` carries the per-spike arrays for plotting: `spikeSamples`, `spikeClusters`, `spikeAmplitudes`, `spikeUnitIdx` (row into `units`, 0 when the cluster was dropped by the filters), `chanShanks`, `chanPos` and `nUnitsInFile`. [`unitTable`](API-Functions#unittable) turns one or more `units` structs or saved files into a table, with a column per quality metric.

Errors: `EphysDataset:readPhyUnits:NoResultsDir`, `:NoOutput`, `:NoSampleRate`, `:Mismatch`, `:NoClusterLabels`, `:NoGroupMatch`, `:BadIdentity`. Warnings: `:OtherGroup`, `:FsFallback`, `:ChannelMapSize`, `:ChannelMapFallback`, `:UnreadableTsv`.

### readPhyWaveforms

`[W, info] = EphysDataset.readPhyWaveforms(resultsDir, samples, Name=Value)` (static) cuts one window per spike from the binary file the sort's `params.py` names (`dat_path`: the `.bin` `runKilosort` wrote), prepared the way Kilosort4 saw the data before whitening: the sorted channels, each window's channel means removed, the median across the sorted channels subtracted when Kilosort4 did (`do_CAR`), and Kilosort4's zero-phase high-pass (3rd-order Butterworth at `highpass_cutoff`, 300 Hz). The windows line up with the templates — the same channels, time axis and units — and the [Review tab](Review-Tab) draws them.

- `samples` are `spike_times.npy` values, e.g. `units.samples{u}`. `W` is `[nt x nChannels x nSpikes]`; a spike whose window leaves the file is skipped (`info.skipped`).
- `info.units` is `"uV"` when `settings.json` has `bin_scale`, else `"bin"`; Kilosort4's own preprocessed copy (`temp_wh.dat`) is unwhitened like the templates (`"whitened"` without `whitening_mat_inv.npy`).
- A `dat_path` that is not there (the output folder moved) falls back to a file of the same name in the results folder or one of the two folders above it.
- Options: `Channels` (sorted channels, as `units.ksChannel`), `MaxSpikes` (a fixed-seed random subset), `Filter` (default true), `DataFile`. `info`: `samples`, `skipped`, `channels`, `binRows`, `timeMs`, `nt0min`, `units`, `dataFile`, `fs`, `highpassHz`, `car`.
- Errors: `EphysDataset:readPhyWaveforms:NoResultsDir`, `:NoParams`, `:BadParams`, `:NoDataFile`, `:BadChannels`. The high-pass needs the Signal Processing Toolbox.

### Unit labels and identity

A unit label names the recording as well as the cluster, so a unit taken out of its file still leads back to where it came from:

```text
su042_1255_260908T1039
|  |   |    |      `-- recording start, to the minute (yyMMdd T HHmm)
|  |   |    `--------- date
|  |   `-------------- subject
|  `------------------ cluster id, at least 3 digits
`--------------------- class: su | mua | noise | uns | other
```

- `id = EphysDataset.nameIdentity(name, pattern)` (static, never throws) parses a name with [`parseNameTokens`](API-Functions#parsenametokens) and returns `subject`, `recordingStart` (datetime, to the second), `labelSuffix` (`"<subject>_<yyMMdd>T<HHmm>"`), `ok`, `reason` (`""`, `"pattern"`, `"nomatch"`, `"subject"`, `"datetime"`) and `message`.
- The pattern needs a `SubjectID` token and `Date` + `Time` tokens whose formats give year, month, day, hour (`H`) and minute. Two-digit years are 2000-2099. A subject may not contain `_` or white space.
- A lab-wide subject prefix goes in as literal text so it stays out of the label: with `"SUBJ-ID-{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}"`, the recording `SUBJ-ID-1255_260908_103949` has subject `1255`; with the default pattern the same name has subject `SUBJ-ID-1255`.
- `id = ds.unitIdentity()` applies `NamePattern` to `Name`, strips `ok` / `reason` / `message` and adds `datasetKey` (`DatasetKey`, else the normalized absolute folder). When the name cannot label units it throws `EphysDataset:unitIdentity:Pattern`, `:NoMatch`, `:Subject` or `:DateTime`.
- Open Ephys session folders and TDT blocks are named differently; their patterns are `OpenEphysReader.DefaultNamePattern`, `"{SubjectID}_{Date:yyyy-MM-dd}_{Time:HH-mm-ss}*"`, and `TDTReader.DefaultNamePattern`, `"{SubjectID}-{Date:yyMMdd}-{Time:HHmmss}"`. The date and time values are joined with a space before parsing, so formats that both use `-` do not run together.
- The recording time comes from the **name**, not from `AcqDate`.
- Two recordings of one subject starting in the same minute would share labels. `EphysProject.unitIdentities` reports them as `collision`, and the pipeline's `plan()` stops the steps that would write those units.

### Unit notes

Per-unit notes live next to the sort in `cluster_notes.tsv` (`EphysDataset.UnitNotesFile`), phy's format for a custom cluster label: a `cluster_id<TAB>notes` header and one row per cluster. Type them in phy (label a cluster with the field `notes`) or in the Notes column of the app's Review tab; every read picks them up as `units.notes`. A new sort into the same folder sets them aside (`launchSorting`).

- `file = EphysDataset.writeUnitNotes(resultsDir, unitIds, notes)` sets the notes of those clusters, keeps the other rows, turns tabs and line breaks into spaces and removes the row of an empty note. Errors `:Size`, `:NoResultsDir`, `:Write`.
- `[ids, notes, file] = EphysDataset.readUnitNotes(resultsDir)` reads them, returning empty outputs when there is no file.

### Unit quality

`[units, Q] = ds.unitQuality()` (or `ds.readSortedUnits(Quality=true)`) adds to each sorted unit the quality metrics of SpikeInterface's `spikeinterface.metrics.quality`, with its default parameters, as column fields of `units` (`Q` is the same as a table, `unitId` first). [`unitQualityMetrics`](API-Functions#unitqualitymetrics) computes them: `firingRate`, `isiViolationsRatio`, `isiViolationsCount`, `presenceRatio`, `amplitudeCutoff`, `snr`, `driftPtp`, `driftStd`, `driftMad`.

- The span is what Kilosort4 sorted: `tmin` to `tmax` of the sort's `settings.json` over the `.bin` it names, else the recording (`NumSamples`).
- SNR is the template's largest \|value\| on the peak channel (with `templateUnits` `"uV"`) over that channel's noise, measured with `noiseLevels` high-passed at the sort's `highpass_cutoff`, the common reference applied, over 4 chunks.
- The metrics of every cluster and the noise of each channel measured are cached in `<resultsDir>/quality_metrics.json` ([format](File-Formats#unit-quality-metrics-quality_metricsjson)) with the size and time of the files they came from, so a merge or split in phy makes the cache stale. `units.quality` records the settings, the span, how SNR was measured and the cache.
- Options: `ResultsDir`, `Cache` (true), `Noise` (true; false leaves `snr` NaN and reads nothing from the recording), `Metrics` (`unitQualityMetrics` options). `ds.unitQuality(units, info)` takes what `readSortedUnits` returned instead of reading it.
- `[units, Q] = EphysDataset.unitQualityOf(units, info, NumSamples=, NumSamplesSource=, NoiseFcn=, Cache=, Metrics=)` does the same without a dataset (no SNR unless given a `NoiseFcn`).
- Errors and warnings: `EphysDataset:unitQuality:NoInfo`, `:NoLength`, `:NoSpan`, `:Mismatch`; `:CacheNotWritten`, `:NoNoise`.

[`unitQualityPass`](API-Functions#unitqualitypass) says which units meet the good-unit criteria of [`unitQualityCriteria`](API-Functions#unitqualitycriteria) (the pipeline config keeps its own in `Sorting.Quality`); [`writeUnitQualityReport`](API-Functions#writeunitqualityreport) writes `<resultsDir>/quality_report.html`; [`sortSweep`](API-Functions#sortsweep) sorts the dataset once per set of `ExtraSettings` into `<outputFolder>/kilosort4_sweep/<name>` and compares the sorts. The exporters read the units with their metrics by default (`UnitQuality=true`; the pipeline's `Export.UnitQuality`); a sort whose metrics cannot be computed is exported without them, with a warning (`EphysDataset:<exporter>:NoUnitQuality`).

```matlab
[units, Q] = ds.unitQuality();
pass = unitQualityPass(units);                    % the default criteria
writeUnitQualityReport(units);                    % kilosort4/quality_report.html
```

## Derived signals

`[Y, ev, info] = ds.deriveSignals(Name=Value)` reads the whole recording through `readData(Precision="single")` and derives the continuous signals named in `dataTypeOut` (any of `"LFP"`, `"MUA"`, `"SPIKE"`, `"AUX"`; default `"LFP"`). [`intan2matlab`](API-Functions#intan2matlab) is a thin wrapper around it and works through any reader. Every filter runs in double precision, a block of channels at a time, into single outputs.

Processing order:

1. **Read** — the whole recording as single: only `keepAmpChannels` and in that order, except that every channel is read when the common reference is subtracted from any signal (it is taken over the whole recording) and the kept columns are picked after it. `IncludeAux` only when `"AUX"` was requested. Digital events are extracted here at the original rate, named by `labelField` and `lineNames` (`""` / `[]` = `TrialConfig`; see [Digital-line naming](#digital-line-naming)), then passed through `digitalLinePolarity`, so lines listed in `invertedLines` (default `TrialConfig.InvertedLines`) report their **low** runs (onset = falling edge). `info.invertedLines` lists the lines actually inverted.
2. **Reference** — the [common reference](#common-reference) (`referenceTrace`) is subtracted, once, from the signals `referenceSignals` names (default `["MUA" "SPIKE"]`; `[]` for none). The signals taken as recorded are derived first; then the trace is subtracted in place and the referenced ones are derived, so a mix costs one read.
3. **Artifacts** — with `artifactIntervals` (`[k x 2]` recording-relative seconds, half-open; default none) the samples those periods cover (`artifactSamples`) are replaced in the amplifier data, per channel, by a straight line from the mean of the 1 ms before the period to the mean of the 1 ms after it, before any signal is derived (after the reference, for the referenced ones). No filter or resampler then spreads an artifact into its neighbors. AUX and the digital events are not touched. The pipeline passes the dataset's artifact periods when `Signals.BlankArtifacts` is on (the default).
4. **AUX** — the aux (accelerometer) inputs are taken unprocessed, `[nSamples x nAux]` single **volts** at their own rate. A recording without aux inputs leaves `Y.AUX` empty, omits `info.AUX` and warns `EphysDataset:deriveSignals:NoAux`.
5. **LFP** — `resample` to `LFP_Fs`, then, only when `LFP_bpLoHi` is not `[0 Inf]` or `LFP_NotchHz` is non-empty, a 4th-order Butterworth high-/low-/band-pass and a 2nd-order band-stop per notch frequency, designed and applied **at `LFP_Fs`** with `filtfilt` as second-order sections.
6. **MUA** — 4th-order Butterworth band-pass `MUA_bpLoHi` at the original rate (`filtfilt`), `abs`, `resample` to `MUA_Fs`, then `movmean` with a window of `round(MUA_Fs / MUA_IntegrationHz)` samples.
7. **SPIKE** — `resample` to `SPIKE_Fs` (skipped when `Inf` or equal to the original rate), then a 4th-order Butterworth band-pass `SPIKE_bpLoHi` designed at `SPIKE_Fs`.
8. **Bad channels** — the listed columns of the kept data are replaced in every derived signal by interpolation from the probe geometry (`channelLayout` of the `probeFile` option, else of `ProbeFile`; the pipeline passes the probe it sorts with): the inverse-distance weighted mean of the 4 nearest good sites on the same shank. Without a probe layout, and for a channel off the probe or with no good site on its shank, `EphysDataset:deriveSignals:BadChannelGeometry` warns and the channel is interpolated across the neighboring columns (`fillmissing(..., 'makima', 2)`). A negative scalar `-z` auto-flags channels with `abs(zscore(rms(Y.LFP))) > z`, computed on the LFP after any LFP filtering, so it requires `"LFP"` (else `:AutoBadChannelsNeedLFP`) and `zscore`.
9. **Remap** — `channelRemap` reorders the columns of LFP, MUA and SPIKE, and `info.labels` is reordered to match.

Steps 8 and 9 do **not** touch `Y.AUX`: the aux inputs are unaffected by `keepAmpChannels`, `badChannels` and `channelRemap`.

Row k of a signal is at `(k − 1) / info.<type>.Fs`; no time vectors are stored. `info` holds `recordingFolder`, `filenames`, `recordingFormat`, `labels` (in `Y` column order), `origFs`, `invertedLines`, `badChannels` (`columns`, `channels`, `method` per column, `"geometry"` or `"columns"`, and the interpolation `weights`), `reference` (`mode`, `channels`, `signals`), `artifacts` (`intervals`, `fill` = `"line"`, `nSamples`), one sub-struct per requested signal (`Fs`, `nSamples`, `reference`; `LFP` adds `bpLoHi`, `NotchHz`, `NotchBW`, `filter` text; `MUA` adds `IntegrationHz`, `bpLoHi`; `AUX`: `Fs`, `nSamples`, `labels`, `units` = `"volts"`), and `importOptions` — the options actually used, with the rates produced (`SPIKE_Fs` = `origFs` when it was `Inf`) and `badChannels` the columns actually interpolated.

Options are validated before any data is read; band edges are checked against the header rate and again against the rate actually read if the two differ. Errors use `EphysDataset:deriveSignals:*`.

`filtfilt` IIR filtering leaves edge transients at the start and end of the recording: up to about 2 s at each end for a 1 Hz LFP high-pass, longer for lower cut-offs. The interior is unaffected.

### toMat

`out = ds.toMat(Name=Value)` runs `deriveSignals` once and saves `Y`, `events`, `info` and a `conversion` provenance struct. `File` defaults to `<outputFolder>/<Name>_extract.mat`. Every file carries `info.artifacts`, so whatever reads one signal knows which of its rows the erased periods cover.

With `SeparateFiles=true` it writes one file per requested type, named by `EphysDataset.signalFiles`: `<File without .mat>_<TYPE>.mat`, e.g. `SUBJ-ID-1255_260908_103949_extract_LFP.mat`. Each per-type file has the same variables, but `Y` holds only that signal (the other `Y` fields are `single([])`) and `info` only that signal's sub-struct, so any reader of the combined file reads it too. A requested `AUX` that the recording does not have gets **no** `_AUX` file — which is why `EphysDataset.recordedSignalFiles(files)` exists: it drops a missing `_AUX.mat` from a list of expected signal files and keeps every other name whether it exists or not.

`out` fields: `file` (one per file written), `types` (the signal type of each file when `SeparateFiles`, else the types in the one file joined with `+`), `bytes` (per file), `seconds`, `matVersion`, `recordingFormat`, `origFs`, `signals` (struct array of `name`, `nSamples`, `nChannels`, `class`, `Fs`), `events` (struct array of `name`, `count`), `badChannels` (the channels actually interpolated), `reference` and `artifacts` (`info.reference`, `info.artifacts`).

Errors: `EphysDataset:toMat:Exists` when any target exists and `Overwrite` is off, `:MkdirFailed`, and `:ProgressFcn` when a `ProgressFcn` is buried inside `SignalOptions` instead of being passed to `toMat`. `ProgressFcn(nDone, nTotal, message)` counts the save as one extra step; it may throw to abort, and once the file is complete a throw from the final "Done" notification is ignored.

### saveAtomically

`EphysDataset.saveAtomically(outFile, S, matVersion)` is the writer behind `toMat`, `spikesToMat` and `behaviorToMat`. It saves the fields of `S` to `~<name>.partial.mat` next to the target and renames it into place only after `save()` finished **without any warning** and every variable is confirmed present with `whos -file`. Otherwise the partial file is deleted and the error propagates, so a failed or canceled run never leaves a complete-looking file. (`save()` reports a variable it could not store — for example over 2 GB with `-v7` — as a warning and omits it; that is treated as a failure here.) `exportNWB` writes its own format the same way: a partial file, renamed when complete.

| Error | Raised when |
| --- | --- |
| `EphysDataset:saveAtomically:MkdirFailed` | the output folder could not be created |
| `EphysDataset:saveAtomically:SaveWarning` | `save()` raised a warning, so the output was discarded |
| `EphysDataset:saveAtomically:SaveIncomplete` | the saved file is missing a variable |
| `EphysDataset:saveAtomically:MoveFailed` | the partial file could not be renamed into place |

## Spikes file and exports

Every writer records where its output came from (`ephysProvenance`: the code version, and the run and config when the pipeline wrote it) in the file: `conversion.provenance` in `.mat` outputs, the JSON of the `.bin` sidecar, `settings.json` and the NWB `notes`. The writers take a `Provenance=` option; the pipeline passes its run's ([Provenance](File-Formats#provenance)). The `conversion` struct of the `.mat` outputs also carries the dataset's `tags`, `variables` (a struct of the values) and `variableInfo` (a table of their definitions), and the NWB `notes` hold the tags and variables as JSON ([Tags and variables](#tags-and-variables)).

### spikesToMat

`out = ds.spikesToMat(Name=Value)` writes `<outputFolder>/<Name>_spikes.mat` with threshold detections over the whole recording, one entry per channel ([format](File-Formats#spikes-mat-ephysdatasetspikestomat-the-spikes-step)). Sorted units are **not** part of it: they stay in the sorting folder, read with `readSortedUnits`.

| Option | Default | Meaning |
| --- | --- | --- |
| `DetectOptions` | `struct()` | `detectSpikes` options (`Filter`, `Band`, `ThresholdMethod`, `Threshold`, `ThresholdScope`, `Waveforms`, `WindowMs`, `MaxChunkSamples`, `UseParallel`, `MaxWorkers`, ...). It may **not** contain `Fs`, `ChannelOrder`, `ProgressFcn`, `Files` or `ArtifactIntervals` (`EphysDataset:spikesToMat:DetectOption`) |
| `Channels` | `[]` (all) | 1-based recording channels to detect on, in order (`:Channels` when out of range) |
| `ArtifactMode` | `"reject"` | what detection does with the artifact periods: `"reject"` detects on the recording as read and drops the events inside a period (an event at `t` when `round(t*Fs)` is one of the period's samples); `"erase"` erases the periods first (`detectSpikes`' `ArtifactIntervals`), so they stay out of the thresholds and no artifact rings into its neighbors; `"none"` ignores them |
| `ArtifactIntervals` | `NaN` = `ds.artifactIntervals()` | `[k x 2]` seconds; `[]` = none |
| `File`, `MatVersion`, `Overwrite`, `ProgressFcn`, `Provenance` | as `toMat` | |

Variables: `detected` (`ts`, `wf`, `info`, `channels`, `channelNames`, and `detection` with the options used, `artifactMode`, the intervals applied and `nRejectedArtifact` per channel; after an erase, `info.artifacts` holds the periods and the samples erased) and `conversion`. The file is rewritten whole. `out` fields: `file`, `bytes`, `seconds`, `nChannels`, `nDetected` (per channel), `nRejectedArtifact` (per channel) and `matVersion`.

Behavior data is never stored here; it has its own file.

The pipeline's Export step writes one format, NWB 2 (`EphysPipelineConfig.ExportFormats`). The inputs of the analysis toolboxes (Chronux, FieldTrip, kCSD-python, ...) and trial-aligned epochs are made by the [dataset browser](API-DatasetBrowser), not by a dataset method.

### exportNWB

`out = ds.exportNWB(Name=Value)` writes `<outputFolder>/<Name>.nwb`, an [NWB 2](https://www.nwb.org) file, through Python. MATLAB stages the data next to the file (`stage.json` with the structure and texts, `stage.npz` with the numbers, one `.npy` per signal); then [`nwb_export.py`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/python-drivers.md#nwb_exportpy) builds the file with pynwb and checks it with nwbinspector, which writes its findings to `<Name>_nwbinspector.json`. The file is written as `~<name>.partial.nwb` and renamed when complete; the staging folder is deleted afterwards. It needs a Python with pynwb and nwbinspector ([Installation](Installation)), and no MATLAB toolbox.

The file holds the electrodes (on the probe, with `interpolated` for the bad channels), the LFP / MUA / SPIKE signals as the extract holds them (µV, `conversion` 1e-6), the AUX inputs, the sorted units (with the quality metrics under SpikeInterface's names), the paired Epsych2 trials, each digital line's pulses, the erased artifact periods as `invalid_times`, and the session metadata ([NWB export](File-Formats#nwb-export-ephysdatasetexportnwb-the-export-step)). NWB holds one clock, so trial and pulse times are moved to the continuous clock, `(round(t*Fs) − 1)/Fs`. Threshold-detected spikes are not exported. Nothing is made up for metadata that is not given: give the subject's species, sex and age in `Metadata`, or nwbinspector reports them.

| Option | Default | Meaning |
| --- | --- | --- |
| `File` | `<outputFolder>/<Name>.nwb` | target |
| `Extract` | `""` | `<Name>_extract.mat`, or the `<Name>_extract_<TYPE>.mat` files present; several files are merged (`Y` / `info` signals from every file, everything else from the first; with `Signals`, the per-type files of other signals are not read); a `toMat`-shaped struct also works |
| `Signals` | `[]` = all present | subset of `["LFP" "MUA" "SPIKE" "AUX"]` |
| `Units` | `[]` | the associated sorted units when present; a units struct; or `false` |
| `Groups` | `["good" "mua"]` | phy labels kept when reading units |
| `UnitQuality` | `true` | read the units with their [quality metrics](#unit-quality) |
| `Sources` | `struct()` | provenance (`extractFile`, `sortingDir`) of inputs passed as structs; `EphysPipeline.runExport` reads a dataset's inputs once and passes them this way |
| `Events` | `true` | include the digital-input events (with the behavior file's derived events) |
| `Trials`, `Behavior` | `true`, `""` | the paired trials of `<Name>_behavior.mat` when it exists, of another behavior file, or of a `behaviorStruct` |
| `ProbeFile` | `""` = the dataset's | the probe that places the electrodes (the pipeline passes `probeFor(d)`) |
| `Metadata` | `struct()` | the pipeline config's `Export.NWB` fields (`SessionDescription`, `Experimenter`, `Lab`, `Institution`, `Species`, `Sex`, `Age`, `TimeZone`, `SessionStartTime`, ...) |
| `PythonExe`, `CondaEnv` | `""` = the dataset's | a Python with pynwb and nwbinspector |
| `Inspect` | `true` | run nwbinspector |
| `KeepStaging`, `StageOnly` | `false` | keep the staging folder; write it and stop (no Python; `out.stage`) |
| `Overwrite`, `Provenance` | `false`, `[]` | replace an existing file; the run's `ephysProvenance` |

`out` has `file`, `bytes`, `seconds`, `signals`, `nElectrodes`, `nUnits`, `nTrials`, `nTrialsLeftOut`, `trialColumnsLeftOut`, `nEventLines`, `sessionStartTime`, `inspector` (a table of nwbinspector's findings), `inspectorFile`, `versions` (Python's packages), `sources` and `command`. Findings of importance `ERROR`, `PYNWB_VALIDATION` or `CRITICAL` warn (`EphysDataset:exportNWB:Inspector`). Errors: `EphysDataset:exportNWB:NoExtract` (the extract file(s) do not exist: run `toMat` first), `:Extract` (not a path or a `toMat`-shaped struct, or a file without `Y` / `info`), `:SignalMissing`, `:Units`, `:Exists`, `:NoPython`, `:ScriptMissing`, `:NoStartTime`, `:BadTimeZone`, `:NoBehavior`, `:Python` (the driver's message); the warning `:NoUnitQuality` says the units' quality metrics could not be computed and they are exported without them.

## Behavior and trials

`BehaviorFile` is the associated Epsych2 session `.mat`. It is set by the app, by the pipeline's behavior step, by a project scan (`associateFolderBehavior`) or by hand, recorded in the manifest (`behavior`: `file`, `exists`, `subject`, `start_time`, `n_trials`, `pairing`) and restored on the next scan as recorded, even while the file is not there (the behavior step then reports it missing and pairs nothing). Without a session, a TDT block's epocs can give the trials.

| Method | Behavior |
| --- | --- |
| `[src, store] = ds.behaviorSource()` | where the trials come from: `"epsych2"` (a session is associated, also while its file is not there; it always wins), `"epocs"` (a TDT block whose `TrialConfig.TrialLine`, by its final name, is the epoc store `store`) or `""` |
| `[trials, info, meta] = ds.readBehavior()` | `readEpsychSession(BehaviorFile)`, or a TDT block's epoc trials (one per epoc of the trial store, a column per other epoc store; `meta.file` is `""`); errors `EphysDataset:readBehavior:NoFile` when there is neither |
| `b = ds.behaviorStruct(Pairing=P)` | one struct (`trials`, `info`, `meta`, `file`, `subject`, `startTime`, `nTrials`, `pairing`), or `[]` when no session is associated or its file is gone (and the trials do not come from TDT epocs). Without `Pairing`, `pairing` is `[]` |
| `out = ds.behaviorToMat(File=, MatVersion=, Overwrite=, Pairing=, Provenance=)` | saves that struct as the `behavior` variable of `<outputFolder>/<Name>_behavior.mat` (plus `conversion`). `out`: `file`, `bytes`, `seconds`, `behaviorFile`, `nTrials`, `paired` |
| `tf = ds.associateFolderBehavior()` | sets `BehaviorFile` when none is associated and the recording folder holds exactly one Epsych2 session file (a `.mat` with `Data` and `Info`) at its top level — where the [Copy tab](Copy-Tab) puts it, or its stitched file. None changes nothing; several change nothing and warn (`EphysDataset:associateFolderBehavior:SeveralBehaviorFiles`). Called by `EphysProject.refresh`, which writes the manifest; `true` when it set the file |
| `E = ds.digitalEvents(LabelField=, LineNames=, Relabel=, Cache=, Refresh=, ProgressFcn=)` | the digital-input events, cached next to the outputs |
| `P = ds.pairTrials(Cuts=, Events=, Warn=, ProgressFcn=)` | pairs the session's trials, in order, with `TrialConfig.TrialLine`; epoc trials pair one to one with their own line, and a new such result is `approved` (`autoApproved`) |
| `[file, saved] = ds.setTrialPairing(P, "unreviewed"\|"approved", Auto=)` | records the cuts in the manifest; `Auto=true` marks an approval as automatic (`auto_approved`). `ds.setTrialPairing([])` clears them. An existing `<Name>_behavior.mat` that does not carry this record is rewritten with `P`, so the status the analysis reads follows every approval (`file`, `""` when none was rewritten; a failed rewrite warns `EphysDataset:setTrialPairing:BehaviorFile`). `saved` says whether the manifest was written |
| `[P, tf] = ds.autoApproveTrialPairing(P)` | records `P` as approved and automatic when it is not approved yet, cuts nothing, and the session has as many trials as the trial line has intervals (at least one); `P` comes back with `status`, `autoApproved`, `recorded` and `stale` updated. Anything else is left for review. `Behavior.AutoApprove` turns it on for the behavior step and the [Trials tab](Trials-Tab) |

`<Name>_behavior.mat` is the **only** output that carries behavior data; the extract and spikes files do not. `behaviorToMat` errors `:NoFile` without an associated session and `:Exists` when the target exists and `Overwrite` is off.

With `Pairing=P` the trials table gains the pairing columns and `behavior.pairing` the summary (`status`, `autoApproved`, `trialLine`, `invertedLines`, `Fs`, `nSamples`, `signalFs`, `nTrials`, `nIntervals`, `nPaired`, `cutTrials`, `cutIntervals`, `countMismatch`, `warnings`, `partialIntervals`, `unpairedTrials`, `unpairedIntervals`, `fingerprint`, `summary`, `conventions`). A pairing whose trial count does not match the session, or that would add a column the session already has, raises `EphysDataset:behaviorStruct:Pairing`.

`digitalEvents` returns `events` (one field per line, `[k x 2]` seconds, high runs as recorded), `Fs`, `nSamples`, `digInNames` (the final line names), `digInNativeNames`, `digInDefaultNames` (the names without `LineNames`) and `source` (`"cache"` or `"read"`). The events come from `EphysReader.readDigitalEvents` (with `ProgressFcn` forwarded to the reader), which the built-in readers implement by decoding only the digital inputs. The cache is `<outputFolder>/<Name>_events.mat` and holds the reader's **native-keyed** events, fingerprinted by the reader kind, the file list and the sample count; the lines are named after loading ([Digital-line naming](#digital-line-naming)), so changing `LabelField` or `LineNames` never re-reads the recording. `Relabel=false` returns the native-keyed events. A cache that cannot be written warns `EphysDataset:digitalEvents:Cache`.

`pairTrials` returns the `pairEpsychTrials` result plus `status` (`"approved"` / `"unreviewed"`), `source` (`behaviorSource`), `autoApproved`, `recorded`, `stale`, `fingerprint`, `digInNames` and `eventsSource`. `Cuts` is `"recorded"` (default: reuse `TrialPairing`'s cuts while the fingerprint matches), `"none"`, or a struct with fields `trials` and `intervals`, each `[fromStart fromEnd]`; anything else raises `EphysDataset:pairTrials:Cuts`. Nothing is written until `setTrialPairing`, which stores `status`, `auto_approved`, `cut_trials`, `cut_intervals`, `fingerprint`, `trial_line`, `summary` and `updated` and rewrites the manifest. `EphysDataset.normalizeTrialPairing(p)` turns a manifest block back into a record, returning `struct([])` for anything unusable.

The pairing rules themselves — in-order pairing, count mismatches, cuts from either end, partial edge intervals, per-line polarity, auto approval — are on [Behavior and trial pairing](Behavior-and-Trial-Pairing).

## Manifest

The manifest is a JSON state file at `<Folder>/<Name>_manifest.json` — in the **recording folder**, not `OutputDir`. Its schema is `EphysDataset.ManifestSchema`; the field-by-field layout is on [File formats](File-Formats#dataset-manifest). `ManifestViewerApp(ds)` shows it in a window ([API: ManifestViewerApp](API-ManifestViewerApp)).

| Method | Behavior |
| --- | --- |
| `f = ds.manifestFile()` | the path |
| `m = ds.manifestStruct()` | the snapshot: `schema`, `name`, `folder`, `recording_format`, `reader` (`"intan"`, `"binary"`, `"openephys"`, `"tdt"`), `updated`, `metadata` (with `gaps` and `dropped_channels`), `probe`, `exclude_channels`, `tags`, `variables`, `variable_history`, `reference_exclude` (`channels`, `source`), `bad_channels`, `manual_artifacts`, `artifact_adjustments`, `artifacts` (`artifactsManifest()`), `processing` (from `Processing`), `bin`, `kilosort` (the run in `kilosortDir()`, `DatasetTracker.kilosortRunAt`), `sorting` (`sortingStruct()`), `behavior` (`behaviorManifest()`) and `custom` when there is one. The associations (probe, sorting, behavior) are written as recorded, with `exists` saying whether their file or folder is there now |
| `tf = ds.writeManifest()` | writes it through `writeJsonFile` (temp file + rename); `tf` is true when it did. A manifest file it cannot read (not JSON, or an unknown schema such as a newer version's) is never replaced: it warns `EphysDataset:writeManifest:Kept`. Other failures only warn (`:Failed`). When another session (the app, another MATLAB, `writeManifestTags`) saved the file since this object last read or wrote it, the file is read back first and what this object did not change since (tags, variables one by one, manual periods, probe, exclusions, pairing, sorting folder, `Custom`, each `Processing` record) takes the file's value. The file's `custom` block ([`addToManifest`](Working-with-Datasets#add-your-own-fields-to-the-manifest)) is carried over as it is |
| `[tf, why] = ds.applyManifest()` | restores state from the file; `tf` is true when one was found and read, `why` says why one was ignored (`"not valid JSON"`, `"unknown schema ..."`, with the warning `EphysDataset:applyManifest:Unreadable` or `:Schema`) |
| `[m, why] = EphysDataset.readManifest(file)` | static; decodes a manifest, or says why it cannot be used (`"missing"`, `"not valid JSON"`, `"unknown schema ..."`) |
| `s = ds.artifactsManifest()` | the `artifacts` block: the interval file `artifactsFile()` (`<outputFolder>/<Name>_artifacts.json`, the pipeline's cache of the detection) with its counts, the numbers of manual and moved artifacts, and `handling` (`ArtifactHandling`) |

`applyManifest` restores exactly:

| Restored | Condition |
| --- | --- |
| `ProbeFile` | the path is non-empty (restored as recorded, even while the file is not there) |
| `ExcludeChannels` | always (parsed with `parseChannelList`) |
| `Tags` | always; invalid tags are dropped with the warning `EphysDataset:applyManifest:Tags` |
| `Variables` (and their history) | always; invalid variables are dropped with the warning `EphysDataset:applyManifest:Variables` |
| `ReferenceExclude`, `ReferenceExcludeSource` | `reference_exclude` has `channels` and a `source` of `""`, `"suggested"` or `"manual"` |
| `BadChannels`, `BadChannelsSource` | `bad_channels` has `channels` and a valid `source` |
| `ManualArtifacts` | the stored value is a `[k x 2]` numeric array (a single period stored as `[t0 t1]` is accepted) |
| `ArtifactAdjustments` | the stored value is a `[k x 4]` numeric array (a single row is accepted) |
| `SortingDir` | `sorting.source` is `"manual"` and `results_dir` is non-empty (restored even while the folder is not there; `sortingMissing()`) |
| `BehaviorFile` | the path is non-empty (restored even while the file is not there) |
| `TrialPairing` | `behavior.pairing` normalizes to a usable record |
| `Processing`, `Custom` | the `processing` records and the `custom` block, as written |

Nothing else is restored. Header metadata is always re-parsed rather than trusted, `ArtifactConfig` belongs to the pipeline config, and the `artifacts` block is written for reading only; the `processing` records say what was applied to each output and are never applied back. Only schema `/2` is read: a manifest of another schema is left as it is (`EphysDataset:writeManifest:Kept`) for you to fix or delete.

### Tags and variables

Tags and variables are metadata the user puts on a dataset; no step reads them, and they are written beside the other per-dataset metadata in every output. `ds.Tags` holds short lowercase labels ([`TagSet`](API-TagSet) keeps every rule); `ds.Variables` holds named values, each with a `label`, a `value` (one number or text), optional `units` and `description`, and when it was created and last updated ([`DatasetVariables`](API-DatasetVariables) keeps every rule). Only the latest value is kept; the manifest's `variable_history` notes each change and who made it. The apps edit them in [`TagDialog`](API-TagDialog) and [`VariableDialog`](API-VariableDialog).

```matlab
ds.Tags = TagSet.add(ds.Tags, 'pilot');
s = ds.Variables;
s.probeDepth = DatasetVariables.entry("Probe Depth", 1200, Units="µm");
ds.setVariables(s);                  % logged as created; Renamed=[old new] logs a rename
ds.writeManifest();

% the same in the manifest alone (a dataset, its folder or the file; no recording needed)
writeManifestTags("S:\outputs\subjA_260101_120000", ["ofc" "cohort-3"]);
writeManifestVariables("S:\outputs\subjA_260101_120000", Name="probeDepth", Value=1250);
writeManifestVariables(ds, Remove="probeDepth");
```

## Probe layout

```matlab
L = ds.channelLayout();
L = ds.channelLayout(ProbeFile=f);   % another probe: the one used when the dataset has none
```

`channelLayout` places the amplifier channels on the probe in `ProbeFile`, or in the file given with `ProbeFile=` (the probe a dataset is used with when it has none of its own, `EphysPipeline.probeFor`). The result has one entry per channel, in recording order (the columns `readChunkUV` and `readWindowUV` return): `hasProbe`, `shank` (the channel's `kcoords`, 1 when the probe has none; `NaN` off the probe), `x` / `y` (the site's `xc` / `yc` in µm), `order` (by shank, then from the top of the shank down, then left to right; channels off the probe last) and `shanks`. `chanMap` values are `.bin` rows, 0-based: channel `c` sits at the site whose `chanMap` value is `c − 1`, as Kilosort4 and `readPhyUnits` read the probe, whatever the hardware numbers. A probe without `xc` / `yc` warns (`EphysDataset:channelLayout:BadProbe`) and leaves every channel off it. The Artifacts tab draws its lanes in this order, and `deriveSignals` places the bad channels it interpolates with it.

## Helpers, statics and constants

| Member | Returns |
| --- | --- |
| `ds.outputFolder()` | `OutputDir`, or `Folder` when it is `""` |
| `ds.outputs(Name=Value)` | a [`DatasetOutputs`](API-DatasetOutputs) over this dataset's extract, spikes, behavior and NWB files, sorted units and manifest, each loaded when its property is read. Takes the `DatasetOutputs` options `SearchDirs`, `Recursive`, `CacheData`, `AutoRefresh` |
| `ds.tracker()` | a [`DatasetTracker`](API-DatasetTracker) inventory of `outputFolder()`, built with `ReaderOptions` (an empty tracker when the folder does not exist yet) |
| `ds.requireReader(what)` | no-op, or `EphysDataset:NoReader` naming the caller |
| `[scale, source] = ds.binScale(dtype)` | the `.bin`'s units per microvolt and why ([Writing the .bin](#writing-the-bin-tobin)) |
| `ds.isRecordingFile(files)` | whether any of the full paths is one of the recording's own files |
| `ds.isOwnSource(folder)` | whether the source folder an output recorded is this recording's: `Folder`, or a path ending with `DatasetKey`, so outputs still count after the project moved |
| `EphysDataset.detectFormat(folder, ReaderOptions=)` | the `RecordingFormat` of the reader that claims the folder, `"unknown"` when none does |
| `EphysDataset.relabelEvents` / `parseLineNames` | digital-line naming, see [Digital-line naming](#digital-line-naming) |
| `EphysDataset.silencedFraction(iv, duration)` | share and seconds of a recording covered by artifact intervals, see [the silencing limit](#explicit-interval-lists-and-the-silencing-limit) |
| `EphysDataset.mergeIntervals(iv)` | the sorted union of half-open `[k x 2]` second intervals, the rule of `artifactIntervals` |
| `EphysDataset.artifactSamples(iv, Fs, nSamp)` | the `[first last]` 1-based rows a period replaces at the recording rate |
| `EphysDataset.intervalRows(iv, Fs, nRows)` | the rows of a signal at any rate whose sample period overlaps a period (a period shorter than one row still marks one) |
| `EphysDataset.overlapsIntervals(tStart, tStop, iv)` | which closed windows touch a period (the analysis `epochTable`) |
| `EphysDataset.parseChannelList(s)` | a sorted, unique, positive integer row vector from a numeric vector or text such as `"1,3,5-8"`, `"1 3 5:8"` or `"[1:4 9]"` (parsed, never evaluated; anything else gives `[]`) |
| `EphysDataset.formatChannelList(ch)` | the compact `"1,3,5-8"` form |
| `EphysDataset.pathKey(p)` | paths as comparable keys: `/` separators, no trailing separator, lower case on Windows |
| `EphysDataset.signalFiles(file, types)` | the per-type file names `toMat(SeparateFiles=true)` writes |
| `EphysDataset.recordedSignalFiles(files)` | that list minus an `_AUX.mat` that was not written |
| `EphysDataset.normalizeArtifactConfig` / `normalizeTrialPairing` | fill missing fields from the defaults, drop unknown ones |
| `EphysDataset.defaultArtifactConfig` / `defaultTrialConfig` | the default configuration structs |

Constants:

| Constant | Value | Use |
| --- | --- | --- |
| `ManifestSchema` | `"intan-dataset-manifest/2"` | written by `manifestStruct` |
| `ManifestSchemasAccepted` | `ManifestSchema` | the only manifest schema `applyManifest` reads |
| `DefaultNamePattern` | `"{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}"` | the default `NamePattern` (Intan RHX names); Open Ephys folders and TDT blocks use their reader's `DefaultNamePattern` |
| `DefaultScale` | `1/0.195` | `.bin` units per microvolt when the recording's own resolution cannot be used |
| `UnitNotesFile` | `"cluster_notes.tsv"` | the per-unit notes file next to a sort |
| `MaxSilencedFraction` | `0.5` | the largest share of a recording sorting may erase as artifacts |
| `MinReferenceChannels` | `5` | fewer channels in the common reference warn |
| `SortExitMarker` | `"ks4_exit.txt"` | the empty file a background Kilosort4 run leaves once its process exits |

## Error identifiers

Errors raised by the reader layer carry that reader's prefix, not `EphysDataset:`.

| Identifier | Raised when |
| --- | --- |
| `EphysDataset:NoFolder` | the constructor folder does not exist |
| `EphysDataset:NoReader` | no registered reader recognizes the folder (`requireReader`) |
| `EphysDataset:readData:NoFiles`, `EphysDataset:toBin:NoFiles`, `EphysDataset:detectSpikes:NoFiles`, `EphysDataset:analyzeArtifacts:NoFiles`, `EphysDataset:noiseLevels:NoFiles`, `EphysDataset:deriveSignals:NoFiles` | the folder holds no recording files |
| `IntanReader:refreshMetadata:RateMismatch` | the sample rate changes between files |
| `IntanReader:refreshMetadata:ChannelsDropped` | warning: the files do not all hold the same amplifier channels; those not in every file are left out (`DroppedChannels`) |
| `EphysDataset:toBin:ChannelMismatch`, `EphysDataset:noiseLevels:ChannelMismatch` | the amplifier channel count changes between chunks |
| `IntanReader:refreshMetadata:PartialBlock` | warning: a truncated trailing data block; only whole blocks are counted |
| `IntanReader:readData:NoData` | warning: a traditional file with no amplifier data was skipped |
| `IntanReader:splitLayout:NoHeader` / `NoAmplifier` / `NoChannels` / `NotSplit` | a split recording is incomplete |
| `IntanReader:readData:BadKeepChannels`, `IntanReader:readSplitAll:BadKeepChannels`, `BinaryReader:BadKeepChannels`, `OpenEphysReader:BadKeepChannels`, `TDTReader:BadKeepChannels` | `KeepChannels` is out of range |
| `BinaryReader:BadDescriptor` / `NoDescriptor` / `NoDataFile` / `BadDtype` | `recording.json` is missing, malformed or names an unknown dtype |
| `OpenEphysReader:*`, `TDTReader:*` | Open Ephys session and TDT block problems (no node / stream / recording, several recordings, a stream without a gain, unreadable files); listed on [API: Readers](API-Readers) |
| `EphysDataset:LineNames`, `EphysDataset:relabelEvents:Duplicate` | a malformed `LineNames` entry, or two lines ending with the same name |
| `EphysDataset:BadArtifactIntervals` | an `ArtifactIntervals` option that is not `[k x 2]` |
| `EphysDataset:filterContinuous:CutoffAboveNyquist` / `BadCutoff` / `BadBand` / `NoFs` | bad filter arguments |
| `EphysDataset:applyReference:NoChannels` / `BadMode`, `EphysDataset:suggestReferenceExclude:Bounds` | a common reference over no channel, an unknown `Reference`, or a reversed noise-floor band |
| `EphysDataset:prepareReference:FewChannels` / `SuggestionNotApplied` | warnings: a reference over fewer than `MinReferenceChannels`, or a suggestion that would leave too few |
| `EphysDataset:detectArtifacts:NoFs` / `BadChannels`, `EphysDataset:measureArtifacts:BadRows` / `BadChannels` / `BadCommonModeX` / `NoFs` | bad detection arguments |
| `EphysDataset:blankArtifacts:SizeMismatch` / `BadNoiseLevels` / `NoFs` / `BadContext` | the mask or the noise-fill arguments do not fit the data |
| `EphysDataset:analyzeArtifacts:BadChannelOrder`, `EphysDataset:noiseLevels:BadChannelOrder` / `NoData` | `ChannelOrder` out of range, or nothing to measure |
| `EphysDataset:setArtifactAdjustment:Bounds` / `Empty` | moved bounds that are malformed or keep no sample |
| `EphysDataset:resolveFilterOptions:Cutoff` / `Order` | the resolved filter settings are unusable |
| `EphysDataset:detectSpikes:NoThreshold` / `BadThreshold` / `BadPercentile` | `Threshold` missing or out of range for the method |
| `EphysDataset:detectSpikes:BandAboveNyquist` / `BadBand` / `BadWindow` / `RowVector` / `NoFs` / `ProgressFcn` | a bad band, window, rate or `ProgressFcn`, or `X` passed as a row vector |
| `EphysDataset:detectSpikes:NoData` / `NoAmplifierData` | nothing to detect on |
| `EphysDataset:detectSpikes:BlockOption` / `FsNotAllowed` | a whole-recording option with a data block, or `Fs` without one |
| `EphysDataset:detectSpikes:BadChannelOrder` / `ChannelMismatch` / `ChunkSizeMismatch` | `ChannelOrder` out of range, or a chunk that does not match the plan |
| `EphysDataset:detectSpikes:DegenerateThreshold` / `NoiseBeyondRange` | warnings: a channel whose threshold was set to `Inf`, or a recording-wide statistic beyond the histogram |
| `EphysDataset:<method>:SerialFallback` | warning: `UseParallel` was ignored (`detectSpikes`, `artifactIntervals`, `analyzeArtifacts`, `noiseLevels`) |
| `EphysDataset:toBin:BadChannelOrder` / `BadDtype` / `BadNoiseBand` / `BadNoiseLevels` / `OpenFailed` / `NoDataWritten` | `.bin` writing refused or failed |
| `EphysDataset:toBin:WouldOverwriteRecording`, `EphysDataset:matrixToBin:WouldOverwriteRecording` | the `.bin` or its sidecar is one of the recording's own files |
| `EphysDataset:toBin:Clipping` / `NoData` / `AdjustmentsIgnored` / `MetaWriteFailed` | warnings: samples saturated the integer range, an empty chunk, moved bounds not applied by `toBin`'s own detection, or the sidecar could not be written |
| `EphysDataset:runKilosort:NoPython` / `NoProbe` / `ProbeMissing` / `BadProbe` / `BinMissing` / `ScriptMissing` / `UnknownBinMeta` / `SettingsWriteFailed` | run prerequisites missing, a probe Kilosort4 could not read, or `settings.json` could not be written |
| `EphysDataset:runKilosort:MostlySilenced` / `AllExcluded` / `BadShankSpacing` | the artifact list covers more than `MaxSilencedFraction`, every site is excluded, or a bad `shank_spacing` |
| `EphysDataset:runKilosort:ProbeChannelMismatch` / `BinMetaUnknown` / `BadSidecar` | warnings: the probe's channel count differs from `n_chan_bin`, or a given `.bin`'s sidecar is missing or unreadable |
| `EphysDataset:launchSorting:DryRun` / `BadDevice` / `LaunchFailed` / `SetAsideFailed` | a dry run's result, a bad torch device, a background launch that did not start, or an earlier sort's curation that could not be moved aside |
| `EphysDataset:launchSorting:NonZeroExit` | warning: a blocking run exited non-zero |
| `EphysDataset:deriveSignals:dataTypeOut` / `NoData` / `KeepChannels` / `BadChannels` / `NameList` / `referenceSignals` / `ResampleRatio` / `LFP_bpNyquist` / `LFP_bpLoHiOrder` / `LFP_Notch` / `MUA_bpNyquist` / `MUA_bpLoHiOrder` / `SPIKE_bpNyquist` / `SPIKE_bpLoHiOrder` / `AutoBadChannelsNeedLFP` / `ProgressFcn` | bad derive options, or nothing to read |
| `EphysDataset:deriveSignals:NoAux` / `BadChannelGeometry` | warnings: `"AUX"` was requested but the recording has no aux inputs, or a bad channel interpolated across columns instead of the probe |
| `EphysDataset:toMat:Exists` / `MkdirFailed` / `ProgressFcn` | output refused, folder not creatable, or `ProgressFcn` passed inside `SignalOptions` |
| `EphysDataset:saveAtomically:SaveWarning` / `SaveIncomplete` / `MkdirFailed` / `MoveFailed` | an atomic `.mat` write failed and was discarded |
| `EphysDataset:spikesToMat:Exists` / `MkdirFailed` / `DetectOption` / `Channels` | spikes-file options refused |
| `EphysDataset:exportNWB:*` | see [exportNWB](#exportnwb) |
| `EphysDataset:readPhyUnits:NoResultsDir` / `NoOutput` / `NoSampleRate` / `Mismatch` / `NoClusterLabels` / `NoGroupMatch` / `BadIdentity` | sorted output missing or inconsistent |
| `EphysDataset:readPhyWaveforms:NoResultsDir` / `NoParams` / `BadParams` / `NoDataFile` / `BadChannels` | no sort, no usable `params.py`, the sorted `.bin` not found, or a channel that was not sorted |
| `EphysDataset:unitQuality:NoInfo` / `NoLength` / `NoSpan` / `Mismatch` | quality metrics without the per-spike arrays, the sorted length or span, or with units not in the sort |
| `EphysDataset:unitIdentity:Pattern` / `NoMatch` / `Subject` / `DateTime` | the dataset name cannot label sorted units |
| `EphysDataset:writeUnitNotes:Size` / `NoResultsDir` / `Write` | notes and ids do not pair up, or the file cannot be written |
| `EphysDataset:readBehavior:NoFile`, `EphysDataset:behaviorToMat:NoFile` / `Exists` / `MkdirFailed` | no associated session, or the behavior file is refused |
| `EphysDataset:behaviorStruct:Pairing`, `EphysDataset:pairTrials:Cuts` | a pairing that does not fit the session, or bad `Cuts` |
| `EphysDataset:associateFolderBehavior:SeveralBehaviorFiles`, `EphysDataset:setTrialPairing:BehaviorFile`, `EphysDataset:digitalEvents:Cache` | warnings: several session files in the folder, a behavior file that could not be rewritten, or an events cache that could not be written |
| `EphysDataset:channelLayout:BadProbe` | warning: a probe without a usable layout |
| `EphysDataset:applyManifest:Schema` / `Unreadable` / `Tags` / `Variables`, `EphysDataset:writeManifest:Kept` / `Failed` | warnings: a manifest that is ignored or kept, invalid tags or variables dropped, or a manifest that could not be written |
| `DatasetVariables:BadName` / `BadLabel` / `BadValue` / `BadUnits` / `BadDescription` / `Duplicate` | `setVariables` or `writeManifestVariables` got a variable that is not valid; nothing changes |

## Related

- [Working with datasets](Working-with-Datasets) — the scripting-level walkthrough.
- [Readers](API-Readers) — `EphysReader`, `IntanReader`, `BinaryReader`, `OpenEphysReader`, `TDTReader` and the registry.
- [Pipeline configs](Pipeline-Configs) — the `Acquisition`, `Reference`, `Artifacts`, `Signals`, `Spikes`, `Behavior`, `Sorting` and `Export` settings pushed onto datasets or passed to their methods.
- [File formats](File-Formats) — every schema this class writes.
- [Kilosort4 notes](Kilosort4-Notes), [Python drivers](https://github.com/dstolz/ephys_analysis/blob/main/documentation/python-drivers.md) — the sorting driver, `shank_spacing` and `whitening_range`, and the NWB driver.
- [Behavior and trial pairing](Behavior-and-Trial-Pairing), [Analysis toolbox exports](Analysis-Toolbox-Exports), [DatasetOutputs](API-DatasetOutputs), [ManifestViewerApp](API-ManifestViewerApp).
- [TagSet](API-TagSet), [DatasetVariables](API-DatasetVariables) — the rules for tags and variables.

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [pipeline/@EphysDataset/EphysDataset.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/EphysDataset.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Folder` | `(1,1) string` = `""` |  | recording folder |
| `Files` | `(1,:) string` = `string.empty(1,0)` |  | recording files (relative to Folder), from the reader |
| `Name` | `(1,1) string` = `""` |  | dataset name (defaults to folder name) |
| `RecordingFormat` | `(1,1) string` = `"unknown"` | SetAccess=protected | On-disk layout of the recording, from its reader (see EphysDataset.detectFormat): |
| `Fs` | `(1,1) double` = `NaN` | SetAccess=protected | amplifier sample rate (Hz) |
| `NumChannels` | `(1,1) double` = `NaN` | SetAccess=protected | amplifier channel count |
| `ChannelNames` | `(1,:) string` = `string.empty(1,0)` | SetAccess=protected | custom channel names |
| `NativeNames` | `(1,:) string` = `string.empty(1,0)` | SetAccess=protected | native (hardware) channel names |
| `ChannelNumbers` | `(1,:) double` = `double.empty(1,0)` | SetAccess=protected | 0-based hardware numbers (units.channelNumber); probe chanMap values are .bin rows, matched to these when channels were disabled at acquisition (recordedProbe) |
| `DigInNames` | `(1,:) string` = `string.empty(1,0)` | SetAccess=protected | digital-line custom names |
| `DigInNativeNames` | `(1,:) string` = `string.empty(1,0)` | SetAccess=protected | digital-line native names (DIGITAL-IN-04, TTL4) |
| `Duration` | `(1,1) double` = `NaN` | SetAccess=protected | total recording duration (s) |
| `AcqDate` | `datetime` = `NaT` | SetAccess=protected | recording start |
| `NumFiles` | `(1,1) double` = `0` | SetAccess=protected | number of recording files / parts |
| `PerFile` | `struct` = `struct([])` | SetAccess=protected | per-file (per-part) summary (struct array) |
| `Gaps` | `struct` = `struct('file', {}, 'row', {}, 'samples', {})` | SetAccess=protected | jumps of the acquisition clock the rows hide (EphysReader.Gaps) |
| `DroppedChannels` | `struct` = `struct('native', {}, 'name', {}, 'file', {}, 'row', {})` | SetAccess=protected | channels the files do not all hold, left out (EphysReader.DroppedChannels) |
| `ProbeFile` | `(1,1) string` = `""` |  | existing KS4 probe .json (validated, never generated) |
| `ExcludeChannels` | `(1,:) double` = `double.empty(1,0)` |  | Amplifier channels to exclude from Kilosort4 sorting, as 1-based indices into this recording's channels (matching the .bin row order written by toBin, i.e. probe chanMap value + 1). |
| `Tags` | = `{}` |  | The user's tags on this dataset: a cellstr row, unique, sorted and lowercase, {} when there are none. |
| `ReferenceExclude` | `(1,:) double` = `double.empty(1,0)` |  | Channels left out of the common reference (ArtifactConfig.Reference "car" / "cmr"), 1-based like ExcludeChannels, which are left out too. |
| `ReferenceExcludeSource` | `(1,1) string {mustBeMember(ReferenceExcludeSource, ["" "suggested" "manual"])}` = `""` |  | Where ReferenceExclude came from: |
| `LocalReferenceMap` | = `struct('reference', {}, 'channels', {})` |  | set.LocalReferenceMap normalizes ([] = none) |
| `LocalReferenceProbe` | `(1,1) string` = `""` |  | The probe file LocalReferenceMap was drawn on ("" = none): a run refuses a map drawn on another probe than the dataset's own. |
| `BadChannels` | `(1,:) double` = `double.empty(1,0)` |  | Bad channels, 1-based like ExcludeChannels: while ArtifactConfig.ExcludeBadChannels is on they are left out of every step as ExcludeChannels are (excludedChannels): the common reference, artifact detection, spike detection, the sorter's chanMap (they stay in … |
| `BadChannelsSource` | `(1,1) string {mustBeMember(BadChannelsSource, ["" "suggested" "manual"])}` = `""` |  | Where BadChannels came from: |
| `ICARemove` | `(1,:) double {mustBeInteger, mustBePositive}` = `double.empty(1,0)` |  | The ICA components removed from every read while ArtifactConfig.ICA.Enabled is on (applyICA, before the local and the common reference): the component numbers of the model prepareICA fitted (ICAState), sorted, none = nothing removed. |
| `ICARemoveSource` | `(1,1) string {mustBeMember(ICARemoveSource, ["" "suggested" "manual"])}` = `""` |  | Where ICARemove came from: |
| `ICAModelKey` | `(1,1) string` = `""` |  | The key of the model ICARemove was chosen on ("" = no choice). |
| `PythonExe` | `(1,1) string` = `""` |  | python/conda exe path for KS4 spawn |
| `CondaEnv` | `(1,1) string` = `""` |  | conda env name (uses `conda run -n` when set) |
| `Scale` | `(1,1) double` = `NaN` |  | .bin units per microvolt. |
| `Dtype` | `(1,1) string {mustBeMember(Dtype,               ["int16","uint16","int32","single","float32"])}` = `"int16"` |  |  |
| `OutputDir` | `(1,1) string` = `""` |  | output dir for .bin / KS4 results (default = Folder) |
| `BinDir` | `(1,1) string` = `""` |  | Folder the sorting .bin and its JSON sidecar are written to, apart from the rest of the outputs (the .bin is as large as the recording). |
| `ReaderOptions` | `struct` = `struct()` |  | Reader options: the pipeline config's Acquisition section (e.g. |
| `SortingDir` | `(1,1) string` = `""` |  | Sorted-output association. |
| `Sorter` | `(1,1) string` = `"kilosort4"` |  | The sorter whose run folder is the auto sorted output (sortRunDir, sortingResultsDir): |
| `NamePattern` | `(1,1) string` = `EphysDataset.DefaultNamePattern` |  | Unit identity. |
| `DatasetKey` | `(1,1) string` = `""` |  |  |
| `BehaviorFile` | `(1,1) string` = `""` |  | Epsych2 behavioral session file (.mat with Data + Info) associated with this recording. |
| `TrialConfig` | `struct` = `EphysDataset.defaultTrialConfig()` |  | How Epsych2 trials are paired with a digital line (pairTrials) and how the digital lines are named: |
| `TrialPairing` | `struct` = `struct([])` |  | The reviewed trial pairing, persisted in the manifest under behavior.pairing; struct([]) until one is recorded. |
| `Manifest` |  |  | optional Manifest for provenance |
| `ManualArtifacts` | `(:,2) double` = `zeros(0,2)` |  | Manually defined artifact periods to blank before writing the .bin. [k x 2] of [tStart tEnd] in seconds, recording-relative (file 1 = t0), set on the Visualize tab. toBin zeros these samples on every channel; the recording files are never modified. |
| `ArtifactAdjustments` | `(:,4) double` = `zeros(0,4)` |  | Detected artifacts whose bounds were moved by hand (Artifacts tab): [k x 4] of [detStart detEnd tStart tEnd] in seconds, recording-relative. |
| `ArtifactConfig` | `struct` = `EphysDataset.defaultArtifactConfig()` |  | Automatic artifact-detection configuration applied by toBin (when Enabled) to zero large per-channel amplitude deviations before the .bin is written; never touches the recording files. |
| `ArtifactHandling` | = `[]` |  | How the steps treat the artifact periods, as the pipeline config says (EphysPipelineConfig.artifactHandling, set with the rest of the config by EphysPipeline.applyConfigToDatasets). |
| `Processing` | `(1,1) struct` = `EphysDataset.emptyProcessing()` |  | How each output was made, as its writer recorded it while writing it: artifacts (the automatic artifact detection, artifactIntervals), bin (toBin), sorting (runKilosort, runSpikeInterface), signals (toMat), spikes (spikesToMat), behavior (behaviorToMat) and … |
| `Custom` | `(1,1) struct` = `struct()` |  | The manifest's "custom" block: the fields a script added with addToManifest, as jsondecode returns them. |
| `Variables` | `(1,1) struct` = `struct()` | SetAccess=private | The user's variables on this dataset (a probe's depth, a dose, a cohort): a set as DatasetVariables keeps it, a struct with a field per name (label, value, units, description, created, updated); struct() when none. |
| `VariableHistory` | `struct` = `DatasetVariables.emptyHistory()` | SetAccess=private, Hidden | When each variable was created, updated, renamed or removed, oldest first (DatasetVariables: time, action, name, which part changed, who), never what it held: only the latest value is kept (Variables). |
| `Reader` | = `[]` | SetAccess=protected | The acquisition reader for Folder (an EphysReader subclass such as IntanReader or BinaryReader), chosen by EphysReader.forFolder in discoverFiles. [] when no registered reader recognizes the folder. |
| `ICAState` | = `[]` | SetAccess=protected | The ICA model and how it was fitted (prepareICA), [] until a read with ArtifactConfig.ICA.Enabled needs it. |
| `ReaderSearched` | `(1,1) logical` = `false` | Access=private | True once discoverFiles has asked the readers about Folder with the current ReaderOptions, so an empty Reader means no reader claims it (see hasRecording). |
| `ManifestSeen` | = `[]` | Access=private | The manifest as this object last read or wrote it: stamp (the file's "updated" value and size, manifestStamp) and state (the editable properties then, editableState). writeManifest compares the file's stamp with it to see that another session has saved since, … |
| `BehaviorMetaCache` | = `[]` | Access=private | The session details behaviorManifest read from BehaviorFile, with the file's size and time they were read at: writeManifest runs several times per dataset in a run, and opening a session .mat on a share costs a good part of a second. [] until read. |
| `BinFile` |  | Dependent | full path to the .bin (binFolder/Name.bin, or Name_ks4.bin, see get.BinFile) |
| `NumSamples` |  | Dependent | total amplifier samples across files (sum of PerFile) |
| `ManifestSchema` | = `"intan-dataset-manifest/2"` | Constant | Dataset manifest schema written by manifestStruct, the only one readManifest and applyManifest accept: a manifest of another schema is left as it is (EphysDataset:writeManifest:Kept) for the owner to fix or delete. |
| `ManifestSchemasAccepted` | = `EphysDataset.ManifestSchema` | Constant |  |
| `DefaultNamePattern` | = `"{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}"` | Constant | Default Project.NamePattern: |
| `DefaultScale` | = `1/0.195` | Constant | .bin units per microvolt when the recording's own resolution cannot be used (binScale): one unit per 0.195 uV, the Intan / Open Ephys headstage resolution, so +/-6.39 mV fit an int16 .bin. |
| `UnitNotesFile` | = `"cluster_notes.tsv"` | Constant | Per-unit notes next to a sort, in phy's custom-label format. |
| `MaxSilencedFraction` | = `0.5` | Constant | Sorting refuses to zero more than this share of a recording as artifacts: |
| `MinReferenceChannels` | = `5` | Constant | A common reference over fewer channels warns (prepareReference): one large unit can then dominate the average (Ludwig et al. 2009). |
| `SortExitMarker` | = `"ks4_exit.txt"` | Constant | Empty file a background Kilosort4 run leaves next to its ks4_status.json once its process exits (see sortRunState). |
| `SortRecordFile` | = `"sorting_record.json"` | Constant | The record of how a launched sort was set up, kept in its run folder until the run ends (launchSorting writes it, settleSortRun takes it into Processing.sorting once the run is "done"; a failed run records nothing). |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = EphysDataset(folder, opts)`](#ephysdatasetephysdataset) | One recording folder -&gt; processing, sorting and exports. |

#### Public methods

| Method | Description |
| --- | --- |
| [`addArtifact(obj, t0, t1)`](#ephysdatasetaddartifact) | Add a manual artifact period [t0 t1] (s), merging overlaps. |
| [`[iv, adjusted, row] = adjustArtifacts(obj, iv)`](#ephysdatasetadjustartifacts) | Detected artifacts with the bounds moved by hand. |
| [`summary = analyzeArtifacts(obj, opts)`](#ephysdatasetanalyzeartifacts) | Summarize automatic artifact detection over the recording. |
| [`X = applyICA(obj, X)`](#ephysdatasetapplyica) | Take the chosen ICA components out of [nSamples x nChan] data. |
| [`X = applyLocalReference(obj, X)`](#ephysdatasetapplylocalreference) | Subtract each group's local reference channel from [nSamples x nChan] data. |
| [`[tf, why] = applyManifest(obj)`](#ephysdatasetapplymanifest) | Restore the editable per-dataset state from the |
| [`X = applyReference(obj, X)`](#ephysdatasetapplyreference) | Subtract the local, then the common reference from [nSamples x nChan] data. |
| [`[iv, detected] = artifactIntervals(obj, opts)`](#ephysdatasetartifactintervals) | Merged artifact periods (seconds) erased before sorting. |
| [`f = artifactsFile(obj)`](#ephysdatasetartifactsfile) | Path of the artifact-interval file (&lt;outputFolder&gt;/&lt;Name&gt;_artifacts.json). |
| [`s = artifactsManifest(obj)`](#ephysdatasetartifactsmanifest) | Manifest block describing the dataset's artifacts. |
| [`tf = associateFolderBehavior(obj)`](#ephysdatasetassociatefolderbehavior) | Associate the Epsych2 session file kept in the recording folder. |
| [`[P, tf] = autoApproveTrialPairing(obj, P)`](#ephysdatasetautoapprovetrialpairing) | Approve a pairing whose trial and interval counts match. |
| [`s = behaviorManifest(obj)`](#ephysdatasetbehaviormanifest) | Manifest block for the associated Epsych2 session. |
| [`[src, store] = behaviorSource(obj)`](#ephysdatasetbehaviorsource) | Where this dataset's trials come from. |
| [`b = behaviorStruct(obj, opts)`](#ephysdatasetbehaviorstruct) | The associated Epsych2 session as one struct, or []. |
| [`out = behaviorToMat(obj, opts)`](#ephysdatasetbehaviortomat) | Save the associated Epsych2 session to its own .mat file. |
| [`p = binFolder(obj)`](#ephysdatasetbinfolder) | The folder BinFile is in: BinDir, defaulting to outputFolder(). |
| [`[scale, source] = binScale(obj, dtype)`](#ephysdatasetbinscale) | The .bin's units per microvolt for this recording. |
| [`X = blankArtifacts(obj, X, mask, opts)`](#ephysdatasetblankartifacts) | Replace artifact samples in [nSamples x nChan] data. |
| [`L = channelLayout(obj, opts)`](#ephysdatasetchannellayout) | Where each recording channel sits on the assigned probe. |
| [`[Y, ev, info] = deriveSignals(obj, opts)`](#ephysdatasetderivesignals) | Read the recording and derive LFP, MUA and/or spike-band signals. |
| [`[mask, intervals, stats] = detectArtifacts(obj, X, opts)`](#ephysdatasetdetectartifacts) | Flag large transient artifacts across channels. |
| [`[ts, wf, info] = detectSpikes(obj, X, opts)`](#ephysdatasetdetectspikes) | Spike detection by simple voltage thresholding. |
| [`E = digitalEvents(obj, opts)`](#ephysdatasetdigitalevents) | The recording's digital-input events, cached next to its outputs. |
| [`discoverFiles(obj)`](#ephysdatasetdiscoverfiles) | Pick the reader for Folder and inventory its files. |
| [`[ch, bad] = excludedChannels(obj)`](#ephysdatasetexcludedchannels) | The channels every step leaves out. |
| [`out = exportNWB(obj, opts)`](#ephysdatasetexportnwb) | Write this dataset as a Neurodata Without Borders (NWB 2) file, with pynwb. |
| [`X = filterContinuous(obj, X, opts)`](#ephysdatasetfiltercontinuous) | Zero-phase Butterworth filtering of [nSamples x nChan] data. |
| [`tf = hasKilosortResults(obj)`](#ephysdatasethaskilosortresults) | True when the sorting results dir holds spike |
| [`tf = hasPhyOutput(obj)`](#ephysdatasethasphyoutput) | True when the sorting results dir holds a params.py |
| [`tf = hasRecording(obj)`](#ephysdatasethasrecording) | True when a registered reader claims Folder: the recording is there. |
| [`h = icaHash(obj)`](#ephysdataseticahash) | A hash of the ICA choice as the dataset holds it: "" when there is none. |
| [`tf = icaOn(obj)`](#ephysdataseticaon) | ArtifactConfig.ICA.Enabled: true when every denoised read takes the ICA projection (applyICA). |
| [`p = icaProblems(obj)`](#ephysdataseticaproblems) | Why a run cannot take the ICA denoising of this dataset as it stands. |
| [`r = icaRecord(obj)`](#ephysdataseticarecord) | The ICA projection the denoised reads take, for provenance. |
| [`tf = isOwnSource(obj, folder)`](#ephysdatasetisownsource) | Whether FOLDER, the source folder an output recorded, is this recording's. |
| [`tf = isRecordingFile(obj, files)`](#ephysdatasetisrecordingfile) | True when any of FILES (full paths) is one of the recording's own files. |
| [`p = kilosortDir(obj)`](#ephysdatasetkilosortdir) | Default Kilosort4 run folder (outputFolder/kilosort4). |
| [`p = kilosortResultsDir(obj)`](#ephysdatasetkilosortresultsdir) | Folder that actually holds the KS4 phy output. |
| [`result = launchSorting(obj, result, opts)`](#ephysdatasetlaunchsorting) | Start a sort run that runKilosort or runSpikeInterface prepared. |
| [`[labelField, lineNames] = lineNaming(obj, labelField, lineNames)`](#ephysdatasetlinenaming) | LabelField / LineNames, falling back to TrialConfig ("" / []). |
| [`tf = localReferenceOn(obj)`](#ephysdatasetlocalreferenceon) | ArtifactConfig.LocalReference: true when every referenced read subtracts LocalReferenceMap first. |
| [`[p, notes] = localReferenceProblems(obj, opts)`](#ephysdatasetlocalreferenceproblems) | Why the local reference cannot be used as it stands. |
| [`ch = localReferenceZeroed(obj)`](#ephysdatasetlocalreferencezeroed) | The channels the local reference makes all zeros. |
| [`f = manifestFile(obj)`](#ephysdatasetmanifestfile) | Path to this dataset's JSON manifest (in the folder). |
| [`m = manifestStruct(obj)`](#ephysdatasetmanifeststruct) | Snapshot of this dataset (metadata, probe, channel |
| [`mask = manualArtifactMask(obj, nSamp, sampleOffset, Fs, iv)`](#ephysdatasetmanualartifactmask) | Logical mask of ManualArtifacts for one streamed block. |
| [`info = matrixToBin(obj, X, opts)`](#ephysdatasetmatrixtobin) | Write an already-in-memory matrix to a Kilosort4 .bin (delegates). |
| [`M = measureArtifacts(obj, X, rows, opts)`](#ephysdatasetmeasureartifacts) | Score a stretch of signal with every artifact detection method. |
| [`nl = noiseLevels(obj, opts)`](#ephysdatasetnoiselevels) | Per-channel background noise level over the whole recording. |
| [`p = outputFolder(obj)`](#ephysdatasetoutputfolder) | Resolve OutputDir, defaulting to the dataset Folder. |
| [`o = outputs(obj, varargin)`](#ephysdatasetoutputs) | A DatasetOutputs over this dataset's processed files. |
| [`P = pairTrials(obj, opts)`](#ephysdatasetpairtrials) | Pair the associated Epsych2 trials, in order, with the trial digital line. |
| [`[tf, info] = prepareBadChannels(obj)`](#ephysdatasetpreparebadchannels) | Settle the bad channels before any step reads the recording. |
| [`st = prepareICA(obj, opts)`](#ephysdatasetprepareica) | The ICA model of the recording, fitted once and kept, and the components' choice settled. |
| [`tf = prepareReference(obj)`](#ephysdatasetpreparereference) | Settle the channels of the common reference before a read. |
| [`s = processingManifest(obj)`](#ephysdatasetprocessingmanifest) | Manifest block: how each output was made (Processing). |
| [`[trials, info, meta] = readBehavior(obj)`](#ephysdatasetreadbehavior) | Load the trials of this dataset: its Epsych2 session, or its TDT epocs. |
| [`X = readChunkUV(obj, chunk, opts)`](#ephysdatasetreadchunkuv) | One streamPlan chunk as [nSamp x nChan] double microvolts. |
| [`data = readData(obj, opts)`](#ephysdatasetreaddata) | The whole recording as the universal data struct. |
| [`D = readDerivedEvents(obj, opts)`](#ephysdatasetreadderivedevents) | The derived events of this dataset's behavior file. |
| [`[units, info] = readSortedUnits(obj, opts)`](#ephysdatasetreadsortedunits) | Sorted units associated with this dataset. |
| [`X = readWindowUV(obj, sampleOffset, nSamp, opts)`](#ephysdatasetreadwindowuv) | Bounded random-access read (readers that support it). |
| [`recordDetection(obj, settings, auto, ref, opts)`](#ephysdatasetrecorddetection) | Note in Processing.artifacts how the automatic artifact detection ran. |
| [`[P, info] = recordedProbe(obj, P)`](#ephysdatasetrecordedprobe) | The probe as this recording's channels sit on it: sites matched by hardware number. |
| [`ch = referenceChannels(obj, opts)`](#ephysdatasetreferencechannels) | The channels averaged into the common reference. |
| [`r = referenceInfo(obj)`](#ephysdatasetreferenceinfo) | The common reference the dataset's streamed reads subtract. |
| [`mode = referenceMode(obj)`](#ephysdatasetreferencemode) | ArtifactConfig.Reference: "none" \| "car" \| "cmr". |
| [`r = referenceTrace(obj, X, opts)`](#ephysdatasetreferencetrace) | The common reference of [nSamples x nChan] data, per sample. |
| [`refreshMetadata(obj)`](#ephysdatasetrefreshmetadata) | Fill header metadata for the recording (no data read). |
| [`requireReader(obj, what)`](#ephysdatasetrequirereader) |  |
| [`result = runKilosort(obj, opts)`](#ephysdatasetrunkilosort) | Run Kilosort4 on the recording via system(). |
| [`result = runSpikeInterface(obj, opts)`](#ephysdatasetrunspikeinterface) | Sort the recording with a SpikeInterface sorter via system(). |
| [`setArtifactAdjustment(obj, detected, bounds)`](#ephysdatasetsetartifactadjustment) | Move a detected artifact's bounds by hand, or put them back. |
| [`r = setProcessing(obj, kind, r, opts)`](#ephysdatasetsetprocessing) | Keep R as the record of how output KIND was made (Processing.(KIND)). |
| [`[file, saved] = setTrialPairing(obj, P, status, opts)`](#ephysdatasetsettrialpairing) | Record (or approve) a trial pairing in the manifest. |
| [`added = setVariables(obj, s, opts)`](#ephysdatasetsetvariables) | Make S the dataset's variables, logging each change in VariableHistory. |
| [`tf = sortingMissing(obj)`](#ephysdatasetsortingmissing) | True when the hand-picked SortingDir holds no sorted output now. |
| [`p = sortingResultsDir(obj)`](#ephysdatasetsortingresultsdir) | Folder holding the sorted units for this dataset. |
| [`s = sortingStruct(obj)`](#ephysdatasetsortingstruct) | Manifest block describing the sorted-output association. |
| [`p = sortRunDir(obj, sorter)`](#ephysdatasetsortrundir) | Run folder of a sorter: where its run files and phy output go. |
| [`out = spikesToMat(obj, opts)`](#ephysdatasetspikestomat) | Threshold-detect spikes over this recording and save a .mat. |
| [`plan = streamPlan(obj, opts)`](#ephysdatasetstreamplan) | Reader-agnostic list of streaming chunks (see EphysReader). |
| [`[bad, info] = suggestReferenceExclude(obj, opts)`](#ephysdatasetsuggestreferenceexclude) | Channels to leave out of the common reference. |
| [`tf = supportsRandomAccess(obj)`](#ephysdatasetsupportsrandomaccess) | True when readWindowUV works for this recording. |
| [`info = toBin(obj, opts)`](#ephysdatasettobin) | Stream the recording to a Kilosort4 int16 .bin file, one file in RAM. |
| [`out = toMat(obj, opts)`](#ephysdatasettomat) | Derive LFP / MUA / SPIKE / AUX signals and save them to .mat file(s). |
| [`dt = tracker(obj)`](#ephysdatasettracker) | A DatasetTracker inventory of this dataset's artifacts. |
| [`id = unitIdentity(obj)`](#ephysdatasetunitidentity) | Subject, recording start and key labeling this dataset's units. |
| [`[units, Q] = unitQuality(obj, units, info, opts)`](#ephysdatasetunitquality) | Add quality metrics to this dataset's sorted units. |
| [`files = writeExtractEvents(obj, D)`](#ephysdatasetwriteextractevents) | Bring the derived events in the extract's events up to date. |
| [`tf = writeManifest(obj)`](#ephysdatasetwritemanifest) | Write/refresh this dataset's JSON manifest on disk. |
| [`rec = writeSortBin(obj, opts)`](#ephysdatasetwritesortbin) | Write the .bin a sort reads, its artifact intervals blanked. |

#### Static methods

| Method | Description |
| --- | --- |
| [`rows = artifactSamples(iv, Fs, nSamp)`](#ephysdatasetartifactsamples) | The samples [k x 2] artifact periods replace. |
| [`cfg = defaultArtifactConfig()`](#ephysdatasetdefaultartifactconfig) | Default automatic artifact-detection settings. |
| [`c = defaultICA()`](#ephysdatasetdefaultica) | The ICA denoising options (ArtifactConfig.ICA; the config's ICA section). |
| [`cfg = defaultTrialConfig()`](#ephysdatasetdefaulttrialconfig) | Default trial-pairing and line-naming settings. |
| [`fmt = detectFormat(folder, opts)`](#ephysdatasetdetectformat) | RecordingFormat of the reader that claims FOLDER. |
| [`o = detectionSettings(acfg)`](#ephysdatasetdetectionsettings) | The fields of an ArtifactConfig that decide |
| [`p = emptyProcessing()`](#ephysdatasetemptyprocessing) | Processing before anything is written: a [] |
| [`s = formatChannelList(ch)`](#ephysdatasetformatchannellist) | Compact a channel vector to "1,3,5-8" form. |
| [`c = icaCompactRecord(rec)`](#ephysdataseticacompactrecord) | An ICA record (icaRecord) without UR, AR and the measures. |
| [`rows = intervalRows(iv, Fs, nRows)`](#ephysdatasetintervalrows) | The rows of a signal at any rate that periods touch. |
| [`tf = isSpikeInterfaceSorter(name)`](#ephysdatasetisspikeinterfacesorter) | True for a name runSpikeInterface can run. |
| [`tf = isTorchDevice(s)`](#ephysdatasetistorchdevice) | Whether S names a torch device a Kilosort4 run can use. |
| [`c = labelCounts(resultsDir)`](#ephysdatasetlabelcounts) | How many clusters of the sort in RESULTSDIR carry each label. |
| [`G = localReferenceRecord(M)`](#ephysdatasetlocalreferencerecord) | A local reference map as the manifest gives it. |
| [`s = localReferenceText(M)`](#ephysdatasetlocalreferencetext) | A local reference map as one line of text: "2: 1-2; 3: 3-4". |
| [`iv = mergeIntervals(iv)`](#ephysdatasetmergeintervals) | Sorted union of [k x 2] half-open second intervals. |
| [`id = nameIdentity(name, pattern)`](#ephysdatasetnameidentity) | Subject and recording start encoded in a dataset name. |
| [`cfg = normalizeArtifactConfig(cfg)`](#ephysdatasetnormalizeartifactconfig) | Fill missing fields from the defaults. |
| [`c = normalizeICA(c)`](#ephysdatasetnormalizeica) | The ICA options (ArtifactConfig.ICA) filled from defaultICA. |
| [`M = normalizeLocalReferenceMap(M)`](#ephysdatasetnormalizelocalreferencemap) | A local reference map in its one form, or an error. |
| [`p = normalizeTrialPairing(p)`](#ephysdatasetnormalizetrialpairing) | A TrialPairing record from a manifest block. |
| [`h = optionsHash(options)`](#ephysdatasetoptionshash) | A hash of an options struct: 16 hexadecimal digits. |
| [`o = optionsRecord(o)`](#ephysdatasetoptionsrecord) | Options as the manifest's processing block holds them. |
| [`tf = overlapsIntervals(tStart, tStop, iv)`](#ephysdatasetoverlapsintervals) | Which [tStart tStop] windows touch a period. |
| [`ch = parseChannelList(s)`](#ephysdatasetparsechannellist) | Parse "1,3,5-8" / "1 3 5:8" / "[1:4 9]" / [] into channel indices. |
| [`[natives, names] = parseLineNames(lineNames)`](#ephysdatasetparselinenames) | Split "native=name" line-name entries. |
| [`M = parseLocalReferenceRecord(G)`](#ephysdatasetparselocalreferencerecord) | The map a manifest's local_reference.groups holds (localReferenceRecord's inverse). |
| [`M = parseLocalReferenceText(s)`](#ephysdatasetparselocalreferencetext) | The map a line of text gives (localReferenceText's inverse). |
| [`k = pathKey(p)`](#ephysdatasetpathkey) | Paths as comparable keys: "/" separators, no trailing |
| [`tf = phyCurated(resultsDir)`](#ephysdatasetphycurated) | True when phy saved the unit labels in RESULTSDIR. |
| [`s = phyStatus(resultsDir)`](#ephysdatasetphystatus) | What phy has done in the sorted-output folder RESULTSDIR. |
| [`[P, info] = probeOnChannels(P, channelNumbers)`](#ephysdatasetprobeonchannels) | A probe with its sites matched to a recording's channels by hardware number. |
| [`r = processingRecord(fileKey, file, prov, options)`](#ephysdatasetprocessingrecord) | The head of a Processing record. |
| [`[m, why] = readManifest(file)`](#ephysdatasetreadmanifest) | A dataset manifest decoded, or why it cannot be used. |
| [`[units, info] = readPhyUnits(resultsDir, opts)`](#ephysdatasetreadphyunits) | Read sorted units from a Kilosort4 / phy results folder. |
| [`[W, info] = readPhyWaveforms(resultsDir, samples, opts)`](#ephysdatasetreadphywaveforms) | Spike waveforms cut from the data a Kilosort4 / phy sort read. |
| [`[ids, notes, file] = readUnitNotes(resultsDir)`](#ephysdatasetreadunitnotes) | Per-unit notes saved next to a sort (cluster_notes.tsv). |
| [`files = recordedSignalFiles(files)`](#ephysdatasetrecordedsignalfiles) | Signal files minus an _AUX file that was not written. |
| [`r = referenceRecord(ref)`](#ephysdatasetreferencerecord) | A common reference as the manifest's processing block gives it. |
| [`E = relabelEvents(E, labelField, lineNames)`](#ephysdatasetrelabelevents) | Rename native-keyed digital-line events to their final names. |
| [`[useFilter, fType, fCut, fOrd] = resolveFilterOptions(cfg, filt, fType, fCut, fOrd)`](#ephysdatasetresolvefilteroptions) | Per-call filter options falling back to a config. |
| [`p = resolvePhyDir(folder)`](#ephysdatasetresolvephydir) | Folder that actually holds params.py under FOLDER. |
| [`saveAtomically(outFile, S, matVersion)`](#ephysdatasetsaveatomically) | save() the fields of S to a temp file, verify, rename. |
| [`files = signalFiles(file, types)`](#ephysdatasetsignalfiles) | Per-signal-type file names derived from one base file. |
| [`[share, covered] = silencedFraction(iv, duration)`](#ephysdatasetsilencedfraction) | Share of a recording covered by artifact intervals. |
| [`label = sorterLabel(sorter)`](#ephysdatasetsorterlabel) | How the logs name a sorter: "Kilosort4", or |
| [`sorter = sorterOfRunDir(folder)`](#ephysdatasetsorterofrundir) | The sorter of a run folder by its name: "&lt;sorter&gt;" |
| [`msg = sorterParamsProblem(text)`](#ephysdatasetsorterparamsproblem) | Why TEXT is not a SpikeInterface sorter's |
| [`n = sortRunProcesses(statusFiles)`](#ephysdatasetsortrunprocesses) | How many processes each background Kilosort4 run has going. |
| [`[state, message] = sortRunState(statusFile)`](#ephysdatasetsortrunstate) | How a background Kilosort4 run stands. |
| [`[sorters, info] = spikeInterfaceSorters(opts)`](#ephysdatasetspikeinterfacesorters) | The SpikeInterface sorters installed in a Python. |
| [`[stopped, message] = stopSortRun(statusFile)`](#ephysdatasetstopsortrun) | Stop a background Kilosort4 run that is going. |
| [`[M, lost] = translateLocalReferenceMap(M, fromChannels, toChannels)`](#ephysdatasettranslatelocalreferencemap) | A local reference map moved to another recording's channels. |
| [`[units, Q] = unitQualityOf(units, info, opts)`](#ephysdatasetunitqualityof) | Add quality metrics to sorted units, given the recording's length. |
| [`c = validateICA(c)`](#ephysdatasetvalidateica) | The ICA options (ArtifactConfig.ICA) normalized and checked. |
| [`file = writeUnitNotes(resultsDir, unitIds, notes)`](#ephysdatasetwriteunitnotes) | Save per-unit notes next to a sort (cluster_notes.tsv). |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `p = absPath(p)` | private folder | P as an absolute, canonical path (char). |
| `base = artifactBaseline(obj, plan, chanOrder, filt, det, Fs, ctx)` | private folder | The recording's own baselines for the artifact detection scores. |
| `r = artifactChunk(obj, chunk, chanOrder, filt, det, Fs)` | private folder | Detect artifacts in one streaming chunk (worker body). |
| `out = artifactRun(obj, plan, chanOrder, filt, det, Fs, run)` | private folder | The automatic artifact detection over a streamPlan, as one list. |
| `[score, rmsWindowMs] = artifactScore(X, method, Fs, rmsWindowMs, base)` | private folder | The per-sample statistic an artifact detection method thresholds. |
| `summary = artifactSummary(res, det, Fs, channelNames, files)` | private folder | What one automatic artifact detection found, as the Artifacts tab shows it. |
| `bg = backgroundCommand(command, logFile, exitFile, launcher, title)` | private folder | Wrap COMMAND to run detached with output redirected to LOG. |
| `badReferenceMode(obj, mode)` | private folder | Error on a common reference MODE other than "none", "car" or "cmr". |
| `X = bridgeRuns(X, on, off, N, center, ctx, w, skip)` | private folder | Fill each run of rows with a line between its edges (plus noise). |
| `checkProbeChannels(probeFile, nChanBin, who)` | private folder | Warn when the probe's channel count differs from n_chan_bin. |
| `[primary, eventId, nCopies, neighbors] = coincidentEvents(idx, amp, pos, radiusUm, jitterSamples)` | private folder | The copies of one spike that neighboring sites detected. |
| `[trials, info, meta] = epocBehavior(obj, store)` | private folder | Trials of a TDT block from its epocs, shaped like readEpsychSession's. |
| `[iv, given] = explicitIntervals(v)` | private folder | Resolve an ArtifactIntervals option. |
| `n = highpassPad(hpHz, Fs, tol)` | private folder | Samples after which the zero-phase high-pass has forgotten an edge. |
| `c = icaCopies(obj)` | private folder | The extra copies of one chunk a denoised read holds. |
| `[inputs, ch, fp] = icaFingerprint(obj, c, ~)` | private folder | What decides dataset DS's ICA model. |
| `st = icaInForce(obj)` | private folder | The ICA state whose projection the denoised reads take, or []. |
| `tf = icaMayApply(obj)` | private folder | Whether the denoised reads may take an ICA projection, without fitting anything. |
| `s = icaModelOptions(c)` | Hidden, Static | The ICA options that decide which model a fit gives, as fingerprints and hashes take them. |
| `[st, loaded] = icaStateAtHand(obj, c, useCache)` | private folder | Dataset DS's ICA state, held or cached, without fitting. |
| `R = mapChunks(fcn, names, opts)` | private folder | R{i} = fcn(i) for every chunk, serially or on a process pool. |
| `[events, info, changed] = mergeDerivedEvents(events, info, D)` | private folder | An extract's events with the derived events marked InDataset. |
| `mergeManifest(obj, m, f)` | private | Read back what another session saved into the manifest. |
| `tf = metadataFromOutputs(obj)` | private | Header metadata from the pipeline outputs in Folder. |
| `r = noiseChunk(obj, chunk, chanOrder, filt, Fs, reference)` | private folder | Per-channel noise level of one streaming chunk (worker body). |
| `noteManifest(obj, f, m)` | private | Note the manifest FILE (decoded or written as M) as this object has it. |
| `[pool, nWorkers] = parallelChunkPool(plan, nChan, maxWorkers, copies, who)` | private folder | Process pool and in-flight cap for mapping PLAN's chunks. |
| `refuseRecordingFiles(obj, targets, who)` | private folder | Error before a writer would open one of the recording's files. |
| `requireICA(obj, who)` | private folder | Stop before a step reads the recording when its ICA denoising cannot be used. |
| `[nChanBin, fsVal, binScale, binRef, binLocal] = resolveBinMeta(binFile, opts, obj, who)` | private folder | n_chan_bin, fs, units per uV and the common reference |
| `in = resolveExportInputs(obj, opts, who)` | private folder | Input resolution for the export&lt;Format&gt; methods (exportNWB). |
| `settleSortRun(obj, result)` | private | Take the record of a sort run that has ended into Processing.sorting. |
| `[M, units] = templateConversion(folder, nC)` | private folder | X * M puts [nS x nC] whitened Kilosort4 data in UNITS. |
| `[derivedFile, nExcluded] = writeExcludedProbe(probeFile, excludeCh, resultsDir, nChanBin, who)` | private folder | Write a probe .json with excludeCh removed from the map. |
| `derivedFile = writeRecordedProbe(ds, probeFile, runDir, nChanBin)` | private folder | Write the probe as the recording's channels sit on it, when channels were disabled. |

#### Method details

##### EphysDataset.EphysDataset

```matlab
obj = EphysDataset(folder, opts)
```

One recording folder -&gt; processing, sorting and exports.

Source: [pipeline/@EphysDataset/EphysDataset.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/EphysDataset.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `folder` | `(1,1) string` | `""` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `AutoMetadata` | `(1,1) logical` | `true` |  |
| `Name` | `(1,1) string` | `""` |  |
| `ProbeFile` | `(1,1) string` | `""` |  |
| `PythonExe` | `(1,1) string` | `""` |  |
| `CondaEnv` | `(1,1) string` | `""` |  |
| `Scale` | `(1,1) double` | `NaN` |  |
| `Dtype` | `(1,1) string` | `"int16"` |  |
| `OutputDir` | `(1,1) string` | `""` |  |
| `BinDir` | `(1,1) string` | `""` |  |
| `Manifest` |  | `[]` |  |
| `ReaderOptions` | `struct` | `struct()` |  |

<details><summary>Help text</summary>

```text
  An EphysDataset represents a single recording. All raw-data access goes
  through an EphysReader chosen for the folder (see Reader): IntanReader
  for the Intan RHX layouts, BinaryReader for the universal recording.json
  + flat binary format, OpenEphysReader for Open Ephys GUI sessions
  (Binary, Open Ephys and NWB formats), TDTReader for TDT Synapse
  blocks, or any registered reader, so
  nothing above this class depends on the acquisition system.
  It discovers the files, gathers header metadata cheaply (without reading
  amplifier data), reads/filters/screens the data, streams a Kilosort4 .bin
  file to disk, and spawns Kilosort4 - identically across formats, because
  all data access goes through the format-agnostic streamPlan/readChunkUV
  primitives.

  Digital lines: readers key their events by each line's native name
  (DIGITAL-IN-04, TTL4); readData and digitalEvents rename them by
  TrialConfig.LabelField ("custom" | "native") and TrialConfig.LineNames
  ("native=name" entries, e.g. "TTL4=InTrial"), see relabelEvents.

  Existing helpers are reused, never forked:
    read_Intan_RHD2000_file_modified  traditional reader (via readChunkUV)
    matrix2kilosort                   in-memory .bin writer (matrixToBin)

  Construction
  ------------
    ds = EphysDataset(folder)                       % auto-refresh metadata
    ds = EphysDataset(folder, AutoMetadata=false)   % inventory the folder only; metadata later
    ds = EphysDataset(folder, ProbeFile=..., PythonExe=..., OutputDir=...)

  Typical workflow
  ----------------
    ds = EphysDataset("D:\rec\subj1_day1");
    T  = ds.PerFile;                 % per-file header summary
    ds.ProbeFile = "probe.json";
    ds.PythonExe = "C:\miniconda3\python.exe";
    res = ds.runKilosort();          % toBin, then Kilosort4

  Derived signals (the intan2matlab conversion, any layout)
  ---------------------------------------------------------
    [Y, ev, info] = ds.deriveSignals(dataTypeOut=["LFP" "MUA"]);
    out = ds.toMat(File="D:\out\subj1.mat", ...
                   SignalOptions=struct('dataTypeOut', "LFP"));

  Neurodata Without Borders
  -------------------------
    out = ds.exportNWB(PythonExe=..., Metadata=struct('Species', "Mus musculus"));   % <Name>.nwb


  Processed files, loaded on demand
  ---------------------------------
    out = ds.outputs();              % DatasetOutputs: finds every output
    S   = out.Extract;               % loads <Name>_extract.mat

  See also EPHYSPROJECT, DATASETOUTPUTS, READ_INTAN_RHD2000_FILE_MODIFIED,
  MATRIX2KILOSORT, EXTRACT_TRIALS, INTAN2MATLAB.

Constructor:
  Construct from a recording folder (any registered reader).
```

</details>

##### EphysDataset.addArtifact

```matlab
addArtifact(obj, t0, t1)
```

Add a manual artifact period [t0 t1] (s), merging overlaps.

Source: [pipeline/@EphysDataset/addArtifact.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/addArtifact.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `t0` | `(1,1) double` | *(required)* | `mustBeFinite` |
| `t1` | `(1,1) double` | *(required)* | `mustBeFinite` |

<details><summary>Help text</summary>

```text
  ds.addArtifact(T0, T1) appends the period spanning T0..T1 seconds
  (recording-relative) to ds.ManualArtifacts, then sorts and merges any
  overlapping or touching periods so the list stays minimal. Negative times
  are clamped to 0; a zero-width period is ignored.

  See also EphysDataset.manualArtifactMask, EphysDataset.ManualArtifacts.
```

</details>

##### EphysDataset.adjustArtifacts

```matlab
[iv, adjusted, row] = adjustArtifacts(obj, iv)
```

Detected artifacts with the bounds moved by hand.

Source: [pipeline/@EphysDataset/adjustArtifacts.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/adjustArtifacts.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `iv` | `(:,2) double` | *(required)* |  |

<details><summary>Help text</summary>

```text
  [IV, ADJUSTED, ROW] = ds.adjustArtifacts(IV) takes detected artifacts IV
  ([k x 2] [tStart tEnd) in recording-relative seconds, one row per
  detection as the detector gives them: analyzeArtifacts' intervals,
  artifactIntervals' automatic part) and returns the same rows with the
  bounds of those listed in ds.ArtifactAdjustments moved to where they
  were set (setArtifactAdjustment). A row is matched by its detected
  bounds, to a quarter of a sample. The rows keep their order and
  nothing is merged, so row k is still the preview's artifact k.
  ADJUSTED [k x 1] flags the rows moved, and ROW [k x 1] is the row of
  ArtifactAdjustments each came from (0 = none).

  An adjustment whose artifact the detector no longer finds (other
  detection settings, another common reference) is not applied; it stays
  in the list, and applies again if those settings come back.

  See also EphysDataset.setArtifactAdjustment, EphysDataset.artifactIntervals,
  EphysDataset.ArtifactAdjustments.
```

</details>

##### EphysDataset.analyzeArtifacts

```matlab
summary = analyzeArtifacts(obj, opts)
```

Summarize automatic artifact detection over the recording.

Source: [pipeline/@EphysDataset/analyzeArtifacts.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/analyzeArtifacts.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Files` | `(1,:) string` | `string.empty(1,0)` |  |
| `ChannelOrder` | `(1,:) double` | `[]` | `mustBeInteger, mustBePositive` |
| `Method` | `(1,1) string` | `""` |  |
| `Threshold` | `(1,1) double` | `NaN` |  |
| `RmsWindowMs` | `(1,1) double` | `NaN` |  |
| `MergeGapMs` | `(1,1) double` | `NaN` |  |
| `MinChannels` | `(1,1) double` | `NaN` |  |
| `PadMs` | `(1,1) double` | `NaN` |  |
| `Filter` |  | `[]` | [] -&gt; ds.ArtifactConfig.Filter |
| `FilterType` | `(1,1) string` | `""` | `mustBeMember(opts.FilterType, ["","highpass","lowpass","bandpass"])` |
| `FilterCutoff` | `(1,:) double` | `[]` | `mustBePositive` |
| `FilterOrder` | `(1,1) double` | `NaN` |  |
| `ProgressFcn` |  | `[]` |  |
| `MaxChunkSamples` | `(1,1) double` | `NaN` |  |
| `CommonModeUnreferenced` |  | `[]` | [] -&gt; ds.ArtifactConfig.CommonModeUnreferenced |
| `CommonModeThreshold` | `(1,1) double` | `NaN` |  |
| `UseParallel` | `(1,1) logical` | `false` |  |
| `MaxWorkers` | `(1,1) double` | `NaN` |  |

<details><summary>Help text</summary>

```text
  SUMMARY = ds.analyzeArtifacts() streams the recording one chunk at a time
  (per *.rhd file for the traditional format, or bounded sample windows for the
  split formats - the same one-chunk-in-memory invariant toBin relies on), runs
  detectArtifacts on each chunk with the dataset's ArtifactConfig, and
  accumulates statistics WITHOUT writing anything to disk. It is the read-only
  counterpart to toBin's blanking step, used by the Artifacts tab to preview
  how much of the recording would be zeroed. ExcludeChannels take no part
  in the detection (as in artifactIntervals) and count 0 in channelCounts.
  The chunks are detected against the recording's own baselines, with
  context beside each, and their runs stitched (MergeGapMs) and padded
  (PadMs) once over the whole list (artifactRun), so the summary is the
  same whatever MaxChunkSamples is, and its intervals are
  artifactIntervals' automatic ones.

  Options (any omitted option falls back to ds.ArtifactConfig)
  -----------------------------------------------------------
    Files          (1,:) string  subset/order of files (default: all)
    ChannelOrder   (1,:) double  1-based reorder/subset of amplifier channels
    Method/Threshold/RmsWindowMs/MergeGapMs/MinChannels/PadMs  detection params
      (see detectArtifacts; RmsWindowMs/MergeGapMs/PadMs in milliseconds)
    Filter         (1,1) logical  high/band-pass before detecting (default:
                   ds.ArtifactConfig.Filter, so preview and runs agree)
    FilterType/FilterCutoff/FilterOrder   filter params (default: ArtifactConfig)
    ProgressFcn    function handle  ProgressFcn(i, nChunks, chunkName), before
                   each chunk (serial) or as each chunk finishes (parallel)
    MaxChunkSamples (1,1) double  cap on samples per chunk (split formats)
    CommonModeUnreferenced, CommonModeThreshold   under a common reference,
                   also test the unreferenced recording for a common mode
                   (default: ds.ArtifactConfig's; see artifactIntervals)
    UseParallel    (1,1) logical  run the chunks on a process pool (default
                   false; the result is identical; the rules and the memory
                   cap on workers are those of detectSpikes)
    MaxWorkers     (1,1) double  cap on chunks in flight (NaN = automatic)

  Output SUMMARY struct
  ---------------------
    method, threshold, rmsWindowMs, mergeGapMs, minChannels, padMs
    fs, nSamples, durationSec, nChan, channelNames
    channelCounts  [1 x nChan]  samples each channel exceeded its threshold
                   (0 for ExcludeChannels)
    channelPct     [1 x nChan]  channelCounts as percent of nSamples
    nBlanked       combined samples flagged (would be zeroed on every channel)
    fraction       nBlanked / nSamples
    pctDuration    100 * fraction
    nIntervals     number of contiguous artifact intervals
    intervals      [nIntervals x 2] those intervals, [tStart tEnd] in
                   recording-relative seconds (the artifactIntervals
                   convention; stitched and padded, a run cut by a chunk
                   boundary is one row; not combined with the manual
                   periods)
    files          files analyzed

  See also EphysDataset.detectArtifacts, EphysDataset.toBin.
```

</details>

##### EphysDataset.applyICA

```matlab
X = applyICA(obj, X)
```

Take the chosen ICA components out of [nSamples x nChan] data.

Source: [pipeline/@EphysDataset/applyICA.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/applyICA.m)

<details><summary>Help text</summary>

```text
  Y = ds.applyICA(X): X holds all of the recording's amplifier channels,
  in recording order, as stored (microvolts, double or single). While
  ArtifactConfig.ICA.Enabled is on and ICARemove names components, the
  fitted channels (ICAState.channels, prepareICA) lose those components'
  share, sample by sample:
      Y(:, ch) = X(:, ch) - (X(:, ch) * UR') * AR'
  with UR = U(ICARemove, :) and AR = A(:, ICARemove) of the model
  (icaProjection), the same as X(:, ch) * P' with P = I - AR * UR. The
  other channels (ExcludeChannels and the bad channels in force when the
  model was fitted) are returned unchanged. No mean is subtracted: the
  projection is linear and memoryless, so the result does not depend on
  how the recording is cut into chunks or windows. The products are
  taken channel by channel in a fixed order (element-wise), so a row of
  Y is the same, to the last bit, whatever the rows read with it.

  The projection is computed as (all in double; g = numel(ch), r =
  numel(ICARemove); no matrix product, whose rounding can depend on the
  number of rows):
      Xg = double(X(:, ch));  S = zeros(n, r);
      for k = 1:g, S = S + Xg(:, k) .* UR(:, k).'; end
      for i = 1:r, Xg = Xg - S(:, i) .* AR(:, i).'; end
      X(:, ch) = cast(Xg, class(X));
  Each element is one IEEE multiply and one add per term, in that
  order: S(t, i) = (...((0 + x1*u1) + x2*u2) ...) + xg*ug, then
  y(t, j) = (...(x(t, j) - s1*a1) ...) - sr*ar. deriveSignals repeats it.

  X is returned unchanged while ICA is off or no component is removed.
  It settles the model and the choice first (prepareICA: it may fit the
  model, void a choice made on another model, or suggest the components
  under Selection "auto"); with nothing chosen and nothing to suggest it
  fits nothing.

  readChunkUV and readWindowUV call it on the recording as stored, before
  the local and the common reference (applyReference), unless Denoise is
  false.

  A component ICARemove names that the model does not have is an error
  (EphysDataset:applyICA:BadComponents), and so is an X without the
  recording's NumChannels columns (EphysDataset:applyICA:BadChannels) or
  of an integer class (EphysDataset:applyICA:NotFloat).

  See also EphysDataset.prepareICA, icaProjection, EphysDataset.readChunkUV,
  EphysDataset.applyReference, EphysDataset.icaHash.
```

</details>

##### EphysDataset.applyLocalReference

```matlab
X = applyLocalReference(obj, X)
```

Subtract each group's local reference channel from [nSamples x nChan] data.

Source: [pipeline/@EphysDataset/applyLocalReference.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/applyLocalReference.m)

<details><summary>Help text</summary>

```text
  Y = ds.applyLocalReference(X): while ArtifactConfig.LocalReference is
  on, each group of LocalReferenceMap has its reference channel
  subtracted, sample by sample, from the group's channels. X holds all
  of the recording's amplifier channels, in recording order
  (microvolts). The reference columns are taken from X before any
  column is changed, so a reference channel that is itself in another
  group is subtracted as it is in X. A reference channel in its own
  group becomes zeros, so every step leaves it out
  (localReferenceZeroed, excludedChannels). Channels in no group are
  returned unchanged (channels off the probe; localReferenceProblems
  requires every channel on the probe to be in a group). While
  LocalReference is off, or for an empty X, X is returned unchanged.
  Each sample is referenced on its own, so the result does not depend
  on how the recording is cut into chunks or windows.

  applyReference calls it before the common reference, so readChunkUV
  and readWindowUV subtract it first, and deriveSignals does the same:
  the common reference (CAR / CMR) is taken over the locally referenced
  channels.

  With LocalReference on and no group, it is an error
  (EphysDataset:LocalReference:NotSet), and so is a group channel past
  the columns of X (EphysDataset:LocalReference:BadChannels).

  See also EphysDataset.applyReference, EphysDataset.localReferenceProblems,
  EphysDataset.localReferenceZeroed, LocalReferenceDialog.
```

</details>

##### EphysDataset.applyManifest

```matlab
[tf, why] = applyManifest(obj)
```

Restore the editable per-dataset state from the

<details><summary>Help text</summary>

```text
  on-disk manifest (if present) so a re-scan recovers prior work:
  probe file, channel exclusions, tags (those that are not
  valid, or are past TagSet.MaxTags, are dropped with a warning,
  EphysDataset:applyManifest:Tags), manual artifact periods, the
  detected artifacts' bounds moved by hand, an
  explicit ("manual") sorting folder, the behavior file and the
  records of how each output was made (Processing) and the
  custom block (Custom, addToManifest) and the variables with their
  history (Variables, VariableHistory; invalid ones are dropped
  with a warning, EphysDataset:applyManifest:Variables). The object notes the
  file's "updated" value and size and the state it restored,
  which writeManifest compares to see that another session has
  saved since. The
  probe, sorting folder and behavior file are restored as
  recorded even while they are not there (an unplugged disk, a
  share that is down): the steps then report them missing rather
  than use something else, and the next writeManifest keeps them.
  TF is true when a manifest was found and read. WHY is "" then,
  and when there is none; otherwise it says why the manifest was
  ignored ("not valid JSON", "unknown schema ..."), with a warning
  (EphysDataset:applyManifest:Unreadable / :Schema). Header
  metadata is always re-parsed. Only the current schema
  (ManifestSchema) is read.
```

</details>

##### EphysDataset.applyReference

```matlab
X = applyReference(obj, X)
```

Subtract the local, then the common reference from [nSamples x nChan] data.

Source: [pipeline/@EphysDataset/applyReference.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/applyReference.m)

<details><summary>Help text</summary>

```text
  Y = ds.applyReference(X) first subtracts the local reference while
  ArtifactConfig.LocalReference is on (applyLocalReference: each group's
  reference channel from the group's channels), then, sample by sample,
  one global
  reference from every channel of X (all of the recording's amplifier
  channels, in recording order, microvolts), as ArtifactConfig.Reference
  says:
    "none"  X is returned unchanged
    "car"   common average reference: the mean across the reference
            channels (Ludwig et al. 2009, J Neurophysiol 101:1679)
    "cmr"   common median reference: their median, which a large spike or
            artifact on a few channels cannot drag along
  The reference channels are referenceChannels(): every channel except
  ExcludeChannels and ReferenceExclude. Those channels are still
  referenced; they only stay out of the average. Each sample is referenced
  on its own, so the result does not depend on how the recording is cut
  into chunks or windows. With the local reference on, the common
  reference is taken over the locally referenced channels.

  readChunkUV and readWindowUV call this on every read, so the reference
  comes before artifact detection, the noise levels of the artifact fill,
  the Kilosort4 .bin and spike detection; deriveSignals subtracts the same
  reference (referenceTrace) from the derived signals that take it
  (referenceSignals: MUA and SPIKE by default). The one exception is the
  "commonmode" artifact detector, which looks for the very mean this
  subtracts and so reads the chunk unreferenced. readData itself returns
  the recording as stored.

  See also EphysDataset.referenceTrace, EphysDataset.referenceChannels,
  EphysDataset.suggestReferenceExclude, EphysDataset.applyLocalReference,
  EphysDataset.prepareReference.
```

</details>

##### EphysDataset.artifactIntervals

```matlab
[iv, detected] = artifactIntervals(obj, opts)
```

Merged artifact periods (seconds) erased before sorting.

Source: [pipeline/@EphysDataset/artifactIntervals.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/artifactIntervals.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `IncludeAuto` |  | `[]` | [] -&gt; ds.ArtifactConfig.Enabled |
| `IncludeManual` | `(1,1) logical` | `true` |  |
| `Files` | `(1,:) string` | `string.empty(1,0)` |  |
| `Method` | `(1,1) string` | `""` |  |
| `Threshold` | `(1,1) double` | `NaN` |  |
| `RmsWindowMs` | `(1,1) double` | `NaN` |  |
| `MergeGapMs` | `(1,1) double` | `NaN` |  |
| `MinChannels` | `(1,1) double` | `NaN` |  |
| `PadMs` | `(1,1) double` | `NaN` |  |
| `Filter` |  | `[]` | [] -&gt; ds.ArtifactConfig.Filter |
| `FilterType` | `(1,1) string` | `""` | `mustBeMember(opts.FilterType, ["","highpass","lowpass","bandpass"])` |
| `FilterCutoff` | `(1,:) double` | `[]` | `mustBePositive` |
| `FilterOrder` | `(1,1) double` | `NaN` |  |
| `MaxChunkSamples` | `(1,1) double` | `NaN` |  |
| `CommonModeUnreferenced` |  | `[]` | [] -&gt; ds.ArtifactConfig.CommonModeUnreferenced |
| `CommonModeThreshold` | `(1,1) double` | `NaN` |  |
| `UseParallel` | `(1,1) logical` | `false` |  |
| `MaxWorkers` | `(1,1) double` | `NaN` |  |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  IV = ds.artifactIntervals() returns a [k x 2] matrix of [tStart tEnd] in
  seconds, recording-relative (file 1 = t0), combining:
    * every manual period in ds.ManualArtifacts (unless IncludeManual is
      false), and
    * the automatic amplitude-deviation detector's intervals when
      ds.ArtifactConfig.Enabled (or opts.IncludeAuto) is true, with the
      bounds moved by hand in ds.ArtifactAdjustments (adjustArtifacts;
      unless IncludeManual is false).
  Overlapping / adjacent periods are merged into one. Every period is
  half-open, [tStart tEnd) on the 0-based sample clock (detectArtifacts,
  manualArtifactMask), so an artifact cut by a chunk boundary comes back as
  one period. runKilosort passes this list to toBin, which erases exactly
  these spans in the .bin it feeds Kilosort4; the recording files are never
  modified.

  [IV, DETECTED] = ds.artifactIntervals(...) also returns how the detection
  ran, for toBin's report: struct(channelCounts [1 x nChan], samples each
  channel exceeded its threshold; rmsWindowMs, the window as resolved;
  summary, the whole of it as analyzeArtifacts returns it, which the
  pipeline's artifact cache keeps for the Artifacts tab). Its
  channelCounts and summary are [] and its rmsWindowMs NaN when nothing
  was detected on.

  Auto intervals are found with the same streamPlan + artifactChunk loop the
  Artifacts-tab preview uses (analyzeArtifacts), one chunk in memory at a time
  (per worker with UseParallel), so the preview and the actual run agree.
  Each chunk's intervals are shifted by the running sample offset so they are
  global (recording-relative), then stitched (MergeGapMs) and padded (PadMs)
  once over the whole list. The baselines of "rms" and "mad" are the
  recording's own, and a chunk is read with context beside it for the filter
  and the running RMS, so the result depends on neither UseParallel nor
  MaxChunkSamples (artifactRun). A reference that a derived signal does not
  take (the LFP, by default) would hide a broad artifact the reference
  cancels: so under a common reference (CAR / CMR) the
  recording as recorded is also tested for a common mode above
  CommonModeThreshold (see below).
  ExcludeChannels take no part in the detection: a dead or broken site
  (which after a common reference also carries the reference's inverse)
  must not erase a period on every channel. A detection is recorded in
  ds.Processing.artifacts (recordDetection: the settings as run, the
  reference read through, what it found) for the manifest's processing
  block.

  Options (auto-detection params; each omitted option falls back to
  ds.ArtifactConfig)
  -------------------------------------------------------------------
    IncludeAuto  logical  run the detector (default = ds.ArtifactConfig.Enabled)
    IncludeManual logical  add ds.ManualArtifacts and apply
      ds.ArtifactAdjustments (default true; false gives the automatic
      detection alone, as the detector finds it and EphysPipeline caches it)
    Files        (1,:) string  subset/order of files (default: all)
    Method/Threshold/RmsWindowMs/MergeGapMs/MinChannels/PadMs   detection params
    Filter/FilterType/FilterCutoff/FilterOrder   detect on a filtered view
      (default: ds.ArtifactConfig.Filter etc., so a config with Filter=true
      is honored by runs, the preview and the Visualize overlay alike)
    MaxChunkSamples (1,1) double  cap on samples per chunk (split formats)
    CommonModeUnreferenced logical  under a common reference, also flag
      the samples where the unreferenced recording's mean across the
      channels that take part exceeds CommonModeThreshold, and combine the
      two (default: ds.ArtifactConfig's, true; ignored for Reference "none"
      and Method "commonmode", which read the recording unreferenced
      already). The reference removes a broad artifact from the signals that
      take it, but not from the ones derived without it (deriveSignals: the
      LFP unless referenceSignals says otherwise).
    CommonModeThreshold (1,1) double  that test's threshold, microvolts
      (default: ds.ArtifactConfig's, 1500)
    UseParallel  (1,1) logical  run the chunks on a process pool (default
      false); the rules and the memory cap on workers are those of
      detectSpikes, and a warning reports a fall-back to serial
    MaxWorkers   (1,1) double  cap on chunks in flight (NaN = automatic)
    ProgressFcn  function handle  ProgressFcn(i, nChunks, chunkName), before
      each chunk (serial) or as each chunk finishes (parallel)

  See also EphysDataset.detectArtifacts, EphysDataset.analyzeArtifacts,
  EphysDataset.runKilosort, EphysDataset.ManualArtifacts.
```

</details>

##### EphysDataset.artifactSamples

```matlab
rows = artifactSamples(iv, Fs, nSamp)
```

The samples [k x 2] artifact periods replace.

<details><summary>Help text</summary>

```text
  ROWS = EphysDataset.artifactSamples(IV, FS, NSAMP) returns the
  [first last] 1-based rows of a recording at FS (NSAMP rows)
  inside the [k x 2] second periods IV, merged where they touch.
  A period [a b) covers 0-based samples round(a*FS) ..
  round(b*FS) - 1, the samples a detectArtifacts interval came
  from, so every route that erases or rejects them (the .bin,
  the derived signals, spike rejection) takes the same samples.
  A reversed period (b < a) is empty, as in mergeIntervals.
  See also manualArtifactMask, intervalRows.
```

</details>

##### EphysDataset.artifactsFile

```matlab
f = artifactsFile(obj)
```

Path of the artifact-interval file (&lt;outputFolder&gt;/&lt;Name&gt;_artifacts.json).

<details><summary>Help text</summary>

```text
  Written by EphysPipeline.artifactIntervalsFor when
  Artifacts.CacheIntervals is on; it is not there otherwise.
```

</details>

##### EphysDataset.artifactsManifest

```matlab
s = artifactsManifest(obj)
```

Manifest block describing the dataset's artifacts.

<details><summary>Help text</summary>

```text
  file / exists / created / detected / detected_s come from the
  artifact-interval file (artifactsFile): the number of
  automatically detected artifacts and their total length in
  seconds, null when there is no readable file. manual and
  adjusted count the manual periods and the detected artifacts
  moved by hand. handling is ArtifactHandling (null before a
  config is applied). The intervals themselves stay in the file.
```

</details>

##### EphysDataset.associateFolderBehavior

```matlab
tf = associateFolderBehavior(obj)
```

Associate the Epsych2 session file kept in the recording folder.

Source: [pipeline/@EphysDataset/associateFolderBehavior.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/associateFolderBehavior.m)

<details><summary>Help text</summary>

```text
  TF = ds.associateFolderBehavior() sets BehaviorFile when none is
  associated (BehaviorFile is "": a recorded one is kept even while its
  file is not there, e.g. on a disk that is not connected) and the recording
  folder holds exactly one Epsych2 session file (a .mat with Data and
  Info) at its top level. That is where the app's Copy tab puts a
  session's ePsych file, or its stitched file, next to the recording.
  Returns true when it set BehaviorFile. With none, or several, nothing
  changes: several files are left to the behavior step or to the user,
  with a warning (EphysDataset:associateFolderBehavior:SeveralBehaviorFiles)
  naming them, since a session folder is meant to hold one.
  The manifest is not written here (EphysProject.refresh writes it).

  The behavior, signals, spikes and export outputs do not hold Data and
  Info, so an output folder next to the recording is never mistaken for
  one.

  See also findEpsychSessions, EphysProject.refresh, matchEpsychSession.
```

</details>

##### EphysDataset.autoApproveTrialPairing

```matlab
[P, tf] = autoApproveTrialPairing(obj, P)
```

Approve a pairing whose trial and interval counts match.

Source: [pipeline/@EphysDataset/autoApproveTrialPairing.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/autoApproveTrialPairing.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `P` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  [P, TF] = ds.autoApproveTrialPairing(P) records P (pairTrials) in the
  manifest as approved, marked automatic (auto_approved), when it is not
  approved yet, cuts and drops nothing, the Epsych2 session has as many
  trials as the trial line has intervals (at least one), the Epsych2
  timestamps agree with the line's trial ends (P.timingMismatch is 0) and
  no trial is paired with an interval cut off by the recording start or
  end (no "partial" flag). TF says whether it did, and P comes back with
  status, autoApproved, recorded and stale updated. Anything else is left
  for review: a count mismatch, a timing mismatch (counts that agree by
  chance, e.g. one glitch pulse and one missing pulse), a partial edge
  interval, a pairing whose cuts or drops resolved a mismatch (those are
  the user's to approve) and a pairing that is already approved. A
  recorded "unreviewed" pairing without cuts is approved like a new one.
  Behavior.AutoApprove turns this on for the behavior step and for the
  app's Trials tab.

  See also EphysDataset.pairTrials, EphysDataset.setTrialPairing.
```

</details>

##### EphysDataset.behaviorManifest

```matlab
s = behaviorManifest(obj)
```

Manifest block for the associated Epsych2 session.

<details><summary>Help text</summary>

```text
  file (as recorded, even while it is not there), exists,
  subject, start_time, n_trials (only Info is read, once while the
  file's size and time stay the same; any read
  failure leaves the summary fields empty) and pairing (the
  recorded TrialPairing, [] when none).
```

</details>

##### EphysDataset.behaviorSource

```matlab
[src, store] = behaviorSource(obj)
```

Where this dataset's trials come from.

Source: [pipeline/@EphysDataset/behaviorSource.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/behaviorSource.m)

<details><summary>Help text</summary>

```text
  [SRC, STORE] = ds.behaviorSource() returns
    "epsych2"  an Epsych2 session is associated (BehaviorFile, also while
               its file is not there); it always wins
    "epocs"    no session, and the recording is a TDT block whose event
               line TrialConfig.TrialLine is one of its epoc stores: each
               epoc of that store is a trial and the other epoc stores give
               the trial parameters (see readBehavior, TDTReader.epocTrials);
               STORE is the store's name (the line's native name)
    ""         neither
  The trial line is matched by its final name (after LabelField /
  LineNames), as pairTrials matches it.

  See also EphysDataset.readBehavior, EphysDataset.pairTrials.
```

</details>

##### EphysDataset.behaviorStruct

```matlab
b = behaviorStruct(obj, opts)
```

The associated Epsych2 session as one struct, or [].

Source: [pipeline/@EphysDataset/behaviorStruct.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/behaviorStruct.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Pairing` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  B = ds.behaviorStruct() loads BehaviorFile (see readBehavior) and packs
  it as one struct (behaviorToMat saves it as the "behavior" variable of
  <Name>_behavior.mat):
    trials     table, one row per trial (readEpsychSession)
    info       the Epsych2 Info snapshot
    meta       file, stem, subject, startTime, nTrials, responseCodeField...
    file, subject, startTime, nTrials   copied from meta for convenience
    pairing    [] unless a pairing is given (below)
    derivedEvents   the derived events (deriveEvents' D, 1 x 0 without a
               pairing or definitions)
    derivedEventsFailed   the definitions that could not be made here
               (deriveEvents' FAILED: index, name, identifier, message)
  Returns [] when no behavior file is associated or it no longer exists,
  unless the trials come from a TDT block's epocs (behaviorSource
  "epocs"; file is "" then, see readBehavior).

  B = ds.behaviorStruct(Pairing=P) with P from pairTrials also appends the
  pairing columns to trials (TrialOnset / TrialOffset seconds, sample rows
  at the recording rate and per derived signal, PairingFlag, TrialEvents,
  ... see pairEpsychTrials) and sets pairing to the summary: status,
  autoApproved, trialLine, invertedLines, Fs, nSamples, signalFs,
  nTrials, nIntervals, nPaired, cutTrials, cutIntervals, dropIntervals,
  countMismatch, timingMismatch (the first trial whose end disagrees with
  the Epsych2 clock; 0: none), warnings, partialIntervals,
  unpairedTrials, unpairedIntervals, fingerprint, summary and conventions
  (how times and samples are counted).

  With a pairing, the derived events of TrialConfig.DerivedEvents are cut
  from the pairing's events (deriveEvents) and kept as derivedEvents: each
  is also added to every trial's TrialEvents / TrialEventSamples like a
  recorded line, and one marked InDataset adds a logical trials column of
  its name (true where the trial meets its conditions). A definition that
  cannot be made for this session (e.g. a condition on a parameter its
  trials do not have) is left out with a warning
  (EphysDataset:behaviorStruct:DerivedEvent) and listed in
  derivedEventsFailed. Without a pairing they are all left out, with a
  warning (EphysDataset:behaviorStruct:NoPairing).

  See also EphysDataset.readBehavior, EphysDataset.behaviorToMat,
  EphysDataset.pairTrials, readEpsychSession.
```

</details>

##### EphysDataset.behaviorToMat

```matlab
out = behaviorToMat(obj, opts)
```

Save the associated Epsych2 session to its own .mat file.

Source: [pipeline/@EphysDataset/behaviorToMat.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/behaviorToMat.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `File` | `(1,1) string` | `""` |  |
| `MatVersion` | `(1,1) string` | `"-v7"` | `mustBeMember(opts.MatVersion, ["-v7.3", "-v7"])` |
| `Overwrite` | `(1,1) logical` | `false` |  |
| `Pairing` |  | `[]` |  |
| `UpdateExtract` | `(1,1) logical` | `true` |  |
| `Provenance` |  | `[]` | ephysProvenance() of the run writing it ([] = made here) |

<details><summary>Help text</summary>

```text
  OUT = ds.behaviorToMat(Name=Value) writes the behavior data of this
  dataset once, next to its other outputs, so the signal, spikes and
  export files do not each carry a copy. The Epsych2 session file itself
  is only read.

  Variables in the file
  ---------------------
    behavior    EphysDataset.behaviorStruct: trials (table), info, meta,
                file, subject, startTime, nTrials, pairing (with Pairing,
                trials also carries the trial onset / offset columns)
    pairing     a copy of behavior.pairing (the pairing summary: status,
                cuts, drops, fingerprint ...), small, so setTrialPairing
                can tell what a file carries without loading the trials
    conversion  provenance: tool, created, dataset, tags, variables,
               variableInfo, sourceFolder,
                behaviorFile

  The file is written as -v7 (compressed, loads in milliseconds even with
  struct-array columns such as TrialEvents: 0.04 s against 1.79 s as -v7.3
  at 2000 trials x 8 lines) and as -v7.3 only when a variable would be
  over 2 GB, the limit of -v7.

  Options
  -------
    File        target (default <outputFolder>/<Name>_behavior.mat)
    MatVersion  "-v7" (default; "-v7.3" instead when a variable would
                exceed 2 GB) | "-v7.3"
    Overwrite   false (default): error if File already exists
    Pairing     [] (default) or a pairTrials result to add to the trials
                (and the derived events of TrialConfig.DerivedEvents)
    UpdateExtract  true (default): when the extract exists, bring the
                derived events in its events up to date
                (writeExtractEvents: those marked InDataset, without
                deriving the signals again); only with File the default

  Errors with EphysDataset:behaviorToMat:NoFile when no Epsych2 session is
  associated (BehaviorFile) or it no longer exists, unless the trials come
  from a TDT block's epocs (behaviorSource "epocs"; behaviorFile is "").

  OUT fields: file, bytes, seconds, behaviorFile, nTrials, paired (true
  when the pairing columns were written), derivedEvents (the names of the
  derived events written), derivedFailed (one message per derived event
  that could not be made, see behaviorStruct) and extractFiles (the
  extract files whose events were rewritten).

  ds.Processing.behavior records how the file was made (the options, the
  pairing, TrialConfig with the derived events' definitions) for the
  manifest's processing block.

  See also EphysDataset.behaviorStruct, EphysDataset.readBehavior,
  DatasetOutputs.
```

</details>

##### EphysDataset.binFolder

```matlab
p = binFolder(obj)
```

The folder BinFile is in: BinDir, defaulting to outputFolder().

##### EphysDataset.binScale

```matlab
[scale, source] = binScale(obj, dtype)
```

The .bin's units per microvolt for this recording.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `dtype` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  [SCALE, SOURCE] = ds.binScale(DTYPE) is what toBin, matrixToBin and
  runKilosort use when no Scale= is passed (DTYPE: the .bin's, default
  ds.Dtype):
    - ds.Scale when it is a number (SOURCE "set: ds.Scale");
    - else the recording's own resolution, 1 / its microvolts per
      stored unit (EphysReader.storageFormat), when every channel
      has the same one and one stored unit maps onto one unit of
      an int16 .bin without clipping: int16 samples, uint16 less
      32768 (Intan's *.rhd) or int8. The .bin then holds the
      recording's own integers: nothing is quantised again
      (SOURCE starts "native");
    - else DefaultScale (1/0.195), and SOURCE starts "default" and
      says why (floating-point samples, mixed resolutions, wider
      integers, a float .bin, or a reader that cannot tell).
  Filtering, a common reference or an artifact fill change the
  values, so only an unprocessed .bin is lossless.
```

</details>

##### EphysDataset.blankArtifacts

```matlab
X = blankArtifacts(obj, X, mask, opts)
```

Replace artifact samples in [nSamples x nChan] data.

Source: [pipeline/@EphysDataset/blankArtifacts.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/blankArtifacts.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `X` | `double` | *(required)* |  |
| `mask` | `(:,1) logical` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Fill` | `(1,1) string` | `"zero"` | `mustBeMember(opts.Fill, ["zero","noise","hold","nan"])` |
| `NoiseSigma` | `(1,:) double` | `[]` | `mustBeNonnegative` |
| `NoiseCenter` | `(1,:) double` | `[]` |  |
| `Context` | `double` | `[]` |  |
| `Fs` | `(1,1) double` | `NaN` |  |
| `Stream` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  Y = ds.blankArtifacts(X, MASK) sets the rows of X flagged by the logical
  MASK (as returned by detectArtifacts) to zero on every channel.

  Y = ds.blankArtifacts(X, MASK, opts) with:
    Fill   "zero" | "noise" | "hold" | "nan"   (default "zero")
           "zero"  set flagged samples to 0
           "noise" replace each flagged run with a straight line from the
                   signal's level just before it to its level just after
                   it - the mean of the 1 ms of clean samples on either
                   side, per channel - plus Gaussian noise matched to each
                   channel's own noise level (see NoiseSigma). The line
                   keeps the fill on the local broadband level (LFP, an
                   artifact's tail), so the run's edges leave no step for
                   a sorter's high-pass to turn into spike-like
                   transients. A run with clean samples on one side only
                   (at the start or end of X) is held at that side's
                   level; see Context. A sorter reads a zeroed block as a
                   signal discontinuity - Kilosort4's whitening, threshold
                   and drift estimates all assume continuous noise - so
                   noise is what the pipeline fills artifact periods with
                   by default (ArtifactConfig.Fill).
           "hold"  hold the last clean sample value across each flagged run
           "nan"   set flagged samples to NaN (caller must handle before int16)
    NoiseSigma   scalar or [1 x nChan] per-channel SD of the noise, in the
                 units of X (microvolts). Default [] estimates it from the
                 unflagged rows of X itself (robust SD, 1.4826 x MAD);
                 pass ds.noiseLevels() to match the whole recording.
    NoiseCenter  scalar or [1 x nChan] level of a run with no clean sample
                 on either side - the mask covers X and no Context is given
                 (default []: the median of the unflagged rows of X, or of
                 every row when there are none).
    Context      [k x nChan] clean samples that came just before X, e.g.
                 the end of the previous chunk of a stream: a run at X's
                 first row starts from their mean (default []: such a run
                 is held at the level after it). toBin passes the clean
                 samples before the run a chunk ended in, so a run cut by
                 a chunk boundary stays continuous.
    Fs           sample rate (Hz) the 1 ms is counted in (default ds.Fs)
    Stream       RandStream used to draw the noise, so a run is
                 reproducible (default []: the global stream).

  The mask length must equal size(X,1).

  See also EphysDataset.detectArtifacts, EphysDataset.noiseLevels.
```

</details>

##### EphysDataset.channelLayout

```matlab
L = channelLayout(obj, opts)
```

Where each recording channel sits on the assigned probe.

Source: [pipeline/@EphysDataset/channelLayout.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/channelLayout.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `ProbeFile` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  L = ds.channelLayout() reads ProbeFile (a Kilosort4 probe .json: chanMap,
  xc, yc, kcoords) and places the amplifier channels, in recording order
  (the columns readWindowUV and readChunkUV return).
  L = ds.channelLayout(ProbeFile=F) reads F instead when it is not "": the
  probe a dataset is used with when it has none of its own (the pipeline
  config's default probe, EphysPipeline.probeFor). L has:
    hasProbe  true when ProbeFile is readable and places at least one channel
    shank     [1 x nChan] the channel's shank (kcoords; 1 when the probe
              has none), NaN when the channel is not on the probe
    x, y      [1 x nChan] the site's position (xc, yc) in um, NaN off the probe
    order     [1 x nChan] the channels as they sit on the probe: by shank,
              then from the top of the shank down (yc descending, as the
              Probe tab draws it), then left to right; channels not on
              the probe last, in recording order
    shanks    [1 x k] the shanks holding at least one channel, ascending
    connected [1 x nChan] true where the channel's site is on the probe
              and connected (the probe's connected field; every site
              when it has none), false off the probe
  Probe chanMap values are .bin rows, 0-based: channel c (in recording
  order) sits at the site whose chanMap value is c - 1, as Kilosort4 and
  readPhyUnits read the probe. A recording with channels disabled at
  acquisition is placed by hardware number first (recordedProbe): the
  sites of the channels not recorded are left out, the others keep their
  channel. Without a usable probe every channel is off it and ORDER is
  1:nChan. The file is read on every call.

  See also EphysDataset.recordedProbe, EphysDataset.runKilosort,
  EphysDataset.readPhyUnits, EphysPipeline.probeFor.
```

</details>

##### EphysDataset.defaultArtifactConfig

```matlab
cfg = defaultArtifactConfig()
```

Default automatic artifact-detection settings.

<details><summary>Help text</summary>

```text
  Used to initialize ArtifactConfig. RmsWindowMs/MergeGapMs/PadMs
  are in milliseconds (converted to samples with Fs at run time);
  RmsWindowMs NaN means "auto" (~1 ms).
  Filter/FilterType/FilterCutoff/FilterOrder make the detector run
  on a filtered view of each chunk (e.g. high-pass 300 Hz) instead
  of broadband; they apply everywhere the config is consulted
  (artifactIntervals, analyzeArtifacts, the Visualize overlay).
  CommonModeUnreferenced/CommonModeThreshold: under a common
  reference the automatic detection also flags the samples where
  the unreferenced recording's mean across the channels that take
  part exceeds the threshold (artifactIntervals; the reference
  removes a broad artifact from the signals that take it, not
  from the ones derived without it).
  Fill/NoiseBandHz/NoiseSeed say how the flagged periods are
  erased rather than which ones they are: by default with
  Gaussian noise matched to the recording's own noise level
  (noiseLevels), because Kilosort4 reads a block of zeros across
  every channel as a signal discontinuity - its whitening,
  threshold and drift estimates all assume continuous noise.
  Reference/ReferenceBadLow/ReferenceBadHigh set the common
  reference subtracted from every read before anything else
  (applyReference): "none", "car" (mean) or "cmr" (median) of
  the channels whose noise floor lies within [Low High] times
  the median across channels (suggestReferenceExclude). The
  pipeline sets them from its config's Reference section
  (Mode, BadLow, BadHigh; EphysPipelineConfig.artifactConfig).
  LocalReference
  (Reference.Local) subtracts the dataset's LocalReferenceMap
  first, a reference channel per shank or per probe
  (applyLocalReference); the common reference is then taken
  over the locally referenced channels. ICA (defaultICA; the
  config's ICA section) takes the dataset's ICA components
  ICARemove out of the recording as stored before both
  references (prepareICA, applyICA).
```

</details>

##### EphysDataset.defaultICA

```matlab
c = defaultICA()
```

The ICA denoising options (ArtifactConfig.ICA; the config's ICA section).

<details><summary>Help text</summary>

```text
  Enabled (false): every denoised read takes out the dataset's
  ICARemove components (applyICA). Method "picard" | "rica"
  (icaFit). NumComponents NaN = the fit sample's numerical
  rank. The fit sample (prepareICA): segments of FitSegmentSec
  seconds spread evenly over the recording, high-passed at
  FitHighpassHz (0 = none), max(FitSamples, 30 x channels^2)
  rows. Tolerance: the fit's convergence threshold (icaFit's
  Tolerance; NaN = the method's own, 1e-7 for picard, 1e-6 for
  rica). MaxIterations: the most iterations the fit may take
  before it is an error (icaFit's MaxIterations; NaN = the
  method's own, 500 for picard, 1000 for each of rica's
  fits). Device "cpu" | "gpu": where picard's fit runs
  (icaFit's Device; rica always on the CPU). Selection
  "manual" (a run stops on a dataset whose components were
  not chosen, icaProblems) | "auto" (icaSuggest chooses for a
  dataset never reviewed). LineHz and the
  Suggest_* thresholds are icaFit's line ratio and icaSuggest's
  rules (Breadth, CarCorr, LineRatio, Kurtosis, ArtifactRatio;
  NaN = rule off).
```

</details>

##### EphysDataset.defaultTrialConfig

```matlab
cfg = defaultTrialConfig()
```

Default trial-pairing and line-naming settings.

<details><summary>Help text</summary>

```text
  TrialLine       digital line held high during each trial
  InvertedLines   lines with inverted polarity: on while low,
                  onset = falling edge (default none)
  SignalFs        struct of derived-signal rates (e.g. LFP: 1000)
                  for per-signal sample columns
  LabelField      "custom" | "native": each line's default name
  LineNames       "native=name" entries renaming lines (e.g.
                  "TTL4=InTrial"); see relabelEvents
  DerivedEvents   new lines cut from a line by trial conditions,
                  added by behaviorStruct (struct array, see
                  deriveEvents; default none)
  TrialLine and InvertedLines use the final names.
```

</details>

##### EphysDataset.deriveSignals

```matlab
[Y, ev, info] = deriveSignals(obj, opts)
```

Read the recording and derive LFP, MUA and/or spike-band signals.

Source: [pipeline/@EphysDataset/deriveSignals.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/deriveSignals.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `channelRemap` | `(1,:) double` | `[]` | `mustBeInteger, mustBePositive` |
| `badChannels` | `double` | `[]` |  |
| `keepAmpChannels` | `double` | `[]` | `mustBeInteger, mustBePositive` |
| `dataTypeOut` | `(1,:) string` | `"LFP"` |  |
| `LFP_Fs` | `(1,1) double` | `1000` | `mustBePositive, mustBeFinite` |
| `LFP_bpLoHi` | `(1,2) double` | `[0 Inf]` | `mustBeNonnegative` |
| `LFP_NotchHz` | `(1,:) double` | `[]` | `mustBePositive, mustBeFinite` |
| `LFP_NotchBW` | `(1,1) double` | `2` | `mustBePositive, mustBeFinite` |
| `MUA_Fs` | `(1,1) double` | `2000` | `mustBePositive, mustBeFinite` |
| `SPIKE_Fs` | `(1,1) double` | `inf` | `mustBePositive` |
| `MUA_IntegrationHz` | `(1,1) double` | `1000` | `mustBePositive` |
| `MUA_bpLoHi` | `(1,2) double` | `[300 5000]` | `mustBePositive` |
| `SPIKE_bpLoHi` | `(1,2) double` | `[300 5000]` | `mustBePositive` |
| `labelField` | `(1,1) string` | `""` | `mustBeMember(opts.labelField, ["" "custom" "native"])` |
| `lineNames` |  | `[]` | `mustBeNameList` |
| `invertedLines` |  | `[]` | `mustBeNameList` |
| `probeFile` | `(1,1) string` | `""` |  |
| `referenceSignals` | `(1,:) string` | `["MUA" "SPIKE"]` |  |
| `icaSignals` | `(1,:) string` | `["LFP" "MUA" "SPIKE"]` |  |
| `artifactIntervals` | `(:,2) double` | `zeros(0, 2)` | `mustBeFinite` |
| `lineNoise` | `(1,1) struct` | `struct()` |  |
| `memoryLimit` | `(1,1) double` | `NaN` |  |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  [Y, EVENTS, INFO] = ds.deriveSignals(Name=Value) reads the whole recording
  through EphysDataset.readData -- so every supported layout works
  (traditional *.rhd, one-file-per-signal, one-file-per-channel) -- then
  derives the requested continuous signals and the digital-input events.
  The dataset's common reference (ArtifactConfig.Reference: CAR / CMR over
  referenceChannels, referenceTrace) is subtracted, once, from the signals
  referenceSignals names (MUA and SPIKE by default; the LFP is taken as
  recorded), as the .bin and spike detection take it, and the artifact
  periods (artifactIntervals) are erased after it, so every signal derives
  from the cleaned recording. While ArtifactConfig.LocalReference is on,
  those signals take the local reference first (applyLocalReference:
  each group's reference channel, as recorded, from its channels), and
  the common reference is taken over the locally referenced channels;
  it is on alone when Reference is "none".
  While ArtifactConfig.ICA is on and the dataset removes components
  (ICARemove), the signals icaSignals names (all three by default) take
  the ICA projection first, on the recording as stored: the removed
  components' share is subtracted from every channel the model was
  fitted on (prepareICA, icaProjection), and the local and the common
  reference of those signals are taken over the cleaned channels.
  This is the implementation behind INTAN2MATLAB, which is a thin wrapper
  around it: option names, processing and outputs are the same.

  Outputs
  -------
  Y       struct with fields LFP, MUA, SPIKE (nSamples x nChan single) and
          AUX. Only the fields requested in dataTypeOut are filled; the
          others are single([]). Row k of a signal is at t = (k-1)/Fs, Fs
          being INFO.<type>.Fs.
      Y.LFP   amplifier data resampled to LFP_Fs, then (only if requested)
              zero-phase Butterworth band-limiting LFP_bpLoHi and notch
              filters LFP_NotchHz, designed and applied at LFP_Fs. With the
              defaults no filter beyond RESAMPLE's anti-aliasing is applied.
      Y.MUA   zero-phase 4th-order Butterworth bandpass MUA_bpLoHi,
              rectified (ABS), integrated by a zero-phase 4th-order
              Butterworth low-pass at MUA_IntegrationHz (both designed and
              applied at the original rate), then resampled to MUA_Fs
              (Lakatos et al. 2005, J Neurophysiol 94:1904: 300-5000 Hz,
              rectified, "integrated down to 1 kHz (sampled at 2 kHz)").
      Y.SPIKE optionally resampled to SPIKE_Fs (Inf = original rate), then a
              zero-phase 4th-order Butterworth bandpass SPIKE_bpLoHi
              designed at SPIKE_Fs.
      Every filter runs in double precision, a block of channels at a
      time: the MUA and SPIKE bandpasses through
      EphysDataset.filterContinuous (FILTFILT), the LFP filters as
      second-order sections with FILTFILT. The results are stored as
      single.
      Y.AUX   the auxiliary inputs (the headstage accelerometer, 3 per Intan
              headstage) unprocessed, [nSamples x nAux] single VOLTS at their
              own rate (info.AUX.Fs). Not affected by keepAmpChannels,
              badChannels or channelRemap. When the recording has no aux
              inputs Y.AUX stays empty, info.AUX is absent and a
              EphysDataset:deriveSignals:NoAux warning is issued.
  EVENTS  struct, one field per digital input line (named by labelField
          and lineNames, see EphysDataset.relabelEvents), each [k x 2]
          [t_on t_off] in seconds on the original amplifier time base.
  INFO    struct: recordingFolder, filenames, recordingFormat, labels
          (amplifier labels from labelField, in the column order of Y), origFs,
          invertedLines (the lines whose events are low runs), badChannels
          (the interpolation, see below), LFP/MUA/SPIKE sub-structs (Fs,
          nSamples, reference: the reference subtracted from that
          signal, "none" | "car" | "cmr", or with the local reference
          first "local" (alone) or "local+car" / "local+cmr"; LFP also
          bpLoHi, NotchHz,
          NotchBW and a text description of the filter applied; MUA also
          IntegrationHz and bpLoHi) for the requested types, AUX (Fs, nSamples, labels,
          units) when present, and importOptions (the options used, with
          LFP_Fs / MUA_Fs / SPIKE_Fs the rates produced, SPIKE_Fs = origFs
          when Inf, badChannels the columns actually interpolated, and
          labelField / lineNames / invertedLines as resolved).
          INFO.badChannels: columns (the interpolated columns, before
          channelRemap), channels (their recording channels), method per
          column ("geometry" | "columns") and weights [nKept x nBad] (each
          geometry column's weights over the kept columns, summing to 1;
          zero for a "columns" fill).
          INFO.reference: the common reference: mode ("none" | "car" |
          "cmr"), channels (the recording channels it was taken over,
          referenceChannels) and signals (the derived signals it was
          subtracted from). mode is "none", with no channels or signals,
          when it was subtracted from none of them. While the local
          reference was subtracted (ArtifactConfig.LocalReference), it also
          holds local: the LocalReferenceMap (reference, channels per
          group), and mode is the common reference that followed it.
          INFO.artifacts: the artifactIntervals option, what was erased
          before any signal was derived: intervals ([k x 2] [tStart tEnd)
          seconds on the recording's continuous clock, merged; zeros(0,2)
          for none), fill ("line") and nSamples (recording samples
          replaced). They hold for every signal and rate: row r of a
          signal at Fs lies at (r-1)/Fs (EphysDataset.intervalRows).
          INFO.lineNoise: Enabled (the lineNoise option) and, when on,
          removeLineNoise's settings as run (LineHz, Harmonics, WindowSec,
          MaxDeviationHz, Tracking, Gate, MinSNR) with the median
          frequency and SNR it found.
          INFO.ica (only when a signal took the ICA projection; absent
          otherwise, so the files of a run without it are as they were):
          EphysDataset.icaRecord (method, key, remove, source, channels,
          UR and AR, which rebuild the projection: a fitted channel's
          cleaned value is x - (x(channels) * UR') * AR(row, :)', options,
          varianceRemoved) plus signals, the signals that took it. Then
          INFO.<type>.ica (true | false) says, per amplifier signal,
          whether it did.

  Options
  -------
    dataTypeOut        string array  "LFP"   any of "LFP", "MUA", "SPIKE",
                       "AUX"
    keepAmpChannels    integer vector []     1-based amplifier channels to
                       read, in this order, before all processing
    channelRemap       integer vector []     final column order (1-based into
                       the kept channels), applied after processing;
                       INFO.labels is reordered to match
    badChannels        integer vector or negative scalar []  COLUMNS of the
                       kept data (after keepAmpChannels, before
                       channelRemap: column c is recording channel
                       keepAmpChannels(c)) replaced in every signal by
                       interpolation from the probe geometry
                       (channelLayout of probeFile, else of the dataset's
                       ProbeFile): the inverse-distance
                       weighted mean of the 4 nearest good sites on the same
                       shank (and any as near as the 4th). Without a probe
                       layout, and for a channel off the probe or with no
                       good site on its shank, a
                       EphysDataset:deriveSignals:BadChannelGeometry warning
                       is issued and the channel is interpolated across the
                       neighboring columns instead, FILLMISSING(...,
                       'makima',2). A negative scalar flags channels whose
                       LFP rms is a robust z (|rms - median| / (1.4826 *
                       MAD) across the channels) above abs(value), computed
                       on the LFP after any LFP filtering; requires "LFP".
                       The channels flagged (or listed) are left out of
                       the common reference and of the donors of every
                       other bad channel's interpolation; so are the
                       dataset's excludedChannels that the columns keep.
                       With a reference the automatic detection runs
                       first, on the LFP as recorded (before ICA and the
                       reference, with the artifact periods erased), so
                       the reference is taken without them; without one,
                       on the LFP as derived (after ICA when the LFP
                       takes it).
    LFP_Fs             Hz  1000
    LFP_bpLoHi         [low high] Hz  [0 Inf]  LFP band limits. low = 0 means
                       no high-pass, high = Inf means no low-pass, so [0 Inf]
                       (default) applies no filter, [1 Inf] is a high-pass,
                       [0 300] a low-pass and [1 300] a bandpass. The filter
                       is BUTTER(4, ...) ('high' | 'low' | 'bandpass'),
                       applied with FILTFILT (zero phase) at LFP_Fs after
                       resampling, so every finite edge must be < LFP_Fs/2.
                       As with any FILTFILT IIR filter, the start and end
                       of the recording carry edge transients: for a 1 Hz
                       high-pass, up to ~2 s at each end, longer for lower
                       cut-offs. The interior is unaffected.
    LFP_NotchHz        Hz vector  []  notch (band-stop) center frequencies,
                       e.g. 60 or [60 120 180]; [] = no notch. Each notch is
                       BUTTER(2, [f-BW/2 f+BW/2], 'stop') applied with
                       FILTFILT at LFP_Fs; needs f-BW/2 > 0 and
                       f+BW/2 < LFP_Fs/2.
    LFP_NotchBW        Hz  2  width of each notch: its edges f +/- BW/2 are
                       the -3 dB points of the designed filter (FILTFILT
                       applies it twice, so they are -6 dB in the output).
    MUA_Fs             Hz  2000
    MUA_IntegrationHz  Hz  1000  cutoff of the low-pass that integrates the
                       rectified MUA (<= MUA_Fs/2, < original rate/2)
    MUA_bpLoHi         [low high] Hz  [300 5000]  (high < original rate/2)
    SPIKE_Fs           Hz  Inf (= original rate)
    SPIKE_bpLoHi       [low high] Hz  [300 5000]  (high < SPIKE_Fs/2)
    labelField         "custom" | "native": channel, aux and digital-line
                       names (default "": TrialConfig.LabelField)
    lineNames          string list  "native=name" digital-line names
                       (e.g. "TTL4=InTrial"), overriding labelField
                       (default []: TrialConfig.LineNames)
    invertedLines      string list  digital lines with inverted TTL
                       polarity (on while low): their EVENTS rows are the
                       low runs, onset = falling edge, offset = last low
                       sample (digitalLinePolarity); INFO.invertedLines
                       lists the lines actually inverted (default []:
                       TrialConfig.InvertedLines)
    probeFile          probe .json whose geometry places the bad channels
                       (default "": the dataset's ProbeFile); EphysPipeline
                       passes the probe it sorts with (probeFor), the config's
                       default for a dataset without a probe of its own
    referenceSignals   string array  ["MUA" "SPIKE"]  the signals the
                       dataset's reference (the local reference while
                       ArtifactConfig.LocalReference is on, then
                       ArtifactConfig.Reference; nothing for neither) is subtracted from, sample by
                       sample: any of "LFP", "MUA", "SPIKE" ([] = none, the
                       recording as stored, readChunkUV's Reference=false).
                       The reference is taken over every channel of the
                       recording, so with one all channels are read and
                       keepAmpChannels picks from them. Reported in
                       INFO.reference and INFO.<type>.reference
    icaSignals         string array  ["LFP" "MUA" "SPIKE"]  the signals
                       that take the ICA projection (ArtifactConfig.ICA,
                       the components ICARemove names; prepareICA fits
                       the model once and keeps it), before the local
                       and the common reference: any of "LFP", "MUA",
                       "SPIKE" ([] = none). Nothing is done, and nothing
                       recorded, while ICA is off, ICARemove is empty or
                       no signal derived is listed; a dataset ICA cannot
                       be applied to (icaProblems: components not
                       reviewed, a model they were not chosen on, a
                       choice made by hand that a refit voided) is an
                       error (EphysDataset:ICA:Problems), before the
                       read and before any fit. The projection
                       spans every fitted channel, so with it all
                       channels are read and keepAmpChannels picks
                       from them; a channel the
                       model was not fitted on passes through unchanged.
                       A signal that takes the reference but not ICA,
                       next to one that takes ICA, costs a second read
                       of the recording (see Order). Reported in
                       INFO.ica and INFO.<type>.ica
    artifactIntervals  [k x 2] seconds  zeros(0,2)  artifact periods
                       (EphysDataset.artifactIntervals: recording-relative,
                       half-open) erased in the amplifier data before any
                       signal is derived, so no filter or resampler spreads
                       an artifact past its period: the samples
                       EphysDataset.artifactSamples names (those the .bin
                       and spike rejection take) become, per channel, a
                       straight line from the mean of the 1 ms before the
                       period to the mean of the 1 ms after it. LFP, MUA
                       and SPIKE all derive from the filled data; AUX is
                       not touched. Reported in INFO.artifacts. The levels
                       at the two ends are the 1 ms means beyond a guard
                       that keeps them off the artifact's skirt: 1 ms
                       less the padding the detection added
                       (ArtifactConfig.PadMs), none when that is 1 ms or
                       more.
    lineNoise          struct  struct()  mains interference removed, before
                       ICA and the reference and so from every signal and
                       from the reference itself: removeLineNoise on the
                       amplifier data as read (on both reads when the
                       recording is read twice), the artifact periods
                       left out of its fits. The ICA model was fitted on
                       the recording with its line noise.
                       Fields (all optional): Enabled (false by default),
                       Hz (the nominal line frequency, 60), Harmonics
                       (1:3), and removeLineNoise's WindowSec,
                       MaxDeviationHz, Tracking, SmoothWindows, PerChannel,
                       Gate, MinSNR. Reported in INFO.lineNoise.
    memoryLimit        bytes  NaN  the memory the read may need. The need is
                       estimated before the recording is read (samples x
                       channels x 4 bytes, times the copies the code
                       holds at its peak) and EphysDataset:deriveSignals:
                       Memory is raised when it exceeds this. NaN = 80% of
                       MATLAB's largest possible array (the MEMORY
                       function, Windows only; no check elsewhere).
    ProgressFcn        function handle, called as ProgressFcn(nDone, nTotal,
                       message) before each step (one per file read, then one
                       per processing stage) and once more as
                       ProgressFcn(nTotal, nTotal, "Done"). It may throw to
                       abort. Not stored in INFO.importOptions.

  Resampling: RESAMPLE needs an integer ratio P/Q. It is taken from RAT,
  exact for any rate with a short decimal expansion (24414.0625 Hz to
  1000 Hz is 128/3125), with P and Q up to 2^18; a ratio that needs larger
  factors is approximated (at worst 1e-4 relative), and the rate actually
  produced, origFs*P/Q, is the one reported in INFO.<type>.Fs and
  INFO.importOptions.

  Memory: the amplifier data are read as single (see readData Precision)
  and each signal is derived one channel at a time (8 at a time from 16
  channels up, where FILTER runs on several threads and the working
  copies stay within about the size of the recording) into a preallocated
  single matrix; the spike band at the original rate overwrites the
  amplifier data in place. Peak memory is about the single-precision
  recording plus the derived signals plus the double-precision working
  copies of one block of channels (at most about the recording again).
  The whole recording is held, so a long one can exceed memory (64
  channels at 30 kHz for an hour is 28 GB as single): the need is
  estimated before the read and EphysDataset:deriveSignals:Memory says
  what it is, with the remedy, instead of failing after the read (see
  memoryLimit). The streamed steps (the sorting .bin, spike detection)
  read a recording in chunks and have no such limit.
  The common reference is computed once, a block of rows at a time, as one
  [nSamples x 1] trace, and subtracted in place from the kept columns once
  the signals taken as recorded are derived; with a reference and
  keepAmpChannels every channel is read, so the kept columns are copied
  out of the whole recording once. A SPIKE band taken as recorded next to
  a referenced signal cannot overwrite the amplifier data, so it costs one
  more copy of the recording.
  ICA adds the removed components' time courses ([nSamples x r] double,
  r components) from the read until the kept columns are cleaned, in
  place; a second read (see Order) holds the signals derived from the
  first while it reads.

  Order: for each signal, the read (as stored) -> line-noise removal
  (lineNoise) -> ICA (icaSignals) -> the local reference -> the common
  reference (referenceSignals) -> the artifact periods erased -> the
  signal's own filters and resampling. A signal is so in one of four
  states: as recorded, ICA only, ICA and the reference, or the reference
  only. The first three are reached in place on one read, in that order.
  The fourth cannot follow ICA in place (adding the removed share back
  would not be exact in single precision), so next to a signal that
  takes ICA the recording is read a second time for it (the same read,
  the line noise removed again) and it is derived from that read as
  without ICA; the progress names that read. Without such a pair the
  recording is read once, as without ICA.

  Requires the Signal Processing Toolbox (BUTTER, FILTFILT, RESAMPLE);
  automatic bad-channel detection also needs MAD (Statistics and Machine
  Learning Toolbox).

  See also INTAN2MATLAB, EphysDataset.toMat, EphysDataset.readData,
  EphysDataset.channelLayout, EphysDataset.filterContinuous,
  EphysDataset.prepareICA, icaProjection.
```

</details>

##### EphysDataset.detectArtifacts

```matlab
[mask, intervals, stats] = detectArtifacts(obj, X, opts)
```

Flag large transient artifacts across channels.

Source: [pipeline/@EphysDataset/detectArtifacts.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/detectArtifacts.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `X` | `double` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Method` | `(1,1) string` | `"rms"` | `mustBeMember(opts.Method,           ["rms","mad","microvolts","commonmode"])` |
| `Threshold` | `(1,1) double` | `NaN` |  |
| `RmsWindowMs` | `(1,1) double` | `NaN` |  |
| `MinChannels` | `(1,1) double` | `2` | `mustBeInteger, mustBePositive` |
| `MergeGapMs` | `(1,1) double` | `0` | `mustBeNonnegative` |
| `PadMs` | `(1,1) double` | `0` | `mustBeNonnegative` |
| `Fs` | `(1,1) double` | `NaN` |  |
| `Channels` | `(1,:) double` | `NaN` |  |
| `Baseline` |  | `[]` |  |
| `Rows` | `(1,:) double` | `[]` |  |

<details><summary>Help text</summary>

```text
  [MASK, INTERVALS, STATS] = ds.detectArtifacts(X) screens the
  [nSamples x nChan] signal X for artifacts and returns:
    MASK       [nSamples x 1] logical, true where an artifact is present
    INTERVALS  [k x 2] artifact intervals in seconds [tStart tEnd), one per
               contiguous run of MASK: half-open on the 0-based sample
               clock, so row r (sample r-1, at (r-1)/Fs) is inside when
               tStart <= (r-1)/Fs < tEnd. A run of rows a..b is [a-1, b]/Fs;
               a one-sample run is one sample long. manualArtifactMask maps
               it back to exactly those samples.
    STATS      struct with the threshold(s) used and per-channel exceedance

  Options
  -------
    Method      "rms" | "mad" | "microvolts" | "commonmode"   (default "rms")
      "rms"        per-channel running RMS amplitude; a sample is flagged on a
                   channel when its running RMS rises Threshold robust standard
                   deviations above that channel's baseline. Polarity-blind
                   (the signal is squared), so it catches large excursions of
                   either sign. This is the automatic amplitude-deviation
                   detector; see RmsWindow.
      "mad"        per-channel robust z = |x - median| / (1.4826*MAD); a
                   sample is flagged on a channel when z > Threshold.
      "microvolts" absolute amplitude threshold in microvolts (|x| > Threshold).
      "commonmode" flag the across-channel mean when |mean| > Threshold (uV).
                   Give it the signal as recorded: a common reference
                   (CAR / CMR) subtracts that very mean, so on referenced
                   data it stays near 0 (artifactIntervals, analyzeArtifacts
                   and toBin read it unreferenced for this method).
    Threshold   scalar; default 9 (rms, in robust SD), 8 (mad),
                1500 (microvolts/commonmode)
    RmsWindowMs running-RMS window length in milliseconds (Method "rms" only);
                default ~1 ms. Converted to samples with Fs.
    MinChannels minimum channels that must exceed simultaneously (default 2;
                ignored for "commonmode")
    Channels    columns of X that take part (default NaN: all of them).
                The others never flag a sample, count toward MinChannels
                or enter the common mode, and report 0 in
                channelExceedCounts; the streaming callers leave
                ExcludeChannels out this way, so dead or broken sites
                cannot erase a period on every channel. [] = none: nothing
                is flagged.
    MergeGapMs  milliseconds; gaps of <= MergeGapMs of clean signal between two
                flagged runs are filled so they blank as one continuous
                artifact block ("stitching"). Applied before PadMs. Default 0.
    PadMs       expand each flagged region by +/- this many milliseconds
                (default 0)
    Fs          sample rate (Hz); defaults to ds.Fs. All millisecond options
                are converted to samples with this rate.
    Baseline    struct with fields center and sigma, each a scalar or one
                value per column of X (median and 1.4826 x MAD of the running
                RMS for "rms", of the signal for "mad"; NaN = taken from X
                for that column). Default [] takes them over X itself. The
                streaming callers pass the recording's own (artifactBaseline)
                so a chunk of mostly stimulation does not set its own, and
                the result does not depend on how the recording was cut.
    Rows        [first last] rows of X that are scored and returned
                (default: all). The rows outside are context only: they feed
                the running RMS and the baselines, never flag a sample, and
                are not in MASK, INTERVALS (counted from row FIRST) or the
                counts. The streaming callers read context beside a chunk
                so a filter or the running RMS has no edge at the chunk's
                ends.

  MergeGapMs and PadMs apply to this block alone. A caller that cuts a
  recording into chunks detects each with both 0 and joins and pads the
  whole list once (artifactIntervals, analyzeArtifacts), so what is stitched
  and padded does not depend on where the chunks end.

  STATS fields: method, threshold, rmsWindowMs, minChannels, mergeGapMs,
  padMs, fraction (of samples flagged), numIntervals, and
  channelExceedCounts [1 x nChan] - the number of samples each channel
  exceeded its threshold (before the MinChannels combination; 0 for the
  channels Channels leaves out), used to summarize artifacts per channel.

  See also EphysDataset.blankArtifacts, EphysDataset.toBin, EphysDataset.analyzeArtifacts.
```

</details>

##### EphysDataset.detectFormat

```matlab
fmt = detectFormat(folder, opts)
```

RecordingFormat of the reader that claims FOLDER.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `folder` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `ReaderOptions` | `struct` | `struct()` |  |

<details><summary>Help text</summary>

```text
  "traditional" | "one-file-per-signal" | "one-file-per-channel"
  (IntanReader), "binary" (BinaryReader), "openephys-binary" |
  "openephys-legacy" | "openephys-nwb" (OpenEphysReader), "tdt"
  (TDTReader), or "unknown" when no registered reader recognizes
  the folder.
  ReaderOptions= passes the reader options.
```

</details>

##### EphysDataset.detectionSettings

```matlab
o = detectionSettings(acfg)
```

The fields of an ArtifactConfig that decide

<details><summary>Help text</summary>

```text
  which periods the automatic detection finds: all but the fill
  (Fill, NoiseBandHz, NoiseSeed), which says how they are erased.
  LocalReference only while it is on, so the settings (and the
  hashes of them) of a configuration without it stay as they were;
  the map itself is in the reference record (referenceInfo).
  Never ICA: the projection a detection read through is in the
  reference record (referenceInfo's ica, its model key and the
  components removed), and the settings of a configuration
  without ICA stay as they were.
```

</details>

##### EphysDataset.detectSpikes

```matlab
[ts, wf, info] = detectSpikes(obj, X, opts)
```

Spike detection by simple voltage thresholding.

Source: [pipeline/@EphysDataset/detectSpikes.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/detectSpikes.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `X` | `double` | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Filter` | `(1,1) logical` | `true` |  |
| `Band` | `(1,2) double` | `[500 5000]` | `mustBePositive` |
| `FilterOrder` | `(1,1) double` | `4` | `mustBeInteger, mustBePositive` |
| `Polarity` | `(1,1) string` | `"negative"` | `mustBeMember(opts.Polarity,           ["negative","positive","both"])` |
| `ThresholdMethod` | `(1,1) string` | `"mad"` | `mustBeMember(opts.ThresholdMethod,           ["mad","std","rms","percentile","absolute"])` |
| `Threshold` | `(1,1) double` | `NaN` |  |
| `Align` | `(1,1) string` | `"auto"` | `mustBeMember(opts.Align,           ["auto","trough","peak","extremum","none"])` |
| `AlignWindowMs` | `(1,1) double` | `1` | `mustBeNonnegative` |
| `MinPeriodMs` | `(1,1) double` | `1` | `mustBeNonnegative` |
| `MaxAmplitudeUV` | `(1,1) double` | `Inf` | `mustBePositive` |
| `Coincidence` | `(1,1) string` | `"none"` | `mustBeMember(opts.Coincidence, ["none","remove","tag"])` |
| `CoincidenceRadiusUm` | `(1,1) double` | `50` | `mustBePositive, mustBeFinite` |
| `CoincidenceJitterMs` | `(1,1) double` | `0.5` | `mustBeNonnegative, mustBeFinite` |
| `SitePositions` | `(:,2) double` | `zeros(0, 2)` |  |
| `Waveforms` |  | `[]` | [] -&gt; extract when a second output is requested |
| `WindowMs` | `(1,2) double` | `[-0.5 1.5]` |  |
| `WaveformSource` | `(1,1) string` | `"filtered"` | `mustBeMember(opts.WaveformSource,           ["filtered","raw"])` |
| `EdgeHandling` | `(1,1) string` | `"nan"` | `mustBeMember(opts.EdgeHandling,           ["nan","drop"])` |
| `Fs` | `(1,1) double` | `NaN` |  |
| `TimeOffset` | `(1,1) double` | `0` |  |
| `GroupChannels` | `(1,1) double` | `NaN` |  |
| `ThresholdScope` | `(1,1) string` | `"chunk"` | `mustBeMember(opts.ThresholdScope, ["chunk" "recording"])` |
| `Files` | `(1,:) string` | `string.empty(1,0)` |  |
| `ChannelOrder` | `(1,:) double` | `[]` | `mustBeInteger, mustBePositive` |
| `MaxChunkSamples` | `(1,1) double` | `NaN` |  |
| `EdgePadMs` | `(1,1) double` | `NaN` |  |
| `ProgressFcn` |  | `[]` |  |
| `UseParallel` | `(1,1) logical` | `false` |  |
| `MaxWorkers` | `(1,1) double` | `NaN` |  |
| `ArtifactIntervals` | `(:,2) double` | `zeros(0, 2)` | `mustBeFinite` |
| `RejectIntervals` | `(:,2) double` | `zeros(0, 2)` | `mustBeFinite` |

<details><summary>Help text</summary>

```text
  TS = ds.detectSpikes() detects spikes over the WHOLE recording, streaming it
  one chunk at a time, and returns TS as a {1 x nChan} cell array of spike
  times in seconds relative to the start of the recording. Nothing is written
  to disk and the *.rhd / *.dat files are never modified. See
  "Whole-recording mode" below for the options and caveats specific to it.

  TS = ds.detectSpikes(X) detects spikes in the [nSamples x nChan] microvolt
  block X instead, each channel independently, and returns TS as a {1 x nChan}
  cell array of spike times in seconds (always a cell array, also for one
  channel). Both forms run the same detector with the same options.

  With the defaults the data is band-pass filtered 500-5000 Hz, the threshold
  is 4 robust SDs (MAD/0.6745) *below* zero on each channel, each crossing is
  aligned to its trough, and events less than 1 ms apart are discarded.

  [TS, WF] = ds.detectSpikes(...) also returns waveforms: WF{c} is
  [nSpikes x nWin] microvolts spanning WindowMs ([-0.5 1.5] ms by default)
  around each spike, one row per spike, in the same order as TS{c}. Waveforms
  are extracted only when a second output is requested or Waveforms=true;
  timestamps only is the default.

  [TS, WF, INFO] = ds.detectSpikes(...) also returns the parameters actually
  used together with the per-channel thresholds, noise estimates, sample
  indices, amplitudes and counts (see INFO below).

  Options
  -------
  Filtering (applied to a copy; X is never modified)
    Filter        filter before detecting (default true). With false the
                  raw trace is detected on, and the crossings are tested
                  relative to each channel's median (its baseline,
                  INFO.center), which the filter would have removed; the
                  amplitudes and waveforms stay the trace's values
    Band          band-pass edges [lo hi] Hz (default [500 5000])
    FilterOrder   Butterworth order passed to filterContinuous (default 4)

  Threshold (computed per channel on the filtered trace)
    Polarity      "negative" (default) | "positive" | "both"
                  cross when x < -thr, x > thr, or |x| > thr respectively
    ThresholdMethod
      "mad"        (default) thr = Threshold * median(|x-median(x)|)/0.6745
                   robust SD; the usual choice because spikes inflate STD
      "std"        thr = Threshold * std(x)
      "rms"        thr = Threshold * sqrt(mean(x.^2))
      "percentile" thr = the Threshold-th percentile of |x|
      "absolute"   thr = Threshold, in microvolts (Threshold is required)
    Threshold     the number that goes with ThresholdMethod: a multiplier for
                  mad/std/rms (default 4), a percentile in (0 100] for
                  "percentile" (default 99.9), or microvolts for "absolute"
                  (no default). Always a positive magnitude - Polarity, not
                  the sign of Threshold, sets the direction.

  Events
    Align         "auto" (default): the extremum Polarity looks for, the
                  trough for "negative", the peak for "positive", the
                  extremum for "both" | "trough" (local minimum) | "peak"
                  (local maximum) | "extremum" (largest |x|) | "none" (the
                  first threshold-crossing sample). The aligned sample is
                  both the timestamp and the waveform center; INFO.align
                  names the one used.
    AlignWindowMs search window for the extremum, starting at the crossing
                  (default 1 ms). The search always covers at least the whole
                  run of above-threshold samples.
    MinPeriodMs   minimum detection period: after alignment, an event is kept
                  only if it is at least this far from the previous kept event
                  (default 1 ms, floor of 1 sample, so duplicates from two
                  crossings aligning to one extremum are always removed)
    MaxAmplitudeUV
                  reject events whose aligned amplitude exceeds this in
                  absolute value (default Inf = keep everything)

  Coincident events (one spike seen on several neighboring sites)
    Coincidence   "none" (default): every channel on its own | "remove":
                  keep each spike once, on the site where it is largest |
                  "tag": keep every copy and number them (info.eventId,
                  info.primary). Two events are copies of one spike when
                  their sites lie within CoincidenceRadiusUm of each other
                  and their aligned samples (the troughs, with Align
                  "trough") within CoincidenceJitterMs. Going from the
                  largest |amplitude| down (the deepest trough first), an
                  event no larger one has claimed is the spike's primary
                  and claims its copies, so every copy lies within the
                  radius and the jitter of its primary.
    CoincidenceRadiusUm
                  neighbor distance between sites, in um (default 50)
    CoincidenceJitterMs
                  the most two copies' aligned samples may differ by
                  (default 0.5 ms); events further apart are separate
                  spikes
    SitePositions [nChan x 2] x and y in um of each channel's site, one
                  row per column of X (per channel of ChannelOrder in
                  whole-recording mode), as EphysDataset.channelLayout
                  gives them; NaN = off the probe (never a neighbor).
                  Required unless Coincidence is "none".
  Coincident events are found after the minimum detection period and the
  amplitude ceiling, over the whole recording at once in whole-recording
  mode (chunk joins play no part).

  Waveforms
    Waveforms     [] (default): extract when a second output is requested;
                  true: extract even with one output; false: never extract
    WindowMs      [before after] in milliseconds relative to the aligned
                  sample (default [-0.5 1.5]; before <= after)
    WaveformSource
                  "filtered" (default) or "raw" - which trace the snippets are
                  cut from. Alignment and thresholds always use the filtered
                  trace.
    EdgeHandling  a window running past the start/end of the data is padded
                  with NaN ("nan", default, so TS is unaffected) or the event
                  is dropped from both WF and TS ("drop")

  Other
    Fs            sample rate (Hz); defaults to ds.Fs. Block form only - in
                  whole-recording mode the rate comes from the file headers.
    TimeOffset    seconds added to every timestamp (default 0), so a block
                  read at a sample offset can report recording-relative times
    GroupChannels channels filtered and detected at a time (default NaN =
                  automatic: about 64 MB of the block per group, at least 8
                  channels; a group is never a lone column). The result does
                  not depend on it; only the memory held at once does (a few
                  group-sized copies on top of the block, not several copies
                  of the whole block)

  Whole-recording mode
  --------------------
  ds.detectSpikes() (X omitted or passed as []) detects over the whole
  recording without ever holding it all in memory. The recording is streamed
  in the same units toBin and analyzeArtifacts use - one *.rhd file per chunk
  for the traditional format, bounded sample windows for the split formats -
  and every chunk is detected with the options above, so every layout works.

  Chunk boundaries are not detection boundaries: each chunk is detected
  together with EdgePadMs of real data carried over from the previous chunk,
  and the last EdgePadMs of each chunk is held back and reported with the next
  one. Every returned event therefore has at least that much genuine signal on
  both sides for filter settling, extremum search and its waveform window (the
  first and last samples of the recording excepted - there is nothing beyond
  them), the regions tile the recording exactly so nothing is detected twice,
  and MinPeriodMs is re-applied across the joins.

  Thresholds are estimated PER CHUNK by default (ThresholdScope "chunk";
  info.thresholdScope): the noise estimate of a chunk uses only that
  chunk's samples, as it does for a block, so the threshold varies from
  chunk to chunk with the noise, and with how the recording happens to be
  split into files. info.threshold / info.noise / info.degenerate are then
  [nChunks x nChan].

  With ThresholdScope "recording", each channel gets one threshold from
  its noise over the WHOLE recording: a first pass streams the recording
  as detection does (the same chunks, context, artifact erasing and
  band-pass) and counts every sample once, then detection runs with those
  thresholds. The thresholds then follow neither the file layout nor each
  chunk's noise (only the band-pass's settling at chunk joins, ~0.01 uV,
  reaches them), and a session's thresholds compare with another's. "std"
  and "rms" are exact; "mad" (median and median absolute deviation) and
  "percentile" come from a histogram of 0.05 uV bins over +/-2000 uV
  (info.noiseEstimate says so): a percentile lies within one bin of the
  sample it estimates (the ceil(p*n)-th smallest |x|), and the noise
  level from the median and MAD within ~0.1% of the exact value on a
  band-passed trace, within ~0.2 uV on an unfiltered one (whose samples
  sit on the recording's steps, 0.195 uV for Intan, so its exact median
  and MAD are quantized too). A channel whose statistic lies beyond the
  range, or within one bin of 0, is left degenerate. The first pass reads the
  recording once more, chunk after chunk (UseParallel applies to the
  detection pass only). info.threshold / info.noise / info.degenerate are
  then [1 x nChan]. "absolute" thresholds are the same either way.

  Extra options, accepted only in this mode
    ThresholdScope   (1,1) string  "chunk" (default: each chunk's own noise)
                     | "recording" (each channel's noise over the whole
                     recording; see above)
    Files            (1,:) string  subset/order of *.rhd files to detect on
                     (traditional format only; the split formats hold one
                     recording). Timestamps stay relative to the first sample
                     actually read.
    ChannelOrder     (1,:) double  1-based reorder/subset of amplifier
                     channels, applied to every chunk (as in toBin)
    MaxChunkSamples  (1,1) double  cap on samples per chunk for the split
                     formats (see streamPlan)
    EdgePadMs        (1,1) double  context carried across chunk boundaries
                     (default 10 ms; always at least the waveform window, the
                     alignment window, the minimum detection period and,
                     when filtering, 4 periods of the band's low edge, over
                     which the band-pass settles: 40 ms for Band(1) = 100 Hz)
    ProgressFcn      function handle  ProgressFcn(i, nChunks, chunkName),
                     called before each chunk (serial) or on the client as
                     each chunk finishes (UseParallel; i is then the number
                     of chunks done and chunkName the one just finished)
    UseParallel      (1,1) logical  detect the chunks on a process pool
                     (default false): the open pool when there is one,
                     otherwise a pool sized to the worker cap. The result is
                     identical to the serial one. Needs the Parallel
                     Computing Toolbox and the sample count of every chunk
                     up front (always known for the split formats; from the
                     *.rhd headers otherwise); when either is missing, or a
                     thread pool is open, a warning is issued and the chunks
                     run serially. Each worker reads its own chunk plus the
                     context before it: for the split formats that is a
                     small window, but for traditional *.rhd files it means
                     also reading the preceding file, so expect about twice
                     the I/O and up to two files in memory per worker.
    MaxWorkers       (1,1) double  cap on chunks in flight at once (default
                     NaN = automatic). The cap is always limited by free
                     memory - the chunk and a few channel-group copies of it
                     per worker, about 2 to 2.6 chunks for 64 channels (1.9
                     GB for a 60 s chunk) - so memory rarely holds back a
                     12-worker pool.
    RejectIntervals (:,2) double  periods whose events are dropped after
                     detection (default none), [tStart tEnd) seconds on the
                     clock of the timestamps: the recording is detected on
                     as read, and an event whose aligned sample lies in a
                     period is removed before the coincident copies are
                     found, so an artifact never claims a real spike on a
                     neighboring site as its copy. Counted in
                     INFO.nRejectedArtifact. spikesToMat(ArtifactMode=
                     "reject") passes them
    ArtifactIntervals (:,2) double  artifact periods erased before
                     detection (default none): [tStart tEnd) seconds on the
                     clock of the returned timestamps (the recording's,
                     TimeOffset aside), as EphysDataset.artifactIntervals
                     gives them. The samples they cover
                     (EphysDataset.artifactSamples, those the .bin and
                     spike rejection take) are set to NaN in every chunk
                     read, context included, so they stay out of the noise
                     estimates, never cross threshold, and the band-pass
                     runs a line across them (see Conventions): an
                     artifact cannot ring into its neighbors or raise the
                     threshold. Reported in INFO.artifacts.

  Memory: one chunk plus the padding is held at a time (per worker with
  UseParallel), and the filter and the detector work on a group of its
  channels at a time (GroupChannels), so the peak is the chunk plus a few
  group-sized copies: about 2.2 chunks for 64 channels, where filtering the
  whole chunk at once held 5 to 8. The returned
  timestamps - and the waveforms, when asked for - accumulate for the whole
  recording.

  Conventions
  -----------
  Timestamps are t = (index - 1)/Fs + TimeOffset, i.e. the same convention as
  readData's t vector and Kilosort/phy sample indices - one sample earlier
  than the t = row/Fs convention used by detectArtifacts intervals and
  digital-input events. INFO.index holds the 1-based rows of X, or, in
  whole-recording mode, the 1-based sample index into the recording.

  Noise/threshold estimates use the whole block, so detect on windows long
  enough to characterize the noise (a second or more) and expect chunk-to-chunk
  variation when streaming. Non-finite samples (e.g. NaN from
  blankArtifacts(Fill="nan")) are excluded from the estimates and never cross
  threshold; the band-pass sees them as a straight line between the finite
  samples around them (held flat at the ends), so they do not ring into
  their neighbors, and they are NaN again in the filtered trace.

  INFO fields
  -----------
    fs, nSamples, nChan, durationSec, channelNames (when known)
    filterApplied, band, filterOrder
    polarity, thresholdMethod, thresholdInput
    threshold [1 x nChan]  positive magnitude actually applied, microvolts
    noise     [1 x nChan]  the noise estimate (NaN for percentile/absolute)
    degenerate [1 x nChan] logical; channels with a non-positive/non-finite
               threshold (flat or empty), forced to Inf so nothing is detected
    align, alignWindowMs, alignWindowSamples
    minPeriodMs, minPeriodSamples  (actual values after rounding to samples)
    windowMs, windowSamples, waveformTimeMs [1 x nWin], waveformSource,
    waveformsExtracted, edgeHandling
    count [1 x nChan], rate [1 x nChan] (Hz over durationSec)
    index {1 x nChan} 1-based rows of X, amplitude {1 x nChan} signed
    microvolts of the filtered trace at each aligned sample
    center [1 x nChan] the median each channel's crossings were tested
    relative to (0 with Filter true)
    rejectedIndex {1 x nChan} rows cut by MaxAmplitudeUV,
    droppedEdgeIndex {1 x nChan} rows cut by EdgeHandling="drop"
    nEdgeWindows [1 x nChan] events whose window left the data,
    nRejectedAmplitude [1 x nChan] events cut by MaxAmplitudeUV
    timeOffset, maxAmplitudeUV
    coincidence  mode, radiusUm, jitterMs and jitterSamples (as rounded
                 to samples; NaN for "none"), positions [nChan x 2] um,
                 neighbors {1 x nChan} (the channels within the radius of
                 each) and nCopies [1 x nChan] (events found to be a copy
                 of a larger one on a neighbor: removed with "remove",
                 kept with "tag"). With "remove", index, amplitude,
                 count, rate and nEdgeWindows describe the events kept.
    eventId {1 x nChan}, primary {1 x nChan}  ("tag" only) per event: the
                 number its spike has (1, 2, ... in time order over every
                 channel), shared by the primary and its copies, and true
                 for the primary

  Whole-recording mode drops rejectedIndex/droppedEdgeIndex (they are
  chunk-local) and adds:
    source "recording", thresholdScope "chunk" | "recording"
    threshold / noise / degenerate as [nChunks x nChan] ("chunk") or
            [1 x nChan] ("recording")
    noiseEstimate  how the recording-wide noise was measured ([] for
            "chunk", and for "absolute", which measures nothing): method,
            estimator ("exact" for std / rms, "histogram" for mad /
            percentile), binUV and rangeUV (the histogram; NaN when
            exact), nSamples [1 x nChan] samples counted, nOutOfRange
            [1 x nChan] of them beyond +/-rangeUV (counted, not placed),
            beyondRange [1 x nChan] (the statistic lies beyond
            +/-rangeUV: warning EphysDataset:detectSpikes:NoiseBeyondRange)
            and belowResolution [1 x nChan] (a MAD or percentile below
            one bin, a flat channel: noise NaN). Both leave the channel
            degenerate.
    edgePadMs, edgePadSamples  context actually carried across boundaries
    chunks  struct array (name, sampleOffset, nSamples, startSec) of the
            chunks read; startSec is the time of the chunk's first sample on
            the clock of the timestamps
    chunkThreshold  what each chunk was detected against and found, for a
            QC plot over time (stairs(c.startSec, c.threshold) shows the
            steps at file boundaries): startSec and durationSec
            [nChunks x 1], threshold, noise, degenerate, count and rate
            [nChunks x nChan] - the threshold and noise applied in the
            chunk (the recording-wide ones, repeated, with ThresholdScope
            "recording"), whether the channel was degenerate there, and the
            events kept in its samples (after the minimum period, the
            amplitude ceiling, RejectIntervals and Coincidence) with their
            rate in Hz
    files   the chunk names, in the order read
    artifacts  the ArtifactIntervals erased: intervals (merged; zeros(0,2)
            for none) and nSamples (recording samples set to NaN)
    nRejectedArtifact [1 x nChan] events dropped for lying in a
            RejectIntervals period (zeros without any)
    options  every option as run (but ProgressFcn, ArtifactIntervals and
            RejectIntervals),
            with Fs and EdgePadMs as resolved; Threshold NaN is the
            method's default, thresholdInput the value it stood for

  Examples
  --------
    ts = ds.detectSpikes();                                  % whole recording
    [ts, wf, info] = ds.detectSpikes(ThresholdMethod="absolute", ...
        Threshold=60, ChannelOrder=1:16);
    ts = ds.detectSpikes(UseParallel=true);                  % chunks on a pool
    L  = ds.channelLayout();                                 % each spike once,
    ts = ds.detectSpikes(Coincidence="remove", ...           % on its largest site
        SitePositions=[L.x; L.y].', CoincidenceJitterMs=0.5);

    d  = ds.readData();                                      % one block
    ts = ds.detectSpikes(d.amplifier);                       % times only
    [ts, wf, info] = ds.detectSpikes(d.amplifier, ...        % + waveforms
        Band=[300 6000], Threshold=4.5, MinPeriodMs=1.5);
    plot(info.waveformTimeMs, wf{1}(1:50,:).');

  Any microvolt matrix works, with or without a real recording folder:
    ts = EphysDataset().detectSpikes(X, Fs=30000);

  Requires the Signal Processing Toolbox when Filter is true (BUTTER,
  FILTFILT, through filterContinuous).

  See also EphysDataset.filterContinuous, EphysDataset.detectArtifacts,
  EphysDataset.streamPlan, EphysDataset.readData, EphysDataset.channelLayout.
```

</details>

##### EphysDataset.digitalEvents

```matlab
E = digitalEvents(obj, opts)
```

The recording's digital-input events, cached next to its outputs.

Source: [pipeline/@EphysDataset/digitalEvents.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/digitalEvents.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `LabelField` | `(1,1) string` | `""` |  |
| `LineNames` |  | `[]` |  |
| `Relabel` | `(1,1) logical` | `true` |  |
| `Cache` | `(1,1) logical` | `true` |  |
| `Refresh` | `(1,1) logical` | `false` |  |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  E = ds.digitalEvents() returns struct events (one field per line, [k x 2]
  [t_on t_off] seconds, t = row/Fs, HIGH runs as recorded), Fs, nSamples,
  digInNames (the final line names, see relabelEvents), digInNativeNames,
  digInDefaultNames (the names without LineNames) and source ("cache" |
  "read"). Reading the events can mean reading the whole recording (see
  EphysReader.readDigitalEvents), so the reader's native-keyed result is
  saved as <outputFolder>/<Name>_events.mat and reused while the recording
  files, their sample count and the reader are unchanged - the reader's
  decoding version (EphysReader.eventFingerprint) is part of that, and so
  are a split Intan recording's digital-input files (digitalin.dat, the
  board-*.dat files: names, sizes, modification times), which are not in
  the file list. The lines are named after loading, so renaming a line
  never re-reads the recording.

  Options
    LabelField   "custom" | "native": each line's default name (default
                 TrialConfig.LabelField)
    LineNames    "native=name" entries (default TrialConfig.LineNames)
    Relabel      true (default); false returns the events keyed by the
                 native line names (digInNames are then the custom names)
    Cache        true (default): read and write the cache file
    Refresh      false (default): true ignores an existing cache
    ProgressFcn  forwarded to the reader as ProgressFcn(i, nFiles, name)

  See also EphysReader.readDigitalEvents, EphysDataset.relabelEvents,
  EphysDataset.pairTrials.
```

</details>

##### EphysDataset.discoverFiles

```matlab
discoverFiles(obj)
```

Pick the reader for Folder and inventory its files.

<details><summary>Help text</summary>

```text
  The registered EphysReader classes (IntanReader, BinaryReader,
  OpenEphysReader, ...) are asked in turn; the first that claims
  the folder, built with ReaderOptions, becomes obj.Reader and
  supplies RecordingFormat / Files / NumFiles.
```

</details>

##### EphysDataset.emptyProcessing

```matlab
p = emptyProcessing()
```

Processing before anything is written: a []

<details><summary>Help text</summary>

```text
  per kind - artifacts (the automatic artifact detection),
  bin, sorting, signals, spikes, behavior and the export nwb.
```

</details>

##### EphysDataset.excludedChannels

```matlab
[ch, bad] = excludedChannels(obj)
```

The channels every step leaves out.

Source: [pipeline/@EphysDataset/excludedChannels.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/excludedChannels.m)

<details><summary>Help text</summary>

```text
  CH = ds.excludedChannels() returns, 1-based and sorted, ExcludeChannels
  (set on the Probe tab) and, while ArtifactConfig.ExcludeBadChannels is
  on, BadChannels. They take no part in the common reference, artifact
  detection or sorting (dropped from the sorter's chanMap; they stay in
  the .bin). The bad channels are also left out of spike detection and
  dropped by the Signals step, so the exports hold none of them;
  ExcludeChannels are, there, as Spikes.Channels and
  Signals.ExcludeHandling say. Nothing is worked out here: a run settles
  BadChannels first (prepareBadChannels).

  [CH, BAD] = ds.excludedChannels() also returns the BadChannels in force
  (none while ExcludeBadChannels is off).

  While ArtifactConfig.LocalReference is on, the channels the local
  reference makes all zeros (localReferenceZeroed: a reference channel in
  its own group) are bad channels in force too, in CH and BAD, whatever
  ExcludeBadChannels says: every step leaves them out as it does the bad
  channels.

  See also EphysDataset.prepareBadChannels, EphysDataset.referenceChannels,
  EphysDataset.localReferenceZeroed.
```

</details>

##### EphysDataset.exportNWB

```matlab
out = exportNWB(obj, opts)
```

Write this dataset as a Neurodata Without Borders (NWB 2) file, with pynwb.

Source: [pipeline/@EphysDataset/exportNWB.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/exportNWB.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `File` | `(1,1) string` | `""` |  |
| `Extract` |  | `""` |  |
| `Signals` | `(1,:) string` | `string.empty(1,0)` |  |
| `Units` |  | `[]` |  |
| `Groups` | `(1,:) string` | `["good" "mua"]` |  |
| `UnitQuality` | `(1,1) logical` | `true` |  |
| `Sources` | `struct` | `struct()` |  |
| `Events` | `(1,1) logical` | `true` |  |
| `Trials` | `(1,1) logical` | `true` |  |
| `Behavior` |  | `""` |  |
| `ProbeFile` | `(1,1) string` | `""` |  |
| `Metadata` | `(1,1) struct` | `struct()` |  |
| `PythonExe` | `(1,1) string` | `""` |  |
| `CondaEnv` | `(1,1) string` | `""` |  |
| `Inspect` | `(1,1) logical` | `true` |  |
| `KeepStaging` | `(1,1) logical` | `false` |  |
| `StageOnly` | `(1,1) logical` | `false` |  |
| `Overwrite` | `(1,1) logical` | `false` |  |
| `Provenance` |  | `[]` | ephysProvenance() of the run writing it ([] = made here) |

<details><summary>Help text</summary>

```text
  OUT = ds.exportNWB(Name=Value) writes <outputFolder>/<Name>.nwb:
    electrodes          one row per amplifier channel that the exported
                        signals or the units use, in recording order: the
                        electrode group of its probe shank ("shank<k>";
                        "unmapped" off the probe; "electrodes" without a
                        probe), its site on the probe (rel_x, rel_y, um;
                        only with a probe, NaN off it), channel_name (the
                        native name), recording_channel (1-based) and
                        interpolated (the Signals step replaced it as a
                        bad channel); location Metadata.Location, else
                        "unknown"
    processing/ecephys  LFP in an LFP container; MUA and SPIKE each in a
                        FilteredEphys container. Each is an
                        ElectricalSeries of the extract's samples as they
                        are (float32 microvolts), with conversion 1e-6 to
                        volts, the signal's rate and starting_time 0, so
                        sample i (0-based) is at i / rate s on the
                        continuous clock. filtering lists the importOptions
                        that made the signal, exactly
    acquisition/AUX     the accelerometer inputs, volts, as a TimeSeries
    units               the sorted units: spike_times (s, the continuous
                        clock), id (the cluster id), electrodes (the peak
                        channel's row), class, sort_label (the phy /
                        Kilosort label), label, channel_name,
                        peak_channel, shank, x_um / y_um (template center),
                        amplitude, contam_pct and, with UnitQuality, the
                        quality metrics under SpikeInterface's names
                        (firing_rate, isi_violations_ratio,
                        isi_violations_count, presence_ratio,
                        amplitude_cutoff, snr, drift_ptp, drift_std,
                        drift_mad); resolution 1 / Fs
    trials              the paired Epsych2 trials of the behavior file:
                        start_time / stop_time from TrialOnset /
                        TrialOffset, plus every column with one number,
                        logical or text per trial (parameters, response
                        code, PairingFlag, the pairing's sample columns;
                        the names start_time, stop_time, id, tags and
                        timeseries get "behavior_" in front). Trials
                        without a paired interval are left out
                        (OUT.nTrialsLeftOut); columns of other shapes are
                        listed in OUT.trialColumnsLeftOut
    intervals/<line>    each digital line's pulses (TimeIntervals); a
                        line without one makes no table
    invalid_times       the artifact periods the Signals step erased
    general             session_description, session_start_time (the
                        recording's start in Metadata.TimeZone),
                        session_id = Name, the subject, experimenter, lab
                        and institution (Metadata), notes = JSON with the
                        dataset's tags (an array), its variables (an object
                        with a field per variable: label, value, units,
                        description, created, updated; DatasetVariables)
                        and the provenance (the keywords stay the config's),
                        source_script = the code version

  One clock. The digital inputs count rows (t = row/Fs) while signals and
  spikes put row r at (r-1)/Fs. NWB holds one clock, so every trial and
  pulse time t is moved to the continuous clock: (round(t*Fs) - 1)/Fs,
  the time of the recording sample that produced it (epochTable's
  t0Continuous). The artifact periods already are on that clock.
  Threshold-detected spikes are not exported: NWB has no table for them.

  How. MATLAB writes the data to a staging folder next to the file:
  stage.json (the structure and every text), stage.npz (every number, as
  held: writeNPZ) and one signal_<SIG>.npy per signal. nwb_export.py (next to
  this file) then runs in Python. pynwb builds the file, written as
  "~<name>.partial.nwb" and renamed when complete, and nwbinspector checks
  it: pynwb's schema validation and the NWB best practices. The finished
  file is then reopened with pynwb and its units compared with the
  staged arrays (their number, the number of spike times and a SHA-256 of
  the spike times): OUT.verified is "verified", or "unchecked" with a
  warning (EphysDataset:exportNWB:Unchecked) when the file could not be
  read back here, and a difference is an error (:Mismatch). The staging
  folder needs as much disk as the signals and is deleted afterwards
  (KeepStaging=true keeps it). It needs a Python with pynwb and
  nwbinspector (pipeline/INSTALL.md); no MATLAB toolbox.

  Options
    File          target (default <outputFolder>/<Name>.nwb)
    Extract       "" (default: <outputFolder>/<Name>_extract.mat, else the
                  <Name>_extract_<TYPE>.mat files present), other extract
                  file(s) -- several are merged, e.g. the per-type files
                  of toMat(SeparateFiles=true), of which only those of
                  Signals are read -- or a toMat-shaped struct (Y,
                  events, info)
    Signals       subset of ["LFP" "MUA" "SPIKE" "AUX"] ([] = all present)
    Units         [] (default: the associated sorted units when present)
                  | a units struct | false (none)
    Groups        phy groups to keep when reading units (default
                  ["good" "mua"])
    UnitQuality   true (default): the units carry their quality metrics
                  (EphysDataset.unitQuality); a failure is a warning
                  (EphysDataset:exportNWB:NoUnitQuality) and the units
                  are written without them
    Sources       provenance to record for inputs passed as structs: a
                  struct with any of extractFile, sortingDir
                  (what is read from files here replaces it)
    Events        true (default): the digital lines, with the behavior
                  file's derived events (readDerivedEvents) | false
    Trials       true (default): the paired trials of Behavior
    Behavior      "" (default: <outputFolder>/<Name>_behavior.mat when it
                  exists, else no trials), a behavior .mat file, or a
                  behaviorStruct
    ProbeFile     "" (the dataset's) or the probe .json that places the
                  electrodes (EphysPipeline.probeFor)
    Metadata      struct of NWB metadata, the pipeline config's Export.NWB
                  fields: SessionDescription, ExperimentDescription,
                  Experimenter, Lab, Institution, Keywords, Location,
                  SubjectId, Species, Sex, Age, SubjectDescription,
                  Strain, Genotype, TimeZone (IANA name; "" = this
                  computer's) and SessionStartTime ("yyyy-MM-dd
                  HH:mm:ss"; "" = the recording's start: AcqDate, else
                  the name pattern's). Fields left "" are not written;
                  nothing is made up for them
    PythonExe, CondaEnv   the Python to run ("" = the dataset's
                  PythonExe / CondaEnv)
    Inspect       true (default): run nwbinspector
    KeepStaging   false
    StageOnly     false: true writes the staging folder and stops there
                  (no Python; OUT.stage names the folder, which is kept)
    Overwrite     false: error if File exists
    Provenance    ephysProvenance() of the run writing it ([] = made here)

  OUT: file, bytes, seconds, signals, nElectrodes, nUnits, nTrials,
  nTrialsLeftOut, trialColumnsLeftOut, nEventLines, sessionStartTime,
  inspector (table: importance, check, message, objectType, objectName,
  location; none without Inspect), inspectorFile, verified ("verified" |
  "unchecked") and verifiedMessage (what was compared, or why it could
  not be), versions (Python's
  packages), sources, command, stage (the staging folder when kept). The nwbinspector findings are written to
  <name>_nwbinspector.json next to the file. Those of importance ERROR,
  PYNWB_VALIDATION or CRITICAL warn (EphysDataset:exportNWB:Inspector).
  A missing subject's species, sex or age is CRITICAL or a best-practice
  violation for nwbinspector, so give them in Metadata.

  Errors: EphysDataset:exportNWB:Exists, :NoPython, :ScriptMissing,
  :NoStartTime, :BadTimeZone, :NoBehavior, :Python (the driver failed:
  its message), :Mismatch (the file read back differs from what was
  staged; it is left in place), and resolveExportInputs'.

  ds.Processing.nwb records how the file was made (every option, the
  inputs read, the probe, the Python packages) for the manifest's
  processing block.

  See also EphysDataset.toMat, EphysDataset.readSortedUnits,
  EphysDataset.behaviorToMat, writeNPZ, ephysProvenance.
```

</details>

##### EphysDataset.filterContinuous

```matlab
X = filterContinuous(obj, X, opts)
```

Zero-phase Butterworth filtering of [nSamples x nChan] data.

Source: [pipeline/@EphysDataset/filterContinuous.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/filterContinuous.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `X` |  | *(required)* | `mustBeNumeric` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Type` | `(1,1) string` | `"highpass"` | `mustBeMember(opts.Type, ["highpass","lowpass","bandpass"])` |
| `Cutoff` | `(1,:) double` | `300` | `mustBePositive` |
| `Order` | `(1,1) double` | `4` | `mustBeInteger, mustBePositive` |
| `Fs` | `(1,1) double` | `NaN` |  |

<details><summary>Help text</summary>

```text
  Y = ds.filterContinuous(X) high-pass filters X (default 300 Hz) using a
  zero-phase 4th-order Butterworth design and FILTFILT, applied column-wise
  (time down the rows, channels across the columns). A cut-off below 0.5%
  of Nyquist (or Order > 4) is applied as second-order sections, which stay
  stable far below the sample rate (1 Hz, or a [1 300] band at 20-30 kHz),
  where the transfer-function form loses precision or produces NaN; above
  that the transfer function is exact and ~3x faster, so it is used there.

  Y = ds.filterContinuous(X, opts) with name-value options:
    Type    "highpass" | "lowpass" | "bandpass"   (default "highpass")
    Cutoff  scalar Hz (high/low-pass) or [lo hi] Hz (bandpass)  (default 300)
    Order   filter order (default 4)
    Fs      sample rate (Hz); defaults to ds.Fs

  All cutoffs must be strictly below Nyquist (Fs/2). This method is static-
  friendly: it uses only X, opts and ds.Fs, so it can be applied per file in
  the streaming toBin path or to an in-memory matrix.

  Filtering is done in double; Y is returned in the class of X. Integer
  inputs are rounded and saturated on the way back, so filter unsigned
  integer data as a signed or floating-point type (high-pass output is
  bipolar and would clip at zero).

  Requires the Signal Processing Toolbox (BUTTER, ZP2SOS, SOS2TF, FILTFILT).

  See also BUTTER, ZP2SOS, FILTFILT, EphysDataset.toBin.
```

</details>

##### EphysDataset.formatChannelList

```matlab
s = formatChannelList(ch)
```

Compact a channel vector to "1,3,5-8" form.

##### EphysDataset.hasKilosortResults

```matlab
tf = hasKilosortResults(obj)
```

True when the sorting results dir holds spike

<details><summary>Help text</summary>

```text
  output (spike_clusters.npy). Cheap; see sortingResultsDir.
```

</details>

##### EphysDataset.hasPhyOutput

```matlab
tf = hasPhyOutput(obj)
```

True when the sorting results dir holds a params.py

<details><summary>Help text</summary>

```text
  (what phy needs to open). Cheap; see sortingResultsDir. For a
  full inventory use tracker().
```

</details>

##### EphysDataset.hasRecording

```matlab
tf = hasRecording(obj)
```

True when a registered reader claims Folder: the recording is there.

<details><summary>Help text</summary>

```text
  False for a folder that holds only the dataset's pipeline
  outputs (a copy of an output root, or a recording deleted
  after processing; EphysProject finds these when a root holds
  no recording). Its outputs are still read (outputs()) and its
  metadata comes from them (refreshMetadata), but nothing that
  reads the recording can run. The readers are asked once per
  ReaderOptions.
```

</details>

##### EphysDataset.icaCompactRecord

```matlab
c = icaCompactRecord(rec)
```

An ICA record (icaRecord) without UR, AR and the measures.

<details><summary>Help text</summary>

```text
  C = EphysDataset.icaCompactRecord(REC): enabled and, while
  REC is enabled, method, key, and remove and channels as
  compact lists (formatChannelList). What the manifest's
  records and the caches' fingerprints keep: the key names
  the model, so key and remove name the projection. Not the
  choice's source (the manifest's ica block has it): marking
  the same components "manual" changes no output.
```

</details>

##### EphysDataset.icaHash

```matlab
h = icaHash(obj)
```

A hash of the ICA choice as the dataset holds it: "" when there is none.

<details><summary>Help text</summary>

```text
  H = ds.icaHash() is "" while ArtifactConfig.ICA.Enabled is
  off or ICARemove is empty; else optionsHash of ICAModelKey
  and ICARemove. A pure query of the properties: it fits
  nothing, settles nothing and writes nothing, so it names the
  projection the reads take only once prepareICA has settled
  the choice (it voids a choice made on another model and
  suggests under Selection "auto"); call prepareICA first
  where that matters.
```

</details>

##### EphysDataset.icaOn

```matlab
tf = icaOn(obj)
```

ArtifactConfig.ICA.Enabled: true when every denoised read takes the ICA projection (applyICA).

##### EphysDataset.icaProblems

```matlab
p = icaProblems(obj)
```

Why a run cannot take the ICA denoising of this dataset as it stands.

Source: [pipeline/@EphysDataset/icaProblems.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/icaProblems.m)

<details><summary>Help text</summary>

```text
  P = ds.icaProblems() returns a sentence per problem (a string row; none
  when a run may go on, and none while ArtifactConfig.ICA.Enabled is off,
  the recording is not there or an ICA option is out of its range, which
  EphysPipelineConfig.validate reports and prepareICA refuses,
  EphysDataset.validateICA):
    - the model is neither held nor cached and the reader cannot read a
      window of the recording, which the fit needs;
    - the components were chosen on another model than the one a run
      takes (ICAModelKey not "" and not the key of the model held or
      cached): a run voids the choice (prepareICA). When the model must
      be fitted its key is not known before the fit (it is made from the
      model, see prepareICA), so this is not reported then: the entry
      points that write call requireICA again after prepareICA, which
      catches a voided choice. With Selection "auto" a voided
      suggestion is made again, so only a choice made by hand (source
      "manual", or components set without a source) counts;
    - with Selection "auto", a choice made by hand that a refit voided
      (ICARemove empty, ICARemoveSource "", ICAModelKey the old model's):
      it is not replaced by a suggestion, so a person must choose again;
    - Selection "manual" and no components chosen (ICARemoveSource ""
      and ICARemove empty, or a choice that is void as above): review
      them first;
    - ICARemove names a component the model does not have.
  Nothing is fitted, nothing is loaded into ICAState and the choice is
  not changed: when no model is held, only the small variables
  fingerprint, key and nComponents of <Name>_ica.mat are read (the whole
  state of a file written without them). The channels are the dataset's
  as they stand: a run settles the bad channels first.

  The pipeline's plan and run check stop on these; toBin, detectSpikes,
  artifactIntervals and deriveSignals refuse to run on them
  (EphysDataset:ICA:Problems), before and after prepareICA.

  See also EphysDataset.prepareICA, EphysDataset.applyICA,
  EphysDataset.localReferenceProblems.
```

</details>

##### EphysDataset.icaRecord

```matlab
r = icaRecord(obj)
```

The ICA projection the denoised reads take, for provenance.

Source: [pipeline/@EphysDataset/icaRecord.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/icaRecord.m)

<details><summary>Help text</summary>

```text
  R = ds.icaRecord() is struct('enabled', false) while
  ArtifactConfig.ICA.Enabled is off. Otherwise (prepareICA first, which
  may fit the model and settles the choice) a struct with
    enabled          true
    method           the model's method ("picard" | "rica")
    key              the model's key (ICAModelKey)
    remove           the components removed (ICARemove; none: the reads
                     are as without ICA)
    source           where the choice came from (ICARemoveSource)
    channels         the recording channels fitted (1-based), the columns
                     of UR and the rows of AR
    UR, AR           U(remove, :) [r x nGood] and A(:, remove) [nGood x r]
                     (icaProjection): channels(j) of a read X takes
                     X(:, channels) - (X(:, channels) * UR') * AR', so a
                     file holding the record rebuilds the projection
    options          the ICA options (ArtifactConfig.ICA)
    varianceRemoved  [1 x nGood] each fitted channel's share of the fit
                     sample's variance the removed components carry (the
                     model's channelShare; NaN for a model without it)
  referenceInfo carries it (so toBin's sidecar and spikesToMat's file);
  the manifest's records keep its compact form (icaCompactRecord: no UR,
  AR), as the fingerprints of the caches do.

  See also EphysDataset.prepareICA, EphysDataset.icaHash,
  EphysDataset.referenceInfo, icaProjection.
```

</details>

##### EphysDataset.intervalRows

```matlab
rows = intervalRows(iv, Fs, nRows)
```

The rows of a signal at any rate that periods touch.

<details><summary>Help text</summary>

```text
  ROWS = EphysDataset.intervalRows(IV, FS, NROWS) returns the
  [first last] 1-based rows of a signal at FS (row r at
  (r-1)/FS, NROWS rows) whose sample period [(r-1)/FS, r/FS)
  overlaps a [k x 2] second period of IV, merged where they
  touch. At the recording rate that is artifactSamples' rows for
  periods on the sample grid; at a derived rate every row the
  period falls in is kept, so a period shorter than one row is
  never lost.
```

</details>

##### EphysDataset.isOwnSource

```matlab
tf = isOwnSource(obj, folder)
```

Whether FOLDER, the source folder an output recorded, is this recording's.

<details><summary>Help text</summary>

```text
  TF = ds.isOwnSource(FOLDER) for the sourceFolder in an output's
  provenance (conversion / export) or the source_folder of a .bin
  sidecar: true when it is Folder, or ends with the dataset's
  DatasetKey (its folder below the project root), so outputs still
  count after the project moved to another drive or root. Without
  a key (no project, or the root itself) the folder's name is
  compared. False for another recording's folder: for the dataset
  mouse2/rec, the outputs of mouse1/rec, whose files have the same
  names. A version folder of copied outputs, <Name>_v<n>
  (EphysProject.outputFolderName), stands for the folder <Name>:
  the outputs in mouse1/rec_v2 came from mouse1/rec. See
  DatasetOutputs.
```

</details>

##### EphysDataset.isRecordingFile

```matlab
tf = isRecordingFile(obj, files)
```

True when any of FILES (full paths) is one of the recording's own files.

<details><summary>Help text</summary>

```text
  The reader's Files, below Folder. See BinFile.
```

</details>

##### EphysDataset.isSpikeInterfaceSorter

```matlab
tf = isSpikeInterfaceSorter(name)
```

True for a name runSpikeInterface can run.

<details><summary>Help text</summary>

```text
  A SpikeInterface sorter name ("spykingcircus2", "tridesclous2",
  "mountainsort5", ...): a valid identifier, and not
  "kilosort4", which runKilosort runs natively. Whether the
  sorter is installed is not checked (spikeInterfaceSorters).
```

</details>

##### EphysDataset.isTorchDevice

```matlab
tf = isTorchDevice(s)
```

Whether S names a torch device a Kilosort4 run can use.

<details><summary>Help text</summary>

```text
  TF = EphysDataset.isTorchDevice(S): "cpu", "mps", "cuda" or
  "cuda:N" (the GPU with index N), elementwise for a string
  array. See launchSorting's Device option.
```

</details>

##### EphysDataset.kilosortDir

```matlab
p = kilosortDir(obj)
```

Default Kilosort4 run folder (outputFolder/kilosort4).

<details><summary>Help text</summary>

```text
  This is the folder runKilosort writes the run files and the
  phy/npy output into.
```

</details>

##### EphysDataset.kilosortResultsDir

```matlab
p = kilosortResultsDir(obj)
```

Folder that actually holds the KS4 phy output.

<details><summary>Help text</summary>

```text
  Kilosort4's files (params.py, spike_*.npy, templates.npy,
  cluster_*.tsv) sit directly in kilosortDir(), so this is
  kilosortDir(); phy, the Review tab and hasPhyOutput go through
  it.
```

</details>

##### EphysDataset.labelCounts

```matlab
c = labelCounts(resultsDir)
```

How many clusters of the sort in RESULTSDIR carry each label.

<details><summary>Help text</summary>

```text
  The labels readPhyUnits gives the units: phy's
  cluster_group.tsv, else the sorter's cluster_KSLabel.tsv or
  cluster_SILabel.tsv (the sorter's own copy in
  cluster_group.tsv is read the same way). C.total (clusters,
  NaN when no label file is there), C.good, C.mua, C.noise
  (NaN alike), and C.source: "phy" when phy wrote the labels,
  "sorter" for the sorter's, "none". Reads one small .tsv and
  cluster_group.tsv's header, so it is cheap where many sorts
  are counted (the Review tab's Datasets table).
```

</details>

##### EphysDataset.launchSorting

```matlab
result = launchSorting(obj, result, opts)
```

Start a sort run that runKilosort or runSpikeInterface prepared.

Source: [pipeline/@EphysDataset/launchSorting.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/launchSorting.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `result` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Wait` | `(1,1) logical` | `true` |  |
| `Device` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  RESULT = ds.launchSorting(RESULT) starts the run described by RESULT,
  the struct ds.runKilosort(Launch=false) (or runSpikeInterface) returned
  once every file of the run (the .bin included) was written. RESULT.sorter
  says which ("kilosort4", else a SpikeInterface sorter): it names the run
  in the log and the launcher, and says which label files are the
  sorter's own (below). Keeping the two apart lets a caller
  write a run's files, then start it later: EphysPipeline.runSorting
  waits for a free slot in between, and the app's monitor starts queued
  runs as slots free. runKilosort calls this itself unless
  Launch=false.

  Options
    Wait    (1,1) logical  block until Kilosort4 finishes (default true).
            When false, the process is launched detached with
            stdout/stderr redirected to RESULT.stdoutLog, and the call
            returns at once; RESULT.status is then the launcher's status,
            not Kilosort4's exit code.
    Device  (1,1) string  torch device for this run ("cuda:0", "cuda:1",
            "cpu"; see EphysDataset.isTorchDevice), passed to the driver
            as --device. It overrides a torch_device in the run's
            settings. "" (default) leaves the device to those settings or
            to Kilosort4 (the first GPU when there is one).

  The run folder's ks4_status.json and exit marker are deleted first, so
  they reflect this run only. A background run leaves an empty
  EphysDataset.SortExitMarker beside its status once its process exits
  (EphysDataset.sortRunState). On Windows it is started through a batch
  file written to the run folder, ks4_launch.cmd (si_launch.cmd for a
  SpikeInterface sorter), so that paths with & or
  ^ in them survive; a launcher that does not start writes the exit marker
  and throws EphysDataset:launchSorting:LaunchFailed.

  Kilosort4 (as run_si.py) overwrites its own output in the results
  folder but not the curation of an earlier sort there, and its cluster
  ids start again at 0, so that sort's notes and phy labels would land on
  unrelated units. They are moved first into <results
  folder>\previous_<yyyyMMdd_HHmmss> (never deleted): cluster_notes.tsv,
  phy's cluster_group.tsv (header "cluster_id<TAB>group"; the sorter's own
  copy of its labels stays), cluster_info.tsv, any other cluster_*.tsv but
  the sorter's own, and phy's .phy cache. The sorter's own are Kilosort4's
  cluster_KSLabel / ContamPct / Amplitude, or for a SpikeInterface sorter
  run_si.py's cluster_SILabel / si_unit_ids / channel_group. Phy's
  merges and splits live in spike_clusters.npy, which the new sort
  replaces. When a file cannot be moved (phy has the folder open), the
  ones already moved go back and EphysDataset:launchSorting:SetAsideFailed
  is thrown before anything starts.

  The old sort's curation goes aside when the run starts, not when it
  ends: run_ks4.py removes the old sort's files at its start, Kilosort4
  rewrites cluster_group.tsv (which would be phy's) and its cluster ids
  start again, so the old labels belong to nothing from then on. A launch
  that does not start puts the files back.

  How the run was set up (RESULT.processing, which runKilosort and
  runSpikeInterface made) is not in Processing.sorting yet: it goes into
  the run folder's EphysDataset.SortRecordFile and is taken into
  Processing.sorting (settleSortRun) once the run is "done" - at once for a
  blocking run that exits cleanly, for a background run by whoever next
  writes the dataset's manifest after it. A run that fails records nothing.
  The record is stamped at launch (LabCapture.launchStamp: its event_id,
  started_at, the person who launched it and the code), so the computer
  that settles the run records it under that id, for the lab database.
  The sort lock (RunLock) taken by runKilosort gets the run's status file,
  so another session sees the run is going, and is released when a
  blocking run ends.

  RESULT comes back with command (as run, --device included), status,
  wait, background, device, launched (true) and previousDir (the
  previous_* folder, "" when there was nothing to move) set.

  See also EphysDataset.runKilosort, EphysDataset.runSpikeInterface,
  EphysDataset.sortRunState, waitForSortingSlot.
```

</details>

##### EphysDataset.lineNaming

```matlab
[labelField, lineNames] = lineNaming(obj, labelField, lineNames)
```

LabelField / LineNames, falling back to TrialConfig ("" / []).

##### EphysDataset.localReferenceOn

```matlab
tf = localReferenceOn(obj)
```

ArtifactConfig.LocalReference: true when every referenced read subtracts LocalReferenceMap first.

##### EphysDataset.localReferenceProblems

```matlab
[p, notes] = localReferenceProblems(obj, opts)
```

Why the local reference cannot be used as it stands.

Source: [pipeline/@EphysDataset/localReferenceProblems.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/localReferenceProblems.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `ProbeFile` | `(1,1) string` | `""` |  |
| `Map` |  | `NaN` | NaN: the dataset's own LocalReferenceMap |

<details><summary>Help text</summary>

```text
  [P, NOTES] = ds.localReferenceProblems() checks LocalReferenceMap,
  whether or not ArtifactConfig.LocalReference is on, and returns a
  sentence per problem in P (a string row; none when the map can be
  used):
    - no group is assigned;
    - a channel or reference past the recording's channel count;
    - a reference channel that is excluded (Probe tab) or bad (while
      Leave out bad channels is on): it would carry its fault onto its
      whole group;
    - the map was drawn on another probe than the dataset's own
      (LocalReferenceProbe and ProbeFile name different files);
    - a channel on the probe (its site connected) and not left out of
      every step that is in no group: every shank must have a reference.
      The channels are named with their shank (kcoords).
  NOTES (a string row) says what could not be checked: without a
  readable probe, whether every channel on it is in a group.

  [P, NOTES] = ds.localReferenceProblems(ProbeFile=F) checks against
  probe F (the one the pipeline resolves for a dataset without its own,
  EphysPipeline.resolveProbe). By default: ProbeFile, else
  LocalReferenceProbe.

  [P, NOTES] = ds.localReferenceProblems(Map=M) checks the map M (a
  draft, as LocalReferenceMap holds them) in place of the dataset's own,
  as drawn on the probe checked against: LocalReferenceDialog shows
  what a run would say of the map before it is saved.

  prepareReference calls it while LocalReference is on, and a run stops
  on the first problem (EphysDataset:LocalReference:Problems). The
  Artifacts tab and LocalReferenceDialog show the problems.

  See also EphysDataset.applyLocalReference, EphysDataset.prepareReference,
  EphysDataset.channelLayout.
```

</details>

##### EphysDataset.localReferenceRecord

```matlab
G = localReferenceRecord(M)
```

A local reference map as the manifest gives it.

<details><summary>Help text</summary>

```text
  G = EphysDataset.localReferenceRecord(M): a cell row (a JSON
  list, also of one; [] for none), one struct per group with the
  reference channel and its channels as a compact list
  (formatChannelList).
```

</details>

##### EphysDataset.localReferenceText

```matlab
s = localReferenceText(M)
```

A local reference map as one line of text: "2: 1-2; 3: 3-4".

<details><summary>Help text</summary>

```text
  S = EphysDataset.localReferenceText(M): each group as its
  reference channel, a colon and its channels as a compact
  list (formatChannelList), the groups separated by
  semicolons; "" for no map. parseLocalReferenceText reads it
  back. The config keeps the probes' default maps so
  (Reference.LocalDefaultMaps).
```

</details>

##### EphysDataset.localReferenceZeroed

```matlab
ch = localReferenceZeroed(obj)
```

The channels the local reference makes all zeros.

Source: [pipeline/@EphysDataset/localReferenceZeroed.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/localReferenceZeroed.m)

<details><summary>Help text</summary>

```text
  CH = ds.localReferenceZeroed() returns, 1-based and sorted, the
  reference channels of LocalReferenceMap that are in their own group:
  referenced to themselves, they hold zeros after applyLocalReference.
  While ArtifactConfig.LocalReference is off it returns none.
  excludedChannels counts them as bad channels in force, so every step
  leaves them out: the common reference, artifact detection, sorting,
  spike detection and the derived signals.

  See also EphysDataset.applyLocalReference, EphysDataset.excludedChannels.
```

</details>

##### EphysDataset.manifestFile

```matlab
f = manifestFile(obj)
```

Path to this dataset's JSON manifest (in the folder).

##### EphysDataset.manifestStruct

```matlab
m = manifestStruct(obj)
```

Snapshot of this dataset (metadata, probe, channel

<details><summary>Help text</summary>

```text
  exclusions, .bin and Kilosort4 output state, how each output
  was made) ready for jsonencode.
  The kilosort block describes the run in sortRunDir() (the
  dataset's Sorter: Kilosort4 or a SpikeInterface sorter)
  (DatasetTracker.kilosortRunAt, as the GUI tables do). The
  associations (probe, sorting, behavior) are written as recorded,
  with "exists" saying whether their file or folder is there now.
```

</details>

##### EphysDataset.manualArtifactMask

```matlab
mask = manualArtifactMask(obj, nSamp, sampleOffset, Fs, iv)
```

Logical mask of ManualArtifacts for one streamed block.

Source: [pipeline/@EphysDataset/manualArtifactMask.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/manualArtifactMask.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `nSamp` | `(1,1) double` | *(required)* | `mustBeInteger, mustBeNonnegative` |
| `sampleOffset` | `(1,1) double` | *(required)* | `mustBeInteger, mustBeNonnegative` |
| `Fs` | `(1,1) double` | *(required)* | `mustBePositive` |
| `iv` | `(:,2) double` | `obj.ManualArtifacts` |  |

<details><summary>Help text</summary>

```text
  MASK = ds.manualArtifactMask(NSAMP, SAMPLEOFFSET, FS) returns an
  [NSAMP x 1] logical flagging the samples of a block that fall within any
  manually defined artifact period (ds.ManualArtifacts, recording-relative
  seconds). SAMPLEOFFSET is the number of samples that precede this block in
  the whole recording, so the absolute (0-based) sample index of row k is
  SAMPLEOFFSET + k - 1 and its time is that divided by FS.

  A period [a b] is half-open on that clock: it covers samples
  round(a*FS) .. round(b*FS) - 1, the samples a detectArtifacts interval
  came from (EphysDataset.artifactSamples). So every route (.bin blanking,
  the derived signals, spike rejection) removes the same samples.

  MASK = ds.manualArtifactMask(NSAMP, SAMPLEOFFSET, FS, IV) masks the
  recording-relative [k x 2] second intervals IV instead of ManualArtifacts.

  toBin streams one *.rhd file at a time and calls this per file (with the
  running sample offset) to build the mask it passes to blankArtifacts.

  See also EphysDataset.addArtifact, EphysDataset.blankArtifacts, EphysDataset.toBin.
```

</details>

##### EphysDataset.matrixToBin

```matlab
info = matrixToBin(obj, X, opts)
```

Write an already-in-memory matrix to a Kilosort4 .bin (delegates).

Source: [pipeline/@EphysDataset/matrixToBin.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/matrixToBin.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `X` |  | *(required)* | `mustBeReal, mustBeNonempty` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `BinFile` | `(1,1) string` | `""` |  |
| `Scale` | `(1,1) double` | `NaN` |  |
| `Offset` | `(1,1) double` | `0` |  |
| `Dtype` | `(1,1) string` | `""` |  |
| `Fs` | `(1,1) double` | `NaN` |  |
| `ChannelOrder` | `(1,:) double` | `[]` | `mustBeInteger, mustBePositive` |
| `ChannelsAreRows` | `(1,1) logical` | `false` |  |
| `WriteMeta` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  INFO = ds.matrixToBin(X) writes the [nSamples x nChan] matrix X (microvolts,
  as returned by readData) to ds.BinFile by delegating to MATRIX2KILOSORT,
  using the dataset's Scale/Dtype/Fs defaults. This is the in-memory
  counterpart to the streaming ds.toBin path; for the same data and options
  the two produce a byte-identical file.

  Options
  -------
    BinFile        (1,1) string  output path (default ds.BinFile)
    Scale          (1,1) double  default ds.binScale(Dtype) (see toBin)
    Offset         (1,1) double  default 0
    Dtype          string        default ds.Dtype
    Fs             (1,1) double  default ds.Fs
    ChannelOrder   (1,:) double  1-based reorder/subset
    ChannelsAreRows logical      true if X is [nChan x nSamples] (default false)
    WriteMeta      logical       default true

  Like toBin, it refuses (EphysDataset:matrixToBin:WouldOverwriteRecording)
  a BinFile or JSON sidecar that is one of the recording's own files.

  See also MATRIX2KILOSORT, EphysDataset.toBin, EphysDataset.readData.
```

</details>

##### EphysDataset.measureArtifacts

```matlab
M = measureArtifacts(obj, X, rows, opts)
```

Score a stretch of signal with every artifact detection method.

Source: [pipeline/@EphysDataset/measureArtifacts.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/measureArtifacts.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `X` | `double` | *(required)* |  |
| `rows` | `(:,1)` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Fs` | `(1,1) double` | `NaN` |  |
| `Thresholds` | `(1,4) double` | `NaN(1, 4)` |  |
| `RmsWindowMs` | `(1,1) double` | `NaN` |  |
| `MinChannels` | `(1,1) double` | `2` | `mustBeInteger, mustBePositive` |
| `Channels` | `(1,:) double` | `NaN` |  |
| `CommonModeX` | `double` | `[]` |  |
| `CommonMode` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  M = ds.measureArtifacts(X, ROWS) scores the rows ROWS (logical
  [nSamples x 1], or row indices) of the [nSamples x nChan] signal X
  (microvolts) with each method detectArtifacts has, the baselines (median
  / MAD) taken over all of X as detection takes them over its chunk, and
  says whether each method would flag the stretch. Display only: nothing
  is written. The Artifacts tab measures a stretch dragged over its plot
  with it (Measure), against the window drawn.

  Options
  -------
    Fs           sample rate (Hz); defaults to ds.Fs
    Thresholds   [rms mad microvolts commonmode]; NaN entries take
                 detectArtifacts' defaults (9, 8, 1500, 1500)
    RmsWindowMs  running-RMS window (ms); NaN = ~1 ms
    MinChannels  channels that must exceed together (default 2)
    Channels     columns of X that take part (default NaN: all); the
                 others report NaN and count toward nothing
    CommonModeX  the same samples unreferenced, for "commonmode" (a
                 common reference subtracts the very mean it looks for);
                 default [] = X itself
    CommonMode   false when no unreferenced signal is to hand: the
                 "commonmode" row then reports NaN (default true)

  M struct
  --------
    nSamples, durationSec, nChan
    rmsUV, peakUV, p2pUV   [1 x nChan] RMS, peak |x| and peak-to-peak of the
                           stretch (microvolts)
    methods  struct array, one per method (rms, mad, microvolts, commonmode):
      method, label, unit ("SD" or "uV"), threshold, rmsWindowMs (rms only)
      channelPeak   [1 x nChan] the method's peak statistic in the stretch
                    (commonmode: one value repeated; NaN when left out)
      peak          its largest over the channels taking part
      channelsOver  channels whose peak exceeds the threshold
                    (commonmode: 1 or 0)
      fraction      share of the stretch's samples the method flags
                    (MinChannels applied; no stitching or padding)
      flags         true when it flags any sample of the stretch

  See also EphysDataset.detectArtifacts, EphysDataset.analyzeArtifacts.
```

</details>

##### EphysDataset.mergeIntervals

```matlab
iv = mergeIntervals(iv)
```

Sorted union of [k x 2] half-open second intervals.

<details><summary>Help text</summary>

```text
  Overlapping or touching periods ([a b) and [b c)) become one;
  empty ones are dropped. Returns zeros(0, 2) for none. The rule
  of artifactIntervals, for callers that merge cached automatic
  detections with the manual periods.
```

</details>

##### EphysDataset.nameIdentity

```matlab
id = nameIdentity(name, pattern)
```

Subject and recording start encoded in a dataset name.

Source: [pipeline/@EphysDataset/nameIdentity.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/nameIdentity.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |
| `pattern` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  ID = EphysDataset.nameIdentity(NAME, PATTERN) parses NAME with
  parseNameTokens(NAME, PATTERN) and returns what labels that recording's
  units, as a struct:
    subject         the SubjectID token ("" when not ok)
    recordingStart  datetime from the Date + Time tokens (NaT when not ok)
    labelSuffix     "<subject>_<yyMMdd>T<HHmm>", the tail of every unit label
    ok              true when all three could be derived
    reason          "" | "pattern" | "nomatch" | "subject" | "datetime"
    message         why not (for error messages and plan notes)
  It never throws. With NAME = "" only the pattern is checked: reason is
  "pattern" when PATTERN cannot label units, else "nomatch".

  PATTERN needs a SubjectID token and Date + Time tokens with datetime
  formats that together give year, month, day, hour and minute, e.g. the
  default "{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}" or, for Open Ephys
  session folders, "{SubjectID}_{Date:yyyy-MM-dd}_{Time:HH-mm-ss}*". A lab-wide subject
  prefix is written as literal text so it is not part of the subject:
  "SUBJ-ID-{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}" gives "SUBJ-ID-1255_260908_103949"
  subject "1255", recordingStart 2026-09-08 10:39:49, labelSuffix
  "1255_260908T1039". Two-digit years are 2000-2099. The subject may not
  contain "_" or white space ("_" separates the parts of a unit label).

  See also EphysDataset.unitIdentity, parseNameTokens, EphysDataset.readPhyUnits.
```

</details>

##### EphysDataset.noiseLevels

```matlab
nl = noiseLevels(obj, opts)
```

Per-channel background noise level over the whole recording.

Source: [pipeline/@EphysDataset/noiseLevels.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/noiseLevels.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Files` | `(1,:) string` | `string.empty(1,0)` |  |
| `ChannelOrder` | `(1,:) double` | `[]` | `mustBeInteger, mustBePositive` |
| `Filter` | `(1,1) logical` | `false` |  |
| `FilterType` | `(1,1) string` | `"highpass"` | `mustBeMember(opts.FilterType, ["highpass","lowpass","bandpass"])` |
| `FilterCutoff` | `(1,:) double` | `300` | `mustBePositive` |
| `FilterOrder` | `(1,1) double` | `4` | `mustBeInteger, mustBePositive` |
| `Reference` | `(1,1) logical` | `true` |  |
| `MaxChunks` | `(1,1) double` | `Inf` | `mustBePositive` |
| `MaxChunkSamples` | `(1,1) double` | `NaN` |  |
| `UseParallel` | `(1,1) logical` | `false` |  |
| `MaxWorkers` | `(1,1) double` | `NaN` |  |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  NL = ds.noiseLevels() streams the recording one chunk at a time (the same
  streamPlan loop as analyzeArtifacts and toBin, so only one chunk is ever in
  memory) and returns the per-channel level of the noise the Gaussian
  artifact fill is drawn from (blankArtifacts(Fill="noise"),
  ArtifactConfig.Fill). Nothing is written.

  The estimate is robust and covers the whole recording: each chunk
  contributes its per-channel median and robust SD (1.4826 x MAD), and the
  levels reported are the medians of those across every chunk. A robust
  statistic is what makes the level the recording's *background* noise: the
  artifacts being erased, however large, do not inflate it, so no artifact
  detection is needed here.

  Options
  -------
    Files          (1,:) string  subset/order of files (default: all)
    ChannelOrder   (1,:) double  1-based reorder/subset of amplifier channels
    Filter         (1,1) logical  filter each chunk before measuring (default
                   false). The level must describe the signal the fill will
                   sit in, so measure on the band the data is written in:
                   toBin passes its own write filter when it filters, and a
                   high-pass at ArtifactConfig.NoiseBandHz (the spike band a
                   sorter works in) when it does not.
    FilterType     "highpass"|"lowpass"|"bandpass" (default "highpass")
    FilterCutoff   scalar or [lo hi] Hz  (default 300)
    FilterOrder    (1,1) double          (default 4)
    Reference      (1,1) logical  measure the common-referenced signal
                   (default true: what readChunkUV returns, the signal the
                   fill sits in, ICA-denoised first while ArtifactConfig.ICA
                   is on); false measures the recording as stored
                   (suggestReferenceExclude)
    MaxChunks      (1,1) double  read at most this many chunks, spread evenly
                   over the recording (default Inf: every chunk)
    MaxChunkSamples (1,1) double  cap on samples per chunk (split formats)
    UseParallel    (1,1) logical  run the chunks on a process pool (default
                   false); the result is identical, and the rules and the
                   memory cap on workers are those of detectSpikes
    MaxWorkers     (1,1) double  cap on chunks in flight (NaN = automatic)
    ProgressFcn    function handle  ProgressFcn(i, nChunks, chunkName)

  Output NL struct: sigma [1 x nChan] robust SD in microvolts, center
  [1 x nChan] median in microvolts, nChan, channelNames, nChunks, nSamples,
  fs, filtered, filterType, filterCutoff, filterOrder, method ("mad").

  See also EphysDataset.blankArtifacts, EphysDataset.toBin,
  EphysDataset.analyzeArtifacts.
```

</details>

##### EphysDataset.normalizeArtifactConfig

```matlab
cfg = normalizeArtifactConfig(cfg)
```

Fill missing fields from the defaults.

<details><summary>Help text</summary>

```text
  Tolerates partial/stale ArtifactConfig structs (e.g. a project
  saved before a field such as RmsWindowMs was added) by merging
  the given struct onto defaultArtifactConfig; unknown extra
  fields are dropped.
```

</details>

##### EphysDataset.normalizeICA

```matlab
c = normalizeICA(c)
```

The ICA options (ArtifactConfig.ICA) filled from defaultICA.

<details><summary>Help text</summary>

```text
  C = EphysDataset.normalizeICA(C): field by field, so a
  partial struct keeps the defaults (unknown fields are
  dropped); Enabled as logical and Method, Device and
  Selection as strings when they convert. Nothing is refused here, as for
  the other ArtifactConfig settings (an invalid value is
  refused where it is used): validateICA checks the values,
  and prepareICA and icaProblems call it.
```

</details>

##### EphysDataset.normalizeLocalReferenceMap

```matlab
M = normalizeLocalReferenceMap(M)
```

A local reference map in its one form, or an error.

<details><summary>Help text</summary>

```text
  M = EphysDataset.normalizeLocalReferenceMap(M): a struct array
  (or a cell array of scalar structs) with fields reference and
  channels, returned as a 1 x k struct array of exactly those
  fields: reference a positive whole number, channels a sorted
  row of distinct positive whole numbers, at least one. Groups
  are sorted by their first channel. A channel in two groups,
  or two groups with one reference channel, is an error
  (EphysDataset:LocalReference:Bad): each channel takes one
  reference, and one channel's groups are one group. [] or an
  empty struct is no map.
```

</details>

##### EphysDataset.normalizeTrialPairing

```matlab
p = normalizeTrialPairing(p)
```

A TrialPairing record from a manifest block.

<details><summary>Help text</summary>

```text
  Returns struct([]) for anything that is not a usable record
  (status, fingerprint and the two [start end] cut counts).
```

</details>

##### EphysDataset.optionsHash

```matlab
h = optionsHash(options)
```

A hash of an options struct: 16 hexadecimal digits.

<details><summary>Help text</summary>

```text
  H = EphysDataset.optionsHash(OPTIONS) hashes the JSON text of
  optionsRecord(OPTIONS), so two structs the manifest would
  record alike hash alike, whatever their field order in memory
  (the order is the struct's, so build them in one place).
  Two FNV-1a hashes of 32 bits each, in MATLAB: no Java and no
  toolbox. It tells a changed option from an unchanged one, it
  is not a security hash.
```

</details>

##### EphysDataset.optionsRecord

```matlab
o = optionsRecord(o)
```

Options as the manifest's processing block holds them.

<details><summary>Help text</summary>

```text
  O = EphysDataset.optionsRecord(O): every field of the options
  struct O but ProgressFcn and Provenance, which are no settings.
  A value that is data rather than a setting - over 64 kB in
  memory (an extract passed in, a units table, event times), a
  table, a function handle or another object - becomes a note
  of its class and size, "<struct 1x1>"; a nested struct is
  treated the same way, field by field. Non-finite numbers are
  written "Inf" / "-Inf" / "NaN" (stringifyNonFinite), as a
  config file holds them, so NaN ("automatic") and Inf ("no
  limit") read back as they were.
```

</details>

##### EphysDataset.outputFolder

```matlab
p = outputFolder(obj)
```

Resolve OutputDir, defaulting to the dataset Folder.

##### EphysDataset.outputs

```matlab
o = outputs(obj, varargin)
```

A DatasetOutputs over this dataset's processed files.

<details><summary>Help text</summary>

```text
  OUT = ds.outputs(Name=Value) finds the extract, spikes, behavior
  and NWB files, the sorted units and the manifest under
  outputFolder() and Folder, and loads each one when its
  property is read (S = OUT.Extract). Options are those of
  DatasetOutputs (SearchDirs, Recursive, CacheData, AutoRefresh).

  See also DATASETOUTPUTS, EphysPipeline.outputsFor.
```

</details>

##### EphysDataset.overlapsIntervals

```matlab
tf = overlapsIntervals(tStart, tStop, iv)
```

Which [tStart tStop] windows touch a period.

<details><summary>Help text</summary>

```text
  TF = EphysDataset.overlapsIntervals(TSTART, TSTOP, IV) is true
  for each window (closed, seconds) that overlaps one of the
  half-open [k x 2] second periods IV: a <= tStop and b > tStart.
  Windows and periods on the same clock (the continuous one,
  row r at (r-1)/Fs, for artifact periods). The edges are
  compared 1 ns apart, far below a sample, so a window edge
  that should equal a period edge but is one rounding off it
  (0.3 - 0.1 vs 0.2) counts as equal.
```

</details>

##### EphysDataset.pairTrials

```matlab
P = pairTrials(obj, opts)
```

Pair the associated Epsych2 trials, in order, with the trial digital line.

Source: [pipeline/@EphysDataset/pairTrials.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/pairTrials.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Cuts` |  | `"recorded"` |  |
| `Events` |  | `[]` |  |
| `Warn` | `(1,1) logical` | `true` |  |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  P = ds.pairTrials() loads BehaviorFile (readBehavior) and the digital
  events (digitalEvents, cached) and runs pairEpsychTrials with
  TrialConfig: trial 1 with the first interval of the trial line, trial 2
  with the second, and so on. When the manifest holds a recorded pairing
  (TrialPairing) for the same session and the same trial-line intervals,
  its cuts (trials / intervals dropped from the start or the end, single
  intervals dropped from the middle, the resolution of a count mismatch or
  of a glitch pulse) are reused, so a reviewed pairing stays exactly as
  approved. Nothing is written; see setTrialPairing to record or approve a
  result.

  Trials from a TDT block's epocs (behaviorSource "epocs") are paired the
  same way, with the intervals of the trial store's own event line, so
  they pair one to one; such a new result is "approved" (autoApproved).

  P is the pairEpsychTrials struct plus
    status       "approved" | "unreviewed" (recorded or new)
    source       "epsych2" | "epocs" (behaviorSource)
    autoApproved true when the recorded approval was automatic
                 (autoApproveTrialPairing)
    recorded     true when the cuts came from TrialPairing
    stale        true when a recorded pairing no longer matched (the
                 session or the recording changed) and its cuts were dropped
    fingerprint  identifies the session (file, trial count, start time and
                 first computerTimestamp) + the trial-line intervals: a
                 different session with the same name and trial count
                 does not inherit approved cuts
    digInNames, eventsSource

  Options
    Cuts         "recorded" (default: TrialPairing's cuts when it matches,
                 else none) | "none" | struct with fields trials and
                 intervals, each [fromStart fromEnd], and optionally drop,
                 the indices of single trial-line intervals to leave out
                 (a glitch pulse; numbered as in P.intervals). Without
                 drop the recorded drops stay when the record matches (the
                 Trials tab sets the end cuts only)
    Events       a digitalEvents struct to use instead of reading one
    Warn         true (default): a count mismatch also raises
                 pairEpsychTrials:CountMismatch
    ProgressFcn  forwarded to digitalEvents

  Errors with EphysDataset:readBehavior:NoFile when no session is
  associated, pairEpsychTrials:NoTrialLine when the line is missing and
  pairEpsychTrials:Cuts when the cuts drop more than there is.

  See also pairEpsychTrials, EphysDataset.setTrialPairing,
  EphysDataset.behaviorToMat.
```

</details>

##### EphysDataset.parseChannelList

```matlab
ch = parseChannelList(s)
```

Parse "1,3,5-8" / "1 3 5:8" / "[1:4 9]" / [] into channel indices.

<details><summary>Help text</summary>

```text
  Accepts a numeric vector, or text of numbers and ranges
  separated by commas, semicolons or spaces, optionally in
  brackets: N, N-M or N:M (inclusive), N:S:M or N-S-M (step S).
  The text is parsed, never evaluated (it comes from manifests
  and edit fields). Returns a sorted, unique row vector of
  positive integers; empty when nothing is given or any part is
  not of that form.
```

</details>

##### EphysDataset.parseLineNames

```matlab
[natives, names] = parseLineNames(lineNames)
```

Split "native=name" line-name entries.

Source: [pipeline/@EphysDataset/parseLineNames.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/parseLineNames.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `lineNames` | `(1,:) string` | `string.empty(1,0)` |  |

<details><summary>Help text</summary>

```text
  [NATIVES, NAMES] = EphysDataset.parseLineNames(["TTL4=InTrial" "TTL1 = Trough"])
  returns the native line names and the names given to them (both 1 x n,
  white space trimmed). Throws EphysDataset:LineNames when an entry has no
  "=", an empty side, a name that is not a valid MATLAB identifier, or
  when a native line or a name appears twice.

  See also EphysDataset.relabelEvents, EphysPipelineConfig.validate.
```

</details>

##### EphysDataset.parseLocalReferenceRecord

```matlab
M = parseLocalReferenceRecord(G)
```

The map a manifest's local_reference.groups holds (localReferenceRecord's inverse).

<details><summary>Help text</summary>

```text
  jsondecode gives a struct array, a cell array (fields that
  differ) or [] for none; a value that is not a valid map is an
  error (EphysDataset:LocalReference:Bad).
```

</details>

##### EphysDataset.parseLocalReferenceText

```matlab
M = parseLocalReferenceText(s)
```

The map a line of text gives (localReferenceText's inverse).

<details><summary>Help text</summary>

```text
  M = EphysDataset.parseLocalReferenceText("17: 1-16; 40: 33-48"):
  groups separated by semicolons, each a reference channel, a
  colon and its channels (numbers and ranges, separated by
  commas or spaces: parseChannelList). "" is no map. Text that
  is not of that form, or not a valid map, is an error
  (EphysDataset:LocalReference:Bad).
```

</details>

##### EphysDataset.pathKey

```matlab
k = pathKey(p)
```

Paths as comparable keys: "/" separators, no trailing

<details><summary>Help text</summary>

```text
  separator, lower case on Windows (whose paths ignore case).
```

</details>

##### EphysDataset.phyCurated

```matlab
tf = phyCurated(resultsDir)
```

True when phy saved the unit labels in RESULTSDIR.

<details><summary>Help text</summary>

```text
  phy writes cluster_group.tsv with the header
  "cluster_id<TAB>group". Kilosort4 (4.1.7) also writes a
  cluster_group.tsv on every run - a copy of cluster_KSLabel.tsv
  that keeps the "KSLabel" header - so only the header tells a
  curated sort. Only the first line is read.
```

</details>

##### EphysDataset.phyStatus

```matlab
s = phyStatus(resultsDir)
```

What phy has done in the sorted-output folder RESULTSDIR.

<details><summary>Help text</summary>

```text
  S.state     "none"   no sign of phy
              "opened" phy opened the folder (its phy.log or .phy
                       cache is there) but saved nothing
              "saved"  phy saved there: cluster_info.tsv, which phy
                       writes on every save and no sorter writes,
                       or phy's cluster_group.tsv (phyCurated)
  S.modified  true when the save changed the sort: a cluster
              labeled in phy, or one phy made by a merge or split
  S.saved     when phy last saved (cluster_info.tsv's modification
              time, else cluster_group.tsv's; NaT when not saved)
  S.labels    the labels set in phy ([1 x n] string, "good" /
  S.counts    "mua" / "noise" first) and how many clusters have
              each. phy reads its group column from its own
              cluster_group.tsv only (the sorter's copy there is
              headed KSLabel / SILabel), so every one was set in phy.
  S.created   clusters phy made by merging or splitting: ids in
              cluster_info.tsv past the sorter's (templates.npy's
              rows), as phy numbers new clusters from the largest
              id on; NaN when either file is missing
  S.clusters  clusters at the last save (rows of cluster_info.tsv;
              NaN when there is none)
  Reads only the .tsv files and templates.npy's header.
```

</details>

##### EphysDataset.prepareBadChannels

```matlab
[tf, info] = prepareBadChannels(obj)
```

Settle the bad channels before any step reads the recording.

Source: [pipeline/@EphysDataset/prepareBadChannels.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/prepareBadChannels.m)

<details><summary>Help text</summary>

```text
  TF = ds.prepareBadChannels() does nothing unless
  ArtifactConfig.ExcludeBadChannels is on and BadChannels was never set
  (BadChannelsSource ""). Then it takes the channels the noise-floor rule
  of the common reference finds (suggestReferenceExclude: a noise floor
  outside ReferenceBadLow-ReferenceBadHigh times the median across the
  channels, Ludwig et al. 2009), counting only ExcludeChannels as
  already out, marks them "suggested" and writes the manifest so the
  choice can be reviewed (Artifacts tab). TF is true when it did so, and
  INFO is suggestReferenceExclude's (empty otherwise).

  prepareReference calls it first, so every streaming entry point
  (toBin, artifact detection, noise levels, spike detection) and
  deriveSignals settle the bad channels before they read, whatever the
  reference; the pipeline also calls it before it picks the channels of
  the Signals and Spikes steps and of the sorter. A dataset whose
  recording is not there (hasRecording false) is left as it is.

  A suggestion that would leave fewer than MinReferenceChannels (5)
  channels is not applied: it warns
  (EphysDataset:prepareBadChannels:SuggestionNotApplied) and leaves none
  out, still marked "suggested" so it is not worked out again on every
  read. Set BadChannels by hand then.

  See also EphysDataset.excludedChannels, EphysDataset.suggestReferenceExclude.
```

</details>

##### EphysDataset.prepareICA

```matlab
st = prepareICA(obj, opts)
```

The ICA model of the recording, fitted once and kept, and the components' choice settled.

Source: [pipeline/@EphysDataset/prepareICA.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/prepareICA.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Refresh` | `(1,1) logical` | `false` |  |
| `Cache` | `(1,1) logical` | `true` |  |
| `ProgressFcn` |  | `[]` |  |
| `Model` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  ST = ds.prepareICA() readies the ICA denoising for the reads when
  ArtifactConfig.ICA.Enabled is on, and returns its state; ST is [] while
  it is off. readChunkUV and readWindowUV take the projection it gives
  (applyICA) out of the recording as stored, before the local and the
  common reference, so every streaming consumer - artifact detection,
  the noise levels of the fill, the sorting .bin, spike detection and
  the app's views - reads the denoised signal. The streaming entry points
  (toBin, artifactIntervals, analyzeArtifacts, noiseLevels, detectSpikes)
  call it before any chunk is read, so a process-pool worker gets the
  state with the dataset (ICAState) and never fits it again. analyzeArtifacts
  and noiseLevels call it only while the reads may take
  a projection (nothing chosen under Selection "manual" reads as without
  ICA, so they fit nothing); the others stop on such a dataset first
  (icaProblems).

  The model (icaFit) is fitted on the channels every step keeps: all but
  ExcludeChannels and the bad channels in force (excludedChannels; the
  bad channels are settled first, prepareBadChannels). The others pass
  through every read unchanged. The fit sample: segments of
  ICA.FitSegmentSec seconds spread evenly over the recording, enough of
  them for max(ICA.FitSamples, 30 x channels^2) rows (the whole
  recording, but a last part shorter than a segment, when it is
  shorter), each read as stored (the reader's readWindowUV) with
  padding on both sides for the zero-phase high-pass at
  ICA.FitHighpassHz (filterContinuous; the padding is where the filter's
  memory of an edge has fallen to 1e-6) and trimmed back to the segment.
  The rows inside the manual artifact periods (ManualArtifacts) are left
  out of the fit (icaFit's Exclude) and used for its artifactRatio
  measure. ICA.Tolerance is icaFit's Tolerance, the fit's convergence
  threshold (NaN = the method's own); a fit that does not reach it is
  the error icaFit:NotConverged. ICA.MaxIterations is icaFit's
  MaxIterations, the most iterations the fit may take before it is that
  error (NaN = the method's own). ICA.Device is icaFit's Device: "gpu"
  runs picard's fit on the GPU when MATLAB has one it can use (else on
  the CPU, with a warning); the model records where it ran
  (options.Device). The sample must fit in memory: on Windows, its rows x
  channels in double, with icaFit's working copies, are compared with
  80% of the largest array MATLAB can make, and a sample that does not
  fit is an error (EphysDataset:prepareICA:Memory) that names
  ICA.FitSamples; it is never fitted on fewer rows than asked.

  The state is kept in ds.ICAState and saved as
  <outputFolder>/<Name>_ica.mat (variable icaState, with fingerprint, key
  and nComponents beside it, which icaProblems reads without the model),
  reused while its fingerprint matches: the reader, the recording files
  (names, modified times), the sample count, rate and channel count, the
  channels fitted, and ICA.Method, NumComponents, FitHighpassHz,
  FitSegmentSec, FitSamples and Tolerance (EphysDataset.icaModelOptions;
  Tolerance only when set, not NaN and not the method's own,
  icaSolverDefaults: the method's own fits the same model as NaN, so
  both keep the models fitted before the option existed, and their
  keys). Not the manual
  periods, MaxIterations, Device, Selection, LineHz or the Suggest_*
  rules: changing those keeps the model (the measures icaSuggest reads
  were taken at the LineHz of the fit; a fit stops where it converges,
  so the iteration limit only decides whether a slow one fails; the CPU
  and the GPU fit the same model up to rounding). ST.key names the
  model itself: optionsHash of the fingerprint, how it was made ("fit" or
  "given"), the channels fitted and U (a chain of optionsHash over U's
  rows, so to jsonencode's digits). A model fitted again (a deleted
  <Name>_ica.mat, Refresh, another machine or release) keeps its key, and
  the choice made on it, only when it reproduces U; any other model has
  another key and voids the choice (below).

  The choice (ICARemove, ICARemoveSource, ICAModelKey: the key of the
  model the choice was made on, "" while there is no choice) is settled
  on every call, held state or not:
    - a choice made on another model (ICAModelKey not "" and not ST.key)
      is voided: ICARemove none, ICARemoveSource "", with the warning
      EphysDataset:prepareICA:ChoiceVoided (components are numbered per
      fit and do not carry from one model to another). ICAModelKey goes
      back to "", except for a choice made by hand (source "manual", or
      components set without a source) under Selection "auto": it keeps
      the old key, which marks the dataset as waiting for a person. Such a
      choice is never replaced by a suggestion: until components are
      chosen again the reads take nothing out and icaProblems stops the
      steps that write (toBin, detectSpikes, artifactIntervals,
      deriveSignals);
    - components set without a source (a script setting ICARemove) are
      marked "manual";
    - a choice ("manual" or "suggested") made before any model takes
      ICAModelKey = ST.key;
    - with ICA.Selection "auto", ICARemoveSource "" and ICAModelKey ""
      (never chosen, or a voided suggestion), icaSuggest chooses (its
      rules from the Suggest_* options), marked "suggested", ICAModelKey
      ST.key.
  The manifest is written when any of these changed something, as
  prepareReference does for ReferenceExclude; never from a pool worker
  (the entry points settle the choice on the client first). With
  Selection "manual" a dataset whose components were never chosen reads
  as without ICA (applyICA removes nothing) and a run stops on it
  (icaProblems). To choose from a script: st = ds.prepareICA(); then
  ds.ICARemove = [...]; ds.ICARemoveSource = "manual";
  ds.ICAModelKey = st.key (the components of that model).

  The ICA options are checked first (EphysDataset.validateICA: error
  EphysDataset:ICA:Bad for a value out of its range).

  Options
    Refresh       false (default); true fits the model again
    Cache         true (default): read and write <Name>_ica.mat
    ProgressFcn   ProgressFcn(done, total, message) before each segment
                  of the fit sample, before the fit, during it (icaFit's
                  ProgressFcn: every Picard iteration, before each rica
                  fit) and before the components are measured; it may
                  throw to abort. done / total goes from 0 to 1 over the
                  whole work, never back: reading the sample is its
                  first quarter, the fit (usually far the longer) the
                  rest. A ProgressFcn that takes a fourth argument gets
                  INFO too: INFO.phase, "sample" (reading the fit
                  sample) or "fit", and INFO.fraction, 0 to 1 within that
                  phase (the progress dialog restarts its estimate of
                  the time left at a new phase).
    Model         a model to use in place of a fit ([] default): a
                  struct with icaFit's fields, at least U [nComp x nGood]
                  and A [nGood x nComp] for the channels the fit would
                  take (a model fitted elsewhere, or a test's), finite.
                  It is kept and cached as a fit is, under a key of its
                  own (so a later call without Model reuses it from the
                  cache, as a fit, until Refresh). Without icaFit's
                  measures, Selection "auto" cannot suggest from it.

  ST fields: icaFit's model (schema, method, options, Fs, nSamples,
  nChannels, nComponents, rank, mean, U, A, converged, iterations,
  measures, channelShare) plus key, fingerprint, inputs (the fingerprint
  without the files' times, which a held state is compared with),
  channels (the recording channels fitted, U's columns), fit (segments,
  segmentSamples, samplesWanted, starts: each segment's first sample,
  0-based, excludedIntervals: the manual periods left out, highpassHz),
  seconds and created.

  Needs a reader with random access (supportsRandomAccess) to fit
  (EphysDataset:prepareICA:NoRandomAccess), the Signal Processing
  Toolbox (BUTTER, FILTFILT) and what icaFit needs for ICA.Method.

  See also icaFit, icaSuggest, icaProjection, EphysDataset.applyICA,
  EphysDataset.icaProblems, EphysDataset.icaRecord.
```

</details>

##### EphysDataset.prepareReference

```matlab
tf = prepareReference(obj)
```

Settle the channels of the common reference before a read.

Source: [pipeline/@EphysDataset/prepareReference.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/prepareReference.m)

<details><summary>Help text</summary>

```text
  TF = ds.prepareReference() is called by every streaming entry point
  (toBin, artifactIntervals, analyzeArtifacts, noiseLevels, detectSpikes)
  and by deriveSignals
  before it reads, so a reference is never taken over a channel list that
  changes mid-run or is worked out again on every parallel worker. When
  ArtifactConfig.Reference is "car" / "cmr" and ReferenceExclude was
  never set (ReferenceExcludeSource ""), it takes suggestReferenceExclude's
  channels, marks them "suggested" and writes the manifest so the choice
  can be reviewed (Artifacts tab). TF is true when it did so.

  A suggestion that would leave fewer than MinReferenceChannels (5)
  channels in the reference is not applied: it warns
  (EphysDataset:prepareReference:SuggestionNotApplied) and leaves no channel
  out, still marked "suggested" so it is not worked out again on every
  read. Review the noise floors and set ReferenceExclude by hand then.

  A reference over fewer than MinReferenceChannels (5) channels warns: one
  large unit can then dominate the average and appear on every channel
  (Ludwig et al. 2009). Over none it is an error
  (EphysDataset:applyReference:NoChannels), and over one too
  (:TooFewChannels): a channel referenced to itself is zeros, and it
  would be mirrored, inverted, onto every other.

  It first settles the bad channels (prepareBadChannels), whatever the
  reference, so they are out of the reference and of every read's step.
  A reference other than "none", "car" or "cmr" is an error
  (EphysDataset:applyReference:BadMode) before anything is suggested;
  for "wcar", the adaptive weighted CAR, it says that it was removed.

  While ArtifactConfig.LocalReference is on, whatever the reference mode,
  it then checks the local reference (localReferenceProblems) and stops
  on a problem (EphysDataset:LocalReference:Problems): no reference
  assigned, a shank of the probe without one, a reference channel that is
  excluded or bad, or a map drawn on another probe. What it could not
  check (no readable probe) it warns about
  (EphysDataset:prepareReference:LocalNotChecked).

  See also EphysDataset.suggestReferenceExclude, EphysDataset.applyReference,
  EphysDataset.prepareBadChannels, EphysDataset.localReferenceProblems.
```

</details>

##### EphysDataset.probeOnChannels

```matlab
[P, info] = probeOnChannels(P, channelNumbers)
```

A probe with its sites matched to a recording's channels by hardware number.

Source: [pipeline/@EphysDataset/probeOnChannels.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/probeOnChannels.m)

<details><summary>Help text</summary>

```text
  [P, INFO] = EphysDataset.probeOnChannels(P, CHANNELNUMBERS) takes a
  Kilosort4 probe (the decoded .json, or its file) and the recording's
  0-based hardware channel numbers, one per channel in recording order
  (EphysDataset.ChannelNumbers), and returns the probe with its chanMap
  in the recording's .bin rows (0-based). A probe's chanMap values are
  the hardware channel numbers of a full recording, which, for a full
  recording, are its rows too: such a probe is returned as it is.

  A recording with channels disabled at acquisition (RHX lets a channel
  be switched off) holds fewer channels than the probe has sites, and its
  rows no longer match the chanMap values. When every hardware number is
  a chanMap value and they are not just 0..n-1, each site is matched to
  the row recording its hardware number: the sites of channels not
  recorded are left out, as excluded channels are (every per-site field:
  chanMap, xc, yc, kcoords and any other field with one value per site),
  and n_chan is the recording's channel count. Otherwise (hardware
  numbers outside the probe, or none) P is returned as it is.

  INFO has:
    remapped      true when the sites were matched by hardware number
    missing       [1 x m] the chanMap values (hardware numbers) of the
                  sites left out, ascending; empty when not remapped
    probeChannel  [1 x n] each recording channel's chanMap value in the
                  probe as given: its hardware number when remapped,
                  else its row - 1. Two recordings on one probe share a
                  channel where these agree
                  (EphysPipelineApp.saveLocalReference uses it).

  EphysDataset.recordedProbe calls it with a dataset's channels;
  loadAnalysisSource with the manifest's (metadata.channel_numbers).

  See also EphysDataset.recordedProbe, EphysDataset.channelLayout, writeProbeMap.
```

</details>

##### EphysDataset.processingManifest

```matlab
s = processingManifest(obj)
```

Manifest block: how each output was made (Processing).

<details><summary>Help text</summary>

```text
  Every record as its writer made it ([] for one not written
  yet), each that names a file with exists: whether its file
  (signals: every one of its files; sorting: its results
  folder) is there now.
```

</details>

##### EphysDataset.processingRecord

```matlab
r = processingRecord(fileKey, file, prov, options)
```

The head of a Processing record.

<details><summary>Help text</summary>

```text
  R = EphysDataset.processingRecord(FILEKEY, FILE, PROV, OPTIONS):
  FILE under FILEKEY ("file", "files" for a list, "results_dir"
  for a folder, or "" for none), created (now), run_id
  (PROV.runId: the pipeline run, "" outside one) and options:
  every setting the output was made with, as run (optionsRecord),
  and options_hash: the hash of those options (optionsHash), or
  PROV.optionsHash when the caller gives one - the pipeline
  gives the hash of the config options a step ran with
  (EphysPipeline.stepHash, "cfg-..."), which plan() compares with
  the config as it stands to tell a stale output from an up to
  date one.
  The writer adds what it worked out (the reference applied, the
  artifact periods erased, the inputs read, ...).
```

</details>

##### EphysDataset.readBehavior

```matlab
[trials, info, meta] = readBehavior(obj)
```

Load the trials of this dataset: its Epsych2 session, or its TDT epocs.

Source: [pipeline/@EphysDataset/readBehavior.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/readBehavior.m)

<details><summary>Help text</summary>

```text
  [TRIALS, INFO, META] = ds.readBehavior() is readEpsychSession on
  ds.BehaviorFile (set it directly, through the manifest, or with the
  pipeline's behavior step / the app's Project tab). Without a session,
  a TDT block whose TrialConfig.TrialLine is one of its epoc stores gives
  the trials (behaviorSource "epocs"): one per epoc of that store on the
  stream, in order, with a column per epoc store (the trial store's
  values, and each other store's value at the trial's onset, NaN when
  none is active; not "Tick"), in the same shapes as readEpsychSession:
  INFO.Source is "TDT epocs" and INFO.WriteParams lists the parameter
  columns; META.file is "" and META.responseCodeField "" (no response
  codes). Errors with EphysDataset:readBehavior:NoFile when there is
  neither.

  See also readEpsychSession, EphysDataset.behaviorSource,
  TDTReader.epocTrials, EphysDataset.behaviorStruct, matchEpsychSession.
```

</details>

##### EphysDataset.readChunkUV

```matlab
X = readChunkUV(obj, chunk, opts)
```

One streamPlan chunk as [nSamp x nChan] double microvolts.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `chunk` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Reference` | `(1,1) logical` | `true` |  |
| `Denoise` | `(1,:) logical` | `logical.empty(1, 0)` | `mustBeScalarOrEmpty` empty = Reference |

<details><summary>Help text</summary>

```text
  The local reference (ArtifactConfig.LocalReference, see
  applyLocalReference), then the reference of
  ArtifactConfig.Reference (CAR / CMR, see applyReference) are
  subtracted, so every streaming consumer - the .bin, artifact detection, noise
  levels, spike detection and the app's views - sees the
  referenced signal. While ArtifactConfig.ICA.Enabled is on, the
  ICA components ICARemove are taken out of the recording as
  stored first (applyICA), before both references.
  readChunkUV(CHUNK, Reference=false) returns it as recorded.
  Denoise (default: the value of Reference) takes the ICA
  projection on its own: Reference=false, Denoise=true is the
  denoised recording without any reference.
```

</details>

##### EphysDataset.readData

```matlab
data = readData(obj, opts)
```

The whole recording as the universal data struct.

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Files` | `(1,:) string` | `string.empty(1,0)` |  |
| `KeepChannels` | `(1,:) double` | `[]` | `mustBeInteger, mustBePositive` |
| `IncludeADC` | `(1,1) logical` | `false` |  |
| `IncludeAux` | `(1,1) logical` | `false` |  |
| `Concatenate` | `(1,1) logical` | `true` |  |
| `ProgressFcn` |  | `[]` |  |
| `Precision` | `(1,1) string` | `"double"` | `mustBeMember(opts.Precision, ["double", "single"])` |
| `LabelField` | `(1,1) string` | `""` |  |
| `LineNames` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  DATA = ds.readData(Name=Value) reads through the reader with
  Files, KeepChannels, IncludeADC, IncludeAux, Concatenate,
  ProgressFcn and Precision ("double"|"single"), then names the
  digital lines: LabelField ("custom" | "native", default
  TrialConfig.LabelField) picks each line's default name and
  LineNames ("native=name" entries, default TrialConfig.LineNames)
  overrides it (relabelEvents). The struct (amplifier in
  microvolts [nSamples x nChan], Fs, t, channel names, events keyed
  by the final line names, digInNames = those names, ...) is the
  same for every reader; see EphysReader for the field list.
```

</details>

##### EphysDataset.readDerivedEvents

```matlab
D = readDerivedEvents(obj, opts)
```

The derived events of this dataset's behavior file.

Source: [pipeline/@EphysDataset/readDerivedEvents.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/readDerivedEvents.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `File` |  | `""` |  |

<details><summary>Help text</summary>

```text
  D = ds.readDerivedEvents() returns behavior.derivedEvents of
  <outputFolder>/<Name>_behavior.mat (deriveEvents' D: name, line,
  conditions, combine, inDataset, intervals, ... one element per derived
  event), or an empty (1 x 0) D when there is no behavior file or it has
  none. The behavior step computes them (behaviorStruct); the extract
  (toMat, writeExtractEvents), the exports (every format) and the analysis
  (loadAnalysisSource) take them from there.

  Options
    File       the behavior file ("" = the default), or a behaviorStruct

  See also deriveEvents, EphysDataset.behaviorStruct,
  EphysDataset.writeExtractEvents.
```

</details>

##### EphysDataset.readManifest

```matlab
[m, why] = readManifest(file)
```

A dataset manifest decoded, or why it cannot be used.

<details><summary>Help text</summary>

```text
  [M, WHY] = EphysDataset.readManifest(FILE): WHY is "" when FILE
  holds a manifest of an accepted schema (ManifestSchemasAccepted)
  and M is its struct; else M is [] and WHY is "missing" (no
  FILE), "not valid JSON" or "unknown schema ""<schema>""".
```

</details>

##### EphysDataset.readPhyUnits

```matlab
[units, info] = readPhyUnits(resultsDir, opts)
```

Read sorted units from a Kilosort4 / phy results folder.

Source: [pipeline/@EphysDataset/readPhyUnits.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/readPhyUnits.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `resultsDir` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Groups` | `(1,:) string` | `string.empty(1,0)` |  |
| `IncludeNoise` | `(1,1) logical` | `false` |  |
| `Templates` | `(1,1) logical` | `true` |  |
| `FullTemplates` | `(1,1) logical` | `false` |  |
| `ChannelMap` | `(1,:) double` | `[]` |  |
| `ChannelNumbers` | `(1,:) double` | `double.empty(1,0)` |  |
| `ChannelNames` | `(1,:) string` | `string.empty(1,0)` |  |
| `FsFallback` | `(1,1) double` | `NaN` |  |
| `Identity` | `struct` | `struct([])` |  |

<details><summary>Help text</summary>

```text
  UNITS = EphysDataset.readPhyUnits(resultsDir) is the one canonical reader
  of phy-format sorter output (spike_times.npy, spike_clusters.npy, the
  cluster_*.tsv label tables, templates.npy, ...). It needs no EphysDataset;
  ds.readSortedUnits wraps it with the dataset's own defaults. The Review
  tab, ChronuxDataset.spikes, spikesToMat and the toolbox
  exporters all read through here, so they agree on labels, times and
  channels.

  RESULTSDIR may be the folder holding params.py, or a dataset / kilosort4
  run folder above it (see EphysDataset.resolvePhyDir).

  Options
  -------
    Groups        keep only clusters with these labels, e.g. ["good" "mua"]
                  ([] = all). Errors when no label table exists.
    IncludeNoise  keep clusters labeled "noise" (default false)
    Templates     read templates.npy for peak channel + waveform (default true)
    FullTemplates also return every unit's [nS x nChan] template (default false)
    ChannelMap    [1 x nChanSorted] 1-based RECORDING channel for each sorted
                  channel (overrides the mapping worked out from the run)
    ChannelNumbers  recording channel hardware numbers (0-based,
                  EphysDataset.ChannelNumbers) for the channelNumber column
    ChannelNames  recording channel native names ("A-000", "CH1", ...) for
                  the channelName column
    FsFallback    sample rate to use, with a warning, when params.py has no
                  sample_rate (default NaN = error instead; never 30 kHz)
    Identity      struct with subject, recordingStart, labelSuffix and
                  datasetKey (EphysDataset.unitIdentity) naming the recording;
                  default struct([]) = a bare folder, labels "<class><id>"

  UNITS is one scalar struct with column-aligned fields (one row per unit):
    unitId            cluster id (as in spike_clusters.npy)
    label             "<class><id>_<subject>_<yyMMdd>T<HHmm>", the id at least
                      3 digits, e.g. "su042_1255_260908T1039"; just
                      "<class><id>" without an Identity
    class             "su" (good) | "mua" | "noise" | "uns" (unsorted) |
                      "other" (any other phy label, with a warning)
    group             "good" | "mua" | "noise" | "unsorted" | other phy label
    notes             free text from cluster_notes.tsv ("" when none; see
                      EphysDataset.writeUnitNotes)
    subject           Identity.subject ("" without an Identity)
    recordingStart    Identity.recordingStart (NaT without an Identity)
    datasetKey        Identity.datasetKey ("" without an Identity)
    channel           1-based peak channel of the RECORDING (see channelMap)
    channelName       its native name, e.g. "A-012" ("" without ChannelNames)
    channelNumber     its hardware number (NaN without ChannelNumbers); not
                      the probe chanMap value, which is channel - 1 (the
                      .bin row)
    ksChannel         1-based peak channel among the SORTED channels
    shank             from channel_shanks.npy (0 when absent)
    peakX, peakY      site position of the peak channel, probe units (um),
                      from channel_positions.npy (NaN when absent)
    x, y              template center: site positions weighted by the
                      template's peak-to-peak amplitude, over the channels on
                      the peak channel's shank with at least 25% of the peak
                      amplitude (NaN without templates or positions)
    nSpikes
    samples           {nU x 1} 0-based int64 sample indices, sorted
    times             {nU x 1} seconds: samples / fs (recording-relative,
                      the same clock as readData's t)
    amplitude         cluster_Amplitude.tsv, else median amplitudes.npy
                      (Kilosort4's units, from the whitened data)
    contamPct         cluster_ContamPct.tsv (NaN when absent)
    templateWaveform  {nU x 1} [nS x 1] the unit's template on its peak
                      channel, in templateUnits (what the Review tab plots):
                      templates.npy, Kilosort4's mean of the unit's spikes
                      in the data it sorted (high-passed, referenced,
                      whitened; rebuilt from their PC features), unwhitened
                      with whitening_mat_inv.npy. Not a raw-spike average
                      (EphysDataset.readPhyWaveforms cuts the spikes)
    templateFull     [nS x nChanSorted x nU] the same on every sorted
                      channel (FullTemplates) else []
    templateTimeMs    [1 x nS] ms from the spike: 0 is the template
                      sample Kilosort4 puts on the spike time (nt0min in
                      settings.json, else floor(20*nS/61))
    templateUnits     what the template values are:
                      "uV"        unwhitened, and divided by the .bin's
                                  scale, its units per uV (bin_scale in the
                                  run's settings.json; runKilosort writes it)
                      "bin"       unwhitened, in the sorted .bin's units (no
                                  bin_scale)
                      "whitened"  as Kilosort4 stores them (no usable
                                  whitening_mat_inv.npy)
                      ""          no templates read
                      Unwhitened templates also undo Kilosort4's own scale
                      setting and invert_sign from settings.json.
  and per-run scalars: fs, resultsDir, groupSource ("phy" when phy wrote
  cluster_group.tsv, header "cluster_id<TAB>group"; "kilosort" for
  Kilosort's own call, which Kilosort4 also copies to cluster_group.tsv
  with the header "cluster_id<TAB>KSLabel"; "spikeinterface" for
  runSpikeInterface's good / mua call by the good-unit criteria,
  cluster_SILabel.tsv and its copy; "none"), curated (groupSource
  is "phy"), labelFile, durationSec (last spike), nChannelsSorted,
  channelMap ([nChanSorted x 1] 1-based recording channels),
  channelMapSource ("manual" | "channel_map.npy" | "identity"), readAt.

  INFO carries the per-spike arrays for plotting: spikeSamples,
  spikeClusters, spikeAmplitudes, spikeUnitIdx (row into UNITS, 0 when the
  cluster was dropped by the filters), chanShanks, chanPos.

  Error identifiers: EphysDataset:readPhyUnits:NoResultsDir, :NoOutput,
  :NoSampleRate, :Mismatch, :NoClusterLabels, :NoGroupMatch, :BadIdentity.
  Warning EphysDataset:readPhyUnits:OtherGroup names cluster labels that
  map to class "other".

  See also EphysDataset.readSortedUnits, EphysDataset.readPhyWaveforms,
  EphysDataset.resolvePhyDir, ChronuxDataset.spikes, readNPY.
```

</details>

##### EphysDataset.readPhyWaveforms

```matlab
[W, info] = readPhyWaveforms(resultsDir, samples, opts)
```

Spike waveforms cut from the data a Kilosort4 / phy sort read.

Source: [pipeline/@EphysDataset/readPhyWaveforms.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/readPhyWaveforms.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `resultsDir` | `(1,1) string` | *(required)* |  |
| `samples` |  | *(required)* | `mustBeNumeric` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Channels` | `(1,:) double` | `[]` |  |
| `MaxSpikes` | `(1,1) double` | `Inf` | `mustBePositive` |
| `Filter` | `(1,1) logical` | `true` |  |
| `DataFile` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  W = EphysDataset.readPhyWaveforms(resultsDir, samples) cuts one window
  per spike from the binary file the sort's params.py names (dat_path, the
  .bin runKilosort wrote) and prepares it the way Kilosort4 saw the data
  before whitening: the sorted channels (channel_map.npy), each window's
  channel means removed, the median across the sorted channels subtracted
  when Kilosort4 did (do_CAR in settings.json, on by default), and
  Kilosort4's zero-phase high-pass (a 3rd-order Butterworth at
  highpass_cutoff, 300 Hz by default). The waveforms are then comparable
  with the templates EphysDataset.readPhyUnits returns: the same channels,
  time axis and units.

  SAMPLES are spike_times.npy values: 0-based samples of the recording,
  such as units.samples{u} from readPhyUnits. Each window spans the
  template's samples, SAMPLES - nt0min + (0:nt-1) (nt and nt0min from
  settings.json, else templates.npy's length and Kilosort4's default
  floor(20*nt/61)), so W(:, c, k) lines up with units.templateTimeMs and
  with templateFull(:, c, u). Spikes whose window leaves the file are
  skipped (INFO.skipped). The high-pass runs over each window plus 10 ms
  on either side, which it settles within.

  RESULTSDIR may be the folder holding params.py, or a dataset / kilosort4
  run folder above it (see EphysDataset.resolvePhyDir). When the file
  dat_path names is not there (the output folder moved), a file of the same
  name in the results folder or one of its two parents is used.

  Options
  -------
    Channels   sorted channels to return, 1-based as units.ksChannel and
               the templates' channels (default all)
    MaxSpikes  read at most this many spikes, picked at random from the
               SAMPLES whose window fits the file, with a fixed seed, so
               the same call gives the same spikes (default Inf = all)
    Filter     apply the high-pass (default true)
    DataFile   binary file to read instead of dat_path

  W is [nt x nChannels x nSpikes], in INFO.units:
    "uV"        bin_scale (the .bin's units per uV) is in settings.json
                (runKilosort writes it)
    "bin"       the .bin's units (no bin_scale)
    "whitened"  dat_path is Kilosort4's preprocessed copy (params.py
                hp_filtered = True, temp_wh.dat) and it has no usable
                whitening_mat_inv.npy; with one, that copy is unwhitened
                into "uV" / "bin" as the templates are. The copy is used
                as it is (already filtered and referenced)

  INFO: samples (the spikes read, 0-based int64, in time order), skipped,
  channels (sorted channels of W), binRows (their 1-based rows of the data
  file), timeMs [1 x nt] (ms from the spike, as templateTimeMs), nt0min (W(nt0min+1,
  :, k) is the spike's sample), units, dataFile, fs, highpassHz (NaN when
  not filtered here), car (the median was subtracted here).

  Error identifiers: EphysDataset:readPhyWaveforms:NoResultsDir,
  :NoParams, :BadParams, :NoDataFile, :BadChannels.

  See also EphysDataset.readPhyUnits, EphysDataset.readSortedUnits,
  EphysDataset.runKilosort.
```

</details>

##### EphysDataset.readSortedUnits

```matlab
[units, info] = readSortedUnits(obj, opts)
```

Sorted units associated with this dataset.

Source: [pipeline/@EphysDataset/readSortedUnits.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/readSortedUnits.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `ResultsDir` | `(1,1) string` | `""` |  |
| `Groups` | `(1,:) string` | `string.empty(1,0)` |  |
| `IncludeNoise` | `(1,1) logical` | `false` |  |
| `Templates` | `(1,1) logical` | `true` |  |
| `FullTemplates` | `(1,1) logical` | `false` |  |
| `ChannelMap` | `(1,:) double` | `[]` |  |
| `FsFallback` | `(1,1) double` | `NaN` |  |
| `Quality` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  [UNITS, INFO] = ds.readSortedUnits() reads the Kilosort4 / phy output in
  ds.sortingResultsDir() (an explicit SortingDir, else the auto-discovered
  kilosortResultsDir) through EphysDataset.readPhyUnits, with the dataset's
  own defaults: the recording rate as the sample-rate fallback, its channel
  numbers and native names, and its unitIdentity, so every unit is
  labeled with the subject and recording start ("su042_1255_260908T1039")
  and carries datasetKey.
  The identity is checked first: a Name that does not match NamePattern
  throws EphysDataset:unitIdentity:* before any sorter output is read.

  Options: ResultsDir (override the folder), and every readPhyUnits option
  (Groups, IncludeNoise, Templates, FullTemplates, ChannelMap, FsFallback).
  Quality=true adds the quality metrics (EphysDataset.unitQuality:
  firingRate, isiViolationsRatio, presenceRatio, amplitudeCutoff, snr,
  drift...) as fields of UNITS, from the sort folder's cache when it is
  current.

  See also EphysDataset.readPhyUnits, EphysDataset.unitIdentity,
  EphysDataset.sortingResultsDir,
  EphysDataset.spikesToMat, ChronuxDataset.spikes.
```

</details>

##### EphysDataset.readUnitNotes

```matlab
[ids, notes, file] = readUnitNotes(resultsDir)
```

Per-unit notes saved next to a sort (cluster_notes.tsv).

Source: [pipeline/@EphysDataset/readUnitNotes.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/readUnitNotes.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `resultsDir` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  [IDS, NOTES, FILE] = EphysDataset.readUnitNotes(resultsDir) reads
  cluster_notes.tsv from the phy folder under RESULTSDIR (see
  resolvePhyDir): IDS [n x 1] cluster ids, NOTES [n x 1] string. Missing
  file or folder gives empty outputs. The file is phy's custom-label format
  (a header "cluster_id<TAB>notes", then one "<id><TAB><text>" row per
  cluster), so notes typed in phy (label field "notes") and on the Review
  tab (writeUnitNotes) are the same notes.

  See also EphysDataset.writeUnitNotes, EphysDataset.readPhyUnits.
```

</details>

##### EphysDataset.readWindowUV

```matlab
X = readWindowUV(obj, sampleOffset, nSamp, opts)
```

Bounded random-access read (readers that support it).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sampleOffset` | `(1,1) double` | *(required)* |  |
| `nSamp` | `(1,1) double` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Reference` | `(1,1) logical` | `true` |  |
| `Denoise` | `(1,:) logical` | `logical.empty(1, 0)` | `mustBeScalarOrEmpty` empty = Reference |

<details><summary>Help text</summary>

```text
  Denoised (applyICA) and referenced as readChunkUV is;
  Reference=false skips both, and Denoise (default: the value
  of Reference) sets the ICA projection on its own.
```

</details>

##### EphysDataset.recordDetection

```matlab
recordDetection(obj, settings, auto, ref, opts)
```

Note in Processing.artifacts how the automatic artifact detection ran.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `settings` | `(1,1) struct` | *(required)* |  |
| `auto` | `(:,2) double` | *(required)* |  |
| `ref` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `File` | `(1,1) string` | `""` |  |
| `Created` | `(1,1) string` | `string(datetime('now', 'Format', 'yyyy-MM-dd HH:mm:ss'))` |  |
| `RunId` | `(1,1) string` | `""` |  |
| `StartedAt` | `(1,1) datetime` | `NaT` |  |
| `Provenance` |  | `[]` |  |
| `Capture` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  ds.recordDetection(SETTINGS, AUTO, REF, Name=Value): SETTINGS
  the detector settings as run (detectionSettings, with any
  per-call overrides), AUTO the [k x 2] periods it found, REF
  the common reference the detection read through
  (referenceInfo). Options: File (the interval cache it is kept
  in, "" for none), Created (when it was found; default now),
  RunId (the pipeline run), StartedAt (when the detection
  started), Provenance (the writer's ephysProvenance) and
  Capture (false for a detection read back from its cache:
  no new file), for setProcessing. artifactIntervals calls it, and
  EphysPipeline.artifactIntervalsFor for a detection read
  from its cache.
```

</details>

##### EphysDataset.recordedProbe

```matlab
[P, info] = recordedProbe(obj, P)
```

The probe as this recording's channels sit on it: sites matched by hardware number.

Source: [pipeline/@EphysDataset/recordedProbe.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/recordedProbe.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `P` |  | *(required)* |  |

<details><summary>Help text</summary>

```text
  [P, INFO] = ds.recordedProbe(P) is EphysDataset.probeOnChannels(P,
  ds.ChannelNumbers): P (a Kilosort4 probe, decoded or its file) with its
  chanMap in this recording's .bin rows. A full recording gets P as it
  is; a recording with channels disabled at acquisition gets the sites
  of the channels it recorded, at their rows, the others left out. When
  the hardware numbers are not known (none, or not one per channel),
  P is returned as it is and INFO.probeChannel is 0..NumChannels-1.

  channelLayout, the Local reference window, the probe assignment's
  channel-count check and the sorters (runKilosort, runSpikeInterface: a
  derived <probe>_recorded.json in the run folder) use it.

  See also EphysDataset.probeOnChannels, EphysDataset.channelLayout.
```

</details>

##### EphysDataset.recordedSignalFiles

```matlab
files = recordedSignalFiles(files)
```

Signal files minus an _AUX file that was not written.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `files` | `(1,:) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  toMat writes <base>_AUX.mat only when the recording has aux
  (accelerometer) inputs, so a missing one is not a missing
  extract. FILES = EphysDataset.recordedSignalFiles(FILES) drops
  it; every other file is kept whether it exists or not.
```

</details>

##### EphysDataset.referenceChannels

```matlab
ch = referenceChannels(obj, opts)
```

The channels averaged into the common reference.

Source: [pipeline/@EphysDataset/referenceChannels.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/referenceChannels.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Exclude` | `(1,:) double` | `double.empty(1, 0)` |  |

<details><summary>Help text</summary>

```text
  CH = ds.referenceChannels() returns the 1-based amplifier channels (in
  recording order) the CAR / CMR is taken over: all NumChannels of them
  except excludedChannels (ExcludeChannels and, while ExcludeBadChannels
  is on, BadChannels) and ReferenceExclude (left
  out of the reference, see suggestReferenceExclude).

  CH = ds.referenceChannels(Exclude=CH2) also leaves the recording
  channels CH2 out (deriveSignals: the channels the Signals step lists as
  bad, which it replaces by interpolation).

  While ArtifactConfig.LocalReference is on, only the channels of
  LocalReferenceMap's groups count: the common reference is taken over
  the locally referenced channels, and a channel in no group (a site
  that is not connected, a channel off the probe), which keeps the
  recording's own reference, stays out of the average (it is still
  referenced).

  See also EphysDataset.applyReference.
```

</details>

##### EphysDataset.referenceInfo

```matlab
r = referenceInfo(obj)
```

The common reference the dataset's streamed reads subtract.

<details><summary>Help text</summary>

```text
  R = ds.referenceInfo(): mode ("none" | "car" | "cmr",
  ArtifactConfig.Reference) and channels (the 1-based channels
  it is taken over, referenceChannels; none for "none"). While
  ArtifactConfig.LocalReference is on, also
  local: the LocalReferenceMap subtracted first (absent while it
  is off, so the records of the other references stay as they
  were). What readChunkUV and readWindowUV subtract, so what
  toBin's .bin and spikesToMat's detections carry. While
  ArtifactConfig.ICA.Enabled is on, also ica: the ICA
  projection taken out before the references (icaRecord,
  with UR and AR, so the file alone rebuilds it); absent while
  it is off, so the records, the .bin's fingerprint and the
  caches made without it stay as they were.
```

</details>

##### EphysDataset.referenceMode

```matlab
mode = referenceMode(obj)
```

ArtifactConfig.Reference: "none" \| "car" \| "cmr".

##### EphysDataset.referenceRecord

```matlab
r = referenceRecord(ref)
```

A common reference as the manifest's processing block gives it.

<details><summary>Help text</summary>

```text
  R = EphysDataset.referenceRecord(REF), REF as referenceInfo or
  deriveSignals' INFO.reference: mode, channels as a compact
  list (formatChannelList) and signals when REF names them (the
  derived signals it was subtracted from). When REF has local (the local reference subtracted first,
  referenceInfo), local: its groups as localReferenceRecord
  gives them. When REF has ica (the ICA projection taken out
  first, icaRecord), ica: icaCompactRecord's (enabled, and
  while it is enabled method, key, remove and channels as
  compact lists; without UR and AR, which the outputs' own
  files keep).
```

</details>

##### EphysDataset.referenceTrace

```matlab
r = referenceTrace(obj, X, opts)
```

The common reference of [nSamples x nChan] data, per sample.

Source: [pipeline/@EphysDataset/referenceTrace.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/referenceTrace.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `X` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Exclude` | `(1,:) double` | `double.empty(1, 0)` |  |

<details><summary>Help text</summary>

```text
  R = ds.referenceTrace(X) returns the [nSamples x 1] reference that
  applyReference subtracts from every channel of X (all of the recording's
  amplifier channels, in recording order, microvolts), in X's class, as
  ArtifactConfig.Reference says: the mean ("car") or median ("cmr") across
  referenceChannels(). It is [] for "none" and for an empty X.
  deriveSignals computes it once and subtracts it from the signals that
  take it (referenceSignals) only.

  R = ds.referenceTrace(X, Exclude=CH) also leaves the recording channels
  CH out of the reference (referenceChannels(Exclude=CH)): deriveSignals
  leaves out the channels it replaces by interpolation.

  A reference channel beyond the columns of X is an error
  (EphysDataset:applyReference:BadChannels): X must hold all of the
  recording's amplifier channels, in recording order, as the channels
  would otherwise be dropped from the reference without a word.

  See also EphysDataset.applyReference, EphysDataset.referenceChannels.
```

</details>

##### EphysDataset.refreshMetadata

```matlab
refreshMetadata(obj)
```

Fill header metadata for the recording (no data read).

<details><summary>Help text</summary>

```text
  Re-scans the folder, then asks the reader for Fs, channel names,
  duration, the per-file summary (PerFile) and the jumps of the
  acquisition clock (Gaps: file, row, samples). Header-only: no
  amplifier data is read. A folder that holds the dataset's
  pipeline outputs but not its recording (see hasRecording)
  takes Fs, NumChannels, ChannelNames and Duration from them
  (metadataFromOutputs) instead.
```

</details>

##### EphysDataset.relabelEvents

```matlab
E = relabelEvents(E, labelField, lineNames)
```

Rename native-keyed digital-line events to their final names.

Source: [pipeline/@EphysDataset/relabelEvents.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/relabelEvents.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `E` | `(1,1) struct` | *(required)* |  |
| `labelField` | `(1,1) string` | `"custom"` | `mustBeMember(labelField, ["custom" "native"])` |
| `lineNames` | `(1,:) string` | `string.empty(1,0)` |  |

<details><summary>Help text</summary>

```text
  E = EphysDataset.relabelEvents(E, LABELFIELD, LINENAMES) takes a struct
  with events (one field per line, keyed by the line's native name, as
  every EphysReader returns them), digInNames (the custom names) and
  digInNativeNames (aligned), and returns it with:
    events              re-keyed by each line's final name
    digInNames          the final names, in line order
    digInNativeNames    unchanged
    digInDefaultNames   the name each line has without LINENAMES
  A line's final name is its LINENAMES entry ("native=name", native names
  matched without case, e.g. "TTL4=InTrial" or "DIGITAL-IN-04=InTrial")
  when there is one, else its custom name (LABELFIELD "custom") or native
  name ("native"). Formats without custom names (Open Ephys TTL lines)
  have custom = native. Two lines ending with the same name throw
  EphysDataset:relabelEvents:Duplicate; a LINENAMES entry whose native
  name is not a line of the recording is ignored.

  See also EphysDataset.parseLineNames, EphysDataset.readData,
  EphysDataset.digitalEvents.
```

</details>

##### EphysDataset.requireReader

```matlab
requireReader(obj, what)
```

##### EphysDataset.resolveFilterOptions

```matlab
[useFilter, fType, fCut, fOrd] = resolveFilterOptions(cfg, filt, fType, fCut, fOrd)
```

Per-call filter options falling back to a config.

<details><summary>Help text</summary>

```text
  Empty / "" / NaN inputs take the ArtifactConfig values, so a
  config with Filter=true is honored unless the caller overrides.
```

</details>

##### EphysDataset.resolvePhyDir

```matlab
p = resolvePhyDir(folder)
```

Folder that actually holds params.py under FOLDER.

<details><summary>Help text</summary>

```text
  Accepts the results folder itself, a kilosort4 run folder or a
  dataset output folder (Kilosort4 writes the phy output into
  kilosort4/ directly). Returns FOLDER unchanged when neither
  holds a params.py.
```

</details>

##### EphysDataset.runKilosort

```matlab
result = runKilosort(obj, opts)
```

Run Kilosort4 on the recording via system().

Source: [pipeline/@EphysDataset/runKilosort.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/runKilosort.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `PythonExe` | `(1,1) string` | `""` |  |
| `CondaEnv` | `(1,1) string` | `""` |  |
| `ProbeFile` | `(1,1) string` | `""` |  |
| `ExcludeChannels` | `(1,:) double` | `[]` |  |
| `BinFile` | `(1,1) string` | `""` |  |
| `ResultsDir` | `(1,1) string` | `""` |  |
| `NChanBin` | `(1,1) double` | `NaN` |  |
| `Fs` | `(1,1) double` | `NaN` |  |
| `ExtraSettings` | `(1,1) struct` | `struct()` |  |
| `ArtifactIntervals` | `double` | `NaN` |  |
| `DryRun` | `(1,1) logical` | `false` |  |
| `Wait` | `(1,1) logical` | `true` |  |
| `Device` | `(1,1) string` | `""` |  |
| `Launch` | `(1,1) logical` | `true` |  |
| `BinWritten` | `(1,1) logical` | `false` |  |
| `Provenance` |  | `[]` | ephysProvenance() of the run writing it ([] = made here) |

<details><summary>Help text</summary>

```text
  RESULT = ds.runKilosort() writes the recording to ds.BinFile (toBin,
  blanking the artifact intervals), writes a settings.json and a run_ks4.py
  into the results dir, then launches Kilosort4 by calling a configurable
  python/conda executable through SYSTEM (not MATLAB's pyenv).
  ds.ProbeFile must point to an existing Kilosort4 probe .json that
  Kilosort4 can read (probeMapProblems; a probe with problems is refused
  with EphysDataset:runKilosort:BadProbe before anything is written). This
  class never generates probe maps.

  The probe's chanMap indexes .bin rows (0-based). A recording with
  channels disabled at acquisition has fewer rows than the probe has
  sites: Kilosort4 then sorts with a derived <probe>_recorded.json in
  the run folder whose sites are matched to the rows by hardware number,
  the sites not recorded left out (EphysDataset.recordedProbe).

  RESULT = ds.runKilosort(opts) with name-value options:
    PythonExe      python executable path (default ds.PythonExe)
    CondaEnv       conda env name; when set, uses `conda run -n <env> ...`
    ProbeFile      KS4 probe .json (default ds.ProbeFile)
    ExcludeChannels (1,:) double  1-based channels to drop from sorting
                   (default ds.excludedChannels(): ExcludeChannels and, while
                   ArtifactConfig.ExcludeBadChannels is on, BadChannels,
                   settled first by prepareBadChannels). Excluded channels stay in the
                   .bin (n_chan_bin is unchanged) but are removed from the
                   probe's chanMap/xc/yc/kcoords via a derived probe written to
                   the run folder (result.runDir); the original probe .json
                   is never modified.
    BinFile        existing .bin to sort as is (default: write ds.BinFile
                   from the recording first)
    ArtifactIntervals [k x 2] seconds to blank when writing the .bin
                   ([] = none; default NaN = ds.artifactIntervals(): manual
                   + auto when enabled). Refused when they cover more than
                   EphysDataset.MaxSilencedFraction of the recording.
    ResultsDir     KS4 output dir (default OutputDir/kilosort4)
    NChanBin       n_chan_bin override (default from .bin JSON sidecar or NumChannels)
    Fs             sample rate override (default ds.Fs)
    ExtraSettings  scalar struct merged into settings.json. Its
                   shank_spacing (um, 0 = off) is not passed on as a
                   Kilosort4 setting: Kilosort4 sorts with a derived probe
                   <probe>_spaced.json in the run folder whose shanks
                   (kcoords groups, in order of their mean x) are that much
                   further apart along x; the probe .json is never
                   modified. settings.json records shank_spacing and the
                   unspaced probe as true_probe, and run_ks4.py puts its
                   positions back in channel_positions.npy and
                   spike_positions.npy once Kilosort4 finishes, so the
                   sorted output has the true layout.
    DryRun         (1,1) logical  write the run files + build the command,
                   do NOT spawn (default false). The files go to
                   <ResultsDir>\dryrun (result.runDir), never into ResultsDir
                   itself, so the settings.json and run_ks4.py of a run
                   already there (the record of how its results were made)
                   stay as they are. The dry run's settings.json still
                   names ResultsDir as results_dir, as the real run's would.
                   No .bin is written.
    Wait           (1,1) logical  block until Kilosort4 finishes (default true).
                   When false, the process is launched detached (background)
                   with stdout/stderr redirected to the log, and the call
                   returns immediately; result.status is then the launcher's
                   status, not the Kilosort4 exit code.
    Device         (1,1) string  torch device for the run ("cuda:1", "cpu";
                   default "" = Kilosort4's choice), see launchSorting
    Launch         (1,1) logical  start Kilosort4 (default true). false
                   writes every file (the .bin included) and returns;
                   ds.launchSorting(result) starts the run later
                   (EphysPipeline.runSorting waits for a free slot in
                   between).
    BinWritten     (1,1) logical  ds.BinFile was written for this run
                   already, by ds.writeSortBin (default false): it is
                   not written again (EphysDataset:runKilosort:BinMissing
                   when it is not there), and everything else is as
                   without it. EphysPipeline.runSorting writes the .bin
                   on a worker of the process pool that way, then
                   writes the run's files here.

  Writing the .bin (unless BinFile is given) is ds.writeSortBin: blanking
  that would erase more than EphysDataset.MaxSilencedFraction of the
  recording is refused (EphysDataset:runKilosort:MostlySilenced).

  Whether blocking or not, the generated run_ks4.py writes a small
  ks4_status.json (state "done" or "error") in the results dir on completion,
  and a background run also leaves an empty EphysDataset.SortExitMarker there
  once its process exits, so a caller can poll for completion of a
  background run (EphysDataset.sortRunState).

  The recording is referenced once: when the .bin carries a reference
  (ArtifactConfig.Reference "car" / "cmr", which toBin subtracts; for a
  BinFile given, the reference its sidecar records, whatever it is but
  "none"), settings.json sets do_CAR = false, so Kilosort4 does not
  subtract its own (the median across the probe's channels) on top of it,
  whatever ExtraSettings says. With Reference "none" Kilosort4's do_CAR is
  the one reference, as ExtraSettings leaves it (on by default).
  ds.Processing.sorting records which applies (bin_reference,
  own_reference) for the manifest's processing block; a dry run, or a
  run in a ResultsDir given (sortSweep's variants), records nothing.

  The record (result.processing) goes into ds.Processing.sorting only
  once the run is done (launchSorting, EphysDataset.settleSortRun): a run
  that fails records nothing.

  A sort lock (RunLock, <Name>_sort.lock.json in the output folder) is
  taken before the .bin is written, so a second session cannot write the
  same files (RunLock:Held); launchSorting gives it up when a blocking run
  ends, a background run's ends with the run. A .bin the dataset already
  has is kept when its sidecar says it is of this recording and these
  settings (toBin Reuse), so a second sort does not write it again.

  settings.json also records the .bin's scale, its units per uV
  (bin_scale: ds.Scale when this call writes the .bin, else the .bin's
  sidecar), which readPhyUnits needs to give the templates in uV.
  run_ks4.py does not pass it to Kilosort4.

  Python/conda exe and conda env resolve most-specific-first:
  per-call opts -> dataset property -> (manager default, when pushed down).

  RESULT struct: status, command, driverCommand, stdoutLog, scriptPath,
  settingsPath, resultsDir (where Kilosort4 writes its output), runDir
  (the folder holding settings.json and run_ks4.py: resultsDir, or
  resultsDir\dryrun for a dry run), binFile, probeFile (the probe
  Kilosort4 sorts with), trueProbeFile (the probe whose positions the
  output has: probeFile unless the shanks were spaced), shankSpacing (um
  added between shanks; 0 when none), excludeChannels,
  nExcludedChannels, dryRun, wait, statusFile, background, device,
  launched, previousDir (see launchSorting), processing (the record for
  Processing.sorting, [] for a dry run or a ResultsDir given).

  See also EphysDataset.launchSorting, EphysDataset.toBin, EPHYSPROJECT.
```

</details>

##### EphysDataset.runSpikeInterface

```matlab
result = runSpikeInterface(obj, opts)
```

Sort the recording with a SpikeInterface sorter via system().

Source: [pipeline/@EphysDataset/runSpikeInterface.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/runSpikeInterface.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Sorter` | `(1,1) string` | `""` |  |
| `Params` | `(1,1) string` | `""` |  |
| `Quality` | `(1,1) struct` | `unitQualityCriteria()` |  |
| `NJobs` | `(1,1) double` | `NaN` |  |
| `PythonExe` | `(1,1) string` | `""` |  |
| `CondaEnv` | `(1,1) string` | `""` |  |
| `ProbeFile` | `(1,1) string` | `""` |  |
| `ExcludeChannels` | `(1,:) double` | `[]` |  |
| `BinFile` | `(1,1) string` | `""` |  |
| `ResultsDir` | `(1,1) string` | `""` |  |
| `NChanBin` | `(1,1) double` | `NaN` |  |
| `Fs` | `(1,1) double` | `NaN` |  |
| `ArtifactIntervals` | `double` | `NaN` |  |
| `DryRun` | `(1,1) logical` | `false` |  |
| `Wait` | `(1,1) logical` | `true` |  |
| `Device` | `(1,1) string` | `""` |  |
| `Launch` | `(1,1) logical` | `true` |  |
| `BinWritten` | `(1,1) logical` | `false` |  |
| `Provenance` |  | `[]` | ephysProvenance() of the run writing it ([] = made here) |

<details><summary>Help text</summary>

```text
  RESULT = ds.runSpikeInterface(Sorter="spykingcircus2") is runKilosort
  for the sorters SpikeInterface runs (spikeinterface.run_sorter): it
  writes the same .bin (toBin: the artifact intervals blanked, the common
  reference applied once), then a settings.json, the sorter's parameters
  (si_params.json) and a copy of run_si.py into the run folder, and
  launches run_si.py with a configurable python/conda executable through
  SYSTEM (not MATLAB's pyenv). The Python needs spikeinterface (with
  probeinterface) and the sorter. ds.ProbeFile must point to a Kilosort4
  probe .json (probeMapProblems; refused with
  EphysDataset:runSpikeInterface:BadProbe before anything is written):
  run_si.py attaches it to the .bin, its chanMap indexing .bin rows, its
  kcoords the shanks (channel groups). A recording with channels disabled
  at acquisition is sorted with a derived <probe>_recorded.json, as in
  runKilosort (EphysDataset.recordedProbe).

  run_si.py writes phy files straight into the run folder, in the layout
  Kilosort4 leaves, so phy, readPhyUnits, the Review tab, the QC report
  and the exports read them as they read a Kilosort4 sort:
  channel_map.npy holds .bin rows, params.py names the .bin, templates.npy
  is dense and not whitened (whitening_mat_inv.npy is the identity) with
  the .bin's scale in settings.json (bin_scale), so templates come out in
  uV, and spike_positions.npy holds each spike's center of mass. The
  templates, amplitudes and quality metrics come from a 300 Hz high-pass
  of the .bin. Each unit is labeled "good" or "mua" by the good-unit
  criteria (Quality, unitQualityPass's rules, with SpikeInterface's quality
  metrics) in cluster_SILabel.tsv, copied to cluster_group.tsv with that
  header (phy's own copy says "group"), as Kilosort4 does with its
  cluster_KSLabel.tsv. The sorter's working folder (si_work) is deleted
  once the phy files are written.

  The recording is referenced once: when the .bin carries a reference
  (ArtifactConfig.Reference "car" / "cmr"; for a BinFile given, the
  reference its sidecar records, whatever it is but "none"), run_si.py
  keeps the sorter from adding its own: a do_CAR / car parameter is set false, and the
  common_reference call of SpikeInterface's internal sorters
  (spykingcircus2, tridesclous2, lupin, on 32 channels or more) leaves the
  recording as it is. With Reference "none" the sorter's own is the one.
  ds.Processing.sorting records which applies (bin_reference,
  own_reference) for the manifest's processing block; a dry run, or a
  run in a ResultsDir given, records nothing.

  The record (result.processing) goes into ds.Processing.sorting only
  once the run is done (launchSorting, EphysDataset.settleSortRun): a run
  that fails records nothing.

  A sort lock (RunLock, <Name>_sort.lock.json in the output folder) is
  taken before the .bin is written, so a second session cannot write the
  same files (RunLock:Held); launchSorting gives it up when a blocking run
  ends, a background run's ends with the run. A .bin the dataset already
  has is kept when its sidecar says it is of this recording and these
  settings (toBin Reuse), so a second sort does not write it again.

  RESULT = ds.runSpikeInterface(opts) with name-value options:
    Sorter         SpikeInterface sorter name (default ds.Sorter);
                   "kilosort4" is refused: runKilosort runs Kilosort4
    Params         the sorter's parameters as JSON text, an object
                   ("" = its defaults). run_si.py merges them over
                   SpikeInterface's defaults (nested objects key by key)
                   and drops, with a note in the log, top-level names the
                   sorter does not have. Written to si_params.json as
                   given. Text that is not a JSON object is refused with
                   EphysDataset:runSpikeInterface:BadParams.
    Quality        good-unit criteria for the labels (default
                   unitQualityCriteria())
    NJobs          worker processes SpikeInterface uses (default: the
                   computer's cores)
    PythonExe, CondaEnv, ProbeFile, ExcludeChannels, BinFile,
    ArtifactIntervals, NChanBin, Fs, DryRun, Wait, Device, Launch,
    BinWritten, Provenance  as for runKilosort; Device is passed on as --device
                   and not used by the SpikeInterface sorters run here
    ResultsDir     run folder (default ds.sortRunDir(Sorter):
                   <output folder>\si_<sorter>)

  run_si.py writes si_status.json (state "done" with num_units and
  num_good, or "error") in the run folder, its output goes to si_run.log,
  and a background run is started through si_launch.cmd and leaves
  EphysDataset.SortExitMarker on exit, so launchSorting, sortRunState,
  stopSortRun and the app follow it as they follow a Kilosort4 run.

  RESULT has the fields of runKilosort's (sorter is the SpikeInterface
  sorter; trueProbeFile is probeFile and shankSpacing 0).

  See also EphysDataset.runKilosort, EphysDataset.launchSorting,
  EphysDataset.spikeInterfaceSorters, EphysDataset.sortRunDir.
```

</details>

##### EphysDataset.saveAtomically

```matlab
saveAtomically(outFile, S, matVersion)
```

save() the fields of S to a temp file, verify, rename.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `outFile` | `(1,1) string` | *(required)* |  |
| `S` | `(1,1) struct` | *(required)* |  |
| `matVersion` | `(1,1) string` | `"-v7.3"` | `mustBeMember(matVersion, ["-v7.3", "-v7"])` |

<details><summary>Help text</summary>

```text
  EphysDataset.saveAtomically(file, S, "-v7.3") writes
  "~<name>.partial.mat" next to FILE and renames it into place only
  after save() finished without warnings and every field of S is
  confirmed present, so a failed or canceled run never leaves a
  complete-looking file behind. (save() reports a variable it could
  not store, e.g. over 2 GB with -v7, as a warning and omits it;
  that is treated as a failure here.) Shared by toMat, spikesToMat
  and the exporters (export<Format>).
```

</details>

##### EphysDataset.setArtifactAdjustment

```matlab
setArtifactAdjustment(obj, detected, bounds)
```

Move a detected artifact's bounds by hand, or put them back.

Source: [pipeline/@EphysDataset/setArtifactAdjustment.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/setArtifactAdjustment.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `detected` | `(1,2) double` | *(required)* | `mustBeFinite` |
| `bounds` | `double` | `[]` | `mustBeFinite` |

<details><summary>Help text</summary>

```text
  ds.setArtifactAdjustment(DETECTED, BOUNDS) records that the detected
  artifact DETECTED ([tStart tEnd) in recording-relative seconds, as the
  detector found it: a row of analyzeArtifacts' intervals) is
  [BOUNDS(1) BOUNDS(2)) instead, wherever the automatic detection applies
  (adjustArtifacts). It replaces an earlier adjustment of that artifact.
  The bounds are put on the sample grid and inside the recording, and
  must keep at least one sample. BOUNDS on the same samples as DETECTED,
  or [] (the default), puts the artifact back as detected.

  The caller saves the manifest (writeManifest), as for ManualArtifacts.

  See also EphysDataset.adjustArtifacts, EphysDataset.ArtifactAdjustments.
```

</details>

##### EphysDataset.setProcessing

```matlab
r = setProcessing(obj, kind, r, opts)
```

Keep R as the record of how output KIND was made (Processing.(KIND)).

Source: [pipeline/@EphysDataset/setProcessing.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/setProcessing.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `kind` | `(1,1) string` | *(required)* | `mustBeMember(kind, ["artifacts" "bin" "sorting" "signals" "spikes" "behavior" "nwb"])` |
| `r` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `StartedAt` | `(1,1) datetime` | `NaT` |  |
| `Outputs` |  | `[]` |  |
| `Inputs` |  | `[]` |  |
| `Provenance` |  | `[]` |  |
| `Capture` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  R = ds.setProcessing(KIND, R, Name=Value) is how every writer stores its
  record (toBin, toMat, spikesToMat, behaviorToMat, exportNWB, the
  artifact detection, a sort once it is done). KIND is a field of
  Processing: artifacts, bin, sorting, signals, spikes, behavior or nwb.
  Before R takes the place of the earlier record, LabCapture.processing
  stamps it (event_id, created_at, started_at, performer, code_version)
  and lists the files it wrote (outputs: path, bytes, mtime,
  artifact_id, sha256 when known); when the lab database is turned on
  here, it also writes the record to the outbox for the database
  (labclient.Outbox). That never stops the writer: a failure there is a warning
  (EphysDataset:setProcessing:Capture) and the record is kept as the
  writer made it.

  A record that is already Processing.(KIND) (the same event_id) is kept
  as it is, and nothing is captured twice.

  Options
    StartedAt   when the step started (datetime; unzoned is read in the
                lab's time zone)
    Outputs     the files written (default: the record's file, files or
                the files of its results folder)
    Inputs      the files read (default: by KIND, LabCapture)
    Provenance  the writer's ephysProvenance (code and machine)
    Capture     false: stamp the record but write nothing to the outbox
                (a record of files written earlier, e.g. a detection read
                back from its cache)

  See also LabCapture, labclient.Outbox, EphysDataset.processingRecord.
```

</details>

##### EphysDataset.setTrialPairing

```matlab
[file, saved] = setTrialPairing(obj, P, status, opts)
```

Record (or approve) a trial pairing in the manifest.

Source: [pipeline/@EphysDataset/setTrialPairing.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/setTrialPairing.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `P` |  | *(required)* |  |
| `status` | `(1,1) string` | `"unreviewed"` | `mustBeMember(status, ["unreviewed" "approved"])` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Auto` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  ds.setTrialPairing(P) records the cuts of P (pairTrials: trials and
  trial-line intervals dropped from the start or the end, and single
  intervals dropped from the middle, dropIntervals) as "unreviewed";
  ds.setTrialPairing(P, "approved") marks it reviewed. The record
  (TrialPairing) is written to the manifest under behavior.pairing, and
  later pairTrials calls reuse it while the session and the trial-line
  intervals match its fingerprint. ds.setTrialPairing([]) clears it.
  The manifest holds this call's record even when another session saved
  a different pairing since this object last read or wrote it; that
  session's other edits stay (writeManifest).

  An existing <outputFolder>/<Name>_behavior.mat is rewritten with P
  (behaviorToMat) unless it already carries this record (status, cuts,
  drops, fingerprint; read from the file's small pairing variable, not the
  trials), so the status the analysis and the exports read from that
  file follows every approval, automatic ones included. No behavior file
  is created here. FILE is the behavior file rewritten, "" when there was
  none to rewrite; a failed rewrite warns
  (EphysDataset:setTrialPairing:BehaviorFile) and returns "".

  [FILE, SAVED] = ds.setTrialPairing(...) also says whether the manifest
  was written (writeManifest): when it was not, the record holds only in
  this dataset object, and writeManifest has warned why.

  Options
    Auto   false (default): true records an approval as automatic
           (auto_approved; see autoApproveTrialPairing)

  See also EphysDataset.pairTrials, EphysDataset.autoApproveTrialPairing,
  EphysDataset.behaviorToMat, pairEpsychTrials.
```

</details>

##### EphysDataset.setVariables

```matlab
added = setVariables(obj, s, opts)
```

Make S the dataset's variables, logging each change in VariableHistory.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `s` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Renamed` | `string` | `strings(0, 2)` |  |

<details><summary>Help text</summary>

```text
  ADDED = ds.setVariables(S) takes the whole new set S (a
  struct of entries, DatasetVariables.entry; struct() for
  none): a name not there before is "created", one whose
  label, value, units or description changed "updated", one
  missing from S "removed" (DatasetVariables.update), each
  with the time and the user. Renamed= ([k x 2] string: old
  name, new name) logs a rename instead of a removal and a
  creation. ADDED holds the history rows added (none when
  nothing changed). The manifest is not written: call
  writeManifest (writeManifestVariables does both). S is
  checked whole first, and an error changes nothing.
```

</details>

##### EphysDataset.signalFiles

```matlab
files = signalFiles(file, types)
```

Per-signal-type file names derived from one base file.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |
| `types` | `(1,:) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  FILES = EphysDataset.signalFiles("D:\out\rec_extract.mat", ["LFP" "MUA"])
  returns ["D:\out\rec_extract_LFP.mat" "D:\out\rec_extract_MUA.mat"],
  the names toMat(SeparateFiles=true) writes.
```

</details>

##### EphysDataset.silencedFraction

```matlab
[share, covered] = silencedFraction(iv, duration)
```

Share of a recording covered by artifact intervals.

<details><summary>Help text</summary>

```text
  [SHARE, COVERED] = EphysDataset.silencedFraction(IV, DURATION)
  clips the [k x 2] second intervals IV to [0 DURATION] and
  returns the covered seconds of their union and that as a share
  of DURATION (NaN when DURATION is unknown).
```

</details>

##### EphysDataset.sorterLabel

```matlab
label = sorterLabel(sorter)
```

How the logs name a sorter: "Kilosort4", or

<details><summary>Help text</summary>

```text
  "<sorter> (SpikeInterface)".
```

</details>

##### EphysDataset.sorterOfRunDir

```matlab
sorter = sorterOfRunDir(folder)
```

The sorter of a run folder by its name: "&lt;sorter&gt;"

<details><summary>Help text</summary>

```text
  for si_<sorter> (sortRunDir), else "kilosort4".
```

</details>

##### EphysDataset.sorterParamsProblem

```matlab
msg = sorterParamsProblem(text)
```

Why TEXT is not a SpikeInterface sorter's

<details><summary>Help text</summary>

```text
  parameters ("" when it is: blank, or a JSON object). NaN and
  Infinity, which Python's json reads, are accepted.
```

</details>

##### EphysDataset.sortingMissing

```matlab
tf = sortingMissing(obj)
```

True when the hand-picked SortingDir holds no sorted output now.

<details><summary>Help text</summary>

```text
  The association is kept (e.g. a phy-curated copy on a disk
  that is not connected): the steps that read sorted units
  report the missing folder instead of using another sort.
```

</details>

##### EphysDataset.sortingResultsDir

```matlab
p = sortingResultsDir(obj)
```

Folder holding the sorted units for this dataset.

<details><summary>Help text</summary>

```text
  Returns SortingDir when it is set (an explicit association, e.g.
  a phy-curated copy or results sorted on another machine), else
  the auto-discovered sortRunDir() of the dataset's Sorter (its
  kilosort4 folder, or si_<sorter>). Every consumer of
  sorted output (Review tab, phy launch, readSortedUnits,
  ChronuxDataset.spikes) goes through this accessor. A SortingDir
  that is not there is still returned (see sortingMissing).
```

</details>

##### EphysDataset.sortingStruct

```matlab
s = sortingStruct(obj)
```

Manifest block describing the sorted-output association.

<details><summary>Help text</summary>

```text
  results_dir  SortingDir when set (as recorded, even while it is
               not there), else the Sorter's run folder
               (sortRunDir: kilosort4, or si_<sorter>) once it holds
               params.py ("" before)
  source       "manual" when SortingDir is set, else "auto"
  exists       true when results_dir holds params.py
  curated      true when phy saved the unit labels there
               (EphysDataset.phyCurated)
  num_units    rows of the label table (NaN when none)
  updated      modification time of spike_clusters.npy ("" if none)
```

</details>

##### EphysDataset.sortRunDir

```matlab
p = sortRunDir(obj, sorter)
```

Run folder of a sorter: where its run files and phy output go.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sorter` | `(1,1) string` | `obj.Sorter` |  |

<details><summary>Help text</summary>

```text
  P = ds.sortRunDir() is the folder of the dataset's Sorter,
  P = ds.sortRunDir(SORTER) that of SORTER: kilosortDir() for
  "kilosort4", else outputFolder/si_<sorter> (runSpikeInterface).
```

</details>

##### EphysDataset.sortRunProcesses

```matlab
n = sortRunProcesses(statusFiles)
```

How many processes each background Kilosort4 run has going.

Source: [pipeline/@EphysDataset/sortRunProcesses.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/sortRunProcesses.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `statusFiles` | `(1,:) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  N = EphysDataset.sortRunProcesses(STATUSFILES) counts, for the run
  whose ks4_status.json is STATUSFILES(k), the processes whose command
  line names the run folder's driver (<run folder>\run_ks4.py: the
  cmd.exe that ks4_launch.cmd runs the command in, conda, Python), the
  ones stopSortRun would end. One search covers every run (Win32_Process
  through PowerShell on Windows, pgrep elsewhere). N(k) is 0 for a run
  with no process left, and NaN where the search failed.

  A background run leaves its exit marker once its launcher ends, so
  sortRunState reports it "running" until then. A launcher that never
  ends, as when the computer restarts under a run, leaves no marker: such
  a run still reads "running" and has 0 processes here. The app does not
  follow such a run again when it next opens (followKeptKSRuns).

  See also EphysDataset.stopSortRun, EphysDataset.sortRunState.
```

</details>

##### EphysDataset.sortRunState

```matlab
[state, message] = sortRunState(statusFile)
```

How a background Kilosort4 run stands.

<details><summary>Help text</summary>

```text
  [STATE, MESSAGE] = EphysDataset.sortRunState(STATUSFILE) reads
  the ks4_status.json that runKilosort
  drivers write when they finish: STATE is its "done" or
  "error" ("canceled" for a run ended by stopSortRun), and
  "running" while there is none yet (or it is caught
  mid-write). A run whose process has exited (the
  SortExitMarker beside the status file) without writing a
  status is an "error". MESSAGE is the driver's error
  message, or why the run counts as failed ("" otherwise).
```

</details>

##### EphysDataset.spikeInterfaceSorters

```matlab
[sorters, info] = spikeInterfaceSorters(opts)
```

The SpikeInterface sorters installed in a Python.

Source: [pipeline/@EphysDataset/spikeInterfaceSorters.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/spikeInterfaceSorters.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `PythonExe` | `(1,1) string` | `""` |  |
| `CondaEnv` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  [SORTERS, INFO] = EphysDataset.spikeInterfaceSorters(PythonExe=..., CondaEnv=...)
  runs si_sorters.py (next to this file) with that Python through SYSTEM
  and returns one element per installed sorter
  (spikeinterface.sorters.installed_sorters), in name order:
    name          "spykingcircus2", ...
    version       the sorter's version ("" when SpikeInterface cannot say)
    params        its default parameters as indented JSON text, as
                  SpikeInterface gives them (nested objects and nulls kept)
    descriptions  table Parameter / Default (JSON text) / Description,
                  one row per top-level parameter
  INFO has spikeinterface (its version), python and when (datetime).
  "kilosort4" is listed when installed; the pipeline runs Kilosort4
  itself (runKilosort), so the Sorting tab leaves it out.

  Throws EphysDataset:spikeInterfaceSorters:Failed with Python's output
  when the script does not run (no Python, no spikeinterface).

  See also EphysDataset.runSpikeInterface.
```

</details>

##### EphysDataset.spikesToMat

```matlab
out = spikesToMat(obj, opts)
```

Threshold-detect spikes over this recording and save a .mat.

Source: [pipeline/@EphysDataset/spikesToMat.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/spikesToMat.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `File` | `(1,1) string` | `""` |  |
| `DetectOptions` | `(1,1) struct` | `struct()` |  |
| `Channels` | `(1,:) double` | `[]` | `mustBeInteger, mustBePositive` |
| `ProbeFile` | `(1,1) string` | `""` |  |
| `ArtifactMode` | `(1,1) string` | `"erase"` | `mustBeMember(opts.ArtifactMode, ["reject","erase","none"])` |
| `ArtifactIntervals` | `double` | `NaN` |  |
| `MatVersion` | `(1,1) string` | `"-v7.3"` | `mustBeMember(opts.MatVersion, ["-v7.3", "-v7"])` |
| `Overwrite` | `(1,1) logical` | `false` |  |
| `ProgressFcn` |  | `[]` |  |
| `Provenance` |  | `[]` | ephysProvenance() of the run writing it ([] = made here) |

<details><summary>Help text</summary>

```text
  OUT = ds.spikesToMat(Name=Value) writes one MAT-file per dataset holding
  voltage-threshold detections over the whole recording, made with
  EphysDataset.detectSpikes (one entry per channel), with the artifact
  periods erased first or the events inside them removed (ArtifactMode).
  Sorted units are not part of it: they stay in the sorting folder, read
  with EphysDataset.readSortedUnits.
  The recording files are only read. The file is written atomically (see
  EphysDataset.saveAtomically), so a failed or canceled run never leaves a
  complete-looking file behind.

  Variables in the file
  ---------------------
    detected    struct: ts {1 x nChan} spike times (s, (index-1)/Fs,
                recording-relative, double), wf {1 x nChan} [nSpikes x nWin]
                uV (single) or [] when waveforms were not requested, info
                (detectSpikes' info, filtered to the kept events; its
                index is int32 - the 1-based sample of each event, double
                for a recording of 2^31 samples or more - and its
                amplitude double; info.chunkThreshold keeps each chunk's
                threshold, noise and rate over time), channels (1-based
                recording channels, in order), channelNames, reference
                (the common reference detection ran on, as
                EphysDataset.referenceInfo gives it: mode, channels,
                and ica, the ICA projection
                taken out first, while ArtifactConfig.ICA is on) and
                detection (the options
                used, artifactMode, the artifact intervals applied and
                nRejectedArtifact per channel; with "erase" info.artifacts
                says how many samples were erased; coincidence: the
                Coincidence asked for, the probe file the sites came from
                and a note when it could not run). info.coincidence says
                what ran and found; with "tag", info.eventId and
                info.primary number each event
    conversion  provenance (tool, created, dataset, tags, variables,
               variableInfo, sourceFolder, ...)

  ds.Processing.spikes records how the detections were made (every option
  as run, the reference, the channels, the artifact handling) for the
  manifest's processing block.

  Options
  -------
    File              target path (default <outputFolder>/<Name>_spikes.mat)
    DetectOptions     struct of detectSpikes options (Filter, Band,
                      ThresholdMethod, Threshold, ThresholdScope,
                      Waveforms, WindowMs, MaxChunkSamples, UseParallel,
                      MaxWorkers, Coincidence, ...). Do not include Fs,
                      ChannelOrder, ProgressFcn or SitePositions here.
                      detected.info.thresholdScope says whether the
                      thresholds are per chunk or recording-wide.
    Channels          1-based recording channels to detect on, in order
                      ([] = all)
    ProbeFile         the probe the sites of DetectOptions.Coincidence
                      come from ("" = ds.ProbeFile; EphysPipeline.probeFor
                      resolves a dataset's own, a rule's or the default
                      probe). With no readable probe, coincident events
                      are kept as detected, with a warning
                      (EphysDataset:spikesToMat:NoProbe) and a note in
                      detected.detection.coincidence. A channel off the
                      probe has no neighbors.
    ArtifactMode      what detection does with the artifact periods
                      (ArtifactIntervals, else ds.artifactIntervals():
                      manual periods always, the automatic detector when
                      ds.ArtifactConfig.Enabled):
                        "erase"  (default) erase the periods before
                                 detection (detectSpikes' ArtifactIntervals:
                                 NaN, left out of the thresholds, a line for
                                 the band-pass), so detection runs on the
                                 cleaned recording: no event lies inside a
                                 period and no artifact rings into the
                                 samples around it (the band-pass of an
                                 unerased artifact crosses threshold for
                                 milliseconds on either side of it)
                        "reject" detect on the recording as read, then drop
                                 the events inside a period (detectSpikes'
                                 RejectIntervals, before the coincident
                                 copies are found, so an artifact never
                                 claims a neighbor's spike as its copy)
                        "none"   ignore them
    ArtifactIntervals [k x 2] seconds to use instead of ds.artifactIntervals()
                      ([] = none; default NaN = ds.artifactIntervals())
    MatVersion        "-v7.3" (default) | "-v7"
    Overwrite         false (default): error if File already exists
    ProgressFcn       ProgressFcn(nDone, nTotal, message); may throw to abort

  OUT: file, bytes, seconds, nChannels, nDetected (per channel),
  nRejectedArtifact (per channel), coincidence (the mode that ran),
  nCoincident (per channel: copies removed, or tagged), coincidenceNote
  (why the Coincidence asked for did not run; "" when it did), matVersion.

  See also EphysDataset.detectSpikes, EphysDataset.readSortedUnits,
  EphysDataset.artifactIntervals, EphysDataset.toMat.
```

</details>

##### EphysDataset.stopSortRun

```matlab
[stopped, message] = stopSortRun(statusFile)
```

Stop a background Kilosort4 run that is going.

Source: [pipeline/@EphysDataset/stopSortRun.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/stopSortRun.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `statusFile` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  [STOPPED, MESSAGE] = EphysDataset.stopSortRun(STATUSFILE) ends the run
  whose ks4_status.json is STATUSFILE (a launchSorting result's
  statusFile, or a LaunchedRuns element's). First ks4_status.json is
  written as {"state": "canceled", "message": "stopped by the user"}, so
  sortRunState reports "canceled" from then on and the run's slot frees.
  Then every process whose command line names the run folder's driver
  (<run folder>\run_ks4.py: the cmd.exe that ks4_launch.cmd runs the
  command in, conda, Python) is ended with its child processes (taskkill
  /T on Windows, pkill elsewhere); ks4_launch.cmd itself goes on to write
  the exit marker and ends, and the SortExitMarker is written here all
  the same. Whatever
  Kilosort4 had written so far stays in the run folder.

  STOPPED is false, and nothing is touched, when the run is not running
  (sortRunState: it has finished, failed or was stopped). MESSAGE says
  how many processes were ended ("" when STOPPED is false). A run whose
  processes are already gone (say, after a reboot) is marked canceled
  all the same.

  Only background runs can be stopped this way: MATLAB itself waits for
  a blocking run.

  See also EphysDataset.sortRunState, EphysDataset.launchSorting.
```

</details>

##### EphysDataset.streamPlan

```matlab
plan = streamPlan(obj, opts)
```

Reader-agnostic list of streaming chunks (see EphysReader).

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Files` | `(1,:) string` | `string.empty(1,0)` |  |
| `MaxChunkSamples` | `(1,1) double` | `NaN` |  |

<details><summary>Help text</summary>

```text
  Each element (kind, name, file, sampleOffset, nSamples) is read
  with readChunkUV, so every streaming caller (toBin, artifacts,
  detectSpikes, the Visualize tab) shares one loop.
```

</details>

##### EphysDataset.suggestReferenceExclude

```matlab
[bad, info] = suggestReferenceExclude(obj, opts)
```

Channels to leave out of the common reference.

Source: [pipeline/@EphysDataset/suggestReferenceExclude.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/suggestReferenceExclude.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Low` | `(1,1) double` | `NaN` |  |
| `High` | `(1,1) double` | `NaN` |  |
| `CutoffHz` | `(1,1) double` | `NaN` |  |
| `MaxChunks` | `(1,1) double` | `8` | `mustBePositive` |
| `Excluded` | `(1,:) double` | `NaN` |  |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  [BAD, INFO] = ds.suggestReferenceExclude() applies the rule of Ludwig et
  al. (2009, J Neurophysiol 101:1679): a channel is "good" for the common
  average when its noise floor lies between ReferenceBadLow (0.3) and
  ReferenceBadHigh (2) times the typical noise floor across the channels.
  Channels outside that band - dead or shorted sites below it, broken or
  high-impedance sites (typically 3-6x) above it - are returned in BAD
  (1-based, recording order). ExcludeChannels are already left out of the
  reference, so they are neither suggested nor counted in the level, and
  so are BadChannels while ArtifactConfig.ExcludeBadChannels is on
  (excludedChannels).

  The typical noise floor is the MEDIAN across the channels, not the
  paper's mean: a few floating channels at 25x the others would pull a mean
  up so far that every good channel fell below the lower bound and all of
  them were suggested.

  The noise floor is the robust SD (1.4826 x MAD) of the unreferenced
  signal above the spike-band cut-off, which spikes and artifacts barely
  move - the paper's SD after removing the threshold crossings. It is
  measured on a sample of the recording (MaxChunks chunks spread evenly
  over it), which is enough for a per-channel level.

  Nothing is changed: set ReferenceExclude (and ReferenceExcludeSource)
  to use the suggestion. prepareReference does that for a dataset whose
  list was never set.

  Options
  -------
    Low        (1,1) double  lower bound, x median (default ArtifactConfig.ReferenceBadLow)
    High       (1,1) double  upper bound, x median (default ArtifactConfig.ReferenceBadHigh)
    CutoffHz   (1,1) double  high-pass the level is measured above
               (default ArtifactConfig.NoiseBandHz, 300 Hz when that is 0)
    MaxChunks  (1,1) double  chunks read (default 8; Inf = the whole recording)
    Excluded   (1,:) double  channels already out: neither suggested nor
               counted (default NaN = excludedChannels(); prepareBadChannels
               passes ExcludeChannels alone)
    ProgressFcn function handle  ProgressFcn(i, nChunks, chunkName)

  INFO: sigma [1 x nChan] noise floor (uV, NaN for the Excluded channels),
  ratio [1 x nChan] sigma / medianSigma, medianSigma, low, high, cutoffHz,
  bad, excluded (the Excluded channels), channelNames, nChunks, summary (one line).

  See also EphysDataset.applyReference, EphysDataset.noiseLevels.
```

</details>

##### EphysDataset.supportsRandomAccess

```matlab
tf = supportsRandomAccess(obj)
```

True when readWindowUV works for this recording.

##### EphysDataset.toBin

```matlab
info = toBin(obj, opts)
```

Stream the recording to a Kilosort4 int16 .bin file, one file in RAM.

Source: [pipeline/@EphysDataset/toBin.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/toBin.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Files` | `(1,:) string` | `string.empty(1,0)` |  |
| `ChannelOrder` | `(1,:) double` | `[]` | `mustBeInteger, mustBePositive` |
| `Scale` | `(1,1) double` | `NaN` |  |
| `Offset` | `(1,1) double` | `0` | `mustBeFinite` |
| `Dtype` | `(1,1) string` | `""` |  |
| `Filter` | `(1,1) logical` | `false` |  |
| `FilterType` | `(1,1) string` | `"highpass"` | `mustBeMember(opts.FilterType, ["highpass","lowpass","bandpass"])` |
| `FilterCutoff` | `(1,:) double` | `300` | `mustBePositive` |
| `FilterOrder` | `(1,1) double` | `4` | `mustBeInteger, mustBePositive` |
| `FilterEdgeMode` | `(1,1) string` | `"independent"` | `mustBeMember(opts.FilterEdgeMode, ["independent","overlap"])` |
| `OverlapSamples` | `(1,1) double` | `0` | `mustBeInteger, mustBeNonnegative` |
| `Blank` | `(1,1) logical` | `false` |  |
| `ArtifactMethod` | `(1,1) string` | `""` |  |
| `ArtifactThreshold` | `(1,1) double` | `NaN` |  |
| `ArtifactRmsWindowMs` | `(1,1) double` | `NaN` |  |
| `ArtifactMergeGapMs` | `(1,1) double` | `NaN` |  |
| `ArtifactMinChannels` | `(1,1) double` | `NaN` |  |
| `ArtifactPadMs` | `(1,1) double` | `NaN` |  |
| `ArtifactFill` | `(1,1) string` | `""` | `mustBeMember(opts.ArtifactFill, ["","noise","zero"])` |
| `NoiseBandHz` | `(1,1) double` | `NaN` |  |
| `NoiseSeed` | `(1,1) double` | `NaN` |  |
| `NoiseLevels` | `struct` | `struct([])` |  |
| `WriteMeta` | `(1,1) logical` | `true` |  |
| `BinFile` | `(1,1) string` | `""` |  |
| `Reuse` | `(1,1) logical` | `false` |  |
| `ArtifactIntervals` | `double` | `NaN` |  |
| `Provenance` |  | `[]` | ephysProvenance() of the run writing it ([] = made here) |

<details><summary>Help text</summary>

```text
  INFO = ds.toBin() writes raw broadband data, scaled to int16, to ds.BinFile
  in the layout Kilosort4 expects (no header, little-endian, channel index
  varying fastest on disk). Only one chunk of the reader's streamPlan (a
  traditional *.rhd file, or a bounded sample window) is held in memory at
  a time: each is read, optionally filtered/blanked, scaled, cast to int16,
  and appended to the open binary file before the next one is read.

  By default the broadband signal is written unfiltered (Kilosort4 filters and
  whitens internally). The scale 1/0.195 restores the native ADC int16
  resolution (0.195 uV per count, Intan and Open Ephys headstages) from the
  microvolt values the reader produces, mirroring
  MATRIX2KILOSORT so that the streamed file is byte-identical to the in-memory
  writer for the same data.

  Options
  -------
    Files          (1,:) string  subset/order of files (default: all, chronological)
    ChannelOrder   (1,:) double  1-based reorder/subset of amplifier channels
    Scale          (1,1) double  multiplier before cast (default ds.binScale(Dtype):
                   ds.Scale when set, else the recording's own resolution
                   when one stored unit maps onto one .bin unit, else 1/0.195;
                   info.scaleSource and the sidecar's scale_source say which)
    Offset         (1,1) double  added after scaling (default 0)
    Dtype          string        on-disk class (default ds.Dtype)
    Filter         (1,1) logical  high/band-pass before writing (default false)
    FilterType     "highpass"|"lowpass"|"bandpass" (default "highpass")
    FilterCutoff   scalar or [lo hi] Hz  (default 300)
    FilterOrder    (1,1) double          (default 4)
    FilterEdgeMode "independent"|"overlap" (default "independent")
    OverlapSamples (1,1) double  samples carried across chunk edges (overlap
                   mode, K): each chunk is filtered with the last 2K raw
                   rows of the one before in front of it and its own last K
                   rows are held back, to be filtered again with the next
                   chunk after them (a look-ahead), so neither the start nor
                   the end of a chunk carries the filter's edge transient;
                   only the recording's own first and last rows do. The held
                   rows are written with the next chunk (or at the end).
    Blank          (1,1) logical  force automatic artifact detect + blank.
                   When false, blanking still runs if ds.ArtifactConfig.Enabled.
                   The periods are artifactIntervals' over the whole recording
                   (with the bounds moved by hand, ArtifactAdjustments), found
                   before anything is written, so they are the ones the
                   Signals and Spikes steps erase, whatever Files,
                   ChannelOrder and the write filter are: the detection
                   reads through ds.ArtifactConfig's own filter and leaves
                   ExcludeChannels out.
    ArtifactMethod / ArtifactThreshold / ArtifactRmsWindowMs / ArtifactMergeGapMs /
    ArtifactMinChannels / ArtifactPadMs   detection params; each falls back to
                   ds.ArtifactConfig when left at its default. See
                   artifactIntervals (RmsWindow/MergeGap/Pad are in milliseconds).
    ArtifactIntervals [k x 2] recording-relative seconds to blank instead of
                   the manual periods and the detector ([] = blank nothing;
                   default NaN = ManualArtifacts, plus detection as above)
    ArtifactFill   "noise" | "zero"  what replaces the artifact samples
                   (default: ds.ArtifactConfig.Fill, "noise"). Kilosort4
                   reads a block of zeros across every channel as a signal
                   discontinuity, so each period is filled with a straight
                   line between the signal's level on either side plus
                   per-channel Gaussian noise matched to the recording's own
                   noise level (blankArtifacts): the fill follows the local
                   broadband level, so its edges leave no step. A period cut
                   by a chunk boundary is held at the level before it up to
                   the boundary and continues from there in the next chunk.
    NoiseBandHz    (1,1) double  band the noise level is measured in: the
                   level is taken on a high-pass-filtered view of the
                   recording at this cut-off, the band a sorter works in
                   (default ds.ArtifactConfig.NoiseBandHz, 300 Hz; 0 =
                   broadband). Ignored when Filter is on - the level is then
                   measured through that same write filter.
    NoiseSeed      (1,1) double  RNG seed for the fill, so the .bin is
                   reproducible (default NaN: ds.ArtifactConfig.NoiseSeed,
                   itself 0; set that to NaN for a new draw each run)
    NoiseLevels    struct  precomputed levels from ds.noiseLevels() (sigma /
                   center, microvolts, one per written channel). Default
                   struct([]): toBin measures them itself before it writes,
                   on up to 16 chunks spread evenly over the recording.
    WriteMeta      (1,1) logical  write JSON sidecar (default true)
    BinFile        (1,1) string   override output path (default ds.BinFile);
                   a bare file name goes in ds.binFolder()
    Reuse          (1,1) logical  keep the .bin that is there when its
                   sidecar's fingerprint is this call's (default false):
                   nothing is written, info.reused is true and INFO is
                   rebuilt from the sidecar. The fingerprint (sidecar field
                   "fingerprint") is a hash of the recording's files and
                   sizes, the chunks, channel order, dtype, scale, offset,
                   write filter, the periods erased (listed, automatic
                   settings and bounds moved by hand; fill, noise band and seed) and the common
                   reference, with the ICA projection while ArtifactConfig.ICA
                   is on (its model key and the components removed); runKilosort sets it, so a second sort of the
                   same data does not write the .bin again. A fill with a
                   new random draw each time (NoiseSeed NaN) is never reused.

  The .bin is written under BinFile + ".partial", after the previous
  sidecar was deleted, checked for its size and renamed to BinFile, and
  the sidecar is written last: a crash or a full disk leaves no .bin that
  looks complete (the partial is removed on an error), and a sidecar
  always belongs to the .bin beside it. A reader that has BinFile open
  (a sort running) keeps the rename from replacing it
  (EphysDataset:toBin:MoveFailed).

  toBin never writes over the recording itself: a BinFile (or its JSON
  sidecar) that is one of the recording's files - a universal-format
  recording's data file named <Name>.bin in the output folder, say - is
  refused before anything is opened (EphysDataset:toBin:WouldOverwriteRecording).

  Output INFO struct: reused (true when Reuse kept the .bin, see above),
  filename, dtype, nChan, nSamples, fs, scale,
  scaleSource (where the scale came from, see Scale), offset,
  nClipped, nBytes, metaFile (if written), nManualBlanked, nAutoBlanked,
  artifactFill, noiseFill (struct: bandHz, seed, sigma, center - empty when
  filling with zeros) and autoArtifact (struct: enabled, method, threshold,
  rmsWindowMs, mergeGapMs, minChannels, padMs, nBlanked and fraction and
  pctDuration of the samples written; nIntervals, the recording's, and
  channelCounts, one per written channel) and reference (struct: mode -
  "none" | "car" | "cmr" - and channels, the 1-based channels the
  common reference was taken over, see applyReference; while
  ArtifactConfig.ICA is on, ica: the ICA projection
  taken out of the recording first, icaRecord). The ICA components must
  be chosen first (EphysDataset:ICA:Problems, icaProblems).
  runKilosort and runSpikeInterface read the mode from
  the sidecar, so a sorter adds no common reference of its own to a .bin
  that carries one. Writing ds.BinFile, ds.Processing.bin records how the
  .bin was made (every option as resolved, the reference, the artifact
  periods erased and the fill's noise levels) for the manifest's
  processing block.

  GUARD: every chunk must hold the amplifier channel count of the first; a
  flat int16 .bin cannot represent a mid-dataset channel-count change. An
  Intan recording whose files differ never gets here: its reader returns
  the channels every file holds (IntanReader, DroppedChannels).

  See also MATRIX2KILOSORT, EphysDataset.matrixToBin, EphysDataset.filterContinuous,
  EphysDataset.noiseLevels, EphysDataset.blankArtifacts.
```

</details>

##### EphysDataset.toMat

```matlab
out = toMat(obj, opts)
```

Derive LFP / MUA / SPIKE / AUX signals and save them to .mat file(s).

Source: [pipeline/@EphysDataset/toMat.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/toMat.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `File` | `(1,1) string` | `""` |  |
| `SignalOptions` | `(1,1) struct` | `struct()` |  |
| `MatVersion` | `(1,1) string` | `"-v7.3"` | `mustBeMember(opts.MatVersion, ["-v7.3", "-v7"])` |
| `SeparateFiles` | `(1,1) logical` | `false` |  |
| `Types` | `(1,:) string` | `string.empty(1, 0)` |  |
| `Overwrite` | `(1,1) logical` | `false` |  |
| `ProgressFcn` |  | `[]` |  |
| `Provenance` |  | `[]` | ephysProvenance() of the run writing it ([] = made here) |

<details><summary>Help text</summary>

```text
  OUT = ds.toMat(Name=Value) runs EphysDataset.deriveSignals and saves its
  outputs -- variables Y, events and info, plus a small "conversion"
  provenance struct -- to one MAT-file, or with SeparateFiles=true to one
  MAT-file per signal type. The recording files are only read. Behavior
  data is not stored here; it has its own file (behaviorToMat).

  Separate files are named <File without .mat>_<TYPE>.mat (see
  EphysDataset.signalFiles), e.g. rec_extract_LFP.mat. Each has the same
  variables as the combined file, but Y holds only that signal (the other
  Y fields are single([])) and info only that signal's sub-struct, so every
  reader of the combined file reads it too. The derivation runs once.
  Every file carries info.artifacts, the artifact periods erased before
  the signals were derived (SignalOptions.artifactIntervals; see
  deriveSignals), so whatever reads one signal knows which of its rows
  they cover. When a signal took the ICA projection (deriveSignals'
  icaSignals, ArtifactConfig.ICA), every file carries info.ica (the
  model's key, the components removed and the UR / AR that rebuild the
  projection, and the signals that took it) and info.<TYPE>.ica; a run
  without it writes neither.
  The events are the recording's digital lines plus the derived events
  of the behavior file marked InDataset (readDerivedEvents; deriveEvents),
  which info.derivedEvents lists; the behavior step keeps them up to date
  in an existing extract (writeExtractEvents).
  AUX (the accelerometer inputs) is written only when the recording has
  them: a requested AUX that is absent gets no _AUX file.
  ds.Processing.signals records how the signals were made (every option as
  run, the reference and the signals it was subtracted from, the ICA
  projection when one was taken out (icaCompactRecord: method, key,
  components, source, channels, plus the signals), the channels
  interpolated, the artifact periods erased) for the manifest's
  processing block.

  The file is written to "~<name>.partial.mat" next to the target and
  renamed only after save() finishes without warnings and every variable is
  confirmed present, so a failed or canceled run never leaves a
  complete-looking file behind. (save() reports a variable it could not
  store, e.g. over 2 GB with -v7, as a warning and omits it; that is treated
  as a failure here.)

  Options
  -------
    File           target .mat path (default:
                   <outputFolder()>/<Name>_extract.mat); the base name
                   of the per-type files when SeparateFiles
    SeparateFiles  false (default): one file; true: one file per signal
    Types          with SeparateFiles, the signal types whose files are
                   written (default: every type of dataTypeOut). The
                   others are still derived, so every file written is
                   the one a write of them all gives (the automatic bad
                   channels, for one, come from the LFP); the Signals
                   step writes only the files it replaces or misses
                   (EphysPipeline.signalsDecision). Without
                   SeparateFiles it is ignored.
    SignalOptions  struct of deriveSignals options (dataTypeOut, LFP_Fs,
                   keepAmpChannels, ...); omitted fields use its defaults
                   (labelField, lineNames and invertedLines: TrialConfig)
    MatVersion     "-v7.3" (default, any size) | "-v7"
    Overwrite      false (default): error if File (or any per-type
                   file) already exists
    ProgressFcn    as in deriveSignals, called as ProgressFcn(nDone, nTotal,
                   message); the save is counted as one extra step. It may
                   throw to abort; once the file is complete, an error from
                   the final "Done" notification is ignored.

  OUT fields: file (one per file written, in dataTypeOut order when
  SeparateFiles), types (the signal type(s) in each file), bytes (per file), seconds, matVersion, recordingFormat, origFs,
  signals (struct array: name, nSamples, nChannels, class, Fs), events
  (struct array: name, count), badChannels (the columns actually
  interpolated, from info.importOptions; info.badChannels says how),
  reference (info.reference: the common reference subtracted first),
  artifacts (info.artifacts: the periods erased and the samples replaced).

  See also EphysDataset.deriveSignals, INTAN2MATLAB.
```

</details>

##### EphysDataset.tracker

```matlab
dt = tracker(obj)
```

A DatasetTracker inventory of this dataset's artifacts.

<details><summary>Help text</summary>

```text
  Scans outputFolder() (where toBin / runKilosort write, and which
  defaults to Folder) so callers get a uniform view of this
  dataset's *.bin, probe maps and kilosort4 runs without
  re-implementing the scans. Returns a point-in-time snapshot; call
  again (or dt.refresh) after writing new outputs.

  See also DATASETTRACKER, EphysDataset.toBin, EphysDataset.runKilosort.
```

</details>

##### EphysDataset.translateLocalReferenceMap

```matlab
[M, lost] = translateLocalReferenceMap(M, fromChannels, toChannels)
```

A local reference map moved to another recording's channels.

<details><summary>Help text</summary>

```text
  [M, LOST] = EphysDataset.translateLocalReferenceMap(M, FROM, TO):
  M names channels (rows, 1-based) of a recording whose channel
  c is the probe's chanMap value FROM(c); it is returned on the
  rows of a recording whose channel c is TO(c) (each recording's
  recordedProbe INFO.probeChannel: hardware numbers when
  channels were disabled at acquisition). A channel TO does not
  have is left out of its group; a group left with none is
  dropped, and so is a group whose reference TO does not have:
  its reference (as M names it) is in LOST. FROM shorter than
  M's channels: those channels are not recorded (NaN).

  See also EphysDataset.recordedProbe, EphysPipelineApp.saveLocalReference.
```

</details>

##### EphysDataset.unitIdentity

```matlab
id = unitIdentity(obj)
```

Subject, recording start and key labeling this dataset's units.

<details><summary>Help text</summary>

```text
  ID = ds.unitIdentity() is EphysDataset.nameIdentity(Name, NamePattern)
  (subject, recordingStart, labelSuffix) plus datasetKey (DatasetKey, else
  the absolute folder with forward slashes). Throws
  EphysDataset:unitIdentity:Pattern | :NoMatch | :Subject | :DateTime when
  the name cannot label units, so no unit is ever written without the
  recording it came from.
```

</details>

##### EphysDataset.unitQuality

```matlab
[units, Q] = unitQuality(obj, units, info, opts)
```

Add quality metrics to this dataset's sorted units.

Source: [pipeline/@EphysDataset/unitQuality.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/unitQuality.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `units` |  | `[]` |  |
| `info` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `ResultsDir` | `(1,1) string` | `""` |  |
| `Cache` | `(1,1) logical` | `true` |  |
| `Noise` | `(1,1) logical` | `true` |  |
| `Metrics` | `(1,1) struct` | `struct()` |  |

<details><summary>Help text</summary>

```text
  [UNITS, Q] = ds.unitQuality() reads the sorted units (readSortedUnits)
  and adds, per unit, the metrics of unitQualityMetrics (SpikeInterface's
  definitions) through EphysDataset.unitQualityOf: firingRate,
  isiViolationsRatio, isiViolationsCount, presenceRatio, amplitudeCutoff,
  snr, driftPtp, driftStd, driftMad as column fields of UNITS, and
  UNITS.quality. Q is the same as a table (unitId first).
  [UNITS, Q] = ds.unitQuality(UNITS, INFO) takes what readSortedUnits /
  readPhyUnits returned instead of reading it.

  What the dataset adds to unitQualityOf:
    length   the samples the sort covered: its .bin's (settings.json
             filename, n_chan_bin, data_dtype) when the .bin is there,
             else the recording's (NumSamples)
    noise    for SNR: noiseLevels of the recording high-passed at
             settings.json's highpass_cutoff (300 Hz) with a 3rd-order
             filter, as Kilosort4 filters, its common reference applied
             as the dataset reads it, over 4 chunks spread over the
             recording; measured once per channel and kept in the
             sort's quality_metrics.json

  Options
    ResultsDir   the sort to read ("" = sortingResultsDir)
    Cache        true: read and write quality_metrics.json
    Noise        true: measure the recording's noise for SNR (false:
                 snr NaN and nothing read from the recording)
    Metrics      struct of unitQualityMetrics options (IsiThresholdMs,
                 PresenceBinS, AmplitudeBins, DriftIntervalS, ...)

  See also EphysDataset.unitQualityOf, unitQualityMetrics, unitQualityPass,
  EphysDataset.readSortedUnits, writeUnitQualityReport.
```

</details>

##### EphysDataset.unitQualityOf

```matlab
[units, Q] = unitQualityOf(units, info, opts)
```

Add quality metrics to sorted units, given the recording's length.

Source: [pipeline/@EphysDataset/unitQualityOf.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/unitQualityOf.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `units` | `(1,1) struct` | *(required)* |  |
| `info` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `NumSamples` | `(1,1) double` | *(none: absent unless given)* | `mustBePositive, mustBeInteger` |
| `NumSamplesSource` | `(1,1) string` | `"given"` |  |
| `NoiseFcn` |  | `[]` |  |
| `Cache` | `(1,1) logical` | `true` |  |
| `Metrics` | `(1,1) struct` | `struct()` |  |

<details><summary>Help text</summary>

```text
  [UNITS, Q] = EphysDataset.unitQualityOf(UNITS, INFO, NumSamples=N)
  is ds.unitQuality without a dataset: UNITS and INFO as readPhyUnits /
  readSortedUnits return them, N the samples of the recording that was
  sorted (its .bin). Kilosort4 sorts from tmin to tmax of it (the sort's
  settings.json; 0 and the end by default) and counts spike times from
  its start, so the metrics are taken over that span: its samples, its
  start subtracted from the spike times. It adds per unit the metrics of
  unitQualityMetrics
  (SpikeInterface's definitions) as column fields of UNITS -
  firingRate, isiViolationsRatio, isiViolationsCount, presenceRatio,
  amplitudeCutoff, snr, driftPtp, driftStd, driftMad - and UNITS.quality
  (the settings, where the length came from, how SNR was measured, the
  cache). Q is the same as a table, unitId first.

  From the sort's results folder (UNITS.resultsDir):
    amplitudes   amplitudes.npy, through INFO.spikeAmplitudes (Kilosort4's
                 per-spike template scaling): the amplitude cutoff
    positions    the y column of spike_positions.npy (Kilosort4's per-spike
                 location, um): drift; NaN without it
  SNR is the largest |value| of the unit's template on its peak channel
  (UNITS.templateWaveform, used only when UNITS.templateUnits is "uV")
  over that channel's noise, which NoiseFcn(CHANNELS) returns in uV
  (ds.unitQuality measures the recording); NaN without uV templates or
  a NoiseFcn.

  Cache: the spike-train metrics of every cluster in the folder and the
  noise of each channel measured are kept in <resultsDir>/
  quality_metrics.json (schema ephys-unit-quality/1) with the size and
  time of the files they came from, N and the settings; a later call with
  the same files and settings reads it. A merge or split in phy (which
  rewrites spike_clusters.npy) makes it stale. A folder that cannot be
  written is a warning (EphysDataset:unitQuality:CacheNotWritten).

  Options
    NumSamples        required
    NumSamplesSource  text recorded in UNITS.quality (default "given")
    NoiseFcn          [] | @(channels) uV noise per 1-based recording channel
    Cache             true
    Metrics           struct of unitQualityMetrics options

  See also EphysDataset.unitQuality, unitQualityMetrics, unitQualityPass.
```

</details>

##### EphysDataset.validateICA

```matlab
c = validateICA(c)
```

The ICA options (ArtifactConfig.ICA) normalized and checked.

<details><summary>Help text</summary>

```text
  C = EphysDataset.validateICA(C): normalizeICA, then a value
  out of its range is an error (EphysDataset:ICA:Bad): Enabled
  true or false, Method "picard" or "rica", NumComponents NaN
  or a whole number of 1 or more, FitHighpassHz 0 or more,
  FitSegmentSec more than 0, FitSamples a whole number of 1 or
  more, Tolerance NaN (the method's own) or more than 0,
  MaxIterations NaN (the method's own) or a whole number of 1
  or more, Device "cpu" or "gpu", Selection "manual" or "auto", LineHz
  more than 0, each Suggest_* a number (NaN = rule off).
```

</details>

##### EphysDataset.writeExtractEvents

```matlab
files = writeExtractEvents(obj, D)
```

Bring the derived events in the extract's events up to date.

Source: [pipeline/@EphysDataset/writeExtractEvents.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/writeExtractEvents.m)

<details><summary>Help text</summary>

```text
  FILES = ds.writeExtractEvents() puts the derived events marked
  InDataset (readDerivedEvents: the behavior file's) into the events of
  the existing extract, <outputFolder>/<Name>_extract.mat or its
  per-signal-type files, and takes out the derived lines it held before
  that are no longer marked (or defined). The extract's info.derivedEvents
  lists the derived lines in its events (name, line, conditions,
  combine, expression, description). Only the events and info variables
  are rewritten (save -append), only in a file that changes, so the
  signals are not derived again. Returns the files rewritten.
  ds.writeExtractEvents(D) takes the derived events D (deriveEvents' D)
  instead of the behavior file's.

  behaviorToMat calls it after writing the behavior file; toMat adds the
  same lines to a new extract.

  See also EphysDataset.readDerivedEvents, EphysDataset.toMat, deriveEvents.
```

</details>

##### EphysDataset.writeManifest

```matlab
tf = writeManifest(obj)
```

Write/refresh this dataset's JSON manifest on disk.

<details><summary>Help text</summary>

```text
  Called by the app whenever metadata, the assigned probe/exclusions,
  or Kilosort4 output change. TF is true when it was written.
  A manifest file this code cannot read (not JSON, or an unknown
  schema such as a newer version's) is never replaced: it warns
  (EphysDataset:writeManifest:Kept) and leaves the file for you to
  fix or delete. Other failures warn too but never interrupt the
  caller (the manifest is a convenience, not the source of truth).
  The file is rewritten from this object, so what another session
  saved into it since this object last read or wrote it (its
  "updated" value and size differ from what the object noted)
  is read back first (mergeManifest): the editable state -
  tags, variables (one by one; the history keeps the rows of
  both), manual periods, probe, exclusions, pairing, sorting
  folder, the custom block (addToManifest), the records of how
  each output was made - is restored from the file, except
  what this object changed since, which stays and is saved.
  An object that has never read or written the file overwrites
  it, but for the custom block and the variables.
```

</details>

##### EphysDataset.writeSortBin

```matlab
rec = writeSortBin(obj, opts)
```

Write the .bin a sort reads, its artifact intervals blanked.

Source: [pipeline/@EphysDataset/writeSortBin.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/writeSortBin.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `ArtifactIntervals` | `double` | `NaN` |  |
| `Provenance` |  | `[]` |  |
| `Caller` | `(1,1) string` | `"runKilosort"` |  |
| `What` | `(1,1) string` | `"Kilosort4"` |  |

<details><summary>Help text</summary>

```text
  REC = ds.writeSortBin() is what runKilosort and runSpikeInterface do
  before they write a run's files: the artifact intervals are checked
  (blanking that would erase more than EphysDataset.MaxSilencedFraction
  of the recording is refused), then toBin writes ds.BinFile (Reuse: a
  .bin of these data and settings is kept). REC is ds.Processing.bin
  afterwards, the record of how the .bin was made ([] when none).

  Writing the .bin is most of the time a sort takes before it can start,
  so it is a call of its own: EphysPipeline.runSorting runs it on a
  worker of the process pool (parfeval) while the next dataset's
  artifacts are found, then keeps REC in the dataset's Processing.bin
  and calls runKilosort / runSpikeInterface with BinWritten=true, which
  write the run's files only. The caller takes the sort lock (RunLock)
  first, as runKilosort does.

  Options
    ArtifactIntervals  [k x 2] seconds to blank ([] = none; default NaN =
                       ds.artifactIntervals(): manual + auto when enabled)
    Provenance         ephysProvenance() of the run writing it ([] = made here)
    Caller             the function named in the error identifier
                       (EphysDataset:<Caller>:MostlySilenced; default
                       "runKilosort")
    What               the sorter named in the error message (default
                       "Kilosort4")

  See also EphysDataset.runKilosort, EphysDataset.runSpikeInterface,
  EphysDataset.toBin, EphysPipeline.runSorting.
```

</details>

##### EphysDataset.writeUnitNotes

```matlab
file = writeUnitNotes(resultsDir, unitIds, notes)
```

Save per-unit notes next to a sort (cluster_notes.tsv).

Source: [pipeline/@EphysDataset/writeUnitNotes.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/writeUnitNotes.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `resultsDir` | `(1,1) string` | *(required)* |  |
| `unitIds` | `(:,1) double` | *(required)* |  |
| `notes` | `(:,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  FILE = EphysDataset.writeUnitNotes(resultsDir, UNITIDS, NOTES) sets the
  note of each cluster id in UNITIDS to the matching NOTES entry and
  rewrites cluster_notes.tsv in the phy folder under RESULTSDIR. Notes of
  other clusters are kept; an empty note removes that cluster's row. Tabs
  and line breaks become spaces, so each note stays one row phy can read.
  readPhyUnits picks the notes up as units.notes on every read.

  See also EphysDataset.readUnitNotes, EphysDataset.readPhyUnits.
```

</details>
