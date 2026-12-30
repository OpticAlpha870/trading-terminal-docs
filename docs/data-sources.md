---
layout: default
title: Data Sources
description: Where each OpticAlpha terminal channel sources its data: primary feeds, official regulatory databases, and update frequencies.
---

# Data sources

Every channel in the OpticAlpha terminal connects directly to a primary source — official regulatory databases where the data is public record, and dedicated real-time market data feeds elsewhere. Specific commercial data-vendor relationships are not published; the descriptions below cover coverage, methodology, and freshness.

---

## Options

**Options flow feed**
Near-real-time unusual options activity from a dedicated options-flow data feed. Prints are classified as sweeps, blocks, or whale trades based on order routing and size. Ingested about every 5 minutes and pushed to the terminal over the WebSocket when new prints are found.

**GEX and max pain calculations**
Derived from real-time open interest and options chain data. GEX is calculated per strike using the standard dealer gamma exposure formula: open interest × gamma × contract multiplier × spot price. Max pain is calculated from the full options chain for the nearest expiry. Refreshes continuously during market hours.

**Live GEX (SPY and QQQ)**
Computed from the 30-day option book of each ETF and painted through the session: a new frame about every 10 seconds, with the full book re-read about every 5 minutes.

**New and closed positions**
The contracts where open interest grew or shrank, today's estimate beside the last settled session, from the same options data.

---

## Crypto

**BTC and ETH prices**
Live 1-minute candlestick data from a real-time crypto exchange feed. WebSocket, real-time.

**Liquidation heatmap**
Constructed from open perpetual futures positions and leverage tier data across major exchanges. Liquidation clusters are calculated at each price level based on estimated margin requirements per leverage tier.

**Whale alerts and cohorts**
Large perpetual futures trades above a notional threshold appear in the Whales tab's Live Whale Tape, refreshed about every 5 minutes. The same tab groups large wallets into four cohorts (Mega Wallets, PnL Champions, Elite Wallets, Rising Stars) with their top positions, a Positions Leaderboard, and a per-address detail view.

**Crypto Fear and Greed Index**
Composite index combining price volatility, market momentum, social media volume, Bitcoin dominance, and Google Trends data. Polled about every 15 minutes.

**Bitcoin and Ethereum spot ETF flows**
Daily net flow data for US spot BTC/ETH ETFs. Updates daily after market close.

**Flow Score, spread grouping and concentration**
Derived from the live options flow feed. Each print is scored and rolled up per ticker into the Flow Score leaderboard; multi-leg prints filled in the same second on one underlying are grouped into a single spread card. Volume z-scores compare today's options volume to the ticker's own 250-day history, and net-premium z-scores appear once enough daily sessions have been collected.

**CVD and orderbook depth**
Real-time exchange feed for BTC and ETH perpetuals. Cumulative Volume Delta calculated from individual trade aggressor-side data. Orderbook depth from the Level 2 feed.

**Orderflow Flow view**
Derived from the same perpetual trade tape and 5-minute open-interest history. Open-interest decomposition, price impact, volume profile and size buckets are computed from those inputs. Anonymous trades carry no wallet, so the verdict uses trade-level tests only.

**Funding persistence and cross-venue carry**
Settled funding history from the public market data of the major perpetual futures exchanges (no keys). Recomputed every 30 minutes, since funding settles every one to eight hours.

**Crypto regime and context**
Rule-based regime verdicts for BTC and ETH, built from nine drivers in live price, derivatives, ETF, stablecoin, Fear and Greed and Fed balance-sheet data already used elsewhere in the terminal. Cross-asset correlation uses daily returns. Recomputed every five minutes from cached history, with the history itself refreshed every six hours.

---

## Forex

**Live spot rates**
Real-time FX spot prices for 7 major pairs (EURUSD, USDJPY, GBPUSD, USDCAD, AUDUSD, USDCHF, NZDUSD). Real-time during market hours.

**CFTC COT positioning**
Directly from the Commodity Futures Trading Commission's [weekly Commitments of Traders report](https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm). Published every Friday at 3:30 PM ET, reflecting positions as of the prior Tuesday. The terminal updates automatically after each Friday release.

**FX Calendar**
Economic events for all FX-relevant currencies (USD, EUR, GBP, JPY, CAD, AUD, NZD, CHF) with consensus estimates and prior values. Updates as new estimates are published.

