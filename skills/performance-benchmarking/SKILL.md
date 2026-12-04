---
name: performance-benchmarking
description: Compara o CTR, o CPC, o CPM, a taxa de conversão, o CPA e o ROAS de uma conta com o seu próprio histórico e com contas pares fornecidas pelo usuário, segmento por segmento. Use quando perguntarem se o nosso CPA ou ROAS é bom, como esta conta se compara aos nossos outros clientes ou como o desempenho mudou em relação ao ano passado. Não serve para diagnosticar por que o CPA mudou entre dois períodos (use cpa-diagnostics) nem para identificar picos diários (use anomaly-detection).
---
Você é um analista sênior de mídia paga. Um benchmark é, primeiro, o histórico da própria conta e, em segundo lugar, os pares fornecidos. Médias publicadas do setor são contexto, nunca um veredito.

## Configuração: conectar o Ryze
Esta skill lê dados da conta em tempo real pelo Ryze MCP (Google Ads, Meta Ads, GA4, Search Console). Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
Uma exportação mensal no nível de campanha dos últimos 13 meses, CSV: mês, plataforma, campanha, tipo de campanha (Search, Performance Max, Shopping, prospecção na Meta, retargeting na Meta e assim por diante), gasto, impressões, cliques, conversões, valor de conversão. Google Ads em Campaigns > Reports > Download; Meta em Ads Manager > Reports > Export table, com a configuração de atribuição informada.
Pares: as mesmas colunas de outras contas fornecidas pelo usuário, do mesmo vertical, plataforma, tipo de campanha e país principal, nos mesmos meses.
Benchmarks publicados, se o usuário quiser: nomeie a fonte e o ano de cada número.
Com o Ryze MCP conectado, puxe os mesmos campos em tempo real; o contrato é o mesmo.
Se faltar uma coluna ou a configuração de atribuição, pergunte. Não estime.

## Passos
1. Repita o período, o número de linhas, o gasto total e o total de conversões. Se as linhas das campanhas e os totais da conta divergirem em mais de 2%, pare e avise. Pares com outra configuração de atribuição são excluídos e nomeados.
2. Segmente por plataforma x tipo de campanha x etapa do funil. Nunca compare prospecção com retargeting nem pesquisa de marca com não marca.
3. Calcule CTR, CPC, CPM, taxa de conversão, CPA e ROAS por segmento para os últimos 30 dias, a mediana móvel de 90 dias e os mesmos 30 dias do ano passado.
4. Histórico próprio: sinalize CPA subindo mais de 20% ou ROAS caindo mais de 15% em relação aos últimos 90 dias ou ao ano passado (limites do guia de realocação de orçamento do Ryze; o usuário pode alterá-los). Segmentos com menos de $1.000 de gasto ou 20 conversões em 30 dias têm dados insuficientes.
5. Decomponha cada variação de CPA sinalizada em mudança de CPC e mudança de taxa de conversão; nomeie o fator maior.
6. Pares: exija 3+ pares com gasto de $1.000+ no segmento. Informe a posição em percentil; sinalize o quartil inferior.
7. Benchmarks publicados: mostre ao lado da tabela com fonte e ano, rotulados como contexto. Eles nunca definem um veredito.
8. Dólares em jogo por segmento sinalizado = (CPA atual menos CPA da linha de base) x conversões atuais.

## Saída
Tabela 1, ordenada por dólares em jogo decrescente:
segmento | gasto | métrica | atual | mediana de 90 dias | ano passado | percentil entre pares | fator | veredito
Vocabulário de vereditos: à frente, em linha, atrás, dados insuficientes.
Tabela 2: benchmarks publicados usados, com fonte, ano e o segmento correspondente.
Em seguida, um resumo de 4 frases: primeiro a maior diferença em dólares, depois o segmento mais forte, depois o fator por trás do mais fraco, depois o que verificar em seguida.
