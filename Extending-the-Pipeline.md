Recipes for the four things people usually add: a pipeline step, an acquisition reader, an export target and a Kilosort4 parameter. Each lists every place that has to change, in order. Read [Architecture](Architecture) first for the layers and the rules these recipes keep.

All paths are relative to `pipeline/`, except those that start with `documentation/` or `tools/` (relative to the repository root).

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
| `run<Step>.m` (new) | model it on `runExport.m`: options `Datasets` and `DryRun`; per dataset, check `CancelRequested` first and add a `"cancelled"` row; add `"skipped"` rows when the output exists and `Overwrite` is off; add a `"dry run"` row under `DryRun`; report each dataset as it begins it (`obj.progress(step, d.Name, k, n, 0, 1, msg)`) and pass the dataset method a progress lambda whose fraction only grows (`run()` already sends the step's `"starting"` event); pass it `Provenance=obj.provenance()`, so the output records the code, the config and the run id; on success `addResult(step, name, "done", msg, file, seconds)`; catch `EphysPipeline:Cancelled` to add a cancelled row and continue, and any other error to add an `"error"` row; rethrow `Cancelled` after the loop when `CancelRequested` |
| `run.m` | add `case "<step>"` to the dispatch. The run record, the saved script and the provenance need nothing more |
| `plan.m` | add `case "<step>"` producing one row per output with the standard statuses (`ready`, `exists: skip`, `exists: overwrite`, `no recording files`, `error: …`). Rows whose status starts with `error` or `duplicate` block a run. A row that reads sorted units passes `true` as the local `add`'s last argument (`units`), so the unit identity and label-collision checks cover it |
| `EphysPipeline.m` | add an `outputPathFor` case (use `"<step>:<variant>"` keys when a step writes several kinds of file), and add the section's `OutputDir` to `outputsFor`'s search folders |

The dataset method that does the work takes `Provenance=` (`[]` = make one with `ephysProvenance()`) and stores it in its output (`conversion.provenance` or `export.provenance` in a `.mat`, `provenanceForJson` in a JSON file). If it reads the recording, it applies the common reference and the artifact periods as the other steps do (`EphysDataset.prepareReference`, `artifactIntervalsForStep`): every step reads the recording the same way ([Architecture](Architecture#design-rules)).

### 3. Generated scripts (`@EphysPipelineScript/`)

- Add `'<step>', "pipe.run<Step>();"` to the `calls` map. The compact generator indexes it for every entry of `StepNames`, so a missing entry errors.
- Add a standalone block in step order, wrapped in the local `stepHeader` / `stepFooter`, writing values with `structLiteral` / `literal`. It must call `EphysDataset` methods and the config's option builders directly: the standalone script must never mention `EphysPipeline` or `pipe.`, and a test enforces that. Every run saves this script as `<Root>/pipeline_<name>.m` (`Project.SaveScript`), so the block must reproduce what `run<Step>` does.

### 4. GUI (`@EphysPipelineApp/`)

| File | Change |
| --- | --- |
| `EphysPipelineApp.m` | add `Tab<X>`, the tab's control properties, `Run<X>CheckBox`, and declarations for `build<X>Tab`, `gather<X>Section`, `apply<X>Section`. Each declaration must match its method file's `function` line in inputs and outputs: MATLAB only notices a mismatch when the method is called, and `test_ClassdefDeclarations` checks them all |
| `buildUI.m` | create the tab, add it to `TabList` in strip order, call its builder, and add its main buttons to `styleButtons`' colour roles. The strip is sized for 15 tabs at 77 px in the default 1240 px window: a 16th needs narrower buttons or a wider window. Each strip button shows `pipeline/icons/tabs/<title>.svg` (the title in lower case without spaces): add one |
| `build<X>Tab.m` (new) | model it on `buildExportTab.m`: a bold **Enable** checkbox, controls whose callbacks call `onConfigChanged` (or an `on<X>ControlsChanged` that syncs enable states first), a targets table, **Run this step** → `onRunStep("<step>")` and **Refresh plan** → `refreshStepPlan`. Single-dataset controls use `obj.datasetPicker(parent)` |
| `gather<X>Section.m`, `apply<X>Section.m` | gather starts from `obj.Config.<X>` so fields without controls survive; apply normalizes first, then sets every control |
| `gatherConfig.m`, `applyConfig.m` | one line each |
| `syncStepEnableStates.m` | mirror the Enable box and the Run-tab checkbox |
| `syncTabStrip.m` | add `case obj.Tab<X>` → `stepState(issues, "<step>", cfg.<X>.Enabled)` |
| `buildRunTab.m` | add the checkbox through the local `mirror` helper and grow the grid |
| `refreshStepPlan.m`, `onTabChanged.m` | add the table case and the tab's status hint |
| `helpURL.m` | map the tab to its wiki page (the Help menu opens it; the app test requires one distinct page per tab). The tab pages are generated from `documentation/EphysPipelineApp.md`: write the tab's `## <Tab>` section there and add its page to `tools/wiki/pages.json` (and `_Sidebar.md`); `tools/wiki/test_gen_pages.py` checks that every `page#anchor` `helpURL` opens exists |
| `@PipelineDiagram/detail.m`, `overview.m` | the Diagram tab's pages (the app's `flowChartHTML` / `flowOverviewHTML` call them): add the step's branch (a `<step>Tree(cfg, ...)` builder in `detail.m`, a node in `overview.m`'s `stepNodes` and its arrows in `edgeList`) and a CSS accent class (`.c-<step>`, in each file's `css`). Each box names the app controls behind it by property name (`ExpEnableCheckBox`); `onFlowNavigate` opens the tab that holds them, so it needs no change |
| `resetRunDiagram.m` / `runDiagramHTML.m` | the Run tab's run diagram draws one box per step in `StepNames`. `resetRunDiagram` lists the boxes' `titles` and, in its local `stepWhat`, what each step does, both hard-coded in `StepNames` order: add the step to both |

`onRunStep` is generic. Note that `run(Steps=...)` runs a step even when it is disabled, while `validate` only checks enabled sections.

### 5. Outputs and tests

- `@DatasetOutputs/DatasetOutputs.m`: for a new kind of file, add it to `Kinds`, `PathProps` and `Pinned`, add its dependent property with its getter/setter, add a `load` case, and teach `refresh` to find it: a `.mat` through `classifyMat`, by its variables (check for it before the generic kinds); another file type through a listing of its own, as the `kcsd` (`.npz`, by its `meta` member) and `nwb` (`.nwb`, by its notes) kinds do. Give the file a provenance struct with a `dataset` field, which is how files are matched to datasets.
- `planLocalCleanup.m`: for the Clean up tab to remove the new files with their step, add the step to the `Remove` kinds and map the new `DatasetOutputs` kind to it in the local `outputWhat` and `nameKind`.
- Tests: `test_EphysPipelineConfig` (step order, the option builder, validate), `test_EphysPipeline` (plan rows, the step's output equals a direct call, skip and dry-run behavior), `test_EphysPipelineScript` (both scripts), `test_EphysPipelineApp` (it has hard-coded counts for tabs and dataset pickers — update them), `test_Provenance` (the output carries the run), `test_DatasetOutputs`, and `makeSyntheticProject` if the generated config should enable the step. `test_ClassdefDeclarations` checks the new declarations as they are.

## Adding an acquisition reader

A reader knows one on-disk format and returns the universal data struct. Nothing above it changes.

### The contract

`EphysReader` fills these protected properties: `Folder`, `Name`, `RecordingFormat` (`"unknown"` means "not a recording"), `Files`, `NumFiles`, `Options` (the reader options), `Fs`, `NumChannels`, `ChannelNames`, `NativeNames`, `ChannelNumbers` (0-based hardware numbers, reported with the sorted units; not what a probe's `chanMap` indexes, which is `.bin` rows; unique, or use `EphysReader.checkChannelNumbers`, which falls back to positions with a warning), `DigInNames`, `DigInNativeNames` (equal to `DigInNames` when the format has no custom names), `Duration`, `AcqDate`, `PerFile` (at least `name` and `numAmplifierSamples` per entry; `NumSamples` is their sum).

| Member | Must do |
| --- | --- |
| constructor `Reader(folder, options)` | `options` is the config's `Acquisition` section (default `struct()`); store it in `Options` and read only your own sub-struct (`EphysReader.readerOptions(options, "MyFormat")`). An empty reader must be constructible |
| `Kind` (constant) | a short string stored in the manifest, e.g. `"intan"`, `"binary"`, `"openephys"`, `"tdt"` |
| `discoverFiles()` | inventory the folder: `Files`, `NumFiles`, `RecordingFormat`, `AcqDate` |
| `refreshMetadata()` | header-only metadata; no amplifier data read |
| `streamPlan(Files=, MaxChunkSamples=)` | the chunks to stream: `kind`, `name`, `file`, `sampleOffset` (global, 0-based), `nSamples`. A `NaN` sample count forces serial processing |
| `readChunkUV(chunk)` | one chunk as `[nSamples x nChannels]` double **microvolts**, all channels; empty means "skip this chunk" |
| `readData(...)` | the whole recording as the universal struct, accepting `Files`, `KeepChannels`, `IncludeADC`, `IncludeAux`, `Concatenate`, `ProgressFcn`, `Precision`. Key `events` by each line's **native** name (`EphysReader.eventKey`) and return `digInNames` / `digInNativeNames`; `EphysDataset` does the naming (`LabelField`, `LineNames`) |
| `claims(folder)` (static) | true when this reader handles that folder |
| `findRecordingFolders(root, recursive, options)` (static) | every folder it claims under a root; with `recursive` false, only the root and the folders directly in it |

Optional: `supportsRandomAccess()` + `readWindowUV(sampleOffset, nSamp)` (the spike detector's context, the Visualize tab's windows); `readDigitalEvents(ProgressFcn=)` (the lines without the amplifier data; the default reads one channel through `readData`); `storageFormat()` (how the samples are stored: `gainUV`, µV per stored unit per channel, `class` and `offset`; the default knows nothing, and the `.bin` then gets the default scale, see [Making sorting work](#making-sorting-work)).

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

The registry is a session-scoped list: the built-in readers (`IntanReader`, `BinaryReader`, `OpenEphysReader`, `TDTReader`) are asked first, then the registered ones, so a new reader cannot take over folders a built-in reader already claims. `EphysReader.forFolder(folder, Options=)` builds the first claimant as `Reader(folder, options)`. Register it in your `startup.m` or at the top of your scripts. `forFolder` catches any error a reader throws and turns it into an `EphysReader:ReaderFailed` warning, so a broken `claims` silently means "not mine".

### Making sorting work

A reader needs nothing extra to be sorted: `EphysDataset.runKilosort` streams the recording into a `.bin` through `streamPlan` / `readChunkUV` (`toBin`, the artifact periods erased and the common reference subtracted) and runs Kilosort4 on that file, so every reader sorts the same way and the Python environment never reads the recording. The probe's `chanMap` indexes `.bin` rows, not `ChannelNumbers`.

Override `storageFormat()` so the `.bin` keeps the recording's resolution. `EphysDataset.binScale` writes it at 1 / `gainUV` units per µV when every channel has the same gain and the samples map one-to-one onto `int16` (`int16` with offset 0, `uint16` with offset 32768, or `int8`): the `.bin` then holds the recording's own integers. Otherwise, or without the override, the `.bin` gets the default 1/0.195 units per µV and the sidecar's `scale_source` says why.

### Testing it

Model the test on `test_BinaryReader.m` (a `matlab.unittest.TestCase` class: `readDigitalEvents` from the digital file alone, `readData`, `Files`, `streamPlan`), on section 19 of `test_EphysDataset.m` (the registry and `BinaryReader`: identical microvolts through `readData`, `streamPlan` + `readChunkUV` and `readWindowUV`, discovery, the manifest's `reader`), and on `test_OpenEphysReader.m` and `test_TDTReader.m`, which write recordings with fixture writers in `pipeline/private/` (`writeOpenEphys*`, `writeTDTBlock`, `writeTDTStream`) and check exact samples, discovery (recursive and not), reader options, line naming and a run through `EphysPipeline`. `test_BinScale` checks the `.bin` scale each storage gives. Note that `test_EphysDataset` asserts that only the built-in readers are registered, and a registration lasts for the MATLAB session (there is no unregister), so a suite that registers yours must run in a session of its own, or after `test_EphysDataset`.

To have synthetic recordings in the new format, add a `Format` to `makeSyntheticRecording` (and `makeSyntheticProject`, which sets the config's `Project.NamePattern` and `Signals.LineNames` for it): the generator writes the same data in every format, which is how the readers are tested against each other.

Also keep reader caches `Transient`: a dataset (with its reader) is serialized to parallel-pool workers.

## Adding an export target

`EphysPipelineConfig.ExportFormats` is the one list of formats (`"chronux"`, `"fieldtrip"`, the event-organized `"epochs"`, `"kcsd"` for kCSD-python and `"nwb"` for Neurodata Without Borders); each has an `EphysDataset.export<Format>` method. `exportEpochs` is the model for a format with settings of its own, `exportKCSD` for a file that is not a `.mat` (a NumPy `.npz`), `exportNWB` for a file written by Python (MATLAB stages the data, `nwb_export.py` writes it with pynwb).

1. **Packaging code.** For a toolbox format, write `@<Target>Export/<Target>Export.m` as a static class that builds the structures that toolbox documents (like `FieldTripExport` and `KCSDExport`). It must not call the other toolboxes' classes: the rule is that toolbox formats share no code. A format written by Python gets a driver of its own next to `nwb_export.py` ([Python drivers](Python-Drivers)).
2. **Dataset method.** Add `@EphysDataset/export<Target>.m` next to the other `export*.m`: the same options (`File`, `Extract`, `Signals`, `Units`, `Groups`, `UnitQuality`, `Detected`, `Sources`, `Events`, `Overwrite`, `MatVersion`, `Provenance`), the default file `<outputFolder>/<Name>_<target>.mat`, the `:Exists` error unless `Overwrite`, `in = resolveExportInputs(obj, opts, 'export<Target>')` for the neutral inputs (extract files, signal subset, events, units with their quality metrics, detected spikes), an `export` struct with the provenance (`Provenance=`, else `ephysProvenance()`), then `EphysDataset.saveAtomically` (another file type: write `~<name>.partial.<ext>` and rename it, as `exportKCSD` does). Return `file`, `bytes`, `seconds`, `signals`, `nUnits` and `sources`. The runner reads a dataset's inputs once and hands them to every format as `Extract=`, `Units=`, `Detected=` and `Sources=`, so the method must take them that way too.
3. **Config.** Add the format to `EphysPipelineConfig.ExportFormats` (validation checks `Export.Formats` against it). Format-specific settings go in the `Export` section, with a prefix (like `Epoch*`) or as a sub-struct (like `Export.NWB`), a `validate.m` block guarded by `any(E.Formats == "<target>")`, and a branch in `exportOptions(e, fmt)` that maps them to the method's option names.
4. **Runner.** `plan.m` already loops over `Export.Formats` and makes `export:<fmt>` rows (add a note there if the format has settings worth showing); add an `outputPathFor` case (`"export:<target>"`) and a branch in `runExport.m`'s `switch fmt` (its `otherwise` raises `EphysPipeline:BadFormat`). Its result message reads `signals` and `nUnits`; add a branch for a format that reports something else, as `kcsd` and `nwb` do.
5. **Generated scripts.** Add a `case` to the `switch fmt` in `EphysPipelineScript`'s export block (its `otherwise` errors on an unknown format).
6. **GUI and diagram.** Add a checkbox in `buildExportTab.m` (and controls for its settings) and handle it in `gatherExportSection.m` / `applyExportSection.m`. Add the format's output to the Diagram: the `exportTree` of `@PipelineDiagram/detail.m` and the export node's outputs in `overview.m`.
7. **DatasetOutputs and Clean up.** Teach `DatasetOutputs` to find the new file: `classifyMat` by a distinctive variable signature, checked **before** the generic kinds, or a listing of its own for another file type; add the kind to the lists in the step recipe above, and map it to the `export` step in `planLocalCleanup.m` (`outputWhat`, `nameKind`).
8. **Tests.** A structure test like `test_FieldTripExport.m`, `test_EventEpochs.m`, `test_KCSDExport.m` or `test_NWBExport.m`, plus rows in `test_EphysPipelineConfig`, `test_EphysPipeline`, `test_EphysPipelineScript`, `test_DatasetOutputs` and `test_UnitQuality` (exports carry the quality metrics).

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

`run_ks4.py` passes Kilosort4 only the keys its `RECOGNIZED_SETTINGS` or `run_kilosort` takes, and drops and logs any other. A setting for the pipeline itself, not Kilosort4 (like `shank_spacing`, which `runKilosort` takes out to sort with the shanks moved apart), must be taken out before the settings reach Kilosort4, and listed in the driver's `DRIVER_KEYS` if it stays in `settings.json` ([Python drivers](Python-Drivers#run_ks4py), [Kilosort4 notes](Kilosort4-Notes)). Check a parameter against the installed Kilosort4's own source: its documentation does not settle every one.

## Adding a GUI tab without a step

Follow the GUI part of the step recipe, minus the config section: create the tab in `buildUI.m` (and `TabList`, with its icon in `pipeline/icons/tabs/`), write `build<X>Tab.m`, give it a page (a `## <Tab>` section of `documentation/EphysPipelineApp.md`, an entry in `tools/wiki/pages.json`) and map it in `helpURL.m`, and add any hint to `onTabChanged.m`. `syncTabStrip.m` shows a tab without a case of its own as `"neutral"`, as the Visualize and Review tabs are; add a case for a busy or warning state. The Copy, Synthetic and Clean up tabs are the models. Use `obj.datasetPicker(parent)` for a Dataset box so the tab joins the shared active-dataset model, `TableSort` for a table whose sort should survive a refresh, and `AppPrefs` (through `savePreferences` / `loadPreferences`) for anything the tab remembers; a Windows-only feature checks `platformSupport` first, and a folder or file opens through `openInSystem`. Then update `test_EphysPipelineApp`'s tab count (15).

## Before you commit

1. Run the suites that cover the change, or all of them: `cd pipeline; run_all_tests` runs every suite in `pipeline/` and `analysis/` through `matlab.unittest`, no Python and no real data needed, and `run_all_tests(["test_EphysPipeline" "test_EphysPipelineApp"])` runs some ([Testing](Testing)). After a change to `documentation/`, `pages.json` or `helpURL.m`, also run `python tools/wiki/test_gen_pages.py`.
2. Update the docs: `documentation/` (the wiki's prose pages are generated from it by `tools/wiki/gen_pages.py`, so edit it there, never on the generated page), the hand-written wiki pages such as this one, and `CHANGELOG.md`'s `[Unreleased]` section.
3. Keep the design rules in [Architecture](Architecture#design-rules): no acquisition system above the reader layer, no shared code between toolbox export formats, source data read-only, `pipeline/` never depending on `analysis/`, no backwards-compatibility shims.

## Known rough edges

- `enabledSteps()` always contains `probe` (its section has no `Enabled` field), so the app's "No step is enabled" check in `runPipeline` cannot fire.
- `test_EphysPipelineApp.m` hard-codes the number of tabs (15) and dataset pickers (8), and checks that the Help menu gives every tab a page of its own.
