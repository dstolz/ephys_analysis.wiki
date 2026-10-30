`DatasetOutputs` is a `handle` class that tracks one dataset's processed files — derived signals, threshold-detected spikes, the NWB 2 file, sorted units, the Epsych2 behavior session, the manifest and the artifact cache — wherever the pipeline wrote them, and loads each one only when its property is read. It reads nothing from the recording itself, so a folder of processed files copied to another machine is enough.

Source: [pipeline/@DatasetOutputs/DatasetOutputs.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@DatasetOutputs/DatasetOutputs.m). For the shape of each file see [Output files](Output-Files) and [File formats](File-Formats); for the scripting walkthrough see [Loading outputs](Loading-Outputs).

```matlab
out = ds.outputs();                                                % from an EphysDataset
out = DatasetOutputs("D:\sorted\SUBJ-ID-1255_260908_103949");      % or from a folder alone
S   = out.Extract;
lfp = out.LFP;
u   = out.Units;
beh = out.Behavior;
```

<!-- toc -->
**Contents**

- [Construction](#construction)
- [Discovery](#discovery)
- [Paths in effect, and pinning them](#paths-in-effect-and-pinning-them)
- [Loading](#loading)
  - [Units](#units)
  - [Behavior](#behavior)
- [Example: a batch analysis script](#example-a-batch-analysis-script)
- [Error identifiers](#error-identifiers)
- [Reference](#reference)

<!-- /toc -->

## Construction

```matlab
out = DatasetOutputs(ds)
out = DatasetOutputs(folder)
out = DatasetOutputs(folder, Name="SUBJ-ID-1255_260908_103949", SearchDirs="E:\exports")
out = ds.outputs(SearchDirs=..., Recursive=false, CacheData=true)
out = pipe.outputsFor(d)
out = DatasetOutputs()          % empty; set Name / Folder, then refresh()
```

| Option | Default | Meaning |
| --- | --- | --- |
| `Name` | `ds.Name`, else the folder leaf | file names must start with it |
| `SearchDirs` | none | extra folders to search |
| `Recursive` | `true` | search sub-folders of every root |
| `CacheData` | `false` | keep loaded data in memory; `clearCache()` frees it |
| `AutoRefresh` | `true` | scan on construction |

A source that is neither an `EphysDataset` nor a folder string errors `DatasetOutputs:Source`; a folder that does not exist errors `DatasetOutputs:NoFolder`; refreshing without a `Name` errors `DatasetOutputs:NoName`.

`EphysPipeline.outputsFor(d)` adds the config's non-empty `Signals.OutputDir`, `Spikes.OutputDir` and `Export.OutputDir` to `SearchDirs`, so files a config wrote into shared folders are found too. `d` may be an `EphysDataset` or an index into `Project.Datasets`. Further `Name=Value` options go through to `DatasetOutputs` — and because they are appended, passing your own `SearchDirs=` **replaces** the config's folders rather than adding to them.

## Discovery

`refresh()` scans the roots, clearing any cached data first. The roots are `ds.outputFolder()` and `ds.Folder` for a dataset, or the given folder, plus `SearchDirs`; trailing separators are stripped, non-existent folders are dropped, and duplicates are removed case-insensitively. `Roots` shows the result.

In each root it lists every `*.mat` whose name is `Name` alone or `Name` followed by `_`, `-`, `.` or a space (case-insensitively), and classifies each by **the variables it holds**, not by its suffix — so configured `Suffix` values and non-default file names are found. A `*.nwb` named the same way counts only when the exporter's own record in it names the exporter. Every file whose name starts with `~` is skipped, which is how in-progress atomic writes (`~<name>.partial.mat`) stay invisible. `<Name>_manifest.json` and `<Name>_artifacts.json` are matched by name.

| Kind | Recognized by | Provenance | Written by |
| --- | --- | --- | --- |
| `spikes` | `detected` + `conversion` | `conversion` | `spikesToMat` (threshold detections only) |
| `extract` | `Y` + `info` | `conversion`, when present | `toMat` (the Signals step) |
| `behavior` | `behavior` + `conversion` | `conversion` | `behaviorToMat` |
| `nwb` | a `.nwb` whose `/general/notes` (JSON, read with `h5read`) has `tool` `"EphysDataset.exportNWB"` | the notes | `exportNWB` |
| `manifest` | the file `<Name>_manifest.json` | — | `writeManifest` |
| `artifacts` | the file `<Name>_artifacts.json` | — | the pipeline's artifact cache |

A file whose provenance has a non-empty `dataset` field naming a different dataset is skipped, which is what separates `SUBJ-ID-1255_260908_103949` from `SUBJ-ID-1255_260908_103949_b` in a shared folder. Built from a dataset, a file whose provenance `sourceFolder` is another recording's is skipped too (`EphysDataset.isOwnSource`: the dataset's `Folder`, or a folder ending with its `DatasetKey`, so the outputs of a project moved to another drive still count), so of two recordings with the same name (`mouse1/rec`, `mouse2/rec`) neither picks up the other's files. The skipped files are listed in `Foreign`. A file whose variables cannot be listed warns `DatasetOutputs:Unreadable` and is left out.

Everything kept is listed in `Candidates` (`Kind`, `File`, `Signal`, `Modified`, `Bytes`), de-duplicated by path and sorted newest first. When a kind has several files, the newest wins. `Signal` is `LFP`, `MUA`, `SPIKE` or `AUX` for a per-type extract file, and `""` for a combined one.

Two paths are resolved only when they are read, because they may not be files under the roots at all:

- **`SortingDir`** — the dataset's `sortingResultsDir()` when it holds `params.py` or the dataset has a hand-picked `SortingDir` (source `dataset`), else the manifest's `sorting.results_dir` when that holds `params.py` or is recorded as `"manual"` (`manifest`), else the first root under which `EphysDataset.resolvePhyDir` finds a `params.py` (`discovered`). A hand-picked folder stays the path in effect even while it is not there, so a discovered sort never replaces it; reading `Units` then raises `DatasetOutputs:Missing` (`not found at <path>`).
- **`BehaviorFile`** — the newest discovered `<Name>_behavior.mat` (`discovered`), else the dataset's `BehaviorFile` (`dataset`), else the manifest's `behavior.file` (`manifest`). Both kinds of file load into the same struct.

`ManifestFile` is the dataset's own `<Folder>/<Name>_manifest.json` when it exists (`dataset`), else the newest one discovered.

The scan is a snapshot: call `refresh()` after writing new outputs. Reading any path before the first scan triggers one automatically.

## Paths in effect, and pinning them

| Property | Kind | Holds |
| --- | --- | --- |
| `ExtractFiles` | `extract` | the newest file per signal type plus the newest combined file, newest first |
| `SpikesFile` | `spikes` | one file |
| `NWBFile` | `nwb` | one file (`<Name>.nwb`) |
| `SortingDir` | `sorting` | a phy results folder |
| `BehaviorFile` | `behavior` | one file |
| `ManifestFile` | `manifest` | one file |
| `ArtifactsFile` | `artifacts` | one file |

Reading a path property returns the path in effect. **Assigning** one pins it and clears the cache; assigning `""` returns that kind to discovery. Only `ExtractFiles` accepts more than one path — anything else errors `DatasetOutputs:Pin`, naming the property.

```matlab
out.SpikesFile = "E:\shared\SUBJ-ID-1255_260908_103949_spk.mat";
out.SortingDir = "E:\curated\SUBJ-ID-1255_260908_103949";
out.ExtractFiles  = ["D:\a\SUBJ-ID-1255_260908_103949_LFP.mat" ...
                     "D:\b\SUBJ-ID-1255_260908_103949_MUA.mat"];
out.pathSource("spikes")   % "manual" | "discovered" | "dataset" | "manifest" | ""
```

## Loading

| Property | Returns |
| --- | --- |
| `Extract` | every `ExtractFiles` file merged into one `toMat`-shaped struct; where two files hold the same signal, the newer wins |
| `LFP`, `MUA`, `SPIKE`, `AUX` | the `toMat`-shaped struct of the newest file holding that signal, with `Y` and `info` reduced to it |
| `Spikes` | the file's variables as a struct |
| `NWB` | `file` and `notes` (the decoded JSON the exporter records: `dataset`, `sources`, `provenance`, ...); read the data itself with pynwb, MatNWB or `h5read` |
| `Units` | the sorted units (below) |
| `Behavior` | the behavior struct (below) |
| `Manifest`, `Artifacts` | the decoded JSON |

Each read loads from disk again unless `CacheData` is on. A kind with no file raises `DatasetOutputs:Missing`, whose message lists the roots searched (or, for a path in effect with nothing there, `not found at <path>`) and the property to set instead. Asking a single-signal property for a signal the extract does not hold raises `DatasetOutputs:SignalMissing`.

| Method | Does |
| --- | --- |
| `has(kind)` | true when the file exists — or, for `"sorting"`, when `params.py` exists under the resolved folder |
| `load(kind, vars...)` | loads only the listed variables, e.g. `out.load("extract", "info", "events")`; without `vars` it is the same as reading the property |
| `readUnits(Name=Value)` | `Units` with reader options (`Groups`, `IncludeNoise`, `Templates`, …) |
| `[W, info] = readWaveforms(unitId, MaxSpikes=)` | at most `MaxSpikes` (100) of a sorted unit's spikes, picked at random (the same ones each time), on its peak channel, cut from the sorted `.bin` by `EphysDataset.readPhyWaveforms` (`W` is `[nt x nSpikes]`); kept with `CacheData`. Its errors pass through (`EphysDataset:readPhyWaveforms:NoDataFile` when the `.bin` is not there); `DatasetOutputs:NoUnit` for an unknown id |
| `signalFile(type)` | the extract file holding a signal, `""` when none; a combined file's `info` is loaded once per path, size and modification time |
| `inventory()` | one row per kind |
| `refresh()`, `clearCache()` | re-scan; free cached data |

`kind` is one of `Kinds` (`extract`, `spikes`, `nwb`, `sorting`, `behavior`, `manifest`, `artifacts`) or one of `SignalTypes` (`LFP`, `MUA`, `SPIKE`, `AUX`); anything else errors `DatasetOutputs:Kind`. `inventory()` returns `Kind`, `Property`, `Path` (several joined with `"; "`), `Source`, `Exists`, `Bytes`, `Modified` and `NumCandidates`; `Bytes` and `Modified` stay `NaN` / `NaT` for `sorting`, which is a folder.

Displaying the object shows the paths only. It never loads data.

### Units

`Units` and `readUnits` behave differently depending on whether the object was built from a dataset:

| Built from | Reader | Labels | Identity columns |
| --- | --- | --- | --- |
| an `EphysDataset` | `ds.readSortedUnits(ResultsDir=SortingDir, ...)` | `<class><id>_<subject>_<yyMMdd>T<HHmm>` | filled from the dataset name |
| a folder | `EphysDataset.readPhyUnits(dir, ...)`, with the manifest's `probe.file` when it exists | `<class><id>` | present but empty: `subject` `""`, `recordingStart` `NaT`, `datasetKey` `""` |

With a dataset the name must parse under its `NamePattern`, so `Units` can throw `EphysDataset:unitIdentity:Pattern`, `:NoMatch`, `:Subject` or `:DateTime` before any sorter output is read. That is why example dataset names have to look like `SUBJ-ID-1255_260908_103949` rather than a free-form label.

### Behavior

`Behavior` returns a `<Name>_behavior.mat` file's `behavior` variable when the file has one — the full [`behaviorStruct`](API-EphysDataset) shape, including the `pairing` summary. When the resolved path is the Epsych2 session itself, the session is read directly and the struct has `trials`, `info`, `meta`, `file`, `subject`, `startTime` and `nTrials` but **no** `pairing` field: pairing lives in the written behavior file. See [Behavior and trial pairing](Behavior-and-Trial-Pairing).

## Example: a batch analysis script

```matlab
P = EphysProject("D:\EPHYS\SUBJ-ID-1255");
P.refresh();
for ds = P.Datasets
    out = ds.outputs();
    if ~out.has("extract") || ~out.has("behavior"); continue; end
    S   = out.load("extract", "info", "events");
    beh = out.Behavior;
    % ... S.info, S.events, beh.trials
end
```

## Error identifiers

| Identifier | Raised when |
| --- | --- |
| `DatasetOutputs:Missing` | a kind's file or folder does not exist; the message names the roots and the property to pin |
| `DatasetOutputs:NoFolder` | the constructor's folder does not exist |
| `DatasetOutputs:Source` | the constructor's source is neither an `EphysDataset` nor a folder |
| `DatasetOutputs:NoName` | `refresh()` with `Name` still empty |
| `DatasetOutputs:Pin` | more than one path assigned to a kind that takes one |
| `DatasetOutputs:Kind` | an unknown kind passed to `has`, `load` or `pathSource` |
| `DatasetOutputs:SignalMissing` | `LFP` / `MUA` / `SPIKE` / `AUX` read from an extract that lacks it |
| `DatasetOutputs:NoUnit` | `readWaveforms` with a unit id the sort does not have |
| `DatasetOutputs:Unreadable` | *warning*: a file, its provenance, a combined extract's `info` or the manifest cannot be read |

Reads that fail deeper down keep their own identifiers: `EphysDataset:unitIdentity:*` and `EphysDataset:readPhyUnits:*` from unit reading, `EphysDataset:readPhyWaveforms:*` from waveforms, `readEpsychSession:*` from an unreadable Epsych2 session.

Tested by [`test_DatasetOutputs.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_DatasetOutputs.m).

## Reference

**Kind:** handle class (inherits `handle`, `matlab.mixin.CustomDisplay`) &nbsp;·&nbsp; **Source:** [pipeline/@DatasetOutputs/DatasetOutputs.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@DatasetOutputs/DatasetOutputs.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Name` | `(1,1) string` = `""` |  | dataset name; files must start with it |
| `Folder` | `(1,1) string` = `""` |  | search root when not built from a dataset |
| `SearchDirs` | `(1,:) string` = `string.empty(1,0)` |  | extra folders to search |
| `Recursive` | `(1,1) logical` = `true` |  | search sub-folders of every root |
| `CacheData` | `(1,1) logical` = `false` |  | keep loaded data in memory |
| `Dataset` | = `[]` | SetAccess=protected | the EphysDataset, when built from one |
| `Candidates` | `table` = `DatasetOutputs.emptyCandidates()` | SetAccess=protected | every file found |
| `Foreign` | `(:,1) string` = `strings(0, 1)` | SetAccess=protected | files named like this dataset's whose provenance names another |
| `LastRefreshed` | `datetime` = `NaT` | SetAccess=protected |  |
| `ExtractFiles` |  | Dependent | derived-signal .mat file(s), newest first |
| `SpikesFile` |  | Dependent | spikesToMat output |
| `NWBFile` |  | Dependent | exportNWB output (&lt;Name&gt;.nwb) |
| `SortingDir` |  | Dependent | Kilosort4 / phy results folder |
| `BehaviorFile` |  | Dependent | &lt;Name&gt;_behavior.mat, else the Epsych2 session .mat |
| `ManifestFile` |  | Dependent | &lt;Name&gt;_manifest.json |
| `ArtifactsFile` |  | Dependent | &lt;Name&gt;_artifacts.json |
| `Extract` |  | Dependent, SetAccess=private | Data, loaded from the files above each time it is read. |
| `LFP` |  | Dependent, SetAccess=private |  |
| `MUA` |  | Dependent, SetAccess=private |  |
| `SPIKE` |  | Dependent, SetAccess=private |  |
| `AUX` |  | Dependent, SetAccess=private |  |
| `Spikes` |  | Dependent, SetAccess=private |  |
| `Units` |  | Dependent, SetAccess=private |  |
| `NWB` |  | Dependent, SetAccess=private |  |
| `Behavior` |  | Dependent, SetAccess=private |  |
| `Manifest` |  | Dependent, SetAccess=private |  |
| `Artifacts` |  | Dependent, SetAccess=private |  |
| `Roots` |  | Dependent, SetAccess=private | folders searched by refresh() |
| `Kinds` | = `["extract" "spikes" "nwb" "sorting" "behavior" "manifest" "artifacts"]` | Constant |  |
| `SignalTypes` | = `["LFP" "MUA" "SPIKE" "AUX"]` | Constant |  |
| `PathProps` | = `["ExtractFiles" "SpikesFile" "NWBFile" "SortingDir" "BehaviorFile" "ManifestFile" "ArtifactsFile"]` | Constant, Access=private |  |
| `Pinned` | = `struct('extract', string.empty(1,0), 'spikes', string.empty(1,0), 'nwb', string.empty(1,0), 'sorting', string.empty(1,0) …` | Access=private |  |
| `Cache` | = `[]` | Access=private |  |
| `InfoSignals` | = `[]` | Access=private | combined extract file -&gt; the signal types its info holds (signalFile) |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = DatasetOutputs(source, opts)`](#datasetoutputsdatasetoutputs) | One dataset's processed files, found once and loaded on demand. |

#### Public methods

| Method | Description |
| --- | --- |
| [`[T, notes] = analysisFiles(obj, opts)`](#datasetoutputsanalysisfiles) | The files EphysAnalysisApp needs to analyze this dataset. |
| [`clearCache(obj)`](#datasetoutputsclearcache) | Drop data kept by CacheData. |
| [`tf = has(obj, kind)`](#datasetoutputshas) | True when the file (or folder) for KIND exists. |
| [`T = inventory(obj)`](#datasetoutputsinventory) | One row per kind: path in effect, its source and state. |
| [`S = load(obj, kind, vars)`](#datasetoutputsload) | Load a kind's data, optionally only some variables. |
| [`src = pathSource(obj, kind)`](#datasetoutputspathsource) | Where KIND's path comes from. |
| [`f = probeFile(obj)`](#datasetoutputsprobefile) | The probe .json this dataset was sorted with ("" when none is there). |
| [`[units, info] = readUnits(obj, varargin)`](#datasetoutputsreadunits) | Sorted units from SortingDir with reader options. |
| [`[W, info] = readWaveforms(obj, unitId, opts)`](#datasetoutputsreadwaveforms) | A sorted unit's spikes on its peak channel, cut from the sorted data. |
| [`refresh(obj)`](#datasetoutputsrefresh) | Re-scan the search roots and clear any cached data. |
| [`f = signalFile(obj, type)`](#datasetoutputssignalfile) | The extract file holding signal TYPE ("" when none). |

#### Static methods

| Method | Description |
| --- | --- |
| [`T = emptyCandidates()`](#datasetoutputsemptycandidates) | Schema of the Candidates table. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `kind = checkKind(kind)` | private, Static |  |
| `f = essentialSortFiles(d)` | private, Static | The files of sorting folder D the unit readers use (not the large feature files). |
| `s = getFooter(obj)` | protected |  |
| `groups = getPropertyGroups(obj)` | protected | Show paths only; data properties load files. |
| `types = infoSignals(obj, file)` | private | Signal types the info of a combined extract FILE holds. |
| `m = manifestStruct(obj)` | private | The decoded manifest, or struct() (never errors). |
| `missing(obj, kind)` | private |  |
| `f = newest(obj, kind)` | private |  |
| `tf = ownsProvenance(obj, p)` | private | False when provenance struct P names another |
| `pin(obj, kind, f)` | private |  |
| `[f, src] = resolve(obj, kind)` | private | Path(s) in effect for KIND and where they came from. |
| `f = sortedDataFile(d)` | private, Static | The binary sorting folder D's params.py names, or "" when it is not there. |

#### Method details

##### DatasetOutputs.DatasetOutputs

```matlab
obj = DatasetOutputs(source, opts)
```

One dataset's processed files, found once and loaded on demand.

Source: [pipeline/@DatasetOutputs/DatasetOutputs.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@DatasetOutputs/DatasetOutputs.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `source` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Name` | `(1,1) string` | `""` |  |
| `SearchDirs` | `(1,:) string` | `string.empty(1,0)` |  |
| `Recursive` | `(1,1) logical` | `true` |  |
| `CacheData` | `(1,1) logical` | `false` |  |
| `AutoRefresh` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  A DatasetOutputs keeps track of every file the pipeline writes for one
  dataset -- derived signals, spikes, the NWB export, sorted units, the
  Epsych2 behavior session, the manifest and the artifact cache --
  wherever they live, and loads each one only when its property is read:

    out = ds.outputs();                  % from an EphysDataset
    out = DatasetOutputs("D:\out\subj1_day1");   % or from a folder alone
    S   = out.Extract;                   % loads <Name>_extract.mat
    lfp = out.LFP;                       % only the file holding LFP
    u   = out.Units;                     % Kilosort4 / phy sorted units

  Nothing is read from the recording itself, so analysis scripts work on
  a machine that only has the processed files.

  Discovery
  ---------
  refresh() lists the *.mat files under the search roots whose names
  start with Name (followed by "_", "-", "." or a space) and classifies
  each one by the variables it holds, not by its suffix, so configured
  Signals/Spikes suffixes and output folders are found too:
    extract    Y + info                     (toMat; the Signals step)
    spikes     detected + conversion (spikesToMat)
    behavior   behavior + conversion         (behaviorToMat)
  and each *.nwb named like the dataset by the JSON in its
  /general/notes:
    nwb        notes.tool EphysDataset.exportNWB  (exportNWB)
  A file whose provenance (conversion struct, an .nwb's notes) names another
  dataset is skipped and listed in Foreign: another dataset name, or -
  built from a dataset - another recording folder (sourceFolder, see
  EphysDataset.isOwnSource), so of two recordings with the same name
  (mouse1/rec, mouse2/rec) neither picks up the other's files.
  <Name>_manifest.json and <Name>_artifacts.json are found by name.
  When several files of one kind exist, the newest wins; every
  candidate is listed in Candidates. A -v7.3 .mat is read for its
  HDF5 root group's names only (whos sizes every variable, ~10 times
  slower over a network share), and what was read from each file is
  kept on this machine (OutputFileIndex, by path, size and
  modification time), so a later refresh opens only new or changed
  files.

  Search roots: the dataset's outputFolder() and Folder (or FOLDER when
  constructed from a folder), plus SearchDirs, recursively unless
  Recursive=false. Sorted units come from the dataset's
  sortingResultsDir(), else the manifest's sorting.results_dir, else the
  standard kilosort4 layouts under the roots; a hand-picked folder (the
  dataset's SortingDir, or "manual" in the manifest) is kept even while
  it is not there, so no other sort is used instead. BehaviorFile is the
  <Name>_behavior.mat file; until one has been written it falls back to
  the associated Epsych2 session (the dataset's BehaviorFile, else the
  manifest's behavior.file), which loads into the same struct.

  Manual paths
  ------------
  The path properties (ExtractFiles, SpikesFile, NWBFile, SortingDir,
  BehaviorFile, ManifestFile, ArtifactsFile)
  always return the path in effect. Assigning one pins it; assigning ""
  returns it to discovery. pathSource(kind) says which applies.

    out.SpikesFile = "E:\shared\subj1_day1_spk.mat";
    out.SortingDir = "E:\curated\subj1_day1";

  Loading
  -------
    Extract      all signal files merged into one toMat-shaped struct
                 (Y, info, events, behavior, conversion); newer files win
    LFP, MUA, SPIKE, AUX   the toMat-shaped struct of the file holding
                 that signal, with Y / info trimmed to it
    Spikes       the file's variables as a struct
    NWB         file and notes (the decoded JSON the exporter records:
                 dataset, sources, provenance); read the data itself
                 with pynwb or MatNWB (see EphysDataset.exportNWB)
    Units        readSortedUnits (with a dataset) / readPhyUnits defaults
    Behavior     trials, info, meta, file, subject, startTime, nTrials
                 (the EphysDataset.behaviorStruct shape), from
                 <Name>_behavior.mat or the Epsych2 session itself
    Manifest, Artifacts   the decoded JSON
  Reading a property whose file is missing raises DatasetOutputs:Missing;
  has(kind) checks first. load(kind, vars...) loads selected variables
  only, readUnits(Name=Value) forwards unit-reading options, and
  readWaveforms(unitId) cuts a sorted unit's spikes from the sorted data.
  Set CacheData=true to keep loaded data in memory (clearCache frees it).

  See also EphysDataset.outputs, EphysPipeline.outputsFor, DatasetTracker,
  EphysDataset.toMat, EphysDataset.spikesToMat, EphysDataset.behaviorToMat,
  EphysDataset.exportNWB.

Constructor:
  Track the processed files of a dataset or a folder.
    out = DatasetOutputs(ds)        an EphysDataset
    out = DatasetOutputs(folder)    a folder holding the outputs
    out = DatasetOutputs()          empty; set Name/Folder, then refresh
    Options: Name (default ds.Name, or the folder's name: the
    dataset <name> of a version folder <name>_v<n> holding its
    outputs, see EphysProject.outputFolderName), SearchDirs,
    Recursive, CacheData, AutoRefresh (default true).
```

</details>

##### DatasetOutputs.analysisFiles

```matlab
[T, notes] = analysisFiles(obj, opts)
```

The files EphysAnalysisApp needs to analyze this dataset.

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Signals` | `(1,:) string` | `["LFP" "MUA" "AUX"]` |  |
| `Spikes` | `(1,1) logical` | `true` |  |
| `Sorting` | `(1,1) string` | `"essential"` | `mustBeMember(opts.Sorting, ["essential" "all" "none"])` |
| `SortedData` | `(1,1) logical` | `false` |  |
| `Probe` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  [T, NOTES] = out.analysisFiles(Signals=, Spikes=, Sorting=,
  SortedData=, Probe=) lists what the analysis reads, so a
  copy of just these files (into <folder>/<dataset key>) runs
  it on another machine. T has one row per file or folder:
  Kind ("manifest", "behavior", "favorites", "notes", "extract", "spikes",
  "sorting", "sorted data", "probe"), Path, Base (the folder the file's
  place in the copy is counted from: its path below it is kept;
  "" keeps the name only) and Bytes. NOTES says in words what
  is missing (no behavior file, no sorted units, ...).

    Signals     ["LFP" "MUA" "AUX"]  the extract files holding these
                signals; the smallest extract file is always
                there (the digital events live in it)
    Spikes      true      the detected spikes, <Name>_spikes.mat
    Sorting     "essential" (default): the sorting folder's files
                the readers use (spike times, clusters,
                templates, channel files, params.py,
                settings.json, the cluster_*.tsv tables),
                without the large feature files; "all": the whole
                folder; "none"
    SortedData  false     the sorted binary params.py names (large;
                the unit waveforms are cut from it, else the
                templates are drawn)
    Probe       true      the probe .json (probeFile)

  The manifest, <Name>_behavior.mat and, when it exists,
  <Name>_favorites.json (Kind "favorites") and <Name>_notes.json
  (Kind "notes") are always there.
```

</details>

##### DatasetOutputs.clearCache

```matlab
clearCache(obj)
```

Drop data kept by CacheData.

##### DatasetOutputs.emptyCandidates

```matlab
T = emptyCandidates()
```

Schema of the Candidates table.

##### DatasetOutputs.has

```matlab
tf = has(obj, kind)
```

True when the file (or folder) for KIND exists.

<details><summary>Help text</summary>

```text
  KIND: "extract" | "spikes" | "nwb" | "sorting" | "behavior" |
  "manifest" | "artifacts" | "LFP" | "MUA" | "SPIKE" | "AUX".
```

</details>

##### DatasetOutputs.inventory

```matlab
T = inventory(obj)
```

One row per kind: path in effect, its source and state.

##### DatasetOutputs.load

```matlab
S = load(obj, kind, vars)
```

Load a kind's data, optionally only some variables.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `kind` | `(1,1) string` | *(required)* |  |

| Repeating argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `vars` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  S = out.load("extract", "info", "events") reads just those
  variables. Without VARS it is the same as reading the property
  (out.load("LFP") == out.LFP).
```

</details>

##### DatasetOutputs.pathSource

```matlab
src = pathSource(obj, kind)
```

Where KIND's path comes from.

<details><summary>Help text</summary>

```text
  "manual" (pinned), "discovered" (refresh), "dataset" (the
  EphysDataset's association), "manifest", or "" (none).
```

</details>

##### DatasetOutputs.probeFile

```matlab
f = probeFile(obj)
```

The probe .json this dataset was sorted with ("" when none is there).

<details><summary>Help text</summary>

```text
  The manifest's probe.file, the path on the machine that wrote
  it; when no file is there (the outputs were copied to another
  machine) a file of the same name in the dataset's folder
  (analysisFiles copies it there).
```

</details>

##### DatasetOutputs.readUnits

```matlab
[units, info] = readUnits(obj, varargin)
```

Sorted units from SortingDir with reader options.

<details><summary>Help text</summary>

```text
  [UNITS, INFO] = out.readUnits(Groups=["good" "mua"], ...) takes
  the options of EphysDataset.readSortedUnits (with a dataset) or
  EphysDataset.readPhyUnits (without one).
```

</details>

##### DatasetOutputs.readWaveforms

```matlab
[W, info] = readWaveforms(obj, unitId, opts)
```

A sorted unit's spikes on its peak channel, cut from the sorted data.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `unitId` | `(1,1) double` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `MaxSpikes` | `(1,1) double` | `100` | `mustBePositive` |

<details><summary>Help text</summary>

```text
  [W, INFO] = out.readWaveforms(UNITID, MaxSpikes=N) reads at most N
  of the spikes of the sorted unit with cluster id UNITID (picked at
  random, the same ones each time; default 100) on its peak channel
  (units.ksChannel), with EphysDataset.readPhyWaveforms from the data
  the sort read: W is [nt x nSpikes] in INFO.units, INFO as
  readPhyWaveforms returns it. With CacheData they are kept, so a
  redraw does not read them again. readPhyWaveforms' errors pass
  through (EphysDataset:readPhyWaveforms:NoDataFile when the sorted
  .bin is not there); DatasetOutputs:NoUnit when the sort has no
  such unit.
```

</details>

##### DatasetOutputs.refresh

```matlab
refresh(obj)
```

Re-scan the search roots and clear any cached data.

##### DatasetOutputs.signalFile

```matlab
f = signalFile(obj, type)
```

The extract file holding signal TYPE ("" when none).

<details><summary>Help text</summary>

```text
  Per-type files (<...>_LFP.mat) and combined files are searched
  newest first; a combined file is checked by loading its info,
  once (until the file changes or refresh()).
```

</details>
