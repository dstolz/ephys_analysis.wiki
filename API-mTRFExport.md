`mTRFExport` is a static class of packaging functions that prepare this pipeline's signals and stimuli for the [mTRF-Toolbox](https://github.com/mickcrosse/mTRF-Toolbox), which fits linear encoding and decoding models (a temporal response function) by ridge regression over time-lagged copies of its input. It resamples a signal, makes stimulus features from digital-line pulses or an AUX channel's envelope, cuts trials or artifact-free stretches, checks the stimulus and response pair (`package`), and makes cross-validation folds of consecutive trials that keep overlapping trials together (`folds`); nothing here reads a recording or calls the toolbox. It is a connector of the [dataset browser](API-DatasetBrowser): `sessionDataMTRF` builds the packages from its whole sessions (`B.Sessions`, from **Raw Data**) and `epochMatrixMTRF` from its single epochs. See [mTRF connector](mTRF-Connector).

```matlab
M = sessionDataMTRF(B.Sessions, Stimulus="Stim", Fs=128);        % one package per dataset: stim, resp, fs
trf = mTRFtrain(M{1}.stim, M{1}.resp, M{1}.fs, 1, 0, 400, 1e2);  % the toolbox fits it (forward model, lags 0 to 400 ms)
```

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [pipeline/@mTRFExport/mTRFExport.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@mTRFExport/mTRFExport.m)

<!-- toc -->
**Contents**

