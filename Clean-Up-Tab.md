<!-- Generated from documentation/EphysPipelineApp.md ("## Clean up") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

# Clean up

Frees local disk space once datasets are preprocessed, or removes what chosen
preprocessing steps wrote so they can be run again. It is not a pipeline
step and nothing in the config drives it; it acts on the datasets selected on
the Project tab (the ticked rows, else all), which the top of the tab names:
`Acts on the 3 dataset(s) ticked on the Project tab (of 12).` A raw
recording, Kilosort4's filtered copy of it and the `.bin` Kilosort4 sorts are
each about the size of the recording, the Visualize tab's envelopes up to about
170 MB per signal shown, and the outputs need none of them. The
tab lists every local file of the datasets, says which could go and why, and
removes the ones left ticked, after a confirmation.
The rules live in [`planLocalCleanup`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/planLocalCleanup.m) and
[`runLocalCleanup`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/runLocalCleanup.m), which can be called
without the app:

```matlab
P = EphysProject("D:\EPHYS\SUBJ-ID-1255");  P.refresh();
T = planLocalCleanup(P.Datasets, Remove=["sorter_copy" "bin"]);   % the preview: nothing is changed
T(T.Action == "remove", ["Dataset" "What" "Bytes" "File"])
R = runLocalCleanup(T);                                            % deletes the "remove" rows
R(R.Status ~= "removed", ["File" "Status" "Message"])              % anything left in place
```

`Remove` takes `"raw"`, `"sorter_copy"`, `"bin"` and `"envelope"` (the
default) and the step names below. Set a row's `Action` to `"keep"` to leave its file in
place; `Method="recycle"` or `Method="move", Destination=` choose how the
files go. For a move, [`cleanupMoveTargets`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/cleanupMoveTargets.m)
previews where each file would land and what is already there, and
`IfExists=` (`"skip"`, `"overwrite"` or `"version"`) says what to do then:

```matlab
M = cleanupMoveTargets(T, "E:\removed", IfExists="version");   % nothing is changed
[T.File(M.Taken ~= "") M.Taken(M.Taken ~= "")]                    % the files already there
R = runLocalCleanup(T, Method="move", Destination="E:\removed", IfExists="version");
```

![The Clean up tab after Preview](images/app-cleanup-tab.png)

**Free space (the outputs stay)**, each with its own tick box, all ticked by default:

