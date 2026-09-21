The **Visualize** tab plots the raw data of the active dataset as stacked traces or as a heatmap, and lets you mark artifact periods by hand. Display settings only change what you see: the data on disk is never modified.

![Visualize tab: traces with an automatic (orange) and a manual (red) artifact period](images/app-visualize-traces.png)

## Display options

| Control | Meaning |
| --- | --- |
| **Dataset** | the active dataset. After you choose another dataset, the plot keeps showing the previous one until you press **Plot**. The status line says so, and artifact marking is off meanwhile |
| **File** | `(all)` or one recording file (for recordings split into several files) |
| **Channels** | 1-based channels, e.g. `1:16` or `1 3 5` |
| **Start (s)**, **Window (s)** | the initial view |
| **High-pass (Hz)**, **Low-pass (Hz)**, **Filter order** | blank = off; both set = band-pass (zero-phase Butterworth) |
| **Reference** | **None**, **Common average (mean)** or **Common median** |
| **Detrend (remove mean)** | subtract each chunk's mean |
| **Plot type** | **Traces** or **Heatmap** |
| **Trace spacing (uV)** | vertical offset between traces |
| **Heatmap colors** | `turbo`, `parula`, `hot`, `gray` or `jet` |
| **Sort channels by probe map** | order channels by their position on the dataset's probe |
| **Color channels by shank** | colour each trace by its probe shank |

**Plot** reads the selected data one chunk at a time. Each chunk is detrended, re-referenced and filtered, then added to a display cache with a memory budget: the smaller of 2 GB and a third of the available memory on Windows, 1 GB elsewhere, never below 250 MB. Spans too long for the budget are **peak-decimated** when loaded, and the status line reports the factor.

Channels, window, filters, reference, detrend and trace spacing are remembered between sessions (app preferences).

![Visualize tab in heatmap mode](images/app-visualize-heatmap.png)

## Navigating

With the mouse over the plot:

| Input | Action |
| --- | --- |
| middle-drag | pan time (and amplitude, or scroll channels when more are loaded than shown) |
| wheel | fine scroll in time |
| Ctrl+wheel | jog one window at a time |
| Shift+wheel | zoom the time axis at the cursor |
| Ctrl+Shift+wheel | scale channel amplitude |
| Alt+wheel / Alt+Ctrl+wheel | scroll / page the channel window |
| ← / → | step time by a quarter window |
| ↑ / ↓, PgUp / PgDn, Home / End | scroll, page or jump the channel window |
| `=` / `-` | amplitude gain up / down |
| `[` / `]` | less / more channel spacing |
| `m` | toggle traces / heatmap |
| `r` | reset the view |
| F1 | the full shortcut list |

## Artifact periods

The plot shades artifact periods over the data:

- **orange**: automatic detections, using the [Artifacts tab](Artifacts-Tab) settings;
- **red**: manual periods.

The automatic overlay is computed on the **display cache**, after the display filtering, re-referencing and any decimation. It can therefore differ from what a pipeline run silences, which detects on the raw recording. A display high-pass in particular makes the RMS detector much more sensitive: turn display filters off to check the detector as a run would apply it.

| Control | Effect |
| --- | --- |
| **Mark Artifacts: off** / **Mark Artifacts: ON (drag to mark)** | toggles marking mode |
| left-drag (marking on) | adds a manual period |
| left-click inside a red period (marking on) | removes it |
| **Clear Artifacts** | removes all manual periods of the dataset |

Manual periods are saved to the dataset's manifest as soon as they change. They are recording-relative seconds and survive rescans and restarts. The line under the buttons counts the detected and manual periods.

> The hint under the controls says red regions are blanked "when the .bin is written". In the pipeline, manual periods apply to the **Sorting** step (silenced in the SpikeInterface recording, or zeroed in the `.bin` the native engine writes) and the **Spikes** step (detections dropped).

## Notes

- With decimation active, the samples at the end of each chunk that do not fill a whole bin are dropped. Displayed time can therefore lag true time by up to (factor − 1) samples per chunk. Zoom into a short window for exact timing.
- The tab uses `xregion`, which needs MATLAB R2023a or later.
- The plotting component is `MultiChannelViewer` from [`vendor/plotting`](https://github.com/dstolz/ephys_analysis/tree/main/vendor/plotting/%40MultiChannelViewer).
