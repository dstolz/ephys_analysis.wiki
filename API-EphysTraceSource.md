`EphysTraceSource` is one continuous signal of a dataset, read a window at a time: the recording itself (through the dataset's reader, as stored or with the dataset's common reference, as every step reads it), the Kilosort4 `.bin` the Sorting step wrote, or one derived signal of the Signals step (LFP, MUA, SPIKE, AUX). Every kind answers `src.read(r0, n)`, rows `r0 .. r0+n-1` (0-based) of every channel in microvolts, reading only those rows from disk wherever the format allows it, so a window of a long recording costs about what the window holds. Row k (1-based) is at (k − 1)/Fs on the recording's clock, as sorted spike times and the artifact periods are. It is what the [Visualize tab](Visualize-Tab)'s [`EphysTraceViewer`](API-EphysTraceViewer) draws and what an [`EphysTraceEnvelope`](API-EphysTraceEnvelope) summarizes; `stamp` is the fingerprint an envelope is checked against.

```matlab
S   = EphysTraceSource.forDataset(ds);       % every kind the dataset has
src = EphysTraceSource.recording(ds);
src = EphysTraceSource.binFile(ds);          % or binFile(file) for any .bin
src = EphysTraceSource.signal(file, "LFP");
X   = src.read(0, 30000);                    % the first 30000 rows
```

