# Pricing Knowledge Base — Core (v3, Mar/2026)

> Canonical synthesis of 18 pricing domains + complementary web research.
> Primary source: 9 technical pricing books (Simon, Phillips, Nagle/Müller,
> Oxford Handbook, Talluri/van Ryzin, Cohen et al., Rao, Varley).
> Web-sourced additions marked with [web].

---

## D1 — Pricing Fundamentals and Theory

**Value and WTP:** Price is the capture of customer-perceived value. WTP
(willingness to pay) is the ceiling — above it, no transaction. The goal of
pricing is to approach WTP without exceeding the rejection point.

**Price reference:** Consumers evaluate prices against internal anchors
(memory) and external anchors (displayed price, competition). Changing the
anchor changes perception without changing the price. Product implication: how
a price is displayed matters as much as the value.

**Charm pricing (9-endings):** Prices ending in 9 reduce cost perception via
the left-digit effect (left-to-right processing). Robust effect, but exact
mechanism still disputed in the literature.

**Fairness:** Consumers reject prices perceived as unfair even when WTP is
higher. Dynamic pricing needs a perceptible justification to avoid backlash.
Dual entitlement rule: cost increases justify price increases; raising prices
due to demand increases is not perceived as fair.

**Price as quality signal:** In low-information categories, high price signals
quality. Lowering price may reduce conversion on premium products. No universal
operational rule — depends on category and shopper profile.

---

## D2 — Pricing Structures and Models

**Cost-plus:** Cost + markup. A method, not a strategy. Ignores WTP and
competition. Adequate only as a floor check, never as a primary method.

**Value-based pricing:** Price based on customer-perceived value relative to
the alternative. Phillips: impractical in pure form. Nagle/Müller: viable with
segmentation discipline and value communication. Product consensus: it is the
strategic north, not the direct operational method.

**Economy pricing [web]:** Permanent low-price positioning with a lean
structure and no-frills offering, targeting maximum price-sensitive segments.
Different from penetration (temporary) and cost-plus (method). Application:
first-price private label, "essential" product lines.

**Dynamic pricing:** Prices that change in response to demand, time, inventory
or competition. Divergence: Phillips accepts myopic optimization (react to
current state); Simon/Fassnacht insist on modeling competitive reaction and
long-run equilibrium. Product implication: dynamic pricing without frequency
caps and fairness rules generates backlash.

**Penetration vs skimming:** Penetration enters low to gain share and raises
prices later; skimming enters high and descends over the product lifecycle. No
universal rule — depends on diffusion, network effects, competition and
early-adopter contribution margin.

---

## D3 — Elasticity and Demand

**Price elasticity:** ε = %ΔQ / %ΔP. Elastic: |ε| > 1 (price reduction
increases revenue). Inelastic: |ε| < 1 (price increase raises revenue).
Unitary: |ε| = 1 (revenue unchanged).

**Cross elasticity:** εᵢⱼ = %ΔQᵢ / %ΔPⱼ. Positive = substitutes (price of j
rises, demand for i rises). Negative = complements. Sign convention differs
between Phillips and Oxford/Simon — verify before implementing.

**Elasticity by channel:** E-commerce is typically more elastic than physical
store for the same SKU (easier price comparison). More robust coverage in
Phillips and Oxford.

**Demand models for pricing:** No universally superior model. Linear/log-log
regression, fixed effects, decision trees, clustering and Prophet coexist.
Performance depends on the case and data quality. Product implication: the
product should support different models, not impose a single one.

**Counterfactual baseline [web]:** To measure promotional lift:
```
Lift% = (Period_Sales − Baseline) / Baseline × 100
```
Baseline = expected sales without promotion (via time-series model). Simple
before/after is weak methodology — inflates measured lift.

---

## D4 — Price Segmentation

**Price fences:** Mechanisms that separate segments with different WTP and
prevent arbitrage. Examples: time restrictions (advance purchase), format
(package size), channel (app vs store), identification (loyalty card).

**Versioning:** Offering versions of the same product at different prices to
capture different WTP tiers. Phillips: practical boundary with group pricing is
blurred. Oxford: versioning is a separately definable strategy.

