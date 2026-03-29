# Pricing Knowledge Base — Core (v3, mar/2026)

> Destilação canônica dos 18 domínios de pricing + pesquisa web complementar.
> Fonte primária: 9 livros técnicos de pricing (Simon, Phillips, Nagle/Müller,
> Oxford Handbook, Talluri/van Ryzin, Cohen et al., Rao, Varley).
> Complementos web indicados com [web].

---

## D1 — Fundamentos e teoria de preço

**Valor e WTP:** Preço é a captura de valor percebido pelo cliente. WTP
(willingness to pay) é o teto — acima disso, sem transação. O objetivo de
pricing é se aproximar do WTP sem ultrapassar o ponto de rejeição.

**Referência de preço:** Consumidores avaliam preços contra âncoras internas
(memória) e externas (preço exibido, concorrência). Mudar a âncora muda a
percepção sem mudar o preço. Implicação de produto: a forma como o preço é
exibido importa tanto quanto o valor.

**Charm pricing (9-endings):** Preços terminados em 9 reduzem percepção de
custo via left-digit effect (processamento da esquerda para a direita). Efeito
robusto, mas mecanismo exato ainda disputado na literatura.

**Fairness:** Consumidores rejeitam preços percebidos como injustos mesmo que
WTP seja maior. Preços dinâmicos precisam de justificativa perceptível para
não gerar backlash. Regra dual de entitlement: aumentos de custo justificam
aumento de preço; aumentar preço por aumento de demanda não é percebido como
justo.

**Preço como sinal de qualidade:** Em categorias de baixa informação, preço
alto sinaliza qualidade. Reduzir preço pode reduzir conversão em produtos
premium. Não há regra operacional universal — depende da categoria e do shopper.

---

## D2 — Estruturas e modelos de precificação

**Cost-plus:** Custo + markup. Método, não estratégia. Ignora WTP e
competição. Adequado apenas como floor check, nunca como método primário.

**Value-based pricing:** Preço baseado no valor percebido pelo cliente relativo
à alternativa. Phillips: impraticável na forma pura. Nagle/Müller: viável com
disciplina de segmentação e comunicação de valor. Consenso de produto: é o
norte estratégico, não o método operacional direto.

**Economy pricing [web]:** Posicionamento permanente de baixo preço com
estrutura enxuta e oferta sem supérfluos. Diferente de penetration (temporário)
e cost-plus (método). Aplicação: private label de primeiro preço, linhas
"essencial".

**Dynamic pricing:** Preços que mudam em resposta a demanda, tempo, estoque ou
concorrência. Divergência: Phillips aceita otimização míope (reagir ao estado
atual); Simon/Fassnacht insistem em modelar reação competitiva e equilíbrio de
longo prazo. Implicação de produto: dynamic pricing sem teto de frequência e
regras de fairness gera backlash.

**Penetration vs skimming:** Penetração entra baixo para ganhar share e subir
depois; skimming entra alto e desce ao longo do ciclo de vida. Não há regra
universal — depende de difusão, network effects, competição e margem de
contribuição do early adopter.

---

## D3 — Elasticidade e demanda

**Elasticidade-preço:** ε = %ΔQ / %ΔP. Elástico: |ε| > 1 (redução de preço
aumenta receita). Inelástico: |ε| < 1 (aumento de preço aumenta receita).
Unitário: |ε| = 1 (receita inalterada).

**Elasticidade cruzada:** εᵢⱼ = %ΔQᵢ / %ΔPⱼ. Positiva = substitutos (preço
de j sobe, demanda de i sobe). Negativa = complementares. Sinal diverge entre
Phillips e Oxford/Simon — verificar convenção antes de implementar.

**Elasticidade por canal:** E-commerce tipicamente mais elástico que loja
física para o mesmo SKU (maior facilidade de comparação). Cobertura mais
robusta em Phillips e Oxford.

**Modelos de demanda para pricing:** Não há modelo universalmente superior.
Coexistem regressão linear/log-log, fixed effects, árvores de decisão,
clustering e Prophet. Desempenho depende do caso e da qualidade dos dados.
Implicação de produto: o produto deve suportar diferentes modelos, não impor
um único.

