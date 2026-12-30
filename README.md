<p align="center"><img src="assets/insider27-banner.png" alt="Insider 27 logo: a low-poly gold football with a rising market arrow" width="820"></p>

# Insider 27: Market Analytics for EA SPORTS FC 27

> **Showcase only.** This repository shows the project with screenshots and a description. The source code is in a private repository and is **not** published here. See [Source code and usage](#source-code-and-usage).

Insider 27 is a web app I designed and built that tracks about **19,000 tradeable cards** in the EA SPORTS FC 27 Ultimate Team market. It recommends **what to buy, at what price, what to sell it for, and why**. Every profit figure is net of the market's 5% sell tax (`profit = sell × 0.95 − buy`). It also builds squads within a coin budget, using the game's chemistry and rating rules.

It only gives recommendations. It never connects to an EA account and never automates anything in the game.

![Dashboard](screenshots/01-dashboard-trade-ideas.png)

## Highlights

- **10 trading strategies**: SBC investments, evolution demand, price-floor buys, underpriced vs. true peers, trending, bounce buys, fodder dips and spikes, new cards cooling, best time to trade, and stockpiling for SBCs.
- **Backtesting engine**: replays each strategy on the collected price history, measures hit rates, and re-tunes sell targets once there are enough past cases.
- **Paper-trading simulator**: buy and sell with pretend coins at live prices, with price-step validation, FIFO cost basis, profit and loss per strategy, and undo.
- **SBC cost solver**: a min-cost knapsack-style solver whose cheapest solutions come within about 2% of the leading community site's.
- **Squad builder**: reproduces the game's chemistry and team-rating rules across **29 formations**. Its upgrade finder stays within budget and has 40+ filters, and an auto-improve mode builds the best upgrade plan.
- **Data pipeline**: a scheduled collector takes a price snapshot every minute and refreshes SBCs and evolutions every 2 minutes, all stored in SQLite.
- **Accounts and security**: salted PBKDF2 password hashes, hashed session tokens, lockouts after repeated failed sign-ins, per-page access control, and an audit log.

## Screenshots

*Taken from the running app with a demo account. Cards, prices and charts are real market data the app recorded up to 13 December 2026.*

### Card details: price history, break-even price and PlayStyles for any card
![Card details](screenshots/07-card-price-history.png)

### SBCs & Evolutions: what each new challenge will consume, and whether the buy window is still open
![SBCs and Evolutions](screenshots/02-sbc-investments.png)

### Team Builder: squad rating, chemistry and true strength, with upgrades within your budget
![Team Builder](screenshots/03-team-builder-chemistry.png)

### Compare: up to six cards side by side
![Compare players](screenshots/06-compare-players.png)

### The numbers: fodder price index with buy and sell signals
![Numbers](screenshots/04-numbers-fodder-index.png)

### Market: every tradeable card with live prices, ratings and 7-day trends
![Market](screenshots/05-market-all-cards.png)

## Tech

| Area | What it uses |
|---|---|
| Backend | Python standard library only (no frameworks): HTTP server with 50+ JSON endpoints, background collector threads |
| Storage | SQLite (WAL), with backups and migrations |
| Frontend | A single-page app in plain JavaScript, HTML and CSS, with no external libraries; charts and sparklines are drawn by hand |
| Analysis | Signal detection, backtesting, a min-cost SBC solver, and chemistry/rating models |
| Testing | An offline simulation suite with 100+ checks on saved real data: planted price patterns, exact chemistry cases, paper-trading maths, upgrade limits |
| Deployment | A Google Cloud VM with CI/CD from GitHub Actions, plus scripted backup and restore |

About 8,000 lines of code: roughly 5,600 of Python and 2,700 of JavaScript, CSS and HTML.

## Source code and usage

The source code is **private** and is not part of this repository.

© 2026 Aaryyan Bahl. All rights reserved. No license is granted to copy, modify, distribute or use this project, its screenshots or its design. See [LICENSE](LICENSE).

If you're a recruiter or hiring manager and want a walkthrough or a live demo, contact me on [LinkedIn](https://www.linkedin.com/in/aaryyan-bahl) or through my GitHub profile.

*Not affiliated with or endorsed by EA SPORTS. Market data comes from public community sources.*
