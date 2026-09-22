A pipeline config holds every setting of every step, which steps are enabled, the project root and output root, the dataset selection, the dataset-name pattern and the reader options. It is a MATLAB value object (`EphysPipelineConfig`) that round-trips through JSON exactly, and it is the only thing the GUI, the headless runner and generated scripts share.

Per-recording state (probe, excluded channels, manual artifact periods, sorted-output folder, Epsych2 session, approved trial cuts) is **not** in the config. It lives in each dataset's manifest.

## Creating, loading, saving

```matlab
cfg = EphysPipelineConfig();                                   % defaults
cfg = EphysPipelineConfig.load("D:\EPHYS\my_pipeline.json");   % from a file
cfg = cfg.save("D:\EPHYS\my_pipeline.json");                   % write it (returns the updated object)
```

It is a **value** class: every assignment returns a new object, so keep the result (`cfg = cfg.save(...)` sets `cfg.File`).

```matlab
cfg.Name               = "LFP + spikes";
cfg.Project.Root       = "D:\EPHYS\SUBJ-ID-1255";
cfg.Project.OutputRoot = "D:\EPHYS\out";
cfg.Signals.Enabled    = true;
cfg.Signals.LFP_Fs     = 500;
cfg.Spikes.Enabled     = true;
cfg.Spikes.Source      = "both";
cfg.Export.Enabled     = true;
cfg.Export.Formats     = ["chronux" "fieldtrip"];
```

Assigning a section normalizes it: every value is coerced to the type and shape of its default, missing fields are filled in, and unknown fields are dropped. So a section read back from JSON is always a full, typed struct.

| Helper | Returns |
| --- | --- |
| `EphysPipelineConfig.defaults("Signals")` | the defaults of one section: the source of truth for field names |
| `cfg.enabledSteps()` | the steps that would run, in order |
| `cfg.stepSection("spikes")`, `cfg.stepEnabled("spikes")` | a step's settings; whether it is on |
| `cfg.toStruct()`, `EphysPipelineConfig.fromStruct(s)` | plain-struct form (what is written to JSON) |
| `cfg.isequalConfig(other)` | compare two configs |

**On disk**: pretty-printed JSON with `"schema": "ephys-pipeline-config"` and `"version": 1`. `Inf` and `NaN` are written as the strings `"Inf"` / `"NaN"` and read back as numbers; empty lists as `[]`. A file with another schema or version raises `EphysPipelineConfig:BadSchema`. Unknown fields are dropped on load and listed in `cfg.LoadWarnings`. `cfg.File` (where it was loaded from or saved to) and `LoadWarnings` are transient: they are not written to the file.

The repository ships [`pipeline/pipeline_configs/H64LP_4x16.json`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/pipeline_configs/H64LP_4x16.json) as a starting point for that probe. Fields a config file does not mention take their defaults when it is loaded.

## Validating

```matlab
issues = cfg.validate();                    % table: Step, Field, Severity, Message
issues(issues.Severity == "error", :)       % these stop a run
issues = cfg.validate(CheckPaths=false);    % skip file/folder existence checks
```

- `Project`, `Acquisition`, `Parallel` and `Probe` are always checked. A step's section is checked only when that step is enabled, except that `Signals.LabelField` and `Signals.LineNames` are also checked when Behavior is on, because they name the trial line.
- Severity `"error"` stops `run()`; `"warning"` does not.
- Sorting: `MaxConcurrent` must be a whole number of at least 1, and each of `Devices` a torch device (`cpu`, `mps`, `cuda` or `cuda:N`); both are errors otherwise. Warnings: more `Devices` than `MaxConcurrent` (the extra devices stay idle), several `Devices` with blocking runs (only the first is used), and `Devices` next to a `torch_device` in `KS4ExtraJSON` (`Devices` wins).
- Cross-step rules:
  - when Spikes (`Source` other than `"detect"`) or Export (`IncludeUnits`) will read sorted units, `Project.NamePattern` must be able to label units (a `SubjectID` token plus `Date` and `Time` tokens with date/time formats);
  - sorting in the background cannot feed those consumers in the same run (unless `Sorting.DryRun` is on): set `Sorting.Execution = "blocking"` or run them afterwards;
  - the `epochs` export format needs a valid `EpochWindow` (`tPre < tPost`), the digital events (`IncludeEvents`) when `EpochSource = "line"`, and warns when `EpochSource = "behavior"` but the behavior step does not pair trials.

