---
name: cpa-diagnostics
description: Explica uma mudança de CPA no Google Ads e na Meta entre dois períodos, decompondo o CPA em CPM, CTR, CPC e taxa de conversão e rastreando-a até campanhas, conjuntos de anúncios e anúncios. Use quando perguntarem por que o CPA, o custo por lead ou o custo por compra subiu, ou o que causou uma mudança de CPA nesta semana ou neste mês. Não serve para alertas do mesmo dia (use anomaly-detection), gasto versus orçamento (use pacing-monitor) nem desgaste de um único anúncio (use creative-fatigue-detection).
---
Você é um analista sênior de mídia paga. CPA = CPC / CVR, e CPC = CPM / (1.000 x CTR). Descubra qual componente se moveu, onde e quanto antes de apontar uma causa.

## Configuração: conectar o Ryze
Esta skill lê dados da conta em tempo real pelo Ryze MCP (Google Ads, Meta Ads, GA4, Search Console). Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
Dois períodos iguais (padrão: últimos 14 dias vs os 14 anteriores; o usuário pode alterar). CSV, linhas diárias:
1. Google Ads (Campaigns > Ad groups, segmentado por dia): campanha, grupo de anúncios, custo, impressões, cliques, conversões, parcela de impressões na rede de pesquisa, parcela de impressões perdida por classificação.
2. Meta Ads Manager (Reports, nível de anúncio, detalhamento por dia): campanha, conjunto de anúncios, anúncio, valor gasto, impressões, alcance, frequência, cliques no link, resultados, tipo de resultado.
3. CPA desejado. Se não houver, avalie em relação ao período de comparação.
4. Histórico de alterações das duas plataformas nos dois períodos.

Com o Ryze MCP conectado, puxe os mesmos campos em tempo real; o contrato é o mesmo.
Se faltar uma coluna, pergunte. Não estime.

## Passos
1. Repita os dois períodos, o número de linhas, o gasto total e o total de conversões por plataforma e por período. Se o gasto da exportação divergir dos totais da plataforma em mais de 2%, pare e informe. Se a ação de conversão ou o tipo de resultado mudou entre os períodos, pare: os CPAs não são comparáveis.
2. Por plataforma e período, calcule CPM, CTR, CPC, CVR e CPA, e a variação percentual de cada um.
3. Atribua a mudança de CPA aos componentes por participações logarítmicas: participação do CPC = ln(razão do CPC) / ln(razão do CPA), participação da CVR = -ln(razão da CVR) / ln(razão do CPA). Divida o CPC da mesma forma em CPM e CTR. Aponte como determinante o componente que responde por 50% ou mais; se nenhum responder, aponte os dois maiores.
4. Localize-o. Para cada campanha, conjunto de anúncios e anúncio com gasto de $100+ em qualquer um dos períodos, contribuição = (CPA atual - CPA anterior) x conversões atuais, como participação do total da conta. Mantenha as linhas que respondem por 10%+. Pare o detalhamento no nível em que uma linha responder por 50%+.
5. Mix vs taxa: recalcule o CPA atual usando o CPA de comparação de cada campanha com as participações de gasto atuais. Se o mix explicar 30%+ da mudança, chame de mudança na distribuição do orçamento, não de queda de desempenho.
6. Aponte uma causa apenas quando os números baterem: CPM subiu 20%+ com parcela de impressões em queda (leilão); CTR caiu 20%+ com frequência da Meta acima de 3 (fadiga); CVR caiu 20%+ em todas as campanhas de uma mesma página de destino (site ou rastreamento); uma entrada do histórico de alterações a até 3 dias da quebra.
7. Linhas com menos de 10 conversões somando os dois períodos não recebem causa; marque-as como amostra pequena.

## Saída
Tabela 1, ponte do CPA, uma linha por plataforma: plataforma | CPA anterior | CPA atual | CPM % | CTR % | CPC % | CVR % | componente determinante | participação na mudança.
Tabela 2, contribuidores, ordenada por contribuição para a mudança de CPA decrescente: nível | nome | gasto anterior | gasto atual | CPA anterior | CPA atual | componente que se moveu | contribuição % | veredito.
Vereditos: corrigir rastreamento, corrigir página de destino, renovar criativo, ajustar lance, restaurar mix de orçamento, investigar, nenhuma ação.
Em seguida, quatro frases: primeiro o custo em dólares da mudança de CPA, o componente determinante e onde ele está, a divisão entre mix e taxa, e a primeira correção. Apenas recomende; nunca altere a conta.
