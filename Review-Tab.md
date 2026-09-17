The **Review** tab summarizes a Kilosort4 / phy sorted-output folder: how many units per shank and label, their spike counts, rates, positions and waveforms. You can also add a note to each unit. It reads the output as saved and changes nothing but the notes.

![Review tab with a unit selected](images/app-review-tab.png)

## Choosing what to review

| Control | Effect |
| --- | --- |
| **Dataset** | the active dataset. Its associated sorted output ([Sorting tab](Sorting-Tab#sorted-output)) loads when the tab opens and whenever the active dataset changes while the tab is open. A dataset without sorted output clears the tab |
| **Kilosort4 results folder** + **Browse...** | review any folder instead. A results folder (with `params.py`), a dataset folder or a `kilosort4` folder all work: the tab looks in `kilosort4/si/sorter_output`, `si/sorter_output`, `sorter_output` and `kilosort4` |
| **Load** | reload the folder in the field |
| **Open folder in explorer**, **Open in phy** | open the folder, or open it in phy for curation |

The tab shows **every** cluster, `noise` included. Labels come from phy's `cluster_group.tsv` when it exists (curated), otherwise from Kilosort4's `cluster_KSLabel.tsv`.

## Summary

The **Summary** box lists:

- the dataset key and the label form its units get (e.g. `<class><id>_SUBJ-ID-1255_260908T1039`);
- the sample rate, duration, channel and shank counts;
- unit counts by label, the total spike count and the mean rate;
- units per shank.

## Units table

| Column | Meaning |
| --- | --- |
| **Unit** | cluster id |
| **Group** | the label: `good`, `mua`, `noise`, `unsorted` or a custom phy label |
| **Shank** | shank of the unit's peak channel |
| **Ch** | the peak channel's name, e.g. `A-012` (or its recording channel number) |
| **X(um)**, **Y(um)** | template centre on the probe: site positions weighted by the template's peak-to-peak amplitude, over the channels near the peak |
| **#Spk**, **FR(Hz)** | spike count, and firing rate = count ÷ time of the unit's **last spike** (not the recording duration) |
| **Amp** | Kilosort4 amplitude |
| **Cont%** | Kilosort4 contamination estimate |
| **Notes** | your note for the unit (editable) |

- **Click a row** to focus the plots on that unit. The plot titles then show its label. **Show all units** returns to all units.
- **Click a header** to sort. The table scrolls sideways for **Notes**.

![The Notes column](images/app-review-notes.png)

**Notes.** Type in a **Notes** cell to save the note at once to `cluster_notes.tsv` next to the sorted output. That is the file phy uses for a custom cluster label named `notes`, so notes typed in phy show here and vice versa. The Spikes and Export steps carry notes with the units. A note that cannot be saved is put back, with an alert.

## Plots

| Plot | Shows |
| --- | --- |
| **Units per shank** | stacked bars by label |
| **Waveforms** | all units' peak-channel templates. For a selected unit: the template on its top 8 channels, peak channel in red |
| **Amplitudes over time** | spike amplitudes (at most 30,000 points) |
| **Firing rate per unit** | bars coloured by shank; the selected unit outlined |

Waveforms are Kilosort4 **templates**, unwhitened when possible and scaled by the median amplitude. They are not averages of raw spikes.

## Unit labels

Every sorted unit read through a dataset carries a label that names the recording as well as the cluster, so a unit taken out of its file still leads back to its recording:

```text
su042_1255_260908T1039
|  |   |    `------- recording start, to the minute (yyMMdd T HHmm)
|  |   `------------ subject
|  `---------------- cluster id, at least 3 digits
`------------------- class: su (phy "good") | mua | noise | uns (unsorted) | other
```

The subject and start come from the dataset name through the **Name pattern** ([Project tab](Project-Tab#name-pattern-and-token-columns)). With the default pattern, `SUBJ-ID-1255_260908_103949` gives subject `SUBJ-ID-1255`. With `SUBJ-ID-{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}` it gives `1255`, and the label above.

- A dataset whose name does not match the pattern cannot label its units. The Spikes and Export steps refuse to write its units (plan status `error: unit identity`).
- Two recordings of one subject that start in the same minute would share labels. The plan marks them `error: unit label collision`.
- A folder you browse to that does not belong to the active dataset, or a dataset whose name does not match the pattern, gets short labels (`su042`) on this tab.

To gather units across recordings into one table, see [Loading outputs](Loading-Outputs#all-units-in-one-table).