**Baseline contrafactual [web]:** Para medir lift promocional:
```
Lift% = (Vendas_período − Baseline) / Baseline × 100
```
Baseline = vendas esperadas sem promoção (via modelo de séries temporais).
Antes/depois puro é metodologia fraca — gera inflação de lift.

---

## D4 — Segmentação de preço

**Price fences:** Mecanismos que separam segmentos com WTP diferente e impedem
arbitragem. Exemplos: restrições temporais (antecipação), formato (tamanho de
embalagem), canal (app vs loja), identificação (cartão fidelidade).

**Versioning:** Oferecer versões do mesmo produto a preços diferentes para
capturar diferentes faixas de WTP. Phillips: fronteira prática com group pricing
é borrada. Oxford: versioning é estratégia separável.

**Discriminação de preço 1º/2º/3º grau:** Inconsistência terminológica entre
Phillips e Oxford/Simon. Substancialmente: 1º = preço individualizado; 2º =
auto-seleção por quantidade/versão; 3º = segmentação por grupo identificável
(estudante, sênior, região).

**Segmentação por fidelidade:** A literatura não resolve se promoções e loyalty
programs aumentam ou enfraquecem lealdade — evidência mista. Implicação de
produto: loyalty pricing exige controle de canibalização entre clientes novos
e recorrentes.

---

## D5 — Competitividade e inteligência de mercado

**Índice de Competitividade (IC) [web]:**
```
IC_item = (Preço próprio / Preço referência competitivo) × 100
IC_médio = Σ(peso_i × IC_i) / Σ(peso_i)   [ponderado por volume]
```
Benchmarks operacionais: KVIs → IC entre 97–100; background/long tail → IC entre
103–110. Denominador varia: menor concorrente, média, mediana, concorrente de
referência — escolha define o que o IC mede.

**KVIs (Known Value Items):** Produtos que os shoppers conhecem o preço e usam
para avaliar a imagem de preço da loja. Critérios de identificação:
1. Filtro ABC (maior faturamento)
2. Penetração de item (% de cestas com o item)
3. Elasticidade (itens mais sensíveis a preço)
4. Posição competitiva (itens comparados ativamente)
5. Clusterização por praça/perfil de loja

**Price wars:** Consenso sobre o dano — guerra de preços destrói margem de
toda a indústria. Saída: Nagle/Müller prioriza comunicação estratégica e
dissuasão; Phillips prioriza pequenos ajustes e mudança de percepção competitiva.

**Seller 1P vs 3P em marketplaces [web]:**
- 1P: marketplace compra e revende; controla o preço final
- 3P: seller lista e define preço; paga take rate sobre a venda
Implicação de produto: em plataformas com dados de marketplace, distinção 1P/3P
afeta como o preço do concorrente deve ser interpretado.

**Infrator de preço (MAP violator) [web]:** Seller que anuncia ou pratica preço
abaixo do MAP ou MSRP floor contratual. Protocolo de enforcement: aviso →
suspensão de fornecimento/verba → rescisão.

**Seller 1P vs 3P; Infrator de preço:** Não localizados como conceitos canônicos
em livros — definição operacional de mercado.

---

## D6 — Estrutura de custos e margens

**Hierarquia de custos para pricing:**
- Custo variável: floor de curtíssimo prazo (abaixo disso, melhor não vender)
- Custo fixo + variável (break-even): floor de longo prazo
- Custo de oportunidade: custo real de vender a preço baixo quando poderia vender
  mais caro

**Custo semi-fixo (step cost) [web]:** Custo que "salta" quando volume excede
capacidade do intervalo. Fórmula de break-even por faixa:
```
Break-even_faixa = Custo_fixo_da_faixa / Margem_de_contribuição_unitária
```
Implicação: não tratar como linear em simulação de preço — superestima margem
perto do limite da faixa.

**Margem bruta vs margem de contribuição:** Margem bruta = (Receita − CMV) /
Receita. Contribuição marginal = (Preço − Custo variável unitário). Para decisão
de pricing, contribuição marginal é mais relevante. Para benchmarking e
comunicação, margem bruta é o padrão.

**Trade-off volume vs margem:** Phillips/Oxford formalizam como fronteira de
contribuição/lucro. Varley e Simon enfatizam giro + margem como leitura gerencial.
Não há contradição — são enquadramentos diferentes para contextos diferentes.

