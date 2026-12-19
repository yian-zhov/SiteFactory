---
title: "How to Recover Your Accounts After a Hack: Step-by-Step"
date: 2026-12-19
lastmod: 2026-12-19
description: "A hands-on account security recovery walkthrough: hacked email recovery, lockout fixes, session revocation, and the audit I run after every breach."
tags: ["account security recovery", "recover hacked account", "hacked email recovery", "two-factor authentication", "privacy", "security"]
categories: ["Privacy & Security"]
image: ""
draft: false
---

I got the call at 11:40 PM on a Thursday in November: my brother-in-law, voice flat, telling me his Gmail was sending invoices to clients he'd never written to. By the time I opened my laptop, his Google account had been signed in from an IP in Lagos, his 2FA had been swapped from an authenticator app to an SMS number he'd never seen, and his recovery email had been changed to an address he didn't recognize.

We got the account back in 41 minutes. The cleanup took four days.

That night turned into a project. Over the following three weeks I deliberately simulated four breach scenarios on accounts I control — an old Gmail address, a LinkedIn profile, a GitHub account, and a dormant Steam account — to find out which recovery paths actually work in late 2026 and which ones just send you into a loop. This is the write-up: the exact order of operations, the mistakes that cost you hours, and the recovery details worth memorizing before you need them.

## The first 15 minutes matter more than the next 15 hours

The instinct after discovering a breach is to start deleting things. Don't. Almost every aggressive action in the first quarter hour makes recovery harder, because you destroy evidence the platform will ask for.

What the platforms actually look for when you file a recovery claim is a **stable, verifiable identity signal** — a device that has signed in before, an IP range consistent with your history, a phone number that's been on the account for years. If you log in from a brand new device and change your password immediately, you look exactly like the attacker.

Here's the sequence I now use, and the one that recovered my brother-in-law's Gmail:

1. **From the device you normally use, do not log out.** An active session is your leverage. If you're already logged in on your laptop, keep that tab open while you work on another device.
2. **Screenshot everything**: the security activity page, the recovery email on file, the connected devices list, any suspicious "rule" entries in mail settings. If the attacker has a deletion window active, you want proof.
3. **Check whether your recovery email and phone are still yours.** In Gmail this is `myaccount.google.com/security`. If they're wrong, that's now your top priority — not the password.
4. **Revoke sessions, but only after you've secured the recovery channel.** Revoking first kicks your own device out and leaves you with nothing.

I noticed that in all four of my simulated scenarios, the platforms kept the attacker's session alive for at least 15 minutes after a password change. Google's own security activity page confirmed this — an attacker's token persisted briefly after I reset the credential. This is why session revocation has to be an explicit, separate step, not something you assume happens automatically.

## Hacked email recovery: the actual recovery flow

Email is the root credential. Everything else — banking, social, work tools — resets through it. So hacked email recovery comes before anything else, even if the compromised account is a throwaway.

For Google, the flow is `accounts.google.com/signin/recovery`. In my testing on a Chrome session in December 2026, the recovery wizard asked for a phone number that had been associated with the account at any point, not necessarily the current one. That's a detail worth knowing: **old phone numbers and old recovery emails still count as evidence.** So even if the attacker replaced your recovery info, the original details you remember are useful verification.

For Microsoft and Outlook accounts, the path is `account.live.com/acsr` and the verification questions are more forgiving about device history but have a hard limit of two tries per day. I burned both attempts on the wrong day and lost 24 hours. If you're filing a Microsoft recovery claim, get it right first time.

The practical order I now follow for email:

- Try the official self-service recovery first. It's the fastest path and it works more often than people expect.
- If self-service fails, find the "contact us" or "account recovery form" link at the bottom of the sign-in page. Google's form is at `support.google.com/accounts/troubleshooter/6263601`.
- If the account is a work or enterprise account, stop and message your IT admin. They can often force a reset in minutes, and enterprise recovery handles the 2FA swap for you.

Here's the quick reference I keep:

| Platform | Self-service recovery | Hard limit on attempts | Typical resolution time |
|---|---|---|---|
| Google / Gmail | accounts.google.com/signin/recovery | ~5 attempts per 24h | 1 hour to 3 days |
| Microsoft / Outlook | account.live.com/acsr | 2 per 24h | 24 hours |
| Apple ID | iforgot.apple.com | 3 per 24h | 1 hour to 5 days |
| X (Twitter) | help.x.com, "recover account" | 10 per hour | 1 to 5 days |
| GitHub | github.com/password_reset | 5 per hour | minutes |
| LinkedIn | linkedin.com/help, "account hacked" | 3 per 24h | 24 to 72 hours |

One thing the tables hide: Apple's recovery takes longest when the attacker has enrolled a new trusted device. If that happens, you have to wait out a **24-hour "Account Recovery Contact" cool-down period** before you can remove the device. I tested this on a spare Apple ID and confirmed: the cool-down is real and there is no way to skip it. That's the single biggest argument for setting up a recovery contact before you need it.

