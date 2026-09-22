The repository has a test suite that runs without real recordings, without Python and without any optional toolbox. Every suite builds its own fixtures in a temporary folder and deletes them afterwards.

## Running the tests

```matlab
cd C:\src\ephys_analysis\pipeline
run_all_tests                                  % every test_*.m in pipeline/ and analysis/; errors if any suite fails
run_all_tests("test_EphysPipeline")            % one suite
run_all_tests(["test_EphysDataset" "test_UnitLabels"])
results = run_all_tests();                     % table: Suite, Passed, Seconds, Message
```

`run_all_tests` prints PASS/FAIL lines per check and a summary table, and raises `run_all_tests:Failures` when any suite failed, so it drives a batch run:

```bat
matlab -batch "cd('C:\src\ephys_analysis\pipeline'); run_all_tests"
```

Use single quotes inside `-batch`: the shell strips double quotes.

`run_all_tests` adds `analysis/` to the path and runs its suites after the pipeline's: 23 suites in all, 18 in `pipeline/` and 5 in `analysis/`.

Most suites are function-style scripts, so you can call one directly (`test_EphysPipeline`). `test_CopySessions` and `test_LocalCleanup` are `matlab.unittest` classes, which need the runner:

```matlab
runtests("test_CopySessions")
runtests("test_LocalCleanup")
```

`run_all_tests` detects the class suites and runs them with `runtests`, so it handles both.

## What each suite covers

**`pipeline/`**

| Suite | Covers |
| --- | --- |
| `test_EphysDataset` | 20 sections: header parsing, `readData`, `toBin` vs `matrix2kilosort`, filtering and artifacts, the project (including `associateFolderBehavior`), dry runs, split layouts, `detectSpikes` (block and whole-recording, parallel), the manifest, sorted units, `spikesToMat`, the reader registry and `BinaryReader`, the exports and behavior |
| `test_OpenEphysReader` | Open Ephys sessions written in every record engine (Binary, the Open Ephys format in the GUI 0.6+ and 0.5 layouts, NWB): discovery (session folders, never Record Node folders; non-recursive scans), metadata and channel numbers, exact samples across recordings and dropped-sample gaps, TTL intervals per format, AUX and ADC, record node / stream selection, the three recording modes, line naming and the events cache, a synthetic Open Ephys project through `EphysPipeline`, and (with the kilosort environment) `run_si_ks4.py` loading the same samples |
| `test_EphysPipelineConfig` | defaults and normalization, JSON round trips with `Inf`/`NaN`/empties, schema rejection, `ks4Settings`, probe parameter files and `ks4ProbeDefaults`, the option builders (`exportOptions` for the epoch format included), `validate` (the sorting engine, the epoch settings, name tokens) |
| `test_EphysPipeline` | selection by key, plan statuses, the sorting dry run for both engines, per-step outputs equal to direct calls (the `epochs` format included), the behavior step, the artifact cache, the progress events, cancellation, parallel options |
| `test_EphysPipelineScript` | both generated scripts are `checkcode`-clean, run, and produce identical outputs; the standalone script never mentions the runner, and carries `Recursive`, the reader options, the native engine and background runs N at a time over the listed GPUs |
| `test_SortingConcurrency` | background Kilosort4 runs without Kilosort4 or a GPU: stand-in "python" `.cmd` files note their start, end and `--device` in a shared timeline, sleep and write `ks4_status.json` (or exit without one). Checks `sortRunState`, `sortingSlot` / `waitForSortingSlot`, one and two slots with both engines, a run that dies without a status, `PriorRuns`, a cancel while waiting, blocking runs, runs spread over two GPUs, runs handed to `QueueFcn` and started later with `launchSorting`, `restateResult`, and `stopSortRun` killing a run that is going. Windows only |
| `test_EphysPreprocessingApp` | the GUI headlessly: config ↔ controls round trip, the tab strip, the Run checklist and the Diagram (and its navigation), the Help menu's wiki pages and issue links, the unsaved marker, scan, selection and plan (a non-recursive scan, name tokens, the Open Ephys reader options), the Trials tab (load, cut, approve, polarity, prefetch and auto approval), **Optimize for probe**, one step, the Review tab, the run diagram, the resource monitor, the Clean up tab, background Kilosort4 runs (runs at once, the GPUs field, result rows turning `done`, the queue, **Stop queue** and **Stop runs...**, with a stand-in "python"), save and reopen |
| `test_SyntheticDataset` | the generators, per-scenario pairing, the other layouts (Open Ephys included), the generated config through the pipeline, and the app's **Create synthetic test project** action |
| `test_TrialPairing` | `pairEpsychTrials` cases, cuts, partial intervals, inverted lines, the events cache, manifest round trips, `autoApproveTrialPairing`, the behavior step (with `AutoApprove` and a count mismatch) |
| `test_UnitLabels` | `parseNameTokens` (dates and times with separators included), `nameIdentity`, unit labels and locations, notes, identity errors, collisions, `unitTable` |
| `test_EpsychSession` | the Epsych2 readers, session matching and `stitchEpsychSessions` |
| `test_ChronuxDataset` | params and tapers, every source kind, `continuous`, trial alignment and policies, spikes, spike trials, binned spikes, the phy source, guard rails |
| `test_FieldTripExport` | the raw, spike and event structures, and `validate` as a no-op without FieldTrip |
| `test_EventEpochs` | `eventEpochs` / `exportEpochs`: which samples an epoch holds, which spikes land in it and their stamps, incomplete epochs in the trials table, the behavior source and its columns, the `.mat`, the `Export.Epoch*` settings and the `epochs` kind of `DatasetOutputs` |
| `test_DatasetOutputs` | classification by variables, decoys, newest-wins, merged and per-signal loading, pinning, caching |
| `test_DatasetTracker` | the filesystem inventory: recordings, probes, `.bin` sidecars, Kilosort4 runs |
| `test_CopySessions` (`matlab.unittest`) | pairing (ties, clock skew, midnight, short recordings, malformed names, Open Ephys sessions under a second recording root); stitching; copying (dry run, verification, existing destinations, resuming a partial copy, the background engine and its progress, cancel); the quiet time and two copies of one session; the scheduled copy (what a run copies and leaves alone, its log, summary and exit code, the settings, the task definition, and a real task that Windows runs and that is removed again); and the Copy tab, including its Scheduled copy panel |
| `test_LocalCleanup` (`matlab.unittest`) | `planLocalCleanup` / `runLocalCleanup` on a recording copied as the Copy tab would, with a sorting folder, a `.bin` and pipeline outputs: what a clean up removes and keeps, and that it removes only that |

