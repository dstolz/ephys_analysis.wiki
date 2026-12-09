<!-- Generated from documentation/EphysPipelineApp.md ("## Signals") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

# Signals

Derived LFP / MUA / SPIKE / AUX `.mat` files with `EphysDataset.toMat`
([intan2matlab](https://github.com/dstolz/ephys_analysis/blob/main/documentation/intan2matlab.md)), `Signals.*`:

- **LFP**: the local field potential, resampled to a low rate;
- **MUA**: the multi-unit activity envelope;
- **SPIKE**: the spike band;
- **AUX**: the headstage's auxiliary (accelerometer) inputs, as recorded.

Every file also holds the digital-input events. The [Export](Export-Tab#export) step
reads these files.

![The Signals tab](images/app-signals-tab.png)

The left panel keeps three things in view above its settings tabs, whichever
tab is open:

- **Enable the Signals step**, and **Reset to defaults**, which puts every
  Signals setting back but this box.
- **Compute**: LFP, MUA, SPIKE, AUX (accelerometer): `Signals.LFP` /
  `MUA` / `SPIKE` / `AUX`, the signals the step derives. LFP is ticked by
  default.
- **Overwrite existing**: one box per signal, `Signals.LFP_Overwrite` /
  `MUA_Overwrite` / `SPIKE_Overwrite` / `AUX_Overwrite` (all off by
  default). Off: an existing file of that signal is kept; on: it is written
  again. A box is live only while its signal is computed. With one file per
  signal type (the **Output** tab), each signal's box decides its own file:
  with LFP's ticked and MUA's not, a run replaces `<Name>_extract_LFP.mat`,
  keeps `<Name>_extract_MUA.mat` (a *skipped* result row) and writes any
  file that is missing. Every computed signal is still derived, so a file
  written is the one a run writing them all would write (the automatic bad
  channels, for one, come from the LFP). With one file for every signal, it
  is replaced when any computed signal's box is ticked. A line under the
  boxes sums it up, e.g. *Computes LFP, MUA. Existing files: LFP replaced;
  MUA kept.* A config saved before the per-signal boxes, with
  `"Overwrite": true`, opens with all four ticked.

Below them, one tab per signal type, then the settings they share. A
signal's tab is titled *LFP (off)* while it is not computed, and its fields
are on only while it is ([Processing](#processing)).

- **LFP**, **MUA**, **SPIKE**: what the signal is, then, under *Before
  deriving*, its two ticks for what is taken out first:
  - **Common reference: Subtract it from the &lt;TYPE&gt;**:
    `Signals.LFP_Reference` / `MUA_Reference` / `SPIKE_Reference` (off / on /
    on by default), whether the common reference (the config's `Reference`
    section, set on the Artifacts tab's **Reference** tab: CAR or CMR) is
    subtracted from this signal, once, before it is derived. It
    suits MUA and SPIKE, which it rids of the noise every channel shares; the
    LFP is usually kept as recorded, since the reference would take out the
    LFP the channels share. Nothing is subtracted while the reference is
    *None*. Every file records what its signal took
    (`info.<TYPE>.reference`).
  - **ICA denoising: Remove the chosen components from the &lt;TYPE&gt;**:
    `Signals.LFP_ICA` / `MUA_ICA` / `SPIKE_ICA` (on by default), whether the
    ICA denoising of the Artifacts tab's ICA tab takes effect on this signal:
    the components chosen for each dataset are removed from the amplifier
    data first, as stored, before the common reference and before the signal
    is derived. The box is live only while **Enable ICA denoising** is ticked
    and its signal is computed; nothing is removed for a dataset whose
    components are not chosen. Every file records it (`info.<TYPE>.ica`).
    When a signal takes the common reference but not ICA, while another
    signal takes ICA, the step reads the recording a second time for it,
    which takes longer; the progress names that read. Without such a pair
    the recording is read once. With ICA on, signals computed and none of
    them ticked for ICA, **Validate config** warns (the other steps still
    take ICA).

  Then the signal's own settings: LFP `LFP_Fs`, high-pass, low-pass, notch +
  width; MUA `MUA_Fs`, integration, band; SPIKE keep original rate /
  `SPIKE_Fs`, band.
- **AUX**: what it is. AUX has no settings: the reference, ICA denoising and
  the erasing of artifact periods leave it as recorded.
- **Channels & artifacts**, what every signal shares:
  - **Erase the artifact periods first (a line across each), and record them
    in every file**: `Signals.BlankArtifacts` (on by default). Before LFP /
    MUA / SPIKE are derived, the dataset's artifact periods (the manual ones,
    plus the automatic detection when the Artifacts tab's *Erase in the
    signals* is ticked) become a straight line between the levels on either
    side, so no filter or resampler spreads an artifact into the samples
    around it. Every file records them (`info.artifacts`), and the analysis
    and the DatasetBrowser (its **Artifacts** selection) leave out the epochs
    that touch one. AUX is not changed.
  - **Channels**: label field (`custom` / `native` names for channels, aux
    inputs and digital lines; lines renamed on the Trials tab keep their
    names), keep amp channels (1-based recording channels to read, in the
    order given; blank = all), bad channels (*None* / *Manual list* of
    recording channels, like keep channels, those not kept being ignored /
    *Auto*: channels whose |z-score of the LFP's RMS| exceeds **Auto
    threshold**, default 3), channel remap (the final column order, 1-based
    into the kept channels: `32-1` reverses 32 channels),
    **Manifest exclusions** (what to do with the dataset's channels excluded
    on the Probe tab: *ignore* (`none`), *drop* them from the kept channels,
    or *interpolate* them as bad channels). Lists keep order and repeats;
    anything unparseable stops the run with a message naming the field.
  - The tab's note gives the order: ICA denoising (the signals ticked for
    it, while it is on) → keep channels → common reference, CAR / CMR
    (the signals ticked for it; taken over every channel) → erase artifact
    periods → LFP (resample, then filters) / MUA / SPIKE → interpolate bad
    channels → remap.
- **Output**: folder (blank = the dataset's output folder), suffix
  (`_extract`), MAT version (`-v7.3`, any size, or `-v7`, under 2 GB per
  variable), **one file per signal type** (on by default:
  `<Name>_extract_LFP.mat`, `_MUA.mat`, `_SPIKE.mat`, `_AUX.mat`; one plan /
  result row per file. Off: one `<Name>_extract.mat` holding every signal).
- Bad channels are interpolated from the probe geometry (the dataset's
  probe, else the config's default): each is replaced by the
  1/distance-weighted mean of the 4 nearest good sites on its shank. Without
  a probe layout, or for a site with no good site on its shank, it is
  interpolated across the neighboring columns instead (with a warning).
  *Auto* needs LFP ticked and the Statistics and Machine Learning Toolbox
  (`zscore`), and cannot be combined with *interpolate* for the manifest
  exclusions.
- The targets table on the right, *This step for the selected datasets*, is
  `plan(Steps="signals")` for the datasets ticked on the Project tab (all
  when none is ticked), one row per file: **Dataset**, **Subject** and **Date**
  (the dataset's subject ID and the day it was recorded), **Output file**,
  **Status** (`ready`, `exists: skip`, `exists: overwrite`, `exists: up to
  date`, `skip: no aux inputs recorded` for the `_AUX` file of a recording an
  earlier run found without aux inputs, `no recording files`,
  `error: ...` for a setting that cannot apply to the
  dataset, which blocks the run) and **Note**. It is planned again on every edit while the
  tab is shown; **Refresh plan** does it by hand. **Run this step** runs
  `EphysPipeline.runSignals` on the Run tab.

<!-- toc -->
**Contents**

- [Processing](#processing)
- [The files](#the-files)
- [Signals from a script](#signals-from-a-script)

<!-- /toc -->

## Processing

| Signal | Defaults | Processing |
| --- | --- | --- |
| LFP | `LFP_Fs` 1000 Hz; high-pass 1 Hz, low-pass 300 Hz and notch 60 Hz (width 2 Hz), each off | resampled to `LFP_Fs`; then, at that rate, a 4th-order Butterworth high-, low- or band-pass and a 2nd-order band-stop per notch, all zero-phase (`filtfilt`) |
| MUA | `MUA_Fs` 2000 Hz, integration 1000 Hz, band 300–5000 Hz | after Lakatos et al. (2005): 4th-order Butterworth band-pass, rectified, then a 4th-order Butterworth low-pass at the integration frequency (at most `MUA_Fs / 2`), both zero-phase at the recording rate, then resampled to `MUA_Fs` |
| SPIKE | the recording rate kept (else `SPIKE_Fs`, 20000 Hz), band 300–5000 Hz | resampled to `SPIKE_Fs` unless the rate is kept, then a 4th-order Butterworth band-pass (zero-phase) |
| AUX | none | the auxiliary inputs as recorded, in volts at their own rate. A recording without them writes none, with a warning |

- **Notch** takes a list, such as `60, 120, 180`. Each notch must fit inside
  (0, `LFP_Fs`/2): `f − width/2 > 0` and `f + width/2 < LFP_Fs/2`. The width
  is between the design's −3 dB points (−6 dB after the zero-phase filter).
- Every filter edge must lie below half the rate it is applied at. **Show plan**
  reports a setting that cannot apply to a dataset (`LFP_Fs` above its sample
  rate, say) as `error: ...`, and that blocks the run.
- Zero-phase IIR filters leave edge transients at the start and end of the
  recording: up to about 2 s at each end for a 1 Hz high-pass, longer for
  lower cut-offs.
- The whole recording is read into memory in single precision. Expect a peak
  of about twice its size.
- The digital-input events are taken at the recording rate. Lines ticked
  **Inverted** on the [Trials](Trials-Tab#line-polarity) tab have their onsets at the
  falling edge.

The full processing order and options are in [intan2matlab](https://github.com/dstolz/ephys_analysis/blob/main/documentation/intan2matlab.md).

## The files

Each `<Name>_extract_<TYPE>.mat` holds `Y` (the signal,
`[nSamples x nChannels]` single, as `Y.LFP`, `Y.MUA`, ...), `events` (one
field per digital line: `[k x 2]` onset / offset times, seconds), `info` (the channel
labels, the recording rate, each signal's rate, filters, sample count and
common reference, and `info.artifacts`, the periods erased) and `conversion`
(provenance). Row k of a signal is at `(k − 1) / Fs`. See the
[file format](File-Formats#derived-signal-mat-ephysdatasettomat-the-signals-step).

Load them with [`DatasetOutputs`](Loading-Outputs): `out.LFP`, `out.MUA`, `out.AUX`.

## Signals from a script

```matlab
ds  = EphysDataset("D:\EPHYS\SUBJ-ID-1255\SUBJ-ID-1255_260908_103949");
[Y, events, info] = ds.deriveSignals(dataTypeOut=["LFP" "MUA"], LFP_Fs=1000, LFP_NotchHz=60);
out = ds.toMat(SeparateFiles=true, SignalOptions=struct('dataTypeOut', ["LFP" "AUX"]));
```

`intan2matlab(folder, ...)` runs the same processing as a function of its
own.

More in [Working with datasets](Working-with-Datasets#derived-signals).
