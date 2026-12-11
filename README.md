# Browser Operator: Read, Act, Verify, Repeat

A Muse skill for driving a real browser carefully: read the page, act on
what is actually labelled, then read again to prove the result. Built for
logged-in sites, forms, dashboards, uploads, and live status checks where
guessing is expensive.

## Send the operator when

- A task lives behind a login, a tab, a scroll, or a multi-step form.
- A live price, release status, or dashboard state must be checked as the
  user sees it, not from a stale text fetch.
- Files must be uploaded or downloaded and then verified by name and size.
- A posting, booking, or checkout flow needs a human-approved final step.

## Briefing a browser task

1. Install this folder as a skill, or paste `SKILL.md` into a Muse chat.
2. Name the site, the exact account, and what success looks like.
3. State stop conditions: what needs approval before it happens.
4. Let the operator work in read-act-verify steps and report evidence.
5. Expect blockers, captchas, and login walls reported exactly as shown.

Example prompt: "Check whether the latest AkunHub release is really
published: read the tag, asset list, and newest workflow run, then report
only what you saw."

## Safety posture

No payment, send, delete, or publish without explicit approval; credentials
and codes only through the approved secure flow; unknown submit outcomes
are investigated before any retry; rate limits are hard stops.

## Provenance

Written fresh in original wording for Muse browser work, from GitHub
publishing checks to social posting flows. `CREDITS.md` records the source
that inspired it, with attribution kept intact.

## MIT licence note

MIT — see `LICENSE`.
