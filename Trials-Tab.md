The **Trials** tab pairs each Epsych2 trial with an interval of the trial digital line in the recording. You check the result and approve it. The approved pairing gives every trial its onset and offset on the recording's clock, in seconds and in samples. Those land in `<Name>_behavior.mat`.

A dataset needs an associated Epsych2 session first; see [Behavior (Epsych2) sessions](Project-Tab#behavior-epsych2-sessions).

![Trials tab with an approved pairing: 12 trials, 12 intervals](images/app-trials-clean.png)

## How trials are paired

Epsych2 holds a digital line high for the duration of every trial: `InTrial` by default, recorded as an Intan digital input of the same name. The pairing rule is deliberately simple:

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
| **Trial line** | the digital line that marks trials (default `InTrial`) | `Behavior.TrialLine` |
| lines table: **Line**, **Intervals**, **Inverted** | every digital line with its interval count. Tick **Inverted** for lines whose TTL logic is inverted (below) | `Signals.InvertedLines` |
| **Resolve a count mismatch (this dataset)** | four spinners: Epsych2 trials and trial-line intervals to cut from the **start** and the **end**. Cutting more than there is is refused | the dataset's manifest |

Changing a setting or a cut re-pairs at once. Cuts are only saved when you press **Approve pairing** or **Mark unreviewed**.

### Line polarity

Readers return every digital line as its high runs. For a line in **Inverted** (`Signals.InvertedLines`), the line is "on" while **low**:

| Polarity | On while | Onset | Offset |
| --- | --- | --- | --- |
| normal (default) | high | rising edge | last high sample |
| inverted | low | falling edge | last low sample |

An inverted line's intervals are the complement of its high runs, so a low stretch at either end of the recording counts as a (partial) interval. Polarity applies everywhere events are produced, not only to the pairing: the events in the Signals step's files, and so the Chronux and FieldTrip exports. Turning a line's polarity back brings its approved pairing back.

## The summary line

The line under the buttons says:

- whether the pairing is **APPROVED**, **recorded, NOT REVIEWED** or **NOT RECORDED - review, then Approve**;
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
| **Load** | `<output folder>/<Name>_events.mat`: a cache of the raw digital lines, keyed by the recording files, sample count and label field |
| **Approve pairing** / **Mark unreviewed** | the dataset's manifest: status, cuts, a fingerprint of the session and the trial line, a summary |
| **Write behavior .mat**, or the behavior step with **Write behavior .mat** on | `<output folder>/<Name>_behavior.mat`: the session's trials with the pairing columns (`TrialOnset`, `TrialOffset`, sample columns at the recording rate and at each derived-signal rate, `PairingFlag`, `TrialEvents`, …) and a `pairing` summary. See [Output files](Output-Files#behavior) |

In a pipeline run, the behavior step reuses a recorded pairing that still matches (result status `approved` or `needs review`) and records any other as unreviewed. A mismatch shows as a `count mismatch` result row and a `WARNING` log line. Exports are never blocked by an unreviewed pairing: the review is yours to do.

For scripting the same pairing, see [Behavior and trial pairing](Behavior-and-Trial-Pairing).
