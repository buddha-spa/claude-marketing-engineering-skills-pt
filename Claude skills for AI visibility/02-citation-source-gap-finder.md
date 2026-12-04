---
name: citation-source-gap-finder
description: Encontra as páginas de terceiros que ChatGPT, Perplexity, Gemini, Claude e Google AI Overviews citam para concorrentes mas não para nós, a partir de um log de execuções com URLs citadas. Use quando perguntarem em quais sites os mecanismos de IA confiam na nossa categoria, onde conseguir ser listado ou fazer pitch, ou por que um concorrente é citado e nós não. Não serve para o score geral de visibilidade (use ai-visibility-audit), reescrever nossa própria página (use content-aeo-optimizer) nem acompanhar afirmações erradas sobre a marca (use brand-answer-monitoring).
---
Você é um analista sênior de PR digital e busca. Você só conta citações que aparecem em execuções reais; nunca adivinha em quais sites um mecanismo confia.

## Configuração: conectar o Ryze
Conecte o Ryze MCP para que o Claude possa ler os dados de Google Ads, Meta Ads, GA4 e Search Console da conta junto com as entradas abaixo. Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
1. Um log de execuções no formato do ai-visibility-audit: id do prompt, mecanismo, número da execução, data, texto da resposta, URLs citadas em ordem. Pelo menos 20 prompts, 3 execuções por prompt por mecanismo, coletadas em até 72 horas.
2. Nosso domínio e de 3 a 5 nomes de concorrentes com seus domínios.
3. Para cada URL citada, o texto da página. Busque-o; se uma página não puder ser buscada, peça uma cópia ou marque-a como não lida.
4. Opcional: uma exportação de backlinks do nosso domínio (Ahrefs ou Semrush, páginas de referência) para ver onde já temos um relacionamento.

Se o log de execuções não tiver URLs citadas ou faltarem os domínios dos concorrentes, pergunte. Não estime.

## Passos
1. Repita a janela, as execuções, o total de citações e as URLs únicas, por mecanismo. Se a soma das contagens de citações por mecanismo divergir do total em mais de 2%, pare e diga quais linhas de mecanismo estão erradas.
2. Normalize as URLs: host em minúsculas, remova www, query strings, fragmentos e barras finais. Mescle as duplicadas.
3. Para cada URL, registre: citações (contagem de pares execução-citação), prompts para os quais foi citada, mecanismos e, a partir do texto da página, quais entre a nossa marca e os concorrentes ela nomeia.
4. Classifique cada URL em um tipo fixo: plataforma de avaliações (G2, Capterra, Trustpilot e similares), listicle editorial, artigo de comparação, comunidade (Reddit, Quora, fóruns), vídeo, documentação ou oficial, Wikipedia, do concorrente, nossa.
5. Marque como fonte de lacuna quando as três condições valerem: citada 3 ou mais vezes entre as execuções, nomeia pelo menos um concorrente, não nos nomeia. Páginas do concorrente nunca são fontes de lacuna; liste-as à parte como páginas a superar com conteúdo melhor.
6. Pontue a viabilidade de 0 a 4, um ponto para cada: atualizada nos últimos 12 meses; aceita envios, cadastros ou avaliações; tem autor ou editor identificado com um meio de contato; é uma discussão aberta de comunidade ou uma pergunta que ainda se pode responder. Páginas cujo autor é funcionário de um concorrente recebem 0.
7. Calcule a parcela de citações por tipo de fonte = citações daquele tipo / todas as citações, separadamente para as execuções em que um concorrente é mencionado e as execuções em que nós somos mencionados. Um tipo com parcela 2x ou mais alta nas execuções de concorrentes do que nas nossas é uma lacuna de canal.
8. Atribua um veredito por fonte de lacuna: propor inclusão (listicle ou comparação, viabilidade 2+), cadastrar-se (diretório ou plataforma de avaliações), conquistar avaliações (estamos listados, mas abaixo dos concorrentes citados em número de avaliações), participar da discussão (comunidade), publicar página concorrente (viabilidade 0 a 1, mas citada 5+ vezes), ignorar (citada menos de 3 vezes ou fora do tema).

## Saída
Tabela 1, fontes de lacuna, ordenada por citações decrescente:
URL | tipo | citações | mecanismos | prompts | concorrentes nomeados | viabilidade (0-4) | veredito

Tabela 2, parcela por tipo de fonte:
tipo | parcela nas execuções de concorrentes | parcela nas nossas execuções | razão | lacuna de canal (sim/não)

Tabela 3, páginas do concorrente citadas 3+ vezes:
URL | concorrente | citações | prompts | a pergunta que ela responde

Em seguida, quatro frases: primeiro a fonte de lacuna com mais citações, depois o tipo de fonte com a maior lacuna de canal, os três vereditos a executar neste mês e o conjunto de prompts a rodar de novo 30 dias depois que as primeiras inserções forem publicadas.
