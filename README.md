
# Data Preprocessing for Bank Marketing

## Overview
This project explores the **Bank Marketing dataset** from a Portuguese banking institution.  
The goal is to analyze and preprocess the data to predict whether a client will subscribe to a term deposit (`y = yes/no`).

## Mission
Uncover the key factors that drive success in bank marketing campaigns and build a clean dataset ready for modeling.

## Dataset Information
- Source: Portuguese banking institution  
- Campaign type: Direct marketing via phone calls  
- Target variable: **y** → subscription outcome (`yes` or `no`)

## Preprocessing Steps
1. **Data Cleaning**  
   - Handle missing values (`unknown` categories)  
   - Remove duplicates  

2. **Feature Engineering**  
   - Create `stability_score` (based on default, housing, loan)  
   - Categorize `pdays` into groups (Never, Recently, Previously contacted)  

3. **Encoding & Transformation**  
   - Convert categorical variables into numeric codes  
   - Normalize/standardize numeric features  

4. **Splitting Data**  
   - Train/test split for modeling  

## Results
- **Duration** of calls is the strongest predictor  
- **Fewer contacts** per client increase success  
- **First-time contacts** (pdays = 999) are most effective  
- **Cellular phone** outperforms traditional telephone  
- **Financial stability** amplifies subscription probability  

## Conclusion
The bank should prioritize **longer, quality calls to financially stable clients who are being contacted for the first time via cellular phone**.  
This strategy maximizes efficiency and subscription rates.

## Repository Structure
- `bank_marketing_data_preprocessing.ipynb` → Jupyter Notebook with preprocessing steps  
- `README.md` → Project documentation

