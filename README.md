# Econometric Analysis of HDFC Bank's Stock Price and Returns Using Gretl

An econometric study of HDFC Bank Ltd.'s daily closing prices and returns from 29 September 2025 to 25 September 2026 using Gretl.

## 1. Introduction

This project analyses the stock price behaviour of HDFC Bank over a one-year period using econometric techniques. It examines the characteristics, trends and stationarity of stock prices and returns, and investigates the relationship between current and previous-trading-day returns using Gretl.

## 2. Objectives

1. To summarise the statistical characteristics of HDFC Bank's share price and return using descriptive statistics.
2. To examine the trend and volatility of price and return through graphical representation.
3. To test the stationarity of the price and return series using the Augmented Dickey–Fuller (ADF) test.
4. To estimate, using Ordinary Least Squares (OLS), the relationship between the current return and the previous day's return.

## 3. Data and Variables

- **Company:** HDFC Bank Ltd.
- **Price:** Daily closing price of HDFC Bank shares, taken from the National Stock Exchange of India (NSE). Raw closing prices were used, with no adjustment for dividends or corporate actions.
- **Return (R):** Simple daily return, calculated as \(R_t = P_t / P_{t-1} - 1\).
- **Lagged return (R₋₁):** Previous trading day's return.
- **Observed period:** 29 September 2025 to 25 September 2026.
- **Observations:** 246 price observations, giving 245 valid return observations. The first price has no previous price for comparison. The OLS regression uses 244 observations because the first return has no lagged value.
- **Data file:** [HDFC_Bank_Data.csv](data/HDFC_Bank_Data.csv), stored in the `data/` folder.

The CSV contains the columns `DATE`, `PRICE`, `RETURN` and `Rt-1`.

## 4. Methodology

The analysis applies the following techniques:

1. **Descriptive statistics** to summarise the distribution and variability of price and return.
2. **Time-series graphical analysis** to examine price trends and return fluctuations.
3. **Augmented Dickey–Fuller (ADF) unit-root test.** The null hypothesis (H₀) is that the series has a unit root (is non-stationary); the alternative hypothesis is that the series is stationary.
4. **OLS estimation of an AR(1) model** to examine the relationship between current return and the previous trading day's return. The null hypothesis (H₀) is that the previous return has no significant effect on the current return.

The significance level is **5%**.

## 5. Key Results

### 5.1 Descriptive statistics

| Statistic | Price | Return |
|---|---:|---:|
| Mean | 853.65 | -0.00095 |
| Median | 816.55 | -0.00095 |
| Minimum | 687.10 | -0.0532 |
| Maximum | 1009.50 | 0.0571 |
| Standard deviation | 106.02 | 0.0137 |
| Skewness | 0.178 | -0.029 |
| Excess kurtosis | -1.581 | 2.577 |

### 5.2 ADF unit-root tests

| Series | Test specification | p-value | Conclusion at 5% |
|---|---|---:|---|
| Price | Constant | 0.8309 | Non-stationary at level; do not reject H₀ |
| Price | Constant and trend | 0.5398 | Same conclusion |
| Return | Constant | 2.125e-13 | Stationary at level; reject H₀ |
| Return | Constant and trend | 8.553e-13 | Same conclusion |

### 5.3 AR(1) OLS regression

| Measure | Result |
|---|---:|
| Coefficient of R(t−1) | -0.011275 |
| Standard error | 0.0643 |
| t-statistic | -0.175 |
| p-value | 0.8611 |
| R-squared | 0.000127 |
| Durbin–Watson statistic | 1.992 |

The lagged-return coefficient is not statistically significant at the 5% level.

## 6. Key Findings

- The stock price shows a downward trend with considerable fluctuation during the observed period.
- Returns fluctuate around zero, with periods of higher volatility.
- The lagged return is not statistically significant in explaining the current return.
- The AR(1) model explains very little of the variation in current returns.

## 7. Limitations

1. The study covers a single stock over one year, so the results may not apply to other stocks or time periods.
2. Raw closing prices were used without adjustment for dividends or corporate actions, which may affect the measured returns.
3. The model includes only one lag (AR(1)); longer lags and other explanatory variables, such as market indices or trading volume, were not tested.
4. Formal normality and heteroskedasticity tests were not run.
5. The R-squared value is 0.000127, so the model explains almost none of the variation in current returns.

## 8. Conclusion

The study analyses HDFC Bank's stock price behaviour from 29 September 2025 to 25 September 2026 using 246 price observations and econometric techniques in Gretl. The graphical analysis shows fluctuations in the stock price, while the return series fluctuates around zero with periods of higher volatility. The ADF tests indicate that the stock price is non-stationary at level, whereas returns are stationary.

The OLS regression examines whether the previous period's return influences the current return. The lagged return is not statistically significant, with a p-value of 0.8611. The very low R-squared value also indicates that the model explains only a small portion of the variation in current returns. Overall, past returns do not provide a statistically significant explanation of current returns within the estimated AR(1) framework.

## 9. Tools Used

- **Gretl:** gretl-2026d
- **Data source:** National Stock Exchange of India (NSE)

## 10. How to Reproduce the Analysis in Gretl

1. Open Gretl and import `data/HDFC_Bank_Data.csv` using **File → Open data → Import → Import CSV** (menu wording may vary by platform/version).
2. Ensure the `DATE` column is recognised as the observation date and `PRICE` is numeric.
3. If reproducing the return series from prices, create a series using the simple-return formula: \(R_t = P_t/P_{t-1} - 1\). The first observation will be missing because no preceding price is available.
4. Create the lagged-return series using the previous observation of the return series (one trading-day lag).
5. Use Gretl's descriptive-statistics options to obtain summary statistics for `PRICE` and `RETURN`.
6. Generate time-series plots for price and return to inspect their trends and fluctuations.
7. Run the Augmented Dickey–Fuller test separately for `PRICE` and `RETURN`, using the constant specification and the constant-and-trend specification. Interpret the p-values at the 5% significance level.
8. Estimate the AR(1) OLS regression with `RETURN` as the dependent variable and its one-period lag as the explanatory variable. Review the coefficient, standard error, t-statistic, p-value, R-squared and Durbin–Watson statistic.

No Gretl script was saved for this project; the workflow is described here for reproducibility.

## 11. Academic Details

- **Student:** Devika E
- **Department:** Department of English Language & Literature
- **Institution:** St. Joseph's College (Autonomous), Devagiri
- **Course:** Fundamentals of Econometrics
- **Semester:** 5
- **Submitted to:** Dr. Anish Sebastian, Department of Commerce

## 12. References

- National Stock Exchange of India. (2026). *HDFC Bank Ltd daily closing prices, 29 September 2025 – 25 September 2026.* Retrieved 25 September 2026, from https://www.nseindia.com
- Gretl. *gretl-2026d.* https://gretl.sourceforge.net

## 13. Disclaimer

This is an academic project and is not investment advice.
