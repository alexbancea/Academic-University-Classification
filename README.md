# Academic variables and public/private university status

This repository contains **my individual contribution** to a group **ST494
Statistical Learning** coursework project: *Relating Academic Variables to the
Public-Private Indicator* and **Appendices A–E**. Only notebook cells 0–31 were
used; no teammate implementation from cells 32 onward or student IDs are included.

The analysis demonstrates **feature engineering with missing data**, **random
forest variable selection**, **OOB hyperparameter optimization**, and **univariate
and bivariate kernel density estimation**. It relates SAT/ACT summaries,
admissions, high-school standing and graduation rates to university type.

## Statistical findings

**Original coursework:** feature engineering combined incomplete SAT/ACT summaries;
random forest importance and correlations motivated a five-feature model; KDEs
explored differences between public and private schools.
**Later corrected analysis:** this repository first reproduces that contribution,
then repairs its preprocessing, comparison design and KDE calculations. Corrected
findings below are a subsequent reanalysis, not results claimed in the original submission.

Graduation rate is the strongest overall permutation-importance feature in both
corrected forests. Its private-school density is shifted toward higher rates,
although the distributions overlap substantially. This describes the historical
complete-case training sample; it does not establish an institutional-type effect.

![Corrected graduation-rate densities for public and private training schools](results/figures/corrected-density-2.png)

The graduation-rate/top-of-class surface separates regions of the **joint
distributions**: public density is higher around lower graduation rates, while
private density is higher around higher rates and intermediate-to-high shares
of students from the top quarter of their high-school class. A joint-density
contrast is not a conditional or causal effect of either variable.

![Corrected private-minus-public joint density for high-school standing and graduation rate](results/figures/corrected-bivariate-1.png)

The test-range/acceptance surface shows that the relationship is not a simple
ranking of academic selectivity: near a test-range proxy of two, private density
is higher around acceptance proportions near 0.85, while public density is higher
around 0.6. **Higher acceptance proportion means less selective admissions.**
The range is a constructed SAT/ACT proxy, not a measured combined-score IQR.

![Corrected private-minus-public joint density for test-range proxy and acceptance proportion](results/figures/corrected-bivariate-8.png)

All plots above use only the 540 corrected training schools. Red indicates
higher private density, blue higher public density, and white approximately zero.
These are class-conditional density differences, not posterior probabilities or
formal evidence of interactions. Gaussian boundary bias remains, including
smoothing beyond the possible range of percentages. The 676-school complete-case
cohort includes 215/470 public and 461/832 private schools in the source, so
missingness-related selection also limits generalization.

## Original versus corrected model comparison

The original CMU data were recovered from an Internet Archive snapshot and
verified before corrections. Both original errors, OOB-search vectors and all
56 saved importance entries reproduce to their displayed precision.

| Analysis | Training schools | Test schools | Selected mtry | Test errors |
| --- | ---: | ---: | ---: | ---: |
| Original full, nine features | 540 | 135 | 4 | 29/135 = **21.48%** |
| Original reduced, five features | 695 | 174 | 3 | 34/174 = **19.54%** |
| Corrected full | 540 | 136 | 2 | 27/136 = **19.85%** |
| Corrected reduced | 540 | 136 | 2 | 30/136 = **22.06%** |

The original errors used different samples. Corrected models share training
schools and one test set (48 public, 88 private). Their 95% binomial error
intervals are 13.51–27.55% / 15.41–29.97%; the majority-class baseline is 35.29%.
The paired exact comparison gives p = 0.629: **the claim that feature reduction
improves performance is not supported by this comparison.**

The corrected test set is excluded from scaling, tuning, importance and KDEs.
The dataset and reduced feature set were already studied in the coursework,
so this is not external validation. Changes from original to corrected results
combine several fixes and a changed split, not the isolated effect of one fix.

## Reproduce

The publication consists of `README.md`, `analysis.Rmd`, `.gitignore`,
`data/README.md` and `results/figures/`. No helper scripts are needed.

