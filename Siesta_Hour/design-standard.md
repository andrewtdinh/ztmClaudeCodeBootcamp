# Siesta Hour — Design Standard

> "It's siesta time and a traveler is wandering aimlessly through quiet, winding, cobble-stone streets, lined on both sides with white-washed stucco houses typical of Mediterranean beach towns." — the vibe sentence this entire document translates into pixels.

This is a reference, not a changelog: consult it before any visual decision — new component, new copy treatment, new animation — so the choice is traceable back to a rule here rather than to taste in the moment. Where today's shipped CSS drifts slightly from a rule below, that's noted inline as "current drift" rather than silently ignored.

---

## 1. Colour Palette

All colours are CSS custom properties, so every value below has a light-mode and dark-mode (`prefers-color-scheme: dark`, or `data-theme="dark"`) counterpart. Dark mode is not an inversion — it's the same town at night, so the accent hue shifts (terracotta cools into gold) rather than the page just darkening.

### Background
| Token | Light | Dark | Usage |
|---|---|---|---|
| `--surface` | `#ECE4D3` | `#182431` | Page background — the sun-bleached stucco itself |
| `--surface-raised` | `#F6EFE0` | `#213040` | Anything that sits slightly "above" the wall: story panels, the sound-toggle pill |

### Text
| Token | Light | Dark | Usage |
|---|---|---|---|
| `--text` | `#2B2420` | `#EDE4D2` | Headline, body copy — warm near-black, never pure `#000` |
| `--text-muted` | `#6B6153` | `#A9B3BE` | Lede, panel body copy, timestamps, meta labels — anything secondary |
| `--border` | `rgba(43,36,32,.16)` | `rgba(237,228,210,.14)` | Hairline dividers, card edges |
| `--rule` | `rgba(43,36,32,.22)` | `rgba(237,228,210,.2)` | Slightly stronger hairline — the Hero Photograph's top/bottom edges and the Closing's top rule |

### Accent
| Token | Light | Dark | Usage |
|---|---|---|---|
| `--accent` (= `--door` / `--sun`) | `#A8431F` (terracotta) | `#D6A857` (gold) | Emphasis: clock dot, `<em>` text, panel eyebrow labels. Swaps family entirely at night — terracotta reads as daylight brick, gold as lamp-lit warmth |
| `--accent-soft` | `#C97C4F` | `#E8C07E` | Reserved secondary accent — defined but not yet used anywhere; safe to reach for before inventing a new accent |

### Hero Photograph — no tokens
The hero is a real, locally-bundled photograph (`BougainArchOverlookingTheAegean_3.webp`), not a CSS-drawn illustration — it carries its own colour (Aegean-blue doors/shutters, bougainvillea pinks, terracotta pots) baked into the image file itself. There is no "illustration-only" token table anymore: nothing in `:root` controls the hero's colours, and it does not change between light and dark mode (one static image, both themes). **Ongoing check:** the Hero's Atmosphere Lede text must still describe this photograph accurately — it was corrected once already (a stale "red doors" line was fixed to "blue of open water" to match the actual photo) and should be re-checked any time the hero image changes.

**Rule:** never introduce a raw hex value inline. If a new component needs a colour, it maps to one of the tokens above, or — if genuinely new — gets added to this table with a light/dark pair before it's used, never as a one-off. This rule governs CSS-drawn elements only; it doesn't apply to colours baked into a bundled photograph.

---

## 2. Typography

Two families, each with a fixed job. Never swap their roles.

- **Fraunces** (serif, variable optical sizing) — the *voiced* typeface. Anything that reads like it's being said aloud: the headline, panel headings, the italic cue line, the closing line, `<em>` emphasis.
- **Work Sans** (sans-serif) — the *instrumental* typeface. Anything utilitarian: body paragraphs, the clock, the sound toggle, small-caps eyebrow labels.

### Scale
| Element | Font | Weight | Size | Line-height | Letter-spacing |
|---|---|---|---|---|---|
| H1 (Headline) | Fraunces | 900 | `clamp(2.6rem, 7vw, 5.2rem)` | 0.98 | -0.01em |
| Closing Line | Fraunces, italic | 500 | `clamp(1.3rem, 3vw, 1.8rem)` | normal | normal |
| Panel Heading (h2) | Fraunces | 600 | 1.4rem | normal | normal |
| Cue Line | Fraunces, italic | 600 | 1.4rem | normal | normal |
| Lede | Work Sans | 400 | `clamp(1.05rem, 1.6vw, 1.25rem)` | 1.6 | normal |
| Panel Body | Work Sans | 400 | 0.98rem | 1.65 | normal |
| Wander Body | Work Sans | 400 | 1.1rem | 1.75 | normal |
| Eyebrow label (panel kicker) | Work Sans | 700 | 0.72rem, uppercase | normal | 0.12em |
| Clock / Meta tags | Work Sans | 600 | 0.78–0.8rem, uppercase | normal | 0.08–0.12em |

