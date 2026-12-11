# PULSE 2.0 — Stock Portfolio Intelligence

PULSE is a Python and Streamlit portfolio tracker and analysis dashboard. It brings portfolio ingestion, market-data collection, technical indicators, chart-pattern analysis, scenario modelling, analyst coverage, portfolio risk views, and optional Telegram notifications into one local workflow.

## Features

- **Portfolio ingestion:** imports a broker holdings export, maps company names to NSE symbols, and stores portfolio data in a local SQLite database.
- **Market-data pipeline:** retrieves current prices and daily historical data through Yahoo Finance via `yfinance`.
- **Technical indicators:** RSI, MACD, 50/200-day moving averages, ATR, and volume-spike analysis.
- **Risk estimates:** ATR-based stop-loss and target levels for research and analysis.
- **Pattern analysis:** checks chart structures such as head-and-shoulders, double tops/bottoms, wedges, breakouts, golden/death crosses, and candlestick patterns. Historical success-rate calculations depend on available stock history.
- **Scenario modelling:** generates a 50-day Monte Carlo price range and evaluates historical range coverage.
- **Analyst coverage:** displays analyst ratings and price targets where provider data is available.
- **Stock research score:** a 0–100 score based on the project's technical and fundamental checks. It is an exploratory signal, not a recommendation.
- **Portfolio insights:** sector concentration and promoter-group exposure views.
- **Optional notifications:** daily portfolio digests and opportunity alerts through Telegram.

## Architecture and workflow

1. **Import:** parse a compatible broker holdings export and map holdings to market symbols.
2. **Persist:** store portfolio and historical data locally in SQLite.
3. **Refresh:** retrieve current prices and historical market data.
4. **Analyze:** calculate indicators, pattern signals, scenario ranges, and portfolio-level summaries.
5. **Review:** explore the results in the Streamlit dashboard.
6. **Notify (optional):** send a Telegram digest and configured alerts.

## Quick start

### Requirements

- Python 3.10 or newer (see [engineering review notes](./REVIEW_NOTES.md) for compatibility validation still to be completed)
- Dependencies listed in `requirements.txt`
- A broker holdings export compatible with the parser
- Internet access for market-data refreshes
- Telegram bot credentials only if notifications are enabled

### Install

```bash
git clone https://github.com/Smit2005chavan/PULSE.git
cd PULSE
python -m venv .venv
```

Activate the environment:

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Import holdings and prepare data

Place your holdings export in the project directory. The example below uses the filename expected by the current project workflow:

```bash
python portfolio_parser.py "PortFolioEqtSummary.xls"
python price_fetcher.py
python history_fetcher.py
```

### Launch the dashboard

```bash
streamlit run app.py
```

Open the local URL printed by Streamlit in your browser.

On Windows, `daily.bat` can refresh prices, send the digest, and open the dashboard. See [SETUP_GUIDE.md](./SETUP_GUIDE.md) for the full walkthrough.

### Optional Telegram notifications

1. Create a bot using [@BotFather](https://t.me/BotFather).
2. Configure `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_IDS` as environment variables.
3. Use `python alerts.py --get-chat-id` if you need help retrieving your chat ID.
4. The repository includes [.env.example](./.env.example) as a variable-name reference. The current setup uses environment variables; a local `.env` file is not automatically loaded by the application.

**Never commit bot tokens, chat IDs, broker exports, account identifiers, or local databases.**

## Security and privacy

- Keep personal holdings exports, databases, and credentials on your own machine.
- Do not upload real portfolio statements to public issues or discussions.
- Keep real `.env` files and secrets out of version control.
- Review third-party provider terms and privacy implications before enabling external services.

## Limitations and responsible use

- Market data and analyst coverage depend on third-party availability and may be delayed, incomplete, or unavailable.
- Pattern detection and historical success rates do not predict future outcomes.
- Monte Carlo results depend on model assumptions and historical inputs; they are scenarios, not guaranteed price ranges.
- Technical indicators, scores, and risk estimates are research aids—not instructions to buy, hold, or sell.
- PULSE is not a broker, trading platform, or order-execution system.

**Disclaimer:** This project is for educational and informational purposes only. It does not provide personalised financial advice. Verify data and assumptions independently before making financial decisions.

## Tech stack

**Python** · **Streamlit** · **Pandas** · **NumPy** · **SciPy** · **Plotly** · **SQLite** · **yfinance** · **Telegram Bot API**

## Documentation

- [Setup guide](./SETUP_GUIDE.md)
- [Engineering review notes](./REVIEW_NOTES.md)
- [MIT License](./LICENSE)
- [Repository source](https://github.com/Smit2005chavan/PULSE)

## Contributing

Bug reports and pull requests are welcome. Include reproducible steps, expected behaviour, and sanitised sample data. Never attach real holdings, credentials, or other personal financial information.

---

Built by [Smit Chavan](https://github.com/Smit2005chavan).
