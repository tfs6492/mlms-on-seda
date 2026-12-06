# Charter and Traditional Public Schools in a Multilevel Frame

### Variance components, response surfaces, and measurement error in SEDA 6.0

Author: Thomas Szymanski

------------------------------------------------------------------------

## Overview

This project uses the Stanford Education Data Archive (SEDA 6.0) to study how school **learning rates** (and, as a companion outcome, **average achievement**) vary across states, districts, and schools in the United States. It also asks how that variation **differs between charter schools and traditional public schools (TPS)**.

The analysis is descriptive. Charter/TPS status is treated as a grouping that may reshape the entire structure of the multilevel model:

- **how much variance** sits at the state, district, and school levels;
- **the response surface**, meaning the functional form linking the outcome to school composition and district context;
- **how precisely** each school's outcome is measured, since charter schools tend to be smaller and their estimates noisier.

A separate, secondary analysis models the **ecological selection of schools into the charter sector**. "Ecological" means it uses school- and district-level aggregates, not student-level data.

The emphasis throughout is on choosing an appropriate multilevel model and testing its robustness.

------------------------------------------------------------------------

## Data

**Source:** Reardon, S. F., Ho, A. D., Shear, B. R., Fahle, E. M., Kalogrides, D., Saliba, J., et al. *Stanford Education Data Archive (Version 6.0).* <https://purl.stanford.edu/xh833nn4025>

- U.S. public schools, grades 3–8, math and reading/ELA state tests, school years 2008–09 through 2018–19.
- All states linked to a **common NAEP-based scale**, so schools are comparable across states.
- Metric: **GCS (grade cohort scale)**. 4 equals the national average NAEP 4th-grade score, and one unit is roughly one grade level. A learning rate of 1 means one grade level of growth per grade.
- Every estimate comes with a **standard error**.

### Files (CSV, "pool" form: pooled across years, grades, and subjects)

| File | Unit | Role |
|----|----|----|
| `seda_school_pool_gcs_6.0` | school | Outcomes and their standard errors |
| `seda_cov_school_pool_6.0` | school | School covariates; contains `sedalea` (geographic district) and `stateabb`, which define the nesting |
| `seda_cov_geodist_pool_6.0` | geographic district | District covariates, linked on `sedalea` |
| `seda_crosswalk_6.0` | school × year | Year-by-year charter status, virtual-school flag, latitude/longitude |

### Key variables

| Variable | File | Description |
|----|----|----|
| `gcs_mn_lrn_ol`, `gcs_mn_lrn_ol_se` | outcomes | **Learning rate** (growth per grade) and its SE (primary outcome) |
| `gcs_mn_avg_ol`, `gcs_mn_avg_ol_se` | outcomes | **Average achievement** and its SE (companion outcome) |
| `charter` | school covariates / crosswalk | Charter status (CCD 2018; yearly in crosswalk) |
| `perecd` | school covariates | Share of economically disadvantaged students |
| `lep` | school covariates | Share of limited-English-proficient students (CRDC average) |
| `perwht`, `perblk`, `perhsp`, `perasn`, … | school covariates | Race/ethnicity shares |
| `totenrl`, `mingrd`, `maxgrd`, `level` | school covariates | Enrollment and grade span |
| `sesavgall` | district covariates | ACS socioeconomic composite |
| `perell`, `urbanicity`, `hsecdnec` | district covariates | \% English learners, locale, economic segregation |

### Data access

