# Life Insurance Premium Modelling

A quantitative actuarial and probabilistic modelling project in R comparing **exact closed-form discrete survival distributions** against **Monte Carlo simulations** to price life annuities and life insurance policies.

## Mathematical Overview
Given age-specific annual mortality rates $q_x$ (sourced from ONS 2021–2023 UK male life tables) and age-dependent mortality improvement factors $r_x$, the model constructs the discrete probability mass function (PMF) and cumulative distribution function (CDF) of residual lifetime $T_x$:

$$\mathbb{P}(T_x = n) = \tilde{q}_{x+n-1} \prod_{k=0}^{n-2} (1 - \tilde{q}_{x+k})$$

where $\tilde{q}_{x+k}$ denotes the improvement-adjusted mortality rate. Using both the exact distribution and large-scale Bernoulli sequence simulations, the scripts compute:
- **Residual life expectancy** $\mathbb{E}[T_x]$ and upper tail quantiles (e.g., 95th percentile survival horizon).
- **Actuarial present value pricing:** Comparing break-even premiums under an Expected Present Value ($\text{EPV}$) formulation against a deterministic Net Present Value ($\text{NPV} = 0$) benchmark at effective annual interest rate $i$.
- **Empirical convergence:** Demonstrating agreement between simulated survival histograms and closed-form PMFs as sample size increases (Law of Large Numbers).

## Repository Structure
- `Life_premiums2vdet.R` — **Deterministic model:** Computes exact survival PMF/CDF, expected lifetime, quantiles, and EPV vs. NPV annuity premiums with mortality improvement adjustments.
- `Life_premiums2vsim.R` — **Monte Carlo model:** Simulates $N$ individual survival trajectories via sequential Bernoulli trials to estimate empirical PMF/CDF, quantiles, and policy pricing.
- `demos/Life_premiums.R` — Early baseline comparison across all ages $0\text{–}101$ verifying convergence between deterministic and simulated expected lifetimes.
- `demos/Life_capital.R` — Exploratory nested simulation evaluating worst-case (earliest-death) order statistics across repeated trials for tail-risk / capital intuition.

## Model Assumptions & Limitations
- Uses discrete annual time steps (ages $0\text{–}101$, with terminal mortality $q_{101} = 1$).
- Assumes a constant effective annual interest rate $i$ and deterministic mortality improvement schedules.
- Uses aggregate population mortality rates without select/ultimate underwriting adjustments, though alternative risk-specific mortality vectors can be substituted directly into `MortR`.
