`NeuroGLMExport` hands this pipeline's trials to the [neuroGLM](https://github.com/pillowlab/neuroGLM) toolbox (Pillow lab) and runs the common steps around it: `experiment` packs whole-session spike times, event times, per-trial values and signals into neuroGLM's experiment struct, `designSpec` makes a default design (a kernel per event, spike history, optional coupling), `fit` fits the Poisson GLM and `predict` gives the model's rate on any trials. It is a connector of the [dataset browser](API-DatasetBrowser): `sessionDataNeuroGLM` builds the experiment from the browser's whole sessions (`B.Sessions`), and a bundled browser script fits every unit of each dataset. neuroGLM is not bundled (`hasNeuroGLM` says whether it is on the path), and `fit` runs by `glmfit` or by neuroGLM's `matRegress`. See [NeuroGLM connector](NeuroGLM-Connector).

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
  - [NeuroGLMExport.hasMatRegress](#neuroglmexporthasmatregress)
  - [NeuroGLMExport.hasNeuroGLM](#neuroglmexporthasneuroglm)
  - [NeuroGLMExport.predict](#neuroglmexportpredict)
  - [NeuroGLMExport.requireMatRegress](#neuroglmexportrequirematregress)
  - [NeuroGLMExport.requireNeuroGLM](#neuroglmexportrequireneuroglm)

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
| [`tf = hasMatRegress()`](#neuroglmexporthasmatregress) | True when neuroGLM's matRegress (glms, nlfuns packages) is on the path. |
| [`tf = hasNeuroGLM()`](#neuroglmexporthasneuroglm) | True when neuroGLM's buildGLM and basisFactory packages are on the path. |
| [`P = predict(F, trials)`](#neuroglmexportpredict) | The fitted model's rate on trials, one cell per trial. |
| [`requireMatRegress()`](#neuroglmexportrequirematregress) | Error with a hint when matRegress or fminunc is missing. |
| [`requireNeuroGLM()`](#neuroglmexportrequireneuroglm) | Error with an install hint when neuroGLM is missing. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `checkTrial(expt, tr, k)` | private, Static | buildGLM.addTrial's checks, without growing the struct array. |
| `d = describe(D, lab)` | private, Static |  |
| `[b, se, H, ev] = fitRidge(X, y, grid)` | private, Static | Poisson GLM with a ridge prior by fminunc, over a grid of precisions. |
| `[L, dL, H] = ridgeObjective(w, Xb, y, lam, pen)` | private, Static | Negative log posterior: glms.neglog.poisson + lam/2 \|\|w\|\|^2 (no prior on the bias). |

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
    experiment    whole-session spike times, event times, per-trial
                  values and continuous signals, cut into trials over
                  given spans           -> expt (buildGLM's struct)
    designSpec    a default design: a kernel per event (raised
                  cosines), spike history, optional coupling, raw
                  continuous covariates, kernels split by group
                                        -> dspec
    fit           the design matrix, the binned response and a Poisson
                  GLM (glmfit, or matRegress + fminunc with a ridge
                  prior)                -> F (weights, kernels,
                  bits per spike, dm, y)
    predict       the model's rate on any trials, per trial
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
    (k-1) * BinMs; trials running off a signal are dropped.
  - Variable labels are MATLAB field names (matlab.lang.makeValidName,
    made unique); the callers keep the original names in expt.param.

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
| `KernelMs` | `(1,1) double` | `500` | `mustBePositive` |
| `NBases` | `(1,1) double` | `8` | `mustBeInteger, mustBePositive` |
| `Shape` | `(1,1) string` | `"raised cosine"` | `mustBeMember(opts.Shape, ["raised cosine" "boxcar"])` |
| `Acausal` | `string` | `string.empty` |  |
| `GroupBy` | `(1,1) string` | `""` |  |
| `GroupEvents` | `string` | `string.empty` |  |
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
    KernelMs     the kernel's length after an event, ms (500)
    NBases       raised cosines per kernel (8)
    Shape        "raised cosine" (default) | "boxcar"
    Acausal      timing variables whose kernel also precedes
                 the event: it spans [-KernelMs, KernelMs]
                 (none); e.g. a response the animal makes
    GroupBy      a value variable: the events in GroupEvents
                 get one kernel per distinct value, included
                 only on the trials with that value (""); e.g.
                 "group" for the browser's trial groups, as
                 the paper's coherence-dependent kernels
    GroupEvents  the events split by GroupBy (Events)
    History      a spike-history filter on the response (true)
    HistoryMs    its reach, ms (200)
    HistoryBases raised cosines, log-stretched (10)
    Coupling     a coupling filter from every other spike train
                 (false), with the history basis
    Continuous   the continuous variables as instantaneous
                 covariates (all registered)
  The design is dspec.covar; dspec.response holds the label
  fit regresses on, dspec.groupLevels the GroupBy values.
  Kernels: covariate label = the event label; grouped kernels
  "<event>__<value>"; history "hist"; coupling "coupling_<label>".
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
  carries span (its [start stop] s on the continuous clock).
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
  the Hessian was not positive definite).
  F fields
    expt, dspec, trials, response, binMs, method, ridge, ridgeGrid, evidence
    dm, y       the design matrix struct (dm.X sparse, dm.constCols)
                and the binned response (counts per bin, sparse)
    bias        the constant term (log spikes per bin at rest)
    w, se       the weights on the basis functions and their
                standard errors
    kernels     buildGLM.combineWeights: kernels.<covariate>.tr
                (ms from the event) and .data (the log-rate
                change, the gain is exp(data))
    kernelSE    the same shape for sqrt of the variance
                combined as the weights are (neuroGLM's
                tutorial: covariances ignored)
    rate        the fitted rate per bin, spikes per s
    deviance    2 (saturated log-likelihood - logLik)
    stats       glmfit's stats, or hessian / covb (the
                weights' covariance, bias first) from matRegress
    logLik, logLikNull   Poisson log-likelihood of the fit and
                of a constant rate
    bitsPerSpike   (logLik - logLikNull) / nSpikes / log(2),
                the paper's single-trial prediction measure
    nSpikes, nBins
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
    P.logLik, P.bitsPerSpike   as fit, over these trials
  Held-out trials (not in F.trials) give the cross-validated
  prediction.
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
