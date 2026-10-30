`EphysTraceSource` is one continuous signal of a dataset, read a window at a time: the recording itself (through the dataset's reader, as stored or with the dataset's common reference, as every step reads it), the Kilosort4 `.bin` the Sorting step wrote, or one derived signal of the Signals step (LFP, MUA, SPIKE, AUX). Every kind answers `src.read(r0, n)`, rows `r0 .. r0+n-1` (0-based) of every channel in microvolts, reading only those rows from disk wherever the format allows it, so a window of a long recording costs about what the window holds. Row k (1-based) is at (k − 1)/Fs on the recording's clock, as sorted spike times and the artifact periods are. It is what the [Visualize tab](Visualize-Tab)'s [`EphysTraceViewer`](API-EphysTraceViewer) draws and what an [`EphysTraceEnvelope`](API-EphysTraceEnvelope) summarizes; `stamp` is the fingerprint an envelope is checked against.

```matlab
S   = EphysTraceSource.forDataset(ds);       % every kind the dataset has
src = EphysTraceSource.recording(ds);
src = EphysTraceSource.binFile(ds);          % or binFile(file) for any .bin
src = EphysTraceSource.signal(file, "LFP");
X   = src.read(0, 30000);                    % the first 30000 rows
```

**Source:** [`pipeline/EphysTraceSource.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/EphysTraceSource.m). Tested by [`test_EphysTraceViewer.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_EphysTraceViewer.m).

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [pipeline/EphysTraceSource.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/EphysTraceSource.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Public methods](#public-methods)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [EphysTraceSource.EphysTraceSource](#ephystracesourceephystracesource)
  - [EphysTraceSource.appliedReference](#ephystracesourceappliedreference)
  - [EphysTraceSource.binFile](#ephystracesourcebinfile)
  - [EphysTraceSource.binMinMax](#ephystracesourcebinminmax)
  - [EphysTraceSource.clearCache](#ephystracesourceclearcache)
  - [EphysTraceSource.forDataset](#ephystracesourcefordataset)
  - [EphysTraceSource.key](#ephystracesourcekey)
  - [EphysTraceSource.read](#ephystracesourceread)
  - [EphysTraceSource.readMinMax](#ephystracesourcereadminmax)
  - [EphysTraceSource.recording](#ephystracesourcerecording)
  - [EphysTraceSource.signal](#ephystracesourcesignal)
  - [EphysTraceSource.stamp](#ephystracesourcestamp)
  - [EphysTraceSource.threadSafe](#ephystracesourcethreadsafe)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Kind` | `(1,1) string` = `""` | SetAccess=private | "recording" \| "bin" \| "signal" |
| `Name` | `(1,1) string` = `""` | SetAccess=private | "Recording", "Sorting .bin", "LFP", ... |
| `Note` | `(1,1) string` = `""` | SetAccess=private | what the signal is, in words |
| `File` | `(1,1) string` = `""` | SetAccess=private | the file read ("" for the recording) |
| `Fs` | `(1,1) double` = `NaN` | SetAccess=private | sample rate (Hz) |
| `NumSamples` | `(1,1) double` = `0` | SetAccess=private | rows |
| `NumChannels` | `(1,1) double` = `0` | SetAccess=private | columns |
| `ChannelNames` | `(1,:) string` = `string.empty(1,0)` | SetAccess=private |  |
| `RecordingChannels` | `(1,:) double` = `double.empty(1,0)` | SetAccess=private | recording channel of each column |
| `Units` | `(1,1) string` = `"uV"` | SetAccess=private | "uV", or "V" for AUX inputs |
| `Dataset` | = `[]` | SetAccess=private | the EphysDataset it belongs to ([] = a bare file) |
| `Reference` | `(1,1) string {mustBeMember(Reference, ["pipeline" "none"])}` = `"pipeline"` |  | Recording only: |
| `ChunkCacheBytes` | `(1,1) double` = `1.5e9` |  | Recording chunks kept in memory for readers without random access (bytes). |
| `Duration` |  | Dependent | NumSamples / Fs (s) |
| `Bin` | = `struct()` | Access=private | dtype, bytes, scale, offset |
| `H5Path` | `(1,1) string` = `""` | Access=private | dataset inside a -v7.3 extract |
| `SignalType` | `(1,1) string` = `""` | Access=private |  |
| `Loaded` | = `[]` | Access=private | a -v7 extract's signal, once loaded |
| `Plan` | = `[]` | Access=private | streamPlan (readers without random access) |
| `PlanStarts` | = `[]` | Access=private | first row of each chunk |
| `Chunks` | = `struct('index', {}, 'key', {}, 'X', {})` | Access=private | most recent last |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = EphysTraceSource()`](#ephystracesourceephystracesource) | One continuous signal of a dataset, read a window at a time. *(no explicit constructor)* |

#### Public methods

| Method | Description |
| --- | --- |
| [`[mode, ch, wcar] = appliedReference(obj)`](#ephystracesourceappliedreference) | The common reference read() subtracts: "car" \| "cmr" \| "wcar" over channels CH, or "none". |
| [`clearCache(obj)`](#ephystracesourceclearcache) | Let go of the recording chunks and a loaded -v7 signal. |
| [`k = key(obj)`](#ephystracesourcekey) | Text that changes whenever what read() returns may change. |
| [`X = read(obj, r0, n)`](#ephystracesourceread) | Rows R0 .. R0+N-1 (0-based) of every channel, [n x NumChannels] single. |
| [`[mn, mx] = readMinMax(obj, r0, n, b, cols)`](#ephystracesourcereadminmax) | Min and max of every B rows of rows R0 .. R0+N-1, columns COLS. |
| [`S = stamp(obj)`](#ephystracesourcestamp) | What read() returns depends on, for a cache of it (EphysTraceEnvelope). |
| [`tf = threadSafe(obj)`](#ephystracesourcethreadsafe) | True when read() can run on a thread of backgroundPool. |

#### Static methods

| Method | Description |
| --- | --- |
| [`src = binFile(target)`](#ephystracesourcebinfile) | The int16 .bin the Sorting step wrote, or any toBin .bin. |
| [`[mn, mx] = binMinMax(X, b)`](#ephystracesourcebinminmax) | Min and max of every B rows of X (the last bin may be short). |
| [`[S, skipped] = forDataset(ds, opts)`](#ephystracesourcefordataset) | Every source a dataset has: recording, .bin, signals. |
| [`src = recording(ds, opts)`](#ephystracesourcerecording) | The dataset's recording, read through its reader. |
| [`src = signal(file, type, opts)`](#ephystracesourcesignal) | Derived signal TYPE ("LFP" \| "MUA" \| "SPIKE" \| "AUX") of an extract file. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `C = chunk(obj, i)` | private | I of the stream plan as single, from memory when it was read lately. |
| `X = readBin(obj, r0, n)` | private | Read in the stored type and convert once: several times faster |
| `raw = readBinRaw(obj, r0, n)` | private | Rows r0 .. r0+n-1 of the .bin as stored, [nChan x n]. |
| `X = readRecording(obj, r0, n)` | private |  |
| `X = readSignal(obj, r0, n)` | private |  |

#### Method details

##### EphysTraceSource.EphysTraceSource

```matlab
obj = EphysTraceSource()
```

One continuous signal of a dataset, read a window at a time.

Source: [pipeline/EphysTraceSource.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/EphysTraceSource.m)

<details><summary>Help text</summary>

```text
  An EphysTraceSource is what the app's Visualize tab (EphysTraceViewer)
  draws: the recording itself, the Kilosort4 .bin the Sorting step
  wrote, or one derived signal of the Signals step (LFP, MUA, SPIKE,
  AUX). Every kind answers the same question -

    X = src.read(r0, n)     rows r0 .. r0+n-1 (0-based) of every channel,
                            [n x NumChannels] single, in Units

  - reading only those rows from disk wherever the format allows it,
  so a window of a long recording costs about what the window holds:

    "recording"  the dataset's reader: readWindowUV for readers with
                 random access (every current reader), else the
                 streamPlan chunks holding the window, the last ones
                 kept in memory.
                 Reference "pipeline" reads it with the dataset's common
                 reference (as every step reads it), "none" as stored.
    "bin"        the int16 .bin (EphysDataset.toBin): channel-major
                 samples, read with fread, microvolts = (raw - offset) /
                 scale from its JSON sidecar. It is what Kilosort4
                 sorted: artifact periods filled, the common reference
                 subtracted when one was on.
    "signal"     Y.<TYPE> of an extract file (EphysDataset.toMat). A
                 -v7.3 file is HDF5 and its rows are read with h5read;
                 a -v7 file is loaded once and kept.

  Row k (1-based) of every kind is at (k-1)/Fs seconds on the
  recording's clock, as sorted spike times and the artifact periods.
  RecordingChannels gives the recording channel (1-based) each column
  holds, so probe layouts and the peak channels of sorted units apply
  to any kind (NaN for AUX inputs).

  Sources are built with the static constructors:

    S   = EphysTraceSource.forDataset(ds)    every kind the dataset has
    src = EphysTraceSource.recording(ds)
    src = EphysTraceSource.binFile(ds)       or binFile(file) for any .bin
    src = EphysTraceSource.signal(file, "LFP")

  Nothing is ever written, and no file is held open between reads.
  stamp() says what read() depends on (the files with their sizes and
  times, the reference), so a cache of it - the min / max envelope of
  EphysTraceEnvelope - knows when it is out of date.

  See also EphysTraceViewer, EphysTraceEnvelope, EphysDataset.readWindowUV,
  EphysDataset.toBin, EphysDataset.toMat, DatasetOutputs.
```

</details>

##### EphysTraceSource.appliedReference

```matlab
[mode, ch, wcar] = appliedReference(obj)
```

The common reference read() subtracts: "car" \| "cmr" \| "wcar" over channels CH, or "none".

<details><summary>Help text</summary>

```text
  The recording read "pipeline" takes the dataset's own
  (ArtifactConfig.Reference over referenceChannels, as every
  step reads it); the other kinds carry theirs in their
  samples, so read() subtracts none. WCAR is the weighted
  CAR's options (ArtifactConfig.ReferenceWCAR) for "wcar",
  else [].
```

</details>

##### EphysTraceSource.binFile

```matlab
src = binFile(target)
```

The int16 .bin the Sorting step wrote, or any toBin .bin.

<details><summary>Help text</summary>

```text
  binFile(DS) reads DS.BinFile; binFile(FILE) a .bin file. The
  JSON sidecar (<file>.json) gives the channel count, rate,
  type and scale; without one they come from the dataset.
```

</details>

##### EphysTraceSource.binMinMax

```matlab
[mn, mx] = binMinMax(X, b)
```

Min and max of every B rows of X (the last bin may be short).

##### EphysTraceSource.clearCache

```matlab
clearCache(obj)
```

Let go of the recording chunks and a loaded -v7 signal.

##### EphysTraceSource.forDataset

```matlab
[S, skipped] = forDataset(ds, opts)
```

Every source a dataset has: recording, .bin, signals.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `ds` | `(1,1) EphysDataset` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Outputs` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  S = EphysTraceSource.forDataset(DS) returns a 1 x k array, the
  recording first when its files can be read, then the .bin
  (DS.BinFile) when it exists, then the extract's LFP, MUA,
  SPIKE and AUX (DatasetOutputs.signalFile). A source that
  cannot be opened is left out: SKIPPED says why, one string
  each, or without that output a warning does
  (EphysTraceSource:Skipped). Outputs=OUT reuses a
  DatasetOutputs of DS instead of scanning again.
```

</details>

##### EphysTraceSource.key

```matlab
k = key(obj)
```

Text that changes whenever what read() returns may change.

##### EphysTraceSource.read

```matlab
X = read(obj, r0, n)
```

Rows R0 .. R0+N-1 (0-based) of every channel, [n x NumChannels] single.

<details><summary>Help text</summary>

```text
  Clipped to the source: fewer rows (possibly none) come back
  past its end, and R0 < 0 starts at row 0.
```

</details>

##### EphysTraceSource.readMinMax

```matlab
[mn, mx] = readMinMax(obj, r0, n, b, cols)
```

Min and max of every B rows of rows R0 .. R0+N-1, columns COLS.

<details><summary>Help text</summary>

```text
  [nBins x numel(COLS)] single each; the last bin may be short.
  The same as binMinMax(read(r0, n)(:, cols), b), but a .bin
  takes them on its stored integers, before any conversion.
```

</details>

##### EphysTraceSource.recording

```matlab
src = recording(ds, opts)
```

The dataset's recording, read through its reader.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `ds` | `(1,1) EphysDataset` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Reference` | `(1,1) string` | `"pipeline"` |  |

##### EphysTraceSource.signal

```matlab
src = signal(file, type, opts)
```

Derived signal TYPE ("LFP" \| "MUA" \| "SPIKE" \| "AUX") of an extract file.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |
| `type` | `(1,1) string` | *(required)* | `mustBeMember(type, ["LFP" "MUA" "SPIKE" "AUX"])` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Dataset` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  Dataset=DS names the channels as DS does when the file has no labels.
```

</details>

##### EphysTraceSource.stamp

```matlab
S = stamp(obj)
```

What read() returns depends on, for a cache of it (EphysTraceEnvelope).

<details><summary>Help text</summary>

```text
  The kind, the files read (name, bytes, modified time in whole
  seconds), the rate, rows and columns, and the reference
  subtracted (appliedReference) or the .bin's type, scale and
  offset. A file written again changes it.
```

</details>

##### EphysTraceSource.threadSafe

```matlab
tf = threadSafe(obj)
```

True when read() can run on a thread of backgroundPool.

<details><summary>Help text</summary>

```text
  The recording (through a reader with random access) and the
  .bin read with fopen / fread, which threads support. A
  signal is not: a -v7.3 extract is read with h5read, which
  they do not support, and a -v7 one is held in memory (a copy
  for each thread would be as large).
```

</details>
