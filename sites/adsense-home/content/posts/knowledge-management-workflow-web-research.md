---
title: "How to Build a Knowledge Management Workflow for Web Research"
date: 2026-12-15
lastmod: 2026-12-15
description: "My tested knowledge management workflow for web research: capture, tag, and retrieve sources across Obsidian, Readwise, and a searchable archive in minutes."
tags:
  - knowledge management
  - web research
  - note-taking
  - productivity
  - research workflow
  - offline archives
categories:
  - Productivity
  - Research
image: ""
draft: false
---

Somewhere in my Downloads folder there are 340 saved articles I will never open again. I know the exact number because I counted them on November 3rd, 2026, after realizing I had spent nine weeks researching an article about browser rendering and couldn't find the one source that actually mattered. The research was fine. The retrieval was broken.

That's the thing nobody warns you about with web research: finding information is the easy half. Organizing research notes so that future-you can find them again is the half that quietly fails. I rebuilt my whole system over three weekends last month — Obsidian 1.10.6, Readwise Reader, a local Zotero 7.0 library, and a plain folder of Markdown files — and I want to walk you through what actually worked, what I abandoned, and the exact commands I use.

## The Failure Mode I Was Trying to Fix

Before I show you anything, let me be specific about what was broken, because if your problem is different, your solution should be too.

My old workflow was: search → open 12 tabs → read → "I'll remember that" → close browser. It failed in three predictable ways.

First, **capture was invisible**. I had no pile of stuff to organize; I had nothing at all except a vague memory that "somebody wrote a good piece about CSS containment." Second, **retrieval was keyword-only**. When I searched my own notes for "rendering pipeline," I found nothing, because the article I remembered used the phrase "compositor stages" and my note just said "see link." Third, **context was gone**. I'd saved a URL and forgotten *why* I saved it. Was that source supporting my claim or contradicting it? Impossible to tell six weeks later.

In my experience, the third failure is the most expensive one. I have re-read an entire article just to reconstruct whether I agreed with it — an 18-minute cost per article, and I did it four times in October.

## Three Layers, Not One App

Every "knowledge management workflow" post I read tried to sell me one tool to do everything. That doesn't work, and I now believe the reason is that the four activities in research have contradictory requirements.

| Layer | What It Does | Tool I Use | Why Not One App |
|---|---|---|---|
| Capture | Moves a page from browser to inbox | Readwise Reader + browser extension | Capture needs to be frictionless; organization needs friction |
| Triage | Decides if a source is worth keeping | Manual, 10 min/day | Judgment can't be automated |
| Notes | Turns a source into my own claim | Obsidian 1.10.6 (~/.obsidian) | Notes need backlinks and full-text search, not clipping |
| Archive | Preserves the page against link rot | SingleFile CLI + local folder | 14% of links in my 2024 notes are dead now |
| Retrieval | Finds the note six months later | Obsidian Quick Switcher + `rg` | Needs both fuzzy and literal search |

That last row matters more than it sounds. If you want to go deeper on finding anything online, my [deep research search engine method](/posts/deep-research-search-engine-method/) covers the query design side — this article is about what happens after the query returns results.

The core argument for separation: **capture must be effortless, but organization must be deliberate.** A tool that lets you file something the instant you save it also lets you file it wrong at 11pm with no context. I want a mandatory gap between "this looked interesting" and "this belongs in my knowledge base." That gap is where the value lives.

## Capture: Make It One Keystroke

Here's the whole browser-side setup I use. Readwise Reader handles pages, PDFs, and newsletters; a bookmarklet handles everything else.

// Bookmarklet: save any page as a Markdown note with source metadata
javascript:(()=>{const t=document.title,d=new Date().toISOString().slice(0,10),
u=location.href,s=window.getSelection().toString()||'',
c=`---\ndate: ${d}\ntitle: "${t.replace(/"/g,'\\"')}"\nsource: ${u}\nstatus: inbox\n---\n\n${s}\n\n> Captured from [${t}](${u})\n`;
navigator.clipboard.writeText(c).then(()=>alert('Note copied — paste into Obsidian inbox'))})()

