The standalone functions in [`pipeline/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline) and at the repository root, plus the private helpers the classes and tests share. The reference at the end lists every signature, option and help text. The analysis module's functions are on [API: Analysis functions](API-Analysis-Functions).

Some things that look like functions are methods: digital-line naming (`EphysDataset.lineNaming`, `parseLineNames`, `relabelEvents`, `digitalEvents`) and the event-organized epoch export (`EphysDataset.exportEpochs`, `eventEpochs`) are on [API: EphysDataset](API-EphysDataset). `pipeline/` also holds two PowerShell scripts the app starts detached: `copy_engine.ps1`, which does the copying for `copySessions(..., Background=true)` (one batched robocopy per folder), and `resource_monitor.ps1`, which samples CPU, memory, disk and GPU use for the Run tab.

## By purpose

| Function | What it does | Guide |
| --- | --- | --- |
| **Path setup** | | |
| `addpath_nogit(root)` | adds a folder and every subfolder to the path, skipping `.git` | [Installation](Installation) |
| **Epsych2 sessions and trials** | | |
| `readEpsychSession(file)` | `[trials, info, meta]` from a session `.mat` | [Behavior and trial pairing](Behavior-and-Trial-Pairing) |
| `epsychSessionMeta(file)` | the cheap summary (reads only `Info`) | |
| `findEpsychSessions(dirs)` | a table of sessions found under folders | |
| `matchEpsychSession(T, ds)` | picks the session that belongs to a recording (prefix / time) | |
| `pairEpsychTrials(trials, events, Fs, ...)` | pairs trials with the trial line's intervals, in order | [Trials tab](Trials-Tab) |
| `digitalLinePolarity(events, invertedLines, nSamples, Fs)` | re-labels active-low lines: `[events, applied]` | |
| `stitchEpsychSessions(files, ...)` | joins several Epsych2 session files into one session, in chronological order | [Copy tab](Copy-Tab#stitching-epsych-files) |
| **Copying sessions from the source** | | |
| `findCopySessions(subjID, dateSpec, ...)` | lists a subject's recordings (Intan RHX folders, Open Ephys GUI sessions) and ePsych files on the source and pairs them by the times in their names | [Copy tab](Copy-Tab) |
| `stitchCopySessions(T, rows)` | merges rows picked by hand into one recording whose ePsych files are stitched | [Copy tab](Copy-Tab#stitching-epsych-files) |
| `copySessions(T, ...)` | copies sessions to local folders, verified, with a manifest; `Background=true` returns at once, the copy running in the detached engine `copy_engine.ps1`. **Dry run by default** | |
| [`CopySchedule`](API-CopySchedule) (a class) | copies the new sessions of chosen subjects at an interval, through Windows Task Scheduler, with no MATLAB open | [Copy tab](Copy-Tab#scheduled-copy) |
| **Freeing local disk space** | | |
| `planLocalCleanup(datasets, Remove=...)` | the preview: one row per local file of the datasets, `remove` or `keep` and why. Changes nothing | [Clean up tab](Clean-Up-Tab) |
| `runLocalCleanup(T, ...)` | deletes the `remove` rows of a plan, re-checking each file first, and writes `<Name>_cleanup.json` | |
| **Units and names** | | |
| `unitTable(units \| files, ...)` | one table row per sorted unit, across files | [Loading outputs](Loading-Outputs#all-units-in-one-table) |
| `parseNameTokens(name, pattern)` | splits a dataset name into tokens | [Project tab](Project-Tab#name-pattern-and-token-columns) |
| **Derived signals and conversion** | | |
| `intan2matlab(folder, ...)` | `deriveSignals` as a standalone function, with a console progress bar | [Signals tab](Signals-Tab) |
| `matrix2kilosort(X, binFile, ...)` | writes a matrix as a Kilosort4 `.bin` plus a sidecar | [Custom recording formats](Custom-Recording-Formats) |
| `extract_trials(signal, onsets, Fs, twin)` | trial-aligned epochs from a continuous signal | |
| **Synthetic data** | | |
| `makeSyntheticProject(root, ...)` | a whole test project: recordings (any `Format`, including the Open Ephys ones), sessions, sorted output, probe, config | [Synthetic test data](Synthetic-Test-Data) |
| `makeSyntheticRecording(folder, ...)` | one synthetic recording and its session, with the ground truth | |
| `makeSyntheticProbe(nChan, ...)` | a matching probe map | |
| **File I/O** | | |
| `readJsonFile(file, ...)`, `writeJsonFile(file, s, ...)` | JSON with atomic writes and `NaN`/`Inf` handling | [File formats](File-Formats) |
| `readNPY(file)`, `writeNPY(file, data)` | `.npy` files, no toolbox needed | |
| `read_Intan_RHD2000_file_modified(file)` | the Intan RHD reader behind `IntanReader` | [API: Readers](API-Readers) |
| **Tests** | | |
| `run_all_tests(names)` | runs the suites in `pipeline/` and `analysis/` and returns a results table | [Testing](Testing) |

## Notes on individual functions

**`extract_trials`** is a general helper, not used by the pipeline itself (`ChronuxDataset.trials` cites it for its indexing rule). Its help text is out of date in two places: it returns `R` as `[nTime x nChannels x nTrials]`, and column 1 of `trl` holds the **onset** sample (`round(onset·Fs)`), with the window offset in column 3, so a trial starts at `trl(i,1) + trl(i,3)`.

**`copySessions`** defaults to `DryRun=true`. It never modifies the source and refuses ambiguous rows; unpaired rows are copied only with `IncludeUnpaired=true`. A destination file is replaced only when it is a partial or mismatched copy of its own source (`IfExists="resume"`, the default). A row whose source changed less than `MinQuietTime` ago, or whose session folder another copy batch is writing at that moment, is `skipped`.

**`planLocalCleanup` / `runLocalCleanup`** never remove outputs or sorted units. A raw file goes only when it was copied by the Copy tab and its source (from `session_manifest.json`) still exists with the same size; `sorter_copy` (Kilosort4's `recording.dat` / `temp_wh.dat`) and `bin` (`<Name>.bin` and its sidecar) are needed only by phy's trace view. `runLocalCleanup` deletes outright (no Recycle Bin) and skips a file whose size or source changed since the plan.

**`unitTable`** identifies a unit by `datasetKey` + `unitId`: the same unit twice raises `unitTable:DuplicateUnit`, while two units sharing a label only warn (`unitTable:DuplicateLabel`).

**`parseNameTokens`** requires the whole name to match; `ok` is false and the values are empty otherwise. An invalid pattern raises `parseNameTokens:BadPattern`.

**`makeSyntheticProject`** refuses a non-empty folder (`makeSyntheticProject:Exists`), and `Overwrite=true` only replaces a project this function wrote (`:NotSynthetic`).

## Private helpers

`pipeline/private/` holds fixture builders shared by the tests and the synthetic generators (`writeSyntheticRHD`, `writeRhdHeader`, `writeRhdChannel`, `writeQString`, `writeInfoRHD`, `writeDat`, the Open Ephys session writers `writeOpenEphysBinary`, `writeOpenEphysLegacy` and `writeOpenEphysNWB`, `makePhyFixture`, `injectSpikes`, `setFileModifiedTime`). `pipeline/@EphysDataset/private/` holds the chunk helpers (`parallelChunkPool`, `mapChunks`, `artifactChunk`), `explicitIntervals` (resolves an `ArtifactIntervals` option) and `resolveExportInputs`, which resolves the neutral inputs the exporters take. `OpenEphysReader`'s own private helpers are listed on [API: Readers](API-Readers#openephysreader). They are listed at the end of the reference; they are not part of the public API.

## Reference

| Function | Description |
| --- | --- |
| **Path setup** | |
| [`addpath_nogit`](#addpath_nogit) | Add folder and subfolders to MATLAB path, excluding `.git` directories. |
| **Epsych2 sessions and trials** | |
| [`readEpsychSession`](#readepsychsession) | Load an Epsych2 behavioral session (.mat with Data + Info). |
| [`epsychSessionMeta`](#epsychsessionmeta) | Cheap summary of an Epsych2 session .mat (no trial data read). |
| [`findEpsychSessions`](#findepsychsessions) | Inventory Epsych2 session files under one or more folders. |
| [`matchEpsychSession`](#matchepsychsession) | Pick the Epsych2 session that belongs to a recording. |
| [`pairEpsychTrials`](#pairepsychtrials) | Pair Epsych2 trials, in order, with the intervals of a digital line. |
| [`digitalLinePolarity`](#digitallinepolarity) | Apply per-line TTL polarity to a digital-input events struct. |
| [`stitchEpsychSessions`](#stitchepsychsessions) | Join several Epsych2 session files into one session, in chronological order. |
| **Copying sessions from the source** | |
| [`findCopySessions`](#findcopysessions) | Pair ePsych behavior files with recordings on the source by name. |
| [`stitchCopySessions`](#stitchcopysessions) | Merge source session rows into one recording whose ePsych files are stitched. |
| [`copySessions`](#copysessions) | Copy paired source sessions (recording folder + ePsych file) to local session folders. |
| **Freeing local disk space (Clean up tab)** | |
| [`planLocalCleanup`](#planlocalcleanup) | List the local files of datasets and which of them a clean up would remove. |
| [`runLocalCleanup`](#runlocalcleanup) | Delete the files a planLocalCleanup plan marks "remove". |
| **Background Kilosort4 runs** | |
| [`sortingSlot`](#sortingslot) | Whether another Kilosort4 run may start now, and on which device. |
| [`waitForSortingSlot`](#waitforsortingslot) | Wait until fewer than MAXRUNNING Kilosort4 runs are going. |
| **Units and names** | |
| [`unitTable`](#unittable) | One row per sorted unit: label, recording, location and notes. |
| [`parseNameTokens`](#parsenametokens) | Extract named tokens from a dataset / file name. |
| **Derived signals and conversion** | |
| [`intan2matlab`](#intan2matlab) | Read an Intan recording folder; optionally derive LFP, MUA, and/or spike-band signals. |
| [`matrix2kilosort`](#matrix2kilosort) | Write a continuous multichannel signal to a Kilosort4 .bin file. |
| [`extract_trials`](#extract_trials) | Epoch a multichannel signal around event onsets. |
| **Synthetic data** | |
| [`makeSyntheticProject`](#makesyntheticproject) | Write a synthetic project (recordings + Epsych2 sessions) for testing the pipeline. |
| [`makeSyntheticRecording`](#makesyntheticrecording) | Write one synthetic recording with its Epsych2 session (test data). |
| [`makeSyntheticProbe`](#makesyntheticprobe) | A Kilosort4 probe map for a synthetic recording. |
| **File I/O** | |
| [`readJsonFile`](#readjsonfile) | Read and decode a JSON file. |
| [`writeJsonFile`](#writejsonfile) | Write a struct as pretty-printed JSON, atomically. |
| [`readNPY`](#readnpy) | Read a little-endian NumPy .npy array (numeric or bool). |
| [`writeNPY`](#writenpy) | Write a numeric array as a little-endian NumPy .npy file. |
| [`read_Intan_RHD2000_file_modified`](#read_intan_rhd2000_file_modified) |  |
| **Tests** | |
| [`run_all_tests`](#run_all_tests) | Run every function-style test suite in this folder and in analysis/. |

### addpath_nogit

```matlab
r = addpath_nogit(rootpth)
```

Add folder and subfolders to MATLAB path, excluding `.git` directories.

Source: [addpath_nogit.m](https://github.com/dstolz/ephys_analysis/blob/main/addpath_nogit.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `rootpth` | `(1,:) char` | *(required)* | `mustBeFolder` |

<details><summary>Help text</summary>

```text
  r = ADDPATH_NOGIT(rootpth) adds the specified folder `rootpth` and all
  its subfolders to the MATLAB search path, except for any directories
  containing `.git` in their names. The function ensures compatibility
  with different operating systems by using the appropriate path
  separator (`;` for Windows, `:` for others).

  Input:
      rootpth - A character vector specifying the root folder whose
                subdirectories should be added to the path.

  Output:
      r - A character vector of the resulting search path after adding
          the filtered directories.

  Example:
      % Add all subfolders of 'my_project', excluding `.git` directories
      addpath_nogit('C:\my_project');

  Notes:
      - This function uses `genpath` to generate the list of subfolders
        and filters out those containing `.git`.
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
              AcqDate within MaxStartOffsetMin minutes.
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
  intervals from the start or the end before pairing; the app's Trials tab
  does this interactively and EphysDataset.pairTrials keeps the reviewed
  cuts in the manifest. Every result is meant to be reviewed.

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
    SignalFs        struct of derived-signal rates, e.g. struct('LFP', 1000)
    Warn            true: a count mismatch raises pairEpsychTrials:CountMismatch

  Output P
  --------
    trialLine, invertedLines (those applied), Fs, nSamples, nTrials,
       nIntervals, cutTrials, cutIntervals
    intervals       [nIntervals x 2] the trial line's intervals (s, polarity applied)
    events          the events struct with the polarity applied
    interval        [nTrials x 1] index into intervals (NaN when cut or unpaired)
    onset, offset   [nTrials x 1] seconds (t = row/Fs), NaN when unpaired
    onsetSample, offsetSample   1-based rows at Fs (first / last on sample)
    signalFs        struct: <signal> -> rate used (valid SignalFs entries)
    signalSamples   struct: <signal> -> [nTrials x 2] round(t * signalFs)
                    (ChronuxDataset.trials' "event" onset rule)
    flag            [nTrials x 1] "ok" | "partial" | "cut" | "unpaired"
    partialIntervals   intervals touching the recording start or end
    unpairedTrials, unpairedIntervals   kept, but left without a partner
    nPaired, countMismatch
    warnings        string list: the count-mismatch message, or empty
    lines           struct: <line> -> {nTrials x 1} [n x 2] seconds of that
                    line's intervals overlapping the trial (every line but
                    the trial line, polarity applied)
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

### findCopySessions

```matlab
[T, skipped] = findCopySessions(subjID, dateSpec, opts)
```

Pair ePsych behavior files with recordings on the source by name.

Source: [pipeline/findCopySessions.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/findCopySessions.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `subjID` | `(1,1) string` | *(required)* | `mustBeNonzeroLengthText` |
| `dateSpec` |  | *(required)* | `mustBeDateSpec` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `EpsychRoot` | `(1,1) string` | `"S:/RIG3_Backup_2025/epsych_files/Data"` |  |
| `RecordingRoots` | `(1,:) string` | `"S:/RIG3_Backup_2025/intan_files/Data"` | `mustBeNonempty` |
| `NamePatterns` | `(1,:) string` | `[EphysDataset.DefaultNamePattern, OpenEphysReader.DefaultNamePattern]` | `mustBeNonempty` |
| `ReaderOptions` | `struct` | `struct()` |  |
| `DestRoot` | `(1,1) string` | `"D:/EPHYS"` |  |
| `MaxLeadTime` | `(1,1) duration` | `minutes(10)` | `mustBeNonnegativeDuration` |
| `MaxLagTime` | `(1,1) duration` | `minutes(2)` | `mustBeNonnegativeDuration` |
| `AmbiguityMargin` | `(1,1) duration` | `seconds(30)` | `mustBeNonnegativeDuration` |
| `MinRecordingDuration` | `(1,1) duration` | `minutes(2)` | `mustBeNonnegativeDuration` |
| `LogFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  T = findCopySessions(subjID, dateSpec) lists one subject's sessions on the
  source tree for a day (or a range of days) and pairs each recording folder
  (Intan RHX, Open Ephys GUI or any other format a registered EphysReader
  reads) with its ePsych behavior file from the times in their names.
  Nothing is written to either tree; of the files, only headers are read:
  those of every recording taking part in the pairing (for
  MinRecordingDuration and the RecordingDuration column) and the ePsych
  files of the listed sessions (for the EpsychTrials column).

  Names are matched whole, and the subject ID must match exactly
  (SUBJ-ID-125 never matches SUBJ-ID-1255_...):
    ePsych      <EpsychRoot>/<SUBJ>/<SUBJ>_<yyMMdd>T<HHmmss>.mat     (file)
    recording   <RecordingRoot>/<SUBJ>/<name>                        (folder)
  where <name> matches one of NamePatterns with SubjectID = SUBJ (see
  parseNameTokens): by default Intan's <SUBJ>_<yyMMdd>_<HHmmss> and the Open
  Ephys GUI's <SUBJ>_<yyyy-MM-dd>_<HH-mm-ss>[<appended text>]. Anything else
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
                     [EphysDataset.DefaultNamePattern, OpenEphysReader.DefaultNamePattern])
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
  unpaired, sorted by time:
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
                   "binary" | "" (none, or no folder)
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
  mounted), and with findCopySessions:BadPattern when a name pattern cannot
  give a subject and a start time. A missing subject folder under an
  existing root is logged and treated as empty.

  Examples
    T = findCopySessions("SUBJ-ID-1255", "260916");
    T = findCopySessions("SUBJ-ID-1255", datetime(2026,9,14) + [0 3], ...
            MaxLeadTime=minutes(5));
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
  compared with the source by size (a checksum is never read at planning
  time). When every source file is there with the same size, and a stitched
  row's file passes the checks above, the row is "already_present" and left
  untouched. Otherwise IfExists decides what happens to the files that are
  missing or differ:
    "resume" (default)  complete the copy: robocopy copies the missing files
                        and finishes or replaces the ones whose size differs,
                        and everything already correct is left untouched.
                        The row reports "copied" with how many files it
                        already held. Files in the destination that are not
                        in the source are never touched or removed.
    "skip"              report "skipped" and write nothing
    "error"             report "failed" and write nothing
  There is no overwrite option: no destination file is replaced except one
  whose own source says it is incomplete or different. Before copying, the
  free space under DestRoot is checked against the total size of the rows to
  copy; too little space throws copySessions:InsufficientSpace before any
  file is written (a dry run reports it in the log and Message instead).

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
  file itself: the destination file must have the source's size, and the
  source must not have changed size since it was listed. With Verify="hash"
  the engine is then run a second time to take the SHA-256 of every source
  and destination file, which reads each of them once more, and the two must
  match. Every file of a session is copied before any of them is checked, so
  a session that fails verification keeps its whole partial copy and is
  marked "failed"; the manifest records the sizes and checksums seen.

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
                     "cancelled", the rest "cancelled")
    BeforeVerifyFcn  @(destFile), called for each copied file after its
                     session is copied and before it is verified (for tests)

  R is T with DestDir recomputed from DestRoot and these columns added:
    CopyStatus    "planned" (dry run) | "copying" (in flight) | "copied" |
                  "already_present" | "skipped" | "failed" | "cancelled"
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
  code when git can tell.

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
| `Remove` | `(1,:) string` | `["raw" "sorter_copy" "bin"]` | `mustBeMember(opts.Remove, ["raw" "sorter_copy" "bin"])` |

<details><summary>Help text</summary>

```text
  T = planLocalCleanup(DATASETS) looks at every file in each dataset's
  recording folder, output folder and sorted-output folder and returns one
  row per file saying whether runLocalCleanup would remove it or keep it,
  and why. Nothing is changed on disk: this is the preview.

  What can be removed (Remove option; all three by default)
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
    "sorter_copy"  Kilosort4's filtered copy of the recording (recording.dat,
                   temp_wh.dat) under the dataset's kilosort4 folder or its
                   sorted-output folder. The sorted units do not need it;
                   phy's trace view does.
    "bin"          <Name>.bin and its <Name>.json sidecar written by toBin: the
                   flat binary the native Kilosort engine sorts (never a raw
                   recording file). As above, only phy's trace view needs it.

  Everything else is kept: the pipeline outputs (extract, spikes, behavior,
  toolbox exports, events and artifact files), the sorted output, the
  dataset and copy manifests, the Epsych2 session file and any other file.
  Removing the raw recording means the pipeline can no longer read the
  dataset (Signals, Sorting, Spikes, Visualize, Scan) until it is copied
  back; the outputs already written are unaffected.

  Options
    Remove  (1,:) string, a subset of ["raw" "sorter_copy" "bin"]
            (default all three). Files of the other kinds are kept.

  T has one row per file:
    Dataset    dataset Name
    Folder     the dataset's recording folder (where the clean-up record goes)
    Action     "remove" | "keep"
    Category   "raw" | "sorter_copy" | "bin" | "epsych" | "copy_record" |
               "manifest" | "sorting" | "output" | "other"
    What       what the file is, in words
    File       full path
    Bytes      its size now
    Source     for a raw file copied by the Copy tab, its source ("" otherwise)
    Reason     why it is removed or kept

  See also runLocalCleanup, copySessions, EphysDataset.
```

</details>

### runLocalCleanup

```matlab
R = runLocalCleanup(T, opts)
```

Delete the files a planLocalCleanup plan marks "remove".

Source: [pipeline/runLocalCleanup.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/runLocalCleanup.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `T` | `table` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `LogFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  R = runLocalCleanup(T) takes the table from planLocalCleanup and deletes
  each row whose Action is "remove". Files are deleted outright, not moved
  to the Recycle Bin (which would free no space). Rows marked "keep" are
  never touched.

  Each file is checked again just before it is deleted, because the plan
  may be old: it must still have the size the plan saw, and a raw file's
  source must still exist with that size. A file that fails a check is
  "skipped" and left in place.

  Each dataset that had files removed gets <Folder>/<Name>_cleanup.json,
  a record of what was removed and, for raw files, where their source copy
  is (a later clean up appends a run to it).

  Options
    LogFcn  @(message) called once per file handled (default: none)

  R holds the "remove" rows of T plus
    Status   "removed" | "skipped" | "failed"
    Message  why a file was skipped or failed ("" when removed)

  See also planLocalCleanup.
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
        res = d.runSpikeInterface(Launch=false, ...);   % the run files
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
    T = unitTable(["D:\out\A_spikes.mat" "D:\out\B_spikes.mat"]);
    su = T(T.class == "su" & T.subject == "1255", :);
    deep = T(T.shank == 2 & T.y > 400, :);
  UNITS is a units struct (EphysDataset.readSortedUnits / readPhyUnits), a
  struct or cell array of them, or .mat file path(s) holding a "units"
  variable (<Name>_spikes.mat, <Name>_chronux.mat). Entries without sorted
  units (units = []) are skipped.

  Columns
    label           "su042_1255_260908T1039": class, unit id, subject,
                    recording start (yyMMdd T HHmm)
    class           "su" | "mua" | "noise" | "uns" | "other"
    subject, recordingStart, datasetKey   the recording the unit came from
    unitId          cluster id in the sort (spike_clusters.npy)
    group           phy / Kilosort label ("good", "mua", ...)
    channel         peak recording channel (1-based)
    channelName     its native name, e.g. "A-012"
    channelNumber   its hardware number (the probe chanMap value)
    ksChannel       peak channel among the sorted channels
    shank
    peakX, peakY    site position of the peak channel (probe units, um)
    x, y            template centre (amplitude-weighted site position)
    notes           cluster_notes.tsv text (see EphysDataset.writeUnitNotes)
    nSpikes, amplitude, contamPct, curated, fs, resultsDir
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
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  [Y, EVENTS, INFO] = INTAN2MATLAB(RHDroot) reads the Intan recording in
  folder RHDroot, concatenates it in time, extracts digital line events,
  and returns the requested continuous signals and metadata.

  This function is a thin wrapper around EphysDataset:
      ds = EphysDataset(RHDroot);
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
              followed by rectification (ABS), resampling of the rectified
              signal to the MUA sampling grid options.MUA_Fs, and
              moving-mean integration on that grid with window length
              round(options.MUA_Fs/options.MUA_IntegrationHz) samples.

          Y.SPIKE nSamplesSPIKE×nChan single
              Spike-band signal obtained by optional resampling to
              options.SPIKE_Fs (or original sampling if SPIKE_Fs = inf),
              then zero-phase 4th-order Butterworth bandpass filtering
              using options.SPIKE_bpLoHi (Hz, designed at SPIKE_Fs, i.e. the
              rate of the data being filtered).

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
            • Per-stream sampling and time vectors (seconds):
                - INFO.LFP.Fs,   INFO.LFP.bpLoHi, INFO.LFP.NotchHz,
                  INFO.LFP.NotchBW, INFO.LFP.filter (text description of
                  the LFP filters applied), INFO.LFP.time
                - INFO.MUA.Fs,   INFO.MUA.IntegrationHz, INFO.MUA.bpLoHi, INFO.MUA.time
                - INFO.SPIKE.Fs, INFO.SPIKE.time
            • INFO.importOptions (the OPTIONS struct passed in)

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
      1-based channel indices to spatially interpolate across columns
      AFTER concatenation using FILLMISSING(...,'makima',2). Indices refer
      to the columns after keepAmpChannels and BEFORE channelRemap.
      If a scalar negative value is provided, channels are auto-flagged as
      outliers by abs(zscore(rms(LFP))) > abs(value) (heuristic), computed
      on Y.LFP after any LFP filtering; this requires "LFP" in
      dataTypeOut. The channels actually interpolated are recorded in
      INFO.importOptions.badChannels.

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
      Integration rate used to form the MUA envelope. The moving-mean
      window length is round(options.MUA_Fs/options.MUA_IntegrationHz).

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

  options.ProgressFcn        function handle []
      Optional progress callback, called as
          ProgressFcn(nDone, nTotal, message)
      before each step (one step per file read, then one per processing
      stage) and once more as ProgressFcn(nTotal, nTotal, "Done") at the
      end. nDone is the number of steps already completed. The callback may
      throw an error to abort the import. When empty, progress is printed to
      the command window with PARFOR_PROGRESS. The handle is not stored in
      INFO.importOptions.

  Notes
  -----
  • Traditional *.rhd data are read with READ_INTAN_RHD2000_FILE_MODIFIED;
    split layouts with EphysDataset's .dat readers (see EphysDataset.readData).
  • Digital events are identified by labeling contiguous high segments of
    the concatenated digital input samples; event times are returned in
    seconds at origFs.
  • Output signals are stored as SINGLE to reduce memory footprint.
  • Errors are raised with EphysDataset:deriveSignals:* identifiers.

  Requirements
  ------------
  Signal Processing Toolbox (BUTTER, FILTFILT, RESAMPLE). BWLABEL (Image
  Processing Toolbox) is used for events when available, with an equivalent
  fallback otherwise.

  See also EPHYSDATASET, EphysDataset.deriveSignals, EphysDataset.toMat,
  READ_INTAN_RHD2000_FILE_MODIFIED, RESAMPLE, BUTTER, FILTFILT, FILLMISSING
```

</details>

### matrix2kilosort

```matlab
info = matrix2kilosort(X, binFile, options)
```

Write a continuous multichannel signal to a Kilosort4 .bin file.

Source: [matrix2kilosort.m](https://github.com/dstolz/ephys_analysis/blob/main/matrix2kilosort.m)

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
[R, T, trl] = extract_trials(signal, onsets, Fs, twin)
```

Epoch a multichannel signal around event onsets.

Source: [extract_trials.m](https://github.com/dstolz/ephys_analysis/blob/main/extract_trials.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `signal` |  | *(required)* | `mustBeReal, mustBeFinite` |
| `onsets` | `double` | *(required)* | `mustBeFinite` |
| `Fs` | `(1,1) double` | `1` | `mustBePositive,mustBeFinite` |
| `twin` | `(1,2) double` | `[-0.2 0.5]` | `mustBeFinite` |

<details><summary>Help text</summary>

```text
  [R,T,TRL] = EXTRACT_TRIALS(SIGNAL,ONSETS,FS,TWIN) extracts trial-aligned
  epochs from a continuous multichannel signal using event onset times.

  Inputs:
    SIGNAL   [nSamples x nChan] numeric array of continuous data.
    ONSETS   nTrials x 1 vector of event times (in seconds).
    FS       scalar sampling rate in Hz (default = 1).
    TWIN     1x2 vector [t0 t1] defining the window in seconds relative to
             each onset (default = [-0.2 0.5]).

  Outputs:
    R     [nChan x nTime x nTrials] array of extracted signal epochs.
    T     1xN vector of time (seconds) relative to event onset.
    TRL   nTrials x 3 matrix following FieldTrip convention:
             col 1 = begsample (start index)
             col 2 = endsample (end index)
             col 3 = offset (samples before t=0)

  Example:
    [R,T,trl] = extract_trials(signal, eventTimes, 1000, [-0.1 0.4]);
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
| `Format` | `(1,1) string` | `"traditional"` | `mustBeMember(opts.Format, ["traditional" "one-file-per-signal" "binary"           "openephys-binary" "openephys-legacy" "openephys-nwb"])` |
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
          kilosort4/si/sorter_output/  ground-truth units as Kilosort4 / phy output

  The recordings hold spiking units, LFP, artifacts, six digital lines
  (InTrial is the trial line) and accelerometer inputs; each Epsych2
  session has one trial per InTrial interval. The four scenarios differ in
  how the recording covers the session, so the trial pairing has one case
  of each kind to review: "clean" (counts agree), "late-start" (the
  recording started during trial 3), "early-stop" (it stopped during trial
  N-2) and "spurious" (an extra InTrial pulse before the first trial). See
  makeSyntheticRecording for the details and S.datasets(k).expectedCuts
  for the cuts that resolve each mismatch.

  The config enables the behavior (matching + pairing), artifacts, signals
  (LFP, MUA, AUX), spikes (detected + sorted) and export (Chronux +
  FieldTrip) steps, with outputs next to each recording; sorting is off
  (it needs Python). Open it in the app (File > Open config, or File >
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
                   "openephys-binary" | "openephys-legacy" | "openephys-nwb". For
                   the Open Ephys formats the config sets Project.NamePattern
                   to OpenEphysReader.DefaultNamePattern and names the TTL
                   lines (Signals.LineNames: TTL4=InTrial, ...)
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
  EphysPreprocessingApp.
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
| `Scenario` | `(1,1) string` | `"clean"` | `mustBeMember(opts.Scenario, ["clean" "late-start" "early-stop" "spurious"])` |
| `Format` | `(1,1) string` | `"traditional"` | `mustBeMember(opts.Format, ["traditional" "one-file-per-signal" "binary"           "openephys-binary" "openephys-legacy" "openephys-nwb"])` |
| `Fs` | `(1,1) double` | `30000` | `mustBePositive` |
| `NumChannels` | `(1,1) double` | `16` | `mustBeInteger, mustBeGreaterThanOrEqual(opts.NumChannels, 2)` |
| `NumTrials` | `(1,1) double` | `12` | `mustBeInteger, mustBeGreaterThanOrEqual(opts.NumTrials, 4)` |
| `FileSeconds` | `(1,1) double` | `30` | `mustBePositive` |
| `AcqTime` | `datetime` | `NaT` |  |
| `Seed` | `(1,1) double` | `1` |  |
| `Probe` | `(1,1) struct` | `struct()` |  |
| `ProbeFile` | `(1,1) string` | `""` |  |
| `SortedOutput` | `(1,1) logical` | `true` |  |
| `Artifacts` | `(1,1) logical` | `true` |  |
| `InvertedLines` | `(1,:) string` | `string.empty(1,0)` |  |
| `Parts` | `(1,1) double` | `1` | `mustBeInteger, mustBePositive` |
| `WriteManifest` | `(1,1) logical` | `true` |  |
| `ProgressFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  T = makeSyntheticRecording(folder, Name=Value) writes into FOLDER a
  recording shaped like what the lab acquires with an Intan RHX system
  while Epsych2 runs an AM-detection task, with everything the pipeline
  consumes, and returns the truth of what was written in T:

    amplifier data     LFP rhythms with a depth profile, 1/f-like and white
                       noise, 60 Hz line noise, a stimulus-evoked potential,
                       spiking units with realistic waveforms spread over the
                       neighbouring sites and (Artifacts) two large
                       artifacts, one of them saturating the ADC
    digital inputs     the six lines of the lab's rig, in RHX order:
                       Trough (nose pokes), Platform, Stim, InTrial (the
                       trial line), RespWindow, Commutator (never active)
    aux inputs         three accelerometer channels at Fs/4 (Intan layouts;
                       Open Ephys formats hold each value for 4 samples)
    Epsych2 session    <Subject>_<yymmdd>T<HHMMSS>.mat (Data + Info) in the
                       recording folder, named from its start time as
                       Epsych2 does, one trial per InTrial interval
    sorted output      (SortedOutput) the ground-truth units as Kilosort4 /
                       phy files under kilosort4/si/sorter_output, where the
                       SpikeInterface engine puts them, so the Spikes, Export
                       and Review steps have sorted units without Python
    manifest           (WriteManifest) with the session and ProbeFile
                       associated, as after a run

  Scenarios: how the recording relates to the Epsych2 session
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
    Scenario       "clean" (default) | "late-start" | "early-stop" | "spurious"
    Format         "traditional" (default: RHX-style *.rhd files of
                   FileSeconds each) | "one-file-per-signal" (info.rhd +
                   *.dat) | "binary" (recording.json + .bin; no aux inputs)
                   | "openephys-binary" | "openephys-legacy" |
                   "openephys-nwb" (an Open Ephys GUI session: FOLDER is
                   the session folder, holding "Record Node 101"; channels
                   CH1.., lines TTL1..TTL6 in the order above, name them with
                   Signals.LineNames; the sample count is a multiple of 1024)
    Parts          1 (Open Ephys formats): split the session into this many
                   recordings (recording stopped and restarted, 2 s apart),
                   each boundary in an inter-trial interval. T.events is
                   then what an Open Ephys reader sees: intervals split at
                   the boundaries, and a line already high when a recording
                   starts is lost where the format cannot know it (the Open
                   Ephys format without an edge in that recording; NWB in
                   a recording without any edge)
    Fs             30000
    NumChannels    16 (at least 2)
    NumTrials      12 (at least 4)
    FileSeconds    30 (also the size of the chunks generated in memory)
    AcqTime        nominal start of the recording (default: 2 min ago). The
                   Epsych2 session starts 65 s earlier, as in the lab. The
                   data files are stamped with these times so the readers
                   date the recording correctly (T.fileTimesSet)
    Seed           1 (the same seed gives the same data in every format)
    Probe          struct chanMap / xc / yc / kcoords for the site geometry
                   (default makeSyntheticProbe(NumChannels))
    ProbeFile      probe .json recorded in the manifest (default none)
    SortedOutput   true
    Artifacts      true
    InvertedLines  lines written with inverted logic: on = low (default none)
    WriteManifest  true
    ProgressFcn    ProgressFcn(fraction, message)

  T fields: folder, name, subject, scenario, format, parts (part end rows),
  lineNames (Open Ephys: "TTL1=Trough", ...), Fs, nSamples,
  duration, files, acqTime, sessionStart, behaviorFile, channelNames,
  digInNames, digInOrders, trialLine, invertedLines, events (struct: line
  -> [k x 2] seconds ON, t = row/Fs, the readers' convention), nTrials,
  nIntervals, expectedCuts (trials / intervals [start end]), trials (table:
  TrialIndex, TrialType, RespCode, Onset, Offset, Interval; NaN outside the
  recording), units (struct array: id, peakChannel, samples (1-based rows),
  amplitudeUV, label, modulation), artifacts ([k x 2] s), aux (names, Fs),
  sortedDir, manifestFile, probeFile, fileTimesSet, bytes.

  See also makeSyntheticProject, makeSyntheticProbe, EphysDataset,
  pairEpsychTrials, readEpsychSession.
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

  P = makeSyntheticProbe(nChan, File=f) also writes the JSON (the shape
  kilosort.io.load_probe accepts, see pipeline/probes/README.md) to F.

  See also makeSyntheticRecording, makeSyntheticProject.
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

  Errors with identifier writeJsonFile:CannotWrite when the file cannot be
  written. See also readJsonFile, jsonencode.
```

</details>

### readNPY

```matlab
[data, shape] = readNPY(filename, opts)
```

Read a little-endian NumPy .npy array (numeric or bool).

Source: [pipeline/readNPY.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/readNPY.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `filename` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Range` | `(1,2) double` | `[NaN NaN]` |  |

<details><summary>Help text</summary>

```text
  DATA = READNPY(FILENAME) reads a NumPy array file written by Kilosort4 /
  phy (spike_times.npy, spike_clusters.npy, templates.npy, ...) and returns
  it as a MATLAB array of the matching shape and class. The common dtypes are
  supported (int/uint 8..64, float32/64, bool) in either C or Fortran order.
  Numeric data is assumed little-endian, which is what NumPy writes on x86.

  [DATA, SHAPE] = READNPY(FILENAME) also returns the shape recorded in the
  .npy header (a 1-D array is reported as [n 1]).

  The values are returned in the file's own class; cast with DOUBLE() when
  you need to do arithmetic (spike sample indices are int64).

  DATA = READNPY(FILENAME, Range=[FIRST LAST]) reads only elements
  FIRST..LAST (1-based, LAST clipped to the array length) of a 1-D array
  as a column, seeking past the rest; SHAPE is still the whole array's.
  Range=[1 0] reads nothing and just returns the shape.

  See also EphysPreprocessingApp.loadReviewResults, ChronuxDataset.spikes.
```

</details>

### writeNPY

```matlab
writeNPY(filename, data, descr)
```

Write a numeric array as a little-endian NumPy .npy file.

Source: [pipeline/writeNPY.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/writeNPY.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `filename` | `(1,1) string` | *(required)* |  |
| `data` |  | *(required)* |  |
| `descr` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  writeNPY(filename, data) writes DATA in C order with a dtype inferred
  from its class (int8..int64, uint8..uint64, single, double, logical).
  writeNPY(filename, data, descr) forces the NumPy dtype string, e.g.
  '<i8', '<i4', '<f4', '<f8', '<u2', '|b1'; DATA is cast to it.

  A vector is written as a 1-D array of shape (n,); an N-D array keeps its
  MATLAB shape (a, b, c, ...) and is stored in C order, so readNPY (and
  NumPy) return the same array back. This is the writer counterpart of
  READNPY; it exists so tests and tools can build phy / Kilosort4 fixtures
  (spike_times.npy, templates.npy, ...) without NumPy.

  See also readNPY.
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

### run_all_tests

```matlab
results = run_all_tests(names)
```

Run every function-style test suite in this folder and in analysis/.

Source: [pipeline/run_all_tests.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/run_all_tests.m)

<details><summary>Help text</summary>

```text
  run_all_tests            runs all test_*.m suites found next to this file
                           and in the repository's analysis folder
  run_all_tests(names)     runs only the named suites (string array)

  Each suite prints PASS/FAIL lines and raises an error when any check
  fails. A test_*.m that is a matlab.unittest.TestCase class (e.g.
  test_CopySessions) is run with runtests and fails when any test fails.
  This runner catches per-suite errors, prints a summary, and errors
  at the end when any suite failed, so it can drive `matlab -batch` and CI:

    matlab -batch "cd('C:\src\ephys_analysis\pipeline'); run_all_tests"

  Returns a table (Suite, Passed, Seconds, Message).
```

</details>

## Private helpers

| Helper | Folder | Description |
| --- | --- | --- |
| `r = artifactChunk(obj, chunk, chanOrder, filt, det, Fs)` | `pipeline/@EphysDataset/private` | Detect artifacts in one streaming chunk (worker body). |
| `bg = backgroundCommand(command, logFile, exitFile, title)` | `pipeline/@EphysDataset/private` | Wrap COMMAND to run detached with output redirected to LOG. |
| `[iv, given] = explicitIntervals(v)` | `pipeline/@EphysDataset/private` | Resolve an ArtifactIntervals option. |
| `X = injectSpikes(X, idx, chan, tmpl, peakPos)` | `pipeline/private` | Add tmpl to column chan of X, tmpl(peakPos) landing on each idx. |
| `makePhyFixture(dir0, fs, opts)` | `pipeline/private` | Write a small Kilosort4/phy results folder (test fixture). |
| `R = mapChunks(fcn, names, opts)` | `pipeline/@EphysDataset/private` | R{i} = fcn(i) for every chunk, serially or on a process pool. |
| `[pool, nWorkers] = parallelChunkPool(plan, nChan, maxWorkers, copies, who)` | `pipeline/@EphysDataset/private` | Process pool and in-flight cap for mapping PLAN's chunks. |
| `in = resolveExportInputs(obj, opts, who)` | `pipeline/@EphysDataset/private` | Shared input resolution for the export&lt;Format&gt; methods. |
| `ok = setFileModifiedTime(file, t)` | `pipeline/private` | Set a file's modification time (best effort, via Java). |
| `writeDat(ffn, data, prec)` | `pipeline/private` | Write a flat little-endian binary .dat file (split-format fixture). |
| `writeInfoRHD(ffn, numAmp, Fs, numAux, opts)` | `pipeline/private` | Write a header-only info.rhd for the split layouts (test fixture). |
| `W = writeOpenEphysBinary(session, meta)` | `pipeline/private` | Streaming writer of an Open Ephys GUI Binary session (test data). |
| `W = writeOpenEphysLegacy(session, meta)` | `pipeline/private` | Streaming writer of an Open Ephys format session (test data). |
| `W = writeOpenEphysNWB(session, meta)` | `pipeline/private` | Streaming writer of an Open Ephys NWB 2 session (test data). |
| `writeQString(fid, str)` | `pipeline/private` | Qt QString: uint32 length in BYTES, then uint16 per char. |
| `writeRhdChannel(fid, nativeName, customName, nativeOrder, signalType)` | `pipeline/private` | One channel record of an RHD2000 header (test fixture). |
| `writeRhdHeader(fid, Fs, ch, opts)` | `pipeline/private` | Write the header of an Intan RHD2000 file (test fixture). |
| `writeSyntheticRHD(ffn, ampRaw, digRaw, Fs, spb, opts)` | `pipeline/private` | Write a valid RHD2000 file with embedded data (test fixture). |
