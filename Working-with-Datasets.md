`EphysProject` finds recordings; `EphysDataset` is one recording and does the work. Use them directly for one-off analyses, for steps the pipeline does not have, or inside your own batch scripts.

## A project

```matlab
P = EphysProject("D:\EPHYS\SUBJ-ID-1255");   % finds every recording folder below, recursively
P.refresh();                                  % read headers, restore each manifest, rewrite it
P.NumDatasets
T = P.gatherMetadata();                       % one table row per dataset
```

`refresh` is what the GUI's **Scan** does, so a script sees the same state as the app: probe assignments, excluded channels, manual artifact periods, sorted-output folders, behavior associations and approved trial cuts all come back from the manifests.

```matlab
P.datasetKeys()                        % "SUBJ-ID-1255_260908_103949", or "sub/dir/name"
i  = P.findByKey("SUBJ-ID-1255_260908_103949");
ds = P.dataset(i);                      % by index or by Name
ds = P.Datasets(1);                     % the array of datasets
```

Shared settings (`ProbeFile`, `PythonExe`, `CondaEnv`, `OutputRoot`, `NamePattern`, …) can be given to the constructor and are pushed into datasets as they are discovered. Changing them later does not update existing datasets by itself; `P.pushConfig(d)` does, but it also overwrites that dataset's probe.

## One recording

```matlab
ds = EphysDataset("D:\EPHYS\SUBJ-ID-1255\SUBJ-ID-1255_260908_103949");
ds.Fs, ds.NumChannels, ds.Duration, ds.NumSamples
ds.RecordingFormat        % "traditional" | "one-file-per-signal" | "one-file-per-channel" | "binary"
ds.Files                  % the recording's files
ds.PerFile                % per-file header summary
ds.outputFolder()         % where outputs go (OutputDir, or the recording folder)
```

Useful properties to set: `ProbeFile`, `ExcludeChannels`, `OutputDir`, `PythonExe`, `CondaEnv`, `ManualArtifacts`, `ArtifactConfig`, `SIConfig`, `BehaviorFile`, `NamePattern`. `ds.writeManifest()` saves the per-recording ones.

### Reading data

```matlab
d = ds.readData();                                   % whole recording in memory
d.amplifier                                          % [nSamples x nChannels] microvolts
d.t                                                  % (0:n-1)'/Fs seconds
d.events                                             % struct: one field per digital line, [k x 2] s
d = ds.readData(KeepChannels=1:16, Precision="single", IncludeAux=true);
```

For long recordings, stream instead of loading everything:

```matlab
plan = ds.streamPlan();                  % one entry per *.rhd file, or bounded sample windows
for k = 1:numel(plan)
    X = ds.readChunkUV(plan(k));         % [nSamples x nChannels] double microvolts
    % ... process one chunk ...
end
```

`ds.readWindowUV(sampleOffset, nSamp)` reads an arbitrary window when the reader supports random access (`ds.supportsRandomAccess()`: split Intan layouts and the binary format).

### Filtering

```matlab
Y = ds.filterContinuous(X, Type="bandpass", Cutoff=[300 6000], Order=4);   % zero-phase Butterworth
```

### Artifacts

```matlab
cfg = ds.ArtifactConfig;                     % see EphysDataset.defaultArtifactConfig()
cfg.Enabled = true;  cfg.Method = "rms";  cfg.Threshold = 9;  cfg.MinChannels = 2;
ds.ArtifactConfig = cfg;

S  = ds.analyzeArtifacts();                  % stream the recording and report; writes nothing
ds.addArtifact(120.5, 121.2);                % a manual period, seconds
ds.writeManifest();
iv = ds.artifactIntervals();                 % manual + automatic, merged, [k x 2] seconds
iv = ds.artifactIntervals(IncludeAuto=false, UseParallel=true);
```

On an in-memory block: `[mask, intervals, stats] = ds.detectArtifacts(X)` and `Y = ds.blankArtifacts(X, mask)`.

### Spike detection

```matlab
ts = ds.detectSpikes();                                            % whole recording, times only
[ts, wf, info] = ds.detectSpikes(ThresholdMethod="absolute", Threshold=60, ChannelOrder=1:16);
[ts, wf, info] = ds.detectSpikes(X, Fs=30000);                     % an in-memory block instead
```

