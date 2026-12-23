---
layout: default
title: Trading Terminal Glossary
description: Definitions for GEX, CVD, max pain, COT, liquidation maps, gamma squeeze, and 50+ other terms used in the OpticAlpha market data terminal.
---

# Trading terminal glossary

Definitions for terms used across the OpticAlpha terminal. Each entry covers what the term means, the mechanic behind it, and how it surfaces in the terminal.

---

## Options and gamma

**GEX (Gamma Exposure)**
A measure of how much market makers must buy or sell the underlying asset to stay delta-neutral as price moves. Positive GEX means dealers are long gamma and absorb volatility. Negative GEX means dealers are short gamma and amplify moves. The GEX zero line is the boundary between these two regimes.

**DEX (Delta Exposure)**
Delta exposure by strike (delta times open interest times 100 times spot), signed like GEX: call delta adds and put delta subtracts. Positive DEX means call delta outweighs put delta, negative means the reverse, and the overall DEX bias reads bullish or bearish once the net passes about 10% of gross delta exposure. Shown per strike in the GEX channel.

**Max pain**
The strike at which the total intrinsic value of expiring options (puts and calls, from open interest) is lowest, so option buyers as a group lose the most. Price is sometimes said to drift toward it into expiry, though that pull is not guaranteed. Most relevant in the final 2-3 days before expiry. The terminal shows it for the nearest expiry of SPY, QQQ and DIA, and per expiry on a ticker's volatility card.

**Call wall**
The strike with the largest positive net gamma exposure. It is gamma-weighted, not raw open interest, and is not limited to strikes above spot. Hedging flow around it tends to lean against an approach, so it often acts as overhead resistance, but it is a tendency, not a hard limit.

**Put wall**
The strike with the most negative net gamma exposure, also gamma-weighted and not limited to strikes below spot. It often acts as support, but price pushes through it regularly, especially on a strong catalyst.

**Zero gamma line**
The price level where net GEX changes sign, found by recalculating the profile at hypothetical prices from 15% below to 15% above spot. Above it: low volatility, price tends to mean-revert. Below it: high volatility, price moves get amplified by dealer hedging flows.

**Squeeze radar**
A per-ticker setup score (0-100) for how close conditions are to a gamma squeeze, shown as a likelihood bucket from unlikely to imminent with a bullish or bearish bias. Built from five factors: the negative-gamma regime, proximity to a call or put wall, flow alignment, volume confirmation and delta bias. A separate market-wide Squeeze Radar ranks stocks by short interest as a share of float.

**Gamma squeeze**
When dealers short gamma are forced to buy the underlying aggressively as price rises, which pushes price higher, which forces more buying. Self-reinforcing loop that causes rapid price acceleration.

**Options sweep**
An aggressive options order routed across multiple exchanges simultaneously to fill quickly at any available price. Associated with informed or directional intent. Contrasts with a passive limit order sitting on one exchange.

**Block trade**
A single large options print executed as one order, typically off-exchange or negotiated. Large premium, not necessarily directional: can be hedging. The terminal has no separate block tag: its flow feed marks sweeps and spreads, and a large single print shows through the BIG or WHALE tier.

**Whale print**
An options print whose premium is at least two standard deviations above the average of the flow on screen (BIG is one standard deviation), regardless of structure. Spread legs are excluded so they do not skew the tiers.

**Open interest (OI)**
The total number of outstanding options contracts that have not been settled or closed. High OI concentration at a strike creates structural support or resistance as dealers hedge those positions.

**Put/call ratio**
Total put volume divided by total call volume. Above 1 means more put activity. Below 1 means more call activity. Useful as a sentiment indicator but not directional on its own: puts are used for both hedging and bearish bets.

**Expected move**
The market-implied price range for a stock by a given expiry, from the at-the-money straddle (call plus put). Compared with the stock's historical move around earnings, it flags options as RICH (more than 20% above) or CHEAP (more than 20% below) in the earnings screener.

---

## Crypto

**Liquidation heatmap**
A visualisation of where forced liquidations would cluster if price reaches certain levels. Derived from open perpetual futures positions and their leverage tiers. Large liquidation clusters act as price magnets because reaching them triggers cascading forced sells or buys that push price further.

