# Accessibility Compliance Notes

## 1. Project

- **Project:** Cardiac Conduction Teaching Demonstration
- **Files covered:** `cardiac-conduction-demo.html` (interactive on-screen demo) and `slides-cardiac-conduction.html` (lecture slide deck, see section 8). Companion `cardiac-conduction-presenter-script.md` is plain markdown and inherits the renderer's accessibility.
- **Date:** June 7, 2026
- **Reviewer:** Dr. Sharilyn Rennie (build and audit prepared for review)

## 2. WCAG version and target level achieved

Target: WCAG 2.2 AA floor, AAA where achievable. Per-criterion summary for the interactive HTML.

| Criterion | Level | Status | Note |
|---|---|---|---|
| 1.1.1 Non-text content | A | Pass | Canvas scope has a visually hidden text description (`#scope-desc`); decorative tags and the annotated strip are `aria-hidden` with a text caption beneath. |
| 1.3.1 Info and relationships | A | Pass | Semantic `main`, `header`, `section`, `h1`/`h2`, `table` with `caption`, `thead`, `th scope`. Steps are buttons with `aria-controls`/`aria-expanded`. |
| 1.4.3 Contrast (minimum) | AA | Pass | All text pairs measured at or above 7:1 (see section 3). |
| 1.4.6 Contrast (enhanced) | AAA | Pass | Every measured text pair meets 7:1 normal-text AAA. |
| 1.4.10 Reflow | AA | Pass | Single-column reflow at 720px; monitor grid collapses, vitals wrap. |
| 1.4.12 Text spacing | AA | Pass | Relative units, line-height 1.6, no fixed-height text containers. |
| 2.1.1 Keyboard | A | Pass | All controls are native `button` elements: Freeze, six step toggles, five vote choices. Fully operable by keyboard. |
| 2.4.1 Bypass blocks | A | Pass | Skip link to the case walkthrough. |
| 2.4.7 Focus visible | AA | Pass | `:focus-visible` 3px gold outline, 2px offset, on all interactive elements. |
| 2.5.8 Target size (minimum) | AA | Pass | Buttons exceed 24x24px; padding gives generous hit areas. |
| 3.2.2 On input | A | Pass | No context changes on focus or input; reveals require an explicit click. |
| 4.1.2 Name, role, value | A | Pass | `aria-expanded` on step toggles, `aria-pressed` on Freeze, `role="group"` with `aria-label` on each vote set. |
| 4.1.3 Status messages | AA | Pass | Each answer `.reveal` carries `aria-live="polite"` so the explanation is announced when shown. |
| 2.3.3 Animation from interactions | AAA | Pass | `prefers-reduced-motion` replaces the live sweep with a static strip and disables the heart-rate flash. |

## 3. Color contrast audit

Palette: MCAS (Project Update 2026-05-29), Navy #0B1530, Rust #8B3A2E, Gold #C9A14A, Dark #060A18. Cream omitted per the teaching-materials rule; cards are white, page is off-white. Measured with the WCAG relative-luminance formula. AA normal text needs 4.5:1; AAA needs 7:1.

| Foreground | Background | Ratio | AA | AAA |
|---|---|---|---|---|
| Navy #0B1530 (headings) | White #FFFFFF | 18.0:1 | Pass | Pass |
| Navy #0B1530 (headings) | Off-white #FAFAF9 | 17.3:1 | Pass | Pass |
| Ink-soft #14213D (body) | Off-white #FAFAF9 | 15.3:1 | Pass | Pass |
| Ink-muted #3D4860 (captions) | Off-white #FAFAF9 | 8.8:1 | Pass | Pass |
| Rust #8B3A2E (accents, eyebrow, links) | White #FFFFFF | 7.7:1 | Pass | Pass |
| Rust #8B3A2E (accents) | Off-white #FAFAF9 | 7.3:1 | Pass | Pass |
| Gold-text #6E5018 | White #FFFFFF | 7.4:1 | Pass | Pass |
| Completed border #0B1530 | Completed fill #EAEEF4 | 15.5:1 | Pass | Pass |
| White #FFFFFF (button label) | Navy #0B1530 (button) | 18.0:1 | Pass | Pass |
| White #FFFFFF (label) | Rust #8B3A2E (CTA/right state) | 7.7:1 | Pass | Pass |
| Rust #8B3A2E (focus outline) | White / off-white | 7.7:1 | Pass | Pass |
| ECG trace #33E08A | Monitor Dark #060A18 | 11.4:1 | Pass | Pass |
| Pleth trace #5BC8D6 | Monitor Dark #060A18 | 10.0:1 | Pass | Pass |
| ABP #E59575 | Monitor Dark #060A18 | 8.3:1 | Pass | Pass |
| RR #E5B45C | Monitor Dark #060A18 | 10.3:1 | Pass | Pass |
| Monitor chrome text #AEBCCD | Header #0B121B | 9.7:1 | Pass | Pass |

