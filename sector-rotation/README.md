# NSE Sector Rotation Dashboard – Intraday Relative Rotation Graph (RRG)

Track how strength and momentum shift between Indian stock market sectors during the trading session.

The AlgoPandas Sector Rotation Dashboard uses a Relative Rotation Graph (RRG) built on 5-minute market data to show which sectors are leading, weakening, lagging or improving.

**Explore the live dashboard:**
https://marketinsights.algopandas.com/sector-rotation/

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [The Four Quadrants](#the-four-quadrants)
- [Data Coverage](#data-coverage)
- [How It Works](#how-it-works)
- [How to Use the Dashboard](#how-to-use-the-dashboard)
- [Reading Example](#reading-example)
- [Important Considerations](#important-considerations)
- [Explore MarketInsights](#explore-marketinsights)

---

## Overview

Sector rotation describes how market leadership moves from one sector to another. Comparing many sectors chart by chart is slow. An RRG places them all on one graph, measured against a common benchmark.

---

## Key Features

- **RS-Ratio:** a sector's strength relative to the benchmark. 100 is neutral.
- **RS-Momentum:** whether that relative strength is improving or fading. 100 is neutral.
- **Momentum Tail:** the sector's recent path on the graph.
- **Advance/Decline Ratio:** how broadly the sector's stocks are participating.
- **EMA Bandwidth:** the sector's current volatility.
- **Session Performance:** the sector's movement during the current session.
- **Composite Score:** combines strength, momentum and participation to rank sectors.

---

## The Four Quadrants

| Quadrant  | Relative Strength | Momentum  |
| --------- | ----------------- | --------- |
| Leading   | Above 100         | Above 100 |
| Weakening | Above 100         | Below 100 |
| Lagging   | Below 100         | Below 100 |
| Improving | Below 100         | Above 100 |

Sectors often move clockwise (Improving → Leading → Weakening → Lagging), but not always.

Readings very close to 100 may be treated as neutral, and a quadrant change is confirmed only after it persists. This reduces noise, at the cost of a slight delay.

---

## Data Coverage

- **Sectors:** NSE sectoral indices.
- **Stocks:** select a sector to see up to 15 of its stocks, ranked by session change, with last price and volume.
- **Timing:** intraday data in 5-minute bars during NSE market hours (9:15 AM to 3:30 PM IST).
- **Warm-up:** the calculation also uses recent data from the previous trading session, when available.

---

## How It Works

1. Collect intraday sector index prices.
2. Build an equal-weight benchmark from the sectors.
3. Calculate each sector's Relative Strength against that benchmark.
4. Standardise it using an EMA-weighted Z-score to get RS-Ratio.
5. Apply the same method to RS-Ratio to get RS-Momentum.
6. Assign a quadrant and track the direction of movement.
7. Add breadth data and calculate the Composite Score.

EMA weighting gives recent observations more importance than older ones.

---

## How to Use the Dashboard

1. Open the [Sector Rotation Dashboard](https://marketinsights.algopandas.com/sector-rotation/).
2. Look at which quadrant each sector is in.
3. Follow the tail to see where it has been moving. You can adjust how many bars it shows.
4. Select a sector to view its stocks.
5. Check charts, market direction and risk before making any decision.

---

## Reading Example

_Illustrative values only:_ a sector moves from RS-Ratio 97 and RS-Momentum 102 (Improving) to RS-Ratio 101 and RS-Momentum 103 (Leading). Its strength relative to the benchmark has moved from below to above neutral, with positive momentum.

---

## Important Considerations

- All readings are relative. A Leading sector can still be falling in price.
- Intraday positions can change quickly.
- Market data may be delayed or inaccurate.

This repository is for educational and informational purposes. Nothing here constitutes investment advice or a recommendation to buy or sell securities.

---

Explore more:

- [Candlestick Pattern Screener](https://marketinsights.algopandas.com/candlestick-patterns/)
- [Intraday Stock Screener](https://marketinsights.algopandas.com/intraday-screener/)
- [Sector Rotation Insights](https://marketinsights.algopandas.com/sector-rotation/)
- [Market Education](https://marketinsights.algopandas.com/market-education/)
- [MarketInsights Homepage](https://marketinsights.algopandas.com/)
- [Create a Free Account](https://marketinsights.algopandas.com/register/)
