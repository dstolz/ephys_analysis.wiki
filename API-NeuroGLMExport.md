`NeuroGLMExport` hands this pipeline's trials to the [neuroGLM](https://github.com/pillowlab/neuroGLM) toolbox (Pillow lab) and runs the common steps around it: `experiment` packs whole-session spike times, event times, the periods a line is on, per-trial values and signals into neuroGLM's experiment struct (1 ms bins by default), `designSpec` makes a default design (a kernel per event, each of its own length, kernels on a line's boxcar, spike history, optional coupling), `fit` fits the Poisson GLM and `predict` gives the model's rate on any trials. `split` holds out a block of trials, `fitUnits` fits every unit (on process workers when asked), and `lockedEvents` finds the events a fixed time apart, whose kernels cannot be told apart. It is a connector of the [dataset browser](API-DatasetBrowser): `sessionDataNeuroGLM` builds the experiment from the browser's whole sessions (`B.Sessions`, from **Raw Data**), and a bundled browser script fits every unit of each dataset. neuroGLM is not bundled (`hasNeuroGLM` says whether it is on the path), and `fit` runs by `glmfit` or by neuroGLM's `matRegress`. See [NeuroGLM connector](NeuroGLM-Connector).

```matlab
[expt, info] = sessionDataNeuroGLM(B.Sessions(1));                      % one dataset's trials as a neuroGLM experiment
dspec = NeuroGLMExport.designSpec(expt, Response=info.units.variable(1));
F = NeuroGLMExport.fit(dspec, Method="matRegress", Ridge="evidence");    % or Method="glmfit"
P = NeuroGLMExport.predict(F, 1:5);                                      % the model's rate on trials 1 to 5
```

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [pipeline/@NeuroGLMExport/NeuroGLMExport.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@NeuroGLMExport/NeuroGLMExport.m)

<!-- toc -->
**Contents**

- [Constructor](#constructor)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [NeuroGLMExport.NeuroGLMExport](#neuroglmexportneuroglmexport)
  - [NeuroGLMExport.designSpec](#neuroglmexportdesignspec)
  - [NeuroGLMExport.experiment](#neuroglmexportexperiment)
  - [NeuroGLMExport.fit](#neuroglmexportfit)
  - [NeuroGLMExport.fitUnits](#neuroglmexportfitunits)
  - [NeuroGLMExport.fitWorkers](#neuroglmexportfitworkers)
  - [NeuroGLMExport.hasMatRegress](#neuroglmexporthasmatregress)
  - [NeuroGLMExport.hasNeuroGLM](#neuroglmexporthasneuroglm)
  - [NeuroGLMExport.lockedEvents](#neuroglmexportlockedevents)
  - [NeuroGLMExport.predict](#neuroglmexportpredict)
  - [NeuroGLMExport.requireMatRegress](#neuroglmexportrequirematregress)
  - [NeuroGLMExport.requireNeuroGLM](#neuroglmexportrequireneuroglm)
  - [NeuroGLMExport.split](#neuroglmexportsplit)

<!-- /toc -->

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = NeuroGLMExport()`](#neuroglmexportneuroglmexport) | Hand this pipeline's trials to the neuroGLM toolbox, and fit its Poisson GLM. *(no explicit constructor)* |

#### Static methods

| Method | Description |
| --- | --- |
| [`dspec = designSpec(expt, opts)`](#neuroglmexportdesignspec) | A default neuroGLM design specification for one spike train. |
| [`[expt, keep] = experiment(spans, opts)`](#neuroglmexportexperiment) | A neuroGLM experiment struct: trials cut over spans from whole-session data. |
| [`F = fit(dspec, opts)`](#neuroglmexportfit) | Compile the design matrix and fit the Poisson GLM. |
| [`fits = fitUnits(expt, units, opts)`](#neuroglmexportfitunits) | Fit and test one design per unit, on process workers or here; progress and cancel on the way. |
| [`n = fitWorkers(dspec, trials, maxWorkers)`](#neuroglmexportfitworkers) | How many process workers can fit a design at once (0 = fit here), with the pool open. |
| [`tf = hasMatRegress()`](#neuroglmexporthasmatregress) | True when neuroGLM's matRegress (glms, nlfuns packages) is on the path. |
| [`tf = hasNeuroGLM()`](#neuroglmexporthasneuroglm) | True when neuroGLM's buildGLM and basisFactory packages are on the path. |
| [`T = lockedEvents(expt, opts)`](#neuroglmexportlockedevents) | The pairs of events a fixed time apart, whose kernels cannot be told apart where they overlap. |
| [`P = predict(F, trials)`](#neuroglmexportpredict) | The fitted model's rate on trials, one cell per trial. |
| [`requireMatRegress()`](#neuroglmexportrequirematregress) | Error with a hint when matRegress or fminunc is missing. |
| [`requireNeuroGLM()`](#neuroglmexportrequireneuroglm) | Error with an install hint when neuroGLM is missing. |
| [`[train, test] = split(expt, opts)`](#neuroglmexportsplit) | The trials to fit and the trials to test on: a block of consecutive trials held out. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `dspec = addKernel(dspec, covLabel, source, desc, bs, offset, cond, isBox)` | private, Static | One kernel of designSpec: on the impulses of a timing variable, or on the boxcar of an interval variable. |
| `stim = boxcarStim(periods, binMs, durMs)` | Hidden, Static | A trial's boxcar: 1 in the bins its periods cover, 0 in the others (designSpec's Boxcars). |
| `checkTrial(expt, tr, k)` | private, Static | buildGLM.addTrial's checks, without growing the struct array. |
| `d = describe(D, lab)` | private, Static |  |
| `v = fieldOr(S, name, default)` | private, Static | S.(name) as a double, or DEFAULT when S has no such field. |
| `part = fitOne(expt, unit, design, trials, test, method, ridge)` | Hidden, Static | One unit of fitUnits, on a worker or here: the experiment (or its Constant) comes off the result, fitUnits puts it back. |
| `[b, se, H, ev, converged] = fitRidge(X, y, grid)` | private, Static | Poisson GLM with a ridge prior by fminunc, over a grid of precisions. |
| `hb = historyBasis(nBases, binMs, reachMs)` | private, Static | neuroGLM's log-stretched raised cosines for a spike-history or coupling filter that ends reachMs after a spike. |
| `S = kernelSE(dm, kernels, C)` | private, Static | The standard error of each kernel, from the covariance C of the weights (the columns of dm.X, no bias). |
| `reportFit(opts, nDone, nU, part)` | private, Static | fitUnits' ProgressFcn and, with a finished unit PART, LogFcn. |
| `[L, dL, H] = ridgeObjective(w, Xb, y, lam, pen)` | private, Static | Negative log posterior: glms.neglog.poisson + lam/2 \|\|w\|\|^2 (no prior on the bias). |
| `w = windowRows(times, t0, tEnd)` | private, Static | A time vector sorted, and for each window [t0, tEnd) the rows that hold it. |

#### Method details

##### NeuroGLMExport.NeuroGLMExport

```matlab
obj = NeuroGLMExport()
```

Hand this pipeline's trials to the neuroGLM toolbox, and fit its Poisson GLM.

Source: [pipeline/@NeuroGLMExport/NeuroGLMExport.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@NeuroGLMExport/NeuroGLMExport.m)

<details><summary>Help text</summary>

```text
  neuroGLM (Pillow lab, github.com/pillowlab/neuroGLM) is the reference
  implementation of Park, Meister, Huk & Pillow, Nat. Neurosci. 2014:
  a trial-based Poisson GLM whose spike rate is exp(sum of kernels
  convolved with task events + spike history). It stores the data as
  an "experiment" struct (buildGLM.initExperiment) with one element of
  expt.trial per trial, builds a design matrix from a "design
  specification" (buildGLM.initDesignSpec, addCovariate*) and leaves
  the regression to you.

  This class packages the pipeline's data into that experiment struct
  and runs the common steps around it:
    experiment    whole-session spike times, event times, the periods
                  lines are on, per-trial values and continuous
                  signals, cut into trials over given spans
                                        -> expt (buildGLM's struct)
    designSpec    a default design: a kernel per event (raised
                  cosines), each of its own length, kernels on the
                  boxcar of a line's pulses, spike history, optional
                  coupling, raw continuous covariates, kernels split
                  by group              -> dspec
    fit           the design matrix, the binned response and a Poisson
                  GLM (glmfit, or matRegress + fminunc with a ridge
                  prior)                -> F (weights, kernels,
                  bits per spike, dm, y)
    predict       the model's rate on any trials, per trial
    split         the trials to fit and the trials to hold out: a block
                  of consecutive trials, never one overlapping a fitted
                  trial (splitTrials)
    lockedEvents  the pairs of events a fixed time apart on nearly every
                  trial: where their kernels overlap only the sum of the
                  two is determined (the paper: variable timing is what
                  tells task components apart)
  sessionDataNeuroGLM (analysis/) feeds experiment from a sessionData
  struct (DatasetBrowser's B.Sessions).

  neuroGLM is needed for everything here (hasNeuroGLM / requireNeuroGLM
  tell you whether it is on the path; it is not bundled). fit has two
  routes: glmfit (Statistics and Machine Learning Toolbox; maximum
  likelihood) and neuroGLM's own matRegress (glms.neglog.poisson
  minimized by fminunc of the Optimization Toolbox) with the paper's
  ridge prior and evidence optimization (hasMatRegress /
  requireMatRegress).
  As the other exporters, this class shares no code with FieldTripExport
  or ChronuxDataset.

  Conventions
  -----------
  - Time inside a trial is in ms from the trial's start (neuroGLM's
    unitOfTime 'ms'), binned at BinMs (1 ms by default, as the paper).
    expt.binfun(t) = (t == 0) + ceil(t / binSize) is bin 1 at t = 0.
  - Every input time is a second on one clock, the signals' and
    spikes' continuous clock (sample k at (k-1)/Fs); the caller moves
    digital-event times there first (sessionData's eventsContinuous /
    toContinuous).
  - A trial's duration is rounded down to whole bins; the spikes and
    events at or after its end are left out; an event exactly at the
    start is at 0.
  - Continuous signals are resampled to the bin rate (1000 / BinMs Hz,
    resample of the Signal Processing Toolbox when the rates differ)
    and cut so that row k of a trial is the bin starting at
    (k-1) * BinMs; trials running off a signal are dropped. With a
    continuous signal each trial's start is snapped once to that bin
    grid, round(start * fsBin) / fsBin (fsBin = 1000 / BinMs Hz), so
    the spikes and events are binned from the same edge as the
    signal's rows (else they would sit up to half a bin apart); the
    snapped span is expt.trial(k).span. Without one the start is kept.
  - Variable labels are MATLAB field names (matlab.lang.makeValidName,
    made unique); the callers keep the original names in expt.param.
  - neuroGLM builds the design matrix one trial at a time: a kernel
    stops at its trial's end (an acausal one starts at its start), and
    the spike history starts empty in every trial, also when the
    trials tile the session.

  See also sessionDataNeuroGLM, FieldTripExport, ChronuxDataset.
```

</details>

##### NeuroGLMExport.designSpec

```matlab
dspec = designSpec(expt, opts)
```

A default neuroGLM design specification for one spike train.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `expt` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Response` |  | `1` |  |
| `Events` | `string` | `string.empty` |  |
| `Boxcars` | `string` | `string.empty` |  |
| `KernelMs` | `(1,1) double` | `500` | `mustBePositive` |
| `KernelMsOf` | `(1,1) struct` | `struct()` |  |
| `NBases` | `(1,1) double` | `8` | `mustBeInteger, mustBePositive` |
| `Shape` | `(1,1) string` | `"raised cosine"` | `mustBeMember(opts.Shape, ["raised cosine" "boxcar"])` |
| `Acausal` | `string` | `string.empty` |  |
| `AcausalMs` | `double` | `[]` |  |
| `AcausalMsOf` | `(1,1) struct` | `struct()` |  |
| `GroupBy` | `string` | `string.empty` |  |
| `GroupEvents` |  | `string.empty` |  |
| `History` | `(1,1) logical` | `true` |  |
| `HistoryMs` | `(1,1) double` | `200` | `mustBePositive` |
| `HistoryBases` | `(1,1) double` | `10` | `mustBeInteger, mustBePositive` |
| `Coupling` | `(1,1) logical` | `false` |  |
| `Continuous` | `string` | `string.empty` |  |

<details><summary>Help text</summary>

```text
  dspec = NeuroGLMExport.designSpec(expt, Response=, Events=, ...)
  Options
    Response     the spike train to model: its label, or its
                 index among the registered spike trains (1)
    Events       the timing variables given a kernel (all)
    Boxcars      the interval variables (experiment's
                 Intervals) given a kernel on their boxcar: 1
                 in the bins the period covers, 0 elsewhere,
                 convolved with the kernel, as the paper's
                 motion stimulus (none). The kernel is the
                 change in log rate a bin of the period adds,
                 over the time since that bin
    KernelMs     a kernel's length after its event, ms (500)
    KernelMsOf   struct: the kernels with a length of their
                 own, ms, by event or boxcar label, e.g.
                 struct('Stim_box', 800, 'Trial_on', 2000);
                 the others have KernelMs (the paper's run
                 from 0.5 to 4 s by event)
    NBases       raised cosines per kernel of KernelMs (8). A
                 kernel of another span keeps their width:
                 round(NBases * span / KernelMs) of them
    Shape        the basis functions: "raised cosine"
                 (default) | "boxcar"
    Acausal      timing variables whose kernel also precedes
                 the event: it spans [-AcausalMs, KernelMs]
                 (none); e.g. a response the animal makes
    AcausalMs    an acausal kernel's reach before the event, ms
                 (KernelMs); its raised cosines keep their width
    AcausalMsOf  struct: the events whose kernel reaches its own
                 time before them, ms, by label, e.g.
                 struct('response_time', 2500); such an event
                 is acausal whether or not Acausal names it
    GroupBy      a value variable: the events in GroupEvents
                 get one kernel per distinct value, included
                 only on the trials with that value (""); e.g.
                 "group" for the browser's trial groups, as
                 the paper's coherence-dependent kernels. A
                 value of "" gets no kernel. Several variables
                 split different events
    GroupEvents  the events split by GroupBy (Events); with
                 several GroupBy, a cell of them, one per
                 variable. An event takes one split. A name
                 of Boxcars splits that boxcar's kernel (the
                 paper's coherence-dependent kernels)
    History      a spike-history filter on the response (true)
    HistoryMs    its reach, ms (200): the filter covers the lags
                 from one bin to HistoryMs after a spike, at any
                 bin size (the paper's spans 265 ms)
    HistoryBases raised cosines, log-stretched (10): neuroGLM's
                 makeNonlinearRaisedCos laid out on the bins,
                 the first peak one bin after the spike, the
                 last one back at zero at HistoryMs. Fewer are
                 used, with the warning
                 NeuroGLMExport:HistoryBases, when the lags
                 (HistoryMs / BinMs) cannot tell that many apart
    Coupling     a coupling filter from every other spike train
                 (false), with the history basis
    Continuous   the continuous variables as instantaneous
                 covariates (all registered)
  The design is dspec.covar; dspec.response holds the label
  fit regresses on, dspec.groupBy the variables and
  dspec.groupLevels their values, a cell with one per variable.
  Kernels: covariate label = the event or boxcar label; grouped
  kernels "<event>__<value>"; history "hist"; coupling
  "coupling_<label>".
  dspec.covariates is a table with a row per covariate: label,
  source (the experiment's variable it is built on), kind
  ("event" | "boxcar" | "history" | "coupling" |
  "continuous"), by and level (the GroupBy variable and its
  value; "" without).
  Errors: NeuroGLMExport:NoSpikeTrain, :BadResponse, :BadEvent
  (also a name of KernelMsOf or AcausalMsOf that is no
  variable of the experiment), :BadBoxcar, :BadKernelMs,
  :BadContinuous, :BadGroupBy, :BadGroupEvents, :BadHistory
  (HistoryMs shorter than two bins, or fewer than two
  HistoryBases), :EmptyDesign.
```

</details>

##### NeuroGLMExport.experiment

```matlab
[expt, keep] = experiment(spans, opts)
```

A neuroGLM experiment struct: trials cut over spans from whole-session data.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `spans` | `(:,2) double` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `BinMs` | `(1,1) double` | `1` | `mustBePositive` |
| `Spikes` | `(1,1) struct` | `struct()` |  |
| `Events` | `(1,1) struct` | `struct()` |  |
| `Values` | `table` | `table()` |  |
| `Intervals` | `(1,1) struct` | `struct()` |  |
| `Continuous` | `(1,1) struct` | `struct()` |  |
| `Id` | `(1,1) string` | `""` |  |
| `Param` |  | `struct()` |  |
| `Describe` | `(1,1) struct` | `struct()` |  |

<details><summary>Help text</summary>

```text
  [expt, keep] = NeuroGLMExport.experiment(spans, Spikes=, Events=, Values=, Continuous=, ...)
  spans is [nTrials x 2] [start stop] s on the continuous
  clock. Each row becomes one element of expt.trial, with
  duration = floor((stop - start) * 1000 / BinMs) * BinMs ms.
  Options
    BinMs       bin size, ms (1)
    Spikes      struct: label -> column of spike times, s; each
                a registered spike train (times in ms from the
                trial's start, inside [0 duration))
    Events      struct: label -> column of event times, s; each
                a registered timing variable (0 or more per
                trial)
    Values      table with nTrials rows: each column a
                registered value (a string column stays string)
    Intervals   struct: label -> [k x 2] [start stop] s, the
                periods something is on (a digital line's
                pulses); each a registered value holding, per
                trial, the [m x 2] periods inside it, ms from
                the trial's start, cut at the trial's edges
                (designSpec's Boxcars). Rows with a NaN or a
                stop not after its start are left out
    Continuous  struct: label -> struct(data=[N x d], fs=Hz),
                row k at (k-1)/fs; each a registered continuous
                variable of d dimensions, resampled to the bin
                rate and cut per trial ([nBins x d])
    Id          expt.id ("" = neuroGLM's time@host)
    Param       struct stored in expt.param (anything useful)
    Describe    struct: label -> a longer description (else the
                label)
  keep marks the rows of spans that became trials (a trial is
  dropped only when a continuous signal does not cover it, or
  its duration is shorter than one bin). expt.trial(k) also
  carries span (its [start stop] s on the continuous clock; the
  start snapped to the bin grid when Continuous is given).
```

</details>

##### NeuroGLMExport.fit

```matlab
F = fit(dspec, opts)
```

Compile the design matrix and fit the Poisson GLM.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `dspec` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Trials` | `double` | `[]` |  |
| `Response` | `(1,1) string` | `""` |  |
| `Method` | `(1,1) string` | `"glmfit"` | `mustBeMember(opts.Method, ["glmfit" "matRegress"])` |
| `Ridge` |  | `1` |  |
| `RidgeGrid` | `(1,:) double` | `logspace(-2, 4, 13)` | `mustBePositive` |

<details><summary>Help text</summary>

```text
  F = NeuroGLMExport.fit(dspec, Trials=, Response=, Method=, Ridge=)
  Trials: the elements of expt.trial to fit on (all). Response:
  the spike train (dspec.response). Constant columns are removed
  first (buildGLM.removeConstantCols); the constant term is
  fitted apart from the design matrix.
  Method
    "glmfit"      maximum likelihood by glmfit (Statistics and
                  Machine Learning Toolbox; the default): no
                  prior, standard errors from glmfit's stats
    "matRegress"  neuroGLM's own route, the paper's: the Poisson
                  negative log-likelihood glms.neglog.poisson
                  (matRegress, on the path with
                  addpath(<neuroGLM>/matRegress)) with its
                  gradient and Hessian, minimized by fminunc
                  (Optimization Toolbox, trust-region) under a
                  ridge prior on every weight but the bias;
                  standard errors from the Hessian at the
                  optimum (the Laplace approximation)
  Ridge (matRegress only): the prior precision lambda, i.e. the
  penalty lambda/2 * ||w||^2 added to the negative
  log-likelihood (0 = maximum likelihood; 1 by default), or
  "evidence": lambda picked on RidgeGrid (logspace(-2, 4, 13))
  by the largest Laplace approximation of the log marginal
  likelihood, the paper's evidence optimization. F.ridge is the
  value used, F.evidence the grid's log evidence (NaN when
  the Hessian was not positive definite). A value at either
  end of RidgeGrid means the largest evidence may lie
  beyond the grid.
  F fields
    expt, dspec, trials, response, binMs, method, ridge, ridgeGrid, evidence
    converged   false when the optimizer stopped short: glmfit
                at its iteration limit (its warning is not
                shown), fminunc with an exit flag of 0 or less
    dm, y       the design matrix struct (dm.X sparse, dm.constCols)
                and the binned response (counts per bin, sparse)
    bias        the constant term (log spikes per bin at rest)
    w, se       the weights on the basis functions and their
                standard errors
    kernels     buildGLM.combineWeights: kernels.<covariate>.tr
                (ms from the event) and .data (the log-rate
                change, the gain is exp(data))
    kernelSE    the same shape: the standard error of each
                kernel itself, sqrt(diag(B * C * B')) for its
                basis B and its weights' covariance C
                (stats.covb), covariances between the weights
                included; with a ridge prior, the posterior
                standard deviation of the Laplace
                approximation. NaN at the lags of a basis
                function that was left out as a constant
                column (its event never came up), where the
                data say nothing
    rate        the fitted rate per bin, spikes per s
    deviance    2 (saturated log-likelihood - logLik)
    stats       glmfit's stats, or hessian / covb (the
                weights' covariance, bias first) from matRegress
    logLik, logLikNull   Poisson log-likelihood of the fit and
                of a constant rate (the mean rate of these
                trials)
    bitsPerSpike   (logLik - logLikNull) / nSpikes / log(2),
                the paper's single-trial prediction measure
    nSpikes, nBins
```

</details>

##### NeuroGLMExport.fitUnits

```matlab
fits = fitUnits(expt, units, opts)
```

Fit and test one design per unit, on process workers or here; progress and cancel on the way.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `expt` | `(1,1) struct` | *(required)* |  |
| `units` | `table` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Design` | `cell` | `{}` |  |
| `Trials` | `double` | `[]` |  |
| `Test` | `double` | `[]` |  |
| `Method` | `(1,1) string` | `"glmfit"` |  |
| `Ridge` |  | `1` |  |
| `Workers` | `(1,1) double` | `0` | `mustBeInteger, mustBeNonnegative` |
| `ProgressFcn` |  | `[]` |  |
| `LogFcn` |  | `[]` |  |
| `CheckFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  fits = NeuroGLMExport.fitUnits(expt, units, Design=, Trials=, Test=, Method=, Ridge=, Workers=, ...)
  units: a table with a row per unit to fit, its spike train's
  label in the column variable (sessionDataNeuroGLM's
  info.units). fits has one element per row, in that order:
  unit (the row), dspec, F (fit), P (predict on Test).
  Options
    Design       designSpec's options, a name-value cell ({})
    Trials       the trials fitted (all)
    Test         the trials predicted (Trials)
    Method, Ridge   as fit
    Workers      process workers fitting at once, as fitWorkers
                 allows (0: one unit after the other, here)
    ProgressFcn  ProgressFcn(fraction, message) at the start
                 and after each unit ([] = none)
    LogFcn       LogFcn(message), a unit's line as it finishes
                 ([] = none)
    CheckFcn     called between units and, with workers, four
                 times a second; its error stops the workers
                 and is raised here ([] = none)
```

</details>

##### NeuroGLMExport.fitWorkers

```matlab
n = fitWorkers(dspec, trials, maxWorkers)
```

How many process workers can fit a design at once (0 = fit here), with the pool open.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `dspec` | `(1,1) struct` | *(required)* |  |
| `trials` | `double` | *(required)* |  |
| `maxWorkers` | `(1,1) double` | *(required)* | `mustBeInteger, mustBeNonnegative` |

<details><summary>Help text</summary>

```text
  n = NeuroGLMExport.fitWorkers(dspec, trials, maxWorkers) for
  fitUnits, each worker fitting dspec on trials.
  The open process pool is used, else one is started. A worker
  holds about 4 full design matrices (bins x columns doubles)
  and the experiment, and 10% of the available memory or 2 GB
  stays free: n = min(what fits, maxWorkers, the pool's size,
  which is at most the Processes profile's NumWorkers).
  n is 0 for maxWorkers < 2 and, with the warning
  NeuroGLMExport:SerialFit, when fewer than two workers can be
  had (memory, no Parallel Computing Toolbox, no process pool).
```

</details>

##### NeuroGLMExport.hasMatRegress

```matlab
tf = hasMatRegress()
```

True when neuroGLM's matRegress (glms, nlfuns packages) is on the path.

##### NeuroGLMExport.hasNeuroGLM

```matlab
tf = hasNeuroGLM()
```

True when neuroGLM's buildGLM and basisFactory packages are on the path.

##### NeuroGLMExport.lockedEvents

```matlab
T = lockedEvents(expt, opts)
```

The pairs of events a fixed time apart, whose kernels cannot be told apart where they overlap.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `expt` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Events` | `string` | `string.empty` |  |
| `Trials` | `double` | `[]` |  |
| `WithinMs` | `(1,1) double` | `1000` | `mustBePositive` |
| `ToleranceMs` | `double` | `[]` |  |
| `MinFraction` | `(1,1) double` | `0.95` | `mustBePositive, mustBeLessThanOrEqual(opts.MinFraction, 1)` |

<details><summary>Help text</summary>

```text
  T = NeuroGLMExport.lockedEvents(expt, Events=, Trials=, WithinMs=, ToleranceMs=, MinFraction=)
  The model tells two kernels apart only through trials on
  which the time between their events differs (the paper:
  "if the interval between the onset of the choice targets and
  the saccade were constant, we could not differentiate spikes
  time-locked to the targets from those time-locked to the
  saccade"; neuroGLM's documentation: of two perfectly
  correlated timings, include one). A line's onset and offset
  are such a pair when its pulse has one length. Where the
  kernels of a locked pair overlap, only their sum is
  determined: the prediction is unharmed, the split between
  the two is the prior's.
  Each event is paired with the nearest event of the other
  variable in its trial. A pair is locked when at least
  MinFraction of the events of each variable have their
  partner at the pair's median lag, give or take ToleranceMs,
  and that lag is shorter than WithinMs.
  Options
    Events       the timing variables compared (all)
    Trials       the trials looked at (all); the trials fitted
    WithinMs     the longest lag reported, ms (1000): the reach
                 of the kernels, beyond which they do not overlap
    ToleranceMs  how far from the median lag still counts (one bin)
    MinFraction  of each variable's events (0.95)
  T is a table with a row per locked pair: first, second (the
  variables, second following first), lagMs (the median),
  fractionFirst, fractionSecond (of each one's events with its
  partner at that lag), nFirst, nSecond (their events).
```

</details>

##### NeuroGLMExport.predict

```matlab
P = predict(F, trials)
```

The fitted model's rate on trials, one cell per trial.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `F` | `(1,1) struct` | *(required)* |  |
| `trials` | `double` | `[]` |  |

<details><summary>Help text</summary>

```text
  P = NeuroGLMExport.predict(F, trials) (default F.trials)
    P.trials   the trial indices
    P.t{k}     bin starts, ms from the trial's start
    P.rate{k}  the model's rate, spikes per s, per bin
    P.counts{k}   the response's spike counts per bin
    P.logLik, P.logLikNull, P.bitsPerSpike   as fit, over these
               trials. The constant rate of logLikNull is the
               mean rate of these trials themselves, not of
               the trials fitted: the constant-rate model is
               given the rate of the trials it is tested on,
               the GLM is not, so held-out bits per spike lean
               low when the rate drifts between the two
  Held-out trials (not in F.trials) give the cross-validated
  prediction. With a spike-history or coupling filter the rate
  of a bin is the model's given the spikes observed before
  it (one step ahead), not a simulation from the events alone.
```

</details>

##### NeuroGLMExport.requireMatRegress

```matlab
requireMatRegress()
```

Error with a hint when matRegress or fminunc is missing.

##### NeuroGLMExport.requireNeuroGLM

```matlab
requireNeuroGLM()
```

Error with an install hint when neuroGLM is missing.

##### NeuroGLMExport.split

```matlab
[train, test] = split(expt, opts)
```

The trials to fit and the trials to test on: a block of consecutive trials held out.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `expt` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `TestFraction` | `(1,1) double` | `0.2` | `mustBeNonnegative, mustBeLessThan(opts.TestFraction, 1)` |
| `Blocked` | `(1,1) logical` | `true` |  |
| `Seed` | `(1,1) double` | `0` |  |

<details><summary>Help text</summary>

```text
  [TRAIN, TEST] = NeuroGLMExport.split(expt, TestFraction=0.2)
  returns the indices into expt.trial of the trials to fit
  and of those to predict (fit's Trials, predict's trials),
  by splitTrials on the trials' spans: the held-out trials
  are the last block of the session holding about TestFraction
  of them, not trials picked from all over it, because trials
  next to each other share drift and spike history, and
  trials whose spans overlap are never split between the
  two (Blocked=false picks groups at random instead, with Seed).
  TestFraction 0 holds nothing out: TEST is TRAIN. So it is
  for a single trial, or trials that all overlap, with the
  warning NeuroGLMExport:NoHoldOut.
```

</details>
