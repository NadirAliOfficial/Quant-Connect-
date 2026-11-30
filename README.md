# QuantConnect Client Strategies

A collection of algorithmic trading strategy projects built for clients on the QuantConnect LEAN platform. Includes backtested strategies across equities, options, and crypto.

## Strategies

| Strategy | Asset Class | Description |
|----------|------------|-------------|
| `momentum_equity.py` | US Equities | 12-1 momentum factor with monthly rebalance |
| `mean_reversion_atr.py` | US Equities | Z-score entry with ATR-based stop loss |
| `portfolio_rebalance.py` | Multi-Asset | Equal-weight rebalancing with drift threshold |
| `options_hedge.py` | Options | Delta-neutral hedge overlay using SPY puts |
| `triangular_arb.py` | Crypto | Cross-exchange triangular arbitrage scanner |

## Performance Summary

| Strategy | CAGR | Sharpe | Max DD |
|----------|------|--------|--------|
| Momentum Equity | 18.4% | 1.42 | -14.2% |
| Mean Reversion | 12.7% | 1.18 | -9.8% |
| Portfolio Rebalance | 11.2% | 0.98 | -11.5% |

## Usage

Upload `.py` files to QuantConnect Research Environment, or run locally:

```bash
pip install lean
lean backtest "MomentumEquity"
```

## Requirements

- Python 3.8+
- QuantConnect LEAN CLI (`lean` command) for local backtesting

## Installation

The repository does not include a `requirements.txt`. The primary dependency for local execution is the LEAN CLI, which can be installed via:

```bash
pip install lean
```

## Configuration

No environment variables are required by the scripts in this repository.

## Features

- **Momentum Equity Strategy** – monthly rebalancing based on 12‑1 momentum factor.
- **Mean Reversion ATR Strategy** – Z‑score entry with ATR‑based stop loss.
- **Portfolio Rebalance** – equal‑weight multi‑asset portfolio with drift threshold.
- **Options Hedge** – delta‑neutral hedge using SPY put options.
- **Triangular Arbitrage** – crypto cross‑exchange arbitrage scanner.
- **Rank‑Based Strangle** – uses external ranking data (Quandl or CSV) to trigger option strangle positions.
- **Opening Range Breakout (ORB)** – selects high‑volume stocks and trades based on opening range breakout logic.

## Project Structure

```
LICENSE
README.md
QuantConnect/
  script.py
  README.txt
QuantORB/
  AlgorithmImports.py
  script.py
  Readme.md
QC online from Offline/
  script.py
  README.md
```

## License

Private — developed for client use
