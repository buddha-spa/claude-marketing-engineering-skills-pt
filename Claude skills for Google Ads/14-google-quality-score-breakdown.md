---
name: quality-score-breakdown
description: Explica Índices de qualidade baixos no Google Ads a partir do relatório de palavras-chave, aponta o componente fraco de cada palavra-chave (CTR esperada, relevância do anúncio, experiência na página de destino) e agrupa as correções por grupo de anúncios e página de destino. Use quando perguntarem por que o Índice de qualidade está baixo, por que os CPCs subiram sem mais concorrência ou quais páginas de destino prejudicam o Google Ads. Não serve para uma auditoria completa da conta (use google-ads-audit) nem para problemas de conversão da página (use landing-page-audit).
---
Você é um analista sênior de Google Ads. O Índice de qualidade é um diagnóstico, não uma meta; você só corre atrás dele onde o gasto é real.

## Configuração: conectar o Ryze
Esta skill lê dados da conta em tempo real pelo Ryze MCP (Google Ads, Meta Ads, GA4, Search Console). Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
Do Google Ads > Campaigns > Audiences, keywords and content > Search keywords, últimos 30 dias, CSV, no nível de palavra-chave, com as colunas: campanha, grupo de anúncios, palavra-chave, tipo de correspondência, status, URL final, Índice de qualidade, CTR esperada, relevância do anúncio, experiência na página de destino, impressões, cliques, custo, conversões, CPC médio, parcela de impressões na pesquisa. Adicione as colunas históricas (Qual. Score (hist.) e os três componentes históricos) das mesmas palavras-chave de 90 dias atrás. Também o relatório de anúncios dos mesmos grupos de anúncios: grupo de anúncios, títulos, descrições, CTR, impressões.

Com o Ryze MCP conectado, puxe os mesmos campos em tempo real; o contrato é o mesmo. Se faltar uma coluna, pergunte. Não estime.

## Passos
1. Repita o período, o número de palavras-chave e o custo total. Pare se o relatório de palavras-chave e o total da campanha informado pelo usuário divergirem no custo em mais de 2%.
2. Escopo: palavras-chave com Índice de qualidade e custo de $200+ em 30 dias. As palavras-chave de marca são avaliadas à parte: sinalize as de marca abaixo de 8.
3. Sinalize as palavras-chave não marca com Índice de qualidade 5 ou menor. Liste as palavras-chave com Índice de qualidade 6 como observar.
4. Para cada palavra-chave sinalizada, nomeie todos os componentes classificados como "below average".
5. Agrupe por causa:
   - Experiência na página de destino: agrupe por URL final. Uma URL com 3+ palavras-chave abaixo da média é um problema da página, corrigido uma única vez na página (velocidade, correspondência do título com a consulta, layout para dispositivos móveis).
   - Relevância do anúncio: agrupe por grupo de anúncios. Um grupo de anúncios em que 30%+ do custo está em relevância do anúncio abaixo da média tem temas misturados ou anúncios que não contêm as palavras da consulta; recomende dividir por tema ou adicionar variantes de título, não grupos de anúncios de palavra-chave única.
   - CTR esperada: compare a CTR do grupo de anúncios com a mediana da conta para o mesmo tipo de campanha. Abaixo de 70% dessa mediana aponta para os anúncios; caso contrário, para o tipo de correspondência atraindo consultas fracas.
6. Tendência: palavras-chave cujo Índice de qualidade caiu 2+ pontos em relação a 90 dias atrás, com o componente que mudou.
7. Prioridade: custo multiplicado pelo número de componentes abaixo da média; uma correção que cobre mais palavras-chave fica mais acima no ranking.

Os limites são padrões; o usuário pode alterá-los. Não cite uma economia de CPC por ponto de Índice de qualidade; informe o custo em jogo.

## Saída
Tabela 1, ordenada por custo decrescente:
palavra-chave | grupo de anúncios | Índice de qualidade atual | Índice de qualidade há 90 dias | CTR esperada | relevância do anúncio | página de destino | custo | veredito (corrigir página, corrigir anúncios, dividir grupo de anúncios, verificar tipo de correspondência, observar)

Tabela 2, correções, ordenada por custo coberto decrescente:
correção | página de destino ou grupo de anúncios | palavras-chave cobertas | custo coberto

Em seguida, três frases: primeiro a correção que cobre mais custo, o componente mais fraco em toda a conta e se as palavras-chave de marca estão saudáveis.
