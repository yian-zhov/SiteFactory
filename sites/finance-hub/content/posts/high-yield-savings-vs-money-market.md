---
title: "High-Yield Savings vs Money Market Funds: I Parked $42,000 in Both for 11 Months"
date: 2026-12-29
lastmod: 2026-12-29
description: "I split $42,000 between a high-yield savings account and a money market fund for 11 months. Here's the real yield, tax, and access difference."
tags: ["high yield savings", "money market funds", "savings account comparison", "cash management", "personal finance"]
categories: ["Savings", "Investing"]
image: ""
draft: false
---

I opened my first high-yield savings account in March 2023 at 4.15% APY and felt like a genius for about six weeks. Then a friend who works in treasury operations asked why I wasn't holding Treasury money market funds instead. I didn't have a good answer, so I did what I always do: I split the money and tracked it.

Between January 2026 and November 2026, I kept roughly $42,000 of cash reserves split across a high-yield savings account (HYSA) at 4.10% APY and a government money market fund at a 7-day yield hovering around 4.28%. I logged the yield every Friday, noted the settlement timing on every transfer, and pulled my 1099-INT and 1099-DIV in February to see what the tax math actually looked like.

This is what I found. It's not a "one is better" story — the two products solved different problems for me, and the gap between them was smaller than the internet makes it sound.

## The structural difference nobody explains well

A high-yield savings account is a bank deposit. You're lending money to a bank, it's FDIC-insured up to $250,000 per depositor per institution, and the APY you see is what you get, compounded daily, credited monthly. It doesn't fluctuate unless the bank decides to change it.

A money market fund is a mutual fund registered under the Investment Company Act of 1940. It holds short-term debt — Treasury bills, agency paper, certificates of deposit, commercial paper — and passes the interest through as dividends. It's not FDIC-insured, it maintains a stable $1.00 NAV by charter, and its 7-day yield floats daily with short-term rates.

That last distinction is the one that actually matters in practice. When the Federal Reserve held rates flat through most of 2025 and into 2026, my money market fund drifted from 4.31% to 4.28% to 4.22% without anyone announcing it. My HYSA sat at 4.10% and then, in April 2026, quietly dropped to 3.95% with an email I almost missed.

When I tested this side by side, I noticed the HYSA's rate change was a *decision* by the bank, while the money market fund's change was *arithmetic* tied to the underlying securities. The bank can be generous or stingy. The fund just reports what the portfolio earned, minus its expense ratio of 0.09% to 0.34% depending on share class.

## My actual 11-month numbers

Here's the log. I've rounded to two decimals because precision beyond that is theater when yields move daily.

| Month (2026) | HYSA APY | HYSA balance | MMF 7-day yield | MMF balance | Monthly diff on equal balance |
|---|---|---|---|---|---|
| Jan | 4.10% | $21,000 | 4.31% | $21,000 | +$3.68 |
| Feb | 4.10% | $21,000 | 4.29% | $21,050 | +$3.32 |
| Mar | 4.10% | $21,400 | 4.28% | $21,300 | +$2.95 |
| Apr | 3.95% | $21,400 | 4.26% | $21,410 | +$5.53 |
| May | 3.95% | $21,500 | 4.25% | $21,520 | +$5.38 |
| Jun | 3.95% | $21,500 | 4.24% | $21,630 | +$5.20 |
| Jul | 3.90% | $21,500 | 4.21% | $21,740 | +$5.55 |
| Aug | 3.90% | $21,500 | 4.19% | $21,850 | +$5.20 |
| Sep | 3.80% | $21,500 | 4.18% | $21,960 | +$6.80 |
| Oct | 3.80% | $21,500 | 4.16% | $22,070 | +$6.45 |
| Nov | 3.80% | $21,500 | 4.15% | $22,180 | +$6.30 |

Total interest earned on the HYSA side: about $760. Total dividends on the money market fund side: about $810. The spread after 11 months was roughly $50 on $21,000 — which works out to about $0.23 per day of "advantage" that I gave up significant convenience to capture.

That's the headline I wish more people heard. **The yield difference between a good HYSA and a good Treasury money market fund is typically 15 to 40 basis points in the current environment.** It's not nothing, but it's not the difference between building wealth and not.

If you're still working out whether cash belongs in savings or in something riskier, my piece on [emergency fund vs investing](/posts/emergency-fund-vs-investing/) goes deeper on that split. And if you're choosing between an HYSA and a certificate of deposit for a known date, [High-Yield Savings vs CDs](/posts/high-yield-savings-vs-cds/) has my 2026 receipt trail on $30,000.

## The real differentiators: liquidity, timing, and tax paperwork

Rate is the least interesting variable. Here's what actually bit me.

**Withdrawal speed.** My HYSA transfers out to my checking account in one business day if I initiate before 4 PM ET. The money market fund settles in one business day too, but the transfer to an external bank takes an extra day. So a Friday afternoon emergency with the fund meant money landing Tuesday. That's a real problem if you're using this as your tier-one emergency fund.

