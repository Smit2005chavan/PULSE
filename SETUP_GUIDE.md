# PULSE 2.0 — Setup on a New Laptop

## ONE-TIME SETUP

### Step 1 — Install Python

Download Python from https://www.python.org/downloads/ and install it. On Windows, enable **Add Python to PATH** in the installer.

Check the installation:

```bash
python --version
```

The repository's supported Python-version range is still being validated; see [REVIEW_NOTES.md](./REVIEW_NOTES.md).

### Step 2 — Get the project folder

Clone the repository:

```bash
git clone https://github.com/Smit2005chavan/PULSE.git
cd PULSE
```

### Step 3 — Create and activate a virtual environment

**Windows PowerShell**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python -m venv .venv
source .venv/bin/activate
```

### Step 4 — Install dependencies

```bash
pip install -r requirements.txt
```

### Step 5 — Add your portfolio file

Download your holdings export from your broker and place it in the project folder. The example filename used in this guide is `PortFolioEqtSummary.xls`; use your actual filename if it differs.

### Step 6 — Build and refresh local data

```bash
python portfolio_parser.py "PortFolioEqtSummary.xls"
python price_fetcher.py
python history_fetcher.py
```

### Step 7 — Telegram notifications (optional)

1. Create a bot with [@BotFather](https://t.me/BotFather).
2. Set `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_IDS` as environment variables.
3. Run `python alerts.py --get-chat-id` if you need to retrieve your chat ID.
4. The `.env.example` file documents the variable names only. The current application setup does not automatically load a local `.env` file.

Never commit real tokens, chat IDs, holdings exports, account identifiers, or local databases.

### Step 8 — Start the dashboard

```bash
streamlit run app.py
```

Open the local URL printed by Streamlit, usually `http://localhost:8501`.

---

## DAILY USE

On Windows, `daily.bat` runs the project's documented daily refresh workflow. You can also run the commands manually:

```bash
python price_fetcher.py
python alerts.py --digest
streamlit run app.py
```

Stop Streamlit with Ctrl+C in the terminal.

## WEEKLY HISTORY REFRESH

```bash
python history_fetcher.py
```

## AFTER BUYING OR SELLING SHARES

Download an updated holdings export and run:

```bash
python portfolio_parser.py "YOUR_HOLDINGS_FILE.xls"
python price_fetcher.py
```

## VIEW ON A PHONE (SAME WI-FI)

Start Streamlit bound to the local network:

```bash
streamlit run app.py --server.address 0.0.0.0
```

Find your computer's local IP address and open `http://YOUR-IP:8501` on the phone. Only do this on a trusted network.

## IF SOMETHING BREAKS

| Problem | Check |
|---|---|
| `python` not recognised | Reinstall Python and enable Add to PATH. |
| `No module named X` | Activate the virtual environment and run `pip install -r requirements.txt`. |
| `No module named db` | Run commands from the project root folder. |
| Dashboard shows no data | Run the portfolio parser and price refresh steps. |
| A stock has no price | Check its ticker mapping and data-provider availability. |

## Responsible use

PULSE is an informational and educational tool, not personalised investment advice. Market data may be delayed or incomplete. Verify all calculations and assumptions independently.
