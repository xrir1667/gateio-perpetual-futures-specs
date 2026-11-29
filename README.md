# Gate.io Perpetual Futures: Which Contracts Are Listed, What Leverage and Funding Intervals Apply, and Should a First-Timer Use USDT or BTC Margin?

Gate.io runs perpetual futures on two margin currencies, USDT and BTC, and sets leverage contract by contract. Gate's own listing announcements quote up to 100X for BTC and 20X or 50X for a dozen large caps such as ETH, LTC and BCH, while the new USDT-margined listings it documented in 2024 all launched at 50X with funding charged every 4 hours and capped at ±2% per settlement. Gate's live contract records still show a 2% funding cap today, though the funding clock is 4 hours on some pairs and 8 hours on others.

What follows covers the four contracts whose specs Gate published in full, how USDT and BTC margin differ in the currency you get paid in, what a 4-hour funding clock costs at the cap, how liquidation is marked, and the situations where opening a position is a bad idea regardless of leverage.

> **Quick take:** a first perpetual position on Gate.io is best opened on a USDT-margined pair, with leverage in single digits and a position size where a 10% move against you costs a slice of the account rather than the account. The 50X on new listings is the ceiling Gate allows, not a setting worth using. 👉 [Create a Gate account and pull up the live contract list](https://bit.ly/GateVIP).

## The four contracts with published specs

Gate.io lists a large USDT perpetual book, but only four listings spell out leverage, funding interval and funding cap in the announcement itself. Those four are the only contracts this article quotes exact numbers for. This is not a complete list of Gate's futures market.

| Contract | Margin | Max leverage | Funding interval / cap | Contract page |
| --- | --- | --- | --- | --- |
| NOT/USDT | USDT | 50X | Every 4 hours / ±2% | [NOT/USDT](https://www.gate.com/futures/USDT/NOT_USDT?ref=BVgVBl9c) |
| AVAIL/USDT | USDT | 50X | Every 4 hours / ±2% | [AVAIL/USDT](https://www.gate.com/futures/USDT/AVAIL_USDT?ref=BVgVBl9c) |
| FARM/USDT | USDT | 50X | Every 4 hours / ±2% | [FARM/USDT](https://www.gate.com/futures/USDT/FARM_USDT?ref=BVgVBl9c) |
| ORDER/USDT | USDT | 50X | Every 4 hours / ±2% | [ORDER/USDT](https://www.gate.com/futures/USDT/ORDER_USDT?ref=BVgVBl9c) |

Announcement dates, in the order Gate published them: FARM on 8 April 2024, NOT on 16 May 2024, AVAIL on 24 July 2024, ORDER on 27 August 2024.

All four use an identical template, down to the leverage and the funding cap. That consistency is the useful part: when Gate.io lists a new USDT perpetual, the starting parameters tend to look like this. It is also the reason to check the contract's own spec page before trading, since leverage limits and funding parameters get revised after listing and the announcement stays frozen at the day it was written.

There is no plan, subscription or tier to buy here. What you pay is the trading fee on each fill plus the funding payment on each interval. Gate's public contract records list a base taker fee of 0.075% and a maker rate of −0.01% (a small rebate) on USDT perpetuals, both charged per fill, so a strategy that trades in and out repeatedly pays far more in fees than a swing position that holds through a few funding windows.

## USDT margin vs BTC margin: the difference is the currency you settle in

USDT-margined and BTC-margined perpetuals are separate accounts with separate settlement currencies. To trade a BTC-margined contract you transfer BTC into your BTC Perpetual Contracts Account, and profit and loss settle in BTC. To trade a USDT-margined contract you fund the USDT Perpetual Contracts Account, and profit and loss settle in USDT.

Gate's announcements make the practical case for USDT margin directly: a stablecoin used as both margin and settlement currency "eliminate[s] the volatility in return caused by BTC price fluctuations, which are considered a better fit to beginners." The reasoning holds up. On a BTC-margined position, your balance is denominated in BTC, so your result in dollar terms moves with the BTC price even when the trade itself goes nowhere. A position that earns 2% in BTC during a week when BTC drops 8% is a losing week in the currency you actually spend.

That cuts both ways, and experienced traders sometimes want the BTC exposure. For a first account, the USDT route removes one variable from a trade that already has leverage, funding and liquidation to track. 👉 [Open the USDT-margined ORDER/USDT contract](https://www.gate.com/futures/USDT/ORDER_USDT?ref=BVgVBl9c) to see the account routing in practice.

## What a 4-hour funding clock actually costs

Funding is the periodic payment between longs and shorts that keeps a perpetual contract near spot. Positive funding means longs pay shorts; negative funding means shorts pay longs. The exchange does not keep it.

On the four contracts above, funding settles every 4 hours, which is six settlements a day, with each settlement capped at ±2%. If a rate sat at the cap for a full day, the cost would reach 12% of the position's notional value in 24 hours. On a $1,000 position that is $120 a day, more than the entire margin behind it at 10X. The cap is a theoretical maximum and not a forecast, but the arithmetic shows why funding deserves a check before entry rather than after.

Real rates sit far below the cap. Gate's live contract records at the time of writing showed, for example, 0.0041% per settlement on one 8-hour pair and −0.0072% on another. At 0.0041% on $1,000 of notional, that is about 4 cents per settlement and roughly 12 cents a day on an 8-hour clock. The interval matters as much as the rate: the same percentage charged six times a day costs twice what it costs three times a day.

Two numbers decide the cost of holding: the current funding rate and the next apply time. Both are quoted on the contract page. 👉 [Check the funding rate currently quoted on NOT/USDT](https://www.gate.com/futures/USDT/NOT_USDT?ref=BVgVBl9c) before you plan a multi-day position.

## Leverage and liquidation: where the 100X number comes from

The 100X figure comes from Gate's market description in its listing announcements: "up to 100X leverage for BTC" and "high leverage of 20X or 50X for a dozen of other assets, such as ETH, EOS, LTC, BCH, BSV and more." Those announcements date from 2024. Gate's public contract records today show per-contract caps that vary widely, with 50X on many altcoin perpetuals and 20X or 10X on others, which is why the contract's spec page rather than a general article is the place to confirm what applies to the pair you want.

Liquidation is marked with an index rather than the last trade on Gate alone. The announcements state: "We use composite indices from several exchanges to mark liquidation, thus avoiding unnecessary liquidation." A composite index makes a single wick on one venue less likely to close your position, which helps most when volatility spikes.

The protection has limits. At 50X, initial margin is 2% of notional, and Gate's contract records list maintenance rates between 1% and 5% depending on the pair. At a 1% maintenance requirement, a move of roughly 1% against your position is enough to put it into liquidation, before fees and funding are counted. The insurance fund, which the 2024 announcements describe as "over 1000 BTC" accumulated to cover liquidation losses, protects the exchange's solvency, not your margin.

## Scale, liquidity and what changed in 2026

The 2024 announcements describe Gate's perpetual market as handling "a daily volume up to 0.4 billion USDT" and the platform as listing "over 1,700 cryptocurrencies." Treat both as historical figures from the announcement date; two years is long enough for volume and listing counts to move materially in either direction.

The lineup itself has widened. On 12 November 2026, Gate.io listed five USDT-settled perpetual contracts on US stocks in a Futures Stocks section: FRHCUSDT (Freedom Holding), DUOLUSDT (Duolingo), FISVUSDT (Fiserv), KMBUSDT (Kimberly-Clark) and MSUSDT (Morgan Stanley), tradable long and short with leverage from 1X to 20X, with trading bots and copy trading available shortly after launch. Gate said at the time that it may adjust funding rates and leverage limits as market conditions change.

That last sentence is the operating rule for everything in this article. Leverage caps, funding rates and maintenance requirements are live parameters, not fixed features of the product. 👉 [Compare the leverage cap on FARM/USDT](https://www.gate.com/futures/USDT/FARM_USDT?ref=BVgVBl9c) with what the 2024 announcement quoted, and you will see how much a spec page can differ from a press release.

## Who should trade Gate.io perpetual futures, and who shouldn't

This product suits traders who already understand margin, liquidation price and funding, want to take directional positions in both directions without owning the underlying asset, and can watch an open position during the hours they hold it. It also suits traders who hold USDT and want exposure to a coin without moving funds into a spot wallet.

It does not suit anyone who wants to buy and hold a coin for months. Perpetual futures charge funding for the privilege of holding, and a long position held through a positive funding regime bleeds value that spot ownership never incurs. It does not suit anyone who would use 50X because the number is on the page; the leverage limit is a maximum the venue permits, and the position sizes it implies leave no room for the market to breathe. Gate's own announcements close with the relevant warning: "perpetual contracts are of high leverage and incur a high risk. Please trade within your financial capacity."

## FAQ

**What is the maximum leverage on Gate.io perpetual futures?**
Gate's 2024 announcements quote up to 100X for BTC and 20X or 50X for a dozen other large caps, with new USDT listings such as NOT, AVAIL, FARM and ORDER at 50X. Current per-contract caps are published on each contract's spec page and vary by pair.

**How often is funding charged?**
Every 4 hours on the four contracts detailed above, with each settlement capped at ±2%. Gate's live contract records show some pairs on a 4-hour interval and others on 8 hours, so the interval is a per-contract setting.

**What is the difference between USDT and BTC margin?**
The settlement currency. BTC-margined contracts post BTC as margin and settle profit and loss in BTC. USDT-margined contracts post and settle in USDT, which Gate describes as a better fit for beginners because returns are not distorted by BTC price swings.

**Can I practise before risking money?**
Yes. Each of the four listing announcements links a demo account on Gate's testnet where the same contracts can be traded without real funds. It is worth using for a week to see how funding posts and how close a liquidation price sits at your intended leverage.

## Before your first order

Match the setup to what you are actually trying to do:

- **Learning the interface** → use the testnet demo account first, then open a contract's spec page and read the leverage cap, maintenance rate and funding interval before funding anything.
- **Small live position** → USDT margin, 5X or below, and a pair whose current funding rate and next apply time you have checked in the last hour.
- **Already hold BTC and want BTC-denominated results** → BTC margin is the coherent choice, with the understanding that your dollar result moves with BTC independently of the trade.

Two things to confirm before sizing any position: the leverage cap and maintenance rate currently applied to that contract, and the funding rate with its next apply time. Both are live values that can change, and both decide whether a trade that looks profitable on price alone actually is.

👉 [Create a Gate account and open a contract spec page before your first trade](https://bit.ly/GateVIP)
