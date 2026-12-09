`TrialDataExport` puts the values of a figure's trial panels (`trialDist`, `trialHist` and `trialScatter`: one number per trial, such as the delay from the stimulus to the response) in one table, a row per value, for a spreadsheet or a script. In the analysis app, a right-click on a drawn trial panel offers **Copy data table** and **Export data (CSV)...**; a script calls the same methods on a computed figure `F` (`EphysAnalysisRunner.computeFigure`, or a session figure's results). It is a static class: nothing to construct.

Source: [analysis/TrialDataExport.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/TrialDataExport.m). A worked example is on [Analysis scripting](Analysis-Scripting#a-trial-figure-from-a-script), and the columns on [The data table](Analysis-Configs#the-data-table).

```matlab
F = runner.computeFigure(runner.source(1), cfg.figureFor("leave_delay"));
T = TrialDataExport.valuesTable(F);             % every trial panel of F; (F, k): panel k, by index or id
TrialDataExport.export(F, [], "delays.csv");    % written with writetable; "" opens a save dialog
TrialDataExport.copy(F);                        % tab-separated, the header first, on the clipboard
T = TrialDataExport.resultsTable(res);          % a session figure's results (res(i).F), an observation column first
```

Each row says which figure, panel, layer, dataset, session, trial, trial group, category and series the value belongs to, with the measure's label, the A and B event times, the trial parameters the panel groups by, and a `var_<name>` column for each of the dataset's [variables](Analysis-Scripting#dataset-variables). `TrialDataExport:NoPanel` is raised for a panel the figure lacks, and `TrialDataExport:NotTrialPanel` for one that is no trial panel.

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [analysis/TrialDataExport.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/TrialDataExport.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [TrialDataExport.TrialDataExport](#trialdataexporttrialdataexport)
  - [TrialDataExport.attach](#trialdataexportattach)
  - [TrialDataExport.copy](#trialdataexportcopy)
  - [TrialDataExport.export](#trialdataexportexport)
  - [TrialDataExport.resultsTable](#trialdataexportresultstable)
  - [TrialDataExport.tableText](#trialdataexporttabletext)
  - [TrialDataExport.valuesTable](#trialdataexportvaluestable)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `MenuTag` | = `"TrialDataExportMenu"` | Constant | the items' Tag, and the appdata of a menu that has them |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = TrialDataExport()`](#trialdataexporttrialdataexport) | The per-trial values of a figure's trial panels as one table: copied to the clipboard, saved as CSV, or offered on the panels' right-click menus. *(no explicit constructor)* |

#### Static methods

| Method | Description |
| --- | --- |
| [`n = attach(F, h)`](#trialdataexportattach) | "Copy data table" and "Export data (CSV)..." on the right-click menus of each trial panel renderFigure drew (H: its output). |
| [`txt = copy(F, k)`](#trialdataexportcopy) | The values of the trial panels K of F (all when omitted) on the clipboard as tab-separated text (tableText), to paste into a spreadsheet. |
| [`file = export(F, k, file)`](#trialdataexportexport) | The values of the trial panels K of F written to FILE as CSV (writetable; ".csv" added without an extension). |
| [`T = resultsTable(results)`](#trialdataexportresultstable) | valuesTable of every computed figure in RESULTS (a run's struct array with a field F), an observation column first. |
| [`txt = tableText(T)`](#trialdataexporttabletext) | Table T as tab-separated text: the column names, then a line per row; NaN and missing as empty cells. |
| [`T = valuesTable(F, k)`](#trialdataexportvaluestable) | One table of every value of the trial panels K of F (all of them when K is omitted or []). |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `menuItems(cm, F)` | Hidden, Static | "Copy data table" and "Export data (CSV)..." in the right-click menu CM, for the one trial panel F holds. |
| `onMenu(cm, F, what)` | Hidden, Static | A menu item's action: the values copied, or exported through a save dialog; a failure said over the figure. |

#### Method details

##### TrialDataExport.TrialDataExport

```matlab
obj = TrialDataExport()
```

The per-trial values of a figure's trial panels as one table: copied to the clipboard, saved as CSV, or offered on the panels' right-click menus.

Source: [analysis/TrialDataExport.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/TrialDataExport.m)

<details><summary>Help text</summary>

```text
  A trial panel (trialDist, trialHist, trialScatter) computes one value
  per trial for each of its layers (computeTrialPanel: R.values); this
  class puts them in one table that a spreadsheet or a script reads.

    T = TrialDataExport.valuesTable(F)           every trial panel of the computed figure F
    T = TrialDataExport.valuesTable(F, K)        panel K: its index or id (several: a list)
    T = TrialDataExport.resultsTable(RESULTS)   every figure of a run's results (a session figure's data file), observation first
    txt = TrialDataExport.tableText(T)           T as tab-separated text, the header first
    txt = TrialDataExport.copy(F, K)             that text on the clipboard (K optional)
    file = TrialDataExport.export(F, K, FILE)    T written as CSV (writetable); FILE "" = a save dialog
    n = TrialDataExport.attach(F, H)             the right-click items on the trial panels renderFigure drew

  F: EphysAnalysisRunner.computeFigure's result (a session figure's
  too: figureSessionCompute). T has one row per value, a layer's rows
  after another's, a panel's after another's, with the columns
    figure       F.id
    panel        the panel's id
    layer        the layer's name (by default its measure's label)
    measure      the measure's label with its unit ("Stim onset ->
                 Platform offset (ms)"; a scatter's y)
    dataset      the dataset the value comes from
    session, sessionKey  its session (1, and the dataset's key, in a
                 dataset's figure; a session figure's merged rows say
                 which)
    trial        the row of the dataset's trials table
    group, groupLabel  the trial group (the selection's: 0 / "" none)
    category, categoryLabel  its category (a distribution's x; the
                 others have one, "all")
    series, seriesLabel  its series (the colors)
    value        the measure's value, in its unit
    x            a scatter's x measure's value (NaN elsewhere)
    tA, tB       the A and B events' times, s (NaN where the measure
                 has none)
  then the trial parameters the values carry (the selection's groupBy,
  a category or series parameter), panels lacking one left missing,
  and last the dataset variables: a column var_<name> (var_probeDepth)
  per variable, each value its dataset's (F.variables; a session
  figure's, its sessions' var_ columns), a number column when the
  value is a number, else a string column; missing where a dataset
  lacks the variable.
  Errors: TrialDataExport:NoPanel (K names no panel of F),
  TrialDataExport:NotTrialPanel (K is not a trial panel).

  attach(F, H) (renderFigure calls it in a visible, editable figure,
  after FigureDataTips.attach; H is renderFigure's output) adds "Copy
  data table" and "Export data (CSV)..." to the right-click menus
  (PlotAesthetics' "Edit aesthetics..." menus) of each trial panel's
  axes, its further axes (a scatter's marginal strips) and every part
  drawn in them, after "Edit aesthetics..." (PlotAesthetics.
  addMenuItem: made when a menu first opens). Each item reads that
  panel's values; the save dialog starts in the current folder with the
  name "<figure>_<panel>_trials.csv". A menu given them before (a part
  renderFigure kept: Reuse) is left as it is. N: the menus given them.

  See also computeTrialPanel, trialMeasure, renderFigure, FigureDataTips, writetable.
```

</details>

##### TrialDataExport.attach

```matlab
n = attach(F, h)
```

"Copy data table" and "Export data (CSV)..." on the right-click menus of each trial panel renderFigure drew (H: its output).

##### TrialDataExport.copy

```matlab
txt = copy(F, k)
```

The values of the trial panels K of F (all when omitted) on the clipboard as tab-separated text (tableText), to paste into a spreadsheet.

##### TrialDataExport.export

```matlab
file = export(F, k, file)
```

The values of the trial panels K of F written to FILE as CSV (writetable; ".csv" added without an extension).

<details><summary>Help text</summary>

```text
  FILE "" (default): a save dialog (uiputfile), starting in the
  current folder with the name "<figure>_<panel>_trials.csv";
  canceled, FILE is "" and nothing is written.
```

</details>

##### TrialDataExport.resultsTable

```matlab
T = resultsTable(results)
```

valuesTable of every computed figure in RESULTS (a run's struct array with a field F), an observation column first.

<details><summary>Help text</summary>

```text
  T = TrialDataExport.resultsTable(RESULTS): RESULTS(i).F is a computed figure
  (EphysAnalysisRunner.runSessionFigure's results: the merged figure of each
  observation); T is its valuesTable with a leading column observation
  (RESULTS(i).observation, else i), the figures' rows one after another. A
  figure with no trial panel adds no row.
```

</details>

##### TrialDataExport.tableText

```matlab
txt = tableText(T)
```

Table T as tab-separated text: the column names, then a line per row; NaN and missing as empty cells.

##### TrialDataExport.valuesTable

```matlab
T = valuesTable(F, k)
```

One table of every value of the trial panels K of F (all of them when K is omitted or []).
