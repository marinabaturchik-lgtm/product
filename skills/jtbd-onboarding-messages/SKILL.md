---
name: "jtbd-onboarding-messages"
description: "Build onboarding key messages, screen flow and quiz from JTBD: product docs, open-source user research, barriers/benefits, persona evaluation. Use for onboarding messaging, JTBD, value props."
---

# JTBD → Onboarding Key Messages

Turns a product document into evidence-based onboarding: discovery of the current onboarding (v1) → real user research → a wide Jobs-To-Be-Done map → barriers and benefits → persona evaluation → top JTBD and key messages → onboarding screen logic with a quiz.

Why this order matters: onboarding copy written straight from a product doc repeats the team's own assumptions. Discovery of what exists, then research, then a deliberately *broad* job map (not limited to personas), and only then persona filtering — that way the personas judge a full menu of jobs instead of the jobs being invented to fit the personas.

Set up a task list with the stages below so the user can follow progress. Send a short interim summary after Stage 0, Stage 3 and Stage 5, since those are the natural points for the user to redirect.

---

## Stage 0 — Inputs and pre-onboarding discovery (v1)

### Inputs
The user provides the product document. Required inputs from it (or from the user):
1. Product description (what it does, core features, platform, pricing model)
2. Target market (country/region)
3. Target language for the messages
4. Personas
5. Use cases

Where to look:
- The document(s) the user attached, linked or named in this chat.
- Docs in the current Project, if the user points to them.

**If no document has been provided, ask for it** before doing anything else (AskUserQuestion when available, otherwise plain text). Don't go searching other apps or past chats to reconstruct the product — the user prefers to hand over the source document themselves, so the inputs are exactly the ones they intend.

If the document exists but target market or target language is missing, ask — these change everything downstream. For other gaps, make a reasonable assumption, label it, and continue.

Write a compact **Input brief** (one table: input → value → source doc).

### Pre-onboarding discovery (onboarding v1)
Before any research, review the product's **current onboarding (v1)** as the baseline. Ask the user for it if it isn't in the provided material (a PRD, screen list, screenshots, Figma link, or a description). If there is no existing onboarding, note "no v1 — greenfield" and move on.

Capture in a **v1 discovery table**: screen → goal → message used → which job it implies → which barrier it addresses → open assumption / gap. Add a short list of hypotheses to test in research (e.g. "v1 assumes price is the main driver").

Why: the v1 shows the team's current beliefs. Stating them up front lets research confirm or break them, and the final output can show a clear v1 → v2 delta instead of a disconnected new design.

---

## Stage 1 — Open-source user research

Goal: learn how real people describe the problem, how they solve it today, and what annoys them — in their own words, in the target market. Test the v1 hypotheses along the way.

For **each use case**, run separate searches (do not merge use cases into one query — merged queries give shallow results). Cover:
- **Reddit** (relevant subreddits; search `site:reddit.com <problem phrasing>`)
- **Social networks**: X/Twitter, TikTok, YouTube comments/video titles, Instagram, Threads, Facebook groups
- **Specialized communities**: niche forums, Quora, Stack Exchange sites, local-language forums of the target market (e.g., Wykop for Poland, Pikabu/VC.ru for Russian-speaking, Mumsnet for UK, FlyerTalk for US travel)
- **App store reviews** of competitors and adjacent apps (1–3★ reviews show gaps; 5★ reviews show the value people actually notice)
- **General info sites**: news, explainers, how-to articles, comparison/review sites, statistics on the problem

Search in **both English and the target language**, using the words users use ("how do I stop…", "is it safe to…", "app that…"), not product jargon.

Capture into a research log (table): source + link, user type, use case, pain / desired outcome, current workaround. Paraphrase; keep any direct quote under 15 words — the point is the user's vocabulary, not reproducing posts.

Also extract explicitly:
- **Current solutions / workarounds** — competitors, manual hacks, "doing nothing", asking a friend, generic tools. Non-consumption is a competitor.
- **Technological gap** — what existing products don't do, do badly, or make too hard; platform limits; trust issues; recent regulation or platform changes.
- **Cultural context of the target market** — norms, privacy attitudes, trust in apps/brands, payment habits, the reference price people compare against, tone, taboos, local platforms.

Aim for roughly 8–20 searches plus fetching the best threads. Stop when new sources stop adding new pains or workarounds.

---

## Stage 2 — JTBD map (maximum variations)

Deliberately **do not filter by personas yet**. Generate as many distinct, real jobs as the evidence supports — typically 30–60 statements.

Format every job as:
> **When** [situation/trigger], **I want to** [motivation/progress], **so I can** [expected outcome].

Generate across these dimensions so coverage is complete:
- **Job layers**: main functional job; related jobs; emotional jobs; social jobs; consumption jobs (learn, set up, trust, pay, share, cancel).
- **User types** (generic, not personas): beginner vs. expert, one-off vs. habitual, proactive vs. reactive, self vs. on behalf of others, price-sensitive vs. convenience-driven, anxious vs. indifferent.
- **Contexts**: time pressure, location, device, social situation, life events.
- **Adjacent niches**: list 4–8 neighbouring product categories that serve a similar underlying job. Take the jobs that work there and **adapt** them to this product — say which niche each came from.
- **Cultural adaptation**: rewrite or add jobs specific to the target market.
- **Tech gap jobs**: jobs that exist because current tools fail.

Group jobs into 5–10 **job clusters**. Show the user the **cluster summary** (cluster, job count, core idea) in the main document. Put the full job table (ID, statement, layer, user type, context, source, how users solve it now) in an **appendix** (a separate tab or section at the end), so the main document stays readable.

---

