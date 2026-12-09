<!-- Generated from documentation/EphysPipelineApp.md ("## Spikes") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

# Spikes

Threshold-detected spike events per dataset with `EphysDataset.spikesToMat`,
`Spikes.*`, written to `<Name>_spikes.mat`
([format](File-Formats#spikes-mat-ephysdatasetspikestomat-the-spikes-step)).
This step does not read the sorted units: they stay in the
sorting folder, where Export and the analysis read them.

Detection streams the whole recording one chunk at a time. For each channel
it filters the chunk, takes a threshold from the filtered noise, finds the
threshold crossings, aligns each to its extremum (the trough by default,
which is then the event's time and its waveform's center, not the
crossing), keeps a minimum period between events, drops events above the
maximum amplitude and, when asked, cuts the waveforms
([Spike detection](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#spike-detection)). It is a detector, not
a sorter, but one spike is often seen on several neighboring sites: by
default each spike is kept once, on the site where its trough is deepest
(see **One spike on neighboring sites** below). Chunk joins are not
detection boundaries, so no event is lost or counted twice at a join.

![The Spikes tab with a detection preview](images/app-spikes-tab.png)

- **Filter** (band-pass on, 500–5000 Hz, order 4), **Threshold** (its label
  follows the method: *x noise MAD*, *x SD*, *x RMS*, *percentile* or *µV*; method
  `mad` (a robust SD, median(|x − median(x)|)/0.6745, times the value),
  `std`, `rms`, `percentile` (of |x|) or `absolute` (µV); value blank = the
  method's default, 4, or 99.9 for `percentile`, none for `absolute`;
  polarity `negative` / `positive` / `both`; max amplitude `Inf`;
  **Noise measured over**, `Spikes.ThresholdScope`: *each chunk*
  (default) or *the whole recording*, one threshold per channel from a first
  pass over the recording, see
  [detectSpikes](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#whole-recording-mode); off for *absolute*),
  **Events** (align `trough` / `peak` / `extremum` / `none` within 1 ms: the
  sample that is each event's time and its waveform's center, `none` = the
  threshold crossing; min period 1 ms, keeping the earlier of two closer
  events), **One spike on neighboring sites** (below), **Waveforms** (off;
  the checkbox names the sample the window is centered on, *the trough* by
  default; window −0.5 to 1.5 ms around it, source `filtered` / `raw`, edge
  handling `nan` (pad) / `drop`), **Channels & artifacts** (all / manifest
  exclusions / list; **Artifact periods**, `Spikes.ArtifactMode`: *Erase them
  before detection (the cleaned recording)* (default), whose samples then stay
  out of the thresholds and are bridged by a line for the band-pass, so an
  artifact neither rings into the samples around it nor raises the threshold,
  *Reject the events inside them* (the recording is detected on as read, so
  the band-pass of an artifact can cross threshold for a few milliseconds on
  either side of it), or *Ignore them*; the periods are the
  manual ones, plus the automatic detection while it is enabled and the
  Artifacts tab's *Apply in spike detection* is ticked, see
  [In a run](Artifacts-Tab#in-a-run)), **Chunking**
  (chunk cap, edge pad; the parallel switch is on the Run tab), **Output**
  (folder, suffix `_spikes`, MAT version, overwrite).
- **One spike on neighboring sites**: two events are copies of one spike
  when their sites lie within **Site radius (um)** of each other on the
  dataset's probe (`Spikes.CoincidenceRadiusUm`, 50 µm; the true distance
  between the sites' xc / yc) and their troughs within **Jitter (ms)**
  (`Spikes.CoincidenceJitterMs`, 0.5 ms); events further apart in time are
  separate spikes. **Coincident spikes** (`Spikes.Coincidence`): *remove
  copies* (default) keeps each spike once, on the site where its trough is
  deepest; *tag copies* keeps them all, and the spikes file numbers each
  spike (`info.eventId`) and marks its deepest copy (`info.primary`); *off*
  leaves each channel on its own. The probe is the one sorting uses: the
  dataset's own, a probe rule's or the default probe. Without one, every
  copy is kept, and the run's result and the plan say so. Detection works
  through the events from the deepest trough down, so each copy lies within
  the radius and the jitter of the spike it is a copy of. **Neighbors...**
  opens the *Spike neighbors* window on the active dataset's probe. It draws
  the sites at their own x and y, lists each site's neighbors at the radius,
  and circles the radius around the site you click. Editing the radius
  there sets the tab's. With *Align* `none`, copies are compared at their
  crossings, not their troughs (a validation warning).
- **Dataset** + **Preview**: detects on the first *n* seconds (10 by
  default, the field beside the button) of the active dataset with the tab's
  settings, and lists per channel **Ch**, **Name**, **Threshold (uV)**,
  **Events**, **Rate (Hz)** and **Copies** (coincident copies removed, or
  tagged and still counted in Events), to tune the threshold before a run. It writes
  nothing, and neither rejects nor erases the artifact periods, whatever
  *Artifact periods* says. The preview's thresholds are always its window's own; with *the
  whole recording* its label says so. With [ICA denoising](Artifacts-Tab#ica-components)
  on, it reads the recording with the dataset's chosen components taken
  out, as the step does. A model missing for the ICA settings in force is
  fitted first, under a progress bar (*Spikes preview: ICA model*) whose
  **Cancel** keeps nothing and previews nothing; a model already kept is
  read back without one. When a run would stop on the dataset's ICA (its
  components never reviewed with *By hand*, or a choice voided because the
  model was fitted again after an ICA setting changed), an alert says why,
  the label says *Not previewed*, and nothing is previewed. An open ICA
  components window on the model this fit replaced is closed, its unsaved
  ticks dropped, and the status line says so.
- **Run this step** runs `EphysPipeline.runSpikeDetection`.
