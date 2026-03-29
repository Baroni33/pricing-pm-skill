# Pricing Competitive Map — Ferramentas de Pricing (mar/2026)

> Síntese do Domínio 20. Base: pesquisa pública de 5 modelos de IA (GPT, Gemini,
> Grok, DeepSeek, Claude) sobre 20 ferramentas, validada contra sites oficiais,
> G2, Capterra e Gartner. Status: ✅ Confirmado / ⚠️ Parcial / ❌ Não localizado.

---

## Classificação de status de capacidade

| Status | Significado |
|---|---|
| ✅ | Evidência pública clara em site oficial, help center ou caso documentado |
| ⚠️ | Evidência existe mas sem módulo dedicado ou profundidade suficiente |
| ❌ | Ausência de evidência pública verificável |

**Distinção crítica preservada em toda análise:**
- Motor de regras ≠ otimização por IA/ML
- Monitoramento competitivo ≠ otimização de preço
- Promoção de consumidor ≠ rebate/agreement B2B

---

## Categoria 1 — Ciclo completo (base + promoção + markdown)

> Ferramentas que cobrem os três horizontes de pricing em uma plataforma.

### Revionics (Aptos)
**Posicionamento:** Enterprise retail global — grocery, specialty, omnichannel.
Clientes: Coop Alleanza 3.0 (350 lojas), Panda Retail, Tractor Supply.

| Capacidade | Status |
|---|---|
| Otimização de preço base com IA/ML | ✅ |
| Otimização de promoções | ✅ |
| Otimização de markdown/clearance | ✅ |
| Pricing por loja / zona de preço | ✅ |
| Simulações what-if / cenários | ✅ |
| Monitoramento competitivo (crawling nativo) | ⚠️ — depende de dados externos |
| Workflow de aprovação / governança | ⚠️ — não documentado publicamente |
| Coleta de preço em loja física | ❌ |

**KPIs:** profit lift, ROI de promoções, sell-through, price perception index.
**Diferencial:** Conversational Analytics (GenAI + RAG) lançado jan/2025.

---

### Profimetrics (itim)
**Posicionamento:** Mid-market a enterprise — grocery, non-food, farmácias.
**Destaque:** **Brasil é mercado declarado** — clientes incluem Grupo Mateus,
Grupo Amigão, Coop BR, Makro, Eroski.

| Capacidade | Status |
|---|---|
| Otimização de preço base com IA/ML | ✅ |
| Otimização de promoções | ✅ |
| Otimização de markdown/clearance | ✅ |
| Pricing por loja / zona de preço | ✅ |
| Simulações what-if / cenários | ✅ |
| Workflow de aprovação / governança | ✅ |
| Monitoramento competitivo (crawling nativo) | ⚠️ |
| API para execução de preços | ❌ — não localizado publicamente |
| Coleta de preço em loja física | ❌ |

**KPIs documentados:** gross margin improvement (19%→25% em grocer $1.5bn / 6 anos),
sell-through, promo uplift, revenue lift (2–10%).

---

### Competera
**Posicionamento:** Enterprise/mid-market omnichannel — grocery, eletrônicos.
Clientes: Unilever, Starboard Cruise Services/LVMH.

| Capacidade | Status |
|---|---|
| Otimização de preço base com IA/ML | ✅ — deep learning, 930 modelos/cliente |
| Otimização de promoções | ✅ |
| Otimização de markdown/clearance | ✅ |
| Monitoramento competitivo (crawling nativo) | ✅ — atualização 2h, 99% SLA |
| Pricing por loja / zona | ✅ — store-level lançado jan/2025 |
| Simulações what-if / cenários | ✅ |
| Workflow de aprovação / governança | ⚠️ |
| Coleta de preço em loja física | ❌ |

**KPIs:** recuperação de lucro +6% médio, redução de tempo de repricing 90%.

---

### Blue Yonder (JDA Pricing)
**Posicionamento:** Enterprise global — supply chain + pricing integrados.
Clientes: Walmart, Walgreens, HEINEKEN.

| Capacidade | Status |
|---|---|
| Otimização de preço base com IA/ML | ✅ — 200+ fatores de demanda |
| Otimização de promoções | ✅ |
| Otimização de markdown/clearance | ✅ |
| Pricing por loja / zona | ✅ |
| Monitoramento competitivo (crawling nativo) | ❌ |
| Workflow de aprovação / governança | ⚠️ |
| Coleta de preço em loja física | ❌ |

