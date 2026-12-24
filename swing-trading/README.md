# Indian Stock Market Swing Trading Screener – Rule-Based & AI-Assisted Strategies for NSE Stocks

Explore rule-based swing trading strategies designed to identify, rank, and evaluate potential multi-day trading setups across the Nifty 500 stock universe.

The AlgoPandas Swing Trading Module brings together technical swing strategies, momentum and relative-strength confirmation layers, institutional and corporate event scoring, a Next Candle Predictor, and a multi-agent AI confidence evaluator.

Instead of manually checking hundreds of daily charts, volume trends, and corporate announcements, traders can use this module to narrow down stocks that match predefined swing trading conditions.

**Explore the live generated signals:**  
https://marketinsights.algopandas.com/generated-signals/

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Strategy Categories](#strategy-categories)
- [How the Swing Module Works](#how-the-swing-module-works)
- [How AI Confidence Works](#how-ai-confidence-works)
- [Understanding Swing Results](#understanding-swing-results)
- [Why Use Rule-Based Swing Screeners?](#why-use-rule-based-swing-screeners)
- [Who Can Use It?](#who-can-use-it)
- [Important Considerations](#important-considerations)
- [Explore MarketInsights](#explore-marketinsights)
- [About AlgoPandas](#about-algopandas)

---

## Overview

Swing trading requires traders to monitor daily price structure, moving averages, momentum indicators, volume participation, and supporting market or corporate catalysts. Manually tracking these conditions across a large number of stocks can be time-consuming.

The AlgoPandas Swing Trading Module is designed to simplify this research process. It scans the Nifty 500 universe (filtered for liquidity) using predefined technical rules, scores each qualifying setup with institutional and corporate event data, attaches next-day directional probabilities, and validates signals through a multi-agent AI confidence review.

| Attribute | Details |
| :--- | :--- |
| **Platform** | MarketInsights by AlgoPandas |
| **Market** | Indian Stock Market (NSE) |
| **Stock Universe** | Nifty 500 (filtered by minimum 500,000 average daily volume) |
| **Screening Approach** | Rule-based technical screening, multi-factor scoring & AI validation |
| **Strategies** | 5 core swing strategies |[cite: 8, 9, 12, 13]

**View live generated signals:**  
https://marketinsights.algopandas.com/generated-signals/

---

## Key Features

### 1. Multi-Strategy Swing Screening
Evaluate stocks across five complementary strategies covering mean reversion, trend pullbacks, momentum crossovers, OBV-backed breakouts, and two-candle SMA confirmations.[cite: 9, 12]

### 2. Liquidity & Nifty 500 Stock Coverage
Filter out thinly traded symbols below 500,000 average daily volume before indicator calculation so the module focuses on a more liquid universe of Indian stocks.[cite: 9]

### 3. Confirmation & High-Conviction Layers
Apply strategy-specific confirmation filters including 5-day momentum, a cross-sectional market-relative strength proxy, volume accumulation, ADX, ATR, and OBV. For confirmed S3, S4, and S5 signals, an optional winning-combo overlay flags setups in backtested sweet-spot ranges.[cite: 9, 12]

### 4. Institutional & Corporate Event Scoring
Cross-reference each signal with bulk deals, block deals, insider trading activity, corporate actions (such as buybacks and dividends), and corporate announcements (such as acquisitions, expansions, and partnerships).[cite: 12]

### 5. Next Candle Predictor (V4.1)
Compute directional scores, confluence counts, and next-day long/short prediction percentages alongside the swing signals.[cite: 12]

### 6. Multi-Agent AI Confidence Review
Use Claude Haiku 5.5 to run three structured agents—a Bull Researcher, a Bear Researcher, and a Confidence Analyst—evaluating each enriched signal to produce a 0–100 evidence-consistency score, strengths, risks, and an independent stock analysis summary.[cite: 13]

### 7. Automated Trade Levels & Forward Return Tracking
Generate ATR-based stop-losses, 1:2 / 1:4 risk-reward targets, and 3-day low anchors. The module automatically backfills 1-day, 2-day, 5-day, 10-day, and 15-day maximum forward returns on subsequent runs.[cite: 12]

---

## Strategy Categories

The Swing Trading Module organizes its strategies into two complementary layers.

### Technical Swing Strategies
- **S1:** RSI Oversold Reversal (mean reversion)
- **S2:** EMA20 Pullback (trend pullback)
- **S3:** MACD Bullish Crossover (momentum)
- **S4:** EMA9 EMA30 OBV Breakout (trend & breakout)
- **S5:** SMA18 Two Candle Breakout (price action confirmation)[cite: 9, 12]

> *Note: Volume Surge Breakout is disabled due to poor historical profit factor, and Golden Cross is planned pending longer EMA50 history.*[cite: 9, 12]

### Scoring & AI Validation Layer
- Winning-Combo High-Conviction Overlay
- Institutional, Corporate Action & Announcement Wrapper Scoring
- Next Candle Predictor (V4.1) directional confluence
- Bull / Bear / Confidence multi-agent AI evaluation[cite: 9, 12, 13]

---

## How the Swing Module Works

The module processes daily market data through a structured multi-stage workflow:

1. **Universe & Liquidity Filtering:** Filters the NSE dataset to Nifty 500 stocks and removes thinly traded symbols with an average daily volume below 500,000 shares.
2. **Indicator & Signal Generation:** Calculates technical indicators (RSI, EMA, SMA, MACD, OBV, ADX, ATR) and identifies raw swing setups along with confirmation and winning-combo tags.
3. **Directional Prediction Overlay:** Runs the Next Candle Predictor (V4.1) per symbol to attach directional prediction percentages and confluence scores.
4. **Signal Ranking & Return Tracking:** Deduplicates signals, applies soft confirmation filters, calculates ATR-based stop-losses and targets, applies institutional/corporate wrapper scoring, and backfills historical forward returns.
5. **Context Enrichment:** Combines each signal with live stock fundamentals (PE, ROE, market cap, dividend yield, debt-to-equity), technical summaries, scorecards, recommendations, and the latest 5 detected candlestick patterns.
6. **Multi-Agent AI Evaluation:** Runs a Bull Researcher, Bear Researcher, and Confidence Analyst to synthesize the evidence into a structured 0–100 consistency score with key strengths and risks.[cite: 8, 9, 12, 13]

---

## How AI Confidence Works

The AI Confidence layer evaluates the **quality and internal consistency** of each generated swing signal using Claude Haiku 5.5 (`claude-haiku-5-5`). It is strictly grounded in the supplied data—no outside market knowledge or invented facts are used.[cite: 13]

### 1. What We Feed Into the AI
Each signal is separated into two structured sections before being sent to the AI agents:

- **Generated Signal:** The primary evidence, including:
  - Strategy name and action (`BUY`)
  - Technical indicators (RSI, MACD histogram, EMA 9/20/30, ADX, ATR, OBV)
  - 5-day momentum and relative strength vs. the market median
  - Price position and distance from moving averages
  - Volume analysis (volume vs. 10-day average, OBV confirmation)
  - Market context (confirmation flags, technical/ranking scores, winning-combo tags)
  - Institutional activity (bulk deals, block deals, insider trades)
  - Corporate events (corporate actions and announcements)
  - Trade levels (entry, stop-loss, targets, risk-reward)
- **Current Stock Analysis:** Secondary validation data, including:
  - Live price, change, and percent change
  - Fundamentals (P/E ratio, ROE, market cap, dividend yield, debt-to-equity)
  - Technical outlook (trend, RSI signal, MACD signal, technical summary)
  - Latest 5 detected candlestick patterns
  - Recommendation and stock scorecard[cite: 8, 12, 13]

### 2. The Three-Agent Review Process
Every eligible signal goes through three sequential AI roles:

1. **Bull Researcher Agent:** Builds the strongest evidence-based case *in favor* of the trade (maximum 60 words), focusing on trend alignment, momentum, volume confirmation, institutional/corporate support, and favorable stock analysis.
2. **Bear Researcher Agent:** Identifies the strongest evidence *against* the trade (maximum 60 words), flagging weak or conflicting indicators, poor volume confirmation, weak fundamentals/scorecard, corporate risks, or bearish chart patterns.
3. **AI Confidence Analyst Agent:** Synthesizes all four inputs—the generated signal, current stock analysis, bull reasoning, and bear reasoning—to assign the final confidence score and independent stock summary.[cite: 13]

### 3. What the AI Outputs
For each evaluated signal, the module returns a structured JSON object containing:

- **Confidence Score (0–100):** A higher score means the technical evidence, market context, and current stock analysis align strongly with the signal and strengths outweigh risks. A lower score reflects conflicting indicators, weak confirmation, or contradictory stock analysis.
- **Reason:** A concise explanation of why the score was assigned.
- **Strengths:** Key supporting points favoring the setup.
- **Risks:** Key concerns, conflicts, or execution risks.
- **Stock Analysis:** An independent snapshot summarizing the current condition of the stock, including:
  - Overall trend and condition summary
  - Technical outlook
  - Fundamental outlook
  - Positive factors
  - Risk factors[cite: 13]

> **What AI Confidence Does *Not* Do:** It does **not** predict future returns, estimate profit probability, predict price targets, or provide investment advice. It strictly measures how strongly the available structured evidence supports the generated signal.[cite: 13]

---

## Understanding Swing Results

A swing signal indicates that a stock has matched the conditions defined by a particular strategy and its confirmation layer. It does not mean the stock will move in the expected direction.

Each evaluated setup provides structured context to help review the opportunity:

- **Composite Ranking:** Combines technical score, wrapper score (institutional + corporate + announcement), RSI strength, volume strength, and trend strength.
- **Trade Levels:** Signal-day close as entry price, ATR-based stop-loss (or fallback low / 3% below close), Target 1 (2× risk), and Target 2 (4× risk), plus 3-day low anchors.
- **High-Conviction Tags:** Flags for S3–S5 setups falling in backtested sweet-spot bands across RSI, volatility, and volume.
- **Predictor Context:** Shifted next-day long and short prediction percentages, plus same-day scores and confluence counts.
- **AI Confidence:** Measures internal evidence consistency across the generated signal and current stock analysis—not future return or profit probability.[cite: 9, 12, 13]

---

## Why Use Rule-Based Swing Screeners?

Rule-based screening helps traders apply consistent criteria across a broader stock universe every trading day. This can help with:

- Reducing repetitive manual daily chart checks
- Filtering out illiquid stocks automatically
- Combining technical setups with institutional and corporate catalysts
- Ranking multiple qualifying signals with a transparent composite score
- Tracking historical forward returns systematically[cite: 9, 12]

Screeners help organize market research. They do not remove market uncertainty or promise profitable trades.

---

## Who Can Use It?

The Swing Trading Module can be useful for:

- Retail swing traders
- Technical analysts
- Active NSE market participants
- Traders researching breakout, pullback, and reversal setups
- Quantitative and algorithmic trading enthusiasts
- Developers building rule-based or AI-assisted market screening pipelines

Basic knowledge of technical analysis and trading risk management is recommended.

---

## Important Considerations

- Screening results depend on the rules, lookback history, and market data used by each strategy.
- The relative strength check uses a cross-sectional market-median proxy rather than a true sector-grouped median.[cite: 9]
- Different strategies can produce different or conflicting signals for the same stock.
- The AI confidence score only evaluates internal consistency of the supplied data; it does not predict future returns or probability of profit.[cite: 13]
- Transaction costs, slippage, liquidity, and market volatility can affect actual trading outcomes.
- Always validate a strategy and manage risk independently before trading.

> **Disclaimer:** This repository is for educational and informational purposes. Nothing here constitutes investment advice or a recommendation to buy or sell securities.

---

## Explore MarketInsights

The Swing Trading Module is part of **MarketInsights by AlgoPandas**, a platform focused on Indian stock market research, technical analysis, and trading tools.

Explore more:

- [Intraday Stock Screener](https://marketinsights.algopandas.com/intraday-screener/)
- [Candlestick Pattern Screener](https://marketinsights.algopandas.com/candlestick-patterns/)
- [Sector Rotation Insights](https://marketinsights.algopandas.com/sector-rotation/)
- [Market Education](https://marketinsights.algopandas.com/market-education/)
- [MarketInsights Homepage](https://marketinsights.algopandas.com/)
- [Create a Free Account](https://marketinsights.algopandas.com/register/)

Explore the live generated swing signals:

**https://marketinsights.algopandas.com/generated-signals/**

---

## About AlgoPandas

AlgoPandas develops algorithmic trading software, quantitative stock screeners, and automated trading solutions for the Indian stock market.

MarketInsights is built to make market research, technical analysis, and trading-related information more accessible through a collection of research tools and educational resources.

**Website:** https://marketinsights.algopandas.com/