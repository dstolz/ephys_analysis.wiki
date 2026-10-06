`DatasetOutputs` finds a dataset's processed files wherever the pipeline wrote them and loads each one when you ask for it. It reads no recording data, so a folder of processed files copied to another machine is enough.

```matlab
P = EphysProject("D:\EPHYS\SUBJ-ID-1255");  P.refresh();
out = P.Datasets(1).outputs();               % from a dataset
out = DatasetOutputs("D:\EPHYS\out\SUBJ-ID-1255_260908_103949");   % or from a folder alone
```

## What it finds

`refresh()` (run at construction) scans the dataset's output folder and its recording folder, plus any `SearchDirs` you give. It lists every `.mat` whose name starts with the dataset name and classifies each by **the variables it holds**, so a changed file suffix still works. A `.npz` or `.nwb` named like the dataset counts when the provenance inside it names the kCSD or NWB exporter:

| Property | Kind | Written by |
| --- | --- | --- |
| `Extract`, `LFP`, `MUA`, `SPIKE`, `AUX` | derived signals | the Signals step (`toMat`) |
| `Spikes` | threshold-detected spikes | the Spikes step (`spikesToMat`) |
| `Behavior` | Epsych2 trials and the pairing | the behavior step (`behaviorToMat`) |
| `Chronux`, `FieldTrip` | toolbox exports | the Export step |
| `Epochs` | event-organized data (`<Name>_epochs.mat`) | the Export step's `epochs` format |
| `KCSD` | the kCSD-python archive (`<Name>_kcsd.npz`) | the Export step's `kcsd` format |
| `NWB` | the NWB 2 file (`<Name>.nwb`) | the Export step's `nwb` format |
| `Units` | sorted units, read from the sort folder | Kilosort4 or a SpikeInterface sorter / phy |
| `Manifest`, `Artifacts` | the dataset manifest and the artifact cache | scanning, the artifacts step |