**GMROI [web]:**
```
GMROI = Lucro bruto / Estoque médio a custo
       = Margem bruta% × Giro de estoque
```
Benchmarks: supermercados 3,5–4,5; moda 2,0–2,5; eletro 1,8–2,2.
Referência geral: > 1 = retorno bruto positivo; ~2 = bom patamar geral.

---

## D7 — Promoção e pricing promocional

**Tipos de mecânica promocional:** Desconto direto (% off, R$ off), BOGO,
bundle, cashback, cupom, TPR (temporary price reduction), feature+display.
Cada mecânica tem perfil distinto de resposta de demanda.

**ROI promocional [web]:** Framework Nielsen/NIQ:
```
Incremental Sales = Total Sales − Baseline
Trade Return      = Incremental Sales − Incremental Cost
Trade Efficiency  = Trade Return / Dollar Invested
```
Extensão com halo/canibalização (derivação operacional, não canônica):
```
ROI_líquido = (Margem_incremental + Halo_líquido − Canibalização
               − Verba − Execução) / Investimento_total
```
McKinsey: a prática normalmente para antes de quantificar halo completo.

**Halo e Horn:** Halo = percepção positiva que se espalha ao sortimento adjacente.
Horn = percepção negativa. Halo líquido = Halo bruto − Canibalização. Proffer
(BR) é o único player que documenta modelagem de canibalismo explicitamente.

**Promoção crônica:** Reduz preço de referência do consumidor ao longo do tempo.
Frequência elevada enfraquece o efeito de cada promoção individual. Divergência:
Oxford registra achados mistos; Simon/Fassnacht são mais cautelosos contra
frequência elevada.

**EDLP vs High-Low:** EDLP = preço baixo consistente sem promoções frequentes.
High-Low = preço regular alto com promoções profundas e frequentes. Confessions:
não há recomendação universal — depende do contexto competitivo, categoria e
perfil do consumidor.

---

## D8 — Categorias e portfólio de produtos

**Papel de categoria:**
| Papel | Descrição |
|---|---|
| Destino | Shopper vai à loja por esta categoria |
| Rotina | Comprado frequentemente; base do tráfego regular |
| Ocasional/Sazonal | Comprado em momentos específicos |
| Conveniência | Comprado por proximidade; baixa comparação de preço |

**Sensibilidade de produto:**
- Supersensível (KVI): shopper conhece o preço e compara ativamente
- Sensível: moderada comparação
- Insensível: decisão por conveniência ou hábito

**Curva ABC:** A = ~20% dos SKUs = ~80% do faturamento. Aplicação: políticas de
preço diferenciadas por tier — manual para A, regras automáticas para B e C.

**Long tail pricing [web]:** Framework BCG para SKUs de baixa rotação:
1. Transparência de custo (incluindo custo de complexidade do SKU)
2. Revisão de contribuições insuficientes
3. Regras automáticas: MAX(PMZ/margem mínima, concorrente_ref × prêmio)

**Canibalização:** Promoção de um item reduz vendas de substitutos próximos.
Taxa de canibalização = Vendas perdidas nos substitutos / Vendas do item
promocional. Medir via elasticidade cruzada e análise de cesta.

---

## D9 — Canais e omnichannel

**Conflito de canal:** Quando canal direto compete com parceiros de distribuição.
Preço no canal direto muito agressivo destrói canal indireto. Preço muito alto
no canal direto perde razão de ser.

**Paridade vs diferenciação por canal:** Varley: consistência entre canais é
sustentável no longo prazo. Simon/Fassnacht: diferenciação por canal é
economicamente justificável mas gera fairness risk. Phillips: diferenciação
justificada por custo e WTP diferente por canal. Não há regra universal.

**Pricing app vs web vs loja [web]:** App tipicamente com desconto adicional
para incentivar adoção. Web = preço digital padrão. Loja física = preço regular
com possível exclusividade de produto/serviço. Risco: fairness risk se o
consumidor descobrir diferença sem justificativa comunicada.

**Banner pricing [web]:** Preço diferenciado por bandeira dentro do mesmo grupo
varejista multibandeira, refletindo posicionamento distinto de cada formato.
Exemplos BR: GPA (Pão de Açúcar vs Extra), Carrefour (Hiper vs Bairro vs Express).
Conceito operacional estável; sem framework teórico formal equivalente a zone
pricing na literatura canônica.

