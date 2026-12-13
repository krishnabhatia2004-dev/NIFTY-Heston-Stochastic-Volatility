# NIFTY-Heston-Stochastic-Volatility
Calibration and empirical evaluation of the Heston stochastic volatility model for NIFTY index options.
# Calibration and Empirical Evaluation of the Heston Stochastic Volatility Model for NIFTY Index Options

## 1. Project Overview

This project investigates the empirical performance of the Heston stochastic volatility model in pricing European call options on the NIFTY 50 index.

The Black–Scholes model assumes constant volatility, whereas the Heston model allows volatility to evolve stochastically over time. This provides a framework for examining volatility dynamics and their implications for option pricing.

The project focuses on calibrating the Heston model to observed NIFTY call-option market prices, evaluating its pricing performance against a constant-volatility Black–Scholes benchmark, and assessing its out-of-sample performance.

## 2. Research Objectives

- Implement the Heston stochastic volatility model.
- Estimate model parameters using observed NIFTY option prices.
- Evaluate the model's in-sample pricing performance.
- Compare Heston pricing with the Black–Scholes benchmark.
- Examine parameter sensitivity and pricing residuals.
- Analyse implied volatility patterns.
- Conduct out-of-sample validation.

## 3. Theoretical Framework

The Heston model describes the underlying asset price and its instantaneous variance through two stochastic differential equations:

**Asset price process**

\[
dS_t=(r-q)S_tdt+\sqrt{v_t}S_tdW_t^S
\]

**Variance process**

\[
dv_t=\kappa(\theta-v_t)dt+\sigma_v\sqrt{v_t}dW_t^v
\]

with correlated Brownian motions:

\[
dW_t^S dW_t^v=\rho dt
\]

The model is characterised by five parameters:

| Parameter | Interpretation |
|---|---|
| κ | Mean-reversion speed |
| θ | Long-run variance |
| σᵥ | Volatility of variance |
| ρ | Correlation between asset and variance shocks |
| v₀ | Initial variance |

European call options are priced using the Heston characteristic-function approach and numerical Fourier integration.

## 4. Dataset

The empirical analysis uses NIFTY 50 call-option observations.

The calibration dataset contains:
- 360 observations
- Option type: Call (CE)
- Strike prices
- Underlying index values
- Time to expiry
- Observed market prices
- Market implied volatilities
- Expiry dates

The risk-free interest rate used in the analysis is 5.51%, with zero dividend yield assumed.

## 5. Methodology

The project follows these steps:

1. Data preparation and construction of time-to-expiry variables.
2. Implementation of the Heston characteristic function.
3. Numerical option pricing through Fourier integration.
4. Parameter estimation using bounded nonlinear least squares.
5. Multi-start calibration to examine numerical stability.
6. Comparison with the Black–Scholes benchmark.
7. Parameter sensitivity analysis.
8. Residual diagnostics.
9. Implied volatility analysis.
10. Out-of-sample validation using an expiry-stratified 80:20 train-test split.

## 6. Key Empirical Findings

### In-sample comparison

| Model | RMSE | MAE |
|---|---:|---:|
| Black–Scholes | 14.1601 | 8.8105 |
| Heston | 10.9572 | 5.6217 |

The calibrated Heston model achieves a lower pricing RMSE and MAE than the constant-volatility Black–Scholes benchmark in the full sample.

### Out-of-sample comparison

| Model | RMSE | MAE |
|---|---:|---:|
| Black–Scholes | 15.0597 | 9.4195 |
| Heston | 10.2009 | 5.6177 |

The Heston model also performs better on the overall held-out sample. However, its performance varies across expiry groups.

## 7. Repository Structure

```text
NIFTY-Heston-Stochastic-Volatility/
│
├── data/
│   └── NIFTY_calls_for_calibration.csv
│
├── notebooks/
│   └── Heston model implementation and calibration notebooks
│
├── results/
│   └── Calibration, parameter estimates,
│       pricing metrics and validation outputs
│
├── figures/
│   └── Empirical plots and diagnostic figures
│
├── report/
│   └── Heston_NIFTY_Research_Report_Revised.docx
│
└── README.md
```

## 8. Tools and Technologies

- Python
- NumPy
- Pandas
- SciPy
- Matplotlib
- Jupyter Notebook

## 9. Limitations and Further Research

The analysis is based on a specific sample of NIFTY call options and should not be interpreted as a universal assessment of stochastic-volatility models.

The out-of-sample exercise uses a random expiry-stratified holdout rather than a chronological forecasting design. Further research could examine alternative calibration objectives, different volatility models, and time-based validation.

## 10. Research Report

The detailed research report is available in the report/Heston_NIFTY_REPORT.pdf


[Read the Full Heston Model Research Report](data/notebooks/results/figures/report/Heston_NIFTY_REPORT.pdf)

---

**Project:** Calibration and Empirical Evaluation of the Heston Stochastic Volatility Model for NIFTY Index Options.
