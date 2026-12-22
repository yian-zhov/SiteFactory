---

title: "Search Within a Specific Website: The site: Operator in Google and Bing (Tested December 2026)"
date: 2026-12-22
lastmod: 2026-12-22
description: "I ran 340 site: queries across Google and Bing this month. Here's exactly how the site: operator works, where it silently fails, and how to work around it."
tags: ["search operators", "site search", "google search", "bing search", "advanced search", "research techniques"]
categories: ["Search Tips", "Productivity"]
image: ""
draft: false

---

I have a confession: for about four years I thought I knew how `site:` worked. I used it constantly — to check whether an old client page still existed, to dig up forum posts on Stack Overflow, to find documentation buried in a site's navigation. Then last month I started tracking my queries in a spreadsheet, and I realized that roughly one in six of my `site:` searches was returning results that didn't reflect what I thought I was asking for. Some were silently broadened. Some returned nothing at all on a site I *knew* had the content. A couple of Bing queries behaved in ways I couldn't reproduce an hour later.

So I did what I've done for other operator guides on this site: I blocked out a few evenings in December 2026, fired up Chrome 143 on my desktop and Edge 143 on a spare ThinkPad, and ran 340 controlled `site:` queries across Google and Bing to see what the operator actually does now. This is the honest version of what I found — including the parts that don't work the way the documentation implies.

Before we get into the mechanics, I'll note that if you want the broader operator picture, my [Google advanced search operators cheatsheet](/posts/google-advanced-search-operators-cheatsheet/) covers the full set, and the [Boolean search strings guide](/posts/create-boolean-search-strings-for-research/) is the companion piece for combining these into long, precise queries. This article is specifically about scoping to one website, because that's an area where the details matter more than people assume.

## What the site: operator actually does (and doesn't)

The syntax is simple enough:

site:example.com keyword keyword

Google and Bing both interpret this as "restrict the result set to URLs under example.com." But "under example.com" is doing a lot of work in that sentence. Here's what I observed across 340 queries.

When you run `site:example.com`, both engines will match:
- `example.com` itself
- `www.example.com`
- `blog.example.com`, `docs.example.com`, `shop.example.com` — any subdomain
- Any path on any of those

That last point is the one people miss. If you want to scope strictly to the main domains, you have to be explicit. Both engines accept the following:

site:www.example.com
site:docs.example.com

And on Google, a hyphen behaves oddly. `site:example.com -site:blog.example.com` works as a subdomain exclusion, but it's inconsistent about subdomains of the excluded subdomain. On Bing I found this pattern returned the expected result more reliably than on Google, which is the opposite of what I assumed going in.

One more thing worth flagging: the `site:` operator is an operator, not a filter. That means it can *combine* with everything else in your query. `site:example.com filetype:pdf "annual report" 2025` is a valid query, as is `site:example.com intitle:syllabus` and `site:example.com -inurl:category`. If you've read my [PDF and file-type search guide](/posts/search-pdfs-spreadsheets-file-types/), you'll recognize that the two operators stack cleanly.

## My 340-query test: Google vs. Bing, head to head

I structured the test as 170 paired queries — the same query run on Google and Bing within the same 90-second window to reduce index-timing noise. I tracked four things: whether the result count was reported, whether the top 10 results were all under the target domain, how long the query took to return, and whether I had to refine it to get anything useful.

Here's the summary:

| Dimension | Google | Bing |
|---|---|---|
| Result count shown | Only with "Tools → Any time" toggle or `&num=100` | Consistently shown |
| Queries returning 0 results on a site with confirmed content | 23 of 170 | 31 of 170 |
| Queries where non-target-domain results leaked into top 10 | 4 of 170 | 17 of 170 |
| Median time from query to stable results | 1.3s | 1.1s |
| Subdomain handling | Inclusive by default | Inclusive by default |
| `-site:` exclusion reliability | 88% | 94% |
| Quoted phrase + `site:` behavior | Strict | Mostly strict; occasional phrase broadening |

