# Siesta Hour — Site Contract

Static, single-page site: no forms submitting to a backend, no authentication, no database. Every behaviour described below is implemented in CSS and vanilla JavaScript only, running entirely client-side. The deployable bundle is two files, not one: the HTML and one locally-bundled hero image (`BougainArchOverlookingTheAegean_3.webp`) that must ship in the same directory — this is not an external dependency, just a second file in the package. The one *external network* request the page makes is the Google Fonts `@import` (Fraunces, Work Sans); the stylesheet also declares system-font fallbacks (`serif` / `ui-sans-serif, system-ui, sans-serif`) for both, so the page still renders its full layout and stays legible if that request fails or is blocked.

---

## 1. Page Structure

Sections in page order, one sentence of purpose each.

| # | Section | Purpose |
|---|---|---|
| 0 | Document Shell | Establishes the page's identity in the browser tab and in search/share previews. |
| 1 | Hero | Delivers the mood and setting in the first full-viewport view so the atmosphere reads before any scrolling. |
| 2 | Hero Photograph | Shows a real Mediterranean street photograph — the bougainvillea archway, blue doors/shutters, and sea view the Hero's text describes. |
| 3 | Sound Toggle (global control) | Lets a visitor opt into a quiet ambient soundscape, persistently available, never playing uninvited. |
| 4 | Wander Intro | Bridges from arrival to narrative, inviting the visitor to keep scrolling. |
| 5 | Story Panels | Walks the visitor through three moments of the siesta hour, in sequence. |
| 6 | Closing | Signals the end of the page with a closing line and a few wry closing details. |

---

## 2. Content Inventory

### 0. Document Shell
| Field | Description | Constraints |
|---|---|---|
| Page Title | Browser tab title | ≤ 60 chars, no punctuation/urgency (e.g. "Siesta Hour") |
| Meta Description | Social/search preview text | ≤ 155 chars, same poetic tone as Headline |

