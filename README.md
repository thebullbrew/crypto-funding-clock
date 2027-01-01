![The Funding Clock — preview](assets/preview.png)

![Vintage banner](assets/banner.jpg)

# The Funding Clock

**Live:** https://thebullbrew.github.io/crypto-funding-clock/

*Blockchain perpetuals, read plainly — what a long or a short pays, or collects, every eight hours, what that carry costs over the hold, and the price move needed just to break even.*

## What it does

A funding calculator for anyone holding a perpetual future. Enter your side (long or short), the full notional, the funding rate per 8 hours your venue is printing, the hold in days, and the trading fee per side. The clock computes the funding per tick, per day, and over the whole hold, the annualized funding rate, the open-plus-close fees, the all-in carry cost, that carry as a share of the margin you actually posted, and the exact price move in your favour needed just to break even. It stamps one of its seals: **LIGHT CARRY**, **EXPENSIVE CARRY**, **BLEEDING**, or **FUNDING PAYS YOU**. A sweep table reprices the same hold at six other funding rates, from −0.05% to +0.15% per 8 hours, because the rate you enter is only the weather today.

On the sample defaults — a $10,000 long at 0.03% per 8 hours held 30 days with 0.05% fees per side — funding is $3.00 a tick, $270.00 over the hold, 32.9% annualized, $280.00 all-in with fees, seal **EXPENSIVE CARRY**, and price must move 2.80% in your favour before the position earns its first dollar.

## The method

- Funding is charged on notional, not margin: payment per tick = notional × funding rate, three ticks a day.
- When the rate is positive, longs pay shorts; when it is negative, shorts pay longs. The clock signs every figure from your side.
- Annualized rate = rate per 8 hours × 3 × 365 — the honest translation of a small-looking tick.
- All-in carry = funding you actually pay (funding collected is not added as a cost) + open and close fees on notional.
- Break-even move = all-in carry ÷ notional: the distance price must travel your way before carry is covered.

## Fine print

Demo calculator. Sample and user-entered figures only — no wallet connects, no exchange account is read, and no position is opened, endorsed, or rated. Funding rates reset every interval and can flip sign; liquidation risk, slippage, and venue risk are real and are not modelled here. No keys, no funds, no transaction is ever sent. Testnet / demo mode only. Not financial advice.

## Run it

Open `docs/index.html` in any browser, or serve the `docs/` folder with any static host. Installable as a PWA; works offline after the first visit.
