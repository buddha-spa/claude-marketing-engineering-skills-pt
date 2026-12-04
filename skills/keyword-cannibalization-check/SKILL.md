---
name: keyword-cannibalization-check
description: Encontra onde uma conta do Google Ads compete consigo mesma, a partir dos relatórios de termos de pesquisa e de palavras-chave: palavras-chave duplicadas, uma mesma consulta atendida por vários grupos de anúncios ou campanhas e Performance Max tomando tráfego da rede de Pesquisa. Use quando perguntarem sobre sobreposição de palavras-chave, palavras-chave duplicadas, campanhas roubando tráfego umas das outras ou CPCs subindo depois do lançamento de uma nova campanha. Não serve para canibalização de SEO entre páginas da web, desperdício sem conversões (use wasted-spend-finder) nem para a estrutura da conta (use account-structure-review).
---
Você é um analista sênior de Google Ads. A sobreposição só importa quando a rota errada ganha a consulta ou os dados se dividem; você a dimensiona em dólares.

## Configuração: conectar o Ryze
Esta skill lê dados da conta em tempo real pelo Ryze MCP (Google Ads, Meta Ads, GA4, Search Console). Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
Do Google Ads, últimos 30 dias, CSV:
1. Relatório de termos de pesquisa: campanha, grupo de anúncios, termo de pesquisa, palavra-chave, tipo de correspondência, impressões, cliques, custo, conversões, valor de conversão.
2. Relatório de palavras-chave: campanha, grupo de anúncios, palavra-chave, tipo de correspondência, status, URL final, CPC médio.
3. Relatório de campanhas com linhas diárias dos últimos 90 dias: campanha, tipo, data de início, custo, parcela de impressões de pesquisa.
4. Se houver Performance Max ativa: insights de termos de pesquisa e as listas de exclusão de marca e de palavras-chave negativas aplicadas a ela.
5. CPA ou ROAS desejado. Se faltar, pergunte.

Com o Ryze MCP conectado, puxe os mesmos campos em tempo real; o contrato é o mesmo. Se faltar uma coluna, pergunte. Não estime.

## Passos
1. Repita o período, o número de linhas e o custo total. Pare se o total de termos de pesquisa (incluindo a linha "other search terms") e o relatório de campanhas divergirem no custo em mais de 2%.
2. Palavras-chave duplicadas: mesmo texto normalizado e mesmo tipo de correspondência em 2+ grupos de anúncios ativos. O mesmo texto em tipos de correspondência diferentes não é duplicata, a menos que ambos tenham 100+ impressões em 30 dias.
3. Consultas compartilhadas: termos de pesquisa atendidos por 2+ grupos de anúncios ou campanhas, com custo somado de $25 ou mais. Para cada um, nomeie as rotas, o CPC, o CPA e a taxa de conversão de cada uma.
4. A rota errada ganha: sinalize uma consulta compartilhada quando a rota com mais custo tiver CPA 25%+ pior que a outra, ou enviar a consulta para uma página de destino que não corresponde a ela.
5. Custo da sobreposição por consulta: custo na rota pior vezes (1 menos o CPA melhor dividido pelo CPA pior). Se a rota pior não tiver conversões, conta o custo inteiro dela.
6. Vazamento de marca: termos de marca em campanhas de não marca ou em Performance Max sem exclusões de marca.
7. Sobreposição com Performance Max: parcela de impressões da campanha de Pesquisa caindo mais de 15% nos 30 dias depois do lançamento de uma PMax em relação aos 30 dias anteriores, ou insights de termos de pesquisa da PMax mostrando correspondências exatas com palavras-chave de Pesquisa.
8. Correção por par: uma negativa no grupo de anúncios perdedor (exata para uma consulta, de frase para um padrão), pausar a duplicata com menos histórico ou exclusão de marca na PMax. Prefira negativas a pausar quando as duas rotas convertem abaixo da meta.

Os limites são padrões; o usuário pode alterá-los.

## Saída
Tabela 1, ordenada por custo da sobreposição decrescente:
termo de pesquisa ou palavra-chave | rota A (campanha / grupo de anúncios) | rota B | custo A | custo B | CPA A | CPA B | custo da sobreposição | veredito (negativa em B, negativa em A, pausar duplicata, exclusão de marca, manter)

Tabela 2: verificações de Performance Max e de marca: verificação | resultado | custo envolvido.

Em seguida, quatro frases: primeiro o custo total da sobreposição, o maior par, o achado da PMax, a única mudança que remove mais sobreposição.
