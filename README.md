# Marketing Engineering Skills: 49 skills do Claude que rodam sempre do mesmo jeito

[![Claude Skills for Marketers](https://raw.githubusercontent.com/Ryze-AI-Adgent/marketing-engineering-skills/main/ghf-toplight.png)](https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills)

Pule a configuração: use o Ryze MCP hospedado (sem developer token, sem projeto no Google Cloud, gravações só com aprovação).

**[Conecte o Ryze em um clique →](https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills)**

Marketing engineering é tratar o trabalho de anúncios e SEO como código: uma entrada definida, uma verificação de que os dados fecham, limites escritos e uma saída fixa. Estas 49 skills do Claude (para Claude Code, Claude Desktop e claude.ai) cobrem Google Ads, Meta Ads, TikTok Ads, Microsoft Advertising, LinkedIn Ads, Reddit Ads, SEO e visibilidade em IA. Rode a mesma skill duas vezes sobre a mesma exportação e você recebe os mesmos vereditos. Criado pela Ryze AI.

## Como cada skill é construída

Cada SKILL.md segue [o padrão de skill](SKILL-STANDARD.md):

1. **Quando usar e quando não.** A descrição diz para quais pedidos ela serve e nomeia a skill vizinha para a qual ela não serve, para que 49 skills instaladas não concorram entre si.
2. **Contrato de entrada.** A exportação exata (caminho de menu, nível, período, colunas). Se faltar uma coluna, o Claude pergunta; ele nunca estima.
3. **Conciliar primeiro.** O passo 1 repete o período, o número de linhas e os totais, e para se duas entradas divergirem em mais de 2%.
4. **Limites escritos.** Linhas de base, pisos de gasto, múltiplos e amostras mínimas ficam no arquivo, não na cabeça do Claude. Mude um número e todas as execuções futuras mudam junto.
5. **Saída fixa.** Tabelas nomeadas com colunas fixas, um conjunto fechado de vereditos e um resumo de tamanho fixo que começa pelo maior achado em dinheiro.

Todas as skills de análise são somente leitura: elas recomendam, nunca alteram uma conta.

## Instale em 30 segundos

**1. Conecte o Ryze MCP** (gratuito, dá ao Claude os seus dados em tempo real de Google Ads / Meta Ads / GA4 / Search Console):

```
claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp
```

No claude.ai ou no Claude Desktop: Settings → Connectors → Add custom connector → cole `https://connector.get-ryze.ai/mcp`. Funciona também no Cursor e no ChatGPT. [Guia de configuração em 2 minutos →](https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills)

Toda skill verifica se o Ryze MCP está disponível antes de começar e pede para você conectá-lo se ele não estiver. As skills leem os mesmos campos do MCP ou de uma exportação colada; o contrato de entrada é idêntico.

**2. Instale as skills** como plugin do Claude Code (o conector já vem incluído):

```
claude plugin marketplace add Ryze-AI-Adgent/marketing-engineering-skills
claude plugin install marketing-engineering-skills@ryze
```

Ou copie à mão:

```bash
git clone https://github.com/Ryze-AI-Adgent/marketing-engineering-skills && cp -r marketing-engineering-skills/skills/* ~/.claude/skills/
```

Ou baixe tudo: [all-marketing-skills.zip](https://github.com/Ryze-AI-Adgent/marketing-engineering-skills/blob/main/all-marketing-skills.zip)

Páginas de produto: [Google Ads MCP](https://www.get-ryze.ai/google-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills) · [Meta Ads MCP](https://www.get-ryze.ai/meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills)

**3. Pergunte:** "audite meu Google Ads em busca de gasto desperdiçado", "por que meu CPA no Meta subiu esta semana", "quais mecanismos de IA citam o meu site".

**[📖 Guia completo: skills de marketing do Claude, organizadas por tarefa →](https://get-ryze.ai/blog/claude-marketing-skills-complete-guide?utm_source=github&utm_content=marketing-engineering-skills)**

---

## As 49 skills

| Área | Skills |
|------|--------|
| Rede de pesquisa do Google | google-ads-audit, search-term-mining, wasted-spend-finder, quality-score-breakdown, keyword-cannibalization-check, ad-extension-audit, bid-strategy-recommendations, account-structure-review |
| Meta | meta-ads-audit, creative-fatigue-detection, audience-overlap-analysis, frequency-cap-recommendations, retargeting-window-analysis, competitor-creative-analysis |
| Outras plataformas de anúncios | tiktok-ads-audit, microsoft-ads-search-audit, linkedin-ads-audit, reddit-ads-audit |
| Diagnóstico e relatórios | cpa-diagnostics, anomaly-detection, pacing-monitor, day-hour-performance-breakdown, geo-performance-analysis, device-performance-split, weekly-account-summary, client-report-narratives |
| Orçamento e mensuração | budget-scenario-planner, roas-forecasting, channel-mix-optimizer, ad-spend-allocator, attribution-model-comparison, conversion-path-analysis, performance-benchmarking, utm-tracking-generator, campaign-naming-convention-builder |
| Criativos, testes e páginas | ad-copy-variant-generator, ab-test-analyzer, landing-page-audit, competitor-teardown, icp-research-assistant, email-sequence-writer, content-repurposer |
| SEO | e2e-seo-assistant, programmatic-seo-builder, programmatic-seo-playbook |
| Visibilidade em IA | ai-visibility-audit, citation-source-gap-finder, content-aeo-optimizer, brand-answer-monitoring |

## O que mudou na v2

- O repositório foi movido para [Ryze-AI-Adgent/marketing-engineering-skills](https://github.com/Ryze-AI-Adgent/marketing-engineering-skills). Links e URLs de clone antigos redirecionam para cá.
- Todas as skills foram reescritas segundo o padrão acima: contrato de entrada, passo de conciliação, limites escritos, saída fixa.
- Novas: tiktok-ads-audit e microsoft-ads-search-audit.
- Duplicadas mescladas: landing-page-audit-39 em landing-page-audit, ab-test-setup-and-analysis em ab-test-analyzer.
- Prática atual das plataformas: sem Aggregated Event Measurement para conversões web no Meta, só os modelos de atribuição que o GA4 ainda oferece, fadiga avaliada por anúncio sob a entrega Advantage+, sem reestruturações em SKAG, sem benchmarks genéricos de setor como veredito.
- Toda skill começa com um passo curto de Configuração: ela verifica se o Ryze MCP está disponível e pede para você conectá-lo antes de rodar.

---

## Perguntas frequentes

**O que é marketing engineering?** Executar o trabalho de marketing como procedimentos definidos: entradas fixas, verificações de que os dados se conciliam, regras explícitas e uma saída fixa, para que o resultado não dependa de quem (ou de qual execução do modelo) fez o trabalho.

**Como instalo as skills no Claude Code?** `claude plugin marketplace add Ryze-AI-Adgent/marketing-engineering-skills` e depois `claude plugin install marketing-engineering-skills@ryze`. Ou copie as pastas de `skills/` para `~/.claude/skills/`.

**As skills precisam do Ryze MCP?** Não. Elas também rodam sobre exportações coladas. Com o conector gratuito (`claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`), o próprio Claude lê os seus dados em tempo real de Google Ads, Meta Ads, GA4 e Search Console.

**Funcionam no Cursor, no ChatGPT ou no Claude Desktop?** Sim. As skills são Markdown puro e a URL do conector é a mesma em todos os clientes.

**Posso mudar um limite?** Sim, edite o número no SKILL.md. Essa é a ideia: a regra está no arquivo, versionada no git.

**São gratuitas?** Sim, todas as 49, com licença MIT e sem cadastro.

---

## Requisitos

- Claude Pro, Max, Team ou Enterprise em [claude.ai](https://claude.ai), ou Claude Code / Cursor
- O [conector Ryze MCP](https://connector.get-ryze.ai/mcp) gratuito para dados da conta em tempo real (as skills também rodam sobre exportações coladas)

---

## Suporte

Estas skills são **100% gratuitas**.

Precisa de ajuda? Fale com a gente em **hello@get-ryze.ai**

---

Criado pela [Ryze AI](https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills): IA que gerencia os seus anúncios pagos
