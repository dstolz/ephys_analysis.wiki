`EphysPipelineConfig` is the settings object every entry point shares: the GUI edits one, `EphysPipeline` runs one, and generated scripts load one. It is a **value** class with one struct property per section, and it round-trips through JSON exactly.

Task-oriented coverage, including the full field reference, is on [Pipeline configs](Pipeline-Configs). This page is the class reference.

**Source:** [`pipeline/@EphysPipelineConfig/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline/%40EphysPipelineConfig)

<!-- toc -->
**Contents**

- [Value semantics](#value-semantics)
- [Sections and steps](#sections-and-steps)
- [Sections without a step](#sections-without-a-step)
- [Step settings worth knowing](#step-settings-worth-knowing)
- [Normalization](#normalization)
- [JSON](#json)
- [Validation](#validation)
- [Option builders](#option-builders)
- [Kilosort4 parameters](#kilosort4-parameters)
- [Dataset selection and names](#dataset-selection-and-names)
- [Error identifiers](#error-identifiers)
- [Reference](#reference)

<!-- /toc -->

## Value semantics

Every assignment returns a new object; nothing is shared by reference.

```matlab
cfg = EphysPipelineConfig();          % defaults
cfg = EphysPipelineConfig(s);         % from a struct (same as fromStruct)
cfg.Signals.LFP_Fs = 500;             % assigning a field re-normalizes the whole section
cfg = cfg.save(file);                 % keep the result: it carries the new File
```

## Sections and steps

| Constant | Value |
| --- | --- |
| `Schema` | `"ephys-pipeline-config"` |
| `Version` | `1` |
| `Sections` | `Project`, `Acquisition`, `Parallel`, `Probe`, `Reference`, `Behavior`, `Artifacts`, `Sorting`, `Signals`, `Spikes`, `Export`, `Analysis`, `Transfer`, `AnalysisCopy` |
| `StepNames` | `probe`, `behavior`, `artifacts`, `sorting`, `signals`, `spikes`, `export`, `analysis` — the execution order |
| `StepSections` | the section that holds each step's settings, index-aligned with `StepNames` |
| `ExportFormats` | the export formats the Export step can write, each by an `EphysDataset.export<Format>` method: `"nwb"` (NWB 2). The analysis-toolbox inputs (Chronux, FieldTrip, kCSD, ...) and the event-organized epochs are made by the [dataset browser](API-DatasetBrowser), not by the pipeline; `validate` checks `Export.Formats` against it |
| `KS4ProbeParams` | the Kilosort4 parameters that depend on the probe layout |
| `KS4ParamsSuffix`, `KS4ParamsSchema` | `".ks4.json"`, `"ephys-ks4-params/1"` |
| `ChanMapSidecarSuffix` | `".chanmap.json"`: the channel-map chain a probe map exported by `ChannelMapperApp` came from |

`stepSection(step)` and `stepEnabled(step)` pair a step with its section by index; a section without an `Enabled` field (only `Probe`) counts as always on, which is why `enabledSteps()` always includes `probe`. `Project`, `Acquisition`, `Parallel`, `Reference`, `Transfer` and `AnalysisCopy` are not steps.

## Sections without a step

- `Project.Recursive` (default `true`) searches every sub-folder of `Root` for recordings; `false` looks only at `Root` and the folders directly in it. It is passed to [`EphysProject`](API-EphysProject) as `Recursive`. `Project.AutoTag` (default `false`) gives each dataset a scan finds for the first time (no manifest yet) the [tags](API-TagSet) in `Project.NewDatasetTags` (`EphysProject.refresh(NewTags=)`). `Project.SaveScript` (default `true`) makes each run save its standalone script as `<Root>/pipeline_<name>.m` ([`EphysPipeline.writeScript`](API-EphysPipeline#provenance-run-records-and-the-saved-script)).
- `Acquisition` holds the reader options, one sub-struct per reader: `OpenEphys` (`Recordings` `"concatenate"` / `"separate"` / `"single"`, `RecordNode`, `Stream`) and `TDT` (`Stream`, `GainToMicrovolts`), see [API: Readers](API-Readers#reader-options). The whole section is passed as `ReaderOptions` to the project and every dataset. A changed `Acquisition` section can change which folders are recordings, so rescan the project after changing it.
- `Reference` is the common reference every step that reads the recording subtracts once: `Mode` (`"none"`, `"car"` or `"cmr"`), `Local` (each dataset's local reference first), `BadLow` / `BadHigh` (0.3 and 2: the noise band, as a multiple of the median, outside which a channel is suggested to stay out of it). It reaches the datasets through `artifactConfig(A, R)` as `Reference`, `ReferenceBadLow`, `ReferenceBadHigh`, `LocalReference`; see [The common reference](Pipeline-Configs#the-common-reference-reference).

## Step settings worth knowing

- `Probe.AutoAssign` with `Probe.RuleSubjects` / `Probe.RuleProbes` (probe rules: subject patterns with `*` and `?`, the first match wins) assigns a probe to datasets without one, on Scan and in the probe check; `Probe.DefaultProbeFile` is used for the rest and assigned only with `WriteDefaultToManifest`.
- `Behavior.Search` (default `true`): off, no folder is searched and only the sessions already associated are paired and written. `Behavior.AutoApprove` (default `false`) approves a trial pairing whose trial and interval counts match without cuts; anything else still needs review on the [Trials tab](Trials-Tab#auto-approval).
- Sorting is Kilosort4, run on a `.bin` the Sorting step writes (`EphysDataset.runKilosort`). `Sorting.MaxConcurrent` and `Sorting.Devices` decide how many background runs go at once and on which GPUs; `Sorting.Quality` holds the good-unit criteria on the units' quality metrics (`unitQualityCriteria`) that the Review tab and the QC report apply.
- `Signals.LabelField` is `"custom"` or `"native"` (which channel, aux and digital-line names to use) and `Signals.LineNames` renames digital lines (`"native=name"`, e.g. `"TTL4=InTrial"`). With `InvertedLines` they also name the lines the trial pairing uses. `Signals.LFP_Reference` / `MUA_Reference` / `SPIKE_Reference` (`false` / `true` / `true`) pick the signals the common reference is subtracted from, and `Signals.BlankArtifacts` (`true`) erases the artifact periods before any signal is derived.
- `Spikes.ArtifactMode` is `"reject"` (default: drop the events inside the artifact periods), `"erase"` (erase the periods before detection) or `"none"`; `Spikes.ThresholdScope` is `"chunk"` (default: each chunk's noise) or `"recording"` (each channel's noise over the whole recording, from a first pass). The Spikes step writes threshold detections only; sorted units stay in the sorting folder.
- `Export.UnitQuality` (default `true`) makes the exported units carry their quality metrics. `Export.NWB` holds the `"nwb"` format's metadata and the Python that writes it (`""` = the Sorting step's).
- `Analysis` runs an [analysis config](API-EphysAnalysisConfig) (`ConfigFile`, as the [analysis app](API-EphysFigGenApp) saved it, read when the step runs) over the selected datasets and writes its figure files (`Figures`) and report (`Report`).
- `Transfer` copies or moves each dataset's outputs to another folder while a run goes (`Destination`, `Method`, `When`, `IfExists`, `Verify`; an [`OutputTransfer`](API-OutputTransfer)). `AnalysisCopy.Enabled` only asks the pipeline app to copy the files the [analysis app](API-EphysFigGenApp) reads after a run.

## Normalization

Each section has a normalizing setter, so any assigned value is coerced to the type and shape of its default:

- missing fields are filled from `defaults(section)`;
- `"Inf"` / `"NaN"` strings become numbers, a one-element list read from JSON becomes a string array again;
- **unknown fields are dropped silently** by the setters. Only `load` reports them, in `LoadWarnings` (warning `EphysPipelineConfig:LoadWarnings`);
- a value that cannot be coerced raises `EphysPipelineConfig:BadValue`.

`defaults(section)` is the single source of truth for field names and defaults; an unknown section name raises `EphysPipelineConfig:BadSection`.

## JSON

`save(file)` writes pretty-printed JSON through `writeJsonFile` with non-finite values as strings; `load(file)` reads it back. Any `schema` other than `"ephys-pipeline-config"`, or any `version` other than `1` (older, newer or missing), raises `EphysPipelineConfig:BadSchema`. `File` and `LoadWarnings` are transient and never written.

## Validation

```matlab
issues = cfg.validate();                  % table: Step, Field, Severity, Message
issues = cfg.validate(CheckPaths=false);  % skip existence checks (what the GUI's tab coloring uses)
```

- `Project`, `Acquisition`, `Parallel`, `Probe` and `Reference` (and `Sorting.Quality`) are always checked; a step's section only when it is enabled. `Signals.LabelField` and `Signals.LineNames` are also checked when only the Behavior step is enabled, since they name the trial line.
- `Severity` is `"error"` (stops `run`) or `"warning"`.
- `Step` is a step name or `"project"` / `"acquisition"` / `"parallel"` / `"reference"` / `"transfer"` / `"analysiscopy"`; the GUI colors each tab from it.
- Section checks include: `Acquisition.TDT.GainToMicrovolts` `NaN` or positive; every probe rule with both a pattern and an existing probe file; `Reference.Mode` one of the four and `0 <= BadLow < BadHigh`; `Spikes.ThresholdScope` and `Spikes.ArtifactMode` from their lists; for `"nwb"`, its Python, `Sex`, `Age` (ISO 8601), `TimeZone` and `SessionStartTime` (a warning when species, sex or age is not set).
- Background sorting runs two or more at once (`Sorting.MaxConcurrent` ≥ 2) with no more than one device listed warn: they all go on one GPU and can run out of its memory. More devices than `MaxConcurrent`, several devices with blocking runs and `Devices` next to a `torch_device` in `KS4ExtraJSON` warn too.
- Cross-step rules:
  - when Export (`IncludeUnits`) or a figure of the Analysis step's config will read sorted units, `Project.NamePattern` must be able to label units;
  - background sorting cannot feed those steps in the same run, **unless `Sorting.DryRun` is on**, in which case the rule does not apply.

## Option builders

Statics that turn a section into the name-value options a method takes. The pipeline and the generated standalone scripts both use them, so a script cannot drift from a run.

| Static | Returns |
| --- | --- |
| `artifactConfig(A, R)` | the `ArtifactConfig` struct for `EphysDataset`, from an `Artifacts` and a `Reference` section (both required) |
| `artifactHandling(cfg)` | how each step treats the artifact periods (`sorting`, `spikes`, `signals`: which periods and the treatment), for the dataset manifest |
| `detectOptions(K)`, `detectOptions(K, P)` | `detectSpikes` options (`Threshold`, `MaxChunkSamples`, `EdgePadMs` left out when `NaN`, `ThresholdScope` when not `"chunk"`); with a `Parallel` section, `UseParallel` / `MaxWorkers` too |
| `parallelOptions(P)` | `UseParallel` / `MaxWorkers` (`MaxWorkers` omitted when `NaN`) |
| `spikeChannels(K, ds)` | the channel list for one dataset (`"all"`, `"excludeManifest"`, `"list"`) |
| `signalOptions(S, ExcludeChannels=, NumChannels=)` | `deriveSignals` options with the manifest exclusions applied (`"none"`, `"drop"`, `"interpolate"`). Errors are `EphysPipelineConfig:Signals*` |
| `exportOptions(E, fmt)` | the options of the NWB exporter (`fmt` is `"nwb"`, the default): `UnitQuality`, `Events`, `Groups`, `Overwrite` and `Signals` / `Units` from the Export section, plus `Trials`, `Inspect`, `PythonExe`, `CondaEnv` and `Metadata` (the rest of `Export.NWB`) |
| `ks4Settings(S)` | `[ks4, errMsg]`: the Kilosort4 settings struct, blank and `Inf` fields left out, `KS4ExtraJSON` merged last |
| `trialConfig(cfg)` | the trial-pairing settings pushed onto a dataset, including `Signals.LabelField` / `LineNames` / `InvertedLines` |
| `parseTokenColumns(txt)` | the token names shown as table columns |

List text is parsed by `parseOrderedList(txt, what)` and `parseFreqList(txt, what)`, which keep order and repeats and raise `EphysPipelineConfig:SignalsIndexList` / `:SignalsFreqList` naming the field. `numberText(v)` writes a number as the shortest text that reads back as the same double (`"120000"`, `"0.1953125"`; `"Inf"`, `"NaN"`); the GUI writes the numbers in its text fields with it.

## Kilosort4 parameters

`kilosortParamSpec()` describes every exposed parameter: `name` (the Kilosort4 key), `label`, `group`, `kind` (`int`, `float`, `bool`, `floatinf`, `nullable`, `vector`), `default` and `tip`. Everything else follows from it: the config field, the GUI control, and how a value is written into the settings. `ks4ParamText` / `ks4ParamFromText` convert between a typed value and the text a field shows; `ks4ParamText` writes numbers with `numberText`, so a value round-trips exactly.

Per-probe parameter files:

| Static | Does |
| --- | --- |
| `ks4ParamsFile(probeFile)` | the path `<folder>/<probe>.ks4.json` |
| `writeKS4Params(probeFile, values, Description=, Reasons=, Overwrite=)` | writes one. Errors `:ParamsExist`, `:BadParams` |
| `[S, report] = ks4ForProbe(S, probeFile)` | sets the parameters the file lists on a `Sorting` section. `report` has `File`, `Description`, `Changes` (old, new, changed, reason per parameter) and `Notes` (where `KS4ExtraJSON` overrides one). Errors `:NoProbeParams`, `:BadParams`, `:BadValue` |
| `[values, report] = ks4ProbeDefaults(probe, ExcludeChannels=)` | derives good values from a probe map or struct. `report` has `Probe`, `Summary`, `Geometry`, `Reasons` and `Notes`. Errors `:BadProbe`, `:ProbeEmpty` |

The rules `ks4ProbeDefaults` applies are tabulated on the [Sorting tab](Sorting-Tab#optimize-for-probe) page; `shank_spacing` and `whitening_range` are on [Kilosort4 notes](Kilosort4-Notes).

## Dataset selection and names

- `Project.Selection` is `"all"` or `"list"`; `Project.Datasets` holds **root-relative keys** with forward slashes. `datasetKey(root, folder)` builds one.
- `Project.NamePattern` is applied by [`parseNameTokens`](API-Functions#parsenametokens); it also labels sorted units. `validate` reports an invalid pattern as an error, and a `TokenColumns` entry that is not a token as a warning.

## Error identifiers

| Identifier | Raised when |
| --- | --- |
| `EphysPipelineConfig:BadSchema` | a file's schema or version is not this one |
| `EphysPipelineConfig:BadSection`, `:BadStep` | an unknown section or step name |
| `EphysPipelineConfig:BadValue` | a section value cannot be coerced to its default's type or shape |
| `EphysPipelineConfig:Signals*` | a `Signals` setting cannot be turned into options (`NoSignals`, `BadList`, `AutoBadNeedsLFP`, `BadThreshold`, `LFPNyquist`, `LFPNotch`, `Band`, `IndexList`, `FreqList`, `BadSuffix`, `ExcludeHandling`) |
| `EphysPipelineConfig:NoProbeParams`, `:BadParams`, `:ParamsExist`, `:BadProbe`, `:ProbeEmpty` | probe parameter files |
| warning `EphysPipelineConfig:LoadWarnings` | a loaded file had unknown fields |

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [pipeline/@EphysPipelineConfig/EphysPipelineConfig.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineConfig/EphysPipelineConfig.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Name` | `(1,1) string` = `"Untitled"` |  |  |
| `Description` | `(1,1) string` = `""` |  |  |
| `Project` | `struct` = `EphysPipelineConfig.defaults("Project")` |  |  |
| `Acquisition` | `struct` = `EphysPipelineConfig.defaults("Acquisition")` |  |  |
| `Parallel` | `struct` = `EphysPipelineConfig.defaults("Parallel")` |  |  |
| `Probe` | `struct` = `EphysPipelineConfig.defaults("Probe")` |  |  |
| `Reference` | `struct` = `EphysPipelineConfig.defaults("Reference")` |  |  |
| `ICA` | `struct` = `EphysPipelineConfig.defaults("ICA")` |  |  |
| `Behavior` | `struct` = `EphysPipelineConfig.defaults("Behavior")` |  |  |
| `Artifacts` | `struct` = `EphysPipelineConfig.defaults("Artifacts")` |  |  |
| `Sorting` | `struct` = `EphysPipelineConfig.defaults("Sorting")` |  |  |
| `Signals` | `struct` = `EphysPipelineConfig.defaults("Signals")` |  |  |
| `Spikes` | `struct` = `EphysPipelineConfig.defaults("Spikes")` |  |  |
| `Export` | `struct` = `EphysPipelineConfig.defaults("Export")` |  |  |
| `Analysis` | `struct` = `EphysPipelineConfig.defaults("Analysis")` |  |  |
| `Transfer` | `struct` = `EphysPipelineConfig.defaults("Transfer")` |  |  |
| `AnalysisCopy` | `struct` = `EphysPipelineConfig.defaults("AnalysisCopy")` |  |  |
| `File` | `(1,1) string` = `""` | Transient | where it was loaded from / saved to |
| `LoadWarnings` | `(1,:) string` = `string.empty(1,0)` | Transient |  |
| `Schema` | = `"ephys-pipeline-config"` | Constant |  |
| `Version` | = `1` | Constant |  |
| `Sections` | = `["Project" "Acquisition" "Parallel" "Probe" "Reference" "ICA" "Behavior" "Artifacts" "Sorting" "Signals" "Spikes" "Expor …` | Constant |  |
| `StepNames` | = `["probe" "behavior" "artifacts" "sorting" "signals" "spikes" "export" "analysis"]` | Constant | Execution order of the steps (Project, Acquisition, Parallel, Reference, ICA, Transfer and AnalysisCopy are not steps; |
| `StepSections` | = `["Probe" "Behavior" "Artifacts" "Sorting" "Signals" "Spikes" "Export" "Analysis"]` | Constant | Section that holds each step's settings. |
| `ExportFormats` | = `"nwb"` | Constant | Export formats the Export step can write. |
| `KS4ProbeParams` | = `["nblocks" "dmin" "dminx" "nearest_chans" "nearest_templates" "min_template_size" "x_centers"]` | Constant | Kilosort4 parameters that depend on the probe layout: what ks4ProbeDefaults derives and what a probe's parameter file holds when it is created from the Sorting tab. |
| `KS4ParamsSuffix` | = `".ks4.json"` | Constant | A probe map &lt;name&gt;.json keeps its Kilosort4 parameters in &lt;name&gt;.ks4.json. |
| `KS4ParamsSchema` | = `"ephys-ks4-params/1"` | Constant |  |
| `ChanMapSidecarSuffix` | = `".chanmap.json"` | Constant | ... and, when ChannelMapperApp wrote it, the chain it came from in &lt;name&gt;.chanmap.json (ChannelMap.exportKS4). |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = EphysPipelineConfig(s)`](#ephyspipelineconfigephyspipelineconfig) | Everything a pipeline run needs, in one value. |

#### Public methods

| Method | Description |
| --- | --- |
| [`names = enabledSteps(obj)`](#ephyspipelineconfigenabledsteps) |  |
| [`tf = isequalConfig(obj, other)`](#ephyspipelineconfigisequalconfig) | True when two configs hold the same values (NaN == NaN). |
| [`tf = isStep(~, name)`](#ephyspipelineconfigisstep) |  |
| [`obj = save(obj, file)`](#ephyspipelineconfigsave) | Write the config as pretty JSON (atomic; Inf/NaN as strings). |
| [`tf = stepEnabled(obj, step)`](#ephyspipelineconfigstepenabled) | Whether a step runs (probe is always on). |
| [`s = stepSection(obj, step)`](#ephyspipelineconfigstepsection) | The settings struct of a step ("sorting" -&gt; Sorting). |
| [`s = toStruct(obj)`](#ephyspipelineconfigtostruct) | Plain struct (schema, version, name, description, sections). |
| [`issues = validate(obj, opts)`](#ephyspipelineconfigvalidate) | Check the config for problems, enabled steps only. |

#### Static methods

| Method | Description |
| --- | --- |
| [`S = analysisSource(cfg, keys)`](#ephyspipelineconfiganalysissource) | An analysis config's Source over this pipeline's project. |
| [`cfg = artifactConfig(a, r, i)`](#ephyspipelineconfigartifactconfig) | The Artifacts, Reference and ICA sections as an EphysDataset.ArtifactConfig. |
| [`h = artifactHandling(cfg)`](#ephyspipelineconfigartifacthandling) | How each step treats the artifact periods, for the manifest. |
| [`key = datasetKey(root, folder)`](#ephyspipelineconfigdatasetkey) | Root-relative key used in Project.Datasets (see EphysProject.relativeKey). |
| [`s = defaults(section)`](#ephyspipelineconfigdefaults) | Default settings of one config section (schema v1). |
| [`d = detectOptions(sp, par)`](#ephyspipelineconfigdetectoptions) | The Spikes section as spikesToMat DetectOptions. |
| [`o = exportOptions(e, fmt)`](#ephyspipelineconfigexportoptions) | Name-value struct for the export&lt;Format&gt; method of FMT. |
| [`obj = fromStruct(s)`](#ephyspipelineconfigfromstruct) | Build a config from a struct (e.g. decoded JSON). |
| [`spec = kilosortParamSpec()`](#ephyspipelineconfigkilosortparamspec) | Definition of the Kilosort4 settings the pipeline exposes. |
| [`[sorting, report] = ks4ForProbe(sorting, probeFile)`](#ephyspipelineconfigks4forprobe) | Load a probe's Kilosort4 parameter file into a Sorting section. |
| [`[value, ok] = ks4ParamFromText(kind, txt)`](#ephyspipelineconfigks4paramfromtext) | Edit-field text -&gt; typed KS4 value ([] / Inf / row). |
| [`file = ks4ParamsFile(probeFile)`](#ephyspipelineconfigks4paramsfile) | The Kilosort4 parameter file that belongs to a probe map. |
| [`txt = ks4ParamText(kind, value)`](#ephyspipelineconfigks4paramtext) | Typed KS4 value -&gt; text for an edit field. |
| [`[values, report] = ks4ProbeDefaults(probe, opts)`](#ephyspipelineconfigks4probedefaults) | Good defaults for the probe-dependent Kilosort4 parameters. |
| [`[ks4, errMsg] = ks4Settings(sorting)`](#ephyspipelineconfigks4settings) | Kilosort4 settings struct from the Sorting section. |
| [`obj = load(file)`](#ephyspipelineconfigload) | Read a config JSON; errors on a wrong schema or version. |
| [`[acfg, msg] = loadAnalysisConfig(file)`](#ephyspipelineconfigloadanalysisconfig) | The Analysis step's EphysAnalysisConfig, or why there is none. |
| [`[s, unknown] = normalizeSection(section, in)`](#ephyspipelineconfignormalizesection) | Coerce a section struct to the type/shape of its defaults. |
| [`t = numberText(v)`](#ephyspipelineconfignumbertext) | A number as the shortest text that reads back as that number. |
| [`dirs = outputSearchDirs(cfg)`](#ephyspipelineconfigoutputsearchdirs) | The step output folders set apart from the datasets' own. |
| [`p = parallelOptions(par)`](#ephyspipelineconfigparalleloptions) | The Parallel section as UseParallel / MaxWorkers options. |
| [`v = parseFreqList(txt, what)`](#ephyspipelineconfigparsefreqlist) | "60, 120 180" -&gt; [60 120 180]. Positive finite numbers only; |
| [`v = parseOrderedList(txt, what)`](#ephyspipelineconfigparseorderedlist) | "1-4, 8, 12-10" -&gt; [1 2 3 4 8 12 11 10]. |
| [`names = parseTokenColumns(txt)`](#ephyspipelineconfigparsetokencolumns) | Project.TokenColumns list text -&gt; string row of token names. |
| [`s = signalOptions(cfg, opts)`](#ephyspipelineconfigsignaloptions) | Signals section -&gt; EphysDataset.deriveSignals / toMat options. |
| [`txt = siParams(sorting, sorter)`](#ephyspipelineconfigsiparams) | A SpikeInterface sorter's parameters as JSON text. |
| [`ch = spikeChannels(sp, ds)`](#ephyspipelineconfigspikechannels) | 1-based channels to detect on for dataset DS. |
| [`tc = trialConfig(cfg)`](#ephyspipelineconfigtrialconfig) | EphysDataset.TrialConfig from the Behavior section |
| [`validateSuffix(sfx)`](#ephyspipelineconfigvalidatesuffix) | Error (EphysPipelineConfig:SignalsBadSuffix) on file-name characters. |
| [`file = writeKS4Params(probeFile, values, opts)`](#ephyspipelineconfigwriteks4params) | Save Kilosort4 parameters as a probe's parameter file. |

#### Method details

##### EphysPipelineConfig.EphysPipelineConfig

```matlab
obj = EphysPipelineConfig(s)
```

Everything a pipeline run needs, in one value.

Source: [pipeline/@EphysPipelineConfig/EphysPipelineConfig.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineConfig/EphysPipelineConfig.m)

<details><summary>Help text</summary>

```text
  A config holds the parameters of every pipeline step, which steps are
  enabled, the project root / output root and the dataset selection. It
  has no GUI dependency: the app edits one, EphysPipeline runs one, and
  generated scripts load one. It round-trips through JSON exactly
  (Inf / NaN / empty values included).

  Sections (one struct property each; see defaults(section))
    Project    Root, OutputRoot, Selection "all"|"list", Datasets (keys),
               NamePattern (dataset-name tokens, see parseNameTokens),
               TokenColumns (tokens shown as dataset-table columns),
               SaveScript (each run saves its standalone script in
               Root, see EphysPipeline.writeScript)
    Acquisition  reader options: OpenEphys.Recordings ("concatenate" |
               "separate" | "single"), OpenEphys.RecordNode,
               OpenEphys.Stream, OpenEphys.EventStream (the stream whose
               TTL events to use when they are on another stream than
               the continuous data; see OpenEphysReader); TDT.Stream,
               TDT.GainToMicrovolts (see TDTReader)
    Parallel   Enabled, MaxWorkers (NaN = automatic): run the chunks of
               the artifacts and spike-detection steps on a process pool
    Probe      DefaultProbeFile, WriteDefaultToManifest, AutoAssign +
               RuleSubjects / RuleProbes (probe rules by subject pattern)
    Reference  Mode ("none" | "car" | "cmr": the common reference every
               step subtracts once from its read of the recording:
               artifact detection, the sorting .bin, spike detection,
               the signals of Signals.<TYPE>_Reference), BadLow /
               BadHigh (the noise bounds that suggest channels to leave
               out of it); carried onto the datasets' ArtifactConfig.
               Local (each dataset's local reference first),
               LocalAutoAssign + LocalDefaultProbes / LocalDefaultMaps
               (a probe's default local reference, "17: 1-16; 40:
               33-48" on the probe's channels, taken by each dataset on
               it without a map of its own: on Scan, as a run starts)
    ICA        Enabled, Method ("picard" | "rica"), NumComponents,
               FitHighpassHz / FitSegmentSec / FitSamples (the sample
               the model is fitted on), Tolerance (the fit's
               convergence threshold; NaN = the method's own),
               MaxIterations (the fit's iteration limit; NaN = the
               method's own),
               Device ("cpu" | "gpu": where Picard's fit runs),
               Selection ("manual" | "auto"),
               LineHz and the Suggest_* thresholds of the automatic
               suggestion: independent-component denoising of the
               amplifier data. The components to remove are chosen per
               dataset (EphysDataset.ICARemove); every read then
               projects them out before the references. A setting, not
               a step; carried onto the datasets' ArtifactConfig.ICA
    Behavior   Enabled, Search (off: the associated sessions only, no
               search), SearchDirs, Match, MaxStartOffsetMin, Overwrite,
               WriteFile, PairTrials, AutoApprove, TrialLine
    Artifacts  Enabled + detector / filter settings, Fill, ApplyTo*,
               CacheIntervals
    Sorting    Enabled, PythonExe, CondaEnv, Execution, MaxConcurrent (background runs at
               once; the others wait for a free slot), Devices
               (torch devices such as "cuda:0" "cuda:1" shared out
               among the runs; none = Kilosort4's choice), DryRun,
               SkipExisting, BinDir (the folder the sorting .bin is
               written to, apart from the other outputs; "" = the
               dataset's output folder), KS4 (typed per kilosortParamSpec),
               KS4ExtraJSON, Quality (good-unit criteria on the quality
               metrics, unitQualityCriteria: the Review tab, the QC
               report)
    Signals    Enabled + the derived-signal (toMat) settings,
               BlankArtifacts (erase the artifact periods before
               deriving, and record them in every file; the automatic
               ones with Artifacts.ApplyToSignals), LFP_Reference /
               MUA_Reference / SPIKE_Reference (which signals the
               common reference of the Reference section is subtracted
               from; not the LFP by default), LFP_ICA / MUA_ICA /
               SPIKE_ICA (which signals the ICA projection of the ICA
               section is applied to; all by default),
               ExcludeHandling, LabelField ("custom" | "native" names),
               LineNames ("native=name" digital-line names) and
               InvertedLines (digital-line polarity); the line naming
               and polarity are also used by the trial pairing
    Spikes     Enabled, threshold-detection settings, output settings
               (sorted units stay in the sorting folder)
    Export     Enabled, Formats (a subset of ExportFormats: NWB 2),
               what to include (UnitQuality: the units carry their
               quality metrics), NWB (the NWB file's metadata and the
               Python that writes it). The analysis-toolbox inputs
               (Chronux, FieldTrip, kCSD, ...) and event-organized
               epochs are the DatasetBrowser's, not the pipeline's
    Analysis   Enabled, ConfigFile (an EphysFigGenApp config, read
               when the step runs and run over the pipeline's
               selected datasets: analysisSource), Figures (write the
               figure files), Report (write the report); where and how
               both are written is the analysis config's own Export and
               Report sections. Needs the repository's analysis folder
               on the path (loadAnalysisConfig)
    Transfer   Enabled, Destination, Method ("copy" | "move"), When
               ("step": each output as soon as its step has written
               it | "run": once the run is over), IfExists ("version"
               | "overwrite" | "skip"), Verify ("size" | "hash"): copy
               or move each dataset's outputs to
               <Destination>/<dataset key>, the raw data's
               subject/session folders, in the background
               (OutputTransfer, EphysPipeline.transferOutputs). Not a
               step
    AnalysisCopy  Enabled: once a Run has made the files, copy the ones
               EphysFigGenApp reads (AnalysisCopyDialog,
               DatasetOutputs.analysisFiles). What is copied, where to
               and what to do when the folder has files are the
               settings last used in that window, not part of the
               config. EphysPipelineApp acts on it (EphysPipeline.run
               does not). Not a step

  Usage
    cfg = EphysPipelineConfig();                 % defaults
    cfg.Project.Root = "D:\EPHYS";
    cfg.Signals.Enabled = true;                  % sections are normalized on set
    cfg.save("my_pipeline.json");
    cfg = EphysPipelineConfig.load("my_pipeline.json");
    issues = cfg.validate();                     % table of problems
    pipe = EphysPipeline(cfg); pipe.run();

  Values are coerced to the type and shape of the corresponding default
  whenever a section is assigned (so a 1-element string list read back
  from JSON is a string array again, "Inf" is Inf, ...). Unknown fields
  are dropped with a warning (LoadWarnings lists them after load).

  See also EphysPipeline, EphysPipelineScript, EphysPipelineConfig.defaults,
  EphysPipelineConfig.validate.

Constructor:
  Defaults, or from a struct (see fromStruct).
```

</details>

##### EphysPipelineConfig.analysisSource

```matlab
S = analysisSource(cfg, keys)
```

An analysis config's Source over this pipeline's project.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `cfg` | `(1,1) EphysPipelineConfig` | *(required)* |  |
| `keys` | `(1,:) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  S = EphysPipelineConfig.analysisSource(CFG, KEYS) is the
  Source section (EphysAnalysisConfig) the Analysis step runs
  with: Mode "project" on CFG's Root, OutputRoot, NamePattern
  and Open Ephys recording mode, Selection "list" of the
  root-relative dataset KEYS (the pipeline's selection, in its
  order). The analysis config's own Source is never used by
  the step.
```

</details>

##### EphysPipelineConfig.artifactConfig

```matlab
cfg = artifactConfig(a, r, i)
```

The Artifacts, Reference and ICA sections as an EphysDataset.ArtifactConfig.

<details><summary>Help text</summary>

```text
  CFG = EphysPipelineConfig.artifactConfig(A, R, I): the
  detection and fill settings of the Artifacts section A, the
  common reference of the Reference section R (Mode, BadLow,
  BadHigh as Reference, ReferenceBadLow, ReferenceBadHigh; Local
  as LocalReference) and the ICA denoising of the ICA section I
  (as ICA, field for field), which every read of the
  dataset's recording takes. Without I the ICA field keeps
  the dataset's default (off), so CFG = artifactConfig(A, R)
  is as it was before the ICA section existed.

  See also EphysDataset.defaultArtifactConfig.
```

</details>

##### EphysPipelineConfig.artifactHandling

```matlab
h = artifactHandling(cfg)
```

How each step treats the artifact periods, for the manifest.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `cfg` | `(1,1) EphysPipelineConfig` | *(required)* |  |

<details><summary>Help text</summary>

```text
  H = EphysPipelineConfig.artifactHandling(CFG): a struct with
  auto_detection (the Artifacts section's Enabled), and for
  sorting, spikes and signals a struct of periods ("manual +
  automatic", "manual only" or "" when the step leaves the
  periods alone) and treatment: "noise fill" (a line across
  the period plus Gaussian noise matched to each channel) or
  "zero fill" for the sorting .bin; "events rejected",
  "erased" (a line across the period) or "none" for spikes;
  "erased" or "none" for signals. noise_band_hz and noise_seed
  are the fill's settings. Read from the config as it stands,
  not from what a run did (EphysDataset.manifestStruct).
```

</details>

##### EphysPipelineConfig.datasetKey

```matlab
key = datasetKey(root, folder)
```

Root-relative key used in Project.Datasets (see EphysProject.relativeKey).

##### EphysPipelineConfig.defaults

```matlab
s = defaults(section)
```

Default settings of one config section (schema v1).

Source: [pipeline/@EphysPipelineConfig/defaults.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineConfig/defaults.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `section` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  S = EphysPipelineConfig.defaults("Spikes") etc. The defaults are the
  single source of truth for field names, types and shapes: normalizeSection
  coerces every assigned value to match them.

  Continuous-signal defaults mirror EphysDataset.deriveSignals; detection
  defaults mirror EphysDataset.detectSpikes, but for Coincidence, on
  ("remove") here, where the step finds each dataset's probe; the artifact and reference
  defaults come from EphysDataset.defaultArtifactConfig.
```

</details>

##### EphysPipelineConfig.detectOptions

```matlab
d = detectOptions(sp, par)
```

The Spikes section as spikesToMat DetectOptions.

<details><summary>Help text</summary>

```text
  NaN-valued "auto" settings (Threshold, MaxChunkSamples,
  EdgePadMs) are left out so detectSpikes uses its own defaults,
  and so is ThresholdScope "chunk" (its default).
  With a Parallel section as the second argument its options
  (parallelOptions: UseParallel, MaxWorkers) are added.
```

</details>

##### EphysPipelineConfig.enabledSteps

```matlab
names = enabledSteps(obj)
```

##### EphysPipelineConfig.exportOptions

```matlab
o = exportOptions(e, fmt)
```

Name-value struct for the export&lt;Format&gt; method of FMT.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `e` |  | *(required)* |  |
| `fmt` | `(1,1) string` | `"nwb"` | `mustBeMember(fmt, "nwb")` |

<details><summary>Help text</summary>

```text
  FMT is one of ExportFormats ("nwb", the default). The
  caller adds ProbeFile and, when Export.NWB leaves them "",
  the Sorting step's PythonExe / CondaEnv.
```

</details>

##### EphysPipelineConfig.fromStruct

```matlab
obj = fromStruct(s)
```

Build a config from a struct (e.g. decoded JSON).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `s` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  Missing sections take their defaults; unknown fields are dropped
  and listed in LoadWarnings.
```

</details>

##### EphysPipelineConfig.isequalConfig

```matlab
tf = isequalConfig(obj, other)
```

True when two configs hold the same values (NaN == NaN).

##### EphysPipelineConfig.isStep

```matlab
tf = isStep(~, name)
```

##### EphysPipelineConfig.kilosortParamSpec

```matlab
spec = kilosortParamSpec()
```

Definition of the Kilosort4 settings the pipeline exposes.

Source: [pipeline/@EphysPipelineConfig/kilosortParamSpec.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineConfig/kilosortParamSpec.m)

<details><summary>Help text</summary>

```text
  SPEC = EphysPipelineConfig.kilosortParamSpec() returns a struct array
  describing every Kilosort4 parameter a config's Sorting.KS4 holds (typed:
  int/float as double, bool as logical, floatinf as double with Inf = auto,
  nullable as [] = auto, vector as a double row). The app builds one control
  per entry and EphysPipelineConfig.ks4Settings turns the typed values into
  the settings struct merged into Kilosort4's settings.

  Each entry has fields:
    name     KS4 settings key (also the obj.ParamControls field name)
    label    UI label
    group    section header the control is placed under
    kind     control/parse type, one of:
               'int'      integer numeric field
               'float'    real numeric field
               'bool'     checkbox
               'floatinf' text field; blank / Inf / Infinity -> omitted
                          (KS4 uses its own default, typically +inf)
               'nullable' text field; blank / null -> omitted (KS4 default)
               'vector'   text field of comma/space-separated numbers
    default  default value (numeric, logical, or char per kind)
    tip      tooltip text

  One entry is not a Kilosort4 setting: shank_spacing (um, 0 = off) is
  taken out by EphysDataset.runKilosort, which sorts with a copy of the
  probe whose shanks are that much further apart. It sits here so the
  Sorting tab, configs and <probe>.ks4.json files carry it like the rest.

  Defaults mirror the lab's standard KS4 configuration. No MATLAB-side
  filtering is performed when writing the .bin; KS4 filters internally using
  highpass_cutoff below.
```

</details>

##### EphysPipelineConfig.ks4ForProbe

```matlab
[sorting, report] = ks4ForProbe(sorting, probeFile)
```

Load a probe's Kilosort4 parameter file into a Sorting section.

Source: [pipeline/@EphysPipelineConfig/ks4ForProbe.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineConfig/ks4ForProbe.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sorting` | `(1,1) struct` | *(required)* |  |
| `probeFile` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  [S, REPORT] = EphysPipelineConfig.ks4ForProbe(cfg.Sorting, PROBEFILE) reads
  the parameter file of the probe map PROBEFILE (ks4ParamsFile:
  <name>.ks4.json next to it) and sets every Kilosort4 parameter the file
  lists. The other parameters and KS4ExtraJSON are kept. Values are read as
  in a config file: [] or null is blank (Kilosort's own default) and "Inf"
  is Inf. writeKS4Params writes such a file; ks4ProbeDefaults derives good
  values from the probe layout.

  REPORT struct
    File         the parameter file
    Description  its description ("" when it has none)
    Changes      table Parameter, Old, New, Changed, Reason: one row per
                 parameter in the file, in kilosortParamSpec order, values as
                 edit-field text, Reason from the file's "reasons" ("" when
                 it gives none)
    Notes        string column: KS4ExtraJSON entries that override a loaded
                 value

  Errors: EphysPipelineConfig:NoProbeParams (no parameter file),
  EphysPipelineConfig:BadParams (another schema, no KS4 parameters, or names
  that are not Kilosort4 parameters), readJsonFile:BadJson,
  EphysPipelineConfig:BadValue (a value of the wrong type).

  See also EphysPipelineConfig.writeKS4Params, EphysPipelineConfig.ks4ProbeDefaults,
  EphysPipelineConfig.kilosortParamSpec.
```

</details>

##### EphysPipelineConfig.ks4ParamFromText

```matlab
[value, ok] = ks4ParamFromText(kind, txt)
```

Edit-field text -&gt; typed KS4 value ([] / Inf / row).

##### EphysPipelineConfig.ks4ParamsFile

```matlab
file = ks4ParamsFile(probeFile)
```

The Kilosort4 parameter file that belongs to a probe map.

Source: [pipeline/@EphysPipelineConfig/ks4ParamsFile.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineConfig/ks4ParamsFile.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `probeFile` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  FILE = EphysPipelineConfig.ks4ParamsFile(PROBEFILE) is <folder>/<name>.ks4.json
  for the probe map <folder>/<name>.json (KS4ParamsSuffix). The file need not
  exist: writeKS4Params creates it and ks4ForProbe loads it.

  See also EphysPipelineConfig.writeKS4Params, EphysPipelineConfig.ks4ForProbe.
```

</details>

##### EphysPipelineConfig.ks4ParamText

```matlab
txt = ks4ParamText(kind, value)
```

Typed KS4 value -&gt; text for an edit field.

<details><summary>Help text</summary>

```text
  Numbers are written in the shortest form that reads back as
  the same double (numberText), so a gather / save never
  rounds a value: 0.1953125 stays "0.1953125" (string() would
  give "0.19531").
```

</details>

##### EphysPipelineConfig.ks4ProbeDefaults

```matlab
[values, report] = ks4ProbeDefaults(probe, opts)
```

Good defaults for the probe-dependent Kilosort4 parameters.

Source: [pipeline/@EphysPipelineConfig/ks4ProbeDefaults.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineConfig/ks4ProbeDefaults.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `probe` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `ExcludeChannels` | `(1,:) double` | `double.empty(1, 0)` |  |

<details><summary>Help text</summary>

```text
  [VALUES, REPORT] = EphysPipelineConfig.ks4ProbeDefaults(PROBE) derives the
  parameters in EphysPipelineConfig.KS4ProbeParams from the layout of PROBE,
  a Kilosort4 probe .json file or its decoded struct (xc, yc, optional
  kcoords and chanMap). The rules follow Kilosort4's parameter guide
  (https://kilosort.readthedocs.io/en/latest/parameters.html). VALUES has
  one typed value per parameter (as in cfg.Sorting.KS4). Each rule starts
  from the kilosortParamSpec default, so VALUES depends on the probe only.
  Save them as the probe's parameter file with writeKS4Params; the app's
  Optimize for probe loads that file (ks4ForProbe).

    nblocks            0 (no drift correction) with 64 sites or fewer, rows
                       50 um or more apart, or no two rows on any shank; 5
                       for one shank spanning 2 mm or more (Neuropixels-like);
                       otherwise 1 (rigid)
    dmin               median spacing of the contact rows within a shank
                       (blank = Kilosort's own estimate when no shank has two
                       rows)
    dminx              median lateral distance between contacts: to the
                       nearest contact in the same row when at least half the
                       contacts have one nearby (within 3x their nearest
                       contact), else to the nearest contact in another
                       column (the default when every shank is a single
                       column, where dminx has no effect)
    nearest_chans      the default, at most the number of sites
    nearest_templates  the default, at most the number of sites when there
                       are 64 or fewer
    min_template_size  half the median distance to the nearest contact, not
                       below the default
    x_centers          one per shank, or one per 200 um of a wider shank

  Shanks are the kcoords groups (one shank without kcoords), as Kilosort4
  places templates per kcoords value. Coordinates less than 1 um apart
  share a row or column. Distances are rounded to 0.01 um.

  Options
    ExcludeChannels  1-based channels to leave out; a site's channel is its
                     chanMap value + 1 (as on the Probe tab)

  REPORT struct
    Probe     the probe file ("" when PROBE is a struct)
    Summary   one line, e.g. "64 sites on 4 shanks: rows 10 um apart, ..."
    Geometry  NumSites (after exclusions), NumExcluded, NumShanks,
              RowPitchUm, LateralPitchUm, NearestSiteUm, WidthUm (widest
              shank), SpanUm (tallest shank); NaN where there is no such
              spacing
    Reasons   struct: why each value was chosen (writeKS4Params' Reasons)
    Notes     string column: groups of columns 100 um or more apart (at
              least 3x the usual column gap) that share one kcoords value

  Example: good defaults for a new probe map
    [v, r] = EphysPipelineConfig.ks4ProbeDefaults(pf);
    EphysPipelineConfig.writeKS4Params(pf, v, Description=r.Summary, Reasons=r.Reasons);

  Errors: EphysPipelineConfig:BadProbe (not a probe, or no matching xc / yc),
  EphysPipelineConfig:ProbeEmpty (every site excluded).

  See also EphysPipelineConfig.writeKS4Params, EphysPipelineConfig.ks4ForProbe.
```

</details>

##### EphysPipelineConfig.ks4Settings

```matlab
[ks4, errMsg] = ks4Settings(sorting)
```

Kilosort4 settings struct from the Sorting section.

Source: [pipeline/@EphysPipelineConfig/ks4Settings.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineConfig/ks4Settings.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sorting` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  [KS4, ERRMSG] = EphysPipelineConfig.ks4Settings(cfg.Sorting) returns the
  scalar struct passed to EphysDataset.runKilosort as ExtraSettings.
  Typed values come from Sorting.KS4 (per kilosortParamSpec); "auto"
  values - nullable parameters left [] and floatinf parameters at Inf -
  are OMITTED so Kilosort4 falls back to its own default. The free-form
  Sorting.KS4ExtraJSON block is merged last and overrides named fields.
  ERRMSG is "" on success or describes the JSON parse failure (KS4 is then
  the named fields only).

  See also EphysPipelineConfig.kilosortParamSpec, EphysDataset.runKilosort.
```

</details>

##### EphysPipelineConfig.load

```matlab
obj = load(file)
```

Read a config JSON; errors on a wrong schema or version.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |

##### EphysPipelineConfig.loadAnalysisConfig

```matlab
[acfg, msg] = loadAnalysisConfig(file)
```

The Analysis step's EphysAnalysisConfig, or why there is none.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  [ACFG, MSG] = EphysPipelineConfig.loadAnalysisConfig(FILE)
  loads FILE (EphysAnalysisConfig.load; its LoadWarnings stay
  on ACFG instead of a warning). ACFG is [] and MSG says why
  when FILE is blank or not there, when the analysis module
  (the repository's analysis folder) is not on the path, or
  when FILE is not an analysis config. The pipeline needs the
  module for this step only.
```

</details>

##### EphysPipelineConfig.normalizeSection

```matlab
[s, unknown] = normalizeSection(section, in)
```

Coerce a section struct to the type/shape of its defaults.

Source: [pipeline/@EphysPipelineConfig/normalizeSection.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineConfig/normalizeSection.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `section` | `(1,1) string` | *(required)* |  |
| `in` |  | `struct()` |  |

<details><summary>Help text</summary>

```text
  [S, UNKNOWN] = EphysPipelineConfig.normalizeSection("Spikes", s)
  - fills missing fields from defaults(section)
  - coerces each present value to the class and shape of the default:
    logical scalars, double scalars / rows, string scalars / rows, nested
    structs (KS4) recursively; the strings "Inf", "-Inf", "NaN"
    (writeJsonFile NonFinite="string") and JSON null ([]) become numbers
  - drops fields the defaults do not have and returns their names
  Nullable Kilosort4 parameters (default []) stay [] when empty. The
  fields of RowFields have a scalar default but take a row too
  (Artifacts.FilterCutoff: 300, or [lo hi] for a band-pass), so they are
  kept as a row. The fields of MapFields (Sorting.SIParams) are maps:
  every field whose name is a valid identifier is kept, its value a
  string (one per SpikeInterface sorter). The fields of ListFields
  (Behavior.DerivedEvents) are rows of structs, each element normalized
  as the section ListFields names (DerivedEvent); JSON gives them as an
  array of objects (a struct array, or a cell array when the objects'
  fields differ) or [] for none.

  Signals.Overwrite, the one switch of the step before each signal had
  its own, is read as <TYPE>_Overwrite of every signal type when true
  (and dropped either way), so a saved config, or a script setting
  cfg.Signals.Overwrite = true, still overwrites.

  Reference.WCAR_* (Order, Alpha1k, DriftPerSec, Q, HighpassHz,
  Estimate), the options of the adaptive weighted CAR, which was removed,
  are dropped without a word: every config saved while it existed has
  them. A Reference.Mode "wcar" is kept, so validate names it.

  See also EphysPipelineConfig.defaults, writeJsonFile.
```

</details>

##### EphysPipelineConfig.numberText

```matlab
t = numberText(v)
```

A number as the shortest text that reads back as that number.

Source: [pipeline/@EphysPipelineConfig/numberText.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineConfig/numberText.m)

<details><summary>Help text</summary>

```text
  T = EphysPipelineConfig.numberText(V) is a whole number in full
  ("30000", "120000", not "1.2e+05") and any other with as many
  significant digits as it takes for STR2DOUBLE to give V back
  ("0.1953125", where string(V) keeps only five: "0.19531"), so a config
  value shown in a text field is gathered back unchanged. Inf and NaN are
  "Inf" / "NaN". T is a string.

  See also EphysPipelineConfig.ks4ParamText, STR2DOUBLE.
```

</details>

##### EphysPipelineConfig.outputSearchDirs

```matlab
dirs = outputSearchDirs(cfg)
```

The step output folders set apart from the datasets' own.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `cfg` | `(1,1) EphysPipelineConfig` | *(required)* |  |

<details><summary>Help text</summary>

```text
  DIRS = EphysPipelineConfig.outputSearchDirs(CFG): the
  Signals, Spikes and Export OutputDir settings that are not
  blank, where those steps write instead of each dataset's
  output folder. Whatever reads their files searches them too
  (EphysPipeline.outputsFor, the Analysis step).
```

</details>

##### EphysPipelineConfig.parallelOptions

```matlab
p = parallelOptions(par)
```

The Parallel section as UseParallel / MaxWorkers options.

<details><summary>Help text</summary>

```text
  A struct for namedargs2cell: UseParallel always, MaxWorkers only
  when set (NaN = the automatic, memory-derived cap is left to the
  dataset methods).
```

</details>

##### EphysPipelineConfig.parseFreqList

```matlab
v = parseFreqList(txt, what)
```

"60, 120 180" -&gt; [60 120 180]. Positive finite numbers only;

Source: [pipeline/@EphysPipelineConfig/parseFreqList.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineConfig/parseFreqList.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `txt` |  | `""` |  |
| `what` | `(1,1) string` | `"Frequency list"` |  |

<details><summary>Help text</summary>

```text
  anything unparseable is an error (EphysPipelineConfig:SignalsFreqList).
```

</details>

##### EphysPipelineConfig.parseOrderedList

```matlab
v = parseOrderedList(txt, what)
```

"1-4, 8, 12-10" -&gt; [1 2 3 4 8 12 11 10].

Source: [pipeline/@EphysPipelineConfig/parseOrderedList.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineConfig/parseOrderedList.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `txt` |  | `""` |  |
| `what` | `(1,1) string` | `"Channel list"` |  |

<details><summary>Help text</summary>

```text
  Order and repeats are preserved (unlike EphysDataset.parseChannelList,
  which sorts) because keepAmpChannels and channelRemap are order-sensitive.
  A descending range (12-10) counts down. Anything unparseable is an error
  (EphysPipelineConfig:SignalsIndexList), never silently dropped.
```

</details>

##### EphysPipelineConfig.parseTokenColumns

```matlab
names = parseTokenColumns(txt)
```

Project.TokenColumns list text -&gt; string row of token names.

##### EphysPipelineConfig.save

```matlab
obj = save(obj, file)
```

Write the config as pretty JSON (atomic; Inf/NaN as strings).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |

##### EphysPipelineConfig.signalOptions

```matlab
s = signalOptions(cfg, opts)
```

Signals section -&gt; EphysDataset.deriveSignals / toMat options.

Source: [pipeline/@EphysPipelineConfig/signalOptions.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineConfig/signalOptions.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `cfg` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `ExcludeChannels` | `(1,:) double` | `[]` |  |
| `BadChannels` | `(1,:) double` | `[]` |  |
| `NumChannels` | `(1,1) double` | `NaN` |  |

<details><summary>Help text</summary>

```text
  S = EphysPipelineConfig.signalOptions(cfg.Signals) returns the struct
  passed to toMat as SignalOptions. Only the options relevant to the ticked
  signals are set; everything else stays at deriveSignals' defaults.

  referenceSignals is always set: the ticked signals among LFP / MUA /
  SPIKE whose <TYPE>_Reference is on (the reference of the Reference
  section, which the datasets' ArtifactConfig carries: CAR or CMR).

  icaSignals is always set too: the ticked signals among LFP / MUA /
  SPIKE whose <TYPE>_ICA is on, the ones that take the ICA projection of
  the ICA section (when it is on and components are chosen for the
  dataset; deriveSignals' icaSignals option).

  LineNoise.Enabled sets deriveSignals' lineNoise option to the
  Signals.LineNoise struct (mains interference removed from the amplifier
  data before the reference; the artifact periods are left out of its fits).

  KeepChannels, BadList and the manifest exclusions are recording channels
  (1-based, in header order); ChannelRemap indexes the kept channels.
  deriveSignals takes bad channels as columns of the kept data, so the bad
  list and the "interpolate" exclusions are mapped to the column(s) holding
  each channel; a channel that is not kept has no column and is left out.

  Options
    ExcludeChannels  the dataset's manifest exclusions (1-based), applied
                     per Signals.ExcludeHandling:
                       "none"        ignored (default)
                       "drop"        removed from the kept channels
                       "interpolate" added to the bad channels
    BadChannels      the dataset's bad channels in force (1-based,
                     EphysDataset.excludedChannels): always removed from
                     the kept channels, whatever ExcludeHandling says, so
                     no signal or export holds them
    NumChannels      the recording's channel count (needed by "drop" and
                     BadChannels when no explicit keep list is given)

  Error identifiers (EphysPipelineConfig:Signals*): NoSignals, BadList,
  AutoBadNeedsLFP, BadThreshold, LFPNyquist, LFPNotch, Band, IndexList,
  FreqList, BadSuffix, ExcludeHandling.

  See also EphysDataset.deriveSignals, EphysDataset.toMat.
```

</details>

##### EphysPipelineConfig.siParams

```matlab
txt = siParams(sorting, sorter)
```

A SpikeInterface sorter's parameters as JSON text.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sorting` | `(1,1) struct` | *(required)* |  |
| `sorter` | `(1,1) string` | `sorting.Sorter` |  |

<details><summary>Help text</summary>

```text
  TXT = EphysPipelineConfig.siParams(S) is S.SIParams.<S.Sorter>,
  SORTER names another sorter; "" (its defaults) when the
  section has none for it. S is a Sorting section.
```

</details>

##### EphysPipelineConfig.spikeChannels

```matlab
ch = spikeChannels(sp, ds)
```

1-based channels to detect on for dataset DS.

<details><summary>Help text</summary>

```text
  The dataset's bad channels in force (EphysDataset.excludedChannels)
  are left out whatever Spikes.Channels says. DS may also be a
  struct with NumChannels and ExcludeChannels (no bad channels).
  [] means every channel ("all" with no bad channel, or a
  channel count still unknown); a selection that leaves no
  channel (every listed channel bad, or everything excluded) is
  an error, EphysPipelineConfig:NoSpikeChannels, not a
  detection on every channel.
```

</details>

##### EphysPipelineConfig.stepEnabled

```matlab
tf = stepEnabled(obj, step)
```

Whether a step runs (probe is always on).

##### EphysPipelineConfig.stepSection

```matlab
s = stepSection(obj, step)
```

The settings struct of a step ("sorting" -&gt; Sorting).

##### EphysPipelineConfig.toStruct

```matlab
s = toStruct(obj)
```

Plain struct (schema, version, name, description, sections).

##### EphysPipelineConfig.trialConfig

```matlab
tc = trialConfig(cfg)
```

EphysDataset.TrialConfig from the Behavior section

<details><summary>Help text</summary>

```text
  (plus Signals.LabelField / LineNames / InvertedLines, the
  digital-line naming and polarity every events output shares).
  DerivedEvents are Behavior.DerivedEvents (see deriveEvents).
  SignalFs holds the rate of every enabled derived signal (LFP,
  MUA, SPIKE; SPIKE only when resampled) so the pairing adds
  sample columns for each.
```

</details>

##### EphysPipelineConfig.validate

```matlab
issues = validate(obj, opts)
```

Check the config for problems, enabled steps only.

Source: [pipeline/@EphysPipelineConfig/validate.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineConfig/validate.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `CheckPaths` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  ISSUES = cfg.validate() returns a table (Step, Field, Severity, Message)
  with Severity "error" (the run cannot start) or "warning". Project,
  Acquisition, Parallel, Probe and Reference are always checked; step
  sections only when Enabled.
  Cross-step rules are checked too (e.g. a background sorting run cannot
  feed the sorted-unit consumers in the same run). An empty table means clean.
  The Analysis step's config (Analysis.ConfigFile) is loaded and checked
  too, its own Source aside (the step replaces it): its issues are rows
  of step "analysis", Field <Section>.<Field> of the analysis config.
  The Transfer section is checked when it is on (rows of step
  "transfer"), and AnalysisCopy when it is on (rows of step
  "analysiscopy": Windows only, and not together with a Transfer that
  moves the outputs).

  Options: CheckPaths (default true) also checks that Root / files exist,
  and reads the analysis config; without it nothing on disk is read.

  See also EphysPipelineConfig, EphysPipeline.plan.
```

</details>

##### EphysPipelineConfig.validateSuffix

```matlab
validateSuffix(sfx)
```

Error (EphysPipelineConfig:SignalsBadSuffix) on file-name characters.

##### EphysPipelineConfig.writeKS4Params

```matlab
file = writeKS4Params(probeFile, values, opts)
```

Save Kilosort4 parameters as a probe's parameter file.

Source: [pipeline/@EphysPipelineConfig/writeKS4Params.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineConfig/writeKS4Params.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `probeFile` | `(1,1) string` | *(required)* |  |
| `values` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Description` | `(1,1) string` | `""` |  |
| `Reasons` | `(1,1) struct` | `struct()` |  |
| `Overwrite` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  FILE = EphysPipelineConfig.writeKS4Params(PROBEFILE, VALUES) writes the
  Kilosort4 parameters in struct VALUES (kilosortParamSpec names with typed
  values, e.g. part of cfg.Sorting.KS4 or ks4ProbeDefaults' result) to the
  probe map's parameter file, FILE = ks4ParamsFile(PROBEFILE), which
  ks4ForProbe loads. As in a config file, a blank (auto) value is written as
  [] and Inf as "Inf". Parameters are written in kilosortParamSpec order.

  Options
    Description  free text: where the values come from
    Reasons      struct of text per parameter, e.g. ks4ProbeDefaults'
                 report.Reasons (written only for parameters in VALUES)
    Overwrite    replace an existing file (default false)

  File (schema EphysPipelineConfig.KS4ParamsSchema)
    { "schema": "ephys-ks4-params/1", "probe": <probe map file name>,
      "description": <text>, "KS4": { <parameter>: <value>, ... },
      "reasons": { <parameter>: <text>, ... } }   (reasons only when given)

  Errors: EphysPipelineConfig:BadParams (no parameters, or names that are
  not Kilosort4 parameters), EphysPipelineConfig:ParamsExist (the file
  exists and Overwrite is false), EphysPipelineConfig:BadValue,
  writeJsonFile:CannotWrite.

  See also EphysPipelineConfig.ks4ForProbe, EphysPipelineConfig.ks4ProbeDefaults.
```

</details>