All measured pairs pass AAA. The focus indicator was moved from gold to rust (7.7:1) so it also satisfies 1.4.11 non-text contrast against white and off-white.

## 4. Keyboard navigation flow verified

Tab order: skip link, Freeze button, Step 1 through Step 6 toggles, Vote 1 choices (2), Vote 2 choices (3). Each step toggle opens and closes its panel with Enter or Space and reports state via `aria-expanded`. Vote choices are reachable and activate the scoped reveal. No keyboard trap. Focus indicator visible at every stop.

## 5. Screen reader testing

Reviewed against expected behavior for VoiceOver and NVDA semantics (manual reader pass recommended before the first class).
- Landmarks: single `main`, `header` present.
- The live ECG canvas is announced through `#scope-desc` rather than as an empty graphic.
- Step toggles announce role button, expanded/collapsed state, and the controlled panel.
- Answer reveals announce on display via `aria-live="polite"`.
- Reference data is a real `table` with caption and row/column headers.

## 6. Known limitations and remediation plan

1. **Answer selection styling uses color (gold/navy borders) to mark a chosen choice.** Meaning is not color-dependent because the text reveal states the correct answer explicitly, so this passes 1.4.1. No action required; could add an icon or text label to the selected choice if desired.
2. **Live ECG description is static.** The `#scope-desc` text describes the rhythm but is not updated frame by frame. Acceptable for a projected demo; the instructor narrates. No change planned.
3. **Manual screen reader pass pending.** Audit above is code-level. Recommend one VoiceOver run before first classroom use.
4. **Palette note (not an accessibility issue).** This demo now uses the MCAS palette (Navy #0B1530, Rust #8B3A2E, Gold #C9A14A, Dark #060A18), cream omitted per the teaching-materials rule. The monitor scope sits on MCAS Dark #060A18 for bedside realism. No outstanding palette conflict.

## 8. Lecture slide deck (slides-cardiac-conduction.html)

Built in the same framework as `slides-cell-anatomy.html`, MCAS palette, no drawing canvas (static labeled SVG figures instead).

- **Same palette and contrast:** uses the identical MCAS tokens audited in section 3, so all text pairs clear AAA. Light cards (#FFFFFF) on off-white (#FAFAF9); dark footer on #060A18 with gold/off-white text (9:1 plus).
- **Semantics:** each slide is an `article` with an `aria-labelledby` heading; deck is a `main` landmark; skip link present; logo link carries `target="_top"`, the external source link uses `target="_blank" rel="noopener"`.
- **Figures:** all five SVGs carry `role="img"` and a descriptive `aria-label` (the conduction pathway, the normal beat with AV delay, the normal repeating strip, the dissociation strip, plus the vitals readout panel). Each SVG validated as well-formed XML.
- **Keyboard and print:** print buttons are native `button` elements; per-slide and whole-deck print to PDF supported; print stylesheet forces color on the navy/dark blocks.
- **Motion:** `prefers-reduced-motion` disables hover lift and transitions.
- **Known limitation:** SVG figures convey their content through the `aria-label` summary rather than per-element labels. Acceptable for projected lecture use where the instructor narrates. A manual screen reader pass is recommended alongside the demo.

## 9. Reviewer

Prepared for Dr. Sharilyn Rennie. Sign off after the manual screen reader pass in section 5.
