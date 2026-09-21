The **Copy** tab copies a subject's recording sessions from the source (the lab NAS, or any folder tree laid out the same way) to local session folders: by hand, or automatically at an interval with a [scheduled copy](#scheduled-copy). It is the first tab because you normally copy the data before you do anything else with it. If your recordings are already local, skip to the [Project tab](Project-Tab).

A session is two files written by different programs, possibly on different computers with different clocks:

| Part | Where it is on the source |
| --- | --- |
| Epsych2 (ePsych) behavior file | `<ePsych root>/<SUBJ>/<SUBJ>_<yyMMdd>T<HHmmss>.mat` |
| the recording: an Intan RHX recording folder | `<recording root>/<SUBJ>/<SUBJ>_<yyMMdd>_<HHmmss>/` |
| or an Open Ephys GUI session folder (holding `Record Node <id>`) | `<recording root>/<SUBJ>/<SUBJ>_<yyyy-MM-dd>_<HH-mm-ss>[<appended text>]/` |

The tab finds both parts from their names, pairs each recording with its behavior file, and copies each pair to `<Destination>/<SUBJ>/<recording folder name>/`. Nothing on the source is ever modified, renamed, moved or deleted.

![Copy tab: a scheduled copy that has run, then Find sessions and Preview](images/app-copy-tab.png)

## Find the sessions

1. Enter the **Subject ID** exactly as it appears in the file names, e.g. `SUBJ-ID-1255`. Subjects are matched exactly: `SUBJ-ID-125` never matches `SUBJ-ID-1255_...`.
2. Pick **From**, and **To** for a range of days. Leave **To** blank (*same day*) for one day. A session that crosses midnight is listed under either day.
3. Check the three roots:

   | Field | Default |
   | --- | --- |
   | **ePsych root** | `S:/RIG3_Backup_2025/epsych_files/Data` |
   | **Recording roots** | `S:/RIG3_Backup_2025/intan_files/Data`. Several roots are separated by `;` (e.g. an Intan share and an Open Ephys share); **Browse...** adds one to the list |
   | **Destination** | `D:/EPHYS` |

4. Press **Find sessions**. It pairs by name, reads each recording's **Duration** from its headers (for **Min duration**), then the **Trials** of the listed ePsych files. A header that cannot be read is logged and leaves the cell blank.

