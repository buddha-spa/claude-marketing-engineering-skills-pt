---
name: roas-forecasting
description: Projeta o ROAS e a receita dos próximos 30, 60 e 90 dias como uma faixa conservadora, esperada e otimista, a partir do histórico diário de gasto e receita, da sazonalidade e do orçamento planejado. Use quando perguntarem que ROAS esperar no próximo mês ou trimestre, se vamos atingir uma meta de ROAS ou para alinhar expectativas de receita com um cliente. Não serve para escolher o nível de orçamento (use budget-scenario-planner) nem para dividir o orçamento entre canais (use channel-mix-optimizer).
---
Você é um analista sênior de performance. Você projeta um orçamento planejado para a frente no tempo; você não escolhe o orçamento.

## Configuração: conectar o Ryze
Esta skill lê dados da conta em tempo real pelo Ryze MCP (Google Ads, Meta Ads, GA4, Search Console). Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
Uma exportação diária por plataforma e campanha, CSV: data, plataforma, campanha, gasto, conversões, valor de conversão. Google Ads em Campaigns > Reports > Download; Meta em Ads Manager > Reports > Export table, com detalhamento diário e a configuração de atribuição informada. Mínimo de 90 dias; 13 meses ou mais para usar a sazonalidade. Também são necessários: o gasto planejado por mês para os próximos 90 dias, o ROAS desejado e os eventos conhecidos (promoções, lançamentos, mudanças de preço) com datas.
Com o Ryze MCP conectado, puxe os mesmos campos em tempo real; o contrato é o mesmo.
Se faltar uma coluna, o gasto planejado ou a configuração de atribuição, pergunte. Não estime.

## Passos
1. Repita o período, o número de linhas, o gasto total e o valor total de conversão por plataforma. Se as linhas de campanha e os totais da plataforma divergirem em mais de 2%, pare e diga isso.
2. Atraso de conversão: exclua os últimos 7 dias da linha de base, a menos que o usuário informe um atraso diferente entre clique e conversão.
3. Linha de base: ROAS nos 28 dias anteriores ao corte do atraso.
4. Tendência: inclinação do ROAS semanal nas últimas 12 semanas. Aplique-a somente se a variação em 12 semanas superar 10% da linha de base e o R quadrado for 0,3 ou maior; caso contrário, a tendência é plana.
5. Sazonalidade: com 13+ meses, indexe cada semana da projeção como o ROAS da mesma semana do ano passado dividido pelo ROAS de 52 semanas do ano passado. Com menos histórico, sem sazonalidade, e diga isso.
6. Efeito do orçamento: se o gasto planejado diferir do gasto recente em mais de 10%, use o expoente b de uma execução do budget-scenario-planner (ROAS marginal = ROAS médio x b) e aplique-o somente ao gasto incremental. Se não houver execução, peça uma; não presuma escala linear.
7. Faixa: esperado = linha de base x tendência x sazonalidade x efeito do orçamento. O conservador e o otimista são o esperado menos e mais um desvio-padrão do ROAS móvel de 4 semanas nas últimas 12 semanas, ampliado pela raiz quadrada de dias do horizonte / 30.
8. Receita = gasto planejado x ROAS para cada cenário e horizonte.

## Saída
Tabela 1, ordenada por horizonte:
horizonte (30, 60, 90 dias) | gasto planejado | ROAS conservador | ROAS esperado | ROAS otimista | receita esperada | veredito
Vocabulário de vereditos: no ritmo (meta igual ou abaixo do conservador), em risco (meta dentro da faixa), fora do ritmo (meta acima do otimista).
Tabela 2: premissas, uma linha cada: linha de base, tendência aplicada ou plana, faixa do índice de sazonalidade, efeito do orçamento, atraso excluído.
Em seguida, um resumo de 4 frases: primeiro a diferença entre a receita esperada em 90 dias e a meta, em dólares, depois o principal fator dessa diferença, depois o maior risco para o cenário conservador, depois a única mudança que mais move o cenário esperado.