## Stage 3 — Barriers and benefits (Forces of Progress)

For each job cluster, fill the four forces:
- **Push** — pain with the current situation
- **Pull** — attraction of the new solution (→ **benefits**)
- **Anxiety** — fears about the new solution (→ **barriers**)
- **Habit** — attachment to the current way (→ **barriers**)

Then list:
- **Benefits**: functional, emotional, social, risk reversal — each tied to evidence.
- **Barriers**: ranked by how many users they stop, each with type (anxiety / habit / awareness / effort / price / trust / technical / cultural) and a **barrier-remover** idea for onboarding.

Mark which barriers v1 already addresses and which it misses.

---

## Stage 4 — Evaluate with personas

1. **Look for a ready persona skill.** Check the available skills list for one whose name or description mentions personas, user personas, synthetic users, customer profiles or persona interviews. If one exists, load it with the Skill tool and use it for the evaluation below.
2. **If none exists, stop and ask the user** whether to: (a) create a persona skill first — offer to build one from the personas in the document; (b) proceed by simulating the personas directly from the document (optionally adding personas the research suggests); or (c) skip persona evaluation. Don't silently skip this step.

Evaluation, per persona × job cluster:
- Importance and current satisfaction (1–5 each) → **opportunity score = importance + max(importance − satisfaction, 0)**
- Top benefit that would make them continue, top barrier that would make them drop off
- A short in-character reaction, including to the v1 onboarding
- Adjustments: reword, reorder, drop, or add a job/benefit/barrier-remover

Summarise in a persona × cluster score table with totals, then apply the adjustments. List what changed and why.

---

## Stage 5 — Top JTBD and key messages

### Pick the top cases
Rank clusters by total opportunity score.
- **If the top is clear** (the top 3 stand apart from the rest, e.g. a visible gap in scores and consistent persona support): narrow the result to the **top 3 cases**. The priority table, key message sets and onboarding branches cover only these 3. Other clusters appear in one line ("not prioritised: …") and stay in the appendix.
- **If it is unclear** (scores are close, personas disagree, or evidence is thin): don't guess. Show the user a shortlist of the top 5–6 clusters with scores and one line on why each could lead, and ask them to pick 3 (AskUserQuestion with multiSelect when available). Continue with their choice.

Also keep the **must-remove barriers** — the ones that would stop most people regardless of case.

### Write the messages
For each of the top 3 jobs, write a message set **in the target language**, adapted to the culture (not a literal translation; match local tone and formality, idioms, units and reference prices):
- Headline (≤ 40 characters as a guide for mobile)
- Subline (≤ 90 characters)
- Proof point (stat, demo, social proof, how-it-works)
- Barrier-remover line
- CTA label
- 2 alternative headlines for A/B testing, each a different angle (outcome vs. fear-avoidance vs. social)
- English back-translation if the target language isn't English

Plus a short table of barrier messages for the must-remove barriers. Use the users' own vocabulary from the research log. Avoid fear-mongering, unverifiable claims and fake urgency. Mark every number that must be confirmed as a [placeholder].

---

## Stage 6 — Onboarding logic: screens + quiz

Design the flow as a sequence of screens. A typical skeleton (adapt, don't copy blindly):
1. **Hook / welcome** — core job outcome in one line
2. **Top-barrier reassurance** — if one anxiety dominates, address it before price
3. **Quiz (3–6 questions)** — identify the user's job, context and main barrier
4. **Personalised value screens** — one branch per top case
5. **Barrier removal / readiness check** — e.g. device or eligibility checks before payment
6. **How it works / aha preview**
7. **Permission priming** (if needed) — explain the benefit before the system prompt
8. **Plan summary** — "Here's your setup based on your answers"
9. **Paywall / payment or first action**

**Quiz design rules:**
- Every question must change something later (branch, copy, default, or plan). Drop questions that don't.
- Options are written as situations/goals the user recognises, from the research — not features.
- Include an "Other / not sure" option where real users may not fit.
- Map each answer → top case → which screens and messages it unlocks. Define branch priority when several apply.

Deliver:
- **Screen table**: screen #, type, goal, headline, body, CTA, JTBD addressed, barrier addressed, shown-if condition, analytics event name.
- **Quiz table**: question, answer options, mapping to case, effect on next screens.
- **Branching diagram**.
- **v1 → v2 delta**: what changes compared with the v1 onboarding from Stage 0, and why (evidence).
- 3–5 **A/B test hypotheses**.

**Analytics event names:** follow the product's existing tracking convention if the documents show one (e.g. an Amplitude tracking plan). Only if there is none, use snake_case such as `onb_quiz_q2_answered`.

If the `state-of-onboarding-2026-by-adapty` skill is available, use it to sanity-check flow length and screen order; if `paywall-compliance` is available and the flow ends in a paywall, run a quick check.

---

## Output

Unless the user named another format, deliver one document (Docs artifact when available):
1. Summary — core job, top 3 cases, must-remove barriers, recommended flow, biggest v1 → v2 changes
2. Input brief + v1 discovery
3. Research findings (current solutions, tech gap, cultural context) + condensed research log
4. JTBD cluster summary
5. Forces of progress, barriers & benefits
6. Persona evaluation + adjustments
7. Top 3 JTBD and key messages
8. Onboarding flow: screen table, quiz table, branching diagram, v1 → v2 delta, A/B hypotheses
9. Assumptions and open questions
10. Sources
11. Appendix: full JTBD table (separate tab or final section)

If working inside a claude.ai Project, also save a short summary (core job, top 3 cases, key messages, flow outline) to the Project with `project_write`, e.g. `claude/onboarding-jtbd.md`.