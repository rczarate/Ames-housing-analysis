# Ames Housing: Exploratory Analysis, Model Selection, and Validation

**Real Ames Housing data — not synthetic.** This portfolio revisits my Stats 191 regression project using the original dataset described by Dean De Cock (2011): **2,930 property transactions and 82 raw fields**. The analysis is grounded in my original project write-up and model specifications, but this is a refreshed, reproducible workflow on the full raw dataset. It is **not** a claim that the original 2,000-row working sample, fitted coefficients, or conclusions have been exactly replicated.

## Research questions
- Which property characteristics are associated with sale price?
- How do bedrooms, lot size, and presence of a pool relate to price after adjustment?
- How do AIC and BIC model selection, interaction terms, diagnostics, and cross-validation inform model choice?

## Notebooks (run in order)
1. `01_Data_Preparation.Rmd` — load all 82 original fields, explore missingness, descriptive statistics, plots, correlations, pairwise relationships, and construct modeling variables.
2. `02_Exploratory_Housing_Analysis.Rmd` — baseline and expanded regression, nested-model ANOVA, AIC/BIC stepwise selection, Bonferroni p-value adjustments, interactions.
3. `03_Regression_and_Diagnostics.Rmd` — residual plots, Cook's distance, sensitivity analyses, Bonferroni intervals, and five-fold CV.

## Run
Open the folder as an RStudio project or set your working directory to this folder. Install `AmesHousing`, `dplyr`, `ggplot2`, `knitr`, and `rmarkdown` from CRAN. Knit the three notebooks **in order**. The first notebook obtains the actual raw dataset from the `AmesHousing` R package (`ames_raw`), so no synthetic CSV or private dataset is needed. It saves local intermediate RDS files under `data/`.

## Methodological notes
- The full 82-field dataset is loaded and explored; a **prespecified subset** of predictors is used in fitted models to avoid unwieldy categorical expansions and ensure the original focal research questions remain interpretable.
- Complete-case analysis changes the sample size; missingness may not be random.
- Stepwise searches and coefficient p-values are exploratory. Five-fold CV is non-nested, so it does not fully correct for selection optimism.
- The original report removed influential cases; this revision retains observations in the primary model and compares a sensitivity fit.
- The historical report included a 2,000-row working sample and results specific to that sample. Those estimates should not be compared directly with these notebooks.
- Original research materials also contain some conflicting statements about pool significance and confidence intervals; this version reports new estimates rather than silently reproducing those claims.

## Data attribution
De Cock, D. (2011). *Ames, Iowa: Alternative to the Boston Housing Data as an End of Semester Regression Project*. Journal of Statistics Education, 19(3). Data distributed through the CRAN `AmesHousing` package. See `https://cran.r-project.org/package=AmesHousing`.

## What this expanded revision preserves from the original project
- Pairwise plots, univariate R-squared screening, and correlations used to inform the first candidate model.
- The three focal terms (lot area, above-grade bedrooms, and a binary pool indicator) are forced into AIC/BIC candidate models.
- Nested-model ANOVA, Bonferroni-adjusted p-values, two-way and three-way interaction comparisons, and a table of focal coefficients across specifications.
- Cook's distance and sensitivity fits, Bonferroni-adjusted confidence intervals, and five-fold cross-validation.

## Boundaries and reproducibility
The notebook **does not** reproduce every historical stepwise search or the original 2,000-row subset. Full-data complete-case fits may differ materially. The original final equation included multiple interaction terms; this portfolio tests a transparent, selected subset. The five-fold CV evaluates two stable, fixed main-effects formulas, not the selected three-way interaction model, and is not nested selection CV. Rare pool cases require special caution.

Run notebooks sequentially in a clean R session. This package was structurally checked, but a full knit against CRAN-installed R packages has not been verified in this environment.
