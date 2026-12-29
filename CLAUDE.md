# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static website for **Grand Boulevard Apartment**, a short-term rental in Piața Română, Bucharest. Deployed on GitHub Pages at `https://grandboulevardromana.com/`.

No build step, no framework, no package manager — this is plain HTML, CSS, and vanilla JavaScript.

## Development

Open `index.html` directly in a browser, or use any local static file server:

```bash
npx serve .
# or
python -m http.server 8080
```

There are no tests, no linting configuration, and no CI pipeline.

## Architecture

Single-page site (`index.html`) with one supporting page (`privacy.html`). All styles are in `css/style.css`. All JavaScript is inline at the bottom of `index.html` in multiple `<script>` blocks, each handling a distinct concern:

- **Sticky nav scroll** — `.sticky-btn`, `.sticky-cta`, `.hero-cta` all smooth-scroll to `#book`
- **Availability calendar** — in `#book`; guests pick guests and dates, then send a prefilled WhatsApp or email request. There is no booking form
- **Photo slider** — CSS `translateX` carousel with dot navigation, prev/next buttons, keyboard arrows, touch swipe, and mouse drag
- **Lightbox** — full-screen overlay triggered by clicking slider images, supports keyboard and touch navigation
- **GDPR cookie banner** — persisted via `localStorage('cookieConsent')`
- **Terms modal** — shown via `display:block` toggle, closed with Escape key

## Key Details

- **Section IDs matter**: CTA buttons reference `#book` (not `#booking`). This was changed on 2026-03-19 — do not rename the section back.
- **Images**: All content images are in `images/content/` as `.webp` (optimised). A few legacy `.JPG`/`.png` files exist in the same folder from earlier iterations (`testing.html` references them but that file is scratch/testing only).
- **Bilingual content**: The Neighborhood and Layout sections have copy in Romanian; the rest of the page is in English. This is intentional.
- **Schema.org**: Two JSON-LD blocks in `<head>` — one `Apartment`/`VacationRental` and one `FAQPage`. Keep these in sync with any content changes to FAQ or amenities.
- **Availability data**: `.github/workflows/sync-availability.yml` runs `.github/scripts/sync-availability.mjs`, which reads a private Google Calendar (repository secret `BOOKINGS_ICAL_URL`, never commit it) and commits `availability.json` with booked dates only. Never edit that file by hand; pull before pushing. If it is missing or over 36 hours old the page asks guests to get in touch. GitHub often delays the schedule: use "Run workflow" after changing a booking.
- **Google Calendar events**: every event blocks dates. All-day events end on the last night, not the check-out day. No repeating events.
- **Prices**: 250 lei per night for 2 guests, every night including holidays. 1 guest -5%, 3 guests +15%, 4 guests +20% (`PRICE`, `GUEST_PERCENT`), rounded to whole lei. Maximum 4 guests. Babies 0–2 free and not counted; children over 2 count as adults.
- **Direct bookings only**: no longer listed on Airbnb or Booking.com. Each request is confirmed personally; do not promise instant confirmation.
- **`testing.html` and `testing.js`**: Scratch files used during development. Not linked from the live site.
