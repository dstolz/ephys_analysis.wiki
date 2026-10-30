`DatasetNotes` holds free-text notes on a dataset, on a channel or on a sorted unit. They are kept in `<Name>_notes.json` beside the dataset's outputs and its stars (`DatasetFavorites`), on the same levels and ids, and every change is written at once. The analysis app writes them in its notepad and searches them; a script reads and sets them here. Notes are not in the exports or reports. See [Notes](Analysis-Scripting#notes).

```matlab
notes = DatasetNotes(src);                     % src: a loadAnalysisSource struct, a DatasetOutputs or an output folder
notes.setNote("unit", 12, "bursty; drifts");   % written at once; "" removes the note
[txt, when] = notes.note("unit", 12)           % "" and NaT when there is none
T = notes.list()                               % level, id, label, text, updated, current
```

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [analysis/DatasetNotes.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/DatasetNotes.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Public methods](#public-methods)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [DatasetNotes.DatasetNotes](#datasetnotesdatasetnotes)
  - [DatasetNotes.fileFor](#datasetnotesfilefor)
  - [DatasetNotes.hasNote](#datasetnoteshasnote)
  - [DatasetNotes.list](#datasetnoteslist)
  - [DatasetNotes.note](#datasetnotesnote)
  - [DatasetNotes.reload](#datasetnotesreload)
  - [DatasetNotes.save](#datasetnotessave)
  - [DatasetNotes.setNote](#datasetnotessetnote)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Name` | `(1,1) string` = `""` | SetAccess=private |  |
| `Folder` | `(1,1) string` = `""` | SetAccess=private |  |
| `Notes` | `struct` = `struct('level', {}, 'id', {}, 'sort', {}, 'spikeTimesBytes', {}, 'text', {}, 'updated', {})` | SetAccess=private |  |
| `Updated` | `(1,1) datetime` = `NaT` | SetAccess=private |  |
| `Problem` | `(1,1) string` = `""` | SetAccess=private |  |
| `File` |  | Dependent |  |
| `Sort` |  | Dependent |  |
| `Schema` | = `"ephys-notes/1"` | Constant |  |
| `Levels` | = `["dataset" "channel" "unit"]` | Constant |  |
| `Outputs` | = `[]` | Access=private | the DatasetOutputs: its sort, found when first asked (sortInUse); [] for a folder until then |
| `SortCache` | = `[]` | Access=private | the sort in use, once found |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = DatasetNotes(target, opts)`](#datasetnotesdatasetnotes) | A dataset's notes (on the dataset, its channels, its sorted units), kept beside its outputs. |

#### Public methods

| Method | Description |
| --- | --- |
| [`tf = hasNote(obj, level, ids)`](#datasetnoteshasnote) | Whether each of IDS has a note at LEVEL (LEVEL "dataset": the dataset, IDS ignored). |
| [`T = list(obj, opts)`](#datasetnoteslist) | Every note: level, id, label, text, updated, current; the dataset, its channels, then its units (AllSorts=true: of every sort). |
| [`[txt, updated] = note(obj, level, id)`](#datasetnotesnote) | The note on ID at LEVEL and when it was written ("" and NaT when none; LEVEL "dataset": the dataset's, ID ignored). |
| [`reload(obj)`](#datasetnotesreload) | Read the file again (no file: no note; a bad one: no note, Problem says why). |
| [`save(obj)`](#datasetnotessave) | Write the file (atomically: writeJsonFile); delete it when it holds no note. |
| [`setNote(obj, level, id, text)`](#datasetnotessetnote) | TEXT becomes the note on ID at LEVEL, written at once (blank TEXT: no note); nothing changes when it cannot be written. |

#### Static methods

| Method | Description |
| --- | --- |
| [`f = fileFor(folder, name)`](#datasetnotesfilefor) | The notes file of dataset NAME in its output folder FOLDER. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `N = noNotes()` | private, Static |  |
| `tf = rowsOf(obj, level, id, opts)` | private | Which notes (of ROWS, default all) are on ID at LEVEL (AnyId: any id); a unit's only on the sort in use. |
| `s = sortInUse(obj)` | private | The sort the dataset uses now (sortIdentity, as a star's), looked up once. |

#### Method details

##### DatasetNotes.DatasetNotes

```matlab
obj = DatasetNotes(target, opts)
```

A dataset's notes (on the dataset, its channels, its sorted units), kept beside its outputs.

Source: [analysis/DatasetNotes.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/DatasetNotes.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `target` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Name` | `(1,1) string` | `""` | the dataset name (default: the DatasetOutputs' Name; a folder's: EphysProject.outputFolderName) |

<details><summary>Help text</summary>

```text
  NOTES = DatasetNotes(TARGET) reads the notes of one dataset from
  <Name>_notes.json in its output folder, the folder its <Name>_*.mat
  outputs and its stars (DatasetFavorites) are in, so the notes travel
  with the data. TARGET is a DatasetOutputs, a loadAnalysisSource
  struct (its outputs and folder) or an output folder (Name= its
  dataset name, default EphysProject.outputFolderName; the folder is
  searched, DatasetOutputs(folder), only when the sort of its units is
  first needed). No file is no note. A file that cannot be read is no
  note either, with the reason in Problem; setNote then refuses to
  write over it.

  A note is free text, line breaks kept, on one of a star's levels:
    "dataset"  the dataset itself
    "channel"  a recording channel, 1-based. A detection channel's
               note is its channel's, as its star is
    "unit"     a sorted unit by cluster id, recorded with the sort it
               was written on (sortIdentity: its folder and the size
               of its spike_times.npy, as a star). Only the notes of
               the sort in use are the units' (note, hasNote); a new
               sort leaves the old notes in the file, on none of its
               units, and list(AllSorts=true) still shows them
  Each note keeps when it was last written. These notes are not phy's:
  the "notes" label of cluster_notes.tsv (the pipeline app's Review
  tab, EphysDataset.writeUnitNotes) is another file.

    n = DatasetNotes("D:\out\subj1_day1");
    n.setNote("unit", 12, "bursty; drifts after 40 min");   % written at once
    n.note("unit", 12)                 % "bursty; drifts after 40 min"
    n.hasNote("channel", [3 4])        % [false false]
    n.setNote("unit", 12, "");         % no text: no note
    T = n.list()                       % every note

  Properties (read-only)
    Name      the dataset name (the file's prefix)
    Folder    its output folder (where the file is)
    File      Folder/<Name>_notes.json
    Notes     every note in the file: struct array of level, id (NaN
              for the dataset), sort and spikeTimesBytes (a unit's
              sort; "" and NaN for the others), text and updated
    Sort      the sort in use: struct(sort, spikeTimesBytes); sort ""
              without one (no unit can have a note then)
    Updated   when the file was last written (NaT: never)
    Problem   why the file could not be read ("" when it was, or there
              is none)

  Methods
    [txt, when] = note(LEVEL, ID)  the note's text and when it was
                                 written ("" and NaT when none; LEVEL
                                 "dataset": ID is ignored)
    tf = hasNote(LEVEL, IDS)     one logical per id (LEVEL "dataset":
                                 one logical)
    setNote(LEVEL, ID, TEXT)     TEXT (a string, or a text area's lines)
                                 becomes the note, written at once;
                                 blank TEXT removes it, the same text
                                 writes nothing. When it cannot be
                                 written (a read-only share, a folder
                                 not there) nothing changes and
                                 DatasetNotes:CannotWrite says why;
                                 DatasetNotes:NoSort for a unit without
                                 a sort, DatasetNotes:Unreadable over a
                                 file that could not be read
    T = list(AllSorts=false)     one row per note: level, id (NaN for
                                 the dataset), label ("dataset",
                                 "channel 5", "unit 12"), text, updated
                                 and current; the dataset, its channels,
                                 then its units. AllSorts=true adds the
                                 unit notes of other sorts (current
                                 false, labeled "unit 12 (another
                                 sort)")
    save()                       write the file (deleted when it holds
                                 no note, of any sort)
    reload()                     read the file again
  Static
    file = DatasetNotes.fileFor(FOLDER, NAME)

  The file's shape: documentation/file-formats.md, "Notes".

  See also EphysAnalysisApp, NotePad, NoteSearch, DatasetFavorites.

Constructor:
  Read the notes of TARGET (DatasetOutputs, loadAnalysisSource struct or output folder).
```

</details>

##### DatasetNotes.fileFor

```matlab
f = fileFor(folder, name)
```

The notes file of dataset NAME in its output folder FOLDER.

##### DatasetNotes.hasNote

```matlab
tf = hasNote(obj, level, ids)
```

Whether each of IDS has a note at LEVEL (LEVEL "dataset": the dataset, IDS ignored).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `level` | `(1,1) string` | *(required)* |  |
| `ids` | `double` | `[]` |  |

##### DatasetNotes.list

```matlab
T = list(obj, opts)
```

Every note: level, id, label, text, updated, current; the dataset, its channels, then its units (AllSorts=true: of every sort).

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `AllSorts` | `(1,1) logical` | `false` |  |

##### DatasetNotes.note

```matlab
[txt, updated] = note(obj, level, id)
```

The note on ID at LEVEL and when it was written ("" and NaT when none; LEVEL "dataset": the dataset's, ID ignored).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `level` | `(1,1) string` | *(required)* |  |
| `id` | `double` | `NaN` |  |

##### DatasetNotes.reload

```matlab
reload(obj)
```

Read the file again (no file: no note; a bad one: no note, Problem says why).

##### DatasetNotes.save

```matlab
save(obj)
```

Write the file (atomically: writeJsonFile); delete it when it holds no note.

##### DatasetNotes.setNote

```matlab
setNote(obj, level, id, text)
```

TEXT becomes the note on ID at LEVEL, written at once (blank TEXT: no note); nothing changes when it cannot be written.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `level` | `(1,1) string` | *(required)* |  |
| `id` | `double` | *(required)* |  |
| `text` |  | *(required)* |  |
