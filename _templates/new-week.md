---
title: "Week of Dec 7, 2026"
week_of: 2026-12-07          # the Monday the week starts
date: 2026-12-06             # the day you post it
priced: "the Dec 4, 2026 close"
top_pick: "One line naming the best idea, for example: NVDA Dec 18 150/160 call spread"
summary: "One or two sentences on what leads this week and why. Shows on cards and at the top of the page."
source: "Where the original lives, for example Google Drive: Duet / Trading / Options Screen, Week of Dec 7 2026"

ideas:
  # One block per idea. kind is screen (weekly setups) or earnings (earnings plays).
  # Leave out any line you don't have; the page only shows what is filled in.
  - kind: screen
    rank: 1
    ticker: "SPY"
    company: "S&P 500 ETF"
    strategy: "Bear put spread"     # spelled as in _data/strategies.yml
    bias: "Bearish"                 # Bullish, Bearish, Neutral or Big move
    legs: "Buy 715 put, sell 690 put"
    expiry: "Dec 18 monthly"
    est_price: "$5.48 debit"
    max_loss: "$548"                # per contract
    max_gain: "$1,952"
    breakeven: "$709.52"
    reward_risk: "3.6x"
    spot: "$728.32"
    catalyst: "What happens inside the expiry, with day and time in ET."
    thesis: "Why the setup should pay."
    target: "Take-profit rule."
    stop: "Stop rule."
    time_stop: "When to close if neither is hit."
    vol_note: "Implied vol, IV rank and historical vol, and what they mean for the structure."

  - kind: earnings
    rank: 1
    ticker: "CRM"
    company: "Salesforce"
    strategy: "Iron condor"
    bias: "Neutral"
    verdict: "Pass"                 # optional: Pass, Small or skip, and so on
    legs: "Buy 172.5 put, sell 182.5 put, sell 212.5 call, buy 222.5 call"
    expiry: "Dec 4"
    reports: "Wed Dec 2, after close"
    spot: "$197.98"
    implied_move: "10.5%"
    past_move: "7.2% and 6.4% (two sources)"
    est_price: "$4.43 credit"
    max_loss: "$557"
    max_gain: "$443"
    breakeven: "$178.07 to $216.93"
    win_rate: "70%"
    ev: "$0.28"
    plan: "When to open and when to close."
    watch: "What could go wrong."

screened_out:
  - "TICKER: why it was looked at and left out."

events:
  - { day: "Mon Dec 7", time: "10:00 AM", event: "What happens", bears_on: "SPY" }
---

## How this week was built

A few sentences on the method and what wasn't checked live.

## Open questions

- **Label:** anything unsettled, like a disputed earnings date.

## Sources

The sites read and when.
