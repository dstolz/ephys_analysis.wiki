Common problems, what causes them, and what to do. Installation problems (Python environments, GPU, phy) are covered in [Installation](Installation#troubleshooting-installation).

## Scanning and metadata

| Problem | Cause and fix |
| --- | --- |
| **Scan finds no datasets** | A dataset is a folder that **directly** contains Intan `*.rhd` files, an Open Ephys session folder (the one holding `Record Node <id>`), or a folder with a `recording.json` with `"schema": "ephys-recording/1"`. Folders holding only `.dat` files need their `info.rhd`. Check **Project root** points at a parent of those folders, and that **Recursive** is on when they are more than one level down |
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
| Plan says `error: unit identity` for Spikes or Export rows | Units are labelled from the dataset name, and this name does not match **Name pattern**. Edit the pattern on the [Project tab](Project-Tab#name-pattern-and-token-columns) until the status text says all names match. The pattern needs `SubjectID`, `Date` and `Time` tokens with date/time formats |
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
| `no probe` in the plan | Assign a probe map on the [Probe tab](Probe-Tab) or set a **Default probe** |
| `probe-channel mismatch` | The probe map has more sites than the recording has channels. Pick the right map |
| Validation error on **Sorting / Execution** | Sorting runs in the background, but Spikes (sorted units) or Export (units) in the same run need its output. Set **Execution** to **Blocking (wait)**, or run those steps after sorting finishes |
| A sorting run fails | Read `<output folder>/kilosort4/ks4_run.log` and `ks4_status.json` (`message`, `traceback`). For the SpikeInterface engine, then run its driver with `--check` ([Sorting tab](Sorting-Tab#dry-runs-and-checking-the-environment)) to test the environment and recording without sorting |
| Units end up on the wrong channels, or probe sites are "disabled at acquisition" in the log | The SpikeInterface engine matches probe channels to recording channels by **channel number**; the native engine by **position** in the `.bin`. Recordings that skip channel numbers can map differently in the two. See [Sorting tab](Sorting-Tab#things-to-know) and [Python drivers](Python-Drivers) |
| A dataset is not sorted: the artifact periods cover more than half the recording | Kilosort4 would find no spikes. Check the automatic detection on the [Artifacts tab](Artifacts-Tab) (usually a threshold too low for the method) and the manual periods |
| Sorting an Open Ephys NWB session fails with the SpikeInterface engine | Its reader needs `h5py`: `conda install -n kilosort h5py`. Or use the native engine (**Engine** on the Sorting tab), which reads the file in MATLAB |
| A Kilosort4 field value seems ignored | A text field that cannot be parsed falls back to its default. Retype it; **Optimize for probe** reports parse errors |
| Closing the app did not stop sorting | Background Python processes keep running by design. Their `ks4_status.json` appears when they finish. To end one, use the Run tab's [**Stop runs...**](Run-and-Flow-Tabs#stopping-a-run) (or `EphysDataset.stopSortRun(statusFile)`) while the app is open. Runs still [queued](Run-and-Flow-Tabs#queued-kilosort4-runs) are dropped (the app asks first); their run files are written, so running the Sorting step again starts them |
| A background run failed with "the process exited without writing ks4_status.json" | Python never got far enough to report: a wrong **Python exe**, a missing conda env, or a crash. The process left `ks4_exit.txt`, so the run counts as failed and frees its slot. Read `ks4_run.log` in the run folder |
| The Run stays busy on "waiting for a free Kilosort4 slot" | **Kilosort4 runs at once** runs are already going (from this Run or an earlier one). Raise the number on the Run tab, or tick **Queue the waiting runs; the Run goes on** so the Run moves on and the monitor starts the rest |
| Two runs at once share one GPU on a multi-GPU machine | Kilosort4 takes the first GPU unless told otherwise. List the GPUs in the Run tab's **GPUs** box (`cuda:0, cuda:1`, `Sorting.Devices`) |
| **Open in phy** does nothing / fails | `params.py` must exist in the associated folder. Set **Phy command** to how phy is installed. Blank uses the `phy` executable of a `phy` conda environment found next to the Python exe's conda install, else `conda run -n phy phy` (which needs `conda` on PATH). A failing launch keeps its console window open with the error |

## Artifacts

| Problem | Cause and fix |
| --- | --- |
| Almost everything is flagged | With **Absolute microvolts** or **Common-mode**, **Threshold** is in µV, and the default 9 µV is far too low. Use hundreds to thousands of µV for those methods |
| The Visualize overlay disagrees with the Artifacts preview | The overlay runs the detector on the *display* data (after display filters, referencing, decimation). Turn display filters off to compare |
| Each background sorting launch takes long before Python starts | Automatic detection scans the whole recording in MATLAB first. Run the `artifacts` step (cached in `<Name>_artifacts.json`) before sorting |

## Signals, spikes, exports

| Problem | Cause and fix |
| --- | --- |
| Out of memory in the Signals step | It reads the whole recording in single precision; peak use is about twice the recording's size. Process fewer channels (**Keep amp channels**), or split long recordings |
| Large deflections at the start and end of filtered signals | Zero-phase IIR filters leave edge transients, up to about 2 s for a 1 Hz high-pass. Discard the edges in analysis |
| `error: LFP_Fs above the recording rate` | `LFP_Fs` (or `MUA_Fs`) exceeds the recording's sample rate |
| Export plan says `no extract file` | Export reads the Signals files. Run Signals first, or include it in the same run |
| Outputs were not updated after curation in phy | Existing files are skipped. Tick **Overwrite** on the Spikes and Export tabs and run them again |
| The parallel run is not faster | Every worker reads the disk; on a slow external disk, parallel reads are no faster. The worker count is also capped by free memory. Compare the **Seconds** column of both runs |
| Review firing rates differ from mine | The Review tab divides by the time of each unit's last spike, not the recording duration |

## Configs and the app

| Problem | Cause and fix |
| --- | --- |
| `EphysPipelineConfig:BadSchema` when opening a config | The file is not a pipeline config of this version. Configs have `"schema": "ephys-pipeline-config"` and `"version": 1` |
| Warnings about dropped fields when opening a config | The file has fields this version does not know; they are ignored (`cfg.LoadWarnings` lists them). Save the config to rewrite it cleanly |
| `Undefined function 'xregion'` | MATLAB older than R2023a |
| `findpeaks` behaves differently in my own code | The bundled Chronux has its own `findpeaks`, which shadows the Signal Processing Toolbox's. See [Installation](Installation#2-put-the-repository-on-the-matlab-path) |
| The window opens off-screen or with odd settings | Close the app and reset its preferences: `rmpref('EphysPreprocessingApp')` |
| Manual artifacts, probe or exclusions disappeared | They live in `<Name>_manifest.json` inside the recording folder. If the folder was copied without that file, the state stays behind with the old copy |

## Copying sessions

| Problem | Cause and fix |
| --- | --- |
| **Find sessions** fails with `RootNotFound` | The NAS drive is not mounted, or a root path is wrong |
| Open Ephys sessions are not listed | Add their share to **Recording roots** (roots are separated by `;`). The session folders must be named `<SUBJ>_<yyyy-MM-dd>_<HH-mm-ss>` (any appended text is fine) inside a folder named after the subject; other names are skipped and listed in the log |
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
| **Remove files...** stays disabled | Press **Preview** first. A change of the kinds to remove, or of the ticked datasets, discards the preview |
| **Remove files...** says the pipeline, a copy or a Kilosort4 run is under way | Any of them may be using the files. Wait until it has finished |
| Some files were left in place | Each file is checked again just before it is deleted; one that changed size since the preview, or whose source changed, is skipped. The log says which. Preview again |
| A dataset disappeared after a clean up | Its raw recording was removed, so it is no longer a recording and a rescan drops it. Its outputs are still there. Copy it back on the Copy tab to process it again; `<Name>_cleanup.json` says where each file came from |

## FAQ

**Do I need Python?** Only for spike sorting and the probe designer. Everything else runs in MATLAB.

**Does the pipeline change my recordings?** No. Recording files are only read. The one file it writes into a recording folder is `<Name>_manifest.json` (plus, for Open Ephys sessions read as one dataset per recording, the part folders); all other outputs go to the output folder. Only the [Clean up tab](Clean-Up-Tab) deletes recording files, when you ask it to, and only local copies whose source still holds the same file.

**Can I use data from a system other than Intan?** Yes. Open Ephys GUI sessions (Binary, Open Ephys format and NWB) are read directly ([Open Ephys sessions](Project-Tab#open-ephys-sessions)). For anything else, convert it to a flat binary file with a `recording.json` descriptor ([Custom recording formats](Custom-Recording-Formats)), or write a reader class ([Extending the pipeline](Extending-the-Pipeline)).

**Where are my per-recording choices stored?** In each recording's manifest: probe, exclusions, manual artifact periods, associated sorted output and behavior session, approved trial cuts. The config holds only settings that apply to every dataset.

**How do I run the same processing on another computer, or without the GUI?** Copy the recordings (with their manifests) and the saved config, then run `EphysPipeline(EphysPipelineConfig.load(file)).run()`, or a generated script ([Running pipelines from scripts](Running-Pipelines-from-Scripts)). Adjust `Project.Root` if the path differs.

**What is the difference between Plan and Dry run?** **Plan** only lists what would happen and writes nothing. **Dry run** runs the pipeline: probe, behavior and artifacts run as usual, while sorting, signals, spikes and export only report. A sorting dry run also writes the run's settings (`si_config.json` or `settings.json`) and the driver script so you can check them.

**Why are there two ways to run Kilosort4?** The default engine sorts through SpikeInterface directly from the raw recording (no copy of the data), with optional SpikeInterface preprocessing. The native engine writes a Kilosort4 `.bin` file (artifact periods zeroed) and runs Kilosort4 on it without SpikeInterface. Pick one with **Engine** on the [Sorting tab](Sorting-Tab#what-a-sorting-run-does).

**How do I get curated phy labels into my outputs?** Curate in phy and save. Then rerun the Spikes and Export steps with **Overwrite** on: units are read from the sorted output each time, and phy's labels take precedence.
