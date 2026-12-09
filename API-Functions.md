The standalone functions in [`pipeline/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline) and at the repository root. The reference at the end lists every signature, option and help text, and then the private helpers, which are not part of the public API and can change without notice. The analysis module's functions are on [API: Analysis functions](API-Analysis-Functions).

Some things that look like functions are methods: digital-line naming (`EphysDataset.lineNaming`, `parseLineNames`, `relabelEvents`, `digitalEvents`), a dataset's unit quality (`EphysDataset.unitQuality`) and its variables (`EphysDataset.setVariables`) are on [API: EphysDataset](API-EphysDataset); the rules for tags and variables are [`TagSet`](API-TagSet) and [`DatasetVariables`](API-DatasetVariables). `pipeline/` also holds two PowerShell scripts the app starts detached: `copy_engine.ps1`, which does the copying for `copySessions(..., Background=true)` (one batched robocopy per folder), and `resource_monitor.ps1`, which samples CPU, memory, disk and GPU use for the Run tab. Both are Windows-only ([Platforms](Platforms)).

<!-- toc -->
**Contents**

- [By purpose](#by-purpose)
- [Notes on individual functions](#notes-on-individual-functions)
- [Reference](#reference)
  - [addpath_nogit](#addpath_nogit)
  - [readEpsychSession](#readepsychsession)
  - [epsychSessionMeta](#epsychsessionmeta)
  - [findEpsychSessions](#findepsychsessions)
  - [matchEpsychSession](#matchepsychsession)
  - [pairEpsychTrials](#pairepsychtrials)
  - [digitalLinePolarity](#digitallinepolarity)
  - [stitchEpsychSessions](#stitchepsychsessions)
  - [deriveEvents](#deriveevents)
  - [tableFilterFcn](#tablefilterfcn)
  - [respCodeBits](#respcodebits)
  - [containingTrial](#containingtrial)
  - [findCopySessions](#findcopysessions)
  - [stitchCopySessions](#stitchcopysessions)
  - [copySessions](#copysessions)
  - [planLocalCleanup](#planlocalcleanup)
  - [cleanupMoveTargets](#cleanupmovetargets)
  - [runLocalCleanup](#runlocalcleanup)
  - [sortingSlot](#sortingslot)
  - [waitForSortingSlot](#waitforsortingslot)
  - [sortRunLive](#sortrunlive)
  - [unitQualityMetrics](#unitqualitymetrics)
  - [unitQualityCriteria](#unitqualitycriteria)
  - [unitQualityPass](#unitqualitypass)
  - [writeUnitQualityReport](#writeunitqualityreport)
  - [sortSweep](#sortsweep)
  - [unitTable](#unittable)
  - [parseNameTokens](#parsenametokens)
  - [subjectAndDate](#subjectanddate)
  - [datasetFilter](#datasetfilter)
  - [intan2matlab](#intan2matlab)
  - [matrix2kilosort](#matrix2kilosort)
  - [extract_trials](#extract_trials)
  - [recordingChannels](#recordingchannels)
  - [removeLineNoise](#removelinenoise)
  - [icaFit](#icafit)
  - [icaSolverDefaults](#icasolverdefaults)
  - [icaProjection](#icaprojection)
  - [icaSuggest](#icasuggest)
  - [icaSpikeLike](#icaspikelike)
  - [usePicard](#usepicard)
  - [resampleSignal](#resamplesignal)
  - [makeSyntheticProject](#makesyntheticproject)
  - [makeSyntheticRecording](#makesyntheticrecording)
  - [makeSyntheticProbe](#makesyntheticprobe)
  - [syntheticModel](#syntheticmodel)
  - [syntheticTaskSchedule](#synthetictaskschedule)
  - [benchmarkDetection](#benchmarkdetection)
  - [probeMapProblems](#probemapproblems)
  - [writeProbeMap](#writeprobemap)
  - [siteNeighbors](#siteneighbors)
  - [folderReachable](#folderreachable)
  - [listTree](#listtree)
  - [matchFiles](#matchfiles)
  - [useCarasLabDB](#usecaraslabdb)
  - [addToManifest](#addtomanifest)
  - [writeManifestTags](#writemanifesttags)
  - [writeManifestVariables](#writemanifestvariables)
  - [readJsonFile](#readjsonfile)
  - [writeJsonFile](#writejsonfile)
  - [stringifyNonFinite](#stringifynonfinite)
  - [readNPY](#readnpy)
  - [writeNPY](#writenpy)
  - [readNPZ](#readnpz)
  - [writeNPZ](#writenpz)
  - [readNewLines](#readnewlines)
  - [read_Intan_RHD2000_file_modified](#read_intan_rhd2000_file_modified)
  - [ephysVersion](#ephysversion)
  - [ephysUpdateCheck](#ephysupdatecheck)
  - [ephysProvenance](#ephysprovenance)
  - [provenanceForJson](#provenanceforjson)
  - [platformSupport](#platformsupport)
  - [openInSystem](#openinsystem)
  - [showAbout](#showabout)
  - [styleButton](#stylebutton)
  - [fitToScreen](#fittoscreen)
  - [copyFilesToClipboard](#copyfilestoclipboard)
  - [run_all_tests](#run_all_tests)
  - [findTestSuites](#findtestsuites)
- [Private helpers](#private-helpers)

<!-- /toc -->

## By purpose

| Function | What it does | Guide |
| --- | --- | --- |
| **Path setup** | | |
| `addpath_nogit(root)` | adds a folder and every subfolder to the path, skipping hidden ones (`.git`, `.claude`, ...) | [Installation](Installation) |
| **Epsych2 sessions and trials** | | |
| `readEpsychSession(file)` | `[trials, info, meta]` from a session `.mat` | [Behavior and trial pairing](Behavior-and-Trial-Pairing) |
| `epsychSessionMeta(file)` | the cheap summary (reads only `Info`) | |
| `findEpsychSessions(dirs)` | a table of sessions found under folders | |
| `matchEpsychSession(T, ds)` | picks the session that belongs to a recording (prefix / time) | |
| `pairEpsychTrials(trials, events, Fs, ...)` | pairs trials with the trial line's intervals, in order | [Trials tab](Trials-Tab) |
| `digitalLinePolarity(events, invertedLines, nSamples, Fs)` | re-labels active-low lines: `[events, applied]` | |
| `stitchEpsychSessions(files, ...)` | joins several Epsych2 session files into one session, in chronological order | [Copy tab](Copy-Tab#stitching-epsych-files) |
| `deriveEvents(events, trials, defs, TrialLine=)` | new digital lines: a line's intervals in the trials that meet conditions (the `Behavior.DerivedEvents` of a config) | |
| `tableFilterFcn(expr, columns)`, `respCodeBits()` | a trial-filter expression (`"Depth >= -6 & Hit"`) compiled to a function of a trials table, never `eval`; the bit of each response word (`Hit`, `Miss`, `CR`, `FA`, ...) in Epsych2's response code | |
| `containingTrial(x, on, off, tol)` | the paired trial that holds each time or interval | |
| **Copying sessions from the source** | | |
| `findCopySessions(subjects, dateSpec, ...)` | lists a subject's recordings (Intan RHX folders, Open Ephys GUI sessions, TDT blocks) and ePsych files on the source and pairs them by the times in their names | [Copy tab](Copy-Tab) |
| `stitchCopySessions(T, rows)` | merges rows picked by hand into one recording whose ePsych files are stitched | [Copy tab](Copy-Tab#stitching-epsych-files) |
| `copySessions(T, ...)` | copies sessions to local folders, verified, with a manifest; `Background=true` returns at once, the copy running in the detached engine `copy_engine.ps1`. **Dry run by default**; Windows only | |
| [`CopySchedule`](API-CopySchedule) (a class) | copies the new sessions of chosen subjects at an interval, through Windows Task Scheduler, with no MATLAB open | [Copy tab](Copy-Tab#scheduled-copy) |
| **Freeing local disk space** | | |
| `planLocalCleanup(datasets, Remove=...)` | the preview: one row per local file of the datasets, `remove` or `keep` and why. Changes nothing | [Clean up tab](Clean-Up-Tab) |
| `cleanupMoveTargets(T, destination, IfExists=)` | where a move would put each `remove` file, and what is in the way. Changes nothing | |
| `runLocalCleanup(T, Method=...)` | deletes, recycles or moves the `remove` rows of a plan, re-checking each file first, and writes `<Name>_cleanup.json` | |
| **Background Kilosort4 runs** | | |
| `sortingSlot(runs, maxRunning, devices)` | whether another background run may start now, and on which GPU | [Run tab](Run-and-Flow-Tabs#queued-sorting-runs) |
| `waitForSortingSlot(runs, maxRunning, ...)` | waits until fewer than `maxRunning` runs are going; returns the device | |
| `sortRunLive(statusFiles)` | how each background run stands (`running`, `done`, `error`, `canceled`), a run whose process vanished counted as `error` | |
| **Unit quality and sort comparison** | | |
| `unitQualityMetrics(spikes, Fs=, NumSamples=)` | firing rate, ISI violations, presence ratio, amplitude cutoff, SNR and drift per unit, as SpikeInterface defines them | [Review tab](Review-Tab) |
| `unitQualityCriteria()`, `unitQualityPass(Q, criteria)` | the default good-unit criteria (the Allen Institute's thresholds), and which units meet them | |
| `writeUnitQualityReport(units, file)` | one HTML page of a sort's unit quality (the Review tab's **QC report**) | |
| `sortSweep(ds, variants)` | sorts one dataset with several Kilosort4 settings on the same `.bin` and compares the sorts' unit quality | [Kilosort4 notes](Kilosort4-Notes) |
| **Units and names** | | |
| `unitTable(units \| files, ...)` | one table row per sorted unit, across files, with the quality metrics when the units carry them | [Loading outputs](Loading-Outputs#all-units-in-one-table) |
| `parseNameTokens(name, pattern)` | splits a dataset name into tokens | [Project tab](Project-Tab#name-pattern-and-token-columns) |
| **Dataset subjects, dates and filters** | | |
| `subjectAndDate(names, pattern, acq)` | the subject ID and the recording day of datasets, for the tables that list them | [Project tab](Project-Tab#name-pattern-and-token-columns) |
| `datasetFilter(subject, tagSets, ...)` | which datasets pass a subject, tag and text filter: the filter of the datasets tables | [Dataset browser](Dataset-Browser#the-filter) |
| **Derived signals and conversion** | | |
| `intan2matlab(folder, ...)` | `deriveSignals` as a standalone function, with a console progress bar | [Signals tab](Signals-Tab) |
| `matrix2kilosort(X, binFile, ...)` | writes a matrix as a Kilosort4 `.bin` plus a sidecar | [Custom recording formats](Custom-Recording-Formats) |
| `extract_trials(signal, onsets, Fs, twin)` | trial-aligned epochs from a continuous signal | |
| `recordingChannels(info, nCol)` | the 1-based amplifier channel of each column of an extract's signal | |
| **Signal cleaning** | | |
| `removeLineNoise(X, Fs=, ...)` | subtracts mains interference (a line frequency and its harmonics) fitted window by window, without filtering | [Signals tab](Signals-Tab) |
| **Resampling** | | |
| `resampleSignal(X, FsIn, FsOut)` | a signal at another rate, anti-aliased, with `t = 0` kept on the first sample and the ends free of filter edge effects: `[Y, Fs]` | |
| **Synthetic data** | | |
| `makeSyntheticProject(root, ...)` | a whole test project: recordings (any `Format`: Intan, Open Ephys, TDT, binary), sessions, sorted output, probe, config | [Synthetic test data](Synthetic-Test-Data) |
| `makeSyntheticRecording(folder, ...)` | one synthetic recording and its session, with the ground truth; takes a [`SyntheticDesign`](API-SyntheticDesign) | [Synthetic tab](Synthetic-Tab) |
| `makeSyntheticProbe(nChan, ...)` | a matching probe map | |
| `syntheticTaskSchedule(...)` | the events a synthetic recording follows: the built-in AM-detection task | [Synthetic tab](Synthetic-Tab) |
| `syntheticModel(S, D, Fs, nSamp, nCh, ...)` | resolves a design against a schedule: spike trains, LFP and the signal (what the Synthetic tab previews and `makeSyntheticRecording` writes) | |
| `benchmarkDetection(...)` | scores spike and artifact detection against synthetic ground truth, with a JSON report | |
| **Probe maps** | | |
| `probeMapProblems(probe)` | why Kilosort4 could not read a probe map (empty when it can) | [Probe tab](Probe-Tab) |
| `writeProbeMap(file, probe)` | writes a Kilosort4 probe map `.json` in the shape Kilosort4 reads | |
| `siteNeighbors(pos, radiusUm)` | which probe sites lie within a distance of each other (the spike coincidence rule) | |
| **Folders and network shares** | | |
| `folderReachable(folder, timeout)` | whether a folder is there, without hanging on a network share that does not answer | |
| `listTree(root, recursive, ...)`, `matchFiles(D, patterns)` | the files under a folder, listing each sub-folder once, and the entries of that listing whose name matches a wildcard | |
| `useCarasLabDB()` | puts the lab database client (the CarasLabDB checkout) on the path when it is not there | [Lab database](Lab-Database) |
| **File I/O** | | |
| `addToManifest(target, Name=Value, ...)` | adds your own fields to a dataset's manifest, in its `custom` block | [Working with datasets](Working-with-Datasets#add-your-own-fields-to-the-manifest) |
| `writeManifestTags(target, tags)` | sets a dataset's [tags](API-TagSet) in its manifest, from the manifest file or its folder, without the recording | |
| `writeManifestVariables(target, Name=, Value=, ...)` | sets, changes or removes a dataset's [variables](API-DatasetVariables) in its manifest, logging each change, without the recording | |
| `readJsonFile(file, ...)`, `writeJsonFile(file, s, ...)` | JSON with atomic writes and `NaN`/`Inf` handling (`stringifyNonFinite`) | [File formats](File-Formats) |
| `readNPY(file)`, `writeNPY(file, data)` | `.npy` files, no toolbox needed | |
| `readNPZ(file)`, `writeNPZ(file, S)` | `.npz` archives (what the kCSD-python estimator takes and returns), no toolbox needed | |
| `readNewLines(file, pos)` | the whole lines a growing log has gained since a byte offset (the Run tab's Kilosort4 log tail) | |
| `read_Intan_RHD2000_file_modified(file)` | the Intan RHD reader behind `IntanReader` | [API: Readers](API-Readers) |
| **Version and provenance** | | |
| `ephysVersion()` | the release (the `VERSION` file) and the git checkout | |
| `ephysProvenance(...)`, `provenanceForJson(p)` | what every output records about the code and the run that wrote it | [File formats](File-Formats#provenance) |
| **Platforms** | | |
| `platformSupport(feature)` | which features depend on the operating system; one error for those that cannot run here | [Platforms](Platforms) |
| `openInSystem(target)` | opens a folder or file the operating system's way | |
| **App helpers** | | |
| `showAbout(fig, appName)` | the Help menu's About dialog | |
| `styleButton(b, role)` | sizes and colors an app button by what it does | |
| `fitToScreen(pos)` | a figure position shrunk and moved to fit the screen | |
| `copyFilesToClipboard(files)` | puts files on the Windows clipboard as File Explorer's Copy does (the Project tab's **Copy manifests**); Windows only | |
| **Checking an installation** | | |
| `run_all_tests(names, ...)` | runs the repository's test suites and returns a table, one row per suite | [Installation](Installation) |

## Notes on individual functions

**`extract_trials`** is a general helper, not used by the pipeline itself (`ChronuxDataset.trials` cites it for its indexing rule). It puts an onset `t` on row `round((t - 1/EventFs)·Fs) + 1` of the signal, so pass `EventFs=` (the recording rate) when the signal was derived at another rate. `trl` follows FieldTrip's convention: begin sample, end sample, offset.

**`copySessions`** defaults to `DryRun=true`. It never modifies the source and refuses ambiguous rows; unpaired rows are copied only with `IncludeUnpaired=true`. A destination file is replaced only when it is a partial or mismatched copy of its own source (`IfExists="resume"`, the default). A row whose source changed less than `MinQuietTime` ago, or whose session folder another copy batch is writing at that moment, is `skipped`.

**`planLocalCleanup` / `runLocalCleanup`** remove, by default, only what can be had again: a raw file goes only when it was copied by the Copy tab and its source (from `session_manifest.json`) still exists with the same size; `sorter_copy` (Kilosort4's `temp_wh.dat`) and `bin` (`<Name>.bin`, or `<Name>_ks4.bin`, and its sidecar) are needed only by phy's trace view; `envelope` (the Visualize tab's `<Name>_envelope_<what>.dat` caches) is built again when the tab next shows the signal. A step's outputs (`sorting`, `signals`, `spikes`, `behavior`, `artifacts`, `export`) go only when asked for, and a sorted-output folder picked by hand is kept. `runLocalCleanup` deletes (`Method="delete"`, the default), sends to the Recycle Bin (`"recycle"`, Windows only) or moves to a `Destination` (`"move"`), and skips a file whose size or source changed since the plan.

**`unitTable`** identifies a unit by `datasetKey` + `unitId`: the same unit twice raises `unitTable:DuplicateUnit`, while two units sharing a label only warn (`unitTable:DuplicateLabel`).

**`parseNameTokens`** requires the whole name to match; `ok` is false and the values are empty otherwise. An invalid pattern raises `parseNameTokens:BadPattern`.

**`makeSyntheticProject`** refuses a non-empty folder (`makeSyntheticProject:Exists`), and `Overwrite=true` only replaces a project this function wrote (`:NotSynthetic`).

## Reference

| Function | Description |
| --- | --- |
| **Path setup** | |
| [`addpath_nogit`](#addpath_nogit) | Add folder and subfolders to MATLAB path, excluding hidden (`.git`, `.claude`, ...) directories. |
| **Epsych2 sessions and trials** | |
| [`readEpsychSession`](#readepsychsession) | Load an Epsych2 behavioral session (.mat with Data + Info). |
| [`epsychSessionMeta`](#epsychsessionmeta) | Cheap summary of an Epsych2 session .mat (no trial data read). |
| [`findEpsychSessions`](#findepsychsessions) | Inventory Epsych2 session files under one or more folders. |
| [`matchEpsychSession`](#matchepsychsession) | Pick the Epsych2 session that belongs to a recording. |
| [`pairEpsychTrials`](#pairepsychtrials) | Pair Epsych2 trials, in order, with the intervals of a digital line. |
| [`digitalLinePolarity`](#digitallinepolarity) | Apply per-line TTL polarity to a digital-input events struct. |
| [`stitchEpsychSessions`](#stitchepsychsessions) | Join several Epsych2 session files into one session, in chronological order. |
| [`deriveEvents`](#deriveevents) | New digital-line events: a line's intervals in the trials that meet conditions. |
| [`tableFilterFcn`](#tablefilterfcn) | Compile a trial-filter expression into @(T) logical rows. |
| [`respCodeBits`](#respcodebits) | Epsych2 response-code bit of each response word. |
| [`containingTrial`](#containingtrial) | The trial that holds each time (or interval) of X. |
| **Copying sessions from the source** | |
| [`findCopySessions`](#findcopysessions) | Pair ePsych behavior files with recordings on the source by name. |
| [`stitchCopySessions`](#stitchcopysessions) | Merge source session rows into one recording whose ePsych files are stitched. |
| [`copySessions`](#copysessions) | Copy paired source sessions (recording folder + ePsych file) to local session folders. |
| **Freeing local disk space (Clean up tab)** | |
| [`planLocalCleanup`](#planlocalcleanup) | List the local files of datasets and which of them a clean up would remove. |
| [`cleanupMoveTargets`](#cleanupmovetargets) | Where a clean up's move puts each Remove file, what is already there, and what then happens. |
| [`runLocalCleanup`](#runlocalcleanup) | Remove the files a planLocalCleanup plan marks "remove": delete, recycle or move them. |
| **Background Kilosort4 runs** | |
| [`sortingSlot`](#sortingslot) | Whether another Kilosort4 run may start now, and on which device. |
| [`waitForSortingSlot`](#waitforsortingslot) | Wait until fewer than MAXRUNNING Kilosort4 runs are going. |
| [`sortRunLive`](#sortrunlive) | How each background sort run stands, a vanished process counted. |
| **Unit quality and sort comparison** | |
| [`unitQualityMetrics`](#unitqualitymetrics) | Quality metrics of sorted units, as SpikeInterface defines them. |
| [`unitQualityCriteria`](#unitqualitycriteria) | Default good-unit criteria on the quality metrics (unitQualityPass). |
| [`unitQualityPass`](#unitqualitypass) | Which units meet the good-unit criteria on their quality metrics. |
| [`writeUnitQualityReport`](#writeunitqualityreport) | One HTML page of a sort's unit quality: summary, histograms, table, waveforms. |
| [`sortSweep`](#sortsweep) | Sort one dataset with several Kilosort4 settings, and compare the sorts' unit quality. |
| **Units and names** | |
| [`unitTable`](#unittable) | One row per sorted unit: label, recording, location and notes. |
| [`parseNameTokens`](#parsenametokens) | Extract named tokens from a dataset / file name. |
| **Dataset subjects, dates and filters** | |
| [`subjectAndDate`](#subjectanddate) | Subject ID and recording day of datasets, for the tables that list them. |
| [`datasetFilter`](#datasetfilter) | Which datasets pass a subject, tag and text filter. |
| **Derived signals and conversion** | |
| [`intan2matlab`](#intan2matlab) | Read an Intan recording folder; optionally derive LFP, MUA, and/or spike-band signals. |
| [`matrix2kilosort`](#matrix2kilosort) | Write a continuous multichannel signal to a Kilosort4 .bin file. |
| [`extract_trials`](#extract_trials) | Epoch a multichannel signal around event onsets. |
| [`recordingChannels`](#recordingchannels) | 1-based amplifier channel of each extract column. |
| **Signal cleaning** | |
| [`removeLineNoise`](#removelinenoise) | Subtract mains interference (a line frequency and its harmonics) fitted window by window. |
| **ICA denoising** | |
| [`icaFit`](#icafit) | Fit an ICA model (unmixing U, mixing A) to a sample of a recording, with measures per component. |
| [`icaSolverDefaults`](#icasolverdefaults) | The iteration limit and convergence tolerance icaFit runs a method with when they are NaN. |
| [`icaProjection`](#icaprojection) | The [nChan x nChan] matrix that takes chosen ICA components out of the fitted channels. |
| [`icaSuggest`](#icasuggest) | The ICA components whose measures pass the suggestion rules. |
| [`icaSpikeLike`](#icaspikelike) | The ICA components that look like a neuron rather than shared noise. |
| [`usePicard`](#usepicard) | Put Picard's MATLAB code (picard.m) on the MATLAB path when it is not. |
| **Resampling** | |
| [`resampleSignal`](#resamplesignal) | A signal at another rate, anti-aliased, t = 0 kept on the first sample. |
| **Synthetic data** | |
| [`makeSyntheticProject`](#makesyntheticproject) | Write a synthetic project (recordings + Epsych2 sessions) for testing the pipeline. |
| [`makeSyntheticRecording`](#makesyntheticrecording) | Write one synthetic recording with its Epsych2 session (test data). |
| [`makeSyntheticProbe`](#makesyntheticprobe) | A Kilosort4 probe map for a synthetic recording. |
| [`syntheticModel`](#syntheticmodel) | Resolve a SyntheticDesign against a schedule: spike trains, evoked potentials, the signal. |
| [`syntheticTaskSchedule`](#synthetictaskschedule) | The built-in AM-detection task as a synthetic-recording schedule. |
| [`benchmarkDetection`](#benchmarkdetection) | Score spike and artifact detection against synthetic ground truth. |
| **Probe maps and sites** | |
| [`probeMapProblems`](#probemapproblems) | Why Kilosort4 could not read a probe map, when it could not. |
| [`writeProbeMap`](#writeprobemap) | Write a Kilosort4 probe map .json. |
| [`siteNeighbors`](#siteneighbors) | Which sites lie within a distance of each other on the probe. |
| **Folders and network shares** | |
| [`folderReachable`](#folderreachable) | Whether a folder is there, without hanging on a network share that does not answer. |
| [`listTree`](#listtree) | Files under a folder, listing each sub-folder once. |
| [`matchFiles`](#matchfiles) | The entries of a dir struct whose name matches a wildcard. |
| [`useCarasLabDB`](#usecaraslabdb) | Put the CarasLabDB checkout (the labclient package) on the MATLAB path when it is not. |
| **File I/O** | |
| [`addToManifest`](#addtomanifest) | Add your own fields to a dataset's manifest. |
| [`writeManifestTags`](#writemanifesttags) | Write a dataset's tags into its manifest, without the dataset. |
| [`writeManifestVariables`](#writemanifestvariables) | Set, change or remove a dataset's variables in its manifest, logging each change. |
| [`readJsonFile`](#readjsonfile) | Read and decode a JSON file. |
| [`writeJsonFile`](#writejsonfile) | Write a struct as pretty-printed JSON, atomically. |
| [`stringifyNonFinite`](#stringifynonfinite) | Replace non-finite numbers with "Inf" / "-Inf" / "NaN" strings. |
| [`readNPY`](#readnpy) | Read a little-endian NumPy .npy array (numeric, bool or unicode text). |
| [`writeNPY`](#writenpy) | Write a numeric, logical or text array as a little-endian NumPy .npy file. |
| [`readNPZ`](#readnpz) | Read a NumPy .npz archive into a struct. |
| [`writeNPZ`](#writenpz) | Write the fields of a struct as a NumPy .npz archive. |
| [`readNewLines`](#readnewlines) | The whole lines a growing text file has gained since byte POS. |
| [`read_Intan_RHD2000_file_modified`](#read_intan_rhd2000_file_modified) |  |
| **Version and provenance** | |
| [`ephysVersion`](#ephysversion) | The version of this code: its release number and git checkout. |
| [`ephysUpdateCheck`](#ephysupdatecheck) | Whether GitHub has a newer version of this code than the one running. |
| [`ephysProvenance`](#ephysprovenance) | What an output records about the code and the run that wrote it. |
| [`provenanceForJson`](#provenanceforjson) | ephysProvenance's struct, ready to write into a JSON file. |
| **Platforms** | |
| [`platformSupport`](#platformsupport) | Which features depend on the operating system, and one error for those that cannot run here. |
| [`openInSystem`](#openinsystem) | Open a folder or file the way the operating system does. |
| **App helpers** | |
| [`showAbout`](#showabout) | The Help menu's About dialog: which version of the code is running. |
| [`styleButton`](#stylebutton) | Size and color app buttons by what they do. |
| [`fitToScreen`](#fittoscreen) | A figure position that fits the screen it is on. |
| [`copyFilesToClipboard`](#copyfilestoclipboard) | Put files on the Windows clipboard, as File Explorer's Copy does. |
| **Tests** | |
| [`run_all_tests`](#run_all_tests) | Run the test suites of pipeline/ and analysis/ with matlab.unittest. |
| [`findTestSuites`](#findtestsuites) | The test suites of pipeline/ and analysis/. |

### addpath_nogit

```matlab
r = addpath_nogit(rootpth)
```

Add folder and subfolders to MATLAB path, excluding hidden (`.git`, `.claude`, ...) directories.

Source: [addpath_nogit.m](https://github.com/dstolz/ephys_analysis/blob/main/addpath_nogit.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `rootpth` | `(1,:) char` | *(required)* | `mustBeFolder` |

<details><summary>Help text</summary>

```text
  r = ADDPATH_NOGIT(rootpth) adds the specified folder `rootpth` and all
  its subfolders to the MATLAB search path, except for hidden folders
  below it (any folder whose name starts with a dot, such as `.git`,
  `.github` or `.claude`) and everything inside them. `.claude/worktrees`
  holds whole checkouts of a repository, which would otherwise shadow the
  real code. The function ensures compatibility
  with different operating systems by using the appropriate path
  separator (`;` for Windows, `:` for others).

  Input:
      rootpth - A character vector specifying the root folder whose
                subdirectories should be added to the path.

  Output:
      r - A character vector of the resulting search path after adding
          the filtered directories.

  Example:
      % Add all subfolders of 'my_project', excluding hidden directories
      addpath_nogit('C:\my_project');

  Notes:
      - This function uses `genpath` to generate the list of subfolders
        and filters out the hidden ones. Only the part below `rootpth`
        is checked, so a root that itself sits in a hidden folder works.
      - The `mustBeFolder` validation ensures that `rootpth` is a valid
        folder.
      - If no output argument is provided, the result is not returned.

DJS 2024
```

</details>

### readEpsychSession

```matlab
[trials, info, meta] = readEpsychSession(file)
```

Load an Epsych2 behavioral session (.mat with Data + Info).

Source: [pipeline/readEpsychSession.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/readEpsychSession.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  [TRIALS, INFO, META] = readEpsychSession(file)

  Epsych2 (https://github.com/dstolz/epsych2) saves one plain .mat per
  subject and session with two variables:
    Data   struct array, one element per completed trial: one field per
           readable parameter (stimulus values, RespCode/ResponseCode, ...)
           plus TrialIndex (chronological order), TrialID (row of the
           compiled trial table - NOT the presentation order),
           computerTimestamp (datetime at trial end) and isTest
    Info   the session snapshot: Subject, StartTime, Protocol, TrialTable,
           WriteParams, DataFilename, FormatVersion, ...
  No Epsych2 code is needed to read it.

  TRIALS is struct2table(Data): one row per trial, one column per
  parameter, values as saved (response codes are left as raw bit masks).
  INFO is the Info struct as saved. META is epsychSessionMeta(file) plus
  responseCodeField ("RespCode" | "ResponseCode" | "") and parameterNames.

  Pairing trials with the recording's digital-input events is a separate
  step (see the pipeline docs); this function only loads.

  See also epsychSessionMeta, findEpsychSessions, matchEpsychSession,
  EphysDataset.readBehavior.
```

</details>

### epsychSessionMeta

```matlab
meta = epsychSessionMeta(file)
```

Cheap summary of an Epsych2 session .mat (no trial data read).

Source: [pipeline/epsychSessionMeta.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/epsychSessionMeta.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  META = epsychSessionMeta(file) checks that FILE holds the Epsych2 variables
  Data (one struct element per trial) and Info (the session snapshot), reads
  only Info, and returns:
    file, stem              path and file name without extension
    subject                 Info.Subject (its Name field when it is a struct)
    startTime               Info.StartTime as a datetime (NaT when absent)
    nTrials                 elements of Data (from the file header)
    formatVersion           Info.FormatVersion (NaN when absent)
    dataFilename            Info.DataFilename ("" when absent)
    hasTrialTable           Info has TrialTable / WriteParams

  Errors with readEpsychSession:NotEpsych when Data or Info are missing.

  See also readEpsychSession, findEpsychSessions.
```

</details>

### findEpsychSessions

```matlab
T = findEpsychSessions(searchDirs, opts)
```

Inventory Epsych2 session files under one or more folders.

Source: [pipeline/findEpsychSessions.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/findEpsychSessions.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `searchDirs` | `(1,:) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Recursive` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  T = findEpsychSessions(dirs) scans every *.mat under DIRS (recursively by
  default), keeps the ones that hold the Epsych2 variables Data + Info, and
  returns a table with one row per session:
    File, Stem, Subject, StartTime, NTrials, FormatVersion
  sorted by StartTime. Only the small Info variable is read per file.

  Options: Recursive (default true).

  See also epsychSessionMeta, matchEpsychSession, readEpsychSession.
```

</details>

### matchEpsychSession

```matlab
match = matchEpsychSession(T, ds, opts)
```

Pick the Epsych2 session that belongs to a recording.

Source: [pipeline/matchEpsychSession.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/matchEpsychSession.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `T` | `table` | *(required)* |  |
| `ds` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Match` | `(1,1) string` | `"prefix-then-time"` | `mustBeMember(opts.Match, ["prefix","time","prefix-then-time"])` |
| `MaxStartOffsetMin` | `(1,1) double` | `30` | `mustBePositive` |

<details><summary>Help text</summary>

```text
  MATCH = matchEpsychSession(T, ds) where T is a findEpsychSessions table
  and DS an EphysDataset (or any struct/object with Name, Files and
  AcqDate). Two strategies:
    "prefix"  the recording folder name or one of its files starts with the
              session file stem. That is how Epsych2 names Intan RHX
              recordings (after the session data file), so it is exact when
              Epsych2 controlled the recorder. The longest matching stem
              wins; several sessions with the same longest stem are
              ambiguous.
    "time"    the session whose StartTime is nearest to the recording's
              AcqDate within MaxStartOffsetMin minutes. A session with a
              Subject (T.Subject, when it is not empty) that is not
              contained, ignoring case, in the recording's name or file
              names is vetoed: a time match alone ignores whose session it
              is. Two remaining sessions within a minute of each other are
              ambiguous.
  Match="prefix-then-time" (default) tries prefix first.

  MATCH is a struct: file ("" when nothing matched), method ("prefix" |
  "time" | ""), candidates (rows of T considered), ambiguous (logical),
  reason (text).

  See also findEpsychSessions, readEpsychSession, EphysDataset.BehaviorFile.
```

</details>

### pairEpsychTrials

```matlab
P = pairEpsychTrials(trials, events, Fs, opts)
```

Pair Epsych2 trials, in order, with the intervals of a digital line.

Source: [pipeline/pairEpsychTrials.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/pairEpsychTrials.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `trials` | `table` | *(required)* |  |
| `events` | `(1,1) struct` | *(required)* |  |
| `Fs` | `(1,1) double` | *(required)* | `mustBePositive` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `TrialLine` | `(1,1) string` | `"InTrial"` |  |
| `InvertedLines` | `(1,:) string` | `string.empty(1,0)` |  |
| `NumSamples` | `(1,1) double` | `NaN` |  |
| `CutTrials` | `(1,2) double` | `[0 0]` | `mustBeNonnegative, mustBeInteger` |
| `CutIntervals` | `(1,2) double` | `[0 0]` | `mustBeNonnegative, mustBeInteger` |
| `DropIntervals` | `(1,:) double` | `zeros(1, 0)` | `mustBePositive, mustBeInteger` |
| `SignalFs` | `(1,1) struct` | `struct()` |  |
| `Warn` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  P = pairEpsychTrials(TRIALS, EVENTS, Fs, Name=Value) pairs the rows of
  TRIALS (readEpsychSession: one row per trial, in the order they were
  run) with the intervals of the digital line Epsych2 holds on for the
  duration of a trial (TrialLine, default "InTrial") and returns the timing
  of every trial in seconds and in samples, plus the intervals of every
  other line that overlap each trial. Nothing here depends on the
  acquisition system: EVENTS is the universal events struct (one field per
  line, [k x 2] [t_on t_off] seconds with t = row/Fs, see EphysReader) and
  Fs its sample rate.

  Pairing
  -------
  The Epsych2 timestamps are not used. The first trial pairs with the
  first interval of the trial line, the second with the second, and so on:
  every interval is taken to be one trial. When the number of trials and
  the number of intervals differ, the first min(nTrials, nIntervals) still
  pair in order and the result is flagged (countMismatch, warnings, and a
  pairEpsychTrials:CountMismatch warning unless Warn=false). A mismatch
  means the recording did not cover the whole session (it was started
  late or stopped early) or the line carries intervals that are not
  trials. Resolve it with CutTrials / CutIntervals, which drop trials or
  intervals from the start or the end before pairing, and DropIntervals,
  which drops single intervals from the middle of the list (a glitch pulse
  on the line); the app's Trials tab does the end cuts interactively and
  EphysDataset.pairTrials keeps the reviewed cuts and drops in the
  manifest. Every result is meant to be reviewed.

  Timing cross-check
  ------------------
  Pairing by order alone cannot tell a glitch pulse plus a missing last
  pulse (the counts still agree, and every trial after the glitch is paired
  with the wrong interval) from a good pairing. When TRIALS has the
  Epsych2 computerTimestamp, it is checked against the intervals. Epsych2
  logs that time once it sees the trial is over, and starts the next trial
  only after that, so on the recording's clock a trial's timestamp lies
  after the end of its own interval and before the onset of the next
  trial's. It is not the trial's end: on real sessions it comes a few tens
  of ms after the TrialOffset on most trials but 1-3 s after it on a hit
  (the reward) and up to 20 s on the odd trial, so only these two bounds
  are tested, never the lag itself. Each paired trial bounds the offset
  between the computer clock and the recording's, [ts - next onset,
  ts - offset], widened by timingTolerance (0.5 s, for the drift between
  the two clocks); the first trial whose bounds miss those of every trial
  before it is reported as timingMismatch (its row; 0: none), with a
  pairEpsychTrials:TimingMismatch warning (unless Warn=false) when the
  counts agree: with a count mismatch the pairing is not trusted anyway and
  the check runs again on whatever the cuts leave. A trial paired one
  interval too early ends after the next onset it was given, one paired
  too late ends before its interval does. A session without
  computerTimestamp is not checked (timingChecked 0).

  Intervals at the recording edges
  --------------------------------
  An interval that begins at the first sample of the recording, or ends at
  its last sample (NumSamples), is partial: the line was already on when
  the recording started (it started during a trial, or before Epsych2 had
  set the line to its idle level, which for an inverted line is high) or
  was still on when the recording stopped. Such intervals are listed in
  partialIntervals, the trials paired with them are flagged "partial", and
  the count-mismatch warning points them out, since they are usually what
  has to be cut. Without NumSamples only the recording start is checked.

  Line polarity
  -------------
  EVENTS holds the HIGH runs of every line, as readers return them. Lines
  named in InvertedLines are on while low: their onset is the falling edge
  and their offset the last low sample (digitalLinePolarity, which needs
  NumSamples). Pass EVENTS that already had the polarity applied (e.g. an
  extract's events) with InvertedLines empty.

  Options
  -------
    TrialLine       "InTrial"   line whose intervals are trials
    InvertedLines   string list of lines with inverted polarity (default
                    none; names the struct lacks are ignored)
    NumSamples      recording length in samples (needed to invert a line
                    and to detect intervals that run to the recording end)
    CutTrials       [0 0]  trials to drop [from the start, from the end]
    CutIntervals    [0 0]  trial-line intervals to drop [start, end]
    DropIntervals   []  indices of single trial-line intervals to drop from
                    the middle of the list, numbered as in P.intervals (before
                    any cut); intervals the end cuts already drop are
                    ignored
    SignalFs       struct of derived-signal rates, e.g. struct('LFP', 1000)
    Warn            true: a count mismatch raises pairEpsychTrials:CountMismatch

  Output P
  --------
    trialLine, invertedLines (those applied), Fs, nSamples, nTrials,
       nIntervals, cutTrials, cutIntervals, dropIntervals ([1 x k] sorted)
    intervals      [nIntervals x 2] the trial line's intervals (s, polarity applied)
    events          the events struct with the polarity applied
    interval        [nTrials x 1] index into intervals (NaN when cut or unpaired)
    onset, offset   [nTrials x 1] seconds (t = row/Fs), NaN when unpaired
    onsetSample, offsetSample   1-based rows at Fs (first / last on sample)
    signalFs        struct: <signal> -> rate used (valid SignalFs entries)
    signalSamples   struct: <signal> -> [nTrials x 2] 1-based rows of that
                    signal, round((t - 1/Fs) * signalFs) + 1: row r at Fs
                    lies at (r-1)/Fs on the continuous clock, and this is
                    the signal's sample nearest it (ChronuxDataset.trials'
                    "event" onset rule)
    flag            [nTrials x 1] "ok" | "partial" | "cut" | "unpaired"
    partialIntervals   intervals touching the recording start or end
    unpairedTrials, unpairedIntervals   kept, but left without a partner
    nPaired, countMismatch
    timingMismatch  row of the first trial whose Epsych2 timestamp its
                    interval cannot have (0: none), timingChecked (how many
                    paired trials with a timestamp were checked),
                    timingTolerance (s; NaN when none was)
    warnings        string list: the count-mismatch message and/or the
                    timing-mismatch message, or empty
    lines           struct: <line> -> {nTrials x 1} [n x 2] seconds of that
                    line's intervals overlapping the trial (every line but
                    the trial line, polarity applied). An interval belongs
                    to every trial it overlaps: it begins at or before
                    TrialOffset + 1/Fs (an event on the first low row after
                    the trial still belongs to it) and ends at or after
                    TrialOnset
    columns         table (nTrials rows) to append to TRIALS: TrialInterval,
                    TrialOnset, TrialOffset, TrialOnsetSample,
                    TrialOffsetSample, TrialOnsetSample_<SIG>,
                    TrialOffsetSample_<SIG>, PairingFlag, TrialEvents
                    (struct: <line> -> [n x 2] s) and TrialEventSamples
                    (<line> -> [n x 2] rows at Fs)
    summary         one line of text

  See also readEpsychSession, EphysDataset.pairTrials, ChronuxDataset.trials.
```

</details>

### digitalLinePolarity

```matlab
[events, applied] = digitalLinePolarity(events, invertedLines, nSamples, Fs)
```

Apply per-line TTL polarity to a digital-input events struct.

Source: [pipeline/digitalLinePolarity.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/digitalLinePolarity.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `events` | `(1,1) struct` | *(required)* |  |
| `invertedLines` | `(1,:) string` | *(required)* |  |
| `nSamples` | `(1,1) double` | *(required)* |  |
| `Fs` | `(1,1) double` | *(required)* | `mustBePositive` |

<details><summary>Help text</summary>

```text
  [EVENTS, APPLIED] = digitalLinePolarity(EVENTS, INVERTEDLINES, NSAMPLES, Fs)
  takes the universal events struct (one field per line, [k x 2]
  [t_on t_off] seconds, t = row/Fs, as every reader returns it: the HIGH
  runs of each line) and relabels the lines named in INVERTEDLINES.

    normal   (default) a line is on while high: onset = rising edge (first
             high row), offset = last high row before the falling edge
    inverted a line is on while low: onset = falling edge (first low row),
             offset = last low row before the rising edge

  An inverted line's intervals are the complement of its high runs within
  rows 1..NSAMPLES, so a low stretch at the start or end of the recording
  counts the same way a high stretch there does for a normal line. Names in
  INVERTEDLINES that the struct does not have are ignored; APPLIED lists the
  lines that were inverted.

  See also EphysReader.highSegments, EphysDataset.deriveSignals,
  pairEpsychTrials.
```

</details>

### stitchEpsychSessions

```matlab
[Data, Info] = stitchEpsychSessions(files, opts)
```

Join several Epsych2 session files into one session, in chronological order.

Source: [pipeline/stitchEpsychSessions.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/stitchEpsychSessions.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `files` | `string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `OutFile` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  [DATA, INFO] = stitchEpsychSessions(files) loads every Epsych2 session
  file in FILES (variables Data + Info, see readEpsychSession) and joins
  them into one session, as if Epsych2 had run once: the trials of the
  earliest session first, then those of the next, and so on. The order is
  always chronological, whatever order FILES are given in: by
  Info.StartTime, or by the first trial's computerTimestamp for a session
  without a StartTime. The source files are only read.

  DATA is one struct element per trial, as Epsych2 writes it, plus
    StitchPart       the session the trial came from (1 = the earliest)
    StitchPartTrial  the trial's position in that session's Data
  TrialIndex, when present, is renumbered 1..N across the sessions. A
  parameter that some sessions lack is added to their trials as []. TrialID
  still indexes the TrialTable of the trial's own session
  (INFO.Stitch.Parts(StitchPart).Info.TrialTable).

  INFO is the earliest session's Info plus Info.Stitch:
    Tool, Created
    Parts   struct array, in stitched order: File, Name, Bytes, StartTime
            (the time the order was taken from), NTrials, Info (that
            session's own Info)

  stitchEpsychSessions(files, OutFile=f) also saves Data and Info to F
  (-v7, written to a temporary file and renamed into place).

  Errors
    stitchEpsychSessions:TooFew           fewer than two different files
    stitchEpsychSessions:AlreadyStitched  a file is itself a stitched session
    stitchEpsychSessions:Subject          the sessions name different subjects
    stitchEpsychSessions:NoStartTime      a session has no StartTime and no trial timestamps
    stitchEpsychSessions:Overlap          a session starts before the previous one's last trial
  and readEpsychSession:NotFound / NotEpsych for a file that is not an
  Epsych2 session.

  See also readEpsychSession, epsychSessionMeta, stitchCopySessions,
  copySessions.
```

</details>

### deriveEvents

```matlab
[events, D, failed] = deriveEvents(events, trials, defs, opts)
```

New digital-line events: a line's intervals in the trials that meet conditions.

Source: [pipeline/deriveEvents.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/deriveEvents.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `events` | `(1,1) struct` | *(required)* |  |
| `trials` | `table` | *(required)* |  |
| `defs` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `TrialLine` | `(1,1) string` | `""` |  |
| `Fs` | `(1,1) double` | `NaN` |  |
| `OnError` | `(1,1) string` | `"error"` | `mustBeMember(opts.OnError, ["error" "skip"])` |

<details><summary>Help text</summary>

```text
  [EVENTS, D, FAILED] = deriveEvents(EVENTS, TRIALS, DEFS, TrialLine=) adds one
  line to the events struct EVENTS (line -> [k x 2] [t_on t_off] s,
  polarity applied) for each derived-event definition in DEFS, and
  returns the definitions with their results in D. TRIALS is the behavior
  trials table with the pairing columns (TrialOnset, TrialOffset; see
  pairEpsychTrials) and the trial parameters the conditions use.

  A definition (EphysPipelineConfig.defaults("DerivedEvent"), the
  Behavior.DerivedEvents entries of a pipeline config) has
    Name        the new line's name, a valid MATLAB identifier that is not
                a line yet ("Trial", the trial line, a recorded line or an
                earlier derived event)
    Line        the line whose intervals are taken: any line of EVENTS
                ("Trial" = the trial line, TrialLine), including a derived
                event defined before this one
    Conditions  one or more logical expressions over the trial columns, in
                the trial-filter language (see trialSelection:
                "Depth >= -6", "Depth < -6 & Depth >= -10", "Hit | FA",
                ismember(Level, [40 60]), ...); never passed to eval
    Combine     "all" (default): a trial must meet every condition; "any":
                at least one
    InDataset   also put the line in the extract's events and a logical
                trials column named Name in the behavior file (used by the
                callers; deriveEvents only checks that no trial column has
                that name yet)
  The definitions are taken in order, so one can build on an earlier one.

  An interval of Line belongs to the paired trial whose [TrialOnset,
  TrialOffset + 1/Fs] holds its onset (the first such trial: one on the
  first low row after the trial is still its own); an interval that begins
  between trials belongs to the first paired trial it overlaps, the rule
  that lists it in that trial's TrialEvents (containingTrial, the overlap
  rule of pairEpsychTrials). It is kept when that trial meets the
  conditions. Intervals that touch no paired trial are dropped.

  D has one element per definition made (1 x 0 without any):
    index        the definition's place in DEFS
    name, line, conditions, combine, inDataset   the definition as given
    sourceLine   the line the intervals came from ("Trial" resolved)
    expression   the conditions as one expression ("(a) & (b)")
    description  "<line> intervals of the trials where <expression>"
    trials       [nTrials x 1] logical: the trial meets the conditions
                 (paired or not)
    nTrials      paired trials that meet them
    intervals    [k x 2] s, the new line's intervals
    nIntervals   k

  Options
    TrialLine   the line "Trial" stands for (the pairing's trial line)
    Fs          the events' sample rate (the pairing's Fs): the one sample
                after TrialOffset that still belongs to a trial. NaN (the
                default) estimates it from the trials' TrialOffsetSample /
                TrialOffset columns, else takes none (the closed
                [TrialOnset, TrialOffset])
    OnError     "error" (default): a definition that cannot be made is an
                error; "skip": it is left out of EVENTS and D, and FAILED
                says why (a session without a parameter a condition uses,
                when one config serves many sessions)
  FAILED is a struct array (index, name, identifier, message), 1 x 0 when
  every definition was made.

  Errors: deriveEvents:NoTrials (definitions without paired trials),
  deriveEvents:BadName, deriveEvents:NoLine, deriveEvents:BadCondition.

  See also EphysDataset.behaviorStruct, tableFilterFcn, pairEpsychTrials.
```

</details>

### tableFilterFcn

```matlab
[fcn, names] = tableFilterFcn(expr, columns, opts)
```

Compile a trial-filter expression into @(T) logical rows.

Source: [pipeline/tableFilterFcn.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/tableFilterFcn.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `expr` | `(1,1) string` | *(required)* |  |
| `columns` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `RespField` | `(1,1) string` | `"RespCode"` |  |

<details><summary>Help text</summary>

```text
  [FCN, NAMES] = tableFilterFcn(EXPR, COLUMNS, RespField=) checks EXPR (see
  trialSelection for the language) against the table columns COLUMNS and
  returns FCN, which maps a table with those columns to a logical column
  (one per row), and the column names EXPR uses. Identifiers become
  T.("name"), response words bitand(T.(RespField), bit) > 0, "!" "~",
  "&&" / "||" the row-wise "&" / "|",
  "!=" "~=" and a single "=" "=="; functions must be on the allow-list.
  The text is compiled with str2func, never eval, from these tokens only.
  Two shapes MATLAB would read otherwise than written are refused: a
  chained comparison ("0 < Depth < 5" is (0 < Depth) < 5: write
  "0 < Depth & Depth < 5") and "&&" / "||" mixed with "&" / "|" (row by
  row they bind differently). A trial whose response code is missing
  (NaN) matches no response word.
  With COLUMNS = [] only the syntax is checked (any name counts as a
  column). The analysis trial filters (selectTrials) and the pipeline's
  derived events (deriveEvents) share it.

  Errors: trialSelection:BadFilter.

  See also trialSelection, deriveEvents, respCodeBits.
```

</details>

### respCodeBits

```matlab
[bits, words] = respCodeBits()
```

Epsych2 response-code bit of each response word.

Source: [pipeline/respCodeBits.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/respCodeBits.m)

<details><summary>Help text</summary>

```text
  [BITS, WORDS] = respCodeBits() returns a struct mapping each response
  word to its bit in the trials' RespCode (ResponseCode) bit mask, and the
  words in order:

    Hit 1, Miss 2, CR 4, FA 8, Abort 16, Reward 32, Punish 64,
    NoResponse 128, Response 256

  A trial "is" a word when bitand(RespCode, bit) > 0. trialSelection's
  response list and the words in a filter expression use these.

  See also trialSelection, selectTrials, makeSyntheticRecording.
```

</details>

### containingTrial

```matlab
[owner, pairs] = containingTrial(x, on, off, tol)
```

The trial that holds each time (or interval) of X.

Source: [pipeline/containingTrial.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/containingTrial.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `x` | `double` | *(required)* |  |
| `on` | `(:,1) double` | *(required)* |  |
| `off` | `(:,1) double` | *(required)* |  |
| `tol` | `(1,1) double` | `0` | `mustBeNonnegative, mustBeFinite` |

<details><summary>Help text</summary>

```text
  OWNER = containingTrial(X, ON, OFF, TOL) takes X [n x 1] times in
  seconds and the trials' [ON OFF] (pairEpsychTrials' TrialOnset /
  TrialOffset, s; one entry per trial, NaN for a trial without a partner)
  and returns OWNER [n x 1], the row of the trial that holds each time:
      ON(k) <= x <= OFF(k) + TOL
  NaN where no trial holds it. A time held by two touching trials belongs
  to the earlier one.

  TOL is the one-sample asymmetry of the digital-event convention: an
  event is placed at t = row/Fs, TrialOnset is the first high row and
  TrialOffset the LAST high row of the trial line, so an event on the first
  low row (TrialOffset + 1/Fs) happened right after the trial and is still
  its own. Callers pass TOL = 1/Fs (0: the closed interval [ON OFF]).

  [OWNER, PAIRS] = containingTrial(IV, ON, OFF, TOL) with IV [n x 2]
  intervals [t_on t_off] also lists every overlap. OWNER is then the trial
  holding the interval's onset, else (the onset lies between trials) the
  first trial the interval overlaps. PAIRS [m x 2] holds [interval trial]
  rows for every trial an interval overlaps (IV(:,1) <= OFF + TOL and
  IV(:,2) >= ON), sorted by trial, then interval, so
  IV(PAIRS(PAIRS(:,2) == k, 1), :) are the intervals "in" trial k, which is
  what pairEpsychTrials keeps as TrialEvents. The rule for the 1-column
  form and the onset of the 2-column form is the same.

  Vectorized: a binary search over the sorted trial onsets for every time
  at once (discretize), then the offset test, so n times and k trials cost
  O((n + k) log k) and not n * k. Trials with a NaN onset or offset are left
  out. Assumptions: the trials do not overlap each other apart from
  touching (they are the intervals of one line paired in order), so only
  the trial starting last at or before a time, and the one before it, can
  hold it; trials with equal onsets are one trial (the first row wins).

  See also pairEpsychTrials, resolveEvents, deriveEvents.
```

</details>

### findCopySessions

```matlab
[T, skipped] = findCopySessions(subjects, dateSpec, opts)
```

Pair ePsych behavior files with recordings on the source by name.

Source: [pipeline/findCopySessions.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/findCopySessions.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `subjects` | `string` | *(required)* |  |
| `dateSpec` |  | *(required)* | `mustBeDateSpec` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `EpsychRoot` | `(1,1) string` | `"S:/RIG3_Backup_2025/epsych_files/Data"` |  |
| `RecordingRoots` | `(1,:) string` | `"S:/RIG3_Backup_2025/intan_files/Data"` | `mustBeNonempty` |
| `NamePatterns` | `(1,:) string` | `[EphysDataset.DefaultNamePattern, OpenEphysReader.DefaultNamePattern, TDTReader.DefaultNamePattern]` | `mustBeNonempty` |
| `ReaderOptions` | `struct` | `struct()` |  |
| `DestRoot` | `(1,1) string` | `"D:/EPHYS"` |  |
| `MaxLeadTime` | `(1,1) duration` | `minutes(10)` | `mustBeNonnegativeDuration` |
| `MaxLagTime` | `(1,1) duration` | `minutes(2)` | `mustBeNonnegativeDuration` |
| `AmbiguityMargin` | `(1,1) duration` | `seconds(30)` | `mustBeNonnegativeDuration` |
| `MinRecordingDuration` | `(1,1) duration` | `minutes(2)` | `mustBeNonnegativeDuration` |
| `LogFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  T = findCopySessions(subjects, dateSpec) lists the subjects' sessions on
  the source tree for a day (or a range of days) and pairs each recording
  folder (Intan RHX, Open Ephys GUI, TDT Synapse block or any other format a
  registered EphysReader reads) with its ePsych behavior file from the
  times in their names.
  Nothing is written to either tree; of the files, only headers are read:
  those of every recording taking part in the pairing (for
  MinRecordingDuration and the RecordingDuration column) and the ePsych
  files of the listed sessions (for the EpsychTrials column).

  subjects
    "SUBJ-ID-1255"          one subject, by its exact ID
    "SUBJ-ID-12*"           every subject whose folder name matches the
                            pattern, whole and case sensitive: * stands for
                            any run of characters, ? for any one character
    "" or "*"               every subject
  or several of these, as a string list or one string separated by spaces,
  commas or semicolons. A pattern is matched against the names of the
  folders directly under EpsychRoot and RecordingRoots, so a subject with
  a folder under any one of them is found. Each subject is paired on its
  own: one subject's ePsych files never pair with another's recordings.

  Names are matched whole, and the subject ID must match exactly
  (SUBJ-ID-125 never matches SUBJ-ID-1255_...):
    ePsych      <EpsychRoot>/<SUBJ>/<SUBJ>_<yyMMdd>T<HHmmss>.mat     (file)
    recording   <RecordingRoot>/<SUBJ>/<name>                        (folder)
  where <name> matches one of NamePatterns with SubjectID = SUBJ (see
  parseNameTokens): by default Intan's <SUBJ>_<yyMMdd>_<HHmmss>, the Open
  Ephys GUI's <SUBJ>_<yyyy-MM-dd>_<HH-mm-ss>[<appended text>] and a TDT
  Synapse block's <SUBJ>-<yyMMdd>-<HHmmss> (a tank named by the subject
  holding its blocks). Anything else
  in the subject folders is logged and skipped (never guessed at); it is
  also returned in SKIPPED.

  Pairing. An ePsych file is a candidate for a recording when its time lies
  in [RecordingTime - MaxLeadTime, RecordingTime + MaxLagTime] (ePsych
  usually starts 1-3 min before the recording; the lag allows for clock
  skew). Candidates are grouped into connected sets; within a set every
  candidate pair is sorted by |DeltaT| and assigned greedily one-to-one, so
  a conflict is resolved globally rather than by whichever file comes first.
  When, at an assignment, the recording or the ePsych file has another
  unassigned candidate whose |DeltaT| is within AmbiguityMargin, the whole
  set is marked ambiguous: none of its files are paired, and copySessions
  never copies them.

  A recording shorter than MinRecordingDuration (from its headers) takes
  no part in the pairing: it is never a candidate, so it can neither claim
  an ePsych file nor make a set ambiguous. It is listed as recording_only
  with a Note. A recording whose headers cannot be read has no known
  duration and is paired as usual.

  dateSpec
    datetime                one day (the time of day is ignored)
    [datetime datetime]     an inclusive range of days
    "yyMMdd"                one day, e.g. "260916"
    ["yyMMdd" "yyMMdd"]     an inclusive range of days
  A row is listed when its recording or its ePsych time falls on one of those
  days, so a session that crosses midnight appears under either day.
  Files up to MaxLeadTime + MaxLagTime outside the range take part in the
  pairing so that edge sessions pair the same way whatever range is asked.

  Options
    EpsychRoot       (default "S:/RIG3_Backup_2025/epsych_files/Data")
    RecordingRoots   string list (default "S:/RIG3_Backup_2025/intan_files/Data"):
                     roots holding one folder of recording folders per subject
    NamePatterns     recording folder name patterns (default
                     [EphysDataset.DefaultNamePattern, OpenEphysReader.DefaultNamePattern,
                     TDTReader.DefaultNamePattern])
    ReaderOptions    reader options for reading the recordings' headers
                     (a pipeline config's Acquisition section; default struct())
    DestRoot         (default "D:/EPHYS") only fills the DestDir column
    MaxLeadTime      duration, how long ePsych may start before the recording (default minutes(10))
    MaxLagTime       duration, how long ePsych may start after the recording (default minutes(2))
    AmbiguityMargin  duration (default seconds(30))
    MinRecordingDuration  duration, shorter recordings are not paired
                     (default minutes(2); 0 pairs every recording)
    LogFcn          function handle taking one string (default: print it)

  T has one row per recording folder plus one per ePsych file left
  unpaired, sorted by subject, then by time:
    Subject        string
    RecordingDir   string, full path ("" for an ePsych-only row)
    RecordingTime  datetime from the folder name (NaT for an ePsych-only row)
    EpsychFile     string, full path ("" when not paired)
    EpsychTime     datetime (NaT when not paired)
    DeltaT         duration EpsychTime - RecordingTime (negative: ePsych started first)
    Status         "paired" | "recording_only" | "epsych_only" | "ambiguous"
    DestDir        string, <DestRoot>/<SUBJ>/<recording folder name>; an
                   unpaired ePsych row uses the ePsych file name without .mat
    Note           string, why a row is ambiguous (its candidates) or unpaired
                   (including a recording shorter than MinRecordingDuration)
    RecordingDuration  duration of the recording from its headers (NaN
                   without a folder or when they cannot be read)
    Reader         the reader that reads it: "intan" | "openephys" |
                   "tdt" | "binary" | "" (none, or no folder)
    EpsychTrials   double, trials in the ePsych file (epsychSessionMeta;
                   NaN without a file or when it cannot be read)
    StitchFiles    cell, strings(0, 1) on every row: stitchCopySessions
                   merges rows picked by hand into a "stitched" row that
                   lists its ePsych files here
  A header that cannot be read is logged and leaves NaN.
  For an ambiguous ePsych file the row carries EpsychFile / EpsychTime and
  no recording folder.

  SKIPPED is a table (Path, Reason) of names that did not parse.

  Errors with findCopySessions:RootNotFound when EpsychRoot or a
  RecordingRoots folder is not a folder (e.g. the source drive is not
  mounted), with findCopySessions:BadPattern when a name pattern cannot
  give a subject and a start time, and with findCopySessions:BadSubject
  when a subject holds a character a folder name cannot (\ / : " < > |).
  A missing subject folder under an existing root is logged and treated
  as empty; so is a subject pattern that matches no folder.

  Examples
    T = findCopySessions("SUBJ-ID-1255", "260916");
    T = findCopySessions("SUBJ-ID-1255", datetime(2026,9,14) + [0 3], ...
            MaxLeadTime=minutes(5));
    T = findCopySessions("SUBJ-ID-12*", "260916");       % SUBJ-ID-120, SUBJ-ID-1255, ...
    T = findCopySessions("", ["260914" "260916"]);        % every subject
    R = copySessions(T(T.Status == "paired", :), DryRun=true);

  See also copySessions, stitchCopySessions, findEpsychSessions,
  matchEpsychSession.
```

</details>

### stitchCopySessions

```matlab
[T, row, kept] = stitchCopySessions(T, rows)
```

Merge source session rows into one recording whose ePsych files are stitched.

Source: [pipeline/stitchCopySessions.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/stitchCopySessions.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `T` | `table` | *(required)* |  |
| `rows` |  | *(required)* | `mustBeVector` |

<details><summary>Help text</summary>

```text
  T = stitchCopySessions(T, rows) takes a findCopySessions table and the
  rows (indices or a logical mask), picked by hand, that hold one
  recording folder and the ePsych files that belong to it, and replaces
  them with one "stitched" row. copySessions copies that row's recording
  folder and joins its ePsych files, in chronological order, into one
  Epsych2 session file (stitchEpsychSessions), so the local session folder
  holds a single behavior file as usual.

  The rows must hold exactly one recording folder and, between them, at least
  two ePsych files, all of one subject. Rows of any status can be merged:
  ambiguous rows (picking the files resolves them) and rows stitched
  before (their files join the new set).

  The stitched row takes the recording folder row's place (RecordingDir,
  RecordingTime, RecordingDuration, Reader, DestDir are kept); the other
  rows are removed. It has
    Status        "stitched"
    StitchFiles   every ePsych file, in chronological order (by the time in
                  its name, as findCopySessions reads it)
    EpsychFile, EpsychTime, DeltaT   those of the earliest file
    EpsychTrials  the sum over the files (NaN when a count is unknown)
    Note          the files in order, each with its start relative to the
                  recording

  [T, ROW, KEPT] = stitchCopySessions(...) also returns the stitched row's
  index in the returned T and a logical mask of the input rows that remain
  (in order), to carry per-row state such as tick boxes along.

  Errors with stitchCopySessions:BadRows when ROWS name fewer than two
  rows, several subjects, not exactly one recording folder, fewer than two
  ePsych files, or an ePsych file whose name holds no time.

  Example
    T = findCopySessions("SUBJ-ID-1255", "260916");
    T = stitchCopySessions(T, [2 3]);      % a recording and a second ePsych file
    R = copySessions(T, DryRun=false);

  See also findCopySessions, copySessions, stitchEpsychSessions.
```

</details>

### copySessions

```matlab
[R, job] = copySessions(T, varargin)
```

Copy paired source sessions (recording folder + ePsych file) to local session folders.

Source: [pipeline/copySessions.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/copySessions.m)

<details><summary>Help text</summary>

```text
  R = copySessions(T) takes a findCopySessions table and, for each row
  it is allowed to copy, copies the recording folder's contents (all of
  it, whatever the format: an Intan folder, an Open Ephys session with its
  Record Nodes) and the ePsych .mat (original file name kept) into
    <DestRoot>/<Subject>/<recording folder name>/
  then verifies every file and writes session_manifest.json there. The
  source is only ever read: nothing in the source tree is modified, renamed,
  moved or deleted, and no file already in a destination is overwritten
  unless it is a partial or mismatched copy of its own source (see IfExists).

  THE DEFAULT IS A DRY RUN: pass DryRun=false to copy.

  Which rows are copied
    paired                     always
    stitched                   always (see stitchCopySessions and below)
    recording_only / epsych_only   only with IncludeUnpaired=true (an
                               ePsych-only row goes to
                               <DestRoot>/<Subject>/<file name without .mat>)
    ambiguous                  never
  Pass only the rows you want (e.g. T(sel, :)).

  Stitched rows. The recording folder is copied as usual, but the row's ePsych
  files (StitchFiles) are not: they are joined, in chronological order,
  into one Epsych2 session written as <earliest file name>_stitched.mat
  (stitchEpsychSessions), so the session folder holds a single behavior
  file, as for a paired row. Planning (a dry run too) stitches the files in
  memory, so files that cannot be stitched fail the row before anything is
  copied. The file is checked right after it is
  written: it must list the same source file names and sizes and hold as
  many trials as they do; with Verify="hash" its Data and Info must also
  equal a fresh stitch of the sources, and the SHA-256 of each source and
  of the file are recorded. A stitched file that is already there and passes
  those checks is left as it is rather than written again.

  The copy engine. The copying and the checksumming do not run in MATLAB.
  copySessions plans the batch, writes it as a job file and launches
  copy_engine.ps1 (Windows PowerShell, detached), which runs robocopy once
  per source folder rather than once per file:
    robocopy <src> <dest> [files] /E /Z /MT:8 /R:3 /W:5 /NP /LOG+:<log>
  Never /MIR, /MOV or /PURGE, so a file in the destination that is not in
  the source is left alone; /E keeps empty source subfolders; /Z resumes a
  partially transferred file; robocopy skips a file that is already there
  with the same size and timestamp. Exit codes 0-7 are success, 8 and above
  failure. The robocopy log is session_copy_robocopy.log in the destination.
  Because the whole folder is handed to robocopy, a file that appears in the
  source between planning and copying is copied but is not verified or
  listed in the manifest.

  Background. Copying blocks by default. With Background=true the call
  returns as soon as the engine is launched, with the rows it is copying
  marked "copying" and JOB describing the batch; pass JOB back to advance it:

    [R, job] = copySessions(T, DryRun=false, Background=true);
    while ~job.Done
        [R, job] = copySessions(job);       % poll: reports progress, no waiting
    end

  A background job survives this MATLAB session: the engine keeps copying if
  MATLAB closes, and the partial copy can be completed later (IfExists
  "resume"). copySessions(job, ...) takes no options: they were fixed when
  the job was made. Cancel a background job with copySessions(job) after
  its CancelFcn starts returning true, or by creating job.CancelFile.

  Destination checks. A destination folder that exists and is not empty is
  compared with the source by size and modified time (a checksum is never
  read at planning time): a file is complete when it has its source's size
  and time, to 2 s. The size alone cannot tell: robocopy gives a file its
  full size as soon as it starts it and the source's time only once it has
  finished it, so a copy stopped part way has the right size. When every
  source file is there, complete, and a stitched row's file passes the
  checks above, the row is "already_present" and left untouched. Otherwise
  IfExists decides what happens to the files that are missing or differ:
    "resume" (default)  complete the copy: robocopy copies the missing files
                        and finishes or replaces the ones whose size or time
                        differs, and everything already complete is left
                        untouched. The row reports "copied" with how many
                        files it already held. Files in the destination that
                        are not in the source are never touched or removed.
    "skip"              report "skipped" and write nothing
    "error"             report "failed" and write nothing
  There is no overwrite option: no destination file is replaced except one
  whose own source says it is incomplete or different. Before copying, the
  free space under DestRoot is checked against what the rows still need:
  the whole size of each file that is missing or not complete (robocopy may
  write it again from the start), nothing for a complete one. Too little
  space throws copySessions:InsufficientSpace before any file is written (a
  dry run reports it in the log and Message instead).

  One behavior file per session folder. Scan associates the one behavior
  file in a session folder with its recording, so a row whose destination
  already holds another one fails before anything is written, whatever
  IfExists says: an Epsych2 session at its top level, or a file named
  <subject>_yyMMddTHHmmss.mat or ..._stitched.mat, that the row does not
  write itself (say the session was copied earlier with its ePsych files
  stitched, and this row does not stitch them, or the other way round).
  Remove that file by hand to copy the row. A copy therefore never changes
  the pairing a session folder was copied with while the other pairing's
  behavior file is there.

  Sessions that are still changing. With MinQuietTime, a row whose source
  changed more recently than that (any file or folder of the
  recording, or its ePsych file) is "skipped": it may still be being
  recorded, or synced to the source, and a later copy takes it. A row
  whose session folder another batch is writing at that moment (a copy
  running in this MATLAB, in another one, or a scheduled copy) is "skipped"
  too, so two copies never write one folder at once. Batches in flight
  keep a job folder under %LOCALAPPDATA%\ephys_analysis\copy_jobs, which
  is how they see each other.

  Verification. Once the engine has copied a session, MATLAB checks every
  file itself: the destination file must have the source's size and
  modified time (to 2 s), and the source must not have changed size since
  it was listed. With Verify="hash" the engine is then run a second time to
  take the SHA-256 of every source and destination file, which reads each
  of them once more, and the two must match. Every file of a session is
  copied before any of them is checked, so a session that fails
  verification keeps its whole partial copy and is marked "failed"; the
  manifest records the sizes and checksums seen. A session found complete
  whose session_manifest.json records a finished copy with matching
  checksums of every file (and the sizes they have now) is "already_present"
  with Verify="hash" too: its files are not read again.

  Each row is handled on its own so one failure does not stop the batch.

  Options
    DestRoot         (default "D:/EPHYS")
    DryRun           (default true) report what would happen, write nothing
    IfExists         "resume" (default) | "skip" | "error"
    IncludeUnpaired  (default false)
    Verify           "size" (default) | "hash" (SHA-256 checksum of each file)
    MinQuietTime     duration (default 0: off). Skip a row whose source
                     changed less than this long ago (see above)
    Background       (default false) return as soon as the engine is launched
    ProgressFcn      @(fraction, message, info), called as the engine reports
                     its progress. INFO says what the fraction is made of, so
                     a caller can show it as more than a percentage: Phase
                     ("copying" | "verifying" | "stitching" | "done"), Session
                     (the row of R being worked on, 0 for none), Sessions
                     ([done total]) and Bytes ([done total] of the batch, each
                     file counted once)
    LogFcn           @(message) (default: print it)
    CancelFcn        @() logical, polled while copying; true stops the batch
                     (a session being copied keeps what it has and is marked
                     "canceled", the rest "canceled")
    BeforeVerifyFcn  @(destFile), called for each copied file after its
                     session is copied and before it is verified (for tests)

  R is T with DestDir recomputed from DestRoot and these columns added:
    CopyStatus    "planned" (dry run) | "copying" (in flight) | "copied" |
                  "already_present" | "skipped" | "failed" | "canceled"
    Message       what happened, or why not
    NumFiles      files the session folder receives (a stitched row's
                  ePsych files count as its one stitched file)
    TotalBytes    the size of their sources
    ManifestFile  session_manifest.json written ("" when none)

  JOB describes a batch in flight: Done, State, CancelFile, Result (R) and
  the plan the engine was given. It is only useful for Background=true.

  session_manifest.json holds the source and destination paths, the
  session times, DeltaT, the pairing status, the reader of the recording
  (the table's Reader column), every file's size (and
  hashes when computed), for a stitched row the stitched file and each
  source ePsych file (epsych.stitch), the copy start / finish times, host
  name, user name, this function's version and the git commit of this
  code when git can tell. It is written in the session folder of every row
  copied, or found already present (not by a dry run). A manifest recording
  a finished copy (copy.status "copied" or "already_present") is left as it
  is while the batch finds the session complete and takes no checksums; one
  left by a canceled or failed copy is replaced.

  Examples
    T = findCopySessions("SUBJ-ID-1255", "260916");
    R = copySessions(T);                                    % dry run
    R = copySessions(T, DryRun=false, Verify="hash");       % copy
    R = copySessions(T(3, :), DryRun=false, IncludeUnpaired=true);
    R = copySessions(stitchCopySessions(T, [1 2]), DryRun=false);

  See also findCopySessions, stitchCopySessions, stitchEpsychSessions,
  CopySchedule, copy_engine.ps1.
```

</details>

### planLocalCleanup

```matlab
T = planLocalCleanup(datasets, opts)
```

List the local files of datasets and which of them a clean up would remove.

Source: [pipeline/planLocalCleanup.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/planLocalCleanup.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `datasets` | `EphysDataset` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Remove` | `(1,:) string` | `["raw" "sorter_copy" "bin" "envelope"]` | `mustBeMember(opts.Remove, ["raw" "sorter_copy" "bin" "envelope"           "sorting" "signals" "spikes" "behavior" "artifacts" "export"])` |
| `SearchDirs` | `(1,:) string` | `string.empty(1, 0)` |  |

<details><summary>Help text</summary>

```text
  T = planLocalCleanup(DATASETS) looks at every file in each dataset's
  recording folder, output folder and sorted-output folder and returns one
  row per file saying whether runLocalCleanup would remove it or keep it,
  and why. Nothing is changed on disk: this is the preview.

  What can be removed (Remove option; the first four by default)
  To free space, keeping every output:
    "raw"          the raw recording files that the Copy tab copied into the
                   session folder (the recording files listed in its
                   session_manifest.json). A file is removed only when its
                   source, as recorded in that manifest, still exists and has
                   the same size as the local file, so the recording can be
                   copied back. A recording that was not copied by the Copy
                   tab has no known source and is always kept. An Open
                   Ephys recording that is one dataset of several in its
                   session (a part folder) shares the session's files:
                   they are not listed with it and never removed.
    "sorter_copy"  Kilosort4's filtered copy of the recording (temp_wh.dat)
                   under the dataset's kilosort4 folder or its
                   sorted-output folder. The sorted units do not need it;
                   phy's trace view does.
    "bin"          the .bin toBin writes (the dataset's BinFile: <Name>.bin,
                   or <Name>_ks4.bin when the recording's own data file is
                   <Name>.bin; in the Sorting.BinDir folder when there is
                   one, else the output folder) and its .json sidecar: the
                   flat binary Kilosort4 sorts (never a raw recording file).
                   As above, only phy's trace view needs it.
    "envelope"     the Visualize tab's min / max envelopes of the signals it
                   has shown (EphysTraceEnvelope): <Name>_envelope_<what>.dat
                   in the output folder, the only place they are written;
                   the Artifacts tab's strip writes the recording's too,
                   and <Name>_envelope_components.dat (where the ICA
                   components are active).
                   Display caches: the tab builds one again when it next
                   shows the signal. A build writes <file>.<token>.partial
                   first; one an hour old (a build MATLAB left, as the next
                   build counts it) goes with them, a newer one may be
                   being written, here or in another MATLAB, and is kept.
  Everything one preprocessing step wrote (the step names of
  EphysPipelineConfig.StepNames), to run the step again or drop it:
    "sorting"      the dataset's sort run folders: kilosort4 (kilosortDir)
                   and si_<sorter> of each SpikeInterface sorter it was
                   sorted with (sortRunDir), holding the sorted units with
                   their phy curation and unit notes, the run files and
                   logs, Kilosort4's copy of the recording; and the
                   .bin + .json of toBin. A sorted-output folder associated
                   by hand (SortingDir, outside those) was not written by
                   the step and is kept.
    "signals"      the derived-signal .mat files (toMat)
    "spikes"       the spikes .mat (spikesToMat)
    "behavior"     <Name>_behavior.mat (behaviorToMat) and the digital
                   events cache <Name>_events.mat (trial pairing)
    "artifacts"    the artifact-interval cache <Name>_artifacts.json
    "export"       the NWB file (<Name>.nwb) and its nwbinspector report
                   (<Name>_nwbinspector.json)
  A .mat output is recognized by the variables it holds (an .nwb by its
  notes; DatasetOutputs),
  so outputs with configured suffixes are found too, else by its default
  name (<Name>_extract*, <Name>_spikes*, ...). Unfinished outputs that a
  failed write left (~<name>.partial.mat) go with their step. The probe
  step writes no file, and what the dataset manifest records (probe,
  exclusions, trial pairing, a hand-picked sorted-output folder) stays.
  Files another recording wrote are always kept: a .mat whose provenance
  names another dataset or recording folder (DatasetOutputs.Foreign), and
  the .bin and kilosort4 folder when the .bin's sidecar names another
  recording folder (two recordings with the same name share
  <OutputRoot>/<Name>).

  Everything else is kept: the outputs of the steps not selected, the
  dataset and copy manifests, the clean-up record, the Epsych2 session
  file and any other file. Removing the raw recording means the pipeline
  can no longer read the dataset (Signals, Sorting, Spikes, Visualize,
  Scan) until it is copied back; the outputs already written are
  unaffected.

  Options
    Remove      (1,:) string, a subset of ["raw" "sorter_copy" "bin"
                "envelope" "sorting" "signals" "spikes" "behavior"
                "artifacts" "export"] (default ["raw" "sorter_copy" "bin"
                "envelope"]). Files of the other kinds are kept.
    SearchDirs  (1,:) string, more folders holding step outputs (the
                config's Signals / Spikes / Export OutputDir). The
                datasets' outputs found there are listed too; their other
                files are not.

  T has one row per file:
    Dataset    dataset Name
    Folder     the dataset's recording folder (where the clean-up record goes)
    Action     "remove" | "keep"
    Category   "raw" | "sorter_copy" | "bin" | "envelope" | "epsych" |
               "copy_record" | "manifest" | "sorting" | "output" | "other"
    Step       the preprocessing step that wrote the file ("" for none)
    What       what the file is, in words
    File       full path
    Bytes      its size now
    Source     for a raw file copied by the Copy tab, its source ("" otherwise)
    Reason     why it is removed or kept
    Root       the folder the file lies under: the dataset's recording,
               output or .bin folder, or the search folder it was found in.
               runLocalCleanup moves a file to <Destination>/<Key>/<its path
               below Root> and removes the folders it empties below Root.
    Key        the dataset's DatasetKey (its folder below the project
               root), else its Name

  See also runLocalCleanup, copySessions, EphysDataset, DatasetOutputs.
```

</details>

### cleanupMoveTargets

```matlab
M = cleanupMoveTargets(T, destination, opts)
```

Where a clean up's move puts each Remove file, what is already there, and what then happens.

Source: [pipeline/cleanupMoveTargets.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/cleanupMoveTargets.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `T` | `table` | *(required)* |  |
| `destination` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `IfExists` | `(1,1) string` | `"skip"` | `mustBeMember(opts.IfExists, ["skip" "overwrite" "version"])` |
| `Checked` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  M = cleanupMoveTargets(T, DESTINATION) takes a planLocalCleanup table and
  says, for each of its rows whose Action is "remove", where
  runLocalCleanup(T, Method="move", Destination=DESTINATION) puts the file:
  <DESTINATION>/<Key>/<its path below Root>. Each place is checked: one
  already holding a file or a folder is taken. Nothing is changed on disk;
  this is the move's preview, and runLocalCleanup calls it again at the
  start of the move. Only the dataset folders <DESTINATION>/<Key> that
  exist are listed (one listing each).

  M = cleanupMoveTargets(T, DESTINATION, IfExists=HOW) says what the move
  does with a file whose place is taken (default "skip"):
    "skip"       the file is not moved: it stays where it is, and the one
                 in the folder is left as it is
    "overwrite"  the file replaces the one in the folder
    "version"    every Remove file of that dataset goes to a new version
                 folder instead, <DESTINATION>/<Key>_v<n> with n the first
                 of 2, 3, ... that is not taken, so that a set of files
                 (a sort run folder, say) stays whole; nothing in the
                 folder is touched
  A folder at a file's place is never replaced, so with "overwrite" that
  file is skipped. Of two Remove files with the same place only the first
  goes; the other is skipped.

  M = cleanupMoveTargets(T, DESTINATION, IfExists=HOW, Checked=M0) reuses
  the look at the folder in M0, an earlier result for the same plan and
  DESTINATION, and only decides again what happens, after HOW or the rows
  marked "remove" changed (rows M0 looked at may since be "keep"; a row
  it did not look at is an error). Nothing is read from disk.

  M has one row per row of T:
    Target      the file's place in the folder ("" for a row not looked at)
    Taken       what is already at Target: "" (nothing), "file" or "folder"
    TakenBytes  the size of the file there (NaN otherwise)
    TakenDate   when it was last changed (NaT otherwise)
    Version     the dataset's first free version folder, <DESTINATION>/<Key>_v<n>;
                looked for only when a file of the dataset has its place
                taken ("" otherwise)
    To          where the move puts the file: Target, the same path in the
                version folder, or "" when the file is not moved (and for
                a row that is not "remove")
    Note        why a Remove file is not moved ("" when it is)

  See also runLocalCleanup, planLocalCleanup.
```

</details>

### runLocalCleanup

```matlab
R = runLocalCleanup(T, opts)
```

Remove the files a planLocalCleanup plan marks "remove": delete, recycle or move them.

Source: [pipeline/runLocalCleanup.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/runLocalCleanup.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `T` | `table` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Method` | `(1,1) string` | `"delete"` | `mustBeMember(opts.Method, ["delete" "recycle" "move"])` |
| `Destination` | `(1,1) string` | `""` |  |
| `IfExists` | `(1,1) string` | `"skip"` | `mustBeMember(opts.IfExists, ["skip" "overwrite" "version"])` |
| `LogFcn` |  | `[]` |  |
| `ProgressFcn` |  | `[]` |  |
| `CancelFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  R = runLocalCleanup(T) takes the table from planLocalCleanup and deletes
  each row whose Action is "remove". Rows marked "keep" are never touched.
  R = runLocalCleanup(T, Method="recycle") sends them to the Recycle Bin
  instead, and R = runLocalCleanup(T, Method="move", Destination=D) moves
  them into folder D.

  Methods
    "delete"   delete for good (the default): the space is free at once.
    "recycle"  send to the Recycle Bin of the file's drive (Windows only),
               from where each file can be restored; the space is freed
               only when the bin is emptied. Windows keeps a file there
               only on a local fixed drive whose bin is not set to remove
               files at once, and only when the file fits the bin's
               Maximum size (the bin's Properties); otherwise it would
               delete the file for good without asking, so such a file is
               skipped instead. Afterwards each file is looked up in the
               bin, and one not found there is reported.
    "move"     move to Destination (created if missing), each file to
               <Destination>/<Key>/<its path below Root> (see
               planLocalCleanup), so every dataset keeps its layout. What
               happens to a file whose place is taken is IfExists'
               choice, decided by cleanupMoveTargets (the move's preview)
               when the move starts. Between drives a file is copied, the
               copy's size checked, and only then the local file deleted.
               A file it replaces is first renamed aside, and deleted only
               once the new one is in place (put back if the move fails).
               Destination may not be inside a dataset's folders, where
               the next preview would list the files again.

  Each file is checked again just before it is removed, because the plan
  may be old: it must still have the size the plan saw, and a raw file's
  source must still exist with that size. A file that fails a check is
  "skipped" and left in place.

  Folders that the removal leaves empty are removed too, up to (not
  including) each file's Root, so removing the Sorting step's output
  leaves no kilosort4 folder behind.

  Each dataset that had files removed gets <Folder>/<Name>_cleanup.json,
  a record of what was removed, how, and where it went (a later clean up
  appends a run to it). With the lab database on, each removed file a
  record of its dataset names is noted for it: deleted (or recycled) as
  deleted, moved as moved to its new place (LabCapture.cleanedUp).

  Options
    Method       "delete" | "recycle" | "move" (default "delete")
    Destination  the folder for Method "move" (a full path)
    IfExists     for Method "move", a file already at a file's place:
                 "skip" (the default: the file stays, the one there is
                 left as it is), "overwrite" (the file replaces it; a
                 folder is never replaced) or "version" (every file of
                 that dataset goes to a new folder <Key>_v2, _v3, ...
                 instead). See cleanupMoveTargets.
    LogFcn       @(message) called once per file handled (default: none)
    ProgressFcn  @(evt) called before each file, evt = struct(index,
                 count, bytesDone, bytesTotal, file) (default: none)
    CancelFcn    @() returning true to stop: the files not handled yet are
                 "skipped" (default: none)

  R holds the "remove" rows of T plus
    Status   "removed" | "skipped" | "failed"
    Message  why a file was skipped or failed; for a removed file, a note
             ("" when it went as asked)
    To       where the file went: its new path (move), "Recycle Bin"
             (recycle, found there afterwards) or "" (deleted)
    Replaced true when the moved file replaced one already there
             (IfExists "overwrite")

  See also planLocalCleanup, cleanupMoveTargets.
```

</details>

### sortingSlot

```matlab
[free, device, nRunning, nFinished] = sortingSlot(runs, maxRunning, devices)
```

Whether another Kilosort4 run may start now, and on which device.

Source: [pipeline/sortingSlot.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/sortingSlot.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `runs` |  | *(required)* |  |
| `maxRunning` | `(1,1) double` | *(required)* | `mustBePositive` |
| `devices` | `string` | `strings(1, 0)` |  |

<details><summary>Help text</summary>

```text
  [FREE, DEVICE] = sortingSlot(RUNS, MAXRUNNING, DEVICES) checks the
  background runs RUNS with EphysDataset.sortRunState. RUNS is a struct
  array with statusFile and device fields ([] for none), such as
  EphysPipeline.LaunchedRuns or the results of
  EphysDataset.launchSorting. FREE is true when fewer than MAXRUNNING of
  them are still running. DEVICE is the torch device of DEVICES (a string
  array such as ["cuda:0" "cuda:1"]) that the fewest running runs use,
  the first one on a tie, so the runs spread over the GPUs; "" when
  DEVICES is empty.

  [FREE, DEVICE, NRUNNING, NFINISHED] also returns how many of RUNS are
  running and how many have finished.

  A run is going when sortRunLive says so: a run whose launcher was
  killed (no exit marker, no status) no longer holds a slot once no
  process of it is left.

  It never waits: waitForSortingSlot waits on it, and the app's monitor
  calls it every tick to start queued runs.

  See also waitForSortingSlot, EphysDataset.launchSorting,
  EphysPipeline.runSorting.
```

</details>

### waitForSortingSlot

```matlab
device = waitForSortingSlot(runs, maxRunning, opts)
```

Wait until fewer than MAXRUNNING Kilosort4 runs are going.

Source: [pipeline/waitForSortingSlot.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/waitForSortingSlot.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `runs` |  | *(required)* |  |
| `maxRunning` | `(1,1) double` | *(required)* | `mustBePositive` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Devices` | `string` | `strings(1, 0)` |  |
| `Period` | `(1,1) double` | `2` | `mustBePositive` |
| `TickFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  DEVICE = waitForSortingSlot(RUNS, MAXRUNNING) checks the background
  runs RUNS (a struct array with statusFile and device fields, [] for
  none; see sortingSlot) and returns as soon as fewer than MAXRUNNING of
  them are still running, checking again every Period seconds until
  then. Put it between writing a run's files and starting the run to cap
  how many run at once:

    launched = [];
    for d = datasets
        res = d.runKilosort(Launch=false, ...);   % the .bin + run files
        device = waitForSortingSlot(launched, 2, Devices=["cuda:0" "cuda:1"]);
        res = d.launchSorting(res, Wait=false, Device=device);
        launched = [launched, res];
    end

  Options
    Devices  torch devices to share out (default none). DEVICE is the one
             the fewest running runs use once the slot is free, "" when
             there are none.
    Period   seconds between checks (default 2)
    TickFcn  called as TickFcn(nRunning, nFinished) before each wait
             (e.g. to report progress); an error from it (e.g. a cancel)
             ends the wait

  See also sortingSlot, EphysDataset.launchSorting,
  EphysDataset.sortRunState, EphysPipeline.runSorting.
```

</details>

### sortRunLive

```matlab
state = sortRunLive(statusFiles)
```

How each background sort run stands, a vanished process counted.

Source: [pipeline/sortRunLive.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/sortRunLive.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `statusFiles` | `string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  STATE = sortRunLive(STATUSFILES) is EphysDataset.sortRunState of each
  status file (a string array; STATE is a string array of the same size:
  "running", "done", "error" or "canceled"), with one addition: a run
  whose launcher was killed - the computer restarted, the window was
  closed - leaves no exit marker, so sortRunState reads "running" for
  ever. About every 30 seconds, for the runs still "running" 30 seconds
  after they were first seen here, one EphysDataset.sortRunProcesses
  search counts the processes of all of them. A run with none left gets
  its exit marker written (EphysDataset.SortExitMarker) and reads "error"
  (the process exited without writing its status), here and for every
  other reader of that status file.

  It is what sortingSlot (a slot a dead run holds is free), the output
  transfer's wait for a sort and EphysPipeline.activeRun ask.

  See also sortingSlot, EphysDataset.sortRunState, EphysDataset.sortRunProcesses.
```

</details>

### unitQualityMetrics

```matlab
[Q, S] = unitQualityMetrics(spikes, opts)
```

Quality metrics of sorted units, as SpikeInterface defines them.

Source: [pipeline/unitQualityMetrics.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/unitQualityMetrics.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `spikes` | `cell` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Fs` | `(1,1) double` | *(none: absent unless given)* | `mustBePositive` |
| `NumSamples` | `(1,1) double` | *(none: absent unless given)* | `mustBeNonnegative, mustBeInteger` |
| `FirstSample` | `(1,1) double` | `0` | `mustBeNonnegative, mustBeInteger` |
| `Amplitudes` | `cell` | `{}` |  |
| `PositionsY` | `cell` | `{}` |  |
| `PeakAmplitudeUV` | `double` | `[]` |  |
| `NoiseUV` | `double` | `[]` |  |
| `IsiThresholdMs` | `(1,1) double` | `1.5` | `mustBePositive` |
| `MinIsiMs` | `(1,1) double` | `0` | `mustBeNonnegative` |
| `PresenceBinS` | `(1,1) double` | `60` | `mustBePositive` |
| `AmplitudeBins` | `(1,1) double` | `500` | `mustBePositive, mustBeInteger` |
| `AmplitudeSmoothing` | `(1,1) double` | `3` | `mustBePositive` |
| `AmplitudeMinRatio` | `(1,1) double` | `5` | `mustBeNonnegative` |
| `DriftIntervalS` | `(1,1) double` | `60` | `mustBePositive` |
| `DriftMinSpikes` | `(1,1) double` | `100` | `mustBeNonnegative` |
| `DriftMinBins` | `(1,1) double` | `2` | `mustBeNonnegative` |
| `DriftMinValidFraction` | `(1,1) double` | `0.5` | `mustBeNonnegative` |

<details><summary>Help text</summary>

```text
  [Q, S] = unitQualityMetrics(SPIKES, Fs=, NumSamples=, Name=Value)
  computes per unit the metrics of SpikeInterface's quality-metrics
  module (spikeinterface.metrics.quality, version 0.105, default
  parameters), on one recording segment:

    firingRate          spikes / recording duration (Hz)
    isiViolationsRatio  the relative rate of a hypothetical contaminating
                        unit (Hill et al. 2011): V T / (2 N^2 (tr - tc)),
                        V the inter-spike intervals shorter than tr =
                        IsiThresholdMs, tc = MinIsiMs, N spikes, T the
                        duration
    isiViolationsCount  V
    presenceRatio       the fraction of the whole PresenceBinS bins of the
                        recording ([0 B), [B 2B), ... up to the last whole
                        bin; the rest is left out) in which the unit fired;
                        NaN for a recording shorter than one bin
    amplitudeCutoff     the fraction of spikes estimated to be missing below
                        the detection threshold, from the amplitude
                        histogram (AmplitudeBins bins from the smallest to
                        the largest amplitude, smoothed by a Gaussian of
                        AmplitudeSmoothing bins and truncated to whole
                        counts, as SpikeInterface's integer histogram is):
                        the counts above the amplitude where the histogram
                        last stands as high as at its lowest bin, over N
                        plus them; at most 0.5. Amplitudes with a negative
                        median are negated first. NaN with fewer than
                        AmplitudeMinRatio x AmplitudeBins spikes, or no
                        amplitudes
    snr                 PeakAmplitudeUV ./ NoiseUV (NaN where either is)
    driftPtp, driftStd, driftMad
                        the drift of the unit's depth: the median y of its
                        spikes in each whole DriftIntervalS interval with at
                        least DriftMinSpikes spikes, less the median over all
                        its spikes; their range, standard deviation (over N)
                        and median absolute deviation (um). NaN with fewer
                        than DriftMinBins intervals, when more than
                        DriftMinValidFraction of them lack the spikes, or
                        without positions

  SPIKES is {nUnits x 1} spike sample indices, 0-based as in
  spike_times.npy (units.samples of readPhyUnits), each sorted.

  Options
    Fs                  sample rate (Hz), required
    NumSamples          samples in the recording the units were sorted
                        from, required (the duration is NumSamples / Fs)
    FirstSample         0-based sample where that recording starts in the
                        spike times' clock (default 0): a sort of part of a
                        recording (Kilosort4's tmin) counts its spike times
                        from the recording's start, so they are shifted by
                        it first
    Amplitudes          {nUnits x 1} per-spike amplitudes, in spike order
                        (Kilosort's amplitudes.npy); {} = none
    PositionsY          {nUnits x 1} per-spike depth (um; the y column of
                        Kilosort's spike_positions.npy); {} = none
    PeakAmplitudeUV     [nUnits x 1] |extremum| of each unit's mean waveform
                        on its peak channel (uV); [] = none
    NoiseUV             [nUnits x 1] noise level on each unit's peak channel
                        (uV, MAD / 0.6745); [] = none
    IsiThresholdMs 1.5, MinIsiMs 0, PresenceBinS 60, AmplitudeBins 500,
    AmplitudeSmoothing 3, AmplitudeMinRatio 5, DriftIntervalS 60,
    DriftMinSpikes 100, DriftMinBins 2, DriftMinValidFraction 0.5

  Q is a table, one row per unit, with the columns above. S holds the
  settings used and their source.

  test_UnitQuality compares every metric with the values SpikeInterface
  itself gives (pipeline/testdata/unit_quality_golden.json, from
  tools/golden/unit_quality_golden.py).

  See also EphysDataset.unitQuality, unitQualityPass, EphysDataset.readPhyUnits.
```

</details>

### unitQualityCriteria

```matlab
c = unitQualityCriteria()
```

Default good-unit criteria on the quality metrics (unitQualityPass).

Source: [pipeline/unitQualityCriteria.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/unitQualityCriteria.m)

<details><summary>Help text</summary>

```text
  C = unitQualityCriteria() returns the thresholds unitQualityPass applies,
  one field per metric of unitQualityMetrics; NaN leaves a metric out:
    isiViolationsRatioMax  0.5   pass when isiViolationsRatio < 0.5
    presenceRatioMin       0.9   pass when presenceRatio > 0.9
    amplitudeCutoffMax     0.1   pass when amplitudeCutoff < 0.1
    snrMin                 NaN
    driftPtpMax            NaN   (um)
    firingRateMin          NaN   (Hz)
    unknown                "pass": a metric that could not be computed
                           (NaN: e.g. the amplitude cutoff of a unit with
                           fewer than 2500 spikes) does not fail a unit;
                           "fail" makes it fail
  The three thresholds set are the Allen Institute's for its Visual
  Coding Neuropixels units (isi_violations < 0.5, amplitude_cutoff < 0.1,
  presence_ratio > 0.9), with the strict inequalities used there. The
  pipeline config keeps its copy in Sorting.Quality (the Review tab and the
  QC report), the analysis config in UnitSelection.quality (selectUnits).

  See also unitQualityPass, unitQualityMetrics.
```

</details>

### unitQualityPass

```matlab
[pass, why, unknown] = unitQualityPass(Q, criteria)
```

Which units meet the good-unit criteria on their quality metrics.

Source: [pipeline/unitQualityPass.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/unitQualityPass.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `Q` |  | *(required)* |  |
| `criteria` | `(1,1) struct` | `unitQualityCriteria()` |  |

<details><summary>Help text</summary>

```text
  [PASS, WHY, UNKNOWN] = unitQualityPass(Q, CRITERIA) judges each unit of
  Q - a units struct with the metric fields (EphysDataset.unitQuality,
  readSortedUnits(Quality=true)), a unitTable, or the table unitQuality
  returns - against CRITERIA (default unitQualityCriteria()):
    PASS     [nUnits x 1] logical
    WHY      [nUnits x 1] string: the criteria the unit fails, e.g.
             "isiViolationsRatio 1.09 >= 0.5; presenceRatio 0.67 <= 0.9"
             ("" when it passes)
    UNKNOWN  [nUnits x 1] string: the criteria that could not be judged
             because the metric is NaN (they pass or fail as
             CRITERIA.unknown says)
  A criterion whose threshold is NaN is not applied; a metric missing
  from Q entirely is unknown for every unit.

  See also unitQualityCriteria, unitQualityMetrics, EphysDataset.unitQuality.
```

</details>

### writeUnitQualityReport

```matlab
file = writeUnitQualityReport(units, file, opts)
```

One HTML page of a sort's unit quality: summary, histograms, table, waveforms.

Source: [pipeline/writeUnitQualityReport.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/writeUnitQualityReport.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `units` | `(1,1) struct` | *(required)* |  |
| `file` | `(1,1) string` | `""` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Criteria` | `(1,1) struct` | `unitQualityCriteria()` |  |
| `Title` | `(1,1) string` | `""` |  |
| `WaveformSpikes` | `(1,1) double` | `100` | `mustBeNonnegative, mustBeInteger` |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  FILE = writeUnitQualityReport(UNITS, FILE) writes a self-contained HTML
  page (one file, no external files) for units that carry quality
  metrics (EphysDataset.unitQuality, readSortedUnits(Quality=true)):
    - the sort: results folder, recording length and where it came from,
      units per class, units meeting the criteria
    - the criteria applied (unitQualityPass) and the metric definitions
    - one histogram per metric (inline SVG) with its threshold
    - one row per unit: label, class, group, channel, spikes, the
      metrics, pass / fail, the criteria it fails and those unknown;
      failed metrics are marked, unknown ones grayed. The units labeled
      good come first (those meeting the criteria first among them),
      then the rest the same way, each in unit order. A header click
      sorts the table by that column (again: reversed, a third time: back
      to this order), by the page's one inline script; a good unit's
      label links to its waveform
    - each good unit's mean waveform on its peak channel (inline SVG):
      the mean and SD of up to WaveformSpikes of its spikes, cut from the
      data the sort read and prepared as Kilosort4 saw it
      (EphysDataset.readPhyWaveforms); its template (templateWaveform)
      when they cannot be read (the .bin is gone), and the page says why
    - the code version that wrote the page (ephysProvenance)
  FILE "" writes <resultsDir>/quality_report.html.

  Options
    Criteria        unitQualityPass criteria (default unitQualityCriteria())
    Title           page title (default "Unit quality: <resultsDir's folder>")
    WaveformSpikes  spikes per good unit to average, picked at random (the
                    same ones each time) (default 100; 0 = the templates,
                    no spikes read)
    ProgressFcn     ProgressFcn(done, total, message) before each good
                    unit's waveform is read ("Mean waveform of unit 12
                    (3/40)"), the slow part (default [] = none)

  See also EphysDataset.unitQuality, unitQualityPass, unitQualityMetrics,
  EphysDataset.readPhyWaveforms.
```

</details>

### sortSweep

```matlab
R = sortSweep(ds, variants, opts)
```

Sort one dataset with several Kilosort4 settings, and compare the sorts' unit quality.

Source: [pipeline/sortSweep.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/sortSweep.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `ds` | `(1,1) EphysDataset` | *(required)* |  |
| `variants` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Criteria` | `(1,1) struct` | `unitQualityCriteria()` |  |
| `DryRun` | `(1,1) logical` | `false` |  |
| `ReportFile` | `(1,1) string` | `""` |  |
| `ProbeFile` | `(1,1) string` | `""` |  |
| `PythonExe` | `(1,1) string` | `""` |  |
| `CondaEnv` | `(1,1) string` | `""` |  |
| `Device` | `(1,1) string` | `""` |  |
| `ArtifactIntervals` | `double` | `NaN` |  |

<details><summary>Help text</summary>

```text
  R = sortSweep(DS, VARIANTS) sorts dataset DS once per variant, each into
  a results folder of its own, <outputFolder>/kilosort4_sweep/<name>, one
  after the other and to the end (runKilosort, Wait=true): the first
  writes the .bin, the others sort that same .bin (BinFile), so every
  variant sorts identical data. The dataset's own sort (kilosort4/) is not
  touched. VARIANTS is a struct array with fields
    name      a label, also the folder name (letters, digits, - and _)
    settings  runKilosort ExtraSettings: the Kilosort4 parameters this
              variant sets, e.g. struct('Th_universal', 8)
  R = sortSweep(DS, FOLDERS) compares sorts that exist (a string array of
  results folders, named after their folders) without sorting.

  Each sort's units (all clusters, noise included) then get their quality
  metrics (EphysDataset.unitQuality) and are judged by the criteria
  (unitQualityPass); each sort folder gets its QC page
  (writeUnitQualityReport, quality_report.html).

  R fields
    summary   table, one row per variant: name, folder, status, units,
              su, mua, noise (by class), meeting (the units meeting the
              criteria), suMeeting, muaMeeting, and the medians over the
              units that are not noise of firingRate, isiViolationsRatio,
              presenceRatio, amplitudeCutoff and snr
    units     every sort's unitTable, with columns variant and qualityPass,
              qualityFails
    runs      runKilosort's result per variant ([] when comparing folders)
    criteria  the criteria applied

  Options
    Criteria    unitQualityPass criteria (default unitQualityCriteria())
    DryRun      false: true writes each variant's settings.json and
                run_ks4.py (runKilosort DryRun, into <folder>/dryrun) and
                sorts and compares nothing
    ReportFile  "": an HTML page comparing the variants (the summary, and
                a link to each sort's QC page)
    ProbeFile, PythonExe, CondaEnv, Device, ArtifactIntervals
                passed to runKilosort

  See also EphysDataset.runKilosort, EphysDataset.unitQuality,
  unitQualityPass, writeUnitQualityReport.
```

</details>

### unitTable

```matlab
T = unitTable(units, opts)
```

One row per sorted unit: label, recording, location and notes.

Source: [pipeline/unitTable.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/unitTable.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `units` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Times` | `(1,1) logical` | `true` |  |
| `RefreshNotes` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  T = unitTable(UNITS) turns sorted units into a table to filter, sort and
  join across recordings:
    T = unitTable({dsA.readSortedUnits(), dsB.readSortedUnits()});
    su = T(T.class == "su" & T.subject == "1255", :);
    deep = T(T.shank == 2 & T.y > 400, :);
  UNITS is a units struct (EphysDataset.readSortedUnits / readPhyUnits), a
  struct or cell array of them, or .mat file path(s) holding a "units"
  variable. Entries without sorted units
  (units = []) are skipped.

  Columns
    label           "su042_1255_260908T1039": class, unit id, subject,
                    recording start (yyMMdd T HHmm)
    class           "su" | "mua" | "noise" | "uns" | "other"
    subject, recordingStart, datasetKey   the recording the unit came from
    unitId          cluster id in the sort (spike_clusters.npy)
    group           phy / Kilosort label ("good", "mua", ...)
    channel         peak recording channel (1-based)
    channelName     its native name, e.g. "A-012"
    channelNumber   its hardware number (A-012 -> 12); the probe chanMap
                    value is channel - 1
    ksChannel       peak channel among the sorted channels
    shank
    peakX, peakY    site position of the peak channel (probe units, um)
    x, y            template center (amplitude-weighted site position)
    notes           cluster_notes.tsv text (see EphysDataset.writeUnitNotes)
    nSpikes, amplitude, contamPct
    firingRate, isiViolationsRatio, isiViolationsCount, presenceRatio,
    amplitudeCutoff, snr, driftPtp, driftStd, driftMad
                    quality metrics, when the units carry them
                    (readSortedUnits(Quality=true), EphysDataset.unitQuality;
                    unitQualityPass judges them); NaN otherwise
    curated, fs, resultsDir
    times           {spike times, s} (Times=true)

  Options
    Times         include the times column (default true)
    RefreshNotes  re-read notes from cluster_notes.tsv in each unit's
                  resultsDir when that folder is reachable, so notes typed
                  after a file was saved show up (default true)

  A unit is its datasetKey (resultsDir for units read without a dataset)
  plus unitId: the same unit twice throws unitTable:DuplicateUnit. Two
  units sharing a label (recordings of one subject starting in the same
  minute, or units read without a dataset) warn unitTable:DuplicateLabel.

  See also EphysDataset.readSortedUnits, EphysDataset.readPhyUnits,
  EphysDataset.writeUnitNotes, EphysProject.unitIdentities.
```

</details>

### parseNameTokens

```matlab
[values, names, ok, formats] = parseNameTokens(name, pattern)
```

Extract named tokens from a dataset / file name.

Source: [pipeline/parseNameTokens.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/parseNameTokens.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |
| `pattern` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  [VALUES, NAMES, OK, FORMATS] = parseNameTokens(NAME, PATTERN) matches the
  whole NAME (a file stem, no extension) against PATTERN and returns the
  token names (string row, in pattern order), their text VALUES (string
  row, "" when NAME does not match), whether it matched, and each token's
  datetime-style FORMATS (e.g. "yyMMdd"; "" for free-text and regex tokens).

  PATTERN is literal text with tokens in braces:
    {Token}            any text (as short as possible)
    {Token:yyMMdd}     a datetime-style format: runs of the letters
    {Token:yyyy-MM-dd} y M d H h m s, each matching that many digits,
                       optionally joined by separators (any characters
                       other than letters and digits, matched literally)
    {Token:regex}      any other format is used as a regular expression
    *                  any text that is not kept (e.g. a trailing suffix)
  Token names must be valid MATLAB identifiers and unique.

  Default (Project.NamePattern): "{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}"
  splits "SUBJ-ID-1245_260916_143015" into SubjectID = "SUBJ-ID-1245",
  Date = "260916", Time = "143015". A fixed prefix written as literal text,
  "SUBJ-ID-{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}", leaves SubjectID = "1245".
  Open Ephys session folders ("SUBJ-ID-1245_2026-09-16_14-30-15", with an
  optional appended text) match "{SubjectID}_{Date:yyyy-MM-dd}_{Time:HH-mm-ss}*".
  Unit labels use the SubjectID, Date and Time tokens (see
  EphysDataset.nameIdentity).

  NAMES = parseNameTokens("", PATTERN) just lists the tokens; an invalid
  pattern throws parseNameTokens:BadPattern.
```

</details>

### subjectAndDate

```matlab
[subject, date] = subjectAndDate(names, pattern, acq)
```

Subject ID and recording day of datasets, for the tables that list them.

Source: [pipeline/subjectAndDate.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/subjectAndDate.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `names` | `(:,1) string` | *(required)* |  |
| `pattern` | `(1,1) string` | *(required)* |  |
| `acq` | `(:,1) datetime` | `NaT(numel(names), 1)` |  |

<details><summary>Help text</summary>

```text
  [SUBJECT, DATE] = subjectAndDate(NAMES, PATTERN, ACQ) gives, for each
  dataset name in NAMES (a string column), the SubjectID token of PATTERN
  (a Project name pattern, see parseNameTokens) and the day it was
  recorded as "yyyy-MM-dd": from ACQ, the recording's own start (a
  datetime column, NaT = not known), else from the Date and Time tokens of
  the name (EphysDataset.nameIdentity). A name that does not match, or a
  pattern without those tokens, gives "". SubjectID needs no Date or Time
  token to be read.

  See also EphysDataset.nameIdentity, parseNameTokens.
```

</details>

### datasetFilter

```matlab
[keep, active] = datasetFilter(subject, tagSets, opts)
```

Which datasets pass a subject, tag and text filter.

Source: [pipeline/datasetFilter.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/datasetFilter.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `subject` | `(:,1) string` | *(required)* |  |
| `tagSets` | `cell` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Subjects` |  | `""` |  |
| `ExcludeSubjects` |  | `""` |  |
| `Tags` |  | `""` |  |
| `TagMode` | `(1,1) string` | `"any"` |  |
| `ExcludeTags` |  | `""` |  |
| `Search` |  | `""` |  |
| `Text` | `(:,1) string` | `string.empty(0, 1)` |  |

<details><summary>Help text</summary>

```text
  [KEEP, ACTIVE] = datasetFilter(SUBJECT, TAGSETS, Name=Value) returns, for
  each dataset, whether it passes every filter that is set. SUBJECT is a
  string column (one subject per dataset, "" when unknown) and TAGSETS a
  cell array of tag sets, one per dataset (each a cellstr, as TagSet keeps
  it; {} for none). KEEP is a logical column; ACTIVE is true when any
  filter is on (a caller shows "showing k of n" only then). Pure: no UI,
  no files.

  Each option takes a string array or one text of comma-separated values;
  blank values and "(any)" are ignored, so an option that holds only those
  is off. Options that are on are combined with AND.
    Subjects         keep the datasets whose subject is one of these. Case
                     is ignored; * and ? are wildcards, and a value must
                     match the whole subject.
    ExcludeSubjects  then drop the datasets whose subject is one of these
                     (the same matching).
    Tags             keep the datasets with these tags (TagSet.matches; a
                     value that is no valid tag matches nothing).
    TagMode          "any" (default): at least one of Tags; "all": every
                     one. Anything else errors TagSet:BadMode.
    ExcludeTags      drop the datasets that hold any of these tags. A
                     dataset with no tags is never dropped by it.
    Search           words separated by white space; each must appear,
                     ignoring case, in the dataset's Text.
    Text             the string column Search looks in (default SUBJECT);
                     a browser passes name, key, subject and tags joined.

  Errors: datasetFilter:BadSize when SUBJECT, TAGSETS and Text differ in
  length.

  Example:
    keep = datasetFilter(["M1"; "M2"; "F3"], {{'pilot'}, {}, {'draft'}}, ...
        Subjects="M*", ExcludeTags="pilot");   % [false; true; false]

  See also TagSet, subjectAndDate.
```

</details>

### intan2matlab

```matlab
[Y, events, info] = intan2matlab(RHDroot, options)
```

Read an Intan recording folder; optionally derive LFP, MUA, and/or spike-band signals.

Source: [pipeline/intan2matlab.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/intan2matlab.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `RHDroot` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `channelRemap` | `(1,:) double` | `[]` | `mustBeInteger,mustBePositive` |
| `badChannels` | `double` | `[]` |  |
| `keepAmpChannels` | `double` | `[]` | `mustBeInteger` |
| `dataTypeOut` | `(1,:) string` | `"LFP"` | can be one or more values "LFP","MUA","SPIKE","AUX" |
| `LFP_Fs` | `(1,1) double` | `1000` | `mustBePositive` |
| `LFP_bpLoHi` | `(1,2) double` | `[0 Inf]` | `mustBeNonnegative` 0 = no high-pass, Inf = no low-pass |
| `LFP_NotchHz` | `(1,:) double` | `[]` | `mustBePositive, mustBeFinite` [] = no notch |
| `LFP_NotchBW` | `(1,1) double` | `2` | `mustBePositive, mustBeFinite` |
| `MUA_Fs` | `(1,1) double` | `2000` | `mustBePositive` |
| `SPIKE_Fs` | `(1,1) double` | `inf` | `mustBePositive` inf = original |
| `MUA_IntegrationHz` | `(1,1) double` | `1000` | `mustBePositive` |
| `MUA_bpLoHi` | `(1,2) double` | `[300 5000]` | `mustBePositive` |
| `SPIKE_bpLoHi` | `(1,2) double` | `[300 5000]` | `mustBePositive` |
| `labelField` | `(1,1) string` | `"custom"` |  |
| `lineNames` | `(1,:) string` | `string.empty(1,0)` |  |
| `invertedLines` | `(1,:) string` | `string.empty(1,0)` |  |
| `ProbeFile` | `(1,1) string` | `""` |  |
| `artifactIntervals` | `(:,2) double` | `zeros(0, 2)` |  |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  [Y, EVENTS, INFO] = INTAN2MATLAB(RHDroot) reads the Intan recording in
  folder RHDroot, concatenates it in time, extracts digital line events,
  and returns the requested continuous signals and metadata.

  This function is a thin wrapper around EphysDataset:
      ds = EphysDataset(RHDroot, ProbeFile=options.ProbeFile);
      [Y, EVENTS, INFO] = ds.deriveSignals(options...);
  so reading, processing and file discovery are shared with the rest of the
  Intan pipeline, and every layout EphysDataset reads is supported:
  traditional *.rhd files (sorted chronologically by file timestamp),
  one-file-per-signal and one-file-per-channel.

  Outputs
  -------
  Y       struct
          Signal fields are filled only if requested via options.dataTypeOut
          (the others are single([])).

          Y.LFP   nSamplesLFP×nChan single
              LFP-band data obtained by resampling the amplifier data to
              options.LFP_Fs, then, only if requested, zero-phase
              Butterworth band-limiting (options.LFP_bpLoHi) and notch
              (options.LFP_NotchHz / LFP_NotchBW) filters designed and
              applied at LFP_Fs. With the default options no filtering
              beyond RESAMPLE's anti-aliasing is applied.

          Y.MUA   nSamplesMUA×nChan single
              Multiunit envelope derived from the amplifier data using a
              zero-phase 4th-order Butterworth bandpass defined by
              options.MUA_bpLoHi (Hz, designed and applied at origFs),
              followed by rectification (ABS), integration by a
              zero-phase 4th-order Butterworth low-pass at
              options.MUA_IntegrationHz (also at origFs), and resampling
              to the MUA sampling grid options.MUA_Fs (Lakatos et al.
              2005, J Neurophysiol 94:1904).

          Y.SPIKE nSamplesSPIKE×nChan single
              Spike-band signal obtained by optional resampling to
              options.SPIKE_Fs (or original sampling if SPIKE_Fs = inf),
              then zero-phase 4th-order Butterworth bandpass filtering
              using options.SPIKE_bpLoHi (Hz, designed at SPIKE_Fs, i.e. the
              rate of the data being filtered).

          The Butterworth filters run with FILTFILT in double precision,
          a block of channels at a time (see EphysDataset.deriveSignals).

  EVENTS  struct
          One field per digital input line. Field names are the custom or
          native digital input names (options.labelField), overridden by
          options.lineNames, made valid via MATLAB.LANG.MAKEVALIDNAME.
          Each field contains an N×2 array [t_on t_off] in seconds on the
          original amplifier time base (origFs).

  INFO    struct
          Metadata, including:
            • INFO.recordingFolder, INFO.filenames, INFO.recordingFormat
            • INFO.labels (amplifier channel labels from options.labelField)
            • INFO.origFs (amplifier sample rate)
            • Per-stream sample rate and sample count (row k of Y.<type>
              is at t = (k-1)/Fs seconds):
                - INFO.LFP.Fs,   INFO.LFP.bpLoHi, INFO.LFP.NotchHz,
                  INFO.LFP.NotchBW, INFO.LFP.filter (text description of
                  the LFP filters applied), INFO.LFP.nSamples
                - INFO.MUA.Fs,   INFO.MUA.IntegrationHz, INFO.MUA.bpLoHi, INFO.MUA.nSamples
                - INFO.SPIKE.Fs, INFO.SPIKE.nSamples
              Fs is the rate actually produced: the requested rate, unless
              the ratio to the recording rate needs RESAMPLE factors above
              2^18 (see EphysDataset.deriveSignals).
            • INFO.badChannels (columns and recording channels
              interpolated, method per channel and weights)
            • INFO.importOptions (the OPTIONS struct used, see
              EphysDataset.deriveSignals)

  Syntax
  ------
  [Y, EVENTS, INFO] = INTAN2MATLAB(RHDroot)
  [Y, EVENTS, INFO] = INTAN2MATLAB(RHDroot, options)

  Options (name-value via ARGUMENTS)
  -------------------------------
  options.dataTypeOut        string array   "LFP"
      Select which signals to compute/return. Any subset of:
      "LFP", "MUA", "SPIKE", "AUX" (the aux/accelerometer inputs in volts,
      when recorded; see EphysDataset.deriveSignals).

  options.keepAmpChannels    integer vector []
      Subset of amplifier channels to load/keep (1-based) prior to
      concatenation and all processing.

  options.channelRemap       integer vector []
      Optional final channel order (1-based) applied after processing.
      INFO.labels is reordered identically so labels stay matched to the
      columns of Y.

  options.badChannels        integer vector or scalar []
      1-based COLUMN indices (after keepAmpChannels, BEFORE channelRemap;
      column c is amplifier channel keepAmpChannels(c)) to replace in
      every signal by spatial interpolation. With options.ProbeFile each
      is the inverse-distance weighted mean of the 4 nearest good sites
      on its shank; without a probe (or for a channel with no good site
      on its shank) a warning is issued and it is interpolated across the
      neighboring columns with FILLMISSING(...,'makima',2).
      If a scalar negative value is provided, channels are auto-flagged as
      outliers by abs(zscore(rms(LFP))) > abs(value) (heuristic), computed
      on Y.LFP after any LFP filtering; this requires "LFP" in
      dataTypeOut. The channels actually interpolated are recorded in
      INFO.importOptions.badChannels and INFO.badChannels.

  options.ProbeFile          string         ""
      Kilosort4 probe .json (chanMap, xc, yc, kcoords) placing the
      channels, for the badChannels interpolation. "" = none.

  options.LFP_Fs             scalar Hz      1000
      Target LFP sampling rate for Y.LFP.

  options.LFP_bpLoHi         1×2 double Hz  [0 Inf]
      LFP band limits [low high]. low = 0 means no high-pass and
      high = Inf means no low-pass, so the default [0 Inf] applies no
      filter; [1 Inf] is a high-pass, [0 300] a low-pass and [1 300] a
      bandpass. Designed with BUTTER(4, ...) ('high' | 'low' | 'bandpass')
      at LFP_Fs, as second-order sections, and applied with FILTFILT (zero
      phase) after resampling. Every finite edge must be < LFP_Fs/2.
      As with any FILTFILT IIR filter, the start and end of the recording
      carry edge transients: for a 1 Hz high-pass, up to ~2 s at each
      end, longer for lower cut-offs. The interior is unaffected.

  options.LFP_NotchHz        double vector Hz  []
      Notch (band-stop) center frequencies, e.g. 60 or [60 120 180];
      [] = no notch. Each notch is BUTTER(2, [f-BW/2 f+BW/2], 'stop') at
      LFP_Fs applied with FILTFILT, and needs f-BW/2 > 0 and
      f+BW/2 < LFP_Fs/2.

  options.LFP_NotchBW        scalar Hz      2
      Width BW of each notch. The edges f ± BW/2 are the -3 dB points of
      the designed filter; FILTFILT applies it twice, so they are -6 dB
      in Y.LFP.

  options.MUA_Fs             scalar Hz      2000
      Target MUA sampling rate for Y.MUA.

  options.MUA_IntegrationHz  scalar Hz      1000
      Cutoff of the zero-phase low-pass that integrates the rectified
      MUA. Must be at most options.MUA_Fs/2 and below origFs/2.

  options.MUA_bpLoHi         1×2 double Hz  [300 5000]
      Bandpass edges [low high] for MUA extraction at origFs. Must satisfy
      low < high < origFs/2.

  options.SPIKE_Fs           scalar Hz      inf
      Target sampling rate for Y.SPIKE. Use inf to keep the original
      amplifier sampling (origFs).

  options.SPIKE_bpLoHi       1×2 double Hz  [300 5000]
      Bandpass edges [low high] for spike-band filtering. Must satisfy
      low < high < SPIKE_Fs/2.

  options.labelField         string         "custom"
      Intan channel name used to label amplifier and digital input lines:
      "custom" (custom_channel_name) or "native" (native_channel_name).

  options.lineNames          string list    []
      "native=name" digital-line names overriding labelField, e.g.
      "DIGITAL-IN-04=InTrial".

  options.invertedLines      string list    []
      Digital input lines with inverted TTL polarity (on while low). Their
      events are the low runs: onset = falling edge, offset = last low
      sample. Other lines keep the normal polarity (onset = rising edge).

  options.artifactIntervals  k×2 double s   zeros(0,2)
      Artifact periods [tStart tEnd) in seconds from the recording start,
      erased (a straight line across each, per channel) before any signal
      is derived; INFO.artifacts reports them (see
      EphysDataset.deriveSignals).

  options.ProgressFcn        function handle []
      Optional progress callback, called as
          ProgressFcn(nDone, nTotal, message)
      before each step (one step per file read, then one per processing
      stage) and once more as ProgressFcn(nTotal, nTotal, "Done") at the
      end. nDone is the number of steps already completed. The callback may
      throw an error to abort the import. When empty, progress is printed to
      the command window with PARFOR_PROGRESS. The handle (and ProbeFile)
      is not stored in INFO.importOptions.

  Notes
  -----
  • Traditional *.rhd data are read with READ_INTAN_RHD2000_FILE_MODIFIED;
    split layouts with EphysDataset's .dat readers (see EphysDataset.readData).
  • Digital events are the HIGH runs of each digital input line (the LOW
    runs for options.invertedLines): [t_on t_off] = the run's first and
    last row / origFs, in seconds.
  • Output signals are stored as SINGLE to reduce memory footprint.
  • No ICA denoising: a folder read here has the default ArtifactConfig
    (ICA off), so deriveSignals' icaSignals has nothing to apply. To
    take ICA components out, use an EphysDataset with ArtifactConfig.ICA
    and its ICARemove (EphysDataset.prepareICA), then deriveSignals or
    toMat.
  • Errors are raised with EphysDataset:deriveSignals:* identifiers.

  Requirements
  ------------
  Signal Processing Toolbox (BUTTER, FILTFILT, RESAMPLE); MAD (Statistics
  and Machine Learning Toolbox) for automatic bad-channel detection only.

  See also EPHYSDATASET, EphysDataset.deriveSignals, EphysDataset.toMat,
  READ_INTAN_RHD2000_FILE_MODIFIED, RESAMPLE, BUTTER, FILTFILT, FILLMISSING
```

</details>

### matrix2kilosort

```matlab
info = matrix2kilosort(X, binFile, options)
```

Write a continuous multichannel signal to a Kilosort4 .bin file.

Source: [pipeline/matrix2kilosort.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/matrix2kilosort.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `X` |  | *(required)* | `mustBeReal, mustBeNonempty` |
| `binFile` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `fs` | `(1,1) double` | `NaN` | positive Hz, or NaN if unspecified |
| `dtype` | `(1,1) string` | `"int16"` | `mustBeMember(options.dtype,           ["int16","uint16","int32","single","float32"])` |
| `scale` | `(1,1) double` | `1` | `mustBeFinite` |
| `offset` | `(1,1) double` | `0` | `mustBeFinite` |
| `channelsAreRows` | `(1,1) logical` | `false` |  |
| `channelOrder` | `(1,:) double` | `[]` | `mustBeInteger, mustBePositive` |
| `chunkSamples` | `double` | `[]` | `mustBeScalarOrEmpty, mustBeInteger, mustBePositive` |
| `writeMeta` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  INFO = MATRIX2KILOSORT(X, BINFILE) writes the continuous, multichannel
  matrix X to a flat binary file BINFILE in the layout expected by
  Kilosort4: int16 samples, little-endian, with no header, and with the
  channel index varying fastest on disk (i.e. for every time sample all
  channels are stored contiguously). This is the format Kilosort4 reads
  when its settings specify n_chan_bin = nChan and dtype = 'int16'.

  INFO = MATRIX2KILOSORT(X, BINFILE, OPTIONS) overrides the defaults below.

  Inputs
  ------
  X        [nSamples x nChan] real numeric array (single/double/integer).
           Time runs down the rows and channels across the columns, matching
           the orientation produced by INTAN2MATLAB (Y.SPIKE, Y.LFP, ...) and
           consumed by EXTRACT_TRIALS. Set options.channelsAreRows = true if
           your data is instead [nChan x nSamples].

  BINFILE  Output path (string/char). If no extension is given, ".bin" is
           appended. The parent folder must already exist.

  Output
  ------
  INFO     struct describing what was written, with fields:
             .filename   full path to the .bin file
             .dtype      on-disk class (e.g. 'int16')
             .nChan      number of channels written (n_chan_bin)
             .nSamples   number of time samples per channel
             .fs         sampling rate in Hz (NaN if not provided)
             .scale      scale factor applied before casting
             .offset     offset added after scaling
             .byteOrder  'little-endian'
             .nClipped   count of samples saturated to the integer range
             .nBytes     size of the written file in bytes
             .metaFile   path to the JSON sidecar (if options.writeMeta)

  Options (name-value via ARGUMENTS)
  ----------------------------------
  options.fs               scalar Hz        NaN
      Sampling rate, stored in the JSON sidecar and INFO for convenience.
      Set this to the value you will pass to Kilosort4 (settings['fs']).

  options.dtype            string           "int16"
      On-disk sample class. One of "int16" (Kilosort4 default), "uint16",
      "int32", or "single"/"float32". Integer classes round to nearest and
      saturate; saturated samples are counted in INFO.nClipped.

  options.scale            scalar           1
      Multiplier applied to the data before casting (data .* scale + offset).
      Use this to map your units into the integer range while preserving
      resolution. For Intan amplifier data already converted to microvolts
      (0.195 uV/bit), use scale = 1/0.195 (~5.1282) to restore the native
      int16 ADC resolution. The absolute scale does not affect sorting
      (Kilosort whitens), but it must keep samples within the dtype range.

  options.offset           scalar           0
      Constant added after scaling (data .* scale + offset). Typically 0 for
      int16; for uint16 you may want offset = 32768.

  options.channelsAreRows  logical          false
      Set true if X is [nChan x nSamples] instead of [nSamples x nChan].

  options.channelOrder     integer vector   []
      Optional 1-based channel ordering applied before writing, so the
      on-disk channel order matches your Kilosort probe/channel map. May
      select a subset and/or reorder; INFO.nChan reflects numel(channelOrder).

  options.chunkSamples     integer          [] (auto)
      Number of time samples written per fwrite call. Bounds peak memory for
      long recordings. When empty, a value targeting ~128 MB per chunk is
      chosen from nChan.

  options.writeMeta        logical          true
      Also write a JSON sidecar next to the .bin (same name, ".json") holding
      n_chan_bin, fs, dtype, n_samples and byte order for bookkeeping.
      Kilosort4 does not read this file; it is a record for you.

  Notes
  -----
  * Kilosort4 needs three things to load raw data: this binary file, the
    channel count (n_chan_bin = INFO.nChan), and the sampling rate (fs). It
    additionally needs a probe/channel-map file to actually run sorting. This
    function writes only the data file, as requested.
  * The file has no header. Total size = nChan * nSamples * bytesPerSample.
  * Bytes are written little-endian to match Kilosort/NumPy on typical x86
    platforms, regardless of the host machine's native byte order.

  Example
  -------
    % Y.SPIKE is [nSamples x nChan] single, in microvolts, at info.origFs
    [Y,~,I] = intan2matlab(rhdFolder, dataTypeOut="SPIKE");
    ks = matrix2kilosort(Y.SPIKE, "recording.bin", ...
                         fs=I.SPIKE.Fs, scale=1/0.195);
    % In Kilosort4: settings = {'n_chan_bin': ks.nChan, 'fs': ks.fs}

  See also INTAN2MATLAB, EXTRACT_TRIALS, FWRITE, FOPEN, CAST
```

</details>

### extract_trials

```matlab
[R, T, trl] = extract_trials(signal, onsets, Fs, twin, opts)
```

Epoch a multichannel signal around event onsets.

Source: [pipeline/extract_trials.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/extract_trials.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `signal` |  | *(required)* | `mustBeReal, mustBeFinite` |
| `onsets` | `double` | *(required)* | `mustBeFinite` |
| `Fs` | `(1,1) double` | `1` | `mustBePositive,mustBeFinite` |
| `twin` | `(1,2) double` | `[-0.2 0.5]` | `mustBeFinite` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `EventFs` | `(1,1) double` | `Fs` | `mustBePositive` |

<details><summary>Help text</summary>

```text
  [R,T,TRL] = EXTRACT_TRIALS(SIGNAL,ONSETS,FS,TWIN) extracts trial-aligned
  epochs from a continuous multichannel signal using event onset times.

  Inputs:
    SIGNAL   [nSamples x nChan] numeric array of continuous data, sample k
             at t = (k-1)/FS.
    ONSETS   vector of event times (in seconds), one trial each, in order.
             They are digital-event times, t = row/EventFs, as this
             pipeline reports digital-input events (see EventFs).
    FS       scalar sampling rate in Hz (default = 1).
    TWIN     1x2 vector [t0 t1] defining the window in seconds relative to
             each onset (default = [-0.2 0.5]).
    EventFs  (name-value) rate of the clock ONSETS count rows of (default
             FS). Pass the recording rate when SIGNAL was derived at
             another rate (e.g. an LFP at 1 kHz with events at 30 kHz), or
             Inf for times already on SIGNAL's own clock, t = (k-1)/FS.

  Onset row: an onset t = r/EventFs was sampled on row r, which lies at
  continuous time t - 1/EventFs, so it falls on row
  base = round((t - 1/EventFs)*FS) + 1 of SIGNAL, the sample nearest the one
  that produced it (that very row when EventFs = FS). Trial i is rows
  base(i)+round(t0*FS) ... base(i)+round(t1*FS), the "event" onset rule of
  ChronuxDataset.trials.

  Outputs:
    R     [nTime x nChan x nTrials] array of extracted signal epochs, the
          orientation of SIGNAL for each trial; samples outside SIGNAL are
          NaN. Floating-point SIGNAL keeps its class; integer SIGNAL comes
          back as double, which can hold the NaN.
    T     1 x nTime vector of time (seconds) relative to event onset,
          (round(t0*FS):round(t1*FS))/FS.
    TRL   nTrials x 3 matrix following FieldTrip convention:
             col 1 = begsample (first sample of the trial)
             col 2 = endsample (last sample of the trial)
             col 3 = offset (samples from the onset to begsample,
                     round(t0*FS): negative when the trial starts before it)

  Example:
    [R,T,trl] = extract_trials(signal, eventTimes, 1000, [-0.1 0.4]);
    [R,T,trl] = extract_trials(lfp, dinOnsets, 1000, [-0.1 0.4], EventFs=30000);

  See also ChronuxDataset.trials.
```

</details>

### recordingChannels

```matlab
rec = recordingChannels(info, nCol)
```

1-based amplifier channel of each extract column.

Source: [pipeline/recordingChannels.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/recordingChannels.m)

<details><summary>Help text</summary>

```text
  REC = recordingChannels(INFO, NCOL) with INFO the extract's info (toMat)
  and NCOL its signal's column count: column c is
  keepAmpChannels(channelRemap(c)), deriveSignals' order of operations;
  without either option (or when they do not fit NCOL) it is channel c.
  REC is [NCOL x 1].

  See also EphysDataset.deriveSignals, selectChannels.
```

</details>

### removeLineNoise

```matlab
[X, info] = removeLineNoise(X, opts)
```

Subtract mains interference (a line frequency and its harmonics) fitted window by window.

Source: [pipeline/removeLineNoise.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/removeLineNoise.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `X` |  | *(required)* | `mustBeFloat, mustBeReal` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Fs` | `(1,1) double` | `NaN` |  |
| `LineHz` | `(1,1) double` | `60` | `mustBePositive, mustBeFinite` |
| `Harmonics` | `(1,:) double` | `1:3` | `mustBeInteger, mustBePositive` |
| `WindowSec` | `(1,1) double` | `2` | `mustBePositive, mustBeFinite` |
| `MaxDeviationHz` | `(1,1) double` | `0.25` | `mustBeNonnegative, mustBeFinite` |
| `Tracking` | `(1,1) string` | `"window"` | `mustBeMember(opts.Tracking, ["window" "global" "fixed"])` |
| `SmoothWindows` | `(1,1) double` | `5` | `mustBeInteger, mustBePositive` |
| `PerChannel` | `(1,1) logical` | `false` |  |
| `Gate` | `(1,1) string` | `"soft"` | `mustBeMember(opts.Gate, ["soft" "hard" "none"])` |
| `MinSNR` | `(1,1) double` | `6` | `mustBeNonNan` |
| `Exclude` | `(:,2) double` | `zeros(0, 2)` | `mustBeInteger` |
| `FirstRow` | `(1,1) double` | `1` | `mustBeInteger, mustBePositive` |

<details><summary>Help text</summary>

```text
  [Y, INFO] = removeLineNoise(X, Fs=..., Name=Value) removes from each
  column of X sinusoids at the line frequency (LineHz) and its Harmonics.
  Their frequency is re-estimated in every window, within MaxDeviationHz
  of LineHz, and each channel's amplitude and phase are its own. The
  fitted sinusoids are subtracted, nothing is filtered: the signal beside
  the line keeps its phase, and transients do not ring as they do through
  a notch.

  Method
    1. Windows of WindowSec, half overlapping, each weighted by a Hann
       taper. Every sum below is over whole line cycles (blocks of
       BlockSamples), made once from X in a single pass: the harmonics and
       their mirror images fall on the nulls of a whole-cycle sum, so the
       harmonics are measured one apart from another.
    2. Frequency: in each window, the fundamental f within LineHz +/-
       MaxDeviationHz (harmonic k at k*f) at which the line power, summed
       over the harmonics and channels and each term divided by its own
       background, is largest. A window whose peak does not stand clear of
       the noise is not trusted: it takes its neighbors' frequency. A
       running median over SmoothWindows windows steadies the track.
    3. Amplitude and phase: each channel's Hann-weighted projection onto
       each harmonic at that frequency (least squares, for windows of many
       cycles). The background is the same projection at 3-6 frequency
       resolutions (1/WindowSec) on either side; the Hann taper's nulls
       fall there, so a strong line does not inflate it (a window with
       part of its taper missing has no such nulls and takes the nearest
       whole window's background). SNR = line power over background, and
       Gate scales each fit by it.
    4. Each window's sinusoids are crossfaded into the next with the Hann
       taper (the two weights sum to 1) and subtracted from X.

  Channels
    The frequency is the mains' own, the same on every channel recorded
    together, so it is estimated from all channels at once (PerChannel
    false): the channels with the most line set it, and a quiet channel
    is not left to find a frequency of its own in its neural signal.
    Amplitude and phase are always per channel. A channel is never given
    another channel's sinusoid: what is subtracted from it is the
    projection of its own signal, and with Gate "soft" (or "hard") only
    as far as its line stands out of its own background. A channel with
    no line keeps its signal, and a broadband transient (whose projection
    is no larger than its background) is not taken for line noise.

  Inputs
    X   [nSamples x nCol], single or double; Y has X's class. NaN or Inf
        samples stay as they are and take no part in any fit (their
        blocks are left out for that channel). Called as
        X = removeLineNoise(X, ...), X is overwritten in place.

  Options
    Fs              Hz, required.
    LineHz          Hz (default 60): the nominal line frequency (50 in
                    Europe).
    Harmonics       positive integers (default 1:3): the harmonics
                    removed, 1 = LineHz itself; each must stay below
                    Nyquist.
    WindowSec       s (default 2): the fit window; windows step by half
                    of it. Longer = finer frequency estimates and a
                    narrower band taken from the signal (about
                    2/WindowSec Hz around each harmonic), but slower
                    tracking of the line's amplitude. Rounded to whole
                    blocks (INFO.WindowSec is the one used).
    MaxDeviationHz  Hz >= 0 (default 0.25): how far the fundamental may
                    be from LineHz. Power grids hold well within 0.1 Hz;
                    a wider range costs time and, on a weak line, lets
                    the search wander. 0 = LineHz exactly.
    Tracking        "window" (default): a frequency per window, as above.
                    "global": one frequency for all of X, the best over
                    every window together (short or quiet recordings).
                    "fixed": LineHz exactly.
    SmoothWindows   odd number of windows >= 1 (default 5): the running
                    median over the trusted windows' frequencies
                    (Tracking "window"). 1 = each window's own estimate.
    PerChannel      false (default): one frequency for all channels.
                    true: each channel's own (channels not recorded
                    together); slower, and weak on a quiet channel.
    Gate            "soft" (default): each fit is scaled by
                    max(0, 1 - 1/SNR), so a line far above its background
                    is removed whole and a channel or window without one
                    is barely touched. "hard": removed whole where SNR >=
                    MinSNR, else left. "none": always removed whole.
    MinSNR          dB (default 6): the "hard" gate's threshold.
    Exclude         [k x 2] rows [first last] of X (default none): left
                    out of every fit, e.g. artifact periods. The line is
                    still subtracted there, from the windows around them.
                    A window with less than 40% of its taper left is not
                    fitted; its neighbor's sinusoids reach over it.

  Running a recording in pieces
    FirstRow        the recording row of X's first row (default 1). The
                    windows and blocks are laid on the recording's own
                    grid, so a piece run with INFO.MarginRows extra rows
                    on either side gives, between the margins, what one
                    run over the whole recording gives (Tracking "window"
                    or "fixed"; an untrusted window's frequency and a
                    partial window's background come from the nearest
                    good window within the piece).

  INFO: Fs, LineHz, Harmonics, WindowSec and HopSec (as used),
  BlockSamples, MaxDeviationHz, Tracking, SmoothWindows, PerChannel,
  Gate, MinSNR, MarginRows; per window: time (s, the window's center,
  (row-1)/Fs), frequency (Hz, [nWin x 1], or [nWin x nCol] with
  PerChannel), trusted (same size: the window's own search found a clear
  line), fitted ([nWin x nCol]: enough data to fit), amplitude ([nWin x
  nCol x nHarmonics], the peak amplitude subtracted, X's units) and snr
  (same size, dB, NaN where not fitted).

  Accuracy: the whole-cycle nulls sit at the nominal harmonics, so a line
  off LineHz by d leaks into its neighbors' fits at about d/LineHz: the
  residual of a steady line is near -80 dB on LineHz and -55 dB 0.1 Hz
  off (blocks of a non-whole number of samples, e.g. TDT's 24414.0625 Hz,
  add a little). In recordings, noise and the line's own changes within a
  window are what limit it.

  Speed and memory: one pass over X for the block sums and one to
  subtract, each in double a few hundred MB at a time; the search and
  fits work on the block sums (one per few line cycles). About 2 min per
  64-channel hour at 30 kHz. X is not copied whole.

  Needs no toolbox.

  See also EphysDataset.deriveSignals.
```

</details>

### icaFit

```matlab
model = icaFit(X, opts)
```

Fit an ICA model (unmixing U, mixing A) to a sample of a recording, with measures per component.

Source: [pipeline/icaFit.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/icaFit.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `X` |  | *(required)* | `mustBeFloat, mustBeReal` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Fs` | `(1,1) double` | `NaN` |  |
| `Method` | `(1,1) string` | `"picard"` |  |
| `NumComponents` | `(1,1) double` | `NaN` |  |
| `Exclude` |  | `[]` |  |
| `SegmentSamples` | `(1,1) double` | `NaN` |  |
| `LineHz` | `(1,1) double` | `60` |  |
| `MaxIterations` | `(1,1) double` | `NaN` |  |
| `Tolerance` | `(1,1) double` | `NaN` |  |
| `Device` | `(1,1) string` | `"cpu"` |  |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  MODEL = icaFit(X, Fs=..., Name=Value) finds the independent components
  of the channels of X: an unmixing matrix U [nComp x nChan], whose rows
  give each component's time course from the channels, and a mixing
  matrix A [nChan x nComp], whose columns give each component's weight on
  every channel. Rows are samples, as everywhere in this repository:
      S = (X - MODEL.mean) * U'          the components' time courses
      X - MODEL.mean = S * A'            (exactly when nComp = nChan)
  Taking the components R out of data is the projection icaProjection
  gives, P = I - A(:, R) * U(R, :), applied as Y = X * P' (no mean is
  subtracted, so it does not depend on how the rows are cut into chunks).
  icaSuggest picks components by the measures below.

  Method
    1. Center: the mean of the fit rows (those not in Exclude) is
       subtracted (MODEL.mean).
    2. Whiten with PCA (pca, SVD of the centered fit rows): the principal
       directions above the numerical rank (see Rank), each scaled to unit
       variance (1/nFit normalization), so the whitened sample Z has
       covariance exactly I. NumComponents NaN keeps all of the rank's
       directions; a smaller number keeps the largest.
    3. Rotate Z to independence, starting from the identity (nothing
       random: the same X gives the same model, bit for bit):
       "picard" (default): Picard-O (Ablin, Cardoso & Gramfort 2018,
          "Faster ICA under orthogonal constraint", ICASSP), as
          picard(Z', 'mode', 'ortho', 'whiten', false, 'w_init', eye(k),
          'maxiter', MaxIterations, 'tol', Tolerance) runs it (Picard's
          defaults: L-BFGS memory 7, lambda_min 0.01, 10 line-search
          tries), through picardoProgress, a copy of Picard's picardo.m
          that reports every iteration (ProgressFcn), on the CPU or the
          GPU (Device, below). Mode 'ortho' is
          picard's default and the one meant for data whitened
          beforehand: the rotation W stays orthogonal. Its score
          function is psi(y) = tanh(y) (the log-cosh density), and each
          component's sign of non-Gaussianity is re-estimated every
          iteration, so sub-Gaussian sources (a sinusoid) are found as
          well as super-Gaussian ones (spikes, movement artifacts).
       "rica": reconstruction ICA (rica, Statistics and Machine Learning
          Toolbox) with q = nComp features on Z, ContrastFcn 'logcosh',
          Lambda 10, Standardize false, InitialTransformWeights eye(k),
          IterationLimit MaxIterations and GradientTolerance Tolerance.
          rica's contrast favors super-Gaussian sources only, so the
          fit is repeated from its own weights with NonGaussianityIndicator
          -1 on the features whose kurtosis is below 3 (sub-Gaussian),
          until those signs settle (at most 5 fits). rica does not keep
          its weights orthonormal; they are replaced by the nearest
          orthonormal matrix, W (W'W)^(-1/2) (polar factor, SVD), as the
          components of whitened data are uncorrelated.
    4. U = W * (whitening), A = pinv(U) [nChan x nComp]. U * A = I, and
       A * U is the projector onto the fitted subspace.
    5. Order: by the share of the fit sample's variance each component
       explains, largest first. Sign: each component's largest-magnitude
       mixing weight is made positive (U's row and A's column flip
       together). The measures are those of the components so ordered.

  Convergence (a fit that did not converge is error icaFit:NotConverged)
    picard returns no flag. Picard-O stops when the largest entry of its
    projected relative gradient is below 'tol'; the same quantity is
    computed here from the returned sources Y = W * Z' ([k x nFit]):
        psi = tanh(Y),  g = psi * Y' / nFit,
        s_i = sign(mean(1 - psi(i,:).^2) - g(i,i))  (sub/super-Gaussian),
        G = (diag(s) * g - (diag(s) * g)') / 2,
    and the fit converged when max(abs(G(:))) < Tolerance, the test
    picardo.m applies (it is the same number when picard stopped on it;
    when it ran out of iterations, it is the gradient of the last step).
    MODEL.convergence holds the value. rica: not converged when a
    warning about convergence or the iteration limit was raised during
    the fit (lastwarn, cleared before it), or when its FitInfo reports
    MaxIterations iterations; or when its weights are singular, or the
    signs did not settle.

  Rank
    The numerical rank is the number of principal directions of the
    centered fit sample whose RMS is above RankTolerance = 30 * nChan *
    eps(class(X)) times the size of the samples (the largest |X| of the
    fit rows, or the largest direction's RMS when larger), so rounding
    (single: about 3e-5 of that size for 8 channels; double: 5e-14) does
    not count as a direction: data rounded at that size, offsets
    included, leave a null direction of up to about 6 * nChan * eps of
    it (a numpy check of 200 rank-deficient mixtures). A rank
    below nChan (one channel the sum of
    others, an average-referenced recording) is reported in MODEL.rank
    and the null directions are left out of the fit: U maps them to 0,
    so every projection leaves them as they are. It is not an error.

  Inputs
    X   [nSamples x nChan], single or double (worked on in double), all
        finite: the fit sample, high-passed by the caller (the pipeline
        high-passes each segment, EphysDataset.prepareICA).

  Options
    Fs              Hz, required: the sample rate of X.
    Method          "picard" (default) | "rica".
    NumComponents   NaN (default) = the numerical rank; else an integer
                    from 1 to the rank.
    Exclude         logical [nSamples x 1] (default none): rows left out
                    of the fit (manual artifact periods), but measured by
                    artifactRatio and included in the spectra.
    SegmentSamples  NaN (default) = X is one contiguous stretch; else X
                    is contiguous segments of this many rows each (nSamples
                    a multiple of it). Spectra are taken within segments
                    and averaged; never across a segment boundary.
    LineHz          Hz (default 60): the line frequency of lineRatio; 0 or
                    NaN = no lineRatio (NaN).
    MaxIterations   NaN (default) = the method's own: 500 for picard (as
                    python-picard), 1000 for rica (its IterationLimit,
                    for each of its fits). A fit stops where it
                    converges, so the limit changes no model that
                    converged: it only decides how long a slow fit may
                    run before it is icaFit:NotConverged. The pipeline
                    passes ICA.MaxIterations.
    Tolerance       NaN (default) = 1e-7 for picard (the gradient test
                    above, as python-picard), 1e-6 for rica (its
                    GradientTolerance). A larger value stops the fit
                    sooner. The pipeline passes ICA.Tolerance. Both
                    methods' own limits are icaSolverDefaults'.
    Device          "cpu" (default) | "gpu": where picard's iterations run.
                    "gpu" moves the whitened sample to the GPU (gpuArray,
                    Parallel Computing Toolbox) and runs the work over
                    the samples there, in double precision; on an RTX
                    4090 the fit of a 64-channel recording (2^20 rows)
                    took 9 s against 85 s on 8 CPU threads. The whitening
                    and the measures stay on the CPU. The model is the
                    CPU's up to rounding (1.5e-14 in U there), not bit for
                    bit, so a model fitted again on the other device has
                    another key (EphysDataset.prepareICA); on one device
                    the same X gives the same model, bit for bit. When
                    MATLAB finds no GPU it can use (canUseGPU: no
                    Parallel Computing Toolbox, or no supported NVIDIA
                    GPU), the fit runs on the CPU with the warning
                    icaFit:NoGPU; when the GPU fails during the fit (a
                    parallel:gpu error, such as its memory running out),
                    it is run again on the CPU with the warning
                    icaFit:GPUFailed. rica runs on the CPU whatever
                    Device says (rica takes no gpuArray). The pipeline
                    passes ICA.Device. MODEL.options.Device is where the
                    fit ran.
    ProgressFcn     [] (default) or ProgressFcn(FRACTION, MESSAGE), called
                    while the components are rotated and before they are
                    measured; it may throw to stop the fit (a canceled
                    dialog). FRACTION, from 0 to 1, is how far the fit is.
                    picard reports at every iteration, FRACTION the
                    gradient's way down to Tolerance on a log scale,
                    log(g1 / g) / log(g1 / Tolerance), g1 the first
                    iteration's gradient and g the smallest so far (once
                    the fit settles it falls about steadily per
                    iteration, so it can drive an estimate of the time
                    left). rica reports nothing within one of its fits,
                    only before each: FRACTION 1 - 2^-(fits done).
                    MESSAGE names the iteration or fit, in words.

  MODEL fields
    schema (1), method, options (the options as run: Method,
    NumComponents, SegmentSamples, LineHz, MaxIterations, Tolerance,
    Device = "cpu" or "gpu", where the rotation ran, RankTolerance,
    nExcluded, Solver = the solver's settings), Fs,
    nSamples (fit rows used), nChannels, nComponents, rank, mean
    [1 x nChan], U [nComp x nChan], A [nChan x nComp], converged (true),
    iterations (picard: NaN, not reported; rica: from FitInfo when it
    has them, else NaN), convergence (struct: criterion, value,
    threshold), measures, channelShare.
    measures, a struct of [nComp x 1] columns:
      varShare       the share of the fit sample's total variance (sum
                     over channels) the component carries:
                     sum(A(:,k).^2) * var(S(:,k)) / sum(var(X)). They sum
                     to the share the fitted subspace holds (1 at full
                     rank).
      breadth        participation ratio of the mixing column,
                     (sum a.^2)^2 / (nChan * sum a.^4), in (0, 1]: 1 when
                     every channel has the same weight, 1/nChan when one
                     channel holds it all.
      kurtosis       kurtosis of the time course on the fit rows (3 for
                     a Gaussian; larger = spikier).
      lineRatio      pwelch spectrum of the time course (Hann window of
                     min(round(Fs), SegmentSamples) samples, half
                     overlapping; averaged over the segments, all rows):
                     the power at LineHz and each harmonic below Nyquist
                     (the largest bin within one bin of it) summed, over
                     the sum of the mean power of the bins 3 to 10 bins
                     on either side (fewer when LineHz is near the bin
                     width; NaN when not even 3..4 fit). About 1-2 for a
                     source without line noise.
      carCorr        correlation of the time course with the fit
                     sample's mean across channels (NaN when that mean's
                     RMS is not above the rank's rounding level: an
                     average-referenced recording).
      artifactRatio  the share of the component's energy (sum of
                     squares of S over all rows) in the Exclude rows,
                     over the share of rows excluded: about 1 for a
                     component that is the same in and out of the
                     excluded periods, large for one that lives in
                     them. NaN without Exclude rows.
      spikeBand      the share of the component's power (the same pwelch
                     spectrum as lineRatio, DC bin left out) between 300 Hz
                     and min(6000, Fs/2) Hz, 0 to 1 (bandpower). A component
                     with most of its power there, on few channels (small
                     breadth), may be a neuron rather than noise: see
                     icaSpikeLike. NaN when Fs/2 is not above 300 Hz or the
                     spectrum cannot be estimated (fewer than 8 samples per
                     spectrum). A model fitted before this measure lacks it.
    channelShare  [nChan x nComp]: the share of each channel's variance
                   on the fit rows each component carries,
                   A(i,k)^2 * var(S(:,k)) / var(X(:,i)) (rows sum to at
                   most 1; NaN for a channel without variance).

  Errors: icaFit:Fs, :Method, :NumComponents, :Exclude, :SegmentSamples,
  :LineHz, :MaxIterations, :Tolerance, :Device, :NonFinite,
  :TooFewSamples, :Rank (no variance), :NoPicard, :NoRica,
  :NotConverged, :Rica (rica's weights not Z * TransformWeights, as its
  transform checks them). Warnings: icaFit:NoGPU, :GPUFailed (Device).

  Requires the Statistics and Machine Learning Toolbox (pca, kurtosis,
  corr; rica for Method "rica") and the Signal Processing Toolbox
  (pwelch, hann, bandpower). Method "picard" needs Picard's MATLAB code
  (github.com/pierreablin/picard, BSD 3-clause), bundled in
  toolboxes/picard_matlab; usePicard puts it on the path. Device "gpu"
  uses the Parallel Computing Toolbox (gpuArray) and a supported NVIDIA
  GPU when there is one.

  See also icaProjection, icaSuggest, icaSolverDefaults, usePicard,
  EphysDataset.prepareICA, EphysDataset.applyICA, pca, rica, pwelch,
  canUseGPU, gpuArray.
```

</details>

### icaSolverDefaults

```matlab
d = icaSolverDefaults(method)
```

The iteration limit and convergence tolerance icaFit runs a method with when they are NaN.

Source: [pipeline/icaSolverDefaults.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/icaSolverDefaults.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `method` | `(1,1) string` | *(required)* | `mustBeMember(method, ["picard" "rica"])` |

<details><summary>Help text</summary>

```text
  D = icaSolverDefaults(METHOD), METHOD "picard" or "rica": D.MaxIterations
  and D.Tolerance, the method's own, which icaFit takes for its options
  MaxIterations and Tolerance when they are NaN (the default):
      "picard"   500 and 1e-7  (python-picard's max_iter and tol)
      "rica"     1000 (for each of its fits) and 1e-6  (rica's
                 IterationLimit and GradientTolerance)
  The one place these numbers are kept: icaFit runs them, the pipeline
  app's ICA tab shows them while Method's default is ticked, and a
  Tolerance equal to the method's own fits the same model as NaN, so the
  ICA model's fingerprint and the outputs' hashes take it as NaN
  (EphysDataset.prepareICA, EphysPipeline.configHash).

  Example
      d = icaSolverDefaults("picard");   % d.MaxIterations 500, d.Tolerance 1e-7

  See also icaFit, EphysDataset.prepareICA.
```

</details>

### icaProjection

```matlab
[P, UR, AR] = icaProjection(model, remove)
```

The [nChan x nChan] matrix that takes chosen ICA components out of the fitted channels.

Source: [pipeline/icaProjection.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/icaProjection.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `model` | `(1,1) struct` | *(required)* |  |
| `remove` |  | `zeros(1, 0)` | `mustBeNumeric, mustBeReal` |

<details><summary>Help text</summary>

```text
  [P, UR, AR] = icaProjection(MODEL, REMOVE) gives, for the model icaFit
  returned (or any struct with its U [nComp x nChan] and A [nChan x
  nComp], such as EphysDataset's ICAState) and the component numbers
  REMOVE:
      UR = U(REMOVE, :)          [r x nChan], the removed components' unmixing rows
      AR = A(:, REMOVE)          [nChan x r], their mixing columns
      P  = I - AR * UR           [nChan x nChan]
  Data whose rows are samples of the fitted channels lose those
  components' share with
      Y = X * P'    or, the same,    Y = X - (X * UR') * AR'
  No mean is subtracted: P is linear and memoryless, so a row of Y
  depends on that row of X only. P is a projection (P * P = P, since
  U * A = I): applying it twice changes nothing more. It leaves what the
  model did not fit (a null direction of a rank-deficient sample, which
  U maps to 0) as it is, and with REMOVE empty it is the identity
  exactly (UR [0 x nChan], AR [nChan x 0]).

  Exactness across chunks: X * P' is a BLAS product, whose rounding for
  a row can depend on the rows multiplied with it (a 1-row product takes
  another kernel; about 1e-15 relative in our prototype). To get a row
  bit for bit the same however the rows are cut, take the products
  column by column in a fixed order, element-wise, as
  EphysDataset.applyICA does:
      S = 0;  for j = 1:nChan, S = S + X(:, j) .* UR(:, j).'; end
      for i = 1:r, X = X - S(:, i) .* AR(:, i).'; end

  REMOVE: component numbers, integers from 1 to the model's nComponents,
  without repeats, in any order (UR and AR follow it; P does not depend
  on it). Anything else is error icaProjection:Remove.

  See also icaFit, icaSuggest, EphysDataset.applyICA.
```

</details>

### icaSuggest

```matlab
[remove, why] = icaSuggest(model, rules)
```

The ICA components whose measures pass the suggestion rules.

Source: [pipeline/icaSuggest.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/icaSuggest.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `model` | `(1,1) struct` | *(required)* |  |
| `rules` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  [REMOVE, WHY] = icaSuggest(MODEL, RULES) looks at the measures icaFit
  put in MODEL.measures and returns the components that pass at least one
  rule: REMOVE, their numbers (a sorted row vector, zeros(1, 0) when
  none), and WHY, a string per component of REMOVE ([1 x numel(REMOVE)])
  naming the rule(s) it passed, with the measures.

  Rules (fields of RULES; each NaN, or a missing field, turns its rule off)
    Breadth, CarCorr  "global": breadth >= Breadth AND |carCorr| >=
                      CarCorr. A component spread evenly over the
                      channels that follows their common average: the
                      reference electrode, volume-conducted movement or
                      muscle noise. Either NaN turns the rule off.
    LineRatio         "line": lineRatio >= LineRatio (mains pickup).
    Kurtosis          "kurtosis": kurtosis >= Kurtosis (spiky sources).
    ArtifactRatio     "artifact": artifactRatio >= ArtifactRatio (a
                      component that lives in the manual artifact
                      periods). Never passes a model fitted without
                      Exclude rows (artifactRatio NaN).
  EphysDataset.defaultICA's Suggest_* fields are the pipeline's
  thresholds (Breadth 0.8, CarCorr 0.8, LineRatio 10, the others off).
  They are starting values: check the suggestion on your recordings.
  Every rule off suggests nothing. A field not named above is error
  icaSuggest:Rules, and so is a threshold that is not a real scalar.

  See also icaFit, icaProjection, EphysDataset.prepareICA.
```

</details>

### icaSpikeLike

```matlab
[k, why] = icaSpikeLike(model, opts)
```

The ICA components that look like a neuron rather than shared noise.

Source: [pipeline/icaSpikeLike.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/icaSpikeLike.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `model` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Breadth` | `(1,1) double` | `0.25` |  |
| `SpikeBand` | `(1,1) double` | `0.5` |  |

<details><summary>Help text</summary>

```text
  [K, WHY] = icaSpikeLike(MODEL, Breadth=, SpikeBand=) looks at the
  measures icaFit put in MODEL.measures and returns the components on few
  channels with most of their power in the spike band: K, their numbers (a
  sorted row vector, zeros(1, 0) when none), and WHY, a string per
  component of K ([1 x numel(K)]) with the two measures. Removing such a
  component from the recording would take a unit's spikes out with it, so
  this is a list to keep out of the removal, or to look at, not a rule for
  icaSuggest (which is unchanged).

  A component is spike-like when
      measures.breadth   <= Breadth     (few channels: 1 / nChan when one
                                         channel holds it all, 1 when every
                                         channel weighs the same; a neuron
                                         seen on 4 channels of 16 is 0.25)
      measures.spikeBand >= SpikeBand   (the share of its power between
                                         300 Hz and min(6000, Fs/2) Hz)
  A model without measures.spikeBand (fitted before it was added), or a
  component whose spikeBand or breadth is NaN, flags nothing.

  Options
    Breadth    (default 0.25): the most breadth a spike-like component has;
               0.25 is a neuron on up to a quarter of the channels.
    SpikeBand  (default 0.5): the least share of power in the spike band.

  Example
      model = icaFit(X, Fs=30000);
      [k, why] = icaSpikeLike(model);          % which look like neurons
      drop = setdiff(icaSuggest(model, rules), k);   % keep them out of the removal

  Errors: icaSpikeLike:Model (MODEL is not an icaFit model with
  measures.breadth), icaSpikeLike:Options (a threshold that is NaN).

  See also icaFit, icaSuggest, icaProjection.
```

</details>

### usePicard

```matlab
found = usePicard()
```

Put Picard's MATLAB code (picard.m) on the MATLAB path when it is not.

Source: [pipeline/usePicard.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/usePicard.m)

<details><summary>Help text</summary>

```text
  FOUND = usePicard() returns true when picard is on the path. When it is
  not, it looks for the folder that holds picard.m in, in order: the
  folder the environment variable PICARD_DIR names (that folder itself,
  or its matlab_octave folder when it names a checkout of the
  repository; an explicit choice, so it wins), the copy bundled in this
  repository (toolboxes/picard_matlab), the matlab_octave folder of a
  checkout named picard beside this repository's folder, and of one next
  to the folder above that. Where it finds one it adds that folder (only
  that folder) and returns whether picard is now found. It does nothing,
  and returns the answer, when picard is already there.

  Picard (Ablin, Cardoso & Gramfort; BSD 3-clause,
  https://github.com/pierreablin/picard) is bundled in
  toolboxes/picard_matlab (see THIRD_PARTY_NOTICES.md), so this finds it
  without any setup. icaFit calls this before it says Picard is missing;
  EphysPipelineConfig.validate does too.

  See also icaFit, useCarasLabDB, addpath_nogit.
```

</details>

### resampleSignal

```matlab
[Y, FsOut] = resampleSignal(X, FsIn, FsOut)
```

A signal at another rate, anti-aliased, t = 0 kept on the first sample.

Source: [pipeline/resampleSignal.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/resampleSignal.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `X` | `(:,:)` | *(required)* | `mustBeNumeric` |
| `FsIn` | `(1,1) double` | *(required)* | `mustBePositive, mustBeFinite` |
| `FsOut` | `(1,1) double` | *(required)* | `mustBePositive, mustBeFinite` |

<details><summary>Help text</summary>

```text
  [Y, FS] = resampleSignal(X, FsIn, FsOut) resamples each column of X
  ([nSamples x nChannels], row k at (k-1)/FsIn) to FS, the rate
  FsIn*p/q for [p, q] = rat(FsOut/FsIn) (exact for the usual pairs:
  2000 -> 500, 1000 -> 128, 30000 -> 1000), with the Signal Processing
  Toolbox's resample. Y has ceil(nSamples*p/q) rows, row j at (j-1)/FS,
  and the class of X (single stays single; the work is done in double).

  The anti-aliasing filter is resample's linear-phase FIR low-pass (a
  Kaiser window, n = 10, beta = 8), applied with its delay taken out, so
  nothing shifts in time. Measured against the rate FS reached: content
  up to 0.38*FS passes within 0.1%, the response is -3 dB at 0.475*FS
  and -6 dB at the new Nyquist frequency FS/2, and everything above
  0.62*FS is at least 60 dB down. So the band 0 to 0.38*FS is flat and
  free of aliases (what folds into it comes from above 0.62*FS): pick FS
  at least 2.6 times the highest frequency studied. When downsampling,
  the filter's cutoff is the new rate's; when upsampling, the old rate's.

  resample alone filters against zeros beyond the signal, which pulls
  the first and last 10 output samples toward 0: X is mirrored past
  both ends first (padarray 'symmetric', by a multiple of q input
  samples so that t = 0 stays on the first sample) and the extra output
  cut away, so a constant stays constant to its ends. The columns are
  done a block at a time (about 2^25 samples), so a whole recording
  needs little memory beyond X and Y. A NaN or Inf sample spreads over
  the filter's length (10 samples of the lower rate each way).

  FsOut = FsIn returns X unchanged. An empty X gives zeros(0, nChannels);
  one row is returned as it is (resample needs more than one sample).

  Used by mTRFExport.resample (the mTRF connectors), epochMatrix and
  sessionData (epochMatrixSettings' signal.downsample: the dataset
  browser's Downsample... dialog), and DatasetOutputs.resampled
  (selectChannels' Rate: the analysis app's figures, the analysis
  config's Source.Downsample).

  Example
    [Y, fs] = selectChannels(src, "LFP");          % 1000 Hz
    [Y, fs] = resampleSignal(Y, fs, 250);          % 250 Hz: flat to 95 Hz

  See also resample, mTRFExport, epochMatrixSettings, sessionData.
```

</details>

### makeSyntheticProject

```matlab
S = makeSyntheticProject(root, opts)
```

Write a synthetic project (recordings + Epsych2 sessions) for testing the pipeline.

Source: [pipeline/makeSyntheticProject.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/makeSyntheticProject.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `root` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Preset` | `(1,1) string` | `"standard"` | `mustBeMember(opts.Preset, ["standard" "small"])` |
| `Subject` | `(1,1) string` | `"SYNTH-01"` |  |
| `Scenarios` | `(1,:) string` | `["clean" "late-start" "early-stop" "spurious"]` | `mustBeMember(opts.Scenarios, ["clean" "late-start" "early-stop" "spurious"])` |
| `Format` | `(1,1) string` | `"traditional"` | `mustBeMember(opts.Format, ["traditional" "one-file-per-signal" "binary"           "openephys-binary" "openephys-legacy" "openephys-nwb" "tdt"])` |
| `Parts` | `(1,1) double` | `1` | `mustBeInteger, mustBePositive` |
| `Fs` | `(1,1) double` | `NaN` |  |
| `NumChannels` | `(1,1) double` | `NaN` |  |
| `NumTrials` | `(1,1) double` | `NaN` |  |
| `FileSeconds` | `(1,1) double` | `NaN` |  |
| `Seed` | `(1,1) double` | `1` |  |
| `SortedOutput` | `(1,1) logical` | `true` |  |
| `Artifacts` | `(1,1) logical` | `true` |  |
| `InvertedLines` | `(1,:) string` | `string.empty(1,0)` |  |
| `Overwrite` | `(1,1) logical` | `false` |  |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  S = makeSyntheticProject(root) creates, under ROOT, a project the app and
  the pipeline can run end to end without any real data or Python:

    <root>/
      synthetic_pipeline.json          a pipeline config for this project
      <Subject>_probe.json             a probe map matching the channel count
      README.txt                       what is in here and what to expect
      <Subject>/
        <Subject>_<yymmdd>_<HHMMSS>/   one recording per scenario, on
                                       consecutive days (makeSyntheticRecording);
                                       Open Ephys formats: the GUI's session
                                       folder <Subject>_<yyyy-MM-dd>_<HH-mm-ss>
          *.rhd                        Intan RHX-style files (or the other layouts;
                                       Open Ephys: Record Node 101/)
          <Subject>_<yymmdd>T<HHMMSS>.mat   its Epsych2 session
          <Name>_manifest.json         probe + session associated
          kilosort4/                   ground-truth units as Kilosort4 / phy output

  The recordings hold simple, exactly known signals (SyntheticDesign.builtIn:
  units on one channel each, half of them driven by Stim and one silenced
  by it, a Stim-evoked potential, white noise and a 2 Hz sine), artifacts,
  six digital lines (InTrial is the trial line) and accelerometer inputs
  (0.1 V higher while InTrial is on); each Epsych2 session has one trial
  per InTrial interval. The four scenarios differ in
  how the recording covers the session, so the trial pairing has one case
  of each kind to review: "clean" (counts agree), "late-start" (the
  recording started during trial 3), "early-stop" (it stopped during trial
  N-2) and "spurious" (an extra InTrial pulse before the first trial). See
  makeSyntheticRecording for the details and S.datasets(k).expectedCuts
  for the cuts that resolve each mismatch.

  The config enables the behavior (matching + pairing), artifacts, signals
  (LFP, MUA, AUX) and spikes (threshold detection, with waveforms) steps,
  with outputs next to each recording; sorting and export are off (they
  need Python). Open it in the app (File > Open config, or File >
  Create synthetic test project..., which does all of this) or run it:

    S = makeSyntheticProject("D:\scratch\synthetic_ephys");
    pipe = EphysPipeline(EphysPipelineConfig.load(S.configFile));
    disp(pipe.plan()); pipe.run();

  Options
    Preset         "standard" (default: 30 kHz, 16 channels, 12 trials, 30 s
                   files, ~250 MB for the four datasets) | "small" (20 kHz,
                   8 channels, 6 trials, 10 s files, ~40 MB). Fs,
                   NumChannels, NumTrials and FileSeconds override the preset
    Subject        "SYNTH-01"
    Scenarios      ["clean" "late-start" "early-stop" "spurious"] (any subset / order)
    Format         "traditional" (default) | "one-file-per-signal" | "binary" |
                   "openephys-binary" | "openephys-legacy" | "openephys-nwb" |
                   "tdt". For the Open Ephys formats the config sets
                   Project.NamePattern to OpenEphysReader.DefaultNamePattern
                   and names the TTL lines (Signals.LineNames: TTL4=InTrial,
                   ...); for "tdt" (TDT Synapse blocks <Subject>-yymmdd-hhmmss)
                   to TDTReader.DefaultNamePattern and the epoc stores
                   (PC3_=InTrial, ...), at a TDT rate (the presets' 24414.0625
                   / 12207.03125 Hz; Fs must divide 195312.5 Hz), without AUX
    Parts          1: Open Ephys formats only, recordings per session (see
                   makeSyntheticRecording)
    Seed           1 (dataset k uses Seed + k - 1)
    SortedOutput   true: write the ground-truth sorted output
    Artifacts      true
    InvertedLines  lines written active-low; listed in Signals.InvertedLines
    Overwrite      false: error when ROOT is not empty. true replaces a
                   project written by this function (and nothing else)
    ProgressFcn    ProgressFcn(fraction, message)

  S fields: root, subject, preset, format, configFile, probeFile,
  readmeFile, datasets (the makeSyntheticRecording truth, one per
  scenario), bytes, options.

  Error identifiers: makeSyntheticProject:Exists, makeSyntheticProject:NotSynthetic.

  See also makeSyntheticRecording, makeSyntheticProbe, EphysPipeline,
  EphysPipelineApp.
```

</details>

### makeSyntheticRecording

```matlab
T = makeSyntheticRecording(folder, opts)
```

Write one synthetic recording with its Epsych2 session (test data).

Source: [pipeline/makeSyntheticRecording.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/makeSyntheticRecording.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `folder` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Subject` | `(1,1) string` | `"SYNTH-01"` |  |
| `Design` |  | `[]` |  |
| `Scenario` | `(1,1) string` | `"clean"` | `mustBeMember(opts.Scenario, ["clean" "late-start" "early-stop" "spurious"])` |
| `NumTrials` | `(1,1) double` | `12` | `mustBeInteger, mustBeGreaterThanOrEqual(opts.NumTrials, 4)` |
| `Format` | `(1,1) string` | `"traditional"` | `mustBeMember(opts.Format, ["traditional" "one-file-per-signal" "binary"           "openephys-binary" "openephys-legacy" "openephys-nwb" "tdt"])` |
| `Fs` | `(1,1) double` | `NaN` |  |
| `NumChannels` | `(1,1) double` | `NaN` |  |
| `FileSeconds` | `(1,1) double` | `30` | `mustBePositive` |
| `AcqTime` | `datetime` | `NaT` |  |
| `Seed` | `(1,1) double` | `1` | `mustBeInteger, mustBeInRange(opts.Seed, 0, 4294967295)` |
| `Probe` | `(1,1) struct` | `struct()` |  |
| `ProbeFile` | `(1,1) string` | `""` |  |
| `WriteProbe` | `(1,1) logical` | `false` |  |
| `PreviewOnly` | `(1,1) logical` | `false` |  |
| `SortedOutput` | `(1,1) logical` | `true` |  |
| `Artifacts` | `(1,1) logical` | `true` |  |
| `InvertedLines` | `(1,:) string` | `string.empty(1,0)` |  |
| `Parts` | `(1,1) double` | `1` | `mustBeInteger, mustBePositive` |
| `WriteManifest` | `(1,1) logical` | `true` |  |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  T = makeSyntheticRecording(folder, Name=Value) writes into FOLDER a
  recording in the layout of an Intan RHX system (or another format)
  while the built-in Epsych2 task runs, with everything the pipeline
  consumes, and returns the truth of what was written in T. The signals
  are deliberately simple, so that what the pipeline and the analyses
  should recover, above all around the events, is exact:

    amplifier data     what Design describes (default SyntheticDesign.builtIn):
                       white noise and a 2 Hz sine, units of a fixed
                       waveform on one channel each whose rates step up
                       or down in a window after the events, evoked
                       potentials (a raised-cosine deflection) after the
                       events, and (Artifacts) a noise burst and a step
                       that saturates the ADC
    digital inputs     the six lines of the lab's rig, in RHX order:
                       Trough (nose pokes), Platform, Stim, InTrial (the
                       trial line), RespWindow, Commutator (never active)
    aux inputs         three accelerometer channels at Fs/4 (Intan layouts;
                       Open Ephys formats hold each value for 4 samples):
                       constant, 0.1 V higher while InTrial is on
    Epsych2 session    <Subject>_<yymmdd>T<HHMMSS>.mat (Data + Info) in the
                       recording folder, named from its start time as
                       Epsych2 does
    sorted output      (SortedOutput) the ground-truth units as Kilosort4 /
                       phy files under kilosort4/, where runKilosort puts
                       them, so the Spikes, Export and Review steps have
                       sorted units without Python
    manifest           (WriteManifest) with the session and ProbeFile
                       associated, as after a run
    <Name>_synthetic.json   the design, the scenario and the seed

  The schedule: when the events happen
    The built-in AM-detection task (syntheticTaskSchedule), one trial per
    InTrial interval, with a Scenario for how the recording relates to
    the Epsych2 session:
      "clean"       the recording covers every trial: as many InTrial
                    intervals as trials
      "late-start"  the recording started during trial 3: trials 1-2 have no
                    interval and interval 1 is partial (it begins at sample 1)
      "early-stop"  the recording stopped during trial N-2: the last interval
                    is partial (it ends at the last sample) and trials N-1, N
                    have none
      "spurious"    a 40 ms pulse on InTrial before the first trial (the line
                    toggled when the protocol loaded) that is not a trial
    T.expectedCuts gives the cuts (trials / intervals dropped from the start
    and the end) after which every remaining trial pairs with a whole
    interval; see pairEpsychTrials.

  Options
    Subject        "SYNTH-01"
    Design         SyntheticDesign: units, evoked potentials, noise, sine
                   (default SyntheticDesign.builtIn(NumChannels))
    Scenario       "clean" (default) | "late-start" | "early-stop" | "spurious"
    NumTrials      12 (at least 4)
    Format         "traditional" (default: RHX-style *.rhd files of
                   FileSeconds each) | "one-file-per-signal" (info.rhd +
                   *.dat) | "binary" (recording.json + .bin; no aux inputs)
                   | "openephys-binary" | "openephys-legacy" |
                   "openephys-nwb" (an Open Ephys GUI session: FOLDER is
                   the session folder, holding "Record Node 101"; channels
                   CH1.., lines TTL1.. in the schedule's order, name them
                   with Signals.LineNames, see T.lineNames; the sample
                   count is a multiple of 1024) | "tdt" (a TDT Synapse
                   block: FOLDER is the block folder, holding
                   <name>.tsq / .tev; stream Wav1 of Ch1.. in float32
                   volts; each line a strobe epoc store PC0_, PC1_, .. in
                   the schedule's order, named with Signals.LineNames, see
                   T.lineNames; no aux inputs; Fs must divide TDT's
                   195312.5 Hz clock, default 24414.0625; the sample count
                   is a multiple of 256)
    Parts          1 (Open Ephys formats): split the session into this many
                   recordings (recording stopped and restarted, 2 s apart),
                   each boundary outside the trial line's intervals. T.events is
                   then what an Open Ephys reader sees: intervals split at
                   the boundaries, and a line already high when a recording
                   starts is lost where the format cannot know it (the Open
                   Ephys format without an edge in that recording; NWB in
                   a recording without any edge)
    Fs             30000 ("tdt": 24414.0625)
    NumChannels    16 (at least 2)
    FileSeconds    30 (also the size of the chunks generated in memory)
    AcqTime        nominal start of the recording (default 2 min ago). The
                   session starts 65 s earlier, as in the lab. The
                   Intan files are named from it as RHX names them and
                   stamped as RHX leaves them: each data file with the
                   time it was closed (the end of its data), info.rhd
                   with the start (T.fileTimesSet says whether the
                   stamping worked)
    Seed           1 (the same seed gives the same data in every format)
    Probe          struct chanMap / xc / yc / kcoords for the site geometry
                   (default makeSyntheticProbe(NumChannels)); it only
                   places the channels in the sorted output and the probe
                   file, the signals do not depend on it
    ProbeFile      probe .json recorded in the manifest (default: none,
                   or with WriteProbe the synthetic probe)
    WriteProbe     false: true writes the synthetic probe (when neither
                   Probe nor ProbeFile is given) as <Name>_probe.json in
                   FOLDER and records it in the manifest
    PreviewOnly    false: true writes nothing and returns, at once, what
                   would be written: T.model (syntheticModel), T.schedule
                   and the fields up to trials (the app's Synthetic tab
                   previews this, so the preview is what Generate writes)
    SortedOutput   true
    Artifacts      true
    InvertedLines  lines written with inverted logic: on = low (default
                   none; not for the Open Ephys and TDT formats)
    WriteManifest  true
    ProgressFcn    ProgressFcn(fraction, message)

  T fields: folder, name, subject, scenario, format, parts (part end
  rows), lineNames (Open Ephys: "TTL1=Trough", ...), Fs, nSamples,
  duration, files, acqTime, sessionStart, behaviorFile, channelNames,
  digInNames, digInOrders, trialLine, invertedLines, events (struct: line
  -> [k x 2] seconds ON, t = row/Fs, the readers' convention), nTrials,
  nIntervals, expectedCuts (trials / intervals [start end]), trials
  (table: TrialIndex, TrialType, RespCode, Onset, Offset, Interval; NaN
  outside the recording), units (struct array: id, name, peakChannel,
  samples (1-based rows), amplitudeUV, baselineHz, label, modulation,
  event, edge, gain, latencyMs, durationMs, parameter, eventTimes (s: the
  edges it responds to), starts (s: its responses' starts)), lfp (the
  resolved evoked potentials, see syntheticModel), design, designFile,
  artifacts ([k x 2] s), aux (names, Fs, offset), sortedDir,
  manifestFile, probeFile (the probe the manifest records, "" for none),
  probeSource ("given" | "synthetic"), fileTimesSet, bytes, seed.

  See also makeSyntheticProject, makeSyntheticProbe, SyntheticDesign,
  syntheticModel, syntheticTaskSchedule, EphysDataset, pairEpsychTrials,
  readEpsychSession.
```

</details>

### makeSyntheticProbe

```matlab
p = makeSyntheticProbe(nChan, opts)
```

A Kilosort4 probe map for a synthetic recording.

Source: [pipeline/makeSyntheticProbe.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/makeSyntheticProbe.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `nChan` | `(1,1) double` | *(required)* | `mustBeInteger, mustBePositive` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `SitesPerShank` | `(1,1) double` | `8` | `mustBeInteger, mustBePositive` |
| `Pitch` | `(1,1) double` | `25` | `mustBePositive` |
| `ShankSpacing` | `(1,1) double` | `200` | `mustBePositive` |
| `File` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  P = makeSyntheticProbe(nChan) returns the probe struct (chanMap, xc, yc,
  kcoords, n_chan, notes) of a multi-shank linear array: shanks of
  SitesPerShank sites (default 8) at Pitch microns (default 25), shanks
  ShankSpacing microns apart (default 200), sites staggered by 8 microns
  in x so the layout is not a plain line. Channel c (0-based) is site c:
  the map is the identity, so channel numbers, .bin rows and probe sites
  agree, as in the lab's H64LP maps.

  P = makeSyntheticProbe(nChan, File=f) also writes the JSON to F through
  writeProbeMap (the shape kilosort.io.load_probe accepts, see
  pipeline/probes/README.md).

  See also makeSyntheticRecording, makeSyntheticProject.
```

</details>

### syntheticModel

```matlab
M = syntheticModel(S, D, Fs, nSamp, nCh, opts)
```

Resolve a SyntheticDesign against a schedule: spike trains, evoked potentials, the signal.

Source: [pipeline/syntheticModel.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/syntheticModel.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `S` | `(1,1) struct` | *(required)* |  |
| `D` | `(1,1) SyntheticDesign` | *(required)* |  |
| `Fs` | `(1,1) double` | *(required)* | `mustBePositive` |
| `nSamp` | `(1,1) double` | *(required)* | `mustBeInteger, mustBePositive` |
| `nCh` | `(1,1) double` | *(required)* | `mustBeInteger, mustBePositive` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Artifacts` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  M = syntheticModel(S, D, Fs, nSamp, nCh) draws, from the current random
  stream, the spike times of design D for a recording of nSamp samples
  at Fs on nCh channels, with the events of schedule S
  (syntheticTaskSchedule), over D's white noise and sine.
  makeSyntheticRecording writes M; the app's Synthetic tab previews it,
  so a preview shows the spikes that are then written (same seed, same
  model).

  Clocks (see documentation/README.md, "Time and indexing conventions"):
  S.events and the trial Onset / Offset are seconds with t = row/Fs, as
  readers return them (row = round(t * Fs)); an edge at row r happened at
  (r - 1)/Fs, which is where responses are aligned (plus their latency),
  and sample row r of the signal lies at (r - 1)/Fs. A line already on at
  the first sample has no onset there, one still on at the last sample
  no offset.

  Options
    Artifacts   true: a noise burst (22 % in) and a saturating step (63 % in)

  M fields
    Fs, nSamp, nCh, duration, lineNames, trialLine, design (D)
    rows          struct: line -> [k x 2] 1-based [first last] ON rows
                  (overlapping intervals merged, clipped to the recording)
    trialRows     [nTrials x 2] each trial's rows, NaN outside the recording
    units         struct array: id (0-based), name, peakChannel,
                  amplitudeUV, baselineHz, event, edge, gain, latencyMs,
                  durationMs, parameter, modulation ("driven" |
                  "suppressed" | "none"), samples (1-based rows of the
                  spikes' troughs), template ([nt x nCh] uV, zero off its
                  channel), and per event: eventTimes (s), starts
                  (eventTimes + latency, s), eventScale (0..1), eventTrial
    lfp           struct array: the LFP row's values plus gain (1 x nCh:
                  1 on its channel(s), else 0) and per event eventTimes,
                  starts, eventScale, eventTrial
    artifacts     [k x 2] rows; artifactKinds ("burst" | "saturate")
    nt, p0        template length and the trough's row in it
    signal(s0, n)     [n x nCh] uV of rows s0+1 .. s0+n (fresh noise each call)
    expectedRate(u, tau, idx)   mean model rate (Hz) of unit u at TAU s
                      from its events IDX (default all)
    componentWave(c, tau, idx)  mean waveform (uV, gain 1) of LFP
                      component c at TAU s from its events IDX

  See also makeSyntheticRecording, SyntheticDesign, syntheticTaskSchedule.
```

</details>

### syntheticTaskSchedule

```matlab
S = syntheticTaskSchedule(opts)
```

The built-in AM-detection task as a synthetic-recording schedule.

Source: [pipeline/syntheticTaskSchedule.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/syntheticTaskSchedule.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `NumTrials` | `(1,1) double` | `12` | `mustBeInteger, mustBeGreaterThanOrEqual(opts.NumTrials, 4)` |
| `Scenario` | `(1,1) string` | `"clean"` | `mustBeMember(opts.Scenario, ["clean" "late-start" "early-stop" "spurious"])` |

<details><summary>Help text</summary>

```text
  S = syntheticTaskSchedule(Name=Value) draws (from the current random
  stream) the trials of an Epsych2 AM-detection session and the six
  digital lines of the lab's rig while it runs, in RHX order: Trough
  (nose pokes), Platform, Stim, InTrial (the trial line), RespWindow,
  Commutator (never active). Scenario says how the recording covers the
  session (see makeSyntheticRecording). Times are seconds on the
  recording's clock (0 = its first sample); intervals outside the
  recording are clipped or dropped when it is written.

  Options
    NumTrials   12 (at least 4)
    Scenario    "clean" | "late-start" | "early-stop" | "spurious"

  S fields (the schedule every synthetic recording is written from)
    kind          "task"
    lineNames     the six lines, in bit order
    trialLine     "InTrial"
    events        struct: line -> [k x 2] seconds [on off]
    duration      recording length (s)
    trials        table, one row per Epsych2 trial: Onset, Offset (s, the
                  InTrial interval; outside the recording when the
                  scenario cut it) and the numeric parameters (TrialType,
                  Depth, StimDelay, ..., RespCode, RespLatency)
    Data          the Epsych2 Data struct array (computerTimestamp still
                  to be set from trialEnd, when the start time is known)
    Info          [] (makeSyntheticRecording writes it)
    trialEnd      [nTrials x 1] each trial's end, s after the session start
    sessionLead   65: the session starts this long before the recording
    scenario, expectedCuts (trials / intervals [start end])

  See also makeSyntheticRecording, syntheticModel, SyntheticDesign.
```

</details>

### benchmarkDetection

```matlab
R = benchmarkDetection(opts)
```

Score spike and artifact detection against synthetic ground truth.

Source: [pipeline/benchmarkDetection.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/benchmarkDetection.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Folder` | `(1,1) string` | `""` |  |
| `Keep` | `(1,1) logical` | `false` |  |
| `Seeds` | `(1,:) double` | `1:2` | `mustBeInteger, mustBeNonnegative` |
| `NumTrials` | `(1,1) double` | `8` | `mustBeInteger, mustBeGreaterThanOrEqual(opts.NumTrials, 4)` |
| `NumChannels` | `(1,1) double` | `8` | `mustBeInteger, mustBePositive` |
| `AmplitudesUV` | `(1,:) double` | `[40 60 90 140 200]` | `mustBePositive` |
| `Channels` | `(1,:) double` | `[]` | `mustBeInteger, mustBePositive` |
| `RateHz` | `(1,1) double` | `10` | `mustBePositive` |
| `NoiseUV` | `(1,1) double` | `10` | `mustBeNonnegative` |
| `SineUV` | `(1,1) double` | `100` | `mustBeNonnegative` |
| `Format` | `(1,1) string` | `"traditional"` |  |
| `DetectOptions` | `(1,1) struct` | `EphysPipelineConfig.detectOptions(EphysPipelineConfig.defaults("Spikes"))` |  |
| `ArtifactConfig` | `(1,1) struct` | `EphysDataset.defaultArtifactConfig()` |  |
| `ToleranceMs` | `(1,1) double` | `0.5` | `mustBePositive` |
| `DuplicateMs` | `(1,1) double` | `3` | `mustBePositive` |
| `VisibleFraction` | `(1,1) double` | `0.5` | `mustBePositive` |
| `MarginMs` | `(1,1) double` | `2` | `mustBeNonnegative` |
| `HighSNR` | `(1,1) double` | `6` | `mustBePositive` |
| `ReportFile` | `(1,1) string` | `""` |  |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  R = benchmarkDetection(Name=Value) writes synthetic recordings
  (makeSyntheticRecording) whose truth is known - every unit's spike rows
  and template on every site, every artifact period - runs the spike
  detector (EphysDataset.detectSpikes over the whole recording) and the
  automatic artifact detector (EphysDataset.analyzeArtifacts) on them,
  and scores both against that truth.

  The recordings: units of the given trough amplitudes (raw; the
  generator puts each unit on its channel only), firing without events
  at RateHz, over the generator's background (white noise and a 2 Hz
  sine, see SyntheticDesign) and its two artifacts (a 150 ms burst and a
  400 ms saturating step).

  Spikes. The true artifact periods are erased first (detectSpikes'
  ArtifactIntervals), so the two detectors are scored apart; true spikes
  and detections within MarginMs of an artifact period are left out.
    per unit, on its peak channel:
      recall       its spikes with a detection within ToleranceMs
      snr          its template's trough, band-passed as detection does,
                   over the channel's noise level (info.noise; NaN for the
                   "percentile" and "absolute" methods)
    per channel, each detection is one of:
      matched      within ToleranceMs of a spike of a unit visible there
                   (template trough at least VisibleFraction x the
                   channel's threshold)
      duplicate    not matched, but within DuplicateMs of such a spike: a
                   second crossing of the same spike (the band-passed
                   waveform's later lobes, past MinPeriodMs)
      isolated     neither: a noise crossing
    precision = matched / all detections; duplicateHz, isolatedHz per
    second of scored recording; duplicatesPerSpike per visible spike.
  Artifacts (analyzeArtifacts with ArtifactConfig, Enabled):
    per true period: found (a detected interval overlaps it), coverage
    (the fraction of it detected), onsetMs / offsetMs (detected minus
    true edge; negative = earlier); falseArtifacts lists the detected
    intervals that overlap no true period.

  Options
    Folder          where to write the recordings (default: a new folder
                    under tempdir, removed at the end unless Keep)
    Keep            false: true keeps the recordings
    Seeds           1:2, one recording per seed
    NumTrials       8: the recording's length in trials of the built-in
                    task (makeSyntheticRecording)
    NumChannels     8 (one shank of 25 um pitch, makeSyntheticProbe)
    AmplitudesUV    [40 60 90 140 200]: one unit per entry
    Channels        their peak channels (default: spread over the
                    channels, the largest unit last)
    RateHz          10
    NoiseUV         10: RMS of the white noise (SyntheticDesign.NoiseUV)
    SineUV          100: the 2 Hz sine (SyntheticDesign.SineUV)
    Format          "traditional" (default: 30 s *.rhd files, which are
                    the detectors' chunks) | any makeSyntheticRecording format
    DetectOptions   detectSpikes options (default: the pipeline's,
                    EphysPipelineConfig.detectOptions of the default
                    Spikes section). A Coincidence other than "none"
                    takes the sites from SitePositions when given, else
                    from the recording's probe; the synthetic recording
                    has none, so every coincident copy is kept, as the
                    Spikes step does without a probe (settings.coincidence)
    ArtifactConfig  EphysDataset artifact settings (default:
                    EphysDataset.defaultArtifactConfig, Enabled)
    ToleranceMs     0.5    DuplicateMs  3    VisibleFraction  0.5
    MarginMs        2
    HighSNR         6: summary.recallHighSNR is the lowest recall of the
                    units at or above this SNR
    ReportFile      "": write R as JSON here (writeJsonFile)
    ProgressFcn     ProgressFcn(message)

  R fields
    units      table: seed, unit, channel, amplitudeUV, snr, thresholdUV,
               spikes, detected, recall
    channels   table: seed, channel, detections, matched, duplicates,
               isolated, precision, visibleSpikes, duplicatesPerSpike,
               duplicateHz, isolatedHz, thresholdUV, noiseUV
    artifacts  table: seed, kind, startS, endS, found, intervals,
               coverage, onsetMs, offsetMs
    falseArtifacts  table: seed, startS, endS
    summary    recallHighSNR, recallByUnit (mean over seeds), precision,
               maxDuplicatesPerSpike, maxIsolatedHz, artifactRecall,
               artifactMinCoverage, artifactMaxEdgeMs, falseArtifacts
    settings   the options used, with coincidence: per seed, the
               Coincidence detection ran with (applied) and why it
               differs from the one asked for (note, "" when it does not);
               provenance (ephysProvenance)

  See also test_DetectionBenchmark, makeSyntheticRecording,
  EphysDataset.detectSpikes, EphysDataset.analyzeArtifacts.
```

</details>

### probeMapProblems

```matlab
problems = probeMapProblems(probe)
```

Why Kilosort4 could not read a probe map, when it could not.

Source: [pipeline/probeMapProblems.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/probeMapProblems.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `probe` |  | *(required)* |  |

<details><summary>Help text</summary>

```text
  PROBLEMS = probeMapProblems(PROBE) checks PROBE, a Kilosort4 probe .json
  file or its decoded struct, against what kilosort.io.load_probe and
  run_kilosort (Kilosort 4.1.7) read from a JSON probe, and returns one
  line per problem as a string column, empty when Kilosort4 reads the
  probe. Every problem here fails inside Kilosort4, some only after the
  .bin has been written, so EphysDataset.runKilosort refuses such a probe
  before writing anything (EphysDataset:runKilosort:BadProbe), writeProbeMap
  refuses to write one, and the Probe tab and DatasetTracker.probeMeta flag
  it.

  A probe map is a JSON object with
    chanMap   the 0-based .bin row of every site (integers)
    xc, yc    the site positions in um
    kcoords   the shank of every site (all 0 on a single shank). Kilosort4
              places templates per shank and has no default for the field.
    n_chan    the total channel count, a positive integer
    notes     optional text
  chanMap, xc, yc and kcoords are finite numeric vectors of one and the
  same length, at least one site. Any other field must not be a list:
  Kilosort4 reads every JSON array in the file as one value per site, so a
  list of site names, say, stops the probe loading. Text, a number and a
  nested object are left alone.

  A one-site map decodes to scalars in MATLAB, which this check cannot tell
  from bare numbers in the file; writeProbeMap writes every site array as a
  JSON list, which is what Kilosort4 needs.

  See also writeProbeMap, EphysDataset.runKilosort, DatasetTracker.probeMeta.
```

</details>

### writeProbeMap

```matlab
writeProbeMap(file, probe)
```

Write a Kilosort4 probe map .json.

Source: [pipeline/writeProbeMap.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/writeProbeMap.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |
| `probe` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  writeProbeMap(FILE, PROBE) writes the probe struct PROBE (chanMap, xc,
  yc, kcoords, n_chan and an optional notes; see probeMapProblems) to FILE
  as pretty-printed JSON through writeJsonFile (atomic). The site arrays
  are written as JSON lists whatever their length: jsonencode alone writes
  a one-element array as a bare number, which Kilosort4 rejects (it wants
  a list per site array), so a one-site probe, or a derived probe with one
  channel left after EphysDataset.runKilosort's exclusions, would not load.
  The fields are written in the order notes, chanMap, xc, yc, kcoords,
  n_chan, then any others.

  A probe Kilosort4 could not read is refused (writeProbeMap:BadProbe, the
  message lists the problems) and FILE is left as it is.

  Every probe map written from MATLAB goes through here: makeSyntheticProbe,
  ProbeDesignerApp (Save) and EphysDataset.runKilosort (the derived
  _excluded probe). probe_tool.py writes its own JSON from Python, where
  json.dump writes lists whatever their length.

  See also probeMapProblems, writeJsonFile, EphysDataset.runKilosort.
```

</details>

### siteNeighbors

```matlab
[neighbors, nb] = siteNeighbors(pos, radiusUm)
```

Which sites lie within a distance of each other on the probe.

Source: [pipeline/siteNeighbors.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/siteNeighbors.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `pos` | `(:,2) double` | *(required)* |  |
| `radiusUm` | `(1,1) double` | *(required)* | `mustBeNonnegative` |

<details><summary>Help text</summary>

```text
  [NEIGHBORS, NB] = siteNeighbors(POS, RADIUSUM) takes the sites' [x y]
  positions in um, POS [n x 2] (NaN = off the probe), and returns
  NEIGHBORS {1 x n}, the sites within RADIUSUM of each (ascending, the site
  itself not among them), and NB [n x n] logical, the same as a symmetric
  matrix. The distance is the true one between the sites' xc / yc,
  whatever their shank (kcoords); a site off the probe has no neighbors.
  The rule EphysDataset.detectSpikes' Coincidence uses, and what
  SpikeNeighborsDialog draws.

  See also EphysDataset.detectSpikes, EphysDataset.channelLayout, SpikeNeighborsDialog.
```

</details>

### folderReachable

```matlab
[ok, why] = folderReachable(folder, timeout)
```

Whether a folder is there, without hanging on a network share that does not answer.

Source: [pipeline/folderReachable.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/folderReachable.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `folder` | `(1,1) string` | *(required)* |  |
| `timeout` | `(1,1) double` | `5` | `mustBePositive` |

<details><summary>Help text</summary>

```text
  [OK, WHY] = folderReachable(FOLDER, TIMEOUT) is isfolder(FOLDER), except
  that a folder on a network share (a \\server path, or on Windows a
  mapped network drive) is looked for in the background (backgroundPool)
  for at most TIMEOUT seconds (default 5): a share that has gone away can
  hold isfolder for a minute or more. WHY says why OK is false: "no
  folder is set", "it was not found" or "it did not answer within 5 s"
  ("" when OK). The apps check a project root this way before their
  startup scan (EphysPipelineApp, EphysFigGenApp.openConfigFile).

  See also isfolder, backgroundPool.
```

</details>

### listTree

```matlab
D = listTree(root, recursive, opts)
```

Files under a folder, listing each sub-folder once.

Source: [pipeline/listTree.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/listTree.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `root` | `(1,1) string` | *(required)* |  |
| `recursive` | `(1,1) logical` | `true` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Pattern` | `(1,:) string` | `string.empty(1, 0)` |  |

<details><summary>Help text</summary>

```text
  D = listTree(ROOT) is the dir struct (a column) of every file under
  ROOT, its sub-folders included; listTree(ROOT, false) lists only the
  files directly in ROOT. Folders are not returned. A ROOT that is not a
  folder gives an empty struct.

  Hidden folders (a name starting with ".", e.g. phy's ".phy" caches or
  ".git") are not entered: no recording or pipeline output lives there,
  and phy alone leaves hundreds of cache folders per sorting.

  One walk serves every file name: filter D with matchFiles rather than
  walking again per pattern. dir(fullfile(ROOT, '**', PATTERN)) walks the
  whole tree for each pattern, which over a network share costs tens of
  seconds a walk.

  Options
    Pattern  dir wildcards ("*.rhd", "recording.json"); keeps the files
             whose name matches any of them (see matchFiles). Default:
             every file.

  See also matchFiles, dir.
```

</details>

### matchFiles

```matlab
D = matchFiles(D, patterns)
```

The entries of a dir struct whose name matches a wildcard.

Source: [pipeline/matchFiles.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/matchFiles.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `D` | `struct` | *(required)* |  |
| `patterns` | `(1,:) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  D = matchFiles(D, PATTERNS) keeps the elements of the dir struct D
  whose name matches any of the dir wildcards PATTERNS ("*" any run of
  characters, "?" one character), matched against the whole name and
  ignoring case on Windows, as dir does there.

  See also listTree, dir.
```

</details>

### useCarasLabDB

```matlab
found = useCarasLabDB()
```

Put the CarasLabDB checkout (the labclient package) on the MATLAB path when it is not.

Source: [pipeline/useCarasLabDB.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/useCarasLabDB.m)

<details><summary>Help text</summary>

```text
  FOUND = useCarasLabDB() looks for the repository that holds the shared
  lab database client (its +labclient and @CarasLabDB folders) in, in
  order: the folder the environment variable CARASLABDB_DIR names, a
  folder CarasLabDB beside this repository's folder, and one next to
  the folder above that. Where it finds one it adds that folder (only that
  folder: the repository has nothing else to put on the path) and returns
  true. It does nothing, and returns the answer, when the package is
  already there. LabBridge calls it once, before it says the client is
  missing.

  See also LabBridge, addpath_nogit.
```

</details>

### addToManifest

```matlab
c = addToManifest(target, varargin)
```

Add your own fields to a dataset's manifest.

Source: [pipeline/addToManifest.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/addToManifest.m)

<details><summary>Help text</summary>

```text
  addToManifest(TARGET, Name=Value, ...) writes each Name and Value to the
  "custom" block of the dataset's <Name>_manifest.json and changes nothing
  else but the file's "updated" time. A name already there gets the new
  value; the block's other fields stay.
  addToManifest(TARGET, S) takes the fields from the scalar struct S, and
  addToManifest(TARGET, S, Name=Value, ...) adds the pairs to them; a pair
  wins over a field of S with its name.
  C = addToManifest(...) returns the whole block as it now stands; a cell
  array of them, one per dataset, for an array of datasets.

  TARGET is one of
    an EphysDataset  a manifest is written first when it has none yet; an
                     array adds to each, and an empty one does nothing
    a folder         holding one dataset manifest (session_manifest.json,
                     the Copy tab's, does not count)
    a file           the manifest itself

  A field of S replaces the field of its name whole: a nested struct is not
  merged with the one already in the file.

  Each name must be a valid MATLAB field name. A value is anything
  jsonencode takes: numbers, text, logicals, structs, cells. It comes back
  as jsondecode returns it, so a row vector reads as a column and a
  string array as a cell column, and NaN is written as null, which reads
  as [].

  Only the custom block and the "updated" time change: the block is
  spliced into the file's text, so nothing else in the file is decoded and
  encoded again (a null stays null, a list of one stays a list). A dataset
  holds the block as its Custom property: applyManifest reads it and
  writeManifest writes it, and writeManifest also reads back a block
  added since the object last read or wrote the file, so a Scan, a
  pipeline step or the app keeps what a script added, also while the app
  has the dataset open. No step reads it. To read it back:
    m = EphysDataset.readManifest(file);  m.custom

  The manifest counts in outputsStamp, so a dataset's results in a
  DatasetRuns folder are computed again after this, as after a tag edit.

  Errors (nothing is written): addToManifest:BadInput, :BadValue,
  :NotFound (no such file or folder), :NoManifest, :Ambiguous (a folder of
  several manifests: name the file), :Unreadable (not JSON, an unknown
  schema, or a custom field that is not an object). An array of datasets is
  read through first, so one bad manifest stops them all.

  Example
    info.surgeon = "DS";
    info.depth_um = 1200;
    addToManifest("D:\EPHYS\subjA\subjA_260101_120000", info);
    addToManifest(P.Datasets, info, batch="pilot");

  See also EphysDataset.writeManifest, EphysDataset.readManifest,
  ManifestViewerApp, TagSet.
```

</details>

### writeManifestTags

```matlab
tags = writeManifestTags(target, tags)
```

Write a dataset's tags into its manifest, without the dataset.

Source: [pipeline/writeManifestTags.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/writeManifestTags.m)

<details><summary>Help text</summary>

```text
  TAGS = writeManifestTags(TARGET, TAGS) makes TAGS the dataset's tag set:
  the top-level "tags" array of its <Name>_manifest.json. TAGS is
  anything TagSet.require takes (a string array, a cellstr, {} or "" for
  none). The set written comes back as TagSet keeps it: unique, sorted,
  lowercase, {} when empty.

  TARGET is one of
    a file           the manifest itself
    a folder         holding one dataset manifest (session_manifest.json,
                     the Copy tab's, does not count)
    an EphysDataset  its Tags are set and its manifest written
                     (writeManifest), so the object and the file agree

  For a file or a folder only the tags and the "updated" time change: the
  new array is spliced into the file's text, as addToManifest splices its
  custom block, so nothing else is decoded and encoded again and no
  recording is needed (the outputs copied to another disk keep their
  manifest beside them). It is how DatasetBrowser edits tags. An app or a
  project holding the dataset reads the new tags back the next time it
  writes the manifest (EphysDataset.writeManifest), unless it changed the
  dataset's tags itself since it last read the file; a scan
  (applyManifest) reads them too.

  The manifest counts in outputsStamp, so a dataset's results in a
  DatasetRuns folder are computed again after this, as after a tag edit
  in the pipeline app.

  Errors (nothing is written): TagSet:Invalid (a tag breaks the rules),
  TagSet:TooMany (more than TagSet.MaxTags), writeManifestTags:BadInput,
  :NotFound (no such file or folder), :NoManifest, :Ambiguous (a folder of
  several manifests: name the file), :Unreadable (not JSON or an unknown
  schema), :NotWritten (an EphysDataset whose manifest could not be
  written; writeManifest warns why).

  Example
    writeManifestTags("S:\outputs\subjA_260101_120000", ["ofc" "cohort-3"]);
    t = TagSet.add(outputTags(out), "pilot");
    writeManifestTags(out.ManifestFile, t);

  See also TagSet, outputTags, addToManifest, EphysDataset.writeManifest,
  DatasetBrowser.setTags.
```

</details>

### writeManifestVariables

```matlab
[s, added] = writeManifestVariables(target, opts)
```

Set, change or remove a dataset's variables in its manifest, logging each change.

Source: [pipeline/writeManifestVariables.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/writeManifestVariables.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `target` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Name` | `string` | `strings(0, 1)` |  |
| `Value` |  | `[]` |  |
| `Label` | `string` | `strings(0, 1)` |  |
| `Units` | `string` | `strings(0, 1)` |  |
| `Description` | `string` | `strings(0, 1)` |  |
| `Remove` | `string` | `strings(0, 1)` |  |
| `Set` |  | `[]` |  |
| `Renamed` | `string` | `strings(0, 2)` |  |

<details><summary>Help text</summary>

```text
  writeManifestVariables(TARGET, Name=N, Value=V, Label=, Units=, Description=)
  sets one variable: N a valid MATLAB name (probeDepth), V a number or
  text. A new variable takes Label (default: made from the name,
  "Probe Depth"), Units and Description ("" when not given); an existing
  one keeps the label, units and description not given.
  writeManifestVariables(TARGET, Remove=NAMES) removes those variables
  (a name that is not there is ignored).
  writeManifestVariables(TARGET, Set=S) makes S the whole set (a struct
  of entries, DatasetVariables.entry; struct() removes them all), as the
  variable dialog does; Renamed= ([k x 2] string, old name then new)
  logs those as renamed rather than removed and created.
  Name and Remove may be given together (Remove applies first); Set
  goes alone.

  [S, ADDED] = writeManifestVariables(...) returns the set as written
  and the history rows added (DatasetVariables.update). Each change is
  logged in the manifest's "variable_history" with the time, what
  changed and the user (created, updated, renamed, removed); a request
  that changes nothing writes nothing.

  TARGET is one of
    a file           the manifest itself
    a folder         holding one dataset manifest (session_manifest.json,
                     the Copy tab's, does not count)
    an EphysDataset  its variables are set (setVariables) and its
                     manifest written (writeManifest), so the object and
                     the file agree
  For a file or a folder only "variables", "variable_history" and
  "updated" change: they are spliced into the file's text, as
  writeManifestTags splices the tags, so nothing else is decoded and
  encoded again and no recording is needed. An app or a project holding
  the dataset reads them back the next time it writes the manifest
  (EphysDataset.writeManifest merges them, variable by variable); a scan
  (applyManifest) reads them too.

  The manifest counts in outputsStamp, so a dataset's results in a
  DatasetRuns folder are computed again after this, as after a tag edit.

  Errors (nothing is written): DatasetVariables:BadName, :BadLabel,
  :BadValue, :BadUnits, :BadDescription, :Duplicate,
  writeManifestVariables:BadInput, :NotFound (no such file or folder),
  :NoManifest, :Ambiguous (a folder of several manifests: name the file),
  :Unreadable (not JSON or an unknown schema), :NotWritten (an
  EphysDataset whose manifest could not be written; writeManifest warns
  why).

  Example
    out = "S:\outputs\subjA_260101_120000";
    writeManifestVariables(out, Name="probeDepth", Value=1200, ...
        Label="Probe Depth", Units="µm", Description="Tip depth below the pia");
    writeManifestVariables(out, Name="probeDepth", Value=1250);   % an update, logged
    writeManifestVariables(out, Remove="probeDepth");

  See also DatasetVariables, VariableDialog, EphysDataset.setVariables,
  writeManifestTags, ManifestViewerApp.
```

</details>

### readJsonFile

```matlab
s = readJsonFile(file, opts)
```

Read and decode a JSON file.

Source: [pipeline/readJsonFile.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/readJsonFile.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `ErrorOnFail` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  S = readJsonFile(file) returns jsondecode(fileread(file)).

  Options
    ErrorOnFail  logical (default true). When false, any read or parse
                 failure returns [] instead of raising.

  Error identifiers: readJsonFile:NotFound, readJsonFile:BadJson.

  Note that jsondecode collapses one-element arrays to scalars and lists
  of one string to a char row; callers that know each field's expected
  type (e.g. EphysPipelineConfig.normalizeSection) restore shapes.
  Strings written by writeJsonFile(NonFinite="string") come back as the
  strings "Inf"/"-Inf"/"NaN"; convert them where the field is numeric.

  See also writeJsonFile, jsondecode.
```

</details>

### writeJsonFile

```matlab
writeJsonFile(file, s, opts)
```

Write a struct as pretty-printed JSON, atomically.

Source: [pipeline/writeJsonFile.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/writeJsonFile.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |
| `s` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `NonFinite` | `(1,1) string` | `"null"` | `mustBeMember(opts.NonFinite, ["null","string"])` |
| `Pretty` | `(1,1) logical` | `true` |  |
| `Text` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  writeJsonFile(file, s) encodes S with jsonencode (PrettyPrint when the
  MATLAB release supports it), writes it to a temporary file next to FILE and
  renames it into place, so a crash mid-write never leaves a truncated JSON
  file behind.

  Options
    NonFinite  "null" (default) | "string"
               jsonencode turns Inf/-Inf/NaN into null. With "string" they
               are written as the strings "Inf", "-Inf" and "NaN" instead so
               they survive a round trip; the reader (e.g. a config class
               that knows each field's type) turns them back into numbers.
    Pretty     logical (default true)
    Text       logical (default false). true: S is JSON text already
               (a string or char row), written as it is, with the same
               atomic rename. addToManifest changes one block of a
               manifest this way, so the rest of the file is never
               decoded and encoded again.

  Errors with identifier writeJsonFile:CannotWrite when the file cannot be
  written. See also readJsonFile, jsonencode.
```

</details>

### stringifyNonFinite

```matlab
v = stringifyNonFinite(v)
```

Replace non-finite numbers with "Inf" / "-Inf" / "NaN" strings.

Source: [pipeline/stringifyNonFinite.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/stringifyNonFinite.m)

<details><summary>Help text</summary>

```text
  V = stringifyNonFinite(V) recurses into structs (struct arrays too) and
  cells. A numeric vector holding at least one non-finite value becomes a
  cell array (each element a number or a string), which jsonencode writes
  as a JSON array of mixed numbers and strings; a matrix becomes a cell
  column of its rows, each a numeric row or a cell row, so it is written
  as a list of lists ([[1,"NaN"],[3,4]]) as the matrix itself is.
  jsonencode would write them as null, which does not survive a round trip; a reader that knows
  each field's type (EphysPipelineConfig.normalizeSection) turns the
  strings back into numbers.

  writeJsonFile(..., NonFinite="string") applies it; so does the
  provenance written into JSON outputs (ephysProvenance).

  See also writeJsonFile, ephysProvenance.
```

</details>

### readNPY

```matlab
[data, shape] = readNPY(filename, opts)
```

Read a little-endian NumPy .npy array (numeric, bool or unicode text).

Source: [pipeline/readNPY.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/readNPY.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `filename` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Range` | `(1,2) double` | `[NaN NaN]` |  |

<details><summary>Help text</summary>

```text
  DATA = READNPY(FILENAME) reads a NumPy array file written by Kilosort4 /
  phy (spike_times.npy, spike_clusters.npy, templates.npy, ...) and returns
  it as a MATLAB array of the matching shape and class. The common dtypes are
  supported (int/uint 8..64, float32/64, bool, and fixed-width unicode
  '<Un', returned as a string array) in either C or Fortran order.
  Numeric data is assumed little-endian, which is what NumPy writes on x86.

  [DATA, SHAPE] = READNPY(FILENAME) also returns the shape recorded in the
  .npy header (a 1-D array is reported as [n 1]).

  The values are returned in the file's own class; cast with DOUBLE() when
  you need to do arithmetic (spike sample indices are int64).

  DATA = READNPY(FILENAME, Range=[FIRST LAST]) reads only elements
  FIRST..LAST (1-based, LAST clipped to the array length) of a 1-D array
  as a column, seeking past the rest; SHAPE is still the whole array's.
  Range=[1 0] reads nothing and just returns the shape, of an array of
  any shape.

  FILENAME may also be the id of a file open for reading ('l' machine
  format) positioned at the start of an array, e.g. a member stored in a
  .npz (readNPZ); the file is left open.

  See also EphysPipelineApp.loadReviewResults, ChronuxDataset.spikes, readNPZ.
```

</details>

### writeNPY

```matlab
nBytes = writeNPY(filename, data, descr, opts)
```

Write a numeric, logical or text array as a little-endian NumPy .npy file.

Source: [pipeline/writeNPY.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/writeNPY.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `filename` |  | *(required)* |  |
| `data` |  | *(required)* |  |
| `descr` | `(1,1) string` | `""` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Shape` | `(1,1) string` | `"auto"` | `mustBeMember(opts.Shape, ["auto" "full" "vector" "scalar" "transpose"])` |

<details><summary>Help text</summary>

```text
  writeNPY(filename, data) writes DATA in C order with a dtype inferred
  from its class (int8..int64, uint8..uint64, single, double, logical;
  string / char / cellstr as fixed-width unicode '<Un', n the longest
  text, BMP characters only).
  writeNPY(filename, data, descr) forces the NumPy dtype string, e.g.
  '<i8', '<i4', '<f4', '<f8', '<u2', '|b1'; DATA is cast to it.

  A vector is written as a 1-D array of shape (n,); an N-D array keeps its
  MATLAB shape (a, b, c, ...) and is stored in C order, so readNPY (and
  NumPy) return the same array back. This is the writer counterpart of
  READNPY; it exists so tests and tools can build phy / Kilosort4 fixtures
  (spike_times.npy, templates.npy, ...) without NumPy.

  Shape=... says how the MATLAB shape maps to NumPy's:
    "auto"       (default) a vector 1-D, anything else its full shape
    "full"       the full MATLAB shape, so a [1 x 2] row stays (1, 2)
    "vector"     1-D (n,) whatever the shape
    "scalar"     0-d, shape (); DATA must hold one element
    "transpose"  a 2-D DATA written as DATA.' (shape (columns, rows))
                 without forming the transpose: its column-major bytes
                 are the transpose's C order
  FILENAME may also be the id of a file open for writing (fopen with
  'ieee-le'): the array is written at the current position and the file
  is left open. NBYTES is the number of bytes written.

  See also readNPY, writeNPZ.
```

</details>

### readNPZ

```matlab
S = readNPZ(file, vars)
```

Read a NumPy .npz archive into a struct.

Source: [pipeline/readNPZ.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/readNPZ.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |
| `vars` | `(1,:) string` | `string.empty(1,0)` |  |

<details><summary>Help text</summary>

```text
  S = readNPZ(FILE) returns one field per <name>.npy member of FILE, read
  by readNPY (numeric, bool and unicode text arrays; a 0-d array comes
  back as a scalar, a 1-D array as a column). Members that are not .npy
  are skipped.
  S = readNPZ(FILE, VARS) returns only the members named in VARS.

  Stored members (numpy.savez, writeNPZ) are read in place from the
  archive, so reading one small member of a large file is quick; an
  archive with compressed members (numpy.savez_compressed) is extracted
  to a temporary folder first. zip64 archives are read.

  See also writeNPZ, readNPY.
```

</details>

### writeNPZ

```matlab
info = writeNPZ(file, S, opts)
```

Write the fields of a struct as a NumPy .npz archive.

Source: [pipeline/writeNPZ.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/writeNPZ.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |
| `S` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Shapes` | `(1,1) struct` | `struct()` |  |
| `Descr` | `(1,1) struct` | `struct()` |  |
| `Zip64` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  writeNPZ(FILE, S) writes each field of the scalar struct S as a
  <field>.npy member of FILE (writeNPY), the archive numpy.load reads:
      d = numpy.load(FILE); d["<field>"]
  The archive is uncompressed (as numpy.savez writes it), so writing
  costs the disk time only, and uses zip64 wherever a member or the
  archive passes 4 GB. FILE is written as given: write to a temporary
  name and rename it when a half-written archive must never show.

  writeNPZ(FILE, S, Shapes=T) gives writeNPY's Shape for the fields
  named in struct T ("auto" | "full" | "vector" | "scalar" |
  "transpose"); the others use "auto" (a vector 1-D, anything else its
  full MATLAB shape). Pass "full" for a [k x 2] table that may have one
  row, "vector" for a list that may have one element, "scalar" for a
  0-d value.
  writeNPZ(FILE, S, Descr=T) forces a field's NumPy dtype (writeNPY's
  DESCR), e.g. struct('index', "<i8").

  writeNPZ(FILE, S, Zip64=true) writes zip64 records whatever the sizes
  (to test readers on them without writing 4 GB).

  INFO: file, bytes, members (the .npy names, in field order).

  The member CRCs are computed with java.util.zip.CRC32 (MATLAB's JVM).

  See also writeNPY, readNPZ.
```

</details>

### readNewLines

```matlab
[lines, pos] = readNewLines(file, pos)
```

The whole lines a growing text file has gained since byte POS.

Source: [pipeline/readNewLines.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/readNewLines.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |
| `pos` | `(1,1) double` | `0` | `mustBeNonnegative, mustBeInteger` |

<details><summary>Help text</summary>

```text
  [LINES, POS] = readNewLines(FILE, POS) reads FILE from byte offset POS
  and returns its complete (newline-terminated) lines as a string column,
  with the offset just after the last of them, so the next call resumes
  there. A partial last line waits for the next call. Each line is
  reduced to what a terminal shows: the CR of a CRLF ending is dropped
  (Python on Windows writes CRLF to a redirected stdout), and a line that
  carriage returns overwrite (tqdm progress bars) is reduced to its
  final state. Blank lines are left out. A file that is missing or
  cannot be read gives no lines and POS unchanged.

  The pipeline app streams each background Kilosort4 run's
  ks4_run.log into its status box with it (pollKSRuns).

  See also EphysDataset.sortRunState.
```

</details>

### read_Intan_RHD2000_file_modified

```matlab
D = read_Intan_RHD2000_file_modified(ffn, options)
```

Source: [pipeline/read_Intan_RHD2000_file_modified.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/read_Intan_RHD2000_file_modified.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `ffn` | `(1,1) string` | *(required)* | `mustBeFile` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Verbosity` | `(1,1) string` | `"high"` | `mustBeMember(options.Verbosity,["silent","high"])` |
| `Notch` | `(1,1) logical` | `true` | false: amplifier data as stored, without the software notch |

### ephysVersion

```matlab
info = ephysVersion()
```

The version of this code: its release number and git checkout.

Source: [pipeline/ephysVersion.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/ephysVersion.m)

<details><summary>Help text</summary>

```text
  INFO = ephysVersion() returns a struct with
    Version     the release number, "major.minor.patch", read from the
                VERSION file at the repository root ("" when that file is
                missing or does not hold a major.minor.patch number, with
                the warning ephysVersion:BadVersionFile). Raise it there
                when a release is cut (see CHANGELOG.md).
    Commit      short hash of the commit checked out ("" when git cannot
                tell: a zip download, or no git on the PATH)
    CommitDate  that commit's date, yyyy-MM-dd ("" likewise)
    CommitTime  its time of day, HH:mm, in the committer's time zone
                ("" likewise)
    Branch     the branch checked out ("" when detached or unknown)
    Dirty       true when tracked files have uncommitted changes
    Describe    git describe --tags --always --dirty: the nearest release
                tag, the commits since it and the commit, e.g.
                "v0.1.0-12-g34e8f4a-dirty"; just the commit while no tag
                exists ("" when git cannot tell)
    Folder      the repository folder
    Text        all of it on one line, e.g.
                "0.1.0 (commit 34e8f4a on main, 2026-09-22)"

  The Help menu's About item (showAbout), bug reports (issueReport) and
  the provenance every output records (ephysProvenance) show it.

  See also ephysProvenance.
```

</details>

### ephysUpdateCheck

```matlab
u = ephysUpdateCheck(info, opts)
```

Whether GitHub has a newer version of this code than the one running.

Source: [pipeline/ephysUpdateCheck.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/ephysUpdateCheck.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `info` | `struct` | `ephysVersion()` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Repo` | `(1,1) string` | `"dstolz/ephys_analysis"` |  |
| `Branch` | `(1,1) string` | `"main"` |  |
| `Timeout` | `(1,1) double` | `5` | `mustBePositive` |

<details><summary>Help text</summary>

```text
  U = ephysUpdateCheck() compares this copy (ephysVersion) with the main
  branch of the repository on GitHub and returns a struct with
    State     "newer"   GitHub's main has commits this copy lacks (or,
                        without git, a higher release number)
              "current" nothing on GitHub is newer
              "unknown" GitHub could not be asked or could not tell
    Behind    commits on GitHub's main that this copy lacks (NaN when
              unknown)
    Latest    the release number on GitHub's main (VERSION), read only
              when it is newer ("" otherwise)
    Message   one line saying so, for the apps' startup window
  No file changes: nothing is fetched or pulled.

  U = ephysUpdateCheck(INFO) uses INFO from ephysVersion instead of asking
  git again. The apps' startup window (AppSplash) asks once a session, on
  a thread of the backgroundPool, and passes INFO in: git cannot run there.

  Options:
    Repo     "owner/name" on GitHub (default "dstolz/ephys_analysis")
    Branch   the branch compared with (default "main")
    Timeout  seconds to wait for GitHub (default 5)

  The commit is compared by GitHub's compare API; a copy without git (a
  zip download) compares the VERSION file's release number instead. A
  commit that is not on GitHub (one not pushed) is "unknown". Offline, or
  past GitHub's limit of 60 unauthenticated requests an hour, it is
  "unknown" too.

  See also ephysVersion, AppSplash.
```

</details>

### ephysProvenance

```matlab
p = ephysProvenance(opts)
```

What an output records about the code and the run that wrote it.

Source: [pipeline/ephysProvenance.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/ephysProvenance.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Config` |  | `[]` |  |
| `RunId` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  P = ephysProvenance() returns a struct with
    software    "ephys_analysis"
    version     the release number (ephysVersion: the VERSION file)
    commit      the git commit checked out ("" when git cannot tell)
    branch      its branch ("" when detached or unknown)
    dirty       true when tracked files had uncommitted changes, so the
                commit alone does not reproduce the code
    describe    git describe --tags --always --dirty
    code        all of it on one line (ephysVersion().Text)
    matlab      MATLAB's version string; platform (computer), host, user
    created     when P was made, yyyy-MM-ddTHH:mm:ss
    runId       the pipeline run that wrote the output ("" outside a run)
    configFile  the pipeline config's file ("" when none or not saved)
    config      the pipeline config that drove the run, as a plain struct
                (EphysPipelineConfig.toStruct; struct([]) when none):
                EphysPipelineConfig.fromStruct(P.config) rebuilds it

  P = ephysProvenance(Config=CFG, RunId=ID) fills config, configFile and
  runId (EphysPipeline.run passes them to every writer).

  Every output writer stores P: the .mat files in their conversion
  struct (field provenance), the JSON ones (the .bin sidecar,
  settings.json, the NWB notes, run records) as an object with
  non-finite numbers written as strings (provenanceForJson).

  See also ephysVersion, EphysPipeline.run, provenanceForJson.
```

</details>

### provenanceForJson

```matlab
q = provenanceForJson(p)
```

ephysProvenance's struct, ready to write into a JSON file.

Source: [pipeline/provenanceForJson.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/provenanceForJson.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `p` | `(1,1) struct` | *(required)* |  |

<details><summary>Help text</summary>

```text
  Q = provenanceForJson(P) writes non-finite numbers in P (and in its
  config) as the strings "Inf" / "-Inf" / "NaN", as a config file holds
  them, so the config survives jsonencode; an empty config becomes [].

  See also ephysProvenance, stringifyNonFinite.
```

</details>

### platformSupport

```matlab
out = platformSupport(feature, opts)
```

Which features depend on the operating system, and one error for those that cannot run here.

Source: [pipeline/platformSupport.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/platformSupport.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `feature` | `(1,1) string` | `""` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Require` | `(1,1) logical` | `false` |  |
| `ErrorId` | `(1,1) string` | `"platformSupport:Unsupported"` |  |

<details><summary>Help text</summary>

```text
  T = platformSupport() is the support matrix, one row per feature that
  depends on the operating system (documentation/platforms.md shows the
  same table): Feature (the key), Description, Uses (what it relies on),
  Windows, macOS and Linux ("yes": tested there; "untested": the code
  has a path for that platform that has not been run there; "no": not
  available), Alternative (what to do where it is not available) and Here
  (true when it can run on this machine: not "no").
  TF = platformSupport(FEATURE) is Here for one feature.
  platformSupport(FEATURE, Require=true) raises platformSupport:Unsupported
  when FEATURE cannot run here, with a message that names the feature,
  what it uses and the alternative. ErrorId= gives the identifier instead
  (a caller's own, kept for code that catches it).

  Every Windows-only piece checks through here, so on macOS and Linux it
  is a known gap with one kind of message, not a failure deep inside.

  See also openInSystem, copySessions, CopySchedule, runLocalCleanup.
```

</details>

### openInSystem

```matlab
openInSystem(target)
```

Open a folder or file the way the operating system does.

Source: [pipeline/openInSystem.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/openInSystem.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `target` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  openInSystem(TARGET) shows a folder in the file browser, or opens a file
  in its default program: winopen on Windows, open on macOS, xdg-open on
  Linux (in the background). An error (openInSystem:Missing, or
  openInSystem:Failed with the system's message) says why it could not.

  See also platformSupport.
```

</details>

### showAbout

```matlab
msg = showAbout(fig, appName, details)
```

The Help menu's About dialog: which version of the code is running.

Source: [pipeline/showAbout.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/showAbout.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `fig` | `(1,1) matlab.ui.Figure` | *(required)* |  |
| `appName` | `(1,1) string` | *(required)* |  |
| `details` | `(:,1) string` | `string.empty(0, 1)` |  |

<details><summary>Help text</summary>

```text
  showAbout(FIG, APPNAME) opens a dialog on the app window FIG giving
  APPNAME, the version and git checkout (ephysVersion), the repository
  folder and the MATLAB release. "Copy" puts the same text on the
  clipboard, for pasting into a message or an issue.

  showAbout(FIG, APPNAME, DETAILS) adds the lines of the string array
  DETAILS (what is particular to that app) after the MATLAB release.

  MSG = showAbout(...) also returns the text shown.
```

</details>

### styleButton

```matlab
styleButton(b, role)
```

Size and color app buttons by what they do.

Source: [pipeline/styleButton.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/styleButton.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `b` |  | *(required)* |  |
| `role` | `(1,1) string` | `"secondary"` | `mustBeMember(role, ["secondary" "primary" "confirm" "danger" "active" "attention"])` |

<details><summary>Help text</summary>

```text
  styleButton(B) gives the buttons B (push or state buttons) the ordinary
  look: text a size up from MATLAB's default on a light blue-gray face
  that stands out from the gray panel behind it.

  styleButton(B, ROLE) gives them the look of ROLE:
    "secondary"  the ordinary look (the default)
    "primary"    the main action of its tab or panel (Scan, Run this
                 step, Run pipeline): blue with bold white text
    "confirm"    accepts or saves a decision (Approve pairing, Save
                 schedule): green with bold white text
    "danger"     deletes or stops something (Delete files..., Cancel,
                 Stop runs...): red with bold white text
    "active"     a toggle that is on (Mark artifacts): amber, bold
    "attention"  a main action that asks for a press (the analysis app's
                 Preview while the figure is out of date): orange with
                 bold dark text
  Primary, confirm, danger and attention text is larger again. A disabled
  button fades on its own, so the colors need no change for that.

  A button's icon (an .svg file) that has a white twin in a light/ folder
  beside it (analysis/icons/buttons) shows that twin while the text is
  white (primary, confirm, danger) and the dark one otherwise.

  A button in a grid row sized 'fit' grows with its text; in a row of a
  fixed height it keeps that height, so give rows that hold buttons at
  least 26 px (30 px for a tab's main action).

  EphysPipelineApp and EphysFigGenApp give every button the
  ordinary look and list their colored ones in buildUI (styleButtons).
```

</details>

### fitToScreen

```matlab
pos = fitToScreen(pos, opts)
```

A figure position that fits the screen it is on.

Source: [pipeline/fitToScreen.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/fitToScreen.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `pos` | `(1,4) double` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Monitors` | `(:,4) double` | `reshape(groot().MonitorPositions, [], 4)` |  |
| `Primary` | `(1,4) double` | `groot().ScreenSize` |  |

<details><summary>Help text</summary>

```text
  POS = fitToScreen(POS) shrinks POS ([x y width height], pixels, as a
  figure's Position) to its screen less room for the title bar, menus and
  the taskbar, then moves it so the whole window is on that screen. The
  screen is the monitor the window overlaps most (groot's
  MonitorPositions), so a window kept on a second monitor stays there;
  one that overlaps none, as after that monitor was unplugged, goes to the
  primary screen (groot's ScreenSize). A position that already fits is
  returned unchanged. Used for a window's saved or default position, which
  may come from a larger display or another layout.
  Monitors=ROWS ([x y w h] each) and Primary=[x y w h] name the screens
  instead of asking groot (the tests do).
```

</details>

### copyFilesToClipboard

```matlab
copied = copyFilesToClipboard(files)
```

Put files on the Windows clipboard, as File Explorer's Copy does.

Source: [pipeline/copyFilesToClipboard.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/copyFilesToClipboard.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `files` | `string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  COPIED = copyFilesToClipboard(FILES) puts the files FILES (full paths)
  on the clipboard as a file list, ready to paste into a folder, an e-mail
  or a chat, and returns the files the clipboard holds afterwards, read
  back from it: the ones copied, as a column of strings. Files that are
  not there are left out. With none left the clipboard is not touched and
  COPIED is empty. What the clipboard held before is replaced.

  MATLAB's clipboard() takes only text, and the clipboard's file list
  needs a single-threaded apartment, which MATLAB's thread is not, so
  Windows PowerShell (-STA) writes it through .NET's
  System.Windows.Forms.Clipboard. The paths travel in a UTF-8 file, so any
  character in them survives. Only .NET is used in PowerShell: no cmdlet,
  which a PowerShell 7 module path could break.

  Windows only. Errors (copyFilesToClipboard:Failed) when PowerShell
  cannot write the clipboard.

  Example
      copied = copyFilesToClipboard(["C:\data\a_manifest.json" "C:\data\b_manifest.json"]);

  See also EphysPipelineApp.onCopyManifests, clipboard.
```

</details>

### run_all_tests

```matlab
results = run_all_tests(names, opts)
```

Run the test suites of pipeline/ and analysis/ with matlab.unittest.

Source: [pipeline/run_all_tests.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/run_all_tests.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `names` | `(1,:) string` | `string.empty(1, 0)` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Sections` | `(1,:) string` | `string.empty(1, 0)` |  |
| `JUnit` | `(1,1) string` | `""` |  |
| `Coverage` | `(1,1) string` | `""` |  |
| `CoverageXML` | `(1,1) string` | `""` |  |
| `Tag` | `(1,:) string` | `string.empty(1, 0)` |  |
| `ExcludeTag` | `(1,:) string` | `string.empty(1, 0)` |  |
| `ResultsCSV` | `(1,1) string` | `""` |  |
| `DialogWatch` | `(1,1) double` | `0` | `mustBeNonnegative` |

<details><summary>Help text</summary>

```text
  run_all_tests            runs every suite: each function-style test_*.m
                           (as one test of LegacySuiteTest) and each
                           matlab.unittest.TestCase class (test_CopySessions,
                           test_BinaryReader, ...)
  run_all_tests(NAMES)     runs only the named suites (string array or
                           cellstr). A function-style suite that takes
                           sections (TestSections) can be cut down to some:
                           "test_EphysFigGenApp:5i,5j" runs its fixture
                           and the sections 5i and 5j (with the ones they
                           declare they need); "5d" also selects every
                           "5d.*". Single quotes survive every shell:
                           run_all_tests({'test_EphysFigGenApp:5i'})

  Options
    Sections        sections to run in every named function-style suite
                    that takes them (the "suite:ids" form chooses per suite)
    JUnit           file to write a JUnit XML report to, for a CI server
                    ("" = none)
    Coverage        folder to write an HTML code-coverage report of
                    pipeline/ and analysis/ to ("" = none; slow)
    CoverageXML     file to write the same coverage as Cobertura XML to
                    ("" = none; not together with Coverage)
    Tag             run only the TestCase tests with one of these tags
                    (function-style suites have none, so Tag alone runs
                    no function-style suite)
    ExcludeTag      leave out the TestCase tests with one of these tags
                    ("Slow": tests that start other processes for a
                    minute or more; "Benchmark") and the blocks of
                    function-style suites that ask
                    LegacySuiteTest.isExcluded(tag). CI passes none.
    ResultsCSV      file to write the results table to ("" = none),
                    written before the run's final error
    DialogWatch     seconds a dialog may wait for an answer before the run
                    says so (0 = never): one line in the output,
                      [needs you] <dialog> "<window>" | asked by <fn> (<file>:<line>) | test <fn> (<file>:<line>)
                    read by tools\Run-Tests.ps1. A dialog is waiting when
                    the stack holds one of MATLAB's dialogs (questdlg,
                    uiconfirm, uigetfile, ...) or uiwait / waitfor while a
                    modal window is open. Under -batch MATLAB refuses its
                    own blocking dialogs with an error, so there only the
                    apps' modal windows can wait.

  Every app reads and writes its preferences in a temporary file for the
  whole run (AppPrefs.useTemporary), so the run never touches your own
  and two MATLABs can run tests at once. What the readers keep of the
  recording files they read goes to a temporary index too
  (RecordingFileIndex.useTemporary), not this machine's. Each failed check of a
  function-style suite is a failure of its own in the report
  (LegacySuiteTest.checkFailed). The run raises an error at the end when
  any test failed, so it can drive `matlab -batch` and CI:

    matlab -batch "cd('C:\src\ephys_analysis\pipeline'); run_all_tests(JUnit='junit.xml')"

  Tests that assume something this machine lacks (a toolbox, Windows,
  Python) are skipped as Incomplete, not failed.

  Returns a table, one row per suite: Suite, Sections ("" = all), Passed,
  Seconds, Tests, Failed, Skipped, Message.

  See also LegacySuiteTest, TestSections, findTestSuites, AppPrefs.
```

</details>

### findTestSuites

```matlab
out = findTestSuites(opts)
```

The test suites of pipeline/ and analysis/.

Source: [pipeline/findTestSuites.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/findTestSuites.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Kind` | `(1,1) string` | `"all"` | `mustBeMember(opts.Kind, ["all" "function" "class"])` |
| `As` | `(1,1) string` | `"names"` | `mustBeMember(opts.As, ["names" "parameter"])` |

<details><summary>Help text</summary>

```text
  NAMES = findTestSuites() lists every test_*.m in this folder and in the
  repository's analysis folder, in folder then file-name order, as a
  string row vector.

  Options
    Kind  "all" (default) | "function" (the function-style suites, which
          print PASS / FAIL lines and run as LegacySuiteTest) | "class"
          (the matlab.unittest.TestCase classes)
    As    "names" (default) | "parameter": a scalar struct with one field
          per suite holding its name, the form of a TestParameter
          (LegacySuiteTest's Suite)

  See also run_all_tests, LegacySuiteTest.
```

</details>

## Private helpers

| Helper | Folder | Description |
| --- | --- | --- |
| `p = absPath(p)` | `pipeline/@EphysDataset/private` | P as an absolute, canonical path (char). |
| `base = artifactBaseline(obj, plan, chanOrder, filt, det, Fs, ctx)` | `pipeline/@EphysDataset/private` | The recording's own baselines for the artifact detection scores. |
| `r = artifactChunk(obj, chunk, chanOrder, filt, det, Fs)` | `pipeline/@EphysDataset/private` | Detect artifacts in one streaming chunk (worker body). |
| `out = artifactRun(obj, plan, chanOrder, filt, det, Fs, run)` | `pipeline/@EphysDataset/private` | The automatic artifact detection over a streamPlan, as one list. |
| `[score, rmsWindowMs] = artifactScore(X, method, Fs, rmsWindowMs, base)` | `pipeline/@EphysDataset/private` | The per-sample statistic an artifact detection method thresholds. |
| `summary = artifactSummary(res, det, Fs, channelNames, files)` | `pipeline/@EphysDataset/private` | What one automatic artifact detection found, as the Artifacts tab shows it. |
| `bg = backgroundCommand(command, logFile, exitFile, launcher, title)` | `pipeline/@EphysDataset/private` | Wrap COMMAND to run detached with output redirected to LOG. |
| `badReferenceMode(obj, mode)` | `pipeline/@EphysDataset/private` | Error on a common reference MODE other than "none", "car" or "cmr". |
| `X = bridgeRuns(X, on, off, N, center, ctx, w, skip)` | `pipeline/@EphysDataset/private` | Fill each run of rows with a line between its edges (plus noise). |
| `checkProbeChannels(probeFile, nChanBin, who)` | `pipeline/@EphysDataset/private` | Warn when the probe's channel count differs from n_chan_bin. |
| `[primary, eventId, nCopies, neighbors] = coincidentEvents(idx, amp, pos, radiusUm, jitterSamples)` | `pipeline/@EphysDataset/private` | The copies of one spike that neighboring sites detected. |
| `[trials, info, meta] = epocBehavior(obj, store)` | `pipeline/@EphysDataset/private` | Trials of a TDT block from its epocs, shaped like readEpsychSession's. |
| `[iv, given] = explicitIntervals(v)` | `pipeline/@EphysDataset/private` | Resolve an ArtifactIntervals option. |
| `n = highpassPad(hpHz, Fs, tol)` | `pipeline/@EphysDataset/private` | Samples after which the zero-phase high-pass has forgotten an edge. |
| `c = icaCopies(obj)` | `pipeline/@EphysDataset/private` | The extra copies of one chunk a denoised read holds. |
| `[inputs, ch, fp] = icaFingerprint(obj, c, ~)` | `pipeline/@EphysDataset/private` | What decides dataset DS's ICA model. |
| `st = icaInForce(obj)` | `pipeline/@EphysDataset/private` | The ICA state whose projection the denoised reads take, or []. |
| `tf = icaMayApply(obj)` | `pipeline/@EphysDataset/private` | Whether the denoised reads may take an ICA projection, without fitting anything. |
| `[st, loaded] = icaStateAtHand(obj, c, useCache)` | `pipeline/@EphysDataset/private` | Dataset DS's ICA state, held or cached, without fitting. |
| `X = injectSpikes(X, idx, chan, tmpl, peakPos)` | `pipeline/private` | Add tmpl to column chan of X, tmpl(peakPos) landing on each idx. |
| `makePhyFixture(dir0, fs, opts)` | `pipeline/private` | Write a small Kilosort4/phy results folder (test fixture). |
| `file = manifestOf(target, who)` | `pipeline/private` | The manifest file of an EphysDataset, a folder or a file path. |
| `R = mapChunks(fcn, names, opts)` | `pipeline/@EphysDataset/private` | R{i} = fcn(i) for every chunk, serially or on a process pool. |
| `[events, info, changed] = mergeDerivedEvents(events, info, D)` | `pipeline/@EphysDataset/private` | An extract's events with the derived events marked InDataset. |
| `r = noiseChunk(obj, chunk, chanOrder, filt, Fs, reference)` | `pipeline/@EphysDataset/private` | Per-channel noise level of one streaming chunk (worker body). |
| `[pool, nWorkers] = parallelChunkPool(plan, nChan, maxWorkers, copies, who)` | `pipeline/@EphysDataset/private` | Process pool and in-flight cap for mapping PLAN's chunks. |
| `[Y, W] = picardoProgress(X, m, maxiter, tol, lambda_min, ls_tries, iterFcn)` | `pipeline/private` | Picard-O (Picard's picardo.m) with a call at every iteration. |
| `pp = plotPixels(ax)` | `pipeline/private` | The plot box of axes AX, [x y w h] in pixels. |
| `refuseRecordingFiles(obj, targets, who)` | `pipeline/@EphysDataset/private` | Error before a writer would open one of the recording's files. |
| `requireICA(obj, who)` | `pipeline/@EphysDataset/private` | Stop before a step reads the recording when its ICA denoising cannot be used. |
| `[nChanBin, fsVal, binScale, binRef, binLocal] = resolveBinMeta(binFile, opts, obj, who)` | `pipeline/@EphysDataset/private` | n_chan_bin, fs, units per uV and the common reference |
| `in = resolveExportInputs(obj, opts, who)` | `pipeline/@EphysDataset/private` | Input resolution for the export&lt;Format&gt; methods (exportNWB). |
| `ok = setFileModifiedTime(file, t)` | `pipeline/private` | Set a file's modification time (best effort, via Java). |
| `txt = setJsonMember(txt, key, value, who)` | `pipeline/private` | The text of a JSON object with one top-level member's value replaced. |
| `setupTraceAxes(ax)` | `pipeline/private` | Axes for a trace plot or its overview strip. |
| `[M, units] = templateConversion(folder, nC)` | `pipeline/@EphysDataset/private` | X * M puts [nS x nC] whitened Kilosort4 data in UNITS. |
| `writeDat(ffn, data, prec)` | `pipeline/private` | Write a flat little-endian binary .dat file (split-format fixture). |
| `[derivedFile, nExcluded] = writeExcludedProbe(probeFile, excludeCh, resultsDir, nChanBin, who)` | `pipeline/@EphysDataset/private` | Write a probe .json with excludeCh removed from the map. |
| `writeInfoRHD(ffn, numAmp, Fs, numAux, opts)` | `pipeline/private` | Write a header-only info.rhd for the split layouts (test fixture). |
| `W = writeOpenEphysBinary(session, meta)` | `pipeline/private` | Streaming writer of an Open Ephys GUI Binary session (test data). |
| `W = writeOpenEphysLegacy(session, meta)` | `pipeline/private` | Streaming writer of an Open Ephys format session (test data). |
| `W = writeOpenEphysNWB(session, meta)` | `pipeline/private` | Streaming writer of an Open Ephys NWB 2 session (test data). |
| `writeQString(fid, str)` | `pipeline/private` | Qt QString: uint32 length in BYTES, then uint16 per char. |
| `derivedFile = writeRecordedProbe(ds, probeFile, runDir, nChanBin)` | `pipeline/@EphysDataset/private` | Write the probe as the recording's channels sit on it, when channels were disabled. |
| `writeRhdChannel(fid, nativeName, customName, nativeOrder, signalType, enabled)` | `pipeline/private` | One channel record of an RHD2000 header (test fixture). |
| `writeRhdHeader(fid, Fs, ch, opts)` | `pipeline/private` | Write the header of an Intan RHD2000 file (test fixture). |
| `writeSyntheticRHD(ffn, ampRaw, digRaw, Fs, spb, opts)` | `pipeline/private` | Write a valid RHD2000 file with embedded data (test fixture). |
| `files = writeTDTBlock(folder, spec)` | `pipeline/private` | Write a TDT Synapse block (TSQ / TEV / Tbk / SEV) for tests. |
| `W = writeTDTStream(action, W, varargin)` | `pipeline/private` | Streaming writer of a TDT Synapse block (synthetic recordings). |
