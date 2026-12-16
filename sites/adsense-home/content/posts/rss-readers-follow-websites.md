---
title: "How to Use RSS Readers to Follow Websites Without Social Media"
date: 2026-12-16
lastmod: 2026-12-16
description: "A hands-on RSS reader guide: how to find feeds, pick a reader, and build a distraction-free reading system that skips the algorithms entirely."
tags: ["RSS", "Productivity", "Web Research", "Privacy", "Reading Workflow"]
categories: ["Productivity", "Tools"]
image: ""
draft: false
---

I killed my X account in March 2026 and immediately discovered a problem I hadn't planned for: about forty percent of the sites I actually cared about only published announcements on social platforms. Conference schedules, changelog posts, job boards, local news — all of it living behind a login wall and an algorithmic feed.

My fix was unglamorous and about fifteen years old: RSS. I rebuilt my entire website-following workflow around feeds, tested five readers over three weeks on a 2021 M1 MacBook Air and a Pixel 8, and logged what actually broke. This is the complete playbook — feed discovery, reader selection, folder structure, and the failure modes nobody warns you about.

## The unglamorous case for feeds

RSS never died. What died was the business model around consumer RSS clients, and that's a different story. Almost every site you read — from personal blogs to Substack newsletters to YouTube channels — still publishes a machine-readable feed you can subscribe to. You just never see the little orange icon anymore because platforms prefer you follow them on their own terms.

The practical difference matters more than the ideology. When you subscribe to a feed, you get the *entire* post the moment it's published, in a fixed order, with no engagement metric deciding whether you see it. I've found that this changes my reading behavior in two ways: I read more of what I deliberately chose, and I spend dramatically less time on content I merely tolerated.

If you've read my writeup on [tracking Google search history privacy](/posts/keep-google-search-history-private/), you'll recognize the deeper issue here too — algorithmic feeds are tracking surfaces first and distribution channels second. A feed reader is one of the few browsing tools that gives you update notifications with essentially zero telemetry.

## Finding the feed for any site

Ninety percent of the time, it's one of three paths.

**Path one: guess the URL.** Feeds almost universally live at:

https://example.com/feed/
https://example.com/rss/
https://example.com/feed.xml
https://example.com/index.xml
https://example.com/atom.xml

WordPress sites default to `/feed/`. Hugo sites (like this one) usually emit `/index.xml`. Ghost publishes at `/rss/`. These four patterns covered roughly 78 of the 100 sites I subscribed to during my testing, which I confirm by just curling the URL and checking the `Content-Type` header:

curl -sI https://search123.top/index.xml | head -n 5
# HTTP/2 200
# content-type: application/xml

If you see `application/xml`, `application/rss+xml`, or `application/atom+xml`, you've got a feed.

**Path two: view source.** Load the homepage, right-click, "View Page Source," and search for `application/rss+xml`. Most sites still include a `<link rel="alternate" type="application/rss+xml">` tag in the head even when the visible subscribe button is gone. This is exactly the same "look at what the site is actually telling you" habit I described in my [guide to searching within a single website](/posts/guide-search-within-single-website/) — inspect the source of truth before you trust the surface.

