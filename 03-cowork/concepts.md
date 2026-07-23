Recebido. Tenho todo o conteúdo do 03-cowork.

Vou gerar os arquivos um por vez. Começando pelo concepts.md.

---

03-cowork/concepts.md

# concepts.md — Introduction to Claude Cowork

## 1. O que é Claude Cowork

Cowork é um modo do Claude Desktop onde Claude trabalha em tarefas ao seu lado — lendo arquivos reais, acessando apps conectados, produzindo entregas concretas e salvando os resultados de volta no seu computador.

A distinção fundamental: Chat é uma conversa. Cowork é uma sessão de trabalho.

---

## 2. Chat vs. Cowork vs. Code

| | Chat | Cowork | Code |
|---|---|---|---|
| Modelo de interação | Turno a turno | Delegação com execução autônoma | Agente dentro do codebase |
| Acesso a arquivos | Apenas o que você sobe | Lê e escreve na pasta de trabalho | Lê e edita o repositório |
| Acesso a apps | Um tool por vez | Múltiplos connectors simultaneamente | Terminal, git, ferramentas de dev |
| Entrega | Resposta no chat | Arquivo salvo na pasta | Código commitado |
| Para quem | Qualquer usuário | Knowledge workers | Desenvolvedores |
| Melhor para | Pensar, rascunhar, perguntar | Delegar trabalho multi-etapa | Construir e refatorar software |

---

## 3. Anatomia de uma tarefa Cowork

Uma boa tarefa Cowork tem três elementos:

| Elemento | Descrição | Exemplo |
|---|---|---|
| Entrega | O que deve ser produzido | Um memo de uma página |
| Inputs | Onde o contexto está | Pasta Q3 Sales, emails da equipe, Slack |
| Nuances | O que Claude não conseguiria inferir | Para o exec team — lead com a recomendação |

Tarefas que se encaixam em Cowork seguem três padrões:

**Padrão 1 — Multi-etapa:** a tarefa requer vários passos que Claude executa em sequência sem você precisar encadear manualmente.

**Padrão 2 — Baseada em arquivos reais:** o objetivo é produzir um artefato real — Word, Excel, PowerPoint, PDF — salvo no formato correto.

**Padrão 3 — Multi-tool:** a tarefa atravessa os sistemas onde seu trabalho já acontece — email, calendário, Slack, CRM, cloud storage.

---

## 4. Como Cowork funciona no seu ambiente

| Superfície | O que Claude faz |
|---|---|
| Arquivos locais | Lê arquivos na pasta de trabalho, edita e salva outputs |
| Apps conectados | Acessa email, calendário, Slack, Drive, CRM via connectors |
| Browser | Via Claude in Chrome — lê e age em páginas web, dashboards, portais |
| M365 | Via add-ins — trabalha dentro do Word, Excel, PowerPoint e Outlook |

---

## 5. Pasta de trabalho

A pasta de trabalho é o limite do que Cowork pode ler, escrever e deletar.

| Comportamento | Detalhe |
|---|---|
| Acesso de leitura | Todos os arquivos dentro da pasta e subpastas |
| Acesso de escrita | Claude cria e edita arquivos na pasta |
| Acesso de deleção | Claude sempre pede confirmação antes de deletar |
| Arquivos cloud | Maioria dos connectors é read-only — verificar cada conector |

A pasta deve ser escopo para uma tarefa ou projeto específico — não uma pasta genérica como Documents ou Downloads.

---

## 6. Connectors

Connectors são as integrações que conectam Claude aos apps onde seu trabalho já acontece.

| Categoria | Exemplos |
|---|---|
| Email e calendário | Gmail, Outlook via M365 |
| Mensageria | Slack, Teams via M365 |
| Cloud storage | Google Drive, SharePoint, OneDrive, Box |
| CRM e projetos | Notion, Salesforce, HubSpot, Asana, Linear |

Connectors são configurados uma vez em Customize e ativados ou desativados por tarefa.

Para ferramentas sem connector — dashboards internos, portais de fornecedores, web apps com login — Claude in Chrome é a ponte.

---

## 7. Modelo de permissões

| Modo | Comportamento |
|---|---|
| Ask before acting (padrão) | Claude pausa e pede aprovação antes de enviar, postar ou compartilhar |
| Act without asking | Claude executa sem pausar — mais rápido, mais risco |

Independente do modo:
- Claude sempre pede confirmação antes de deletar arquivos permanentemente
- Esse prompt não pode ser ignorado

---

## 8. Os quatro building blocks

Quatro camadas que fazem Cowork aprender sobre você e seu trabalho ao longo do tempo:

| Building block | O que Claude aprende | O que isso desbloqueia |
|---|---|---|
| Global instructions | Quem você é e como você trabalha | Cada tarefa começa calibrada ao seu papel e preferências |
| Projects | O contexto de um stream de trabalho | Claude trabalha como alguém já dentro do projeto |
| Skills | Como um processo específico deve ser feito | Claude executa o processo do jeito que seu time faria |
| Plugins | A expertise do seu papel ou área | Claude passa de generalista a especialista |

---

## 9. Skills

