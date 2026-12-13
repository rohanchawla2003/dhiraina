# Silver Jubilee Invitation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** One static, mobile-first invitation page for Sudhir & Sunayna's Silver Jubilee.

**Architecture:** Single `index.html` (inline CSS + JS) plus a `photos/` folder. No build step.

**Tech Stack:** HTML, CSS, vanilla JS, Google Fonts (Pinyon Script, Cormorant Garamond, Montserrat).

**Spec:** `docs/2026-12-13-silver-jubilee-invite-design.md`

## Global Constraints
- Date/time: 17 February 2027, 19:00 IST (`2027-02-17T19:00:00+05:30`)
- Venue: Pallavi Grand Hotel — `https://maps.app.goo.gl/GRFztdz3LMmxfwHc6`
- Footer bottom-right: "made with love · RoJha Solutions"
- Palette: ivory, silver; hosts are Sudhir & Sunayna themselves.

## Review Focus
- Missing photos → elegant placeholder frame, no broken-image icon.
- Countdown after the event → shows a "Today we celebrate / thank you" state, not negatives.
- Small phones (320px) → no horizontal overflow.
- `prefers-reduced-motion` → no envelope/scroll animations.
- Add to Calendar → valid .ics with correct UTC time (13:30Z).

---

### Task 1: Page structure, styling, and interactions
**Files:** Create `index.html`, `photos/README.txt`
- [ ] Envelope intro, hero, arched portrait, note, countdown, event card, gallery (6 frames), closing, footer credit.
- [ ] Countdown target `2027-02-17T19:00:00+05:30`; post-event state.
- [ ] `.ics` download: DTSTART `20270217T133000Z`, 4h duration, LOCATION Pallavi Grand Hotel.
- [ ] Photo frames load `photos/hero.jpg`, `photos/1.jpg`…`6.jpg`; hide img on error.

### Task 2: Verify
- [ ] Render headless at 390px and 1440px; screenshot; check no overflow, no console errors.
