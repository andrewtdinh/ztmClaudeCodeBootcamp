# Siesta Hour — Product Requirements Document

## Vision
Siesta Hour is a single-page static website that captures the stillness of a Mediterranean beach town during siesta: empty cobblestone streets, white-washed stucco walls, and the sense of a lone traveler wandering without destination. The site exists purely as an atmospheric experience — there is nothing to transact, log in to, or manage.

## User Personas
- **The Wanderer** — a visitor who stumbles onto the site wanting a brief moment of calm; judges it by mood, not functionality.
- **The Designer/Developer** — a peer studying the site as a reference for atmospheric, content-light web design.
- **The Recruiter/Reviewer** — someone assessing the site as a portfolio piece built in the Claude Code Bootcamp; cares about craft and polish over features.

## Feature List

### Must-Have (reflects static-site constraint — no backend, no database, no auth)
- Single HTML page, self-contained (inline or locally-bundled CSS/JS, no server calls)
- Full-viewport hero imagery or illustration evoking whitewashed streets and siesta light
- Responsive layout that holds the atmosphere on mobile and desktop
- Fast load with no external runtime dependencies required for core rendering

### Should-Have
- Subtle motion (e.g., slow parallax, fade-ins) to suggest wandering without distracting from stillness
- Ambient sound toggle (optional, user-initiated — no autoplay)
- Scroll-driven reveal of short, sparse narrative text fragments

### Nice-to-Have
- Time-of-day aware lighting shift (CSS-only, based on client clock)
- Shareable static "postcard" view (print stylesheet or downloadable image)
- Subtle easter egg (e.g., a hidden cat in a window) rewarding slow exploration

## Technical Constraints
- Static HTML/CSS/JS only — no backend, database, or authentication
- Must be deployable by opening the file directly or hosting on any static file server (e.g., GitHub Pages)
- No required external API calls at runtime; any third-party fonts/assets must degrade gracefully if unavailable

## Design Standard Summary
Warm, bleached-white stucco walls under harsh midday sun and deep cool shadows in narrow alleys evoke a sun-stunned Mediterranean town. Doors and window shutters are painted a weathered turquoise, with terracotta flower boxes of red and pink blooms softening the whitewash beneath each window. Typography and layout should feel unhurried and sparse, mirroring the emptiness of streets at siesta. Motion, where present, should be slow and drifting, never sharp or attention-grabbing.

## Success Criteria
- A first-time visitor can describe the mood as "quiet," "sun-drenched," or "like a siesta" without being told the theme
- Page loads and renders the full atmosphere in under 2 seconds on a typical connection
- Layout holds its composition and legibility from mobile (375px) to desktop (1920px) widths
- No console errors; no network requests required for the page to render correctly
