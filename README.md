# Kite Connect Local Dashboard

A local development dashboard with a React + Vite frontend and a FastAPI backend. It signs in through the official Kite Connect Python SDK, keeps the access token on the backend, and displays the Kite user profile.

The **Signals** tab downloads the current Nifty 100 constituent CSV from NSE Indices, maps symbols against Kite's NSE instrument list, fetches completed daily candles, and reports each stock's latest SMA crossover inside the selected lookback window. Historical-data requests are paced to avoid bursts, so a full scan may take around a minute.

The **Paper Trading** page includes a read-only Trend Watchboard with bearish index trends on the PE side and bullish index trends on the CE side. It displays spot, EMA 9, EMA 21, VWAP, and plain-language trend alignment for learning; it does not place orders. The page is a separate workspace for intraday options practice. Its signal-source selector offers the existing EMA 9/21 + VWAP setups, candlestick patterns, or both. The pattern mode recognizes Marubozu, Hammer, Inverted Hammer, Hanging Man, Shooting Star, Doji, Spinning Top, Paper Umbrella, Engulfing, Harami, Piercing Pattern, Dark Cloud Cover, Tweezer Bottom/Top, Morning/Evening Star (including Doji Star), Three White Soldiers, Three Black Crows, Inside Bar, and Outside Bar. Only directional patterns that agree with both VWAP and the EMA trend create a CE/PE idea. Conflicts are marked “No clear signal — wait.”

The page looks up a current ATM option and live premium. Paper positions, closed trades, journal entries, and the Auto-Pilot log are stored by FastAPI in backend/.local/paper-account.json; the backend checks open-position quotes every three seconds. All entries and exits are simulated; no Kite order placement API is called. The backend enforces a risk budget of up to 5% of available virtual capital per trade, a maximum ₹20,000 allocation per position, up to five open positions, a 60% minimum Auto-Pilot confidence, a maximum of three daily losses or ₹3,000 daily loss, and 15:15 IST square-off. When a sixth entry is attempted, the oldest open paper position is closed at its latest saved quote before the new one is created. Risk-based quantity may be lower than the capital allocation allows.

## Requirements

- Python 3.10 or newer
- Node.js LTS and npm
- A Kite Connect API key and API secret
- A fresh request token from the Kite login flow (request tokens are short-lived and single-use)

## Start the backend

Open PowerShell or Command Prompt in this folder and run:

```powershell
cd backend
py -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

The API is available at `http://127.0.0.1:8000`; interactive API documentation is at `http://127.0.0.1:8000/docs`.

## Start the frontend

In a second terminal, from the project folder:

```powershell
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite (normally `http://127.0.0.1:5173`). Enter the API key, API secret, and fresh request token. After login, open the **User** tab to fetch the profile.

## Practice with Paper Trading

1. Sign in to Kite Connect and choose **Paper Trading** in the left sidebar, below **Signals**.
2. During a trading day, select **Generate signals**. The scanner waits for five 5-minute candles (signals start after 09:40 IST), uses 5-minute candles, and only displays setups where 9 EMA and 21 EMA direction agrees with the index's VWAP side. It avoids 11:30–13:30 unless the EMA gap indicates a stronger trend.
3. Review the plain-English **Why this signal?** panel, option premium, risk, and estimated quantity. Choose **Paper trade this signal** to create a simulated long option position.
4. Open positions receive read-only last-traded-price updates every three seconds. The simulation starts with a 30% premium stop and 50%/100% gain targets. The backend raises the stop to break-even after a 30% peak gain and trails it as gains grow (10% trail after +20%, 15% after +50%, and 20% after +100%). At the configured ₹1,000, ₹2,000, or ₹3,000 profit threshold or first target, it books half the lots when at least two lots are open; single-lot positions cannot be split and remain protected by their stop. Manual partial booking is available for positions with two or more lots. Positions also close at the stop, second target, manual exit, or 15:15 IST square-off. After an exit, record the reason, emotion, stop-loss discipline, and a lesson in the journal.
5. The backend manages stop-loss, target, and 15:15 IST exits even if the Paper Trading page is not open, provided FastAPI remains running and Kite quotes are available. If a quote cannot be fetched at square-off, it closes using the last known simulated premium. The journal popup appears after a position closes; entries are saved on the backend.

Signals require a valid Kite session, market data access, and available exchange option instruments. Outside market hours or when the conditions do not match, the page explains that no signal is available; it does not generate a sample trade. Premium risk calculations do not include brokerage, taxes, slippage, or liquidity effects. This is an educational simulation, not investment advice.

### Try the detector with synthetic candles

