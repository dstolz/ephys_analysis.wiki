`CopySchedule` is the **scheduled copy**: a Windows Task Scheduler task that copies the new sessions of chosen subjects from the source at an interval, with no MATLAB open. A `CopySchedule` object names one schedule (its folder and its task) and saves, starts, reads and removes it; the static methods hold the work a run does. The [Copy tab](Copy-Tab#scheduled-copy) edits it, and a script can do the same.

Source: [pipeline/CopySchedule.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/CopySchedule.m).

<!-- toc -->
**Contents**

- [Construction](#construction)
- [Settings](#settings)
- [Saving, starting, removing](#saving-starting-removing)
- [What a run does](#what-a-run-does)
- [The task](#the-task)
- [Files](#files)
- [Error identifiers](#error-identifiers)
- [Reference](#reference)

<!-- /toc -->

## Construction

```matlab
sch = CopySchedule;                                              % this Windows user's schedule
sch = CopySchedule(Folder="C:\tmp\sched", TaskName="\ephys_analysis_test\t");   % another one
```

`Folder` defaults to `%LOCALAPPDATA%\ephys_analysis\copy_schedule` (`CopySchedule.defaultFolder()`) and `TaskName` to `\ephys_analysis\Copy sessions (<user>)` (`CopySchedule.defaultTaskName()`, in the Task Scheduler folder `CopySchedule.TaskFolder`), so each Windows user has one schedule. Constructing an object touches nothing on disk or in Task Scheduler. `sch.settingsFile()` and `sch.logFile()` are the paths of `schedule.json` and `copy_schedule.log` in `Folder`.

## Settings

`CopySchedule.defaults()` returns the settings of a new schedule, a struct with these fields:

| Field | Default | Meaning |
| --- | --- | --- |
| `Subjects` | none | subject IDs and patterns (string array), searched as `findCopySessions` searches them: `"SUBJ-ID-12*"` is every subject whose folder name starts `SUBJ-ID-12`, `"*"` every subject. One string separated by commas, semicolons or spaces also works; with `*` among them it is `*`. Each run looks at the subject folders on the source again, so a new subject that matches is copied from the first run after its folder appears |
| `EpsychRoot`, `DestRoot` | `S:/RIG3_Backup_2025/epsych_files/Data`, `D:/EPHYS` | the ePsych source root and the destination, as for [`findCopySessions`](API-Functions#findcopysessions) |
| `RecordingRoots` | `S:/RIG3_Backup_2025/intan_files/Data` | the roots of the recording folders: a string array, or one string of roots separated by semicolons. Folder names are matched with `findCopySessions`' default `NamePatterns` (Intan RHX, Open Ephys GUI and TDT Synapse blocks) |
| `MaxLeadMin`, `MaxLagMin`, `MarginSec`, `MinDurationMin` | 10, 2, 30, 2 | the pairing (minutes, minutes, seconds, minutes) |
| `Verify` | `"size"` | `"size"` \| `"hash"`, as for [`copySessions`](API-Functions#copysessions) |
| `IfExists` | `"resume"` | `"resume"` \| `"skip"` \| `"error"` |
| `IncludeUnpaired` | `false` | also copy recording-only and ePsych-only sessions |
| `EveryMin` | 60 | minutes between runs, 5 to 1440. Runs are on the clock: the first is at the next multiple of the interval since midnight |
| `LookBackDays` | 3 | each run searches the days `[today - LookBackDays + 1, today]` |
| `QuietMin` | 15 | minutes a session's source must have been unchanged before it is copied (`copySessions` `MinQuietTime`) |
| `RunWhen` | `"signed_in"` | `"signed_in"`: runs while this user is signed in, with the screen locked or not; no password. `"always"`: also signed out and after a restart; Windows asks for the password once and keeps it with the task |
| `Start`, `Code`, `Matlab`, `Saved`, `SavedBy` | `""` | filled in by `save`: the first run, the pipeline folder and the MATLAB the task runs, when and by whom it was saved |

`CopySchedule.normalize(s)` fills in missing fields, fixes the types a JSON round trip changes (one subject comes back as a char) and checks every value, raising `CopySchedule:BadSettings` that names the first bad one. Every method that takes settings normalizes them first.

## Saving, starting, removing

| Call | What it does |
| --- | --- |
| `s = sch.save(s)` | normalizes `s`; for `RunWhen="always"` turns the roots on mapped network drives into UNC paths (`uncPath`), since a drive letter exists only inside a sign-in; fills in `Start`, `Code`, `Matlab`, `Saved`, `SavedBy`; writes `startup.m` and `task.xml`; creates (or replaces) the task with `schtasks`; and only then replaces `schedule.json`, so a refused task leaves an earlier schedule as it was. Returns the settings as saved |
| `sch.startNow()` | has Task Scheduler start a run now; returns at once |
| `sch.remove()` | deletes the task (and its Task Scheduler folder once empty), `schedule.json` and `task.xml`. Copies already made, the log and the last run's summary stay |
| `s = sch.read()` | the saved settings, or `[]` |
| `st = sch.status()` | the state below |

With `RunWhen="always"`, `save` runs `schtasks /Create ... /RU <user> /RP *` in a console window of its own, where Windows asks for the password; MATLAB waits until the window closes and never sees the password.

`status` returns a struct:

| Field | Meaning |
| --- | --- |
| `Scheduled`, `Enabled`, `Running` | the task exists, is enabled, is running now |
| `RunWhen`, `EveryMin` | read back from the task |
| `NextRun` | the next run (`NaT` when none), worked out from the task's start and interval |
| `LastResult` | Task Scheduler's last result: MATLAB's exit code, or a Windows code when a run could not start |
| `Problem` | what keeps the schedule from working, in words: a failed start (a password Windows no longer accepts, an account not allowed to run tasks signed out, MATLAB or the code gone), a disabled task, settings that cannot be read, a task deleted outside the app. `""` when nothing |
| `Settings` | the saved settings, or `[]` |
| `LastRun` | the last run's summary (below), or `[]` |

## What a run does

The task runs `CopySchedule.runTask(<Folder>\schedule.json)` in `MATLAB -batch`. It appends every line to `copy_schedule.log`, writes `last_run.json` when the run starts (`State` `"running"`) and again when it ends, and returns MATLAB's exit code: 0 when everything went through, 1 when a session failed or the run could not do its work (no destination, no source, bad settings). With the [lab database](Lab-Database) on, the run ends by sending what the copy recorded, for a minute at most (what is left waits for the next run or an app); that does not change the exit code.

The work itself is `out = CopySchedule.copyNew(s)`, which a script can call in its own MATLAB. For each subject it runs `findCopySessions` over the days searched, leaves some rows alone, and copies the rest with `copySessions(..., DryRun=false, MinQuietTime=minutes(s.QuietMin))`. A destination root that does not exist is reported, never created (a disconnected disk). `out` has `Days`, `Sessions` (a table: `Subject`, `Session`, `DestDir`, `Status`, `Message`, one row per session found) and `Errors` (what stopped a subject, or the whole run). `Status` is one of `CopySchedule.Statuses`:

| Status | Session |
| --- | --- |
| `copied`, `failed`, `canceled` | as `copySessions` reports them |
| `already_present` | as `copySessions` reports it, or left alone by the run: a session copied before, whose `session_manifest.json` records a finished copy or from which Clean up removed files (it holds a `<Name>_cleanup.json`). It is left as it is even when files are missing from it: copying files back is done on the Copy tab. A recording copied on its own before its ePsych file existed is the exception: once it pairs, the run adds the ePsych file |
| `skipped` | its source changed within `QuietMin`, or another copy batch is writing its folder at that moment |
| `ambiguous` | an ambiguous pairing: never copied automatically |
| `unpaired` | recording only or ePsych only, unless `IncludeUnpaired` |
| `needs_stitching` | a paired recording with an ePsych-only file that starts during it (between its start and its start plus its duration), and that file: ePsych was restarted, and the files are to be stitched by hand |
| `stitched_by_hand` | its destination was copied by hand as a stitched session (`session_manifest.json` has `pairingStatus` `"stitched"`); copying the paired row would add a second behavior file to the folder |

`CopySchedule.countText(out.Sessions.Status)` gives the one-line count, e.g. `2 copied, 3 ambiguous, 2 unpaired.`, and `CopySchedule.subjectText(s.Subjects)` the subjects in words (`"every subject"` for `"*"`).

## The task

`CopySchedule.taskXml(s, taskName, settingsFile)` returns the task definition (Task Scheduler XML, schema 1.2). The task:

- starts at `Start` and repeats every `EveryMin` minutes, indefinitely;
- never runs twice at once (`IgnoreNew`), runs on battery, starts a run missed while the computer was off or asleep as soon as it is back, never wakes the computer, and stops a run after 12 h;
- runs as the user who saved it: `InteractiveToken` for `"signed_in"`, `Password` for `"always"`;
- runs `<Matlab>\bin\win64\MATLAB.exe -sd <Folder> -batch "addpath('<Code>'); exit(CopySchedule.runTask('<Folder>\schedule.json'))" -logfile <Folder>\matlab.log`. It starts `bin\win64\MATLAB.exe` rather than the `bin\matlab.exe` launcher, a console program that would open a window at every run. Starting in `Folder`, MATLAB runs the empty `startup.m` there instead of the user's own.

Save the schedule again after moving the code or changing MATLAB; `status` reports either as a `Problem`.

## Files

In `Folder`:

| File | Contents |
| --- | --- |
| `schedule.json` | the settings |
| `task.xml` | the task definition as created (UTF-16, which `schtasks` needs) |
| `startup.m` | the empty startup file MATLAB runs instead of the user's |
| `copy_schedule.log` | every run's log, appended; past 5 MB it becomes `copy_schedule.1.log` |
| `last_run.json` | the last run: `State`, `Started`, `Finished`, `Host`, `User`, `Pid`, `Days`, `Errors`, `Sessions` |
| `matlab.log` | MATLAB's own output of the last run (a startup error lands here) |

See [File formats](File-Formats#scheduled-copy) for the JSON fields.

## Error identifiers

| Identifier | Raised when |
| --- | --- |
| `CopySchedule:BadSettings` | a setting is missing or out of range (the message names it) |
| `CopySchedule:NotWindows` | `save` or `startNow` off Windows |
| `CopySchedule:NotCreated` | Task Scheduler did not create the task: the `schtasks` message, or the password window was closed or the password refused |
| `CopySchedule:CannotWrite` | a file of the schedule could not be written |
| `CopySchedule:NotScheduled` | `startNow` with no task |
| `CopySchedule:Running` | `startNow` while a run is under way |
| `CopySchedule:Disabled` | `startNow` on a task disabled in Task Scheduler |

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [pipeline/CopySchedule.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/CopySchedule.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Folder` | `(1,1) string` | SetAccess=immutable | the settings, the log and the last run's summary |
| `TaskName` | `(1,1) string` | SetAccess=immutable | the Windows Task Scheduler task, with its folder |
| `TaskFolder` | = `"\ephys_analysis"` | Constant |  |
| `Statuses` | = `["copied", "already_present", "skipped", "failed", "canceled", "ambiguous", "unpaired", "needs_stitching", "stitched_by_ …` | Constant | What a run can do with a session: copySessions' CopyStatus values, then the reasons a run leaves one alone. |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = CopySchedule(opts)`](#copyschedulecopyschedule) | Copy new sessions from the source at an interval, without MATLAB open. |

#### Public methods

| Method | Description |
| --- | --- |
| [`f = logFile(obj)`](#copyschedulelogfile) | Every run's log: copy_schedule.log in Folder. |
| [`s = read(obj)`](#copyscheduleread) | The saved settings, or [] when none are saved. |
| [`remove(obj)`](#copyscheduleremove) | Delete the task and the saved settings. |
| [`s = save(obj, s)`](#copyschedulesave) | Save the settings and create (or replace) the Windows task. |
| [`f = settingsFile(obj)`](#copyschedulesettingsfile) | The saved settings: schedule.json in Folder. |
| [`startNow(obj)`](#copyschedulestartnow) | Start a run now, as the task (returns at once). |
| [`st = status(obj)`](#copyschedulestatus) | Whether the task exists, when it runs next and how the last run went. |

#### Static methods

| Method | Description |
| --- | --- |
| [`out = copyNew(s, opts)`](#copyschedulecopynew) | One run's work, in this MATLAB: find the new sessions and copy them. |
| [`s = countText(status)`](#copyschedulecounttext) | "2 copied, 1 already present" for a list of session statuses. |
| [`f = defaultFolder()`](#copyscheduledefaultfolder) | %LOCALAPPDATA%\ephys_analysis\copy_schedule (tempdir without LOCALAPPDATA). |
| [`s = defaults()`](#copyscheduledefaults) | The settings of a new schedule (see the class help). |
| [`n = defaultTaskName()`](#copyscheduledefaulttaskname) | "\ephys_analysis\Copy sessions (&lt;user&gt;)": one task per Windows user. |
| [`s = normalize(s)`](#copyschedulenormalize) | Settings with the defaults filled in, types fixed and values checked. |
| [`code = runTask(file)`](#copyscheduleruntask) | One scheduled run, as the task runs it: returns MATLAB's exit code. |
| [`t = subjectText(subjects)`](#copyschedulesubjecttext) | The Subjects setting in words: "SUBJ-ID-1255, SUBJ-ID-13*", or "every subject" for "\*". |
| [`xml = taskXml(s, taskName, settingsFile)`](#copyscheduletaskxml) | The Task Scheduler definition (XML, schema 1.2) of a schedule. |
| [`p = uncPath(p)`](#copyscheduleuncpath) | A path on a mapped network drive, spelled with the share's UNC path. |

#### Method details

##### CopySchedule.CopySchedule

```matlab
obj = CopySchedule(opts)
```

Copy new sessions from the source at an interval, without MATLAB open.

Source: [pipeline/CopySchedule.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/CopySchedule.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Folder` | `(1,1) string` | `CopySchedule.defaultFolder()` |  |
| `TaskName` | `(1,1) string` | `CopySchedule.defaultTaskName()` |  |

<details><summary>Help text</summary>

```text
  A schedule is the Copy tab's settings (the subjects, the source roots
  and the destination, the pairing and copy options) plus how often to
  run and how many days back to look. CopySchedule saves them as a JSON
  file and creates a Windows Task Scheduler task that starts MATLAB in
  the background (MATLAB -batch: no desktop, no window) at that interval.
  Each run finds the subjects' sessions of the last few days
  (findCopySessions), copies the ones that are not there yet
  (copySessions) and exits. Neither the app nor any MATLAB has to be
  open: the copies go on for as long as the computer is on (and, by
  default, someone is signed in; see RunWhen). The app's Copy tab edits
  the schedule and shows how its last run went.

    sch = CopySchedule;                   % this Windows user's schedule
    s = CopySchedule.defaults();
    s.Subjects = "SUBJ-ID-1255";          % or "SUBJ-ID-12*", or "*" for every subject
    sch.save(s);                          % write the settings, create the task
    st = sch.status();                    % the task, its next run, the last run
    sch.startNow();                       % a run now, in the background
    sch.remove();                         % delete the task (copies are kept)

    out = CopySchedule.copyNew(s);        % one run's work, in this MATLAB

  What a run copies. For each subject, the sessions of the days
  [today - LookBackDays + 1, today] are found and paired as Find sessions
  pairs them, and the paired ones are copied (IncludeUnpaired adds the
  recording-only and ePsych-only ones) with IfExists and Verify as set:
  one whose copy did not finish (canceled, failed, or cut off) is
  completed. A run leaves alone, and reports:
    already_present   a session copied before: its session_manifest.json
                      records a finished copy, or Clean up removed files
                      from it (its <Name>_cleanup.json). It is left as it
                      is even when files are missing from it: copying
                      files back is done on the Copy tab. A recording
                      copied on its own before its ePsych file existed
                      is not: once it pairs, the run adds the ePsych file
    ambiguous         a pairing that is ambiguous (never copied
                      automatically, as on the Copy tab)
    needs_stitching   a paired recording with another ePsych file that
                      starts during it: ePsych was restarted, and the
                      files are to be stitched by hand on the Copy tab
    stitched_by_hand  a session whose copy was made by hand, stitched
                      (its session_manifest.json says so), with the
                      ePsych files it was stitched from
    unpaired          a recording-only or ePsych-only session, unless
                      IncludeUnpaired
    skipped           a session whose source changed within the last
                      QuietMin minutes (still being recorded, or synced
                      to the source?), or that another copy is writing
                      at that moment (copySessions); a later run takes it

  Precompute. With Precompute naming steps, a run then readies the
  copied sessions of its days for curation (SessionPrecompute.run):
  every session copied, already present or stitched by hand, oldest
  first, with the pipeline config PrecomputeConfig, which is read
  again on each run. What is already current is only checked, so a
  session left over (the time limit, a session another session was
  running the pipeline on, ICA components chosen since) is taken by a
  later run. No step is started PrecomputeMaxMin minutes after the
  precompute began; one under way finishes. A step that fails does not
  make the run fail: the copies are its work. The last run's summary
  (Precompute, a table as SessionPrecompute.run's) says what was done.

  Settings (CopySchedule.defaults)
    Subjects          subject IDs and patterns (string array), searched as
                      findCopySessions searches them: "SUBJ-ID-12*" is
                      every subject whose folder name starts SUBJ-ID-12,
                      "*" every subject. Each run looks at the subject
                      folders on the source again, so a new subject that
                      matches is copied from the first run after its
                      folder appears
    EpsychRoot, DestRoot
    RecordingRoots    roots of the recording folders (string array, or one
                      string of them separated by semicolons); the folder
                      names are matched with findCopySessions' default
                      NamePatterns (Intan RHX, Open Ephys GUI and TDT
                      Synapse blocks)
    MaxLeadMin, MaxLagMin, MarginSec, MinDurationMin
                      pairing, as findCopySessions (minutes / seconds)
    Verify            "size" (default) | "hash"
    IfExists          "resume" (default) | "skip" | "error"
    IncludeUnpaired   (default false)
    EveryMin          minutes between runs, 5 to 1440 (default 60). Runs
                      are on the clock: every 60 min is on the hour
    LookBackDays      days each run searches, ending today (default 3)
    QuietMin          minutes a session's source must have been unchanged
                      before it is copied (default 15)
    RunWhen           "signed_in" (default): runs while this Windows user
                      is signed in, with the screen locked or not; no
                      password is needed. "always": also while signed out
                      and after a restart; Windows asks for the user's
                      password once, in a console window of its own, and
                      keeps it with the task (save again after a password
                      change). Some accounts are not allowed to run tasks
                      while signed out, and Windows then refuses it. Drive
                      letters of network shares exist only inside a
                      sign-in, so they are saved as UNC paths
    Precompute        steps to precompute after copying (string array of
                      SessionPrecompute.Steps: "pairing", "ica",
                      "artifacts", "envelope"; default none: off)
    PrecomputeConfig  the pipeline config (.json) the precompute uses:
                      the one you curate with (needed with Precompute)
    PrecomputeMaxMin  minutes after which a run starts no further
                      precompute step, 1 to 720 (default 120), so new
                      sessions are not held up for long: runs never
                      overlap
    PrecomputeParallel  artifact detection on the config's process
                      pool (default false: one chunk at a time, which
                      leaves the computer free for curating)
  save also records Start (the first run), Code (the pipeline folder the
  task runs), Matlab (the MATLAB it starts), Saved and SavedBy.

  The task. "\ephys_analysis\Copy sessions (<user>)" starts at the
  interval, never twice at once, also on battery; a run missed while the
  computer was off or asleep starts as soon as it is back, and a run is
  stopped after 12 h. It runs
    <Matlab>\bin\win64\MATLAB.exe -sd <Folder> -batch "addpath('<Code>');
      exit(CopySchedule.runTask('<Folder>\schedule.json'))" -logfile <Folder>\matlab.log
  Starting in Folder, MATLAB runs the empty startup.m kept there rather
  than the user's own. Save the schedule again after moving the code or
  changing MATLAB.

  Files, in Folder (default %LOCALAPPDATA%\ephys_analysis\copy_schedule)
    schedule.json       the settings
    copy_schedule.log   every run's log, appended (the previous 5 MB are
                        kept in copy_schedule.1.log)
    last_run.json       the last run: state, start and finish, what it
                        did with each session
    matlab.log          MATLAB's own output of the last run
    task.xml            the task definition, as created
    startup.m           see above

  See also findCopySessions, copySessions, EphysPipelineApp.

Constructor:
  This Windows user's schedule, or one elsewhere (for tests).
```

</details>

##### CopySchedule.copyNew

```matlab
out = copyNew(s, opts)
```

One run's work, in this MATLAB: find the new sessions and copy them.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `s` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `LogFcn` |  | `[]` |  |
| `Today` | `(1,1) datetime` | `datetime('today')` |  |

<details><summary>Help text</summary>

```text
  OUT = CopySchedule.copyNew(S) searches the subjects of S (the
  IDs, and the subject folders its patterns match now) over the
  last S.LookBackDays days and copies what a scheduled run copies
  (see the class help), one subject after another. It asks
  nothing and opens nothing. OUT has
    Days      [first last] day searched
    Sessions  table (Subject, Session, DestDir, Status, Message),
              one row per session found; Status is one of
              CopySchedule.Statuses
    Errors    what stopped a subject, or the whole run (strings)
    Precompute  with S.Precompute, SessionPrecompute.run's table
              for the sessions of those days that are copied
              (see the class help); empty otherwise
    PrecomputeError  why the precompute could not run at all
              (its config not there, say); "" otherwise. It
              is not among Errors: the copies went through
  Options: LogFcn (default: print), Today (default: today).
```

</details>

##### CopySchedule.countText

```matlab
s = countText(status)
```

"2 copied, 1 already present" for a list of session statuses.

##### CopySchedule.defaultFolder

```matlab
f = defaultFolder()
```

%LOCALAPPDATA%\ephys_analysis\copy_schedule (tempdir without LOCALAPPDATA).

##### CopySchedule.defaults

```matlab
s = defaults()
```

The settings of a new schedule (see the class help).

##### CopySchedule.defaultTaskName

```matlab
n = defaultTaskName()
```

"\ephys_analysis\Copy sessions (&lt;user&gt;)": one task per Windows user.

##### CopySchedule.logFile

```matlab
f = logFile(obj)
```

Every run's log: copy_schedule.log in Folder.

##### CopySchedule.normalize

```matlab
s = normalize(s)
```

Settings with the defaults filled in, types fixed and values checked.

<details><summary>Help text</summary>

```text
  Errors with CopySchedule:BadSettings naming the first bad value.
  Subjects may be one string of IDs and patterns separated by
  commas, semicolons or spaces; with "*" among them it is "*".
  Fields that are not settings are dropped.
```

</details>

##### CopySchedule.read

```matlab
s = read(obj)
```

The saved settings, or [] when none are saved.

##### CopySchedule.remove

```matlab
remove(obj)
```

Delete the task and the saved settings.

<details><summary>Help text</summary>

```text
  Copies already made are not touched, and the log and the last
  run's summary are kept.
```

</details>

##### CopySchedule.runTask

```matlab
code = runTask(file)
```

One scheduled run, as the task runs it: returns MATLAB's exit code.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  Reads the settings in FILE, runs copyNew and keeps its record
  next to FILE: every line in copy_schedule.log, the outcome in
  last_run.json (written once when the run starts, with State
  "running", and again when it ends). Returns 0 when everything
  went through and 1 when a session failed or the run could not
  do its work (the source or the destination not there, bad
  settings); Task Scheduler shows it as the task's last result.
  When the lab database is on, the run ends by sending what
  the copy recorded (labclient.Sync.flush, a minute at most); that
  does not change the exit code.
```

</details>

##### CopySchedule.save

```matlab
s = save(obj, s)
```

Save the settings and create (or replace) the Windows task.

<details><summary>Help text</summary>

```text
  Returns S as saved: normalized, network drive letters turned
  into UNC paths for RunWhen "always", and Start, Code, Matlab,
  Saved and SavedBy filled in. The settings file is replaced only
  once Windows has accepted the task, so a refused password leaves
  an earlier schedule as it was.
```

</details>

##### CopySchedule.settingsFile

```matlab
f = settingsFile(obj)
```

The saved settings: schedule.json in Folder.

##### CopySchedule.startNow

```matlab
startNow(obj)
```

Start a run now, as the task (returns at once).

##### CopySchedule.status

```matlab
st = status(obj)
```

Whether the task exists, when it runs next and how the last run went.

<details><summary>Help text</summary>

```text
  ST has
    Scheduled   the task exists
    Enabled     it is enabled
    Running     a run is under way
    RunWhen     "signed_in" | "always" (from the task; "" without one)
    EveryMin    minutes between runs (from the task; NaN without one)
    NextRun     datetime of the next run (NaT when none)
    LastResult  Task Scheduler's last result code (NaN without a task)
    Problem     what keeps the schedule from working, in words ("" when nothing)
    Settings    the saved settings ([] when none)
    LastRun     the last run's summary ([] when there has been none):
                State ("running" | "done" | "failed"), Started, Finished
                (datetimes), Days, Errors, Sessions (a table as copyNew's),
                Precompute and PrecomputeError (copyNew's)
```

</details>

##### CopySchedule.subjectText

```matlab
t = subjectText(subjects)
```

The Subjects setting in words: "SUBJ-ID-1255, SUBJ-ID-13*", or "every subject" for "\*".

##### CopySchedule.taskXml

```matlab
xml = taskXml(s, taskName, settingsFile)
```

The Task Scheduler definition (XML, schema 1.2) of a schedule.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `s` | `(1,1) struct` | *(required)* |  |
| `taskName` | `(1,1) string` | *(required)* |  |
| `settingsFile` | `(1,1) string` | *(required)* |  |

##### CopySchedule.uncPath

```matlab
p = uncPath(p)
```

A path on a mapped network drive, spelled with the share's UNC path.

<details><summary>Help text</summary>

```text
  "S:/data" becomes "\\server\share\data" when S: is a mapped
  network drive; any other path comes back as it is. A drive
  letter exists only inside a sign-in, so a task that runs signed
  out has to name the share itself.
```

</details>
