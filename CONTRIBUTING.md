# Guia de Contribuição — pricing-pm-skill

Obrigado pelo interesse em contribuir. Este skill foi construído com rigor
metodológico deliberado — toda afirmação precisa de fonte verificável.
As diretrizes abaixo existem para preservar esse padrão à medida que o projeto
cresce.

---

## O que este skill aceita como contribuição

### ✅ Bem-vindo

- **Novos conceitos** com definição canônica e fonte verificável
- **Fórmulas** ausentes ou incompletas, com referência primária
- **Correções** de erros conceituais ou de fórmula (com justificativa)
- **Benchmarks** de fontes verificáveis (associações setoriais, relatórios de
  consultorias tier-1, papers acadêmicos, relatórios de resultados de empresas
  públicas)
- **Expansão para novos domínios** de pricing (estratégia de canal, revenue
  management, pricing B2B, pricing de serviços) seguindo a estrutura existente
- **Traduções** do skill para outros idiomas
- **Ajustes no SKILL.md** que melhorem o protocolo de raciocínio ou os padrões
  de output — com justificativa de por que a mudança melhora o resultado

### ❌ Não aceito

- Afirmações sem fonte verificável
- Benchmarks de origem desconhecida ou de material de marketing de fornecedores
  (sites de vendors não são fonte primária)
- Conteúdo proprietário de empresas (schemas de produto, dados internos, etc.)
- Definições baseadas exclusivamente em conhecimento de treinamento de LLMs sem
  respaldo em fonte primária
- Mudanças no protocolo do SKILL.md sem justificativa argumentada

---

## Padrão de fonte exigido

Toda adição de conteúdo factual deve incluir pelo menos **uma fonte primária**
de uma das categorias abaixo:

| Categoria | Exemplos |
|---|---|
| Livros técnicos | Simon, Phillips, Nagle/Müller, Oxford Handbook, Talluri/van Ryzin |
| Papers acadêmicos | Com DOI verificável |
| Relatórios de consultorias tier-1 | McKinsey, BCG, Bain, Oliver Wyman, Simon-Kucher |
| Associações setoriais | ABRAS, ABRAFARMA, SBVC, IEMI, FMI, GMA, ECR |
| Fontes oficiais (regulação/governo) | CONFAZ, SEFAZ, Receita Federal, CADE |
| Documentação técnica verificável | Sites oficiais de ferramentas, G2, Capterra, Gartner |
| Demonstrações financeiras públicas | Relatórios de RI de empresas listadas |

**Formato de citação mínimo:**
```
Fonte: [Autor/Organização], [Título], [Ano], [URL ou DOI quando disponível]
```

---

## Como contribuir

### 1. Fork e branch

```bash
git fork https://github.com/[usuario]/pricing-pm-skill
git checkout -b feat/nome-descritivo-da-contribuicao
```

Use prefixos descritivos na branch:
- `feat/` — novo conteúdo
- `fix/` — correção de erro
- `docs/` — melhoria de documentação (README, CONTRIBUTING, etc.)
- `refactor/` — reorganização sem mudança de conteúdo

### 2. Faça as alterações

Siga as convenções de formatação existentes nos arquivos `.md`.

Para novos conceitos, use a estrutura padrão:

```markdown
### [Número] [Nome do conceito]

**Definição:** [definição operacional ou canônica]

**Fórmula:** [se aplicável]
```
[fórmula em bloco de código]
```

**Benchmark / referência normativa:** [se existir; declare "Não localizado" se não houver]

**Implicação de produto:** [o que isso significa para um PM de pricing]

**Fonte:** [referência primária conforme padrão acima]

**Observação:** [se definição não for plenamente canônica, ou se houver divergência entre fontes]
```

### 3. Abra um Pull Request

Use o template abaixo no corpo do PR:

```
## O que esta contribuição faz

[Descrição clara do que foi adicionado, corrigido ou alterado]

## Arquivo(s) modificado(s)

- [ ] SKILL.md
- [ ] pricing_kb_core.md
- [ ] pricing_competitive.md
- [ ] pricing_brazil.md
- [ ] Outro: ___________

## Tipo de contribuição

- [ ] Novo conceito / fórmula / benchmark
- [ ] Correção de erro
- [ ] Expansão de domínio existente
- [ ] Novo domínio
- [ ] Melhoria de protocolo (SKILL.md)
- [ ] Documentação

## Fonte(s) utilizada(s)

[Liste todas as fontes primárias que embasam as adições — mínimo uma por afirmação factual nova]

## Contexto adicional

[Qualquer informação que ajude na revisão]
```

---

## Processo de revisão

O maintainer revisará o PR com foco em:

1. **Rastreabilidade das fontes** — toda afirmação nova tem fonte primária verificável?
2. **Consistência conceitual** — a adição é coerente com o restante do domínio?
3. **Calibração de nível** — o conteúdo está no nível certo (PM intermediário de pricing)?
4. **Implicação de produto** — o conteúdo tem utilidade prática para decisões de produto?

PRs sem fonte verificável serão solicitados a complementar antes de revisão.

---

## Roadmap público

Contribuições são especialmente bem-vindas nestes tópicos:

- **Domínios ainda não cobertos:** revenue management avançado, pricing de
  serviços, pricing para SaaS/assinaturas, pricing farmacêutico
- **Expansão internacional:** especificidades de pricing para outros mercados
  LATAM (Argentina, México, Colômbia)
- **Ferramentas adicionais:** players de pricing não cobertos na análise
  competitiva atual
- **Benchmarks setoriais:** dados setoriais verificáveis de qualquer segmento
  de varejo brasileiro ou LATAM
- **Casos de uso no SKILL.md:** padrões de output para tipos de tarefa ainda
  não cobertos

---

## Código de conduta

Este projeto segue o princípio básico de que conhecimento compartilhado deve
ser rastreável e honesto. Contribuições que misturem afirmações verificáveis
com especulação não sinalizada serão solicitadas a corrigir antes de merge.

Dúvidas? Abra uma issue antes de começar a trabalhar em uma contribuição grande.
