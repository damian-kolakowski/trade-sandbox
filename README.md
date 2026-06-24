# Trade Sandbox

A single-file, zero-dependency browser playground for simulating a forex price
feed and testing trading bots against it. Everything — price generation,
charting, the trading terminal, and a live code editor — lives in
[`index.html`](index.html). Just open it in a browser; there is no build step
and nothing to install.

![Trade Sandbox screenshot](screen.png)

## Features

### Synthetic price feed
Ticks are generated client-side and aggregated into candles (30 ticks/candle).
You can switch between several stochastic models from the toolbar:

| Model | Behaviour |
|-------|-----------|
| **GBM** | Geometric Brownian motion (log-normal baseline) |
| **Jump-Diffusion (Merton)** | GBM plus occasional jumps |
| **Student-t** | Fat-tailed returns |
| **Ornstein–Uhlenbeck** | Mean-reverting |
| **GARCH(1,1)** | Volatility clustering |
| **Heston** | Stochastic volatility |
| **Hawkes** | Self-exciting jump clustering |
| **Order Book** | Agent-based limit/market order matching |

A **return-distribution panel** (📊 DIST) overlays the live histogram of log
returns against a fitted normal, with σ / skew / kurtosis readouts.

### Chart
- HTML5 canvas candlestick chart with pan (drag / wheel) and a **LIVE** snap badge.
- Live **bid / ask** level lines and a mid current-price line.
- Position entry line when a trade is open.
- Light / dark theme toggle.

### Trading terminal
- Manual **BUY / SELL / Close** buttons (overlaid on the chart's top-left corner).
- **Realistic fills with spread**: longs enter at the ask and close on the bid;
  shorts enter at the bid and close on the ask. Every round-trip pays the spread.
- Mark-to-market P&L, a live high-water mark, and a trade-history table.

### Bot editor
- Left-column code editor with **JavaScript syntax highlighting** (highlighted
  layer behind a transparent textarea).
- **Apply** (↵) recompiles the bot; it is enabled only when the code has changed.
- **Pop-out** (⧉) opens the editor in a separate window; while open the in-page
  column hides, the chart goes full-width, and logs move into the popup.
- **Strategy dropdown** with predefined strategies:
  - *Breakout (20-bar)* — enter on a new 20-bar extreme, 3-pip trailing stop.
  - *Shadow imbalance (5-bar wicks)* — on the first tick of each candle, sum the
    upper vs lower wicks of the last 5 candles; if one side is ≥ 1.3× the other,
    trade the rejection (bigger lower wicks → long, bigger upper wicks → short).

## Writing a bot

The editor body runs once per tick inside a `function(ctx) { … }`. Available
context (read-only unless noted):

| Field | Meaning |
|-------|---------|
| `ctx.price` | last mid price |
| `ctx.bid` / `ctx.ask` | current bid / ask |
| `ctx.candles` | array of closed candles `{open,high,low,close}` |
| `ctx.bar` | the forming candle (or `null`) |
| `ctx.pos` | current position `{dir,entry,highWater}` or `null` |
| `ctx.pips` | running total P&L in pips |
| `ctx.PIP` / `ctx.POINT` | pip size (0.0001) / point size (0.00001) |
| `ctx.buy()` | open long (closes any open position first) |
| `ctx.sell()` | open short (closes any open position first) |
| `ctx.close()` | close current position |
| `ctx.log(s)` | append a line to the bot log |

Enable the bot with the **⚡ BOT** button. It runs on every tick while the
simulation is playing.

## Usage

Open [`index.html`](index.html) in any modern browser:

1. Press **▶ Play** (adjust speed with the slider, or step tick-by-tick).
2. Trade manually, or write/select a bot and toggle **⚡ BOT**.
3. Switch price models and watch the distribution panel to compare regimes.

## Notes

- Pure front-end: no network calls, no dependencies, no server required.
- All state is in-memory and resets with **↺ Reset** or a page reload.
- This is a simulation/educational tool — prices are synthetic and not market data.
