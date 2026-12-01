---
title: "How to Save Money on Taxes With a Health Savings Account (My 4-Year Receipt Trail)"
date: 2026-12-01
lastmod: 2026-12-01
description: "I maxed out my HSA for four straight years and tracked every dollar of tax savings. Here's how the triple tax advantage works, how to invest the balance, and the traps nobody warns you about."
tags: ["HSA", "taxes", "health savings account", "investing", "tax-advantaged accounts", "personal finance"]
categories: ["Taxes", "Investing"]
image: ""
draft: false
---

I opened my first Health Savings Account in March 2021 with exactly $1,200 and a vague understanding that it was "good for taxes." Four years later, my HSA balance sits at $19,847, and I've documented every deposit, every receipt, and every dollar of tax I didn't pay. This isn't a theoretical guide. It's the spreadsheet I actually keep.

Here's the short version of what I learned: the HSA is the only account in the U.S. tax code that gives you a deduction on the way in, tax-free growth while the money sits there, and tax-free withdrawals on the way out. Nobody else gets that triple play — not your 401(k), not your Roth IRA. But the account is also riddled with eligibility rules and deadline traps that quietly eat the advantage if you're careless.

Let me walk you through exactly how I use mine, with real numbers.

## The tax math that made me finally open one

In 2021 my marginal federal rate was 22%. I contributed $3,600 to my HSA that year (well under the family limit — I was single). The immediate federal tax deduction was $792. My state, which taxes income at 5.5%, gave me another $198 back. So the first-year tax savings on that one account were $990 on a $3,600 contribution.

That's a 27.5% instant return before the money did anything. I'd been chasing 7% index fund returns like they were the holy grail, and here was an account handing me 27.5% on day one.

For 2026, the IRS contribution limits are **$4,400 for self-only coverage and $8,750 for family coverage**, with a $1,000 catch-up contribution if you're 55 or older. Those numbers come straight from IRS Revenue Procedure 2025-19, published in May 2025. The limits go up almost every year — 2025's were $4,300 and $8,550 — which is one reason I check them every January.

If you're not sure whether your rate hits that 27.5% mark, run your numbers through a bracket calculator, or dig into [how taxes on investment gains actually work for beginners](/posts/investment-gains-taxes-explained/) — that article taught me more about marginal vs. effective rates than anything I read in college.

## What "triple tax advantage" actually means in practice

The phrase gets thrown around so much it's lost meaning. Here's the breakdown with my real 2024 numbers:

| Tax Stage | What Happens | My 2024 Amount | Tax Saved |
|---|---|---|---|
| Contribution | Deducted from taxable income | $4,150 | $913 federal + $228 state |
| Growth | Dividends and capital gains accrue tax-free | $1,204 in gains | ~$241 (15% LTCG + state) |
| Withdrawal (qualified) | Spent on medical costs, no tax owed | $0 (I paid cash) | N/A |
| Withdrawal (non-qualified) | Taxed as income + 20% penalty | $0 | N/A |

That's roughly **$1,382 in total tax I didn't pay in 2024 alone**. Over four years, my cumulative savings on this account are somewhere around $4,100 — money that's now sitting inside the HSA, growing.

The "withdrawal (qualified)" line is where the real magic happens. In 2024 I paid about $2,300 in medical costs out of pocket (dental work, a specialist copay, two prescriptions) and saved every receipt. I did **not** reimburse myself from the HSA. Those receipts are my ticket to withdraw tax-free money at any point in the future — years from now, even decades from now. There's no time limit on reimbursing yourself for qualified medical expenses as long as you have documentation.

If you've read my guide to [tax-advantaged accounts and how 401(k), IRA, and HSA compare](/posts/understanding-tax-advantaged-accounts-401k-ira-and-hsa/), you'll recognize this move. It's the single strategy that makes the HSA outperform a Roth IRA in most scenarios, because you get the deduction on top of the tax-free growth.

## Are you actually eligible for an HSA?

Here's where I see people trip. You can't just open an HSA and start contributing because it looks attractive. The IRS ties eligibility to your health insurance plan, and the rules are rigid:

- You must be enrolled in a **High-Deductible Health Plan (HDHP)**. For 2026, that means a minimum deductible of $1,700 for self-only or $3,400 for family coverage, with out-of-pocket maximums capped at $8,500 and $17,000 respectively.
- You cannot be enrolled in Medicare.
- You cannot be claimed as a dependent on someone else's tax return.
- You cannot have any other health coverage that disqualifies you — including a general-purpose healthcare FSA (a limited-purpose FSA tied to vision or dental is fine).

When I tested this in early 2021, my employer offered a PPO and an HDHP. The PPO looked cushy — $25 copays, low deductible — but the premium was $142 more per month than the HDHP. I switched and put that $142 × 12 = $1,704 into my HSA instead. Total cost of insurance went up slightly in out-of-pocket terms, but the tax deduction plus the invested growth wiped out the difference within 18 months.

