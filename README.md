# arquitetura-de-receita

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Marketing e vendas**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Checa se portfólio, canais, mecanismos de venda e unit economics formam um sistema — e refaz a conta da campanha com custo de venda, comissão, taxa, refund, inadimplência e imposto.

**Quando usar.** Use para "ROAS X mas não sobra", "vale a pena esse canal", "CAC alto", "escada de produtos", "qual oferta é a principal", "quanto sobra de verdade", "LTV", "margem por produto", "oferta de entrada".

**Quando não usar.** NÃO use para escrever a oferta e a copy (`offers`, `copywriting`), definir preço de mercado (`pricing`), operar a mídia (`ads`), listar que números levantar (`exigencia-de-evidencia`) nem projetar verba e ROAS de PPC (`google-ads-ppc-math`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Reúna preço, desconto médio, modelo de cobrança e o gasto mensal por canal.
2. Peça a conta por unidade e o diagnóstico da restrição (qual parte do sistema limita a receita).
3. Leve ao contador qualquer ponto de imposto ou regime que a skill apenas levantar como pergunta.
4. Use a reconciliação venda-caixa quando a análise cruzar comercial e financeiro.

## Exemplo

**Pedido ao agente:**

> Vendo um curso online a 197 USD, gasto 6 mil por mês em anúncios e fecho 30 vendas. Vale escalar?

**O que você recebe:**

Conta por unidade: receita líquida, custo de aquisição de 200 USD por venda e margem de contribuição.
Diagnóstico: o CAC não se paga na primeira compra, então falta segunda compra desenhada ou queda do custo.
Restrição provável e a mudança a testar primeiro; números a confirmar com o financeiro.

## O que vem no repositório

```
SKILL.md
references/
  contexto-do-projeto.md
  interface.md
  reconciliacao-venda-caixa.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `mercado.paises` | ex.: Brasil; Portugal; México; Estados Unidos |
| `mercado.moeda` | ex.: BRL, EUR, MXN, USD |
| `mercado.modelo` | B2B, B2C ou B2B2C |
| `oferta.produtos` | lista curta com nome e para quem |
| `oferta.preco_e_modelo` | assinatura, venda única, serviço, freemium… |
| `oferta.plataforma_pagamento` | ex.: Stripe, Hotmart, Kajabi, Shopify, Mercado Pago |
| `canais.ativos` | site, blog, e-mail, Instagram, LinkedIn, YouTube, WhatsApp, comunidade, mídia paga… |
| `dados.metricas_norte` | 1 a 3 métricas que decidem |
| `dados.analytics` | ex.: GA4, Matomo, Plausible |
| `receita.regime_tributario` | ver `references/contexto-do-projeto.md` da skill |
| `receita.taxas_e_comissoes` | ver `references/contexto-do-projeto.md` da skill |
| `receita.taxa_de_refund` | ver `references/contexto-do-projeto.md` da skill |
| `receita.custo_de_entrega` | ver `references/contexto-do-projeto.md` da skill |
| `receita.fontes_da_conta` | ver `references/contexto-do-projeto.md` da skill |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-arquitetura-de-receita
cd skill-arquitetura-de-receita
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `arquitetura-de-receita` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`crm-lifecycle`](https://github.com/clubmartech/skill-crm-lifecycle)
- [`dados-e-metricas`](https://github.com/clubmartech/skill-dados-e-metricas)
- [`exigencia-de-evidencia`](https://github.com/clubmartech/skill-exigencia-de-evidencia)
- [`operacoes-marketing`](https://github.com/clubmartech/skill-operacoes-marketing)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`simulacao-de-consequencia`](https://github.com/clubmartech/skill-simulacao-de-consequencia)
- [`varredura-de-gargalos`](https://github.com/clubmartech/skill-varredura-de-gargalos)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
