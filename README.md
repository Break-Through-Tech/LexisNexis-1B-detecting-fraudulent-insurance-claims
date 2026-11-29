# LexisNexis Team 1-B

### 👥 **Team Members**

**Example:**

| Name             | GitHub Handle | Contribution                                                             |
|------------------|---------------|--------------------------------------------------------------------------|
| Emanuel Messele   | @EmanuelMessele | Data exploration, visualization, model selection, model training          |
| Mohammad Ikbal  | @mikbal06     | Data collection, exploratory data analysis (EDA), feature engineering, model evaluation, model selection  |
| Linh Le     | @nhims24  | Data preprocessing, feature engineering, data validation                 |
| Mukundan Thanigaivalen     | @      | Model selection, hyperparameter tuning, model training and optimization  |
| Princy Maheshwari     | @  | Model evaluation, performance analysis, results interpretation           |

---

## 🎯 **Project Highlights**

**Example:**

- Developed and compared logistic regression, Random Forest and gradient boosting to identify potentially fraudulent vehicle insurance claims.
- Random Forest caught 40.38% of fraud while reviewing 20% of claims, about twice the fraud capture expected from random review.
- Found that a simple coverage + fault lookup rule performed similarly to Random Forest, showing that added complexity did not clearly improve results.
- Used temporal data splits, feature leakage checks and class imbalance methods to strengthen evaluation.
- Used SHAP explanations and confusion matrices to explain predictions and show why flagged claims require human investigation.

---

## 👩🏽‍💻 **Setup and Installation**

**Provide step-by-step instructions so someone else can run your code and reproduce your results. Depending on your setup, include:**

1. Clone the repository and use Python 3.12, the version used to check the notebook.
2. Install the required libraries by running this command in your terminal:
```bash 
python -m pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn shap ipython jupyter ipykernel
```
The notebook uses: 
| Library | Purpose |
|---|---|
| pandas | Load and clean the dataset |
| numpy | Numerical calculations |
| matplotlib | Create charts |
| seaborn | Create visualizations and confusion-matrix heatmaps |
| scikit-learn | Preprocessing, model training and evaluation |
| imbalanced-learn | SMOTENC for handling class imbalance |
| shap | Explain model predictions |
| IPython | Display tables through `IPython.display` |
| Jupyter and ipykernel | Open and run the notebook |
---

## 🏗️ **Project Overview**

**Describe:**

Through the Breakthrough Tech AI Program, the team was introduced to Lexis Nexis and the case of building a model to detect fraud insurance claims. From the beginning of studying foundational concepts of exploratory data analysis, to finally selecting a model that beats the naive baseline.

The object scope for this project was to create a baseline model and then a find a better model using precision, recall, F1, and PR-AUC on the minority (fraud) class. A successful outcome by December: a working, interpretable model that clearly beats a naive baseline on recall/precision trade-off, with a short explanation of which features drive risk.

Fraud insurance claims can cost a company tons of money. Creating a model that can help negate the number of these claims can save a company money while helping them allocate money to those who are actaully in need of it.

---

## 📊 **Data Exploration**

We used the Vehicle Insurance Claim Fraud Detection dataset from Kaggle, a CSV containing 15,420 claims and 33 columns from 1994–1996. It includes policy details, claimant demographics, vehicle information and accident characteristics. The target column, FraudFound_P, identifies whether a claim was recorded as fraudulent.

During exploration, we examined category distributions, claim counts and fraud rates. Key findings and preprocessing steps included:
* Class imbalance: Only about 6% of claims were fraudulent, making accuracy alone a misleading measure of performance.
* Invalid ages: We treated Age = 0 as missing, added an AgeMissing flag and filled missing ages using the training-set median.
* Invalid claim information: We removed one row with invalid claim month and weekday values, leaving 15,419 claims.
* Small categories: Vehicle makes with fewer than 50 training claims were grouped as Other.
* Potential leakage: We excluded identifiers and fields that might contain information recorded after filing. Fault was retained but flagged because its availability at filing remains uncertain.
* Changes over time: The fraud rate declined from approximately 6.7% in 1994 to 5.2% in 1996, supporting evaluation on later claims.

We encoded categorical features and scaled numerical inputs for logistic regression. All learned preprocessing used training data only. Charts and summary tables helped compare claim counts and fraud rates, with group sizes considered when interpreting results.
---

## 🧠 **Model Development**

We started with logistic regression as our baseline and compared it with a coverage + fault lookup rule, which assigns claims the historical fraud rate of their coverage and fault group.

We then trained logistic regression, Random Forest and gradient boosting, testing two settings per model and three approaches to class imbalance: no adjustment, balanced weights and SMOTENC. This produced 18 candidates. SMOTENC was applied only to training data.

