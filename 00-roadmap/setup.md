Agora o setup.md.

---

00-roadmap/setup.md

# ATTRIB — Setup de Desenvolvimento v1

Guia de configuração do ambiente de desenvolvimento da ATTRIB do zero.
Cobre Mac M1 Pro, Windows 11 e Ubuntu Server.
Atualizar a cada nova ferramenta ou mudança de processo relevante.

Documento complementar: `architecture.md` — decisões arquiteturais e estrutura de repositórios.

---

## Antes de começar

### Contas obrigatórias

Criar antes de qualquer instalação:

| Serviço | URL | Para que serve |
|---|---|---|
| GitHub | github.com | Fonte de verdade — código e documentação |
| Anthropic | console.anthropic.com | API key para Claude e Claude Code |
| Cloudflare | cloudflare.com | DNS, CDN, proteção |
| Azure | portal.azure.com | Homologação e laboratório cloud |

### Regras que não têm exceção

- Nunca commitar arquivos `.env` ou qualquer arquivo com credenciais
- Sempre criar `.env.example` com as variáveis necessárias sem valores
- Adicionar `.env` ao `.gitignore` antes do primeiro commit
- Cada projeto tem sua própria API key — nunca compartilhar entre projetos

---

## Mac M1 Pro

### 1. Xcode Command Line Tools

Necessário para Git e compiladores básicos.

```bash
xcode-select --install
```

Verificar:
```bash
git --version
```

### 2. Homebrew

Gerenciador de pacotes para macOS. Versão arm64 instala em `/opt/homebrew`.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Adicionar ao PATH — adicionar ao final do `~/.zshrc`:
```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zshrc
source ~/.zshrc
```

Verificar:
```bash
brew --version
```

### 3. Node.js via nvm

Nunca instalar Node.js diretamente via Homebrew ou pkg — versão fica travada e difícil de atualizar.

```bash
brew install nvm
```

Adicionar ao `~/.zshrc`:
```bash
export NVM_DIR="$HOME/.nvm"
[ -s "/opt/homebrew/opt/nvm/nvm.sh" ] && \. "/opt/homebrew/opt/nvm/nvm.sh"
[ -s "/opt/homebrew/opt/nvm/etc/bash_completion.d/nvm" ] && \. "/opt/homebrew/opt/nvm/etc/bash_completion.d/nvm"
```

```bash
source ~/.zshrc
nvm install --lts
nvm use --lts
```

Verificar:
```bash
node --version
npm --version
```

### 4. Python via uv

`uv` é o gerenciador de ambiente Python moderno — substitui pip, virtualenv e pyenv em um único comando. Usado em todos os módulos MCP e API do curso.

```bash
brew install uv
```

Verificar:
```bash
uv --version
```

Criar ambiente virtual em um projeto:
```bash
uv venv
source .venv/bin/activate
```

Instalar dependências:
```bash
uv pip install anthropic python-dotenv voyageai
```