SEDA is free to download after accepting a data use agreement, which does not allow redistribution. **This repository contains code only.** To reproduce the analysis, download the files above from the [SEDA archive](https://edopportunity.org/get-the-data/seda-archive-downloads) and place them in `data/`. The analysis file `data/seda_an` is built by the `eval = FALSE` chunks in the `.Rmd` and then read back in for re-runs.

------------------------------------------------------------------------

## Design

Cross-sectional, three-level nesting:

```         
state (50 + DC)
 └── geographic district (~12,400; key: sedalea)
      └── school (~64,000; key: sedasch)   ← sector: charter vs. TPS
```

Structural features that shape the modeling:

- **Charter/TPS status varies within districts.** About 9% of the 11,569 districts in the analysis sample contain a charter school, and 925 contain both charters and TPS (2,920 charters and 18,584 TPS). Only these districts directly inform the *within-district* contrast and the district-level covariance between charters and TPS.
- **"District" means something different for charters and TPS.** SEDA 6.0 places charter schools in the geographic district where they physically sit. For a charter, the district effect therefore reflects local context (neighborhood, labor market, peer schools), not governance by that district.
- **Many single-school districts**, mostly rural. They identify little about district-level variance.
- **States with few or no charter schools** contribute TPS information only, which limits how well state-level charter variance can be estimated.
- **Non-geographic placeholder districts** (705 schools in 69 state-level placeholders) have no district covariates.

![Districts by number of charter schools](figs/n_charter_hist_log.png)\
*Figure 1. Number of charter schools per geographic district, with a log-scaled count axis. About 10,000 districts have no charter schools, and a handful have more than 50, so only a small share of districts informs the charter/TPS contrast.*

------------------------------------------------------------------------

## Research questions

### RQ1 (primary): How do the variance components and the response surface differ between charter and traditional public schools, controlling for district and state?

- **1a. Variance partition by charter/TPS.** How is the variance in school learning rates split across states, districts, and schools, and is that split different for charters and TPS? Are charter schools more heterogeneous within a district than TPS, and are a district's charter and TPS outcomes correlated?
- **1b. Response surface by charter/TPS.** Do the slopes of the outcome on school composition (poverty, English learners, race/ethnicity, enrollment, grade span) and district context (SES) differ between charters and TPS? The comparison uses linear slopes only; nonlinear terms were not fit.
- **1c. Signal vs. noise.** How much of the apparent between-school variance, and of any charter/TPS difference in that variance, is sampling error rather than true variation?

### RQ2 (secondary, modeled separately): Which school and district characteristics are associated with a school being a charter?

This is an **ecological** analysis. School composition is partly a *consequence* of charter status (who enrolls), so the model describes how charters and TPS differ and where charters are located. It does not explain why families choose them.

------------------------------------------------------------------------

## Data issues

- **Missing learning rates.** Learning rates are missing far more often than average achievement, and much more often for charter schools than for TPS. Some are structurally undefined (too few tested grades to estimate growth); others are suppressed (small cells or imprecision).
- **Heterogeneous sampling error.** Standard errors vary widely across schools. Smaller schools, and schools testing fewer grades, have noisier estimates.
- **Raw vs. empirical-Bayes estimates.** SEDA provides both raw (`_ol`) and already-shrunken empirical-Bayes (`_eb`) estimates. The raw estimates are used to avoid shrinking twice inside a multilevel model.
- **Changes in charter/TPS status over time.** Some schools converted to or from charter status during 2009–2019, so a single label is ambiguous for them.
- **Virtual schools.** Virtual schools have no meaningful physical location and are flagged separately.
- **Co-located schools.** Some charter schools share a building with a TPS, which shows up as identical coordinates in the crosswalk.
- **Non-geographic placeholder districts.** A small number of schools sit in state-level placeholder districts with no district covariates.
- **Single-school districts.** Many rural districts contain only one school.
- **Special-education schools.** Schools serving mainly special-education populations are not comparable to general schools.
- **Free/reduced-price lunch measures.** The Community Eligibility Provision distorts these, so the economically-disadvantaged share (`perecd`) is used instead.

------------------------------------------------------------------------

## Analysis

All code and annotations are in `mlms_on_seda.Rmd`, and the knitted output is `mlms_on_seda.pdf`. Figures are saved to `figs/`. Small fitted objects are in `model-objects/`: the two ecological models, the results cache for the report (`report_cache.rds`), and the cache of the t4-isolation and sector-variance results (`t4_isolation_cache.rds`). The large `brms` fits (`fit.*.RDS`, several hundred MB each) are not in the repository; they are refit by the `.Rmd`.

A pruned version of the master `.Rmd`, `mlms_on_seda_report.Rmd`, knits to `mlms_on_seda_report.pdf`, a 10-page written report laid out as Introduction, Data, Methods, Results, Summary of Findings, and Limitations. Its prose follows `mlms_on_seda.Rmd` and this README. It reads its results from the two caches in `model-objects/`, its figures from `figs/` (report-specific figures are written to `figs/report/`), and the analysis file `data/seda_an`, so it knits in seconds without refitting the models. Rebuild the caches (the commented-out `saveRDS()` chunks in the master `.Rmd`) if the master models change.

The `.Rmd` follows this order:

1.  **Introduction and data processing.** Joins the four SEDA files into one school-level file and builds the analysis sample (`seda_an`, 54,074 schools in 11,569 districts and 51 states: 2,998 charters and 51,076 TPS). Schools with missing learning rates, no school covariates, special-education or virtual schools, or missing covariates are dropped, and an attrition table is produced.
2.  **Ecological analysis (RQ2).** A logistic regression of charter status on school characteristics and their district means (a within/contextual decomposition), fit to the 925 districts that contain both charter and TPS schools, and a negative binomial regression of the count of charters per district with an offset for the number of schools.
3.  **Exploratory analysis.** Outcome density and QQ plot (heavy tails), the Charter/TPS frequency table, and a pairs plot.
4.  **Baseline and random effects models (RQ1a).** Five nested `lmer` models: an unconditional means model (M0), a charter fixed effect (M1), a Mundlak term, the centered district charter share (M2), district effects specific to Charter/TPS status (M3), and a full model with all predictors (M4). They are compared by likelihood-ratio tests (REML or ML as appropriate), AIC and BIC, variance components, pseudo-$R^2$, and residual and BLUP diagnostics.
5.  **Interaction model (RQ1b).** Charter/TPS status interacted with school composition and district SES (M5), tested with a joint Wald test and a likelihood-ratio test, with residual diagnostics and an examination of the extreme residuals against the reported standard errors.
6.  **Robustness extension (RQ1c).**
    - Bayesian refits of M5 in `brms` with priors checked by prior predictive simulation. Four fits are compared by PSIS-LOO (WAIC gives the same ranking): Gaussian errors, Student-t errors with the degrees of freedom fixed at 4, and each of those with the reported standard errors passed through `se(..., sigma = TRUE)`. A forest plot compares key coefficients across `lmer` and the four `brms` fits, and a t4 QQ plot checks the tail assumption.
    - **Isolating the t4 error structure.** Two frequentist Gaussian fits that use the reported standard errors: an inverse-variance weighted `lmer` fit (weights $1/SE^2$, which scale the residual variance), and a `glmmTMB` fit with the same additive variance structure as `se()` (residual SD fixed at each school's SE, plus a school-level random intercept for the true between-school variance). Comparing them with the `brms` fits separates the effect of the t4 errors from that of the standard errors and the priors.
    - **Sampling error by Charter/TPS status.** `glmmTMB` fits that let the school-level variance differ by Charter/TPS status, with and without the reported standard errors, compared by a likelihood-ratio test.
7.  **Summary of findings.**

![Normal QQ plot of learning rates](figs/outcome_qq.png)\
*Figure 2. Normal QQ plot of the learning-rate outcome. The tails are heavier than a Gaussian error model allows, which motivates the Student-t refits.*

### Main results

**Variance partition (RQ1a).**

- About 80% of the variance in learning rates is within districts (the school level), 13% between districts, and 7% between states.
- In M3, charter schools vary less across districts than TPS do, and the two district effects are positively correlated (0.51 in M3, 0.29 in M4, and 0.44 in M5).
- Within districts, charters are more heterogeneous than TPS: in M5, the school-level variance of charters is about 1.2 times that of TPS, with or without the reported standard errors.

**Response surface (RQ1b).**

- The within-district Charter/TPS gap shrinks from +0.085 to +0.043 once school and district composition are controlled (M2 to M4), and the interaction model (M5) puts it at +0.055 at the centered means.
- The slopes differ by Charter/TPS status: the joint Wald test on the nine interaction terms rejects equal slopes (chi-square = 130 on 9 df, p < 0.0001), and three interactions are distinguishable from zero. For charters, the slope is the TPS slope plus the interaction term, net of the other predictors and of the district- and state-level random effects.
  - **Economic disadvantage:** -0.233 for TPS, and -0.233 + 0.115 = -0.118 for charters. A 10-percentage-point higher share is associated with a learning rate 0.023 GCS lower in TPS and 0.012 GCS lower in charters, so poverty is associated with lower learning rates in both, about half as steeply in charters.
  - **Grade span:** +0.010 per additional grade for TPS, and about zero (+0.010 - 0.011) for charters. A broader grade span is associated with a higher learning rate in TPS, but not in charters.
  - **District SES:** +0.018 for TPS, and -0.012 (+0.018 - 0.029) for charters. The slopes have opposite signs: a higher-SES district is associated with higher learning rates in its TPS, but not in its charters.
  - The other six interactions (LEP, Black, Hispanic, and Asian shares, enrollment, and district economic disadvantage) are not distinguishable from zero. The signs of the three interactions above are the same in all five fits (`lmer` and the four `brms` fits).

**Signal vs. noise (RQ1c).**

- The Gaussian error model fits poorly, with heavy tails in the outcome and in every set of residuals. A Student-t (4 df) error structure that also uses the reported standard errors (t4 + se) is clearly preferred under LOO-CV, and the signs of the main Charter/TPS and interaction findings hold under it.
- The charter gap and the economic disadvantage and district SES interactions remain distinguishable from zero under t4 + se; the grade span interaction and the Mundlak term do not.
- The frequentist `glmmTMB` Gaussian + se fit matches the `brms` Gaussian + se fit to the third decimal on every key coefficient, so the priors and the Bayesian estimation have no material effect. The shifts from Gaussian to t4 + se therefore come from the t4 error structure, not from the standard errors: adding the standard errors alone moves the key coefficients by at most 0.009.
- The additive variance structure fits much better than inverse-variance `lmer` weights (ML AIC -16,882 against -15,912; unweighted `lmer` -15,096). The true between-school SD (0.185) is much larger than most reported SEs, so weights of $1/SE^2$, which treat all residual variation as measurement error, give large, precisely measured schools too much influence.
- About 17% of the school-level residual variance is sampling error (17% for TPS, 15% for charters). The greater heterogeneity of charter schools within districts is therefore real variation, not noise: the charter/TPS variance ratio is 1.20 without the SEs and 1.22 with them, and a likelihood-ratio test prefers separate school-level variances (chi-square = 38.6 on 1 df, p < 0.0001).

![Key coefficients, Gaussian vs. Student-t](figs/forest_two_fits.png)\
*Figure 3. Key coefficients (95% intervals) from the Gaussian `lmer` fit and the `brms` Student-t (4 df) fit that also uses the reported standard errors. The signs agree across fits. The grade span interaction and the district charter share (Mundlak) term are no longer clearly distinguishable from zero under t4 + se.*

![Isolating the t4 error structure](figs/forest_t4_isolation.png)\
*Figure 4. Key coefficients from the unweighted and inverse-variance weighted `lmer` fits, the `glmmTMB` and `brms` Gaussian + se fits, and the `brms` t4 + se fit. The two Gaussian + se fits agree; the step to t4 + se isolates the effect of the t4 error structure.*

**Ecological analysis (RQ2).** Within a district, charters tend to be smaller and to span more grades than TPS, and their composition differs. The share of charters in a district depends heavily on the state.

Other diagnostic plots (residuals by level, standard error distributions, pairs plot) are in `figs/`.

------------------------------------------------------------------------

## Reproducing

1.  Download the SEDA 6.0 files listed above into `data/`.
2.  Knit `mlms_on_seda.Rmd`. The `eval = FALSE` chunks build `data/seda_an`; the `brms` fits are slow, so budget time for them.
3.  To rebuild the written report, knit `mlms_on_seda_report.Rmd` after the master `.Rmd` (it needs `data/seda_an` and the caches in `model-objects/`).
4.  Required R packages: `lme4`, `lmerTest`, `tidyverse`, `see`, `GGally`, `nlme`, `glmmTMB`, `DHARMa`, `scales`, `brms` (with `cmdstanr` as backend); the report also uses `patchwork` and `knitr`.
