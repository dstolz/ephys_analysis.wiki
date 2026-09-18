The **Export** tab writes files for external analysis toolboxes, one file per format you tick. The formats available today are:

- `<Name>_chronux.mat`, shaped for [Chronux](http://chronux.org);
- `<Name>_fieldtrip.mat`, shaped for [FieldTrip](https://www.fieldtriptoolbox.org/).

More formats will be added; each gets its own checkbox here and its own file.

The app only writes the files. No spectra or other analysis happen here, and neither toolbox is needed to write them. The two exports are independent: neither is built from the other.

![Export tab with both formats and its plan](images/app-export-tab.png)

## Settings

| Control | Meaning | Config field |
| --- | --- | --- |
| **Enable the Export step** | include this step in runs | `Export.Enabled` |
| **Chronux (&lt;Name&gt;_chronux.mat)**, **FieldTrip (&lt;Name&gt;_fieldtrip.mat)** | the formats to write | `Export.Formats` |
| **Signals** | which derived signals to include, e.g. `LFP, MUA`. Blank = every signal in the extract files (LFP, MUA, SPIKE, AUX) | `Export.Signals` |
| **Sorted units** + **Groups** (`good, mua`) | include the dataset's sorted units with these labels | `Export.IncludeUnits`, `Export.Groups` |
| **Detected spikes (from the Spikes step's file)** | include the threshold detections from `<Name>_spikes.mat` | `Export.IncludeDetected` |
| **Digital-input events** | include the digital-line events | `Export.IncludeEvents` |
| **Validate with FieldTrip when on the path** | check the FieldTrip structures with FieldTrip's own `ft_datatype_*` functions, when FieldTrip is installed | `Export.Validate` |
| **Output folder**, **Overwrite existing**, **MAT version** | as on the other step tabs | `Export.OutputDir`, `Overwrite`, `MatVersion` |

**Inputs.** The exports read the Signals step's extract files, `<Name>_extract_<TYPE>.mat` (or one `<Name>_extract.mat`), so run **Signals** first. Detected spikes come from the Spikes step's file. Units are read from the associated sorted output, and need a dataset name that matches the name pattern.

## The plan

The table lists one row per format and dataset (steps `export:chronux` and `export:fieldtrip`), with the output file and a status:

| Status | Meaning |
| --- | --- |
| `ready` | will be written |
| `exists: skip` / `exists: overwrite` | the file exists; **Overwrite** decides |
| `no extract file` | no Signals output yet. Fine when the Signals step runs first in the same run; otherwise run Signals |
| `error: unit identity` | units are requested but the dataset name cannot label them |

This table is refreshed when the tab opens; **Refresh plan** redoes it. **Run this step** runs only the Export step on the ticked datasets.

## What is in the files

**Chronux** (`<Name>_chronux.mat`). Everything is already in the shapes Chronux functions take:

| Variable | Contents |
| --- | --- |
| `LFP`, `MUA`, `SPIKE`, `AUX` | one struct per exported signal: `data` `[nSamples x nChannels]` double (µV; volts for AUX), `params` (Chronux params with `Fs` = the signal's rate), `t`, `labels`, `info` |
| `sp` | sorted units as a `1 x nUnits` struct array with field `times` (seconds), the input of `mtspectrumpt` |
| `spDetected` | threshold detections, one element per channel |
| `units`, `detected` | the source structs |
| `events` | digital lines, `[k x 2]` onset/offset seconds |
| `export` | provenance and time conventions |

**FieldTrip** (`<Name>_fieldtrip.mat`):

| Variable | Contents |
| --- | --- |
| `data_LFP`, `data_MUA`, `data_SPIKE`, `data_AUX` | raw data structures (`ft_datatype_raw`), one trial spanning the recording, with `cfg.event` at that signal's rate |
| `spike` | sorted units (`ft_datatype_spike`): `label` = unit labels, `timestamp` = recording samples |
| `spikeDetected` | detections, one "unit" per channel |
| `event` | events at the recording rate (`type` = line name, `sample`, `duration`) |
| `export` | provenance, including the FieldTrip validation result |

Signals that were not exported are left out of the file. The raw structures and the spike structures share the recording's sample clock through `hdr.TimeStampPerSample`.

## Using the files

```matlab
C = load("D:\EPHYS\SUBJ-ID-1255\SUBJ-ID-1255_260908_103949\SUBJ-ID-1255_260908_103949_chronux.mat");
[S, f] = mtspectrumc(C.LFP.data(:, 1), C.LFP.params);        % needs Chronux on the path
```

Worked examples for each format (trial-aligned spectra, spike–field coherence, FieldTrip trials) are on [Analysis toolbox exports](Analysis-Toolbox-Exports). Every field is listed in [File formats](File-Formats).
