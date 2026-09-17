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
| `run<Step>.m` (new) | model it on `runExport.m`: options `Datasets` and `DryRun`; per dataset, check `CancelRequested` first and add a `"cancelled"` row; add `"skipped"` rows when the output exists and `Overwrite` is off; add a `"dry run"` row under `DryRun`; report through `obj.progress(...)` and pass the dataset method a progress lambda; on success `addResult(step, name, "done", msg, file, seconds)`; catch `EphysPipeline:Cancelled` to add a cancelled row and continue, and any other error to add an `"error"` row; rethrow `Cancelled` after the loop when `CancelRequested` |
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
| `buildUI.m` | create the tab, add it to `TabList` in strip order, call its builder. The strip is sized for 13 tabs at 88 px in a 1240 px window: check it still fits |
| `build<X>Tab.m` (new) | model it on `buildExportTab.m`: a bold **Enable** checkbox, controls whose callbacks call `onConfigChanged` (or an `on<X>ControlsChanged` that syncs enable states first), a targets table, **Run this step** → `onRunStep("<step>")` and **Refresh plan** → `refreshStepPlan`. Single-dataset controls use `obj.datasetPicker(parent)` |
| `gather<X>Section.m`, `apply<X>Section.m` | gather starts from `obj.Config.<X>` so fields without controls survive; apply normalizes first, then sets every control |
| `gatherConfig.m`, `applyConfig.m` | one line each |
| `syncStepEnableStates.m` | mirror the Enable box and the Run-tab checkbox |
| `syncTabStrip.m` | add `case obj.Tab<X>` → `stepState(issues, "<step>", cfg.<X>.Enabled)` |
| `buildRunTab.m` | add the checkbox through the local `mirror` helper and grow the grid |
| `refreshStepPlan.m`, `onTabChanged.m` | add the table case and the tab's status hint |
| `flowChartHTML.m` | add a card (to the raw-recording group or to *Downstream*), a `<step>Tree(cfg)` builder and a CSS accent class |

`onRunStep` is generic. Note that `run(Steps=...)` runs a step even when it is disabled, while `validate` only checks enabled sections.

### 5. Outputs and tests

