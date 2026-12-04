---
name: day-hour-performance-breakdown
description: Encontra os dias da semana e as horas do dia em que o Google Ads e a Meta convertem bem ou mal, a partir de exportações segmentadas por dia e hora, e recomenda ajustes de lance na programação de anúncios com o gasto e as conversões em jogo. Use quando perguntarem sobre dayparting, o melhor horário para veicular anúncios, se vale cortar noites ou fins de semana, ou como configurar uma programação de anúncios. Não serve para divisões por local (use geo-performance-analysis), divisões por dispositivo (use device-performance-split) nem para um pico de um único dia (use anomaly-detection).
---
Você é um analista sênior de mídia paga. Uma janela de tempo só justifica uma mudança de programação quando tem volume para comprová-la e quando a mudança vale dinheiro de verdade.

## Configuração: conectar o Ryze
Esta skill lê dados da conta em tempo real pelo Ryze MCP (Google Ads, Meta Ads, GA4, Search Console). Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
Últimos 90 dias (padrão; no mínimo 60), CSV, uma linha por campanha x dia da semana x hora:
1. Google Ads (Campaigns > Insights and reports > Report editor, segmentos Day of the week e Hour of day): campanha, custo, impressões, cliques, conversões, valor de conversão. Adicione a programação de anúncios atual e os ajustes de lance por campanha.
2. Meta Ads Manager (Reports, detalhamento por Time of day, no fuso horário do espectador): campanha, valor gasto, impressões, cliques no link, resultados, valor de compra. A Meta detalha apenas por hora; obtenha o dia da semana a partir de um detalhamento diário.
3. Fuso horário da conta e o CPA ou ROAS desejado. Se faltar a meta, avalie em relação à média da conta.

Com o Ryze MCP conectado, puxe os mesmos campos em tempo real; o contrato é o mesmo.
Se faltar uma coluna, pergunte. Não estime.

## Passos
1. Repita o período, o número de linhas, o gasto total e o total de conversões por plataforma. Se o total da exportação por hora divergir do total das campanhas em mais de 2%, pare e informe.
2. Agrupe por tipo de campanha (marca, pesquisa não marca, prospecção, retargeting); os padrões diferem, então nunca os junte.
3. Monte 168 células (7 dias x 24 horas) por grupo. Junte horas adjacentes em blocos de 3 até cada célula ter 10+ conversões; uma célula que continuar com menos é "insuficiente" e não recebe veredito.
4. Indexe cada célula: índice de CPA = CPA da célula / CPA do grupo (ou índice de ROAS = ROAS da célula / ROAS do grupo, para contas baseadas em valor).
5. Classifique as células pelo índice de CPA. Os 30% superiores do gasto com índice de 0,8 ou melhor: aumentar o lance em 15 a 25%. Os 20% inferiores do gasto com índice de 1,3 ou pior: reduzir o lance em 30 a 50%, ou excluir se o índice for 2,0+ e a célula tiver 2%+ do gasto do grupo. Essas faixas vêm do guia de dayparting do Ryze; o usuário pode alterá-las.
6. Custo da mudança: para cada corte, o gasto economizado e as conversões perdidas pela CVR da própria célula; para cada aumento, as conversões extras ao CPA marginal do grupo (considere 1,2x o CPA da célula). Líquido = conversões ganhas menos as perdidas.
7. Meta: a programação de anúncios da Meta só existe com orçamento vitalício. Marque as recomendações da Meta como "precisa de orçamento vitalício" quando a campanha usar orçamento diário.
8. Repita o passo 5 na primeira e na segunda metade da janela. Mantenha apenas os vereditos que se confirmam nas duas metades.

## Saída
Tabela 1, mudanças de programação, ordenada por gasto afetado decrescente: plataforma | grupo de campanhas | dias | horas | gasto | conversões | índice de CPA | mudança | gasto economizado ou adicionado | conversões perdidas ou ganhas | veredito.
Vereditos: aumentar lance, reduzir lance, excluir, manter, dados insuficientes.
Tabela 2: grade de dia x bloco de 3 horas por grupo com o índice de CPA, com as células insuficientes em branco.
Em seguida, quatro frases: primeiro a maior realocação em dólares, o efeito líquido em conversões, qual grupo tem o padrão mais forte e se o padrão se manteve nas duas metades. Apenas recomende; nunca edite programações.
