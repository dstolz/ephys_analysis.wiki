The **Artifacts** tab sets up automatic artifact detection and lists the artifact periods you marked by hand. Artifact periods are used by two steps:

- **Sorting** zeroes them in the recording that Kilosort4 sorts: with SpikeInterface `silence_periods`, or in the `.bin` the native engine writes;
- **Spikes** drops threshold detections inside them.

Recording files are never modified.

![Artifacts tab after Detect / Preview](images/app-artifacts-tab.png)

## Two sources of artifact periods

| Source | Where it comes from | Applies |
| --- | --- | --- |
| **Manual periods** | dragged on the [Visualize tab](Visualize-Tab) in **Mark Artifacts** mode; saved in the dataset's manifest | always, to Sorting and to Spikes |
| **Automatic detections** | the detector below, run over the whole recording by the pipeline's `artifacts` step | only when **Enable automatic detection** is on, and only to the steps ticked below it |

## Automatic detection settings

| Control | Meaning | Config field |
| --- | --- | --- |
| **Enable automatic detection** | run the detector in the `artifacts` step and use its periods | `Artifacts.Enabled` |
| **Dataset** | the active dataset, used by **Detect / Preview** and the manual-periods table | |
| **Method** | how a sample is flagged on one channel (table below) | `Artifacts.Method` |
| **Threshold** | the number that goes with the method | `Artifacts.Threshold` |
| **RMS window (ms)** | running-RMS window, *Running RMS* only; `0` = automatic (about 1 ms) | `Artifacts.RmsWindowMs` |
| **Stitch gap (ms)** | flagged runs separated by at most this much clean signal are joined | `Artifacts.MergeGapMs` |
| **Pad (ms)** | each period is widened by this much on both sides | `Artifacts.PadMs` |
| **Min channels** | how many channels must be flagged at the same sample | `Artifacts.MinChannels` |
| **High-pass before detecting** + **High-pass (Hz)** | detect on a high-passed copy of each chunk (4th-order Butterworth, zero phase) | `Artifacts.Filter`, `FilterCutoff` |
| **Silence in sorting (SpikeInterface silence_periods)** | automatic periods reach the Sorting step (whichever engine; the label names the SpikeInterface one) | `Artifacts.ApplyToSorting` |
| **Reject detected spikes inside the periods** | automatic periods reach the Spikes step | `Artifacts.ApplyToSpikes` |
| **Cache intervals (&lt;Name&gt;_artifacts.json)** | save the detected periods so later runs reuse them | `Artifacts.CacheIntervals` |
| **Detect / Preview** | runs the detector over the active dataset and shows what it would flag. Writes nothing | |

### Detection methods

| Method (on screen) | A sample is flagged on a channel when … | Threshold unit |
| --- | --- | --- |
| **Running RMS (per-channel SD)** (default) | the running RMS is more than *Threshold* robust SDs above that channel's median RMS (robust SD = 1.4826 × MAD) | robust SDs (default 9) |
| **MAD (per-channel SD)** | \|x − median\| / (1.4826 × MAD) > *Threshold* | robust SDs |
| **Absolute microvolts** | \|x\| > *Threshold* µV | µV |
| **Common-mode (mean)** | \|mean over channels\| > *Threshold* µV (all channels at once; **Min channels** is ignored) | µV |

After flagging, a sample counts as an artifact when at least **Min channels** channels are flagged at once. Runs closer than **Stitch gap** are joined, and every run is padded by **Pad**.

> **Set the threshold when you switch methods.** The field is sent as-is for every method. With *Absolute microvolts* or *Common-mode*, the default `9` means 9 µV, which flags nearly everything. Values in the hundreds or thousands of µV are typical for those methods.

The detector works **chunk by chunk** as it streams the recording: each file, or a bounded window of samples. The median and MAD baselines are computed within each chunk, and flagged runs are not joined across chunk boundaries. A detection only one sample long ends where it starts and is dropped.

## Detect / Preview

**Detect / Preview** streams the active dataset through the detector with the current settings. It shows:

- **Preview summary**: the method and settings, the duration analyzed, the samples blanked and their percentage, the number of intervals, and the worst channel;
- a per-channel table: **Ch**, **Name**, **#Samples** flagged on that channel, **% of duration**.

The per-channel counts are before the **Min channels** combination, so they show which channels drive the detections. The preview reads the data but writes nothing. It uses the process pool when **Parallel** is ticked on the [Run tab](Run-and-Flow-Tabs#run-tab); the result is the same either way.

## Manual periods

**Manual periods of &lt;dataset&gt; (N, saved in its manifest)** lists the active dataset's hand-marked periods in recording seconds: **Start (s)**, **End (s)**, **Duration (s)**.

- **Edit in Visualize** switches to the [Visualize tab](Visualize-Tab). Plot the dataset there, then turn on **Mark Artifacts**: left-drag adds a period, and a click inside a red period removes it.
- **Clear** removes all of the active dataset's manual periods.

Overlapping periods are merged. Periods are saved in the manifest as soon as they change, so they survive rescans and restarts and apply in scripts too.

## In a run

The `artifacts` step computes the automatic periods for each ticked dataset and caches them in `<output folder>/<Name>_artifacts.json`. The cache is reused while nothing that affects detection has changed: the artifact settings, the manual periods, and the recording's files and sample count. Otherwise the periods are recomputed. Detection streams the whole recording, so for long recordings the cache saves real time. It also runs on the process pool when **Parallel** is on.

Then:

- **Sorting** silences the manual periods plus the automatic ones (when **Silence in sorting** is on). The list actually used is recorded in `kilosort4/si_config.json` (SpikeInterface engine); with the native engine, the `.bin` sidecar `<Name>.json` records what was zeroed. A dataset whose periods cover more than half the recording is not sorted: Kilosort4 would find no spikes.
- **Spikes** drops detected events inside the manual periods plus the automatic ones (when **Reject detected spikes inside the periods** is on), provided **Reject events inside artifact periods** is on in the [Spikes tab](Spikes-Tab). Sorted units are not filtered.

With automatic detection enabled, a background Sorting run still scans the recording **in MATLAB first**, synchronously, before Python is launched. The cache makes the next launch quick.

The [Diagram tab](Run-and-Flow-Tabs#flow-tab) draws this path: the detector stages, the cached intervals, and where the periods go (orange). Click a box there to come back to its setting here.

## Scripting

```matlab
ds = EphysDataset("D:\EPHYS\SUBJ-ID-1255\SUBJ-ID-1255_260908_103949");
cfg = ds.ArtifactConfig;  cfg.Enabled = true;  cfg.Method = "rms";  cfg.Threshold = 9;
ds.ArtifactConfig = cfg;
S  = ds.analyzeArtifacts();          % the preview: per-channel counts, % of duration, no writes
ds.addArtifact(120.5, 121.2);        % a manual period, seconds
ds.writeManifest();                  % persist it
iv = ds.artifactIntervals();         % [k x 2] seconds: manual + automatic, merged
```

See [Working with datasets](Working-with-Datasets#artifacts) and [API: EphysDataset](API-EphysDataset).