**Relationships, stated as rules, not just numbers:**
- The headline is the only oversized element on the page — roughly 4× body size at its largest — and it is the *only* place tight/negative tracking (`-0.01em`) is allowed. Everything else uses normal or positive tracking.
- Body copy never goes below 0.98rem or above 1.25rem. If something needs to be bigger than that range, it's not body copy — move it to the Fraunces/voiced scale instead.
- Positive letter-spacing (0.08–0.12em) + uppercase is reserved exclusively for short, secondary labels (timestamps, eyebrows, meta tags) — never for a sentence, never for Fraunces.
- Line-height loosens as text gets smaller and more paragraph-like (0.98 at display scale → 1.6–1.75 for reading copy) and tightens back down for one-line labels (`normal`). Never set a line-height below 1.5 on a multi-line paragraph.

---

## 3. Spacing

**Base unit: 4px** (every token below, and both named exceptions further down, is a clean multiple of 4; the older values listed under "current drift" are not). Canonical scale — use these values and no others when adding new spacing:

| Token | Value | Usage |
|---|---|---|
| `space-1` | 8px | Tightest inline gaps (icon-to-label, e.g. the sound-toggle's dot-to-text gap) |
| `space-2` | 12px | Compact internal stack gaps (inside a story panel) |
| `space-3` | 16px | *(reserved — not yet used; default for a new component's internal gap before reaching for anything larger)* |
| `space-4` | 24px | The page's side gutter at every breakpoint (`.wrap` padding-inline) — fixed, never scales down. Also: the intended gap between grid items (the story-panel grid currently uses 20px — see drift below) |
| `space-5` | 32px | *(reserved — heading-to-following-block spacing for new components)* |
| `space-6` | 48px | Breathing room at the top/bottom edge of a content section |
| `space-7` | 64px | Spacing between major page sections |
| `space-8` | 96px | *(reserved — for a future full-bleed section needing more air than 64px gives)* |

**Two named exceptions**, reserved for the page's thresholds — where the visitor arrives and where the narrative hands off to the ending — and used in exactly these four places:
- **72px** — a full threshold: top padding before the Hero's first line (the most generous gap on the page, marking "arrival"), and bottom padding below the Story Panels (closing out the narrative before the Closing section).
- **56px** — a slightly tighter hand-off: margin above the Hero Photograph (which continues the Hero rather than starting a new beat), and top padding of the Closing, just after its hairline rule.

Don't use 56 or 72 anywhere beyond those four spots; if a future section needs a value between 48 and 96, that's what `space-8` (96px) or a new consciously-named exception is for — not an arbitrary in-between number.

**Current drift to normalize when next touched** — these values predate this table and sit off the scale:
- Story panels: padding `30px 24px 26px`; grid gap 20px (intended `space-4`, 24px); eyebrow-to-heading margin 4px.
- Wander Intro: 18px gap between the cue line and body paragraph.
- Closing: 40px bottom padding; 10px gap between the line and meta tags; 14px gap (and 14px separator margin) between meta tags.
- Sound toggle: 14px horizontal padding (12px on mobile).

They're acceptable as-is; round each to the nearest token the next time that component is edited rather than rewriting them today for their own sake. (The Wander Intro's 8px bottom padding is on the scale — `space-1` — and is deliberately small because the Story Panels' 48px top padding supplies the gap.)

**Philosophy:** the side gutter (24px) never shrinks, even on mobile — the "walls" of the street stay put at every viewport width, so the layout always feels like a narrow lane rather than a page that resizes around the visitor. Vertical rhythm is generous and uneven on purpose (72 → 56 → 64 → 48 → 72 → 56, not a flat repeating value) — it mimics walking an irregular street, not scrolling a grid.

---

## 4. Texture and Atmosphere

**There is no grain, no blur, and no multi-layer shadow on any CSS-drawn element on the page — and that's a rule, not a gap.** Siesta light is flat and hard, not soft-focus; a textured/blurred surface would read as evening fog, not noon stillness. Don't add `backdrop-filter`, noise overlays, or glassmorphism to this page under any circumstance. (This governs CSS effects only — the Hero Photograph is a real image with its own natural light and shadow baked in, which is exactly why it's a photograph and not a CSS illustration; see §1.)

- **No illustration layer anymore:** the page used to draw its own skyline — a two-stop gradient band with a slow 22s background-pan animation standing in for a horizon. That's gone; the Hero section is now a single full-bleed photograph (`object-fit:cover`, no distortion, see §5 Interactions for why it has no motion of its own). There is currently no gradient or banded-colour treatment anywhere on the page — if one is added back, it should still follow the old rule: hard, graphic colour stops, never a soft atmospheric blend.
- **Depth:** default elevation is flat — a 1px hairline border (`--border` / `--rule`) is the *only* depth cue at rest. The sole exception is the story-panel hover state, which gets one soft, large-radius, low-opacity shadow (`0 18px 34px -22px rgba(0,0,0,.35)`). Never stack multiple shadows, never use a shadow darker than `.35` alpha, never use a hard/tight shadow — it should look like the panel lifted an inch off the wall in soft daylight, not like it's floating in a dark UI.
- **Border-radius language:** every card or building-like shape on the page follows the same motif — **soft at the top, grounded at the bottom.** Story panels: 52px top corners, 6px bottom corners. Apply this same asymmetry to any new card, modal, or building-like shape: generous rounding where it meets open air, minimal rounding where it meets the ground. **Named exceptions** — small controls and markers, which aren't buildings and don't stand on the ground: the Sound Toggle is a fully rounded pill (`999px`), and the clock dot and toggle dot are circles (`50%`). The Hero Photograph is an unrounded, edge-to-edge rectangle — the motif doesn't apply to it either.

---

## 5. Interactions

**Universal rule, no exceptions:** every visual animation must have a `prefers-reduced-motion: reduce` fallback that snaps straight to the end state with no transition. This already governs all three visual effects below (feedback, arrival, ambient loop); apply it to anything new before shipping it. The audio fade is listed for timing only — it isn't visual motion, so it's exempt and runs the same under reduced motion (see `site-contract.md`).

### Timing tiers
| Tier | Duration | Easing | Used for |
|---|---|---|---|
| Feedback | 0.25s | `ease` | Story-panel hover lift — a quick, direct response to a direct action |
| Arrival | 0.9s | `ease` | Scroll reveal fade/slide-in — content settling into place, once, as it's first seen |
| Ambient loop | 1.6s | `ease-in-out` | Sound-toggle pulse — continuous, breathing motion with no start or end, running only while the toggle is on |
| Audio fade | 1.2s in / 0.8s out | linear gain ramp | Ambient sound easing in/out on toggle |

**Note:** the Hero Photograph has no motion of its own — the skyline's old 22s background-pan animation was removed along with the CSS illustration it animated. The Hero is now a static image; nothing in the "Ambient loop" tier applies to it anymore.

**The rule behind the table:** one-shot interactions (something that happens once, in response to something the visitor did or saw) use plain `ease` — they decelerate into stillness, like settling. Looping/ambient motion, which has no beginning or end, uses `ease-in-out` — it breathes symmetrically in both directions. Never use `ease-in` alone (an abrupt start reads as sharp, which the Design Standard explicitly forbids), and never use a bouncy/elastic/spring curve anywhere on this page.

### Hover philosophy
- Hover states exist **only** on elements that invite being picked up or examined — currently, only the Story Panels (lift 4px + soft shadow, as if lifting a postcard off the table).
- The Sound Toggle has **no** hover state by design — its state change is click-driven (`aria-pressed`), not hover-driven, because its meaningful state is binary (on/off), not transient.
- Static text (headline, lede, clock, meta tags, the Hero Photograph) never gets a hover treatment. If it's not interactive, it doesn't react.

### What this page's motion is never allowed to do
- No scale-bounce, shake, spin, or elastic easing — anything that calls attention to itself before the content does.
- No colour-flash or hard state changes — every colour transition that exists (none currently do outside `aria-pressed` styling) should fade, not snap.
- **No motion starts automatically on page load at all** — the one effect that used to (the skyline haze pan) is gone along with the illustration it animated. Everything that remains is triggered by scroll-into-view, hover, or a click; the sound-toggle pulse only runs after the visitor turns the toggle on.
