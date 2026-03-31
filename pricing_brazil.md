# Pricing — Brazilian Retail Specifics (D19, Mar/2026)

> Domain 19 of the canonical pricing knowledge base.
> Source: operational documentation from the Brazilian retail sector
> + complementary web research (Mar/2026).
> No international pricing book covers this material with operational depth.
>
> **Language note:** Technical terminology, formulas and regulatory references
> are kept in Portuguese where translation would lose precision (PMZ, ICMS-ST,
> MVA, PIS/COFINS). All explanations and context are in English.

---

## Tax structure — essential concepts for pricing in Brazil

### Why taxation is critical for pricing in Brazil

The Brazilian tax system creates a layer of complexity that directly affects
margin calculation, PMZ and selling price. International pricing systems do not
handle this natively — it is the primary localization gap for any global tool
operating in Brazil.

### Key taxes for retail

| Tax | Nature | Generates credit for retail? |
|---|---|---|
| IPI (Excise tax) | Indirect | No — added to gross cost |
| ICMS (State VAT) | Indirect | Yes (non-ST) |
| ICMS-ST (Tax substitution) | Advance collection | No — added to cost |
| PIS (Social contribution) | Indirect | Yes (non-cumulative regime) |
| COFINS (Social contribution) | Indirect | Yes (non-cumulative regime) |
| FCP (Poverty fund) | On sale | No |

### ICMS-ST (Substituição Tributária — Tax Substitution)

**Concept:** The manufacturer/importer pays ICMS for the entire chain in advance,
based on a presumed MVA (Margem de Valor Agregado — Value Added Margin) defined
by the state. Retailers receiving goods with ST do not pay ICMS on the sale —
it has already been collected.

**ST calculation formula:**
```
ST = ((C × (1+IPI%) × (1+MVA%)) × (1−RBC%) × ICMS_P%) − (C × ICMS_I%)
```
Where: C = gross cost, MVA = value added margin, RBC = base reduction percentage,
ICMS_P = internal (intra-state) rate, ICMS_I = interstate rate.

**Adjusted MVA for interstate operations:**
```
MVA_ajustado = [(1 + MVA_ST_original) × (1 − ALQ_inter) / (1 − ALQ_intra)] − 1
```
Rule: if ALQ_intra < ALQ_inter, use original MVA without adjustment.
Official source: CONFAZ (National Council of Finance Policy).

### PIS/COFINS regimes

| Regime | PIS | COFINS | Credit allowed |
|---|---|---|---|
| Cumulative | 0.65% | 3% | No |
| Non-cumulative | 1.65% | 7.6% | Yes |
| Monophasic | Collected at source | — | No |

---

## Cost structure in Brazilian retail

### Cost concept hierarchy

| Concept | Definition | Use |
|---|---|---|
| Purchase price / Negotiated price | Agreed value with supplier, excluding IPI | Purchase order generation |
| Gross cost (Custo Bruto / CB) | Purchase price × (1 + IPI%) | Base for tax calculations |
| Net cost (Custo Líquido / CL) / COGS | CB minus creditable taxes | Margin and PMZ calculation |

### Net cost formulas by tax scenario

**With ST + polyphasic PIS/COFINS:**
```
CL = C × (1+IPI%) + ST − PIS − COFINS
```

**With ST + monophasic PIS/COFINS:**
```
CL = C × (1+IPI%) + ST
```

**Without ST + polyphasic PIS/COFINS:**
```
CL = C × (1+IPI%) − ICMS_c − PIS − COFINS
```

**Without ST + monophasic PIS/COFINS:**
```
CL = C × (1+IPI%) − ICMS_c
```

---

## PMZ — Preço Margem Zero (Zero-Margin Price / Break-even Price)

### Definition

PMZ is the gross selling price at which the contribution margin is zero — it
exactly covers the net cost and taxes on the sale, with nothing left in cash.
It is the **absolute pricing floor** in Brazilian retail.

### Derivation

If Mg% = 1 − (CL/PVL) and PMZ occurs when Mg% = 0:
```
CL = PVL = PMZ × (1 − Σ_taxes_on_sale)
PMZ = CL / (1 − Σ_taxes_on_sale)
```

### Determining Σ taxes without direct fiscal data

```
Σ_taxes = 1 − (PVL_current / PVB_current)
```
Using current prices for the same item in the same store. The tax structure
does not change within the same Brazilian state (UF).

### PMZ by sale scenario

| Scenario | PVL (Net Selling Price) |
|---|---|
| With ST + polyphasic PIS/COFINS | PVB × (1 − PIS% − COFINS% − FCP%) |
| With ST + monophasic PIS/COFINS | PVB × (1 − FCP%) |
| Without ST + polyphasic PIS/COFINS | PVB × (1 − PIS/COFINS% − ICMS_P% − FCP%) |
| Without ST + monophasic PIS/COFINS | PVB × (1 − ICMS_P% − FCP%) |

