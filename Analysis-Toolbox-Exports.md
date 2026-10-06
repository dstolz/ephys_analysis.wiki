The pipeline prepares data for external analysis toolboxes and never calls them itself. Each toolbox gets its own export format, written by its own exporter. The formats are listed in one place, `EphysPipelineConfig.ExportFormats`, and each has an `EphysDataset.export<Format>` method. The toolbox formats are **Chronux**, **FieldTrip**, **kCSD-python** (current source density) and **NWB 2** (Neurodata Without Borders); alongside them, the **`epochs`** format writes the same data organized by event, for an analysis of your own. More formats can be added in the same way ([Adding an export target](Extending-the-Pipeline#adding-an-export-target)).

```matlab
EphysPipelineConfig.ExportFormats   % ["chronux" "fieldtrip" "epochs" "kcsd" "nwb"]
```

There are two ways to get data into a toolbox:

- the **Export step** writes one file per format (`<Name>_chronux.mat`, `<Name>_fieldtrip.mat`, `<Name>_epochs.mat`, `<Name>_kcsd.npz`, `<Name>.nwb`), which loads on any machine, with or without the recordings ([Export tab](Export-Tab));
- a format's own class or method builds the structures in memory: **`ChronuxDataset`** hands Chronux functions exactly the arrays and `params` they expect, straight from a recording or an extract file, **`FieldTripExport`** builds FieldTrip structures from an extract struct, **`KCSDExport`** builds kCSD-python's electrode positions and potentials, and **`EphysDataset.eventEpochs`** returns the epoch struct.

In the examples below, `ds` is an `EphysDataset` and `out` is its `DatasetOutputs` object, which finds the dataset's processed files (extract, behavior, units, exports) and loads each one when its property is read. Get it from the dataset, or build it from the output folder alone; no recording data is needed:

```matlab
out = ds.outputs();                                                  % from an EphysDataset
out = DatasetOutputs("D:\EPHYS\out\SUBJ-ID-1255_260908_103949");     % or from the output folder
```

See [Loading outputs](Loading-Outputs) for a walkthrough and [DatasetOutputs](API-DatasetOutputs) for the full API.

The sections below cover each format in turn.

Chronux is bundled in [`toolboxes/chronux`](https://github.com/dstolz/ephys_analysis/tree/main/toolboxes/chronux) and is on the path after `addpath_nogit`. FieldTrip is not bundled; install it separately to analyze or validate the FieldTrip export. kCSD-python is needed only to analyze the `.npz` (writing it needs no Python). The NWB file is written by Python: it needs an environment with pynwb and nwbinspector ([Installation](Installation#optional-a-python-for-the-nwb-export)).

```matlab
ChronuxDataset.hasChronux()      % is Chronux on the path?
FieldTripExport.hasFieldTrip()   % is FieldTrip?
```

The exported units carry their quality metrics (firing rate, ISI violations, presence ratio, amplitude cutoff, SNR, drift; `Export.UnitQuality`, or `UnitQuality=true` on each exporter, on by default): as fields of `units` in the Chronux file, in `spike.hdr.orig` in the FieldTrip file, as `quality` on each unit of the epochs, and as columns of the NWB units table. A sort whose metrics cannot be computed is exported without them, with a warning.

## ChronuxDataset

```matlab
cx = ChronuxDataset(ds, Signal="LFP");                              % an EphysDataset (derives the signal)
cx = ChronuxDataset("D:\EPHYS\out\SUBJ-ID-1255_260908_103949_extract_LFP.mat", Signal="LFP");
cx = ChronuxDataset(S, Signal="MUA");                               % an already-loaded extract struct
cx = ChronuxDataset(X, Fs=1000);                                    % a [nSamples x nChannels] microvolt matrix
```

| `Signal` | Data |
| --- | --- |
| `"LFP"`, `"MUA"`, `"SPIKE"`, `"AUX"` | the derived signal (computed with `deriveSignals` for a dataset source, or read from an extract file) |
| `"RAW"` | the broadband amplifier data at the recording rate |

The signal is read lazily, on first use. Analysis parameters live on the object and can be overridden per call: `Tapers`, `Pad`, `Fpass`, `Err`, `TrialAve`, and `SpikeFs` for the point-process grid.

| Method | Returns | Feeds |
| --- | --- | --- |
| `continuous` | `[nSamples x nChannels]` double | `mtspectrumc`, `mtspecgramc`, `coherencyc`, … |
| `trials(onsets, twin)` | `[nTime x nTrials]` (or `× nChannels`) epochs | the same, with `params.trialave = 1` |
| `spikes` | `1 x nUnits` struct array with field `times` | `mtspectrumpt`, `coherencypt`, `psth` |
| `spikeTrials(onsets, twin)` | one Chronux trial per onset | the same |
| `binnedSpikes` | `[nBins x nUnits]` counts | `mtspectrumpb`, `coherencypb` |
| `eventOnsets(line)` | digital-input onset times | trial triggers for the two methods above |

Every data method also returns the `params` struct that belongs with **that** data, so `params.Fs` can never drift away from what you passed.

`ChronuxDataset` selects and repackages; it never changes sample values. Trials that cannot be filled from the recording, or that hold non-finite samples, are dropped and listed in the returned `info` rather than being patched.

### LFP spectrum

```matlab
cx = ChronuxDataset(out.signalFile("LFP"), Signal="LFP");
cx.Tapers = ChronuxDataset.tapersFor(2, 10);            % ±2 Hz smoothing over a 10 s window
[data, params] = cx.continuous(Channels=1, TimeRange=[0 10], Fpass=[0 100]);
[S, f] = mtspectrumc(data, params);
plot(f, 10*log10(S));
```

`tapersFor(W, T)` returns the `[TW K]` pair with the most tapers Chronux allows for a half-bandwidth of `W` Hz over `T` seconds. For a spectrogram, `T` is the moving window, not the recording.

### Trial-averaged spectrogram

```matlab
beh    = out.Behavior;
onsets = beh.trials.TrialOnset(beh.trials.PairingFlag == "ok");    % or cx.eventOnsets("InTrial")
movingwin = [0.5 0.05];
cx.Tapers = ChronuxDataset.tapersFor(4, movingwin(1));
[D, params, T, info] = cx.trials(onsets, [-0.5 1.5], Channels=5, TrialAve=1);
fprintf("%d of %d trials used\n", info.nTrials, numel(onsets));
[S, t, f] = mtspecgramc(D, movingwin, params);
imagesc(t + info.twin(1), f, 10*log10(S).');  axis xy
```

`OnsetRule` decides how an onset time becomes a sample: `"event"` (default) suits digital-input onsets (`t = row/Fs` at the recording rate) and puts each on row `round((t − 1/EventFs)·Fs) + 1` of the signal, the sample nearest the recording row that produced it; `"sample"` (`round(t·Fs) + 1`) suits times on a continuous time base. At the recording rate the two differ by exactly one sample; at a derived rate an `"event"` onset lands within half a sample of its recording row.

### Spike trains

```matlab
[sp, pp, t, si] = cx.spikes(Groups="good", SpikeFs=1000);    % sorted units of the attached dataset
[S, f, R] = mtspectrumpt(sp(1), pp, 0, t);
```

Pass the returned `t`. Left to itself, `mtspectrumpt` builds its grid from the first and last spike, so the rate it reports would depend on when the neuron happened to fire; `t` spans the analysis window (the recording by default) at `SpikeFs`.

### Spike–field coherence

`coherencycpt` builds its grid from the continuous data, so the spikes must be on the same zero-based clock and `params.Fs` must be the continuous rate:

```matlab
win = [10 70];
[lfp, pc, ci] = cx.continuous(Channels=8, TimeRange=win);
sp  = cx.spikes(Units=3, TimeRange=win, TimeBase="window", SpikeFs=cx.Fs);
[C, phi, S12, S1, S2, f] = coherencycpt(lfp, sp, pc);
```

### Using the exported Chronux file instead

The export holds the same shapes, so a machine without the recordings can analyze them:

```matlab
C = load("...\SUBJ-ID-1255_260908_103949_chronux.mat");
[S, f] = mtspectrumc(C.LFP.data(:, 1), C.LFP.params);
[Sp, f2, R] = mtspectrumpt(C.sp(1), C.LFP.params, 0, C.LFP.t);
```

`C.units` describes the units of `C.sp`, in the same order, with their quality metrics; `unitTable(C.units)` makes it a table.

## FieldTrip

`FieldTripExport` builds the structures; `EphysDataset.exportFieldTrip` writes them to `<Name>_fieldtrip.mat`. FieldTrip itself is needed only to analyze (and optionally validate) them.

```matlab
F = load("...\SUBJ-ID-1255_260908_103949_fieldtrip.mat");
F.data_LFP        % ft_datatype_raw: one trial spanning the recording
F.spike           % ft_datatype_spike: sorted units, timestamps in 0-based recording samples
F.event           % ft_read_event-style events at the recording rate
```

`data_*.hdr.TimeStampPerSample` ties the two clocks together: FieldTrip reads a spike at recording sample *k* (0-based) as sample `k / TimeStampPerSample + 1` of a 1 kHz LFP trial. Each `data_*.cfg.artfctdef.preprocessing.artifact` lists the samples of that signal the erased artifact periods cover, the matrix `ft_rejectartifact` reads.

### Cutting trials

Build `trl` yourself from the behavior file's sample columns. The LFP trials and the spike trials use different units, which is the usual source of confusion:

```matlab
% --- needs FieldTrip on the path ---
beh  = load("...\SUBJ-ID-1255_260908_103949_behavior.mat").behavior;
ok   = beh.trials.PairingFlag == "ok";
pre  = 0.5;  post = 1.5;

% LFP trials: samples of data_LFP (its own rate)
fsLFP = F.data_LFP.hdr.Fs;
s0    = beh.trials.TrialOnsetSample_LFP(ok);
trl   = [s0 - round(pre*fsLFP), s0 + round(post*fsLFP), repmat(-round(pre*fsLFP), nnz(ok), 1)];
cfg = []; cfg.trl = trl;
dataTrials = ft_redefinetrial(cfg, F.data_LFP);

% Spike trials: timestamps are 0-based recording samples
fsRec = F.spike.hdr.Fs;
r0    = beh.trials.TrialOnsetSample(ok) - 1;     % the onset's row, 0-based like the timestamps
cfgS = [];
cfgS.trl = [r0 - round(pre*fsRec), r0 + round(post*fsRec), repmat(-round(pre*fsRec), nnz(ok), 1)];
cfgS.timestampspersecond = fsRec;
spikeTrials = ft_spike_maketrials(cfgS, F.spike);
```

Then the usual FieldTrip analyses, e.g. `ft_freqanalysis` on `dataTrials`, or `ft_spike_psth` on `spikeTrials`.

### Building structures without the export

```matlab
S    = out.Extract;                       % or any toMat-shaped struct
data = FieldTripExport.raw(S, "LFP");
ev   = FieldTripExport.event(S.events, data.hdr.Fs, EventFs=S.info.origFs);   % events at the LFP rate
spk  = FieldTripExport.spike(out.Units);
[ok, msg] = FieldTripExport.validate(data, "raw");   % a no-op without FieldTrip
```

## kCSD-python

`ds.exportKCSD` writes `<Name>_kcsd.npz`, a NumPy archive with the LFP and the probe positions of its channels as the arrays [kCSD-python](https://github.com/Neuroinflab/kCSD-python)'s estimators take (`KCSD1D(ele_pos, pots, ...)`, `KCSD2D`), in kCSD-python's units: `ele_pos` in mm, `pots` in mV. The packaging is done by `KCSDExport`; Python is not needed to write the file.

```matlab
r = ds.exportKCSD();                                  % the dataset's probe; or ProbeFile="C:\probes\A1x16.json"
K = readNPZ(r.file, ["ele_pos" "pots" "fs"]);         % pots is [n_ele x N] mV
K = out.KCSD;                                         % every array, meta decoded
```

```python
import numpy as np
from kcsd import KCSD1D, KCSD2D
d = np.load("SUBJ-ID-1255_260908_103949_kcsd.npz")
K = KCSD1D if d["ele_pos"].shape[1] == 1 else KCSD2D
k = K(d["ele_pos"], d["pots"][:, :1000], sigma=0.3)   # the first second at fs = 1 kHz
```

- The electrodes are the LFP channels on the dataset's probe (its own, a probe rule's or the default probe), less the bad channels the Signals step interpolated, in probe order: by shank, then from the top of the shank down, then left to right.
- The layout is 1-D (the position along the shank) on a single column of one shank, else 2-D; `Dim=1` or `2` forces it.
- The digital-input pulses are there as `event_names`, `event_line` and `event_onset_sample` / `event_offset_sample`, 0-based LFP samples (`round((t − 1/eventFs)·fs)`); the erased artifact periods as `artifact_samples`, so `pots[:, start:stop]` is an erased stretch.
- The export stops with an error when there is no probe, when fewer than `dim + 1` electrodes are left, or when two electrodes share a position.
- Sorted units, detected spikes and behavior are not part of it.

Every array, and a worked Python example around a stimulus line: [File formats](File-Formats#kcsd-export-ephysdatasetexportkcsd-the-export-step).

## NWB 2

`ds.exportNWB` writes `<Name>.nwb`, an [NWB 2](https://www.nwb.org) file. MATLAB stages the data; `nwb_export.py` builds the file with pynwb and checks it with nwbinspector, whose findings all go to `<Name>_nwbinspector.json` (those of importance `CRITICAL` and above warn). It holds the electrodes on the probe, LFP / MUA / SPIKE (float32 µV, `conversion` 1e-6 to volts), AUX, the sorted units with their quality metrics, the paired trials of the behavior file, each digital line's pulses and the erased artifact periods (`invalid_times`). Threshold-detected spikes are not exported: NWB has no table for them.

```matlab
r   = ds.exportNWB(Metadata=struct('Species', "Mus musculus", 'Sex', "F", 'Age', "P90D", ...
          'Location', "AC", 'TimeZone', "America/New_York"));
lfp = h5read(r.file, '/processing/ecephys/LFP/LFP/data').';   % [samples x channels], µV
st  = h5read(r.file, '/units/spike_times');
ix  = h5read(r.file, '/units/spike_times_index');             % unit k: st(ix(k-1)+1 : ix(k))
```

- NWB holds one clock. Trial and pulse times are moved to the continuous clock, `(round(t·Fs) − 1)/Fs`, the time of the recording sample that produced them.
- Nothing is made up for metadata that is not given. nwbinspector reports a subject without species, sex or age, so give them in `Metadata` (in a config, `Export.NWB`, set on the Export tab).
- The Python is `PythonExe` / `CondaEnv` (`Export.NWB.PythonExe`), else the Sorting step's.
- `out.NWB` gives the file and the provenance it records; read the data with pynwb, MatNWB or `h5read`.

What each group of the file holds: [File formats](File-Formats#nwb-export-ephysdatasetexportnwb-the-export-step).

## Event-organized (epoch) data

`ds.eventEpochs` cuts the derived signals, the sorted units and the detected spikes into one epoch per event and returns them as one struct, aligned trial by trial. `ds.exportEpochs` saves that struct as `<Name>_epochs.mat` (the Export step's `epochs` format), and the Export tab's **Epochs to workspace** button puts it in the base workspace as `epochs_<Name>` without writing a file. Nothing is averaged, smoothed or resampled.

```matlab
E = ds.eventEpochs(EventSource="behavior", Window=[-0.2 0.5]);   % one epoch per paired trial
E = ds.eventEpochs(EventSource="line", EventLine="Stim");        % one epoch per Stim pulse
E = ds.eventEpochs(EventSource="times", Times=[12.5 30.1 47.8]);  % your own onsets, in that order
out = ds.exportEpochs(EventSource="behavior", Overwrite=true);  % <output folder>/<Name>_epochs.mat

k   = E.signals.LFP.info.keptTrials;                        % the rows of E.trials the LFP holds
lfp = E.signals.LFP.data(:, E.trials.EpochComplete(k), 1);  % [nTime x nEpochs] of channel 1
raster = E.units(3).times;                                  % spike times per epoch, 0 at the onset
```

The epochs are cut by `ChronuxDataset.trials` (continuous data) and `ChronuxDataset.spikeTrials` (spike times), so the sample alignment and the half-open spike window are exactly the documented ones: with the default `"event"` onset rule, epoch *i* holds rows `base(i) + round(tPre·Fs) … base(i) + round(tPost·Fs)` with `base(i) = round((onset − 1/eventFs)·Fs) + 1`, and a spike belongs to it when `onset + tPre < t ≤ onset + tPost`, the onset taken on the spikes' clock (`(row − 1)/eventFs`, so a spike in the onset's own sample is at 0).

| Field of `E` | Contents |
| --- | --- |
| `event` | the events: `source`, `name`, `window`, `onsetRule`, `eventFs` (the recording rate), `nEpochs`, `onsets` / `offsets` / `durations`, the recording range, what the selection dropped, `nArtifact`, and the pairing status for the behavior source |
| `trials` | table, one row per epoch: `EpochIndex`, `EpochOnset`, `EpochOffset`, `EpochDuration`, `EpochComplete`, `EpochArtifact` (the window touches an artifact period), plus `EventIndex` (row in the line's event list) or `BehaviorRow` and every behavior trial column |
| `signals` | per signal (`LFP`, `MUA`, `SPIKE`, `AUX`): `data` `[nTime x nEpochs x nChan]`, `t` (seconds from the onset), `fs`, `labels`, `units`, `nIncomplete`, `nNonFinite`, `nArtifact`, `info` (`keptTrials`, `droppedArtifact`) |
| `units` | per unit: `id`, `label`, `class`, `group`, `channel`, `channelName`, `times` (`{1 x nEpochs}`), `counts`, `quality` |
| `detected` | the same per detected channel, or `[]` |
| `artifacts` | the artifact periods the Signals step erased (the extract's `info.artifacts`) |
| `spikes`, `behavior`, `meta` | how spike times are stamped; the session and pairing the events came from; provenance |

| Option | Default | Meaning |
| --- | --- | --- |
| `EventSource` | `"line"` | `"line"` (a digital line), `"behavior"` (the paired Epsych2 trials, whose columns ride along), `"times"` (`Times=`) |
| `EventLine` | `""` | the line; blank uses the trial line when the extract has it, else the only line |
| `Behavior` | the behavior file, else the associated session with its recorded pairing | a pairing that is not approved warns (`EphysDataset:eventEpochs:PairingNotApproved`) |
| `Window` | `[-0.2 0.5]` | `[tPre tPost]` seconds around each onset |
| `OnsetRule` | `"event"` | `"event"` or `"sample"`, as in `ChronuxDataset.trials` |
| `Incomplete` | `"nan"` | a window past the recording: pad with `NaN` (and `EpochComplete` false), `"drop"` or `"error"` |
| `NonFinite` | `"keep"` | an epoch holding `NaN`/`Inf`: keep, `"drop"` or `"error"` |
| `Artifacts` | `"drop"` | an epoch whose window touches an artifact period the Signals step erased: left out of the signals (`"drop"`) or kept (`"keep"`); `EpochArtifact` flags it either way |
| `SpikeTimeBase` | `"onset"` | spike stamps: `"onset"` (0 at the event), `"window"` (0 at the window start) or `"absolute"` |
| `Class` | `"double"` | `"single"` or `"asis"` for the epoched samples |
| `MinDurationSec`, `MaxDurationSec` | `0`, `Inf` | pulse-length filter for the `"line"` source |
| `Extract`, `Signals`, `Units`, `Groups`, `UnitQuality`, `Detected`, `Sources`, `Events` | as for the other exporters | |

By default a window past the recording or `NaN` samples drop no epoch, but an epoch that touches an artifact period is left out of the signals (`Artifacts="drop"`), as the analysis module leaves it out. With `Incomplete="drop"`, `NonFinite="drop"` or `Artifacts="drop"` a signal holds fewer epochs than `trials` has rows, and its `info.keptTrials` names the rows it kept; the spike epochs always cover every row. In a config these options are the `Export.Epoch*` fields ([Pipeline configs](Pipeline-Configs#export)); the file's variables are in [File formats](File-Formats#epoch-export).

For quick-look figures from the same alignment (PSTHs, evoked potentials, tuning curves, with trial filtering and grouping), use the `analysis/` module instead ([Analysis scripting](Analysis-Scripting)).

## Notes

- The exporters share no code, and no output is derived from another's: the Chronux, FieldTrip, kCSD and NWB files are each built from the same inputs by their own exporter. Changing one never changes the others. The epoch format reuses `ChronuxDataset`'s trial cutting (not the Chronux export file), so its alignment is the one documented above.
- Chronux averages the **second dimension** when `params.trialave = 1`: channels for `continuous`, trials for `trials`. Pass one channel at a time when you don't want channels averaged.
- Point-process grids can get large: `t` has `(t1 − t0) × SpikeFs + 1` points, and Chronux computes tapers over all of it. Lower `SpikeFs` or shorten `TimeRange` for long recordings.
- `AUX` is in volts, not microvolts.

Full APIs: [ChronuxDataset](API-ChronuxDataset), [FieldTripExport](API-FieldTripExport), [EphysDataset](API-EphysDataset) (`eventEpochs`, `exportEpochs`, `exportKCSD`, `exportNWB`). File contents: [File formats](File-Formats).
