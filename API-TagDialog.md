`TagDialog` is the small modal window that edits tags: the tags of one dataset, or tags added to (or removed from) several datasets at once. The pipeline app opens it from the Project tab's **Tags...** button, the Dataset menu and the **Choose...** button of **Tag new datasets**, and the dataset browser from its table ([Editing tags](Dataset-Browser#editing-tags)). When tags are added to several datasets, a tag they all have already is not offered, and one only some have shows how many. Every rule (what a tag is, the limit per dataset, how sets combine) is [`TagSet`](API-TagSet)'s, and the window only holds the pending edit, so nothing reaches the datasets until **OK**. It does not block: the caller applies the result in `OnDone`, which gets `[]` when the window is canceled, closed or changes nothing, else the new set of each dataset (`R.sets`) and which ones were applied (`R.applied`). `TagDialog.describe(R, labels)` words what an OK did, as the apps' status lines show it ("Tagged 3 datasets: added pilot."). A script rarely needs the window, since `ds.Tags`, `TagSet` and [`writeManifestTags`](API-Functions#writemanifesttags) do the same without one. See the [Project tab](Project-Tab#dataset-tags).

```matlab
dlg = TagDialog({d.Tags}, TagSet.vocabulary({P.Datasets.Tags}), ...
    Labels=d.Name, Parent=app.Fig, OnDone=@(r) apply(r));   % d: a dataset, P: its project
```

