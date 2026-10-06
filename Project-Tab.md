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
| Refresh metadata | re-parse all headers, after files changed on disk (off while a run is under way) |
| Save the pipeline script on each run | `Project.SaveScript` (default on): each run, not a dry run, saves the config's standalone script as `<project root>\pipeline_<config name>.m`, replacing the one the previous run saved; a file of that name that no run saved is left as it is ([details](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#run)) |
| Output root + Browse... | `Project.OutputRoot`: each dataset writes to `<root>/<Name>`, its **output folder**; blank = next to the recording, in the recording folder |
| Name pattern + Columns | `Project.NamePattern`: how each dataset name splits into tokens ([Name pattern and token columns](#name-pattern-and-token-columns)); one checkbox per token, ticked tokens (`Project.TokenColumns`, default `SubjectID`) become table columns after Name. The label shows how many names match, or the pattern error. After a scan that found Open Ephys sessions whose names do not match, the status bar suggests `{SubjectID}_{Date:yyyy-MM-dd}_{Time:HH-mm-ss}*` |
| Filter | one editable dropdown per name-pattern token, listing the values found (`-` = the name does not match). Rows whose token does not match are hidden; type `*` / `?` wildcards or comma-separated alternatives (case-insensitive). Filters are a view only: they are not saved, and ticks on hidden rows stay in the selection (the label shows `showing k of n (m ticked hidden)`) |
| All / None | **All** ticks every shown row; **None** unticks every row, shown or hidden |
| **Source settings** panel (under the table) | the reader options of the **active dataset's** recording system (the [`Acquisition` section](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#acquisition)); the panel's title names the system and only its controls show. They are the config's, so they apply to every dataset of that system in the project, and a change rescans the project. **Open Ephys** ([Open Ephys sessions](#open-ephys-sessions)): what a session with several recordings is (**join recordings** = one dataset, **one dataset per recording** = part folders created in the session folder, **single recording only** = refused), **Record node** and **Stream** (blank = automatic). **TDT (Synapse)**: **Stream** (`Acquisition.TDT.Stream`: an editable list of the active block's stream stores, or a typed name; **automatic** = the stream with the most channels, the highest rate among those) and **Gain (µV per unit)** (`Acquisition.TDT.GainToMicrovolts`: blank = 1e6 for float streams, which TDT stores in volts; needed for a stream stored as integers; a value that is not a number is refused in the status bar), and a line saying what the active block reads (its tooltip lists the block's streams). Intan and binary recordings have no source settings; without an active dataset the panel says so. The Open Ephys options therefore show only once an Open Ephys dataset is scanned and active (a config file can set them before a scan) |
| **Tools** panel (beside the table) | opens datasets in another program. The box on top chooses which: **Active dataset** (the highlighted row) or **Ticked datasets** (the ticked rows, or every dataset when none is ticked, as a run takes them); the label under it names them, and how many of several have sorted output. **Manifest viewer**: each one's `<Name>_manifest.json` in a [manifest viewer](https://github.com/dstolz/ephys_analysis/blob/main/documentation/ManifestViewerApp.md), a window each, cascaded (the same as Dataset → View manifest...). **Analysis app**: one [analysis app](Analysis-App) on the project with those datasets selected (a new config in project mode with `Source.Selection = "list"` and their keys: it lists every dataset but ticks only these to run, the first of them active; `"all"` when they are every dataset); needs the repository's `analysis` folder on the path. **phy**: phy's template-gui on each one's associated sorted output, a window each (on only when one of them has `params.py`; the others are skipped). **Output folder**: each one's output folder in the file browser (an alert names those not written yet). Opening more than four windows at once asks first |

## What Scan does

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
   session.
3. A dataset with no Epsych2 session takes the one Epsych2 file (a `.mat`
   holding `Data` and `Info`) at the top of its own folder, when there is
   exactly one (`associateFolderBehavior`). That is where the [Copy](Copy-Tab#copy)
   tab puts a session's behavior file, so copied sessions fill the
   **Behavior** column without any search folders. With none, or several,
   nothing is associated.
4. It rewrites each manifest with the fresh metadata (`writeManifest`).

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
**Sorting** (units, `curated` when phy saved the labels, `auto` = found where
Kilosort4 writes it / `manual` = a folder chosen on the Sorting tab),
**Behavior** (subject, trial count and the recorded pairing status:
`pairing approved`, `pairing approved (auto)`, `pairing unreviewed`). A probe,
hand-picked sorted-output folder or Epsych2 session that is associated but not
there now (a disk or share not connected) reads `missing: <file>`
(`missing: manual` for the sorted-output folder). Ticks are written to
`Project.Datasets` as keys; with no ticks `Project.Selection` is `"all"`.
Clicking a row makes its dataset the active one; its row is highlighted.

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
offset. **prefix, then time**: prefix first, then time.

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
**Re-match existing** are greyed out, and the step button reads **Write
behavior for selected**.
