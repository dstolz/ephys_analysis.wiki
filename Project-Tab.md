<!-- Generated from documentation/EphysPipelineApp.md ("## Project") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

# Project

The Project tab is where a config starts: name it, point it at a folder of
recordings and scan it, choose where the outputs go and how dataset names
split into tokens, tick the datasets to process, and associate each recording
with its Epsych2 session.

![The Project tab of a scanned project](images/app-project-tab.png)

| Control | Meaning |
| --- | --- |
| Config name, Description | `cfg.Name`, `cfg.Description`. The name is in the title bar and in the name of the script a run saves |
| Project root + Browse... + Recursive + **Scan** | `Project.Root`, `Project.Recursive` (on by default: every subfolder of the root is searched; off: only the root and the folders directly in it, for a flat project or to keep deeper folders out). **Scan** finds the recordings and reads them ([What Scan does](#what-scan-does)). Off while a run is under way |
| Refresh metadata | re-parse all headers: every recording file is opened again, also those a scan leaves closed as unchanged ([What Scan does](#what-scan-does)). For a file that was written again in place (off while a run is under way) |
| Save the pipeline script on each run | `Project.SaveScript` (default on): each run, not a dry run, saves the config's standalone script as `<project root>\pipeline_<config name>.m`, replacing the one the previous run saved; a file of that name that no run saved is left as it is ([details](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#run)) |
| Output root + Browse... | `Project.OutputRoot`: each dataset writes to `<root>/<Name>`, its **output folder**; blank = next to the recording, in the recording folder |
| Tag new datasets + Choose... | (under **Scan**) `Project.AutoTag` and `Project.NewDatasetTags`: each dataset a scan finds for the first time gets these tags ([Tags for new datasets](#tags-for-new-datasets)) |
| Name pattern + Columns | `Project.NamePattern`: how each dataset name splits into tokens ([Name pattern and token columns](#name-pattern-and-token-columns)); one checkbox per token, ticked tokens (`Project.TokenColumns`, default `SubjectID`) become table columns after Name. The label right of the **Tags:** filter shows how many names match, or the pattern error. After a scan that found Open Ephys sessions whose names do not match, the status bar suggests `{SubjectID}_{Date:yyyy-MM-dd}_{Time:HH-mm-ss}*` |
| Filter | (right of **Tags...**) one editable dropdown per name-pattern token, listing the values found (`-` = the name does not match). Rows whose token does not match are hidden; type `*` / `?` wildcards or comma-separated alternatives (case-insensitive). Filters are a view only: they are not saved, and ticks on hidden rows stay in the selection (the label shows `showing k of n (m ticked hidden)`) |
| **Tick Datasets**: **All Visible**, **All Selected**, **Clear all ticks** | **All Visible** ticks every shown row (the filters hide the others); **All Selected** ticks the rows selected in the table (Shift / Ctrl+click selects several; the active dataset's row when none is) and leaves every other tick as it is; **Clear all ticks** unticks every row, shown or hidden, and with no row ticked a run, a plan and every step take all the datasets |
| **Tags...** | edits the tags of the datasets on the selected rows (Shift / Ctrl+click selects several), ticked or not, or of the active dataset when no row is selected; also **Dataset → Tags...** ([Dataset tags](#dataset-tags)) |
| Tags: filter | (under the token filters) the tags picked or typed (**any of** / **all of** them), the tags to leave out (**not**) and a search over the name, key and tags, all applied, as in the [dataset browser](Dataset-Browser) ([Dataset tags](#dataset-tags)). A view only, like the token filters: not saved, and ticks on hidden rows stay in the selection |
| Status: filter | (under the **Tags:** filter) a box per state a dataset can be in; ticked, only the datasets in that state show ([Status filter](#status-filter)). A view only, like the other filters |
| **Source settings** panel (under the table) | the reader options of the **active dataset's** recording system (the [`Acquisition` section](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#acquisition)); the panel's title names the system and only its controls show. They are the config's, so they apply to every dataset of that system in the project, and a change rescans the project. **Open Ephys** ([Open Ephys sessions](#open-ephys-sessions)): what a session with several recordings is (**join recordings** = one dataset, **one dataset per recording** = part folders created in the session folder, **single recording only** = refused), **Record node**, **Stream** and **Event stream** (blank = automatic; the event stream is the stream whose TTL events to use when they are recorded on another stream than the continuous data, an NI-DAQ beside Neuropixels). **TDT (Synapse)**: **Stream** (`Acquisition.TDT.Stream`: an editable list of the active block's stream stores, or a typed name; **automatic** = the stream with the most channels, the highest rate among those) and **Gain (µV per unit)** (`Acquisition.TDT.GainToMicrovolts`: blank = 1e6 for float streams, which TDT stores in volts; needed for a stream stored as integers; a value that is not a number is refused in the status bar), and a line saying what the active block reads (its tooltip lists the block's streams). Intan and binary recordings have no source settings; without an active dataset the panel says so. The Open Ephys options therefore show only once an Open Ephys dataset is scanned and active (a config file can set them before a scan) |
| **Tools** panel (beside the table) | opens datasets in another program. The box on top chooses which: **Active dataset** (the highlighted row) or **Ticked datasets** (the ticked rows, or every dataset when none is ticked, as a run takes them); the label under it names them, and how many of several have sorted output. **Manifest viewer**: each one's `<Name>_manifest.json` in a [manifest viewer](https://github.com/dstolz/ephys_analysis/blob/main/documentation/ManifestViewerApp.md), a window each, cascaded (the same as Dataset → View manifest...). **Copy manifests**: each one's `<Name>_manifest.json` on the Windows clipboard as files, as File Explorer's Copy puts them, to paste into a folder, an e-mail or a chat (a dataset without a manifest gets one written first); a message then lists the files the clipboard holds, read back from it, and any not copied with why (`copyFilesToClipboard`). **Analysis app**: one [analysis app](Analysis-App) on the project with those datasets selected (a new config in project mode with `Source.Selection = "list"` and their keys: it lists every dataset but ticks only these to run, the first of them active; `"all"` when they are every dataset); needs the repository's `analysis` folder on the path. **phy**: phy's template-gui on each one's associated sorted output, a window each (on only when one of them has `params.py`; the others are skipped). **Output folder**: each one's output folder in the file browser (an alert names those not written yet). Opening more than four windows at once asks first |
| **Notes** panel (under Tools) | the note on the **active dataset**, the analysis app's dataset note in `<Name>_notes.json` ([Dataset notes](#dataset-notes)); its title names the dataset |

<!-- toc -->
**Contents**

- [What Scan does](#what-scan-does)
- [Open Ephys sessions](#open-ephys-sessions)
- [Name pattern and token columns](#name-pattern-and-token-columns)
- [The Datasets table](#the-datasets-table)
- [Dataset tags](#dataset-tags)
- [Status filter](#status-filter)
- [Dataset variables](#dataset-variables)
  - [Tags for new datasets](#tags-for-new-datasets)
- [Dataset notes](#dataset-notes)
- [Behavior (Epsych2) sessions](#behavior-epsych2-sessions)

<!-- /toc -->

## What Scan does

Until a project is scanned, the Project tab shows a card in place of the
table, "No project is loaded yet.", with **Choose project root...** (browse,
then scan) and **Try with made-up data** (File → Create synthetic test
project). A scan with no project root, or with a folder that is not there,
says so by the one "No project is loaded" message. While the app starts, the
startup window has a **Skip scan** button for a slow network share: pressed,
the scan stops at the next dataset and the project stays unscanned (press
**Scan** later).

![The Project tab before a project is scanned](images/app-project-empty.png)

1. It builds `EphysProject(root, Recursive=, ReaderOptions=)`: one dataset
   for every folder under the root that a registered reader
   ([readers](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#acquisition-readers)) claims. That is a folder holding Intan
   `*.rhd` files (or `info.rhd` with its `.dat` files); an Open Ephys GUI
   session folder, the one holding `Record Node <id>` folders, in any of the
   GUI's record engines (Binary, Open Ephys format, NWB); a TDT Synapse block
   (a `*.tsq` file); or a folder with a `recording.json` descriptor (the
   [universal binary format](File-Formats#universal-recording-format-recordingjson)).
   A dataset is named by its folder. An Open Ephys session read as **one
   dataset per recording** gives one dataset per recording instead
   ([Open Ephys sessions](#open-ephys-sessions)).
2. `P.refresh()` reads each dataset's header metadata (sample rate, channels,
   duration, files; no samples are read) and restores what its manifest,
   `<Name>_manifest.json`, records (`applyManifest`): its probe, excluded
   channels, manual artifact periods, sorted-output folder and Epsych2
   session. An Intan recording whose files do not all hold the same
   channels (one switched off or on in RHX while it recorded) keeps only the
   channels every file holds; the scan does not print
   `IntanReader:refreshMetadata:ChannelsDropped` in the Command Window. The
   channels left out are in the dataset's `DroppedChannels` and its
   manifest (**Dataset → View manifest...**, row *Channels left out*).

   What is read from each Intan `*.rhd` file (its header and the check of
   its clock) is kept on this computer, under the file's path, size and
   modification time
   ([`RecordingFileIndex`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/RecordingFileIndex.m):
   `%LOCALAPPDATA%\ephys_analysis\recording_index.mat`, or the file the
   environment variable `EPHYS_RECORDING_INDEX_FILE` names). A later scan,
   in any MATLAB on the computer, opens only the files that are new or
   changed: the headers of 106 recordings (1,407 files, a local disk) took
   about 26 s to read and take about 3 s from the index. The first scan of a
   project on a computer
   is therefore the slow one. **Refresh metadata** opens every file again,
   and deleting the index file costs only the next scan's time.
3. A dataset with no Epsych2 session takes the one Epsych2 file (a `.mat`
   holding `Data` and `Info`) at the top of its own folder, when there is
   exactly one (`associateFolderBehavior`). That is where the [Copy](Copy-Tab#copy)
   tab puts a session's behavior file, so copied sessions fill the
   **Behavior** column without any search folders. With none, or several,
   nothing is associated.
4. It rewrites each manifest with the fresh metadata (`writeManifest`). A
   dataset that had no manifest is new: with **Tag new datasets** on it first
   takes those tags ([Tags for new datasets](#tags-for-new-datasets)).

A progress dialog with **Cancel** follows the scan. A dataset whose headers
cannot be read stays in the table with `NaN` metadata, and an alert lists the
datasets whose headers or manifest could not be read (a manifest that cannot
be read is left as it is).

## Open Ephys sessions

A dataset can be a session folder written by the Open Ephys GUI, named from the
GUI's prepend text, start time and append text
(`SUBJ-ID-1219_2026-07-07_16-35-39`, or with a suffix such as `_active`). The
session folder is the dataset; the Record Node, experiment and recording
folders inside it never are ([details](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#open-ephys-sessions)).
The **Source settings** panel shows the Open Ephys options while an Open
Ephys dataset is active:

- **Recordings**: a session with several recordings (recording stopped and
  restarted, or acquisition restarted) is one dataset, its recordings joined
  end to end with a warning at each join (**join recordings**, the default);
  one dataset per recording (**one dataset per recording**: the scan creates
  a part folder per recording inside the session folder, named from the
  recording's own start time); or refused, reported per dataset (**single
  recording only**). `Acquisition.OpenEphys.Recordings`.
- **Record node**: the Record Node id to read (`101`); blank = the only one,
  or the lowest id when there are several. `Acquisition.OpenEphys.RecordNode`.
- **Stream**: the continuous stream to read, by name (`Rhythm Data`); blank =
  the stream with the most headstage channels. `Acquisition.OpenEphys.Stream`.
- **Event stream**: the stream whose TTL events to use when they are recorded
  on another stream than the continuous data (an NI-DAQ beside Neuropixels);
  blank = the continuous stream's own TTLs. `Acquisition.OpenEphys.EventStream`.

Changing any of them rescans the project, because it changes which folders
are datasets. Things to know about Open Ephys datasets:

- **Name pattern.** The default pattern does not match Open Ephys names. Use
  `{SubjectID}_{Date:yyyy-MM-dd}_{Time:HH-mm-ss}*` (the `*` takes an appended
  suffix), which the status bar suggests after such a scan.
- **Digital lines** are `TTL1`, `TTL2`, ... Name the trial line on the
  [Trials](Trials-Tab#naming-digital-lines) tab (`TTL4` → `InTrial`).
- **Part folders.** With **one dataset per recording**, the session's Epsych2
  file is in the session folder, not in the part folder, so the behavior step
  finds it through the **Behavior** search folders, by start time. Two parts
  that start in the same minute would get the same unit labels: use **join
  recordings** for those.
- The **Format** column reads `openephys-binary`, `openephys-legacy` (the
  Open Ephys format) or `openephys-nwb`.

## Name pattern and token columns

Dataset names usually hold the subject and the recording's start, e.g.
`SUBJ-ID-1255_260908_103949`. **Name pattern** (`Project.NamePattern`) says
how a name splits into tokens; the default is
`{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}`. A `{Token}` matches any text, a
`{Token:yyMMdd}` that many digits, `*` any text that is not kept, and anything
else itself; the whole name must match
([syntax](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#dataset-name-tokens)). Fixed text belongs in the
pattern: `SUBJ-ID-{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}` gives
`SubjectID = 1255` for that name, the default `SUBJ-ID-1255`.

The tokens are used in two places:

- **Unit labels.** The `SubjectID`, `Date` and `Time` tokens label every
  sorted unit, e.g. `su042_1255_260908T1039` ([Unit labels](Review-Tab#unit-labels)).
  The Export step refuses to write units for a dataset whose name does not
  match.
- **The table.** Each token can be a column (**Columns**) and a filter
  (**Filter**).

## The Datasets table

Table columns (drag a header to reorder; the order is kept across refreshes
and saved in the app preferences; click a header to sort, and the sort is kept
the same way, see [Sorted tables](App-Overview#sorted-tables)): **Select**, Name, the ticked name tokens
(`-` when the name does not match the pattern), **Key** (the folder relative to
the project root, e.g. `SYNTH-01/SYNTH-01_260914_131653`: what the config
stores, since folder names need not be unique), Acq date, Ch, Fs (Hz),
Dur (min), Format (`traditional`, `one-file-per-signal`,
`one-file-per-channel`, `openephys-binary`, `openephys-legacy`,
`openephys-nwb`, `tdt` or `binary`), Probe
(`default: <file>` when the dataset has none of its own and the config's
default probe applies), Exclude,
**Sorting** (the good units of the sort: `auto: 12 good units` while the
sorter's labels stand, `phy: 9 good units` once phy saved a label, merge or
split there, see [What phy changed](Sorting-Tab#what-phy-changed); `, manual folder`
when the folder was chosen on the Sorting tab rather than found where the
sorter writes it),
**Behavior** (subject, trial count and the recorded pairing status:
`pairing approved`, `pairing approved (auto)`, `pairing unreviewed`),
**Tags** (the dataset's tags, `draft, pilot`; a click on the cell edits them,
see [Dataset tags](#dataset-tags)). A probe,
hand-picked sorted-output folder or Epsych2 session that is associated but not
there now (a disk or share not connected) reads `missing: <file>`
(`missing: manual` for the sorted-output folder). Each column is as wide as
its contents (Tags has a fixed width, so an empty cell is easy to click), and
in a window narrower than the columns the table scrolls sideways. Ticks are written to
`Project.Datasets` as keys; with no ticks `Project.Selection` is `"all"`.
Clicking a row makes its dataset the active one; its row is highlighted.

## Dataset tags

A tag is a short label you put on a dataset to group it, filter on it and
find it again in the exports: `draft`, `pilot`, `2-shank`. Tags are
metadata only: no step reads them, and every output is the same with or
without them. A tag is 1 to 50 characters of letters, digits, `-`, `_` and
`.`, stored lowercase (`Pilot` is `pilot`); a dataset holds at most 12, kept
sorted ([tag rules](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#tags)). They are saved in the dataset's manifest
(`tags`), written as soon as you press OK, so they survive a rescan and travel
with the outputs. They are not part of the config: an edit never marks it
unsaved.

The tag window opens two ways:

- **A click on a Tags cell** edits that one dataset (and makes it the active
  one), whatever is selected or ticked. **Available** lists the tags in use on the
  project's other datasets (select and **Add selected**, or double-click);
  **New tag** takes new ones, several separated by commas (an entry that is
  no valid tag is named in red and nothing is added); **Current** is the set
  you are building (**Remove selected**, **Clear all**). **OK** saves it.
- **Tags...** (beside the **Tick Datasets** buttons, and **Dataset → Tags...**) works on the
  rows **selected** in the table (click one, Shift / Ctrl+click for more),
  whether they are ticked or not: the ticks choose what a run processes,
  not what is tagged. With one row selected it is the same single edit,
  and with none it edits the active dataset. With two or more selected it
  is a bulk edit: **Add to all** or **Remove from all**, the tags on every
  selected dataset and on some of them shown above the list
  (`On some: draft (2 of 5)`). In Add to all, **Available** leaves out the
  tags every selected dataset already has and shows how many have each
  of the others (`draft (2 of 5)`). Remove from all takes the tags you pick off
  every dataset that has them.

When adding would take a dataset over 12 tags, **If a dataset would exceed
the limit** decides: **Cancel the whole edit** (the default) keeps the window
open and names each such dataset, so nothing is half done; **Skip that
dataset** first lists the datasets it will leave out and turns OK into
**Apply to N**, and the second press applies to the others. The status bar
then says how many were tagged, and its hint names each skipped dataset and
why (`rec3 (14 tags, 2 over the limit of 12)`). The choice is kept until the
app closes. A failed manifest write is reported as for any other per-dataset
edit (the change holds until the next scan). Tags cannot be edited while a
run is going.

The **Tags:** filter above the table, under the token filters, hides rows the same way the token
filters do. Pick a tag in the dropdown, or type several separated by commas,
and choose **any of** (a dataset with at least one of them) or **all of**
(with every one); a typed term that is no valid tag matches nothing. **not**
leaves out the datasets holding any of the tags picked or typed there (a
dataset with no tags is never left out by it). **search** keeps the datasets
whose name, key or tags hold every word typed, ignoring case. The parts are
combined: a row shows when it passes all of them, and an empty part passes
every row. It is the [dataset browser](Dataset-Browser)'s filter
(`datasetFilter`) without the subject lists. Both dropdowns list the tags in
use, and follow every edit. The label counts the tag filter as one filter (`showing k of n (m ticked
hidden)`).

## Status filter

The **Status:** boxes under the **Tags:** filter show the datasets that still
need work. Tick a box and only the datasets in that state show:

| Box | The datasets shown |
| --- | --- |
| No behavior | no trial source: no Epsych2 session associated (or the one associated is not there now) and no TDT trial epocs |
| Not paired | a trial source, but no trial pairing recorded yet (the [Trials](Trials-Tab#trials) tab, or the run's behavior step) |
| Not approved | a trial pairing recorded but not approved (Trials tab: **Approve pairing**) |
| Not sorted | no sorted output there: never sorted, or the folder associated is not there now |
| Not curated in phy | sorted, but phy has not saved a label, merge or split there yet (the **Sorting** cell reads `auto`, not `phy`) |
| No probe | no probe of its own, from a probe rule or the default, or its file is not there now |

With several boxes ticked, a dataset in **any** of those states shows (tick
**Not paired** and **Not approved** for every pairing still to do). The
status filter and the token and tag filters are combined: a row shows when it
passes them all. Like them, it is a view only, not saved; ticks on hidden
rows stay in the selection, and the label counts it as one filter. A box is
looked at again on every refresh of the table, so a dataset leaves the view
as soon as it is sorted, paired or approved.

## Dataset variables

**Variables...** (under **Tags...**, and **Dataset → Variables...**) records
values on the datasets of the rows **selected** in the table, ticked or not,
or on the active dataset when none is selected; a click on a **Variables**
cell edits that dataset's alone. The window (`VariableDialog`) has a row per
dataset and a column per variable:

- **New variable** adds a column; type its **Label** (`Probe Depth`) and the
  **Name** follows it (`probeDepth`, the name data structures use) until you
  type one of your own (clear it to get the suggestion back). **Units** and
  **Description** are optional; **Type** is *Automatic* (a number when every
  value reads as one), *Number* or *Text*.
- Type each dataset's value in its cell; an empty cell means the dataset
  does not have the variable. **Same value for all** + **Fill column** fills
  every row, **Clear column** empties it, **Remove variable** takes the
  column out (the variable is removed from every dataset on OK).
- **Use a variable from other datasets...** adds a variable in use on the
  project's other datasets, with its name, label, units and description.

**OK** saves each changed dataset's set (`EphysDataset.setVariables`) and
writes its manifest; the status bar says what changed (*Variables of recA:
probeDepth updated.*). Only the latest values are kept; the manifest notes
when each variable changed. The **Variables** column shows them in one line
(`probeDepth = 1200 µm; cohort = 3`). Variables are not part of the config
and cannot be edited while a run is going. See
[EphysDataset: Variables](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#variables).

### Tags for new datasets

**Tag new datasets** (under **Scan**) tags every recording as it arrives,
`cohort-3` or `pilot` say, so you need not find and tag each one by hand.
Tick it and type the tags in the field beside it, separated by commas, or
press **Choose...** to pick them in the tag window from the tags in use (and
type new ones there). From then on, each dataset a scan finds for the first
time gets those tags. A dataset is new when it has no manifest yet, that is,
no scan has seen it before. The tags are written to its manifest at once, so
it gets them once: tags you take off later do not come back, and datasets
scanned before keep the tags they have.

The setting belongs to the config (`Project.AutoTag`, `Project.NewDatasetTags`),
so each project has its own and saving the config keeps it. The field takes
the tag rules: an entry that is no valid tag, or more than 12 tags, is
refused with an alert and the field keeps what it had; what it takes it
shows lowercase and sorted. The first tag you type ticks **Tag new
datasets**, and clearing the field unticks it; ticking it while the field is
empty opens **Choose...**. After a scan the status bar says how many new
datasets were tagged (`Tagged 3 new dataset(s) with cohort-3, pilot.`). Runs
outside the app do the same: `EphysPipeline` and the standalone script pass
the tags to `EphysProject.refresh` (`NewTags=`).

## Dataset notes

The **Notes** panel, under the Tools panel, holds the note on the **active
dataset** (the highlighted row): free text on what happened in the session,
why a recording looks odd. It is the analysis app's dataset note
([Notes](Analysis-App#notes)), kept in `<Name>_notes.json` in the
dataset's output folder ([the file](File-Formats#notes-name_notesjson),
written with `DatasetNotes`), so either app shows what the other wrote. The
panel's title names the dataset; click another row and it shows that
dataset's note. What you type is saved when you click anywhere else; the
status bar says *Saved the note on recA.* Text typed but not saved yet is
saved before the panel shows another dataset. The ends are trimmed, and an
empty box removes the note. The file's other notes, on channels and units,
stay as they are. An output folder not made yet is made for the file. Notes
are not part of the config, so an edit never marks it unsaved. When the
file cannot be written (a read-only share) an alert says why and the text
stays in the box. The box is off until a scan, over a notes file that
cannot be read (its placeholder says why) and when the repository's
`analysis` folder, which holds `DatasetNotes`, is not on the path.

## Behavior (Epsych2) sessions

The **Behavior (Epsych2)** panel associates each recording with its Epsych2
session file, a `.mat` holding `Data` (one element per trial) and `Info` (the
session snapshot). The association is saved in the dataset's manifest, and
the [Trials](Trials-Tab#trials) tab reviews the trial-by-trial pairing. A recording
folder that holds exactly one Epsych2 file, as a folder the Copy tab wrote
does, is associated with it at the scan ([What Scan does](#what-scan-does)).
Nothing is plotted here.

| Control | Meaning |
| --- | --- |
| Behavior as a pipeline step | `Behavior.Enabled`: the run's behavior step |
| Search | `Behavior.Search` (on by default): look in the search folders for a session for each dataset that has none |
| search folders + **Add folder...** | `Behavior.SearchDirs`: folders searched recursively for Epsych2 `.mat` files, separated by `;` |
| Match | `Behavior.Match`: `prefix, then time` (default), `prefix only` or `time only` (below) |
| offset (min) | `Behavior.MaxStartOffsetMin` (default 30): the largest start-time difference the time rule accepts |
| **Find sessions for selected** | runs the behavior step now on the ticked datasets (all when none are ticked) |
| Associate file... / Clear | picks a session `.mat` for the active dataset by hand, or removes its association |
| Write behavior .mat | `Behavior.WriteFile` (default on): the step saves each associated session once as `<Name>_behavior.mat` in the dataset's output folder |
| Re-match existing | `Behavior.Overwrite`: the step also matches the datasets that already have a session |

The match rules ([`matchEpsychSession`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#epsych2-sessions)):
**prefix**: the recording folder name, or one of its file names, starts with
the session file's name, which is how Epsych2 names Intan RHX recordings when
it controls the recorder; the longest name wins, and a tie is ambiguous.
**time**: the session whose start is nearest the recording's, within the
offset, among the sessions of the recording's subject (a session whose
subject is not in the recording's name or file names is skipped: two animals
recorded at once start sessions within minutes of each other). **prefix, then
time**: prefix first, then time.

What the behavior step does for each ticked dataset:

1. **Matches a session.** A dataset that has one keeps it unless **Re-match
   existing** is ticked. Result statuses: `associated`, `matched (prefix)`,
   `matched (time)`, `ambiguous`, `unmatched`, and `behavior file missing`
   for an association whose file is not there now (it is kept).
2. **Pairs the trials** with the trial line, when **Pair trials in the
   behavior step** is ticked on the Trials tab. A recorded pairing that still
   fits is reused; otherwise a new one is recorded as unreviewed, or as
   approved when **Auto approve when the counts match** is on and the counts
   match without cuts.
3. **Writes `<Name>_behavior.mat`**, when **Write behavior .mat** is ticked,
   on every run.

`<Name>_behavior.mat` is the only output that holds behavior data: the
Signals, Spikes and Export outputs do not carry it.

With **Search** off the step searches no folder and matches nothing: it pairs
and writes only the sessions already associated (by hand, or the one session
file in the recording folder that a scan associates), and reports a dataset
without one as `no session`. The search folders, match rule, offset and
**Re-match existing** are grayed out, and the step button reads **Write
behavior for selected**.
