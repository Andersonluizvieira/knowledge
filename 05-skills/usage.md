usage.md — Introduction to Agent Skills
1. Criando sua primeira Skill
Estrutura mínima
Crie um diretório dentro da pasta de skills e um SKILL.md dentro dele:

mkdir -p ~/.claude/skills/pr-description

Crie o arquivo SKILL.md:

name: pr-description
description: Writes pull request descriptions. Use when creating a PR, writing a PR, or when the user asks to summarize changes for a pull request.
When writing a PR description:

Run git diff main...HEAD to see all changes on this branch
Write a description following this format:
What
One sentence explaining what this PR does.

Why
Brief context on why this change is needed.

Changes
Bullet points of specific changes made
Group related changes together
Mention any files deleted or renamed
Reinicie o Claude Code após criar a skill.

Verificando se a skill foi carregada
Após reiniciar, pergunte ao Claude:

What skills are available?

Você deve ver sua skill listada. Se não aparecer, verifique a estrutura de diretório e o nome do arquivo.

Testando a skill
Faça algumas mudanças em uma branch e diga:

Write a PR description for my changes.

Claude indicará que está usando a skill pr-description, verificará o diff e escreverá a descrição seguindo seu template.

2. Skill pessoal vs. skill de projeto
Skill pessoal — segue você em todos os projetos
mkdir -p ~/.claude/skills/nome-da-skill

Use para: seu estilo de commit message, formato de documentação, como você prefere que código seja explicado.

Skill de projeto — compartilhada com o time
mkdir -p .claude/skills/nome-da-skill

Use para: padrões do time, workflows específicos do projeto, brand guidelines.

Adicione ao Git:

git add .claude/skills/
git commit -m "Add team skills"

Qualquer pessoa que clonar o repo recebe as skills automaticamente.

3. Escrevendo descrições eficazes
A descrição é o campo mais importante — é o que Claude usa para decidir se a skill é relevante.

Uma boa descrição responde duas perguntas:

O que a skill faz?
Quando Claude deve usá-la?
Ruim:
description: Helps with code.

Bom:
description: Reviews pull requests for code quality, security issues, and test coverage. Use when reviewing PRs, checking code changes, or when asked to review a diff.

Se a skill não está disparando, adicione trigger phrases que correspondem a como você realmente faz suas solicitações:

description: Reviews pull requests for code quality. Use when reviewing PRs, checking code changes, analyzing a diff, or when asked "can you review this?", "check my changes", or "look at this PR".

4. Configurações avançadas de frontmatter
allowed-tools — restringindo ferramentas
Para uma skill read-only que não pode modificar arquivos:

name: codebase-onboarding
description: Helps new developers understand how the system works. Use when someone asks to understand the codebase, explain architecture, or orient a new developer.
allowed-tools: Read, Grep, Glob, Bash
model: sonnet
Quando essa skill está ativa, Claude só pode usar Read, Grep, Glob e Bash sem pedir permissão — sem edição, sem escrita.

model — especificando o modelo
Use model: sonnet para tarefas que precisam de capacidade maior.
Use model: haiku para tarefas simples onde velocidade importa mais.

5. Organizando skills complexas — Progressive Disclosure
Para skills que precisam de material detalhado, use a estrutura de múltiplos arquivos:

.claude/skills/
└── architecture-guide/
├── SKILL.md
├── references/
│ ├── system-design.md
│ └── api-contracts.md
├── scripts/
│ └── validate-structure.sh
└── assets/
└── diagram-template.md

No SKILL.md, referencie os arquivos de suporte com instruções claras sobre quando carregá-los:

name: architecture-guide
description: Guides architectural decisions and code organization. Use when discussing system design, adding new components, or reviewing architectural changes.
For questions about system design, read references/system-design.md.
For API contract details, read references/api-contracts.md.
For structural validation, run scripts/validate-structure.sh — do not read it, run it.

Claude lê references/system-design.md apenas quando alguém pergunta sobre design de sistema. Se estão perguntando onde adicionar um componente, esse arquivo nunca é carregado.