### 5. Git — configuração inicial

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
git config --global init.defaultBranch main
```

### 6. SSH key para GitHub

```bash
ssh-keygen -t ed25519 -C "seu@email.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
```

Copiar o output e adicionar em GitHub → Settings → SSH and GPG keys → New SSH key.

Verificar:
```bash
ssh -T git@github.com
```

### 7. VS Code

Baixar em code.visualstudio.com — versão Apple Silicon (arm64).

Extensões obrigatórias — instalar via terminal:
```bash
code --install-extension ms-vscode-remote.remote-ssh
code --install-extension ms-vscode-remote.remote-wsl
code --install-extension eamodio.gitlens
code --install-extension esbenp.prettier-vscode
code --install-extension ms-python.python
```

Extensão Claude Code — instalar via VS Code:
1. Abrir Extensions (Cmd+Shift+X)
2. Buscar "Claude Code" — extensão oficial da Anthropic
3. Instalar

### 8. Docker Desktop

Baixar em docker.com/products/docker-desktop — versão Apple Silicon.

Verificar após instalação:
```bash
docker --version
docker compose version
```

### 9. Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

Verificar:
```bash
claude --version
```

Primeira execução — navegar até um diretório de projeto:
```bash
claude
```

Seguir o setup inicial: autenticação com conta Anthropic.

### 10. Variáveis de ambiente — padrão ATTRIB

Criar arquivo `.env` na raiz de cada projeto:
```
ANTHROPIC_API_KEY="sk-ant-..."
VOYAGE_API_KEY="..."
```

Criar `.env.example` no mesmo diretório:
```
ANTHROPIC_API_KEY=""
VOYAGE_API_KEY=""
```

Verificar que `.gitignore` contém:
```
.env
.env.local
```

### Verificação completa — Mac

```bash
git --version
node --version
npm --version
uv --version
docker --version
claude --version
```

Todos devem retornar versão sem erro.

---

## Windows 11

### Estratégia

Claude Code, Python, uv e ferramentas de desenvolvimento rodam dentro do WSL2 com Ubuntu — não no Windows nativo. VS Code no Windows se conecta ao WSL2 via extensão Remote WSL. Essa abordagem elimina problemas de compatibilidade de paths e permissões.

### 1. WSL2

Abrir PowerShell como administrador:

```powershell
wsl --install
```

Reiniciar o computador quando solicitado.

Após reiniciar, o Ubuntu abre automaticamente para configuração inicial. Criar usuário e senha quando solicitado.

Verificar:
```powershell
wsl --version
wsl --list --verbose
```

### 2. Atualizar Ubuntu no WSL2

Dentro do terminal Ubuntu (WSL2):

```bash
sudo apt update && sudo apt upgrade -y
```

### 3. Ferramentas básicas no WSL2

```bash
sudo apt install -y curl wget git build-essential
```

### 4. Node.js via nvm no WSL2

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
nvm install --lts
nvm use --lts
```

Verificar:
```bash
node --version
npm --version
```

### 5. Python via uv no WSL2

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc
```

Verificar:
```bash
uv --version
```

### 6. Git — configuração inicial no WSL2

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
git config --global init.defaultBranch main
```

### 7. SSH key para GitHub no WSL2

```bash
ssh-keygen -t ed25519 -C "seu@email.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
```

Copiar o output e adicionar em GitHub → Settings → SSH and GPG keys → New SSH key.

Verificar:
```bash
ssh -T git@github.com
```

### 8. Claude Code no WSL2

```bash
npm install -g @anthropic-ai/claude-code
claude --version
```

### 9. VS Code no Windows

Baixar em code.visualstudio.com — versão Windows x64.

Extensões obrigatórias:
```
Remote - WSL (ms-vscode-remote.remote-wsl)
Remote - SSH (ms-vscode-remote.remote-ssh)
GitLens (eamodio.gitlens)
Prettier (esbenp.prettier-vscode)
Python (ms-python.python)
Claude Code (Anthropic)
```

Abrir projeto no WSL2 via VS Code:
```bash
# Dentro do terminal WSL2, na pasta do projeto
code .
```

VS Code abre no Windows conectado ao WSL2 automaticamente.

### 10. Docker Desktop no Windows

Baixar em docker.com/products/docker-desktop — versão Windows.

Durante instalação, marcar: **Use WSL2 instead of Hyper-V**.

Após instalação, em Docker Desktop → Settings → Resources → WSL Integration:
- Habilitar integração com Ubuntu

Verificar no terminal WSL2:
```bash
docker --version
docker compose version
```

### 11. Variáveis de ambiente no WSL2

Mesmo padrão do Mac — arquivo `.env` na raiz de cada projeto, nunca commitado.

### Verificação completa — Windows/WSL2

Dentro do terminal Ubuntu (WSL2):
```bash
git --version
node --version
npm --version
uv --version
docker --version
claude --version
```

---

## Ubuntu Server (Dell OptiPlex 7010)

### Papel no ambiente ATTRIB

Servidor local e laboratório. Hospeda a página Node.js da base de conhecimento enquanto VPS não está contratado. Usado para experimentos com agentes e automações.

### 1. Instalação do Ubuntu Server

Baixar Ubuntu Server LTS em ubuntu.com/download/server.

Criar pendrive bootável:
- Mac: usar Balena Etcher (balena.io/etcher)
- Windows: usar Rufus (rufus.ie)

Boot pelo pendrive no OptiPlex. Durante instalação:
- Selecionar "Ubuntu Server (minimized)" — sem interface gráfica
- Configurar usuário e senha
- Habilitar OpenSSH Server quando perguntado — obrigatório para acesso remoto
- Não instalar snaps adicionais durante setup

