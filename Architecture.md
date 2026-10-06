How the code is organized, the rules it follows, and the conventions every class shares. Read this before changing anything; [Extending the pipeline](Extending-the-Pipeline) has the step-by-step recipes.

## Layers

```mermaid
flowchart TD
    subgraph UI["Entry points"]
        APP["EphysPipelineApp<br/>GUI: edits a config, shows progress"]
        SCR["generated scripts<br/>EphysPipelineScript"]
        USR["your scripts"]
    end
    CFG["EphysPipelineConfig<br/>settings, JSON, validation"]
    PIPE["EphysPipeline<br/>plan / run / cancel, per-step methods,<br/>provenance, run records"]
    PRJ["EphysProject<br/>discovery, refresh, keys"]
    DS["EphysDataset<br/>all processing for one recording"]
    RD["EphysReader<br/>IntanReader · OpenEphysReader · TDTReader · BinaryReader · yours"]
    FILES[("recording files")]
    OUTS[("outputs: .mat, .npz, .nwb, .json, .bin, kilosort4/, si_*/")]
    PY["Python drivers<br/>run_ks4.py · run_si.py · si_sorters.py · nwb_export.py · probe_tool.py"]
    EXP["export formats (ExportFormats)<br/>ChronuxDataset · FieldTripExport · eventEpochs · KCSDExport · exportNWB"]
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
| **EphysPipelineApp** | edit one config, choose datasets, show progress, keep per-dataset associations | duplicate any processing logic |
| **analysis/** | draw quick-look figures and reports from the outputs, with its own config, runner, scripts and GUI | write into the pipeline's outputs, or be needed by anything in `pipeline/` |

Around them sit smaller apps and helper classes, each usable on its own:

| Piece | What |
| --- | --- |
| [`ProbeDesignerApp`](API-ProbeDesignerApp), [`ChannelMapperApp`](API-ChannelMapperApp) | build a Kilosort4 probe `.json`: from probeinterface, or by mapping probe sites through the package and headstage to recording rows (`ChannelMap`, `HardwareBank`, the bank in `pipeline/hardware`), with a `<probe>.chanmap.json` sidecar. `probeMapProblems` / `writeProbeMap` check and write maps as Kilosort4 4.1.7 reads them |
| [`ManifestViewerApp`](API-ManifestViewerApp) | one dataset's manifest, its paths checked on disk (**Dataset → View manifest...**) |
| [`EphysTraceSource`](API-EphysTraceSource), [`EphysTraceViewer`](API-EphysTraceViewer), [`EphysTraceEnvelope`](API-EphysTraceEnvelope) | the Visualize tab: a window of the recording, the Sorting `.bin` or a derived signal; stacked lanes with sorted units and detected spikes over them; a min / max envelope for views wider than one read, built in the background and cached as `<Name>_envelope_<what>.dat` |
| `PipelineDiagram` | draws a config as an HTML page (`detail`, `overview`, `zoomFrame`): the Diagram tab, or `PipelineDiagram.overview(cfg, [])` from a script |
| `unitQualityMetrics`, `unitQualityCriteria`, `unitQualityPass`, `writeUnitQualityReport`, `sortSweep` | unit quality: SpikeInterface's metric definitions computed in MATLAB over the span Kilosort4 sorted (`EphysDataset.unitQuality`, `readSortedUnits(Quality=true)`, cached as `quality_metrics.json` in the sort folder), good-unit criteria (`Sorting.Quality`), the Review tab's QC report, and a comparison of sorts made with different settings. The exports carry the metrics (`Export.UnitQuality`) |
| [`SyntheticDesign`](API-SyntheticDesign) and the synthetic generators | test data with known truth ([Synthetic test data](Synthetic-Test-Data)) |
| `AppPrefs`, `TableSort`, `platformSupport`, `openInSystem` | the apps' one preference store (tests use a temporary one: `AppPrefs.useTemporary`, `AppPrefsFixture`); a table's kept sort (preference `TableSorts`); which features need Windows ([Platforms](Platforms)); opening a folder or file the platform's way |

## Design rules

These are deliberate constraints. Keep them when you change the code.

1. **The core is acquisition-agnostic.** Nothing above the reader layer may depend on Intan, Open Ephys or TDT. New systems arrive through `EphysReader` subclasses (as `OpenEphysReader` and `TDTReader` did) or the universal binary format, and everything above works on the universal data struct. Reader-specific settings travel as opaque reader options (the config's `Acquisition` section); each reader reads only its own sub-struct.
2. **Export formats stay separate.** `EphysPipelineConfig.ExportFormats` is the one list of formats (`chronux`, `fieldtrip`, `epochs`, `kcsd`, `nwb`), each with its own `EphysDataset.export<Format>` method. The toolbox exporters (`ChronuxDataset`, `FieldTripExport`, `KCSDExport`, and the NWB writer `nwb_export.py`) take the same neutral inputs but share no code with each other, and no toolbox's output is derived from another's. Add a new format as its own packaging code ([Adding an export target](Extending-the-Pipeline#adding-an-export-target)).
3. **Source data is read-only.** Recording files are never modified. The pipeline writes into a recording folder only its `<Name>_manifest.json` and, for Open Ephys sessions in `"separate"` mode, the part folders (the Copy and Clean up tabs add their own records, `session_manifest.json` and `<Name>_cleanup.json`). Artifacts are erased in the *copies* the steps work on (the `.bin` Kilosort4 sorts, the data the derived signals come from and, with `Spikes.ArtifactMode = "erase"`, the trace spikes are detected on), never in the source. `toBin` refuses to write a `.bin` or sidecar over one of the recording's own files.
4. **One config drives everything.** The GUI, `EphysPipeline` and generated scripts share `EphysPipelineConfig`, so a run is reproducible from a saved file; each run also saves its standalone script (`Project.SaveScript`) and every output records the code and config that made it (provenance). Per-recording state that is not a setting (probe, exclusions, manual artifacts and moved bounds, the reference's left-out channels, associations, approved cuts) lives in each dataset's manifest instead.
5. **The app holds no business logic.** Every GUI action calls the same methods a script would.
6. **No backwards compatibility.** Config keys, output shapes and method options change cleanly, with callers, tests and docs updated in the same change. There are no shims or migrations.
7. **Outputs are written atomically**, so an interrupted or failed run never leaves a complete-looking file.
8. **`analysis/` depends on `pipeline/`, never the reverse.** The pipeline app's only link to it is **File → Open analysis app...**, which says so when the folder is not on the path.
9. **Every step reads the recording the same way.** The common reference (the `Reference` section: none, CAR or CMR) is subtracted once as each step reads the recording: artifact detection, the `.bin` (Kilosort4's own `do_CAR`, or a SpikeInterface sorter's own reference, is then off), threshold detection and the derived signals ticked for it (MUA and SPIKE by default). The artifact periods reach every signal derived from the recording: Sorting erases them in the `.bin`, Signals before it filters, Spikes rejects the events in them or erases them first, and the epochs and the analysis drop the epochs that touch one.

## Repository layout

| Path | Contents |
| --- | --- |
| `pipeline/@<Class>/` | one folder per class: the classdef plus **one file per method**, and a `private/` folder for helpers. The readers (`@IntanReader`, `@OpenEphysReader`, `@TDTReader`, `@BinaryReader`, `@EphysReader`), `@EphysDataset`, `@EphysProject`, `@EphysPipeline`, `@EphysPipelineConfig`, `@EphysPipelineScript`, `@DatasetOutputs`, `@DatasetTracker`, the exporters (`@ChronuxDataset`, `@FieldTripExport`, `@KCSDExport`), `@PipelineDiagram` and the two large apps (`@EphysPipelineApp`, `@ChannelMapperApp`) |
| `pipeline/*.m` | standalone functions and single-file classes: Epsych2 readers and `stitchEpsychSessions`, trial pairing (`pairEpsychTrials`, `digitalLinePolarity`), the session copy (`findCopySessions`, `copySessions`, `stitchCopySessions`, and the `CopySchedule` class), the local clean up (`planLocalCleanup`, `runLocalCleanup`), unit quality (`unitQualityMetrics`, `unitQualityCriteria`, `unitQualityPass`, `writeUnitQualityReport`, `sortSweep`), `unitTable`, `parseNameTokens`, probe maps (`probeMapProblems`, `writeProbeMap`), provenance (`ephysProvenance`, `provenanceForJson`, `ephysVersion`), JSON, `.npy` and `.npz` I/O, `platformSupport` and `openInSystem`, `AppPrefs` and `TableSort`, the Visualize classes (`EphysTraceSource`, `EphysTraceViewer`, `EphysTraceEnvelope`), `ProbeDesignerApp`, `ManifestViewerApp`, `ChannelMap` and `HardwareBank`, the synthetic-data generators (`makeSyntheticProject`, `makeSyntheticRecording`, `SyntheticDesign`, `syntheticModel`, `syntheticTaskSchedule`, `syntheticSessionSchedule`, `benchmarkDetection`), and the test runner (`run_all_tests`, `findTestSuites`, `LegacySuiteTest`, `AppPrefsFixture`) |
| `pipeline/*.ps1` | PowerShell helpers the app launches detached: `copy_engine.ps1` (one batched robocopy per session folder for a background copy) and `resource_monitor.ps1` (the Run tab's CPU / memory / disk / GPU samples) |
| `pipeline/private/` | fixture builders shared by the tests and the synthetic generators, including the Open Ephys writers (`writeOpenEphysBinary`, `writeOpenEphysLegacy`, `writeOpenEphysNWB`) and the TDT writers (`writeTDTBlock`, `writeTDTStream`) |
| `pipeline/probes/` | probe maps and their Kilosort4 parameter files |
| `pipeline/hardware/` | the channel mapper's hardware bank: connectors, headstages, packages, probe designs and saved mappings |
| `pipeline/icons/tabs/` | the pipeline app's tab-strip icons, one `<title>.svg` per tab |
| `pipeline/pipeline_configs/` | starting-point configs |
| `pipeline/test_*.m`, `pipeline/testdata/` | the pipeline's test suites ([Testing](Testing)) and their golden values |
| `pipeline/@EphysDataset/run_ks4.py`, `pipeline/@EphysDataset/run_si.py`, `pipeline/@EphysDataset/si_sorters.py`, `pipeline/@EphysDataset/nwb_export.py`, `pipeline/@EphysPipelineApp/probe_tool.py` | the Python drivers ([Python drivers](Python-Drivers)) |
| `analysis/` | the analysis module: `@EphysAnalysisConfig`, `@EphysAnalysisRunner`, `@EphysAnalysisScript`, `@EphysAnalysisApp`, the compute / statistics / render / report functions, `PlotAesthetics` and `PlotAestheticsDialog`, and `analysis/test_*.m` |
| `vendor/` | snapshots of general-purpose utilities from another repository (`Manifest`, `parfor_progress`, `ternary`) |
| `toolboxes/chronux/` | a bundled copy of Chronux |
| `documentation/` | the in-repository reference docs, and the one source of the wiki's prose pages: the tab pages, File formats, Python drivers, the analysis pages and others are generated from it |
| `tools/wiki/` | how this wiki is updated: `gen_api.py` (the API pages' reference sections, from the `.m` sources), `gen_pages.py` with `pages.json` (the prose pages, from `documentation/`) and `test_gen_pages.py`, `check_links.py`, `wikiScreenshots.m` and `wikiToolScreenshots.m` (the screenshots) and a README with the workflow |
| `tools/golden/` | Python scripts that produce the tests' golden values from SpikeInterface and statsmodels |
| repository root | `README.md`, `CHANGELOG.md`, `VERSION` (read by `ephysVersion`), `LICENSE`, `THIRD_PARTY_NOTICES.md`, `CITATION.cff`, `CLAUDE.md`, `addpath_nogit.m`, `matrix2kilosort.m`, `extract_trials.m` and `S_ExampleAnalysis.m` (a walkthrough on a synthetic project) |

A class's methods are declared by signature in the classdef and defined in their own files. `EphysPipelineApp` follows the same pattern with about 340 method files, `EphysAnalysisApp` with about 80. A declaration must match its file's `function` line (the number of inputs and outputs): MATLAB only notices a mismatch when the method is called, so `test_ClassdefDeclarations` compares every declaration in `pipeline/` and `analysis/` with its file.

A design proposal for running the pipeline as queued jobs on a remote machine (`documentation/remote-jobs.md`) is **not implemented**; nothing on these pages depends on it.

## What a run does, in order

```mermaid
sequenceDiagram
    participant U as caller
    participant P as EphysPipeline
    participant PR as EphysProject
    participant D as EphysDataset
    U->>P: EphysPipeline(cfg)
    P->>PR: EphysProject(root)
    P->>P: applyConfigToDatasets (push shared settings), select datasets
    P->>PR: refresh() the selected datasets
    PR->>D: per dataset: metadata, applyManifest, writeManifest
    U->>P: run()
    P->>P: checkRun(): validate() then plan()
    P->>P: provenance (code, config, run id), then save pipeline_<name>.m (Project.SaveScript)
    loop each enabled step
        P-->>U: progress event (dataset "", index 0, "starting")
        loop each selected dataset
            P->>D: the step's method (runKilosort / runSpikeInterface, toMat, spikesToMat, export<Format>, ...), Provenance=
            D-->>P: result struct
            P->>P: addResult + progress events
        end
    end
    P->>P: run record pipeline_runs/<runId>_<name>.json
    P-->>U: Results table
```

Steps run in a fixed order: `probe`, `behavior`, `artifacts`, `sorting`, `signals`, `spikes`, `export`, `analysis`. Each has a config section, a plan case, a `run<Step>` method and (for most) a GUI tab. Every step sends a `"starting"` event and then reports each dataset as it begins it, so a listener (the Run tab's bars and run diagram) sees every step, even one that reports nothing else.

**Provenance and run records.** Every file a run writes records the release, git commit and whether the checkout was dirty, MATLAB, host, user, the config and the run id (`ephysProvenance`; `conversion.provenance` / `export.provenance` in a `.mat`, an object in the JSON outputs). The run ends, finished, cancelled or failed, with a record in `<OutputRoot or Root>/pipeline_runs/<runId>_<name>.json`; `EphysAnalysisRunner.run` writes `analysis_runs/<runId>_<name>.json` in its report folder. A pipeline dry run writes no record and no script ([File formats](File-Formats#run-records)).

## Conventions

**Error identifiers.**

| Where the code lives | Identifier | Example |
| --- | --- | --- |
| a method in its own file | `Class:method:Reason` | `EphysDataset:detectSpikes:BandAboveNyquist` |
| a method inside the classdef | `Class:Reason` | `EphysPipeline:Cancelled` |
| a standalone function | `function:Reason` | `writeJsonFile:CannotWrite` |
| a shared private helper | the caller's name is spliced in | `EphysDataset:exportChronux:NoExtract` |

**Atomic writes.** `EphysDataset.saveAtomically(file, S, matVersion)` writes `~<name>.partial.mat`, treats any warning from `save` as a failure, checks that every variable is present, then renames. `writeJsonFile` does the same for JSON, and the kCSD and NWB exports write `~<name>.partial.npz` / `.partial.nwb` and rename it when complete. Not atomic: `settings.json`, the `.bin` and its sidecar, the digital-events cache and Kilosort4's own output.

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

**Units, time and channel indexing** are listed in [Scripting overview](Scripting-Overview#conventions); they hold across the whole codebase. The one to keep in mind: continuous samples and spike times are at `t = (row − 1) / Fs`, digital events at `t = row / Fs`, so an event's row on a signal at `Fs` is `round((t − 1/origFs)·Fs) + 1` ([Time and indexing conventions](https://github.com/dstolz/ephys_analysis/blob/main/documentation/README.md#time-and-indexing-conventions)).

## The app's internals in one page

| Concern | How it works |
| --- | --- |
| **Config binding** | every control's callback runs `onConfigChanged`, which re-gathers the config with `gatherConfig` (one `gather<Section>` per tab), pushes it onto the datasets, syncs enable states and updates the title. `applyConfig` goes the other way and sets the `Applying` flag so callbacks do not fire while controls are filled |
| **Unsaved marker** | `SavedConfigStruct` holds the last saved state; the title shows `*` while `cfg.toStruct()` differs from it |
| **Tab colours** | `syncTabStrip` runs `cfg.validate(CheckPaths=false)` and maps each issue to the tab that edits that field |
| **The active dataset** | `SelectedDatasetIdx`, set only by `selectDataset`, which updates the Dataset menu, every tab's Dataset box (`DatasetPickers`) and the table highlight, and clears views that belonged to the previous dataset |
| **Tab strip** | `buildUI` hides the tab group's own headers and draws a strip of buttons, one per tab in `TabList` order (15 tabs, each with an icon `pipeline/icons/tabs/<title>.svg`), coloured by `syncTabStrip`; `Tabs.SelectedTab` stays the source of truth. `styleButtons` gives the main actions their colour roles |
| **Help** | `helpURL` maps the selected tab to its wiki page (`Run-and-Flow-Tabs#diagram` and `#run` for the Diagram and Run tabs). Those pages are generated from `documentation/EphysPipelineApp.md`, and `tools/wiki/test_gen_pages.py` checks every page and anchor it opens |
| **Runs** | `runPipeline` builds an `EphysPipeline` over the app's project, sets `ProgressFcn`/`LogFcn`, and runs synchronously; `onPipelineProgress` updates the Run tab's bars, the results table (a row shows as soon as the pipeline adds it) and, when it is shown, the run diagram (`resetRunDiagram` / `updateRunDiagram` / `refreshRunDiagram` feed an HTML page, `runDiagramHTML`). `drawnow limitrate` in the progress handler is what lets **Cancel** be clicked |
| **Background sorting** | the pipeline starts at most `Sorting.MaxConcurrent` runs at once (`sortingSlot` / `waitForSortingSlot`, each run on the least-used of `Sorting.Devices`) and hands each launched run to the app (`LaunchFcn`), which appends it to `KSRuns`. With **Queue the waiting runs**, the pipeline only writes the run files and hands the prepared runs over (`QueueFcn` → `KSQueue`). A 3 s timer (`pollKSRuns`) tails each log (`readNewLines`), reads `ks4_status.json` or a SpikeInterface run's `si_status.json` (`EphysDataset.sortRunState`, with the `ks4_exit.txt` marker), rewrites the manifest, restates the run's result row (`markKSResult`), starts queued runs as slots free (`launchSorting`) and refreshes the table. **Stop runs...** ends a running run through `EphysDataset.stopSortRun` (its processes killed, its status written as `cancelled`). At close, a queue can be kept for the next session (preference `KeptSortingQueue`, per project root; `restoreKSQueue`), and runs still going are followed again at the next launch (`KeptSortingRuns`) |
| **Diagram** | `flowChartHTML` / `flowOverviewHTML` call `PipelineDiagram.detail` / `overview`, which need no app. Each box names the app controls behind it, and a click goes to `onFlowNavigate`, which opens that control's tab |
| **Visualize** | an `EphysTraceViewer` in the tab draws what an `EphysTraceSource` reads (the recording, the Sorting `.bin` or a derived signal, a window at a time); views wider than one read come from an `EphysTraceEnvelope`, built in the background |
| **Background copy** | `copySessions(..., Background=true)` starts `copy_engine.ps1` detached and returns a job; a timer (`pollCopyJob`) calls `copySessions(job)` to read what the engine reported, and `finishCopyRun` takes over at the end. Scheduled copies run the same function from Windows Task Scheduler (`CopySchedule`) |
| **Resource monitor** | `resource_monitor.ps1` runs detached and overwrites a small `sample.json` every 2 s; a timer reads it only while the Run tab is showing |
| **Preferences** | `loadPreferences` / `savePreferences` handle only what is not part of a config, through `AppPrefs` (group `EphysPipelineApp`), never `getpref` / `setpref` directly, so tests can point every app at a temporary store. Sortable tables keep their sort through `TableSort` (preference `TableSorts`) |
| **Platform** | the Windows-only pieces (copying, scheduled copies, the Recycle Bin, the resource monitor) check `platformSupport` first; folders and files open through `openInSystem` |

File-naming conventions inside `@EphysPipelineApp`: `build*Tab.m` construct UI, `gather*Section.m` / `apply*Section.m` bind the config, `on*.m` are callbacks, `refresh*` / `sync*` update state. Tests drive the app by calling these methods directly ([Testing](Testing#testing-the-app-headlessly)).

## The analysis module

`analysis/` turns the pipeline's outputs into quick-look figures (PSTHs with rasters, evoked potentials, firing rates, tuning curves, heatmaps, probe maps, unit correlation matrices), response statistics, population summaries and HTML / PDF reports. It reads only what `DatasetOutputs` finds, so it works on a folder of processed files without the recordings. It mirrors the pipeline's shape in three layers, each usable without the next:

| Layer | Pipeline counterpart | What |
| --- | --- | --- |
| functions (`loadAnalysisSource`, `eventRef`, `epochWindow`, `trialSelection`, `epochTable`, `spikePSTH`, `evokedPotential`, `responseStats`, `aurocCurves`, `populationAnalysis`, `unitWaveforms`, `render*`, `exportFigure`, `writeHtmlReport`, `writePdfReport`, …) | `EphysDataset` methods | load a dataset's source, align to any digital line, select and group trials by Epsych2 parameters, compute, test, render, export, report |
| [`EphysAnalysisConfig`](API-EphysAnalysisConfig) | `EphysPipelineConfig` | value class, JSON `ephys-analysis-config` v1: the source, default alignment, the list of plots, export and report settings ([Analysis configs](Analysis-Configs)) |
| [`EphysAnalysisRunner`](API-EphysAnalysisRunner) | `EphysPipeline` | `plan` (dataset × plot, with the reason a plot is skipped), `run`, `cancel`; one compute path (`computePlot`) shared by the app's preview and the exports; a run record per run |
| [`EphysAnalysisScript`](API-EphysAnalysisScript) | `EphysPipelineScript` | compact and standalone scripts; the tests require both to write pixel-identical figures |
| [`EphysAnalysisApp`](API-EphysAnalysisApp) | `EphysPipelineApp` | the GUI over the runner: Data, Alignment, Plots, Export and Log tabs ([Analysis app](Analysis-App)); **File → Open pipeline app** goes the other way |

Beyond the figures, each on [Analysis scripting](Analysis-Scripting):

- **Response statistics** ([`responseStats`](Analysis-Scripting#response-statistics)): `signrank` and `kruskalwallis` per unit (Statistics and Machine Learning Toolbox), p values adjusted over the units by `pAdjust`; the unit selection's *Responsive only* filter uses them.
- **auROC** ([`aurocCurves`, `aurocCall`](Analysis-Scripting#auroc)): each unit's firing against its baseline in windows along the epoch, and the modulated-up / down calls; PSTH and heatmap plots take it as baseline mode `"auroc"`.
- **Population analysis** ([`populationAnalysis`, `populationSummary`, `renderPopulation`, `writePopulation`](Analysis-Scripting#population-analysis)): every unit of a config's datasets in one table, the auROC 95% CI cutoff pooled over the family, grouped summaries, figures and CSV / JSON files.
- **Unit waveform insets** ([`unitWaveforms`](Analysis-Scripting#unit-waveforms)): the mean waveform or a subsample of spikes, cut from the sorted `.bin`, in each unit's tile.
- **Plot aesthetics** ([`PlotAesthetics`, `PlotAestheticsDialog`](Analysis-Scripting#plot-aesthetics)): right-click any part of a plot, **Edit aesthetics...**; the renderers name every part they draw (`tagPart`), and the rules are kept with the plot or as preferences.
- **Reports**: the PDF report is joined from the pages already drawn, with the Apache PDFBox library MATLAB ships (`writePdfReport`, `reportPdfPage`); the HTML report is written by `writeHtmlReport`. Rasters can be sorted by the stop event's latency or a trial parameter (`rasterSort`).

The same rules apply: the app holds no logic the runner lacks, the config round-trips through JSON exactly, and its test suites run headless on a synthetic project ([Testing](Testing#what-each-suite-covers)). Scripting: [Analysis scripting](Analysis-Scripting).

## Where to look

| To change | Start at |
| --- | --- |
| a step's settings or defaults | `@EphysPipelineConfig/defaults.m`, then `validate.m` |
| what a step does | `@EphysPipeline/run<Step>.m` and the `EphysDataset` method it calls |
| what a run reports | `@EphysPipeline/plan.m` (statuses) and `run<Step>.m` (`addResult`) |
| reading a format | `@IntanReader`, `@OpenEphysReader`, `@TDTReader`, `@BinaryReader`, and `@EphysReader` for the contract |
| an export format | `EphysPipelineConfig.ExportFormats`, `@EphysDataset/export<Format>.m`, `@EphysPipeline/runExport.m` |
| a file's contents | the writer in `@EphysDataset` and [File formats](File-Formats) |
| the sorting pipeline | `@EphysDataset/toBin.m`, `runKilosort.m`, `launchSorting.m` and `run_ks4.py`; for the SpikeInterface sorters `runSpikeInterface.m`, `run_si.py` and `si_sorters.py` |
| the common reference, artifact periods | the `Reference` and `Artifacts` sections, `EphysPipelineConfig.artifactConfig(A, R)`, and the `EphysDataset` reference and artifact methods ([EphysDataset](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#common-reference-car--cmr)) |
| a GUI control | `@EphysPipelineApp/build<Tab>Tab.m` and its `on*` callback |
| the Diagram tab | `@PipelineDiagram/detail.m` and `overview.m` |
| the Visualize tab | `EphysTraceSource.m`, `EphysTraceViewer.m`, `EphysTraceEnvelope.m` and the app's `onViz*` / `onPlotVisualization` |
| an analysis figure | `analysis/@EphysAnalysisRunner/computePlot.m` and the `render*.m` function of its kind |
| the wiki's prose pages | the file in `documentation/` they are generated from (`tools/wiki/pages.json`), never the wiki page |
