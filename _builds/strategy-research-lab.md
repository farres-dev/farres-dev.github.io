---
layout: build
title: Strategy Research Lab
description: The testing ground behind the trading bot. Every strategy idea gets backtested on years of data, checked for the classic mistakes that make backtests lie, and then run on paper against the market before it gets near real money.
tech: [Claude, Python, pandas, yfinance, Kalshi API]
year: 2026
status: Active
image: /assets/images/builds/strategy-research-lab/cover.svg
order: 6
---

## The idea

It's easy to make a trading strategy look amazing in a backtest. It's much harder to find one that
still works on data it has never seen. I wanted a repeatable process that kills bad ideas cheaply,
before they cost anything.

## How it works

1. **Backtest** — test the idea on years of history, with fees and realistic fills
2. **Try to break it** — check for the mistakes that make results look better than they are
3. **Paper trade** — run it live with fake money, side by side with simply holding the S&P 500
4. **Go live small** — only what survives all three steps reaches the real bot

So far that's **160+ backtest reports** across stocks, ETFs, options, crypto, overnight holds, and
prediction markets.

## The mistakes it checks for

- **Look-ahead** — using information the strategy couldn't have known at the time
- **Survivorship bias** — testing only on companies that still exist today, which quietly drops
  the ones that went bust. Fixing this in one study took its results down a clear notch.
- **Stale prices** — one "edge" in prediction markets turned out to be old quotes nobody could
  actually trade on. It disappeared once that was fixed.
- **Overfitting** — every result is re-checked on a later period the strategy wasn't tuned on

## Paper trading, with kill switches

Each strategy that passes gets its own paper account that updates every trading day. A daily
report compares it with the S&P 500 and a cash-like fund over the same window. Each one has
automatic **kill switches** — for example, if trading costs come in higher than the backtest
assumed, it gets flagged and stopped before any money is involved.

## What I've learned

Most ideas fail, and that's the point. Crypto strategies, most prediction-market bets, and a
couple of my own earlier strategies were dropped because the data said so. A good research process
is mostly a machine for saying "no" — so the few "yeses" can be trusted.

I also use it to audit research done by other AI models: rerun their numbers independently,
look for the same mistakes, and decide what deserves a paper trial.