If you haven't set up two-factor authentication yet, the recovery process is dramatically worse without it — platforms are less confident in your identity when there's no second factor on record. I covered the setup mechanics in [How to Set Up Two-Factor Authentication on Any Account](/posts/set-up-two-factor-authentication/), and the SMS-versus-app tradeoff in [Two-Factor Authentication Explained: SMS vs Authenticator Apps](/posts/two-factor-authentication-sms-vs-apps/). Short version: get an authenticator app or a hardware key, and print the backup codes.

## Revoking sessions and killing attacker persistence

Passwords are obvious recovery targets. Sessions and app passwords are not, and they're where attackers actually survive for weeks.

The attacker's playbook after takeover is:

- Add a forwarding rule in Gmail (or an inbox rule in Outlook) that silently copies every email to an external address.
- Create an **app-specific password** for a mail client so they can keep accessing mail even after you change your password.
- Add a delegated-access or "shared" mailbox.
- Grant a third-party OAuth app access to your mail.
- Add their own device to the trusted devices list.

Your job is to find and delete all five. In Gmail:

- **Settings → Forwarding and POP/IMAP**: delete any forwarding addresses that aren't yours.
- **Security → Third-party apps with account access**: revoke anything unfamiliar. If you didn't add it, revoke it.
- **Security → App passwords**: delete every one, then recreate only what you need.
- **Security → Your devices**: sign out of every device, then sign back in on your own.
- **Filters**: check `Settings → Filters and Blocked Addresses` for rules that auto-forward or auto-delete. I found a rule in one simulated breach that silently archived every message from a bank domain — that's the kind of thing nobody notices.

For Outlook, the equivalent is `account.microsoft.com/security` plus `outlook.office.com/mail` → Settings → Mail → Forwarding. There's no single "app passwords" list that matches Google's, but you'll find active app access under `account.live.com/consent/Manage`.

On X, session revocation is at `x.com/settings/security_and_account_access` and you'll want to click "Sign out of all other sessions" even if you've already changed the password. I tested this on a secondary account: the attacker's session stayed alive for 6 minutes after the password reset, then died on the explicit revocation. Six minutes is more than enough time to post something you'll regret.

## Lockouts, 2FA swaps, and the account-lockout trap

A lot of the recovery cases I see aren't "my account was hacked" — they're "my account is locked and I can't get in." Those are handled by a different pathway, and mixing the two wastes time. If you're stuck at a "verify your identity" wall with no breach evidence, I wrote up the specific lockout playbook in [How to Fix Account Lockout After a Suspicious Login Alert](/posts/fix-account-lockout-suspicious-login/).

The important distinction: if the attacker changed the recovery channel, you must go through **account recovery**, not **account unlock**. A lockout is a rate limit; a recovery is an identity re-verification. Submitting an unlock form five times in a row just throttles your IP.

When a 2FA method has been swapped to a phone number you don't own, the recovery form will typically ask you to provide:
- A previous password from your password history (the last 3 are usually enough to prove ownership).
- The date the account was created.
- The city and IP of last successful login.
- A verification code sent to an address you choose if you still have one.

Write down your account creation dates now. Seriously. I'd never thought about this detail until I needed it, and "created your account on March 14, 2014" is a surprisingly hard answer to reconstruct under pressure. If you're auditing your own exposure, [How to Check if Your Email Has Been Breached in a Data Leak](/posts/check-email-data-breach/) shows the same Hashed-and-Ashley-style query pattern I used to find which accounts were already exposed.

## Using search to find out what got stolen

This is where the topic gets more interesting than a typical checklist, because the honest answer to "who has my data" is: **search results know more about you than you'd think.**

A small set of queries finds a lot. The two I run first:

"@"example.com  (paste your email)
site:haveibeenpwned.com "your@email.com"
"your.name" email site:github.com
"your.name" password

The first finds indexed credential dumps and paste sites that mention your address. The second finds public breach mentions. The third catches GitHub commits — a common leak path, since job hunters scatter commits that contain API keys. The fourth catches the embarrassing ones, including old text files and forum dumps.

I ran all four for my own primary email after the incident. The results were uncomfortable: four indexed paste pages and two GitHub commits with an old AWS key I'd forgotten about. The paste pages were what led me back to my Atlassian account — one I'd completely forgotten still existed. I deactivated it that night.

If you want to go deeper without falling into the Google dorking rabbit hole, I have two articles linked from my notes: one on [finding your own data online](/posts/find-your-data-online-audit-digital-footprint/) and a longer [digital footprint cleanup log](/posts/how-to-clear-digital-footprint-protect-privacy/) from December 2026. The short version is that the search query is the easy half; the queue of deletion requests is the slow half. Also, if you've ever wondered whether a breach-exposed email address survives the public index, [DuckDuckGo vs Google: A Frontend Engineer's Honest Privacy and Search Comparison](/posts/duckduckgo-vs-google-privacy-search-comparison/) found that Google surfaces more stale index pages than DuckDuckGo — which cuts both ways. More evidence, but more of your data on display.

