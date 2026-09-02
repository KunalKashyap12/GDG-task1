# Road Accident Data — Exploratory Data Analysis (EDA)

This project explores a dataset of ~200,000 road accident records from India (2015–2026), cleaning the data and analyzing patterns in when, where, and why accidents happen.

## 📁 Files

| File | Description |
|---|---|
| `GDG_task1_reviewed_with_conclusions.ipynb` | Main analysis notebook — data assessment, cleaning, and EDA with visualizations and conclusions |
| `Dataset_1.csv` | Raw input dataset (update the file path in the notebook to point to your local copy) |
| `Dataset_1_cleaned.csv` | Cleaned dataset exported by the notebook, ready for further analysis/modeling |

## 🎯 What this notebook does

1. **Data Assessment** — shape, dtypes, summary stats, missing values, duplicates
2. **Data Cleaning**
   - Removes duplicate rows / duplicate `accident_id`s
   - Standardizes Yes/No-style columns (`alcohol_involved`, `mobile_phone_used`, etc.)
   - Standardizes inconsistent category text (`Clear` / `CLEAR` / `clear` → one consistent value)
   - Parses and engineers date/time features (year, month, hour, weekday)
   - Fills missing values (median for numeric, "Unknown"/"Not Specified" for categorical)
   - Detects and fixes invalid outliers (impossible driver ages, experience > age)
3. **Exploratory Analysis** — visualizes and interprets:
   - Accident severity distribution
   - Accidents by state, area type, and road type
   - Time patterns (by year, hour of day, weekday)
   - Weather, road condition, and lighting
   - Speed and driving experience vs. severity
   - Top causes of accidents
   - Emergency response times
   - Correlations between numeric fields
   - Fatalities by state

Each chart is followed by a short, plain-language conclusion, and the notebook ends with an overall EDA summary.

## ▶️ How to run

1. Open `GDG_task1_reviewed_with_conclusions.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
2. Update the file path in the second cell to point to your local `Dataset_1.csv`:
   ```python
   data = pd.read_csv('Dataset_1.csv', encoding='utf8')  # update path as needed
   ```
3. Run all cells top to bottom (**Run → Run All Cells**). This will:
   - Re-generate all charts with the corrected data-cleaning logic
   - Save the cleaned dataset as `Dataset_1_cleaned.csv`

### Requirements
```
pandas
numpy
matplotlib
seaborn
```
Install with:
```bash
pip install pandas numpy matplotlib seaborn
```

## 📊 Key findings (summary)

- **55%** of accidents are Minor, **30%** Moderate, **11%** Severe, **4%** Fatal.
- **Uttar Pradesh and Maharashtra** report the most accidents and fatalities.
- Accidents peak during **morning (7–9 AM)** and **evening (4–6 PM)** rush hours; day of week has little effect.
- Top causes: **weather, drunk driving, poor road condition, distraction, overspeeding** — mostly preventable.
- Higher **impact speed** is clearly linked to higher severity; driving experience alone is a weak predictor.
- Emergency response is usually under 25 minutes but has a long tail up to ~3 hours, and services aren't always called.
