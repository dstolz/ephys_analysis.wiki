`LabBridge` is the toolbox's door to the [lab database](Lab-Database) client: the `labclient` package of the [CarasLabDB](https://github.com/dstolz/CarasLabDB) repository, which the lab's other toolboxes (EPsych) share. A computer has one set of database settings, one password in your MATLAB vault, one map of storage roots, one outbox and one status lamp, whichever toolbox records. Every `LabBridge` call is safe without that package: the apps then work as with the database turned off, nothing is recorded or sent, and the lamp reads "Database: attention" with the reason. [`useCarasLabDB`](API-Functions#usecaraslabdb) puts a CarasLabDB checkout on the MATLAB path when it sits beside this repository or the environment variable `CARASLABDB_DIR` names it.

A script uses it to open the Database window, to hold back sending during long work, and to send what waits in the outbox. A script that sends with `labclient.Sync.flush` itself calls `LabBridge.registerTool()` first, or the records of datasets wait for a MATLAB that has done it.

```matlab
LabBridge.available()                  % the client is on the path, in a version this toolbox can use
LabBridge.openWindow()                 % the Database window: settings, storage roots, the outbox
r = LabBridge.suspend();               % nothing is sent while r exists
% ... long work ...
clear r
res = LabBridge.flush(Budget=30);      % send for up to 30 s: sent, pending, held, failed, message
```

**Source:** [`pipeline/LabBridge.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/LabBridge.m)

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [pipeline/LabBridge.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/LabBridge.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [LabBridge.LabBridge](#labbridgelabbridge)
  - [LabBridge.available](#labbridgeavailable)
  - [LabBridge.connect](#labbridgeconnect)
  - [LabBridge.flush](#labbridgeflush)
  - [LabBridge.host](#labbridgehost)
  - [LabBridge.item](#labbridgeitem)
  - [LabBridge.lamp](#labbridgelamp)
  - [LabBridge.migrate](#labbridgemigrate)
  - [LabBridge.missingMessage](#labbridgemissingmessage)
  - [LabBridge.newId](#labbridgenewid)
  - [LabBridge.noItems](#labbridgenoitems)
  - [LabBridge.now](#labbridgenow)
  - [LabBridge.offSettings](#labbridgeoffsettings)
  - [LabBridge.openWindow](#labbridgeopenwindow)
  - [LabBridge.osUser](#labbridgeosuser)
  - [LabBridge.recentEnough](#labbridgerecentenough)
  - [LabBridge.registerTool](#labbridgeregistertool)
  - [LabBridge.sameSnapshot](#labbridgesamesnapshot)
  - [LabBridge.sha256](#labbridgesha256)
  - [LabBridge.snapshot](#labbridgesnapshot)
  - [LabBridge.start](#labbridgestart)
  - [LabBridge.statusMessage](#labbridgestatusmessage)
  - [LabBridge.suspend](#labbridgesuspend)
  - [LabBridge.timeText](#labbridgetimetext)
  - [LabBridge.toItems](#labbridgetoitems)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Tool` | = `"ephys_analysis"` | Constant | the name of this toolbox's hooks, and dataset.tool of its records |
| `ClientVersion` | = `3` | Constant | The version of the client's interface this toolbox is written for (labclient.Api.Version). |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = LabBridge()`](#labbridgelabbridge) | ephys_analysis's door to the shared lab database client, the labclient package of CarasLabDB. *(no explicit constructor)* |

#### Static methods

| Method | Description |
| --- | --- |
| [`tf = available()`](#labbridgeavailable) | True when the labclient package is on the MATLAB path, in a version this toolbox can use. |
| [`b = connect(opts)`](#labbridgeconnect) | labclient.DB.connect (the open backend or []); [] while the client is missing. |
| [`res = flush(opts)`](#labbridgeflush) | labclient.Sync.flush, with this toolbox's hooks registered; the same fields while the client is missing. |
| [`h = host()`](#labbridgehost) |  |
| [`it = item(path, opts)`](#labbridgeitem) | An input or output file of a record, snapshot taken now (labclient.Bundles.item). |
| [`lamp(grid, opts)`](#labbridgelamp) | The Database lamp in cell (Row, Column) of GRID: labclient.Lamp, or an "attention" one while the client is missing. |
| [`migrate(opts)`](#labbridgemigrate) | Once per MATLAB, bring this toolbox's earlier settings and outbox into the shared client's places. |
| [`m = missingMessage()`](#labbridgemissingmessage) | What the lamp and the window say while the client is missing, or too old to use. |
| [`id = newId()`](#labbridgenewid) | A random uuid (labclient.Bundles.newId). |
| [`items = noItems()`](#labbridgenoitems) | An empty list of items, with every field (labclient.Bundles.noItems). |
| [`t = now()`](#labbridgenow) | This moment as timeText. |
| [`s = offSettings()`](#labbridgeoffsettings) | The settings of a computer with the database off, for use while the package is missing. |
| [`openWindow(opts)`](#labbridgeopenwindow) | The Database window (labclient.Panel), or the reason there is none while the client is missing. |
| [`u = osUser()`](#labbridgeosuser) |  |
| [`tf = recentEnough(needed)`](#labbridgerecentenough) | True when the labclient package on the path is version NEEDED of its interface, or later. |
| [`registerTool()`](#labbridgeregistertool) | Give the client this toolbox's session-file hooks (once per MATLAB). |
| [`tf = sameSnapshot(a, b)`](#labbridgesamesnapshot) | True when snapshots (or items) A and B have the same size and time. |
| [`h = sha256(file)`](#labbridgesha256) | The SHA-256 of FILE as 64 lowercase hex digits (labclient.fileSha256, which needs the package). |
| [`s = snapshot(file)`](#labbridgesnapshot) | FILE's size in bytes and modification time (ms, zoned text); NaN and "" when it is not there. |
| [`start(opts)`](#labbridgestart) | The sending timer of this MATLAB (labclient.Sync.start); nothing while the client is missing. |
| [`m = statusMessage()`](#labbridgestatusmessage) | Why the database is in the state it is (labclient.DB.status().Message). |
| [`r = suspend()`](#labbridgesuspend) | No sending until R is cleared (labclient.Sync.suspend); [] while the client is missing. |
| [`t = timeText(dt)`](#labbridgetimetext) | A zoned datetime as text with its offset and microseconds (labclient.Bundles.timeText). |
| [`items = toItems(in)`](#labbridgetoitems) | IN (a struct array, a cell of structs, [] or a decoded JSON list) as a row of items with every field. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `tf = packageThere()` | private, Static |  |

#### Method details

##### LabBridge.LabBridge

```matlab
obj = LabBridge()
```

ephys_analysis's door to the shared lab database client, the labclient package of CarasLabDB.

Source: [pipeline/LabBridge.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/LabBridge.m)

<details><summary>Help text</summary>

```text
  The client lives in the CarasLabDB repository (its +labclient folder,
  beside @CarasLabDB), shared with the other toolboxes of the lab
  (EPsych): one settings struct, one vault password, one storage-root
  map, one outbox and one lamp per computer. This toolbox needs that
  checkout on the MATLAB path (documentation/database.md, Requirements):
  `useCarasLabDB` puts it there when it is a sibling of this checkout or
  CARASLABDB_DIR names it.

  Without it the apps still work, as with the database turned off: the
  lamp reads "Database: attention" and says what is missing, the
  Database window explains it, nothing is recorded or sent, and the few
  helpers every step needs to stamp its record (a uuid, a time, a
  file's size and time) are done here. This class is the only place that
  knows the package may be absent:

    LabBridge.available()          the package is on the path, in a version this toolbox can use
    LabBridge.lamp(grid, Row=, Column=, Parent=)   the status-bar lamp
    LabBridge.openWindow(Parent=)  the Database window
    LabBridge.start(Parent=, IfEnabled=)           the sending timer
    r = LabBridge.suspend()        no sending until R is cleared
    res = LabBridge.flush(Budget=) send what waits, for up to Budget s
    LabBridge.registerTool()       this toolbox's hooks with the client

  The tool hooks (labclient.Sync.registerTool) are the toolbox's session
  files: readSession, copyOfSession, assignSubject of LabCapture. They
  are registered the first time LabCapture.enabled() is true, by the
  lamp, the window and a flush, so a MATLAB that captured a dataset's
  record is one that can send it. A MATLAB without them (EPsych's, say)
  leaves those records in the shared outbox for one that has them.
  The records this toolbox wrote before records named their tool (no
  dataset.tool: every record from before the client was shared) are
  its own too, and it says so when it registers (TakesUntagged=true);
  the client assumes no tool for them, so they would wait unsent.

  See also LabCapture, useCarasLabDB, labclient.Sync, labclient.Lamp.
```

</details>

##### LabBridge.available

```matlab
tf = available()
```

True when the labclient package is on the MATLAB path, in a version this toolbox can use.

<details><summary>Help text</summary>

```text
  One look in the usual places first (useCarasLabDB). A package
  that is there but older than ClientVersion is not used:
  calling it would fail part way (recentEnough, missingMessage).
```

</details>

##### LabBridge.connect

```matlab
b = connect(opts)
```

labclient.DB.connect (the open backend or []); [] while the client is missing.

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Force` | `(1,1) logical` | `false` |  |
| `MaxWait` | `(1,1) double` | `Inf` | `mustBePositive` |

##### LabBridge.flush

```matlab
res = flush(opts)
```

labclient.Sync.flush, with this toolbox's hooks registered; the same fields while the client is missing.

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Budget` | `(1,1) double` | `10` | `mustBeNonnegative` |

##### LabBridge.host

```matlab
h = host()
```

##### LabBridge.item

```matlab
it = item(path, opts)
```

An input or output file of a record, snapshot taken now (labclient.Bundles.item).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `path` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Role` | `(1,1) string` | `"derived"` |  |
| `Kind` | `(1,1) string` | `""` |  |
| `Attributes` | `(1,1) struct` | `struct()` |  |
| `Snapshot` |  | `[]` |  |
| `Sha256` | `(1,1) string` | `""` |  |
| `ArtifactId` | `(1,1) string` | `""` |  |

##### LabBridge.lamp

```matlab
lamp(grid, opts)
```

The Database lamp in cell (Row, Column) of GRID: labclient.Lamp, or an "attention" one while the client is missing.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `grid` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Row` | `(1,1) double` | `1` |  |
| `Column` | `(1,1) double` | `1` |  |
| `Parent` |  | `[]` |  |

##### LabBridge.migrate

```matlab
migrate(opts)
```

Once per MATLAB, bring this toolbox's earlier settings and outbox into the shared client's places.

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Force` | `(1,1) logical` | `false` | tests: do it now, whatever stores are in use |

<details><summary>Help text</summary>

```text
  Before the client was shared, this toolbox kept the database
  settings in its app preferences (group LabDB, preference
  Settings) and the outbox, hash jobs and caches in
  %LOCALAPPDATA%\ephys_analysis\labdb. Each is taken over once:
    - the settings, when the client has none yet (they are
      copied, checked, not removed from the old place);
    - every file of the old folder (but what is being sent
      right now, outbox\claimed) that is not at the same place
      in the client's folder yet is MOVED there; a file already
      there is never overwritten (the old one stays where it was).
  What was done is written to migration_from_ephys_analysis.log in
  the client folder, whose presence says it was done: the next
  MATLAB does nothing. Not while tests keep the preferences or the
  client folder somewhere temporary. Never an error: a failure is
  a warning, and the next MATLAB tries again.
```

</details>

##### LabBridge.missingMessage

```matlab
m = missingMessage()
```

What the lamp and the window say while the client is missing, or too old to use.

##### LabBridge.newId

```matlab
id = newId()
```

A random uuid (labclient.Bundles.newId).

##### LabBridge.noItems

```matlab
items = noItems()
```

An empty list of items, with every field (labclient.Bundles.noItems).

##### LabBridge.now

```matlab
t = now()
```

This moment as timeText.

##### LabBridge.offSettings

```matlab
s = offSettings()
```

The settings of a computer with the database off, for use while the package is missing.

##### LabBridge.openWindow

```matlab
openWindow(opts)
```

The Database window (labclient.Panel), or the reason there is none while the client is missing.

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Parent` |  | `[]` |  |

##### LabBridge.osUser

```matlab
u = osUser()
```

##### LabBridge.recentEnough

```matlab
tf = recentEnough(needed)
```

True when the labclient package on the path is version NEEDED of its interface, or later.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `needed` | `(1,1) double` | `LabBridge.ClientVersion` |  |

<details><summary>Help text</summary>

```text
  NEEDED is ClientVersion when left out. A package from before
  labclient.Api has no version to ask for, and is older than any
  this toolbox can use.
```

</details>

##### LabBridge.registerTool

```matlab
registerTool()
```

Give the client this toolbox's session-file hooks (once per MATLAB).

<details><summary>Help text</summary>

```text
  TakesUntagged: a dataset record that names no tool was written
  by this toolbox, before its records said so (dataset.tool), and
  the outbox taken over from then holds such records. The client
  sends them only through the tool that says they are its own.
```

</details>

##### LabBridge.sameSnapshot

```matlab
tf = sameSnapshot(a, b)
```

True when snapshots (or items) A and B have the same size and time.

##### LabBridge.sha256

```matlab
h = sha256(file)
```

The SHA-256 of FILE as 64 lowercase hex digits (labclient.fileSha256, which needs the package).

##### LabBridge.snapshot

```matlab
s = snapshot(file)
```

FILE's size in bytes and modification time (ms, zoned text); NaN and "" when it is not there.

##### LabBridge.start

```matlab
start(opts)
```

The sending timer of this MATLAB (labclient.Sync.start); nothing while the client is missing.

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Parent` |  | `[]` |  |
| `IfEnabled` | `(1,1) logical` | `false` |  |

##### LabBridge.statusMessage

```matlab
m = statusMessage()
```

Why the database is in the state it is (labclient.DB.status().Message).

##### LabBridge.suspend

```matlab
r = suspend()
```

No sending until R is cleared (labclient.Sync.suspend); [] while the client is missing.

##### LabBridge.timeText

```matlab
t = timeText(dt)
```

A zoned datetime as text with its offset and microseconds (labclient.Bundles.timeText).

##### LabBridge.toItems

```matlab
items = toItems(in)
```

IN (a struct array, a cell of structs, [] or a decoded JSON list) as a row of items with every field.
