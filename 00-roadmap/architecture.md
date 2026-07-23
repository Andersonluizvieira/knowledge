00-roadmap/architecture.md

# ATTRIB — Arquitetura e Decisões Fundacionais v1

Documento de decisões arquiteturais da ATTRIB.
Registra o que foi decidido, por quê, e o que não foi decidido ainda.
Atualizar a cada decisão estratégica de infraestrutura — não a cada mudança operacional.

---

## Contexto

A ATTRIB é uma empresa de tecnologia em construção. O estágio atual é pré-produto: estudo intensivo de IA, agentes, bases de conhecimento e automações com objetivo de aplicar esse conhecimento em produtos reais.

As decisões registradas aqui foram tomadas para suportar os próximos 3 anos sem over-engineering e sem retrabalho evitável.

---

## Princípios que guiam as decisões

**GitHub é a fonte de verdade.**
Tudo que importa para a ATTRIB vive em repositório. Documentos, código, configurações, decisões arquiteturais. Se não está no GitHub, não existe para a empresa.

**Ambientes têm hierarquia clara e não são pulados.**
Local → Azure (homologação) → Produção. Nada vai direto de ambiente local para produção.

**Secrets nunca ficam em arquivos commitados.**
.env apenas em máquina local, nunca versionado. GitHub Secrets para CI/CD. Azure Key Vault quando houver produto em produção.

**Agentes e produtos têm identidade separada.**
Cada agente ou produto que usar Claude ou qualquer API externa tem sua própria credencial com limite de uso definido. Sem compartilhamento de keys entre projetos.

**Decisões são tomadas quando há dados suficientes.**
Nenhuma decisão arquitetural é tomada antes de existir necessidade real. Over-engineering é risco tão real quanto under-engineering.

---

## Ativos atuais da ATTRIB

| Ativo | Status | Propósito |
|---|---|---|
| Domínio próprio | ✅ Ativo | Identidade da empresa |
| Cloudflare | ✅ Ativo | DNS, CDN, proteção |
| GitHub Organization | ✅ Ativo | Fonte de verdade |
| Site institucional (Next.js) | ✅ Ativo | Presença institucional |
| Docker | ✅ Ativo | Portabilidade entre ambientes |
| Azure | ✅ Ativo | Laboratório e homologação |
| Branding e identidade visual | 🔄 Em construção | Identidade da empresa |

---

## Ambiente de desenvolvimento

### Máquinas

| Máquina | Sistema | Papel |
|---|---|---|
| Mac M1 Pro | macOS | Desenvolvimento principal |
| Dell Notebook 7400 | Windows 11 | Desenvolvimento secundário |
| Dell OptiPlex 7010 | Ubuntu Server | Servidor local e laboratório |

### Papel de cada máquina

**Mac M1 Pro — desenvolvimento principal**
Onde a maior parte do trabalho acontece. Código, documentação, agentes, experimentos. Fonte de trabalho, não de verdade — tudo que produz vai para o GitHub.

**Windows 11 — desenvolvimento secundário**
Acesso via WSL2 com Ubuntu. Mesmo fluxo de trabalho do Mac. Usado quando o Mac não está disponível. Claude Code roda dentro do WSL2, não no Windows nativo.

**Dell OptiPlex 7010 — servidor local e laboratório**
Dois papéis distintos:
- Servidor local: hospeda a página Node.js da base de conhecimento enquanto não há VPS contratado
- Laboratório: experimentos com agentes, modelos locais, automações, pipelines — coisas que podem quebrar sem afetar nada em produção

Quando a VPS for contratada, o papel de servidor migra para a cloud. O OptiPlex continua como laboratório.

---

## Estrutura de repositórios

### Repositórios ativos agora

**anderson/knowledge** — repositório pessoal
Base de conhecimento técnico individual. Cobre Claude, IA, agentes, MCP, APIs e tudo que está sendo estudado com intenção de aplicar na ATTRIB. Começa pessoal, estruturado para transferência futura para a org quando fizer sentido. Transferência é um comando — não um retrabalho.

**attrib/ops** — repositório organizacional
Operação da ATTRIB. Decisões arquiteturais (como este documento), processos, runbooks, onboarding, configurações de infraestrutura. Acesso controlado. É a memória institucional da empresa.

**attrib/[site]** — repositório do site institucional
Site em Next.js já existente. Repositório próprio com pipeline de deploy via Cloudflare Pages ou Azure Static Web Apps.

### Repositórios criados quando houver necessidade real

**attrib/platform** — quando o primeiro produto começar
Não antes. Criar repositório de produto sem produto é over-engineering.

**attrib/agents** — quando agentes forem para produção
Definições, prompts, ferramentas, configurações MCP de agentes da ATTRIB. Separado de produto porque agentes evoluem em ritmo diferente.

**attrib/[produto-n]** — um repositório por produto
Cada produto SaaS tem repositório próprio quando chegar a hora.

### O que não criar agora

Repositórios de infraestrutura como código (Terraform, Bicep), repositórios de dados, repositórios de modelos. Sem produto real, esses repositórios ficam vazios ou viram cemitério de experimentos.

---

## Hierarquia de ambientes

```
Local (Mac / Windows WSL2 / OptiPlex)
        ↓
Azure (homologação e laboratório cloud)
        ↓
Produção (VPS — a contratar)
```

