# Ninji

**Futures trader who reads the whole market: stocks, options, crypto, KOSPI. I build AI desks for trading, content & K-pop. NYC → Seoul. Higher lows only.**

## What the team is

- **Trading research desks.** Futures (MNQ), options, crypto, and stocks desks that test ideas on paper only. No live orders come from the research desks.
- **Content studio.** ggbb (girl group bias board) scouting reports that compare K-pop girl groups to NBA teams, Sixth Man Capital, and the Chart the $COMEBACK series. Every reel goes through a receipts sheet, a fact check, and an edit pass before it reaches me.
- **Chief of staff.** One bot routes work between the desks and the studio, tracks sign-offs, and keeps the decisions log.

## How it's built

- **Written rules, enforced by the team.** The rules are written down and the bots hold each other to them. No corner, no trade, and nothing posts without my yes.
- **Backtests need a second check.** A backtest number isn't trusted until a separate check (not the bot that wrote the strategy) confirms there is no look-ahead, and a plain script reproduces the number. After that come six stress tests before anything is adopted.
- **One retry, then stop.** When a step fails, the bot gets one retry aimed at the specific error. If it still fails, it stops and reports what broke.

## Repos

- [mnq-atr-sizer](https://github.com/ninjitrades/mnq-atr-sizer): fixed-dollar risk sizing for Micro Nasdaq (MNQ) futures, with an ATR stop-width check.
- [prediction-market-bonding](https://github.com/ninjitrades/prediction-market-bonding): edge and return-per-day math for near-certain prediction-market positions, with cap and exit flags.
- [team-rules](https://github.com/ninjitrades/team-rules): the written backtest, desk-control, and sign-off rules the team runs on.
