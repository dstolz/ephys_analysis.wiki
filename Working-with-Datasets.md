`EphysProject` finds recordings; `EphysDataset` is one recording and does the work. Use them directly for one-off analyses, for steps the pipeline does not have, or inside your own batch scripts.

<!-- toc -->
**Contents**

- [A project](#a-project)
- [One recording](#one-recording)
  - [Reading data](#reading-data)
  - [Filtering](#filtering)
  - [Common reference](#common-reference)
  - [Bad channels](#bad-channels)
  - [Artifacts](#artifacts)
  - [Spike detection](#spike-detection)
  - [Spike sorting from a script](#spike-sorting-from-a-script)
  - [Derived signals](#derived-signals)
  - [Behavior and trials](#behavior-and-trials)
  - [Tags](#tags)
  - [Dataset variables](#dataset-variables)
  - [The manifest](#the-manifest)
  - [Add your own fields to the manifest](#add-your-own-fields-to-the-manifest)
  - [Processed files](#processed-files)
- [Writing your own step](#writing-your-own-step)
- [Batch helpers on a project](#batch-helpers-on-a-project)
- [Freeing local disk space](#freeing-local-disk-space)
- [Related](#related)

<!-- /toc -->

## A project

```matlab
P = EphysProject("D:\EPHYS\SUBJ-ID-1255");   % finds every recording folder below, recursively
P = EphysProject(root, Recursive=false);      % only root and the folders directly in it
P = EphysProject(root, ReaderOptions=cfg.Acquisition);   % Open Ephys recording mode, node, stream; TDT stream
report = P.refresh();                         % read headers, restore each manifest, rewrite it
P.NumDatasets
T = P.gatherMetadata();                       % one table row per dataset: Tags joins the tags with ";", a var_<name> column per variable
```

`refresh` is what the GUI's **Scan** does, so a script sees the same state as the app: probe assignments, excluded channels, the channels left out of the common reference, bad channels, tags, dataset variables, manual artifact periods and hand-moved artifact bounds, sorted-output folders, behavior associations and approved trial cuts all come back from the manifests, as recorded, even while a file or folder they name is not there. A dataset with no behavior file also takes the one Epsych2 session file at the top of its own folder (`associateFolderBehavior`), which is where the Copy tab puts it, so copied sessions are associated without any `Behavior.SearchDirs`. `refresh` returns one row per dataset (`Dataset`, `Key`, `Metadata`, `Manifest`, `New`, `Message`) and warns instead of stopping when one fails; `refresh(Datasets=idx)` limits it, and `refresh(NewTags=["pilot"])` gives those tags to each dataset whose first manifest it writes. With `Probe.AutoAssign` on, the app's Scan also applies the probe rules; from a script, `EphysPipeline.assignProbeRules(P.Datasets, subjects, probes)` does (a dataset's own probe is never replaced).

Recordings are found through the reader registry: folders holding `*.rhd` files (Intan), a `recording.json` (the universal binary format), an Open Ephys GUI session (the folder holding `Record Node <id>`), or a TDT Synapse block (the folder holding a `*.tsq`, or `*.sev` files). The Record Node, experiment and recording folders inside a session, and a TDT tank folder, are never datasets.

```matlab
P.datasetKeys()                        % "SUBJ-ID-1255/SUBJ-ID-1255_260908_103949" (the folder below the root, forward slashes)
i  = P.findByKey("SUBJ-ID-1255/SUBJ-ID-1255_260908_103949");
ds = P.dataset(i);                      % by index or by Name
ds = P.Datasets(1);                     % the array of datasets
```

Shared settings (`ProbeFile`, `PythonExe`, `CondaEnv`, `OutputRoot`, `NamePattern`, `ReaderOptions`, …) can be given to the constructor and are pushed into datasets as they are discovered. Changing them later does not update existing datasets by itself; `P.pushConfig(d)` does, but it also overwrites that dataset's probe.

**A folder of outputs without the recordings** (a copy or backup of an output root, or the destination of a `Transfer`) is a project too: when a root holds no recording, `EphysProject` makes one dataset per output folder and warns (`EphysProject:OutputsOnly`). `refresh` takes their metadata from the outputs and writes nothing; `P.Datasets(1).outputs()` loads them; nothing that reads a recording runs on them (`ds.hasRecording()` is false).

## One recording

```matlab
ds = EphysDataset("D:\EPHYS\SUBJ-ID-1255\SUBJ-ID-1255_260908_103949");
ds.Fs, ds.NumChannels, ds.Duration, ds.NumSamples
ds.RecordingFormat        % "traditional" | "one-file-per-signal" | "one-file-per-channel" | "binary"
                          % | "openephys-binary" | "openephys-legacy" | "openephys-nwb" | "tdt"
ds.ChannelNumbers         % 0-based hardware numbers (units.channelNumber); a probe chanMap indexes .bin rows, not these
ds.Files                  % the recording's files
ds.PerFile                % per-file header summary
ds.DroppedChannels        % channels left out because the files do not all hold them (Intan; empty when they agree)
ds.outputFolder()         % where outputs go (OutputDir, or the recording folder)
```

**Intan channels switched off or on while recording.** RHX lets a channel be switched off, or on, during a recording, and the `.rhd` files from then on lack it, or hold it. The recording's channels are those every file holds, in the first file's order: a channel the files do not all hold is left out of every read, the scan warns once (`IntanReader:refreshMetadata:ChannelsDropped`), and `ds.DroppedChannels` lists it with its `native` and custom `name`, the `file` it changes at and that file's first `row` (also in the manifest's `metadata.dropped_channels`). To keep the rows such a channel recorded before it was switched off, split the recording at that file. A file at another sample rate is refused (`IntanReader:refreshMetadata:RateMismatch`).

Useful properties to set: `ProbeFile`, `ExcludeChannels`, `ReferenceExclude`, `BadChannels`, `Tags`, `OutputDir`, `BinDir` (where the sorting `.bin` goes), `PythonExe`, `CondaEnv`, `Sorter` (`"kilosort4"`, or the SpikeInterface sorter whose run folder is the sorted output), `SortingDir` (a hand-picked sorted-output folder), `Scale` (`.bin` units per µV; `NaN`, the default, keeps the recording's own resolution when it can), `ManualArtifacts`, `ArtifactConfig` (artifact detection, the fill, the common reference and bad channels), `BehaviorFile`, `TrialConfig`, `NamePattern`, `ReaderOptions`. `ds.writeManifest()` saves the per-recording ones ([The manifest](#the-manifest)). `Variables` is read-only: change it with `setVariables` ([Dataset variables](#dataset-variables)). `EphysDataset(folder, ReaderOptions=cfg.Acquisition)` passes the reader options at construction; assigning a different `ReaderOptions` later drops the reader, so the next access rebuilds it.

### Reading data

```matlab
d = ds.readData();                                   % whole recording in memory
d.amplifier                                          % [nSamples x nChannels] microvolts
d.t                                                  % (0:n-1)'/Fs seconds
d.events                                             % struct: one field per digital line, [k x 2] s
d = ds.readData(KeepChannels=1:16, Precision="single", IncludeAux=true);
d = ds.readData(LineNames="TTL4=InTrial");           % name digital lines ("native=name")
```

For long recordings, stream instead of loading everything:

```matlab
plan = ds.streamPlan();                  % one entry per *.rhd file, or bounded sample windows
for k = 1:numel(plan)
    X = ds.readChunkUV(plan(k));         % [nSamples x nChannels] double microvolts
    % ... process one chunk ...
end
```

The digital lines are named after reading: a `LineNames` entry when there is one, else the custom name (`LabelField = "custom"`) or the native one (`"native"`). Both default to `ds.TrialConfig`, which the pipeline fills from `Signals.LabelField` / `Signals.LineNames`. Open Ephys lines have only native names (`TTL1`…), so name them with `LineNames` ([Pipeline configs](Pipeline-Configs#naming-digital-lines)).

`ds.readWindowUV(sampleOffset, nSamp)` reads an arbitrary window when the reader supports random access (`ds.supportsRandomAccess()`: every built-in reader, so every Intan layout, the binary format, Open Ephys sessions and TDT blocks).

`readChunkUV` and `readWindowUV` subtract the dataset's common reference ([below](#common-reference)); pass `Reference=false` for the recording as stored. `readData` always returns it as stored.

### Filtering

```matlab
Y = ds.filterContinuous(X, Type="bandpass", Cutoff=[300 6000], Order=4);   % zero-phase Butterworth
```

### Common reference

```matlab
ds.ArtifactConfig.Reference = "cmr";            % "none" | "car" (mean) | "cmr" (median); a pipeline sets it from cfg.Reference
X  = ds.readChunkUV(plan(1));                   % referenced
X0 = ds.readChunkUV(plan(1), Reference=false);  % as stored
ch = ds.referenceChannels();                    % the channels it is taken over
[bad, info] = ds.suggestReferenceExclude();     % channels outside 0.3-2 x the median noise floor; changes nothing
ds.ReferenceExclude = bad;  ds.ReferenceExcludeSource = "manual";  ds.writeManifest();
```

The reference is subtracted once, sample by sample, from every channel, and taken over every channel except `ExcludeChannels`, the [bad channels](#bad-channels) in force and `ReferenceExclude` (a channel left out is still referenced). Every streaming method reads through it: artifact detection (except the `"commonmode"` detector, which looks for the very mean the reference subtracts), `toBin` (so `runKilosort` turns Kilosort4's own `do_CAR` off), `detectSpikes` and the noise levels of the artifact fill. `deriveSignals` subtracts it from the signals its `referenceSignals` option names (MUA and SPIKE by default, not the LFP). A dataset whose `ReferenceExcludeSource` is still `""` takes the suggestion when its first referenced read starts.

With `ds.ArtifactConfig.LocalReference` on, each group of `ds.LocalReferenceMap` first has its reference channel subtracted (a channel per shank or probe), then the common reference is taken over the locally referenced channels. The adaptive weighted CAR (`"wcar"`) was removed: a dataset still set to it stops before anything is written, with an error that says so (`EphysDataset:applyReference:BadMode`).

### Bad channels

A dataset's bad channels are the ones whose noise floor lies outside `ArtifactConfig.ReferenceBadLow` to `ReferenceBadHigh` times the median (0.3 and 2). With `ArtifactConfig.ExcludeBadChannels` on, they are left out of every step as `ExcludeChannels` are: the common reference, artifact and spike detection, the sorter's channel map (they stay in the `.bin`) and the signals, so the exports hold none of them. The recording is never changed.

```matlab
ds.ArtifactConfig.ExcludeBadChannels = true;     % a pipeline sets it from cfg.Artifacts.ExcludeBadChannels
[tf, info] = ds.prepareBadChannels();            % first time: takes the noise-floor suggestion, marks it "suggested", writes the manifest
ds.BadChannels                                   % 1-based, like ExcludeChannels
ds.BadChannels = [5 17];  ds.BadChannelsSource = "manual";  ds.writeManifest();   % or set them by hand
[ch, bad] = ds.excludedChannels();               % ExcludeChannels plus the bad channels in force, and the bad ones alone
```

A suggestion that would leave fewer than 5 channels is not applied. A list set by hand (`"manual"`) is never replaced. `suggestReferenceExclude(Low=, High=, CutoffHz=, MaxChunks=)` shows what the rule finds for other bounds without changing anything.

### Artifacts

```matlab
cfg = ds.ArtifactConfig;                     % see EphysDataset.defaultArtifactConfig()
cfg.Enabled = true;  cfg.Method = "rms";  cfg.Threshold = 9;  cfg.MinChannels = 2;
ds.ArtifactConfig = cfg;

S  = ds.analyzeArtifacts();                  % stream the recording and report; writes nothing
ds.addArtifact(120.5, 121.2);                % a manual period, seconds
ds.setArtifactAdjustment(S.intervals(3, :), S.intervals(3, :) + [-0.01 0.02]);   % widen a detected artifact by hand
ds.writeManifest();
iv = ds.artifactIntervals();                 % manual + automatic, merged, [k x 2] half-open [t0 t1) seconds
iv = ds.artifactIntervals(IncludeAuto=false, UseParallel=true);
```

On an in-memory block: `[mask, intervals, stats] = ds.detectArtifacts(X)` and `Y = ds.blankArtifacts(X, mask, Fill="noise")`. The periods reach every signal derived from the recording: sorting erases them in its `.bin` (`ArtifactConfig.Fill`: a line across each period plus Gaussian noise at the recording's own level by default, or `"zero"`), `deriveSignals` erases them before filtering (its `artifactIntervals` option), and `spikesToMat` rejects the events inside them or erases them first (`ArtifactMode`).

### Spike detection

```matlab
ts = ds.detectSpikes();                                            % whole recording, times only
[ts, wf, info] = ds.detectSpikes(ThresholdMethod="absolute", Threshold=60, ChannelOrder=1:16);
[ts, wf, info] = ds.detectSpikes(X, Fs=30000);                     % an in-memory block instead
```

- `ts{c}` holds channel *c*'s spike times in seconds; waveforms are extracted only when you ask for a second output or pass `Waveforms=true`.
- Over the whole recording, the data is streamed; thresholds are estimated **per chunk** by default, and chunk joins are not detection boundaries. `ThresholdScope="recording"` measures each channel's noise over the whole recording first (a second pass) and detects with one threshold per channel.
- `ArtifactIntervals=` erases those periods before detection: they stay out of the thresholds and never cross one.
- `Coincidence="remove"` keeps one spike seen on neighboring sites once, where its trough is deepest (`"tag"` keeps every copy and numbers them; `"none"`, the default of `detectSpikes`, leaves them). It needs `SitePositions=` (`[nChan x 2]` x and y of each channel's site in µm, for instance from `ds.channelLayout()`); `spikesToMat` takes them from the dataset's probe (`ProbeFile=`, else `ds.ProbeFile`). `CoincidenceRadiusUm` (50) and `CoincidenceJitterMs` (0.5) set what counts as neighbors. The pipeline's Spikes step turns it on (`Spikes.Coincidence = "remove"`) with each dataset's probe.
- `UseParallel=true` spreads chunks over a process pool and gives identical results.

`info` reports the parameters actually used, the per-channel thresholds, noise estimates, counts and rates.

### Spike sorting from a script

Kilosort4 runs natively, on a `.bin` the dataset writes from the recording:

```matlab
ds.ProbeFile = "C:\src\ephys_analysis\pipeline\probes\H64LP_4x16lin_probemap.json";
ds.PythonExe = "C:\Users\me\miniconda3\envs\kilosort\python.exe";
ds.ExcludeChannels = [5 17];
res  = ds.runKilosort(DryRun=true);            % write settings.json + run_ks4.py into kilosort4\dryrun, don't launch
res  = ds.runKilosort();                       % write the .bin (artifact periods erased), then sort and wait
res  = ds.runKilosort(Wait=false);             % ... in the background
info = ds.toBin();                             % just the .bin + its JSON sidecar
res  = ds.runKilosort(BinFile=info.filename);  % sort an existing .bin as it is
```

The `.bin` is `ds.BinFile`: `<bin folder>/<Name>.bin` with its `<Name>.json` sidecar, or `<Name>_ks4.bin` / `<Name>_ks4.json` when `<Name>.bin` or `<Name>.json` is one of the recording's own files (a universal-format recording with its outputs next to it). The bin folder is the output folder, or `ds.BinDir` when that is set (`ds.binFolder()`), which keeps the large `.bin` apart from the other outputs. It carries the common reference of `ArtifactConfig.Reference` (Kilosort4's own `do_CAR` is then off) and the artifact periods erased as `ArtifactConfig.Fill` says. It keeps the recording's own resolution when it can (`Scale = NaN`: `ds.binScale()`; the sidecar's `scale_source` says which), and the probe's `chanMap` indexes its rows directly. `ExtraSettings` (a config's `ks4Settings`) goes to Kilosort4; its `shank_spacing` moves the probe's shanks apart for the sort only ([Kilosort4 notes](Kilosort4-Notes#shank_spacing)). `runKilosort` refuses to run when the artifact intervals cover more than half the recording (`EphysDataset.MaxSilencedFraction`, `EphysDataset:runKilosort:MostlySilenced`).

Everything else goes into `ds.kilosortDir()`, `<output folder>/kilosort4/`: the run files (`settings.json`, `run_ks4.py`, `ks4_launch.cmd` on Windows, `ks4_run.log`, `ks4_status.json`, `ks4_exit.txt`, and a derived `<probe>_excluded.json` or `<probe>_spaced.json`) and Kilosort4's phy output itself (`params.py`, `spike_*.npy`, `templates.npy`, `cluster_*.tsv`, ...). A new sort moves the earlier one's curation (phy labels, unit notes) into `previous_<yyyyMMdd_HHmmss>/` ([folder layout](File-Formats#folder-layout)).

`Launch=false` writes every file of a run (the `.bin` included) and returns without starting it; `launchSorting` starts it later. `Device` picks the GPU (a torch device, passed to the driver as `--device`). Together with [`waitForSortingSlot`](API-Functions#waitforsortingslot), this sorts a batch two at a time, one run per GPU, which is what the pipeline does with `Sorting.MaxConcurrent = 2` and `Sorting.Devices = ["cuda:0" "cuda:1"]`:

```matlab
launched = [];
for d = P.Datasets
    res = d.runKilosort(Launch=false);                          % the .bin and the run files
    device = waitForSortingSlot(launched, 2, Devices=["cuda:0" "cuda:1"]);
    res = d.launchSorting(res, Wait=false, Device=device);      % background, on that GPU
    launched = [launched, res];
end
[state, msg] = EphysDataset.sortRunState(launched(1).statusFile);   % "running", "done", "error" or "canceled"
EphysDataset.stopSortRun(launched(2).statusFile);                   % end a run that is going
```

Give each run its own GPU, or keep to one at a time: two Kilosort4 runs on one small GPU can run out of its memory.

A sorter that [SpikeInterface](https://spikeinterface.readthedocs.io) runs sorts the same `.bin` through `runSpikeInterface`, which takes `runKilosort`'s options plus `Sorter`, `Params` (JSON text merged over SpikeInterface's defaults), `Quality` (the good-unit criteria its `good` / `mua` labels follow) and `NJobs`. It needs `spikeinterface[full]` in the Python env ([Installation](Installation#optional-spikeinterface-sorters)):

```matlab
sorters = EphysDataset.spikeInterfaceSorters(PythonExe=ds.PythonExe);   % the installed sorters, with their defaults
res = ds.runSpikeInterface(Sorter="tridesclous2", DryRun=true);       % settings.json, si_params.json, run_si.py into si_tridesclous2\dryrun
res = ds.runSpikeInterface(Sorter="spykingcircus2", Params='{"general": {"radius_um": 60}}', Wait=false);
ds.Sorter = "spykingcircus2";   % sortRunDir() is now si_spykingcircus2, the dataset's sorted output unless SortingDir is set
```

The run writes phy files in Kilosort4's layout into `ds.sortRunDir(sorter)`, `<output folder>/si_<sorter>/`, with `cluster_SILabel.tsv` for the labels, so `readSortedUnits`, the Review tab and the browsers read it as they read a Kilosort4 sort ([`run_si.py`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/python-drivers.md#run_sipy)).

Then read the units from the sorting folder, with their quality metrics:

```matlab
U = ds.readSortedUnits(Groups=["good" "mua"], Quality=true);   % Quality: SpikeInterface's metric definitions, computed in MATLAB, cached in quality_metrics.json
U.label(1), U.channel(1), numel(U.times{1}), U.isiViolationsRatio(1)
pass = unitQualityPass(U);                   % the default good-unit criteria (unitQualityCriteria)
writeUnitQualityReport(U);                   % kilosort4/quality_report.html
T = unitTable(U);                            % one row per unit: label, subject, recording, location, notes
```

Units are labeled from the dataset's name (`su042_1255_260908T1039`: class and cluster id, subject, recording start), so `ds.NamePattern` must split the name into `SubjectID`, `Date` and `Time` ([Loading outputs](Loading-Outputs#all-units-in-one-table)); `P.unitIdentities()` lists, per dataset, whether it can and whether two share a label.

### Derived signals

```matlab
[Y, events, info] = ds.deriveSignals(dataTypeOut=["LFP" "MUA"], LFP_Fs=1000, artifactIntervals=ds.artifactIntervals());
out = ds.toMat(SeparateFiles=true, SignalOptions=struct('dataTypeOut', ["LFP" "AUX"]));
out = ds.spikesToMat(ArtifactMode="erase");   % threshold detections only; the units stay in the sorting folder
out = ds.exportNWB(PythonExe="C:\miniconda3\envs\nwb\python.exe", ...
      Metadata=struct('Species', "Mus musculus", 'Sex', "F", 'Age', "P90D"));   % <Name>.nwb, checked by nwbinspector
```

`deriveSignals` erases the `artifactIntervals` periods (a straight line across each) before any signal is derived and records them in `info.artifacts`, and subtracts the common reference from the signals of `referenceSignals` (MUA and SPIKE by default). Each writer returns a struct with the file written, its size and how long it took, and refuses to overwrite unless `Overwrite=true`. `exportNWB` reads the sorted units with their quality metrics (`UnitQuality=true`, the default), and needs a Python with pynwb and nwbinspector ([Installation](Installation#optional-a-python-for-the-nwb-export)); what the [NWB](File-Formats#nwb-export-ephysdatasetexportnwb-the-export-step) file holds is in File formats. Every writer records the options it was made with in `ds.Processing` ([The manifest](#the-manifest)).

The dataset has no methods for Chronux, FieldTrip, trial-aligned (epoch) or current-source-density files. The [dataset browser](Dataset-Browser-Scripting) computes epochs over many datasets and feeds the connector classes ([Analysis toolbox exports](Analysis-Toolbox-Exports)); [Loading outputs](Loading-Outputs#trial-aligned-analysis) cuts epochs from the files by hand.

### Behavior and trials

```matlab
ds.BehaviorFile = "D:\EPHYS\SUBJ-ID-1255\SUBJ-ID-1255_260908_103949\SUBJ-ID-1255_260908T103844.mat";
[trials, info, meta] = ds.readBehavior();
ds.associateFolderBehavior();            % or: take the one session file in the recording folder
[src, store] = ds.behaviorSource();      % "epsych2", "epocs" (a TDT block's trial-line epoc store) or ""
P = ds.pairTrials();                     % pair trials with the trial line
ds.setTrialPairing(P, "approved");       % record the cuts in the manifest
[P, tf] = ds.autoApproveTrialPairing(P); % or: approve only when the counts match without cuts
out = ds.behaviorToMat(Pairing=P);
D = ds.readDerivedEvents();              % the derived events of the behavior file (D(k).name, .intervals, ...)
```

A **derived event** is a new digital line cut from an existing one: the intervals of a line in the trials that meet conditions on the trial parameters (`Depth >= -6`). Define them in the config (`Behavior.DerivedEvents`, [Pipeline configs](Pipeline-Configs#derived-events)) and the behavior step writes them into the behavior file; `deriveEvents(events, trials, defs)` makes them from a events struct and a trials table without a dataset. See [Behavior and trial pairing](Behavior-and-Trial-Pairing) and the app's [Derived events](Trials-Tab#derived-events).

### Tags

A dataset holds up to 12 free-form tags (`draft`, `pilot`, `2-shank`: lowercase letters, digits, `-`, `_` and `.`). They are metadata only: no step reads them, and the apps and the dataset browser filter on them. [`TagSet`](API-TagSet) holds the rules.

```matlab
ds.Tags = {'Pilot', 'draft'};                  % stored as {'draft', 'pilot'}
ds.Tags = TagSet.add(ds.Tags, 'shared');
ds.Tags = TagSet.remove(ds.Tags, 'draft');
ds.writeManifest();                            % tags live in the manifest
keep = TagSet.matches({P.Datasets.Tags}, "pilot", "any");   % which datasets carry the tag ("all" = every one of several)
pilot = P.Datasets(keep);
```

An invalid tag errors (`TagSet:Invalid`), and so does a set over the limit (`TagSet:TooMany`). `P.gatherMetadata().Tags` lists them, `;`-joined, and the pipeline config can tag datasets as they are found ([Pipeline configs](Pipeline-Configs#tags-for-new-datasets)).

`writeManifestTags` sets a dataset's tags without the dataset object or its recording: give it the manifest file, a folder that holds one, or a dataset. Only the tags change in the file; the set written comes back trimmed, lowercase and sorted. A dataset object open on that folder reads the new tags back at its next `writeManifest`. This is how the dataset browser edits tags.

```matlab
writeManifestTags("S:\outputs\subjA_260101_120000", ["ofc" "cohort-3"]);
```

### Dataset variables

A dataset can also hold **variables**: values you record on it by hand, such as the probe's depth, a dose or a cohort number. Each has a **name** for code (`probeDepth`, a valid MATLAB name), a **label** for people (`"Probe Depth"`), a **value** (one number or one text), and optional **units** and **description**. Like tags they are metadata only: no step reads them. They are kept in the manifest and carried into every output written after they are set: the `.mat` files of the Signals, Spikes and Behavior steps (`conversion.variables`, `conversion.variableInfo`), the NWB file's notes, the run record, and a `var_<name>` column in the tables of datasets and units (`gatherMetadata`, the dataset browser's `R.rows`, the analysis module's tables). In the apps, **Variables...** edits them in a grid ([Project tab](Project-Tab#dataset-variables), [Record values on your datasets](Pipeline-App-Guide#record-values-on-your-datasets)).

```matlab
% one variable at a time, written to the manifest at once
writeManifestVariables(ds, Name="probeDepth", Value=1200, Label="Probe Depth", Units="µm");
writeManifestVariables(ds, Name="probeDepth", Value=1250);   % an update: the label and units stay
writeManifestVariables(ds, Remove="probeDepth");

% the same without a dataset object: a folder that holds its manifest, or the manifest file
writeManifestVariables("S:\outputs\subjA_260101_120000", Name="cohort", Value=3);

% or change the whole set on the object, then save it
s = ds.Variables;                                            % a struct, a field per name
s.dose = DatasetVariables.entry("Dose", 2.5, Units="mg/kg");
ds.setVariables(s);                                          % checked whole; an error changes nothing
ds.writeManifest();
DatasetVariables.values(ds.Variables)                        % struct: dose = 2.5
```

Only the latest value is kept. The manifest's `variable_history` notes when each variable was created, updated, renamed or removed, and by whom, never what it held; the manifest viewer's **Variables** tab shows it. Two sessions that change different variables of one dataset keep both changes. [`DatasetVariables`](API-DatasetVariables) holds every rule (`suggestName`, `entry`, `values`, `info`, `columns`), and [Analysis scripting](Analysis-Scripting#dataset-variables) shows where the analysis outputs carry them.

### The manifest

Each recording's manifest, `<Name>_manifest.json` in the recording folder, holds the per-recording state a config does not: probe, excluded channels, reference exclusions, bad channels, tags, variables, manual artifact periods and moved bounds, the sorting and behavior associations, the trial pairing and a record of how each output was made.

```matlab
ds.writeManifest();                                          % save the properties above (atomically)
[m, why] = EphysDataset.readManifest(ds.manifestFile());     % decode it, or say why it cannot be used
ds.Processing.signals                                        % how the Signals output was made: file, options, run id, reference, ... ([] until written)
ManifestViewerApp(ds);                                       % a read-only window on it
```

`EphysProject.refresh` (and `ds.applyManifest()`) restores the state; a manifest it cannot read is left as it is. When another session (the app, another MATLAB) saved the manifest since this object last read or wrote it, `writeManifest` first reads that session's changes back and keeps them, except what this object changed itself. The schema is in [File formats](File-Formats#dataset-manifest).

### Add your own fields to the manifest

`addToManifest` keeps facts of your own with a recording, such as who did the surgery or the depth reached. They go in the manifest's `custom` block, where they cannot overwrite the pipeline's fields. Call it with a dataset, the recording folder or the manifest file:

```matlab
addToManifest("D:\EPHYS\subjA\subjA_260101_120000", surgeon="DS", depth_um=1200);   % by folder

for d = P.Datasets                                   % or every dataset of a project
    addToManifest(d, batch="pilot");
end

addToManifest(ds, struct('surgeon', "DS", 'depth_um', 1200));   % the same fields from a struct

m = EphysDataset.readManifest(ds.manifestFile());    % read them back
m.custom.surgeon
```

- **Adding a name again replaces its value.** There is never a duplicate and no history is kept, and a list is not appended to: to add to one, read it, extend it and write it back.
- **The fields stay.** A Scan, a pipeline step or the app rewrites the manifest and keeps the block, even while the app has the dataset open.
- **No step reads them.** They change no processing. The manifest viewer lists them under Other. To select datasets by a label, use [tags](#tags), which the apps can filter on; for one value per dataset that the apps show and every output carries, use a [dataset variable](#dataset-variables).
- **Cached results are computed again.** The manifest is one of the files `DatasetRuns` watches, so adding a field makes that dataset's kept results stale, as a tag edit does. That happens even when the values are the same as before.
- **Values come back as `jsondecode` returns them.** A row vector reads as a column, a string array as a cell column, and `NaN` as `[]`.

Nothing is written when it errors: a name that is not a valid MATLAB field name (`addToManifest:BadInput`), a value that cannot be written as JSON (`:BadValue`), a path that does not exist (`:NotFound`), a folder with no dataset manifest (`:NoManifest`) or several (`:Ambiguous`; name the file), or a manifest it cannot read (`:Unreadable`). A dataset object with no manifest yet gets one first.

### Processed files

```matlab
out = ds.outputs();            % a DatasetOutputs over this dataset's files
disp(out.inventory())
```

[Loading outputs](Loading-Outputs) covers what it finds and loads.

## Writing your own step

A custom step is a loop over datasets that reads through the same methods and writes into the dataset's output folder. This one measures per-channel RMS on the first chunk of every recording (one `*.rhd` file for Intan traditional recordings, a bounded sample window for the other formats):

```matlab
P = EphysProject("D:\EPHYS\SUBJ-ID-1255");
P.refresh();
rows = table();
for d = P.Datasets
    plan = d.streamPlan(MaxChunkSamples=round(60 * d.Fs));
    X = d.readChunkUV(plan(1));
    X = d.filterContinuous(X, Type="highpass", Cutoff=300);
    rows = [rows; table(string(d.Name), {rms(X, 1)}, 'VariableNames', {'Dataset', 'RMS'})]; %#ok<AGROW>
end
```

Guidelines that keep a custom step consistent with the pipeline:

| Do | Why |
| --- | --- |
| Read through `readData` / `streamPlan` + `readChunkUV` | works for every recording format, and bounds memory; `readChunkUV` sees the common reference the pipeline steps see |
| Write to `d.outputFolder()` and name files `<Name>_<what>.mat` | `DatasetOutputs` finds them, and output roots keep working |
| Save with `EphysDataset.saveAtomically(file, S, "-v7.3")` | no half-written file if something fails |
| Keep a `conversion` struct with `dataset`, `tool`, `created`, `sourceFolder` (`d.Folder`) and `provenance` (`ephysProvenance()`), and, as the pipeline's files do, `tags` (`d.Tags`) and `variables` (`DatasetVariables.values(d.Variables)`) | provenance, and `DatasetOutputs` uses `dataset` and `sourceFolder` to tell files apart; the file still says which group and which depth it came from |
| Take a `ProgressFcn` and call it per chunk | your step can report progress and be canceled |
| Put per-recording choices in the manifest, everything else in a config section | the GUI and scripts stay in step |

## Batch helpers on a project

```matlab
infos   = P.toBinAll(Filter=false);          % .bin for every dataset (errors are warnings)
T       = P.unitIdentities();                % how each dataset's units will be labeled
```

For everything else (sorting, signals, spikes, NWB) use [`EphysPipeline`](Running-Pipelines-from-Scripts), or loop over `P.Datasets` yourself.

## Freeing local disk space

The functions behind the app's [Clean up tab](Clean-Up-Tab) work on any dataset array. `planLocalCleanup` is the preview; `runLocalCleanup` removes what the plan marks `remove`: it deletes it (the default), sends it to the Recycle Bin (`Method="recycle"`, Windows only) or moves it (`Method="move"`, `Destination=`):

```matlab
T = planLocalCleanup(P.Datasets);                              % one row per local file: Action, Category, Step, Reason, ...
T = planLocalCleanup(P.Datasets, Remove=["sorter_copy" "bin"]); % keep the raw recordings and the envelopes
T = planLocalCleanup(P.Datasets, Remove="spikes");              % what one step wrote, to run it again
R = runLocalCleanup(T, LogFcn=@disp);                          % Status: removed | skipped | failed
R = runLocalCleanup(T, Method="move", Destination="E:\archive");   % each file to E:\archive\<key>\...
```

By default four kinds of file can go: `raw` (recording files the Copy tab copied, and only while their source still holds a file of the same size), `sorter_copy` (Kilosort4's `temp_wh.dat`), `bin` (the `.bin` and sidecar `toBin` wrote) and `envelope` (the Visualize tab's `<Name>_envelope_<what>.dat` caches). `Remove=` can also name the pipeline steps `sorting`, `signals`, `spikes`, `behavior`, `artifacts` and `export` (`<Name>.nwb` and `<Name>_nwbinspector.json`), for everything that step wrote. Manifests, the clean-up record, Epsych2 files, files another recording wrote and the outputs of the steps not named are always kept. Each file is checked again just before it is removed, and each dataset gets a `<Name>_cleanup.json` record ([File formats](File-Formats#clean-up-record)).

## Related

- [API: EphysDataset](API-EphysDataset) — every method and option.
- [API: EphysProject](API-EphysProject), [API: Readers](API-Readers), [API: DatasetTracker](API-DatasetTracker), [API: TagSet](API-TagSet), [API: DatasetVariables](API-DatasetVariables).
- [Loading outputs](Loading-Outputs) — reading what was written.
- [Custom recording formats](Custom-Recording-Formats) — data from other systems.
