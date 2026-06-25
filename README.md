# Telecom & Broadband Customer Switching Prediction and Retention Analytics

Predicting whether a customer will switch providers (Jio, Airtel, Vi, BSNL, GTPL,
ACT, Excitel, Tata Play Fiber) and identifying *why* — built end-to-end with Python,
scikit-learn, and a Power BI-ready dataset export.

> **Note on data:** Real customer data from Jio/Airtel/etc. isn't public, so this
> project uses a **synthetic dataset generated with realistic churn logic** — outages,
> complaints, support ratings, and contract type drive switching probability the same
> way they would in a real telecom business. See `notebooks/01_generate_dataset.py`
> for the exact generation logic.

---

## Project Structure

```
Telecom-Churn-Prediction/
│
├── data/
│   ├── telecom_churn_dataset.csv       # Raw generated dataset (5,215 rows)
│   ├── telecom_churn_cleaned.csv       # After cleaning + encoding (5,200 rows)
│   └── model_comparison.csv            # Logistic Regression vs Random Forest metrics
│
├── notebooks/
│   ├── 01_generate_dataset.py          # STEP 2-3: Generate synthetic dataset
│   ├── 02_load_clean.py                # STEP 4-6: Load, understand, clean
│   ├── 03_eda.py                       # STEP 7: 8 EDA graphs
│   ├── 04_ml_pipeline.py               # STEP 9-14: ML models, evaluation, importance
│   ├── 05_insights_and_recommendations.md  # STEP 8 & 15: Insights + recommendations
│   └── 06_powerbi_export.py            # STEP 16 prep: Power BI-ready CSV
│
├── dashboard/
│   └── telecom_churn_powerbi.csv       # Clean, human-readable dataset for Power BI
│
├── screenshots/
│   ├── graph1_customer_distribution_by_provider.png
│   ├── graph2_provider_vs_switching_rate.png
│   ├── graph3_outages_vs_switching.png
│   ├── graph4_complaints_vs_switching.png
│   ├── graph5_support_rating_vs_switching.png
│   ├── graph6_monthly_bill_vs_switching.png
│   ├── graph7_tenure_vs_switching.png
│   ├── graph8_correlation_heatmap.png
│   ├── confusion_matrices.png
│   ├── model_comparison.png
│   └── feature_importance.png
│
├── models/
│   ├── logistic_regression_model.pkl
│   ├── random_forest_model.pkl
│   └── scaler.pkl                      # StandardScaler fit on training data
│
└── README.md
```

---

## How to Run

```bash
cd notebooks
python 01_generate_dataset.py      # creates data/telecom_churn_dataset.csv
python 02_load_clean.py            # creates data/telecom_churn_cleaned.csv
python 03_eda.py                   # creates 8 graphs in screenshots/
python 04_ml_pipeline.py           # trains models, creates evaluation charts
python 06_powerbi_export.py        # creates dashboard/telecom_churn_powerbi.csv
```

Each script reads the output of the previous one — run them in order.

**Requirements:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `joblib`

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

---

## Dataset

| Column | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Age | Customer age (18-69) |
| City | Indian city |
| CurrentProvider | Jio, Airtel, Vi, BSNL, GTPL, ACT, Excitel, Tata Play Fiber |
| MonthlyBill | Monthly bill in INR |
| InternetSpeed | Plan speed in Mbps |
| OutagesPerMonth | Number of service outages per month |
| Complaints | Number of complaints filed |
| CustomerSupportRating | 1 (worst) to 5 (best) |
| ContractType | Monthly / Quarterly / Yearly |
| Tenure | Months as a customer |
| DataUsageGB | Average monthly data usage |
| **Switched** | **Target column** — Yes / No |

**Churn logic used to generate the data:** a weighted risk score combining outages
(30%), complaints (25%), support rating (20%), monthly bill (15%), and speed (10%),
further adjusted by tenure (longer tenure → lower risk) and contract type (yearly
contracts → lower risk), plus random noise to keep it realistic rather than
deterministic.

---

## Key Results

### Model Comparison (80/20 split, both models `class_weight="balanced"`)

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---|---|---|---|
| Logistic Regression | 63.1% | 38.2% | 64.0% | **47.8%** |
| Random Forest | 65.6% | 39.3% | 55.3% | 45.9% |

Both models perform similarly. Logistic Regression catches slightly more actual
churners (higher recall); Random Forest is slightly more accurate overall. In a
retention context, **recall on the "Switched=Yes" class usually matters more** than
raw accuracy — missing a customer who's about to leave is costlier than a false
alarm — so Logistic Regression is a reasonable default pick here, with Random Forest
as a close second opinion.

> **Why isn't accuracy higher (e.g. 90%+)?** This dataset is built on probabilistic
> churn rules plus deliberate noise — exactly like real customer behavior, which is
> never perfectly predictable. A model claiming 95%+ accuracy on a problem like this
> would actually be a red flag for overfitting or a leaky feature, not a sign of a
> better model.

### Feature Importance (Permutation Importance, Random Forest)

| Feature | Importance |
|---|---|
| ContractType | 43.8% |
| CustomerSupportRating | 25.0% |
| Tenure | 13.2% |
| Complaints | 7.1% |
| MonthlyBill | 5.5% |
| OutagesPerMonth | 3.9% |
| DataUsageGB | 1.5% |
| InternetSpeed / Age / Provider / City | ~0% |

**Important methodological note:** this uses **permutation importance**, not Random
Forest's built-in `feature_importances_`. The built-in metric is biased toward
high-cardinality continuous columns (like `MonthlyBill` and `DataUsageGB`, which have
1,000+ unique values) and initially ranked them above `OutagesPerMonth` and
`Complaints` — which contradicted the EDA and the actual data-generating logic.
Permutation importance corrects for this and matches the EDA story.

Full insights and business recommendations: see
[`notebooks/05_insights_and_recommendations.md`](notebooks/05_insights_and_recommendations.md).

---

## Power BI Dashboard

Import `dashboard/telecom_churn_powerbi.csv` into Power BI. It includes the raw
columns plus these pre-built helper columns so you don't need DAX for the basics:

- `AgeGroup`, `TenureGroup`, `TenureYears` — for slicers
- `OutageSeverity`, `ComplaintSeverity`, `SupportRatingLabel` — for Page 3 (Service Quality)
- `AnnualRevenue` — for Page 1 revenue KPI (`MonthlyBill × 12`)
- `RiskScore`, `RiskLevel` — a simple rule-based risk flag (Low/Medium/High) for
  Page 4, built from the same factors the ML model identified as most important
- `SwitchedFlag` — numeric 0/1 version of `Switched`, needed for Power BI measures
  like `Switching Rate = AVERAGE(SwitchedFlag)`

**Suggested page layout:**

| Page | Suggested visuals |
|---|---|
| 1. Overview | Card: Total Customers, Card: Switching Rate (`AVERAGE(SwitchedFlag)*100`), Card: Total Annual Revenue |
| 2. Provider Comparison | Bar: customers by `CurrentProvider`, Bar: switching rate by `CurrentProvider` |
| 3. Service Quality | Bar: switching rate by `OutageSeverity`, by `ComplaintSeverity`, by `SupportRatingLabel` |
| 4. Retention Insights | Table/matrix: `RiskLevel` × `ContractType`, switching rate by `TenureGroup` |
| 5. Feature Importance | Bar chart recreating `screenshots/feature_importance.png` (or import the PNG directly) |

---

## Tech Stack

- **Data analysis:** Python, Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine learning:** Scikit-learn (Logistic Regression, Random Forest)
- **Dashboard:** Power BI
- **Version control:** GitHub
