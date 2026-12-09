<!-- Generated from documentation/EphysPipelineApp.md ("## Visualize") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

# Visualize

Any signal of the active dataset, with its spikes over it, read a window at a
time. Nothing on disk is changed: the artifact periods are only shaded here
(the manual ones are marked on the [Artifacts](Artifacts-Tab#artifacts) tab's plot;
**Mark manual periods** opens it on the stretch shown here, with its Manual
periods window).

The tab loads the active dataset when it opens, and again whenever the active
dataset changes while it is open (`onPlotVisualization`). It finds what the
dataset has on disk with `EphysDataset.outputs`: the recording (when its files
can be read), the Sorting `.bin`, the Signals step's LFP / MUA / SPIKE / AUX,
the associated sorted units and the Spikes step's detected spikes. **Reload
data** finds them again after a run has written new files. While the tab is
hidden the plot keeps the dataset it shows; the status line then names both
datasets.

![The Visualize tab: the recording around a manual and an automatic artifact period, with sorted units, detected spikes and TTL rows](images/app-visualize-traces.png)

| Control | Meaning |
| --- | --- |
| Show | the continuous signal drawn, from the files this dataset has: *Recording* (as every step reads it), *Sorting .bin* (what Kilosort4 sorted: artifact periods filled, the common reference subtracted when one was on, from its JSON sidecar), *LFP* / *MUA* / *SPIKE* / *AUX* (the extract files), or *None (spikes only)*. The line under it says what the signal is (its band, its reference, the periods erased). The kind shown is kept from one dataset to the next |
| Channels, Lanes | recording channels to draw (`all`, or e.g. `1:16`, `1 3 5`; for a signal whose columns were kept or reordered, its columns are matched to recording channels through its `importOptions`); lanes shown at once |
| Reference | the recording only: *As the pipeline (Artifacts tab)* (the config's common reference, `Reference.Mode`, over its good channels, as every step reads the recording, and with ICA denoising on the dataset's chosen components taken out first, before it) / *None (as recorded)* (as stored: no ICA either) / *Common average (mean)* / *Common median* across the channels shown, taken on the recording as stored, so one reference at most is ever applied. The other signals carry their own |
| High-pass / Low-pass, Filter order | a display filter on any signal (`filterContinuous`, zero phase); blank = off, both = band-pass. Each window is read with a margin so the filter settles. A new filter or reference rescales the traces |
| Remove offset | center each lane on its median in the window drawn |
| Sorted units | ticks or waveforms, one color per unit (twelve colors, in probe order); *Units*: all but noise / good + MUA / good only, by phy's labels (else Kilosort4's); **Waveforms on every channel of the unit**: with *Waveforms* on *Their channel's lane*, each spike is recolored, in its unit's color, on every channel of the unit's footprint (below), not only on its peak channel |
| Detected spikes | ticks or waveforms, one color per channel |
| Draw on | *Their channel's lane* (a unit on its peak channel) or *Lanes of their own* (a raster lane per unit / channel after the traces). With *None* they always get their own lanes |
| Events: Draw, Lines | the digital-input events: *Over the traces* (a solid line at each onset, a dotted one at each offset, across the lanes), *Above the traces (TTL)* (each line as a TTL trace in a 16-pixel row of its own above the top lane), *Both* or *Off*; *Lines* picks the lines drawn (at first every line with an event). **Read events** reads them from the recording when nothing else has them, see below |
| Start, Window, Spacing | the view, which follows every pan and zoom; type to jump. Spacing is the voltage between neighboring lanes (the scale bar at the top right) |
| Plot, Colors | traces, or a heatmap of each bin's extreme per lane (color range ± Spacing) |
| Order by probe | lanes by shank, top of the shank first, with a dotted line between shanks (`channelLayout` on the dataset's probe, else the config's default probe); the units' and channels' own lanes follow the same order |
| Traces | trace color: a solid color (black, blue, red, green, magenta, orange, gray), **By shank** (needs a probe), or **By depth** (position on the probe, top first) / **By channel** (lane order) in the Colors colormap |
| Shade artifact periods | orange (detected) and purple (manual), see below |
| Save view as SVG... | saves what the plot shows as an SVG of vectors, see below |