### 1. Hero
| Field | Description | Constraints |
|---|---|---|
| Time Indicator | Small ambient clock label | Format `H:MM AM/PM`; fixed narrative value, never live-updating or tied to the visitor's actual clock |
| Headline | Primary title | 2–5 words, poetic not descriptive |
| Atmosphere Lede | Scene-setting paragraph | 40–70 words, present tense, 2nd person ("you"); ends on one short emphasized clause; doubles as the text equivalent for the Hero Photograph (§2) — must describe it accurately (e.g. the Lede's door colour must match the actual photo) |

### 2. Hero Photograph
| Field | Description | Constraints |
|---|---|---|
| Hero Photograph | Full-viewport photograph of a Mediterranean street scene (bougainvillea archway, blue doors/shutters, sea view, pebble-mosaic path) | `aria-hidden="true"`, `alt=""` — meaning conveyed via the Hero's Atmosphere Lede instead. Real locally-bundled photo (WebP), not an SVG/CSS illustration; same image in light and dark mode |

### 3. Sound Toggle
| Field | Description | Constraints |
|---|---|---|
| Toggle Label (off/on states) | Button text, e.g. "Quiet sounds" / "Hush playing" | 2–3 words per state; must never autoplay — only starts on explicit click |

### 4. Wander Intro
| Field | Description | Constraints |
|---|---|---|
| Cue Line | Short italic hook | 1 sentence, ≤ 12 words |
| Body Paragraph | Narrative continuation | 60–90 words, same voice/tense as Hero Lede |

### 5. Story Panels (fixed at exactly 3)
| Field | Description | Constraints |
|---|---|---|
| Time Stamp | Panel's moment in the afternoon | `H:MM AM/PM`, ascending order across the 3 panels, one in each siesta hour (2, 3, 4 PM) |
| Theme Label (local-language) | Short title, e.g. "La Hora" | 2 words max, Spanish; same meaning and number as the English Title |
| Title (English) | Panel heading | 2–3 words |
| Body Paragraph | Vignette text | 30–45 words, same tone as other narrative fields |

### 6. Closing
| Field | Description | Constraints |
|---|---|---|
| Closing Line | Final atmospheric statement | 1 sentence, ≤ 15 words |
| Meta Tags (×3) | Small flavor labels, e.g. "Town unnamed" | 2–5 words each, deadpan/wry tone |

---

## 3. Behaviour Spec

### Navigation behaviour
- No nav bar, menu, or internal anchor links. The page is one continuous scroll with a single entry point; there is no routing and nothing to navigate to.
- The only persistent, non-scrolling control is the Sound Toggle (`position:fixed`, top-right), which stays visible and clickable at every scroll position and screen size.
- No forms and no submit actions exist anywhere on the page.

### Scroll behaviour
- Standard vertical document scroll — no scroll-jacking, scroll-snap, or custom scrollbars.
- Every section below the Hero/Photograph (Wander Intro's two lines, all 3 Story Panels, and the Closing line + meta tags) is marked for scroll reveal: each starts at `opacity:0`, offset 14px down, and fades/slides into place over 0.9s ease the first time it crosses 20% into the viewport (one shared `IntersectionObserver`, threshold 0.2). Each element reveals once and is not re-hidden on scrolling back up.
- If `prefers-reduced-motion: reduce` is set, or `IntersectionObserver` is unsupported, all reveal content renders fully visible immediately, with no transition.
- If JavaScript is disabled or fails to run, all reveal content is likewise fully visible from the start. The hidden starting state applies only under a `reveal-ready` class that a small inline script in `<head>` adds to `<html>` when `IntersectionObserver` is available, so content is never left at `opacity:0` with nothing to reveal it. (With JS off, the Sound Toggle stays visible but does nothing — an accepted loss, since sound is opt-in and not part of the page's core atmosphere.)
- The Hero Photograph has no motion of its own — it's a static image (`object-fit:cover`, fills its container without distorting). The CSS-drawn skyline that used to pan here (140% background, 22s loop) was removed along with the illustration it animated.

### Hover states by element type
- **Story Panel** (`.panel`): lifts 4px (`translateY(-4px)`) and gains a shadow of `0 18px 34px -22px rgba(0,0,0,0.35)` on hover, transitioning over 0.25s ease. Suppressed under reduced motion (no lift, no shadow change — panel is visually static).
- **Sound Toggle** (`<button>`): no dedicated `:hover` rule. Its only visual states are pressed/unpressed, driven by `aria-pressed` on click, not hover. Cursor is `pointer`.
- **Every other element** (clock, headline, lede, wander cue/paragraph, panel time/heading/body text, closing line/meta tags, the Hero Photograph): no hover styling exists. There are no `<a>` links anywhere on the page, so link hover/focus states don't apply.

### Mobile layout changes
- At viewport ≤ 760px: the Story Panels' 3-column grid collapses to a single stacked column. (The Hero Photograph has no grid of its own anymore — it's one `<img>` that fills its container via `object-fit:cover` at every viewport width, no breakpoint-specific behaviour needed.)
- At viewport ≤ 600px: the Sound Toggle shrinks (reduced padding/font-size) and sits closer to the corner (12px inset instead of 20px).
- Headline scales via `clamp(2.6rem, 7vw, 5.2rem)` and the Lede via `clamp(1.05rem, 1.6vw, 1.25rem)` — continuous, not breakpoint-snapped — holding legibility down to a 375px-wide viewport per the PRD's Success Criteria.
- No content is hidden, reordered, or removed on mobile — only column counts, spacing, and type size change.

### Transitions and animations (full catalogue)
| Animation | Duration / easing | Trigger | Key values | Reduced-motion behaviour |
|---|---|---|---|---|
| Scroll reveal fade/slide-in | 0.9s ease | First viewport intersection (20% threshold via IntersectionObserver), once per element | `opacity 0→1`, `translateY(14px→0)` | Disabled — content shown immediately, fully visible |
| Story Panel hover lift | 0.25s ease | Mouse hover | `translateY(-4px)`; `box-shadow:0 18px 34px -22px rgba(0,0,0,.35)` | Disabled — no lift/shadow |
| Sound Toggle active-dot pulse | 1.6s ease-in-out, infinite | While toggle is in the "on" state | `scale 1→1.8`, `opacity 1→0.5` | Disabled — dot stays static while on |
| Ambient audio fade (gain ramp, not CSS) | 1.2s in / 0.8s out | Sound Toggle click (play/pause) | Linear gain ramp (Web Audio `linearRampToValueAtTime`), 0→1 on play, 1→0 on pause | Unaffected — not a visual motion cue |

### Audio composition (so two implementations sound the same)
The ambient track is synthesized, not a file — no asset to swap in means the *recipe* below is the spec:
- A continuous 60Hz sine-wave drone at gain 0.15.
- A looped white-noise buffer through a bandpass filter (frequency 3200Hz, Q 6) at gain 0.05, giving a soft hiss rather than static.
- That hiss's gain is itself modulated by a 0.15Hz LFO (depth 0.04), so it breathes slowly in and out rather than sitting at a constant level.
- Net effect: a low hum under a slow, quiet breathing texture — never a melody, beat, or recognizable "sound effect."
