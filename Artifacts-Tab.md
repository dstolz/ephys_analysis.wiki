<!-- Generated from documentation/EphysPipelineApp.md ("## Artifacts") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

# Artifacts

Artifact periods are stretches of a recording that the steps leave out:
Sorting erases them in the `.bin` Kilosort4 sorts, Signals in the data it
derives LFP / MUA / SPIKE from, and Spikes rejects the events inside them or
erases them before detection ([In a run](#in-a-run)). The recording files are
never changed. A period comes from one of two sources:

| Source | Where it comes from | Applies |
| --- | --- | --- |
| manual periods | marked by hand on this tab's plot (**Manual periods...**, then **Mark artifacts** in its window); saved in the dataset's manifest | always |
| automatic detections | the detector set up here, run over the whole recording by the pipeline's `artifacts` step | while **Enable automatic detection** is ticked, to the steps ticked under it |

![The Artifacts tab after Detect / Preview](images/app-artifacts-tab.png)

The tab holds the automatic detector
([`EphysDataset.detectArtifacts`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#artifact-detection-and-blanking))
and the manual periods, after the common reference, in three columns: the
settings, on tabs, with **Detect / Preview** and **Manual periods...** below
them, the artifact viewer at full height (one plot, where the detected
artifacts are reviewed and the manual periods marked), and two tabs on the right:
**Preview** (the preview's summary with its per-channel table) and
**Selection** (a stretch measured with **Measure**, below). The right column is
hidden when the app opens, so the plot takes its width: press
**Preview / Selection**, at the right end of the row above the plot, to show
it, and again to hide it. A **Measure** drag shows it.

The left column, from the top:

| Part | Holds |
| --- | --- |
| **Dataset** | the active dataset: the one the tabs below show (its bad channels, its ICA components, the channels left out of its reference, its local reference), **Detect / Preview** analyzes and whose manual periods are marked |
| **Bad channels**, **ICA**, **Reference**, **Detection** | the settings, one tab each, in the order a read of the recording applies them; **Detection** is shown when the app opens |
| **Detect / Preview** and the line under it | the preview of the active dataset with the settings of all four tabs (below) |
| **Manual periods (N)...** | how many manual periods the active dataset has; opens the Manual periods window, which lists them and holds **Mark artifacts** and **Clear all** (*Marking manual periods*, below) |

A settings tab that needs attention carries the sign the tab strip uses
after its name: *Reference x* for an error, *Detection !* for a warning.
Its tooltip says why. The sign comes from the config's problems with the
fields the tab edits (as on the tab strip, *Detection* is signed only while
automatic detection is on), and from a line on the tab shown in red, such as
the local reference's or ICA's when a run would stop. So a problem shows while
another tab is in front. A setting opened from the [Diagram](Run-and-Flow-Tabs#diagram) or
from the Run tab's issues shows its tab.

The **Bad channels** tab leaves
the active dataset's bad channels out of every step that works on the signals:
the common reference, artifact detection, spike detection, the sorter (dropped
from its chanMap; they stay in the `.bin`) and the Signals step, so the exports
([Bad channels](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#bad-channels)). A bad channel is one whose
noise floor lies outside the *Good noise* band on the **Reference** tab,
which stays live while the box is ticked.

| Control | Maps to |
| --- | --- |
| **Leave out bad channels** | `Artifacts.ExcludeBadChannels` (off): leave each dataset's `BadChannels` out of every step. A run or preview suggests them for a dataset whose list was never set, whatever the reference |
| Bad, **Suggest** | the active dataset's `BadChannels` (written to its manifest). **Suggest** measures each channel's noise floor on a sample of the recording as it is and fills the field (each channel's ratio goes to the log); typing a list marks it set by hand. A list that does not parse changes nothing (an alert says why). Channels excluded on the Probe tab are not counted |
| **Apply to ticked datasets** | gives every dataset ticked in the Project table the Bad field's list, in place of its own, set by hand, and writes their manifests; with none ticked it asks you to tick some. A click on it commits the field first, so the active dataset takes the list too |
| right-click a lane of the viewer's plot | **Mark ch *N* as bad** / **Unmark ch *N* as bad** adds the lane's channel to the Bad list or takes it off (set by hand, as typing it); **Leave out bad channels** ticks or unticks the box |

The viewer draws the bad channels' lanes light gray, with *(bad, left out)*
after their names while **Leave out bad channels** is ticked and *(bad)* while
they are only listed; the Probe tab's exclusions are gray too, *(excluded)*.
The preview's per-channel table grays their rows.

The **ICA** tab, ICA denoising before every step, is for noise that many
channels share. Movement, or the reference electrode's own signal, shows up on
all of them at once. ICA splits the recording into components; the ones you
mark are subtracted from every channel before anything else, and the rest is
kept. It is the config's `ICA` section, not part of `Artifacts`: every step
that reads the recording takes it, whether or not detection is on, and a
problem with it signs the tab, and colors the Artifacts tab even while detection is off. It is off by
default, and the recording is then read as stored. The method, the measures
and its limits are in [ICA denoising](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#ica-denoising).

![The ICA tab with ICA enabled, on a dataset whose components are picked](images/app-ica-panel.png)

| Control | Maps to |
| --- | --- |
| **Enable ICA denoising** | `ICA.Enabled` (off): fit a model once per dataset, on a sample of its recording, and remove the components chosen for the dataset from every read of the recording, as stored, before the local and the common reference: artifact detection, the sorting `.bin`, spike detection, the signals ticked for it on the Signals tab and the Visualize tab's *As the pipeline*. Which components is each dataset's own, kept in its manifest. The settings below show only while it is ticked |
| Method: *Picard (maximum likelihood)* / *RICA (MATLAB)* | `ICA.Method` (`"picard"` / `"rica"`). Picard is the default; it is a separate package (github.com/pierreablin/picard) that comes with this repository, in `toolboxes/picard_matlab`, so there is nothing to install (a copy on the MATLAB path, or one `PICARD_DIR` names, is used instead). RICA is MATLAB's `rica`, in the Statistics and Machine Learning Toolbox, with nothing to install. Another method fits another model, and its components are picked again |
| Components: number, **Automatic** | `ICA.NumComponents`: ticked (the default) is `NaN`, as many components as the rank of the fit sample (one per channel fitted when the channels are all independent); untick it to type a number, at most the channels fitted |
| Fit high-pass (Hz) | `ICA.FitHighpassHz` (1; 0 = none): a zero-phase high-pass of the sample the model is fitted on, so that slow drifts do not steer the fit. The recording itself is not filtered: the components are removed from the broadband read |
| Convergence tolerance: number, **Method's default** | `ICA.Tolerance`: the fit stops once its convergence measure is below it (Picard: the largest entry of its projected gradient; RICA: its gradient tolerance). Ticked (the default) is `NaN`, the method's own, which the field shows: 1e-7 for Picard, 1e-6 for RICA. Untick it to type a value. When a fit ends with *did not converge*, raise it ten times at a time (Picard: 1e-6, then 1e-5); a smaller value fits more closely and takes longer. Another value fits another model, and its components are picked again; the method's own, unticked and left as shown, is the same as ticked and keeps the model |
| Max iterations: number, **Method's default** | `ICA.MaxIterations`: the most iterations the fit may take before it ends with *did not converge*. Ticked (the default) is `NaN`, the method's own, which the field shows: 500 for Picard, 1000 for RICA (for each of its fits). Untick it to type a whole number. When a fit ends with *did not converge* while its progress showed the gradient still falling toward the tolerance, raise it (2000, say); when the gradient had stopped falling, raise the tolerance instead. A fit stops where it converges, so changing it keeps the models already fitted, and the components picked on them; it only lets a slow fit run longer |
| Fit on: *CPU* / *GPU (NVIDIA graphics card)* | `ICA.Device` (`"cpu"` / `"gpu"`): where the Picard fit runs. CPU is the default. GPU runs it on the computer's NVIDIA graphics card through the Parallel Computing Toolbox, many times faster (a fit of minutes takes seconds). Where MATLAB finds no GPU it can use, the fit runs on the CPU and a warning says so. Off for RICA, which always fits on the CPU (the choice is kept). Changing it keeps the models already fitted: the CPU and the GPU fit the same model, to rounding ([On the GPU](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#on-the-gpu)) |
| Components picked: *By hand (a run stops until reviewed)* / *Automatically (suggestion rules)* | `ICA.Selection` (`"manual"` / `"auto"`). By hand: a run stops on a dataset whose components were never reviewed; open **ICA components...**, tick the ones to remove and **Save**. Automatically: a dataset never reviewed takes the components the suggestion rules pick (broad components that follow the average of the channels, and line noise, with the starting thresholds of the config's `ICA.Suggest_*` fields), saved in its manifest; a choice made by hand is kept. A model fitted again as another model (other settings, channels or recording) voids a choice made on the old one: with *By hand* the dataset is then not reviewed; with *Automatically* a voided suggestion is suggested again, but a voided choice made by hand is never replaced by a suggestion, and the dataset waits for you |
| **ICA components...** | opens the [ICA components window](#ica-components) on the active dataset (on while ICA is enabled and a dataset is active) |
| **Fit ticked** | fits the model of every ticked dataset (Project tab) now, one after another, under one progress dialog, and keeps each in `<Name>_ica.mat`, so that reviewing a batch of datasets needs no fit between them: **ICA components...** then reads each model back. A model already kept for the settings in force is only read back. What the first read does to the choice is done too: a choice made on another model is voided (an alert names those datasets), and with *Automatically* a dataset never reviewed takes the suggestion. The status line says how many models were fitted and how many were already kept, and how many datasets still need their components reviewed; failures are listed in an alert. **Cancel** stops the fit under way (nothing kept for it) and the datasets after it; the models finished stay kept. An open [ICA components window](#ica-components) whose dataset's model was fitted again is closed at the end, its unsaved ticks dropped (the status line adds *The ICA components window was closed: its dataset's model was fitted again, so its ticks no longer apply (nothing was saved).*); a window whose model is still the dataset's stays open. The Artifacts plot then takes the active dataset's new model. On while ICA is enabled and a project is scanned |
| the line under them | the active dataset's state, read from its properties and its files only; it never fits (see below) |

`ICA.FitSegmentSec`, `FitSamples`, `LineHz` and the `Suggest_*` rules have no
control and keep the config's values (a script or the config file sets them;
[the section](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#sections)). There is no **Apply to ticked
datasets**: components are numbered per model and do not carry from one
recording to another.

The line at the bottom of the tab says, for the active dataset: with ICA off, *Off:
every step reads the recording as stored.* With it on, the dataset's name and
either *N components*, *model fitted (kept in `<Name>_ica.mat`)* or *not fitted
yet (fitted on the first read, by ICA components..., or for every ticked dataset
by Fit ticked)*; then *.* for a
dataset never reviewed (with *Automatically*, *; the suggestion rules pick the
components on the first read.*), *, none removed (reviewed).*, *, none removed
(suggested by the rules).*, or *, N removed (set by hand / suggested by the
rules): 1,4.* A choice made by hand that a refit voided shows as *; none
removed (the choice made by hand was voided by a new fit).* What a run would
stop on follows in red, *A run would stop:* and the reason, and signs the tab. The reasons are
that the components were never reviewed (*open ICA components..., tick the
ones to remove and Save*); that, with *Automatically*, the components chosen by
hand were voided when the model was fitted again and are not replaced by a
suggestion (*open ICA components..., tick the ones to remove and Save*); that
the components were chosen on another model (*fitted again since: review them
again in ICA components...*); that an ICA setting cannot be used; or that the
recording cannot be read from any sample, which the fit needs.

The **Reference** tab, the local and the common reference for every step,
is the config's `Reference` section, not part of `Artifacts`: every step that
reads the recording takes the reference, whether or not detection is on, and
a problem with it colors this tab even while detection is off. It sits here
because detection is the first of those reads, and the viewer shows the
referenced signal. The Signals tab picks which derived signals take it.

| Control | Maps to |
| --- | --- |
| **Local reference first** | `Reference.Local`, a setting for the whole pipeline: before the common reference, subtract from each channel its dataset's local reference channel, as recorded: one per shank, or one for the whole probe ([Local reference](#local-reference)). The line under it gives the active dataset's references and, while it is ticked, what a run would stop on, in red |
| **Give new datasets their probe's default** | `Reference.LocalAutoAssign`: a dataset without a local reference of its own takes its probe's default, on its own channels, and keeps it in its manifest, on Scan and when a run starts ([A probe's default](#a-probes-default)). **Save and use for new datasets** in the window makes a probe's default and ticks it |
| **Local reference...** | opens the [Local reference window](#local-reference) on the active dataset's probe |
| Reference: *None (as recorded)* / *CAR: common average* / *CMR: common median* | `Reference.Mode` (`"none"` / `"car"` / `"cmr"`), a setting for the whole pipeline: subtract, sample by sample, the mean or median of the good channels from every channel, once, as each step reads the recording - artifact detection, the noise level of the fill, the sorting `.bin` (Kilosort4's own `do_CAR`, or a SpikeInterface sorter's own common reference, is then turned off, so it is not referenced twice), spike detection, the derived signals ticked on the Signals tab (MUA and SPIKE by default, not the LFP), and the Visualize tab's *As the pipeline*. The preview and the viewer show the referenced signal. A config saved with the adaptive weighted CAR (`"wcar"`, since removed) keeps the reference shown and says so when it is opened. See [Common reference](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#common-reference-car--cmr) |
| Good noise (x median): *low* to *high* | `Reference.BadLow`, `BadHigh` (0.3 and 2, Ludwig et al. 2009): a channel whose noise floor lies outside this band, relative to the median across channels, is suggested to stay out of the reference, and is suggested as bad while *Leave out bad channels* is ticked |
| Left out, **Suggest** | the active dataset's `ReferenceExclude` (written to its manifest): channels kept out of the average, though still referenced. **Suggest** measures each channel's noise floor on a sample of the recording and fills the field (each channel's ratio goes to the log); typing a list marks it set by hand. A list that does not parse changes nothing (an alert says why). A dataset whose list was never set gets the suggestion on its first referenced run or preview. Channels excluded on the Probe tab, and the bad channels in force, stay out of the reference too |

The **Detection** tab is the config's `Artifacts` section, after its bad
channels; the rows after *Order channels by probe layout* are the controls
outside the tabs.

| Control | Maps to |
| --- | --- |
| **Enable automatic detection** | `Artifacts.Enabled`: run automatic detection (manual periods always apply) |
| Method, Threshold, RMS window, Stitch gap, Pad, Min channels | `Artifacts.Method`, `Threshold`, `RmsWindowMs`, `MergeGapMs`, `PadMs`, `MinChannels` |
| High-pass before detecting, High-pass (Hz) | `Artifacts.Filter`, and `FilterCutoff`: a high-pass filter's cut-off, or a band-pass filter's lower edge. `FilterType`, `FilterOrder` and a band's upper edge have no control and keep the config's values; with a low-pass filter (a config written by hand or by a script) the field is off. They apply to runs as well as the preview |
| Erase with: *Gaussian noise (recording level)* / *Zeros* | `Artifacts.Fill` (`"noise"` / `"zero"`): what replaces the artifact samples, manual periods included. Noise by default - Kilosort4 reads a block of zeros across every channel as a signal discontinuity. Each period becomes a straight line between the signal's levels on either side plus that noise; its level is measured on up to 16 chunks spread over the recording, above `Artifacts.NoiseBandHz` (300 Hz), and `Artifacts.NoiseSeed` makes a rerun repeat; neither has a control here |
| Erase in sorting (in the .bin the selected sorter sorts) / Apply in spike detection (reject or erase: Spikes tab) / Erase in the signals (LFP / MUA / SPIKE, before filtering) | `Artifacts.ApplyToSorting`, `ApplyToSpikes`, `ApplyToSignals`: whether the detected artifacts reach those steps (manual periods always do). The signals take any periods only while the Signals tab's *Erase the artifact periods first* is ticked, and spike detection only while the Spikes tab's *Artifact periods* does not ignore them |
| Cache intervals | `Artifacts.CacheIntervals` (`<Name>_artifacts.json`) |
| Order channels by probe layout | display only, not saved: the viewer's lanes and the per-channel table in probe order (below). Needs a probe (the dataset's, else the config's default probe), and is ticked by default when there is one |
| Dataset (above the tabs) | the active dataset, the same choice as the Dataset menu and the other tabs' Dataset boxes |
| **Detect / Preview** | `analyzeArtifacts` over the active dataset (streamed, read-only; on the process pool when the Run tab's **Parallel** box is ticked): summary + per-channel table, and the detected artifacts in the viewer. With ICA on, the model is worked out first; if that replaces the model an open **ICA components...** window shows (an ICA setting changed), the window is closed, its unsaved ticks dropped, and the status bar says so |
| Detected artifacts: ◀ / number / ▶, Go to (s), Context (ms), Channels, **Shanks** (with **All**), Color by shank, Scale, **Shade artifacts**, **Reset view**, **?** | the artifact viewer (display only, below) |
| **ICA**, **Follow component**, **Heatmap**, **Traces on top** (the row above the plot, under Channels / Shanks) | the viewer's ICA view and heatmap (display only; the *ICA* list and *Follow component* are kept between sessions, and so are *Heatmap* and *Traces on top*; *ICA and the heatmap*, below) |
| The strip under the plot | display only: the whole recording, with lines that show where ICA is active; a click shows that time in the plot (*The whole recording*, below) |
| **Measure**, the **Selection** tab | display only: a stretch dragged over the plot, scored by every detection method (*Measuring a stretch*, below) |
| **Preview / Selection** | display only, not saved: shows or hides the right column, the **Preview** and **Selection** tabs (hidden when the app opens) |
| Ctrl+drag on the viewer, **Restore bounds** | the active dataset's `ArtifactAdjustments`: detected artifacts with their onset or offset moved by hand (written to its manifest; *Moving a detected artifact's bounds*, below) |
| **Manual periods...**: the window's periods table, **Mark artifacts**, **Clear all** | the active dataset's `ManualArtifacts` (written to its manifest); **Mark artifacts** marks them on the viewer's plot (*Marking manual periods*, below), **Clear all** removes them all, after asking (it cannot be undone). **Keep on top of the app** is display only |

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
once (common mode aside). With a common or a local reference on, **Also test the unreferenced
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

**The preview.** **Detect / Preview** fills the **Preview** tab on the right
(press **Preview / Selection** to show it).
Its summary gives the settings (method and threshold, RMS window, stitch gap
and pad, min channels), what was read (duration, channels, samples, rate),
the samples flagged and their share of the recording, the number of
intervals, the worst channel, and whether a run applies the detection
(*applied* while **Enable automatic detection** is ticked). The per-channel
table lists **Ch**, **Name** (and **Shank** with a probe), **#Samples**
flagged on that channel and **% of duration**. Those counts come before the
**Min channels** combination, so they show which channels drive the
detections. The preview writes nothing.

**A kept detection.** When the active dataset's `<Name>_artifacts.json` holds
a detection made with the tab's settings (by a pipeline run, or by the
[precompute after a copy](Copy-Tab#precompute-for-curation)) and its per-channel
counts, the tab shows it at once, without reading the recording: when the tab
opens, when it shows another dataset, as soon as the precompute has done the
active dataset, and on **Detect / Preview**. The line under the button then
says `Kept detection of <Name> (<Name>_artifacts.json, ...): the recording was
not read again.` Change a setting and **Detect / Preview** reads the
recording. A detection is matched on everything that decides what it finds
(settings, bad channels, reference channels, ICA components), so one that
cannot be matched without reading the recording (bad channels or reference
channels not settled yet) is not shown. A file from before the counts were
kept is still used by a run, but the tab detects again.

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
since the preview. The plot has no legend and no text under it, so it takes
the full height: **?** (right of **Reset view**) says what each color means and
lists the mouse and keys (below), and the **Shanks** buttons name the shanks'
colors (*Probe layout*, below). **Scale** fits the lanes to the whole window, or to the
kept signal: six robust SDs of the signal outside the artifacts (at most the whole
window's fit), so the artifact and any leftover of it are clipped and you can
check that none of it is left on either side. **Manual** takes the lane spacing typed in **Lanes
(uV)**; otherwise that field shows the spacing drawn, and typing in it switches
to Manual (0 goes back to fitting). Every built-in reader reads just the
window shown (an Intan traditional file block by block); a third-party reader
without random access reads the chunk that holds the artifact once and keeps
it while you step through that chunk's artifacts. A new active dataset clears
the viewer.

**ICA and the heatmap.** A row of controls above the plot, under the
**Channels** / **Shanks** row, holds **ICA**, **Follow component**, **Heatmap**
and **Traces on top**. **ICA** is on while ICA denoising is enabled and the
dataset has a fitted model: *ICA removed* (the default) draws the signal as a
run reads it, with the chosen components taken out; *Original (no ICA)*
without them; *ICA removed + original* both, the original in light blue
under it; *What ICA removes* what the ticked components take out (the original
minus the ICA removed). Spike-shaped events in those traces are a sign that a
ticked component carries neural signal and should be kept. **I** over the plot
flips between *Original (no ICA)* and the ICA view shown before it, to blink
between before and after. While **ICA components...** is open, the plot takes
out the components ticked there as you tick them, and **Follow component**
draws the channels that carry most of the component selected there; see
[ICA components](#ica-components). Both settings are kept between sessions.

**Heatmap** draws a colored picture of channels by time under the traces: blue
negative, white zero, red positive. It is *Off* by default.

| **Heatmap** | Colors |
| --- | --- |
| *Off* | no heatmap |
| *Selected component* | what the component picked in the ICA components window contributes to each channel, in microvolts, as the pipeline would see it (after the reference and the preview's filter). It needs that window open with a component picked; otherwise no heatmap is drawn and the plot's subtitle says to pick one. One component has the same time course on every channel, scaled by its weight, so this view shows when it is active and how large it is on each channel, in step with the traces |
| *What ICA removes* | what the ticked components together take out of each channel (the saved choice when the window is closed). It shows whether the removal is broad (noise shared by the channels) or concentrated on a few channels |
| *Signal* | the signal the traces draw, as colors |

*Selected component* and *What ICA removes* need ICA denoising on and a fitted
model; otherwise no heatmap is drawn and the subtitle says so. **Traces on
top** (ticked by default) draws the traces over the heatmap, on the same
channels as usual (**Channels**, **Follow component**). Unticked, the heatmap
is alone and shows every channel on the shanks shown (the **Shanks** buttons),
top of the probe first while **Order channels by probe layout** is ticked;
**Channels** and **Follow component** are then grayed. Full color is
the lane's half height, so with the traces on top a fully red or blue patch is
a deflection that reaches the lane's edge, and the colors compare directly with
the traces. Alone, the scale is fitted to the heatmap's own values by the
**Scale** list. The voltage keys (below) and **Scale**: *Manual* change it, and
the y label gives the value (*color ±12 uV*). The orange and purple shading
stays visible over the heatmap. With more than about 40 rows, only some lanes
are labeled on the y axis. **Heatmap** and **Traces on top** are kept between
sessions.

Each stretch the plot reads (a step, a page, **Go to**) uses the dataset's ICA
model when its components are reviewed. A model held, or kept in
`<Name>_ica.mat` for the settings in force, is used at once. When there is
none for those settings (an ICA setting or the bad channels changed, or the
file is gone), the plot fits it first, under a progress dialog, *Artifacts:
ICA model*, with **Cancel**; it never fits without showing it. **Cancel**
keeps nothing: the stretch is drawn without ICA, its subtitle says *NOT ICA
denoised (the ICA fit was canceled)*, and the status bar says why. The next
stretch read asks again; **Fit ticked** or **ICA components...** fit the
model once, after which the plot needs no fit.

**Go to (s)** shows a stretch of the recording instead of an artifact: from
the time typed (the field is empty until a stretch is shown, and then holds
its start), 2 s long (or as wide as the stretch already shown), at most
10 s and kept inside the recording, drawn as the detector sees it (filtered
as the last preview, else as the detection settings say). No artifact is
chosen, so there are no dashed bounds; every detected artifact and manual
period in it is shaded, and the channels drawn are the ones largest in it.
It works before any preview, so manual periods can be marked anywhere. On a
stretch, PgDn / PgUp page to the next / previous stretch as wide and End /
Home go to the recording's end / start; ◀ / ▶ go back to the detected
artifacts (the last before the stretch, the first after its start).

**The whole recording.** The strip under the plot shows the active
dataset's recording from start to end, as the Visualize tab's overview strip
does: its signal, the detected artifacts of the last preview shaded orange
(with any bounds moved by hand) and the manual periods purple, each at least a
pixel wide, and a blue box where the plot is. Click it to show that time in
the plot: the detected artifact clicked (within three pixels of it, the
nearest), with its **Context**, or else a stretch of the recording around the
time clicked, as **Go to (s)** shows it (2 s, or as wide as the stretch
already shown). Only a plain left click counts. It works before any preview,
so it is also a quick way to find a place to mark a manual period. The signal
is the recording as stored, with no ICA and no reference, so it stays put
while the settings on the left change, and a broad artifact a reference would
cancel still shows; per pixel column it is the median, over the channels a run
keeps, of each channel's min and max. It is drawn from the recording's
envelope, `<Name>_envelope_recording.dat`, the file the Visualize tab uses for
the recording read as stored (*Envelope*, under [Visualize](Visualize-Tab#visualize)).
When there is none yet, the tab builds it in the background while it is
showing (the strip's caption says how far; the strip can be used meanwhile),
unless the Visualize tab is already building it, and draws the signal once it
is there. Another active dataset stops the build, and so does closing the app.

**Where ICA is active.** While the dataset has an ICA model, the strip also
draws lines that show where in the recording ICA components are active, so you
know where to look before you remove them. There are two, on one scale: dark
red, the components being removed (the ones ticked while **ICA components...**
is open, else the dataset's saved choice), and teal, the component picked in
the ICA components window (only while it is open with one picked). Each line is
the component's peak size per stretch of the recording, in microvolts: the
component's contribution, as its RMS over the channels the model was fitted
on, from the recording as stored. It is a peak, so a brief artifact shows. The
red line is an upper estimate (*at most about*, the components' peaks
combined), exact for one component. The strip's caption gives the microvolts at
full height, for example *; lines: ICA removed (red), component 3 (teal), full
height 85 uV*, or how far the reading is (*; reading ICA activity: 40%*). A
click on the strip still goes to that time, so a bump in a line is one click
away, and **Go to peak** in the ICA components window goes to where a component
is largest. The lines need one pass over the whole recording for each ICA
model. It is read in the background while the Artifacts tab is showing, after
the strip's own signal, and kept in `<Name>_envelope_components.dat`, beside
the other envelopes: a display cache of a few MB, built again when the model
changes (**Fit again**, new ICA settings or channels). Without a model, with
ICA off, or until it is read, the strip shows no lines. The **Overview
envelope** box of the [Precompute for curation](Copy-Tab#precompute-for-curation)
panel builds it ahead of time.

**Probe layout.** With a probe (the dataset's, assigned on the Probe tab, else
the config's default probe), *Order channels by probe layout* is ticked by
default. The lanes are then drawn as
the channels sit on the probe: shank by shank, from the top of each shank down
(larger `yc` first, as the Probe tab draws the probe), with a dotted line
between shanks. The per-channel table follows the same order and gains a Shank
column. **Color by shank** (on by default) draws each shank's kept signal in
its own color. **Shanks** has a button per shank of the probe, in that color,
and stands for a legend: filled while the shank is shown, its color in its text
while it is hidden. Click one to hide or show its shank's channels (the last
one shown stays on); **Channels** still picks the ones the artifact is largest
on among them. With two shanks or more, **All**, after the buttons, shows every
shank again (it is on while one is hidden). With **Color by shank** unticked, the lanes and the buttons are
black. Removed samples stay red. Without a probe the row says *no probe*. The probe's `chanMap` values are `.bin`
rows, as for sorting: recording channel `c` sits at the site whose `chanMap`
value is `c − 1`
([`EphysDataset.channelLayout`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#probe-layout)). The detectors
treat every channel alike, so the order only changes the display. When the
active dataset changes to one on the same probe file, the checkbox keeps its
value and the **Shanks** buttons their selection (with the same shanks). A
different probe (another dataset's, one assigned to the dataset, or, for a
dataset without one, a change of the default probe: an edit, or an opened
config) resets the checkbox to its default and shows every shank again.

**Scaling and stepping.** The plot's x axis is recording time (s). Keep the
pointer over the plot (**?** lists these too). The keys and the wheel do
what they do on the [Visualize](Visualize-Tab#visualize) plot wherever both plots have
the action; PgDn / PgUp, N / P and Home / End step through the artifacts
here, through the recording there.

| Input | Does |
| --- | --- |
| wheel (or Shift+wheel) | zoom time about the pointer |
| Ctrl+wheel (or Ctrl+Shift+wheel) | scale the voltage |
| drag, ← / → | pan time (the arrows a quarter of the view) |
| Ctrl+← / Ctrl+→ | pan time by a whole view |
| Shift+← / Shift+→ | zoom time out / in |
| ↑ / ↓, + / − | scale the voltage up / down |
| PgDn or N, PgUp or P | next / previous artifact (with Shift, ten on); on a stretch, the next / previous stretch |
| End, Home | last / first artifact; on a stretch, the recording's end / start |
| A | auto scale: the voltage at the Scale fit again, the time zoom kept (from *Manual*, *Fit the artifact*) |
| S, **Shade artifacts** | shading on / off |
| I | **ICA** flips between *Original (no ICA)* and the ICA view shown before it |
| R, **Reset view** | show the whole window at the Scale fit |
| Ctrl+drag | move the artifact's onset or offset (below) |
| drag, click (with **Mark artifacts** on) | mark a manual period; remove the one clicked (below) |
| M, **Measure** | Measure on / off |
| drag, click (with **Measure** on) | select a stretch and score it; clear the selection (below) |
| Esc | turn **Mark artifacts** or **Measure** off (in the Manual periods window too) |
| right-click a lane | mark its channel bad or not; **Leave out bad channels** (above) |
| click the strip under the plot | show the detected artifact clicked, or the recording around that time (*The whole recording*, above) |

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

**Marking manual periods.** Manual periods are marked on the same plot, from
a window of their own: press **Manual periods...** (left column, under
**Detect / Preview**; it says how many the active dataset has, e.g. *Manual
periods (3)...*). The window, titled `Manual periods: <Name>`, lists the
active dataset's periods under `Manual periods of <Name> (N, saved in its
manifest)`, in recording seconds: **Start (s)**, **End (s)**, **Duration
(s)**, and holds **Mark artifacts** and **Clear all**. It does not block the
app: keep it open beside the plot while you mark. With **Keep on top of the
app** ticked (the default) it stays in front of the app; untick it to let
the app cover it. The window follows the active dataset, opens where you
last left it, and remembers the box. Pressing **Manual periods...** while
it is open brings it to the front.

Turn on **Mark artifacts** in the window (amber while on, and the pointer
over the plot is a crosshair) and the left button marks: drag over the plot
to add the period dragged over (a purple band follows the pointer; it merges
with the periods it touches and is kept inside the window shown), or click a
purple period to remove it. A drag shorter than four pixels counts as a
click. The plot's own drag-to-pan pauses while marking is on; the wheel and
the arrows still move the view, and Ctrl+drag still moves a detected
artifact's bound. Mark on an artifact's window, or anywhere with **Go to
(s)**. The periods go to the dataset's manifest at once, and the window's
table, the count on **Manual periods...**, the plot and a Visualize plot of
the dataset follow; **Clear all** removes them all, after asking. Marking
needs a window drawn, and stops by itself when you leave the tab or the
dataset, when you close the Manual periods window, and with **Esc** (over
the plot or in the window). It is refused while a run is under way. Kept in
the manifest, the periods survive a rescan, a new config and a script that
runs the same recording. The Visualize tab's **Mark manual periods
(Artifacts tab)** opens this plot on the stretch it shows, and the Manual
periods window with **Mark artifacts** on.

**Measuring a stretch.** **Measure** (beside *Shade artifacts*, or **M** over
the plot; amber while on) turns the same drag into a selection: the stretch
dragged over is shaded **blue** and scored by every detection method at once
([`EphysDataset.measureArtifacts`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#artifact-detection-and-blanking)).
The **Selection** tab on the right comes to the front, its column shown if it
was hidden. It shows:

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

- [Local reference](#local-reference)
  - [A probe's default](#a-probes-default)
- [ICA components](#ica-components)
- [In a run](#in-a-run)
- [Artifacts from a script](#artifacts-from-a-script)

<!-- /toc -->

## Local reference

With **Local reference first** ticked (`Reference.Local`), every step that
reads the recording first subtracts each dataset's local reference: for each
shank, one reference channel, as recorded, from every channel of the shank,
sample by sample (`EphysDataset.applyLocalReference`). The common reference
chosen below it, if any, is then taken over the locally referenced channels;
a channel in no group (a site that is not connected, a channel off the probe)
stays out of that average, though the common reference is still subtracted
from it. A new map saved while a preview is shown marks the preview out of
date, as a changed detection setting does.
The references are each dataset's own (`LocalReferenceMap`, saved in its
manifest), since a good reference site differs between recordings.

**Local reference...** opens a modal window on the active dataset's probe (its
own, a probe rule's or the default, as the steps use). The probe is drawn at
its true site positions, each physical shank as a body (named by its
`kcoords` group, as the analysis app's probe windows draw it; a site parked on
a group of its own stays on its shank):

- **Reference:** *One reference per shank* or *One reference for the whole
  probe*. It opens on the whole probe when one reference serves every shank.
- **Per shank:** click a site, and it becomes the reference of its own shank.
  To give other shanks that reference, click those shanks first (they are
  outlined; a second click drops one; **Unpick shanks** drops all), then the
  site. **Whole probe:** click a site, and it becomes the reference of every
  shank.
- Every site takes the color of its reference, and each reference site is
  drawn as a larger diamond in that color. A shank's body is tinted when one
  reference serves all of it. Sites without a reference are white.
- The table lists the shanks, their channels, their reference and where it
  sits (*on this shank*, *on shank 2*, *off the probe drawn*, or *on this
  shank: becomes zeros, left out*). Type a channel in **Reference** to set a
  shank's reference, also a channel off the probe, such as a separate
  reference wire on an amplifier channel. Clear it to leave the shank without
  one. **Clear all** empties the map.
- The line under the probe sums up the references. In red, it lists what a
  run would stop on (`EphysDataset.localReferenceProblems`): a shank of the
  probe without a reference (sites that are not connected need none), a
  reference that is excluded on the Probe tab or a bad channel in force, a map
  picked on another probe.
- **Save** keeps the map on the active dataset, in its manifest, with the
  probe it was picked on. **Save to N ticked datasets** keeps it on every
  dataset ticked in the Project table that the steps would use the same probe
  for (by file name). Each gets the map on its own channels, matched by
  hardware number (`EphysDataset.recordedProbe`): a recording with channels
  disabled at acquisition gets the channels it recorded, renumbered to its
  rows, and the ones it lacks are left out. A dataset on another probe, or
  one that did not record a reference channel, is skipped, and the status
  bar names it. **Save and use for new datasets** keeps it on the active
  dataset and as its probe's default ([A probe's default](#a-probes-default)).
  **Cancel** or closing the window keeps nothing.
- On a recording with channels disabled at acquisition, the window draws the
  sites it recorded; the others are left off, as on every step.

A reference on its own shank is all zeros after the subtraction, so every step
leaves it out: the common reference, artifact detection, the sorter's chanMap,
spike detection and the derived signals (`EphysDataset.localReferenceZeroed`,
counted as a bad channel in force). The other channels of the shank are kept.
A map saved earlier that does not follow the shanks (from a script, say) is
shown as it is (*mixed* in the table) and kept until a shank is set again.

While **Local reference first** is ticked, the plan stops before any step on
a dataset whose map cannot be used: status `error: local reference`, with the
reason in the Note column. A run of a step on its own stops on the first read
in the same way. The Visualize tab's *As the pipeline* shows the map as it
stands and says in the status bar what a run would stop on. The derived
signals that take the reference (Signals tab) take the local one too: their
files say `local` or `local+car` (and so on). Kilosort4's own `do_CAR` is
turned off only for a common reference; with the local reference alone it
stays as set on the Sorting tab. See
[Local reference](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#local-reference-a-channel-per-shank-or-probe).

### A probe's default

When your recordings on one probe use the same reference sites, set them
once. Pick the references on one dataset and press **Save and use for new
datasets**: the map is saved on that dataset and kept in the config as the
default of its probe (`Reference.LocalDefaultProbes` and `LocalDefaultMaps`,
on the probe's channels; a probe keeps one default, matched by its file name),
and **Give new datasets their probe's default** is ticked
(`Reference.LocalAutoAssign`). Save the config to keep it. From then on every
dataset without a local reference of its own takes its probe's default, on its
own channels (matched by hardware number on a recording with channels disabled
at acquisition), and keeps it in its manifest:

- on **Scan**, after the probe rules; the status bar says how many took it,
  and names those that could not (a recording that did not record a reference
  channel of the default);
- when a run starts, once its checks pass, for the ticked datasets; the log
  says which (`[reference]` lines). The plan checks such a dataset with the
  map it would take.

A dataset's own map is never replaced: set one with **Save** to make an
exception. Until a dataset takes the default, the line under **Local
reference first** says that it will, and what the map is. Saving an empty map
(**Clear all**) with **Save and use for new datasets** removes the probe's
default. See [A probe's default local reference](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#a-probes-default-local-reference)
for scripts.

## ICA components

**ICA components...** opens a window on the active dataset, where you
decide which components to remove, while the Artifacts tab's plot shows what
they take out. The button is on only while **Enable ICA
denoising** is ticked and a dataset is active, and the ICA settings as shown in
the panel go onto the datasets first. The first time, the model is fitted on a sample of the recording
(short segments spread evenly over it, as stored), under a progress bar that
shows reading the sample, then the fit, each with its own bar and time left.
During the fit it says Picard's iteration (at most 500) and how far its
gradient is from where it stops (*ICA: fitting (picard), iteration 37 (at most
500), gradient 3.2e-05 (done below 1e-07)*); RICA shows only which of its fits
is running. This can take many minutes with many channels: fewer components
(untick *Automatic*) make it shorter. **Cancel** stops the fit at the next
Picard iteration (RICA: when its fit ends); nothing is kept, no window opens,
and the status line says so. A model already kept in `<Name>_ica.mat` is read
back instead. The window is titled *ICA
components: <dataset name>*.

![The ICA components window: the table, one component's weights on the probe, its time course and spectrum](images/app-ica-components.png)

- **The table**, on the left, has one row per component: **Remove** (tick it
  to take the component out), **#** (its number in this model), **Variance
  (%)** (its share of the fit sample's variance), **Breadth** (how evenly it
  spreads over the channels: 1 when every channel carries it alike),
  **Kurtosis** (how spiky it is: 3 for noise), **Line ratio** (its power at the
  line frequency over the frequencies beside it: about 1 without line noise),
  **CAR corr.** (its correlation with the average of the channels),
  **Artifact ratio** (its energy in the manual artifact periods over their
  share of the recording), **Spike band (%)** (its share of the power
  between 300 Hz and 6 kHz on the fit sample; amber when the component looks
  like a neuron, see below; NaN for a model fitted before this measure,
  until **Fit again**) and **Suggested** (the rule or
  rules it meets, in amber). A click on a header sorts the table; a click on a
  row shows that component on the right and on the Artifacts plot.
- **The line under the table** gives the number of components and of channels
  fitted (and the rank, when the channels hold fewer independent signals than
  there are channels), how many are ticked and the share of the fit sample's
  variance they carry (the sum of each ticked component's share, which is exact
  only for components that are uncorrelated), how the ticks came about (*not reviewed yet*, *set by
  hand*, *as the rules suggest*), which components the rules suggest and, when
  the ticks are not saved, *Not saved yet: press Save to keep this choice.* In
  red, it lists what keeps **Save** off: no component was found, or ticked
  numbers that this model does not have (press **Clear** or **Suggest**). In
  amber, under the line, a warning appears when a ticked component looks like a
  neuron rather than noise: on few channels (**Breadth** 0.25 or less, about a
  quarter of the channels or fewer) with at least half its power in the spike
  band. Those components' **Spike band (%)** cells are amber too. The warning
  reads *Component(s) 2, 5 look like a neuron rather than noise (on few
  channels, with most of their power in the spike band): removing them removes
  spikes. Check What ICA removes on the Artifacts plot before saving.* It is a
  warning only: **Save** stays on, and the suggestion rules are unchanged
  (`icaSpikeLike` gives the same list to a script;
  [ICA denoising](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#ica-denoising)).
- **The selected component**, on the right: its weight on each channel, drawn
  on the probe at the true site positions (blue negative, white zero, red
  positive; by channel number when the dataset has no probe), its time course
  over the stretch the Artifacts plot shows (as stored) and its power
  spectrum. Step, page or **Go to** on the Artifacts plot to move the stretch.
  A list above the time course picks what that panel shows: *Time course over
  the stretch shown* (as above) or *Average around artifact onsets*. The
  second draws the picked component's average from 50 ms before to 100 ms
  after the start of each artifact period (the detected artifacts of the last
  **Detect / Preview** and the manual periods; up to 50 of them, spread
  through the list), with its standard error as a band and a dashed line at the
  onset. Its title is *Component 3: average around 12 artifact onset(s)*, or
  *... around 50 of 213 artifact onsets*. A component that jumps at the onset
  carries the artifacts; a flat one does not. With no periods yet the panel
  says *No artifact periods yet: press Detect / Preview on the Artifacts tab,
  or mark manual periods there.* The power spectrum keeps showing the
  stretch's.
  The spectrum's title gives the share of the component's power in the spike
  band, e.g. *Component 3: power spectrum (38% of its power at 300-6000 Hz)*. A
  component with much of its power there and weights on few channels may be a
  neuron rather than noise.
- **The list above the probe picture** picks what the picture shows:
  *Weights of the selected component* (as above) or *Variance removed per
  channel (ticked)*. The second colors each channel by the share of its
  variance (on the fit sample) that the ticked components remove together:
  white 0% to red 100%, updated as you tick. Without a probe it is a stem plot
  by channel. Its title names the largest share and the channel. A model
  fitted before this version may not hold the shares; the window then says to
  press **Fit again**. An even pale tint means shared noise is being removed;
  a few strongly red channels mean the ticked set takes most of those
  channels' signal, so check them before saving.
- **The Artifacts plot** follows the window. If the plot is empty when the
  window opens (no **Detect / Preview**, no **Go to**), it shows 2 s from the
  middle of the recording, as **Go to** would. Every tick, **Suggest**,
  **Clear** and **Fit again** redraws it at once, saved or not, with the
  zoom kept; once the window closes it goes back to the dataset's saved
  choice. **ICA** above the plot picks what it draws: *Original (no ICA)*,
  *ICA removed* (the ticked components taken out), *ICA removed + original*
  (the original under it in light blue) or *What ICA removes* (the ticked
  components' own contribution, as traces). **Heatmap** (next to it) colors
  the channels by time: *Selected component* shows what the component picked
  in the window contributes to each channel (no heatmap, and a subtitle that
  says to pick one, while none is picked), and *What ICA removes* what the
  ticked components take out together, so you can see whether it is broad or
  on a few channels (*ICA and the heatmap*, under the Artifacts tab's viewer). With **Follow component** ticked,
  the lanes are the channels that carry most of the selected component
  (**Channels**: how many; on the shanks shown); unticked, they stay the
  ones the artifact is largest on. The strip under the plot draws where the
  ticked components are active (dark red) and the picked one (teal), the
  microvolts at full height in its caption (*Where ICA is active*, under the
  Artifacts tab's viewer), and **Go to peak** (below) goes to where the picked
  one is largest. The plot is filtered as the preview
  detected, after the components are taken out and the reference subtracted,
  as every step reads it. The subtitle
  says which components are out, and *(ticked, not saved)* while they are
  the window's; with none ticked, *no ICA component ticked*, and once a
  choice of none is saved, *no ICA component removed*. **ICA** is on
  whenever the dataset has a model and ICA is enabled, so you can also
  compare with and without ICA with the window closed. When the window is
  closed by the app rather than by you (another dataset picked, a config
  loaded, **ICA components...** pressed again, or **Fit ticked**, **Detect /
  Preview**, the Visualize tab or the Spikes tab's **Preview** fitting the
  model again), its unsaved ticks are dropped and the plot goes back to the
  saved choice too. When a fit closes it, the status line says so (nothing
  saved); it says nothing of a window you had already closed yourself
  (**Save** or **Cancel**).
- **The window stays in front of the app**, but does not block it: you can
  zoom, pan, step and page the Artifacts plot with the usual keys and the
  mouse while the window is open (click the plot first, so the app has the
  keyboard), and the window stays visible. Move it off the plot (and resize
  it): the next one opens where you left it. A message the app shows while
  the window is over it can be hidden behind it; move the window to see it.

**How to judge a component.** These are guides, not rules; look at the
recording before and after.

- Weights spread broadly over the probe, with a high **CAR corr.**, suggest
  noise that every channel shares: movement, or the reference electrode's own
  signal.
- A strong **Line ratio**, with a spectrum peaked at the mains frequency
  (60 Hz, or 50 Hz; and its multiples), suggests mains pickup.
- Weights concentrated on a few neighboring sites are more likely neural.
- Removing a component removes its share of every channel's signal, spikes
  included. If the plot with the component removed loses spikes you want,
  untick it.

| Button | What it does |
| --- | --- |
| **Suggest** | ticks the components the suggestion rules pick (the **Suggested** column), in place of the ticks there are. Off while there are no rules to apply |
| **Clear** | unticks every component: remove nothing |
| **Fit again** | fits the model again, from the same evenly spaced stretches of the recording. With the same settings, channels and recording files it gives the same model, and the ticks are kept (*Fitted again: the same settings, channels and recording give the same model, so the ticks are kept.*). If the ICA settings, the channels fitted or the recording changed, it gives a new model, which replaces this one at once, **even if you then press Cancel**; the ticks are cleared, since component numbers do not carry over to a new model, and a choice saved on the old model no longer applies. While it works, a progress dialog says *Fitting the components again on the recording's evenly spaced fit stretches...*, then shows the fit as above; its **Cancel** stops the fit and keeps the model shown (*Fit again was canceled, so the model shown is kept.*). Closing the window during the fit (or the app closing it: another dataset picked, a config loaded) stops the fit the same way, and nothing is kept |
| **Go to peak** | on while a component is picked: the Artifacts plot shows the stretch of the recording where that component is largest (as wide as the stretch shown, or 2 s), so you can see what it takes out at its most. It uses the activity read for the strip under the plot; until that is read, the window says so (*Go to peak: the components' activity over the recording is still being read (40%): try again when the strip under the Artifacts plot shows its lines*). It works while the Artifacts tab is showing |
| **Cancel** | closes the window and saves nothing (so does closing it) |
| **Save** | keeps the ticked components as this dataset's choice, in its manifest, as reviewed (*by hand*, also when they came from **Suggest**), with the model they were chosen on, and closes. Every step then removes them. Saving none is a choice too: the dataset counts as reviewed, with nothing removed. It is off while a problem is listed in red. The status bar says *<name>: ICA component(s) 1, 4 removed (saved).* Save and **Fit again** are refused while a run is under way. Save is also refused, in red beside the buttons, when the dataset's model was fitted again since the window opened (*... was fitted again since this window opened, so these component numbers belong to a model it no longer has.*): close the window and press **ICA components...** again |

A dataset's choice belongs to the model it was made on. A model fitted again
with other settings (the method, the number of components, the fit settings),
other channels (bad channels settled since) or a changed recording voids it. If
the window opens on a dataset whose earlier choice was voided, a red note beside
the buttons and the status bar say so (*The components chosen before (...)
belonged to another model; ... so that choice is void (saved so)*), and either
*pick them again* or, when the rules suggested again, *check them and Save*.
With *By hand* the dataset is then not reviewed. With *Automatically* a voided
suggestion is suggested again, but a voided choice made by hand is never
replaced by a suggestion: nothing is removed, and a run stops (`error: ICA`)
until you review it. Each dataset has its own components, so
open the window for each one, or use *Automatically* above. See
[ICA denoising](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#ica-denoising) for the measures and the
suggestion rules.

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
  or the cache has it already. With the `artifacts` step in the Run and
  background sorting, the two go dataset by dataset: each dataset's sort
  starts as soon as its artifacts are found, while the next datasets' are
  found. With **Parallel** ticked too, each dataset's `.bin` is written on a
  worker of the process pool, so the next dataset's artifacts are found
  while it is written
  ([With the artifacts step](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#with-the-artifacts-step)).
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

**With ICA denoising on.** Every step that reads a recording takes the
dataset's chosen components out of it first, before the references, so the
artifact detection, the sorting `.bin` (Kilosort4's own `do_CAR` is decided by the common reference
alone, as without ICA), spike detection and the
signals ticked for it work on the denoised recording. The model is fitted by
the first step that reads the dataset, and the fit shows as that step's
progress; the log says `[ica] <Name>: ICA model over N channel(s), K
component(s) (...)` and `[ica] <Name>: removes component(s) 1,4 (chosen by
hand)`. With *By hand*, a dataset must be reviewed first: until its components
are saved, the plan says **`error: ICA`** on the rows of the steps that read
the recording, with the reason in the Note column, and a run (a rehearsal
too) does not start. It also appears for a choice a refit voided, and, with
*Automatically*, for a voided choice made by hand, which no suggestion
replaces. Open **ICA components...** for that dataset and save its components;
with *Automatically*, a dataset never reviewed needs nothing. With *Automatically*, the suggestion rules decide for a
dataset never reviewed, on its first read. The files a step wrote before ICA was on,
or with other components, are listed as stale by the plan and kept unless
**Overwrite** is ticked. Turning ICA on does this even when no component ends
up removed, and so do changing its fit settings or a dataset's components;
the suggestion rules and the line frequency do not. The detection's cache is made again too
([details](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#ica-denoising)).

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
reference. ICA denoising is `ds.ArtifactConfig.ICA`; the components you picked
are the dataset's `ICARemove`, kept in its manifest:

```matlab
cfg = ds.ArtifactConfig;  cfg.ICA.Enabled = true;  ds.ArtifactConfig = cfg;
st = ds.prepareICA();                 % the model, fitted once and kept in <Name>_ica.mat (it can take minutes)
ds.ICARemove = [1 4];                 % the components to remove, numbered as in the window
ds.ICARemoveSource = "manual";        % reviewed
ds.ICAModelKey = st.key;              % the model they were chosen on
ds.writeManifest();                   % reads now take them out, before any reference
```

For a whole project, [ICA denoising](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#ica-denoising) sets it up
in the config. See
[Artifact detection and blanking](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#artifact-detection-and-blanking)
and [Common reference](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#common-reference-car--cmr).

More in [Working with datasets](Working-with-Datasets#artifacts) and [API: EphysDataset](API-EphysDataset).