**Atenção:** pricing é módulo dentro de plataforma massiva de supply chain.
Custo de implementação > $100K/ano. Complexidade de integração muito alta.

---

## Categoria 2 — Enterprise PO&M / B2B

> Plataformas de price optimization & management para B2B. **Nenhuma é adequada
> para varejo B2C** — markdown sazonal, promoção ao consumidor e gestão de gôndola
> estão fora de escopo.

### Pricefx
**Posicionamento:** Manufacturing, distribution, B2B enterprise. SAP Endorsed App.
**Benchmark de documentação:** knowledge base público mais completo do mercado.

| Capacidade | Status |
|---|---|
| Otimização de preço base com IA/ML | ✅ — 125+ AI agents |
| Simulações what-if / cenários | ✅ |
| Motor de regras | ✅ |
| Workflow de aprovação / governança | ✅ — melhor documentado do mercado |
| Analytics e dashboards | ✅ |
| Integração com ERP | ✅ — SAP S/4HANA Premium Certified |
| API para execução | ✅ — REST JSON-based |
| Otimização de markdown/clearance | ❌ — B2B, fora de escopo |
| Monitoramento competitivo (crawling) | ⚠️ |
| Pricing por loja / zona | ❌ |
| Coleta física PDV | ❌ |

**KPIs:** margin improvement 8,4% médio; price realization; price waterfall.
**Pricefx como referência:** use para benchmark de governança, workflow e APIs.

---

### PROS Smart POM / Conga
**Posicionamento:** B2B enterprise — manufacturing, distribution.
**Nota:** PROS B2B renomeado para Conga em 2025 — risco de roadmap durante transição.

Forte em: governança, workflows multi-step, APIs real-time (dezenas de milhões de
price requests/dia), integração ERP/CRM/CPQ.
Fraco em: tudo de varejo B2C — promoção, markdown, pricing por loja.

---

### Zilliant
**Posicionamento:** B2B pricing lifecycle management — manufacturing, distribution.

Forte em: price optimization com ML, scenarios com GenAI (linguagem natural),
governance, APIs (Real-Time Pricing Engine).
Fraco em: varejo B2C em geral.

---

## Categoria 3 — Monitoramento competitivo e repricing

> **Aviso crítico:** Todas as ferramentas desta categoria fazem repricing baseado
> em regras — **não realizam otimização de preço por elasticidade de demanda**.
> Monitoramento + regra automática ≠ pricing optimization.

### Wiser Solutions
Destaque único: **in-store intelligence** — field audits em lojas físicas (10K+
lojas). Único player global com coleta física em escala documentada.
Forte em: monitoramento web (14B produtos/dia), dashboards, APIs.
Fraco em: otimização real, promoção, markdown, workflow.

### Minderest
Destaque: **in-store price monitoring** como feature diferencial. 40+ países.
Dynamic pricing via produto separado (Reactev) — não integrado ao monitoramento.

### Omnia Retail
Forte em: Pricing Strategy Tree™ (regras), monitoramento (crawling próprio até
por minuto), APIs. G2 Leader Winter 2026.
Gap confirmado por usuário: "Analytics on assortment level needs to be done
outside of Omnia".

### Prisync / Price2Spy
Ferramentas SMB de monitoramento + repricing por regra. Sem otimização.

---

## Categoria 4 — Varejo digital / marketplaces

### Quicklizard
**Destaque:** a ferramenta desta categoria mais próxima de otimização real.
Listada em bolsa (TASE). Clientes: Sephora, John Lewis.

| Capacidade | Status |
|---|---|
| Otimização de preço base com IA/ML | ✅ |
| Otimização de promoções | ✅ |
| Otimização de markdown/clearance | ✅ |
| Monitoramento competitivo | ✅ |
| Simulações (A/B testing) | ✅ |
| Motor de regras | ✅ |
| APIs | ✅ |
| Workflow de aprovação | ⚠️ |
| Coleta física | ❌ |

### Repricer.com / Netrivals (Lengow)
Especialistas em marketplace repricing (Amazon, eBay). Rule-based.
Fora de escopo para varejo físico ou e-commerce próprio estratégico.

---

## Categoria 5 — Brasil

### InfoPrice
**Diferencial único no Brasil:** SmartPrice — hardware patenteado de coleta
de preços em loja física + pesquisadores em campo. 1.000 produtos em 30 min.
Único player com escala de coleta física no Brasil.