- `ts{c}` holds channel *c*'s spike times in seconds; waveforms are extracted only when you ask for a second output or pass `Waveforms=true`.
- Over the whole recording, the data is streamed; thresholds are estimated **per chunk**, and chunk joins are not detection boundaries.
- `UseParallel=true` spreads chunks over a process pool and gives identical results.

`info` reports the parameters actually used, the per-channel thresholds, noise estimates, counts and rates.

### Spike sorting from a script

The pipeline's engine, straight from the raw recording:

```matlab
ds.ProbeFile = "C:\src\ephys_analysis\pipeline\probes\H64LP_4x16lin_probemap.json";
ds.PythonExe = "C:\Users\me\miniconda3\envs\kilosort\python.exe";
ds.ExcludeChannels = [5 17];
res = ds.runSpikeInterface(DryRun=true);       % write si_config.json + the driver, don't launch
res = ds.runSpikeInterface();                  % run and wait
res = ds.runSpikeInterface(Wait=false);        % launch in the background
```

The `.bin` engine, for batch work or when you need the binary file:

```matlab
info = ds.toBin();                             % <output folder>/<Name>.bin + a JSON sidecar
res  = ds.runKilosort();
```

Then read the units:

```matlab
U = ds.readSortedUnits(Groups=["good" "mua"]);
U.label(1), U.channel(1), numel(U.times{1})
```

### Derived signals

```matlab
[Y, events, info] = ds.deriveSignals(dataTypeOut=["LFP" "MUA"], LFP_Fs=1000);
out = ds.toMat(SeparateFiles=true, SignalOptions=struct('dataTypeOut', ["LFP" "AUX"]));
out = ds.spikesToMat(Source="both");
out = ds.exportChronux();
out = ds.exportFieldTrip();
```

Each writer returns a struct with the file written, its size and how long it took, and refuses to overwrite unless `Overwrite=true`.

### Behavior and trials

```matlab
ds.BehaviorFile = "D:\EPHYS\SUBJ-ID-1255\SUBJ-ID-1255_260908_103949\SUBJ-ID-1255_260908T103844.mat";
[trials, info, meta] = ds.readBehavior();
P = ds.pairTrials();                     % pair trials with the trial line
ds.setTrialPairing(P, "approved");       % record the cuts in the manifest
out = ds.behaviorToMat(Pairing=P);
```

See [Behavior and trial pairing](Behavior-and-Trial-Pairing).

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
| Read through `readData` / `streamPlan` + `readChunkUV` | works for every recording format, and bounds memory |
| Write to `d.outputFolder()` and name files `<Name>_<what>.mat` | `DatasetOutputs` finds them, and output roots keep working |
| Save with `EphysDataset.saveAtomically(file, S, "-v7.3")` | no half-written file if something fails |
| Keep a `conversion` struct with `dataset`, `tool` and `created` | provenance, and `DatasetOutputs` uses `dataset` to tell files apart |
| Take a `ProgressFcn` and call it per chunk | your step can report progress and be cancelled |
| Put per-recording choices in the manifest, everything else in a config section | the GUI and scripts stay in step |

To make it a real pipeline step (its own config section, plan rows, a tab), see [Extending the pipeline](Extending-the-Pipeline).

## Batch helpers on a project

```matlab
infos   = P.toBinAll(Filter=false);          % .bin for every dataset (errors are warnings)
results = P.runKilosortAll();                % the .bin engine over every dataset
T       = P.unitIdentities();                % how each dataset's units will be labelled
```

For everything else (SpikeInterface sorting, signals, spikes, exports) use [`EphysPipeline`](Running-Pipelines-from-Scripts), or loop over `P.Datasets` yourself.

## Related

- [API: EphysDataset](API-EphysDataset) — every method and option.
- [API: EphysProject](API-EphysProject), [API: Readers](API-Readers), [API: DatasetTracker](API-DatasetTracker).
- [Loading outputs](Loading-Outputs) — reading what was written.
- [Custom recording formats](Custom-Recording-Formats) — data from other systems.