**Legend:** PVB = Preço de Venda Bruto (gross selling price); PVL = Preço de
Venda Líquido (net selling price, after deducting taxes on sale).

### PMZ using weighted average inventory

```
PMZ_new = (PMZ₁ × I₁ + PMZ₂ × I₂) / (I₁ + I₂)
```
There is one PMZ per distribution center (CD) and one per store, formed by
each unit's inventory. Company-wide average PMZ = weighted average by each
unit's inventory (stores + DCs).

---

## Margins in Brazilian retail

### Financial margin (cash margin)

```
MF (Margem Financeira) = VL − CL   [R$ amount]
Mg% = MF / VL = (VL − CL) / VL = 1 − (CL / VL)
```

### Operational shortcut

```
Mg% = 1 − (PMZ / PVB)
PVB = PMZ / (1 − Mg%)   [price formation from target margin]
```

### Markup vs margin

Markup (PVB = Cost × (1 + markup%)) is not appropriate for Brazilian retail
with a full tax structure — it ignores taxes on the sale.

### Recomposed margin (with sell-out trade fund)

In promotions with manufacturer sell-out funds (verba de sellout):
```
MgR% = (MF + VSO) / PVL = (PVL × Mg% + VSO) / PVL
```
Where VSO = unit sell-out fund × units sold during the campaign period.

---

## Brazilian retail price terminology

| Portuguese term | English equivalent | Definition |
|---|---|---|
| Preço sugerido | Suggested price | Formed by applying the category's target margin to the PMZ |
| Preço psicológico | Psychological price | Adjusted for perceptual effect (R$9.99 instead of R$10.01) |
| Preço vigente | Current price | Price practiced at the POS right now (regular or promotional) |
| Preço regular | Regular price | Non-promotional; typically the suggested price with psychological adjustment |
| Preço promocional | Promotional price | Price set within a marketing action to drive sales |
| PVB | Gross selling price | Price billed to the consumer, including indirect taxes |
| PVL | Net selling price | PVB minus taxes on the sale |
| PMZ | Zero-margin price | Gross price at zero margin; absolute floor |
| Margem objetiva | Target margin | % assigned to products of a merchandise level for price formation |

---

## Pricing strategies in Brazilian retail

### EDLP vs High-Low

**EDLP (Every Day Low Price):** Consistently low price without frequent
promotions. Value proposition based on predictability and trust.

**High-Low:** Higher regular prices with frequent deep promotions. Generates
traffic but erodes price reference over time.

No universal recommendation — depends on retailer positioning, shopper
profile and local competitive dynamics.

### PSM (Price Sensitivity Meter) — van Westendorp

Four critical points measured in consumer research:
- **Too Cheap:** so low that quality is doubted
- **Cheap/Bargain:** perceived as cheap but acceptable
- **Expensive:** starting to seem expensive
- **Too Expensive:** unacceptable price — rejection

**OPP (Optimal Price Point):** Intersection of "Too Cheap" and "Too Expensive"
curves — the price with maximum net acceptability.

### KVIs (Known Value Items) in Brazilian retail

Identification criteria (in order):
1. ABC filter — highest revenue items
2. Item penetration — % of shoppers including the item in their basket
3. Elasticity — most price-sensitive items
4. Competitive position — items actively compared by shoppers
5. Clustering by trade area/store profile

---

## Brazilian retail operational indicators

### Sell-through
```
Sell-through = (Sold / Received) × 100
```
| Range | Assessment |
|---|---|
| 60–80% | Good |
| ≥ 80% | Ideal |
| Seasonal items | Higher is better — aim to zero out |

### Sell in / Sell out / Sell through
- **Sell in:** manufacturer/industry sale to retail (B2B)
- **Sell out:** retail sale to end consumer (B2C)
- **Sell through:** % of what was received (sell in) that was sold to the consumer

### ROAS vs Promotional ROI
- **ROAS:** Attributed revenue / Campaign cost (uses gross sales)
- **ROI:** (Revenue × Margin − Cost) / Cost (uses margin — reflects real profitability)

---

## Promotional analysis in Brazilian retail

### Uplift
```
Uplift = Promotional_sales − Estimated_baseline
```
Measure by: treatment vs control (stores/SKUs without promotion) or counterfactual
baseline. Simple before/after is weak methodology.

### Cannibalization
```
Cannibalization rate = Lost sales in substitutes / Promoted item sales
```
Measure via cross-elasticity and basket analysis.

