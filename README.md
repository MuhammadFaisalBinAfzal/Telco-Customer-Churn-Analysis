
# Customer Churn Analytics & Behavioral Insights Pipeline

An end-to-end Exploratory Data Analysis (EDA) pipeline engineered to ingest, cleanse, and analyze raw customer telemetry logs. This project uncovers critical behavioral patterns and risk factors driving user attrition (churn), transforming raw data into actionable, data-driven retention strategies.

---

## 🚀 Key Features

* **Automated Data Cleansing:** Detects and handles type-casting anomalies, string-to-numeric mutations (such as resolving whitespace anomalies in `TotalCharges`), and features mapping for enhanced readability.
* **Proportional Attrition Mapping:** Utilizes high-impact visualizations (pie charts, distribution plots) to isolate the baseline churn metrics.
* **High-Density Faceted Matrices:** Implements multi-variable subplots to systematically evaluate how tech configurations, internet service categories, and payment workflows correlate with user loss.
* **Contract Risk Segmentation:** Features customized, stacked percentage and distribution charts to isolate risk behaviors among short-term vs. long-term subscribers.

---

## 🛠️ Architecture & Workflow

### 1. Ingestion & Data Hygiene

* Imports raw telemetry profiles via `Pandas`.
* Scans for missing metrics and isolates logical fallacies (e.g., matching missing `TotalCharges` records directly with zero-tenure accounts to prevent statistical skew).
* Maps binary variables (`SeniorCitizen`) into human-readable categorical strings for downstream presentation.

### 2. Deep Analytical Exploration

* **Demographic Variables:** Analyzes retention across genders and age segments.
* **Service Configurations:** Evaluates data flows across 9+ value-added service features (e.g., Tech Support, Online Security, Device Protection).
* **Financial Commitments:** Looks at payment structures (e.g., Electronic Checks) and billing mechanics.

---

## 📊 Key Insights Extracted

Based on the pipeline's diagnostic run, several critical friction points were identified:

| Risk Dimension | Critical Discovery | Strategic Recommendation |
| --- | --- | --- |
| **Contract Type** | **Month-to-month** contracts experience disproportionately higher churn rates than 1- or 2-year commitments. | Incentivize short-term users to transition to long-term contracts via targeted loyalty promotions. |
| **Service Gaps** | Customers lacking value-added ecosystems like **OnlineSecurity**, **TechSupport**, or **OnlineBackup** are highly volatile. | Bundle safety and support features automatically into baseline subscription tiers to create product stickiness. |
| **Infrastructure** | **Fiber Optic** subscribers exhibit a significantly higher churn rate compared to DSL users. | Audit local performance metrics, connection reliability, and price-to-value satisfaction scores. |
| **Billing & Payments** | Users relying on **Electronic Checks** churn significantly faster than those utilizing automated payment structures. | Deploy push-campaigns offering one-time billing credits for migrating to Auto-Pay workflows. |

---

## 💻 Technical Stack

* **Language:** Python 3.10+
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn

---

## ⚙️ Installation & Usage

### Prerequisites

Ensure you have the required libraries installed:

```bash
pip install pandas numpy matplotlib seaborn

```

### Execution

1. Place your target dataset in the root directory named `Customer Churn.csv`.
2. Run the processing script or notebook pipeline:

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# Load and clean
df = pd.read_csv('Customer Churn.csv')
df["TotalCharges"] = df["TotalCharges"].replace(" ", "0").astype(float)

# Example visualization: Contract Type vs Churn Analysis
plt.figure(figsize=(6, 5))
sns.countplot(x="Contract", hue="Churn", data=df, palette="Set2")
plt.title("Customer Churn Proximity by Contract Type")
plt.show()

```

---

## 📈 Sample Visual Output Dashboard

The pipeline automatically generates structured categorical matrix grids to isolate features seamlessly:

* **Univariate Check:** Baseline pie chart mapping indicating an overall customer attrition rate of **26.54%**.
* **Bivariate Subplots:** 3x3 layout comparison grids for immediate cross-examination of user security choices vs. overall subscription status.
