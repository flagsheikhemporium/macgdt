> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# 📈 Freqtrade Alpha - Multi-Bot Dashboard

An advanced architecture for [Freqtrade](https://www.freqtrade.io/) that lets you run multiple strategies in parallel (Multi-bot) and view their combined performance in a polished, real-time Next.js Dashboard.

## 🚀 Features
- **Multi-Bot Architecture:** Run 5 distinct Freqtrade strategies simultaneously (`BinHV45`, `ClucMay72018`, `UniversalMACD`, `SmoothScalp`, `Bandtastic`) via a single `docker-compose.multi.yml`.
- **Live Aggregator Engine:** A background Python service (`aggregator.py`) that continuously listens to completely isolated bot `sqlite` DBs and aggregates them into one queryable DB.
- **Deep Analytics GUI:** A Next.js frontend that calculates `Max Drawdown`, `Sharpe Ratio`, and `Win Rate`, and aggregates 10,000+ trades into a clean, smooth Hourly Equity Curve.
- **Demo Mode Engine:** Instantly load backtest `.zip` result data to stress-test the UI without waiting.

## 🛠 Prerequisites
- Docker & Docker Compose
- Node.js 18+ & pnpm
- MacOS/Linux environment.

---

## 🚦 Getting Started

### 1. Launch the Multi-Bot Trading Engine (Backend)
This starts the 5 distinct Freqtrade instances along with the Aggregator bot. Everything runs fully isolated in Dry-Run.
```bash
docker compose -f docker-compose.multi.yml up -d
```

### 2. Start the Analytics Dashboard (Frontend)
```bash
cd dashboard
pnpm install
pnpm run dev
```
Go to `http://localhost:3000` to view your dashboard.

### 3. Toggling Dashboard Modes (Live vs Demo)
The dashboard reads from a central SQLite database (`dashboard.sqlite`). You can easily switch between viewing real-time dry-run trades and historical backtest data.

**To view LIVE Dry-Run Data (Real-time bots):**
If you previously loaded demo data, clear the database and restart the aggregator to pull fresh live data.
```bash
rm user_data/dashboard.sqlite
docker compose -f docker-compose.multi.yml restart aggregator
```

**To view DEMO Data (8,000+ Backtest trades directly on the UI):**
Stop the aggregator from appending live data, clear the DB, and run the demo loader.
```bash
docker compose -f docker-compose.multi.yml stop aggregator
rm user_data/dashboard.sqlite
docker compose run --rm --entrypoint python3 freqtrade /freqtrade/user_data/load_demo.py
```

![alt text](image.png)

## 🔒 Security
- All Exchange API keys (Binance, etc.) in `config.json` are natively excluded from Git.
- `.sqlite` databases are local-only and will never be pushed to Github.

---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
