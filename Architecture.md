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
    RD["EphysReader<br/>IntanReader · OpenEphysReader · BinaryReader · yours"]
    FILES[("recording files")]
    OUTS[("outputs: .mat, .json, kilosort4/")]
    PY["Python drivers<br/>run_si_ks4.py · run_ks4.py · probe_tool.py"]
    EXP["export formats (ExportFormats)<br/>ChronuxDataset · FieldTripExport · eventEpochs · …"]
    OUT2["DatasetOutputs · DatasetTracker<br/>find and load what exists"]
    ANA["analysis/<br/>EphysAnalysisApp · Runner · Script"]
    APP --> CFG
    USR --> CFG
    SCR --> CFG
    CFG --> PIPE --> PRJ --> DS --> RD --> FILES
    DS --> OUTS
    DS --> PY
    DS --> EXP --> OUTS
    OUTS --> OUT2
    OUT2 --> ANA
    APP -.single-dataset actions.-> DS
    APP -.Open analysis app.-> ANA
```

| Layer | Responsibility | Does not |
| --- | --- | --- |
| **Reader** | know one on-disk format and return the universal data struct | know anything about processing |
| **EphysDataset** | all processing for one recording, and its manifest | know about other recordings or the GUI |
| **EphysProject** | discover recordings, refresh metadata and manifests, dataset keys | run steps |
| **EphysPipeline** | run a config's steps over selected datasets, report and cancel | hold settings of its own |
| **EphysPipelineConfig** | every setting, validation, and the option structs the steps pass down | touch the filesystem except to load/save itself |
| **EphysPreprocessingApp** | edit one config, choose datasets, show progress, keep per-dataset associations | duplicate any processing logic |
| **analysis/** | draw quick-look figures and reports from the outputs, with its own config, runner, scripts and GUI | write into the pipeline's outputs, or be needed by anything in `pipeline/` |

## Design rules

These are deliberate constraints. Keep them when you change the code.

1. **The core is acquisition-agnostic.** Nothing above the reader layer may depend on Intan or Open Ephys. New systems arrive through `EphysReader` subclasses (as `OpenEphysReader` did) or the universal binary format, and everything above works on the universal data struct. Reader-specific settings travel as opaque reader options (the config's `Acquisition` section); each reader reads only its own sub-struct.
2. **Export formats stay separate.** `EphysPipelineConfig.ExportFormats` is the one list of formats, each with its own `EphysDataset.export<Format>` method. The toolbox exporters (Chronux and FieldTrip so far) take the same neutral inputs but share no code with each other, and no toolbox's output is derived from another's. Add a new format as its own packaging code ([Adding an export target](Extending-the-Pipeline#adding-an-export-target)).
3. **Source data is read-only.** Recording files are never modified. The pipeline writes into a recording folder only its `<Name>_manifest.json` and, for Open Ephys sessions in `"separate"` mode, the part folders. Artifacts are silenced in the *copy* that Kilosort4 sorts (the SpikeInterface recording, or the `.bin`), never in the source.
4. **One config drives everything.** The GUI, `EphysPipeline` and generated scripts share `EphysPipelineConfig`, so a run is reproducible from a saved file. Per-recording state that is not a setting (probe, exclusions, manual artifacts, associations, approved cuts) lives in each dataset's manifest instead.
5. **The app holds no business logic.** Every GUI action calls the same methods a script would.
6. **No backwards compatibility.** Config keys, output shapes and method options change cleanly, with callers, tests and docs updated in the same change. There are no shims or migrations.
7. **Outputs are written atomically**, so an interrupted or failed run never leaves a complete-looking file.
8. **`analysis/` depends on `pipeline/`, never the reverse.** The preprocessing app's only link to it is **File → Open analysis app...**, which says so when the folder is not on the path.

## Repository layout

| Path | Contents |
| --- | --- |
| `pipeline/@<Class>/` | one folder per class: the classdef plus **one file per method**, and a `private/` folder for helpers |
| `pipeline/*.m` | standalone functions: Epsych2 readers and `stitchEpsychSessions`, the session copy (`findCopySessions`, `copySessions`, `stitchCopySessions`, and the `CopySchedule` class), the local clean up (`planLocalCleanup`, `runLocalCleanup`), `unitTable`, `parseNameTokens`, JSON and `.npy` I/O, synthetic-data generators, `run_all_tests` |
| `pipeline/*.ps1` | PowerShell helpers the app launches detached: `copy_engine.ps1` (one batched robocopy per session folder for a background copy) and `resource_monitor.ps1` (the Run tab's CPU / memory / disk / GPU samples) |
| `pipeline/private/` | fixture builders shared by the tests and the synthetic generators, including the Open Ephys writers (`writeOpenEphysBinary`, `writeOpenEphysLegacy`, `writeOpenEphysNWB`) |
| `pipeline/probes/` | probe maps and their Kilosort4 parameter files |
| `pipeline/pipeline_configs/` | starting-point configs |
| `pipeline/test_*.m` | the pipeline's test suites ([Testing](Testing)) |
| `pipeline/@EphysDataset/*.py`, `pipeline/@EphysPreprocessingApp/probe_tool.py` | the Python drivers ([Python drivers](Python-Drivers)) |
| `analysis/` | the analysis module: `@EphysAnalysisConfig`, `@EphysAnalysisRunner`, `@EphysAnalysisScript`, `@EphysAnalysisApp`, the compute / render / report functions, and `analysis/test_*.m` |
| `vendor/` | snapshots of general-purpose utilities from another repository (the Visualize tab's `MultiChannelViewer`, `KeyMap`, `Manifest`, `parfor_progress`) |
| `toolboxes/chronux/` | a bundled copy of Chronux |
| `documentation/` | the in-repository reference docs |
| `tools/wiki/` | how this wiki is updated: `gen_api.py` (the API pages' reference sections, from the `.m` sources), `check_links.py`, `wikiScreenshots.m` (the app screenshots) and a README with the workflow |

A class's methods are declared by signature in the classdef and defined in their own files. `EphysPreprocessingApp` follows the same pattern with about 250 method files, `EphysAnalysisApp` with about 75.

A design proposal for running the pipeline as queued jobs on a remote machine (`documentation/remote-jobs.md`) is **not implemented**; nothing on these pages depends on it.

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
    loop each enabled step
        P-->>U: progress event (dataset "", index 0, "starting")
        loop each selected dataset
            P->>D: the step's method (toMat, spikesToMat, runSpikeInterface or runKilosort, export<Format>, ...)
            D-->>P: result struct
            P->>P: addResult + progress events
        end
    end
    P-->>U: Results table
```

Steps run in a fixed order: `probe`, `behavior`, `artifacts`, `sorting`, `signals`, `spikes`, `export`. Each has a config section, a plan case, a `run<Step>` method and (for most) a GUI tab. Every step sends a `"starting"` event and then reports each dataset as it begins it, so a listener (the Run tab's bars and run diagram) sees every step, even one that reports nothing else.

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
| `fcn(evt)` — `step`, `dataset`, `index`, `count`, `done`, `total`, `message` | `EphysPipeline.ProgressFcn` | the step is `(max(index,1) − 1 + done/total) / count` done and never goes back; `index = 0` marks a step's start; throwing from it is how cancellation works |
| `fcn(i, n, name)` before item *i* | `EphysProject.refresh`, readers' `readData`, `detectSpikes`, `artifactIntervals`, `analyzeArtifacts` | in parallel mode it is called **after** each chunk, as `(nDone, n, name)` |
| `fcn(nDone, nTotal, message)`, ending with `(nTotal, nTotal, "Done")` | `deriveSignals`, `toMat`, `spikesToMat`, `intan2matlab` | |

The synthetic generators use `fcn(fraction, message)`, and `copySessions` uses `fcn(fraction, message, info)`, where `info` says what the fraction is made of (phase, session, sessions, bytes). `EphysAnalysisRunner` has its own `ProgressFcn` and `cancel()`. Long operations also take `CancelFcn()` and `LogFcn(msg)`.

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
| **Runs** | `runPipeline` builds an `EphysPipeline` over the app's project, sets `ProgressFcn`/`LogFcn`, and runs synchronously; `onPipelineProgress` updates the Run tab's bars and, when it is shown, the run diagram (`resetRunDiagram` / `updateRunDiagram` / `refreshRunDiagram` feed an HTML page, `runDiagramHTML`). `drawnow limitrate` in the progress handler is what lets **Cancel** be clicked |
| **Background sorting** | the pipeline starts at most `Sorting.MaxConcurrent` runs at once (`sortingSlot` / `waitForSortingSlot`, each run on the least-used of `Sorting.Devices`) and hands each launched run to the app (`LaunchFcn`), which appends it to `KSRuns`. With **Queue the waiting runs**, the pipeline only writes the run files and hands the prepared runs over (`QueueFcn` → `KSQueue`). A 3 s timer (`pollKSRuns`) tails each log, reads `ks4_status.json` (`EphysDataset.sortRunState`, with the `ks4_exit.txt` marker), rewrites the manifest, restates the run's result row (`markKSResult`), starts queued runs as slots free (`launchSorting`) and refreshes the table. **Stop runs...** ends a running run through `EphysDataset.stopSortRun` (its processes killed, its status written as `cancelled`) |
| **Background copy** | `copySessions(..., Background=true)` starts `copy_engine.ps1` detached and returns a job; a timer (`pollCopyJob`) calls `copySessions(job)` to read what the engine reported, and `finishCopyRun` takes over at the end. Scheduled copies run the same function from Windows Task Scheduler (`CopySchedule`) |
| **Resource monitor** | `resource_monitor.ps1` runs detached and overwrites a small `sample.json` every 2 s; a timer reads it only while the Run tab is showing |
| **Preferences** | `loadPreferences` / `savePreferences` handle only what is not part of a config |

File-naming conventions inside `@EphysPreprocessingApp`: `build*Tab.m` construct UI, `gather*Section.m` / `apply*Section.m` bind the config, `on*.m` are callbacks, `refresh*` / `sync*` update state. Tests drive the app by calling these methods directly ([Testing](Testing#testing-the-app-headlessly)).

## The analysis module

`analysis/` turns the pipeline's outputs into quick-look figures (PSTHs with rasters, evoked potentials, firing rates, tuning curves, heatmaps, probe maps, unit correlation matrices) and HTML / PDF reports. It reads only what `DatasetOutputs` finds, so it works on a folder of processed files without the recordings. It mirrors the pipeline's shape in three layers, each usable without the next:

| Layer | Pipeline counterpart | What |
| --- | --- | --- |
| functions (`loadAnalysisSource`, `eventRef`, `epochWindow`, `trialSelection`, `epochTable`, `spikePSTH`, `evokedPotential`, `render*`, `exportFigure`, `writeHtmlReport`, …) | `EphysDataset` methods | load a dataset's source, align to any digital line, select and group trials by Epsych2 parameters, compute, render, export, report |
| [`EphysAnalysisConfig`](API-EphysAnalysisConfig) | `EphysPipelineConfig` | value class, JSON `ephys-analysis-config` v1: the source, default alignment, the list of plots, export and report settings ([Analysis configs](Analysis-Configs)) |
| [`EphysAnalysisRunner`](API-EphysAnalysisRunner) | `EphysPipeline` | `plan` (dataset × plot, with the reason a plot is skipped), `run`, `cancel`; one compute path (`computePlot`) shared by the app's preview and the exports |
| [`EphysAnalysisScript`](API-EphysAnalysisScript) | `EphysPipelineScript` | compact and standalone scripts; the tests require both to write pixel-identical figures |
| [`EphysAnalysisApp`](API-EphysAnalysisApp) | `EphysPreprocessingApp` | the GUI over the runner: Data, Alignment, Plots, Export and Log tabs ([Analysis app](Analysis-App)) |

The same rules apply: the app holds no logic the runner lacks, the config round-trips through JSON exactly, and its test suites run headless on a synthetic project ([Testing](Testing#what-each-suite-covers)). Scripting: [Analysis scripting](Analysis-Scripting).

## Where to look

| To change | Start at |
| --- | --- |
| a step's settings or defaults | `@EphysPipelineConfig/defaults.m`, then `validate.m` |
| what a step does | `@EphysPipeline/run<Step>.m` and the `EphysDataset` method it calls |
| what a run reports | `@EphysPipeline/plan.m` (statuses) and `run<Step>.m` (`addResult`) |
| reading a format | `@IntanReader`, `@OpenEphysReader`, `@BinaryReader`, and `@EphysReader` for the contract |
| an export format | `EphysPipelineConfig.ExportFormats`, `@EphysDataset/export<Format>.m`, `@EphysPipeline/runExport.m` |
| a file's contents | the writer in `@EphysDataset` and [File formats](File-Formats) |
| the sorting pipeline | `@EphysDataset/runSpikeInterface.m` and `run_si_ks4.py` |
| a GUI control | `@EphysPreprocessingApp/build<Tab>Tab.m` and its `on*` callback |
| an analysis figure | `analysis/@EphysAnalysisRunner/computePlot.m` and the `render*.m` function of its kind |