From the `backend` directory, run a short Python snippet. This example makes a falling candle followed by a larger rising candle (a bullish engulfing shape); no Kite login or live market data is needed:

```python
from app.candle_patterns import detect_candlestick_patterns, generate_candle_signal

candles = [
    {"timestamp": "09:20", "open": 110, "high": 112, "low": 98, "close": 100},
    {"timestamp": "09:25", "open": 99, "high": 114, "low": 97, "close": 113},
]
print(detect_candlestick_patterns(candles))
print(generate_candle_signal(
    candles, current_spot=102,
    trend_context={"vwap": 100, "ema9": 101, "ema21": 99,
                   "option_premium": 50, "lot_size": 25},
))
```

The second call should include a bullish signal for ATM CE. To confirm the trend gate, change `ema9` to a value below `ema21` or change `vwap` above `current_spot`; the bullish signal should disappear.

### Add a custom pattern

1. Add a `detect_my_pattern(candles)` function to `backend/app/candle_patterns.py`; return `_result(...)` when its OHLC rule matches, otherwise `None`.
2. Add the function to `PATTERN_DETECTORS`. The existing trend check, confidence display, option mapping, and paper journal will then handle it.
3. Run the synthetic candle snippet with a sequence designed for the new shape. Add a glossary description in `frontend/src/App.jsx` if learners need a new term explained.

## Paper Trading API

Interactive request/response schemas are also available at `/docs` while the backend is running.

- `GET /api/paper/signals?source=sma|candlestick|both` builds current intraday ideas and registers their server-side `signal_id` values.
- `GET /api/paper/watchboard` returns nearby CE/PE option contracts and read-only last traded premiums, independently of trend-signal criteria.
- `GET /api/paper/positions` returns positions, history, journal, Auto-Pilot log, available virtual cash, open count, risk exposure, daily P&L, and streak statistics.
- `GET /api/paper/stats` returns consecutive wins/losses, skipped-entry state, today's wins/losses/trade count, open positions versus the five-position limit, total open risk, buying power, and daily P&L.
- `POST /api/paper/orders` accepts `{"signal_id":"...","auto":false,"profit_target_rupees":2000}`. The optional profit target is restricted to ₹1,000–₹3,000. It accepts a fresh backend signal ID, refreshes its quote, and simulates a long CE/PE entry. Set `auto:true` for Auto-Pilot; confidence must be at least 60. Same-underlying repeat entries and correlated same-side NIFTY/BANKNIFTY entries are rejected.
- `POST /api/paper/positions/{position_id}/partial-exit` books half the lots at the latest available quote and moves the remaining stop to at least break-even; it requires at least two lots.
- `POST /api/paper/positions/{position_id}/exit` and `POST /api/paper/positions/exit-all` simulate manual exits using the latest quote available.
- `POST /api/paper/journal` accepts `trade_id`, `reason`, `followed_sl`, `emotion`, `lesson`, and optional `skipped` after a simulated close.

The Auto-Pilot toggle polls and ranks signals every 30 seconds during 09:40–15:15 IST on weekdays. The Multi-Trade toggle lets it fill up to five open slots; the manual Quick Enter button submits up to five of the highest-ranked affordable signals. Signal ranking considers confidence first, then index liquidity, preferred time, pattern reliability, and range. Signals are omitted when the session range is below 0.5%. Risk sizing uses a 5% base budget, applies the streak rules (70% after a loss, 50% after three consecutive losses, 125% after five consecutive wins), and reduces additional open-index entries by 20%. Two consecutive losses cause the next attempted entry to be skipped; three consecutive wins clear that pause. The backend independently rejects stale signals, repeated entries, non-directional signals, entries outside that time window, entries above account cash/risk, and entries after a daily risk stop. Position exits are driven by the backend lifespan task, not the browser. The performance table groups completed Auto-Pilot trades by pattern/strategy.

## Local session behavior


- The backend writes the API key and access token to `backend/.local/session.json` after a successful login. That folder is excluded from Git.
- The backend reloads this session after a code reload or restart, so local code edits do not require another login while the Kite token remains valid.
- The API secret and request token are used only during login and are not saved to disk.
- The access token is never returned by the API or stored in browser storage. The browser receives only login status and the selected profile fields.
- Kite access tokens expire daily. If the profile request reports an expired session, log in again with a fresh request token.
- Use **Log out** to remove the local saved session.

## Security note

This app is intended for local development. Keep `backend/.local/session.json` and `credentials.txt` private, and do not expose the FastAPI server to the internet. The frontend sends the API secret only to the local backend over the development proxy.

