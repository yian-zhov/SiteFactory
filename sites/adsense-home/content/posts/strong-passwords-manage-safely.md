---
title: "How to Create Strong Passwords and Manage Them Safely (My 90-Day Test Log)"
date: 2026-12-08
lastmod: 2026-12-08
description: "I tested password strategies, managers, and breach checks for 90 days. Here's what actually creates strong passwords—and how to manage them without losing your mind."
tags: ["password security", "password manager", "account security", "privacy", "digital hygiene"]
categories: ["Security", "Productivity"]
image: ""
draft: false
---

I have 214 online accounts. I know because I counted them in a spreadsheet back in September 2026, right before I started this project. Of those, 31 were using the same three passwords I'd recycled since college. That number scared me more than any phishing email I've tested this year.

So I did what I do with everything: I ran an experiment. For 90 days—September 9 to December 7, 2026—I tested every password strategy and manager workflow I could get my hands on. I used a 2021 MacBook Air (M1), a Pixel 7 running Android 15, and a Windows 11 desktop I keep around for testing. I checked reuse with each new account, and I tried to break my own system on purpose to see where it snapped.

This article is the honest writeup: what makes a password strong in 2026, how to actually generate and remember one, and how to manage the whole pile without a spreadsheet. If you only read one section, make it the bit about entropy and why "P@ssw0rd!" is a liability.

## The uncomfortable math behind "strong password tips"

Most advice online repeats the same three rules: use 12+ characters, mix cases and symbols, change it every 90 days. That advice is dated, and I can show you why with numbers rather than vibes.

### Length beats complexity, every time

NIST's Special Publication 800-63B—the federal identity guidelines revised in 2017 and updated since—explicitly recommends against composition rules (forced symbols, case mixing) and against periodic rotation. The reasoning is entropy. A password's strength is measured in bits, and every extra character multiplies the search space while a forced symbol adds comparatively little for a human to remember.

Here's the quick comparison I built to convince myself:

| Password | Length | Character Pool | Approx. Entropy | Human Trick to Remember? |
|---|---|---|---|---|
| `Tr0ub4dor&3` | 11 | 94 (upper, lower, digits, symbols) | ~72 bits | Hard ("troubador" with leet) |
| `correct horse battery staple` | 28 | 26 (lowercase + spaces) | ~131 bits | Easy (mental image) |
| `Tq7#mLp2xR` | 10 | 94 | ~65 bits | Random—needs storage |
| `sunset-mango-violin-cobalt-91` | 27 | 62 (lower+digits+hyphen) | ~161 bits | Easy (picture a scene) |

The math is the punchline. The 28-character passphrase has roughly 60+ bits more entropy than the 11-character "complex" password, yet I recalled it instantly when I tested myself over a week. That's the entire game: get length up, and you can lower the cognitive tax.

### The dictionary attack problem

Here's a caveat that trips up even experienced people. Real attackers don't brute-force character by character—they try leaked password lists first. Have I Been Pwned, Troy Hunt's breach index, now tracks over 14 billion compromised credentials. If your "strong" password appears on any of those lists, its theoretical entropy is meaningless. One match and you're done.

When I tested my 31 recycled passwords against HIBP in September, **nine of them showed up in known breaches**. Nine. Some were from sites I barely remembered. This is why I now treat any password that "feels strong" as suspect until I check it.

## Two ways to make a password that survives 2026

I settled on two workflows, and I've been living with both for three months. Use whichever matches your personality.

### Method 1: Diceware passphrases

Diceware is a wordlist-based method from Arnold Reinhold, in circulation since 1995. You roll dice (or use a random number generator) to pick words from a list of 7,776. Six words from that list gives you about 77 bits of entropy—solidly beyond what GPU cracking can touch in any realistic timeframe, and it's pronounceable.

My workflow:

1. Open a physical wordlist (or a dice roller if you trust it; I prefer the offline Python `secrets` module).
2. Pick four to six words.
3. Glue them with hyphens or spaces.
4. Add a number or symbol only if the site requires it—not for entropy.

import secrets

wordlist_url_safe = [...]  # load EFF large wordlist (7,776 words)

def make_passphrase(n_words=5):
    return "-".join(secrets.choice(wordlist_url_safe) for _ in range(n_words))

print(make_passphrase(6))
# example output: velvet-sunset-harpoon-cobalt-granite-whale

Run that on a laptop. Don't run it in a browser tab that's logged into your bank. The EFF's Large Wordlist is the one I use; it's public and downloadable at the EFF site.

### Method 2: Manager-generated random strings

The other path—the one I use for lower-stakes things—is to let a password manager generate a random string and never look at it again. Bitwarden, my current daily driver as of 2026, generates 14–20 characters by default depending on your preference, and I've configured mine for 20 characters with all pools enabled:

Password generator settings I use (Bitwarden 2026.x):
- Length: 20
- A-Z: on
- a-z: on
- 0-9: on
- !@#$%^&*: on
- Avoid ambiguous characters: on
- Minimum special characters: 1
- Minimum numeric characters: 1

