The repository has a test suite that runs without real recordings, without Python and without any optional toolbox. Every suite builds its own fixtures in a temporary folder and deletes them afterwards. Tests that need something the machine lacks (a toolbox, Windows, a Python with NumPy, pynwb or spikeinterface) are skipped, reported as *Incomplete*, not failed.

## Running the tests

```matlab
cd C:\src\ephys_analysis\pipeline
run_all_tests                                  % every suite in pipeline/ and analysis/; errors if any test fails
run_all_tests("test_EphysPipeline")            % one suite
run_all_tests(["test_EphysDataset" "test_UnitLabels"])
run_all_tests(Tag="Benchmark")                 % only the TestCase tests with that tag
run_all_tests(JUnit="results\junit.xml", Coverage="results\coverage")   % JUnit XML and an HTML coverage report
results = run_all_tests();                     % table: Suite, Passed, Seconds, Tests, Failed, Skipped, Message
```

`run_all_tests` runs every suite through `matlab.unittest`, prints a summary table, and raises `run_all_tests:Failures` when any suite failed, so it drives a batch run or a CI server:

```bat
matlab -batch "cd('C:\src\ephys_analysis\pipeline'); run_all_tests(JUnit='junit.xml')"
```

Use single quotes inside `-batch`: the shell strips double quotes.

`run_all_tests` adds `analysis/` to the path and runs its suites too: 54 suites in all, 44 in `pipeline/` and 10 in `analysis/` (`findTestSuites` lists them). `CoverageXML=` writes the coverage as Cobertura XML instead of HTML. The full run takes about 25 minutes; while you work, run the suites that cover the code you changed.

Suites come in two forms:

- **`matlab.unittest.TestCase` classes**: in `pipeline/`, `test_AppPrefs`, `test_BinaryReader`, `test_BinScale`, `test_ClassdefDeclarations`, `test_CopySessions`, `test_DataPathWarnings`, `test_DetectionBenchmark`, `test_LocalCleanup`, `test_NWBExport`, `test_PipelineScriptSave`, `test_PlatformSupport`, `test_Provenance`, `test_ReadNewLines`, `test_RepositoryMetadata`, `test_TableSort`, `test_ThresholdScope` and `test_UnitQuality`; in `analysis/`, `test_Auroc`, `test_PopulationAnalysis` and `test_ResponseStats`. Run one on its own with `runtests("test_BinaryReader")`.
- **Function-style suites** (the rest): scripts that print PASS / FAIL lines and raise an error at the end when a check failed. Call one directly (`test_EphysPipeline`). `run_all_tests` runs each as one test of [`LegacySuiteTest`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/LegacySuiteTest.m), and every failed check is reported as a failure of its own, with its message.

`run_all_tests` keeps every app's preferences in a temporary file for the whole run ([`AppPrefs`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/AppPrefs.m)), so the tests never read or change your own, and two MATLABs can run them at once. An app you open by hand while a suite runs in the same MATLAB uses the suite's temporary preferences, so close it before the run ends.

## What each suite covers

**`pipeline/`**

