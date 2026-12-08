# EDA Practice Projects

Exploratory data analysis on three real-world datasets using Python. Each project covers data cleaning, handling missing values, fixing inconsistent text, and univariate, bivariate and multivariate analysis with charts.

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly, Scikit-learn (encoding)

| Project | Dataset | Rows × Columns | Focus |
|---|---|---|---|
| [Chronic Kidney Disease](chronic-kidney-disease/) | Patient lab and health records | 400 × 26 | Cleaning messy medical data, comparing CKD vs non-CKD patients |
| [Student Performance](student-performance/) | Portuguese secondary school students | 649 × 33 | What relates to final grades (study time, internet, family) |
| [Travel Package](travel-package/) | Customers pitched a travel package | 4,888 × 20 | Who buys the package, missing-value handling |

---

## 1. Chronic Kidney Disease

**Goal:** understand how lab values and health conditions differ between patients with and without chronic kidney disease (CKD).

**What I did**
- Converted `wc` and `rc` from text to numbers; they contained tab characters and `?`.
- Fixed inconsistent labels in `dm` and `classification` (`ckd\t` → `ckd`) and mapped the target to 1 (CKD) / 0 (not CKD).
- Univariate: age distribution, hypertension, anaemia, appetite and pus-cell counts.
- Bivariate and multivariate: blood urea and serum creatinine by CKD status, age vs blood pressure, pair plots, correlation heatmap, 3D and interactive Plotly scatter plots.

**Key findings**
- Patients with CKD have higher blood urea, with a higher median and more outliers.
- Diabetes and hypertension often go together: 106 of 137 diabetic patients (77%) also had hypertension, compared with 41 of 261 non-diabetic patients (16%).

![Age by diabetes and hypertension](chronic-kidney-disease/images/swarm_age_dm_htn.png)

---

## 2. Student Performance

**Goal:** explore which student and family factors relate to the final grade (G3, out of 20).

**What I did**
- Checked shape, data types and missing values (none).
- Univariate: school, age, address, reason for choosing the school, activities, alcohol use.
- Bivariate: study time, internet access, sex and address against grades; parents' education levels.
- Correlation heatmap of numeric columns, outlier detection with the IQR method, and a train/test split for modelling.

**Key findings**
- 423 of 649 students (65.2%) attend GP school; 226 attend MS.
- 45 students reported the highest level of weekend alcohol use (5 on a 1–5 scale).
- Earlier grades predict the final grade closely: G2 and G3 have a correlation of 0.92, G1 and G3 0.83.
- Past failures have the strongest negative link with the final grade (−0.39); study time (0.25) and mother's education (0.24) have weaker positive links.

![Correlation heatmap](student-performance/images/correlation_heatmap.png)

---

## 3. Travel Package

**Goal:** understand which customers bought the travel package (`ProdTaken`) after a sales pitch.

**What I did**
- Fixed a data-entry error in `Gender` ("Fe Male" → "Female").
- Measured missing values: `DurationOfPitch` (5.14%), `Age` (4.62%) and `MonthlyIncome` had the most.
- Dropped rows with missing values: 4,888 → 4,128 rows (760 rows, 15.5% removed).
- Univariate analysis of all categorical and numeric columns; bivariate and multivariate plots (age vs pitch duration by purchase, product pitched vs satisfaction, follow-ups vs satisfaction, 3D plot, correlation heatmap).

**Key finding**
- Fixing missing values by dropping rows cost 15.5% of the data, so imputation would be a better choice for modelling.

![Correlation heatmap](travel-package/images/correlation_heatmap.png)

---

## How to run

1. Clone the repo and install the libraries: `pip install pandas numpy matplotlib seaborn plotly scikit-learn`
2. Download each dataset (links in each folder) and place it next to its notebook.
3. Open the notebook in Jupyter or Google Colab and run all cells.

## Author

**Mariyam Merchant** · [LinkedIn](https://linkedin.com/in/mariyam-merchant-417722250) · [GitHub](https://github.com/Mmerchant-2094)