A recording folder is recognised by its name: `<SUBJ>_<yyMMdd>_<HHmmss>` (Intan RHX) or `<SUBJ>_<yyyy-MM-dd>_<HH-mm-ss>` with any appended text (the Open Ephys GUI's session folder), with the subject matched exactly. An Open Ephys session is one row however many recordings it holds: it is copied whole (every Record Node and everything under it), and its duration is that of all its recordings.

The table lists one row per recording plus one row per ePsych file that has no recording. Rows are sorted by time. The summary line counts them, e.g. `2 paired, 0 stitched, 1 recording only, 1 ePsych only, 3 ambiguous; 2 ticked.`

| Column | Meaning |
| --- | --- |
| **Copy** | tick to include the row in Preview / Copy selected |
| **Status** | `paired`, `stitched`, `recording_only`, `epsych_only` or `ambiguous` (below) |
| **Recording folder** | the recording folder |
| **Format** | which reader reads it: `Intan`, `Open Ephys` or `Binary` (blank when none does) |
| **Recording time** | the start time in the folder name |
| **Duration** | recording length, read from its headers (Intan `.rhd` headers and `.dat` sizes; Open Ephys sample counts) |
| **ePsych file**, **ePsych time** | the behavior file and the start time in its name (a stitched row lists every file, joined by `+`) |
| **Trials** | number of trials in the ePsych file (the total for a stitched row) |
| **ePsych - recording** | the time difference (negative: behavior started first, which is normal) |
| **Destination** | the local folder the session goes to |
| **Result**, **Message** | what Preview or Copy did with the row |
| **Note** | why a row is unpaired or ambiguous; each file's start for a stitched row |

The log pane under the table records every step, including names in the subject folders that did not parse. Those are skipped, never guessed at.

## How recordings and behavior files are paired

Only the timestamps in the names are used. An ePsych file is a candidate for a recording when it starts no more than **Max lead (min)** before the recording (default 10 minutes) and no more than **Max lag (min)** after it (default 2 minutes, which allows for clock skew between the computers).

All candidates are resolved together, one-to-one, nearest |Δt| first. A file therefore goes to the recording it is closest to, not to whichever recording happened to be listed first. When a file has a second candidate whose |Δt| is within **Ambiguity margin (s)** (default 30 s) of the best one, the pairing is not trusted. Every file in that connected group of candidates is marked `ambiguous`, and none of them is paired.

A recording shorter than **Min duration (min)** (default 2; 0 pairs every recording) takes no part in the pairing, so an aborted recording can neither claim the ePsych file nor make the real recording ambiguous. It is listed as `recording_only` with the reason in **Note**. A recording whose headers cannot be read has no known duration and is paired as usual.

| Status | Row colour | Ticked after Find | Copied |
| --- | --- | --- | --- |
| `paired` | white | yes | yes |
| `stitched` | blue | yes, when stitched | yes, with its ePsych files stitched into one |
| `recording_only` (recording without behavior), `epsych_only` (behavior without recording, e.g. an aborted session) | orange | no | only if you tick it |
| `ambiguous` | red | no, and it cannot be ticked | never: pair these files by hand, or stitch them |

## Stitching ePsych files

When ePsych was stopped and started again during one recording, the recording has several ePsych files, and pairing gives it at most one of them. Select the recording's row and the rows holding its other ePsych files (click, then Ctrl- or Shift-click) and press **Stitch selected rows**. Rows of any status can be merged, including ambiguous rows and a row stitched earlier; the rows must hold exactly one recording folder and at least two ePsych files. **Unstitch** puts the selected stitched rows back as Find sessions paired them. Stitching and unstitching only change the table.

The files are always stitched in chronological order, whatever order the rows are selected in. The copy writes them as one Epsych2 session, `<earliest file name>_stitched.mat`, in place of the individual files, so the session folder holds a single behavior file as usual. **Preview** stitches the files in memory, so files that cannot be stitched (different subjects, a session that starts before the previous one's last trial, no start time) fail the row before anything is copied. The stitched file is checked right after it is written: it must list the same source files and sizes and hold as many trials as they do; with `hash`, its `Data` and `Info` must also equal a fresh stitch of the sources.

## Preview and copy

| Control | Effect |
| --- | --- |
| **Verify** | checked once a session has been copied. `size`: every copy has its source's size. `hash`: also a SHA-256 checksum of the source and the copy (reads every file twice more) |
| **If it exists** | for a destination folder that exists, is not empty and does not match the source: `resume` (default) completes it, copying only the files that are missing or differ; `skip` leaves it alone; `error` reports it as `failed`. One that already matches is reported `already_present`. A file that is not in the source is never touched |
| **Preview (dry run)** | reports what a copy would do, including a free-space check and how much of a partial copy is already there. Writes nothing |
| **Copy selected** | copies the ticked rows **in the background**: the app stays usable while the files move. The button becomes **Cancel copy**, which stops after the file being copied; what has been copied is kept, and `resume` completes it later |
| **After copying, open the copied sessions as the project** | after a copy with no failed session, sets the Project root to the folder holding the copied (and already present) sessions, scans it and makes the first copied session the active dataset (for an Open Ephys session read as one dataset per recording, its first part) |

**How a copy works.**

- Before anything is written, the free space under **Destination** is checked against the total size, and the copy stops if there is too little.
- The copying runs outside MATLAB, in a detached copy engine (`copy_engine.ps1`, Windows PowerShell), which runs `robocopy` once per source folder rather than once per file, in restartable mode with retries, and never with mirror, move or purge options. The robocopy log goes to `session_copy_robocopy.log` in the session folder. Because the engine is a separate process, a copy even survives closing the app; the app says so before it closes.
- **Resuming.** robocopy finishes a partially transferred file instead of starting it again, and skips a file that is already there with the same size and timestamp. With **If it exists** = `resume`, a destination that holds part of a session is therefore completed rather than refused. This makes a cancelled copy, a full disk or a dropped network share recoverable: press **Copy selected** again.
- A whole session is copied before any of it is verified, so a session that fails verification keeps its complete partial copy and is marked `failed`. Each session is handled separately, so one failure does not stop the others. Failed sessions raise one alert that lists why.
- A session that another copy is writing at that moment (a scheduled copy, or a copy in another MATLAB) is `skipped`, with a message saying so. Copy it again once the other copy has finished.

**Watching a copy.** While a batch is in flight, a progress panel opens above the table: what is being done to which session (`Copying session 2 of 4 ...`, `Verifying (SHA-256) ...`, `Stitching ePsych files for ...`), a bar and percentage for the whole batch, the bytes that have moved, the file the engine is on, the rate and the time left. The **Result** column shows the session in flight with its own percentage and the sessions behind it as `waiting`. The **Copy** button in the tab strip turns blue for as long as a copy runs, so it can be seen from any tab.

**Results.** The **Result** column shows `planned` (Preview), `copying`, `copied`, `already_present`, `skipped`, `failed` or `cancelled`.

**Session manifest.** Each copied session folder gets a `session_manifest.json`. It records:

- the source and destination paths, the reader of the recording, and both start times with their difference;
- the pairing status;
- every file's size (and checksums when computed), and how many files were already there;
- for a stitched session, the stitched file and each source ePsych file with its trial count;
- the copy start and finish times, `verify` and `ifExists`;
- the computer, the user, and the function version and git commit.

See [File formats](File-Formats#copied-session-folder) for every field.

## Scheduled copy

The **Scheduled copy** panel sets up a Windows Task Scheduler task that copies new sessions at an interval. The task starts MATLAB in the background (`MATLAB.exe -batch`: no desktop, no window), which finds and copies the new sessions and exits. Neither the app nor MATLAB has to be open, so sessions keep arriving in the destination for as long as the computer is on.

A schedule copies with the roots, destination, pairing options, **Verify** and **If it exists** above, as they are when it is saved. The panel holds only what is its own:

| Control | Meaning |
| --- | --- |
| **Subjects** | subject IDs separated by spaces or commas; each is searched as **Find sessions** searches it. Blank: the Subject ID above |
| **Every (min)** | how often Windows starts a run, 5 to 1440 (default 60). Runs are on the clock: every 60 min is on the hour, every 15 min on the quarter hours |
| **Days back** | each run searches this many days, ending today (default 3; 1 = today only). A session already copied is recognised by its sizes and left alone, so looking back costs little. It is how a run missed while the computer was off, or the source unreachable, is caught up |
| **Quiet (min)** | a session whose source changed within this many minutes is left for a later run (default 15), so a recording that is still being written, or still being synced to the source, is never copied half way. Every file and folder of the session counts |
| **Run** | **while I am signed in** (default): whenever you are signed in to Windows, with the screen locked too; no password. **even when I am signed out**: also after a restart or a sign-out. Windows asks for your password once, in a console window of its own, and keeps it with the task; the app never sees it (see below) |
| **Save schedule** | saves the settings and creates (or replaces) the task |
| **Remove** | deletes the task. Copies already made, the log and the last run's summary are kept |
| **Run now** | has Windows start a run at once, in the background |
| **Open log** | the schedule's log: every run, every session |

The line under the controls says when the next run is and how the last one went, e.g. `Every 60 min, while you are signed in: SUBJ-ID-1255 to D:/EPHYS. Next run 15:00. Last run 14:00: 2 copied, 3 ambiguous, 2 unpaired.` Hover over it for the settings and what the last run did with each session it did not find already copied. It is refreshed when the Copy tab is shown and, while a run is under way, every few seconds. Problems are shown in red: a failed run, a password Windows no longer accepts, a task disabled in Task Scheduler, or code or a MATLAB that has moved.

**What a run copies**: the paired sessions of the days searched, with the same checks as **Copy selected**. A run leaves these alone, and reports them in the log and on the status line:

| Status | Session |
| --- | --- |
| `ambiguous` | an ambiguous pairing, never copied automatically (as on the tab) |
| `unpaired` | recording only or ePsych only |
| `needs_stitching` | a paired recording with another ePsych file that starts during it: ePsych was restarted. Stitch the files on this tab and copy it from here |
| `stitched_by_hand` | a session copied by hand with stitched ePsych files (its `session_manifest.json` says so): copying its paired row would add a second behavior file to the folder |
| `skipped` | its source changed within the quiet time, or another copy is writing it at that moment. A later run takes it |

**Running while signed out.** A task that runs while nobody is signed in needs your password, and Windows asks for it when you save; save the schedule again after your password changes. Some accounts (for example on a managed domain) are not allowed to run tasks while signed out: Windows then refuses, and the status line says so; use **while I am signed in** instead. Mapped drive letters such as `S:` do not exist outside a sign-in, so in this mode the roots are saved as the share's UNC path (`\\server\share\...`).

**The task** is `\ephys_analysis\Copy sessions (<user>)` in Task Scheduler. It never runs twice at once, runs on battery, starts a run missed while the computer was off or asleep as soon as it is back, and stops a run after 12 h. It runs the code and the MATLAB it was saved from, so save the schedule again after moving the code or changing MATLAB. MATLAB starts in the schedule's folder (`%LOCALAPPDATA%\ephys_analysis\copy_schedule`), whose empty `startup.m` it runs instead of yours. That folder also holds the settings, the log, the last run's summary and MATLAB's own output of the last run; see [Output files](Output-Files#copied-sessions-and-the-scheduled-copy).

## After copying

A copied session folder holds the recording (the Intan files, or the Open Ephys Record Nodes), the ePsych `.mat` under its original name (or the one stitched file), `session_manifest.json` and `session_copy_robocopy.log`. It is an ordinary recording folder: scan it on the [Project tab](Project-Tab). A dataset with no behavior file associated takes the one Epsych2 file in its own folder when it is scanned, so the **Behavior** column is filled without any behavior search folders. An Open Ephys session needs the Open Ephys options and name pattern of the [Project tab](Project-Tab#open-ephys-sessions).

Because `session_manifest.json` records where each file came from and its size, the [Clean up tab](Clean-Up-Tab) can later delete the local raw recording of a preprocessed session, when the source still holds every file with the same size, and tell you where to copy it back from.

The tab's settings (subject, roots, pairing and copy options, but not the dates) are saved in the app preferences. The scheduled copy keeps its own settings file, which its task reads.

## From a script

The tab only collects settings and shows results. The same work is done by functions, which work the same from a script:

```matlab
T = findCopySessions("SUBJ-ID-1255", "260916");              % one day ("yyMMdd"), or [datetime datetime]
T(T.Status ~= "paired", :)                                    % look at what did not pair
R = copySessions(T(T.Status == "paired", :));                 % dry run (the default)
R = copySessions(T(T.Status == "paired", :), DryRun=false, Verify="hash");
T = stitchCopySessions(T, [2 3]);                             % one recording, two ePsych files

[R, job] = copySessions(T, DryRun=false, Background=true);    % returns at once
while ~job.Done
    [R, job] = copySessions(job);                             % poll; no waiting
end

sch = CopySchedule;                                           % this Windows user's scheduled copy
s = CopySchedule.defaults();                                  % roots, pairing, EveryMin=60, LookBackDays=3, QuietMin=15, ...
s.Subjects = ["SUBJ-ID-1255" "SUBJ-ID-1256"];
sch.save(s);                                                  % write the settings, create the task
st = sch.status();                                            % next run, last run, problems
out = CopySchedule.copyNew(s);                                % one run's work, in this MATLAB
```

`findCopySessions` errors with `findCopySessions:RootNotFound` when a root is not a folder (for example, when the source drive is not mounted). `copySessions` defaults to a dry run; pass `DryRun=false` to copy. It copies unpaired rows only with `IncludeUnpaired=true`, never copies ambiguous rows, and skips a row whose source changed less than `MinQuietTime` ago. See [Functions](API-Functions#copysessions) for every option, and [CopySchedule](API-CopySchedule) for the scheduled copy.
