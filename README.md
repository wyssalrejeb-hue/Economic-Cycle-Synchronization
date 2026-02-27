 📊 Comparative Economic Cycle Analysis: USA vs. China (2000-2024)

## Overview
This project analyzes the industrial production cycles of the USA and China using advanced econometric techniques. The goal is to identify structural breaks, date business cycles, and model regime-switching volatility.

## 🛠 Methodology
1.  **Filtering:** Applied Hodrick-Prescott (HP) and Baxter-King (BP) filters to extract cyclical components.
2.  **Unit Root Testing:** Conducted Perron, Zivot-Andrews, and Lumsdaine-Papell tests to check for stationarity with structural breaks.
3.  **Cycle Dating:** Used the Bry-Boschan algorithm to identify Peaks and Troughs.
4.  **Modeling:** Estimated a 2-Regime Markov-Switching VAR (MS-VAR) to capture volatility changes.

## 📈 Key Results
| Country | Major Break Point | Recession Regime Probability |
| :--- | :--- | :--- |
| **USA** | 2008 (Financial Crisis) | High Volatility (Sigma ≈ 62.7) |
| **China** | 2020 (Pandemic) | High Volatility (Sigma ≈ 40.8) |

## 📂 Files
- `data/`: Raw time series data.
- `src/analysis_code.py`: Python reproduction of the analysis.
- `index.html`: Interactive dashboard of results.

## 📄 Statistical Output
Full EViews/R logs available in `output_logs.txt`.
