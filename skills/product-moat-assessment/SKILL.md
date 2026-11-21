---
name: product-moat-assessment
description: Assess a product's or startup's moat: find its current compounding advantage, score its strength, and propose new moat options and key strategic directions.
---

# Product Moat Assessment

Evaluates whether a product (existing or planned) has a durable moat, how strong it is or could become, and what to build next to deepen it. Based on the "compounding advantage" framework from Lenny's Newsletter ("How to tell if a startup has a moat"), extended with a scoring rubric and a recommendations step.

## Core idea

A real moat is a **compounding advantage**: a self-reinforcing loop that gets stronger the longer the product runs. Only four types count:

| Moat | Loop | Key test |
|---|---|---|
| **Switching costs** | Product embeds deeper in the customer's workflow → higher retention and revenue per customer → reinvested into deeper product | Would customers find it painful to rebuild their workflow elsewhere? (The main cost is people's time to relearn and re-adapt, not data migration, so AI doesn't remove it.) |
| **Network effects** | Each new user makes the product more valuable to others → more engagement → more users | Does this decision strengthen the network? Is the product clearly worse for user #1 than user #1,000,000? |
| **Scale economies** | More volume → lower unit cost → lower price or better quality → more volume | Does cost per unit fall meaningfully with volume, and would a rival have to pass through an expensive early phase to catch up? |
| **Data effects** | Usage generates proprietary data → data improves the product → more usage | Does a competitor with less data produce a measurably worse product? |

**Fuel, not moats** (help growth but don't compound on their own): speed of execution, distribution, brand (only a moat over decades, e.g. Coca-Cola, Apple), founding team, funding. Treat these as accelerants that feed a moat loop. Flag them if the user presents them as the moat.

Also not moats by themselves: being first, a feature set, a patent with easy workarounds, a cheaper price without a cost advantage, an exclusive contract that expires.

## Workflow

### 1. Gather context
Collect (ask only for what's missing and material; research public products and competitors with web search; read any project docs or notes the user has on the product):
- Product, target customer, core use case, business model
- Stage (idea / pre-PMF / growth / scale) and key metrics if available: retention, NRR, CAC/LTV, unit cost trend, users/transactions
- Main competitors and substitutes, including free built-in platform features
- **What the team actually does**: roadmap, biggest and most influential teams, where capex goes. Judge by behaviour, not stated strategy.

If the user gives little, proceed on reasonable assumptions and list them up front.

### 2. Map the core value loop
Write the product's core loop in one line: *user does X → gets value Y → which produces Z*. Moats can't be bolted on; they grow out of this loop running repeatedly. Ask: what does each cycle of the loop leave behind (data, integrations, users, volume) that makes the next cycle better? If the answer is "nothing", say so: that is the core finding.

### 3. Diagnose the current moat
For each of the four types, record:
- **Evidence present** (concrete signals from the checklist below)
- **Score 0–5** (rubric below)
- **Verdict**: none / latent potential / emerging / established

Signals checklist:
- *Switching costs*: roadmap deepens and broadens usage; integrations into the customer's stack; workflows, configs, templates, history, team habits stored in product; product/eng are the dominant teams; multi-product ("compound") expansion.
- *Network effects*: roadmap centres on adding participants and easing interaction; matching/discovery/trust features; cross-side or same-side value; local vs global network (local networks are weaker and easier to attack); multi-homing risk.
- *Scale economies*: capital-intensive investments that pay back over time and are repeated at larger size; unit cost curve falling; large ops/eng/finance teams; expansion into new geographies or categories; supplier bargaining power.
- *Data effects*: heavy investment in collecting and cleaning data; ML/data teams are large and influential; data is proprietary and not buyable/scrapable; measurable quality gain from more data (and whether it plateaus quickly). If privacy promises limit data collection, look for derived, non-personal signals (outcomes, labels, accept/reject decisions).

Also list which **fuel** assets exist and which moat they could feed.

### 4. Gauge strength and durability
Scoring rubric (per moat type):
- **0** No mechanism exists or is plausible
- **1** Theoretically possible, nothing built
- **2** Loop designed or early signs, not yet measurable
- **3** Measurable effect in metrics (e.g. retention rises with integrations; cost/unit falls with volume)
- **4** Strong, clearly compounding; competitors visibly disadvantaged
- **5** Dominant; rivals would need years or huge capital to replicate

Then stress-test the strongest moat:
- **Ceiling**: how strong can this get? (data effects that saturate early, local-only networks, low-value workflows cap the ceiling)
- **Replication cost**: time and money for a well-funded rival or Big Tech to copy
- **Bypass risk**: platform dependency (App Store, OS, carrier, API provider), platform owner building it in, regulation, AI commoditising the feature, customers multi-homing
- **Leading metrics to watch**: cohort retention curves, NRR, integrations per account, engagement vs network size, unit cost vs volume, model quality vs data volume

If no type scores ≥2, say plainly that the product has no moat yet. That is a red flag, not a reason to stop: move to step 5.

### 5. Propose additional moat options
Generate 3–6 concrete options, each tied to one moat type and grounded in the product's real loop. For each:
- **Option**: specific feature/strategy (e.g. "shared team workspaces with saved routing rules" not "increase switching costs")
- **Moat type** and the loop it creates
- **Fit**: why it fits this product, customer, constraints and stage
- **Effort & time to compound** (low/med/high; months to first measurable effect)
- **Leading indicator** proving it works
- **Risk** / what would kill it

Prefer options that reinforce the existing strongest moat over starting a new one. Combinations are powerful (e.g. data effect + switching cost), but one primary moat per stage is usually right for a startup.

### 6. Key directions
Finish with 2–5 prioritised strategic directions:
- **Primary moat to build** and why
- **Fuel to redirect** into it (how distribution, brand or speed should feed the loop)
- **What to stop or deprioritise** (work that adds features but doesn't compound, commodity features)
- **90-day next steps** and the 2–3 metrics to track

## Output format

1. **Summary** (3–4 sentences): current moat verdict, strongest type, biggest risk, top recommendation
2. **Assumptions** (if any)
3. **Core value loop** (one line)
4. **Moat scorecard** table: Type | Score 0–5 | Verdict | Key evidence | Ceiling
5. **Fuel assets** and what they could feed
6. **Risks to the moat**
7. **Additional moat options** table
8. **Key directions & next steps**

Cite sources for competitor and market facts. When the assessment is meant to be kept or shared (e.g. for a CEO/CTO, investors), deliver it as a document; otherwise answer in chat and offer to save it.

## Principles
- Behaviour over claims: the roadmap and team shape reveal the real moat.
- Be honest: "no moat yet" is a valid and useful verdict. Don't inflate scores.
- Be specific to the product; avoid generic advice like "build community" without a mechanism.
- Separate today's reality from potential; label each clearly.
- For early-stage products, the moat may not exist yet, but the direction should be clear.
