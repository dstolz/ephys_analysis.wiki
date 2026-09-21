Recipes for the four things people usually add: a pipeline step, an acquisition reader, an export target and a Kilosort4 parameter. Each lists every place that has to change, in order. Read [Architecture](Architecture) first for the layers and the rules these recipes keep.

All paths are relative to `pipeline/`.

## Adding a pipeline step

A step is a config section plus a runner method, with a plan case, a script block and (usually) a GUI tab. Use `export` or `spikes` as the model.

### 1. Config (`@EphysPipelineConfig/`)

| File | Change |
| --- | --- |
| `EphysPipelineConfig.m` | add the section to the class help; add a `<Sec> struct = EphysPipelineConfig.defaults("<Sec>")` property; add `"<Sec>"` to `Sections`; add the step name to `StepNames` **at its position in the run order** and the section name at the same index of `StepSections`; add a normalizing `set.<Sec>` that calls `normalizeSection` |
| `defaults.m` | add `case "<Sec>"` with every field typed and commented. Include `Enabled` — a section without it is treated as always on, like `Probe`. Copy the output fields (`OutputDir`, `Suffix`, `MatVersion`, `Overwrite`) from `Export` or `Spikes` |
| `validate.m` | add an `if <X>.Enabled` block using the local `add(step, field, severity, msg)`. The **Step string must be the step name**, because the GUI colours each tab from it. If the step reads sorted units, add it to the `needsSorted` rule |
| a new static, declared in the classdef | an option builder that turns the section into name-value options, like `exportOptions` or `detectOptions` |

`normalizeSection` needs no change: it coerces any assigned section against the defaults and drops unknown fields.

### 2. Runner (`@EphysPipeline/`)

