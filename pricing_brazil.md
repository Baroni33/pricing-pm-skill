# Pricing — Especificidades do Varejo Brasileiro (D19, mar/2026)

> Domínio 19 da base de conhecimento canônica de pricing.
> Fonte: documentação operacional interna do setor de varejo brasileiro
> + pesquisa web complementar (mar/2026).
> Nenhum livro internacional cobre este material com profundidade operacional.

---

## Estrutura tributária — conceitos essenciais para pricing

### Por que a tributação é crítica para pricing no Brasil

O sistema tributário brasileiro cria uma camada de complexidade que afeta
diretamente o cálculo de margem, PMZ e preço de venda. Sistemas de pricing
internacionais não tratam disso nativamente — é o principal gap de localização
de qualquer ferramenta global no Brasil.

### Impostos relevantes para o varejo

| Imposto | Natureza | Gera crédito para o varejo? |
|---|---|---|
| IPI | Indireto | Não — incorporado ao custo bruto |
| ICMS | Indireto | Sim (não ST) |
| ICMS-ST | Substituição tributária | Não — incorporado ao custo |
| PIS | Indireto | Sim (regime não cumulativo) |
| COFINS | Indireto | Sim (regime não cumulativo) |
| FCP | Sobre a venda | Não |

### ICMS-ST (Substituição Tributária)

**Conceito:** O fabricante/importador recolhe antecipadamente o ICMS de toda a
cadeia com base em uma MVA (Margem de Valor Agregado) presumida. O varejo que
recebe mercadoria com ST não paga ICMS na saída — o imposto já foi recolhido.

**Fórmula de cálculo da ST:**
```
ST = ((C × (1+IPI%) × (1+MVA%)) × (1−RBC%) × ICMS_P%) − (C × ICMS_I%)
```
Onde: C = custo bruto, MVA = margem de valor agregado, RBC = redução da base de
cálculo, ICMS_P = alíquota interna, ICMS_I = alíquota interestadual.

**MVA ajustado para operações interestaduais:**
```
MVA_ajustado = [(1 + MVA_ST_original) × (1 − ALQ_inter) / (1 − ALQ_intra)] − 1
```
Regra: se ALQ_intra < ALQ_inter, usar MVA original sem ajuste. Fonte: CONFAZ.

### Regimes de PIS/COFINS

| Regime | PIS | COFINS | Crédito permitido |
|---|---|---|---|
| Cumulativo | 0,65% | 3% | Não |
| Não cumulativo | 1,65% | 7,6% | Sim |
| Monofásico | Recolhido na origem | — | Não |

---

## Estrutura de custos no varejo brasileiro

### Hierarquia de conceitos de custo

| Conceito | Definição | Uso |
|---|---|---|
| Preço de compra / Valor negociado | Valor acordado com fornecedor, sem IPI | Geração de pedido |
| Custo bruto (CB) | Preço de compra × (1 + IPI%) | Base para cálculo de impostos |
| Custo líquido (CL) / CMV | CB menos impostos creditáveis | Cálculo de margem e PMZ |

### Fórmulas de custo líquido por cenário tributário

**Com ST + PIS/COFINS polifásico:**
```
CL = C × (1+IPI%) + ST − PIS − COFINS
```

**Com ST + PIS/COFINS monofásico:**
```
CL = C × (1+IPI%) + ST
```

**Sem ST + PIS/COFINS polifásico:**
```
CL = C × (1+IPI%) − ICMS_c − PIS − COFINS
```

**Sem ST + PIS/COFINS monofásico:**
```
CL = C × (1+IPI%) − ICMS_c
```

---

## PMZ — Preço Margem Zero

### Definição

PMZ (Preço de Lucro Zero ou Breakeven Price) é o preço de venda bruto no qual
a margem de contribuição é zero — cobre exatamente o custo líquido e os impostos
da venda, sem sobrar nada em caixa. É o **floor absoluto de precificação** no
varejo brasileiro.

### Derivação

Se Mg% = 1 − (CL/PVL) e PMZ é quando Mg% = 0:
```
CL = PVL = PMZ × (1 − Σ_impostos_na_venda)
PMZ = CL / (1 − Σ_impostos_na_venda)
```

### Determinação do Σ impostos sem dados fiscais diretos

```
Σ_impostos = 1 − (PVL_vigente / PVB_vigente)
```
Usando preços vigentes do mesmo item na mesma loja. A estrutura fiscal não muda
dentro da mesma UF.

### PMZ por cenário de venda

| Cenário | PVL |
|---|---|
| Com ST + PIS/COFINS polifásico | PVB × (1 − PIS% − COFINS% − FCP%) |
| Com ST + PIS/COFINS monofásico | PVB × (1 − FCP%) |
| Sem ST + PIS/COFINS polifásico | PVB × (1 − PIS/COFINS% − ICMS_P% − FCP%) |
| Sem ST + PIS/COFINS monofásico | PVB × (1 − ICMS_P% − FCP%) |

