`DatasetOutputs` finds a dataset's processed files wherever the pipeline wrote them and loads each one when you ask for it. It reads no recording data, so a folder of processed files copied to another machine is enough.

```matlab
P = EphysProject("D:\EPHYS\SUBJ-ID-1255");  P.refresh();
out = P.Datasets(1).outputs();               % from a dataset
out = DatasetOutputs("D:\EPHYS\out\SUBJ-ID-1255_260908_103949");   % or from a folder alone
```

## What it finds

`refresh()` (run at construction) scans the dataset's output folder and its recording folder, plus any `SearchDirs` you give. It lists every `.mat` whose name starts with the dataset name and classifies each by **the variables it holds**, so a changed file suffix still works:

| Property | Kind | Written by |
| --- | --- | --- |
| `Extract`, `LFP`, `MUA`, `SPIKE`, `AUX` | derived signals | the Signals step (`toMat`) |
| `Spikes` | detected spikes and sorted units | the Spikes step (`spikesToMat`) |
| `Behavior` | Epsych2 trials and the pairing | the behavior step (`behaviorToMat`) |
| `Chronux`, `FieldTrip` | toolbox exports | the Export step |
| `Epochs` | event-organized data (`<Name>_epochs.mat`) | the Export step's `epochs` format |
| `Units` | sorted units, read from the sort folder | Kilosort4 / phy |
| `Manifest`, `Artifacts` | the dataset manifest and the artifact cache | scanning, the artifacts step |

Files whose provenance names another dataset are ignored, so `rec1` and `rec1_b` in one folder do not mix. When a kind has several files, the newest wins. Partial files (`~*`) are skipped.

```matlab
out.inventory()          % table: Kind, Property, Path, Source, Exists, Bytes, Modified, NumCandidates
out.has("fieldtrip")     % is that file there?
out.has("LFP")
```

## Loading

```matlab
lfp = out.LFP;               % the extract file that holds LFP
lfp.Y.LFP                    % [nSamples x nChannels] single, microvolts
lfp.info.LFP.Fs              % its sample rate
lfp.info.labels              % channel labels, in column order
lfp.events                   % digital lines: [k x 2] onset/offset seconds

S   = out.Spikes;            % S.detected, S.units
U   = out.Units;             % sorted units (labels, channels, times, ...)
beh = out.Behavior;          % beh.trials, beh.info, beh.pairing
FT  = out.FieldTrip;         % data_LFP, spike, event, ...
C   = out.Chronux;           % LFP, sp, events, ...
EP  = out.Epochs;            % EP.epochs (trials, signals, units, ...), EP.export

ft = out.load("fieldtrip", "data_LFP", "event");   % only these variables
```

Reading a property loads from disk each time. `DatasetOutputs(..., CacheData=true)` keeps what it loaded; `clearCache()` frees it. A missing file raises `DatasetOutputs:Missing`, and the message names the folders searched.

**Pinning.** Assigning a path property pins it; assigning `""` returns to discovery:

```matlab
out.FieldTripFile = "E:\shared\subj1_ft_v2.mat";
out.SortingDir    = "E:\curated\SUBJ-ID-1255_260908_103949";
out.pathSource("fieldtrip")     % "manual" | "discovered" | "dataset" | "manifest" | ""
```

## All units in one table

`unitTable` turns `units` structs, `<Name>_spikes.mat` or `<Name>_chronux.mat` files into one row per unit:

```matlab
f = dir("D:\EPHYS\out\**\*_spikes.mat");
T = unitTable(string(fullfile({f.folder}, {f.name})));
head(T(:, ["label" "class" "subject" "recordingStart" "channel" "shank" "nSpikes" "amplitude"]))

su = T(T.class == "su" & T.shank == 2, :);          % single units on shank 2
T  = unitTable(units, RefreshNotes=true);            % re-read notes from each sort folder
```

A unit is identified by `datasetKey` + `unitId`. The same unit twice is an error; two units sharing a label is a warning.

## Trial-aligned analysis

The behavior file gives each trial's onset on the recording clock, so spikes and LFP line up with trials without any further bookkeeping.

