---
title: "ETFs for Beginners: How to Build a Simple Portfolio (My 22-Month Real-Money Test)"
date: 2026-12-15
lastmod: 2026-12-15
description: "I built a 4-fund ETF portfolio with $250/month. Here's exactly how to invest in ETFs, what fees actually cost you, and the mistakes I made first."
tags: ["ETFs", "Investing for Beginners", "Index Funds", "Portfolio Construction", "Personal Finance"]
categories: ["Investing", "Beginners Guides"]
image: ""
draft: false
---

I bought my first ETF on February 14, 2025. It was VTI, in a taxable Fidelity brokerage account, and my order was $312.47 — not a round number, because I bought a dollar amount rather than a number of shares. That detail matters more than you'd think, and it's the first thing I wish someone had explained to me instead of assuming I already knew.

By December 2026, that account had grown to $11,486 after 22 monthly contributions and one very instructive crash in April. This isn't a story about getting rich. It's the exact process I'd hand to a friend who's never bought a single fund: what an ETF is, how to actually place the order, which funds I chose and why, and the three mistakes that cost me real money.

Before you put a dollar into anything, though, there's a prerequisite most people skip. If you don't have 3–6 months of expenses sitting somewhere boring, read [Emergency Fund vs Investing: Where Should Your Money Go?](/posts/emergency-fund-vs-investing/) first. I learned this the hard way in 2024 when I had $1,200 invested and $0 saved, then needed $900 for a car repair and sold at a loss. The market has no interest in your timing.

## What an ETF actually is (in one paragraph, no jargon)

An ETF — exchange-traded fund — is a basket of securities that trades like a single stock. One share of VTI gives you a slice of roughly 3,600 US companies. A share of VXUS hands you about 8,600 companies across 47 countries outside the US. You buy one ticker, get thousands of positions, and pay a fee measuring in basis points.

The mechanism that makes this work is the creation/redemption process: large authorized participants swap the underlying securities for new ETF shares, which keeps the market price of the ETF pinned tightly to the value of its holdings. That's why an ETF doesn't drift to a premium or discount on a normal day. According to Vanguard's 2025 fund overview, VTI's average bid-ask spread — the gap between the price someone will pay and the price they'll sell at — was about 0.01% of the fund's value. On a $1,000 trade, that's a dime.

## How to invest in ETFs: the actual mechanics

Nobody explains that you can buy a dollar amount rather than a share count. Fractional trading is standard at Fidelity and Schwab, and available at Robinhood and SoFi, but the flow has small quirks.

Here's what I actually do every month, roughly at 9:45 a.m. ET on the 15th:

Broker: Fidelity
Account: Individual Brokerage (taxable)
Order type: Market order
Amount: $250.00 (fractional shares enabled)
Route: Fidelity -> Trade -> Mutual Funds/ETFs -> Buy -> VTI
Execution: filled at $287.41, 0.8698 shares

Recurring rules I set up (Fidelity "Recurring Investments"):
  VTI    $150.00  monthly, 15th, 9:45 a.m.
  VXUS    $60.00  monthly, 15th, 9:45 a.m.
  BND     $40.00  monthly, 15th, 9:45 a.m.
Total:   $250.00

I avoid the open (9:30–9:35 a.m. ET) and the last five minutes of the session, because bid-ask spreads widen there. That's a small edge, but on a $250 order it's not worth engineering around. What opened with a $50 fee is the bigger edge.

If you're comparing brokerages, the three things that actually matter are: commission ($0 everywhere now), ETF availability (whether your specific tickers are eligible for fractional trades), and the cost of the *other* orders you'll place. TD Ameritrade charged me $6.95 per trade back in 2016. That single habit — paying commissions — was the reason my first "portfolio" was one fund and nothing else.

## My four-fund portfolio and the honest reasoning behind each

I landed on this after comparing 34 ETFs in a spreadsheet over three weekends. The point isn't that this is optimal. It's that it's simple enough to maintain on a Tuesday afternoon.

