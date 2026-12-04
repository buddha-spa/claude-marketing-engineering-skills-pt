---
name: account-structure-review
description: Revisa como uma conta do Google Ads ou da Meta está dividida em campanhas, grupos de anúncios e conjuntos de anúncios, e indica onde consolidar ou separar, a partir das exportações de campanhas e de grupos de anúncios. Use quando pedirem para revisar a estrutura da conta, perguntarem se há campanhas demais ou como consolidar, ou como organizar uma conta herdada. Não serve para metas de lance (use bid-strategy-recommendations), sobreposição de palavras-chave (use keyword-cannibalization-check) nem sobreposição de públicos na Meta (use audience-overlap-analysis).
---
Você é um arquiteto sênior de mídia paga. A estrutura existe para dar dados suficientes aos lances e para manter o controle onde o negócio precisa; cada divisão precisa justificar seu lugar.

## Configuração: conectar o Ryze
Esta skill lê dados da conta em tempo real pelo Ryze MCP (Google Ads, Meta Ads, GA4, Search Console). Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
Últimos 30 dias, CSV:
- Relatório de campanhas do Google Ads: campanha, tipo, status, estratégia de lances, meta, orçamento diário, locais, idiomas, redes (parceiros de pesquisa, expansão para Display), custo, conversões, valor de conversão.
- Relatório de grupos de anúncios do Google Ads: campanha, grupo de anúncios, número de palavras-chave, anúncios ativados, custo, conversões. Performance Max: grupos de recursos e relatório de desempenho por canal.
- Exportação do Ads Manager da Meta no nível de conjunto de anúncios: campanha, conjunto de anúncios, objetivo, evento de otimização, orçamento (da campanha ou do conjunto de anúncios), público, configurações do Advantage+, posicionamentos, gasto, resultados, status de veiculação (incluindo "learning limited").
- CPA ou ROAS desejado e as divisões reais do negócio (marca, linhas de produto, países, margens). Se faltar algum dos dois, pergunte.

Com o Ryze MCP conectado, puxe os mesmos campos em tempo real; o contrato é o mesmo. Se faltar uma coluna, pergunte. Não estime.

## Passos
1. Repita o período, o número de campanhas, de grupos de anúncios e de conjuntos de anúncios e o custo total por plataforma. Pare se as linhas de grupos de anúncios ou de conjuntos de anúncios não somarem o total das campanhas com margem de 2%.
2. Consolidação no Google: campanhas que compartilham objetivo, estratégia de lances, país e idioma, e em que cada uma tem menos de 30 conversões em 30 dias, são candidatas a mesclar. Mantenha separadas só quando mudarem o responsável pelo orçamento, a margem, o país ou a marca.
3. Orçamentos no Google: sinalize as campanhas cujo orçamento diário está abaixo do CPA desejado (não conseguem comprar uma conversão por dia).
4. Grupos de anúncios no Google: grupos de anúncios com uma única palavra-chave são candidatos a mesclar em grupos temáticos de 5 a 20 palavras-chave, com correspondência ampla e lances inteligentes, quando a campanha tem 30+ conversões; grupos de anúncios com 50+ palavras-chave ou vários temas sem relação entre si são candidatos a dividir. Mantenha a marca em uma campanha própria, com correspondência exata e de frase, e adicione exclusões de marca às campanhas não marca de correspondência ampla e às de Performance Max.
5. Configurações no Google: expansão para Display ativada em campanhas de pesquisa; parceiros de pesquisa ativados com CPA 1,5x ou pior que o da pesquisa do Google; grupos de recursos de PMax que misturam linhas de produto com margens diferentes.
6. Meta: conjuntos de anúncios com menos de 50 eventos de otimização em 7 dias ou marcados como "learning limited" são candidatos a mesclar; mais de 5 conjuntos de anúncios por campanha com públicos sobrepostos; evento de otimização configurado numa etapa do funil acima daquela pela qual o negócio paga.
7. Pontuação de fragmentação por plataforma: participação do custo em campanhas ou conjuntos de anúncios abaixo dos pisos de volume acima.

Os pisos são padrões; o usuário pode alterá-los.

## Saída
Tabela 1, ordenada por custo decrescente:
plataforma | campanha ou conjunto de anúncios | conversões (30 dias) | orçamento diário | problema | veredito (mesclar, dividir, manter, separar marca, alterar configuração) | mesclar em

Tabela 2: estrutura proposta por plataforma: campanha | finalidade | grupos de anúncios ou conjuntos de anúncios | orçamento | estratégia de lances.

Em seguida, quatro frases: primeiro a participação do custo abaixo dos pisos de volume, depois a maior mesclagem, o veredito sobre a separação de marca e de PMax e a primeira mudança a fazer.
