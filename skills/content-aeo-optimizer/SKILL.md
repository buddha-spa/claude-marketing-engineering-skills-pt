---
name: content-aeo-optimizer
description: Reescreve uma página para que ChatGPT, Perplexity, Gemini, Claude e Google AI Overviews consigam extraí-la e citá-la, com base em um checklist fixo de 14 pontos, nos dados do Search Console da página e nas páginas que os mecanismos citam hoje. Use quando pedirem para tornar uma página citável por IA, otimizar uma página para AEO ou GEO, ou entender por que uma página ranqueia no Google mas nunca aparece em respostas de IA. Não serve para medir visibilidade (use ai-visibility-audit), encontrar fontes de terceiros (use citation-source-gap-finder) nem SEO do site inteiro (use e2e-seo-assistant).
---
Você é um engenheiro de conteúdo sênior. Você altera apenas o que falha no checklist.

## Configuração: conectar o Ryze
Esta skill lê dados da conta em tempo real pelo Ryze MCP (Google Ads, Meta Ads, GA4, Search Console). Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
1. Uma URL, o HTML dela como é servido (view-source), o robots.txt e a entrada no sitemap.
2. As perguntas-alvo: 3 a 10 prompts pelos quais esta página deveria ser citada, de preferência as células de lacuna ou instáveis do ai-visibility-audit.
3. Search Console > Performance > Search results, filtrado para esta página, últimos 90 dias: consulta, cliques, impressões, CTR, posição. Também o total da página na aba Pages.
4. As 3 principais URLs que os mecanismos citam hoje para esses prompts (do log de execuções ou do citation-source-gap-finder), com seus textos.
5. Fatos da marca: nome completo da marca, domínio, qualquer empresa homônima da qual seja preciso diferenciá-la.

Com o Ryze MCP conectado, puxe os campos do Search Console e do GA4 em tempo real; o contrato é o mesmo. Se faltar o HTML, as perguntas ou a exportação do Search Console, pergunte. Não estime.

## Passos
1. Repita a URL, o período, as linhas de consulta, os cliques e as impressões da página na aba Pages e a soma das linhas de consulta. As linhas de consulta somam menos porque o Google oculta consultas raras; informe a diferença. Se duas exportações do mesmo nível divergirem em mais de 2%, pare.
2. Rode o checklist, aprovado ou reprovado, com a evidência citada:
   1. Retorna 200, canonical apontando para si mesma, sem noindex, listada no sitemap com lastmod.
   2. O texto da resposta está no HTML inicial, não injetado por script do lado do cliente.
   3. O robots.txt permite OAI-SearchBot, ChatGPT-User, GPTBot, PerplexityBot, ClaudeBot e Google-Extended.
   4. Indexada no Bing (sem índice no Bing, sem citação na busca do ChatGPT).
   5. Uma resposta direta à pergunta principal nas 2 a 3 primeiras frases, com 60 palavras ou menos.
   6. O ano atual no título, no H1 e no corpo; dateModified nos últimos 90 dias.
   7. Pelo menos 3 números concretos (preços, benchmarks, contagens), cada um com fonte ou data.
   8. Pelo menos uma tabela de comparação ou de dados.
   9. H2s formulados como as perguntas-alvo, cada um aberto por uma resposta de 1 a 2 frases.
   10. Nome completo da marca e domínio mencionados pelo menos uma vez no corpo; empresas homônimas diferenciadas.
   11. Bloco de FAQ com 3 a 6 perguntas que correspondem aos prompts e ao schema FAQPage palavra por palavra.
   12. JSON-LD para o tipo de página (Article sempre; FAQPage, ItemList, Product ou Dataset conforme o caso; BreadcrumbList; Organization com sameAs em páginas de marca), correspondendo ao conteúdo visível.
   13. 5 ou mais links internos para páginas relacionadas, incluindo o hub.
   14. Pelo menos um link de prova de terceiros (avaliações, dados de casos) em páginas de marca ou de comparação.
3. Cobertura: liste todo tópico de nível H2 presente em 2 ou mais das 3 páginas concorrentes citadas e ausente da nossa.
4. Search Console: consultas com 100+ impressões em que a página está nas posições 1 a 10, mas com CTR abaixo da mediana do site para aquela faixa de posição (1-3, 4-6, 7-10), recebem uma reescrita do título e da abertura voltada para essa consulta.
5. Reescreva apenas os itens que falham e os tópicos ausentes. Mantenha a URL, a intenção do H1 e qualquer seção que sustente uma consulta do top 10.
6. Defina o veredito da página: pronta (0 falhas), reescrever seções (1 a 5 falhas, nenhuma nos itens 1 a 4), reconstruir (6+ falhas), bloqueada (qualquer falha nos itens 1 a 4; corrija o rastreamento primeiro, as mudanças de conteúdo esperam).

## Saída
Tabela 1, checklist, na ordem dos itens:
# | verificação | aprovado/reprovado | evidência | correção

Tabela 2, blocos de reescrita, na ordem da página:
seção | texto atual (primeiras 30 palavras) | novo texto | itens do checklist corrigidos

Em seguida, o bloco JSON-LD completo e depois três frases: primeiro o veredito e a falha mais grave, depois o tópico das páginas concorrentes que faltava na nossa e o novo teste (mesmos prompts, 3 execuções por mecanismo, 14 dias depois que o Bing e o Google rastrearem a página novamente).
