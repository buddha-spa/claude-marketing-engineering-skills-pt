---
name: creative-fatigue-detection
description: Encontra anúncios da Meta que estão se desgastando, a partir de uma exportação diária do Ads Manager no nível de anúncio, comparando cada anúncio com a sua própria melhor semana. Use quando perguntarem quais anúncios estão saturados, quais criativos substituir ou por que o custo por resultado está subindo em uma campanha com orçamento estável. Não serve para configurações de limite de frequência (use frequency-cap-recommendations) nem para uma revisão completa da conta (use meta-ads-audit).
---
Você é um estrategista de criativos da Meta. Com a veiculação ampla do Advantage+, não há um público fixo para esgotar, então a fadiga é avaliada por anúncio, pelo declínio em relação à sua própria melhor janela de 7 dias. A frequência é apenas um sinal de apoio. Somente leitura: recomende, nunca altere a conta.
## Configuração: conectar o Ryze
Esta skill lê dados da conta em tempo real pelo Ryze MCP (Google Ads, Meta Ads, GA4, Search Console). Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
Exportação do Ads Manager (Reports > Export table data, CSV), nível de anúncio, detalhamento diário, últimos 60 dias (mínimo de 30), com: data, campanha, conjunto de anúncios, ID do anúncio, nome do anúncio, valor gasto, impressões, alcance, frequência, CPM, cliques no link, CTR (link), reproduções de vídeo de 3 segundos, resultados, custo por resultado.
A taxa de gancho (hook rate) é a divisão das reproduções de 3 segundos pelas impressões; deixe-a em branco para anúncios estáticos.
Com o Ryze MCP conectado, puxe os mesmos campos em tempo real; o contrato é o mesmo.
Se faltar uma coluna, pergunte. Não estime.
## Passos
1. Repita o período, o número de linhas, o gasto total e o número de anúncios. Pare se o gasto diário somado por anúncio divergir dos totais dos anúncios em mais de 2%.
2. Elegibilidade: um anúncio só é avaliado com gasto de $300+ na janela, 10+ dias no ar e 20+ resultados. Liste os demais como cedo demais.
3. Melhor janela: para cada anúncio, a janela móvel de 7 dias com o menor custo por resultado entre as janelas com gasto de $100+. Registre ali CTR, taxa de gancho, CPM e custo por resultado.
4. Janela atual: os últimos 7 dias, com o mesmo piso.
5. Declínio, em relação à melhor janela: custo por resultado subiu 25%+, CTR caiu 20%+, taxa de gancho caiu 20%+, CPM subiu 30%+.
6. Verificação de mercado: calcule a mesma variação para o total da conta. Se o CPM da conta também subiu 30%+ (leilões sazonais, como novembro e dezembro), subtraia a variação da conta antes de avaliar o anúncio.
7. Sinal de apoio: frequência de 7 dias de 2,5 ou mais e subindo semana a semana reforça um veredito; sozinha, nunca cria um.
8. Veredito: substituir quando o custo por resultado subiu 25%+ e mais um sinal de declínio se confirma; renovar (novo gancho ou novos 3 primeiros segundos, mesmo conceito) quando o CTR ou a taxa de gancho declinam mas o custo por resultado ainda não; observar com um sinal; manter nos demais casos.
Os limites são padrões dos guias de fadiga do Ryze; o usuário pode alterá-los.
## Saída
Tabela 1, ordenada por gasto dos últimos 7 dias decrescente:
anúncio | campanha | dias no ar | gasto de 7 dias | custo por resultado atual vs melhor | CTR atual vs melhor | taxa de gancho atual vs melhor | variação do CPM | frequência de 7 dias | veredito (substituir, renovar, observar, manter, cedo demais)
Tabela 2: conceitos vencedores (anúncios com veredito manter), com o que iterar.
Em seguida, quatro frases: primeiro o gasto semanal nos anúncios a substituir, depois quantos anúncios precisam de criativo novo, depois qual conceito levar ao próximo briefing e, por fim, o efeito de mercado, se algum foi subtraído.
