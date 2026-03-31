# pricing-pm-skill

**Claude Code skill** for PMs developing or managing pricing platforms for
retail — with special focus on Brazilian retail.

License: [CC BY-SA 4.0](LICENSE.md) · Author: Silvio Baroni · [LinkedIn](https://www.linkedin.com/in/silviobaroni/)

---

## What is this skill

A pricing domain skill for [Claude Code](https://claude.ai/code) that turns
Claude into an expert reasoning partner for pricing platform PMs.

The skill covers:
- Evaluation and refinement of pricing features
- Diagnosis of product problems related to pricing
- Interpretation of pricing metrics and KPIs
- Competitive gap analysis in pricing tools
- Roadmap decisions grounded in canonical knowledge
- Brazilian retail specifics (taxation, PMZ, margins, KVIs, benchmarks)

**What differentiates this skill from a generic prompt:**
1. Traceable canonical base — concepts extracted from 9 technical pricing books
   and complementary web research, with declared sources
2. Brazilian specificity — PMZ, ICMS-ST, PIS/COFINS by tax regime, sector
   benchmarks — absent from any generic skill
3. Market gap awareness — analysis of 20 pricing tools with identified systemic
   gaps, useful for product differentiation decisions

---

## Repository structure

```
pricing-pm-skill/
  SKILL.md                ← main protocol (automatically read by Claude Code)
  pricing_kb_core.md      ← canonical pricing knowledge (18 domains)
  pricing_competitive.md  ← competitive map of 20 tools + market gaps
  pricing_brazil.md       ← Brazilian retail specifics (bilingual EN/PT)
```

---

## Installation in Claude Code

### Option 1 — Direct clone

```bash
cd /mnt/skills/user
git clone https://github.com/Baroni33/pricing-pm-skill pricing-pm
```

### Option 2 — Manual download

Download the four files and place them in `/mnt/skills/user/pricing-pm/`.

### Verifying installation

In Claude Code, the skill appears automatically when the conversation context
is identified as related to product pricing. You can also activate it explicitly:

```
Use the pricing-pm skill for [your task]
```

---

## How to use

The skill works as a reasoning partner — you bring the problem, it brings domain
depth. Usage examples:

**Evaluating a feature:**
```
I'm thinking of adding a promotion simulation to the platform. The user sets
a discount and sees the estimated impact on volume and margin. Does it make
sense? What should I consider?
```

**Making a product decision:**
```
Should I prioritize pricing by store cluster or by individual store?
The client has 150 stores across 8 states.
```

**Interpreting a metric:**
```
The average competitive index for destination categories is at 108.
What does this indicate and how should I react as a product manager?
```

**Understanding a concept:**
```
What is price realization and how does it apply to a physical retail
pricing platform?
```

---

## Knowledge base

The skill was built from:

**Canonical pricing books:**
- Simon, H. *Confessions of the Pricing Man*
- Phillips, R.L. *Pricing and Revenue Optimization* (2nd ed.)
- Simon, H. *True Profit!*
- Özer, Ö.; Phillips, R.L. (eds.) *The Oxford Handbook of Pricing Management*
- Nagle, T.T.; Müller, G. *The Strategy and Tactics of Pricing*
- Simon, H.; Fassnacht, M. *Price Management*
- Talluri, K.T.; van Ryzin, G.J. *The Theory and Practice of Revenue Management*
- Cohen, M.C. et al. *Demand Prediction in Retail*
- Rao, V.R. (ed.) *Handbook of Pricing Research in Marketing*

**Complementary web research (Mar/2026):**
McKinsey, BCG, NielsenIQ, Simon-Kucher, Pricefx, Zilliant, Blue Yonder,
CONFAZ, ABRAS, ABRAFARMA, SBVC, IEMI and others.

**Competitive tool analysis (Mar/2026):**
20 pricing platforms mapped through public research from 5 AI models
(GPT, Gemini, Grok, DeepSeek, Claude), validated against official sources.

---

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR.

The core principle: every factual claim needs a verifiable primary source.
Knowledge without traceability does not get merged.

**Priority contributions:**
- New pricing domains (revenue management, SaaS/subscriptions, services)
- Expansion to other LATAM markets
- Pricing tools not covered in the competitive analysis
- Verifiable sector benchmarks for Brazilian or LATAM retail

---

## Roadmap

- [x] v1.0 — Base skill: Pricing platform PM
- [ ] v1.1 — Enrichment with official Brazilian sources (CONFAZ, ABRAS, ABRAFARMA)
- [ ] v2.0 — Pricing strategy skill (product end-user)
- [ ] v2.1 — Channel pricing skill
- [ ] v2.2 — Pricing governance skill

---

## License

[Creative Commons Attribution-ShareAlike 4.0 International](LICENSE.md)

You may use, adapt and distribute this skill freely, including commercially,
provided that:
1. You give credit to the original author
2. You distribute derivatives under the same license

---

*Built from 9 canonical pricing books, complementary web research and competitive
analysis of 20 retail pricing tools.*
