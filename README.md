# 🍺 BeerBook AI Pro: data analysis and ML model comparison

A desktop app in **Python** that pulls real data from the internet, cleans it and uses **machine learning** to analyse it, all from a simple GUI.

<!-- TODO: add a screenshot of the app window and one of the charts, e.g. docs/app.png -->

## What it does

1. **ETL**: downloads the BeerBook catalogue (a Markdown file on GitHub) and turns it into a clean `pandas` DataFrame. Regular expressions pull out the name, alcohol content and other fields.
2. **Exploration (EDA)**: sortable table, summary statistics, trend chart and correlation heatmap (`seaborn`).
3. **Model competition**: trains three regression models on the same data and picks the best one by R² score:
   - Random Forest
   - Linear Regression
   - K-Nearest Neighbours (KNN)
4. **Explainable AI**: shows which features mattered most for the winning model (feature importance).
5. A Random Forest **classifier** for a second, categorical task.

## Tech stack

`Python` · `pandas` · `NumPy` · `scikit-learn` · `matplotlib` · `seaborn` · `Tkinter` · `requests`

## How to run

```bash
pip install pandas numpy scikit-learn matplotlib seaborn requests
python BeerBook.py
```

The app needs internet access, because it downloads the data when it starts.
