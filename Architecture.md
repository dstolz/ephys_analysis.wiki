How the code is organized, the rules it follows, and the conventions every class shares. Read this before changing anything; [Extending the pipeline](Extending-the-Pipeline) has the step-by-step recipes.

## Layers

```mermaid
flowchart TD
    subgraph UI["Entry points"]
        APP["EphysPreprocessingApp<br/>GUI: edits a config, shows progress"]
        SCR["generated scripts<br/>EphysPipelineScript"]
        USR["your scripts"]
    end
    CFG["EphysPipelineConfig<br/>settings, JSON, validation"]
    PIPE["EphysPipeline<br/>plan / run / cancel, per-step methods"]
    PRJ["EphysProject<br/>discovery, refresh, keys"]
    DS["EphysDataset<br/>all processing for one recording"]
    RD["EphysReader<br/>IntanReader · BinaryReader · yours"]
    FILES[("recording files")]
    OUTS[("outputs: .mat, .json, kilosort4/")]
    PY["Python drivers<br/>run_si_ks4.py · run_ks4.py · probe_tool.py"]
    EXP["export formats<br/>ChronuxDataset · FieldTripExport · …"]
    OUT2["DatasetOutputs · DatasetTracker<br/>find and load what exists"]
    APP --> CFG
    USR --> CFG
    SCR --> CFG
    CFG --> PIPE --> PRJ --> DS --> RD --> FILES
    DS --> OUTS
    DS --> PY
    DS --> EXP --> OUTS
    OUTS --> OUT2
    APP -.single-dataset actions.-> DS
```

| Layer | Responsibility | Does not |
| --- | --- | --- |
| **Reader** | know one on-disk format and return the universal data struct | know anything about processing |
| **EphysDataset** | all processing for one recording, and its manifest | know about other recordings or the GUI |
| **EphysProject** | discover recordings, refresh metadata and manifests, dataset keys | run steps |
| **EphysPipeline** | run a config's steps over selected datasets, report and cancel | hold settings of its own |
| **EphysPipelineConfig** | every setting, validation, and the option structs the steps pass down | touch the filesystem except to load/save itself |
| **EphysPreprocessingApp** | edit one config, choose datasets, show progress, keep per-dataset associations | duplicate any processing logic |

## Design rules

These are deliberate constraints. Keep them when you change the code.

