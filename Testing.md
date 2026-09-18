The repository has a test suite that runs without real recordings, without Python and without any optional toolbox. Every suite builds its own fixtures in a temporary folder and deletes them afterwards.

## Running the tests

```matlab
cd C:\src\ephys_analysis\pipeline
run_all_tests                                  % every test_*.m; errors if any suite fails
run_all_tests("test_EphysPipeline")            % one suite
run_all_tests(["test_EphysDataset" "test_UnitLabels"])
results = run_all_tests();                     % table: Suite, Passed, Seconds, Message
```

`run_all_tests` prints PASS/FAIL lines per check and a summary table, and raises `run_all_tests:Failures` when any suite failed, so it drives a batch run:

```bat
matlab -batch "cd('C:\src\ephys_analysis\pipeline'); run_all_tests"
```

Use single quotes inside `-batch`: the shell strips double quotes.

Most suites are function-style scripts, so you can call one directly (`test_EphysPipeline`). `test_CopySessions` is a `matlab.unittest` class, which needs the runner:

```matlab
runtests("test_CopySessions")
```

`run_all_tests` detects the class suites and runs them with `runtests`, so it handles both.

## What each suite covers

| Suite | Covers |
| --- | --- |
| `test_EphysDataset` | 20 sections: header parsing, `readData`, `toBin` vs `matrix2kilosort`, filtering and artifacts, the project, dry runs, split layouts, `detectSpikes` (block and whole-recording, parallel), the manifest, sorted units, `spikesToMat`, the reader registry and `BinaryReader`, the exports and behavior |
| `test_EphysPipelineConfig` | defaults and normalization, JSON round trips with `Inf`/`NaN`/empties, schema rejection, `ks4Settings`, probe parameter files and `ks4ProbeDefaults`, the option builders, `validate` |
| `test_EphysPipeline` | selection by key, plan statuses, the sorting dry run, per-step outputs equal to direct calls, the behavior step, the artifact cache, cancellation, parallel options |
| `test_EphysPipelineScript` | both generated scripts are `checkcode`-clean, run, and produce identical outputs; the standalone script never mentions the runner |
| `test_EphysPreprocessingApp` | the GUI headlessly: config ↔ controls round trip, the unsaved marker, the flow chart, the Run checklist, scan and selection, plan, **Optimize for probe**, one step, save and reopen |
| `test_SyntheticDataset` | the generators, per-scenario pairing, the other layouts, the generated config through the pipeline, and the app's **Create synthetic test project** action |
| `test_TrialPairing` | `pairEpsychTrials` cases, cuts, partial intervals, inverted lines, the events cache, manifest round trips, the behavior step |
| `test_UnitLabels` | `parseNameTokens`, `nameIdentity`, unit labels and locations, notes, identity errors, collisions, `unitTable` |
| `test_EpsychSession` | the Epsych2 readers and session matching |
| `test_ChronuxDataset` | params and tapers, every source kind, `continuous`, trial alignment and policies, spikes, spike trials, binned spikes, the phy source, guard rails |
| `test_FieldTripExport` | the raw, spike and event structures, and `validate` as a no-op without FieldTrip |
| `test_DatasetOutputs` | classification by variables, decoys, newest-wins, merged and per-signal loading, pinning, caching |
| `test_DatasetTracker` | the filesystem inventory: recordings, probes, `.bin` sidecars, Kilosort4 runs |
| `test_CopySessions` (`matlab.unittest`) | pairing (ties, clock skew, midnight, short recordings, malformed names); stitching; copying (dry run, verification, existing destinations, resuming a partial copy, the background engine and its progress, cancel); the quiet time and two copies of one session; the scheduled copy (what a run copies and leaves alone, its log, summary and exit code, the settings, the task definition, and a real task that Windows runs and that is removed again); and the Copy tab, including its Scheduled copy panel |

A few checks are skipped when something is missing: signal-processing checks without the Signal Processing Toolbox, FieldTrip validation without FieldTrip, and the copy and scheduled-copy tests off Windows (they need `robocopy` and Task Scheduler). Two of the scheduled-copy tests create a task under `\ephys_analysis_test` in Task Scheduler and delete it when they end.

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

`run_all_tests` picks up any `test_*.m` in `pipeline/`, so a new suite needs no registration.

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

For a realistic project, the generators write recordings, Epsych2 sessions, ground-truth units and a config, and return the truth of everything they wrote:

```matlab
S = makeSyntheticProject(tempname, Preset="small", Scenarios=["clean" "late-start"]);
S.datasets(2).expectedCuts      % what the trial pairing should need
```

See [Synthetic test data](Synthetic-Test-Data). Universal-format fixtures are quickest with `BinaryReader.writeDescriptor` next to a small `.bin` you write yourself.

## Testing the app headlessly

`uifigure` apps run fine under `matlab -batch`. Two things matter: restore the user's preferences, and never open a blocking dialog.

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

`test_EphysPreprocessingApp.m` and `test_SyntheticDataset.m` are the worked examples.

## Conventions worth keeping

- Check error identifiers, not messages (`errorId(@() ...)` above).
- Keep fixtures in `tempdir` and delete them with `onCleanup`.
- Gate checks that need a toolbox on `license('test', ...)` and print a skip line.
- The working tree uses CRLF line endings. Edit with MATLAB or an editor that preserves them.