- `@DatasetOutputs/DatasetOutputs.m`: for a new kind of file, add it to `Kinds`, `PathProps` and `Pinned`, add its dependent property with its getter/setter, add a `load` case, and teach `classifyMat` to recognize it by its variables (check for it before the generic kinds). Give the file a provenance struct with a `dataset` field, which is how files are matched to datasets.
- Tests: `test_EphysPipelineConfig` (step order, the option builder, validate), `test_EphysPipeline` (plan rows, the step's output equals a direct call, skip and dry-run behavior), `test_EphysPipelineScript` (both scripts), `test_EphysPreprocessingApp` (it has hard-coded counts for tabs, dataset pickers and flow-chart cards — update them), `test_DatasetOutputs`, and `makeSyntheticProject` if the generated config should enable the step.

## Adding an acquisition reader

A reader knows one on-disk format and returns the universal data struct. Nothing above it changes.

### The contract

`EphysReader` fills these protected properties: `Folder`, `Name`, `RecordingFormat` (`"unknown"` means "not a recording"), `Files`, `NumFiles`, `Fs`, `NumChannels`, `ChannelNames`, `NativeNames`, `DigInNames`, `Duration`, `AcqDate`, `PerFile` (at least `name` and `numAmplifierSamples` per entry; `NumSamples` is their sum).

| Member | Must do |
| --- | --- |
| `Kind` (constant) | a short string stored in the manifest, e.g. `"intan"`, `"binary"` |
| `discoverFiles()` | inventory the folder: `Files`, `NumFiles`, `RecordingFormat`, `AcqDate` |
| `refreshMetadata()` | header-only metadata; no amplifier data read |
| `streamPlan(Files=, MaxChunkSamples=)` | the chunks to stream: `kind`, `name`, `file`, `sampleOffset` (global, 0-based), `nSamples`. A `NaN` sample count forces serial processing |
| `readChunkUV(chunk)` | one chunk as `[nSamples x nChannels]` double **microvolts**, all channels; empty means "skip this chunk" |
| `readData(...)` | the whole recording as the universal struct, accepting `Files`, `KeepChannels`, `IncludeADC`, `IncludeAux`, `Concatenate`, `ProgressFcn`, `Precision`, `EventLabelField` |
| `claims(folder)` (static) | true when this reader handles that folder |
| `findRecordingFolders(root, recursive)` (static) | every folder it claims under a root |

Optional: `supportsRandomAccess()` + `readWindowUV(sampleOffset, nSamp)`; `readDigitalEvents(EventLabelField=)` (the default reads one channel through `readData`); `siRecordingSpec()` for sorting.

### Skeleton

```matlab
classdef MyReader < EphysReader                  % pipeline/@MyReader/MyReader.m
    properties (Constant)
        Kind = "my"
    end
    methods
        function obj = MyReader(folder)
            arguments
                folder (1,1) string = ""
            end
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
        folders = findRecordingFolders(root, recursive)
    end
end
```

### Registering it

```matlab
EphysReader.register("MyReader");     % once per MATLAB session, before scanning
EphysReader.readerClasses()
```

The registry is a session-scoped list: the built-in readers are asked first, then the registered ones, so a new reader cannot take over folders `IntanReader` or `BinaryReader` already claim. Register it in your `startup.m` or at the top of your scripts. `forFolder` catches any error a reader throws and turns it into an `EphysReader:ReaderFailed` warning, so a broken `claims` silently means "not mine".

### Making sorting work

`runSpikeInterface` writes `Reader.siRecordingSpec()` into `si_config.json`, and `run_si_ks4.py` understands two shapes: `"intan"` and `"binary"`. Either return a binary-shaped spec (the file, dtype, channel count, rate, gain and offset — what `BinaryReader` does), or add a branch to the driver's `load_recording`.

### Testing it

Model the test on section 19 of `test_EphysDataset.m`, which covers the registry and `BinaryReader`: identical microvolts through `readData`, `streamPlan` + `readChunkUV` and `readWindowUV`, discovery, and `siRecordingSpec`. Note that the same suite asserts that only the built-in readers are registered, so register yours inside your own test and unregister or run it separately.

Also keep reader caches `Transient`: a dataset (with its reader) is serialized to parallel-pool workers.

## Adding an export target

1. **Packaging class.** Write `@<Target>Export/<Target>Export.m` as a static class that builds the structures that toolbox documents. It must not call the other targets' classes: the rule is that export targets share no code.
2. **Dataset method.** Add `@EphysDataset/export<Target>.m` next to `exportChronux.m` / `exportFieldTrip.m`: the same options, the default file `<outputFolder>/<Name>_<target>.mat`, the `:Exists` error unless `Overwrite`, `in = resolveExportInputs(obj, opts, 'export<Target>')` for the neutral inputs (extract files, signal subset, events, units, detected spikes), an `export` provenance struct, then `EphysDataset.saveAtomically`. Return `file`, `bytes`, `seconds`, `signals`, `nUnits` and `sources` — the runner's message reads `signals` and `nUnits`.
3. **Config.** Add the format to the allowed list in `validate.m` and handle it in `exportOptions`.
4. **Runner.** `plan.m` already loops over `Export.Formats` and makes `export:<fmt>` rows; add an `outputPathFor` case and a branch in `runExport.m`'s `switch fmt` (its `otherwise` raises `EphysPipeline:BadFormat`).
5. **Generated scripts.** `EphysPipelineScript`'s export block is an `if fmt == "chronux" … else exportFieldTrip`. **A third format would silently call the FieldTrip exporter**: change it to a `switch` when you add one.
6. **GUI.** Add a checkbox in `buildExportTab.m` and handle it in `gatherExportSection.m` / `applyExportSection.m`, plus a branch in `flowChartHTML.m`.
7. **DatasetOutputs.** Teach `classifyMat` to recognize the new file by a distinctive variable signature, checked **before** the generic kinds, and add the kind to the lists in the step recipe above.
8. **Tests.** A structure test like `test_FieldTripExport.m`, plus rows in `test_EphysPipeline`, `test_EphysPipelineScript` and `test_DatasetOutputs`.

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

Follow the GUI part of the step recipe, minus the config section: create the tab in `buildUI.m` (and `TabList`), write `build<X>Tab.m`, add a `case obj.Tab<X>` to `syncTabStrip.m` (utility tabs are `"neutral"`), and add any hint to `onTabChanged.m`. Use `obj.datasetPicker(parent)` for a Dataset box so the tab joins the shared active-dataset model.

## Before you commit

1. `cd pipeline; run_all_tests` — every suite, no Python and no real data needed ([Testing](Testing)).
2. Update the in-repository docs under `documentation/` and this wiki.
3. Keep the design rules in [Architecture](Architecture#design-rules): no Intan above the reader layer, no shared code between export targets, source data read-only, no backwards-compatibility shims.

## Known rough edges

- `enabledSteps()` always contains `probe` (its section has no `Enabled` field), so the app's "No step is enabled" paths cannot fire.
- `test_EphysPreprocessingApp.m` hard-codes the number of tabs, dataset pickers and flow-chart cards.
- The standalone generated script's behavior block does not pair trials, unlike a pipeline run.
