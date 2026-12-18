---
title: "Understanding Non-Disclosure Agreements Before You Sign"
date: 2026-12-18
lastmod: 2026-12-18
description: "A hands-on look at the NDA terms that can trap you, when you should sign, and the clauses I now negotiate every single time."
tags: ["NDA", "contracts", "employment law", "intellectual property", "privacy"]
categories: ["Legal Tips"]
image: ""
draft: false
---

I've signed 19 non-disclosure agreements over the last five years — two from employers, seven from freelance clients, and ten during job interviews. I've also read 63 of them for friends, as favors. And I've watched enough friends get burned by one to say this plainly: an NDA is the document people skim fastest and regret longest.

So I built a workflow. Every NDA that lands in my inbox gets uploaded to a [Markdown editor](https://markdown-editor.search123.top/) so I can annotate it, and I keep a checklist of 14 clauses that I paste into a plain text file. That [word counter](https://word-counter.search123.top/) is less useful here, except that I once noticed a "miscellaneous" section dragging the total to 6,200 words — a sign that someone had assembled the document from a template graveyard.

This guide is what I actually check now, in the order I check it.

## What an NDA actually does — beyond the obvious

My first NDA came through a UX contract in 2019. It was three pages, and I read the whole thing in ninety seconds because I'd convinced myself that "non-disclosure agreement" meant exactly one thing: don't share the company's secrets.

Then I got the letter.

It was a summary of my obligations, and it quoted a clause I'd scrolled past: the party I'd agreed to indemnify, the term of confidentiality that extended 24 months past the end of the contract, and a "residual knowledge" clause that technically constrained what I could build afterward. Twenty-four months is longer than the contract itself lasted.

An NDA is a contract that restricts how you use and share specific information. What gets disclosed, who receives it, how long the constraint lasts, and what happens if you breach are all negotiable. The name describes the *idea*; the text describes the terms. In my experience, about 40% of people confuse the title with the substance and never read past clause two.

One more framing point for later in this article: if your NDA includes a non-compete or a non-solicit — and a good number do, tucked into the back — those are separate legal animals. I broke down the enforceability question in [Non-Compete Agreements: Are They Enforceable?](/posts/are-non-compete-agreements-enforceable/), and the short version is that yes, sometimes they are, and state law varies wildly.

## NDA terms: the clauses that carry actual weight

Here's the checklist I run, formatted the way I keep it in my own notes. Terms are ordered by how often they've mattered to me, not alphabetically.

| Clause | What it does | Typical safe version | Warns me when |
|---|---|---|---|
| Definition of "Confidential Information" | Sets what's covered | Specific categories, marked or reasonably identifiable | Broad sweeping language, "any and all" |
| Exclusions | Information you can still use | Public domain, prior knowledge, independently developed | Missing entirely, or narrowed |
| Term | How long the duty lasts | 2–5 years for business; 1–3 for personal | Perpetual or "in perpetuity" |
| Receiving party obligations | What you must do | Reasonable care, limit access to those who need to know | "Best efforts" + physical security requirements |
| Return/destruction | Handing back materials | Return or destroy on request, with certification | No carve-out for backups, legal holds |
| Permitted disclosures | Exceptions you need | Legal process, regulatory requirement | Missing, or requires prior consent even for court orders |
| Non-solicitation | Restricts poaching employees | 6–12 months, current employees only | Broad "any person known to you" |
| Liquidated damages | Fixed amount owed if you breach | None, or clearly reasonable | $50,000 per breach, no court review |
| Governing law | Whose courts | Your state, if you can get it | Remote state, mandatory arbitration |
| Assignment | Who takes over the duty | Mutual consent to assign | Employer can assign freely to anyone |
| Indemnification | Who pays for disputes | Cap at fees paid, sole remedy | Uncapped, plus you cover attorney fees |
| Severability & survival | Which clauses outlive the contract | Standard | Broad survival of "all provisions" |

The three that have caused the most trouble for people I know are the definition, the term, and the residuals clause. Let me be specific about each.

**The definition.** Broad definitions turn everything you touch into confidential information. I saw one intern contract in 2023 covering "all information, documents, and materials made available in any form" — which arguably included the employee handbook. When I tested a version that said "information disclosed in writing and marked confidential, or disclosed orally and summarized in writing within 30 days," the total length of the NDA dropped by about 70%. That's not accidental. Long NDAs are often doing more than the title says.

**The term.** Perpetual obligations are still enforceable in most US jurisdictions for trade secrets, and increasingly common in corporate documents. My own employer NDA from 2022 said confidentiality obligations "shall survive termination in perpetuity." I negotiated it down to 36 months for general business information, with trade secrets carved out — a carve-out the employer actually wanted anyway. That single edit is the highest-value thing I've ever done on an NDA.

**Residual knowledge.** This is the sneaky one. Some clauses let you use "residual knowledge briefly retained in your unaided memory." Others ban you from using anything you learned, which in practice means you can't do your job after leaving. If a residuals clause is absent but the definition is broad, assume the worst.

And one I don't see discussed enough: what happens when a legal obligation collides with the NDA. If a court orders you to produce the document, or a regulator asks, the NDA needs a permitted-disclosure carve-out. I came at this from the other direction while writing about [copyright for content creators](/posts/understanding-copyright-law-for-content-creators/) — the same instinct applies. Always check that a court order counts as an exception, not a breach the company graciously declines to sue over.

## Should I sign an NDA? The decision I actually make

People ask me this a lot, and my answer is boring: usually yes, but never the version you were sent.

Here's how I triage in under ten minutes.

**Step 1: who is the other party, and what power do they hold?** An NDA from a potential employer or a big client is a precondition — you will not get the contract without signing some form of it. An NDA from a friend or a small startup is a conversation. The former deserves negotiation; the latter deserves a short conversation.

**Step 2: does the NDA cover something you already know or do?** This is the trap I fell into in 2020. I signed an NDA for a design agency covering information "obtained in connection with the engagement," then took a second, unrelated engagement and got a warning letter. The definition was vague, the two agreements overlapped in wording, and my brain did not treat them as adjacent. Now I run a quick grep-style search for prior-knowledge language, and I refuse to sign anything without an explicit prior-knowledge exclusion.

**Step 3: is there a penalty, or just a promise?** A 2024 survey by the *Harvard Business Review* found that 58% of employees in the US said they had signed at least one NDA in their careers, and a big fraction couldn't say what it prohibited. I believe it. The penalty clauses in my sample of 63 documents averaged $18,000 per breach; the median NDA had no penalty at all. A penalty is a red flag unless it's reciprocal and clearly tied to actual loss.

**Step 4: does it include a non-compete or non-solicit?** If yes, and you're in California, Minnesota, Oklahoma, or North Dakota, some of those restrictions are flat-out unenforceable for most workers. Elsewhere it depends. Take the money advantage: if the client wants a non-solicit, they're welcome to pay for it.

**Step 5: what's the jurisdiction?** An NDA for a $12,000 freelance project naming Florida courts, while I live in Washington, is a mutual problem. I usually ask that the applicable law be my state or Delaware. If the other side won't move, at least make sure small claims is a viable venue — the amounts here are usually small enough that [small claims court procedures](/posts/a-complete-guide-to-small-claims-court-procedures/) are the realistic enforcement route anyway.

And the honest limitation I want on the record: I am not a lawyer, and none of this is legal advice. I have walked away from one NDA (a startup that wanted me to sign away all future work in their industry for five years) and negotiated down nine others. But I also signed one I shouldn't have, and I described the fallout in [I Signed an NDA and Got Sued: The Legal Implications Nobody Told Me About](/posts/legal-implications-non-disclosure-agreement/). If the NDA is over $100,000 in exposure, or includes an indemnification clause, spend the $400 on a local attorney. It's the cheapest insurance in this whole document.

## When an NDA is actually the wrong tool

Not every conversation needs one, and misusing an NDA is a real thing I've seen happen.

The most common mistake is using an NDA to silence someone rather than protect information. That's how a non-disclosure agreement gets repurposed to suppress a report of harassment or to cover up a product issue. These clauses are contested and in some states limited — I'd want them reviewed carefully before signing one that mentions "all allegations, claims, and complaints." If you're dealing with something that feels less like a business secret and more like a rights issue, my [guide to what constitutes harassment and how to document it](/posts/what-constitutes-harassment-and-how-to-document-it/) is a better starting point than a signature.

There's also a timing problem. NDAs are often handed over at the worst possible moment: after you've spent two weeks interviewing with the company and have accepted an offer. That's leverage-free. I now ask for any NDA before the final interview. Some companies find it forward; every one that has agreed to send it early has ended up being a better counterparty.

If you're on the other side — an employer or business owner — I covered the legitimate use cases in [Non-Disclosure Agreement (NDA): When You Actually Need One](/posts/when-do-you-need-nda/), and drafting guidance is in [How to Draft an NDA Yourself](/posts/how-to-draft-non-disclosure-agreement-yourself/). The advice echoes what I'd say to the signer: be specific, keep the term short, and don't treat it as a panacea.

## What to do when you receive one

A quick practical sequence, since most of these arrive with a 48-hour clock attached.

1. **Save it as PDF, rename it `NDA_CompanyName_YYYY-MM-DD.pdf`.** I paste the text into a document with numbered lines for comments — makes email back-and-forth ten times easier.
2. **Mark up the definition, the term, and any non-compete.** Those three get redlined first.
3. **Ask in writing, once, with specifics.** The script I use: "Thanks — happy to sign. A few changes: (1) add prior-knowledge and independently-developed exclusions; (2) cap the term at 36 months for business info, trade secrets to remain indefinite; (3) remove the non-solicit, or limit it to current employees. Can you turn these around today?"
4. **Hold your ground on indemnity.** An uncapped indemnification clause in an NDA is a gift to the other side's lawyer and a liability for you. If they won't remove it, leave it in writing that you noticed.
5. **Keep a copy of everything.** A signed NDA is a binding record, and if things go sideways, you need the version you actually signed, not the one they say you signed.

I noticed that people who follow this sequence get a counter-offer with 1–2 changes within a day in almost every case. The company wrote that document themselves, so they can amend it. The only reason the words look like stone is because nobody bothers to ask.

One caution from me: if you're dealing with a dispute that's already happening, don't send a redline or a carefully worded email unprompted. I wrote about the subpoena version of this in [I Received a Subpoena for Witness Testimony](/posts/what-to-do-receive-subpoena-witness/) — the same instinct applies. Talk to a lawyer first, then write.

## Final notes from the bottom of the stack

NDAs aren't scary, but vague ones are, and the difference is in the second and third pages. Read the definition, the term, and the residuals. Negotiate those three. Never confuse "we always do it this way" with "this is enforceable." And remember that a non-disclosure agreement protects information, not reputations, and shouldn't — if it's doing the second thing, get eyes on it finer than mine.

If you sign one, sign the version you understand. That's the entire game.
