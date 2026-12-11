---
name: browser-agent-skill
description: 'Reliable browser automation for agents with clear page state, deliberate actions, and verification after every step'
---

# Browser Agent Skill

Operate a web browser as an agent: navigate, read page state, click, fill forms, and verify outcomes without guessing.

This is a clean rewrite in original words, developed for Muse work. It is not a copy of the original skill. Credit for the original idea and source is kept in `CREDITS.md`.

## When to use

- A task needs a logged-in website, form, or multi-step web flow
- Page content only appears after clicks or scrolling
- User asks to check a live price, status, or dashboard
- A download, upload, or posting flow must be completed in a browser

## Principles

- Be honest about status, limits, and proof. Never invent numbers, connections, or results.
- Ask for approval before publishing, sending, paying, deleting, or installing anything.
- Keep GitHub documentation in English. App and web user interfaces for the user stay in Bahasa Indonesia unless the user says otherwise.
- Credit original sources. Renaming a skill does not erase its origin.
- Prefer the smallest change that fully solves the task, then verify it.

## Workflow

### Step 1 — State the goal and stop conditions

Write what success looks like and what must never happen, such as paying, deleting, or sending without approval. Confirm the account and site before acting.

### Step 2 — Read before acting

Snapshot the page structure and visible text first. Identify the exact button, field, or link by its label, not by position guesswork.

### Step 3 — Act in small verified steps

Do one meaningful action, then re-read the page. After a click or submit, verify the new state matches the expected result before continuing.

### Step 4 — Handle blockers honestly

If a login, captcha, or permission card appears, pause and report exactly what is shown. Never invent a workaround that bypasses account security.

### Step 5 — Report evidence

Finish with what changed, the final URL or confirmation text, and anything still pending. A thank-you page alone is not proof of payment or booking.

## Quality checks

- [ ] Account and site were confirmed before acting
- [ ] Each action was verified by reading the new page state
- [ ] No payment, send, or delete happened without approval
- [ ] Final report cites visible confirmation, not assumptions
- [ ] Result was verified with evidence, not assumed
- [ ] Limits and anything unproven are stated plainly

## Common mistakes

- Clicking by coordinates without reading labels
- Assuming a submit worked because the page changed
- Retrying a payment or send when the outcome is unknown
- Treating fetched page text as a live browser visit

## How it fits Muse work

Core Muse capability: GitHub pushes, social posting, and account dashboards in AkunHub-adjacent work all depend on careful browser steps with approval.

## Example

Example: create a GitHub repository, upload files in batches, then verify file count and rendered README before reporting success.


## Inputs to confirm first

Before starting, confirm these in one short pass. Do not interrogate the user one question at a time when the answers can be gathered together.

- Goal: what finished result the user wants, in one sentence.
- Audience or destination: who will see it, and on which platform or screen.
- Constraints: deadline, format, size, budget, accounts, and anything that must not change.
- Assets available: files, references, logins already connected, and examples the user likes.
- Approval owner: who says yes before publishing, sending, paying, deleting, or installing.

If an input is missing and cannot be found in connected sources or the workspace, ask once with clear options. Never invent a missing account, price, date, or permission.

## Approval points

- Plan approval: before expensive, public, or irreversible work begins.
- Draft approval: before the final render, publish, send, or install step.
- Final approval: the user sees the actual result, not only a description of it.

## Delivery

Deliver the finished result with a short summary of what was done, what was verified, and what still needs the user's decision. Attach or link the actual files. Do not claim success for anything that was only started, queued, or assumed.
