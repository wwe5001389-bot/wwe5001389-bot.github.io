# SignalPulse — Binance Futures pullback & breakout scanner

**Live:** https://wwe5001389-bot.github.io/signalpulse/en/ · **한국어:** https://wwe5001389-bot.github.io/signalpulse/

A static web app that scans Binance Futures perpetuals straight from the browser and shows a
symbol only when one of four entry setups is actually in place — with entry, invalidation and
targets as numbers, not arrows and opinions.

No server, no database, no exchange account, no API key. GitHub Pages + the public Binance
Futures REST API. Running cost: $0.

![SignalPulse scanner](docs/hero.png)

---

## What it does

1. **Pulls the whole market.** `GET /fapi/v1/exchangeInfo` + `GET /fapi/v1/ticker/24hr` →
   520 USDT perpetuals with price, 24h change and quote volume.
2. **Cuts to the symbols where money actually went in.** Leaders = 24h change ≥ +15% **and**
   24h quote volume ≥ $50M. Signals are only ever produced inside that universe (or on a symbol
   whose daily candle is a +15% impulse candle with stacked averages).
3. **Checks four setups** on 1d / 2h / 1h / 15m / 3m klines (200 bars each).
4. **Prints the numbers.** Entry level, distance to it, +5% / +10% targets and the invalidation
   price. Recalculated every 3 minutes, prices refreshed every 30s.
5. **Free tier shows the top 2 cards**, everything past that is masked (`$•••`). Pro unlocks all
   150 scanned symbols, 2h/1D charts, CSV export.

## The four setups

| # | Setup | Rule (as coded) | Samples | +5% reached | Defended | −20% failed | Expectancy |
|---|---|---|---|---|---|---|---|
| 4 | 15m breakout retest | prior high (20 MA above) broken → retest as support → pullback ≥ 0.8% → bullish reversal | 5,301 | 59.0% | 92.4% | 2.8% | +1.77% |
| 2 | 15m 20-MA pullback | 1h close above 1h 7 MA, 15m price within ±1.5% of the 20 MA, 20 MA rising, prior 5-bar high ≥ 20 MA +2%, 2h range ≥ 4%, volume drying up, bullish reversal | 9,475 | 53.6% | 90.7% | 3.5% | +1.31% |
| 1 | 1h first impulse midpoint | first 1h candle with a +4% body and ≥ 2× the average volume of the 6 bars before it → price back inside −3%…+4% of its midpoint `(open+close)/2` | 447 | 52.8% | 91.5% | 4.3% | +1.17% |
| 3 | 3m 20-MA pullback | 15m close above the 15m 7 MA, 3m price within ±1.2% of the 3m 20 MA, rising MA, dried volume, bullish reversal | 19,565 | 50.4% | 89.4% | 3.3% | +1.06% |
| 1-2 | 2h first impulse midpoint | same impulse rule on 2h candles, for when the 1h entry is already gone | 280 | 55.0% | 89.6% | 4.3% | +0.99% |

**Exit rules (what "defended" means):** at −3% do **not** stop out — move to break-even and wait.
The trade fails only if price closes 20% below the level. Take half off at +5%, the rest at +10%.
`Defended = take-profit or break-even` — the share of trades that never reached the −20% failure.
Expectancy is per trade with a 0.15% round-trip cost deducted.

**Backtest:** 2017–2026, 43 Binance symbols, 34,568 samples that passed the daily gate,
limit-fill assumption (no market-order slippage), funding and order-book depth ignored.

> Past performance does not guarantee future returns. Live results differ from a
> backtest because of spreads, funding and liquidity. This is market data, not
> investment advice, and it never places an order for you.

## Zero-server architecture

```
browser ──fetch──▶ www.binance.com/fapi/v1/*      (public, CORS: access-control-allow-origin: *)
   │                 exchangeInfo · ticker/24hr · klines
   ├─ indicators + setups in plain JS (no build step, no framework)
   ├─ localStorage: license key only
   └─ canvas: candles, 7/20/60 MA, entry/target/invalidation lines
```

- Host fallback chain `www.binance.com → fapi.binance.com → fapi1 → fapi2` (some regions get
  HTTP 451 from the bare `fapi` hosts).
- Request budget: 40 symbols × 4 intervals = 160 calls on free, 150 × 4 = 600 on Pro
  (weight ≈ 1,200, under the 2,400/min IP limit), 5 concurrent workers with a 25 ms gap,
  40 s client-side kline cache.
- Everything is one HTML file in production: `src/index.html` + `src/style.css` + `src/app.js`
  inlined by `build.py` (~73 KB) and dropped on GitHub Pages.
- There is no backend to trust: the page can only read public market data, and no exchange
  credentials are ever requested.

## Run it locally

```bash
python3 -m http.server 8791
# open http://127.0.0.1:8791/src/          (dev, separate files)
python3 build.py                          # → dist/index.html, single file, opens from disk
```

Add `?demo=1` to force the built-in demo dataset when your network blocks the exchange API.

## License keys

Pro is unlocked by a license key. Card and PayPal checkout is on Gumroad:
**https://stockmaster838.gumroad.com/l/signalpulse-pro** — $9 for 30 days, and the key is emailed the
moment the payment clears. Entering it in the app posts to `https://api.gumroad.com/v2/licenses/verify`
(`product_id`, `license_key`, `increment_uses_count=false`) and unlocks Pro for 30 days when the
purchase exists and is not refunded, charged back or disputed.

There is also an offline key shaped `SP-XXXX-XXXX` (expiry day in base36 plus an FNV-1a checksum with
a salt), used for manual sales. Validation runs in the browser, so treat it as a speed bump, not DRM —
anyone who reads the source can forge one.

Card not going through? Open an issue: https://github.com/wwe5001389-bot/wwe5001389-bot.github.io/issues

## Layout

```
src/index.html     markup + copy (English build)
src/style.css      dark UI, green/red international convention
src/app.js         API, indicators, setups, chart, license
build.py           inline src/* → dist/index.html
docs/              screenshots
```

The Korean build of the same app lives at `https://wwe5001389-bot.github.io/signalpulse/`
(source kept separately, with the local convention of red = up).

## License

MIT — see [LICENSE](LICENSE). The setups, the numbers and the copy may be reused; if you run a
paid version of it, the two things that matter are that you never place trades for people and
that you keep the disclaimer.
