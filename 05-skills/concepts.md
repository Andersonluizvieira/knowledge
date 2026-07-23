Recebido. Tenho todo o conteúdo do 05-skills. Vou gerar os arquivos um por vez.

---

05-skills/concepts.md

# concepts.md — Introduction to Agent Skills

## 1. O que são Skills

Skills são pastas de instruções e recursos que Claude Code descobre e usa para executar tarefas com mais precisão. Cada skill vive em um arquivo SKILL.md com nome e descrição no frontmatter.

A descrição é o mecanismo de matching — quando você faz uma solicitação, Claude compara sua mensagem contra as descrições de todas as skills disponíveis e ativa as que correspondem semanticamente.

Skills carregam sob demanda. Claude carrega apenas nome e descrição no startup. O conteúdo completo só é carregado quando a skill é ativada para uma tarefa específica.

---

## 2. Onde Skills vivem

| Localização | Caminho | Escopo |
|---|---|---|
| Personal | ~/.claude/skills | Segue você em todos os projetos |
| Project | .claude/skills | Compartilhado com o time via Git |
| Enterprise | Managed settings | Organização inteira — maior prioridade |
| Plugins | Instalados via marketplace | Distribuição ampla |

No Windows, skills pessoais ficam em C:/Users/<seu-usuario>/.claude/skills.

Project skills são versionadas no repositório — qualquer pessoa que clonar o repo as recebe automaticamente.

---

## 3. Estrutura de uma Skill

Uma skill é uma pasta contendo um arquivo SKILL.md:

```
.claude/skills/
└── pr-review/
    ├── SKILL.md
    ├── references/
    │   └── checklist.md
    ├── scripts/
    │   └── check.sh
    └── assets/
        └── template.md
```

O nome da pasta deve corresponder ao nome da skill no frontmatter.

### Frontmatter obrigatório e opcional

| Campo | Obrigatório | Descrição |
|---|---|---|
| name | ✅ | Identificador da skill. Lowercase, números e hífens. Máximo 64 caracteres |
| description | ✅ | Critério de matching. Máximo 1.024 caracteres |
| allowed-tools | ❌ | Restringe quais ferramentas Claude pode usar quando a skill está ativa |
| model | ❌ | Especifica qual modelo Claude usar para a skill |

### Exemplo de SKILL.md

---
name: pr-review
description: Reviews pull requests for code quality. Use when reviewing PRs or checking code changes.
allowed-tools: Read, Grep, Glob, Bash
model: sonnet
---

When reviewing a PR:
1. Read the diff carefully
2. Check for security issues
3. Verify test coverage
4. Comment on code style

---

## 4. Como o matching funciona

Quando Claude Code inicia, escaneia os quatro locais de skills mas carrega apenas nome e descrição — não o conteúdo completo.

Quando você envia uma solicitação, Claude compara semanticamente sua mensagem contra as descrições disponíveis. Matching semântico significa que sobreposição de intenção é suficiente — não é necessário usar as palavras exatas da descrição.

Quando uma skill corresponde, Claude pede confirmação antes de carregar o conteúdo completo no contexto. Após confirmação, Claude lê o SKILL.md completo e segue suas instruções.

---

## 5. Hierarquia de prioridade

Quando duas skills têm o mesmo nome, a hierarquia define qual vence:

| Prioridade | Nível |
|---|---|
| 1 (maior) | Enterprise — managed settings |
| 2 | Personal — ~/.claude/skills |
| 3 | Project — .claude/skills no repositório |
| 4 (menor) | Plugins |

Enterprise skills sobrescrevem todas as outras com o mesmo nome. Isso permite que organizações enforcem padrões enquanto ainda permitem customização individual.

Para evitar conflitos: use nomes descritivos e específicos. "frontend-review" em vez de "review."

---

## 6. Progressive Disclosure

Skills compartilham a janela de contexto com a conversa. Colocar tudo em um único arquivo longo consome contexto desnecessariamente.

Progressive disclosure resolve isso: mantenha SKILL.md com instruções essenciais e coloque material detalhado em arquivos separados que Claude lê apenas quando necessário.

Regra prática: manter SKILL.md abaixo de 500 linhas. Se exceder, considere dividir em arquivos de referência.

### Scripts — execução sem consumo de contexto

Scripts na pasta da skill executam sem carregar seu conteúdo no contexto. Apenas o output consome tokens.

A instrução no SKILL.md deve dizer a Claude para executar o script — não para lê-lo.

---

## 7. allowed-tools — restrição de ferramentas

allowed-tools restringe quais ferramentas Claude pode usar quando a skill está ativa — sem pedir permissão para as ferramentas listadas.