| File | Change |
| --- | --- |
| `EphysPipeline.m` | add a row to the class help's step table; declare `run<Step>(obj, opts)` |
| `run<Step>.m` (new) | model it on `runExport.m`: options `Datasets` and `DryRun`; per dataset, check `CancelRequested` first and add a `"cancelled"` row; add `"skipped"` rows when the output exists and `Overwrite` is off; add a `"dry run"` row under `DryRun`; report each dataset as it begins it (`obj.progress(step, d.Name, k, n, 0, 1, msg)`) and pass the dataset method a progress lambda whose fraction only grows (`run()` already sends the step's `"starting"` event); on success `addResult(step, name, "done", msg, file, seconds)`; catch `EphysPipeline:Cancelled` to add a cancelled row and continue, and any other error to add an `"error"` row; rethrow `Cancelled` after the loop when `CancelRequested` |
| `run.m` | add `case "<step>"` to the dispatch |
| `plan.m` | add `case "<step>"` producing one row per output with the standard statuses (`ready`, `exists: skip`, `exists: overwrite`, `no recording files`, `error: …`). Rows whose status starts with `error` or `duplicate` block a run. Add the step to `readsUnits` if it writes sorted units |
| `EphysPipeline.m` | add an `outputPathFor` case (use `"<step>:<variant>"` keys when a step writes several kinds of file), and add the section's `OutputDir` to `outputsFor`'s search folders |

### 3. Generated scripts (`@EphysPipelineScript/`)

- Add `'<step>', "pipe.run<Step>();"` to the `calls` map. The compact generator indexes it for every entry of `StepNames`, so a missing entry errors.
- Add a standalone block in step order, wrapped in the local `stepHeader` / `stepFooter`, writing values with `structLiteral` / `literal`. It must call `EphysDataset` methods and the config's option builders directly: the standalone script must never mention `EphysPipeline` or `pipe.`, and a test enforces that.

### 4. GUI (`@EphysPreprocessingApp/`)

| File | Change |
| --- | --- |
| `EphysPreprocessingApp.m` | add `Tab<X>`, the tab's control properties, `Run<X>CheckBox`, and declarations for `build<X>Tab`, `gather<X>Section`, `apply<X>Section` |
| `buildUI.m` | create the tab, add it to `TabList` in strip order, call its builder. The strip is sized for 14 tabs at 82 px in a 1240 px window: check it still fits |
| `build<X>Tab.m` (new) | model it on `buildExportTab.m`: a bold **Enable** checkbox, controls whose callbacks call `onConfigChanged` (or an `on<X>ControlsChanged` that syncs enable states first), a targets table, **Run this step** → `onRunStep("<step>")` and **Refresh plan** → `refreshStepPlan`. Single-dataset controls use `obj.datasetPicker(parent)` |
| `gather<X>Section.m`, `apply<X>Section.m` | gather starts from `obj.Config.<X>` so fields without controls survive; apply normalizes first, then sets every control |
| `gatherConfig.m`, `applyConfig.m` | one line each |
| `syncStepEnableStates.m` | mirror the Enable box and the Run-tab checkbox |
| `syncTabStrip.m` | add `case obj.Tab<X>` → `stepState(issues, "<step>", cfg.<X>.Enabled)` |
| `buildRunTab.m` | add the checkbox through the local `mirror` helper and grow the grid |
| `refreshStepPlan.m`, `onTabChanged.m` | add the table case and the tab's status hint |
| `helpURL.m` | map the tab to its wiki page (the Help menu opens it; the app test requires one distinct page per tab) |
| `flowChartHTML.m` | add a card (to the raw-recording group or to *Downstream*), a `<step>Tree(cfg)` builder and a CSS accent class; `onFlowNavigate.m` maps a click on it to the tab that edits it |
| `resetRunDiagram.m` / `runDiagramHTML.m` | the Run tab's run diagram draws one box per step in `StepNames`; check its labels |

`onRunStep` is generic. Note that `run(Steps=...)` runs a step even when it is disabled, while `validate` only checks enabled sections.

### 5. Outputs and tests

- `@DatasetOutputs/DatasetOutputs.m`: for a new kind of file, add it to `Kinds`, `PathProps` and `Pinned`, add its dependent property with its getter/setter, add a `load` case, and teach `classifyMat` to recognize it by its variables (check for it before the generic kinds). Give the file a provenance struct with a `dataset` field, which is how files are matched to datasets.
- Tests: `test_EphysPipelineConfig` (step order, the option builder, validate), `test_EphysPipeline` (plan rows, the step's output equals a direct call, skip and dry-run behavior), `test_EphysPipelineScript` (both scripts), `test_EphysPreprocessingApp` (it has hard-coded counts for tabs and dataset pickers — update them), `test_DatasetOutputs`, and `makeSyntheticProject` if the generated config should enable the step.

## Adding an acquisition reader

A reader knows one on-disk format and returns the universal data struct. Nothing above it changes.

### The contract

`EphysReader` fills these protected properties: `Folder`, `Name`, `RecordingFormat` (`"unknown"` means "not a recording"), `Files`, `NumFiles`, `Options` (the reader options), `Fs`, `NumChannels`, `ChannelNames`, `NativeNames`, `ChannelNumbers` (0-based hardware numbers, what a probe `chanMap` refers to; unique, or use `EphysReader.checkChannelNumbers`, which falls back to positions with a warning), `DigInNames`, `DigInNativeNames` (equal to `DigInNames` when the format has no custom names), `Duration`, `AcqDate`, `PerFile` (at least `name` and `numAmplifierSamples` per entry; `NumSamples` is their sum).

| Member | Must do |
| --- | --- |
| constructor `Reader(folder, options)` | `options` is the config's `Acquisition` section (default `struct()`); store it in `Options` and read only your own sub-struct (`EphysReader.readerOptions(options, "MyFormat")`). An empty reader must be constructible |
| `Kind` (constant) | a short string stored in the manifest, e.g. `"intan"`, `"binary"`, `"openephys"` |
| `discoverFiles()` | inventory the folder: `Files`, `NumFiles`, `RecordingFormat`, `AcqDate` |
| `refreshMetadata()` | header-only metadata; no amplifier data read |
| `streamPlan(Files=, MaxChunkSamples=)` | the chunks to stream: `kind`, `name`, `file`, `sampleOffset` (global, 0-based), `nSamples`. A `NaN` sample count forces serial processing |
| `readChunkUV(chunk)` | one chunk as `[nSamples x nChannels]` double **microvolts**, all channels; empty means "skip this chunk" |
| `readData(...)` | the whole recording as the universal struct, accepting `Files`, `KeepChannels`, `IncludeADC`, `IncludeAux`, `Concatenate`, `ProgressFcn`, `Precision`. Key `events` by each line's **native** name (`EphysReader.eventKey`) and return `digInNames` / `digInNativeNames`; `EphysDataset` does the naming (`LabelField`, `LineNames`) |
| `claims(folder)` (static) | true when this reader handles that folder |
| `findRecordingFolders(root, recursive, options)` (static) | every folder it claims under a root; with `recursive` false, only the root and the folders directly in it |

Optional: `supportsRandomAccess()` + `readWindowUV(sampleOffset, nSamp)`; `readDigitalEvents(ProgressFcn=)` (the lines without the amplifier data; the default reads one channel through `readData`); `siRecordingSpec()` for sorting (the default carries the kind, folder, files, format and `channel_numbers`).

### Skeleton

```matlab
classdef MyReader < EphysReader                  % pipeline/@MyReader/MyReader.m
    properties (Constant)
        Kind = "my"
    end
    methods
        function obj = MyReader(folder, options)
            arguments
                folder (1,1) string = ""
                options struct = struct()       % the config's Acquisition section
            end
            obj.Options = options;
            if folder == ""; return; end        % an empty reader must be constructible
            obj.Folder = folder;
            [~, leaf] = fileparts(char(folder));
            obj.Name = string(leaf);
        end
        discoverFiles(obj)
        refreshMetadata(obj)
        plan = streamPlan(obj, opts)
        X = readChunkUV(obj, chunk)
        data = readData(obj, opts)
    end
    methods (Static)
        tf = claims(folder)
        folders = findRecordingFolders(root, recursive, options)
    end
end
```

### Registering it

```matlab
EphysReader.register("MyReader");     % once per MATLAB session, before scanning
EphysReader.readerClasses()
```

The registry is a session-scoped list: the built-in readers (`IntanReader`, `BinaryReader`, `OpenEphysReader`) are asked first, then the registered ones, so a new reader cannot take over folders a built-in reader already claims. `EphysReader.forFolder(folder, Options=)` builds the first claimant as `Reader(folder, options)`. Register it in your `startup.m` or at the top of your scripts. `forFolder` catches any error a reader throws and turns it into an `EphysReader:ReaderFailed` warning, so a broken `claims` silently means "not mine".

### Making sorting work

`runSpikeInterface` writes `Reader.siRecordingSpec()` into `si_config.json`, and `run_si_ks4.py`'s `load_recording` understands `"intan"`, `"binary"`, `"openephys-binary"`, `"openephys-legacy"` and `"openephys-nwb"`. Either return a binary-shaped spec (the file, dtype, channel count, rate, gain and offset — what `BinaryReader` does), or add a branch to `load_recording`; a new SpikeInterface recording class must be defined at module level, because SpikeInterface rebuilds recordings by class path. Keep `channel_numbers` in the spec: the driver renames the channels to them so the probe maps by number. The native engine (`Sorting.Engine = "kilosort"`) needs nothing extra: it streams the recording into a `.bin` through `readChunkUV`.

### Testing it

Model the test on section 19 of `test_EphysDataset.m` (the registry and `BinaryReader`: identical microvolts through `readData`, `streamPlan` + `readChunkUV` and `readWindowUV`, discovery, and `siRecordingSpec`) and on `test_OpenEphysReader.m`, which writes sessions with fixture writers in `pipeline/private/` and checks exact samples, discovery (recursive and not), reader options, line naming and a run through `EphysPipeline`. Note that `test_EphysDataset` asserts that only the built-in readers are registered, so register yours inside your own test and unregister or run it separately.

Also keep reader caches `Transient`: a dataset (with its reader) is serialized to parallel-pool workers.

## Adding an export target

`EphysPipelineConfig.ExportFormats` is the one list of formats (so far `"chronux"`, `"fieldtrip"` and the event-organized `"epochs"`); each has an `EphysDataset.export<Format>` method. `exportEpochs` is the model for a format with settings of its own.

1. **Packaging code.** For a toolbox format, write `@<Target>Export/<Target>Export.m` as a static class that builds the structures that toolbox documents. It must not call the other toolboxes' classes: the rule is that toolbox formats share no code.
2. **Dataset method.** Add `@EphysDataset/export<Target>.m` next to `exportChronux.m` / `exportFieldTrip.m` / `exportEpochs.m`: the same options, the default file `<outputFolder>/<Name>_<target>.mat`, the `:Exists` error unless `Overwrite`, `in = resolveExportInputs(obj, opts, 'export<Target>')` for the neutral inputs (extract files, signal subset, events, units, detected spikes), an `export` provenance struct, then `EphysDataset.saveAtomically`. Return `file`, `bytes`, `seconds`, `signals`, `nUnits` and `sources` — the runner's message reads `signals` and `nUnits`.
3. **Config.** Add the format to `EphysPipelineConfig.ExportFormats` (validation checks `Export.Formats` against it). Format-specific settings go in the `Export` section with a prefix (like `Epoch*`), a `validate.m` block guarded by `any(E.Formats == "<target>")`, and a branch in `exportOptions(e, fmt)` that maps them to the method's option names.
4. **Runner.** `plan.m` already loops over `Export.Formats` and makes `export:<fmt>` rows (add a note there if the format has settings worth showing); add an `outputPathFor` case and a branch in `runExport.m`'s `switch fmt` (its `otherwise` raises `EphysPipeline:BadFormat`).
5. **Generated scripts.** Add a `case` to the `switch fmt` in `EphysPipelineScript`'s export block (its `otherwise` errors on an unknown format).
6. **GUI.** Add a checkbox in `buildExportTab.m` (and controls for its settings) and handle it in `gatherExportSection.m` / `applyExportSection.m`, plus a branch in `flowChartHTML.m`.
7. **DatasetOutputs.** Teach `classifyMat` to recognize the new file by a distinctive variable signature, checked **before** the generic kinds, and add the kind to the lists in the step recipe above.
8. **Tests.** A structure test like `test_FieldTripExport.m` or `test_EventEpochs.m`, plus rows in `test_EphysPipelineConfig`, `test_EphysPipeline`, `test_EphysPipelineScript` and `test_DatasetOutputs`.

## Adding or changing a Kilosort4 parameter

`@EphysPipelineConfig/kilosortParamSpec.m` is the single source: one entry per parameter with `name` (the Kilosort4 key), `label`, `group` (the heading it appears under), `kind`, `default` and `tip` (the tooltip).

| `kind` | Control | Parsing |
| --- | --- | --- |
| `int`, `float` | numeric field | as typed |
| `bool` | checkbox | as typed |
| `nullable` | text field | blank → left out, so Kilosort4 uses its default |
| `floatinf` | text field | blank or `Infinity` → left out |
| `vector` | text field | comma- or space-separated numbers |

Adding an entry is enough: the config field, the GUI control, `ks4Settings` and the probe parameter files all follow the spec. If the parameter depends on the probe layout, add it to the `KS4ProbeParams` constant and give `ks4ProbeDefaults` a rule (with a reason string, which is shown to the user when the file is loaded).

## Adding a GUI tab without a step

Follow the GUI part of the step recipe, minus the config section: create the tab in `buildUI.m` (and `TabList`), write `build<X>Tab.m`, add a `case obj.Tab<X>` to `syncTabStrip.m` (utility tabs are `"neutral"`) and to `helpURL.m`, and add any hint to `onTabChanged.m`. The Copy and Clean up tabs are the models. Use `obj.datasetPicker(parent)` for a Dataset box so the tab joins the shared active-dataset model.

## Before you commit

1. `cd pipeline; run_all_tests` — every suite in `pipeline/` and `analysis/`, no Python and no real data needed ([Testing](Testing)).
2. Update the in-repository docs under `documentation/` and this wiki.
3. Keep the design rules in [Architecture](Architecture#design-rules): no acquisition system above the reader layer, no shared code between toolbox export formats, source data read-only, `pipeline/` never depending on `analysis/`, no backwards-compatibility shims.

## Known rough edges

- `enabledSteps()` always contains `probe` (its section has no `Enabled` field), so the app's "No step is enabled" paths cannot fire.
- `test_EphysPreprocessingApp.m` hard-codes the number of tabs (14) and dataset pickers, and the tab-to-wiki-page mapping of the Help menu.
- The standalone generated script's behavior block does not pair trials, unlike a pipeline run.
