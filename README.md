# Quantum-kernel SVM vs. classical SVM

An educational benchmark comparing a Qiskit quantum fidelity-kernel SVM with a tuned classical RBF-SVM on the Breast Cancer Wisconsin Diagnostic dataset bundled with scikit-learn.

> **Scope:** This is a machine-learning teaching project, not a medical device or clinical decision tool.

## Why this project

Quantum-machine-learning demos often stop after one accuracy value. This project asks whether a small quantum feature map improves on a strong classical kernel when the data, outer split, SVM learner, and tuning protocol are controlled.

It applies the IBM Quantum Machine Learning course topics of data encoding, quantum kernels, circuit execution, finite-shot effects, and hardware-aware validation.

## Main result

The reportable evaluation is a leakage-safe repeated stratified holdout benchmark. Every scaler is fit only on the relevant training partition; quantum feature-map and SVM hyperparameters are selected inside cross-validation; the outer test partition is not used during preparation or tuning.

| Model | Accuracy (mean ± SD) | Balanced accuracy (mean ± SD) | Malignant recall (mean ± SD) | Malignant F1 (mean ± SD) |
|---|---:|---:|---:|---:|
| Classical RBF-SVM | 0.936 ± 0.016 | 0.928 ± 0.017 | 0.899 ± 0.030 | 0.913 ± 0.021 |
| Quantum-kernel SVM | 0.927 ± 0.017 | 0.920 ± 0.019 | 0.889 ± 0.033 | 0.902 ± 0.023 |

Across 30 repeated, stratified 70/30 splits, the mean per-split accuracy difference was **−0.008** (quantum minus classical). Quantum won 3 splits, tied 8, and trailed in 19.

**Interpretation:** these small quantum feature maps did not improve this low-dimensional tabular task. This is a useful null result, not evidence that quantum kernels are generally ineffective. It is also not a formal significance claim: the repeated holdout test sets overlap, so split-level scores are correlated.

## What is compared

| Aspect | Classical model | Quantum model |
|---|---|---|
| Learner | SVC | SVC with a precomputed kernel |
| Similarity | RBF kernel | State-fidelity kernel |
| Tuning | C and gamma | feature map, encoding scale, and C |
| Evaluation | identical outer splits | identical outer splits |

The quantum kernel embeds a two-feature observation into either a Z or ZZ feature map and evaluates fidelity between the resulting states. The default result uses exact statevector simulation. It does not demonstrate a computational advantage or hardware speedup.

## Additional analyses

The notebook includes a leakage-safe main split and 30-split descriptive stability analysis; malignant-class recall and F1; learning curves and a qubit/PCA exploratory sweep; finite-shot emulation and a limited real-hardware kernel check; logistic-regression and random-forest context baselines; and an analytic periodic-kernel control.

The periodic control reproduces the non-entangling Z feature-map kernel to numerical precision, showing that this part of the quantum map has a direct classical formulation.

### Hardware result

Twelve overlap circuits were executed on IBM ibm_fez with 2,000 shots each. Their mean absolute kernel error was 0.0200, versus a shot-noise-only expectation of 0.0054; the mean signed error was −0.0150. This indicates additional device noise for these shallow circuits.

This validates selected kernel entries only. A full kernel evaluation would require about 147,061 distinct entries for the main split, or roughly 147 million circuit shots at 1,000 shots per entry; it is not an end-to-end hardware training result.

## Run locally

    python -m venv .venv
    .venv\Scripts\activate
    pip install -r requirements.txt
    jupyter notebook qml_vs_classical_svm.ipynb

For Google Colab, upload the notebook and uncomment the installation cell once.

Run Sections 1–3 first, then Section 13 onward. The 30-split benchmark is deliberately expensive; use 5 splits as a smoke test, 10–20 for a practical rerun, or 30 to reproduce the committed descriptive summary.

## Reproducibility and limitations

* The dataset has 569 examples and only two features in the main comparison. It is deliberately small enough to plot and simulate.
* It is a teaching dataset; its performance metrics have no clinical validity.
* The exploratory sections before Section 13 should not be used as final benchmark evidence because their preprocessing was fitted before the split.
* The 30 repeated test partitions overlap, so their mean and standard deviation are descriptive—not independent samples for naive statistical tests.
* Only RBF-SVM and a small set of supporting classical controls are assessed; this is not a universal baseline study.
* Real-device results test only 12 selected kernel entries, not a full hardware kernel matrix.

## Resume-safe description

> Built a leakage-safe Qiskit quantum-kernel SVM benchmark for breast-cancer classification; re-tuned quantum and RBF kernels across 30 stratified splits, analysed finite-shot/device noise and periodic-kernel equivalence, and found no evidence of a quantum improvement on low-dimensional tabular data.

## References

* [IBM Quantum Learning — Quantum Machine Learning](https://quantum.cloud.ibm.com/learning/en/courses/quantum-machine-learning)
* Wolberg, Street, and Mangasarian, Breast Cancer Wisconsin (Diagnostic) dataset; distributed with scikit-learn.
* Havlíček et al., Supervised learning with quantum-enhanced feature spaces, Nature 567 (2019).
