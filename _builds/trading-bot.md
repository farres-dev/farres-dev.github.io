---
layout: build
title: Autonomous Trading Bot
description: An autonomous AI trading system. Python watches the market all day, Claude makes the calls when something actually happens, and every order passes a safety gateway that re-checks risk with the broker before it goes through.
tech: [Claude, Python, Robinhood MCP, TradingView MCP, Streamlit]
year: 2026
status: Active
image: /assets/images/builds/trading-bot/cover.svg
order: 1
screenshots:
  - src: /assets/images/builds/trading-bot/dashboard.webp
    caption: Live execution dashboard — performance, open positions, and Claude's ranked watchlist
  - src: /assets/images/builds/trading-bot/watchlist.webp
    caption: Scored watchlist with entries, stops, and targets, alongside the operations activity feed
  - src: /assets/images/builds/trading-bot/run-details.webp
    caption: Per-run detail — every candidate graded, with the reasoning behind each pass or skip
  - src: /assets/images/builds/trading-bot/ask-the-bot.png
    caption: Ask-the-bot panel for on-demand analysis, position checks, and manual trade execution
---

## The idea

I wanted to see how far I could push an AI agent as an actual trader — not a backtest, not a
signal newsletter, but a system that reads the market and places real trades on its own.

## What it does

- Runs a **morning scan** across the top 1,000 US stocks, grading each setup against a defined strategy
- Picks the strongest setups and **sizes, enters, and manages** them automatically, with resting limit orders that wait all day for the right price
- Trades **stocks and options** (crypto was cut after testing — it didn't earn its place)
- Skips names with **earnings coming up**, and only trades stocks liquid enough to get in and out cleanly
- Logs every fill, so performance is measured on **real fills**, not estimates

## How it's built

The first version called Claude on a timer, every 15 minutes, whether anything had happened or not.
The current version is **event-driven**: Python watches prices and news all day, and Claude is only
called when there's something to decide — a stop or target is hit, a pick reaches its entry price,
or verified news breaks. That made it faster, cheaper, and much more consistent.

Claude reads the live chart through my TradingView MCP server, applies the strategy rules, and
proposes the trade. A Streamlit dashboard sits on top for monitoring.

## The guardrails

The most important part isn't picking trades, it's what stops a bad one:

- **Safety gateway** — every order goes through one gate that checks fresh account data with the
  broker first: position size, how many positions are open, and how much is at risk if the stop is hit
- **Every position has a stop** — it's part of the trade plan, then placed with the broker as a standing order
- **Daily loss guard** — a bad day halts new entries for the rest of the day
- **No double orders** — each order is recorded once, so a retry can never buy twice

## Strategies

The bot runs one strategy live at a time and treats the rest as experiments. The current live
strategy, **Newbie**, came out of a long series of backtests. Older strategies are paused or
retired when the data says they stopped earning their place, and new ideas run on **paper**
first — see the [Strategy Research Lab](/builds/strategy-research-lab).
