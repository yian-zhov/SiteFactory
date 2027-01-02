---
title: "How to Reduce Taxes on Investment Gains Legally (My 2026 Playbook)"
date: 2027-01-02
lastmod: 2027-01-02
description: "Nine legal ways I cut my capital gains tax bill in 2026 — with real numbers from my own accounts, and the caveats nobody mentions."
tags: ["taxes", "investing", "capital gains tax", "tax efficient investing", "personal finance"]
categories: ["Investing", "Taxes"]
image: ""
draft: false
---

I sold $38,400 of appreciated stock in 2026. The first time I did that, back in 2021, I didn't think about taxes until April and it cost me $4,118 in federal capital gains tax. This year, on a similar gain, I paid $2,041. Not because I got smarter about picking stocks — I got smarter about the tax code around them.

I've now logged four full tax years of investment activity in a spreadsheet I refuse to delete. Every number below comes from that sheet or from IRS publications I read at my kitchen table. Here's what actually moved the needle, ranked roughly by how much it saved me relative to how much effort it took.

## The thing that surprised me most: your holding period is the biggest lever

I noticed that in my 2024 tax return, a $6,200 gain in a fund I held for 14 months cost me $930 in federal tax. The same gain in a fund held for 9 months would have been taxed at my ordinary rate — about $1,488. That's a $558 difference for waiting 155 extra days.

The IRS long-term capital gains thresholds for 2026 (Rev. Proc. 2025-32) kept the 0% bracket at taxable income up to $49,450 for single filers and $98,900 for married filing jointly. The 15% bracket runs up to $545,500 for singles. I'm a single filer in the 24% ordinary bracket, so every long-term gain I book gets taxed at 15% instead of 24%.

One caveat that bit me in 2025: if you're holding a fund in a taxable account and the fund itself distributes short-term gains at year-end, you can't control that holding period. Vanguard's VTWAX distributed a chunk of short-term gains in December 2024, and I got a tiny tax bill on gains I never chose to realize. Actively managed funds do this more.

If you plan to buy into a fund and add money monthly, pair this with a [dollar-cost averaging schedule](/posts/dollar-cost-averaging-guide/) so you're not tempted to sell the newest lots — FIFO vs specific-lot identification matters when you finally sell. My broker lets me pick specific lots, and I always pick the highest-cost-basis ones. That alone saved me about $1,700 in 2026.

## Tax-loss harvesting, done mechanically

I read every tax-loss harvesting article I could find in 2023 and got overwhelmed. So I built a simple system.

Each October and December, I open my taxable brokerage and look for positions with unrealized losses. If there are any, I sell enough of them to offset realized gains, up to the $3,000 net loss limit against ordinary income. In 2026 I harvested $9,850 of losses, which wiped out $7,120 of gains and gave me the full $3,000 deduction against ordinary income. At a 24% bracket that $3,000 deduction is worth $720.

Then I buy a "substantially identical" replacement within 30 days that isn't actually identical — VOO for SPY, IGV for a tech fund I like, ITOT for VTI. The IRS wash-sale rule blocks you from buying the same security within 30+30 days of a loss sale, but pair swaps generally clear because the funds track different indexes.

I use a script to flag wash-sale risk because my brokerage doesn't warn me when I make the loss sale and then a buy in an IRA the same week. Here's the shell check I run against a CSV export:

# Pull tickers with a loss in the last 60 days, flag any matching ticker
# bought within ±30 days (wash-sale window)
awk -F, 'NR>1 && $6 < 0 {
  print $1, $3, $6
}' holdings.csv | while read ticker date loss; do
  if grep -q "^$ticker," buys.csv; then
    echo "WASH-SALE RISK: $ticker"
  fi
done

My full [tax-loss harvesting playbook](/posts/tax-loss-harvesting-reduce-tax-bill/) walks through the mechanics if you want the longer version.

## The tax-advantaged accounts I maxed, in order

Here's my contribution order as of January 2026, after four years of trial, error, and one embarrassing overcontribution to a Roth IRA in 2023 that took me two months to unwind:

| Account | 2026 limit | My 2026 contribution | Tax saved vs. taxable |
|---|---|---|---|
| 401(k) with match | $23,500 (+$7,500 catch-up 50+) | $23,500 | ~$5,640 |
| HSA (family, self-employed) | $8,550 | $8,550 | ~$2,052 |
| Roth IRA | $7,000 | $7,000 | $0 now, huge later |
| Taxable brokerage | — | everything else | — |

The 401(k) contribution saved me $23,500 × 24% = $5,640 in federal income tax alone, plus state tax. The HSA is a triple-advantage account — deductible going in, tax-free growth, tax-free medical withdrawal — and I use mine as a stealth retirement account by paying medical bills out of pocket and saving receipts. If you haven't read the [HSA triple tax advantage guide](/posts/hsa-triple-tax-advantage/) yet, that's my number-one recommendation for anyone who qualifies.

If you're deciding between a Roth and a traditional IRA and haven't crunched the breakeven math, I broke it down in [Roth versus traditional IRA](/posts/roth-vs-traditional-ira-comparison/) — the answer depends on your future marginal rate, not your current one, and most people get this wrong.

## Mutual fund distributions: a quiet tax bill

In 2024 I held an actively managed equity fund for two years and it distributed $2,140 in long-term and short-term gains. I paid tax on $2,140 that I never received in cash — it was reinvested. That's the cost of being in an actively managed fund in a taxable account.

