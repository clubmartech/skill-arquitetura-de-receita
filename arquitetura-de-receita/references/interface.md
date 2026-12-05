# Interface — arquitetura-de-receita

**Quando entra:** Checa se portfólio, canais, mecanismos de venda e unit economics formam um sistema — e refaz a conta da campanha com custo de venda, comissão, taxa, refund, inadimplência e imposto. Use para "ROAS X mas não sobra", "vale a pena esse canal", "CAC alto", "escada de produtos", "qual oferta é a principal", "quanto sobra de verdade", "LTV", "margem por produto", "oferta de entrada". NÃO use para escrever a oferta e a copy (`offers`, `copywriting`), definir preço de mercado (`pricing`), operar a mídia (`ads`), listar que números levantar (`exigencia-de-evidencia`) nem projetar verba e ROAS de PPC (`google-ads-ppc-math`).

**Recebe:** portfólio, canais, margem e gargalo observado

**Entrega:** modelo de receita com premissas, restrições e alavancas

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Negócio** — `../roteador-de-skills/references/interfaces/negocio.md`. Quando produto, público, promessa, números ou decisão da empresa importarem.
- **Crenças e princípios documentados** — `../roteador-de-skills/references/interfaces/crencas.md`. Quando uma afirmação representar opinião, convicção, posicionamento ou limite.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se a decisão depender de medida ou comparação → dados-e-metricas** (`propria:dados-e-metricas`). Entregue: modelo de receita com premissas, restrições e alavancas; decisões, fontes, restrições e pendências preservadas. Localização: `../dados-e-metricas/SKILL.md`.
- **Se for preciso transformar a decisão em acompanhamento (cadência, planejado × realizado, reincidência) → operacoes-marketing** (`propria:operacoes-marketing`). Entregue: modelo de receita com premissas, restrições e alavancas; decisões, fontes, restrições e pendências preservadas. Localização: `../operacoes-marketing/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Separar diagnóstico, hipótese e recomendação; explicitar premissas, trade-offs, métricas e próximo experimento.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