**CVD (Cumulative Volume Delta)**
The running total of aggressive buy volume minus aggressive sell volume, calculated from individual trade data. The terminal shows it as the change over a rolling 60-minute window. Rising CVD confirms buyers are in control. Falling CVD confirms sellers. Divergence between price and CVD signals exhaustion: price making new highs while CVD falls means buyers are losing conviction.

**Perpetual futures**
Cryptocurrency futures contracts with no expiry date. The funding rate mechanism keeps the perpetual price anchored to spot. Positive funding means longs pay shorts (market is bullish and leveraged). Negative funding means shorts pay longs.

**Funding rate**
The periodic payment between long and short holders of perpetual futures. Extreme positive funding indicates overleveraged longs and increases squeeze risk to the downside. Extreme negative funding indicates overleveraged shorts.

**Crypto Fear and Greed Index**
A 0-100 composite sentiment gauge for crypto markets. Below 25 is extreme fear, above 75 is extreme greed. Historically, extreme fear has preceded recoveries and extreme greed has preceded corrections. Used as a contrarian signal.

**Whale alert**
A large transaction on-chain or in perpetuals, typically above a threshold that suggests institutional or large-account activity. In the terminal, whale alerts surface large perpetual trades on BTC and ETH.

**Bitcoin spot ETF flows**
Daily net inflows and outflows from US-listed Bitcoin and Ether spot ETFs. Sustained outflows reduce spot buying pressure. Sustained inflows increase it. The terminal shows the 30-session net, the 7-session net and the current inflow or outflow streak, and describes institutional demand as strong or weak past about $0.5 billion for Bitcoin and $0.1 billion for Ether.

**Orderbook depth**
The full ladder of outstanding bid and ask orders at each price level. Imbalances between bid and ask depth indicate short-term directional pressure. Large walls on one side can act as temporary support or resistance.

**Open interest decomposition**
A change in perpetual-futures open interest split into new longs, new shorts, shorts closing and longs closing, by pairing the sign of the open interest change with whether net market buying was positive or negative in each five-minute bar. It shows who is adding risk and who is leaving. A best estimate, since both sides can open and close within one bar.

**Crypto regime verdict**
A one-word read on the macro and positioning backdrop for Bitcoin and Ether, from Constructive through Neutral to Defensive. It sums up to nine scored drivers: real yields, the dollar, Fed liquidity, stablecoin supply, spot ETF flows, price trend, leverage, Fear and Greed, and distance below the cycle peak. It describes the backdrop, not a price forecast.

**Funding carry grade**
A letter grade (A to D) for a pair of perpetual venues where a short on one and a long on the other would earn the funding difference. It weighs net return after taker fees, consistency of the spread, liquidity and risk, and pairs under 24 hours old are capped at C. It does not include margin cost, slippage or two-leg execution risk.

**Flow verdict**
A read on whether large traders are in control of a perpetual market: Large buyers in control, Large sellers in control or Two-way flow. It runs four size tests (average print size, mid-size prints, very large prints and open interest exposure) and needs at least three to agree.

---

## Forex

**COT (Commitment of Traders)**
A weekly report published by the CFTC every Friday, covering positions as of Tuesday that week. Shows net positioning of non-commercial traders (hedge funds and large speculators), commercial traders (hedgers), and small speculators. The non-commercial net position is the primary signal traders use.

**Non-commercial positioning**
The aggregate net long or short position of hedge funds and large speculators in a futures market. Extreme one-sided positioning historically precedes reversals, not continuation, because the trade is crowded. Used as a contrarian signal, not a momentum signal.

**COT extreme**
When non-commercial net positioning reaches a multi-year high or low. No precise threshold, but visually obvious on a chart. Historically associated with trend exhaustion in that currency pair.

**Carry trade**
Borrowing in a low-interest-rate currency to buy a higher-yielding one, profiting from the rate differential. JPY is the most common funding currency. Carry trades unwind rapidly when risk sentiment deteriorates, causing sharp moves in the funding currency.

