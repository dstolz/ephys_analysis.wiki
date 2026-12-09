`SignalFilter` describes, designs and applies a filter of a continuous signal (LFP, MUA, SPIKE or AUX): a band-pass for an EEG band, a notch for line noise, a low-pass or a high-pass. A filter is a plain struct (`type`, `cutoff`, `design`, `order`, `phase`, ...; `SignalFilter.defaults()`), and a struct array of filters is a chain, applied in order. It is a static class: nothing to construct. It holds the built-in presets (the EEG bands from delta to high gamma, sharp-wave ripples, and the 50 and 60 Hz notches) and the filters you saved, which every config and both apps see. It needs the Signal Processing Toolbox.

The analysis app's **Filter...** windows edit one ([Filtering signals](Analysis-App#filtering-signals)); an analysis config keeps them in `Source.SignalFilter` and in a panel's `options.filter` ([Filtered signals](Analysis-Configs#filtered-signals)); and [`DatasetOutputs.prepared`](API-DatasetOutputs) and `selectChannels` read a signal through one ([Loading outputs](Loading-Outputs#signals-at-a-lower-rate-or-filtered)). Each channel's whole recording is filtered first and then cut into epochs, so no epoch has an edge of its own. A filter that cannot run at a signal's rate (a cutoff at or above its Nyquist frequency, a signal too short for it) raises `SignalFilter:Unusable` with the reason.

```matlab
theta = SignalFilter.preset("theta");             % 4-8 Hz band-pass, Butterworth order 4, zero-phase
SignalFilter.describe(theta)                      % "Theta 4-8 Hz band-pass, Butterworth order 4, zero-phase"
Yt = SignalFilter.apply(Y, fs, theta);            % Y: [samples x channels], the whole recording
[Yt, fs] = selectChannels(src, "LFP", Channels=12, Filter=theta);   % as the analysis figures read it

f = SignalFilter.preset("notch60");
f.phase = "causal";                               % forward only, as a recording system filters
SignalFilter.problemAt(f, 250)                    % "" when it can filter a signal at 250 Hz
SignalFilter.save("notch60 causal", f);           % listed with your saved filters in every config and app
SignalFilter.presets()                            % the built-in filters, as a table
```

**Source:** [`pipeline/SignalFilter.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/SignalFilter.m)

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [pipeline/SignalFilter.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/SignalFilter.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Static methods](#static-methods)
- [Method details](#method-details)
  - [SignalFilter.SignalFilter](#signalfiltersignalfilter)
  - [SignalFilter.apply](#signalfilterapply)
  - [SignalFilter.chain](#signalfilterchain)
  - [SignalFilter.defaults](#signalfilterdefaults)
  - [SignalFilter.delay](#signalfilterdelay)
  - [SignalFilter.describe](#signalfilterdescribe)
  - [SignalFilter.design](#signalfilterdesign)
  - [SignalFilter.find](#signalfilterfind)
  - [SignalFilter.impulse](#signalfilterimpulse)
  - [SignalFilter.key](#signalfilterkey)
  - [SignalFilter.normalize](#signalfilternormalize)
  - [SignalFilter.preset](#signalfilterpreset)
  - [SignalFilter.presets](#signalfilterpresets)
  - [SignalFilter.problemAt](#signalfilterproblemat)
  - [SignalFilter.problems](#signalfilterproblems)
  - [SignalFilter.remove](#signalfilterremove)
  - [SignalFilter.response](#signalfilterresponse)
  - [SignalFilter.save](#signalfiltersave)
  - [SignalFilter.saved](#signalfiltersaved)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Types` | = `["bandpass" "bandstop" "lowpass" "highpass"]` | Constant | what a filter passes |
| `Designs` | = `["butter" "cheby1" "cheby2" "ellip" "fir"]` | Constant | how it is designed |
| `Phases` | = `["zero" "causal"]` | Constant | zero-phase (acausal) or causal |
| `MaxOrder` | = `20` | Constant | an IIR design's highest order |
| `PrefGroup` | = `"EphysSignalFilters"` | Constant | AppPrefs group of your saved filters |
| `FirCycles` | = `3` | Constant | an automatic FIR order: this many cycles at the lowest cutoff (or the band's width, if narrower) |
| `MaxImpulse` | = `2^16` | Constant | impulse: at most this many samples on each side |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = SignalFilter()`](#signalfiltersignalfilter) | A filter of a continuous signal (LFP, MUA, SPIKE, AUX): its settings, the EEG band presets, your saved filters, its design and its use. *(no explicit constructor)* |

#### Static methods

| Method | Description |
| --- | --- |
| [`Y = apply(X, fs, F)`](#signalfilterapply) | X [nSamples x nChannels] filtered by the chain F at FS Hz, column by column, in X's class. |
| [`F = chain(F)`](#signalfilterchain) | The enabled filters of a list (a struct array, a cell of structs, one struct or []), normalized: 1xN. |
| [`f = defaults()`](#signalfilterdefaults) | No filter: its settings a Butterworth band-pass of order 4, 4-8 Hz, zero-phase. |
| [`d = delay(f, fs)`](#signalfilterdelay) | The delay (s) filter F adds at its passband's middle at FS Hz: 0 for zero-phase. |
| [`text = describe(F, opts)`](#signalfilterdescribe) | A filter (or a chain) in words: "Theta 4-8 Hz band-pass, Butterworth order 4, zero-phase"; "" for none. |
| [`D = design(f, fs)`](#signalfilterdesign) | Filter F's coefficients at FS Hz: a struct (kind, sos, g, b, order, fs). |
| [`f = find(name)`](#signalfilterfind) | Your saved filter NAME (any case), else the preset of that name or label; [] when neither is. |
| [`[h, t] = impulse(f, fs)`](#signalfilterimpulse) | Filter F's impulse response as applied at FS Hz: H at T s from the impulse (columns). |
| [`k = key(F)`](#signalfilterkey) | The chain F (its enabled filters) as text: two chains that filter alike have one key ("" = none). |
| [`f = normalize(in)`](#signalfilternormalize) | Every field of defaults, of its class (unknown fields dropped); [] or not a struct = defaults. |
| [`f = preset(name)`](#signalfilterpreset) | A built-in filter, enabled, by its Name ("theta") or Label ("Theta"), any case. |
| [`T = presets()`](#signalfilterpresets) | The built-in filters: the EEG bands, sharp-wave ripples and the line-noise notches. |
| [`why = problemAt(f, fs)`](#signalfilterproblemat) | Why filter F cannot filter a signal at FS Hz, in a sentence; "" when it can. |
| [`I = problems(f)`](#signalfilterproblems) | What is wrong with filter F's settings: a struct array (field, message), empty when nothing is. |
| [`remove(name)`](#signalfilterremove) | Forget your saved filter NAME (any case); nothing happens when there is none. |
| [`[H, Heff] = response(f, fs, freq)`](#signalfilterresponse) | Filter F's response at FREQ Hz (a vector) at FS Hz: H for one pass, Heff as applied. |
| [`save(name, f)`](#signalfiltersave) | Keep filter F as NAME among your saved filters; one of the same name (any case) is replaced in place. |
| [`S = saved()`](#signalfiltersaved) | Your saved filters: a 1xN struct array (name, filter), in the order saved. |

#### Method details

##### SignalFilter.SignalFilter

```matlab
obj = SignalFilter()
```

A filter of a continuous signal (LFP, MUA, SPIKE, AUX): its settings, the EEG band presets, your saved filters, its design and its use.

Source: [pipeline/SignalFilter.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/SignalFilter.m)

<details><summary>Help text</summary>

```text
  A filter is a struct (SignalFilter.defaults):
    enabled      false = no filter (the settings are kept)
    name         the preset or saved filter it was picked from, in
                 words ("Theta"; "" = your own settings). Words only:
                 nothing is computed from it
    type         what it passes: "bandpass" | "bandstop" | "lowpass" |
                 "highpass"
    cutoff       Hz: [low high] for a band-pass or band-stop, one
                 value for a low-pass or high-pass
    design       "butter" (Butterworth: flat passband; cutoffs at
                 -3 dB) | "cheby1" (Chebyshev I: ripple in the
                 passband, a steeper edge; cutoffs at the passband
                 edge) | "cheby2" (Chebyshev II: flat passband,
                 ripple in the stopband; cutoffs at the stopband
                 edge, attenuation down) | "ellip" (elliptic: the
                 steepest edge, ripple in both; cutoffs at the
                 passband edge) | "fir" (a linear-phase FIR, Hamming
                 window: cutoffs at -6 dB)
    order        an IIR design's order, 1 to MaxOrder (a band-pass
                 or band-stop has twice as many poles: butter's n);
                 an FIR's order (its taps less one, made even; 0 =
                 automatic: FirCycles (3) cycles at its lowest cutoff,
                 or at its band's width when that is narrower, so a
                 notch is as sharp as its band)
    ripple       dB, the passband ripple (cheby1, ellip)
    attenuation  dB, the stopband attenuation (cheby2, ellip)
    phase        "zero" (acausal, no delay: an IIR filter runs
                 forward then backward, filtfilt, so its magnitude
                 response is squared, -6 dB at a Butterworth's
                 cutoffs; an FIR runs once and its delay is taken
                 out, its response as designed) | "causal" (forward
                 only, as a recording system filters: each output
                 sample depends on the past alone, so the signal is
                 delayed and its phase shifted)
  A list of filters (a struct array) is applied in order: a chain.

  Settings
    f = SignalFilter.defaults()          no filter: Butterworth order 4, zero-phase, 4-8 Hz
    f = SignalFilter.normalize(F)        every field, of its class; [] = defaults
    F = SignalFilter.chain(F)            the enabled filters of a list, normalized (1xN)
    I = SignalFilter.problems(f)         what is wrong with f: a struct array (field, message)
    why = SignalFilter.problemAt(f, fs)  why f cannot filter a signal at FS Hz ("" = it can)
    t = SignalFilter.describe(F)         "Theta 4-8 Hz band-pass, Butterworth order 4, zero-phase"
    t = SignalFilter.describe(F, Short=true)   "Theta 4-8 Hz"
    k = SignalFilter.key(F)              the chain as text: two chains that filter alike have one key
  Presets and your saved filters
    T = SignalFilter.presets()           the EEG bands and line-noise notches (Name, Label, Type, Cutoff, Order, Description)
    f = SignalFilter.preset(NAME)        one of them, enabled ("theta", or its label "Theta")
    S = SignalFilter.saved()             yours: a struct array (name, filter), in the order saved
    SignalFilter.save(NAME, f)           keep f as NAME (one of the same name, any case, is replaced)
    SignalFilter.remove(NAME)            forget one
    f = SignalFilter.find(NAME)          a saved filter by name (any case), else a preset; [] = none
  They are kept in the apps' preferences (AppPrefs group
  PrefGroup, "Saved"), so every config and both apps see them.
  Using
    D = SignalFilter.design(f, fs)       its coefficients at FS Hz: kind "iir" (sos, g) | "fir" (b)
    Y = SignalFilter.apply(X, fs, F)     X [nSamples x nChannels] filtered by the chain F, column by column
    [H, Heff] = SignalFilter.response(f, fs, FREQ)   the response at FREQ Hz: one pass (H), as applied (Heff)
    [h, t] = SignalFilter.impulse(f, fs) the impulse response as applied, t s from the impulse
    d = SignalFilter.delay(f, fs)        the delay (s) at the passband's middle: 0 for zero-phase
  apply filters each column in double and returns X's class. A NaN or
  Inf run is bridged by a line for the filter and put back after. A
  filter it cannot apply at FS (a cutoff at or above the Nyquist
  frequency, a signal shorter than the filter needs, settings
  problems refuses) raises SignalFilter:Unusable with the reason.
  IIR designs run as second-order sections (zp2sos), which stay
  stable for a low band at a high rate (1-4 Hz at 30 kHz); an FIR runs
  by FFT (fftfilt), its edges reflected as filtfilt reflects them.

  Requires the Signal Processing Toolbox (butter, cheby1, cheby2,
  ellip, fir1, hamming, zp2sos, filtfilt, sosfilt, fftfilt, freqz,
  impzlength).

  Example
    [Y, fs] = selectChannels(src, "LFP", Channels=12);
    theta = SignalFilter.preset("theta");               % 4-8 Hz, Butterworth order 4, zero-phase
    Yt = SignalFilter.apply(Y, fs, theta);             % the whole recording, before any epoch is cut
    % or, as the analysis figures read it (each filtered column kept with CacheData):
    [Yt, fs] = selectChannels(src, "LFP", Channels=12, Filter=theta);

  See also FilterDialog, selectChannels, DatasetOutputs.prepared, resampleSignal,
  EphysDataset.filterContinuous, EphysAnalysisConfig.
```

</details>

##### SignalFilter.apply

```matlab
Y = apply(X, fs, F)
```

X [nSamples x nChannels] filtered by the chain F at FS Hz, column by column, in X's class.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `X` |  | *(required)* | `mustBeNumeric` |
| `fs` | `(1,1) double` | *(required)* |  |
| `F` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  F: one filter, a list (applied in order) or []; its disabled
  filters are skipped (none enabled: X as it is). Error:
  SignalFilter:Unusable (problemAt's reason, or a signal too
  short for the filter).
```

</details>

##### SignalFilter.chain

```matlab
F = chain(F)
```

The enabled filters of a list (a struct array, a cell of structs, one struct or []), normalized: 1xN.

##### SignalFilter.defaults

```matlab
f = defaults()
```

No filter: its settings a Butterworth band-pass of order 4, 4-8 Hz, zero-phase.

##### SignalFilter.delay

```matlab
d = delay(f, fs)
```

The delay (s) filter F adds at its passband's middle at FS Hz: 0 for zero-phase.

<details><summary>Help text</summary>

```text
  A causal FIR delays every frequency by order / 2 samples; a
  causal IIR filter by its group delay, taken at the middle of
  its band (a band-pass's geometric middle, half a low-pass's
  cutoff, a high-pass's cutoff and a band-stop's lower one
  times 2, below the Nyquist frequency).
```

</details>

##### SignalFilter.describe

```matlab
text = describe(F, opts)
```

A filter (or a chain) in words: "Theta 4-8 Hz band-pass, Butterworth order 4, zero-phase"; "" for none.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `F` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Short` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  Short=true: "Theta 4-8 Hz", "4-8 Hz band-pass", "low-pass 100 Hz".
  Only the enabled filters are described; a chain's are joined
  by ", then ".
```

</details>

##### SignalFilter.design

```matlab
D = design(f, fs)
```

Filter F's coefficients at FS Hz: a struct (kind, sos, g, b, order, fs).

<details><summary>Help text</summary>

```text
  kind "iir": SOS (second-order sections, zp2sos) and gain G;
  kind "fir": B, the taps (order = numel(B) - 1, even). F must
  pass problemAt (design does not check it).
```

</details>

##### SignalFilter.find

```matlab
f = find(name)
```

Your saved filter NAME (any case), else the preset of that name or label; [] when neither is.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |

##### SignalFilter.impulse

```matlab
[h, t] = impulse(f, fs)
```

Filter F's impulse response as applied at FS Hz: H at T s from the impulse (columns).

<details><summary>Help text</summary>

```text
  Long enough to show it decay (impzlength; at most MaxImpulse
  samples each side): a causal filter's is 0 before the
  impulse, a zero-phase one's symmetric about it.
```

</details>

##### SignalFilter.key

```matlab
k = key(F)
```

The chain F (its enabled filters) as text: two chains that filter alike have one key ("" = none).

<details><summary>Help text</summary>

```text
  What a filter does and nothing else (its name is words): a
  cache of filtered signals is keyed by it.
```

</details>

##### SignalFilter.normalize

```matlab
f = normalize(in)
```

Every field of defaults, of its class (unknown fields dropped); [] or not a struct = defaults.

<details><summary>Help text</summary>

```text
  A struct array is normalized element by element (a row). The
  values are not checked here: problems says what is wrong.
```

</details>

##### SignalFilter.preset

```matlab
f = preset(name)
```

A built-in filter, enabled, by its Name ("theta") or Label ("Theta"), any case.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  Error: SignalFilter:NoPreset.
```

</details>

##### SignalFilter.presets

```matlab
T = presets()
```

The built-in filters: the EEG bands, sharp-wave ripples and the line-noise notches.

<details><summary>Help text</summary>

```text
  A table, a row each: Name (a key: "theta"), Label ("Theta"),
  Type, Cutoff (Hz), Order (Butterworth, zero-phase) and
  Description. The bands' edges differ between fields and
  species (rodent hippocampal theta runs about 6-10 Hz, high
  gamma 60-150 or 70-200 Hz): pick one and change its cutoffs,
  then save it as your own.
```

</details>

##### SignalFilter.problemAt

```matlab
why = problemAt(f, fs)
```

Why filter F cannot filter a signal at FS Hz, in a sentence; "" when it can.

<details><summary>Help text</summary>

```text
  The first of problems, else a cutoff at or above the Nyquist
  frequency (FS / 2), else a design that comes out unusable
  (not finite).
```

</details>

##### SignalFilter.problems

```matlab
I = problems(f)
```

What is wrong with filter F's settings: a struct array (field, message), empty when nothing is.

<details><summary>Help text</summary>

```text
  Checked whether it is enabled or not: type, design and phase
  among Types, Designs and Phases; cutoff two values 0 < low <
  high (a band-pass or band-stop) or one value above 0 (a low-
  or high-pass); order a whole number, 1 to MaxOrder for an
  IIR design, 0 (automatic) or more for an FIR; ripple above 0
  (cheby1, ellip) and below attenuation (ellip); attenuation
  above 0 (cheby2, ellip). The rate is not known here
  (problemAt checks the cutoffs against the Nyquist frequency).
```

</details>

##### SignalFilter.remove

```matlab
remove(name)
```

Forget your saved filter NAME (any case); nothing happens when there is none.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |

##### SignalFilter.response

```matlab
[H, Heff] = response(f, fs, freq)
```

Filter F's response at FREQ Hz (a vector) at FS Hz: H for one pass, Heff as applied.

<details><summary>Help text</summary>

```text
  Heff is H for a causal filter and for a zero-phase FIR (its
  delay taken out: |H|, phase 0), |H|^2 for a zero-phase IIR
  filter (run forward and back). Both are columns, complex.
```

</details>

##### SignalFilter.save

```matlab
save(name, f)
```

Keep filter F as NAME among your saved filters; one of the same name (any case) is replaced in place.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |
| `f` |  | *(required)* |  |

<details><summary>Help text</summary>

```text
  F is saved enabled and named NAME. Errors: SignalFilter:BadName
  (a blank name), SignalFilter:BadFilter (settings problems refuses).
```

</details>

##### SignalFilter.saved

```matlab
S = saved()
```

Your saved filters: a 1xN struct array (name, filter), in the order saved.

<details><summary>Help text</summary>

```text
  An unreadable preference gives none and the warning
  SignalFilter:BadPreference.
```

</details>