### 2. Configuração inicial

Após primeiro boot, conectar monitor e teclado diretamente ou via SSH.

Atualizar sistema:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget git build-essential
```

### 3. Descobrir IP local do servidor

```bash
ip addr show
```

Anotar o IP da interface de rede (formato 192.168.x.x). Esse IP será usado para acessar o servidor do Mac e do Windows.

Recomendado: configurar IP fixo no roteador para o OptiPlex (DHCP reservation) para que o IP não mude.

### 4. Acesso SSH do Mac

No Mac:
```bash
ssh usuario@192.168.x.x
```

Substituir `usuario` pelo usuário criado durante instalação e `192.168.x.x` pelo IP do servidor.

### 5. SSH key do Mac para o servidor

No Mac — copiar chave pública para o servidor:
```bash
ssh-copy-id usuario@192.168.x.x
```

Após isso, acesso sem senha:
```bash
ssh usuario@192.168.x.x
```

### 6. SSH key do Windows/WSL2 para o servidor

No terminal WSL2:
```bash
ssh-copy-id usuario@192.168.x.x
```

### 7. Node.js via nvm no servidor

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
nvm install --lts
nvm use --lts
```

Verificar:
```bash
node --version
npm --version
```

### 8. Python via uv no servidor

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc
```

### 9. Docker no servidor

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker
```

Verificar:
```bash
docker --version
```

### 10. PM2 — gerenciador de processos Node.js

PM2 mantém a aplicação Node.js rodando após reinicializações do servidor.

```bash
npm install -g pm2
```

Iniciar aplicação:
```bash
pm2 start app.js --name "attrib-knowledge"
pm2 save
pm2 startup
```

Executar o comando que `pm2 startup` retornar — configura PM2 para iniciar com o sistema.

### 11. Nginx — proxy reverso

Permite acessar a aplicação via `http://192.168.x.x` sem especificar porta.

```bash
sudo apt install -y nginx
```

Criar configuração para a aplicação:
```bash
sudo nano /etc/nginx/sites-available/attrib-knowledge
```

Conteúdo:
```nginx
server {
    listen 80;
    server_name 192.168.x.x;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Ativar configuração:
```bash
sudo ln -s /etc/nginx/sites-available/attrib-knowledge /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl enable nginx
```

### 12. Variáveis de ambiente no servidor

No servidor, variáveis de ambiente ficam no arquivo de serviço do PM2 — não em `.env` exposto:

```bash
pm2 set attrib-knowledge:ANTHROPIC_API_KEY "sk-ant-..."
```

Ou via ecosystem file do PM2:
```bash
touch ecosystem.config.js
```

Conteúdo — nunca commitar este arquivo:
```javascript
module.exports = {
  apps: [{
    name: 'attrib-knowledge',
    script: 'app.js',
    env: {
      NODE_ENV: 'production',
      ANTHROPIC_API_KEY: 'sk-ant-...',
    }
  }]
}
```

### Verificação completa — Ubuntu Server

```bash
git --version
node --version
npm --version
uv --version
docker --version
pm2 --version
nginx -v
```

Acessar do Mac via browser: `http://192.168.x.x`

---

## VS Code Remote SSH — editar arquivos do servidor pelo Mac

Permite editar arquivos do Ubuntu Server diretamente no VS Code do Mac, sem precisar de interface gráfica no servidor.

No Mac, abrir VS Code:
1. Cmd+Shift+P → "Remote-SSH: Connect to Host"
2. Digitar: `usuario@192.168.x.x`
3. VS Code conecta ao servidor e abre o explorador de arquivos remoto

Criar atalho em `~/.ssh/config` no Mac:
```
Host attrib-server
    HostName 192.168.x.x
    User usuario
    IdentityFile ~/.ssh/id_ed25519
```

Após isso, conectar via:
```bash
ssh attrib-server
```

---

## Por módulo — configurações adicionais

### 01 — Claude 101

Nenhuma instalação adicional. Acesso via claude.ai no browser.

Verificação: conseguir criar um Project em claude.ai/projects.

---

### 02 — Claude Code 101

