# 📊 Credit Risk Scorecard Modeling  
End-to-end development of an interpretable credit risk scorecard using the Taiwan Credit Card Default Dataset.

---

## 📌 Overview  
This project builds a fully transparent and interpretable **credit risk scorecard** following industry standards used in banks and consumer lending institutions. The workflow includes EDA, feature binning, Weight of Evidence (WoE) encoding, Information Value (IV) feature selection, logistic regression scorecard modelling, and score scaling using standard credit risk formulas.

The final outputs include a complete scorecard table, points per bin, customer-level scores, and model performance metrics.

---

## 🧠 Key Objectives  

- Build an interpretable credit scorecard using Weight of Evidence (WoE)  
- Rank features using Information Value (IV)  
- Apply industry-standard binning and monotonic WoE transformation  
- Train a logistic regression scorecard model  
- Convert model outputs into a scaled credit score  
- Evaluate performance with ROC-AUC, Gini, confusion matrix and score distribution  

---

## 📊 Dataset Summary  

**Source:** UCI Taiwan Credit Card Default Dataset  
**Rows:** 30,000 customers  
**Target:** `default_flag` (1 = default, 0 = non-default)

### Feature Categories  

| Category | Features |
|----------|----------|
| Demographics | SEX, EDUCATION, MARRIAGE, AGE |
| Credit Limit | LIMIT_BAL |
| Repayment History | PAY_0 to PAY_6 |
| Bill Amounts | BILL_AMT1 to BILL_AMT6 |
| Payments | PAY_AMT1 to PAY_AMT6 |

---

## 🔍 Exploratory Data Analysis  

EDA includes:

- Target distribution and class imbalance  
- Default rates segmented by demographics  
- Distributions of bill and payment amounts  
- Outlier analysis  
- Correlation heatmap  
- Feature vs target relationship analysis  

### Key Insights  

- `PAY_*` variables are the strongest predictors of default  
- Bill amounts and payment amounts are highly correlated within groups  
- Younger customers and those with lower credit limits show higher default risk  

---

# 🧱 Feature Engineering & Encoding  

### 🔢 1. Quantile Binning (QCut) for Continuous Features  

Applied to:

- LIMIT_BAL  
- AGE  
- BILL_AMT1–6  
- PAY_AMT1–6  

**Why:**  
Quantile binning produces stable Weight of Evidence values, handles skewed distributions, and supports monotonicity.

---

### 🔠 2. Direct Category Handling for Categorical Features  

Applied to:

- SEX  
- EDUCATION  
- MARRIAGE  
- PAY_0 to PAY_6  

**Why:**  
Categories already represent meaningful behavioural or demographic patterns.

---

### ⚖️ 3. Weight of Evidence (WoE) Transformation  

WoE formula:
WoE = ln((Bad% in bin) / (Good% in bin))

**Benefits:**  
- Produces monotonic relationships  
- Makes logistic regression more stable  
- Increases interpretability  

---

### 🧮 4. Information Value (IV) for Feature Selection  

IV interpretation:

- **> 0.3:** Strong predictor  
- **0.1 – 0.3:** Medium predictor  
- **< 0.1:** Weak predictor  

Only features with meaningful IV were retained.

---

# 🏗️ Scorecard Modeling  

## Logistic Regression (Core Scorecard Model)

- Trained on WoE-transformed variables  
- Used `class_weight="balanced"` to address class imbalance  
- Coefficients directly converted into scorecard points  

---

## 🔢 Score Scaling  

Industry-standard scaling parameters:

- **Base Score:** 600  
- **PDO (Points to Double Odds):** 20  
- **Base Odds:** 50:1  

Final scoring formula:
Score = Offset – Factor × Logit


Each variable bin contributes **partial credit score points**.

---

# 📈 Model Evaluation  

Performance metrics include:

- ROC-AUC  
- Gini coefficient  
- Confusion matrix  
- Score distribution  
- Feature importance via IV  
- Challenger model comparison (Gradient Boosting)  

### Results  

- Strong separation between good and bad customers  
- Stable and interpretable WoE patterns  
- Score distribution shows distinct risk tiers  

---

# 📜 Final Outputs  

This project produces:

- Full scorecard table with:  
  - Feature  
  - Bins  
  - WoE  
  - Coefficients  
  - Score points  
- Customer-level credit scores  
- Score distribution visualisation  
- IV ranking table  
- Model evaluation plots  

---

# 🚀 Future Enhancements  

- Probability of Default (PD) calibration  
- Reject inference techniques  
- PSI/CSI monitoring for model drift  
- Deployment via API for real-time scoring  


