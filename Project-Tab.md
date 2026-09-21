The **Project** tab is where a config starts:
- name the config;
- point it at a folder of recordings (Intan, Open Ephys or the universal binary format) and scan it;
- choose where outputs go and how dataset names split into subject, date and time;
- say how Open Ephys sessions are read;
- tick the datasets to process;
- associate each recording with its Epsych2 behavior session.

![Project tab with a scanned project](images/app-project-tab.png)

## Config name and project root

| Control | Meaning | Config field |
| --- | --- | --- |
| **Config name**, **Description** | free text. The name appears in the title bar, the diagram and generated scripts | `Name`, `Description` |
| **Project root** + **Browse...** | the folder scanned for recordings | `Project.Root` |
| **Recursive** | on (default): Scan searches every subfolder of the root. Off: only the root and the folders directly in it, for a flat project or to keep deeper folders out | `Project.Recursive` |
| **Scan** | finds every recording under the root and reads its header metadata and manifest (below) | |
| **Refresh metadata** | re-reads every dataset's headers (after files changed on disk) | |
| **Output root** + **Browse...** | where each dataset's outputs go: `<Output root>/<Name>`. Blank = next to each recording, in the recording folder | `Project.OutputRoot` |
| **Open Ephys:** recordings, **Record node**, **Stream** | how Open Ephys GUI sessions are read ([below](#open-ephys-sessions)) | `Acquisition.OpenEphys.*` |

### What Scan does

1. It finds every folder under the root (or, with **Recursive** off, the root and the folders directly in it) that a reader recognizes as a recording:
   - a folder that directly contains Intan `*.rhd` files (including `info.rhd` with its `.dat` files);
   - an Open Ephys GUI session folder: the folder holding `Record Node <id>` folders, in any of the GUI's record engines (Binary, Open Ephys format, NWB);
   - a folder with a `recording.json` descriptor in the [universal binary format](Custom-Recording-Formats).

   One folder is one dataset. Its name is the folder name. (An Open Ephys session read as **one dataset per recording** gives one dataset per recording instead; see below.)
2. It reads each dataset's header metadata: sample rate, channels, duration, files. No amplifier data is loaded.
3. It restores each dataset's saved state from `<Name>_manifest.json` in its folder:
   - probe map;
   - excluded channels;
   - manual artifact periods;
   - sorted-output folder;
   - Epsych2 session and approved trial cuts.
4. A dataset with no Epsych2 session associated takes the **one** Epsych2 file (a `.mat` holding `Data` and `Info`) at the top of its own folder, if there is exactly one. That is where the [Copy tab](Copy-Tab) puts a session's behavior file (or its stitched file), so copied sessions fill the **Behavior** column without any search folders. With none, or several, nothing is associated: that is left to the behavior step or to you.
5. It rewrites the manifest with the fresh metadata.

A progress dialog shows the scan. A dataset whose headers cannot be read stays in the list without metadata, and a warning is printed in the Command Window.

## Open Ephys sessions

A dataset can be a session folder written by the [Open Ephys GUI](https://open-ephys.github.io/gui-docs/): named from the GUI's prepend text, start time and append text (`SUBJ-ID-1219_2026-07-07_16-35-39`, or with a suffix such as `_active`), holding one `Record Node <id>` folder per Record Node. The session folder is the dataset; the Record Node, experiment and recording folders inside it never are. Binary (the GUI default), Open Ephys format and NWB sessions are all read.

The **Open Ephys:** row sets how they are read. Changing any of it rescans the project, because it changes which folders are datasets.

| Control | Meaning | Config field |
| --- | --- | --- |
| recordings | what a session with several recordings is (recording stopped and restarted, or acquisition restarted). **join recordings (one dataset)** (default): the recordings end to end, with a warning at each join. **one dataset per recording**: the scan creates a **part folder** per recording inside the session folder, named from the recording's own start time, and each is a dataset. **single recording only**: a session with several recordings is refused (reported per dataset) | `Acquisition.OpenEphys.Recordings` |
| **Record node** | the Record Node id to read, e.g. `101`. Blank (*automatic*): the only one, or the lowest id when there are several | `Acquisition.OpenEphys.RecordNode` |
| **Stream** | the continuous stream to read, by name (e.g. `Rhythm Data`). Blank (*automatic*): the stream with the most headstage channels | `Acquisition.OpenEphys.Stream` |

Things to know about Open Ephys datasets:

- **Name pattern.** The default pattern does not match Open Ephys names. After a scan that found Open Ephys sessions whose names do not match, the status bar suggests `{SubjectID}_{Date:yyyy-MM-dd}_{Time:HH-mm-ss}*` (the `*` absorbs an appended suffix).
- **Digital lines** are named `TTL1`, `TTL2`, … Name the trial line on the [Trials tab](Trials-Tab#naming-digital-lines) (`TTL4` → `InTrial`).
- **Part folders.** In **one dataset per recording** mode, the session's Epsych2 file is in the session folder, not in the part folder, so the behavior step finds it through the **Behavior** search folders, by start time. Two parts that start in the same minute would get the same unit labels: use **join recordings** for those.
- The **Format** column reads `openephys-binary`, `openephys-legacy` (the Open Ephys format) or `openephys-nwb`.

Sorting an NWB session with the SpikeInterface engine needs `h5py` in the Python environment ([Installation](Installation)); the native Kilosort4 engine reads it in MATLAB.

## Name pattern and token columns

Dataset names usually encode the subject and the recording start time, e.g. `SUBJ-ID-1255_260908_103949`. **Name pattern** (`Project.NamePattern`) says how a name splits into **tokens**. The tokens are used in two places:

- **Sorted-unit labels.** The `SubjectID`, `Date` and `Time` tokens label every sorted unit, e.g. `su042_1255_260908T1039`. The Spikes and Export steps refuse to write units for a dataset whose name does not match (see [Unit labels](Review-Tab#unit-labels)).
- **The table.** Each token can be a table column and a filter.

The default pattern is `{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}`.

| In the pattern | Matches |
| --- | --- |
| `{Token}` | any text, as short as possible |
| `{Token:yyMMdd}` | a date/time format made only of `y M d H h m s`: that many digits |
| `{Token:<regex>}` | any other format is a regular expression |
| `*` | any text that is not kept |
| anything else | itself, literally (e.g. the `_` separators) |

The whole name must match. Put fixed text in the pattern to keep it out of a token. `SUBJ-ID-{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}` gives `SubjectID = 1255` for `SUBJ-ID-1255_260908_103949`, while the default pattern gives `SubjectID = SUBJ-ID-1255`. For unit labels, the pattern needs a `SubjectID` token plus `Date` and `Time` tokens whose formats give the year, month, day, hour and minute. The subject may not contain `_` or spaces.

| Control | Meaning |
| --- | --- |
| **Columns:** one checkbox per token | ticked tokens become table columns after **Name** (`Project.TokenColumns`, default `SubjectID`) |
| status text (right) | how many names match the pattern, or the pattern error |
| **Filter:** one dropdown per token | show only rows whose token matches. Pick a value or type one: `*` and `?` are wildcards, commas separate alternatives, matching ignores case. `-` means the name did not match the pattern |

Filters change only what the table shows. They are not saved in the config, and ticked rows that a filter hides stay ticked. The status text then reads `showing k of n (m ticked hidden)`.

## The Datasets table

| Column | Shows |
| --- | --- |
| **Select** | tick to include the dataset in runs and plans |
| **Name** | the folder name |
| token columns | the ticked name tokens (`-` when the name does not match) |
| **Key** | the folder relative to the project root, e.g. `SYNTH-01/SYNTH-01_260914_131653`. Configs store the selection as keys, because folder names need not be unique |
| **Acq date**, **Ch**, **Fs (Hz)**, **Dur (min)**, **Format** | header metadata. Format is `traditional`, `one-file-per-signal`, `one-file-per-channel` (Intan), `openephys-binary`, `openephys-legacy`, `openephys-nwb` (Open Ephys) or `binary` |
| **Probe** | the assigned probe map file (`-` for none), from the [Probe tab](Probe-Tab) |
| **Exclude** | excluded channels, e.g. `5,17-18` |
| **Sorting** | the associated sorted output: `auto` (found where Kilosort4 writes it) or `manual` (a folder you chose), the unit count, and `curated` when phy labels exist |
| **Behavior** | the associated Epsych2 session: subject and trial count, plus `pairing approved` / `pairing unreviewed` once a trial pairing is recorded, and `pairing approved (auto)` for one [approved automatically](Trials-Tab#auto-approval) |

| Button | Effect |
| --- | --- |
| **All** | ticks every row the filters show |
| **None** | unticks every row, shown or hidden |
| **Open in phy** | opens the active dataset's sorted output in phy (enabled when it has `params.py`) |

**Ticks** choose what runs. They are written to the config: `Project.Selection = "list"` with the ticked keys in `Project.Datasets`, or `"all"` when nothing is ticked, which means every dataset. **Clicking a row** makes it the [active dataset](App-Overview#the-active-dataset-and-the-ticked-datasets), shown bold on light blue. Drag a column header to reorder the columns; the order is kept as a preference. Click a header to sort.

## Behavior (Epsych2) sessions

The panel at the bottom associates each recording with its Epsych2 session file. That is a `.mat` holding `Data` (one element per trial) and `Info` (the session snapshot). The association is saved in the dataset's manifest. The trial-by-trial pairing is reviewed on the [Trials tab](Trials-Tab).

A recording folder that holds exactly one Epsych2 file, as a folder copied by the Copy tab does, is associated with it at the scan ([What Scan does](#what-scan-does)), so for copied sessions you need neither search folders nor matching.

| Control | Meaning | Config field |
| --- | --- | --- |
| **Match sessions as a pipeline step** | enables the behavior step in runs | `Behavior.Enabled` |
| search folders + **Add folder...** | folders searched recursively for Epsych2 `.mat` files, separated by `;` | `Behavior.SearchDirs` |
| **Match:** | `prefix, then time` (default), `prefix only` or `time only` (below) | `Behavior.Match` |
| offset field (minutes, default 30) | the largest start-time difference accepted by the time rule | `Behavior.MaxStartOffsetMin` |
| **Find sessions for selected** | runs the behavior step now on the ticked datasets (all when none are ticked) and switches to the Run tab | |
| **Associate file...** | pick the session `.mat` for the active dataset by hand | |
| **Clear** | removes the active dataset's association | |
| **Write behavior .mat** | the behavior step writes `<Name>_behavior.mat` for every associated dataset | `Behavior.WriteFile` |
| **Re-match existing** | the behavior step also re-matches datasets that already have a session | `Behavior.Overwrite` |

**Match rules.**

- **prefix**: the recording folder name, or one of its file names, starts with the session file's name. This is how Epsych2 names Intan RHX recordings when it controls the recorder, so it is exact in that case. The longest matching name wins, and a tie is reported as ambiguous.
- **time**: the session whose start time is nearest to the recording's acquisition date, within the offset limit.
- **prefix, then time**: tries prefix first, then time.

What the behavior step does for each ticked dataset:

1. **Matches a session.** Datasets that already have one keep it, unless **Re-match existing** is ticked. Result statuses: `associated`, `matched (prefix)`, `matched (time)`, `ambiguous`, `unmatched`.
2. **Pairs the trials** with the trial line, when **Pair trials in the behavior step** is ticked on the Trials tab. A recorded pairing that still fits is reused; otherwise a new, unreviewed pairing is recorded, or an approved one when **Auto approve when the counts match** is on and the counts match without cuts.
3. **Writes `<Name>_behavior.mat`**, when **Write behavior .mat** is ticked. It is rewritten on every run.

`<Name>_behavior.mat` is the only output that holds behavior data: the signals, spikes and export files do not duplicate it. See [Output files](Output-Files#behavior).

## Related

- [Trials tab](Trials-Tab): review how trials pair with the trial digital line.
- [Probe tab](Probe-Tab): assign probe maps and exclusions.
- [Run and Diagram tabs](Run-and-Flow-Tabs): run the steps on the ticked datasets.
- [Clean up tab](Clean-Up-Tab): free local disk space for the ticked datasets.
- Scripting: `EphysProject`, dataset keys and `refresh` are covered in [Working with datasets](Working-with-Datasets) and [API: EphysProject](API-EphysProject).
