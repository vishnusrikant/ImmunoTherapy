# Predicting Immune-Related Adverse Events from Baseline Cytokines

High school research project by **Vishnu Srikant** (Ridge High School, Basking Ridge, NJ),
mentored through Inspirit AI.

**Question.** Checkpoint inhibitors cause immune-related adverse events (irAEs) in many patients.
Can a patient's **baseline blood cytokine profile** (40 cytokines and chemokines measured in plasma
before the first dose), plus basic clinical metadata, predict who will develop a **Grade 2+ irAE**
before treatment starts?

**Short answer.** Partly. A PLS + regularized logistic regression model reaches an out-of-fold
ROC AUC of about **0.72 (bootstrap 95% CI 0.63-0.80)** on 146 patients; its nested
cross-validation mean is 0.730 ± 0.113 across five outer folds that ranged from 0.63 to 0.93.
The interval excludes 0.5, and a label-permutation test agrees (p = 0.005, 199 shuffles), so
the signal is above chance. But it is modest and needs external validation. The predicted
risks rank patients reasonably well but are somewhat too extreme (calibration slope 0.63; see
[Calibration](#calibration)).

**What the model picks up.** Two largely independent baseline signals:
1. **Lower neutrophil-recruiting chemokines, led by IL-8/CXCL8.** Patients who went on to have an
   irAE started with *lower* IL-8, CXCL2, CXCL6 and CXCL5. IL-8 is the only single cytokine that
   survives a Bonferroni correction.
2. **Higher Eotaxin-2/CCL24.** This is the largest weight in the model and barely correlated with
   the first signal (r = 0.11).

Low baseline IL-6 has been linked to irAEs before. Here IL-6 adds no information once the
neutrophil chemokines are accounted for, so it may be one member of a broader low-inflammation
pattern. All of this is hypothesis-generating, not a clinical test.

A paper describing this work is in preparation.

### Key terms

- **irAE (immune-related adverse event):** a side effect of checkpoint-inhibitor immunotherapy in
  which the immune system attacks healthy tissue (for example the colon, lungs, skin or thyroid).
  **Grade 2+** means moderate or worse on the standard CTCAE scale, often needing treatment such
  as steroids or a pause in immunotherapy.
- **Cytokines and chemokines:** small signalling proteins that immune cells use to communicate.
  Chemokines are the subgroup that directs immune cells to particular tissues.
- **ROC AUC:** how well a model ranks patients who had an irAE above those who did not. 0.5 is
  a coin flip and 1.0 is perfect ranking.
- **Cross-validation:** the model is trained on part of the data and scored on patients it has
  not seen, and this is repeated so that every patient is scored once. **Nested** cross-validation
  also keeps the tuning step away from the patients used for scoring.
- **PLS (partial least squares):** compresses the 40 correlated cytokines into a few components.
  Each component is a weighted sum of all 40, with the weights chosen to track the outcome. It is
  fitted only on the training patients in each split.
- **Calibration:** whether a predicted risk of, say, 70% matches the share of such patients who
  actually had an irAE.

---

## Data

- **Source:** Khan et al., *J Immunother Cancer* 2025
  ([doi:10.1136/jitc-2025-012414](https://doi.org/10.1136/jitc-2025-012414)); data on Zenodo
  ([10.5281/zenodo.17943391](https://zenodo.org/records/17943391), CC BY 4.0). Public, de-identified.
- **Modeling file:** [`research/ActionableData/Khan_workable.csv`](research/ActionableData/Khan_workable.csv):
  146 checkpoint-inhibitor patients × 40 baseline cytokines/chemokines, baseline ANA titer
  (+ missingness flag), gender, ethnicity, race, cancer type, drug.
- **Target:** `iraE_occurrence`. Grade 2+ irAE: 79 patients; Grade 0-1: 67.
- **Cohort:** patients treated with checkpoint inhibitors at a single institution (UT
  Southwestern) and followed prospectively by Khan et al. Cytokines were measured in plasma with
  a 40-plex chemokine panel. Only the pre-treatment sample is used here. 16 of the 162 patients
  had no baseline panel and were excluded.
- **Ethics:** this is a re-analysis of public, de-identified data released under CC BY 4.0. No
  new patient data were collected.

| Characteristic | All (n = 146) | Grade 2+ irAE (n = 79) | Grade 0-1 (n = 67) |
|---|---|---|---|
| Female | 52 (36%) | 27 (34%) | 25 (37%) |
| Lung cancer | 77 (53%) | 32 (41%) | 45 (67%) |
| Melanoma | 35 (24%) | 28 (35%) | 7 (10%) |
| Other cancers | 34 (23%) | 19 (24%) | 15 (22%) |
| PD-1/PD-L1 monotherapy | 122 (84%) | 63 (80%) | 59 (88%) |
| Ipilimumab-containing | 19 (13%) | 13 (16%) | 6 (9%) |
| PD-1/PD-L1 + other agent | 5 (3%) | 3 (4%) | 2 (3%) |
| Baseline ANA titer measured | 55 (38%) | 35 (44%) | 20 (30%) |

Counts (column %), from notebook 04, section 1b.

## Pipeline

Run the notebooks in this order. Each one is self-contained: notebooks 01-03 ask you to upload
`Khan_workable.csv`, and the baseline and feature-analysis notebooks load it from this repository.

| Step | Notebook | What it does |
|---|---|---|
| 1. Preprocessing | [`research/scripts/khan_jitc_2025_download.py`](research/scripts/khan_jitc_2025_download.py), commit history of `Khan_workable.csv` | Download the cohort, parse below-detection tokens, encode the target, drop 16 patients without the cytokine panel (162 → 146) |
| 2. Baseline | [`research/notebooks/irAE_00_baseline.ipynb`](research/notebooks/irAE_00_baseline.ipynb) | L2 logistic regression in a leakage-free pipeline, a from-scratch reimplementation as a check, then log-scaled cytokines, elastic net and gradient boosting |
| 3. Model panel | [`research/notebooks/irAE_01_model_panel.ipynb`](research/notebooks/irAE_01_model_panel.ipynb) | 20 classifier families plus a dummy baseline under one locked preprocessing and CV protocol |
| 4. Logistic variations | [`research/notebooks/irAE_02_logistic_variations.ipynb`](research/notebooks/irAE_02_logistic_variations.ipynb) | Grid of 4 cytokine strategies (RAW / COMPOSITE / PLS / COMPOSITE+PLS) × 2 transforms × 4 regularizations |
| 5. Nested CV | [`research/notebooks/irAE_03_nested_cv_finalists.ipynb`](research/notebooks/irAE_03_nested_cv_finalists.ipynb) | Evaluation of the four finalists with the regularization strength tuned in an inner loop, plus a bootstrap CI for the winner |
| 6. Feature analysis | [`research/notebooks/irAE_04_feature_analysis.ipynb`](research/notebooks/irAE_04_feature_analysis.ipynb) | What the final model uses: PLS weights and their stability, permutation importance, univariate tests |

The notebooks for steps 3-5 (`irAE_01`, `irAE_02`, `irAE_03`) are generated by
`build_irAE_01.py`, `build_irAE_02.py` and `build_irAE_03.py` in [`research/scripts/modeling/`](research/scripts/modeling/).
An earlier PLS-stability notebook, its script and the two CSVs it wrote are kept in
[`research/archive/`](research/archive/); the feature-analysis notebook (step 6) supersedes them.

## Results

All numbers below are copied from the saved notebook outputs.

**Baseline (step 2)**, 5-fold × 10-repeat stratified CV:

| Model | ROC AUC |
|---|---|
| L2 logistic regression, raw cytokines | 0.610 ± 0.086 |
| Same, log-scaled cytokines | 0.688 ± 0.077 |
| Elastic net (nested) | 0.685 ± 0.078 |
| HistGradientBoosting | 0.622 ± 0.100 |
| Tuned HistGradientBoosting + SelectK (nested) | 0.636 ± 0.096 |

For reference, predicting the majority class gives accuracy 0.541.

**Model panel (step 3):** 20 classifiers plus a stratified dummy baseline under one
locked pipeline, 5-fold × 10-repeat stratified CV; ranked by CV AUC as saved in the notebook:

| Model | AUC (CV mean ± std) | Accuracy (CV mean) | AUC (pooled out-of-fold) |
|---|---|---|---|
| Ridge-strong LR (C=0.01) | 0.695 ± 0.082 | 0.633 | 0.678 |
| Logistic Regression (elastic net) | 0.683 ± 0.083 | 0.628 | 0.653 |
| PLS-DA (2 components) | 0.679 ± 0.079 | 0.617 | 0.678 |
| LDA (shrinkage) | 0.675 ± 0.081 | 0.623 | 0.670 |
| Logistic Regression (L2, C=1.0) | 0.675 ± 0.078 | 0.617 | 0.687 |
| Linear SVM (C=0.1) | 0.665 ± 0.080 | 0.614 | 0.661 |
| Bagged Trees | 0.659 ± 0.088 | 0.633 | 0.650 |
| Random Forest | 0.656 ± 0.087 | 0.627 | 0.640 |
| Logistic Regression (L1, C=0.1) | 0.653 ± 0.088 | 0.612 | 0.622 |
| LightGBM | 0.649 ± 0.106 | 0.617 | 0.618 |
| RBF SVM (C=1.0) | 0.647 ± 0.096 | 0.604 | 0.580 |
| XGBoost | 0.641 ± 0.095 | 0.608 | 0.645 |
| AdaBoost | 0.637 ± 0.094 | 0.597 | 0.596 |
| Extra Trees | 0.632 ± 0.083 | 0.594 | 0.638 |
| MLP (32 units) | 0.629 ± 0.089 | 0.594 | 0.643 |
| Gradient Boosting | 0.629 ± 0.096 | 0.594 | 0.621 |
| HistGradientBoosting | 0.622 ± 0.093 | 0.601 | 0.601 |
| k-NN (k=15) | 0.604 ± 0.089 | 0.594 | 0.578 |
| Decision Tree (depth 4) | 0.579 ± 0.091 | 0.589 | 0.608 |
| Gaussian Naive Bayes | 0.575 ± 0.098 | 0.549 | 0.581 |
| Dummy (stratified) | 0.489 ± 0.091 | 0.499 | 0.497 |

Regularized linear and latent-variable models lead the panel; tree ensembles and boosting are lower.

**Logistic variations (step 4):** best configurations by CV AUC:

| Strategy | Transform | Regularization | AUC |
|---|---|---|---|
| COMPOSITE+PLS | log1p | L2, C=0.1 | 0.720 ± 0.093 |
| PLS | log1p | L2, C=0.1 | 0.719 ± 0.093 |
| RAW | log1p | L2, C=0.1 | 0.705 ± 0.083 |
| COMPOSITE | log1p | L2, C=0.1 | 0.687 ± 0.081 |

L1 on composite scores collapsed (AUC 0.475 ± 0.054).

**Nested CV (step 5):** C tuned in the inner loop; 5 outer folds:

| Strategy | Nested AUC |
|---|---|
| PLS (3 components) | 0.730 ± 0.113 |
| COMPOSITE+PLS | 0.729 ± 0.118 |
| RAW | 0.711 ± 0.110 |
| COMPOSITE | 0.710 ± 0.102 |

Winner (PLS, n=3): pooled out-of-fold AUC 0.716, bootstrap 95% CI [0.629, 0.796].

The repo contains four estimates for this same model; the most conservative ones are the best
summary:

| Estimate | Value |
|---|---|
| Nested CV, 5 outer folds | 0.730 ± 0.113 |
| Nested CV with the PLS component count also tuned | 0.722 ± 0.132 |
| Pooled out-of-fold, bootstrap 95% CI | 0.716 [0.629, 0.796] |
| 20 repeated fits (step 6) | 0.713 ± 0.095 |

![Out-of-fold ROC curve of the winning model](research/docs/figures/roc_nested_cv_winner.png)

**Feature analysis (step 6)**, across 20 fits (held-out AUC 0.713 ± 0.095). The model's logistic
regression gets three PLS components built from the 40 cytokines, plus baseline ANA titer (with a
missingness flag) and the one-hot-encoded clinical variables (sex, race, ethnicity, cancer type,
regimen).
- PLS component 1 carries the signal: coefficient +0.470 ± 0.074, positive in 20/20 fits,
  with 20 of 40 cytokine weights sign-stable.
- Largest component-1 weights: Eotaxin-2/CCL24 +0.378 (higher level → higher risk),
  IL-8/CXCL8 −0.353 and IL-6 −0.253 (lower level → higher risk), MCP-1/CCL2 +0.246.
- Permutation importance (mean drop in held-out AUC): IL-8/CXCL8 0.0474, Eotaxin-2/CCL24 0.0263,
  cancer group 0.0221, GCP-2/CXCL6 0.0195, IL-2 0.0166, baseline ANA titer 0.0159, IL-6 0.0149.
- Univariate tests: only IL-8/CXCL8 passes the Bonferroni threshold (p < 0.00125). Its median is
  7.03 in irAE patients vs 10.35 without irAE (p = 0.0002).

![Top 15 cytokine weights on PLS component 1](research/docs/figures/pls_component1_weights.png)

![Permutation importance, top 15 inputs](research/docs/figures/permutation_importance.png)

**Are the two signals independent?** This is an exploratory check on all 146 patients, without
cross-validation. The groups were defined *after* looking at the component-1 weights, so the
p-values are descriptive. Three scores were entered together in one unpenalized logistic
regression; each is the mean z-score of its log-transformed cytokines, scaled to 1 SD and oriented
so that higher means higher expected risk:

| Score | β per SD | p | AUC on its own |
|---|---|---|---|
| Low neutrophil chemokines (IL-8, CXCL2, CXCL6, CXCL5) | 0.478 | 0.018 | 0.644 |
| Low IL-6 / IL-1β | 0.183 | 0.351 | 0.597 |
| High Eotaxin-2/CCL24 | 0.604 | 0.003 | 0.647 |

- The neutrophil-chemokine and Eotaxin-2 scores each stay associated with irAEs when entered
  together, and they are nearly uncorrelated (r = 0.11).
- The IL-6/IL-1β score adds nothing once the chemokines are in. IL-6 correlates with IL-8
  (r = 0.62), and so does IL-1β (r = 0.56).
- Dropping CXCL5, which sits at the assay floor for 33.6% of patients, leaves the result
  essentially unchanged (neutrophil score β = 0.489, p = 0.022; Eotaxin-2 β = 0.630, p = 0.002).
- Using all five ELR⁺ chemokines (adding CXCL1, whose weight was near zero) weakens the
  neutrophil score (β = 0.395, p = 0.053). Eotaxin-2 is unchanged.
- Each signal alone gives an AUC of about 0.65, and the full model about 0.72. No single
  cytokine is enough.

**Eotaxin-2 in more detail** (notebook 04, section 7f; also exploratory):
- **On its own:** AUC 0.647 (bootstrap 95% CI 0.555-0.730).
- **Not explained by case mix:** the odds ratio per SD is 1.85 unadjusted and 1.81 (95% CI
  1.22-2.69) after adjusting for cancer group, regimen group and sex. Eotaxin-2 levels don't
  differ by cancer group (Kruskal-Wallis p = 0.53).
- **Specific to Eotaxin-2:** the other two eotaxins on the panel show nothing (CCL11 p = 0.79,
  CCL26 p = 0.68).
- **Only in one regimen group:** the difference is present in the 122 patients on PD-1/PD-L1
  monotherapy (median 138.3 vs 103.0 pg/mL, p = 0.001), but not in the 24 on ipilimumab-containing
  or combination regimens (p = 0.93). That subgroup is small.

### Calibration

Notebook 04, section 7h: out-of-fold predicted risks from stratified 5-fold cross-validation of
the final model.
- **Brier score 0.220,** against 0.248 for always predicting the overall irAE rate (lower is
  better).
- **Calibration-in-the-large −0.02:** the average predicted risk matches the average outcome.
- **Calibration slope 0.63 (95% CI 0.32-0.93):** the predictions are too spread out. Low
  predicted risks are too low and high ones too high, which is typical of a small sample. Any
  future use would need recalibration on new patients.

![Calibration plot](research/docs/figures/calibration.png)

## How this fits with published work

- **Cytokine panels so far have been modest.** In melanoma, the 11-cytokine CYTOX score reached a
  baseline validation AUC of 0.68 for severe irAEs (Lim et al., *Clin Cancer Res* 2019). A
  prospective pan-tumour study found that baseline cytokines did not predict irAEs, though
  on-treatment Th17/Th2 changes did (Kao et al., *J Clin Invest* 2024). This model's
  cross-validated AUC of about 0.72 is in the same range.
- **IL-6.** Low baseline IL-6 was linked to severe irAEs after ipilimumab (Valpione et al.,
  *J Transl Med* 2018). In a multicentre cohort, low IL-6 before the second cycle was a risk
  factor, but pre-treatment IL-6 was not (Les et al., *Front Immunol* 2025). Our data fit a
  "low baseline inflammation" pattern that IL-6 is one part of.
- **Eotaxins.** Higher baseline eotaxin (CCL11) was linked to irAEs in mesothelioma (Farooqi et
  al., *Front Immunol* 2024). Pre-treatment eosinophilia is associated with irAEs in non-small
  cell lung cancer (meta-analysis, Ganatra et al., *Semin Oncol* 2025). Here it is Eotaxin-2
  (CCL24), not CCL11, so the eotaxin family looks worth testing in other cohorts. We had no
  eosinophil counts to check whether that is the mechanism.
- **The source study.** Khan et al. (2025) built their predictive models on single-cell and
  mass-cytometry data (in-sample AUC 0.78-0.79), not on baseline cytokines. A plasma panel is far
  cheaper and simpler to run.

## Limitations

- **Small cohort:** 146 patients, so every estimate is wide. Fold-to-fold AUC standard
  deviations range from 0.077 to 0.132, larger than the gaps between the top models.
- **Model selection on the same data:** nested CV tunes only the regularization strength. The
  feature strategy, the log transform and the number of PLS components were chosen from screens
  on the same 146 patients, and the winner is the best of four strategies on the same folds, so
  the estimates above are likely somewhat optimistic.
- **No external validation:** all results are internal cross-validation on a single public
  dataset; cohort quirks (site, assay batch, case mix) can't be separated from real signal.
- **Excluded patients:** 16 patients without a baseline cytokine panel were dropped, and 13 of
  them had a Grade 2+ irAE, so the analysed cohort is not a random subset.
- **ANA titer is often missing, and not at random:** it is missing for 91 of 146 patients (62%;
  median-imputed, with a missingness flag). It was measured in 44% of the irAE group but only 30%
  of the others, so the flag may partly reflect how patients were followed.
- **Observational, one time point:** the cohort was followed prospectively, but this is a
  re-analysis. Associations are not causal, and baseline cytokines are one snapshot.
- **Detection limits:** several cytokines sit at the assay's detection floor for many patients.
  For ENA-78/CXCL5, 44% of values were flagged below the detection limit in the source data, and
  33.6% of patients had no reported value and sit at the imputed floor. Their values partly record
  whether the cytokine was detectable at all.
- **Calibration:** predicted risks are too extreme (slope 0.63), so the raw probabilities should
  not be read at face value.
- **Missing predictors:** the dataset has no age, blood counts (for example neutrophil or
  eosinophil counts) or tumour response, all of which matter in other studies.
- **Re-analysis, not replication:** Khan et al. (2025) analysed this same dataset, so agreement
  with their conclusions is not independent confirmation.
- **Not a clinical tool:** this is a student research prototype.

## Repository layout

Everything except this README and the license lives in [`research/`](research/):

```
README.md                      this page
LICENSE                        MIT license for the code
research/
  ActionableData/              modeling-ready data (Khan_workable.csv) and dataset figures
  notebooks/                   analysis notebooks, steps 2-6
  scripts/                     data download scripts; scripts/modeling/ builds the step 3-5 notebooks
  archive/                     superseded PLS-stability notebook, script and CSVs
  datasets/                    other public datasets assembled for future work (FAERS, cBioPortal, Chowell 2021)
  docs/                        project background, original research plan, README figures
  requirements.txt             Python packages used (pip install -r research/requirements.txt)
.claude/                       instructions for the AI coding assistant (original project plan)
```

## How this was built

Vishnu developed this project with a research mentor through Inspirit AI and used AI coding
assistants (Claude Code) to help write code and documentation; the `.claude/` folder holds
those assistant instructions. The modeling choices, results and limitations are documented
in the notebooks so each step can be checked and re-run.

The original project plan (an irAE severity model using FDA FAERS reports) is in
[`research/docs/project_background.md`](research/docs/project_background.md).

## Acknowledgements

Thanks to Vishnu's Inspirit AI research mentor for guidance, and to Khan et al. and UT
Southwestern for making the cohort data public.

## How to cite

Srikant V. *Predicting immune-related adverse events from baseline cytokines* (code and analysis).
GitHub, 2026. https://github.com/vishnusrikant/ImmunoTherapy

## License

Code: [MIT](LICENSE). Data: the Khan et al. cohort is CC BY 4.0 (see below); other datasets in
`research/datasets/` keep their original terms.

## Data citation

- Paper: Khan S, Malladi VS, von Itzstein MS, et al. Innate and adaptive immune features associated with immune-related adverse events. *J Immunother Cancer* 2025;13(9):e012414. [doi:10.1136/jitc-2025-012414](https://doi.org/10.1136/jitc-2025-012414)
- Dataset: Khan S, Gerber D, Liu Y. *Innate and adaptive immune features associated with immune-related adverse events* [dataset]. Zenodo, 15 December 2025. [doi:10.5281/zenodo.17943391](https://doi.org/10.5281/zenodo.17943391). CC BY 4.0.

## References

- Lim SY et al. Circulating cytokines predict immune-related toxicity in melanoma patients receiving anti-PD-1-based immunotherapy. *Clin Cancer Res* 2019;25:1557-1563. [doi:10.1158/1078-0432.CCR-18-2795](https://doi.org/10.1158/1078-0432.CCR-18-2795)
- Kao CJ et al. Immune-related events in individuals with solid tumors on immunotherapy associate with Th17 and Th2 signatures. *J Clin Invest* 2024;134:e176567. [doi:10.1172/JCI176567](https://doi.org/10.1172/JCI176567)
- Valpione S et al. Sex and interleukin-6 are prognostic factors for autoimmune toxicity following treatment with anti-CTLA4 blockade. *J Transl Med* 2018;16:94. [doi:10.1186/s12967-018-1467-x](https://doi.org/10.1186/s12967-018-1467-x)
- Les I et al. Low rather than high interleukin-6 levels are associated with immune-related adverse events in cancer patients treated with immune checkpoint inhibitors. *Front Immunol* 2025;16:1677778. [doi:10.3389/fimmu.2025.1677778](https://doi.org/10.3389/fimmu.2025.1677778)
- Farooqi SJ et al. Serum cytokines as a biomarker for immune checkpoint inhibitor toxicity in patients with pleural mesothelioma. *Front Immunol* 2024;15:1480183. [doi:10.3389/fimmu.2024.1480183](https://doi.org/10.3389/fimmu.2024.1480183)
- Ganatra N et al. Pretreatment eosinophilia as a biomarker for adverse outcomes in non-small cell lung cancer patients receiving immune checkpoint inhibitors: a systematic review and meta-analysis. *Semin Oncol* 2025;52:152431. [doi:10.1016/j.seminoncol.2025.152431](https://doi.org/10.1016/j.seminoncol.2025.152431)
- Khan S et al. Innate and adaptive immune features associated with immune-related adverse events. *J Immunother Cancer* 2025;13:e012414. [doi:10.1136/jitc-2025-012414](https://doi.org/10.1136/jitc-2025-012414)