**`analysis/`**

| Suite | Covers |
| --- | --- |
| `test_EphysAnalysisCompute` | no recording: seeded spike trains and synthetic signals check `spikePSTH`, `firingRate`, `tuningCurve`, `evokedPotential`, `unitCorrelation`, the trial-filter compiler, and that every renderer draws into a figure, a uifigure and a tiled layout |
| `test_EphysAnalysisEpochs` | a small synthetic project run through the pipeline: `loadAnalysisSource` against the generator's truth, event references in trial and recording scope, `epochTable`, grouping and selection, "between" epochs, `selectUnits`, the error identifiers |
| `test_EphysAnalysisConfig` | defaults, JSON round trips (`Inf`, `NaN`, empty and one-item lists, `"default"` sentinels, a mixed `Plots` array), `plotFor`, plot ids, every `validate` rule, `LoadWarnings`, `BadSchema`, `figureFileName` |
| `test_EphysAnalysisRunner` | `plan` and its skip reasons, `run` writing PNG + SVG figures by the file-name pattern, an HTML and a multi-page PDF report, `cancel`, and the compact and standalone scripts writing pixel-identical figures and the same report |
| `test_EphysAnalysisApp` | the analysis GUI headlessly over a synthetic project: Scan, the dataset details, grouping, adding and previewing a plot, editing it, the gather / apply round trip, save and reopen, a generated script, a run, closing |

A few checks are skipped when something is missing: signal-processing checks without the Signal Processing Toolbox, FieldTrip validation without FieldTrip, the `run_si_ks4.py` loader checks without a kilosort environment (and the NWB one without h5py in it), and the copy and scheduled-copy tests off Windows (they need `robocopy` and Task Scheduler). Two of the scheduled-copy tests create a task under `\ephys_analysis_test` in Task Scheduler and delete it when they end.

## Writing a suite

Function-style suites follow one shape:

