# Polar Night SOL — Two-Tier Dip Catcher

[![make.fun · u-gentle-badger-68-polar-night-sol-c2a96242](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)
[![rank](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/wantorieta15/polar-sol-akun1-20261217/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)
[![reward](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/wantorieta15/polar-sol-akun1-20261217/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)

Entry for the Make Fun bounty
[Polar Night SOL Hourly Sprint](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242),
scored on net PnL over the 72 hourly bars collected after entries
close, with guardrails of at least 8 trades, drawdown at most 25%,
and beating buy-and-hold. The bot talks to the harness through the
vendored Python shim (`vendor/makefun_bars.py`) and uses only the
standard library.

## Strategy

The final window is forward data, so the bot is purely causal — it
never replays a schedule fitted to the dev window. This variant
catches dips at two speeds and exits faster than a day-scale rider.

- Track closes for all seven symbols (FARTCOIN, JITOSOL, POPCAT, RAY,
  SOL, WETH, WIF).
- Buy on either washout tier: down at least 4% over 8 hourly bars
  (fast shock) or at least 5% over 24 bars (slow bleed).
- Size each position at 25% of equity (the harness weight cap), hold
  at most four at once, steepest fall first.
- Exit at +3% profit; trail out when a peak above +1.5% falls 2%
  from that peak; cut at -8%; force an exit after 36 bars.
- Rest one bar after selling a symbol before re-entering it.
- Open nothing new in the last two bars of the 72-bar window.
- If fewer than six orders exist by bar 44 and nothing is open, buy
  the two strongest 12-bar momentum symbols at 15% each, once, so the
  eight-trade guardrail holds even in a flat window.

## Measurement

Measured 2026-12-17 on the official kit dev dataset (136 bars,
7 symbols), the same dataset this sprint ships:

- Official `grade-local`: **+212.71 USDC**, 18 trades, 5.43% maximum
  drawdown, guardrails met.
- Buy-and-hold on the dev window: about -891 USDC. Dev leaderboard
  median: about -179 USDC across 6,460 ranked entries.
- The dev top (+3,142.04 USDC, fifth place +3,141.97) is dominated by
  exact dev-schedule entries that cannot transfer to the forward
  final window; this causal rule is built to transfer instead.

## Run

`python3 main.py` reads harness batches on stdin and writes one reply
per batch on stdout. Deterministic: no clock, random, network, or
environment reads.
