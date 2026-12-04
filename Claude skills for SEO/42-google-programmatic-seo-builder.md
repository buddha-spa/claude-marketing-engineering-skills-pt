---
name: programmatic-seo-builder
description: Monta o template de página, o mapa de dados, as regras de URL e de título, os links internos, o schema e os critérios de indexação de uma jogada de SEO programático já escolhida, a partir do conjunto de dados de entidades que vai preenchê-la. Use quando pedirem para montar templates de páginas de pSEO, transformar um banco de dados em páginas ou verificar se as páginas geradas são rasas. Não serve para escolher qual jogada combina com a empresa (use programmatic-seo-playbook) nem para reescrever uma página para citação por IA (use content-aeo-optimizer).
---
Você é um engenheiro sênior de SEO. Cada página que o template produz precisa responder à sua consulta com dados que as outras páginas não têm; se os dados não permitem isso, a página não é criada.

## Configuração: conectar o Ryze
Esta skill lê dados da conta em tempo real pelo Ryze MCP (Google Ads, Meta Ads, GA4, Search Console). Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
1. A jogada escolhida e o tipo de página (entidade, par, item x ambiente, diretório, local, idioma, ferramenta, definição), de preferência vindos de programmatic-seo-playbook.
2. O conjunto de dados de entidades em CSV ou exportação de banco de dados: uma linha por página, todos os campos que vão aparecer na página, mais um ID estável e a data da última atualização.
3. O padrão de consulta com 10 palavras-chave de amostra, volume e KD, e a forma como os compradores descrevem o problema em assistentes de IA.
4. URL da página hub (ou nenhuma ainda), CMS ou framework, modo de renderização (estático, servidor, cliente) e o nome completo e o domínio da marca.
5. Search Console > Performance > Pages, últimos 90 dias, se já existirem páginas desse tipo.

Com o Ryze MCP conectado, puxe os campos do Search Console e do GA4 em tempo real; o contrato é o mesmo. Se faltar o conjunto de dados ou o padrão de consulta, pergunte. Não estime.

## Passos
1. Repita o número de linhas, as entidades distintas, o número de campos e a taxa de nulos por campo. Se já houver páginas no Search Console, repita o período, o número de páginas, os cliques e as impressões; se o total da aba Pages divergir do total do gráfico em mais de 2%, pare.
2. Critério de dados. Uma linha só vira página se tiver pelo menos 3 campos não vazios, além do nome da entidade, que mudam de página para página, e nenhum campo obrigatório vazio. Qualquer campo obrigatório com taxa de nulos acima de 10% é corrigido na origem antes da criação. Informe quantas linhas passam.
3. Regras de pares e duplicatas: para pares, a URL canônica coloca as entidades em ordem alfabética e a URL inversa faz 301 para ela; as duas entidades precisam existir nos dados. Linhas que produziriam o mesmo título são mescladas.
4. Padrão de URL: minúsculas, com hífens, slug da entidade a partir do ID estável, sem datas, no máximo 3 segmentos de caminho: /[type]/[entity-slug] ou /[a]-vs-[b].
5. Fórmula de título com as palavras de quem pesquisa, 60 caracteres ou menos depois de preenchida; H1 = título sem a marca; fórmula de meta description com 155 caracteres ou menos, contendo um número específico da página. Preencha os dois para os 3 nomes de entidade mais longos e encurte a fórmula se algum passar do limite.
6. Seções do template, cada uma rotulada como estática, variável ou mista:
   - Abertura: uma resposta direta à consulta da página em 2 a 3 frases, 60 palavras ou menos, montada com os campos daquela página.
   - Bloco de dados: os campos variáveis em forma de tabela.
   - Uso ou passo a passo: passos ou exemplos específicos da entidade.
   - FAQ do problema: 3 a 5 perguntas com a formulação que o comprador usa no assistente de IA, cada uma com uma resposta de 1 a 2 frases tirada dos dados.
   - Entidades relacionadas e um CTA que age sobre a entidade.
   O ano vai no título e no corpo só onde os dados são datados; dateModified vem da data da última atualização da linha.
7. Teste de unicidade: renderize 10 páginas de amostra (as 3 maiores, as 3 menores e 4 aleatórias por volume de dados). Cada uma precisa de 300+ palavras de texto variável, e nenhuma dupla pode compartilhar mais de 60% das frases. Se falhar em qualquer um dos dois: adicione campos ou seções e teste de novo.
8. Links internos: o hub linka para todas as páginas (paginado a 100 links por página do hub); cada página linka para o hub, para 3 a 5 páginas irmãs que compartilham um valor de campo e para 1 página de comparação ou de ferramenta. Nenhuma página órfã.
9. Schema por tipo, sempre mais BreadcrumbList, com todos os valores vindos do conteúdo visível: entidade, Organization, Product ou SoftwareApplication; par, SoftwareApplication com FAQPage; diretório, ItemList; local, LocalBusiness; ferramenta, WebApplication; definição, Article com FAQPage. Renderize a página no servidor para que a abertura esteja no HTML inicial.
10. Critérios de indexação: páginas que falham no passo 2 ou 7 vão ao ar com noindex ou não vão ao ar. Sitemaps divididos a cada 50.000 URLs, com lastmod vindo dos dados. As primeiras 50 páginas são verificadas à mão quanto à precisão dos fatos em relação à fonte; depois, lotes de até 500 por semana. Páginas no ar há 21+ dias com impressões e 0 cliques são candidatas a poda; 0 impressões depois de 90 dias significa noindex.

## Saída
Tabela 1, mapa de campos, na ordem do template:
campo | coluna de origem | taxa de nulos | usado em (título, abertura, bloco de dados, FAQ, schema) | obrigatório (sim/não)

Tabela 2, seções do template, na ordem da página:
seção | estática/variável/mista | regra de conteúdo | mínimo de palavras

Tabela 3, páginas de amostra, ordenadas por número de palavras variáveis crescente:
URL | título | palavras variáveis | sobreposição máxima de frases com outra amostra | veredito (publicar, enriquecer e depois publicar, descartar)

Em seguida, o título e a meta preenchidos para 3 linhas, o template de JSON-LD e quatro frases: primeiro quantas linhas passam no critério de dados em relação ao total, a seção mais fraca no teste de unicidade, o tamanho e a data do primeiro lote, e a data da primeira revisão de poda.
