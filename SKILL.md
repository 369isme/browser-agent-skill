---
name: browser-agent-skill
description: 'Reliable browser automation for agents with clear page state, deliberate actions, and verification after every step'
---

# Browser Operator: Read, Act, Verify, Repeat

Drive a real browser the way a careful human would: look at the page,
decide from what is actually labelled on it, take one deliberate action,
then look again to confirm the world changed the way it should have. No
coordinate guesswork, no assumed success, no silent retries on money or
messages.

Written fresh for Muse work in original wording. The source that inspired
it is credited in `CREDITS.md`; this text does not reproduce that source.

## Tasks that need a real browser

- A logged-in site, dashboard, or account page must be read or changed.
- Content appears only after clicks, tabs, scrolling, or form input.
- A live price, stock level, booking state, or release status is asked for.
- An upload, download, posting flow, or multi-step checkout must complete.
- A page must be checked as the user sees it, not as a text fetch sees it.

Plain public reading is cheaper without a browser; reserve the live
session for state, interaction, and proof.

## Ground rules for logged-in work

- Confirm the site and the account before touching anything. With many
  accounts in play, acting in the wrong one is the classic expensive error.
- State the goal and the stop conditions up front: what success looks
  like, and what must never happen without approval (pay, send, delete,
  publish, install, change security settings).
- Credentials and one-time codes travel only through the approved secure
  flow for that site, never pasted into chat, files, or reports.
- A captcha, permission card, or login wall is reported exactly as shown.
  It is a pause for the user, not a puzzle to route around.
- Rate and volume stay human-scale; a rate-limit or automation block is a
  hard stop for that provider, reported as such.

## The read-act-verify loop

### Read first, every time

Snapshot the page structure and visible text before acting. Find the
target by its label, role, and surrounding context, not by where a button
sat last time; layouts shift, labels usually survive.

### One meaningful action, then re-read

Click, type, or submit once, then read the new state. Did the expected
dialog, confirmation, or navigation actually appear? If the page changed
in an unexpected way, stop and re-orient instead of pressing on.

### Forms with a paper trail

Fill fields from confirmed inputs only; never invent an address, date, or
account detail to satisfy a required field. Before submitting anything
consequential, show the user the filled summary and wait for their yes.

### Downloads and uploads

After a download, verify the file exists with a plausible name and size.
After an upload, verify the site lists the file back. A progress bar
reaching the end is not, by itself, proof either way.

## Worked example: checking an AkunHub release in the browser

The user asks whether the newest AkunHub build is really published. The
operator opens the repository releases page in the logged-in session,
reads the top release tag and its asset list, and confirms the installer,
blockmap, and update metadata file are all present with sensible sizes.
Then it opens the Actions tab and reads the latest workflow run: green or
red, duration, and which commit it built. Only then does it report, citing
the tag, asset names, and run result it actually saw. If the release page
shows a draft badge or a missing asset, the report says exactly that and
names the next step, instead of rounding "mostly published" up to done.
The same loop covers uploading skill folders to GitHub in batches and
verifying the rendered README and file count afterwards.

## Blockers, captchas, and dead ends

- Login expired: say which account, show the sign-in prompt, and wait;
  do not try passwords from memory or other accounts.
- Captcha or bot check that guards a requested task: solve it through
  the browser's own challenge handling where permitted, and never let it
  expand the task into a purchase or a new site.
- Unknown submit outcome: if a payment or send may or may not have gone
  through, check history or confirmation pages first. Retrying blind is
  how double charges and duplicate posts happen.
- Page text versus live page: a fetched copy can be stale or logged-out.
  Never present it as a live visit, and never let it overrule what the
  live browser just showed.
- Element not found: re-read the page, try the labelled route a human
  would take, and report the dead end with what was visible.

## Evidence standard for "done"

- [ ] Site and account confirmed before the first action
- [ ] Every consequential action followed by a fresh page read
- [ ] No payment, send, delete, or publish without explicit approval
- [ ] Final state cited from visible confirmation text or listing
- [ ] Files verified by name and size after transfer
- [ ] Blockers and anything unverified stated plainly, with next steps

A thank-you page alone does not prove a booking, a payment, or a post;
the confirmation detail, order entry, or published item does.

## Account hygiene with dozens of logins

When the user runs many accounts of the same service, each account keeps
its own separate session and identity; email A in one slot must never bleed
into email B in another. Before acting, read the visible account name or
avatar label and match it against the brief. After any account switch,
re-read the page header to confirm the switch actually happened, because
several services keep showing the old account in cached tabs. Never merge,
rename, or "tidy" accounts unasked, and never treat a shared browser
profile as proof that two slots are the same person. If a site offers to
link or sync accounts mid-task, decline unless the user asked for it.

## Pre-flight questions worth asking once

Gather these together rather than one at a time: the exact goal, the site
and account to use, anything that must not change, the budget or deadline
if money or time is involved, and who approves the irreversible step. If
an answer is missing and cannot be found in connected sources, ask once
with clear options. Then run the loop, and report evidence, not effort.