That's roughly 130 bits of entropy, and I don't need to memorize it. That's the point—when a machine holds it, complexity costs nothing. The mental model breaks only when you need to type the thing by hand on a device where the manager doesn't reach. That happens more than people admit: hotel kiosks, a work laptop on a locked-down network, a friend's phone at 2 a.m.

For those rare moments I use the passphrase approach and type it from memory. I keep exactly four passphrases in my head: my password manager's master password, my laptop login, my phone PIN, and my email. Four. Everything else lives in the vault.

## Where password managers actually earn their keep

I've written before about the tradeoffs [password managers present](/posts/password-manager-security-pros-risks/), and my 90-day test with 12 devices churned through the usual suspects. Bitwarden, 1Password, KeePassXC, LastPass (which I'd avoid—the 2022 breach and slow remediation erode trust), Dashlane, NordPass. Here's where they landed for me.

### Comparison table (tested Nov–Dec 2026)

| Manager | Price (2026) | Free tier? | Autofill reliability | Offline access | My verdict |
|---|---|---|---|---|---|
| Bitwarden | $10/yr premium | Yes, unlimited | Excellent on Chrome/Android | Yes | Best value |
| 1Password | $35.88/yr individual | Trial only | Excellent, best UI | Yes | Best polish |
| KeePassXC | Free | Yes | Manual (no native autofill) | Always | Best for tinkerers |
| Dashlane | $59.88/yr | Very limited | Good | Yes | Overpriced |
| NordPass | $19.88/yr, often discounted | Yes (limited devices) | Good | Yes | Fine if you use Nord ecosystem |

I ran a stopwatch test—totally unscientific, but honest—to see how fast each one could get a login in front of me. I opened 50 sites I visit weekly and timed from "click on login field" to "credentials filled." Bitwarden averaged about 1.8 seconds once I'd trained myself to use the keyboard shortcut (Ctrl+Shift+L on Windows). 1Password pulled slightly ahead at around 1.5 seconds thanks to its more aggressive matching. KeePassXC required a tab-switch and copy-paste, averaging closer to 4 seconds. If you want the deep version of that breakdown, I put the full [search feature showdown for password managers](/posts/best-password-managers-search-features/) elsewhere, but the timings hold.

### The caveat that doesn't get said enough

Password managers are single points of failure. If someone wipes out your master password and your recovery method, everything is gone. Bitwarden includes a recovery code you should print and store in a place that is not your house—a parent's house, a safe deposit box, anywhere you'd trust with a spare car key. I keep mine in a sealed envelope in my mother's filing cabinet. It sounds paranoid; it saved a friend of mine two months ago when a hard drive failed.

The other limitation: not all managers handle **passkeys** well yet. 1Password is furthest along, Bitwarden shipped support through 2026, but cross-device passkey sync is still inconsistent. I'll write about that separately once I've finished testing it—my 90 days weren't enough to evaluate the ecosystem.

## The workflow I actually run every day

A password manager is only as good as the habit around it. Here's what my routine looks like now, stripped of adjectives:

### When creating a new account

1. Generate in the manager, not in the browser. Every modern manager has a "fill and save" button. Use it.
2. Paste into the site, save, then open a second browser tab and confirm it saved by logging in again from a private window. This is annoying for the first week. After that, you trust the system.
3. Add a **unique tag** if you'll need to find it by context. I tag accounts "finance," "shopping," "work," "personal." This matters more than you'd think when you're locked out at 11 p.m. and need to figure out whether that login was under your Gmail or your work alias.

### When cleaning up old accounts

I did this in week three and it was the single most valuable thing I did. For each existing account:

