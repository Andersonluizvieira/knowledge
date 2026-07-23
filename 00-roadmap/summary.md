SESSION_SUMMARY.md

# Objetivo do projeto

Este projeto constrói uma base de conhecimento técnica e prática sobre Claude e a plataforma Anthropic, baseada nos cursos da Anthropic Academy disponíveis no Skilljar.

O problema que essa documentação resolve: os cursos da Anthropic Academy são consumidos uma vez e esquecidos. Não existe uma forma estruturada de consultar o que foi aprendido no dia a dia. Esta base resolve isso criando documentação técnica reutilizável, organizada por módulo, com foco em uso prático.

Uso futuro: a base será transformada em uma página local em Node.js hospedada em um servidor Ubuntu, acessível via Mac para consulta diária durante o trabalho. Os arquivos markdown serão a fonte de dados dessa página. O projeto está inserido na construção da ATTRIB — empresa de tecnologia em construção pelo fundador.

A documentação não é um resumo de curso. É uma base de conhecimento técnica construída a partir do conteúdo dos cursos, com visão de uso futuro — como se fosse ser consultada daqui a 3 meses por alguém que não lembra dos detalhes.

---

# Estrutura atual do projeto

```
C:\attrib\claude\
├── 00-roadmap\
│   ├── setup.md
│   └── architecture.md
├── 01-claude-101\
│   ├── concepts.md
│   ├── usage.md
│   ├── insights.md
│   ├── quiz.md
│   └── quiz_eng.md
├── 02-claude-code-101\
│   ├── concepts.md
│   ├── usage.md
│   ├── insights.md
│   ├── quiz.md
│   └── quiz_eng.md
├── 03-cowork\
│   ├── concepts.md
│   ├── usage.md
│   ├── insights.md
│   ├── quiz.md
│   └── quiz_eng.md
├── 04-claude-code-in-action\
│   ├── concepts.md
│   ├── usage.md
│   ├── insights.md
│   ├── quiz.md
│   └── quiz_eng.md
├── 05-skills\
│   ├── concepts.md
│   ├── usage.md
│   ├── insights.md
│   ├── quiz.md
│   └── quiz_eng.md
├── 06-subagents\
│   ├── concepts.md
│   ├── usage.md
│   ├── insights.md
│   ├── quiz.md
│   └── quiz_eng.md
├── 07-mcp\
│   ├── concepts.md
│   ├── usage.md
│   ├── insights.md
│   ├── quiz.md
│   ├── quiz_eng.md
│   └── examples\
│       ├── cli_project.zip
│       └── cli_project_COMPLETE.zip
├── 08-mcp-advanced\
│   ├── concepts.md
│   ├── usage.md
│   ├── insights.md
│   ├── quiz.md
│   ├── quiz_eng.md
│   └── examples\
│       ├── sampling.zip
│       ├── notifications.zip
│       └── roots.zip
├── 09-platform\
│   ├── concepts.md
│   ├── usage.md
│   ├── insights.md
│   ├── quiz.md
│   └── quiz_eng.md
├── 10-api\
│   ├── concepts.md
│   ├── usage.md
│   ├── insights.md
│   ├── quiz.md
│   ├── quiz_eng.md
│   └── examples\
│       ├── 001_prompt_evals.ipynb
│       ├── 001_prompting.ipynb
│       ├── 002_prompting_completed.ipynb
│       ├── 001_tools_009.ipynb
│       ├── 005_text_editor_tool.ipynb
│       ├── 006_web_search.ipynb
│       ├── 001_chunking.ipynb
│       ├── 002_embeddings.ipynb
│       ├── 003_vectordb.ipynb
│       ├── 004_bm25.ipynb
│       ├── 001_thinking.ipynb
│       ├── 001_thinking_complete.ipynb
│       ├── 002_images.ipynb
│       ├── 002_citations_complete.ipynb
│       ├── 003_caching.ipynb
│       ├── code_execution_files_api.ipynb
│       └── report.md
├── docs\
├── examples\
├── experiments\
└── templates\
```

Convenções adotadas:

