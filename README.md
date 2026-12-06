# CDS-Bootstrap-Matlab

MATLAB library, written for the *Financial Engineering* course of my MSc in Mathematical Engineering (Politecnico di
Milano). It builds the **survival-probability curve** P(t₀, tᵢ) and the **piecewise-constant hazard-rate curve** λ of a reference
entity from its CDS par spreads, after bootstrapping the risk-free discount curve that the CDS legs are discounted on.

## Pipeline

1. **Discount curve** (`bootstrap.m`, `readExcelData.m`, `zeroRates.m`). The bootstrap reads bid/ask quotes and uses
   their mid-prices:
   - **deposits** give the short end directly (Act/360);
   - **STIR futures** give forward discount factors. The discount at each value date comes from linear interpolation
     of zero rates, or flat extrapolation;
   - **swaps** give the long end. Missing annual swap rates are filled by spline interpolation, then the curve is
     bootstrapped one maturity at a time on 30/360 fixed legs.
2. **CDS curve** (`bootstrapCDS.m`). One entry point dispatches to the chosen method with `flag`:

| `flag` | File | Method |
|---|---|---|
| 1 | `bootstrapCDS_NOaccrual.m` | Exact bootstrap, ignoring the premium accrued between the last payment date and default. |
| 2 | `bootstrapCDS_accrual.m` | Exact bootstrap including the accrual term (half a period of premium on default). |
| 3 | `bootstrapCDS_JT.m` | Jarrow–Turnbull approximation: λ = S / (1 − R), constant up to each maturity. |

For each maturity tᵢ the bootstrap solves *premium leg = protection leg*:

```
S_i · Σ_j δ(t_{j-1}, t_j) B(t₀, t_j) P(t₀, t_j)   [+ accrual: S_i · Σ_j δ/2 · B(t₀, t_j) (P(t₀, t_{j-1}) − P(t₀, t_j))]
    = (1 − R) · Σ_j B(t₀, t_j) (P(t₀, t_{j-1}) − P(t₀, t_j))
```

Only P(t₀, tᵢ) is unknown at step i, so it has a closed form. The hazard rates then follow from
λᵢ = −ln(P(t₀, tᵢ) / P(t₀, tᵢ₋₁)) / (tᵢ − tᵢ₋₁). The derivation is commented in full in `bootstrapCDS_NOaccrual.m` and
`bootstrapCDS_accrual.m`.

## Running it

Open MATLAB in the repository folder and run `LIB_BOOTSTRAP_CDS.m`. The script:
- prints the survival probabilities and hazard rates for the three methods;
- prints the differences between the methods;
- plots both curves.

Change `spreadsCDS`, `recovery` and `datesCDS` at the top of the script to bootstrap another name.

Results on the bundled data (settlement 2 Feb 2023, spreads 40 to 52 bp, R = 40%):

| Maturity | P, no accrual | P, with accrual | P, Jarrow–Turnbull | λ, with accrual |
|---|---|---|---|---|
| 1y | 0.98682 | 0.98674 | 0.98672 | 0.00667 |
| 2y | 0.97835 | 0.97823 | 0.97822 | 0.00869 |
| 3y | 0.96928 | 0.96911 | 0.96913 | 0.00936 |
| 4y | 0.96014 | 0.95992 | 0.95997 | 0.00953 |
| 5y | 0.95043 | 0.95017 | 0.95023 | 0.01021 |
| 6y | 0.94125 | 0.94095 | 0.94105 | 0.00969 |

The accrual term moves P by at most 3 × 10⁻⁴: it is about two orders of magnitude smaller than the other terms, which
is why it is usually neglected. Jarrow–Turnbull stays within 10⁻⁴ of the exact curve. Its hazard rate at tᵢ is close
to the average of the exact rates up to tᵢ.

## Limits

`bootstrap.m` is written for the bundled dataset: the swap schedule (1 February from 2025) and the first swap coupon
date (2 Feb 2024) are hard-coded. Using another market date means changing those lines.

## Requirements

MATLAB with the Financial Toolbox (`yearfrac`, `busdate`). Reading the Excel file uses `xlsread`. The `.mat` files hold the same
market data, for machines without Excel support.

## Related repositories

- [Credit-Derivatives-Statistical-Arbitrage](https://github.com/NoeDebrois/Credit-Derivatives-Statistical-Arbitrage):
  credit pairs trading prototype (iTraxx, iBoxx, cointegration, Kalman filter).
- [Levy-Option-Pricing-Matlab](https://github.com/NoeDebrois/Levy-Option-Pricing-Matlab): option pricing under Lévy
  models (FFT, CONV, Monte Carlo, PDE/PIDE).
- [MSc-Mathematical-Engineering](https://github.com/NoeDebrois/MSc-Mathematical-Engineering): the rest of my MSc coursework.
