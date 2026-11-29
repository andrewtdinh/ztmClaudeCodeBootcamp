# Siesta Hour — Content Model

Sections listed in page order, fields kept to what's structurally necessary.

## 0. Document Shell
| Field | Description | Constraints |
|---|---|---|
| Page Title | Browser tab title | ≤ 60 chars, no punctuation/urgency (e.g. "Siesta Hour") |

## 1. Hero
| Field | Description | Constraints |
|---|---|---|
| Time Indicator | Small ambient clock label | Format `H:MM AM/PM`; decorative, not a live clock |
| Headline | Primary title | 2–5 words, poetic not descriptive |
| Atmosphere Lede | Scene-setting paragraph | 40–70 words, present tense, 2nd person ("you"); ends on one short emphasized clause |

## 2. Scene Illustration
| Field | Description | Constraints |
|---|---|---|
| Illustration | Full-viewport decorative skyline | No alt text (purely decorative, `aria-hidden`); must render with zero network calls |

## 3. Global Control — Sound Toggle
| Field | Description | Constraints |
|---|---|---|
| Toggle Label (off/on states) | Button text, e.g. "Quiet sounds" / "Hush playing" | 2–3 words per state, must not autoplay on load |

## 4. Wander Intro
| Field | Description | Constraints |
|---|---|---|
| Cue Line | Short italic hook | 1 sentence, ≤ 12 words |
| Body Paragraph | Narrative continuation | 60–90 words, same voice/tense as Hero lede |

## 5. Story Panels (repeatable ×3)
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

## Gaps between the PRD and this content model

- **Narrative content is unspecified.** The PRD's only Must-Have content requirement is "full-viewport hero imagery or illustration" (§Feature List). Everything in sections 4–6 (Wander Intro, 3 Story Panels, Closing) exists to satisfy the *Should-Have* "scroll-driven reveal of short, sparse narrative text fragments" — but that bullet gives no count, length, or tone guidance. The constraints above were invented to fill that gap; if this structure should be considered load-bearing, the PRD should say so explicitly rather than leave it Should-Have.
- **No accessibility requirement for the one Must-Have visual.** The hero illustration is the single required content element, but the PRD never addresses alt text or screen-reader behavior for it.
- **No document-level content requirements.** "Self-contained single HTML page" (Technical Constraints) implies a `<title>` at minimum, but the PRD doesn't mention page metadata at all.
- **Ambiguous time field.** The Hero's Time Indicator is static text today, but the PRD's *Nice-to-Have* "time-of-day aware lighting shift, CSS-only, based on client clock" suggests it might eventually be dynamic. The PRD doesn't clarify whether the displayed time is fixed narrative detail (Must-Have-adjacent) or tied to the deferred Nice-to-Have feature — worth resolving before anyone wires it to `Date()`.
- **Sound toggle copy is unaddressed.** The Should-Have bullet specifies behavior (user-initiated, no autoplay) but not button labels/states, which the content model had to supply.
- **Panel count (3) is an implementation choice, not a requirement.** Nothing in the PRD fixes it at three; if that's intentional (matching three Should-Have "fragments"), it should be stated so future edits don't drift.
