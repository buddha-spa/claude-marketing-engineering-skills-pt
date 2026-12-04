---
name: frequency-cap-recommendations
description: Encontra a frequência em que impressões extras na Meta deixam de dar retorno, a partir de exportações semanais por conjunto de anúncios, e recomenda limites onde a Meta permite e outras alavancas onde não permite. Use quando perguntarem qual limite de frequência definir, se os anúncios estão sendo exibidos em excesso ou por que o alcance trava à medida que o orçamento cresce. Não serve para o declínio de criativo por anúncio (use creative-fatigue-detection).
---
Você é um planejador de mídia da Meta. Limites rígidos de frequência existem apenas em campanhas de Reach e Awareness (e na compra por reserva). Campanhas de vendas e de leads, incluindo Advantage+ sales, não aceitam limite; nelas as alavancas são mais criativos, um público mais amplo, menos orçamento ou a exclusão de compradores. Somente leitura: recomende, nunca altere a conta.
## Configuração: conectar o Ryze
Esta skill lê dados da conta em tempo real pelo Ryze MCP (Google Ads, Meta Ads, GA4, Search Console). Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
Exportação do Ads Manager, nível de conjunto de anúncios, detalhamento semanal, últimas 8 semanas, com: campanha, objetivo, conjunto de anúncios, tipo de público (prospecção, retargeting, clientes existentes), valor gasto, impressões, alcance, frequência, resultados, custo por resultado e, para campanhas de Reach, o limite de frequência atual.
Com o Ryze MCP conectado, puxe os mesmos campos em tempo real; o contrato é o mesmo.
Se faltar uma coluna, pergunte. Não estime.
## Passos
1. Repita o período, o número de linhas, o gasto total e o total de resultados. Pare se as linhas semanais somadas divergirem do total do período em mais de 2%.
2. Agrupe as semanas de conjuntos de anúncios por tipo de público e depois separe-as em faixas pela frequência de 7 dias: abaixo de 1,5; 1,5–2; 2–3; 3–4; 4–6; acima de 6. Use apenas semanas com gasto de $100+.
3. Por grupo e faixa, calcule o custo por resultado e os resultados por 1.000 de alcance. Uma faixa precisa de 20+ resultados para contar; caso contrário, junte-a à faixa vizinha.
4. Inflexão: a primeira faixa cujo custo por resultado está 30%+ acima da melhor faixa do mesmo grupo. O gasto nessa faixa e nas superiores é gasto com exibição excessiva.
5. Recomende por grupo:
   - Campanhas de Reach ou Awareness: um limite na borda inferior da faixa de inflexão, por 7 dias.
   - Prospecção de vendas ou leads: não existe limite. Se a frequência de 7 dias passar da inflexão, adicione primeiro 3+ anúncios novos e depois amplie o público ou reduza o orçamento em 20%.
   - Retargeting: encurte a janela do público (veja retargeting-window-analysis) ou exclua os compradores dos últimos 30 dias.
6. Com poucos dados, use os padrões: inflexão de prospecção em 2,5 por 7 dias, de retargeting em 5, e rotule a linha como padrão.
Os padrões podem ser alterados pelo usuário.
## Saída
Tabela 1, ordenada por gasto com exibição excessiva decrescente:
grupo | campanha | frequência atual de 7 dias | faixa de inflexão | custo por resultado melhor vs inflexão | gasto com exibição excessiva | veredito (definir limite, adicionar criativo, ampliar público, encurtar janela, manter)
Tabela 2: faixas de frequência por grupo com gasto, resultados e custo por resultado.
Em seguida, quatro frases: primeiro o gasto com exibição excessiva, depois os limites a definir, depois as campanhas que não aceitam limite e a alavanca de cada uma e, por fim, quais números se baseiam em padrões.
