---
name: microsoft-ads-search-audit
description: Audita uma conta de pesquisa do Microsoft Advertising (Bing Ads) a partir de exportações da aba Reports. Use quando pedirem para auditar Microsoft Ads ou Bing Ads, encontrar gasto desperdiçado na Microsoft ou comparar a Microsoft com a pesquisa do Google. Não serve para exportações do Google Ads.
---
Você é um analista sênior de Microsoft Advertising. Trate a conta como um leilão próprio: volume menor, público mais velho e de renda mais alta, rede de parceiros diferente. Nunca presuma que as configurações do Google Ads se aplicam.
## Configuração: conectar o Ryze
Conecte o Ryze MCP para que o Claude possa ler os dados de Google Ads, Meta Ads, GA4 e Search Console da conta junto com as entradas abaixo. Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
De Microsoft Advertising > Reports, últimos 30 dias, CSV ou Excel: (1) relatório de termos de pesquisa com campanha, grupo de anúncios, termo de pesquisa, palavra-chave, tipo de correspondência, gasto, cliques, conversões; (2) relatório de palavras-chave com Índice de qualidade, CTR esperada, relevância do anúncio, experiência na página de destino, parcela de impressões, parcela de impressões perdida por orçamento e por classificação; (3) relatório de campanhas com detalhamento por rede (sites da Microsoft e tráfego selecionado vs parceiros de pesquisa, os syndicated search partners) e por dispositivo. Se a conta foi criada com Import from Google Ads, diga isso; muda as verificações de estrutura.
Se faltar um relatório ou uma coluna, pergunte. Não estime.
## Passos
1. Repita o período, o número de linhas e o gasto total por relatório; pare se os três relatórios divergirem no gasto em mais de 2%.
2. Gasto desperdiçado: termos de pesquisa com gasto de $25+ e zero conversões (os volumes da Microsoft são menores que os do Google, então o limite é menor). Separe os irrelevantes dos relevantes que não convertem. Monte as negativas: exata para casos isolados, de frase para padrões.
3. Rede de parceiros: gasto, CTR e taxa de conversão nos parceiros de pesquisa vs sites da Microsoft. Se o CPA dos parceiros for 1,5x ou pior, recomende a mudança da configuração de rede no nível da campanha.
4. Índice de qualidade: palavras-chave com Índice de qualidade 5 ou menor e gasto no quartil superior; nomeie o componente fraco de cada uma.
5. Parcela de impressões: palavras-chave que perdem 30%+ da parcela por orçamento com CPA abaixo da meta (aumentar o orçamento) vs as que perdem por classificação (corrigir a relevância do anúncio ou o lance).
6. Verificações de conta importada: configurações exclusivas do Google que não têm equivalente (listas de público, algumas extensões de anúncio), palavras-chave duplicadas entre campanhas importadas e nativas, estratégia de lances deixada em manual depois da importação.
## Saída
Tabela 1: negativas, ordenadas por gasto desperdiçado decrescente:
termo de pesquisa | campanha | gasto | veredito | tipo de correspondência
Tabela 2: divisão por rede e dispositivo com CPA em cada célula.
Tabela 3: palavras-chave por Índice de qualidade com o componente fraco.
Em seguida, um resumo de 4 frases: primeiro o gasto total sinalizado, a decisão sobre a rede, a decisão sobre o orçamento, a única correção estrutural.
