The pipeline prepares data for external analysis toolboxes and never calls them itself. Each toolbox gets its own export format, written by its own exporter. The formats available today are **Chronux** and **FieldTrip**; more will be added, each in the same way ([Adding an export target](Extending-the-Pipeline#adding-an-export-target)).

There are two ways to get data into a toolbox:

- the **Export step** writes one file per format (`<Name>_chronux.mat`, `<Name>_fieldtrip.mat`), which loads on any machine, with or without the recordings ([Export tab](Export-Tab));
- a format's own class builds the structures in memory: **`ChronuxDataset`** hands Chronux functions exactly the arrays and `params` they expect, straight from a recording or an extract file, and **`FieldTripExport`** builds FieldTrip structures from an extract struct.

The sections below cover each format in turn.

Chronux is bundled in [`toolboxes/chronux`](https://github.com/dstolz/ephys_analysis/tree/main/toolboxes/chronux) and is on the path after `addpath_nogit`. FieldTrip is not bundled; install it separately to analyze or validate the FieldTrip export.

```matlab
ChronuxDataset.hasChronux()      % is Chronux on the path?
FieldTripExport.hasFieldTrip()   % is FieldTrip?
```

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

`OnsetRule` decides how an onset time becomes a sample: `"event"` (default) suits digital-input onsets (`t = row/Fs`), `"sample"` suits times on a continuous time base. The two differ by one sample, and at a derived rate a trial onset is accurate to ±1 sample of that rate.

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

## FieldTrip

`FieldTripExport` builds the structures; `EphysDataset.exportFieldTrip` writes them to `<Name>_fieldtrip.mat`. FieldTrip itself is needed only to analyze (and optionally validate) them.

```matlab
F = load("...\SUBJ-ID-1255_260908_103949_fieldtrip.mat");
F.data_LFP        % ft_datatype_raw: one trial spanning the recording
F.spike           % ft_datatype_spike: sorted units, timestamps in recording samples
F.event           % ft_read_event-style events at the recording rate
```

`data_*.hdr.TimeStampPerSample` ties the two clocks together: a spike at recording sample *k* falls at sample `k / TimeStampPerSample` of a 1 kHz LFP trial.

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

% Spike trials: timestamps are recording samples
fsRec = F.spike.hdr.Fs;
r0    = beh.trials.TrialOnsetSample(ok);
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
ev   = FieldTripExport.event(S.events, data.hdr.Fs);
spk  = FieldTripExport.spike(out.Units);
[ok, msg] = FieldTripExport.validate(data, "raw");   % a no-op without FieldTrip
```

## Notes

- The exporters share no code, and no format's output is derived from another's. Changing one never changes the others.
- Chronux averages the **second dimension** when `params.trialave = 1`: channels for `continuous`, trials for `trials`. Pass one channel at a time when you don't want channels averaged.
- Point-process grids can get large: `t` has `(t1 − t0) × SpikeFs + 1` points, and Chronux computes tapers over all of it. Lower `SpikeFs` or shorten `TimeRange` for long recordings.
- `AUX` is in volts, not microvolts.

Full APIs: [ChronuxDataset](API-ChronuxDataset), [FieldTripExport](API-FieldTripExport). File contents: [File formats](File-Formats).
