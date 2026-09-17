The **NAS** tab copies a subject's recording sessions from the lab NAS to local session folders. It is the first tab because you normally copy the data before you do anything else with it. If your recordings are already local, skip to the [Project tab](Project-Tab).

A session is two files written by different programs, possibly on different computers with different clocks:

| Part | Where it is on the NAS |
| --- | --- |
| Epsych2 (ePsych) behavior file | `<ePsych root>/<SUBJ>/<SUBJ>_<yyMMdd>T<HHmmss>.mat` |
| Intan RHX recording folder | `<Intan root>/<SUBJ>/<SUBJ>_<yyMMdd>_<HHmmss>/` |

The tab finds both parts from their names, pairs each recording with its behavior file, and copies each pair to `<Destination>/<SUBJ>/<Intan folder name>/`. Nothing on the NAS is ever modified, renamed, moved or deleted.

![NAS tab after Find sessions and Preview](images/app-nas-tab.png)

## Find the sessions

1. Enter the **Subject ID** exactly as it appears in the file names, e.g. `SUBJ-ID-1255`. Subjects are matched exactly: `SUBJ-ID-125` never matches `SUBJ-ID-1255_...`.
2. Pick **From**, and **To** for a range of days. Leave **To** blank (*same day*) for one day. A session that crosses midnight is listed under either day.
3. Check the three roots:

   | Field | Default |
   | --- | --- |
   | **ePsych root** | `S:/RIG3_Backup_2025/epsych_files/Data` |
   | **Intan root** | `S:/RIG3_Backup_2025/intan_files/Data` |
   | **Destination** | `D:/EPHYS` |

4. Press **Find sessions**.

The table lists one row per Intan recording plus one row per ePsych file that has no recording. Rows are sorted by time. The summary line counts them, e.g. `2 paired, 1 Intan only, 1 ePsych only, 3 ambiguous; 2 ticked.`

| Column | Meaning |
| --- | --- |
| **Copy** | tick to include the row in Preview / Copy |
| **Status** | `paired`, `intan_only`, `epsych_only` or `ambiguous` (below) |
| **Intan folder**, **Intan time** | the recording folder and the start time in its name |
| **Duration** | recording length, read from the Intan headers |
| **ePsych file**, **ePsych time** | the behavior file and the start time in its name |
| **Trials** | number of trials in the ePsych file |
| **ePsych - Intan** | the time difference (negative: behavior started first, which is normal) |
| **Destination** | the local folder the session goes to |
| **Result**, **Message** | what Preview or Copy did with the row |
| **Note** | why a row is unpaired or ambiguous |

The log pane under the table records every step, including names in the subject folders that did not parse. Those are skipped, never guessed at.

## How recordings and behavior files are paired

Only the timestamps in the names are used. An ePsych file is a candidate for an Intan folder when it starts no more than **Max lead (min)** before the recording (default 10 minutes) and no more than **Max lag (min)** after it (default 2 minutes, which allows for clock skew between the computers).

All candidates are resolved together, one-to-one, nearest |Δt| first. A file therefore goes to the recording it is closest to, not to whichever recording happened to be listed first. When a file has a second candidate whose |Δt| is within **Ambiguity margin (s)** (default 30 s) of the best one, the pairing is not trusted. Every file in that connected group of candidates is marked `ambiguous`, and none of them is paired.

| Status | Row colour | Ticked after Find | Copied |
| --- | --- | --- | --- |
| `paired` | white | yes | yes |
| `intan_only` (recording without behavior), `epsych_only` (behavior without recording, e.g. an aborted session) | orange | no | only if you tick it |
| `ambiguous` | red | no, and it cannot be ticked | never. Pair these files by hand |

## Preview and copy

| Control | Effect |
| --- | --- |
| **Verify** | `size`: every copied file must have the source's size. `hash`: also the same SHA-256 checksum (reads every file again) |
| **If it exists** | what to do with a destination folder that already exists, is not empty and does not match the source: `skip` it, or report it as an `error`. A destination that already matches is reported `already_present`. Nothing is ever overwritten |
| **Preview (dry run)** | reports what a copy would do, including a free-space check. Writes nothing |
| **Copy selected** | copies the ticked rows. A progress dialog shows each file; **Cancel** stops between files (the partial copy is kept and reported) |
| **After copying, open the copied sessions as the project** | after a copy with no failed session, sets the Project root to the folder holding the copied (and already present) sessions, scans it and switches to the Project tab |

**How a copy works.**

- Before anything is written, the free space under **Destination** is checked against the total size, and the copy stops if there is too little.
- Each file is copied with `robocopy` in restartable mode with retries, never with mirror, move or purge options. The robocopy log goes to `session_copy_robocopy.log` in the session folder.
- Every copied file is verified as chosen under **Verify**. A mismatch marks the session `failed` and keeps the partial copy for inspection.
- Sessions are handled one at a time, so one failure does not stop the others. A failed session raises an alert that lists why.

**Results.** The **Result** column shows `planned` (Preview), `copied`, `already_present`, `skipped`, `failed` or `cancelled`.

**Session manifest.** Each copied session folder gets a `session_manifest.json`. It records:

- the source and destination paths and both start times with their difference;
- the pairing status;
- every file's size (and checksums when computed);
- the copy start and finish times;
- the computer, the user, and the function version and git commit.

MATLAB is busy while each file copies. The dialog updates between files.

## After copying

A copied session folder holds the Intan files, the ePsych `.mat` under its original name, and the two files above. It is an ordinary recording folder: scan it on the [Project tab](Project-Tab). To associate the ePsych file with its recording, add the destination to the Behavior search folders. The default match rule then pairs them by start time, because the ePsych file name is not a prefix of the Intan folder name. See [Behavior (Epsych2) sessions](Project-Tab#behavior-epsych2-sessions).

The tab's settings (subject, roots, pairing and copy options, but not the dates) are saved in the app preferences.

## From a script

The tab only collects settings and shows results. The same work is done by two functions:

```matlab
T = findNasSessions("SUBJ-ID-1255", "260916");                    % one day ("yyMMdd"), or [datetime datetime]
T(T.Status ~= "paired", :)                                         % look at what did not pair
R = copyNasSessions(T(T.Status == "paired", :));                   % dry run (the default)
R = copyNasSessions(T(T.Status == "paired", :), DryRun=false, Verify="hash");
```

`findNasSessions` accepts `EpsychRoot`, `IntanRoot`, `DestRoot`, `MaxLeadTime`, `MaxLagTime`, `AmbiguityMargin` and `LogFcn`. It errors with `findNasSessions:RootNotFound` when a root is not a folder (for example, when the NAS drive is not mounted). `copyNasSessions` defaults to a dry run; pass `DryRun=false` to copy. It copies unpaired rows only with `IncludeUnpaired=true` and never copies ambiguous rows. See [Functions](API-Functions#findnassessions) for every option.