Uma skill é um playbook reutilizável — uma pasta de arquivos e recursos — que ensina Claude a executar um tipo específico de trabalho do jeito que você quer.

Claude carrega a skill automaticamente quando identifica que a tarefa corresponde a ela. Você também pode invocar explicitamente: "use the board memo drafting skill."

### Componentes de uma skill

| Componente | Arquivo | Função |
|---|---|---|
| Instruções | SKILL.md | O runbook — o que a skill faz, quando usar, como executar |
| Assets | Qualquer arquivo | Logos, templates, slide masters, fontes |
| References | Exemplos, style guides | Mostra ao Claude o que "bom" significa para esse processo |
| Scripts | Código executável | Partes do processo que devem acontecer igual toda vez |

Uma skill pode usar qualquer combinação desses componentes. Algumas são apenas um SKILL.md — e isso é suficiente para muitos processos.

---

## 10. Plugins

Um plugin é um conjunto empacotado de skills construído em torno de um job ou função.

Onde uma skill é um playbook, um plugin é vários — skills mais os connectors e subagents de que dependem.

### Dois formatos de plugin

| Formato | Descrição | Exemplo |
|---|---|---|
| Processo end-to-end | Skills sequenciais empacotadas em um fluxo completo | Monthly-close plugin: puxa actuals → constrói variance table → drafta board memo |
| Toolkit da função | Skills mais usadas pelo time, bundled juntas | Finance plugin: variance analysis + financial modeling + investment memo + quarterly reports |

### Distribuição em organizações

| Nível de instalação | Comportamento |
|---|---|
| Available | Aparece no Directory — pessoas instalam se quiserem |
| Installed by default | Já instalado — podem desativar |
| Required | Instalado e permanente — não pode ser desativado |
| Hidden | No marketplace mas não visível no Directory — para staging |

---

## 11. Evals

Evals são testes de qualidade para skills e plugins antes de compartilhar com o time.

### Como funcionam

Para cada prompt de teste, skill-creator produz dois outputs lado a lado:
- Com a skill ativa
- Sem a skill ativa

O segundo output é o baseline — mostra o que Claude faria sem a skill. A comparação revela se a skill está fazendo diferença real.

### O que avaliar

| Pergunta | O que fazer |
|---|---|
| A versão com skill é a que eu enviaria? | Se sim — note o que a tornou melhor |
| O que está faltando ou errado? | Feedback específico — Claude atualiza a skill |

O ciclo: feedback → Claude revisa a skill → rodar os mesmos prompts novamente.

A maioria das skills fica pronta após uma ou duas rodadas. O critério não é evals perfeitos — é que os casos que importam passem significativamente melhor do que o baseline.

---

## 12. Tarefas agendadas e Dispatch

### Scheduled tasks

Permitem configurar uma tarefa uma vez e ter Claude executando em cadência.

| Detalhe | Comportamento |
|---|---|
| Como configurar | /schedule — descreva a tarefa e a cadência |
| Cadências disponíveis | Horária, diária, dias úteis, manual |
| Dependência | Só roda quando o computador está ligado e Claude está aberto |
| Se o computador estiver off | Claude executa assim que você voltar e notifica o atraso |

### Dispatch

Permite iniciar uma tarefa Cowork pelo celular enquanto o trabalho roda no desktop.

| Detalhe | Comportamento |
|---|---|
| Como funciona | Tarefa iniciada no app mobile — executa no desktop |
| Mesmo ambiente | Mesmos arquivos, connectors e permissões |
| Notificação | Push notification quando a tarefa termina |
| Dependência | Desktop deve estar ligado, desbloqueado e com Cowork aberto |
| Disponibilidade | Pro e Max por padrão — Team e Enterprise dependem do admin |

---

## 13. Claude in Chrome

Claude in Chrome é uma extensão de browser que permite ao Claude ler e agir em páginas web — dashboards internos, portais de fornecedores, web apps com login.

É a ponte para ferramentas que não têm connector.

| Característica | Detalhe |
|---|---|
| Autenticação | Claude usa a sessão que você já está autenticado — não faz login por você |
| Integração com Cowork | Claude in Chrome coleta dados no browser e passa para Cowork construir o deliverable |
| Permissões | Por padrão pede aprovação antes de ações sensíveis |
| Disponibilidade | Pode não estar disponível em alguns planos enterprise |

---

## 14. Claude para Microsoft 365

Claude aparece como add-in dentro do Word, Excel, PowerPoint e Outlook — trabalhando no arquivo que você tem aberto.

| App | Uso mais forte |
|---|---|
| Excel | Analisar dados, escrever fórmulas, debugar erros, construir cenários |
| PowerPoint | Construir slides no slide master existente, gerar charts nativos editáveis |
| Word | Rascunhar, revisar, reformatar em place, trabalhar com tracked changes |
| Outlook | Triar emails, rascunhar respostas com contexto de threads e calendário |

### Cowork vs. M365

| Situação | Usar |
|---|---|
| Trabalho que puxa de muitas fontes e termina em um deliverable | Cowork |
| Trabalhando dentro de um arquivo Office — editando e refinando | Claude no M365 |

Os dois se complementam: Cowork constrói o primeiro draft, você abre no app e refina com Claude dentro do documento.