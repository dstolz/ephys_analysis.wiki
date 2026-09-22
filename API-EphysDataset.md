`EphysDataset` is the core class of the pipeline: one object is one recording folder, and every processing step (reading, filtering, artifacts, spike detection, sorting, derived signals, exports, epochs, behavior, manifest) is a method on it. Everything above it — `EphysProject`, `EphysPipeline`, the GUI, the tracker — acts on recordings through this class. This page is the developer reference for its concepts and conventions; the full property and option tables are in the [Reference](#reference) section at the end.

## One recording, one object

- **One folder.** The constructor takes a folder of contiguously recorded data. `Name` defaults to the folder leaf and is what every output file is named after.
- **A handle class.** `EphysDataset` inherits `handle`, so a dataset passed to a function, stored in `EphysProject.Datasets` or captured in a callback is the same object, and setting a property on it is visible everywhere.
- **Acquisition-agnostic.** The class knows no file format. All raw access is delegated to a `Reader` — an [`EphysReader`](API-Readers) subclass (`IntanReader`, `BinaryReader`, `OpenEphysReader` or any registered reader) — chosen by the registry when the folder is scanned and built with `ReaderOptions`. `discoverFiles`, `refreshMetadata`, `readData`, `streamPlan`, `readChunkUV`, `readWindowUV`, `supportsRandomAccess` and `detectFormat` are thin wrappers over the reader; everything else works on the reader-independent structures those return.
- **Source files are never modified.** Every write goes to a new file: a `.bin`, a `.mat`, a JSON sidecar, a Kilosort4 run folder. The only file this class writes into the recording folder itself is `<Name>_manifest.json`.

Source: [`pipeline/@EphysDataset/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline/@EphysDataset).

### Typical use

```matlab
ds = EphysDataset("D:\EPHYS\SUBJ-ID-1255\SUBJ-ID-1255_260908_103949");
ds.Fs, ds.NumChannels, ds.Duration, ds.NumSamples
ds.RecordingFormat          % "traditional" | "one-file-per-signal" | "one-file-per-channel" | "binary"
                            % | "openephys-binary" | "openephys-legacy" | "openephys-nwb"
ds.PerFile                  % per-file header summary

% --- Kilosort4 through SpikeInterface (the default Sorting.Engine) ---
ds.ProbeFile       = "C:\src\ephys_analysis\pipeline\probes\H64LP_4x16lin_probemap.json";
ds.PythonExe       = "C:\Users\dstolz\miniconda3\envs\kilosort\python.exe";
ds.ExcludeChannels = [5 17];
res = ds.runSpikeInterface(DryRun=true);   % write si_config.json + the script only
res = ds.runSpikeInterface();              % run and wait
res = ds.runKilosort();                    % or natively: write the .bin, then Kilosort4

% --- derived signals, spikes, exports ---
out = ds.toMat(SignalOptions=struct('dataTypeOut', ["LFP" "MUA"]));
out = ds.spikesToMat(Source="both");
U   = ds.readSortedUnits(Groups=["good" "mua"]);
out = ds.exportChronux();
out = ds.exportFieldTrip();
E   = ds.eventEpochs(EventSource="behavior", Window=[-0.2 0.5]);   % in memory
out = ds.exportEpochs();                   % the same, as <Name>_epochs.mat

ds.writeManifest();                        % persist probe, exclusions, artifacts, associations
```

The dataset name must match `NamePattern` for anything that reads sorted units (`readSortedUnits`, `spikesToMat(Source="sorted"|"both")`, either exporter with units). See [Unit labels and identity](#unit-labels-and-identity).

For many recordings with one set of settings use [`EphysPipeline`](API-EphysPipeline); for one-off work use this class directly ([Working with datasets](Working-with-Datasets)).

## Construction and identity

```matlab
ds = EphysDataset(folder)                       % discover files + parse headers
ds = EphysDataset(folder, AutoMetadata=false)   % discover files only (cheap)
ds = EphysDataset(folder, Name=..., ProbeFile=..., PythonExe=..., OutputDir=..., ReaderOptions=...)
ds = EphysDataset()                             % empty object, for arrays and preallocation
```

A folder that does not exist raises `EphysDataset:NoFolder`. An empty `folder` returns an empty object without touching the disk. The constructor always calls `discoverFiles`, and `refreshMetadata` as well unless `AutoMetadata=false`. Constructor options are in the [Reference](#reference).

`discoverFiles` asks `EphysReader.forFolder(Folder, Options=ReaderOptions)` for the first registered reader that claims the folder and copies its `RecordingFormat`, `Files`, `NumFiles` and `AcqDate`. `ReaderOptions` is the pipeline config's `Acquisition` section (for example `OpenEphys.Recordings` / `RecordNode` / `Stream`, see [API: Readers](API-Readers)); each reader reads its own sub-struct. Setting it to a different value drops the reader, so the next access rebuilds it with the new options (call `refreshMetadata` for fresh metadata). When nothing claims the folder, `Reader` stays `[]` and `RecordingFormat` is `"unknown"`; any method that needs raw data then fails with `EphysDataset:NoReader` through the shared guard `requireReader(what)`.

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
| `NumChannels` | amplifier channel count |
| `ChannelNames` / `NativeNames` | custom / native (hardware) name per amplifier channel |
| `ChannelNumbers` | 0-based hardware number per amplifier channel — the value a probe `chanMap` refers to (Intan `"A-012"` → 12, Open Ephys `"CH13"` → 12) |
| `DigInNames` / `DigInNativeNames` | digital-line custom / native names (`DIGITAL-IN-04`, `TTL4`); formats without custom names (Open Ephys) repeat the native name. These are the reader's names, before [line naming](#digital-line-naming) |
| `Duration` | total duration (s) |
| `AcqDate` | recording start taken from the files (a file time, not the name) |
| `NumFiles` | number of recording files or parts (1 for the split Intan layouts and for a binary recording; one per recording for Open Ephys) |
| `PerFile` | struct array, one element per file or part: `name`, `bytesPerBlock`, `numDataBlocks`, `numAmplifierSamples`, `recordTime`, `numAmplifierChannels`, `numBoardDigIn`, `headerBytes`, `datenum`, `partialBlock`, `dataPresent` (Open Ephys adds `experiment`, `recording`, `numGaps`) |

**Per-dataset state** — written to `<Name>_manifest.json` and restored by `applyManifest`, so a rescan recovers prior work

| Property | Default | Meaning |
| --- | --- | --- |
| `ProbeFile` | `""` | Kilosort4 probe `.json`. Validated, never generated here |
| `ExcludeChannels` | `[]` | 1-based amplifier channels to drop from sorting |
| `ManualArtifacts` | `zeros(0,2)` | `[tStart tEnd]` seconds, recording-relative |
| `SortingDir` | `""` | an explicit sorted-output folder; `""` = auto-discover |
| `BehaviorFile` | `""` | the associated Epsych2 session `.mat`; a project scan fills it from the recording folder when unset (`associateFolderBehavior`) |
| `TrialPairing` | `struct([])` | the recorded trial pairing (manifest `behavior.pairing`), including `auto_approved` |

**Pushed configuration** — set by hand, by `EphysProject.pushConfig` or by `EphysPipelineConfig.applyConfigToDatasets`

| Property | Default | Meaning |
| --- | --- | --- |
| `PythonExe`, `CondaEnv` | `""` | how Kilosort4 / SpikeInterface are launched |
| `OutputDir` | `""` | output folder; `""` means `Folder` (`outputFolder()`) |
| `NamePattern` | `EphysDataset.DefaultNamePattern` | `parseNameTokens` pattern splitting `Name` into subject and recording start |
| `DatasetKey` | `""` | folder relative to the project root, saved with every unit (`""` = the absolute folder) |
| `ArtifactConfig` | `defaultArtifactConfig()` | automatic artifact detection |
| `SIConfig` | `defaultSIConfig()` | SpikeInterface preprocessing for `runSpikeInterface` |
| `TrialConfig` | `defaultTrialConfig()` | `TrialLine` (`"InTrial"`), `InvertedLines`, `SignalFs`, `LabelField` (`"custom"`), `LineNames` (`[]`); pushed from the config's Behavior and Signals sections |
| `Scale` | `1/0.195` | multiplier applied before casting when writing a `.bin` |
| `Dtype` | `"int16"` | `.bin` sample class: `int16`, `uint16`, `int32`, `single`, `float32` |
| `ReaderOptions` | `struct()` | the config's `Acquisition` section, passed to the reader; changing it drops `Reader` (see above) |
| `Manifest` | `[]` | optional provenance `Manifest` object; `toMat`, `spikesToMat` and `refreshMetadata` add entries when set |

`ArtifactConfig`, `SIConfig` and `TrialConfig` live in the [pipeline config](Pipeline-Configs), not in the dataset manifest. `SIConfig` is written into the manifest as `preprocessing` for provenance but is never read back.

**Dependent**

| Property | Value |
| --- | --- |
| `BinFile` | `fullfile(outputFolder(), Name + ".bin")` |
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

`data = ds.readData(Name=Value)` reads the whole recording into memory. It forwards `Files`, `KeepChannels`, `IncludeADC`, `IncludeAux`, `Concatenate`, `ProgressFcn` and `Precision` to the reader, then names the digital lines with `LabelField` (`""` = `TrialConfig.LabelField`) and `LineNames` (`[]` = `TrialConfig.LineNames`) through `relabelEvents`. With no files it errors `EphysDataset:readData:NoFiles` before reaching the reader.

Behavior that differs per reader:

| Option | Intan traditional | Intan split layouts | BinaryReader | OpenEphysReader |
| --- | --- | --- | --- | --- |
| `Files` | subset / order of the `*.rhd` files | ignored (one recording) | ignored | ignored |
| `Precision="single"` | casts each file as it is read, so peak memory is about halved | reads double, then casts: no memory saving | reads double, then casts: no memory saving | casts each recording part as it is read |
| `Concatenate=false` | per-file cells; `events` is empty and `t` is `[]` | per-file cell of one element; `events` is still filled | ignored | per-part cells; `events` is empty and `t` is `[]` |
| `IncludeADC` / `IncludeAux` | read when present | one-file-per-signal only; one-file-per-channel returns `[]` | ignored (always `[]`) | read when present (held aux samples decimated) |

Other points:

- A traditional file with no amplifier data is skipped with `IntanReader:readData:NoData`.
- The digital-input line count is fixed by the **first** file; extra lines in later files are ignored.
- Split-layout aux inputs (one-file-per-signal only) are `37.4e-6 x raw` volts, and `auxFs` is `Fs` when `auxiliary.dat` holds the amplifier sample count (within 4 samples, as RHX writes it) and `Fs/4` otherwise.
- A `KeepChannels` index above the channel count raises `IntanReader:readData:BadKeepChannels`, `IntanReader:readSplitAll:BadKeepChannels`, `BinaryReader:BadKeepChannels` or `OpenEphysReader:BadKeepChannels`.
- Open Ephys specifics (recording modes, record node and stream selection, gaps) are on [API: Readers](API-Readers).

### Digital-line naming

Every reader keys its events by the line's native name (`DIGITAL-IN-04`, `TTL4`). The dataset renames them in one place, `EphysDataset.relabelEvents`, used by `readData`, `digitalEvents` and (through `readData`) `deriveSignals`. A line's final name is:

1. its `LineNames` entry, when there is one: `"native=name"` strings such as `"TTL4=InTrial"` or `"DIGITAL-IN-04=InTrial"` (native names matched without case);
2. else its custom name (`LabelField="custom"`, the default) or its native name (`"native"`).

`TrialConfig.TrialLine` and `InvertedLines` refer to the **final** names. Because the cache holds native-keyed events, renaming a line never re-reads the recording.

| Member | Behavior |
| --- | --- |
| `E = EphysDataset.relabelEvents(E, labelField, lineNames)` | static; takes a struct with native-keyed `events`, `digInNames` and `digInNativeNames` and returns it with `events` re-keyed, `digInNames` = the final names, `digInNativeNames` unchanged and `digInDefaultNames` (the names without `LineNames`). Two lines ending with the same name raise `EphysDataset:relabelEvents:Duplicate`; an entry naming a line the recording does not have is ignored |
| `[natives, names] = EphysDataset.parseLineNames(lineNames)` | static; splits the entries (white space trimmed). Throws `EphysDataset:LineNames` for a missing `=`, an empty side, a name that is not a valid MATLAB identifier, or a native line or name given twice |
| `[labelField, lineNames] = ds.lineNaming(labelField, lineNames)` | the per-call values, falling back to `TrialConfig` for `""` / `[]` |

### Streaming

Long recordings are processed one bounded chunk at a time, so peak memory does not scale with duration. `toBin`, `analyzeArtifacts`, `artifactIntervals`, `detectSpikes` in whole-recording mode and the app's Visualize tab all use the same two primitives.

```matlab
plan = ds.streamPlan();                 % or streamPlan(Files=..., MaxChunkSamples=...)
for k = 1:numel(plan)
    X = ds.readChunkUV(plan(k));        % [nSamp x nChan] double microvolts, all channels
    % ...
end
```

- `plan` is a struct array with `kind` (`"rhd"`, `"split"` or `"window"`), `name`, `file`, `sampleOffset` and `nSamples`. Traditional Intan recordings give one chunk per `*.rhd` file; every other format (split Intan, binary, Open Ephys) gives fixed-size sample windows.
- The default window is `max(round(Fs), floor(2.5e8 / (nChan*8)))` samples — about 250 MB of double, but never less than about one second. `MaxChunkSamples` caps it.
- `readChunkUV` returns every channel in header order; an empty result means the chunk held no amplifier data.
- `X = ds.readWindowUV(sampleOffset, nSamp)` reads an arbitrary window when `ds.supportsRandomAccess()` is true (the split Intan layouts, binary and Open Ephys recordings). A short final window returns only the rows present.
- `streamPlan` refreshes metadata if needed and returns a 1x0 struct array when no reader claims the folder; `readChunkUV` and `readWindowUV` go through `requireReader`.

### Time conventions

| Quantity | Convention |
| --- | --- |
| `readData`'s `t`, derived-signal time vectors, `detectSpikes` timestamps, `readSortedUnits` times, manual artifact periods | `t = (row-1)/Fs` |
| digital-input events (`readData`'s `events`, `digitalEvents`), `detectArtifacts` intervals | `t = row/Fs`, one sample later (`EphysReader.highSegments`) |

All artifact periods and pairing times are recording-relative seconds: the first sample of the first file is t = 0.

## Filtering

```matlab
Y = ds.filterContinuous(X, Type="bandpass", Cutoff=[300 5000], Order=4, Fs=ds.Fs);
```

`filterContinuous` applies a zero-phase Butterworth filter (`butter` + `filtfilt`) column-wise to `[nSamples x nChan]` data. It filters in double precision but **returns the class of `X`**, so a single-precision block stays single. `Fs` defaults to `ds.Fs`. Every cutoff must be below Nyquist (`EphysDataset:filterContinuous:CutoffAboveNyquist`), and a missing rate or a malformed cutoff raises `:NoFs`, `:BadCutoff` or `:BadBand`. Requires the Signal Processing Toolbox.

## Artifacts

### detectArtifacts

`[mask, intervals, stats] = ds.detectArtifacts(X, Name=Value)` flags samples of an in-memory `[nSamples x nChan]` microvolt block. `mask` is `[nSamples x 1]` logical, `intervals` is `[k x 2]` seconds.

| `Method` | A sample is flagged on a channel when |
| --- | --- |
| `"rms"` (default) | the running RMS (window `RmsWindowMs`, `NaN` = about 1 ms) rises `Threshold` robust SDs (1.4826 x MAD of that RMS) above the channel's own baseline. Polarity-blind |
| `"mad"` | \|x − median\| / (1.4826 x MAD) > `Threshold` |
| `"microvolts"` | \|x\| > `Threshold` microvolts |
| `"commonmode"` | \|mean across channels\| > `Threshold` microvolts; flags all channels at once |

Combination, in order: a sample is flagged overall when at least `min(MinChannels, nChan)` channels exceed at the same time (`MinChannels` is ignored for `"commonmode"`); flagged runs separated by at most `MergeGapMs` of clean signal are stitched into one; each run is then padded by `PadMs` on both sides.

`Threshold` left at `NaN` defaults to 9 for `"rms"`, 8 for `"mad"` and 1500 for `"microvolts"` and `"commonmode"`. `Fs` defaults to `ds.Fs`; without a usable rate it errors `EphysDataset:detectArtifacts:NoFs`.

`stats` holds `method`, `threshold`, `rmsWindowMs` (the window after rounding to samples), `minChannels`, `mergeGapMs`, `padMs`, `fraction`, `numIntervals` and `channelExceedCounts` (per channel, counted **before** the `MinChannels` combination).

### blankArtifacts

`X = ds.blankArtifacts(X, mask, Fill=...)` replaces the flagged rows on every channel. `Fill` is `"zero"` (default), `"hold"` (repeat the last clean sample, 0 when the run starts at row 1) or `"nan"`. A mask whose length does not match `X` raises `EphysDataset:blankArtifacts:SizeMismatch`. NaN-filled samples are excluded from `detectSpikes` noise estimates and never cross threshold.

### analyzeArtifacts

`summary = ds.analyzeArtifacts(Name=Value)` streams the whole recording, runs `detectArtifacts` on each chunk and accumulates statistics **without writing anything**. It is what the app's Artifacts tab previews. Detection parameters default to `ArtifactConfig`; per-call options override them.

`summary` fields: `method`, `threshold`, `rmsWindowMs`, `mergeGapMs`, `minChannels`, `padMs`, `fs`, `nSamples`, `durationSec`, `nChan`, `channelNames`, `channelCounts`, `channelPct`, `nBlanked`, `fraction`, `pctDuration`, `nIntervals` (summed per chunk) and `files`.

### artifactIntervals

`iv = ds.artifactIntervals(Name=Value)` returns the merged `[k x 2]` list of periods (seconds) that `runSpikeInterface` hands to SpikeInterface `silence_periods`:

- every period in `ManualArtifacts`, **always**, plus
- automatic intervals from the same chunked detector, each chunk shifted by the running sample offset.

Whether the detector runs at all:

| `IncludeAuto` | Effect |
| --- | --- |
| omitted / `[]` | follows `ArtifactConfig.Enabled` |
| `true` | detector runs **even when** `ArtifactConfig.Enabled` is false |
| `false` | detector is skipped **even when** `ArtifactConfig.Enabled` is true |

Merging sorts the periods and joins any that overlap or touch. Periods with `tEnd <= tStart` are **dropped**, which includes a one-sample automatic detection: with `t = row/Fs` a single flagged sample gives `t_on == t_off`, so it never reaches the silence list.

`Filter`, `FilterType`, `FilterCutoff` and `FilterOrder` default to the `ArtifactConfig` fields here and in `analyzeArtifacts`, so the preview and the run detect on the same signal. `UseParallel`, `MaxWorkers`, `MaxChunkSamples`, `Files` and `ProgressFcn` behave as in `detectSpikes`; the result is identical either way. The worker rules are under [Parallel chunk processing](#parallel-chunk-processing); the fall-back warnings here are `EphysDataset:artifactIntervals:SerialFallback` and `EphysDataset:analyzeArtifacts:SerialFallback`.

Detection is **per chunk**: the robust baseline (median / MAD) is computed inside each chunk and runs are not stitched across chunk boundaries.

### Manual periods

- `ds.addArtifact(t0, t1)` appends `[t0 t1]` seconds, clamps negatives to 0, ignores a zero-width period, then sorts and merges overlapping or touching periods so the list stays minimal.
- `mask = ds.manualArtifactMask(nSamp, sampleOffset, Fs)` returns the per-block logical mask `toBin` uses. A period `[a b]` covers the absolute 0-based samples `ceil(a*Fs) … floor(b*Fs)`, mapped into the block and clamped to it. A fifth argument `iv` masks that `[k x 2]` list instead of `ManualArtifacts`.
- Manual periods survive a rescan through the manifest.

### Explicit interval lists and the silencing limit

`toBin`, `runKilosort`, `runSpikeInterface` and `spikesToMat` take an `ArtifactIntervals` option resolved by the private helper `explicitIntervals`: the default `NaN` means "work it out from the dataset" (`artifactIntervals()`, or for `toBin` the manual periods plus its own detector), `[]` means "silence nothing", and anything else must be a `[k x 2]` list of seconds (`EphysDataset:BadArtifactIntervals`). The default is a scalar `NaN` because every empty `k x 2` matrix compares equal, so an empty default could not be told apart from an explicit empty list.

`[share, covered] = EphysDataset.silencedFraction(iv, duration)` (static) clips the intervals to `[0 duration]` and returns the covered seconds of their union and that as a share of `duration` (`NaN` when the duration is unknown). Sorting refuses to zero more than `EphysDataset.MaxSilencedFraction` (0.5) of a recording, because Kilosort4 then finds no spikes and fails deep inside its template SVD: `runKilosort` raises `EphysDataset:runKilosort:MostlySilenced` before writing the `.bin`, and `run_si_ks4.py` applies the same limit (`MAX_SILENCED_FRACTION`) before `silence_periods`.

### Default artifact configuration

`EphysDataset.defaultArtifactConfig()`:

| Field | Default | Meaning |
| --- | --- | --- |
| `Enabled` | `false` | `toBin` blanks, and `artifactIntervals` includes auto detections, only when true |
| `Method` | `"rms"` | detector method |
| `Threshold` | `9` | robust SDs (microvolts for `"microvolts"` / `"commonmode"`) |
| `RmsWindowMs` | `NaN` | running-RMS window in ms; `NaN` = about 1 ms |
| `MergeGapMs` | `0` | stitch gaps up to this length |
| `MinChannels` | `2` | channels that must exceed at once |
| `PadMs` | `0` | expand each run by this much on both sides |
| `Filter` | `false` | detect on a filtered view of each chunk |
| `FilterType` / `FilterCutoff` / `FilterOrder` | `"highpass"` / `300` / `4` | the filter used when `Filter` is on |

`EphysDataset.normalizeArtifactConfig(cfg)` fills missing fields from these defaults and drops unknown ones.

`EphysDataset.resolveFilterOptions` merges per-call filter options over a config. Its real signature takes the four values positionally:

```matlab
[useFilter, fType, fCut, fOrd] = EphysDataset.resolveFilterOptions(cfg, filt, fType, fCut, fOrd);
```

An empty `filt`, an empty `fType`, an empty `fCut` or a `NaN` `fOrd` takes the config's value. With filtering enabled, a non-positive or non-finite cutoff raises `EphysDataset:resolveFilterOptions:Cutoff` and a non-integer or non-positive order raises `:Order`.

> **`toBin` blanks on a different signal.** `toBin`'s automatic blanking takes the detection parameters (`Method`, `Threshold`, `RmsWindowMs`, `MergeGapMs`, `MinChannels`, `PadMs`) from `ArtifactConfig` but **ignores its `Filter*` fields**: it detects on whatever the chunk looks like after `toBin`'s own `Filter` option, which is off by default. With `ArtifactConfig.Filter=true`, the blanking of a direct `toBin()` call can therefore differ from the `analyzeArtifacts` preview and from `artifactIntervals`. Neither sorting engine is affected: `runSpikeInterface` silences the `artifactIntervals` list, and `runKilosort` passes that list to `toBin` as `ArtifactIntervals`, which replaces both the detector and the manual periods.

## Spike detection

`[ts, wf, info] = ds.detectSpikes(X, Name=Value)` detects in an in-memory `[nSamples x nChan]` microvolt block; `ds.detectSpikes()` (with `X` omitted or `[]`) detects over the whole recording by streaming it. Both run the same detector — simple voltage thresholding, each channel independently — with the same options, and neither modifies `X` or anything on disk.

- `ts` is a `{1 x nChan}` cell array of spike times in seconds, always a cell array even for one channel.
- `wf{c}` is `[nSpikes x nWin]` microvolts, rows in the same order as `ts{c}`.
- `info` reports the parameters actually used plus per-channel thresholds, noise estimates, indices, amplitudes and counts.

Pipeline, in order: band-pass filter (a copy) → per-channel threshold → threshold crossings → align each crossing to its extremum → minimum detection period → optional amplitude ceiling → optional waveform extraction.

### Thresholds

Thresholds are computed per channel on the filtered trace and applied as a positive magnitude; `Polarity` (`"negative"` default, `"positive"`, `"both"`), not the sign of `Threshold`, sets the direction.

| `ThresholdMethod` | Threshold value | `Threshold` default |
| --- | --- | --- |
| `"mad"` (default) | `Threshold` x robust SD, `median(\|x − median(x)\|)/0.6745` | `4` |
| `"std"` | `Threshold` x `std(x)` | `4` |
| `"rms"` | `Threshold` x `sqrt(mean(x.^2))` | `4` |
| `"percentile"` | the `Threshold`-th percentile of \|x\|, in (0 100] | `99.9` |
| `"absolute"` | `Threshold` microvolts | none — required |

`"mad"` is the default because large spikes inflate `std` and `rms`, raising the threshold they should be measured against. A channel whose threshold works out non-positive or non-finite (flat or empty signal) gets `Inf`, so nothing is detected there rather than everything; it is listed in `info.degenerate` and warned about once (`EphysDataset:detectSpikes:DegenerateThreshold`). Non-finite samples are excluded from the noise estimates.

### Alignment and timestamps

For each crossing the extremum is taken over the run of above-threshold samples, extended to at least `AlignWindowMs` from the crossing. That sample is both the timestamp and the waveform centre, so two crossings that align to one extremum collapse into a single event (`MinPeriodMs` is floored at one sample, so exact duplicates always go). `MinPeriodMs` is then applied greedily, keeping the **earlier** of two events closer than the period. `Align` can also be `"peak"`, `"extremum"` (largest \|x\|, the partner of `Polarity="both"`) or `"none"` (the crossing sample itself).

Timestamps are `t = (row − 1)/Fs + TimeOffset` — the convention of `readData`'s `t` and of Kilosort / phy sample indices, and one sample earlier than the `t = row/Fs` used for digital events and `detectArtifacts` intervals. `info.index` holds the 1-based rows.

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

`ds.detectSpikes()` streams the recording through `streamPlan` / `readChunkUV`, so every layout and reader works and only one chunk plus its context is in memory at a time — though the timestamps, and the waveforms when asked for, accumulate for the whole recording.

- **Chunk boundaries are not detection boundaries.** Each chunk is detected together with `EdgePadMs` of real data carried over from the previous chunk, and the last `EdgePadMs` of each chunk is held back and reported with the next. Every event therefore has at least that much genuine signal on both sides for filter settling, the extremum search and its waveform window (only the first and last samples of the recording can truncate one), the reported regions tile the recording exactly so nothing is detected twice, and `MinPeriodMs` is re-applied across the joins.
- `EdgePadMs` defaults to 10 ms and is always raised to at least the waveform window, the alignment window and the minimum detection period.
- **Thresholds are still estimated per chunk** (`info.thresholdScope` is `"chunk"`): `info.threshold`, `info.noise` and `info.degenerate` become `[nChunks x nChan]`. Use `ThresholdMethod="absolute"` for one fixed threshold in microvolts across the whole recording.
- `info.index` holds recording-global 1-based sample indices and `ts` recording-relative seconds.
- `Files` (traditional format only), `ChannelOrder`, `MaxChunkSamples`, `EdgePadMs`, `ProgressFcn`, `UseParallel` and `MaxWorkers` apply only here; passing any of them with a data block raises `EphysDataset:detectSpikes:BlockOption`, and passing `Fs` without a block raises `:FsNotAllowed`.

### Parallel chunk processing

`UseParallel=true` runs the chunks on a process pool (the open one, else one sized to the cap). The result is identical to the serial run, because both go through the same per-chunk function. The worker cap is derived in one place, [`parallelChunkPool`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/%40EphysDataset/private/parallelChunkPool.m), from memory: roughly `copies` double-precision chunks per in-flight chunk (5 for artifact detection, 6 for spike detection, which also reads context), reserving `max(2 GB, 10% of available)` for the client, then capped by `MaxWorkers` and by the pool size. On a 32 GB machine with 60-second 64-channel chunks that is 4-5 workers, well below a default 12-worker pool.

It falls back to serial, with `EphysDataset:<method>:SerialFallback` naming the reason, when a chunk's sample count is unknown, the channel count is unknown, `MaxWorkers < 2`, the Parallel Computing Toolbox is missing, memory allows fewer than two workers, no pool could be opened, the open pool is a thread pool (refused rather than run slowly), or the pool has one worker. A **single-chunk plan runs serially with no warning**: the callers only consult the pool helper when there is more than one chunk.

`ProgressFcn(i, nChunks, chunkName)` is called before each chunk when serial, and on the client as each chunk finishes when parallel (`i` is then the number done). Throwing from it aborts the run and cancels the outstanding chunks — how the pipeline implements Cancel.

### info fields

`fs`, `nSamples`, `nChan`, `durationSec`, `channelNames`, `filterApplied`, `band`, `filterOrder`, `polarity`, `thresholdMethod`, `thresholdInput`, `threshold`, `noise` (NaN for `"percentile"` / `"absolute"`), `degenerate`, `align`, `alignWindowMs`, `alignWindowSamples`, `minPeriodMs`, `minPeriodSamples`, `windowMs`, `windowSamples`, `waveformTimeMs`, `waveformSource`, `waveformsExtracted`, `edgeHandling`, `count`, `rate`, `index`, `amplitude` (signed filtered microvolts at each aligned sample), `rejectedIndex` / `droppedEdgeIndex`, `nEdgeWindows`, `nRejectedAmplitude`, `maxAmplitudeUV`, `timeOffset`. Millisecond fields report the values **after** rounding to samples.

Whole-recording mode drops `rejectedIndex` / `droppedEdgeIndex` (they are chunk-local) and adds `source` (`"recording"`), `thresholdScope` (`"chunk"`), `edgePadMs` / `edgePadSamples`, `chunks` (name, sampleOffset, nSamples per chunk read) and `files`.

```matlab
ts = ds.detectSpikes();                                    % whole recording, timestamps only
[ts, wf, info] = ds.detectSpikes(ThresholdMethod="absolute", ...
    Threshold=60, ChannelOrder=1:16, UseParallel=true);

d = ds.readData();                                         % or one in-memory block
[ts, wf, info] = ds.detectSpikes(d.amplifier, Band=[300 6000], Threshold=4.5);
plot(info.waveformTimeMs, wf{1}(1:50,:).');

ts = EphysDataset().detectSpikes(X, Fs=30000);             % any microvolt matrix
```

This is a threshold detector, not a sorter: it does not cluster, and a spike seen on several channels is detected once per channel.

## Kilosort4

There are two engines, picked in the pipeline by `Sorting.Engine` ([pipeline config](API-EphysPipelineConfig), [Sorting tab](Sorting-Tab)):

| `Sorting.Engine` | Method | What it does |
| --- | --- | --- |
| `"spikeinterface"` (default) | `runSpikeInterface` | SpikeInterface reads the raw recording, applies the `SIConfig` preprocessing, silences the artifact periods and runs Kilosort4 |
| `"kilosort"` | `runKilosort` | writes the recording to a `.bin` (`toBin`, blanking the artifact periods), then runs Kilosort4 natively on it, with no SpikeInterface and no `SIConfig` preprocessing |

Both get the config's typed Kilosort4 settings as `ExtraSettings` and the same artifact list.

Both launch Python through `system()` (never MATLAB's `pyenv`) as `"<PythonExe>" "<script>" "<config>"`, or `conda run -n <CondaEnv> "<PythonExe>" "<script>" "<config>"` when `CondaEnv` is set, with `--device <torch device>` appended when the run has a device. Both copy the checked-in driver script into the run folder. With `Launch=false` they write every file of the run (the `.bin` included) and return; `launchSorting(result, Wait=, Device=)` starts it later. That is how the pipeline waits for a free slot between writing a run and starting it, and how the app's monitor starts queued runs. `launchSorting` deletes any stale `ks4_status.json` and `ks4_exit.txt` first. With `Wait=true` (the default) output is captured and written to `ks4_run.log` after the process exits; with `Wait=false` the process is detached, output is redirected to `ks4_run.log` with `PYTHONUNBUFFERED=1`, `result.background` is true and `result.status` is the **launcher's** status, not Kilosort4's exit code. Either way the Python driver writes `ks4_status.json` (`state` `"done"` or `"error"`) when it finishes. See [Python drivers](Python-Drivers).

### runSpikeInterface

`result = ds.runSpikeInterface(Name=Value)` writes no `.bin`. It writes `si_config.json` and a copy of [`run_si_ks4.py`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/%40EphysDataset/run_si_ks4.py) into `kilosortDir()` (`<outputFolder>/kilosort4`) and runs it. The script reads the raw recording with SpikeInterface, attaches the probe, applies the `SIConfig` preprocessing plus artifact silencing, and runs Kilosort4 through `run_sorter` into `<kilosort4>/si`; the phy files land in `<kilosort4>/si/sorter_output`.

- The reader describes the recording for the driver (`siRecordingSpec`): Intan files, the universal binary file, or an Open Ephys session (Binary, Open Ephys format, or NWB, which needs `h5py` in the sorting environment), one segment per Open Ephys recording, concatenated. The driver renames the channels to `ChannelNumbers`, so the probe `chanMap` is matched to hardware numbers, not positions.
- `ProbeFile`, `ExcludeChannels`, `PythonExe`, `CondaEnv`, `Fs`, `NChan`, `SIConfig` and `Files` default to the dataset's properties; `ResultsDir` defaults to `kilosortDir()`.
- `ArtifactIntervals` defaults (`NaN`) to `ds.artifactIntervals()`; `[]` silences nothing. When `ArtifactConfig.Enabled` is on, the default scans the **whole recording in MATLAB** before Python is launched, even for a background run. The driver refuses a list covering more than `MaxSilencedFraction` of the recording.
- `ExtraSettings` are Kilosort4 settings passed to `run_sorter`. If `SIConfig.CommonReference` is on and `ExtraSettings` has no `do_CAR`, `do_CAR=false` is added so Kilosort4 does not re-reference.
- `DryRun=true` writes the config and the script and builds the command without launching anything — the cheapest way to check a configuration.
- `result` fields: `status`, `command`, `stdoutLog`, `scriptPath`, `settingsPath` (the `si_config.json`), `resultsDir` and `runDir` (both the `kilosort4` folder), `sorterDir`, `probeFile`, `excludeChannels`, `dryRun`, `wait`, `statusFile`, `background`.

`EphysDataset.defaultSIConfig()` (the fields map to `si_config.json`'s `preprocessing`):

| Field | Default | Meaning |
| --- | --- | --- |
| `Filter` | `false` | `bandpass_filter` before sorting; off because Kilosort4 high-passes internally |
| `FilterFreqMin` / `FilterFreqMax` | `300` / `6000` | band edges when `Filter` is on |
| `CommonReference` | `false` | global `common_reference` |
| `ReferenceOperator` | `"median"` | or `"average"` |
| `DetectBadChannels` | `true` | run `detect_bad_channels` |
| `BadChannelMethod` | `"coherence+psd"` | also `"std"`, `"mad"`, `"neighborhood_r2"` |
| `BadChannelAction` | `"remove"` | or `"interpolate"` |

`EphysDataset.normalizeSIConfig(cfg)` fills missing fields and drops unknown ones.

### The native engine: toBin and runKilosort

`info = ds.toBin(Name=Value)` streams the recording to `BinFile` (or a `BinFile=` override): a headerless little-endian file with the channel index varying fastest, one chunk in RAM at a time. Per chunk, in order:

1. read microvolts (`readChunkUV`);
2. check the channel count (`EphysDataset:toBin:ChannelMismatch` if it changes, because a flat `.bin` cannot represent a mid-recording change);
3. reorder / subset with `ChannelOrder` (`:BadChannelOrder` when out of range);
4. filter, if `Filter=true` — **off** by default, since Kilosort4 filters internally;
5. detect and zero artifacts, if `Blank=true` or `ArtifactConfig.Enabled` (see the caveat above) — skipped when `ArtifactIntervals` is given;
6. zero `ManualArtifacts` — or, when given, the `ArtifactIntervals` list instead — mapped with the running sample offset;
7. compute `Scale * x + Offset`, count out-of-range samples, cast, write.

With the default `Scale = 1/0.195`, microvolts are converted back to native int16 ADC counts. For integer dtypes, values outside the class range are **clipped** by the cast; the count is `info.nClipped` and raises `EphysDataset:toBin:Clipping`.

`FilterEdgeMode="overlap"` prepends the previous chunk's last `OverlapSamples` **raw** samples before filtering and then discards them. `OverlapSamples` defaults to `0`, so `"overlap"` does nothing until you set it.

`info` fields: `filename`, `dtype`, `nChan`, `nSamples`, `fs`, `scale`, `offset`, `byteOrder`, `nClipped`, `nManualArtifacts`, `nManualBlanked`, `nAutoBlanked`, `autoArtifact` (the settings used plus `nBlanked`, `fraction`, `pctDuration`, `nIntervals`, `channelCounts`), `nBytes`, and `metaFile` when `WriteMeta` is true. The sidecar `<name>.json` is bookkeeping only; Kilosort4 does not read it ([File formats](File-Formats)).

`info = ds.matrixToBin(X, Name=Value)` writes an in-memory `[nSamples x nChan]` microvolt matrix by delegating to [`matrix2kilosort`](https://github.com/dstolz/ephys_analysis/blob/main/matrix2kilosort.m) with the dataset's `Scale` / `Dtype` / `Fs`. For the same data and options it produces a file byte-identical to `toBin`.

`result = ds.runKilosort(Name=Value)` is the `"kilosort"` engine. Unless `BinFile` names an existing `.bin` to sort as is (`EphysDataset:runKilosort:BinMissing` when it does not exist) or `DryRun=true`, it first writes `BinFile` from the recording: it resolves `ArtifactIntervals` (default `NaN` = `ds.artifactIntervals()`, `[]` = none), refuses a list covering more than `MaxSilencedFraction` of the recording (`EphysDataset:runKilosort:MostlySilenced`) and calls `toBin(ArtifactIntervals=iv)`. It then writes `settings.json` and a copy of [`run_ks4.py`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/%40EphysDataset/run_ks4.py) into `ResultsDir` (default `kilosortDir()`) and calls `kilosort.run_kilosort`; the phy output lands directly in that folder.

- A run into the default `kilosortDir()` first deletes a SpikeInterface run's `si/` subfolder there, so `kilosortResultsDir()` finds this run rather than the older one.
- The probe's `chanMap` indexes `.bin` rows (0-based) directly. Unlike `runSpikeInterface`, sites are not matched to channels by `ChannelNumbers`, so a recording with a channel disabled at acquisition needs a probe that already accounts for the gap.
- `n_chan_bin` and `fs` resolve in this order: options, then the `.bin` JSON sidecar, then `NumChannels` / `Fs`.
- `data_dtype` in `settings.json` is `ds.Dtype`, so a `.bin` written with a `Dtype=` override needs a matching dataset `Dtype`.
- `run_ks4.py` passes `run_kilosort` keyword arguments found in the settings (`do_CAR`, `invert_sign`, `bad_channels`, ...) as arguments, drops keys Kilosort4 does not recognise (logged, and listed as `dropped_params` in `ks4_status.json`) and records `num_units`.
- A probe channel count that disagrees with `n_chan_bin` only warns (`EphysDataset:runKilosort:ProbeChannelMismatch`).
- `result` fields: `status`, `command`, `stdoutLog`, `scriptPath`, `settingsPath`, `resultsDir` and `runDir` (the same folder), `binFile`, `probeFile`, `excludeChannels`, `nExcludedChannels`, `dryRun`, `wait`, `statusFile`, `background`.

### Channel exclusions

`ExcludeChannels` holds 1-based indices into the recording's amplifier channels (the `.bin` row order). What happens to them depends on the engine:

| Engine | Handling |
| --- | --- |
| `runKilosort` (`.bin`) | writes a **derived probe** `<probe>_excluded.json` into the results folder with every site whose `chanMap + 1` is excluded removed from `chanMap`, `xc`, `yc` and `kcoords`. `n_chan` is unchanged, the channels stay in the `.bin`, and the original probe file is never modified. A probe with neither `chanMap` nor `xc` cannot be reduced, so the full probe is used with a warning |
| `runSpikeInterface` | passes them as 0-based positions (`exclude_channels`) to `run_si_ks4.py`, which **unions** them with the automatically detected bad channels and applies `SIConfig.BadChannelAction` to all of them. With `"interpolate"`, manually excluded channels are interpolated rather than removed. If the union covers every channel nothing is removed and the driver logs a warning |

## Sorted output

| Method | Returns |
| --- | --- |
| `kilosortDir()` | `<outputFolder>/kilosort4`, where both engines keep their bookkeeping |
| `kilosortResultsDir()` | the first of `<kilosort4>/si/sorter_output`, `<kilosort4>/sorter_output`, `<kilosort4>` that holds a `params.py`; `kilosortDir()` when none does |
| `sortingResultsDir()` | the folder **associated** with the dataset: `SortingDir` when set (a folder chosen anywhere), else `kilosortResultsDir()` |
| `hasPhyOutput()` | that folder holds `params.py` |
| `hasKilosortResults()` | that folder holds `spike_clusters.npy` |
| `EphysDataset.resolvePhyDir(folder)` | static; accepts the results folder, a `kilosort4` folder or a dataset output folder and returns the one holding `params.py`, or `folder` unchanged |

`sortingStruct()` is the manifest block for the association: `results_dir`, `source` (`"manual"` when `SortingDir` is set, else `"auto"`), `curated` (a phy `cluster_group.tsv` exists), `num_units` (rows of the label table) and `updated` (the `spike_clusters.npy` timestamp). A manual folder is restored on the next scan as long as its `params.py` still exists.

### Reading sorted units

`[units, info] = EphysDataset.readPhyUnits(resultsDir, Name=Value)` is the single reader of phy-format sorter output; `[units, info] = ds.readSortedUnits(Name=Value)` wraps it with the dataset's defaults. The Review tab, `ChronuxDataset.spikes`, `spikesToMat` and both exporters all read through it, so they agree on labels, times, channels and notes.

The two option sets differ:

| Option | `readSortedUnits` | `readPhyUnits` |
| --- | --- | --- |
| results folder | `ResultsDir` option, default `sortingResultsDir()` | the required first argument |
| `Groups` | `[]` = all | `[]` = all |
| `IncludeNoise`, `Templates`, `FullTemplates` | `false`, `true`, `false` | same |
| `ChannelMap` | `[]` = worked out from the run | same |
| `ChannelNumbers` | not an option: always `ds.ChannelNumbers` | `[]` = `0..n_chan-1`; maps SpikeInterface runs back to recording channels |
| `ChannelNames` | not an option: always `ds.NativeNames` | `[]`; only fills `channelName` |
| `ProbeFile` | not an option: always `ds.ProbeFile` | `""` |
| `Identity` | not an option: always `ds.unitIdentity()` | `struct([])` = labels without the recording |
| `FsFallback` | `NaN` → `ds.Fs` | `NaN` = error rather than a silent 30 kHz |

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
| `channel`, `channelName`, `channelNumber` | 1-based peak **recording** channel, its native name (`""` without `ChannelNames`) and its hardware number, the probe `chanMap` value (`NaN` without `ChannelNumbers`) |
| `ksChannel` | peak channel among the sorted channels |
| `shank` | from `channel_shanks.npy` (0 when absent) |
| `peakX`, `peakY` | site position of the peak channel in probe units (um), from `channel_positions.npy` |
| `x`, `y` | template centre: site positions weighted by the template's peak-to-peak amplitude, over the channels on the peak channel's shank with at least 25% of the peak amplitude (`NaN` without templates or positions) |
| `nSpikes`, `samples`, `times` | spike count, 0-based int64 samples, and `samples / fs` (recording-relative, the same clock as `readData`'s `t`) |
| `amplitude`, `contamPct` | `cluster_Amplitude.tsv` (else the median of `amplitudes.npy`), `cluster_ContamPct.tsv` |
| `templateWaveform`, `templateFull`, `templateTimeMs` | peak-channel template (unwhitened when `whitening_mat_inv.npy` exists, scaled by the unit's median amplitude), every channel's template (`FullTemplates`), and the time axis |

Per-run scalars on the same struct: `fs`, `resultsDir`, `engine` (`"spikeinterface"` / `"legacy"` for a native `runKilosort` run / `"unknown"`), `groupSource` (`"phy"` when `cluster_group.tsv` exists, else `"kilosort"` from `cluster_KSLabel.tsv`, else `"none"`), `curated`, `labelFile`, `durationSec` (the last spike), `nChannelsSorted`, `channelMap`, `channelMapSource` (`"manual"` / `"probe"` / `"channel_map.npy"` / `"identity"`) and `readAt`.

The second output `info` carries the per-spike arrays for plotting: `spikeSamples`, `spikeClusters`, `spikeAmplitudes`, `spikeUnitIdx` (row into `units`, 0 when the cluster was dropped by the filters), `chanShanks`, `chanPos` and `nUnitsInFile`.

Raw waveforms at the sorted spike times are not extracted; `templateWaveform` is the template. [`unitTable`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/unitTable.m) turns one or more `units` structs or saved files into a table.

Errors: `EphysDataset:readPhyUnits:NoResultsDir`, `:NoOutput`, `:NoSampleRate`, `:Mismatch`, `:NoClusterLabels`, `:NoGroupMatch`, `:BadIdentity`. Warnings: `:OtherGroup`, `:FsFallback`, `:ChannelMapSize`, `:ChannelMapFallback`.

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

- `id = EphysDataset.nameIdentity(name, pattern)` (static, never throws) parses a name with [`parseNameTokens`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/parseNameTokens.m) and returns `subject`, `recordingStart` (datetime, to the second), `labelSuffix` (`"<subject>_<yyMMdd>T<HHmm>"`), `ok`, `reason` (`""`, `"pattern"`, `"nomatch"`, `"subject"`, `"datetime"`) and `message`.
- The pattern needs a `SubjectID` token and `Date` + `Time` tokens whose formats give year, month, day, hour (`H`) and minute. Two-digit years are 2000-2099. A subject may not contain `_` or white space.
- A lab-wide subject prefix goes in as literal text so it stays out of the label: with `"SUBJ-ID-{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}"`, the recording `SUBJ-ID-1255_260908_103949` has subject `1255`; with the default pattern the same name has subject `SUBJ-ID-1255`.
- `id = ds.unitIdentity()` applies `NamePattern` to `Name`, strips `ok` / `reason` / `message` and adds `datasetKey` (`DatasetKey`, else the normalized absolute folder). When the name cannot label units it throws `EphysDataset:unitIdentity:Pattern`, `:NoMatch`, `:Subject` or `:DateTime`.
- Open Ephys session folders are named differently; their pattern is `OpenEphysReader.DefaultNamePattern`, `"{SubjectID}_{Date:yyyy-MM-dd}_{Time:HH-mm-ss}*"`. The date and time values are joined with a space before parsing, so formats that both use `-` do not run together.
- The recording time comes from the **name** (Intan RHX and Open Ephys name the recording from its start), not from `AcqDate`, which is a file time.
- Two recordings of one subject starting in the same minute would share labels. `EphysProject.unitIdentities` reports them as `collision`, and the pipeline's `plan()` stops the steps that would write those units.

### Unit notes

Per-unit notes live next to the sort in `cluster_notes.tsv` (`EphysDataset.UnitNotesFile`), phy's format for a custom cluster label: a `cluster_id<TAB>notes` header and one row per cluster. Type them in phy (label a cluster with the field `notes`) or in the Notes column of the app's Review tab; every read picks them up as `units.notes`.

- `file = EphysDataset.writeUnitNotes(resultsDir, unitIds, notes)` sets the notes of those clusters, keeps the other rows, turns tabs and line breaks into spaces and removes the row of an empty note. Errors `:Size`, `:NoResultsDir`, `:Write`.
- `[ids, notes, file] = EphysDataset.readUnitNotes(resultsDir)` reads them, returning empty outputs when there is no file.

## Derived signals

`[Y, ev, info] = ds.deriveSignals(Name=Value)` reads the whole recording through `readData(Precision="single")` and derives the continuous signals named in `dataTypeOut` (any of `"LFP"`, `"MUA"`, `"SPIKE"`, `"AUX"`; default `"LFP"`). [`intan2matlab`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/intan2matlab.m) is a thin wrapper around it and works through any reader.

Processing order:

1. **Read** — the whole recording as single, only `keepAmpChannels` and in that order, with `IncludeAux` only when `"AUX"` was requested. Digital events are extracted here at the original rate, named by `labelField` (`"custom"` default, or `"native"`; it also picks the channel and aux labels) and `lineNames` (see [Digital-line naming](#digital-line-naming)), then passed through `digitalLinePolarity`, so lines listed in `invertedLines` report their **low** runs (onset = falling edge). `info.invertedLines` lists the lines actually inverted.
2. **AUX** — the aux (accelerometer) inputs are taken unprocessed, `[nSamples x nAux]` single **volts** at their own rate. A recording without aux inputs leaves `Y.AUX` empty, omits `info.AUX` and warns `EphysDataset:deriveSignals:NoAux`.
3. **LFP** — `resample` to `LFP_Fs`, then, only when `LFP_bpLoHi` is not `[0 Inf]` or `LFP_NotchHz` is non-empty, a 4th-order Butterworth high-/low-/band-pass and a 2nd-order band-stop per notch frequency, designed and applied **at `LFP_Fs`** with `filtfilt`.
4. **MUA** — 4th-order Butterworth band-pass `MUA_bpLoHi` at the original rate (`filtfilt`), `abs`, `resample` to `MUA_Fs`, then `movmean` with a window of `round(MUA_Fs / MUA_IntegrationHz)` samples.
5. **SPIKE** — `resample` to `SPIKE_Fs` (skipped when `Inf` or equal to the original rate), then a 4th-order Butterworth band-pass `SPIKE_bpLoHi` designed at `SPIKE_Fs`.
6. **Bad channels** — the listed columns of every derived signal are set to `NaN` and filled with `fillmissing(..., 'makima', 2)`: interpolation across **neighbouring columns in the kept order**, not probe geometry. A negative scalar `-z` auto-flags channels with `abs(zscore(rms(Y.LFP))) > z`, computed on the LFP after any LFP filtering, so it requires `"LFP"` (else `:AutoBadChannelsNeedLFP`) and `zscore`.
7. **Remap** — `channelRemap` reorders the columns of LFP, MUA and SPIKE, and `info.labels` is reordered to match.

Steps 6 and 7 do **not** touch `Y.AUX`: the aux inputs are unaffected by `keepAmpChannels`, `badChannels` and `channelRemap`.

`info` holds `recordingFolder`, `filenames`, `recordingFormat`, `labels` (in `Y` column order), `origFs`, `invertedLines`, one sub-struct per requested signal (`LFP`: `Fs`, `bpLoHi`, `NotchHz`, `NotchBW`, `filter` text, `time`; `MUA`: `Fs`, `IntegrationHz`, `bpLoHi`, `time`; `SPIKE`: `Fs`, `time`; `AUX`: `Fs`, `labels`, `units` = `"volts"`, `time`), and `importOptions` — the options actually used, with `SPIKE_Fs` replaced by `origFs` when it was `Inf` and `badChannels` by the channels actually interpolated. Each `time` vector is `(0:n-1)'/Fs`.

Options are validated before any data is read; band edges are checked against the header rate and again against the rate actually read if the two differ. Errors use `EphysDataset:deriveSignals:*`.

`filtfilt` IIR filtering leaves edge transients at the start and end of the recording: up to about 2 s at each end for a 1 Hz LFP high-pass, longer for lower cut-offs. The interior is unaffected.

### toMat

`out = ds.toMat(Name=Value)` runs `deriveSignals` once and saves `Y`, `events`, `info` and a `conversion` provenance struct. `File` defaults to `<outputFolder>/<Name>_extract.mat`.

With `SeparateFiles=true` it writes one file per requested type, named by `EphysDataset.signalFiles`: `<File without .mat>_<TYPE>.mat`, e.g. `SUBJ-ID-1255_260908_103949_extract_LFP.mat`. Each per-type file has the same variables, but `Y` holds only that signal (the other `Y` fields are `single([])`) and `info` only that signal's sub-struct, so any reader of the combined file reads it too. A requested `AUX` that the recording does not have gets **no** `_AUX` file — which is why `EphysDataset.recordedSignalFiles(files)` exists: it drops a missing `_AUX.mat` from a list of expected signal files and keeps every other name whether it exists or not.

`out` fields: `file` (one per file written), `types` (the signal type of each file when `SeparateFiles`, else the types in the one file joined with `+`), `bytes` (per file), `seconds`, `matVersion`, `recordingFormat`, `origFs`, `signals` (struct array of `name`, `nSamples`, `nChannels`, `class`, `Fs`), `events` (struct array of `name`, `count`) and `badChannels` (the channels actually interpolated).

Errors: `EphysDataset:toMat:Exists` when any target exists and `Overwrite` is off, `:MkdirFailed`, and `:ProgressFcn` when a `ProgressFcn` is buried inside `SignalOptions` instead of being passed to `toMat`. `ProgressFcn(nDone, nTotal, message)` counts the save as one extra step; it may throw to abort, and once the file is complete a throw from the final "Done" notification is ignored.

### saveAtomically

`EphysDataset.saveAtomically(outFile, S, matVersion)` is the writer behind `toMat`, `spikesToMat`, `behaviorToMat` and every `export<Format>` method, `exportEpochs` included. It saves the fields of `S` to `~<name>.partial.mat` next to the target and renames it into place only after `save()` finished **without any warning** and every variable is confirmed present with `whos -file`. Otherwise the partial file is deleted and the error propagates, so a failed or cancelled run never leaves a complete-looking file. (`save()` reports a variable it could not store — for example over 2 GB with `-v7` — as a warning and omits it; that is treated as a failure here.)

| Error | Raised when |
| --- | --- |
| `EphysDataset:saveAtomically:MkdirFailed` | the output folder could not be created |
| `EphysDataset:saveAtomically:SaveWarning` | `save()` raised a warning, so the output was discarded |
| `EphysDataset:saveAtomically:SaveIncomplete` | the saved file is missing a variable |
| `EphysDataset:saveAtomically:MoveFailed` | the partial file could not be renamed into place |

## Spikes file and exports

### spikesToMat

`out = ds.spikesToMat(Name=Value)` writes `<outputFolder>/<Name>_spikes.mat` with spike events from up to two sources:

| `Source` | Contents |
| --- | --- |
| `"detect"` (default) | threshold detection over the whole recording, one entry per channel |
| `"sorted"` | the associated units through `readSortedUnits` |
| `"both"` | both |

Variables: `detected` (`ts`, `wf`, `info`, `channels`, `channelNames`, and `detection` with the options used, `rejectArtifacts`, the `artifactIntervals` applied, `nRejectedArtifact` per channel and the `timeConvention` string), `units`, and `conversion`. A source that was not requested is `[]`, and the file is rewritten whole.

- `DetectOptions` is a struct of `detectSpikes` options. It may **not** contain `Fs`, `ChannelOrder`, `ProgressFcn` or `Files` (`EphysDataset:spikesToMat:DetectOption`) — pass `Channels` and `ProgressFcn` to `spikesToMat` itself. A `Channels` index above the channel count raises `:Channels`.
- `RejectArtifacts` (default true) drops detected events inside `ArtifactIntervals`, which defaults (`NaN`) to `ds.artifactIntervals()`; `[]` rejects nothing. Times, waveforms, indices, amplitudes and counts are all filtered together, and `info.rate` is recomputed.
- `Groups` (`["good" "mua"]`), `IncludeNoise` and `Templates` are the sorted-unit options.
- `out` fields: `file`, `bytes`, `seconds`, `source`, `matVersion`, `nChannels`, `nDetected` (per channel), `nRejectedArtifact` (per channel) and `nUnits`.

Behavior data is never stored here; it has its own file.

### exportChronux and exportFieldTrip

Both exporters resolve their inputs through the same private helper, `resolveExportInputs`, so they take the same options and agree on what they export ([Analysis toolbox exports](Analysis-Toolbox-Exports)).

| Option | Default | Meaning |
| --- | --- | --- |
| `File` | `<outputFolder>/<Name>_chronux.mat` / `_fieldtrip.mat` | target |
| `Extract` | `""` | `<Name>_extract.mat`, or the `<Name>_extract_<TYPE>.mat` files present; several files are merged (`Y` / `info` signals from every file, everything else from the first); a `toMat`-shaped struct also works |
| `Signals` | `[]` = all present | subset of `["LFP" "MUA" "SPIKE" "AUX"]` |
| `Units` | `[]` | the associated sorted units when present; a units struct; or `false` |
| `Groups` | `["good" "mua"]` | phy labels kept when reading units |
| `Detected` | `true` | `<Name>_spikes.mat` when present; a spikes file; a `detected` struct; or `false` |
| `Events` | `true` | include the digital-input events |
| `Overwrite`, `MatVersion` | `false`, `"-v7.3"` | |
| `Validate` | `true` | **`exportFieldTrip` only**: check the structures with `ft_datatype_raw` / `ft_datatype_spike` when FieldTrip is on the path |

`exportChronux` writes one struct per exported signal (`LFP`, `MUA`, `SPIKE`, `AUX`, each with `data`, `params`, `t`, `labels`, `info`, built by [`ChronuxDataset.continuous`](API-ChronuxDataset)), `sp` (sorted units in the `mtspectrumpt` point-process form) and `spDetected` (the same for detected spikes), plus `units`, `detected`, `events` and `export`. No Chronux function is called. `out`: `file`, `bytes`, `seconds`, `signals`, `nUnits`, `nDetectedChannels`, `sources`.

`exportFieldTrip` writes `data_LFP` / `data_MUA` / `data_SPIKE` / `data_AUX` raw structures, `spike`, `spikeDetected`, `event` and `export`, built by [`FieldTripExport`](API-FieldTripExport). FieldTrip is never required. `out`: `file`, `bytes`, `seconds`, `signals`, `nUnits`, `nEvents`, `validation`, `sources`. A structure the validator rejects warns `EphysDataset:exportFieldTrip:Validate` but is still written.

Shared error identifiers, with `<who>` either `exportChronux` or `exportFieldTrip`:

| Identifier | Raised when |
| --- | --- |
| `EphysDataset:<who>:NoExtract` | the extract file(s) do not exist — run `toMat` first |
| `EphysDataset:<who>:Extract` | `Extract` is neither a path nor a `toMat`-shaped struct, or a file has no `Y` / `info` |
| `EphysDataset:<who>:SignalMissing` | a requested signal is not in the extract |
| `EphysDataset:<who>:Units` | `Units` is not a units struct, `[]` or `false` |
| `EphysDataset:<who>:NoSpikes` | the named spikes file does not exist |
| `EphysDataset:<who>:Exists` | the target exists and `Overwrite` is off |

The formats are independent: no export is built from another, and nothing analysis-related is run. The pipeline's formats are listed in `EphysPipelineConfig.ExportFormats` (`"chronux"`, `"fieldtrip"`, `"epochs"`); a new format adds its name there and its own `export<Format>` method on the same pattern.

### eventEpochs and exportEpochs

`E = ds.eventEpochs(Name=Value)` cuts the derived signals, the sorted units and the detected spikes into one epoch per event and returns them in memory; `out = ds.exportEpochs(Name=Value)` saves the same struct as `<outputFolder>/<Name>_epochs.mat` (variables `epochs` and `export`). It is the `"epochs"` export format, and the app's "Epochs to workspace" button calls `eventEpochs` ([Export tab](Export-Tab)). Sample values are never changed: continuous epochs are cut by `ChronuxDataset.trials` and spike epochs by `ChronuxDataset.spikeTrials`.

Inputs resolve through `resolveExportInputs`, so `Extract`, `Signals`, `Units`, `Groups`, `Detected` and `Events` behave as in the [exporter table](#exportchronux-and-exportfieldtrip). The epoch options:

| Option | Default | Meaning |
| --- | --- | --- |
| `EventSource` | `"line"` | `"line"` a digital-input line, `"behavior"` the paired Epsych2 trials, `"times"` the `Times` option |
| `EventLine` | `""` | the line; `""` = `TrialConfig.TrialLine` when the extract has it, else the only line |
| `Times` | `[]` | onsets (s) for `"times"`, epoched in the order given (never sorted) |
| `Behavior` | `[]` | `<Name>_behavior.mat`, else the associated session with its recorded pairing; or a behavior file or `behaviorStruct` |
| `Window` | `[-0.2 0.5]` | `[tPre tPost]` seconds around each onset |
| `OnsetRule` | `"event"` | or `"sample"` (see `ChronuxDataset.trials`) |
| `Incomplete` | `"nan"` | a window past the recording: `"nan"` keeps it NaN-padded and flagged (`EpochComplete`), `"drop"`, `"error"` |
| `NonFinite` | `"keep"` | epochs holding NaN/Inf (for example blanked artifacts): `"keep"`, `"drop"`, `"error"` |
| `SpikeTimeBase` | `"onset"` | spike times relative to the onset, `"window"` start, or `"absolute"` recording time |
| `Class` | `"double"` | `"single"` or `"asis"` |
| `MinDurationSec` / `MaxDurationSec` | `0` / `Inf` | pulse-length filter for the `"line"` source |
| `File`, `Overwrite`, `MatVersion` | `<Name>_epochs.mat`, `false`, `"-v7.3"` | **`exportEpochs` only** |

`E` holds `event` (source, name, window, onsets / offsets / durations, recording range, what the selection left out), `trials` (a table, one row per epoch: `EpochIndex`, `EpochOnset`, `EpochOffset`, `EpochDuration`, `EpochComplete`, plus `EventIndex` or `BehaviorRow` and the behavior trial columns), `signals` (per signal `data` `[nTime x nEpochs x nChan]`, `t` relative to the onset, `fs`, `labels`, `units`, `info`), `units` and `detected` (per unit / channel `times` `{1 x nEpochs}` and `counts`), `spikes` (how times are stamped), `behavior` and `meta`. With `"drop"` a signal can hold fewer epochs than `trials` has rows; its `info.keptTrials` names them. `out`: `file`, `bytes`, `seconds`, `signals`, `nEpochs`, `nUnits`, `nDetectedChannels`, `eventSource`, `eventName`, `window`, `sources`.

Errors: `EphysDataset:eventEpochs:BadWindow`, `:NoSignals` (run `toMat` first), `:NoEvents`, `:EventLine`, `:NoOnsets`, `:NoBehavior`, `:NoPairing`, `:ColumnClash`; `EphysDataset:exportEpochs:Exists`.

## Behavior and trials

`BehaviorFile` is the associated Epsych2 session `.mat`. It is set by the app, by the pipeline's behavior step, by a project scan (`associateFolderBehavior`) or by hand, recorded in the manifest (`behavior`: `file`, `subject`, `start_time`, `n_trials`, `pairing`) and restored on the next scan while the file still exists.

| Method | Behavior |
| --- | --- |
| `[trials, info, meta] = ds.readBehavior()` | `readEpsychSession(BehaviorFile)`; errors `EphysDataset:readBehavior:NoFile` when none is associated or the file is gone |
| `b = ds.behaviorStruct(Pairing=P)` | one struct (`trials`, `info`, `meta`, `file`, `subject`, `startTime`, `nTrials`, `pairing`), or `[]` when no session is associated. Without `Pairing`, `pairing` is `[]` |
| `out = ds.behaviorToMat(File=, MatVersion=, Overwrite=, Pairing=)` | saves that struct as the `behavior` variable of `<outputFolder>/<Name>_behavior.mat` (plus `conversion`). `out`: `file`, `bytes`, `seconds`, `behaviorFile`, `nTrials`, `paired` |
| `tf = ds.associateFolderBehavior()` | sets `BehaviorFile` when none is associated (or it is gone) and the recording folder holds exactly one Epsych2 session file (a `.mat` with `Data` and `Info`) at its top level — where the [Copy tab](Copy-Tab) puts it. Several files, or none, change nothing. Called by `EphysProject.refresh`, which writes the manifest; `true` when it set the file |
| `E = ds.digitalEvents(LabelField=, LineNames=, Relabel=, Cache=, Refresh=, ProgressFcn=)` | the digital-input events, cached next to the outputs |
| `P = ds.pairTrials(Cuts=, Events=, Warn=, ProgressFcn=)` | pairs the session's trials, in order, with `TrialConfig.TrialLine` |
| `ds.setTrialPairing(P, "unreviewed"\|"approved", Auto=)` | records the cuts in the manifest; `Auto=true` marks an approval as automatic (`auto_approved`). `ds.setTrialPairing([])` clears them |
| `[P, tf] = ds.autoApproveTrialPairing(P)` | records `P` as approved and automatic when it is not approved yet, cuts nothing, and the session has as many trials as the trial line has intervals (at least one); `P` comes back with `status`, `autoApproved`, `recorded` and `stale` updated. Anything else is left for review. `Behavior.AutoApprove` turns it on for the behavior step and the [Trials tab](Trials-Tab) |

`<Name>_behavior.mat` is the **only** output that carries behavior data; the extract, spikes, Chronux and FieldTrip files do not. `behaviorToMat` errors `:NoFile` without an associated session and `:Exists` when the target exists and `Overwrite` is off.

With `Pairing=P` the trials table gains the pairing columns and `behavior.pairing` the summary (`status`, `autoApproved`, `trialLine`, `invertedLines`, `Fs`, `nSamples`, `signalFs`, `nTrials`, `nIntervals`, `nPaired`, `cutTrials`, `cutIntervals`, `countMismatch`, `warnings`, `partialIntervals`, `unpairedTrials`, `unpairedIntervals`, `fingerprint`, `summary`, `conventions`). A pairing whose trial count does not match the session, or that would add a column the session already has, raises `EphysDataset:behaviorStruct:Pairing`.

`digitalEvents` returns `events` (one field per line, `[k x 2]` seconds, high runs as recorded), `Fs`, `nSamples`, `digInNames` (the final line names), `digInNativeNames`, `digInDefaultNames` (the names without `LineNames`) and `source` (`"cache"` or `"read"`). The events come from `EphysReader.readDigitalEvents` (with `ProgressFcn` forwarded to the reader). The cache is `<outputFolder>/<Name>_events.mat` and holds the reader's **native-keyed** events, fingerprinted by the reader kind, the file list and the sample count; the lines are named after loading ([Digital-line naming](#digital-line-naming)), so changing `LabelField` or `LineNames` never re-reads the recording. `Relabel=false` returns the native-keyed events. A cache that cannot be written warns `EphysDataset:digitalEvents:Cache`.

`pairTrials` returns the `pairEpsychTrials` result plus `status` (`"approved"` / `"unreviewed"`), `autoApproved`, `recorded`, `stale`, `fingerprint`, `digInNames` and `eventsSource`. `Cuts` is `"recorded"` (default: reuse `TrialPairing`'s cuts while the fingerprint matches), `"none"`, or a struct with fields `trials` and `intervals`, each `[fromStart fromEnd]`; anything else raises `EphysDataset:pairTrials:Cuts`. Nothing is written until `setTrialPairing`, which stores `status`, `auto_approved`, `cut_trials`, `cut_intervals`, `fingerprint`, `trial_line`, `summary` and `updated` and rewrites the manifest. `EphysDataset.normalizeTrialPairing(p)` turns a manifest block back into a record, returning `struct([])` for anything unusable.

The pairing rules themselves — in-order pairing, count mismatches, cuts from either end, partial edge intervals, per-line polarity, auto approval — are on [Behavior and trial pairing](Behavior-and-Trial-Pairing).

## Manifest

The manifest is a JSON state file at `<Folder>/<Name>_manifest.json` — in the **recording folder**, not `OutputDir`. It is the only file this class writes into a raw recording folder. Its schema is `EphysDataset.ManifestSchema`; the field-by-field layout is on [File formats](File-Formats).

| Method | Behavior |
| --- | --- |
| `f = ds.manifestFile()` | the path |
| `m = ds.manifestStruct()` | the snapshot: `schema`, `name`, `folder`, `recording_format`, `reader`, `updated`, `metadata`, `probe`, `exclude_channels`, `manual_artifacts`, `bin`, `kilosort` (the latest run from `tracker()`), `sorting` (`sortingStruct()`), `behavior` (`behaviorManifest()`), `engine` (the engine of the run on disk: `"spikeinterface"` when `<kilosort4>/si/sorter_output/params.py` exists, `"kilosort"` when `<kilosort4>/params.py` does, else `""`) and `preprocessing` (the normalized `SIConfig`, which only the SpikeInterface engine applies) |
| `ds.writeManifest()` | writes it through `writeJsonFile` (temp file + rename). Failures only warn (`EphysDataset:writeManifest:Failed`) |
| `tf = ds.applyManifest()` | restores state from the file; `true` when one was found and read |

`applyManifest` restores exactly:

| Restored | Condition |
| --- | --- |
| `ProbeFile` | the path is non-empty and the file still exists |
| `ExcludeChannels` | always (parsed with `parseChannelList`) |
| `ManualArtifacts` | the stored value is a `[k x 2]` numeric array (a single period stored as `[t0 t1]` is accepted) |
| `SortingDir` | `sorting.source` is `"manual"` and the folder still holds `params.py` |
| `BehaviorFile` | the path is non-empty and the file exists |
| `TrialPairing` | `behavior.pairing` normalizes to a usable record |

Nothing else is restored. Header metadata is always re-parsed rather than trusted, and `SIConfig` — written as `preprocessing` — is **never** read back: it belongs to the pipeline config. A manifest whose `schema` is not one of `EphysDataset.ManifestSchemasAccepted` is ignored with `EphysDataset:applyManifest:Schema`.

## Helpers, statics and constants

| Member | Returns |
| --- | --- |
| `ds.outputFolder()` | `OutputDir`, or `Folder` when it is `""` |
| `ds.outputs(Name=Value)` | a [`DatasetOutputs`](API-DatasetOutputs) over this dataset's extract, spikes, behavior and toolbox export files, sorted units and manifest, each loaded when its property is read. Takes the `DatasetOutputs` options `SearchDirs`, `Recursive`, `CacheData`, `AutoRefresh` |
| `ds.tracker()` | a [`DatasetTracker`](API-DatasetTracker) inventory of `outputFolder()`, built with `ReaderOptions` (an empty tracker when the folder does not exist yet) |
| `ds.requireReader(what)` | no-op, or `EphysDataset:NoReader` naming the caller |
| `EphysDataset.detectFormat(folder, ReaderOptions=)` | the `RecordingFormat` of the reader that claims the folder, `"unknown"` when none does |
| `EphysDataset.relabelEvents` / `parseLineNames` | digital-line naming, see [Digital-line naming](#digital-line-naming) |
| `EphysDataset.silencedFraction(iv, duration)` | share and seconds of a recording covered by artifact intervals, see [the silencing limit](#explicit-interval-lists-and-the-silencing-limit) |
| `EphysDataset.parseChannelList(s)` | a sorted, unique, positive integer row vector from `"1,3,5-8"`, `"1 3 5:8"`, `[]` or a numeric vector |
| `EphysDataset.formatChannelList(ch)` | the compact `"1,3,5-8"` form |
| `EphysDataset.signalFiles(file, types)` | the per-type file names `toMat(SeparateFiles=true)` writes |
| `EphysDataset.recordedSignalFiles(files)` | that list minus an `_AUX.mat` that was not written |
| `EphysDataset.normalizeArtifactConfig` / `normalizeSIConfig` / `normalizeTrialPairing` | fill missing fields from the defaults, drop unknown ones |
| `EphysDataset.defaultArtifactConfig` / `defaultSIConfig` / `defaultTrialConfig` | the default configuration structs |

Constants:

| Constant | Value | Use |
| --- | --- | --- |
| `ManifestSchema` | `"intan-dataset-manifest/2"` | written by `manifestStruct` |
| `ManifestSchemasAccepted` | string array | the manifest schemas `applyManifest` will read |
| `DefaultNamePattern` | `"{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}"` | the default `NamePattern` (Intan RHX names); Open Ephys folders use `OpenEphysReader.DefaultNamePattern` |
| `UnitNotesFile` | `"cluster_notes.tsv"` | the per-unit notes file next to a sort |
| `MaxSilencedFraction` | `0.5` | the largest share of a recording sorting may zero as artifacts (`run_si_ks4.py` holds the same limit) |

## Error identifiers

Errors raised by the reader layer carry that reader's prefix, not `EphysDataset:`.

| Identifier | Raised when |
| --- | --- |
| `EphysDataset:NoFolder` | the constructor folder does not exist |
| `EphysDataset:NoReader` | no registered reader recognises the folder (`requireReader`) |
| `EphysDataset:readData:NoFiles`, `EphysDataset:toBin:NoFiles`, `EphysDataset:detectSpikes:NoFiles`, `EphysDataset:analyzeArtifacts:NoFiles`, `EphysDataset:runSpikeInterface:NoFiles` | the folder holds no recording files |
| `IntanReader:refreshMetadata:ChannelMismatch`, `EphysDataset:toBin:ChannelMismatch` | the amplifier channel count changes between files or chunks |
| `IntanReader:refreshMetadata:PartialBlock` | warning: a truncated trailing data block; only whole blocks are counted |
| `IntanReader:readData:NoData` | warning: a traditional file with no amplifier data was skipped |
| `IntanReader:splitLayout:NoHeader` / `NoAmplifier` / `NoChannels` / `NotSplit` | a split recording is incomplete |
| `IntanReader:readData:BadKeepChannels`, `IntanReader:readSplitAll:BadKeepChannels`, `BinaryReader:BadKeepChannels`, `OpenEphysReader:BadKeepChannels` | `KeepChannels` is out of range |
| `BinaryReader:BadDescriptor` / `NoDescriptor` / `NoDataFile` / `BadDtype` | `recording.json` is missing, malformed or names an unknown dtype |
| `OpenEphysReader:*` | Open Ephys session problems (no node / stream / recording, several recordings, unreadable files); listed on [API: Readers](API-Readers) |
| `EphysDataset:LineNames`, `EphysDataset:relabelEvents:Duplicate` | a malformed `LineNames` entry, or two lines ending with the same name |
| `EphysDataset:BadArtifactIntervals` | an `ArtifactIntervals` option that is not `[k x 2]` |
| `EphysDataset:filterContinuous:CutoffAboveNyquist` / `BadCutoff` / `BadBand` / `NoFs` | bad filter arguments |
| `EphysDataset:detectArtifacts:NoFs` | no usable sample rate |
| `EphysDataset:blankArtifacts:SizeMismatch` | the mask length does not match the data |
| `EphysDataset:resolveFilterOptions:Cutoff` / `Order` | the resolved filter settings are unusable |
| `EphysDataset:detectSpikes:NoThreshold` / `BadThreshold` / `BadPercentile` | `Threshold` missing or out of range for the method |
| `EphysDataset:detectSpikes:BandAboveNyquist` / `BadBand` / `BadWindow` / `RowVector` | a bad band or window, or `X` passed as a row vector |
| `EphysDataset:detectSpikes:BlockOption` / `FsNotAllowed` | a whole-recording option with a data block, or `Fs` without one |
| `EphysDataset:detectSpikes:BadChannelOrder` / `ChannelMismatch` / `ChunkSizeMismatch` | `ChannelOrder` out of range, or a chunk that does not match the plan |
| `EphysDataset:detectSpikes:DegenerateThreshold` | warning: a channel whose threshold was set to `Inf` |
| `EphysDataset:<method>:SerialFallback` | warning: `UseParallel` was ignored (`detectSpikes`, `artifactIntervals`, `analyzeArtifacts`) |
| `EphysDataset:toBin:BadChannelOrder` / `BadDtype` / `OpenFailed` / `NoDataWritten` / `MetaWriteFailed` | `.bin` writing failed |
| `EphysDataset:toBin:Clipping` | warning: samples saturated the target integer range |
| `EphysDataset:runKilosort:NoPython` / `NoProbe` / `ProbeMissing` / `BinMissing` / `ScriptMissing` / `BadProbeJson` / `UnknownBinMeta` / `SettingsWriteFailed` | run prerequisites missing, or `settings.json` could not be written |
| `EphysDataset:runKilosort:MostlySilenced` | the artifact list covers more than `MaxSilencedFraction` of the recording |
| `EphysDataset:runKilosort:NoChanMap` / `ProbeChannelMismatch` | warnings: exclusions cannot be applied to the probe, or its channel count differs from `n_chan_bin` |
| `EphysDataset:runKilosort:LaunchFailed` / `NonZeroExit`, `EphysDataset:runSpikeInterface:LaunchFailed` / `NonZeroExit` | warnings: the Python process could not start, or exited non-zero |
| `EphysDataset:runSpikeInterface:NoPython` / `NoProbe` / `ProbeMissing` / `ScriptMissing` / `ConfigWriteFailed` | run prerequisites missing |
| `EphysDataset:deriveSignals:dataTypeOut` / `NoData` / `NoFiles` / `LFP_bpNyquist` / `LFP_bpLoHiOrder` / `LFP_Notch` / `MUA_bpNyquist` / `MUA_bpLoHiOrder` / `SPIKE_bpNyquist` / `SPIKE_bpLoHiOrder` / `AutoBadChannelsNeedLFP` / `ProgressFcn` | bad derive options, or nothing to read |
| `EphysDataset:deriveSignals:NoAux` | warning: `"AUX"` was requested but the recording has no aux inputs |
| `EphysDataset:toMat:Exists` / `MkdirFailed` / `ProgressFcn` | output refused, folder not creatable, or `ProgressFcn` passed inside `SignalOptions` |
| `EphysDataset:saveAtomically:SaveWarning` / `SaveIncomplete` / `MkdirFailed` / `MoveFailed` | an atomic `.mat` write failed and was discarded |
| `EphysDataset:spikesToMat:Exists` / `MkdirFailed` / `DetectOption` / `Channels` | spikes-file options refused |
| `EphysDataset:exportChronux:*`, `EphysDataset:exportFieldTrip:*` | see [the exporter table](#exportchronux-and-exportfieldtrip) |
| `EphysDataset:eventEpochs:*`, `EphysDataset:exportEpochs:Exists` | see [eventEpochs and exportEpochs](#eventepochs-and-exportepochs) |
| `EphysDataset:readPhyUnits:NoResultsDir` / `NoOutput` / `NoSampleRate` / `Mismatch` / `NoClusterLabels` / `NoGroupMatch` / `BadIdentity` | sorted output missing or inconsistent |
| `EphysDataset:unitIdentity:Pattern` / `NoMatch` / `Subject` / `DateTime` | the dataset name cannot label sorted units |
| `EphysDataset:writeUnitNotes:Size` / `NoResultsDir` / `Write` | notes and ids do not pair up, or the file cannot be written |
| `EphysDataset:readBehavior:NoFile`, `EphysDataset:behaviorToMat:NoFile` / `Exists` / `MkdirFailed` | no associated session, or the behavior file is refused |
| `EphysDataset:behaviorStruct:Pairing`, `EphysDataset:pairTrials:Cuts` | a pairing that does not fit the session, or bad `Cuts` |
| `EphysDataset:digitalEvents:Cache` | warning: the events cache could not be written |
| `EphysDataset:applyManifest:Schema`, `EphysDataset:writeManifest:Failed` | warnings: an unknown manifest schema, or the manifest could not be written |

Tested by [`test_EphysDataset.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_EphysDataset.m), [`test_UnitLabels.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_UnitLabels.m), [`test_TrialPairing.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_TrialPairing.m), [`test_EventEpochs.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_EventEpochs.m) and [`test_OpenEphysReader.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_OpenEphysReader.m); see [Testing](Testing).

## Related

- [Working with datasets](Working-with-Datasets) — the scripting-level walkthrough.
- [Readers](API-Readers) — `EphysReader`, `IntanReader`, `BinaryReader`, `OpenEphysReader` and the registry.
- [Pipeline configs](Pipeline-Configs) — the `Acquisition`, `Signals.LineNames`, `Behavior.AutoApprove`, `Sorting.Engine` and `Export` settings pushed onto datasets.
- [File formats](File-Formats) — every schema this class writes.
- [Architecture](Architecture) — where the class sits and which conventions it enforces.
- [Behavior and trial pairing](Behavior-and-Trial-Pairing), [Analysis toolbox exports](Analysis-Toolbox-Exports), [Python drivers](Python-Drivers).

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
| `ChannelNumbers` | `(1,:) double` = `double.empty(1,0)` | SetAccess=protected | 0-based hardware numbers: what probe chanMap values refer to |
| `DigInNames` | `(1,:) string` = `string.empty(1,0)` | SetAccess=protected | digital-line custom names |
| `DigInNativeNames` | `(1,:) string` = `string.empty(1,0)` | SetAccess=protected | digital-line native names (DIGITAL-IN-04, TTL4) |
| `Duration` | `(1,1) double` = `NaN` | SetAccess=protected | total recording duration (s) |
| `AcqDate` | `datetime` = `NaT` | SetAccess=protected | recording start |
| `NumFiles` | `(1,1) double` = `0` | SetAccess=protected | number of recording files / parts |
| `PerFile` | `struct` = `struct([])` | SetAccess=protected | per-file (per-part) summary (struct array) |
| `ProbeFile` | `(1,1) string` = `""` |  | existing KS4 probe .json (validated, never generated) |
| `ExcludeChannels` | `(1,:) double` = `double.empty(1,0)` |  | Amplifier channels to exclude from Kilosort4 sorting, as 1-based indices into this recording's channels (matching the .bin row order written by toBin, i.e. probe chanMap value + 1). |
| `PythonExe` | `(1,1) string` = `""` |  | python/conda exe path for KS4 spawn |
| `CondaEnv` | `(1,1) string` = `""` |  | conda env name (uses `conda run -n` when set) |
| `Scale` | `(1,1) double` = `1/0.195` |  | int16 scale (restores native ADC resolution) |
| `Dtype` | `(1,1) string {mustBeMember(Dtype,               ["int16","uint16","int32","single","float32"])}` = `"int16"` |  |  |
| `OutputDir` | `(1,1) string` = `""` |  | output dir for .bin / KS4 results (default = Folder) |
| `ReaderOptions` | `struct` = `struct()` |  | Reader options: the pipeline config's Acquisition section (e.g. |
| `SortingDir` | `(1,1) string` = `""` |  | Sorted-output association. |
| `NamePattern` | `(1,1) string` = `EphysDataset.DefaultNamePattern` |  | Unit identity. |
| `DatasetKey` | `(1,1) string` = `""` |  |  |
| `BehaviorFile` | `(1,1) string` = `""` |  | Epsych2 behavioral session file (.mat with Data + Info) associated with this recording. |
| `TrialConfig` | `struct` = `EphysDataset.defaultTrialConfig()` |  | How Epsych2 trials are paired with a digital line (pairTrials) and how the digital lines are named: |
| `TrialPairing` | `struct` = `struct([])` |  | The reviewed trial pairing, persisted in the manifest under behavior.pairing; struct([]) until one is recorded. |
| `Manifest` |  |  | optional Manifest for provenance |
| `ManualArtifacts` | `(:,2) double` = `zeros(0,2)` |  | Manually defined artifact periods to blank before writing the .bin. [k x 2] of [tStart tEnd] in seconds, recording-relative (file 1 = t0), set on the Visualize tab. toBin zeros these samples on every channel; the recording files are never modified. |
| `ArtifactConfig` | `struct` = `EphysDataset.defaultArtifactConfig()` |  | Automatic artifact-detection configuration applied by toBin (when Enabled) to zero large per-channel amplitude deviations before the .bin is written; never touches the recording files. |
| `SIConfig` | `struct` = `EphysDataset.defaultSIConfig()` |  | SpikeInterface preprocessing configuration used by runSpikeInterface when the recording is converted for Kilosort4 through SpikeInterface (read_intan -&gt; attach probe -&gt; preprocessing -&gt; run_sorter). |
| `Reader` | = `[]` | SetAccess=protected | The acquisition reader for Folder (an EphysReader subclass such as IntanReader or BinaryReader), chosen by EphysReader.forFolder in discoverFiles. [] when no registered reader recognises the folder. |
| `BinFile` |  | Dependent | full path to the .bin (OutputDir/Name.bin) |
| `NumSamples` |  | Dependent | total amplifier samples across files (sum of PerFile) |
| `ManifestSchema` | = `"intan-dataset-manifest/2"` | Constant | Dataset manifest schema written by manifestStruct. /2 adds manual_artifacts, sorting and behavior to /1; applyManifest reads both (v2 is a strict superset, so no migration is needed). |
| `ManifestSchemasAccepted` | = `["intan-dataset-manifest/1", "intan-dataset-manifest/2"]` | Constant |  |
| `DefaultNamePattern` | = `"{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}"` | Constant | Default Project.NamePattern: |
| `UnitNotesFile` | = `"cluster_notes.tsv"` | Constant | Per-unit notes next to a sort, in phy's custom-label format. |
| `MaxSilencedFraction` | = `0.5` | Constant | Sorting refuses to zero more than this share of a recording as artifacts: |
| `SortExitMarker` | = `"ks4_exit.txt"` | Constant | Empty file a background Kilosort4 run leaves next to its ks4_status.json once its process exits (see sortRunState). |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = EphysDataset(folder, opts)`](#ephysdatasetephysdataset) | One recording folder -&gt; processing, sorting and exports. |

#### Public methods

| Method | Description |
| --- | --- |
| [`addArtifact(obj, t0, t1)`](#ephysdatasetaddartifact) | Add a manual artifact period [t0 t1] (s), merging overlaps. |
| [`summary = analyzeArtifacts(obj, opts)`](#ephysdatasetanalyzeartifacts) | Summarize automatic artifact detection over the recording. |
| [`tf = applyManifest(obj)`](#ephysdatasetapplymanifest) | Restore the editable per-dataset state from the |
| [`iv = artifactIntervals(obj, opts)`](#ephysdatasetartifactintervals) | Merged artifact periods (seconds) for SI silence_periods. |
| [`tf = associateFolderBehavior(obj)`](#ephysdatasetassociatefolderbehavior) | Associate the Epsych2 session file kept in the recording folder. |
| [`[P, tf] = autoApproveTrialPairing(obj, P)`](#ephysdatasetautoapprovetrialpairing) | Approve a pairing whose trial and interval counts match. |
| [`s = behaviorManifest(obj)`](#ephysdatasetbehaviormanifest) | Manifest block for the associated Epsych2 session. |
| [`b = behaviorStruct(obj, opts)`](#ephysdatasetbehaviorstruct) | The associated Epsych2 session as one struct, or []. |
| [`out = behaviorToMat(obj, opts)`](#ephysdatasetbehaviortomat) | Save the associated Epsych2 session to its own .mat file. |
| [`X = blankArtifacts(obj, X, mask, opts)`](#ephysdatasetblankartifacts) | Replace artifact samples in [nSamples x nChan] data. |
| [`[Y, ev, info] = deriveSignals(obj, opts)`](#ephysdatasetderivesignals) | Read the recording and derive LFP, MUA and/or spike-band signals. |
| [`[mask, intervals, stats] = detectArtifacts(obj, X, opts)`](#ephysdatasetdetectartifacts) | Flag large transient artifacts across channels. |
| [`[ts, wf, info] = detectSpikes(obj, X, opts)`](#ephysdatasetdetectspikes) | Spike detection by simple voltage thresholding. |
| [`E = digitalEvents(obj, opts)`](#ephysdatasetdigitalevents) | The recording's digital-input events, cached next to its outputs. |
| [`discoverFiles(obj)`](#ephysdatasetdiscoverfiles) | Pick the reader for Folder and inventory its files. |
| [`E = eventEpochs(obj, opts)`](#ephysdataseteventepochs) | Event-organized (epoched) data for this recording, in memory. |
| [`out = exportChronux(obj, opts)`](#ephysdatasetexportchronux) | Write this dataset's data in the shapes Chronux functions take. |
| [`out = exportEpochs(obj, opts)`](#ephysdatasetexportepochs) | Write this dataset's data organized by event, epoch by epoch. |
| [`out = exportFieldTrip(obj, opts)`](#ephysdatasetexportfieldtrip) | Write this dataset's data as FieldTrip structures. |
| [`X = filterContinuous(obj, X, opts)`](#ephysdatasetfiltercontinuous) | Zero-phase Butterworth filtering of [nSamples x nChan] data. |
| [`tf = hasKilosortResults(obj)`](#ephysdatasethaskilosortresults) | True when the sorting results dir holds spike |
| [`tf = hasPhyOutput(obj)`](#ephysdatasethasphyoutput) | True when the sorting results dir holds a params.py |
| [`p = kilosortDir(obj)`](#ephysdatasetkilosortdir) | Default Kilosort4 run folder (outputFolder/kilosort4). |
| [`p = kilosortResultsDir(obj)`](#ephysdatasetkilosortresultsdir) | Folder that actually holds the KS4 phy output. |
| [`result = launchSorting(obj, result, opts)`](#ephysdatasetlaunchsorting) | Start a Kilosort4 run that runKilosort / runSpikeInterface prepared. |
| [`[labelField, lineNames] = lineNaming(obj, labelField, lineNames)`](#ephysdatasetlinenaming) | LabelField / LineNames, falling back to TrialConfig ("" / []). |
| [`f = manifestFile(obj)`](#ephysdatasetmanifestfile) | Path to this dataset's JSON manifest (in the folder). |
| [`m = manifestStruct(obj)`](#ephysdatasetmanifeststruct) | Snapshot of this dataset (metadata, probe, channel |
| [`mask = manualArtifactMask(obj, nSamp, sampleOffset, Fs, iv)`](#ephysdatasetmanualartifactmask) | Logical mask of ManualArtifacts for one streamed block. |
| [`info = matrixToBin(obj, X, opts)`](#ephysdatasetmatrixtobin) | Write an already-in-memory matrix to a Kilosort4 .bin (delegates). |
| [`p = outputFolder(obj)`](#ephysdatasetoutputfolder) | Resolve OutputDir, defaulting to the dataset Folder. |
| [`o = outputs(obj, varargin)`](#ephysdatasetoutputs) | A DatasetOutputs over this dataset's processed files. |
| [`P = pairTrials(obj, opts)`](#ephysdatasetpairtrials) | Pair the associated Epsych2 trials, in order, with the trial digital line. |
| [`[trials, info, meta] = readBehavior(obj)`](#ephysdatasetreadbehavior) | Load the Epsych2 session associated with this dataset. |
| [`X = readChunkUV(obj, chunk)`](#ephysdatasetreadchunkuv) | One streamPlan chunk as [nSamp x nChan] double microvolts. |
| [`data = readData(obj, opts)`](#ephysdatasetreaddata) | The whole recording as the universal data struct. |
| [`[units, info] = readSortedUnits(obj, opts)`](#ephysdatasetreadsortedunits) | Sorted units associated with this dataset. |
| [`X = readWindowUV(obj, sampleOffset, nSamp)`](#ephysdatasetreadwindowuv) | Bounded random-access read (readers that support it). |
| [`refreshMetadata(obj)`](#ephysdatasetrefreshmetadata) | Fill header metadata for the recording (no data read). |
| [`requireReader(obj, what)`](#ephysdatasetrequirereader) |  |
| [`result = runKilosort(obj, opts)`](#ephysdatasetrunkilosort) | Run Kilosort4 natively (no SpikeInterface) via system(). |
| [`result = runSpikeInterface(obj, opts)`](#ephysdatasetrunspikeinterface) | Convert + sort with SpikeInterface -&gt; Kilosort4 via system(). |
| [`setTrialPairing(obj, P, status, opts)`](#ephysdatasetsettrialpairing) | Record (or approve) a trial pairing in the manifest. |
| [`p = sortingResultsDir(obj)`](#ephysdatasetsortingresultsdir) | Folder holding the sorted units for this dataset. |
| [`s = sortingStruct(obj)`](#ephysdatasetsortingstruct) | Manifest block describing the sorted-output association. |
| [`out = spikesToMat(obj, opts)`](#ephysdatasetspikestomat) | Detect and/or load spikes for this recording and save a .mat. |
| [`plan = streamPlan(obj, opts)`](#ephysdatasetstreamplan) | Reader-agnostic list of streaming chunks (see EphysReader). |
| [`tf = supportsRandomAccess(obj)`](#ephysdatasetsupportsrandomaccess) | True when readWindowUV works for this recording. |
| [`info = toBin(obj, opts)`](#ephysdatasettobin) | Stream the recording to a Kilosort4 int16 .bin file, one file in RAM. |
| [`out = toMat(obj, opts)`](#ephysdatasettomat) | Derive LFP / MUA / SPIKE / AUX signals and save them to .mat file(s). |
| [`dt = tracker(obj)`](#ephysdatasettracker) | A DatasetTracker inventory of this dataset's artifacts. |
| [`id = unitIdentity(obj)`](#ephysdatasetunitidentity) | Subject, recording start and key labelling this dataset's units. |
| [`writeManifest(obj)`](#ephysdatasetwritemanifest) | Write/refresh this dataset's JSON manifest on disk. |

#### Static methods

| Method | Description |
| --- | --- |
| [`cfg = defaultArtifactConfig()`](#ephysdatasetdefaultartifactconfig) | Default automatic artifact-detection settings. |
| [`cfg = defaultSIConfig()`](#ephysdatasetdefaultsiconfig) | Default SpikeInterface preprocessing settings. |
| [`cfg = defaultTrialConfig()`](#ephysdatasetdefaulttrialconfig) | Default trial-pairing and line-naming settings. |
| [`fmt = detectFormat(folder, opts)`](#ephysdatasetdetectformat) | RecordingFormat of the reader that claims FOLDER. |
| [`s = formatChannelList(ch)`](#ephysdatasetformatchannellist) | Compact a channel vector to "1,3,5-8" form. |
| [`tf = isTorchDevice(s)`](#ephysdatasetistorchdevice) | Whether S names a torch device a Kilosort4 run can use. |
| [`id = nameIdentity(name, pattern)`](#ephysdatasetnameidentity) | Subject and recording start encoded in a dataset name. |
| [`cfg = normalizeArtifactConfig(cfg)`](#ephysdatasetnormalizeartifactconfig) | Fill missing fields from the defaults. |
| [`cfg = normalizeSIConfig(cfg)`](#ephysdatasetnormalizesiconfig) | Fill missing fields from the SI defaults. |
| [`p = normalizeTrialPairing(p)`](#ephysdatasetnormalizetrialpairing) | A TrialPairing record from a manifest block. |
| [`ch = parseChannelList(s)`](#ephysdatasetparsechannellist) | Parse "1,3,5-8" / "1 3 5:8" / [] into channel indices. |
| [`[natives, names] = parseLineNames(lineNames)`](#ephysdatasetparselinenames) | Split "native=name" line-name entries. |
| [`[units, info] = readPhyUnits(resultsDir, opts)`](#ephysdatasetreadphyunits) | Read sorted units from a Kilosort4 / phy results folder. |
| [`[ids, notes, file] = readUnitNotes(resultsDir)`](#ephysdatasetreadunitnotes) | Per-unit notes saved next to a sort (cluster_notes.tsv). |
| [`files = recordedSignalFiles(files)`](#ephysdatasetrecordedsignalfiles) | Signal files minus an _AUX file that was not written. |
| [`E = relabelEvents(E, labelField, lineNames)`](#ephysdatasetrelabelevents) | Rename native-keyed digital-line events to their final names. |
| [`[useFilter, fType, fCut, fOrd] = resolveFilterOptions(cfg, filt, fType, fCut, fOrd)`](#ephysdatasetresolvefilteroptions) | Per-call filter options falling back to a config. |
| [`p = resolvePhyDir(folder)`](#ephysdatasetresolvephydir) | Folder that actually holds params.py under FOLDER. |
| [`saveAtomically(outFile, S, matVersion)`](#ephysdatasetsaveatomically) | save() the fields of S to a temp file, verify, rename. |
| [`files = signalFiles(file, types)`](#ephysdatasetsignalfiles) | Per-signal-type file names derived from one base file. |
| [`[share, covered] = silencedFraction(iv, duration)`](#ephysdatasetsilencedfraction) | Share of a recording covered by artifact intervals. |
| [`[state, message] = sortRunState(statusFile)`](#ephysdatasetsortrunstate) | How a background Kilosort4 run stands. |
| [`[stopped, message] = stopSortRun(statusFile)`](#ephysdatasetstopsortrun) | Stop a background Kilosort4 run that is going. |
| [`file = writeUnitNotes(resultsDir, unitIds, notes)`](#ephysdatasetwriteunitnotes) | Save per-unit notes next to a sort (cluster_notes.tsv). |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `r = artifactChunk(obj, chunk, chanOrder, filt, det, Fs)` | private folder | Detect artifacts in one streaming chunk (worker body). |
| `bg = backgroundCommand(command, logFile, exitFile, title)` | private folder | Wrap COMMAND to run detached with output redirected to LOG. |
| `[iv, given] = explicitIntervals(v)` | private folder | Resolve an ArtifactIntervals option. |
| `R = mapChunks(fcn, names, opts)` | private folder | R{i} = fcn(i) for every chunk, serially or on a process pool. |
| `[pool, nWorkers] = parallelChunkPool(plan, nChan, maxWorkers, copies, who)` | private folder | Process pool and in-flight cap for mapping PLAN's chunks. |
| `in = resolveExportInputs(obj, opts, who)` | private folder | Shared input resolution for the export&lt;Format&gt; methods. |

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
| `Scale` | `(1,1) double` | `1/0.195` |  |
| `Dtype` | `(1,1) string` | `"int16"` |  |
| `OutputDir` | `(1,1) string` | `""` |  |
| `Manifest` |  | `[]` |  |
| `ReaderOptions` | `struct` | `struct()` |  |

<details><summary>Help text</summary>

```text
  An EphysDataset represents a single recording. All raw-data access goes
  through an EphysReader chosen for the folder (see Reader): IntanReader
  for the Intan RHX layouts, BinaryReader for the universal recording.json
  + flat binary format, OpenEphysReader for Open Ephys GUI sessions
  (Binary, Open Ephys and NWB formats), or any registered reader, so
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
    ds = EphysDataset(folder, AutoMetadata=false)   % cheap; defer parsing
    ds = EphysDataset(folder, ProbeFile=..., PythonExe=..., OutputDir=...)

  Typical workflow
  ----------------
    ds = EphysDataset("D:\rec\subj1_day1");
    T  = ds.PerFile;                 % per-file header summary
    ds.ProbeFile = "probe.json";
    ds.PythonExe = "C:\miniconda3\python.exe";
    res = ds.runSpikeInterface();    % SpikeInterface + Kilosort4, or
    res = ds.runKilosort();          % toBin, then Kilosort4 natively

  Derived signals (the intan2matlab conversion, any layout)
  ---------------------------------------------------------
    [Y, ev, info] = ds.deriveSignals(dataTypeOut=["LFP" "MUA"]);
    out = ds.toMat(File="D:\out\subj1.mat", ...
                   SignalOptions=struct('dataTypeOut', "LFP"));

  Event-organized (epoched) data
  ------------------------------
    E = ds.eventEpochs(EventSource="behavior", Window=[-0.2 0.5]);
    out = ds.exportEpochs();         % the same, saved as <Name>_epochs.mat

  Processed files, loaded on demand
  ---------------------------------
    out = ds.outputs();              % DatasetOutputs: finds every output
    FT  = out.FieldTrip;             % loads <Name>_fieldtrip.mat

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
  how much of the recording would be zeroed.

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
    UseParallel    (1,1) logical  run the chunks on a process pool (default
                   false; the result is identical; the rules and the memory
                   cap on workers are those of detectSpikes)
    MaxWorkers     (1,1) double  cap on chunks in flight (NaN = automatic)

  Output SUMMARY struct
  ---------------------
    method, threshold, rmsWindowMs, mergeGapMs, minChannels, padMs
    fs, nSamples, durationSec, nChan, channelNames
    channelCounts  [1 x nChan]  samples each channel exceeded its threshold
    channelPct     [1 x nChan]  channelCounts as percent of nSamples
    nBlanked       combined samples flagged (would be zeroed on every channel)
    fraction       nBlanked / nSamples
    pctDuration    100 * fraction
    nIntervals     number of contiguous artifact intervals (summed per file)
    files          files analyzed

  See also EphysDataset.detectArtifacts, EphysDataset.toBin.
```

</details>

##### EphysDataset.applyManifest

```matlab
tf = applyManifest(obj)
```

Restore the editable per-dataset state from the

<details><summary>Help text</summary>

```text
  on-disk manifest (if present) so a re-scan recovers prior work:
  probe file, channel exclusions, manual artifact periods, an
  explicit ("manual") sorting folder and the behavior file.
  Returns true when a manifest was found and read. Header metadata
  is always re-parsed. Schema /1 (probe + exclusions only) and /2
  are accepted; any other schema is ignored with a warning.
```

</details>

##### EphysDataset.artifactIntervals

```matlab
iv = artifactIntervals(obj, opts)
```

Merged artifact periods (seconds) for SI silence_periods.

Source: [pipeline/@EphysDataset/artifactIntervals.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/artifactIntervals.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `IncludeAuto` |  | `[]` | [] -&gt; ds.ArtifactConfig.Enabled |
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
| `UseParallel` | `(1,1) logical` | `false` |  |
| `MaxWorkers` | `(1,1) double` | `NaN` |  |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  IV = ds.artifactIntervals() returns a [k x 2] matrix of [tStart tEnd] in
  seconds, recording-relative (file 1 = t0), combining:
    * every manual period in ds.ManualArtifacts (always included), and
    * the automatic amplitude-deviation detector's intervals when
      ds.ArtifactConfig.Enabled (or opts.IncludeAuto) is true.
  Overlapping / adjacent periods are merged into one. runSpikeInterface passes
  this list to the generated Python so SpikeInterface's silence_periods zeros
  exactly these spans in the recording it feeds Kilosort4; the *.rhd files are
  never modified.

  Auto intervals are found with the same streamPlan + artifactChunk loop the
  Artifacts-tab preview uses (analyzeArtifacts), one chunk in memory at a time
  (per worker with UseParallel), so the preview and the actual run agree.
  Each chunk's intervals are shifted by the running sample offset so they are
  global (recording-relative). The result does not depend on UseParallel.

  Options (auto-detection params; each omitted option falls back to
  ds.ArtifactConfig)
  -------------------------------------------------------------------
    IncludeAuto  logical  run the detector (default = ds.ArtifactConfig.Enabled)
    Files        (1,:) string  subset/order of files (default: all)
    Method/Threshold/RmsWindowMs/MergeGapMs/MinChannels/PadMs   detection params
    Filter/FilterType/FilterCutoff/FilterOrder   detect on a filtered view
      (default: ds.ArtifactConfig.Filter etc., so a config with Filter=true
      is honored by runs, the preview and the Visualize overlay alike)
    MaxChunkSamples (1,1) double  cap on samples per chunk (split formats)
    UseParallel  (1,1) logical  run the chunks on a process pool (default
      false); the rules and the memory cap on workers are those of
      detectSpikes, and a warning reports a fall-back to serial
    MaxWorkers   (1,1) double  cap on chunks in flight (NaN = automatic)
    ProgressFcn  function handle  ProgressFcn(i, nChunks, chunkName), before
      each chunk (serial) or as each chunk finishes (parallel)

  See also EphysDataset.detectArtifacts, EphysDataset.analyzeArtifacts,
  EphysDataset.runSpikeInterface, EphysDataset.ManualArtifacts.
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
  associated (BehaviorFile is "" or no longer exists) and the recording
  folder holds exactly one Epsych2 session file (a .mat with Data and
  Info) at its top level. That is where the app's Copy tab puts a
  session's ePsych file, or its stitched file, next to the recording.
  Returns true when it set BehaviorFile. With none, or several, nothing
  changes: several files are left to the behavior step or to the user.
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
  approved yet, cuts nothing, and the Epsych2 session has as many trials
  as the trial line has intervals (at least one). TF says whether it did,
  and P comes back with status, autoApproved, recorded and stale updated.
  Anything else is left for review: a count mismatch, a pairing whose
  cuts resolved one (those cuts are the user's to approve) and a pairing
  that is already approved. A recorded "unreviewed" pairing without cuts
  is approved like a new one. Behavior.AutoApprove turns this on for the
  behavior step and for the app's Trials tab.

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
  file, subject, start_time, n_trials (only Info is read; any
  read failure leaves the summary fields empty) and pairing (the
  recorded TrialPairing, [] when none).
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
  Returns [] when no behavior file is associated or it no longer exists.

  B = ds.behaviorStruct(Pairing=P) with P from pairTrials also appends the
  pairing columns to trials (TrialOnset / TrialOffset seconds, sample rows
  at the recording rate and per derived signal, PairingFlag, TrialEvents,
  ... see pairEpsychTrials) and sets pairing to the summary: status,
  autoApproved, trialLine, invertedLines, Fs, nSamples, signalFs,
  nTrials, nIntervals, nPaired, cutTrials, cutIntervals, countMismatch,
  warnings, partialIntervals, unpairedTrials, unpairedIntervals,
  fingerprint, summary and conventions (how times and samples are
  counted).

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
| `MatVersion` | `(1,1) string` | `"-v7.3"` | `mustBeMember(opts.MatVersion, ["-v7.3", "-v7"])` |
| `Overwrite` | `(1,1) logical` | `false` |  |
| `Pairing` |  | `[]` |  |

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
    conversion  provenance: tool, created, dataset, sourceFolder,
                behaviorFile

  Options
  -------
    File        target (default <outputFolder>/<Name>_behavior.mat)
    MatVersion  "-v7.3" (default) | "-v7"
    Overwrite   false (default): error if File already exists
    Pairing     [] (default) or a pairTrials result to add to the trials

  Errors with EphysDataset:behaviorToMat:NoFile when no Epsych2 session is
  associated (BehaviorFile) or it no longer exists.

  OUT fields: file, bytes, seconds, behaviorFile, nTrials, paired (true
  when the pairing columns were written).

  See also EphysDataset.behaviorStruct, EphysDataset.readBehavior,
  DatasetOutputs.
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
| `Fill` | `(1,1) string` | `"zero"` | `mustBeMember(opts.Fill, ["zero","hold","nan"])` |

<details><summary>Help text</summary>

```text
  Y = ds.blankArtifacts(X, MASK) sets the rows of X flagged by the logical
  MASK (as returned by detectArtifacts) to zero on every channel.

  Y = ds.blankArtifacts(X, MASK, opts) with:
    Fill   "zero" | "hold" | "nan"   (default "zero")
           "zero" set flagged samples to 0
           "hold" hold the last clean sample value across each flagged run
           "nan"  set flagged samples to NaN (caller must handle before int16)

  The mask length must equal size(X,1).

  See also EphysDataset.detectArtifacts.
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
```

</details>

##### EphysDataset.defaultSIConfig

```matlab
cfg = defaultSIConfig()
```

Default SpikeInterface preprocessing settings.

<details><summary>Help text</summary>

```text
  Used to initialize SIConfig and consumed by runSpikeInterface.
  Kilosort4 still high-pass filters and whitens internally, so the
  SI bandpass is OFF by default (enabling it risks double-filtering)
  and common reference is OFF; automatic bad-channel detection is ON
  and augments the manual ExcludeChannels list (union). Fields:
    Filter           logical  apply spikeinterface bandpass_filter
    FilterFreqMin/Max  Hz      band edges when Filter is true
    CommonReference  logical  apply common_reference (CMR/CAR)
    ReferenceOperator "median"|"average"  common_reference operator
    DetectBadChannels logical detect_bad_channels before sorting
    BadChannelMethod  string  spikeinterface detector method
                      ("coherence+psd","std","mad","neighborhood_r2")
    BadChannelAction  "remove"|"interpolate"  what to do with bad ch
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
| `LFP_Fs` | `(1,1) double` | `1000` | `mustBePositive` |
| `LFP_bpLoHi` | `(1,2) double` | `[0 Inf]` | `mustBeNonnegative` |
| `LFP_NotchHz` | `(1,:) double` | `[]` | `mustBePositive, mustBeFinite` |
| `LFP_NotchBW` | `(1,1) double` | `2` | `mustBePositive, mustBeFinite` |
| `MUA_Fs` | `(1,1) double` | `2000` | `mustBePositive` |
| `SPIKE_Fs` | `(1,1) double` | `inf` | `mustBePositive` |
| `MUA_IntegrationHz` | `(1,1) double` | `1000` | `mustBePositive` |
| `MUA_bpLoHi` | `(1,2) double` | `[300 5000]` | `mustBePositive` |
| `SPIKE_bpLoHi` | `(1,2) double` | `[300 5000]` | `mustBePositive` |
| `labelField` | `(1,1) string` | `"custom"` | `mustBeMember(opts.labelField, ["custom" "native"])` |
| `lineNames` | `(1,:) string` | `string.empty(1,0)` |  |
| `invertedLines` | `(1,:) string` | `string.empty(1,0)` |  |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  [Y, EVENTS, INFO] = ds.deriveSignals(Name=Value) reads the whole recording
  through EphysDataset.readData -- so every supported layout works
  (traditional *.rhd, one-file-per-signal, one-file-per-channel) -- then
  derives the requested continuous signals and the digital-input events.
  This is the implementation behind INTAN2MATLAB, which is a thin wrapper
  around it: option names, processing and outputs are the same.

  Outputs
  -------
  Y       struct with fields LFP, MUA, SPIKE (nSamples x nChan single) and
          AUX. Only the fields requested in dataTypeOut are filled; the
          others are single([]).
      Y.LFP   amplifier data resampled to LFP_Fs, then (only if requested)
              zero-phase Butterworth band-limiting LFP_bpLoHi and notch
              filters LFP_NotchHz, designed and applied at LFP_Fs. With the
              defaults no filter beyond RESAMPLE's anti-aliasing is applied.
      Y.MUA   zero-phase 4th-order Butterworth bandpass MUA_bpLoHi (designed
              and applied at the original rate), rectified (ABS), resampled
              to MUA_Fs, then moving-mean integrated on that grid with a
              window of round(MUA_Fs/MUA_IntegrationHz) samples.
      Y.SPIKE optionally resampled to SPIKE_Fs (Inf = original rate), then a
              zero-phase 4th-order Butterworth bandpass SPIKE_bpLoHi
              designed at SPIKE_Fs.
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
          LFP/MUA/SPIKE sub-structs (Fs, time vector; LFP also bpLoHi,
          NotchHz, NotchBW and a text description of the filter applied;
          MUA also IntegrationHz and bpLoHi; AUX also labels and units)
          for the requested types (AUX only when present), and
          importOptions (the options used; SPIKE_Fs is replaced by origFs
          when Inf, and badChannels by the channels actually interpolated).

  Options
  -------
    dataTypeOut        string array  "LFP"   any of "LFP", "MUA", "SPIKE",
                       "AUX"
    keepAmpChannels    integer vector []     1-based amplifier channels to
                       read, in this order, before all processing
    channelRemap       integer vector []     final column order (1-based into
                       the kept channels), applied after processing;
                       INFO.labels is reordered to match
    badChannels        integer vector or negative scalar []  columns (after
                       keepAmpChannels, before channelRemap) replaced by
                       spatial interpolation, FILLMISSING(...,'makima',2). A
                       negative scalar flags channels with
                       abs(zscore(rms(LFP))) > abs(value), computed on
                       Y.LFP after any LFP filtering; requires "LFP".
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
    MUA_IntegrationHz  Hz  1000
    MUA_bpLoHi         [low high] Hz  [300 5000]  (high < original rate/2)
    SPIKE_Fs           Hz  Inf (= original rate)
    SPIKE_bpLoHi       [low high] Hz  [300 5000]  (high < SPIKE_Fs/2)
    labelField         "custom" | "native": channel, aux and digital-line
                       names (default "custom")
    lineNames          string list  []  "native=name" digital-line names
                       (e.g. "TTL4=InTrial"), overriding labelField
    invertedLines      string list  []  digital lines with inverted TTL
                       polarity (on while low): their EVENTS rows are the
                       low runs, onset = falling edge, offset = last low
                       sample (digitalLinePolarity); INFO.invertedLines
                       lists the lines actually inverted
    ProgressFcn        function handle, called as ProgressFcn(nDone, nTotal,
                       message) before each step (one per file read, then one
                       per processing stage) and once more as
                       ProgressFcn(nTotal, nTotal, "Done"). It may throw to
                       abort. Not stored in INFO.importOptions.

  Memory: the amplifier data are read as single (see readData Precision),
  so peak memory is about twice the single-precision recording.

  Requires the Signal Processing Toolbox (BUTTER, FILTFILT, RESAMPLE).

  See also INTAN2MATLAB, EphysDataset.toMat, EphysDataset.readData.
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

<details><summary>Help text</summary>

```text
  [MASK, INTERVALS, STATS] = ds.detectArtifacts(X) screens the
  [nSamples x nChan] signal X for artifacts and returns:
    MASK       [nSamples x 1] logical, true where an artifact is present
    INTERVALS  [k x 2] artifact intervals in seconds [t_on t_off]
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
    Threshold   scalar; default 9 (rms, in robust SD), 8 (mad),
                1500 (microvolts/commonmode)
    RmsWindowMs running-RMS window length in milliseconds (Method "rms" only);
                default ~1 ms. Converted to samples with Fs.
    MinChannels minimum channels that must exceed simultaneously (default 2;
                ignored for "commonmode")
    MergeGapMs  milliseconds; gaps of <= MergeGapMs of clean signal between two
                flagged runs are filled so they blank as one continuous
                artifact block ("stitching"). Applied before PadMs. Default 0.
    PadMs       expand each flagged region by +/- this many milliseconds
                (default 0)
    Fs          sample rate (Hz); defaults to ds.Fs. All millisecond options
                are converted to samples with this rate.

  STATS fields: method, threshold, rmsWindowMs, minChannels, mergeGapMs,
  padMs, fraction (of samples flagged), numIntervals, and
  channelExceedCounts [1 x nChan] - the number of samples each channel
  exceeded its threshold (before the MinChannels combination), used to
  summarize artifacts per channel.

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
  "openephys-legacy" | "openephys-nwb" (OpenEphysReader), or
  "unknown" when no registered reader recognises the folder.
  ReaderOptions= passes the reader options.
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
| `Align` | `(1,1) string` | `"trough"` | `mustBeMember(opts.Align,           ["trough","peak","extremum","none"])` |
| `AlignWindowMs` | `(1,1) double` | `1` | `mustBeNonnegative` |
| `MinPeriodMs` | `(1,1) double` | `1` | `mustBeNonnegative` |
| `MaxAmplitudeUV` | `(1,1) double` | `Inf` | `mustBePositive` |
| `Waveforms` |  | `[]` | [] -&gt; extract when a second output is requested |
| `WindowMs` | `(1,2) double` | `[-0.5 1.5]` |  |
| `WaveformSource` | `(1,1) string` | `"filtered"` | `mustBeMember(opts.WaveformSource,           ["filtered","raw"])` |
| `EdgeHandling` | `(1,1) string` | `"nan"` | `mustBeMember(opts.EdgeHandling,           ["nan","drop"])` |
| `Fs` | `(1,1) double` | `NaN` |  |
| `TimeOffset` | `(1,1) double` | `0` |  |
| `Files` | `(1,:) string` | `string.empty(1,0)` |  |
| `ChannelOrder` | `(1,:) double` | `[]` | `mustBeInteger, mustBePositive` |
| `MaxChunkSamples` | `(1,1) double` | `NaN` |  |
| `EdgePadMs` | `(1,1) double` | `NaN` |  |
| `ProgressFcn` |  | `[]` |  |
| `UseParallel` | `(1,1) logical` | `false` |  |
| `MaxWorkers` | `(1,1) double` | `NaN` |  |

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
    Filter        filter before detecting (default true)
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
    Align         "trough" (default, local minimum) | "peak" (local maximum) |
                  "extremum" (largest |x|, pairs with Polarity "both") |
                  "none" (the first threshold-crossing sample). The aligned
                  sample is both the timestamp and the waveform center.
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

  Waveforms
    Waveforms     force extraction even with one output (default false)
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

  Thresholds, however, are still estimated PER CHUNK (info.thresholdScope is
  "chunk"): the noise estimate of a chunk uses only that chunk's samples, as
  it does for a block, so the threshold varies from chunk to chunk with the
  noise. info.threshold / info.noise / info.degenerate are [nChunks x nChan]
  for this reason. Use ThresholdMethod="absolute" (microvolts) for one fixed
  threshold across the whole recording.

  Extra options, accepted only in this mode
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
                     alignment window and the minimum detection period)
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
                     memory - about six copies of one chunk per worker - so
                     a 12-worker pool typically runs 4-5 chunks at a time.

  Memory: one chunk plus the padding is held at a time (per worker with
  UseParallel), but the returned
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
  threshold.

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
    rejectedIndex {1 x nChan} rows cut by MaxAmplitudeUV,
    droppedEdgeIndex {1 x nChan} rows cut by EdgeHandling="drop"
    nEdgeWindows [1 x nChan] events whose window left the data,
    nRejectedAmplitude [1 x nChan] events cut by MaxAmplitudeUV
    timeOffset, maxAmplitudeUV

  Whole-recording mode drops rejectedIndex/droppedEdgeIndex (they are
  chunk-local) and adds:
    source "recording", thresholdScope "chunk"
    threshold / noise / degenerate as [nChunks x nChan]
    edgePadMs, edgePadSamples  context actually carried across boundaries
    chunks  struct array (name, sampleOffset, nSamples) of the chunks read
    files   the chunk names, in the order read

  Examples
  --------
    ts = ds.detectSpikes();                                  % whole recording
    [ts, wf, info] = ds.detectSpikes(ThresholdMethod="absolute", ...
        Threshold=60, ChannelOrder=1:16);
    ts = ds.detectSpikes(UseParallel=true);                  % chunks on a pool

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
  EphysDataset.streamPlan, EphysDataset.readData.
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
  files, their sample count and the reader are unchanged. The lines are
  named after loading, so renaming a line never re-reads the recording.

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

##### EphysDataset.eventEpochs

```matlab
E = eventEpochs(obj, opts)
```

Event-organized (epoched) data for this recording, in memory.

Source: [pipeline/@EphysDataset/eventEpochs.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/eventEpochs.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Extract` |  | `""` |  |
| `Signals` | `(1,:) string` | `string.empty(1,0)` |  |
| `Units` |  | `[]` |  |
| `Groups` | `(1,:) string` | `["good" "mua"]` |  |
| `Detected` |  | `true` |  |
| `Events` | `(1,1) logical` | `true` |  |
| `EventSource` | `(1,1) string` | `"line"` | `mustBeMember(opts.EventSource,           ["line","behavior","times"])` |
| `EventLine` | `(1,1) string` | `""` |  |
| `Times` | `double` | `double.empty(0,1)` |  |
| `Behavior` |  | `[]` |  |
| `Window` | `(1,2) double` | `[-0.2 0.5]` | `mustBeFinite` |
| `OnsetRule` | `(1,1) string` | `"event"` | `mustBeMember(opts.OnsetRule, ["event","sample"])` |
| `Incomplete` | `(1,1) string` | `"nan"` | `mustBeMember(opts.Incomplete, ["nan","drop","error"])` |
| `NonFinite` | `(1,1) string` | `"keep"` | `mustBeMember(opts.NonFinite, ["keep","drop","error"])` |
| `SpikeTimeBase` | `(1,1) string` | `"onset"` | `mustBeMember(opts.SpikeTimeBase,           ["onset","window","absolute"])` |
| `Class` | `(1,1) string` | `"double"` | `mustBeMember(opts.Class, ["double","single","asis"])` |
| `MinDurationSec` | `(1,1) double` | `0` | `mustBeNonnegative` |
| `MaxDurationSec` | `(1,1) double` | `Inf` | `mustBePositive` |

<details><summary>Help text</summary>

```text
  E = ds.eventEpochs(Name=Value) cuts this dataset's derived continuous
  signals, sorted units and threshold-detected spikes into one epoch per
  event and returns everything as one struct, aligned trial by trial. It is
  what EphysDataset.exportEpochs saves to <Name>_epochs.mat and what the
  app's "Epochs to workspace" button puts in the base workspace, so a
  trial-by-trial analysis can start from data that is already organized by
  event.

  It selects and re-packages; it never changes sample values. The epochs
  are cut by ChronuxDataset.trials (continuous) and
  ChronuxDataset.spikeTrials (spike times), so the sample alignment and the
  spike-window rule are exactly the documented ones, and no trial is
  silently dropped with the defaults: a window that runs past the recording
  is padded with NaN and flagged (EpochComplete) rather than removed.

  Fields of E
  -----------
    event      how the epochs were defined: source ("line" | "behavior" |
               "times"), name (the digital line, the trial line of the
               pairing, or "times"), window [tPre tPost] seconds,
               onsetRule, nEpochs, nTotalEvents, onsets / offsets /
               durations (seconds, one row per epoch), recordingRange and
               its source, nIncomplete, what the selection left out
               (droppedDuration / droppedTimeRange for a line,
               unpairedTrials for a session), lines (every digital line in
               the extract) and, for the behavior source, pairingStatus.
               Which event or trial each epoch came from is a column of the
               trials table
    trials     table, one row per epoch: EpochIndex, EpochOnset,
               EpochOffset, EpochDuration, EpochComplete, plus EventIndex
               (row in the line's event list) or BehaviorRow and the
               behavior trial columns when the events came from a session
    signals    struct, one field per exported signal (LFP / MUA / SPIKE /
               AUX): data [nTime x nEpochs x nChan] in the signal's units,
               t [1 x nTime] seconds relative to the onset, fs, labels,
               units, nIncomplete / nNonFinite and the
               ChronuxDataset.trials info (keptTrials says which epochs the
               data holds)
    units      1 x nUnits struct array of the sorted units: id, label,
               class, group, channel, channelName, times {1 x nEpochs} and
               counts [1 x nEpochs]. Empty when no units were included
    detected   the same for threshold-detected spikes, one element per
               channel (channel, channelName, times, counts), or []
    spikes     how the spike times are stamped: timeBase, window, rule
    behavior   meta / pairing summary of the session the events came from,
               or []
    meta       provenance: tool, created, dataset, sourceFolder, sources,
               signals, window, nEpochs, conventions

  Options
  -------
    Extract        "" (default: <outputFolder>/<Name>_extract.mat, else the
                   <Name>_extract_<TYPE>.mat files present), other extract
                   file(s) -- several are merged -- or a toMat-shaped
                   struct (Y, events, info), as in exportChronux
    Signals        subset of ["LFP" "MUA" "SPIKE" "AUX"] ([] = all present)
    Units          [] (default: the associated sorted units) | a units
                   struct | false (none)
    Groups         phy groups to keep when reading units (["good" "mua"])
    Detected       true (default: <Name>_spikes.mat when present) | a
                   spikes file | a detected struct | false
    Events         true (default): use the extract's digital-input events;
                   EventSource="line" needs them
    EventSource    "line" (default) digital-input line | "behavior" the
                   paired Epsych2 trials | "times" the Times option
    EventLine      the line to use ("" = TrialConfig.TrialLine when the
                   extract has it, else the only line)
    Times          onsets in seconds for EventSource="times", in the order
                   they should be epoched (they are never sorted)
    Behavior       [] (default: <Name>_behavior.mat, else the associated
                   session read with the recorded pairing) | a behavior
                   file | a behaviorStruct
    Window         [tPre tPost] seconds around the onset ([-0.2 0.5])
    OnsetRule      "event" (default) | "sample" (ChronuxDataset.trials)
    Incomplete     what to do with a window that runs past the recording:
                   "nan" (default: keep it, pad with NaN), "drop", "error"
    NonFinite      epochs whose in-range samples hold NaN/Inf (e.g. blanked
                   artifacts): "keep" (default), "drop", "error"
    SpikeTimeBase  "onset" (default: 0 at the event, spanning the window),
                   "window" (0 at the window start) or "absolute"
                   (recording times), see ChronuxDataset.spikeTrials
    Class          "double" (default) | "single" | "asis" for the epochs
    MinDurationSec / MaxDurationSec   pulse-length filter for the "line"
                   source (0 / Inf: every pulse)

  With Incomplete="drop" or NonFinite="drop" a signal holds fewer epochs
  than the trials table has rows; its info.keptTrials names the rows it
  kept. The spike epochs always cover every row.

  See also EphysDataset.exportEpochs, ChronuxDataset.trials,
  ChronuxDataset.spikeTrials, EphysDataset.pairTrials.
```

</details>

##### EphysDataset.exportChronux

```matlab
out = exportChronux(obj, opts)
```

Write this dataset's data in the shapes Chronux functions take.

Source: [pipeline/@EphysDataset/exportChronux.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/exportChronux.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `File` | `(1,1) string` | `""` |  |
| `Extract` |  | `""` |  |
| `Signals` | `(1,:) string` | `string.empty(1,0)` |  |
| `Units` |  | `[]` |  |
| `Groups` | `(1,:) string` | `["good" "mua"]` |  |
| `Detected` |  | `true` |  |
| `Events` | `(1,1) logical` | `true` |  |
| `Overwrite` | `(1,1) logical` | `false` |  |
| `MatVersion` | `(1,1) string` | `"-v7.3"` | `mustBeMember(opts.MatVersion, ["-v7.3", "-v7"])` |

<details><summary>Help text</summary>

```text
  OUT = ds.exportChronux(Name=Value) packages the derived continuous
  signals, the sorted units and/or threshold-detected spikes and the
  digital-input events into one .mat that can be loaded and handed
  straight to Chronux (mtspectrumc, mtspectrumpt, ...) outside this app.
  Behavior data has its own file (behaviorToMat). Packaging goes through
  ChronuxDataset (the Chronux connector); no Chronux function is called
  and nothing is analysed.

  Variables in the file
  ---------------------
    LFP / MUA / SPIKE / AUX   one struct per exported signal:
                          data    [nSamples x nChan] double, microvolts
                                  (AUX: accelerometer inputs, volts)
                          params  Chronux params (Fs = the signal rate)
                          t       [1 x nSamples] seconds, t = (k-1)/Fs
                          labels  1 x nChan channel labels
                          info    what ChronuxDataset.continuous reported
    sp          1 x nUnits struct array with field times (sorted units),
                or [] when there are none - the mtspectrumpt input form
    spDetected  the same for threshold-detected spikes, one element per
                channel, or []
    units       the readSortedUnits struct (ids, labels, channels, ...) or []
    detected    the spikesToMat detected struct or []
    events      dig-in lines -> [k x 2] [t_on t_off] seconds (t = row/Fs)
    export      provenance: tool, created, dataset, sources, signals

  Options
  -------
    File       target (default <outputFolder>/<Name>_chronux.mat)
    Extract    "" (default: <outputFolder>/<Name>_extract.mat, else the
               <Name>_extract_<TYPE>.mat files present), other extract
               file(s) -- several are merged, e.g. the per-type files of
               toMat(SeparateFiles=true) -- or a toMat-shaped struct
               (Y, events, info)
    Signals    subset of ["LFP" "MUA" "SPIKE" "AUX"] ([] = all present)
    Units      [] (default: the associated sorted units when present) |
               a units struct | false (none)
    Groups     phy groups to keep when reading units (default ["good" "mua"])
    Detected   true (default: <Name>_spikes.mat when present) | a spikes
               file | a detected struct | false
    Events     true (default) | false
    Overwrite  false (default): error if File exists
    MatVersion "-v7.3" (default) | "-v7"

  See also ChronuxDataset, EphysDataset.exportFieldTrip, EphysDataset.toMat,
  EphysDataset.spikesToMat, EphysDataset.readSortedUnits.
```

</details>

##### EphysDataset.exportEpochs

```matlab
out = exportEpochs(obj, opts)
```

Write this dataset's data organized by event, epoch by epoch.

Source: [pipeline/@EphysDataset/exportEpochs.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/exportEpochs.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `File` | `(1,1) string` | `""` |  |
| `Overwrite` | `(1,1) logical` | `false` |  |
| `MatVersion` | `(1,1) string` | `"-v7.3"` | `mustBeMember(opts.MatVersion, ["-v7.3", "-v7"])` |
| `Extract` |  | `""` |  |
| `Signals` | `(1,:) string` | `string.empty(1,0)` |  |
| `Units` |  | `[]` |  |
| `Groups` | `(1,:) string` | `["good" "mua"]` |  |
| `Detected` |  | `true` |  |
| `Events` | `(1,1) logical` | `true` |  |
| `EventSource` | `(1,1) string` | `"line"` |  |
| `EventLine` | `(1,1) string` | `""` |  |
| `Times` | `double` | `double.empty(0,1)` |  |
| `Behavior` |  | `[]` |  |
| `Window` | `(1,2) double` | `[-0.2 0.5]` |  |
| `OnsetRule` | `(1,1) string` | `"event"` |  |
| `Incomplete` | `(1,1) string` | `"nan"` |  |
| `NonFinite` | `(1,1) string` | `"keep"` |  |
| `SpikeTimeBase` | `(1,1) string` | `"onset"` |  |
| `Class` | `(1,1) string` | `"double"` |  |
| `MinDurationSec` | `(1,1) double` | `0` |  |
| `MaxDurationSec` | `(1,1) double` | `Inf` |  |

<details><summary>Help text</summary>

```text
  OUT = ds.exportEpochs(Name=Value) cuts the derived continuous signals,
  the sorted units and the detected spikes into one epoch per event
  (EphysDataset.eventEpochs) and saves them as one .mat, so a trial-by-trial
  analysis can start from data that is already aligned. The events are a
  digital-input line, the trials of the paired Epsych2 session, or times
  passed in.

  Nothing is analysed or averaged: the epochs hold the recorded samples and
  spike times, selected and re-packaged.

  Variables in the file
  ---------------------
    epochs   the EphysDataset.eventEpochs struct:
               event     the events the epochs were cut around (source,
                         name, window, onsets, offsets, recordingRange, ...)
               trials    table, one row per epoch (EpochIndex, EpochOnset,
                         EpochOffset, EpochDuration, EpochComplete, plus
                         EventIndex or BehaviorRow and the behavior columns)
               signals   LFP / MUA / SPIKE / AUX: data [nTime x nEpochs x
                         nChan], t (seconds relative to the onset), fs,
                         labels, units, info
               units     1 x nUnits: id, label, class, group, channel,
                         times {1 x nEpochs}, counts
               detected  the same per detected channel, or []
               spikes    how the spike times are stamped
               behavior  the session and pairing the events came from, or []
               meta      provenance
    export   provenance: tool, created, dataset, sources, signals, window,
             nEpochs (the same struct as epochs.meta)

  Options
  -------
    File       target (default <outputFolder>/<Name>_epochs.mat)
    Overwrite  false (default): error if File exists
    MatVersion "-v7.3" (default) | "-v7"
    Extract, Signals, Units, Groups, Detected, Events, EventSource,
    EventLine, Times, Behavior, Window, OnsetRule, Incomplete, NonFinite,
    SpikeTimeBase, Class, MinDurationSec, MaxDurationSec
               as in EphysDataset.eventEpochs

  OUT fields: file, bytes, seconds, signals, nEpochs, nUnits,
  nDetectedChannels, eventSource, eventName, window, sources.

  See also EphysDataset.eventEpochs, EphysDataset.exportChronux,
  EphysDataset.exportFieldTrip, ChronuxDataset.trials.
```

</details>

##### EphysDataset.exportFieldTrip

```matlab
out = exportFieldTrip(obj, opts)
```

Write this dataset's data as FieldTrip structures.

Source: [pipeline/@EphysDataset/exportFieldTrip.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/exportFieldTrip.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `File` | `(1,1) string` | `""` |  |
| `Extract` |  | `""` |  |
| `Signals` | `(1,:) string` | `string.empty(1,0)` |  |
| `Units` |  | `[]` |  |
| `Groups` | `(1,:) string` | `["good" "mua"]` |  |
| `Detected` |  | `true` |  |
| `Events` | `(1,1) logical` | `true` |  |
| `Overwrite` | `(1,1) logical` | `false` |  |
| `MatVersion` | `(1,1) string` | `"-v7.3"` | `mustBeMember(opts.MatVersion, ["-v7.3", "-v7"])` |
| `Validate` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  OUT = ds.exportFieldTrip(Name=Value) packages the derived continuous
  signals, the sorted units and/or threshold-detected spikes and the
  digital-input events into one .mat whose variables load straight into
  FieldTrip outside this app (ft_preprocessing / ft_definetrial /
  ft_spike_maketrials ...). Packaging is done by FieldTripExport;
  FieldTrip itself is never required. Behavior data has its own file
  (behaviorToMat).

  Variables in the file
  ---------------------
    data_LFP / data_MUA / data_SPIKE / data_AUX   FieldTrip raw structures
                (data_AUX: accelerometer inputs, chanunit V), one trial
                spanning the signal (label, time, trial [nChan x N], fsample,
                sampleinfo, hdr, cfg). Each carries its own events at its own
                rate in cfg.event, ready for ft_definetrial.
    spike       FieldTrip spike structure of the sorted units (label,
                timestamp in recording samples, hdr, cfg) or []
    spikeDetected  the same for threshold-detected spikes (one "unit" per
                channel) or []
    event       FieldTrip event struct array at the recording rate
    export      provenance: tool, created, dataset, sources, signals,
                validation (per structure: ok / message)

  Options
  -------
    File, Extract, Signals, Units, Groups, Detected, Events, Overwrite,
    MatVersion   as in exportChronux
    Validate   true (default): when FieldTrip is on the path run
               ft_datatype_raw / ft_datatype_spike on the structures and
               record the outcome (warn on failure); no-op otherwise

  See also FieldTripExport, EphysDataset.exportChronux, EphysDataset.toMat,
  EphysDataset.spikesToMat, EphysDataset.readSortedUnits.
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
  (time down the rows, channels across the columns).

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

  Requires the Signal Processing Toolbox (BUTTER, FILTFILT).

  See also BUTTER, FILTFILT, EphysDataset.toBin.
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
  This is the folder runKilosort / runSpikeInterface write their
  bookkeeping into. The phy/npy output may live one or two levels
  deeper for the SpikeInterface engine; use kilosortResultsDir to
  locate the actual results.
```

</details>

##### EphysDataset.kilosortResultsDir

```matlab
p = kilosortResultsDir(obj)
```

Folder that actually holds the KS4 phy output.

<details><summary>Help text</summary>

```text
  Kilosort4's native files (params.py, spike_*.npy, templates.npy,
  cluster_*.tsv) sit directly in kilosortDir() for the legacy
  run_ks4.py engine, but SpikeInterface's run_sorter nests them
  under <kilosortDir>/si/sorter_output. Return the first candidate
  that contains a params.py (deepest/most-specific first), so phy,
  the Review tab, and hasPhyOutput find the results for either
  engine. Falls back to kilosortDir() when nothing is found yet.
```

</details>

##### EphysDataset.launchSorting

```matlab
result = launchSorting(obj, result, opts)
```

Start a Kilosort4 run that runKilosort / runSpikeInterface prepared.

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
  the struct ds.runKilosort(Launch=false) or
  ds.runSpikeInterface(Launch=false) returned once every file of the run
  (the .bin included) was written. Keeping the two apart lets a caller
  write a run's files, then start it later: EphysPipeline.runSorting
  waits for a free slot in between, and the app's monitor starts queued
  runs as slots free. runKilosort / runSpikeInterface call this
  themselves unless Launch=false.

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
  (EphysDataset.sortRunState).

  RESULT comes back with command (as run, --device included), status,
  wait, background, device and launched (true) set.

  See also EphysDataset.runKilosort, EphysDataset.runSpikeInterface,
  EphysDataset.sortRunState, waitForSortingSlot.
```

</details>

##### EphysDataset.lineNaming

```matlab
[labelField, lineNames] = lineNaming(obj, labelField, lineNames)
```

LabelField / LineNames, falling back to TrialConfig ("" / []).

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
  exclusions, .bin and Kilosort4 output state) ready for jsonencode.
  The filesystem inventory (.bin / probe / kilosort4 runs) is taken
  from the DatasetTracker so the manifest and the GUI tables agree.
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
    Scale          (1,1) double  default ds.Scale
    Offset         (1,1) double  default 0
    Dtype          string        default ds.Dtype
    Fs             (1,1) double  default ds.Fs
    ChannelOrder   (1,:) double  1-based reorder/subset
    ChannelsAreRows logical      true if X is [nChan x nSamples] (default false)
    WriteMeta      logical       default true

  See also MATRIX2KILOSORT, EphysDataset.toBin, EphysDataset.readData.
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

##### EphysDataset.normalizeSIConfig

```matlab
cfg = normalizeSIConfig(cfg)
```

Fill missing fields from the SI defaults.

<details><summary>Help text</summary>

```text
  Tolerates partial/stale SIConfig structs (e.g. a project saved
  before a field was added) by merging onto defaultSIConfig; unknown
  extra fields are dropped.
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
  and toolbox export files, the sorted units and the manifest
  under outputFolder() and Folder, and loads each one when its
  property is read (FT = OUT.FieldTrip). Options are those of
  DatasetOutputs (SearchDirs, Recursive, CacheData, AutoRefresh).

  See also DATASETOUTPUTS, EphysPipeline.outputsFor.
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
  its cuts (trials / intervals dropped from the start or the end, the
  resolution of a count mismatch) are reused, so a reviewed pairing stays
  exactly as approved. Nothing is written; see setTrialPairing to record or
  approve a result.

  P is the pairEpsychTrials struct plus
    status       "approved" | "unreviewed" (recorded or new)
    autoApproved true when the recorded approval was automatic
                 (autoApproveTrialPairing)
    recorded     true when the cuts came from TrialPairing
    stale        true when a recorded pairing no longer matched (the
                 session or the recording changed) and its cuts were dropped
    fingerprint  identifies the session + trial-line intervals
    digInNames, eventsSource

  Options
    Cuts         "recorded" (default: TrialPairing's cuts when it matches,
                 else none) | "none" | struct with fields trials and
                 intervals, each [fromStart fromEnd]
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

Parse "1,3,5-8" / "1 3 5:8" / [] into channel indices.

<details><summary>Help text</summary>

```text
  Accepts a char/string spec (commas, spaces, colon or hyphen
  ranges) or a numeric vector. Returns a sorted, unique row vector
  of positive integers (empty when nothing valid is given).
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

##### EphysDataset.readBehavior

```matlab
[trials, info, meta] = readBehavior(obj)
```

Load the Epsych2 session associated with this dataset.

Source: [pipeline/@EphysDataset/readBehavior.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/readBehavior.m)

<details><summary>Help text</summary>

```text
  [TRIALS, INFO, META] = ds.readBehavior() is readEpsychSession on
  ds.BehaviorFile (set it directly, through the manifest, or with the
  pipeline's behavior step / the app's Project tab). Errors with
  EphysDataset:readBehavior:NoFile when none is associated.

  See also readEpsychSession, EphysDataset.behaviorStruct,
  matchEpsychSession.
```

</details>

##### EphysDataset.readChunkUV

```matlab
X = readChunkUV(obj, chunk)
```

One streamPlan chunk as [nSamp x nChan] double microvolts.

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
| `ProbeFile` | `(1,1) string` | `""` |  |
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
    IncludeNoise  keep clusters labelled "noise" (default false)
    Templates     read templates.npy for peak channel + waveform (default true)
    FullTemplates also return every unit's [nS x nChan] template (default false)
    ChannelMap    [1 x nChanSorted] 1-based RECORDING channel for each sorted
                  channel (overrides the mapping worked out from the run)
    ChannelNumbers  recording channel hardware numbers (0-based,
                  EphysDataset.ChannelNumbers), used to map SpikeInterface
                  runs back to recording channels: run_si_ks4.py names the
                  channels by these numbers and matches the probe chanMap
                  to them (default 0..n_chan-1)
    ChannelNames  recording channel native names ("A-000", "CH1", ...) for
                  the channelName column
    ProbeFile     probe .json used for the run (SpikeInterface mapping)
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
    channelNumber     its hardware number, the probe chanMap value (NaN
                      without ChannelNumbers)
    ksChannel         1-based peak channel among the SORTED channels
    shank             from channel_shanks.npy (0 when absent)
    peakX, peakY      site position of the peak channel, probe units (um),
                      from channel_positions.npy (NaN when absent)
    x, y              template centre: site positions weighted by the
                      template's peak-to-peak amplitude, over the channels on
                      the peak channel's shank with at least 25% of the peak
                      amplitude (NaN without templates or positions)
    nSpikes
    samples           {nU x 1} 0-based int64 sample indices, sorted
    times             {nU x 1} seconds: samples / fs (recording-relative,
                      the same clock as readData's t)
    amplitude         cluster_Amplitude.tsv, else median amplitudes.npy
    contamPct         cluster_ContamPct.tsv (NaN when absent)
    templateWaveform  {nU x 1} [nS x 1] peak-channel template, unwhitened
                      when whitening_mat_inv.npy exists, scaled by the
                      unit's median amplitude (what the Review tab plots)
    templateFull      [nS x nChanSorted x nU] (FullTemplates) else []
    templateTimeMs    [1 x nS]
  and per-run scalars: fs, resultsDir, engine ("spikeinterface" | "legacy" |
  "unknown"), groupSource ("phy" | "kilosort" | "none"), curated, labelFile,
  durationSec (last spike), nChannelsSorted, channelMap ([nChanSorted x 1]
  1-based recording channels), channelMapSource ("manual" | "probe" |
  "channel_map.npy" | "identity"), readAt.

  INFO carries the per-spike arrays for plotting: spikeSamples,
  spikeClusters, spikeAmplitudes, spikeUnitIdx (row into UNITS, 0 when the
  cluster was dropped by the filters), chanShanks, chanPos.

  Error identifiers: EphysDataset:readPhyUnits:NoResultsDir, :NoOutput,
  :NoSampleRate, :Mismatch, :NoClusterLabels, :NoGroupMatch, :BadIdentity.
  Warning EphysDataset:readPhyUnits:OtherGroup names cluster labels that
  map to class "other".

  See also EphysDataset.readSortedUnits, EphysDataset.resolvePhyDir,
  ChronuxDataset.spikes, readNPY.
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

<details><summary>Help text</summary>

```text
  [UNITS, INFO] = ds.readSortedUnits() reads the Kilosort4 / phy output in
  ds.sortingResultsDir() (an explicit SortingDir, else the auto-discovered
  kilosortResultsDir) through EphysDataset.readPhyUnits, with the dataset's
  own defaults: the recording rate as the sample-rate fallback, its channel
  numbers, native names and probe file for the SpikeInterface channel
  mapping, and
  its unitIdentity, so every unit is labelled with the subject and
  recording start ("su042_1255_260908T1039") and carries datasetKey.
  The identity is checked first: a Name that does not match NamePattern
  throws EphysDataset:unitIdentity:* before any sorter output is read.

  Options: ResultsDir (override the folder), and every readPhyUnits option
  (Groups, IncludeNoise, Templates, FullTemplates, ChannelMap, FsFallback).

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
X = readWindowUV(obj, sampleOffset, nSamp)
```

Bounded random-access read (readers that support it).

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

##### EphysDataset.refreshMetadata

```matlab
refreshMetadata(obj)
```

Fill header metadata for the recording (no data read).

<details><summary>Help text</summary>

```text
  Re-scans the folder, then asks the reader for Fs, channel names,
  duration and the per-file summary (PerFile). Header-only: no
  amplifier data is read.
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
  dataset output folder: the SpikeInterface engine nests the phy
  output under kilosort4/si/sorter_output, the legacy engine
  writes it into kilosort4/ directly. Returns FOLDER unchanged
  when no candidate holds a params.py.
```

</details>

##### EphysDataset.runKilosort

```matlab
result = runKilosort(obj, opts)
```

Run Kilosort4 natively (no SpikeInterface) via system().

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

<details><summary>Help text</summary>

```text
  RESULT = ds.runKilosort() writes the recording to ds.BinFile (toBin,
  blanking the artifact intervals), writes a settings.json and a run_ks4.py
  into the results dir, then launches Kilosort4 by calling a configurable
  python/conda executable through SYSTEM (not MATLAB's pyenv).
  ds.ProbeFile must point to an existing Kilosort4 probe .json (this class
  never generates probe maps). This is the "kilosort" sorting engine; the
  "spikeinterface" engine is runSpikeInterface.

  The probe's chanMap indexes .bin rows (0-based) directly. Unlike
  runSpikeInterface, sites are not matched to channels by their native
  number, so a recording with a channel disabled at acquisition needs a
  probe that already accounts for the gap.

  RESULT = ds.runKilosort(opts) with name-value options:
    PythonExe      python executable path (default ds.PythonExe)
    CondaEnv       conda env name; when set, uses `conda run -n <env> ...`
    ProbeFile      KS4 probe .json (default ds.ProbeFile)
    ExcludeChannels (1,:) double  1-based channels to drop from sorting
                   (default ds.ExcludeChannels). Excluded channels stay in the
                   .bin (n_chan_bin is unchanged) but are removed from the
                   probe's chanMap/xc/yc/kcoords via a derived probe written to
                   the results dir; the original probe .json is never modified.
    BinFile        existing .bin to sort as is (default: write ds.BinFile
                   from the recording first)
    ArtifactIntervals [k x 2] seconds to blank when writing the .bin
                   ([] = none; default NaN = ds.artifactIntervals(): manual
                   + auto when enabled). Refused when they cover more than
                   EphysDataset.MaxSilencedFraction of the recording.
    ResultsDir     KS4 output dir (default OutputDir/kilosort4)
    NChanBin       n_chan_bin override (default from .bin JSON sidecar or NumChannels)
    Fs             sample rate override (default ds.Fs)
    ExtraSettings  scalar struct merged into settings.json
    DryRun         (1,1) logical  write files + build command, do NOT spawn (default false)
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

  Whether blocking or not, the generated run_ks4.py writes a small
  ks4_status.json (state "done" or "error") in the results dir on completion,
  and a background run also leaves an empty EphysDataset.SortExitMarker there
  once its process exits, so a caller can poll for completion of a
  background run (EphysDataset.sortRunState).

  Python/conda exe and conda env resolve most-specific-first:
  per-call opts -> dataset property -> (manager default, when pushed down).

  A run into the default results dir (kilosortDir) first deletes a
  SpikeInterface run's si/ subfolder there, so kilosortResultsDir finds
  this run's output rather than the older one.

  RESULT struct: status, command, driverCommand, stdoutLog, scriptPath,
  settingsPath, resultsDir, runDir, binFile, probeFile, dryRun, wait,
  statusFile, background, engine ("kilosort"), device, launched.

  See also EphysDataset.launchSorting, EphysDataset.toBin, EPHYSPROJECT.
```

</details>

##### EphysDataset.runSpikeInterface

```matlab
result = runSpikeInterface(obj, opts)
```

Convert + sort with SpikeInterface -&gt; Kilosort4 via system().

Source: [pipeline/@EphysDataset/runSpikeInterface.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/runSpikeInterface.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `PythonExe` | `(1,1) string` | `""` |  |
| `CondaEnv` | `(1,1) string` | `""` |  |
| `ProbeFile` | `(1,1) string` | `""` |  |
| `ExcludeChannels` | `(1,:) double` | `[]` |  |
| `ResultsDir` | `(1,1) string` | `""` |  |
| `Fs` | `(1,1) double` | `NaN` |  |
| `NChan` | `(1,1) double` | `NaN` |  |
| `SIConfig` | `struct` | `struct()` |  |
| `ExtraSettings` | `(1,1) struct` | `struct()` |  |
| `ArtifactIntervals` | `double` | `NaN` |  |
| `Files` | `(1,:) string` | `string.empty(1,0)` |  |
| `DryRun` | `(1,1) logical` | `false` |  |
| `Wait` | `(1,1) logical` | `true` |  |
| `Device` | `(1,1) string` | `""` |  |
| `Launch` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  RESULT = ds.runSpikeInterface() writes an si_config.json and a run_si_ks4.py
  into the dataset's kilosort4 run folder, then launches a configurable
  python/conda executable through SYSTEM (not MATLAB's pyenv). The Python side
  reads the recording directly with SpikeInterface (read_intan), attaches the
  probe built from ds.ProbeFile, applies the SIConfig preprocessing chain
  (optional bandpass / common reference, automatic bad-channel detection, and
  artifact silencing from ds.artifactIntervals), and runs Kilosort4 through
  spikeinterface.run_sorter. No MATLAB-side .bin is written: SpikeInterface
  owns the conversion end to end.

  Unlike runKilosort (which spawns kilosort.run_kilosort on a pre-written
  .bin), this needs no ds.toBin first. ds.ProbeFile must point to an existing
  Kilosort4 probe .json (this class never generates probe maps).

  Output layout: run_sorter writes Kilosort4's native phy files under
  <kilosort4>/si/sorter_output (resolved by ds.kilosortResultsDir); our
  bookkeeping (si_config.json, run_si_ks4.py, ks4_run.log, ks4_status.json)
  lives in <kilosort4>/ so run_sorter's folder wipe never touches it.

  Options (name-value)
    PythonExe        python executable path (default ds.PythonExe)
    CondaEnv         conda env name; when set, uses `conda run -n <env> ...`
    ProbeFile        KS4 probe .json (default ds.ProbeFile)
    ExcludeChannels  (1,:) double  1-based channels to drop (default ds.ExcludeChannels)
    ResultsDir       KS4 run folder (default ds.kilosortDir())
    Fs / NChan       overrides (default ds.Fs / ds.NumChannels)
    SIConfig         scalar struct override (default ds.SIConfig)
    ExtraSettings    scalar struct of Kilosort4 settings merged into ks4 block
    ArtifactIntervals [k x 2] seconds periods to silence; [] silences nothing
                     (default NaN: computed from ds.artifactIntervals(),
                     manual + auto when enabled)
    DryRun           (1,1) logical  write files + build command, do NOT spawn
    Wait             (1,1) logical  block until finished (default true). When
                     false, launched detached (background) with stdout/stderr
                     redirected to the log; result.status is the launcher's.
    Device           (1,1) string  torch device for the run ("cuda:1", "cpu";
                     default "" = Kilosort4's choice), see launchSorting
    Launch           (1,1) logical  start the run (default true). false
                     writes the run files and returns; ds.launchSorting(
                     result) starts it later (EphysPipeline.runSorting waits
                     for a free slot in between).

  Whether blocking or not, run_si_ks4.py writes ks4_status.json (state "done"
  or "error") in the run folder on completion, and a background run also
  leaves an empty EphysDataset.SortExitMarker there once its process exits,
  so a caller (pollKSRuns) can poll a background run exactly as for
  runKilosort (EphysDataset.sortRunState).

  RESULT struct: status, command, driverCommand, stdoutLog, scriptPath,
  settingsPath, resultsDir, runDir, probeFile, excludeChannels, dryRun,
  wait, statusFile, background, engine ("spikeinterface"), device,
  launched.

  See also EphysDataset.launchSorting, EphysDataset.runKilosort,
  EphysDataset.artifactIntervals,
  EphysDataset.kilosortResultsDir.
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
  confirmed present, so a failed or cancelled run never leaves a
  complete-looking file behind. (save() reports a variable it could
  not store, e.g. over 2 GB with -v7, as a warning and omits it;
  that is treated as a failure here.) Shared by toMat, spikesToMat
  and the exporters (export<Format>).
```

</details>

##### EphysDataset.setTrialPairing

```matlab
setTrialPairing(obj, P, status, opts)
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
  trial-line intervals dropped from the start or the end) as "unreviewed";
  ds.setTrialPairing(P, "approved") marks it reviewed. The record
  (TrialPairing) is written to the manifest under behavior.pairing, and
  later pairTrials calls reuse it while the session and the trial-line
  intervals match its fingerprint. ds.setTrialPairing([]) clears it.

  Options
    Auto   false (default): true records an approval as automatic
           (auto_approved; see autoApproveTrialPairing)

  See also EphysDataset.pairTrials, EphysDataset.autoApproveTrialPairing,
  pairEpsychTrials.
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

##### EphysDataset.sortingResultsDir

```matlab
p = sortingResultsDir(obj)
```

Folder holding the sorted units for this dataset.

<details><summary>Help text</summary>

```text
  Returns SortingDir when it is set (an explicit association, e.g.
  a phy-curated copy or results sorted on another machine), else
  the auto-discovered kilosortResultsDir(). Every consumer of
  sorted output (Review tab, phy launch, readSortedUnits,
  ChronuxDataset.spikes) goes through this accessor.
```

</details>

##### EphysDataset.sortingStruct

```matlab
s = sortingStruct(obj)
```

Manifest block describing the sorted-output association.

<details><summary>Help text</summary>

```text
  results_dir  folder holding params.py ("" when none exists yet)
  source       "manual" when SortingDir is set, else "auto"
  curated      true when a phy cluster_group.tsv is present
  num_units    rows of the label table (NaN when none)
  updated      modification time of spike_clusters.npy ("" if none)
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
  the ks4_status.json that runKilosort / runSpikeInterface
  drivers write when they finish: STATE is its "done" or
  "error" ("cancelled" for a run ended by stopSortRun), and
  "running" while there is none yet (or it is caught
  mid-write). A run whose process has exited (the
  SortExitMarker beside the status file) without writing a
  status is an "error". MESSAGE is the driver's error
  message, or why the run counts as failed ("" otherwise).
```

</details>

##### EphysDataset.spikesToMat

```matlab
out = spikesToMat(obj, opts)
```

Detect and/or load spikes for this recording and save a .mat.

Source: [pipeline/@EphysDataset/spikesToMat.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysDataset/spikesToMat.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `File` | `(1,1) string` | `""` |  |
| `Source` | `(1,1) string` | `"detect"` | `mustBeMember(opts.Source, ["detect","sorted","both"])` |
| `DetectOptions` | `(1,1) struct` | `struct()` |  |
| `Channels` | `(1,:) double` | `[]` | `mustBeInteger, mustBePositive` |
| `RejectArtifacts` | `(1,1) logical` | `true` |  |
| `ArtifactIntervals` | `double` | `NaN` |  |
| `Groups` | `(1,:) string` | `["good" "mua"]` |  |
| `IncludeNoise` | `(1,1) logical` | `false` |  |
| `Templates` | `(1,1) logical` | `true` |  |
| `MatVersion` | `(1,1) string` | `"-v7.3"` | `mustBeMember(opts.MatVersion, ["-v7.3", "-v7"])` |
| `Overwrite` | `(1,1) logical` | `false` |  |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  OUT = ds.spikesToMat(Name=Value) writes one MAT-file per dataset holding
  spike events from up to two sources:
    * "detect"  voltage-threshold detection over the whole recording with
                EphysDataset.detectSpikes (one entry per channel), with
                events inside artifact periods removed;
    * "sorted"  the sorted units associated with the dataset, read with
                EphysDataset.readSortedUnits (Kilosort4 / phy output, with
                phy-curated labels).
  The recording files are only read. The file is written atomically (see
  EphysDataset.saveAtomically), so a failed or cancelled run never leaves a
  complete-looking file behind. The file is rewritten as a whole: whichever
  sources are enabled are present, the others are stored as [].

  Variables in the file
  ---------------------
    detected    struct or []: ts {1 x nChan} spike times (s, (index-1)/Fs,
                recording-relative), wf {1 x nChan} [nSpikes x nWin] uV or
                [] when waveforms were not requested, info (detectSpikes'
                info, filtered to the kept events), channels (1-based
                recording channels, in order), channelNames, and detection
                (the options used, the artifact intervals applied and
                nRejectedArtifact per channel)
    units       struct or []: the readSortedUnits struct (unitId, group,
                times, samples, channel, templateWaveform, ...)
    conversion  provenance (tool, created, dataset, sourceFolder, ...)

  Options
  -------
    File              target path (default <outputFolder>/<Name>_spikes.mat)
    Source            "detect" (default) | "sorted" | "both"
    DetectOptions     struct of detectSpikes options (Filter, Band,
                      ThresholdMethod, Threshold, Waveforms, WindowMs,
                      MaxChunkSamples, UseParallel, MaxWorkers, ...). Do not
                      include Fs, ChannelOrder or ProgressFcn here.
    Channels          1-based recording channels to detect on, in order
                      ([] = all)
    RejectArtifacts   true (default): drop detected events inside the
                      artifact periods (ArtifactIntervals, else
                      ds.artifactIntervals(): manual periods always, the
                      automatic detector when ds.ArtifactConfig.Enabled)
    ArtifactIntervals [k x 2] seconds to use instead of ds.artifactIntervals()
                      ([] = none; default NaN = ds.artifactIntervals())
    Groups            sorted units to keep by phy label (default ["good" "mua"])
    IncludeNoise      keep clusters labelled "noise" (default false)
    Templates         read template waveforms for sorted units (default true)
    MatVersion        "-v7.3" (default) | "-v7"
    Overwrite         false (default): error if File already exists
    ProgressFcn       ProgressFcn(nDone, nTotal, message); may throw to abort

  OUT: file, bytes, seconds, source, nChannels, nDetected (per channel),
  nRejectedArtifact (per channel), nUnits, matVersion.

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
  statusFile, or a LaunchedRuns element's). Every process whose command
  line names the run folder's driver (<run folder>\run_si_ks4.py or
  run_ks4.py: the launcher's cmd.exe, conda, Python) is ended with its
  child processes (taskkill /T on Windows, pkill elsewhere). Then
  ks4_status.json is written as {"state": "cancelled", "message":
  "stopped by the user"} and the SortExitMarker beside it, so
  sortRunState reports "cancelled" and the run's slot frees. Whatever
  Kilosort4 had written so far stays in the run folder.

  STOPPED is false, and nothing is touched, when the run is not running
  (sortRunState: it has finished, failed or was stopped). MESSAGE says
  how many processes were ended ("" when STOPPED is false). A run whose
  processes are already gone (say, after a reboot) is marked cancelled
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
| `WriteMeta` | `(1,1) logical` | `true` |  |
| `BinFile` | `(1,1) string` | `""` |  |
| `ArtifactIntervals` | `double` | `NaN` |  |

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
    Scale          (1,1) double  multiplier before cast (default ds.Scale)
    Offset         (1,1) double  added after scaling (default 0)
    Dtype          string        on-disk class (default ds.Dtype)
    Filter         (1,1) logical  high/band-pass before writing (default false)
    FilterType     "highpass"|"lowpass"|"bandpass" (default "highpass")
    FilterCutoff   scalar or [lo hi] Hz  (default 300)
    FilterOrder    (1,1) double          (default 4)
    FilterEdgeMode "independent"|"overlap" (default "independent")
    OverlapSamples (1,1) double  samples carried across file edges (overlap mode)
    Blank          (1,1) logical  force automatic artifact detect + blank.
                   When false, blanking still runs if ds.ArtifactConfig.Enabled.
    ArtifactMethod / ArtifactThreshold / ArtifactRmsWindowMs / ArtifactMergeGapMs /
    ArtifactMinChannels / ArtifactPadMs   detection params; each falls back to
                   ds.ArtifactConfig when left at its default. See
                   detectArtifacts (RmsWindow/MergeGap/Pad are in milliseconds).
    ArtifactIntervals [k x 2] recording-relative seconds to blank instead of
                   the manual periods and the detector ([] = blank nothing;
                   default NaN = ManualArtifacts, plus detection as above)
    WriteMeta      (1,1) logical  write JSON sidecar (default true)
    BinFile        (1,1) string   override output path (default ds.BinFile)

  Output INFO struct: filename, dtype, nChan, nSamples, fs, scale, offset,
  nClipped, nBytes, metaFile (if written), nManualBlanked, nAutoBlanked, and
  autoArtifact (struct: enabled, method, threshold, rmsWindowMs, mergeGapMs,
  minChannels, padMs, nBlanked, fraction, pctDuration, nIntervals, channelCounts).

  GUARD: every file must have the same amplifier channel count as the first;
  a flat int16 .bin cannot represent a mid-dataset channel-count change.

  See also MATRIX2KILOSORT, EphysDataset.matrixToBin, EphysDataset.filterContinuous.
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
| `Overwrite` | `(1,1) logical` | `false` |  |
| `ProgressFcn` |  | `[]` |  |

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
  AUX (the accelerometer inputs) is written only when the recording has
  them: a requested AUX that is absent gets no _AUX file.

  The file is written to "~<name>.partial.mat" next to the target and
  renamed only after save() finishes without warnings and every variable is
  confirmed present, so a failed or cancelled run never leaves a
  complete-looking file behind. (save() reports a variable it could not
  store, e.g. over 2 GB with -v7, as a warning and omits it; that is treated
  as a failure here.)

  Options
  -------
    File           target .mat path (default:
                   <outputFolder()>/<Name>_extract.mat); the base name
                   of the per-type files when SeparateFiles
    SeparateFiles  false (default): one file; true: one file per signal
    SignalOptions  struct of deriveSignals options (dataTypeOut, LFP_Fs,
                   keepAmpChannels, ...); omitted fields use its defaults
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
  (struct array: name, count), badChannels (the channels actually
  interpolated, from info.importOptions).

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

##### EphysDataset.unitIdentity

```matlab
id = unitIdentity(obj)
```

Subject, recording start and key labelling this dataset's units.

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

##### EphysDataset.writeManifest

```matlab
writeManifest(obj)
```

Write/refresh this dataset's JSON manifest on disk.

<details><summary>Help text</summary>

```text
  Called by the app whenever metadata, the assigned probe/exclusions,
  or Kilosort4 output change. Failures warn but never interrupt the
  caller (the manifest is a convenience, not the source of truth).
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