| Capacidade | Status |
|---|---|
| Otimização de preço base com IA/ML | ✅ — IPA |
| Otimização de promoções | ✅ |
| Monitoramento competitivo (web + físico) | ✅ |
| Pricing por loja / cluster | ✅ |
| Workflow de governança | ⚠️ |
| Coleta de preço em loja física | ✅ — **capacidade core e patenteada** |
| API para execução | ❌ — não confirmado em fontes atuais |

---

### Precifica
Forte em monitoramento e otimização por IA. Case: Lojas MM (+24% margem / 92 dias).
Monitoramento inclui frete por CEP. ERP integration confirmada.
Coleta física: etiquetas eletrônicas mencionadas (Forum E-Commerce BR 2024) —
não é modelo de pesquisadores como InfoPrice.

---

### Predify (Neogrid)
Origem em PMEs, crescendo via aquisição pela Neogrid (supply chain).
Destaque: **explicabilidade da IA** — mostra impacto de cada variável na decisão.
Raro no mercado BR. Workflow de aprovação documentado (único BR).
Gap: API não confirmada pós-aquisição.

---

### Pricemet (PRIXSIA)
Combina software de pricing + pesquisa de preços online e offline.
Coleta offline com pesquisadores em campo em todo o Brasil.
Gap: documentação pública escassa — difícil avaliar sem demo.

---

### Proffer
**Nicho:** farmácias e redes farmacêuticas (80+ redes, 2.000+ lojas).
**Diferencial único no mercado BR:** modelagem explícita de canibalismo em
promoções — único player que documenta isso publicamente.
Gap: API não confirmada; workflow de aprovação não localizado.

---

## Gaps sistêmicos do mercado

> O que nenhuma ferramenta cobre adequadamente — oportunidades reais de produto.

**Gap 1 — Ciclo fechado completo**
O ciclo ideal: monitorar → otimizar → aprovar → executar → medir causalmente →
aprender → recalibrar. Nenhuma ferramenta documenta publicamente o ciclo inteiro
com medição causal fechada.

**Gap 2 — Promoções subdocumentadas em toda a indústria**
Mesmo quando a plataforma "faz promo", geralmente faltam:
- Uplift incremental causal (com baseline contrafactual real)
- ROI completo com halo e canibalização líquidos
- Supplier funding / verba integrada
- Pós-análise fechada com aprendizado para próxima campanha

**Gap 3 — Monitoramento ≠ otimização**
A maioria dos "AI pricing" do mercado entrega: crawling + alerta + regra automática
+ seguir mercado. Isso é diferente de: elasticidade real + otimização multiobjetivo
+ causal inference.

**Gap 4 — Markdown concentrado em poucos líderes**
Aparece convincentemente apenas em Revionics, Profimetrics, Competera, Blue Yonder
e Quicklizard. Nos demais: ausente ou é apenas "desconto/repricing".

**Gap 5 — Complexidade tributária brasileira ignorada**
Nenhuma plataforma global integra nativamente ICMS por UF, ST no cálculo de preço
ideal, PIS/COFINS por regime ou PMZ. Gap crítico para pricing correto no Brasil.

**Gap 6 — Canibalização em promoção de múltiplos SKUs**
Proffer (BR) é o único player que documenta explicitamente. Nas demais, o impacto
cruzado de uma promoção em outros SKUs não é modelado.

**Gap 7 — Auditoria física integrada ao ciclo de pricing**
O elo entre coleta física, preço executado, benchmark competitivo local e
recomendação automatizada existe apenas fragmentado — InfoPrice no Brasil e
Wiser/Minderest globalmente.

**Gap 8 — Transparência de IA (glass-box)**
A maioria opera como caixa preta. Exceções parciais: Competera (20+ fatores
declarados), Quicklizard ("glass-box platform"), Predify (mostra impacto de cada
variável).

**Gap 9 — Pricing por loja / zona real vs discurso**
Vários vendors falam em "omnichannel" mas poucos provam zone pricing operacional
com clustering, store-specific optimization e diferenciação robusta por praça.

**Gap 10 — Omnichannel B2B2C**
Nenhuma ferramenta cobre adequadamente o varejista que vende B2C (consumidor
final) e B2B (atacado, revendedores, HORECA) com estratégias diferenciadas em
uma única plataforma.