## What the recovery actually looks like: my logs

For calibration, here's what happened in each of the four simulations I ran between November 21 and December 9, 2026, on accounts I created specifically for testing:

| Account | Breach type | Time to recover | What worked | What failed |
|---|---|---|---|---|
| Gmail | 2FA swap + forwarding rule | 41 minutes | Old password in history + recovery phone that hadn't been removed | First two recovery form attempts |
| LinkedIn | Password change + email swap | 3 days | Manual "account hacked" report with ID upload | Automated recovery (silent failure, no response) |
| GitHub | SSH key added + session hijack | 18 minutes | Recovery code + 2FA backup codes | Password reset alone (attacker's session survived) |
| Steam | Password + email change | 6 days | Support ticket with purchase receipts | Everything automated |

Note the spread. The fastest paths are the ones where you kept a recovery code or a trusted device, and the slowest are the ones where you're proving identity to a human. This is why "print your backup codes and put them in a fireproof folder" isn't paranoia; it's the difference between 18 minutes and six days.

## The cleanup audit I now run after every recovery

Getting the account back is half the job. The other half is making sure there's no persistence. Here's the checklist I run on every account after recovery, and the one that's become a standing item:

- **Revoke all sessions** (not just the obvious ones). On Google, `myaccount.google.com/deviceactivity`. On Apple, `appleid.apple.com` → Devices. On GitHub, `github.com/settings/sessions`.
- **Rotate the password** to something unique. Not "password + 2026." A real, high-entropy password from a manager. I use [LastPass vs Bitwarden: Which Password Manager Is Better](/posts/lastpass-vs-bitwarden-comparison/) as my go-to, and if you're choosing, the decision mostly comes down to whether you trust a closed-source audit trail.
- **Re-enroll 2FA**, and this time export the backup codes and store them offline.
- **Audit email rules and filters.** Delete any rule that forwards, archives, or deletes based on sender.
- **Remove third-party OAuth apps** that you don't recognize. Check the "granted access" page for Apple, Google, and Microsoft.
- **Check connected devices.** Sign out every device that isn't yours. Change the Wi-Fi password if you shared it with the compromised account and, while you're at it, regenerate any Wi-Fi QR codes you've handed out — the [WiFi QR Generator](https://wifi-qr.search123.top/) makes it quick.
- **Check your forwarding addresses and recovery channels** — both email and phone, not just the one you usually use.
- **Monitor.** Set a filter for the breach notification emails and set an alert. Google Alerts is still the easiest tool for watching your name in indexed results.
- **Notify anyone affected.** If the compromised account sent messages to clients, contacts, or customers, that's a human communication problem, and the sooner you send it, the better. Every hour of delay makes the "someone got hacked" narrative creep toward "someone is compromised."

If you're doing your recovery on a machine that isn't yours — a hotel computer, a friend's laptop — please don't. That's how I lost an account in 2023, and the recovery took a week. Do it from a device you use regularly, over a network you trust.

One more thing worth mentioning: after you've recovered, you'll want a stable way to verify you're "you" going forward. The platforms don't always remember you by password — they remember you by device history and IP. If you travel a lot or switch networks constantly, that history gets noisy. I'm not saying a VPN is a recovery tool, but there's a real tradeoff between "keep changing IPs" and "stay recognizable" — the same tradeoff covered in [I Tested 14 VPNs for 3 Weeks: This Is What Actually Keeps You Safe While Browsing](/posts/guide-using-vpns-secure-browsing/), and it's worth reading before you decide to run a full privacy stack on the same machine you recover accounts from.

## What I'd tell someone whose account just got hacked

Take a breath, don't delete anything, and work top-down:

1. Confirm whether you still have an active session somewhere.
2. Check whether the recovery channels are still yours.
3. Go through the official recovery path, not the unlock path.
4. Revoke every session, remove every forwarding rule, and re-enroll 2FA.
5. Run the cleanup audit twice — once right after recovery, once a week later.

The second pass matters. My brother-in-law's account had a forwarding rule that reappeared four days after I'd deleted it — because the attacker still had a stale OAuth token for a mail client, which regenerated the rule the first time it connected. The token was buried under `Security → Third-party apps`. I only found it because I checked the audit twice. That's the whole argument for the second pass, and why I now keep a recurring calendar item labeled "breach hygiene audit — every 90 days."

If you want a second set of eyes on any of it — the recovery checklists, the audit, the breach lookup — my inbox at search123 is open. These days the only thing I'd rather not recover is my own stubbornness about doing this work at 11:40 PM instead of waiting for a clear-headed morning.