**ATR (Average True Range)**
A measure of average daily price movement over a rolling period. The forex tab shows a simplified 14-day form: the average absolute day-to-day change in the close, in pips, with no high-low range. Used for position sizing: a 60-pip ATR on EURUSD means a 120-pip target requires 2x normal ATR conviction.

**Central bank rate**
The benchmark interest rate set by a country's central bank. Differentials between central bank rates are a primary driver of currency pair direction over medium timeframes. The terminal tracks rates for the Fed, ECB, BOE, BOJ, BOC, RBA, and RBNZ.

---

## Macro

**Yield curve**
A plot of US Treasury yields across maturities, typically 2Y, 5Y, 10Y, 30Y. A normal curve slopes upward (longer maturities yield more). An inverted curve (2Y yielding more than 10Y) has historically preceded recessions by 12-18 months. The terminal shows the live curve refreshing every 60 seconds.

**Yield curve inversion**
When short-term Treasury yields exceed long-term yields. The 2Y-10Y spread is the most watched measure. Persistent inversion signals that markets expect the Fed to cut rates in the future, implying expectations of economic slowdown.

**FRED indicators**
Economic data series published by the Federal Reserve Bank of St. Louis. The terminal surfaces 18 series across growth, inflation, labor, rates, and policy. Updated on official release schedules.

**Core PCE**
Personal Consumption Expenditures price index excluding food and energy. The Federal Reserve's preferred inflation measure. Monthly release. More stable than CPI, which is why the Fed targets it.

**Supercore inflation**
Price inflation in core services excluding housing and energy. It removes goods and shelter, leaving labor-heavy services, so the Fed reads it as a gauge of wage-driven price pressure. Usually quoted as an annualised month-on-month pace.

**Shelter inflation**
The housing part of CPI, mainly rent and owners' equivalent rent. It is the largest CPI component and lags market rents because leases reprice slowly.

**NFP (Non-Farm Payrolls)**
Monthly US employment report released on the first Friday of each month. One of the most market-moving data releases. Large beats push yields and the dollar higher. Large misses do the opposite.

**Sahm rule**
A recession trigger that fires when the three-month average US unemployment rate rises 0.50 percentage points above its lowest three-month average of the prior 12 months. The Labor view plots the gap against that trigger. It is a coincident indicator: it confirms a downturn, it does not give early warning.

**Curve steepener and flattener**
How the gap between short and long Treasury yields is changing. A steepener means the gap is widening, a flattener that it is narrowing. Bull means yields are falling, bear that they are rising, giving four moves: bull steepener, bear steepener, bull flattener and bear flattener. The Curve view labels the shape inverted (2s10s below zero), flat (under 25 basis points) or steep (over 150).

**Funding verdict**
A read on US funding conditions (ample, normal, firm or tight) from the gap between SOFR and the Fed's interest on reserve balances rate: tight at 10 basis points or more, firm above 5, ample at minus 5 or lower, normal otherwise.

**FOMC rate probabilities**
Market-implied probabilities of each possible Fed Funds rate outcome at the next FOMC meeting, derived from Fed Funds futures pricing. Shown in the terminal as a bar chart across hold, cut, and hike scenarios. Tracked via the CME FedWatch methodology.

---

## Markets, volatility and signals

**Market breadth**
The share of an index's member stocks that are up, tracked through the session for the S&P 500, Nasdaq 100 and Russell 2000. It shows whether buying is broadening or narrowing and how the typical stock is doing against the index.

**Market Flow board**
An estimate of which sectors and stocks pushed an index up or down today: each member's share of float-adjusted value times its price move, summed by sector, with an options-flow lean and a volume tag. It ignores the index provider's exact divisors, so it will not match the published change precisely.

**Volatility stress score**
Where a market's implied volatility (or realised volatility where options are thin) ranks against its own trailing year, from 0 (quietest) to 100 (most volatile). Markets are scored over 1, 3, 6 and 12 months and rolled into asset-class scores and a global level with crypto at half weight. Under 25 is Low, under 50 Moderate, under 75 Elevated and 75 or more High. Calculated at end of day.

