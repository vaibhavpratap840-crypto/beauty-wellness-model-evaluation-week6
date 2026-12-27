# Week 6: Model Evaluation, Reporting & Business Impact Communication (Beauty & Wellness)

A capstone evaluation framework and executive business-impact report for **D2C Skincare First-Time Buyer Retention (90-Day Churn Forecasting)**, connecting `scikit-learn` model diagnostics directly to brand profitability and cross-functional retention playbooks.

## Project Objective
Building on the Week 5 predictive modeling strategy, this final deliverable evaluates three candidate classifiers on an untouched 600-buyer test cohort (19.5% base churn rate) and translates technical metrics into plain-language financial ROI and operational actions for non-technical beauty & wellness stakeholders.

## Out-of-Sample Evaluation Benchmark (Test Set: n = 600)
| Candidate Model | Cutoff | Accuracy | Precision | Recall | F1-Score | ROC-AUC | PR-AUC | Brier Score | Lift @ Top-20% |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression (L2)** | 0.50 | 78.8% | 47.4% | 77.8% | 0.589 | 0.841 | 0.559 | 0.158 | 2.82x |
| **Random Forest (Depth-8)** | 0.50 | 82.8% | 55.4% | 61.5% | 0.583 | 0.832 | 0.620 | 0.132 | 2.95x |
| **HistGBM (Champion)** | **0.33** | **84.0%** | **59.0%** | **59.0%** | **0.590** | **0.830** | **0.630** | **0.111** | **2.99x** |

## Commercial Impact & Key Findings
- **High-Precision Targeting Lift:** Contacting the top 20% highest-risk buyers captures **59.8%** of all churning customers (**2.99x lift** over random outreach); Decile 1 alone carries a **75.0%** actual churn rate (**3.85x lift**).
- **Quarterly Profit Swing (per 10,000 First-Time Buyers):** Assuming ₹1,200 AOV, 55% gross margin (₹1,650 12-month retained LTV), and a ₹150 retention perk (35% save rate):
  - *Blanket Discounting (10,000 contacted):* **−₹3.74 Lakhs** net loss.
  - *Model @ 0.33 Cutoff (1,950 contacted):* **+₹3.72 Lakhs** net profit — a **₹7.46 Lakh quarterly profit swing** (₹29.84L annualized).
- **Top Behavioral Churn Drivers:** Permutation importance shows replenishment timing (`0.191`), number of routine items bought (`0.165`), first-order discount % (`0.157`), post-delivery review sentiment (`0.134`), and delivery delays (`0.082`) drive retention far more than initial order value (`−0.006`).
- **4-Stage Validation & Governance Plan:** Stratified 5-Fold CV + out-of-time temporal holdout → Brier calibration & slice auditing → 2-week shadow mode + 4-week 80/20 A/B pilot → monthly PSI drift monitoring & quarterly retraining.

## Repository Contents
- `Week6_Model_Evaluation_Business_Impact_Beauty_Wellness.docx` — Complete 6-page capstone report with embedded 4-stage validation flowchart, business-labeled confusion matrix, calibration curve, cumulative gains & ROI charts, churn-driver importance plot, and a department-by-department action plan.

## Tech Stack
- Python, Pandas, NumPy, scikit-learn, Matplotlib, Seaborn
