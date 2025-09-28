# Algorithms and Models for Smart Cities — Assignment 1
**Name:** YOUR NAME
**Course / Term:** Fall 2025  
**Due date:** 09/02/2025

> Reminder: Submit your **PDF report** and the **four notebooks** (`problem1.ipynb` ... `problem4.ipynb`) separately. Do not zip. Do not include absolute file paths.

---

## Problem 1 — NYC Taxi (30 pts)
- **Data & Cleaning:** Briefly describe schema, filters (October 2012), and any issues.
- **Outlier Strategy:** Explain IQR approach (bounds you obtained) and rationale.
- **Plots:** Pickup/dropoff (Oct 29 & 30), daily trip histogram, PDF/CDFs, scatter matrix (variables chosen).
- **Findings:** Comment on patterns; note **Hurricane Sandy** (landfall Oct 29, 2012) and observed changes.

## Problem 2 — Bayesian Inference (10 pts)
- **Assumptions:** Prior P(X=+) = 0.005; conditional independence of tests given X.
- **Hand-written Derivation:** Include a scanned/embedded derivation for one case (e.g., t1=+, t2=+).
- **Results:** Present the four posterior probabilities with brief interpretation.

## Problem 3 — Naive Bayes (30 pts + 10 bonus)
- **Approach:** Train/test split (70/30), classifier(s) used, handling of sparse format.
- **Results:** Metrics (accuracy, precision, recall, F1), confusion matrix.
- **Difficulties & Fixes:** Any parsing/class imbalance/sparsity issues and how you addressed them.
- **[Bonus]** Document your custom NB and compare to scikit-learn.

## Problem 4 — Bike Sharing KNN (30 pts)
- **Labeling:** How you chose thresholds (tertiles by default) and why.
- **Features:** Variables included/excluded; justify exclusion of leakage variables.
- **Model & Eval:** KNN setup (k, scaling), metrics, class balance.
- **Insights:** Interesting patterns (e.g., weather/seasonality), limitations, next steps.

---

### Appendix
- Environment info (Python, library versions).
- Any runtime caveats or hardware notes.