**Source:** [`pipeline/EphysTraceSource.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/EphysTraceSource.m)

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
  - [EphysTraceSource.appliedICA](#ephystracesourceappliedica)
  - [EphysTraceSource.appliedReference](#ephystracesourceappliedreference)
  - [EphysTraceSource.binFile](#ephystracesourcebinfile)
  - [EphysTraceSource.binMinMax](#ephystracesourcebinminmax)
  - [EphysTraceSource.clearCache](#ephystracesourceclearcache)
  - [EphysTraceSource.components](#ephystracesourcecomponents)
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
| `Kind` | `(1,1) string` = `""` | SetAccess=private | "recording" \| "bin" \| "signal" \| "components" |
| `Name` | `(1,1) string` = `""` | SetAccess=private | "Recording", "Sorting .bin", "LFP", "ICA components", ... |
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
| `ReadValues` | `(1,1) double {mustBePositive}` = `2^23` |  | Components only: the most recording samples x channels one read of the recording takes; a longer read() is made of such pieces, so the memory it uses stays bounded whatever few components it returns. |
| `Duration` |  | Dependent | NumSamples / Fs (s) |
| `Bin` | = `struct()` | Access=private | dtype, bytes, scale, offset |
| `H5Path` | `(1,1) string` = `""` | Access=private | dataset inside a -v7.3 extract |
| `SignalType` | `(1,1) string` = `""` | Access=private |  |
| `Loaded` | = `[]` | Access=private | a -v7 extract's signal, once loaded |
| `Plan` | = `[]` | Access=private | streamPlan (readers without random access) |
| `PlanStarts` | = `[]` | Access=private | first row of each chunk |
| `Chunks` | = `struct('index', {}, 'key', {}, 'X', {})` | Access=private | most recent last |
| `Model` | = `[]` | Access=private | components: key, nFitted, channels, mean and W (single) |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = EphysTraceSource()`](#ephystracesourceephystracesource) | One continuous signal of a dataset, read a window at a time. *(no explicit constructor)* |

#### Public methods

| Method | Description |
| --- | --- |
| [`[h, nRemoved] = appliedICA(obj)`](#ephystracesourceappliedica) | What decides the ICA projection read() takes out: a hash H, and the number of components removed. |
| [`[mode, ch, local] = appliedReference(obj)`](#ephystracesourceappliedreference) | The common reference read() subtracts: "car" \| "cmr" over channels CH, or "none". |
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
| [`src = components(ds, st)`](#ephystracesourcecomponents) | The activity of each component of the ICA model ST of dataset DS, one column each. |
| [`[S, skipped] = forDataset(ds, opts)`](#ephystracesourcefordataset) | Every source a dataset has: recording, .bin, signals. |
| [`src = recording(ds, opts)`](#ephystracesourcerecording) | The dataset's recording, read through its reader. |
| [`src = signal(file, type, opts)`](#ephystracesourcesignal) | Derived signal TYPE ("LFP" \| "MUA" \| "SPIKE" \| "AUX") of an extract file. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `C = chunk(obj, i)` | private | I of the stream plan as single, from memory when it was read lately. |
| `X = readBin(obj, r0, n)` | private | Read in the stored type and convert once: several times faster |
| `raw = readBinRaw(obj, r0, n)` | private | Rows r0 .. r0+n-1 of the .bin as stored, [nChan x n]. |
| `X = readComponents(obj, r0, n)` | private | The components' activity over rows r0 .. r0+n-1: the recording |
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
                 Reference "pipeline" reads it with the dataset's ICA
                 denoising and common reference (as every step reads
                 it), "none" as stored (no ICA either).
    "bin"        the int16 .bin (EphysDataset.toBin): channel-major
                 samples, read with fread, microvolts = (raw - offset) /
                 scale from its JSON sidecar. It is what Kilosort4
                 sorted: artifact periods filled, the common reference
                 subtracted when one was on.
    "signal"     Y.<TYPE> of an extract file (EphysDataset.toMat). A
                 -v7.3 file is HDF5 and its rows are read with h5read;
                 a -v7 file is loaded once and kept.
    "components" the activity of each component of an ICA model
                 (EphysDataset.prepareICA's state), one column per
                 component: the recording as stored (readWindowUV,
                 Reference=false: no ICA, no reference), its fitted
                 channels less the model's mean, times U.' .* g with
                 g = sqrt(mean(A.^2, 1)). Column k is then component
                 k's contribution to the fitted channels in
                 microvolts, as its RMS across them, signed. A long
                 read is taken in pieces of at most ReadValues
                 samples x recording channels. The strip under the
                 app's Artifacts plot draws where they are active from
                 its envelope; the Visualize tab does not list it
                 (forDataset leaves it out).

  Row k (1-based) of every kind is at (k-1)/Fs seconds on the
  recording's clock, as sorted spike times and the artifact periods.
  RecordingChannels gives the recording channel (1-based) each column
  holds, so probe layouts and the peak channels of sorted units apply
  to any kind (NaN for AUX inputs and ICA components).

  Sources are built with the static constructors:

    S   = EphysTraceSource.forDataset(ds)    every kind the dataset has (not the components)
    src = EphysTraceSource.recording(ds)
    src = EphysTraceSource.binFile(ds)       or binFile(file) for any .bin
    src = EphysTraceSource.signal(file, "LFP")
    src = EphysTraceSource.components(ds)    or components(ds, st) for the model ST

  Nothing is ever written, and no file is held open between reads.
  stamp() says what read() depends on (the files with their sizes and
  times, the reference, the ICA model), so a cache of it - the min /
  max envelope of EphysTraceEnvelope - knows when it is out of date.

  See also EphysTraceViewer, EphysTraceEnvelope, EphysDataset.readWindowUV,
  EphysDataset.toBin, EphysDataset.toMat, DatasetOutputs.
```

</details>

##### EphysTraceSource.appliedICA

```matlab
[h, nRemoved] = appliedICA(obj)
```

What decides the ICA projection read() takes out: a hash H, and the number of components removed.

<details><summary>Help text</summary>

```text
  H is "" (and NREMOVED 0) unless the recording is read
  "pipeline", its dataset has ICA on and a component is
  removed (EphysDataset.icaHash not "") or may be (ICA.Selection
  "auto", a dataset never chosen for: ICARemove empty,
  ICARemoveSource "" and ICAModelKey "", which the first read
  suggests for); the other kinds carry the recording as stored
  or already denoised in their samples. Otherwise H hashes
  icaHash (the model the choice was made on and ICARemove),
  ICARemoveSource, the ICA options that decide the model
  (EphysDataset.icaModelOptions, as the model's fingerprint
  takes them) and the channels fitted (all but
  excludedChannels), and while the first read is still to
  suggest, ICA.LineHz and the Suggest_* rules too (the rules
  pick from the measures a model fitted at that read takes at
  LineHz). That is what decides the model and the choice, so a
  fit option or channel change changes H at once, before
  read() fits again and settles the choice
  (EphysDataset.prepareICA). What keeps the model and the
  choice does not change H: ICA.MaxIterations, Device,
  Selection (it is "auto" whenever the first read suggests),
  a Tolerance equal to the method's own, and LineHz and the
  rules once a choice is made. The fit is deterministic, so
  the same H means the same projection, and a cache keyed on
  it (key, stamp; the stamp also has the files' times) is not
  served after the model or the choice changes. (A suggested
  choice whose model a fit option replaced is suggested again
  at the next read, under the rules then in force, which H
  does not hold; that read settles the new choice, and H
  changes with it.) Nothing is fitted, read or written here: a
  key is built on every redraw. NREMOVED is numel(ICARemove):
  0 with H not "" while the first read is still to suggest
  them.

  See also appliedReference, EphysDataset.icaHash, EphysDataset.prepareICA.
```

</details>

##### EphysTraceSource.appliedReference

```matlab
[mode, ch, local] = appliedReference(obj)
```

The common reference read() subtracts: "car" \| "cmr" over channels CH, or "none".

<details><summary>Help text</summary>

```text
  The recording read "pipeline" takes the dataset's own
  (ArtifactConfig.Reference over referenceChannels, as every
  step reads it); the other kinds carry theirs in their
  samples, so read() subtracts none. LOCAL is the dataset's
  LocalReferenceMap while ArtifactConfig.LocalReference is on
  (subtracted first, EphysDataset.applyLocalReference), else [].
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

##### EphysTraceSource.components

```matlab
src = components(ds, st)
```

The activity of each component of the ICA model ST of dataset DS, one column each.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `ds` | `(1,1) EphysDataset` | *(required)* |  |
| `st` |  | `ds.ICAState` |  |

<details><summary>Help text</summary>

```text
  SRC = EphysTraceSource.components(DS) takes DS.ICAState;
  components(DS, ST) the model ST (EphysDataset.prepareICA's
  state: U [nComp x nFitted], A [nFitted x nComp], mean [1 x
  nFitted], channels, the recording channels of U's columns,
  and key), e.g. the one the ICA components window shows.
  Column k ("IC<k>", microvolts) is component k's contribution
  to the fitted channels as its RMS across them, signed: the
  recording as stored less the mean, times U.' .* g, g =
  sqrt(mean(A.^2, 1)). Nothing is fitted or read here. Error
  EphysTraceSource:NoRandomAccess when DS's reader cannot read
  a window of the recording, EphysTraceSource:NoModel when ST
  is not such a model of DS's channels.
```

</details>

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
  SPIKE and AUX (DatasetOutputs.signalFile). Not the ICA
  components (components): they are not a signal to view. A
  source that cannot be opened is left out: SKIPPED says why, one string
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
  subtracted (appliedReference, the local one included) and the
  ICA components removed (appliedICA) or the .bin's type, scale and
  offset, or for the components the recording's files and the
  model's key. A file written again changes it.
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
  for each thread would be as large). Not the recording read
  "pipeline" while its ICA model and choice are not settled
  (appliedICA not "" and ICAState not the model of ICAModelKey):
  a thread works on a copy of the dataset, so each would fit
  the model again and settle the choice on its copy only. The
  components are (they read the recording as the recording
  read "none" does, through a reader with random access: no
  ICA is applied and nothing is fitted; the model is the
  source's own).
```

</details>
