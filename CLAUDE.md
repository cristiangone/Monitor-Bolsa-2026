# CLAUDE.md — Monitor Bolsa Chile 2026

## Project Overview

A real-time Chilean stock market dashboard built with **Streamlit** and **yfinance**. It tracks equities listed on the Bolsa de Santiago (`.SN` suffix), plus key macro commodities (USD/CLP, Copper, WTI Oil). The app displays candlestick charts with technical analysis indicators (Bollinger Bands, RSI, MACD) and sends Telegram alerts on high-volatility moves.

**Language**: Python (primary language of source code and comments is Spanish)

## Repository Structure

```
Monitor-Bolsa-2026/
├── monitor_bolsa.py       # Single-file Streamlit application (entire app)
├── requirements.txt       # Python dependencies
├── .devcontainer/
│   └── devcontainer.json  # GitHub Codespaces / VS Code dev container config
└── CLAUDE.md              # This file
```

This is a **single-file application** — all logic lives in `monitor_bolsa.py`. There are no tests, no modules, no config files beyond `requirements.txt`.

## Tech Stack & Dependencies

| Package     | Purpose                                      |
|-------------|----------------------------------------------|
| streamlit   | Web dashboard framework (runs on port 8501)  |
| yfinance    | Market data from Yahoo Finance               |
| pandas      | Data manipulation and technical calculations  |
| plotly      | Interactive candlestick and indicator charts  |
| requests    | Telegram Bot API integration                 |
| pytz        | Timezone handling (listed in requirements)    |

**Python version**: 3.11 (specified by devcontainer image `python:1-3.11-bookworm`)

## Running the Application

```bash
# Install dependencies
pip install -r requirements.txt

# Run the Streamlit app
streamlit run monitor_bolsa.py --server.enableCORS false --server.enableXsrfProtection false
```

The app is served on **port 8501**. The devcontainer auto-starts the server via `postAttachCommand`.

## Architecture & Key Concepts

### Data Flow

1. `obtener_datos()` — cached with `@st.cache_data(ttl=60)` — bulk-downloads 60 days of daily OHLCV data via `yf.download()` for all tickers at once.
2. For each ticker, the function extracts individual data from the MultiIndex DataFrame, applies technical analysis (Bollinger Bands, RSI, MACD), and builds a Plotly figure with 4 subplots (candlestick+BB, RSI, MACD histogram, volume).
3. The UI renders tickers grouped into category tabs, each showing a grid of 3 cards per row.
4. The page auto-refreshes every 60 seconds via `time.sleep(60)` + `st.rerun()`.

### Ticker Configuration

Tickers are defined in `TICKER_CATEGORIES` (dict of category name -> dict of display name -> Yahoo Finance symbol). The flat lookup `TICKERS_PLANO` is derived from it. Categories:

- **MACROECONOMIA**: USD/CLP (`CLP=X`), Copper (`HG=F`), WTI Oil (`CL=F`)
- **COMMODITIES & ENERGIA**: SQM-B, Copec
- **BANCA**: Banco de Chile, BCI
- **RETAIL & MALLS**: Falabella, Cencosud, Ripley, Parque Arauco
- **OTROS SECTORES**: LATAM, Sonda, Socovesa

Chilean equities use the `.SN` Yahoo Finance suffix (Santiago exchange).

### Technical Analysis Functions

- `calcular_bollinger_bands(df, window=20, num_std=2)` — SMA, Upper, Lower bands
- `calcular_rsi(df, window=14)` — RSI via exponential weighted moving average
- `calcular_macd(df, fast=12, slow=26, signal=9)` — MACD line, signal line, histogram

All functions mutate the DataFrame in place by adding new columns and return it.

### Theming

Two palettes: `Dark` (default) and `Light`, stored in `st.session_state['theme']`. The theme toggle is in the sidebar. Theme colors are injected via inline CSS using `st.markdown(unsafe_allow_html=True)`.

### Telegram Alerts

When a ticker moves more than `UMBRAL_ALERTA` (2.5%) in a day, a Telegram message is sent via `enviar_telegram()`. Credentials are read from `st.secrets` (`TELEGRAM_TOKEN`, `TELEGRAM_CHAT_ID`). Alerts are deduplicated per ticker per hour using session state keys.

## Development Conventions

### Code Style
- **Spanish** is used for all variable names, function names, comments, and UI text. Maintain Spanish for consistency.
- No linter or formatter is configured. Follow existing patterns: snake_case, minimal docstrings.
- Bare `except` clauses are used in several places (credentials loading, Telegram sending, per-ticker processing). This is intentional to keep the dashboard resilient — individual ticker failures should not crash the app.

### Secrets Management
- Telegram credentials are loaded from Streamlit secrets (`st.secrets`). Never hardcode tokens.
- The app gracefully falls back to empty strings if secrets are missing.

### Adding a New Ticker
1. Add an entry to the appropriate category in `TICKER_CATEGORIES` with format `"Display Name": "YAHOO_SYMBOL"`.
2. No other changes needed — the rest of the pipeline is data-driven.

### Adding a New Category
1. Add a new key to `TICKER_CATEGORIES` with its tickers.
2. The tab and cards will be auto-generated.

### Modifying Technical Indicators
- Each indicator function takes parameter defaults that can be adjusted.
- To add a new indicator: create a `calcular_*` function, call it in `obtener_datos()`, add a subplot row to the Plotly figure (update `row_heights` in `make_subplots`), and optionally add badge HTML in the card rendering section.

## Common Pitfalls

- **yfinance MultiIndex**: When downloading multiple tickers, `yf.download()` returns a MultiIndex DataFrame. The code handles this with a try/except around `df_hist.loc[:, (slice(None), symbol)]`. Be careful when modifying data extraction logic.
- **Auto-refresh via sleep**: The `time.sleep(60)` at the bottom blocks the Streamlit event loop. This is a simple approach but means the entire app waits 60 seconds before rerunning.
- **Cache TTL**: Data is cached for 60 seconds via `@st.cache_data(ttl=60)`. The "Refrescar Datos" button clears all cache.
- **No tests**: There is no test suite. Manual testing via the running Streamlit app is the current workflow.

## Build & Deploy

There is no build step. The app runs directly with `streamlit run monitor_bolsa.py`. Deployment is typically via GitHub Codespaces (devcontainer is pre-configured) or any platform supporting Streamlit (e.g., Streamlit Community Cloud).