Feature selection followed our leakage audit. We excluded identifiers and fields that could contain information recorded after filing. We also added three features:
* CoverageFault: Combines coverage type and fault.
* HasPriorClaims: Indicates whether the policyholder had previous claims.
* WeekendAccident: Indicates whether the accident occurred on a weekend.

We used a temporal hold-out split, rather than K-Fold cross-validation:
| Purpose | Data |
|---|---|
| Initial training | 1994 claims |
| Validation and model selection | 1995 claims |
| Final comparison | Train on 1994–1995; evaluate on 1996 |

Models were selected by fraud captured when reviewing the highest-scoring 20% of claims, with Average Precision (AP) as the tie-breaker. We also reported precision, recall and F1.

Random Forest was originally selected, catching 151 fraud cases on validation compared with 147 for the lookup rule. Its settings were 200 trees, maximum depth 6 and a minimum of 10 samples per leaf, with no class weights or SMOTE.

The later 1996 comparison showed similar performance between Random Forest and the simpler lookup rule. Because 1996 had been inspected in earlier work, we acknowledge that it was not a completely unseen final test.



---

## 📈 **Results & Key Findings**

We compared Random Forest and the coverage + fault lookup rule on 4,083 claims from 1996, including 213 fraud cases. Both approaches trained on 1994–1995 and reviewed the same 817 claims by count—the highest-scoring 20% for each approach.
| Metric | Random Forest | Coverage + Fault Rule |
|---|---:|---:|
| Fraud caught | 86 | 88 |
| Recall | 40.38% | 41.31% |
| Precision | 10.53% | 10.77% |
| F1-score | 0.1670 | 0.1709 |
| Average Precision (AP) | 0.1065 | 0.1031 |
| Accuracy | 78.99% | 79.08% |

Both approaches caught approximately twice as much fraud as expected from random review at the same capacity. Random Forest had slightly higher AP, while the lookup rule caught two more fraud cases. These small differences do not establish a clear winner.

Our main findings were:
* A simpler rule performed similarly: Random Forest’s additional features and complexity did not produce a clear practical improvement over coverage and fault alone.
* False positives remain a challenge: Random Forest flagged 731 legitimate claims, while lookup flagged 729. A flag should prompt investigation, not automatic rejection.
* Fault strongly influenced performance: Removing Fault and CoverageFault reduced Random Forest’s recall from 40.38% to 25.35%. Its availability at claim filing still needs confirmation.
* Fairness requires further evaluation: Removing Sex produced similar overall recall of 40.85%, but this does not prove fairness. Error rates across demographic groups still need assessment.

The notebook includes side-by-side confusion matrices, SHAP feature importance and explanations of caught fraud, missed fraud and a legitimate claim flagged by mistake.

These results have limitations: tied lookup scores affect the exact fraud count, and 1996 had already been inspected during earlier work. We therefore avoid claiming that either approach is reliably superior.

---

## 🚀 **Next Steps**

* Confirm feature availability: Verify whether Fault is known when a claim is first filed. If it is determined during investigation, exclude it from a model intended for use at filing.
* Evaluate on newer data: The dataset covers 1994–1996 and may not reflect current fraud patterns. Test future improvements on an untouched, later dataset.
* Improve detection within similar claims: Explore additional information available at filing that could distinguish fraudulent and legitimate claims within the same coverage and fault groups.
* Check fairness: Compare recall and false-positive rates across demographic groups. Removing Sex alone does not establish fairness.
* Measure uncertainty: With more time, add confidence intervals to assess how much the reported results might vary.


---

## 📝 **License**



**Example:**
The team's original code is licensed under the MIT License. This license covers the team's original code only; it does not cover the dataset or third-party materials. This project uses the Vehicle Insurance Claim Fraud Detection dataset on Kaggle. Credit goes to the dataset's original creators and its Kaggle contributor. Kaggle labels the dataset CC0 (Public Domain). Its original provenance and redistribution rights should be verified separately before redistributing the data. The team's MIT License does not grant any additional rights to the dataset.

---

## 📄 **References** (Optional but encouraged)

- [Vehicle Insurance Claim Fraud Detection dataset — Kaggle](https://www.kaggle.com/datasets/shivamb/vehicle-claim-fraud-detection)
- [Data Dictionary](data/data_dictionary.md): Working feature definitions and decisions.
- [Model Selection](notebooks/selection.md): Model-selection reasoning and comparison results.
- [Model Card](notebooks/model_card.md): Intended use, evaluation and limitations.

---

## 🙏 **Acknowledgements** (Optional but encouraged)

Thank you to Break Through Tech AI, LexisNexis, our AI Studio coach Ananya Devarakonda and our Challenge Advisor Stephanie Nhi Le for their guidance, feedback, and support throughout this project. We appreciate the opportunity to apply our skills and learn through this experience.
