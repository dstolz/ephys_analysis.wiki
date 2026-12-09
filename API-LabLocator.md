`LabLocator` finds recordings through the [lab database](Lab-Database), and says where each one is on this computer. `LabLocator.sessions` asks the database for its sessions (by subject, project, the days they were recorded and tags) and returns a table with a row per session: its ids and label, when it started, its storage root and path, its folder on this computer (`""` when that root is not mapped here), whether that folder is there now (`reachable`), and the folders here that hold its outputs, wherever the output transfer copied or moved them. The apps' **File → Open from database...** uses it.

The database only says where to look: the apps and your scripts read the files found there as always. While the database does not answer (2 s at most), `sessions` returns the last answer kept on this computer, with when it was made and a note saying so.

```matlab
[T, asOf, note] = LabLocator.sessions(Subject="G-0421", From=datetime(2026,7,1), Tags="pilot");
T = T(T.reachable, :);                          % the sessions whose folders are here now
F = LabLocator.outputFolders(T);                % every folder here that holds their outputs
out = DatasetOutputs(F(1));                     % one dataset's outputs
root = LabLocator.commonFolder(T.folder.');     % the folder that holds the sessions ("" when none)
P = EphysProject(root);                         % scan it, as the pipeline app does
```

**Source:** [`pipeline/LabLocator.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/LabLocator.m)

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [pipeline/LabLocator.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/LabLocator.m)

<!-- toc -->
**Contents**

- [Constructor](#constructor)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [LabLocator.LabLocator](#lablocatorlablocator)
  - [LabLocator.cached](#lablocatorcached)
  - [LabLocator.commonFolder](#lablocatorcommonfolder)
  - [LabLocator.datasetFolder](#lablocatordatasetfolder)
  - [LabLocator.empty](#lablocatorempty)
  - [LabLocator.outputFolders](#lablocatoroutputfolders)
  - [LabLocator.sessionFiles](#lablocatorsessionfiles)
  - [LabLocator.sessions](#lablocatorsessions)

<!-- /toc -->

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = LabLocator()`](#lablocatorlablocator) | Find recordings through the lab database, and where they are on this computer. *(no explicit constructor)* |

#### Static methods

| Method | Description |
| --- | --- |
| [`[T, asOf] = cached()`](#lablocatorcached) | The last answer kept on this computer, and when it was made (empty and NaT when none). |
| [`[root, depth] = commonFolder(folders)`](#lablocatorcommonfolder) | The folder that holds every one of FOLDERS ("" when none), and how deep each is below it. |
| [`f = datasetFolder(p, rel)`](#lablocatordatasetfolder) | The folder P is REL in (REL: "/" between folders): P without REL; "" when REL is "" or P does not end in it. |
| [`T = empty()`](#lablocatorempty) | A table of no sessions, with every column. |
| [`F = outputFolders(T)`](#lablocatoroutputfolders) | Every row's output folders, once each, in order. |
| [`F = sessionFiles(sessionId, b, roots, s)`](#lablocatorsessionfiles) | A session's present files the database knows, raw files left out, where they are here. |
| [`[T, asOf, note] = sessions(opts)`](#lablocatorsessions) | The database's sessions that match, with where they are here (the last answer while offline). |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `v = attribute(A, j, name)` | private, Static | Member NAME of row J's attributes (JSON text or a struct), as text ("" when it has none). |
| `f = cacheFile()` | private, Static |  |
| `keep(T, asOf)` | private, Static | The answer, for while the database does not answer (outputs as found here). |
| `n = rootName(roots, id)` | private, Static |  |
| `t = zoned(t)` | private, Static |  |

#### Method details

##### LabLocator.LabLocator

```matlab
obj = LabLocator()
```

Find recordings through the lab database, and where they are on this computer.

Source: [pipeline/LabLocator.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/LabLocator.m)

<details><summary>Help text</summary>

```text
  T = LabLocator.sessions(Subject=, Project=, From=, To=, Tags=)
  asks the database for its sessions and gives one row each:

    session_id, subject_id, label, started_at
    root, rel     the session folder's storage root and path below it
    folder        that folder on this computer ("" when its root is not
                  mapped here, labclient.Roots)
    reachable     the folder is there now (folderReachable)
    outputs       the folders here that hold the session's outputs:
                  for each of its files the database knows are present
                  (not replaced, moved or deleted), raw files left
                  out, the dataset output folder it is in, wherever it
                  was copied or moved to. A file's row names its place
                  in that folder (attributes.dataset_rel, written for
                  a step's outputs and for their copies by the
                  pipeline's output transfer); a file without one (a
                  .bin in its own BinDir, a file a clean up moved) adds
                  no folder

  The database never decides which file an analysis reads: these are
  places to look. Each answer is kept on this computer; while the
  database does not answer, sessions gives the last one, with
  [T, asOf, note] saying when it was made.

    [T, asOf, note] = LabLocator.sessions(...)
    F = LabLocator.outputFolders(T)    % every row's outputs, unique
    F = LabLocator.sessionFiles(id)    % one session's files here (DatasetOutputs)
    [root, depth] = LabLocator.commonFolder(F)   % the folder that holds them

  See also LabLocatorDialog, labclient.Roots, labclient.DB.
```

</details>

##### LabLocator.cached

```matlab
[T, asOf] = cached()
```

The last answer kept on this computer, and when it was made (empty and NaT when none).

##### LabLocator.commonFolder

```matlab
[root, depth] = commonFolder(folders)
```

The folder that holds every one of FOLDERS ("" when none), and how deep each is below it.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `folders` | `(1,:) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  [ROOT, DEPTH] = LabLocator.commonFolder(FOLDERS): ROOT is their
  deepest common folder; a folder that is that folder itself (a
  lone session) makes its parent ROOT. DEPTH(k) is how many folders
  below ROOT FOLDERS(k) is (1: directly in it). ROOT is "" when
  they share no folder: only "/", or "\\server" alone, or not
  even a drive or share. A drive's top ("D:\") is a folder.
  Case is ignored on Windows.
  The apps' "Open from database..." make it the root they scan.
```

</details>

##### LabLocator.datasetFolder

```matlab
f = datasetFolder(p, rel)
```

The folder P is REL in (REL: "/" between folders): P without REL; "" when REL is "" or P does not end in it.

##### LabLocator.empty

```matlab
T = empty()
```

A table of no sessions, with every column.

##### LabLocator.outputFolders

```matlab
F = outputFolders(T)
```

Every row's output folders, once each, in order.

##### LabLocator.sessionFiles

```matlab
F = sessionFiles(sessionId, b, roots, s)
```

A session's present files the database knows, raw files left out, where they are here.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sessionId` | `(1,1) string` | *(required)* |  |
| `b` |  | `[]` |  |
| `roots` |  | `[]` |  |
| `s` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  F = LabLocator.sessionFiles(SESSIONID): a row per file whose
  storage root is mapped here: path (here), bytes (as
  registered), folder (the dataset output folder it is in, from
  its row's dataset_rel; "" when the row names none). No row
  while the database does not answer (2 s at most); no snapshot
  stands in for it.
```

</details>

##### LabLocator.sessions

```matlab
[T, asOf, note] = sessions(opts)
```

The database's sessions that match, with where they are here (the last answer while offline).

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Subject` | `(1,1) string` | `""` |  |
| `Project` | `(1,1) string` | `""` |  |
| `From` | `(1,1) datetime` | `NaT` |  |
| `To` | `(1,1) datetime` | `NaT` |  |
| `Tags` | `(1,:) string` | `strings(1, 0)` |  |
