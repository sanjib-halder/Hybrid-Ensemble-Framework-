[README.md](https://github.com/user-attachments/files/29714301/README.md)
# Supplementary Material

## A Hybrid Ensemble Framework for Cost-Optimised Demand Forecasting in Fresh Produce Retail

---

## Overview

This repository contains the complete experimental code accompanying the paper, organised into four self-contained Jupyter notebooks. Each notebook saves outputs to a structured results directory so downstream notebooks can load them without rerunning earlier stages.

---

## Repository Structure

```
project/
├── dataset/          # Raw data files (see Data Availability)
│   ├── annex1.csv    # Product catalogue with loss rates
│   ├── annex2.csv    # Daily point-of-sale records (see note below)
│   ├── annex3.csv    # Daily wholesale prices
│   └── annex4.csv    # Item-level loss rate estimates
├── notebooks/
│   ├── 01_phase1_baseline.ipynb
│   ├── 02_phase2_week1_xgboost.ipynb
│   ├── 03_phase2_week2_ensemble.ipynb
│   └── 04_sensitivity_analysis.ipynb
├── results/          # Generated outputs (phase1/, phase2/, sensitivity/)
├── figures/          # Paper figures (PDF, 300 DPI)
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

---

## Notebook Descriptions

### 01 — Phase 1: Baseline Model Benchmarking

**Covers:** Data loading, feature engineering, K=5 rolling window CV, eight model training and evaluation (Naïve-1, Naïve-7, Linear Regression, XGBoost, LightGBM, CatBoost, LSTM), Diebold–Mariano testing (28 pairs, Holm–Bonferroni), business cost simulation, Pareto frontier. Reproduces Tables 4–6, 9 and Figure 2.

**Runtime:** 8–12 minutes (LSTM dominates).

### 02 — Phase 2 Week 1: XGBoost Optimisation

**Covers:** Bayesian hyperparameter optimisation (Optuna, 100 trials), asymmetric loss function (20:1 ratio), business adjustment heuristic (×1.1905), quantile regression (P10/P50/P90, PICP/PINAW). Reproduces Table 7 and Figure 3.

**Runtime:** 15–25 minutes (Bayesian search dominates).

### 03 — Phase 2 Week 2: Ensemble Strategies

**Covers:** Weighted ensemble (Optuna, max weight ≤ 40%), stacking ensemble (LightGBM meta-learner), hybrid business-aware ensemble, cross-window validation (3 folds). Reproduces Table 8.

**Runtime:** 20–35 minutes (weight optimisation dominates).

### 04 — Sensitivity Analysis

**Covers:** Cost reduction robustness across ratios 5:1–20:1. Loads saved predictions — no retraining required. Reproduces Table 10 and Figure 4.

**Runtime:** Under 2 minutes.

---

## Installation

All experiments were conducted with Python 3.9.6.

**Step 1 — Clone the repository:**
```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

**Step 2 — Create and activate a virtual environment:**
```bash
python -m venv venv
source venv/bin/activate    # macOS / Linux
venv\Scripts\activate       # Windows
```

**Step 3 — Install dependencies:**
```bash
pip install -r requirements.txt
```

**Step 4 — Place dataset files in the `dataset/` directory:**

Annexes 1, 3, and 4 are included in the repository. Download the full `annex2.csv` from the Kaggle link in the Data Availability Statement and place it in the `dataset/` folder. The sample file `annex2_sample.csv` is for reference only and is insufficient to reproduce the full results.

**Step 5 — Launch Jupyter and run notebooks in order (01 → 02 → 03 → 04):**
```bash
jupyter notebook
```

Do not restart the kernel between cells within a notebook.

---

## Reproducibility

All experiments use a fixed global random seed (`SEED = 42`) applied to NumPy, PyTorch, XGBoost, LightGBM, CatBoost, and Optuna. Minor numerical differences (< 0.001 in R²) may arise on different hardware due to floating-point non-determinism in multi-threaded tree building. All qualitative conclusions are unaffected. No hardcoded absolute paths are used — the pipeline runs correctly on any machine provided the repository structure is preserved.

---

## Data Availability Statement

The dataset used in this study is publicly available on Kaggle (yapwh1208, 2023) at https://www.kaggle.com/datasets/yapwh1208/supermarket-sales-data. It consists of four files from a Chinese supermarket chain covering 2020–2023: product catalogue (Annex 1), daily point-of-sale records (Annex 2), daily wholesale prices (Annex 3), and item-level loss rates (Annex 4). Annexes 1, 3, and 4 are included in the repository. Annex 2 exceeds GitHub's file size limit and is represented by a 100-row sample (`annex2_sample.csv`); the full file must be downloaded from Kaggle before running the notebooks.

---

## Key Results

| Model / Strategy | Demand R² | Cost/Window (RMB) | vs. XGBoost |
|---|---|---|---|
| Naïve-1 (baseline) | 0.4234 ± 0.0803 | — | — |
| XGBoost Phase 1 (benchmark) | 0.7427 ± 0.0192 | 3,950 | Reference |
| LSTM Phase 1 | 0.7541 ± 0.0274 | 4,265 | +7.9% |
| Weighted ensemble | 0.7381 | 2,452 | −37.9% |
| Stacking ensemble | 0.7496 | 3,150 | −20.3% |
| **Hybrid ensemble (proposed)** | **0.7068** | **2,122** | **−46.3%** |

The central finding: the stacking ensemble, despite the highest R² among ensembles (0.7496), incurs the highest per-window cost (RMB 3,150) — confirming that accuracy-optimal combination is not cost-optimal under asymmetric inventory costs. The hybrid ensemble costs 48.5% less than the stacking ensemble despite its lower R².

---

## Cost Simulator

**Phase 1** (Table 6): three-component simulator Ct = Ch + Cs + Cw (ch = 0.10, cs = 2.00, cw = 1.50 RMB/kg).

**Phase 2 and sensitivity analysis** (Tables 7, 8, 10): two-component simulator Ct = Ch + Cs applied directly to forecast and actual demand. See Section 3.3.3 of the paper.

---

## Citation

This paper is currently under review. If you use this code, please cite using the following placeholder and update upon publication:

```
S. Halder, S. K. Ghosh, B. Sarkar (2026, under review). "A Hybrid Ensemble Framework for
Cost-Optimised Demand Forecasting in Fresh Produce Retail." Ain Shams Engineering Journal.
```

Dataset citation:

```
yapwh1208 (2023). Supermarket Sales Data: Sales Data of Vegetables in Supermarket.
Kaggle. https://www.kaggle.com/datasets/yapwh1208/supermarket-sales-data
```

---

## Contact

Correspondence regarding this code should be directed to the corresponding author as listed in the paper.
