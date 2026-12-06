# MediBuddy Insurance Cost Analysis & Prediction

Capstone data-analytics project for MediBuddy (a Medi Assist digital healthcare platform).
The project finds out **what drives the amount spent per insurance policy** and builds a
machine-learning model to **predict it**.

## Business questions answered
1. Does gender matter as a constraint for extending policies? **No.**
2. Average amount spent per policy? **Rs 13,270** (median Rs 9,382).
3. Separate policies by region? **Not needed** (differences come from smoker mix).
4. Do dependents change the amount claimed? **Slightly** (minor factor).
5. Does BMI help estimate claims? **Yes, mainly for smokers.**
6. Is smoker status needed? **Yes - the strongest driver (3.8x higher cost).**
7. Does age create a barrier? **No cut-off, but cost rises with age.**
8. Can BMI-based discounts be given? **Yes, about 10% for normal-BMI non-smokers.**

## Key results
| Metric | Value |
|---|---|
| Policies analysed | 1,338 |
| Average / median charge | Rs 13,270 / Rs 9,382 |
| Smoker vs non-smoker average | Rs 32,050 vs Rs 8,434 |
| Share of spend from smokers (20% of policies) | 49% |
| Obese smokers, average charge | Rs 41,558 |
| Final model | Tuned Gradient Boosting |
| Model CV R2 / test R2 | 0.861 / 0.880 |
| Test MAE / RMSE | Rs 2,431 / Rs 4,205 |

## Project structure
```
MediBuddy_Project_Package/
|-- README.md
|-- requirements.txt
|-- notebook/MediBuddy_Complete_Project.ipynb   # full code, 20 charts, answers, model
|-- data/                                       # two source Excel files + Workflow.xlsx
|-- report/MediBuddy_Project_Report.docx        # written report
|-- presentation/MediBuddy_Project_Presentation.pptx
|-- charts/                                     # all chart images (PNG)
```

## How to run
1. Install Python 3.9+ and the libraries: `pip install -r requirements.txt`
2. Open the notebook: `jupyter notebook notebook/MediBuddy_Complete_Project.ipynb`
3. Run all cells. The notebook finds the Excel files automatically in `data/`.
   In Google Colab, upload the two `.xlsx` files first, then run all cells.

## Method
- **Data:** two Excel files joined one-to-one on `Policy no.` (no missing values, no duplicates).
- **EDA:** 20 charts following the Univariate - Bivariate - Multivariate (UBM) rule, each with
  why / insight / business impact. Statistical tests: t-test, Mann-Whitney, ANOVA, Kruskal-Wallis, correlation.
- **Model:** features are age, sex, BMI, children, smoker and region (one-hot). 80/20 stratified split,
  5-fold cross-validation, grid / randomized search for Ridge, Random Forest and Gradient Boosting.
  `predict_charge()` in the notebook predicts the charge for a new policy.

## Recommendations
- Capture and verify smoker status; price smokers (especially obese smokers) in a separate tier.
- Use age-banded premiums; do not use gender or region as constraints.
- Offer about 10% discount to normal-BMI non-smokers; run wellness and cessation programmes.
- Use the model for premium estimation and reserving; retrain as new claims arrive.

## Limitations
Observational single-snapshot data, no medical history or claim type, so about 12% of the variation
stays unexplained. Discount sizes should be tested against loss ratios before launch.