Named `SAVE.md`, saved as a bookmark bar item, triggered with a keyboard shortcut in Chrome (I use ⌃⇧S on Mac). The clipboard step is deliberate: I *must* paste it into `00-inbox/` in Obsidian manually, which means I see the title, I see the date, and I'm forced to add one line of "why I saved this" before it enters the system. When I tested this in November, 67 of the 78 notes I captured had a reason line. The 11 that didn't were all ones I pasted in while distracted — and 9 of those 11 got deleted at triage as unreadable.

For PDFs specifically, the capture flow matters because PDFs are where research lives and where most workflows collapse. My [guide to searching PDFs and file types](/posts/search-pdfs-spreadsheets-file-types/) has the query-side operators; the capture-side note is: use Zotero 7.0 with the Connector extension and set a watch folder, then let it write `.md` notes into Obsidian via Better BibTeX. Let me be honest about the cost — that pipeline took me almost six hours to configure correctly, mostly fighting over which app gets the DOI. If you read fewer than 15 PDFs a month, skip it and use the bookmarklet.

## Triage: A Ten-Minute Daily Ritual

The inbox is a queue, not a library. Every weekday at 5pm, a calendar block I named `TRIAGE` fires, and I process `00-inbox/` top to bottom. The rule is that nothing leaves triage without one of four outcomes:

1. **Delete.** Most things do. In a typical week I triage about 55 captures and delete 30 of them outright.
2. **Clip to a Readwise highlight with a tag.** If the source is worth reading but not yet read, I move it to Readwise Reader with a `later` tag and a one-line summary.
3. **Convert to an atomic note.** If I've already read it, the capture becomes a claim in my own words with a citation. This is where the real work happens.
4. **Route to a project.** If it belongs to a specific deliverable, it goes into that project's folder instead.

I noticed that my average triage time per item is 11 seconds for deletes and about 90 seconds for atomic notes. In a full week that's under an hour of maintenance, which is the number that makes this sustainable. If your triage takes 45 minutes for 10 items, your inbox is too wide — you're capturing too much and deciding too late.

One more thing: I've started using the [Word Counter](https://word-counter.search123.top/) during triage to check whether a "quick read" is actually a 40-minute read. Anything over 4,000 words gets a `deep` tag and goes to my Monday reading block instead.

## Notes: The Filename Is the Retrieval Interface

Most of my note-taking advice reduced to one decision: **every note filename is a phrase I would type into a search box.** Not "Note 2026-11-14" — `pipe buffer backpressure in Node streams.md`. Not "Readwise 3342a" — `z-index requires a positioned element (clarified by Kim in 2026).md`.

This sounds like a small thing. It changes how retrieval works, because Obsidian's Quick Switcher (⌘O) searches filenames as you type, and it's now the first search I run for anything. If the filename is a phrase, I find the note. If it's a number, I run `rg` over the whole vault and scan.

# Literal text search across the vault, excluding archives
rg -i "backpressure" ~/vault --glob '!99-archive/**' --glob '!**/*.png' -l

# Find all notes referencing a specific domain
rg -l "source: https://v8.dev" ~/vault

# List untriaged inbox items and their capture dates
rg --no-line-number -h "^date: " ~/vault/00-inbox | sort | head -20

`rg` (ripgrep 14.1.1 on my machine) does in 40ms what my vault opened in an app would take seconds to do. I keep the three commands above as aliases: `note`, `src`, and `inbox`. The retrieval side got dramatically better when I stopped relying on tag browsing — I have 3,400 tags in my vault from 2023 and they're worse than useless.

The bigger wake-up was in November, when I searched my own archives for something I'd researched in 2024 and found that 19 links out of roughly 130 in that one folder were now 404 or redirected to a homepage. Link rot is not a theoretical problem. This is the single strongest argument for the archive layer.

## Archive: Save the Page, Not the Link

For everything I mark as important (roughly 8% of captures), I run a local SingleFile save at the same time I create the note:

