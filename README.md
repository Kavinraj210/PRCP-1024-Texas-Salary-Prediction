# PRCP-1024 · Texas State Employee Salary Prediction

Data analysis, payroll prediction model and business insights for the salary records of all 113 Texas state agencies (Texas Tribune / Texas Public Information Act, snapshot Oct 2020, 149,481 positions).

## Contents
| File | Description |
|---|---|
| `PRCP-1024-TexasSalaryPrediction.ipynb` | Complete project notebook (all tasks + reports) |
| `texas_salary_model.joblib` | Trained production model (XGBoost) |
| `requirements.txt` | Python dependencies |

## What the notebook covers
1. **Task 1** – Full data analysis report (quality checks, cleaning, EDA, insights)
2. **Task 2** – Annual-salary prediction model; 7 models compared (Linear, Ridge, Decision Tree, Random Forest, HistGradientBoosting, XGBoost + baseline)
3. **Task 3** – Salary outliers · manager vs employee wage disparity · changes over time
4. **Model Comparison Report** and **Report on Challenges Faced**

## Key results
- Best model: **XGBoost** – R² 0.939, MAE ≈ $2,833, MAPE 5.2 %; Random Forest nearly tied (R² 0.936, MAE $2,737)
- `MONTHLY` and `HRLY RATE` removed (target leakage); gender/ethnicity excluded (no accuracy gain, fairness)
- Managers earn a median 1.67× non-managers across 54 comparable agencies
- Within the same job title pay rises only ≈0.4 %/year of service; growth comes mainly from promotion

## Run it
```bash
git clone https://github.com/<your-username>/PRCP-1024-Texas-Salary-Prediction.git
cd PRCP-1024-Texas-Salary-Prediction
pip install -r requirements.txt
# download the dataset into this folder:
curl -L -o salary.zip https://d3ilbtxij3aepc.cloudfront.net/projects/CDS-Capstone-Projects/salary.zip
jupyter notebook PRCP-1024-TexasSalaryPrediction.ipynb
```
Dataset is not stored in the repo (45 MB CSV).
