# 🫀 Cardiotocographic Data — Exploratory Data Analysis

A comprehensive Exploratory Data Analysis (EDA) of the Cardiotocographic (CTG) dataset, which contains fetal heart rate (FHR) and uterine contraction features recorded during labor. The goal is to uncover patterns, identify clinical signals, and understand the dataset structure through statistical summaries and visualizations.

---

## 📁 Repository Structure

```
├── Cardiotocographic_EDA.ipynb   # Main Jupyter Notebook with full EDA
├── Cardiotocographic.csv         # Raw dataset
└── README.md                     # Project documentation
```

---

## 📊 Dataset Description

The dataset contains **2,126 records** and **14 features** extracted from cardiotocogram (CTG) exams. Each record is labelled with a fetal state class (NSP).

| Column | Description |
|--------|-------------|
| `LB` | Baseline Fetal Heart Rate (FHR) in bpm |
| `AC` | Accelerations in FHR — indicator of fetal well-being |
| `FM` | Fetal Movements detected by the monitor |
| `UC` | Uterine Contractions — can impact FHR pattern |
| `DL` | Late Decelerations w.r.t. uterine contractions |
| `DS` | Short Decelerations |
| `DP` | Prolonged Decelerations |
| `ASTV` | % of time with Abnormal Short Term Variability |
| `MSTV` | Mean value of Short Term Variability |
| `ALTV` | % of time with Abnormal Long Term Variability |
| `MLTV` | Mean value of Long Term Variability |
| `Width` | Width of FHR histogram |
| `Tendency` | Histogram tendency (-1 = Left, 0 = Symmetric, 1 = Right) |
| `NSP` | **Target** — Fetal State: 1 = Normal, 2 = Suspect, 3 = Pathologic |

---

## 🔍 Analysis Overview

### Task 1 — Data Cleaning & Preparation
- Loaded dataset and inspected shape, dtypes, and missing values
- Imputed **167 missing values** using median (numeric) and mode (categorical)
- Fixed type inconsistencies: clamped `NSP` to `{1, 2, 3}` and `Tendency` to `{-1, 0, 1}`
- Detected and treated outliers via **Winsorization** (1st–99th percentile)

### Task 2 — Statistical Summary
- Computed mean, median, standard deviation, IQR, skewness, and kurtosis for all features
- Highlighted key clinical observations (e.g., near-zero deceleration rates, skewed FM/AC distributions)

### Task 3 — Data Visualization
- **Histograms** with mean/median markers for all numeric features
- **Boxplots** grouped by NSP class
- **Bar and Pie charts** for categorical variable frequencies (NSP, Tendency)
- **Scatter plots** of key feature pairs coloured by NSP class
- **Correlation heatmap** (lower triangle, annotated)
- **Pair plot** of the top 5 features most correlated with NSP
- **Violin plots** showing distribution shape and spread by class

### Task 4 — Pattern Recognition & Insights
- Computed Pearson correlations of all features against NSP
- Compared normalised group means across Normal / Suspect / Pathologic classes
- Ran **one-way ANOVA** to confirm statistical significance of feature differences across classes

### Task 5 — Conclusion
- Summarised key findings and clinical implications
- Provided recommendations for predictive modelling and further analysis

---

## 🔑 Key Findings

- **Class imbalance**: ~73% Normal, ~13% Suspect, ~7.5% Pathologic — important for modelling
- **ASTV** and **MSTV** are the most discriminative features for identifying Pathologic cases
- **Fewer accelerations (AC)** strongly correlate with worsening fetal state — consistent with clinical knowledge
- All features showed statistically significant differences across NSP classes (ANOVA p < 0.05)
- ASTV and MSTV are inversely correlated — rising abnormal variability accompanies falling mean variability

---

## 🛠️ Requirements

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

| Library | Purpose |
|---------|---------|
| `pandas` | Data loading and manipulation |
| `numpy` | Numerical operations |
| `matplotlib` | Base plotting |
| `seaborn` | Statistical visualizations |
| `scipy` | ANOVA and Z-score tests |
| `jupyter` | Notebook environment |

---

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Anamijames/Cardiotocographic_Data-EDA.git
   cd Cardiotocographic_Data-EDA
   ```

2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy jupyter
   ```

3. Launch the notebook:
   ```bash
   jupyter notebook Cardiotocographic_EDA.ipynb
   ```

> Make sure `Cardiotocographic.csv` is in the same directory as the notebook before running.

---

## 📌 Recommendations for Further Work

- Train classification models (Random Forest, XGBoost) using top discriminative features
- Apply SMOTE or class-weighting to handle the class imbalance
- Engineer ratio features such as `ASTV/MSTV` or `AC/FM` to capture clinical relationships
- Perform dimensionality reduction (PCA, t-SNE) to visualise class separability
- Validate findings against established obstetric guidelines (e.g., NICE CTG classification)

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