## Choosing datasets

```matlab
cfg.Project.Selection = "list";
cfg.Project.Datasets  = ["SUBJ-ID-1255/SUBJ-ID-1255_260908_103949"
                         "SUBJ-ID-1255/SUBJ-ID-1255_260909_104123"];
```

Datasets are named by **key**: the folder relative to `Project.Root`, with forward slashes. `Selection = "all"` (the default) processes every dataset found under the root. `EphysProject.datasetKeys()` lists the keys of a scanned project.

`Project.Recursive` (default `true`) searches every sub-folder of the root for recordings. With `false` only the root itself and the folders directly in it can be recordings, so `Root/mouse1/sess1` is not found.

## Reader options (`Acquisition`)

The `Acquisition` section holds the reader options. It is pushed to every dataset as `ReaderOptions`, and each reader reads its own sub-struct. Intan and universal-binary recordings need none; Open Ephys sessions use `Acquisition.OpenEphys`:

```matlab
cfg.Acquisition.OpenEphys.Recordings = "separate";   % one dataset per recording of a session
cfg.Acquisition.OpenEphys.RecordNode = "101";         % "" = the only node (the lowest id when several)
cfg.Acquisition.OpenEphys.Stream     = "";            % "" = the stream with the most headstage channels
cfg.Project.NamePattern = OpenEphysReader.DefaultNamePattern;   % "{SubjectID}_{Date:yyyy-MM-dd}_{Time:HH-mm-ss}*"
```

