# Contributing Guide — pricing-pm-skill

Thank you for your interest in contributing. This skill was built with deliberate
methodological rigor — every claim needs a verifiable source. The guidelines
below exist to preserve that standard as the project grows.

---

## What this skill accepts as contributions

### ✅ Welcome

- **New concepts** with a canonical definition and verifiable source
- **Missing or incomplete formulas**, with a primary reference
- **Corrections** to conceptual or formula errors (with justification)
- **Benchmarks** from verifiable sources (trade associations, tier-1 consultancy
  reports, academic papers, public company financial reports)
- **New domain expansions** for pricing (channel strategy, revenue management,
  B2B pricing, service pricing) following the existing structure
- **Translations** of the skill into other languages
- **SKILL.md protocol adjustments** that improve reasoning or output patterns —
  with justification for why the change improves results

### ❌ Not accepted

- Claims without a verifiable source
- Benchmarks of unknown origin or from vendor marketing materials
  (vendor websites are not primary sources)
- Proprietary company content (product schemas, internal data, etc.)
- Definitions based solely on LLM training knowledge without backing in
  a primary source
- SKILL.md protocol changes without argued justification

---

## Required source standard

Every addition of factual content must include at least **one primary source**
from one of the categories below:

| Category | Examples |
|---|---|
| Technical books | Simon, Phillips, Nagle/Müller, Oxford Handbook, Talluri/van Ryzin |
| Academic papers | With verifiable DOI |
| Tier-1 consultancy reports | McKinsey, BCG, Bain, Oliver Wyman, Simon-Kucher |
| Trade associations | ABRAS, ABRAFARMA, SBVC, IEMI, FMI, GMA, ECR |
| Official sources (regulation/government) | CONFAZ, SEFAZ, Receita Federal, CADE |
| Verifiable technical documentation | Official tool sites, G2, Capterra, Gartner |
| Public financial statements | IR reports from listed companies |

**Minimum citation format:**
```
Source: [Author/Organization], [Title], [Year], [URL or DOI when available]
```

---

## How to contribute

### 1. Fork and branch

```bash
git fork https://github.com/Baroni33/pricing-pm-skill
git checkout -b feat/descriptive-contribution-name
```

Use descriptive prefixes for branches:
- `feat/` — new content
- `fix/` — error correction
- `docs/` — documentation improvement (README, CONTRIBUTING, etc.)
- `refactor/` — reorganization without content change

### 2. Make changes

Follow the formatting conventions of existing `.md` files.

For new concepts, use the standard structure:

```markdown
### [Number] [Concept name]

**Definition:** [operational or canonical definition]

**Formula:** [if applicable]
```
[formula in code block]
```

**Benchmark / normative reference:** [if it exists; state "Not located" if none]

**Product implication:** [what this means for a pricing PM]

**Source:** [primary reference per standard above]

**Note:** [if definition is not fully canonical, or if there is divergence
between sources]
```

### 3. Open a Pull Request

Use the template below in the PR body:

```
## What this contribution does

[Clear description of what was added, corrected or changed]

## File(s) modified

- [ ] SKILL.md
- [ ] pricing_kb_core.md
- [ ] pricing_competitive.md
- [ ] pricing_brazil.md
- [ ] Other: ___________

## Contribution type

- [ ] New concept / formula / benchmark
- [ ] Error correction
- [ ] Existing domain expansion
- [ ] New domain
- [ ] Protocol improvement (SKILL.md)
- [ ] Documentation

## Source(s) used

[List all primary sources — minimum one per new factual claim]

## Additional context

[Any information that helps with the review]
```

---

## Review process

The maintainer will review the PR focusing on:

1. **Source traceability** — does every new claim have a verifiable primary source?
2. **Conceptual consistency** — is the addition coherent with the rest of the domain?
3. **Level calibration** — is the content at the right level (intermediate pricing PM)?
4. **Product implication** — does the content have practical utility for product decisions?

PRs without a verifiable source will be asked to supplement before review.

---

## Public roadmap

Contributions are especially welcome on these topics:

- **Domains not yet covered:** advanced revenue management, service pricing,
  SaaS/subscription pricing, pharmaceutical pricing
- **International expansion:** pricing specifics for other LATAM markets
  (Argentina, Mexico, Colombia)
- **Additional tools:** pricing players not covered in the current competitive analysis
- **Sector benchmarks:** verifiable sector data for any Brazilian or LATAM
  retail segment

---

## Code of conduct

This project follows the basic principle that shared knowledge must be
traceable and honest. Contributions that mix verifiable claims with unsignaled
speculation will be asked to correct before merging.

Questions? Open an issue before starting work on a large contribution.