**Source:** [`pipeline/TagDialog.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/TagDialog.m)

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [pipeline/TagDialog.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/TagDialog.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Public methods](#public-methods)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [TagDialog.TagDialog](#tagdialogtagdialog)
  - [TagDialog.addTyped](#tagdialogaddtyped)
  - [TagDialog.cancel](#tagdialogcancel)
  - [TagDialog.clearAll](#tagdialogclearall)
  - [TagDialog.delete](#tagdialogdelete)
  - [TagDialog.describe](#tagdialogdescribe)
  - [TagDialog.ok](#tagdialogok)
  - [TagDialog.pick](#tagdialogpick)
  - [TagDialog.removeCurrent](#tagdialogremovecurrent)
  - [TagDialog.setMode](#tagdialogsetmode)
  - [TagDialog.setPolicy](#tagdialogsetpolicy)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Fig` |  | SetAccess=private | the uifigure |
| `Ctl` | = `struct()` | SetAccess=private | the controls |
| `Pending` | = `{}` | SetAccess=private | single: the new set; bulk Add: the tags to add; bulk Remove: the tags to remove |
| `Mode` | `(1,1) string` = `"set"` | SetAccess=private | "set" (single mode), "add" or "remove" (bulk mode) |
| `Policy` | `(1,1) string` = `"all"` | SetAccess=private | bulk Add over the limit: "all" cancels the edit, "skip" leaves the target out |
| `OnDone` | = `[]` |  | called once as OnDone(result) when the window closes |
| `ErrorText` |  | Dependent | the inline message ("" when none), lines joined by newline |
| `OKText` |  | Dependent | the OK button's text ("OK", or "Apply to N" awaiting a skip confirmation) |
| `Sets` | = `{}` | Access=private | 1 x M cell, the targets' sets as given |
| `Labels` | `(1,:) string` | Access=private | 1 x M names of the targets |
| `Vocabulary` | = `{}` | Access=private | tags offered besides the targets' own |
| `Noun` | `(1,1) string` = `"dataset"` | Access=private |  |
| `Armed` | `(1,1) logical` = `false` | Access=private | a skip list is shown and the next OK applies |
| `Done` | `(1,1) logical` = `false` | Access=private | OnDone has been called |
| `ErrorColor` | = `[0.75 0.1 0.1]` | Constant, Access=private |  |
| `NoticeColor` | = `[0.7 0.35 0]` | Constant, Access=private |  |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = TagDialog(sets, vocabulary, opts)`](#tagdialogtagdialog) | Edit the tags of one target, or add / remove tags on several at once. |

#### Public methods

| Method | Description |
| --- | --- |
| [`addTyped(obj, text)`](#tagdialogaddtyped) | Add the tags typed as TEXT, separated by commas. |
| [`cancel(obj)`](#tagdialogcancel) | Close without a change: OnDone([]). |
| [`clearAll(obj)`](#tagdialogclearall) | Single: remove every tag. Bulk Add: add nothing. Bulk Remove: remove every tag. |
| [`delete(obj)`](#tagdialogdelete) |  |
| [`ok(obj)`](#tagdialogok) | Apply: check the pending edit, then OnDone(result) and close (see the class help). |
| [`pick(obj, tags)`](#tagdialogpick) | Move TAGS (Available entries) into the pending list. |
| [`removeCurrent(obj, tags)`](#tagdialogremovecurrent) | Take TAGS out of the pending list. |
| [`setMode(obj, mode)`](#tagdialogsetmode) | Bulk mode only: "add" or "remove"; the pending list starts empty. |
| [`setPolicy(obj, policy)`](#tagdialogsetpolicy) | "all" (cancel the whole edit) or "skip" (leave out what would go over the limit). |

#### Static methods

| Method | Description |
| --- | --- |
| [`[text, detail] = describe(r, labels, noun)`](#tagdialogdescribe) | What an OK did, for a status line: [TEXT, DETAIL] = TagDialog.describe(R, LABELS, NOUN). |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `added = addTags(obj, tags)` | private | Put TAGS into the pending list, or say why not (the list is then unchanged). |
| `build(obj, parent, visible)` | private |  |
| `checkPolicy(policy)` | private, Static |  |
| `disarm(obj)` | private | Withdraw a shown skip confirmation: any change needs a fresh OK. |
| `finish(obj, r)` | private | Call OnDone(R) once, then close the window. |
| `refresh(obj)` | private | The lists, their labels and the bulk summary from the pending edit. |
| `showMessage(obj, lines, color)` | private | The inline message (LINES [] clears it), red unless COLOR says otherwise. |

#### Method details

##### TagDialog.TagDialog

```matlab
obj = TagDialog(sets, vocabulary, opts)
```

Edit the tags of one target, or add / remove tags on several at once.

Source: [pipeline/TagDialog.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/TagDialog.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sets` | `cell` | *(required)* |  |
| `vocabulary` |  | `{}` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Labels` | `string` | `strings(1, 0)` |  |
| `OnDone` |  | `[]` |  |
| `Parent` |  | `[]` |  |
| `Visible` | `(1,1) logical` | `true` |  |
| `Policy` | `(1,1) string` | `"all"` |  |
| `Noun` | `(1,1) string` | `"dataset"` |  |

<details><summary>Help text</summary>

```text
  A small modal window over a set of targets (datasets, later units
  or signals). With one target it edits that target's tag set; with
  two or more it adds tags to all of them or removes tags from all of
  them. Every rule (what a tag is, the limit of TagSet.MaxTags per
  target, how sets are combined) is TagSet's; the window only holds
  the pending edit, and nothing reaches the targets until OK.

    dlg = TagDialog({d.Tags}, TagSet.vocabulary({P.Datasets.Tags}), ...
        Labels=d.Name, Parent=app.Fig, OnDone=@(r) apply(r));

  SETS is a cell array of the targets' current tag sets: one entry
  opens single mode, two or more bulk mode. VOCABULARY is the tags
  offered in the Available list (the tags in use elsewhere); the
  targets' own tags are offered too. Options:
    Labels   string array naming the targets, one per set, for the
             title and the messages (default "dataset 1", ...)
    OnDone   called once as OnDone(R) when the window closes
    Parent   the uifigure to center on ([] = none)
    Visible  false builds the window hidden (tests)
    Policy   the bulk policy to start with: "all" (default) cancels
             the whole edit when a target would go over the limit,
             "skip" leaves those targets out after one confirmation
             (pass back the Policy last chosen to remember it)
    Noun     what a target is, for the texts (default "dataset")

  The window is modal but does not block (no uiwait): the caller
  applies the result in OnDone. R is [] when the window is canceled,
  closed, or OK changes no target; otherwise a struct:
    mode     "set" (single mode), "add" or "remove" (bulk mode)
    policy   the bulk policy in force ("all" | "skip"), also in single mode
    tags     single mode: the new set; bulk: the tags added or removed
    sets     1 x M cell, the new set of each target (in SETS order)
    applied  1 x M logical: false for a target left out by "skip"
    why      1 x M string: "" where applied, else why it was left
             out ("14 tags, 2 over the limit of 12")
  so the caller always stores R.sets{k} where R.applied(k).

  OK in bulk Add mode when a target would exceed the limit: policy
  "all" keeps the window open and names each such target ("Cannot
  add 2 tags: rec3 would have 14 tags, 2 over the limit of 12");
  policy "skip" first lists the targets it will leave out and
  relabels OK to "Apply to N", and a second OK applies. Any change
  (a tag, the mode, the policy) withdraws that confirmation.

  Properties (read-only): Fig, Ctl (the controls), Pending, Mode,
  Policy, ErrorText, OKText. Methods, the same paths as the
  controls: pick, addTyped, removeCurrent, clearAll, setMode,
  setPolicy, ok, cancel. Opened by EphysPipelineApp (onEditTags).

  See also TagSet, EphysDataset.

Constructor:
  The window over the tag sets SETS (a cell, one per target).
    dlg = TagDialog(SETS, VOCABULARY, Labels=, OnDone=, Parent=, Visible=, Policy=, Noun=)
```

</details>

##### TagDialog.addTyped

```matlab
addTyped(obj, text)
```

Add the tags typed as TEXT, separated by commas.

<details><summary>Help text</summary>

```text
  An entry that is no valid tag is named in the inline message
  and nothing is added. Clears the New tag field on success.
```

</details>

##### TagDialog.cancel

```matlab
cancel(obj)
```

Close without a change: OnDone([]).

##### TagDialog.clearAll

```matlab
clearAll(obj)
```

Single: remove every tag. Bulk Add: add nothing. Bulk Remove: remove every tag.

##### TagDialog.delete

```matlab
delete(obj)
```

##### TagDialog.describe

```matlab
[text, detail] = describe(r, labels, noun)
```

What an OK did, for a status line: [TEXT, DETAIL] = TagDialog.describe(R, LABELS, NOUN).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `r` | `(1,1) struct` | *(required)* |  |
| `labels` | `(1,:) string` | *(required)* |  |
| `noun` | `(1,1) string` | `"dataset"` |  |

<details><summary>Help text</summary>

```text
  R is the dialog's result (OnDone's, not []), LABELS the
  targets' names in SETS order, NOUN what a target is
  (default "dataset"). TEXT is "Tagged recA: draft, pilot.",
  "recA has no tags now.", "Removed pilot from 3 datasets.",
  "Tagged 3 datasets: added pilot." or, when policy "skip"
  left targets out, "Added pilot to 2 of 3 datasets; skipped
  1 over the tag limit."; DETAIL is "" but then: "remove tags
  from recB (13 tags, 1 over the limit of 12), then add
  again." The apps' status lines (EphysPipelineApp,
  DatasetBrowser) show these.
```

</details>

##### TagDialog.ok

```matlab
ok(obj)
```

Apply: check the pending edit, then OnDone(result) and close (see the class help).

##### TagDialog.pick

```matlab
pick(obj, tags)
```

Move TAGS (Available entries) into the pending list.

##### TagDialog.removeCurrent

```matlab
removeCurrent(obj, tags)
```

Take TAGS out of the pending list.

##### TagDialog.setMode

```matlab
setMode(obj, mode)
```

Bulk mode only: "add" or "remove"; the pending list starts empty.

##### TagDialog.setPolicy

```matlab
setPolicy(obj, policy)
```

"all" (cancel the whole edit) or "skip" (leave out what would go over the limit).