- Cada módulo tem exatamente 5 arquivos
- Nenhum arquivo chamado notes.md — foi removido no início do projeto
- Exemplos de código ficam em examples\ dentro do módulo correspondente
- setup.md e architecture.md ficam em 00-roadmap\
- quiz_eng.md é sempre gerado após o quiz.md
- Em casos especiais, arquivos adicionais podem ser criados fora da estrutura de 5 arquivos quando há ganho evidente

---

# Função de cada arquivo

**concepts.md**
Definições técnicas, fundamentos, distinções entre conceitos, como as coisas funcionam. Não é resumo de aula. É referência técnica para entender o que é e como opera. Quando um tema tem módulo próprio na sequência, é apenas introduzido com referência ao módulo correto.

**usage.md**
Como usar na prática. Workflows passo a passo, decisões operacionais do dia a dia, exemplos de código ou comandos, erros comuns e como corrigir. É um guia operacional — não uma lista de features.

**insights.md**
Mudanças de mentalidade necessárias, padrões que só aparecem no uso real, o que funciona melhor ou pior do que parece, o que o material não diz explicitamente. Não repete concepts.md nem usage.md. Não é opinião solta — é reflexão fundamentada no conteúdo do curso.

**quiz.md**
Questões em português do Brasil. Mix de múltipla escolha, verdadeiro/falso, associação e resposta curta. Gabarito comentado — não apenas certo/errado, mas com explicação do raciocínio. Testa compreensão, não memorização.

**quiz_eng.md**
Mesmas questões em inglês americano. Pode conter questões adicionais marcadas com ⭐ voltadas para certificação Claude da Anthropic. Gabarito comentado com o mesmo nível de detalhe. As questões do quiz oficial do curso são adicionadas em bloco separado marcado com 🎓.

**setup.md** (00-roadmap)
Guia de configuração do ambiente de desenvolvimento da ATTRIB do zero. Cobre Mac M1 Pro, Windows 11 e Ubuntu Server. Inclui configurações específicas por módulo. Atualizar a cada nova ferramenta ou mudança de processo.

**architecture.md** (00-roadmap)
Documento fundacional da ATTRIB. Registra decisões arquiteturais, estrutura de repositórios, hierarquia de ambientes e estratégia de crescimento. Atualizar a cada decisão estratégica de infraestrutura.

---

# Metodologia definida

Não estamos resumindo cursos. Estamos construindo uma base de conhecimento técnica e prática.

Cada módulo é documentado com visão de uso futuro — como se a pessoa que vai consultar não lembrar dos detalhes do curso. O conteúdo deve ser objetivo, técnico e reaproveitável.

Quando um tema tem módulo próprio na sequência, é apenas introduzido no módulo atual e referenciado:

- Skills → aprofundado em 05-skills
- Subagents → aprofundado em 06-subagents
- MCP → aprofundado em 07-mcp e 08-mcp-advanced
- Platform → aprofundado em 09-platform
- API → aprofundado em 10-api

O conteúdo bruto dos cursos é enviado aula por aula. Os arquivos são gerados um por vez, em ordem, com o caminho completo indicado antes do conteúdo.

Questões do quiz oficial de cada curso são respondidas durante o processo e incorporadas ao quiz.md e quiz_eng.md em bloco separado com 🎓.

---

# Critérios obrigatórios

- Português do Brasil nos arquivos concepts.md, usage.md, insights.md e quiz.md
- Inglês americano no quiz_eng.md
- Tom técnico, direto e sem excesso acadêmico
- Sem introduções longas — ir direto ao conteúdo
- Sem conteúdo promocional ou de marketing
- Sem referências a empresas, projetos ou contextos específicos
- Preservar conceitos técnicos, limitações, distinções e comportamentos reais do sistema
- Um arquivo por vez — nunca agrupar múltiplos arquivos em uma única entrega
- Sempre indicar o caminho completo do arquivo antes do conteúdo
- Não usar bloco de código quando a intenção for facilitar cópia e cola — entregar texto direto
- Sinalizar downloads relevantes durante o processamento de aulas e solicitar o conteúdo quando possível

---

