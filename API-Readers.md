`EphysReader` is the abstract contract between an acquisition system and the pipeline. Everything above the raw-data layer — artifacts, spike detection, derived signals, sorting, manifests, exports, the GUI — talks to an `EphysDataset`, and the dataset talks to a reader. Four readers ship with the pipeline: [`IntanReader`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@IntanReader/IntanReader.m) for Intan RHD2000 recordings in all three layouts, [`BinaryReader`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@BinaryReader/BinaryReader.m) for the universal `recording.json` + flat binary format, [`OpenEphysReader`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@OpenEphysReader/OpenEphysReader.m) for Open Ephys GUI sessions (Binary, Open Ephys and NWB formats) and [`TDTReader`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@TDTReader/TDTReader.m) for TDT Synapse (and OpenEx) blocks.

For converting a recording to the universal format see [Custom recording formats](Custom-Recording-Formats); for the reader options see [Pipeline configs](Pipeline-Configs#reader-options-acquisition).

<!-- toc -->
**Contents**

- [The contract](#the-contract)
  - [Properties a reader fills](#properties-a-reader-fills)
  - [Abstract methods](#abstract-methods)
  - [Optional overrides](#optional-overrides)
  - [Reader options](#reader-options)
  - [Channel numbers](#channel-numbers)
- [The universal data struct](#the-universal-data-struct)
- [The registry](#the-registry)
- [How EphysDataset delegates](#how-ephysdataset-delegates)
- [IntanReader](#intanreader)
  - [Layout detection](#layout-detection)
  - [Files and metadata](#files-and-metadata)
  - [Scaling to microvolts](#scaling-to-microvolts)
  - [Software notch (files before version 3.0)](#software-notch-files-before-version-30)
  - [Auxiliary, board ADC and digital inputs](#auxiliary-board-adc-and-digital-inputs)
  - [Streaming and random access](#streaming-and-random-access)
- [BinaryReader](#binaryreader)
  - [The descriptor](#the-descriptor)
  - [Digital inputs](#digital-inputs)
  - [Reading](#reading)
  - [Writing a descriptor](#writing-a-descriptor)
- [OpenEphysReader](#openephysreader)
  - [Formats and folders](#formats-and-folders)
  - [Reader options](#reader-options-1)
  - [Files and metadata](#files-and-metadata-1)
  - [Channels and scaling](#channels-and-scaling)
  - [TTL / digital events](#ttl--digital-events)
  - [Streaming and random access](#streaming-and-random-access-1)
- [TDTReader](#tdtreader)
  - [Files and folders](#files-and-folders)
  - [Reader options and the amplifier stream](#reader-options-and-the-amplifier-stream)
  - [Epocs](#epocs)
  - [Streaming and random access](#streaming-and-random-access-2)
- [Storage format and the `.bin`](#storage-format-and-the-bin)
- [Error identifiers](#error-identifiers)
- [Reference](#reference)
  - [EphysReader](#ephysreader)
  - [IntanReader](#intanreader-1)
  - [BinaryReader](#binaryreader-1)
  - [OpenEphysReader](#openephysreader-1)
  - [TDTReader](#tdtreader-1)

<!-- /toc -->

## The contract

Source: [pipeline/@EphysReader/EphysReader.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysReader/EphysReader.m).

### Properties a reader fills

Every property is `SetAccess = protected`: callers read them, only the reader writes them.

| Property | Filled by | Meaning |
| --- | --- | --- |
| `Folder` | constructor | the recording folder |
| `Name` | constructor | display name (the folder leaf) |
| `Options` | constructor | the reader options (the config's `Acquisition` section), see [Reader options](#reader-options) |
| `RecordingFormat` | `discoverFiles` | format id; `"unknown"` means this reader found nothing |
| `Files` | `discoverFiles` | file names making up the recording, relative to `Folder` |
| `NumFiles` | `discoverFiles` | number of data units (not always `numel(Files)`) |
| `AcqDate` | `discoverFiles` or `refreshMetadata` | acquisition time, `NaT` when unknown |
| `Fs` | `refreshMetadata` | amplifier sample rate (Hz) |
| `NumChannels` | `refreshMetadata` | amplifier channel count |
| `ChannelNames`, `NativeNames` | `refreshMetadata` | `1 x nChan` custom / hardware names |
| `ChannelNumbers` | `refreshMetadata` | `1 x nChan` 0-based hardware numbers, reported with the sorted units; not what a probe `chanMap` refers to (see [Channel numbers](#channel-numbers)) |
| `DigInNames`, `DigInNativeNames` | `refreshMetadata` | aligned custom / native digital-line names; the custom name equals the native one when the format has none |
| `Duration` | `refreshMetadata` | seconds |
| `PerFile` | `refreshMetadata` | per-file summary struct array |
| `Gaps` | `refreshMetadata` | the jumps of the acquisition clock the rows hide: `file`, `row` (the first row after the jump), `samples` (positive when samples are missing, negative when the clock went back); empty when the clock is continuous |
| `DroppedChannels` | `refreshMetadata` | amplifier channels left out because the recording's files do not all hold them (a channel switched off, or on, while it recorded): `native`, `name`, `file` (the first file that differs on it), `row` (that file's first recording row); empty for a reader whose files cannot differ. The channels above are then those every file holds |

`PerFile` must carry at least `name` and `numAmplifierSamples`; `EphysDataset.NumSamples` is `sum([PerFile.numAmplifierSamples])`. All four built-in readers fill the fuller Intan-shaped summary (`name`, `bytesPerBlock`, `numDataBlocks`, `numAmplifierSamples`, `recordTime`, `numAmplifierChannels`, `numBoardDigIn`, `headerBytes`, `datenum`, `partialBlock`, `dataPresent`), which is what the GUI tables display; fields a format has no value for are `NaN`.

`Kind` is an abstract constant: a short reader id (`"intan"`, `"binary"`, `"openephys"`, `"tdt"`) written into the dataset manifest and keyed into the digital-events cache.

### Abstract methods

| Signature | Must do / return |
| --- | --- |
| `discoverFiles(obj)` | inventory `Folder`: set `RecordingFormat`, `Files`, `NumFiles`. Leave `RecordingFormat = "unknown"` and `Files` empty when the folder is not one of its recordings |
| `refreshMetadata(obj)` | header-only metadata (the table above). No amplifier data may be read |
| `plan = streamPlan(obj, opts)` | a struct array of bounded chunks; accepts `Files` and `MaxChunkSamples` |
| `X = readChunkUV(obj, chunk)` | one chunk as `[nSamples x nChan]` **double microvolts**, all channels in header order. `[]` or `0x0` means the chunk holds no amplifier data and is skipped |
| `data = readData(obj, opts)` | the whole recording as the universal data struct below |

Abstract statics:

| Signature | Must return |
| --- | --- |
| `tf = claims(folder)` | true when this reader recognizes `folder`. Called on every candidate folder, so it must be cheap and must not read data |
| `folders = findRecordingFolders(root, recursive, options)` | every folder under `root` holding one of its recordings. `options` is the reader options struct; readers whose folder layout does not depend on it accept and ignore it |

One `streamPlan` element describes one read:

| Field | Meaning |
| --- | --- |
| `kind` | reader-private tag dispatched on by `readChunkUV` |
| `name` | display label (a file name, or `samples a-b`) |
| `file` | full path, or `""` when the chunk is not one file |
| `sampleOffset` | 0-based recording-global sample offset |
| `nSamples` | amplifier samples in this chunk; `NaN` when the count is unknown, which forces serial processing |

For random access to work, `sampleOffset` must be a recording-global offset, not a per-file one.

### Optional overrides

| Method | Default |
| --- | --- |
| `tf = supportsRandomAccess(obj)` | `false` |
| `X = readWindowUV(obj, sampleOffset, nSamp)` | errors `EphysReader:NotSupported`; override together with `supportsRandomAccess` |
| `E = readDigitalEvents(obj, ProgressFcn=)` | reads the recording through `readData(KeepChannels=1, Precision="single", ProgressFcn=...)` and returns `events` (native-keyed, as in `readData`), `Fs`, `nSamples`, `digInNames`, `digInNativeNames`. Override when the digital lines can be decoded without the amplifier; all four built-in readers do |
| `S = storageFormat(obj)` | how the amplifier samples are stored: `gainUV` (`1 x NumChannels` microvolts per stored unit), `class` (`"int16"`, `"uint16"`, `"single"`, ...) and `offset` (stored units subtracted before the gain), so µV = (stored − `offset`) .* `gainUV`. The default knows nothing (`gainUV` `NaN`, `class` `""`); see [Storage format and the `.bin`](#storage-format-and-the-bin) |
| `m = metadataStruct(obj)` | generic: the header metadata (including `ChannelNumbers` and `DigInNativeNames`) as one struct |

Static helpers every reader can use:

| Helper | Does |
| --- | --- |
| `EphysReader.highSegments(x, Fs)` | a logical line to `[k x 2]` `[t_on t_off]` seconds using `t = row/Fs`, the convention every reader's digital events follow |
| `EphysReader.highRuns(x, offset)`, `EphysReader.joinRuns(parts)` | a line's high runs as `[first last]` 1-based rows (plus `offset`); the runs of consecutive blocks joined across the block boundaries. Together they decode a long line block by block with only logical temporaries |
| `EphysReader.wordBit(w, bit)` | line `bit` (0-based) of 16-bit digital words; a bit outside 0..15 is never high |
| `EphysReader.planWindows(total, maxChunk, minLast)` | 0-based offsets and lengths of a stream plan's sample windows; a last window shorter than `minLast` (the readers pass one second) joins the one before it, so no chunk is too short to filter |
| `EphysReader.eventKey(name)` | the `events` field name of a line name (`matlab.lang.makeValidName`) |
| `EphysReader.trailingNumbers(names)` | the trailing digits of each name as a number, `NaN` when there are none |
| `EphysReader.checkChannelNumbers(nums, where)` | `nums` when they are unique whole numbers ≥ 0, else `0..n-1` with an `EphysReader:ChannelNumbersNotUnique` warning naming `where` |
| `EphysReader.readerOptions(options, key)` | a reader's sub-struct of the reader options (`options.(key)`), or `struct()` when absent |

A reader's constructor must accept `(folder, options)` **and** `""` (returning an empty object), because `EphysReader.forFolder` calls `feval(className, folder, options)` and because MATLAB needs a no-argument default for arrays. Store `options` in `obj.Options`.

### Reader options

Readers are built as `Reader(folder, options)`, where `options` is the pipeline config's `Acquisition` section (pushed to every dataset as `EphysDataset.ReaderOptions`). Each reader reads its own sub-struct through `EphysReader.readerOptions(options, key)` and ignores the rest. Intan and universal-binary recordings take none; `OpenEphysReader` reads `options.OpenEphys` (see [OpenEphysReader](#openephysreader)) and `TDTReader` reads `options.TDT` (see [TDTReader](#tdtreader)).

| Field | Default | Meaning |
| --- | --- | --- |
| `Acquisition.OpenEphys.Recordings` | `"concatenate"` | `"concatenate"` \| `"separate"` \| `"single"`: what a dataset is when a session holds several recordings |
| `Acquisition.OpenEphys.RecordNode` | `""` | Record Node id (`""` = the only one; the lowest id, with a warning, when there are several) |
| `Acquisition.OpenEphys.Stream` | `""` | continuous stream name (`""` = the one with the most headstage channels) |
| `Acquisition.TDT.Stream` | `""` | the stream store read as the amplifier channels (`""` = the one with the most channels, the highest rate among those) |
| `Acquisition.TDT.GainToMicrovolts` | `NaN` | microvolts per stored unit (`NaN` = 1e6 for float streams, which TDT stores in volts; required for a stream stored as integers) |

`EphysPipelineConfig.validate` rejects an unknown `Recordings` value, a `RecordNode` that is not blank or all digits, and a `GainToMicrovolts` that is neither `NaN` nor positive (the `TDTReader` constructor refuses that too, `TDTReader:BadGain`).

### Channel numbers

`ChannelNumbers` holds the 0-based hardware number of each amplifier channel. They are reported with the sorted units: `readSortedUnits` passes them to `readPhyUnits`, which fills each unit's `channelNumber`. A probe's `chanMap` does **not** refer to them: its values are `.bin` rows (recording order, 0-based), for sorting and every probe display alike, so a recording with a channel disabled at acquisition needs a probe that accounts for the gap. They must be unique; a reader that cannot make them unique numbers the channels by position (`0..n-1`) through `checkChannelNumbers`, which warns `EphysReader:ChannelNumbersNotUnique`.

| Reader | Numbers from |
| --- | --- |
| `IntanReader` | the trailing digits of the native name (`A-012` → 12). A multi-port recording repeats numbers (`A-000`, `B-000`), so it falls back to positions |
| `BinaryReader` | the descriptor's `channel_numbers`, else `0..n_chan-1` |
| `OpenEphysReader` | `CH13` → 12, else the name's trailing digits, else the position |
| `TDTReader` | the stream's channel `k` (`Ch13`) → `k − 1` (12) |

## The universal data struct

`readData` returns the same struct for every reader, so nothing above the reader layer is format-specific.

| Field | Contents |
| --- | --- |
| `amplifier` | `[nSamples x nChan]` double or single, **microvolts** |
| `Fs` | amplifier sample rate (Hz) |
| `t` | `[nSamples x 1]` seconds, `t = (row-1)/Fs` |
| `channelNames`, `nativeNames` | `1 x nChan` custom / hardware names |
| `channelOrder` | `1 x nChan` indices into the recording's channels (`KeepChannels`, or `1:nChan`) |
| `events` | struct, one field per digital line, keyed by the line's **native** name (`EphysReader.eventKey`) -> `[k x 2]` `[t_on t_off]` seconds, `t = row/Fs` |
| `digInNames`, `digInNativeNames` | aligned custom / native digital-line names |
| `boardADC` | board ADC volts, or `[]` |
| `aux`, `auxFs` | `[nAuxSamples x nAux]` accelerometer volts and its rate, or `[]` / `NaN` |
| `auxNames`, `auxNativeNames` | aux channel names (empty without aux) |
| `files` | files read, chronological |
| `fileSampleCounts` | per-file (per-recording for Open Ephys, one count for a TDT block) amplifier sample counts |
| `units` | `"microvolts"` |
| `source` | `struct('Folder', ..., 'Name', ...)` |

A reader always keys `events` by the native names (`DIGITAL_IN_04`, `TTL4`, a TDT epoc store such as `PC0_`, or the line names of `recording.json`). `EphysDataset.readData` and `EphysDataset.digitalEvents` then rename the lines through `EphysDataset.relabelEvents`: `LabelField` (`"custom"` | `"native"`) picks each line's default name and `LineNames` (`"native=name"` entries, e.g. `"TTL4=InTrial"`) overrides it; both default to the dataset's `TrialConfig`, which the pipeline fills from `Signals.LabelField` / `Signals.LineNames`. See [Pipeline configs](Pipeline-Configs#naming-digital-lines).

Event times are one sample later than amplifier times: `t = row/Fs` for events, `t = (row-1)/Fs` for `t` and for spike times. This is deliberate and shared by every reader.

## The registry

| Call | Does |
| --- | --- |
| `EphysReader.readerClasses()` | `["IntanReader", "BinaryReader", "OpenEphysReader", "TDTReader", <registered>]` — built-ins first |
| `EphysReader.register("MyReader")` | append a class to the registry; errors `EphysReader:NoSuchClass` when no such class is on the path |
| `EphysReader.forFolder(folder, Options=)` | the first class whose `claims` returns true, constructed as `Reader(folder, Options)` and with `discoverFiles` already called; `[]` when none claims it |
| `EphysReader.findAllRecordingFolders(root, recursive, Options=)` | stable union of every reader's `findRecordingFolders(root, recursive, Options)` |

`register` stores the class name in a **private persistent variable**, so the registry lives only as long as the MATLAB session and is not saved anywhere. Register a custom reader again in every session (and in any batch run) before scanning.

Built-ins are asked first, so a registered reader cannot take over a folder that `IntanReader`, `BinaryReader`, `OpenEphysReader` or `TDTReader` already claims. `forFolder` and `findAllRecordingFolders` catch any exception a reader throws, turn it into an `EphysReader:ReaderFailed` warning, and carry on with the next class — a broken reader degrades discovery rather than stopping it.

```matlab
EphysReader.register("MyReader");
EphysReader.readerClasses()
r = EphysReader.forFolder("D:\EPHYS\SUBJ01\SUBJ01_2026-09-17_10-30-00", ...
    Options=struct('OpenEphys', struct('Recordings', "concatenate")));
r.Kind, r.RecordingFormat, r.Files
```

## How EphysDataset delegates

| `EphysDataset` method | Delegates to |
| --- | --- |
| `discoverFiles` | `EphysReader.forFolder(Folder, Options=ReaderOptions)`, then copies `RecordingFormat`, `Files`, `NumFiles`, `AcqDate` |
| `refreshMetadata` | `Reader.refreshMetadata`, then copies `Fs`, `NumChannels`, `ChannelNames`, `NativeNames`, `ChannelNumbers`, `DigInNames`, `DigInNativeNames`, `Duration`, `PerFile`, `Gaps`, `DroppedChannels`, `Files`, `NumFiles`, `AcqDate` |
| `streamPlan`, `readChunkUV`, `readWindowUV`, `supportsRandomAccess` | the same reader methods |
| `readData` | `Reader.readData`, then `relabelEvents(LabelField, LineNames)` and overwrites `data.source` with the dataset's `Folder` / `Name` |
| `digitalEvents` | `Reader.readDigitalEvents(ProgressFcn=...)`, cached native-keyed as `<outputFolder>/<Name>_events.mat` (fingerprint: reader `Kind`, `Files`, `NumSamples` and the files' modification times, so a file written again is read again), then `relabelEvents` — renaming a line never re-reads the recording |
| `binScale` | `Reader.storageFormat`, for the `.bin`'s units per microvolt (see [Storage format and the `.bin`](#storage-format-and-the-bin)) |
| `EphysDataset.detectFormat(folder, ReaderOptions=)` | `EphysReader.forFolder(folder, Options=...).RecordingFormat`, or `"unknown"` |

`ds.Reader` is `SetAccess = protected` and is `[]` when no registered reader claims the folder; the dataset then reports `RecordingFormat = "unknown"` and no files. Methods that need raw data call `requireReader(what)` first, which re-runs discovery once and then errors `EphysDataset:NoReader`. Pipeline steps only ever test `RecordingFormat == "unknown"`. Setting `ds.ReaderOptions` to a different value drops the reader, so the next access rebuilds it with the new options (call `refreshMetadata` for fresh metadata).

Several consumers use the registry directly, with the config's `Acquisition` section as `Options`: `EphysProject.discover` and `DatasetTracker.findRecordings` call `EphysReader.findAllRecordingFolders`, and `findCopySessions` calls `forFolder` for header durations (always in `"concatenate"` mode, because an Open Ephys session is copied whole). A folder counts as a recording for the project, the tracker and the GUI exactly when some reader claims it — so for Open Ephys the recording mode decides which folders are datasets, and changing it needs a rescan. The dataset manifest records `reader` as the reader's `Kind`; nothing reads it back.

Because a dataset handle (including its reader) is serialized to parallel-pool workers, reader state that must not travel belongs in `Transient` properties. `IntanReader` keeps its cached split layout and parsed file headers that way.

## IntanReader

Handles the three RHD2000 layouts. `IntanReader.parseIntanHeader(file)` (a public static) reads one `*.rhd` header without its data. `Kind` is `"intan"`; the constructor accepts reader options and ignores them.

`AcqDate` is the time RHX puts in its names: the first traditional file's `<prefix>_yyMMdd_HHmmss.rhd`, or a split recording's folder `<prefix>_yyMMdd_HHmmss` (`IntanReader.nameTime`). Without one it is worked back from a modification time, which RHX sets when it closes a file: the first file's less that file's duration (traditional), or the first amplifier file's less the recording's duration (split). `IntanReader:NoStartTime` warns when neither works.

### Layout detection

`IntanReader.detectFormat(folder)` checks **in this order**; the first match wins.

| `RecordingFormat` | Detected when the folder contains | Amplifier data on disk |
| --- | --- | --- |
| `"one-file-per-signal"` | `info.rhd` **and** `amplifier.dat` | one flat int16 file, channel-major per sample |
| `"one-file-per-channel"` | `info.rhd` **and** any `amp-*.dat` | one int16 file per channel, `amp-<native name>.dat` |
| `"traditional"` | any `*.rhd` | one or more `*.rhd` files with embedded data blocks |
| `"unknown"` | none of the above | none |

Both split layouts require `info.rhd`; a folder holding `amplifier.dat` without it is not a split recording. Note the consequence of the fall-through: a folder with `info.rhd` and no `.dat` files matches the `*.rhd` test and is classified `"traditional"`, with `info.rhd` as its only file.

`claims` is `detectFormat(folder) ~= "unknown"`. `findRecordingFolders` lists folders directly containing at least one `*.rhd`; `info.rhd` matches that glob, so split layouts are found as well.

### Files and metadata

| Layout | `Files` | `NumFiles` | Sample count from |
| --- | --- | --- | --- |
| traditional | every `*.rhd`, sorted by `datenum` | number of `*.rhd` files | each file's header (whole data blocks) |
| split | `"info.rhd"` | `1` | the `.dat` file size(s) |

For traditional recordings the sample rate and the digital lines come from the first file, and the amplifier channels are those **every file holds** (by native name), in the first file's order. RHX lets a channel be switched off, or on, while it records, and the files from then on lack it, or hold it: such a channel is left out of every read (a flat `.bin` cannot hold a channel for part of a recording), the scan warns once (`IntanReader:refreshMetadata:ChannelsDropped`, naming the channels and the files they change at), and `DroppedChannels` lists each with the file and row it changes at. A channel switched off during a recording is thus off for all of it; to keep the rows it recorded before, split the recording at that file. A file whose sample rate differs is refused (`IntanReader:refreshMetadata:RateMismatch`). A truncated trailing data block warns (`:PartialBlock`) and is not counted. Extra digital lines in later files are ignored.

`ChannelNumbers` come from `IntanReader.channelNumbersFor(nativeNames, where)`: the trailing digits of each native name, or positions (with `EphysReader:ChannelNumbersNotUnique`) when several ports repeat them. `DigInNames` are the custom line names from the header and `DigInNativeNames` the native ones.

### Scaling to microvolts

| Layout | Conversion |
| --- | --- |
| traditional | µV = 0.195 × (uint16 − 32768) — offset binary |
| split (`*.dat`) | µV = 0.195 × int16 — already centered, **no** 32768 offset |

The values are the same whether a whole file is read or a chunk or window straight from the data blocks. `storageFormat` reports 0.195 µV per stored unit: `uint16` with offset 32768 (traditional) or `int16` (split).

### Software notch (files before version 3.0)

Traditional files saved before version 3.0 with the software notch on hold unfiltered data, and Intan's reader filters them with a 50 or 60 Hz notch, 10 Hz wide (`IntanReader.NotchBandwidth`). `IntanReader.notchFilter(X, Fs, fNotch, zi)` is that filter (Intan's per-sample loop, as one `filter` call), and every read applies it as one stream over each run of consecutive files with the same notch, not file by file. A read further in starts the filter `IntanReader.notchLeadIn(Fs)` samples (1.76 s) before its first row, by which point it has forgotten how it started, so a window equals the same rows of the whole run filtered in one go, to rounding.

### Auxiliary, board ADC and digital inputs

| Signal | traditional | one-file-per-signal | one-file-per-channel |
| --- | --- | --- | --- |
| digital in | from the `*.rhd` blocks | `digitalin.dat` (uint16, bit `native_order` per line) | per line, `board-<native name>.dat` (RHX: `board-DIGITAL-IN-01.dat`), else `board-DIN-<native_order, 2 digits>.dat` (the older RHD2000 Interface) |
| board ADC (`IncludeADC`) | from the blocks | `analogin.dat` (uint16) | `[]` |
| aux input (`IncludeAux`) | from the blocks, at `aux_input_sample_rate` | `auxiliary.dat` (uint16) | `[]` |

A one-file-per-channel line with neither file is left out with the warning `IntanReader:splitDigitalEvents:NoDigitalFile`, which a one-file-per-signal recording without `digitalin.dat` gives too (it then has no events).

Volt conversions are the same for the embedded blocks and for `analogin.dat` / `auxiliary.dat`: board mode 1 gives `152.59e-6 × (raw − 32768)`, board mode 13 gives `312.5e-6 × (raw − 32768)`, any other mode gives `50.354e-6 × raw`; aux is `37.4e-6 × raw` volts.

The aux rate is inferred rather than assumed: RHX writes `auxiliary.dat` at the full amplifier rate (each value held for four samples) while older writers use `Fs/4`, so `auxFs` is `Fs` when the aux sample count is within 4 of the amplifier count and `Fs/4` otherwise.

Events are keyed by the native line names on every layout.

### Streaming and random access

`streamPlan` emits one `"rhd"` chunk per file for traditional recordings, with a recording-global `sampleOffset` (`NaN` for a file the header parse did not see), and `"split"` sample windows otherwise. `MaxChunkSamples` caps the window; the default is about 250 MB of double (`floor(2.5e8 / (nChan * 8))` samples) but never less than one second, and a last window shorter than one second joins the one before it (`planWindows`). `opts.Files` selects and orders the files for traditional recordings only.

`supportsRandomAccess` is true for every layout. `readWindowUV` reads a traditional recording from the data blocks the window covers, across file boundaries (`recordingRows`), so a window costs its own size (plus the notch lead-in), not whole files; the split layouts seek into the flat `.dat` file(s). A short final window returns only the rows actually present; for one-file-per-channel reads the result is trimmed to the shortest channel.

`readData` forwards split recordings to `readSplitAll`, which returns the identical struct. Two differences are worth knowing:

- `Precision="single"` halves peak memory on both paths: traditional files are cast as each file is read, and the split path reads its windows into one matrix of the requested class holding only `KeepChannels`.
- `Concatenate=false` returns cell arrays and `t = []`. Only the traditional path also leaves `events` empty; the split path still fills them.

`readDigitalEvents` is overridden: it decodes only the digital inputs, in bounded pieces (a traditional file's data blocks in batches, keeping their digital words; a split recording's `digitalin.dat` or per-line files window by window), and returns the events `readData` gives. Traditional recordings follow `readData`: the lines are the first file's, and a line high across a file boundary is one interval.

## BinaryReader

One folder, one descriptor named `recording.json`, one flat channel-major binary. `Kind` is `"binary"` and `RecordingFormat` is `"binary"`. Constants: `DescriptorName = "recording.json"`, `Schema = "ephys-recording/1"`. Read-only properties `Descriptor` (the parsed JSON) and `DataFile` (the absolute path of the binary). The constructor accepts reader options and ignores them.

### The descriptor

`BinaryReader.claims(folder)` is true only when `recording.json` exists **and** decodes to a struct whose `schema` is exactly `"ephys-recording/1"`. That is the only marker, so the `.bin` + JSON sidecar pairs `EphysDataset.toBin` writes into output folders are never mistaken for recordings.

`BinaryReader.readDescriptor(file)` parses and validates it, erroring `BinaryReader:BadDescriptor` when a required field is absent, when the schema differs, or when `n_chan < 1` or `fs <= 0`.

| Field | Required | Meaning |
| --- | --- | --- |
| `schema` | yes | must be `"ephys-recording/1"` |
| `data_file` | yes | the binary, relative to the folder |
| `dtype` | yes | see the dtype table below |
| `n_chan` | yes | channels, at least 1 |
| `fs` | yes | sample rate, greater than 0 |
| `name` | no | overrides the reader's `Name` (not the dataset's) |
| `n_samples` | no | otherwise `floor(bytes / (bytesPerSample × n_chan))` |
| `byte_order` | no | `"big-endian"` selects `ieee-be`; anything else is little-endian |
| `gain_to_uV` | no | µV = `(raw − offset) × gain_to_uV`. Default 1 |
| `offset` | no | subtracted in raw units before the gain. Default 0 |
| `channel_names` | no | default `ch1`…`chN` |
| `native_names` | no | default: the channel names |
| `channel_numbers` | no | 0-based hardware numbers, one per channel, reported with the sorted units; default `0..n_chan-1`. A wrong count errors `BinaryReader:BadDescriptor`; duplicates fall back to positions with `EphysReader:ChannelNumbersNotUnique` |
| `dig_in_names` | no | digital-line names; empty by default |
| `dig_in_file` | no | one `uint16` per sample, bit *k* is line *k* |
| `events` | no | `{"InTrial": [[t_on, t_off], ...]}` in seconds |
| `acq_date` | no | parsed as `yyyy-MM-dd HH:mm:ss`; a value in another form warns `BinaryReader:BadAcqDate`. Without a usable one, the data file's timestamp |
| `source` | no | free-form provenance, not interpreted |

| `dtype` | Aliases | Bytes per sample |
| --- | --- | --- |
| `int16` | | 2 |
| `uint16` | | 2 |
| `int32` | | 4 |
| `uint32` | | 4 |
| `single` | `float32` | 4 |
| `double` | `float64` | 8 |

Anything else errors `BinaryReader:BadDtype`. `BinaryReader.precisionFor(dtype)` returns the `fread` precision and the byte width. `storageFormat` is the descriptor's `dtype` (as that precision), `offset` and `gain_to_uV`.

`Files` is `["recording.json", <data_file>]`, plus the `dig_in_file` when the descriptor names one, but `NumFiles` is `1`: one recording, one data unit. Consumers that count files (the tracker's `Bytes`, the GUI tables) see every name.

### Digital inputs

`dig_in_file` takes precedence over `events`. When it is named but missing, the reader warns `BinaryReader:NoDigInFile` and falls through to `events`.

- From `dig_in_file`: the `uint16` words are decoded one window at a time, line *k* from bit *k − 1*, named in order by `dig_in_names`. Without `dig_in_names` the line count is derived from the highest bit ever set (at least one line) and the lines are named `din0`, `din1`, …. Intervals come from `EphysReader.highRuns` / `joinRuns`, so trial pairing and event exports behave exactly as for Intan.
- From `events`: the intervals are taken as given, in seconds. A single `[t_on t_off]` pair that `jsondecode` collapsed to a vector is restored to a `1 x 2` row, and an empty value becomes `0 x 2`. When `dig_in_names` is empty the field names of `events` become the line names.

The format has one name per line, so `DigInNativeNames` equals `DigInNames` and the events are keyed by those names; rename them with `LineNames` like any other reader's lines. `readDigitalEvents` is overridden: it gives the same events without reading the samples.

### Reading

`streamPlan` emits `"window"` chunks with the same default size as `IntanReader`'s split path, each carrying the data file's path. `supportsRandomAccess` is always true; `readChunkUV` is `readWindowUV(chunk.sampleOffset, chunk.nSamples)`, which seeks and reads `[nChan, nSamp]`, then transposes and scales. A request past the end is clipped, and zero samples give a `0 x nChan` result.

`readData` reads the file one `streamPlan` window at a time into a matrix of the requested `Precision` holding only `KeepChannels` (out of range gives `BinaryReader:BadKeepChannels`), so the whole recording is never held in double, and fills the universal struct. `Files`, `IncludeADC`, `IncludeAux` and `Concatenate` are accepted and ignored — the format has amplifier and digital channels only, so `boardADC`, `aux`, `auxNames` and `auxNativeNames` are always empty and `auxFs` is `NaN`. `ProgressFcn` is called once, as `ProgressFcn(1, 1, data_file)`.

### Writing a descriptor

```matlab
BinaryReader.writeDescriptor(folder, struct( ...
    'data_file',  "SUBJ-ID-1255_260908_103949.bin", ...
    'dtype',      "int16", ...
    'n_chan',     64, ...
    'fs',         30000, ...
    'gain_to_uV', 0.195, ...
    'offset',     0));
```

`schema` is added by the writer, `gain_to_uV` defaults to 1 and `offset` to 0, the dtype is validated, and the data file must **already exist** (`BinaryReader:NoDataFile` otherwise). The descriptor is written with `writeJsonFile`, so it lands atomically.

## OpenEphysReader

Reads a session folder written by the [Open Ephys GUI](https://open-ephys.github.io/gui-docs/) (0.6 and later, plus the older Open Ephys format of GUI 0.4 / 0.5) in each of its record engines. The session files are only read, never modified; in `"separate"` mode the scan adds part folders inside the session folder. `Kind` is `"openephys"`. Constants: `DefaultNamePattern`, `PartFile = "openephys-part.json"`, `PartSchema = "openephys-part/1"`, `RecordingModes = ["concatenate" "separate" "single"]`. Read-only properties: `SessionFolder`, `Node` (the selected Record Node: `id`, `folder`, `format`), `Stream` (the selected continuous stream: `key`, `name`, `Fs`, `channels`, …), `Parts` (the selected recordings, in order), `PartSelection` (a part folder's `record_node` / `experiment` / `recording`) and `Mode`.

`makeSyntheticRecording` writes sessions in each record engine, laid out as the GUI writes them, to try the reader on (see [Synthetic test data](Synthetic-Test-Data)).

### Formats and folders

| `RecordingFormat` | GUI record engine | Inside `Record Node <id>/` |
| --- | --- | --- |
| `"openephys-binary"` | Binary (the GUI default) | `experiment<E>/recording<R>/structure.oebin`, `continuous/<stream>/continuous.dat` (int16, channels interleaved) + `sample_numbers.npy`, `events/<stream>/TTL/states.npy` + `sample_numbers.npy` + `full_words.npy`, `sync_messages.txt` |
| `"openephys-legacy"` | Open Ephys format | one `<proc>_<stream>_<channel>[_<E>].continuous` per channel (1024-byte text header, then 2070-byte records of 1024 big-endian int16), `<proc>_<stream>[_<E>].events` (GUI 0.4 / 0.5: `<proc>_<channel>.continuous` and `all_channels.events`), `messages[_<E>].events` |
| `"openephys-nwb"` | NWB 2 (plugin) | `experiment<E>.nwb`: the stream's `ElectricalSeries` under `/acquisition`, its `.TTL` series and `sync_messages` |

The **session folder** is the folder the GUI creates for a recording session, named from the prepend text, the start time and the append text (`SUBJ01_2026-09-17_10-30-00`, `SUBJ01_2026-09-17_10-30-00_active`), holding one `Record Node <id>` folder per Record Node. It is the dataset; Record Node, experiment and recording folders never are. A folder holding a node's files directly (GUI 0.4, or a Record Node folder copied on its own and renamed) is read as one node with id `""`; a folder still named `Record Node …` is not.

`claims(folder)` is true for a session folder (it has a `Record Node <id>` sub-folder with data in a supported format, or holds such data itself) and for a **part folder**: one holding an `openephys-part.json` with schema `"openephys-part/1"` and `record_node`, `experiment`, `recording`, whose parent is a session folder.

`findRecordingFolders(root, recursive, options)` finds sessions by their data files (`structure.oebin`, `*.continuous`, `experiment*.nwb`): the folder above a `Record Node` folder, or the folder holding the files. Non-recursive, only `root` itself can be a session. In `"separate"` mode each session with several recordings is replaced by its part folders, **which the scan creates** (`OpenEphysReader.partFolders`); a read-only session warns `OpenEphysReader:PartFolder` and loses that part.

`OpenEphysReader.DefaultNamePattern` is `"{SubjectID}_{Date:yyyy-MM-dd}_{Time:HH-mm-ss}*"`, the `Project.NamePattern` that matches GUI-named session folders (the project default is the Intan pattern; the [Project tab](Project-Tab) hints at this one when Open Ephys names do not match).

### Reader options

`options.OpenEphys` (the config's `Acquisition.OpenEphys`), read by `OpenEphysReader.modeOptions`, which fills defaults and errors `OpenEphysReader:BadMode` on an unknown mode.

| Option | Values | Effect |
| --- | --- | --- |
| `Recordings` | `"concatenate"` (default) | every recording of the session, in (experiment, recording) order, is one dataset, joined end to end; `OpenEphysReader:Concatenated` warns at each boundary with the wall-clock time that is not in the data |
| | `"separate"` | a session with several recordings becomes one dataset per recording, each a part folder inside the session folder named from the session leaf with its GUI timestamp replaced by the recording's own start (`SUBJ01_2026-09-17_10-47-12`); without a timestamp or start time, or for a same-second clash, `_exp<E>_rec<R>` is used / appended. A session with one recording stays one dataset |
| | `"single"` | a session must hold one recording: `refreshMetadata` on one with more throws `OpenEphysReader:MultipleRecordings` naming them (part folders are exempt) |
| `RecordNode` | `""` or an id (`"101"`) | `""` reads the only node, or the lowest id with `OpenEphysReader:SeveralNodes`; an id the session lacks errors `OpenEphysReader:NoNode`. A part folder's own `record_node` wins |
| `Stream` | `""` or a name | matched without case against the stream name (`Rhythm Data`) or its folder name / key; `""` reads the stream with the most headstage channels (`OpenEphysReader:SeveralStreams` when more than one has any, `OpenEphysReader:NoHeadstage` and no recording when none has). An unknown name errors `OpenEphysReader:NoStream` |

A recording with no samples is skipped (`OpenEphysReader:EmptyRecording`).

### Files and metadata

| Property | Open Ephys value |
| --- | --- |
| `Files` | the selected recordings' data and event files, relative to `Folder` (a part folder's start with `..`). Binary: `continuous.dat`, `sample_numbers.npy`, `structure.oebin`, and the TTL `states.npy` / `sample_numbers.npy`; Open Ephys format: every `.continuous` file of the stream, its `.events` file and `messages.events`; NWB: the `.nwb` file |
| `NumFiles` | the number of recordings (parts) |
| `ChannelNames`, `NativeNames` | the stream's headstage channel names (identical). NWB files carry no names: channels are `CH<n>` from their electrode index within the stream, `AUX<k>`, `ADC<k>` |
| `DigInNames`, `DigInNativeNames` | `TTL1..TTLn` (identical), up to the highest line with an edge or set in a TTL word in any selected recording; empty without TTL events |
| `AcqDate` | the first recording's start: the Software Time message (`sync_messages.txt`, `messages.events`, NWB `sync_messages`; ms since 1970 UTC, converted to local time), else the `.continuous` header's `date_created` or NWB `session_start_time` plus the recording's offset, else the modification time of `structure.oebin` |
| `PerFile` | one entry per recording: `name` (`"exp1/rec2"`), `numAmplifierSamples`, `recordTime`, `numAmplifierChannels`, `numBoardDigIn`, `datenum`, `dataPresent`, plus `experiment`, `recording` and `numGaps`; `bytesPerBlock`, `numDataBlocks`, `headerBytes` are `NaN` |

Only headers, JSON/XML, `.npy` headers, a few sample numbers (binary search) and HDF5 metadata are read by `discoverFiles` / `refreshMetadata`; the TTL events are read to count the lines.

**Samples.** A recording's rows are its stored samples. When the GUI dropped samples, `sample_numbers` (Binary), the record headers (Open Ephys format) or `sync` (NWB) jump; the reader finds each jump by binary search, warns `OpenEphysReader:Gaps` and does **not** zero-fill. The GUI zero-pads the last 1024-sample record of each recording in the Open Ephys format; those samples are part of the data. A Binary `continuous.dat` and `sample_numbers.npy` of different lengths are read to the shorter (`OpenEphysReader:SampleCount`).

### Channels and scaling

The stream's channel type decides the role (Binary `type` 0/1/2, NWB `channel_type`; otherwise the name, `AUX` / `ADC`):

| Channels | Role | Scale |
| --- | --- | --- |
| headstage (`CH1..`) | amplifier | µV = int16 × `bit_volts` (0.195 for Intan headstages) |
| AUX | accelerometer (`aux`, with `IncludeAux`) | volts = int16 × `bit_volts` |
| ADC | board ADC (`boardADC`, with `IncludeADC`) | volts = int16 × `bit_volts` |

NWB `bit_volts` are the file's float32 `channel_conversion` × 1e6, rounded to 7 significant digits. `ChannelNumbers` come from `OpenEphysReader.channelNumbersFor`: `CH13` → 12, else the name's trailing digits, else positions (`EphysReader:ChannelNumbersNotUnique`). `storageFormat` reports `int16` and each headstage channel's `bit_volts`.

**AUX.** The Acquisition Board updates its AUX inputs every 4 samples. `OpenEphysReader.decimateHeldAux` tests the first 10 s for each phase 0..3; when every AUX channel holds each value for 4 samples, `readData` returns the held values at `auxFs = Fs/4` (lossless), otherwise at `Fs`. `auxNativeNames` equals `auxNames`.

### TTL / digital events

`readDigitalEvents` is overridden: it reads only the event files, never the amplifier data, one recording at a time (`ProgressFcn(k, nRecordings, label)`).

| Format | TTL source | A line already high at the start is known when |
| --- | --- | --- |
| Binary | the stream's first `TTL` event folder (`OpenEphysReader:TTLChannels` warns when there are more) | always (`initial_state` in `structure.oebin`) |
| Open Ephys format | type-3 records of the stream's `.events` file (GUI 0.4 / 0.5: `all_channels.events`, filtered by processor) with this recording's number | the line's first edge in the recording is falling |
| NWB | the stream's `.TTL` series (`data` = ±line, `sync`, `full_word`) within this recording's sample numbers | the recording has any TTL edge (its TTL words) |

A rising edge at sample *s* opens an interval at *s*'s row; a falling edge closes it on the row before. A line still high after its last edge ends on the recording's last row. Edges land on the stored-row grid; an edge inside a dropped-sample gap moves to the next stored row (`OpenEphysReader:EventInGap`). Each recording's intervals are shifted by the rows of the recordings before it, so a line high across a recording boundary is split there (`OpenEphysReader:LineAcrossBoundary`). A line high at the start of an Open Ephys-format recording that never changes during it is therefore invisible.

Lines are named `TTL1..TTLn` natively; give them names with `Signals.LineNames` (`"TTL4=InTrial"`).

### Streaming and random access

`streamPlan` emits `"window"` chunks over the concatenated rows of all selected recordings, with the same default size as `IntanReader`'s split path; `opts.Files` is ignored. `supportsRandomAccess` is always true and `readChunkUV` is `readWindowUV`, which may span recording boundaries: Binary seeks into `continuous.dat`, the Open Ephys format into each channel's records, NWB reads an `h5read` hyperslab. A request past the end is clipped.

`readData` reads recording by recording and fills the universal struct:

- `Files` is ignored; `KeepChannels` out of range errors `OpenEphysReader:BadKeepChannels`; a folder with no recording errors `OpenEphysReader:NoFiles`.
- `Precision="single"` casts each recording as it is read.
- `Concatenate=false` returns one cell per recording, `t = []` and empty `events`.
- `files` is `Files`, `fileSampleCounts` the per-recording row counts; `ProgressFcn(k, nRecordings, label)` is called per recording.

NWB files are read with MATLAB's built-in HDF5 functions; a file the GUI still has open (or did not close cleanly) warns `OpenEphysReader:NwbUnreadable` and is skipped.

## TDTReader

Reads a block folder of a TDT tank as Synapse (or OpenEx) writes it, from the files themselves: no TDT SDK is needed. The parsing follows TDT's own readers (`TDTbin2mat` / `SEV2mat`, and `tdt.read_block` in Python), and the epocs come out as they return them. `Kind` and `RecordingFormat` are `"tdt"`. `DefaultNamePattern` is `"{SubjectID}-{Date:yyMMdd}-{Time:HHmmss}"`, the `Project.NamePattern` that matches Synapse's block names (`Subject-yymmdd-hhmmss`). Read-only properties: `TsqFile`, `TevFile`, `TbkFile` (`""` when absent), `StartTime` / `StopTime` (seconds since 1970, UTC; `StopTime` is `NaN` without a stop mark), `Streams` (every readable stream store: `name`, `fs`, `fmt`, `storage` `"tev"` or `"sev"`, `chans`, `nSamples`, `t0`, ...), `Stream` (the one read as the amplifier channels), `StreamStart`, `Gain` (µV per stored unit) and `Epocs`. The user-side summary is on [Custom recording formats](Custom-Recording-Formats#tdt-synapse-blocks).

`makeSyntheticRecording(..., Format="tdt")` writes a block as Synapse lays it out, to try the reader on (see [Synthetic test data](Synthetic-Test-Data)).

### Files and folders

| File | Holds |
| --- | --- |
| `<name>.tsq` | 40-byte event headers in time order: the block start and stop marks, one header per stream chunk, snippet, epoc event and scalar |
| `<name>.tev` | the samples of the stream chunks (and snippet waveforms) |
| `<name>.Tbk` | store notes: whether a store is enabled, a secondary epoc's primary (`HeadName`), the sampling rate |
| `*.sev` | one file per channel of a stream stored as discrete files (Synapse), with unique channel files (OpenEx) or by an RS4: a 40-byte header, then the samples; long recordings split by hour (`-1h`, `-2h`, ...) |

The **block folder** is the dataset; the tank folder is not. `claims(folder)` is true for a folder with exactly one `*.tsq` file, or with `*.sev` files and no `*.tsq`; `findRecordingFolders` lists the folders holding a `.tsq` or `.sev` file that it claims. Files whose names start with `._` are skipped. `Files` are the block's `.tsq`, `.tev`, `.Tbk` and `.sev` files; `NumFiles` is 1. The TSQ scan is cached while the file is unchanged.

### Reader options and the amplifier stream

`options.TDT` (the config's `Acquisition.TDT`), read by `TDTReader.tdtOptions`, which fills defaults and errors `TDTReader:BadGain` on a gain that is neither `NaN` nor positive.

| Option | Values | Effect |
| --- | --- | --- |
| `Stream` | `""` (default) or a store name (`"Wav1"`) | `""` reads the stream with the most channels, the highest rate among those; `TDTReader:SeveralStreams` warns when more than one stream has that many channels (e.g. a raw and an LFP stream of the same headstage). A name is matched without case; an unknown one errors `TDTReader:NoStream`, naming the streams |
| `GainToMicrovolts` | `NaN` (default) or a positive number | µV = stored value × gain. `NaN` is 1e6 for `single` / `double` streams, which TDT stores in volts; a stream stored as integers carries no scale to volts in the block, so it needs a gain (`TDTReader:NeedGain`) |

Channels are named `Ch<k>` from the store's channel number `k` (`NativeNames` equals `ChannelNames`), and `ChannelNumbers` are `k − 1`. `storageFormat` is the stream's stored class and `Gain`.

**Samples.** Rows are the stored samples. The first row is at `StreamStart` seconds from the block start: the first chunk's time (TEV), or the RS4 log's start sample (SEV; 0 otherwise). A TEV stream is read chunk by chunk through the chunk index in the TSQ, a SEV stream file by file, hours in order. When the chunk times of a TEV stream jump (samples the device did not store), `TDTReader:Gaps` warns and the samples are not zero-filled; epocs are placed by the time of the chunk they fall in. A SEV stream whose RS4 log reports gaps is refused (`TDTReader:SevGaps`). Channels holding different amounts of data are read to the shortest (`TDTReader:UnequalChannels`).

`AcqDate` is the block start from the TSQ start mark, converted to local time. `PerFile` has one entry, the block, with `store` and `storage` (`"tev"` / `"sev"`) added.

### Epocs

Every epoc store is one digital line, named by the store (native = custom, so `DigInNames` are the store names, `PC0_`, `Freq`, ...; name them with `Signals.LineNames`, `"PC0_=InTrial"`). The epocs are built as TDT's readers build them: times rounded to TDT's 195312.5 Hz tick; a store with a buddy offset store takes its offsets from it; an onset-only store runs to the next onset (`Inf` for the last); a secondary epoc (`HeadName` in the `.Tbk`) takes its primary's offsets; a store whose values are exactly 3 and 4 (iCon) has its value-3 events as onsets and its value-4 events as offsets. Each epoc then covers the stream rows from the first row at or after its onset to the last row before its offset (`t = row/Fs`, as every reader's events); an `Inf` offset runs to the last row, an epoc shorter than one sample keeps one row, and an epoc outside the stream is left out of the line. Stores that did not pair one to one warn `TDTReader:Epocs`. `readDigitalEvents` reads the TSQ only.

| Method | Returns |
| --- | --- |
| `E = r.readEpocs()` | every epoc store as TDT's readers return it (`name`, `buddy`, `onset` / `offset` in seconds from the block start, `value`, `icon`), with each epoc's `interval` on the recording clock: the numbers in `events`, `NaN` rows for the epocs the line leaves out |
| `T = r.epocTrials(store)` | one trial per epoc of `store` that lies on the stream: `store`, `index`, `onset`, `offset`, `value`, and `params`, one per other epoc store (not `Tick`, Synapse's 1 s clock) with the value it holds at each trial's onset (`NaN` when none). `TDTReader:NoEpocStore` when `store` is not an epoc store |
| `row = r.rowAtOrAfter(t)` | the first stream row (1-based) at or after block time `t` seconds; a time inside a gap goes to the next stored row |

A block without an Epsych2 session whose `Behavior.TrialLine` is one of its epoc stores gets its trials from `epocTrials` (`EphysDataset.behaviorSource` returns `"epocs"`); see [Behavior and trial pairing](Behavior-and-Trial-Pairing#tdt-epocs-as-trials).

**Not read:** snippet stores (Synapse's online spike sorting), scalar stores, `Notes.txt`, and the RS4 `"rawpacked"` format (`TDTReader:Unsupported`). TSQ stores the `.Tbk` marks disabled are skipped, as TDT's readers skip them.

### Streaming and random access

`streamPlan` emits `"window"` chunks over the stream, with the same default size as `IntanReader`'s split path; `opts.Files` is ignored. `supportsRandomAccess` is always true and `readChunkUV` is `readWindowUV`. `readData` reads the whole stream: `Files` is ignored, `IncludeADC` / `IncludeAux` give `[]` (a TDT block has no board ADC or accelerometer channels of the amplifier stream), `KeepChannels` out of range errors `TDTReader:BadKeepChannels`, `Precision="single"` casts after the read, `ProgressFcn(1, 1, Name)` is called once, and `Concatenate=false` returns `{amplifier}`, `t = []` and empty `events`.

## Storage format and the `.bin`

Sorting reads a `.bin` that `EphysDataset.toBin` streams from the reader (`EphysDataset.runKilosort`: `toBin`, then `run_ks4.py`), so a new reader needs no change on the Python side ([Python drivers](https://github.com/dstolz/ephys_analysis/blob/main/documentation/python-drivers.md#run_ks4py)). `storageFormat()` tells `toBin` how the recording stores its samples, so the `.bin` can keep the recording's own resolution:

| Reader | `class` | `offset` | `gainUV` |
| --- | --- | --- | --- |
| base `EphysReader` | `""` (unknown) | 0 | `NaN` |
| `IntanReader` | `uint16` (traditional), `int16` (split) | 32768, 0 | 0.195 |
| `BinaryReader` | the descriptor's `dtype` (`single` for `float32`, `double` for `float64`) | `offset` | `gain_to_uV` |
| `OpenEphysReader` | `int16` | 0 | each headstage channel's `bit_volts` |
| `TDTReader` | the stream's stored class | 0 | `Gain` |

`[scale, source] = ds.binScale(dtype)` is the `.bin`'s units per microvolt that `toBin`, `matrixToBin` and `runKilosort` use when no `Scale` is passed: `ds.Scale` when it is a number; else, for an `int16` `.bin`, `1/gainUV` when every channel has the same resolution and the stored samples map one to one onto `int16` (`int16`, `uint16` less 32768, or `int8`), so the `.bin` holds the recording's own integers; else `EphysDataset.DefaultScale` (1/0.195). `source` says which, and the `.bin` sidecar records it as `scale_source`. Filtering, a common reference or an artifact fill change the values, so only an unprocessed `.bin` is lossless.

## Error identifiers

| Identifier | Raised when |
| --- | --- |
| `EphysReader:NoSuchClass` | `register` was given a name that is not a class on the path |
| `EphysReader:NotSupported` | `readWindowUV` on a reader without random access |
| `EphysReader:ReaderFailed` | *warning*: a reader threw while claiming, constructing or scanning |
| `EphysReader:ChannelNumbersNotUnique` | *warning*: the channel names do not give distinct numbers; channels are numbered by position |
| `EphysDataset:NoReader` | a dataset method needs raw data but no reader claims the folder |
| `EphysDataset:LineNames`, `EphysDataset:relabelEvents:Duplicate` | a `LineNames` entry is not `native=name` (or names a line twice); two lines would end with the same name |
| `IntanReader:readData:NoFiles`, `IntanReader:readDigitalEvents:NoFiles` | the folder has no Intan files |
| `IntanReader:readData:NoData` | *warning*: an `*.rhd` file holds no amplifier data; it is skipped |
| `IntanReader:readData:BadKeepChannels`, `IntanReader:readSplitAll:BadKeepChannels`, `BinaryReader:BadKeepChannels`, `OpenEphysReader:BadKeepChannels`, `TDTReader:BadKeepChannels` | `KeepChannels` names a channel the recording does not have |
| `IntanReader:refreshMetadata:RateMismatch` | the sample rate changed between `*.rhd` files |
| `IntanReader:refreshMetadata:ChannelsDropped` | *warning*: the `*.rhd` files do not all hold the same amplifier channels; those not in every file are left out (`DroppedChannels`) |
| `IntanReader:fileColumns:ChannelMissing` | a file read lacks a channel of the recording (a file added since the scan: refresh the metadata) |
| `IntanReader:refreshMetadata:NoFiles`, `IntanReader:refreshMetadata:PartialBlock` | *warnings*: nothing to parse; a truncated trailing block |
| `IntanReader:NoStartTime` | *warning*: the recording start cannot be told from its names or its files |
| `IntanReader:splitLayout:NoHeader` / `:NoAmplifier` / `:NoChannels` / `:NotSplit` | `info.rhd`, the `.dat` file(s) or the channel count are missing, or the layout is not split |
| `IntanReader:splitDigitalEvents:NoDigitalFile` | *warning*: a split recording's digital-input file is missing; those lines are left out |
| `IntanReader:readSplitWindow:OpenFailed` / `:SeekFailed` / `:NotSplit`, `IntanReader:rhdRows:OpenFailed` / `:SeekFailed` / `:ShortRead` / `:OutOfRange`, `IntanReader:readDigitalEvents:OpenFailed` / `:SeekFailed` / `:ShortRead` | a window or block read failed |
| `IntanReader:sliceDataBlocks:BlockSize` / `:BadSignal` | the data blocks do not match the header, or an unknown signal was asked for |
| `IntanReader:readChunkUV:BadKind` | a chunk with an unknown `kind` |
| `IntanReader:parseIntanHeader:OpenFailed` / `:BadMagic` / `:BadChannelType` | header parsing failed |
| `BinaryReader:BadDescriptor` | `recording.json` lacks a required field, has the wrong schema, has `n_chan < 1` / `fs <= 0`, or a `channel_numbers` list of the wrong length |
| `BinaryReader:BadDtype` | unsupported `dtype` |
| `BinaryReader:NoDataFile` | the data file is missing (also from `writeDescriptor`) |
| `BinaryReader:NoFiles` | `readData` or `readDigitalEvents` on a folder with no valid descriptor |
| `BinaryReader:OpenFailed` / `:SeekFailed` | a window read failed |
| `BinaryReader:NoDescriptor`, `BinaryReader:NoDigInFile`, `BinaryReader:BadAcqDate` | *warnings*: no descriptor to refresh from; `dig_in_file` named but absent; `acq_date` not `yyyy-MM-dd HH:mm:ss` |
| `OpenEphysReader:BadMode` | `OpenEphys.Recordings` is not a recording mode |
| `OpenEphysReader:MultipleRecordings` | `"single"` mode on a session with several recordings |
| `OpenEphysReader:NoNode` / `:NoStream` | the chosen (or a part folder's) Record Node, or the named stream, does not exist |
| `OpenEphysReader:NoRecording` | a part folder names an experiment / recording the session lacks; *warning* from `refreshMetadata` when no recording is found |
| `OpenEphysReader:NoFiles` | `readData` on a folder with no recording |
| `OpenEphysReader:MissingFile`, `OpenEphysReader:NoRecords` | a `continuous.dat` or `.continuous` file is missing; a `.continuous` file has no records of the recording |
| `OpenEphysReader:BadOebin`, `OpenEphysReader:Npy`, `OpenEphysReader:Format` | a `structure.oebin` stream's channel count disagrees with its list; an unsupported `.npy` dtype; an unknown node format |
| `OpenEphysReader:Open` / `:Seek` | a file could not be opened or a window read failed |
| `OpenEphysReader:Concatenated`, `OpenEphysReader:Gaps`, `OpenEphysReader:LineAcrossBoundary`, `OpenEphysReader:EventInGap` | *warnings*: recordings joined end to end; dropped samples not zero-filled; a TTL interval split at a recording boundary; a TTL edge inside a gap moved to the next stored row |
| `OpenEphysReader:SeveralNodes`, `OpenEphysReader:SeveralStreams`, `OpenEphysReader:NoHeadstage`, `OpenEphysReader:TTLChannels` | *warnings*: automatic node / stream choice; no stream has headstage channels; only the first TTL event channel is read |
| `OpenEphysReader:EmptyRecording`, `OpenEphysReader:SampleCount`, `OpenEphysReader:PartialSample`, `OpenEphysReader:ChannelFilesDiffer`, `OpenEphysReader:MixedRates` | *warnings*: a recording with no samples is skipped; `continuous.dat` and `sample_numbers.npy` disagree; a trailing partial sample; channel files of different lengths (the shared records are read); a stream mixing sample rates |
| `OpenEphysReader:NwbUnreadable`, `OpenEphysReader:NwbRecordings`, `OpenEphysReader:NoChannelType`, `OpenEphysReader:NoElectrodes`, `OpenEphysReader:UnreadableTTL` | *warnings*: an NWB file cannot be opened; an NWB experiment's recording starts cannot be found, so it is read as one recording; an NWB stream's `channel_type` cannot be read (every channel is taken as headstage) or its `electrodes` (channels numbered by position); an NWB TTL series cannot be read (no events from it) |
| `OpenEphysReader:NoStartTime` | *warning*: a recording's start is unknown |
| `OpenEphysReader:PartFolder`, `OpenEphysReader:ReaderFailed` | *warnings*: a part folder cannot be created (read-only session); a session failed while listing part folders |
| `TDTReader:BadGain`, `TDTReader:NeedGain` | `TDT.GainToMicrovolts` is neither `NaN` nor positive; an integer stream without a gain |
| `TDTReader:NoStream` | the block has no stream store, or not the named one |
| `TDTReader:NoFiles`, `TDTReader:NoEpocStore` | `readData` on a folder with no block; `epocTrials` on a store that is not an epoc store |
| `TDTReader:BadTsq`, `TDTReader:TsqChanged`, `TDTReader:TevTruncated`, `TDTReader:BadSev`, `TDTReader:SevTruncated`, `TDTReader:ChunkSize`, `TDTReader:BadFormat`, `TDTReader:BadWindow`, `TDTReader:Open` | a block file is malformed, short or changed since the scan; a stream's chunks differ in size; an unknown data format; a read past the stream; a file cannot be opened |
| `TDTReader:SevGaps`, `TDTReader:Unsupported` | the RS4 log reports gaps; the RS4 `"rawpacked"` format |
| `TDTReader:NoBlock`, `TDTReader:SeveralStreams`, `TDTReader:Gaps`, `TDTReader:UnequalChannels`, `TDTReader:Epocs` | *warnings*: no block found; automatic stream choice; chunk-time gaps (not zero-filled); channels of different lengths; epoc stores that did not pair one to one |
| `TDTReader:NoSevFiles`, `TDTReader:SevRate`, `TDTReader:SevPartial`, `TDTReader:NoStopMark`, `TDTReader:TrailingBytes`, `TDTReader:BadHeaders` | *warnings*: a SEV stream without its files; a SEV rate that differs from the `.Tbk` (the `.Tbk` rate is used); a trailing partial sample; no stop mark; a partial TSQ header; TSQ headers with code 0 |

## Reference

### EphysReader

**Kind:** abstract handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [pipeline/@EphysReader/EphysReader.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysReader/EphysReader.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Folder` | `(1,1) string` = `""` | SetAccess=protected | recording folder |
| `Name` | `(1,1) string` = `""` | SetAccess=protected | folder leaf (display name) |
| `RecordingFormat` | `(1,1) string` = `"unknown"` | SetAccess=protected |  |
| `Files` | `(1,:) string` = `string.empty(1,0)` | SetAccess=protected |  |
| `NumFiles` | `(1,1) double` = `0` | SetAccess=protected |  |
| `Options` | `struct` = `struct()` | SetAccess=protected | reader options (config Acquisition section) |
| `Fs` | `(1,1) double` = `NaN` | SetAccess=protected | Header metadata (filled by refreshMetadata) |
| `NumChannels` | `(1,1) double` = `NaN` | SetAccess=protected |  |
| `ChannelNames` | `(1,:) string` = `string.empty(1,0)` | SetAccess=protected |  |
| `NativeNames` | `(1,:) string` = `string.empty(1,0)` | SetAccess=protected |  |
| `ChannelNumbers` | `(1,:) double` = `double.empty(1,0)` | SetAccess=protected | 0-based hardware numbers (not probe chanMap values: those are .bin rows) |
| `DigInNames` | `(1,:) string` = `string.empty(1,0)` | SetAccess=protected |  |
| `DigInNativeNames` | `(1,:) string` = `string.empty(1,0)` | SetAccess=protected |  |
| `Duration` | `(1,1) double` = `NaN` | SetAccess=protected |  |
| `AcqDate` | `datetime` = `NaT` | SetAccess=protected |  |
| `PerFile` | `struct` = `struct([])` | SetAccess=protected | per-file summary; name + numAmplifierSamples at least |
| `Gaps` | `struct` = `struct('file', {}, 'row', {}, 'samples', {})` | SetAccess=protected | Discontinuities of the acquisition clock that the rows hide (filled by refreshMetadata): the readers number the stored samples 1..N, so a pause or dropped samples leave no trace in the row grid. |
| `DroppedChannels` | `struct` = `struct('native', {}, 'name', {}, 'file', {}, 'row', {})` | SetAccess=protected | Amplifier channels the recording leaves out because its files do not all hold them (filled by refreshMetadata; empty for a reader whose files cannot differ): a channel switched off, or on, in the acquisition software while it recorded. |
| `EventsVersion` | = `"2"` | Constant | Version of the digital-event decoding (the rows, polarity and inclusive-row convention every reader's events follow). |
| `Kind` |  | Abstract, Constant | short reader id, e.g. "intan", "binary", "openephys", "tdt" |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = EphysReader()`](#ephysreaderephysreader) | Contract between an acquisition system and the pipeline. *(no explicit constructor)* |

#### Public methods

| Method | Description |
| --- | --- |
| [`discoverFiles(obj)`](#ephysreaderdiscoverfiles) | *(abstract)* |
| [`s = eventFingerprint(obj)`](#ephysreadereventfingerprint) | What the digital events depend on beyond Files, as text. |
| [`m = metadataStruct(obj)`](#ephysreadermetadatastruct) | The header metadata as one struct. |
| [`X = readChunkUV(obj, chunk)`](#ephysreaderreadchunkuv) | *(abstract)* |
| [`data = readData(obj, opts)`](#ephysreaderreaddata) | *(abstract)* |
| [`E = readDigitalEvents(obj, opts)`](#ephysreaderreaddigitalevents) | Digital-input events without keeping amplifier data. |
| [`X = readWindowUV(obj, sampleOffset, nSamp)`](#ephysreaderreadwindowuv) | Bounded random-access read (override when supported). |
| [`refreshMetadata(obj)`](#ephysreaderrefreshmetadata) | *(abstract)* |
| [`S = storageFormat(obj)`](#ephysreaderstorageformat) | How the amplifier samples are stored in the recording's files. |
| [`plan = streamPlan(obj, opts)`](#ephysreaderstreamplan) | *(abstract)* |
| [`tf = supportsRandomAccess(obj)`](#ephysreadersupportsrandomaccess) | True when readWindowUV is implemented. |

#### Static methods

| Method | Description |
| --- | --- |
| [`nums = checkChannelNumbers(nums, where)`](#ephysreadercheckchannelnumbers) | NUMS when they are unique whole numbers &gt;= 0, else 0..n-1. |
| [`tf = claims(folder)`](#ephysreaderclaims) | *(abstract)* |
| [`key = eventKey(name)`](#ephysreadereventkey) | Field name of a digital line in an events struct. |
| [`folders = findAllRecordingFolders(root, recursive, opts)`](#ephysreaderfindallrecordingfolders) | Union of every reader's recording folders. |
| [`folders = findRecordingFolders(root, recursive, options, files)`](#ephysreaderfindrecordingfolders) | *(abstract)* |
| [`r = forFolder(folder, opts)`](#ephysreaderforfolder) | The first registered reader that claims FOLDER, or []. |
| [`R = highRuns(x, offset)`](#ephysreaderhighruns) | [k x 2] [first last] rows of the contiguous high runs of x. |
| [`iv = highSegments(x, Fs)`](#ephysreaderhighsegments) | [k x 2] [t_on t_off] (s) for contiguous high runs of x. |
| [`R = joinRuns(parts)`](#ephysreaderjoinruns) | The runs of a whole line from the runs of its blocks. |
| [`[off, len] = planWindows(total, maxChunk, minLast)`](#ephysreaderplanwindows) | 0-based offsets and lengths of a streamPlan's sample windows. |
| [`classes = readerClasses()`](#ephysreaderreaderclasses) | Reader class names, built-ins first, then registered. |
| [`s = readerOptions(options, key)`](#ephysreaderreaderoptions) | A reader's sub-struct of the reader options ([] fields -&gt; struct()). |
| [`register(className)`](#ephysreaderregister) | Add a reader class (a subclass of EphysReader) to the registry. |
| [`nums = trailingNumbers(names)`](#ephysreadertrailingnumbers) | The trailing digits of each name as a number (NaN if none). |
| [`x = wordBit(w, bit)`](#ephysreaderwordbit) | True where bit BIT (0-based) of the uint16 words W is set. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `out = registered(add)` | private, Static |  |

#### Method details

##### EphysReader.EphysReader

```matlab
obj = EphysReader()
```

Contract between an acquisition system and the pipeline.

Source: [pipeline/@EphysReader/EphysReader.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysReader/EphysReader.m)

<details><summary>Help text</summary>

```text
  Everything above the raw-data layer (artifacts, spike detection,
  derived signals, sorting, manifests, exports, the GUI) talks to an
  EphysDataset, and the dataset talks to a reader. A reader knows one
  on-disk format and answers five questions:

    discoverFiles()      which files in Folder make up the recording
    refreshMetadata()    header-only metadata (Fs, channels, duration)
    streamPlan(...)      how to read the recording one bounded chunk at a
                         time (kind, name, file, sampleOffset, nSamples)
    readChunkUV(chunk)   one chunk as [nSamples x nChan] double MICROVOLTS
    readData(...)        the whole recording as the universal data struct

  Optional: readWindowUV(sampleOffset, nSamp) with supportsRandomAccess()
  true (bounded random access, used to carry context across chunks),
  readDigitalEvents() when the digital lines can be decoded without the
  amplifier data.

  Channel numbers
  ---------------
  ChannelNumbers holds the 0-based hardware number of each amplifier
  channel, reported with sorted units (units.channelNumber). A probe's
  chanMap does not refer to them: its values are .bin rows (recording
  order, 0-based), for sorting and every probe display alike. They are
  unique; a reader that cannot make them unique numbers the channels by
  position (0..n-1) and warns EphysReader:ChannelNumbersNotUnique. Intan: the trailing
  digits of the native name ("A-012" -> 12); Open Ephys: "CH13" -> 12;
  TDT: the stream's channel k -> k-1; recording.json: its
  channel_numbers, else 0..n-1.

  Universal data struct (what readData returns, for every reader)
  ---------------------------------------------------------------
    amplifier        [nSamples x nChan] double or single, microvolts
    Fs               amplifier sample rate (Hz)
    t                [nSamples x 1] seconds, t = (row-1)/Fs
    channelNames     1 x nChan custom names
    nativeNames      1 x nChan native/hardware names
    channelOrder     1 x nChan indices into the recording's channels
    events           struct, one field per digital-input line, keyed by
                     the line's NATIVE name (matlab.lang.makeValidName) ->
                     [k x 2] [t_on t_off] seconds, t = row/Fs (1-based
                     row). EphysDataset renames the lines (LabelField,
                     LineNames); see EphysDataset.readData. The rows
                     are inclusive: t_on is the first HIGH row (the
                     onset) and t_off the LAST HIGH row (not the first
                     low one), so a pulse high for n rows has
                     t_off - t_on = (n-1)/Fs and lasts n/Fs, and a
                     one-sample pulse has t_off == t_on. A row r
                     happened at the continuous time (r-1)/Fs, where
                     sample k of a signal lies (see
                     ChronuxDataset.eventOnsets).
    digInNames / digInNativeNames   aligned custom / native line names
                     (the custom name equals the native one when the
                     format has none)
    boardADC / aux / auxFs    [] when not requested or not present; aux
                     is [nAuxSamples x nAux] volts at auxFs (accelerometer)
    auxNames / auxNativeNames   aux channel names (empty without aux)
    files            files read (chronological)
    fileSampleCounts per-file amplifier sample counts
    units            "microvolts"
    source           struct('Folder', ..., 'Name', ...)

  Reader options
  --------------
  Readers are built as READER(folder, options), where OPTIONS is the
  pipeline config's Acquisition section (e.g. options.OpenEphys holds the
  Open Ephys recording mode, record node and stream; options.TDT the TDT
  stream and gain). A reader reads its own sub-struct and ignores the rest.

  Registry
  --------
  Readers are found by EphysReader.forFolder(folder), which asks each
  class in EphysReader.readerClasses() whether it claims the folder.
  Built-in: IntanReader (Intan RHD2000 *.rhd, info.rhd + .dat layouts),
  BinaryReader (the universal recording.json + flat binary format, see
  BinaryReader), OpenEphysReader (Open Ephys GUI sessions: Binary,
  Open Ephys and NWB formats) and TDTReader (TDT Synapse / OpenEx
  blocks: TSQ / TEV / SEV). Add your own with
  EphysReader.register("MyReader").

  See also EphysDataset, IntanReader, BinaryReader, OpenEphysReader, TDTReader.
```

</details>

##### EphysReader.checkChannelNumbers

```matlab
nums = checkChannelNumbers(nums, where)
```

NUMS when they are unique whole numbers &gt;= 0, else 0..n-1.

<details><summary>Help text</summary>

```text
  The fallback warns EphysReader:ChannelNumbersNotUnique naming
  WHERE (the recording), because the hardware numbers reported
  with sorted units are then channel positions.
```

</details>

##### EphysReader.claims

```matlab
tf = claims(folder)
```

*Abstract:* declared here; every subclass implements it.

##### EphysReader.discoverFiles

```matlab
discoverFiles(obj)
```

*Abstract:* declared here; every subclass implements it.

##### EphysReader.eventFingerprint

```matlab
s = eventFingerprint(obj)
```

What the digital events depend on beyond Files, as text.

<details><summary>Help text</summary>

```text
  EphysDataset.digitalEvents adds it to the fingerprint of its
  cache, so events decoded under another convention or from a
  replaced data file are read again. The default is the
  decoding version and the reader class; a reader whose events
  come from files outside Files (a separate digital-input
  file) or from reader options extends it.
```

</details>

##### EphysReader.eventKey

```matlab
key = eventKey(name)
```

Field name of a digital line in an events struct.

##### EphysReader.findAllRecordingFolders

```matlab
folders = findAllRecordingFolders(root, recursive, opts)
```

Union of every reader's recording folders.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `root` | `(1,1) string` | *(required)* |  |
| `recursive` | `(1,1) logical` | `true` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Options` | `struct` | `struct()` |  |

<details><summary>Help text</summary>

```text
  Options is the reader options struct (see forFolder); readers
  whose folder layout depends on it (Open Ephys recording modes)
  use it. The tree is walked once (listTree, hidden folders
  skipped) and every reader picks its files from that listing.
```

</details>

##### EphysReader.findRecordingFolders

```matlab
folders = findRecordingFolders(root, recursive, options, files)
```

*Abstract:* declared here; every subclass implements it.

##### EphysReader.forFolder

```matlab
r = forFolder(folder, opts)
```

The first registered reader that claims FOLDER, or [].

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `folder` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Options` | `struct` | `struct()` |  |

<details><summary>Help text</summary>

```text
  r = EphysReader.forFolder(folder, Options=acquisition) builds
  the reader with the reader options (the config's Acquisition
  section) and discovers its files.
```

</details>

##### EphysReader.highRuns

```matlab
R = highRuns(x, offset)
```

[k x 2] [first last] rows of the contiguous high runs of x.

<details><summary>Help text</summary>

```text
  R = EphysReader.highRuns(x) lists the runs of x > 0 as 1-based
  row pairs. The pair is inclusive: [first last] are the first and
  the LAST HIGH rows (a one-sample pulse is [r r], with zero
  length as t_off - t_on; its duration is last - first + 1 rows).
  highRuns(x, OFFSET) adds OFFSET to both, so a long
  line can be decoded one block at a time: take each block's
  runs with its offset (the rows before it) and join them with
  joinRuns. Only logical temporaries are made (1 byte a sample).
```

</details>

##### EphysReader.highSegments

```matlab
iv = highSegments(x, Fs)
```

[k x 2] [t_on t_off] (s) for contiguous high runs of x.

<details><summary>Help text</summary>

```text
  Times use the 1-based row index divided by Fs (t = row/Fs), the
  convention every reader's digital-input events follow. Both
  ends are HIGH rows (inclusive rows, see highRuns): a run of n
  rows lasts n/Fs, though t_off - t_on is (n-1)/Fs.
```

</details>

##### EphysReader.joinRuns

```matlab
R = joinRuns(parts)
```

The runs of a whole line from the runs of its blocks.

<details><summary>Help text</summary>

```text
  R = EphysReader.joinRuns(PARTS) stacks the cell PARTS of [k x 2]
  row runs (highRuns of consecutive blocks, in order, each with
  its offset) and joins a run that ends on a block's last row
  with the run that starts on the next block's first row.
```

</details>

##### EphysReader.metadataStruct

```matlab
m = metadataStruct(obj)
```

The header metadata as one struct.

##### EphysReader.planWindows

```matlab
[off, len] = planWindows(total, maxChunk, minLast)
```

0-based offsets and lengths of a streamPlan's sample windows.

<details><summary>Help text</summary>

```text
  [OFF, LEN] = EphysReader.planWindows(TOTAL, MAXCHUNK, MINLAST)
  cuts TOTAL samples into windows of MAXCHUNK samples, the last
  one holding what is left. A leftover (a last window shorter
  than MAXCHUNK) shorter than MINLAST - the plans pass one
  second of samples - joins the window before it, so no chunk
  is too short for the streaming passes' filters (filtfilt needs
  more samples than three times the filter order). TOTAL = 0
  gives one empty window.
```

</details>

##### EphysReader.readChunkUV

```matlab
X = readChunkUV(obj, chunk)
```

*Abstract:* declared here; every subclass implements it.

##### EphysReader.readData

```matlab
data = readData(obj, opts)
```

*Abstract:* declared here; every subclass implements it.

##### EphysReader.readDigitalEvents

```matlab
E = readDigitalEvents(obj, opts)
```

Digital-input events without keeping amplifier data.

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  E = r.readDigitalEvents() returns struct events (native-keyed,
  as in readData), Fs, nSamples, digInNames and digInNativeNames.
  The default reads the recording through readData keeping one
  amplifier channel (ProgressFcn forwarded); readers that can
  decode the digital lines alone should override it.
  EphysDataset.digitalEvents caches the result.
```

</details>

##### EphysReader.readerClasses

```matlab
classes = readerClasses()
```

Reader class names, built-ins first, then registered.

##### EphysReader.readerOptions

```matlab
s = readerOptions(options, key)
```

A reader's sub-struct of the reader options ([] fields -&gt; struct()).

##### EphysReader.readWindowUV

```matlab
X = readWindowUV(obj, sampleOffset, nSamp)
```

Bounded random-access read (override when supported).

##### EphysReader.refreshMetadata

```matlab
refreshMetadata(obj)
```

*Abstract:* declared here; every subclass implements it.

##### EphysReader.register

```matlab
register(className)
```

Add a reader class (a subclass of EphysReader) to the registry.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `className` | `(1,1) string` | *(required)* |  |

##### EphysReader.storageFormat

```matlab
S = storageFormat(obj)
```

How the amplifier samples are stored in the recording's files.

<details><summary>Help text</summary>

```text
  S = r.storageFormat() returns a struct with
    gainUV  [1 x NumChannels] microvolts per stored unit (NaN = unknown)
    class   the stored class ("int16", "uint16", "int32", "single", ...;
            "" = unknown)
    offset  stored units subtracted before the gain (0 for none)
  so that microvolts = (stored - offset) .* gainUV. EphysDataset.binScale
  uses it to write the Kilosort4 .bin at the recording's own
  resolution. This default knows nothing; readers override it.
```

</details>

##### EphysReader.streamPlan

```matlab
plan = streamPlan(obj, opts)
```

*Abstract:* declared here; every subclass implements it.

##### EphysReader.supportsRandomAccess

```matlab
tf = supportsRandomAccess(obj)
```

True when readWindowUV is implemented.

##### EphysReader.trailingNumbers

```matlab
nums = trailingNumbers(names)
```

The trailing digits of each name as a number (NaN if none).

##### EphysReader.wordBit

```matlab
x = wordBit(w, bit)
```

True where bit BIT (0-based) of the uint16 words W is set.

<details><summary>Help text</summary>

```text
  A 16-bit digital word has no bit outside 0..15; such a line
  is never high.
```

</details>

### IntanReader

**Kind:** handle class (inherits `EphysReader`) &nbsp;·&nbsp; **Source:** [pipeline/@IntanReader/IntanReader.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@IntanReader/IntanReader.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Kind` | = `"intan"` | Constant |  |
| `NotchBandwidth` | = `10` | Constant | Hz: the 3-dB width of Intan's software notch (notchFilter) |
| `HeaderFacts` | = `"rhd-header/1"` | Constant | What the reader keeps of each traditional file in the RecordingFileIndex (rhdHeader, rhdClock). |
| `ClockFacts` | = `"rhd-clock/1"` | Constant |  |
| `pSplitLayout` | = `[]` | Access=private, Transient | Cached split-format layout (info.rhd header + .dat file map + sample count) so the per-window readers do not re-parse on every chunk. |
| `pHeaders` | = `[]` | Access=private, Transient | Cached parseIntanHeader structs of the traditional files read so far (block layout for the window reads). |
| `pListing` | = `[]` | Access=private, Transient | The traditional files as dir lists them (name, bytes, datenum): what rhdHeader looks a file up in the RecordingFileIndex with. |
| `pNotch` | = `[]` | Access=private, Transient | Each file's software notch, first row and the first row of its run (fileNotch), kept so a window read does not look every header up again. |
| `pColumns` | = `[]` | Access=private, Transient | Each traditional file's amplifier rows that hold the recording's channels (fileColumns): struct array of name and columns, [] for a file that holds exactly them in order. |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = IntanReader(folder, options)`](#intanreaderintanreader) | EphysReader for Intan RHD2000 recordings. |

#### Public methods

| Method | Description |
| --- | --- |
| [`discoverFiles(obj)`](#intanreaderdiscoverfiles) | Inventory the recording folder for the detected layout. |
| [`s = eventFingerprint(obj)`](#intanreadereventfingerprint) | The decoding version, plus the digital files of a split recording. |
| [`X = readChunkUV(obj, chunk)`](#intanreaderreadchunkuv) | Read one streaming chunk's amplifier data, in microvolts. |
| [`data = readData(obj, opts)`](#intanreaderreaddata) | Read amplifier (and optional ADC/aux) data into one struct. |
| [`E = readDigitalEvents(obj, opts)`](#intanreaderreaddigitalevents) | Digital-input events without reading the amplifier data. |
| [`data = readSplitAll(obj, opts)`](#intanreaderreadsplitall) | readData implementation for the split Intan recording formats. |
| [`X = readSplitWindow(obj, sampleOffset, nSamp)`](#intanreaderreadsplitwindow) | Read an amplifier sample window from a split-format recording. |
| [`X = readWindowUV(obj, sampleOffset, nSamp)`](#intanreaderreadwindowuv) | Samples [sampleOffset+1 .. sampleOffset+nSamp] in microvolts. |
| [`refreshMetadata(obj)`](#intanreaderrefreshmetadata) | Fill header metadata for the recording (no data read). |
| [`L = splitLayout(obj)`](#intanreadersplitlayout) | Resolve the on-disk layout of a split-format Intan recording. |
| [`S = storageFormat(obj)`](#intanreaderstorageformat) | 0.195 uV per unit: uint16 less 32768 (traditional \*.rhd), int16 (.dat). |
| [`plan = streamPlan(obj, opts)`](#intanreaderstreamplan) | Format-agnostic list of streaming chunks for this recording. |
| [`tf = supportsRandomAccess(obj)`](#intanreadersupportsrandomaccess) | Every Intan layout allows bounded window reads. |

#### Static methods

| Method | Description |
| --- | --- |
| [`[first, words] = blockLayout(hdr)`](#intanreaderblocklayout) | Where each signal sits in a data block of a traditional \*.rhd file. |
| [`cols = channelColumns(have, want)`](#intanreaderchannelcolumns) | Where the channels WANT lie among HAVE, by native name. |
| [`nums = channelNumbersFor(nativeNames, where)`](#intanreaderchannelnumbersfor) | Hardware numbers from native names ("A-012" -&gt; 12). |
| [`tf = claims(folder)`](#intanreaderclaims) | True when FOLDER holds an Intan recording in any layout. |
| [`fmt = detectFormat(folder)`](#intanreaderdetectformat) | Classify a folder's Intan acquisition file layout. |
| [`folders = findRecordingFolders(root, recursive, options, files)`](#intanreaderfindrecordingfolders) | Folders directly containing &gt;=1 \*.rhd file. |
| [`t = nameTime(name)`](#intanreadernametime) | The start time RHX puts at the end of a name (NaT if none). |
| [`[Y, zf] = notchFilter(X, Fs, fNotch, zi)`](#intanreadernotchfilter) | The software notch filter of Intan's RHD2000 files before version 3.0. |
| [`n = notchLeadIn(Fs)`](#intanreadernotchleadin) | Samples after which notchFilter has forgotten how it started. |
| [`hdr = parseIntanHeader(ffn)`](#intanreaderparseintanheader) | Read an Intan \*.rhd header only; stop before data blocks. |
| [`S = scanTimestamps(ffn, offset, stride, n, step, unsigned)`](#intanreaderscantimestamps) | The acquisition clock of an Intan file: its first stamp, its end and every jump. |
| [`S = sliceDataBlocks(raw, hdr, signals)`](#intanreaderslicedatablocks) | Split whole data blocks of a traditional \*.rhd file into signals. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `cols = fileColumns(obj, name)` | private | The amplifier rows of the traditional file NAME that hold the recording's channels. |
| `[hz, first, runFirst] = fileNotch(obj)` | private | Each file's software notch, first row and the first row of its run. |
| `[hz, zi] = notchEntry(obj, name, keep, prevName, prevState)` | private | The software notch of file NAME and its state where the file starts. |
| `X = rawRows(obj, a, b)` | private | Rows A..B of a traditional recording as stored, in microvolts. |
| `X = recordingRows(obj, a, b)` | private | Rows A..B of a traditional recording, in microvolts. |
| `ts = rhdClock(obj, hdr)` | private | scanTimestamps of the traditional file of header HDR. |
| `hdr = rhdHeader(obj, name)` | private | parseIntanHeader of the traditional file NAME (cached). |
| `X = rhdRows(obj, name, lo, hi)` | private | Rows LO..HI of one traditional \*.rhd file's amplifier data, in microvolts. |
| `[events, names, native] = splitDigitalEvents(obj, nSamp)` | private | Digital-input events of a split-format recording. |
| `t = startTime(obj)` | private | When the recording started (NaT when it cannot be told). |

#### Method details

##### IntanReader.IntanReader

```matlab
obj = IntanReader(folder, options)
```

EphysReader for Intan RHD2000 recordings.

Source: [pipeline/@IntanReader/IntanReader.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@IntanReader/IntanReader.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `folder` | `(1,1) string` | `""` |  |
| `options` | `struct` | `struct()` | reader options (unused by Intan) |

<details><summary>Help text</summary>

```text
  Supports the three Intan layouts:
    "traditional"          one or more *.rhd files with embedded data
                           (microvolts = 0.195 * (uint16 - 32768))
    "one-file-per-signal"  info.rhd + amplifier.dat (+ time/digitalin/...)
    "one-file-per-channel" info.rhd + amp-<native>.dat per channel
                           (microvolts = 0.195 * int16, no offset)
  The header parser (parseIntanHeader), the split-format layout resolver
  (splitLayout) and the readers live in this class folder; nothing
  above EphysDataset touches them. Every layout allows bounded window
  reads (readWindowUV): traditional files are read block by block
  (sliceDataBlocks), the split layouts straight from the .dat files.

  Traditional files saved before version 3.0 with the software notch
  on hold unfiltered data; the readers apply Intan's notch
  (notchFilter) as one stream over the recording's files, not file by
  file (recordingRows).

  The recording start (AcqDate) is the time RHX puts in its names
  (<prefix>_yyMMdd_HHmmss.rhd; a split recording's folder
  <prefix>_yyMMdd_HHmmss), else a modification time less the data it
  ends: RHX stamps a file when it closes it.

  The rows are the stored samples, numbered on from file to file, so a
  pause or dropped samples are invisible in them. refreshMetadata
  checks the acquisition clock instead (the 32-bit sample timestamp of
  every data block; time.dat of a split recording): a file that does
  not start where the one before it ended, or a jump between blocks,
  warns IntanReader:TimestampGap and is listed in Gaps (file, row,
  samples) and in PerFile (firstTimestamp, endTimestamp, numGaps,
  gapBefore).

  RHX lets a channel be switched off, or on, while it records, and
  the traditional files from then on lack it, or hold it. The
  recording's channels are those every file holds, in the first
  file's order (refreshMetadata): a channel the files do not all
  hold is left out of every read, warned about
  (IntanReader:refreshMetadata:ChannelsDropped) and listed in
  DroppedChannels with the file and row it changes at. A channel
  switched off during a recording is thus off for all of it, as RHX
  would have written it had it been off from the start; to keep the
  rows it recorded before, split the recording at that file. Each
  file's rows are read as its own amplifier matrix (rhdRows,
  readData) through the columns that hold the recording's channels
  (fileColumns).

  See also EphysReader, EphysDataset, READ_INTAN_RHD2000_FILE_MODIFIED.
```

</details>

##### IntanReader.blockLayout

```matlab
[first, words] = blockLayout(hdr)
```

Where each signal sits in a data block of a traditional \*.rhd file.

Source: [pipeline/@IntanReader/blockLayout.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@IntanReader/blockLayout.m)

<details><summary>Help text</summary>

```text
  [FIRST, WORDS] = IntanReader.blockLayout(HDR) takes parseIntanHeader's
  struct and returns, for the signals in the order a block holds them
  (timestamps, amplifier, aux, supply, temp, adc, digIn, digOut), the
  number of 16-bit words each takes in a block (WORDS) and the words before
  it (FIRST). A block holds one 32-bit timestamp per sample (2 words); the
  amplifier samples channel by channel (spb words each); the aux samples
  channel by channel (spb/4 each); one supply-voltage word and one
  temperature word per channel; the ADC samples channel by channel; spb
  digital-input words (when the file has input lines) and spb
  digital-output words (when it has output lines). So the digital-input
  words of block b start at byte
  HDR.headerBytes + b*HDR.bytesPerBlock + 2*FIRST(7).

  See also IntanReader.sliceDataBlocks, IntanReader.readDigitalEvents.
```

</details>

##### IntanReader.channelColumns

```matlab
cols = channelColumns(have, want)
```

Where the channels WANT lie among HAVE, by native name.

<details><summary>Help text</summary>

```text
  COLS(j) is the position of WANT(j) in HAVE (0 when HAVE lacks
  it); [] when HAVE is exactly WANT in order, so a read of the
  usual file indexes nothing.
```

</details>

##### IntanReader.channelNumbersFor

```matlab
nums = channelNumbersFor(nativeNames, where)
```

Hardware numbers from native names ("A-012" -&gt; 12).

<details><summary>Help text</summary>

```text
  A multi-port recording repeats numbers (A-000, B-000), so the
  channels are then numbered by position (see
  EphysReader.checkChannelNumbers).
```

</details>

##### IntanReader.claims

```matlab
tf = claims(folder)
```

True when FOLDER holds an Intan recording in any layout.

##### IntanReader.detectFormat

```matlab
fmt = detectFormat(folder)
```

Classify a folder's Intan acquisition file layout.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `folder` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  "one-file-per-signal"  info.rhd + amplifier.dat
  "one-file-per-channel" info.rhd + amp-*.dat
  "traditional"          one or more *.rhd files (embedded data)
  "unknown"              no recognized Intan files
```

</details>

##### IntanReader.discoverFiles

```matlab
discoverFiles(obj)
```

Inventory the recording folder for the detected layout.

<details><summary>Help text</summary>

```text
  Traditional: every *.rhd data file, sorted chronologically by
  datenum. Split formats: the single info.rhd header stands in as
  the one "file"; the amplifier sample count comes from the .dat
  file(s) at metadata time (see refreshMetadata / splitLayout).
  AcqDate is the recording start (see startTime).
```

</details>

##### IntanReader.eventFingerprint

```matlab
s = eventFingerprint(obj)
```

The decoding version, plus the digital files of a split recording.

<details><summary>Help text</summary>

```text
  A split recording lists only info.rhd in Files, but its
  events come from digitalin.dat (one-file-per-signal) or the
  board-*.dat files (one-file-per-channel): their names, sizes
  and modification times are part of the fingerprint, so a
  replaced digital file is read again. A traditional
  recording's events are in the files Files lists.
```

</details>

##### IntanReader.findRecordingFolders

```matlab
folders = findRecordingFolders(root, recursive, options, files)
```

Folders directly containing &gt;=1 \*.rhd file.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `root` | `(1,1) string` | *(required)* | #ok&lt;INUSA&gt; |
| `recursive` | `(1,1) logical` | `true` | #ok&lt;INUSA&gt; |
| `options` | `struct` | `struct()` | #ok&lt;INUSA&gt; |
| `files` | `struct` | `listTree(root, recursive)` |  |

<details><summary>Help text</summary>

```text
  info.rhd matches too, so the split layouts are found as well.
  FILES is listTree(ROOT, RECURSIVE), when the caller has it.
```

</details>

##### IntanReader.nameTime

```matlab
t = nameTime(name)
```

The start time RHX puts at the end of a name (NaT if none).

<details><summary>Help text</summary>

```text
  "rat01_260922_100000" -> 22-Sep-2026 10:00:00: the name's
  trailing _yyMMdd_HHmmss (a file name without its extension, or
  a folder name).
```

</details>

##### IntanReader.notchFilter

```matlab
[Y, zf] = notchFilter(X, Fs, fNotch, zi)
```

The software notch filter of Intan's RHD2000 files before version 3.0.

Source: [pipeline/@IntanReader/notchFilter.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@IntanReader/notchFilter.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `X` | `(:,:) double` | *(required)* |  |
| `Fs` | `(1,1) double` | *(required)* | `mustBePositive` |
| `fNotch` | `(1,1) double` | *(required)* | `mustBePositive` |
| `zi` | `double` | `[]` |  |

<details><summary>Help text</summary>

```text
  Y = IntanReader.notchFilter(X, FS, FNOTCH) filters each column of X
  ([nSamples x nChan] microvolts sampled at FS Hz) with the 50 or 60 Hz
  (FNOTCH) notch, 10 Hz wide, that Intan's READ_INTAN_RHD2000_FILE
  applies to amplifier data recorded with the software notch on. Intan's
  per-sample loop is the second-order IIR

    y(n) = k*(x(n) - 2*cos(w)*x(n-1) + x(n-2)) + (1+d^2)*cos(w)*y(n-1) - d^2*y(n-2)

  with w = 2*pi*FNOTCH/FS, d = exp(-pi*10/FS) and k = (1+d^2)/2, from
  y(1) = x(1) and y(2) = x(2). Here it is FILTER(B, A, X, ZI) with
  B = k*[1 -2*cos(w) 1], A = [1 -(1+d^2)*cos(w) d^2] and the initial
  state ZI that passes the first two samples unchanged: the loop's
  values, to rounding, in a fraction of its time (every channel in one
  call). FILTER rounds in another order than the loop, and the poles'
  radius d (near 1) lets the difference build up to ~1e-12 of the
  signal's size, far below the 0.195 uV step of the recording.

  [Y, ZF] = IntanReader.notchFilter(X, FS, FNOTCH, ZI) goes on from ZI,
  the final state ZF of the samples before ([2 x nChan]), so X joins them
  as if both were filtered in one go. ZI = [] (the default) starts as
  Intan's loop does; ZF is then [] when X has fewer than two samples,
  which cannot start the loop.

  The filter forgets its state as d^n: notchLeadIn(FS) samples on, any
  start gives the output of the continuous filter, to rounding.

  See also IntanReader.notchLeadIn, FILTER, READ_INTAN_RHD2000_FILE_MODIFIED.
```

</details>

##### IntanReader.notchLeadIn

```matlab
n = notchLeadIn(Fs)
```

Samples after which notchFilter has forgotten how it started.

<details><summary>Help text</summary>

```text
  The notch's poles lie at radius d = exp(-pi*10/FS), so two
  starts' outputs differ by a ringing that falls as d^n: after
  N samples (1.76 s at any FS) to 1e-24 of the states'
  difference, below the filter's own rounding even with the
  ringing's gain of 1/sin(2*pi*50/FS) (~200 at 30 kHz).
```

</details>

##### IntanReader.parseIntanHeader

```matlab
hdr = parseIntanHeader(ffn)
```

Read an Intan \*.rhd header only; stop before data blocks.

Source: [pipeline/@IntanReader/parseIntanHeader.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@IntanReader/parseIntanHeader.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `ffn` | `(1,1) string` | *(required)* | `mustBeFile` |

<details><summary>Help text</summary>

```text
  HDR = IntanReader.parseIntanHeader(FFN) parses the header of the RHD2000
  file FFN and returns a struct of metadata WITHOUT allocating or reading the
  amplifier matrix. This is a header-only extraction of
  READ_INTAN_RHD2000_FILE_MODIFIED (lines ~47-296): it parses the header,
  computes bytes_per_block, then derives the number of whole data blocks from
  the remaining file size and closes the file at the data offset.

  The full reader is preferred for actually loading data (readData/toBin);
  it is avoided here because it always pre-allocates and reads the entire
  amplifier matrix, which is wasteful when only metadata is needed.

  Fields
  ------
    sampleRate              amplifier sample rate (Hz)
    numAmplifierChannels    amplifier channel count
    numAuxInputChannels     aux input channel count
    auxNames / auxNativeNames  1xnAux aux input (accelerometer) names
    numBoardADCChannels     board ADC channel count
    numBoardDigInChannels   board digital-input channel count
    numBoardDigOutChannels  board digital-output channel count
    numSupplyVoltageChannels / numTempSensorChannels
    channelNames            1xN string (custom_channel_name, amplifier)
    nativeNames             1xN string (native_channel_name, amplifier)
    digInNames              1xN string (custom_channel_name, dig-in)
    digInNativeNames        1xN string (native_channel_name, dig-in)
    digInNativeOrders       1xN double (native_order / bit position, dig-in)
    bytesPerBlock           bytes per data block
    numSamplesPerDataBlock  amplifier samples per data block (60 or 128)
    numDataBlocks           whole data blocks present (floor)
    numAmplifierSamples     numSamplesPerDataBlock * numDataBlocks
    recordTime              numAmplifierSamples / sampleRate (s)
    boardMode               board mode (ADC scaling)
    notchFrequency          software notch set during the recording (0 |
                            50 | 60 Hz); READ_INTAN_RHD2000_FILE_MODIFIED
                            applies it to files before version 3.0
    mainVersion/secondaryVersion
    headerBytes             byte offset where data blocks begin
    dataPresent             true if any data blocks follow the header
    partialBlock            true if a fractional trailing block was truncated
    firstTimestamp          the first data block's first timestamp, as a
                            signed 32-bit count (NaN when no data follows
                            the header)
    bytes / datenum         the file's size and modification time (dir),
                            which the header is kept under (IntanReader.rhdHeader)

  See also READ_INTAN_RHD2000_FILE_MODIFIED, EphysDataset.refreshMetadata.
```

</details>

##### IntanReader.readChunkUV

```matlab
X = readChunkUV(obj, chunk)
```

Read one streaming chunk's amplifier data, in microvolts.

Source: [pipeline/@IntanReader/readChunkUV.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@IntanReader/readChunkUV.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `chunk` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  X = ds.readChunkUV(chunk) returns a [nSamp x nChan] double matrix of
  amplifier data in MICROVOLTS for the chunk described by one element of
  EphysDataset.streamPlan, dispatching on the on-disk layout. All amplifier
  channels are returned in header order; the caller applies any channel
  reorder/subset/exclusion (so the per-file channel-count guard in toBin still
  sees the raw count). An empty result ([] or 0x0) means the chunk held no
  amplifier data and should be skipped.

  - "rhd"   chunks read the amplifier data of a traditional *.rhd file -
            the chunk's nSamples from its sampleOffset, a whole file or one
            window of it (streamPlan cuts a big file; microvolts =
            0.195*(uint16-32768)) - straight from its data blocks
            (recordingRows: the values READ_INTAN_RHD2000_FILE_MODIFIED
            gives, without decoding the file's other signals). A file
            saved before version 3.0 with the software notch on is
            filtered as part of the recording's stream, from where the
            file before it left off (to rounding), not from its own
            first sample.
  - "split" chunks read a sample window from the flat int16 .dat file(s) via
            EphysDataset.readSplitWindow (microvolts = 0.195*int16).
  Both produce microvolts on the same scale, so downstream processing is
  format-agnostic.

  See also EphysDataset.streamPlan, EphysDataset.readSplitWindow,
  READ_INTAN_RHD2000_FILE_MODIFIED.
```

</details>

##### IntanReader.readData

```matlab
data = readData(obj, opts)
```

Read amplifier (and optional ADC/aux) data into one struct.

Source: [pipeline/@IntanReader/readData.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@IntanReader/readData.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Files` | `(1,:) string` | `string.empty(1,0)` |  |
| `KeepChannels` | `(1,:) double` | `[]` | `mustBeInteger, mustBePositive` |
| `IncludeADC` | `(1,1) logical` | `false` |  |
| `IncludeAux` | `(1,1) logical` | `false` |  |
| `Concatenate` | `(1,1) logical` | `true` |  |
| `ProgressFcn` |  | `[]` |  |
| `Precision` | `(1,1) string` | `"double"` | `mustBeMember(opts.Precision, ["double", "single"])` |

<details><summary>Help text</summary>

```text
  Works for every supported layout: the traditional path below is used for
  *.rhd folders, while the split formats (one-file-per-signal / one-file-per-
  channel) are handled by readSplitAll, which returns this same struct shape.
  DATA = ds.readData() reads every *.rhd file in chronological order via
  READ_INTAN_RHD2000_FILE_MODIFIED, transposes each amplifier matrix to
  [nSamples x nChan], concatenates in time, and extracts digital-input
  events. The returned struct uses [nSamples x nChan] orientation throughout
  (matching MATRIX2KILOSORT and EXTRACT_TRIALS).

  DATA = ds.readData(opts) with name-value options:
    Files        (1,:) string  subset/order of file names to read (default: all)
    KeepChannels (1,:) double   1-based amplifier channels to keep (default: all)
    IncludeADC   (1,1) logical  also return board ADC data (default false)
    IncludeAux   (1,1) logical  also return aux input data (default false)
    Concatenate  (1,1) logical  concatenate files in time (default true)
    ProgressFcn  function handle  called before each file as
                 ProgressFcn(i, nFiles, fileName) for progress reporting
                 (default: none)
    Precision    "double" (default) | "single"  class of the amplifier
                 matrix. "single" casts each file as it is read, so peak
                 memory is ~half that of "double" (values are the same
                 microvolts, rounded to single precision).

  Output struct fields
  --------------------
    amplifier      [nSamples x nChan] double (or single), microvolts
    Fs             amplifier sample rate (Hz)
    t              [nSamples x 1] time vector (s)
    channelNames / nativeNames / channelOrder
    events         struct, one field per dig-in line, keyed by its NATIVE
                   name (makeValidName) -> [k x 2] [t_on t_off] (s)
    digInNames / digInNativeNames   dig-in custom / native channel names
    boardADC / aux / auxFs   (or [] when not requested/present); aux is
                   [nAuxSamples x nAux] volts (Intan headstage accelerometer)
    auxNames / auxNativeNames   aux input names (empty when no aux)
    files          string array of files read (chronological)
    fileSampleCounts  per-file amplifier sample counts
    units          "microvolts"
    source         struct with Folder/Name

  The amplifier channels are the recording's (refreshMetadata: those every
  file holds, in the first file's order), read from each file through the
  columns that hold them (fileColumns); KeepChannels indexes them. A
  channel switched off or on during the recording is left out
  (DroppedChannels).

  Digital events follow intan2matlab: the dig-in channel count is fixed from
  the FIRST file (later extra lines are ignored), contiguous high runs are
  found file by file and joined across file boundaries (EphysReader.highRuns
  / joinRuns), and times are reported in seconds on the original Fs grid.

  Files saved before version 3.0 with the software notch on are filtered
  here (notchFilter, the kept channels only) as one stream over the
  recording, as the window reads filter them (recordingRows): each file
  goes on from the filter state the file before it ended in, or, when
  that file was not read just before it (Files), from the state the rows
  before it leave (notchEntry).

  See also READ_INTAN_RHD2000_FILE_MODIFIED, MATRIX2KILOSORT, EXTRACT_TRIALS.
```

</details>

##### IntanReader.readDigitalEvents

```matlab
E = readDigitalEvents(obj, opts)
```

Digital-input events without reading the amplifier data.

Source: [pipeline/@IntanReader/readDigitalEvents.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@IntanReader/readDigitalEvents.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  E = r.readDigitalEvents() returns what EphysReader.readDigitalEvents
  returns - events (keyed by the native line names, [k x 2] [t_on t_off]
  seconds, t = row/Fs), Fs, nSamples, digInNames, digInNativeNames: the
  events, rate, sample count and line names readData gives - but decodes
  only the digital inputs, one bounded piece at a time, so memory does not
  grow with the recording:
    traditional   only each data block's digital-input words are read, in
                  batches (a strided fread, IntanReader.blockLayout)
    split         digitalin.dat, or each line's board-*.dat file, window
                  by window (splitDigitalEvents)
  ProgressFcn(i, nFiles, fileName) is called before each traditional file
  (once, "info.rhd", for the split layouts).

  Traditional recordings follow readData: the lines are the first file's
  (later extra lines are ignored; a later file without a line has it low),
  a file without amplifier data adds no samples, and a line high across a
  file boundary gives one interval.

  See also EphysReader.readDigitalEvents, EphysDataset.digitalEvents,
  IntanReader.readData.
```

</details>

##### IntanReader.readSplitAll

```matlab
data = readSplitAll(obj, opts)
```

readData implementation for the split Intan recording formats.

Source: [pipeline/@IntanReader/readSplitAll.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@IntanReader/readSplitAll.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Files` | `(1,:) string` | `string.empty(1,0)` | #ok&lt;INUSA&gt; (no per-file split units) |
| `KeepChannels` | `(1,:) double` | `[]` | `mustBeInteger, mustBePositive` |
| `IncludeADC` | `(1,1) logical` | `false` |  |
| `IncludeAux` | `(1,1) logical` | `false` |  |
| `Concatenate` | `(1,1) logical` | `true` |  |
| `ProgressFcn` |  | `[]` |  |
| `Precision` | `(1,1) string` | `"double"` | `mustBeMember(opts.Precision, ["double", "single"])` |

<details><summary>Help text</summary>

```text
  DATA = ds.readSplitAll(opts) reads a "one-file-per-signal" or "one-file-per-
  channel" recording into the SAME output struct shape produced by
  EphysDataset.readData for the traditional format, so callers do not care
  which layout a folder uses. readData delegates here whenever the recording is
  not traditional; see readData for the option and field documentation.

  The amplifier data are read one streamPlan window at a time into a
  matrix of the requested Precision that holds only KeepChannels, so the
  whole recording is never held in double; the digital inputs are decoded
  window by window too (splitDigitalEvents).

  Supported per layout
  --------------------
    amplifier (microvolts) and digital-input events are read for BOTH split
    layouts. Board ADC and aux input are read only for one-file-per-signal
    (the well-defined analogin.dat / auxiliary.dat); for one-file-per-channel
    they return [] (the per-channel ADC/aux files are not yet mapped). Digital
    events for one-file-per-channel are read from each line's
    board-<native name>.dat (RHX) or board-DIN-<nn>.dat file; a line without
    either is left out with a warning (see splitLayout).

  See also EphysDataset.readData, EphysDataset.splitLayout,
  EphysDataset.readSplitWindow.
```

</details>

##### IntanReader.readSplitWindow

```matlab
X = readSplitWindow(obj, sampleOffset, nSamp)
```

Read an amplifier sample window from a split-format recording.

Source: [pipeline/@IntanReader/readSplitWindow.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@IntanReader/readSplitWindow.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sampleOffset` | `(1,1) double` | *(required)* | `mustBeInteger, mustBeNonnegative` |
| `nSamp` | `(1,1) double` | *(required)* | `mustBeInteger, mustBeNonnegative` |

<details><summary>Help text</summary>

```text
  X = ds.readSplitWindow(sampleOffset, nSamp) returns a [nSamp x nChan] double
  matrix of amplifier data in MICROVOLTS for the recording-global sample range
  [sampleOffset+1 : sampleOffset+nSamp], reading directly from the flat int16
  .dat file(s) described by ds.splitLayout. This is the streaming primitive
  behind toBin / analyzeArtifacts / the Visualize tab for the "one-file-per-
  signal" and "one-file-per-channel" layouts; only the requested window is held
  in memory, so peak usage never scales with the whole recording length.

  Scaling mirrors the Intan convention for the split formats: microvolts =
  0.195 * int16 (the on-disk samples are already centered; there is no 32768
  offset, unlike the offset-binary uint16 stored in traditional *.rhd blocks).
  Channels are returned in header order (the same order used by NumChannels /
  ChannelNames and by toBin's .bin rows); apply any ChannelOrder/exclusion at
  the call site, exactly as for the traditional reader.

  A short final window (fewer samples on disk than requested) returns only the
  rows actually present.

  See also EphysDataset.splitLayout, EphysDataset.readChunkUV, EphysDataset.toBin.
```

</details>

##### IntanReader.readWindowUV

```matlab
X = readWindowUV(obj, sampleOffset, nSamp)
```

Samples [sampleOffset+1 .. sampleOffset+nSamp] in microvolts.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sampleOffset` | `(1,1) double` | *(required)* | `mustBeInteger, mustBeNonnegative` |
| `nSamp` | `(1,1) double` | *(required)* | `mustBeInteger, mustBeNonnegative` |

<details><summary>Help text</summary>

```text
  Rows of the whole recording (every file, in order), all
  amplifier channels in header order; a window running past
  the end returns the rows there are. Traditional files are
  read from the data blocks the window covers (recordingRows),
  so a window costs its own size, not whole files (plus a
  lead-in of under 2 s with the software notch); split
  layouts read the .dat files (readSplitWindow).
```

</details>

##### IntanReader.refreshMetadata

```matlab
refreshMetadata(obj)
```

Fill header metadata for the recording (no data read).

Source: [pipeline/@IntanReader/refreshMetadata.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@IntanReader/refreshMetadata.m)

<details><summary>Help text</summary>

```text
  For the traditional format this parses every *.rhd header; for the split
  formats it parses info.rhd and sizes the recording from the .dat file(s) (see
  refreshSplitMetadata / splitLayout). The traditional path below:
  ds.refreshMetadata() parses the header of every file in ds.Files via
  IntanReader.parseIntanHeader (header-only; no amplifier matrix is
  allocated) and populates Fs, NumChannels, ChannelNames, NativeNames,
  DigInNames, Duration, AcqDate, NumFiles and the PerFile struct array.
  The parsed headers are kept for the window reads. AcqDate is the
  recording start: the time in the first file's RHX name, else that
  file's modification time (when RHX closed it) less its duration.

  The recording's amplifier channels are those every file (with amplifier
  channels) holds, by native name, in the first file's order. RHX lets a
  channel be switched off, or on, while it records, and the files from
  then on lack it, or hold it: such a channel is left out of every read,
  since a flat int16 .bin cannot hold a channel for part of a recording,
  warned about once (IntanReader:refreshMetadata:ChannelsDropped, naming
  the channels and the files they change at) and listed in
  DroppedChannels (native, name, file, row: the first file that differs
  on it and that file's first recording row). Each file's columns for the
  recording's channels are kept for the reads (fileColumns). A file whose
  sample rate differs is refused (IntanReader:refreshMetadata:RateMismatch).
  Dig-in channel counts follow the first-file policy used by intan2matlab
  (later extra lines ignored).

  The acquisition clock is checked too (IntanReader.scanTimestamps): each
  file's first timestamp and the one it should be followed by are kept in
  PerFile (firstTimestamp, endTimestamp), a file that does not start where
  the one before it ended gives PerFile.gapBefore (samples; 0 when it
  does, NaN for the first), and jumps between the data blocks of a file
  give PerFile.numGaps. Every jump also warns IntanReader:TimestampGap
  and is listed in the reader's Gaps (file, row, samples): the rows
  are read as contiguous whatever the clock did, so a pause shows in no
  other time. A split recording's time.dat is checked the same way.

  See also IntanReader.parseIntanHeader, EphysDataset.readData.
```

</details>

##### IntanReader.scanTimestamps

```matlab
S = scanTimestamps(ffn, offset, stride, n, step, unsigned)
```

The acquisition clock of an Intan file: its first stamp, its end and every jump.

Source: [pipeline/@IntanReader/scanTimestamps.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@IntanReader/scanTimestamps.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `ffn` | `(1,1) string` | *(required)* |  |
| `offset` | `(1,1) double` | *(required)* |  |
| `stride` | `(1,1) double` | *(required)* |  |
| `n` | `(1,1) double` | *(required)* |  |
| `step` | `(1,1) double` | *(required)* |  |
| `unsigned` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  S = IntanReader.scanTimestamps(FFN, OFFSET, STRIDE, N, STEP) reads the
  32-bit sample timestamps RHX and the RHD2000 Interface count on through
  a recording. The N stamps sit at byte OFFSET + k*STRIDE of the file FFN
  (k = 0..N-1) and each should be STEP more than the one before:
    traditional *.rhd   the first int32 of each data block - OFFSET the
                        header size, STRIDE the bytes per block, STEP the
                        samples per block
    split time.dat      every int32 of the file - OFFSET 0, STRIDE 4, STEP 1
  S = IntanReader.scanTimestamps(..., UNSIGNED) with UNSIGNED true reads
  the stamps of a file before version 1.2 as uint32 for S.first / S.end.
  S has
    first    the first stamp
    end      the stamp the next file should start at: the last stamp + STEP
    index    0-based number of each stamp that does not follow the one
             before by STEP (the block, or the sample, after a jump)
    jumps    how far each is from where it should be, in samples: positive
             = samples missing, negative = the clock went back

  Only the first and the last stamp are read when the file spans exactly
  the samples it holds (the usual case, so a scan costs two reads). A
  file that does not is read stamp by stamp, a strided fread of 4 bytes a
  block, a million blocks at a time, to find where. The stamps are
  compared modulo 2^32, so the signed 32-bit count wrapping after
  2^31 samples is no jump.

  See also IntanReader.refreshMetadata, IntanReader.parseIntanHeader.
```

</details>

##### IntanReader.sliceDataBlocks

```matlab
S = sliceDataBlocks(raw, hdr, signals)
```

Split whole data blocks of a traditional \*.rhd file into signals.

Source: [pipeline/@IntanReader/sliceDataBlocks.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@IntanReader/sliceDataBlocks.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `raw` | `uint16` | *(required)* |  |
| `hdr` | `(1,1) struct` | *(required)* |  |
| `signals` | `(1,:) string` | `["timestamps" "amplifier" "aux" "supply" "temp" "adc" "digIn" "digOut"]` |  |

<details><summary>Help text</summary>

```text
  S = IntanReader.sliceDataBlocks(RAW, HDR) takes RAW, whole data blocks
  read as uint16 words, one block per column ([bytesPerBlock/2 x nBlocks],
  e.g. fread(fid, [HDR.bytesPerBlock/2, nBlocks], 'uint16=>uint16') from
  the start of a block), and returns each signal's codes as stored, with
  channels down the rows and samples along (Intan's orientation);
  n = nBlocks * spb samples:
    timestamps  [1 x n] double (int32; uint32 before file version 1.2)
    amplifier   [nAmp x n] uint16       microvolts = 0.195 * (code - 32768)
    aux         [nAux x n/4] uint16     volts = 37.4e-6 * code
    supply      [nSupply x nBlocks] uint16
    temp        [nTemp x nBlocks] int16
    adc         [nADC x n] uint16
    digIn       [1 x n] uint16 words    bit k = the line whose native_order is k
    digOut      [1 x n] uint16 words
  A signal the file does not hold comes back with no rows (digIn / digOut:
  1 x 0). S = IntanReader.sliceDataBlocks(RAW, HDR, SIGNALS) slices only
  the signals named in the string array SIGNALS.

  HDR gives the block layout in parseIntanHeader's fields:
  numSamplesPerDataBlock (spb), numAmplifierChannels, numAuxInputChannels,
  numSupplyVoltageChannels, numTempSensorChannels, numBoardADCChannels,
  numBoardDigInChannels, numBoardDigOutChannels, mainVersion and
  secondaryVersion. A block holds, in this order: one 32-bit timestamp
  per sample; the amplifier samples channel by channel (spb each); the aux
  samples channel by channel (spb/4 each); one supply-voltage word and one
  temperature word per channel; the ADC samples channel by channel; spb
  digital-input words (when the file has input lines) and spb
  digital-output words (when it has output lines).

  READ_INTAN_RHD2000_FILE_MODIFIED reads whole files through this; the
  window reads (readWindowUV, readChunkUV) and readDigitalEvents slice the
  blocks they read with it too, so every path decodes the blocks alike.

  See also IntanReader.parseIntanHeader, READ_INTAN_RHD2000_FILE_MODIFIED.
```

</details>

##### IntanReader.splitLayout

```matlab
L = splitLayout(obj)
```

Resolve the on-disk layout of a split-format Intan recording.

Source: [pipeline/@IntanReader/splitLayout.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@IntanReader/splitLayout.m)

<details><summary>Help text</summary>

```text
  L = ds.splitLayout() inspects a "one-file-per-signal" or "one-file-per-
  channel" folder (info.rhd header + separate *.dat data files) and returns a
  struct describing where the amplifier (and, best-effort, digital-in / board
  ADC / aux) samples live and how many there are. The result is cached on the
  object (cleared by discoverFiles) so the per-window readers can be called
  many times cheaply.

  Unlike the traditional embedded-data *.rhd format, the split formats keep the
  header in info.rhd (no data blocks) and the amplifier samples in flat int16
  files:
    one-file-per-signal   amplifier.dat  [nChan x nSamp] int16, channel-major
                          per sample (channel index varies fastest on disk)
    one-file-per-channel  amp-<native>.dat  one int16 file per amplifier channel
  In both layouts microvolts = 0.195 * int16 (the samples are already centered,
  so there is NO 32768 offset, unlike the offset-binary uint16 in the *.rhd
  blocks). Sample counts are derived from the .dat file size(s), not the header
  (which carries no data).

  Fields
  ------
    format       "one-file-per-signal" | "one-file-per-channel"
    folder       recording folder
    headerFile   info.rhd full path
    Fs           amplifier sample rate (Hz)
    nChan        amplifier channel count
    nSamp        amplifier samples (from .dat size)
    boardMode    board mode (ADC scaling, from header)
    ampCustom / ampNative   1xnChan amplifier names (header order = file order)
    digInNames / digInNative / digInOrders  dig-in custom names, native names
                 and native_order bit positions
    numADC / numAux           board ADC / aux input channel counts
    auxCustom / auxNative     1xnAux aux input names
    ampFile      amplifier.dat path (one-file-per-signal) or ""
    ampFiles     1xnChan per-channel paths (one-file-per-channel) or empty
    timeFile     time.dat path
    digInFile    digitalin.dat path (one-file-per-signal) or ""
    digInFiles   one-file-per-channel: 1 x nDig per-line files, found as
                 board-<native name>.dat (RHX: board-DIGITAL-IN-01.dat),
                 else board-DIN-<native_order, 2 digits>.dat (the older
                 RHD2000 Interface); "" for a line with neither. Empty for
                 one-file-per-signal
    adcFile      analogin.dat path (one-file-per-signal) or ""
    auxFile      auxiliary.dat path (one-file-per-signal) or ""

  See also EphysDataset.detectFormat, EphysDataset.readSplitWindow,
  EphysDataset.readSplitAll, IntanReader.parseIntanHeader.
```

</details>

##### IntanReader.storageFormat

```matlab
S = storageFormat(obj)
```

0.195 uV per unit: uint16 less 32768 (traditional \*.rhd), int16 (.dat).

##### IntanReader.streamPlan

```matlab
plan = streamPlan(obj, opts)
```

Format-agnostic list of streaming chunks for this recording.

Source: [pipeline/@IntanReader/streamPlan.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@IntanReader/streamPlan.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Files` | `(1,:) string` | `string.empty(1,0)` |  |
| `MaxChunkSamples` | `(1,1) double` | `NaN` |  |

<details><summary>Help text</summary>

```text
  PLAN = ds.streamPlan() returns a struct array describing the units in which
  the recording should be read one-at-a-time, so the callers that stream the
  data (toBin, analyzeArtifacts, the Visualize tab) can share a single loop
  regardless of the on-disk layout. Each element is read with
  EphysDataset.readChunkUV.

  Every chunk is a bounded window, so peak memory does not grow with the
  size of a file. For the traditional embedded-data format each *.rhd file
  is cut into windows of at most MaxChunkSamples (a file that is smaller is
  one chunk, as before; a window never crosses a file boundary); for the
  split formats (one-file-per-signal / one-file-per-channel) the single big
  amplifier .dat is carved into windows the same way. A leftover last
  window shorter than one second joins the one before it
  (EphysReader.planWindows), so no chunk is too short to filter.

  Options
  -------
    Files            (1,:) string  subset/order of *.rhd files (traditional
                     only; ignored for split formats, which have one data set).
    MaxChunkSamples  (1,1) double  cap on samples per chunk (default:
                     a memory-budget-derived size, ~250 MB of double).

  Fields per element
  ------------------
    kind          "rhd" | "split"
    name          display label (the file name, "<file> samples a-b" for a
                  window of a file cut in several, or "samples a-b")
    file          full path to the *.rhd file ("" for split chunks)
    sampleOffset  0-based recording-global offset of the chunk's first
                  sample: for rhd chunks the samples of the files before it
                  in the recording (all files, chronological), whatever
                  Files lists, plus the window's offset in its file; NaN
                  for a file the header parse did not see
    nSamples      amplifier samples in this chunk (NaN if header not parsed)

  See also EphysDataset.readChunkUV, EphysDataset.toBin, EphysDataset.readSplitWindow.
```

</details>

##### IntanReader.supportsRandomAccess

```matlab
tf = supportsRandomAccess(obj)
```

Every Intan layout allows bounded window reads.

### BinaryReader

**Kind:** handle class (inherits `EphysReader`) &nbsp;·&nbsp; **Source:** [pipeline/@BinaryReader/BinaryReader.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@BinaryReader/BinaryReader.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Kind` | = `"binary"` | Constant |  |
| `DescriptorName` | = `"recording.json"` | Constant |  |
| `Schema` | = `"ephys-recording/1"` | Constant |  |
| `Descriptor` | `struct` = `struct()` | SetAccess=private | parsed recording.json |
| `DataFile` | `(1,1) string` = `""` | SetAccess=private | absolute path of the binary |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = BinaryReader(folder, options)`](#binaryreaderbinaryreader) | EphysReader for the universal "ephys-recording/1" format. |

#### Public methods

| Method | Description |
| --- | --- |
| [`discoverFiles(obj)`](#binaryreaderdiscoverfiles) |  |
| [`X = readChunkUV(obj, chunk)`](#binaryreaderreadchunkuv) |  |
| [`data = readData(obj, opts)`](#binaryreaderreaddata) | The whole recording as the universal data struct (EphysReader). |
| [`E = readDigitalEvents(obj, opts)`](#binaryreaderreaddigitalevents) | Digital-input events from the descriptor or dig_in_file alone. |
| [`X = readWindowUV(obj, sampleOffset, nSamp)`](#binaryreaderreadwindowuv) | Samples [sampleOffset+1 .. sampleOffset+nSamp] in microvolts. |
| [`refreshMetadata(obj)`](#binaryreaderrefreshmetadata) |  |
| [`S = storageFormat(obj)`](#binaryreaderstorageformat) | recording.json's dtype, offset and gain_to_uV. |
| [`plan = streamPlan(obj, opts)`](#binaryreaderstreamplan) |  |
| [`tf = supportsRandomAccess(obj)`](#binaryreadersupportsrandomaccess) |  |

#### Static methods

| Method | Description |
| --- | --- |
| [`tf = claims(folder)`](#binaryreaderclaims) | True when FOLDER holds a recording.json with this schema. |
| [`folders = findRecordingFolders(root, recursive, options, files)`](#binaryreaderfindrecordingfolders) | Folders holding an ephys-recording/1 recording.json. |
| [`[prec, bytes] = precisionFor(dtype)`](#binaryreaderprecisionfor) | fread precision + bytes per sample for a dtype name. |
| [`d = readDescriptor(file)`](#binaryreaderreaddescriptor) | Parse and validate a recording.json. |
| [`s = stringList(d, field, n, prefix)`](#binaryreaderstringlist) | Optional string-list field with a "&lt;prefix&gt;k" default. |
| [`file = writeDescriptor(folder, spec)`](#binaryreaderwritedescriptor) | Write a validated recording.json into FOLDER. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `bo = byteOrder(obj)` | private |  |
| `s = byteOrderName(obj)` | private |  |
| `[events, names] = readEvents(obj, nSamp)` | private | Digital-input intervals from the descriptor or dig_in_file. |
| `n = sampleCount(obj)` | private |  |

#### Method details

##### BinaryReader.BinaryReader

```matlab
obj = BinaryReader(folder, options)
```

EphysReader for the universal "ephys-recording/1" format.

Source: [pipeline/@BinaryReader/BinaryReader.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@BinaryReader/BinaryReader.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `folder` | `(1,1) string` | `""` |  |
| `options` | `struct` | `struct()` | reader options (unused) |

<details><summary>Help text</summary>

```text
  A recording is a folder holding a descriptor named recording.json next
  to one flat binary data file:

    recording.json
    {
      "schema":        "ephys-recording/1",
      "name":          "subj1_day1",              (optional)
      "data_file":     "subj1_day1.bin",          relative to the folder
      "dtype":         "int16",                   int16|uint16|int32|single|float32|double
      "n_chan":        64,
      "fs":            30000,
      "n_samples":     18000000,                  (optional; else from the file size)
      "byte_order":    "little-endian",           (optional; default)
      "gain_to_uV":    0.195,                     microvolts = (raw - offset) * gain_to_uV
      "offset":        0,                         raw units subtracted before the gain
      "channel_names": ["ch1", ...],              (optional; default "ch1".."chN")
      "native_names":  ["A-000", ...],            (optional; default = channel_names)
      "channel_numbers": [0, 1, ...],             (optional; default 0..n_chan-1) the
                                                  hardware numbers, reported with sorted units
      "dig_in_names":  ["din0", ...],             (optional)
      "dig_in_file":   "digitalin.dat",           (optional) uint16 per sample, bit k = line k
      "events":        {"din0": [[t_on, t_off], ...]},   (optional) seconds, t = row/Fs
      "acq_date":      "2026-09-16 10:00:00",     (optional)
      "source":        {...}                      (optional free-form provenance)
    }

  The data file is channel-major per sample (all channels of sample 1,
  then sample 2, ...), i.e. the Kilosort4 .bin layout, which is also
  what EphysDataset.toBin writes. Any acquisition
  system can therefore be brought into the pipeline by converting its
  recording to this layout and writing the descriptor (see
  BinaryReader.writeDescriptor); the whole pipeline (artifacts, spike
  detection, derived signals, Kilosort4 sorting, exports) then runs
  unchanged. Only recording.json is used to recognize a folder, so the
  .bin + <name>.json sidecar pairs that toBin writes into output folders
  are never mistaken for recordings.

  Files lists what makes up the recording: recording.json, data_file and
  dig_in_file (when the descriptor names one); NumFiles is 1. The
  digital inputs are decoded from dig_in_file one window at a time
  (readDigitalEvents never reads the samples).

  See also EphysReader, IntanReader, EphysDataset.toBin.
```

</details>

##### BinaryReader.claims

```matlab
tf = claims(folder)
```

True when FOLDER holds a recording.json with this schema.

##### BinaryReader.discoverFiles

```matlab
discoverFiles(obj)
```

##### BinaryReader.findRecordingFolders

```matlab
folders = findRecordingFolders(root, recursive, options, files)
```

Folders holding an ephys-recording/1 recording.json.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `root` | `(1,1) string` | *(required)* | #ok&lt;INUSA&gt; |
| `recursive` | `(1,1) logical` | `true` | #ok&lt;INUSA&gt; |
| `options` | `struct` | `struct()` | #ok&lt;INUSA&gt; |
| `files` | `struct` | `listTree(root, recursive)` |  |

<details><summary>Help text</summary>

```text
  FILES is listTree(ROOT, RECURSIVE), when the caller has it.
```

</details>

##### BinaryReader.precisionFor

```matlab
[prec, bytes] = precisionFor(dtype)
```

fread precision + bytes per sample for a dtype name.

##### BinaryReader.readChunkUV

```matlab
X = readChunkUV(obj, chunk)
```

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `chunk` | `(1,1) struct` | *(required)* |  |

##### BinaryReader.readData

```matlab
data = readData(obj, opts)
```

The whole recording as the universal data struct (EphysReader).

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Files` | `(1,:) string` | `string.empty(1,0)` | #ok&lt;INUSA&gt; |
| `KeepChannels` | `(1,:) double` | `[]` | `mustBeInteger, mustBePositive` |
| `IncludeADC` | `(1,1) logical` | `false` | #ok&lt;INUSA&gt; |
| `IncludeAux` | `(1,1) logical` | `false` | #ok&lt;INUSA&gt; |
| `Concatenate` | `(1,1) logical` | `true` | #ok&lt;INUSA&gt; |
| `ProgressFcn` |  | `[]` |  |
| `Precision` | `(1,1) string` | `"double"` | `mustBeMember(opts.Precision, ["double", "single"])` |

<details><summary>Help text</summary>

```text
  The samples are read one streamPlan window at a time into a
  matrix of the requested Precision holding only KeepChannels,
  so the whole recording is never held in double.
```

</details>

##### BinaryReader.readDescriptor

```matlab
d = readDescriptor(file)
```

Parse and validate a recording.json.

##### BinaryReader.readDigitalEvents

```matlab
E = readDigitalEvents(obj, opts)
```

Digital-input events from the descriptor or dig_in_file alone.

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  E = r.readDigitalEvents() returns what readData's events are
  (events keyed by the line names, Fs, nSamples = the samples
  in the data file, digInNames = digInNativeNames) without
  reading the samples: dig_in_file is decoded one window at a
  time, or the descriptor's "events" map is used.
  ProgressFcn(1, 1, dataFile) is called once, as by readData.
```

</details>

##### BinaryReader.readWindowUV

```matlab
X = readWindowUV(obj, sampleOffset, nSamp)
```

Samples [sampleOffset+1 .. sampleOffset+nSamp] in microvolts.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sampleOffset` | `(1,1) double` | *(required)* | `mustBeInteger, mustBeNonnegative` |
| `nSamp` | `(1,1) double` | *(required)* | `mustBeInteger, mustBeNonnegative` |

##### BinaryReader.refreshMetadata

```matlab
refreshMetadata(obj)
```

##### BinaryReader.storageFormat

```matlab
S = storageFormat(obj)
```

recording.json's dtype, offset and gain_to_uV.

##### BinaryReader.streamPlan

```matlab
plan = streamPlan(obj, opts)
```

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Files` | `(1,:) string` | `string.empty(1,0)` | #ok&lt;INUSA&gt; |
| `MaxChunkSamples` | `(1,1) double` | `NaN` |  |

##### BinaryReader.stringList

```matlab
s = stringList(d, field, n, prefix)
```

Optional string-list field with a "&lt;prefix&gt;k" default.

##### BinaryReader.supportsRandomAccess

```matlab
tf = supportsRandomAccess(obj)
```

##### BinaryReader.writeDescriptor

```matlab
file = writeDescriptor(folder, spec)
```

Write a validated recording.json into FOLDER.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `folder` | `(1,1) string` | *(required)* |  |
| `spec` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  spec is a struct with at least data_file, dtype, n_chan, fs;
  optional gain_to_uV (default 1), offset (0), channel_names,
  native_names, channel_numbers, dig_in_names, dig_in_file,
  events, acq_date, name, source. The schema field is added here.
```

</details>

### OpenEphysReader

**Kind:** handle class (inherits `EphysReader`) &nbsp;·&nbsp; **Source:** [pipeline/@OpenEphysReader/OpenEphysReader.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@OpenEphysReader/OpenEphysReader.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Kind` | = `"openephys"` | Constant |  |
| `DefaultNamePattern` | = `"{SubjectID}_{Date:yyyy-MM-dd}_{Time:HH-mm-ss}*"` | Constant | Default Project.NamePattern for GUI-named session folders. |
| `PartFile` | = `"openephys-part.json"` | Constant |  |
| `PartSchema` | = `"openephys-part/1"` | Constant |  |
| `RecordingModes` | = `["concatenate" "separate" "single"]` | Constant |  |
| `SessionFolder` | `(1,1) string` = `""` | SetAccess=private | folder holding the Record Node folder(s) |
| `Node` | `struct` = `struct([])` | SetAccess=private | selected node: id, folder, format |
| `Stream` | `struct` = `struct([])` | SetAccess=private | selected continuous stream (name, Fs, channels, ...) |
| `Parts` | `struct` = `struct([])` | SetAccess=private | selected recordings, in order (see oePartDetails) |
| `PartSelection` | `struct` = `struct([])` | SetAccess=private | part folder: record_node, experiment, recording |
| `Mode` | `(1,1) string` = `"concatenate"` | SetAccess=private |  |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = OpenEphysReader(folder, options)`](#openephysreaderopenephysreader) | EphysReader for Open Ephys GUI sessions. |

#### Public methods

| Method | Description |
| --- | --- |
| [`discoverFiles(obj)`](#openephysreaderdiscoverfiles) | Pick node, stream and recordings; list their files. |
| [`s = eventFingerprint(obj)`](#openephysreadereventfingerprint) | The decoding version and the options that choose the events. |
| [`X = readChunkUV(obj, chunk)`](#openephysreaderreadchunkuv) |  |
| [`data = readData(obj, opts)`](#openephysreaderreaddata) | The whole recording as the universal data struct (EphysReader). |
| [`E = readDigitalEvents(obj, opts)`](#openephysreaderreaddigitalevents) | TTL intervals of every recording, from the event files only. |
| [`X = readWindowUV(obj, sampleOffset, nSamp)`](#openephysreaderreadwindowuv) | Rows [sampleOffset+1 .. sampleOffset+nSamp] in microvolts (headstage channels). |
| [`refreshMetadata(obj)`](#openephysreaderrefreshmetadata) | Channels, rate, per-recording sample counts, TTL lines. |
| [`S = storageFormat(obj)`](#openephysreaderstorageformat) | int16 samples; each headstage channel's bit_volts (uV per unit). |
| [`plan = streamPlan(obj, opts)`](#openephysreaderstreamplan) | Bounded sample windows over all recordings (kind "window"). |
| [`tf = supportsRandomAccess(obj)`](#openephysreadersupportsrandomaccess) |  |

#### Static methods

| Method | Description |
| --- | --- |
| [`nums = channelNumbersFor(names, where)`](#openephysreaderchannelnumbersfor) | "CH13" -&gt; 12, else trailing digits, else position. |
| [`tf = claims(folder)`](#openephysreaderclaims) | True for an Open Ephys session folder or a part folder. |
| [`[aux, auxFs] = decimateHeldAux(aux, Fs)`](#openephysreaderdecimateheldaux) | AUX at Fs/4 when every channel holds each value for 4 rows. |
| [`folders = findRecordingFolders(root, recursive, options, files)`](#openephysreaderfindrecordingfolders) | Session folders (or part folders in "separate" mode). |
| [`g = gapList(parts, Fs)`](#openephysreadergaplist) | The Gaps of a dataset: dropped samples in each recording, a pause between recordings. |
| [`o = modeOptions(options)`](#openephysreadermodeoptions) | The OpenEphys reader options with defaults filled in. |
| [`folders = partFolders(session, options)`](#openephysreaderpartfolders) | The session itself (one recording) or its part folders. |
| [`names = partNames(leaf, parts)`](#openephysreaderpartnames) | Part folder names: the leaf with its GUI timestamp replaced by each start. |
| [`s = partStreams(inv, part)`](#openephysreaderpartstreams) | The streams of one recording: its own (Binary), else the node's. |
| [`s = pickStream(streams, want, session)`](#openephysreaderpickstream) | The named stream, else the one with the most headstage channels. |
| [`[node, inv, stream, parts] = resolve(session, options, selection)`](#openephysreaderresolve) | Node, inventory, stream and (detailed) recordings of a session. |
| [`[session, selection] = sessionOf(folder)`](#openephysreadersessionof) | Session folder of FOLDER ("" if none) and a part folder's selection. |
| [`why = streamDiff(a, b)`](#openephysreaderstreamdiff) | How two streams' layouts differ ("" when they do not). |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `idx = channelsOfType(obj, type)` | private |  |
| `h = continuousHeader(file)` | Hidden, Static | channel, sampleRate, bitVolts, created from a 1024-byte header. |
| `runs = findRuns(at, n, step)` | Hidden, Static | [first last value] runs of indices 1..N where at(i) - STEP*i is constant. |
| `f = formatName(obj)` | private |  |
| `t = fromEpochMs(ms)` | Hidden, Static | Milliseconds since 1970 (UTC) -&gt; local datetime without a time zone. |
| `fmt = nodeFormat(folder)` | Hidden, Static | "binary" \| "legacy" \| "nwb" \| "" for a Record Node folder. |
| `v = npyAt(fid, H, i)` | Hidden, Static | Element I (1-based) of an open 1-D .npy file, as double. |
| `H = npyHeader(file)` | Hidden, Static | Data offset, element type and length of a 1-D .npy file. |
| `iv = oeIntervals(ev, runs, nRows, nLines, where)` | private folder | TTL edges -&gt; [on off] rows (1-based, within one recording) per line. |
| `inv = oeInventory(node)` | private folder | Experiments, recordings and continuous streams of one Record Node. |
| `nodes = oeNodes(session)` | private folder | The Open Ephys Record Nodes of a session folder and their formats. |
| `P = oePartDetails(inv, part, stream, ordinal, eventStream)` | private folder | Sample count, stored-sample runs, start time and files of one recording. |
| `ev = oeReadEvents(format, P, stream)` | private folder | TTL edges of one recording of a stream. |
| `X = oeReadRows(format, P, r0, n, chanIdx)` | private folder | Raw int16 samples of one recording: rows r0..r0+n-1, stream channels CHANIDX. |
| `[fid, nRec] = openContinuous(file)` | Hidden, Static | Open a .continuous file (little-endian headers) and count its whole records. |
| `t = parseCreated(s)` | Hidden, Static | "17-Sep-2026 10:30:5" (GUI 0.6+) or "17-Sep-2026 103005" (0.4/0.5). |
| `t = parseIsoLocal(s)` | Hidden, Static | "2026-09-17T10:30:00-04:00" -&gt; local datetime without a time zone. |
| `X = readScaled(obj, sampleOffset, nSamp, chanIdx)` | private | Rows of the concatenated recording, stream channels CHANIDX, |
| `[sample, recNum, n] = recordHeader(fid, k)` | Hidden, Static | First sample number, recording number and sample count of record K (0-based). |
| `rel = relativeTo(base, files)` | Hidden, Static | FILES relative to BASE (with ".." for a part folder's session files). |
| `n = totalSamples(obj)` | private |  |
| `warnLayout(obj)` | private | One warning per recording boundary (concatenate) and per recording with gaps. |
| `warnOtherTTL(obj)` | private | TTL folders of other streams that are not read, listed once. |

#### Method details

##### OpenEphysReader.OpenEphysReader

```matlab
obj = OpenEphysReader(folder, options)
```

EphysReader for Open Ephys GUI sessions.

Source: [pipeline/@OpenEphysReader/OpenEphysReader.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@OpenEphysReader/OpenEphysReader.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `folder` | `(1,1) string` | `""` |  |
| `options` | `struct` | `struct()` |  |

<details><summary>Help text</summary>

```text
  Reads a session folder written by the Open Ephys GUI (0.6 and later,
  plus the older Open Ephys format) in any of its record engines:

    "openephys-binary"   Binary (the GUI default): Record Node <id>/
                         experiment<E>/recording<R>/structure.oebin,
                         continuous/<stream>/continuous.dat (int16,
                         channel-interleaved) + sample_numbers.npy,
                         events/<stream>/TTL/states + sample_numbers +
                         full_words.npy, sync_messages.txt
    "openephys-legacy"   Open Ephys format: one <proc>_<stream>_<channel>
                         [_<E>].continuous file per channel (1024-byte
                         header, 2070-byte records of 1024 big-endian
                         int16), <proc>_<stream>[_<E>].events (or
                         all_channels[_<E>].events before GUI 0.6),
                         messages[_<E>].events; GUI 0.4/0.5 sessions too
    "openephys-nwb"      NWB 2 (plugin): one experiment<E>.nwb (HDF5) per
                         experiment, recordings appended in /acquisition

  A session folder is the folder the GUI names from the prepend text and
  the start time (e.g. "SUBJ01_2026-09-17_10-30-00", with any appended
  text); it holds one "Record Node <id>" folder per Record Node. The
  default name pattern for such folders is DefaultNamePattern.

  Channels: the headstage channels of one continuous stream are the
  amplifier channels (microvolts = int16 * bit_volts); AUX channels
  (volts) are the accelerometer inputs and ADC channels (volts) the
  board ADC. Channel numbers (the hardware numbers reported with sorted units) are "CH13"
  -> 12, else the name's trailing digits, else the position. Digital
  lines are named TTL1..TTLn (native = custom); name them with
  Signals.LineNames ("TTL4=InTrial").

  Reader options (the pipeline config's Acquisition.OpenEphys section)
    Recordings  "concatenate" (default): every recording of the session
                (all experiments and recordings, in order) is one
                dataset, joined end to end (a warning names the wall-
                clock gap at each boundary);
                "separate": a session with several recordings becomes
                one dataset per recording, each in a part folder inside
                the session folder (openephys-part.json; created by the
                scan) named from the recording's own start time;
                "single": a session must hold one recording (refreshing
                one with more throws OpenEphysReader:MultipleRecordings)
    RecordNode  Record Node id ("" = the only one; the lowest id, with a
                warning, when there are several)
    Stream      continuous stream name ("" = the one with the most
                headstage channels, with a warning when several have them)
    EventStream name of another stream to read the TTL lines from ("" =
                the stream's own; Binary only). Neuropixels data often
                has its TTLs on an NI-DAQ stream, which the default
                does not read - it warns OpenEphysReader:TTLOtherStream
                and lists those TTL folders. A stream is named by its
                folder name ("NI-DAQmx-103.PXIe-6341"), its stream name
                or the part of the folder name after the processor
                ("PXIe-6341"). The events' sample numbers count that
                stream's own clock, so each event is put on the
                continuous stream's through the timestamps.npy of
                both (seconds on the session's synchronized clock;
                both streams must be synchronized in the GUI).
    Every recording of a dataset must have the same channels and rate
    in its own structure.oebin: OpenEphysReader:RecordingsDiffer
    otherwise ("separate" reads each recording on its own).

  Samples are read as stored: a recording's rows are its stored samples
  (dropped samples are not zero-filled; a warning lists the gaps), and
  TTL edges are placed on that row grid. The last record of each
  recording in the Open Ephys format is zero-padded to 1024 samples by
  the GUI; those samples are part of the data. The AUX inputs of the
  Intan Acquisition Board are updated every 4 samples; when every AUX
  channel holds its value for 4 samples readData returns them at Fs/4.

  See also EphysReader, IntanReader, BinaryReader, EphysDataset.
```

</details>

##### OpenEphysReader.channelNumbersFor

```matlab
nums = channelNumbersFor(names, where)
```

"CH13" -&gt; 12, else trailing digits, else position.

##### OpenEphysReader.claims

```matlab
tf = claims(folder)
```

True for an Open Ephys session folder or a part folder.

##### OpenEphysReader.decimateHeldAux

```matlab
[aux, auxFs] = decimateHeldAux(aux, Fs)
```

AUX at Fs/4 when every channel holds each value for 4 rows.

<details><summary>Help text</summary>

```text
  The Acquisition Board updates its AUX inputs every 4 samples.
  The hold is tested on the first 10 s for each phase 0..3 (a
  constant channel passes); when found, the held values are
  returned at Fs/4 (lossless), else AUX stays at Fs.
```

</details>

##### OpenEphysReader.discoverFiles

```matlab
discoverFiles(obj)
```

Pick node, stream and recordings; list their files.

##### OpenEphysReader.eventFingerprint

```matlab
s = eventFingerprint(obj)
```

The decoding version and the options that choose the events.

<details><summary>Help text</summary>

```text
  Which Record Node, stream and event stream are read decides the
  events, and they are not in Files.
```

</details>

##### OpenEphysReader.findRecordingFolders

```matlab
folders = findRecordingFolders(root, recursive, options, files)
```

Session folders (or part folders in "separate" mode).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `root` | `(1,1) string` | *(required)* |  |
| `recursive` | `(1,1) logical` | `true` |  |
| `options` | `struct` | `struct()` |  |
| `files` | `struct` | `listTree(root, recursive)` |  |

<details><summary>Help text</summary>

```text
  Sessions are found by their data files (structure.oebin,
  *.continuous, experiment*.nwb) inside a "Record Node" folder.
  In "separate" mode a session with several recordings is
  replaced by its part folders, which are created as needed.
  FILES is listTree(ROOT, RECURSIVE), when the caller has it.
```

</details>

##### OpenEphysReader.gapList

```matlab
g = gapList(parts, Fs)
```

The Gaps of a dataset: dropped samples in each recording, a pause between recordings.

<details><summary>Help text</summary>

```text
  One element (file, row, samples) per run break inside a
  recording (row: the first stored row after it; samples: the
  sample numbers missing) and, for each recording after the
  first, the wall-clock time between the end of the one before
  and its start, in samples (row: its first row).
```

</details>

##### OpenEphysReader.modeOptions

```matlab
o = modeOptions(options)
```

The OpenEphys reader options with defaults filled in.

##### OpenEphysReader.partFolders

```matlab
folders = partFolders(session, options)
```

The session itself (one recording) or its part folders.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `session` | `(1,1) string` | *(required)* |  |
| `options` | `struct` | `struct()` |  |

<details><summary>Help text</summary>

```text
  Creates <session>/<part name>/openephys-part.json for every
  recording of a multi-recording session, named from the
  session leaf with its GUI timestamp replaced by the
  recording's own start time (see partName).
```

</details>

##### OpenEphysReader.partNames

```matlab
names = partNames(leaf, parts)
```

Part folder names: the leaf with its GUI timestamp replaced by each start.

<details><summary>Help text</summary>

```text
  "SUBJ01_2026-09-17_10-30-00_x" -> "SUBJ01_2026-09-17_10-47-12_x";
  without a GUI timestamp (or start time) "<leaf>_exp<E>_rec<R>";
  a same-second clash appends "_rec<R>".
```

</details>

##### OpenEphysReader.partStreams

```matlab
s = partStreams(inv, part)
```

The streams of one recording: its own (Binary), else the node's.

##### OpenEphysReader.pickStream

```matlab
s = pickStream(streams, want, session)
```

The named stream, else the one with the most headstage channels.

##### OpenEphysReader.readChunkUV

```matlab
X = readChunkUV(obj, chunk)
```

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `chunk` | `(1,1) struct` | *(required)* |  |

##### OpenEphysReader.readData

```matlab
data = readData(obj, opts)
```

The whole recording as the universal data struct (EphysReader).

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Files` | `(1,:) string` | `string.empty(1,0)` | #ok&lt;INUSA&gt; |
| `KeepChannels` | `(1,:) double` | `[]` | `mustBeInteger, mustBePositive` |
| `IncludeADC` | `(1,1) logical` | `false` |  |
| `IncludeAux` | `(1,1) logical` | `false` |  |
| `Concatenate` | `(1,1) logical` | `true` |  |
| `ProgressFcn` |  | `[]` |  |
| `Precision` | `(1,1) string` | `"double"` | `mustBeMember(opts.Precision, ["double", "single"])` |

##### OpenEphysReader.readDigitalEvents

```matlab
E = readDigitalEvents(obj, opts)
```

TTL intervals of every recording, from the event files only.

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  Each recording's edges become [on off] rows on its own stored-
  sample grid, then shift by the rows of the recordings before
  it. A line high across a recording boundary is split there
  (with a warning).
```

</details>

##### OpenEphysReader.readWindowUV

```matlab
X = readWindowUV(obj, sampleOffset, nSamp)
```

Rows [sampleOffset+1 .. sampleOffset+nSamp] in microvolts (headstage channels).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sampleOffset` | `(1,1) double` | *(required)* | `mustBeInteger, mustBeNonnegative` |
| `nSamp` | `(1,1) double` | *(required)* | `mustBeInteger, mustBeNonnegative` |

##### OpenEphysReader.refreshMetadata

```matlab
refreshMetadata(obj)
```

Channels, rate, per-recording sample counts, TTL lines.

##### OpenEphysReader.resolve

```matlab
[node, inv, stream, parts] = resolve(session, options, selection)
```

Node, inventory, stream and (detailed) recordings of a session.

##### OpenEphysReader.sessionOf

```matlab
[session, selection] = sessionOf(folder)
```

Session folder of FOLDER ("" if none) and a part folder's selection.

##### OpenEphysReader.storageFormat

```matlab
S = storageFormat(obj)
```

int16 samples; each headstage channel's bit_volts (uV per unit).

##### OpenEphysReader.streamDiff

```matlab
why = streamDiff(a, b)
```

How two streams' layouts differ ("" when they do not).

##### OpenEphysReader.streamPlan

```matlab
plan = streamPlan(obj, opts)
```

Bounded sample windows over all recordings (kind "window").

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Files` | `(1,:) string` | `string.empty(1,0)` | #ok&lt;INUSA&gt; |
| `MaxChunkSamples` | `(1,1) double` | `NaN` |  |

##### OpenEphysReader.supportsRandomAccess

```matlab
tf = supportsRandomAccess(obj)
```

### TDTReader

**Kind:** handle class (inherits `EphysReader`) &nbsp;·&nbsp; **Source:** [pipeline/@TDTReader/TDTReader.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@TDTReader/TDTReader.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Kind` | = `"tdt"` | Constant |  |
| `DefaultNamePattern` | = `"{SubjectID}-{Date:yyMMdd}-{Time:HHmmss}"` | Constant | Default Project.NamePattern for Synapse block names ("Subject-yymmdd-hhmmss"). |
| `TsqFile` | `(1,1) string` = `""` | SetAccess=private | the block's .tsq ("" for a SEV-only block) |
| `TevFile` | `(1,1) string` = `""` | SetAccess=private | the block's .tev |
| `TbkFile` | `(1,1) string` = `""` | SetAccess=private | the block's .Tbk ("" when absent) |
| `StartTime` | `(1,1) double` = `NaN` | SetAccess=private | block start, seconds since 1970 (UTC) |
| `StopTime` | `(1,1) double` = `NaN` | SetAccess=private | block stop (NaN: no stop mark) |
| `Streams` | `struct` = `struct([])` | SetAccess=private | every readable stream (name, fs, fmt, storage "tev" or "sev", chans, nSamples, t0) |
| `Stream` | `struct` = `struct([])` | SetAccess=private | the stream read as the amplifier channels |
| `StreamStart` | `(1,1) double` = `0` | SetAccess=private | seconds from the block start of the first row |
| `Gain` | `(1,1) double` = `NaN` | SetAccess=private | microvolts per stored unit |
| `Epocs` | `struct` = `struct([])` | SetAccess=private | epoc stores as TDT's readers return them (see readEpocs) |
| `Scan` | = `[]` | Access=private | tdtScanTsq result |
| `Notes` | = `struct([])` | Access=private | .Tbk store notes |
| `SevFiles` | = `struct([])` | Access=private | tdtSevFiles result |
| `Offsets` | = `[]` | Access=private | TEV chunk offsets of the selected stream (lazy) |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = TDTReader(folder, options)`](#tdtreadertdtreader) | EphysReader for TDT Synapse (and OpenEx) blocks. |

#### Public methods

| Method | Description |
| --- | --- |
| [`discoverFiles(obj)`](#tdtreaderdiscoverfiles) | The block's files (TSQ, TEV, Tbk, SEV) and its start time. |
| [`T = epocTrials(obj, trialStore)`](#tdtreaderepoctrials) | Trials from the epocs: one per epoc of TRIALSTORE, with parameters. |
| [`X = readChunkUV(obj, chunk)`](#tdtreaderreadchunkuv) |  |
| [`data = readData(obj, opts)`](#tdtreaderreaddata) | The whole recording as the universal data struct (EphysReader). |
| [`E = readDigitalEvents(obj, opts)`](#tdtreaderreaddigitalevents) | The epoc stores as [on off] intervals, from the TSQ only. |
| [`E = readEpocs(obj)`](#tdtreaderreadepocs) | The epoc stores as TDT's readers return them, with their intervals. |
| [`X = readWindowUV(obj, sampleOffset, nSamp)`](#tdtreaderreadwindowuv) | Rows [sampleOffset+1 .. sampleOffset+nSamp] in microvolts. |
| [`refreshMetadata(obj)`](#tdtreaderrefreshmetadata) | Stores, the amplifier stream, its channels and samples, the epocs. |
| [`row = rowAtOrAfter(obj, t)`](#tdtreaderrowatorafter) | First stream row (1-based) at or after block time T (s). |
| [`S = storageFormat(obj)`](#tdtreaderstorageformat) | The stream's stored format and Gain (uV per stored unit). |
| [`plan = streamPlan(obj, opts)`](#tdtreaderstreamplan) | Bounded sample windows over the stream (kind "window"). |
| [`tf = supportsRandomAccess(obj)`](#tdtreadersupportsrandomaccess) |  |

#### Static methods

| Method | Description |
| --- | --- |
| [`tf = claims(folder)`](#tdtreaderclaims) | True for a folder with one TSQ file, or with SEV files and no TSQ. |
| [`folders = findRecordingFolders(root, recursive, options, files)`](#tdtreaderfindrecordingfolders) | Block folders: the folders holding a .tsq or .sev file. |
| [`o = tdtOptions(options)`](#tdtreadertdtoptions) | The TDT reader options (Acquisition.TDT) with defaults filled in. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `[tsq, sev] = blockFiles(folder)` | Hidden, Static | The folder's .tsq and .sev files (full paths; "._" forks skipped). |
| `[cs, npts] = chunkStarts(obj)` | private | Start time of each stored chunk (s from the block start) and its length. |
| `keep = enabledStores(obj)` | private | False for the TSQ stores the .Tbk marks disabled (Enabled = 2). |
| `R = epocRows(obj, e)` | private | [n x 2] first / last rows of each epoc; NaN rows when outside the stream. |
| `[fmt, itemSize] = formatOf(dform)` | Hidden, Static | MATLAB class and bytes of a TDT data format code. |
| `t = fromPosix(sec)` | Hidden, Static | Seconds since 1970 (UTC) -&gt; local datetime without a time zone. |
| `g = gainFor(s, gain, folder)` | Hidden, Static | Microvolts per stored unit. |
| `S = inventory(obj)` | private | Every readable stream store (TEV from the TSQ, SEV from the files). |
| `s = pickStream(streams, want, folder)` | Hidden, Static | The named stream, else the most channels, then the highest rate. |
| `X = readRows(obj, sampleOffset, nSamp, keep)` | private | Rows of the amplifier stream, channels KEEP (positions), in microvolts. |
| `S = scanCached(tsq)` | Hidden, Static | tdtScanTsq, reused while the file is unchanged (last 4 blocks). |
| `s = sevStream(obj, F)` | private | A SEV stream store from its files. |
| `s = streamProto()` | Hidden, Static |  |
| `[E, msgs] = tdtEpocs(S, notes, keep)` | private folder | A block's epoc stores as TDTbin2mat returns them. |
| `notes = tdtParseTbk(tbkPath)` | private folder | Store notes of a TDT block's .Tbk file. |
| `X = tdtReadSev(files, counts, fmt, itemSize, rowOffset, nRows)` | private folder | Rows of a SEV-stored stream, as stored (double). |
| `X = tdtReadTev(tevPath, O, npts, fmt, itemSize, rowOffset, nRows, cols)` | private folder | Rows of a TEV-stored stream, as stored (double). |
| `S = tdtScanTsq(tsqPath)` | private folder | One pass over a TDT block's TSQ file: stores, epocs, stream chunks. |
| `F = tdtSevFiles(folder)` | private folder | The SEV files of a TDT block folder and their 40-byte headers. |
| `O = tdtStreamOffsets(tsqPath, code, chans, counts)` | private folder | TEV byte offsets of one stream store's chunks. |
| `v = tdtValueAtOnsets(t, onset, offset, value, tol)` | private folder | The value an epoc store holds at each time T. |
| `s = tevStream(obj, k)` | private | A TEV stream store from the scan. |
| `t = tsqStartTime(tsq)` | Hidden, Static | Block start (s since 1970) from the start mark; NaN if absent. |
| `warnScan(obj)` | private |  |

#### Method details

##### TDTReader.TDTReader

```matlab
obj = TDTReader(folder, options)
```

EphysReader for TDT Synapse (and OpenEx) blocks.

Source: [pipeline/@TDTReader/TDTReader.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@TDTReader/TDTReader.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `folder` | `(1,1) string` | `""` |  |
| `options` | `struct` | `struct()` |  |

<details><summary>Help text</summary>

```text
  Reads a block folder of a TDT tank, as Synapse writes it:

    <name>.tsq    40-byte event headers, in time order: the block start
                  and stop marks and one header per stream chunk, snippet,
                  epoc event or scalar
    <name>.tev    the stream chunks' samples (and snippet waveforms)
    <name>.Tbk    store notes (enabled, head name, sampling rate, ...)
    *.sev         one file per channel of a stream stored with Discrete
                  Files (Synapse) / Unique Channel Files (OpenEx) or by an
                  RS4: 40-byte header, then the samples; long recordings
                  split by hour ("-1h", "-2h", ...)

  The files are read directly (no TDT SDK); the parsing follows TDT's
  own readers (TDTbin2mat / SEV2mat, tdt.read_block), and the epocs come
  out as they return them.

  The block folder is the dataset. The default name pattern for
  Synapse's block names ("Subject-yymmdd-hhmmss") is DefaultNamePattern.

  Amplifier channels: the channels of one stream store. With
  Acquisition.TDT.Stream = "" (default) the stream with the most
  channels is read, the one with the highest rate among those
  (TDTReader:SeveralStreams warns when more than one stream has that
  many channels). Channels are named "Ch<k>" from the store's channel
  number k; ChannelNumbers are k-1. Microvolts = stored value *
  Acquisition.TDT.GainToMicrovolts; NaN (default) means 1e6 for
  float32 / float64 streams (TDT stores them in volts) and is required
  for integer formats (TDTReader:NeedGain). A stream stored in the TEV
  file is read chunk by chunk (TDT's chunk index from the TSQ); a SEV
  stream file by file. Rows are the stored samples; the first is at
  StreamStart seconds from the block start (the first chunk's time,
  or the RS4 log's start sample; 0 otherwise).

  Epocs: every epoc store is one line of the events struct, named by
  the store (native = custom; name them with Signals.LineNames,
  "PC0_=InTrial"). Each epoc [onset offset] becomes the rows it
  covers on the stream's sample grid: the first row at or after the
  onset to the last row before the offset (t = row/Fs, as every
  reader's events); an Inf offset (an onset-only store's last epoc, or
  a strobe still high at the stop) runs to the last row; an epoc
  shorter than one sample keeps one row; an epoc that starts after the
  last row (or ends before the first) is left out. readEpocs returns
  the epocs as TDT's readers do (seconds from the block start, strobe
  values) with each one's interval on the recording clock.

  Reader options (the pipeline config's Acquisition.TDT section)
    Stream            stream store name ("" = automatic, see above)
    GainToMicrovolts  microvolts per stored unit (NaN = 1e6 for float
                      streams, required for integer streams)

  Not read: snippet stores (TDT's online sorting), scalar stores,
  Notes.txt, the RS4 "rawpacked" format. TSQ stores the .Tbk marks
  disabled (Enabled = 2) are skipped, as TDT's readers skip them.

  See also EphysReader, OpenEphysReader, EphysDataset.
```

</details>

##### TDTReader.claims

```matlab
tf = claims(folder)
```

True for a folder with one TSQ file, or with SEV files and no TSQ.

##### TDTReader.discoverFiles

```matlab
discoverFiles(obj)
```

The block's files (TSQ, TEV, Tbk, SEV) and its start time.

##### TDTReader.epocTrials

```matlab
T = epocTrials(obj, trialStore)
```

Trials from the epocs: one per epoc of TRIALSTORE, with parameters.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `trialStore` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  T = r.epocTrials(STORE) takes each epoc of the store STORE that
  lies on the stream (the epocs of its event line, in order) as
  one trial and returns a struct:
    store      STORE
    index      [n x 1] which of the store's epocs (readEpocs order)
    onset / offset / value   [n x 1] those epocs (s from the block
               start; value = the store's strobe value)
    params     struct array, one per other epoc store except
               "Tick" (Synapse's 1 s clock), in store order: name,
               value [n x 1] = the value that store holds at each
               trial's onset: the epoc active then, where one that
               starts up to one sample after the trial still counts
               and the latest onset wins; NaN when none (see
               tdtValueAtOnsets)
  Errors with TDTReader:NoEpocStore when STORE is not an epoc store.
```

</details>

##### TDTReader.findRecordingFolders

```matlab
folders = findRecordingFolders(root, recursive, options, files)
```

Block folders: the folders holding a .tsq or .sev file.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `root` | `(1,1) string` | *(required)* | #ok&lt;INUSA&gt; |
| `recursive` | `(1,1) logical` | `true` | #ok&lt;INUSA&gt; |
| `options` | `struct` | `struct()` | #ok&lt;INUSA&gt; |
| `files` | `struct` | `listTree(root, recursive)` |  |

<details><summary>Help text</summary>

```text
  FILES is listTree(ROOT, RECURSIVE), when the caller has it.
```

</details>

##### TDTReader.readChunkUV

```matlab
X = readChunkUV(obj, chunk)
```

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `chunk` | `(1,1) struct` | *(required)* |  |

##### TDTReader.readData

```matlab
data = readData(obj, opts)
```

The whole recording as the universal data struct (EphysReader).

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Files` | `(1,:) string` | `string.empty(1,0)` | #ok&lt;INUSA&gt; |
| `KeepChannels` | `(1,:) double` | `[]` | `mustBeInteger, mustBePositive` |
| `IncludeADC` | `(1,1) logical` | `false` | #ok&lt;INUSA&gt; |
| `IncludeAux` | `(1,1) logical` | `false` | #ok&lt;INUSA&gt; |
| `Concatenate` | `(1,1) logical` | `true` |  |
| `ProgressFcn` |  | `[]` |  |
| `Precision` | `(1,1) string` | `"double"` | `mustBeMember(opts.Precision, ["double", "single"])` |

<details><summary>Help text</summary>

```text
  IncludeADC / IncludeAux return [] (a TDT block has no board
  ADC or accelerometer channels of the amplifier stream).
```

</details>

##### TDTReader.readDigitalEvents

```matlab
E = readDigitalEvents(obj, opts)
```

The epoc stores as [on off] intervals, from the TSQ only.

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  One line per epoc store (native name = store name); rows as
  described in the class help, t = row/Fs.
```

</details>

##### TDTReader.readEpocs

```matlab
E = readEpocs(obj)
```

The epoc stores as TDT's readers return them, with their intervals.

<details><summary>Help text</summary>

```text
  E = r.readEpocs() returns a struct array, one element per epoc
  store: name, buddy (its offset store), onset / offset (s from
  the block start, rounded to TDT's 195312.5 Hz tick; Inf as
  TDTbin2mat has it), value (the strobe values), icon (iCon
  rule applied: value-3 events are onsets, value-4 events
  offsets), and interval, [n x 2] [t_on t_off] seconds on the
  recording clock (t = row/Fs, the events' values; NaN rows
  for epocs outside the stream, which the events leave out).
```

</details>

##### TDTReader.readWindowUV

```matlab
X = readWindowUV(obj, sampleOffset, nSamp)
```

Rows [sampleOffset+1 .. sampleOffset+nSamp] in microvolts.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sampleOffset` | `(1,1) double` | *(required)* | `mustBeInteger, mustBeNonnegative` |
| `nSamp` | `(1,1) double` | *(required)* | `mustBeInteger, mustBeNonnegative` |

##### TDTReader.refreshMetadata

```matlab
refreshMetadata(obj)
```

Stores, the amplifier stream, its channels and samples, the epocs.

##### TDTReader.rowAtOrAfter

```matlab
row = rowAtOrAfter(obj, t)
```

First stream row (1-based) at or after block time T (s).

<details><summary>Help text</summary>

```text
  Row r of a chunk starting at time c holds the sample at
  c + (j-1)/Fs; a time inside a gap between chunks goes to the
  next stored row; a time before the first row gives 1 and one
  after the last row nSamples + 1. The fraction of a sample is
  rounded to 1e-9 first, as TDT's time2sample does.
```

</details>

##### TDTReader.storageFormat

```matlab
S = storageFormat(obj)
```

The stream's stored format and Gain (uV per stored unit).

##### TDTReader.streamPlan

```matlab
plan = streamPlan(obj, opts)
```

Bounded sample windows over the stream (kind "window").

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Files` | `(1,:) string` | `string.empty(1,0)` | #ok&lt;INUSA&gt; |
| `MaxChunkSamples` | `(1,1) double` | `NaN` |  |

##### TDTReader.supportsRandomAccess

```matlab
tf = supportsRandomAccess(obj)
```

##### TDTReader.tdtOptions

```matlab
o = tdtOptions(options)
```

The TDT reader options (Acquisition.TDT) with defaults filled in.
