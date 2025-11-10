# Human Freedom Index – Feature Analysis & Predictive Modeling

This project analyzes the **Human Freedom Index (HFI)** across countries and years, focusing on identifying the **key social, political, and economic factors** that most strongly influence a country's freedom level.  
The dataset comes from the **Cato Institute & Fraser Institute Human Freedom Database (2018–2022)**.

The main goal is to:
1. **Clean & unify** the panel dataset across 5 years
2. **Engineer meaningful features** (handling missingness, scaling, encoding regions)
3. **Train predictive models** to estimate `hf_score`
4. **Interpret model feature importance** to understand real-world drivers of freedom

---

## Project Structure

```
.
├── data/                       
│   ├── hfi_cc_2018.csv         # Annual country-level Human Freedom datasets
│   ├── hfi_cc_2019.csv
│   ├── hfi_cc_2020.csv
│   ├── hfi_cc_2021.csv
│   └── hfi_cc_2022.csv
├── Data_cleaning.ipynb         # Main analysis, modeling, and result interpretation
└── README.md                   # Documentation (this file)
```

---

## Requirements

You can install dependencies via:

```
pip install pandas numpy scikit-learn statsmodels matplotlib seaborn
```

Or, if using Anaconda:

```
conda install pandas numpy scikit-learn statsmodels matplotlib seaborn
```

---

## How to Run the Notebook

```
jupyter notebook Data_cleaning.ipynb
```

Then follow the notebook step-by-step.

---

## Data Cleaning & Preprocessing

| Step | Description |
|------|-------------|
| Remove high-missingness columns | Columns with >30% missing values were dropped |
| Convert numeric-like strings | Converted `pf_` and `ef_` variables to numeric |
| Encode categorical variables | `region` encoded using `pd.get_dummies(drop_first=True)` |
| Handle missing values | Remaining missing numeric values filled with `-1` and tracked with `_missing` indicators |
| Drop data-leakage columns | Removed ranking (`hf_rank`) and quartile (`hf_quartile`) columns |

---

## Modeling Approach

Three models were compared:

| Model | Purpose | Outcome |
|-------|---------|---------|
| **Linear Regression** | Baseline model | R² ≈ 0.97 |
| **Lasso Regression** | Variable selection / reduce collinearity | Identified key predictors |
| **Random Forest Regressor** | Non-linear predictive modeling | Best performance & interpretability |

### Cross-Validation

Nested cross-validation was used to ensure **model stability**:

```
CV R²  ≈ 0.9936 ± 0.0028
CV RMSE ≈ 0.2176
Best Params: {'max_features': 'sqrt', 'min_samples_split': 2, 'n_estimators': 500}
```

---

## Key Results

### Most influential predictors of Human Freedom:

| Feature | Interpretation | Importance |
|--------|----------------|------------|
| **ef_money_currency** | Stability and reliability of currency | High |
| **ef_regulation_credit** | Ease of private credit market access | High |
| **ef_regulation_labor_conscription** | Degree of forced labor / conscription | High |
| **ef_trade_tariffs** | Trade policy openness | High |
| **pf_expression** (various components) | Protection of speech, journalism, and public voice | High |

**Conclusion:**  
Human Freedom is **multi-dimensional**, but is most strongly linked to:
- **Economic openness**
- **Regulatory fairness**
- **Labor & currency stability**
- **Freedom of expression & assembly**

---

## Interpretation

This suggests that countries with:
 Strong currency stability  
 Low barriers to trade  
 Fair legal & business regulation  
 Protection for speech and personal expression  

tend to exhibit **higher freedom scores**.

Countries restricting these areas consistently show **lower freedom outcomes**.

---

## License

This project is for **academic and research use only**.  
Dataset © Cato Institute / Fraser Institute.