1. Obtain `data/usnews.data` using the archived source and checksum in
   [data/README.md](data/README.md). The raw data are not redistributed; the archived notice does not grant general
   redistribution rights. Review its terms before obtaining a copy.
2. Use R and Pandoc (bundled with RStudio). From the project root:

```r
install.packages(c("MASS", "dplyr", "randomForest", "knitr", "rmarkdown"))
rmarkdown::render("analysis.Rmd")
```

The Rmd first runs the unchanged historical methodology, then the corrected
analysis, and includes importance tables, OOB results, confusion matrices,
uncertainty, data-quality diagnostics and `sessionInfo()`. Run it in order.
Original split/tuning seeds 2020/9 are preserved. Corrected final forests use an
explicit seed 9, 500 trees, and OOB searches over all available `mtry` values;
lowest `mtry` breaks a tie. Packages are not installed during rendering.

Verified with R 4.6.1, MASS 7.3-65, dplyr 1.2.1, randomForest 4.7-1.2,
knitr 1.52 and rmarkdown 2.32. Different RNG/package versions may change results. A clean source-only project
copy, supplied separately with the checksum-verified input, was rendered in a
fresh `Rscript --vanilla` process with these installed dependencies. It reproduced
all four error counts and regenerated all 30 figures without original group
files, cached outputs or verification code inside the project copy.

## Corrections and remaining limitations

All six approved corrections are implemented in the corrected section:

| Issue | Implemented change |
| --- | --- |
| Summed SAT/ACT scores | Average available standardized scores; keep NA when neither is observed. |
| Separate KDE grids | Shared 100×100 evaluation grids, shared bandwidth vectors, symmetric color keys. |
| Lost first observation | Import with `header = FALSE`; restore Alaska Pacific University. |
| Nested missingness checks | Convert `*` first, compare missingness masks, and require paired quartile endpoints. Also remove the ACT-column typo. |
| Pre-split standardization | Estimate means/SDs only from the 540 training schools. |
| Different evaluation samples | Freeze the common 676-school eligible cohort and split once; fit both models on the same 540 schools and evaluate on the same 136. |

The original import has 1,301 rows; corrected import has 1,302. The archive agrees
with all 120 visible raw sample values, displayed engineered values, six saved
missingness counts, SAT/ACT correlations, the 675-school original full cohort,
both OOB-search vectors and all 56 importance entries. See the data README for
the exact checks and provenance. All five corrected quartile checks pass.

SAT marginal-quartile sums remain **proxies**, not actual combined-score
quartiles. Three raw enrollment yields exceed one and one graduation rate
exceeds 100%; these are flagged and retained, not silently capped. Complete-case
selection limits generalization; the Rmd reports eligibility by class. Importance
is not significance, correlated features can share importance, and single-split
intervals do not capture selection variability. Acceptance proportion measures
inverse selectivity; enrollment yield is only a proxy for desirability.

## Figures, appendices and publication scope

Commit only the **15 corrected PNGs** in `results/figures/` (five univariate,
ten bivariate). The original 15 plots are regenerated by the Rmd as ignored
`reproduced-*` files; their heatmaps preserve the different-grid defect solely
for auditing. No invalid historical heatmap is displayed in this README.

Corrected univariate KDEs use pooled Sheather–Jones bandwidths. Bivariate KDEs
share 100×100 grids and diagonal normal-reference bandwidths based on robust
pooled scales and the smaller class sample size. Bandwidth sensitivity checks
retain 95.7–99.8% sign agreement in the defined non-negligible-difference region.
These checks assess smoothing sensitivity, not inferential significance.

Appendix A is the original importance table; B the five densities; C, D and E
are bivariate pairs 8, 1 and 2. All corresponding code remains in `analysis.Rmd`.

The original notebook/PDF, private backups, teammate code, student IDs, raw or
converted data, verification tools, caches and rendered HTML are excluded.
Dataset provenance and the restrictive source notice are documented in
[data/README.md](data/README.md); no data redistribution permission is claimed.
No Git repository has been initialized and nothing has been published.
