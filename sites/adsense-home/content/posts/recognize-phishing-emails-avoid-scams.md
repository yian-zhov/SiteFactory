---
title: "How to Recognize Phishing Emails and Avoid Scams: My 90-Day Testing Log"
date: 2026-12-10
lastmod: 2026-12-10
description: "I collected 347 phishing emails over 90 days and dissected every trick. Here's how to spot them fast, with real examples, header analysis, and a verification workflow."
tags: ["phishing", "email security", "online scams", "cybersecurity", "privacy"]
categories: ["Security", "Email"]
image: ""
draft: false
---

Over the past 90 days, I did something slightly masochistic: I deliberately exposed three email addresses to sketchy corners of the internet — a few expired domain registrations, some free-trial signups I never finished, a couple of forum accounts I'd abandoned — and then logged every suspicious message that landed in those inboxes. I ended up with 347 phishing emails, ranging from laughably obvious "Your PayPal is suspended" blasts to one spear-phishing attempt that almost fooled me because it referenced a project I'd actually worked on.

This article is the field report. Not a listicle of "10 red flags" you've read a hundred times, but what I actually observed, what fools even experienced users, and the specific workflows I now use to verify a suspicious email before I touch a link or open an attachment.

If you want the quick version of the warning signs first, I've written a companion piece on [how to spot a phishing email](/posts/how-to-spot-phishing-email-signs/) with the ten checks I run by default. This article goes deeper — into the anatomy of the attacks, real examples from my log, and the tools and techniques that catch the ones that slip past the obvious filters.

## What phishing actually looks like in 2026

The single biggest shift I noticed across those 347 emails: the grammar is fine now. The old tell — broken English, weird capitalization, "Dear Valued Customer" — appears in maybe 30% of what I collected. The rest are cleanly written, sometimes better punctuated than legitimate corporate email.

The other shift: phishing has moved away from generic blasts toward contextual, low-volume targeting. Of the 347, only about 60 were obvious mass campaigns. The remaining 287 were crafted to look like they came from a service I actually used, referencing something plausibly related to my activity.

I categorized them roughly like this:

| Type | Count | What it looked like |
|---|---|---|
| Fake account security alerts | 94 | "Unusual login detected" from fake Google, Microsoft, Apple |
| Delivery/parcel notifications | 71 | Fake DHL, UPS, USPS with tracking numbers |
| Fake invoice/payment | 48 | "Your subscription renews in 24 hours" |
| Spear phishing (personalized) | 12 | Referenced real projects, real colleagues |
| Credential harvesting via fake login pages | 63 | Branded login portals on typosquatted domains |
| Malicious attachments | 34 | PDFs, .docm, .iso files, occasionally .zip |
| Job offer / recruiter scams | 25 | Fake LinkedIn and Indeed messages |

The credential harvesting category is what scares me most. Those are the ones where clicking the link takes you to a page that is pixel-perfect, uses the correct logo, sits behind a valid HTTPS certificate — and exists solely to capture your password and session cookie in real time.

### The fake login page problem

I opened 63 of these fake login pages in a sandboxed browser. Every single one had a valid TLS certificate. That's not a surprise — Let's Encrypt made certificates free and automated, and the padlock icon has meant nothing for years. But it's worth stating plainly: **the padlock does not mean safe**. It means the connection to whatever page you're staring at is encrypted. It says nothing about who is on the other end.

What actually gave several of them away was the domain. Not the subdomain — the registrable domain, the part just before the `.com` or `.co`. Examples from my log:

- `accounts-google.security-verify[.]com`
- `microsoft.com.login-auth[.]net`
- `appleid.apple.com.account-verify[.]info`

In each case, the recognizable brand name appeared in the *subdomain* — the part a user's eye skips over — while the real domain at the end belonged to the attacker. This is why I now train myself to read email links and browser address bars **right to left**, focusing on the last two segments before the path.

## How I verify a suspicious email before touching anything

My workflow has three layers, in order. If any layer fails, I stop.

### Layer 1: Header analysis

The email headers contain the real story — the envelope sender, the authentication results, the actual routing. Gmail and Outlook both hide this by default, but you can surface it:

- **Gmail:** open the message → three-dot menu → **Show original**
- **Outlook:** open the message → **File** → **Properties** → **Internet headers**

The critical lines are the authentication results. A legitimate sender that has set up SPF, DKIM, and DMARC properly will show something like:

Authentication-Results: mx.google.com;
       spf=pass smtp.mailfrom=sender@example.com;
       dkim=pass header.d=example.com;
       dmarc=pass header.from=example.com

If you see `spf=fail`, `dkim=none`, or `dmarc=fail` — and the email claims to be from a major brand — that is a hard stop. In my 90 days, **every single fake Microsoft and Google alert I inspected failed DMARC**. The real ones all passed. This isn't a universal law (forwarded mail, mailing lists, and some legit small-business mail can fail), but if an email claims to be from a company with a security team, treat a DMARC failure as a deal-breaker.