**1st/2nd/3rd degree price discrimination:** Terminological inconsistency
between Phillips and Oxford/Simon. Substantively: 1st = individualized price;
2nd = self-selection by quantity/version; 3rd = segmentation by identifiable
group (student, senior, region).

**Loyalty segmentation:** Literature does not resolve whether promotions and
loyalty programs increase or weaken loyalty — mixed evidence. Product
implication: loyalty pricing requires cannibalization control between new and
returning customers.

---

## D5 — Competitive Intelligence and Market Positioning

**Competitive Index (CI) [web]:**
```
CI_item   = (Own price / Competitive reference price) × 100
CI_average = Σ(weight_i × CI_i) / Σ(weight_i)   [volume-weighted]
```
Operational benchmarks: KVIs → CI between 97–100; background/long tail → CI
between 103–110. Denominator varies: lowest competitor, mean, median, reference
competitor — choice defines what the CI measures.

**KVIs (Known Value Items):** Products whose price shoppers know and use to
evaluate the store's price image. Identification criteria:
1. ABC filter (highest revenue items)
2. Item penetration (% of baskets containing the item)
3. Elasticity (most price-sensitive items)
4. Competitive position (items actively compared by shoppers)
5. Clustering by trade area/store profile

**Price wars:** Consensus on the damage — price wars destroy the entire
industry's margin. Exit: Nagle/Müller prioritizes strategic communication and
deterrence; Phillips prioritizes small adjustments and competitive perception
shifts.

**Seller 1P vs 3P in marketplaces [web]:**
- 1P: marketplace buys and resells; controls the final price
- 3P: seller lists and sets price; pays take rate on the sale
Product implication: in platforms with marketplace data, 1P/3P distinction
affects how competitor pricing should be interpreted.

**Price violator (MAP violator) [web]:** Seller who advertises or sells below
MAP, MSRP floor, or other contractual/commercial price floor. Enforcement
protocol: warning → supply/trade fund suspension → contract termination.

---

## D6 — Cost Structure and Margins

**Cost hierarchy for pricing:**
- Variable cost: very short-run floor (below this, better not to sell)
- Fixed + variable cost (break-even): long-run floor
- Opportunity cost: real cost of selling at a low price when you could sell
  higher

**Step cost (semi-variable cost) [web]:** Cost that "jumps" when volume
exceeds the capacity threshold of an interval. Break-even formula per tier:
```
Break-even_tier = Fixed_cost_of_tier / Unit_contribution_margin
```
Implication: do not treat as linear in price simulation — overestimates margin
near tier boundary.

**Gross margin vs contribution margin:** Gross margin = (Revenue − COGS) /
Revenue. Contribution margin = (Price − Unit variable cost). For pricing
decisions, contribution margin is more relevant. For benchmarking and
communication, gross margin is the standard.

**Volume vs margin trade-off:** Phillips/Oxford formalize as
contribution/profit frontier. Varley and Simon emphasize turnover + margin as
managerial reading. No contradiction — different framings for different
contexts.

**GMROI [web]:**
```
GMROI = Gross profit / Average inventory at cost
       = Gross margin% × Inventory turnover
```
Benchmarks: supermarkets 3.5–4.5; fashion 2.0–2.5; electronics 1.8–2.2.
General reference: > 1 = positive gross return; ~2 = good general threshold.

---

## D7 — Promotions and Promotional Pricing

**Promotional mechanics types:** Direct discount (% off, $ off), BOGO, bundle,
cashback, coupon, TPR (temporary price reduction), feature+display. Each
mechanic has a distinct demand response profile.

**Promotional ROI [web]:** Nielsen/NIQ framework:
```
Incremental Sales = Total Sales − Baseline
Trade Return      = Incremental Sales − Incremental Cost
Trade Efficiency  = Trade Return / Dollar Invested
```
Extension with halo/cannibalization (operational derivation, not canonical):
```
Net_ROI = (Incremental_margin + Net_halo − Cannibalization
           − Trade_fund − Execution) / Total_investment
```
McKinsey: practice typically stops before fully quantifying halo.

**Halo and Horn:** Halo = positive perception spreading to adjacent assortment.
Horn = negative perception contaminating the category. Net halo = Gross halo −
Cannibalization.

