A pipeline config holds every setting of every step, which steps are enabled, the project root and output root, the dataset selection, the dataset-name pattern, the reader options and the common reference. It is a MATLAB value object (`EphysPipelineConfig`) that round-trips through JSON exactly, and it is the only thing the GUI, the headless runner and generated scripts share.

Per-recording state (probe, excluded channels, channels left out of the common reference, manual artifact periods and hand-moved artifact bounds, sorted-output folder, Epsych2 session, approved trial cuts) is **not** in the config. It lives in each dataset's manifest.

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
cfg.Reference.Mode     = "car";
cfg.Signals.Enabled    = true;
cfg.Signals.LFP_Fs     = 500;
cfg.Spikes.Enabled     = true;
cfg.Spikes.ThresholdScope = "recording";
cfg.Export.Enabled     = true;
cfg.Export.Formats     = ["chronux" "fieldtrip" "kcsd"];
```

Assigning a section normalizes it: every value is coerced to the type and shape of its default, missing fields are filled in, and unknown fields are dropped. So a section read back from JSON is always a full, typed struct.

| Helper | Returns |
| --- | --- |
| `EphysPipelineConfig.defaults("Signals")` | the defaults of one section: the source of truth for field names |
| `cfg.enabledSteps()` | the steps that would run, in order |
| `cfg.stepSection("spikes")`, `cfg.stepEnabled("spikes")` | a step's settings; whether it is on |
| `cfg.toStruct()`, `EphysPipelineConfig.fromStruct(s)` | plain-struct form (what is written to JSON) |
| `cfg.isequalConfig(other)` | compare two configs |

**On disk**: pretty-printed JSON with `"schema": "ephys-pipeline-config"` and `"version": 1`. `Inf` and `NaN` are written as the strings `"Inf"` / `"NaN"` and read back as numbers; empty lists as `[]`. A file with another schema or version raises `EphysPipelineConfig:BadSchema`. Unknown fields are dropped on load, listed in `cfg.LoadWarnings` and warned about (`EphysPipelineConfig:LoadWarnings`). `cfg.File` (where it was loaded from or saved to) and `LoadWarnings` are transient: they are not written to the file.

The repository ships [`pipeline/pipeline_configs/H64LP_4x16.json`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/pipeline_configs/H64LP_4x16.json) as a starting point for that probe. Fields a config file does not mention take their defaults when it is loaded.

## Validating

```matlab
issues = cfg.validate();                    % table: Step, Field, Severity, Message
issues(issues.Severity == "error", :)       % these stop a run
issues = cfg.validate(CheckPaths=false);    % skip file/folder existence checks
```

- `Project`, `Acquisition`, `Parallel`, `Probe` and `Reference` are always checked, and so are `Artifacts.Fill`, `NoiseBandHz` and `NoiseSeed` (the fill applies to the manual periods too) and `Sorting.Quality`. A step's section is otherwise checked only when that step is enabled, except that `Signals.LabelField` and `Signals.LineNames` are also checked when Behavior is on, because they name the trial line.
- Severity `"error"` stops `run()`; `"warning"` does not.
- Probe: `DefaultProbeFile` and each rule's probe file must exist, and `RuleSubjects` and `RuleProbes` need one entry each per rule (errors).
- Reference: `Mode` is `"none"`, `"car"` or `"cmr"`, and `0 <= BadLow < BadHigh` (errors).
- Sorting: `Sorter` must be `"kilosort4"` or the name of a SpikeInterface sorter (an identifier), `PythonExe` is required, `MaxConcurrent` must be a whole number of at least 1, and each of `Devices` a torch device (`cpu`, `mps`, `cuda` or `cuda:N`); all are errors otherwise. With a SpikeInterface sorter, its `SIParams` must be blank or a JSON object (error), the Kilosort4 checks below do not apply, and any `Devices` are a warning (they are Kilosort4's). With Kilosort4, `KS4.nt` must be a positive odd integer and `KS4.shank_spacing` 0 or more (errors). Warnings: more `Devices` than `MaxConcurrent` (the extra devices stay idle), several `Devices` with blocking runs (only the first is used), `Devices` next to a `torch_device` in `KS4ExtraJSON` (`Devices` wins), and two or more background runs at once (`MaxConcurrent` ≥ 2) with no more than one device listed: they all go on one GPU (that device, else the `torch_device` of `KS4ExtraJSON`, else Kilosort4's first GPU) and together can run out of its memory. A single device of `cpu` raises no warning.
- Spikes: `ThresholdScope` is `"chunk"` or `"recording"`, `ArtifactMode` `"reject"`, `"erase"` or `"none"`.
- Export: the `kcsd` format writes the LFP, so `Export.Signals` must not leave it out (error), and a Signals step that derives no LFP is a warning. The `nwb` format needs a Python (`Export.NWB.PythonExe`, else `Sorting.PythonExe`), a valid `NWB.Sex` (`F`, `M`, `U`, `O`), `NWB.Age` (an ISO 8601 duration such as `P90D`), `NWB.TimeZone` (an IANA name) and `NWB.SessionStartTime` (`yyyy-MM-dd HH:mm:ss`); it warns while `Species`, `Sex` or `Age` is not set, which nwbinspector reports.
- Analysis: `ConfigFile` is required, and (with `CheckPaths`) must be an analysis config that loads; its own `validate()` issues, its `Source` aside, come back as rows of step `analysis` (`Field` such as `Plots.psth_1.window`). Writing neither the figures nor the report is a warning.
- Cross-step rules:
  - when Export (`IncludeUnits`) or a sorted-unit plot of the Analysis step's config will read sorted units, `Project.NamePattern` must be able to label units (a `SubjectID` token plus `Date` and `Time` tokens with date/time formats);
  - sorting in the background cannot feed those consumers in the same run (unless `Sorting.DryRun` is on): set `Sorting.Execution = "blocking"` or run them afterwards;
  - the `epochs` export format needs a valid `EpochWindow` (`tPre < tPost`), valid `Epoch*` choices, the digital events (`IncludeEvents`) when `EpochSource = "line"`, and warns when `EpochSource = "behavior"` but the behavior step does not pair trials.

## Choosing datasets

```matlab
cfg.Project.Selection = "list";
cfg.Project.Datasets  = ["SUBJ-ID-1255/SUBJ-ID-1255_260908_103949"
                         "SUBJ-ID-1255/SUBJ-ID-1255_260909_104123"];