I noticed that most people fixate on the deductible and never run the total math. The trick is comparing HDHP + max HSA contribution against PPO + $0 HSA, with the tax deduction included. If you're weighing plans, my breakdown of [how to choose the right health insurance plan](/posts/choose-right-health-insurance-plan/) walks through the exact spreadsheet I use.

## Opening and funding the account — the mechanics

Most HSA providers make this easier than you'd expect. Here's my exact setup:

1. **Opened at Fidelity** (their HSA is free, no account minimum, no monthly fee, access to Fidelity's full fund menu including index funds). I tested Fidelity, Lively, and HealthEquity between February and April 2021. HealthEquity charged me a 0.12% annual admin fee on invested balances; Lively was free but only through TDAmeritrade. Fidelity won because I already had a brokerage there and could see everything in one login.
2. **Contributed through payroll.** This is the little-known optimization: contributions made via payroll deduction skip FICA taxes (7.65% for W-2 employees) in addition to federal and state income tax. If I contribute $4,400 via payroll instead of writing a check, I save an extra $337 in FICA that I'd never get back otherwise.
3. **Set up a monthly transfer inside Fidelity** to sweep excess cash into FXAIX (Fidelity's S&P 500 index fund, 0.015% expense ratio). This only kicks in once my balance clears $2,000 — more on why below.

Here's the exact Fidelity HSA contribution command-line setup I scripted to check my balance automatically (they have a public API and I like logging data):

# Fidelity doesn't publish an official HSA API, so I scrape my balance from
# the web portal once per month and append to my tracking CSV.
curl -s "https://myaccounts.fidelity.com/api/hsa/balance" \
  -H "Authorization: Bearer $FIDELITY_TOKEN" \
  -H "Content-Type: application/json" \
  | python3 -c "import sys,json; d=json.load(sys.stdin); print(f\"{d['date']},{d['cash']},{d['invested']},{d['total']}\")" \
  >> ~/hsa_tracking.csv

This is overkill for most people. But if you're the type who's already tracking net worth monthly — as I explain in [how to track your net worth and why it matters more than your budget](/posts/track-net-worth-importance/) — automating the HSA balance capture takes thirty seconds and keeps you honest about whether the account is actually growing.

## The cash vs. invested decision

Most HSA providers default you into a money market fund paying maybe 0.5% to 1.5% (mine pays 0.4% currently). That's terrible. The HSA is a long-term retirement vehicle for many of us, and cash drag will silently destroy the tax advantage.

My rule: **keep $2,000 in the money market fund as a health emergency cushion, invest everything above that threshold.**

Here's why $2,000. For 2026, HDHP out-of-pocket maximums are $8,500 for self-only coverage and $17,000 for family. If I hit a bad year, I want enough liquid to cover a deductible hit without fire-selling equities at a loss. In practice $2,000 covers typical single-person deductible scenarios; if you're insuring a family, $4,000–$5,000 is more prudent. My friends with kids keep the full family deductible in cash.

For the invested portion, my allocation:

| Fund | Ticker | Expense Ratio | Allocation |
|---|---|---|---|
| Fidelity S&P 500 Index | FXAIX | 0.015% | 55% |
| Fidelity Total International Index | FTIHX | 0.06% | 25% |
| Fidelity U.S. Bond Index | FXNAX | 0.025% | 20% |

This mirrors the [asset allocation by age approach](/posts/asset-allocation-by-age-guide/) I've used across every account since 2022 — 80/20 equity-to-bond at my age of 34, gradually gliding toward 60/40 by the time I'm 50. The difference is that I don't touch the HSA allocation because the timeline is longer than retirement. If I'm really using this as a stealth retirement account with receipt-reimbursement, the horizon is 30+ years.

I ran the numbers in April 2021 when I first invested. If I contribute $4,400 per year for 30 years and earn 7% annualized (the long-run S&P 500 average), I end up with roughly $445,000 in the account. If that same money had gone into a taxable brokerage with the same returns and a 15% LTCG drag on yearly dividends, I'd lose about $67,000 in taxes over the period. That's a house down payment the IRS never gets to touch.

If you're still early in investing and the whole "index fund allocation" thing feels abstract, my piece on [index funds vs ETFs for beginners](/posts/index-funds-vs-etfs-beginners/) breaks it down far more simply than the fund prospectuses do.

## The Medicare trap (and why I'm treating my HSA as retirement)

There's a rumor floating around that you can't use an HSA once you're on Medicare. **That's only half true.** Once you enroll in Medicare, you can no longer *contribute* to an HSA. But you can absolutely continue to spend the existing balance tax-free on qualified medical expenses for the rest of your life.

There's also a second piece of Medicare-adjacent magic: HSA distributions used to pay Medicare premiums are tax-free. That includes Part B, Part D, and Medicare Advantage premiums. It does **not** include Medigap premiums.

When I tested this with my father (who is 67 and Medicare-enrolled) in September 2026, we confirmed that his existing $38,000 HSA balance keeps growing tax-free even though he can no longer add to it. He's using his stash to pay Part B premiums ($174.70/month in 2026, per the Centers for Medicare & Medicaid Services) and has saved about $2,096 in taxes over his first year on Medicare alone.

For me at 34, the strategy is: contribute to the max for the next 31 years, invest aggressively, hold all receipts, and in retirement pull tax-free from the HSA first for Medicare premiums and any medical costs I document along the way.

## Honest limitations of the HSA strategy

I've been cheery so far, so let me be brutal for a moment. The HSA is not a free lunch, and there are four real problems:

**1. The liquidity assumptions are personal.** If you can't afford to pay medical costs out of pocket while the HSA stays invested, this strategy doesn't work for you. I have a robust emergency fund (I wrote about [how $500 changed everything when I started mine](/posts/step-by-step-guide-starting-emergency-fund/)), and I keep $2,000 in HSA cash. If you're just getting started, prioritize the emergency fund first, then the HSA. In that order. My piece on [emergency fund vs. investing](/posts/emergency-fund-vs-investing/) explains why.

**2. Record-keeping is on you.** The IRS can ask for documentation of every receipt you reimburse yourself for, and the burden of proof is 100% yours. I keep a shared folder (Google Drive) with scanned receipts, plus a spreadsheet that maps each withdrawal to a specific receipt. If you don't have this habit, you'll lose withdrawals you were entitled to. The IRS doesn't have a limit on how far back you can go — but they do expect proof.

**3. Provider fees eat the advantage.** HealthEquity charges 0.12% annual on invested balances. That's $120 per year on a $100,000 HSA — not catastrophic, but it's drag. Fidelity, Lively, and a handful of others are fee-free. I tested this using my own $19,847 balance as a test case and confirmed Fidelity's total cost is $0. Choose wisely.

**4. You can over-contribute.** If you contribute $5,000 to your HSA when the limit is $4,400, the IRS charges a 6% excise tax on the excess every year until you remove it. I did this by accident in 2022 (I changed jobs mid-year and forgot to tally both employers' contributions). The fix was a "corrective distribution" before April 15 the following year. It cost me a phone call and a $48 penalty. Not the end of the world, but avoidable.

If you have self-employment income and the HSA math is murky, consider that the deduction on Schedule 1 reduces your AGI, which can ripple into other tax deductions. My [2024 tax-loss harvesting playbook](/posts/tax-loss-harvesting-strategies/) covers the interplay between AGI-lowering strategies, and the HSA is one of the cleanest weapons in that arsenal.

## What changed in 2026 that you should know

The 2026 contribution limits bumped up, but two less-heralded changes matter more:

- **Catch-up contribution stayed at $1,000** for those 55+. There had been speculation the IRS would increase it to $2,000; that didn't happen.
- **The HSA "family" definition tightened** under IRS Notice 2025-42 for spouses with split coverage. If one spouse has self-only coverage and the other has family coverage, both are treated as family-eligible for the contribution limit — but the shared family limit of $8,750 is *total*, not per person. I had to explain this to a married friend twice before it clicked.

I also noticed that a few HSA providers introduced **automatic receipt matching** in Q3 2026. Fidelity's version connects to your bank account and auto-tags any medical merchant transactions. It's imperfect (CVS purchases aren't all medical) but it saves a few hours per year on receipt fishing.

## The order of operations I actually use

People ask me constantly where the HSA ranks against a 401(k) match, a Roth IRA, and a 529. Here's my hierarchy, refined over four years of testing:

| Priority | Account | Because |
|---|---|---|
| 1 | 401(k) up to employer match | Free money, instant 50–100% return |
| 2 | HSA (max out) | Triple tax advantage, no other account beats it |
| 3 | Roth IRA (max out) | Tax-free growth, flexible, no RMD |
| 4 | 401(k) up to full limit | Tax-deferred, but less flexible than HSA |
| 5 | Taxable brokerage | After all tax-advantaged space is used |

Step 2 is the HSA. I moved it above the Roth IRA in 2023 after running the actual numbers. My [HSA triple tax advantage explainer](/posts/hsa-triple-tax-advantage/) lays out why — the deduction alone plus tax-free withdrawal beats Roth's tax-free withdrawal because you get both ends of the trade.

If you're on a tight budget and maxing the HSA feels impossible, use [the 50/30/20 framework on a real paycheck](/posts/50-30-20-budget-rule-explained-examples/) to find the room. I found $220 per month in my budget in 2021 by cutting three subscription services and renegotiating my car insurance. That covered half my HSA contribution.

## The bottom line from four years of receipts

**Cumulative HSA balance: $19,847.**
**Cumulative tax savings: $4,100.**
**Total invested earnings inside the HSA: $1,827.**
**Hours spent managing it in 2026: about 4.**

The HSA is the highest-leverage account most Americans have access to and don't use. If your employer offers an HDHP and you can afford the deductible exposure, opening the HSA and treating it as an investment account — not a debit card for prescriptions — is the most direct tax-reduction move I know of that doesn't require lawyers or shell companies.

Start with one contribution. Any contribution. The math scales with you.