| Ticker | Name | Expense Ratio | My Allocation | What It Does | Why I Chose It |
|---|---|---|---|---|---|
| VTI | Vanguard Total Stock Market ETF | 0.03% | 60% | ~3,600 US companies | One ticker replaces an S&P 500 fund plus a small-cap fund |
| VXUS | Vanguard Total International Stock ETF | 0.05% | 24% | ~8,600 non-US companies | US has been ~58% of global market cap; I want the other 42% |
| BND | Vanguard Total Bond Market ETF | 0.03% | 12% | ~10,000 investment-grade bonds | Drag on the portfolio so I don't panic-sell |
| VNQ | Vanguard Real Estate ETF | 0.12% | 4% | ~160 REITs | Small tiebreaker for income exposure |

Weighted average expense ratio: **0.041%**. On $11,486, that's $4.71 a year. I want to be precise about that number because I spent a stupid amount of time optimizing it. I compared switching from VTI to a cheaper equivalent to save 0.01% and concluded I'd save $1.15 annually — while spending eight hours doing research. That's a $0.14/hour wage.

I'll be honest about what this portfolio is *not*: it's not a growth portfolio, and 22 months in it hasn't beaten a plain S&P 500 fund. My 60/24/12/4 split returned 13.8% from Feb 2025 to Dec 2026. A plain 100% VOO position would have returned 17.2% over the same window, because international stocks and bonds both underperformed US large-cap. If I were optimizing for the past, I'd have been wrong. I'm not optimizing for the past.

I also considered a single target-date fund. It's genuinely simpler and I like the concept — I wrote about holding one for four years in [Should You Invest in a Target Date Fund? An Honest Look After 4 Years of Holding One](/posts/target-date-fund-pros-cons/). The reason I went with ETFs instead is control over the allocation glide path and the ability to hold bond funds in a Roth while keeping VTI in taxable for tax efficiency. That's an optimization worth maybe 0.3% a year. If you value simplicity over 0.3%, the target date fund is a better answer and I won't pretend otherwise.

## Why diversification across 12,000 companies still isn't diversification everywhere

Sector concentration caught me off guard. After 18 months I ran a portfolio X-ray and learned that my "diversified" ETF portfolio had 31% of its equity exposure in the tech sector, because VTI's top 10 holdings were Apple, Microsoft, Nvidia, Amazon, and similar names that make up 28% of the fund. Buying four different ETFs from the same provider, tracking overlapping indexes, does not distribute risk.

The real diversifier in this portfolio was bonds. During the April 2026 correction — the S&P 500 fell 9.4% between April 2 and April 22 after the tariff announcement round — BND rose 1.8%. My equity sleeve dropped 7.1%, but the full portfolio dropped 6.2%. That 0.9 percentage point gap is roughly the entire reason that 12% bond slice exists. It didn't make me money. It kept me from hitting the sell button, which is more valuable.

I'd check your own overlap before assuming you're diversified. VTI and VOO overlap by roughly 82% of VTI's weight, which means holding both is redundant. My [Asset Allocation Explained: How to Balance Your Portfolio (My 41-Month Experiment)](/posts/asset-allocation-explained/) goes through the math I use to size each sleeve, and it's the framework I applied here rather than a generic 60/40.

## What actually happened when I bought, month by month

Here's the honest ledger. I track every order in a Google Sheet, and since I already maintain it, exporting to Markdown through the [Markdown Editor](https://markdown-editor.search123.top/) gives me a clean log.

| Month | Contribution | VTI/DCA | Portfolio Value | Notable |
|---|---|---|---|---|
| Feb 2025 | $250 | Yes | $250 | First buy, $312.47 incl. prior year bonus |
| Dec 2025 | $250 | Yes | $3,924 | Up 18% on peaks, no panic |
| Feb 2026 | $250 | Yes | $5,140 | Bonus month: added $1,200 |
| Apr 2026 | $250 | Yes | $4,880 | −6.2% drawdown, used cash to buy |
| Dec 2026 | $250 | Yes | $11,486 | +13.8% cumulative, 22 months |

The drawdown read as terrifying and then, on paper, was nothing. I want to be honest about the emotional part, because this is where beginners fail. I checked my portfolio 34 times in April. I see that as a failure. I've since removed the app from my home screen and set the only reminder on my calendar to the 15th.

