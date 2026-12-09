<!-- Generated from documentation/EphysPipelineApp.md ("## Trials") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

# Trials

Review how each trial is paired with an interval of the trial digital line,
and approve it ([How trials are paired](#how-trials-are-paired)). The
approved pairing gives every trial its onset and offset on the recording's
clock, in seconds and in samples, which `<Name>_behavior.mat` holds. The
trials come from the dataset's trial source: its Epsych2 session
([Behavior (Epsych2) sessions](Project-Tab#behavior-epsych2-sessions)), or, for a TDT
block without one, the epocs of the store named as the trial line
(`EphysDataset.behaviorSource`; those pair one to one with their own line and
are approved as paired). A dataset with neither has nothing to load.

With many datasets, **Prefetch ticked** reads the digital lines of every
ticked dataset in one go, and with **Auto approve when the counts match** on,
every pairing that needs no cuts is approved on the way. Only the ones left
need a look here.

![The Trials tab with an approved pairing: 12 trials, 12 intervals](images/app-trials-clean.png)

| Control | What it does |
| --- | --- |
| Dataset + **Load** | the active dataset. Load reads its digital lines (`digitalEvents`: cached on disk after the first read, kept in memory while it stays active) and pairs the trials in order, reusing the cuts recorded in the manifest when they still match. Choosing another dataset clears the pairing shown, including cuts not yet approved |
| **Prefetch ticked** | reads and caches the digital lines of every ticked dataset that has a trial source ([Prefetching many datasets](#prefetching-many-datasets)) |
| **Reset cuts** | shows the pairing without cuts: every trial with every interval in order. It writes nothing: the recorded cuts stay in the manifest until **Approve pairing** or **Mark unreviewed** |
| **Approve pairing** / **Mark unreviewed** | `setTrialPairing(P, "approved" / "unreviewed")`: saves the shown cuts in the manifest, and rewrites an existing `<Name>_behavior.mat` with them (the status bar says so). Without that file, run the behavior step or press **Write behavior .mat** |
| **Approve, next** | approves like **Approve pairing**, then makes active the next dataset in the Dataset box (the ticked datasets, or all when none is ticked) that has a trial source and no approved pairing, and loads it. The search starts after the approved dataset and wraps around; when none is left, the approved dataset stays shown and the status bar says so |
| **Write behavior .mat** | `behaviorToMat(Pairing=P)` now, without running the step |
| **Trial source to workspace** | loads the trial source into the base workspace: the associated Epsych2 session file as saved (`Data`, `Info`) as `epsych_<Name>`, or a TDT block's epoc stores (`TDTReader.readEpocs`, one element per store) as `epocs_<Name>`; an alert and the status bar give the variable's name. A variable of that name is replaced |
| **Behavior to workspace** | loads the `behavior` struct of `<Name>_behavior.mat` (trials with the pairing columns, `info`, `meta`, `pairing`, ...) into the base workspace as `behavior_<Name>`, the same way. The file must exist: run the behavior step or press **Write behavior .mat** first |
| **Pair trials in the behavior step**, **Trial line** | `Behavior.PairTrials`, `Behavior.TrialLine` |
| **Auto approve when the counts match** | `Behavior.AutoApprove` (off by default): approve a pairing as soon as it is paired, when it needs no cuts ([Auto approval](#auto-approval)) |
| **Derived events...** | opens the Derived events window (`Behavior.DerivedEvents`: new lines from a line's intervals in the trials that meet conditions); the line beside it names them, with each one's interval count on the loaded pairing ([Derived events](#derived-events)) |
| Lines table (**Native**, **Name**, **Intervals**, **Inverted**) | one row per digital line: its native name (`DIGITAL-IN-04`, Open Ephys `TTL4`), its name, and its interval count. Edit **Name** to rename a line ([Naming digital lines](#naming-digital-lines)); tick **Inverted** for a line whose TTL logic is inverted ([Line polarity](#line-polarity)) |
| **Resolve a count mismatch** | four spinners: trials and trial-line intervals to cut from the start and from the end before pairing. They belong to the dataset (its manifest), not to the config; cuts that would drop more than there is are refused. They are enabled once a pairing is loaded |
| Trials table | trial, `TrialIndex`, interval, onset / offset (s), onset / offset sample, flag (orange = partial: the interval touches the recording start or end; gray = cut; red = unpaired), the other lines overlapping the trial. Click a header to sort, drag it to move the column. Right-click for **Parameter columns** (the loaded trials' parameters in alphabetical order: Epsych2 parameters, or the other epoc stores' values at each trial onset; tick one, e.g. `TrialType` or a response code, to show it after Flag), **Remove "*name*"** (on a parameter column) and **Reset column order**. The chosen parameters and the column order are preferences, so they apply to every dataset and the next session; a parameter a session lacks is not shown there (the menu lists it as *not in these trials*) and returns to its place for sessions that have it. Values that are not one number, text or date per trial are shown as text. A header click's sort is kept when the table refreshes (Load, a cut, a setting or a column change), for every dataset and the next session; the flag colors follow their rows, and right-click → **Clear sort** returns to trial order ([Sorted tables](App-Overview#sorted-tables)) |
| Plot | the digital lines over the recording: one bar per event, from its onset to its offset. A normal line's bars run from each rising edge to the next falling edge; an inverted line's (row label `(inverted)`) from each falling edge to the next rising edge. The trial line's bars are colored by pairing state (paired, partial, cut, dropped from the middle by `DropIntervals`, unpaired), and dotted lines across every row mark its onsets and offsets. Right-click the plot to show or hide those lines (shown by default) and the grid lines (hidden by default), and for **Trial labels**: the loaded trials' parameters in alphabetical order (`TrialIndex` included). A ticked parameter writes each paired trial's value above the trial line, starting at the trial's onset; with several ticked, each label reads `name=value, name=value` in the order ticked, and the plot title names them. **No labels** clears them. Like the table's parameter columns, the choice is a preference: it applies to every dataset and the next session, and a parameter a session lacks is listed as *not in these trials* and not written. Zoom and pan are horizontal only: the mouse wheel zooms time in and out about the cursor, dragging pans time |

The summary line under the buttons says whether the pairing is
**APPROVED**, **APPROVED automatically (the counts match)**, **recorded, NOT
REVIEWED** or **NOT RECORDED - review, then Approve**; whether a recorded
pairing went stale (the session, the trial line, its polarity or its
intervals changed: its cuts are dropped); and, with a **WARNING**, when the
numbers of trials and intervals differ, naming any partial intervals.
Changing a setting or a cut re-pairs at once. Cuts are not saved until you
press **Approve pairing** (or **Mark unreviewed**).

![The Trials tab with a count mismatch: 12 trials, 10 intervals, the first partial](images/app-trials-mismatch.png)

<!-- toc -->
**Contents**

- [How trials are paired](#how-trials-are-paired)
- [Auto approval](#auto-approval)
- [Derived events](#derived-events)
- [Naming digital lines](#naming-digital-lines)
- [Line polarity](#line-polarity)
- [Prefetching many datasets](#prefetching-many-datasets)
- [What gets written](#what-gets-written)

<!-- /toc -->

## How trials are paired

Epsych2 holds a digital line on for the duration of every trial: `InTrial` by
default, recorded as an Intan digital input of that name (on Open Ephys, a TTL
line you [name](#naming-digital-lines) `InTrial`). The rule
([details](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#pairing-trials-with-the-trial-line)):

- **In order.** Trial 1 pairs with the first interval of the trial line,
  trial 2 with the second, and so on. The Epsych2 timestamps are not used:
  every interval is taken to be one trial.
- **Count check.** The only thing to check is that the numbers of trials and
  intervals are equal. When they differ, the first `min(trials, intervals)`
  still pair in order, and the summary warns.
- **Cuts resolve a mismatch.** Trials or intervals are dropped from the start
  or the end before pairing (**Resolve a count mismatch**). Cuts belong to the
  dataset: they are saved in its manifest, not in the config.
- **Edge intervals.** An interval that begins at the first sample of the
  recording, or ends at the last, is partial: the line was already on when
  the recording started, or still on when it stopped. Partial intervals are
  flagged, and the warning names them, because they are usually what has to
  be cut.
- **Timestamp check.** Equal counts do not prove the order right. When the
  session has its computer timestamps, each trial's must fall after the end
  of its paired interval and before the next trial's interval begins, since
  Epsych2 logs a trial once it is over and only then starts the next. The
  timestamp can be seconds late (a hit's reward, a busy computer), which is
  fine. The first trial whose timestamp cannot fit its interval, by the
  clock offset the trials before it agree on (to within half a second), is
  named in a warning: a stray pulse on the line plus a missing last pulse
  give equal counts but pair every later trial with the wrong interval, and
  a cut at the wrong end pairs every trial with its neighbor's. The tab's spinners cut only
  from the start or the end; to remove one pulse from the middle, drop it in
  a script, for example
  `P = ds.pairTrials(Cuts=struct('trials', [0 1], 'intervals', [0 0], 'drop', 41)); ds.setTrialPairing(P, "approved")`
  (drops interval 41 and the trial that lost its pulse; the tab keeps such a
  drop while you change the cuts).

| What happened | What you see | Cut |
| --- | --- | --- |
| the recording started after the session began | fewer intervals; the first may be partial | the trials that ran before the recording, from the start. A partial first interval is the trial the recording started in: cut it as well, or keep it paired with its trial |
| the recording stopped before the session ended | fewer intervals; the last may be partial | the last trials, and a partial last interval, from the end |
| the line pulsed once before the first trial | one extra short interval | one interval from the start |
| an inverted line was at its active level before Epsych2 started | an extra partial first interval | one interval from the start |

The [synthetic test project](Synthetic-Tab#synthetic-test-project) has one dataset of each
of the first three kinds, and a clean one.

![The Trials tab after cutting three trials and one interval from the start](images/app-trials-resolved.png)

## Auto approval

With **Auto approve when the counts match** ticked (`Behavior.AutoApprove`,
off by default), a pairing is approved as soon as it is paired (**Load**, a
setting change, **Prefetch ticked**, the behavior step) when it is not
approved yet, it cuts and drops nothing, the trials and the trial-line
intervals are equal in number, at least one, the computer timestamps agree
with the line's trial ends and no trial is paired with a partial edge interval
(`EphysDataset.autoApproveTrialPairing`). The manifest marks the approval as
automatic (`auto_approved`), the summary reads *APPROVED automatically (the
counts match)* and the Project table *pairing approved (auto)*; an existing
`<Name>_behavior.mat` is rewritten with the approved pairing. A count
mismatch, and a pairing whose cuts resolved one, still need **Approve
pairing**: those cuts are yours to approve. **Reset cuts** and cut edits never
approve; approving by hand replaces the automatic mark.

Equal counts do not prove the pairing right: a missing trial at one end and a
spurious pulse at the other also give equal counts. The timestamp check
catches that when the session has computer timestamps, and then the pairing
is left for you; leave the box off to look at every dataset.

## Derived events

**Derived events...** opens a window that defines new lines from the
existing ones: the intervals of a line in the trials that meet conditions on
the trial parameters. With a `Depth` parameter of `0 -2 ... -16`, an event
`Shallow` from `Depth >= -6` and an event `Mid` from `Depth < -6` and
`Depth >= -10` each become a line that the exports, the analysis app and
Visualize take like a recorded one
([how they are made](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#derived-events)).

| Control | What it does |
| --- | --- |
| List | one row per derived event: its name, the line it comes from, its conditions, whether it goes into the original dataset, and its trial and interval counts on the loaded pairing (red: it cannot be made there) |
| **Add**, **Duplicate**, **Remove**, **Up**, **Down** | a new event; a copy of the selected one, to write the next group; delete; reorder (events are made in order, so one can take its intervals from an earlier one) |
| **Name** | the new line's name: letters, digits and `_`, starting with a letter |
| **From line** | the line whose intervals are taken; **Trial** is the trial line. An interval counts for the trial that holds its onset |
| **Conditions** | one logical expression per line, over the trial parameters: `Depth >= -6`, `Depth < -6 & Depth >= -10`, `ismember(Level, [40 60])`, `Hit \| FA` ([the language](Analysis-Scripting#trialselection-which-trials-in-which-groups)). They are kept as typed, so reopen the window to change `Depth >= -6` to `Depth >= -4` |
| **Combine** | **all** (a trial meets every condition) or **any** (at least one) |
| **Include in the original dataset** | also put the line in the extract's events and a true / false trials column of its name in the behavior file (the exports and the analysis app have it either way) |
| Result line | the selected event's counts on the loaded dataset, or what is wrong (a misspelled parameter, a name already taken) |
| Parameters table | the loaded trials' parameters and their values, to write conditions with |

Every edit goes into the config at once (save it as usual); the Trials plot
draws the events as purple rows labeled `(derived)`. The behavior step, or
**Write behavior .mat** and **Approve pairing**, writes them into the behavior
file, and with **Include in the original dataset** brings an existing
extract's events up to date without running the Signals step again.

## Naming digital lines

Every digital line has a native name, from the hardware (Intan
`DIGITAL-IN-04`, Open Ephys `TTL4`), and a name it goes by. Intan RHX names
the lines at acquisition (`InTrial`); Open Ephys does not, so its lines are
`TTL1`, `TTL2`, ... until you name them. Editing a line's **Name** in the
lines table writes a `Signals.LineNames` entry `native=name` (`TTL4=InTrial`),
which is part of the config, so it applies to every dataset. A name equal to
the line's default, or a blank cell, removes the entry. A name must be a valid
MATLAB name, and two lines cannot share one. The pairing is redone at once
from the lines already read, without reading the recording again, and the
trial line and the inverted lines follow the new name
([Digital-line names](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#digital-line-names)). Names apply to
the pairing and to the events the Signals step writes, and so to the exports.

## Line polarity

Readers return every digital line as its high runs. A line ticked
**Inverted** (`Signals.InvertedLines`) is on while low:

| Polarity | On while | Onset | Offset |
| --- | --- | --- | --- |
| normal (default) | high | rising edge | last high sample |
| inverted | low | falling edge | last low sample |

An inverted line's intervals are the complement of its high runs, so a low
stretch at either end of the recording counts as a (partial) interval. The
plot labels the line `(inverted)`. Polarity applies to the pairing and to the
events the Signals step writes, and so to the exports
([Digital-line polarity](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#digital-line-polarity)). Setting a
line's polarity back brings its approved pairing back.

## Prefetching many datasets

**Prefetch ticked** reads and caches the digital lines of every ticked
dataset (Project tab) that has a trial source (an Epsych2 session or TDT
epocs), one after the other (`digitalEvents` for each), so a later **Load**,
the pairing and the behavior step take them from `<Name>_events.mat` instead
of reading the recording. A dataset whose cache is still current is only
checked. With nothing ticked, it asks you to tick some.

- The progress dialog names the dataset and the file being read; **Cancel**
  stops before the next file and keeps what was cached.
- With **Auto approve when the counts match** on, each dataset is also paired,
  and a pairing that qualifies is approved.
- The status bar sums it up: read, already cached, skipped for want of a trial
  source, failed; with auto approval, approved automatically, already
  approved, need review. An alert lists the pairings that need review (with
  the reason, e.g. `12 trial(s) vs 10 interval(s)`) and any failures.

Reading the lines is the slow part of the Trials tab, so prefetching a day's
recordings first makes the review itself quick.

## What gets written

| Action | Writes |
| --- | --- |
| **Load**, **Prefetch ticked** | `<output folder>/<Name>_events.mat`: a cache of the raw digital lines |
| **Approve pairing** / **Mark unreviewed**, or an automatic approval | the dataset's manifest: the status, the cuts, whether the approval was automatic, a fingerprint of the session and the trial line, a summary |
| editing a line's **Name** or **Inverted** | the config (`Signals.LineNames`, `Signals.InvertedLines`): save it to keep the change |
| **Write behavior .mat**, or the behavior step with **Write behavior .mat** on | `<output folder>/<Name>_behavior.mat`: the trials with the pairing columns (`TrialOnset`, `TrialOffset`, sample columns at the recording rate and at each derived signal's rate, `PairingFlag`, `TrialEvents`, ...) and a `pairing` summary ([format](File-Formats#behavior-mat-ephysdatasetbehaviortomat-the-behavior-step)) |

In a run, the behavior step reuses a recorded pairing that still matches
(result `approved` or `needs review`) and records any other as unreviewed, or
approves it (`auto-approved`) when **Auto approve when the counts match** is
on and it qualifies. A mismatch is a `count mismatch` result row and a
`WARNING` log line. Exports are never blocked by an unreviewed pairing: the
review is yours to do.
