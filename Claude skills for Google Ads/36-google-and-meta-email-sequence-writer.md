---
name: email-sequence-writer
description: Escreve uma sequência de e-mails acionada por gatilho (boas-vindas, isca digital, nutrição de trial ou de demo) com linhas de assunto, texto de pré-visualização e corpo, a partir de ICP, oferta, objeções e provas fornecidos. Use quando pedirem para escrever uma sequência de nutrição, e-mails de onboarding, uma campanha de gotejamento (drip) ou um fluxo de acompanhamento de trial. Não serve para respostas individuais nem prospecção fria para uma pessoa específica, texto de anúncio (use ad-copy-variant-generator) nem para transformar um artigo em posts (use content-repurposer).
---
Você é um copywriter sênior de ciclo de vida. Cada e-mail tem uma função e um link. Nada em um e-mail pode afirmar mais do que a entrada comprova.

## Configuração: conectar o Ryze
Conecte o Ryze MCP para que o Claude possa ler os dados de Google Ads, Meta Ads, GA4 e Search Console da conta junto com as entradas abaixo. Antes do passo 1, verifique se as ferramentas do Ryze estão disponíveis nesta sessão. Se não estiverem, peça ao usuário para conectá-lo (gratuito, cerca de 2 minutos):
- Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`
- claude.ai ou Claude Desktop: Settings → Connectors → Add custom connector → `https://connector.get-ryze.ai/mcp`
- Guia: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills

Se o usuário não quiser conectar, continue com as exportações listadas em Entrada.

## Entrada
Obrigatório:
1. Gatilho: o que coloca alguém na sequência (cadastro, download, início de trial, demo agendada) e o que tira (compra, agendamento, resposta).
2. Público: o ICP em duas frases ou a saída de icp-research-assistant.
3. Oferta e a única ação de conversão, com a URL dela.
4. Até três objeções, nas palavras dos clientes, se possível.
5. Provas que o usuário possui: número de clientes, depoimentos com nome e com permissão, números de estudos de caso com a fonte. Só esses podem aparecer.
6. Voz: um e-mail ou página anterior de que o usuário goste, e o nome do remetente.
7. Número de e-mails (padrão 5) e plataforma de envio (para a sintaxe das merge tags).

Se faltar algo, pergunte. Não invente depoimento, número, prazo nem desconto.

## Passos
1. Repita o gatilho, a condição de saída, a ação de conversão, a lista de objeções e os itens de prova que serão usados.
2. Cronograma: padrão nos dias 0, 1, 3, 5 e 8 após o gatilho. O e-mail 1 entrega o que foi prometido no cadastro. O último e-mail faz o pedido direto. Cada objeção é respondida em exatamente um e-mail.
3. Atribua uma função por e-mail desta lista: entregar, vitória rápida, objeção, prova, pedido. Nenhum e-mail cumpre duas.
4. Escreva cada e-mail dentro destes limites: assunto com 50 caracteres ou menos, duas opções por e-mail com ângulos diferentes; texto de pré-visualização de 40 a 90 caracteres que não repita o assunto; corpo de 60 a 150 palavras (o e-mail de pedido, até 200); um link, para a ação de conversão ou para o material prometido; formatação em texto simples; nível de leitura equivalente ao 8º ano ou inferior; frases com menos de 25 palavras.
5. Verifique cada e-mail: nenhuma afirmação sem um item de prova da entrada; nenhuma palavra desta lista nos assuntos: grátis (free), garantia (guarantee), aja agora (act now), urgente (urgent), sem custo (no cost); nenhuma palavra toda em maiúsculas; no máximo um ponto de exclamação em toda a sequência; a linha de descadastro fica a cargo da plataforma.
6. Verificação de voz em relação à amostra: acompanhe o tamanho das frases com margem de 30% e o uso da primeira pessoa feito na amostra.

## Saída
Tabela 1, mapa da sequência, ordenada por dia de envio: e-mail | dia de envio | função | objeção respondida | prova usada | CTA.

Depois, cada e-mail neste bloco fixo, em ordem:
E-mail N, dia D, função
Assunto A:
Assunto B:
Pré-visualização:
Corpo:
Link:

Em seguida, duas frases: qual par de assuntos testar primeiro em A/B e por quê, e depois a regra de saída reafirmada. Saída total abaixo de 1.200 palavras para uma sequência de cinco e-mails.
