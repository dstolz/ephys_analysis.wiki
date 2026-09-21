The **Clean up** tab frees local disk space once datasets are preprocessed. A raw recording, Kilosort4's filtered copy of it and the native engine's `.bin` are each about the size of the recording, and none of them is needed once the outputs are written. The tab lists every local file of the datasets, says which could go and why, and deletes the ones you keep ticked, after a confirmation.

It is not a pipeline step, and nothing in the config drives it. It acts on the datasets ticked on the [Project tab](Project-Tab) (all of them when none is ticked); the line at the top of the tab names them, e.g. `Acts on the 3 dataset(s) ticked on the Project tab (of 12).`

![Clean up tab after Preview](images/app-cleanup-tab.png)

## What can be removed

Tick the kinds of file to remove:

| Kind | Files | Removed only when |
| --- | --- | --- |
| **Raw recording files** | the recording files the [Copy tab](Copy-Tab) copied into the session folder, as listed in its `session_manifest.json` (for Open Ephys, everything under the Record Nodes) | the file's source, as recorded there, still exists **with the same size**, so the recording can be copied back. A recording not copied by the Copy tab has no known source and is always kept, as are the session files of an Open Ephys dataset that is one part folder of several |
| **Kilosort4's filtered copy of the recording** | `recording.dat` and `temp_wh.dat` in the dataset's `kilosort4` folder or its sorted-output folder | always. The sorted units do not need it; phy's trace view does |
| **Sorting input .bin (&lt;Name&gt;.bin + .json)** | the `.bin` and its sidecar that the native Kilosort4 engine sorts, in the output folder | always, as above. Never the data file of a binary-format recording |

**Always kept:** every pipeline output (extract, spikes, behavior, events, artifacts, the export files), the sorted output (the phy files), the dataset manifest, the copy record (`session_manifest.json`, the robocopy log), the Epsych2 session file, and any file not named above. Nothing on the source is touched.

Removing a dataset's raw recording means it cannot be run, viewed or scanned until it is copied back. The outputs already written are unaffected, so Review, the [Analysis app](Analysis-App) and anything that reads the output files keep working.

## Preview

**Preview** lists every file in the datasets' recording, output and sorting folders, one row each. It reads only file listings and the sources' sizes, and changes nothing.

| Column | Meaning |
| --- | --- |
| **Include** | ticked: the file is deleted by **Remove files...**. Every Remove row starts ticked. Keep rows cannot be ticked |
| **Action** | `Remove` or `Keep` |
| **Dataset**, **Subject** | the dataset, and its `SubjectID` from the [name pattern](Project-Tab#name-pattern-and-token-columns) (`(none)` when the name does not match) |
| **What** | what the file is, in words |
| **Size (MB)** | its size now |
| **File** | the full path |
| **Why** | why it is removed or kept. For a raw file, where its source copy is, or why it stays: not found at the source, a different size, no copy record |

Ticked Remove rows are tinted red and unticked ones grey. Raw files that are kept are tinted amber, since they are the ones you may have expected to go. Click a header to sort.

The line above the table totals both sides, e.g. `Would remove 214 file(s), 38.2 GB, from 3 of 3 dataset(s). 57 file(s), 1.4 GB, remain.` It adds how many removable files are unticked, and how many datasets keep their raw recording (see **Why**).

## Filtering and choosing files

The filters change only what the table shows. The tick of a hidden row stays as it was.

| Control | Effect |
| --- | --- |
| **Search (regexp)** | show only the files whose full path matches this regular expression, ignoring case: `\.rhd$`, `kilosort4`, `260914`. The field turns red when nothing matches |
| **Subject ID** | show only one subject's files, or **All subjects** |
| **Show the files that remain** | untick to hide the Keep rows |
| **All visible** | tick every Remove row shown |
| **None visible** | untick every row shown |
| **Only visible** | tick every Remove row shown and untick every hidden one: what you see is exactly what goes |
| **Invert visible** | flip the tick of every Remove row shown |

The line beside them counts the rows, e.g. `Showing 40 of 271 file(s); 38 ticked.` For example, to remove only one day's raw recordings: search for the date, press **Only visible**, then **Remove files...**.

## Removing

**Remove files...** deletes the ticked Remove rows of the preview as shown. First it asks, listing:

- what goes, by kind, with the number of files and their size;
- what remains;
- how many of the files to delete are ticked but hidden by the filters;
- when raw files are among them, that those datasets cannot be run, viewed or scanned until they are copied back.

Then:

- Each file is checked again just before it is deleted: it must still have the size the preview saw, and a raw file's source must still have it too. A file that fails is **skipped** and left in place.
- Files are deleted outright, not moved to the Recycle Bin, which would free no space.
- Each dataset that had files removed gets `<recording folder>/<Name>_cleanup.json`: what was removed and, for each raw file, where to copy it back from. A later clean up adds to it. See [File formats](File-Formats).
- The log under the table lists each file handled, and the preview is made again, so the table shows what is left. The status bar sums it up; files left in place also raise an alert.

**Remove files...** refuses while the pipeline, a copy or a Kilosort4 run is under way, since any of them may be using the files. Changing a kind to remove, or the dataset selection on the Project tab, discards the preview, and the button waits for a new **Preview**.

After raw files are removed, **Scan** the project again: those datasets are no longer recordings and drop out of it. To bring one back, copy it again on the Copy tab (with **If it exists** = `resume`, only the missing files are copied).

The kinds ticked and **Show the files that remain** are app preferences.

## From a script

The tab only shows and confirms. The rules are in two functions, which work the same without the app:

```matlab
P = EphysProject("D:\EPHYS\SUBJ-ID-1255");  P.refresh();
T = planLocalCleanup(P.Datasets, Remove=["sorter_copy" "bin"]);   % the preview: nothing is changed
T(T.Action == "remove", ["Dataset" "What" "Bytes" "File"])
R = runLocalCleanup(T);                                            % deletes the "remove" rows
R(R.Status ~= "removed", ["File" "Status" "Message"])              % anything left in place
```

`planLocalCleanup` returns one row per file (`Dataset`, `Folder`, `Action`, `Category`, `What`, `File`, `Bytes`, `Source`, `Reason`); `Remove` is a subset of `"raw"`, `"sorter_copy"`, `"bin"` (all three by default). `runLocalCleanup` deletes each row whose `Action` is `"remove"` and returns them with a `Status` (`removed`, `skipped`, `failed`) and a `Message`. To leave a file in place, set its `Action` to `"keep"` first.
