Nothing above the reader layer knows about Intan. Any acquisition system can feed the pipeline in one of two ways:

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
| Sorting through SpikeInterface | yes: the driver reads the flat file with `read_binary` using the descriptor's dtype, channel count, rate, gain and offset |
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
