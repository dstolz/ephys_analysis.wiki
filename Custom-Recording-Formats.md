Nothing above the reader layer knows about any acquisition system. Three systems are read out of the box: **Intan** RHD recordings (`IntanReader`), **Open Ephys GUI** sessions in all three of its record engines (`OpenEphysReader`, [below](#open-ephys-sessions)) and **TDT** Synapse blocks (`TDTReader`, [below](#tdt-synapse-blocks)). A fourth reader, `BinaryReader`, reads the universal binary format. Any other system can feed the pipeline in one of two ways:

1. **Convert the recording to the universal binary format** — a flat binary file plus a `recording.json` descriptor. Nothing to program;
2. **Write a reader class** for the format you already have, so no conversion is needed ([below](#writing-a-reader-for-your-own-format)).

Once a folder is recognized, everything works: scanning, artifacts, sorting with Kilosort4 or a SpikeInterface sorter, derived signals, spike detection, exports and the GUI.

<!-- toc -->
**Contents**

- [The universal binary format](#the-universal-binary-format)
- [Converting data you have in MATLAB](#converting-data-you-have-in-matlab)
- [Digital inputs](#digital-inputs)
- [What works afterwards](#what-works-afterwards)
- [Checking a converted recording](#checking-a-converted-recording)
- [Generating test data in this format](#generating-test-data-in-this-format)
- [Open Ephys sessions](#open-ephys-sessions)
- [TDT Synapse blocks](#tdt-synapse-blocks)
- [Writing a reader for your own format](#writing-a-reader-for-your-own-format)
  - [Skeleton](#skeleton)
  - [Registering it](#registering-it)
  - [Making sorting work](#making-sorting-work)
  - [Trying it](#trying-it)

<!-- /toc -->

## The universal binary format

A recording folder holds one data file and one descriptor:

```text
D:\EPHYS\SUBJ-ID-1255\SUBJ-ID-1255_260908_103949\
├─ recording.json
└─ SUBJ-ID-1255_260908_103949.bin
```

The data file is **channel-major per sample**: all channels of sample 1, then all channels of sample 2, and so on. That is what Kilosort4 reads and what `EphysDataset.toBin` writes.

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
  "dig_in_names":  ["InTrial", "Stim"],
  "dig_in_file":   "digitalin.dat",
  "acq_date":      "2026-09-08 10:39:49"
}
```

| Field | Required | Meaning |
| --- | --- | --- |
| `schema` | yes | must be `"ephys-recording/1"`; this is what marks the folder as a recording |
| `data_file` | yes | the binary file, relative to the folder |
| `dtype` | yes | `int16`, `uint16`, `int32`, `uint32`, `single` (`float32`), `double` (`float64`) |
| `n_chan`, `fs` | yes | channels and sample rate |
| `n_samples` | no | otherwise taken from the file size |
| `byte_order` | no | default little-endian |
| `gain_to_uV` | no | microvolts = `(raw − offset) × gain_to_uV`. Default 1 |
| `offset` | no | raw units subtracted before the gain. Default 0 |
| `channel_names`, `native_names` | no | default `ch1`…`chN`; native names default to the channel names |
| `channel_numbers` | no | each channel's 0-based hardware number, what a probe `chanMap` refers to. Default `0..n_chan-1` |
| `dig_in_names` | no | digital-line names |
| `dig_in_file` | no | one `uint16` per sample; bit *k* is line *k*. Takes precedence over `events` |
| `events` | no | `{"InTrial": [[t_on, t_off], ...]}` in seconds (`t = row/Fs`), when you have intervals but no raw digital file |
| `acq_date`, `source` | no | acquisition time; free-form provenance |

Only `recording.json` marks a folder as a recording, so the `.bin` + sidecar that `toBin` writes into an output folder is never mistaken for one. The schema is also in [File formats](File-Formats#universal-recording-format-recordingjson).

The sort never writes over the recording: `toBin` refuses a `.bin` or sidecar path that is one of the recording's own files. When the data file is `<Name>.bin` and the outputs go next to it (no output root), the Sorting step's file is therefore `<Name>_ks4.bin`, with a `<Name>_ks4.json` sidecar.

## Converting data you have in MATLAB

`BinaryReader.writeDescriptor` validates and writes the descriptor. The data file must already exist:

```matlab
folder = "D:\EPHYS\SUBJ-ID-1255\SUBJ-ID-1255_260908_103949";
if ~isfolder(folder); mkdir(folder); end

X = ...;                                  % [nSamples x nChannels] microvolts
binFile = fullfile(folder, "SUBJ-ID-1255_260908_103949.bin");
fid = fopen(binFile, "w");
fwrite(fid, int16(X.' / 0.195), "int16"); % channel-major: transpose, then write
fclose(fid);

BinaryReader.writeDescriptor(folder, struct( ...
    'data_file',    "SUBJ-ID-1255_260908_103949.bin", ...
    'dtype',        "int16", ...
    'n_chan',       size(X, 2), ...
    'fs',           30000, ...
    'gain_to_uV',   0.195, ...
    'offset',       0, ...
    'dig_in_names', "InTrial", ...
    'events',       struct('InTrial', [1.0 2.0; 5.0 6.0])));

ds = EphysDataset(folder);                % it is now an ordinary dataset
ds.RecordingFormat                        % "binary"
d  = ds.readData();                       % microvolts, events included
```

`matrix2kilosort` (and `EphysDataset.matrixToBin`) writes the same channel-major layout with its own JSON sidecar, if you prefer it for the data file. The sidecar is not a `recording.json`: write the descriptor as above.

Scaling: store what your system gives you and describe it. For raw ADC counts, set `gain_to_uV` (and `offset` when the counts are unsigned). For data already in microvolts, use `"dtype": "single"` with `gain_to_uV = 1`.

The Kilosort4 `.bin` keeps the recording's own resolution when it can. Readers report how their samples are stored (`EphysReader.storageFormat`: microvolts per stored unit, class, offset), and `EphysDataset.binScale` writes the `.bin` at 1 / `gain_to_uV` units per µV when the data are `int16` with no offset (or `uint16` with an offset of 32768), so the `.bin` holds your own integers and nothing is quantised again. Floating-point, `int32` or `uint32` data, and other offsets, get the default of 1/0.195 units per µV. The sidecar's `scale_source` says which applied; `ds.Scale` set to a number overrides both ([Writing a Kilosort4 .bin](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#writing-a-kilosort4-bin)).

## Digital inputs

Two ways, whichever you have:

- **`dig_in_file`**: one `uint16` per sample, bit *k* for line *k*, named in order by `dig_in_names`. Intervals are found from the raw signal, so trial pairing and event exports work exactly as for Intan.
- **`events`**: the intervals directly, `[t_on t_off]` seconds per line. Used when `dig_in_file` is absent.

Lines that are active low are handled by naming them in `Signals.InvertedLines` ([Trials tab](Trials-Tab#line-polarity)).

## What works afterwards

| Feature | Binary recordings |
| --- | --- |
| Scanning, metadata, manifests | yes |
| Streaming, random access | yes (bounded sample windows) |
| Artifacts, spike detection, derived signals, exports | yes |
| Sorting with Kilosort4 or a SpikeInterface sorter | yes: the recording is written to a `.bin` first (`<Name>.bin`, or `<Name>_ks4.bin` next to a data file of that name), at the recording's own resolution when it can be |
| Auxiliary (accelerometer) inputs, board ADC | no: the format has amplifier and digital channels only |

## Checking a converted recording

```matlab
ds = EphysDataset(folder);
ds.RecordingFormat, ds.Fs, ds.NumChannels, ds.NumSamples, ds.DigInNames
d  = ds.readData();
plot(d.t(1:3000), d.amplifier(1:3000, 1));       % microvolts
ds.digitalEvents().events                         % the lines the pipeline sees
```

To see what a sorting run will get, write the `.bin` and a dry run:

```matlab
ds.ProbeFile = "C:\src\ephys_analysis\pipeline\probes\linear16_example.json";
ds.PythonExe = "C:\Users\me\miniconda3\envs\kilosort\python.exe";
info = ds.toBin();                    % the .bin Kilosort4 sorts, with its .json sidecar
info.scale, info.scaleSource          % units per uV, and why (the sidecar's scale_source)
info.nClipped                         % samples clipped to the int16 range
res = ds.runKilosort(DryRun=true);    % settings.json + run_ks4.py in kilosort4\dryrun; no Python started
```

Check the channel count, rate, `data_dtype`, `bin_scale` and probe in `res.settingsPath` ([Python drivers](https://github.com/dstolz/ephys_analysis/blob/main/documentation/python-drivers.md#run_ks4py)). A sort then runs on that `.bin` with `ds.runKilosort(BinFile=info.filename)`, or writes it again with a plain `ds.runKilosort()`.

## Generating test data in this format

```matlab
T = makeSyntheticRecording("D:\scratch\demo_binary", Format="binary", Fs=20000, NumChannels=8);
```

The other built-in formats are written the same way (`Format="openephys-binary"`, `"tdt"`, ...). See [Synthetic test data](Synthetic-Test-Data).

## Open Ephys sessions

`OpenEphysReader` reads the session folders the [Open Ephys GUI](https://open-ephys.github.io/gui-docs/) writes (0.6 and later, plus the older Open Ephys format of GUI 0.4 / 0.5), without conversion and without modifying them. The **session folder** — named by the GUI from its prepend text, start time and append text, e.g. `SUBJ-ID-1219_2026-07-07_16-35-39_active` — is the dataset. It holds one `Record Node <id>` folder per Record Node; the node, experiment and recording folders are never datasets.

| `RecordingFormat` | GUI record engine | Inside `Record Node <id>/` |
| --- | --- | --- |
| `"openephys-binary"` | Binary (the GUI default) | `experiment<E>/recording<R>/structure.oebin`, `continuous/<stream>/continuous.dat`, TTL `events`, `sync_messages.txt` |
| `"openephys-legacy"` | Open Ephys format | one `.continuous` file per channel, `.events`, `messages.events` |
| `"openephys-nwb"` | NWB 2 | `experiment<E>.nwb` |

The layouts are in [File formats](File-Formats#open-ephys-gui-sessions). What to set in the config:

| Setting | Why |
| --- | --- |
| `Project.NamePattern = OpenEphysReader.DefaultNamePattern` | `"{SubjectID}_{Date:yyyy-MM-dd}_{Time:HH-mm-ss}*"` matches the GUI's folder names, so units get labels (the `*` takes any appended text) |
| `Signals.LineNames = ["TTL1=Trough" "TTL4=InTrial" ...]` | Open Ephys lines are only `TTL1`…`TTLn`; name them so `Behavior.TrialLine` and the exports use your names |
| `Acquisition.OpenEphys.Recordings` | what a session with several recordings (recording stopped and restarted) is: `"concatenate"` (one dataset, end to end; a warning names each wall-clock gap), `"separate"` (one dataset per recording, each in a part folder with an `openephys-part.json` that the scan creates inside the session folder) or `"single"` (refused) |
| `Acquisition.OpenEphys.RecordNode`, `.Stream` | which Record Node and continuous stream to read when there are several (blank: the only node, or the lowest id; the stream with the most headstage channels) |
| `Acquisition.OpenEphys.EventStream` | the stream whose TTL events to use when they are not on the continuous stream (Neuropixels data often has them on an NI-DAQ stream), by folder or stream name; blank: the stream's own. Binary format only |

```matlab
cfg.Project.NamePattern = OpenEphysReader.DefaultNamePattern;
cfg.Signals.LineNames   = ["TTL1=Trough" "TTL2=Platform" "TTL3=Stim" "TTL4=InTrial"];
cfg.Acquisition.OpenEphys.Recordings = "concatenate";
ds = EphysDataset(sessionFolder, ReaderOptions=cfg.Acquisition);
```

Things to know:

- **Channels.** The stream's headstage channels (`CH1`…) are the amplifier channels, in microvolts; AUX channels are the accelerometer inputs and ADC channels the board ADC, both in volts. `CH13` has channel number 12. Open Ephys stores AUX as (raw − 32768) × 37.4 µV, so its accelerometer volts sit 1.2255 V below what Intan RHX writes for the same signal.
- **Samples.** A recording's rows are its stored samples: samples the GUI dropped are not zero-filled (a warning lists the gaps). The Open Ephys format zero-pads each recording's last 1024-sample record, and those samples are part of the data.
- **TTL lines at a recording start.** A line already high when a recording starts is seen from Binary always, from NWB when that recording has any TTL edge, and from the Open Ephys format only when its first edge there is falling. Intervals are split at recording boundaries.
- **Start time** comes from the GUI's Software Time message.
- **Sorting.** All three formats sort the same way: MATLAB reads the recording and writes the `.bin` Kilosort4 sorts, so the sorting environment needs nothing for NWB. Headstage data keep their 0.195 µV resolution in the `.bin`.
- In `"separate"` mode the session's Epsych2 file is in the session folder, not the part folder, so the behavior step finds it through `Behavior.SearchDirs` by start time.

`makeSyntheticProject(root, Format="openephys-binary")` (or `"openephys-legacy"`, `"openephys-nwb"`) writes a complete synthetic Open Ephys project with the config above ([Synthetic test data](Synthetic-Test-Data)).

## TDT Synapse blocks

`TDTReader` reads a block folder of a TDT tank as Synapse (or OpenEx) writes it, from the files themselves: no TDT SDK is needed, and the parsing follows TDT's own readers (`TDTbin2mat` / `SEV2mat`, `tdt.read_block`). The **block folder** (one `*.tsq`, or `*.sev` files without one) is the dataset; the tank folder is not. `RecordingFormat` is `"tdt"` and the manifest's `reader` is `"tdt"`.

| File | Holds |
| --- | --- |
| `<name>.tsq` | the event headers: block start and stop, one header per stream chunk, snippet, epoc event and scalar |
| `<name>.tev` | the samples of the stream chunks |
| `<name>.Tbk` | store notes: whether a store is enabled, a secondary epoc's primary, the sampling rate |
| `*.sev` | one file per channel of a stream stored as discrete files (Synapse, OpenEx, an RS4); long recordings split by hour |

What to set in the config:

| Setting | Why |
| --- | --- |
| `Project.NamePattern = TDTReader.DefaultNamePattern` | `"{SubjectID}-{Date:yyMMdd}-{Time:HHmmss}"` matches Synapse's block names (`Subject-yymmdd-hhmmss`), so units get labels |
| `Acquisition.TDT.Stream` | the stream store read as the amplifier channels (`"Wav1"`); blank reads the stream with the most channels, the highest rate among those (`TDTReader:SeveralStreams` warns when several have that many) |
| `Acquisition.TDT.GainToMicrovolts` | microvolts per stored value. `NaN` (the default) is 1e6 for float streams, which TDT stores in volts; a stream stored as integers carries no scale, so it needs this (`TDTReader:NeedGain` otherwise) |
| `Signals.LineNames = ["PC0_=Trough" "PC3_=InTrial" ...]` | every epoc store is one digital line, named by the store; name them so `Behavior.TrialLine` and the exports use your names |

```matlab
cfg.Project.NamePattern = TDTReader.DefaultNamePattern;
cfg.Acquisition.TDT.Stream = "Wav1";
cfg.Signals.LineNames = ["PC2_=Stim" "PC3_=InTrial"];
ds = EphysDataset(blockFolder, ReaderOptions=cfg.Acquisition);
```

Things to know:

- **Channels.** Channels are named `Ch<k>` from the store's channel number; `Ch13` has channel number 12. There are no AUX or ADC channels.
- **Samples.** Rows are the stored samples, starting `ds.Reader.StreamStart` seconds after the block start. A TEV stream whose chunk times jump warns (`TDTReader:Gaps`) and is not zero-filled; a SEV stream with gaps in its RS4 log is refused (`TDTReader:SevGaps`).
- **Epocs.** Each epoc covers the stream rows from its onset to the row before its offset (`t = row/Fs`, as every reader's events), built as TDT's readers build them (buddy offset stores, onset-only stores, secondary epocs). `ds.Reader.readEpocs()` returns every epoc store as TDT's readers do, with each epoc's interval on the recording clock.
- **Trials.** Without an Epsych2 session, a block whose trial line is one of its epoc stores takes its trials from the epocs ([Behavior and trial pairing](Behavior-and-Trial-Pairing#tdt-epocs-as-trials)).
- **Sorting.** Float streams get the default `.bin` scale (1/0.195 units per µV); the `.bin` sidecar's `scale_source` says so.
- **Not read:** snippet stores (Synapse's online sorting), scalar stores, `Notes.txt`, the RS4 `"rawpacked"` format (`TDTReader:Unsupported`) and stores the `.Tbk` marks disabled.

The full description is in [EphysDataset: TDT Synapse blocks](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#tdt-synapse-blocks). `makeSyntheticProject(root, Format="tdt")` writes a synthetic TDT project with the config above ([Synthetic test data](Synthetic-Test-Data)).

## Writing a reader for your own format

A reader knows one on-disk format and returns the universal data struct; nothing above it changes. Subclass `EphysReader` (in `pipeline/@EphysReader`), fill its protected properties and implement the methods below.

`discoverFiles` and `refreshMetadata` fill: `Files`, `NumFiles`, `RecordingFormat` (`"unknown"` means "not a recording"), `AcqDate`, `Fs`, `NumChannels`, `ChannelNames`, `NativeNames`, `ChannelNumbers` (0-based hardware numbers, reported with the sorted units; they must be unique, or run them through `EphysReader.checkChannelNumbers`, which falls back to positions with a warning), `DigInNames`, `DigInNativeNames` (equal to `DigInNames` when the format has no custom names), `Duration` and `PerFile` (at least `name` and `numAmplifierSamples` per entry). Two more are filled only when they apply, and the manifest records both: `Gaps`, the jumps of the acquisition clock the rows hide (`file`, `row`, `samples`), and `DroppedChannels`, for a format whose files can hold different channels: the recording's channels are then those every file holds, and each one left out is listed with its `native` and custom `name`, the `file` it changes at and that file's first `row` (as `IntanReader` does for a channel switched off or on in RHX during a recording).

| Member | Must do |
| --- | --- |
| constructor `MyReader(folder, options)` | `options` is the config's `Acquisition` section (default `struct()`); store it in `Options` and read only your own sub-struct (`EphysReader.readerOptions(options, "MyFormat")`). An empty reader (`MyReader()`) must be constructible |
| `Kind` (constant) | a short string stored in the manifest, e.g. `"intan"`, `"binary"`, `"openephys"`, `"tdt"` |
| `discoverFiles()` | inventory the folder: `Files`, `NumFiles`, `RecordingFormat`, `AcqDate` |
| `refreshMetadata()` | header-only metadata; no amplifier data read |
| `streamPlan(Files=, MaxChunkSamples=)` | the chunks to stream: a struct array with `kind`, `name`, `file`, `sampleOffset` (global, 0-based) and `nSamples`. A `NaN` sample count forces serial processing |
| `readChunkUV(chunk)` | one chunk as `[nSamples x nChannels]` double **microvolts**, all channels; empty means "skip this chunk" |
| `readData(...)` | the whole recording as the universal struct, accepting `Files`, `KeepChannels`, `IncludeADC`, `IncludeAux`, `Concatenate`, `ProgressFcn`, `Precision`. Key `events` by each line's **native** name (`EphysReader.eventKey`) and return `digInNames` / `digInNativeNames`; `EphysDataset` does the naming (`LabelField`, `LineNames`) |
| `claims(folder)` (static) | true when this reader handles that folder |
| `findRecordingFolders(root, recursive, options, files)` (static) | every folder it claims under a root; with `recursive` false, only the root and the folders directly in it. `files` is `listTree(root, recursive)`, the folder listing already made: filter it with `matchFiles(files, "*.myext")` rather than walking the tree again |

Optional: `supportsRandomAccess()` + `readWindowUV(sampleOffset, nSamp)` (bounded random access, used by the spike detector and the Visualize tab); `readDigitalEvents(ProgressFcn=)` (the digital lines without the amplifier data; the default reads one channel through `readData`); `storageFormat()` (how the samples are stored, below).

The universal data struct `readData` returns (`amplifier`, `Fs`, `t`, `channelNames`, `nativeNames`, `events`, `boardADC` / `aux` / `auxFs`, `files`, `units`, ...) is listed in the help of `EphysReader`.

### Skeleton

```matlab
classdef MyReader < EphysReader                  % pipeline/@MyReader/MyReader.m
    properties (Constant)
        Kind = "my"
    end
    methods
        function obj = MyReader(folder, options)
            arguments
                folder (1,1) string = ""
                options struct = struct()       % the config's Acquisition section
            end
            obj.Options = options;
            if folder == ""; return; end        % an empty reader must be constructible
            obj.Folder = folder;
            [~, leaf] = fileparts(char(folder));
            obj.Name = string(leaf);
        end
        discoverFiles(obj)
        refreshMetadata(obj)
        plan = streamPlan(obj, opts)
        X = readChunkUV(obj, chunk)
        data = readData(obj, opts)
    end
    methods (Static)
        tf = claims(folder)
        folders = findRecordingFolders(root, recursive, options, files)
    end
end
```

`BinaryReader` (`pipeline/@BinaryReader`) is the shortest complete example to copy from.

### Registering it

```matlab
EphysReader.register("MyReader");     % once per MATLAB session, before scanning
EphysReader.readerClasses()
```

The registry is a session-scoped list: the built-in readers (`IntanReader`, `BinaryReader`, `OpenEphysReader`, `TDTReader`) are asked first, then the registered ones, so a new reader cannot take over folders a built-in reader already claims. `EphysReader.forFolder(folder, Options=)` builds the first claimant as `MyReader(folder, options)`. Register it in your `startup.m` or at the top of your scripts. `forFolder` catches any error a reader throws and turns it into an `EphysReader:ReaderFailed` warning, so a broken `claims` silently means "not mine".

Keep anything a reader caches `Transient`: a dataset (with its reader) is copied to parallel-pool workers.

### Making sorting work

A reader needs nothing extra to be sorted: `EphysDataset.runKilosort` streams the recording into a `.bin` through `streamPlan` / `readChunkUV` (`toBin`, with the artifact periods erased and the common reference subtracted) and runs Kilosort4 on that file, so every reader sorts the same way and the Python environment never reads the recording. The probe's `chanMap` indexes `.bin` rows, not `ChannelNumbers`.

Override `storageFormat()` so the `.bin` keeps the recording's resolution. It returns `gainUV` (`[1 x NumChannels]` microvolts per stored unit), `class` (`"int16"`, `"single"`, ...) and `offset` (stored units subtracted before the gain). `EphysDataset.binScale` then writes the `.bin` at 1 / `gainUV` units per µV when every channel has the same gain and the samples map one-to-one onto `int16` (`int16` with offset 0, `uint16` with offset 32768, or `int8`): the `.bin` holds the recording's own integers. Otherwise, or without the override, the `.bin` gets the default 1/0.195 units per µV and the sidecar's `scale_source` says why.

### Trying it

```matlab
EphysReader.register("MyReader");
ds = EphysDataset("D:\EPHYS\SUBJ-ID-1255\rec1");
ds.RecordingFormat, ds.Fs, ds.NumChannels, ds.NumSamples, ds.DigInNames
d = ds.readData();                    % the universal struct: microvolts, events keyed by line name
E = ds.digitalEvents();               % the lines the pipeline sees
```

Compare `readData` with the same samples read through `streamPlan` + `readChunkUV` (and `readWindowUV`, if you implemented it): they must agree sample for sample. To have a recording of known content to compare against, write the same data as a universal binary recording ([above](#converting-data-you-have-in-matlab)) or with `makeSyntheticRecording` ([Synthetic test data](Synthetic-Test-Data)).
