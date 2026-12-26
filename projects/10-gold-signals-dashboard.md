# Gold Signals Dashboard

An XAUUSD analysis dashboard with trend signals, key levels and a Telegram alert bot.

**Status: In development**

## Problem it solves

Gold traders watch price charts, support and resistance levels and news across several apps, and they can miss a move while they are away from the screen. Gold Signals Dashboard brings the XAUUSD chart, levels and signals into one view and sends Telegram alerts when something worth attention happens, so a trader can check the market quickly and decide with the full picture in front of them.

## Target users

People who trade or follow gold (XAUUSD), small trading groups, and learners who want to study how price levels and trends behave.

## Key features

- Live XAUUSD chart with several timeframes
- Support and resistance levels drawn from recent price action
- Trend signals with a clear direction and strength note
- Telegram alerts when price reaches a level or a signal changes
- Daily summary of the market and the main levels
- Watchlist for gold and other instruments
- History of past alerts and signals
- Risk notes on position size and stop-loss placement

## Main screens

- Dashboard: price, trend, key levels and the latest signals
- Charts: XAUUSD price chart with timeframe controls
- Signals: current and past signals with their outcome
- Levels: support and resistance levels with notes
- Alerts: alert rules and delivery settings
- Journal: trade notes and a record of decisions
- Settings: Telegram connection, watchlist and preferences

## Tech stack

Frontend: Next.js with React. Backend: Node.js with Cloud Functions. Database: Cloud Firestore or Supabase Postgres. Hosting: Vercel or Firebase Hosting. AI/APIs: MetaTrader 5 and a market data API for prices, Telegram Bot API for alerts.

## How it works

1. Connect the market data feed to receive live XAUUSD prices.
2. The system calculates trend, support and resistance levels and signals.
3. Set alert rules for the levels and signals that matter to you.
4. Receive Telegram alerts when price reaches a level or a signal changes.
5. Review the chart and levels before deciding whether to trade.
6. Record the outcome in the journal to learn from each signal.

## Data model overview

Users, Prices, Signals, Levels, Alerts, TelegramChats, JournalEntries, Watchlist.

## Roadmap

MVP: live chart, key levels, basic signals and Telegram alerts. v1: daily summaries, alert rules, signal history and a journal. v2: backtesting, multiple timeframes, more instruments and performance reports.

My role: Product design, development and AI-assisted build by Faridur Rahman

---

Project page: [Gold Signals Dashboard](https://sites.google.com/view/faridur-rahman-web/web-projects/gold-signals-dashboard)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
