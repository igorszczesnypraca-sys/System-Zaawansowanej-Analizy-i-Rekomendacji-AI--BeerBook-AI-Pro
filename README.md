# 🍺 BeerBook AI Pro

🇵🇱 Polski · [🇬🇧 English version below](#-english-version)

**System analizy danych i porównywania modeli uczenia maszynowego.** Aplikacja desktopowa w **Pythonie**, która pobiera prawdziwe dane z internetu, czyści je i analizuje za pomocą **uczenia maszynowego**. Wszystko obsługuje się z prostego interfejsu graficznego.

<!-- TODO: dodaj zrzut ekranu okna aplikacji i jednego z wykresów, np. docs/app.png -->

### Co robi

1. **ETL**: pobiera katalog BeerBook (plik Markdown na GitHubie) i zamienia go w czysty `DataFrame` w `pandas`. Wyrażenia regularne wyciągają nazwę, zawartość alkoholu i inne pola.
2. **Analiza eksploracyjna (EDA)**: tabela z sortowaniem, statystyki, wykres trendu i mapa korelacji (`seaborn`).
3. **Rywalizacja modeli**: trzy modele regresji uczą się na tych samych danych, a aplikacja wybiera najlepszy według wyniku R²:
   - Random Forest (las losowy)
   - Regresja liniowa
   - K-najbliższych sąsiadów (KNN)
4. **Explainable AI**: pokazuje, które cechy były najważniejsze dla zwycięskiego modelu (feature importance).
5. **Klasyfikator** Random Forest do drugiego zadania, z kategoriami.

### Technologie

`Python` · `pandas` · `NumPy` · `scikit-learn` · `matplotlib` · `seaborn` · `Tkinter` · `requests`

### Jak uruchomić

```bash
pip install pandas numpy scikit-learn matplotlib seaborn requests
python BeerBook.py
```

Aplikacja potrzebuje internetu, bo przy starcie pobiera dane.

---

## 🇬🇧 English version

**Data analysis and ML model comparison.** A desktop app in **Python** that pulls real data from the internet, cleans it and uses **machine learning** to analyse it, all from a simple GUI.

### What it does

1. **ETL**: downloads the BeerBook catalogue (a Markdown file on GitHub) and turns it into a clean `pandas` DataFrame. Regular expressions pull out the name, alcohol content and other fields.
2. **Exploration (EDA)**: sortable table, summary statistics, trend chart and correlation heatmap (`seaborn`).
3. **Model competition**: trains three regression models on the same data and picks the best one by R² score:
   - Random Forest
   - Linear Regression
   - K-Nearest Neighbours (KNN)
4. **Explainable AI**: shows which features mattered most for the winning model (feature importance).
5. A Random Forest **classifier** for a second, categorical task.

### Tech stack

`Python` · `pandas` · `NumPy` · `scikit-learn` · `matplotlib` · `seaborn` · `Tkinter` · `requests`

### How to run

```bash
pip install pandas numpy scikit-learn matplotlib seaborn requests
python BeerBook.py
```

The app needs internet access, because it downloads the data when it starts.
