`ChronuxDataset` is the connector between this pipeline's data and the [Chronux](http://chronux.org) toolbox: it hands Chronux's routines the arrays they expect together with a validated `params` struct, and reports exactly which samples, trials and spikes it passed on. The [dataset browser](API-DatasetBrowser)'s Chronux script (`S_DatasetBrowserToChronux.m`) wraps each dataset's whole signal and spikes in one; it takes just as well a dataset, an extract file or a plain matrix.

It **selects and repackages; it never changes sample values.** No resampling, rescaling, interpolation or padding happens inside it. Trials that cannot be filled from the recording, or that contain non-finite samples, are dropped and listed in the returned `info` instead of being patched.

Worked examples are on [Dataset browser scripting](Dataset-Browser-Scripting) and [Analysis toolbox exports](Analysis-Toolbox-Exports).

**Source:** [`pipeline/@ChronuxDataset/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline/%40ChronuxDataset)

Chronux is bundled in `toolboxes/chronux` and is on the path after `addpath_nogit`; it is needed only to analyze, never to prepare. `ChronuxDataset.hasChronux()` reports whether it is there, and `requireChronux()` errors with an install hint (`ChronuxDataset:NoChronux`).

<!-- toc -->
**Contents**

- [Sources](#sources)
- [Analysis parameters](#analysis-parameters)
- [Methods](#methods)
- [Conventions](#conventions)
- [Spike sources](#spike-sources)
- [Error identifiers](#error-identifiers)
- [Reference](#reference)

<!-- /toc -->

## Sources

```matlab
cx = ChronuxDataset(ds)                              % an EphysDataset
cx = ChronuxDataset("...\SUBJ-ID-1255_260908_103949")% a recording folder
cx = ChronuxDataset("..._extract_LFP.mat")           % a toMat output file
cx = ChronuxDataset(S)                               % the same, already loaded (Y, events, info)
cx = ChronuxDataset(X, Fs=1000)                      % [nSamples x nChan] microvolt matrix
cx = ChronuxDataset()                                % empty: statics, or a spike-only use
```

`SourceType` is `"dataset"`, `"mat"`, `"struct"`, `"matrix"` or `"none"`. A numeric source must already be microvolts as `single` or `double`; raw integer counts are refused (`ChronuxDataset:MatrixClass`), because scaling them is a decision about the data, not about types.

| `Signal` | Data |
| --- | --- |
| `"LFP"`, `"MUA"`, `"SPIKE"`, `"AUX"` | the derived signal: computed with `deriveSignals` for a dataset source, or read from an extract file or struct |
| `"RAW"` | broadband amplifier data at the recording rate. Only `keepAmpChannels`, `labelField`, `lineNames` and `invertedLines` are taken from `SignalOptions` (as `readData`'s `KeepChannels`, `LabelField` and `LineNames`) |

The signal is read **lazily**, on first use; `loadSignal(Force=true)` re-reads after changing `Signal` or `SignalOptions`. `dataTypeOut` must not appear in `SignalOptions` — the `Signal` property selects the signal (`ChronuxDataset:DataTypeOut`).

## Analysis parameters

Properties that go into every `params` struct, each overridable per call: `Tapers` (`[TW K]`, default `[3 5]`), `Pad` (`0`), `Fpass` (`[0 Inf]`, where `Inf` becomes `Fs/2`), `Err` (`0`, `[1 p]` or `[2 p]`), `TrialAve` (`0`) and `SpikeFs` (`1000`, the rate of the point-process **analysis grid**, not of the spike times).

`makeParams(Fs, ...)` validates rather than adjusts: it errors on a non-integer or non-positive `K` (`:Tapers`), an `fpass` above Nyquist (`:Fpass`), a malformed `err` (`:Err`) or a bad `trialave` (`:TrialAve`), and warns `:TapersK` when `K > 2·TW − 1`.

`tapersFor(W, T, P)` returns the `[TW K]` with the most tapers Chronux allows for a half-bandwidth of `W` Hz over `T` seconds; for a spectrogram, `T` is the moving window.

## Methods

| Method | Returns | Feeds |
| --- | --- | --- |
| `continuous` | `[nSamples x nChan]` | `mtspectrumc`, `mtspecgramc`, `coherencyc`, `rmlinesc`, `locdetrend` |
| `trials(onsets, twin)` | `[nTime x nTrials]` (or `× nChan`) | the same, with `params.trialave = 1` |
| `spikes` | `1 x nUnits` struct array with field `times` | `mtspectrumpt`, `mtspecgrampt`, `coherencypt`, `coherencycpt`, `psth` |
| `spikeTrials(onsets, twin)` | one Chronux trial per onset | the same |
| `binnedSpikes` | `[nBins x nUnits]` counts | `mtspectrumpb`, `coherencypb`, `coherencycpb` |
| `eventOnsets(name)` | digital-input onsets (s) | trial triggers |

Every data method also returns the `params` that belong with **that** data, so `params.Fs` can never drift from what you passed. Read-only properties (`Data`, `Fs`, `ChannelLabels`, `Events`, `Info`, `Loaded`, `NumSamples`, `NumChannels`, `Duration`) expose what was loaded; `summary()` returns `sourceType`, `signal`, `loaded`, `fs`, `nSamples`, `nChannels`, `durationSec`, `spikeFs`, `eventLines`, `name` and `folder`.

Public helpers used by the methods and available to callers: `params(...)`, `dataUnits()`, `resolveChannels(...)`, `resolveSampleRange(...)`.

## Conventions

**Time base.** Continuous data is microvolts with sample *k* at `t = (k−1)/Fs`, recording-relative. Digital-input event times keep `t = row/origFs` on the recording's clock (`origFs` = `Info.origFs`, the recording rate), one recording sample later than the continuous `t` of the same row. Spike times are seconds on the same clock.

**Trial alignment.** With `s0 = round(tPre·Fs)` and `s1 = round(tPost·Fs)`, trial *i* is rows `base(i)+s0 … base(i)+s1`, so `nTime = s1−s0+1` and `T = (s0:s1)/Fs`:

| `OnsetRule` | `base` | Use for |
| --- | --- | --- |
| `"event"` (default) | `round((t − 1/EventFs)·Fs) + 1` | digital-input onsets (`t = row/EventFs`; `EventFs` defaults to `Info.origFs`, or `Fs` for a matrix source). Row *r* lies at `(r−1)/EventFs`, so this is the signal sample nearest the one that produced the onset: that very row at the recording rate, within half a sample at a derived rate. The same indexing as `extract_trials` |
| `"sample"` | `round(t·Fs)+1` | times on a continuous time base (`readData`'s `t`, a derived signal's row times, spike times) |

At the recording rate the two rules differ by exactly one sample; at a derived rate `"event"` lands on the nearest sample without bias. Chronux's own `createdatamatc` anchors each trial on row `floor(E·Fs)+1` (the row `"sample"` picks, or one earlier when `E·Fs` has a fractional part of 0.5 or more) with a right-exclusive window, so it returns one sample fewer; handed digital-input times as they are, it anchors each onset `1/origFs` late (pass `E = t − 1/origFs`). Its `win` is `[winl winr]` with both values positive, where `twin` here is `[tPre tPost]` with `tPre` usually negative.

**Spike trial windows.** `spikeTrials` follows `createdatamatpt` exactly: trial *i* keeps spikes with `t > E(i)+tPre` **and** `t <= E(i)+tPost`, and stamps them relative to the **start of the window** by default. `TimeBase="onset"` stamps relative to the event; `TimeBase="absolute"` leaves recording times alone (there is then no common grid, so `T` comes back empty).

**Why `t` matters for point processes.** Left to itself, `mtspectrumpt` builds its grid from the first and last spike, so the rate it reports depends on when the neuron fired. The `t` these methods return spans the analysis window (the recording by default) at `SpikeFs`: pass it in.

**`trialave` averages the second dimension**: channels for `continuous`, trials for `trials`.

## Spike sources

| `Source` | Spike times from |
| --- | --- |
| `"auto"` (default) | `"times"` when `Times` is given, else `"kilosort"` when the dataset (or `ResultsDir`) has results. It never starts detection on its own |
| `"kilosort"` | the sorted output. With a dataset attached this goes through `EphysDataset.readSortedUnits`, so units carry full labels — and the dataset name must match the name pattern, or `EphysDataset:unitIdentity:*` is raised. Noise clusters are included |
| `"detect"` | `EphysDataset.detectSpikes` on the loaded signal: threshold crossings per channel, not sorted units |
| `"times"` | a numeric vector, a cell array of vectors, or a struct array with a `times` field |

The analysis window defaults to the recording duration, then the loaded signal's duration, then the span of the spikes — the last case warns (`:SpikeSpanWindow`), because the grid would then be set by the spikes themselves. `info.timeRangeSource` records which was used.

With `params.py` missing a sample rate, the recording's rate is used with a warning; with no recording attached the call errors rather than guess.

## Error identifiers

| Identifier | Raised when |
| --- | --- |
| `:BadSource`, `:NoFs`, `:NoFile`, `:MatrixClass`, `:MatrixSource` | the constructor could not make sense of the source |
| `:NoSource`, `:NoData` | a method needs data but none was given |
| `:BadMat`, `:SignalMissing`, `:RawFromMat` | a `.mat` source lacks `Y` / `info`, or the requested signal |
| `:DataTypeOut`, `:RawOptions` | `SignalOptions` conflicts with `Signal` |
| `:BadChannel`, `:UnknownChannel` | channel selection |
| `:BadTimeRange`, `:EmptyTimeRange` | time range reversed or empty |
| `:BadWindow`, `:BadEventFs`, `:NoOnsets`, `:NoTrials`, `:IncompleteTrials`, `:NonFiniteTrials` | trial selection and policies (`IncompleteTrials` / `NonFiniteTrials` are warnings unless their policy is `"error"`) |
| `:Tapers`, `:Fpass`, `:Err`, `:TrialAve`, `:TapersFor` | parameter validation |
| `:NoSpikeSource`, `:NoResultsDir`, `:NoUnits`, `:UnknownUnit`, `:UnitRequired`, `:PointProcess`, `:DetectFs` | spike sources and unit selection; errors from reading the sort keep their own identifiers (`EphysDataset:readPhyUnits:NoGroupMatch` when `Groups` matches no cluster, `EphysDataset:readPhyUnits:NoSampleRate`) |
| `:BadEvents`, `:NoEvents`, `:EventLine` | digital-input lines |
| `:BadBinFs`, `:NoBins` | binned spikes |
| `:NoChronux` | `requireChronux` with Chronux off the path |

Warnings: `:LabelCount`, `:TapersK`, `:NonFinite`, `:LargeGrid`, `:SpikeSpanWindow`, `:DoubleFilter`, `:CoarseBins`.

Tested by [`test_ChronuxDataset.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_ChronuxDataset.m), which needs neither Chronux nor real recordings.

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [pipeline/@ChronuxDataset/ChronuxDataset.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChronuxDataset/ChronuxDataset.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Signal` | `(1,1) string {mustBeMember(Signal, ["LFP","MUA","SPIKE","AUX","RAW"])}` = `"LFP"` |  | Which continuous signal this connector serves. |
| `SignalOptions` | `struct` = `struct()` |  | Options forwarded to EphysDataset.deriveSignals when the signal is loaded (LFP_Fs, LFP_bpLoHi, MUA_bpLoHi, keepAmpChannels, labelField, ...). dataTypeOut must not be set here - use the Signal property. |
| `SpikeFs` | `(1,1) double {mustBePositive, mustBeFinite}` = `1000` |  | Sample rate (Hz) of the time grid used for point-process data: it becomes params.Fs for spikes / spikeTrials and the default bin rate for binnedSpikes. |
| `Tapers` | `(1,:) double` = `[3 5]` |  | Chronux params defaults (see makeParams). |
| `Pad` | `(1,1) double {mustBeInteger}` = `0` |  |  |
| `Fpass` | `(1,2) double {mustBeNonnegative}` = `[0 Inf]` |  | Inf -&gt; Fs/2 |
| `Err` | `(1,:) double` = `0` |  |  |
| `TrialAve` | `(1,1) double {mustBeMember(TrialAve, [0 1])}` = `0` |  |  |
| `Dataset` |  | SetAccess=protected | EphysDataset, or [] for other sources |
| `SourceType` | `(1,1) string` = `"none"` | SetAccess=protected | "dataset" \| "mat" \| "struct" \| "matrix" \| "none" |
| `SourceFile` | `(1,1) string` = `""` | SetAccess=protected | .mat path (SourceType "mat") |
| `SourceStruct` | `struct` = `struct()` | SetAccess=protected | toMat-shaped struct (SourceType "struct") |
| `Data` | = `[]` | SetAccess=protected | [nSamples x nChan], microvolts |
| `Fs` | `(1,1) double` = `NaN` | SetAccess=protected | sample rate of Data (Hz) |
| `ChannelLabels` | `(1,:) string` = `string.empty(1,0)` | SetAccess=protected |  |
| `Events` | `struct` = `struct()` | SetAccess=protected | dig-in lines -&gt; [k x 2] [t_on t_off] |
| `Info` | `struct` = `struct()` | SetAccess=protected | provenance of the loaded signal |
| `Loaded` | `(1,1) logical` = `false` | SetAccess=protected | true once Data is populated |
| `NumSamples` |  | Dependent | rows of Data (NaN before loading) |
| `NumChannels` |  | Dependent | columns of Data (NaN before loading) |
| `Duration` |  | Dependent | NumSamples/Fs seconds of loaded data |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = ChronuxDataset(source, opts)`](#chronuxdatasetchronuxdataset) | Connector: this pipeline's ephys data -&gt; Chronux inputs. |

#### Public methods

| Method | Description |
| --- | --- |
| [`[data, params, t, info] = binnedSpikes(obj, opts)`](#chronuxdatasetbinnedspikes) | Spike trains as Chronux binned counts [bins x channels/trials]. |
| [`[data, params, info] = continuous(obj, opts)`](#chronuxdatasetcontinuous) | Continuous data as a Chronux [samples x channels] matrix. |
| [`u = dataUnits(obj)`](#chronuxdatasetdataunits) | Units of Data: "microvolts" unless the source says otherwise (AUX: "volts"). |
| [`[onsets, info] = eventOnsets(obj, name, opts)`](#chronuxdataseteventonsets) | Digital-input onsets to use as trial triggers. |
| [`loadSignal(obj, opts)`](#chronuxdatasetloadsignal) | Read the configured continuous signal into memory (once). |
| [`p = params(obj, opts)`](#chronuxdatasetparams) | Chronux params struct from this object's settings. |
| [`[idx, labels] = resolveChannels(obj, sel)`](#chronuxdatasetresolvechannels) | Channel selection -&gt; column indices + labels. |
| [`[i0, i1] = resolveSampleRange(obj, timeRange)`](#chronuxdatasetresolvesamplerange) | [t0 t1] seconds -&gt; inclusive sample rows. |
| [`[data, params, t, info] = spikes(obj, opts)`](#chronuxdatasetspikes) | Spike times as a Chronux point-process struct array. |
| [`[data, params, t, info] = spikeTrials(obj, onsets, twin, opts)`](#chronuxdatasetspiketrials) | Event-aligned spike times, one Chronux trial per onset. |
| [`s = summary(obj)`](#chronuxdatasetsummary) | Struct describing what this connector currently holds. |
| [`[data, params, T, info] = trials(obj, onsets, twin, opts)`](#chronuxdatasettrials) | Event-aligned epochs as a Chronux [time x trials] matrix. |

#### Static methods

| Method | Description |
| --- | --- |
| [`X = castTo(X, want)`](#chronuxdatasetcastto) | Cast data to the class Chronux should see. |
| [`tf = hasChronux()`](#chronuxdatasethaschronux) | True when the Chronux toolbox is on the MATLAB path. |
| [`p = makeParams(Fs, opts)`](#chronuxdatasetmakeparams) | Build and validate a Chronux params struct. |
| [`requireChronux()`](#chronuxdatasetrequirechronux) | Error with an install hint when Chronux is missing. |
| [`[tapers, info] = tapersFor(halfBandwidthHz, durationSec, opts)`](#chronuxdatasettapersfor) | [TW K] for a wanted spectral resolution and window. |
| [`S = toPointProcess(times)`](#chronuxdatasettopointprocess) | Spike times -&gt; Chronux point-process struct array. |

#### Method details

##### ChronuxDataset.ChronuxDataset

```matlab
obj = ChronuxDataset(source, opts)
```

Connector: this pipeline's ephys data -&gt; Chronux inputs.

Source: [pipeline/@ChronuxDataset/ChronuxDataset.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChronuxDataset/ChronuxDataset.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `source` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Fs` | `(1,1) double` | `NaN` | required for a matrix source |
| `Signal` | `(1,1) string` | `"LFP"` |  |
| `SignalOptions` | `struct` | `struct()` |  |
| `ChannelLabels` | `(1,:) string` | `string.empty(1,0)` |  |
| `SpikeFs` | `(1,1) double` | `1000` |  |
| `Tapers` | `(1,:) double` | `[3 5]` |  |
| `Pad` | `(1,1) double` | `0` |  |
| `Fpass` | `(1,2) double` | `[0 Inf]` |  |
| `Err` | `(1,:) double` | `0` |  |
| `TrialAve` | `(1,1) double` | `0` |  |
| `Load` | `(1,1) logical` | `false` | read the signal now |

<details><summary>Help text</summary>

```text
  A ChronuxDataset wraps one recording (an EphysDataset, a .mat written by
  EphysDataset.toMat, or a plain matrix) and hands out the exact data
  structures the Chronux toolbox expects, together with a validated
  `params` struct. It never runs Chronux and never alters sample values:
  it selects, epochs and re-packages, and reports precisely what it did.

  A copy of Chronux (http://chronux.org) is bundled in toolboxes/chronux;
  put it on the MATLAB path to run the analyses. ChronuxDataset works
  without it (hasChronux / requireChronux tell you whether it is there).

  What each method produces
  -------------------------
    continuous    [nSamples x nChan] double, microvolts    -> mtspectrumc,
                  mtspecgramc, coherencyc, CrossSpecMatc, rmlinesc, ...
    trials        [nTime x nTrials (x nChan)] epochs       -> the same
                  continuous functions with params.trialave = 1
    spikes        1 x nUnits struct array with field times -> mtspectrumpt,
                  mtspecgrampt, coherencypt, coherencycpt, psth, ...
    spikeTrials   1 x nTrials struct array with field times (one unit),
                  the createdatamatpt convention -> the same pt functions
    binnedSpikes  [nBins x nUnits|nTrials] counts          -> mtspectrumpb,
                  mtspecgrampb, coherencypb, coherencycpb, ...
    eventOnsets   digital-input onsets (s) to use as trial triggers

  Construction
  ------------
    cx = ChronuxDataset(ds)                    % an EphysDataset
    cx = ChronuxDataset("D:\rec\subj1_day1")   % a recording folder
    cx = ChronuxDataset("D:\out\subj1_extract.mat")   % a toMat output
    cx = ChronuxDataset(X, Fs=1000)            % [nSamples x nChan] uV
                                               % (single/double, not int16)
    cx = ChronuxDataset(ds, Signal="MUA", SignalOptions=struct('MUA_Fs',2000))

  The continuous signal is read lazily: nothing is read until a method
  needs it (or loadSignal is called). Signal picks which signal that is:
    "LFP" | "MUA" | "SPIKE"  derived with EphysDataset.deriveSignals
                             (SignalOptions is forwarded to it)
    "AUX"                    the auxiliary (accelerometer) inputs, in
                             VOLTS at their own rate, when recorded
    "RAW"                    broadband amplifier data at the recording
                             rate, through EphysDataset.readData

  Typical workflow
  ----------------
    cx = ChronuxDataset("D:\rec\subj1_day1", Signal="LFP");
    cx.Tapers = ChronuxDataset.tapersFor(2, 1);      % +/-2 Hz over 1 s

    [data, params] = cx.continuous(Channels=1:16, TimeRange=[0 60]);
    [S, f] = mtspectrumc(data, params);              % Chronux

    onsets = cx.eventOnsets("din0");
    [D, params, T] = cx.trials(onsets, [-0.2 0.5], Channels=5, TrialAve=1);
    [S, f] = mtspectrumc(D, params);

    [sp, params, t] = cx.spikes();                   % sorted units
    [S, f, R] = mtspectrumpt(sp, params, 0, t);

  Units, time base and conventions
  --------------------------------
  - Continuous data is in microvolts, sample k is at t = (k-1)/Fs seconds,
    recording-relative (the first sample of the first file is t = 0). This
    is the convention of EphysDataset.readData's t vector, and a derived
    signal (LFP, MUA) starts on the same t = 0 at its own rate.
  - Digital-input event times (eventOnsets) keep the convention they are
    produced with, t = row/origFs on the recording's own sample clock
    (origFs, Info.origFs), one recording sample later than the t above.
    trials (OnsetRule "event") puts an onset on signal row
    round((t - 1/origFs)*Fs) + 1: exactly the sample that produced it at
    the recording rate, the nearest sample of a derived signal.
  - Spike times are in seconds on the same recording-relative clock.
  - No method resamples, rescales, detrends (unless asked), or fills
    values. Trials whose window leaves the recording, or that contain
    non-finite samples, are dropped and reported rather than padded --
    see the Incomplete / NonFinite options of trials.

  params
  ------
  Every data method also returns a Chronux params struct built from the
  properties below (override per call with the Tapers/Pad/Fpass/Err/
  TrialAve name-value options):
    tapers   [TW K] or [W T p]   (default [3 5]; see tapersFor)
    pad      FFT padding factor  (default 0)
    Fs       sample rate of the data being handed to Chronux, filled in by
             the method: the signal rate for continuous data, SpikeFs for
             point-process data, BinFs for binned counts
    fpass    [fmin fmax]         (default [0 Fs/2]; Inf means Fs/2)
    err      0 | [1 p] | [2 p]   (default 0)
    trialave 0 | 1               (default 0; use 1 to average trials)

  See also EPHYSDATASET, ChronuxDataset.tapersFor, ChronuxDataset.makeParams,
  EXTRACT_TRIALS.

Constructor:
  Construct from a dataset, folder, .mat or matrix.
```

</details>

##### ChronuxDataset.binnedSpikes

```matlab
[data, params, t, info] = binnedSpikes(obj, opts)
```

Spike trains as Chronux binned counts [bins x channels/trials].

Source: [pipeline/@ChronuxDataset/binnedSpikes.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChronuxDataset/binnedSpikes.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Times` |  | `[]` |  |
| `BinFs` | `(1,1) double` | `NaN` |  |
| `TimeRange` | `(1,2) double` | `[-Inf Inf]` |  |
| `Source` | `(1,1) string` | `"auto"` |  |
| `ResultsDir` | `(1,1) string` | `""` |  |
| `Units` |  | `[]` |  |
| `Groups` | `(1,:) string` | `string.empty(1,0)` |  |
| `DetectOptions` | `struct` | `struct()` |  |
| `Tapers` | `(1,:) double` | `double.empty(1,0)` |  |
| `Pad` | `double` | `[]` |  |
| `Fpass` | `(1,:) double` | `double.empty(1,0)` |  |
| `Err` | `(1,:) double` | `double.empty(1,0)` |  |
| `TrialAve` | `double` | `[]` |  |

<details><summary>Help text</summary>

```text
  [DATA, PARAMS, T] = cx.binnedSpikes() bins spike times into counts and
  returns a [nBins x nUnits] double matrix, the Chronux params (params.Fs is
  the bin rate), and T, the left edge of every bin in seconds. That is the
  input form of mtspectrumpb, mtspecgrampb, coherencypb and coherencycpb,
  which expect counts per bin at params.Fs (they report the rate as
  mean(count)*Fs).

    [c, params] = cx.binnedSpikes(BinFs=1000);
    [S, f, R] = mtspectrumpb(c, params);            % Chronux

  Binning rule: bin k covers [t0+(k-1)/BinFs, t0+k/BinFs), half-open, so
  every spike falls in exactly one bin. nBins = floor((t1-t0)*BinFs), i.e. a
  trailing partial bin of a given TimeRange is dropped rather than being
  short of time; T(k) is the bin's left edge, the same convention as the
  continuous time base (sample k at t = (k-1)/Fs). Counts are counts, never
  rates or smoothed.

  Options
  -------
    Times       what to bin: the struct array from cx.spikes or
                cx.spikeTrials (trials become columns), a cell array of
                vectors, or a numeric vector. Default: cx.spikes()
    BinFs       bin rate in Hz (default: the SpikeFs property). Chronux's
                point-binned routines assume at most one spike per bin is
                typical; bins coarse enough to hold several spikes blur the
                process, and info.maxCount reports the worst case
    TimeRange   [t0 t1] seconds covered by the bins. Default: the analysis
                window cx.spikes would use (the recording). With times
                supplied directly, unset ends cover every spike: whole bins
                from t0 = 0 (or the start of the earliest spike's bin on the
                grid k/BinFs, when a spike is negative) through the bin
                holding the last spike
    Source, ResultsDir, Units, Groups, DetectOptions   forwarded to
                ChronuxDataset.spikes when Times is not given
    Tapers, Pad, Fpass, Err, TrialAve   per-call params overrides

  INFO: nBins, binFs, binWidthSec, timeRange, nUnits, labels, counts (total
  per column), maxCount (the largest single bin), rates, droppedOutsideRange.

  See also ChronuxDataset.spikes, ChronuxDataset.spikeTrials.
```

</details>

##### ChronuxDataset.castTo

```matlab
X = castTo(X, want)
```

Cast data to the class Chronux should see.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `X` |  | *(required)* |  |
| `want` | `(1,1) string` | *(required)* | `mustBeMember(want, ["double","single","asis"])` |

<details><summary>Help text</summary>

```text
  "double" (Chronux computes its tapers in double), "single", or
  "asis" to leave the stored class alone. Only the class changes;
  values are never rescaled.
```

</details>

##### ChronuxDataset.continuous

```matlab
[data, params, info] = continuous(obj, opts)
```

Continuous data as a Chronux [samples x channels] matrix.

Source: [pipeline/@ChronuxDataset/continuous.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChronuxDataset/continuous.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Channels` |  | `[]` |  |
| `TimeRange` | `(1,2) double` | `[-Inf Inf]` |  |
| `Detrend` | `(1,1) string` | `"none"` | `mustBeMember(opts.Detrend,           ["none","constant","linear"])` |
| `Class` | `(1,1) string` | `"double"` | `mustBeMember(opts.Class,           ["double","single","asis"])` |
| `Tapers` | `(1,:) double` | `double.empty(1,0)` |  |
| `Pad` | `double` | `[]` |  |
| `Fpass` | `(1,:) double` | `double.empty(1,0)` |  |
| `Err` | `(1,:) double` | `double.empty(1,0)` |  |
| `TrialAve` | `double` | `[]` |  |

<details><summary>Help text</summary>

```text
  [DATA, PARAMS] = cx.continuous() returns the whole loaded signal as a
  [nSamples x nChannels] double matrix of microvolts, plus the matching
  Chronux params struct (params.Fs is this signal's sample rate). That is the
  input form of mtspectrumc, mtspecgramc, coherencyc, CrossSpecMatc,
  rmlinesc, locdetrend and the rest of the continuous family. With
  params.trialave = 1 Chronux averages over the columns, so pass one channel
  at a time (or use trials) when you do not want channels averaged together.

  [DATA, PARAMS, INFO] = cx.continuous(Name=Value) options:
    Channels   [] (all, default), 1-based column indices in the order you
               want them, or channel labels (matched against ChannelLabels)
    TimeRange  [t0 t1] seconds, recording-relative, inclusive; the samples
               kept are those with (row-1)/Fs in [t0 t1]. Default [-Inf Inf]
    Detrend    "none" (default) | "constant" (subtract each column's mean) |
               "linear" (MATLAB DETREND). Chronux's own locdetrend is a
               moving-window detrend and is not applied here
    Class      "double" (default, what Chronux's tapers are computed in) |
               "single" | "asis"
    Tapers, Pad, Fpass, Err, TrialAve  per-call params overrides

  INFO reports exactly what was handed over: channels, labels, sampleRange
  (1-based, inclusive), timeRange (the actual seconds those samples span),
  fs, nSamples, nChan, signal, units, detrend, class and nonFinite (the
  number of NaN/Inf samples in DATA, which would make Chronux return NaN).

  Example
  -------
    cx = ChronuxDataset("D:\rec\subj1_day1", Signal="LFP");
    cx.Tapers = ChronuxDataset.tapersFor(2, 10);          % +/-2 Hz over 10 s
    [data, params] = cx.continuous(Channels=1, TimeRange=[0 10]);
    [S, f] = mtspectrumc(data, params);                   % Chronux

  See also ChronuxDataset.trials, ChronuxDataset.makeParams.
```

</details>

##### ChronuxDataset.dataUnits

```matlab
u = dataUnits(obj)
```

Units of Data: "microvolts" unless the source says otherwise (AUX: "volts").

##### ChronuxDataset.eventOnsets

```matlab
[onsets, info] = eventOnsets(obj, name, opts)
```

Digital-input onsets to use as trial triggers.

Source: [pipeline/@ChronuxDataset/eventOnsets.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChronuxDataset/eventOnsets.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `MinDurationSec` | `(1,1) double` | `0` | `mustBeNonnegative` |
| `MaxDurationSec` | `(1,1) double` | `Inf` | `mustBePositive` |
| `TimeRange` | `(1,2) double` | `[-Inf Inf]` |  |

<details><summary>Help text</summary>

```text
  ONSETS = cx.eventOnsets() returns the onset times (seconds) of the single
  digital-input line of this recording; with several lines, name the one you
  want: cx.eventOnsets("din0"), or by position, cx.eventOnsets(2).

  [ONSETS, INFO] = cx.eventOnsets(...) also returns the offsets, the
  durations, the line name and what was filtered out.

  The events are the ones EphysDataset.readData / deriveSignals extracted
  (the contiguous on segments of each line, times on the recording's own
  sample grid with t = row/origFs). Both ends are rows the line was high
  in (inclusive rows): t_on is the first high row, t_off the last, so a
  pulse high for n rows has t_off - t_on = (n-1)/origFs. Its duration is
  the n rows' worth, t_off - t_on + 1/origFs, and that is the duration the
  filters and INFO.durations use: a 10 ms pulse measures 10 ms, and
  MinDurationSec=0.01 keeps it (a one-sample pulse lasts 1/origFs, not 0).

  Which call takes the onsets
  ---------------------------
  The onsets are times of the sample GRID that produced them, t = row/origFs,
  one sample later than the continuous time (row-1)/origFs that signals and
  spike times use.
    cx.trials(onsets, twin)            the default OnsetRule "event" corrects
                                       for it: nothing more to do
    cx.spikeTrials(onsets, twin, ...   pass EventFs=info.eventFs (the
        EventFs=info.eventFs)          recording rate), which moves each
                                       onset to the continuous clock as
                                       "event" does; without it the
                                       onsets are taken as continuous times

  Options
  -------
    MinDurationSec  drop pulses shorter than this (default 0, keep all)
    MaxDurationSec  drop pulses longer than this (default Inf)
    TimeRange       [t0 t1] seconds; keep onsets inside it (default all)

  INFO: name, onsets, offsets, durations (t_off - t_on + 1/eventFs), eventFs
  (the rate of the clock the events count rows of: the recording rate,
  Info.origFs, or Fs for a source that has none), n, nTotal, keptEvents
  (indices into the line's event list), droppedDuration, droppedTimeRange,
  lines (every line name in this recording).

  Example
  -------
    [onsets, info] = cx.eventOnsets("din0", MinDurationSec=0.01);
    [D, params, T] = cx.trials(onsets, [-0.2 0.5], Channels=1, TrialAve=1);
    [sp, params, t] = cx.spikeTrials(onsets, [-0.2 0.5], Unit=3, EventFs=info.eventFs);

  See also ChronuxDataset.trials, ChronuxDataset.spikeTrials,
  EphysDataset.readData.
```

</details>

##### ChronuxDataset.hasChronux

```matlab
tf = hasChronux()
```

True when the Chronux toolbox is on the MATLAB path.

##### ChronuxDataset.loadSignal

```matlab
loadSignal(obj, opts)
```

Read the configured continuous signal into memory (once).

Source: [pipeline/@ChronuxDataset/loadSignal.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChronuxDataset/loadSignal.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Force` | `(1,1) logical` | `false` | re-read even when already loaded |

<details><summary>Help text</summary>

```text
  cx.loadSignal() populates Data, Fs, ChannelLabels, Events and Info from the
  source this connector was constructed with, and does nothing if the signal
  is already loaded. Every data method calls it, so you rarely need to: call
  it explicitly to control when the (possibly long) read happens, or with
  Force=true to re-read after changing Signal or SignalOptions.

  What is read, by source
  -----------------------
    EphysDataset, Signal "LFP"/"MUA"/"SPIKE"/"AUX"
        EphysDataset.deriveSignals(SignalOptions..., dataTypeOut=Signal).
        Data is that signal (single, microvolts), Fs its derived rate,
        ChannelLabels info.labels, Events the digital-input events.
    EphysDataset, Signal "RAW"
        EphysDataset.readData, i.e. the broadband amplifier data at the
        recording rate, unfiltered. Only keepAmpChannels, labelField,
        lineNames and invertedLines are honoured from SignalOptions (mapped
        to KeepChannels / LabelField / LineNames, and the line polarity);
        any other field is an error, because the derived-signal options
        have no meaning here. labelField, lineNames and invertedLines that
        are not set (or are "" / []) come from the dataset's TrialConfig,
        as for pairTrials; a string list, even an empty one, is used as is.
    EphysDataset, Signal "AUX"
        The same, with the aux (accelerometer) inputs: volts at the aux
        rate, ChannelLabels info.AUX.labels; an error when none were recorded.
    .mat written by EphysDataset.toMat, or a toMat-shaped struct
        Variables Y, events and info; Data is Y.(Signal), which must have
        been requested in that conversion's dataTypeOut. "RAW" is not stored
        in such a file.
    numeric matrix
        Nothing to read; Data was set at construction.

  No values are modified: the samples are the ones deriveSignals / readData
  produced, in microvolts, sample k at t = (k-1)/Fs seconds. Info.origFs is
  the recording rate, the clock the digital-input event times count rows
  of (t = row/origFs); a matrix source has none.

  See also EphysDataset.deriveSignals, EphysDataset.readData,
  EphysDataset.toMat.
```

</details>

##### ChronuxDataset.makeParams

```matlab
p = makeParams(Fs, opts)
```

Build and validate a Chronux params struct.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `Fs` | `(1,1) double` | *(required)* | `mustBePositive, mustBeFinite` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Tapers` | `(1,:) double` | `[3 5]` |  |
| `Pad` | `(1,1) double` | `0` | `mustBeInteger` |
| `Fpass` | `(1,:) double` | `[0 Inf]` |  |
| `Err` | `(1,:) double` | `0` |  |
| `TrialAve` | `(1,1) double` | `0` |  |

<details><summary>Help text</summary>

```text
  P = ChronuxDataset.makeParams(FS) returns the Chronux defaults
  for a signal sampled at FS: tapers [3 5], pad 0, fpass
  [0 FS/2], err 0, trialave 0.

  P = ChronuxDataset.makeParams(FS, Name=Value) sets Tapers, Pad,
  Fpass, Err and TrialAve. The struct uses Chronux's own field
  names (tapers, pad, Fs, fpass, err, trialave) and nothing else,
  so it can be passed straight to any Chronux routine.

  Validation (values are never silently changed):
    Tapers    [TW K]: K must be a positive integer; a warning is
              issued when K > 2*TW-1 (Chronux's stated limit).
              [W T p]: Chronux converts it to TW = W*T,
              K = floor(2*TW-p); that K must be >= 1. The
              3-element form is passed through unchanged.
    Fpass     [fmin fmax] with 0 <= fmin < fmax <= Fs/2. fmax =
              Inf is replaced by Fs/2 (Chronux's own default).
    Err       0, [0 p], [1 p] (theoretical) or [2 p] (jackknife)
              with 0 < p < 1.
    TrialAve  0 or 1.
```

</details>

##### ChronuxDataset.params

```matlab
p = params(obj, opts)
```

Chronux params struct from this object's settings.

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Fs` | `(1,1) double` | `NaN` |  |
| `Tapers` | `(1,:) double` | `double.empty(1,0)` |  |
| `Pad` | `double` | `[]` |  |
| `Fpass` | `(1,:) double` | `double.empty(1,0)` |  |
| `Err` | `(1,:) double` | `double.empty(1,0)` |  |
| `TrialAve` | `double` | `[]` |  |

<details><summary>Help text</summary>

```text
  P = cx.params() uses the loaded signal's sample rate. Any field
  can be overridden: cx.params(Fs=1000, TrialAve=1, Fpass=[0 100]).
  Called by every data method, so the params a method returns and
  the data it returns always agree (in particular params.Fs).
```

</details>

##### ChronuxDataset.requireChronux

```matlab
requireChronux()
```

Error with an install hint when Chronux is missing.

##### ChronuxDataset.resolveChannels

```matlab
[idx, labels] = resolveChannels(obj, sel)
```

Channel selection -&gt; column indices + labels.

<details><summary>Help text</summary>

```text
  SEL is [] (all channels, in the loaded order), a numeric vector
  of 1-based column indices (order preserved, duplicates allowed),
  or a string array of channel labels matched exactly against
  ChannelLabels.
```

</details>

##### ChronuxDataset.resolveSampleRange

```matlab
[i0, i1] = resolveSampleRange(obj, timeRange)
```

[t0 t1] seconds -&gt; inclusive sample rows.

<details><summary>Help text</summary>

```text
  Rows are the samples whose time t = (row-1)/Fs lies in
  [t0 t1] (a 1e-9 s tolerance absorbs floating-point edges).
```

</details>

##### ChronuxDataset.spikes

```matlab
[data, params, t, info] = spikes(obj, opts)
```

Spike times as a Chronux point-process struct array.

Source: [pipeline/@ChronuxDataset/spikes.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChronuxDataset/spikes.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Source` | `(1,1) string` | `"auto"` | `mustBeMember(opts.Source,           ["auto","kilosort","detect","times"])` |
| `Times` |  | `[]` |  |
| `ResultsDir` | `(1,1) string` | `""` |  |
| `Units` |  | `[]` |  |
| `Groups` | `(1,:) string` | `string.empty(1,0)` |  |
| `DetectOptions` | `struct` | `struct()` |  |
| `TimeRange` | `(1,2) double` | `[-Inf Inf]` |  |
| `TimeBase` | `(1,1) string` | `"recording"` | `mustBeMember(opts.TimeBase,           ["recording","window"])` |
| `SpikeFs` | `(1,1) double` | `NaN` |  |
| `Tapers` | `(1,:) double` | `double.empty(1,0)` |  |
| `Pad` | `double` | `[]` |  |
| `Fpass` | `(1,:) double` | `double.empty(1,0)` |  |
| `Err` | `(1,:) double` | `double.empty(1,0)` |  |
| `TrialAve` | `double` | `[]` |  |

<details><summary>Help text</summary>

```text
  [DATA, PARAMS, T, INFO] = cx.spikes() returns DATA, a 1 x nUnits struct
  array whose only field is times (a sorted column of seconds), the Chronux
  params for it, and T, the time grid the analysis should run on. That is the
  input form of mtspectrumpt, mtspecgrampt, coherencypt, coherencycpt, psth
  and the rest of the point-process family:

    [sp, params, t] = cx.spikes();
    [S, f, R] = mtspectrumpt(sp, params, 0, t);      % Chronux

  Pass T through. Left to itself, mtspectrumpt builds its grid from the first
  and last spike in the data, so the rate it reports (R) and the taper grid
  are set by when the neuron happened to fire; T here spans the analysis
  window (the recording by default), which is what the rate should be
  normalized by. T is sampled at SpikeFs, which is also params.Fs: for point
  processes that rate is a property of the analysis grid, not of the data.

  Where the spike times come from
  -------------------------------
    Source="kilosort"  spike_times.npy + spike_clusters.npy from a Kilosort4
                       / phy results folder (ResultsDir, or the attached
                       EphysDataset's sortingResultsDir), read through
                       EphysDataset.readPhyUnits. Sample indices are
                       divided by the sample rate in params.py, giving
                       recording-relative seconds on the same clock as the
                       continuous data. One struct element per cluster.
    Source="detect"    EphysDataset.detectSpikes on the loaded continuous
                       signal (one struct element per channel). Threshold
                       crossing, not spike sorting.
    Source="times"     spike times you already have: a numeric vector, a cell
                       array of vectors, or a struct array with a times field.
    Source="auto"      (default) "times" if Times is given, else "kilosort"
                       when the dataset has results. Never runs detection on
                       its own - ask for it with Source="detect".

  Options
  -------
    Source, Times, ResultsDir  as above
    Units       which units to keep, in that order: cluster ids for
                "kilosort", channel indices for "detect"/"times" ([] = all)
    Groups      keep only clusters with these phy labels, e.g. ["good"] or
                ["good" "mua"]; read from cluster_group.tsv (curated) or
                cluster_KSLabel.tsv (Kilosort's own). "kilosort" only
    DetectOptions  struct of EphysDataset.detectSpikes options ("detect")
    TimeRange   [t0 t1] seconds to analyze (default: the whole recording).
                Spikes outside it are dropped and T spans it
    TimeBase    "recording" (default) keeps recording-relative times, with T
                spanning [t0 t1]; "window" subtracts t0, so times and T start
                at 0. Use "window" for the hybrid routines (coherencycpt,
                coherencycpb): they build their grid as 0:1/Fs:(N-1)/Fs from
                the continuous data, so the spikes must be on that same
                zero-based clock, with params.Fs the continuous rate
    SpikeFs     grid rate for T and params.Fs (default: the SpikeFs property)
    Tapers, Pad, Fpass, Err, TrialAve   per-call params overrides

  INFO: source, timeBase, gridRange (what T spans), unitIds, labels
  ("unit<id>" / channel labels), groupLabels
  (the phy "good"/"mua"/... label of each cluster, Kilosort source only),
  counts, rates (count/(t1-t0)), nUnits, timeRange, timeRangeSource, spikeFs,
  resultsDir, sampleRate (the rate the Kilosort sample indices were divided
  by), groups, nDroppedOutsideRange.

  See also ChronuxDataset.spikeTrials, ChronuxDataset.binnedSpikes,
  EphysDataset.detectSpikes, ChronuxDataset.toPointProcess.
```

</details>

##### ChronuxDataset.spikeTrials

```matlab
[data, params, t, info] = spikeTrials(obj, onsets, twin, opts)
```

Event-aligned spike times, one Chronux trial per onset.

Source: [pipeline/@ChronuxDataset/spikeTrials.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChronuxDataset/spikeTrials.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `onsets` | `double` | *(required)* | `mustBeFinite` |
| `twin` | `(1,2) double` | `[-0.2 0.5]` | `mustBeFinite` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Unit` | `double` | `[]` |  |
| `TimeBase` | `(1,1) string` | `"window"` | `mustBeMember(opts.TimeBase,           ["window","onset","absolute"])` |
| `Incomplete` | `(1,1) string` | `"drop"` | `mustBeMember(opts.Incomplete,           ["drop","keep"])` |
| `Spikes` |  | `[]` |  |
| `Source` | `(1,1) string` | `"auto"` |  |
| `Times` |  | `[]` |  |
| `ResultsDir` | `(1,1) string` | `""` |  |
| `Units` |  | `[]` |  |
| `Groups` | `(1,:) string` | `string.empty(1,0)` |  |
| `DetectOptions` | `struct` | `struct()` |  |
| `SpikeFs` | `(1,1) double` | `NaN` |  |
| `EventFs` | `(1,1) double` | `NaN` | NaN = the onsets are continuous-clock times |
| `Tapers` | `(1,:) double` | `double.empty(1,0)` |  |
| `Pad` | `double` | `[]` |  |
| `Fpass` | `(1,:) double` | `double.empty(1,0)` |  |
| `Err` | `(1,:) double` | `double.empty(1,0)` |  |
| `TrialAve` | `double` | `[]` |  |

<details><summary>Help text</summary>

```text
  [DATA, PARAMS, T] = cx.spikeTrials(ONSETS, TWIN) cuts one unit's spike
  train into one trial per onset and returns DATA as a 1 x nTrials struct
  array with field times. Chronux's point-process routines treat that
  dimension as trials, so with params.trialave = 1 (TrialAve=1) mtspectrumpt
  averages over trials:

    [sp, params, t] = cx.spikeTrials(onsets, [-0.2 0.5], TrialAve=1);
    [S, f, R] = mtspectrumpt(sp, params, 0, t);      % Chronux

    ONSETS  event times in seconds, recording-relative (see eventOnsets).
            Times on the continuous clock (spike times, (row-1)/Fs) are
            used as they are; digital-input onsets (eventOnsets, t =
            row/rate) are one sample late on it, so pass EventFs=
            info.eventFs from eventOnsets (option below).
    TWIN    [tPre tPost] seconds relative to the onset, tPre usually
            negative (default [-0.2 0.5]). Chronux's createdatamatpt takes
            the same window as [-tPre tPost], both positive.

  Which spikes land in a trial, and with what time stamp
  ------------------------------------------------------
  Trial i keeps the spikes with t > E(i)+tPre and t <= E(i)+tPost - the
  half-open interval createdatamatpt uses, so a spike exactly on the window
  edge is counted once across abutting windows. TimeBase sets the stamps:
    "window"   (default) t - E - tPre, i.e. 0 at the start of the window,
               spanning [0, tPost-tPre]. This is what createdatamatpt
               returns, and what T is built for
    "onset"    t - E, spanning [tPre, tPost] (0 at the event)
    "absolute" untouched recording-relative times. There is no common time
               grid for that, so T is returned empty; it is for bookkeeping
               and plotting, not for handing to Chronux

  One unit per call, because the struct dimension is trials. Use Unit= to
  pick it when the source holds several.

  Options
  -------
    Unit        which unit to epoch (cluster id for Kilosort, channel index
                for detected/supplied trains); required when the source has
                more than one
    TimeBase    "window" (default) | "onset" | "absolute", above
    Incomplete  "drop" (default, with a warning) or "keep" for trials whose
                window is not entirely inside the recording. A truncated
                window holds fewer spikes than it should, which biases both
                the rate and the spectrum
    Spikes      a struct array from cx.spikes to epoch instead of reading the
                source again (unit selection is then by index)
    Source, Times, ResultsDir, Units, Groups, DetectOptions   forwarded to
                ChronuxDataset.spikes when Spikes is not given
    SpikeFs     grid rate for T and params.Fs (default: the SpikeFs property)
    EventFs     the rate of the clock ONSETS count rows of, for digital-input
                onsets (t = row/EventFs; eventOnsets' info.eventFs): each
                onset moves to the continuous clock of the spike times,
                t - 1/EventFs, as trials' OnsetRule "event" moves it
                onto the signal. Default NaN: the onsets are taken as
                continuous times, unchanged
    Tapers, Pad, Fpass, Err, TrialAve   per-call params overrides

  INFO: unitId, label, twin, timeBase, nTrials, keptTrials (indices into
  ONSETS), onsets of the kept trials (as passed), onsetTimes (the same on the
  continuous clock the windows are cut on: the onsets less 1/EventFs), eventFs
  (EventFs, NaN when not given), droppedIncomplete, counts per trial,
  rate (mean count / window length), recordingRange, spikeFs, source.

  See also ChronuxDataset.spikes, ChronuxDataset.trials,
  ChronuxDataset.binnedSpikes.
```

</details>

##### ChronuxDataset.summary

```matlab
s = summary(obj)
```

Struct describing what this connector currently holds.

##### ChronuxDataset.tapersFor

```matlab
[tapers, info] = tapersFor(halfBandwidthHz, durationSec, opts)
```

[TW K] for a wanted spectral resolution and window.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `halfBandwidthHz` | `(1,1) double` | *(required)* | `mustBePositive, mustBeFinite` |
| `durationSec` | `(1,1) double` | *(required)* | `mustBePositive, mustBeFinite` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `P` | `(1,1) double` | `1` | `mustBeInteger, mustBeNonnegative` |

<details><summary>Help text</summary>

```text
  TAPERS = ChronuxDataset.tapersFor(W, T) returns [TW K] with
  TW = W*T and K = floor(2*TW) - P (P = 1 by default), i.e. the
  most tapers Chronux allows for a half-bandwidth of W Hz over a
  T second window: the spectrum is smoothed over f +/- W Hz.

  [TAPERS, INFO] = ... also returns TW, K, the achieved
  half-bandwidth TW/T (exact here, since TW is not rounded) and
  the inputs. Use it when setting movingwin for mtspecgramc:
  T must be the moving window length, not the whole recording.

  Example: 1 s windows smoothed over +/-2 Hz
    cx.Tapers = ChronuxDataset.tapersFor(2, 1);   % [2 3]
```

</details>

##### ChronuxDataset.toPointProcess

```matlab
S = toPointProcess(times)
```

Spike times -&gt; Chronux point-process struct array.

<details><summary>Help text</summary>

```text
  S = ChronuxDataset.toPointProcess(TIMES) accepts a numeric
  vector (one channel/trial), a cell array of numeric vectors, or
  a struct array with a times field, and returns a 1 x N struct
  array whose only field is times: a sorted column vector of
  seconds. That is exactly what mtspectrumpt / coherencypt expect
  (they read the first field of the struct).
```

</details>

##### ChronuxDataset.trials

```matlab
[data, params, T, info] = trials(obj, onsets, twin, opts)
```

Event-aligned epochs as a Chronux [time x trials] matrix.

Source: [pipeline/@ChronuxDataset/trials.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChronuxDataset/trials.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `onsets` | `double` | *(required)* | `mustBeFinite` |
| `twin` | `(1,2) double` | `[-0.2 0.5]` | `mustBeFinite` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Channels` |  | `[]` |  |
| `OnsetRule` | `(1,1) string` | `"event"` | `mustBeMember(opts.OnsetRule,           ["event","sample"])` |
| `EventFs` | `(1,1) double` | `NaN` | NaN = Info.origFs, else Fs |
| `Incomplete` | `(1,1) string` | `"drop"` | `mustBeMember(opts.Incomplete,           ["drop","nan","error"])` |
| `NonFinite` | `(1,1) string` | `"drop"` | `mustBeMember(opts.NonFinite,           ["drop","keep","error"])` |
| `Detrend` | `(1,1) string` | `"none"` | `mustBeMember(opts.Detrend,           ["none","constant","linear"])` |
| `Class` | `(1,1) string` | `"double"` | `mustBeMember(opts.Class,           ["double","single","asis"])` |
| `Tapers` | `(1,:) double` | `double.empty(1,0)` |  |
| `Pad` | `double` | `[]` |  |
| `Fpass` | `(1,:) double` | `double.empty(1,0)` |  |
| `Err` | `(1,:) double` | `double.empty(1,0)` |  |
| `TrialAve` | `double` | `[]` |  |

<details><summary>Help text</summary>

```text
  [DATA, PARAMS, T] = cx.trials(ONSETS, TWIN) cuts the loaded continuous
  signal into one epoch per onset and returns them as a [nTime x nTrials]
  matrix (one channel) or [nTime x nTrials x nChan] (several channels), the
  matching Chronux params, and T, the epoch time base in seconds relative to
  the onset. Chronux's continuous routines treat the second dimension as
  trials, so with params.trialave = 1 (TrialAve=1) mtspectrumc averages over
  trials; with several channels pass DATA(:,:,c) one channel at a time.

    ONSETS  event times in seconds, recording-relative (see eventOnsets)
    TWIN    [tPre tPost] seconds relative to the onset, tPre usually
            negative (default [-0.2 0.5]), the same convention as
            EXTRACT_TRIALS. Chronux's own createdatamatc takes the window as
            [-tPre tPost] instead, both positive.

  Sample alignment (exactly which samples a trial contains)
  ---------------------------------------------------------
  With sample offsets s0 = round(tPre*Fs) and s1 = round(tPost*Fs), trial i
  is rows base(i)+s0 ... base(i)+s1 of the signal, so nTime = s1-s0+1 and
  T = (s0:s1)/Fs. The onset row base(i) follows OnsetRule:
    "event"  (default) base = round((t - 1/EventFs)*Fs) + 1. Digital-input
             event times are t = row/EventFs on the recording's own sample
             clock (readData, deriveSignals, eventOnsets; EventFs is the
             recording rate), and that row lies at continuous time
             t - 1/EventFs, so base is the signal row nearest the sample
             that produced the event: that very sample at the recording
             rate (base = round(t*Fs)), the nearest sample of a derived
             signal at its own rate (within half a sample). It is the same
             indexing EXTRACT_TRIALS uses.
    "sample" base = round(t*Fs)+1, the sample whose own time (k-1)/Fs is
             nearest the onset. Use it for times taken from a continuous
             time base (readData's t, a derived signal's row times
             (k-1)/Fs, spike times).
  Chronux's createdatamatc anchors a trial on row floor(t*Fs)+1 -- the row
  "sample" picks, or one earlier when t*Fs has a fractional part of 0.5 or
  more -- and its window is right-exclusive, so it returns one sample fewer
  (rows anchor+s0 ... anchor+s1-1). Handed digital-input times as they are,
  it anchors each onset 1/EventFs late: t - 1/EventFs is the event's time
  on the continuous clock.

  Options
  -------
    Channels    [] (all, default), column indices, or channel labels
    OnsetRule   "event" (default) | "sample", above
    EventFs     rate of the clock "event" onsets count rows of (default: the
                recording rate the signal was read or derived from,
                Info.origFs; Fs for a matrix source, which has none)
    Incomplete  what to do when a window runs past the start or end of the
                recording: "drop" (default, with a warning), "nan" (keep the
                trial, pad the missing samples with NaN - Chronux will then
                return NaN), or "error"
    NonFinite   what to do with a trial whose in-range samples contain NaN or
                Inf (e.g. blanked artifacts): "drop" (default, with a
                warning), "keep" or "error". Samples padded by
                Incomplete="nan" are not counted here
    Detrend     "none" (default) | "constant" | "linear", applied per trial
                and channel (each column of each channel separately)
    Class       "double" (default) | "single" | "asis"
    Tapers, Pad, Fpass, Err, TrialAve   per-call params overrides

  INFO reports the selection: channels, labels, twin, sampleOffsets [s0 s1],
  onsetRule, eventFs (the EventFs "event" used), nTime, nTrials, nChan,
  keptTrials (indices into ONSETS), onsets/onsetSamples (base) of the kept
  trials, droppedIncomplete, droppedNonFinite, detrend, class, fs, signal,
  units.

  Example
  -------
    onsets = cx.eventOnsets("din0");
    cx.Tapers = ChronuxDataset.tapersFor(4, 0.7);     % +/-4 Hz over 0.7 s
    [D, params, T, info] = cx.trials(onsets, [-0.2 0.5], Channels=5, TrialAve=1);
    [S, f] = mtspectrumc(D, params);                  % Chronux, trial-averaged

  See also ChronuxDataset.eventOnsets, ChronuxDataset.spikeTrials,
  EXTRACT_TRIALS.
```

</details>
