# U.S. Equities Trading Bot

I built an automated trading system for U.S. stocks based on multi-day trend following. Its goal is to give strong trends room to run while identifying trades that have stopped behaving as expected.

## What I built

- An automated strategy that applies defined entry and exit rules to U.S. equities.
- A research workflow that reviews closed trades and uses historical market data to replay candidate rules before considering them for live use.
- Tests that compare trade decisions across market, daily, hourly, and intraday time frames using data that was available at the time.

## What I'm testing

I'm testing whether relative strength, dollar volume, and price follow-through can flag failing trades earlier. I compare those changes with the existing trailing exit to see whether they reduce large losses while preserving the strongest winning trades.

I'd use Grok to help turn recurring trade patterns into testable hypotheses and draft concise reviews that I can check against the trade records.
