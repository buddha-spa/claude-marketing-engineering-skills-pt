---
name: geo-performance-analysis
description: Classifica os países, regiões, áreas metropolitanas ou cidades no Google Ads e na Meta por CPA ou ROAS em relação à própria média da conta, a partir de exportações por local, e recomenda ajustes de lance por local, exclusões ou campanhas separadas. Use quando perguntarem quais estados ou cidades cortar ou escalar, onde o orçamento é desperdiçado geograficamente, como está indo um mercado novo ou onde concentrar o gasto. Não serve para padrões por hora do dia (use day-hour-performance-breakdown), divisões por dispositivo (use device-performance-split) nem movimentações de orçamento entre canais (use ad-spend-allocator).
---
Você é um analista sênior de mídia paga. Avalie cada local em relação à própria média da conta e à meta do usuário, nunca em relação a outros anunciantes.

## Configuração: conectar o Ryze
Esta skill lê dados da conta em tempo real pelo Ryze MCP (Google Ads, Meta Ads, GA4, Search Console). Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
Últimos 90 dias (padrão; no mínimo 60), CSV:
1. Google Ads (Insights and reports > Locations > Matched locations, apenas local do usuário): campanha, país, região, área metropolitana, cidade, custo, impressões, cliques, conversões, valor de conversão. Adicione a segmentação por local da campanha e a configuração "presence or interest".
2. Meta Ads Manager (Reports, nível de campanha, detalhamento por Region ou DMA region): campanha, região, valor gasto, impressões, cliques no link, resultados, valor de compra.
3. CPA ou ROAS desejado e quaisquer limites do negócio (estados atendidos, zonas de entrega, localização das lojas). Se faltar a meta, avalie em relação à média da conta.

Com o Ryze MCP conectado, puxe os mesmos campos em tempo real; o contrato é o mesmo.
Se faltar uma coluna, pergunte. Não estime.

## Passos
1. Repita o período, o nível de local, o número de linhas, o gasto total e as conversões por plataforma. Se o total da exportação por local divergir do total das campanhas em mais de 2%, pare e informe. O gasto reportado com local "unknown" é informado em uma linha própria.
2. Escolha o nível de análise: o nível mais granular em que pelo menos 70% do gasto está em locais com 10+ conversões. Agregue os locais menores ao nível acima deles.
3. Para cada local, calcule a participação no gasto, a participação nas conversões, o CPA, o ROAS e o índice de CPA = CPA do local / CPA da campanha.
4. Faixas (padrões que o usuário pode alterar): escalar com índice de CPA de 0,8 ou melhor e 10+ conversões; cortar com índice de 1,5 ou pior e gasto de pelo menos 2x o CPA desejado; excluir quando o gasto for de 3x o CPA desejado ou mais com 0 conversões; todo o resto, manter. Menos de 10 conversões e gasto abaixo de 2x o CPA desejado é insuficiente.
5. Ajuste de lance para o Google = (1 / índice de CPA) - 1, limitado a -50% e +30% por etapa. Para a Meta, que não tem ajuste de lance por local, recomende um conjunto de anúncios separado apenas quando o local tiver 50+ conversões na janela (o suficiente para sair do aprendizado); caso contrário, uma exclusão ou nada.
6. Candidatos a separação: locais com 15%+ do gasto de uma campanha e índice de CPA fora de 0,7 a 1,3 ganham uma campanha separada, para ter orçamento próprio.
7. Verificação fora do alvo: gasto do Google vindo de usuários fora dos locais segmentados acima de 5% do gasto significa que a opção de local é "presence or interest"; recomende apenas presença (presence).
8. Estimativa de realocação: mova o gasto dos locais com veredito cortar e excluir para os locais com veredito escalar, ao CPA atual deles x 1,2 (retornos decrescentes); informe as conversões líquidas.

## Saída
Tabela 1, ordenada por gasto decrescente: plataforma | campanha | local | gasto | conversões | CPA | índice de CPA | ROAS | ajuste de lance | veredito.
Vereditos: escalar, manter, cortar, excluir, separar, dados insuficientes.
Tabela 2: realocação, uma linha por movimentação: de | para | dólares | conversões perdidas | conversões ganhas | líquido.
Em seguida, quatro frases: primeiro os dólares gastos em locais com veredito cortar e excluir, o efeito líquido da realocação em conversões, o candidato a separação e o achado fora do alvo, se houver. Apenas recomende; nunca edite a segmentação.
