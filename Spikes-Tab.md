<!-- Generated from documentation/EphysPipelineApp.md ("## Spikes") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

# Spikes

Threshold-detected spike events per dataset with `EphysDataset.spikesToMat`,
`Spikes.*`, written to `<Name>_spikes.mat`
([format](File-Formats#spikes-mat-ephysdatasetspikestomat-the-spikes-step)).
This step does not read the sorted units: they stay in the
sorting folder, where Export and the analysis read them.

Detection streams the whole recording one chunk at a time. For each channel
it filters the chunk, takes a threshold from the filtered noise, finds the
threshold crossings, aligns each to its extremum, keeps a minimum period
between events, drops events above the maximum amplitude and, when asked,
cuts the waveforms ([Spike detection](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#spike-detection)). It
is a detector, not a sorter: a spike seen on several channels is detected
once on each. Chunk joins are not detection boundaries, so no event is lost
or counted twice at a join.

![The Spikes tab with a detection preview](images/app-spikes-tab.png)

- **Filter** (band-pass on, 500–5000 Hz, order 4), **Threshold** (method
  `mad` (a robust SD, median(|x − median(x)|)/0.6745, times the value),
  `std`, `rms`, `percentile` (of |x|) or `absolute` (µV); value blank = the
  method's default, 4, or 99.9 for `percentile`, none for `absolute`;
  polarity `negative` / `positive` / `both`; max amplitude `Inf`;
  **Noise measured over**, `Spikes.ThresholdScope`: *each chunk*
  (default) or *the whole recording*, one threshold per channel from a first
  pass over the recording, see
  [detectSpikes](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#whole-recording-mode); off for *absolute*),
  **Events** (align `trough` / `peak` / `extremum` / `none` within 1 ms; min
  period 1 ms, keeping the earlier of two closer events), **Waveforms** (off;
  window −0.5 to 1.5 ms, source `filtered` / `raw`, edge handling `nan`
  (pad) / `drop`), **Channels & artifacts** (all / manifest
  exclusions / list; **Artifact periods**, `Spikes.ArtifactMode`: *Reject the
  events inside them* (default), *Erase them before detection (the cleaned
  recording)*, whose samples then stay out of the thresholds and are bridged
  by a line for the band-pass, so an artifact neither rings into the samples
  around it nor raises the threshold, or *Ignore them*; the periods are the
  manual ones, plus the automatic detection while it is enabled and the
  Artifacts tab's *Apply in spike detection* is ticked, see
  [In a run](Artifacts-Tab#in-a-run)), **Chunking**
  (chunk cap, edge pad; the parallel switch is on the Run tab), **Output**
  (folder, suffix `_spikes`, MAT version, overwrite).
- **Dataset** + **Preview**: detects on the first *n* seconds (10 by
  default, the field beside the button) of the active dataset with the tab's
  settings, and lists per channel **Ch**, **Name**, **Threshold (uV)**,
  **Events** and **Rate (Hz)**, to tune the threshold before a run. It writes
  nothing, and neither rejects nor erases the artifact periods, whatever
  *Artifact periods* says. The preview's thresholds are always its window's own; with *the
  whole recording* its label says so.
- **Run this step** runs `EphysPipeline.runSpikeDetection`.