# Decisões tomadas

- notes.md foi removido — não faz parte da estrutura de nenhum módulo
- A estrutura passou a ter exatamente 5 arquivos por módulo
- concepts.md não é resumo de aula — é referência técnica
- usage.md é guia operacional — não lista de features
- insights.md captura reflexão e padrões reais — não repete os outros arquivos
- quiz.md testa compreensão — não memorização
- quiz_eng.md apoia revisão em inglês e preparação para certificação
- Questões do quiz oficial do curso são incorporadas com bloco 🎓
- setup.md fica em 00-roadmap\ e foi reescrito do zero ao final de todos os módulos
- architecture.md foi criado em 00-roadmap\ como documento fundacional da ATTRIB
- A base será futuramente convertida em página local Node.js
- Cursos AI Fluency e variantes não têm pasta criada — fora do escopo técnico principal
- Em casos especiais, arquivos adicionais podem ser criados fora da estrutura de 5 arquivos
- 10-api\examples\ foi criado para hospedar notebooks do curso — ganho evidente pela densidade de código real
- A base de conhecimento é um ativo híbrido: pessoal hoje, transferível para a ATTRIB quando fizer sentido
- Repositório inicial: anderson/knowledge (pessoal, estruturado para transferência futura)

Mapeamento Skilljar → estrutura de pastas:

| Curso Skilljar | Pasta |
|---|---|
| Claude 101 | 01-claude-101 |
| Claude Code 101 | 02-claude-code-101 |
| Introduction to Claude Cowork | 03-cowork |
| Claude Code in Action | 04-claude-code-in-action |
| Introduction to agent skills | 05-skills |
| Introduction to subagents | 06-subagents |
| Introduction to Model Context Protocol | 07-mcp |
| Model Context Protocol: Advanced Topics | 08-mcp-advanced |
| Claude Platform 101 | 09-platform |
| Building with the Claude API | 10-api |

---

# Módulos concluídos

**01-claude-101** — Concluído e consolidado
Arquivos: concepts.md, usage.md, insights.md, quiz.md, quiz_eng.md
Decisões: escopo introdutório definido explicitamente — não cobre temas com módulo próprio. Seção "O que vem a seguir" com referências aos módulos seguintes.
Aprendizados: a primeira versão do concepts.md estava ampla demais. Foi reescrita com escopo correto após análise de toda a estrutura de pastas.

**02-claude-code-101** — Concluído
Arquivos: concepts.md, usage.md, insights.md, quiz.md, quiz_eng.md
Decisões: cobre agentic loop, CLAUDE.md, hooks, skills, MCP e subagents de forma introdutória com referências aos módulos próprios.
Aprendizados: primeira vez que o problema de gerar todos os arquivos juntos foi identificado — a partir daqui passou a ser um arquivo por vez.

**03-cowork** — Concluído
Arquivos: concepts.md, usage.md, insights.md, quiz.md, quiz_eng.md
Decisões: quiz.md inclui bloco 🎓 com questões oficiais do curso respondidas durante a sessão.
Aprendizados: insights.md passou a usar "o que o material sugere que vai importar na prática" em vez de "o que aprendi" — porque o usuário ainda não usou o produto na época da documentação.

**04-claude-code-in-action** — Concluído
Arquivos: concepts.md, usage.md, insights.md, quiz.md, quiz_eng.md
Decisões: cobre steering de sessões longas, CLAUDE.md avançado, verification skills, modos de permissão, hooks avançados, automação com routines, headless mode, GitHub Actions e verificação de runs não supervisionados.
Quiz oficial: 8/8 corretas (100%).

**05-skills** — Concluído
Arquivos: concepts.md, usage.md, insights.md, quiz.md, quiz_eng.md
Decisões: usage.md incorporou seção de setup como parte do arquivo — não como arquivo separado.

**06-subagents** — Concluído
Arquivos: concepts.md, usage.md, insights.md, quiz.md, quiz_eng.md
Decisões: anti-padrões documentados explicitamente — expert claims, sequential pipelines, test runners.