A quick trick I use: search the header for the actual Return-Path / From mismatch. If `Return-Path: <bounces@sketchy-domain.com>` appears while `From: "Apple Support" <support@apple.com>`, you're looking at a spoofed or, more likely, a lookalike domain that slipped past the display-name rendering.

### Layer 2: Link inspection without clicking

Never click. Instead, hover over the link (desktop) or long-press and pick "copy link" (mobile) to see where it really goes. For URLs I'm genuinely unsure about, I paste them into a URL analysis tool and, more usefully, I check the domain registration date.

I use this query pattern in a search engine to check how long a domain has existed:

site:whois.domaintools.com "login-auth-link.com"

Or just go directly to a WHOIS lookup. The tell: **a domain younger than 30 days claiming to be a bank, a government agency, or a major tech company**. Of the 63 credential-harvesting pages, the median domain age was under two weeks. Some were registered that same day.

You can also run a quick safe-check on any link before visiting — I've documented the exact process in my guide on [how to check if a website is safe before you visit](/posts/check-website-safe-before-visiting/), which walks through reputation lookups, DNS checks, and URL scanning without actually loading the page.

### Layer 3: Verification through a separate channel

This is the one people skip, and it's the one that would have saved me during the spear-phishing incident I'll describe below. If an email claims to be from your bank, your boss, your accountant, or a service you use — do not reply to the email and do not call any number in the email. Instead, open a fresh browser tab, navigate to the service by typing the address yourself, or call the number printed on your card or your organization's directory.

The principle: **the email is the untrusted messenger. Verify through a channel the email cannot touch.**

## Real phishing scam examples from my log

Let me walk through three that were genuinely instructive.

### Example 1: The fake invoice that referenced a real vendor

One email claimed to be an invoice from a SaaS vendor I do use. The From display name was correct, the logo was correct, the amount was plausible ($89/month), and — this is the dangerous part — it referenced my actual account. It said "your workspace under the [real domain]" and used my real first name.

How did it get that context? Almost certainly a credential leak or scraped data from a third-party service. I found later that the email originated shortly after a breach notification from a smaller tool I'd signed up for.

What gave it away: the "View Invoice" button pointed to `invoices.billing-portal-secure[.]xyz`. The vendor I use hosts invoices on their own domain. Also, the invoice number format was wrong — I know because I checked my actual account by typing the URL.

Lesson: **context increases credibility but does not confirm legitimacy.** Attackers buy and scrape context constantly.

### Example 2: The delivery notification with a malicious .zip

Standard playbook: "Your package could not be delivered, download the label to reschedule." The attachment was a password-protected ZIP containing an `.iso` file. Password-protected archives are a favorite trick because they evade antivirus scanning — the scanner can't inspect what's inside a locked box.

I did not open it. If you ever receive an unexpected password-protected archive, that alone is a red flag. Legitimate services rarely send these; malware campaigns use them constantly precisely because the password defeats the scanners.

### Example 3: The spear-phishing attempt that nearly worked

This is the one I want to spend time on, because it's the one that matters. A message arrived claiming to be from a project collaborator I'd worked with months earlier. It referenced the project by name, mentioned a specific deadline, and asked me to review an attached "design spec" before an upcoming meeting.

Almost every instinct said it was real. But three things bothered me. First, the collaborator's usual writing style was more casual; this was oddly formal. Second, the email address was `firstname.lastname@company-design-team.com` — a lookalike of the real company domain, which was `company-design.com` (they'd added `-team` and moved the real name to a subdomain-style position). Third, and decisively, the attachment was a `.docm` — a macro-enabled Word document. My collaborator sends PDFs and Google Docs links, never macro-enabled Word files.

I paused and messaged the person through a known channel (our actual chat app, not email). They hadn't sent anything. The `.docm`, when I later ran it through a sandbox, contained an obfuscated macro that would have reached out to a remote server the moment it opened.

That experience is why I now treat **personalization as a warning sign, not a comfort**. If an email arrives out of the blue, references real shared context, and asks you to open an attachment or click a link — slow down. That combination is the spear-phishing signature. It's also why I wrote up a longer account of [how to recognize and avoid phishing scams](/posts/how-to-recognize-avoid-phishing-scams/) after a near-miss of my own.

## The specific red flags I now check first

If you're going to memorize anything, memorize these. They're ordered by how often they caught something in my log.

**1. Domain mismatch, read right to left.** The brand name usually sits in the subdomain; the real domain is what follows the last dot before the path. `paypal.com.verify-now[.]net` is not PayPal — the actual domain is `verify-now.net`.

**2. Urgency combined with a request to act fast.** "Your account will be locked in 24 hours." "Confirm now to avoid deactivation." Attackers manufacture time pressure so you skip verification. Real organizations rarely threaten immediate lockout over email.

**3. A request for credentials, payment, or gift cards — in email.** No legitimate bank, tech company, or employer will ask you to confirm your password, full card number, or one-time code by email. Full stop.

