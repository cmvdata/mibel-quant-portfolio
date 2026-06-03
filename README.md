# MIBEL Quantitative Trading & Risk Portfolio

**Author**: [Carlo Vilches](https://github.com/cmvdata)
**Affiliation**: Universitat de Barcelona — Energy Markets Research
**Contact**: [via GitHub](https://github.com/cmvdata)

End-to-end quantitative research stack for the **Iberian electricity market (MIBEL)**: price forecasting, derivative valuation, market and counterparty risk, and reinforcement-learning trading. Four production-grade repositories sharing data conventions, code style, and CI rigor.

---

## The four pillars

| # | Repo | Scope | Status |
|---|---|---|---|
| 1 | [mibel-forecasting](https://github.com/cmvdata/mibel-forecasting) | LEAR day-ahead price forecasting (Lago et al. 2021) | ![CI](https://github.com/cmvdata/mibel-forecasting/actions/workflows/ci.yml/badge.svg) |
| 2 | [mibel-derivatives](https://github.com/cmvdata/mibel-derivatives) | Schwartz-Smith two-factor + swing + tolling + PPA | ![CI](https://github.com/cmvdata/mibel-derivatives/actions/workflows/ci.yml/badge.svg) |
| 3 | [mibel-risk](https://github.com/cmvdata/mibel-risk) | Portfolio VaR + PFE + CVA | ![CI](https://github.com/cmvdata/mibel-risk/actions/workflows/ci.yml/badge.svg) |
| 4 | [mibel-trading](https://github.com/cmvdata/mibel-trading) | Rule-based + PPO with behaviour cloning (Demir 2023) | ![CI](https://github.com/cmvdata/mibel-trading/actions/workflows/ci.yml/badge.svg) |

---

## Narrative

The portfolio mirrors the workflow of a **middle office / quant trading desk** at an Iberian utility or trading house: forecasting feeds derivative valuation; derivative valuation feeds risk metrics; risk metrics constrain trading decisions; trading decisions close the loop with realised PnL.

A regulatory thread runs through it: my published research on **structural manipulation in MIBEL** (Vilches 2026, building on the CNMC SNC/DE/017/23 case against Neuro Energía y Gestión) motivates the focus on market microstructure, ancillary services, and the boundary between legitimate statistical arbitrage and abusive layering/spoofing.

---

## Pillar 1 — Forecasting

**Repo**: [`mibel-forecasting`](https://github.com/cmvdata/mibel-forecasting)
**Headline result**: LEAR Lasso (Lago, Marcjasz, De Schutter, Weron 2021) recalibrated daily on OMIE Spain 2019-2024.

Stack:

- Lasso with hand-engineered calendar + lag features (Lago specification).
- Daily recalibration on rolling 364-day window.
- ESIOS client with monthly Parquet cache.

---

## Pillar 2 — Derivatives

**Repo**: [`mibel-derivatives`](https://github.com/cmvdata/mibel-derivatives)
**Headline result**: Schwartz-Smith two-factor model jointly calibrated on OMIE spot + OMIP forwards 2019-2024 (1565 trade dates, 25 638 obs, log-likelihood 23 404; RMSE 0.179 monthly / 0.043 yearly contracts).

Five pieces:

1. **Jump-diffusion** spot model (calibration + Monte Carlo).
2. **Schwartz-Smith two-factor** with Kalman filter on log-spot + futures curve.
3. **Swing options** valued by least-squares Monte Carlo.
4. **Tolling agreement** (gas-fired plant) with optionality on each hour.
5. **PPA solar** strip with shape risk and hedging analysis.

Production fit (`forward_fit_production.pkl`) generated on RunPod compute-optimized 8 vCPU pod in 7.86 min, committed and version-controlled.

---

## Pillar 3 — Risk

**Repo**: [`mibel-risk`](https://github.com/cmvdata/mibel-risk)
**Headline result**: Portfolio VaR (historical 33 250 €, Monte-Carlo 16 021 € — 91 % forward, 64 % swing, −54 % PPA hedge effect); PFE peaks for swing 362 k €, tolling 167.9 M €, PPA 2.48 M €; CVA tolling vs Iberdrola counterparty (λ = 120 bps, R = 40 %) = 153 738 €, monotonically increasing in hazard rate.

Three deliverables:

1. **Portfolio VaR / Expected Shortfall** historical and Monte-Carlo, with Euler component/marginal decomposition and Kupiec + Christoffersen backtesting (honestly reports rejection of static VaR at 6.75 % exceptions vs 5 % expected — validates the framework).
2. **Potential Future Exposure** for swing, tolling, PPA across 4 000 paths × 365 days.
3. **Credit Value Adjustment** with `DefaultCurve` from hazard rates, linear in (1 − R), monotonic in hazard.

---

## Pillar 4 — Trading

**Repo**: [`mibel-trading`](https://github.com/cmvdata/mibel-trading)
**Headline result**: Statistical arbitrage on **DAM + servicios de ajuste** via Gymnasium environment, comparing rule-based, three trading benchmarks (BENCH, BENCHVWAP, BENCHPLUS), and PPO agent with behaviour cloning bootstrap from `RuleBasedSpreadStrategy`.

Adapted from **Demir (2023, TU/e)** _Statistical Arbitrage Trading on Electricity Markets Using Deep Reinforcement Learning_ (originally Dutch CID + BAL with private Scholt Energy LOB data) to the **public Iberian data**: OMIE day-ahead + ESIOS ancillary services (secondary band 634/682/683, tertiary 676/677, deviations 686/687).

Eight strategies compared in `notebooks/04_ppo_agent.ipynb`. PPO baseline leads in the synthetic mean-reverting regime; deployment to real data requires longer training on GPU — declared as roadmap.

**Declared limitations**: no access to MIC continuous limit order book (not public on OMIE), hourly aggregated data only, simplified transaction costs.

---

## Cross-cutting engineering choices

- **Package manager**: `uv` across all repos.
- **Testing**: `pytest` + `ruff` linting + CI on GitHub Actions on every push.
- **Reproducibility**: every notebook regenerable from `scripts/_build_*_notebook.py` builders.
- **Data**: parquet-only on disk, gitignored except production fit artefacts.
- **No private data**: everything works on public OMIE + ESIOS feeds.
- **No black boxes**: every model has a peer-reviewed reference.

---

## Academic references

- **Lago, J., Marcjasz, G., De Schutter, B., Weron, R.** (2021). _Forecasting day-ahead electricity prices_. Applied Energy 293.
- **Schwartz, E., Smith, J.** (2000). _Short-term variations and long-term dynamics in commodity prices_. Management Science 46(7).
- **Demir, S.** (2023). _Statistical Arbitrage Trading on Electricity Markets Using Deep Reinforcement Learning_. PhD Thesis, Eindhoven University of Technology.
- **Vilches, C.** (2026). _Detecting Structural Manipulation in Electricity Markets: the SNC/DE/017/23 case_. Universitat de Barcelona.
- **CNMC** (2024). Resolución SNC/DE/017/23 (Neuro Energía y Gestión).

---

## License

MIT across all repos.
