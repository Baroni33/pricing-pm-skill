# pricing-pm-skill

**Skill para Claude Code** voltado a PMs que desenvolvem ou gerenciam plataformas
de pricing para o varejo — com foco especial no varejo brasileiro.

Licença: [CC BY-SA 4.0](LICENSE.md) · Autor: Silvio Baroni · https://www.linkedin.com/in/silviobaroni/

---

## O que é este skill

Um skill de domínio de pricing para o [Claude Code](https://claude.ai/code) que
transforma o Claude num parceiro de raciocínio especialista para PMs de plataformas
de pricing.

O skill cobre:
- Avaliação e refinamento de features de pricing
- Diagnóstico de problemas de produto relacionados a preço
- Interpretação de métricas e KPIs de pricing
- Análise de gaps competitivos em ferramentas de pricing
- Decisões de roadmap com embasamento canônico
- Especificidades do varejo brasileiro (tributação, PMZ, margens, KVIs)

**O que diferencia este skill de um prompt genérico:**
1. Base canônica rastreável — conceitos extraídos de 9 livros técnicos de pricing
   e pesquisa web complementar, com fontes declaradas
2. Especificidade brasileira — PMZ, ICMS-ST, PIS/COFINS por regime, benchmarks
   setoriais BR — ausente em qualquer skill genérico
3. Consciência de gap de mercado — análise de 20 ferramentas de pricing com gaps
   sistêmicos identificados, útil para decisões de diferenciação de produto

---

## Estrutura do skill

```
pricing-pm-skill/
  SKILL.md                ← protocolo principal (lido automaticamente pelo Claude Code)
  pricing_kb_core.md      ← conhecimento canônico de pricing (18 domínios)
  pricing_competitive.md  ← mapa competitivo de 20 ferramentas + gaps de mercado
  pricing_brazil.md       ← especificidades do varejo brasileiro
```

---

## Instalação no Claude Code

### Opção 1 — Clone direto

```bash
cd /mnt/skills/user
git clone https://github.com/Baroni33/pricing-pm-skill pricing-pm
```

### Opção 2 — Download manual

Baixe os quatro arquivos e coloque em `/mnt/skills/user/pricing-pm/`.

### Verificando a instalação

No Claude Code, o skill aparece automaticamente quando o contexto da conversa
é identificado como relacionado a pricing de produto. Você também pode ativá-lo
explicitamente com:

```
Use o skill pricing-pm para [sua tarefa]
```

---

## Como usar

O skill funciona como parceiro de raciocínio — você traz o problema, ele traz
profundidade de domínio. Exemplos de uso:

**Avaliando uma feature:**
```
Estou pensando em adicionar simulação de promoção na plataforma. O usuário 
define um desconto e vê o impacto estimado em volume e margem. Faz sentido?
O que devo considerar?
```

**Tomando uma decisão de produto:**
```
Devo priorizar pricing por cluster de lojas ou pricing por loja individual?
O cliente tem 150 lojas em 8 estados.
```

**Interpretando uma métrica:**
```
O índice de competitividade médio das categorias destino está em 108.
O que isso indica e como devo reagir como produto?
```

**Entendendo um conceito:**
```
O que é price realization e como isso se aplica a uma plataforma de pricing
para varejo físico?
```

---

## Base de conhecimento

O skill foi construído a partir de:

**Livros canônicos de pricing:**
- Simon, H. *Confessions of the Pricing Man*
- Phillips, R.L. *Pricing and Revenue Optimization* (2ª ed.)
- Simon, H. *True Profit!*
- Özer, Ö.; Phillips, R.L. (orgs.) *The Oxford Handbook of Pricing Management*
- Nagle, T.T.; Müller, G. *The Strategy and Tactics of Pricing*
- Simon, H.; Fassnacht, M. *Price Management*
- Talluri, K.T.; van Ryzin, G.J. *The Theory and Practice of Revenue Management*
- Cohen, M.C. et al. *Demand Prediction in Retail*
- Rao, V.R. (org.) *Handbook of Pricing Research in Marketing*

**Pesquisa web complementar (mar/2026):**
McKinsey, BCG, NielsenIQ, Simon-Kucher, Pricefx, Zilliant, Blue Yonder,
CONFAZ, ABRAS, ABRAFARMA, SBVC, IEMI e outros.

**Análise competitiva de ferramentas (mar/2026):**
20 plataformas de pricing mapeadas por pesquisa pública de 5 modelos de IA
(GPT, Gemini, Grok, DeepSeek, Claude), validada contra fontes oficiais.

---

## Contribuindo

Leia o [CONTRIBUTING.md](CONTRIBUTING.md) antes de abrir um PR.

O princípio básico: toda afirmação factual precisa de fonte primária verificável.
Conhecimento sem rastreabilidade não entra.

**Contribuições prioritárias:**
- Novos domínios de pricing (revenue management, SaaS/assinaturas, serviços)
- Expansão para outros mercados LATAM
- Ferramentas de pricing não cobertas na análise competitiva
- Benchmarks setoriais verificáveis de varejo brasileiro

---

## Roadmap

- [ ] v1.0 — Skill base: PM de plataforma de pricing (atual)
- [ ] v1.1 — Enriquecimento com fontes oficiais BR (CONFAZ, ABRAS, ABRAFARMA)
- [ ] v2.0 — Skill de estratégia de pricing (usuário final do produto)
- [ ] v2.1 — Skill de pricing por canal
- [ ] v2.2 — Skill de governança de pricing

---

## Licença

[Creative Commons Attribution-ShareAlike 4.0 International](LICENSE.md)

Você pode usar, adaptar e distribuir este skill livremente, inclusive
comercialmente, desde que:
1. Dê crédito ao autor original
2. Distribua derivados sob a mesma licença

---

*Construído com base em 9 livros canônicos de pricing, pesquisa web
complementar e análise competitiva de 20 ferramentas de pricing para varejo.*
