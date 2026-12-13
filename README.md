# LiveFlow — live F&O market terminal

Tabs: **Market Flow** (heat-tiles + OI build-up), **Signals** (long/short with levels), **Intraday Setups**
(first-5-minute ORB with score), **OI Tracker** (NIFTY / BANKNIFTY option chain, PCR, max pain, walls).

## Run on your PC (demo data)
    npm install
    npm start            # http://localhost:8080  (DATA=sim, works even when market is closed)

## Real data
    DATA=live APP_USER=liveflow APP_PASSWORD=yourpass npm start

* Candles / LTP: Yahoo Finance 1-min bars (free, can lag 0–60 s).
* Futures OI + option chain: NSE website JSON (free, unofficial). **NSE often blocks cloud/datacenter IPs.**
  The yellow banner in the app tells you which feed works. If OI is blocked, run the server from a home/office
  connection, or switch to a broker API (Upstox / Zerodha Kite / Angel One / Dhan) by writing a provider like
  `server/providers/live.js` — it only has to call `engine.ingestStock / ingestIndex / ingestChain`.

## Put it on a server (so you can open it from anywhere)
1. Rent a small VPS (1 vCPU / 1 GB is enough; Mumbai region is best for NSE latency).
2. Install Docker, copy this folder, edit `APP_PASSWORD` in `docker-compose.yml` and your domain in `Caddyfile`.
3. `docker compose up -d --build` → open `https://market.yourdomain.com`.

No domain? Remove the caddy service, publish port 8080 and open `http://SERVER_IP:8080` (keep the password on).

Env vars: `PORT`, `DATA` (sim|live), `APP_USER`, `APP_PASSWORD`, `CANDLE_REFRESH_SEC` (20), `BSE_CANDLE_REFRESH_SEC` (60), `OI_REFRESH_SEC` (60).
Not financial advice — signals are rule-based indicators, verify before trading.
