Nothing above the reader layer knows about any acquisition system. Two systems are read out of the box: **Intan** RHD recordings (`IntanReader`) and **Open Ephys GUI** sessions in all three of its record engines (`OpenEphysReader`, [below](#open-ephys-sessions)). Any other system can feed the pipeline in one of two ways:

1. **Convert the recording to the universal binary format** — a flat binary file plus a `recording.json` descriptor. Nothing to program;
2. **Write a reader class** for the format you already have, so no conversion is needed. See [Extending the pipeline](Extending-the-Pipeline#adding-an-acquisition-reader).

Once a folder is recognized, everything works: scanning, artifacts, sorting through SpikeInterface, derived signals, spike detection, exports and the GUI.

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

Only `recording.json` marks a folder as a recording, so the `.bin` + sidecar that `toBin` writes into an output folder is never mistaken for one.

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
| Sorting through SpikeInterface | yes: the driver reads the flat file with `read_binary` using the descriptor's dtype, channel count, rate, gain and offset, and names the channels by their channel numbers |
| Native Kilosort4 (`Sorting.Engine = "kilosort"`) | yes: the recording is written to a `.bin` first |
| Auxiliary (accelerometer) inputs, board ADC | no: the format has amplifier and digital channels only |

## Checking a converted recording

```matlab
ds = EphysDataset(folder);
ds.RecordingFormat, ds.Fs, ds.NumChannels, ds.NumSamples, ds.DigInNames
d  = ds.readData();
plot(d.t(1:3000), d.amplifier(1:3000, 1));       % microvolts
ds.digitalEvents().events                         % the lines the pipeline sees
```

To be sure a sorting run will read it, write a dry run and check it in the sorting environment:

```matlab
ds.ProbeFile = "C:\src\ephys_analysis\pipeline\probes\linear16_example.json";
ds.PythonExe = "C:\Users\me\miniconda3\envs\kilosort\python.exe";
res = ds.runSpikeInterface(DryRun=true);
```

then run the printed driver with `--check` ([Python drivers](Python-Drivers)).

## Generating test data in this format

```matlab
T = makeSyntheticRecording("D:\scratch\demo_binary", Format="binary", Fs=20000, NumChannels=8);
```

See [Synthetic test data](Synthetic-Test-Data).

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
- **Sorting.** Both Kilosort4 engines read all three formats. The SpikeInterface engine needs `h5py` in the sorting environment for NWB (`conda install -n kilosort h5py`); the native engine does not ([Python drivers](Python-Drivers)).
- In `"separate"` mode the session's Epsych2 file is in the session folder, not the part folder, so the behavior step finds it through `Behavior.SearchDirs` by start time.

`makeSyntheticProject(root, Format="openephys-binary")` (or `"openephys-legacy"`, `"openephys-nwb"`) writes a complete synthetic Open Ephys project with the config above ([Synthetic test data](Synthetic-Test-Data)).