Claude Code já instalado nas etapas anteriores.

Configuração inicial em um projeto:
```bash
cd seu-projeto
claude
```

Modos de operação — Shift+Tab para ciclar:

| Modo | Comportamento |
|---|---|
| Manual | Pede permissão para cada ação |
| Accept edits | Edições automáticas, comandos pedem aprovação |
| Plan | Apenas leitura — sem executar ações |
| Auto | Executa com revisão automática de segurança |

Verificação: executar `claude` em um diretório e receber resposta a uma pergunta simples.

---

### 03 — Claude Cowork

Requer plano pago (Pro ou superior).

Baixar Claude Desktop em claude.com/download.

Configuração:
1. Instalar e fazer login
2. Selecionar modo Cowork no canto superior direito
3. Clicar em "Work in a project" e selecionar pasta dedicada

Connectors recomendados para configurar em Customize → Connectors:
- Gmail ou Outlook
- Slack ou Teams
- Google Drive ou SharePoint

Modo padrão recomendado: **Ask before acting**

Verificação: executar uma tarefa simples de resumo de pasta.

---

### 04 — Claude Code in Action

**CLAUDE.md — criar na raiz do projeto:**

```bash
/init
```

Ou criar manualmente:
```bash
touch CLAUDE.md
```

Estrutura mínima:
```markdown
# Project
[Descrição do stack e arquitetura]

# Commands
- Dev: `npm run dev`
- Test: `npm test`
- Lint: `npm run lint`

# Code Style
- [Convenções do projeto]

# Important Notes
- [Decisões arquiteturais relevantes]
```

**Hooks — criar em `.claude/settings.json`:**

```bash
mkdir -p .claude
touch .claude/settings.json
```

Hook de formatação automática após edições:
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|MultiEdit|Write",
        "command": "prettier --write $CLAUDE_FILE_PATH"
      }
    ]
  }
}
```

Hook de proteção da branch main:
```bash
mkdir -p scripts
touch scripts/guard-main.sh
chmod +x scripts/guard-main.sh
```

Conteúdo do `scripts/guard-main.sh`:
```bash
#!/bin/bash
INPUT=$(cat)
COMMAND=$(echo "$INPUT" | jq -r '.input.command // ""')

if echo "$COMMAND" | grep -q "push.*main\|push.*origin main"; then
  echo '{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"Direct push to main is not allowed"}}'
  exit 0
fi

exit 0
```

Adicionar ao `.claude/settings.json`:
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "command": "$CLAUDE_PROJECT_DIR/scripts/guard-main.sh"
      }
    ]
  }
}
```

Verificação: confirmar que CLAUDE.md é carregado no início de uma sessão Claude Code.

---

### 05 — Agent Skills

**Estrutura de diretórios:**

Personal skills — disponíveis em todos os projetos:
```bash
mkdir -p ~/.claude/skills
```

Project skills — compartilhadas com o time:
```bash
mkdir -p .claude/skills
```

**Criar uma skill:**

```bash
mkdir -p ~/.claude/skills/pr-description
touch ~/.claude/skills/pr-description/SKILL.md
```

Conteúdo mínimo do `SKILL.md`:
```markdown
---
name: pr-description
description: Writes pull request descriptions. Use when creating a PR or when the user asks to summarize changes for a pull request.
---

When writing a PR description:
1. Run `git diff main...HEAD` to see all changes
2. Write a description with sections: What, Why, Changes
```

Reiniciar Claude Code após criar a skill.

Invocar via slash command dentro de uma sessão:
```
/pr-description
```

Verificar skills disponíveis:
```
What skills are available?
```

**Estrutura recomendada para skills complexas:**
```
.claude/skills/
└── nome-da-skill/
    ├── SKILL.md
    ├── references/
    │   └── guide.md
    ├── scripts/
    │   └── check.sh
    └── assets/
        └── template.md
```

---

### 06 — Subagents

**Estrutura de diretórios:**

```bash
mkdir -p .claude/agents
```

**Criar um subagente:**

```bash
touch .claude/agents/nome-do-agente.md
```

Estrutura do arquivo:
```markdown
---
name: nome-do-agente
description: Descrição específica de quando este agente deve ser invocado.
tools: Read, Write, Bash
---

Instruções do agente.
Contexto, restrições e formato de output esperado.
```

