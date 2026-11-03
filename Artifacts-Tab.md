<!-- Generated from documentation/EphysPipelineApp.md ("## Artifacts") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

# Artifacts

Artifact periods are stretches of a recording that the steps leave out:
Sorting erases them in the `.bin` Kilosort4 sorts, Signals in the data it
derives LFP / MUA / SPIKE from, and Spikes rejects the events inside them or
erases them before detection ([In a run](#in-a-run)). The recording files are
never changed. A period comes from one of two sources:

| Source | Where it comes from | Applies |
| --- | --- | --- |
| manual periods | marked by hand on this tab's plot (**Mark artifacts**); saved in the dataset's manifest | always |
| automatic detections | the detector set up here, run over the whole recording by the pipeline's `artifacts` step | while **Enable automatic detection** is ticked, to the steps ticked under it |

![The Artifacts tab after Detect / Preview](images/app-artifacts-tab.png)

The tab holds the automatic detector
([`EphysDataset.detectArtifacts`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#artifact-detection-and-blanking))
and the manual periods, after the common reference, in three columns: the
common reference and the detection settings with the active
dataset's manual periods below them, the artifact viewer at full height (one
plot, where the detected artifacts are reviewed and the manual periods
marked), and two tabs on the right: **Preview** (the preview's summary with
its per-channel table) and **Selection** (a stretch measured with **Measure**,
below).

The first panel, *Bad channels, before every step*, leaves
the active dataset's bad channels out of every step that works on the signals:
the common reference, artifact detection, spike detection, the sorter (dropped
from its chanMap; they stay in the `.bin`) and the Signals step, so the exports
([Bad channels](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#bad-channels)). A bad channel is one whose
noise floor lies outside the reference panel's *Good noise* band, which stays
live while the box is ticked.

| Control | Maps to |
| --- | --- |
| **Leave out bad channels** | `Artifacts.ExcludeBadChannels` (off): leave each dataset's `BadChannels` out of every step. A run or preview suggests them for a dataset whose list was never set, whatever the reference |
| Bad, **Suggest** | the active dataset's `BadChannels` (written to its manifest). **Suggest** measures each channel's noise floor on a sample of the recording as it is and fills the field (each channel's ratio goes to the log); typing a list marks it set by hand. A list that does not parse changes nothing (an alert says why). Channels excluded on the Probe tab are not counted |
| right-click a lane of the viewer's plot | **Mark ch *N* as bad** / **Unmark ch *N* as bad** adds the lane's channel to the Bad list or takes it off (set by hand, as typing it); **Leave out bad channels** ticks or unticks the box |

The viewer draws the bad channels' lanes light gray, *(bad)* after their
names, and its legend says whether they are left out (*Bad channel (left
out)*) or only listed (*kept: Leave out unticked*); the Probe tab's exclusions
are gray too, *(excluded)*. The preview's per-channel table grays their rows.

The second panel, *Common reference, for every step*, is
the config's `Reference` section, not part of `Artifacts`: every step that
reads the recording takes the reference, whether or not detection is on, and
a problem with it colors this tab even while detection is off. It sits here
because detection is the first of those reads, and the viewer shows the
referenced signal. The Signals tab picks which derived signals take it.

| Control | Maps to |
| --- | --- |
| Reference: *None (as recorded)* / *CAR: common average* / *CMR: common median* / *WCAR: adaptive weighted CAR* | `Reference.Mode` (`"none"` / `"car"` / `"cmr"` / `"wcar"`), a setting for the whole pipeline: subtract, sample by sample, the mean or median of the good channels from every channel, or each channel's own Kalman-tracked share of their mean (the [adaptive weighted CAR](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#adaptive-weighted-car), Khorasani et al. 2019), once, as each step reads the recording - artifact detection, the noise level of the fill, the sorting `.bin` (Kilosort4's own `do_CAR`, or a SpikeInterface sorter's own common reference, is then turned off, so it is not referenced twice), spike detection, the derived signals ticked on the Signals tab (MUA and SPIKE by default, not the LFP), and the Visualize tab's *As the pipeline*. The preview and the viewer show the referenced signal. With WCAR the first read of a recording (a preview, the viewer, a run) first works out its state, once (`EphysDataset.prepareWCAR`: a pass over every channel, about 8 s per channel-hour at 30 kHz, and one before it for an automatic Q; the app waits, and **Detect / Preview** and the Visualize tab's dialog say which window it is on and the time left, *Weighted CAR: state, window 12/80 · about 40 s left*), kept in `<Name>_wcar.mat`. See [Common reference](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#common-reference-car--cmr) |
| WCAR order, Alpha at 1 kHz, Drift (/s), High-pass (Hz), Q (uV^2), Automatic Q, Estimate | `Reference.WCAR_Order` (1), `WCAR_Alpha1k` (1), `WCAR_DriftPerSec` (1), `WCAR_HighpassHz` (0.5; each read is padded by the filter's memory, 23 s on either side at 0.5 Hz, 0 = none), `WCAR_Q` (Q, used when *Automatic Q* is off; ticked = `NaN`, the robust variance of the high-passed plain-CAR residual per dataset) and `WCAR_Estimate` (*prior* / *posterior*): the weighted CAR's parameters, on while the reference is WCAR (Q while *Automatic Q* is off). The tooltips say where each default comes from |
| Good noise (x median): *low* to *high* | `Reference.BadLow`, `BadHigh` (0.3 and 2, Ludwig et al. 2009): a channel whose noise floor lies outside this band, relative to the median across channels, is suggested to stay out of the reference, and is suggested as bad while *Leave out bad channels* is ticked |
| Left out, **Suggest** | the active dataset's `ReferenceExclude` (written to its manifest): channels kept out of the average, though still referenced. **Suggest** measures each channel's noise floor on a sample of the recording and fills the field (each channel's ratio goes to the log); typing a list marks it set by hand. A list that does not parse changes nothing (an alert says why). A dataset whose list was never set gets the suggestion on its first referenced run or preview. Channels excluded on the Probe tab, and the bad channels in force, stay out of the reference too |
| **Enable automatic detection** | `Artifacts.Enabled`: run automatic detection (manual periods always apply) |
| Dataset | the active dataset: the one **Detect / Preview** analyzes and whose manual periods are listed |
| Method, Threshold, RMS window, Stitch gap, Pad, Min channels | `Artifacts.Method`, `Threshold`, `RmsWindowMs`, `MergeGapMs`, `PadMs`, `MinChannels` |
| High-pass before detecting, High-pass (Hz) | `Artifacts.Filter`, and `FilterCutoff`: a high-pass filter's cut-off, or a band-pass filter's lower edge. `FilterType`, `FilterOrder` and a band's upper edge have no control and keep the config's values; with a low-pass filter (a config written by hand or by a script) the field is off. They apply to runs as well as the preview |
| Erase with: *Gaussian noise (recording level)* / *Zeros* | `Artifacts.Fill` (`"noise"` / `"zero"`): what replaces the artifact samples, manual periods included. Noise by default - Kilosort4 reads a block of zeros across every channel as a signal discontinuity. Each period becomes a straight line between the signal's levels on either side plus that noise; its level is measured on up to 16 chunks spread over the recording, above `Artifacts.NoiseBandHz` (300 Hz), and `Artifacts.NoiseSeed` makes a rerun repeat; neither has a control here |
| Erase in sorting (in the .bin the selected sorter sorts) / Apply in spike detection (reject or erase: Spikes tab) / Erase in the signals (LFP / MUA / SPIKE, before filtering) | `Artifacts.ApplyToSorting`, `ApplyToSpikes`, `ApplyToSignals`: whether the detected artifacts reach those steps (manual periods always do). The signals take any periods only while the Signals tab's *Erase the artifact periods first* is ticked, and spike detection only while the Spikes tab's *Artifact periods* does not ignore them |
| Cache intervals | `Artifacts.CacheIntervals` (`<Name>_artifacts.json`) |
| Order channels by probe layout | display only, not saved: the viewer's lanes and the per-channel table in probe order (below). Needs a probe (the dataset's, else the config's default probe), and is ticked by default when there is one |
| **Detect / Preview** | `analyzeArtifacts` over the active dataset (streamed, read-only; on the process pool when the Run tab's **Parallel** box is ticked): summary + per-channel table, and the detected artifacts in the viewer |
| Detected artifacts: ◀ / number / ▶, Go to (s), Context (ms), Channels, Shank, Color by shank, Scale, **Shade artifacts**, **Reset view** | the artifact viewer (display only, below) |
| **Measure**, the **Selection** tab | display only: a stretch dragged over the plot, scored by every detection method (*Measuring a stretch*, below) |
| Ctrl+drag on the viewer, **Restore bounds** | the active dataset's `ArtifactAdjustments`: detected artifacts with their onset or offset moved by hand (written to its manifest; *Moving a detected artifact's bounds*, below) |
| Manual periods table, **Mark artifacts**, **Clear all** | the active dataset's `ManualArtifacts` (written to its manifest); **Mark artifacts** marks them on the viewer's plot (*Marking manual periods*, below), **Clear all** removes them all, after asking (it cannot be undone) |

Changing **Method** replaces the threshold with the new method's default
(*Running RMS* 9, *MAD* 8, *Absolute microvolts* / *Common-mode* 1500 µV) when the
field still holds the previous method's default; a threshold typed for the
previous method stays. `validate` warns about an *Absolute microvolts* or
*Common-mode* threshold below 50 µV.

**Detection methods.** Each method flags samples one channel at a time:

| Method | A sample is flagged on a channel when | Threshold in |
| --- | --- | --- |
| *Running RMS (per-channel SD)* (default) | its running RMS (over **RMS window**; 0 = about 1 ms) is more than *Threshold* robust SDs (1.4826 × MAD of the RMS) above the channel's median RMS | robust SDs |
| *MAD (per-channel SD)* | \|x − median\| / (1.4826 × MAD) > *Threshold* | robust SDs |
| *Absolute microvolts* | \|x\| > *Threshold* | µV |
| *Common-mode (mean)* | \|mean over the channels\| > *Threshold*, on every channel at once. It is measured on the signal as recorded, since a common reference subtracts that very mean | µV |

A sample is an artifact when at least **Min channels** channels flag it at
once (common mode aside). With a common reference on, **Also test the unreferenced
signal for common-mode artifacts** (`Artifacts.CommonModeUnreferenced`, on by
default) runs the common-mode test on the signal as recorded too, so broad
artifacts the reference cancels (movement, chewing) are still flagged for the
unreferenced LFP. Runs of artifact samples separated by at most
**Stitch gap** of clean signal are joined, and each run is widened by **Pad**
on both sides. The channels excluded on the Probe tab take no part. The
detector works chunk by chunk as it streams the recording, but the result does
not depend on the chunks: the median and MAD are the recording's own, each
chunk is read with context beside it, and the runs are joined and widened once
over the whole list, so a run across a chunk boundary is one artifact. With a
common reference the unreferenced recording is also tested for a common mode
above 1500 µV, since the LFP is derived without the reference by default and
the reference cancels a broad artifact. See
[Artifact detection and blanking](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#artifact-detection-and-blanking).

**The preview.** **Detect / Preview** fills the **Preview** tab on the right.
Its summary gives the settings (method and threshold, RMS window, stitch gap
and pad, min channels), what was read (duration, channels, samples, rate),
the samples flagged and their share of the recording, the number of
intervals, the worst channel, and whether a run applies the detection
(*applied* while **Enable automatic detection** is ticked). The per-channel
table lists **Ch**, **Name** (and **Shank** with a probe), **#Samples**
flagged on that channel and **% of duration**. Those counts come before the
**Min channels** combination, so they show which channels drive the
detections. The preview writes nothing.

**Artifact viewer.** After a preview, the middle plot shows one
detected artifact at a time (◀ / ▶ or type its number), with **Context** ms of
signal either side (0 = auto: twice the artifact's length, 25 ms to 5 s). It
draws the signal the detector saw (high-passed when *High-pass before
detecting* is ticked) for the **Channels** the artifact is largest on, one lane
each, against recording time (s). Samples a run would remove are
**red** and those it keeps are **black** (red is what gets replaced: in the
`.bin` by noise or by zeros as *Erase with* says, in the signals by a straight
line). The two kinds of period are told apart by color: detected (automatic)
artifacts are shaded **orange** and manual periods **purple**, as on the
Visualize tab, and the one shown has dashed lines at its onset and offset.
**Shade artifacts** (amber while on) or **S** over the plot turns the shading
off to show the signal under it; the dashed bounds stay. What counts as removed follows the controls as they are set:
manual periods always, and detected artifacts only when **Enable automatic
detection** is ticked together with *Erase in sorting*, *Apply in spike detection* or *Erase in the
signals*. The line above the plot says which of them apply, and it warns when a detection setting has changed
since the preview. **Scale** fits the lanes to the whole window, or to the
kept signal: six robust SDs of the signal outside the artifacts (at most the whole
window's fit), so the artifact and any leftover of it are clipped and you can
check that none of it is left on either side. **Manual** takes the lane spacing typed in **Lanes
(uV)**; otherwise that field shows the spacing drawn, and typing in it switches
to Manual (0 goes back to fitting). Every built-in reader reads just the
window shown (an Intan traditional file block by block); a third-party reader
without random access reads the chunk that holds the artifact once and keeps
it while you step through that chunk's artifacts. A new active dataset clears
the viewer.

**Go to (s)** shows a stretch of the recording instead of an artifact: from
the time typed, 2 s long (or as wide as the stretch already shown), at most
10 s and kept inside the recording, drawn as the detector sees it (filtered
as the last preview, else as the detection settings say). No artifact is
chosen, so there are no dashed bounds; every detected artifact and manual
period in it is shaded, and the channels drawn are the ones largest in it.
It works before any preview, so manual periods can be marked anywhere. On a
stretch, PgDn / PgUp page to the next / previous stretch as wide and End /
Home go to the recording's end / start; ◀ / ▶ go back to the detected
artifacts (the last before the stretch, the first after its start).

**Probe layout.** With a probe (the dataset's, assigned on the Probe tab, else
the config's default probe), *Order channels by probe layout* is ticked by
default. The lanes are then drawn as
the channels sit on the probe: shank by shank, from the top of each shank down
(larger `yc` first, as the Probe tab draws the probe), with a dotted line
between shanks. The per-channel table follows the same order and gains a Shank
column. **Shank** limits the lanes to one shank's channels, and **Channels**
still picks the ones the artifact is largest on. **Color by shank** (on by
default) draws each shank's kept signal in its own color, named in the
legend. Removed samples stay red. The probe's `chanMap` values are `.bin`
rows, as for sorting: recording channel `c` sits at the site whose `chanMap`
value is `c − 1`
([`EphysDataset.channelLayout`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#probe-layout)). The detectors
treat every channel alike, so the order only changes the display. Changing the
active dataset, assigning it a probe, or, for a dataset without one, changing
the default probe (an edit, or an opened config) resets the checkbox to its
default.

**Scaling and stepping.** The plot's x axis is recording time (s). Keep the pointer over the plot:

| Input | Does |
| --- | --- |
| wheel (or Shift+wheel) | zoom time about the pointer |
| Ctrl+wheel (or Ctrl+Shift+wheel) | scale the voltage |
| drag, ← / → | pan time |
| Shift+← / Shift+→ | zoom time out / in |
| ↑ / ↓, + / − | scale the voltage up / down |
| PgDn or N, PgUp or P | next / previous artifact (with Shift, ten on); on a stretch, the next / previous stretch |
| End, Home | last / first artifact; on a stretch, the recording's end / start |
| S, **Shade artifacts** | shading on / off |
| R, **Reset view** | show the whole window at the Scale fit |
| Ctrl+drag | move the artifact's onset or offset (below) |
| drag, click (with **Mark artifacts** on) | mark a manual period; remove the one clicked (below) |
| M, **Measure** | Measure on / off |
| drag, click (with **Measure** on) | select a stretch and score it; clear the selection (below) |
| Esc | turn **Mark artifacts** or **Measure** off |
| right-click a lane | mark its channel bad or not; **Leave out bad channels** (above) |

The voltage scale carries over from one artifact to the next until **Reset
view** or a new **Scale**; with Manual the voltage keys change **Lanes**.
The time zoom is kept while the same artifact is
shown, and a long window is redrawn in finer detail as you zoom in. The
y-axis label gives the lane spacing in µV and says when larger values are
clipped. On other tabs the wheel and keys work
as before (on the Visualize tab, its own shortcuts).

**Moving a detected artifact's bounds.** Hold **Ctrl** with the pointer over
the plot: it turns into a left or right
resize arrow for the shown artifact's bound nearer to it (onset or offset),
and the plot's own drag-to-pan pauses. Drag with Ctrl held to move that bound.
The dashed line (and the shading) follow the pointer, on the sample grid and at
least a sample from the other bound. Letting go of the button records the new
bounds for the active dataset (`EphysDataset.setArtifactAdjustment`, saved in
its manifest as `artifact_adjustments`), and the plot redraws what a run would
remove with them. The title says *bounds moved by hand*, the count says how
many are moved, dotted gray lines mark where the detector put the bounds, and
time stays measured from the detected start. **Restore bounds** puts the
shown artifact back as detected. Moving is refused while a run is under way.

A moved artifact is found again by its detected bounds
(`EphysDataset.adjustArtifacts`). Every step that uses the automatic
detection takes it with the moved bounds: `artifactIntervals`, the
pipeline's cached detection (`EphysPipeline.artifactIntervalsFor`; no new
detection is needed) and the Visualize overlay. When other detection settings
no longer find the artifact, the adjustment is not applied. It stays in the
manifest and applies again if those settings come back. `toBin`'s own
detection (a direct call without `ArtifactIntervals`) applies them too.

**Marking manual periods.** Manual periods are marked on the same plot. Turn
on **Mark artifacts** (left column, under the periods table; amber while on,
and the pointer is a crosshair) and the left button marks: drag over the plot
to add the period dragged over (a purple band follows the pointer; it merges
with the periods it touches and is kept inside the window shown), or click a
purple period to remove it. A drag shorter than four pixels counts as a
click. The plot's own drag-to-pan pauses while marking is on; the wheel and
the arrows still move the view, and Ctrl+drag still moves a detected
artifact's bound. Mark on an artifact's window, or anywhere with **Go to
(s)**. The periods go to the dataset's manifest at once, and the table, the
plot and a Visualize plot of the dataset follow; **Clear** removes them all.
Marking needs a window drawn, stops by itself when you leave the tab or the
dataset, and with **Esc**. It is refused while a run is under way. The
periods table, titled `Manual periods of <Name> (N, saved in its manifest)`,
lists them in recording seconds: **Start (s)**, **End (s)**, **Duration (s)**.
Kept in the manifest, they survive a rescan, a new config and a script that
runs the same recording. The Visualize tab's **Mark manual periods
(Artifacts tab)** opens this plot on the stretch it shows, with **Mark
artifacts** on.

**Measuring a stretch.** **Measure** (beside *Shade artifacts*, or **M** over
the plot; amber while on) turns the same drag into a selection: the stretch
dragged over is shaded **blue** and scored by every detection method at once
([`EphysDataset.measureArtifacts`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#artifact-detection-and-blanking)).
The **Selection** tab on the right comes to the front. It shows:

- a summary: the stretch's span, length and samples, the window it was
  measured against, and which methods would flag it;
- one row per method (*Running RMS* with its window, *MAD*, *Absolute*,
  *Common mode*) giving its peak statistic (robust SDs or µV), its threshold,
  the channels over it, and the share of the stretch it would flag
  (*Min channels* applied, no stitching or padding). Rows that would flag are
  shaded;
- one row per channel giving RMS z, MAD z, peak, RMS and peak-to-peak µV,
  sorted by the method chosen on the left. Any column sorts on a click, and
  that sort is kept for every selection and the next session; right-click →
  **Clear sort** returns to the method's order ([Sorted tables](App-Overview#sorted-tables)).
  The channels over its threshold are shaded.

The baselines (median / MAD) are those of the whole window shown (detection
takes them over the whole recording), so measure on a window with enough clean
signal around the stretch (a wider **Context**, or **Go to (s)**). The method
chosen on the left is held to its **Threshold** (marked *(set)*), and the
others to their defaults. *Min channels*, the RMS window and the channels
excluded on the Probe tab come from the left too. Editing them re-scores the
selection. *Common mode* is scored on the signal as recorded, as its detector
reads it: with a common reference the window is read again unreferenced. A
reader that cannot read a window leaves it out and the summary says so. A
click clears the selection, and another window (stepping, paging, a new
dataset) drops it. **Mark artifacts** and **Measure** are one drag in two
modes: turning one on turns the other off. Measuring writes nothing, so it
works during a run too.

<!-- toc -->
**Contents**

- [In a run](#in-a-run)
- [Artifacts from a script](#artifacts-from-a-script)

<!-- /toc -->

## In a run

While **Enable automatic detection** is ticked, the pipeline's `artifacts`
step runs the detector over each ticked dataset's whole recording and, with
**Cache intervals**, keeps what it found in
`<output folder>/<Name>_artifacts.json`. Later steps and runs reuse that
detection while what decides it is unchanged: the detection settings, the
common reference, the excluded channels and the recording's files. Otherwise
they detect again. The manual periods and the bounds moved by hand are
applied each time the periods are used, so marking a period or moving a bound
needs no new detection ([artifact cache](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#run)). The step
runs its chunks on the process pool when the Run tab's **Parallel** box is
ticked; the periods are the same either way.

Each step that reads the recording then takes the manual periods, plus the
automatic ones when its box above (*Erase in sorting*, *Apply in spike
detection*, *Erase in the signals*) is ticked:

- **Sorting** erases them in the `.bin`, as **Erase with** says. Periods
  that cover more than half of the recording refuse the dataset, because
  Kilosort4 would find no spikes. The detection runs in MATLAB before
  Kilosort4 starts, even for a background run, unless the `artifacts` step
  or the cache has it already.
- **Signals** draws a straight line across each before LFP / MUA / SPIKE are
  derived, and records them in every file, while the Signals tab's *Erase the
  artifact periods first* is ticked ([Signals](Signals-Tab#signals)). The analysis and
  the DatasetBrowser (its **Artifacts** selection) then leave out the epochs
  that touch one.
- **Spikes** rejects the events inside them, or erases them before
  detection, as the Spikes tab's *Artifact periods* says; with *Ignore them*
  it detects as though there were none ([Spikes](Spikes-Tab#spikes)).

The [Diagram](Run-and-Flow-Tabs#diagram) tab draws this path: the detector's stages, the
automatic and manual periods, and the steps they reach (orange). A click on
one of those boxes there opens its setting here.

## Artifacts from a script

```matlab
ds = EphysDataset("D:\EPHYS\SUBJ-ID-1255\SUBJ-ID-1255_260908_103949");
cfg = ds.ArtifactConfig;  cfg.Enabled = true;  cfg.Method = "rms";  cfg.Threshold = 9;
ds.ArtifactConfig = cfg;
S  = ds.analyzeArtifacts();          % the preview: per-channel counts, share of the recording; writes nothing
ds.addArtifact(120.5, 121.2);        % a manual period, in seconds
ds.writeManifest();                  % save it in the manifest
iv = ds.artifactIntervals();         % [k x 2] seconds: manual + automatic, merged
```

`ds.ArtifactConfig.Reference` (`"none"`, `"car"`, `"cmr"`) sets the common
reference. See
[Artifact detection and blanking](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#artifact-detection-and-blanking)
and [Common reference](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#common-reference-car--cmr).

More in [Working with datasets](Working-with-Datasets#artifacts) and [API: EphysDataset](API-EphysDataset).
