<!-- Generated from documentation/EphysFigGenApp.md ("## From the command line") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

# From the command line

Every open app has a console, `app.Plots` (a `PlotConsole`), that changes its
figures from the command window or a script. It does what the Figures tab's
editor and the right-click [aesthetics editor](Analysis-Scripting#plot-aesthetics)
do, by typing: each change goes into the app's config as one step of
[Undo](Analysis-App#undo-and-redo), the preview follows, and **Save**, runs, reports and
generated scripts take it like any other edit.

<!-- toc -->
**Contents**

- [Start here](#start-here)
- [The objects](#the-objects)
- [Changing a look](#changing-a-look)
- [Changing a setting](#changing-a-setting)
- [At once, or together](#at-once-or-together)
- [What the app shows after a change](#what-the-app-shows-after-a-change)

<!-- /toc -->

## Start here

With the app open, type these lines in the command window, one at a time.
They are written for a *Raster over PSTH* figure that is first in the app's
list (its panels are `raster_1` and `psth_1`). For another figure, use the
ids and the parts that `p` and `f` list.

```matlab
app = EphysFigGenApp.current();     % the app open now (or keep the handle: app = EphysFigGenApp("D:\EPHYS"))
p = app.Plots;
p                                   % typed alone: the figures, their panels, how many looks each has
f = p.Figure(1);                    % the first figure in that list (or by its id: p.Figure("unit_card"))
f.show();                           % show it on the Figures tab and draw its preview
f                                   % typed alone: its panels and the parts drawn in it
pn = f.Panel("psth_1");             % one panel, by its id (or by its number: f.Panel(2))

pn.rateFill.FaceColor = "red";      % one color: the fill of this PSTH's bars
f.xlabel.FontSize = 11;             % one font size, in every panel: the x labels
pn.rateFill.FaceColor = [];         % forget the color: drawn as the design has it again
```

Each change is one step of the app's undo history, so **Edit → Undo** takes it
back. To make several changes as one step, keep them first:

```matlab
p.Immediate = false;                % from here on, a change is kept, not made
pn.axes.Box = "off";
f.ylabel.FontSize = 11;
p.Pending                           % the two changes kept
p.apply();                          % make them together: one undo step, one redraw
p.Immediate = true;                 % again, each change is made as it is typed
```

`EphysFigGenApp.current()` finds the app by its window, so an app opened
without keeping its handle (from the pipeline app, or `EphysFigGenApp` typed
alone) can be reached; it is empty when no app is open. The sections below
say what each object holds and what can be set.

## The objects

The figures are a tree of objects, as MATLAB's own graphics are. Each one,
typed alone, says what it holds and what can follow it.

| Object | Reached by | Holds |
| --- | --- | --- |
| the console | `app.Plots` | the figures; `Immediate`, `Pending`, `apply()`, `discard()` |
| a figure | `p.Figure("unit_card")`, `p.Figure(2)` (its place in the list), `p.Figure()` (the one shown) | its panels, its parts in every panel, its looks and settings |
| a panel | `f.Panel("psth_1")`, `f.Panel(2)` | the parts drawn in it, its looks and settings |
| a part | `pn.rateFill`, `pn.Part("rateFill")`; one group of it: `pn.rateFill("Go")` | its properties |

A *part* is what the aesthetics editor calls a component: everything a figure
draws with one role. `rate` is the PSTH's line, or the outline of its bars
when they are not filled, `rateFill` the fill of its bars (a new PSTH is
filled bars, so it draws `rateFill`), `sem` its error band, `rasterTicks`
the raster's ticks, `axes` a panel's axes (a raster's are `rasterAxes`),
`xlabel` and `ylabel` its labels,
`tileTitle` its title, `legend` the legend, `plotTitle` the figure's title;
`PlotAesthetics.roles()` lists every role with its name for people, and
`f.Parts` the ones a figure draws. A part
named on a panel is that panel's alone; named on the figure, `f.xlabel`, it is
that part in every panel (and the figure's own parts, such as `plotTitle`).
The *group* is a trial group's label, a tuning series, a channel: what the
legend names.

```matlab
f  = p.Figure("unit_card");
pn = f.Panel("psth_1");
f.Parts            % what the preview draws: a table Panel, Part, Group, Type, Label
pn.rateFill        % the fill of the PSTH's bars: each property, what it takes, as drawn, as remembered
pn.rateFill.Groups % the groups of it drawn
f.Looks            % the looks remembered with the figure
```

`Parts` and a part's drawn values are read from the app's preview of the
figure, so they are blank until the figure has been previewed
(`f.show()` shows the figure on the Figures tab and draws it). A part can be
named and set without a preview: the name must be a role, and the look shows
when the figure draws that part.

## Changing a look

Assign a property of a part. A color is a name, `"#1f77b4"` or `[r g b]`; a
choice is its word or its symbol (`"dashed"` or `"--"`); on / off is `true` /
`false` or `"on"` / `"off"`. Names are matched whatever the case.

```matlab
pn.rateFill.FaceColor = "red";                      % the fill of this panel's PSTH bars
pn.rateFill("Go").FaceAlpha = 0.4;                  % of the trial group "Go" only
pn.rate.LineWidth = 2;                              % the PSTH's line, when it is drawn as one
f.Panel("raster_1").rasterAxes.Box = "off";         % a raster's axes
f.xlabel.FontSize = 11;                             % every panel's x label
f.legend.FontSize = 8;
pn.sem.set(FaceAlpha=0.2, EdgeColor="none");        % several, as one change (the error band)
p.Figure("unit_card").Panel("psth_1").rateFill.FaceColor   % read one: as remembered, else as drawn
```

A property set this way is remembered with the figure as a look, exactly as
the aesthetics editor's **Remember for future figures → This figure** keeps
it: a rule in the figure's `aesthetics`
([Figure fields](Analysis-Configs#figure-layout-and-observe-fields)), naming the panel when
the part was reached through one. It is saved with the config, drawn by
runs, reports and generated scripts, listed in the editor's **Remembered**
tab, and counted in the Look section's *remembered look(s)* line.

- A later, wider change replaces an earlier, narrower one: the x label of
  every panel, set after one panel's, replaces that panel's too. A panel's
  own, set after the figure's, wins in that panel alone.
- A value is checked as it is typed: a number outside the range the editor's
  control allows, an unknown choice or text that is no color is an error
  (`PlotAesthetics:BadValue`) and changes nothing. So is a property the
  part's objects do not have (`PlotConsole:NoProperty`: a line has no font).
- A part the preview does not draw is set all the same, with the warning
  `PlotConsole:NotDrawn`: the look shows nothing until the figure draws that
  part. `f.Parts` lists what is drawn. The two that come up first: a PSTH
  drawn as filled bars has no `rate` (its bars are `rateFill`), and a raster
  has no `axes` (its axes are `rasterAxes`; the warning says so).
- `pn.rateFill.FaceColor = []` forgets that look (the part is drawn as the
  [design](Analysis-Scripting#plot-designs) has it again); `pn.rateFill.forget()`
  every look of that part, `pn.forget()` the panel's, `f.forget()` the
  figure's, as the editor's **Forget**.

## Changing a setting

`Settings` is a figure's or a panel's settings as the
[config](Analysis-Configs#figures) holds them, under the config's
names. Read it as a struct; set one value at a time.

```matlab
f.Settings.title = "Unit {unit}";
f.Settings.style.FontSize = 9;
pn.Settings.yLabel = "Rate (sp/s)";
pn.Settings.options.histStyle = "line";
pn.Settings.options.yLimMode = "fixed";
pn.Settings.options.yLim = [0 50];
pn.Settings.rect(3) = 0.9;                % a piece of a setting: the panel's width
```

A name that is no setting is an error (`PlotConsole:NoSetting`), and so is a
value the config refuses: one of the wrong kind
(`EphysAnalysisConfig:BadValue`), or one its validation calls an error
(`PlotConsole:Invalid`, with the message **Validate** would show); a new
warning of the validation is passed on as the warning `PlotConsole:Check`.
A figure's id, its panels and its looks, and a panel's id and type, are not
set through `Settings`: looks through the parts, the rest on the Figures tab.

## At once, or together

One switch chooses when a change reaches the app.

| `p.Immediate` | A change |
| --- | --- |
| `true` (the default) | is made as it is typed: one undo step, and the preview follows |
| `false` | is kept: nothing changes in the app until `p.apply()` |

```matlab
p.Immediate = false;
pn.rateFill.FaceColor = "black";
pn.axes.Box = "off";
f.Settings.style.FontSize = 8;
p.Pending          % the changes kept: a table Figure, Panel, Change
p.apply();         % all of them: one undo step ("Command line: 3 changes"), one redraw
p.Immediate = true;
```

`p.discard()` drops the changes kept instead. Turning `Immediate` on again
makes them. While changes are kept, what is read (a property, `Settings`,
`Looks`) is the figure as it will be with them. They are made on the config
as it is when `apply()` is called, so an edit made in the window meanwhile is
kept; a change whose figure or panel was removed meanwhile is left out with
the warning `PlotConsole:Skipped`.

## What the app shows after a change

- A look alone: the figure shown is drawn again at once from the result its
  preview holds, with nothing computed, whatever **Auto** says, when that
  preview was current; a preview that was out of date follows **Auto** as
  after an edit in the editor.
- A setting: the editor shows it, and the preview follows **Auto** (drawn
  again, or marked *Out of date*); `f.show()` draws it.
- A figure that is not shown is changed all the same; its kept preview is
  marked out of date in the figure tree.
- The Edit menu names the step (**Undo Command line: psth_1.rateFill.FaceColor =
  #FF0000**), and the title shows unsaved changes until **Save**.

```matlab
f2 = p.Figure(2);                   % a figure that is not the one shown
f2.Settings.style.FontSize = 9;     % changed all the same
f2.show();                          % show it on the Figures tab and draw it
f2.Id                               % its id now: f2 looks its figure up each time
```

An object kept in a variable holds no figure, only where it is (the figure's
and the panel's id, the part's role and group), and looks it up each time. So
it follows the app: an edit in the window, an Undo, a figure whose automatic
id followed an edit. Once its figure or panel is removed, using it is the
error `PlotConsole:Gone`. With the app's window closed, every use is
`PlotConsole:Closed`.
