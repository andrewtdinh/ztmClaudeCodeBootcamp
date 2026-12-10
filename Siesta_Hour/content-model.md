# Siesta Hour — Content Model

Sections listed in page order, fields kept to what's structurally necessary.

## 0. Document Shell
| Field | Description | Constraints |
|---|---|---|
| Page Title | Browser tab title | ≤ 60 chars, no punctuation/urgency (e.g. "Siesta Hour") |
| Meta Description | Social/search preview text | ≤ 155 chars, same poetic tone as Headline; no network call required to render it, so it's in scope for a self-contained page |

## 1. Hero
| Field | Description | Constraints |
|---|---|---|
| Time Indicator | Small ambient clock label | Format `H:MM AM/PM`; **fixed narrative value, never live-updating.** This field belongs to Must-Have hero content and is independent of the Nice-to-Have "time-of-day aware lighting" feature — if that feature is ever built, it drives a separate lighting/theme variable, not this text field |
| Headline | Primary title | 2–5 words, poetic not descriptive |
| Atmosphere Lede | Scene-setting paragraph | 40–70 words, present tense, 2nd person ("you"); ends on one short emphasized clause |

## 2. Scene Illustration
| Field | Description | Constraints |
|---|---|---|
| Illustration | Full-viewport decorative skyline | Marked `aria-hidden="true"`, no `alt` text of its own. Its content is not decorative-only in the accessibility sense: the Hero's **Atmosphere Lede** (§1) is the required text equivalent and must describe the same scene (whitewashed walls, siesta light, cobbled streets) so a screen-reader visitor gets the same picture without a redundant alt string on the illustration itself |

## 3. Global Control — Sound Toggle
| Field | Description | Constraints |
|---|---|---|
| Toggle Label (off/on states) | Button text, e.g. "Quiet sounds" / "Hush playing" | 2–3 words per state, must not autoplay on load |

## 4. Wander Intro

Sections 4–6 are **required Must-Have content**, not optional Should-Have flourish: the text itself has to exist for the page to read as more than a lone hero, independent of whether the scroll-reveal *animation* (the actual Should-Have item) ships. The reveal is a presentation detail layered on top of content that must be there regardless.

| Field | Description | Constraints |
|---|---|---|
| Cue Line | Short italic hook | 1 sentence, ≤ 12 words |
| Body Paragraph | Narrative continuation | 60–90 words, same voice/tense as Hero lede |

## 5. Story Panels (repeatable, **fixed at exactly 3**)

Panel count is locked at three, one per hour of siesta (2–5pm), each advancing the narrative arc: the hour settling → the walls/shade → the silence deepening. A future edit may change the wording but must not add or remove panels without revisiting this arc.

| Field | Description | Constraints |
|---|---|---|
| Time Stamp | Panel's moment in the afternoon | `H:MM AM/PM`, ascending order across the 3 panels |
| Theme Label (local-language) | Short title, e.g. "La Hora" | 2 words max |
| Title (English) | Panel heading | 2–3 words |
| Body Paragraph | Vignette text | 30–45 words, same tone as other narrative fields |

## 6. Closing
| Field | Description | Constraints |
|---|---|---|
| Closing Line | Final atmospheric statement | 1 sentence, ≤ 15 words |
| Meta Tags (×3) | Small flavor labels, e.g. "Town unnamed" | 2–4 words each, deadpan/wry tone |

---

## Gaps between the PRD and this content model — resolved

The PRD itself hasn't been amended, so these decisions live here as the authoritative tie-breaker until/unless the PRD is updated to match. Each gap below is closed with a specific decision rather than left open.

- **Narrative content is unspecified.** → **Resolved:** sections 4–6 are reclassified as required Must-Have content (see note under §4); only their scroll-reveal *animation* remains Should-Have. Count, length, and tone constraints are now specified per field above.
- **No accessibility requirement for the one Must-Have visual.** → **Resolved:** the illustration stays `aria-hidden` with no alt text of its own; the Hero's Atmosphere Lede is designated the required text equivalent (see §2).
- **No document-level content requirements.** → **Resolved:** added a Meta Description field alongside Page Title in §0.
- **Ambiguous time field.** → **Resolved:** the Time Indicator is fixed narrative text, explicitly decoupled from the deferred Nice-to-Have dynamic-lighting feature (see §1).
- **Sound toggle copy is unaddressed.** → **Resolved:** the two label states are now a locked content field in §3, not left to implementation.
- **Panel count (3) is an implementation choice, not a requirement.** → **Resolved:** locked at exactly 3 with the siesta-hour narrative arc as rationale (see §5).

**Follow-up (not done here):** the PRD's Feature List and Design Standard Summary should eventually be updated to reference this file, so the two documents don't quietly diverge.