### PMZ com média ponderada de estoque

```
PMZ_novo = (PMZ₁ × E₁ + PMZ₂ × E₂) / (E₁ + E₂)
```
Existe um PMZ por CD e um por loja, formados pelo estoque de cada unidade.
PMZ médio da empresa = média ponderada pelo estoque de cada unidade (loja + CD).

---

## Margens no varejo brasileiro

### Margem financeira (cash margin)

```
MF = VB − IV − CMV = VL − CL
Mg% = MF / VL = (VL − CL) / VL = 1 − (CL / VL)
```

### Simplificação operacional

```
Mg% = 1 − (PMZ / PVB)
PVB = PMZ / (1 − Mg%)   [formação de preço a partir da margem objetiva]
```

### Markup vs margem

Markup (PVB = Custo × (1 + markup%)) não é adequado para o varejo brasileiro
com estrutura tributária completa — ignora os impostos na saída.

### Margem recomposta (com verba de sellout)

Em promoções com verba de sellout da indústria:
```
MgR% = (MF + VSO) / PVL = (PVL × Mg% + VSO) / PVL
```
Onde VSO = verba de sellout unitária × unidades vendidas no período.

---

## Nomenclatura de preços no varejo brasileiro

| Conceito | Definição |
|---|---|
| Preço sugerido | Formado pela margem objetiva da categoria sobre o PMZ |
| Preço psicológico | Ajustado para efeito perceptivo (9,99 ao invés de 10,01) |
| Preço vigente | Preço praticado no PDV no momento atual (regular ou promocional) |
| Preço regular | Não promocional; em regra é o preço sugerido ajustado psicologicamente |
| Preço promocional | Dentro de uma dinâmica de ação de marketing para impulsionar venda |
| PVB (Preço de Venda Bruto) | Preço faturado ao consumidor, incluindo impostos indiretos |
| PVL (Preço de Venda Líquido) | PVB menos os impostos sobre a venda |
| PMZ | PVB com margem zero; floor absoluto de precificação |
| Margem objetiva | % atribuído a produtos de um nível mercadológico para formação de preço |

---

## Estratégias de precificação no varejo brasileiro

### EDLP vs High-Low

**EDLP (Every Day Low Price):** Preço consistentemente baixo sem promoções
frequentes. Proposta de valor baseada em previsibilidade e confiança.

**High-Low:** Preços regulares mais altos com promoções frequentes e profundas.
Gera tráfego mas erode a referência de preço ao longo do tempo.

Não há recomendação universal — depende do posicionamento do varejista, perfil
do shopper e dinâmica competitiva local.

### PSM (Price Sensitivity Meter) — van Westendorp

Quatro pontos críticos apurados em pesquisa com consumidores:
- **Too Cheap:** tão baixo que gera dúvida sobre qualidade
- **Cheap/Bargain:** percebido como barato mas aceitável
- **Expensive:** começa a parecer caro
- **Too Expensive:** preço inaceitável — rejeição

**OPP (Optimal Price Point):** Interseção entre "Too Cheap" e "Too Expensive" —
preço com maior aceitabilidade líquida.

### KVIs (Known Value Items) no varejo brasileiro

Critérios de identificação (em ordem):
1. Filtro ABC — itens de maior faturamento
2. Penetração de item — % de compradores que incluem o item na cesta
3. Elasticidade — itens mais sensíveis a preço
4. Posição competitiva — itens monitorados e comparados ativamente pelo shopper
5. Clusterização por praça/perfil de loja

---

## Indicadores operacionais do varejo brasileiro

### Sell-through
```
Sell-through = (Vendido / Recebido) × 100
```
| Faixa | Avaliação |
|---|---|
| 60–80% | Bom |
| ≥ 80% | Ideal |
| Sazonais | Quanto maior melhor — objetivo de zerar |

### Sell in / Sell out / Sell through
- **Sell in:** venda do fornecedor/indústria para o varejo (B2B)
- **Sell out:** venda do varejo ao consumidor (B2C)
- **Sell through:** % do que foi recebido (sell in) que foi vendido ao consumidor

### ROAS vs ROI promocional
- **ROAS:** Receita atribuída / Custo da campanha (usa venda bruta)
- **ROI:** (Receita × Margem − Custo) / Custo (usa margem — reflete rentabilidade real)

---

## Análise promocional no varejo brasileiro

### Uplift
```
Uplift = Venda_promocional − Baseline_estimado
```
Medir por: tratamento vs controle (lojas/SKUs sem promo) ou baseline contrafactual.
Antes/depois simples é metodologia fraca.

### Canibalização
```
Taxa de canibalização = Vendas perdidas nos substitutos / Vendas do item promocional
```
Medir via elasticidade cruzada e análise de cesta.

### Halo e Horn
- **Halo:** percepção positiva que se espalha ao sortimento adjacente
- **Horn:** percepção negativa que contamina a categoria
- **Halo líquido** = Halo bruto − Canibalização

