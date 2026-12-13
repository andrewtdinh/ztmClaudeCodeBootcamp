# Siesta Hour

## Project Identity
Siesta Hour is a single-page atmospheric website: a lone traveler wandering empty, winding cobblestone streets at siesta hour, lined with white-washed stucco houses typical of a Mediterranean beach town (the full one-line brief is in `vibe-sentence.txt`). It is a mood piece, not a product — there is nothing to transact, log in to, or manage. See `PRD.md`'s Vision section for the complete framing.

## Stack
Static single-page site. Constraints are hard, not preferences:
- **One HTML file plus one bundled image.** All markup, CSS, and JavaScript live inline in `siesta-hour.html`; the only other file is the hero photograph (`BougainArchOverlookingTheAegean_3.webp`), which must ship in the same directory — no other separate asset files.
- **No frameworks.** No React, no jQuery, no CSS framework — vanilla CSS and JavaScript only.
- **No npm, no build tools.** No `package.json`, no bundler, no compile/transpile step. Edit the HTML file directly; it runs by opening it in a browser or serving it from any static file host.
- **No backend.** No server, database, or authentication of any kind.
- The one permitted external network call is the Google Fonts `@import` — it must degrade gracefully (see `site-contract.md`).

## Supporting Documents
Each covers a different concern. Don't duplicate their content here — read the relevant one instead.

| Document | Covers | Read it when... |
|---|---|---|
| `PRD.md` | Vision, personas, Must/Should/Nice-to-Have features, technical constraints, success criteria | Deciding whether a feature belongs on this site at all, or at what priority |
| `content-model.md` | Every content field on the page, its constraints, and which PRD tier justifies it | Writing or editing any copy/text |
| `site-contract.md` | Page structure, content inventory, and the full behaviour spec (navigation, scroll, hover, mobile, animation) | Implementing or changing any interactive or behavioral detail |
| `design-standard.md` | Colour, typography, spacing, texture/atmosphere, and interaction timing | Making any visual or styling decision |
