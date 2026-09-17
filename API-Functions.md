The standalone functions in [`pipeline/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline) and at the repository root, plus the private helpers the classes and tests share. The reference at the end lists every signature, option and help text.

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
| **Sessions on the NAS** | | |
| `findNasSessions(subjID, dateSpec, ...)` | lists and pairs a subject's NAS sessions by name | [NAS tab](NAS-Tab) |
| `copyNasSessions(T, ...)` | copies paired sessions to local folders, verified, with a manifest. **Dry run by default** | |
| **Units and names** | | |
| `unitTable(units \| files, ...)` | one table row per sorted unit, across files | [Loading outputs](Loading-Outputs#all-units-in-one-table) |
| `parseNameTokens(name, pattern)` | splits a dataset name into tokens | [Project tab](Project-Tab#name-pattern-and-token-columns) |
| **Derived signals and conversion** | | |
| `intan2matlab(folder, ...)` | `deriveSignals` as a standalone function, with a console progress bar | [Signals tab](Signals-Tab) |
| `matrix2kilosort(X, binFile, ...)` | writes a matrix as a Kilosort4 `.bin` plus a sidecar | [Custom recording formats](Custom-Recording-Formats) |
| `extract_trials(signal, onsets, Fs, twin)` | trial-aligned epochs from a continuous signal | |
| **Synthetic data** | | |
| `makeSyntheticProject(root, ...)` | a whole test project: recordings, sessions, sorted output, probe, config | [Synthetic test data](Synthetic-Test-Data) |
| `makeSyntheticRecording(folder, ...)` | one synthetic recording and its session, with the ground truth | |
| `makeSyntheticProbe(nChan, ...)` | a matching probe map | |
| **File I/O** | | |
| `readJsonFile(file, ...)`, `writeJsonFile(file, s, ...)` | JSON with atomic writes and `NaN`/`Inf` handling | [File formats](File-Formats) |
| `readNPY(file)`, `writeNPY(file, data)` | `.npy` files, no toolbox needed | |
| `read_Intan_RHD2000_file_modified(file)` | the Intan RHD reader behind `IntanReader` | [API: Readers](API-Readers) |
| **Tests** | | |
| `run_all_tests(names)` | runs the suites and returns a results table | [Testing](Testing) |

## Notes on individual functions

**`extract_trials`** is a general helper, not used by the pipeline itself (`ChronuxDataset.trials` cites it for its indexing rule). Its help text is out of date in two places: it returns `R` as `[nTime x nChannels x nTrials]`, and column 1 of `trl` holds the **onset** sample (`round(onset·Fs)`), with the window offset in column 3, so a trial starts at `trl(i,1) + trl(i,3)`.

**`copyNasSessions`** defaults to `DryRun=true`. It never overwrites, never modifies the source, and refuses ambiguous rows. Unpaired rows are copied only with `IncludeUnpaired=true`.

**`unitTable`** identifies a unit by `datasetKey` + `unitId`: the same unit twice raises `unitTable:DuplicateUnit`, while two units sharing a label only warn (`unitTable:DuplicateLabel`).

**`parseNameTokens`** requires the whole name to match; `ok` is false and the values are empty otherwise. An invalid pattern raises `parseNameTokens:BadPattern`.

**`makeSyntheticProject`** refuses a non-empty folder (`makeSyntheticProject:Exists`), and `Overwrite=true` only replaces a project this function wrote (`:NotSynthetic`).

## Private helpers

`pipeline/private/` holds fixture builders shared by the tests and the synthetic generators (`writeSyntheticRHD`, `writeRhdHeader`, `writeRhdChannel`, `writeQString`, `writeInfoRHD`, `writeDat`, `makePhyFixture`, `injectSpikes`, `setFileModifiedTime`). `pipeline/@EphysDataset/private/` holds the chunk helpers (`parallelChunkPool`, `mapChunks`, `artifactChunk`) and `resolveExportInputs`, which resolves the neutral inputs both exporters take. They are listed at the end of the reference; they are not part of the public API.

## Reference

| Function | Description |
| --- | --- |
| [`addpath_nogit`](#addpath_nogit) | Add folder and subfolders to MATLAB path, excluding `.git` directories. |
| [`copyNasSessions`](#copynassessions) | Copy paired NAS sessions (Intan folder + ePsych file) to local session folders. |
| [`digitalLinePolarity`](#digitallinepolarity) | Apply per-line TTL polarity to a digital-input events struct. |
| [`epsychSessionMeta`](#epsychsessionmeta) | Cheap summary of an Epsych2 session .mat (no trial data read). |
| [`extract_trials`](#extract_trials) | Epoch a multichannel signal around event onsets. |
| [`findEpsychSessions`](#findepsychsessions) | Inventory Epsych2 session files under one or more folders. |
| [`findNasSessions`](#findnassessions) | Pair ePsych behavior files with Intan RHX recordings on the NAS by name. |
| [`intan2matlab`](#intan2matlab) | Read an Intan recording folder; optionally derive LFP, MUA, and/or spike-band signals. |
| [`makeSyntheticProbe`](#makesyntheticprobe) | A Kilosort4 probe map for a synthetic recording. |
| [`makeSyntheticProject`](#makesyntheticproject) | Write a synthetic project (recordings + Epsych2 sessions) for testing the pipeline. |
| [`makeSyntheticRecording`](#makesyntheticrecording) | Write one synthetic recording with its Epsych2 session (test data). |
| [`matchEpsychSession`](#matchepsychsession) | Pick the Epsych2 session that belongs to a recording. |
| [`matrix2kilosort`](#matrix2kilosort) | Write a continuous multichannel signal to a Kilosort4 .bin file. |
| [`pairEpsychTrials`](#pairepsychtrials) | Pair Epsych2 trials, in order, with the intervals of a digital line. |
| [`parseNameTokens`](#parsenametokens) | Extract named tokens from a dataset / file name. |
| [`read_Intan_RHD2000_file_modified`](#read_intan_rhd2000_file_modified) |  |
| [`readEpsychSession`](#readepsychsession) | Load an Epsych2 behavioral session (.mat with Data + Info). |
| [`readJsonFile`](#readjsonfile) | Read and decode a JSON file. |
| [`readNPY`](#readnpy) | Read a little-endian NumPy .npy array (numeric or bool). |
| [`run_all_tests`](#run_all_tests) | Run every function-style test suite in this folder. |
| [`unitTable`](#unittable) | One row per sorted unit: label, recording, location and notes. |
| [`writeJsonFile`](#writejsonfile) | Write a struct as pretty-printed JSON, atomically. |
| [`writeNPY`](#writenpy) | Write a numeric array as a little-endian NumPy .npy file. |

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

### copyNasSessions

```matlab
R = copyNasSessions(T, opts)
```

Copy paired NAS sessions (Intan folder + ePsych file) to local session folders.

Source: [pipeline/copyNasSessions.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/copyNasSessions.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `T` | `table` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `DestRoot` | `(1,1) string` | `"D:/EPHYS"` | `mustBeNonzeroLengthText` |
| `DryRun` | `(1,1) logical` | `true` |  |
| `IfExists` | `(1,1) string` | `"skip"` | one of `"skip"`, `"error"` |
| `IncludeUnpaired` | `(1,1) logical` | `false` |  |
| `Verify` | `(1,1) string` | `"size"` | one of `"size"`, `"hash"` |
| `ProgressFcn` |  | `[]` |  |
| `LogFcn` |  | `[]` |  |
| `CancelFcn` |  | `[]` |  |
| `BeforeVerifyFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  R = copyNasSessions(T) takes a findNasSessions table and, for each row
  it is allowed to copy, copies the Intan recording folder's contents and
  the ePsych .mat (original file name kept) into
    <DestRoot>/<Subject>/<Intan folder name>/
  then verifies every file and writes session_manifest.json there. The
  source is only ever read: nothing on the NAS is modified, renamed, moved
  or deleted, and nothing already in a destination is overwritten.

  THE DEFAULT IS A DRY RUN: pass DryRun=false to copy.

  Which rows are copied
    paired                     always
    intan_only / epsych_only   only with IncludeUnpaired=true (an ePsych-only
                               row goes to <DestRoot>/<Subject>/<file name without .mat>)
    ambiguous                  never
  Pass only the rows you want (e.g. T(sel, :)).

  Destination checks. A destination folder that exists and is not empty
  is compared with the source: when every source file is there with the
  same size (and SHA-256 with Verify="hash"; a dry run compares sizes
  only) the row is "already_present" and left untouched. Otherwise
  IfExists decides: "skip" (default) reports "skipped", "error" reports
  "failed". There is no overwrite option. Before copying, the free space
  under DestRoot is checked against the total size of the rows to copy;
  too little space throws copyNasSessions:InsufficientSpace before any
  file is written (a dry run reports it in the log and Message instead).

  Copying uses robocopy (Windows) once per file:
    robocopy <src folder> <dest folder> <file> /Z /R:3 /W:5 /NP /LOG+:<log>
  (restartable mode, 3 retries, never /MIR, /MOV or /PURGE; /E is not
  used because each file is named and every source subfolder is created
  explicitly), so progress and cancellation happen between files. Exit
  codes 0-7 are success, 8 and above failure. The robocopy log is
  session_copy_robocopy.log in the destination folder.

  Verification after the copy: every source file must have a destination
  file of identical size (plus identical SHA-256 with Verify="hash",
  streamed in 64 MB chunks) and must not have changed size since it was
  listed. Any mismatch marks the row "failed"; the partial copy is kept
  and the manifest records what did not match.

  Each row is handled in its own try/catch so one failure does not stop
  the batch.

  Options
    DestRoot         (default "D:/EPHYS")
    DryRun           (default true) report what would happen, write nothing
    IfExists         "skip" (default) | "error"
    IncludeUnpaired  (default false)
    Verify           "size" (default) | "hash"
    ProgressFcn      @(fraction, message), called between files
    LogFcn           @(message) (default: print it)
    CancelFcn        @() logical, polled between files; true stops the batch
                     (the current session is kept as copied so far and marked
                     "cancelled", the rest "cancelled")
    BeforeVerifyFcn  @(destDir), called after a session's files are copied
                     and before they are verified (for tests)

  R is T with DestDir recomputed from DestRoot and these columns added:
    CopyStatus    "planned" (dry run) | "copied" | "already_present" |
                  "skipped" | "failed" | "cancelled"
    Message       what happened, or why not
    NumFiles      source files in the session
    TotalBytes    their total size
    ManifestFile  session_manifest.json written ("" when none)

  session_manifest.json holds the source and destination paths, the
  session times, DeltaT, the pairing status, every file's size (and
  hashes when computed), the copy start / finish times, host name, user
  name, this function's version and the git commit of this code when git
  can tell.

  Examples
    T = findNasSessions("SUBJ-ID-1255", "260916");
    R = copyNasSessions(T);                                    % dry run
    R = copyNasSessions(T, DryRun=false, Verify="hash");       % copy
    R = copyNasSessions(T(3, :), DryRun=false, IncludeUnpaired=true);

  See also findNasSessions.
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