| Suite | Covers |
| --- | --- |
| `test_EphysDataset` | readers, layouts (aux inputs included), streaming, filters, artifacts (moved bounds, the fill), spike detection, `.bin`, Kilosort4 dry runs (exclusions, `shank_spacing`), JSON and probe maps, manifest v2, sorted units, `spikesToMat` (detections only), exports, behavior, `channelLayout` ([sections](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#tests)); the project (`EphysProject`: discovery, keys, `refresh`, the one Epsych2 file in a recording folder associated) is its §7 and §15 |
| `test_IntanReader` | the Intan reader: every data-block and on-disk layout, truncated last blocks, window reads across files, `readDigitalEvents` without the amplifier data, the run helpers, one-file-per-channel digital files, the recording start (`AcqDate`), `streamPlan` chunks, `KeepChannels` / `Precision`; the software notch of files before version 3.0 against Intan's own loop (its speed-up, one stream across files, the lead-in, every read and `toBin`) |
| `test_BinaryReader` | the universal binary reader: `readDigitalEvents` from `dig_in_file` alone, `readData`, `Files` listing `dig_in_file`, `streamPlan` |
| `test_OpenEphysReader` | Open Ephys sessions (Binary, Open Ephys format, NWB): metadata, samples across recordings and gaps, TTL lines, AUX / ADC, discovery, record node / stream, the recording modes, line names, the pipeline on a synthetic Open Ephys project |
| `test_TDTReader` | TDT Synapse blocks (TSQ / TEV / Tbk / SEV): discovery, metadata, exact samples from TEV chunks and SEV files, stream choice and gain, epocs as TDT's readers return them and their rows on the stream grid (late stream start, gaps), disabled stores, line names, `Acquisition.TDT`; trials from the epocs of a block without an Epsych2 session (paired, written, the behavior step); synthetic TDT recordings and projects through the pipeline |
| `test_AppPrefs` | the apps' preference store: a file store's set / get / remove, nothing reaching MATLAB's own preferences, nested temporary stores, `AppPrefsFixture` |
| `test_RepositoryMetadata` | `VERSION` holds major.minor.patch; `CITATION.cff`, `CHANGELOG.md` (and its Unreleased section) and `ephysVersion` agree on it |
| `test_ClassdefDeclarations` | every methods-block declaration in the `@Class` folders of `pipeline/` and `analysis/` against its method file's `function` line (the number of inputs and outputs, `varargin` / `varargout` apart; a declaration without a method file); mismatches planted in a temporary class are each reported |
| `test_Provenance` | `ephysProvenance` / `provenanceForJson`; a run's record (finished, cancelled; none for a dry run) and the run id, code and config in its outputs; a step called on its own (config, no run); a direct writer call (code only); `settings.json` |
| `test_BinScale` | the `.bin` keeps the recording's resolution: Intan's 1/0.195, an int16 recording at another gain written to the integer, unclipped, uint16 with and without Intan's offset, floating-point samples and float `.bin`s on the default, a scale that is set, a project leaving each dataset its own |
| `test_DataPathWarnings` | fallbacks that change a result warn: a binary `acq_date` that does not parse, an unreadable probe, a given `.bin` without a sidecar, an unreadable output file, a name pattern that does not parse, an Epsych2 start that does not convert; each fallback is as before |
| `test_SortedUnits` | `readPhyUnits`' label tables, template units and per-unit grouping; `channelLayout` (`chanMap` values are `.bin` rows); `runKilosort(DryRun=true)` leaving an existing run alone; `readPhyWaveforms` (the spikes' windows in the sorted `.bin`) |
| `test_UnitLabels` | unit labels: `parseNameTokens` formats, `nameIdentity`, class and id padding, identity and location columns, notes, `readSortedUnits` identity errors, `EphysProject` pattern push and collisions, `unitTable` |
| `test_UnitQuality` | unit quality metrics: every metric equal to SpikeInterface's own on spike trains rebuilt from the integer generator of [`tools/golden/unit_quality_golden.py`](https://github.com/dstolz/ephys_analysis/blob/main/tools/golden/unit_quality_golden.py) (golden values in `pipeline/testdata/`); SNR; the criteria; `ds.unitQuality` on a synthetic sort (fields, cache written, read, made stale by phy, SNR with µV templates); `unitTable`; the QC page; exports carrying the metrics; `sortSweep` comparing two sorts and dry-running two variants |
| `test_DeriveSignals` | derived signals: bad channels as columns (the config's recording channels mapped to them), interpolated from the probe geometry or, without one, across columns; automatic detection; the MUA / SPIKE filters in double; the MUA of a gated tone centred on the burst (Lakatos et al. 2005) and `MUA_IntegrationHz` above `MUA_Fs / 2` refused; non-integer rates; `info.<type>.nSamples`; line naming and polarity from `TrialConfig`; artifact periods erased before deriving (the line fill, `info.artifacts`, no filter ringing outside the period, AUX untouched) |
| `test_CommonReference` | the common reference: none by default, the suggested channels (floating ones; none left out when too few would remain), `prepareReference` and the manifest, CAR and CMR over the good channels, exclusions, `toBin`, the reference settings and the microvolt-threshold warning, the common-mode detector under a reference, the derived signals that take it (`referenceSignals`) |
| `test_ThresholdScope` | recording-wide detection thresholds: the whole recording's MAD / std / rms / percentile, independent of the chunk size, applied by detection; flat and out-of-range channels; progress over both passes; the spikes file and the config; absolute thresholds the same either way; refused for a data block |
| `test_DetectionBenchmark` | (tag `Benchmark`) spike and artifact detection scored against synthetic truth with `benchmarkDetection`: recall, precision, duplicates and noise crossings, artifact recall, coverage and edges, against regression floors ([below](#detection-benchmark)) |
| `test_DatasetTracker` | the filesystem inventory: recordings, probes, `.bin` sidecars, Kilosort4 runs |
| `test_DatasetOutputs` | `DatasetOutputs`: files classified by their variables, decoys rejected, newest wins, merged and per-signal extracts, units, behavior, pinning and `SearchDirs`, caching, dataset mode, two recordings with one name sharing an output folder, a hand-picked sort that is not there, a changed extract |
| `test_ChronuxDataset` | the Chronux connector: `makeParams` / `tapersFor`, continuous and trial data from a matrix, a `toMat` file or struct (onset rules, `EventFs`, trial policies), point-process spikes, `spikeTrials`, `binnedSpikes`, the Kilosort4 / phy source, `extract_trials` |
| `test_FieldTripExport` | the FieldTrip `raw`, `spike` (sorted and detected) and `event` structures; `exportFieldTrip`'s events on each signal's clock and its artifact matrix; `ft_datatype_*` validation when FieldTrip is on the path |
| `test_EventEpochs` | the event-organized export (`eventEpochs`, `exportEpochs`): sample alignment, spike windows and time bases, the trials table, the behavior source, onsets passed in, the `Incomplete` / `NonFinite` policies, the refusals, the file and `DatasetOutputs`' epochs kind, the Export section's epoch settings, epochs touching an artifact period |
| `test_KCSDExport` | the kCSD-python export: the NumPy layer (`writeNPY` text and shapes, `writeNPZ` / `readNPZ`, zip64, NumPy's own archives), electrodes on the probe (order, 1-D / 2-D, column → channel mapping, bad and off-probe channels), events and artifacts as 0-based LFP samples, the file, `DatasetOutputs`' `kcsd` kind; with a Python that has NumPy (and kcsd), `numpy.load` and `KCSD1D` on the file |
| `test_NWBExport` | the NWB export: every staged number against the inputs (signals as stored, electrodes on the probe, units, trial and pulse times on the continuous clock, the erased periods, the session start in its time zone) without Python; with a Python that has pynwb and nwbinspector (`NWB_PYTHON`, else `pyenv`), the file read back with `h5read`, nwbinspector's findings and `DatasetOutputs`' `nwb` kind; the errors |
| `test_EpsychSession` | Epsych2 readers (`epsychSessionMeta`, `readEpsychSession`, `findEpsychSessions`), matching (`matchEpsychSession`), stitching (`stitchEpsychSessions` and its refusals), two session files in one recording folder |
| `test_TrialPairing` | trial pairing: `pairEpsychTrials` (counts, partial edge intervals, cuts, inverted lines), the `digitalEvents` cache, the manifest record and its staleness, auto approval, the behavior file, line polarity and names from `TrialConfig`, the behavior step |
| `test_EphysPipelineConfig` | the pipeline config: defaults, normalization, JSON round trips, the Kilosort4 settings and probe parameter files, `numberText`, the option builders, `validate`, name tokens |
| `test_EphysPipeline` | the runner: selection, `plan`, the probe and behavior preflights, the artifact cache, each step against the direct calls, `run` (dry run, steps, progress, cancel), same-name recordings, offline associations, manifests |
| `test_EphysPipelineScript` | the compact and standalone scripts: `literal`, what each writes, `checkcode`, both run to identical outputs (behavior and epochs included) |
| `test_PipelineScriptSave` | each run saves the config's standalone script in the project root (`Project.SaveScript`), names the run in it, replaces only a script a run saved, none when off or for a dry run; `writeScript` outside a run; the file names |
| `test_SpikeInterfaceSorting` | the SpikeInterface sorters beside Kilosort4: `Sorting.Sorter` / `SIParams` (normalize, save / load, validation), `sortRunDir` and the sorted output following the sorter, `runSpikeInterface(DryRun=true)` and its refusals, a background launch through `si_launch.cmd` (stand-in python, Windows), the Sorting step and a Kilosort4 run holding a SpikeInterface sort back, `readPhyUnits` on `run_si.py`'s layout, `run_si.py`'s labels against `unitQualityPass` (with a Python that has numpy and pandas); with spikeinterface in the env, a real tridesclous2 sort of a synthetic recording (a few minutes) |
| `test_SortingConcurrency` | (Windows) background Kilosort4 runs with stand-in executables: `sortRunState`, `sortingSlot` / `waitForSortingSlot`, `Sorting.MaxConcurrent` slots, runs started elsewhere, a cancel while waiting, blocking runs, GPUs (`Sorting.Devices`), the queue (`QueueFcn`, `launchSorting`), `stopSortRun`, paths with `&` `^` `( )` and spaces, an earlier sort's curation set aside |
| `test_EphysPipelineApp` | the pipeline app, headless: the config round trip, the Diagram, every tab (Project, Artifacts, Trials, Sorting, Review, Run, Clean up, Visualize), the Help menu, the runs and queue kept at Close, the sorted tables, preferences ([details](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipelineApp.md#tests)) |
| `test_CopySessions` | `findCopySessions` pairing (Intan, Open Ephys, TDT), `stitchCopySessions`, `copySessions` (dry run, size and SHA-256 checks, resume, partial and stopped copies, free space, cancel, background jobs, progress, manifests, quiet time, other batches), the Copy tab, `CopySchedule` (what a run copies and leaves, `runTask`, settings, a real Windows task); copying needs Windows |
| `test_LocalCleanup` | `planLocalCleanup` / `runLocalCleanup`: raw files go only with a verified source copy, the kinds (Visualize's envelopes, a partial file under an hour old kept) and pipeline steps, outputs found by their contents, a hand-picked sort kept, delete, move (layout kept, nothing overwritten) and the Recycle Bin, cancel, the clean-up record |
| `test_EphysTraceViewer` | the Visualize viewer without the app: every source kind reads exactly the rows asked for (the `.bin` scale and its integer min / max, HDF5 windows, `-v7` extracts, recording channels); timing of samples and bins; drawing from memory; spike layers as ticks, recoloured traces and stored waveforms; the wheel, keys and drags; the envelope (every level equal to the full-rate min / max per block, a stale cache rebuilt, a removed cache file noticed, builds on a thread, on a timer and cancelled, a whole-recording view without a full-rate read, the overview's signal) |
| `test_ManifestViewerApp` | the manifest viewer, headless: the Summary checks, opening from a file, a folder or a dataset, the plots, the default probe, Rewrite |
| `test_ChannelMapper` | the channel mapper: parsing vendor rows, the shipped hardware bank and saving entries, mating (both orientations, GND / REF safety, one-way connectors), the golden chains (H32 + RHD2132 = probeinterface's `H32>RHD2132`; H64LP + RHD2164 = `H64LP_4x16lin_probemap.json`; H16 + the 16-channel RHD2132), two headstages, a dataset's channel numbers, the Kilosort4 export and its sidecar, text output, saved mappings, the site-order templates, and `ChannelMapperApp` headless |
| `test_SyntheticDataset` | `makeSyntheticProject` / `makeSyntheticRecording`: the written lines, sessions, spikes, aux and artifacts read back; pairing per scenario; the one-file-per-signal and binary layouts; the config through the pipeline; the app's File-menu action and the active dataset across its tabs |
| `test_SyntheticGenerator` | `SyntheticDesign` (validation, JSON), the built-in model, responses and LFP at their latency after the edge, `PreviewOnly` = what is written, schedules from a dataset's Epsych2 session (recorded lines, rebuilt lines, tuning, locked vs induced oscillations, `MaxDuration`), the app's Synthetic tab |
| `test_ReadNewLines` | `readNewLines` (the run monitor's log tail): whole lines from a byte offset, a partial line left for the next call, CRLF and carriage-return progress lines as a terminal shows them; a missing file or no name reads nothing and keeps the offset |
| `test_PlatformSupport` | `platformSupport`'s table and its refusal on a platform where a feature is not available (skipped on Windows); `openInSystem`'s error |
| `test_TableSort` | `TableSort`, the kept sort of the apps' tables: the order by number, text (ignoring case), date, duration, category and logical, ties in the order given, missing values last, cell columns by header, a column the rows lack; the column and direction a header click leaves, an edit ignored; the preference round trip |

**`analysis/`**

| Suite | Covers |
| --- | --- |
| `test_EphysAnalysisCompute` | compute functions on seeded spike trains and signals, the trial-filter compiler, every renderer |
| `test_EphysAnalysisEpochs` | sources, event references, epochs (intervals and their trials, between windows, artifact periods), trial selection and grouping, units and detections, `selectUnits`' response and auROC tests, against the synthetic truth |
| `test_EphysAnalysisConfig` | the analysis config: JSON round trips, `plotFor`, validation |
| `test_EphysAnalysisRunner` | plan, run, exports, HTML / PDF reports (each page drawn once), cancel, rendering real results, a failing export closing its page, unit waveforms, compact vs standalone script equivalence |
| `test_EphysAnalysisApp` | the analysis GUI, headless |
| `test_PlotAesthetics` | the right-click aesthetics editor: rules, every renderer naming what it draws, the user's rules then the plot's, the menu, the editor (Apply to, Reset, Cancel, OK, Remember, Forget), the config and the script literal |
| `test_ResponseStats` | `pAdjust` against statsmodels ([`tools/golden/padjust_golden.py`](https://github.com/dstolz/ephys_analysis/blob/main/tools/golden/padjust_golden.py)); `responseStats` on known counts against `signrank` / `kruskalwallis` called directly (toolbox tests skipped without it) |
| `test_Auroc` | `aucOf`; `aurocCurves` (`"psth"` against a port of the Caras lab's code, `"epochs"`, windows, the stop mask, cutoffs, `aurocCall` over stacked results, silent units, bootstrap / ranksum / shuffle tests); `spikePSTH`'s auROC result; the PSTH and heatmap marks (skipped without the toolbox) |
| `test_PipelineAnalysisStep` | the pipeline's Analysis step over a synthetic project: its validation (the analysis config's own issues under `Plots.<id>.<field>`, its `Source` ignored, a missing file, nothing written, background sorting feeding unit plots), plan rows per dataset and plot and the report row, a dry run writing nothing, a run writing every dataset's figures, the report and both run records, cancel, a `list` selection with one report per dataset, and both scripts |
| `test_PopulationAnalysis` | `populationAnalysis` against the per-dataset calls, the auROC calls pooled over the family, `populationSummary`, the files `writePopulation` writes |

A few checks are skipped when something is missing: signal-processing checks without the Signal Processing Toolbox, the response statistics and auROC tests without the Statistics and Machine Learning Toolbox, FieldTrip validation without FieldTrip, the kCSD and NWB file checks without a Python that has NumPy (kcsd) or pynwb and nwbinspector, the SpikeInterface labels and real sort without a Python that has pandas or spikeinterface, and the copy, scheduled-copy, Recycle Bin and background-sorting tests off Windows (they need `robocopy`, Task Scheduler and `cmd`). Two of the scheduled-copy tests create a task under `\ephys_analysis_test` in Task Scheduler and delete it when they end.

### Detection benchmark

[`benchmarkDetection`](API-Functions#benchmarkdetection) writes synthetic recordings whose truth is known (each unit's spike rows and its template on every site, each artifact period), runs `detectSpikes` over the whole recording and the automatic artifact detector, and scores them: spikes per unit on its peak channel (recall within 0.5 ms) and per channel (a match, a duplicate within 3 ms, or an isolated noise crossing), artifacts per true period (found, coverage, edge errors) and per detected interval (false ones). `R.summary` holds the headline numbers; `ReportFile=` writes everything, with the code version, as JSON.

```matlab
R = benchmarkDetection(Seeds=1:3);                         % default design and settings
R = benchmarkDetection(DetectOptions=struct('ThresholdScope', "recording"));
disp(R.units); disp(R.summary)
```

`test_DetectionBenchmark` (tag `Benchmark`) holds the default settings to regression floors. They were set from a Python model of the same signal and detectors, since MATLAB could not be run where they were set; raise them to the measured values once the suite has run in MATLAB.

## Writing a suite

New suites are `matlab.unittest.TestCase` classes; [`test_BinaryReader`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_BinaryReader.m) is the pattern, also for converting a function-style suite. The fixtures the checks share are written once in `TestClassSetup` (in a `TemporaryFolderFixture`, removed afterwards), each section is a test method, and each check is `tc.verifyTrue(cond, msg)`:

```matlab
classdef test_MyThing < matlab.unittest.TestCase
    %test_MyThing  What this suite checks.

    properties (SetAccess = private)
        Root (1,1) string = ""
    end

    methods (TestClassSetup)
        function writeFixtures(tc)
            tc.Root = string(tc.applyFixture(matlab.unittest.fixtures.TemporaryFolderFixture).Folder);
            tc.applyFixture(AppPrefsFixture);       % only when the suite opens an app
            % ... write what the tests share into tc.Root ...
        end
    end

    methods (Test)
        function somethingIsTrue(tc)
            tc.verifyTrue(true, 'a thing is true');
            tc.verifyError(@() error('X:Y', 'no'), 'X:Y');
        end

        function needsWindows(tc)
            tc.assumeTrue(ispc, "robocopy needs Windows");   % skipped (Incomplete) elsewhere
            % ...
        end
    end
end
```

Tag slow tests (`methods (Test, TestTags = {'Benchmark'})`, as `test_DetectionBenchmark` does) so `run_all_tests(Tag=...)` can pick them. A function-style suite's `check` must call `LegacySuiteTest.checkFailed(msg)` after printing its FAIL line, so each failed check reaches the report; copy the helpers of an existing one (`test_TrialPairing`).

`run_all_tests` picks up any `test_*.m` in `pipeline/` or `analysis/` (`findTestSuites`), so a new suite needs no registration. A new method file of a class needs its declaration in the classdef's `methods` block too; `test_ClassdefDeclarations` checks every one.

## Fixtures

Builders shared by the suites live in `pipeline/private/`, so they are visible to every `pipeline/*.m` file:

| Helper | Builds |
| --- | --- |
| `writeSyntheticRHD` | an Intan traditional `*.rhd` file with data blocks |
| `writeRhdHeader`, `writeRhdChannel`, `writeQString` | the header pieces of an `.rhd` |
| `writeInfoRHD`, `writeDat` | `info.rhd` plus `.dat` files, for the split layouts |
| `makePhyFixture` | Kilosort4 / phy output: `params.py`, `spike_times.npy`, `spike_clusters.npy`, templates, label `.tsv` files |
| `injectSpikes` | spike waveforms added to a data matrix at known samples |
| `setFileModifiedTime` | file timestamps, for acquisition-date and matching tests |
| `writeOpenEphysBinary`, `writeOpenEphysLegacy`, `writeOpenEphysNWB` | an Open Ephys GUI session in each record engine, laid out as the GUI writes it |
| `writeTDTBlock`, `writeTDTStream` | a TDT Synapse block (TSQ / TEV / Tbk / SEV) |

The analysis suites share `analysis/private/makeAnalysisFixture`: a small synthetic project with each trial pairing approved (using the scenario's cuts) and the Behavior, Signals and Spikes steps run.

For a realistic project, the generators write recordings, Epsych2 sessions, ground-truth units and a config, and return the truth of everything they wrote:

```matlab
S = makeSyntheticProject(tempname, Preset="small", Scenarios=["clean" "late-start"]);
S.datasets(2).expectedCuts      % what the trial pairing should need
```

See [Synthetic test data](Synthetic-Test-Data). Universal-format fixtures are quickest with `BinaryReader.writeDescriptor` next to a small `.bin` you write yourself. Golden values computed by the reference implementations (SpikeInterface's quality metrics, statsmodels' p-value adjustment) come from the Python scripts in [`tools/golden/`](https://github.com/dstolz/ephys_analysis/tree/main/tools/golden) and are stored in `pipeline/testdata/`.

## Testing the app headlessly

`uifigure` apps run fine under `matlab -batch`. Two things matter: keep the apps' preferences in a temporary store, and never open a blocking dialog.

[`tools/wiki/wikiScreenshots.m`](https://github.com/dstolz/ephys_analysis/blob/main/tools/wiki/wikiScreenshots.m) drives the app the same way to take this wiki's screenshots; its [README](https://github.com/dstolz/ephys_analysis/blob/main/tools/wiki/README.md) lists what can go wrong (a hung `exportapp`, a stale frame on a busy machine).

```matlab
restorePrefs = AppPrefs.useTemporary();          % a new, empty preference file; yours are untouched
app = EphysPipelineApp;                          % starts from no preferences
appCleanup = onCleanup(@() delete(app.Fig));     % stops the app's timers, no prompts

S = app.createSyntheticProject(fullfile(tempdir, 'app_project'), Preset="small");
app.selectDataset(1);
app.onTrialsLoad("recorded");
app.onTrialsApprove("approved");
app.onSpikesPreview();
app.runPipeline(Steps="signals");
```

- **Keep preferences out of it.** `AppPrefs.useTemporary()` (or `tc.applyFixture(AppPrefsFixture)` in a `TestCase`) points every app at a temporary file until the returned object is cleared, so a test neither reads nor changes the user's preferences, and two MATLABs can drive apps at once. `run_all_tests` does this for the whole run.
- **Drive the app through its methods**, not through clicks: `app.onScan()`, `app.onPlan()`, `app.runPipeline(...)`. For a control, call its callback: `ctrl.ValueChangedFcn(ctrl, [])`; for a menu item, `item.MenuSelectedFcn(item, [])`.
- **Avoid dialogs.** `uiconfirm` and `uigetdir` block forever in a batch run. Keep the config clean before actions that ask about unsaved changes, and use the explicit-choice arguments where they exist: `app.onOptimizeKS4ForProbe("cancel" | "generate" | "derive")` instead of `"ask"`. [API: EphysPipelineApp](API-EphysPipelineApp#dialogs-and-driving-the-app-headlessly) lists the dialogs.
- **Close with `delete(app.Fig)`.** That bypasses the close handler, so nothing prompts; the figure's `DeleteFcn` stops the app's timers.

`test_EphysPipelineApp.m`, `test_SyntheticDataset.m` and `test_SyntheticGenerator.m` are the worked examples. `test_EphysAnalysisApp.m` does the same for the analysis app, and `test_ManifestViewerApp.m` and `test_ChannelMapper.m` for the manifest viewer and the channel mapper.

## Testing the wiki tools

The tools that update this wiki live in [`tools/wiki/`](https://github.com/dstolz/ephys_analysis/tree/main/tools/wiki) and need Python, not MATLAB ([README](https://github.com/dstolz/ephys_analysis/blob/main/tools/wiki/README.md)). `test_gen_pages.py` tests the page generator, and that every page and anchor the pipeline app's Help menu opens (`helpURL`) exists:

```bat
python -m unittest tools/wiki/test_gen_pages.py
python tools\wiki\check_links.py C:\temp\wiki
```

`check_links.py` reports every link, anchor and image of a wiki clone that does not resolve.

## Conventions worth keeping

- Check error identifiers, not messages (`tc.verifyError(@() ..., id)`).
- Keep fixtures in `tempdir` and delete them (`TemporaryFolderFixture`, or `onCleanup` in a function-style suite).
- Gate checks that need a toolbox, an operating system or Python on an assumption (`tc.assumeTrue(license('test', ...), ...)`), so they are skipped, not failed, where it is missing.
- The repository stores LF line endings, and with `core.autocrlf` a Windows working tree holds a mix of CRLF and LF files. Keep each file's endings when you edit it (MATLAB's editor does; Git Bash's `sed -i` strips the CRs).
