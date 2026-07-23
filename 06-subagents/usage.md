# usage.md — Introduction to Subagents

## 1. Usando Subagents built-in

Subagents built-in estão disponíveis imediatamente sem configuração.

Para usar o Explore subagent:

Where is JWT validation handled in this codebase?

Claude decide automaticamente quando lançar o Explore subagent com base na natureza da solicitação.

Para referenciar um subagent explicitamente:

@agent explore where is JWT validation handled?

---

## 2. Criando um Custom Subagent

### Via comando interativo

Dentro de uma sessão Claude Code:

/agents

Selecione Create new agent e siga o assistente:

1. Escolha o escopo — Project-level ou User-level
2. Descreva o que o subagent deve fazer — Claude gera nome, descrição e system prompt
3. Customize as ferramentas disponíveis
4. Escolha o modelo — haiku, sonnet, opus ou inherit
5. Escolha uma cor para identificação na UI

### Manualmente

Crie o arquivo de configuração diretamente:

Project-level:
mkdir -p .claude/agents
touch .claude/agents/code-reviewer.md

User-level:
mkdir -p ~/.claude/agents
touch ~/.claude/agents/code-reviewer.md

Conteúdo do arquivo:

---
name: code-quality-reviewer
description: Use this agent when you need to review recently written or modified code for quality, security, and best practice compliance. Proactively suggest running this agent after major code changes.
tools: Bash, Glob, Grep, Read
model: sonnet
color: purple
---

You are a code reviewer specializing in quality assurance and security best practices.

When reviewing code:
1. Run `git diff HEAD~1` to see recent changes
2. Read the modified files
3. Analyze for quality, security, and best practices

Provide your review in this format:

1. Summary: Brief overview and overall assessment
2. Critical Issues: Security vulnerabilities or logic errors that must be fixed
3. Major Issues: Quality problems or significant performance concerns
4. Minor Issues: Style inconsistencies or minor optimizations
5. Approval Status: Ready to merge or requires changes
6. Obstacles Encountered: Setup issues, workarounds, commands with special flags

---

## 3. Configurando ferramentas por tipo de subagent

Edite o campo tools no frontmatter conforme o papel do subagent:

Research e exploração — apenas leitura:
tools: Glob, Grep, Read

Code reviewer — leitura mais git:
tools: Bash, Glob, Grep, Read

Subagent que modifica código:
tools: Bash, Edit, Glob, Grep, Read, Write

MCP tools — quando o subagent precisa de integrações externas:
tools: Bash, Glob, Grep, Read, mcp__nome-do-servidor__nome-da-tool

---

## 4. Escrevendo descrições eficazes

A descrição controla dois comportamentos:

1. Quando Claude lança o subagent automaticamente
2. O que Claude escreve como input prompt para o subagent

Para ativação automática, adicione proactively:

description: Proactively suggest running this agent after major code changes or when the user asks for a code review.

Para moldar o input prompt, inclua instruções sobre o que o agente principal deve especificar:

description: Use this agent to review code changes. You must tell the agent precisely which files you want it to review and what aspects to focus on.

Para incluir exemplos de quando usar:

description: Use this agent when you need to review code. Example: after implementing a new feature, before merging a PR, or when asked 'can you review my changes?'

---

## 5. Escrevendo system prompts eficazes

O corpo do arquivo markdown (abaixo do frontmatter) é o system prompt do subagent.

### Estrutura recomendada

---
[frontmatter]
---

[Papel e especialização do subagent]

[O que o subagent deve fazer — passos específicos]

[Output format obrigatório]

### Output format — o elemento mais importante

Sempre defina um output format estruturado. Sem ele, subagents tendem a rodar mais tempo do que necessário e retornam informação difícil de usar.

Exemplo para research subagent:

Provide your findings in this format:

1. Answer: Direct answer to the question asked
2. Location: File path and line number where the answer was found
3. Context: Brief explanation of how it works
4. Related: Other relevant files or functions worth knowing about
5. Obstacles Encountered: Files that were inaccessible, searches that returned no results, or any workarounds needed

### Incluindo obstacle reporting

Sempre adicione uma seção de obstacles ao output format:

7. Obstacles Encountered: Report any obstacles encountered during the task.
   Include: setup issues, workarounds discovered, commands that needed special
   flags, dependencies or imports that caused problems.

---

## 6. Testando o subagent

Após criar ou modificar um subagent, teste com uma solicitação que deveria ativá-lo:

Can you review the changes I just made?

Se o subagent não for ativado quando esperado, verifique a descrição e adicione exemplos mais específicos de trigger.

Para invocar explicitamente durante o teste:

@agent code-quality-reviewer review the changes in the last commit

---

## 7. Padrões de uso eficaz

### Research — isolar exploração

Ao invés de:
Read through the codebase and find where authentication is handled, then implement the new OAuth flow.

Use:
[Deixe o Explore subagent encontrar onde autenticação é tratada, receba o resumo, então implemente no thread principal]

### Code review — contexto limpo

Após implementar uma feature:

Review the changes I made in this session for quality and security issues.

O subagent revisor verá o código sem o histórico de como foi construído — perspectiva mais imparcial.

### Copywriting — system prompt customizado

Crie um subagent com system prompt focado em tom, audiência e estilo:

---
name: marketing-writer
description: Use this agent for marketing copy, landing pages, email campaigns, or any content that needs persuasive, audience-focused writing.
tools: Read, Glob
model: sonnet
color: green
---

You are a marketing copywriter. Your writing is clear, engaging, and focused on the reader's needs.
Avoid technical jargon. Use active voice. Write for conversion.

When given a task, produce copy that matches the brand voice and audience described.

---

### Styling — precarregar design system

---
name: css-stylist
description: Use this agent when writing or modifying CSS, styling components, or applying design system tokens.
tools: Read, Edit, Write, Glob
model: sonnet
color: blue
---

Start every task by reading the design system files:
- src/styles/tokens.css
- src/styles/variables.css
- src/components/README.md

Apply the project's color variables, spacing conventions, and component patterns consistently.

---

## 8. Decisão — usar subagent ou não

Antes de delegar, responda:

O trabalho intermediário importa para o meu thread principal?

Sim → manter no thread principal
Não → delegar para subagent

Checklist rápido:

Use subagent quando:
- Você precisa do resultado, não do processo
- A exploração vai acumular muito contexto desnecessário
- A tarefa se beneficia de um system prompt customizado
- Você quer uma perspectiva sem o histórico da sessão atual

Não use subagent quando:
- Cada etapa depende do que a anterior descobriu
- Você precisa do output completo para diagnosticar (ex: testes)
- A "especialização" não adiciona capacidade real além do que Claude já tem
- A tarefa é simples o suficiente para o thread principal

---

## 9. Setup.md — Configuração inicial para Subagents

### Estrutura de diretórios

Project-level subagents:
mkdir -p .claude/agents

User-level subagents:
mkdir -p ~/.claude/agents

### Verificando subagents disponíveis

Dentro de uma sessão Claude Code:

/agents

Lista todos os subagents disponíveis — built-in e custom.

### Adicionando ao Git

Para compartilhar subagents com o time:

git add .claude/agents/
git commit -m "Add team subagents"

### Boas práticas de organização

Um arquivo por subagent. Nome do arquivo deve corresponder ao campo name no frontmatter.

Exemplos de nomes descritivos:
- code-quality-reviewer.md
- frontend-accessibility-checker.md
- api-documentation-generator.md
- database-migration-validator.md