Útil para:
- Workflows read-only — skill que só pode ler, não modificar
- Workflows sensíveis à segurança — limitar o escopo de ação
- Tarefas onde guardrails são necessários

Se omitido, a skill não restringe nada — Claude usa seu modelo de permissão normal.

---

## 8. Skills vs. outras features do Claude Code

| Feature | Como ativa | Melhor para |
|---|---|---|
| Skills | Automático — matching semântico da solicitação | Expertise específica de tarefa que carrega sob demanda |
| CLAUDE.md | Sempre — carrega em toda conversa | Padrões de projeto que sempre se aplicam |
| Subagents | Delegação explícita | Trabalho isolado em contexto separado |
| Hooks | Eventos — file save, tool calls | Operações automáticas disparadas por eventos |
| MCP servers | Ferramentas externas | Integrações e dados externos |

### Skills vs. CLAUDE.md

CLAUDE.md carrega em toda conversa — sempre presente no contexto. Skills carregam sob demanda — só quando a tarefa é relevante.

Use CLAUDE.md para: padrões de projeto que sempre se aplicam, restrições como "nunca modifique o schema do banco", preferências de framework.

Use Skills para: expertise específica de tarefa, conhecimento relevante apenas às vezes, procedimentos detalhados que poluiriam toda conversa.

### Skills vs. Subagents

Skills adicionam conhecimento à conversa atual. Subagents rodam em contexto separado e isolado — recebem uma tarefa, trabalham independentemente, retornam resultados.

### Skills vs. Hooks

Hooks disparam em eventos. Skills ativam baseadas no que você está pedindo.

---

## 9. Skills e Subagents

Subagents não herdam skills automaticamente. Quando você delega uma tarefa a um subagent, ele começa com contexto limpo.

| Tipo de agente | Acesso a skills |
|---|---|
| Built-in agents (Explorer, Plan, Verify) | ❌ Não podem acessar skills |
| Custom subagents em .claude/agents | ✅ Podem usar skills quando listadas explicitamente |

Para um custom subagent usar skills, elas devem ser listadas no frontmatter do arquivo do agente:

---
name: frontend-reviewer
description: Reviews frontend code for accessibility and performance
tools: Bash, Glob, Grep, Read
model: sonnet
skills: accessibility-audit, performance-check
---

Em subagents, skills são carregadas no startup — não sob demanda como na conversa principal.

---

## 10. Distribuição de Skills

### Via repositório Git

Colocar skills em .claude/skills e commitar. Qualquer pessoa que clonar o repo as recebe automaticamente. Updates chegam no próximo pull.

Melhor para: padrões do time, workflows específicos do projeto, skills que referenciam a estrutura do codebase.

### Via Plugins

Criar um diretório skills no projeto do plugin com a mesma estrutura de .claude. Distribuir via marketplace.

Melhor para: skills não muito específicas de projeto que podem ser úteis para a comunidade.

### Via Enterprise Managed Settings

Administradores deployam skills para toda a organização via managed settings. Enterprise skills têm a maior prioridade.

Suporta strictKnownMarketplaces para controlar de onde plugins podem ser instalados.

Melhor para: padrões obrigatórios, requisitos de segurança, workflows de compliance, práticas que devem ser consistentes em toda a organização.

---

## 11. Troubleshooting

### Categorias de problemas

| Problema | Causa mais comum | Solução |
|---|---|---|
| Skill não dispara | Descrição não corresponde à forma como você faz solicitações | Adicionar trigger phrases que você realmente usa |
| Skill não carrega | SKILL.md não está dentro de um diretório nomeado, ou nome do arquivo errado | Verificar estrutura e nome exato do arquivo |
| Skill errada é usada | Descrições muito similares entre skills | Tornar descrições mais distintas |
| Conflito de prioridade | Enterprise ou personal skill com mesmo nome | Renomear para algo mais específico |
| Skills de plugin não aparecem | Cache desatualizado | Limpar cache, reiniciar, reinstalar |
| Erros de runtime | Dependências faltando, permissões, separadores de path | Verificar chmod +x, usar forward slashes |

### Ferramentas de diagnóstico

Skills validator: captura problemas estruturais antes de debugar outras coisas.

claude --debug: exibe erros de loading. Procure mensagens mencionando o nome da sua skill.

### Regras estruturais críticas

- SKILL.md deve estar dentro de um diretório nomeado — não na raiz de skills
- O nome do arquivo deve ser exatamente SKILL.md — "SKILL" em maiúsculas, "md" em minúsculas
- Reiniciar Claude Code após qualquer mudança em skills