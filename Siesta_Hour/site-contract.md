# Siesta Hour — Site Contract

Static, single-page site: no forms submitting to a backend, no authentication, no database. Every behaviour described below is implemented in CSS and vanilla JavaScript only, running entirely client-side.

---

## 1. Page Structure

Sections in page order, one sentence of purpose each.

| # | Section | Purpose |
|---|---|---|
| 0 | Document Shell | Establishes the page's identity in the browser tab and in search/share previews. |
| 1 | Hero | Delivers the mood and setting in the first full-viewport view so the atmosphere reads before any scrolling. |
| 2 | Scene Illustration | Renders the whitewashed, turquoise-doored streetscape the Hero's text describes. |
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
| Atmosphere Lede | Scene-setting paragraph | 40–70 words, present tense, 2nd person ("you"); ends on one short emphasized clause; doubles as the text equivalent for the Scene Illustration (§2) |

### 2. Scene Illustration
| Field | Description | Constraints |
|---|---|---|
| Illustration | Full-viewport decorative skyline (3 houses: turquoise doors, windows, terracotta flower boxes) | `aria-hidden="true"`, no `alt` text of its own — meaning conveyed via the Hero's Atmosphere Lede instead |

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
| Time Stamp | Panel's moment in the afternoon | `H:MM AM/PM`, ascending order across the 3 panels |
| Theme Label (local-language) | Short title, e.g. "La Hora" | 2 words max |
| Title (English) | Panel heading | 2–3 words |
| Body Paragraph | Vignette text | 30–45 words, same tone as other narrative fields |

### 6. Closing
| Field | Description | Constraints |
|---|---|---|
| Closing Line | Final atmospheric statement | 1 sentence, ≤ 15 words |
| Meta Tags (×3) | Small flavor labels, e.g. "Town unnamed" | 2–4 words each, deadpan/wry tone |

---

## 3. Behaviour Spec

### Navigation behaviour
- No nav bar, menu, or internal anchor links. The page is one continuous scroll with a single entry point; there is no routing and nothing to navigate to.
- The only persistent, non-scrolling control is the Sound Toggle (`position:fixed`, top-right), which stays visible and clickable at every scroll position and screen size.
- No forms and no submit actions exist anywhere on the page.

### Scroll behaviour
- Standard vertical document scroll — no scroll-jacking, scroll-snap, or custom scrollbars.
- Every section below the Hero/Illustration (Wander Intro's two lines, all 3 Story Panels, and the Closing line + meta tags) is marked for scroll reveal: each starts at `opacity:0`, offset 14px down, and fades/slides into place over 0.9s ease the first time it crosses 20% into the viewport (one shared `IntersectionObserver`, threshold 0.2). Each element reveals once and is not re-hidden on scrolling back up.
- If `prefers-reduced-motion: reduce` is set, or `IntersectionObserver` is unsupported, all reveal content renders fully visible immediately, with no transition.
- Independent of scroll position, the Scene Illustration's sky/ground gradient drifts slowly side to side on a continuous 22s ease-in-out alternating loop; this is suppressed entirely under reduced motion.

### Hover states by element type
- **Story Panel** (`.panel`): lifts 4px and gains a soft drop shadow on hover, transitioning over 0.25s ease. Suppressed under reduced motion (no lift, no shadow change).
- **Sound Toggle**: no dedicated hover treatment beyond the default pointer cursor; its visual state is driven by pressed/unpressed (`aria-pressed`), not by hover.
- **Headline, body text, illustration**: no hover interaction.

### Mobile layout changes
- At viewport ≤ 760px: the Scene Illustration's 3-column house grid and the Story Panels' 3-column grid both collapse to a single stacked column.
- At viewport ≤ 600px: the Sound Toggle shrinks (reduced padding/font-size) and sits closer to the corner (12px inset instead of 20px).
- Headline and Lede type scale continuously via `clamp()` rather than snapping at breakpoints, holding legibility down to a 375px-wide viewport.
- No content is hidden, reordered, or removed on mobile — only column counts, spacing, and type size change.

### Transitions and animations (full catalogue)
| Animation | Duration / easing | Trigger | Reduced-motion behaviour |
|---|---|---|---|
| Skyline haze pan | 22s ease-in-out, infinite alternate | Continuous, scroll-independent | Disabled — background stays static |
| Scroll reveal fade/slide-in | 0.9s ease | First viewport intersection (20% threshold), once per element | Disabled — content shown immediately, fully visible |
| Story Panel hover lift | 0.25s ease | Mouse hover | Disabled — no lift/shadow on hover |
| Sound Toggle active-dot pulse | 1.6s ease-in-out, infinite | While toggle is in the "on" state | Disabled — dot stays static while on |
| Ambient audio fade (gain ramp, not CSS) | 1.2s in / 0.8s out | Sound Toggle click (play/pause) | Unaffected — audio fade is not a visual motion cue |