| Kind | Files | Condition |
| --- | --- | --- |
| Raw recording files | the recording files the Copy tab copied into the session folder (for Open Ephys, everything under its Record Nodes), as listed in its `session_manifest.json` | each file's source, as recorded there, still exists **with the same size**. A recording not copied by the Copy tab has no known source and is always kept, as are the session files of an Open Ephys dataset that is one part folder of several |
| Kilosort4's filtered copy of the recording | `temp_wh.dat` under the dataset's `kilosort4` folder or its sorted-output folder | none; the sorted units do not need it, phy's trace view does |
| Sorting input .bin | the dataset's `BinFile` (`<Name>.bin`, or `<Name>_ks4.bin` beside a binary-format recording's own `<Name>.bin`) + its `.json` in the output folder (or in the Sorting tab's **Bin folder**, `Sorting.BinDir`, when one is set; only these two files are listed there, not the folder), written by `toBin` for Kilosort4 to sort | never the data file of a binary-format recording |
| Visualize's envelopes | `<Name>_envelope_<what>.dat` in the output folder: the min / max of each signal the [Visualize](Visualize-Tab#visualize) tab has shown ([Signal envelope](File-Formats#signal-envelope-name_envelope_whatdat)), and a build's leftover `<Name>_envelope_<what>.dat.<token>.partial` | none for a finished one: a display cache, built again when the tab next shows the signal. A partial file goes only once it is an hour old (a build MATLAB left); a newer one may be being written, by this app or another MATLAB, and is kept |

**Remove what a preprocessing step wrote**: one tick box per step that writes
files, none ticked by default. Everything the step wrote goes, to run it again
or drop it:

| Step | Files |
| --- | --- |
| Sorting | the whole sort run folders, `kilosort4` and `si_<sorter>` for each SpikeInterface sorter (the sorted units with their phy curation and unit notes, run files, logs, the sorter's copy of the recording) and `<Name>.bin` + `.json`. A sorted-output folder chosen by hand (Sorting tab, **Use folder...**) was not written by the step and is kept |
| Signals | the derived-signal `.mat` files (`<Name>_extract*.mat`) |
| Spikes | the spikes `.mat` (`<Name>_spikes.mat`) |
| Behavior | `<Name>_behavior.mat` and the digital events cache `<Name>_events.mat` |
| Artifacts | the artifact-interval cache `<Name>_artifacts.json` |
| Export | the NWB file (`<Name>.nwb`) and its nwbinspector report (`<Name>_nwbinspector.json`) |

A `.mat` output is recognized by the variables it holds (as `DatasetOutputs`
does), so outputs with a configured suffix count too, and the config's
Signals, Spikes and Export output folders are searched for the datasets'
outputs. Unfinished outputs that a failed write left (`~<name>.partial.mat`)
go with their step. The probe step writes no file. What the dataset manifest
records (probe, exclusions, manual artifact periods, trial pairing) is not a
file and stays.

**Always kept**: the outputs of the steps not ticked, the dataset manifest,
the copy record (`session_manifest.json`, the robocopy log), the Epsych2
session file, the clean-up record, the files another recording wrote into a
shared output folder (a `.mat` whose provenance names another dataset or
recording folder, see [DatasetOutputs](https://github.com/dstolz/ephys_analysis/blob/main/documentation/DatasetOutputs.md#discovery); the
`.bin` and the `kilosort4` folder when the `.bin`'s sidecar names another
recording folder) and any other file. Nothing on the source is touched.

**Removed files go**, a choice that applies to the preview as it is
(changing it keeps the preview):

| Choice | What happens |
| --- | --- |
| Delete permanently (default) | deleted for good: the space is free at once |
| Move to the Recycle Bin | each file goes to the Recycle Bin of its drive, from where it can be restored; the space is freed only when the bin is emptied. Windows keeps a file there only on a local fixed drive whose bin is not set to remove files at once, and only when the file fits the bin's **Maximum size** (the bin's Properties; by default about 5% of the drive); otherwise it would delete the file for good without asking, so such a file is **skipped** instead. Afterwards each file is looked up in the bin, and one not found there is reported. Windows only |
| Move to a folder | each file goes to `<folder>\<dataset key>\<its path in the dataset's recording or output folder>`, so a dataset keeps its layout (the `kilosort4` folder included). **If a file is already there** decides what happens when that place already holds a file (below). Between drives a file is copied, the copy's size checked, and only then the local file deleted. The folder may not be inside the project or output root, where a scan would find the files again |

For a move, the preview checks the folder: the files already there are
listed in an extra **In the folder** column (with the size and date of the
file there) and counted in the line above the table. **If a file is already
there** says what the move does with them:

| Choice | What happens |
| --- | --- |
| Skip it (it stays here) (default) | the file is not moved: it stays where it is, and the one in the folder is left as it is |
| Overwrite the one there | the file replaces the one in the folder. The one there is first renamed aside and deleted only once the new one is in place; if the move fails it is put back. A folder of the file's name is never replaced: that file is skipped |
| Keep both: new version folder | every file of that dataset goes to a new folder `<folder>\<dataset key>_v2` (or `_v3`, ..., the first that does not exist) instead, keeping its path, so a set of files such as a `kilosort4` folder stays whole and nothing in the folder is touched. Only the datasets with a file already there get a version folder; it depends on the files ticked, so unticking the files that are there sends the rest to `<dataset key>` again |

Of two files that would land on the same place only the first goes. The
folder is checked when you press **Preview**, change the method, the folder
or this choice, and again just before the confirmation; the move itself
checks it once more as it starts (`cleanupMoveTargets`).

- **Preview** lists every file in the datasets' recording, output and sorting
  folders, one row each: **Include** (ticked: the file goes; every Remove row
  starts ticked, and Keep rows cannot be ticked), **Action** (Remove / Keep),
  Dataset, Subject (its `SubjectID` from the
  [name pattern](Project-Tab#name-pattern-and-token-columns)), Date (the day it was
  recorded: the recording's start, else the date in the name), What, Size (MB),
  File and **Why** (for a raw file, where its source copy is, or why it is
  kept: not found at the source, a different size, no copy record; for a
  step's file, that the step's output is selected). Remove rows come first,
  largest first; ticked ones are tinted red and unticked ones gray, and raw
  files that are kept are tinted amber. For a move, the **In the folder**
  column says what the folder holds at each file's place (*Already there
  (1.2 GB, 2026-10-01 14:03)*, or a folder of that name) and what the move
  would do: *skipped, it stays here*, *overwritten*, or *this one goes to the
  new version folder `<dataset key>_v2`*; the other files of a dataset that
  gets a version folder say *Goes to the new version folder ...*. The ticked
  files that would not simply land in their place are tinted lavender. A
  click on a header sorts the rows instead, and that sort is kept for every
  preview and the next session; right-click → **Clear sort** returns to this
  order ([Sorted tables](App-Overview#sorted-tables)). Each row is mapped to its file
  in the plan, so a tick reaches its own file in any order. The
  line above the table totals both sides: *Would remove N file(s), X GB,
  from K of M dataset(s). N file(s), Y GB, remain.*, and adds how many
  removable files are unticked, how many datasets keep their raw
  recording (see **Why**) and, for a move, how many of the files are
  already in the folder and what happens to them (or *None of them is in
  the folder yet*). Previewing reads file listings, the
  outputs' variable names and the sources' sizes only.
- The filters change only what the table shows; a hidden row keeps its tick.
  **Search (regexp)** shows the files whose full path matches a regular
  expression, ignoring case (`\.rhd$`, `kilosort4`, `260914`; the field
  turns red when nothing matches), **Subject ID** one subject's files, and
  **Show the files that remain** hides or shows the Keep rows. **All
  visible** ticks every Remove row shown, **None visible** unticks every row
  shown, **Only visible** ticks every Remove row shown and unticks every
  hidden one (what you see is what goes), and **Invert visible** flips the
  ticks of the Remove rows shown. The line beside them counts the rows:
  `Showing 40 of 271 file(s); 38 ticked.` To remove one day's raw
  recordings, say: search for the date, press **Only visible**, then the
  button below.
- **Delete files...** / **Recycle files...** / **Move files...** (the button
  follows the choice) acts on the ticked Remove rows of the preview, after a
  confirmation that says how the files go (for a move, after checking the
  folder again: how many are already there and what happens to them), lists what goes by kind or step
  with its size and what remains, says how many of them are ticked but
  hidden by the filters, and warns when phy curation or unit notes go with a sorting
  (curation only when phy wrote the labels: a `cluster_group.tsv` with the
  header `cluster_id<TAB>group`, not Kilosort4's copy of its own) and, when
  raw files are among them, that those datasets cannot be run,
  viewed or scanned until they are copied back. Changing a tick box or the
  dataset selection discards the preview, so the button waits for a new
  Preview. It refuses while the pipeline, a copy or a Kilosort4 run is under
  way. A progress dialog follows the files; its **Cancel** leaves the files
  not yet handled in place.
- Each file is checked again just before it is removed: it must still have
  the size the preview saw, and a raw file's source must still have it too; a
  file that fails is **skipped** and left in place.
- Folders that the removal leaves empty go too, up to the dataset's recording
  or output folder, so removing the Sorting step's output leaves no
  `kilosort4` folder behind.
- Each dataset that had files removed gets `<Folder>/<Name>_cleanup.json`
  (see [Files on disk](File-Formats#clean-up-record)): what was removed,
  how, where it went and, for raw files, where to copy them back from. The
  log under the table lists each file handled. The datasets' manifests are
  rewritten (they record the sorting and `.bin` on disk), the Datasets table
  and the Review tab follow, and the preview is made again.
- After raw files are removed, **Scan** the project again: those datasets are
  no longer recordings and drop out of it. Their outputs are unaffected, so
  the Review tab, the analysis app and anything else that reads the output
  files keep working. To bring a recording back, copy it again on the
  [Copy](Copy-Tab#copy) tab: with **If it exists** = `resume` only the missing files
  are copied.

The tick boxes, **Removed files go** with its folder and **If a file is
already there**, and Show the files that remain are preferences.

---