**07-mcp** — Concluído
Arquivos: concepts.md, usage.md, insights.md, quiz.md, quiz_eng.md, examples\
Exemplos: cli_project.zip, cli_project_COMPLETE.zip em 07-mcp\examples\
Quiz oficial: 7/7 corretas (100%).
Decisões: pasta examples\ criada dentro do módulo para armazenar arquivos zip do curso.

**08-mcp-advanced** — Concluído
Arquivos: concepts.md, usage.md, insights.md, quiz.md, quiz_eng.md, examples\
Exemplos: sampling.zip, notifications.zip, roots.zip em 08-mcp-advanced\examples\
Quiz oficial: 10/10 corretas (100%).
Decisões: walkthroughs do curso tinham conteúdo incompleto — documentação baseada nas aulas conceituais. Referência ao repositório oficial da especificação MCP: https://github.com/modelcontextprotocol/modelcontextprotocol

**09-platform** — Concluído
Arquivos: concepts.md, usage.md, insights.md, quiz.md, quiz_eng.md
Quiz oficial: 6/6 corretas (100%).
Decisões: módulo cobre a plataforma Claude como um todo — Messages API, tool use, managed agents, skills, MCP connector, context management, extended thinking, server tools.
2 questões ⭐ adicionadas no quiz_eng.md.

**10-api** — Concluído
Arquivos: concepts.md, usage.md, insights.md, quiz.md, quiz_eng.md, examples\
Exemplos: 16 notebooks e report.md em 10-api\examples\
Quiz oficial: múltiplos quizzes ao longo do curso + Final Assessment 23/23 corretas (100%).
Decisões: pasta examples\ criada — ganho evidente pela densidade de código real nos notebooks. Módulo cobre prompt evaluation, prompt engineering, tool use completo, RAG com BM25 e hybrid search, extended thinking, image/PDF/citations, prompt caching, Files API, Code Execution, MCP implementação completa, workflows e agentes.
3 questões ⭐ adicionadas no quiz_eng.md.

---

# Arquivos adicionais em 00-roadmap

**setup.md** — Reescrito do zero ao final de todos os módulos
Cobre: Mac M1 Pro, Windows 11 com WSL2, Ubuntu Server (Dell OptiPlex 7010).
Inclui: instalação do zero para todos os ambientes, configurações por módulo (01 ao 10), seção de troubleshooting com erros comuns.
Decisões: remover comandos Windows nativos onde WSL2 é superior, incluir especificidades arm64 para Mac M1, incluir PM2 e Nginx para Ubuntu Server, sinalizar comandos que servem para múltiplos sistemas.

**architecture.md** — Criado ao final do projeto
Documento fundacional da ATTRIB. Registra decisões arquiteturais tomadas durante a construção da base de conhecimento.
Cobre: princípios arquiteturais, ativos atuais da ATTRIB, papel de cada máquina, estrutura de repositórios, hierarquia de ambientes, estratégia de secrets, estratégia de conhecimento, CI/CD, decisões não tomadas ainda, histórico de decisões.
Contexto: surgiu de uma discussão estratégica sobre se o ambiente sendo construído servia apenas para estudar Claude ou para fundar a ATTRIB. A resposta levou à criação deste documento separado do setup.md.

---

# Situação atual

**A trilha técnica está concluída.**

Todos os 10 módulos foram documentados. setup.md e architecture.md foram gerados em 00-roadmap\.

Última atividade: geração do SESSION_SUMMARY.md atualizado.
Último arquivo finalizado: SESSION_SUMMARY.md.

Pendências operacionais:
- Mover notebooks baixados durante o curso para 10-api\examples\
- Criar repositório anderson/knowledge no GitHub e fazer o primeiro commit da base completa
- Iniciar desenvolvimento da página Node.js para consulta local

---

# Lições aprendidas durante o projeto

**A diferença entre resumo de curso e base de conhecimento**
Resumo de curso registra o que foi ensinado. Base de conhecimento registra o que é útil saber para trabalhar. A diferença está na perspectiva: resumo olha para o passado (o que o curso disse), base de conhecimento olha para o futuro (o que vou precisar quando estiver trabalhando).

