`02-claude-code-101/usage.md`

```md
# usage.md — Claude Code 101

## 1. Instalação e Setup

### Terminal

**macOS / Linux / WSL:**
```bash
curl -fsSL https://claude.ai/install.sh | sh
```

**Windows (PowerShell):**
```powershell
Invoke-RestMethod https://claude.ai/install.ps1 | Invoke-Expression
```

**Windows (CMD):**
```cmd
curl -fsSL https://claude.ai/install.bat -o install.bat && install.bat
```

> Homebrew e winget estão disponíveis mas não suportam auto-update.

Após instalação, navegue até o diretório do projeto e execute:
```bash
claude
```

Claude Code terá acesso ao diretório atual e todos os seus subdiretórios.

---

### Qual ambiente usar

| Ambiente | Quando usar |
|---|---|
| Terminal | Funcionalidades mais recentes — features chegam aqui primeiro |
| VS Code / JetBrains | Preferência por integração com o editor |
| Desktop | Claude rodando em background enquanto você faz outras tarefas |
| Web | Trabalho remoto em repositórios GitHub |

---

## 2. Modos de Operação

Alterne entre modos com `Shift + Tab`.

| Modo | Comportamento | Quando usar |
|---|---|---|
| **Default** | Pede permissão para cada edição e comando | Tarefas críticas ou território desconhecido |
| **Auto-accept** | Edições automáticas. Comandos pedem aprovação | Tarefas repetitivas e bem definidas |
| **Plan Mode** | Apenas leitura — nenhuma ação executada | Antes de qualquer implementação complexa |

---

## 3. Workflow: Explore → Plan → Code → Commit

Este é o workflow central do Claude Code.
Seguir essa sequência reduz drasticamente a necessidade de correções
posteriores.

---

### Explore

Ative o Plan Mode (`Shift + Tab`) e envie um prompt de exploração:

```
I need to add WebP conversion to our image upload pipeline.
Figure out where in the pipeline it should happen, whether we need
new dependencies, and how to approach it.
```

Claude lê arquivos relevantes, executa buscas e retorna um plano de ação.

> Para obter um resumo geral da base de código sem intenção de fazer
> alterações, rode o subagente `explore` fora do Plan Mode.

---

### Plan

Revise o plano retornado. Verifique:

- O plano cobre todos os requisitos?
- A abordagem faz sentido para o projeto?
- Há dependências ou riscos não considerados?

Peça revisões em áreas específicas antes de aprovar.

> Este é o melhor momento para corrigir o rumo — antes de qualquer
> código ser escrito.

---

### Code

Após aprovar o plano, Claude executa os itens da lista.

**Defina critérios de sucesso explícitos:**
```
The implementation is complete when:
- All existing tests pass
- The new endpoint returns 200 for valid WebP files
- Invalid files return 400 with a descriptive error message
```

**Inclua uma suite de testes:**
Claude valida continuamente contra os testes. Certifique-se de que
os testes são uma fonte confiável de verdade antes de delegar.

**Salve correções recorrentes no CLAUDE.md:**
```
Save this rule to CLAUDE.md: always use server actions instead of
API routes.
```

---

### Commit

**1. Rode um subagente revisor:**
```
Use a subagent to review the changes made in this session.
Restrict it to read-only tools — it should flag issues, not edit files.
```

**2. Gere a mensagem de commit:**
```
Generate a commit message for the changes in this session,
following our existing commit message style.
```

**3. Use o skill `/commit-push-pr`** para commit, push e criação de PR
em um único passo.

**4. Para retomar trabalho em um PR existente:**
```bash
claude --from-pr <PR_NUMBER>
```

---

## 4. Gerenciamento de Contexto

### Quando usar cada comando

| Situação | Comando |
|---|---|
| Trabalhando em uma feature e atingindo o limite | `/compact` |
| Iniciando uma nova feature | `/clear` |
| Querendo entender o que está consumindo contexto | `/context` |

### Como economizar contexto

**Seja específico no prompt:**

| Prompt vago | Prompt específico |
|---|---|
| `Fix the bug` | `Fix the null pointer in auth/login.ts line 47 — user object can be undefined after token expiry` |

**Gerencie servidores MCP:**
Desative servidores não relacionados ao projeto atual.
Use Skills quando possível — carregam menos contexto por padrão.

**Use subagentes para exploração:**
Delegue tarefas onde você só precisa do resultado — não do processo.

---

## 5. CLAUDE.md na Prática

### Estrutura recomendada

```markdown
# Project
[Descrição do stack e arquitetura]

