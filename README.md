# Stat 153: Introduction to Time Series

My homework from Stat 153 at UC Berkeley, Fall 2026, taught by Aditya Guntuboyina. It covers regression, spectral analysis, regularization, and ARIMA-type forecasting, applied to economic, financial, audio, EEG, climate, and search-trend data.

## Contents

| Homework | Methods | Data |
|---|---|---|
| [HW 1](homework/hw01.qmd) (R) | Bayesian linear regression, trend and Fourier seasonal models, 36-month forecast, polynomial degree selection | CPI, alcohol retail sales, Google Trends ("yahoo") |
| [HW 2](homework/hw02.ipynb) | Sinusoidal models, periodogram and DFT, change-point and piecewise-linear trend models, posterior sampling | Piano audio, Google Trends ("mask", "halloween", "golf"), US construction spending |
| [HW 3](homework/hw03.ipynb) | Ridge and LASSO trend estimation, cross-validation, Bayesian regularization, audio denoising | Federal minimum wage, Minnesota temperatures, piano audio, Google Trends ("golf") |
| [HW 4](homework/hw04.ipynb) | Spectral density estimation, AR models, order selection, log and differencing transformations, multi-step forecasts | EEG recordings, US population, alcohol retail sales, consumer spending on services |
| [HW 5](homework/hw05.ipynb) | ARMA and seasonal ARIMA, AIC/BIC selection, residual diagnostics, VAR, Granger causality, Kalman filter for MA(1) | Sunspots, 10-year Treasury yields, Google Trends ("golf", "aquarium"), S&P 500 and Nikkei 225 returns |

## Selected results

- **Forecasting golf searches (HW 5):** a seasonal ARIMA(1,1,1)×(0,1,1)₁₂ model had a 36-month test RMSE of about 5.2, compared with 6.8 for a seasonal-naive benchmark.
- **Denoising a piano note (HW 3):** LASSO on Fourier coefficients cut the RMSE from about 0.050 to 0.015. The best ridge fit reached 0.036.
- **Stock market spillover (HW 5):** adding past S&P 500 returns lowered the out-of-sample RMSE for Nikkei 225 returns by about 11%. Adding past Nikkei returns did not improve S&P 500 predictions.

## Tools

- **Python:** NumPy, pandas, Matplotlib, SciPy, statsmodels, CVXPY, librosa, MNE
- **R:** tidyverse, MASS, Quarto

## Running the code

The notebooks include saved outputs, so they can be read directly on GitHub. Data files are not included. Most of the data is public, from FRED, Google Trends, NOAA, PhysioNet, and SILSO.

## Note

Shared with the instructor's permission. If you are currently taking this course, please follow its academic integrity policy.
