# Financial-Engineering

MATLAB code from the *Financial Engineering* course of my MSc in Mathematical Engineering (Politecnico di Milano).
It is built as a small library of reusable pricing and calibration routines.

## Contents

| Folder | What it does |
|---|---|
| [`CDS_BOOTSTRAP`](CDS_BOOTSTRAP) | Bootstraps a discount curve from deposits, futures and swaps, then a **survival-probability and hazard-rate curve from CDS spreads**, using three methods: no accrual, with accrual, and Jarrow–Turnbull. |

## CDS bootstrap in one picture

The demo (`CDS_BOOTSTRAP/LIB_BOOTSTRAP_CDS.m`) uses market data with settlement on 2 Feb 2023. It takes CDS spreads of
40, 44, 47, 49, 51 and 52 bp for maturities of 1 to 6 years, with a 40% recovery rate. It gives:

| Maturity | Survival probability, exact (with accrual) | Hazard rate, exact | Survival probability, Jarrow–Turnbull |
|---|---|---|---|
| 1y | 98.67% | 0.67% | 98.67% |
| 2y | 97.82% | 0.87% | 97.82% |
| 3y | 96.91% | 0.94% | 96.91% |
| 4y | 95.99% | 0.95% | 96.00% |
| 5y | 95.02% | 1.02% | 95.02% |
| 6y | 94.10% | 0.97% | 94.10% |

Ignoring the accrual term changes the survival probabilities by at most 3 × 10⁻⁴. The Jarrow–Turnbull shortcut
(λ = S / (1 − R)) stays within 10⁻⁴ of the exact bootstrap. See the [folder README](CDS_BOOTSTRAP) for the method.

## Requirements

MATLAB with the Financial Toolbox (`yearfrac`, `busdate`). Reading the Excel file uses `xlsread`. The `.mat` files hold the same
market data, for machines without Excel support.

## Related repositories

- [Credit-Derivatives-Statistical-Arbitrage](https://github.com/NoeDebrois/Credit-Derivatives-Statistical-Arbitrage):
  credit pairs trading prototype (iTraxx, iBoxx, cointegration, Kalman filter).
- [Levy-Option-Pricing-Matlab](https://github.com/NoeDebrois/Levy-Option-Pricing-Matlab): option pricing under Lévy
  models (FFT, CONV, Monte Carlo, PDE/PIDE).
- [MSc-Mathematical-Engineering](https://github.com/NoeDebrois/MSc-Mathematical-Engineering): the rest of my MSc coursework.
