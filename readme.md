# Cross-Asset Price & Correlation Analysis: Gold, Oil, Bitcoin & USD

An exploratory data analysis (EDA) and statistical correlation project examining historical price dynamics and linear relationships across four major global financial assets: **Gold (`GC=F`)**, **Crude Oil (`CL=F`)**, **Bitcoin (`BTC-USD`)**, and the **US Dollar Index (`DX-Y.NYB`)** from **2018 to 2026**.

---

## Project Overview

Comparing financial assets directly by nominal price is misleading due to extreme differences in scale (for example, Bitcoin trades in the tens of thousands of dollars, while Crude Oil and the US Dollar Index trade below ~$110) and differences in market calendars (crypto trades 24/7, whereas commodities and currency indices trade on business days).

This project addresses both challenges through:
1. **Calendar Alignment:** Merging daily closing prices and removing non-overlapping trading days so all four time series align on identical dates.
2. **Feature Scaling (Z-Score Standardization):** Normalizing each asset's closing price using `StandardScaler` so their relative movements and volatility can be compared on a single scale.
3. **Statistical Correlation Analysis:** Quantifying pairwise linear relationships using a Pearson correlation matrix (`df.corr()`) and hypothesis testing (`scipy.stats.pearsonr`).

---

## Tech Stack

- **Language:** Python 3.11
- **Data Retrieval:** `yfinance`
- **Data Manipulation:** `pandas`
- **Preprocessing:** `scikit-learn` (`StandardScaler`)
- **Statistical Analysis:** `scipy` (`pearsonr`)
- **Visualization:** `matplotlib`, `seaborn`
- **Environment:** Jupyter Notebook (`.ipynb`) in PyCharm

---

## Methodology

1. **Data Collection (`yfinance`)**  
   Downloaded historical daily OHLCV data for `GC=F`, `CL=F`, `BTC-USD`, and `DX-Y.NYB` covering `2018-01-01` to `2026-11-23`.
2. **Data Cleaning & Alignment (`pandas`)**  
   Extracted the `Close` price series for each asset into a unified `DataFrame` and applied `.dropna()` to filter out weekends and market holidays where traditional assets do not trade.
3. **Unscaled vs. Individual Visualization (`matplotlib`)**  
   - Plotted all four nominal price series on one chart to demonstrate scale distortion.
   - Separated each asset into a `2x2` subplot grid to inspect individual trends on their native price axes.
4. **Z-Score Standardization (`StandardScaler`)**  
   Standardized each series to zero mean and unit variance ($z = \frac{x - \mu}{\sigma}$) and plotted all four normalized series together for direct trend comparison.
5. **Correlation & Significance Testing (`seaborn` & `scipy`)**  
   Generated a correlation heatmap and ran a two-tailed Pearson correlation test on the strongest pair (`BTC-USD` and `GC=F`).

---

## Key Findings (2018–2026)

| Asset Pair | Pearson $r$ | Relationship Strength & Direction |
| :--- | :---: | :--- |
| **Gold & Bitcoin** | **0.80** (`0.7964`, $p < 0.001$) | Strong positive (direct) correlation |
| **Crude Oil & US Dollar Index** | **0.44** | Moderate positive correlation |
| **Crude Oil & Bitcoin** | **0.29** | Weak positive correlation |
| **Gold & Crude Oil** | **0.26** | Weak positive correlation |
| **Bitcoin & US Dollar Index** | **0.25** | Weak positive correlation |
| **Gold & US Dollar Index** | **0.21** | Weak positive correlation |

- **No Inverse Relationships:** Across the full 2018–2026 window, all six asset pairs exhibited positive linear correlation coefficients of varying strength.
- **Strongest Co-Movement:** Gold and Bitcoin demonstrated the highest directional alignment ($r \approx 0.80$), moving closely together over the multi-year horizon.

---

## How to Run

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```
2. Install the required dependencies:
   ```bash
   pip install yfinance pandas matplotlib seaborn scikit-learn scipy jupyter
   ```
3. Open `tamrin.ipynb` in **PyCharm** or **Jupyter Notebook** and run all cells sequentially.

---

## Project Structure

```text
├── tamrin.ipynb   # Main Jupyter Notebook with data retrieval, scaling, plots, and correlation analysis
└── README.md      # Project documentation
```