```

Datasets are named by **key**: the folder relative to `Project.Root`, with forward slashes. `Selection = "all"` (the default) processes every dataset found under the root. `EphysProject.datasetKeys()` lists the keys of a scanned project.

`Project.Recursive` (default `true`) searches every sub-folder of the root for recordings. With `false` only the root itself and the folders directly in it can be recordings, so `Root/mouse1/sess1` is not found.

## Reader options (`Acquisition`)

The `Acquisition` section holds the reader options. It is pushed to every dataset as `ReaderOptions`, and each reader reads its own sub-struct. Intan and universal-binary recordings need none; Open Ephys sessions use `Acquisition.OpenEphys`, TDT Synapse blocks `Acquisition.TDT`:

```matlab
cfg.Acquisition.OpenEphys.Recordings = "separate";   % one dataset per recording of a session
cfg.Acquisition.OpenEphys.RecordNode = "101";         % "" = the only node (the lowest id when several)
cfg.Acquisition.OpenEphys.Stream     = "";            % "" = the stream with the most headstage channels
cfg.Project.NamePattern = OpenEphysReader.DefaultNamePattern;   % "{SubjectID}_{Date:yyyy-MM-dd}_{Time:HH-mm-ss}*"
```

`Recordings` decides what a dataset is when a session holds several recordings: `"concatenate"` (one dataset, recordings end to end), `"separate"` (one dataset per recording, each in a part folder the scan creates inside the session folder) or `"single"` (refused). Because the mode decides which folders are datasets, changing it needs a rescan. See [Custom recording formats](Custom-Recording-Formats#open-ephys-sessions).

```matlab
cfg.Acquisition.TDT.Stream           = "Wav1";  % "" = the stream with the most channels, then the highest rate
cfg.Acquisition.TDT.GainToMicrovolts = NaN;     % NaN = 1e6 for float streams (TDT stores volts); needed for integer streams
cfg.Project.NamePattern = TDTReader.DefaultNamePattern;   % "{SubjectID}-{Date:yyMMdd}-{Time:HHmmss}"
```

A TDT block folder (one `*.tsq`, or `*.sev` files without one) is a dataset; its epoc stores are its digital lines. See [TDT Synapse blocks](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#tdt-synapse-blocks).

## Naming digital lines

Readers name digital lines natively (`DIGITAL-IN-04` on Intan, `TTL4` on Open Ephys). `Signals.LabelField` picks the default name (`"custom"`: Intan's custom names such as `InTrial`; `"native"`), and `Signals.LineNames` names individual lines:

```matlab
cfg.Signals.LineNames = ["TTL1=Trough" "TTL3=Stim" "TTL4=InTrial"];   % "native=name"
cfg.Behavior.TrialLine = "InTrial";                                    % uses the final name
```

`Behavior.TrialLine`, `Signals.InvertedLines` and every events output use the final names. `validate` checks the `native=name` form, that names are valid identifiers, and that no native line or name appears twice. The digital-events cache stores the native names, so renaming a line never re-reads a recording.

## The common reference (`Reference`)

The `Reference` section sets one common reference for every step that reads the recording. It is subtracted once, sample by sample, as each step reads: artifact detection, the sorting `.bin` (Kilosort4's own `do_CAR`, or a SpikeInterface sorter's own reference, is then turned off, so the recording is never referenced twice), threshold spike detection, and the derived signals ticked for it (`Signals.LFP_Reference` false, `MUA_Reference` and `SPIKE_Reference` true by default: the reference would take out the LFP every channel shares).

```matlab
cfg.Reference.Mode    = "cmr";   % "none" (default) | "car" (mean) | "cmr" (median)
cfg.Reference.BadLow  = 0.3;     % channels whose noise floor is below 0.3 x the median ...
cfg.Reference.BadHigh = 2;       % ... or above 2 x are suggested to stay out of the reference
cfg.Signals.LFP_Reference = true;   % subtract it from the LFP too
```

The reference is taken over every channel except a dataset's `ExcludeChannels` and its `ReferenceExclude` (saved in the manifest as `reference_exclude`). A dataset whose list was never set takes the noise-floor suggestion (`ds.suggestReferenceExclude`) the first time a referenced read starts. The datasets carry the section in their `ArtifactConfig` (`Reference`, `ReferenceBadLow`, `ReferenceBadHigh`; `artifactConfig(cfg.Artifacts, cfg.Reference)`). See [Common reference](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#common-reference-car--cmr).

## Turning a config into method options

The config also builds the name-value options its steps pass to `EphysDataset` methods. Generated standalone scripts and custom scripts use the same helpers:

| Static | Returns |
| --- | --- |
| `artifactConfig(cfg.Artifacts, cfg.Reference)` | the `ArtifactConfig` struct for a dataset: the detector and fill settings, and the common reference (`Mode`, `BadLow`, `BadHigh` as `Reference`, `ReferenceBadLow`, `ReferenceBadHigh`) |
| `detectOptions(cfg.Spikes, cfg.Parallel)` | `detectSpikes` options, `ThresholdScope` among them (with the parallel options when a `Parallel` section is given) |
| `spikeChannels(cfg.Spikes, ds)` | the channel list for one dataset |
| `signalOptions(cfg.Signals, ExcludeChannels=, NumChannels=)` | `deriveSignals` options, with the manifest exclusions, the line names and `referenceSignals` (the ticked signals whose `<TYPE>_Reference` is on) applied |
| `exportOptions(cfg.Export, fmt)` | the options of `export<Format>` for one format: the shared ones (`UnitQuality` among them), plus `Validate` for `"fieldtrip"`, the `Epoch*` settings under the exporter's own names (`EventSource`, `EventLine`, `Window`, `Artifacts`, …) for `"epochs"`, only `Events` and `Overwrite` for `"kcsd"`, and `Trials`, `Inspect`, `PythonExe`, `CondaEnv` and `Metadata` (the rest of `Export.NWB`) for `"nwb"`; the caller adds the dataset's probe for the last two |
| `parallelOptions(cfg.Parallel)` | `UseParallel` / `MaxWorkers` |
| `ks4Settings(cfg.Sorting)` | the Kilosort4 settings struct (blank and `Inf` fields left out, `KS4ExtraJSON` merged last) |
| `siParams(cfg.Sorting)`, `siParams(cfg.Sorting, sorter)` | a SpikeInterface sorter's parameters as JSON text (`Sorting.SIParams.<sorter>`, the config's `Sorter` by default; `""` = its defaults) |
| `trialConfig(cfg)` | the trial-pairing and line-naming settings for a dataset (`TrialLine`, `InvertedLines`, `LabelField`, `LineNames`, the derived-signal rates) |

```matlab
ds.ArtifactConfig = EphysPipelineConfig.artifactConfig(cfg.Artifacts, cfg.Reference);   % the reference applies
opts = EphysPipelineConfig.signalOptions(cfg.Signals, ExcludeChannels=ds.ExcludeChannels, NumChannels=ds.NumChannels);
if cfg.Signals.BlankArtifacts
    opts.artifactIntervals = ds.artifactIntervals();   % erased before any signal is derived
