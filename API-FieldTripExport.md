`FieldTripExport` is a static class of packaging functions that build the data structures [FieldTrip](https://www.fieldtriptoolbox.org/) documents (`ft_datatype_raw`, `ft_datatype_spike`, `ft_read_event`) from arrays and spike times. It is the FieldTrip connector of the [dataset browser](API-DatasetBrowser): `epochMatrixFieldTrip` turns a browser result's epochs into structures, `sessionDataFieldTrip` turns its whole sessions into a continuous structure with the `trl` that cuts it into trials, and both call the builders below. Nothing here reads a recording or calls FieldTrip; FieldTrip is needed only to analyze the result, and optionally to validate it. Worked examples are on [Dataset browser scripting](Dataset-Browser-Scripting) and [Analysis toolbox exports](Analysis-Toolbox-Exports).

FieldTrip and [Chronux](API-ChronuxDataset) are separate toolboxes with separate connectors: they take the same neutral inputs, share no code, and neither output is derived from the other.

**Source:** [`pipeline/@FieldTripExport/FieldTripExport.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/%40FieldTripExport/FieldTripExport.m)

```matlab
R = B.compute();                                   % Data LFP, keepEpochs=true
F = epochMatrixFieldTrip(R);                       % F{k}: dataset k's epochs as a raw structure
cfg = []; cfg.method = 'mtmfft'; cfg.taper = 'hanning'; cfg.foi = 1:100;
freq = ft_freqanalysis(cfg, F{1});

G = sessionDataFieldTrip(B.loadSessions(), Window=[-0.5 1]);   % whole sessions, with their trl
cfg = []; cfg.trl = G{1}.cfg.trl;
trials = ft_redefinetrial(cfg, G{1});
```

<!-- toc -->
**Contents**

- [Static functions](#static-functions)
- [From the dataset browser](#from-the-dataset-browser)
- [Reference](#reference)

<!-- /toc -->

## Static functions

| Call | Returns |
| --- | --- |
| `data = FieldTripExport.continuous(X, Fs, Label=, ChanType=, ChanUnit=, Positions=, OrigFs=, Class=, Cfg=)` | a raw structure with **one trial spanning the signal**: `label`, `time{1}` = `(k−1)/Fs`, `trial{1}` = `[nChan x N]` (the transpose of the pipeline's `[N x nChan]`), `fsample`, `sampleinfo = [1 N]`, `hdr` and `cfg`; `data.elec` when every site position is given |
| `data = FieldTripExport.epochs(X, t, Onsets=, TrialInfo=, Fs=, ...)` | a raw structure with a trial per epoch: `trial{k} = X(:,:,k)` (`X` is `[nChan x nTime x nEpochs]`), `time{k} = t`; with `Onsets` (s on the continuous clock) a `sampleinfo` that places each epoch on the signal it was cut from, with `TrialInfo` a `trialinfo` |
| `[T, keep] = FieldTripExport.trl(onsets, [pre post], Fs, Info=, NSamples=)` | the `[begsample endsample offset]` rows `ft_redefinetrial` takes to cut a continuous raw structure around event times (the same samples `epochs` uses); NaN onsets and trials running off the signal are dropped, `keep` marks the onsets kept |
| `spike = FieldTripExport.spikeTimes(times, Fs, Label=, DurationSec=, Cfg=)` | a spike structure of spike trains given as times (a cell, one per unit, s on the continuous clock): `timestamp{u}` are 0-based samples at `Fs`, `hdr.FirstTimeStamp = 0`, `TimeStampPerSample = 1`. No `time` / `trial` fields: cut trials in FieldTrip with `ft_spike_maketrials` |
| `spike = FieldTripExport.spikeTrials(times, trial, [pre post], Onsets=, Fs=, TrialInfo=, ...)` | a spike structure of spikes already cut into trials, as `ft_spike_maketrials` leaves them: `time{u}`, `trial{u}`, `trialtime`; with `Onsets` and `Fs` the `timestamp{u}` place each spike on the recording |
| `event = FieldTripExport.event(events, Fs, EventFs=)` | one element per digital pulse at a signal's rate `Fs`: `type` (line name), `sample` = `round((t_on − 1/EventFs)·Fs) + 1` (1-based), `value = 1`, `offset = 0`, `duration` in samples (inclusive), sorted by sample. The pulse times count rows of the `EventFs` clock (`t = row/EventFs`), so at `Fs = EventFs` (the default) `sample` is the row that produced the onset, and at another rate the signal's nearest sample |
| `art = FieldTripExport.artifact(intervals, data)` | artifact periods (`[k x 2]` `[tStart tEnd)` seconds on the continuous clock) as `[begsample endsample]` rows of the raw structure `data`, on its `sampleinfo`: every sample a period touches, so a period shorter than one sample of a derived signal still marks one. It is the matrix `ft_rejectartifact` reads from `cfg.artfctdef.<type>.artifact`; `[]` with no periods |
| `[ok, msg] = FieldTripExport.validate(s, kind)` | runs `ft_datatype_raw` or `ft_datatype_spike` (`kind` is `"raw"` or `"spike"`) when FieldTrip is on the path; a no-op otherwise |
| `FieldTripExport.hasFieldTrip()` | is FieldTrip on the path? |

`hdr` of a raw structure carries `Fs`, `nChans`, `nSamples`, `nSamplesPre`, `nTrials`, `label`, `chantype`, `chanunit`, `FirstTimeStamp = 0` and `TimeStampPerSample = OrigFs/Fs`. Raw and spike structures share the recording clock through `hdr.TimeStampPerSample`: FieldTrip reads timestamp *k* as sample *k*/`TimeStampPerSample` + 1, so a spike at (0-based) sample *k* of a 30 kHz sort lines up with sample *k*/30 + 1 of a 1 kHz LFP, the LFP row at `t = k/30000` s. Kilosort's index *k* ↔ `t = k/fs` matches this repository's `t = (row−1)/Fs`, so there is no off-by-one.

## From the dataset browser

| Call | Returns |
| --- | --- |
| `F = epochMatrixFieldTrip(R, Class=)` | the epochs of a signal result computed with `keepEpochs=true` (`FieldTripExport.epochs`), or of a spikes result (`FieldTripExport.spikeTrials`); `F{k}` is dataset `k`'s, with a `trialinfo` of `[group trial]` |
| `F = sessionDataFieldTrip(D, Window=, Align="TrialOnset", Class=)` | whole sessions (`B.Sessions` after **Load whole sessions**): a signal as `FieldTripExport.continuous` with the kept trials' `trl` in `cfg.trl`, spikes as `FieldTripExport.spikeTimes`; every digital pulse as an `event` |

The bundled browser script `S_DatasetBrowserToFieldTrip.m` does both, for a signal or for spikes, as a post-processing script of the browser.

Tested by [`test_FieldTripExport.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_FieldTripExport.m) (structure shapes, event samples at the recording and a derived rate, artifact rows, the general builders, and `validate` as a no-op without FieldTrip) and, for the browser's side, [`test_DatasetBrowser.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/test_DatasetBrowser.m).

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [pipeline/@FieldTripExport/FieldTripExport.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@FieldTripExport/FieldTripExport.m)

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = FieldTripExport()`](#fieldtripexportfieldtripexport) | Build FieldTrip data structures from this pipeline's data. *(no explicit constructor)* |

#### Static methods

| Method | Description |
| --- | --- |
| [`art = artifact(intervals, data)`](#fieldtripexportartifact) | FieldTrip artifact matrix of [k x 2] second periods. |
| [`data = continuous(X, Fs, opts)`](#fieldtripexportcontinuous) | FieldTrip raw structure of a continuous signal, one trial. |
| [`data = epochs(X, t, opts)`](#fieldtripexportepochs) | FieldTrip raw structure of epochs, a trial per epoch. |
| [`ev = event(events, Fs, opts)`](#fieldtripexportevent) | FieldTrip event struct array from dig-in [t_on t_off] intervals. |
| [`tf = hasFieldTrip()`](#fieldtripexporthasfieldtrip) | True when FieldTrip's datatype checkers are on the path. |
| [`spike = spikeTimes(times, Fs, opts)`](#fieldtripexportspiketimes) | FieldTrip spike structure of spike trains given as times. |
| [`spike = spikeTrials(times, trial, window, opts)`](#fieldtripexportspiketrials) | FieldTrip spike structure of spikes already cut into trials. |
| [`[T, keep] = trl(onsets, window, Fs, opts)`](#fieldtripexporttrl) | A FieldTrip trial definition around event times. |
| [`[ok, msg] = validate(s, kind)`](#fieldtripexportvalidate) | Run FieldTrip's own datatype check when FieldTrip is present. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `cfg = cfgWith(cfg, extra)` | private, Static | cfg with the fields of extra set over it. |
| `label = channelLabels(label, nCh)` | private, Static | nChan x 1 cellstr of the names given, else ch1..chN. |
| `hdr = header(label, Fs, nSamples, nSamplesPre, nTrials, chanType, chanUnit)` | private, Static | The hdr fields FieldTrip reads, every channel of one type and unit. |
| `hdr = spikeHeader(label, Fs, nSamples)` | private, Static | The hdr of a spike structure: timestamps are 0-based samples at Fs. |
| `label = unitLabels(label, nU)` | private, Static | 1 x nU cellstr of the names given, else unit1..unitN (spike.label). |
| `data = withElec(data, pos)` | private, Static | data.elec from [nChan x 2\|3] um positions, when all are finite. |

#### Method details

##### FieldTripExport.FieldTripExport

```matlab
obj = FieldTripExport()
```

Build FieldTrip data structures from this pipeline's data.

Source: [pipeline/@FieldTripExport/FieldTripExport.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@FieldTripExport/FieldTripExport.m)

<details><summary>Help text</summary>

```text
  Pure, static packaging functions: nothing here reads a recording or
  calls FieldTrip. They take signals as matrices, spike times, events
  and erased periods - from this pipeline or not - and return structs
  in the shapes FieldTrip documents (ft_datatype_raw,
  ft_datatype_spike, ft_read_event). The DatasetBrowser feeds them its
  results (epochMatrixFieldTrip, sessionDataFieldTrip; the browser
  script S_DatasetBrowserToFieldTrip).

  FieldTrip is never required. When it is on the path, validate() runs
  ft_datatype_raw / ft_datatype_spike on the structs as a check.

  Conventions
  -----------
  - continuous: one trial spanning the whole signal; trial{1} is
    [nChan x N] (the transpose of this pipeline's [N x nChan]);
    time{1} = (k-1)/Fs; sampleinfo = [1 N]; hdr.TimeStampPerSample =
    OrigFs/Fs so raw and spike timestamps share the recording's sample
    clock.
  - epochs: a trial per epoch, time{k} = the epoch's times from its
    event; sampleinfo, when the onsets are given, places each epoch on
    the continuous signal it was cut from (onset t at sample
    round(t*Fs) + 1).
  - spikeTimes: timestamp{u} are 0-based samples at hdr.Fs (spike
    times in s, t = timestamp/Fs), FirstTimeStamp = 0,
    TimeStampPerSample = 1. No trial fields: cut trials in FieldTrip
    with ft_spike_maketrials. spikeTrials builds one from spikes
    already cut into trials (time, trial, trialtime, as
    ft_spike_maketrials leaves them).
  - event: one element per digital-input pulse, value = 1. Pulse times
    are t = row/origFs on the recording's clock, so row r is at
    continuous time (r-1)/origFs, and at a signal's rate Fs sample =
    round((t_on - 1/origFs)*Fs) + 1 (1-based): the sample that produced
    the onset at the recording rate, the nearest sample of a derived
    signal. duration = pulse length in samples at Fs (inclusive).
  - artifact: the periods erased before the signals were derived, as
    [begsample endsample] rows on a raw structure's sampleinfo (every
    sample a period touches), for cfg.artfctdef.<type>.artifact.

  See also epochMatrixFieldTrip, sessionDataFieldTrip, ChronuxDataset.
```

</details>

##### FieldTripExport.artifact

```matlab
art = artifact(intervals, data)
```

FieldTrip artifact matrix of [k x 2] second periods.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `intervals` | `(:,2) double` | *(required)* |  |
| `data` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  art = FieldTripExport.artifact(IV, DATA) gives the periods IV
  ([tStart tEnd) seconds on the continuous clock, as the
  extract's info.artifacts.intervals) as [begsample endsample]
  rows of the raw structure DATA, on its sampleinfo: every
  sample of the signal a period touches (EphysDataset.intervalRows),
  so a period shorter than one sample of a derived signal still
  marks one. It is the matrix ft_rejectartifact reads from
  cfg.artfctdef.<type>.artifact; [] with no periods.
```

</details>

##### FieldTripExport.continuous

```matlab
data = continuous(X, Fs, opts)
```

FieldTrip raw structure of a continuous signal, one trial.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `X` | `(:,:)` | *(required)* | `mustBeNumeric` |
| `Fs` | `(1,1) double` | *(required)* | `mustBePositive` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Label` | `string` | `string.empty` |  |
| `ChanType` | `(1,1) string` | `"lfp"` |  |
| `ChanUnit` | `(1,1) string` | `"uV"` |  |
| `Positions` | `double` | `[]` |  |
| `OrigFs` | `(1,1) double` | `Fs` | `mustBePositive` |
| `Class` | `(1,1) string` | `"double"` | `mustBeMember(opts.Class, ["double","single"])` |
| `Cfg` | `(1,1) struct` | `struct()` |  |

<details><summary>Help text</summary>

```text
  data = FieldTripExport.continuous(X, Fs) with X [nSamples x
  nChan], row k at t = (k-1)/Fs (this pipeline's convention):
  trial{1} = X.', time{1} = (0:N-1)/Fs, sampleinfo = [1 N].
  Options:
    Label      nChan names (default ch1..chN)
    ChanType   hdr.chantype, "lfp" by default
    ChanUnit   hdr.chanunit, "uV" by default
    Positions  [nChan x 2|3] site positions, um: data.elec when all finite
    OrigFs     the recording rate, for hdr.TimeStampPerSample = OrigFs/Fs (default Fs)
    Class      "double" (default) or "single"
    Cfg        fields added to data.cfg
```

</details>

##### FieldTripExport.epochs

```matlab
data = epochs(X, t, opts)
```

FieldTrip raw structure of epochs, a trial per epoch.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `X` | `(:,:,:)` | *(required)* | `mustBeNumeric` |
| `t` | `(:,1) double` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Onsets` | `(:,1) double` | `[]` |  |
| `TrialInfo` |  | `[]` |  |
| `Fs` | `(1,1) double` | `NaN` |  |
| `Label` | `string` | `string.empty` |  |
| `ChanType` | `(1,1) string` | `"lfp"` |  |
| `ChanUnit` | `(1,1) string` | `"uV"` |  |
| `Positions` | `double` | `[]` |  |
| `Class` | `(1,1) string` | `"double"` | `mustBeMember(opts.Class, ["double","single"])` |
| `Cfg` | `(1,1) struct` | `struct()` |  |

<details><summary>Help text</summary>

```text
  data = FieldTripExport.epochs(X, t) with X [nChan x nTime x
  nEpochs] and t the nTime sample times, s from each epoch's
  event (evenly spaced): trial{k} = X(:,:,k), time{k} = t.
  Options, besides Label, ChanType, ChanUnit, Positions, Class
  and Cfg as in continuous:
    Onsets     nEpochs event times, s on the continuous clock of
               the signal (sample k at (k-1)/Fs): gives
               sampleinfo, epoch k's first sample at
               round(Onsets(k)*Fs) + 1 + round(t(1)*Fs). Without
               it there is no sampleinfo (FieldTrip makes one up)
    TrialInfo  nEpochs rows: data.trialinfo (a matrix or a table)
    Fs         the rate, when t alone does not give it exactly
```

</details>

##### FieldTripExport.event

```matlab
ev = event(events, Fs, opts)
```

FieldTrip event struct array from dig-in [t_on t_off] intervals.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `events` | `struct` | *(required)* |  |
| `Fs` | `(1,1) double` | *(required)* | `mustBePositive` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `EventFs` | `(1,1) double` | `Fs` | `mustBePositive` |

<details><summary>Help text</summary>

```text
  ev = FieldTripExport.event(events, Fs, EventFs=origFs): one
  element per pulse at a signal's rate Fs, type = line name,
  value = 1, offset = 0, sample = round((t_on - 1/EventFs)*Fs) + 1
  (1-based), duration = round((t_off - t_on)*Fs) + 1 (samples,
  inclusive). The times count rows of the EventFs clock (t =
  row/EventFs, the recording rate), so sample is the row that
  produced the onset when Fs = EventFs (the default) and the
  nearest sample of a signal derived at another rate.
```

</details>

##### FieldTripExport.hasFieldTrip

```matlab
tf = hasFieldTrip()
```

True when FieldTrip's datatype checkers are on the path.

##### FieldTripExport.spikeTimes

```matlab
spike = spikeTimes(times, Fs, opts)
```

FieldTrip spike structure of spike trains given as times.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `times` | `cell` | *(required)* |  |
| `Fs` | `(1,1) double` | *(required)* | `mustBePositive` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Label` | `string` | `string.empty` |  |
| `DurationSec` | `(1,1) double` | `NaN` |  |
| `Cfg` | `(1,1) struct` | `struct()` |  |

<details><summary>Help text</summary>

```text
  spike = FieldTripExport.spikeTimes(TIMES, Fs) with TIMES a
  cell of spike times, s on the continuous clock (sample k at
  (k-1)/Fs), one per unit: timestamp{u} = round(t*Fs), 0-based
  samples at Fs. Cut trials with
  ft_spike_maketrials (cfg.trl in these timestamps,
  cfg.timestampspersecond = Fs).
  Options:
    Label       one name per unit (default unit1..unitN)
    DurationSec the recording's length: hdr.nSamples
    Cfg         fields added to spike.cfg
```

</details>

##### FieldTripExport.spikeTrials

```matlab
spike = spikeTrials(times, trial, window, opts)
```

FieldTrip spike structure of spikes already cut into trials.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `times` | `cell` | *(required)* |  |
| `trial` | `cell` | *(required)* |  |
| `window` | `(1,2) double` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `NTrials` | `double` | `[]` |  |
| `Onsets` | `(:,1) double` | `[]` |  |
| `Fs` | `(1,1) double` | `NaN` |  |
| `TrialInfo` |  | `[]` |  |
| `Label` | `string` | `string.empty` |  |
| `Cfg` | `(1,1) struct` | `struct()` |  |

<details><summary>Help text</summary>

```text
  spike = FieldTripExport.spikeTrials(TIMES, TRIAL, [pre post])
  with TIMES{u} each unit's spike times, s from its trial's
  event, and TRIAL{u} each spike's trial (1..nTrials): the
  shape ft_spike_maketrials gives, time{u}, trial{u} and
  trialtime = [pre post] for every trial.
  Options:
    NTrials    the number of trials (default: Onsets', else the
               largest trial a spike is in)
    Onsets     nTrials event times, s on the continuous clock:
               with Fs, timestamp{u} = round((onset + t)*Fs),
               the spikes' 0-based samples at Fs, as spike()
    Fs         the recording rate, for the timestamps and hdr
    TrialInfo  nTrials rows: spike.trialinfo
    Label, Cfg as in spikeTimes
  FieldTrip requires timestamp: without Onsets and Fs it is
  round(t*1e6), microseconds from each trial's event (hdr.Fs =
  1e6), which places no spike on the recording.
```

</details>

##### FieldTripExport.trl

```matlab
[T, keep] = trl(onsets, window, Fs, opts)
```

A FieldTrip trial definition around event times.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `onsets` | `(:,1) double` | *(required)* |  |
| `window` | `(1,2) double` | *(required)* |  |
| `Fs` | `(1,1) double` | *(required)* | `mustBePositive` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Info` | `double` | `zeros(numel(onsets), 0)` |  |
| `NSamples` | `(1,1) double` | `Inf` |  |

<details><summary>Help text</summary>

```text
  [trl, keep] = FieldTripExport.trl(onsets, [pre post], Fs)
  gives [begsample endsample offset] rows for ft_redefinetrial
  on a continuous raw structure: the event at onsets(k) s on the
  signal's clock (sample round(t*Fs) + 1), the window [pre post]
  s from it (pre < 0 before the event). Info= adds columns (one
  row per onset, FieldTrip's trialinfo); NSamples= drops the
  trials that run off a signal of that many samples. keep marks
  the onsets kept (not NaN, inside the signal).
```

</details>

##### FieldTripExport.validate

```matlab
[ok, msg] = validate(s, kind)
```

Run FieldTrip's own datatype check when FieldTrip is present.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `s` | `(1,1) struct` | *(required)* |  |
| `kind` | `(1,1) string` | *(required)* | `mustBeMember(kind, ["raw","spike"])` |

<details><summary>Help text</summary>

```text
  [ok, msg] = FieldTripExport.validate(data, "raw" | "spike").
  Without FieldTrip on the path ok is true and msg says so.
```

</details>
