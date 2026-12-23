# Portuguese Bank Marketing: Term Deposit Prediction

Predicts which bank customers will subscribe to a term deposit after a marketing phone call, so a marketing team can call the most promising customers first.

## Project overview
- **Data:** about 41,000 customers from direct phone marketing campaigns of a Portuguese bank (2008 to 2010), 20 input features plus the target (subscribed: yes or no)
- **Problem type:** binary classification with heavy class imbalance (only 11.3% said yes)
- **Notebook:** `Portuguese_Bank_Marketing.ipynb` (analysis report, preparation, modeling, model comparison, marketing suggestions, challenges report)

## What I did
- Exploratory analysis that found hidden problems: `unknown` values used instead of missing values, and `pdays = 999` meaning "not contacted before"
- Removed 12 duplicate rows and created a `previously_contacted` flag
- **Dropped `duration`** (call length), because it is only known after the call and would leak the answer
- One-hot encoded 10 categorical columns, with a stratified train/test split
- Compared models against an "always No" baseline, which scores 88.7% accuracy but finds no customers, so accuracy was not used as the main metric
- Handled imbalance with class weights and judged models by precision, recall, F1 and ROC-AUC
- Tuned Random Forest and Gradient Boosting, and chose the decision threshold using cross-validated predictions on training data only

## Results (8,236 unseen customers)
- Tuned Random Forest (threshold about 0.59): ROC-AUC 0.814, precision 0.47, recall 0.61, F1 0.53
- Gradient Boosting performed almost the same after threshold tuning
- **Business impact:** calling only the top 20% of customers ranked by the model gives a 37% success rate (against 11.3% on average) and reaches about 66% of all subscribers
- The strongest features were economic indicators (euribor3m, nr.employed, emp.var.rate), followed by age, previous contact and previous campaign outcome

## Key marketing insights
- Customers with a previously successful campaign subscribed about 65% of the time
- Cellular calls converted at 14.7%, against 5.2% for landline
- Success fell from 13.0% on the first call to 3.1% after more than 10 calls
- Students and retired customers subscribed most often

## Limitations
- The data covers only 2008 to 2010, a financial-crisis period, so the economic indicators may not generalise to other periods
- Without `duration`, performance is moderate (ROC-AUC about 0.81), which is the realistic result

## Tools
Python, pandas, NumPy, matplotlib, seaborn, scikit-learn

## How to run
1. Download `bank-additional-full.csv` (the UCI Bank Marketing dataset, Moro et al., 2014) and put it in the same folder as the notebook
2. Open the notebook in Jupyter and run the cells from top to bottom

The dataset is not included in this repository.