**Local**
Desenvolvimento e experimentos. Nada que roda aqui é considerado estável. OptiPlex serve como servidor local temporário até VPS.

**Azure**
Homologação de produtos antes de ir para produção. Laboratório cloud para experimentos que precisam de infraestrutura real. Já contratado e em uso.

**Produção**
VPS a ser contratado. Hospeda produtos e agentes em produção. Acesso restrito. Deploy apenas via pipeline — nunca manual.

### Regra que não tem exceção

Nenhum código vai direto de local para produção. Todo deploy passa pelo ambiente de homologação primeiro.

---

## Estratégia de secrets e credenciais

### Hoje

| Contexto | Onde fica |
|---|---|
| Desenvolvimento local | .env na máquina, nunca commitado |
| CI/CD (GitHub Actions) | GitHub Secrets |
| Azure | Azure App Configuration ou Key Vault |

**.env.example** sempre commitado com as variáveis necessárias mas sem valores. Qualquer desenvolvedor novo sabe o que precisa configurar sem ter acesso às credenciais reais.

### Quando houver produto em produção

Azure Key Vault para todas as credenciais de produção. Aplicações leem secrets do Key Vault em runtime — nenhuma credencial em variável de ambiente de servidor.

### Identidade de agentes e produtos

Cada agente ou produto que consome APIs externas (Claude, OpenAI, serviços de terceiros) tem sua própria credencial:

- API key separada por projeto no console da Anthropic
- Limite de uso definido por projeto
- Logs separados por projeto
- Revogação independente em caso de comprometimento

Nunca compartilhar uma API key entre dois projetos diferentes.

---

## Estratégia de conhecimento

### Três tipos de conhecimento na ATTRIB

**Conhecimento técnico individual** → `anderson/knowledge`
O que o fundador aprende e aplica. Base de estudo sobre Claude, IA, agentes, APIs. Alimenta decisões de produto e arquitetura. Futuramente alimenta agentes internos.

**Conhecimento operacional da ATTRIB** → `attrib/ops`
Como a empresa funciona. Processos, decisões, arquitetura, runbooks. É o que um novo membro precisa ler para entender como a ATTRIB opera.

**Conhecimento de produto** → repositório do produto
Documentação técnica, decisões de design, APIs, guias de usuário. Vive junto com o código do produto.

### Formato

Markdown para tudo. Portável, versionável, legível por humanos e por LLMs. Sem ferramentas proprietárias para documentação — o risco de lock-in não compensa.

### Evolução planejada

Hoje: markdown consultado diretamente ou via página Node.js local.
Médio prazo: agente interno da ATTRIB que consulta a base de conhecimento e responde perguntas com contexto.
Longo prazo: base de conhecimento alimenta produtos e agentes externos da ATTRIB.

---

## CI/CD

### Hoje

Deploy manual aceitável enquanto não há produto em produção. Foco em configurar o pipeline antes de ter o primeiro produto — não depois.

### Estrutura alvo

```
Push na branch main
        ↓
GitHub Actions dispara
        ↓
Build e testes automatizados
        ↓
Deploy em Azure (homologação)
        ↓
Aprovação manual para produção
        ↓
Deploy em VPS (produção)
```

GitHub Actions como orquestrador. Azure como destino de homologação. VPS como destino de produção. Docker como unidade de deploy em todos os ambientes.

---

## O que não foi decidido ainda

Estas decisões serão tomadas quando houver dados suficientes:

**Banco de dados**
Sem produto definido, sem decisão de banco. PostgreSQL é o padrão seguro para a maioria dos casos — mas a decisão espera o primeiro produto.

**Autenticação**
Sem usuários, sem decisão de auth. Quando chegar, avaliar entre solução gerenciada (Azure AD B2C, Auth0) e implementação própria.

**Estratégia de microsserviços**
Monolito primeiro. Separar quando a dor de não separar for real e mensurável.

**Kubernetes**
Sem necessidade atual. Reavaliar quando Docker Compose não for mais suficiente.

**Modelo de precificação de produtos**
Decisão de negócio, não de arquitetura. Registrar aqui quando definido para que a arquitetura técnica suporte o modelo escolhido.

---

## Próximas decisões previstas

| Decisão | Gatilho para tomar |
|---|---|
| Contratar VPS | Primeiro produto pronto para produção |
| Criar attrib/platform | Primeiro produto com código real |
| Definir banco de dados | Primeiro produto com necessidade de persistência |
| Implementar Key Vault em produção | Primeiro produto em produção |
| Criar attrib/agents | Primeiro agente indo para produção |
| Avaliar separação de monolito | Quando a complexidade do monolito gerar dor real |

---

## Histórico de decisões

| Data | Decisão | Justificativa |
|---|---|---|
| 2025 | GitHub como fonte de verdade | Rastreabilidade, colaboração, portabilidade |
| 2025 | Três repositórios iniciais | Evitar over-engineering sem perder estrutura |
| 2025 | Azure como homologação | Já contratado, elimina custo de nova infraestrutura |
| 2025 | Markdown como formato de conhecimento | Portabilidade, compatibilidade com LLMs, sem lock-in |
| 2025 | OptiPlex como laboratório local | Experimentos sem custo de cloud, migração planejada para VPS |
| 2025 | Separar setup.md de architecture.md | Audiências e ciclos de vida diferentes |