**Chronic promotion:** Reduces consumer price reference over time. High
frequency weakens the effect of each individual promotion. Divergence: Oxford
records mixed findings; Simon/Fassnacht are more cautious against high frequency.

**EDLP vs High-Low:** EDLP = consistently low price without frequent
promotions. High-Low = high regular price with frequent deep promotions. No
universal recommendation — depends on competitive context, category and
consumer profile.

---

## D8 — Categories and Product Portfolio

**Category role:**
| Role | Description |
|---|---|
| Destination | Shopper goes to the store primarily for this category |
| Routine | Purchased frequently; base of regular traffic |
| Occasional/Seasonal | Purchased at specific moments |
| Convenience | Purchased for proximity; low price comparison |

**Product sensitivity:**
- Super-sensitive (KVI): shopper knows the price and actively compares
- Sensitive: moderate comparison
- Insensitive: decision by convenience or habit

**ABC curve:** A = ~20% of SKUs = ~80% of revenue. Application: differentiated
pricing policies by tier — manual for A, automated rules for B and C.

**Long tail pricing [web]:** BCG framework for low-turnover SKUs:
1. Cost transparency (including SKU complexity cost)
2. Review of insufficient contributions
3. Automated rules: MAX(floor price/min margin, reference_competitor × premium)

**Cannibalization:** Promoting one item reduces sales of close substitutes.
Cannibalization rate = Lost sales in substitutes / Promoted item sales.
Measure via cross-elasticity and basket analysis.

---

## D9 — Channels and Omnichannel

**Channel conflict:** When the direct channel competes with distribution
partners. Too-aggressive direct channel pricing destroys the indirect channel.
Too-high direct channel pricing loses its reason to exist.

**Price parity vs channel differentiation:** Varley: consistency across channels
is sustainable long-term. Simon/Fassnacht: channel differentiation is
economically justifiable but generates fairness risk. Phillips: differentiation
justified by different costs and WTP per channel. No universal rule.

**App vs web vs store pricing [web]:** App typically with additional discount to
incentivize adoption. Web = standard digital price. Physical store = regular
price with possible product/service exclusivity. Risk: fairness risk if the
consumer discovers price differences without communicated justification.

**Banner pricing [web]:** Differentiated pricing by banner/format within the
same multi-banner retail group, reflecting distinct positioning of each format.
Operationally stable concept; no formal theoretical framework equivalent to zone
pricing in canonical literature.

---

## D10 — Rules, Parametrization and Governance

**Rule hierarchy:** Precedence order matters — KVI rule overrides category
rule, which overrides department rule. Without explicit hierarchy, conflicts
produce unpredictable results.

**Mandatory pricing constraints:** Absolute floor (break-even price or cost +
minimum margin), fairness ceiling (maximum increase per period), psychological
rounding rules, and channel parity rules where applicable.

**Approval workflow:** Approval rate [web]:
```
Approval Rate = Approved prices / Proposed prices × 100
```
Healthy benchmark > 85%. Low rate indicates poorly calibrated algorithm or
overly restrictive approval thresholds. Weak KPI in isolation — segment by
exception type, margin range and category.

**Price realization [web]:**
```
List Realization = Realized price (invoice/pocket) / List price × 100
```
Simon-Kucher 2025: global average of 43% price realization cross-industry.
Retail B2B/wholesale: typical range 85–92%. Critical: fix which realized price
enters the numerator before calculating.

---

## D11 — Pricing in Physical Retail

**Store-level pricing:** Price by store or cluster is the standard in enterprise
grocery. Tension between local pricing (captures competitive and demand
variation) and centralized pricing (consistency and operational efficiency).
No universal rule — depends on number of stores, trade area heterogeneity and
analytical capacity.

**Zone pricing:** Grouping stores by competitive and demographic profile to
price as a group rather than individually. Reduces complexity without losing
all local granularity.

**In-store price collection:** Update frequency in physical store limited by
operational cost of label replacement. ESL (electronic shelf label) enables
daily updates. Paper label: typically 1–2× per week.

**Catchment area and demographics:** The socioeconomic profile of the trade
area affects local WTP and price sensitivity. Zone pricing should incorporate
local demographic data, not just competitive data.

---

## D12 — E-commerce and Digital Pricing