```matlab
out = P.Datasets(1).outputs();
beh = out.Behavior;
U   = out.Units;

onsets = beh.trials.TrialOnset(beh.trials.PairingFlag == "ok");   % seconds, recording clock
u      = 1;                                                        % first unit
times  = U.times{u};                                               % spike times, seconds

win  = [-0.5 1.0];                        % around trial onset
edges = win(1):0.02:win(2);               % 20 ms bins
counts = zeros(numel(onsets), numel(edges) - 1);
raster = cell(numel(onsets), 1);
for k = 1:numel(onsets)
    rel = times(times >= onsets(k) + win(1) & times < onsets(k) + win(2)) - onsets(k);
    raster{k} = rel;
    counts(k, :) = histcounts(rel, edges);
end

psth = mean(counts, 1) / 0.02;            % spikes/s
tiledlayout(2, 1)
nexttile;
hold on
for k = 1:numel(raster); plot(raster{k}, k * ones(size(raster{k})), '.k', 'MarkerSize', 4); end
xline(0, 'r'); ylabel("trial"); title(U.label(u));
nexttile;
plot(edges(1:end-1) + 0.01, psth); xline(0, 'r');
xlabel("time from trial onset (s)"); ylabel("spikes/s");
```

The same for the LFP, using the sample columns the pairing wrote at the LFP rate:

```matlab
lfp = out.LFP;
fs  = lfp.info.LFP.Fs;
s0  = beh.trials.TrialOnsetSample_LFP(beh.trials.PairingFlag == "ok");
w   = round([-0.5 1.0] * fs);
ok  = s0 + w(1) >= 1 & s0 + w(2) <= size(lfp.Y.LFP, 1);
idx = (w(1):w(2)).' + s0(ok).';                       % [nTime x nTrials] of sample indices
ch  = lfp.Y.LFP(:, 1);                                % one channel, then index it: ch(idx) keeps the shape
erp = mean(ch(idx), 2);                               % [nTime x 1], averaged over trials
plot((w(1):w(2)) / fs, erp); xline(0, 'r');
xlabel("time from trial onset (s)"); ylabel("µV");
```

If the pairing has no `TrialOnsetSample_LFP` column, the signal was not enabled when the behavior file was written; rerun the behavior step, or convert the onset yourself with `round(TrialOnset * fs)`.

### Already aligned: the epoch export

`EphysDataset.eventEpochs` does this cutting for you, with the documented sample and spike-window rules, and the Export step's `epochs` format saves the result. Each epoch is one row of `trials`, and the signals and spike times are indexed by the same rows:

```matlab
E   = out.Epochs.epochs;                                     % or: E = P.Datasets(1).eventEpochs(EventSource="behavior")
ok  = E.trials.EpochComplete;                                % windows that fit inside the recording
erp = mean(E.signals.LFP.data(:, ok, 1), 2);                 % [nTime x nEpochs x nChan] -> one channel's mean
plot(E.signals.LFP.t, erp); xline(0, 'r');
raster = E.units(1).times;                                   % {1 x nEpochs}, seconds from each onset
```

With `EventSource = "behavior"` the behavior trial columns ride along in `E.trials`, so a condition is a logical index (`E.trials.TrialType == 1`). The fields are listed in [File formats](File-Formats#epoch-export) and the options in [Analysis toolbox exports](Analysis-Toolbox-Exports#event-organized-epoch-data).

### Quick-look figures

For PSTHs, rasters, evoked potentials, tuning curves and reports over many datasets, without writing the loops above, use the `analysis/` module: it reads the same outputs through `DatasetOutputs` ([Analysis scripting](Analysis-Scripting), [Analysis app](Analysis-App)).

## Scanning many datasets

```matlab
P = EphysProject("D:\EPHYS");  P.refresh();
for d = P.Datasets
    o = d.outputs();
    if ~o.has("spikes") || ~o.has("behavior"); continue; end
    S   = o.Spikes;
    beh = o.Behavior;
    fprintf("%-40s %3d units, %3d trials\n", d.Name, numel(S.units.unitId), height(beh.trials));
end
```

`EphysPipeline.outputsFor(d)` does the same but also searches the step output folders a config sets.

## Loading files directly

Nothing stops you from using `load`:

```matlab
S = load("D:\EPHYS\out\SUBJ-ID-1255_260908_103949\SUBJ-ID-1255_260908_103949_spikes.mat");
S.units.label
```

Every file's variables are listed in [Output files](Output-Files) and [File formats](File-Formats).

## Related

- [API: DatasetOutputs](API-DatasetOutputs) — every property, option and error.
- [Analysis toolbox exports](Analysis-Toolbox-Exports) — analysis with the exported files, and the epoch export.
- [Analysis scripting](Analysis-Scripting) — quick-look figures and reports from these outputs.
- [Behavior and trial pairing](Behavior-and-Trial-Pairing) — where the trial columns come from.