The display settings are kept between sessions (the `VizOptions`
preference), all but the dataset, **Start**, **Spacing** and the event
**Lines**.

**ICA denoising.** With ICA on, the *Recording* drawn *As the pipeline* has the
dataset's chosen components taken out of every window first, before the
reference, as every step reads it; *None (as recorded)* is the recording as
stored, with no ICA. The ICA model is worked out first, once, under a progress
dialog (it can take minutes). For a dataset whose components were never
reviewed, with *By hand* (a run would stop on it), the traces are drawn
without ICA denoising: an alert says so, the status bar notes it, the
Reference box reads *As the pipeline, but WITHOUT ICA (not reviewed)* and the
line under the plot says *NOT ICA denoised: its ICA components were not reviewed
(ICA components... on the Artifacts tab)*, and the Artifacts tab's viewer says
*NOT ICA denoised (components not reviewed)*, for as long as that lasts. Pick
the components in **ICA components...** and the view follows. With
*Automatically*, the first read fits the model and the rules pick the
components. If that fit replaces the model an open **ICA components...**
window shows (an ICA setting changed since it opened), the window is closed,
its unsaved ticks dropped, and the status bar says so.

![The same window as a heatmap, high-passed](images/app-visualize-heatmap.png)

**Reading.** The viewer ([`EphysTraceViewer`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/EphysTraceViewer.m)
over an [`EphysTraceSource`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/EphysTraceSource.m)) reads only the
window shown, with up to one window of margin on each side, and reduces each
lane to the min and max of every bin of about one pixel column. A draw
therefore costs about the same at any zoom and never scales with the
recording's length. The recording readers (Intan, Open Ephys, binary) all read
just those rows (`readWindowUV`); a reader without random access would be read a
`streamPlan` chunk at a time, the last chunks kept (up to 1.5 GB). A `.bin` is read with `fread`
and its min / max are taken on the stored integers; a `-v7.3` extract is read a
window of rows at a time with `h5read`, and a `-v7` one is loaded once. No file
is held open between reads. A view read at full rate is at most
`MaxReadSamples` (2^27 samples × channels, about 70 s of 64 channels at
30 kHz) wide; a wider one, up to the whole recording, is drawn from the
signal's envelope (below).