**A importância de separar concepts, usage e insights**
Os três arquivos respondem perguntas diferentes. Misturá-los produz documentação que é tudo e nada ao mesmo tempo. Quando bem separados, cada arquivo tem uma função clara e pode ser consultado independentemente.

**A importância de não aprofundar temas com módulo próprio**
Um concepts.md que tenta cobrir MCP em profundidade dentro do módulo 02-claude-code-101 é documentação duplicada e desatualizada. O tema deve ser introduzido e referenciado. Isso mantém cada módulo focado e a base como um todo consistente.

**A importância de preservar utilidade prática para consulta futura**
Documentação que só faz sentido se você acabou de fazer o curso não serve para consulta futura. Cada arquivo deve ser legível e útil por alguém que não lembra dos detalhes do curso — como se fosse ser lido daqui a 3 meses.

**A importância de controlar escopo para evitar documentação inchada**
A tentação é documentar tudo. O resultado é documentação que ninguém consulta porque é longa demais. Escopo controlado — um tema por módulo, um assunto por arquivo — produz documentação que é realmente usada.

**A base de conhecimento é um ativo da ATTRIB**
O que começou como documentação de estudo evoluiu para um ativo técnico da empresa. A decisão de estruturá-la desde o início com visão organizacional — separando setup.md de architecture.md, definindo repositórios, documentando decisões arquiteturais — evita retrabalho futuro e cria fundação real para a ATTRIB.

**Separar setup de arquitetura é separar execução de decisão**
setup.md responde "como configurar". architecture.md responde "por que foi decidido assim". São documentos com audiências e ciclos de vida diferentes. Misturá-los produz um documento que não serve bem para nenhum dos dois propósitos.

---

# Riscos a evitar na continuidade

- Não transformar concepts.md em livro — definições técnicas, não enciclopédia
- Não transformar usage.md em checklist raso — guia operacional com contexto suficiente para uso real
- Não repetir o mesmo conteúdo em arquivos diferentes — cada arquivo tem função única
- Não deixar insights.md virar opinião solta — reflexão fundamentada no conteúdo do curso
- Não misturar contexto de projetos específicos com documentação geral — a base deve ser reutilizável
- Não abandonar detalhes técnicos importantes por excesso de resumo — precisão técnica é o valor principal
- Não gerar múltiplos arquivos em uma única entrega — um arquivo por vez, sempre
- Não esquecer de avisar quando identificar URLs, downloads ou conteúdo incompleto nas aulas
- Não tomar decisões arquiteturais sem dados suficientes — over-engineering é risco real
- Não misturar conhecimento pessoal com conhecimento organizacional sem separação clara

---

# Contexto para retomada rápida

A trilha técnica da Anthropic Academy está concluída. Todos os 10 módulos foram documentados em C:\attrib\claude\.

A base de conhecimento é um ativo híbrido: pessoal hoje, estruturado para transferência futura para a ATTRIB. Repositório alvo: anderson/knowledge no GitHub.

O ambiente de desenvolvimento está documentado em 00-roadmap\setup.md (Mac M1 Pro, Windows 11, Ubuntu Server). As decisões arquiteturais da ATTRIB estão em 00-roadmap\architecture.md.

Próximos passos naturais:
1. Mover notebooks para 10-api\examples\
2. Criar repositório anderson/knowledge e fazer primeiro commit
3. Desenvolver página Node.js para consulta local da base
4. Quando VPS for contratado, migrar página do OptiPlex para cloud

---

# PRÓXIMO COMANDO

A trilha técnica da Anthropic Academy está concluída. Todos os 10 módulos foram documentados.

Se retomar para ajustes ou expansão da base:
- Carregar este SESSION_SUMMARY.md como contexto
- Identificar o arquivo específico a ser ajustado
- Seguir a metodologia definida — um arquivo por vez, caminho completo antes do conteúdo

Se iniciar o desenvolvimento da página Node.js:
- A base de dados são os arquivos markdown em C:\attrib\claude\
- Referência de arquitetura: 00-roadmap\architecture.md
- Referência de ambiente: 00-roadmap\setup.md