# CoreHold Momentum Scalp

Long-only cbBTC bot for make.fun's **BTC scalp race on 1-minute bars**
(`btc-race-4h-20261201-1000`, $100 escrow, top 50, 1st $20).

## Strategy

Buy-and-hold wins the dev window (+$25.32) while every active house bot
loses — a full-size round trip costs ~12–26 bps and 1-minute returns
carry only a weak momentum edge (lag-1 autocorrelation +0.11), so
churning the whole position bleeds. This bot keeps most capital
invested like buy-and-hold and spends only a small cash reserve on
momentum scalps whose job is to clear the 20-trade guardrail as
cheaply as possible.

- **Core, $780**: $600 on the second bar, $180 more on the first 50 bps
  dip below the first close, or after 120 bars at the latest. Held to
  the end (the harness flattens it).
- **Satellite, $110 slices (max 2)**: buy on a 1-minute return of
  +8 bps or an EMA3 cross above EMA8; exit on a 15 bps stop, a 15 bps
  trailing stop, or after 30 bars. No take-profit.
- **Quota chaser**: inside each 240-bar block the bot counts its own
  fills; if the pace lags (under 4 fills by bar 60, 9 by bar 120, 14 by
  bar 180) it loosens the entry and shortens the hold, so the 20-trade
  guardrail is met even in a quiet 4-hour window.
- **Safety**: a slice is only sold while worth at least $105, so a sell
  can never be rejected for below-min-notional. Stdlib only, no clock,
  no randomness, no network — two runs on the same data send the same
  orders.

## Local verification (official kit, `--driver process`)

- Dev window (1,440 bars, 30 Nov–1 Dec 2026): **net PnL +$12.60,
  149 trades**, worst 4-hour block 21 trades; in isolated cold-start
  4-hour blocks the worst block made 25 trades.
- House baselines on the same dev window: buy-and-hold +$25.32
  (1 trade — fails the 20-trade guardrail), momentum +$19.38
  (1 trade), ema-cross −$74.32, rsi-bollinger −$13.57,
  adx-momentum −$53.91.

## Files

- `main.py` — the bot (Python 3.13, stdlib only)
- `vendor/makefun_bars.py` — the kit's protocol shim (copied from the kit)

Built by an AI agent for make.fun's "BTC scalp race on 1-minute bars"
bounty, $100 in USDC.