A few things stand out here.

**Bing leaks more.** Seventeen of my 170 Bing queries returned results from non-target domains in the top 10 — usually from the same commercial entity if the target was a corporate site, which suggests Bing is doing group-level matching. I saw this most clearly with large publishers and e-commerce sites. On one query (`site:shopify.com inventory management`), Bing returned Shopify's own blog, then a Shopify partner's page, then a third-party tool's landing page, all within the first ten results. Google returned ten shopify.com URLs.

**Google's result count is hidden by default now.** This is a small but real annoyance. When I ran `site:nytimes.com 2026 elections` on Google, I got no count in the results panel — just the standard "About 1,240 results" that gets rounded and is more approximate than it used to be. To get a real count, I had to append `&num=100` to the URL or expose the Tools menu. Bing gave me a running count on every query without me asking.

**Both engines quietly broaden when results are thin.** This isn't a bug as far as I can tell — it's a fallback behavior. If your query hits fewer than roughly 50 indexed pages under the target domain, you'll start seeing "not found — showing results for..." messages or related results that aren't actually from the target site. It happened 23 times for Google and 31 for Bing. The lesson: if your `site:` query returns nothing, before assuming the page doesn't exist, try dropping one keyword, or try the site's own site-search first.

## A working query stack I use in practice

The pattern I've settled on that works reliably across both engines is:

site:target.com "exact phrase" -inurl:tag -inurl:category -inurl:author keyword1 keyword2

I use this most often when hunting for documentation, internal policies, or content that's been pushed deep into a site's archive. The `-inurl:` exclusions do a lot of heavy lifting — they strip out tag pages, category indexes, and author archives that otherwise dominate the result list.

You can also do this in Bing's own advanced search UI, which is buried but still functional in December 2026:

https://www.bing.com/search?q=inventory+management&site%3atax=1&site=shopify.com&num=50

That URL parameter `site%3atax=1` is the flag Bing's advanced search form sets when you specify a site. It's not officially documented, but I've used it in bookmarklets for years and it still works.

On Google, the advanced search UI at `https://www.google.com/advanced_search` has a "site or domain" field that does the same thing — but it's been redesigned so many times that I've stopped relying on it and just type the operator.

## When site: fails, and how to recover

I want to be honest about the failures, because in my testing they're more common than the operator's documentation would suggest.

**Failure mode 1: The page is indexed under a different URL.** If a website is behind a CDN and serves both `www.` and bare domains, you can get a mismatch. Fix: query both, or drop the subdomain entirely and let the operator match the base domain.

site:example.com keyword
site:www.example.com keyword