---

## D10 — Regras, parametrização e governança

**Hierarquia de regras:** A ordem de precedência importa — regra de KVI
sobrescreve regra de categoria, que sobrescreve regra de departamento. Sem
hierarquia explícita, conflitos geram resultados imprevisíveis.

**Restrições obrigatórias de pricing:** Floor absoluto (PMZ ou custo + margem
mínima), ceiling de fairness (limite de aumento por período), regras de
arredondamento psicológico, e regras de paridade entre canais quando aplicável.

**Workflow de aprovação:** Taxa de aprovação [web]:
```
Approval Rate = Preços aprovados / Preços propostos × 100
```
Benchmark saudável > 85%. Taxa baixa indica algoritmo mal calibrado ou alçadas
excessivamente restritivas. KPI fraco isoladamente — segmentar por tipo de
exceção, faixa de margem e categoria.

**Price realization [web]:**
```
List Realization = Preço realizado (invoice/pocket) / Preço de lista × 100
```
Simon-Kucher 2025: média global de 43% de price realization cross-industry.
Varejo B2B/atacarejo: faixa típica 85–92%. Crítico: fixar qual preço realizado
entra no numerador antes de calcular.

---

## D11 — Pricing em varejo físico

**Store-level pricing:** Preço por loja ou cluster é o padrão em grocery
enterprise. Tensão entre pricing local (captura variação competitiva e de
demanda) e centralizado (consistência e eficiência operacional). Não há regra
universal — depende do número de lojas, heterogeneidade de praças e capacidade
analítica.

**Zone pricing:** Agrupamento de lojas por perfil competitivo e demográfico para
precificar em grupo em vez de individualmente. Reduz complexidade sem perder
toda a granularidade local.

**Coleta de preço em loja:** Frequência de atualização em loja física limitada
por custo operacional de troca de etiqueta. ESL (etiqueta eletrônica) viabiliza
atualização diária. Etiqueta papel: 1–2× por semana tipicamente.

**Catchment area e demographics:** O perfil socioeconômico do entorno afeta
WTP e sensibilidade a preço na loja. Pricing por zona deve incorporar dados
demográficos locais, não apenas dados competitivos.

---

## D12 — Pricing em e-commerce e digital

**Repricing automatizado:** Ciclo: monitorar → otimizar → executar → medir.
A maioria dos repricers de mercado faz monitorar + executar por regra; otimizar
por elasticidade real é raro.

**Personalização de preço digital:** Phillips: market-of-one pricing não tende
a virar padrão universal — risco de fairness e backlash. Price Management: na
prática, o mercado observou mais descontos individualizados do que preços
plenamente individualizados.

**Buy box em marketplaces:** Disputado por preço, fulfillment e métricas de
seller. Vencer o buy box com preço abaixo do piso de margem destrói valor.

**Search intent pricing [web]:** Prática de modular preço ou rankeamento
conforme intenção detectada na busca (informacional vs transacional). Sem
framework canônico acadêmico — é prática de ferramentas de e-commerce/AI search.

**Frete como componente do preço total:** Partitioned pricing (frete separado)
pode melhorar percepção de valor do produto. Free shipping pode destruir lucro
mesmo quando parece atraente comercialmente. Não há regra universal.

---

## D13 — Estratégia de pricing

**Price positioning:** A decisão de onde se posicionar no espectro
premium/mid/value é estratégica e deve preceder decisões táticas de preço.
Mudar posicionamento de preço é custoso e lento — requer comunicação consistente
ao longo do tempo.

**Pricing em lançamento:** Frameworks normativos: skimming (entra alto, desce)
ou penetração (entra baixo, sobe). Prática observada: muitas empresas seguem
o nível competitivo no lançamento sem estratégia explícita. Implicação de
produto: o sistema deve suportar ambas as estratégias, não impor uma.

**Pricing em crise/recessão:** Nagle/Müller: cautela forte contra price cuts
para ganhar share. Confessions: em alguns casos, crise justifica manter ou
subir preços se o valor entregue ao segmento-alvo continua alto.