# Commands
- Dev server: `pnpm dev`
- Run tests: `pnpm test`
- Lint: `pnpm lint`

# Code Style
- [Convenções de indentação]
- [Padrões de exportação]
- [Estrutura de diretórios]

# Important Notes
- [Decisões arquiteturais]
- [Armadilhas conhecidas]
- [Integrações críticas]
```

### Como construir o CLAUDE.md

**Opção 1 — Evoluir organicamente:**
Inicie sem CLAUDE.md. Observe onde você corrige Claude repetidamente.
Adicione essas correções progressivamente.

**Opção 2 — Gerar com `/init`:**
```
/init
```
Claude analisa o projeto e gera um CLAUDE.md inicial.

### Referenciando documentação do projeto

```markdown
## README

Please read if you need more info: @README.md
```

### Salvando correções durante a sessão

```
Save this to CLAUDE.md: always use server actions instead of API routes.
```

---

## 6. Subagentes na Prática

### Criando um subagente

```
/agents
```

Selecione "Create new agent" e defina:
- Escopo
- Propósito e descrição
- Ferramentas disponíveis

### Casos de uso

| Tarefa | Por que usar subagente |
|---|---|
| Exploração de codebase | Não polui o contexto principal |
| Code review antes do commit | Contexto limpo — sem viés da sessão |
| Pesquisa de documentação | Retorna apenas o resultado |
| Busca de padrões no código | Resposta direta sem overhead |

### Configurações úteis

| Configuração | Descrição |
|---|---|
| Memória persistente | Subagente retém memória entre conversas |
| Skills pré-carregadas | Adicione a chave `skills` com os nomes das Skills |

---

## 7. MCP na Prática

### Adicionando um servidor

```bash
# Servidor HTTP remoto
claude mcp add --type http linear https://mcp.linear.app

# Servidor stdio local
claude mcp add --type stdio meu-servidor python script.py
```

### Gerenciando servidores

```
/mcp
```

Exibe servidores conectados, status e opções para desativar.

### Escopo recomendado para times

Use `.mcp.json` versionado no repositório:
```json
{
  "servers": {
    "linear": {
      "type": "http",
      "url": "https://mcp.linear.app"
    }
  }
}
```

Qualquer membro do time que clonar o repositório terá os mesmos
servidores automaticamente.

---

## 8. Hooks na Prática

### Configurando via interface

```
/hooks
```

### Configurando via settings.json

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|MultiEdit|Write",
        "command": "scripts/format.sh $CLAUDE_FILE_PATH"
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Bash",
        "command": "scripts/block-dangerous.sh"
      }
    ]
  }
}
```

### Casos de uso práticos

| Hook | Evento | Uso |
|---|---|---|
| Auto-formatação | `PostToolUse` | Rodar Prettier/gofmt após edições |
| Bloqueio de comandos | `PreToolUse` | Bloquear `rm -rf`, commits em main |
| Log de auditoria | `PostToolUse` | Registrar todos os comandos executados |
| Notificações | `Stop` | Alertar quando Claude termina tarefa longa |

### Script de bloqueio — exemplo

```bash
#!/bin/bash
INPUT=$(cat)
COMMAND=$(echo "$INPUT" | jq -r '.input.command')

if echo "$COMMAND" | grep -q "rm -rf"; then
  echo "Blocked: rm -rf is not allowed" >&2
  exit 2
fi

exit 0
```

### Compartilhando hooks com o time

Versione `.claude/settings.json` no repositório.
Use `$CLAUDE_PROJECT_DIR` para referenciar scripts do projeto:

```json
{
  "command": "$CLAUDE_PROJECT_DIR/scripts/format.sh $CLAUDE_FILE_PATH"
}
```
```