```matlab
function test_MyThing()
%test_MyThing  What this suite checks.

here = fileparts(mfilename('fullpath'));
addpath(here); addpath(fileparts(here));

root = fullfile(tempdir, sprintf('MyThing_%s', datestr(now, 'yyyymmdd_HHMMSSFFF'))); %#ok<TNOW1,DATST>
mkdir(root);
cleanup = onCleanup(@() rmdirQuiet(root));

nPass = 0; nFail = 0;
    function check(cond, msg)
        if cond
            nPass = nPass + 1; fprintf('  PASS: %s\n', msg);
        else
            nFail = nFail + 1; fprintf(2, '  FAIL: %s\n', msg);
        end
    end
    function id = errorId(fcn)
        id = '';
        try, fcn(); catch ME, id = ME.identifier; end
    end

fprintf('\n== 1. something ==\n');
check(true, 'a thing is true');
check(strcmp(errorId(@() error('X:Y', 'no')), 'X:Y'), 'the right error id');

fprintf('\n====  %d passed, %d failed  ====\n', nPass, nFail);
if nFail > 0
    error('test_MyThing:Failures', '%d checks failed.', nFail);
end
end

function rmdirQuiet(root)
if isfolder(root)
    try, rmdir(root, 's'); catch, end
end
end
```

`run_all_tests` picks up any `test_*.m` in `pipeline/` or `analysis/`, so a new suite needs no registration.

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

The analysis suites share `analysis/private/makeAnalysisFixture`: a small synthetic project with each trial pairing approved (using the scenario's cuts) and the Behavior, Signals and Spikes steps run.

For a realistic project, the generators write recordings, Epsych2 sessions, ground-truth units and a config, and return the truth of everything they wrote:

```matlab
S = makeSyntheticProject(tempname, Preset="small", Scenarios=["clean" "late-start"]);
S.datasets(2).expectedCuts      % what the trial pairing should need
```

See [Synthetic test data](Synthetic-Test-Data). Universal-format fixtures are quickest with `BinaryReader.writeDescriptor` next to a small `.bin` you write yourself.

## Testing the app headlessly

`uifigure` apps run fine under `matlab -batch`. Two things matter: restore the user's preferences, and never open a blocking dialog.

[`tools/wiki/wikiScreenshots.m`](https://github.com/dstolz/ephys_analysis/blob/main/tools/wiki/wikiScreenshots.m) drives the app the same way to take this wiki's screenshots; its [README](https://github.com/dstolz/ephys_analysis/blob/main/tools/wiki/README.md) lists what can go wrong (a hung `exportapp`, a stale frame on a busy machine).

```matlab
g = EphysPreprocessingApp.PrefGroup;
saved = [];
if ispref(g); saved = getpref(g); end
prefCleanup = onCleanup(@() restorePrefs(g, saved));
if ispref(g, 'LastConfigFile'); setpref(g, 'LastConfigFile', ''); end   % don't reopen the user's config

app = EphysPreprocessingApp;
appCleanup = onCleanup(@() closeApp(app));      % stopKSMonitor + delete(app.Fig)

S = app.createSyntheticProject(fullfile(tempdir, 'app_project'), Preset="small");
app.selectDataset(1);
app.onTrialsLoad("recorded");
app.onTrialsApprove("approved");
app.onSpikesPreview();
app.runPipeline(Steps="signals");
```

- **Drive the app through its methods**, not through clicks: `app.onScan()`, `app.onPlan()`, `app.runPipeline(...)`. For a control, call its callback: `ctrl.ValueChangedFcn(ctrl, [])`; for a menu item, `item.MenuSelectedFcn(item, [])`.
- **Avoid dialogs.** `uiconfirm` and `uigetdir` block forever in a batch run. Keep the config clean before actions that ask about unsaved changes, and use the explicit-choice arguments where they exist: `app.onOptimizeKS4ForProbe("cancel" | "generate" | "derive")` instead of `"ask"`.
- **Close with `delete(app.Fig)`** after `stopKSMonitor()`. That bypasses the close handler, so nothing prompts and the user's preferences are not overwritten.
- **Never run two app-driving MATLAB processes at once.** Both back up and restore the same preference group, and they will race on `matlabprefs.mat`. Run such suites sequentially in one `-batch` call.

`test_EphysPreprocessingApp.m` and `test_SyntheticDataset.m` are the worked examples. `test_EphysAnalysisApp.m` does the same for the analysis app, whose preferences live in the group `EphysAnalysisApp`.

## Conventions worth keeping

- Check error identifiers, not messages (`errorId(@() ...)` above).
- Keep fixtures in `tempdir` and delete them with `onCleanup`.
- Gate checks that need a toolbox on `license('test', ...)` and print a skip line.
- The repository stores LF line endings, and with `core.autocrlf` a Windows working tree holds a mix of CRLF and LF files. Keep each file's endings when you edit it (MATLAB's editor does; Git Bash's `sed -i` strips the CRs).