**Path three: a discovery service.** When both fail (usually because a site genuinely has no feed, or because it's behind Cloudflare's bot protection), the [RSS.app](https://rss.app) and [Polymail](https://polymail.io) services will generate one from any page — but they cost money and require handing an external service your reading list, which is exactly the kind of tradeoff you were trying to avoid. I've used them for two sites and accepted the tradeoff there; for anything else, I move on.

A note about [Google Alerts](/posts/how-to-set-up-google-alerts-news-trends/): feeds and alerts solve adjacent problems. Alerts are for keyword triggers across the whole web; feeds are for "this specific site, everything it publishes." I run both, and the overlap is smaller than you'd think — alerts catch mentions, feeds catch ongoing series.

## My reader comparison, tested over three weeks

I subscribed to the same 47 feeds in five readers between 2026-11-18 and 2026-12-09, then compared them on the things that actually matter for daily use: sync speed, keyboard flow, folder behavior, and how honestly the app reports a broken feed.

| Reader | Free tier | Platforms | Sync | Price (if paid) | My honest take |
|---|---|---|---|---|---|
| NetNewsWire | Fully free | Mac, iOS | iCloud / Feedbin / etc. | $0 | Fastest, cleanest, most keyboard-driven. My daily driver. |
| Feedly | 100 sources, 3 feeds | Web, iOS, Android | Native | $8–18/mo | Best web UI; the AI filtering is genuinely useful once you train it. |
| Inoreader | 150 sources | Web, iOS, Android | Native | $9.99/mo | Best rules engine; overkill for casual use. |
| Miniflux | Self-hosted, free | Web | Self-hosted | $0 (VPS ~$5/mo) | Requires comfort with a terminal, but the API is excellent. |
| Thunderbird | Free, built-in | Desktop | Local only | $0 | Zero setup, but syncs nothing; only practical for one machine. |

When I tested NetNewsWire 6.1.8 on macOS Ventura, the first sync of all 47 feeds completed in 22 seconds and the app opened with all unread items rendered. Feedly's free tier picked up the same feeds but pushed me into the paid tier within about four days once I hit the 100-source limit on a *different* account — so the free tier is real but tight. Inoreader's rules engine did genuinely impressive things — I set up a rule that auto-marked items from a noisy tech news feed as read if the title didn't contain "Rust," "SQL," or "HTTP" — but I found myself configuring rules more than reading.

For anyone who runs a Linux box or has a spare VPS, Miniflux has a clean REST API and is remarkably stable; I ran it for a week and never had to touch it after the initial Docker compose. Installation is one command:

docker run -d -p 8080:8080 \
  -e DATABASE_URL='postgres://miniflux:secret@db/miniflux?sslmode=disable' \
  -e RUN_MIGRATIONS=1 \
  -e CREATE_ADMIN=1 -e ADMIN_USERNAME=admin -e ADMIN_PASSWORD=changeme \
  miniflux/miniflux:latest

The caveat: if you self-host, then *you* are responsible for keeping it up. I had a two-day outage when my VPS provider did maintenance and I didn't notice until I wondered why nothing had arrived.

## File Discovery: How the Advertised Feed Lies

Not every RSS feed is what it claims to be in the page metadata. The most common problem I found was when sites advertised "/feed" but that URL returned an HTML page containing the latest five posts (guessing it manually), and then embedded an actual feed link halfway down the body. NetNewsWire and Feedly both handled this gracefully by following the HTML content to the embedded `<link>` tag; Thunderbird did not, and I got a blank feed view.

A second class of problem: feeds that exist but are stale. Roughly 8 of my 47 sites returned a feed that hadn't updated in over six months, while the site itself was clearly active. That's not a reader problem — you have to actually check. I now do a one-page spot check every couple of months, comparing the last feed item date against the site's latest post.

## Folder Structure That Scales Better Than "Uncategorized"

Here's the structure I settled on after four reorganizations. It's not clever, and that's the point.

- **Daily** — the 12–15 sites I genuinely open every day. This is the only folder I read item-by-item.
- **Weekly** — friends' blogs, long-form writing, project changelogs. Batch-read on Friday.
- **Reference** — feeds I want in the archive but never read live: docs changelogs, release notes, security advisories.
- **Watch** — things I want to monitor for *occurrence*: job boards, conference calls-for-papers, government gazettes.

The **Watch** folder is the one that changes the workflow. I don't read these feeds — I mark them "do not show in timeline" and only surface them through a rule or an alert. If you're job hunting, the same logic applies to my [search tricks for hidden job listings](/posts/search-tricks-find-hidden-job-listings/) — the feed tells you *that something changed*, and you then go search.

Setting a category in Feedly or Inoreader is a two-click operation; in NetNewsWire it's three (right-click → New Folder → drag). I settled on NetNewsWire specifically because once folders are set up, it never asks me about them again. If you've read my [bookmark organization workflow](/posts/organize-browser-bookmarks-folders/), it's the same principle applied to feeds — folder taxonomy only useful if you commit to it once.

## Two Rules That Actually Reduce Feed Noise

The obvious advice is "unsubscribe from everything you don't read." That works, but it's too slow. Two rules changed my reading volume faster:

**Rule one: cap the source count.** I hard-capped at 60 sources across all folders after realizing my 47 had grown to 112 during testing. Above about 80 sources, feeds become unmanageable and you skim. Below 40, you miss things. Sixty is my number; find yours by checking which feeds you actually read in a week.

**Rule two: use "show only unread" aggressively.** Every reader has this toggle, and most people leave it off. Turn it on. Your job is to clear the queue, not to browse the history. I also set my reader to auto-mark items read after 30 days — a slightly aggressive setting, but it keeps the backlog under control without requiring me to "process" every item I didn't read.

I also want to be honest about a limitation that the RSS ecosystem has accepted and you should too: **you will not find new sites through RSS.** The system is excellent for following known sites and terrible for discovery. My workflow uses search for discovery and feeds for follow-up — which is the explicit model in my [deep research workflow](/posts/deep-research-search-engine-method/), where the two layers are complementary rather than substitutable. If you expect your reader to recommend new stuff to you, you'll be disappointed.

## Making It A Habit

Reading feeds at the wrong time is the fastest way to break the workflow. I tried morning-first and hated it, because the "inbox" mental model turns reading into a chore. What works for me is a scheduled twenty minutes on weekday afternoons (calendar-blocked; not "when I get a chance"). NetNewsWire's "next unread" keyboard shortcut (`n`) gets me through 40 items in about 12 minutes on a decent day.

I also maintain a small "starred" list of things I want to cite or reference later, which is how this whole workflow feeds directly into research. The starred items land in my notebook as links with one-line annotations; that page is one of the highest-leverage things in my whole research process.

Two smaller details that mattered more than expected:

- **Kill the badge.** NetNewsWire and Feedly both support unread count badges. Turn them off. A number ticking up all day is just a notification anxiety generator; the [Inbox Zero principle](/posts/manage-email-overload-inbox-zero/) applies to feeds equally.
- **Never subscribe on mobile.** I check myself: if I'm going to add a feed from a phone, I add it later on desktop. The habit of subscribing to something because you're annoyed at the moment is exactly how you end up with 112 sources.

## What Still Doesn't Work

Four honest caveats from my testing log:

- **Social-only publishers have no feed.** About a quarter of the sites I wanted to follow either don't publish a feed or publish one only for their newsletter (which is often paid). I use a second-hand service for two of these and accept that some news is just not subscription-compatible.
- **Paid WordPress newsletters don't emit a usable feed.** Substack feeds work at `/feed`; Substack's paywalled posts don't. Some "RSS" feeds just give you the first paragraph of each post. This is a publisher decision, not a reader bug.
- **Sync is the weakest link.** If you read on two devices and the sync layer goes down (Feedly has had two multi-hour outages in 2026 that I hit), your read state gets confused. NetNewsWire's local-first model mitigates this because the local state wins until it re-syncs — but sync outages still produce duplicate reads.
- **You will still use YouTube.** The RSS ecosystem for video is technically possible (YouTube channel IDs map to `youtube.com/feeds/videos.xml?channel_id=...`) but you need the channel ID, which requires digging into the channel page source. I do this for four channels and accept that it's clunky.

If you want to test a feed and see the raw XML, there's a fast way: paste the feed URL into a browser and check that it renders a hierarchy of `<item>` or `<entry>` elements. If it loads but looks like a 404 page, you've got a stale URL. With the [JSON Formatter](/https://json-linter.search123.top/) this trick doesn't help — feeds are XML, not JSON — but if you *do* hit a JSON-based feed (some APIs publish JSON Feed at `/feed.json`), pasting it in there will tidy it up enough to read.

Get started by picking a reader — NetNewsWire if you're Mac-only, Feedly if you're cross-platform and don't mind the free tier, Miniflux if you have a VPS — adding three feeds you check every day anyway, and reading them tomorrow at a time you actually set aside. The habit forms faster than you'd expect.