**Envelope.** For each signal it shows, the tab keeps an envelope
([`EphysTraceEnvelope`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/EphysTraceEnvelope.m)): the min and max of
every channel over blocks of samples, at block sizes growing 4 times level by
level, down to a level of at most 4096 blocks. It is cached next to the
dataset's outputs, one file per signal (`<Name>_envelope_<what>.dat`: the
recording as stored, with the common reference or with ICA denoising, the `.bin`, each derived
signal; [file-formats.md](File-Formats#signal-envelope-name_envelope_whatdat)),
and built the first time the tab shows the signal, in the background: a span of
the recording or `.bin` at a time on a thread of MATLAB's `backgroundPool`, a
derived signal (which `h5read` cannot read on a thread) a span per tick of a
timer. Each span is read through the same reader as the full-rate view, so the
reference and the `.bin`'s filled periods match, in pieces of at most 2^23
samples × channels. The status line says how far it is ("building the envelope
of Recording for wider views: 35%"); the plot can be used meanwhile. Another
signal or dataset stops the build (its partial file is deleted), and so does
closing the app; the next time the signal is shown the build starts again. Once
built, a view wider than one full-rate read is drawn from the coarsest level
with a block per pixel column or less (the status line says "drawn from the
envelope"), and the overview strip shows the signal. The Artifacts tab's strip
under its plot draws the recording as stored from the same file
(`<Name>_envelope_recording.dat`), and builds it there when it is missing; its
ICA lines come from a second file, `<Name>_envelope_components.dat` (*Where ICA
is active*, under [Artifacts](Artifacts-Tab#artifacts)). The strip is an [`EphysTraceOverview`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/EphysTraceOverview.m) on both
tabs. The envelope holds the
samples as stored, so a view wider than one read needs the display filter off
and the reference *As the pipeline* or *None*; with either set, the view stays
within one read and the status line says why. The cache is used only while its
fingerprint matches: the files read (sizes and modified times), the rows,
channels and rate, the reference and its channels, the ICA components taken out
*As the pipeline* (the choice, the ICA settings that decide the model, and the
channels fitted; not **Fit on**, **Max iterations** or, once components are
chosen, the suggestion rules, which keep the model and the choice), the
`.bin`'s scale, and the block sizes ([format](File-Formats#signal-envelope-name_envelope_whatdat)). A `.bin` or extract written again is noticed within a second and
its envelope built again; a stale file is never shown. For 2 h of 64 channels at
30 kHz the file is about 140 MB (level 1: blocks of 1,024 samples; 2^24 blocks ×
channels at most, so no file passes about 170 MB), and its build reads the
recording once. The files are display caches: the [Clean up](Clean-Up-Tab#clean-up) tab
removes them (**Visualize's envelopes**, ticked by default; it lists the
Artifacts tab's *min / max envelope of the ICA components' activity* with the
others), and an envelope the
tab is showing whose file goes is noticed within a second and built again when
the tab next draws.

**Timing.** Row k of every signal is drawn at (k − 1)/Fs seconds on the
recording's clock, as sorted spike times and the artifact periods are; a bin is
drawn at its first sample. Zoomed in to one sample per bin, every sample is
exact.

**Speed.** A pan inside the margin only moves the axes limits. A zoom or a pan
past it draws again from the samples kept in memory (up to 2^26 samples ×
channels) and reads the disk only for rows it does not hold. Lanes of one color
are one line and each spike color is one line, so the graphics stay small
whatever the channel or unit count. Wheel turns faster than a draw are merged.
On the workstation (64 channels at 30 kHz, `.bin`), a pan inside the margin
takes about 40 ms, a voltage scale or lane scroll 40–90 ms, a zoom out to 60 s
about 0.3 s.

**Spikes.** *Ticks*: one per spike, drawn in the top half of its channel's lane
for sorted units and in the bottom half for detected spikes (so the two stay
apart), or across its own lane; ticks that would fall on one pixel column of one
lane are drawn once. Ticks are 2 points wide, edged in the plot's background
color and drawn in front of the traces, so they show on a dense trace.
*Waveforms*: on a trace lane the trace itself is recolored
over each spike's window, as phy's trace view does (a unit's template window,
at most −1 to 1.5 ms; a detected spike's `windowMs`). On its own lane (or with
no trace) the stored waveform is drawn: the detected snippet in µV, or the
unit's template (in µV when the sort has `bin_scale`, else scaled to the lane).
Waveforms in µV on their own lanes have a scale of their own, not Spacing:
twice the median of the units' template peaks (a channel's peak is the median
of its snippets' peaks), rounded up to 1, 2 or 5 × 10ⁿ µV between lanes, so
the median peak reaches 0.2 to 0.5 of the way to the next lane. The status
line gives it; Ctrl+wheel and **Taller** / **Shorter** scale it with the
traces, and **Auto scale** / **Reset view** pick it again. A template or
snippet spans about 2 ms, so its shape shows only zoomed in (about 20 pixels
in a 0.1 s window on a 1,000-pixel plot); in a wider window it is a vertical
stroke as tall as the spike.
With more than 4,000 spikes in view, or on a trace below 10 kHz, waveforms fall
back to ticks and the status line says so. A unit's *footprint* is its peak
channel and every other sorted channel where its template's peak to peak is at
least 25% of the peak channel's (`EphysTraceViewer.unitLayer`, from every
channel's template, `readSortedUnits(FullTemplates=true)`; the full templates
are let go once the footprints are worked out). Ticks stay on the peak
channel.

**Save view as SVG.** **Save view as SVG...** asks where (the folder used last,
else the dataset's output folder; `<Name>_<start>s.svg`) and writes the window
and lanes shown as vectors, for a figure (`EphysTraceViewer.exportSVG`): the
traces, one path per lane; each unit's or detected channel's spikes as one path
of its own, in its color, on top of the traces (ticks or waveforms, as drawn,
on every footprint lane when that is on); the event lines over the traces and
the TTL rows above them; the dotted lines between shanks, the scale bar, the
lane names and the time axis. Every path is cut at the window's edges. The
shaded artifact periods, the overview strip and the ticks' halo are left out;
a heatmap is saved as an image. From a script, `fig = v.exportFigure()` draws
the same into an invisible figure (`exportgraphics` it to another format;
delete it when done).

**Events.** The events come from the Signals step's extract (lines named and
their polarity applied as when the step ran), else from the dataset's events
file `<Name>_events.mat` (written by the Trials tab, a Signals run or **Read
events**), which gets the polarity of the dataset's `InvertedLines`. With
neither, **Read events** reads the digital inputs from the recording (for
some formats the whole recording) and keeps them in that file. An onset at
row r (t = r/Fs on the events' clock) is drawn at (r − 1)/Fs, on the sample the
line turned on; an offset at the first row after the last on row. Markers that
would fall on one pixel column are drawn once.

**Interaction.** The **?** button at the right end of the toolbar opens a
small window listing these; it can stay open beside the plot. With the pointer
over the plot (as on the [Artifacts tab's plot](Artifacts-Tab#artifacts) wherever both
plots have the action):

| Input | Action |
| --- | --- |
| wheel | zoom time about the pointer |
| Ctrl+wheel | scale the voltage |
| Shift+wheel | scroll the lanes |
| drag | pan time and lanes |
| ← / → | pan a quarter window; Ctrl: a whole window |
| Shift+← / → | zoom time out / in |
| Page Up / Page Down, P / N | the previous / next window |
| ↑ / ↓, + / − | scale the voltage |
| Shift+↑ / ↓ | scroll the lanes |
| Home / End | the recording's start / end |
| A, R | auto scale; reset the view (2 s from the current start, top lane, auto scale) |
| S | shading on / off (**Shade artifact periods**) |

The toolbar above the plot does the same with buttons (**< Page**, **Page >**,
**Zoom in / out**, **Taller / Shorter**, **Auto scale**, **Reset view**). The
strip under the plot shows the whole recording, the view as a blue box, the
spike rate of the layers shown and the artifact periods, and, once the envelope
is built, the signal itself: for each pixel column the median, over the lanes'
channels, of each channel's min and max about its own median, scaled so a
typical column spans 40% of the strip (a large excursion, such as an artifact,
reaches its edge). Click or drag in it to center the plot there.

**Stepping through events.** At the right end of the toolbar, before the
**?**, a box picks an event line (each listed with its number of onsets; at
first the dataset's trial line, else the first line with an onset), and
◀ / ▶ show its previous / next onset, a quarter of the way into the window,
the window keeping its width. The status line then says which onset it is
(`InTrial onset 12 of 240 at 95.3121 s`), or that there is none that way.

**Artifact overlays**: orange = the Artifacts tab's **Detect / Preview**
intervals of the plotted dataset (the detector a run uses, over the whole
recording), while its detection settings are still the ones the preview ran
with; otherwise the automatic detection the last run used
(`<Name>_artifacts.json`, read with the plot: what was erased from the
processed files), and the status line says which. For the last run's periods
it also says whether the current settings would detect the same ones
(`EphysPipeline.cachedDetection`: the file's fingerprint against the one the
current settings give, nothing detected): *with the current settings*, or
*with other settings* (Detect / Preview shows what the current ones find).
It cannot tell while automatic detection is off (a run then erases none of
them) or while a common reference is on whose left-out channels were never set
(the first referenced read suggests them). With neither, none is
shaded and the status line says why. Nothing is detected on the displayed
data. Purple = manual periods. The artifact status line counts both and says where a run
erases the manual periods: in the `.bin`, and in the signals too while the
Signals tab's *Erase the artifact periods first* is ticked. **Mark manual
periods (Artifacts tab)** opens the Artifacts tab's plot on the stretch shown
here (from its start, at most 10 s; *Go to (s)* there) and its Manual periods
window with **Mark artifacts** on, where the periods are added, removed and
cleared; with a plot of another dataset than the active one it just opens the
tab and the window. Manual periods are written to
the dataset's manifest, so they survive a rescan and a restart.
