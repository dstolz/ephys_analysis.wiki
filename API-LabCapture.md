`LabCapture` notes what each pipeline step wrote, for the [lab database](Lab-Database). Every writer stores its record of how an output was made with `ds.setProcessing(kind, r)`, and `LabCapture` stamps that record: an `event_id`, when it was made and when the step started, who did the work on which computer, and the commit of the code. It also lists the files the step wrote (`outputs`: path, size, time and, when known, SHA-256). When the lab database is turned on on this computer, it writes the record, the files the step read and the files it wrote to the outbox, from which the apps send them later. Nothing is sent from here, and nothing here ever stops a step: a failure is a warning (`LabCapture:Failed`). The Copy tab, the output transfer, the Clean up tab, phy's curation and runs of figures are recorded through it too.

A dataset's session id is kept in its folder, in `<Name>_labdb.json`, so every record of the dataset names the same session, from every computer that reads that folder. A script rarely calls `LabCapture` itself: a writer of your own stores its record as the pipeline's writers do, and the stamps and the capture follow.

```matlab
LabCapture.enabled()                                  % true when records are kept for the database here
% r: your writer's record of how it made its file (file, options, ...); t0: when it started
r = ds.setProcessing("spikes", r, StartedAt=t0, Provenance=ephysProvenance());
r.event_id                                            % the step's id in the database
r.outputs                                             % the files it wrote: path, bytes, mtime, artifact_id, sha256
LabCapture.sessionFile(ds.Folder, ds.Name)            % <Folder>/<Name>_labdb.json
```