**Diferença entre skill e subagente:**

| | Skill | Subagente |
|---|---|---|
| Contexto | Compartilhado com o principal | Próprio e isolado |
| Ferramentas | Herda do principal | Definidas no arquivo |
| Ideal para | Procedimentos e templates | Tarefas paralelas e isoladas |

**Anti-padrões a evitar:**
- Não criar subagente para tarefas sequenciais simples
- Não usar subagente quando contexto compartilhado é necessário
- Não criar subagente para cada pequena tarefa

Verificação: criar um subagente e confirmar que é invocado automaticamente em uma tarefa adequada.

---

### 07 — MCP (Model Context Protocol)

**Instalar o MCP Python SDK:**

```bash
uv pip install mcp
```

**Criar servidor MCP básico:**

```bash
touch mcp_server.py
```

Estrutura mínima:
```python
from mcp.server.fastmcp import FastMCP
from pydantic import Field

mcp = FastMCP("NomeDoServidor", log_level="ERROR")

@mcp.tool(
    name="nome_da_ferramenta",
    description="Descrição clara do que a ferramenta faz e quando usar."
)
def minha_ferramenta(
    parametro: str = Field(description="Descrição do parâmetro")
):
    return f"Resultado: {parametro}"
```

**MCP Inspector — testar servidor sem conectar à aplicação:**

```bash
mcp dev mcp_server.py
```

Abre interface browser na porta 6277. Conectar → Tools → List Tools → testar individualmente.

**Adicionar servidor MCP ao Claude Code:**

```bash
claude mcp add nome-do-servidor uv run mcp_server.py
```

Verificar servidores configurados:
```bash
claude mcp list
```

Verificação: servidor MCP listando ferramentas no Inspector e respondendo a chamadas de teste.

---

### 08 — MCP Advanced

**Configuração de escopo de time — `.mcp.json` na raiz do projeto:**

```json
{
  "mcpServers": {
    "nome-do-servidor": {
      "command": "uv",
      "args": ["run", "mcp_server.py"],
      "env": {
        "VARIAVEL": "valor"
      }
    }
  }
}
```

Este arquivo pode ser commitado — não contém secrets. Secrets vão em `.env`.

**Resources no servidor MCP:**

```python
@mcp.resource("docs://documents", mime_type="application/json")
def list_docs() -> list[str]:
    return list(docs.keys())

@mcp.resource("docs://documents/{doc_id}", mime_type="text/plain")
def fetch_doc(doc_id: str) -> str:
    return docs[doc_id]
```

**Prompts no servidor MCP:**

```python
from mcp.server.fastmcp import base

@mcp.prompt(
    name="format",
    description="Reformata o documento em Markdown."
)
def format_document(
    doc_id: str = Field(description="Id do documento")
) -> list[base.Message]:
    return [base.UserMessage(f"Reformate o documento {doc_id} em Markdown.")]
```

Verificação: resources e prompts visíveis e funcionais no MCP Inspector.

---

### 09 — Claude Platform

**Obter API key:**

1. Acessar console.anthropic.com
2. Comprar créditos (necessário antes de gerar key)
3. Settings → API Keys → Create Key
4. Copiar imediatamente — exibida apenas uma vez

**Configurar API key no ambiente:**

Mac e Ubuntu:
```bash
echo 'export ANTHROPIC_API_KEY="sk-ant-..."' >> ~/.zshrc
source ~/.zshrc
```

WSL2:
```bash
echo 'export ANTHROPIC_API_KEY="sk-ant-..."' >> ~/.bashrc
source ~/.bashrc
```

Ou via arquivo `.env` por projeto (preferido para manter keys separadas por projeto):
```
ANTHROPIC_API_KEY="sk-ant-..."
```

**Verificar acesso à API:**

```python
from anthropic import Anthropic
client = Anthropic()
response = client.messages.create(
    model="claude-haiku-4-5",
    max_tokens=100,
    messages=[{"role": "user", "content": "Olá"}]
)
print(response.content[0].text)
```

Verificação: resposta sem erro de autenticação.

---

### 10 — Building with the Claude API

**Dependências Python:**

```bash
uv pip install anthropic python-dotenv voyageai mcp
```

