---
layout: default
title: About
permalink: /about/
---
<section class="page-head">
  <div class="wrap">
    <h1>How these ideas are built</h1>
    <p>What each week holds, how the numbers are made, and what they can't tell you.</p>
  </div>
</section>
<div class="wrap narrow" markdown="1">
<div class="prose" markdown="1">

{% include disclaimer.html %}

## What each week holds

- **Weekly screen:** a handful of defined-risk setups on liquid names with a dated catalyst inside the expiry, ranked by catalyst strength and reward to risk. Each one has a thesis, a take-profit, a stop and a time stop.
- **Earnings plays:** the week's earnings reports where the option market's implied move looks rich or cheap against how far the stock has actually moved on past reports. Rich moves get an iron condor, cheap moves get a straddle, and names with no edge are marked Pass.
- **Calendar:** the macro releases, company events and earnings dates that bear on the ideas.

## How the numbers are made

- Premiums are priced with Black-Scholes from each name's published implied volatility, or from the at-the-money straddle for earnings plays, at the close stated on each week's page. They are not quotes from a live chain, so bid and ask, skew and real strike spacing are not in them.
- Earnings win rates and expected values come from simulating the earnings move with a fat-tailed distribution sized to the stock's history, using the weaker of two history sources.
- Max loss and max gain are per contract (100 shares) unless a line says per share.

## What they can't tell you

- Prices move between the weekend this is written and Monday's open. Check the live chain and rebuild the trade at real prices before entry.
- Earnings dates and times come from public calendars that sometimes disagree. Each week notes the conflicts it found.
- Defined risk is not low risk. Every structure here can lose its full max loss, and a straddle can lose all of its debit.

Nothing on this site is a recommendation to buy or sell anything, and nothing here was placed as a trade.

</div>
</div>
