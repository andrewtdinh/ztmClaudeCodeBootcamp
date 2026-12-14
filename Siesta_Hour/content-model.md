# Siesta Hour — Content Model

Sections listed in page order, fields kept to what's structurally necessary. One exception: §3 Sound Toggle is numbered by its DOM insertion point, not scroll order — it's a `position:fixed` control a visitor never scrolls *to*, present at every scroll position from load onward.

## PRD Justification by Section

Not every section below is Must-Have. This table makes the source tier explicit so nothing is silently out of scope.

| § | Section | PRD Source | Tier |
|---|---|---|---|
| 0 | Document Shell | Not named explicitly; inferred from Technical Constraints ("self-contained... deployable") | Inferred necessity |
| 1 | Hero — Time Indicator/Headline/Lede text | Not named explicitly; inferred companion to the Must-Have visual (a hero needs words, not just a picture) | Inferred necessity |
| 2 | Hero Photograph | Must-Have: "Full-viewport hero image evoking whitewashed streets, bougainvillea, and siesta light" | **Must-Have** |
| 3 | Sound Toggle | Should-Have: "Ambient sound toggle (optional, user-initiated — no autoplay)" Should-Have, promoted to required copy if the feature ships — see note at §3 |
| 4 | Wander Intro | Should-Have: "Scroll-driven reveal of short, sparse narrative text fragments" | Text promoted to required content; reveal animation stays Should-Have — see note at §4 |
| 5 | Story Panels | Should-Have: same bullet as §4 | Same as §4 |
| 6 | Closing | Should-Have: same bullet as §4 | Same as §4 |

Architecture-level Must-Haves — "single HTML page, self-contained," "responsive layout," "fast load, with the bundled hero image optimized" — correctly have no row here: they're satisfied by implementation and `site-contract.md`'s Behaviour Spec, not by a content field.

## 0. Document Shell
| Field | Description | Constraints |
|---|---|---|
| Page Title | Browser tab title | ≤ 60 chars, no punctuation/urgency (e.g. "Siesta Hour") |
| Meta Description | Social/search preview text | ≤ 155 chars, same poetic tone as Headline; no network call required to render it, so it's in scope for a self-contained page |

## 1. Hero
| Field | Description | Constraints |
|---|---|---|
| Time Indicator | Small ambient clock label | Format `H:MM AM/PM`; **fixed narrative value, never live-updating.** This field is part of the Hero text (an inferred necessity — see the table above) and is independent of the Nice-to-Have "time-of-day aware lighting" feature — if that feature is ever built, it drives a separate lighting/theme variable, not this text field |
| Headline | Primary title | 2–5 words, poetic not descriptive |
| Atmosphere Lede | Scene-setting paragraph | 40–70 words, present tense, 2nd person ("you"); ends on one short emphasized clause |

## 2. Hero Photograph

Field renamed from "Illustration": the Must-Have visual is a real, locally-bundled photograph (not an SVG/CSS illustration) as of the current build — see PRD Design Standard Summary for the specific scene (bougainvillea archway, Aegean-blue doors/shutters, sea view, pebble-mosaic path).

| Field | Description | Constraints |
|---|---|---|
| Hero Photograph | Full-viewport photograph of a Mediterranean street scene | Marked `aria-hidden="true"`, `alt=""` — decorative in markup. Its content is **not** decorative-only in the accessibility sense: the Hero's **Atmosphere Lede** (§1) is the designated text equivalent and must describe the same scene so a screen-reader visitor gets the same picture without a redundant alt string on the image itself. **Resolved:** the Lede now reads "doors painted the blue of open water," matching the photograph's blue doors/shutters — the earlier red-door wording was corrected rather than the photo changed. **Format:** a compressed web image format (WebP or equivalent), not SVG/CSS-drawn — see PRD Technical Constraints for the load-time rationale |

## 3. Global Control — Sound Toggle

Sourced from the *Should-Have* bullet "ambient sound toggle (optional, user-initiated — no autoplay)," not any Must-Have. It's included here as a required content field so that, if the feature ships at all, the button has real copy from day one rather than a placeholder. That's a narrower reason than §4–6's: this section is not load-bearing for the page's core atmosphere — it can be deleted wholesale if the feature is cut, without affecting any Must-Have.

| Field | Description | Constraints |
|---|---|---|
| Toggle Label (off/on states) | Button text, e.g. "Quiet sounds" / "Hush playing" | 2–3 words per state, must not autoplay on load |

## 4. Wander Intro

Sections 4–6 are **required Must-Have content**, not optional Should-Have flourish: the text itself has to exist for the page to read as more than a lone hero, independent of whether the scroll-reveal *animation* (the actual Should-Have item) ships. The reveal is a presentation detail layered on top of content that must be there regardless.

| Field | Description | Constraints |
|---|---|---|
| Cue Line | Short italic hook | 1 sentence, ≤ 12 words; same present-tense, 2nd-person voice as the Hero Lede |
| Body Paragraph | Narrative continuation | 60–90 words, same voice/tense as Hero Lede |

## 5. Story Panels (repeatable, **fixed at exactly 3**)

Panel count is locked at three, one per hour of siesta (2–5pm), each advancing the narrative arc: the hour settling → the walls/shade → the silence deepening. A future edit may change the wording but must not add or remove panels without revisiting this arc.

| Field | Description | Constraints |
|---|---|---|
| Time Stamp | Panel's moment in the afternoon | `H:MM AM/PM`, ascending order across the 3 panels, one in each siesta hour (2:00–2:59, 3:00–3:59, 4:00–4:59 PM) |
| Theme Label (local-language) | Short title, e.g. "La Hora" | 2 words max; written in Spanish, not English — the local-language half of a bilingual pairing with Title (English) below, so it must carry the same meaning and grammatical number as that Title (e.g. "Los Muros" ↔ "The Walls", not "El Muro") |
| Title (English) | Panel heading | 2–3 words |
| Body Paragraph | Vignette text | 30–45 words, same tone as other narrative fields |

## 6. Closing
| Field | Description | Constraints |
|---|---|---|
| Closing Line | Final atmospheric statement | 1 sentence, ≤ 15 words; same unhurried, present-tense voice as the rest of the narrative fields |
| Meta Tags (×3) | Small flavor labels, e.g. "Town unnamed" | 2–5 words each, deadpan/wry tone |

---

## Gaps between the PRD and this content model — resolved

These decisions live here as the authoritative tie-breaker; the PRD now points to this file for them rather than restating them. Each gap below is closed with a specific decision rather than left open.

- **Narrative content is unspecified.** → **Resolved:** sections 4–6 are reclassified as required Must-Have content (see note under §4); only their scroll-reveal *animation* remains Should-Have. Count, length, and tone constraints are now specified per field above.
- **No accessibility requirement for the one Must-Have visual.** → **Resolved:** the Hero Photograph stays `aria-hidden` with `alt=""` and no alt text of its own; the Hero's Atmosphere Lede is designated the required text equivalent (see §2).
- **No document-level content requirements.** → **Resolved:** added a Meta Description field alongside Page Title in §0.
- **Ambiguous time field.** → **Resolved:** the Time Indicator is fixed narrative text, explicitly decoupled from the deferred Nice-to-Have dynamic-lighting feature (see §1).
- **Sound toggle copy is unaddressed.** → **Resolved:** the two label states are now a locked content field in §3, not left to implementation.
- **Panel count (3) is an implementation choice, not a requirement.** → **Resolved:** locked at exactly 3 with the siesta-hour narrative arc as rationale (see §5).

**Follow-up (done):** the PRD's Feature List and Design Standard Summary now reference this file, so the two documents don't quietly diverge.
