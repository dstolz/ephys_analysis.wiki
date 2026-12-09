`TagSet` holds every rule about dataset tags. A tag is a short lowercase label (`pilot`, `2-shank`) that sorts datasets into groups, filters the datasets tables of the pipeline app, the analysis app and the dataset browser, and is carried into the outputs; a set holds at most 12. It is a static class that works on cell rows of tags and knows nothing of what they belong to, so the apps, the tables, the filters and the outputs all go through it. `EphysDataset.Tags` runs every assignment through `TagSet.require`, and the tags are saved in the dataset's manifest. [`writeManifestTags`](API-Functions#writemanifesttags) sets a dataset's tags in its manifest without the dataset object or its recording, `outputTags` reads them from a [`DatasetOutputs`](API-DatasetOutputs), and `LabLocator.sessions(Tags=)` finds recordings by them in the [lab database](Lab-Database). See the [Project tab](Project-Tab#dataset-tags) for the app side and [Working with datasets](Working-with-Datasets#tags) for the scripted side; [`DatasetVariables`](API-DatasetVariables) does the same for the values you record on a dataset.

```matlab
t = TagSet.fromText(' Pilot , draft', TagSet.EntryDelimiter);   % {'draft','pilot'}
t = TagSet.add(t, 'shared');                                    % {'draft','pilot','shared'}
TagSet.toText(t, TagSet.DisplayDelimiter)                       % "draft, pilot, shared"
ds.Tags = TagSet.remove(ds.Tags, 'draft');                      % a dataset's tags
keep = TagSet.matches({P.Datasets.Tags}, "pilot", "any");       % which of a project's datasets have it
writeManifestTags("S:\outputs\subjA_260101_120000", ["ofc" "cohort-3"]);   % without the dataset object
```

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [pipeline/TagSet.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/TagSet.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Static methods](#static-methods)
- [Method details](#method-details)
  - [TagSet.TagSet](#tagsettagset)
  - [TagSet.add](#tagsetadd)
  - [TagSet.bulkApply](#tagsetbulkapply)
  - [TagSet.canon](#tagsetcanon)
  - [TagSet.check](#tagsetcheck)
  - [TagSet.checkCount](#tagsetcheckcount)
  - [TagSet.clear](#tagsetclear)
  - [TagSet.fromText](#tagsetfromtext)
  - [TagSet.intersect](#tagsetintersect)
  - [TagSet.matches](#tagsetmatches)
  - [TagSet.parse](#tagsetparse)
  - [TagSet.remove](#tagsetremove)
  - [TagSet.require](#tagsetrequire)
  - [TagSet.search](#tagsetsearch)
  - [TagSet.summarize](#tagsetsummarize)
  - [TagSet.toText](#tagsettotext)
  - [TagSet.union](#tagsetunion)
  - [TagSet.vocabulary](#tagsetvocabulary)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `MaxTags` | = `12` | Constant | per entity |
| `MinLength` | = `1` | Constant | characters in a tag |
| `MaxLength` | = `50` | Constant |  |
| `Allowed` | = `'^[a-z0-9._-]+$'` | Constant | checked after lowercasing: letters, digits, hyphen, underscore, period |
| `DisplayDelimiter` | = `", "` | Constant | table cells, dialog lists, HTML / PDF report text |
| `ExportDelimiter` | = `";"` | Constant | tabular exports (CSV, tables): commas would break CSV |
| `EntryDelimiter` | = `","` | Constant | what the user types in the dialog's field and the filter box |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = TagSet()`](#tagsettagset) | Every rule about tags: what a tag is, how a set of them is kept, edited and matched. *(no explicit constructor)* |

#### Static methods

| Method | Description |
| --- | --- |
| [`tags = add(tags, more)`](#tagsetadd) | A set with more tags in it: TAGS = TagSet.add(TAGS, MORE). |
| [`[newSets, ok, why] = bulkApply(sets, mode, tags, policy)`](#tagsetbulkapply) | Add or remove tags on several sets: [NEWSETS, OK, WHY] = TagSet.bulkApply(SETS, MODE, TAGS, POLICY). |
| [`t = canon(in)`](#tagsetcanon) | Text as a tag row, trimmed and lowercased: T = TagSet.canon(IN). |
| [`[ok, why] = check(tag)`](#tagsetcheck) | Whether one tag follows the rules: [OK, WHY] = TagSet.check(TAG). |
| [`[ok, why] = checkCount(tags)`](#tagsetcheckcount) | Whether a set is within MaxTags: [OK, WHY] = TagSet.checkCount(TAGS). |
| [`tags = clear()`](#tagsetclear) | The empty set, {}. |
| [`[tags, bad, why] = fromText(s, delim)`](#tagsetfromtext) | The tags typed or exported as text: [TAGS, BAD, WHY] = TagSet.fromText(S, DELIM). |
| [`i = intersect(a, b)`](#tagsetintersect) | The tags that A and B share: I = TagSet.intersect(A, B). |
| [`tf = matches(sets, selected, mode)`](#tagsetmatches) | Which sets pass a tag filter: TF = TagSet.matches(SETS, SELECTED, MODE). |
| [`[tags, bad, why] = parse(in)`](#tagsetparse) | The valid tags of some text, and what was rejected: [TAGS, BAD, WHY] = TagSet.parse(IN). |
| [`tags = remove(tags, fewer)`](#tagsetremove) | A set without some tags: TAGS = TagSet.remove(TAGS, FEWER). |
| [`tags = require(in)`](#tagsetrequire) | A valid, limited tag set from some text, or an error: TAGS = TagSet.require(IN). |
| [`tf = search(sets, text)`](#tagsetsearch) | Which sets have a tag containing some text: TF = TagSet.search(SETS, TEXT). |
| [`[common, some, counts] = summarize(sets)`](#tagsetsummarize) | What a group of sets share: [COMMON, SOME, COUNTS] = TagSet.summarize(SETS). |
| [`s = toText(tags, delim)`](#tagsettotext) | A set as one string: S = TagSet.toText(TAGS, DELIM). |
| [`u = union(a, b)`](#tagsetunion) | The tags of A and B together: U = TagSet.union(A, B). |
| [`v = vocabulary(sets)`](#tagsetvocabulary) | Every tag in use: V = TagSet.vocabulary(SETS). |

#### Method details

##### TagSet.TagSet

```matlab
obj = TagSet()
```

Every rule about tags: what a tag is, how a set of them is kept, edited and matched.

Source: [pipeline/TagSet.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/TagSet.m)

<details><summary>Help text</summary>

```text
  A tag is a short free-form label (draft, pilot, 2-shank, noisy.ch3)
  that the user puts on a dataset, and later on other things, to sort
  them into groups, filter on them and read them in exports. Tags are
  metadata only: no step, export or figure reads them to decide
  anything.

  A tag is 1 to 50 characters (MinLength, MaxLength) of lowercase
  letters, digits, hyphen, underscore and period (Allowed). What the
  user types is trimmed and lowercased first, so " Pilot " is the tag
  pilot. A set holds at most 12 tags (MaxTags).

  A set of tags is a cell row of character vectors, unique and sorted
  (ASCII order, so it does not depend on the order or the case of the
  entries) and {} when it holds none: {} (0x0) is the only empty set,
  never cell(1,0) and never []. jsonencode writes a set as a JSON
  array of strings ({} as []); jsondecode gives it back as an Nx1
  cell (a 1x1 cell for one tag, [] for none), which canon reads.

  TagSet holds every tag rule. The tag dialog, the tables, the filter
  and the exports call it and hold none of their own. It never sees
  what a set belongs to (a dataset, a unit, a signal): it works on
  cell arrays of tags, so any entity that can read and write its set
  can use it.

  Reading text (canon, parse, fromText) is lenient and never errors
  on the content of a tag; the editing methods that must stay valid
  (require, add, bulkApply) do error. Error ids: TagSet:Invalid (a tag
  breaks the rules), TagSet:TooMany (over MaxTags), TagSet:BadMode
  and TagSet:BadPolicy (an unknown mode or policy), TagSet:BadInput
  (something that is not text).

  Entries read from text:   TagSet.canon, check, parse, require, fromText
  Editing a set:            add, remove, clear, union, intersect, checkCount
  Several sets at once:     summarize, vocabulary, bulkApply
  Filtering and showing:    matches, search, toText

  Example:
    t = TagSet.fromText(' Pilot , draft', TagSet.EntryDelimiter);   % {'draft','pilot'}
    t = TagSet.add(t, 'shared');                                    % {'draft','pilot','shared'}
    TagSet.toText(t, TagSet.DisplayDelimiter)                       % "draft, pilot, shared"

  See also TagDialog, EphysDataset.
```

</details>

##### TagSet.add

```matlab
tags = add(tags, more)
```

A set with more tags in it: TAGS = TagSet.add(TAGS, MORE).

<details><summary>Help text</summary>

```text
  The union of the two as TagSet.require checks it: errors
  TagSet:Invalid when MORE holds a tag that breaks the rules
  and TagSet:TooMany when the result holds more than MaxTags.
  Unique and sorted; {} only when both are empty.
```

</details>

##### TagSet.bulkApply

```matlab
[newSets, ok, why] = bulkApply(sets, mode, tags, policy)
```

Add or remove tags on several sets: [NEWSETS, OK, WHY] = TagSet.bulkApply(SETS, MODE, TAGS, POLICY).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sets` |  | *(required)* |  |
| `mode` |  | *(required)* |  |
| `tags` |  | *(required)* |  |
| `policy` |  | `"all"` |  |

<details><summary>Help text</summary>

```text
  SETS is a cell array of tag sets (one per target), MODE
  "add" or "remove" (anything else errors TagSet:BadMode),
  TAGS what to add or remove (anything canon takes; for "add"
  it must be valid, else TagSet:Invalid), POLICY "all"
  (default) or "skip" (anything else errors TagSet:BadPolicy).

  Every set is checked first. OK is a logical row, one per
  set: true when the edited set fits MaxTags. WHY is a string
  row of the same size, "" where OK, else the checkCount
  message ("14 tags, 2 over the limit of 12"). Remove never
  fails (a set only shrinks): OK is all true.

  POLICY "all": when any set is not OK, NEWSETS is SETS as
  given, so there is nothing to write; otherwise every set is
  edited. POLICY "skip": the sets that are OK are edited and
  the others stay as given. NEWSETS has the size of SETS;
  each edited set is unique and sorted.
```

</details>

##### TagSet.canon

```matlab
t = canon(in)
```

Text as a tag row, trimmed and lowercased: T = TagSet.canon(IN).

<details><summary>Help text</summary>

```text
  IN is anything that holds text: a character vector (one
  tag; a character matrix gives one tag per row), a string
  scalar or array, a cellstr of any orientation (as
  jsondecode returns a JSON array of strings: Nx1), [] or {}.
  T is a 1xN cellstr, each entry strtrim'd then lowercased,
  in the order given: nothing is dropped, deduplicated,
  sorted or validated (an empty entry of a cell or string
  array stays ''; a missing one becomes ''). T is {} (0x0)
  when IN holds no entry: [], {}, '', "" and a missing
  string scalar all give {}. Anything else (a
  number, a nested cell) errors with TagSet:BadInput.
  Use parse to drop what is not a valid tag.
```

</details>

##### TagSet.check

```matlab
[ok, why] = check(tag)
```

Whether one tag follows the rules: [OK, WHY] = TagSet.check(TAG).

<details><summary>Help text</summary>

```text
  TAG is one tag as canon gives it (trimmed, lowercase): a
  character vector or a string scalar. OK is true when it has
  MinLength to MaxLength characters, all of them in Allowed.
  WHY is "" when OK, else a string scalar such as
    tag "x y" is not allowed: 1 to 50 characters, letters, digits, - _ . only
  check does not canon: an uppercase tag fails.
```

</details>

##### TagSet.checkCount

```matlab
[ok, why] = checkCount(tags)
```

Whether a set is within MaxTags: [OK, WHY] = TagSet.checkCount(TAGS).

<details><summary>Help text</summary>

```text
  TAGS is anything canon takes; its distinct tags are
  counted. WHY is "" when OK, else a string scalar such as
  "14 tags, 2 over the limit of 12".
```

</details>

##### TagSet.clear

```matlab
tags = clear()
```

The empty set, {}.

##### TagSet.fromText

```matlab
[tags, bad, why] = fromText(s, delim)
```

The tags typed or exported as text: [TAGS, BAD, WHY] = TagSet.fromText(S, DELIM).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `s` |  | *(required)* |  |
| `delim` | `(1,1) string` | `TagSet.EntryDelimiter` |  |

<details><summary>Help text</summary>

```text
  S is split at DELIM (default TagSet.EntryDelimiter; use
  ExportDelimiter for a table cell) and each piece is
  trimmed; blank pieces ("a,,b", a trailing comma) are
  ignored. The outputs are those of parse: TAGS the valid
  tags (unique, sorted), BAD the pieces rejected, WHY a
  message each. "" gives {}. toText(TAGS, DELIM) and fromText
  are inverses for a valid set.
```

</details>

##### TagSet.intersect

```matlab
i = intersect(a, b)
```

The tags that A and B share: I = TagSet.intersect(A, B).

<details><summary>Help text</summary>

```text
  A and B are anything canon takes. Unique and sorted; {}
  when they share none.
```

</details>

##### TagSet.matches

```matlab
tf = matches(sets, selected, mode)
```

Which sets pass a tag filter: TF = TagSet.matches(SETS, SELECTED, MODE).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sets` |  | *(required)* |  |
| `selected` |  | *(required)* |  |
| `mode` |  | `"any"` |  |

<details><summary>Help text</summary>

```text
  SETS is a cell array of tag sets and SELECTED the tags
  wanted (anything canon takes). TF is a logical row, one per
  set. MODE "any" (default): the set holds at least one of
  SELECTED; "all": it holds every one. An empty SELECTED
  passes every set. SELECTED is canon'd but not validated, so
  a term that is no valid tag matches nothing: to filter on
  typed text, pass [tags, bad] from TagSet.fromText.
  Any other MODE errors TagSet:BadMode.
```

</details>

##### TagSet.parse

```matlab
[tags, bad, why] = parse(in)
```

The valid tags of some text, and what was rejected: [TAGS, BAD, WHY] = TagSet.parse(IN).

<details><summary>Help text</summary>

```text
  IN is anything canon takes. Each entry is canon'd and
  checked. TAGS are the valid ones, unique and sorted ({} when
  none). BAD are the rejected entries as canon'd (a 1xK
  cellstr, in the order given, each once; {} when none) and WHY
  a 1xK string array, one check message each (strings(1,0)
  when none). parse never errors on the content, and does not
  limit the count: use require or checkCount for that.
  Nor does it error on what is not text (canon does): an
  entry of a cell that is not text (a number, [] from a JSON
  null, a nested cell) is a BAD entry, written as "<class>",
  with a WHY such as "entry 2 is not text (double)", and the
  other entries are kept; a whole IN that is not text and not
  a cell (a number, a logical, a struct) gives TAGS {} and
  one BAD entry. These come after the text entries in BAD.
```

</details>

##### TagSet.remove

```matlab
tags = remove(tags, fewer)
```

A set without some tags: TAGS = TagSet.remove(TAGS, FEWER).

<details><summary>Help text</summary>

```text
  Entries of FEWER that TAGS lacks are ignored (case does not
  matter). Unique and sorted; {} when nothing is left.
```

</details>

##### TagSet.require

```matlab
tags = require(in)
```

A valid, limited tag set from some text, or an error: TAGS = TagSet.require(IN).

<details><summary>Help text</summary>

```text
  IN is anything canon takes. TAGS is as parse gives it. Errors
  TagSet:Invalid, naming every entry that breaks the rules
  (the messages of check, joined by "; "), and TagSet:TooMany
  when TAGS holds more than MaxTags (the message of
  checkCount, "14 tags, 2 over the limit of 12").
```

</details>

##### TagSet.search

```matlab
tf = search(sets, text)
```

Which sets have a tag containing some text: TF = TagSet.search(SETS, TEXT).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sets` |  | *(required)* |  |
| `text` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  SETS is a cell array of tag sets and TEXT a string or
  character vector. TF is a logical row, one per set: true when
  any tag of the set contains TEXT, ignoring case. A blank
  TEXT ("") passes every set, those with no tags included.
```

</details>

##### TagSet.summarize

```matlab
[common, some, counts] = summarize(sets)
```

What a group of sets share: [COMMON, SOME, COUNTS] = TagSet.summarize(SETS).

<details><summary>Help text</summary>

```text
  SETS is a cell array of tag sets (one per target). COMMON
  are the tags on every set, SOME the tags on at least one set
  but not all; each is unique and sorted ({} when none).
  COUNTS is a 1xU double row: how many sets hold each tag of
  TagSet.vocabulary(SETS), in that order (a tag counts once
  per set). With one set every tag is common; with no set all
  three are empty.
```

</details>

##### TagSet.toText

```matlab
s = toText(tags, delim)
```

A set as one string: S = TagSet.toText(TAGS, DELIM).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `tags` |  | *(required)* |  |
| `delim` | `(1,1) string` | `TagSet.DisplayDelimiter` |  |

<details><summary>Help text</summary>

```text
  TAGS is anything canon takes; the tags are joined in the
  order given with DELIM (default TagSet.DisplayDelimiter;
  use ExportDelimiter for tables). S is a string scalar, ""
  for the empty set.
```

</details>

##### TagSet.union

```matlab
u = union(a, b)
```

The tags of A and B together: U = TagSet.union(A, B).

<details><summary>Help text</summary>

```text
  A and B are anything canon takes. Nothing is validated.
  Unique and sorted; {} when both are empty.
```

</details>

##### TagSet.vocabulary

```matlab
v = vocabulary(sets)
```

Every tag in use: V = TagSet.vocabulary(SETS).

<details><summary>Help text</summary>

```text
  SETS is a cell array of tag sets; V is their union, unique
  and sorted ({} when none). It is computed when needed and
  never stored, so a tag nobody holds any more is gone.
```

</details>
