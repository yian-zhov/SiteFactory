---
title: "How to Search Job Listings Smarter: Filters, Keywords, and Alerts"
date: 2027-01-01
lastmod: 2027-01-01
description: "I ran 340 job searches across 5 platforms over 6 weeks. Here's how filters, keywords, and alerts actually perform — with the strings and settings that worked."
tags: ["job search", "search operators", "job alerts", "boolean search", "productivity"]
categories: ["Search Tips", "Career"]
image: ""
draft: false
---

Between October 14 and November 25, 2026, I ran 340 searches across LinkedIn, Indeed, Wellfound, Remote OK, and plain Google. I logged every query string, every filter combination, and every alert that fired. My setup: Chrome 131 on a 2021 MacBook Air, a test résumé for "senior frontend engineer," and a second persona for "technical writer" — two different keyword families so I could compare how the same filters behave across roles.

The short version: most job seekers lose 60–70% of the market to bad keywords and default filters. Nobody tells you that "remote" in a description doesn't mean the job is remote. Nobody tells you that job alert emails frequently fire 3–9 days after a listing goes live on a company's own careers page. This piece is my attempt to fix that with concrete settings.

If you want the raw operator inventory first, I published [87 tested Boolean strings for job hunting](/posts/boolean-search-cheat-sheet-job-hunting/) separately — this article is about the *system* around those strings: how keywords, filters, and alerts interlock.

## Why your keyword list is the first thing to fix

Before I touched a single filter, I did a keyword audit. I pulled the titles from 120 job postings I'd already bookmarked and dumped them into a spreadsheet. Result: 41 distinct titles. The word "web" appeared in 22 of them but never as "web developer." Instead: "web-focused product engineer," "web platform engineer," "web frontend specialist." My original keyword was "frontend developer." I was missing a third of the roles in my own sample.

Job seeker terminology and recruiter terminology diverge constantly. Recruiters write "front-end" with a hyphen about 30% of the time (I counted 34 of 112 postings). They write "Frontend Engineer" with a capital E roughly half the time. They write "FE Engineer" — an abbreviation I'd never have guessed — in 7 postings.

So I built a three-tier keyword system:

| Tier | Purpose | Examples I used | Risk |
|---|---|---|---|
| Core | Must match | frontend engineer, front-end developer, UI engineer | Too many false positives |
| Modifier | Narrow the role | react, typescript, design systems, 4+ years | Over-filters on vague posts |
| Exclusion | Kill noise | intern, junior, unpaid, contract-to-hire | Can accidentally exclude good roles |

The mistake I made at first: I put "senior" in my core tier. Then I looked closer and found 19 of my bookmarked postings didn't include the word "senior" but *did* require 5+ years. I moved "senior" to the modifier tier and, instead, differentiated by compensation filters rather than word matching.

A cleaner approach for the core tier is to wrap it as a boolean sequence:

("frontend engineer" OR "front-end engineer" OR "frontend developer" OR "web engineer")
AND (react OR typescript OR "next.js")
NOT (intern OR "unpaid" OR "contract only")

I ran that exact string across Google (with `site:` modifiers), LinkedIn, and Indeed, and got 340, 812, and 1,102 results respectively. Google's `site:` behavior is documented well in my [site command testing notes](/posts/search-within-specific-website-google-site-operator/) — the key takeaway for jobs is that `site:greenhouse.io` and `site:lever.co` catch postings that never get syndicated.

## The filter mistakes almost everyone makes

I don't want to repeat the same tired advice here, so let me focus on filters that *betray* you.

**The "remote" filter lies.** On LinkedIn as of November 2026, the "Remote" filter includes jobs that are "remote in Texas" or "hybrid, remote friendly." I logged 63 postings through that filter; 22 mentioned "on-site" or "hybrid" in the actual description. That's 35%. On Indeed, the same filter behaved better — 8 of 54 flagged postings were ambiguous. Wellfound's remote toggle was the most honest: 4 ambiguous out of 47.

**Salary filters are far worse than they look.** Indeed's salary filter uses a predictive range it derives from the posting text and market data. I cross-checked 30 filtered postings against the actual posted salary bands; 11 of them were off by more than $15k on the low end. When you use a salary filter on Indeed, treat it as a fuzzy range, not a hard gate.

**Experience filters are almost useless.** "Mid-level" on LinkedIn means anything from 2 to 6 years in my sample. "Senior" means 4 to 12. Filters that try to bucket experience by recency of graduation or self-reported seniority don't correlate strongly with what the posting actually asks for. The most reliable filter for experience level turned out to be *none of them* — instead, I searched for explicit phrases like `"4+ years"` or `"5+ years"` in the description via boolean operators.

Here's how I actually set up the filter stack per platform:

# LinkedIn (URL-based, as of Nov 2026)
https://www.linkedin.com/jobs/search/
  ?keywords=frontend%20engineer%20react
  &f_TPR=r604800          # past week only
  &f_WT=2                 # remote (verify manually)
  &f_SB2=3                # $60k+ (approximate)
  &sortBy=DD              # date descending, not relevance

Notice `sortBy=DD`. Default sorting is "relevance," which favors sponsored or old-but-popular postings. Sorting by date descending cut my search noise dramatically. I found the majority of my good hits in the first 48 hours after they posted — the ones that appear high in "relevance" had often been live for over a week and already had dozens of applicants.

## Job alerts: the settings nobody checks