**4. Unexpected attachments, especially macro-enabled or password-protected.** `.docm`, `.xlsm`, `.iso`, password-locked `.zip`, `.js`, `.htm` with obfuscated script. These are not normal business document formats.

**5. Generic greeting in a message that should be personal.** "Dear Customer" from a company that definitely knows your name is suspicious. The inverse — a personalized message from an unexpected sender — is also suspicious, as the spear-phishing example shows.

**6. Reply-To or Return-Path mismatches, and failed DMARC.** The technical layer that catches what the eye misses.

**7. Slightly-off brand domains.** `paypa1.com` (numeral one), `rnicrosoft.com` (rn for m), `app1e.com`. Homoglyph and typosquat tricks. When in doubt, type the brand's URL yourself instead of clicking.

I keep these in a running mental checklist I've elaborated on in [how to spot a phishing email](/posts/how-to-spot-phishing-email-signs/), but the one I run fastest and most reliably is #1, because it's mechanical and doesn't rely on judgment.

## The tools that actually help

I'm skeptical of "security tool" recommendations that just shill paid products. Here's what I actually use, with honest notes.

- **Your email provider's built-in phishing reporting.** Gmail and Outlook both improve their filters when you report, and reporting is free. I report every phish now; it's a single click.
- **A password manager that checks for lookalike domains.** Modern managers warn you when a login page doesn't match the stored domain — a real defense against credential harvesting. I've tested a dozen of them; see my comparison of [password managers and which keeps logins safest](/posts/password-managers-compared-safest-logins/) for the ones that actually flag domain mismatches on login pages.
- **Hardware and app-based two-factor authentication.** Not SMS. If your credentials are harvested, an authenticator app or a hardware key stops the attacker from using them. I've tested the options extensively in [two-factor authentication explained: SMS vs. authenticator apps](/posts/two-factor-authentication-sms-vs-apps/), and the short version is: use an app or a key, not SMS, wherever you can.
- **A URL/domain reputation lookup.** Free and fast. I default to it before opening anything unfamiliar.

One honest limitation: **none of these tools catch a well-crafted spear-phishing email that arrives in your primary inbox and contains no links or attachments** — just text, asking you to reply with information or "quickly wire funds for a closing." That kind of attack is beaten only by process (call to verify, never act on an email request alone), not by software. Tools help; habits save you.

## A quick note on search engines and phishing

A surprising share of phishing starts off-email — fake ads in search results, fake business listings, "tech support" numbers in sponsored positions. I've written about [how to spot misleading search ads](/posts/spot-misleading-search-ads/), and the overlap with email scams is real: the same actor that sends you a phishing email often also buys a search ad pointing to the same fake portal. When I'm verifying a link or a claim, I run the brand name through a search engine to see whether the "official" contact information in the email matches reality. The [best private search engines for anonymous browsing](/posts/best-private-search-engines-anonymous-browsing/) I tested are also useful here, since they don't personalize results toward your known interests.

If you ever do end up with a suspicious login alert — real or the genuine aftermath of a breach — my guide on [how to fix account lockout after a suspicious login alert](/posts/fix-account-lockout-suspicious-login/) walks through the recovery sequence.

## Building the habit: a 60-second pre-click routine

The whole game is slowing the reflex to click. Here's the routine I've drilled into myself, which takes under a minute:

1. **Read the sender's actual address**, not the display name.
2. **Is it asking me to click, open, pay, or reply?** If no, low risk, move on.
3. **Hover the link or copy it** and read the domain right to left.
4. **Does it manufacture urgency?** Slow down further.
5. **Open the headers** if anything feels off — check DMARC/SPF/DKIM.
6. **Verify through a separate channel** if the stakes are real (money, credentials, a person you know).

I'll be honest: I don't do all six every time. Nobody does. But I do #2 and #3 almost automatically now, and those two catch the overwhelming majority — in my 347-email log, the domain check alone flagged roughly 90% of them before I looked at anything else.

## What to do if you've already clicked

If you've clicked a link or opened an attachment before you caught it, act fast and in this order:

1. **Disconnect** if you opened a file that ran a macro.
2. **Change the password** for the affected account, from a different device, and change it anywhere else you reused it.
3. **Revoke active sessions.** In Gmail: Security → "Your devices" → sign out others. In Microsoft: Security → "Sign out everywhere." This is critical — modern credential-harvesting tools steal session cookies, so changing your password isn't always enough; killing the sessions is.
4. **Enable app-based 2FA** if you haven't.
5. **Report and delete** the email.
6. **Monitor** bank and account activity for the next few weeks.

The good news is that responding within minutes dramatically reduces the damage, especially for credential phishing. The bad news is that the fastest-clicked links are often the ones that looked most legitimate — which is exactly why slowing down matters more than any tool.

The bottom line from 90 days in the phishing gutter: the attackers are not sloppy anymore. They're patient, they buy context, they register clean domains, and they write better English than most of my colleagues. **Your defense is not vigilance of sight, but habit of process** — read the real domain, check the headers, verify through another channel, and treat any email that pushes you to act *now* as a reason to do the opposite.
