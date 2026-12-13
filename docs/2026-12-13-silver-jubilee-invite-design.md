# Silver Jubilee Invitation Website — Design

## Intent
A very aesthetic, mobile-first invitation website for **Sudhir & Sunayna's Silver Jubilee**
(a silver jubilee celebration — 25 years together). They host it themselves. Guests will mostly open it from a
shared link on their phones.

## Facts
- Date: Wednesday, 17 February 2027 — 6:00 PM (IST)
- Venue: Pallavi Grand Hotel — https://maps.app.goo.gl/GRFztdz3LMmxfwHc6
- Footer credit, bottom right: "made with love · RoJha Solutions"

## Goals
- Feels luxurious and calm: ivory paper, silver accents (silver jubilee), fine linework.
- Space for photos the user will provide later; easy to drop in.
- Countdown, directions, add-to-calendar.

## Non-goals
- No RSVP backend, no build tooling, no frameworks.

## Approaches
1. **Single static `index.html` + `photos/` folder (chosen)** — hostable anywhere, zero setup.
2. Framework site (React/Next) — overkill for one page.
3. Hosted page builder — loses design control.

## Design
- Opening: envelope with a silver wax seal "S&S"; tap to open, reveals the site.
- Hero: names in script, "XXV", "Celebrating 25 years of togetherness", 2002 · 2027.
- Arched portrait frame for main photo.
- Short heartfelt note from the hosts.
- Live countdown to 17 Feb 2027 18:00 IST.
- Event card: date, time, venue, Get Directions + Add to Calendar (.ics download).
- Gallery: 6 frames in an editorial staggered layout, placeholders until `photos/1.jpg`…`6.jpg` exist.
- Closing: "With love, Sudhir & Sunayna"; credit fixed in the bottom-right of the footer.
- Fonts: Pinyon Script (names), Cormorant Garamond (text), Montserrat small caps (labels).
- Scroll reveal animations; respects prefers-reduced-motion.

## Builder's calls
- Placeholder images auto-hide when the real file loads (onerror fallback).
- Years 2002–2027 inferred from "silver jubilee in 2027".

## Revision (2026-12-13) — user feedback
User rejected the ornate version: wants it soothing, minimal, highly readable, no gimmicky animation.
New direction follows common traits of top-rated minimal invitation sites (simple header, one large
photo, coordinated serif + sans pairing, calm palette, generous whitespace, no effects):
- Palette: Blush & Rose (user-chosen) — blush white #fbf5f3, deep brown-rose text #3b2a2b, dusty rose accent #94535a (all WCAG AA).
- Fonts: Cormorant Garamond (headings), Jost (body, 17px).
- No envelope, no sparkles, no scroll reveals, no ticking countdown (static "N days to go").
- Sections: header (S & S, Details, Gallery) · hero · note · details cards · 6-photo grid · footer
  with "Made with love by RoJha Solutions" bottom-right.
