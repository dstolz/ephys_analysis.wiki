Common problems, what causes them, and what to do. Installation problems (Python environments, GPU, phy) are covered in [Installation](Installation#troubleshooting-installation). If your problem is not here, **Help → Report an issue on GitHub...** (in the pipeline app and the analysis app) writes a report from your session; see [Reporting a problem](#reporting-a-problem).

Problems with the analysis app and the dataset browser have their own sections below: [Analysis app](#analysis-app) and [Dataset browser](#dataset-browser).

<!-- toc -->
**Contents**

- [Scanning and metadata](#scanning-and-metadata)
- [Name pattern and unit labels](#name-pattern-and-unit-labels)
- [Tags](#tags)
- [Trials and behavior](#trials-and-behavior)
- [Probes, channels and sorting](#probes-channels-and-sorting)
- [Artifacts and bad channels](#artifacts-and-bad-channels)
- [Signals, spikes, exports](#signals-spikes-exports)
- [Analysis app](#analysis-app)
- [Dataset browser](#dataset-browser)
- [Configs and the app](#configs-and-the-app)
- [Copying sessions](#copying-sessions)
- [Cleaning up](#cleaning-up)
- [Reporting a problem](#reporting-a-problem)
- [FAQ](#faq)

<!-- /toc -->

## Scanning and metadata

| Problem | Cause and fix |
| --- | --- |
| **Scan finds no datasets** | A dataset is a folder that **directly** contains Intan `*.rhd` files, an Open Ephys session folder (the one holding `Record Node <id>`), a TDT Synapse block (a `*.tsq` file), or a folder with a `recording.json` with `"schema": "ephys-recording/1"`. Folders holding only `.dat` files need their `info.rhd`. Check that **Project root** points at a parent of those folders, and that **Recursive** is ticked when they are more than one level down |
| The app opened, but my project was not scanned | Three things stop the scan at startup. **File → Scan the project at startup** may be unticked. The project folder may be on a network share that did not answer within 5 seconds (the status bar says so). Or **Skip scan** was pressed on the startup window. Press **Scan** on the Project tab once the share is reachable |
| An Open Ephys session is refused because it has several recordings | **Open Ephys:** is set to **single recording only**. Choose **join recordings (one dataset)** or **one dataset per recording** ([Open Ephys sessions](Project-Tab#open-ephys-sessions)) |
| An Open Ephys session warns about several Record Nodes or streams | Blank **Record node** / **Stream** read the lowest node id and the stream with the most headstage channels. Type the one you want on the Project tab |
| Validate reports an `acquisition` error on `OpenEphys.RecordNode` | **Record node** must be blank or a number (for example `101`) |
| Open Ephys datasets show `-` in every token column | The default name pattern is for Intan names. Use `{SubjectID}_{Date:yyyy-MM-dd}_{Time:HH-mm-ss}*`, which the status bar suggests after the scan |
| A dataset shows no sample rate, channels or duration | Its headers could not be read. The warning in the Command Window says why. Fix the files, then press **Refresh metadata** |
| Warning `IntanReader:refreshMetadata:ChannelsDropped`: a recording has fewer channels than were recorded | A channel was switched off (or on) in RHX during the recording, so the `.rhd` files from then on lack it (or hold it). The recording keeps the channels every file holds, as if the channel had been off from the start. The warning names the channels left out and the file where they change; the manifest viewer lists them as *Channels left out*. To keep what a channel recorded before it was switched off, split the recording's files into two folders at that file |
| `IntanReader:refreshMetadata:RateMismatch` | The sample rate changes between the `.rhd` files of one folder. One clock cannot cover the recording: split it into two folders at the file named |
| A warning about a partial data block | The last `.rhd` file ends mid-block (the recording was cut off). Only whole blocks are used |
| The same folder name appears twice | Datasets are told apart by their **Key** (path relative to the project root), so that is fine. But with an **Output root**, both would write to `<Output root>/<Name>`: the plan reports `duplicate output` and blocks the run. Leave **Output root** blank or rename one folder |

## Name pattern and unit labels

| Problem | Cause and fix |
| --- | --- |
| Plan says `error: unit identity` for Export rows | Units are labeled from the dataset name, and this name does not match **Name pattern**. Edit the pattern on the [Project tab](Project-Tab#name-pattern-and-token-columns) until the status text says all names match. The pattern needs `SubjectID`, `Date` and `Time` tokens with date and time formats |
| Plan says `error: unit label collision` | Two recordings of the same subject start in the same minute, so their unit labels would be identical, and the pipeline refuses to write those units. The check covers the ticked datasets and every dataset that already has sorted output. Usually one of the two is a duplicate copy of a recording inside the project: remove it |
| Subjects in labels include a prefix like `SUBJ-ID-` | Put the fixed text in the pattern: `SUBJ-ID-{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}` |

## Tags

| Problem | Cause and fix |
| --- | --- |
| The tag window refuses a tag | A tag is 1 to 50 characters: letters, digits, `-`, `_` and `.`. Capitals are turned into lowercase. A dataset holds at most 12. The tag window names the entry it refused in red ([Dataset tags](Project-Tab#dataset-tags)) |
| A bulk edit says some datasets would exceed 12 tags | Choose **If a dataset would exceed the limit**: **Cancel the whole edit** (nothing is changed) or **Skip that dataset** (the others are tagged) |
| **Tags...** does nothing, or tags cannot be edited | Tags cannot be edited while a run is going. **Tags...** works on the rows you have *selected* (highlighted) in the Project table, ticked or not; with none selected it edits the active dataset. A click on a **Tags** cell edits just that row's dataset |
| New datasets did not get my tags | **Tag new datasets** tags a dataset only the first time a scan sees it (it has no manifest yet). Datasets scanned before keep the tags they have; tag them with **Tags...** ([Tags for new datasets](Project-Tab#tags-for-new-datasets)) |
| The tag filter hides rows I ticked | The filter is only a view. A hidden row keeps its tick, and a run still uses it. The label above the table says *showing k of n (m ticked hidden)* |

## Trials and behavior

| Problem | Cause and fix |
| --- | --- |
| **WARNING: … COUNT MISMATCH** on the Trials tab | The recording and the behavior session don't cover the same trials. Cut trials or intervals from the start or end until the counts agree, then press **Approve pairing** ([Trials tab](Trials-Tab#how-trials-are-paired)) |
| A pairing I approved is shown as stale | The session file, the trial line, its polarity or its intervals changed since approval, so the recorded cuts no longer apply. Review and approve again |
| `no trial line` | The recording has no digital line named like **Trial line** (default `InTrial`). Check the line names in the Trials tab's lines table. Open Ephys lines are `TTL1`, `TTL2`, …: type `InTrial` in the **Name** cell of the right one ([Naming digital lines](Trials-Tab#naming-digital-lines)) |
| `unmatched` / `ambiguous` sessions | No session file, or several, fit the recording. Check the search folders and the **Match** rule, or use **Associate file...** |
| A copied session has no behavior file associated | Scan associates the behavior file in the recording folder only when there is exactly **one**. With several (for example copied before stitching), use **Associate file...**, or stitch them on the Copy tab and copy again |
| Auto approval left some pairings for review | It only approves pairings whose counts match without cuts, with no partial interval at the recording's start or end, and whose trial ends agree with the session's timestamps. A count mismatch, a timing mismatch, a partial interval, or cuts you made, need **Approve pairing** by hand |
| The summary says `TIMING MISMATCH at trial N`, although the counts agree | By the behavior computer's clock, trial N cannot have ended where its paired interval ends. Usually a stray pulse on the trial line plus a missing one keep the counts equal but pair every later trial with the wrong interval; a cut at the wrong end does the same. Look at the bars around trial N, then cut at the other end, or drop the stray pulse in a script ([How trials are paired](Trials-Tab#how-trials-are-paired)) |
| **Prefetch ticked** says there is nothing to prefetch | It acts only on the datasets ticked in the Project table that have a behavior session. Tick them first |
| Trial onsets fall where trials end, or the intervals look like the gaps between trials | The line's logic is inverted (active low). Tick **Inverted** for that line on the Trials tab ([Line polarity](Trials-Tab#line-polarity)) |
| A derived event shows an error in the **Derived events...** window, or has no intervals | The message under the list says why: a misspelled trial parameter in a condition, a name already taken, or no paired trials loaded to count it on. The event is made only for paired trials, so keep **Pair trials in the behavior step** ticked ([Derived events](Trials-Tab#derived-events)) |
| A derived event is missing in the analysis app or the dataset browser | It is added to the behavior file when the behavior step runs (or when you press **Write behavior .mat** or **Approve pairing**). Run one of them again. With **Include in the original dataset** ticked, an existing signals file is brought up to date too |

## Probes, channels and sorting

| Problem | Cause and fix |
| --- | --- |
| `no probe` in the plan | Assign a probe map on the [Probe tab](Probe-Tab), add a **Probe rule** for the subject (with **Assign automatically**), or set a **Default probe** |
| `probe-channel mismatch` | The probe map has more sites than the recording has channels. Pick the right map |
| `EphysDataset:runKilosort:BadProbe`: Kilosort4 could not read the probe | The map breaks a rule Kilosort4 relies on, such as a missing `kcoords` or `n_chan`. The Probe tab lists the problems; fix the file ([Kilosort4 probe JSON](File-Formats#kilosort4-probe-json)) |
| Validation error on **Sorting / Execution** | Sorting runs in the background, but Export with sorted units (or a sorted-unit figure of the Analysis step) in the same run needs its output. Set **Execution** to **Blocking (wait)**, or run Export and Analysis after sorting finishes |
| A sorting run fails | Read `<output folder>/kilosort4/ks4_run.log` and `ks4_status.json` (`message`, `traceback`); for a SpikeInterface sorter, `si_run.log` and `si_status.json` in `<output folder>/si_<sorter>/`. Tick **Dry run (write the run files only)** to check the settings, the probe and the paths without sorting ([Sorting tab](Sorting-Tab#dry-runs-and-checking-the-environment)); [Installation](Installation#7-verify-everything-works) checks the Python environment |
| Units end up on the wrong channels | Probe sites are matched to the rows of the sorting `.bin` (the probe's 0-based `chanMap`), never to hardware channel numbers. A recording with channels disabled at acquisition (gaps in the numbering) needs a probe map that accounts for the gap. See [Sorting tab](Sorting-Tab#things-to-know) and [Python drivers](https://github.com/dstolz/ephys_analysis/blob/main/documentation/python-drivers.md#channel-numbering-caveat) |
| A dataset is not sorted: the artifact periods cover more than half the recording | Kilosort4 would find no spikes (`EphysDataset:runKilosort:MostlySilenced`). Check the automatic detection on the [Artifacts tab](Artifacts-Tab) (usually a threshold too low for the method) and the manual periods |
| A Kilosort4 field value seems ignored | A field that does not parse keeps the last good value, and the status bar says why. Retype it |
| A setting in **Extra settings (JSON)** seems ignored | The run drops any setting Kilosort4 does not accept, notes it in `ks4_run.log` and lists it as `dropped_params` in `ks4_status.json`. Check the name against Kilosort4's settings |
| A SpikeInterface sorter's parameter seems ignored | The run drops a top-level name the sorter does not have, notes it in `si_run.log` and lists it as `dropped_params` in `si_status.json`. The description beside the JSON on the [Sorting tab](Sorting-Tab#spikeinterface-sorters) names each parameter |
| **Sorter** offers only Kilosort4, or **Find SpikeInterface sorters** fails | The list comes from the **Python exe** (and **Conda env**) on the Sorting tab: install `spikeinterface[full]` there ([Installation](Installation#optional-spikeinterface-sorters)) and press **Find SpikeInterface sorters** again; the alert shows Python's own error. A sorter beyond `spykingcircus2`, `tridesclous2`, `lupin` and `simple` needs its own package in that environment |
| Closing the app did not stop sorting | Background Python processes keep running by design, and the next launch follows them again: their log streams on, they take their slots, and one that ended meanwhile is logged as done or failed. To end one, use the Run tab's [**Stop runs...**](Run-and-Flow-Tabs#stopping-a-run) |
| Closing the app asks about queued runs | Runs still [queued](Run-and-Flow-Tabs#queued-sorting-runs) have not started. **Keep the queue for next time** offers them back once that project root is scanned again (**Queue them again** / **Drop them**); **Drop the queue** forgets them, and running the Sorting step again writes and starts them |
| A kept run cannot go back in the queue | The app lists why: the dataset is no longer in the project, a run file such as the `.bin` is gone, or Kilosort4 is already queued or going in its folder. Run the Sorting step for that dataset again. A run that was going when the computer restarted has no process left and is not followed; sorting its dataset again finishes it |
| A background run failed with "the process exited without writing ks4_status.json" | Python never got far enough to report: a wrong **Python exe**, a missing conda environment, or a crash. The process left `ks4_exit.txt`, so the run counts as failed and frees its slot. Read `ks4_run.log` in the run folder |
| The Run stays busy on "waiting for a free Kilosort4 slot" | **Kilosort4 runs at once** runs are already going (from this Run or an earlier one). Raise the number on the Run tab, or tick **Queue the waiting runs; the Run goes on** so the Run moves on and the monitor starts the rest |
| Two runs at once share one GPU on a multi-GPU machine | Kilosort4 takes the first GPU unless told otherwise. List the GPUs in the Run tab's **GPUs** box (`cuda:0, cuda:1`) |
| Validate warns that several Kilosort4 runs go on one GPU, or a run fails with `CUDA out of memory` | With **Kilosort4 runs at once** 2 or more and at most one GPU listed, every background run shares that GPU, and together they can run out of its memory. Lower **Kilosort4 runs at once**, or list one GPU per run |
| **Open in phy** does nothing or fails | `params.py` must exist in the associated folder. Set **Phy command** to how phy is installed. Blank uses the `phy` program of a conda environment named `phy` next to the Python exe's conda install, else `conda run -n phy phy` (which needs `conda` on the PATH). On Windows a failing launch keeps its console window open with the error. On macOS and Linux the launch is untested ([Platforms](Platforms)): start phy from a terminal in the sort folder |

## Artifacts and bad channels

| Problem | Cause and fix |
| --- | --- |
| Almost everything is flagged | With **Absolute microvolts** or **Common-mode**, **Threshold** is in microvolts. Changing **Method** puts in that method's default (1500 µV) only while the field still holds the previous method's default, so a threshold typed for *Running RMS* (say 9) stays and means 9 µV. Use hundreds to thousands of µV for those methods; **Validate config** warns below 50 µV |
| The Visualize overlay disagrees with the Artifacts preview | Nothing is detected on the displayed data. The orange periods are the Artifacts tab's **Detect / Preview** while its settings still hold, else the periods the last run used (`<Name>_artifacts.json`); the status line says which, and whether the current settings would find the same ones. Press **Detect / Preview** to see what the current settings find ([Visualize](Visualize-Tab#visualize)) |
| One noisy or dead channel shows up on every channel | The common reference is taken over the good channels only. Fill **Left out** on the Artifacts tab, or press **Suggest**, which leaves out the channels whose noise floor lies outside the **Good noise** band. Channels excluded on the Probe tab stay out too |
| A bad channel still affects my sorting, signals or spikes | **Leave out bad channels** (Artifacts tab, off by default) must be ticked for a dataset's bad channels to be left out of every step: the common reference, artifact detection, spike detection, the sorter and the signals. Press **Suggest** beside **Bad** to fill the list from each channel's noise, or right-click a channel's lane in the viewer and choose **Mark ch N as bad**; **Apply to ticked datasets** gives the list to every dataset ticked on the Project tab. A run suggests the list itself for a dataset whose list was never set. The viewer draws bad channels in light gray, labeled *(bad)* |
| Each background sorting launch takes long before Python starts | Automatic detection scans the whole recording in MATLAB first. Run the `artifacts` step (cached in `<Name>_artifacts.json`) before sorting |

## Signals, spikes, exports

| Problem | Cause and fix |
| --- | --- |
| Out of memory in the Signals step | It reads the whole recording in single precision; peak use is about twice the recording's size. Process fewer channels (**Keep amp channels**), or split long recordings |
| Large deflections at the start and end of filtered signals | Zero-phase filters leave edge transients, up to about 2 s for a 1 Hz high-pass. Discard the edges in analysis |
| `error: LFP_Fs above the recording rate` | `LFP_Fs` (or `MUA_Fs`) exceeds the recording's sample rate |
| `EphysPipelineConfig:SignalsMUAIntegration`: MUA integration must be at most `MUA_Fs / 2` | The MUA's integration is a low-pass at `MUA_IntegrationHz` before it is resampled to `MUA_Fs`, so it must not exceed the new Nyquist frequency. Lower the integration or raise `MUA_Fs` |
| Export plan says `no extract file` | Export reads the Signals files. Run Signals first, or include it in the same run |
| `<Name>_spikes.mat` has no sorted units | The Spikes step writes threshold detections only. Sorted units stay in the sort folder: the Review tab, the analysis app and the dataset browser read them from there ([Output files](Output-Files#sorted-units)) |
| Detected spikes cluster around artifacts | With **Artifact periods** = *Reject the events inside them*, an artifact can still ring into the samples around a period through the band-pass. *Erase them before detection* bridges each period with a line first, so it neither rings nor raises the threshold ([Spikes tab](Spikes-Tab#spikes)) |
| The NWB file was not updated after curation in phy | Existing files are skipped. Tick **Overwrite existing** (beside **Enable the Export step**) and run it again. The Review tab, the analysis app and the dataset browser read the sort folder each time, so they need nothing |
| The NWB export fails with `EphysDataset:exportNWB:NoPython`, or the Python cannot import pynwb | Set **Python (NWB)** on the Export tab (blank uses the Sorting tab's) to an environment with pynwb and nwbinspector ([Installation](Installation#optional-a-python-for-the-nwb-export)) |
| The NWB export warns `EphysDataset:exportNWB:Inspector` | The NWB checker (nwbinspector) found important issues, usually a subject without species, sex or age: nothing is made up for metadata left blank. Fill them in on the Export tab. Every finding is in `<Name>_nwbinspector.json` |
| A warning `...:NoUnitQuality` during Export | The sort's quality numbers could not be computed (the message says why); its units are exported without them |
| I looked for the Chronux, FieldTrip, kCSD or event-epoch export | The pipeline's Export step writes NWB files only. For Chronux, FieldTrip, neuroGLM, mTRF or current source density, use the dataset browser's post-processing scripts ([Dataset browser guide](Dataset-Browser-Guide)) |
| The parallel run is not faster | Every worker reads the disk; on a slow external disk, parallel reads are no faster. The worker count is also capped by free memory. Compare the **Seconds** column of both runs |
| Review firing rates differ from mine | The Review tab divides each unit's spike count by the sorted time: from Kilosort4's start to the end of the sort or the recording, the whole recording by default. Only when the recording's length is unknown does the last spike end the span, and the summary says so |

## Analysis app

| Problem | Cause and fix |
| --- | --- |
| A figure or a panel shows a gray square with a red cross | The figure cannot be drawn for that dataset. Point at the square to see why, or click it to read why in a window; Plan and the results say it too. The reason names what is missing: *no sorted units*, *no detected spikes*, *no LFP extract*, *no paired trials*, *no line X*, *no probe map*, … Each reason, its cause and its fix are in [Why is my figure skipped?](Analysis-App#why-is-my-figure-skipped). The usual fixes: sort the dataset or pick its sort folder (Sorting and Review tabs); run the Spikes or Signals step; approve the pairing on the Trials tab; assign a probe on the Probe tab |
| The preview says *Out of date* | The figure changed and was not drawn again: **Auto** is off, or the redraw would take longer than the **Auto** slider allows. Press **Preview** (Ctrl+P), or drag the slider to the right |
| The Data tab lists no datasets, or fewer than I expect | **Project root**, **Output root** and **Name pattern** must match the pipeline config that wrote the outputs, or the files are not found. Opening the app from the pipeline app copies them. Also check the filter above the table (Subject, Search, Tags): it hides rows, and the label says *showing k of n*. The filter is saved with the config, so opening a config brings its filter back |
| A hidden dataset is still drawn | The filter only hides rows; a hidden dataset keeps its **Run** tick, and a run uses every ticked dataset. The label says *(m ticked hidden)*. **Tick shown only** makes the ticks match what you see |
| The app opened on my project but says the config is unsaved | That is expected: the app took its last config and switched its source to your project, so **Save config** would write the new source into that file. Use **Save config as...** to keep the original |
| The preview of a large signal does not draw | A signal file larger than 500 MB is read for a preview only when you press **Preview** on the Figures tab |
| I can't find the figures or the report | Both go to the **Export** tab's folders: by default one `analysis` folder under the output root (or the project root when there is none), the report as `analysis_report.html`. A config saved before this default keeps the folder it holds, often `{OutputFolder}\analysis`, each dataset's own output folder: set **Folder** to `{OutputRoot}\analysis` to change it. **Open report** and **Open figure folder** on the Export tab open them ([Files of the analysis app](Output-Files#files-of-the-analysis-app)) |
| After an update, a saved figure's panels lie on top of one another, each filling the page | The config was saved when panels sat in the cells of a grid. Panels are now placed freely on the page, and the grid is not read (the status bar and the Log tab name the dropped fields when the config opens). Place the panels again with **Arrange** or their **Position** and **Size**, and save the config |
| After an update, I can't find a setting on the Figures tab | The settings column is regrouped into FIGURE, PANEL and LOOK sections, and the one long **Options** section is now **Analysis**, **Display** and **Axes**. Type the setting's name in the search field above the column (Ctrl+F) |
| After an update, the analysis app forgot its window place, recent configs and other choices | The app is now called `EphysFigGenApp` (it was `EphysAnalysisApp`), and it keeps its preferences under its new name. Set them again once |
| **Arrange** does not turn on | It needs the Image Processing Toolbox; the status bar says so. Without it, place a panel with its **Position** and **Size** in the Panel section |
| A spectrum drops off at its top end, or Validate warns about *fpass* | The signal was downsampled (**Downsample...** on the Data tab), and the filter that keeps the lower rate clean also lowers its highest frequencies. Lower the panel's top frequency (**fpass**) to the value the warning names, or give that signal a higher rate |
| A filtered panel is skipped with *reaches the Nyquist frequency* | The filter's top cutoff is too high for the signal's sampling rate (a 60-150 Hz band on an LFP downsampled to 250 Hz, say). Lower the cutoffs in **Filter...**, or give the signal a higher rate |
| The pipeline's Analysis step refuses to run | It needs an analysis config saved from the analysis app: choose it in **Config file** on the Analysis tab, and keep the repository's `analysis` folder on the MATLAB path. **Open in the analysis app** makes one. A figure a dataset cannot draw is a *skipped* row with its reason; the other figures still run ([Analysis tab](Analysis-Tab)) |
| My stars or notes are gone | Stars and notes are files beside the dataset's outputs (`<Name>_favorites.json`, `<Name>_notes.json`). They are gone only if those files were not copied or moved with the outputs. Unit stars and notes belong to the sort they were made on: they come back if that sort does ([Stars, notes and tags](Output-Files#stars-notes-and-tags)) |

More: [Analysis app guide](Analysis-App-Guide), [Analysis app](Analysis-App).

## Dataset browser

| Problem | Cause and fix |
| --- | --- |
| The window cannot reach the folder (`DatasetBrowser:NoRoot`) | The project folder or its share is not connected, or the path is mistyped. Fix **Project root** and press **Scan** |
| **Compute** says no dataset is ticked (`DatasetBrowser:NoneTicked`) | Tick datasets in the **Use** column, or press **Tick shown only**. The filter only hides rows; hidden rows keep their ticks |
| **Compute** says no dataset gave rows (`epochMatrix:NoData`) | Either the ticked datasets lack the chosen **Data** (the note above the Data boxes counts them, for example *3 of 12 ticked lack LFP (skipped)*), or the event and trial settings leave no epochs. Run the missing step in the pipeline app, or open **Epochs per group** (Trials tab) and **Epoch Diagram** (Event tab) to see what the settings cut |
| A dataset is not in the result, and its **Cached** says `skipped` | There was nothing to compute for it with these settings, usually because it lacks the data you asked for. It is tried again at the next **Compute** |
| **Cached** says `old` | The settings, or the dataset's output files, changed since that part was computed: you re-sorted it, curated it in phy, or ran a pipeline step again. A tag or variable edit counts too, because it rewrites the manifest. **Compute** computes only the datasets that are old |
| The browser does not see my new sort or phy curation | It takes a snapshot of each dataset's files at **Scan**. Press **Scan** again, then **Compute** |
| **Epochs per group** or a trial raster window is empty | Rasters need **Keep single trials** ticked (above **Compute**) before you compute (`epochMatrixRaster:NoEpochs`). **Epochs per group** is in red when the settings give no epochs: the text says why |
| A dataset failed (`DatasetRuns:DatasetFailed`) | That dataset is left out of the result and tried again next time; its **Cached** column says `error`, and the message is in the status line and the Command Window |
| **Compute** is slow with **Workers** above 0 and warns `DatasetRuns:Serial` | The Parallel Computing Toolbox, or a process pool, was not available, so the datasets were computed one after another. Set **Workers** to 0, or check the toolbox |
| MATLAB runs out of memory | The browser keeps the data it read in memory, so the next **Compute** reads no file again. Turn off **Cache → Keep loaded signals in memory**, pick a smaller **Cache → Memory for loaded data**, or free it now with **Cache → Clear loaded data** |
| Warning `DatasetBrowser:NotSaved` | The project folder cannot be written (a read-only share, say), so `DatasetBrowser_results.mat` is not saved. The result stays while the window is open |
| A post-processing script failed (`DatasetBrowser:ScriptFailed`) | The status line names the script and the line of its error. The result is kept; fix the script and press **Run now** |
| The scripts in the list cannot be removed | The scripts that come with the program are always listed, first. **−** removes only scripts you added with **+** |

The browser's full list of error and warning names is in [Errors and warnings](Dataset-Browser#errors-and-warnings); the walk-through is in the [Dataset browser guide](Dataset-Browser-Guide).

## Configs and the app

| Problem | Cause and fix |
| --- | --- |
| `EphysPipelineConfig:BadSchema` when opening a config | The file is not a pipeline config of this version. Configs have `"schema": "ephys-pipeline-config"` and `"version": 1` |
| Warnings about dropped fields when opening a config | The file has fields this version does not know; they are ignored. Save the config to rewrite it cleanly |
| `Undefined function 'xregion'` | MATLAB older than R2023a |
| The window opens off-screen or with odd settings | Close the app and reset its preferences: `AppPrefs.rmpref("EphysPipelineApp")`. That also forgets a kept Kilosort4 queue, the remembered folders and the table sorts |
| Manual artifacts, probe, exclusions, bad channels, tags or variables disappeared | They live in `<Name>_manifest.json` inside the recording folder. If the folder was copied without that file, the state stays behind with the old copy |
| A config's project is not found after **Open config...** | The config names a project folder that is not on this computer. Set **Project root** on the Project tab and press **Scan**; **Run pipeline** and **Show plan** need a scan of the config's own root |
| The **Database** lamp says *attention* | The lab database cannot be used from this computer yet: no password stored, the login refused, the Database Toolbox missing, or the CarasLabDB repository missing from the MATLAB path or too old (`git pull` it). Point at the lamp: it says which. The apps work without the database meanwhile ([Lab database](Lab-Database)) |
| The **Database** lamp says *offline* | The database server did not answer. Keep working: what the apps record waits on this computer and is sent once the server answers |
| The **Database** lamp says *· N need you* | Records are held or failed, for example for a subject the database does not have, a storage root not mapped here, a record made under another login, or a file that changed after it was recorded. Open **File → Database...**, read each one's note in the outbox, fix it, then **Release** (held) or **Retry** (failed) |

## Copying sessions

| Problem | Cause and fix |
| --- | --- |
| The Copy tab or the scheduled copy refuses to run on macOS or Linux | Copying uses robocopy and Windows PowerShell, and the scheduled copy the Windows Task Scheduler: they are Windows only ([Platforms](Platforms)). Copy the session folders with the system's own tools (rsync, cp); the pipeline reads them where they are |
| **Find sessions** fails with `RootNotFound` | The lab share is not connected, or a root path is wrong |
| Open Ephys sessions are not listed | Add their share to **Recording roots** (roots are separated by `;`). The session folders must be named `<SUBJ>_<yyyy-MM-dd>_<HH-mm-ss>` (any appended text is fine) inside a folder named after the subject; other names are skipped and listed in the log. TDT blocks are named `<SUBJ>-<yyMMdd>-<HHmmss>` |
| I closed the app during a copy | The copy runs outside MATLAB and finishes the files, but nothing verifies them or writes `session_manifest.json`. Press **Copy selected** again for those sessions: with **If it exists** = `resume` they are checked and completed |
| A session is `skipped`: "another copy ... is writing this session now" | A scheduled copy (or a copy in another MATLAB) is copying the same session at that moment. Copy it again when that copy has finished |
| A session is `skipped`: "the source changed ... ago, within the ... quiet time" | Its files changed recently, so it may still be recording or syncing to the share. A later scheduled run takes it; lower **Quiet (min)** if the files really are complete |
| The scheduled copy's status line says it runs only while you are signed in, and nothing was copied overnight | You were signed out (or the computer restarted). Save the schedule with **even when I am signed out**, or stay signed in with the screen locked |
| The status line says Windows could not sign in with the saved password | Your Windows password changed since the schedule was saved. Save the schedule again |
| The status line says Windows does not let this account run tasks while signed out | The account (for example on a managed domain) may not run tasks with a stored password. Use **while I am signed in** |
| The status line says the code or the MATLAB is no longer there | The repository moved, or MATLAB was upgraded. Save the schedule again from the MATLAB and the code you use now |
| A scheduled run reports sessions `needs_stitching` | ePsych was restarted during that recording. Stitch its files on the Copy tab and copy it from there; the scheduled copy never copies them on its own |
| The last run "stopped before it finished" | MATLAB was closed or the computer shut down during the run. The next run completes any partial copy; `matlab.log` in `%LOCALAPPDATA%\ephys_analysis\copy_schedule` has MATLAB's own output |
| **Copy outputs to** or **Copy files for the analysis app** is refused | The two cannot be combined with **move**: a move removes the outputs here once they are copied, and the files for the analysis app are read from them. Use **copy**. A Run with **Copy files for the analysis app** ticked also needs a destination chosen once in the **File → Copy files for the analysis app...** window |
| A run is refused while outputs are being moved | The move would remove what the new Run reads. Wait for it to end, or press **Stop copying...** on the Run tab |

## Cleaning up

| Problem | Cause and fix |
| --- | --- |
| The raw recording is kept, although I ticked **Raw recording files** | **Why** says the reason. Only recordings the Copy tab copied (with a `session_manifest.json`) can go, and only while the source still holds each file with the same size. A recording copied by hand, or whose source has moved or changed, is always kept |
| **Delete files...** (or **Recycle files...** / **Move files...**) stays disabled | Press **Preview** first. A change of the kinds to remove, or of the ticked datasets, discards the preview |
| **Delete files...** says the pipeline, a copy or a Kilosort4 run is under way, or that Kilosort4 runs are queued | Any of them may be using the files. Wait until it has finished; queued runs that have not started can be dropped with **Stop queue** on the Run tab |
| Some files were left in place | Each file is checked again just before it is removed; one that changed size since the preview, or whose source changed, is skipped. The log says which. Preview again |
| **Move to the Recycle Bin** skipped files | Windows keeps a file in the Recycle Bin only on a local fixed drive whose bin is not set to remove files at once, and only when it fits the bin's **Maximum size**; otherwise it would delete the file for good, so the file is skipped instead. Use **Delete permanently** or **Move to a folder** for those. The Recycle Bin is Windows only ([Platforms](Platforms)) |
| I want to run a step again from scratch | On the Clean up tab, under **Remove what a preprocessing step wrote**, tick the step (none is ticked by default): Sorting, Signals, Spikes, Behavior, Artifacts or Export (the NWB file and its checker findings). Press **Preview**, check the list, then **Delete files...** (or recycle or move them). The manifest, with your probe, exclusions, manual periods and approved pairing, stays |
| A dataset disappeared after a clean up | Its raw recording was removed, so it is no longer a recording and a rescan drops it. Its outputs are still there. Copy it back on the Copy tab to process it again; `<Name>_cleanup.json` says where each file came from |

## Reporting a problem

**Help → Report an issue on GitHub...** (and **Request a feature on GitHub...**) in the pipeline app, and the same items in the analysis app's Help menu, write a report from your session. A dialog shows the whole report before anything is sent. Tick boxes choose what goes in: system information (MATLAB, the operating system, the version of this code), the pipeline options (**this carries your file paths**) and the last lines of the logs and the last error. Nothing leaves the app until you press **Open on GitHub**, which opens a new issue with the report filled in for you to review and submit; **Copy report** puts it on the clipboard instead. See [Reporting an issue](App-Overview#reporting-an-issue).

## FAQ

**Do I need Python?** Only for spike sorting (Kilosort4 or a SpikeInterface sorter), the probe designer (and the channel mapper's probeinterface import), the NWB export and the kCSD connector. Everything else runs in MATLAB.

**Does it run on macOS or Linux?** The pipeline, the analysis app, the dataset browser and the apps have paths for both, not yet run there. Copying sessions, the scheduled copy, the Recycle Bin, the Run tab's resource monitor and the Project tab's **Copy manifests** are Windows only. See [Platforms](Platforms).

**Does the pipeline change my recordings?** No. Recording files are only read. The one file it writes into a recording folder is `<Name>_manifest.json` (plus, for Open Ephys sessions read as one dataset per recording, the part folders, and, with the lab database on, `<Name>_labdb.json`); all other outputs go to the output folder. Only the [Clean up tab](Clean-Up-Tab) deletes recording files, when you ask it to, and only local copies whose source still holds the same file; it leaves `<Name>_cleanup.json` in the folder.

**Can I use data from a system other than Intan?** Yes. Open Ephys GUI sessions (Binary, Open Ephys format and NWB) and TDT Synapse blocks are read directly ([Open Ephys sessions](Project-Tab#open-ephys-sessions), [What Scan does](Project-Tab#what-scan-does)). For anything else, convert it to a flat binary file with a `recording.json` descriptor ([Custom recording formats](Custom-Recording-Formats)).

**Where are my per-recording choices stored?** In each recording's manifest: probe, excluded channels, the channels left out of the common reference, bad channels, manual artifact periods and moved artifact edges, associated sorted output and behavior session, approved trial cuts, tags and variables. The config holds only settings that apply to every dataset.

**Where do I look at my results?** In the [analysis app](Analysis-App-Guide) for figures and reports of single datasets (and across sessions), and in the [dataset browser](Dataset-Browser-Guide) for one table over many datasets. The pipeline app's **File → Open analysis app...** opens the first on your project; the browser opens from MATLAB with `DatasetBrowser("<project folder>")`. The pipeline's Review tab shows the sorted units of one dataset.

**What is the difference between the analysis app and the dataset browser?** The analysis app draws figures (a raster over a PSTH, a heat map, a probe map, …) for each unit, channel or dataset and writes them with a report. The dataset browser pools many datasets into one result, `data(row, time, group)`, with one row per unit or channel, which you can pass on to a script or another toolbox.

**How do I get my data into FieldTrip, Chronux, neuroGLM, mTRF or a current source density toolbox?** From the dataset browser: its post-processing scripts build the structures those toolboxes take from the result or from whole sessions ([Dataset browser guide](Dataset-Browser-Guide)). The pipeline's Export step writes NWB files only.

**How do I run the same processing on another computer, or without the app?** Copy the recordings (with their manifests) and the saved config, then use a generated script (**File → Generate script**) or load the config in MATLAB ([Running pipelines from scripts](Running-Pipelines-from-Scripts)). Adjust the project root if the path differs. Each run also saves its config as a standalone script, `<Project root>/pipeline_<name>.m`.

**How do I look at the outputs on another computer?** **File → Copy files for the analysis app...** copies just the files the analysis app reads. Open that folder as the project there ([Copies of outputs](Output-Files#copies-of-outputs)).

**Which code and settings made this file?** Every output records its provenance: the code version (release, git commit, uncommitted changes), MATLAB, the machine and, for a pipeline run, the run's id and the whole config. Each run also writes a record, `pipeline_runs/<runId>_<name>.json`, under the output root (else the project root). See [Provenance and run records](Output-Files#provenance-and-run-records). With the lab database on, the database knows too, with the files each step read: the manifest viewer's **Database** tab, and its **Lineage of the file...**.

**What is the difference between Show plan and Rehearse (no files)?** **Show plan** only lists what would happen and writes nothing. **Rehearse (no files)** runs every step in dry-run mode: nothing is written (no manifest, cache, behavior or output file), no artifact detection reads the recording, and each step reports what it would do. Sorting writes only the run's settings and script, into a `dryrun` folder, so you can check them.

**Why does sorting write a copy of the recording?** Kilosort4 sorts a `.bin` file, and a SpikeInterface sorter reads the same one. The Sorting step writes `<Name>.bin` with the artifact periods erased and, when one is set, the common reference subtracted, then sorts that file ([Sorting tab](Sorting-Tab#what-a-sorting-run-does)). Once sorted, only phy's trace view and the spike waveforms need it; the Clean up tab removes it.

**How do I get curated phy labels into my outputs?** Curate in phy and save. The Review tab, the analysis app and the dataset browser read the units from the sort folder each time, so they have phy's labels at once (the browser after a new **Scan**). The NWB file holds a copy: run the Export step again with **Overwrite existing** ticked.

**What are tags for?** A tag is a short label you put on a dataset (`pilot`, `cohort-3`) to group and find datasets. The pipeline app, the analysis app and the dataset browser can all filter by tag, and the pipeline app and the dataset browser edit them; no step reads them, so they never change a result ([Dataset tags](Project-Tab#dataset-tags)).

**What are variables for?** A variable is a value you record on a dataset: a probe depth, a dose, a cohort number, with its units. All three tools edit them: click a dataset's **Variables** cell. They go into the output files, the result tables as a `var_<name>` column, and the reports, and a figure's labels can print them (`{probeDepth}`); no step reads them ([Dataset variables](Project-Tab#dataset-variables)).

**What is the lab database for?** It is optional. If your lab runs CarasLabDB, the apps record there which recordings there are, which files each step wrote, from what, and where those files are now, and **File → Open from database...** finds recordings, and the folders on this computer that hold them and their outputs. Without it, everything works the same ([Lab database](Lab-Database)).

**How do I tell the apps about a problem?** See [Reporting a problem](#reporting-a-problem).
