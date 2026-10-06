`FieldTripExport` is a static class of packaging functions: it builds the data structures [FieldTrip](https://www.fieldtriptoolbox.org/) documents (`ft_datatype_raw`, `ft_datatype_spike`, `ft_read_event`) from what the pipeline already produces. `EphysDataset.exportFieldTrip` writes them to one `.mat` per dataset.

Nothing here reads a recording or calls FieldTrip. FieldTrip is needed only to analyze the result, and optionally to validate it.

FieldTrip and [Chronux](API-ChronuxDataset) are separate toolboxes with separate exporters: they take the same neutral inputs, share no code, and neither output is derived from the other.

**Source:** [`pipeline/@FieldTripExport/FieldTripExport.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/%40FieldTripExport/FieldTripExport.m), [`pipeline/@EphysDataset/exportFieldTrip.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/%40EphysDataset/exportFieldTrip.m)

## Inputs

| Input | Comes from |
| --- | --- |
| an extract struct `S` (`Y`, `events`, `info`) | `EphysDataset.toMat` (the Signals step), loaded or in memory |
| a `units` struct | `EphysDataset.readSortedUnits` / `readPhyUnits` |
| a `detected` struct | `EphysDataset.spikesToMat` |

## Static functions

| Call | Returns |
| --- | --- |
| `data = FieldTripExport.raw(S, "LFP", Class="double")` | a raw structure with **one trial spanning the signal**: `label` (`nChan x 1` cellstr), `time{1}` = `(k−1)/Fs`, `trial{1}` = `[nChan x N]` (the transpose of the pipeline's `[N x nChan]`), `fsample`, `sampleinfo = [1 N]`, `hdr` and `cfg`. `"AUX"` is accepted, with `chanunit` `'V'` instead of `'uV'`. A signal the extract lacks errors `FieldTripExport:SignalMissing` |
| `spike = FieldTripExport.spike(units)` | a spike structure: `label` (`1 x nUnits`, the unit labels), `timestamp{u}` = 0-based recording samples (Kilosort's `spike_times`), `hdr` (`Fs = units.fs`, `FirstTimeStamp = 0`, `TimeStampPerSample = 1`, and the units struct without its spike times in `hdr.orig`, quality metrics included), `cfg`. No `time` / `trial` fields: cut trials in FieldTrip |
| `spike = FieldTripExport.spikeFromDetected(detected)` | the same, one "unit" per detected channel |
| `event = FieldTripExport.event(events, Fs, EventFs=)` | one element per digital pulse at a signal's rate `Fs`: `type` (line name), `sample` = `round((t_on − 1/EventFs)·Fs) + 1` (1-based), `value = 1`, `offset = 0`, `duration` = `round((t_off − t_on)·Fs) + 1` (inclusive, in samples), sorted by sample. The pulse times count rows of the `EventFs` clock (`t = row/EventFs`), so at `Fs = EventFs` (the default) `sample` is the row that produced the onset, and at another rate the signal's nearest sample |
| `art = FieldTripExport.artifact(intervals, data)` | artifact periods (`[k x 2]` `[tStart tEnd)` seconds on the continuous clock, as the extract's `info.artifacts.intervals`) as `[begsample endsample]` rows of the raw structure `data`, on its `sampleinfo`: every sample a period touches, so a period shorter than one sample of a derived signal still marks one. It is the matrix `ft_rejectartifact` reads from `cfg.artfctdef.<type>.artifact`; `[]` with no periods |
| `[ok, msg] = FieldTripExport.validate(s, kind)` | runs `ft_datatype_raw` or `ft_datatype_spike` (`kind` is `"raw"` or `"spike"`) when FieldTrip is on the path; a no-op otherwise |
| `FieldTripExport.hasFieldTrip()` | is FieldTrip on the path? |

`hdr` of a raw structure carries `Fs`, `nChans`, `nSamples`, `nSamplesPre = 0`, `nTrials = 1`, `label`, `chantype`, `chanunit`, `FirstTimeStamp = 0`, `TimeStampPerSample = origFs/Fs`, and `orig` (`signal`, `origFs` and the extract's `info` of that signal). `raw` itself does not fill `cfg.event` or `cfg.artfctdef`; `exportFieldTrip` adds both when it writes the file.

Raw and spike structures share the recording clock through `hdr.TimeStampPerSample`: FieldTrip reads timestamp *k* as sample *k*/`TimeStampPerSample` + 1, so a spike at (0-based) sample *k* of a 30 kHz sort lines up with sample *k*/30 + 1 of a 1 kHz LFP, the LFP row at `t = k/30000` s. Kilosort's index *k* ↔ `t = k/fs` matches this repository's `t = (row−1)/Fs`, so there is no off-by-one.

## `EphysDataset.exportFieldTrip`

```matlab
out = ds.exportFieldTrip();                          % <outputFolder>/<Name>_fieldtrip.mat
out = ds.exportFieldTrip(Signals="LFP", Units=false, Detected=false);
out = ds.exportFieldTrip(Extract=S, Units=units, File="D:\ft\subj1.mat", Overwrite=true);
```

Options (shared with `exportChronux`, plus `Validate`): `File`, `Extract` (the extract files, or a `toMat`-shaped struct), `Signals` (a subset of `LFP`, `MUA`, `SPIKE`, `AUX`), `Units` (a units struct, or `false`), `Groups`, `UnitQuality` (default `true`: the units are read with their quality metrics, `EphysDataset.unitQuality`), `Detected` (a spikes file, a `detected` struct, or `false`), `Sources` (provenance for inputs passed as structs), `Events`, `Validate`, `Overwrite`, `MatVersion`, `Provenance` (the run's `ephysProvenance`; made here when not given).

The file holds `data_LFP` / `data_MUA` / `data_SPIKE` / `data_AUX` (only for the signals exported), `spike`, `spikeDetected`, `event` and `export`. Each `data_<SIG>` carries its own events at its own rate in `cfg.event` (`FieldTripExport.event` with `EventFs` = the recording rate), and the artifact periods erased before the signals were derived in `cfg.artfctdef.preprocessing.artifact` (`FieldTripExport.artifact`). `event` is at the recording rate. `export` records `tool`, `created`, `dataset`, `sourceFolder`, `signals`, `eventFs`, `artifacts` (the extract's `info.artifacts`), `nUnits`, `sources`, `validation`, `fieldtripOnPath` and `provenance`. Absent spike sources are `[]`; absent signals are simply not there. `out` reports `file`, `bytes`, `seconds`, `signals`, `nUnits`, `nEvents`, `validation` and `sources`.

Errors: `EphysDataset:exportFieldTrip:Exists` (the file exists and `Overwrite` is off) and, from the shared input resolution, `:NoExtract`, `:Extract`, `:SignalMissing`, `:Units`, `:NoSpikes`; warnings `:Validate` (FieldTrip rejected a structure) and `:NoUnitQuality` (no quality metrics; the units are exported without them). The file is written atomically.

## Using the file in FieldTrip

Build `trl` with `ft_definetrial` from a signal's own `cfg.event` (or yourself from the behavior file's sample columns), keeping the two clocks straight: LFP trials in samples of `data_LFP`, spike trials in recording samples (`ft_spike_maketrials` with `trlunit = 'samples'` and the LFP `hdr` maps them through `TimeStampPerSample`). `ft_rejectartifact` with a signal's `cfg.artfctdef` drops the trials that touch an erased artifact period. A worked example is on [Analysis toolbox exports](Analysis-Toolbox-Exports#cutting-trials).

Tested by [`test_FieldTripExport.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_FieldTripExport.m) (structure shapes, event samples at the recording and a derived rate, artifact rows, each signal's `cfg.event` and `cfg.artfctdef`, and `validate` as a no-op without FieldTrip); the exported variables are checked in `test_EphysDataset`.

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
| [`ev = event(events, Fs, opts)`](#fieldtripexportevent) | FieldTrip event struct array from dig-in [t_on t_off] intervals. |
| [`tf = hasFieldTrip()`](#fieldtripexporthasfieldtrip) | True when FieldTrip's datatype checkers are on the path. |
| [`data = raw(S, sig, opts)`](#fieldtripexportraw) | FieldTrip raw structure for one signal of a toMat extract. |
| [`spike = spike(units)`](#fieldtripexportspike) | FieldTrip spike structure from a readSortedUnits struct. |
| [`spike = spikeFromDetected(detected)`](#fieldtripexportspikefromdetected) | FieldTrip spike structure from spikesToMat's detected struct. |
| [`[ok, msg] = validate(s, kind)`](#fieldtripexportvalidate) | Run FieldTrip's own datatype check when FieldTrip is present. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `labels = labelsFor(S, nCh, sig)` | private, Static | The signal's own labels (AUX), else info.labels, else ch1..N. |
| `[unit, name] = unitsFor(S, sig)` | private, Static | FieldTrip chanunit and a units name: uV unless info says volts. |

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
  calls FieldTrip. They take the neutral inputs the pipeline already
  produces - the extract struct written by EphysDataset.toMat (Y, events,
  info), the units struct from EphysDataset.readSortedUnits, and the
  detected struct from EphysDataset.spikesToMat - and return structs in
  the shapes FieldTrip documents (ft_datatype_raw, ft_datatype_spike,
  ft_read_event). EphysDataset.exportFieldTrip writes them to a .mat.

  FieldTrip is never required. When it is on the path, validate() runs
  ft_datatype_raw / ft_datatype_spike on the structs as a check.

  Conventions
  -----------
  - raw: one trial spanning the whole signal; trial{1} is [nChan x N]
    (the transpose of this pipeline's [N x nChan]); time{1} = (k-1)/Fs;
    sampleinfo = [1 N]; hdr.TimeStampPerSample = origFs/Fs so raw and
    spike timestamps share the recording's sample clock.
  - spike: timestamp{u} are 0-based recording samples (Kilosort's
    spike_times), hdr.Fs the sorter's rate, FirstTimeStamp = 0,
    TimeStampPerSample = 1. No trial fields: cut trials in FieldTrip
    with ft_spike_maketrials.
  - event: one element per digital-input pulse, value = 1. Pulse times
    are t = row/origFs on the recording's clock, so row r is at
    continuous time (r-1)/origFs, and at a signal's rate Fs sample =
    round((t_on - 1/origFs)*Fs) + 1 (1-based): the sample that produced
    the onset at the recording rate, the nearest sample of a derived
    signal. duration = pulse length in samples at Fs (inclusive).
  - artifact: the periods erased before the signals were derived, as
    [begsample endsample] rows on a raw structure's sampleinfo (every
    sample a period touches), for cfg.artfctdef.<type>.artifact.

  See also EphysDataset.exportFieldTrip, EphysDataset.exportChronux.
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

##### FieldTripExport.raw

```matlab
data = raw(S, sig, opts)
```

FieldTrip raw structure for one signal of a toMat extract.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `S` | `(1,1) struct` | *(required)* |  |
| `sig` | `(1,1) string` | *(required)* | `mustBeMember(sig, ["LFP","MUA","SPIKE","AUX"])` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Class` | `(1,1) string` | `"double"` | `mustBeMember(opts.Class, ["double","single"])` |

<details><summary>Help text</summary>

```text
  data = FieldTripExport.raw(S, "LFP") with S = load("x_extract.mat").
```

</details>

##### FieldTripExport.spike

```matlab
spike = spike(units)
```

FieldTrip spike structure from a readSortedUnits struct.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `units` | `(1,1) struct` | *(required)* |  |

##### FieldTripExport.spikeFromDetected

```matlab
spike = spikeFromDetected(detected)
```

FieldTrip spike structure from spikesToMat's detected struct.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `detected` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  One "unit" per channel; timestamps are 0-based samples at the
  recording rate (t = (index-1)/Fs -> sample index-1).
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