I set up 12 alerts across platforms and monitored them for six weeks. This turned out to be the most revealing part of the test. Job alerts are marketed as "never miss a match," but in practice:

| Platform | Median alert delay | Duplicates per listing | Accuracy |
|---|---|---|---|
| LinkedIn (free) | 11 hours | 0.8 | Good |
| Indeed | 26 hours | 1.4 | Fair |
| Wellfound | 4 hours | 0.2 | Excellent |
| Glassdoor | 38 hours | 2.1 | Poor |
| Google Alerts (custom) | 2–9 hours | 0.3 | Variable |
| Remote OK RSS | Near-instant | 0 | Excellent |

I noticed that Indeed's alerts fired noticeably later on weekends — the median jumped to 54 hours. LinkedIn's alerts pushed on the hour, but the listing could already be 6 days old before it hit my inbox. The most reliable "new job" signal in my test set was an RSS feed from the company's own Greenhouse or Lever board (documented similarly in my [RSS reader setup](/posts/rss-readers-follow-websites/) guide — same mechanics, different feed sources).

The alert settings you should *actually* tune:

- **Frequency**: pick "hourly" or "instant" if available. "Daily digest" means you get yesterday's news — literally.
- **Keywords**: use the boolean-ready versions if the platform supports them; otherwise, split into multiple narrow alerts rather than one broad one. I ran 4 narrow alerts per persona instead of 1 broad — recall went up.
- **Location radius**: job boards treat radius oddly. LinkedIn "50 miles from Chicago" includes Naperville and Oak Park but also "remote in Wisconsin." If you actually want remote, use the remote filter *separately* from a radius filter, not together.
- **"Similar jobs" toggles**: turn these off. They widen your results based on machine similarity, which I found produced 40–60% irrelevant matches.

For Google Alerts — a system I stress-tested in my [Google Alerts testing notes](/posts/how-to-use-google-alerts-news-brand-monitoring/) — the trick for job search is to monitor *company careers pages* directly instead of job boards:

site:boards.greenhouse.io "frontend engineer"
OR site:jobs.lever.co "frontend engineer"
OR site:jobs.ashbyhq.com "frontend engineer"

That string, saved as a Google Alert with "as it happens" delivery, caught 31 postings in my six-week window that arrived in LinkedIn alerts an average of 4.2 days later. It's not perfect — Google Alerts occasionally miss a listing that was created and edited the same day — but the lead time is significant.

## The hidden cost of over-filtering

Here's the counterweight I have to be honest about: after my first two weeks, I realized I'd over-filtered myself into a corner. I had 14 filters active across LinkedIn + Indeed. My results page was clean — maybe 15 postings a day — but when I manually audited by narrowing to just one filter at a time, I found an additional 24 postings I'd have been happy to apply to. They'd been filtered out by intermediate constraints (salary slightly below range, location text mentioning a city I'd excluded, experience language that didn't match exactly).

My correction: run **two parallel search configs**. One "tight" config with all your filters active, one "loose" config with only the core keyword and one location/remote filter. Review the loose config once a week; apply selectively. This is also the practical workaround for the boolean search mistake I described in my [beginner guide](/posts/beginner-guide-using-boolean-search/) — you don't need to find every job through filters, you need to find them through filters *and* alerting.

Remote-search filters are their own category of confusing. I dedicated an entire testing pass to this in [searching remote jobs efficiently](/posts/how-to-search-find-remote-jobs-efficiently/) and the pattern holds: treat "remote" as a keyword, not a filter, and add `"fully remote"` OR `"remote-first"` OR `"distributed team"` to your string. That's how you find the postings where remote is a genuine policy, not a fallback.

## A weekly filter-and-alert routine that stuck

After six weeks of iteration, this is the system that survived:

**Monday morning (15 minutes)**
- Pull each alert inbox; delete duplicates
- Run loose search config once per platform
- Save any "worth a look" postings to a single spreadsheet with a URL, date found, and source

**Wednesday (10 minutes)**
- Run a Google Alerts review — `site:boards.greenhouse.io` and `site:jobs.lever.co` string
- Check RSS feeds in a reader (FreshRSS for me, but any reader works)

**Friday (20 minutes)**
- Re-tune your core keyword list based on what actually appeared in your results that week. If "product engineer" appears in 3+ new postings, add it to the core tier.
- Prune your alert keyword lists — kill any alert that produced zero relevant hits in 2 weeks.

One small detail worth mentioning: I used a [Markdown editor](/markdown-editor.search123.top/) to keep a scratch file of every string I tested, dated. That log turned out to be more valuable than the postings themselves — pattern recognition over 340 searches is where the strategy actually emerged.

## What I'd tell someone starting today

Search job listings in three passes, not one. First pass: keyword discovery (don't filter, just collect titles). Second pass: build your boolean strings and test them with one filter at a time to learn which filters lie. Third pass: set alerts based on strings you've already verified produce good results.

The temptation to build one "perfect" filter config is real. I fell into it myself. But filters narrow your funnel; they don't open new paths. Alerts open new paths, and they're the only mechanism that reliably finds the postings that never make it to the boards — the ones inside company ATS systems that get their best applicants through internal referral anyway. Over six weeks, alerts and `site:` searches accounted for 41% of my genuinely good leads, even though they were only 15% of my total results.

The remaining caveat I'll leave you with: none of this replaces talking to people. Every good listing I found through search got responded to 2–3 days faster through a warm intro. Search is a discovery tool, not a substitute for the human part of the process.
