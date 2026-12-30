# Blind UI/UX Scoring Rubric (0.0 – 10.0)

Every `ui-scorer` evaluates rendered screenshots (desktop light, mobile light, mobile dark) or
forensic native layout code against these 5 weighted dimensions.

| Dimension | Max | What earns top marks |
|---|---:|---|
| **1. Data Hierarchy & Scanability** | **3.0** | Undisputed L1 primary focus recognizable in < 2 s; visual weight strictly matches priority (L1 > L2 > L3 > L4); zero competing primary CTAs or buried context; clear section grouping. |
| **2. Clicks & Friction to Goal** | **2.5** | Minimum clicks/taps/decisions for the primary user case; smart defaults & auto-focus; zero dead ends; related actions colocated (Gestalt proximity); generous Fitts's Law targets. |
| **3. Visual Consistency & Craft** | **2.0** | Exact token parity with the app's design system (palette, typography, radii, elevation, spacing rhythm); calm, intentional framing; plain human wording free of technical jargon. |
| **4. States, Affordance & Resilience** | **1.5** | Primary vs. secondary vs. quiet vs. static read-only elements are unmistakably distinct; destructive actions use inline confirmation; error/empty/loading states reassure and offer direct recovery. |
| **5. Mobile, Dark Mode & i18n Fit** | **1.0** | >= 44px touch targets; zero horizontal overflow or clipping at 390px; crisp dark-mode contrast & surface separation; resilient to +35% text expansion (DE/FR/ES/PT) and large font scales. |

## Calibration Anchors

- **0.0 – 4.9 (Raw / Broken):** Unstyled defaults, dead-end errors, colliding borders/text, duplicate
  forms/CTAs, broken dark mode, or horizontal overflow on 390px mobile.
- **5.0 – 6.9 (Functional Prototype):** Works end-to-end, but looks cramped, off-center, inconsistent
  with the design system, unclear affordances, or imposes unnecessary clicks/scrolls.
- **7.0 – 7.9 (Close, Needs Polish):** Clear structure and styling, but has specific concrete defects
  (focus-ring overlap, wrong chevron direction, button-vs-input ambiguity, minor mobile wrapping,
  missing recovery path). **Triggers targeted next round.**
- **8.0 – 8.9 (Pass — Production Quality):** Calm, cohesive, unmistakable hierarchy, low friction,
  strong light/dark & mobile execution, minor optional polish only.
- **9.0 – 10.0 (Benchmark Craft):** Feels effortless and intentional across every viewport, theme,
  state, and locale.

## High-Frequency Visual Defects to Always Check

1. **Focus-ring collisions & stray boxes:** `:focus` vs `:focus-visible` painting harsh outlines on
   programmatic `tabindex="-1"` headings or pre-focused buttons on initial load; focus rings
   touching helper text directly below inputs (`>= 8–10px` clearance required).
2. **Border-radius corner "horns":** Thick `border-left: 4px` combined with `border-radius` creates
   pinched curved slivers (especially stark in dark mode). Prefer uniform `1px` borders or clean
   borderless tinted panels.
3. **Buttons indistinguishable from inputs:** Secondary outlined buttons sharing identical background,
   border, and radius as text inputs (especially in dark mode). Give secondary buttons subtle surface
   fill or distinct border contrast.
4. **Broken disclosure chevrons & unframed drawers:** Accordion chevrons rotating `90deg` (`<` looks
   like a Back arrow) instead of `180deg` (`⌃`); expanded drawers blending seamlessly into parent
   settings lists instead of sitting inside a framed surface container.
5. **Email & mobile overflow traps:** Long token URLs lacking `overflow-wrap: anywhere; word-break:
   break-all`; orphan currency symbols (`€` wrapping onto its own line — use `\u{a0}`); missing
   `color-scheme: light dark` and `@media (prefers-color-scheme: dark)` in HTML emails.
6. **Contradictory states & jargon leaks:** Frozen loading `<h1>` above an error message; editable
   email inputs shown alongside "upgrading your logged-in account" + "Already have an account?";
   raw `host:port`, binary names, or internal jargon in user-facing copy.
7. **Inline disclosure bloat:** Opening "Forgot password" or "Sign up" underneath an active Login form
   creates duplicate inputs and two solid primary buttons. Prefer exclusive mode switches with email
   handoff and `"‹ Back"`.
