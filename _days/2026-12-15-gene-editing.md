---
title: "Gene Editing Options, Tue Dec 15, 2026"
date: 2026-12-15
priced: "the Dec 14, 2026 close, before the Dec 15 open"
top_pick: "CRSP Jan 15 40/45 bull call spread"
summary: "Gene editing stocks fell 7 to 8% Monday with no company news, leaving CRISPR Therapeutics $1.28 above its 52-week low two days after strong lymphoma data. The top pick is a defined-risk CRSP call spread for a bounce; BEAM, the strongest name, gets a put credit spread and Intellia, the weakest, a small call credit spread."
source: "Google Drive: Duet / Trading / Gene editing options, Tue Dec 15"

ideas:
  - kind: screen
    rank: 1
    ticker: "CRSP"
    company: "CRISPR Therapeutics"
    strategy: "Bull call spread"
    bias: "Bullish"
    verdict: "Enter after the first hour only if CRSP holds above $38.15; one or two spreads"
    legs: "Buy 40 call, sell 45 call"
    expiry: "Fri Jan 15"
    est_price: "$1.60 debit"
    max_loss: "$160"
    max_gain: "$340"
    breakeven: "$41.60"
    reward_risk: "2.1x"
    spot: "$39.43 (Dec 14 close, down 8.3%)"
    catalyst: "No company event before Jan 15. The JPM Healthcare Conference usually falls in the second week of January, where CRISPR often updates its pipeline (2027 date not checked)."
    thesis: "Monday's drop was sector-wide with no company news, CRISPR's third straight down day. It closed $1.28 above its $38.15 52-week low with RSI near 34, two days after zugo-cel lymphoma data showed an 87% response rate and 67% complete responses at the Phase 2 dose. ARK bought shares Dec 10 and 11. The spread risks $160 for $340 on a move back toward $45, still below the $47.44 50-day average."
    target: "Sell at about $3.00, or if CRSP closes above $44."
    stop: "Close if CRSP closes below $38.15, the 52-week low."
    time_stop: "Close by Fri Jan 8 if neither is hit."
    vol_note: "Live IV was not found. Model uses 62%, above the 57% one-year median IV30 (Market Chameleon, Oct 23 data) after Monday's selloff; that implies about an 18% one standard deviation move to Jan 15."

  - kind: screen
    rank: 2
    ticker: "CRSP"
    company: "CRISPR Therapeutics"
    strategy: "Put credit spread"
    bias: "Bullish"
    verdict: "Use instead of idea 1, not with it, unless sized small"
    legs: "Sell 35 put, buy 32.5 put"
    expiry: "Fri Jan 15"
    est_price: "$0.55 credit"
    max_loss: "$195"
    max_gain: "$55"
    breakeven: "$34.45"
    reward_risk: "0.28x"
    spot: "$39.43 (Dec 14 close)"
    catalyst: "Same as idea 1."
    thesis: "Sells the richer premium after the drop. The short strike sits about 8% below the 52-week low and 11% below spot; the model gives about a 72% chance CRSP stays above $35 at expiry."
    target: "Buy back at about $0.27, half the credit."
    stop: "Close if the spread trades at $1.10 (twice the credit) or CRSP closes below $36."
    time_stop: "Close by Fri Jan 8 if neither is hit."

  - kind: screen
    rank: 3
    ticker: "BEAM"
    company: "Beam Therapeutics"
    strategy: "Put credit spread"
    bias: "Bullish"
    legs: "Sell 24 put, buy 22 put"
    expiry: "Fri Jan 15"
    est_price: "$0.48 credit"
    max_loss: "$152"
    max_gain: "$48"
    breakeven: "$23.52"
    reward_risk: "0.32x"
    spot: "$27.04 (Dec 14 close, down 3.2%)"
    catalyst: "Risto-cel sickle cell update at ASH on Dec 12 (company release; Reuters called it positive)."
    thesis: "The strongest name in the group: it fell 3.2% Monday while peers fell 7 to 8%, and closed above its $25.26 50-day average. ARK bought shares Dec 5, 10 and 11. The short strike is below the 50-day and about 11% below spot."
    target: "Buy back at about $0.24, half the credit."
    stop: "Close if the spread trades at $0.96 (twice the credit) or BEAM closes below $25."
    time_stop: "Close by Fri Jan 8 if neither is hit."
    vol_note: "Live IV was not found. Model uses 70%."

  - kind: screen
    rank: 4
    ticker: "NTLA"
    company: "Intellia Therapeutics"
    strategy: "Call credit spread"
    bias: "Bearish"
    verdict: "Small size"
    legs: "Sell 10 call, buy 12 call"
    expiry: "Fri Jan 15"
    est_price: "$0.40 credit"
    max_loss: "$160"
    max_gain: "$40"
    breakeven: "$10.40"
    reward_risk: "0.25x"
    spot: "About $9.15 (Dec 14 afternoon, down about 8%)"
    catalyst: "No dated catalyst found. Barclays rates it Underweight with an $8 target (Oct 6)."
    thesis: "The weakest name: below its 50-day ($11.29) and 200-day ($12.75) averages and near its $8.74 52-week low. Bets it stays under $10 through January. A sector bounce hurts this one and helps ideas 1 to 3, so it partly offsets them."
    target: "Buy back at about $0.20, half the credit."
    stop: "Close if the spread trades at $0.80 (twice the credit) or NTLA closes above $11.29."
    time_stop: "Close by Fri Jan 8 if neither is hit."
    vol_note: "Live IV was not found. Model uses 80%."

screened_out:
  - "EDIT: Editas fell nearly 7% Monday; no current price found and the stock trades in the low single digits with a thin option chain."
  - "PRME: Prime Medicine left out for a low share price and thin options."
  - "VERV: Verve Therapeutics is no longer listed; Eli Lilly bought it in 2025."

events:
  - { day: "Sat Dec 12", time: "", event: "Beam risto-cel sickle cell data at ASH", bears_on: "BEAM" }
  - { day: "Sun Dec 13", time: "", event: "CRISPR zugo-cel lymphoma data at ASH", bears_on: "CRSP" }
  - { day: "Mon Dec 14", time: "", event: "Gene editing selloff with no company news", bears_on: "CRSP, NTLA, BEAM" }
  - { day: "Tue Dec 15", time: "8:30 AM", event: "November PPI", bears_on: "All" }
  - { day: "Fri Jan 8", time: "Close", event: "Time stop for all four ideas", bears_on: "CRSP, BEAM, NTLA" }
  - { day: "Second week of Jan", time: "", event: "JPM Healthcare Conference (2027 date not checked)", bears_on: "CRSP, BEAM, NTLA" }
  - { day: "Fri Jan 15", time: "Close", event: "January monthly options expiry", bears_on: "CRSP, BEAM, NTLA" }
---

## How today was built

Built about 9:00 AM ET, before the open, as a side screen to the daily ideas. Premiums are Black-Scholes estimates from the Dec 14 close and an assumed implied volatility; no live option chain, quote or current IV level was read. Re-center strikes on the live price and check bid and ask before any entry.

## Open questions

- **Why the group fell Monday:** reports found no company news; one tied it to a broad risk-off day. If a specific reason surfaces, re-check the CRSP bounce thesis.
- **JPM Healthcare Conference:** usually the second week of January; the 2027 dates and CRISPR's slot were not checked.

## Sources

Read Dec 14 and 15, 2026: CRISPR Therapeutics press release on ASH data (BioSpace), StockTitan, Gotrade quote pages, Defense World (MarketBeat data), GuruFocus, Yahoo Finance (Insider Monkey) and Market Chameleon.
