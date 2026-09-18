Common problems, what causes them, and what to do. Installation problems (Python environments, GPU, phy) are covered in [Installation](Installation#troubleshooting-installation).

## Scanning and metadata

| Problem | Cause and fix |
| --- | --- |
| **Scan finds no datasets** | A dataset is a folder that **directly** contains Intan `*.rhd` files, or a `recording.json` with `"schema": "ephys-recording/1"`. Folders holding only `.dat` files need their `info.rhd`. Check **Project root** points at a parent of those folders |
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
| `no trial line` | The recording has no digital line named like **Trial line** (default `InTrial`). Check the line names in the Trials tab's lines table |
| `unmatched` / `ambiguous` sessions | No session file, or several, fit the recording. Check the search folders and **Match** rule, or use **Associate file...** |
| Trial onsets fall where trials end, or the intervals look like the gaps between trials | The line's TTL logic is inverted (active low). Tick **Inverted** for that line on the Trials tab |

## Probes and sorting

| Problem | Cause and fix |
| --- | --- |
| `no probe` in the plan | Assign a probe map on the [Probe tab](Probe-Tab) or set a **Default probe** |
| `probe-channel mismatch` | The probe map has more sites than the recording has channels. Pick the right map |
| Validation error on **Sorting / Execution** | Sorting runs in the background, but Spikes (sorted units) or Export (units) in the same run need its output. Set **Execution** to **Blocking (wait)**, or run those steps after sorting finishes |
| A sorting run fails | Read `<output folder>/kilosort4/ks4_run.log` and `ks4_status.json` (`message`, `traceback`). Then run the driver with `--check` ([Sorting tab](Sorting-Tab#dry-runs-and-checking-the-environment)) to test the environment and recording without sorting |
| Units end up on the wrong channels, or probe sites are "disabled at acquisition" in the log | SpikeInterface matches probe channels to recording channels by the **number at the end of the channel ID**. Recordings that skip channel numbers, or span two ports (`A-000`, `B-000`), can map wrongly. See [Python drivers](Python-Drivers) |
| A Kilosort4 field value seems ignored | A text field that cannot be parsed falls back to its default. Retype it; **Optimize for probe** reports parse errors |
| Closing the app did not stop sorting | Background Python processes keep running by design. Their `ks4_status.json` appears when they finish |
| **Open in phy** does nothing / fails | `params.py` must exist in the associated folder. Set **Phy command** to how phy is installed (default `conda run -n phy phy`, which needs `conda` on PATH) |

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
| A session is `skipped`: "another copy ... is writing this session now" | A scheduled copy (or a copy in another MATLAB) is copying the same session at that moment. Copy it again when that copy has finished |
| A session is `skipped`: "the source changed ... ago, within the ... quiet time" | Its files changed recently, so it may still be recording or syncing to the NAS. A later scheduled run takes it; lower **Quiet (min)** if the files really are complete |
| The scheduled copy's status line says it runs only while you are signed in, and nothing was copied overnight | You were signed out (or the computer restarted). Save the schedule with **even when I am signed out**, or stay signed in with the screen locked |
| The status line says Windows could not sign in with the saved password | Your Windows password changed since the schedule was saved. Save the schedule again |
| The status line says Windows does not let this account run tasks while signed out | The account (for example on a managed domain) may not run tasks with a stored password. Use **while I am signed in** |
| The status line says the code or the MATLAB is no longer there | The repository moved, or MATLAB was upgraded. Save the schedule again from the MATLAB and the code you use now |
| A scheduled run reports sessions `needs_stitching` | ePsych was restarted during that recording. Stitch its files on the Copy tab and copy it from there; the scheduled copy never copies them on its own |
| The last run "stopped before it finished" | MATLAB was closed or the computer shut down during the run. The next run completes any partial copy; `matlab.log` in `%LOCALAPPDATA%\ephys_analysis\copy_schedule` has MATLAB's own output |

## FAQ

**Do I need Python?** Only for spike sorting and the probe designer. Everything else runs in MATLAB.

**Does the pipeline change my recordings?** No. Recording files are only read. The one file it writes into a recording folder is `<Name>_manifest.json`; all other outputs go to the output folder.

**Can I use data from a system other than Intan?** Yes. Convert it to a flat binary file with a `recording.json` descriptor ([Custom recording formats](Custom-Recording-Formats)), or write a reader class ([Extending the pipeline](Extending-the-Pipeline)).

**Where are my per-recording choices stored?** In each recording's manifest: probe, exclusions, manual artifact periods, associated sorted output and behavior session, approved trial cuts. The config holds only settings that apply to every dataset.

**How do I run the same processing on another computer, or without the GUI?** Copy the recordings (with their manifests) and the saved config, then run `EphysPipeline(EphysPipelineConfig.load(file)).run()`, or a generated script ([Running pipelines from scripts](Running-Pipelines-from-Scripts)). Adjust `Project.Root` if the path differs.

**What is the difference between Plan and Dry run?** **Plan** only lists what would happen and writes nothing. **Dry run** runs the pipeline: probe, behavior and artifacts run as usual, while sorting, signals, spikes and export only report. A sorting dry run also writes `si_config.json` and the driver script so you can check them.

**Why are there two ways to run Kilosort4?** The pipeline sorts through SpikeInterface directly from the raw recording (no copy of the data). Scripts can also write a Kilosort4 `.bin` file and sort that (`toBin` + `runKilosort`), for batch use or when you need the `.bin`.

**How do I get curated phy labels into my outputs?** Curate in phy and save. Then rerun the Spikes and Export steps with **Overwrite** on: units are read from the sorted output each time, and phy's labels take precedence.