### extract_trials

```matlab
[R, T, trl] = extract_trials(signal, onsets, Fs, twin)
```

Epoch a multichannel signal around event onsets.

Source: [extract_trials.m](https://github.com/dstolz/ephys_analysis/blob/main/extract_trials.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `signal` |  | *(required)* | `mustBeReal`, `mustBeFinite` |
| `onsets` | `double` | *(required)* | `mustBeFinite` |
| `Fs` | `(1,1) double` | `1` | `mustBePositive`, `mustBeFinite` |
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

### findNasSessions

```matlab
[T, skipped] = findNasSessions(subjID, dateSpec, opts)
```

Pair ePsych behavior files with Intan RHX recordings on the NAS by name.

Source: [pipeline/findNasSessions.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/findNasSessions.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `subjID` | `(1,1) string` | *(required)* | `mustBeNonzeroLengthText` |
| `dateSpec` |  | *(required)* | `mustBeDateSpec` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `EpsychRoot` | `(1,1) string` | `"S:/RIG3_Backup_2025/epsych_files/Data"` |  |
| `IntanRoot` | `(1,1) string` | `"S:/RIG3_Backup_2025/intan_files/Data"` |  |
| `DestRoot` | `(1,1) string` | `"D:/EPHYS"` |  |
| `MaxLeadTime` | `(1,1) duration` | `minutes(10)` | `mustBeNonnegativeDuration` |
| `MaxLagTime` | `(1,1) duration` | `minutes(2)` | `mustBeNonnegativeDuration` |
| `AmbiguityMargin` | `(1,1) duration` | `seconds(30)` | `mustBeNonnegativeDuration` |
| `LogFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  T = findNasSessions(subjID, dateSpec) lists one subject's sessions on the
  NAS for a day (or a range of days) and pairs each Intan recording folder
  with its ePsych behavior file from the timestamps in their names. Nothing
  is written to either tree; of the files, only the headers of the listed
  sessions are read, for the IntanDuration and EpsychTrials columns.

  Names are matched with strict regular expressions anchored to the whole
  name, and the subject ID must match exactly (SUBJ-ID-125 never matches
  SUBJ-ID-1255_...):
    ePsych  <EpsychRoot>/<SUBJ>/<SUBJ>_<yyMMdd>T<HHmmss>.mat     (file)
    Intan   <IntanRoot>/<SUBJ>/<SUBJ>_<yyMMdd>_<HHmmss>          (folder)
  Anything else in the two subject folders is logged and skipped (never
  guessed at); it is also returned in SKIPPED.

  Pairing. An ePsych file is a candidate for an Intan folder when its time
  lies in [IntanTime - MaxLeadTime, IntanTime + MaxLagTime] (ePsych usually
  starts 1-3 min before Intan; the lag allows for clock skew). Candidates
  are grouped into connected sets; within a set every candidate pair is
  sorted by |DeltaT| and assigned greedily one-to-one, so a conflict is
  resolved globally rather than by whichever file comes first. When, at an
  assignment, the Intan folder or the ePsych file has another unassigned
  candidate whose |DeltaT| is within AmbiguityMargin, the whole set is
  marked ambiguous: none of its files are paired, and copyNasSessions never
  copies them.

  dateSpec
    datetime                one day (the time of day is ignored)
    [datetime datetime]     an inclusive range of days
    "yyMMdd"                one day, e.g. "260916"
    ["yyMMdd" "yyMMdd"]     an inclusive range of days
  A row is listed when its Intan or its ePsych time falls on one of those
  days, so a session that crosses midnight appears under either day.
  Files up to MaxLeadTime + MaxLagTime outside the range take part in the
  pairing so that edge sessions pair the same way whatever range is asked.

  Options
    EpsychRoot       (default "S:/RIG3_Backup_2025/epsych_files/Data")
    IntanRoot        (default "S:/RIG3_Backup_2025/intan_files/Data")
    DestRoot         (default "D:/EPHYS") only fills the DestDir column
    MaxLeadTime      duration, how long ePsych may start before Intan (default minutes(10))
    MaxLagTime       duration, how long ePsych may start after Intan (default minutes(2))
    AmbiguityMargin  duration (default seconds(30))
    LogFcn           function handle taking one string (default: print it)

  T has one row per Intan folder plus one per ePsych file left unpaired,
  sorted by time:
    Subject     string
    IntanDir    string, full path ("" for an ePsych-only row)
    IntanTime   datetime (NaT for an ePsych-only row)
    EpsychFile  string, full path ("" when not paired)
    EpsychTime  datetime (NaT when not paired)
    DeltaT      duration EpsychTime - IntanTime (negative: ePsych started first)
    Status      "paired" | "intan_only" | "epsych_only" | "ambiguous"
    DestDir     string, <DestRoot>/<SUBJ>/<Intan folder name>; an unpaired
                ePsych row uses the ePsych file name without .mat
    Note        string, why a row is ambiguous (its candidates) or unpaired
    IntanDuration  duration of the recording from its Intan headers
                (IntanReader metadata; NaN without a folder or when the
                headers cannot be read)
    EpsychTrials   double, trials in the ePsych file (epsychSessionMeta;
                NaN without a file or when it cannot be read)
  A header that cannot be read is logged and leaves NaN; it does not
  change the pairing.
  For an ambiguous ePsych file the row carries EpsychFile / EpsychTime and
  no Intan folder.

  SKIPPED is a table (Path, Reason) of names that did not parse.

  Errors with findNasSessions:RootNotFound when EpsychRoot or IntanRoot
  is not a folder (e.g. the NAS drive is not mounted). A missing subject
  folder under an existing root is logged and treated as empty.

  Examples
    T = findNasSessions("SUBJ-ID-1255", "260916");
    T = findNasSessions("SUBJ-ID-1255", datetime(2026,9,14) + [0 3], ...
            MaxLeadTime=minutes(5));
    R = copyNasSessions(T(T.Status == "paired", :), DryRun=true);

  See also copyNasSessions, findEpsychSessions, matchEpsychSession.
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
| `channelRemap` | `(1,:) double` | `[]` | `mustBeInteger`, `mustBePositive` |
| `badChannels` | `double` | `[]` |  |
| `keepAmpChannels` | `double` | `[]` | `mustBeInteger` |
| `dataTypeOut` | `(1,:) string` | `"LFP";` | can be one or more values "LFP","MUA","SPIKE","AUX" |
| `LFP_Fs` | `(1,1) double` | `1000` | `mustBePositive` |
| `LFP_bpLoHi` | `(1,2) double` | `[0 Inf]` | `mustBeNonnegative`; 0 = no high-pass, Inf = no low-pass |
| `LFP_NotchHz` | `(1,:) double` | `[]` | `mustBePositive`, `mustBeFinite`; [] = no notch |
| `LFP_NotchBW` | `(1,1) double` | `2` | `mustBePositive`, `mustBeFinite` |
| `MUA_Fs` | `(1,1) double` | `2000` | `mustBePositive` |
| `SPIKE_Fs` | `(1,1) double` | `inf` | `mustBePositive`; inf = original |
| `MUA_IntegrationHz` | `(1,1) double` | `1000` | `mustBePositive` |
| `MUA_bpLoHi` | `(1,2) double` | `[300 5000]` | `mustBePositive` |
| `SPIKE_bpLoHi` | `(1,2) double` | `[300 5000]` | `mustBePositive` |
| `labelField` | `(1,1) string` | `"custom_channel_name"` |  |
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
          One field per digital input line. Field names are taken from the
          Intan digital input channel metadata specified by
          options.labelField and made valid via MATLAB.LANG.MAKEVALIDNAME.
          Each field contains an N×2 array [t_on t_off] in seconds on the
          original amplifier time base (origFs).

  INFO    struct
          Metadata, including:
            • INFO.RHDroot, INFO.filenames, INFO.recordingFormat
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

  options.labelField         string         "custom_channel_name"
      Intan channel name used to label amplifier and digital input lines:
      "custom_channel_name" or "native_channel_name".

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

### makeSyntheticProbe

```matlab
p = makeSyntheticProbe(nChan, opts)
```

A Kilosort4 probe map for a synthetic recording.

Source: [pipeline/makeSyntheticProbe.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/makeSyntheticProbe.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `nChan` | `(1,1) double` | *(required)* | `mustBeInteger`, `mustBePositive` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `SitesPerShank` | `(1,1) double` | `8` | `mustBeInteger`, `mustBePositive` |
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
| `Preset` | `(1,1) string` | `"standard"` | one of `"standard"`, `"small"` |
| `Subject` | `(1,1) string` | `"SYNTH-01"` |  |
| `Scenarios` | `(1,:) string` | `["clean" "late-start" "early-stop" "spurious"]` | one of `"clean"`, `"late-start"`, `"early-stop"`, `"spurious"` |
| `Format` | `(1,1) string` | `"traditional"` | one of `"traditional"`, `"one-file-per-signal"`, `"binary"` |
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
                                       consecutive days (makeSyntheticRecording)
          *.rhd                        Intan RHX-style files (or the other layouts)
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
    Format         "traditional" (default) | "one-file-per-signal" | "binary"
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
| `Scenario` | `(1,1) string` | `"clean"` | one of `"clean"`, `"late-start"`, `"early-stop"`, `"spurious"` |
| `Format` | `(1,1) string` | `"traditional"` | one of `"traditional"`, `"one-file-per-signal"`, `"binary"` |
| `Fs` | `(1,1) double` | `30000` | `mustBePositive` |
| `NumChannels` | `(1,1) double` | `16` | `mustBeInteger`, `mustBeGreaterThanOrEqual(opts.NumChannels, 2)` |
| `NumTrials` | `(1,1) double` | `12` | `mustBeInteger`, `mustBeGreaterThanOrEqual(opts.NumTrials, 4)` |
| `FileSeconds` | `(1,1) double` | `30` | `mustBePositive` |
| `AcqTime` | `datetime` | `NaT` |  |
| `Seed` | `(1,1) double` | `1` |  |
| `Probe` | `(1,1) struct` | `struct()` |  |
| `ProbeFile` | `(1,1) string` | `""` |  |
| `SortedOutput` | `(1,1) logical` | `true` |  |
| `Artifacts` | `(1,1) logical` | `true` |  |
| `InvertedLines` | `(1,:) string` | `string.empty(1,0)` |  |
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
    aux inputs         three accelerometer channels at Fs/4 (Intan layouts)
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

  T fields: folder, name, subject, scenario, format, Fs, nSamples,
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
| `Match` | `(1,1) string` | `"prefix-then-time"` | one of `"prefix"`, `"time"`, `"prefix-then-time"` |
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

### matrix2kilosort

```matlab
info = matrix2kilosort(X, binFile, options)
```

Write a continuous multichannel signal to a Kilosort4 .bin file.

Source: [matrix2kilosort.m](https://github.com/dstolz/ephys_analysis/blob/main/matrix2kilosort.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `X` |  | *(required)* | `mustBeReal`, `mustBeNonempty` |
| `binFile` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `fs` | `(1,1) double` | `NaN` | positive Hz, or NaN if unspecified |
| `dtype` | `(1,1) string` | `"int16"` | one of `"int16"`, `"uint16"`, `"int32"`, `"single"`, `"float32"` |
| `scale` | `(1,1) double` | `1` | `mustBeFinite` |
| `offset` | `(1,1) double` | `0` | `mustBeFinite` |
| `channelsAreRows` | `(1,1) logical` | `false` |  |
| `channelOrder` | `(1,:) double` | `[]` | `mustBeInteger`, `mustBePositive` |
| `chunkSamples` | `double` | `[]` | `mustBeScalarOrEmpty`, `mustBeInteger`, `mustBePositive` |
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
| `CutTrials` | `(1,2) double` | `[0 0]` | `mustBeNonnegative`, `mustBeInteger` |
| `CutIntervals` | `(1,2) double` | `[0 0]` | `mustBeNonnegative`, `mustBeInteger` |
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
    {Token}          any text (as short as possible)
    {Token:yyMMdd}   a datetime-style format made only of the letters
                     y M d H h m s: that many digits
    {Token:regex}    any other format is used as a regular expression
    *                any text that is not kept (e.g. a trailing suffix)
  Token names must be valid MATLAB identifiers and unique.

  Default (Project.NamePattern): "{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}"
  splits "SUBJ-ID-1245_260916_143015" into SubjectID = "SUBJ-ID-1245",
  Date = "260916", Time = "143015". A fixed prefix written as literal text,
  "SUBJ-ID-{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}", leaves SubjectID = "1245".
  Unit labels use the SubjectID, Date and Time tokens (see
  EphysDataset.nameIdentity).

  NAMES = parseNameTokens("", PATTERN) just lists the tokens; an invalid
  pattern throws parseNameTokens:BadPattern.
```

</details>

### read_Intan_RHD2000_file_modified

```matlab
D = read_Intan_RHD2000_file_modified(ffn,options)
```

Source: [pipeline/read_Intan_RHD2000_file_modified.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/read_Intan_RHD2000_file_modified.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `ffn` | `(1,1) string` | *(required)* | `mustBeFile` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Verbosity` | `(1,1) string` | `"high"` | one of `"silent"`, `"high"` |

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

### readNPY

```matlab
[data, shape] = readNPY(filename)
```

Read a little-endian NumPy .npy array (numeric or bool).

Source: [pipeline/readNPY.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/readNPY.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `filename` | `(1,1) string` | *(required)* |  |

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

  See also EphysPreprocessingApp.loadReviewResults, ChronuxDataset.spikes.
```

</details>

### run_all_tests

```matlab
results = run_all_tests(names)
```

Run every function-style test suite in this folder.

Source: [pipeline/run_all_tests.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/run_all_tests.m)

<details><summary>Help text</summary>

```text
  run_all_tests            runs all test_*.m suites found next to this file
  run_all_tests(names)     runs only the named suites (string array)

  Each suite prints PASS/FAIL lines and raises an error when any check
  fails. A test_*.m that is a matlab.unittest.TestCase class (e.g.
  test_NasSessions) is run with runtests and fails when any test fails.
  This runner catches per-suite errors, prints a summary, and errors
  at the end when any suite failed, so it can drive `matlab -batch` and CI:

    matlab -batch "cd('C:\src\ephys_analysis\pipeline'); run_all_tests"

  Returns a table (Suite, Passed, Seconds, Message).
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
| `NonFinite` | `(1,1) string` | `"null"` | one of `"null"`, `"string"` |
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

## Private helpers

| Helper | Folder | Description |
| --- | --- | --- |
| `r = artifactChunk(obj, chunk, chanOrder, filt, det, Fs)` | `pipeline/@EphysDataset/private` | Detect artifacts in one streaming chunk (worker body). |
| `X = injectSpikes(X, idx, chan, tmpl, peakPos)` | `pipeline/private` | Add tmpl to column chan of X, tmpl(peakPos) landing on each idx. |
| `makePhyFixture(dir0, fs, opts)` | `pipeline/private` | Write a small Kilosort4/phy results folder (test fixture). |
| `R = mapChunks(fcn, names, opts)` | `pipeline/@EphysDataset/private` | R{i} = fcn(i) for every chunk, serially or on a process pool. |
| `[pool, nWorkers] = parallelChunkPool(plan, nChan, maxWorkers, copies, who)` | `pipeline/@EphysDataset/private` | Process pool and in-flight cap for mapping PLAN's chunks. |
| `in = resolveExportInputs(obj, opts, who)` | `pipeline/@EphysDataset/private` | Shared input resolution for exportChronux / exportFieldTrip. |
| `ok = setFileModifiedTime(file, t)` | `pipeline/private` | Set a file's modification time (best effort, via Java). |
| `writeDat(ffn, data, prec)` | `pipeline/private` | Write a flat little-endian binary .dat file (split-format fixture). |
| `writeInfoRHD(ffn, numAmp, Fs, numAux, opts)` | `pipeline/private` | Write a header-only info.rhd for the split layouts (test fixture). |
| `writeQString(fid, str)` | `pipeline/private` | Qt QString: uint32 length in BYTES, then uint16 per char. |
| `writeRhdChannel(fid, nativeName, customName, nativeOrder, signalType)` | `pipeline/private` | One channel record of an RHD2000 header (test fixture). |
| `writeRhdHeader(fid, Fs, ch, opts)` | `pipeline/private` | Write the header of an Intan RHD2000 file (test fixture). |
| `writeSyntheticRHD(ffn, ampRaw, digRaw, Fs, spb, opts)` | `pipeline/private` | Write a valid RHD2000 file with embedded data (test fixture). |