`Recordings` decides what a dataset is when a session holds several recordings: `"concatenate"` (one dataset, recordings end to end), `"separate"` (one dataset per recording, each in a part folder the scan creates inside the session folder) or `"single"` (refused). Because the mode decides which folders are datasets, changing it needs a rescan. See [Custom recording formats](Custom-Recording-Formats#open-ephys-sessions).

## Naming digital lines

Readers name digital lines natively (`DIGITAL-IN-04` on Intan, `TTL4` on Open Ephys). `Signals.LabelField` picks the default name (`"custom"`: Intan's custom names such as `InTrial`; `"native"`), and `Signals.LineNames` names individual lines:

```matlab
cfg.Signals.LineNames = ["TTL1=Trough" "TTL3=Stim" "TTL4=InTrial"];   % "native=name"
cfg.Behavior.TrialLine = "InTrial";                                    % uses the final name
```

`Behavior.TrialLine`, `Signals.InvertedLines` and every events output use the final names. `validate` checks the `native=name` form, that names are valid identifiers, and that no native line or name appears twice. The digital-events cache stores the native names, so renaming a line never re-reads a recording.

## Turning a config into method options

The config also builds the name-value options its steps pass to `EphysDataset` methods. Generated standalone scripts and custom scripts use the same helpers:

| Static | Returns |
| --- | --- |
| `artifactConfig(cfg.Artifacts)` | the `ArtifactConfig` struct for a dataset |
| `detectOptions(cfg.Spikes, cfg.Parallel)` | `detectSpikes` options (with the parallel options when a `Parallel` section is given) |
| `spikeChannels(cfg.Spikes, ds)` | the channel list for one dataset |
| `signalOptions(cfg.Signals, ExcludeChannels=, NumChannels=)` | `deriveSignals` options, with the manifest exclusions and the line names applied |
| `exportOptions(cfg.Export, fmt)` | the options of `export<Format>` for one format: the shared ones, plus `Validate` for `"fieldtrip"` or the `Epoch*` settings under the exporter's own names (`EventSource`, `EventLine`, `Window`, …) for `"epochs"` |
| `parallelOptions(cfg.Parallel)` | `UseParallel` / `MaxWorkers` |
| `ks4Settings(cfg.Sorting)` | the Kilosort4 settings struct (blank and `Inf` fields left out, `KS4ExtraJSON` merged last) |
| `trialConfig(cfg)` | the trial-pairing and line-naming settings for a dataset (`TrialLine`, `InvertedLines`, `LabelField`, `LineNames`, the derived-signal rates) |

```matlab
opts = EphysPipelineConfig.signalOptions(cfg.Signals, ExcludeChannels=ds.ExcludeChannels, NumChannels=ds.NumChannels);
out  = ds.toMat(SignalOptions=opts, SeparateFiles=cfg.Signals.SeparateFiles);
```

## Kilosort4 parameters

`cfg.Sorting.Engine` picks how Kilosort4 runs: `"spikeinterface"` (the default: SpikeInterface reads the raw recording, applies the `Sorting.SI` preprocessing and runs Kilosort4) or `"kilosort"` (the recording is written to a `.bin` with the artifact periods zeroed, and Kilosort4 runs natively on it, without SpikeInterface). Both take the same Kilosort4 settings.

`cfg.Sorting.KS4` has one typed field per Kilosort4 parameter the pipeline exposes, and `cfg.Sorting.KS4ExtraJSON` takes any other setting as JSON text, merged last. Blank (`[]`) and `Inf` values are left out of the settings sent to Kilosort4, so it uses its own defaults.

```matlab
cfg.Sorting.KS4.nblocks = 1;
cfg.Sorting.KS4.Th_universal = 8;
cfg.Sorting.KS4ExtraJSON = '{"save_preprocessed_copy": false}';
S = EphysPipelineConfig.ks4Settings(cfg.Sorting);     % what the run will send
```

Each probe map can keep good values next to it in `<probe>.ks4.json`:

```matlab
pf = "C:\src\ephys_analysis\pipeline\probes\H64LP_4x16lin_probemap.json";
[v, r] = EphysPipelineConfig.ks4ProbeDefaults(pf);                  % values derived from the layout
EphysPipelineConfig.writeKS4Params(pf, v, Description=r.Summary, Reasons=r.Reasons);
[S, report] = EphysPipelineConfig.ks4ForProbe(cfg.Sorting, pf);     % load them into a Sorting section
cfg.Sorting = S;  disp(report.Changes)
```

The parameter list, with kinds and defaults, is on the [Sorting tab](Sorting-Tab#all-kilosort4-parameters) page. The rules behind `ks4ProbeDefaults` are [there too](Sorting-Tab#optimize-for-probe).

## Recipes

**One config per subject, from a template:**

```matlab
base = EphysPipelineConfig.load("C:\src\ephys_analysis\pipeline\pipeline_configs\H64LP_4x16.json");
for subj = ["SUBJ-ID-1255" "SUBJ-ID-1301"]
    cfg = base;
    cfg.Name             = subj;
    cfg.Project.Root     = fullfile("D:\EPHYS", subj);
    cfg.Project.Datasets = string.empty(1,0);   % all datasets under that root
    cfg.Project.Selection = "all";
    cfg.save(fullfile("D:\EPHYS", subj, "pipeline.json"));
end
```

**Switch a saved config to another machine's paths:**

```matlab
cfg = EphysPipelineConfig.load("pipeline.json");
cfg.Project.Root       = "E:\data\SUBJ-ID-1255";
cfg.Project.OutputRoot = "E:\out";
cfg.Sorting.PythonExe  = "C:\Users\me\miniconda3\envs\kilosort\python.exe";
cfg = cfg.save("pipeline_thisPC.json");
```

**Run only some steps, without changing the file:**

```matlab
pipe = EphysPipeline(EphysPipelineConfig.load("pipeline.json"));
pipe.run(Steps=["signals" "export"]);   % runs those steps even if they are disabled in the config
```

## Every section and field

Defaults as a new config holds them. `Sorting.KS4` is listed on the [Sorting tab](Sorting-Tab#all-kilosort4-parameters) page.

### `Project`

| Field | Default | Notes |
| --- | --- | --- |
| `Root` | `""` | folder scanned for recordings |
| `Recursive` | `true` | search every sub-folder; false = Root and the folders directly in it |
| `OutputRoot` | `""` | "" = outputs next to each recording |
| `Selection` | `"all"` | "all" \| "list" |
| `Datasets` | `string.empty(1,0)` | root-relative keys when "list" |
| `NamePattern` | `"{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}"` | see parseNameTokens; labels sorted units |
| `TokenColumns` | `"SubjectID"` | list text: tokens shown as dataset-table columns |

### `Acquisition`

| Field | Default | Notes |
| --- | --- | --- |
| `OpenEphys.Recordings` | `"concatenate"` | "concatenate" \| "separate" \| "single": several recordings in one session |
| `OpenEphys.RecordNode` | `""` | Record Node id ("" = the only one; the lowest id when several) |
| `OpenEphys.Stream` | `""` | continuous stream ("" = the one with the most headstage channels) |

### `Parallel`

| Field | Default | Notes |
| --- | --- | --- |
| `Enabled` | `false` | artifacts + spike detection chunks on a process pool |
| `MaxWorkers` | `NaN` | cap on chunks in flight; NaN = from free memory |

### `Probe`

| Field | Default | Notes |
| --- | --- | --- |
| `DefaultProbeFile` | `""` | assigned to datasets without a probe |
| `WriteDefaultToManifest` | `false` |  |

### `Behavior`

| Field | Default | Notes |
| --- | --- | --- |
| `Enabled` | `false` |  |
| `SearchDirs` | `string.empty(1,0)` |  |
| `Match` | `"prefix-then-time"` | "prefix" \| "time" \| "prefix-then-time" |
| `MaxStartOffsetMin` | `30` |  |
| `Overwrite` | `false` | re-match datasets that already have a file |
| `WriteFile` | `true` | save &lt;Name&gt;_behavior.mat for associated datasets |
| `PairTrials` | `true` | pair trials in order with TrialLine intervals (needs review) |
| `AutoApprove` | `false` | approve a pairing whose trial / interval counts match without cuts |
| `TrialLine` | `"InTrial"` | digital line that is on during each trial |

### `Artifacts`

| Field | Default | Notes |
| --- | --- | --- |
| `Enabled` | `false` | automatic detection (manual periods always apply) |
| `Method` | `"rms"` |  |
| `Threshold` | `9` |  |
| `RmsWindowMs` | `NaN` |  |
| `MergeGapMs` | `0` |  |
| `MinChannels` | `2` |  |
| `PadMs` | `0` |  |
| `Filter` | `false` |  |
| `FilterType` | `"highpass"` |  |
| `FilterCutoff` | `300` |  |
| `FilterOrder` | `4` |  |
| `ApplyToSorting` | `true` |  |
| `ApplyToSpikes` | `true` |  |
| `CacheIntervals` | `true` |  |

### `Sorting`

| Field | Default | Notes |
| --- | --- | --- |
| `Enabled` | `false` |  |
| `Engine` | `"spikeinterface"` | "spikeinterface" \| "kilosort" (native, via a .bin) |
| `PythonExe` | `""` |  |
| `CondaEnv` | `""` |  |
| `Execution` | `"background"` | "background" \| "blocking" |
| `MaxConcurrent` | `1` | background runs at once; the rest wait for a free slot |
| `Devices` | `string.empty(1,0)` | torch devices shared out ("cuda:0" "cuda:1"); none = Kilosort4's choice |
| `DryRun` | `false` |  |
| `SkipExisting` | `false` | skip datasets that already have results |
| `SI` | struct (see below) |  |
| `KS4` | struct (see below) |  |
| `KS4ExtraJSON` | `""` |  |

### `Signals`

| Field | Default | Notes |
| --- | --- | --- |
| `Enabled` | `false` |  |
| `OutputDir` | `""` |  |
| `Suffix` | `"_extract"` |  |
| `SeparateFiles` | `true` | one &lt;Name&gt;&lt;Suffix&gt;_&lt;TYPE&gt;.mat per signal type |
| `MatVersion` | `"-v7.3"` |  |
| `Overwrite` | `false` |  |
| `LFP` | `true` |  |
| `MUA` | `false` |  |
| `SPIKE` | `false` |  |
| `AUX` | `false` | aux (accelerometer) inputs, when recorded |
| `LFP_Fs` | `1000` |  |
| `LFP_HighpassOn` | `false` |  |
| `LFP_HighpassHz` | `1` |  |
| `LFP_LowpassOn` | `false` |  |
| `LFP_LowpassHz` | `300` |  |
| `LFP_NotchOn` | `false` |  |
| `LFP_NotchHz` | `"60"` | list text, e.g. "60, 120, 180" |
| `LFP_NotchBW` | `2` |  |
| `MUA_Fs` | `2000` |  |
| `MUA_IntegrationHz` | `1000` |  |
| `MUA_bpLoHi` | `[300 5000]` |  |
| `SPIKE_KeepOriginal` | `true` |  |
| `SPIKE_Fs` | `20000` | used only when KeepOriginal is off |
| `SPIKE_bpLoHi` | `[300 5000]` |  |
| `LabelField` | `"custom"` | "custom" \| "native": channel, aux and digital-line names |
| `LineNames` | `string.empty(1,0)` | "native=name" digital-line names, e.g. "TTL4=InTrial" |
| `InvertedLines` | `string.empty(1,0)` | digital lines on while low (onset = falling edge) |
| `KeepChannels` | `""` |  |
| `BadMode` | `"none"` | "none" \| "manual" \| "auto" |
| `BadThreshold` | `3` |  |
| `BadList` | `""` |  |
| `ChannelRemap` | `""` |  |
| `ExcludeHandling` | `"none"` | "none" \| "drop" \| "interpolate" (manifest exclusions) |

### `Spikes`

| Field | Default | Notes |
| --- | --- | --- |
| `Enabled` | `false` |  |
| `Source` | `"detect"` | "detect" \| "sorted" \| "both" |
| `Filter` | `true` |  |
| `Band` | `[500 5000]` |  |
| `FilterOrder` | `4` |  |
| `Polarity` | `"negative"` |  |
| `ThresholdMethod` | `"mad"` |  |
| `Threshold` | `NaN` | NaN = detectSpikes' default for the method |
| `Align` | `"trough"` |  |
| `AlignWindowMs` | `1` |  |
| `MinPeriodMs` | `1` |  |
| `MaxAmplitudeUV` | `Inf` |  |
| `Waveforms` | `false` |  |
| `WindowMs` | `[-0.5 1.5]` |  |
| `WaveformSource` | `"filtered"` |  |
| `EdgeHandling` | `"nan"` |  |
| `Channels` | `"all"` | "all" \| "excludeManifest" \| "list" |
| `ChannelList` | `""` |  |
| `RejectArtifacts` | `true` |  |
| `MaxChunkSamples` | `NaN` |  |
| `EdgePadMs` | `NaN` |  |
| `Groups` | `["good" "mua"]` |  |
| `IncludeNoise` | `false` |  |
| `Templates` | `true` |  |
| `OutputDir` | `""` |  |
| `Suffix` | `"_spikes"` |  |
| `MatVersion` | `"-v7.3"` |  |
| `Overwrite` | `false` |  |

### `Export`

| Field | Default | Notes |
| --- | --- | --- |
| `Enabled` | `false` |  |
| `Formats` | `string.empty(1,0)` | subset of `EphysPipelineConfig.ExportFormats` (so far `"chronux"`, `"fieldtrip"`, `"epochs"`) |
| `Signals` | `string.empty(1,0)` | [] = every signal in the extract |
| `IncludeUnits` | `true` |  |
| `IncludeDetected` | `false` |  |
| `IncludeEvents` | `true` |  |
| `Groups` | `["good" "mua"]` |  |
| `Validate` | `true` |  |
| `EpochSource` | `"line"` | "line" (dig-in events) \| "behavior" (paired trials) |
| `EpochLine` | `""` | dig-in line ("" = Behavior.TrialLine, else the only line) |
| `EpochWindow` | `[-0.2 0.5]` | [tPre tPost] seconds around each onset |
| `EpochOnsetRule` | `"event"` | "event" \| "sample" (ChronuxDataset.trials) |
| `EpochIncomplete` | `"nan"` | window past the recording: "nan" \| "drop" \| "error" |
| `EpochNonFinite` | `"keep"` | epoch with NaN/Inf samples: "keep" \| "drop" \| "error" |
| `EpochSpikeTimeBase` | `"onset"` | "onset" \| "window" \| "absolute" |
| `EpochClass` | `"double"` | "double" \| "single" \| "asis" |
| `OutputDir` | `""` |  |
| `MatVersion` | `"-v7.3"` |  |
| `Overwrite` | `false` |  |

### `Sorting.SI` (SpikeInterface preprocessing)

| Field | Default |
| --- | --- |
| `Filter` | `false` |
| `FilterFreqMin` | `300` |
| `FilterFreqMax` | `6000` |
| `CommonReference` | `false` |
| `ReferenceOperator` | `"median"` |
| `DetectBadChannels` | `true` |
| `BadChannelMethod` | `"coherence+psd"` |
| `BadChannelAction` | `"remove"` |
