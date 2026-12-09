`DatasetFavorites` holds a dataset's stars: a plain on / off mark on the dataset, on a channel or on a sorted unit. They are kept in `<Name>_favorites.json` beside the dataset's outputs, so they travel with the data, and every change is written at once. The analysis app sets them (its ★ column and the ☆ toggles beside the Dataset and Observation lists) and lists them (**Favorites**); a script reads and sets them here. A figure's **Starred only** (`observe.starred`) draws the starred observations alone, `unitSummary`, `populationAnalysis` and `sessionTable` carry a `starred` column built from them, and the reports mark the starred datasets, channels and units. A unit's star is recorded with its sort, so a new sort shows none. See [Favorites (stars)](Analysis-Scripting#favorites-stars).

```matlab
fav = DatasetFavorites(src);           % src: a loadAnalysisSource struct, a DatasetOutputs or an output folder
fav.star("unit", [12 40]);             % written at once, on the sort in use
fav.isStarred("unit", 12:14)           % one logical per unit
T = fav.list()                         % level, id, label: everything starred
```

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [analysis/DatasetFavorites.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/DatasetFavorites.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Public methods](#public-methods)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [DatasetFavorites.DatasetFavorites](#datasetfavoritesdatasetfavorites)
  - [DatasetFavorites.fileFor](#datasetfavoritesfilefor)
  - [DatasetFavorites.isStarred](#datasetfavoritesisstarred)
  - [DatasetFavorites.list](#datasetfavoriteslist)
  - [DatasetFavorites.observationStarred](#datasetfavoritesobservationstarred)
  - [DatasetFavorites.reload](#datasetfavoritesreload)
  - [DatasetFavorites.save](#datasetfavoritessave)
  - [DatasetFavorites.star](#datasetfavoritesstar)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Name` | `(1,1) string` = `""` | SetAccess=private |  |
| `Folder` | `(1,1) string` = `""` | SetAccess=private |  |
| `Dataset` | `(1,1) logical` = `false` | SetAccess=private |  |
| `Channels` | `(1,:) double` = `zeros(1, 0)` | SetAccess=private |  |
| `Units` | `struct` = `struct('sort', {}, 'spikeTimesBytes', {}, 'ids', {})` | SetAccess=private |  |
| `Updated` | `(1,1) datetime` = `NaT` | SetAccess=private |  |
| `Problem` | `(1,1) string` = `""` | SetAccess=private |  |
| `File` |  | Dependent |  |
| `Sort` |  | Dependent |  |
| `UnitIds` |  | Dependent |  |
| `Schema` | = `"ephys-favorites/1"` | Constant |  |
| `Levels` | = `["dataset" "channel" "unit"]` | Constant |  |
| `Outputs` | = `[]` | Access=private | the DatasetOutputs: its sort, found when first asked (sortInUse); [] for a folder until then |
| `SortCache` | = `[]` | Access=private | the sort in use, once found |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = DatasetFavorites(target, opts)`](#datasetfavoritesdatasetfavorites) | A dataset's stars (the dataset, its channels, its sorted units), kept beside its outputs. |

#### Public methods

| Method | Description |
| --- | --- |
| [`tf = isStarred(obj, level, ids)`](#datasetfavoritesisstarred) | Whether each of IDS is starred at LEVEL (LEVEL "dataset": the dataset, IDS ignored). |
| [`T = list(obj)`](#datasetfavoriteslist) | What is starred: level, id, label; the dataset, its channels, then the sort in use's units. |
| [`tf = observationStarred(obj, T, data)`](#datasetfavoritesobservationstarred) | Whether each row of T (figureObservations) is starred, for a figure observing DATA. |
| [`reload(obj)`](#datasetfavoritesreload) | Read the file again (no file: no star; a bad one: no star, Problem says why). |
| [`save(obj)`](#datasetfavoritessave) | Write the file (atomically: writeJsonFile); delete it when nothing is starred. |
| [`star(obj, level, ids, tf)`](#datasetfavoritesstar) | Star (TF true) or unstar IDS at LEVEL and write the file at once; nothing changes when it cannot be written. |

#### Static methods

| Method | Description |
| --- | --- |
| [`f = fileFor(folder, name)`](#datasetfavoritesfilefor) | The favorites file of dataset NAME in its output folder FOLDER. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `U = noUnits()` | private, Static |  |
| `s = sortInUse(obj)` | private | The sort the dataset uses now (sortIdentity: its phy folder and spike_times.npy's size), looked up once. |
| `k = sortRow(obj)` | private | The row of Units recorded on the sort in use (0: none). |

#### Method details

##### DatasetFavorites.DatasetFavorites

```matlab
obj = DatasetFavorites(target, opts)
```

A dataset's stars (the dataset, its channels, its sorted units), kept beside its outputs.

Source: [analysis/DatasetFavorites.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/DatasetFavorites.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `target` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Name` | `(1,1) string` | `""` | the dataset name (default: the DatasetOutputs' Name; a folder's: EphysProject.outputFolderName) |

<details><summary>Help text</summary>

```text
  FAV = DatasetFavorites(TARGET) reads the stars of one dataset from
  <Name>_favorites.json in its output folder, the folder its
  <Name>_*.mat outputs are in, so the stars travel with the data: to
  the lab's share, another PC, another user. TARGET is a DatasetOutputs,
  a loadAnalysisSource struct (its outputs and folder) or an output
  folder (Name= its dataset name, default EphysProject.outputFolderName;
  the folder is searched, DatasetOutputs(folder), only when the sort of
  its units is first needed). No file is no star. A file
  that cannot be read is no star either, with the reason in Problem;
  star then refuses to write over it.

  A star is on or off, at three levels:
    "dataset"  the dataset itself
    "channel"  recording channels, 1-based (figureObservations'
               channel column, selectChannels' recordingChannel). A
               detection channel (the "detected" spikes) is starred as
               its channel, so a channel's star shows on its LFP, MUA
               and SPIKE columns and on its detections alike
    "unit"     sorted units by cluster id, recorded with the sort they
               were starred on: its folder (relative to the output
               folder when inside it, else the full path) and the size
               of its spike_times.npy. Only the stars of the sort in use
               count (UnitIds). A new sort, in another folder or over
               the old one (other spike times), leaves the old stars in
               the file on none of its units, so a star never moves to
               another unit. Curating in phy keeps spike_times.npy: the
               units it leaves alone keep their stars, merged or split
               units get new ids and no star

    fav = DatasetFavorites("D:\out\subj1_day1");
    fav.star("unit", [12 40]);         % written at once
    fav.isStarred("unit", [12 13])     % [true false]
    fav.star("dataset", [], false);    % unstar
    T = fav.list()                     % what is starred

  Properties (read-only)
    Name      the dataset name (the file's prefix)
    Folder    its output folder (where the file is)
    File      Folder/<Name>_favorites.json
    Dataset   the dataset is starred
    Channels  the starred channels, ascending
    UnitIds   the starred units of the sort in use, ascending
    Units     every sort's starred units: struct array of sort (its
              folder), spikeTimesBytes and ids
    Sort      the sort in use: struct(sort, spikeTimesBytes); sort ""
              without one (no unit can be starred then)
    Updated   when the file was last written (NaT: never)
    Problem   why the file could not be read ("" when it was, or there
              is none)

  Methods
    tf = isStarred(LEVEL, IDS)   one logical per id (LEVEL "dataset":
                                 IDS is ignored, one logical)
    tf = observationStarred(T, DATA)
                                 one logical per row of T, a
                                 figureObservations table of the
                                 figure observing DATA (its
                                 observe.data): a sorted unit by its
                                 id on the sort in use, a detection
                                 channel (DATA "detected") and a
                                 channel by their recording channel,
                                 the dataset by its own star; a row
                                 of another kind ("": none) is not
    star(LEVEL, IDS, TF)         star (TF true, the default) or unstar
                                 IDS and write the file at once. When it
                                 cannot be written (a read-only share,
                                 a folder not there) nothing changes and
                                 DatasetFavorites:CannotWrite says why;
                                 DatasetFavorites:NoSort for a unit
                                 without a sort, DatasetFavorites:Unreadable
                                 over a file that could not be read
    T = list()                   what is starred, one row each: level,
                                 id (NaN for the dataset), label
                                 ("dataset", "channel 5", "unit 12");
                                 the dataset, its channels, then the
                                 units of the sort in use
    save()                       write the file (deleted when nothing,
                                 of any sort, is starred)
    reload()                     read the file again
  Static
    file = DatasetFavorites.fileFor(FOLDER, NAME)

  The file's shape: documentation/file-formats.md, "Favorites".

  See also EphysFigGenApp, loadAnalysisSource, DatasetOutputs,
  figureObservations, unitSummary.

Constructor:
  Read the stars of TARGET (DatasetOutputs, loadAnalysisSource struct or output folder).
```

</details>

##### DatasetFavorites.fileFor

```matlab
f = fileFor(folder, name)
```

The favorites file of dataset NAME in its output folder FOLDER.

##### DatasetFavorites.isStarred

```matlab
tf = isStarred(obj, level, ids)
```

Whether each of IDS is starred at LEVEL (LEVEL "dataset": the dataset, IDS ignored).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `level` | `(1,1) string` | *(required)* |  |
| `ids` | `double` | `[]` |  |

##### DatasetFavorites.list

```matlab
T = list(obj)
```

What is starred: level, id, label; the dataset, its channels, then the sort in use's units.

##### DatasetFavorites.observationStarred

```matlab
tf = observationStarred(obj, T, data)
```

Whether each row of T (figureObservations) is starred, for a figure observing DATA.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `T` | `table` | *(required)* |  |
| `data` | `(1,1) string` | *(required)* |  |

##### DatasetFavorites.reload

```matlab
reload(obj)
```

Read the file again (no file: no star; a bad one: no star, Problem says why).

##### DatasetFavorites.save

```matlab
save(obj)
```

Write the file (atomically: writeJsonFile); delete it when nothing is starred.

##### DatasetFavorites.star

```matlab
star(obj, level, ids, tf)
```

Star (TF true) or unstar IDS at LEVEL and write the file at once; nothing changes when it cannot be written.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `level` | `(1,1) string` | *(required)* |  |
| `ids` | `double` | `[]` |  |
| `tf` | `(1,1) logical` | `true` |  |
