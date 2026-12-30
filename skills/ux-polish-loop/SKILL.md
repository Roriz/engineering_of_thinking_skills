---
name: ux-polish-loop
description: >-
  Orchestrate an autonomous multi-agent iterative UI/UX refinement loop across screens, flows,
  emails, and native views: capture multi-viewport/theme screenshots via a local seeded harness,
  score blindly (0–10) against a fixed rubric, reverse-engineer failing screens (< 8.0) via
  ux-reverse-engineering, redesign under strict context isolation via designer-cognitive in
  self-adjudicated mode (optimizing data hierarchy and click count, allowed to split/join screens),
  implement with full checks, and repeat blind re-scoring until >= 8.0 (capped at 3 rounds).
  Use for "refine screens", "polish UI/UX overnight", "score and iterate screens until >= 8",
  or systematic multi-screen UX/UI elevation across web, HTML emails, and mobile.
---

# UX Polish Loop

Run a disciplined, closed-loop multi-agent UI/UX refinement pipeline that elevates raw working
screens, transactional emails, and native views from functional prototypes to cohesive, low-friction,
visually crafted interfaces.

This skill composes two sibling skills — `ux-reverse-engineering` (descriptive as-is truth) and
`designer-cognitive` (context-isolated redesign) — wrapped inside a blind visual scoring loop.

---

## Core Invariants

1. **Blind Scoring Prevents Grade Inflation:** Every scorer subagent is spawned fresh and sees ONLY
   the rendered screenshots, design-system tokens, benchmark reference, and scoring rubric — NEVER
   implementer notes, design docs, or previous scores.
2. **Strict Separation of Roles:**
   - `ui-scorer` evaluates visually (0–10) and writes concrete critiques.
   - `ux-reverse-engineer` documents current reality descriptively (`01-reverse-ux-spec.md`, zero recommendations).
   - `cognitive-designer` redesigns strictly from screenshots + reverse-UX spec + design tokens (NEVER reads application source code).
   - `ui-implementer` builds faithfully from the cognitive design specs and runs repo checks.
3. **Two Primary UX Metrics:** Every redesign optimizes (a) **data hierarchy & 2-second scanability**
   and (b) **minimum clicks/taps/decisions to complete the user case**. Designers are explicitly
   authorized to split or join screens/steps, provided existing entry URLs and backend/business
   contracts stay intact.
4. **Hard Convergence Guardrails:**
   - Pass threshold: **`>= 8.0 / 10.0`** (configurable by user).
   - Iteration cap: **max 3 rounds per cluster/screen** so no stubborn screen stalls an overnight run.
   - **Zero concurrent file collisions:** Never run two `ui-implementer` subagents on the same UI
     directory (`web/`, `src/`, etc.) at once. Parallelize across disjoint targets (e.g., `web/` +
     `server/` emails + `android/` native) or overlap scoring/designing with implementing.
   - **Quota discipline:** Keep 2–4 subagents active at a time during long unattended runs.

---

## Working Directory Layout

Store all intermediate specs, screenshots, critiques, and the final summary in a git-ignored work
directory (e.g., `docs/design/work/ux-polish/`):

```text
docs/design/work/ux-polish/
├── 00-baseline/                 # Initial screenshots (desktop-light, mobile-light, mobile-dark) + benchmark
├── SUMMARY.md                   # Final before -> after scoreboard, click deltas, and links
└── cluster-<slug>/
    ├── 00-baseline-score.md     # Blind baseline scorecard & click counts
    ├── 01-reverse-ux-spec.md    # Output of ux-reverse-engineering
    ├── 02-cognitive-design/     # Output of designer-cognitive (5 modular files)
    │   ├── decisions.md
    │   ├── UX_Layout_Blueprint.md
    │   ├── Interaction_Flow_Spec.md
    │   ├── EdgeCase_State_Playbook.md
    │   └── Information_Architecture_Taxonomy.md
    ├── 03-round-1/              # Fresh post-implementation screenshots
    ├── 03-round-1-score.md      # Blind Round-1 scorecard & critique
    ├── 04-round-2/              # (If any screen < 8.0)
    └── 04-round-2-score.md
```

---

## The 7-Stage Pipeline

### Stage 0 — Scope, Cluster & Alignment Gate

Before spawning agents, confirm (or lock from the user's request):
1. **Target Inventory & Clusters:** List every screen, modal, email template, and native view in
   scope. Group tightly coupled flows into **flow clusters** (3–6 screens per cluster — e.g.,
   *Auth*, *Onboarding/Linking*, *Billing & Settings*, *Transactional Emails*, *Native Mobile*)
   so splitting/merging flows happens coherently and sibling screens share components.
2. **Design System Anchor:** Identify the project's live token file (e.g., CSS custom properties,
   `colors.xml`, theme tokens), copy voice rules, i18n locales, platform guardrails (e.g., app-store
   billing rules), and one already-polished **benchmark screen** screenshot.
3. **Git & Deploy Policy:** Confirm branch vs. `main`, whether to commit per passing cluster, and
   whether live deployment waits for user approval.

### Stage 1 — Local Seeded Capture Harness

