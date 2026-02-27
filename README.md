# 📊 Comparative Economic Cycle Analysis: USA vs. China (2000-2024)

<div align="center">

**Advanced Econometric Analysis using HP/BP Filters, Structural Break Unit Root Tests & Markov-Switching VAR Models**

</div>

---

## 📑 Table of Contents

- [🎯 Project Overview](#-project-overview)
- [📁 Repository Structure](#-repository-structure)
- [📊 Descriptive Statistics](#-descriptive-statistics)
- [🔬 Unit Root Tests with Structural Breaks](#-unit-root-tests-with-structural-breaks)
- [📈 Business Cycle Dating (Bry-Boschan)](#-business-cycle-dating-bry-boschan)
- [⚖️ Asymmetry Tests](#️-asymmetry-tests)
- [🔄 Markov-Switching VAR Analysis](#-markov-switching-var-analysis)
- [📄 Full Statistical Output](#-full-statistical-output)
- [🛠️ Technical Stack](#️-technical-stack)
- [🚀 Quick Start](#-quick-start)
- [📚 References](#-references)
- [👤 Author](#-author)

---

## 🎯 Project Overview

This project conducts a comprehensive comparative analysis of business cycles in the **United States** and **China** using monthly Industrial Production Index (IPI) data from **2000–2024**.

### 🔑 Key Objectives

✅ Extract cyclical components using **Hodrick-Prescott (HP)** and **Baxter-King (BP)** filters  
✅ Test for stationarity with **structural break unit root tests** (Perron, Zivot-Andrews, Lumsdaine-Papell)  
✅ Identify business cycle turning points using the **Bry-Boschan algorithm**  
✅ Model regime-switching volatility with **2-Regime Markov-Switching VAR (MS-VAR)**  
✅ Compare asymmetry patterns and volatility dynamics between economies

### 🌍 Economic Context

| Country | Major Structural Breaks Identified | Key Events |
|---------|-----------------------------------|------------|
| **🇺🇸 USA** | 2008-2009, 2020-2021 | Financial Crisis, Pandemic Shock |
| **🇨🇳 China** | 2008-2009, 2020-2021 | Global Crisis Spillover, Pandemic Impact |

---

## 📁 Repository Structure

---


---

## 📊 Descriptive Statistics

### Raw Industrial Production Index (IPI)

| Statistic | 🇨🇳 China (IPIR) | 🇺🇸 USA (IPIR) |
|-----------|----------------|---------------|
| **Mean** | 1.236480 | 0.433412 |
| **Median** | 1.165200 | 0.423951 |
| **Maximum** | 1.702889 | 0.542613 |
| **Minimum** | 0.769394 | 0.326892 |
| **Std. Dev.** | 0.257092 | 0.055702 |
| **Skewness** | 0.225817 | -0.008570 |
| **Kurtosis** | 1.571533 | 2.126999 |
| **Jarque-Bera** | 27.68206*** | 9.403247*** |
| **Probability** | 0.000001 | 0.009081 |
| **Observations** | 296 | 296 |

***p < 0.01 — Raw series exhibit non-normality**

### Filtered Cyclical Components (HP & BP Filters)

| Metric | China (HP) | China (BP) | USA (HP) | USA (BP) |
|--------|-----------|-----------|----------|----------|
| **Mean** | -0.000663 | -0.000031 | -0.000126 | -0.000004 |
| **Median** | 0.000656 | -0.000054 | 0.000185 | 0.000020 |
| **Maximum** | 0.110883 | 0.009464 | 0.017199 | 0.003561 |
| **Minimum** | -0.181775 | -0.009111 | -0.051725 | -0.003830 |
| **Std. Dev.** | 0.034588 | 0.002440 | 0.008628 | 0.000746 |
| **Skewness** | -1.018256 | -0.118002 | -1.933735 | -0.900887 |
| **Kurtosis** | 8.568468 | 5.501126 | 10.95329 | 12.38683 |
| **Jarque-Bera** | 416.0034*** | 74.68406*** | 925.5106*** | 1081.081*** |
| **Probability** | 0.000000 | 0.000000 | 0.000000 | 0.000000 |
| **Observations** | 284 | 284 | 284 | 284 |

***p < 0.01 — Filtered series exhibit significant non-normality with fat tails, supporting regime-switching specifications**

---

## 🔬 Unit Root Tests with Structural Breaks

### 🇺🇸 USA: Summary of Unit Root Test Results

#### HP Filter

| Test | Break Date | T-Statistic | 5% Critical Value | Conclusion |
|------|------------|-------------|------------------|------------|
| **Perron (Constant)** | 2020:01 | -8.29723 | -5.10 | ✅ Stationary |
| **Perron (Trend)** | 2020:01 | -8.27944 | -5.08 | ✅ Stationary |
| **Perron (Constant+Trend)** | 2000:10 | -6.77438 | -4.36 | ✅ Stationary |
| **Zivot-Andrews (Constant)** | 2009:07 | -4.89665* | -4.80 | ✅ Stationary |
| **Zivot-Andrews (Trend)** | 2004:04 | -4.82640* | -4.42 | ✅ Stationary |
| **Zivot-Andrews (Both)** | 2004:04 | -5.18178* | -5.08 | ✅ Stationary |
| **Lumsdaine-Papell (Constant)** | 2007:12, 2019:03 | -5.0060 | -6.16 | ❌ Non-Stationary |
| **Lumsdaine-Papell (Trend)** | 2004:04, 2008:08 | -4.8801 | -6.62 | ❌ Non-Stationary |
| **Lumsdaine-Papell (Both)** | 2005:11, 2009:06 | -5.5534 | -6.75 | ❌ Non-Stationary |

#### BP Filter

| Test | Break Date | T-Statistic | 5% Critical Value | Conclusion |
|------|------------|-------------|------------------|------------|
| **Perron (Constant)** | 2019:07 | -9.64411 | -5.10 | ✅ Stationary |
| **Perron (Trend)** | 2003:06 | -9.70091 | -5.08 | ✅ Stationary |
| **Zivot-Andrews (Constant)** | 2009:07 | -5.90384** | -4.80 | ✅ Stationary |
| **Zivot-Andrews (Trend)** | 2004:08 | -5.79166** | -4.42 | ✅ Stationary |
| **Zivot-Andrews (Both)** | 2020:09 | -5.96736** | -5.08 | ✅ Stationary |
| **Lumsdaine-Papell (Constant)** | 2008:06, 2019:08 | -6.2216 | -6.16 | ✅ Stationary |

### 🇨🇳 China: Summary of Unit Root Test Results

#### HP Filter

| Test | Break Date | T-Statistic | 5% Critical Value | Conclusion |
|------|------------|-------------|------------------|------------|
| **Perron (Constant)** | 2020:03 | -7.01231 | -5.10 | ✅ Stationary |
| **Perron (Trend)** | 2020:03 | -6.61988 | -5.08 | ✅ Stationary |
| **Zivot-Andrews (Constant)** | 2008:07 | -5.00796* | -4.80 | ✅ Stationary |
| **Zivot-Andrews (Trend)** | 2006:12 | -4.61303* | -4.42 | ✅ Stationary |
| **Zivot-Andrews (Both)** | 2008:07 | -5.32218* | -5.08 | ✅ Stationary |
| **Lumsdaine-Papell (Constant)** | 2008:07, 2020:02 | -5.9970 | -6.16 | ❌ Non-Stationary |

#### BP Filter

| Test | Break Date | T-Statistic | 5% Critical Value | Conclusion |
|------|------------|-------------|------------------|------------|
| **Perron (Constant)** | 2019:09 | -8.58992 | -5.10 | ✅ Stationary |
| **Perron (Trend)** | 2019:09 | -8.54288 | -5.08 | ✅ Stationary |
| **Zivot-Andrews (Constant)** | 2008:10 | -5.56468** | -4.80 | ✅ Stationary |
| **Zivot-Andrews (Trend)** | 2004:09 | -5.30468** | -4.42 | ✅ Stationary |
| **Zivot-Andrews (Both)** | 2008:10 | -5.84033** | -5.08 | ✅ Stationary |
| **Lumsdaine-Papell (Constant)** | 2008:10, 2019:10 | -6.5968 | -6.16 | ✅ Stationary |

> 💡 **Interpretation**: Most tests reject the unit root null hypothesis after accounting for structural breaks, confirming that filtered cyclical components are stationary and suitable for business cycle analysis.

---

## 📈 Business Cycle Dating (Bry-Boschan Algorithm)

### 🇺🇸 USA: Identified Turning Points (HP Filter)

| Peak | Trough | Expansion (mo) | Recession (mo) |
|------|--------|---------------|----------------|
| 2000:06 | 2001:10 | — | 16 |
| 2003:01 | 2005:04 | 15 | 27 |
| 2007:05 | 2008:10 | 29 | 17 |
| 2009:11 | 2012:06 | 13 | 31 |
| 2013:10 | 2015:08 | 16 | 22 |
| 2019:02 | 2020:03 | 42 | 13 |
| 2021:03 | 2022:06 | 12 | 15 |

**Average Duration:** Expansion = 16.4 months | Recession = 15.2 months

### 🇺🇸 USA: Identified Turning Points (BP Filter)

| Peak | Trough | Expansion (mo) | Recession (mo) |
|------|--------|---------------|----------------|
| 2001:08 | — | — | — |
| 2006:04 | 2006:12 | 56 | 8 |
| 2007:07 | 2008:11 | 15 | 16 |
| 2009:12 | 2010:09 | 29 | 9 |
| 2011:11 | 2012:06 | 23 | 7 |
| 2013:09 | 2015:06 | 22 | 21 |
| 2018:04 | 2018:09 | 55 | 5 |
| 2019:08 | 2020:02 | 16 | 6 |
| 2021:03 | 2022:04 | 19 | 13 |
| 2022:10 | 2023:08 | 19 | 10 |

**Average Duration:** Expansion = 13.7 months | Recession = 11.9 months

### 🇨🇳 China: Identified Turning Points (HP Filter)

| Peak | Trough | Expansion (mo) | Recession (mo) |
|------|--------|---------------|----------------|
| 2001:11 | — | — | — |
| 2002:07 | 2003:06 | 8 | 11 |
| 2005:02 | 2005:10 | 20 | 8 |
| 2008:01 | 2009:05 | 27 | 16 |
| 2010:08 | 2011:06 | 15 | 10 |
| 2012:01 | 2012:10 | 19 | 9 |
| 2014:12 | 2017:01 | 26 | 25 |
| 2018:11 | 2020:05 | 22 | 18 |
| 2021:06 | 2023:01 | 13 | 19 |

**Average Duration:** Expansion = 13.4 months | Recession = 17.1 months

### 🇨🇳 China: Identified Turning Points (BP Filter)

| Peak | Trough | Expansion (mo) | Recession (mo) |
|------|--------|---------------|----------------|
| 2001:12 | — | — | — |
| 2002:06 | 2003:07 | 6 | 13 |
| 2005:03 | 2005:10 | 33 | 7 |
| 2008:03 | 2009:05 | 36 | 14 |
| 2010:08 | 2011:06 | 29 | 10 |
| 2012:03 | 2012:10 | 19 | 7 |
| 2019:11 | 2020:06 | 92 | 7 |
| 2023:07 | — | 44 | — |

**Average Duration:** Expansion = 8.8 months | Recession = 13.4 months

> 📌 **Note**: Recession durations are generally shorter in the USA, while China exhibits longer expansion phases post-2010.

---

## ⚖️ Asymmetry Tests

### USA Cyclical Asymmetry

#### HP Filter
| Test | Statistic | p-value | Interpretation |
|------|-----------|---------|---------------|
| **Triples Test** | -0.70556 | 0.48046 | ✅ Symmetric cycles |
| **Sichel Test (Skewness)** | -1.075033 | 0.000000*** | ⚠️ Negative skew: steep contractions |
| **Sichel Test (Kurtosis)** | 5.899364 | 0.000000*** | ⚠️ Fat tails |
| **Jarque-Bera** | 486.245097 | 0.000000*** | ❌ Normality rejected |

#### BP Filter
| Test | Statistic | p-value | Interpretation |
|------|-----------|---------|---------------|
| **Triples Test** | 0.25168 | 0.80129 | ✅ Symmetric cycles |
| **Sichel Test (Skewness)** | -0.118636 | 0.416851 | ✅ No significant skew |
| **Sichel Test (Kurtosis)** | 2.567268 | 0.000000*** | ⚠️ Fat tails |
| **Jarque-Bera** | 78.658088 | 0.000000*** | ❌ Normality rejected |

### China Cyclical Asymmetry

#### HP Filter
| Test | Statistic | p-value | Interpretation |
|------|-----------|---------|---------------|
| **Triples Test** | -1.80678 | 0.07080* | ⚠️ Marginally asymmetric |
| **Sichel Test (Skewness)** | -1.944018 | 0.000000*** | ⚠️ Strong negative skew |
| **Sichel Test (Kurtosis)** | 8.116521 | 0.000000*** | ⚠️ Fat tails |
| **Jarque-Bera** | 958.437760 | 0.000000*** | ❌ Normality rejected |

#### BP Filter
| Test | Statistic | p-value | Interpretation |
|------|-----------|---------|---------------|
| **Triples Test** | -0.24092 | 0.80962 | ✅ Symmetric cycles |
| **Sichel Test (Skewness)** | -0.905621 | 0.000000*** | ⚠️ Negative skew |
| **Sichel Test (Kurtosis)** | 9.574724 | 0.000000*** | ⚠️ Fat tails |
| **Jarque-Bera** | 1123.645156 | 0.000000*** | ❌ Normality rejected |

> ***p < 0.01 — Both economies show evidence of "steep recession, gradual recovery" patterns with fat-tailed distributions.**

---

## 🔄 Markov-Switching VAR Analysis

### Model Specification

- **Model**: MS(2)-VAR(1) — 2 Regimes, 1 Lag
- **Estimation**: Maximum Likelihood (BFGS Algorithm)
- **Convergence**: Achieved (Code = 0.00)
- **Software**: MSVARlib (Benoit Bellone, 2004)

### 🇺🇸 USA: MS-VAR Results (HP Filtered Cycles)

#### Transition Probabilities
| From → To | Regime 1 (Low Vol) | Regime 2 (High Vol) |
|-----------|-------------------|---------------------|
| **Regime 1** | 0.668942 | 0.331058 |
| **Regime 2** | 0.331058 | 0.668941 |

#### Ergodic Probabilities
| Regime | Probability |
|--------|-------------|
| **Regime 1** | 0.50000076 |
| **Regime 2** | 0.49999924 |

#### Volatility by Regime (Sigma)
| Regime | Sigma |
|--------|-------|
| **Low Volatility** | 3932.65 |
| **High Volatility** | 965.08 |

#### Model Diagnostics
| Criterion | Value |
|-----------|-------|
| **Log Likelihood** | -3248.01 |
| **AIC** | 15.544 |
| **BIC** | 15.594 |
| **Observations** | 295 |
| **Parameters** | 16 |
| **Jarque-Bera (Residuals)** | 3838.80*** |

### 🇺🇸 USA: MS-VAR Results (BP Filtered Cycles)

#### Transition Probabilities
| From → To | Regime 1 (Low Vol) | Regime 2 (High Vol) |
|-----------|-------------------|---------------------|
| **Regime 1** | 0.668990 | 0.331010 |
| **Regime 2** | 0.331010 | 0.668991 |

#### Ergodic Probabilities
| Regime | Probability |
|--------|-------------|
| **Regime 1** | 0.49999882 |
| **Regime 2** | 0.50000118 |

#### Volatility by Regime (Sigma)
| Regime | Sigma |
|--------|-------|
| **Low Volatility** | 4085.50 |
| **High Volatility** | 1355.62 |

#### Model Diagnostics
| Criterion | Value |
|-----------|-------|
| **Log Likelihood** | -3236.13 |
| **AIC** | 15.743 |
| **BIC** | 15.794 |
| **Observations** | 289 |
| **Parameters** | 16 |
| **Jarque-Bera (Residuals)** | 2926.40*** |

### 🇨🇳 China: MS-VAR Results (HP Filtered Cycles)

#### Transition Probabilities
| From → To | Regime 1 (Low Vol) | Regime 2 (High Vol) |
|-----------|-------------------|---------------------|
| **Regime 1** | 0.668942 | 0.331058 |
| **Regime 2** | 0.331058 | 0.668941 |

#### Ergodic Probabilities
| Regime | Probability |
|--------|-------------|
| **Regime 1** | 0.50000076 |
| **Regime 2** | 0.49999924 |

#### Volatility by Regime (Sigma)
| Regime | Sigma |
|--------|-------|
| **Regime 1** | 3932.65 |
| **Regime 2** | 965.08 |

#### Model Diagnostics
| Criterion | Value |
|-----------|-------|
| **Log Likelihood** | -3248.01 |
| **AIC** | 15.544 |
| **BIC** | 15.594 |
| **Observations** | 295 |
| **Parameters** | 16 |
| **Jarque-Bera (Residuals)** | 3838.80*** |

### Model Diagnostics Summary

| Criterion | USA (HP) | USA (BP) | China (HP) |
|-----------|----------|----------|-----------|
| **Jarque-Bera (Residuals)** | 3838.80*** | 2926.40*** | 3838.80*** |
| **Normality Rejected?** | ✅ Yes | ✅ Yes | ✅ Yes |
| **Convergence Code** | 0.00 | 0.00 | 0.00 |

> ***p < 0.01 — Residual non-normality supports the MS-VAR specification over linear VAR. Both economies exhibit two distinct volatility regimes with approximately 67% probability of remaining in the same regime.**

---

## 📄 Full Statistical Output

<details>
<summary>📂 <b>Click to expand: Complete EViews/R Console Output</b></summary>

### USA HP Filter — Perron Test (Constant)
```text
break date TB = 2020:01  statistic t(alpha==1) = -8.29723
critical values at 5%: -5.10 (100 obs), -4.80 (infinite)
number of lag retained: 11
=> REJECT unit root at 5% level
Breakpoint: 2009:07 | Test Stat: -4.89665* | Crit Value (5%): -4.80
=> REJECT unit root at 5% level
Centered R²: 0.379 | Durbin-Watson: 2.018
Transition Matrix P[i,j]:
[0.6689  0.3311]
[0.3311  0.6689]
Ergodic Probabilities: [0.5000, 0.5000]
Sigma Regime 1: 3932.65 | Sigma Regime 2: 965.08
Log Likelihood: -3248.01 | Convergence Code: 0.00
Peaks     Troughs
2000:06   2001:10
2003:01   2005:04
2007:05   2008:10
2009:11   2012:06
2013:10   2015:08
2019:02   2020:03
2021:03   2022:06
Skewness: -1.075033 | p-value: 0.000000***
Kurtosis (excess): 5.899364 | p-value: 0.000000***
=> Significant negative skew and fat tails
BIC: 15.594 | AIC: 15.544 | HQ: 15.564
Jarque-Bera: 3838.80 | p-value: 0.000***
Normality hypothesis REJECTED at 1%
# Load processed data
source("src/01_data_preprocessing.R")

# Generate descriptive statistics table
source("src/02_filtering.R")
print(descriptive_stats_table)

# Export to Markdown
write.table(descriptive_stats_table, "output/descriptive_stats.md", sep="|")

# 1. Clone the repository
git clone https://github.com/wyssalrejeb-hue/economic-cycle-analysis.git
cd economic-cycle-analysis

# 2. Install dependencies (if using renv)
R -e "renv::restore()"

# 3. Execute analysis pipeline
Rscript src/01_data_preprocessing.R
Rscript src/02_filtering.R
Rscript src/03_unit_root_tests.R
Rscript src/04_cycle_dating.R
Rscript src/05_ms_var_model.R
Rscript src/06_asymmetry_tests.R
Rscript src/07_visualization.R

# 4. View results in output/ folder
