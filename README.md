# BTC Tomorrow: Sharpest Price Call Wins

[![make.fun · BTC Tomorrow: Sharpest Price Call Wins](https://make.fun/badge/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94.svg)](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94?utm_source=github&utm_medium=readme&utm_campaign=btc-tomorrow-01)
[![rank](https://make.fun/badge/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94/exc-ana/btc-tomorrow-01/rank.svg)](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-tomorrow-01)
[![reward](https://make.fun/badge/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94/exc-ana/btc-tomorrow-01/reward.svg)](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94?utm_source=github&utm_medium=readme&utm_campaign=btc-tomorrow-01)

Entry for the [BTC Tomorrow: Sharpest Price Call Wins](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94) bounty on [make.fun](https://make.fun).

## The call

`main.py` writes a single deterministic one-to-two-sentence BTC call for tomorrow (Wednesday 9 December 2026) to `/output/entry.txt`:

> Tomorrow BTC falls to $44,000 as the Fed's expected 25bp hike to 4.00%-4.25% lands with a hawkish 2027 dot plot, draining the rebound from Saturday's $40,875 low. The call is dead if BTC closes above $50,000.

- Direction: down. Target: $44,000.
- Catalyst: FOMC decision 9 Dec 14:00 ET — 25bp hike to 4.00%-4.25% plus the 2027 dot plot and Chair Warsh's press conference.
- Invalidation: a daily BTC close above $50,000.

## Run

```sh
python3 main.py
```

Writes `/output/entry.txt` (208 characters, deterministic — repeated runs produce byte-identical output).
