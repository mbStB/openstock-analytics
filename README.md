# OpenStock Analytics

**Open-source financial research tools for Python developers, researchers, and curious investors.**

OpenStock Analytics is an extensible Python toolkit for exploring historical market prices, calculating common technical indicators, reviewing user-supplied fundamentals, and measuring portfolio performance and risk. It also includes an optional Streamlit dashboard.

> **Important:** This project is an educational and research tool, not investment advice. It does not make personalized recommendations, predict returns, or guarantee data accuracy. Market data may be delayed, incomplete, adjusted, or subject to provider terms. Verify important figures with primary sources.

## Features

- Historical daily prices from Yahoo Finance through the optional `yfinance` adapter.
- Technical indicators: SMA, EMA, RSI, MACD, and annualized historical volatility.
- Fundamental ratios calculated from values you supply.
- Portfolio returns, annualized volatility, Sharpe ratio, and maximum drawdown.
- CSV import/export and command-line interface.
- Optional Streamlit dashboard.
- Automated tests, linting, packaging, and GitHub Actions CI.

## Quick start

Python 3.10 or newer:

```bash
git clone https://github.com/YOUR-USERNAME/openstock-analytics.git
cd openstock-analytics
python -m venv .venv
# macOS/Linux: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -e ".[dev,market-data]"
openstock history AAPL --period 1y --output aapl.csv
openstock indicators aapl.csv --output aapl_indicators.csv
pytest
```

Install core features without a market-data adapter using `pip install -e .`.

## Python examples

```python
from openstock.data import download_history
from openstock.indicators import add_indicators

prices = download_history("MSFT", period="1y")
analysis = add_indicators(prices)
print(analysis[["Close", "SMA_20", "RSI_14", "MACD"]].tail())
```

Fundamental ratios use explicitly supplied inputs:

```python
from openstock.fundamentals import calculate_ratios

ratios = calculate_ratios(
    price=180,
    earnings_per_share=6.0,
    book_value_per_share=45,
    revenue=100_000_000,
    market_cap=30_000_000_000,
    net_income=5_000_000_000,
    total_debt=8_000_000_000,
    cash=3_000_000_000,
)
print(ratios)
```

Portfolio metrics expect periodic decimal returns (`0.01` means 1%):

```python
from openstock.portfolio import portfolio_metrics

metrics = portfolio_metrics(portfolio_daily_returns, risk_free_rate=0.02)
print(metrics)
```

## CSV input

The included `examples/sample_prices.csv` is synthetic tutorial data, not real market data.

```bash
openstock indicators examples/sample_prices.csv --output /tmp/indicators.csv
```

## Optional dashboard

```bash
pip install -e ".[dashboard]"
streamlit run app/dashboard.py
```

Enter a ticker and select a historical period to view prices and indicators.

## Data sources and licensing

The optional adapter uses `yfinance` to access Yahoo Finance data. Data availability, usage rights, rate limits, and terms are controlled by the provider and may change. Review provider terms before commercial use or redistribution. This project is not affiliated with Yahoo or yfinance. A free-to-access endpoint does not imply unrestricted rights.

You can also load your own OHLCV CSV data with `openstock.data.load_prices_csv`.

## Development

```bash
pip install -e ".[dev]"
ruff check .
ruff format --check .
pytest
python -m build
```

See [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## Roadmap

- [x] Core technical indicators and portfolio metrics
- [x] CSV input and export-ready CLI
- [x] Optional dashboard
- [ ] More tested fundamental metrics and statement-period metadata
- [ ] Benchmark-relative portfolio analytics
- [ ] Additional provider adapters
- [ ] Dashboard accessibility and localization improvements
- [ ] Package releases after API stabilization

Roadmap items are plans, not promises. Track progress through public issues and pull requests.

## Community

This is an early-stage community project. No adoption, download, or contributor statistics are claimed. Contributions are welcome; see [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) and [SECURITY.md](SECURITY.md).

## Disclaimer

OpenStock Analytics is provided "as is", without warranty. It is not a broker, investment adviser, or financial institution. Nothing in this repository is a solicitation or recommendation to buy, sell, or hold a security. You are responsible for your own decisions and for complying with applicable laws and data-provider terms.

## License

MIT. See [LICENSE](LICENSE).
