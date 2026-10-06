Common problems, what causes them, and what to do. Installation problems (Python environments, GPU, phy) are covered in [Installation](Installation#troubleshooting-installation).

## Scanning and metadata

| Problem | Cause and fix |
| --- | --- |
| **Scan finds no datasets** | A dataset is a folder that **directly** contains Intan `*.rhd` files, an Open Ephys session folder (the one holding `Record Node <id>`), a TDT Synapse block (a `*.tsq` file), or a folder with a `recording.json` with `"schema": "ephys-recording/1"`. Folders holding only `.dat` files need their `info.rhd`. Check **Project root** points at a parent of those folders, and that **Recursive** is on when they are more than one level down |
| An Open Ephys session is refused because it has several recordings | **Open Ephys:** is set to **single recording only**. Choose **join recordings (one dataset)** or **one dataset per recording** ([Open Ephys sessions](Project-Tab#open-ephys-sessions)) |
| An Open Ephys session warns about several Record Nodes or streams | Blank **Record node** / **Stream** read the lowest node id and the stream with the most headstage channels. Type the one you want on the Project tab |
| Validate reports an `acquisition` error on `OpenEphys.RecordNode` | **Record node** must be blank or a number (e.g. `101`) |
| Open Ephys datasets show `-` in every token column | The default name pattern is for Intan names. Use `{SubjectID}_{Date:yyyy-MM-dd}_{Time:HH-mm-ss}*`, which the status bar suggests after the scan |
| A dataset shows no sample rate, channels or duration | Its headers could not be read. The warning in the Command Window says why. Fix the files, then **Refresh metadata** |
| `IntanReader:refreshMetadata:ChannelMismatch` | The `.rhd` files in one folder have different amplifier channel counts. A recording must keep one channel set: move the odd files to their own folder |
| A warning about a partial data block | The last `.rhd` file ends mid-block (the recording was cut off). Only whole blocks are used |
| The same folder name appears twice | Datasets are told apart by their **Key** (path relative to the project root), so that is fine. But with an **Output root**, both would write to `<Output root>/<Name>`: the plan reports `duplicate output` and blocks the run. Leave **Output root** blank or rename one folder |

## Name pattern and unit labels

| Problem | Cause and fix |
| --- | --- |
| Plan says `error: unit identity` for Export rows | Units are labelled from the dataset name, and this name does not match **Name pattern**. Edit the pattern on the [Project tab](Project-Tab#name-pattern-and-token-columns) until the status text says all names match. The pattern needs `SubjectID`, `Date` and `Time` tokens with date/time formats |
| Plan says `error: unit label collision` | Two recordings of the same subject start in the same minute, so their unit labels would be identical, and the pipeline refuses to write those units. The check covers the ticked datasets and every dataset that already has sorted output. Usually one of the two is a duplicate copy of a recording inside the project: remove it |
| Subjects in labels include a prefix like `SUBJ-ID-` | Put the fixed text in the pattern: `SUBJ-ID-{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}` |

## Trials and behavior

| Problem | Cause and fix |
| --- | --- |
| **WARNING: … COUNT MISMATCH** on the Trials tab | The recording and the behavior session don't cover the same trials. Cut trials or intervals from the start or end until the counts agree, then **Approve pairing** ([Trials tab](Trials-Tab#how-trials-are-paired)) |
| A pairing I approved is shown as stale | The session file, the trial line, its polarity or its intervals changed since approval, so the recorded cuts no longer apply. Review and approve again |
| `no trial line` | The recording has no digital line named like **Trial line** (default `InTrial`). Check the line names in the Trials tab's lines table. Open Ephys lines are `TTL1`, `TTL2`, …: type `InTrial` in the **Name** cell of the right one ([Naming digital lines](Trials-Tab#naming-digital-lines)) |
| `unmatched` / `ambiguous` sessions | No session file, or several, fit the recording. Check the search folders and **Match** rule, or use **Associate file...** |
| A copied session has no behavior file associated | Scan associates the Epsych2 file in the recording folder only when there is exactly **one**. With several (e.g. copied before stitching), use **Associate file...**, or stitch them on the Copy tab and copy again |
| Auto approval left some pairings for review | It only approves pairings whose counts match without cuts. A count mismatch, or cuts you made, need **Approve pairing** by hand |
| **Prefetch ticked** says there is nothing to prefetch | It acts only on the datasets ticked in the Project table that have an Epsych2 session. Tick them first |
| Trial onsets fall where trials end, or the intervals look like the gaps between trials | The line's TTL logic is inverted (active low). Tick **Inverted** for that line on the Trials tab |

## Probes and sorting

| Problem | Cause and fix |
| --- | --- |
| `no probe` in the plan | Assign a probe map on the [Probe tab](Probe-Tab), add a **Probe rule** for the subject (with **Assign automatically**), or set a **Default probe** |
| `probe-channel mismatch` | The probe map has more sites than the recording has channels. Pick the right map |
| `EphysDataset:runKilosort:BadProbe`: Kilosort4 could not read the probe | The map breaks a rule Kilosort4 relies on: a missing `kcoords` or `n_chan`, a list other than the site arrays (site names, say), a one-site array written as a bare number. The Probe tab lists the problems; fix the file ([Kilosort4 probe JSON](File-Formats#kilosort4-probe-json)) |
| Validation error on **Sorting / Execution** | Sorting runs in the background, but Export with sorted units (or a sorted-unit plot of the Analysis step) in the same run needs its output. Set **Execution** to **Blocking (wait)**, or run Export and Analysis after sorting finishes |
| A sorting run fails | Read `<output folder>/kilosort4/ks4_run.log` and `ks4_status.json` (`message`, `traceback`); for a SpikeInterface sorter, `si_run.log` and `si_status.json` in `<output folder>/si_<sorter>/`. A **Dry run** writes the run's `settings.json` and `run_ks4.py` (`si_params.json` and `run_si.py`) into the run folder's `dryrun/` without sorting, to check the settings, the probe and the paths ([Sorting tab](Sorting-Tab#dry-runs-and-checking-the-environment)); [Installation](Installation#7-verify-everything-works) checks the Python environment |
| Units end up on the wrong channels | Probe sites are matched to `.bin` rows (the probe's 0-based `chanMap`), never to hardware channel numbers. A recording with channels disabled at acquisition (gaps in the numbering) needs a probe map that accounts for the gap. See [Sorting tab](Sorting-Tab#things-to-know) and [Python drivers](Python-Drivers#channel-numbering-caveat) |
| A dataset is not sorted: the artifact periods cover more than half the recording | Kilosort4 would find no spikes (`EphysDataset:runKilosort:MostlySilenced`). Check the automatic detection on the [Artifacts tab](Artifacts-Tab) (usually a threshold too low for the method) and the manual periods |
| A Kilosort4 field value seems ignored | A field that does not parse keeps the last good value, and the status bar says why. Retype it |
| A setting in **Extra settings (JSON)** seems ignored | `run_ks4.py` drops any setting Kilosort4 does not accept, logs it in `ks4_run.log` and lists it as `dropped_params` in `ks4_status.json`. Check the name against Kilosort4's settings |
| A SpikeInterface sorter's parameter seems ignored | `run_si.py` drops a top-level name the sorter does not have, logs it in `si_run.log` and lists it as `dropped_params` in `si_status.json`. Nested objects merge key by key over SpikeInterface's defaults; the description beside the JSON on the [Sorting tab](Sorting-Tab#spikeinterface-sorters) names each parameter |
| **Sorter** offers only Kilosort4, or **Find SpikeInterface sorters** fails | The list comes from the Python exe (and Conda env) on the Sorting tab: install `spikeinterface[full]` there ([Installation](Installation#optional-spikeinterface-sorters)) and press **Find SpikeInterface sorters** again; the alert shows Python's own error. A sorter beyond `spykingcircus2`, `tridesclous2`, `lupin` and `simple` needs its own package in that env |
| Closing the app did not stop sorting | Background Python processes keep running by design, and the next launch follows them again: their log streams on, they take their slots, and one that ended meanwhile is logged as done or failed. To end one, use the Run tab's [**Stop runs...**](Run-and-Flow-Tabs#stopping-a-run) (or `EphysDataset.stopSortRun(statusFile)`) |
| Closing the app asks about queued runs | Runs still [queued](Run-and-Flow-Tabs#queued-kilosort4-runs) have not started. **Keep the queue for next time** offers them back once that project root is scanned again (**Queue them again** / **Drop them**); **Drop the queue** forgets them, and running the Sorting step again writes and starts them |
| A kept run cannot go back in the queue | The app lists why: the dataset is no longer in the project, a run file such as the `.bin` is gone, or Kilosort4 is already queued or going in its folder. Run the Sorting step for that dataset again. A run that was going when the computer restarted has no process left and is not followed; sorting its dataset again finishes it |
| A background run failed with "the process exited without writing ks4_status.json" | Python never got far enough to report: a wrong **Python exe**, a missing conda env, or a crash. The process left `ks4_exit.txt`, so the run counts as failed and frees its slot. Read `ks4_run.log` in the run folder |
| The Run stays busy on "waiting for a free Kilosort4 slot" | **Kilosort4 runs at once** runs are already going (from this Run or an earlier one). Raise the number on the Run tab, or tick **Queue the waiting runs; the Run goes on** so the Run moves on and the monitor starts the rest |
| Two runs at once share one GPU on a multi-GPU machine | Kilosort4 takes the first GPU unless told otherwise. List the GPUs in the Run tab's **GPUs** box (`cuda:0, cuda:1`, `Sorting.Devices`) |
| Validate warns that several Kilosort4 runs go on one GPU, or a run fails with `CUDA out of memory` | With **Kilosort4 runs at once** 2 or more and at most one GPU listed, every background run shares that GPU, and together they can run out of its memory. Lower **Kilosort4 runs at once**, or list one GPU per run |
| **Open in phy** does nothing / fails | `params.py` must exist in the associated folder. Set **Phy command** to how phy is installed. Blank uses the `phy` executable of a `phy` conda environment found next to the Python exe's conda install, else `conda run -n phy phy` (which needs `conda` on PATH). On Windows a failing launch keeps its console window open with the error. On macOS and Linux the launch is untested ([Platforms](Platforms)): start phy from a terminal in the sort folder |

## Artifacts

| Problem | Cause and fix |
| --- | --- |
| Almost everything is flagged | With **Absolute microvolts** or **Common-mode**, **Threshold** is in µV. Changing **Method** puts in that method's default (1500 µV) only while the field still holds the previous method's default, so a threshold typed for *Running RMS* (say 9) stays and means 9 µV. Use hundreds to thousands of µV for those methods; **Validate config** warns below 50 µV |
| The Visualize overlay disagrees with the Artifacts preview | Nothing is detected on the displayed data. The orange periods are the Artifacts tab's **Detect / Preview** while its settings still hold, else the periods the last run used (`<Name>_artifacts.json`); the status line says which, and whether the current settings would find the same ones. Press **Detect / Preview** to see what the current settings find ([Visualize](Visualize-Tab#visualize)) |
| One noisy or dead channel shows up on every channel | The common reference (`Reference.Mode` CAR or CMR) is taken over the good channels only. Fill **Left out** on the Artifacts tab, or press **Suggest**, which leaves out the channels whose noise floor lies outside the **Good noise** band (`Reference.BadLow` / `BadHigh`). Channels excluded on the Probe tab stay out too |
| Each background sorting launch takes long before Python starts | Automatic detection scans the whole recording in MATLAB first. Run the `artifacts` step (cached in `<Name>_artifacts.json`) before sorting |

## Signals, spikes, exports

| Problem | Cause and fix |
| --- | --- |
| Out of memory in the Signals step | It reads the whole recording in single precision; peak use is about twice the recording's size. Process fewer channels (**Keep amp channels**), or split long recordings |
| Large deflections at the start and end of filtered signals | Zero-phase IIR filters leave edge transients, up to about 2 s for a 1 Hz high-pass. Discard the edges in analysis |
| `error: LFP_Fs above the recording rate` | `LFP_Fs` (or `MUA_Fs`) exceeds the recording's sample rate |
| `EphysPipelineConfig:SignalsMUAIntegration`: MUA integration must be at most `MUA_Fs / 2` | The MUA's integration is a low-pass at `MUA_IntegrationHz` before it is resampled to `MUA_Fs` (after Lakatos et al. 2005), so it must not exceed the new Nyquist frequency. Lower the integration or raise `MUA_Fs` |
| Export plan says `no extract file` | Export reads the Signals files. Run Signals first, or include it in the same run |
| `<Name>_spikes.mat` has no sorted units | The Spikes step writes threshold detections only. Sorted units stay in the sort folder: read them with `out.Units` ([Loading outputs](Loading-Outputs)) or `ds.readSortedUnits()`, or take them from the Export files |
| Detected spikes cluster around artifacts | With **Artifact periods** = *Reject the events inside them* (`Spikes.ArtifactMode = "reject"`, the default) an artifact can still ring into the samples around a period through the band-pass. *Erase them before detection* (`"erase"`) bridges each period with a line first, so it neither rings nor raises the threshold ([Spikes tab](Spikes-Tab#spikes)) |
| Export files were not updated after curation in phy | Existing files are skipped. Tick **Overwrite existing** (beside **Enable the Export step**) and run it again. The Review tab, the analysis and `out.Units` read the sort folder each time, so they need nothing |
| The epochs file's signals hold fewer epochs than its trials table has rows | By default an epoch that touches an artifact period is left out of the signals (`Export.EpochArtifacts = "drop"`; `EpochArtifact` flags it). `signals.<SIG>.info.keptTrials` names the rows a signal holds |
| The NWB export fails with `EphysDataset:exportNWB:NoPython`, or the Python cannot import pynwb | Set **Python (NWB)** on the Export tab (`Export.NWB.PythonExe`; blank uses the Sorting tab's) to an environment with pynwb and nwbinspector ([Installation](Installation#optional-a-python-for-the-nwb-export)) |
| The NWB export warns `EphysDataset:exportNWB:Inspector` | nwbinspector found issues of importance `CRITICAL` or above, usually a subject without species, sex or age: nothing is made up for metadata left blank. Fill them in on the Export tab (`Export.NWB`). Every finding is in `<Name>_nwbinspector.json` |
| The kCSD export stops with an error, or the plan says `error: no probe` for `export:kcsd` | It needs a probe (the dataset's own, a rule's or the default), at least `dim + 1` electrodes once the interpolated bad channels are left out, and no two electrodes at one position (`KCSDExport:Duplicate`, e.g. a 1-D layout forced on a probe with several columns) |
| A warning `...:NoUnitQuality` during Export | The sort's quality metrics could not be computed (the message says why); its units are exported without them. To skip the metrics, set `Export.UnitQuality = false` in the config (`UnitQuality=false` on an exporter) |
| The parallel run is not faster | Every worker reads the disk; on a slow external disk, parallel reads are no faster. The worker count is also capped by free memory. Compare the **Seconds** column of both runs |
| Review firing rates differ from mine | The Review tab divides each unit's spike count by the sorted time: from Kilosort4's `tmin` to `min(tmax, the recording's end)`, the whole recording by default. Only when the recording's length is unknown does the last spike end the span, and the summary says so |

## Configs and the app

| Problem | Cause and fix |
| --- | --- |
| `EphysPipelineConfig:BadSchema` when opening a config | The file is not a pipeline config of this version. Configs have `"schema": "ephys-pipeline-config"` and `"version": 1` |
| Warnings about dropped fields when opening a config | The file has fields this version does not know; they are ignored (`cfg.LoadWarnings` lists them). Save the config to rewrite it cleanly |
| `Undefined function 'xregion'` | MATLAB older than R2023a |
| `findpeaks` behaves differently in my own code | The bundled Chronux has its own `findpeaks`, which shadows the Signal Processing Toolbox's. See [Installation](Installation#2-put-the-repository-on-the-matlab-path) |
| The window opens off-screen or with odd settings | Close the app and reset its preferences: `AppPrefs.rmpref("EphysPipelineApp")`. That also forgets a kept Kilosort4 queue, the remembered folders and the table sorts |
| Manual artifacts, probe or exclusions disappeared | They live in `<Name>_manifest.json` inside the recording folder. If the folder was copied without that file, the state stays behind with the old copy |

## Copying sessions

| Problem | Cause and fix |
| --- | --- |
| The Copy tab or the scheduled copy refuses to run on macOS or Linux | Copying uses robocopy and Windows PowerShell, and the scheduled copy the Windows Task Scheduler: they are Windows only ([Platforms](Platforms)). Copy the session folders with the system's own tools (rsync, cp); the pipeline reads them where they are |
| **Find sessions** fails with `RootNotFound` | The NAS drive is not mounted, or a root path is wrong |
| Open Ephys sessions are not listed | Add their share to **Recording roots** (roots are separated by `;`). The session folders must be named `<SUBJ>_<yyyy-MM-dd>_<HH-mm-ss>` (any appended text is fine) inside a folder named after the subject; other names are skipped and listed in the log. TDT blocks are named `<SUBJ>-<yyMMdd>-<HHmmss>` |
| I closed the app during a copy | The copy engine runs outside MATLAB and finishes the files, but nothing verifies them or writes `session_manifest.json`. Press **Copy selected** again for those sessions: with **If it exists** = `resume` they are checked and completed |
| A session is `skipped`: "another copy ... is writing this session now" | A scheduled copy (or a copy in another MATLAB) is copying the same session at that moment. Copy it again when that copy has finished |
| A session is `skipped`: "the source changed ... ago, within the ... quiet time" | Its files changed recently, so it may still be recording or syncing to the NAS. A later scheduled run takes it; lower **Quiet (min)** if the files really are complete |
| The scheduled copy's status line says it runs only while you are signed in, and nothing was copied overnight | You were signed out (or the computer restarted). Save the schedule with **even when I am signed out**, or stay signed in with the screen locked |
| The status line says Windows could not sign in with the saved password | Your Windows password changed since the schedule was saved. Save the schedule again |
| The status line says Windows does not let this account run tasks while signed out | The account (for example on a managed domain) may not run tasks with a stored password. Use **while I am signed in** |
| The status line says the code or the MATLAB is no longer there | The repository moved, or MATLAB was upgraded. Save the schedule again from the MATLAB and the code you use now |
| A scheduled run reports sessions `needs_stitching` | ePsych was restarted during that recording. Stitch its files on the Copy tab and copy it from there; the scheduled copy never copies them on its own |
| The last run "stopped before it finished" | MATLAB was closed or the computer shut down during the run. The next run completes any partial copy; `matlab.log` in `%LOCALAPPDATA%\ephys_analysis\copy_schedule` has MATLAB's own output |

## Cleaning up

| Problem | Cause and fix |
| --- | --- |
| The raw recording is kept, although I ticked **Raw recording files** | **Why** says the reason. Only recordings the Copy tab copied (with a `session_manifest.json`) can go, and only while the source still holds each file with the same size. A recording copied by hand, or whose source has moved or changed, is always kept |
| **Delete files...** (or **Recycle files...** / **Move files...**) stays disabled | Press **Preview** first. A change of the kinds to remove, or of the ticked datasets, discards the preview |
| **Delete files...** says the pipeline, a copy or a Kilosort4 run is under way, or that Kilosort4 runs are queued | Any of them may be using the files. Wait until it has finished; queued runs that have not started can be dropped with **Stop queue** on the Run tab |
| Some files were left in place | Each file is checked again just before it is removed; one that changed size since the preview, or whose source changed, is skipped. The log says which. Preview again |
| **Move to the Recycle Bin** skipped files | Windows keeps a file in the Recycle Bin only on a local fixed drive whose bin is not set to remove files at once, and only when it fits the bin's **Maximum size**; otherwise it would delete the file for good, so the file is skipped instead. Use **Delete permanently** or **Move to a folder** for those. The Recycle Bin is Windows only ([Platforms](Platforms)) |
| A dataset disappeared after a clean up | Its raw recording was removed, so it is no longer a recording and a rescan drops it. Its outputs are still there. Copy it back on the Copy tab to process it again; `<Name>_cleanup.json` says where each file came from |

## FAQ

**Do I need Python?** Only for spike sorting (Kilosort4 or a SpikeInterface sorter), the probe designer (and the channel mapper's probeinterface import), and the NWB export. Everything else runs in MATLAB.

**Does it run on macOS or Linux?** The pipeline, the exports, the analysis and the apps have paths for both, not yet run there. Copying sessions, the scheduled copy, the Recycle Bin and the Run tab's resource monitor are Windows only. See [Platforms](Platforms).

**Does the pipeline change my recordings?** No. Recording files are only read. The one file it writes into a recording folder is `<Name>_manifest.json` (plus, for Open Ephys sessions read as one dataset per recording, the part folders); all other outputs go to the output folder. Only the [Clean up tab](Clean-Up-Tab) deletes recording files, when you ask it to, and only local copies whose source still holds the same file; it leaves `<Name>_cleanup.json` in the folder.

**Can I use data from a system other than Intan?** Yes. Open Ephys GUI sessions (Binary, Open Ephys format and NWB) and TDT Synapse blocks are read directly ([Open Ephys sessions](Project-Tab#open-ephys-sessions), [What Scan does](Project-Tab#what-scan-does)). For anything else, convert it to a flat binary file with a `recording.json` descriptor ([Custom recording formats](Custom-Recording-Formats)), or write a reader class ([Extending the pipeline](Extending-the-Pipeline)).

**Where are my per-recording choices stored?** In each recording's manifest: probe, exclusions, the channels left out of the common reference, manual artifact periods and moved artifact bounds, associated sorted output and behavior session, approved trial cuts. The config holds only settings that apply to every dataset.

**How do I run the same processing on another computer, or without the GUI?** Copy the recordings (with their manifests) and the saved config, then run `EphysPipeline(EphysPipelineConfig.load(file)).run()`, or a generated script ([Running pipelines from scripts](Running-Pipelines-from-Scripts)). Adjust `Project.Root` if the path differs. Each run also saves its config as a standalone script, `<Project root>/pipeline_<name>.m` (`Project.SaveScript`).

**Which code and settings made this file?** Every output records its provenance: the code version (release, git commit, uncommitted changes), MATLAB, the machine and, for a pipeline run, the run's id and the whole config, in `conversion.provenance` / `export.provenance` of a `.mat` or as JSON in the others. Each run also writes a record, `pipeline_runs/<runId>_<name>.json`, under the output root (else the project root). See [Provenance and run records](Output-Files#provenance-and-run-records).

**What is the difference between Plan and Dry run?** **Plan** only lists what would happen and writes nothing. **Dry run** runs every step in dry-run mode: nothing is written (no manifest, cache, behavior or output file), no artifact detection reads the recording, and each step reports what it would do. Sorting writes only the run's `settings.json` and `run_ks4.py`, into `kilosort4/dryrun/` (a SpikeInterface sorter's `settings.json`, `si_params.json` and `run_si.py` into `si_<sorter>/dryrun/`), so you can check them.

**Why does sorting write a copy of the recording?** Kilosort4 sorts a `.bin` file, and a SpikeInterface sorter reads the same one. The Sorting step writes `<Name>.bin` (`<Name>_ks4.bin` beside a binary-format recording's own `<Name>.bin`) with the artifact periods erased and, when one is set, the common reference subtracted (Kilosort4's own `do_CAR` is then off), at the recording's own resolution when it can, then runs `run_ks4.py` on it ([Sorting tab](Sorting-Tab#what-a-sorting-run-does)). Once sorted, only phy's trace view and the spike waveforms need it; the Clean up tab removes it.

**How do I get curated phy labels into my outputs?** Curate in phy and save. The Review tab, the analysis and `DatasetOutputs.Units` read the units from the sort folder each time, so they have phy's labels at once. The Export files hold a copy: rerun the Export step with **Overwrite** on.
