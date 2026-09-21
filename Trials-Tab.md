The **Trials** tab pairs each Epsych2 trial with an interval of the trial digital line in the recording. You check the result and approve it. The approved pairing gives every trial its onset and offset on the recording's clock, in seconds and in samples. Those land in `<Name>_behavior.mat`.

A dataset needs an associated Epsych2 session first; see [Behavior (Epsych2) sessions](Project-Tab#behavior-epsych2-sessions). A session copied by the [Copy tab](Copy-Tab) has its behavior file in the recording folder, and Scan associates it on its own.

With many datasets, you need not open each one: **Prefetch ticked** reads the digital lines of every ticked dataset in one go, and with **Auto approve when the counts match** on, every pairing that needs no cuts is approved on the way. Only the ones left over need a look here.

![Trials tab with an approved pairing: 12 trials, 12 intervals](images/app-trials-clean.png)

## How trials are paired

Epsych2 holds a digital line high for the duration of every trial: `InTrial` by default, recorded as an Intan digital input of the same name (on Open Ephys, a TTL line you [name](#naming-digital-lines) `InTrial`). The pairing rule is deliberately simple:

- **In order.** Trial 1 pairs with the first interval of the trial line, trial 2 with the second, and so on. The Epsych2 computer timestamps are **not** used. Every interval is assumed to be one trial.
- **Count check.** The only thing to verify is that the number of Epsych2 trials equals the number of intervals. When they differ, the first `min(trials, intervals)` still pair in order, and the summary shows a red **WARNING**.
- **Cuts resolve a mismatch.** You drop trials or intervals from the **start** or the **end** before pairing. Cuts belong to the dataset: they are saved in its manifest, not in the config.
- **Edge intervals.** An interval that begins at the first sample of the recording, or ends at the last, is **partial**. The line was already on when the recording started, or still on when it stopped. Partial intervals are flagged, and the warning names them, because they are usually what has to be cut.

Typical causes of a mismatch:

| What happened | What you see | Cut |
| --- | --- | --- |
| Recording started after the behavior session began | fewer intervals; the first may be partial | the trials that ran before the recording started, from the start. A partial first interval is the trial the recording started in: cut it as well, or keep it paired with its trial |
| Recording stopped before the session ended | fewer intervals; the last may be partial | the last trials, and a partial last interval, from the end |
| The line pulsed once before the first trial (e.g. when the protocol loaded) | one extra short interval | one interval from the start |
| An inverted line idle at its active level before Epsych2 started | an extra partial first interval | one interval from the start |

## Controls

| Control | Effect |
| --- | --- |
| **Dataset** | the active dataset |
| **Load** | reads the dataset's digital lines and pairs its trials. Recorded cuts are reused when they still match. The digital lines are cached in `<Name>_events.mat` after the first read |
| **Prefetch ticked** | reads and caches the digital lines of every ticked dataset that has an Epsych2 session ([below](#prefetching-many-datasets)) |
| **Reset cuts** | shows the pairing with no cuts. Writes nothing: the recorded cuts stay in the manifest until you approve or mark unreviewed |
| **Approve pairing** | saves the shown cuts in the manifest with status `approved` |
| **Mark unreviewed** | saves the shown cuts with status `unreviewed` |
| **Write behavior .mat** | writes `<Name>_behavior.mat` with the shown pairing now, without running the behavior step |
| **Epsych2 to workspace** | loads the session file as saved (`Data`, `Info`) into the base workspace as `epsych_<Name>`. Characters that are not valid in a variable name become `_` |
| **Behavior to workspace** | loads the `behavior` struct of `<Name>_behavior.mat` into the base workspace as `behavior_<Name>`. The file must exist |

**Reset cuts**, **Approve pairing**, **Mark unreviewed** and **Write behavior .mat** are enabled once a pairing is shown. The cut spinners are enabled after **Load**.

### Digital lines and pairing panel

| Control | Effect | Config field |
| --- | --- | --- |
| **Pair trials in the behavior step** | the behavior step pairs trials when it runs | `Behavior.PairTrials` |
| **Auto approve when the counts match** | approve a pairing as soon as it is paired, when it needs no cuts ([below](#auto-approval)). Off by default | `Behavior.AutoApprove` |
| **Trial line** | the digital line that marks trials (default `InTrial`) | `Behavior.TrialLine` |
| lines table: **Native**, **Name**, **Intervals**, **Inverted** | every digital line: its native (hardware) name, the name it goes by, and its interval count. Edit **Name** to rename a line ([below](#naming-digital-lines)). Tick **Inverted** for lines whose TTL logic is inverted ([below](#line-polarity)) | `Signals.LineNames`, `Signals.InvertedLines` |
| **Resolve a count mismatch (this dataset)** | four spinners: Epsych2 trials and trial-line intervals to cut from the **start** and the **end**. Cutting more than there is is refused | the dataset's manifest |

Changing a setting or a cut re-pairs at once. Cuts are only saved when you press **Approve pairing** or **Mark unreviewed**.

### Auto approval

With **Auto approve when the counts match** ticked, a pairing is approved the moment it is paired (on **Load**, a setting change, **Prefetch ticked**, or in the behavior step) when all of these hold:

- it cuts nothing;
- the Epsych2 session has as many trials as the trial line has intervals (at least one);
- it is not approved already.

The manifest marks such an approval as automatic. The summary line then reads **APPROVED automatically (the counts match)**, and the Project table's **Behavior** column `pairing approved (auto)`. A count mismatch still needs you, and so does a pairing whose cuts resolved one: those cuts are yours to approve. **Reset cuts** and cut edits never approve anything. Approving by hand replaces the automatic mark.

Equal counts do not prove the pairing is right: a missing trial at one end and a spurious pulse at the other would also give equal counts. Leave the box off if you want to look at every dataset. The synthetic project's `clean` dataset is approved this way when the box is ticked.

### Naming digital lines

Every digital line has a native name, from the hardware (Intan `DIGITAL-IN-04`, Open Ephys `TTL4`), and a name it goes by. Intan RHX lets you name the lines at acquisition (`InTrial`); Open Ephys does not, so its lines are `TTL1`, `TTL2`, … until you name them.

Type a name in the **Name** cell of the lines table. That writes an entry `native=name` into `Signals.LineNames` (for example `TTL4=InTrial`), which is part of the config, so it applies to every dataset. The pairing is redone at once from the lines already read, without reading the recording again. The trial line and the inverted lines follow the new name. Setting the name back to the line's default, or clearing the cell, removes the entry. A name must be a valid MATLAB name, and two lines cannot share one.

Names apply everywhere events are produced: the pairing, the events in the Signals step's files, and so the exports. The Signals tab's **Label field** does not undo them.

### Prefetching many datasets

**Prefetch ticked** reads the digital lines of every ticked dataset (Select column of the Project table) that has an Epsych2 session, one after the other, and caches each in `<Name>_events.mat`. A later **Load**, the pairing and the behavior step then take them from the cache instead of reading the recording. A dataset whose cache is still current is only checked. Datasets without a session are skipped; with nothing ticked, the button asks you to tick some.

- The progress dialog names the dataset and the file being read. **Cancel** stops before the next file and keeps what was cached.
- With **Auto approve when the counts match** on, each dataset is also paired, and the pairings that qualify are approved.
- The status bar sums it up: how many were read, already cached, skipped or failed and, with auto approval, how many were approved automatically, already approved, or need review. An alert lists the pairings that need review (with the reason, e.g. `12 trial(s) vs 10 interval(s)`) and any failures.

Reading the lines is the slow part of the Trials tab, so prefetching a day's recordings while you do something else makes the review itself quick.

### Line polarity

Readers return every digital line as its high runs. For a line in **Inverted** (`Signals.InvertedLines`), the line is "on" while **low**:

| Polarity | On while | Onset | Offset |
| --- | --- | --- | --- |
| normal (default) | high | rising edge | last high sample |
| inverted | low | falling edge | last low sample |

An inverted line's intervals are the complement of its high runs, so a low stretch at either end of the recording counts as a (partial) interval. Polarity applies everywhere events are produced, not only to the pairing: the events in the Signals step's files, and so the exports. Turning a line's polarity back brings its approved pairing back.

## The summary line

The line under the buttons says:

- whether the pairing is **APPROVED**, **APPROVED automatically (the counts match)**, **recorded, NOT REVIEWED** or **NOT RECORDED - review, then Approve**;
- how many trials paired with how many intervals, and the cuts;
- whether a recorded pairing went **stale**. A pairing is stale when the session, the trial line, its polarity or its intervals changed; its cuts are then dropped;
- a **WARNING** when the counts differ, naming any partial intervals.

![Trials tab showing a count mismatch: 12 trials, 10 intervals, the first partial](images/app-trials-mismatch.png)

## The trials table

![Trials tab after cutting three trials and one interval from the start](images/app-trials-resolved.png)

| Column | Meaning |
| --- | --- |
| **Trial** | the row number in the Epsych2 session |
| **TrialIndex** | Epsych2's trial index |
| **Interval** | the trial-line interval paired with the trial (`NaN` when cut or unpaired) |
| **Onset (s)**, **Offset (s)** | on the recording clock |
| **Onset sample**, **Offset sample** | 1-based samples at the recording rate |
| **Flag** | `ok`; `partial` (orange: the interval touches the recording start or end); `cut` (grey); `unpaired` (red) |
| parameter columns | Epsych2 parameters you add (below) |
| **Other lines** | the other digital lines active during the trial, with their interval counts |

Right-click the table:

- **Parameter columns** lists the session's Epsych2 parameters alphabetically. Tick one (e.g. `TrialType` or a response code) to show it after **Flag**. A parameter the session lacks is listed as *not in this session*.
- **Remove "*name*"**, on a parameter column, removes it.
- **Reset column order** undoes column drags.

The chosen columns and the column order are preferences, so they apply to every dataset and the next session. Click a header to sort; the sort is not kept when the table refreshes.

## The digital-lines plot

The plot draws every digital line over the recording, one bar per event from onset to offset.

- The trial line's bars are coloured by pairing state: **paired**, **partial (recording edge)**, **cut** and **unpaired**.
- Dotted lines mark its onsets and offsets across every row.
- An inverted line is labelled `(inverted)` and its bars run from each falling edge to the next rising edge.
- The mouse wheel zooms time about the cursor, and dragging pans time.

Right-click the plot:

- **Trial onset / offset lines** (shown by default) and **Grid lines** (hidden by default) toggle those overlays.
- **Trial labels** writes each paired trial's value of the ticked Epsych2 parameters above the trial line. With several ticked, each label reads `name=value, name=value`. **No labels** clears them. The choice is a preference.

## What gets written

| Action | Writes |
| --- | --- |
| **Load**, **Prefetch ticked** | `<output folder>/<Name>_events.mat`: a cache of the raw digital lines, keyed by the recording files, sample count and label field |
| **Approve pairing** / **Mark unreviewed**, or an automatic approval | the dataset's manifest: status, cuts, whether the approval was automatic, a fingerprint of the session and the trial line, a summary |
| editing a line's **Name** or **Inverted** | the config (`Signals.LineNames`, `Signals.InvertedLines`): save it to keep the change |
| **Write behavior .mat**, or the behavior step with **Write behavior .mat** on | `<output folder>/<Name>_behavior.mat`: the session's trials with the pairing columns (`TrialOnset`, `TrialOffset`, sample columns at the recording rate and at each derived-signal rate, `PairingFlag`, `TrialEvents`, …) and a `pairing` summary. See [Output files](Output-Files#behavior) |

In a pipeline run, the behavior step reuses a recorded pairing that still matches (result status `approved` or `needs review`) and records any other as unreviewed, or approves it automatically (`auto-approved`) when **Auto approve when the counts match** is on and it qualifies. A mismatch shows as a `count mismatch` result row and a `WARNING` log line. Exports are never blocked by an unreviewed pairing: the review is yours to do.

For scripting the same pairing, see [Behavior and trial pairing](Behavior-and-Trial-Pairing).