**Signal confluence**
A ticker that appears in two or more of eight signal feeds at once (options flow, insider buying, analyst upgrades, squeeze ranking, social trending, movers, earnings calendar and hot list), ranked by the summed strength of its chips. It counts agreement and does not weigh direction, so it is not a return forecast.

**Defined-risk spread**
An options position built from a bought and a sold option so that the maximum loss and maximum profit are both fixed at entry. Trade Builder starts from a stated view (lands at, stays between or breaks out of, by an expiry) and lists structures with cost, maximum loss, return on risk and model odds. It prices with a European-style model, so the figures approximate US options.

**Crowding score**
A 0-100 score for how many concentrated, hedge-fund-like 13F filers hold a stock and how large it is in their books, scaled so the most crowded name is 100. Index funds and broad index ETF positions are excluded. 13F data is quarterly and lags by up to 45 days.

---

## Filings

**Form 4**
SEC filing required when a corporate insider (director, officer, or 10%+ shareholder) buys or sells company stock. Must be filed within two business days of the transaction. Open market purchases are the highest-quality signal: the insider is spending their own money with full knowledge of company fundamentals.

**10b5-1 plan**
A pre-scheduled trading plan set up in advance, typically when the insider does not have material non-public information. Sales under a 10b5-1 plan carry less informational signal than discretionary open market transactions because they were scheduled months earlier.

**13F filing**
Quarterly report required from institutional investment managers with over $100 million in assets under management. Shows all US equity holdings as of quarter end. Filed within 45 days of quarter end, meaning the data is 6-7 weeks stale by the time it is public. Useful for structural positioning signals, not short-term signals.

**Schedule 13D and 13G**
SEC filings by anyone who owns more than 5% of a company's shares. 13D is used when the holder may seek to influence the company, 13G is the shorter form for passive holders. Shown in the Large stakes view and the Deep Dive Ownership view.

**Form 144**
A notice that an insider or large holder plans to sell restricted or control shares. It is filed around the sell order, so it is not an early warning, and a filed notice does not prove the sale happened. Shown in the Planned sales view.

**8-K**
The report a US public company files to announce a material event between its quarterly reports. Listed on the Deep Dive Filings timeline with offerings and planned sales.

**STOCK Act**
Stop Trading on Congressional Knowledge Act. Requires members of Congress and their staff to disclose stock trades within 45 days of the transaction. Disclosures are public and tracked in the terminal.

**Congressional trade**
A stock transaction reported under the STOCK Act by a sitting member of Congress or their spouse. Not necessarily based on non-public information, but sector concentration patterns across multiple members can signal policy direction.

---

## Prediction markets

**Implied probability**
A prediction market's YES/NO contract price read directly as a probability. A contract trading at 62c implies the market assigns a 62% chance to that outcome. Moves with new information the same way an options-implied probability does.

**Term structure (predictions)**
How implied probability shifts across contracts with different resolution dates for the same underlying event. For example, a Fed rate-cut market priced differently for the next meeting versus the one after. Divergence between near and far contracts signals where the market expects the resolution of uncertainty to land.

**Capital velocity**
A measure of how fast money is rotating through a prediction market. High velocity on a thin market can move implied probability sharply on modest volume.

---

## Terminal-specific

**WebSocket feed**
A persistent connection between the terminal and the data server that pushes new data as it arrives, without the client needing to request it. Most real-time channels in the terminal use WebSockets; polled channels are batched on the server and then pushed the same way. Contrasts with polling, where the client requests data on a fixed interval.

**Channel**
One of the distinct live data streams behind the OpticAlpha terminal's 19 tabs. Each channel has its own cards, its own data source, and its own update frequency; some tabs combine several channels.

**Squeeze radar score**
A 0-100 per-ticker score for proximity to gamma squeeze conditions, shown as a likelihood bucket from unlikely to imminent. Combines the gamma regime, wall proximity, flow alignment, volume confirmation and delta bias.

---

*Full terminal documentation: [github.com/OpticAlpha870/trading-terminal-docs](https://github.com/OpticAlpha870/trading-terminal-docs)*

*Live terminal: [opticalpha.net/terminal](https://opticalpha.net/terminal). 14-day free trial, no credit card required.*
