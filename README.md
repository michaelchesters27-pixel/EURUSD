# EUR/USD Smart Money Machine V1.0 — EUR/USD Build

This is the EUR/USD version of the BTC Smart Money Machine V2.8 engine. It keeps the same trader workflow but is tuned for EUR/USD.

## Included

- M1 / M5 / M15 / M30 / H1 / H4 multi-timeframe agreement
- M5 trader verdict
- Closed-candle decision logic
- Locked M5 Trading Zones To Plot
- Live Smart Money Zone Book
- Liquidity sweep detection
- BOS / CHoCH structure read
- Institutional confidence score
- Tradable Smart Money Target logic
- M5 decision price and live reference price separation
- Historical zone performance tracking
- Server-side Netlify scanning so it works with the laptop closed

## EUR/USD-specific tuning

The BTC version used BTC-sized dollar floors. This EUR/USD build uses smaller EUR/USD-specific defaults:

- `EURUSD_SYMBOL` default: `EUR/USD`
- `EURUSD_MIN_TARGET_ROOM` default: `0.0012` (about 12 pips)
- `EURUSD_ZONE_BUFFER` default: `0.00035` (about 3.5 pips)
- `EURUSD_ZONE_ATR_FLOOR` default: `0.00045` (about 4.5 pips)
- `EURUSD_ZONE_BUCKET` default: `0.0010` (about 10 pips)

You can adjust these in Netlify environment variables later.

## Deploy

Netlify build settings:

Build command:
`npm run build`

Publish directory:
`.`

Functions directory:
`netlify/functions`

Environment variables needed:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`
- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `TWELVE_DATA_API_KEY`

Optional:

- `EURUSD_SYMBOL` — default is `EUR/USD`
- `EURUSD_MIN_TARGET_ROOM` — default is `0.0012`
- `EURUSD_ZONE_BUFFER` — default is `0.00035`

## Supabase

Run:

`supabase/schema.sql`

This creates separate EUR/USD tables:

- `eurusd_smart_money_scans`
- `eurusd_smart_money_zones`
- `eurusd_smart_money_zone_performance`
- `eurusd_smart_money_trading_zones`

So it will not mix with the BTC machine tables.


## V1.0 Dollar Pressure Visual Add-On

- Adds a simple **Dollar Pressure** card beside the main dashboard cards.
- Uses the existing Twelve Data key. No extra required environment variable.
- Dollar Pressure is **visual only**. It does not create trades, cancel trades, block trades, change zones, change targets, change confidence, or alter the EUR/USD Smart Money Machine verdict.
- Display wording stays dumb-proof:
  - `Dollar Pressure: WITH EUR/USD BUY` — Dollar weakness supports the EUR/USD buy read.
  - `Dollar Pressure: AGAINST EUR/USD BUY` — Dollar strength is fighting the EUR/USD buy read.
  - `Dollar Pressure: WITH EUR/USD SELL` — Dollar strength supports the EUR/USD sell read.
  - `Dollar Pressure: AGAINST EUR/USD SELL` — Dollar weakness is fighting the EUR/USD sell read.
  - `Dollar Pressure: NEUTRAL` — Dollar pressure is not giving a clear visual clue.
