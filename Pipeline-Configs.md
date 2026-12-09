A pipeline config holds every setting of every step, which steps are enabled, the project root and output root, the dataset selection, the dataset-name pattern, the reader options, the common reference and where to copy the outputs. It is a MATLAB value object (`EphysPipelineConfig`) that round-trips through JSON exactly, and it is the only thing the GUI, the headless runner and generated scripts share.

Per-recording state (probe, excluded channels, channels left out of the common reference, bad channels, tags, dataset variables, manual artifact periods and hand-moved artifact bounds, sorted-output folder, Epsych2 session, approved trial cuts) is **not** in the config. It lives in each dataset's manifest ([Working with datasets](Working-with-Datasets#the-manifest)).

<!-- toc -->
**Contents**

- [Creating, loading, saving](#creating-loading-saving)
- [Validating](#validating)
- [Choosing datasets](#choosing-datasets)
  - [Tags for new datasets](#tags-for-new-datasets)
- [Reader options (`Acquisition`)](#reader-options-acquisition)
- [Naming digital lines](#naming-digital-lines)
- [Derived events](#derived-events)
- [The common reference (`Reference`)](#the-common-reference-reference)
  - [Leaving out bad channels](#leaving-out-bad-channels)
- [Copying the outputs elsewhere (`Transfer`)](#copying-the-outputs-elsewhere-transfer)
- [Turning a config into method options](#turning-a-config-into-method-options)
- [Kilosort4 parameters](#kilosort4-parameters)
- [SpikeInterface sorters](#spikeinterface-sorters)
- [Drawing a config](#drawing-a-config)
- [Recipes](#recipes)
- [Every section and field](#every-section-and-field)
  - [`Project`](#project)
  - [`Acquisition`](#acquisition)
  - [`Parallel`](#parallel)
  - [`Probe`](#probe)
  - [`Reference`](#reference)
  - [`Behavior`](#behavior)
  - [`Behavior.DerivedEvents` (derived events)](#behaviorderivedevents-derived-events)
  - [`Artifacts`](#artifacts)
  - [`Sorting`](#sorting)
  - [`Signals`](#signals)
  - [`Spikes`](#spikes)
  - [`Export`](#export)
  - [`Analysis`](#analysis)
  - [`Transfer`](#transfer)
  - [`AnalysisCopy`](#analysiscopy)
  - [`Sorting.Quality` (good-unit criteria)](#sortingquality-good-unit-criteria)
  - [`Export.NWB`](#exportnwb)

<!-- /toc -->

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
cfg.Export.Formats     = "nwb";
```

Assigning a section normalizes it: every value is coerced to the type and shape of its default, missing fields are filled in, and unknown fields are dropped. So a section read back from JSON is always a full, typed struct.

| Helper | Returns |
| --- | --- |
| `EphysPipelineConfig.defaults("Signals")` | the defaults of one section: the source of truth for field names |
| `EphysPipelineConfig.Sections`, `.StepNames`, `.ExportFormats` | the section names, the steps in the order they run, and the formats the Export step can write |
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

- `Project`, `Acquisition`, `Parallel`, `Probe` and `Reference` are always checked, and so are `Artifacts.Fill`, `NoiseBandHz` and `NoiseSeed` (the fill applies to the manual periods too), `Sorting.Quality` and `Behavior.DerivedEvents`. A step's section is otherwise checked only when that step is enabled, except that `Signals.LabelField` and `Signals.LineNames` are also checked when Behavior is on, because they name the trial line. `Transfer` and `AnalysisCopy` are checked when they are on.
- Severity `"error"` stops `run()`; `"warning"` does not. The `Step` column of the table names the section: `project`, `acquisition`, `parallel`, `probe`, `reference`, `behavior`, `artifacts`, `sorting`, `signals`, `spikes`, `export`, `analysis`, `transfer`, `analysiscopy`.
- Project: the root must exist (error); no output root, or `Selection = "list"` with no datasets, are warnings; the name pattern must parse (error), and a `TokenColumns` entry that is not in it is a warning; `NewDatasetTags` that are not valid tags, or more than 12, are warnings.
- Acquisition: `OpenEphys.Recordings` is `"concatenate"`, `"separate"` or `"single"`, `OpenEphys.RecordNode` is blank or digits, `OpenEphys.EventStream` is text, and `TDT.GainToMicrovolts` is `NaN` or positive (errors).
- Probe: `DefaultProbeFile` and each rule's probe file must exist, and `RuleSubjects` and `RuleProbes` need one entry each per rule (errors).
- Reference: `Mode` is `"none"`, `"car"` or `"cmr"`, and `0 <= BadLow < BadHigh` (errors). `"wcar"`, the adaptive weighted CAR, was removed: a config that still says it is an error that says so.
- Behavior: with the step on, no search folders is a warning, `MaxStartOffsetMin` must be positive, and `PairTrials` needs a `TrialLine`. Every derived event is checked whether or not the step is on: a valid, unique name that is neither `Trial` nor the trial line, a `Line`, `Combine` of `"all"` or `"any"`, and at least one condition that parses (errors); derived events without `PairTrials` are a warning.
- Artifacts: with detection on, `Method` must be known, `Threshold` and `CommonModeThreshold` positive and `MinChannels` at least 1 (errors); a `"microvolts"` or `"commonmode"` threshold below 50 µV is a warning, because a robust-SD multiplier read as microvolts sits inside the noise.
- Sorting: `Sorter` must be `"kilosort4"` or the name of a SpikeInterface sorter (an identifier), `PythonExe` is required, `MaxConcurrent` must be a whole number of at least 1, and each of `Devices` a torch device (`cpu`, `mps`, `cuda` or `cuda:N`); all are errors otherwise. With a SpikeInterface sorter, its `SIParams` must be blank or a JSON object (error), the Kilosort4 checks below do not apply, and any `Devices` are a warning (they are Kilosort4's). With Kilosort4, `KS4.nt` must be a positive odd integer and `KS4.shank_spacing` 0 or more (errors). Warnings: more `Devices` than `MaxConcurrent` (the extra devices stay idle), several `Devices` with blocking runs (only the first is used), `Devices` next to a `torch_device` in `KS4ExtraJSON` (`Devices` wins), and two or more background runs at once (`MaxConcurrent` ≥ 2) with no more than one device listed: they all go on one GPU (that device, else the `torch_device` of `KS4ExtraJSON`, else Kilosort4's first GPU) and together can run out of its memory. A single device of `cpu` raises no warning.
- Signals: the section must turn into `deriveSignals` options (`signalOptions`: a signal ticked, channel and notch lists that parse, valid bands and suffix), `MatVersion` is `"-v7.3"` or `"-v7"`, and with `LineNoise.Enabled` each `LineNoise` field must lie in its range (errors).
- Spikes: `ThresholdScope` is `"chunk"` or `"recording"`, `ArtifactMode` `"reject"`, `"erase"` or `"none"`, `Coincidence` `"remove"`, `"tag"` or `"none"` (with a positive `CoincidenceRadiusUm` and a `CoincidenceJitterMs` of 0 or more).
- Export: at least one format, and each must be one of `EphysPipelineConfig.ExportFormats`. The `nwb` format needs a Python (`Export.NWB.PythonExe`, else `Sorting.PythonExe`), a valid `NWB.Sex` (`F`, `M`, `U`, `O`), `NWB.Age` (an ISO 8601 duration such as `P90D`), `NWB.TimeZone` (an IANA name) and `NWB.SessionStartTime` (`yyyy-MM-dd HH:mm:ss`); it warns while `Species`, `Sex` or `Age` is not set, which nwbinspector reports.
- Analysis: `ConfigFile` is required, and (with `CheckPaths`) must be an analysis config that loads; its own `validate()` issues, its `Source` aside, come back as rows of step `analysis` (`Field` such as `Figures.unit_card.window`). Writing neither the figures nor the report is a warning.
- Transfer: with it on, a `Destination` that is a full path (a drive letter, or `\\server\share`) and is neither the project root nor inside the output root, and a `Method`, `When`, `IfExists` and `Verify` from their choices (errors); a destination that does not exist yet is a warning. It needs Windows. `AnalysisCopy` needs Windows too, and cannot be combined with a `Transfer` that moves the outputs.
- Cross-step rules:
  - when Export (`IncludeUnits`) or a sorted-unit figure of the Analysis step's config will read sorted units, `Project.NamePattern` must be able to label units (a `SubjectID` token plus `Date` and `Time` tokens with date/time formats);
  - sorting in the background cannot feed those consumers in the same run (unless `Sorting.DryRun` is on): set `Sorting.Execution = "blocking"` or run them afterwards.

## Choosing datasets

```matlab
cfg.Project.Selection = "list";
cfg.Project.Datasets  = ["SUBJ-ID-1255/SUBJ-ID-1255_260908_103949"
                         "SUBJ-ID-1255/SUBJ-ID-1255_260909_104123"];
```

Datasets are named by **key**: the folder relative to `Project.Root`, with forward slashes. `Selection = "all"` (the default) processes every dataset found under the root. `EphysProject.datasetKeys()` lists the keys of a scanned project.

`Project.Recursive` (default `true`) searches every sub-folder of the root for recordings. With `false` only the root itself and the folders directly in it can be recordings, so `Root/mouse1/sess1` is not found.

### Tags for new datasets

A dataset can carry up to 12 tags ([`TagSet`](API-TagSet) holds the rules). Two config fields tag datasets as they are found:

```matlab
cfg.Project.AutoTag       = true;
cfg.Project.NewDatasetTags = ["pilot" "2-shank"];   % given once, to each dataset found with no manifest yet
```

A scan (`EphysProject.refresh(NewTags=...)`, which `EphysPipeline` calls for you) gives these tags to each dataset whose first manifest it writes. Tags are metadata: no step reads them, and the [dataset browser](Dataset-Browser-Scripting) and the analysis app filter on them. To tag existing datasets from a script, see [Working with datasets](Working-with-Datasets#tags). Dataset variables (a probe depth, a dose) have no config field: they are recorded on each dataset ([Working with datasets](Working-with-Datasets#dataset-variables)).

## Reader options (`Acquisition`)

The `Acquisition` section holds the reader options. It is pushed to every dataset as `ReaderOptions`, and each reader reads its own sub-struct. Intan and universal-binary recordings need none; Open Ephys sessions use `Acquisition.OpenEphys`, TDT Synapse blocks `Acquisition.TDT`:

```matlab
cfg.Acquisition.OpenEphys.Recordings = "separate";   % one dataset per recording of a session
cfg.Acquisition.OpenEphys.RecordNode = "101";         % "" = the only node (the lowest id when several)
cfg.Acquisition.OpenEphys.Stream     = "";            % "" = the stream with the most headstage channels
cfg.Acquisition.OpenEphys.EventStream = "";           % "" = that stream's own TTL events; else the stream that has them
cfg.Project.NamePattern = OpenEphysReader.DefaultNamePattern;   % "{SubjectID}_{Date:yyyy-MM-dd}_{Time:HH-mm-ss}*"
```

`Recordings` decides what a dataset is when a session holds several recordings: `"concatenate"` (one dataset, recordings end to end), `"separate"` (one dataset per recording, each in a part folder the scan creates inside the session folder) or `"single"` (refused). Because the mode decides which folders are datasets, changing it needs a rescan. See [Custom recording formats](Custom-Recording-Formats#open-ephys-sessions).

```matlab
cfg.Acquisition.TDT.Stream           = "Wav1";  % "" = the stream with the most channels, then the highest rate
cfg.Acquisition.TDT.GainToMicrovolts = NaN;     % NaN = 1e6 for float streams (TDT stores volts); needed for integer streams
cfg.Project.NamePattern = TDTReader.DefaultNamePattern;   % "{SubjectID}-{Date:yyMMdd}-{Time:HHmmss}"
```

A TDT block folder (one `*.tsq`, or `*.sev` files without one) is a dataset; its epoc stores are its digital lines. See [Custom recording formats](Custom-Recording-Formats#tdt-synapse-blocks).

## Naming digital lines

Readers name digital lines natively (`DIGITAL-IN-04` on Intan, `TTL4` on Open Ephys). `Signals.LabelField` picks the default name (`"custom"`: Intan's custom names such as `InTrial`; `"native"`), and `Signals.LineNames` names individual lines:

```matlab
cfg.Signals.LineNames = ["TTL1=Trough" "TTL3=Stim" "TTL4=InTrial"];   % "native=name"
cfg.Behavior.TrialLine = "InTrial";                                    % uses the final name
```

`Behavior.TrialLine`, `Signals.InvertedLines` and every events output use the final names. `validate` checks the `native=name` form, that names are valid identifiers, and that no native line or name appears twice. The digital-events cache stores the native names, so renaming a line never re-reads a recording.

## Derived events

A derived event is a new digital line cut from an existing one: the intervals of a line in the trials that meet conditions on the trial parameters. Each is one entry of `Behavior.DerivedEvents`, a struct array (`EphysPipelineConfig.defaults("DerivedEvent")` is one empty entry):

```matlab
cfg.Behavior.DerivedEvents = [ ...
    struct('Name', "Shallow", 'Line', "Trial", 'Conditions', "Depth >= -6", 'Combine', "all", 'InDataset', false), ...
    struct('Name', "Mid", 'Line', "Stim", 'Conditions', ["Depth < -6" "Depth >= -10"], 'Combine', "all", 'InDataset', true)];
```

The behavior step makes them from the paired trials, so they need `Behavior.PairTrials`. Each reaches the behavior file, every export, the analysis app and the dataset browser as a line of its own name. The fields are in [`Behavior.DerivedEvents`](#behaviorderivedevents-derived-events) below; the Trials tab edits the same list ([Derived events](Trials-Tab#derived-events)).

## The common reference (`Reference`)

The `Reference` section sets one common reference for every step that reads the recording. It is subtracted once, sample by sample, as each step reads: artifact detection, the sorting `.bin` (Kilosort4's own `do_CAR`, or a SpikeInterface sorter's own reference, is then turned off, so the recording is never referenced twice), threshold spike detection, and the derived signals ticked for it (`Signals.LFP_Reference` false, `MUA_Reference` and `SPIKE_Reference` true by default: the reference would take out the LFP every channel shares).

```matlab
cfg.Reference.Mode    = "cmr";   % "none" (default) | "car" (mean) | "cmr" (median)
cfg.Reference.BadLow  = 0.3;     % channels whose noise floor is below 0.3 x the median ...
cfg.Reference.BadHigh = 2;       % ... or above 2 x are suggested to stay out of the reference
cfg.Signals.LFP_Reference = true;   % subtract it from the LFP too
```

With `Reference.Local` on, each dataset's local reference (a channel per shank or probe, kept in its manifest) is subtracted first, then the common reference over the locally referenced channels. The adaptive weighted CAR (`"wcar"`) was removed: a config saved with it loads with its `WCAR_*` fields dropped, and its `Mode` `"wcar"` must be changed to `"none"`, `"car"` or `"cmr"`. Outputs made with CAR, CMR or no reference stay current.

The reference is taken over every channel except a dataset's `ExcludeChannels`, its [bad channels](#leaving-out-bad-channels) in force and its `ReferenceExclude` (saved in the manifest as `reference_exclude`). A dataset whose list was never set takes the noise-floor suggestion (`ds.suggestReferenceExclude`) the first time a referenced read starts. The datasets carry the section in their `ArtifactConfig` (`Reference`, `ReferenceBadLow`, `ReferenceBadHigh`, `LocalReference`; `artifactConfig(cfg.Artifacts, cfg.Reference, cfg.ICA)`). See [Working with datasets](Working-with-Datasets#common-reference).

### Leaving out bad channels

```matlab
cfg.Artifacts.ExcludeBadChannels = true;
```

With it on, each dataset's bad channels (noise floor outside `Reference.BadLow` to `Reference.BadHigh` times the median) are left out of every step, as `ExcludeChannels` are: the common reference, artifact and spike detection, the sorter's channel map (they stay in the `.bin`) and the Signals step, so the exports hold none of them. A dataset whose list was never set takes the suggestion on its first read; the list is the dataset's `BadChannels`, kept in its manifest, and can be set by hand ([Working with datasets](Working-with-Datasets#bad-channels)).

## Copying the outputs elsewhere (`Transfer`)

The `Transfer` section is not a step: it copies, or moves, each dataset's outputs to `<Destination>/<dataset key>` in the background while the run goes on (Windows only).

```matlab
cfg.Transfer.Enabled     = true;
cfg.Transfer.Destination = "S:\ANALYSIS\EXTRACT";   % a full path
cfg.Transfer.When        = "step";                  % each output as soon as its step has written it; "run": when the run is over
cfg.Transfer.IfExists    = "version";               % an earlier copy stays: this run's go to <key>_v2
cfg.Transfer.Method      = "copy";                  % "move" removes the files here once copied and the run is over
cfg.Transfer.Verify      = "size";                  % "hash": SHA-256 of each file and its copy
```

How it works, and `OutputTransfer` on its own, is in [Running pipelines from scripts](Running-Pipelines-from-Scripts#copying-the-outputs-elsewhere).

## Turning a config into method options

The config also builds the name-value options its steps pass to `EphysDataset` methods. Generated standalone scripts and custom scripts use the same helpers:

| Static | Returns |
| --- | --- |
| `artifactConfig(cfg.Artifacts, cfg.Reference, cfg.ICA)` | the `ArtifactConfig` struct for a dataset: the detector and fill settings, `ExcludeBadChannels`, the common reference (`Mode`, `BadLow`, `BadHigh` as `Reference`, `ReferenceBadLow`, `ReferenceBadHigh`, and `Local` as `LocalReference`) and, with the ICA section, its ICA settings as `ICA` |
| `detectOptions(cfg.Spikes, cfg.Parallel)` | `detectSpikes` options, `ThresholdScope` and `Coincidence` among them (with the parallel options when a `Parallel` section is given) |
| `spikeChannels(cfg.Spikes, ds)` | the channel list for one dataset, less its bad channels |
| `signalOptions(cfg.Signals, ExcludeChannels=, BadChannels=, NumChannels=)` | `deriveSignals` options, with the manifest exclusions, the bad channels, the line names, `referenceSignals` (the ticked signals whose `<TYPE>_Reference` is on) and, with `LineNoise.Enabled`, `lineNoise` applied |
| `exportOptions(cfg.Export, "nwb")` | the options of `exportNWB`: the shared ones (`Signals`, `Units`, `UnitQuality`, `Events`, `Groups`, `Overwrite`), and `Trials`, `Inspect`, `PythonExe`, `CondaEnv` and `Metadata` (the rest of `Export.NWB`); the caller adds the dataset's probe |
| `parallelOptions(cfg.Parallel)` | `UseParallel` / `MaxWorkers` |
| `ks4Settings(cfg.Sorting)` | the Kilosort4 settings struct (blank and `Inf` fields left out, `KS4ExtraJSON` merged last) |
| `siParams(cfg.Sorting)`, `siParams(cfg.Sorting, sorter)` | a SpikeInterface sorter's parameters as JSON text (`Sorting.SIParams.<sorter>`, the config's `Sorter` by default; `""` = its defaults) |
| `trialConfig(cfg)` | the trial-pairing and line-naming settings for a dataset (`TrialLine`, `InvertedLines`, `LabelField`, `LineNames`, `DerivedEvents`, the derived-signal rates) |
| `outputSearchDirs(cfg)` | the Signals, Spikes and Export `OutputDir` settings that are not blank: where `pipe.outputsFor` also looks |

```matlab
ds.ArtifactConfig = EphysPipelineConfig.artifactConfig(cfg.Artifacts, cfg.Reference);   % the reference applies
ds.prepareBadChannels();                          % settle the bad channels first (with ExcludeBadChannels on)
[~, bad] = ds.excludedChannels();
opts = EphysPipelineConfig.signalOptions(cfg.Signals, ExcludeChannels=ds.ExcludeChannels, ...
    BadChannels=bad, NumChannels=ds.NumChannels);
if cfg.Signals.BlankArtifacts
    opts.artifactIntervals = ds.artifactIntervals();   % erased before any signal is derived
end
out  = ds.toMat(SignalOptions=opts, SeparateFiles=cfg.Signals.SeparateFiles);
```

## Kilosort4 parameters

Sorting runs Kilosort4 natively: `EphysDataset.runKilosort` writes the recording to a `.bin` (the common reference applied, the artifact periods erased as `Artifacts.Fill` says; in `Sorting.BinDir` when that is set) and runs Kilosort4 on it through `run_ks4.py`, in the Python of `Sorting.PythonExe` (with `CondaEnv`). That environment needs `kilosort`, `probeinterface` and `torch` ([Installation](Installation#4-miniconda-and-the-kilosort-environment)).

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

How the run keeps the reference single and labels the units: [SpikeInterface sorters](Sorting-Tab#spikeinterface-sorters) on the Sorting tab page and [`run_si.py`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/python-drivers.md#run_sipy).

## Drawing a config

`PipelineDiagram` draws a config as a standalone HTML page, the same pages as the app's [Diagram tab](Run-and-Flow-Tabs#diagram), without the app ([`PipelineDiagram`](API-PipelineDiagram)):

```matlab
cfg  = EphysPipelineConfig.load("pipeline.json");
html = PipelineDiagram.overview(cfg, []);    % the data flow: steps, the files they write and read
writelines(html, "pipeline_overview.html");
html = PipelineDiagram.detail(cfg, ds);      % every parameter, for dataset ds ([] for none)
html = PipelineDiagram.detail(cfg, [], Layout="steps", HideUnused=true);   % a tree per step; leave out what the config does not use
```

In both, disabled steps are faded and what the config leaves off is dashed (`HideUnused=true` leaves them out instead). Each returns a one-line summary as its second output.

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

Defaults as a new config holds them (`EphysPipelineConfig.defaults(section)` is the source of truth). `Name` (`"Untitled"`) and `Description` (`""`) are free text. The sections are `Project`, `Acquisition`, `Parallel`, `Probe`, `Reference`, `Behavior`, `Artifacts`, `Sorting`, `Signals`, `Spikes`, `Export`, `Analysis`, `Transfer` and `AnalysisCopy`; the steps are `probe`, `behavior`, `artifacts`, `sorting`, `signals`, `spikes`, `export` and `analysis`, in that order. `Sorting.KS4` is listed on the [Sorting tab](Sorting-Tab#all-kilosort4-parameters) page.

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
| `AutoTag` | `false` | a scan tags each dataset it finds for the first time (no manifest yet) |
| `NewDatasetTags` | `string.empty(1,0)` | the tags those datasets get (at most 12) |

### `Acquisition`

| Field | Default | Notes |
| --- | --- | --- |
| `OpenEphys.Recordings` | `"concatenate"` | "concatenate" \| "separate" \| "single": several recordings in one session |
| `OpenEphys.RecordNode` | `""` | Record Node id ("" = the only one; the lowest id when several) |
| `OpenEphys.Stream` | `""` | continuous stream ("" = the one with the most headstage channels) |
| `OpenEphys.EventStream` | `""` | the stream whose TTL events to use when they are on another stream than the continuous data (Neuropixels data often has them on an NI-DAQ stream), by folder or stream name; "" = the stream's own. Binary format only |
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
| `BadLow` | `0.3` | suggested out of the reference (and marked bad) below this x median noise |
| `BadHigh` | `2` | ... and above this |
| `Local` | `false` | subtract each dataset's local reference (a channel per shank or probe, its manifest) before `Mode` |
| `LocalAutoAssign` | `false` | a dataset without a local reference takes its probe's default (on Scan, and as a run starts) |
| `LocalDefaultProbes` | `[]` | the probe files that have a default local reference (matched by file name) |
| `LocalDefaultMaps` | `[]` | each one's map, on the probe's channels: `"17: 1-16; 40: 33-48"` |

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
| `DerivedEvents` | none | new lines cut from a line by trial conditions: a struct array of the entries below |

### `Behavior.DerivedEvents` (derived events)

One entry per new line; `EphysPipelineConfig.defaults("DerivedEvent")` holds these defaults.

| Field | Default | Notes |
| --- | --- | --- |
| `Name` | `""` | the new line's name: a valid identifier that is not a line yet |
| `Line` | `"Trial"` | the line whose intervals are taken ("Trial" = the trial line); an earlier derived event counts too |
| `Conditions` | `string.empty(1,0)` | logical expressions over the trial columns, e.g. "Depth >= -6" (the analysis module's trial-filter language, never `eval`) |
| `Combine` | `"all"` | "all": every condition holds; "any": at least one |
| `InDataset` | `false` | also in the extract's events and as a trials column of the behavior file |

### `Artifacts`

| Field | Default | Notes |
| --- | --- | --- |
| `Enabled` | `false` | automatic detection (manual periods always apply) |
| `ExcludeBadChannels` | `false` | leave each dataset's bad channels (Reference.BadLow / BadHigh) out of every step |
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
| `CommonModeUnreferenced` | `true` | under a common reference, also flag the samples where the unreferenced recording's mean across the channels exceeds `CommonModeThreshold` (the reference removes a broad artifact only from the signals that take it) |
| `CommonModeThreshold` | `1500` | µV: that test's threshold |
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
| `SkipExisting` | `true` | skip datasets that already have results (a re-sort takes hours and sets the curation aside); off to sort again |
| `BinDir` | `""` | folder the sorting .bin is written to, apart from the other outputs; "" = each dataset's output folder |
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
| `OverwriteStale` | `false` | with `Overwrite` off, still write again a file made with other options than these (the plan says `exists: stale`); scripts and config files only |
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
| `LineNoise.Enabled` | `false` | remove mains interference from the amplifier data before the reference, so from every signal ([`removeLineNoise`](API-Functions#removelinenoise); the artifact periods are left out of its fits; reported in the extract's `info.lineNoise`) |
| `LineNoise.Hz` | `60` | the line frequency (50 in Europe) |
| `LineNoise.Harmonics` | `1:3` | 1 = `Hz` itself |
| `LineNoise.WindowSec` | `2` | the fit window |
| `LineNoise.MaxDeviationHz` | `0.25` | how far the line may be from `Hz` |
| `LineNoise.Tracking` | `"window"` | "window" (a frequency per window) \| "global" (one for the whole recording) \| "fixed" (`Hz` exactly) |
| `LineNoise.SmoothWindows` | `5` | odd: running median of the window frequencies |
| `LineNoise.PerChannel` | `false` | one frequency for all channels; true: each channel's own |
| `LineNoise.Gate` | `"soft"` | "soft" \| "hard" \| "none" |
| `LineNoise.MinSNR` | `6` | dB: the "hard" gate's threshold |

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
| `Align` | `"auto"` | the sample a spike is timed and cut at: "auto" (the extremum `Polarity` looks for) \| "trough" \| "peak" \| "extremum" \| "none" (the threshold crossing) |
| `AlignWindowMs` | `1` |  |
| `MinPeriodMs` | `1` |  |
| `MaxAmplitudeUV` | `Inf` |  |
| `Coincidence` | `"remove"` | one spike seen on neighboring sites: "remove" the copies (keep the largest) \| "tag" them \| "none" |
| `CoincidenceRadiusUm` | `50` | sites this close on the dataset's probe are neighbors |
| `CoincidenceJitterMs` | `0.5` | troughs this close in time are one spike |
| `Waveforms` | `false` |  |
| `WindowMs` | `[-0.5 1.5]` |  |
| `WaveformSource` | `"filtered"` |  |
| `EdgeHandling` | `"nan"` |  |
| `Channels` | `"all"` | "all" \| "excludeManifest" \| "list" |
| `ChannelList` | `""` |  |
| `ArtifactMode` | `"erase"` | artifact periods: "erase" them before detection \| "reject" the events in them \| "none" |
| `MaxChunkSamples` | `NaN` |  |
| `EdgePadMs` | `NaN` |  |
| `OutputDir` | `""` |  |
| `Suffix` | `"_spikes"` |  |
| `MatVersion` | `"-v7.3"` |  |
| `Overwrite` | `false` |  |
| `OverwriteStale` | `false` | as for Signals |

### `Export`

The Export step writes one NWB 2 file per dataset, `<Name>.nwb`, through Python (pynwb, checked by nwbinspector); see the [Export tab](Export-Tab#export) and [File formats](File-Formats#nwb-export-ephysdatasetexportnwb-the-export-step). Data for Chronux, FieldTrip, kCSD-python and the trial-aligned (epoch) forms comes from the [dataset browser](Dataset-Browser-Scripting), not from this step.

| Field | Default | Notes |
| --- | --- | --- |
| `Enabled` | `false` |  |
| `Formats` | `string.empty(1,0)` | a subset of `EphysPipelineConfig.ExportFormats`, which is `"nwb"` |
| `Signals` | `string.empty(1,0)` | [] = every signal in the extract |
| `IncludeUnits` | `true` | the sorted units |
| `UnitQuality` | `true` | the units carry their quality metrics (EphysDataset.unitQuality) |
| `IncludeEvents` | `true` | the digital-input events |
| `Groups` | `["good" "mua"]` | which sorted-unit groups |
| `NWB` | struct (see below) | metadata and the Python that writes the file |
| `OutputDir` | `""` |  |
| `Overwrite` | `false` |  |
| `OverwriteStale` | `false` | as for Signals |

### `Analysis`

The step runs an analysis config over the pipeline's selected datasets; the analysis config's own `Source` is not used, and where the figures and the report go is its `Export` / `Report` sections ([Analysis tab](Analysis-Tab)).

| Field | Default | Notes |
| --- | --- | --- |
| `Enabled` | `false` |  |
| `ConfigFile` | `""` | the analysis config (.json), read when the step runs |
| `Figures` | `true` | write the figure files |
| `Report` | `true` | write the report |

### `Transfer`

Not a step: it follows the steps ([above](#copying-the-outputs-elsewhere-transfer)).

| Field | Default | Notes |
| --- | --- | --- |
| `Enabled` | `false` |  |
| `Destination` | `""` | the folder the dataset folders go in (a full path) |
| `Method` | `"copy"` | "copy" \| "move": copy, then remove the copied files here once the run is over |
| `When` | `"step"` | "step": each output once its step has written it \| "run": every output once the run is over |
| `IfExists` | `"version"` | the dataset's folder is there: "version" (a new &lt;key&gt;_v2, _v3, ...) \| "overwrite" \| "skip" (files already there are kept) |
| `Verify` | `"size"` | "size" (and time) \| "hash" (SHA-256 of each file and its copy) |

### `AnalysisCopy`

| Field | Default | Notes |
| --- | --- | --- |
| `Enabled` | `false` | once a Run in the pipeline app has made the files, copy the ones the analysis app reads; what is copied and where is the app's copy window's last settings, not the config's. The app acts on it; `EphysPipeline.run` does not |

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
