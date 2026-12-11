<a href="https://opticalpha.net"><img src="https://opticalpha.net/img/opticalpha.webp" width="40" height="40" alt="OpticAlpha logo"></a>

# OpticAlpha: Trading Terminal Documentation

Technical reference for the [OpticAlpha](https://opticalpha.net) real-time market data terminal.

[![Live terminal](https://img.shields.io/badge/live-opticalpha.net-10B981)](https://opticalpha.net) [![Docs site](https://img.shields.io/badge/docs-docs.opticalpha.net-10B981)](https://docs.opticalpha.net)

---

## How the terminal is organised

The terminal has **19 tabs in 6 groups**. A left sidebar lists the groups and tabs (it collapses to an icon rail, shortcut `[`); on phones a bottom bar opens each group. A strip above the panes shows the tab's **sub-views** (keys `1`-`9` jump between them) and a **ticker search** that works on every tab: type a symbol, or press `/` or `Ctrl/Cmd+K`, to open that ticker's Deep Dive. Cards update in real time over one multiplexed WebSocket as new data arrives.

| Group | Tabs |
|---|---|
| **Global** | Economy, Rates & FX, News, Cross-Asset Vol, Predictions |
| **Equities** | Signals, Overview, Movers, Earnings, Ownership |
| **Stock** | Deep Dive |
| **Options** | Options Overview, Flows & Screeners, Trade Builder |
| **Crypto** | Crypto, Perps, Whales |
| **Alt Data** | Insiders & Congress, Socials |

Each tab has a feature page with screenshots and a recorded walkthrough at [opticalpha.net/features](https://opticalpha.net/features).

---

## Global

### Economy

Four sub-views, with the US economic calendar as a rail on the right.

- **Overview:** three verdict cards (Inflation, Labor, Growth), each opening its detail view, above the FRED indicator tiles (18 indicators in five groups: Growth & Output, Inflation & Money, Labor Market, Rates & Credit, Policy & Sentiment). Every tile carries a sparkline.
- **Inflation:** a **CPI | PCE** switch. CPI shows the headline and core trend, what is driving it (each component's contribution to year-on-year inflation, ranked), and shelter, supercore and release detail. PCE shows its own tiles and the components that are moving prices.
- **Labor:** nonfarm payrolls with revisions, the unemployment rate, wages and the other jobs-report series, with a plain-language verdict.
- **Growth:** real GDP with what drove it (consumption, investment, government, trade), plus the related output series.

The Inflation, Labor and Growth views are built on the server from the official US statistics releases (labor and price data from the Bureau of Labor Statistics, GDP and PCE from the Bureau of Economic Analysis). They check for new data against the release calendar: every few minutes around a scheduled release and every 6 hours otherwise, so a new print appears within minutes of publication. Months that have not been published are left out.

**Use case:** reading the inflation, jobs and growth picture and what each print means for Fed expectations, on release days and in between.

---

### Rates & FX

Three sub-views.

- **Rates:** live US Treasury yields by maturity (1M to 30Y), five rate tiles, and the full yield curve analysis: a curve verdict, the curve against policy with 1-week, 1-month, 3-month and 1-year comparisons, benchmark spreads (3m10y, 2s10s, 5s30s, 2s5s and the 2-5-10 butterfly) with percentile ranks, spread history with inversion periods shaded, implied rate path, a tenor heatmap and range position. Built from daily US Treasury yields, so the curve analysis runs one day behind.
- **Funding & Credit:** a funding verdict (ample, normal, firm or tight) with sentences, a rate corridor view (IORB, SOFR, TGCR, EFFR, OBFR against the Fed target range), stress gauges, a one-year funding tightness chart, and the credit and liquidity tiles (HY credit spread, financial stress, Fed assets, reverse repo).
- **FX:** live spot rates for 7 pairs (EURUSD, USDJPY, GBPUSD, USDCAD, AUDUSD, USDCHF, NZDUSD) with a 30-day correlation matrix, 14-day ATR volatility in pips; CFTC COT non-commercial net positioning; central bank policy rates with rate history; and an economic calendar for the 8 FX-relevant currencies.

**Key concepts:**
- **COT non-commercial:** hedge funds and large speculators. Extreme one-sided positioning signals reversal risk, not continuation.
- **ATR in pips (14-day, simplified):** used for position sizing. If EURUSD ATR is 60 pips, a 120-pip target needs 2x ATR conviction.
- **2s10s:** 10Y minus 2Y yield. Negative means the curve is inverted.

**Use case:** macro regime identification, Fed policy context, carry-trade context, speculator positioning for reversal setups.

---

### News

FedWatch rate probabilities showing FOMC meeting outcomes across hold, cut, and hike scenarios (with a Fed Delta chip for how those odds have repriced), above three live feeds: Truth Social / X posts, Market News, and Crypto News. The US economic calendar (actual vs forecast vs prior) sits as a rail on Rates & FX.

**Use case:** pre-market monitoring, economic event timing, rate trajectory before trading rate-sensitive sectors.

---

### Cross-Asset Vol

One 0-100 stress score for global markets, built from 18 markets and ranked against each market's own last 12 months (higher means more stressed). Panels: a summary strip with the verdict, a stress timeline by asset class, "What stands out" flags (most important first), "Where each market stands", a market ledger, and an options-premium view. Markets whose last reading is too old are left out and counted.

**Use case:** a single regime check across equities, rates, FX, commodities and crypto, and spotting which market is driving the stress.

---

### Predictions

Implied probabilities, order book depth, and term structure for top finance-relevant Kalshi prediction markets: Fed rate decisions, CPI prints, BTC price bands, NFP, GDP, and more. Two sub-views: **Odds** (Kalshi against FedWatch as an expected rate path in basis points, with a cut/hold/hike strip for the next meeting, plus the biggest 24-hour odds shifts) and **Markets** (a series list with detail per market). A capital velocity metric shows how fast money is rotating through a market. Sparklines come from 24-hour hourly candlesticks.

**Key concepts:**
- **Implied probability:** a market's YES/NO contract price read directly as a probability (a contract trading at 62c implies 62%).
- **Term structure:** how implied probability shifts across contracts with different resolution dates for the same event.

**Use case:** cross-checking options-implied Fed odds against Kalshi's own pricing, positioning ahead of CPI/NFP prints.

---

## Equities

### Signals

- **Confluence:** a Conviction Radar that casts a directional vote per ticker from six independent sources (options flow, social, congress, insider, analyst, Hot List heat).
- **Rating changes:** every analyst rating action (initiated, upgraded, downgraded, reiterated, price-target changes) normalized to one scale across brokers, with a per-broker Credibility badge: a rolling 90-day hit-rate grade reconciled against real price moves after each call. Search any ticker for its consensus trend, history, and a Target Map of every analyst's price target against the current price, with options-implied one-year odds.

**Use case:** cross-source conviction before sizing a position, weighting an upgrade or downgrade by how reliable that broker has been.

---

### Overview

A hero strip with SPY, QQQ, DIA and IWM tiles, VIX, and a Fear & Greed gauge (0-100); a **Market Flow** board for each index (who is moving it, how much of the move comes from heavy volume, and what options positioning leans toward, with a plain-language verdict); a sector heat map, sector strength and a market breadth histogram; and a news row with Top Stories, Hourly Insights and Market Trends.

**Use case:** start-of-day context and volatility regime check.

---

### Movers

A ranked Hot List of what is moving today (composite of trade activity, search interest, and news attention), Unusual Volume, a Conviction Radar, an IPO Calendar, and session-aware (pre, post, overnight) gainers, losers, gap ups and gap downs.

**Use case:** gap scanner for pre-market setups, finding unusual participation.

---

### Earnings

Three sub-views.

- **Implied vs History:** this week's reporters, with the options-implied move against the median absolute post-earnings move and a ratio bar, plus the historical beat rate.
- **Calendar & Calls:** the upcoming earnings calendar with EPS estimates, an earnings news feed, and on-demand AI call summaries per ticker and quarter.
- **Earnings Plays:** names flagged RICH, CHEAP or CALIBRATED against their own historical realized move.

**Use case:** spotting earnings names where options are mispricing the expected move.

---

### Ownership

- **By fund:** aggregate view of all 13F filings from SEC EDGAR (most added, most reduced, new positions, fully closed) for the current quarter, per-fund holdings trend across multiple quarters, and a Top Institutions leaderboard ranked by AUM.
- **Crowding:** which stocks concentrated 13F money is piled into together, and how that has shifted quarter over quarter.

**Note:** 13F data is quarterly with a 45-day filing lag. It shows where institutional money was 6-7 weeks ago, useful for structural positioning, not short-term signals.

**Use case:** institutional convergence signals (several funds opening the same position), crowded-trade detection, fund rotation tracking.

---

## Stock

### Deep Dive

A per-ticker workspace, opened by searching any symbol from any tab. Five sub-views: **Research**, **Analysts**, **Options**, **Earnings**, **Ownership**. A **Download report** button builds a landscape PDF of the whole Deep Dive with takeaways first (subscribers and trials only, limited to 6 reports per hour).

- **Research:** an analyst consensus bar and valuation ruler (analyst price range and median target against price, fair value and intrinsic value) with key tiles; **Capital Flow**; an **Analysis** grid; **Financials** (income Sankey, revenue, earnings and free-cash-flow charts with an analyst forecast band, and a peer scatter); a **Scorecard** against sector medians; **Quality & Dividend** scores; **Health & Valuation Checks**; and **Supply Chain**. Top holders live in the Ownership sub-view.
- **Analysts:** a KPI row (target dispersion, stale targets, net revisions), the latest rating by firm, an event study of how the price reacted after past rating changes (shown as "collecting history" until there are enough events), and the analyst detail: **Consensus Trend** (Buy/Hold/Sell over time), the **Target Map** (every analyst's latest target against the current price, with options-implied one-year odds), **Top Analysts** ranked by track record, and recent rating activity.
- **Options:** on-demand GEX (gamma exposure) analysis: **Price & Gamma Positioning** (candles with strike-aligned GEX, DEX and open-interest panels and key levels such as call wall, put wall and zero gamma), a **Gamma Squeeze** radar, an **IV Profile**, and **Expiration %**.
- **Earnings:** an earnings strip with every past post-earnings move against the options-implied band for the next report (implied move, median realized move, ratio, drift after a beat, beat rate), "bet vs result" rows for each past report, and the AI call summary with a quarter selector.
- **Ownership:** a verdict band with headline tiles, one "Who moved it" table (current conviction holders and the quarter's largest moves per fund), top-fund activity, "held alongside" chips (same funds, similar size), and an ownership network graph.
- **ETFs:** a fund gets its own set: **Overview** (a "Fund read" verdict first, then price with 50/200-day averages, returns, contributors, earnings inside the fund, IV vs HV, and price against the model fair value of what the fund holds), **Holdings** (daily fund weights, with the latest public SEC N-PORT filing as the fallback for funds without them; a verdict, a treemap, concentration, sector and country exposure), **Options**, and **Ownership** (the 13F institutions holding the fund, and whether they are adding or leaving, laid out like the stock Ownership view).

**Key concepts:**
- **GEX zero line:** the boundary between low-vol (dealers long gamma, absorb moves) and high-vol (dealers short gamma, amplify moves) regimes.
- **Call wall / put wall:** the strikes with the largest positive and most negative net gamma, which often act as resistance or support.

**Use case:** pre-trade research and dealer gamma positioning for a specific name.

---

## Options

### Options Overview

Market-wide aggregate options picture, top to bottom: an Options Pulse (30-day call/put ratio), a Sector Flow Rollup, Max Pain & Positioning for SPY, QQQ, and DIA by nearest expiry, and Most Active Options by notional with put/call breakdown.

**Key concept:** **max pain** is the strike where most contracts expire worthless, a price gravity point near expiry.

**Use case:** sector-level options positioning and pinning levels near expiry.

---

### Flows & Screeners

Three sub-views.

- **Flow & Scores:** the near-real-time unusual options flow feed, ingested about every 5 minutes (sweeps, spreads, and BIG and WHALE prints by premium) with premium, volume and open interest, a Flow Score leaderboard, and a By ticker view. Multi-leg spreads are grouped into one card. Search by ticker or company and sort by Newest or Largest.
- **Concentration:** volume z-score against the ticker's own 250-day history, net-premium z-score once enough sessions have been collected, and an opening-vs-closing table.
- **Screeners:** 0DTE contracts by volume and IV rank, premium-selling puts and calls by annualized return, and earnings plays.

**Key concepts:**
- **Sweep:** aggressive multi-exchange order, often directional.
- **Block:** single large print.
- **Whale:** very large premium trade.

**Use case:** directional signals from flow, ranking premium-selling candidates by risk-adjusted return.

---

### Trade Builder

State a view on a ticker (lands at a price, stays between two prices, or breaks out of a range, by an expiry) and get defined-risk option trades ranked as Anchor, Sweet spot and Reach. A verdict strip shows the odds of the view, the 1-sigma range and IV rank; each trade shows its payoff chart, legs, net delta and an "if it gets there" scenario grid. Set a maximum risk to filter the ideas. It is an educational calculator, not advice.

**Use case:** turning a directional or range view into a specific, capped-risk structure.

---

## Crypto

### Crypto

Four sub-views: **Market**, **ETF Flows**, **Corporate BTC Holdings**, **Context**. The Market view has BTC and ETH live prices, a Crypto Fear & Greed gauge, summary tiles for total open interest, OI-weighted funding, BTC + ETH liquidations and ETF net flow, liquidation maps (forced-liquidation clusters by price level and leverage tier), perp breadth, and a rule-based regime verdict for BTC and ETH (a score from nine drivers, with no price targets or probabilities). ETF Flows shows Bitcoin spot ETF daily flows with a written read on the streak and 30-day net; Corporate BTC Holdings tracks treasury holdings. Context covers cross-asset correlation, liquidity, Fear & Greed statistics and the ETH/BTC ratio.

**Key concept:** on the liquidation heatmap, large clusters act as price magnets, not just risk zones.

**Use case:** liquidation-level targeting, ETF flow as an institutional demand signal, segment rotation.

---

### Perps

Three sub-views.

- **Regime:** a positioning scatter of every perp: 24-hour open-interest change against 24-hour price change, coloured by funding rate. It shows which coins are being built up or unwound, and whether longs or shorts are paying to hold.
- **Derivatives:** **Funding & Carry** for BTC and ETH (how persistent funding has been over 30 days per venue, and the ranked cross-venue carry pairs across the major perpetual futures exchanges, with a verdict), then funding extremes and a full perp universe table (funding, open interest, basis) across roughly 230 perpetual futures markets. Each perp's detail view carries a read tagged Crowded, Squeeze risk, Leverage building or Quiet, for the 60 largest contracts by open interest.
- **Orderflow:** per coin (BTC and ETH), a Tape or Flow view (the toggle is remembered). **Tape** shows a verdict, a liquidity heatmap, cumulative volume delta (CVD) with volume, and book & walls (top 20 levels). Alert chips flag DOM imbalance, large resting walls, thinning liquidity, block prints, volume spikes, liquidations of $250K+ (BTC) or $100K+ (ETH), and liquidation cascades. **Flow** has 1H, 4H and 24H windows (a window shows how much of it is covered while it fills) and shows a size verdict from four trade-level tests, open-interest decomposition, price impact, a volume profile, trade size buckets and liquidation stress (read at a 2% move against estimated market-wide volume).

**Key concept:** **CVD** is a running total of buy volume minus sell volume. Rising CVD confirms aggressive buying; divergence between price and CVD signals exhaustion.

**Use case:** spotting overleveraged funding extremes (squeeze risk), order book imbalance for scalping, CVD divergence as an exhaustion signal.

---

### Whales

Large perpetual-futures wallets grouped into four cohorts (Mega Wallets, PnL Champions, Elite Wallets, Rising Stars), each with its top positions; a Positions Leaderboard; a detail view for a selected address; and a Live Whale Tape of large trades.

**Use case:** tracking which wallets are behind the positioning.

---

## Alt Data

### Insiders & Congress

- **Congress trades:** trades reported under the STOCK Act, showing politician, party, chamber, ticker, transaction type, and amount range. Filter by party and sort by filed date, traded date, or performance.
- **Insider trades:** SEC EDGAR Form 4 filings. Open market purchases and sales only, minimum $100,000, 30-day rolling window, with a **Clusters** view that groups cluster buys. Sourced directly from SEC EDGAR, not a third-party provider.

**Key concepts:**
- **Open market buy:** the highest-quality insider signal. It requires public disclosure and carries legal restrictions.
- **10b5-1 plan:** pre-scheduled trades that carry less information than discretionary open market buys.

**Use case:** C-suite open market buys as conviction signals, congressional sector positioning clues.

---

### Socials

Two sub-views. **Attention vs price** plots the 40 most-mentioned tickers by mention velocity against today's price change, with a shaded "attention, no price move yet" zone. **Trending** has WallStreetBets trending tickers ranked by mention count with 24-hour momentum, and a short-squeeze watchlist showing short float percentage, days to cover, and mention count.

**Use case:** retail attention spikes on high-short-interest names as squeeze setup indicators.

---

## Also in the terminal

**AI Chat** is free and needs no login. Ask plain-English questions ("is AAPL's IV high right now," "who's buying Tesla") and get a live-data answer back. It is not a tab: it is a cross-cutting Q&A layer over the same data.

---

## MCP server for AI agents

OpticAlpha publishes its market data as a free, keyless, read-only MCP server, so AI agents can query the same datasets the terminal shows. No signup, no API key. Data is delayed (options ~15 min) and is not investment advice.

Endpoint: `https://mcp.opticalpha.net/mcp` (Streamable HTTP)

Tools:

- `list_datasets` – list the 22 public market datasets (slug and one-line description).
- `get_dataset` – fetch one dataset by slug as JSON or Markdown. Each result carries an `as_of` UTC time, a license link and a ready-made citation.

Datasets cover options flow, GEX, 13F holdings, yield curve, funding rates, Fed odds, crypto liquidations, insider and congressional trading, and more. Full list: [opticalpha.net/llms.txt](https://opticalpha.net/llms.txt)

### Add it to your client

Claude Code:

```
claude mcp add --transport http opticalpha-data https://mcp.opticalpha.net/mcp
```

Cursor, VS Code, Claude Desktop (`.cursor/mcp.json` / `mcp.json`):

```json
{
  "mcpServers": {
    "opticalpha-data": {
      "url": "https://mcp.opticalpha.net/mcp"
    }
  }
}
```

Listed in the official MCP Registry as `net.opticalpha/opticalpha-data`.

---

## Update Frequency Reference

| Channel | Fastest update |
|---|---|
| Crypto prices | Real-time |
| FX spot rates | Real-time |
| Options flow | ~5-minute poll |
| Crypto liquidations | Real-time |
| Perps derivatives (funding/OI) | ~30-second poll |
| Crypto orderflow (tape, book, Flow) | ~10-second poll |
| Options overview (put/call ratio, Most Active) | ~5-minute poll (Max Pain ~15 minutes) |
| Fed rate odds (FedWatch) | ~hourly poll |
| Whale tape and whale leaderboard | ~5-minute poll |
| Kalshi prediction markets | ~5-minute poll |
| Index prices | 1-minute candles |
| VIX | ~60 seconds |
| Yield curve | ~60 seconds |
| Crypto regime and context | ~5-minute recompute (history refreshed every 6 hours) |
| Cross-venue funding carry | ~30-minute poll |
| Treasury curve and funding conditions (Rates, Funding & Credit) | Daily data, polled every 6 hours |
| Economy: CPI, PCE, jobs report, GDP | Checked every few minutes around a scheduled release, every 6 hours otherwise |
| Options screeners (0DTE/premium/earnings) | ~5-minute poll |
| Market breadth, short squeeze rank, pre-market movers, confluence signals | ~5-minute poll |
| Analyst ratings | ~3.4-hour poll |
| Fear & Greed (stock and crypto) | ~15-minute poll |
| Economic calendar | Daily schedule, release values ~60-second poll |
| Crypto ETF flows | Daily data, polled every 6 hours |
| Corporate BTC holdings | Hourly poll |
| CFTC COT | Weekly |
| FRED macro series | Monthly |
| Institutional 13F | Quarterly |
| Ownership > Crowding (13F-derived) | Quarterly |
| Congressional trades | Days after filing |
| Insider Form 4 | Days after filing |
| AI Chat | On-demand (not streamed) |

---

## Links

- Terminal: [opticalpha.net/terminal](https://opticalpha.net/terminal)
- Features: [opticalpha.net/features](https://opticalpha.net/features)
- Public data: [opticalpha.net/data](https://opticalpha.net/data) (delayed snapshots, with Markdown and JSON twins)
- MCP server for AI agents: `https://mcp.opticalpha.net/mcp` (free, keyless, read-only; see [data sources](docs/data-sources.md#public-data-snapshots))
- Blog: [opticalpha.net/blog](https://opticalpha.net/blog)
- Videos: [opticalpha.net/videos](https://opticalpha.net/videos) (narrated terminal walkthroughs with chapters and transcripts)
- X: [@OpticAlphaNet](https://x.com/OpticAlphaNet)
- Bluesky: [opticalpha.bsky.social](https://bsky.app/profile/opticalpha.bsky.social)
- LinkedIn: [linkedin.com/company/opticalpha](https://www.linkedin.com/company/opticalpha)
- Instagram: [@opticalpha_official](https://www.instagram.com/opticalpha_official/)
- Pinterest: [pinterest.com/opticalpha](https://www.pinterest.com/opticalpha/)
- Telegram: [t.me/opticalpha](https://t.me/opticalpha)
- YouTube: [@OpticAlpha870](https://www.youtube.com/@OpticAlpha870)
- TikTok: [@opticalphateam](https://www.tiktok.com/@opticalphateam)
