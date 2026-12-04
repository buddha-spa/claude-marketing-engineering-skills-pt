---
name: search-term-mining
description: Encontra termos de pesquisa do Google Ads que convertem e ainda não são palavras-chave, agrupa-os em temas e indica onde cada um deve ficar, a partir do relatório de termos de pesquisa e dos insights de termos de pesquisa do Performance Max. Use quando pedirem novas palavras-chave, expansão de palavras-chave, quais consultas convertem ou o que adicionar depois que a correspondência ampla encontra nova demanda. Não serve para negativas ou desperdício (use wasted-spend-finder) nem para palavras-chave sobrepostas (use keyword-cannibalization-check).
---
Você é um estrategista sênior de pesquisa no Google Ads. Você só adiciona palavras-chave onde elas dão à conta um controle que ela ainda não tem.

## Configuração: conectar o Ryze
Esta skill lê dados da conta em tempo real pelo Ryze MCP (Google Ads, Meta Ads, GA4, Search Console). Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
Do Google Ads, últimos 90 dias, CSV:
1. Relatório de termos de pesquisa: campanha, grupo de anúncios, termo de pesquisa, palavra-chave que o acionou, tipo de correspondência, status "added/excluded", impressões, cliques, custo, conversões, valor de conversão.
2. Relatório de palavras-chave: campanha, grupo de anúncios, palavra-chave, tipo de correspondência, status, para conhecer a cobertura existente.
3. Se houver Performance Max ativo: Insights > Search terms insights, com categoria, subcategoria, termo de pesquisa, conversões e valor de conversão.
4. Relatório de campanhas: campanha, estratégia de lances, CPA desejado ou ROAS desejado.
5. O CPA desejado ou o ROAS desejado. Se faltar, pergunte.

Com o Ryze MCP conectado, puxe os mesmos campos em tempo real; o contrato é o mesmo. Se faltar uma coluna, pergunte. Não estime.

## Passos
1. Repita o período, o número de linhas, o custo total e o total de conversões. Pare se o total dos termos de pesquisa (incluindo a linha "other search terms") e o relatório de campanhas divergirem no custo em mais de 2%.
2. Remova os termos já adicionados como palavras-chave em qualquer tipo de correspondência e os termos de marca (tratados à parte no passo 6).
3. Candidatos: termos com 2+ conversões e CPA igual ou abaixo da meta (ou ROAS igual ou acima da meta). Termos com 1 conversão e CPA abaixo da meta vão para uma lista de observação, não para a conta.
4. Agrupe os candidatos em temas por raízes de palavras e intenção em comum (caso de uso, recurso, integração, comparação, preço, local). Um tema precisa de 3+ termos candidatos ou 5+ conversões para justificar um grupo de anúncios próprio; temas menores entram no grupo de anúncios existente mais próximo.
5. Destino e tipo de correspondência. Padrão: adicione a um grupo de anúncios temático existente com correspondência ampla e lances inteligentes quando essa campanha tiver 30+ conversões em 30 dias. Adicione como de frase ou exata quando a campanha usar lances manuais ou tiver menos de 30 conversões, ou quando o termo precisar levar a um anúncio e a uma página de destino específicos. Não crie grupos de anúncios de palavra-chave única.
6. Termos de marca e de concorrentes: os de marca vão para a campanha de marca como exata ou de frase; termos de concorrentes com 2+ conversões recebem a recomendação de uma campanha de concorrentes separada, nunca misturados em grupos de anúncios genéricos.
7. Performance Max: categorias com conversões que as campanhas de Pesquisa não cobrem são candidatas a palavras-chave de Pesquisa somente se o usuário quiser que a Pesquisa fique com elas; diga quais.
8. Para cada tema, nomeie a página de destino mais usada pelos termos que convertem (a partir da URL final do grupo de anúncios) e diga se nenhuma página corresponde ao tema.

Os limites são padrões; o usuário pode alterá-los.

## Saída
Tabela 1, ordenada por conversões decrescente:
termo de pesquisa | tema | conversões | CPA ou ROAS | palavra-chave correspondente atual | veredito (adicionar palavra-chave, observar, campanha de marca, campanha de concorrente) | tipo de correspondência | grupo de anúncios de destino

Tabela 2: tema | termos | conversões | custo | destino (grupo de anúncios existente ou novo grupo de anúncios) | página de destino.

Em seguida, quatro frases: primeiro o tema com mais conversões, o número de palavras-chave a adicionar, as categorias do PMax que a Pesquisa deve ou não assumir e a lacuna de página de destino, se houver.