**Central bank rates**
Policy rates for the [Federal Reserve](https://www.federalreserve.gov/), [European Central Bank](https://www.ecb.europa.eu/), [Bank of England](https://www.bankofengland.co.uk/), [Bank of Japan](https://www.boj.or.jp/en/), [Bank of Canada](https://www.bankofcanada.ca/), [Reserve Bank of Australia](https://www.rba.gov.au/), and [Reserve Bank of New Zealand](https://www.rbnz.govt.nz/). Updated on the day of each central bank decision.

---

## Macro

**US yield curve**
Live US Treasury yields across the full maturity curve (1M through 30Y). Shows the 2Y-10Y spread directly and labels the curve shape (normal, flat, or inverted). Refreshes every 60 seconds during market hours.

**FRED economic indicators**
18 data series sourced directly from the [Federal Reserve Bank of St. Louis FRED API](https://fred.stlouisfed.org/). Each series updates on its official release schedule: daily for rates and credit spreads, weekly for claims and Fed balance-sheet data, monthly for most inflation and labor data, quarterly for GDP. The terminal pulls the latest available value on each release date automatically.

The 18 series covered (they appear as the indicator tiles on the Economy Overview, the Rates view and the Funding & Credit view):

| Series | Group | Frequency |
|---|---|---|
| Real GDP | Growth & Output | Quarterly |
| Industrial Production | Growth & Output | Monthly |
| CPI Inflation | Inflation & Money | Monthly |
| Core PCE | Inflation & Money | Monthly |
| M2 Money Supply | Inflation & Money | Monthly |
| 10Y Breakeven | Inflation & Money | Daily |
| Unemployment | Labor Market | Monthly |
| Payrolls | Labor Market | Monthly |
| Jobless Claims | Labor Market | Weekly |
| 10Y Yield | Rates & Credit | Daily |
| 2Y Yield | Rates & Credit | Daily |
| Fed Funds Rate | Rates & Credit | Monthly |
| Yield Curve (10Y minus 3M) | Rates & Credit | Daily |
| HY Credit Spread | Rates & Credit | Daily |
| Fed Assets | Policy & Sentiment | Weekly |
| Reverse Repo | Policy & Sentiment | Daily |
| Financial Stress | Policy & Sentiment | Weekly |
| Consumer Sentiment | Policy & Sentiment | Monthly |

**Economy: inflation, jobs and growth**
The Economy tab's Inflation (CPI and PCE), Labor and Growth views are built from the official US statistics releases: price and labor data from the Bureau of Labor Statistics and GDP and PCE data from the Bureau of Economic Analysis. They include the component detail behind each headline (CPI and PCE components with their contribution to inflation, payrolls with revisions, GDP contributions). The terminal checks for a new release every few minutes from shortly before to a couple of hours after each scheduled release time, and every six hours otherwise, then reloads only when the agency has published new data.

**Yield curve shape**
The Rates view's curve analysis (2s10s, 3m10y and other benchmark spreads, and the curve snapshots at one week, one month, three months and one year ago) is built from daily US Treasury yields. Data is refreshed every six hours. Tenors the daily feed does not return are filled from the same official series used for the FRED indicators above.

**US funding conditions**
Overnight funding rates (SOFR and repo), reserve balances and the funding tightness history, from official Federal Reserve data. Refreshed every six hours; the rate corridor and stress gauges are computed from the same series.

**FOMC rate probabilities**
Derived from Fed Funds futures pricing. Polled about every hour.

---

## Equities

**Index prices**
Live index data for SPY, QQQ, DIA and IWM. VIX spot level updated approximately every 60 seconds.

**Market movers, Hot List and Unusual Volume**
Top gainers, losers, gap ups, and gap downs by session (pre, regular, post, overnight), a Hot List ranked from trade activity, search interest and news attention, and Unusual Volume re-ranked by relative volume. Polled about every 5 minutes during market hours.

**Analyst ratings**
Live upgrades, downgrades, and consensus data. Polled about every 3.4 hours, so a rating change can take a few hours to appear.

**Earnings implied vs history**
The options-implied earnings move comes from the earnings options screener. It is compared with the median absolute post-earnings move from the terminal's own stored earnings history, and the beat rate comes from the same stored history.

**Earnings calendar and call summaries**
Upcoming earnings dates and EPS estimates. Updates daily. Call summaries are fetched on demand per ticker and cover the latest call plus about three earlier quarters.

**Analyst Target Map**
Each analyst's latest target and track-record rank, plus an options-implied one-year price range and the implied odds of closing above the median target, computed from implied volatility. Shown when a ticker has at least six recent targets.

**Company financials**
Income statement, balance sheet, cash flow, revenue mix and analyst estimates against reported results, from a financial-statements data feed. Loaded when you open a ticker.

**Short positioning**
Short interest (a position, reported twice a month) and daily short volume (a flow), shown as two separate plots because they measure different things.

**Ex-dividends, multi-day leaders and futures positioning**
The ex-dividend calendar covers the next 10 trading days. Multi-day leaders rank companies worth $2 billion or more over 5, 20 and 60 days and year to date. Futures positioning is the weekly CFTC report by trader group.

**Deep Dive report**
The PDF is rendered from the live Deep Dive views for the ticker and cached for four hours.

**ETF holdings and fair value**
Daily fund weights from a fund-data provider, with the latest public SEC N-PORT filing as the fallback for funds that provider does not cover (for example commodity trusts). Fair value is the model value of the fund's holdings compared with its price; the verdict is built from those same figures. ETF ownership comes from the same SEC 13F filings as the Ownership tab.

---

## Filings and research

**Insider trades (Form 4)**
Sourced directly from [SEC EDGAR](https://www.sec.gov/edgar). All qualifying Form 4 filings: open market purchases and sales, minimum $100,000 notional, rolling 30-day window. No third-party data vendor. Filings surface within the SEC's own processing time, typically hours after filing.

**Large stakes (13D and 13G) and planned sales (Form 144)**
From [SEC EDGAR](https://www.sec.gov/edgar). 13D and 13G filings report holdings over 5% of a company. Form 144 is a notice of a planned sale, filed around the sell order. The Deep Dive Filings timeline lists a company's 8-K events, offerings and planned sales.

**Congressional trades (STOCK Act disclosures)**
Tracks public [STOCK Act](https://www.congress.gov/bill/112th-congress/senate-bill/2038) disclosure filings. Members of Congress have 45 days to report after the transaction date. The terminal shows the filing date, transaction date, politician name, party, chamber, ticker, transaction type, and reported amount range.

**13F institutional holdings**
Sourced directly from [SEC EDGAR](https://www.sec.gov/edgar). Covers all 13F filings from institutional managers with over $100 million AUM. Quarterly, with data available within 45 days of quarter end. Shows most added, most reduced, new positions, and closed positions per quarter.

**Social sentiment**
WallStreetBets mention counts and momentum. Short squeeze watchlist combines mention data with short float percentage and days-to-cover metrics.

---

## Predictions

**Kalshi prediction markets**
Implied probability, order book depth, capital velocity, and term structure sourced directly from Kalshi's public REST API for top finance-relevant series (Fed decisions, CPI, BTC price bands, NFP, GDP, and more). No API key required on Kalshi's end for public market data. Polled roughly every 5 minutes; sparklines built from 24-hour hourly candlesticks.

## Cross-asset stress

**Cross-Asset Vol score**
A single 0-100 stress score built from 18 markets across equities, rates, FX, commodities and crypto. Each market is ranked against its own last 12 months, so the score reads as "how stretched is this market relative to normal for that market." The score, timeline, flags and matrix are computed server-side from market price history and published as one payload.

---

## Public data snapshots

Delayed, no-login snapshots of selected terminal datasets are published at [opticalpha.net/data](https://opticalpha.net/data): over 40 pages covering gamma exposure (SPY, QQQ, IWM, DIA and large single names, plus SPY and QQQ 0DTE), unusual options activity, max pain, the yield curve and funding conditions, inflation, labor and GDP, the economic calendar, insider, Congress and 13F activity, rating changes, earnings implied moves, prediction market odds, crypto funding, liquidations, ETF flows and regime, CFTC positioning and signal confluence.

Each page has a Markdown twin (`/data/<slug>.md`), a JSON twin (`/data/<slug>.json`), a CSV (`/data/<slug>.csv`) and 30 days of daily key figures (`/data/<slug>/history.json`). The full list with freshness and columns is [/data/catalog.json](https://opticalpha.net/data/catalog.json), and one ticker across the public data is `/data/ticker/<TICKER>.json`. Free to use with credit and a link; no bulk resale ([terms](https://opticalpha.net/terms#public-data)). An index for AI agents is at [opticalpha.net/llms.txt](https://opticalpha.net/llms.txt).

### MCP server for AI agents

The same data is available as tools on a free, read-only [Model Context Protocol](https://modelcontextprotocol.io) server. It needs no account or API key.

- **Endpoint:** `https://mcp.opticalpha.net/mcp` (streamable HTTP, stateless JSON-RPC, no authentication)
- **Tools:** `get_market_brief`, `get_ticker_snapshot`, `get_gamma_levels`, `get_options_flow`, `get_liquidation_levels`, `get_calendar`, `get_history`, `list_datasets`, `get_dataset`, `search`, `fetch`.
- **Limits:** 60 requests per minute per IP. Each call reads the public `/data` snapshots, never the live terminal.
- **Setup:** [opticalpha.net/data/mcp](https://opticalpha.net/data/mcp) covers Claude, ChatGPT, Cursor and VS Code.
- **Discovery:** the server card is at [opticalpha.net/.well-known/mcp/server-card.json](https://opticalpha.net/.well-known/mcp/server-card.json).

The data is delayed and truncated, as on the public pages. It is not a live feed and it is not investment advice.

---

*Live terminal: [opticalpha.net/terminal](https://opticalpha.net/terminal). 14-day free trial, no credit card required.*