Scripts — execução sem consumo de contexto
chmod +x .claude/skills/architecture-guide/scripts/validate-structure.sh

A instrução no SKILL.md deve dizer a Claude para executar o script, não para lê-lo. Apenas o output consome tokens.

6. Compartilhando Skills
Via repositório
Commitar .claude/skills/ no repositório é suficiente. Todos que clonarem recebem as skills automaticamente.

Via Plugin
Criar um diretório skills no projeto do plugin seguindo a mesma estrutura de .claude/skills. Cada skill tem sua própria pasta com SKILL.md dentro.

Via Enterprise Managed Settings
Configurado pelo administrador da organização. Suporta strictKnownMarketplaces para controlar fontes de plugins aprovadas:

"strictKnownMarketplaces": [
{
"source": "github",
"repo": "sua-org/plugins-aprovados"
}
]

7. Skills em Custom Subagents
Subagents não herdam skills automaticamente. Para criar um custom subagent com skills, use o comando interativo:

/agents

Selecione "Create new agent." O arquivo gerado em .claude/agents/ inclui o campo skills:

name: frontend-security-accessibility-reviewer
description: Use this agent when you need to review frontend code for accessibility and security issues.
tools: Bash, Glob, Grep, Read, WebFetch, WebSearch
model: sonnet
color: blue
skills: accessibility-audit, performance-check
Certifique-se de que as skills listadas existem em .claude/skills/ antes de criar o subagent.

Em subagents, skills são carregadas no startup — não sob demanda como na conversa principal.

8. Troubleshooting
Checklist rápido
Skill não dispara:

Verifique se a descrição corresponde a como você faz suas solicitações
Adicione trigger phrases: "Use when someone says 'review my code', 'check this PR', 'look at my changes'"
Teste com variações da sua solicitação
Skill não carrega:

Verifique se SKILL.md está dentro de um diretório nomeado — não na raiz de skills
Confirme que o nome do arquivo é exatamente SKILL.md (SKILL em maiúsculas, md em minúsculas)
Reinicie o Claude Code
Execute claude --debug e procure erros mencionando o nome da sua skill
Skill errada é usada:

Torne as descrições mais distintas entre si
Adicione contexto específico que diferencia cada skill
Conflito de prioridade:

Verifique se há uma enterprise ou personal skill com o mesmo nome
Renomeie sua skill para algo mais específico: "frontend-review" em vez de "review"
Skills de plugin não aparecem:

Limpe o cache
Reinicie o Claude Code
Reinstale o plugin
Execute o skills validator para verificar a estrutura do plugin
Erros de runtime:

Scripts precisam de permissão de execução: chmod +x scripts/seu-script.sh
Use forward slashes em todos os paths, inclusive no Windows
Verifique se dependências externas estão instaladas
Usando o Skills Validator
Instale via uv e execute na pasta da skill ou de qualquer lugar apontando para o diretório. O validator captura problemas estruturais antes de você gastar tempo debugando outras coisas.

Usando claude --debug
claude --debug

Procure mensagens de erro mencionando o nome da sua skill. Frequentemente aponta diretamente para o problema.

9. Setup.md — Configuração inicial para Skills
Pré-requisitos
Claude Code instalado e funcionando
Familiaridade com o terminal e estrutura de diretórios
Criando a estrutura de skills
Personal skills:

mkdir -p ~/.claude/skills

Project skills:

mkdir -p .claude/skills

Verificando skills disponíveis
Dentro de uma sessão Claude Code:

What skills are available?

Instalando o Skills Validator
Instale via uv conforme a documentação oficial. Execute na pasta da skill para validar antes de compartilhar com o time.

Próximos passos após o setup
1.Identifique uma instrução que você repete frequentemente para Claude
2.Crie sua primeira skill pessoal com essa instrução
3.Teste com solicitações variadas para confirmar o matching
4.Se funcionar bem, considere movê-la para o projeto e compartilhar com o time