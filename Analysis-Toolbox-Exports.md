External analysis toolboxes (Chronux, FieldTrip, kCSD and iCSD, neuroGLM, mTRF) get their data from the **dataset browser**: it cuts the processed outputs around an event, or hands over whole sessions, and small connectors turn the result into the structures each toolbox documents. The connectors only select and re-package: they never change a sample value and never call the toolbox, which is needed only to analyze. The pipeline's own **Export step** writes one format, an **NWB 2** file, for other tools and for archiving ([below](#nwb-2)).

<!-- toc -->
**Contents**

- [Which route to use](#which-route-to-use)
- [The browser's connectors](#the-browsers-connectors)
- [Chronux](#chronux)
  - [LFP spectrum](#lfp-spectrum)
  - [Trial-averaged spectrogram](#trial-averaged-spectrogram)
  - [Spike trains](#spike-trains)
  - [Spike–field coherence](#spikefield-coherence)
  - [From the dataset browser](#from-the-dataset-browser)
- [FieldTrip](#fieldtrip)
  - [Cutting trials](#cutting-trials)
  - [Building structures without the browser](#building-structures-without-the-browser)
- [kCSD and iCSD](#kcsd-and-icsd)
- [neuroGLM and mTRF](#neuroglm-and-mtrf)
- [NWB 2](#nwb-2)
- [Event-organized (epoch) data](#event-organized-epoch-data)
- [Notes](#notes)

<!-- /toc -->

## Which route to use

| You want | Use |
| --- | --- |
| A file other tools read (pynwb, MatNWB, NWB-aware viewers), to share or to archive a dataset | the pipeline's Export step, `ds.exportNWB` ([NWB 2](#nwb-2)) |
| Chronux, FieldTrip, kCSD or iCSD, neuroGLM or mTRF on the trials of one or many datasets, grouped by trial parameters | the dataset browser's connectors: single epochs (`R.epochs`) or whole sessions (`B.Sessions`) handed to a bundled script ([below](#the-browsers-connectors)) |
| A toolbox on one dataset's signal or spikes, without the browser | the packaging classes on `DatasetOutputs` data: `ChronuxDataset`, `FieldTripExport` |

The NWB file is the only export the pipeline writes; there are no per-toolbox files to keep in step with the code, so a toolbox analysis always starts from the processed outputs ([Loading outputs](Loading-Outputs)) through the browser or the classes. The connectors have pages of their own, which this one does not repeat: [Dataset browser scripting](Dataset-Browser-Scripting) (the result, the sessions, the post-processing scripts), [NeuroGLM connector](NeuroGLM-Connector), [mTRF connector](mTRF-Connector) and [CSD connectors](CSD-Connectors) (iCSD and kCSD).

## The browser's connectors

Each connector comes in two forms, one for each way the browser hands over data:

- **Epochs.** Tick **Keep single trials, not just averages** (`keepEpochs=true`) and press **Compute**: `R.epochs(k)` holds dataset `R.keys(k)`'s single epochs, cut as the browser cut them (the window around the event, the trials kept and grouped). `R.data` has the group averages.
- **Whole sessions.** Press **Raw Data** (`B.loadSessions()`): `B.Sessions` holds each dataset on its own clock (the whole signal, or every unit's spike times), with its events, its trials and the periods the Signals step erased.

A signal comes at its rate on file, or at the lower rate the browser's **Downsample...** sets for it (low-pass filtered first, so nothing aliases). Every structure the connectors build keeps the dataset's recorded variables (`cfg.variables.probeDepth`; neuroGLM's `expt.param.variables`).

| Toolbox | Browser script (`analysis/browser_scripts`) | Builders | More |
| --- | --- | --- | --- |
| Chronux | [`S_DatasetBrowserToChronux.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/browser_scripts/S_DatasetBrowserToChronux.m) | `ChronuxDataset` | [Chronux](#chronux) |
| FieldTrip | [`S_DatasetBrowserToFieldTrip.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/browser_scripts/S_DatasetBrowserToFieldTrip.m) | `epochMatrixFieldTrip`, `sessionDataFieldTrip` over `FieldTripExport` | [FieldTrip](#fieldtrip) |
| kCSD-python, iCSD | [`S_DatasetBrowserToKCSD.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/browser_scripts/S_DatasetBrowserToKCSD.m), [`S_DatasetBrowserToICSD.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/browser_scripts/S_DatasetBrowserToICSD.m) | `epochMatrixCSD`, `sessionDataCSD`, `kcsdEstimate`, `icsdEstimate` | [kCSD and iCSD](#kcsd-and-icsd), [CSD connectors](CSD-Connectors) |
| neuroGLM | [`S_DatasetBrowserToNeuroGLM.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/browser_scripts/S_DatasetBrowserToNeuroGLM.m) | `sessionDataNeuroGLM`, `NeuroGLMExport` | [NeuroGLM connector](NeuroGLM-Connector) |
| mTRF | [`S_DatasetBrowserToMTRF.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/browser_scripts/S_DatasetBrowserToMTRF.m) | `epochMatrixMTRF`, `sessionDataMTRF`, `mTRFExport` | [mTRF connector](mTRF-Connector) |

To use one, pick it in the browser's **Post-processing script** box and tick **Run it after each Compute or Load**, or run it by hand with the browser `B` in the workspace:

```matlab
B = DatasetBrowser("D:\EPHYS", Visible=false);
B.setFilter(Subjects="SUBJ-ID-1255");  B.tickShown();
B.Settings = epochMatrixSettings(B.Settings, data="LFP", keepEpochs=true);
R = B.compute();                          % epochs: R.epochs
B.loadSessions();                         % whole sessions: B.Sessions
scripts = fullfile(fileparts(which("DatasetBrowser")), "browser_scripts");
run(fullfile(scripts, "S_DatasetBrowserToFieldTrip.m"));   % ftEpochs, ftSessions
```

Each script runs the part its data allows, leaves one struct per dataset in the workspace, optionally saves them (`outDir`), and draws example figures when the toolbox is on the path. It ends by noting what it did, with its settings, in the manifest of every dataset it processed (`custom.browser_fieldtrip`, `custom.browser_chronux`, ...). Copy one and change it for your analysis.

The toolboxes: Chronux is bundled in [`toolboxes/chronux`](https://github.com/dstolz/ephys_analysis/tree/main/toolboxes/chronux) and on the path after `addpath_nogit`. FieldTrip, iCSD, neuroGLM and the mTRF-Toolbox are not bundled; clone them and add them to the path to analyze. kCSD-python runs in a Python with `kcsd`.

```matlab
ChronuxDataset.hasChronux()      % is Chronux on the path?
FieldTripExport.hasFieldTrip()   % is FieldTrip?
```

In the examples below, `ds` is an `EphysDataset` and `out` is its `DatasetOutputs` object, which finds the dataset's processed files and loads each when its property is read ([Loading outputs](Loading-Outputs)):

```matlab
out = ds.outputs();                                                  % from an EphysDataset
out = DatasetOutputs("D:\EPHYS\out\SUBJ-ID-1255_260908_103949");     % or from the output folder
```

## Chronux

`ChronuxDataset` hands Chronux functions exactly the arrays and `params` they expect, from a recording, an extract file, an extract struct, a matrix, or what the browser holds.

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

Every data method also returns the `params` struct that belongs with **that** data, so `params.Fs` can never drift away from what you passed. `ChronuxDataset.makeParams(Fs, Tapers=, Pad=, Fpass=, Err=, TrialAve=)` builds and validates one for data you cut yourself, and `ChronuxDataset.toPointProcess(times)` turns spike times into the `times` struct array Chronux reads.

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

`OnsetRule` decides how an onset time becomes a sample: `"event"` (default) suits digital-input onsets (`t = row/Fs` at the recording rate) and puts each on row `round((t − 1/EventFs)·Fs) + 1` of the signal, the sample nearest the recording row that produced it; `"sample"` (`round(t·Fs) + 1`) suits times on a continuous time base, such as the browser's `toContinuous` times. At the recording rate the two differ by exactly one sample; at a derived rate an `"event"` onset lands within half a sample of its recording row.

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

### From the dataset browser

`S_DatasetBrowserToChronux.m` does both forms for a signal or for spikes. In short:

```matlab
% Epochs: R from B.compute() with keepEpochs=true, a signal; every epoch of a group is a Chronux trial
e      = R.epochs(1);                                    % the first dataset
fs     = 1 / mean(diff(R.t));                            % the epochs' rate
X      = permute(double(e.data), [2 3 1]);               % [nTime x nEpochs x nChan]
g      = e.E.resultGroup == 1;                           % the first group's epochs
params = ChronuxDataset.makeParams(fs, Tapers=[3 5], Fpass=[0 100], TrialAve=1);
[S, f] = mtspectrumc(X(:, g, 1), params);                % trial-averaged spectrum, channel 1

% Whole sessions: a signal session, its kept trials cut around TrialOnset
D  = B.Sessions(1);                                      % Raw Data, an LFP session
on = D.toContinuous(D.trials.TrialOnset(D.kept));        % trial onsets on the signal's clock
cx = ChronuxDataset(D.signal, Fs=D.signalFs, Signal=D.data, ChannelLabels=string(D.channels.label).');
[X, p, T, info] = cx.trials(on, [-0.5 1.5], OnsetRule="sample", TrialAve=1);   % [nTime x nTrials x nChan]
```

A session of spikes (`D.spikes`, the units' times on the continuous clock) goes through `cx.spikes(Times=D.spikes, TimeRange=[0 D.durationSec])` and `cx.spikeTrials(on, win, Spikes=sp, Unit=u, TrialAve=1)`; the script shows it, with the epochs' spikes and an example spectrogram.

## FieldTrip

`FieldTripExport` builds the structures FieldTrip documents (`ft_datatype_raw`, `ft_datatype_spike`, `ft_read_event`); FieldTrip itself is needed only to analyze, and to validate them. The browser's two builders, `epochMatrixFieldTrip` (epochs) and `sessionDataFieldTrip` (whole sessions), call it for you and return one structure per dataset:

```matlab
R = B.compute();                                  % Data LFP, keepEpochs=true
F = epochMatrixFieldTrip(R);                      % a cell column: one ft_datatype_raw per dataset, a trial per epoch
% --- needs FieldTrip on the path ---
cfg = []; cfg.method = 'mtmfft'; cfg.taper = 'hanning'; cfg.foi = 1:100;
cfg.trials = find(F{1}.trialinfo(:, 1) == 1);     % trialinfo = [group trial]: the first group
freq = ft_freqanalysis(cfg, F{1});
```

Spikes work the same: with a **units** or **detected** result, `epochMatrixFieldTrip(R, Fs=arrayfun(@(e) B.source(e.key).fs, R.epochs))` gives `ft_datatype_spike` structures with the spikes already cut into trials (`time`, `trial`, `trialtime`) and their `timestamp` on the recording's samples.

### Cutting trials

A whole session comes as one continuous trial, with the kept trials as `cfg.trl`. The LFP trials and the spike trials use different units, which is the usual source of confusion:

```matlab
% --- needs FieldTrip on the path ---
G = sessionDataFieldTrip(B.Sessions, Window=[-0.5 1.5]);   % one structure per dataset (Data LFP: raw)
cfg = []; cfg.trl = G{1}.cfg.trl;                          % [begsample endsample offset group trial], samples of the signal
dataTrials = ft_redefinetrial(cfg, G{1});

cfg = []; cfg.artfctdef = G{1}.cfg.artfctdef; cfg.artfctdef.reject = 'complete';
dataTrials = ft_rejectartifact(cfg, dataTrials);           % drop the trials touching an erased artifact period
```

For a session of spikes (Data units or detected) the structure holds every spike's `timestamp`, the 0-based samples at the recording rate (`hdr.Fs`), and `cfg.trl` is in those timestamps:

```matlab
G   = sessionDataFieldTrip(B.Sessions, Window=[-0.5 1.5]);   % Data units
cfg = []; cfg.trl = G{1}.cfg.trl; cfg.timestampspersecond = G{1}.hdr.Fs;
spikeTrials = ft_spike_maketrials(cfg, G{1});
cfg = []; cfg.binsize = 0.025;
psth = ft_spike_psth(cfg, spikeTrials);
```

`hdr.TimeStampPerSample` ties the two clocks together: FieldTrip reads a spike at recording sample *k* (0-based) as sample `k / TimeStampPerSample + 1` of a 1 kHz LFP trial. Each signal session's `cfg.event` holds every digital line's pulses (derived events included) at the signal's rate, and `cfg.artfctdef.preprocessing.artifact` the samples of the signal that the erased artifact periods cover, the matrix `ft_rejectartifact` reads.

### Building structures without the browser

The static builders take any signal matrix or spike times:

```matlab
lfp  = out.LFP;                                   % the extract struct, trimmed to the LFP
data = FieldTripExport.continuous(lfp.Y.LFP, lfp.info.LFP.Fs, Label=string(lfp.info.labels), OrigFs=lfp.info.origFs);
ev   = FieldTripExport.event(lfp.events, data.hdr.Fs, EventFs=lfp.info.origFs);   % events at the LFP rate
U    = out.Units;
spk  = FieldTripExport.spikeTimes(U.times, U.fs, Label=U.label);                  % timestamps: 0-based recording samples
[ok, msg] = FieldTripExport.validate(data, "raw");                               % a no-op without FieldTrip
```

| Builder | Makes |
| --- | --- |
| `continuous(X, Fs, ...)` | a raw structure, one trial spanning the signal (`Label`, `ChanType`, `ChanUnit`, `Positions` for `elec`, `OrigFs`, `Class`, `Cfg`) |
| `epochs(X, t, ...)` | a raw structure with a trial per epoch (`X` is `[nChan x nTime x nEpochs]`; `Onsets`, `TrialInfo`) |
| `trl(onsets, [pre post], Fs, ...)` | the `[begsample endsample offset]` trial definition for `ft_redefinetrial` on a `continuous` structure |
| `spikeTimes(times, Fs, ...)` | a spike structure of spike trains given as times |
| `spikeTrials(times, trial, [pre post], ...)` | a spike structure of spikes already cut into trials |
| `event(events, Fs, EventFs=)` | the event struct array, one element per digital pulse, `sample = round((t_on − 1/EventFs)·Fs) + 1` |
| `artifact(intervals, data)` | the artifact periods as `[begsample endsample]` rows of a raw structure |
| `validate(s, kind)`, `hasFieldTrip()` | FieldTrip's own datatype check; is FieldTrip on the path |

The conventions and every option are in [API: FieldTripExport](API-FieldTripExport).

## kCSD and iCSD

Current source density is estimated along a line of contacts, from the evoked potential of each group (epochs) or of the kept trials of a session. The browser arranges the potentials along each shank and the estimators return the CSD:

```matlab
P = epochMatrixCSD(R);                            % R: a signal result with keepEpochs=true; one element per laminar column of a shank
% kCSD-python (runs in a Python with kcsd, found for you; Sigma in S/m)
[csd, G, info] = kcsdEstimate(P(1).pos_mm, P(1).pots, Sigma=0.3, CrossValidate=true);
% or the iCSD toolbox's methods
[csd2, z] = icsdEstimate(P(1).pots, P(1).depth_mm, Method="spline");
```

`P(1).pots` is `[nChan x nTime x nGroups]` in V, `csd` in µA/mm³ (positive = source) and `G.x` the depths in mm below the top channel. `sessionDataCSD` does the same for `B.Sessions`. The two bundled scripts, the parameters (`R`, `lambda`, cross-validation), 2-D layouts and the plots are on the [CSD connectors](CSD-Connectors) page.

`laminarColumns` turns the browser's channel table into those profiles from the probe's true site positions: one 1-D profile per shank when no two of its channels share a depth, else one per x column; `Columns="2d"` keeps a shank's layout for kCSD's 2-D estimator. `kcsdEstimate` needs no file from you: it writes the arrays to a temporary `.npz`, runs kCSD-python in a Python that has `kcsd` (`KCSD_PYTHON`, MATLAB's `pyenv`, a miniconda base install, or `python` on the path; `Python=` names one) and reads the estimate back.

## neuroGLM and mTRF

The connectors for [neuroGLM](NeuroGLM-Connector) (a Poisson GLM of every unit on the task events) and the [mTRF-Toolbox](mTRF-Connector) (temporal response functions from a signal or spike trains and a stimulus) work from `B.Sessions` and, for mTRF, also from `R.epochs`. They are covered on their own pages.

## NWB 2

`ds.exportNWB` writes `<Name>.nwb`, an [NWB 2](https://www.nwb.org) file; it is the one format of the pipeline's Export step (`EphysPipelineConfig.ExportFormats`, the [Export tab](Export-Tab)). MATLAB stages the data; `nwb_export.py` builds the file with pynwb and checks it with nwbinspector, whose findings all go to `<Name>_nwbinspector.json` (those of importance `ERROR`, `PYNWB_VALIDATION` and `CRITICAL` warn). It holds the electrodes on the probe, LFP / MUA / SPIKE (float32 µV, `conversion` 1e-6 to volts), AUX, the sorted units with their quality metrics, the paired trials of the behavior file, each digital line's pulses (derived events included) and the erased artifact periods (`invalid_times`). Threshold-detected spikes are not exported: NWB has no table for them. The Python needs pynwb and nwbinspector ([Installation](Installation#optional-a-python-for-the-nwb-export)).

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
- The units carry their quality metrics (firing rate, ISI violations, presence ratio, amplitude cutoff, SNR, drift) as columns of the units table; a sort whose metrics cannot be computed is exported without them, with a warning.
- `out.NWB` gives the file and the provenance it records; read the data with pynwb, MatNWB or `h5read`.

What each group of the file holds: [File formats](File-Formats#nwb-export-ephysdatasetexportnwb-the-export-step).

## Event-organized (epoch) data

For one epoch per event, aligned trial by trial, with the signals and the spike times together, use the browser's single epochs. `R.epochs(k)` is dataset `R.keys(k)`'s, nothing averaged, smoothed or resampled:

| Field | Holds |
| --- | --- |
| `key`, `name` | the dataset |
| `rows` | its rows of `R.rows` and `R.data` |
| `E` | its epochs, one row each: `epochTable`'s `trial`, `t0` (the event, `t = row/Fs`), `t0Continuous` (the same event on the signals' clock, `t0 − 1/Fs`), `group`, `resultGroup` (the group in `R.groupLabels`) and the trial's parameters |
| `data` | a signal: `[nRows x nTime x nEpochs]` at `R.t`, each epoch after the Detrend, Baseline, Magnitude and Rectify settings |
| `spikes` | spikes: `spikes(i)` for the i-th row has `times` (seconds from the event) and `epoch` (each spike's row of `E`) |

```matlab
B.Settings = epochMatrixSettings(B.Settings, data="detected", keepEpochs=true);
R  = B.compute();
e  = R.epochs(1);                                  % the first dataset
sp = e.spikes(1);                                  % its first unit (row)
raster = accumarray(sp.epoch(:), sp.times(:), [height(e.E) 1], @(x) {sort(x)}, {zeros(0, 1)});   % spike times per epoch, 0 at the event
```

Epochs whose window touches a period the Signals step erased are left out by default (the selection's artifact setting), and an epoch off the recording or holding non-finite samples is left out of the signals, so `E` holds the rows the data have. The window, the event (a digital line, the paired trials, a sequence of events, a derived event), the trial filter and the groups are settings of the result: [Dataset browser scripting](Dataset-Browser-Scripting). For quick-look figures from the same alignment (PSTHs, evoked potentials, tuning curves, with trial filtering and grouping), use the `analysis/` module ([Analysis scripting](Analysis-Scripting)).

## Notes

- The packaging classes share no code, and none builds its output from another's: `ChronuxDataset`, `FieldTripExport`, `NeuroGLMExport` and `mTRFExport` each take the same neutral inputs (an extract, units, spike times, events). Changing one never changes the others.
- Chronux averages the **second dimension** when `params.trialave = 1`: channels for `continuous`, trials for `trials`. Pass one channel at a time when you don't want channels averaged.
- Point-process grids can get large: `t` has `(t1 − t0) × SpikeFs + 1` points, and Chronux computes tapers over all of it. Lower `SpikeFs` or shorten `TimeRange` for long recordings.
- `AUX` is in volts, not microvolts.
- Spike times and signal samples are on the continuous clock (sample *k* at `(k − 1)/Fs`); digital events and trial times are on the digital clock (`t = row/Fs`). Move the latter with `D.toContinuous` in a session, or cut with `OnsetRule="event"`, before aligning spikes to them.

Full APIs: [ChronuxDataset](API-ChronuxDataset), [FieldTripExport](API-FieldTripExport), [NeuroGLMExport](API-NeuroGLMExport), [mTRFExport](API-mTRFExport), [EphysDataset](API-EphysDataset) (`exportNWB`). File contents: [File formats](File-Formats).
