`DatasetTracker` is a `handle` class that takes a read-only filesystem inventory of one directory: the recordings, probe maps, `.bin` files and Kilosort4 run folders the pipeline produces or consumes. Discovery lists files and decodes JSON; the only recording files it reads are what each reader's `discoverFiles` reads to find a recording's start (at most a header), and no amplifier data is read, so it is cheap enough to run on every GUI refresh. The directory can be a single recording folder or a parent holding many.

Source: [pipeline/@DatasetTracker/DatasetTracker.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@DatasetTracker/DatasetTracker.m).

`DatasetTracker` answers "what exists under this directory" across many recordings. [`DatasetOutputs`](API-DatasetOutputs) answers "give me this dataset's processed data" for one.

<!-- toc -->
**Contents**

- [Construction](#construction)
- [Properties](#properties)
- [What counts as each item](#what-counts-as-each-item)
  - [Recordings](#recordings)
  - [Probe files](#probe-files)
  - [Bin files](#bin-files)
  - [Kilosort4 runs](#kilosort4-runs)
- [Methods](#methods)
- [Static helpers](#static-helpers)
- [Who uses it](#who-uses-it)
- [Example](#example)
- [Error identifiers](#error-identifiers)
- [Reference](#reference)

<!-- /toc -->

## Construction

```matlab
dt = DatasetTracker(folder);                       % scan immediately
dt = DatasetTracker(folder, AutoRefresh=false);    % call dt.refresh() later
dt = DatasetTracker(folder, Recursive=false);      % top level only
dt = DatasetTracker(folder, ReaderOptions=cfg.Acquisition);   % reader options, e.g. Open Ephys mode
dt = DatasetTracker(folder, Name="SUBJ-ID-1255_260908_103949");
dt = DatasetTracker.fromDataset(ds);               % tracks ds.Folder
```

`Name` defaults to the folder leaf. A missing folder errors `DatasetTracker:NoFolder`, from the constructor and from `refresh()`. `DatasetTracker()` with no arguments returns an empty object.

`EphysDataset.tracker()` and `DatasetTracker.fromDataset(ds)` differ when `OutputDir` is set: `ds.tracker()` scans `ds.outputFolder()` (where outputs are written), `fromDataset` scans `ds.Folder` (the recording). `ds.tracker()` also returns an empty tracker, rather than erroring, when the output folder has not been created yet, and passes the dataset's `ReaderOptions`.

## Properties

| Property | Access | Meaning |
| --- | --- | --- |
| `Root`, `Name`, `Recursive` | public | the directory, its display name, whether sub-folders are scanned (default `true`) |
| `ReaderOptions` | public | the reader options (the pipeline config's `Acquisition` section) passed to the reader registry; default `struct()`, every reader's defaults |
| `Recordings`, `ProbeFiles`, `BinFiles`, `KilosortRuns` | read-only | inventory struct arrays |
| `LastRefreshed` | read-only | time of the last successful scan |
| `NumRecordings`, `NumProbeFiles`, `NumBinFiles`, `NumKilosortRuns`, `NumRecordingFiles` | dependent | counts; the last sums `NumFiles` across recordings |

The inventory is a snapshot. Call `dt.refresh()` after new outputs are written. The four `emptyX` statics are the 0×0 templates that define the field schemas.

## What counts as each item

### Recordings

A recording is any folder a registered [acquisition reader](API-Readers) claims (Intan, the universal binary format, Open Ephys sessions, TDT blocks, plus registered readers): `EphysReader.findAllRecordingFolders` finds the candidates and `EphysReader.forFolder` builds the reader for each, both with `ReaderOptions`. With the Open Ephys `"separate"` mode a session with several recordings is listed as one folder per recording. Folders whose reader reports `NumFiles == 0` are dropped. This is the single definition of "a recording" shared with `EphysProject.discover`, so the project, the tracker and the GUI always agree.

| Field | Meaning |
| --- | --- |
| `Name` | the reader's `Name` |
| `Folder` | full path |
| `Files` | the reader's `Files` |
| `NumFiles` | the reader's `NumFiles` |
| `Format` | the reader's `RecordingFormat`: `traditional` \| `one-file-per-signal` \| `one-file-per-channel` \| `binary` \| `openephys-binary` \| `openephys-legacy` \| `openephys-nwb` \| `tdt` |
| `Reader` | the reader's `Kind`: `"intan"`, `"binary"`, `"openephys"` or `"tdt"` |
| `AcqDate` | the reader's `AcqDate` |
| `Bytes` | total bytes of the names in `Files` |
| `IsRoot` | the folder is the tracker root |

Per-format details matter when reading `Bytes` and `NumFiles`:

- Intan split layouts list only `info.rhd`, with `NumFiles = 1`, so `Bytes` does **not** include the `.dat` files that hold the data. `AcqDate` is the start RHX puts in the file or folder name, else one worked back from a modification time.
- A binary recording lists `recording.json`, its data file and the `dig_in_file` when the descriptor names one, but still has `NumFiles = 1`; `Bytes` covers them all, and `AcqDate` comes from the descriptor's `acq_date` (falling back to the data file's timestamp).
- An Open Ephys recording lists the data files of its recordings (relative to the folder), but `NumFiles` is the number of recordings it joins, not the number of files; `AcqDate` is the first recording's start.
- A TDT block lists its `.tsq`, `.tev`, `.Tbk` and `.sev` files with `NumFiles = 1`; `AcqDate` is the block start from the TSQ.

### Probe files

Every `*.json` under the root is decoded once and classified; only those classified `"probe"` are kept.

| Field | Meaning |
| --- | --- |
| `Name`, `Path` | file |
| `NumChannels` | `n_chan`, but never fewer than `numel(chanMap)` |
| `NumShanks` | `numel(unique(kcoords))`, `NaN` without `kcoords` |
| `DepthUm` | `max(yc) − min(yc)` |
| `Notes` | the optional `notes` field |
| `Problems` | why Kilosort4 could not read the probe (`probeMapProblems`, joined with `"; "`), `""` when it can |
| `IsDerived` | the file name ends in `_excluded` — a probe `runKilosort` derived for channel exclusion next to a sort |

### Bin files

Every `*.bin` is listed, whether or not its sidecar exists.

| Field | Meaning |
| --- | --- |
| `Name`, `Path`, `Bytes`, `Modified` | file |
| `SidecarPath` | the `<name>.json` written by `EphysDataset.toBin`, or `""` |
| `NChanBin`, `Fs`, `NSamples`, `SourceFolder` | from the sidecar; `NaN` / `""` when it is absent or unreadable |

### Kilosort4 runs

A run folder is any folder holding one of `spike_clusters.npy`, `params.py`, `run_ks4.py`, `settings.json` or `ks4_status.json` (the constant `DatasetTracker.KilosortMarkers`).

| Field | Meaning |
| --- | --- |
| `Name`, `Dir` | folder leaf and full path |
| `HasResults` | `spike_clusters.npy` is present |
| `State`, `Message` | from `ks4_status.json`; with no status file but results present, `State` falls back to `"done"` |
| `NumUnits` | data rows of `cluster_KSLabel.tsv`, else `cluster_group.tsv`, blank lines dropped and the header subtracted; `NaN` when neither file exists |
| `SettingsPath`, `ScriptPath`, `LogPath`, `StatusPath` | paths, or `""` |
| `BinFile`, `ProbeFile`, `Fs`, `NChanBin` | from `settings.json` (`filename`, `probe`, `fs`, `n_chan_bin`) |
| `Modified` | newest modification time among the folder's **direct** files (a folder's own timestamp is unreliable on Windows) |

A sort is one entry: the dataset's `kilosort4/` folder holds both the run's files (`settings.json`, `run_ks4.py`, `ks4_status.json`, `ks4_run.log`, ...) and Kilosort4's phy output (`params.py`, `spike_clusters.npy`, ...), so that entry carries the run's `State` and `HasResults` together. A dry run's `kilosort4/dryrun/` (`settings.json` and `run_ks4.py` only) is an entry of its own, without results; the `previous_<yyyyMMdd_HHmmss>/` folders a new sort moves an earlier sort's curation into hold none of the markers. `latestKilosortRun()` prefers entries with results, so it returns the sort rather than a later dry run. `DatasetTracker.kilosortRunAt(folder)` reads one known run folder without scanning (what the dataset manifest uses for `kilosortDir()`).

## Methods

| Method | Returns |
| --- | --- |
| `refresh()` | re-scan and rebuild all four inventories |
| `ds = recording(idxOrName, AutoMetadata=false)` | an `EphysDataset` for one tracked recording (built without the tracker's `ReaderOptions`; set the dataset's own if they matter) |
| `probeFile(idx)`, `binFile(idx)` | the full path of the idx-th item (default 1) |
| `kilosortRun(idx)` | the idx-th run struct |
| `latestKilosortRun()` | the most recently modified run, preferring runs with results; `[]` when there are none |
| `hasBin()`, `hasProbe()` | at least one was found |
| `hasKilosort()` | at least one run has `spike_clusters.npy` |
| `recordingTable()` | `Name`, `Folder`, `Format`, `NumFiles`, `AcqDate`, `SizeMB` |
| `kilosortTable()` | `Name`, `State`, `HasResults`, `NumUnits`, `Modified` |
| `disp(dt)` | a concise text summary |

Both tables return a correctly typed empty table when the inventory is empty, so GUI code can bind to them unconditionally.

## Static helpers

These are public so the other classes reuse one implementation of the scans they would otherwise each hand-roll.

| Helper | Purpose |
| --- | --- |
| `listFiles(root, pattern, recursive)` | `dir` matches with directories excluded |
| `findRecordings(root, recursive, options)` | the `Recordings` struct array, through the reader registry; `options` are the reader options (default `struct()`) |
| `findRecordingFolders(root, recursive, options)` | the folder paths only, stable order |
| `readJson(path)` | `jsondecode(fileread(path))`, or `[]` on any failure |
| `classifyJson(s)` | the artifact kind of a decoded JSON struct |
| `probeMeta(s)` | `nChan`, `nShank`, `depth`, `notes` and `problems` (`probeMapProblems(s)`: one line per reason Kilosort4 could not read it) from a decoded probe |
| `kilosortRunAt(folder)` | the `KilosortRuns` element of one known run folder, `[]` when it holds none of the `KilosortMarkers`; nothing else is scanned |
| `emptyRecordings()`, `emptyProbes()`, `emptyBins()`, `emptyKSRuns()` | the 0×0 schema templates |

`classifyJson(s)` tests most-specific first and returns on the first match, so a probe map — which also has `n_chan` — is never mistaken for a sidecar or a settings file:

| Order | Test | Kind |
| --- | --- | --- |
| 1 | has `results_dir` **and** `probe` | `"ks-settings"` |
| 2 | `schema` is exactly `"ephys-recording/1"` | `"recording-descriptor"` |
| 3 | has `bin_file` **or** `source_folder` | `"bin-sidecar"` |
| 4 | has `state` | `"ks-status"` |
| 5 | has `chanMap`, or has both `xc` and `yc` | `"probe"` |
| — | anything else, including `[]` and non-structs | `"other"` |

A recording descriptor is therefore recognized before the sidecar test, which is what keeps a `recording.json` out of the probe and sidecar inventories. See [File formats](File-Formats) for each schema.

## Who uses it

| Caller | Uses |
| --- | --- |
| `EphysProject.discover`, `DatasetTracker.findRecordings` | the reader registry, so both agree on what a recording is |
| `EphysDataset.tracker()` | builds a tracker over `outputFolder()`; it does **not** itself call `latestKilosortRun` |
| `EphysDataset.manifestStruct()` | `kilosortRunAt(kilosortDir())` for the manifest's sorting block, and `probeMeta` for its probe block |
| `EphysProject.gatherMetadata` | `hasKilosort()` for the `HasKilosort` column |
| `EphysPipeline.probeStatus` (the probe step and `plan`) | `probeMeta` for the probe's channel count |
| The GUI's Probe tab | `probeMeta` / `readJson` |
| The GUI's Review tab | `latestKilosortRun`, when the dataset has no sorted output in its own sorting folder |

## Example

```matlab
dt = DatasetTracker("D:\EPHYS\SUBJ-ID-1255\SUBJ-ID-1255_260908_103949");
disp(dt)
T = dt.recordingTable();
if dt.hasKilosort
    r = dt.latestKilosortRun();    % r.Dir holds params.py / spike_clusters.npy
end
ds = dt.recording(1, AutoMetadata=true);
```

## Error identifiers

| Identifier | Raised when |
| --- | --- |
| `DatasetTracker:NoFolder` | the constructor's folder does not exist, or `refresh` finds `Root` gone |
| `DatasetTracker:NoRecordings` | `recording(...)` on a tracker whose recording inventory is empty |
| `DatasetTracker:NoSuchRecording` | `recording("name")` found no recording with that `Name` |
| `DatasetTracker:BadIndex` | an index passed to `recording`, `probeFile`, `binFile` or `kilosortRun` is not a whole number in range |

Tested by [`test_DatasetTracker.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_DatasetTracker.m).

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [pipeline/@DatasetTracker/DatasetTracker.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@DatasetTracker/DatasetTracker.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Root` | `(1,1) string` = `""` |  | the dataset directory being tracked |
| `Name` | `(1,1) string` = `""` |  | dataset name (defaults to folder leaf) |
| `Recursive` | `(1,1) logical` = `true` |  | scan sub-folders (false = top level only) |
| `ReaderOptions` | `struct` = `struct()` |  | reader options (config Acquisition section) |
| `Recordings` | `struct` = `DatasetTracker.emptyRecordings()` | SetAccess=protected | Inventory, filled by refresh. |
| `ProbeFiles` | `struct` = `DatasetTracker.emptyProbes()` | SetAccess=protected |  |
| `BinFiles` | `struct` = `DatasetTracker.emptyBins()` | SetAccess=protected |  |
| `KilosortRuns` | `struct` = `DatasetTracker.emptyKSRuns()` | SetAccess=protected |  |
| `LastRefreshed` | `datetime` = `NaT` | SetAccess=protected | time of the last successful scan |
| `NumRecordings` |  | Dependent | number of recording folders found |
| `NumProbeFiles` |  | Dependent | number of probe .json maps found |
| `NumBinFiles` |  | Dependent | number of \*.bin files found |
| `NumKilosortRuns` |  | Dependent | number of kilosort4 output folders found |
| `NumRecordingFiles` |  | Dependent | total recording files across all recordings |
| `KilosortMarkers` | = `["spike_clusters.npy", "params.py", "run_ks4.py", "settings.json", "ks4_status.json", "run_si.py", "si_status.json"]` | Constant | Files whose presence makes a folder a sort run folder: |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = DatasetTracker(root, opts)`](#datasettrackerdatasettracker) | Filesystem inventory of one dataset directory. |

#### Public methods

| Method | Description |
| --- | --- |
| [`p = binFile(obj, idx)`](#datasettrackerbinfile) | Full path to the idx-th discovered \*.bin file. |
| [`disp(obj)`](#datasettrackerdisp) | Concise inventory summary. |
| [`tf = hasBin(obj)`](#datasettrackerhasbin) |  |
| [`tf = hasKilosort(obj)`](#datasettrackerhaskilosort) | True when at least one run produced spike output. |
| [`tf = hasProbe(obj)`](#datasettrackerhasprobe) |  |
| [`r = kilosortRun(obj, idx)`](#datasettrackerkilosortrun) | The idx-th Kilosort4 run struct (see emptyKSRuns). |
| [`T = kilosortTable(obj)`](#datasettrackerkilosorttable) | One row per Kilosort4 run (State, HasResults, NumUnits, Dir). |
| [`r = latestKilosortRun(obj)`](#datasettrackerlatestkilosortrun) | Most-recently-modified run, preferring sorts that |
| [`p = probeFile(obj, idx)`](#datasettrackerprobefile) | Full path to the idx-th discovered probe .json. |
| [`ds = recording(obj, idxOrName, opts)`](#datasettrackerrecording) | Return an EphysDataset for a tracked recording folder. |
| [`T = recordingTable(obj)`](#datasettrackerrecordingtable) | One row per recording (Name, Format, NumFiles, AcqDate, ...). |
| [`refresh(obj)`](#datasettrackerrefresh) | Re-scan the directory and rebuild the whole inventory. |

#### Static methods

| Method | Description |
| --- | --- |
| [`kind = classifyJson(s)`](#datasettrackerclassifyjson) | Tag a parsed .json by the pipeline artifact it is. |
| [`s = emptyBins()`](#datasettrackeremptybins) | 0x0 struct array; one element per \*.bin file. |
| [`s = emptyKSRuns()`](#datasettrackeremptyksruns) | 0x0 struct array; one element per kilosort4 folder. |
| [`s = emptyProbes()`](#datasettrackeremptyprobes) | 0x0 struct array; one element per probe .json. |
| [`s = emptyRecordings()`](#datasettrackeremptyrecordings) | 0x0 struct array; one element per recording folder. |
| [`folders = findRecordingFolders(root, recursive, options)`](#datasettrackerfindrecordingfolders) | Folders holding a recording (any reader). |
| [`rec = findRecordings(root, recursive, options)`](#datasettrackerfindrecordings) | One row per recording folder under ROOT. |
| [`dt = fromDataset(ds)`](#datasettrackerfromdataset) | Build a tracker for an existing EphysDataset's folder. |
| [`r = kilosortRunAt(folder)`](#datasettrackerkilosortrunat) | The Kilosort4 run in one known folder, [] when there is none. |
| [`D = listFiles(root, pattern, recursive)`](#datasettrackerlistfiles) | Files matching PATTERN under ROOT (recursive or top-level). |
| [`m = probeMeta(s)`](#datasettrackerprobemeta) | Channel/shank/depth/notes/problems from a parsed probe struct. |
| [`s = readJson(pth)`](#datasettrackerreadjson) | jsondecode a file, returning [] on any read/parse failure. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `assertIndex(arr, idx, what)` | private, Static |  |
| `bins = discoverBinFiles(obj)` | private | Find \*.bin files and read their JSON sidecars. |
| `runs = discoverKilosortRuns(obj)` | private | Find kilosort4 output folders and their state. |
| `probes = discoverProbeFiles(obj)` | private | Find and classify probe .json maps. |
| `rec = discoverRecordings(obj)` | private | Recording folders under Root (any reader). |
| `D = findFiles(obj, pattern)` | private | Files matching PATTERN, recursive or top-level per Recursive. |
| `rec = pickRecording(obj, idxOrName)` | private | Resolve a recording by 1-based index or by Name. |

#### Method details

##### DatasetTracker.DatasetTracker

```matlab
obj = DatasetTracker(root, opts)
```

Filesystem inventory of one dataset directory.

Source: [pipeline/@DatasetTracker/DatasetTracker.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@DatasetTracker/DatasetTracker.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `root` | `(1,1) string` | `""` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Name` | `(1,1) string` | `""` |  |
| `Recursive` | `(1,1) logical` | `true` |  |
| `ReaderOptions` | `struct` | `struct()` |  |
| `AutoRefresh` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  Given a dataset directory, a DatasetTracker discovers every artifact
  the Intan -> Kilosort4 pipeline produces or consumes and exposes them in
  a uniform, read-only form so other classes and GUIs do not each have to
  re-implement the same `dir`/`jsondecode` scans. It tracks:

    Recordings   folders a registered EphysReader recognizes (one
                 EphysDataset's worth of raw data each)
    ProbeFiles   Kilosort4 probe .json maps (chanMap/xc/yc), including any
                 derived *_excluded.json written next to a sort
    BinFiles     streamed *.bin files plus their JSON sidecars
                 (n_chan_bin / fs / n_samples, written by EphysDataset.toBin)
    KilosortRuns kilosort4 output folders (params.py / run_ks4.py /
                 spike_clusters.npy / ks4_status.json), with run state

  Discovery is purely filesystem-based (no amplifier data is read and no
  *.rhd header is parsed), so it is cheap and stays correct even if the
  on-disk layout differs from the pipeline defaults. The directory may be a
  single recording folder (*.rhd directly inside) or a parent containing
  many recording sub-folders; both are handled.

  Construction
  ------------
    dt = DatasetTracker(folder)                    % auto-refresh
    dt = DatasetTracker(folder, AutoRefresh=false) % defer the scan
    dt = DatasetTracker(folder, Recursive=false)   % only the top level
    dt = DatasetTracker.fromDataset(intanDataset)  % track ds.Folder

  Typical use
  -----------
    dt = DatasetTracker("D:\rec\subj1_day1");
    T  = dt.recordingTable();        % one row per recording (for a uigridtable)
    ds = dt.recording(1);            % an EphysDataset for further work
    if dt.hasKilosort
        r = dt.latestKilosortRun();  % most recent sort with results
        resultsDir = r.Dir;          % hand to the Review tab / phy / loaders
    end

  The four inventory properties are protected struct arrays (read-only to
  callers); refresh re-scans the tree and refreshes them all. The struct
  field schemas are documented on each emptyX template below.

  See also EPHYSDATASET, EPHYSPROJECT, EPHYSPIPELINEAPP.

Constructor:
  Construct a tracker for one dataset directory.
```

</details>

##### DatasetTracker.binFile

```matlab
p = binFile(obj, idx)
```

Full path to the idx-th discovered \*.bin file.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `idx` | `(1,1) double` | `1` |  |

##### DatasetTracker.classifyJson

```matlab
kind = classifyJson(s)
```

Tag a parsed .json by the pipeline artifact it is.

<details><summary>Help text</summary>

```text
  "ks-settings" (run_ks4 input), "bin-sidecar" (toBin meta),
  "ks-status", "probe" (chanMap/xc map), or "other". Checked
  most-specific-first so a probe (which also has n_chan) is not
  mistaken for a .bin sidecar or settings file.
```

</details>

##### DatasetTracker.disp

```matlab
disp(obj)
```

Concise inventory summary.

##### DatasetTracker.emptyBins

```matlab
s = emptyBins()
```

0x0 struct array; one element per \*.bin file.

##### DatasetTracker.emptyKSRuns

```matlab
s = emptyKSRuns()
```

0x0 struct array; one element per kilosort4 folder.

##### DatasetTracker.emptyProbes

```matlab
s = emptyProbes()
```

0x0 struct array; one element per probe .json.

##### DatasetTracker.emptyRecordings

```matlab
s = emptyRecordings()
```

0x0 struct array; one element per recording folder.

##### DatasetTracker.findRecordingFolders

```matlab
folders = findRecordingFolders(root, recursive, options)
```

Folders holding a recording (any reader).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `root` | `(1,1) string` | *(required)* |  |
| `recursive` | `(1,1) logical` | `true` |  |
| `options` | `struct` | `struct()` |  |

<details><summary>Help text</summary>

```text
  Stable order. Convenience over findRecordings for callers that
  only need the folder paths.
```

</details>

##### DatasetTracker.findRecordings

```matlab
rec = findRecordings(root, recursive, options)
```

One row per recording folder under ROOT.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `root` | `(1,1) string` | *(required)* |  |
| `recursive` | `(1,1) logical` | `true` |  |
| `options` | `struct` | `struct()` |  |

<details><summary>Help text</summary>

```text
  A recording is any folder claimed by a registered EphysReader
  (Intan *.rhd / info.rhd layouts, the universal recording.json
  format, Open Ephys sessions, ...); see
  EphysReader.findAllRecordingFolders. This is the single
  definition of "a recording" shared by DatasetTracker.refresh
  and EphysProject.discover. OPTIONS are the reader options.
```

</details>

##### DatasetTracker.fromDataset

```matlab
dt = fromDataset(ds)
```

Build a tracker for an existing EphysDataset's folder.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `ds` | `(1,1) EphysDataset` | *(required)* |  |

##### DatasetTracker.hasBin

```matlab
tf = hasBin(obj)
```

##### DatasetTracker.hasKilosort

```matlab
tf = hasKilosort(obj)
```

True when at least one run produced spike output.

##### DatasetTracker.hasProbe

```matlab
tf = hasProbe(obj)
```

##### DatasetTracker.kilosortRun

```matlab
r = kilosortRun(obj, idx)
```

The idx-th Kilosort4 run struct (see emptyKSRuns).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `idx` | `(1,1) double` | `1` |  |

##### DatasetTracker.kilosortRunAt

```matlab
r = kilosortRunAt(folder)
```

The Kilosort4 run in one known folder, [] when there is none.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `folder` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  R = DatasetTracker.kilosortRunAt(FOLDER) is the KilosortRuns
  element (see emptyKSRuns) of FOLDER when it holds one of the
  KilosortMarkers: state and the input bin / probe come from the
  files runKilosort writes (ks4_status.json / settings.json). No
  other folder is scanned, so it is cheap where the run folder is
  known (EphysDataset.kilosortDir, for the dataset manifest).
```

</details>

##### DatasetTracker.kilosortTable

```matlab
T = kilosortTable(obj)
```

One row per Kilosort4 run (State, HasResults, NumUnits, Dir).

##### DatasetTracker.latestKilosortRun

```matlab
r = latestKilosortRun(obj)
```

Most-recently-modified run, preferring sorts that

<details><summary>Help text</summary>

```text
  actually produced results. Returns [] when none were found.
```

</details>

##### DatasetTracker.listFiles

```matlab
D = listFiles(root, pattern, recursive)
```

Files matching PATTERN under ROOT (recursive or top-level).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `root` | `(1,1) string` | *(required)* |  |
| `pattern` | `(1,1) string` | *(required)* |  |
| `recursive` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  Excludes directories and hidden folders (see listTree). Shared
  by every DatasetTracker scan and exposed for external callers.
```

</details>

##### DatasetTracker.probeFile

```matlab
p = probeFile(obj, idx)
```

Full path to the idx-th discovered probe .json.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `idx` | `(1,1) double` | `1` |  |

##### DatasetTracker.probeMeta

```matlab
m = probeMeta(s)
```

Channel/shank/depth/notes/problems from a parsed probe struct.

<details><summary>Help text</summary>

```text
  Single source of truth for probe-map metadata, reused by the
  app's Probe tab (see EphysPipelineApp.refreshProbeList).
  problems is probeMapProblems(s): one line per reason Kilosort4
  could not read the probe, empty when it can.
```

</details>

##### DatasetTracker.readJson

```matlab
s = readJson(pth)
```

jsondecode a file, returning [] on any read/parse failure.

##### DatasetTracker.recording

```matlab
ds = recording(obj, idxOrName, opts)
```

Return an EphysDataset for a tracked recording folder.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `idxOrName` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `AutoMetadata` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  ds = dt.recording(i) or dt.recording("name"). Constructed with
  AutoMetadata=false (cheap); pass AutoMetadata=true to parse
  headers immediately. This is how other classes obtain a working
  object from the inventory.
```

</details>

##### DatasetTracker.recordingTable

```matlab
T = recordingTable(obj)
```

One row per recording (Name, Format, NumFiles, AcqDate, ...).

##### DatasetTracker.refresh

```matlab
refresh(obj)
```

Re-scan the directory and rebuild the whole inventory.
