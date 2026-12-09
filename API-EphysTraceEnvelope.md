`EphysTraceEnvelope` is the min / max of one [`EphysTraceSource`](API-EphysTraceSource) over blocks of samples, at several block sizes (levels, each 4 times coarser than the one before), so the [Visualize tab](Visualize-Tab) can draw a view of any width, up to the whole recording, from a few thousand blocks, and its overview strip can show the signal itself. [`EphysTraceViewer`](API-EphysTraceViewer) keeps one per source it shows. It is built once, in the background (`start`: on `backgroundPool` threads for the recording and the `.bin`, on a timer for a derived signal; `build` blocks), and cached next to the dataset's outputs as `<Name>_envelope_<what>.dat` (`<what>`: `recording`, `recording_car` / `recording_cmr`, `bin`, `LFP`, `MUA`, `SPIKE` or `AUX`). The file's header holds a fingerprint of the source (its files with their sizes and modified times, the reference, the `.bin`'s scale) and the block sizes; a file that does not match, or is not whole, is never read and is built again. The layout is in [File formats](File-Formats#signal-envelope-name_envelope_whatdat). The files are display caches: the [Clean up tab](Clean-Up-Tab) removes them by default (kind `"envelope"`), and the tab builds one again when it next shows the signal.

```matlab
env = EphysTraceEnvelope(src);       % src: an EphysTraceSource
env.start();                         % build it in the background
[mn, mx] = env.read(level, k0, n, cols);
```

**Source:** [`pipeline/EphysTraceEnvelope.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/EphysTraceEnvelope.m)

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [pipeline/EphysTraceEnvelope.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/EphysTraceEnvelope.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Public methods](#public-methods)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [EphysTraceEnvelope.EphysTraceEnvelope](#ephystraceenvelopeephystraceenvelope)
  - [EphysTraceEnvelope.blocksFor](#ephystraceenvelopeblocksfor)
  - [EphysTraceEnvelope.blockSizes](#ephystraceenvelopeblocksizes)
  - [EphysTraceEnvelope.build](#ephystraceenvelopebuild)
  - [EphysTraceEnvelope.cancel](#ephystraceenvelopecancel)
  - [EphysTraceEnvelope.delete](#ephystraceenvelopedelete)
  - [EphysTraceEnvelope.fileFor](#ephystraceenvelopefilefor)
  - [EphysTraceEnvelope.isReady](#ephystraceenvelopeisready)
  - [EphysTraceEnvelope.levelFor](#ephystraceenvelopelevelfor)
  - [EphysTraceEnvelope.read](#ephystraceenveloperead)
  - [EphysTraceEnvelope.rebind](#ephystraceenveloperebind)
  - [EphysTraceEnvelope.reduceSpan](#ephystraceenvelopereducespan)
  - [EphysTraceEnvelope.start](#ephystraceenvelopestart)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Source` | = `[]` | SetAccess=private | the EphysTraceSource |
| `SourceKey` | `(1,1) string` = `""` | SetAccess=private | Source.key() when it was made (or rebound) |
| `File` | `(1,1) string` = `""` | SetAccess=private | the cache file |
| `Fingerprint` | `(1,1) string` = `""` | SetAccess=private | JSON: what the blocks depend on |
| `Blocks` | `(1,:) double` = `double.empty(1, 0)` | SetAccess=private | samples per block of each level, finest first |
| `NumBlocks` | `(1,:) double` = `double.empty(1, 0)` | SetAccess=private | blocks of each level |
| `State` | `(1,1) string` = `"missing"` | SetAccess=private | "missing" \| "building" \| "ready" \| "failed" \| "stale" |
| `Progress` | `(1,1) double` = `0` | SetAccess=private | share of the source built (0 .. 1) |
| `Message` | `(1,1) string` = `""` | SetAccess=private | why it failed or stopped, or how long it took |
| `OnThreads` | `(1,1) logical` = `false` | SetAccess=private | the build runs on backgroundPool |
| `ProgressFcn` | = `[]` |  | f(env) after each span |
| `DoneFcn` | = `[]` |  | f(env) when a build ends ("ready" or "failed") |
| `PieceValues` | `(1,1) double` = `2^23` |  | samples x channels read at once |
| `Period` | `(1,1) double` = `0.05` |  | pause between the ticks of a timer build (s) |
| `Schema` | = `"ephys-envelope/1"` | Constant |  |
| `Magic` | = `'EPHYSENV'` | Constant | the file's first 8 bytes |
| `Factor` | = `4` | Constant | blocks of a level in one block of the next |
| `MaxLevelBlocks` | = `4096` | Constant | the coarsest level has no more blocks |
| `MinBaseBlocks` | = `2048` | Constant | level 1 has at least these (a short source) |
| `MaxBaseValues` | = `2^24` | Constant | level 1 holds at most these blocks x channels |
| `FullReadValues` | = `2^27` | Constant | the widest full-rate read (EphysTraceViewer.MaxReadSamples) |
| `PlotPixels` | = `4096` | Constant | columns of the widest plot level 1 serves |
| `StripBlocks` | = `16384` | Constant | blocks of the one level of the ICA components' envelope (blocksFor) |
| `UseThreads` | `(1,1) logical` = `true` | Access=private |  |
| `Header` | `uint8` = `uint8.empty(1, 0)` | Access=private | the file's header bytes (a build) |
| `DataStart` | `(1,1) double` = `0` | Access=private | bytes before level 1 |
| `Checked` | = `[]` | Access=private | tic of the last look at the source's file |
| `Spans` | = `zeros(0, 2)` | Access=private | rows [a z) of each span to build |
| `Next` | `(1,1) double` = `0` | Access=private | the step to take next (0: size the file) |
| `Partial` | `(1,1) string` = `""` | Access=private | the file being written |
| `Future` | = `[]` | Access=private | the background step under way |
| `StepId` | `(1,1) double` = `0` | Access=private | its number: a later one (or a cancel) makes it stale |
| `Timer` | = `[]` | Access=private |  |
| `Started` | = `[]` | Access=private |  |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = EphysTraceEnvelope(src, opts)`](#ephystraceenvelopeephystraceenvelope) | Min / max pyramid of one EphysTraceSource, cached next to the dataset's outputs. |

#### Public methods

| Method | Description |
| --- | --- |
| [`build(obj)`](#ephystraceenvelopebuild) | Build the envelope here, blocking (nothing when it is ready). |
| [`cancel(obj)`](#ephystraceenvelopecancel) | Stop a build: its partial file is deleted, State "missing" again. |
| [`delete(obj)`](#ephystraceenvelopedelete) |  |
| [`tf = isReady(obj)`](#ephystraceenvelopeisready) | True when the cache file holds this envelope (State "ready"). |
| [`L = levelFor(obj, b)`](#ephystraceenvelopelevelfor) | The coarsest level whose blocks are no longer than B samples (1 when none is). |
| [`[mn, mx] = read(obj, level, k0, n, cols)`](#ephystraceenveloperead) | Blocks K0 .. K0+N-1 (0-based) of LEVEL, channels COLS: [n x numel(COLS)] single each. |
| [`tf = rebind(obj, src)`](#ephystraceenveloperebind) | Read SRC from now on when it is the same signal: TF false (nothing changed) when not. |
| [`start(obj)`](#ephystraceenvelopestart) | Build the envelope in the background; nothing when it is ready, being built or stale. |

#### Static methods

| Method | Description |
| --- | --- |
| [`blocks = blocksFor(src)`](#ephystraceenvelopeblocksfor) | The samples per block of SRC's envelope when none are given: the constructor's default. |
| [`blocks = blockSizes(nSamples, nChannels)`](#ephystraceenvelopeblocksizes) | Samples per block of each level for a source of NSAMPLES rows of NCHANNELS. |
| [`file = fileFor(src)`](#ephystraceenvelopefilefor) | The cache file of SRC's envelope. |
| [`[MN, MX] = reduceSpan(src, a, z, blocks, pieceValues)`](#ephystraceenvelopereducespan) | Rows [A, Z) of SRC as the min / max of every block of each level. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `done = allocate(file, header, total, most)` | Hidden, Static | Grow FILE (HEADER, then zeros) towards TOTAL bytes, by at most MOST bytes. |
| `check(obj)` | private | State "ready" when File holds this envelope: its fingerprint, and all of it. |
| `deletePartial(obj)` | private | Delete the partial file (a file still held by a step being |
| `fail(obj, ME)` | private |  |
| `fp = fingerprintOf(obj, src)` | private |  |
| `finish(obj)` | private | The partial file becomes the cache file. |
| `p = levelStart(obj, level)` | private | The byte where LEVEL's first block starts. |
| `planSpans(obj, from)` | private | Spans of whole coarsest blocks from row FROM: about 2^25 samples |
| `prepare(obj)` | private | A new build: the header, the partial file's name, the spans. |
| `H = readHeader(file)` | private, Static | The decoded header of FILE with dataStart (bytes before level 1), or []. |
| `spanBuilt(obj, k, MN, MX)` | private | Write span K's blocks into the partial file; the last one finishes it. |
| `startTimer(obj)` | private |  |
| `stepDone(obj, g, k, id)` | Hidden | Background step K (number ID) ended (0: the file sized, else span K reduced); take the next. |
| `stopTimer(obj)` | private |  |
| `stopWork(obj)` | private | Stop the timer and the background step; delete the partial file. |
| `submit(obj, k)` | private | Step K on backgroundPool (0: size the file), or finish after the last span. |
| `tick(obj)` | Hidden | One step of a timer build: size the file a piece at a time, then a span. |
| `n = totalBytes(obj)` | private |  |

#### Method details

##### EphysTraceEnvelope.EphysTraceEnvelope

```matlab
obj = EphysTraceEnvelope(src, opts)
```

Min / max pyramid of one EphysTraceSource, cached next to the dataset's outputs.

Source: [pipeline/EphysTraceEnvelope.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/EphysTraceEnvelope.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` | `(1,1) EphysTraceSource` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `File` | `(1,1) string` | `""` |  |
| `Blocks` | `(1,:) double` | `[]` |  |
| `UseThreads` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  The Visualize tab's viewer (EphysTraceViewer) reads a view at full
  rate, so a view of the samples is at most MaxReadSamples (2^27
  samples x channels, about 70 s of 64 channels at 30 kHz) wide. An
  envelope holds the min and max of every channel over blocks of
  samples, the blocks growing level by level, so a view of any width -
  the whole recording - is drawn from a few thousand blocks, and the
  overview strip can show the signal itself:

    env = EphysTraceEnvelope(src);      % src: an EphysTraceSource
    env.start();                         % build it in the background
    env.build();                         % or here, blocking
    [mn, mx] = env.read(level, k0, n, cols);

  Levels
  ------
  Level 1 has blocks of Blocks(1) samples; each further level takes
  the min / max of Factor (4) blocks of the one before, up to the
  first level of at most MaxLevelBlocks (4096) blocks. Block k (0-based)
  of a level of B samples holds rows k*B .. k*B+B-1 (0-based) of every
  channel (the last block what is left) and is drawn at its first
  sample, k*B/Fs s, as the viewer draws a bin. Blocks(1) is a power of
  two (blockSizes): about one block per pixel column of a 4096-pixel
  plot for a view just wider than one full-rate read, coarser when
  level 1 would hold more than 2^24 blocks x channels (128 MB), finer
  when it would have fewer than 2048 blocks (a short source). A view
  is drawn from the coarsest level whose blocks are no longer than the
  samples of one pixel column (levelFor). The ICA components' activity
  (EphysTraceSource.components), drawn only on the overview strip, has
  one level of about StripBlocks (16384) blocks instead (blocksFor).

  The cache file
  --------------
  One per source (fileFor), next to the dataset's other outputs:
  <outputFolder>/<Name>_envelope_<what>.dat, <what> "recording" (as
  stored), "recording_car" / "recording_cmr" (with the dataset's
  common reference, as every step reads it), "bin" (the Sorting .bin),
  the signal's type (LFP, MUA, SPIKE, AUX) or "components" (the ICA
  components' activity, EphysTraceSource.components; its fingerprint
  holds the model's key, so another model writes over it). Its JSON header holds the
  Fingerprint: the source's stamp (its files with their sizes and
  modified times, rows, channels, rate, the reference subtracted and
  its channels, the .bin's scale) and the block sizes. A file whose
  fingerprint does not match is never read: State is then "missing"
  and a build writes a new one in its place. The layout is in
  documentation/file-formats.md.

  Building
  --------
  start() builds it without blocking MATLAB, a span of the source at a
  time: on a thread of backgroundPool (parfeval) for the recording and
  the .bin, else (a signal: h5read does not run on a thread) a span per
  tick of a timer, which leaves MATLAB free between ticks. A span is
  read through the source's own read() - so the reference and the
  .bin's filled artifact periods are those the viewer draws at full
  rate - in pieces of at most PieceValues samples x channels, each
  reduced at once, so the memory used stays bounded whatever the
  length. MATLAB writes the blocks into <file>.<token>.partial, renamed
  to the file once the last span is in, so the file is always whole.
  ProgressFcn(env) hears each span, DoneFcn(env) the end (State
  "ready" or "failed"). cancel() stops a build and deletes its partial
  file, and so does deleting the object. build() builds it here,
  blocking. isReady() looks at the cache file and the .bin or extract
  file again (at most once a second): the cache file removed (Clean
  up's "envelope" kind) or the source written again since, the
  envelope is "stale" and the viewer makes a new one. The recording's
  files and the ICA model are not looked at again (a new model is a
  new source, with another key).

  See also EphysTraceViewer, EphysTraceSource.stamp, backgroundPool.

Constructor:
  The envelope of SRC: State "ready" when its cache file holds it.
    Options: File (default fileFor(SRC)); Blocks, the samples
    per block of each level, B * Factor.^(0:L-1) for a whole B
    (default blocksFor(SRC)); UseThreads (default true: the
    recording and the .bin are built on backgroundPool; false:
    on a timer, as a signal is).
```

</details>

##### EphysTraceEnvelope.blocksFor

```matlab
blocks = blocksFor(src)
```

The samples per block of SRC's envelope when none are given: the constructor's default.

<details><summary>Help text</summary>

```text
  blockSizes for every kind but "components" (the ICA
  components' activity, EphysTraceSource.components), which
  only the overview strip draws and Go to peak searches: one
  level of floor(NumSamples / StripBlocks) samples a block
  (about 16384 blocks, a sample a block for a recording
  shorter than that), never fewer blocks than the coarsest
  level of blockSizes has, so its file stays a few MB. The
  app and the precompute (SessionPrecompute) both take it, so
  either one's file serves the other.
```

</details>

##### EphysTraceEnvelope.blockSizes

```matlab
blocks = blockSizes(nSamples, nChannels)
```

Samples per block of each level for a source of NSAMPLES rows of NCHANNELS.

<details><summary>Help text</summary>

```text
  Level 1: a power of two, FullReadValues / nChannels /
  PlotPixels (a view just wider than one full-rate read gets
  about a block per pixel column of the widest plot), no
  coarser than nSamples / MinBaseBlocks, but at least
  nChannels * nSamples / MaxBaseValues (the size of level 1).
  Each further level is Factor times coarser, up to the first
  with at most MaxLevelBlocks blocks.
```

</details>

##### EphysTraceEnvelope.build

```matlab
build(obj)
```

Build the envelope here, blocking (nothing when it is ready).

##### EphysTraceEnvelope.cancel

```matlab
cancel(obj)
```

Stop a build: its partial file is deleted, State "missing" again.

##### EphysTraceEnvelope.delete

```matlab
delete(obj)
```

##### EphysTraceEnvelope.fileFor

```matlab
file = fileFor(src)
```

The cache file of SRC's envelope.

<details><summary>Help text</summary>

```text
  <outputFolder>/<Name>_envelope_<what>.dat for a source of a
  dataset; for a bare file, beside it (<stem>_envelope_<what>.dat).
```

</details>

##### EphysTraceEnvelope.isReady

```matlab
tf = isReady(obj)
```

True when the cache file holds this envelope (State "ready").

<details><summary>Help text</summary>

```text
  Looked at again at most once a second: the cache file removed
  (by Clean up, say), or the .bin or extract file read written
  again since the envelope was made, it is out of date (State
  "stale"). The recording's files are not looked at (the
  recording and the ICA components: a recording is not written
  again, and it may be many files).
```

</details>

##### EphysTraceEnvelope.levelFor

```matlab
L = levelFor(obj, b)
```

The coarsest level whose blocks are no longer than B samples (1 when none is).

##### EphysTraceEnvelope.read

```matlab
[mn, mx] = read(obj, level, k0, n, cols)
```

Blocks K0 .. K0+N-1 (0-based) of LEVEL, channels COLS: [n x numel(COLS)] single each.

<details><summary>Help text</summary>

```text
  Clipped to the level. The envelope must be ready.
```

</details>

##### EphysTraceEnvelope.rebind

```matlab
tf = rebind(obj, src)
```

Read SRC from now on when it is the same signal: TF false (nothing changed) when not.

<details><summary>Help text</summary>

```text
  The same signal: SRC's envelope would be this one (the same
  file and fingerprint), e.g. a source made again by Reload data.
```

</details>

##### EphysTraceEnvelope.reduceSpan

```matlab
[MN, MX] = reduceSpan(src, a, z, blocks, pieceValues)
```

Rows [A, Z) of SRC as the min / max of every block of each level.

<details><summary>Help text</summary>

```text
  MN{L}, MX{L}: [nBlocks x NumChannels] single for level L of
  BLOCKS (A a multiple of the coarsest block, so every block but
  the source's last is whole). The rows are read through
  src.readMinMax in pieces of whole level-1 blocks of at most
  PIECEVALUES samples x channels. It runs on a thread worker for
  the sources that can (EphysTraceSource.threadSafe).
```

</details>

##### EphysTraceEnvelope.start

```matlab
start(obj)
```

Build the envelope in the background; nothing when it is ready, being built or stale.