Never touch production to take screenshots. Build a small local capture script (e.g., Puppeteer /
Playwright headless Chromium, or emulator/device `adb screencap` for mobile) that:
- Spins up a throwaway local backend/app with **seeded realistic fixtures** (logged-in & logged-out
  states, populated lists, pending items, valid tokens, error states, and a local fake mail sink
  capturing real rendered HTML + plain-text emails).
- Captures every screen across **3 canonical viewports/themes**:
  - `desktop-light` (`1280×800`, `2x` DPR; `680px` width for emails)
  - `mobile-light` (`390×844`, `2x` DPR)
  - `mobile-dark` (`390×844`, `2x` DPR, `prefers-color-scheme: dark`)
- Accepts a `--cluster=<X>` filter so re-captures during polish rounds finish in 10–30 seconds.
- *No attached mobile device/emulator?* Run a forensic code/View/token audit against the design
  system tokens and layout specs, still enforcing the exact same 5-dimension rubric and blind
  re-scoring rounds.

### Stage 2 — Blind Baseline Scoring

Define the 4 subagent roles (see [references/subagent-prompts.md](./references/subagent-prompts.md))
and spawn one `ui-scorer` per cluster in parallel. Each scorer reads the design tokens + benchmark
screenshot, visually inspects EVERY baseline PNG via `read_file`, and writes `00-baseline-score.md`
using the 10-point rubric in [references/rubric.md](./references/rubric.md).

- Screens scoring **`>= 8.0`** pass immediately (skip refinement unless part of a flow merge).
- Clusters with any screen **`< 8.0`** enter Stage 3.

### Stage 3 — Descriptive Reverse-UX Specification

For each failing cluster, spawn a `ux-reverse-engineer` subagent that follows the
`ux-reverse-engineering` skill strictly:
- Descriptive register only (zero recommendations or prescriptive words).
- Dual-lens analysis (human cognitive/spatial experience + exact code/CSS/state citations).
- Explicitly documents **existing API, route, and test contracts** to preserve (e.g., email plain-text
  token extraction, URL query/hash params, i18n keys) and exact baseline click counts.
- Writes `cluster-<slug>/01-reverse-ux-spec.md`.

### Stage 4 — Context-Isolated Cognitive Redesign

As each cluster finishes Stage 3, spawn a `cognitive-designer` subagent running the
`designer-cognitive` skill in **Self-Adjudicated Frontier Mode**:
- **Strict Context Isolation:** Forbidden from reading application source code. Works exclusively
  from baseline screenshots, `01-reverse-ux-spec.md`, `00-baseline-score.md`, design tokens, and the
  benchmark screenshot.
- **No Blocking Prompts:** Computes the frontier decision tree (`Q1`, `Q2`, ...), evaluates tradeoffs
  using cognitive UX principles (Fitts's Law, Gestalt proximity, Hick's Law, progressive disclosure),
  adjudicates the strongest option, and records every choice in `decisions.md`.
- Outputs all 5 modular handoff documents in `cluster-<slug>/02-cognitive-design/`.

### Stage 5 — Implementation & Verification Gate

Spawn a `ui-implementer` subagent per disjoint codebase target (serialize clusters that share the
same UI directory so foundational components/CSS land first and subsequent clusters reuse them!).
The implementer MUST:
1. Read all 5 `02-cognitive-design/` files + live design tokens before editing.
2. Use semantic design tokens only (no raw hardcoded hex in themed UI), preserve all entry URLs and
   backend/test contracts, maintain full i18n parity across all supported locales, and obey all repo
   lint/size/architecture rules.
3. Run the project's full format + lint + test check command until it exits 0.

### Stage 6 — Fast Rebuild, Re-Capture & Blind Re-Scoring Loop

1. Rebuild the local app bundle (use fast incremental / `LTO=off` dev-release flags for intermediate
   screenshot rounds to keep iteration fast) and run the capture script into `03-round-1/`.
2. Spawn a **fresh blind `ui-scorer`** pointing ONLY at `03-round-1/`, design tokens, and benchmark.
3. Evaluate outcome:
   - **All screens `>= 8.0`:** Cluster PASSES! Commit cleanly (if repo is clean for that target).
   - **Any screen `< 8.0` and `round < 3`:** Send ONLY the new blind critique (`03-round-1-score.md`)
     back to the cluster's `ui-implementer` for surgical fixes, re-run checks, rebuild, re-capture
     into `04-round-2/`, and re-score with a fresh blind `ui-scorer`.
   - **Reached Round 3:** Accept the highest-scoring clean build, record any minor non-blocking notes,
     and move on.

### Stage 7 — Final Verification & Summary Report

1. Run the full repository verification suite across all modified targets (linters, formatting,
   security/advisories, unit/integration tests).
2. Commit and push cleanly (never staging git-ignored work artifacts or local secret files).
3. Write `docs/design/work/ux-polish/SUMMARY.md` with a complete Before → After table (scores,
   rounds, click-count deltas, key UX decisions, and artifact paths) and report back concisely.

---

## References

- [references/rubric.md](./references/rubric.md) — Weighted 10-point blind scoring rubric and high-frequency visual defect checklist.
- [references/subagent-prompts.md](./references/subagent-prompts.md) — Ready-to-use system prompts for `ui-scorer`, `ux-reverse-engineer`, `cognitive-designer`, and `ui-implementer`.
