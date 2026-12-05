---
name: "onboarding-visual-prd"
description: "Turn a JTBD Onboarding Key Messages doc plus Adapty onboarding benchmarks into a visual, screen-by-screen onboarding PRD: lo-fi screen sketches, product decisions per screen, short summary."
---

# Onboarding Visual PRD (screen-by-screen, lo-fi)

Produces a **visual PRD** for an app onboarding: a short summary, a flow overview, and one **pre-lo-fi sketch per screen** with the **product decisions** behind it. It is the step after `jtbd-onboarding-messages`: that skill decides *what to say and to whom*; this one decides *which screens, in what order, with what content and rules* — checked against market benchmarks from the Adapty State of Onboarding 2026 skill.

Scope is **product decisions only**. The reader is a PM, founder or stakeholder deciding what to build, not a developer or designer. So:
- **In:** screen purpose, order, content and copy, choices offered, what is shown vs deferred, skip/back rules, branching rules, permission and paywall placement, trial/discount decisions, success signal per screen, benchmark rationale, risks and open questions.
- **Out:** APIs, data models, analytics schemas, SDKs, haptics, animation specs, colours, typography, design tokens, component specs, pixel measurements, accessibility implementation details. If a decision depends on a technical unknown, write it as an open question in one line and move on.

Why this split: mixing build details into a decision document hides the decisions. Keeping it to product choices makes it fast to review and easy to hand to design and engineering later.

Set up a task list with the stages below.

---

## Stage 1 — Inputs

Required input: a **JTBD Onboarding Key Messages** document (normally produced by the `jtbd-onboarding-messages` skill). The user provides it — attached, linked, or in the current Project.

- **If no such document is provided, ask for it.** If the user doesn't have one, offer to run `jtbd-onboarding-messages` first. Don't rebuild the JTBD work silently inside this skill — it would skip the research and persona steps that make the messages credible.

Extract into a compact **input brief**:
- Product, platform, target market, target language
- Monetization model (subscription with trial / one-time purchase / freemium) and any fixed constraints (e.g. "no free trial")
- Core job, top 3 cases, must-remove barriers
- Key message sets (headline, subline, proof, barrier remover, CTA, A/B alternatives)
- Proposed quiz and flow, branching rules, v1 → v2 delta, open questions

If something the flow needs is missing (e.g. monetization model, permissions needed), ask once; otherwise assume, label it, and continue.

---

## Stage 2 — Benchmarks (Adapty State of Onboarding 2026)

Load the `state-of-onboarding-2026-by-adapty` skill with the Skill tool (it may be listed as `anthropic-skills:state-of-onboarding-2026-by-adapty`). Use it to answer, for this app's **category and region**:
- Typical and best-performing **flow length** (number of screens) and how completion changes with length
- **Completion and conversion** benchmarks (onboarding completion, trial start / purchase)
- Where **drop-off** concentrates by screen position
- What **top apps in the category put in onboarding** (quiz, personalization, social proof, permission priming, paywall position, sign-up position)
- **Paywall / trial** patterns and their effect
- Relevant **A/B test ideas**

Record 5–10 benchmark facts in a small table: fact → number → what it means for this flow. Label them "Adapty State of Onboarding 2026". If the category isn't covered, use the closest one and say so.

If the Adapty skill isn't available, say so in one line and use general onboarding conventions, labelled as such — don't invent figures.

---

## Stage 3 — Flow decisions

Reconcile the JTBD flow with the benchmarks:
- Keep the JTBD order where the evidence supports it.
- Where a benchmark argues for a change (too many screens, paywall too late, quiz too long, sign-up too early), decide explicitly: **adopt** the benchmark, or **keep** the JTBD choice and say why (e.g. a market-specific barrier the benchmark can't see).
- Every screen must earn its place: it serves a job, removes a barrier, collects an answer that changes something later, or completes the transaction. Cut screens that don't.

Write a **decision log** (5–12 rows): decision → options considered → choice → why (JTBD evidence and/or benchmark).

---

## Stage 4 — Screen-by-screen spec

For each screen, define (product level only):
- **#, name, type** (value / reassurance / quiz / personalised value / check / plan / sign-in / payment or paywall / permission / setup / success)
- **Goal** — one sentence
- **Job / barrier served** — IDs from the input doc
- **Content** — headline, body, options or proof, CTA, in the target language, taken from the key messages (adapt length if needed)
- **Deliberately not here** — what is deferred to a later screen and why
- **Rules** — skip allowed? back allowed? shown-if condition / branch; default selection
- **Success signal** — in plain words (e.g. "≥ X% continue", "answer given"), with the benchmark if one exists
- **Risk** — the main way this screen could lose users

Keep each screen's spec to roughly 6–10 short lines.

---

## Stage 5 — Sketches (pre-lo-fi)

Draw one sketch per screen. These are thinking sketches, not designs:
- **Phone frame**, portrait, all screens the same size, numbered.
- **Grayscale only**, one plain font, no brand colours, logos or icons beyond simple placeholders.
- **Real copy** from Stage 4 (headline, body, options, CTA) — the words are the point.
- Images, illustrations and diagrams as **labelled boxes** ("[diagram: two lines — US line: calls/texts, eSIM: data]").
- Buttons as outlined rectangles with their label; primary vs secondary shown only by filled vs outlined.
- Quiz options as stacked rows; a simple progress indicator only if the flow decision includes one.
- **Numbered markers** on the sketch (① ② ③) that point to the matching decisions in the screen's spec card.
- Branch variants: draw the variant screens side by side under the same number (8a, 8b…).

Also draw a **flow overview**: all screens as small boxes in order, with branches and the readiness/paywall points marked, so the whole onboarding reads at a glance.

---

## Output

One visual artifact. Prefer the **Design** artifact type when the session lists it (artboards per screen, with the spec card next to each sketch). Otherwise build one self-contained HTML page with the sketches drawn in SVG/HTML and publish it as an artifact. Use a different format only if the user names one.

Structure, top to bottom:
1. **Short summary** (5–8 bullets): flow length vs benchmark, core job and top 3 cases and where they branch, the 3–5 key product decisions, the biggest change vs v1, top risks, what to A/B test first.
2. **Benchmarks** table (Stage 2).
3. **Flow overview** sketch.
4. **Screens**: each sketch with its spec card beside it, in flow order, branch variants grouped.
5. **Decision log**.
6. **Open questions** (one line each) and **A/B tests** (3–5, each: hypothesis → metric).
7. **Sources**: the input JTBD doc and the Adapty skill.

Before delivering, check:
- Every screen maps to a job, a barrier, a branch-changing answer, or the transaction.
- Screen count is compared against the benchmark, and any deviation is explained.
- Every quiz question changes something later.
- No dev or visual-design specifications slipped in.
- Copy is in the target language and matches the key messages doc; placeholders are marked [like this].

If working inside a claude.ai Project, also save a short text summary (flow list + key decisions) to the Project with `project_write`, e.g. `claude/onboarding-visual-prd.md`.