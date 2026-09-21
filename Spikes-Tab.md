The **Spikes** tab writes one `<Name>_spikes.mat` per dataset with spike times from two sources:

- **threshold detection** on the raw recording, one spike train per channel;
- the **sorted units** of the dataset's Kilosort4 / phy output, one spike train per unit, each labelled with its subject and recording.

![Spikes tab with a detection preview](images/app-spikes-tab.png)

## Source

| Control | Meaning | Config field |
| --- | --- | --- |
| **Enable the Spikes step** | include this step in runs | `Spikes.Enabled` |
| **Source** | **Threshold detection**, **Sorted units (Kilosort / phy)** or **Both** | `Spikes.Source` (`"detect"`, `"sorted"`, `"both"`) |

Controls that don't apply to the chosen source are greyed out.

## Threshold detection

Detection streams the whole recording one chunk at a time. For each channel it:

1. **filters** the chunk;
2. computes a **threshold** from the filtered noise;
3. finds **threshold crossings** and **aligns** each one to its extremum;
4. enforces a **minimum period** between events;
5. optionally **caps** event amplitudes;
6. optionally cuts **waveforms**.

It is a detector, not a sorter: a spike seen on several channels is detected once on each.

| Group | Controls (defaults) | Meaning |
| --- | --- | --- |
| **Detection: filter** | **Band-pass before detecting** (on), **Band (Hz)** 500–5000, **Filter order** 4 | zero-phase Butterworth band-pass; the upper edge must be below Nyquist |
| **Detection: threshold** | **Polarity** `negative`, **Method** `mad`, **Threshold** blank = the method's default, **Max amplitude (uV)** `Inf` | see the table below; events whose amplitude exceeds the maximum are rejected |
| **Detection: events** | **Align** `trough`, **Align window (ms)** 1, **Min period (ms)** 1 | each crossing moves to its extremum (`trough`, `peak`, `extremum` or `none` = the crossing sample) within the window. Two events closer than the minimum period keep the earlier one |
| **Detection: waveforms** | **Save waveforms** (off), **Window (ms)** −0.5 to 1.5, **Waveform source** `filtered`, **Edge handling** `nan` | snippets around each aligned sample, cut from the filtered or raw trace. A window past the recording start or end is NaN-padded, or the event is dropped (`drop`) |
| **Detection: channels and artifacts** | **Channels** `all` / `all except manifest exclusions` / `list` (e.g. `1-16, 20`); **Reject events inside artifact periods** (on) | which recording channels to detect on; drop events inside [artifact periods](Artifacts-Tab#in-a-run) |
| **Detection: chunking** | **Max chunk samples** blank = auto, **Edge pad (ms)** blank = auto | chunk size cap for split Intan, Open Ephys and binary recordings (traditional Intan `*.rhd` files are read one file per chunk), and the context carried across chunk joins |

**Polarity** sets the direction: `negative` crosses below −threshold, `positive` above +threshold, `both` on \|x\|. The threshold is always a positive magnitude, computed per channel from the filtered signal:

| Method | Threshold | Default value |
| --- | --- | --- |
| `mad` | value × robust SD, where robust SD = median(\|x − median(x)\|) / 0.6745 | 4 |
| `std` | value × standard deviation | 4 |
| `rms` | value × RMS | 4 |
| `percentile` | the value-th percentile of \|x\| | 99.9 |
| `absolute` | value in µV | none: you must set it |

`mad` is the default because large spikes inflate the standard deviation and RMS and so raise the very threshold they are measured against.

**Chunks and thresholds.**
- **Thresholds are estimated per chunk**, so they follow slow changes in noise; the saved `info` holds one threshold per chunk and channel. Use `absolute` for one fixed threshold across the recording.
- **Chunk joins are not detection boundaries.** Each chunk is processed with real signal carried over from its neighbour, so no event is lost or counted twice at a join.
- A flat or empty channel gets an infinite threshold and no detections, with a warning.
- Spike times are seconds from the start of the recording, `t = (sample − 1)/Fs`.

**Parallel.** With **Parallel** ticked on the [Run tab](Run-and-Flow-Tabs#run-tab), chunks are detected on a process pool. The result is identical to a serial run.

## Sorted units

| Control (default) | Meaning | Config field |
| --- | --- | --- |
| **Groups** (`good, mua`) | keep only units with these labels (phy's curated labels when they exist, else Kilosort4's) | `Spikes.Groups` |
| **Include noise** (off) | also keep units labelled `noise` | `Spikes.IncludeNoise` |
| **Template waveforms** (on) | read `templates.npy` for each unit's peak channel and template waveform | `Spikes.Templates` |

Sorted units come from the dataset's associated sorted output ([Sorting tab](Sorting-Tab#sorted-output)). Every unit carries a **label** such as `su042_1255_260908T1039`: class and cluster id, subject, recording start. A dataset whose name does not match the **Name pattern** ([Project tab](Project-Tab#name-pattern-and-token-columns)) cannot label its units. Its row plans as `error: unit identity`, and the run refuses to write units without their recording.

## Output

| Control | Meaning | Config field |
| --- | --- | --- |
| **Output folder** | blank = each dataset's output folder | `Spikes.OutputDir` |
| **File suffix** | default `_spikes` | `Spikes.Suffix` |
| **Overwrite existing** | otherwise an existing file is skipped | `Spikes.Overwrite` |
| MAT version | `-v7.3` or `-v7` | `Spikes.MatVersion` |

## Preview

**Dataset** + **Preview** runs detection on the first *N* seconds of the active dataset (**10 s** by default, set in the field next to the button) with the tab's settings. It lists per channel: **Ch**, **Name**, **Threshold (uV)**, **Events**, **Rate (Hz)**. Use it to tune the threshold before a run. The preview writes nothing. It is off when **Source** is *Sorted units*.

**Run this step** runs only the Spikes step on the ticked datasets and switches to the Run tab.

## The file

`<Name>_spikes.mat` holds:

- `detected`: spike times per channel, waveforms when saved, and the detection info and options used;
- `units`: the sorted units, one row per unit, with labels, channels, positions and times;
- `conversion`: provenance.

A source you did not request is `[]`. See [Output files](Output-Files#spikes) for every field, and [Loading outputs](Loading-Outputs) for `unitTable`, which turns units into a table.

## Scripting

```matlab
ds = EphysDataset("D:\EPHYS\SUBJ-ID-1255\SUBJ-ID-1255_260908_103949");
[ts, wf, info] = ds.detectSpikes(ThresholdMethod="mad", Threshold=4.5, Band=[300 6000]);   % whole recording
out = ds.spikesToMat(Source="both", DetectOptions=struct('Threshold', 4.5));
U   = ds.readSortedUnits(Groups=["good" "mua"]);
```

More in [Working with datasets](Working-with-Datasets#spike-detection).
