# Polar Night Dip Buyer

[![Polar Night SOL Hourly Sprint](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
[![Rank](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/tranquilnaturevista-code/polar-night-sol/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
[![Reward](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/tranquilnaturevista-code/polar-night-sol/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)

Entry for the [make.fun bounty "Polar Night SOL Hourly Sprint"](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
($2, 5 paid places, free to enter): a long-only paper-trading bot on hourly
bars of FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH and WIF, ranked by net PnL,
with only bots that beat buy-and-hold eligible to place.

## Strategy

Hourly bars in the kit's dev window mean-revert hard: the lowest
trailing-24h-return quintile gained +2.48% over the next 24 hours while every
other quintile lost money, and momentum-style entries (buying trailing
strength) lost money in most 72-hour sub-windows. So this bot buys dips
instead of chasing strength:

- **Entry** — trailing 12h return below −3% and the last 3h no longer in
  free fall (3h return above −0.5%). Most-oversold symbols first, at most
  4 open positions, each 25% of equity (the competition's weight cap).
- **Exit** — take profit at +2% over cost, stop loss at −5%, or a 36-bar
  time stop, whichever comes first; 12-bar cooldown before re-buying a
  symbol that was just sold.
- **Guardrail pacing** — at least 8 trades are required to rank. If fewer
  than 8 fills have happened by scored bar 56, the bot makes small $100
  round trips on a symbol it does not hold until the minimum is met.

Parameters were picked from measured trials across the full dev window and
nine overlapping 72-hour sub-windows (the final phase's length), preferring
settings that stayed robust across sub-windows over ones that only won in a
single slice. On the dev window the bot finishes well ahead of the
buy-and-hold baseline, which loses about 8.7% there.

## Run

`main.ts` speaks the `agent-fun/bars-replay/v1` line protocol on stdin/stdout
via the vendored SDK in `vendor/makefun-bars.ts`, and runs as-is on
Node 22.18 or later:

```sh
node main.ts
```

Deterministic: no clock, no environment, no randomness — the same bars
always produce the same orders.