### Ganho total da promoção
```
ΔReceita_total = ΔReceita_item + ΔReceita_halo − ΔReceita_canibalização
ΔCash_total    = ΔCash_item + ΔCash_halo − ΔCash_canibalização − Custo_verba
```

### Análise visual — gráfico de bolhas 4 quadrantes

Eixo X = Δvenda% vs baseline; Eixo Y = Δmargem% vs baseline.
Origem nos valores médios do agregado.

| Quadrante | Característica | Interpretação |
|---|---|---|
| Q1 | ↑venda / ↑margem | Ideal — priorizar |
| Q2 | ↑venda / ↓margem | Tráfego mas destrutivo — avaliar ROI |
| Q3 | ↓venda / ↓margem | Ineficaz — eliminar |
| Q4 | ↓venda / ↑margem | Margem preservada mas sem tráfego |

---

## Sazonalidade no varejo brasileiro

### Sazonalidade multiescala

| Escala | Padrão |
|---|---|
| Anual | Natal, Dia das Mães, Páscoa, Black Friday, Dia dos Pais |
| Mensal | Concentração no início do mês (recebimento de salários) |
| Semanal/intrassemanal | Fins de semana; padrões variam por categoria |

### Índice sazonal diário

Razão entre a venda média de um dia específico e a venda média anual diária.
Permite ajustar previsões e metas por dia do ano.

**Datas móveis (Páscoa, Carnaval):** Deslocam o pico de venda entre anos.
O índice sazonal precisa ser ajustado por deslocamento temporal para evitar
erro de forecast.

---

## Markdown no varejo brasileiro

**Contexto:** Remarcação progressiva para escoamento, especialmente em categorias
sazonais (moda, eletrônicos, alimentos com validade).

**Calendário progressivo:** A profundidade do desconto aumenta conforme o tempo
restante da temporada e o sell-through acumulado. Considera:
- Sell-through atual vs meta
- Custo de capital do estoque parado
- Custo de armazenagem
- Risco de vencimento/obsolescência
- Margem residual mínima aceitável (acima do PMZ)

**Regra operacional:** comparar custo de capital + armazenagem + risco de não
vender vs perda de margem pelo desconto adicional.

---

## Benchmarks do varejo brasileiro

### Margem bruta por segmento (referência — players públicos, não médias auditadas)

| Segmento | Faixa observada | Fonte |
|---|---|---|
| Moda/Apparel | 50–65% | Renner 2025; IEMI/SBVC |
| Farmácias | 30–38% | Nissei 2025; ABRAFARMA 2024 |
| Eletroeletrônicos | 15–22% | Magalu 3T25 |
| Material de construção | 25–32% | Quero-Quedo 2025 |
| Supermercados/Grocery | 20–28% | ABRAS 2025 |

### Sell-through por segmento (referência operacional)

| Segmento | Referência | Observação |
|---|---|---|
| Moda | 60–75% em preço cheio | Full price na temporada |
| Eletroeletrônicos | 85%+ | Giro rápido por obsolescência |
| Alimentos perecíveis | 95%+ | Foco em quebra zero |
| Sazonais | Quanto maior melhor | Objetivo de zerar |

### Frequência de atualização de preço por canal

| Canal | Frequência típica |
|---|---|
| E-commerce (top players) | 2–12× por dia |
| Físico com ESL | 1× por dia |
| Físico com etiqueta papel | 1–2× por semana |

---

## Estoque no varejo brasileiro

### Tipos de estoque

| Conceito | Definição |
|---|---|
| Estoque disponível | Mercadoria em condições de venda |
| Estoque negativo | Erro de entrada/saída — tratar como zero nas análises |
| Estoque loja | Quantidade em cada unidade/loja |
| Estoque CD disponível | Ainda não alocado/faturado para nenhuma loja |
| Estoque CD alocado | Distribuído para loja, ainda não faturado |
| Estoque CD faturado | NF de transferência já emitida |
| Estoque em trânsito | Faturado com NF de frete emitida, em deslocamento CD→loja |

### Dados de venda confiáveis para pricing

A venda recebida deve estar com estornos, cancelamentos e devoluções abatidos.
Dados brutos de PDV sem esse tratamento corrompem qualquer análise de margem
ou elasticidade.

---

## Aspectos tributários — referências para verificação

**Portal Nacional da Substituição Tributária:** Referência oficial para MVA por
produto e estado. Consultar para alíquotas atualizadas.

**Convênio ICMS 142/18 (CONFAZ):** Base legal para ST. Regras de MVA ajustado.

**Recuperação fiscal (ICMS-ST em transferências interestaduais):** Direito ao
ressarcimento quando o preço efetivo de venda é inferior à base presumida (MVA).
Fórmula e procedimento variam por UF — não há fórmula nacional única.
Referência legal: STF RE 593.849.

**Limites do skill:** Este arquivo documenta os conceitos e fórmulas tributárias
para pricing, não substitui consulta jurídica/fiscal para decisões de compliance.