### Halo and Horn
- **Halo:** positive perception spreading to adjacent assortment
- **Horn:** negative perception contaminating the category
- **Net halo** = Gross halo − Cannibalization

### Total promotion gain
```
ΔRevenue_total = ΔRevenue_item + ΔRevenue_halo − ΔRevenue_cannibalization
ΔCash_total    = ΔCash_item + ΔCash_halo − ΔCash_cannibalization − Trade_fund_cost
```

### Visual analysis — 4-quadrant bubble chart

X-axis = Δsales% vs baseline; Y-axis = Δmargin% vs baseline.
Origin at aggregate average values.

| Quadrant | Characteristic | Interpretation |
|---|---|---|
| Q1 | ↑sales / ↑margin | Ideal — prioritize |
| Q2 | ↑sales / ↓margin | Traffic but value-destroying — evaluate ROI |
| Q3 | ↓sales / ↓margin | Ineffective — eliminate |
| Q4 | ↓sales / ↑margin | Margin preserved but no traffic |

---

## Seasonality in Brazilian retail

### Multi-scale seasonality

| Scale | Pattern |
|---|---|
| Annual | Christmas, Mother's Day, Easter, Black Friday, Father's Day |
| Monthly | Concentration at the start of the month (payroll receipt) |
| Weekly/intra-week | Weekends; patterns vary by category |

### Daily seasonal index

Ratio of average sales on a specific day to the annual daily average. Enables
forecast and target adjustment by day of the year.

**Moveable dates (Easter, Carnival):** Shift the sales peak between years.
The seasonal index must be adjusted by temporal displacement to avoid forecast
error.

---

## Markdown in Brazilian retail

**Context:** Progressive repricing for sell-off, especially in seasonal
categories (fashion, electronics, foods with expiration dates).

**Progressive calendar:** Discount depth increases with time remaining in the
season and cumulative sell-through. Decision considers:
- Current sell-through vs target
- Capital cost of idle inventory
- Storage cost
- Expiration/obsolescence risk
- Minimum acceptable residual margin (above PMZ)

**Operational rule:** Compare capital cost + storage + risk of not selling vs
margin loss from the additional discount.

---

## Brazilian retail benchmarks

### Gross margin by segment (reference — public company reports, not audited averages)

| Segment | Observed range | Source |
|---|---|---|
| Fashion/Apparel | 50–65% | Renner 2025; IEMI/SBVC |
| Pharmacies | 30–38% | Nissei 2025; ABRAFARMA 2024 |
| Consumer electronics | 15–22% | Magalu 3Q25 |
| Home improvement | 25–32% | Quero-Quero 2025 |
| Supermarkets/Grocery | 20–28% | ABRAS 2025 |

### Sell-through by segment (operational reference)

| Segment | Reference | Note |
|---|---|---|
| Fashion | 60–75% at full price | Full-price during season |
| Consumer electronics | 85%+ | Fast turnover due to obsolescence |
| Perishable food | 95%+ | Focus on zero waste |
| Seasonal items | Higher is better | Target: zero out |

### Price update frequency by channel

| Channel | Typical frequency |
|---|---|
| E-commerce (top players) | 2–12× per day |
| Physical store with ESL | 1× per day |
| Physical store with paper label | 1–2× per week |

---

## Inventory in Brazilian retail

### Inventory types

| Concept (PT) | English equivalent | Definition |
|---|---|---|
| Estoque disponível | Available inventory | Goods fit for sale |
| Estoque negativo | Negative inventory | Entry/exit error — treat as zero in analyses |
| Estoque loja | Store inventory | Quantity at each store unit |
| Estoque CD disponível | DC available inventory | Not yet allocated or invoiced to any store |
| Estoque CD alocado | DC allocated inventory | Distributed to a store, not yet invoiced |
| Estoque CD faturado | DC invoiced inventory | Transfer invoice already issued |
| Estoque em trânsito | In-transit inventory | Invoiced with freight note issued, in transit DC→store |

### Reliable sales data for pricing

Sales data received must have reversals, cancellations and returns already
deducted. Raw POS data without this treatment corrupts any margin or elasticity
analysis.

---

## Tax regulatory references

**Portal Nacional da Substituição Tributária (CONFAZ):** Official reference
for MVA by product and state. Consult for updated rates.

**Convênio ICMS 142/18 (CONFAZ):** Legal basis for ST. MVA adjustment rules.

**ICMS-ST tax recovery in interstate transfers:** Right to reimbursement when
the effective sale price to the consumer is below the presumed base (MVA).
Formula and procedure vary by state — no single national formula exists.
Legal reference: STF RE 593.849.

**Skill limits:** This file documents the tax concepts and formulas for pricing
purposes. It does not replace legal/fiscal consultation for compliance decisions.
