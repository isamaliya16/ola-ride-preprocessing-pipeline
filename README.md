# 🚖 Ola Ride Intelligence
### Data Preprocessing & Feature Engineering Pipeline
> **ANI Technologies Pvt. Ltd.** — Ride Intelligence & Dynamic Pricing Division

---

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.3+-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Academic%20Simulation-brightgreen?style=for-the-badge)

</div>

---

## 📋 Table of Contents

- [📌 Project Overview](#-project-overview)
- [🎯 Business Context](#-business-context)
- [📊 Dataset Overview](#-dataset-overview)
- [✨ Features & Advantages](#-features--advantages)
- [🗺️ Step-by-Step Working Mode](#️-step-by-step-working-mode)
- [📁 Project Structure](#-project-structure)
- [🛠️ Tech Stack](#️-tech-stack)
- [📈 Evaluation Criteria](#-evaluation-criteria)
- [🗓️ Project Timeline](#️-project-timeline)
- [📦 Deliverables](#-deliverables)
- [⚙️ Technical Guidelines](#️-technical-guidelines)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📌 Project Overview

| 🔖 Parameter | 📝 Details |
|---|---|
| **Project Name** | Ola Ride Intelligence — Data Preprocessing & Feature Engineering Pipeline |
| **Client Division** | Ride Intelligence & Dynamic Pricing Team, ANI Technologies Pvt. Ltd. |
| **Primary Dataset** | `ola_rides.csv` — 42,000+ ride records across Indian cities |
| **Secondary Dataset** | `ola_drivers.json` — Driver profile and performance data |
| **Problem Type** | Regression + Classification (ETA Prediction, Dynamic Fare Flagging) |
| **Expected Timeline** | 2 Business Days |
| **Tech Stack** | Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn |

> 📧 **Issued by:** Divya Nair, Senior Business Analyst — Ola Ride Intelligence  
> 📍 **Org:** Ola Cabs (ANI Technologies Pvt. Ltd.) | Bangalore, Karnataka

---

## 🎯 Business Context

Ola processes **over 2 million ride bookings every day** across **250+ Indian cities and towns**. This dataset is a **6-month representative sample** of 42,000+ rides used for model development and pipeline testing.

The preprocessing pipeline developed here feeds directly into:

- 🕐 **ETA Prediction Model** — Estimating accurate ride arrival & completion times
- 💰 **Dynamic Surge Pricing Intelligence Engine** — Real-time fare optimization

> 💡 A **10% improvement in ETA accuracy** directly reduces customer cancellations and improves driver utilisation rates — two of Ola's key business KPIs.

---

## 📊 Dataset Overview

### 🚗 Primary Dataset — `ola_rides.csv`

Each row represents one completed ride booked through the Ola app.

| 🏷️ Column | 📐 Type | 📖 Description | 🔍 Notes |
|---|---|---|---|
| `ride_id` | String | Unique identifier per ride | Format: OLA-RXXXXXXX |
| `pickup_datetime` | String | Date and time of pickup | Needs datetime parsing |
| `pickup_city` | Categorical | City of ride origin | 18 Indian cities |
| `pickup_zone` | Categorical | City zone | Metro Core / City / Suburb / Outskirts |
| `distance_km` | Float | Total trip distance in km | ~4% missing values |
| `fare_amount` | Float | Fare charged in INR | ~3% missing values |
| `traffic_level` | Categorical | Traffic condition during ride | Low / Medium / High / Severe — 5% missing |
| `driver_rating` | Float | Driver rating at time of ride (1.0–5.0) | ~2% missing values |
| `ride_category` | Categorical | Ola ride product used | Micro / Mini / Sedan / Prime / Auto / Bike |
| `payment_mode` | Categorical | Customer payment method | Ola Money / UPI / Cash / Card |
| `ride_duration_min` | Float | Actual ride duration in minutes | **Target Variable** — Right-skewed |
| `is_surge` | Integer | Binary: surge pricing flag | ~22% surge — class imbalance expected |

### 👤 Secondary Dataset — `ola_drivers.json`

Each record represents one registered Ola driver-partner.

| 🏷️ Field | 📐 Type | 📖 Description |
|---|---|---|
| `driver_id` | String | Unique driver-partner identifier |
| `driver_name` | String | Full name of the driver-partner |
| `experience_years` | Float | Years of driving experience |
| `vehicle_category` | String | Vehicle type registered on Ola platform |
| `home_city` | String | Primary city of operation |
| `onboarding_date` | String | Date the driver was onboarded |

---

## ✨ Features & Advantages

### 🔷 Core Features

- **🧹 End-to-End Data Cleaning** — Handles nulls, duplicates, inconsistent casing, invalid ranges, and datetime parsing across both datasets
- **🔬 Multi-Level EDA** — Univariate, Bivariate, and Multivariate analysis with business-aligned visual insights
- **🧠 Advanced Imputation** — Compares SimpleImputer, Grouped Mode, and KNNImputer for optimal missing value treatment
- **📉 Outlier Detection** — Four systematic methods: Z-Score, IQR, Percentile Capping, and Winsorization
- **⚙️ Rich Feature Engineering** — 15+ new features derived from datetime, ride context, and driver profile data
- **🔢 Smart Encoding Strategy** — Label, One-Hot, and Ordinal encoding applied per variable type with business rationale
- **📦 Numerical Binning** — Uniform, Quantile, and K-Means discretization for all key ride metrics
- **📏 Multi-Scaler Comparison** — StandardScaler, MinMaxScaler, MaxAbsScaler, RobustScaler evaluated side-by-side
- **🔄 Production Pipeline** — Fully assembled `ColumnTransformer` + `sklearn.Pipeline` for no-leakage, reusable preprocessing
- **📊 Automated EDA Report** — HTML report via `ydata-profiling` for exhaustive column-level statistics

---

### 🟢 Key Advantages

| 💎 Advantage | 📝 Description |
|---|---|
| **🏭 Production-Ready** | Pipeline assembled with `ColumnTransformer` — directly deployable to Ola's ML platform |
| **🚫 Zero Data Leakage** | `fit()` exclusively on training data; `transform()` applied separately on train and test sets |
| **📐 Ola-Aligned Tiers** | Distance and fare bins mapped to Ola's actual pricing structure (Micro → Prime → Black) |
| **🔁 Reproducible** | All stochastic operations use `random_state=42` for consistent, repeatable results |
| **📋 Well-Documented** | Every task includes objective, approach, observations, and business rationale |
| **🧩 Modular Design** | DRY-principle code — reusable functions, clean naming, importable pipeline module |
| **🌆 City-Aware Processing** | Grouped imputation and analysis per city context — respects India's diverse urban patterns |
| **📉 Skewness-Corrected** | PowerTransformer (Box-Cox / Yeo-Johnson) and log transforms reduce distribution skew |

---

## 🗺️ Step-by-Step Working Mode

The project is structured into **11 sequential tasks** across 2 business days.

---

### 🔹 TASK 1 — Data Understanding & Loading

```
📂 Load ola_rides.csv + ola_drivers.json
        ↓
🔗 Merge on: ride_driver_id ↔ driver_id
        ↓
🔍 Inspect: shape, dtypes, unique values
        ↓
📋 Generate: Missing Value Inventory (count + % per column)
        ↓
🎨 Visualize: Missing value heatmap (seaborn)
```

**Deliverable:** Data quality report table — column │ dtype │ null count │ null % │ unique values │ recommended action

---

### 🔹 TASK 2 — Data Cleaning

```
🩺 Baseline Missing Value Treatment:
   ├── distance_km    → Median imputation
   ├── fare_amount    → Median imputation
   ├── traffic_level  → Mode imputation
   ├── driver_rating  → Mean imputation
   └── experience_yrs → Fill 0 + binary missing indicator

📅 Datetime Conversion:
   └── pickup_datetime → datetime64 (IST timezone)

🗑️ Duplicate Removal:
   └── Exact + near-duplicate (same time + city + driver)

🔠 Standardise Values:
   ├── City names: strip & title-case
   ├── ride_category & payment_mode: clean casing
   ├── traffic_level: enforce valid labels only
   └── Flag: ride_duration > 300 min & fare < ₹15
```

**Deliverable:** `ola_rides_cleaned.csv` + cleaning log table

---

### 🔹 TASK 3 — Exploratory Data Analysis (EDA)

```
📊 Univariate Analysis:
   ├── Histogram + boxplot for all numerical columns
   └── Bar charts for all categorical columns

🔗 Bivariate Analysis:
   ├── distance_km vs fare_amount (scatter + Pearson)
   ├── traffic_level vs fare_amount (box plots)
   ├── ride_category vs ride_duration_min (violin)
   ├── pickup_city vs is_surge (grouped bar)
   └── driver_rating vs is_surge

🌐 Multivariate Analysis:
   ├── Correlation heatmap (all numerical features)
   ├── Pivot: city × traffic → mean fare
   ├── Three-way: zone + category + traffic → duration
   └── Pair plot coloured by is_surge

📝 Key Business Insights (min. 8):
   ├── Top 3 features correlated with fare & duration
   ├── Cities with above-average surge rates
   └── Late-night ride patterns (10 PM–5 AM)
```

**Deliverable:** Fully annotated EDA notebook section + 8 business insights + `ola_eda_report.html`

---

### 🔹 TASK 4 — Advanced Missing Value Treatment

```
⚙️ Compare 3 Strategies:
   ├── SimpleImputer    → Median / Mean / Mode per column
   ├── Grouped Mode     → Most frequent zone per city
   └── KNNImputer (k=5) → Nearest 5 similar rides

📊 Evaluate:
   └── Side-by-side distribution plots: before / SimpleImputer / KNN

✅ Recommend:
   └── Final imputation strategy with production justification
```

**Deliverable:** Comparison plots + written recommendation for Ola production pipeline

---

### 🔹 TASK 5 — Outlier Detection & Handling

```
📐 Z-Score Method:
   └── Flag |Z| > 3 for: distance_km, fare_amount, duration, rating

📦 IQR Method:
   └── Flag outside [Q1−1.5×IQR, Q3+1.5×IQR]; compare with Z-Score

✂️ Percentile Capping:
   ├── distance_km  → 1st–99th percentile
   ├── fare_amount  → 2nd–98th percentile
   └── duration     → 99th percentile cap

🎯 Winsorization:
   ├── fare_amount      → limits=[0.02, 0.02]
   └── ride_duration_min → limits=[0.01, 0.05]

📋 Summary Table:
   └── Before / After: mean, std, method, records affected
```

**Deliverable:** Overlay before/after distribution plots + recommended method for Ola dataset

---

### 🔹 TASK 6 — Feature Engineering

```
📅 Datetime Features (from pickup_datetime):
   ├── pickup_hour, pickup_day_of_week, pickup_day
   ├── pickup_month, pickup_quarter
   └── is_weekend (Binary)

🏙️ Ola Business Features:
   ├── is_peak_hour    → 8–10 AM / 5–9 PM
   ├── is_late_night   → 10 PM–5 AM
   ├── distance_category → Short / Medium / Long
   ├── traffic_category  → Smooth / Moderate / Heavy / Gridlock
   ├── driver_experience_band → New / Experienced / Veteran
   ├── fare_per_km     → Unit economics indicator
   └── is_ola_money    → Binary payment flag

📉 Transformations:
   ├── np.log1p  → fare_amount, distance_km
   └── np.sqrt   → ride_duration_min
```

**Deliverable:** Updated DataFrame + feature summary table + skewness comparison table

---

### 🔹 TASK 7 — Handling Mixed & Special Variables

```
🔠 Classify All Features:
   ├── Continuous Numerical: distance_km, fare_amount, driver_rating …
   ├── Discrete Numerical:   pickup_hour, pickup_day …
   ├── Nominal Categorical:  pickup_city, ride_category …
   ├── Ordinal Categorical:  traffic_level, pickup_zone …
   └── Binary Indicators:    is_surge, is_weekend, is_peak_hour …

📅 Datetime Columns:
   ├── Derive driver_tenure_days from onboarding_date
   └── Drop all raw datetime columns after extraction

🆔 ride_id Column:
   └── Assert never used as model input → drop entirely

✅ Validation:
   └── df.info() → confirm zero object / datetime / ID columns remain
```

**Deliverable:** Clean pre-encoding DataFrame — all columns correctly typed, IDs removed

---

### 🔹 TASK 8 — Encoding Categorical Data

```
🔢 Label Encoding:
   └── Binary columns: is_surge, is_weekend, is_peak_hour, is_ola_money

🎛️ One-Hot Encoding (drop="first"):
   └── Nominal: pickup_city, ride_category, payment_mode
       ├── Group low-frequency categories (<1%) → "Other"
       └── Report new dummy column count per feature

📊 Ordinal Encoding (custom order):
   ├── traffic_level:           Low=0 → Severe=3
   ├── pickup_zone:             Outskirts=0 → Metro Core=3
   ├── distance_category:       Short=0 → Long=2
   └── driver_experience_band:  New=0 → Veteran=2
```

**Deliverable:** Fully encoded DataFrame + before/after column count + OHE dummy column list

---

### 🔹 TASK 9 — Feature Binning & Discretization

```
📏 Equal-Width Binning (KBinsDiscretizer uniform):
   ├── distance_km → 5 bins
   └── fare_amount → 4 bins: Budget / Economy / Standard / Premium / Black

⚡ Binarization:
   ├── is_long_ride      → distance_km > 20 km
   ├── is_expensive_ride → fare_amount > ₹400
   └── is_slow_ride      → duration > 60 min

📊 Quantile Binning (equal-frequency):
   ├── driver_rating → 4 quartiles
   └── fare_amount   → 5 equal-frequency bins

🤖 K-Means Binning:
   └── ride_duration_min → 4 clusters
       (Quick → Standard → Long Commute → Outstation)
```

**Deliverable:** New binned columns + distribution plots + bin boundary comparison table (Uniform / Quantile / K-Means)

---

### 🔹 TASK 10 — Feature Scaling

```
📐 StandardScaler:
   └── mean=0, std=1 → for Logistic Regression, SVM, PCA

📏 MinMaxScaler:
   └── [0, 1] range → for Neural Network ETA model, KNN matching

📦 MaxAbsScaler:
   └── [-1, 1] → for sparse post-OHE feature matrix

💪 RobustScaler (Recommended):
   └── Median + IQR → for fare_amount, distance_km (long-tail robust)

🚫 No-Leakage Rule:
   └── scaler.fit() → X_train ONLY
       scaler.transform() → X_train + X_test separately
```

**Deliverable:** Side-by-side scaler comparison plots for `fare_amount` + recommended scaler with justification

---

### 🔹 TASK 11 — Advanced Transformations & Pipeline Assembly

```
🔧 FunctionTransformer:
   ├── np.log1p  → fare_amount, distance_km
   ├── 1/x       → fare_per_km (cost efficiency inverse)
   └── np.sqrt   → ride_duration_min

⚡ PowerTransformer:
   ├── Box-Cox    → fare_amount (report optimal lambda λ)
   └── Yeo-Johnson → ride_duration_min (handles zero-values)

🏗️ Final ColumnTransformer Pipeline:
   ┌─────────────────────────────────────────────────────┐
   │  Step 1: SimpleImputer (median)   → numerical cols  │
   │  Step 2: PowerTransformer (Y-J)   → skewed cols     │
   │  Step 3: RobustScaler             → all numerical   │
   │  Step 4: SimpleImputer (mode)     → categorical     │
   │  Step 5: OrdinalEncoder           → ordinal cols    │
   │  Step 6: OneHotEncoder (drop=1st) → nominal cols    │
   └─────────────────────────────────────────────────────┘
```

**Deliverable:** Callable `pipeline.fit_transform(X_train)` + skewness comparison table + no-leakage proof

---

## 📁 Project Structure

```
ola_ds_project_<your_name>/
│
├── 📓 ola_ride_preprocessing.ipynb    ← Main Jupyter Notebook (all 11 tasks)
├── 📄 ola_rides_processed.csv         ← Final preprocessed dataset
├── 🐍 ola_preprocessing_pipeline.py  ← Importable ColumnTransformer pipeline
├── 🌐 ola_eda_report.html             ← Automated ydata-profiling EDA report
│
├── 📂 data/
│   ├── ola_rides.csv                  ← Primary ride dataset (42,000+ records)
│   └── ola_drivers.json               ← Driver-partner profiles (6,000+ records)
│
└── 📦 ola_ds_project_<your_name>.zip  ← Final submission archive
```

---

## 🛠️ Tech Stack

| 📦 Library | 🔢 Min Version | 🎯 Purpose |
|---|---|---|
| `pandas` | 2.0+ | Data loading, merging, cleaning, transformation |
| `numpy` | 1.24+ | Numerical operations and array manipulation |
| `scikit-learn` | 1.3+ | Imputers, encoders, scalers, Pipeline, ColumnTransformer |
| `matplotlib` | 3.7+ | Base chart and figure rendering |
| `seaborn` | 0.12+ | Statistical visualizations — boxplots, violin, heatmaps |
| `scipy` | 1.11+ | Z-score computation, Winsorization |
| `ydata-profiling` | 4.0+ | Automated EDA profiling report (HTML) |

---

## 📦 Deliverables

### 📌 Primary Deliverables

- **📓 Jupyter Notebook** (`ola_ride_preprocessing.ipynb`) — Complete preprocessing workflow covering all 11 tasks with markdown explanations, inline code comments, and visualizations
- **📄 Cleaned Dataset** (`ola_rides_processed.csv`) — Fully preprocessed and ML model-ready
- **🐍 Pipeline Script** (`ola_preprocessing_pipeline.py`) — Importable ColumnTransformer pipeline module
- **🌐 EDA Report** (`ola_eda_report.html`) — Automated HTML report via ydata-profiling

### 📌 Documentation Requirements

- ✅ Each task begins with: **objective**, **approach**, and **key observations** in a markdown cell
- ✅ All visualizations must have **descriptive titles**, **labelled axes**, and **legends**
- ✅ A **Summary Section** at the end: total records cleaned, features engineered, final strategy, top 5 EDA insights
- ✅ Every encoding and scaling decision justified with a **one-sentence business rationale**

---

## ⚙️ Technical Guidelines

### Code Quality Standards

| ✅ Standard | 📝 Rule |
|---|---|
| **DRY Principle** | Create reusable functions for any operation repeated more than once |
| **Naming Conventions** | Use descriptive names: `df_cleaned`, `X_train_scaled` — never `df2`, `temp`, `x1` |
| **Imports** | All library imports in a dedicated "Setup" cell at the top of the notebook |
| **Section Headers** | Clear markdown heading before each of the 11 task sections |
| **Reproducibility** | `random_state=42` for all stochastic operations (KNNImputer, KMeans, train_test_split) |
| **Assertions** | Use `assert` statements after each major step to validate shapes, dtypes, null counts |

### 📤 Submission Instructions

1. 📓 Notebook: `ola_ride_preprocessing.ipynb`
2. 📄 Cleaned dataset: `ola_rides_processed.csv`
3. 🐍 Pipeline module: `ola_preprocessing_pipeline.py`
4. 🌐 EDA report: `ola_eda_report.html`

---

## ⚠️ Disclaimer

> **This is an academic simulation project.** The dataset is synthetically generated, modelled after patterns typical of Ola's Indian ride-hailing operations. No real Ola production or customer data is used. All insights derived are strictly for **educational and learning purposes**. The preprocessing architecture and pipeline structure followed here reflect industry-standard practices used by data science teams at ANI Technologies Pvt. Ltd.

---

## 👤 Author

<div align="center">

### Ayush Isamaliya

[![GitHub](https://img.shields.io/badge/GitHub-yourhandle-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/isamaliya16)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ayush-isamaliya-686533312/)

> *"Turning raw data into decisions, one insight at a time."*

**🎓 Role:** Junior Data Analyst | Data Science Enthusiast \
**📍 Location:** India\
**🛠️ Skills:** Python · Pandas · SQL · Machine Learning · Data Visualization

</div>
