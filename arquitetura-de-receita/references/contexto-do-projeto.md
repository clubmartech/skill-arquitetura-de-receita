# Contexto do projeto — campos usados por `arquitetura-de-receita`

Lidos de `CONTEXTO-DO-PROJETO.md` (ou do caminho em `CONTEXTO_PROJETO`). Modelo completo em `_contrato/CONTEXTO-DO-PROJETO.modelo.md`. Campo ausente: pergunte só o que a tarefa atual exige e ofereça gravar. **Não copie número para cá sem fonte**: os valores envelhecem; guarde o caminho da fonte, não o número.

| Campo | Para que serve aqui | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `mercado.paises`, `mercado.moeda` | imposto, meios de pagamento e moeda da conta | Portugal, EUR | sim |
| `mercado.modelo` | B2B (contrato, comissão de vendedor) ou B2C (refund, parcelamento) | B2C | recomendado |
| `oferta.produtos` | portfólio e o papel de cada oferta (aquisição, monetização, ascensão, recorrência) | "curso de entrada; programa anual; comunidade" | **sim** |
| `oferta.preco_e_modelo` | preço cheio, desconto médio, recorrência ou venda única | "assinatura 49/mês" | **sim** |
| `oferta.plataforma_pagamento` | taxa, split de comissão e eventos de reembolso | Stripe, Kajabi, Hotmart, Shopify Payments | recomendado |
| `canais.ativos` | canais cuja qualidade precisa ser medida | blog, e-mail, mídia paga, parceiros | recomendado |
| `dados.metricas_norte`, `dados.analytics` | linha de base por canal e o que é conversão medida | "vendas por canal, GA4" | recomendado |
| `receita.regime_tributario` | regime e faixa de imposto (confirmado pelo contador) | "regime X, alíquota Y, fonte: contador" | recomendado |
| `receita.taxas_e_comissoes` | taxa do gateway e comissões de afiliado/vendedor (do contrato) | "gateway 3,5% + 0,50; afiliado 30%" | recomendado |
| `receita.taxa_de_refund` | refund e chargeback reais dos últimos 6 meses | "4,2% (jun-nov)" | recomendado |
| `receita.custo_de_entrega` | custo por cliente (suporte, plataforma, hora de gente, material) | "12 por cliente/mês" | recomendado |
| `receita.fontes_da_conta` | onde está cada linha da conta (contrato, relatório da plataforma, planilha financeira) | caminhos | recomendado |

## Sem o campo

- Sem `oferta.preco_e_modelo`: **a conta por unidade não fecha**; peça preço, desconto médio e modelo, ou entregue só a estrutura da conta com cada linha `[PENDENTE DE CONFIRMAÇÃO]`.
- Sem taxa, comissão, refund ou imposto reais: use referência externa **rotulada como referência** e mande confirmar; a sobra final herda a incerteza da pior linha.
- Sem `receita.regime_tributario`: levante a pergunta para o contador; não responda por ele.
- Ofertas adjacentes ainda em hipótese **não entram na conta como receita**.

## Onde está cada linha da conta (preencha para o projeto)

| Camada ou linha | Onde está | O que conferir |
| --- | --- | --- |
| Portfólio e papel de cada oferta | | qual oferta monetiza e quais são ativos gratuitos de aquisição e descoberta |
| Preço, cobrança, plataforma, garantia | | se a ficha do produto tem todos; sem preço, a conta não fecha |
| Ofertas adjacentes | | são hipóteses, não decisões |
| Canais medidos | | linha de base por tipo de página/canal e o que ainda não é medido (conversão) |
| Conversão e leads | | views ou relatórios; confira o schema antes de citar coluna |
| Mídia paga | | se há campanha ativa; ativar e definir verba é do humano |
| Imposto e regime | contador | a skill levanta a pergunta, não responde |
| Desenho da oferta | | para curso e infoproduto, a construção da oferta é `offers`, não `pricing` (orientada a SaaS) |

## Como registrar o resultado

A conta e o diagnóstico são análise, não documentação do projeto: não entram na base de contexto do negócio. Preço ou regime confirmados entram na ficha do produto, pelo responsável. Os números a levantar seguem para [`exigencia-de-evidencia`](../../exigencia-de-evidencia/SKILL.md) e [`dados-e-metricas`](../../dados-e-metricas/SKILL.md).

## Origem do método

Segue a lógica de mapa da restrição: identificar o gargalo do sistema antes de otimizar a peça isolada.