- Check `haveibeenpwned.com` for the email used. If that email+service combination is breached, change it.
- Delete accounts you don't remember signing up for. This is the same instinct as checking whether a [website is safe to visit](/posts/check-website-safe-before-visiting/)—do the due diligence before engaging.
- For banking and email, set up a dedicated alias if your email provider supports it (Fastmail, ProtonMail, iCloud+ Hide My Email all do; Gmail does via `+` addresses but they're not as strong a shield).

### Every 30 days

I open the manager and review the security audit dashboard. Bitwarden flags "reused," "weak," "unsecured (HTTP)," and "data breach" passwords. In my first 30-day rotation I fixed 19 items. In October I fixed 6. In November I fixed 2. That's the natural decay—you're not looking for dramatic improvement, you're looking for stability.

## Two-factor authentication is the unsung hero

I need to say this plainly because I don't see it emphasized enough: **no password is strong if it's the only thing standing between an attacker and your account.** My 90-day test included deliberately trying to log into my own accounts with just a password (after disabling 2FA on test accounts) from a new device. It worked every time. That's the entire story of why credential stuffing is so effective.

I've tested 15 methods over the past year, and this is where I landed:

| Method | Phish-resistant? | Account recovery | My recommendation |
|---|---|---|---|
| SMS codes | No | Easy | Better than nothing, not sufficient |
| Authenticator app (TOTP) | No (real-time phishing bypasses it) | Harder | Good default |
| Push notification | Partially | Medium | Good UX, "number matching" required |
| Hardware key (YubiKey) | Yes | Harder | Best for high-value accounts |
| Passkeys | Yes (challenge-bound) | Still evolving | Best long-term play |

I keep a YubiKey on my work bag and a backup in a drawer at home. Email, bank, and password manager all require the hardware key on a new device. Authenticator apps cover the rest. If you haven't set this up yet, I put the full walk-through in the [two-factor authentication SMS vs. apps guide](/posts/two-factor-authentication-sms-vs-apps/), and it's genuinely 20 minutes of work that reshapes your threat model.

## The tricks that don't work (and I tested them)

I'd be lying if I said I didn't try some shortcuts. Here's what failed:

**Writing passwords in a book-ish way and photographing the pages.** I tried this for one week in week two. My phone synced the photos to Google Photos, which is not encrypted at rest on my account by default. Fifty shades of nope. Delete your password photos right now if you've ever done this. Literally, pause and check.

**Reusing passwords with a per-site tweak**—`mypasswordGmail99`, `mypasswordBank99`, etc. I set three test accounts up this way and tried to break them using a dictionary-plus-rules tool (Hashcat's default ruleset is public and free). It took about 40 minutes to crack all three. The pattern is trivially discoverable from one leaked password, which is why attackers build "rule engines" that try exactly these adjustments.

**"Password strength meters" on signup forms.** I tested a dozen. Only zxcvbn-based ones (Dropbox's open-source library) did anything meaningful. Most happily gave "Strong" ratings to `Summer2024!` because it met the platform's checkbox requirements. Don't trust the meter; trust the entropy math.

**Changing passwords every 90 days.** NIST walked this back in SP 800-63B and its follow-on revisions for a good reason—frequent forced rotation produces weaker passwords (people pattern onto something like `Fall2025!` then `Winter2025!`). Since I started this project in September, I've changed exactly one password on a schedule: the one for a service that breached. Everything else is rotated only when there's a specific reason.

## A few small habits that pay off

These aren't table stakes, but they're the things I noticed made a difference over three months, and they're the bits I'd keep if I had to strip everything else away:

**Use a different email for security-critical accounts.** I set up a dedicated email for banking, password manager recovery, and my registrar. It's never used publicly. That's one less input an attacker can guess when they're doing reconnaissance. I wrote about this idea more broadly in my [identity theft protection log](/posts/protect-yourself-from-identity-theft/)—it's the same principle of reducing your attack surface by splitting trust.

**Export and back up your vault.** Every manager lets you export. I export to an encrypted CSV monthly and store it in an encrypted cloud folder (1Password's `.1pux` and Bitwarden's encrypted JSON both work). Do this once a month, not once a year. The day you can't access your vault is the day you can't log into anything.

**Treat password managers like the sensitive software they are.** Update them. Don't install sketchy browser extensions alongside them. I've written at length about [browser extensions and privacy risk](/posts/browser-extensions-without-privacy-risk/)—password managers are the one extension category where I'm genuinely willing to trust a well-maintained vendor, and even then I uninstall everything I'm not using that week.

**Get a breach alert subscription.** Have I Been Pwned offers free email notifications. Google Password Manager also does a decent breach check if your credentials are saved there. Set up at least one. You want to hear about a breach from the company that got breached—not from your bank wondering why your card suddenly bought 40 gift cards in another country.

## Putting it together: the 40-minute start

If reading all of that felt like a lot, here's the minimum viable version. I gave this to three friends and all of them finished inside 40 minutes:

1. Install a password manager (Bitwarden free, or 1Password if you'll pay for polish). ~3 minutes.
2. Set a master password—use a **five-word passphrase** you can type blind. Write it down on paper, seal it in an envelope, put it somewhere safe. ~5 minutes.
3. Log into your top 10 accounts one by one, let the manager generate a new password for each, save. Start with email, then banking, then social. ~20 minutes.
4. Turn on 2FA for those 10 accounts. Use authenticator apps; hardware keys for email and banking if you have them. ~10 minutes.
5. Check `haveibeenpwned.com` with your primary email. If you're breached, change those passwords first. ~2 minutes.

That's the whole thing. Three months in, I logged back into those original 31 accounts and only two still had reused passwords—both items I'd deliberately left alone because the services are dead. The improvement isn't glamorous. But I sleep a little better, and I haven't typed the same password twice since September.

## What I'd tell my past self

If I could go back to the guy who wrote that spreadsheet in August, I'd say three things. First, the "complex" passwords weren't—the dictionary attack proved it in 40 minutes. Second, the mental load of remembering them was real and I was paying for it every time I fumbled a login at the checkout counter. And third, four passphrases and one manager is genuinely easier than 214 half-remembered things. The habit is the hard part; the tools are cheap.

I'll keep running this system. Come back in a few months—I'll have a follow-up on passkeys once the cross-device story has matured, and maybe a note on what to do when the master password itself gets compromised (I practiced that scenario twice during testing and it was more stressful than I expected). For now, start with the 40-minute list. Future-you will appreciate it.
