# Siesta Hour — Product Requirements Document

## Vision
Siesta Hour is a single-page static website that captures the stillness of a Mediterranean beach town during siesta: empty cobblestone streets, white-washed stucco walls, and the sense of a lone traveler wandering without destination. The site exists purely as an atmospheric experience — there is nothing to transact, log in to, or manage.

## User Personas
- **The Wanderer** — a visitor who stumbles onto the site wanting a brief moment of calm; judges it by mood, not functionality.
- **The Designer/Developer** — a peer studying the site as a reference for atmospheric, content-light web design.
- **The Recruiter/Reviewer** — someone assessing the site as a portfolio piece built in the Claude Code Bootcamp; cares about craft and polish over features.

## Feature List

Tiers below are the original product intent. Where `content-model.md` refines them — notably, the narrative text itself (Wander Intro, Story Panels, Closing) is treated as required content, with only its scroll-reveal animation remaining Should-Have — `content-model.md` is the authoritative tie-breaker.

### Must-Have (reflects static-site constraint — no backend, no database, no auth)
- Single HTML page, self-contained (inline CSS/JS plus one locally-bundled hero image, no required server calls — the optional Google Fonts request is covered under Technical Constraints)
- Full-viewport hero image evoking whitewashed streets, bougainvillea, and siesta light
- Responsive layout that holds the atmosphere on mobile and desktop
- Fast load, with the bundled hero image optimized so it doesn't undercut that goal

### Should-Have
- Subtle motion (e.g., slow parallax, fade-ins) to suggest wandering without distracting from stillness
- Ambient sound toggle (optional, user-initiated — no autoplay)
- Scroll-driven reveal of short, sparse narrative text fragments

### Nice-to-Have
- Time-of-day aware lighting shift (CSS-only, based on client clock)
- Shareable static "postcard" view (print stylesheet or downloadable image)
- Subtle easter egg (e.g., a hidden cat in a window) rewarding slow exploration

## Technical Constraints
- Static HTML/CSS/JS plus one locally-bundled image asset — no backend, database, or authentication
- Must be deployable by opening the HTML file directly or hosting on any static file server (e.g., GitHub Pages); the bundled hero image ships in the same directory as the HTML file, not referenced remotely
- No required external API calls at runtime; the Google Fonts `@import` is the only external network request and must degrade gracefully (system-font fallback) if unavailable
- The bundled hero image should be compressed/optimized to protect the page-load Success Criterion below — the current asset is a WebP export (~350KB, down from a ~2.9MB PNG source) to keep load time low without visible quality loss

## Design Standard Summary
The hero is a real sun-drenched Mediterranean street photograph: whitewashed stucco walls, deep Aegean-blue doors and shutters, and a bougainvillea-covered stone archway framing a glimpse of the sea. Terracotta pots of geraniums and lavender line a black-and-white pebble-mosaic path. Beyond the photograph, the page carries that palette through a warm cream stucco background and a single terracotta accent on its small voiced details — the clock, emphasized words, the italic cue line, and the panels' Spanish labels — while panel edges stay quiet, neutral hairlines. In dark mode it becomes the same town at night: the background deepens to blue and the terracotta accent warms to lamp-lit gold. Layout stays unhurried and sparse, mirroring the emptiness of the streets at siesta. Motion, where present, is slow and settling, never sharp or attention-grabbing. The full visual rules live in `design-standard.md`; the copy that carries this mood (field-by-field lengths, voice, and the Lede's role as the photograph's text equivalent) is specified in `content-model.md`.

## Success Criteria
- A first-time visitor can describe the mood as "quiet," "sun-drenched," or "like a siesta" without being told the theme
- Page loads and renders the full atmosphere in under 2 seconds on a typical connection
- Layout holds its composition and legibility from mobile (375px) to desktop (1920px) widths
- No console errors; no required calls to external services for the page to render correctly
