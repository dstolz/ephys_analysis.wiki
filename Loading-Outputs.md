`DatasetOutputs` finds a dataset's processed files wherever the pipeline wrote them and loads each one when you ask for it. It reads no recording data, so a folder of processed files copied to another machine is enough.

```matlab
P = EphysProject("D:\EPHYS\SUBJ-ID-1255");  P.refresh();
out = P.Datasets(1).outputs();               % from a dataset
out = DatasetOutputs("D:\EPHYS\out\SUBJ-ID-1255_260908_103949");   % or from a folder alone
```

<!-- toc -->
**Contents**

- [What it finds](#what-it-finds)
- [Loading](#loading)
  - [Tags and variables](#tags-and-variables)
  - [Signals at a lower rate, or filtered](#signals-at-a-lower-rate-or-filtered)
  - [Sorted units and their quality](#sorted-units-and-their-quality)
- [All units in one table](#all-units-in-one-table)
- [Trial-aligned analysis](#trial-aligned-analysis)
  - [Already aligned: the dataset browser](#already-aligned-the-dataset-browser)
  - [Quick-look figures](#quick-look-figures)
- [Scanning many datasets](#scanning-many-datasets)
- [Copying what the analysis needs](#copying-what-the-analysis-needs)
- [Which code and settings wrote a file](#which-code-and-settings-wrote-a-file)
- [Loading files directly](#loading-files-directly)
- [Related](#related)

<!-- /toc -->

## What it finds

`refresh()` (run at construction) scans the dataset's output folder and its recording folder, plus any `SearchDirs` you give. It lists every `.mat` whose name starts with the dataset name and classifies each by **the variables it holds**, so a changed file suffix still works. A `.nwb` named like the dataset counts when the notes inside it name the NWB exporter:

| Property | Kind | Written by |
| --- | --- | --- |
| `Extract`, `LFP`, `MUA`, `SPIKE`, `AUX` | derived signals | the Signals step (`toMat`) |
| `Spikes` | threshold-detected spikes | the Spikes step (`spikesToMat`) |
| `Behavior` | Epsych2 trials, the pairing and the derived events | the behavior step (`behaviorToMat`) |
| `NWB` | the NWB 2 file (`<Name>.nwb`) | the Export step |
| `Units` | sorted units, read from the sort folder | Kilosort4 or a SpikeInterface sorter / phy |
| `Manifest`, `Artifacts` | the dataset manifest and the artifact cache | scanning, the artifacts step |

The sort folder is the one associated with the dataset (the run folder of the config's sorter in its output folder, `kilosort4/` or `si_<sorter>/`, or a folder chosen with **Use folder...** on the [Sorting tab](Sorting-Tab#sorted-output) or **Use this sort** on the [Review tab](Review-Tab)). When that folder holds no sort (or there is no dataset behind `out`), the manifest's `sorting` folder is used, else a `kilosort4/` layout found under the search folders. Files whose provenance names another dataset are ignored (`out.Foreign` lists them), so `rec1` and `rec1_b` in one folder do not mix; built from a dataset, a file whose recorded source folder is another recording's is ignored too, so two recordings with one name in different subject folders keep their own files. When a kind has several files, the newest wins (`out.Candidates` lists them all). Partial files (`~*`) are skipped.

The manifest holds the dataset's tags and variables, and it lives beside the recording, while the outputs are often under an output root. So `refresh()` also looks for `<Name>_manifest.json` in the recording folder that the found files' provenance names (`sourceFolder`), and a folder of outputs opened alone still has its tags and variables, as long as that recording folder is on this machine. A copy of the manifest among the outputs counts too; the newer file wins.

With the optional [lab database](Lab-Database) on, a kind the roots hold nothing of, but which the manifest records as written, is also looked for in the folders the database names for the dataset's session (where the pipeline's output transfer copied or moved it). `pathSource` is then `"database"`, and `out.databaseFiles()` lists what was found this way. A file found in the roots always wins, and the database is asked at most once per `refresh()`, for 2 s at most.

Telling the files apart means opening each one, which over a network share costs a few tenths of a second a file. A `-v7.3` file is read for its variable names only, and what is learned about a file is kept on this machine (`OutputFileIndex`, under its path, size and modification time), so the first scan of a share is the slow one and later scans, in any MATLAB session, open only new or changed files. The index is `%LOCALAPPDATA%\ephys_analysis\output_index.mat`, or the file the environment variable `EPHYS_OUTPUT_INDEX_FILE` names; deleting it costs only the next scan's time.

```matlab
out.inventory()          % table: Kind, Property, Path, Source, Exists, Bytes, Modified, NumCandidates
out.has("nwb")           % is that file there?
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
beh = out.Behavior;          % beh.trials, beh.info, beh.pairing, beh.derivedEvents
N   = out.NWB;               % N.file and N.notes; read the data with h5read, pynwb or MatNWB
M   = out.Manifest;          % the manifest, with M.processing: how each output was made

sp = out.load("spikes", "detected");   % only these variables
```

Reading a property loads from disk each time. `DatasetOutputs(..., CacheData=true)` keeps what it loaded; `clearCache()` frees it all, `clearCache("manifest")` (any list of kinds: `"LFP"`, `"spikes"`, `"sorting"`, ...) only those, and `cacheBytes()` says how much it holds. A missing file raises `DatasetOutputs:Missing`, and the message names the folders searched.

**Pinning.** Assigning a path property pins it; assigning `""` returns to discovery:

```matlab
out.NWBFile    = "E:\shared\subj1_v2.nwb";
out.SortingDir = "E:\curated\SUBJ-ID-1255_260908_103949";
out.pathSource("nwb")     % "manual" | "discovered" | "dataset" | "manifest" | "database" | ""
```

**What was read.** `out.Reads` lists every file a load read since `out.clearReads()` (path, size and time as first read; the manifest left out), cached reads included. The analysis runner clears it at each run and, with the lab database on, records it as the run's inputs.

### Tags and variables

Each output file carries the dataset's tags and [variables](Working-with-Datasets#dataset-variables) as they were when it was written: the `.mat` files of the Signals, Spikes and Behavior steps in their `conversion` struct, the NWB file in its notes. The manifest has the current ones; `outputTags` and `outputVariables` (in `analysis/`) read them from it without loading anything else:

```matlab
S    = out.load("spikes", "conversion");
S.conversion.tags                          % cellstr, as when the file was written
S.conversion.variables                     % struct of values: probeDepth = 1200
S.conversion.variableInfo                  % table: Name, Label, Value, Units, Description, Created, Updated
tags = outputTags(out);                    % the manifest's tags now
vars = outputVariables(out);               % the manifest's variables now
DatasetVariables.values(vars)              % their values alone
```

### Signals at a lower rate, or filtered

`resampled` and `prepared` give a signal's columns as the analysis app reads them, over the whole recording, before any epoch is cut. `resampled` brings them to a lower rate, low-pass filtered first so nothing folds back (`resampleSignal`); `prepared` also filters them with a [`SignalFilter`](API-SignalFilter), one filter or a chain applied in order:

```matlab
[Y, fs] = out.resampled("LFP", 250, 1:4);                      % columns 1-4 at 250 Hz
theta   = SignalFilter.preset("theta");                        % 4-8 Hz band-pass, Butterworth order 4, zero-phase
[Yt, fs] = out.prepared("LFP", 1:4, Rate=250, Filter=theta);   % at 250 Hz, then filtered
```

A rate at or above the one on file leaves the columns as they are. With `CacheData`, each column is kept once made (the filtered ones for the last 6 filter chains), so asking again costs nothing. A filter that cannot run at that rate (a cutoff at or above its Nyquist frequency) raises `SignalFilter:Unusable`. `SignalFilter.presets()` lists the EEG bands and line-noise notches, and `SignalFilter.saved()` the filters you saved in the apps.

### Sorted units and their quality

`out.Units` reads the sort folder each time, so phy curation and unit notes show up at once. `readUnits` takes the reader's options, and with a dataset behind `out` it can add the unit quality metrics (SpikeInterface's definitions, cached in the sort folder's `quality_metrics.json`):

```matlab
U    = out.readUnits(Groups=["good" "mua"], Quality=true);   % + firingRate, isiViolationsRatio, presenceRatio, ...
pass = unitQualityPass(U);                                   % the default good-unit criteria
[W, info] = out.readWaveforms(U.unitId(1), MaxSpikes=50);    % [nt x nSpikes] spikes cut from the sorted .bin
```

## All units in one table

`unitTable` turns `units` structs into one row per unit:

```matlab
P = EphysProject("D:\EPHYS");  P.refresh();
units = {};
for d = P.Datasets
    if d.hasPhyOutput(); units{end+1} = d.readSortedUnits(Quality=true); end %#ok<AGROW>
end
T = unitTable(units);
head(T(:, ["label" "class" "subject" "recordingStart" "channel" "shank" "nSpikes" "amplitude"]))

su = T(T.class == "su" & T.shank == 2, :);          % single units on shank 2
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

`TrialOnset` is a digital-event time, `t = row / Fs`, one recording sample later than the clock of spike times (`(row − 1) / Fs`). Subtracting `1/Fs` puts a spike in the onset's own sample at 0, as the dataset browser and the analysis module do ([conventions](Output-Files#time-and-channel-conventions)).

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

Lines made by [derived events](Behavior-and-Trial-Pairing#derived-events) are in `beh.derivedEvents` (each with its `intervals`) and in every trial's `TrialEvents`, like recorded lines.

### Already aligned: the dataset browser

For many datasets, trial groups, or single epochs, you need not write the loops above. The `DatasetBrowser` reads the same outputs through `DatasetOutputs` and cuts them around an event with the documented sample and spike-window rules. With **Keep single trials** ticked (`keepEpochs=true`), the result holds every epoch before any average:

```matlab
B = DatasetBrowser("D:\EPHYS", Visible=false);
B.setFilter(Subjects="SUBJ-ID-1255");
B.tickShown();
B.Settings = epochMatrixSettings(B.Settings, data="LFP", keepEpochs=true);
R = B.compute();                                   % R.data(row, time, group): the group means
e = R.epochs(1);                                   % the first dataset's single epochs
X = e.data(:, :, e.E.resultGroup == 1);            % [nChannels x nTime x nEpochs] of the first group, at R.t
```

The settings, the result and the scripts that hand it to other toolboxes are in [Dataset browser scripting](Dataset-Browser-Scripting); [Analysis toolbox exports](Analysis-Toolbox-Exports) lists the connectors.

### Quick-look figures

For PSTHs, rasters, evoked potentials, tuning curves and reports over many datasets, without writing the loops above, use the `analysis/` module: it reads the same outputs through `DatasetOutputs` ([Analysis scripting](Analysis-Scripting), [Analysis app](Analysis-App)).

## Scanning many datasets

```matlab
P = EphysProject("D:\EPHYS");  P.refresh();
sel = P.Datasets(TagSet.matches({P.Datasets.Tags}, "ofc", "any"));   % only the datasets tagged ofc
for d = sel
    o = d.outputs();
    if ~o.has("sorting") || ~o.has("behavior"); continue; end
    U   = o.Units;
    beh = o.Behavior;
    fprintf("%-40s %3d units, %3d trials\n", d.Name, numel(U.unitId), height(beh.trials));
end
```

`EphysPipeline.outputsFor(d)` does the same but also searches the step output folders a config sets.

## Copying what the analysis needs

`analysisFiles` lists the files the [analysis app](Analysis-App) (`EphysFigGenApp`) needs to analyze a dataset, so that a copy of just those runs the analysis on another machine (the pipeline app's **Copy files for the analysis app** uses it, [App overview](App-Overview#copying-files-for-the-analysis-app)):

```matlab
[T, notes] = out.analysisFiles(Signals=["LFP" "MUA"], Sorting="essential", SortedData=false);
T(:, ["Kind" "Path" "Bytes"])       % manifest, behavior, favorites, notes, extract, spikes, sorting, probe, ...
notes                               % what is missing, in words (no behavior file, no sorted units, ...)
```

`Sorting` is `"essential"` (the files the unit readers use, without the large feature files), `"all"` or `"none"`; `SortedData=true` adds the sorted `.bin` the unit waveforms are cut from. `out.probeFile()` gives the probe `.json` the dataset was sorted with, or a copy of it beside the outputs.

## Which code and settings wrote a file

Every output records its provenance: the code version, the machine, and, when a pipeline run wrote it, the run's id and the whole config ([Provenance and run records](Output-Files#provenance-and-run-records)):

```matlab
S   = out.load("spikes", "conversion");          % exports keep it in export.provenance
p   = S.conversion.provenance;                   % version, commit, dirty, matlab, host, user, created, runId, config
cfg = EphysPipelineConfig.fromStruct(p.config);  % the config of the run that wrote it
```

`p.config` is empty, and `p.runId` is `""`, for a file written by a direct call such as `ds.toMat(...)`. Each pipeline run also leaves a run record, `pipeline_runs/<runId>_<name>.json`, under the output root (else the project root). The manifest's `processing` block says how each output was made, with every option the writer ran with: `out.Manifest.processing.signals.options`, `.spikes`, `.artifacts`, `.bin`, `.sorting`, `.behavior` and `.nwb` ([Dataset manifest](File-Formats#dataset-manifest)).

## Loading files directly

Nothing stops you from using `load`:

```matlab
S = load("D:\EPHYS\out\SUBJ-ID-1255_260908_103949\SUBJ-ID-1255_260908_103949_spikes.mat");
S.detected.ts{1}                                     % detections on the first channel, seconds
U = EphysDataset.readPhyUnits("D:\EPHYS\out\SUBJ-ID-1255_260908_103949\kilosort4");   % labels <class><id> only
```

Every file's variables are listed in [Output files](Output-Files) and [File formats](File-Formats).

## Related

- [API: DatasetOutputs](API-DatasetOutputs) — every property, option and error; [API: SignalFilter](API-SignalFilter) — filters, presets and your saved filters.
- [Working with datasets](Working-with-Datasets#tags) — setting the tags and variables the outputs carry.
- [Analysis toolbox exports](Analysis-Toolbox-Exports) — handing data to Chronux, FieldTrip, kCSD and the other toolboxes, and the NWB file.
- [Dataset browser scripting](Dataset-Browser-Scripting) — single epochs and whole sessions across many datasets.
- [Analysis scripting](Analysis-Scripting) — quick-look figures and reports from these outputs.
- [Behavior and trial pairing](Behavior-and-Trial-Pairing) — where the trial columns come from.
