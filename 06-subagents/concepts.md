Recebido. Tenho todo o conteúdo do 06-subagents. Vou gerar os arquivos um por vez.

---

06-subagents/concepts.md

# concepts.md — Introduction to Subagents

## 1. O que são Subagents

Subagents são assistentes especializados para os quais Claude Code pode delegar tarefas. Cada subagent roda em sua própria janela de contexto isolada, executa o trabalho atribuído e retorna apenas um resumo ao thread principal.

Todo o trabalho intermediário — leituras de arquivo, buscas, tool calls — fica isolado no contexto do subagent e é descartado quando ele termina. O thread principal recebe apenas o resultado final.

---

## 2. Por que Subagents importam

A janela de contexto do thread principal é finita. Cada tool call, leitura de arquivo e resultado de busca ocupa espaço. Quando o contexto enche, Claude começa a perder o fio de partes anteriores da conversa.

Subagents resolvem isso ao isolar o trabalho exploratório em contextos separados.

| Sem subagent | Com subagent |
|---|---|
| 15 leituras de arquivo no contexto principal | Apenas pergunta + resumo no contexto principal |
| Buscas e tool calls acumulam no thread | Trabalho intermediário descartado após conclusão |
| Contexto enche mais rápido | Contexto principal permanece limpo |

O tradeoff: você perde visibilidade sobre como o subagent chegou às suas conclusões.

---

## 3. Como Subagents funcionam

Quando o thread principal delega uma tarefa, o subagent recebe dois inputs:

1. **System prompt** — definido no arquivo de configuração do subagent
2. **Task description** — escrita pelo agente principal com base no que você pediu

O subagent trabalha de forma independente. Quando termina, apenas o resumo volta ao thread principal. A conversa completa do subagent é descartada.

---

## 4. Subagents built-in

Claude Code inclui subagents prontos para uso:

| Subagent | Função |
|---|---|
| General purpose | Tarefas multi-step que requerem exploração e ação |
| Explore | Busca rápida e navegação em codebases |
| Plan | Pesquisa e análise do codebase antes de apresentar um plano (usado no Plan Mode) |

---

## 5. Custom Subagents

Subagents customizados são definidos como arquivos markdown com frontmatter YAML em .claude/agents/.

### Campos do frontmatter

| Campo | Obrigatório | Descrição |
|---|---|---|
| name | ✅ | Identificador único. Usado para referenciar o subagent |
| description | ✅ | Controla quando Claude usa o subagent e molda o input prompt. Deve ser uma única linha |
| tools | ✅ | Lista de ferramentas que o subagent pode acessar |
| model | ✅ | Modelo Claude a usar: sonnet, opus, haiku ou inherit |
| color | ❌ | Cor de identificação na UI |

### Exemplo de arquivo de configuração

---
name: code-quality-reviewer
description: Use this agent when you need to review recently written or modified code for quality, security, and best practice compliance.
tools: Bash, Glob, Grep, Read, WebFetch, WebSearch
model: sonnet
color: purple
---

You are an expert code reviewer specializing in quality assurance, security best practices, and adherence to project standards.

### Escopo de criação

| Escopo | Localização | Disponibilidade |
|---|---|---|
| Project-level | .claude/agents/ no repositório | Apenas no projeto atual |
| User-level | ~/.claude/agents/ | Todos os projetos na máquina |

---

## 6. Como a descrição é usada

A descrição do subagent tem dois papéis distintos:

**Papel 1 — Trigger:** os nomes e descrições de todos os subagents disponíveis são incluídos no system prompt do agente principal. É assim que o agente principal decide qual subagent lançar e quando.

**Papel 2 — Moldar o input:** quando o agente principal lança um subagent, ele escreve um input prompt para iniciar a tarefa usando a descrição como guia. A descrição não controla apenas quando o subagent roda — ela molda o que o subagent recebe como instrução.

Exemplo prático: adicionar "You must tell the agent precisely which files you want it to review" à descrição faz com que o agente principal escreva um input prompt muito mais específico, listando os arquivos reais a revisar.

---

## 7. Output format — o padrão mais importante

Definir um output format no system prompt do subagent é a melhoria mais impactante que você pode fazer.

Dois benefícios:

1. **Pontos naturais de parada** — o subagent sabe que terminou quando preencheu cada seção do formato
2. **Previne runs muito longos** — sem formato definido, subagents tendem a continuar pesquisando indefinidamente

Exemplo de output format para code review:

Provide your review in a structured format:

1. Summary: Brief overview of what you reviewed and overall assessment
2. Critical Issues: Security vulnerabilities, data integrity risks, or logic errors
3. Major Issues: Quality problems, architecture misalignment, or performance concerns
4. Minor Issues: Style inconsistencies, documentation gaps, or minor optimizations
5. Recommendations: Suggestions for improvement or best practices
6. Approval Status: Whether the code is ready to merge or requires changes
7. Obstacles Encountered: Setup issues, workarounds, commands with special flags, dependencies that caused problems

---

## 8. Limitação de ferramentas

Dar a cada subagent apenas as ferramentas que ele realmente precisa previne efeitos colaterais não intencionais e torna o papel de cada subagent mais claro.

| Tipo de subagent | Ferramentas recomendadas |
|---|---|
| Research / read-only | Glob, Grep, Read |
| Code reviewer | Bash (para git diff), Glob, Grep, Read |
| Styling / modificação de código | Edit, Write, além das ferramentas de leitura |

---

## 9. Quando usar Subagents

A regra de decisão central: **o trabalho intermediário importa para o thread principal?**

| Resposta | Decisão |
|---|---|
| Não — você só precisa do resultado final | Delegar para subagent |
| Sim — você precisa ver e reagir ao que está acontecendo | Manter no thread principal |

### Casos de uso ideais

**Research e exploração**
O thread principal precisa de uma resposta, não de um replay de todos os arquivos lidos. O subagent faz a exploração em seu próprio contexto e retorna apenas o que importa.

**Code reviews**
Claude revisa código mais efetivamente quando o código é apresentado como sendo de outra pessoa. Um subagent revisor vê as mudanças em contexto separado — sem o histórico de como o código foi escrito — e aplica critérios de review especializados com olhar mais imparcial.

**Tarefas com system prompt customizado**
O system prompt padrão do Claude Code é otimizado para código conciso. Para tarefas como copywriting ou styling, um system prompt customizado no subagent produz resultados genuinamente melhores.

---

## 10. Quando NÃO usar Subagents

### Anti-padrão 1 — Expert claims

Subagents que afirmam expertise ("você é um especialista em Python") não adicionam valor. Claude já tem esse conhecimento. Não há nada que um subagent "especialista" possa fazer que o thread principal não possa.

### Anti-padrão 2 — Sequential pipelines

Pipelines sequenciais de subagents falham quando cada etapa depende das descobertas da etapa anterior. Informação se perde nas transferências entre agentes. Pipelines funcionam apenas quando as tarefas são genuinamente independentes.

Exemplo problemático: subagent 1 reproduz um bug → subagent 2 debugga → subagent 3 corrige. Bug fixing quase sempre requer que cada etapa reaja ao que a anterior descobriu — informação que se perde nas transferências.

### Anti-padrão 3 — Test runners

Subagents que rodam testes escondem informação que você precisa. Quando testes falham, você quer o output completo para diagnosticar. Um subagent que retorna "tests failed" força você a criar scripts adicionais de debug para obter detalhes que teriam sido visíveis no output direto.