**Source:** [`pipeline/LabCapture.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/LabCapture.m)

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [pipeline/LabCapture.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/LabCapture.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [LabCapture.LabCapture](#labcapturelabcapture)
  - [LabCapture.analysisRun](#labcaptureanalysisrun)
  - [LabCapture.assignSubject](#labcaptureassignsubject)
  - [LabCapture.cleanedUp](#labcapturecleanedup)
  - [LabCapture.codeVersion](#labcapturecodeversion)
  - [LabCapture.copiedSession](#labcapturecopiedsession)
  - [LabCapture.copyOfSession](#labcapturecopyofsession)
  - [LabCapture.copyRecorded](#labcapturecopyrecorded)
  - [LabCapture.curation](#labcapturecuration)
  - [LabCapture.enabled](#labcaptureenabled)
  - [LabCapture.failure](#labcapturefailure)
  - [LabCapture.launchStamp](#labcapturelaunchstamp)
  - [LabCapture.performer](#labcaptureperformer)
  - [LabCapture.phyOpened](#labcapturephyopened)
  - [LabCapture.processing](#labcaptureprocessing)
  - [LabCapture.readSession](#labcapturereadsession)
  - [LabCapture.session](#labcapturesession)
  - [LabCapture.sessionFile](#labcapturesessionfile)
  - [LabCapture.settings](#labcapturesettings)
  - [LabCapture.transferred](#labcapturetransferred)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `SessionFormat` | = `"ephys-labdb-session/1"` | Constant |  |
| `SortingSkip` | = `["ks4_status.json" "ks4_exit.txt" "sorting_record.json" "ks4_launch.cmd" "si_launch.cmd" "settings.json"]` | Constant | files of a sort's results folder that are no results |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = LabCapture()`](#labcapturelabcapture) | Note in the outbox what a step wrote, for the lab database; never in the way. *(no explicit constructor)* |

#### Static methods

| Method | Description |
| --- | --- |
| [`[id, info] = analysisRun(r, idx, opts)`](#labcaptureanalysisrun) | Capture a run of figures (EphysAnalysisRunner.run) for the lab database: one analysis event. |
| [`assignSubject(folder, name, subjectId)`](#labcaptureassignsubject) | Note in the dataset's session file the database subject its session belongs to. |
| [`cleanedUp(R, method)`](#labcapturecleanedup) | Note what runLocalCleanup did with the files it removed, for the lab database. |
| [`v = codeVersion(prov)`](#labcapturecodeversion) | The commit of this code, "-dirty" when it had uncommitted changes; the release without git. |
| [`copiedSession(info)`](#labcapturecopiedsession) | Capture a session copySessions copied: its recording, and its ePsych session. |
| [`copyOfSession(folder, name, sessionId, kind, eventId)`](#labcapturecopyofsession) | Note in a dataset's session file that its folder is a copy of session SESSIONID. |
| [`tf = copyRecorded(uid, src)`](#labcapturecopyrecorded) | True when transfer UID's copy of SRC is noted (or SRC is a file no record names): SRC may go. |
| [`id = curation(ds)`](#labcapturecuration) | Capture what phy changed in dataset DS's recorded sort, for the lab database (once per change). |
| [`tf = enabled(s)`](#labcaptureenabled) | True when records are to be kept for the lab database on this computer. |
| [`failure(ds, kind, opts)`](#labcapturefailure) | Capture a step that failed, or was canceled while it ran: a failed event, no outputs. |
| [`r = launchStamp(r, opts)`](#labcapturelaunchstamp) | Stamp a sort's record when it is launched: event_id, started_at, performer, code_version. |
| [`p = performer(s)`](#labcaptureperformer) | Who is doing the work here: person_id, person_email (as set up), os_user, host. |
| [`phyOpened(ds, resultsDir)`](#labcapturephyopened) | Note in dataset DS's session file that phy was opened on RESULTSDIR from the app, by whom. |
| [`r = processing(ds, kind, r, opts)`](#labcaptureprocessing) | Stamp the record R of step KIND, list its outputs and, when enabled, capture it. |
| [`[ses, found] = readSession(folder, name)`](#labcapturereadsession) | The dataset's session file as a struct (see session); FOUND false, and no id, when there is none. |
| [`ses = session(folder, name, s)`](#labcapturesession) | The dataset's session file as a struct, written with a new session id when missing. |
| [`f = sessionFile(folder, name)`](#labcapturesessionfile) | The dataset's session file: &lt;FOLDER&gt;/&lt;NAME&gt;_labdb.json. |
| [`s = settings()`](#labcapturesettings) | The shared client's settings (labclient.Settings.load), or switched-off ones while the package is missing. |
| [`transferred(ds, b, X)`](#labcapturetransferred) | Note what an OutputTransfer did with dataset DS's files, for the lab database. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `c = acquisitionSystem(reader)` | private, Static |  |
| `rel = carriedRel(rel, p)` | private, Static | REL for P, a copy of a file at REL in its dataset's folder: when P ends in REL, else "". |
| `c = cells(v)` | private, Static | A decoded JSON list (a struct array, a cell, [] or one struct) as a row cell of structs. |
| `known = curatedOutputs(known, P, ses)` | private, Static | KNOWN, then the files of the curations of the sort record P.sorting (session file SES), oldest first. |
| `d = datasetBlock(ds, ses, s)` | private, Static |  |
| `rel = datasetRel(p, folder)` | private, Static | P's path inside the dataset's output folder FOLDER, "/" between folders ("" when it is not in it). |
| `files = defaultInputs(ds, kind, r)` | private, Static | What step KIND read: the raw files, the artifact cache, the .bin, ... |
| `t = fieldText(r, f)` | private, Static |  |
| `k = findKnown(known, p)` | private, Static |  |
| `items = hashSmall(items, s)` | private, Static |  |
| `[role, kind] = inputRole(ds, p)` | private, Static |  |
| `tf = isId(v)` | private, Static |  |
| `[known, evs] = knownFiles(ds, folder, name)` | private, Static | The files the dataset's records name: its processing outputs and its session file's raw files. |
| `known = knownOutputs(ds)` | private, Static | Every output the dataset's records list, newest record last (DS: an EphysDataset or a processing block). |
| `o = lastOpened(ses, d, upTo)` | private, Static | The last time phy was opened from the app on folder D, at or before UPTO (2 s allowed; [] when none). |
| `v = ledger(key, value)` | private, Static | What this MATLAB noted under KEY ("" when nothing); with VALUE, note it. |
| `items = locate(items, s)` | private, Static |  |
| `e = noCurations()` | private, Static |  |
| `k = noKnown()` | private, Static |  |
| `e = noOpened()` | private, Static |  |
| `f = outputFolderOf(ds)` | private, Static | The dataset's output folder ("" when it has none). |
| `v = outputLedger(p, value)` | private, Static | The last analysis outputs recorded here at paths P ("&lt;artifact id&gt; &lt;sha256&gt;" each, "" when none); with VALUE, note them. |
| `n = pipelineName(kind, r)` | private, Static |  |
| `[E, keys, readable] = readOutputLedger(f)` | private, Static | The output ledger F's entries (a row cell of structs path, value) and their paths. |
| `files = recordFiles(kind, r)` | private, Static | The files a record names: its file, files, or the files of its results folder. |
| `o = recordOutputs(items)` | private, Static | The outputs as the processing record keeps them. |
| `[role, kind, attr] = roleOf(step, p, r)` | private, Static | The artifact role, kind and attributes of output P of step STEP. |
| `[role, kind, attr] = roleOfKnown(k, ~)` | private, Static | The role, kind and attributes of a copy of known file K. |
| `startLarge(b, s)` | private, Static | Start hashing the outputs of B too large to hash here. |
| `out = ternary(c, a, b)` | private, Static |  |
| `t = timeOrEmpty(dt, s)` | private, Static |  |
| `writeSession(folder, name, ses)` | private, Static |  |
| `dt = zoned(dt, s)` | private, Static | DT with a time zone: an unzoned one is read in the lab's time zone. |

#### Method details

##### LabCapture.LabCapture

```matlab
obj = LabCapture()
```

Note in the outbox what a step wrote, for the lab database; never in the way.

Source: [pipeline/LabCapture.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/LabCapture.m)

<details><summary>Help text</summary>

```text
  Every pipeline step that writes a file records how it made it in the
  dataset's Processing (EphysDataset.setProcessing). LabCapture adds
  what the lab database needs to that record, always:

    event_id     the step's id (a uuid minted here; a background sort
                 gets its id when it is launched, launchStamp)
    created_at   when the record was made (zoned, microseconds)
    started_at   when the step started ("" when the writer did not say)
    performer    person_id, person_email, os_user, host
    code_version the commit of this code ("-dirty" with uncommitted changes)
    outputs      each file it wrote: path, bytes, mtime, artifact_id,
                 sha256 (when known)

  and, when the lab database is turned on here (labclient.Settings.Enabled),
  writes a bundle for it to the outbox (labclient.Outbox): the event, the files
  it read (inputs, with their ids when this computer knows them) and the
  files it wrote, each as storage root and path (labclient.Roots). Small files
  are hashed at once, large ones out of process (labclient.Hasher). Nothing is
  sent from here, and nothing here ever stops a step: a failure is a
  warning (LabCapture:Failed).

  The dataset's session id is kept in <Folder>/<Name>_labdb.json
  (sessionFile), written the first time something of the dataset is
  captured (or by copySessions for a copied session): the same session
  on every record, from every computer that reads that folder.

    r = LabCapture.processing(ds, kind, r, Name=Value)   % setProcessing calls it
    r = LabCapture.launchStamp(r)      % a sort record, at launch
    LabCapture.copiedSession(info)     % copySessions, per session copied
    tf = LabCapture.enabled()

  See also EphysDataset.setProcessing, labclient.Outbox, labclient.Bundles, labclient.Hasher, labclient.Roots.
```

</details>

##### LabCapture.analysisRun

```matlab
[id, info] = analysisRun(r, idx, opts)
```

Capture a run of figures (EphysAnalysisRunner.run) for the lab database: one analysis event.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `r` |  | *(required)* |  |
| `idx` | `(1,:) double` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Started` | `(1,1) datetime` | *(none: absent unless given)* |  |
| `Finished` | `(1,1) datetime` | *(none: absent unless given)* |  |
| `Outcome` | `(1,1) string` | `"finished"` | `mustBeMember(opts.Outcome, ["finished" "canceled" "failed"])` |
| `Error` | `(1,1) string` | `""` |  |
| `RunRecord` | `(1,1) string` | `""` |  |
| `Config` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  [ID, INFO] = LabCapture.analysisRun(R, IDX, Started=,
  Finished=, Outcome=, Error=, RunRecord=), after runner R ran
  its datasets IDX:
    inputs   the files the run read (each dataset's read ledger,
             DatasetOutputs.Reads), each by its id when the
             dataset's records name that file as it was read;
             one they do not name is an input this computer
             cannot name (listed when sent, never guessed)
    outputs  the report files, the run record and the figure
             files it wrote that lie under a storage root mapped
             here (the others listed in unrecorded_outputs); a
             file an earlier run here wrote at the same place
             with other bytes is replaced by it. A figure file
             kept from an earlier run (R.KeptFiles: on disk with
             Export.Overwrite off, not written by this run) is no
             output of it: listed in kept_outputs
  pipeline_name "ephys_analysis/figures", parameters the
  analysis config, the code and the machine, when it started
  and finished. Status "succeeded", or "failed": a run that
  did not finish (attributes.outcome "canceled", or "failed"
  with attributes.error, Error=: the run threw), and a run
  that finished having drawn no figure because every one it
  tried failed (Results rows "error", none "done"; outcome
  "finished"). attributes.figure_errors counts the "error"
  rows, so a run that drew some figures and failed others is
  "succeeded" and says how many failed. The event names a
  session only when the run covers one dataset. ID: the
  event's id ("" when nothing was captured: the database off
  here, or nothing read or written). Config= (an
  EphysAnalysisConfig; default [] = R.Config) is the config
  recorded as the parameters and config_name:
  EphysAnalysisRunner.run passes the one it started with,
  since R.Config may have changed while it ran.

  INFO says what was noted, for the run's Log: id, status,
  inputs and outputs (how many), unrecorded (the files left
  out for being under no storage root mapped here), kept (the
  kept figure files left out) and why ("" when noted, "off"
  while the database is off here, "nothing" when the run read
  nothing and wrote nothing under a mapped root).

  The output ledger (outputLedger) is read twice per run: once
  for every output's lookup, and once more just before it is
  written, to merge what another MATLAB here noted meanwhile;
  it is written once, after the record is in the outbox.
```

</details>

##### LabCapture.assignSubject

```matlab
assignSubject(folder, name, subjectId)
```

Note in the dataset's session file the database subject its session belongs to.

<details><summary>Help text</summary>

```text
  The folder and its name are not changed. "" goes back to the
  subject the folder name gives.
```

</details>

##### LabCapture.cleanedUp

```matlab
cleanedUp(R, method)
```

Note what runLocalCleanup did with the files it removed, for the lab database.

<details><summary>Help text</summary>

```text
  R: its result rows (Dataset, Folder, File, Bytes, Status, To,
  Replaced). A file a record of its dataset names (the
  manifest's processing outputs, or the session file's raw
  files), with the size the record gives: deleted or recycled,
  it is recorded as deleted (attributes.method); moved, its new
  place is a new file produced by the same event (its SHA-256
  taken there) and the old one is recorded as moved to it.
  Nothing when the database is off here.
```

</details>

##### LabCapture.codeVersion

```matlab
v = codeVersion(prov)
```

The commit of this code, "-dirty" when it had uncommitted changes; the release without git.

##### LabCapture.copiedSession

```matlab
copiedSession(info)
```

Capture a session copySessions copied: its recording, and its ePsych session.

<details><summary>Help text</summary>

```text
  INFO: dest (the session folder), subject, reader (the reader's
  kind), recording_time, recording_duration (seconds, NaN),
  source_dir, files (struct: path, sha256, is_epsych),
  epsych_file, epsych_time, epsych_trials, finished (datetime).
  Once per session folder: one captured before (its
  recording_event_id in the session file) is left as it was.
  Nothing when the database is off here.
```

</details>

##### LabCapture.copyOfSession

```matlab
copyOfSession(folder, name, sessionId, kind, eventId)
```

Note in a dataset's session file that its folder is a copy of session SESSIONID.

<details><summary>Help text</summary>

```text
  LabCapture.copyOfSession(FOLDER, NAME, SESSIONID, KIND, EVENTID):
  the folder's raw files are, byte for byte, those of a recording
  already in the database (labclient.Sync): the session file takes that
  session's id, and for KIND "recording" or "behavior" with
  EVENTID, that event as the one its raw files belong to. The id
  it had is kept as copy_of_session_from. The folder is not
  changed otherwise.
```

</details>

##### LabCapture.copyRecorded

```matlab
tf = copyRecorded(uid, src)
```

True when transfer UID's copy of SRC is noted (or SRC is a file no record names): SRC may go.

##### LabCapture.curation

```matlab
id = curation(ds)
```

Capture what phy changed in dataset DS's recorded sort, for the lab database (once per change).

<details><summary>Help text</summary>

```text
  ID = LabCapture.curation(DS) compares the files of the results
  folder of DS's sort record (Processing.sorting) with the
  versions recorded: the sort's outputs, then the curations of
  that sort since. When some changed or are new and phy saved
  there (EphysDataset.phyStatus "saved"), it captures one
  analysis event, pipeline_name "phy", finished when phy saved:
    inputs   the sort's files as recorded (their ids)
    outputs  the files phy changed or added, each changed one
             replacing the version before (replaces: a
             "replaced" disposition when sent)
  A file saved again with the same bytes is not a change. The
  attributes say who opened phy on the folder from the app
  (opened_by, from phyOpened; started_at is then that time), or
  "unknown"; the event's person is who records it here. The
  session file keeps the curation (curations), so the next look
  finds nothing new. ID is the event's id ("" when none).
  Nothing when the database is off here. EphysProject.refresh
  (a scan) calls it.
```

</details>

##### LabCapture.enabled

```matlab
tf = enabled(s)
```

True when records are to be kept for the lab database on this computer.

<details><summary>Help text</summary>

```text
  The shared client's own test (labclient.Sync.enabled: the
  settings say Enabled and CarasLabDB can be used), false while
  the labclient package is not on the path (LabBridge).
  Registers this toolbox's hooks with the client the first time
  it is true, so what is captured here can also be sent from here.
```

</details>

##### LabCapture.failure

```matlab
failure(ds, kind, opts)
```

Capture a step that failed, or was canceled while it ran: a failed event, no outputs.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `ds` | `(1,1) EphysDataset` | *(required)* |  |
| `kind` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Outcome` | `(1,1) string` | `"failed"` | `mustBeMember(opts.Outcome, ["failed" "canceled"])` |
| `Message` | `(1,1) string` | `""` |  |
| `Seconds` | `(1,1) double` | `0` |  |
| `Parameters` |  | `struct()` |  |
| `Provenance` |  | `[]` |  |
| `RunId` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  LabCapture.failure(DS, KIND, Outcome="failed" | "canceled",
  Message=, Seconds=, Parameters= (the step's settings, a
  struct), Provenance=). Nothing a failed step left on disk is
  registered. Nothing when the database is off here.
```

</details>

##### LabCapture.launchStamp

```matlab
r = launchStamp(r, opts)
```

Stamp a sort's record when it is launched: event_id, started_at, performer, code_version.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `r` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Provenance` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  Written into the run folder's sorting record with it, so the
  computer that settles the run records it under that id.
```

</details>

##### LabCapture.performer

```matlab
p = performer(s)
```

Who is doing the work here: person_id, person_email (as set up), os_user, host.

##### LabCapture.phyOpened

```matlab
phyOpened(ds, resultsDir)
```

Note in dataset DS's session file that phy was opened on RESULTSDIR from the app, by whom.

<details><summary>Help text</summary>

```text
  The person, login and computer, and when. LabCapture.curation
  names them as who opened phy when it records what phy saved
  there. Nothing when the database is off here.
```

</details>

##### LabCapture.processing

```matlab
r = processing(ds, kind, r, opts)
```

Stamp the record R of step KIND, list its outputs and, when enabled, capture it.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `ds` | `(1,1) EphysDataset` | *(required)* |  |
| `kind` | `(1,1) string` | *(required)* |  |
| `r` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `StartedAt` | `(1,1) datetime` | `NaT("TimeZone", "local")` |  |
| `FinishedAt` | `(1,1) datetime` | `datetime("now", "TimeZone", "local")` |  |
| `Outputs` |  | `[]` |  |
| `Inputs` |  | `[]` |  |
| `Provenance` |  | `[]` |  |
| `Capture` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  Called before R takes the place of ds.Processing.(KIND), so a
  file the earlier records list is known: one this step left as
  it was keeps its id, one it rewrote is a new file that
  "replaces" the old. A record that has an event_id (a sort's,
  from launchStamp) keeps it. Options:
  StartedAt (datetime, zoned), FinishedAt (datetime; default
  now), Outputs (paths; default the record's file / files /
  results folder), Inputs (paths; default by KIND),
  Provenance (the writer's ephysProvenance), Capture (false:
  only stamp it, for a record of files written earlier).
```

</details>

##### LabCapture.readSession

```matlab
[ses, found] = readSession(folder, name)
```

The dataset's session file as a struct (see session); FOUND false, and no id, when there is none.

##### LabCapture.session

```matlab
ses = session(folder, name, s)
```

The dataset's session file as a struct, written with a new session id when missing.

<details><summary>Help text</summary>

```text
  Fields: format, session_id, created_at, subject_id (the
  database subject a person assigned the session to, "" when
  the folder's own is meant; labclient.SubjectAssignDialog),
  recording_event_id, behavior_event_id, raw (the raw files as
  captured, labclient.Bundles items). A folder that cannot be written
  gives session_id "" (resolved when sent).
```

</details>

##### LabCapture.sessionFile

```matlab
f = sessionFile(folder, name)
```

The dataset's session file: &lt;FOLDER&gt;/&lt;NAME&gt;_labdb.json.

##### LabCapture.settings

```matlab
s = settings()
```

The shared client's settings (labclient.Settings.load), or switched-off ones while the package is missing.

##### LabCapture.transferred

```matlab
transferred(ds, b, X)
```

Note what an OutputTransfer did with dataset DS's files, for the lab database.

<details><summary>Help text</summary>

```text
  Called on every change of batch B of transfer X (the
  pipeline's BatchFcn). Once a batch is copied (a copy that is
  "done", or a move that is "copied"), each copy of a file the
  dataset's records name becomes a new file produced by the same
  event, with copied_from (its id, path and SHA-256); a copy into
  a file already there (IfExists "overwrite") says so. Once a
  move is "done", each source it removed is recorded as moved to
  its copy. A file no record names is not registered (counted).
  Nothing when the database is off here.
```

</details>