- [Constructor](#constructor)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [mTRFExport.mTRFExport](#mtrfexportmtrfexport)
  - [mTRFExport.envelope](#mtrfexportenvelope)
  - [mTRFExport.folds](#mtrfexportfolds)
  - [mTRFExport.hasMTRF](#mtrfexporthasmtrf)
  - [mTRFExport.lagSamples](#mtrfexportlagsamples)
  - [mTRFExport.lines](#mtrfexportlines)
  - [mTRFExport.overlaps](#mtrfexportoverlaps)
  - [mTRFExport.package](#mtrfexportpackage)
  - [mTRFExport.pulses](#mtrfexportpulses)
  - [mTRFExport.requireMTRF](#mtrfexportrequiremtrf)
  - [mTRFExport.resample](#mtrfexportresample)
  - [mTRFExport.segments](#mtrfexportsegments)
  - [mTRFExport.trials](#mtrfexporttrials)

<!-- /toc -->

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = mTRFExport()`](#mtrfexportmtrfexport) | Prepare this pipeline's signals and stimuli for the mTRF-Toolbox. *(no explicit constructor)* |

#### Static methods

| Method | Description |
| --- | --- |
| [`[y, FsOut] = envelope(x, FsIn, FsOut, opts)`](#mtrfexportenvelope) | The amplitude envelope of a signal (a sound, an AUX channel) at a low rate. |
| [`F = folds(M, K, opts)`](#mtrfexportfolds) | A package's trials regrouped into cross-validation folds of consecutive trials. |
| [`tf = hasMTRF()`](#mtrfexporthasmtrf) | True when the mTRF-Toolbox is on the MATLAB path. |
| [`[t, s] = lagSamples(tmin, tmax, Fs)`](#mtrfexportlagsamples) | The lags a model fits, as the toolbox computes them. |
| [`[X, names] = lines(events, names, Fs, N, opts)`](#mtrfexportlines) | Stimulus features from several digital lines, one column each. |
| [`tf = overlaps(first, stop)`](#mtrfexportoverlaps) | Which trial windows overlap an earlier one. |
| [`M = package(stim, resp, Fs, opts)`](#mtrfexportpackage) | The pair of cell arrays the toolbox takes, with their labels, checked. |
| [`x = pulses(intervals, Fs, N, opts)`](#mtrfexportpulses) | One stimulus feature from a line's pulses: impulses or a boxcar. |
| [`requireMTRF()`](#mtrfexportrequiremtrf) | Error with an install hint when the toolbox is missing. |
| [`[Y, FsOut] = resample(X, FsIn, FsOut)`](#mtrfexportresample) | A signal at another rate, t = 0 kept on the first sample. |
| [`[C, rows] = segments(X, Fs, opts)`](#mtrfexportsegments) | A signal cut into its artifact-free stretches, split into equal pieces. |
| [`[C, keep, t, rows] = trials(X, Fs, onsets, window, opts)`](#mtrfexporttrials) | A signal cut into equal trials around event times. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `L = labelsOf(L, n, prefix)` | private, Static |  |

#### Method details

##### mTRFExport.mTRFExport

```matlab
obj = mTRFExport()
```

Prepare this pipeline's signals and stimuli for the mTRF-Toolbox.

Source: [pipeline/@mTRFExport/mTRFExport.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@mTRFExport/mTRFExport.m)

<details><summary>Help text</summary>

```text
  Pure, static packaging functions: nothing here reads a recording or
  calls the toolbox. The mTRF-Toolbox (Crosse et al. 2016, Front Hum
  Neurosci 10:604; https://github.com/mickcrosse/mTRF-Toolbox) fits
  linear encoding models (a temporal response function, TRF: stimulus
  -> response) and decoding models (response -> stimulus) by ridge
  regression over time-lagged copies of its input. Its functions
  (mTRFtrain, mTRFcrossval, mTRFpredict, ...) take
    stim   {nTrials x 1} of [nTime x nFeatures]
    resp   {nTrials x 1} of [nTime x nChannels]
    fs     one rate for both, Hz (it fits at tens of Hz: 64-128)
  with the same nTime in each trial's pair. The functions here make
  those from the pipeline's data: a signal at its own rate, the
  digital lines' pulses, an AUX channel's envelope, the trials or the
  artifact-free stretches of a session. sessionDataMTRF and
  epochMatrixMTRF (analysis/) feed them the DatasetBrowser's data.

  The toolbox is never required to prepare the data; hasMTRF /
  requireMTRF say whether it is on the path. The Signal Processing
  Toolbox is (resample, envelope, hilbert).

  Conventions
  -----------
  - Signals are [nSamples x nVar], row k at t = (k-1)/Fs (the
    pipeline's continuous clock); the toolbox's rows are observations
    too, so nothing is transposed.
  - A time t falls on sample round(t*Fs) + 1 (as FieldTripExport.epochs
    places an onset); artifact periods [tStart tEnd) cover every sample
    whose period [(k-1)/Fs, k/Fs) they overlap.
  - resample keeps t = 0 on the first sample; the rate it reaches is
    FsIn*p/q for the rational p/q nearest FsOut/FsIn and is returned,
    so pass that one to the toolbox.
  - A package (package) holds stim, resp, fs and the labels of both
    sides, with each trial's place on the session (start, s on the
    continuous clock) so a model's predictions can be put back.
  - The toolbox cross-validates by leaving one trial out. Trials of
    neighboring windows share samples and drift, so folds (folds,
    splitTrials) joins consecutive trials into blocks and keeps
    overlapping trials in one fold; overlaps says which overlap.

  See also sessionDataMTRF, epochMatrixMTRF, splitTrials, FieldTripExport, ChronuxDataset.
```

</details>

##### mTRFExport.envelope

```matlab
[y, FsOut] = envelope(x, FsIn, FsOut, opts)
```

The amplitude envelope of a signal (a sound, an AUX channel) at a low rate.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `x` | `(:,:)` | *(required)* | `mustBeNumeric` |
| `FsIn` | `(1,1) double` | *(required)* | `mustBePositive` |
| `FsOut` | `(1,1) double` | *(required)* | `mustBePositive` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Method` | `(1,1) string` | `"rms"` | `mustBeMember(opts.Method, ["rms" "hilbert"])` |
| `Compression` | `(1,1) double` | `log10(2)` | `mustBeNonnegative` |
| `Center` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  [Y, FS] = mTRFExport.envelope(X, FsIn, FsOut) returns the
  envelope of each column of X ([nSamples x nVar] at FsIn) at
  FS (resample's rate for FsOut), the stimulus feature the
  toolbox's examples use for speech and sounds:
    Method "rms" (default): the RMS over a sliding window of
      round(FsIn/FsOut) samples (envelope(x, n, 'rms')), as
      mTRFenvelope averages the squares over the output frames
    Method "hilbert": |hilbert(x)|, each column
  then resampled to FS (the anti-aliasing filter smooths it),
  clipped at 0 and raised to Compression (log10(2) by default,
  the loudness compression of Stevens 1955 that mTRFenvelope
  applies; 1 = none). Each column is centered first
  (Center=true): an AUX line's DC offset is not sound.
```

</details>

##### mTRFExport.folds

```matlab
F = folds(M, K, opts)
```

A package's trials regrouped into cross-validation folds of consecutive trials.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `M` | `(1,1) struct` | *(required)* |  |
| `K` | `double` | `Inf` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Blocked` | `(1,1) logical` | `true` |  |
| `Seed` | `(1,1) double` | `0` |  |

<details><summary>Help text</summary>

```text
  F = mTRFExport.folds(M, K) returns M with its trials joined
  into K cross-validation folds, one cell of F.stim and F.resp
  per fold (mTRFcrossval leaves one cell out at a time).
  splitTrials decides who goes together: blocks of trials
  consecutive in time (M.start), and trials whose windows
  overlap (start to start + rows/fs) always in one fold, so a
  left-out fold never shares samples with the folds trained
  on. K = Inf (the default) makes a fold of each group of
  overlapping trials: leave-one-trial-out, with nothing joined
  when no trials overlap (the trials come back in time
  order). A fold of several trials is their rows one after
  the other in time order; the toolbox builds its lags inside
  a cell, so the samples after a joint (up to the model's
  longest lag) see the trial before it: a little noise, no
  leak between folds. A package without starts (M.start NaN)
  is taken as trials in time order that do not overlap.
  Options: Blocked (true; false deals the groups out to the
  folds at random) and Seed, as splitTrials.
  F.trialFold is each original trial's fold, F.trialinfo (a
  table) each fold's trials, F.cfg.folds the split.
```

</details>

##### mTRFExport.hasMTRF

```matlab
tf = hasMTRF()
```

True when the mTRF-Toolbox is on the MATLAB path.

##### mTRFExport.lagSamples

```matlab
[t, s] = lagSamples(tmin, tmax, Fs)
```

The lags a model fits, as the toolbox computes them.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `tmin` | `(1,1) double` | *(required)* |  |
| `tmax` | `(1,1) double` | *(required)* |  |
| `Fs` | `(1,1) double` | *(required)* | `mustBePositive` |

<details><summary>Help text</summary>

```text
  [T, S] = mTRFExport.lagSamples(tmin, tmax, Fs) returns the lag
  times T (ms) and samples S a forward model trained with lags
  tmin..tmax ms at Fs holds (model.t): floor(tmin/1e3*Fs) to
  ceil(tmax/1e3*Fs) samples, each at s/Fs*1e3 ms.
```

</details>

##### mTRFExport.lines

```matlab
[X, names] = lines(events, names, Fs, N, opts)
```

Stimulus features from several digital lines, one column each.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `events` | `(1,1) struct` | *(required)* |  |
| `names` | `string` | *(required)* |  |
| `Fs` | `(1,1) double` | *(required)* | `mustBePositive` |
| `N` | `(1,1) double` | *(required)* | `mustBeNonnegative, mustBeInteger` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Kind` | `string` | `"onset"` |  |
| `Height` | `(1,1) double` | `1` |  |

<details><summary>Help text</summary>

```text
  [X, NAMES] = mTRFExport.lines(EV, NAMES, Fs, N) with EV a
  struct of [k x 2] pulse intervals per line (continuous
  clock) returns [N x numel(NAMES)], column i = pulses(EV.(NAMES(i)),
  ...) with Kind= (one for all, or one per line). NAMES [] takes
  every line of EV, in its order.
```

</details>

##### mTRFExport.overlaps

```matlab
tf = overlaps(first, stop)
```

Which trial windows overlap an earlier one.

<details><summary>Help text</summary>

```text
  TF = mTRFExport.overlaps(FIRST, STOP) is true for each window
  [FIRST, STOP) (columns, one unit: s, or samples with STOP =
  last + 1) that starts before an earlier-starting window has
  ended. TF is in the order given. Windows that only touch
  (STOP equal to the next FIRST) do not overlap; 1 ns is
  tolerated.
```

</details>

##### mTRFExport.package

```matlab
M = package(stim, resp, Fs, opts)
```

The pair of cell arrays the toolbox takes, with their labels, checked.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `stim` |  | *(required)* |  |
| `resp` |  | *(required)* |  |
| `Fs` | `(1,1) double` | *(required)* | `mustBePositive` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `StimLabels` | `string` | `string.empty` |  |
| `RespLabels` | `string` | `string.empty` |  |
| `StimUnits` | `(1,1) string` | `""` |  |
| `RespUnits` | `(1,1) string` | `""` |  |
| `Positions` | `double` | `[]` |  |
| `Start` | `double` | `[]` |  |
| `Time` | `double` | `[]` |  |
| `TrialInfo` |  | `[]` |  |
| `Cfg` | `(1,1) struct` | `struct()` |  |

<details><summary>Help text</summary>

```text
  M = mTRFExport.package(STIM, RESP, Fs) returns a struct:
    stim        {nTrials x 1} of [nTime x nFeatures] double
    resp        {nTrials x 1} of [nTime x nChannels] double
    fs          Hz
    nTrials, nFeatures, nChannels
    stimLabels  1 x nFeatures string (StimLabels=; "f1".. by default)
    respLabels  1 x nChannels string (RespLabels=; "ch1".. by default)
    respUnits   RespUnits= ("" by default), stimUnits (StimUnits=)
    pos         [nChannels x 2] probe positions, um (Positions=;
                NaN when unknown)
    start       [nTrials x 1] s: each trial's first sample on
                the continuous clock of the session (Start=; NaN
                when unknown), for putting predictions back
    t           Time=: the sample times of a cut trial, s from
                its event (trials of one length); [] otherwise
    trialinfo   TrialInfo=: a table or matrix, one row per trial
    cfg         Cfg= (dataset, name, ...) plus exporter
  A matrix for STIM or RESP counts as one trial. Trial j's
  stim and resp must have the same number of rows and every
  trial the same number of columns (mTRFExport:Mismatch).
  With the toolbox: mTRFtrain(M.stim, M.resp, M.fs, 1, tmin,
  tmax, lambda), mTRFcrossval(...) over the trials as folds.
```

</details>

##### mTRFExport.pulses

```matlab
x = pulses(intervals, Fs, N, opts)
```

One stimulus feature from a line's pulses: impulses or a boxcar.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `intervals` | `double` | *(required)* |  |
| `Fs` | `(1,1) double` | *(required)* | `mustBePositive` |
| `N` | `(1,1) double` | *(required)* | `mustBeNonnegative, mustBeInteger` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Kind` | `(1,1) string` | `"onset"` | `mustBeMember(opts.Kind, ["onset" "offset" "boxcar"])` |
| `Value` | `double` | `[]` |  |
| `Height` | `(1,1) double` | `1` |  |

<details><summary>Help text</summary>

```text
  X = mTRFExport.pulses(IV, Fs, N) is an [N x 1] feature at Fs
  from the pulses IV ([k x 2] [t_on t_off] s on the continuous
  clock, sessionData's eventsContinuous.<line>):
    Kind "onset" (default): 1 on the sample of each onset,
      round(t_on*Fs) + 1
    Kind "offset": 1 on the sample of each end, round(t_off*Fs) + 1
    Kind "boxcar": 1 from the onset's sample to the end's
  Value= gives each pulse's height instead of 1 (k values: a
  trial parameter; NaN counts as 0), Height= a factor on every
  pulse: Height=Fs makes each impulse a unit area (the discrete
  delta), so a forward model's weights (which the toolbox
  scales by Fs) are the response per pulse in the signal's own
  units. Pulses off the signal are left out; pulses on one
  sample add up.
```

</details>

##### mTRFExport.requireMTRF

```matlab
requireMTRF()
```

Error with an install hint when the toolbox is missing.

##### mTRFExport.resample

```matlab
[Y, FsOut] = resample(X, FsIn, FsOut)
```

A signal at another rate, t = 0 kept on the first sample.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `X` | `(:,:)` | *(required)* | `mustBeNumeric` |
| `FsIn` | `(1,1) double` | *(required)* | `mustBePositive` |
| `FsOut` | `(1,1) double` | *(required)* | `mustBePositive` |

<details><summary>Help text</summary>

```text
  [Y, FS] = mTRFExport.resample(X, FsIn, FsOut) resamples X
  ([nSamples x nVar], row k at (k-1)/FsIn) to FS, the rate
  FsIn*p/q for [p, q] = rat(FsOut/FsIn) (exact for the usual
  pairs, 2000 -> 128 among them), with the Signal Processing
  Toolbox's resample: a Kaiser-windowed anti-aliasing filter
  (n = 10, beta = 8: passband ripple under 1e-4, against the
  default beta = 5's 1e-3) whose half-length is 10 samples of
  the lower rate. The toolbox's resample filters against zeros
  beyond the signal, which pulls the first and last 10 output
  samples toward 0 (16% of a 1 s epoch at 128 Hz): X is
  mirrored past both ends first (padarray 'symmetric', by a
  multiple of q input samples so that t = 0 stays on the first
  sample) and the extra output cut away, so a constant stays
  constant to its ends. Y is double, row j at (j-1)/FS,
  ceil(nSamples*p/q) rows. FsOut = FsIn returns X as double.
  It is resampleSignal on double(X).
```

</details>

##### mTRFExport.segments

```matlab
[C, rows] = segments(X, Fs, opts)
```

A signal cut into its artifact-free stretches, split into equal pieces.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `X` | `(:,:)` | *(required)* | `mustBeNumeric` |
| `Fs` | `(1,1) double` | *(required)* | `mustBePositive` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Artifacts` | `double` | `zeros(0, 2)` |  |
| `MinSeconds` | `(1,1) double` | `2` | `mustBeNonnegative` |
| `MaxSeconds` | `(1,1) double` | `Inf` | `mustBePositive` |

<details><summary>Help text</summary>

```text
  [C, ROWS] = mTRFExport.segments(X, Fs, Artifacts=A) cuts X
  ([N x nVar] at Fs) between the periods of A ([k x 2]
  [tStart tEnd) s on the continuous clock: every sample a period
  touches is left out) into a cell column of [nTime x nVar]
  double, the continuous data the toolbox cross-validates over
  (each cell a fold). Stretches shorter than MinSeconds (2 s by
  default) are dropped; one longer than MaxSeconds (Inf by
  default) is split into the fewest equal pieces no longer than
  that, so MaxSeconds=60 on a clean 10-minute session gives ten
  1-minute folds. No piece is shorter than MinSeconds: when the
  equal pieces would be, fewer are cut, longer than MaxSeconds
  (a 5.8 s stretch with both at 2 s gives two of 2.9 s). ROWS
  holds each piece's [first last] samples.
```

</details>

##### mTRFExport.trials

```matlab
[C, keep, t, rows] = trials(X, Fs, onsets, window, opts)
```

A signal cut into equal trials around event times.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `X` | `(:,:)` | *(required)* | `mustBeNumeric` |
| `Fs` | `(1,1) double` | *(required)* | `mustBePositive` |
| `onsets` | `(:,1) double` | *(required)* |  |
| `window` | `(1,2) double` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Artifacts` | `double` | `zeros(0, 2)` |  |

<details><summary>Help text</summary>

```text
  [C, KEEP, T, ROWS] = mTRFExport.trials(X, Fs, ONSETS, [pre post])
  cuts X ([N x nVar] at Fs) around each of ONSETS (s on the
  continuous clock) into the window [pre post] s (post >
  pre): trial j runs from sample round(onset*Fs) + 1 +
  round(pre*Fs) to round(onset*Fs) + 1 + round(post*Fs), the
  samples FieldTripExport.epochs gives the same onset. C is a
  cell column of [nTime x nVar] double, one per onset kept;
  KEEP marks the onsets kept: a NaN onset, a trial running off
  the signal, or one touching a period of Artifacts= ([k x 2]
  [tStart tEnd) s) is left out. T is the nTime sample times, s
  from the onset; ROWS the [first last] samples of each trial
  kept.
```

</details>