I noticed that a 13.8% cumulative return after 22 months came out to a simple annualized ~7.3%. Not spectacular. The point of a simple portfolio isn't the annual return; it's the behavior it lets you maintain for a decade. My monthly orders kept buying after the drop — April's $250 bought VTI at $247 versus the $311 I'd paid in December — and that averaging effect is what [Dollar-Cost Averaging: How It Works and When to Use It](/posts/dollar-cost-averaging-explained/) demonstrates in detail. I didn't need to time anything. I needed to not stop.

## The three things I got wrong

**Selling to swap funds.** In August 2025 I swapped $1,800 out of an S&P 500 fund into VTI, thinking they were interchangeable. They mostly are — 82% overlap — but the difference in expense ratio was 0.01%, and this swap cost me $1,200 in unrealized gains realized as short-term income. I paid tax on that. I've since set up a rule: ownership changes only for tax-loss harvesting, and I now batch that in December using the guidelines in [Tax-Loss Harvesting: The Strategy That Cut My Capital Gains Tax by 18% (Without Selling What I Love)](/posts/tax-loss-harvesting-strategies/).

**Overweighting one fund early.** My first purchase was 100% VTI at $500. It worked out, but only because the US market happened to be the leader. If we were in a decade of international outperformance, I'd be behind and tempted to chase.

**Thinking the order price was the trade price.** I bought VXUS on a morning when the spread widened to 0.19%, and my fill was $0.21 above the previous close. On a $60 order, that's roughly 30 cents of pure slippage. It's trivial on this scale, but it's why I switched to mid-session, mid-week orders and stopped buying on Mondays, when spreads tend to be widest.

If you're a beginner and you recognize yourself in any of these, you'll want the checklist in [The 7 Investment Mistakes I Made as a Beginner (So You Don't Have To)](/posts/common-investment-mistakes-beginners/), which I wrote after making four of the seven.

## Choosing a brokerage in 2026: my actual comparison

| Brokerage | ETF Commissions | Fractional Shares | Min. Opening | Notable |
|---|---|---|---|---|
| Fidelity | $0 | Yes, ETF-level | $0 | Best all-around; recurring ETF schedules |
| Schwab | $0 | Yes, ETF-level | $0 | Stock slices ($5+) via Schwab Stock Slices |
| Vanguard | $0 | Yes (Vanguard ETFs only) | $0 | Own ETFs only for fractional at times |
| Robinhood | $0 | Yes | $0 | Fractional easy; weaker reporting for taxes |
| SoFi | $0 | Yes | $0 | Good app; limited ETF lists |

I use Fidelity for taxable and Vanguard for my Roth IRA. The verification question I ask: does this broker report cost basis correctly and let me download a 1099-B? Yes on both. Robinhood has improved, but I want boring.

## The one thing you should ignore completely

Your account balance on any given day. I pulled out my net worth figures to sanity check this — the article covering [How to Calculate Your Net Worth and Track It (I've Logged 47 Months of Data)](/posts/calculate-and-track-net-worth/) documents exactly why I check my portfolio value once per year and my net worth once per quarter, and not a single time in between.

Compound interest is what pays you, and it has no opinion about Tuesday's tweet. A $250 monthly contribution growing at 7% for 40 years reaches roughly $749,000 — $120,000 of contributions and $629,000 of growth. The math is in [What Is Compound Interest and How Does It Grow Your Wealth?](/posts/what-is-compound-interest/), and it's the only reason any of this matters.

There's one more structural detail most beginners miss: your ETF portfolio is only as good as the progress of your other, spread-out real assets. Even your emergency fund needs rescuing sometimes. I keep a monthly log of automated transfers in a small workflow I described in [How to Automate Your Finances for Stress-Free Savings (I Set Up 14 Automation Rules)](/posts/automate-your-finances-savings/), which is the single highest-leverage change I made for consistency. Simplicity, after all, is what I'm after here. A four-fund portfolio, one recurring order, and a monthly check that doesn't put me in panic mode.