**Automated repricing:** Cycle: monitor → optimize → execute → measure. Most
market repricers do monitor + rule-based execution; optimization by real
elasticity is rare.

**Digital price personalization:** Phillips: market-of-one pricing unlikely to
become universal standard — fairness and backlash risk. Price Management: in
practice, market observed more individualized discounts than fully individualized
prices.

**Buy box in marketplaces:** Contested by price, fulfillment and seller metrics.
Winning the buy box below margin floor destroys value.

**Search intent pricing [web]:** Practice of modulating price or ranking based
on detected search intent (informational vs transactional). No canonical
academic framework — it is an e-commerce/AI search tools practice.

**Shipping as component of total price:** Partitioned pricing (separate
shipping) can improve product value perception. Free shipping can destroy
profit even when commercially attractive. No universal rule.

---

## D13 — Pricing Strategy

**Price positioning:** The decision of where to position on the premium/mid/
value spectrum is strategic and must precede tactical pricing decisions.
Changing price positioning is costly and slow — requires consistent
communication over time.

**Launch pricing:** Normative frameworks: skimming (enter high, descend) or
penetration (enter low, ascend). Observed practice: many companies simply match
the competitive level at launch without an explicit strategy. Product implication:
the system must support both strategies, not impose one.

**Pricing in crisis/recession:** Nagle/Müller: strong caution against price
cuts to gain share. Confessions: in some cases, crisis justifies maintaining or
raising prices if value delivered to the target segment remains high.

**Communicating price changes:** Price Management: transparency and advertising.
Nagle/Müller: policy discipline and give-get hierarchy. Consensus: communication
matters — how and why the price changed affects fairness perception as much as
the change itself.

---

## D14 — Consumer Behavior and Pricing

**Relevant cognitive biases:** Left-digit effect (9-endings), anchoring (displayed
price affects perception of real price), decoy effect (third option manipulates
choice between two), framing (discount vs original price affects value perception).

**Sensitivity by profile:** Evidence of relationship between demographics and
search behavior, but no unified demographic price sensitivity framework in
canonical literature.

**Urgency and scarcity:** Urgency (time-limited) raises WTP in travel/services —
more robust coverage. Perceived scarcity (limited quantity) appears as luxury
pricing and sold-out situations — indirect coverage.

**Loyalty and premium:** Mixed evidence on whether promotions increase or weaken
loyalty. In trade promotions, brand loyalty and retailer loyalty can push
behaviors in opposite directions.

---

## D15 — Pricing Metrics and Measurement

**Canonical pricing KPIs:**

| KPI | Formula | Use |
|---|---|---|
| Gross margin | Gross profit / Net revenue | Benchmarking and P&L |
| Contribution margin | (Price − VCu) × Q | SKU-level pricing decision |
| GMROI | Gross profit / Avg inventory at cost | Inventory efficiency |
| CI (Competitive Index) | Own price / Ref price × 100 | Competitive position |
| Price realization | Realized price / List price × 100 | Pricing governance |
| Sell-through | Sales / Received × 100 | Inventory/markdown management |
| Promotional lift | (Sales − Baseline) / Baseline × 100 | Promotion effectiveness |
| RPU (Revenue per unit) [web] | Total revenue / Units sold | Mix shift monitoring |

**Competitive monitoring coverage [web]:**
```
SKU coverage   = Monitored SKUs / Target SKUs × 100
Match rate     = Valid-match SKUs / Target SKUs × 100
Freshness      = Observations within SLA / Expected × 100
```
KVI benchmark: match coverage > 80%. Long tail: > 40%.
Critical distinction: exact match (identical EAN) ≠ equivalent match (similar
attributes).

**Margin erosion from chronic promotion:** Oxford records mixed findings.
Price Management and Retail Product Management: managerially critical position
on frequent promotions. Product implication: the system must measure, not just
report.

---

## D16 — Pricing Technology and Tools

**Pricing engine architecture [web]:** REST + JSON as dominant standard.
Documented latency: Zilliant < 100ms (SLA 99.99%); Pricefx REST JSON-based
API. Use cases: price check (synchronous), price push (asynchronous), batch
calculation (periodic).

