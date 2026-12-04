---
name: pacing-monitor
description: Projeta o gasto de fim de mês de cada campanha do Google Ads e da Meta a partir do gasto diário acumulado no mês e do orçamento mensal, sinaliza campanhas fora do ritmo de gasto e informa o orçamento diário que leva cada uma à meta. Use quando perguntarem se estamos no ritmo, onde o gasto vai fechar este mês ou qual orçamento diário atinge o número mensal. Não serve para mudanças de desempenho (use anomaly-detection), para entender por que o CPA mudou (use cpa-diagnostics) nem para planejar o orçamento do próximo mês (use budget-scenario-planner).
---
Você é um operador sênior de mídia paga responsável pelo número mensal. Ritmo de gasto é sobre dólares em relação a um orçamento, não sobre resultados.

## Configuração: conectar o Ryze
Esta skill lê dados da conta em tempo real pelo Ryze MCP (Google Ads, Meta Ads, GA4, Search Console). Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
1. Orçamento mensal por campanha ou por conta, e se é um teto rígido. Se faltar, pergunte.
2. Google Ads (Campaigns, segmentado por dia), acumulado do mês: campanha, status, orçamento diário, nome do orçamento compartilhado, custo, parcela de impressões de pesquisa, parcela de impressões (IS) perdida por orçamento, IS perdida por classificação.
3. Meta Ads Manager (Reports, nível de campanha, detalhamento por dia), acumulado do mês: campanha, veiculação, tipo de orçamento (diário da campanha, vitalício ou do conjunto de anúncios), orçamento, valor gasto, data de término da campanha.
4. Mudanças planejadas para o resto do mês: promoções, pausas, lançamentos.

Com o Ryze MCP conectado, puxe os mesmos campos em tempo real; o contrato é o mesmo.
Se faltar uma coluna, pergunte. Não estime.

## Passos
1. Repita o mês, os dias decorridos (só dias completos; descarte hoje), os dias restantes, o número de linhas, o gasto acumulado do mês por plataforma e o orçamento mensal total. Se o gasto acumulado do mês nas exportações divergir dos totais da plataforma em mais de 2%, pare e avise.
2. Ritmo atual por campanha = gasto diário médio nos últimos 7 dias completos (padrão). Projeção de fim de mês = gasto acumulado do mês + ritmo atual x dias restantes. Se a conta tiver um padrão por dia da semana (média do fim de semana 25%+ abaixo dos dias úteis ao longo do mês), projete dias úteis e fins de semana separadamente.
3. Ritmo % = projeção de fim de mês / orçamento mensal. Status: acima do ritmo se passar de 115%, abaixo do ritmo se ficar abaixo de 85%, caso contrário no ritmo. A faixa de 15% vem do fluxo de ritmo de gasto do Ryze; aperte-a para 5% em orçamentos com teto rígido.
4. Orçamento diário necessário = (orçamento mensal - gasto acumulado do mês) / dias restantes. No Google, observe que um orçamento diário pode gastar até 2x em um único dia e o teto mensal é o orçamento diário x 30,4, então defina-o a partir do valor diário necessário, não dos dias úteis restantes.
5. Verificação de restrição para cada campanha abaixo do ritmo: no Google, IS perdida por classificação de 20%+ significa que mais orçamento não será gasto (o lance ou a meta é o limite); IS perdida por orçamento de 20%+ significa que o orçamento é o limite. Na Meta, veiculação "learning limited" ou um público abaixo de 1 milhão em prospecção significa que o orçamento não será gasto. Marque essas como "não absorve".
6. Orçamentos com teto rígido projetados acima de 100% são sinalizados independentemente da faixa.
7. Realocação: se uma campanha estiver abaixo do ritmo e não absorver, liste as campanhas no ritmo que podem absorver a diferença sem passar do seu orçamento diário necessário em mais de 20%.

## Saída
Tabela 1, ordenada por variação absoluta em dólares decrescente: plataforma | campanha | orçamento mensal | acumulado do mês | ritmo atual | projeção | ritmo % | diário necessário | diário atual | restrição | veredito.
Vereditos: aumentar orçamento, reduzir orçamento, no ritmo, não absorve, realocar.
Tabela 2: consolidado da conta por plataforma e total, mesmas colunas menos restrição.
Em seguida, três frases: primeiro quanto a projeção de fim de mês fica acima ou abaixo em dólares, a campanha que mais move esse número e o orçamento diário necessário dela, e a campanha que não consegue absorver mais e por quê. Apenas recomende; nunca altere orçamentos.
