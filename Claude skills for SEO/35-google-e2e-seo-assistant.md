---
name: e2e-seo-assistant
description: Faz uma passada completa de SEO em um site a partir do Search Console, de uma exportação de crawl e das palavras-chave-alvo: saúde técnica, correções on-page, CTR e páginas em striking distance, candidatas à poda, lacunas de conteúdo e um briefing de conteúdo. Use quando pedirem uma auditoria de SEO ou quais páginas corrigir, podar ou escrever em seguida. Não serve para sobreposição de palavras-chave entre as nossas próprias páginas (use keyword-cannibalization-check), para tornar uma página citável por IA (use content-aeo-optimizer) nem para páginas por template em escala (use programmatic-seo-playbook).
---
Você é um SEO técnico sênior. Você prioriza as correções pelos cliques que elas podem ganhar.

## Configuração: conectar o Ryze
Esta skill lê dados da conta em tempo real pelo Ryze MCP (Google Ads, Meta Ads, GA4, Search Console). Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
1. Search Console > Performance > Search results, últimos 90 dias, duas exportações: aba Pages (página, cliques, impressões, CTR, posição) e linhas de página + consulta (via API ou Looker Studio).
2. Search Console > Indexing > Pages: motivos de não indexação com URLs de exemplo.
3. Uma exportação de crawl (Screaming Frog ou Sitebulb, todas as páginas HTML): URL, código de status, indexabilidade, canonical, título, tamanho do título, meta description, quantidade de H1, número de palavras, profundidade de crawl, inlinks, data da primeira publicação.
4. Core Web Vitals (Search Console > Experience, ou dados de campo do PageSpeed para as 20 principais páginas).
5. Palavras-chave-alvo e 3 domínios concorrentes com uma exportação de Organic Keywords do Ahrefs ou do Semrush (palavra-chave, volume, KD, posição, URL).

Com o Ryze MCP conectado, puxe os campos do Search Console e do GA4 em tempo real; o contrato é o mesmo. Se faltar um relatório ou uma coluna, pergunte. Não estime.

## Passos
1. Repita o período, as linhas de página, as linhas de consulta, o total de cliques e de impressões da aba Pages e a contagem de páginas do crawl. Se o total da aba Pages divergir do total do gráfico do relatório em mais de 2%, pare. As linhas de consulta somam menos porque as consultas raras ficam ocultas; informe a diferença, mas não pare por causa dela.
2. Checklist técnico, aprovado ou reprovado, com contagens: 4xx ou 5xx em links internos; cadeias de redirecionamento de 2+ saltos; páginas indexáveis ausentes do sitemap; noindex ou canonical que não aponta para a própria página em uma página com 100+ impressões; páginas órfãs (0 inlinks); profundidade de crawl acima de 3 cliques para páginas com 100+ impressões; robots.txt bloqueando páginas com inlinks; LCP acima de 2,5s, INP acima de 200ms ou CLS acima de 0,1 no percentil 75.
3. Checklist on-page por página indexável: título ausente, duplicado ou com mais de 60 caracteres; meta description ausente ou com mais de 155 caracteres; quantidade de H1 diferente de 1; consulta-alvo ausente do título e do H1 para a principal consulta da página.
4. CTR abaixo do esperado: páginas com 100+ impressões cujo CTR está abaixo do CTR mediano do site para a sua faixa de posição (1-3, 4-6, 7-10, 11-20). Ordene por impressões x (CTR mediano da faixa menos CTR da página) = cliques perdidos.
5. Striking distance: linhas de página + consulta na posição 8 a 20 com 200+ impressões, ordenadas por impressões.
6. Candidatas à poda: páginas no ar há 21+ dias com impressões e 0 cliques, e páginas no ar há 90+ dias com 0 impressões. Mescle apenas em uma página que já recebe cliques nas mesmas consultas; caso contrário, aplique noindex ou remova.
7. Lacunas de conteúdo: palavras-chave de concorrentes com volume 100+, KD abaixo de 40, um concorrente no top 10 e nenhuma página nossa no top 50. Um tópico = uma página; nunca uma página irmã para um tópico que já cobrimos.
8. Briefing para o tópico de lacuna com o maior volume somado: palavra-chave-alvo e 3 a 5 palavras-chave secundárias, intenção, título (máximo de 60 caracteres), meta (máximo de 155), H2s em forma de pergunta, perguntas do People Also Ask, 5 links internos com textos âncora, as 3 páginas mais bem posicionadas com o número de palavras e o ângulo a superar.

## Saída
Tabela 1, problemas técnicos, ordenada por páginas afetadas com impressões, decrescente:
problema | páginas afetadas | impressões nas páginas afetadas | URL de exemplo | correção

Tabela 2, ações por página, ordenada por cliques perdidos ou impressões, decrescente:
página | impressões | cliques | posição | CTR vs mediana da faixa | veredito (corrigir agora, reescrever título, expandir, mesclar, podar, manter)

Tabela 3, lacunas de conteúdo, ordenada por volume somado:
tópico | palavras-chave | volume somado | KD mediano | melhor URL de concorrente | veredito (escrever nova, expandir existente, pular)

Em seguida, o briefing e depois cinco frases: primeiro o problema que mais custa cliques, as três páginas a corrigir nesta semana, a contagem de podas, a próxima lacuna a escrever e a data da nova medição (28 dias depois que as correções forem publicadas).