**Product matching [web]:** Criteria in order of reliability:
1. Hard match: identical EAN/GTIN/UPC
2. Soft match: brand + model + attributes (NLP/ML)
3. Image match: visual similarity (CNN)
4. Human review: low confidence or missing code

Exact match and equivalent match must not feed the same KPI without confidence
level tagging.

**Data quality:** "Garbage in, garbage out" is a pricing axiom. Sales data
without treatment of reversals, cancellations and returns corrupts any elasticity
model.

**Technology vs strategy tension:** Oxford and Nagle/Müller: technology without
strategy/process is a mistake. The base recognizes that well-integrated advanced
software expands the possible — but analytical and organizational maturity must
keep pace.

---

## D17 — B2B Pricing

**Structural differences B2B vs B2C:**
- B2B: negotiated prices, contracts, volume discounts, strategic customer
- B2C: published prices, individual transactions, volume by segment

**B2B price waterfall:** List price → Invoice price → Pocket price → Pocket
margin. Each "step" is a discount or concession. Price realization measures how
much of the list price reaches the pocket price.

**Buyer power:** Large buyers have negotiating power that forces concessions.
Nagle: strategic defense and proactive policies. Price Management: objective
measurement via scoring model. Not a contradiction — approaches for different
moments.

**Volume discounts:** Useful as self-selection mechanism (segmentation by
volume). Oxford warns against volume discounts without verifiable purchase
commitments — creates obligation without buyer commitment.

---

## D18 — Ethics, Regulation and Legal Aspects

**Price fixing (cartel):** Coordination of prices between competitors is illegal
in virtually all jurisdictions. Real risk in platforms that monitor competition
in real time — algorithms reacting in sequence can be interpreted as tacit
coordination.

**Price discrimination:** Legally contingent — varies by jurisdiction and sector.
Robinson-Patman Act (USA) prohibits price discrimination between competing
buyers. Brazil: regulation via CADE.

**Predatory pricing (dumping):** Pricing below cost with intent to eliminate
competitors. Not to be confused with legitimate penetration pricing.

**Consumer transparency:** Regulation requires price clarity. Digital pricing
must display the final price including shipping before checkout.

**Excessive pricing (price gouging):** Exploitation of dominant position to
charge excessive prices. Not universally defined — regulation via CADE in Brazil.

---

## D19 — Brazilian Retail Specifics

> Full detail in `pricing_brazil.md`. Key formulas summarized here.

**PMZ (Zero-Margin Price / Break-even Price):**
```
PMZ = Net_cost / (1 − Σ_taxes_on_sale)
```
Absolute pricing floor in Brazilian retail. Calculated as weighted average
by inventory: PMZ_new = (PMZ₁×I₁ + PMZ₂×I₂) / (I₁+I₂).

**Net cost (CL) formation:**
```
Gross cost (CB) = Purchase price × (1 + IPI%)
Net cost (CL)   = CB − creditable taxes (ICMS, PIS, COFINS per tax regime)
```

**Net margin (cash margin):**
```
FM  = NR − NС   (Financial Margin in R$)
Mg% = FM / NR = 1 − (NC / NR)
GSP = PMZ / (1 − Mg%)   [price formation from target margin]
```

**Sell-through:**
```
Sell-through = (Sold / Received) × 100
```
Brazilian benchmarks: 60–80% good; ≥80% ideal; seasonals: aim to zero out.

**Adjusted MVA (ICMS-ST) [official source: CONFAZ]:**
```
MVA_adjusted = [(1 + MVA_ST_original) × (1 − ALQ_inter) / (1 − ALQ_intra)] − 1
```
Rule: if ALQ_intra < ALQ_inter, use original MVA without adjustment.

**Gross margin benchmarks by segment — Brazil [web]:**
| Segment | Observed range | Source |
|---|---|---|
| Fashion/Apparel | 50–65% | Renner 2025; IEMI/SBVC |
| Pharmacies | 30–38% | Nissei 2025; ABRAFARMA |
| Consumer electronics | 15–22% | Magalu 3Q25 |
| Home improvement | 25–32% | Quero-Quero 2025 |
| Supermarkets | 20–28% | ABRAS 2025 |

Note: benchmarks from public company reports — not audited sector averages.
