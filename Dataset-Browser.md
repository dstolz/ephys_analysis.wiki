<!-- Generated from documentation/DatasetBrowser.md ("## Opening it", "## The window", "## Preferences", "## Errors and warnings") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

<!-- toc -->
**Contents**

- [Opening it](#opening-it)
- [The window](#the-window)
  - [The filter](#the-filter)
  - [The table](#the-table)
  - [The settings form](#the-settings-form)
  - [Downsampling the signals](#downsampling-the-signals)
  - [Shanks and channels](#shanks-and-channels)
  - [Event & trial definitions](#event--trial-definitions)
  - [Compute](#compute)
  - [Raw Data](#raw-data)
  - [The post-processing script](#the-post-processing-script)
  - [The progress strip](#the-progress-strip)
  - [When a dataset gives nothing](#when-a-dataset-gives-nothing)
  - [Workers](#workers)
- [Preferences](#preferences)
- [Errors and warnings](#errors-and-warnings)

<!-- /toc -->

# Opening it

```matlab
B = DatasetBrowser("D:\EPHYS");           % scans the project and shows the window
B = DatasetBrowser();                     % the root of the last session (preference Root)
B = DatasetBrowser(root, Settings="ofc_hit_depth.json", Filter=struct('Tags', "ofc"));
B = DatasetBrowser(root, Visible=false);  % no window (scripts, tests)
B = DatasetBrowser(root, Scan=false);     % only read the result file: B.Result, no scan
```

`root` is an `EphysProject` root, or a copy of its output root. The options:

| Option | Meaning |
| --- | --- |
| `NamePattern` | the project's name pattern, from which each dataset's subject and date come. Default: the result file's, else the last one used, else `EphysDataset.DefaultNamePattern` |
| `OutputRoot` | the project's output root (`""`: outputs beside the recordings) |
| `Recordings` | Open Ephys sessions with several recordings: `"concatenate"` (default), `"separate"` or `"single"` |
| `Settings` | the settings of `epochMatrix`: a struct, or a `.json` settings file ([Settings](Dataset-Browser-Scripting#settings)) |
| `Filter` | a struct of `setFilter`'s options |
| `ResultFile` | default `<root>\DatasetBrowser_results.mat` |
| `Visible` | `false`: no window shows |
| `Scan` | `false`: only restore the result file, without touching the share |
| `Workers` | the process workers **Compute** and `forEach` use ([Workers](#workers)). Default: all workers of a process pool already open, else the last one set, else 0 |

While the window opens, a small startup window (the name, the version with the
commit's date and time, whether a newer version is on GitHub, and a progress bar;
[`AppSplash`](App-Overview#launching)) shows the steps above all other windows: the window is built hidden, the last session restored and
the root scanned, then the browser appears. `Splash=false` starts without it
(the default with `Visible=false` and under `-batch`).

`B.OnTop` (the **Keep on top** checkbox) is settable at any time; its default is the last one set, else `false`.

On opening, the ticks, filter, settings and result saved in the result file
are restored, unless the options set them. With no saved state, the first scan
ticks what the filter shows. A root that cannot be reached raises
`DatasetBrowser:NoRoot`.

# The window

The window (1380 x 860 pixels, its position remembered) has a **File** menu,
a **Cache** menu, a **Help** menu and four rows.

The **File** menu holds the [settings files](Dataset-Browser-Scripting#settings):

| Item | Does |
| --- | --- |
| **Load settings...** (Ctrl+O) | reads a settings file (`B.loadSettings()`) |
| **Recent settings** | the last 10 settings files loaded or saved, newest first (`B.RecentSettings`, preference `RecentSettings`); one that no longer exists stays listed, grayed, with *(not found)*. **Remove from list** drops one file from the list (`B.removeRecent(file)`), **Clear list** drops them all (`B.clearRecent()`); the files themselves stay |
| **Save settings** (Ctrl+S) | writes the settings to the settings file (`B.SettingsFile`, the one last loaded or saved, named above the form); with none yet, it asks for one as **Save settings as...** does (`B.saveSettings()`) |
| **Save settings as...** | writes the settings to a file picked in a dialog (`B.saveSettingsAs()`) |
| **Export compute script...** | writes a script that computes these settings on the ticked datasets without the window ([Export a script](Dataset-Browser-Scripting#export-a-script); `B.exportScript()`) |
| **Close** | closes the window, as its close button does |

The **Cache** menu says what is kept between runs, so a change of settings
reads and computes as little as it can ([Caching](https://github.com/dstolz/ephys_analysis/blob/main/documentation/DatasetBrowser.md#caching); `B.Caching`,
preference `Caching`). Each item with a check mark is on or off; all are on
but **Keep data loaded by Raw Data**:

| Item | When on | `B.Caching` field |
| --- | --- | --- |
| **Reuse computed results** | a dataset whose results for these settings are kept is not computed again. Off: every **Compute** (and `forEach`) computes every ticked dataset again | `Results` |
| **Keep results of earlier settings** | each dataset keeps the results of its last 5 settings, so going back (Hit, Miss, then Hit again) computes nothing. Off: only the last settings' results are kept | `Earlier` |
| **Save computed results in the result file** | the results go into the [result file](Dataset-Browser-Scripting#the-cache-and-the-result-file), so they are there after a restart. Off: a smaller file, and the results are computed again after a restart | `SaveResults` |
| **Keep loaded spike data in memory** | the spike times and units read from disk stay in memory | `Spikes` |
| **Keep loaded signals in memory** | the LFP, MUA, SPIKE and AUX signals read from disk stay in memory (up to GBs per dataset) | `Signals` |
| **Memory for loaded data** | a submenu: 1, 2, 4, 8, 16, 32 or 64 GB, the most the loaded data may take (default: a quarter of the computer's memory) | `LimitGB` |
| **Keep data loaded by Compute** | **Compute** keeps what it reads | `Compute` |
| **Keep data loaded by Raw Data** | **Raw Data** and **Trials Only** keep what they read (off by default: `B.Sessions` holds those data already) | `RawData` |
| **Keep data loaded by scripts (forEach)** | a script's `B.forEach` keeps what it reads | `Scripts` |
| **Compute here while the data fit (not on workers)** | with [Workers](#workers), **Compute** and **Raw Data** read the datasets here until the memory is full, so the data stay for the next run | `Here` |
| **Loaded: 1.2 GB in 12 datasets** | (grayed) what the loaded data take now | |
| **Clear loaded data** | frees that memory; the next run reads from disk (`B.clearLoadedData()`) | |
| **Forget all computed results** | drops every dataset's kept results, for every setting (`B.forget()`) | |

The **Help** menu:

| Item | Does |
| --- | --- |
| **Help for DatasetBrowser** | opens this page's wiki page (`Dataset-Browser`) in the browser |
| **Keyboard shortcuts and right-click menus** | a small window that lists the keys (Ctrl+O, Ctrl+S), what a click on the table does and what its right-click menu does (`B.showShortcuts()`) |
| **Documentation home** | opens the wiki's front page |
| **About DatasetBrowser** | shows the version of the code (release number, git commit, branch, date, uncommitted changes), the MATLAB release, the last commit of `DatasetBrowser.m`, `epochMatrix.m` and `DatasetRuns.m`, the versions of the result file and of the cache, and the root, the number of datasets found and the settings file. **Copy** puts the text on the clipboard, for an issue; `B.aboutText()` returns the part particular to the browser |

The rows:

1. **Project root** (a field and **Browse...**) and **Pattern**, with **Scan**.
   **Scan** lists the root's datasets. It reads each one's outputs and tags
   but loads no dataset. The **Root** of a new scan takes that root's own
   result file, when the result file follows the root. **Keep on top**
   (`B.OnTop`, preference `OnTop`) holds the window above the other windows.
2. On the left, the filter, the count and the datasets table. On the right,
   the **Settings** panel.
3. The progress strip.
4. The status line.

## The filter

The filter only chooses which datasets the table shows. A hidden dataset keeps
its tick. Several terms are combined with AND. It is
[`datasetFilter`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/datasetFilter.m), the same filter, with the same
controls, as the analysis app's [Data tab](Analysis-App#data-tab). (There
**Search** is applied on Enter or leaving the field, not as you type.)

| Control | Effect |
| --- | --- |
| **Subject** | *(any)*, a subject from the list (the subjects in use), or several typed, comma-separated. `*` and `?` are wildcards; case is ignored; a term must match the whole subject. Any other character, a regular-expression one such as `.` or `(`, stands for itself |
| **not** (after Subject) | leave these subjects out (the same matching) |
| **Search** | words separated by spaces. Every word must appear, case ignored, in the dataset's name, key, subject or tags. The table follows as you type |
| **Tags**, *any of* / *all of* | *(any)*, a tag from the list (the tags in use), or several typed, comma-separated: the datasets with at least one of them, or with every one. A term that is no valid tag matches nothing |
| **not** (after Tags) | leave out the datasets holding any of these tags. A dataset with no tags is never left out by it |
| **Tick shown only** | tick the datasets shown and untick those the filter hides |
| **Untick all** | untick every dataset, shown or hidden |

The line above the table reads *showing 12 of 34 (3 ticked hidden) · 9 ticked*.

## The table

Click a header to sort; the sort is remembered (preference `Sort`). The
right-click menu has **Open manifest viewer**, **Edit tags...**, **Edit tags
(ticked)...**, **Clear sort**, **Forget cached (ticked)** and **Details of the
last run...** (a one-line hint under the table says so). Clicking a row makes
it the dataset the form's lists are read from; clicking its **Tags** cell
edits its tags ([Editing tags](#editing-tags)).
**Open manifest viewer** (also **File → Open manifest viewer**) shows that
dataset's manifest in a `ManifestViewerApp` window; `B.viewManifest(KEY)` does
the same for the dataset with that key and returns the viewer. A dataset
without a manifest on disk is named in the status line.

| Column | Shows |
| --- | --- |
| **Use** | tick to include the dataset in **Compute**; the only column you can edit |
| **Name**, **Key** | the dataset's name and its project key |
| **Subject**, **Date** | from `subjectAndDate`, the same function and inputs `epochMatrix` uses, so the table and `R.rows` agree: the subject from the name pattern; the date is the acquisition date (the day the recording started) when known, else the date in the name |
| **Tags** | the manifest's tags; click the cell to edit them |
| **Units**, **Detected**, **Behavior** | a check mark when the sorting, the spikes file or the behavior file exists |
| **Signals** | the derived signals the dataset has (`LFP`, `MUA`, `SPIKE`, `AUX`) |
| **Cached** | the dataset's part for the current **Data** and settings: `✓ 62 units` (kept and current; the units, or for signals the channels, the dataset adds to the result: one matrix row each, so `✓ 8 channels` for signals), `skipped: no sorted units` (nothing to compute, with the reason; kept so), `error` (the last **Compute** failed on it with these settings and outputs: tried again next time), `old` (kept, but either the settings or the stamp of the dataset's output files differ: computed again next time), or blank. A `skipped` or `error` cell is in red text; **Details...** has the whole message. With several kinds of **Data** ticked: `✓ 62 units, 32 LFP` once every kind is kept and current (a kind the dataset lacks reads `AUX skipped`), `old` when one kind is, `skipped: <reason>` when all are, else blank. The whole row is tinted to match: pale green (cached), pale yellow (`old`), pale red (`skipped` or `error`), none (blank) |

### Editing tags

The browser edits the tags it filters by, so a group can be tagged where it
is picked. The tag window is the pipeline app's (`TagDialog`):

| To tag | Do this |
| --- | --- |
| one dataset | click its **Tags** cell: the window shows its tags; pick from the tags in use or type new ones (`cohort-3, pilot`), **OK** |
| several | select their rows (click, Shift+click, Ctrl+click), right-click the table: **Edit tags...**; then **Add to all** or **Remove from all** |
| the ticked datasets | right-click the table: **Edit tags (ticked)...** (filter, **Tick shown only**, then tag them all) |

**OK** writes each new set into the dataset's manifest (`<Name>_manifest.json`,
the one the Tags column reads; for outputs copied to another disk, the copy
beside them) with [`writeManifestTags`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#dataset-manifest):
only the manifest's `tags` and `updated` change, and no recording is needed.
The table, the tag filter's lists and the sources already loaded follow at
once, and the status line says what was done (*Tagged 3 datasets: added
cohort-3.*). **Cancel** writes nothing. A dataset an **Add** would take past 12
tags either cancels the whole edit or is left out, as the window's policy
says (kept for the session). The pipeline app, open on the same datasets,
reads the new tags back the next time it writes their manifests.

`B.editTags(KEYS)` opens the window on those datasets and returns it (no
`KEYS`: the rows selected, else the clicked row's dataset); its methods
(`pick`, `addTyped`, `setMode`, `setPolicy`, `ok`, `cancel`) drive it as the
clicks do. From a script, `B.setTags(KEYS, Set=, Add=, Remove=)` changes them
without a window:

```matlab
B.setFilter(Search="SUBJ-ID-1255");
B.setTags(B.Shown, Add="cohort-3");               % add to each
B.setTags("SUBJ-ID-1255_260101", Remove="pilot");  % by key or name
B.setTags(B.Selected, Set=["ofc" "perceptual_training"]);   % the whole set
```

`Set` (the whole set; `""` for none), then `Add`, then `Remove`; tags are a
string array, a cellstr or text separated by commas. Every new set is checked
first and nothing is written unless all fit (`TagSet:Invalid`,
`TagSet:TooMany`, the dataset named); a manifest that cannot be written is
named in `DatasetBrowser:TagsNotWritten` after the others are written.
`OnChange` gets `"tags"`.

A tag edit changes the manifest, which counts in each dataset's stamp
(`outputsStamp`): until the next **Scan** the retagged datasets stay cached;
after it their parts read `old` and **Compute** works them out again, as after
a tag edit in the pipeline app (from the [loaded data](https://github.com/dstolz/ephys_analysis/blob/main/documentation/DatasetBrowser.md#loaded-data), which a
tag edit keeps). **Compute** takes the new tags into `R.rows`
and `R.name` at once.

### Editing variables

A dataset's [variables](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#variables) (a probe depth, a dose)
show in the **Variables** column. A click on a cell opens the variable
window (`VariableDialog`) on that dataset; right-click the table, **Edit
variables...** for the rows selected (else the clicked one) or **Edit
variables (ticked)...**. The window has a row per dataset and a column per
variable (see the [pipeline app](Project-Tab#dataset-variables));
**OK** writes each changed dataset's set to its manifest
(`writeManifestVariables`), the table and the sources loaded follow, and the
status line says what changed. Only the latest values are kept; the
manifest notes when each variable changed. Every row of `R.rows` carries its
dataset's values, a `var_<name>` column each.

`B.editVariables(KEYS)` opens the window and returns it; its methods
(`newVariable`, `setLabel`, `setValue`, `fillColumn`, `ok`, `cancel`, ...)
drive it as the clicks do. From a script:

```matlab
B.setVariables(B.Shown, Name="probeDepth", Value=1200, Label="Probe Depth", Units="µm");
B.setVariables("SUBJ-ID-1255_260101", Name="probeDepth", Value=1350);   % by key or name
B.setVariables(B.Selected, Remove="probeDepth");
```

A request that changes nothing writes nothing; a bad name or value errors
before anything is written (`DatasetVariables:BadName`, `:BadValue`); a
manifest that cannot be written is named in
`DatasetBrowser:VariablesNotWritten`. `OnChange` gets `"variables"`. As a
tag edit, a variable edit changes the manifest and so each dataset's stamp.

## The settings form

The right panel holds the settings of `epochMatrix`: **Data** above three
tabs, **Event**, **Trials** and **Measure**. Every edit is merged into the
whole settings struct and checked by `epochMatrixSettings`; an edit that does
not fit is undone and its reason shown in the status line. Above **Data**,
*Settings file* names the file **File > Save settings** writes (its full path
in the tooltip). A [settings file](Dataset-Browser-Scripting#settings) holds every field, also those
the form does not show.

The **Event** and **Trials** tabs are the analysis app's own controls
(`AlignControls`, the Alignment tab's Event reference, Epoch window and Trial
selection), so they offer the same fields and behave the same; see
the [Alignment tab](Analysis-App#alignment-tab) for each one. The window is always
fixed (`epochMatrix` takes no other mode), so the browser hides the window's
mode and its stop event.

| Control | Sets |
| --- | --- |
| **Data** | `data`: a box per kind, `units`, `detected`, `LFP`, `MUA`, `SPIKE` and `AUX`; tick one or more ([Several kinds of data](https://github.com/dstolz/ephys_analysis/blob/main/documentation/DatasetBrowser.md#several-kinds-of-data)). Only the blocks of the **Measure** tab that apply are on |
| **Data**: **Downsample...** | `signal.downsample`: a rate per signal in the *Downsample signals* window (also `B.editDownsample()`); see [Downsampling the signals](#downsampling-the-signals). Amber while any signal has a rate |
| **Event** tab: **Event reference** | `ref`: **Line**, **Edge**, **Which** and **n**, **Scope**, **Offset (s)**, **Length (s)**, **Stitch gaps (s)** and **Refractory** (`stitchGapSec`, `refractorySec`: [stitching and the refractory period](Analysis-Configs#stitching-and-the-refractory-period)), **Time range (s)**, **Shift by** and its unit, and **Sequence** |
| **Event** tab: **Sequence** **Edit...** | `ref.sequence` and `ref.alignStep` in the *Event sequence* window: any number of steps, each *followed by* or *not followed by* a line's onset or offset (its **n**, **Within (s)**, **Min / Max length (s)**, **Stitch gaps (s)**, **Refractory (s)**), and **Align to** the start or any *followed by* step (aligned to the start, the steps are conditions only). For example *Trial offset then Trough onset*: the first Trough onset after each trial ends. **Apply** checks the steps |
| **Event** tab: **Epoch window** | `window`: **Pre (s)**, **Post (s)**, seconds from the event (a negative **Pre** is before it; a hint under the two says so) |
| **Event** tab: **Epoch Diagram** | opens the *How the epochs are cut* window (`EpochDiagram`, also `B.showEpochs()`) for the dataset the lists come from: the lines, each event picked, the sequence, the windows and the trials kept or dropped. It is redrawn on every settings edit and row click until closed, and closes with the browser |
| **Trials** tab | `selection`: **Filter** (an expression over the trial columns, e.g. `Depth > 0 & ~FA`; **?** lists the columns, words and functions), **Response**, **Pairing** (`pairingFlags`), **Group by** and **and** (one or two trial parameters), **Order**, **Max groups**, **Artifacts** (`excludeArtifacts`, at least `minArtifactSec`) |
| **Trials** tab: **Epochs per group** | opens the *Epochs per group* window (`EpochGroupCounts`, also `B.showGroupCounts()`) for the dataset the lists come from: see [Epochs per group](#epochs-per-group). It is redrawn on every settings edit and row click until closed, and closes with the browser |
| **Measure** tab: **Normalize**, **Baseline (s)**, scope | `normalize`: `method`, `baseline` and `scope` (*per row* or *per group*); see [Normalization](Dataset-Browser-Scripting#normalization). A change normalizes the result again in place and computes nothing. Off for measure `auroc` (unless a signal is ticked too); **Baseline (s)** only for the methods that use it |
| **Channels** tab | **Shanks** and **Channels**: `units.shanks` and `units.channels` for `units` and `detected`, `signal.shanks` and `signal.channels` for a signal (blank = all; both with several kinds), also picked by clicking the probe; see [Shanks and channels](#shanks-and-channels) |
| **Measure** tab: **Spikes** block | **Merge neighboring sites** (`units.merge.enabled`, `detected` only), **Measure**, **Bin (ms)** (`binSec`, in seconds, in a script), **auROC baseline (s)** (with measure `auroc`), **Unit classes** (`units.classes`, `units` only: a box each for `su`, `mua`, `uns` and `noise`, `EphysAnalysisConfig.UnitClasses`; tick `su` alone for single units only; none ticked, or all, is every class, `[]`. A class the settings hold that has no box, such as `other`, is named beside the boxes and kept when a box is ticked or unticked; detected channels are all `det` and have no classes) |
| **Measure** tab: **Signals** block | **Baseline (s)**, **Statistic**, **Detrend**, **Rectify**, **Magnitude (AUX)** |
| Above **Compute**: **Keep single trials, not just averages** | `keepEpochs`: the result also keeps every epoch before the average ([Each epoch](Dataset-Browser-Scripting#each-epoch-repochs)), which `B.showRasters` draws ([Trial rasters](Dataset-Browser-Scripting#trial-rasters)). Every kind of **Data** |

The form does not show every field (the unit quality and response tests, the auROC
section, the selection's explicit trial rows, and an interval length or time
range of a stop event). Load a settings file or assign `B.Settings` for
those; an edit in the form keeps them.

The line and parameter lists (**Line**, **Shift by**, **Group by**, and the
lines the *Event sequence* window offers) come from one dataset's source: the
clicked row's, else the first ticked dataset's. A value typed or loaded that
this dataset lacks stays.

### Epochs per group

**Epochs per group**, under the **Trials** tab, opens a window that counts
the epochs of one dataset (the clicked row's, else the first ticked) by
group, cut as **Compute** cuts them (`epochTable` with the **Event** and
**Trials** tabs' settings). With **Group by** *Depth*, it shows how many
epochs, and trials, each depth gives. Top to bottom:

- the count, as the analysis app's [Alignment tab](Analysis-App#alignment-tab)
  words it: *"N epochs from M of T trials in G groups (scope)"*, with the
  events dropped and why; or, in red, why there are none;
- **Show the epochs Pairing and Artifacts exclude** (off by default): each
  bar then counts the epochs of every pairing flag, with or without an
  artifact, and stacks on the kept epochs those the **Pairing** selection
  leaves out (gray) and those an artifact period excludes (red);
- a bar per group in the group colors the figures use, in the selection's
  group order, its count on top (the Alignment tab's bars);
- a table, a row per bar: **Trials** (the trials the selection keeps in the
  group), **Epochs** (the epochs they give, the ones **Compute** averages)
  and, with the excluded shown, **Pairing excludes** and **Artifacts
  exclude**.

The window stays above the browser, follows every settings edit and row
click, and closes with the browser. What it drew is on the window object
(`B.CountsWindow`): `Counts` (the table), `Groups` (`epochTable`'s groups),
`Summary`, `Message`.

**The Data boxes and the two blocks.** **Data** chooses what is computed,
and with it which block of the **Measure** tab applies:

- `units` (the sorted units of the sorting folder) and `detected` (the Spikes
  step's threshold detections, one train per channel) use the **Spikes** block.
  The result is a rate, a count or an auROC per bin.
- `LFP`, `MUA`, `SPIKE` and `AUX` (derived signals) use the **Signals**
  block. The result is the group mean or median of each channel.

The controls of a block no ticked kind uses are off. A note above the boxes
counts, for each kind ticked, the ticked datasets that cannot give it (*3 of
12 ticked lack LFP (skipped)*, *2 of 12 ticked have no sorting*). A change to
a setting of the other block leaves the kept parts of this **Data** valid.

**Several kinds of data.** Tick more than one box (`B.Settings.data` is then a
string row, e.g. `["units" "LFP"]`, kept in that order) to compute or load
them together, with one event, window, trial selection and normalization:

- **Compute** computes each kind on its own, as `epochMatrix` computes one
  kind at a time (`epochMatrixSettings(S, Kind="LFP")` gives that kind's
  settings), each with its own kept parts. `B.Results` holds a result per
  kind, by kind (`B.Results.units`, `B.Results.LFP`); `B.Result` is the first
  kind's, so a script that reads `B.Result` goes on working. The summary has
  a line per kind (*LFP: 64 channels × 701 samples × 5 groups ...*). A kind
  that no ticked dataset has stops the compute with `epochMatrix:NoData`, its
  kind named (*SPIKE: ...*), and leaves `B.Results` as it was; the kinds
  computed before it stay cached.
- **Raw Data** gives an entry per dataset and kind (see
  [Raw Data](#raw-data)).
- The **Measure** tab's **Spikes** block applies to `units` and `detected`,
  its **Signals** block to the signals.
- The [Channels tab](#shanks-and-channels) is one pick for every probe kind.
  `AUX`, which has no probe, keeps all its columns, and **Magnitude (AUX)**
  applies to `AUX` only.

## Downsampling the signals

**Downsample...**, at the end of the **Data** row, opens the *Downsample
signals* window ([`DownsampleDialog.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/DownsampleDialog.m)). It
has a row per signal, `LFP`, `MUA`, `SPIKE` and `AUX`, each with its own rate:

| Column | Shows |
| --- | --- |
| **Signal** | the signal; bold when its **Data** box is ticked, *(not ticked)* otherwise |
| **On file** | its rate on file in the dataset the lists come from (the clicked row's, else the first ticked); *—* when that dataset lacks it or the root is not scanned |
| **Downsample to (Hz)** | the rate to bring it to; blank keeps the rate on file. A rate at or above the one on file changes nothing |
| **Passes unchanged** | the band that comes through: 0 to 0.38 × the new rate. When the rates on file and the one typed have no small ratio, the rate actually reached is named too |

**OK** puts the rates in the settings (`signal.downsample`, a field per
signal, `[]` = the rate on file) and turns the button amber; its tooltip and
the status line list them (*LFP 250 Hz, MUA 500 Hz*). **Rates on file** blanks
every field, **Cancel** changes nothing, and a field that is not a rate keeps
the window open with the reason. From a script, set the rates in the
settings; signals left out keep their rate on file:

```matlab
B.Settings = epochMatrixSettings(B.Settings, signal=struct('downsample', struct('LFP', 250, 'AUX', 100)));
```

**Compute** and **Raw Data** bring each signal to its rate before anything
else is done with it (the baseline, detrend, rectify, magnitude, the epochs):
`resampleSignal` ([source](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/resampleSignal.m)) resamples the
channels used with the Signal Processing Toolbox's `resample`. Its
anti-aliasing filter is a linear-phase FIR low-pass (a Kaiser window, n = 10,
β = 8) with its delay taken out, so nothing shifts in time, and the signal
is mirrored past both ends so the first and last samples are not pulled
toward zero. Against the new rate *f*: content up to 0.38 *f* passes within
0.1%, the response is −3 dB at 0.475 *f* and −6 dB at the new Nyquist
frequency *f*/2, and everything above 0.62 *f* is at least 60 dB down. So the
band from 0 to 0.38 *f* is flat and free of aliases: pick a rate at least 2.6
times the highest frequency you study (an LFP studied up to 100 Hz: 260 Hz or
more). Mind a band-passed signal: a `SPIKE` signal of 300–5000 Hz needs
13 kHz or more.

The rate is part of that signal's cache identity, and only that signal's: a
new `MUA` rate keeps the cached `LFP` parts, and a signal with no rate keeps
the parts computed before. The summary names a signal result's rate (*LFP: 16
channels × 176 samples (250 Hz) × 3 groups ...*), and every dataset's parts
are at the same rate when their rates on file are the same (datasets at
different rates on file stop the assembly with `epochMatrix:TimeBase`, as
they would without downsampling).

## Shanks and channels

The **Channels** tab picks the shanks and channels computed with. Its two
fields are the settings of the **Data** chosen: for `units` and `detected`,
`units.shanks` and `units.channels`; for `LFP`, `MUA` and `SPIKE`,
`signal.shanks` and `signal.channels`. Each kind keeps its own picks, so
switching **Data** shows the other kind's. With spikes and a probe signal
ticked together, the fields are one pick for both: an edit sets `units.*` and
`signal.*` alike (they show the first probe kind's). `AUX` ticked with other
kinds keeps all its columns (`epochMatrixSettings(S, Kind="AUX")` clears
`signal.channels` and `signal.shanks` for it).

- **Shanks**: the probe map's `kcoords` values, e.g. `1:4` or `1 3`.
- **Channels**: recording channels, 1-based (the probe map's `chanMap` + 1,
  the numbers drawn beside the sites), e.g. `1:16` or `3 7 12`. For `AUX`,
  which has no probe, they are the AUX columns, and **Shanks** and the probe
  are off.
- **All** clears both fields: every shank and every channel.

A site is computed with when both fields hold it (blank = all). This is how
`selectUnits` and `epochMatrix` select: a unit by its own channel and shank, a
signal's column by its recording channel and shank.

Under the fields, the probe of one dataset is drawn at its true site
positions (`ProbePicker`). The dataset is the clicked row's, else the first
ticked one, and its probe is read when the tab is shown (`B.showProbe()`).
Each physical shank is drawn as a body with a tip, named under it by its
`kcoords` group, and each site as a dot, with its channel beside it when the
labels fit. The sites computed with are filled blue. A site in **Channels** on
a shank that **Shanks** leaves out is ringed. The rest are gray. With
**Shanks** set, the bodies of its shanks are tinted.

The probe and the fields are yoked:

- A click on a site picks its channel, or drops it when it is picked. With
  **Channels** blank (all), the first click starts the list with that one
  channel. Dropping the last one leaves the field blank (all again).
- A click on a shank's body or name picks or drops the shank in the same
  way.
- A value typed in a field recolors the probe.

`B.pickProbe("site", 17)` and `B.pickProbe("shank", 2)` do what a click
does. For a dataset without a probe map the tab says so; type the numbers
instead.

## Event & trial definitions

The **Event & trial definitions** panel under the tabs (above **Keep single
trials**) keeps named sets of
the **Event** and **Trials** tabs' settings, to switch between them in one
click: each holds the event (with its sequence), the epoch window and the
trial selection (`ref`, `window`, `selection`). **Data**, the channels, the
measure and the normalization are not part of it.

- **+** adds the tabs' settings as a new definition, named from the event
  and trials part of [`ResultName`](Dataset-Browser-Scripting#from-a-script) (`StimOnset_Hit`,
  `TrialOnset_AllTrials`), numbered when taken. With a name typed in the
  drop-down's box, it
  keeps them under that name, replacing a definition of that name
  (`B.addDefinition(name)`; no name: a new one).
- Picking a name from the drop-down puts its event, window and trials in the
  settings, checked as any edit is (`B.useDefinition(name)`); typing a name
  only names the next **+**.
- **−** drops the definition shown; the settings stay
  (`B.removeDefinition(name)`).

The drop-down shows the definition the settings match (also after **File >
Load settings**), and *changed* beside it once the event, window or trials
differ from the one shown; **+** then adds them as a new definition (type
the shown name to replace it instead).

The definitions (`B.Definitions`: `name`, `ref`, `window`, `selection`) are
saved in the [settings file](Dataset-Browser-Scripting#settings) by **File > Save settings**, and
**File > Load settings** replaces them with the file's (none when the file
holds none). The result file keeps them with the rest of the browser's
state.

## Compute

**Compute** computes the ticked datasets with these settings, once per kind
of **Data** ticked. The summary under the button reads *812 units × 200 bins
× 5 groups from 32 of 34 datasets; 1 computed, 33 reused* (a line per kind,
each starting with its kind, when several are ticked). When the settings or
ticks changed since the result, it begins *Out of date:* and says what
differs.

## Raw Data

**Raw Data**, beside **Compute**, computes nothing: it uses the
browser as a way in to the data. Each ticked dataset comes on its own clock,
not cut into epochs, into `B.Sessions` for your script to use as it likes
(`B.loadSessions()` from a script). What comes depends on **Data**, each
kind ticked:

- **units**, **detected**: the spike times of the units **Compute** would use
  (classes, shanks, channels, merge, quality and response filters).
- **LFP**, **MUA**, **SPIKE**, **AUX**: the whole signal, of the channels the
  [Channels tab](#shanks-and-channels) keeps, at the rate
  [Downsample...](#downsampling-the-signals) sets for it (else its rate on
  file). A MUA at 2 kHz × 64 channels × 1 h is about 1.8 GB (0.45 GB at
  500 Hz), and every ticked dataset is held at once.

Every dataset also brings every trial and every digital line. The **Trials**
tab's selection marks the trials (`kept`, `group`, `groups`) but drops none.
The event, the window, the measure and normalization are not used.

**Trials Only**, beside it, brings the same without the spikes or the
signal: only the trials and the digital lines, whatever **Data** is (`data` is
`"trials"`; `spikes`, `units`, `signal` and `channels` are empty). From a
script: `B.loadSessions(TrialsOnly=true)`.

`B.Sessions` is a struct column, one per dataset loaded and kind of
**Data** (dataset by dataset, the kinds in **Data**'s order; pair a dataset's
kinds by `key`), made by [`sessionData.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/sessionData.m). A
dataset that lacks one of the kinds ticked (no sort, no such signal) has no
entry for it; the strip's message counts each kind (*12 session(s) loaded in
B.Sessions (units 12, LFP 11), ...*). **Trials Only** gives one entry per
dataset.

| Field | Holds |
| --- | --- |
| `key`, `name`, `folder`, `subject`, `startTime`, `tags` | which dataset. `subject` is the behavior file's, else the table's Subject (from the name pattern) |
| `fs`, `durationSec` | the recording's rate and length |
| `data` | the entry's kind of **Data**; `"trials"` from **Trials Only** |
| `spikes`, `units` | `{nUnits x 1}` spike times, s, on the continuous clock, and one row per unit (`selectUnits`' table); `{}` and `table()` for a signal |
| `signal`, `signalFs`, `channels` | `[nSamples x nChannels]` single (µV; AUX: V), row `k` at `(k-1)/signalFs`, its rate (the **Downsample...** rate when one is set below the rate on file) and one row per column (`selectChannels`' table); `[]`, `NaN` and `table()` for spikes |
| `signalFsFile` | the signal's rate on file: `signalFs` unless downsampled; `NaN` for spikes |
| `events` | line → `[k x 2]` `[t_on t_off]` s on the digital clock (polarity applied, derived events included) |
| `eventsContinuous` | the same on the continuous clock |
| `toContinuous` | a function moving any digital-clock time (a trial column) to the continuous clock |
| `lines` | Line, Count, MeanDurationSec, First, Last, Inverted, Derived |
| `trials` | every paired trial (`table()` without a pairing) |
| `kept`, `group`, `groups` | the trials the **Trials** tab keeps, each trial's group (0 = not kept), the groups table |
| `hasTrials`, `trialLine`, `respField`, `paramNames`, `pairing`, `derivedEvents`, `invertedLines` | the pairing and the behavior |
| `artifacts` | `[k x 2]` s, continuous clock: the periods the Signals step erased |
| `probe`, `labels` | the probe map and the amplifier channel labels |

**Two clocks.** Spike times and signal samples are on the continuous clock
(sample `k` at `(k-1)/fs`); digital events and the trials' times
(`TrialOnset`, `TrialEvents`, ...) are on the digital clock (`t = row/fs`).
One recording sample is `1/fs` apart on the two. Align spikes to
`eventsContinuous`, or to `D.toContinuous(D.trials.TrialOnset)`, never to the
raw trial times.

```matlab
B = DatasetBrowser.open(root);
B.wait();                       % tick, then Raw Data
for D = B.Sessions.'
    on = D.toContinuous(D.trials.TrialOnset(D.kept));
    % ... D.spikes{u} against on, D.events.Lick, ...
end
```

With units and LFP ticked, each dataset's two entries side by side:

```matlab
S = B.Sessions;
for U = S([S.data] == "units").'
    L = S([S.data] == "LFP" & [S.key] == U.key);   % empty when the dataset has no LFP
    % ... U.spikes against L.signal (at L.signalFs) ...
end
```

No result is kept or written to the result file. The data come from memory
when a **Compute** left them there ([Loaded data](https://github.com/dstolz/ephys_analysis/blob/main/documentation/DatasetBrowser.md#loaded-data)), else from
disk (on the [workers](#workers) when set), and stay in memory for the next
run only with **Cache > Keep data loaded by Raw Data**. A dataset without the
data asked for (no sort, no spikes file, no such signal; with several kinds,
none of them) is skipped; the strip's message counts them. `[D, T] = B.loadSessions()` also returns each
ticked dataset's status. Like **Compute**, the button lets `wait` return and
runs the post-processing script when ticked.

## The post-processing script

The **Post-processing script** box under **Compute** runs a script of yours
on the result, so its variables (the data sorted, split and labeled for the
plots) are in the workspace as soon as a compute finishes:

| Control | Does |
| --- | --- |
| the drop-down | picks the script (`B.Script`) from the list (`B.Scripts`, full paths); its tooltip is the path. A file that no longer exists stays listed, with *(not found)* |
| **+** | adds a `.m` file picked in a dialog to the list and picks it (`B.addScript()`, or `B.addScript(file)`) |
| **−** | takes the script shown off the list; the file stays (`B.removeScript()`) |
| **Edit** | opens the script in the MATLAB editor (`B.editScript()`) |
| **Run it after each Compute or Load** | **Compute** and **Raw Data** run the script once the data are in (`B.ScriptAfterCompute`) |
| **Run now** | runs the script on the result or the sessions as they are (`B.runScript()`); off before either |

The script runs in the base workspace, as `run` runs it, with the browser put
there as `B` first (a `B` already there is replaced). It reads the result
with `R = B.Result` (or `S = B.Sessions`) and may use anything of the browser (`B.ResultCurrent`,
`B.progressStart`, `B.forEach`, ...). Everything it makes stays in the
workspace. An error in it is shown on the status line, naming the script and
its line (`DatasetBrowser:ScriptFailed`, the script's error as its cause);
the result is kept.

Every script in [`analysis/browser_scripts`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/browser_scripts) is
always listed, first: the folder is read again each time the browser opens,
so a script saved there appears at the next start, and **−** is off for
these (`removeScript` raises `DatasetBrowser:BundledScript`). **+** and **−**
add and remove scripts from anywhere else; only those are kept in the
`Scripts` preference. The folder holds
[`S_DatasetBrowserBasicOutput.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/browser_scripts/S_DatasetBrowserBasicOutput.m):
it keeps the `su` units (or every channel of a signal), sorts them by date
and the groups by label, and leaves `R`, `units_`, `data_`, `groupLabels_`,
`groupTexts_`, `cmap`, `nU`, `nB`, `nG` and a summary of `R` in the
workspace. It also holds
[`S_DatasetBrowserToFieldTrip.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/browser_scripts/S_DatasetBrowserToFieldTrip.m),
which turns a signal into FieldTrip raw structures (`ft_datatype_raw`) and
spikes into spike structures (`ft_datatype_spike`), one per dataset:
`ftEpochs` from `R.epochs` (`epochMatrixFieldTrip`: a trial per epoch,
`trialinfo` = `[resultGroup trial]`; spikes cut as `ft_spike_maketrials`
leaves them, on the recording's timestamps) and `ftSessions` from
`B.Sessions` (`sessionDataFieldTrip`: the whole signal or every spike, with
its events, a `trl` for `ft_redefinetrial` / `ft_spike_maketrials` and the
erased periods), then draws the evoked responses at the probe sites
(`ft_multiplotER`) or a unit's raster and PSTH per group
(`ft_spike_plot_raster`, `ft_spike_psth`);
see [FieldTripExport](https://github.com/dstolz/ephys_analysis/blob/main/documentation/FieldTripExport.md#from-the-analysis-results).
[`S_DatasetBrowserToChronux.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/browser_scripts/S_DatasetBrowserToChronux.m)
does the same for Chronux, and
[`S_DatasetBrowserToNeuroGLM.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/browser_scripts/S_DatasetBrowserToNeuroGLM.m)
hands the whole sessions' spike trains to the neuroGLM toolbox
(`sessionDataNeuroGLM`: one neuroGLM trial per kept trial, every line's
edges as events, the trial parameters as values) and fits Park et al. 2014's
Poisson GLM for every unit of each dataset, with the kernels, held-out trials and
PSTHs drawn; see [NeuroGLMExport](NeuroGLM-Connector).
[`S_DatasetBrowserToMTRF.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/browser_scripts/S_DatasetBrowserToMTRF.m)
turns a signal (or spike trains) and a stimulus into the stimulus / response
pairs the mTRF-Toolbox fits, one package per dataset: `mtEpochs` from
`R.epochs` (`epochMatrixMTRF`: an impulse on each epoch's event) and
`mtSessions` / `mtTrials` from `B.Sessions` (`sessionDataMTRF`: the whole
signal resampled, with the pulses of a digital line, a trial parameter or an
AUX channel's envelope as the stimulus, cut into artifact-free pieces or the
kept trials), then cross-validates, trains and plots a TRF and a decoder when
the toolbox is on the path; see [mTRFExport](mTRF-Connector).
[`S_DatasetBrowserToICSD.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/browser_scripts/S_DatasetBrowserToICSD.m)
and [`S_DatasetBrowserToKCSD.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/browser_scripts/S_DatasetBrowserToKCSD.m)
estimate the current source density of a signal along each shank: the
evoked potential of every group per laminar profile (`epochMatrixCSD` from
`R.epochs`, `sessionDataCSD` from `B.Sessions` with the kept trials cut in
the browser's window), then the iCSD toolbox's spline, delta, step and
standard methods (`icsdEstimate`, `csdEpochs` / `csdSessions` with
`csd.<method>`) or kCSD-python's kernel CSD with `R` and `lambda`
cross-validated (`kcsdEstimate`, run in a Python with `kcsd`), and draw the
CSD images with the potentials overlaid; see
[CSDEstimate](CSD-Connectors). The
list, the script picked and the box are preferences.

Each of these scripts ends by noting what it did in the manifest of every
dataset it processed (`B.noteInManifest`, below): the field
`custom.browser_<tool>` -- `browser_fieldtrip`, `browser_chronux`,
`browser_neuroglm`, `browser_mtrf`, `browser_icsd`, `browser_kcsd` -- holds
the time, whether the epochs or the whole sessions were converted, and the
script's settings: everything in its `opts` struct. The neuroGLM script adds
the file it wrote and the number of units fitted. A second run
replaces the field. Because the manifest counts in a dataset's cache stamp
([The cache](Dataset-Browser-Scripting#the-cache-and-the-result-file)), the next **Compute** works those
datasets out again.

From a script, `B.compute(RunScript=true)` computes and then runs `B.Script`;
`B.compute()` runs none. `B.loadSessions(RunScript=true)` likewise.

## The progress strip

The strip at the bottom has a message, a bar, the elapsed time with the time
left (`ProgressClock`), the **Workers** field and a **Cancel** button. The
scan, **Compute**, `forEach` and a script's own loop all drive it. While it
is running (`Busy`), every control but **Cancel** is off. **Cancel** takes
effect at the next check: between datasets and between units (on workers:
at once, for every dataset not finished). With `Visible=false`, or once the
window is closed, the same calls print a line to the command window at most
every 2 s, and one at the finish.

## When a dataset gives nothing

A dataset that cannot give what the settings ask for is said so, in three
places:

- its **Cached** cell reads `skipped: no sorted units` (nothing to compute) or
  `error` (the computation failed), in red;
- when a **Compute**, `forEach` or **Raw Data** ends, the status
  line names them: *"2 not computed: recA (no sorted units), recB (error: ...)."*
  (the first three, then *and N more*; red when one failed). The summary adds
  *", 2 not computed (Details...)"*;
- **Details...** (beside **Trials Only**, and **Details of the last run...**
  in the table's right-click menu) opens a window with a row per dataset and
  kind of **Data** the last run covered: **Dataset**, **Data**, **Status**
  (`error`, `skipped`, `no rows`, `done`, `cached`), **Reason** (the whole
  message the run kept) and **Seconds**. The datasets that gave nothing come
  first.

In a script, `B.notComputedText()` is the status text, `B.runDetails()` the
table and `B.showDetails()` the window. For a **Compute**, `B.Result.datasets`
(`R.datasets`) holds the same status and message per dataset, with the rows
each gave.

## Workers

**Workers** (`B.Workers`, preference `Workers`) is how many datasets
**Compute** and `forEach` compute at once on process workers (Parallel
Computing Toolbox, `parfeval`). When a process pool is already open as the
browser opens, Workers starts at that pool's size. Otherwise it starts at the
last value set, else `0`, which computes the datasets here, one after the
other. With 1 or more, and two or more datasets to compute, the open
process pool is used, or one of that many workers is started (`parpool
"Processes"`; it stays open until its idle timeout, so the next **Compute**
starts at once). Each worker loads its dataset's source, computes its part and
sends it back; the cache, the **Cached** column and the result are the same
as when computed here. Datasets already cached are not sent. Without the
toolbox, or when no pool can be started, the datasets are computed here with
the warning `DatasetRuns:Serial`.

What a worker reads stays on the worker, not in this MATLAB's
[loaded data](https://github.com/dstolz/ephys_analysis/blob/main/documentation/DatasetBrowser.md#loaded-data). So **Compute** and **Raw Data** compute a dataset
whose data are held here, here (no file read), and send only the others; with
**Cache > Compute here while the data fit**, they read the others here too
until the memory for loaded data is full, so the next run finds them in
memory. The first **Compute** then takes about as long as with no workers,
and the next ones read nothing. `forEach` keeps its workers: a script's own
work may need them.

Each worker holds one dataset in memory (its spikes, or its signal for LFP,
MUA, SPIKE and AUX), so the number that fits depends on the machine's memory
and the size of the recordings. A `forEach` function, and whatever it
captures, is copied to the workers: a handle object it captures is a copy
there, and changes made to it on a worker are not seen here. The functions it
calls must be on the path the workers start with.

# Preferences

Saved on close under the `AppPrefs` group `DatasetBrowser`:

| Name | Holds |
| --- | --- |
| `Root` | the last project root (used when `DatasetBrowser()` is called without one) |
| `NamePattern` | the last name pattern |
| `Position` | the window's position and size |
| `Sort` | the table's sort (column and direction) |
| `SettingsFolder` | the folder of the last settings file loaded or saved |
| `RecentSettings` | **File > Recent settings**: the last 10 settings files loaded or saved |
| `Workers` | the process workers **Compute** and `forEach` use |
| `OnTop` | **Keep on top** |
| `Scripts`, `Script` | the [post-processing scripts](#the-post-processing-script) listed and the one picked (the scripts of `analysis/browser_scripts`, always, then those added with **+**) |
| `ScriptAfterCompute` | **Run it after each Compute or Load** |
| `ScriptFolder` | the folder of the last script added (where **+** opens) |
| `Caching` | the **Cache** menu: what is kept between runs ([Caching](https://github.com/dstolz/ephys_analysis/blob/main/documentation/DatasetBrowser.md#caching)) |

# Errors and warnings

| Id | Raised when |
| --- | --- |
| `DatasetBrowser:NoRoot` | the root cannot be reached on a scan |
| `DatasetBrowser:NotScanned` | a method needs the scan's datasets and there are none |
| `DatasetBrowser:NoneTicked` | `compute` or `loadSessions` with no dataset ticked |
| `DatasetBrowser:UnknownDataset` | a key, name or index that is no scanned dataset |
| `DatasetBrowser:BadValue` | a form control that does not exist, a typed number or range (`1:4`) that does not parse, or a `Caching` field it has not or a value that does not fit |
| `DatasetBrowser:BadFilter` | a filter option that does not fit |
| `DatasetBrowser:NoFile` | a settings file was asked for and none was passed |
| `DatasetBrowser:NoDefinition` | `useDefinition` or `removeDefinition` with a name that is no definition |
| `DatasetBrowser:Canceled` | `checkCancel` after **Cancel**; a scan canceled |
| `DatasetBrowser:NoScript` | `runScript` or `editScript` with no script picked, a script file not found, or `addScript` given a file that is no `.m` file |
| `DatasetBrowser:ScriptFailed` | the post-processing script raised an error (the message names the script and its line) |
| `DatasetBrowser:NoResult` | `showRasters` or `raster` before a result |
| `epochMatrixRaster:NoEpochs` | `showRasters`, `raster` or `epochMatrixRaster` on a result computed without **Keep single trials** |
| `epochMatrixRaster:BadRow`, `:BadResult` | a row that is not a row of the result; a result that is not `epochMatrix`'s |
| `epochMatrix:Canceled` | `compute` after **Cancel** (the finished parts stay in `Runs`) |
| `DatasetRuns:Canceled` | `forEach` after **Cancel** (the finished values stay) |
| `epochMatrix:NoData` | no dataset gave rows (the message lists why; with several kinds, it starts with the kind) |
| `epochMatrix:TimeBase` | the datasets' `t` differ |
| `epochMatrix:UnknownDataset`, `:BadSource`, `:BadPart` | a dataset not in the runner; a source that is not a runner, config or list of parts; a malformed part |
| `epochMatrixSettings:UnknownField` | a setting that has no place |
| `epochMatrixSettings:BadValue` | a value that does not fit, a `Kind` not in `data`, or a file that is no settings file |
| `epochMatrixSettings:SeveralData` | the cache identity asked for with several kinds in `data` and no `Kind` (so `epochMatrix` given several kinds) |
| `DatasetRuns:NeedId` | `forEach` without `Id=` over a value `jsonencode` cannot write |
| `DatasetRuns:BadSource`, `:BadStruct` | a bad run source; a bad saved struct |
| `datasetFilter:BadSize` | the filter's inputs differ in length |
| `TagSet:BadMode` | a `TagMode` that is neither `"any"` nor `"all"` |

Warnings: `DatasetBrowser:NotSaved` (the result file cannot be written),
`DatasetBrowser:BadResultFile` (a result file or a part of it is not used),
`DatasetBrowser:BadDefinition` (a definition in a settings or result file
that does not check is left out),
`DatasetRuns:OldVersion` (kept results of an older `DatasetRuns` version are
not restored) and `DatasetRuns:DatasetFailed` (a dataset failed and is left
out).