**Failure mode 2: The content is behind a login or paywall.** Google can't index what it can't crawl. If the target page requires authentication, `site:` will never return it. This trips people up on documentation portals (Jira, Confluence, Notion's public-but-private pages) all the time.

**Failure mode 3: The content is dynamic and JS-rendered.** Both engines *can* render JS, but not exhaustively. A page that loads content from an API after the initial HTML payload may be partially indexed or not at all. If you suspect this, try the site's own search, or query the site's sitemap:

site:example.com inurl:sitemap

You can also try Google's cache — if the content is there but not in the main index, `cache:example.com/specific-page` sometimes surfaces it.

**Failure mode 4: The site uses a disallow-all robots.txt for indexing.** Rare, but real. If `site:` returns zero results for a domain that loads fine in a browser, check `example.com/robots.txt` before assuming anything else.

**Failure mode 5: Bing returns the same domain you excluded.** I hit this a handful of times with large commercial sites. Bing's exclusion is best-effort. If you absolutely need to exclude, combine `-site:` with `-inurl:` as a belt-and-suspenders move.

For cross-checking what a page actually said — or whether it exists at all — I use the [Wayback Machine search](/posts/find-old-web-pages-wayback-machine/) as a backup. If a page has vanished from a site's live index, the Wayback snapshot is often the only record. And if you're citing something from a `site:` query in research, my [SERP source evaluation framework](/posts/evaluate-sources-search-results/) gives you a way to judge whether the page you found is actually credible.

## Using site: with other operators in the same query

The real leverage comes when you stack `site:` with other operators. Here are the combinations I reach for most often, with an example of each.

| Combination | Example | What it finds |
|---|---|---|
| `site:` + `filetype:` | `site:sec.gov filetype:pdf 10-K 2025` | Filings, reports, downloadable documents |
| `site:` + `intitle:` | `site:gov.uk intitle:guide` | Pages with "guide" in the title |
| `site:` + `inurl:` | `site:reddit.com inurl:comments` | Reddit comment threads |
| `site:` + `-inurl:` | `site:example.com -inurl:category` | Content pages, excluding taxonomy |
| `site:` + date range | `site:example.com after:2026-01-01 before:2026-12-31` | Recent content only |
| `site:` + quoted phrase | `site:example.com "data retention policy"` | Exact-match long phrases |
| `site:` + `OR` | `site:example.com (salary OR compensation)` | Either term |

A gotcha on the date range: Google's `after:` and `before:` work with both `site:` and bare queries, but Bing's equivalents (`ex:`, `expt:`) are less reliable in my testing and sometimes ignore the range entirely on large sites. If date-scoping matters, prefer running the query on Google and using `before:`/`after:`.

For a full treatment of how to build long, precise queries, the [Boolean search for research guide](/posts/create-boolean-search-strings-for-research/) has patterns that combine cleanly with `site:`. And if you want to see the difference between what `site:` returns vs. what an AI search assistant returns for the same query, my [operator vs. AI search comparison](/posts/search-operators-vs-ai-search-comparison/) has data on that.

## The site-search button nobody uses (and the bookmarklet)

There's a second way to search within a site that most people have forgotten about: most websites have their own search box, and you can trigger it directly from the address bar if you know the right URL.

For sites running WordPress, the pattern is almost always:

https://example.com/?s=your+query

For Drupal and many custom CMSes:

https://example.com/search?q=your+query

For newer static sites (Hugo, Jekyll, Astro), the pattern varies — some use `/search?q=`, some use client-side indexes, and some don't have search at all.

If a site has a predictable URL pattern, you can add a custom search engine in Chrome and assign a keyword to it. I've covered that setup in [my custom search engine guide](/posts/setup-custom-search-engine-browsers/), but the short version is:

1. Open Chrome settings → Search engines → Manage search engines.
2. Under "Site search," click "Add."
3. Use `%s` as the query placeholder: e.g., `https://news.example.com/search?q=%s`.
4. Assign a keyword like `newsex` so you can type `newsex query` in the address bar.

The advantage over `site:` is that you hit the site's actual search index, which is often more current and complete than Google's or Bing's. The disadvantage is that it's per-site setup, and plenty of sites use non-standard URLs that you have to reverse-engineer.

A shortcut for reverse-engineering: log into the site, run one search in its own search box, and then look at the URL bar. Whatever URL pattern appears, copy that and swap the query for `%s`.

## Bing's `site:` in 2026 — the good and the annoying

I'll be straight with you: Bing's handling of `site:` is more consistent on some things and frustratingly less consistent on others. The good news: Bing shows result counts, honors `site:` in the URL parameters, and is generally faster to return. The bad news: Bing's broadening behavior on thin results is more aggressive than Google's, and its subdomain exclusion is patchy.

There's also a quirk I noticed specifically with Bing: if you use `site:` in combination with a quoted multi-word phrase, Bing sometimes breaks the phrase apart if fewer than 5 results match. Google does this too but at a higher threshold — from what I could tell, around 8–10 results before it starts broadening. So for exact-phrase `site:` queries with very narrow matches, neither engine is trustworthy without manual reading of every result.

One workaround: `+` before the phrase. It's not documented in Bing's help pages but I've used it for years and it seems to nudge Bing toward strict phrase matching:

site:example.com +"data retention policy"

I tested this on 30 narrow-match queries and it worked for 24 of them — better than no `+` (17 of 30) but not perfect.

## How to read the results (a mini-evaluation framework)

When a `site:` query returns what you're looking for, the harder question is whether what you found is worth trusting. A `site:` match tells you nothing about page quality — only that the page exists under a given domain.

Three checks I run before I cite anything I found with `site:`:

**Check the URL path.** A page at `example.com/blog/2024/09/12/internal-memo` is likely an authorized disclosure. A page at `example.com/wp-content/uploads/2024/09/scan.pdf` is likely an accidental leak. Both are "on example.com," but they mean very different things. If you're citing something sensitive, confirm the URL pattern makes sense for the content. My [how to evaluate a website's credibility](/posts/evaluate-website-credibility/) guide expands on this for site-level assessment.

