# Academic Characteristics of Public and Private Universities

## Overview

This project investigates whether academic characteristics can distinguish public and private universities in the United States, using random forest classification and nonparametric density estimation.

The analysis focuses on three research questions:

- Which academic and admissions characteristics are most informative in distinguishing public and private institutions?
- Does feature reduction improve classification performance?
- How do the marginal and joint distributions of academic characteristics differ between institution types?

This repository is based upon my individual contribution to an ST494 Statistical Learning group project at Wilfrid Laurier Univesity, the analysis was subsequently extended to improve its experimental design and reproducibility.

## Data and Feature Engineering

The dataset contains 1,302 US universities and was obtained from the Carnegie Mellon University statistical data archive.

Missing SAT and ACT observations motivated the construction of standardized composite test-score measures, allowing information from both examinations to be incorporated into a common feature set.

The engineered predictors include:

- Standardized composite test scores.
- Standardized first and third quartile test-score proxies.
- Interquartile test-score range proxy.
- Admission acceptance proportion.
- Enrollment yield.
- Percentage of incoming students from the top 10% and 25% of their high school class.
- Graduation rate.

## Methodology

### Random Forest Classification

Two random forest models were investigated: a full model containing nine academic predictors and a reduced model containing five.

Variable importance, predictor correlations and data availability informed feature selection. The number of candidate predictors at each split (`mtry`) was selected by minimizing out-of-bag classification error.

The corrected experiment evaluates both models on an identical held-out sample, with preprocessing and hyperparameter optimization restricted to the training data.

### Kernel Density Estimation

Univariate kernel density estimates were constructed to examine differences in individual predictors between public and private universities.

Bivariate kernel density estimates were subsequently evaluated on common grids with shared bandwidths to investigate differences in joint distributions.

The resulting density contrast is defined as the estimated private-school density minus the estimated public-school density.

## Results

### Model Comparison

| Model | Training Size | Test Size | Selected mtry | Test Error |
|---|---:|---:|---:|---:|
| Original full model | 540 | 135 | 4 | 21.48% |
| Original reduced model | 695 | 174 | 3 | 19.54% |
| Corrected full model | 540 | 136 | 2 | 19.85% |
| Corrected reduced model | 540 | 136 | 2 | 22.06% |

The original analysis suggested that feature reduction improved classification performance. However, when both models were evaluated on identical observations, this improvement did not persist.

A paired exact comparison yielded a p-value of 0.629, providing insufficient evidence of a difference in classification error.

Both corrected models outperformed the majority-class baseline error of 35.29%.

### Graduation Rate

Graduation rate was the strongest predictor according to permutation importance in both corrected random forest models. Private universities exhibited a distribution shifted toward higher graduation rates, although considerable overlap remained between the two classes.

![Graduation rate density](results/figures/corrected-density-2.png)

### Joint Distribution of Academic Characteristics

Bivariate density estimation reveals differences in the joint distribution of graduation rates and incoming students' high school academic standing.

Higher graduation rates combined with intermediate-to-high proportions of students from the top quarter of their high school class exhibited greater private-school density.

![Graduation rate and academic standing](results/figures/corrected-bivariate-1.png)

The relationship between test-score dispersion and admission acceptance proportions also varies across institution types.

![Test score range and acceptance proportion](results/figures/corrected-bivariate-8.png)

Red regions indicate higher private-school density, while blue regions indicate higher public-school density.

## Methodological Refinements

The original coursework results were reproduced before conducting the revised analysis.

Subsequent refinements included training-only preprocessing, consistent held-out samples, improved missing-value handling and common evaluation grids for bivariate density estimation.

The revised model comparison illustrates the importance of controlling evaluation samples when assessing the effect of feature selection.

## Limitations

- Complete-case selection may limit generalization to the full university population.
- Composite SAT/ACT quartiles are constructed proxies rather than observed combined-score quartiles.
- Kernel density contrasts describe class-conditional distributions rather than causal relationships or posterior classification probabilities.
- The analysis uses a single held-out split of a previously explored historical dataset.

## Reproduction

Obtain the original dataset using the instructions in [data/README.md](data/README.md).

Install the required R packages:

```r
install.packages(c("MASS", "dplyr", "randomForest", "knitr", "rmarkdown"))
```

With R and Pandoc installed, render the analysis from the project directory:

```r
rmarkdown::render("analysis.Rmd")
```

The R Markdown document reproduces both the original coursework analysis and the corrected experiment, including model evaluation, variable importance, hyperparameter selection and density estimation.

All four reported classification errors and the associated figures were reproduced in a clean project copy. The verified R environment and package versions are documented in the analysis.

## Technologies

R · randomForest · MASS · dplyr · R Markdown