**Comunicação de mudança de preço:** Price Management: transparência e
advertising. Nagle/Müller: disciplina de política e hierarquia de give-get.
Consenso: comunicação importa — como e por que o preço mudou afeta percepção
de fairness tanto quanto a mudança em si.

---

## D14 — Comportamento do consumidor e pricing

**Vieses cognitivos relevantes:** Left-digit effect (9-endings), anchoring
(preço exibido afeta percepção do preço real), decoy effect (terceira opção
manipula escolha entre as duas), framing (desconto vs preço original afeta
percepção de valor).

**Sensibilidade por perfil:** Há evidência de relação entre demographics e
search behavior, mas não há framework unificado de demographic price sensitivity
na literatura canônica.

**Urgência e escassez:** Urgência (tempo limitado) aumenta WTP em travel/
services — cobertura mais robusta. Escassez percebida (quantidade limitada)
aparece como luxury pricing e sold-out situations — cobertura indireta.

**Lealdade e premium:** Evidência mista sobre se promoções aumentam ou
enfraquecem lealdade. Em trade promotions, brand loyalty e retailer loyalty
podem empurrar comportamentos em sentidos opostos.

---

## D15 — Métricas e mensuração de pricing

**KPIs canônicos de pricing:**

| KPI | Fórmula | Uso |
|---|---|---|
| Margem bruta | Lucro bruto / Receita líquida | Benchmarking e DRE |
| Contribuição marginal | (Preço − CVu) × Q | Decisão de pricing por SKU |
| GMROI | Lucro bruto / Estoque médio a custo | Eficiência de estoque |
| IC (Índice de Competitividade) | Preço próprio / Preço ref × 100 | Posição competitiva |
| Price realization | Preço realizado / Preço lista × 100 | Governança de pricing |
| Sell-through | Vendas / Recebido × 100 | Gestão de estoque/markdown |
| Lift promocional | (Vendas − Baseline) / Baseline × 100 | Eficácia de promoção |
| RPU (Revenue per unit) [web] | Receita total / Unidades vendidas | Monitoramento de mix shift |

**Cobertura de monitoramento competitivo [web]:**
```
SKU coverage       = SKUs monitorados / SKUs-alvo × 100
Match rate         = SKUs com match válido / SKUs-alvo × 100
Freshness coverage = Observações dentro do SLA / Esperadas × 100
```
Benchmark KVI: match coverage > 80%. Long tail: > 40%.
Distinção crítica: exact match (EAN idêntico) ≠ equivalent match (atributos).

**Erosão de margem por promoção crônica:** Oxford registra achados mistos.
Price Management e Retail Product Management: posição gerencialmente crítica
à promoção frequente. Implicação de produto: o sistema deve medir, não apenas
reportar.

---

## D16 — Tecnologia e ferramentas de pricing

**Arquitetura de pricing engine [web]:** REST + JSON como padrão dominante.
Latência documentada: Zilliant < 100ms (SLA 99,99%); Pricefx REST API
JSON-based. Casos de uso: price check (síncrono), price push (assíncrono),
batch calculation (periódico).

**Product matching [web]:** Critérios em ordem de confiabilidade:
1. Hard match: EAN/GTIN/UPC idêntico
2. Soft match: marca + modelo + atributos (NLP/ML)
3. Image match: similaridade visual (CNN)
4. Revisão humana: baixa confiança ou ausência de código

Exact match e equivalent match não devem alimentar o mesmo KPI sem marcação
de confiança por nível.

**Qualidade de dado:** "Garbage in, garbage out" é axioma de pricing. Dados
de venda sem tratamento de estornos, cancelamentos e devoluções corrompem
qualquer modelo de elasticidade.

**Tensão tecnologia vs estratégia:** Oxford e Nagle/Müller: tecnologia sem
estratégia/processo é erro. A base reconhece que software avançado bem integrado
amplia o possível — mas maturidade analítica e organizacional precisa acompanhar.

---

## D17 — Pricing B2B

**Diferenças estruturais B2B vs B2C:**
- B2B: preços negociados, contratos, volume discounts, cliente estratégico
- B2C: preços publicados, transações individuais, volume por segmento

**Price waterfall B2B:** List price → Invoice price → Pocket price → Pocket
margin. Cada "degrau" é um desconto ou concessão. Price realization mede quanto
do list price chega ao pocket price.