1. **The core is acquisition-agnostic.** Nothing above the reader layer may depend on Intan. New systems arrive through `EphysReader` subclasses or the universal binary format, and everything above works on the universal data struct.
2. **Export formats stay separate.** Every exporter (Chronux and FieldTrip today) takes the same neutral inputs but shares no code with the others, and no format's output is derived from another's. Add a new format as its own packaging class ([Adding an export target](Extending-the-Pipeline#adding-an-export-target)).
3. **Source data is read-only.** Recording files are never modified. The only file written into a recording folder is its `<Name>_manifest.json`. Artifacts are silenced in the *copy* that Kilosort4 sorts, never in the source.
4. **One config drives everything.** The GUI, `EphysPipeline` and generated scripts share `EphysPipelineConfig`, so a run is reproducible from a saved file. Per-recording state that is not a setting (probe, exclusions, manual artifacts, associations, approved cuts) lives in each dataset's manifest instead.
5. **The app holds no business logic.** Every GUI action calls the same methods a script would.
6. **No backwards compatibility.** Config keys, output shapes and method options change cleanly, with callers, tests and docs updated in the same change. There are no shims or migrations.
7. **Outputs are written atomically**, so an interrupted or failed run never leaves a complete-looking file.

## Repository layout

| Path | Contents |
| --- | --- |
| `pipeline/@<Class>/` | one folder per class: the classdef plus **one file per method**, and a `private/` folder for helpers |
| `pipeline/*.m` | standalone functions: Epsych2 readers, the session copy (`findCopySessions`, `copySessions`, `stitchCopySessions`, and the `CopySchedule` class), `unitTable`, `parseNameTokens`, JSON and `.npy` I/O, synthetic-data generators, `run_all_tests` |
| `pipeline/private/` | fixture builders shared by the tests and the synthetic generators |
| `pipeline/probes/` | probe maps and their Kilosort4 parameter files |
| `pipeline/pipeline_configs/` | starting-point configs |
| `pipeline/test_*.m` | the test suites ([Testing](Testing)) |
| `pipeline/@EphysDataset/*.py`, `pipeline/@EphysPreprocessingApp/probe_tool.py` | the Python drivers ([Python drivers](Python-Drivers)) |
| `vendor/` | snapshots of general-purpose utilities from another repository (the Visualize tab's `MultiChannelViewer`, `KeyMap`, `Manifest`, `parfor_progress`) |
| `toolboxes/chronux/` | a bundled copy of Chronux |
| `documentation/` | the in-repository reference docs |

A class's methods are declared by signature in the classdef and defined in their own files. `EphysPreprocessingApp` follows the same pattern with about 200 method files.

## What a run does, in order

```mermaid
sequenceDiagram
    participant U as caller
    participant P as EphysPipeline
    participant PR as EphysProject
    participant D as EphysDataset
    U->>P: EphysPipeline(cfg)
    P->>PR: EphysProject(root) + refresh()
    PR->>D: per dataset: metadata, applyManifest, writeManifest
    P->>P: applyConfigToDatasets (push shared settings)
    U->>P: run()
    P->>P: validate() then plan()
    loop each enabled step, each selected dataset
        P->>D: the step's method (toMat, spikesToMat, runSpikeInterface, ...)
        D-->>P: result struct
        P->>P: addResult + progress event
    end
    P-->>U: Results table
```

Steps run in a fixed order: `probe`, `behavior`, `artifacts`, `sorting`, `signals`, `spikes`, `export`. Each has a config section, a plan case, a `run<Step>` method and (for most) a GUI tab.

## Conventions

**Error identifiers.**

| Where the code lives | Identifier | Example |
| --- | --- | --- |
| a method in its own file | `Class:method:Reason` | `EphysDataset:detectSpikes:BandAboveNyquist` |
| a method inside the classdef | `Class:Reason` | `EphysPipeline:Cancelled` |
| a standalone function | `function:Reason` | `writeJsonFile:CannotWrite` |
| a shared private helper | the caller's name is spliced in | `EphysDataset:exportChronux:NoExtract` |

**Atomic writes.** `EphysDataset.saveAtomically(file, S, matVersion)` writes `~<name>.partial.mat`, treats any warning from `save` as a failure, checks that every variable is present, then renames. `writeJsonFile` does the same for JSON. Not atomic: `si_config.json`, `settings.json`, the `.bin` sidecar, the digital-events cache and files written by Python.

**Progress callbacks.** Three shapes, by layer:

| Signature | Used by | Notes |
| --- | --- | --- |
| `fcn(evt)` — `step`, `dataset`, `index`, `count`, `done`, `total`, `message` | `EphysPipeline.ProgressFcn` | throwing from it is how cancellation works |
| `fcn(i, n, name)` before item *i* | `EphysProject.refresh`, readers' `readData`, `detectSpikes`, `artifactIntervals`, `analyzeArtifacts` | in parallel mode it is called **after** each chunk, as `(nDone, n, name)` |
| `fcn(nDone, nTotal, message)`, ending with `(nTotal, nTotal, "Done")` | `deriveSignals`, `toMat`, `spikesToMat`, `intan2matlab` | |

The synthetic generators use `fcn(fraction, message)`, and `copySessions` uses `fcn(fraction, message, info)`, where `info` says what the fraction is made of (phase, session, sessions, bytes). Long operations also take `CancelFcn()` and `LogFcn(msg)`.

**Parallel chunk processing.** Two private helpers under `@EphysDataset/private/`:

- `parallelChunkPool(plan, nChan, maxWorkers, copies, who)` decides how many chunks may be in flight. The cap comes from free memory (about five or six copies of a chunk per worker, with a reserve for the client), then the smaller of `MaxWorkers` and the pool size. It refuses thread pools and warns `<Class>:<method>:SerialFallback` when it falls back.
- `mapChunks(fcn, names, Pool=, NumWorkers=, ProgressFcn=)` runs the chunks with `parfeval`, returns them in recording order, cancels outstanding futures when something throws, and unwraps worker errors to the serial identifier.

A step that uses them keeps its per-chunk body in its own private file and returns small results, so little crosses the worker boundary.

**`arguments` blocks** everywhere: `obj (1,1) Class`, then typed positional inputs, then `opts.Name (1,1) type {validators} = default`. Callers use `Name=Value`, or build a struct and expand it with `namedargs2cell`, which is what the config's option builders are for.

**Units, time and channel indexing** are listed in [Scripting overview](Scripting-Overview#conventions); they hold across the whole codebase.

## The app's internals in one page

| Concern | How it works |
| --- | --- |
| **Config binding** | every control's callback runs `onConfigChanged`, which re-gathers the config with `gatherConfig` (one `gather<Section>` per tab), pushes it onto the datasets, syncs enable states and updates the title. `applyConfig` goes the other way and sets the `Applying` flag so callbacks do not fire while controls are filled |
| **Unsaved marker** | `SavedConfigStruct` holds the last saved state; the title shows `*` while `cfg.toStruct()` differs from it |
| **Tab colours** | `syncTabStrip` runs `cfg.validate(CheckPaths=false)` and maps each issue to the tab that edits that field |
| **The active dataset** | `SelectedDatasetIdx`, set only by `selectDataset`, which updates the Dataset menu, every tab's Dataset box (`DatasetPickers`) and the table highlight, and clears views that belonged to the previous dataset |
| **Runs** | `runPipeline` builds an `EphysPipeline` over the app's project, sets `ProgressFcn`/`LogFcn`, and runs synchronously; `drawnow limitrate` in the progress handler is what lets **Cancel** be clicked |
| **Background sorting** | launched runs are appended to `KSRuns` and polled by a 3 s timer (`pollKSRuns`): it tails the log, reads `ks4_status.json`, rewrites the manifest and refreshes the table |
| **Preferences** | `loadPreferences` / `savePreferences` handle only what is not part of a config |

File-naming conventions inside `@EphysPreprocessingApp`: `build*Tab.m` construct UI, `gather*Section.m` / `apply*Section.m` bind the config, `on*.m` are callbacks, `refresh*` / `sync*` update state. Tests drive the app by calling these methods directly ([Testing](Testing#testing-the-app-headlessly)).

## Where to look

| To change | Start at |
| --- | --- |
| a step's settings or defaults | `@EphysPipelineConfig/defaults.m`, then `validate.m` |
| what a step does | `@EphysPipeline/run<Step>.m` and the `EphysDataset` method it calls |
| what a run reports | `@EphysPipeline/plan.m` (statuses) and `run<Step>.m` (`addResult`) |
| reading a format | `@IntanReader`, `@BinaryReader`, and `@EphysReader` for the contract |
| a file's contents | the writer in `@EphysDataset` and [File formats](File-Formats) |
| the sorting pipeline | `@EphysDataset/runSpikeInterface.m` and `run_si_ks4.py` |
| a GUI control | `@EphysPreprocessingApp/build<Tab>Tab.m` and its `on*` callback |
