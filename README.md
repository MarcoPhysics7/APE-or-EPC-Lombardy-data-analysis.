# Energy Performance Certificates in Lombardy — Data Analysis

Exploratory and statistical analysis of the **Energy Performance Certificates** (*APE – Attestato di Prestazione Energetica*, EPC)
of buildings in **Lombardy built from 1985 to today**. Project for the *Probability and Statistics* exam.

The notebook [`Esame_Ascari.ipynb`](Esame_Ascari.ipynb) is written in Italian.

## ❓ Questions

1. How are the **energy classes** distributed across five-year construction periods, for residential and non-residential buildings?
2. How is the yearly **non-renewable energy consumption** per m² distributed, and how does it change over time?
3. How does **renewable energy consumption** differ between class-A buildings and classes B–G?
4. Do class-A buildings really **need less energy for heating**?
5. Which energy and structural variables are **correlated** (CO₂ emissions, electricity, renewables, building volume)?
6. Where are the high-class buildings **on the map** of Lombardy's municipalities, and how has this changed?

## 📊 Main findings

- From **2010 onwards** the share of buildings in the highest energy classes rises sharply, even more so in **2020–2024**. Residential buildings score better than non-residential ones.
- Non-renewable consumption per m² follows roughly a **Gamma distribution**, whose mean **decreases** for more recent buildings.
- Renewable consumption is roughly **exponential** for classes B–G, but higher and more evenly spread for class A.
- Class-A buildings have a **lower heating demand** even when they use similar amounts of renewable energy.
- **CO₂ emissions** are strongly correlated with non-renewable consumption; **electricity** use correlates with renewables (photovoltaics) and with the cooled building volume.

## 🧰 Methods

Data cleaning and filtering of outliers · histograms and distribution fits (`scipy.stats`) · box plots ·
correlation matrices · choropleth maps by municipality (GeoPandas) · animated GIFs over construction periods.

## ⚙️ How to run

```bash
pip install pandas numpy scipy matplotlib seaborn geopandas imageio jupyter
jupyter notebook Esame_Ascari.ipynb
```

The notebook reads `DataCostr19852026.csv`, an extract of the Lombardy EPC open data (buildings built 1985–2026),
which is **not included** in the repository because of its size.

## 🚧 To do

- Add formal statistical hypothesis tests to support the findings above.

## 🛠️ Stack

Python · pandas · NumPy · SciPy · Matplotlib · Seaborn · GeoPandas · Jupyter