**Dependências Node.js:**

```bash
npm install @anthropic-ai/sdk dotenv
```

**VoyageAI — embeddings para RAG:**

1. Criar conta em voyageai.com
2. Gerar API key
3. Adicionar ao `.env`:

```
VOYAGE_API_KEY="pa-..."
```

**Estrutura padrão de projeto Python com uv:**

```bash
mkdir meu-projeto
cd meu-projeto
uv venv
source .venv/bin/activate  # Mac/Linux/WSL
uv pip install anthropic python-dotenv
touch .env
touch .env.example
touch .gitignore
```

Conteúdo do `.gitignore`:
```
.env
.venv/
__pycache__/
*.pyc
.DS_Store
```

**Beta headers obrigatórios por feature:**

| Feature | Header necessário |
|---|---|
| Files API | `files-api-2025-04-14` |
| Code Execution | `code-execution-2025-08-25` |
| MCP connector | `mcp-client-2025-11-20` |
| Skills | `skills-2025-10-02` |

Exemplo de cliente com beta headers:
```python
from anthropic import Anthropic

client = Anthropic(
    default_headers={
        "anthropic-beta": "code-execution-2025-08-25, files-api-2025-04-14"
    }
)
```

**Notebooks de referência:**

Os notebooks do curso estão em `10-api/examples/`. Usar como referência de implementação — não como código de produção.

Verificação: executar primeira chamada à API e receber resposta sem erro.

---

## Troubleshooting

### API key não carregada

Sintoma: `AuthenticationError` mesmo com `.env` configurado.

```python
# Verificar se dotenv está sendo carregado antes do cliente
from dotenv import load_dotenv
load_dotenv()  # deve vir antes de Anthropic()

from anthropic import Anthropic
client = Anthropic()
```

### Rate limiting VoyageAI

Sintoma: erro 429 ao gerar embeddings em batch.

Solução: reduzir `max_concurrent_tasks` no PromptEvaluator ou adicionar delay entre chamadas. Começar com `max_concurrent_tasks=1`.

### Claude Code não encontra o comando após instalação

Sintoma: `command not found: claude` após `npm install -g`.

Mac:
```bash
export PATH="$PATH:$(npm bin -g)"
source ~/.zshrc
```

WSL2:
```bash
export PATH="$PATH:$(npm bin -g)"
source ~/.bashrc
```

### WSL2 não acessa Docker

Sintoma: `docker: command not found` dentro do WSL2.

Verificar em Docker Desktop → Settings → Resources → WSL Integration → Ubuntu habilitado. Reiniciar Docker Desktop após habilitar.

### SSH: permission denied (publickey)

Sintoma: acesso SSH ao Ubuntu Server negado mesmo com chave configurada.

```bash
# Verificar permissões no servidor
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

### MCP Inspector não abre

Sintoma: `mcp dev mcp_server.py` retorna erro de porta em uso.

```bash
# Verificar processo usando a porta 6277
lsof -i :6277
kill -9 [PID]
```

### Nginx retorna 502 Bad Gateway

Sintoma: página não carrega após configurar Nginx.

```bash
# Verificar se aplicação Node.js está rodando
pm2 status
pm2 logs attrib-knowledge

# Verificar configuração Nginx
sudo nginx -t
sudo systemctl status nginx
```

---

## Status dos módulos

| Módulo | Status | Configuração principal |
|---|---|---|
| 01 — Claude 101 | ✅ Concluído | claude.ai, Projects |
| 02 — Claude Code 101 | ✅ Concluído | Claude Code, modos de operação |
| 03 — Cowork | ✅ Concluído | Claude Desktop, Connectors |
| 04 — Claude Code in Action | ✅ Concluído | CLAUDE.md, Hooks |
| 05 — Agent Skills | ✅ Concluído | ~/.claude/skills, SKILL.md |
| 06 — Subagents | ✅ Concluído | .claude/agents/ |
| 07 — MCP | ✅ Concluído | mcp_server.py, MCP Inspector |
| 08 — MCP Advanced | ✅ Concluído | .mcp.json, resources, prompts |
| 09 — Platform | ✅ Concluído | Console Anthropic, API key |
| 10 — API | ✅ Concluído | SDKs, VoyageAI, beta headers |