end
out  = ds.toMat(SignalOptions=opts, SeparateFiles=cfg.Signals.SeparateFiles);
```

## Kilosort4 parameters

Sorting runs Kilosort4 natively: `EphysDataset.runKilosort` writes the recording to a `.bin` (the common reference applied, the artifact periods erased as `Artifacts.Fill` says) and runs Kilosort4 on it through `run_ks4.py`, in the Python of `Sorting.PythonExe` (with `CondaEnv`). That environment needs `kilosort`, `probeinterface` and `torch` ([Installation](Installation#4-miniconda-and-the-kilosort-environment)).

`cfg.Sorting.KS4` has one typed field per Kilosort4 parameter the pipeline exposes, and `cfg.Sorting.KS4ExtraJSON` takes any other setting as JSON text, merged last. Blank (`[]`) and `Inf` values are left out of the settings sent to Kilosort4, so it uses its own defaults. One field is not a Kilosort4 setting: `KS4.shank_spacing` (µm, 0 = off) moves the probe's shanks apart for the sort only; [Kilosort4 notes](Kilosort4-Notes) explains it and `whitening_range`.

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

## SpikeInterface sorters

`Sorting.Sorter` is `"kilosort4"` by default. Set it to the name of a sorter that SpikeInterface runs (`"spykingcircus2"`, `"tridesclous2"`, `"lupin"`, `"simple"`, or any other installed in the Python env) and the Sorting step runs `EphysDataset.runSpikeInterface` (`run_si.py`) on the same `.bin` instead, writing phy files in Kilosort4's layout to `<output folder>/si_<sorter>/`. Every dataset's sorted output follows the sorter. The `KS4` settings and `Devices` are not used; the sorter's parameters are JSON text kept per sorter in `Sorting.SIParams.<sorter>`, merged over SpikeInterface's defaults (`""` = the defaults). The environment needs `spikeinterface[full]` ([Installation](Installation#optional-spikeinterface-sorters)).

```matlab
cfg.Sorting.Sorter = "spykingcircus2";
cfg.Sorting.SIParams.spykingcircus2 = '{"general": {"radius_um": 60}}';   % nested objects merge key by key
txt = EphysPipelineConfig.siParams(cfg.Sorting);     % what the run will merge over the defaults
[sorters, info] = EphysDataset.spikeInterfaceSorters(PythonExe=cfg.Sorting.PythonExe);   % the installed sorters
```

How the run keeps the reference single and labels the units: [SpikeInterface sorters](Sorting-Tab#spikeinterface-sorters) on the Sorting tab page and [`run_si.py`](Python-Drivers#run_sipy).

## Drawing a config

`PipelineDiagram` draws a config as a standalone HTML page, the same pages as the app's [Diagram tab](Run-and-Flow-Tabs#diagram), without the app:

```matlab
cfg  = EphysPipelineConfig.load("pipeline.json");
html = PipelineDiagram.overview(cfg, []);    % the data flow: steps, the files they write and read
writelines(html, "pipeline_overview.html");
html = PipelineDiagram.detail(cfg, ds);      % every parameter, for dataset ds ([] for none)
```

In both, disabled steps are faded and what the config leaves off is dashed. Each returns a one-line summary as its second output.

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

**Probes by subject, with rules:**

```matlab
probes = "C:\src\ephys_analysis\pipeline\probes\";
cfg.Project.NamePattern = "SUBJ-ID-{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}";   % SUBJ-ID-1255_... -> SubjectID "1255"
cfg.Probe.AutoAssign   = true;
cfg.Probe.RuleSubjects = ["1255" "13*"];   % SubjectID patterns (* and ?, not case sensitive); first match wins
cfg.Probe.RuleProbes   = probes + ["H64LP_4x16lin_probemap.json" "Buzsaki64_5x12-H64LP_30mm.json"];
cfg.Probe.DefaultProbeFile = probes + "H64LP_4x16lin_probemap.json";   % for the datasets no rule matches
```

With `AutoAssign`, the probe check of a run (and the app's Scan) gives each dataset that has no probe of its own the probe of the first rule its `SubjectID` matches, and saves it in the dataset's manifest. A dataset's own probe is never replaced. The default probe is used for the datasets left over, but never assigned to them unless `WriteDefaultToManifest` is on, so an edited default applies at once ([Probe tab](Probe-Tab#assigning-probes)).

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

Defaults as a new config holds them (`EphysPipelineConfig.defaults(section)` is the source of truth). `Name` (`"Untitled"`) and `Description` (`""`) are free text. `Sorting.KS4` is listed on the [Sorting tab](Sorting-Tab#all-kilosort4-parameters) page.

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
| `SaveScript` | `true` | each run saves the standalone script as &lt;Root&gt;/pipeline_&lt;Name&gt;.m |

### `Acquisition`

| Field | Default | Notes |
| --- | --- | --- |
| `OpenEphys.Recordings` | `"concatenate"` | "concatenate" \| "separate" \| "single": several recordings in one session |
| `OpenEphys.RecordNode` | `""` | Record Node id ("" = the only one; the lowest id when several) |
| `OpenEphys.Stream` | `""` | continuous stream ("" = the one with the most headstage channels) |
| `TDT.Stream` | `""` | stream store read as the amplifier channels ("" = the most channels, then the highest rate) |
| `TDT.GainToMicrovolts` | `NaN` | microvolts per stored unit (NaN = 1e6 for float streams, which TDT stores in volts) |

### `Parallel`

| Field | Default | Notes |
| --- | --- | --- |
| `Enabled` | `false` | artifacts + spike detection chunks on a process pool |
| `MaxWorkers` | `NaN` | cap on chunks in flight; NaN = from free memory |

### `Probe`

| Field | Default | Notes |
| --- | --- | --- |
| `DefaultProbeFile` | `""` | used for datasets without a probe of their own; not assigned to them |
| `WriteDefaultToManifest` | `false` | the probe check assigns the default and saves it in their manifests |
| `AutoAssign` | `false` | apply the rules below to datasets without a probe (on Scan, in the probe check) |
| `RuleSubjects` | `string.empty(1,0)` | subject patterns (* and ?; "*" = every dataset), first match wins |
| `RuleProbes` | `string.empty(1,0)` | the probe file of each rule |

### `Reference`

| Field | Default | Notes |
| --- | --- | --- |
| `Mode` | `"none"` | "none" \| "car" \| "cmr": subtracted once from each step's read of the recording |
| `BadLow` | `0.3` | suggested out of the reference below this x median noise |
| `BadHigh` | `2` | ... and above this |

### `Behavior`

| Field | Default | Notes |
| --- | --- | --- |
| `Enabled` | `false` |  |
| `Search` | `true` | look in SearchDirs for a session per dataset (off: associated sessions only) |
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
| `Method` | `"rms"` | "rms" \| "mad" \| "microvolts" \| "commonmode" |
| `Threshold` | `9` | robust SDs (µV for "microvolts" and "commonmode") |
| `RmsWindowMs` | `NaN` | NaN = about 1 ms |
| `MergeGapMs` | `0` |  |
| `MinChannels` | `2` |  |
| `PadMs` | `0` |  |
| `Filter` | `false` | detect on a filtered view |
| `FilterType` | `"highpass"` |  |
| `FilterCutoff` | `300` | [lo hi] for a band-pass |
| `FilterOrder` | `4` |  |
| `Fill` | `"noise"` | erase artifacts with noise or zeros: "noise" \| "zero" |
| `NoiseBandHz` | `300` | band the noise level is measured in (0 = broadband) |
| `NoiseSeed` | `0` | RNG seed for the fill (NaN = a new draw each run) |
| `ApplyToSorting` | `true` | automatic periods too (manual ones always apply) |
| `ApplyToSpikes` | `true` |  |
| `ApplyToSignals` | `true` |  |
| `CacheIntervals` | `true` | &lt;Name&gt;_artifacts.json |

### `Sorting`

| Field | Default | Notes |
| --- | --- | --- |
| `Enabled` | `false` |  |
| `Sorter` | `"kilosort4"` | "kilosort4" (native, the KS4 settings below) \| a SpikeInterface sorter ("spykingcircus2", "tridesclous2", ...), run into si_&lt;sorter&gt;/ |
| `PythonExe` | `""` | the Python of the sorting environment |
| `CondaEnv` | `""` |  |
| `Execution` | `"background"` | "background" \| "blocking" |
| `MaxConcurrent` | `1` | background runs at once; the rest wait for a free slot |
| `Devices` | `string.empty(1,0)` | Kilosort4's torch devices, shared out ("cuda:0" "cuda:1"); none = Kilosort4's choice |
| `DryRun` | `false` |  |
| `SkipExisting` | `false` | skip datasets that already have results |
| `KS4` | struct | one typed field per Kilosort4 parameter |
| `KS4ExtraJSON` | `""` |  |
| `SIParams` | `struct()` | per SpikeInterface sorter: SIParams.&lt;sorter&gt; = its parameters as JSON text ("" = defaults) |
| `Quality` | struct (see below) | good-unit criteria: the Review tab and the QC report (unitQualityPass) |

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
| `BlankArtifacts` | `true` | erase the artifact periods before deriving; recorded in every file |
| `LFP_Reference` | `false` | subtract the common reference (the Reference section) from the LFP |
| `MUA_Reference` | `true` | ... from the MUA |
| `SPIKE_Reference` | `true` | ... from the SPIKE band |
| `LFP_Fs` | `1000` |  |
| `LFP_HighpassOn` | `false` |  |
| `LFP_HighpassHz` | `1` |  |
| `LFP_LowpassOn` | `false` |  |
| `LFP_LowpassHz` | `300` |  |
| `LFP_NotchOn` | `false` |  |
| `LFP_NotchHz` | `"60"` | list text, e.g. "60, 120, 180" |
| `LFP_NotchBW` | `2` |  |
| `MUA_Fs` | `2000` |  |
| `MUA_IntegrationHz` | `1000` | low-pass cutoff of the rectified MUA (Lakatos et al. 2005); at most MUA_Fs / 2 |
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

The Spikes step writes threshold detections only; sorted units stay in the sorting folder.

| Field | Default | Notes |
| --- | --- | --- |
| `Enabled` | `false` |  |
| `Filter` | `true` |  |
| `Band` | `[500 5000]` |  |
| `FilterOrder` | `4` |  |
| `Polarity` | `"negative"` | "negative" \| "positive" \| "both" |
| `ThresholdMethod` | `"mad"` | "mad" \| "std" \| "rms" \| "percentile" \| "absolute" |
| `Threshold` | `NaN` | NaN = detectSpikes' default for the method |
| `ThresholdScope` | `"chunk"` | noise per "chunk" \| over the whole "recording" (a first pass) |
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
| `ArtifactMode` | `"reject"` | artifact periods: "reject" the events in them \| "erase" them before detection \| "none" |
| `MaxChunkSamples` | `NaN` |  |
| `EdgePadMs` | `NaN` |  |
| `OutputDir` | `""` |  |
| `Suffix` | `"_spikes"` |  |
| `MatVersion` | `"-v7.3"` |  |
| `Overwrite` | `false` |  |

### `Export`

| Field | Default | Notes |
| --- | --- | --- |
| `Enabled` | `false` |  |
| `Formats` | `string.empty(1,0)` | subset of `EphysPipelineConfig.ExportFormats`: `"chronux"`, `"fieldtrip"`, `"epochs"`, `"kcsd"`, `"nwb"` |
| `Signals` | `string.empty(1,0)` | [] = every signal in the extract |
| `IncludeUnits` | `true` |  |
| `UnitQuality` | `true` | the units carry their quality metrics (EphysDataset.unitQuality) |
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
| `EpochArtifacts` | `"drop"` | epoch touching an artifact period of the extract: "drop" \| "keep" |
| `EpochSpikeTimeBase` | `"onset"` | "onset" \| "window" \| "absolute" |
| `EpochClass` | `"double"` | "double" \| "single" \| "asis" |
| `NWB` | struct (see below) | the "nwb" format: metadata and the Python that writes it |
| `OutputDir` | `""` |  |
| `MatVersion` | `"-v7.3"` |  |
| `Overwrite` | `false` |  |

`kcsd` writes `<Name>_kcsd.npz` for kCSD-python (the LFP and the positions of its channels on the dataset's probe), `nwb` writes `<Name>.nwb` through Python (pynwb, checked by nwbinspector); see the [Export tab](Export-Tab#export) and [File formats](File-Formats#kcsd-export-ephysdatasetexportkcsd-the-export-step).

### `Analysis`

The step runs an analysis config over the pipeline's selected datasets; the analysis config's own `Source` is not used, and where the figures and the report go is its `Export` / `Report` sections ([Analysis tab](Analysis-Tab)).

| Field | Default | Notes |
| --- | --- | --- |
| `Enabled` | `false` |  |
| `ConfigFile` | `""` | the analysis config (.json), read when the step runs |
| `Figures` | `true` | write the figure files |
| `Report` | `true` | write the report |

### `Sorting.Quality` (good-unit criteria)

| Field | Default | Notes |
| --- | --- | --- |
| `isiViolationsRatioMax` | `0.5` | pass when isiViolationsRatio < 0.5 |
| `presenceRatioMin` | `0.9` | pass when presenceRatio > 0.9 |
| `amplitudeCutoffMax` | `0.1` | pass when amplitudeCutoff < 0.1 |
| `snrMin` | `NaN` | NaN = not applied |
| `driftPtpMax` | `NaN` | µm |
| `firingRateMin` | `NaN` | Hz |
| `unknown` | `"pass"` | a metric that could not be computed: "pass" \| "fail" |

The three thresholds set are the Allen Institute's for its Visual Coding Neuropixels units. The metrics are SpikeInterface's quality metrics, computed in MATLAB (`unitQualityMetrics`) and cached next to the sort in `quality_metrics.json` ([File formats](File-Formats#unit-quality-metrics-quality_metricsjson)).

### `Export.NWB`

`""` and empty lists are not written: nothing is made up.

| Field | Default | Notes |
| --- | --- | --- |
| `SessionDescription` | `""` | "" = "&lt;Name&gt;: extracellular recording, exported by ephys_analysis" |
| `ExperimentDescription` | `""` |  |
| `Experimenter` | `string.empty(1,0)` | "Last, First" per person |
| `Lab` | `""` |  |
| `Institution` | `""` |  |
| `Keywords` | `string.empty(1,0)` |  |
| `Location` | `""` | brain region of the electrodes ("" = "unknown") |
| `SubjectId` | `""` | "" = the name pattern's SubjectID, else the behavior's |
| `Species` | `""` | e.g. "Mus musculus" (Latin binomial or NCBI taxonomy URL) |
| `Sex` | `""` | "F" \| "M" \| "U" (unknown) \| "O" (other) |
| `Age` | `""` | ISO 8601 duration, e.g. "P90D" |
| `SubjectDescription` | `""` |  |
| `Strain` | `""` |  |
| `Genotype` | `""` |  |
| `TimeZone` | `""` | IANA name of the recording's time zone ("" = this computer's) |
| `SessionStartTime` | `""` | "yyyy-MM-dd HH:mm:ss" ("" = the recording's start) |
| `Trials` | `true` | the paired trials of the behavior file |
| `Inspect` | `true` | check the file with nwbinspector |
| `PythonExe` | `""` | "" = the Sorting step's; needs pynwb and nwbinspector |
| `CondaEnv` | `""` | "" = the Sorting step's |
