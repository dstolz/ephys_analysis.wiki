The **Signals** tab turns each recording into analysis-ready continuous signals, saved as `.mat` files:

- **LFP**: local field potential, resampled to a low rate;
- **MUA**: multi-unit activity envelope;
- **SPIKE**: spike-band signal;
- **AUX**: the headstage accelerometer inputs.

The same `.mat` files feed the [Export](Export-Tab) step.

![Signals tab with LFP, MUA and AUX selected](images/app-signals-tab.png)

## Output

| Control | Meaning | Config field |
| --- | --- | --- |
| **Enable the Signals step** | include this step in runs | `Signals.Enabled` |
| **Output folder** | blank = each dataset's output folder | `Signals.OutputDir` |
| **File suffix** | default `_extract` | `Signals.Suffix` |
| **MAT version** | `-v7.3 (any size)` or `-v7 (< 2 GB per variable)` | `Signals.MatVersion` |
| **Overwrite existing output files** | otherwise existing files are skipped | `Signals.Overwrite` |
| **Save one file per signal type** | `<Name>_extract_LFP.mat`, `_MUA.mat`, `_SPIKE.mat`, `_AUX.mat` (default). Off: one `<Name>_extract.mat` holding all of them | `Signals.SeparateFiles` |

## Signals to compute

Tick any of **LFP**, **MUA**, **SPIKE** and **AUX (accelerometer)**. Each signal's fields are enabled only while it is ticked.

| Signal | Settings (defaults) | Processing |
| --- | --- | --- |
| **LFP** | **LFP_Fs (Hz)** 1000; optional **High-pass (Hz)** 1, **Low-pass (Hz)** 300, **Notch (Hz)** 60 with **Notch width (Hz)** 2 | resampled to `LFP_Fs` with anti-aliasing. Then, at `LFP_Fs`: a 4th-order Butterworth high-/low-/band-pass if ticked, and a 2nd-order band-stop for each notch frequency. All zero-phase (`filtfilt`) |
| **MUA** | **MUA_Fs (Hz)** 2000, **Integration (Hz)** 1000, **Bandpass low/high (Hz)** 300 / 5000 | 4th-order Butterworth band-pass at the recording rate (zero-phase) → rectified (\|x\|) → resampled to `MUA_Fs` → moving mean over `round(MUA_Fs / Integration)` samples |
| **SPIKE** | **Keep original rate (SPIKE_Fs = Inf)** on, or **SPIKE_Fs (Hz)**; **Bandpass low/high (Hz)** 300 / 5000 | resampled to `SPIKE_Fs` unless the original rate is kept → 4th-order Butterworth band-pass (zero-phase) |
| **AUX** | none | the auxiliary inputs as recorded, in volts at their own rate (usually a quarter of the amplifier rate for Intan RHD). Not available for the binary format or the one-file-per-channel layout |

Notes:

- **Notch** takes a list, e.g. `60, 120, 180`. Each notch needs `f − width/2 > 0` and `f + width/2 < LFP_Fs/2`. The width is between the −3 dB points of the design (−6 dB after zero-phase filtering).
- Every filter edge must be below the Nyquist rate of the rate it is applied at. **Plan** reports a setting that cannot apply to a dataset, e.g. `LFP_Fs` above its sample rate, as `error: …`, and that blocks the run.
- Zero-phase IIR filtering leaves **edge transients** at the start and end of each recording: up to about 2 s at each end for a 1 Hz high-pass, longer for lower cut-offs.
- The whole recording is read into memory in single precision. Expect a peak of about twice the recording's size.

## Channels

| Control | Meaning | Config field |
| --- | --- | --- |
| **Label field** | `custom name` or `native name`: which names label the channel columns, the aux inputs and the digital-input event fields. Lines named on the [Trials tab](Trials-Tab#naming-digital-lines) (`Signals.LineNames`) keep those names either way | `Signals.LabelField` |
| **Manifest exclusions** | what to do with the dataset's excluded channels ([Probe tab](Probe-Tab#excluding-channels)): `ignore`, `drop` (remove them from the kept channels) or `interpolate` (add them to the bad-channel list) | `Signals.ExcludeHandling` |
| **Keep amp channels** | 1-based channels to read, in this order (e.g. `1-32, 40`); blank = all | `Signals.KeepChannels` |
| **Bad channels** | **None**; **Manual list (below)**; or **Auto**: channels whose \|z-score of the LFP RMS\| exceeds **Auto threshold** (default 3; needs LFP ticked) | `Signals.BadMode`, `BadThreshold` |
| **Bad channel list** | columns to interpolate, e.g. `3, 17-18` (after **Keep amp channels**, before **Channel remap**) | `Signals.BadList` |
| **Channel remap** | the final column order, 1-based into the kept channels (e.g. `32-1` reverses 32 channels) | `Signals.ChannelRemap` |
| **Reset to defaults** | every Signals setting back to its default (the **Enable** tick stays) | |

The order of operations is: keep channels → derive each signal → interpolate bad channels → remap.

- **Bad channels** are set to NaN and filled by `makima` interpolation across neighbouring **columns**, in the kept order. Probe geometry is not used.
- **Auto** needs the Statistics and Machine Learning Toolbox (`zscore`). It cannot be combined with `interpolate` for manifest exclusions.
- Lists keep their order and repeats. A list that cannot be parsed stops the run with a message naming the field.

Digital-input events are extracted at the recording rate and saved with every file. Lines ticked **Inverted** on the [Trials tab](Trials-Tab#line-polarity) have their onsets at the falling edge.

## This step for the selected datasets

The table on the right is the plan for this step over the ticked datasets (all when none are ticked), with one row per file:

| Status | Meaning |
| --- | --- |
| `ready` | will be written |
| `exists: skip` | the file exists and **Overwrite** is off |
| `exists: overwrite` | the file exists and will be replaced |
| `no recording files` | the folder has no readable recording |
| `error: …` | a setting cannot apply to this dataset (blocks the run) |

The plan refreshes on every edit; **Refresh plan** redoes it by hand. **Run this step** runs only the Signals step and switches to the Run tab.

## The files

Each `<Name>_extract_<TYPE>.mat` holds:

| Variable | Contents |
| --- | --- |
| `Y` | struct with the signal as `[nSamples x nChannels]` single, e.g. `Y.LFP` (other types are empty in per-type files) |
| `events` | one field per digital line: `[k x 2]` onset/offset times in seconds |
| `info` | labels, the original rate, and per signal its rate, filter description and `time` vector |
| `conversion` | provenance: tool, date, dataset, source folder, recording format, MAT version |

Details: [Output files](Output-Files#derived-signals). Load them with [`DatasetOutputs`](Loading-Outputs): `out.LFP`, `out.MUA`, `out.AUX`.

## Scripting

```matlab
ds  = EphysDataset("D:\EPHYS\SUBJ-ID-1255\SUBJ-ID-1255_260908_103949");
[Y, events, info] = ds.deriveSignals(dataTypeOut=["LFP" "MUA"], LFP_Fs=1000, LFP_NotchHz=60);
out = ds.toMat(SeparateFiles=true, SignalOptions=struct('dataTypeOut', ["LFP" "AUX"]));
```

`intan2matlab(folder, ...)` is the same processing as a standalone function. See [Working with datasets](Working-with-Datasets#derived-signals).
