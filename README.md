# Machine Learning for Finance

**Can data-driven models improve financial pricing and trading strategies?**

This project explores sentiment-based trading, machine learning for option pricing, and faster Monte Carlo simulation.

*Barcelona School of Economics · June 2026 · Python*  
Ali Aydin Karamustafa, Gwyneth Ramos and Apueela Wekulom

[Read the full research report (PDF)](Task%202%20-%20Karamustafa_Ramos_Wekulom.pdf)

## Selected results

| Research area | Key finding |
| :--- | :--- |
| Sentiment-based trading | The tuned Apple stock strategy outperformed buy-and-hold by 27.4 percentage points in the historical backtest, accounting for 1% transaction costs. |
| Machine learning for option pricing | Gaussian processes and neural networks achieved test R² above 0.99 across three option types. |
| Monte Carlo simulation | Vectorization accelerated the baseline Euler simulation by approximately 124× in the benchmark. |

## Pricing complex options with machine learning

![Predicted versus simulated barrier option prices, comparing Gaussian process regression and neural networks](figures/barrier-option-pricing.png)

*The neural network priced barrier options approximately 1,000× faster than the Heston Monte Carlo benchmark, while retaining high accuracy within the tested parameter range.*

The trading results are based on a tuned historical backtest, not a prospective evaluation. The pricing models were validated against numerical benchmarks rather than observed market prices.