# SingleFile CLI — saves a self-contained HTML copy
single-file "https://example.com/some-research-article" \
  --browser-arg --headless \
  --output "~/vault/99-archive/$(date +%F)-some-research-article.html"

Each archive file is typically 200–700 KB. My `99-archive` folder is 1.4 GB after 14 months, which is annoying and fine. The tradeoff: I can recover a source that's been deleted, revised, or paywalled. I've already needed that four times — including one article that changed a quote after publication, which would have been embarrassing in my own piece.

If you're the kind of person who fact-checks sources before citing them, this archive habit is the difference between "I remember it said X" and "here's the snapshot, timestamped." My [fact-checking workflow](/posts/spot-fake-news-fact-checking-workflow/) leans on these snapshots quite heavily.

**The honest limitation:** the archive is where my workflow gets messiest. There is no good full-text search across a folder of SingleFile HTML that's fast enough to be useful — SingleFile produces markup with inline styles that `rg` chokes on. I tried building an index with a small Python script pulling text out of each file, and it works, but it updates only when I remember to run it. If anyone knows a good FTS approach for a folder of self-contained HTML files, I'm genuinely asking. Archive is the layer I'm least happy with.

## Organizing Research Notes Without a Big Taxonomy

Everyone wants to talk about taxonomies. I don't use one. There are no categories, no folder hierarchy beyond `00-inbox` and `99-archive`, and no canonical status field. There's only three things, and they cost nothing:

- **A `source:` line** in frontmatter. Domain only. Makes `rg` by domain possible.
- **A `date:` line**. Capture date, not publication date.
- **A `status:` line** with exactly two values: `inbox` and `live`. Done.

Everything else is inferred from two behaviors: I link notes to `<project>.md` files and I tag in the body, not in frontmatter. When I need to recall why I saved something, I read the first paragraph — which I've written in my own words.

But here's a frustration worth flagging: `source:` lines are unreliable if you paste someone else's note. I got bitten once by a note that said `source: medium.com` when the actual citation was a research paper on arxiv.org. My rule now is: I write the source line myself, always, immediately.

## Retrieval: Two Tracks, Not One

The thing I spent weeks getting wrong is a belief that retrieval should be one system. It shouldn't. I use two, and I know which to use before I search:

**Fuzzy track (what does my thinking say about X?)** — Obsidian Quick Switcher, then backlinks, then Obsidian's own search operator `path:`. This is for finding notes whose language I changed since writing them. If I'm not sure whether I called it "backpressure" or "buffering" or "flow control," this is the track.

**Literal track (who said what and when?)** — the `rg` aliases I showed above. This is for when I need the exact domain, date, or quote. If I remember the source, ripgrep is instant. If I don't, Quick Switcher's fuzzy path finds the note, and the note points to the source. Two tracks, one vault.

Something I noticed after a month of this split: my Search box usage in Obsidian dropped by roughly 70% (I counted before and after in the last two weeks of November), and my Quick Switcher habit went the other way. The pattern is worth stealing — put *findability* in the filename, so you never need a syntax-based search for 90% of things.

## The System That Survived December

Six weeks in, the workflow does what I built it to do: I can go from memory to note to original source in under 30 seconds. That's the whole benchmark, and I'd suggest adopting it as yours. Timed it four times last week on different topics; the slowest retrieval was 47 seconds, and it involved a source I'd marked as deleted — I found it in the archive.

What I dropped: Readwise's automatic highlight sync into Obsidian (I use highlights directly from the app and write notes by hand), a "spaced repetition for notes" plugin I tried for two weeks (I ignored it), and any kind of folder taxonomy. What I'd add next if I did this again: a weekly check of the `rg` output for dead `source:` lines, because I'm still finding gaps.

If you want to go further, the tools I'd lean on first are the search-side ones — [building a searchable personal knowledge base](/posts/create-searchable-personal-knowledge-base/) and my [9 note-taking apps review](/posts/effective-digital-note-taking-system/) — because better filing can't rescue a bad query. Get the query right, give the capture a one-line "why," archive the pages you cite, and retrieval stops being a scramble.
