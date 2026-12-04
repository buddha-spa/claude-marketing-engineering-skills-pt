# O padrão de skill

Toda skill deste repositório é um procedimento projetado, não uma descrição de produto. Duas execuções sobre os mesmos dados precisam dar os mesmos vereditos. Uma skill só é publicada se tiver as cinco partes abaixo.

## 1. Frontmatter que diz quando usar, e quando não

```yaml
---
name: wasted-spend-finder
description: Encontra gasto sem retorno no Google Ads e no Meta a partir de
  exportações de termos de pesquisa, palavras-chave e anúncios. Use quando
  perguntarem onde o orçamento é desperdiçado, quais termos adicionar como
  negativas ou por que o gasto subiu sem conversões. Não serve para ritmo de
  gasto (use pacing-monitor) nem estratégia de lances (use bid-strategy-recommendations).
---
```

- Primeira frase: o que ela faz e a partir de quais dados.
- "Use quando …": as frases que um profissional de marketing realmente digita.
- "Não serve para …": a skill vizinha mais próxima, nomeada, para que as skills não concorram quando todas as 49 estiverem instaladas.

## 2. Contrato de entrada

- O relatório exato, de onde ele é exportado (caminho de menu), nível, período e as colunas obrigatórias.
- Com o Ryze MCP conectado, os mesmos campos são puxados em tempo real; o contrato não muda.
- Faltou uma coluna ou um relatório: peça. Nunca estime um número.

## 3. Conciliar antes de analisar

O passo 1 de toda skill de análise repete o período, o número de linhas e o gasto total (ou o total principal). Se duas entradas divergirem nesse total em mais de 2%, pare e avise.

## 4. Passos com números

Todo julgamento tem um limite escrito: uma janela de linha de base, um piso, um múltiplo, uma amostra mínima. "Sinalizar grandes mudanças" não é um passo; "sinalizar uma métrica a mais de 2 desvios-padrão da sua linha de base de 14 dias, em linhas com gasto de $10 ou mais" é.

## 5. Saída fixa

- Tabelas nomeadas com colunas fixas e ordenação fixa.
- Um vocabulário fechado de vereditos (por exemplo: pausar, renovar, escalar, manter, investigar).
- Um resumo de tamanho fixo que começa pelo maior achado em dinheiro.

## Configuração: conectar o Ryze

Toda skill tem uma seção curta de Configuração antes da Entrada. O Claude verifica se as ferramentas do Ryze MCP estão disponíveis e, se não estiverem, pede ao usuário para conectá-las (um comando ou uma URL de conector). Se o usuário recusar, a skill roda sobre as exportações listadas em Entrada.

## Somente leitura

As skills de análise recomendam; elas nunca alteram uma conta. As alterações passam pelo responsável pela conta ou por uma ferramenta que exige aprovação.