The sort folder is the one associated with the dataset (the run folder of the config's sorter in its output folder, `kilosort4/` or `si_<sorter>/`, or a folder chosen with **Use folder...** on the [Sorting tab](Sorting-Tab#sorted-output) or **Use this sort** on the [Review tab](Review-Tab)). When that folder holds no sort (or there is no dataset behind `out`), the manifest's `sorting` folder is used, else a `kilosort4/` layout found under the search folders. Files whose provenance names another dataset are ignored, so `rec1` and `rec1_b` in one folder do not mix. When a kind has several files, the newest wins. Partial files (`~*`) are skipped.

```matlab
out.inventory()          % table: Kind, Property, Path, Source, Exists, Bytes, Modified, NumCandidates
out.has("fieldtrip")     % is that file there?
out.has("LFP")
out.has("sorting")       % is there a sort folder with params.py?
```

## Loading

```matlab
lfp = out.LFP;               % the extract file that holds LFP
lfp.Y.LFP                    % [nSamples x nChannels] single, microvolts
lfp.info.LFP.Fs              % its sample rate
lfp.info.labels              % channel labels, in column order
lfp.events                   % digital lines: [k x 2] onset/offset seconds

S   = out.Spikes;            % S.detected: threshold detections
U   = out.Units;             % sorted units (labels, channels, times, ...)
beh = out.Behavior;          % beh.trials, beh.info, beh.pairing
FT  = out.FieldTrip;         % data_LFP, spike, event, ...
C   = out.Chronux;           % LFP, sp, events, units, ...
EP  = out.Epochs;            % EP.epochs (trials, signals, units, ...), EP.export
K   = out.KCSD;              % ele_pos, pots, fs, ..., meta (the .npz arrays)
N   = out.NWB;               % N.file and N.notes; read the data with h5read, pynwb or MatNWB

ft = out.load("fieldtrip", "data_LFP", "event");   % only these variables
k  = out.load("kcsd", "ele_pos", "pots");          % only these arrays
```

Reading a property loads from disk each time. `DatasetOutputs(..., CacheData=true)` keeps what it loaded; `clearCache()` frees it. A missing file raises `DatasetOutputs:Missing`, and the message names the folders searched.

**Pinning.** Assigning a path property pins it; assigning `""` returns to discovery:

```matlab
out.FieldTripFile = "E:\shared\subj1_ft_v2.mat";
out.SortingDir    = "E:\curated\SUBJ-ID-1255_260908_103949";
out.pathSource("fieldtrip")     % "manual" | "discovered" | "dataset" | "manifest" | ""
```

### Sorted units and their quality

`out.Units` reads the sort folder each time, so phy curation and unit notes show up at once. `readUnits` takes the reader's options, and with a dataset behind `out` it can add the unit quality metrics (SpikeInterface's definitions, cached in the sort folder's `quality_metrics.json`):

```matlab
U    = out.readUnits(Groups=["good" "mua"], Quality=true);   % + firingRate, isiViolationsRatio, presenceRatio, ...
pass = unitQualityPass(U);                                   % the default good-unit criteria
[W, info] = out.readWaveforms(U.unitId(1), MaxSpikes=50);    % [nt x nSpikes] spikes cut from the sorted .bin
```

## All units in one table

`unitTable` turns `units` structs, or `<Name>_chronux.mat` files (whose `units` the Export step wrote), into one row per unit:

```matlab
P = EphysProject("D:\EPHYS");  P.refresh();
units = {};
for d = P.Datasets
    if d.hasPhyOutput(); units{end+1} = d.readSortedUnits(Quality=true); end %#ok<AGROW>
end
T = unitTable(units);
head(T(:, ["label" "class" "subject" "recordingStart" "channel" "shank" "nSpikes" "amplitude"]))

su = T(T.class == "su" & T.shank == 2, :);          % single units on shank 2
f  = dir("D:\EPHYS\out\**\*_chronux.mat");           % or from the Chronux exports
T  = unitTable(string(fullfile({f.folder}, {f.name})));
```

A unit is identified by `datasetKey` + `unitId`. The same unit twice is an error; two units sharing a label is a warning. Notes are re-read from each sort folder it can reach (`RefreshNotes`, on by default), and the quality metrics are columns of their own (`NaN` for units read without them).

## Trial-aligned analysis

The behavior file gives each trial's onset on the recording clock, so spikes and LFP line up with trials without any further bookkeeping.

```matlab
out = P.Datasets(1).outputs();
beh = out.Behavior;
U   = out.Units;

ok     = beh.trials.PairingFlag == "ok";
onsets = beh.trials.TrialOnset(ok) - 1/beh.pairing.Fs;   % each onset's recording row on the spikes' clock
u      = 1;                                               % first unit
times  = U.times{u};                                      % spike times, seconds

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

`TrialOnset` is a digital-event time, `t = row / Fs`, one recording sample later than the clock of spike times (`(row − 1) / Fs`). Subtracting `1/Fs` puts a spike in the onset's own sample at 0, as `eventEpochs` and the analysis module do ([conventions](Output-Files#time-and-channel-conventions)).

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

If the pairing has no `TrialOnsetSample_LFP` column, the signal was not enabled when the behavior file was written; rerun the behavior step, or convert the onset yourself with `round((TrialOnset - 1/beh.pairing.Fs) * fs) + 1`, the LFP row nearest the onset's recording row.

### Already aligned: the epoch export

`EphysDataset.eventEpochs` does this cutting for you, with the documented sample and spike-window rules, and the Export step's `epochs` format saves the result. Each epoch is one row of `trials`, and the signals and spike times are indexed by the same rows:

```matlab
E   = out.Epochs.epochs;                                     % or: E = P.Datasets(1).eventEpochs(EventSource="behavior")
k   = E.signals.LFP.info.keptTrials;                         % the rows of E.trials the LFP holds
ok  = E.trials.EpochComplete(k);                             % of those, the windows inside the recording
erp = mean(E.signals.LFP.data(:, ok, 1), 2);                 % [nTime x nEpochs x nChan] -> one channel's mean
plot(E.signals.LFP.t, erp); xline(0, 'r');
raster = E.units(1).times;                                   % {1 x nEpochs}, seconds from each onset
```

By default an epoch whose window touches an artifact period is left out of the signals (`Export.EpochArtifacts = "drop"`; `E.trials.EpochArtifact` flags it), so a signal can hold fewer epochs than `trials` has rows: `info.keptTrials` names the rows it holds. The spike epochs cover every row. With `EventSource = "behavior"` the behavior trial columns ride along in `E.trials`, so a condition is a logical index (`E.trials.TrialType == 1`). The fields are listed in [File formats](File-Formats#epoch-export) and the options in [Analysis toolbox exports](Analysis-Toolbox-Exports#event-organized-epoch-data).

### Quick-look figures

For PSTHs, rasters, evoked potentials, tuning curves and reports over many datasets, without writing the loops above, use the `analysis/` module: it reads the same outputs through `DatasetOutputs` ([Analysis scripting](Analysis-Scripting), [Analysis app](Analysis-App)).

## Scanning many datasets

```matlab
P = EphysProject("D:\EPHYS");  P.refresh();
for d = P.Datasets
    o = d.outputs();
    if ~o.has("sorting") || ~o.has("behavior"); continue; end
    U   = o.Units;
    beh = o.Behavior;
    fprintf("%-40s %3d units, %3d trials\n", d.Name, numel(U.unitId), height(beh.trials));
end
```

`EphysPipeline.outputsFor(d)` does the same but also searches the step output folders a config sets.

## Which code and settings wrote a file

Every output records its provenance: the code version, the machine, and, when a pipeline run wrote it, the run's id and the whole config ([Provenance and run records](Output-Files#provenance-and-run-records)):

```matlab
S   = out.load("spikes", "conversion");          % exports keep it in export.provenance
p   = S.conversion.provenance;                   % version, commit, dirty, matlab, host, user, created, runId, config
cfg = EphysPipelineConfig.fromStruct(p.config);  % the config of the run that wrote it
```

`p.config` is empty, and `p.runId` is `""`, for a file written by a direct call such as `ds.toMat(...)`. Each pipeline run also leaves a run record, `pipeline_runs/<runId>_<name>.json`, under the output root (else the project root).

## Loading files directly

Nothing stops you from using `load`:

```matlab
S = load("D:\EPHYS\out\SUBJ-ID-1255_260908_103949\SUBJ-ID-1255_260908_103949_spikes.mat");
S.detected.ts{1}                                     % detections on the first channel, seconds
U = EphysDataset.readPhyUnits("D:\EPHYS\out\SUBJ-ID-1255_260908_103949\kilosort4");   % labels <class><id> only
K = readNPZ("D:\EPHYS\out\SUBJ-ID-1255_260908_103949\SUBJ-ID-1255_260908_103949_kcsd.npz");
```

Every file's variables are listed in [Output files](Output-Files) and [File formats](File-Formats).

## Related

- [API: DatasetOutputs](API-DatasetOutputs) — every property, option and error.
- [Analysis toolbox exports](Analysis-Toolbox-Exports) — analysis with the exported files, and the epoch export.
- [Analysis scripting](Analysis-Scripting) — quick-look figures and reports from these outputs.
- [Behavior and trial pairing](Behavior-and-Trial-Pairing) — where the trial columns come from.