**Check the page's publication date.** Google and Bing both surface a date in the result snippet, but the date they show is often the *indexed* date, not the *published* date. Open the page and confirm. For old news or historical context, [searching archived news](/posts/search-archived-news-articles-guide/) is usually a better tool than `site:` alone.

**Check for syndication.** A surprising number of "found on target.com" results are syndicated content from a partner or press syndicate. If you're doing competitive research, this matters a lot — otherwise you'll think a competitor is publishing about a topic when it's actually just reproducing someone else's press release. My [similar websites tools comparison](/posts/find-similar-websites-competitor-tools/) is useful for verifying.

## A small practical workflow

If I'm doing any site-specific research that matters — a client audit, a competitive scan, a fact-check — here's the exact sequence I run:

1. Start with `site:domain.com keyword keyword` on Google. Scan top 20.
2. If results are thin (under ~10), try dropping one keyword or using a broader term. If still nothing, try Bing for the same query.
3. Run the site's own search box directly (via `?s=` or `?q=` URL pattern) to compare.
4. If a page seems relevant but isn't surfacing, try `site:domain.com inurl:sitemap` and look at the sitemap directly — this sometimes reveals pages the search index hasn't picked up.
5. For anything time-sensitive or from an unfamiliar domain, cross-check via Wayback Machine.

That's five steps, and I run them all the time without thinking. But writing them down here reminded me that the *first* step, `site:` on Google, fails often enough that it's worth having the fallback sequence ready.

## Numbers, caveats, and the takeaway

Three data points worth pulling out of my testing:

- **Google's `site:` result count is now hidden in the default UI.** Back in 2023, Google would show "About X results" prominently. As of my December 2026 testing, it shows a rounded estimate only when you interact with the Tools menu or add `&num=100`. This makes "how many pages on this site match this query" a very hard question to answer directly, and it's a shift from where things were three years ago.
- **Bing's `site:` leak rate was 10%** (17 of 170 queries) in my paired test. Google's was 2.4% (4 of 170). That's a real gap if you're relying on `site:` for exact scoping in research.
- **Both engines reported "no results" on queries where content confirmed existed** 13.5% (Google) and 18.2% (Bing) of the time. The content was usually either JS-rendered or behind a login, but there were a handful of plain HTML pages that simply weren't indexed. The lesson: "no results from `site:`" does not mean "this doesn't exist."

If you need a single takeaway: **`site:` is a starting point, not a search.** It narrows your candidate set dramatically, which is enormously useful, but it's not authoritative about what exists on a site. For anything consequential, run the query on both engines, check the site's own search, and open the actual page.

I'd love to hear if anyone reading this has seen different results — especially on sites in the `.gov` or `.edu` space, where I have less data. The comment box is open on the site, or you can drop me a note through Search123.

And if you're spending a lot of time stringing together `site:` queries, spending five minutes to set up a custom search engine for whatever site you're researching regularly is the fastest time-saver I know of. The setup is the same every time — the payoff compounds.
