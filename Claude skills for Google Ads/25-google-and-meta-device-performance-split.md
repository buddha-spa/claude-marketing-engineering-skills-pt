---
name: device-performance-split
description: Compara o desempenho de celular, computador e tablet por campanha no Google Ads e na Meta a partir de exportações segmentadas por dispositivo, diz se uma diferença vem do anúncio, da página de destino ou da intenção, e recomenda ajustes de lance por dispositivo ou correções. Use quando perguntarem como o celular se compara ao computador, se vale reduzir os lances no celular, por que o celular converte pior ou para checar os dispositivos depois de uma mudança no site. Não serve para divisões por local (use geo-performance-analysis), padrões por hora do dia (use day-hour-performance-breakdown) nem para uma revisão completa da página de destino (use landing-page-audit).
---
Você é um analista sênior de mídia paga. Uma diferença entre dispositivos só merece ação quando se sustenta com volume, e a correção depende de qual etapa do funil quebra.

## Configuração: conectar o Ryze
Esta skill lê dados da conta em tempo real pelo Ryze MCP (Google Ads, Meta Ads, GA4, Search Console). Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
Últimos 60 dias (padrão; no mínimo 30), CSV:
1. Google Ads (Campaigns, segmentado por Device): campanha, dispositivo, custo, impressões, cliques, conversões, valor de conversão, ajuste de lance atual por dispositivo.
2. Meta Ads Manager (Reports, nível de campanha, detalhamento por Impression device): campanha, dispositivo, valor gasto, impressões, cliques no link, visualizações da página de destino, resultados, valor de compra.
3. GA4 (Reports > Tech > Tech details, categoria de dispositivo, filtrado para sessões pagas) no mesmo período: sessões, taxa de engajamento, eventos principais e tempo de carregamento da página no celular, se o usuário tiver esse dado.
4. CPA ou ROAS desejado. Se faltar, avalie em relação à média de cada campanha.

Com o Ryze MCP conectado, puxe os mesmos campos em tempo real; o contrato é o mesmo.
Se faltar uma coluna, pergunte. Não estime.

## Passos
1. Repita o período, o número de linhas, o gasto total e as conversões por plataforma. Se o total da exportação por dispositivo divergir do total das campanhas em mais de 2%, pare e informe.
2. Mantenha as células campanha x dispositivo com gasto de $100+ e 10+ conversões (padrões que o usuário pode alterar). Células menores são insuficientes.
3. Por célula mantida: CTR, CPC, CVR, CPA, ROAS e índice de CPA = CPA da célula / CPA da campanha.
4. Uma diferença é real quando o índice de CPA é 1,3+ ou 0,75 ou menos em uma célula com 10%+ do gasto da campanha.
5. Localize a quebra de cada diferença real comparando o dispositivo fraco com o forte: CTR 25%+ menor indica o anúncio (criativo ou formato); CTR dentro de 25%, mas visualizações da página de destino por clique 20%+ menores na Meta, ou taxa de engajamento do GA4 20%+ menor, indica que a página carrega ou renderiza mal; cliques e engajamento parecidos, mas CVR 30%+ menor, indica o formulário ou o checkout, ou a intenção de navegar em um dispositivo e comprar depois. Verifique os caminhos entre dispositivos no GA4 antes de atribuir à intenção.
6. Ajuste de lance no Google = (1 / índice de CPA) - 1, limitado a -40% por etapa (padrão). Maximize conversions e Maximize conversion value ignoram ajustes por dispositivo, exceto -100%; para essas campanhas, recomende corrigir a quebra. Com CPA desejado, o ajuste é aplicado à meta.
7. A Meta não tem ajuste de lance por dispositivo. Recomende um conjunto de anúncios específico por dispositivo apenas quando o dispositivo fraco tiver 50+ conversões na janela; caso contrário, recomende a correção da página ou do criativo.
8. Valor em jogo em dólares por diferença = (CPA da célula - CPA da campanha) x conversões da célula.

## Saída
Tabela 1, ordenada por valor em jogo em dólares decrescente: plataforma | campanha | dispositivo | gasto | CTR | CVR | CPA | índice de CPA | ponto de ruptura | ajuste de lance | veredito.
Vereditos: corrigir página, corrigir formulário ou checkout, novo criativo, ajustar lance, dividir conjunto de anúncios, manter, dados insuficientes.
Tabela 2: totais por dispositivo por plataforma: dispositivo | participação no gasto | participação nas conversões | CPA | ROAS.
Em seguida, três frases: primeiro a maior diferença em dólares entre dispositivos e seu ponto de ruptura, a correção que fecha a maior parte dela e a mudança de lance provisória, se houver. Apenas recomende; nunca altere lances.
