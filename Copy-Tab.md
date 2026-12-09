<!-- Generated from documentation/EphysPipelineApp.md ("## Copy") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

# Copy

Copies recording sessions from the source to local session folders: by hand,
or at an interval with a [scheduled copy](#scheduled-copy). Recordings that
are already local need no copy: start on the [Project](Project-Tab#project) tab. Each
session is two separate artifacts, written by different software (possibly on
different PCs and clocks):

| Artifact | Source path |
| --- | --- |
| ePsych behavior file | `<ePsych root>/<SUBJ>/<SUBJ>_<yyMMdd>T<HHmmss>.mat` |
| Intan RHX recording folder | `<recording root>/<SUBJ>/<SUBJ>_<yyMMdd>_<HHmmss>/` |
| Open Ephys GUI session folder | `<recording root>/<SUBJ>/<SUBJ>_<yyyy-MM-dd>_<HH-mm-ss>[<appended text>]/` (holding `Record Node <id>`) |
| TDT Synapse block | `<recording root>/<SUBJ>/<SUBJ>-<yyMMdd>-<HHmmss>/` (a tank named by the subject, holding the block's `.tsq` / `.tev`) |

A recording folder is recognized by its name (the name patterns
`{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}`,
`{SubjectID}_{Date:yyyy-MM-dd}_{Time:HH-mm-ss}*` and
`{SubjectID}-{Date:yyMMdd}-{Time:HHmmss}` (TDT), with the subject ID matched
exactly), and read by whichever reader claims it. A session is copied to
`<Destination>/<SUBJ>/<recording folder name>/`: the recording folder's
whole contents (for Open Ephys, the Record Nodes and everything under them),
the ePsych file under its original name,
`session_manifest.json` and `session_copy_robocopy.log`. Scanning the
destination as a project associates that ePsych file with the recording
(`associateFolderBehavior`), so the **Behavior** column is filled without
any behavior search folders.

![The Copy tab after Find sessions and Preview](images/app-copy-tab.png)

The tab only collects
settings and shows results. The pairing rules are in
[`findCopySessions`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/findCopySessions.m) and the copy rules in
[`copySessions`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/copySessions.m), which work the same from a
script:

```matlab
T = findCopySessions("SUBJ-ID-1255", "260916");                 % or [datetime datetime]
T = findCopySessions("SUBJ-ID-12*", "260916");                  % every subject whose folder matches
T = findCopySessions("", "260916");                             % every subject
R = copySessions(T(T.Status == "paired", :));               % dry run (the default)
R = copySessions(T(T.Status == "paired", :), DryRun=false, Verify="hash");
T = stitchCopySessions(T, [2 3]);                               % one recording, two ePsych files

[R, job] = copySessions(T, DryRun=false, Background=true);   % returns at once
while ~job.Done
    [R, job] = copySessions(job);                           % poll; no waiting
end
```

`findCopySessions` errors with `findCopySessions:RootNotFound` when a root is
not a folder (the source drive is not mounted, say). `copySessions` is a dry
run unless `DryRun=false`. It copies `recording_only` and `epsych_only` rows
only with `IncludeUnpaired=true`, never copies an ambiguous row, and with
`MinQuietTime` skips a row whose source changed less than that long ago.

| Control | Meaning |
| --- | --- |
| Subject ID, From, To | the subjects and an inclusive range of days (To blank = one day). **Subject ID** takes one or more IDs and patterns separated by spaces or commas. An ID is matched exactly: `SUBJ-ID-125` never matches `SUBJ-ID-1255_...`. In a pattern `*` stands for any run of characters and `?` for any one character, matched against the whole names of the subject folders under the roots (case sensitive, as the file names are): `SUBJ-ID-12*` is `SUBJ-ID-120`, `SUBJ-ID-1255`, ..., `SUBJ-ID-12?` only the 10-character ones. Blank (or `*`) is every subject, i.e. every folder directly under the ePsych root and the recording roots. Each subject is paired on its own, and the table lists one subject after another |
| ePsych root, Recording roots, Destination | defaults `S:/RIG3_Backup_2025/epsych_files/Data`, `S:/RIG3_Backup_2025/intan_files/Data`, `D:/EPHYS`. **Recording roots** is a list separated by `;` (e.g. an Intan share and an Open Ephys share); its **Browse...** adds a folder to the list. Each box is an editable drop-down: type a folder or pick one of the last 10 entered in that box (typed, picked or browsed to; newest first, each folder once whatever its case or slashes; for Recording roots, whole `;` lists). **Forget...** opens that box's list to remove entries from it (the box keeps what it shows, and no folder is touched). The lists are kept with the other Copy tab preferences |
| Max lead (min), Max lag (min) | an ePsych file is a candidate for a recording when it starts no more than *lead* before it (default 10) and no more than *lag* after it (default 2, for clock skew) |
| Ambiguity margin (s) | default 30; see below |
| Min duration (min) | default 2. A recording shorter than this is never paired; see below. 0 pairs every recording |
| Find sessions | pair by name, using the **Duration** of each recording (from its headers: Intan `.rhd` headers and `.dat` sizes, the Open Ephys sample counts of every recording in the session) for the minimum; then read the **Trials** (elements of the ePsych file's `Data`) of the listed sessions. A header that cannot be read is logged and leaves the cell blank. **Format** says which reader reads the folder (Intan, Open Ephys, Binary; blank when none does) |
| Verify | checked once a session has been copied. `size`: every copy has its source's size and modified time (to 2 s): robocopy gives a file its full size as soon as it starts it and the source's time only once it has finished it, so the size alone would pass a file stopped part way; `hash`: also a SHA-256 checksum of the source and the copy (reads every file twice more, in the engine), not read again for a session whose manifest already records matching checksums |
| If it exists | a destination folder that exists, is not empty and does not match the source (by size and time): `resume` (default) completes it, copying only the files that are missing or differ; `skip` leaves it alone; `error` reports it as `failed`. One that already matches is reported `already_present`. A file that is not in the source is never touched. A row whose session folder already holds another behavior file (the other pairing's: stitched against not stitched) fails whatever this says: remove that file by hand to copy the row |
| Stitch selected rows | merges the selected rows (click, then Ctrl- or Shift-click) into one `stitched` session: they must hold exactly one recording folder and at least two ePsych files. See [Stitching](#stitching-epsych-files) |
| Unstitch | puts the selected stitched rows back as Find sessions paired them |
| Preview (dry run) | reports what a copy would do, including a free-space check, how much of a partial copy is already there and how much is left to copy; writes nothing |
| Copy selected | copies the ticked rows **in the background**: the app stays usable, a progress panel opens above the table and the table's **Result** column tracks each row (see [Watching a copy](#watching-a-copy)). The button becomes **Cancel copy**, which stops at once: robocopy is ended, or the SHA-256 being taken stops part way, and the row becomes `canceled`. The file being copied or checksummed is left part way; what has been copied is kept, and **Copy selected** (`resume`) completes it later. With steps ticked on the [Precompute for curation](#precompute-for-curation) panel, the copied sessions are then precomputed in the background |
| After copying, open the copied sessions as the project | after a batch in which no session failed, sets the Project root to the folder holding the copied (and already present) sessions, scans it and makes the first copied session the active dataset (for an Open Ephys session split into one dataset per recording, its first part folder) |

The table lists one row per recording, and one per ePsych file that has no
recording, one subject after another, each by time. The line above it counts
the rows:
`2 paired, 0 stitched, 1 recording only, 1 ePsych only, 3 ambiguous; 2 ticked.`
The log under the table records every step, including
the names in the subject folders that did not parse: those are skipped,
never guessed at.

| Column | Meaning |
| --- | --- |
| Copy | tick to include the row in **Preview** and **Copy selected** |
| Status | `paired`, `stitched`, `recording_only`, `epsych_only` or `ambiguous` (see **Pairing** below) |
| Subject, Date | the session's subject ID, and the day it was recorded (the recording's start, else the ePsych file's); a header click sorts the sessions ([Sorted tables](App-Overview#sorted-tables)) |
| Recording folder, Format | the recording folder, and which reader reads it (`Intan`, `Open Ephys`, `Binary`; blank when none does) |
| Recording time, Duration | the start time in the folder name, and the length read from the headers |
| ePsych file, ePsych time, Trials | the behavior file, the start time in its name, and its number of trials (for a stitched row every file, joined by `+`, and the total) |
| ePsych - recording | the time between the two starts (negative: the behavior started first, which is normal) |
| Destination | the local session folder |
| Result, Message | what Preview or the copy did with the row: `planned` (Preview), `copying`, `copied`, `already_present`, `skipped`, `failed` or `canceled` |
| Note | why a row is unpaired or ambiguous; for a stitched row, each file's start |

<!-- toc -->
**Contents**

- [Watching a copy](#watching-a-copy)
- [Stitching ePsych files](#stitching-epsych-files)
- [Precompute for curation](#precompute-for-curation)
- [Scheduled copy](#scheduled-copy)
- [After copying](#after-copying)

<!-- /toc -->

## Watching a copy

While a batch is in flight a progress panel sits between the options and the
table, and closes again when the batch is done:

| | |
|---|---|
| headline | what is being done to which session: `Copying session 2 of 4   SUBJ-ID-1255_260914_101756`, or `Verifying (SHA-256) ...` during the checksum pass and `Stitching ePsych files for ...` while a stitched row is written |
| bar + percentage | the whole batch, counting the checksum pass as the two extra reads it is (`Verify=hash` makes copying the first third of the work) |
| detail line | the bytes of the batch that have moved, then the file the engine is on: `4.9 GB of 11.2 GB   amplifier.dat` |
| rate + time left | measured from the bytes themselves over the last 15 s, and from the fraction and how long it has taken so far, smoothed so it counts down steadily (*about 3 min left*, the words every time left in both apps uses). Neither is shown until there is enough of the copy to measure (the time left: 1% and 5 s) |
| **Result** column | the session being copied shows its own percentage (`copying 42%`, `verifying 42%`), the sessions behind it in the batch show `waiting`, and each becomes `copied` / `already_present` / `failed` when the batch is verified, or `canceled` |
| **Copy** tab button | goes blue (busy) for as long as a copy is running, so it is visible from whichever tab the app has moved on to |

The copy percentage moves file by file, never ahead of what has been
copied: robocopy says nothing until it exits, so while it runs the engine
looks at the session's destination files about once a second and counts the
ones that are finished (the source's size and modified time). A large file
counts only once it is finished. The checksum percentage moves within a file,
as far as each SHA-256 has read. Closing the app stops the watching, not the
copy (see [`copySessions`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/copySessions.m)).

**Pairing.** Names are parsed with strict, fully anchored patterns; any other
name in the subject folders is skipped and listed in the log. Candidate
pairs are resolved one-to-one across all of them at once, nearest |Δt| first,
so a file never goes to whichever session happened to be listed first. If a
file has a second candidate whose |Δt| is within the ambiguity margin of the
best one, every file linked to it by a candidate pair is marked **ambiguous**
and none of them is paired. Rows spanning midnight appear under either day.
A recording shorter than **Min duration** takes no part in the
pairing, so an aborted recording can neither claim the ePsych file nor make
the real recording ambiguous. It is listed as `recording_only` with the reason in
**Note**. A recording whose headers cannot be read has no known duration and
is paired as usual. An Open Ephys session is one row whatever its number of
recordings: it is copied whole, and its duration is that of all of them.

| Status | Row color | Ticked after Find | Copied |
| --- | --- | --- | --- |
| `paired` | white | yes | yes |
| `stitched` | blue | yes, when stitched | yes, with its ePsych files stitched into one |
| `recording_only`, `epsych_only` | orange | no (tick by hand) | only when ticked |
| `ambiguous` | red | no; cannot be ticked | never: pair these files by hand, or stitch them |

**Copying.** Nothing in the source tree is modified, renamed, moved or deleted.
Before anything is copied, the free space under Destination is checked against
what is left to copy (the whole size of each missing or unfinished file,
nothing for a finished one), and the copy stops if there is too little.

The copying itself does not happen in MATLAB. `copySessions` plans the batch,
writes it as a job file and launches
[`copy_engine.ps1`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/copy_engine.ps1) detached (Windows PowerShell
5.1, which ships with Windows), which runs
`robocopy <src> <dest> [files] /E /Z /MT:8 /R:3 /W:5 /NP /LOG+:<log>` **once
per source folder** rather than once per file — a folder of 200 files costs one
robocopy call instead of 200, which is worth seconds to minutes per session.
`/MIR`, `/MOV` and `/PURGE` are never used, so a file in the destination that is
not in the source is left alone; `/E` keeps empty source subfolders. Exit codes
8 and above, and negative ones, are failures. A robocopy ended from Task
Manager or `taskkill` exits with code 1 as if all went well, so after each
session the engine checks every file whose source has not changed since
robocopy started: one that is not finished fails the session. The engine reports one JSON line per file, which the
app tails; MATLAB keeps the decisions (what may be copied, what counts as
verified, the ePsych stitching, the manifest).

Because the engine is a separate process, the copy is non-blocking: the app
polls it twice a second and everything else stays usable. A copy even survives
closing the app — it finishes on its own, and the app says so before it closes.

**Resuming.** `/Z` makes robocopy finish a partially transferred file instead of
starting again, and it skips a file that is already there with the same size and
timestamp. With `If it exists = resume` a destination that holds part of a
session is therefore completed rather than refused: the missing files are
copied, the short or mismatched ones finished, and the rest left untouched. A
file robocopy was stopped in has its full size but not the source's time, so
it is copied again. This
is what makes a canceled copy, a full disk or a dropped network share
recoverable — press **Copy selected** again. `skip` and `error` keep the old
behavior and never write into such a folder.

**Verification.** A whole session is copied before any of it is checked, so a
session that fails verification keeps its complete partial copy and is marked
`failed`. MATLAB checks each destination file's size and modified time itself;
with `hash` the
engine is then run a second time to take the SHA-256 of every source and
destination file, except for a session found complete whose manifest records a
finished copy with matching checksums: it is `already_present` and its files
are not read again. Each session is handled separately, so one failure does not
stop the others. The failed sessions of a batch are listed, with the reason,
in one alert. `session_manifest.json` is written for every session copied
or found present (not by **Preview**); one that records a finished copy is kept
while the session is found complete, and one left by a canceled or failed
copy is replaced. The manifest
([schema](File-Formats#copy-manifest-session_manifestjson)) records the
source and destination paths, the reader of the recording, both times and Δt,
the pairing status, every file's size (and hashes),
how many files were already present, `ifExists`, for a stitched session the
stitched file and each source ePsych file with its trial count
(`epsych.stitch`), the copy start and finish times, the host, the user, and the
function version and git commit.

## Stitching ePsych files

When ePsych was stopped and started again during one recording, the
recording has several ePsych files, and pairing gives it at most one of them.
Select the recording's row and the rows holding its other ePsych files, and
press **Stitch selected rows**
([`stitchCopySessions`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/stitchCopySessions.m)).
Rows of any status can be merged, including ambiguous rows and a row stitched
earlier. The files are always stitched in chronological order, whatever order
the rows are selected in. The stitched row keeps the recording folder and its
destination. **ePsych file** lists every file joined by `+`, **ePsych time**
and **ePsych - recording** belong to the earliest file, **Trials** is the total, and
**Note** gives each file's start relative to the recording. Stitching and
unstitching only change the table. **Preview** stitches the files in memory, so
files that cannot be stitched (different subjects, a session that starts
before the previous one's last trial, no start time) fail the row there,
before anything is copied.

The copy writes the ePsych files as one Epsych2 session,
`<earliest file name>_stitched.mat`, in place of the individual files
([`stitchEpsychSessions`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#epsych2-sessions)). The session folder
therefore holds a single behavior file, which Scan associates with the recording
and the Trials tab pairs like any other. That file is checked right after it is
written. It must list the same source file names and sizes and hold as many
trials as they do. With `hash`, its `Data` and `Info` must also equal a fresh
stitch of the sources, and the SHA-256 of every source and of the file are
recorded. A destination that already holds a stitched file made from other
versions of the sources is `skipped` (or `failed`), like any other differing
copy. A session folder copied earlier with the other pairing (its ePsych file
unstitched, or stitched when this row is not) fails the row: remove that
behavior file by hand first.

## Precompute for curation

Curating a new session waits for a few slow things: the digital lines read
before the Trials tab pairs the trials, the ICA model fitted before the ICA
components window opens, the artifact detection behind the Artifacts tab's
**Detect / Preview**, and the envelope the strip under its plot (and the
Visualize tab's overview) draws. Each is kept in a file next to the dataset's
outputs and reused while what made it is unchanged, so the **Precompute for
curation** panel has them done right after a copy, while nobody waits
([`SessionPrecompute`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/SessionPrecompute.m)):

| Control | Meaning |
| --- | --- |
| Trial pairing | read the digital lines once and keep them (`<Name>_events.mat`), for a dataset with an Epsych2 session (or a TDT block's epocs). With `Behavior.AutoApprove` in the config, a pairing whose trial and interval counts match without cuts is approved, as the Trials tab's **Prefetch** does; one that needs a person is left for the Trials tab |
| ICA fit | with ICA on in the config: the bad channels suggested and the ICA model fitted (`<Name>_ica.mat`). With **Selection** `auto` the suggested components are chosen; with `manual` they are left for the ICA components window |
| Artifact detection | the automatic detection of the config's Artifacts, Reference and ICA settings, kept in `<Name>_artifacts.json` with its per-channel counts (whether or not the config's automatic detection is on). The reference channels and bad channels are settled first. With ICA on and the components not chosen yet (`manual`), the detection waits: the next precompute of the session detects once they are chosen |
| Overview envelope | the envelope of the recording as stored (`<Name>_envelope_recording.dat`). With ICA on and the dataset's ICA model there (**ICA fit**), also the envelope of the ICA components' activity (`<Name>_envelope_components.dat`), the lines of the strip that show where ICA is active. It never fits a model itself: without one, the message says the components' activity waits for the ICA model |
| Config + Browse... | the pipeline config (`.json`) the precompute uses. Use the one you curate with: each file is kept with the settings that made it, and one made with other settings is made again when you curate. Blank: this app's config file (save it first: the precompute reads the file, so unsaved edits do not count) |
| Time limit (min) | a scheduled run starts no precompute step after this many minutes (default 120, 1 to 720), so it does not hold up the next copies; the step under way finishes, and the next run does what is left. **Copy selected** has no limit |
| Use process pool | artifact detection on the config's process pool (its Parallel section): faster, but the computer is busier while you curate. Off (default): one chunk at a time |
| Stop | stops the precompute of the last **Copy selected**. What it has finished is kept; the step under way is dropped |

Nothing is ticked at first; the panel's settings are preferences. With a step
ticked:

- **Copy selected** precomputes, once the batch is done, every session it
  copied or found already present that holds a recording, oldest first. It
  runs in a hidden MATLAB of its own, at below-normal priority, so the app
  stays free: the panel's second row shows where it is
  (`Precomputing 2 session(s) in the background (40%): 1 of 2: ...`) and then
  how it went (`Precompute done at 15:42: 2 dataset(s): 6 computed, 2 ready.`,
  red when a step failed); its tooltip and the log list what each dataset's
  steps did. As each dataset is done, the open project's dataset of that
  recording reads its manifest again, so the bad channels, reference
  channels, ICA components and approved pairings are the app's too. Sessions
  copied while a precompute runs go in the next one. The job runs on if the
  app is closed; its files (settings, state, log) are under
  `%LOCALAPPDATA%\ephys_analysis\precompute_jobs` and are deleted after a
  week.
- **Save schedule** takes the steps, config, time limit and process pool
  with the other settings: each [scheduled run](#scheduled-copy) then
  precomputes after copying.

Each step's result is one of `computed` (done now), `ready` (already current:
only checked, which takes seconds), `skipped` (does not apply: no trial
source, ICA off, no recording, or a pipeline run is using the dataset),
`waiting` (artifact detection waits for the ICA components), `failed` or
`not reached` (the time limit, or **Stop**). A dataset a pipeline run is
using (its run lock) is left alone, and while the precompute works on a
dataset it holds that lock.

On the Artifacts tab, a detection kept with the tab's settings is shown at
once, without reading the recording: when the tab opens, when it shows
another dataset, and when **Detect / Preview** is pressed (see
[Artifacts](Artifacts-Tab#artifacts)). The same from a script:

```matlab
R = SessionPrecompute.run(folders, Config="D:/configs/curate.json");      % in this MATLAB
R = SessionPrecompute.run(folders, Config=cfg, Steps=["pairing" "envelope"]);
job = SessionPrecompute.start(folders, Config="D:/configs/curate.json");  % in a hidden MATLAB
while ~job.Done
    pause(2);
    job = SessionPrecompute.poll(job);
end
SessionPrecompute.countText(job.Results)     % "2 dataset(s): 6 computed, 2 ready"
```

## Scheduled copy

The **Scheduled copy** panel sets up a Windows Task Scheduler task that copies
new sessions at an interval ([`CopySchedule`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/CopySchedule.m)). The
task starts MATLAB in the background (`MATLAB.exe -batch`: no desktop, no
window), which finds and copies the new sessions and exits. Neither the app nor
MATLAB has to be open, so sessions keep arriving in the destination for as long
as the computer is on.

A schedule copies with the roots, destination, pairing options, **Verify** and
**If it exists** above, as they are when it is saved. The panel holds only what
is its own:

| Control | Meaning |
| --- | --- |
| Subjects | subject IDs and patterns separated by spaces or commas, searched as **Find sessions** searches them; `*` alone is every subject. Each run looks at the subject folders on the source again, so a subject that matches is copied from the first run after its folder appears. Blank: the Subject ID above; blank there too: `*` |
| Every (min) | how often Windows starts a run, 5 to 1440 (default 60). Runs are on the clock: every 60 min is on the hour, every 15 min on the quarter hours |
| Days back | each run searches this many days, ending today (default 3; 1 = today only). A session already copied (its `session_manifest.json` records a finished copy, or Clean up has removed files from it) is left alone, so looking back costs little, and a run never copies files back; a recording copied on its own that now pairs still gains its ePsych file. It is how a run missed while the computer was off, or the source unreachable, is caught up |
| Quiet (min) | a session whose source changed within this many minutes is left for a later run (default 15), so a recording that is still being written, or still being synced to the source, is never copied half way. Every file and folder of the session counts |
| Run | **while I am signed in** (default): whenever you are signed in to Windows, with the screen locked too; no password. **even when I am signed out**: also after a restart or a sign-out. Windows asks for your password once, in a console window of its own, and keeps it with the task; the app never sees it. Save again after a password change. Some accounts are not allowed to run tasks while signed out: Windows then refuses, and the status line says so. Mapped drive letters do not exist outside a sign-in, so in this mode their paths are saved as UNC paths (`S:/...` becomes `\\server\share\...`) |
| Save schedule | saves the settings and creates (or replaces) the task |
| Remove | deletes the task. Copies already made, the log and the last run's summary are kept |
| Run now | has Windows start a run at once, in the background |
| Open log | the schedule's log: every run, every session |

The line under the controls says when the next run is and how the last one
went, e.g. `Every 60 min, while you are signed in: SUBJ-ID-1255 to D:/EPHYS.
Next run 15:00. Last run 14:00: 1 copied, 3 already present.` Its tooltip lists
the settings and what the last run did with each session it did not find
already copied. It is refreshed when the Copy tab is shown and, while a run is
under way, every few seconds. Problems are shown in red: a failed run, a
password Windows no longer accepts, a task disabled in Task Scheduler, or code
or a MATLAB that has moved.

**What a run copies**: the paired sessions of the days searched, with the same
checks as **Copy selected**. A run leaves these alone, and reports them in the
log and on the status line:

| Status | Session |
| --- | --- |
| `already_present` | a session copied before: its `session_manifest.json` records a finished copy, or Clean up removed files from it (`<Name>_cleanup.json`). It is left as it is even when files are missing from it: copying files back is done on the Copy tab. A recording copied on its own before its ePsych file existed is the exception: once it pairs, the run adds the ePsych file |
| `ambiguous` | an ambiguous pairing, never copied automatically (as on the Copy tab) |
| `unpaired` | recording only or ePsych only |
| `needs_stitching` | a paired recording with another ePsych file that starts during it: ePsych was restarted. Stitch the files on the Copy tab and copy it from there |
| `stitched_by_hand` | a session copied by hand with stitched ePsych files (its `session_manifest.json` says so), also when a later ePsych file starts during the recording: copying its paired row would add a second behavior file to the folder |
| `skipped` | its source changed within the quiet time, or another copy is writing it at that moment. A later run takes it |

**Precompute.** With steps ticked on the
[Precompute for curation](#precompute-for-curation) panel when the schedule
was saved, each run then precomputes the sessions of the days it searched
that hold a recording and are copied (`copied`, `already_present`,
`stitched_by_hand`), oldest first, with the config named there (read afresh
on each run). What is already current is only checked, so a session is
precomputed in full once and then costs seconds; one left by the time limit,
or waiting for ICA components chosen by hand, is done by a later run. A
precompute that fails, or cannot start (its config is not there), does not
fail the run: the status line adds `Precompute: 2 dataset(s): 6 computed,
2 ready.` (or why it did not run), and its tooltip what each dataset's steps
did.

**Two copies never write one session.** Every copy batch in flight (from the
app, a script or a scheduled run) keeps a job folder under
`%LOCALAPPDATA%\ephys_analysis\copy_jobs`, and a batch skips a session that
another batch is writing at that moment, saying so in its **Message**. This
matters when **Copy selected** runs while a scheduled run copies the same
session: copy it again once the other batch has finished.

**The task** is `\ephys_analysis\Copy sessions (<user>)` in Task Scheduler. It
never runs twice at once, runs on battery, starts a run missed while the
computer was off or asleep as soon as it is back, and stops a run after 12 h. It
runs the code and the MATLAB it was saved from, so save the schedule again after
moving either. MATLAB starts in the schedule's folder,
`%LOCALAPPDATA%\ephys_analysis\copy_schedule`, and runs the empty `startup.m`
kept there instead of yours. That folder also holds the settings, the log, the
last run's summary and MATLAB's own output of the last run (see
[What the app writes to disk](App-Overview#what-the-app-writes-to-disk)). The same from a
script:

```matlab
sch = CopySchedule;                        % this Windows user's schedule
s = CopySchedule.defaults();               % roots, pairing, EveryMin=60, LookBackDays=3, QuietMin=15, ...
s.Subjects = ["SUBJ-ID-1255" "SUBJ-ID-13*"];   % or "*": every subject
s.Precompute = ["pairing" "ica" "artifacts" "envelope"];   % optional: after copying
s.PrecomputeConfig = "D:/configs/curate.json";              % needed with Precompute
s.PrecomputeMaxMin = 120;                  % no step started after 120 min
sch.save(s);                               % write the settings, create the task
st = sch.status();                         % next run, last run, problems
sch.startNow();                            % a run now, in the background
out = CopySchedule.copyNew(s);             % one run's work, in this MATLAB
sch.remove();
```

## After copying

A copied session folder is an ordinary recording folder: scan it on the
[Project](Project-Tab#project) tab (**After copying, open the copied sessions as the
project** does that). An Open Ephys session needs the Open Ephys name pattern
there ([Open Ephys sessions](Project-Tab#open-ephys-sessions)). Because
`session_manifest.json` records where each file came from and its size, the
[Clean up](Clean-Up-Tab#clean-up) tab can later remove the local raw recording of a
preprocessed session while the source still holds every file with the same
size, and the clean-up record says where to copy it back from. Copying it
again with **If it exists** = `resume` copies only the missing files.

The tab's settings (the subjects, roots, pairing and copy options and the
Precompute panel, not the dates) are preferences. The scheduled copy keeps its own settings file, which
its task reads.