**Buyer power:** Compradores grandes têm poder de negociação que força concessões.
Nagle: defesa estratégica e políticas proativas. Price Management: mensuração
objetiva via scoring model. Não é contradição — são abordagens para momentos
diferentes.

**Volume discounts:** Úteis como mecanismo de auto-seleção (segmentação por
volume). Oxford alerta contra descontos por volume sem garantias verificáveis de
compra — criam obrigação sem compromisso do comprador.

---

## D18 — Ética, regulação e aspectos legais

**Cartel de preço:** Coordenação de preços entre concorrentes é ilegal em
praticamente todas as jurisdições. Risco real em plataformas que monitoram
concorrência em tempo real — algoritmos que reagem em cadeia podem ser
interpretados como coordenação tácita.

**Discriminação de preço:** Legalmente contingente — varia por jurisdição e
setor. Robinson-Patman Act (EUA) proíbe discriminação de preço entre compradores
que competem entre si. No Brasil, regulação via CADE.

**Preço predatório (dumping):** Preço abaixo do custo com intenção de eliminar
concorrentes. Não se confunde com penetration pricing legítimo.

**Transparência ao consumidor:** Regulação brasileira (CDC) exige clareza na
exibição de preços. Pricing digital precisa exibir preço final incluindo frete
antes da finalização.

**Preço abusivo:** Exploração de posição dominante para praticar preços
excessivos. Definição jurídica não é universal — regulação via CADE no Brasil.

---

## D19 — Especificidades do varejo brasileiro

**PMZ (Preço Margem Zero):**
```
PMZ = CL / (1 − Σ_impostos_na_venda)
```
Onde CL = Custo Líquido (custo bruto menos impostos creditáveis).
Floor absoluto de precificação no varejo brasileiro. Calculado por média
ponderada de estoque: PMZ_novo = (PMZ₁×E₁ + PMZ₂×E₂) / (E₁+E₂).

**Estrutura tributária na formação de custo:**
```
Custo bruto (CB) = Preço de compra × (1 + IPI%)
Custo líquido (CL) = CB − impostos creditáveis (ICMS, PIS, COFINS conforme regime)
```
Cenários: com ST + PIS/COFINS polifásico; com ST + monofásico; sem ST.
Detalhe por cenário no arquivo `pricing_brazil.md`.

**Margem líquida (cash margin):**
```
MF = VL − CL   (Margem Financeira em R$)
Mg% = MF / VL = 1 − (CL / VL)
PVB = PMZ / (1 − Mg%)   [formação de preço a partir da margem objetiva]
```

**Sell-through:**
```
Sell-through = (Vendido / Recebido) × 100
```
Benchmarks operacionais BR: 60–80% bom; ≥80% ideal; sazonais: zerar o estoque.

**Papel de categoria no varejo BR:** Destino / Rotina / Ocasional / Conveniência.
Ver D8.

**KVIs no varejo BR:** Filtro ABC → penetração → elasticidade → posição
competitiva → clusterização por praça.

**EDLP vs High-Low no varejo BR:** Não há recomendação universal — depende do
posicionamento do varejista, do perfil do shopper e da dinâmica competitiva local.

**MVA ajustado (ICMS-ST) [web]:**
```
MVA_ajustado = [(1 + MVA_ST_original) × (1 − ALQ_inter) / (1 − ALQ_intra)] − 1
```
Se ALQ_intra < ALQ_inter: usar MVA original sem ajuste. Fonte: CONFAZ.

**Benchmarks de margem bruta por segmento BR [web]:**
| Segmento | Faixa observada | Fonte |
|---|---|---|
| Moda | 50–65% | Renner 2025; IEMI/SBVC |
| Farmácias | 30–38% | Nissei 2025; ABRAFARMA |
| Eletroeletrônicos | 15–22% | Magalu 3T25 |
| Material de construção | 25–32% | Quero-Quero 2025 |
| Supermercados | 20–28% | ABRAS 2025 |

Atenção: benchmarks de players públicos, não médias setoriais auditadas.

**Frequência de atualização de preço por canal BR [web]:**
| Canal | Frequência típica |
|---|---|
| E-commerce (top players) | 2–12× por dia |
| Físico com ESL | 1× por dia |
| Físico com etiqueta papel | 1–2× por semana |