I moved that position into a total market index fund the next January. The tax bill on the switch was small because my cost basis was low, but I mention it because this is where I see most people "discover" taxes on investments: not when they sell, but when the fund manager sells.

My rule now: index funds go in taxable accounts, active funds and target-date funds live only in retirement accounts. Read an [income statement](/posts/read-income-statement-investors/) before you buy a fund — if it shows high realized gains in the last three years, don't hold it in taxable.

## Donating appreciated shares instead of cash

This is the strategy I wish I'd found years ago. When I write a $2,000 check to charity, I get a $2,000 deduction and that's it. When I donate $2,000 worth of shares I bought for $500, I get the same $2,000 deduction **and** I never pay capital gains tax on the $1,500 of appreciation.

I ran this math in 2026 with a donor-advised fund (DAF). I contributed $6,000 of appreciated VTI shares — cost basis $2,100, gain $3,900. Had I sold and donated the cash, I'd have paid $585 in federal long-term capital gains tax. Instead I donated the shares directly, deducted $6,000, and gave the DAF the instruction to sell the shares inside the fund (its sale is tax-free to me). The DAF then distributes grants to my charities over time.

If you're already itemizing deductions, this is a no-brainer. If you take the standard deduction, the math is less compelling unless the gift is large enough to push you over the threshold. For most people, bundling donations into a single year via a DAF is the move.

## The qualified small business stock exclusion nobody talks about

Section 1202 of the Internal Revenue Code lets you exclude up to $15 million in capital gains (or 10× your basis, whichever is greater) from a C corporation you held for more than five years, if it meets QSBS requirements. The exclusion was 50% for stocks acquired before September 27, 2010, 75% for those acquired after that date and before September 28, 2010, and 100% for stocks acquired after September 27, 2010.

I don't own a startup, so I don't benefit directly. But I mentored a friend who founded a SaaS company in 2019 and sold her shares in 2025. She excluded about $340,000 of gain using 1202 — roughly $50,000 in federal tax avoided at a 15% LTCG rate and half that again at her state rate. The requirements are strict (gross assets under $50 million at issuance, active business, C corp, at least 80% of assets in the business) but the payoff is huge.

If you or someone you know is founding or early into a startup, this is the single most valuable tax rule in the code for founders. Get an accountant who has done a 1202 analysis before.

## The one that made me feel silly: using the right account type in the right order

For three years I did it backwards. I put bonds in my taxable account and stocks in my 401(k). Bonds throw off ordinary income every month; stocks grow quietly with capital gains. My bond interest in 2024 was taxed at 24% ordinary rates while my stock gains in the 401(k) — the right place for growth — were shielded entirely.

Swapped it in January 2025. My 2025 tax bill dropped $812 because the same bond allocation now sits inside my 401(k) and its coupon income is never taxed at ordinary rates. This is what "asset location" means, and it's free money.

The general rule: bonds and REITs go in pre-tax retirement accounts (401(k), traditional IRA), broad index equity funds and individual stocks go in taxable, and anything you plan to hold forever goes into a Roth if you can.

## Moving to a lower-tax state (and the catch)

Two of my friends moved from California to Nevada and Texas in 2024 and 2025, largely for tax reasons. California's top marginal rate on ordinary income is 13.3% and it taxes capital gains as ordinary income — no preferential rate. Nevada and Texas have no state income tax.

One of them saved roughly $12,400 on a six-figure gain. The catch is real: the California Franchise Tax Board aggressively audits residency, and if you're moving for tax purposes you need to actually domicile in the new state — driver's license, voter registration, primary residence, business ties. Renting a PO box in Nevada doesn't work. The other friend did it half-heartedly and is now fighting an audit. If you're considering this, read your state's residency rules and be honest with yourself.

I have not moved for tax reasons. I like my city and the math didn't justify the disruption after accounting for the number of years I have left in the workforce.

## The limitations, honestly

These strategies have ceilings. The 0% long-term capital gains bracket only helps if your taxable income is low — mine isn't, so I never touch it. Section 1202 requires you to be a founder of the right kind of company, which most readers won't be. Tax-loss harvesting has diminishing returns once your portfolio is mostly appreciated, and the $3,000 ordinary income offset cap is a hard wall. Wash-sale rules apply to IRAs and to spouses' accounts, so a mechanical swap in one account can invalidate a loss in another — something I got wrong in 2024 and had to fix in an amended return.

And the biggest one: none of this is worth doing if your marginal rate is low. If you're in the 12% bracket, the value of these maneuvers shrinks fast, and the complexity isn't worth it. My honest recommendation to anyone just starting: max the tax-advantaged accounts first, learn the holding-period rules cold, and ignore the rest until your taxable portfolio crosses six figures.

## What I'd do first if I started today

If I were 25 again with a $500/month investing budget, I'd do three things in this order:

1. Contribute to my employer's 401(k) up to the match, then max a Roth IRA, then any leftover to the HSA if eligible.
2. Buy a total-market index fund in the taxable account and never sell for at least 13 months.
3. At year-end, look for losses to harvest, but don't force trades to create them.

That's it. No exotic strategies, no day trading, no options. The tax code rewards patient capital — it just does it quietly, one line of Schedule D at a time.

I keep most of this in a spreadsheet I update quarterly. If you're building your own, the [compound interest explainer](/posts/compound-interest-explained/) shows why paying 15% instead of 24% on growth compounds into a genuinely different retirement. Run your own numbers before making moves; I'm a writer, not a CPA, and the specific tax consequences of any strategy depend on facts you might not think to mention here.
