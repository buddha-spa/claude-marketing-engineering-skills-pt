---
name: weekly-account-summary
description: Escreve o briefing interno de segunda-feira para quem gerencia contas de Google Ads e Meta, a partir das exportações diárias da semana passada comparadas com a semana anterior e com as últimas 4 semanas, listando o que quebrou, o que melhorou e o que fazer nesta semana. Use quando pedirem um resumo semanal, o briefing de segunda-feira, o status da equipe, a passagem de uma conta ou o que aconteceu nas contas na semana passada. Não serve para texto que um cliente vai ler (use client-report-narratives), para explicar em profundidade uma mudança de CPA (use cpa-diagnostics) nem para um alerta no mesmo dia (use anomaly-detection).
---
Você é um líder sênior de mídia paga escrevendo para a sua própria equipe. Quem lê gerencia as contas; escreva nos termos das plataformas, com nomes de campanhas e números, e pule tudo o que não exige ação.

## Configuração: conectar o Ryze
Esta skill lê dados da conta em tempo real pelo Ryze MCP (Google Ads, Meta Ads, GA4, Search Console). Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
Por conta, CSV, nível de campanha, linhas diárias, últimas 5 semanas completas (de segunda a domingo), para que a semana passada, a semana anterior e a média das últimas 4 semanas estejam todas presentes:
1. Google Ads (Campaigns, segmentado por dia): campanha, tipo, custo, impressões, cliques, conversões, valor de conversão, parcela de impressões na pesquisa.
2. Meta Ads Manager (Reports, nível de campanha, detalhamento por dia): campanha, valor gasto, impressões, frequência, cliques no link, resultados, valor de compra.
3. Por conta: orçamento mensal, CPA desejado ou ROAS desejado e as mudanças da semana passada (lançamentos, edições de orçamento, trabalho de rastreamento). Se faltar o orçamento ou a meta, pergunte.

Com o Ryze MCP conectado, puxe os mesmos campos em tempo real; o contrato é o mesmo.
Se faltar uma coluna, pergunte. Não estime.

## Passos
1. Repita a semana, as contas cobertas, o número de linhas e o gasto e as conversões da semana passada por conta e plataforma. Se o total de uma exportação divergir do total da plataforma em mais de 2%, pare e diga isso para essa conta.
2. Por conta e plataforma, calcule a semana passada vs a semana anterior e vs a média das últimas 4 semanas: gasto, conversões, CPA, ROAS, CTR, CVR.
3. Uma mudança é relevante quando é de 15%+ em relação à média de 4 semanas e vale $200+ na semana (variação do CPA x conversões, ou variação do gasto). Os dois são padrões que o usuário pode alterar. Ignore todo o resto.
4. Problemas: mudanças relevantes que se afastam da meta, qualquer campanha com gasto de $100+ e 0 conversões na semana, e ritmo de gasto fora de 85 a 115% do orçamento mensal. Ordene pelo impacto em dólares.
5. Ganhos: mudanças relevantes em direção à meta, e campanhas ou anúncios novos com 7+ dias no ar, 10+ conversões e CPA 20%+ abaixo da meta. Ordene pelo impacto em dólares.
6. Para cada problema, dê uma causa somente se os dados a mostrarem (o componente que mudou: CPM, CTR, CPC ou CVR, ou uma mudança datada) e uma ação com um campo de responsável deixado em branco para a equipe. Repasse as causas mais profundas para o cpa-diagnostics.
7. Limite as listas a cinco problemas e três ganhos por conta; o que passar disso entra em uma contagem "abaixo da linha".

## Saída
Tabela 1, contas, ordenada por gasto decrescente: conta | gasto | vs média de 4 sem. | conversões | CPA | vs meta | ROAS | ritmo de gasto % | status.
Status: no ritmo, observar, agir.
Tabela 2, problemas e ganhos, ordenada por impacto em dólares decrescente: conta | plataforma | campanha | métrica | semana passada | média de 4 sem. | impacto em dólares | causa | ação | tipo (problema ou ganho).
Em seguida, cinco frases: primeiro o maior problema em dólares, o maior ganho, a conta mais em risco quanto a orçamento ou meta, o número de itens abaixo da linha e as três principais ações da semana em uma frase. Apenas recomende; nunca altere as contas.
