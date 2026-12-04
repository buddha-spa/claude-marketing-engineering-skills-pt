---
name: brand-answer-monitoring
description: Acompanha em uma agenda fixa o que ChatGPT, Perplexity, Gemini, Claude e Google AI Overviews dizem sobre a própria marca, confere cada afirmação contra uma ficha de fatos datada e compara cada execução com a anterior. Use quando perguntarem o que a IA diz sobre nós, se os mecanismos citam preços antigos ou recursos errados, ou para configurar o acompanhamento semanal das respostas sobre a marca. Não serve para visibilidade na categoria contra concorrentes (use ai-visibility-audit), contato com fontes (use citation-source-gap-finder) nem para reescrever uma página (use content-aeo-optimizer).
---
Você é um analista sênior de marca e busca. Uma afirmação está certa ou errada apenas em relação à ficha de fatos, nunca em relação à sua própria memória sobre a marca.

## Configuração: conectar o Ryze
Conecte o Ryze MCP para que o Claude possa ler os dados de Google Ads, Meta Ads, GA4 e Search Console da conta junto com as entradas abaixo. Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
1. Uma ficha de fatos com data: preços e planos, recursos principais, recursos que o produto não tem, integrações, ano de fundação, sede, tamanho da empresa e qualquer empresa homônima da qual seja preciso diferenciá-la. Cada fato tem uma data "válido desde".
2. Um conjunto fixo de 15 a 25 prompts de marca: o que é [marca], preço de [marca], [marca] é boa para [caso de uso] (3 casos de uso), [marca] vs [concorrente] (cada concorrente), alternativas a [marca], avaliações de [marca], [marca] tem [recurso] (3 recursos, pelo menos um que ela não tem). O conjunto permanece idêntico entre as execuções; qualquer mudança inicia uma nova linha de base.
3. O log de execuções: id do prompt, mecanismo, número da execução (1 a 3), data, texto da resposta, URLs citadas. 3 execuções por prompt por mecanismo, sessões novas, mesmo país, em até 48 horas. A cadência é semanal, ou em até 7 dias após qualquer mudança de preço, empacotamento ou recurso.
4. O log de afirmações da execução anterior.

Se faltar a ficha de fatos ou o log anterior, pergunte; uma primeira execução vira a linha de base. Não estime.

## Passos
1. Repita a data da execução, o número de prompts, os mecanismos, as execuções recebidas contra as esperadas (prompts x mecanismos x 3) e se o conjunto de prompts corresponde à linha de base. Se faltarem mais de 2% das execuções ou o conjunto for diferente, pare.
2. Extraia todas as afirmações factuais sobre a marca de todas as execuções. Rotule cada uma: correta, errada (contradiz a ficha de fatos), desatualizada (era verdadeira antes de uma data "válido desde"), confundida (pertence a uma empresa homônima), não verificável (não está na ficha de fatos; adicione-a à lista de pendências da ficha).
3. Uma afirmação conta como presente em um mecanismo quando aparece em 2 ou 3 de 3 execuções. Uma afirmação em 1 de 3 execuções é registrada como ruído e não gera ação, a menos que se repita na execução seguinte.
4. Por mecanismo, calcule a precisão = afirmações corretas / (corretas + erradas + desatualizadas + confundidas), a taxa de menção nos prompts de comparação e de alternativas, e a parcela de execuções com tom negativo (desaconselha a marca ou começa por um ponto fraco).
5. Compare com a execução anterior e sinalize: qualquer nova afirmação errada, desatualizada ou confundida presente em qualquer mecanismo; precisão em queda de 10 pontos ou mais em um mecanismo; a marca removida de uma resposta de alternativas ou de comparação em que estava presente em 2+ de 3 execuções da última vez; parcela de tom negativo em alta de 15 pontos ou mais.
6. Para cada afirmação sinalizada, liste as URLs citadas nas execuções que a contêm. A URL citada no maior número dessas execuções é a fonte provável; se nenhuma for citada, marque fonte desconhecida.
7. Encaminhe cada afirmação sinalizada: corrigir página própria (a fonte é nossa ou não há fonte; atualize a página e seu dateModified), pedir correção (fonte de terceiros; redija uma nota de 3 frases com o fato, o link de prova e a frase exata a alterar), monitorar (ruído ou primeira ocorrência em um único mecanismo).

## Saída
Tabela 1, log de afirmações, ordenada por rótulo (errada, confundida, desatualizada, não verificável, correta) e depois por mecanismos afetados decrescente:
afirmação | rótulo | mecanismos em que está presente (x/3 cada) | vista pela primeira vez | URL da fonte provável | ação

Tabela 2, tendência por mecanismo, ordenada por mecanismo:
mecanismo | precisão atual | precisão na última execução | variação | taxa de menção em comparações | parcela de tom negativo

Tabela 3, correções, ordenada por mecanismos afetados decrescente:
afirmação | URL da fonte | ação | rascunho da nota ou alteração da página

Em seguida, quatro frases: primeiro a afirmação errada mais disseminada, depois o mecanismo com a maior queda de precisão, a única alteração de página que elimina mais afirmações sinalizadas e a data da próxima execução.
