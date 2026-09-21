`EphysReader` is the abstract contract between an acquisition system and the pipeline. Everything above the raw-data layer — artifacts, spike detection, derived signals, sorting, manifests, exports, the GUI — talks to an `EphysDataset`, and the dataset talks to a reader. Three readers ship with the pipeline: [`IntanReader`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@IntanReader/IntanReader.m) for Intan RHD2000 recordings in all three layouts, [`BinaryReader`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@BinaryReader/BinaryReader.m) for the universal `recording.json` + flat binary format, and [`OpenEphysReader`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@OpenEphysReader/OpenEphysReader.m) for Open Ephys GUI sessions (Binary, Open Ephys and NWB formats).

For converting a recording to the universal format see [Custom recording formats](Custom-Recording-Formats); for writing a reader class see [Extending the pipeline](Extending-the-Pipeline); for the reader options see [Pipeline configs](Pipeline-Configs#reader-options-acquisition).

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
| `ChannelNumbers` | `refreshMetadata` | `1 x nChan` 0-based hardware numbers: the values a probe `chanMap` refers to (see [Channel numbers](#channel-numbers)) |
| `DigInNames`, `DigInNativeNames` | `refreshMetadata` | aligned custom / native digital-line names; the custom name equals the native one when the format has none |
| `Duration` | `refreshMetadata` | seconds |
| `PerFile` | `refreshMetadata` | per-file summary struct array |

`PerFile` must carry at least `name` and `numAmplifierSamples`; `EphysDataset.NumSamples` is `sum([PerFile.numAmplifierSamples])`. All three built-in readers fill the fuller Intan-shaped summary (`name`, `bytesPerBlock`, `numDataBlocks`, `numAmplifierSamples`, `recordTime`, `numAmplifierChannels`, `numBoardDigIn`, `headerBytes`, `datenum`, `partialBlock`, `dataPresent`), which is what the GUI tables display; fields a format has no value for are `NaN`.

`Kind` is an abstract constant: a short reader id (`"intan"`, `"binary"`, `"openephys"`) written into the dataset manifest and keyed into the digital-events cache.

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
| `tf = claims(folder)` | true when this reader recognises `folder`. Called on every candidate folder, so it must be cheap and must not read data |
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
| `E = readDigitalEvents(obj, ProgressFcn=)` | reads the recording through `readData(KeepChannels=1, Precision="single", ProgressFcn=...)` and returns `events` (native-keyed, as in `readData`), `Fs`, `nSamples`, `digInNames`, `digInNativeNames`. Override when the digital lines can be decoded without the amplifier |
| `spec = siRecordingSpec(obj)` | `reader` (the `Kind`), `folder`, `files`, `recording_format`, `channel_numbers`; runs `refreshMetadata` first when the metadata is missing |
| `m = metadataStruct(obj)` | generic: the header metadata (including `ChannelNumbers` and `DigInNativeNames`) as one struct |

Static helpers every reader can use:

| Helper | Does |
| --- | --- |
| `EphysReader.highSegments(x, Fs)` | a logical line to `[k x 2]` `[t_on t_off]` seconds using `t = row/Fs`, the convention every reader's digital events follow |
| `EphysReader.eventKey(name)` | the `events` field name of a line name (`matlab.lang.makeValidName`) |
| `EphysReader.trailingNumbers(names)` | the trailing digits of each name as a number, `NaN` when there are none |
| `EphysReader.checkChannelNumbers(nums, where)` | `nums` when they are unique whole numbers ≥ 0, else `0..n-1` with an `EphysReader:ChannelNumbersNotUnique` warning naming `where` |
| `EphysReader.readerOptions(options, key)` | a reader's sub-struct of the reader options (`options.(key)`), or `struct()` when absent |

A reader's constructor must accept `(folder, options)` **and** `""` (returning an empty object), because `EphysReader.forFolder` calls `feval(className, folder, options)` and because MATLAB needs a no-argument default for arrays. Store `options` in `obj.Options`.

### Reader options

Readers are built as `Reader(folder, options)`, where `options` is the pipeline config's `Acquisition` section (pushed to every dataset as `EphysDataset.ReaderOptions`). Each reader reads its own sub-struct through `EphysReader.readerOptions(options, key)` and ignores the rest. Intan and universal-binary recordings take none; `OpenEphysReader` reads `options.OpenEphys` (see [OpenEphysReader](#openephysreader)).

| Field | Default | Meaning |
| --- | --- | --- |
| `Acquisition.OpenEphys.Recordings` | `"concatenate"` | `"concatenate"` \| `"separate"` \| `"single"`: what a dataset is when a session holds several recordings |
| `Acquisition.OpenEphys.RecordNode` | `""` | Record Node id (`""` = the only one; the lowest id, with a warning, when there are several) |
| `Acquisition.OpenEphys.Stream` | `""` | continuous stream name (`""` = the one with the most headstage channels) |

`EphysPipelineConfig.validate` rejects an unknown `Recordings` value and a `RecordNode` that is not blank or all digits.

### Channel numbers

`ChannelNumbers` holds the 0-based hardware number of each amplifier channel. They must be unique; a reader that cannot make them unique numbers the channels by position (`0..n-1`) through `checkChannelNumbers`, which warns `EphysReader:ChannelNumbersNotUnique`.

| Reader | Numbers from |
| --- | --- |
| `IntanReader` | the trailing digits of the native name (`A-012` → 12). A multi-port recording repeats numbers (`A-000`, `B-000`), so it falls back to positions |
| `BinaryReader` | the descriptor's `channel_numbers`, else `0..n_chan-1` |
| `OpenEphysReader` | `CH13` → 12, else the name's trailing digits, else the position |

`siRecordingSpec` passes them as `channel_numbers`, and `run_si_ks4.py` renames the SpikeInterface channels to them, so a probe maps by number and a site whose channel is not in the recording (disabled at acquisition) is dropped. `readPhyUnits` uses them to map sorted units back to channels.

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
| `fileSampleCounts` | per-file (per-recording for Open Ephys) amplifier sample counts |
| `units` | `"microvolts"` |
| `source` | `struct('Folder', ..., 'Name', ...)` |

A reader always keys `events` by the native names (`DIGITAL_IN_04`, `TTL4`, or the line names of `recording.json`). `EphysDataset.readData` and `EphysDataset.digitalEvents` then rename the lines through `EphysDataset.relabelEvents`: `LabelField` (`"custom"` | `"native"`) picks each line's default name and `LineNames` (`"native=name"` entries, e.g. `"TTL4=InTrial"`) overrides it; both default to the dataset's `TrialConfig`, which the pipeline fills from `Signals.LabelField` / `Signals.LineNames`. See [Pipeline configs](Pipeline-Configs#naming-digital-lines).

Event times are one sample later than amplifier times: `t = row/Fs` for events, `t = (row-1)/Fs` for `t` and for spike times. This is deliberate and shared by every reader.

## The registry

| Call | Does |
| --- | --- |
| `EphysReader.readerClasses()` | `["IntanReader", "BinaryReader", "OpenEphysReader", <registered>]` — built-ins first |
| `EphysReader.register("MyReader")` | append a class to the registry; errors `EphysReader:NoSuchClass` when no such class is on the path |
| `EphysReader.forFolder(folder, Options=)` | the first class whose `claims` returns true, constructed as `Reader(folder, Options)` and with `discoverFiles` already called; `[]` when none claims it |
| `EphysReader.findAllRecordingFolders(root, recursive, Options=)` | stable union of every reader's `findRecordingFolders(root, recursive, Options)` |

`register` stores the class name in a **private persistent variable**, so the registry lives only as long as the MATLAB session and is not saved anywhere. Register a custom reader again in every session (and in any batch run) before scanning.

Built-ins are asked first, so a registered reader cannot take over a folder that `IntanReader`, `BinaryReader` or `OpenEphysReader` already claims. `forFolder` and `findAllRecordingFolders` catch any exception a reader throws, turn it into an `EphysReader:ReaderFailed` warning, and carry on with the next class — a broken reader degrades discovery rather than stopping it.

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
| `refreshMetadata` | `Reader.refreshMetadata`, then copies `Fs`, `NumChannels`, `ChannelNames`, `NativeNames`, `ChannelNumbers`, `DigInNames`, `DigInNativeNames`, `Duration`, `PerFile`, `Files`, `NumFiles`, `AcqDate` |
| `streamPlan`, `readChunkUV`, `readWindowUV`, `supportsRandomAccess` | the same reader methods |
| `readData` | `Reader.readData`, then `relabelEvents(LabelField, LineNames)` and overwrites `data.source` with the dataset's `Folder` / `Name` |
| `digitalEvents` | `Reader.readDigitalEvents(ProgressFcn=...)`, cached native-keyed as `<outputFolder>/<Name>_events.mat` (fingerprint: reader `Kind`, `Files`, `NumSamples`), then `relabelEvents` — renaming a line never re-reads the recording |
| `EphysDataset.detectFormat(folder, ReaderOptions=)` | `EphysReader.forFolder(folder, Options=...).RecordingFormat`, or `"unknown"` |

`ds.Reader` is `SetAccess = protected` and is `[]` when no registered reader claims the folder; the dataset then reports `RecordingFormat = "unknown"` and no files. Methods that need raw data call `requireReader(what)` first, which re-runs discovery once and then errors `EphysDataset:NoReader`. Pipeline steps only ever test `RecordingFormat == "unknown"`. Setting `ds.ReaderOptions` to a different value drops the reader, so the next access rebuilds it with the new options (call `refreshMetadata` for fresh metadata).

Several consumers use the registry directly, with the config's `Acquisition` section as `Options`: `EphysProject.discover` and `DatasetTracker.findRecordings` call `EphysReader.findAllRecordingFolders`, and `findCopySessions` calls `forFolder` for header durations (always in `"concatenate"` mode, because an Open Ephys session is copied whole). A folder counts as a recording for the project, the tracker and the GUI exactly when some reader claims it — so for Open Ephys the recording mode decides which folders are datasets, and changing it needs a rescan. The dataset manifest records `reader` as the reader's `Kind`; nothing reads it back.

Because a dataset handle (including its reader) is serialized to parallel-pool workers, reader state that must not travel belongs in `Transient` properties. `IntanReader` keeps its cached split layout that way.

## IntanReader

Handles the three RHD2000 layouts. The header parser (`IntanReader.parseIntanHeader`, a public static), the split-layout resolver (`splitLayout`) and the window readers all live in the class folder; nothing above `EphysDataset` touches them. `Kind` is `"intan"`; the constructor accepts reader options and ignores them.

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

For traditional recordings the amplifier channel count is taken from the first file and a later disagreement is a hard error (`IntanReader:refreshMetadata:ChannelMismatch`) — a flat int16 `.bin` cannot represent a mid-dataset channel change. A truncated trailing data block warns (`:PartialBlock`) and is not counted. The digital-input line count also follows the first file; extra lines in later files are ignored.

`ChannelNumbers` come from `IntanReader.channelNumbersFor(nativeNames, where)`: the trailing digits of each native name, or positions (with `EphysReader:ChannelNumbersNotUnique`) when several ports repeat them. `DigInNames` are the custom line names from the header and `DigInNativeNames` the native ones.

### Scaling to microvolts

| Layout | Conversion |
| --- | --- |
| traditional | µV = 0.195 × (uint16 − 32768) — offset binary |
| split (`*.dat`) | µV = 0.195 × int16 — already centred, **no** 32768 offset |

### Auxiliary, board ADC and digital inputs

| Signal | traditional | one-file-per-signal | one-file-per-channel |
| --- | --- | --- | --- |
| digital in | from the `*.rhd` blocks | `digitalin.dat` (uint16, bit `native_order` per line) | `board-DIN-<order, 2 digits>.dat`, and only when **all** of them exist; otherwise no events |
| board ADC (`IncludeADC`) | from the blocks | `analogin.dat` (uint16) | `[]` |
| aux input (`IncludeAux`) | from the blocks, at `aux_input_sample_rate` | `auxiliary.dat` (uint16) | `[]` |

Volt conversions are the same for the embedded blocks and for `analogin.dat` / `auxiliary.dat`: board mode 1 gives `152.59e-6 × (raw − 32768)`, board mode 13 gives `312.5e-6 × (raw − 32768)`, any other mode gives `50.354e-6 × raw`; aux is `37.4e-6 × raw` volts.

The aux rate is inferred rather than assumed: RHX writes `auxiliary.dat` at the full amplifier rate (each value held for four samples) while older writers use `Fs/4`, so `auxFs` is `Fs` when the aux sample count is within 4 of the amplifier count and `Fs/4` otherwise.

Events are keyed by the native line names on every layout.

### Streaming and random access

`streamPlan` emits one `"rhd"` chunk per file for traditional recordings — the long-standing one-file-in-memory invariant — and `"split"` sample windows otherwise. `MaxChunkSamples` caps the window; the default is about 250 MB of double (`floor(2.5e8 / (nChan * 8))` samples) but never less than one second. `opts.Files` selects and orders the files for traditional recordings only.

`supportsRandomAccess` is true for the two split layouts, where `readWindowUV` seeks into the flat `.dat` file(s). Traditional `*.rhd` folders have no random access: the whole file is the unit. A short final window returns only the rows actually present; for one-file-per-channel reads the result is trimmed to the shortest channel.

`readData` forwards split recordings to `readSplitAll`, which returns the identical struct. Two differences are worth knowing:

- `Precision="single"` halves peak memory only for traditional files, which are cast as each file is read. The split path reads double and casts afterwards.
- `Concatenate=false` returns cell arrays and `t = []`. Only the traditional path also leaves `events` empty; the split path still fills them.

`IntanReader` does not override `readDigitalEvents` or `siRecordingSpec`: digital events go through `readData(KeepChannels=1)`, and the spec is the base one (`reader = "intan"`).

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
| `channel_numbers` | no | 0-based hardware numbers (probe `chanMap` values), one per channel; default `0..n_chan-1`. A wrong count errors `BinaryReader:BadDescriptor`; duplicates fall back to positions with `EphysReader:ChannelNumbersNotUnique` |
| `dig_in_names` | no | digital-line names; empty by default |
| `dig_in_file` | no | one `uint16` per sample, bit *k* is line *k* |
| `events` | no | `{"InTrial": [[t_on, t_off], ...]}` in seconds |
| `acq_date` | no | parsed as `yyyy-MM-dd HH:mm:ss`; falls back to the data file's timestamp |
| `source` | no | free-form provenance, not interpreted |

| `dtype` | Aliases | Bytes per sample |
| --- | --- | --- |
| `int16` | | 2 |
| `uint16` | | 2 |
| `int32` | | 4 |
| `uint32` | | 4 |
| `single` | `float32` | 4 |
| `double` | `float64` | 8 |

Anything else errors `BinaryReader:BadDtype`. `BinaryReader.precisionFor(dtype)` returns the `fread` precision and the byte width.

`Files` is `["recording.json", <data_file>]` but `NumFiles` is `1`: one recording, one data unit. Consumers that count files (the tracker's `Bytes`, the GUI tables) see both names.

### Digital inputs

`dig_in_file` takes precedence over `events`. When it is named but missing, the reader warns `BinaryReader:NoDigInFile` and falls through to `events`.

- From `dig_in_file`: each sample's `uint16` is masked bit by bit, line *k* from bit *k − 1*, named in order by `dig_in_names`. Without `dig_in_names` the line count is derived from the largest value and the lines are named `din0`, `din1`, …. Intervals come from `EphysReader.highSegments`, so trial pairing and event exports behave exactly as for Intan.
- From `events`: the intervals are taken as given, in seconds. A single `[t_on t_off]` pair that `jsondecode` collapsed to a vector is restored to a `1 x 2` row, and an empty value becomes `0 x 2`. When `dig_in_names` is empty the field names of `events` become the line names.

The format has one name per line, so `DigInNativeNames` equals `DigInNames` and the events are keyed by those names; rename them with `LineNames` like any other reader's lines.

### Reading

`streamPlan` emits `"window"` chunks with the same default size as `IntanReader`'s split path, each carrying the data file's path. `supportsRandomAccess` is always true; `readChunkUV` is `readWindowUV(chunk.sampleOffset, chunk.nSamples)`, which seeks and reads `[nChan, nSamp]`, then transposes and scales. A request past the end is clipped, and zero samples give a `0 x nChan` result.

`readData` reads the whole file, applies `Precision`, then `KeepChannels` (out of range gives `BinaryReader:BadKeepChannels`), and fills the universal struct. `Files`, `IncludeADC`, `IncludeAux` and `Concatenate` are accepted and ignored — the format has amplifier and digital channels only, so `boardADC`, `aux`, `auxNames` and `auxNativeNames` are always empty and `auxFs` is `NaN`. `ProgressFcn` is called once, as `ProgressFcn(1, 1, data_file)`.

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

Its test suite, [`test_OpenEphysReader.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_OpenEphysReader.m), covers every record engine with sessions written by the synthetic writers, laid out as the GUI writes them (see [Synthetic test data](Synthetic-Test-Data)).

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

NWB `bit_volts` are the file's float32 `channel_conversion` × 1e6, rounded to 7 significant digits. `ChannelNumbers` come from `OpenEphysReader.channelNumbersFor`: `CH13` → 12, else the name's trailing digits, else positions (`EphysReader:ChannelNumbersNotUnique`).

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

## siRecordingSpec and the sorting driver

`EphysDataset.runSpikeInterface` writes `cfg.recording = Reader.siRecordingSpec()` into `si_config.json`, and `run_si_ks4.py` dispatches on its `reader` field, then renames the channels to `channel_numbers`.

| Reader | Spec fields | What the driver does |
| --- | --- | --- |
| base / `IntanReader` | `reader` (`"intan"`), `folder`, `files`, `recording_format`, `channel_numbers` | `read_intan` over `info.rhd` for the split layouts, otherwise over each `*.rhd` file, concatenating when there is more than one |
| `BinaryReader` | the base fields plus `file`, `dtype`, `n_chan`, `fs`, `gain_to_uV`, `offset`, `byte_order`, `channel_names` | `read_binary` with `time_axis=0`; unsigned dtypes are passed through `unsigned_to_signed` with the gain and offset corrected so microvolts stay exact, because Kilosort4 refuses unsigned data |
| `OpenEphysReader` | the base fields with `reader` = the `RecordingFormat` (`"openephys-binary"`, `"openephys-legacy"`, `"openephys-nwb"`), plus `fs`, `n_chan_stream`, `channel_indices` (0-based stream positions of the headstage channels), `gain_to_uV` (per channel) and `parts` (one per recording: Binary `file`, `n_samples`; Open Ephys format `channel_files`, `first_record`, `n_records`, `n_samples`; NWB `file`, `dataset`, `row_start`, `n_samples`) | one segment per recording on the same row grid as MATLAB, concatenated, then the headstage channels selected with their gains: `read_binary` per `continuous.dat`; the Open Ephys format and NWB through recording classes in the driver. NWB needs `h5py` in the sorting environment (or sort with the native `kilosort` engine, which reads the recording in MATLAB) |

Any other `reader` value raises `ValueError` in the driver, so a new reader either adds a branch there or returns a binary-shaped spec pointing at a flat file. See [Python drivers](Python-Drivers).

## Error identifiers

| Identifier | Raised when |
| --- | --- |
| `EphysReader:NoSuchClass` | `register` was given a name that is not a class on the path |
| `EphysReader:NotSupported` | `readWindowUV` on a reader without random access |
| `EphysReader:ReaderFailed` | *warning*: a reader threw while claiming, constructing or scanning |
| `EphysReader:ChannelNumbersNotUnique` | *warning*: the channel names do not give distinct numbers; channels are numbered by position |
| `EphysDataset:NoReader` | a dataset method needs raw data but no reader claims the folder |
| `EphysDataset:LineNames`, `EphysDataset:relabelEvents:Duplicate` | a `LineNames` entry is not `native=name` (or names a line twice); two lines would end with the same name |
| `IntanReader:readData:NoFiles` | the folder has no Intan files |
| `IntanReader:readData:NoData` | *warning*: an `*.rhd` file holds no amplifier data; it is skipped |
| `IntanReader:readData:BadKeepChannels`, `IntanReader:readSplitAll:BadKeepChannels`, `BinaryReader:BadKeepChannels`, `OpenEphysReader:BadKeepChannels` | `KeepChannels` names a channel the recording does not have |
| `IntanReader:refreshMetadata:ChannelMismatch` | the amplifier channel count changed between `*.rhd` files |
| `IntanReader:refreshMetadata:NoFiles`, `IntanReader:refreshMetadata:PartialBlock` | *warnings*: nothing to parse; a truncated trailing block |
| `IntanReader:splitLayout:NoHeader` / `:NoAmplifier` / `:NoChannels` / `:NotSplit` | `info.rhd`, the `.dat` file(s) or the channel count are missing, or the layout is not split |
| `IntanReader:readSplitWindow:OpenFailed` / `:SeekFailed` / `:NotSplit` | a window read failed |
| `IntanReader:readChunkUV:BadKind` | a chunk with an unknown `kind` |
| `IntanReader:parseIntanHeader:OpenFailed` / `:BadMagic` / `:BadChannelType` | header parsing failed |
| `BinaryReader:BadDescriptor` | `recording.json` lacks a required field, has the wrong schema, has `n_chan < 1` / `fs <= 0`, or a `channel_numbers` list of the wrong length |
| `BinaryReader:BadDtype` | unsupported `dtype` |
| `BinaryReader:NoDataFile` | the data file is missing (also from `writeDescriptor`) |
| `BinaryReader:NoFiles` | `readData` on a folder with no valid descriptor |
| `BinaryReader:OpenFailed` / `:SeekFailed` | a window read failed |
| `BinaryReader:NoDescriptor`, `BinaryReader:NoDigInFile` | *warnings*: no descriptor to refresh from; `dig_in_file` named but absent |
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
| `OpenEphysReader:NwbUnreadable`, `OpenEphysReader:NwbRecordings` | *warnings*: an NWB file cannot be opened; an NWB experiment's recording starts cannot be found, so it is read as one recording |
| `OpenEphysReader:PartFolder`, `OpenEphysReader:ReaderFailed` | *warnings*: a part folder cannot be created (read-only session); a session failed while listing part folders |

Tested by [`test_EphysDataset.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_EphysDataset.m) and [`test_OpenEphysReader.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_OpenEphysReader.m); see [Testing](Testing).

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
| `ChannelNumbers` | `(1,:) double` = `double.empty(1,0)` | SetAccess=protected | 0-based hardware numbers (probe chanMap values) |
| `DigInNames` | `(1,:) string` = `string.empty(1,0)` | SetAccess=protected |  |
| `DigInNativeNames` | `(1,:) string` = `string.empty(1,0)` | SetAccess=protected |  |
| `Duration` | `(1,1) double` = `NaN` | SetAccess=protected |  |
| `AcqDate` | `datetime` = `NaT` | SetAccess=protected |  |
| `PerFile` | `struct` = `struct([])` | SetAccess=protected | per-file summary; name + numAmplifierSamples at least |
| `Kind` |  | Abstract, Constant | short reader id, e.g. "intan", "binary", "openephys" |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = EphysReader()`](#ephysreaderephysreader) | Contract between an acquisition system and the pipeline. *(no explicit constructor)* |

#### Public methods

| Method | Description |
| --- | --- |
| [`discoverFiles(obj)`](#ephysreaderdiscoverfiles) | *(abstract)* |
| [`m = metadataStruct(obj)`](#ephysreadermetadatastruct) | The header metadata as one struct. |
| [`X = readChunkUV(obj, chunk)`](#ephysreaderreadchunkuv) | *(abstract)* |
| [`data = readData(obj, opts)`](#ephysreaderreaddata) | *(abstract)* |
| [`E = readDigitalEvents(obj, opts)`](#ephysreaderreaddigitalevents) | Digital-input events without keeping amplifier data. |
| [`X = readWindowUV(obj, sampleOffset, nSamp)`](#ephysreaderreadwindowuv) | Bounded random-access read (override when supported). |
| [`refreshMetadata(obj)`](#ephysreaderrefreshmetadata) | *(abstract)* |
| [`spec = siRecordingSpec(obj)`](#ephysreadersirecordingspec) | How run_si_ks4.py should load this recording. |
| [`plan = streamPlan(obj, opts)`](#ephysreaderstreamplan) | *(abstract)* |
| [`tf = supportsRandomAccess(obj)`](#ephysreadersupportsrandomaccess) | True when readWindowUV is implemented. |

#### Static methods

| Method | Description |
| --- | --- |
| [`nums = checkChannelNumbers(nums, where)`](#ephysreadercheckchannelnumbers) | NUMS when they are unique whole numbers &gt;= 0, else 0..n-1. |
| [`tf = claims(folder)`](#ephysreaderclaims) | *(abstract)* |
| [`key = eventKey(name)`](#ephysreadereventkey) | Field name of a digital line in an events struct. |
| [`folders = findAllRecordingFolders(root, recursive, opts)`](#ephysreaderfindallrecordingfolders) | Union of every reader's recording folders. |
| [`folders = findRecordingFolders(root, recursive, options)`](#ephysreaderfindrecordingfolders) | *(abstract)* |
| [`r = forFolder(folder, opts)`](#ephysreaderforfolder) | The first registered reader that claims FOLDER, or []. |
| [`iv = highSegments(x, Fs)`](#ephysreaderhighsegments) | [k x 2] [t_on t_off] (s) for contiguous high runs of x. |
| [`classes = readerClasses()`](#ephysreaderreaderclasses) | Reader class names, built-ins first, then registered. |
| [`s = readerOptions(options, key)`](#ephysreaderreaderoptions) | A reader's sub-struct of the reader options ([] fields -&gt; struct()). |
| [`register(className)`](#ephysreaderregister) | Add a reader class (a subclass of EphysReader) to the registry. |
| [`nums = trailingNumbers(names)`](#ephysreadertrailingnumbers) | The trailing digits of each name as a number (NaN if none). |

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
  amplifier data, and siRecordingSpec() describing the recording for the
  SpikeInterface driver (run_si_ks4.py).

  Channel numbers
  ---------------
  ChannelNumbers holds the 0-based hardware number of each amplifier
  channel: the value a probe chanMap refers to. They are unique; a reader
  that cannot make them unique numbers the channels by position (0..n-1)
  and warns EphysReader:ChannelNumbersNotUnique. Intan: the trailing
  digits of the native name ("A-012" -> 12); Open Ephys: "CH13" -> 12;
  recording.json: its channel_numbers, else 0..n-1.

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
                     LineNames); see EphysDataset.readData.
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
  Open Ephys recording mode, record node and stream). A reader reads its
  own sub-struct and ignores the rest.

  Registry
  --------
  Readers are found by EphysReader.forFolder(folder), which asks each
  class in EphysReader.readerClasses() whether it claims the folder.
  Built-in: IntanReader (Intan RHD2000 *.rhd, info.rhd + .dat layouts),
  BinaryReader (the universal recording.json + flat binary format, see
  BinaryReader) and OpenEphysReader (Open Ephys GUI sessions: Binary,
  Open Ephys and NWB formats). Add your own with
  EphysReader.register("MyReader").

  See also EphysDataset, IntanReader, BinaryReader, OpenEphysReader.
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
  WHERE (the recording), because probe chanMap values then refer
  to channel positions.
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
  use it.
```

</details>

##### EphysReader.findRecordingFolders

```matlab
folders = findRecordingFolders(root, recursive, options)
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

##### EphysReader.highSegments

```matlab
iv = highSegments(x, Fs)
```

[k x 2] [t_on t_off] (s) for contiguous high runs of x.

<details><summary>Help text</summary>

```text
  Times use the 1-based row index divided by Fs (t = row/Fs), the
  convention every reader's digital-input events follow.
```

</details>

##### EphysReader.metadataStruct

```matlab
m = metadataStruct(obj)
```

The header metadata as one struct.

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

##### EphysReader.siRecordingSpec

```matlab
spec = siRecordingSpec(obj)
```

How run_si_ks4.py should load this recording.

<details><summary>Help text</summary>

```text
  Default: the reader kind plus folder/files/format and the
  channel numbers (the recording's channels are renamed to them,
  so the probe chanMap matches by number). Readers override to
  add what their SpikeInterface loader needs.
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

### IntanReader

**Kind:** handle class (inherits `EphysReader`) &nbsp;·&nbsp; **Source:** [pipeline/@IntanReader/IntanReader.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@IntanReader/IntanReader.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Kind` | = `"intan"` | Constant |  |
| `pSplitLayout` | = `[]` | Access=private, Transient | Cached split-format layout (info.rhd header + .dat file map + sample count) so the per-window readers do not re-parse on every chunk. |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = IntanReader(folder, options)`](#intanreaderintanreader) | EphysReader for Intan RHD2000 recordings. |

#### Public methods

| Method | Description |
| --- | --- |
| [`discoverFiles(obj)`](#intanreaderdiscoverfiles) | Inventory the recording folder for the detected layout. |
| [`X = readChunkUV(obj, chunk)`](#intanreaderreadchunkuv) | Read one streaming chunk's amplifier data, in microvolts. |
| [`data = readData(obj, opts)`](#intanreaderreaddata) | Read amplifier (and optional ADC/aux) data into one struct. |
| [`data = readSplitAll(obj, opts)`](#intanreaderreadsplitall) | readData implementation for the split Intan recording formats. |
| [`X = readSplitWindow(obj, sampleOffset, nSamp)`](#intanreaderreadsplitwindow) | Read an amplifier sample window from a split-format recording. |
| [`X = readWindowUV(obj, sampleOffset, nSamp)`](#intanreaderreadwindowuv) | Bounded window from a split-format recording (microvolts). |
| [`refreshMetadata(obj)`](#intanreaderrefreshmetadata) | Fill header metadata for the recording (no data read). |
| [`L = splitLayout(obj)`](#intanreadersplitlayout) | Resolve the on-disk layout of a split-format Intan recording. |
| [`plan = streamPlan(obj, opts)`](#intanreaderstreamplan) | Format-agnostic list of streaming chunks for this recording. |
| [`tf = supportsRandomAccess(obj)`](#intanreadersupportsrandomaccess) | The split layouts allow bounded window reads. |

#### Static methods

| Method | Description |
| --- | --- |
| [`nums = channelNumbersFor(nativeNames, where)`](#intanreaderchannelnumbersfor) | Hardware numbers from native names ("A-012" -&gt; 12). |
| [`tf = claims(folder)`](#intanreaderclaims) | True when FOLDER holds an Intan recording in any layout. |
| [`fmt = detectFormat(folder)`](#intanreaderdetectformat) | Classify a folder's Intan acquisition file layout. |
| [`folders = findRecordingFolders(root, recursive, options)`](#intanreaderfindrecordingfolders) | Folders directly containing &gt;=1 \*.rhd file. |
| [`hdr = parseIntanHeader(ffn)`](#intanreaderparseintanheader) | Read an Intan \*.rhd header only; stop before data blocks. |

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
  above EphysDataset touches them.

  See also EphysReader, EphysDataset, READ_INTAN_RHD2000_FILE_MODIFIED.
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
```

</details>

##### IntanReader.findRecordingFolders

```matlab
folders = findRecordingFolders(root, recursive, options)
```

Folders directly containing &gt;=1 \*.rhd file.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `root` | `(1,1) string` | *(required)* |  |
| `recursive` | `(1,1) logical` | `true` |  |
| `options` | `struct` | `struct()` |  |

<details><summary>Help text</summary>

```text
  info.rhd matches too, so the split layouts are found as well.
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
    mainVersion/secondaryVersion
    headerBytes             byte offset where data blocks begin
    dataPresent             true if any data blocks follow the header
    partialBlock            true if a fractional trailing block was truncated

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

  - "rhd"   chunks read a whole traditional *.rhd file via
            READ_INTAN_RHD2000_FILE_MODIFIED (microvolts = 0.195*(uint16-32768)).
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

  Digital events follow intan2matlab: the dig-in channel count is fixed from
  the FIRST file (later extra lines are ignored), contiguous high segments
  are labeled with bwlabel (diff-based fallback if Image Processing Toolbox
  is unavailable), and times are reported in seconds on the original Fs grid.

  See also READ_INTAN_RHD2000_FILE_MODIFIED, MATRIX2KILOSORT, EXTRACT_TRIALS.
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

  Supported per layout
  --------------------
    amplifier (microvolts) and digital-input events are read for BOTH split
    layouts. Board ADC and aux input are read only for one-file-per-signal
    (the well-defined analogin.dat / auxiliary.dat); for one-file-per-channel
    they return [] (the per-channel ADC/aux files are not yet mapped). Digital
    events for one-file-per-channel are read from board-DIN-<order>.dat when
    those files are present, and are otherwise empty.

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

Bounded window from a split-format recording (microvolts).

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

  The amplifier channel count is taken from the FIRST file; a hard error is
  raised if any later file disagrees, because a flat int16 .bin cannot
  tolerate a mid-dataset channel-count change. Dig-in channel counts follow
  the first-file policy used by intan2matlab (later extra lines ignored).

  See also IntanReader.parseIntanHeader, EphysDataset.readData.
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
    digInFiles   1xN board-DIN-*.dat paths (one-file-per-channel) or empty
    adcFile      analogin.dat path (one-file-per-signal) or ""
    auxFile      auxiliary.dat path (one-file-per-signal) or ""

  See also EphysDataset.detectFormat, EphysDataset.readSplitWindow,
  EphysDataset.readSplitAll, IntanReader.parseIntanHeader.
```

</details>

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

  For the traditional embedded-data format each *.rhd file is one chunk (the
  long-standing one-file-in-memory invariant). For the split formats
  (one-file-per-signal / one-file-per-channel) the single big amplifier .dat is
  carved into fixed-size sample windows so peak memory stays bounded just as it
  does for the per-file traditional path.

  Options
  -------
    Files            (1,:) string  subset/order of *.rhd files (traditional
                     only; ignored for split formats, which have one data set).
    MaxChunkSamples  (1,1) double  cap on samples per split chunk (default:
                     a memory-budget-derived size, ~250 MB of double).

  Fields per element
  ------------------
    kind          "rhd" | "split"
    name          display label (file name, or "samples a-b")
    file          full path to the *.rhd file ("" for split chunks)
    sampleOffset  0-based recording-global sample offset (0 for rhd chunks)
    nSamples      amplifier samples in this chunk (NaN if header not parsed)

  See also EphysDataset.readChunkUV, EphysDataset.toBin, EphysDataset.readSplitWindow.
```

</details>

##### IntanReader.supportsRandomAccess

```matlab
tf = supportsRandomAccess(obj)
```

The split layouts allow bounded window reads.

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
| [`data = readData(obj, opts)`](#binaryreaderreaddata) |  |
| [`X = readWindowUV(obj, sampleOffset, nSamp)`](#binaryreaderreadwindowuv) | Samples [sampleOffset+1 .. sampleOffset+nSamp] in microvolts. |
| [`refreshMetadata(obj)`](#binaryreaderrefreshmetadata) |  |
| [`spec = siRecordingSpec(obj)`](#binaryreadersirecordingspec) | What run_si_ks4.py needs for spikeinterface.read_binary. |
| [`plan = streamPlan(obj, opts)`](#binaryreaderstreamplan) |  |
| [`tf = supportsRandomAccess(obj)`](#binaryreadersupportsrandomaccess) |  |

#### Static methods

| Method | Description |
| --- | --- |
| [`tf = claims(folder)`](#binaryreaderclaims) | True when FOLDER holds a recording.json with this schema. |
| [`folders = findRecordingFolders(root, recursive, options)`](#binaryreaderfindrecordingfolders) | Folders holding an ephys-recording/1 recording.json. |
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
                                                  hardware number a probe chanMap refers to
      "dig_in_names":  ["din0", ...],             (optional)
      "dig_in_file":   "digitalin.dat",           (optional) uint16 per sample, bit k = line k
      "events":        {"din0": [[t_on, t_off], ...]},   (optional) seconds, t = row/Fs
      "acq_date":      "2026-09-16 10:00:00",     (optional)
      "source":        {...}                      (optional free-form provenance)
    }

  The data file is channel-major per sample (all channels of sample 1,
  then sample 2, ...), i.e. the Kilosort4 / SpikeInterface read_binary
  layout, which is also what EphysDataset.toBin writes. Any acquisition
  system can therefore be brought into the pipeline by converting its
  recording to this layout and writing the descriptor (see
  BinaryReader.writeDescriptor); the whole pipeline (artifacts, spike
  detection, derived signals, SpikeInterface sorting, exports) then runs
  unchanged. Only recording.json is used to recognise a folder, so the
  .bin + <name>.json sidecar pairs that toBin writes into output folders
  are never mistaken for recordings.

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
folders = findRecordingFolders(root, recursive, options)
```

Folders holding an ephys-recording/1 recording.json.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `root` | `(1,1) string` | *(required)* |  |
| `recursive` | `(1,1) logical` | `true` |  |
| `options` | `struct` | `struct()` |  |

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

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Files` | `(1,:) string` | `string.empty(1,0)` | #ok&lt;INUSA&gt; |
| `KeepChannels` | `(1,:) double` | `[]` | `mustBeInteger, mustBePositive` |
| `IncludeADC` | `(1,1) logical` | `false` | #ok&lt;INUSA&gt; |
| `IncludeAux` | `(1,1) logical` | `false` | #ok&lt;INUSA&gt; |
| `Concatenate` | `(1,1) logical` | `true` | #ok&lt;INUSA&gt; |
| `ProgressFcn` |  | `[]` |  |
| `Precision` | `(1,1) string` | `"double"` | `mustBeMember(opts.Precision, ["double", "single"])` |

##### BinaryReader.readDescriptor

```matlab
d = readDescriptor(file)
```

Parse and validate a recording.json.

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

##### BinaryReader.siRecordingSpec

```matlab
spec = siRecordingSpec(obj)
```

What run_si_ks4.py needs for spikeinterface.read_binary.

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
| [`X = readChunkUV(obj, chunk)`](#openephysreaderreadchunkuv) |  |
| [`data = readData(obj, opts)`](#openephysreaderreaddata) | The whole recording as the universal data struct (EphysReader). |
| [`E = readDigitalEvents(obj, opts)`](#openephysreaderreaddigitalevents) | TTL intervals of every recording, from the event files only. |
| [`X = readWindowUV(obj, sampleOffset, nSamp)`](#openephysreaderreadwindowuv) | Rows [sampleOffset+1 .. sampleOffset+nSamp] in microvolts (headstage channels). |
| [`refreshMetadata(obj)`](#openephysreaderrefreshmetadata) | Channels, rate, per-recording sample counts, TTL lines. |
| [`spec = siRecordingSpec(obj)`](#openephysreadersirecordingspec) | How run_si_ks4.py loads the recording (one segment per recording, concatenated). |
| [`plan = streamPlan(obj, opts)`](#openephysreaderstreamplan) | Bounded sample windows over all recordings (kind "window"). |
| [`tf = supportsRandomAccess(obj)`](#openephysreadersupportsrandomaccess) |  |

#### Static methods

| Method | Description |
| --- | --- |
| [`nums = channelNumbersFor(names, where)`](#openephysreaderchannelnumbersfor) | "CH13" -&gt; 12, else trailing digits, else position. |
| [`tf = claims(folder)`](#openephysreaderclaims) | True for an Open Ephys session folder or a part folder. |
| [`[aux, auxFs] = decimateHeldAux(aux, Fs)`](#openephysreaderdecimateheldaux) | AUX at Fs/4 when every channel holds each value for 4 rows. |
| [`folders = findRecordingFolders(root, recursive, options)`](#openephysreaderfindrecordingfolders) | Session folders (or part folders in "separate" mode). |
| [`o = modeOptions(options)`](#openephysreadermodeoptions) | The OpenEphys reader options with defaults filled in. |
| [`folders = partFolders(session, options)`](#openephysreaderpartfolders) | The session itself (one recording) or its part folders. |
| [`names = partNames(leaf, parts)`](#openephysreaderpartnames) | Part folder names: the leaf with its GUI timestamp replaced by each start. |
| [`s = pickStream(streams, want, session)`](#openephysreaderpickstream) | The named stream, else the one with the most headstage channels. |
| [`[node, inv, stream, parts] = resolve(session, options, selection)`](#openephysreaderresolve) | Node, inventory, stream and (detailed) recordings of a session. |
| [`[session, selection] = sessionOf(folder)`](#openephysreadersessionof) | Session folder of FOLDER ("" if none) and a part folder's selection. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `idx = channelsOfType(obj, type)` | private |  |
| `h = continuousHeader(file)` | Hidden, Static | channel, sampleRate, bitVolts, created from a 1024-byte header. |
| `runs = findRuns(at, n, step)` | Hidden, Static | [first last value] runs of indices 1..N where at(i) - STEP*i is constant. |
| `f = formatName(obj)` | private |  |
| `t = fromEpochMs(ms)` | Hidden, Static | Milliseconds since 1970 (UTC) -&gt; local datetime without a time zone. |
| `s = fwd(p)` | Hidden, Static |  |
| `fmt = nodeFormat(folder)` | Hidden, Static | "binary" \| "legacy" \| "nwb" \| "" for a Record Node folder. |
| `v = npyAt(fid, H, i)` | Hidden, Static | Element I (1-based) of an open 1-D .npy file, as double. |
| `H = npyHeader(file)` | Hidden, Static | Data offset, element type and length of a 1-D .npy file. |
| `iv = oeIntervals(ev, runs, nRows, nLines, where)` | private folder | TTL edges -&gt; [on off] rows (1-based, within one recording) per line. |
| `inv = oeInventory(node)` | private folder | Experiments, recordings and continuous streams of one Record Node. |
| `nodes = oeNodes(session)` | private folder | The Open Ephys Record Nodes of a session folder and their formats. |
| `P = oePartDetails(inv, part, stream, ordinal)` | private folder | Sample count, stored-sample runs, start time and files of one recording. |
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
  board ADC. Channel numbers (what a probe chanMap refers to) are "CH13"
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

##### OpenEphysReader.findRecordingFolders

```matlab
folders = findRecordingFolders(root, recursive, options)
```

Session folders (or part folders in "separate" mode).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `root` | `(1,1) string` | *(required)* |  |
| `recursive` | `(1,1) logical` | `true` |  |
| `options` | `struct` | `struct()` |  |

<details><summary>Help text</summary>

```text
  Sessions are found by their data files (structure.oebin,
  *.continuous, experiment*.nwb) inside a "Record Node" folder.
  In "separate" mode a session with several recordings is
  replaced by its part folders, which are created as needed.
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

##### OpenEphysReader.siRecordingSpec

```matlab
spec = siRecordingSpec(obj)
```

How run_si_ks4.py loads the recording (one segment per recording, concatenated).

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
