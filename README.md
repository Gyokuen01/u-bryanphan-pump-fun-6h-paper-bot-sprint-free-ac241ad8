# Pump.fun 6H Paper Bot — Flow Scalper

[![make.fun bounty](https://img.shields.io/badge/make.fun-$2%20USDC%20bounty-blue)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![license](https://img.shields.io/github/license/Gyokuen01/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)](https://github.com/Gyokuen01/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/blob/main/LICENSE)
[![last commit](https://img.shields.io/github/last-commit/Gyokuen01/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)](https://github.com/Gyokuen01/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/commits/main)

A deterministic paper-trading bot for the [Pump.fun 6H Paper Bot Sprint](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8) on make.fun (`pumpfun-replay/v2`, template `pumpfun-forward-6h`, ranked by `net_pnl`). It trades 10 SOL of paper money on a live 6-hour replay of pump.fun bonding curves. Free entry; top 3 net PnL share $2.00 USDC.

## How it works

Most new curves dump within minutes, but a small share attract real, broad buying and run several multiples. The bot only buys curves whose tape already proves broad demand, and it risks little per coin:

- **Breakout entry** — a curve becomes a buy when, over a 40-slot window, it shows at least 14 distinct buyers, net inflow of 0.5+ SOL, price up 4%+ and holding near its window high, with no single wallet dominating the buys and the creator never selling. Entry age 30–900 slots after creation, real SOL 5–40.
- **Recovery entry** — a curve that spiked, dumped 30%+ from its early high, and is now reclaiming 20%+ from the dip low with fresh buy flow. Early tapes shake out tight stops first and run later; this catches the move the breakout entry missed.
- **Small first, add into strength** — first buy 0.2 SOL, then up to 1.0 SOL total in 0.4 SOL adds, each only while the price stepped up and net SOL still flows in. Losers cost little; runners get size.
- **Fast exits** — hard stop at −10% of cost, trailing stop 35% from the peak (armed at +10%), 1200-slot time limit, at most 2 entries per curve with a 300-slot cooldown.
- **Guardrail probes** — tiny 0.01 SOL round trips keep the run above 20 coins traded if the main strategy ever lags its pace.

Everything is a pure function of the batches the harness sends: no clock, no randomness, no I/O, no environment reads — the two graded executions produce byte-identical action logs.

## Local results (dev window, kit simulator)

| Metric | Value |
| --- | --- |
| Net PnL | **+3.29 SOL** (mean over 4 failed-tx draws; worst +3.15) |
| Net PnL without the best coin | +0.56 SOL |
| Net PnL at 2× fees | +0.78 SOL |
| Fills / coins / round trips | 443 / 106 / 181 |
| Max drawdown | 0.18 (guardrail: 0.50) |

House baselines on the same window lose money (momentum −9.39 SOL, reversion −4.02 SOL), so the edge comes from the entry filter plus riding runners with a wide trailing stop instead of a fixed target.

## Run it

```sh
# Grade locally the way the server grades the dev phase (needs Docker for the
# default driver; --driver process runs the bot on this machine instead):
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process --bundle <transcripts.tar.gz>

# Stress: median / p10 / p90 over 20 rebuilt copies of the bot:
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process --stress
```

The grader runs `node /bot/main.ts` (Node 22.18+, TypeScript stripped as-is, no build, no install). `strategy.ts` holds the strategy, `main.ts` wires it to the SDK shim in `vendor/makefun-bot.ts` (the kit's shim, vendored byte for byte).

## License

MIT — see [LICENSE](LICENSE).