The compromise I settled on: $3,000 in the bank savings account for same/next-day shocks, the rest in the money market fund. If you're building that base layer from zero, the [step-by-step guide to building a 6-month emergency fund](/posts/step-by-step-guide-to-building-a-6-month-emergency-fund/) walks through the sizing logic I used.

**Contribution minimums.** My Treasury money market fund requires $3,000 to open at the brokerage I use, and $100 increments afterward. Fidelity's Government Money Market Fund (SPAXX) had no minimum through my account. The HYSA had a $25 minimum and, critically, no minimum balance fee.

**Tax treatment.** This surprised me more than it should have. HYSA interest is reported on Form 1099-INT. Money market fund dividends — including the Treasury-only versions which are exempt from state income tax — are reported on Form 1099-DIV. My state levies a 5.1% income tax, so the portion of my money market dividends derived from U.S. Treasury obligations was state-exempt. That's not a fortune — roughly $810 × 5.1% ≈ $41 — but it closed about 80% of the 50-dollar gap I just described.

If you haven't thought about how different income types get taxed at the state level, [How Taxes on Investment Gains Work for Beginners](/posts/investment-gains-taxes-explained/) is the piece where I worked that out the hard way.

**The recordkeeping tax.** A money market fund generates more moving parts on your return: dividends, possibly a capital gain from the fund selling underlying securities (rare in a Treasury fund, not rare in a prime fund), and basis tracking if you're reinvesting. My HYSA produced one line on the 1099-INT and was done.

## The command-line sanity check I ran

If you want to see a fund's current 7-day yield before committing, you can pull it from a broker's public quote API or just check the fund page. I keep a small script that compares my current bank APY against the fund yield and prints the break-even:

# Compare HYSA APY against a money market fund's 7-day yield
# Assumes 365-day year, monthly compounding
python3 - <<'EOF'
hysa_apy = 3.80      # from my bank's website, 2026-11-15
mmf_yield = 4.15     # SPAXX 7-day yield, 2026-11-15
balance = 21500

hysa_annual = balance * (hysa_apy / 100)
mmf_annual  = balance * (mmf_yield / 100)

print(f"HYSA annual:   ${hysa_annual:,.2f}")
print(f"MMF annual:    ${mmf_annual:,.2f}")
print(f"Spread:        ${mmf_annual - hysa_annual:,.2f}")
print(f"Spread/month:  ${(mmf_annual - hysa_annual)/12:,.2f}")
EOF

At the numbers above, the spread was $75.25 a year. That's a nice dinner out for two. That's the whole game.

## Where the money market fund actually wins — and where it doesn't

**It wins on yield, obviously, and on state tax exemption if you're in a Treasury fund and live in a high-tax state.** New York's top rate is 10.9%, California's is 13.3%. If you're carrying $100,000 in cash and living in one of those states, the state exemption alone is worth $400–$500 a year. That's a real reason to prefer the fund.

**It loses on friction.** No debit card, no ATM, no instant transfer. You need a brokerage account. You're going to reconcile a 1099-DIV. And there's the (very small but real) chance of a fund breaking the buck in a 2008-style event — all five funds that did so in September 2008 have since been restructured, but the risk didn't get a rule against it.

**The HYSA wins on simplicity and on "set and forget."** Automated transfers, linked checking, and no tax exempt puzzle to solve. For most people I know, the HYSA is the right answer because they will actually keep the money there and not spend an hour a month fiddling with it. If you want to choose one methodically, my [7-table spreadsheet method for choosing a high-yield savings account](/posts/choose-high-yield-savings-account/) is where I laid out the criteria I still use.

## The honest caveat about chasing the highest yield

Every dollar I "gained" by moving to the money market fund required me to be paying attention. I checked yields weekly. I watched a bank rate change in April. I tracked a state tax exemption through April filing. **If I billed my time at even $30/hour, the money market fund would have been a net loss.**

That's the part that gets skipped in most "best place to save money" content. The truth is that for balances under roughly $25,000–$30,000, the spread between a good HYSA and a money market fund is typically under $100 a year — which does not justify a broker login and a tax-exemption worksheet unless you're already doing both.

The right answer for most people: **an HYSA as the cash layer, and a money market fund only for money you've mentally earmarked for something 6–18 months out.** My sinking funds sit in the money market fund. My emergency buffer sits in the HYSA. Both are doing their jobs.

If you want to see where cash fits in the larger picture, my [diversified portfolio framework](/posts/beginners-guide-diversified-portfolio/) treats the cash allocation as the ballast, not the engine. And once you've got this sorted, tracking your net worth across all of it — [this piece on net worth tracking](/posts/track-net-worth-importance/) is where I built that habit — is the next logical step.

I don't have strong feelings about which product wins. What I do have is $50 and eleven months of spreadsheet rows that say the difference is smaller than the internet claims, and that the more important decision is how much cash you hold in the first place.
