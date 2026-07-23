03-cowork/quiz.md

# quiz.md — Introduction to Claude Cowork

## Instruções

Responda cada questão antes de consultar o gabarito.
O objetivo não é acertar tudo — é identificar o que ainda não está consolidado.

---

## Bloco 1 — Fundamentos do Cowork

**Q1. Múltipla escolha**

Qual é a principal diferença entre Chat e Cowork?

a) Chat é mais rápido porque usa um modelo menor
b) Chat é turno a turno. Cowork é uma sessão de trabalho onde Claude planeja, executa e entrega um resultado concreto
c) Cowork só funciona com arquivos do Microsoft 365
d) Chat não tem acesso a ferramentas externas

---

**Q2. Múltipla escolha**

Qual dos três modos abaixo é o correto para um desenvolvedor que quer construir software dentro de um repositório?

a) Chat
b) Cowork
c) Code
d) Qualquer um dos três — são equivalentes

---

**Q3. Verdadeiro ou falso**

Cowork pode ser usado no plano gratuito do Claude.

---

**Q4. Múltipla escolha**

Quais são os três padrões de trabalho que indicam que uma tarefa é boa candidata para Cowork?

a) Rápida, simples e baseada em texto
b) Multi-etapa, baseada em arquivos reais e multi-tool
c) Criativa, exploratória e conversacional
d) Automatizada, agendada e sem supervisão

---

**Q5. Resposta curta**

Qual é a diferença prática entre usar Chat e usar Cowork para produzir um documento?

---

## Bloco 2 — Setup e Configuração

**Q6. Múltipla escolha**

Por que a escolha da pasta de trabalho é a decisão de setup mais importante no Cowork?

a) Porque Claude só consegue ler arquivos .docx e .xlsx
b) Porque a pasta define o limite do que Claude pode ler, escrever e deletar
c) Porque Claude precisa de uma pasta para armazenar seu histórico de conversas
d) Porque pastas maiores aumentam a velocidade de processamento

---

**Q7. Verdadeiro ou falso**

Claude pode fazer login em ferramentas e portais por você quando Claude in Chrome está ativo.

---

**Q8. Múltipla escolha**

Qual é o comportamento correto do modo Ask before acting?

a) Claude executa todas as ações sem pausar
b) Claude pausa e pede aprovação antes de cada ação que toca o mundo externo — enviar, postar, compartilhar
c) Claude pede aprovação antes de ler qualquer arquivo
d) Claude nunca executa comandos — apenas sugere

---

**Q9. Múltipla escolha**

Em qual situação Claude sempre pede confirmação, independente do modo de permissão configurado?

a) Antes de ler um arquivo PDF
b) Antes de acessar um connector
c) Antes de deletar um arquivo permanentemente
d) Antes de criar um novo documento

---

**Q10. Resposta curta**

Cite duas boas práticas para escolher e configurar a pasta de trabalho no Cowork.

---

## Bloco 3 — Prompts e Execução de Tarefas

**Q11. Múltipla escolha**

Quais são os três elementos de um bom prompt Cowork?

a) Tom, estilo e tamanho
b) Entrega, inputs e nuances
c) Modelo, temperatura e contexto
d) Pergunta, resposta esperada e formato

---

**Q12. Verdadeiro ou falso**

No Cowork, a melhor estratégia é começar com um prompt curto e iterar com follow-ups, igual ao Chat.

---

**Q13. Múltipla escolha**

Para que servem as perguntas de clarificação que Claude faz antes de começar uma tarefa?

a) Para testar se o usuário entendeu o prompt
b) Para fechar gaps de contexto antes de Claude começar — evitando erros durante a execução
c) Para confirmar as permissões de acesso aos connectors
d) Para escolher qual modelo será usado na tarefa

---

**Q14. Múltipla escolha**

Um usuário percebe que Claude está usando a fonte de dados errada no meio de uma tarefa. Qual é a ação recomendada?

a) Esperar Claude terminar e pedir para refazer do zero
b) Cancelar a tarefa, reescrever o prompt completamente e recomeçar
c) Usar Queue para redirecionar Claude enquanto a tarefa ainda está rodando
d) Aceitar o resultado e corrigir manualmente depois

---

**Q15. Resposta curta**

Como você deve revisar um deliverable produzido pelo Cowork? Cite três coisas que devem ser verificadas.

---

## Bloco 4 — Os Quatro Building Blocks

**Q16. Associação**

Associe cada building block ao que ele ensina ao Claude:

A. Global instructions — 1. O contexto de um stream de trabalho específico
B. Projects — 2. Como um processo específico deve ser executado
C. Skills — 3. Quem você é e como você trabalha
D. Plugins — 4. A expertise do seu papel ou área

---

**Q17. Verdadeiro ou falso**

Global instructions se aplicam apenas às tarefas dentro de um project específico.

---

**Q18. Múltipla escolha**

Qual é a diferença entre uma skill e um plugin?

a) Uma skill é para uso pessoal. Um plugin é para uso empresarial
b) Uma skill é um playbook para um processo específico. Um plugin bundla várias skills em torno de um job ou função
c) Skills são criadas pela Anthropic. Plugins são criados pelos usuários
d) Não há diferença prática — são nomes diferentes para o mesmo conceito

---

**Q19. Múltipla escolha**

Qual é a progressão recomendada para construir e compartilhar workflows no Cowork?

a) Plugin → Skill → Global instructions
b) Global instructions → Projects → Skills → Plugins
c) Skills → Plugin → Global instructions → Projects
d) Qualquer ordem — os building blocks são independentes

---

**Q20. Resposta curta**

Por que é recomendado começar a usar Cowork sem Skills e construí-las a partir de correções reais?

---

## Bloco 5 — Skills

**Q21. Múltipla escolha**

O que é o arquivo SKILL.md dentro de uma skill?

a) Um script de código que Claude executa automaticamente
b) O runbook da skill — descreve o que ela faz, quando usar e como executar
c) Um arquivo de configuração de permissões
d) O histórico de execuções anteriores da skill

---

**Q22. Verdadeiro ou falso**

Para criar uma skill eficaz, é obrigatório incluir scripts de código além do SKILL.md.

---

**Q23. Múltipla escolha**

Como Claude decide quando usar uma skill instalada?

a) O usuário deve sempre invocar a skill pelo nome
b) Claude identifica automaticamente quando a tarefa corresponde a uma skill instalada e a carrega
c) Skills são carregadas em todas as tarefas, independente da relevância
d) O usuário configura quais skills são ativadas para cada tarefa manualmente

---

**Q24. Múltipla escolha**

Qual dos itens abaixo tem MAIS valor como referência dentro de uma skill?

a) Uma descrição genérica de como um bom output deve ser
b) Exemplos reais de outputs anteriores que representam o padrão esperado
c) Links para documentação externa sobre o processo
d) Uma lista de palavras-chave que Claude deve usar

---

## Bloco 6 — Plugins e Evals

**Q25. Múltipla escolha**

Quais são os dois formatos de plugin?

a) Pessoal e empresarial
b) Processo end-to-end e toolkit da função
c) Automático e manual
d) Local e cloud

---

**Q26. Verdadeiro ou falso**

Ao instalar um plugin do marketplace da Anthropic, o usuário pode editar as skills dentro do plugin.

---

**Q27. Múltipla escolha**

O que é um eval no contexto de skills do Cowork?

a) Um teste técnico de performance que mede a velocidade de execução da skill
b) Uma comparação lado a lado entre o output com a skill ativa e sem a skill ativa, avaliada em linguagem natural
c) Um processo de certificação que a Anthropic realiza antes de publicar uma skill
d) Um relatório automático gerado pelo Cowork após cada execução de skill

---

**Q28. Múltipla escolha**

Qual é o critério correto para considerar uma skill pronta para compartilhar?

a) Evals perfeitos em todos os casos testados
b) Aprovação de um administrador da organização
c) Os casos que importam passam significativamente melhor do que o baseline
d) A skill foi usada pelo menos 10 vezes pelo criador

---

**Q29. Resposta curta**

Por que compartilhar uma skill com o time sem rodar evals primeiro é um problema?

---

## Bloco 7 — Tarefas Agendadas, Dispatch e Extensões

**Q30. Múltipla escolha**

O que acontece se o computador estiver desligado no horário de uma scheduled task?

a) A tarefa é cancelada permanentemente
b) Claude executa a tarefa em um servidor remoto e salva o resultado quando você voltar
c) Claude aguarda até o computador estar ligado e executa assim que possível, notificando o atraso
d) A tarefa é reagendada automaticamente para o próximo horário disponível

---

**Q31. Verdadeiro ou falso**

Dispatch permite iniciar tarefas Cowork pelo celular mesmo com o computador desligado.

---

**Q32. Múltipla escolha**

Para que tipo de ferramenta Claude in Chrome é a solução recomendada?

a) Ferramentas com connector oficial configurado
b) Ferramentas que têm API pública disponível
c) Ferramentas que vivem no browser e não têm connector — dashboards internos, portais com login
d) Ferramentas do Microsoft 365

---

**Q33. Múltipla escolha**

Qual é a heurística correta para decidir entre usar Cowork e usar Claude dentro de um app M365?

a) Use Cowork para documentos Word. Use M365 para planilhas Excel
b) Use Cowork quando o trabalho puxa de muitas fontes e termina em um deliverable. Use M365 quando você está refinando um arquivo que já existe
c) Use M365 para tarefas simples. Use Cowork para tarefas complexas
d) Não há diferença — escolha o que for mais conveniente

---

**Q34. Resposta curta**

Descreva um fluxo de trabalho real que usa Cowork e Claude no M365 de forma complementar.

---

## Bloco 8 — Segurança e Compartilhamento

**Q35. Múltipla escolha**

Qual é a ação de maior impacto para trabalhar com segurança no Cowork?

a) Sempre usar o modo Ask before acting
b) Usar uma pasta de trabalho dedicada e específica para cada tarefa
c) Nunca conectar mais de dois connectors simultaneamente
d) Revisar o gabarito de cada ação antes de aprovar

---

**Q36. Verdadeiro ou falso**

Cowork é adequado para workflows regulados que precisam de audit trail completo.

---

**Q37. Múltipla escolha**

Um usuário escreve o prompt: "Limpe os arquivos antigos da pasta do cliente e avise o time no Slack." Qual é o problema com esse prompt do ponto de vista de segurança?

a) O prompt está muito longo
b) "Limpe" e "avise" são verbos destrutivos e de ação externa sem especificação do escopo — Claude pode interpretar de formas não intencionadas
c) O Slack não é um connector suportado
d) Claude não consegue acessar pastas de clientes

---

**Q38. Múltipla escolha**

Como plugins são distribuídos em uma organização Enterprise?

a) Cada usuário instala manualmente a partir de um link compartilhado
b) Um admin publica no marketplace privado da organização e define o nível de instalação — available, default, required ou hidden
c) Plugins são instalados automaticamente para todos quando criados por qualquer usuário
d) Plugins precisam ser aprovados pela Anthropic antes de serem distribuídos internamente

---

**Q39. Associação**

Associe cada nível de instalação de plugin ao seu comportamento:

A. Available — 1. Instalado e permanente — não pode ser desativado
B. Installed by default — 2. Aparece no Directory — instalação opcional
C. Required — 3. Já instalado — pode ser desativado
D. Hidden — 4. No marketplace mas não visível no Directory

---

**Q40. Resposta curta**

Cite três boas práticas para manter um plugin compartilhado saudável ao longo do tempo.

---

# Gabarito comentado

**Q1 — b)**
Chat é turno a turno — você pergunta, Claude responde, você pergunta de novo. Cowork é uma sessão de trabalho onde Claude recebe uma delegação, planeja, executa múltiplos passos e entrega um resultado concreto salvo no seu computador.

**Q2 — c)**
Code é o modo para trabalho dentro de um repositório — editar arquivos de código, rodar testes, fazer commits. Chat é para conversa e exploração. Cowork é para knowledge workers que trabalham com documentos, emails e ferramentas de produtividade.

**Q3 — Falso**
Cowork requer plano pago — Pro, Max, Team ou Enterprise. No plano gratuito o seletor de modo não exibe Cowork.

**Q4 — b)**
Os três padrões são: multi-etapa (vários passos encadeados), baseada em arquivos reais (inputs e outputs são arquivos concretos) e multi-tool (atravessa múltiplos apps e sistemas). Tarefas que se encaixam em um ou mais desses padrões são boas candidatas para Cowork.

**Q5**
No Chat, Claude produz texto na janela de conversa — você copia, formata e salva manualmente. No Cowork, Claude lê os arquivos existentes na pasta de trabalho, produz o documento no formato correto e salva de volta na pasta. O deliverable é o arquivo, não a resposta no chat.

**Q6 — b)**
A pasta de trabalho é o perímetro de acesso do Claude — o que ele pode ler, editar, criar e deletar. Escolher uma pasta muito ampla é o equivalente a dar acesso irrestrito a todo o seu sistema de arquivos.

**Q7 — Falso**
Claude não faz login em ferramentas por você. Você precisa estar autenticado no site antes — Claude opera dentro da sessão que você já abriu no browser.

**Q8 — b)**
No modo Ask before acting, Claude pausa e pede aprovação antes de ações que afetam o mundo externo — enviar email, postar mensagem, compartilhar arquivo. Leitura de arquivos e planejamento não requerem aprovação.

**Q9 — c)**
Claude sempre pede confirmação antes de deletar arquivos permanentemente, independente do modo de permissão configurado. Esse prompt não pode ser ignorado ou pulado.

**Q10**
Qualquer duas das seguintes: criar uma pasta dedicada para a tarefa em vez de usar uma pasta genérica, incluir apenas os arquivos que a tarefa precisa, fazer backup de arquivos insubstituíveis antes de começar, testar workflows novos em cópias dos dados antes de apontar para dados reais.

**Q11 — b)**
Os três elementos são: entrega (o que deve ser produzido — formato e tamanho específicos), inputs (onde o contexto está — pasta, canal, período, aplicação) e nuances (o que Claude não conseguiria inferir sozinho — audiência, tom, restrições específicas).

**Q12 — Falso**
No Chat, iterar com follow-ups funciona porque a conversa é o produto. No Cowork, a entrega é o produto — cada rodada de correção depois que Claude já trabalhou é mais cara do que ter especificado no prompt inicial. Mais trabalho no prompt significa menos vai-e-vem depois.

**Q13 — b)**
As perguntas de clarificação fecham gaps de contexto antes de Claude começar. No Cowork, Claude executa uma sequência de passos autonomamente — ambiguidades não resolvidas antes do início se tornam erros no meio da execução.

**Q14 — c)**
Usar Queue para redirecionar Claude durante a execução é mais eficiente do que esperar terminar e recomeçar. O custo de um redirecionamento no meio da tarefa é menor do que o custo de refazer um deliverable completo.

**Q15**
Três coisas a verificar: se o deliverable atende o objetivo real do prompt (Claude pode produzir algo sutilmente diferente do que foi pedido), se os fatos estão corretos (pedir a Claude que identifique as fontes e verificar você mesmo), e se há informações que parecem inventadas (datas, nomes ou citações que não podem ser rastreadas a um input são sinais de alerta).

**Q16 — Associação correta:**
A. Global instructions → 3. Quem você é e como você trabalha
B. Projects → 1. O contexto de um stream de trabalho específico
C. Skills → 2. Como um processo específico deve ser executado
D. Plugins → 4. A expertise do seu papel ou área

**Q17 — Falso**
Global instructions se aplicam a todas as tarefas Cowork — dentro e fora de projects. São o contexto base que calibra cada interação ao seu papel e preferências.

**Q18 — b)**
Uma skill é um playbook para um processo específico. Um plugin bundla várias skills em torno de um job ou função — incluindo os connectors e subagents de que dependem.

**Q19 — b)**
A progressão recomendada é: Global instructions (contexto base) → Projects (contexto de stream de trabalho) → Skills (processos específicos) → Plugins (expertise bundlada para compartilhar). Cada camada constrói sobre a anterior.

**Q20**
Começar sem skill e observar onde você corrige Claude repetidamente produz um SKILL.md focado no que realmente importa — não no que você acha que deveria importar. Skills criadas do zero tendem a ser genéricas demais para fazer diferença real.

**Q21 — b)**
SKILL.md é o runbook da skill — descreve o que ela faz, quando deve ser ativada e como executar o processo. É o único componente obrigatório. Os outros (assets, references, scripts) são incluídos conforme a necessidade do processo.

**Q22 — Falso**
Scripts são opcionais. Muitas skills funcionam bem com apenas um SKILL.md. Scripts são incluídos apenas quando partes do processo precisam acontecer exatamente igual toda vez — cálculos, formatações, comparações estruturadas.

**Q23 — b)**
Claude identifica automaticamente quando uma tarefa corresponde a uma skill instalada e a carrega. O usuário também pode invocar explicitamente pelo nome quando quiser garantir que a skill específica seja usada.

**Q24 — b)**
Exemplos reais de outputs anteriores são o que ensina Claude o que "bom" significa para aquele processo específico. Descrições genéricas não têm o mesmo efeito — Claude já tenta produzir bons outputs por padrão. O que a referência adiciona é o padrão específico do seu time.

**Q25 — b)**
Os dois formatos são: processo end-to-end (skills sequenciais que cobrem um fluxo completo de trabalho) e toolkit da função (skills mais usadas pelo time bundladas juntas, sem dependência entre elas).

**Q26 — Verdadeiro**
Após instalar um plugin do marketplace, o usuário pode customizá-lo via Customize → Plugins → [Nome] → Customize. Claude adapta as skills do plugin ao contexto específico do time.

**Q27 — b)**
Um eval é uma comparação lado a lado entre o output com a skill ativa e o output sem a skill ativa, avaliada em linguagem natural. O segundo output é o baseline — mostra o que Claude faria sem a skill. Não requer habilidade técnica — apenas julgamento sobre qual output você enviaria.

**Q28 — c)**
O critério correto é que os casos que importam passem significativamente melhor do que o baseline. Evals perfeitos não são o objetivo — e esperar por eles atrasaria o compartilhamento de skills que já estão prontas para uso.

**Q29**
Uma skill que funciona bem para quem a criou pode falhar para um colega que faz a mesma solicitação de forma ligeiramente diferente, com inputs diferentes, ou em um edge case não testado. Quem usa a skill pela primeira vez não tem o contexto de como contornar problemas — e não vai saber por que a skill falhou.

**Q30 — c)**
Claude aguarda até o computador estar ligado e Claude estar aberto, executa a tarefa assim que possível e notifica que houve atraso. A tarefa não é cancelada nem executada remotamente.

**Q31 — Falso**
Dispatch requer que o desktop esteja ligado, desbloqueado e com Cowork aberto. Se o computador estiver desligado quando a tarefa for enviada pelo celular, Claude aguarda até o desktop estar disponível.

**Q32 — c)**
Claude in Chrome é a solução para ferramentas que vivem no browser e não têm connector — dashboards internos, portais de fornecedores, sistemas com login. Para ferramentas com connector oficial, o connector é a forma recomendada de integração.

**Q33 — b)**
Use Cowork quando o trabalho puxa de muitas fontes e termina em um deliverable novo. Use Claude dentro do M365 quando você está refinando um arquivo que já existe — editando em place e carregando contexto entre apps.

**Q34**
Exemplo válido: Cowork puxa dados de Slack, email e Drive para construir o primeiro draft de um relatório mensal e salva como Word na pasta de trabalho. Você abre o arquivo no Word, usa Claude dentro do app para refinar a introdução e ajustar o tom, e pede a Claude para construir os charts no Excel com os dados do relatório.

**Q35 — b)**
A pasta de trabalho dedicada é a ação de maior impacto porque define o perímetro de tudo que Claude pode alcançar. Sem ela, qualquer erro de escopo pode afetar arquivos que não deveriam ser tocados.

**Q36 — Falso**
Cowork não captura atividade em audit logs, Compliance API ou data exports. Para workflows regulados que precisam de rastreabilidade completa, Cowork não é a ferramenta adequada.

**Q37 — b)**
"Limpe" pode ser interpretado como arquivar, mover ou deletar. "Avise" pode significar rascunhar ou enviar. Verbos destrutivos e de ação externa sem escopo definido deixam margem para Claude tomar ações não intencionadas. O prompt correto especifica: "mova para a pasta Arquivo" e "rascunhe uma mensagem no Slack — não envie."

**Q38 — b)**
Em organizações Enterprise, um admin publica o plugin no marketplace privado e define como ele chega para os usuários — available (opcional), installed by default (já instalado, pode desativar), required (permanente) ou hidden (staging ou acesso restrito).

**Q39 — Associação correta:**
A. Available → 2. Aparece no Directory — instalação opcional
B. Installed by default → 3. Já instalado — pode ser desativado
C. Required → 1. Instalado e permanente — não pode ser desativado
D. Hidden → 4. No marketplace mas não visível no Directory

**Q40**
Qualquer três das seguintes: ter um owner nomeado por plugin, rodar evals antes de cada publicação de atualização, usar nomes específicos para evitar colisões no Directory, fazer revisão trimestral do que está instalado e sendo usado, aposentar skills e plugins que ninguém usa.

03-cowork/quiz.md

# quiz.md — Introduction to Claude Cowork

## Instruções

Responda cada questão antes de consultar o gabarito.
O objetivo não é acertar tudo — é identificar o que ainda não está consolidado.

---

## Bloco 1 — Fundamentos do Cowork

**Q1. Múltipla escolha**

Qual é a principal diferença entre Chat e Cowork?

a) Chat é mais rápido porque usa um modelo menor
b) Chat é turno a turno. Cowork é uma sessão de trabalho onde Claude planeja, executa e entrega um resultado concreto
c) Cowork só funciona com arquivos do Microsoft 365
d) Chat não tem acesso a ferramentas externas

---

**Q2. Múltipla escolha**

Qual dos três modos abaixo é o correto para um desenvolvedor que quer construir software dentro de um repositório?

a) Chat
b) Cowork
c) Code
d) Qualquer um dos três — são equivalentes

---

**Q3. Verdadeiro ou falso**

Cowork pode ser usado no plano gratuito do Claude.

---

**Q4. Múltipla escolha**

Quais são os três padrões de trabalho que indicam que uma tarefa é boa candidata para Cowork?

a) Rápida, simples e baseada em texto
b) Multi-etapa, baseada em arquivos reais e multi-tool
c) Criativa, exploratória e conversacional
d) Automatizada, agendada e sem supervisão

---

**Q5. Resposta curta**

Qual é a diferença prática entre usar Chat e usar Cowork para produzir um documento?

---

## Bloco 2 — Setup e Configuração

**Q6. Múltipla escolha**

Por que a escolha da pasta de trabalho é a decisão de setup mais importante no Cowork?

a) Porque Claude só consegue ler arquivos .docx e .xlsx
b) Porque a pasta define o limite do que Claude pode ler, escrever e deletar
c) Porque Claude precisa de uma pasta para armazenar seu histórico de conversas
d) Porque pastas maiores aumentam a velocidade de processamento

---

**Q7. Verdadeiro ou falso**

Claude pode fazer login em ferramentas e portais por você quando Claude in Chrome está ativo.

---

**Q8. Múltipla escolha**

Qual é o comportamento correto do modo Ask before acting?

a) Claude executa todas as ações sem pausar
b) Claude pausa e pede aprovação antes de cada ação que toca o mundo externo — enviar, postar, compartilhar
c) Claude pede aprovação antes de ler qualquer arquivo
d) Claude nunca executa comandos — apenas sugere

---

**Q9. Múltipla escolha**

Em qual situação Claude sempre pede confirmação, independente do modo de permissão configurado?

a) Antes de ler um arquivo PDF
b) Antes de acessar um connector
c) Antes de deletar um arquivo permanentemente
d) Antes de criar um novo documento

---

**Q10. Resposta curta**

Cite duas boas práticas para escolher e configurar a pasta de trabalho no Cowork.

---

## Bloco 3 — Prompts e Execução de Tarefas

**Q11. Múltipla escolha**

Quais são os três elementos de um bom prompt Cowork?

a) Tom, estilo e tamanho
b) Entrega, inputs e nuances
c) Modelo, temperatura e contexto
d) Pergunta, resposta esperada e formato

---

**Q12. Verdadeiro ou falso**

No Cowork, a melhor estratégia é começar com um prompt curto e iterar com follow-ups, igual ao Chat.

---

**Q13. Múltipla escolha**

Para que servem as perguntas de clarificação que Claude faz antes de começar uma tarefa?

a) Para testar se o usuário entendeu o prompt
b) Para fechar gaps de contexto antes de Claude começar — evitando erros durante a execução
c) Para confirmar as permissões de acesso aos connectors
d) Para escolher qual modelo será usado na tarefa

---

**Q14. Múltipla escolha**

Um usuário percebe que Claude está usando a fonte de dados errada no meio de uma tarefa. Qual é a ação recomendada?

a) Esperar Claude terminar e pedir para refazer do zero
b) Cancelar a tarefa, reescrever o prompt completamente e recomeçar
c) Usar Queue para redirecionar Claude enquanto a tarefa ainda está rodando
d) Aceitar o resultado e corrigir manualmente depois

---

**Q15. Resposta curta**

Como você deve revisar um deliverable produzido pelo Cowork? Cite três coisas que devem ser verificadas.

---

## Bloco 4 — Os Quatro Building Blocks

**Q16. Associação**

Associe cada building block ao que ele ensina ao Claude:

A. Global instructions — 1. O contexto de um stream de trabalho específico
B. Projects — 2. Como um processo específico deve ser executado
C. Skills — 3. Quem você é e como você trabalha
D. Plugins — 4. A expertise do seu papel ou área

---

**Q17. Verdadeiro ou falso**

Global instructions se aplicam apenas às tarefas dentro de um project específico.

---

**Q18. Múltipla escolha**

Qual é a diferença entre uma skill e um plugin?

a) Uma skill é para uso pessoal. Um plugin é para uso empresarial
b) Uma skill é um playbook para um processo específico. Um plugin bundla várias skills em torno de um job ou função
c) Skills são criadas pela Anthropic. Plugins são criados pelos usuários
d) Não há diferença prática — são nomes diferentes para o mesmo conceito

---

**Q19. Múltipla escolha**

Qual é a progressão recomendada para construir e compartilhar workflows no Cowork?

a) Plugin → Skill → Global instructions
b) Global instructions → Projects → Skills → Plugins
c) Skills → Plugin → Global instructions → Projects
d) Qualquer ordem — os building blocks são independentes

---

**Q20. Resposta curta**

Por que é recomendado começar a usar Cowork sem Skills e construí-las a partir de correções reais?

---

## Bloco 5 — Skills

**Q21. Múltipla escolha**

O que é o arquivo SKILL.md dentro de uma skill?

a) Um script de código que Claude executa automaticamente
b) O runbook da skill — descreve o que ela faz, quando usar e como executar
c) Um arquivo de configuração de permissões
d) O histórico de execuções anteriores da skill

---

**Q22. Verdadeiro ou falso**

Para criar uma skill eficaz, é obrigatório incluir scripts de código além do SKILL.md.

---

**Q23. Múltipla escolha**

Como Claude decide quando usar uma skill instalada?

a) O usuário deve sempre invocar a skill pelo nome
b) Claude identifica automaticamente quando a tarefa corresponde a uma skill instalada e a carrega
c) Skills são carregadas em todas as tarefas, independente da relevância
d) O usuário configura quais skills são ativadas para cada tarefa manualmente

---

**Q24. Múltipla escolha**

Qual dos itens abaixo tem MAIS valor como referência dentro de uma skill?

a) Uma descrição genérica de como um bom output deve ser
b) Exemplos reais de outputs anteriores que representam o padrão esperado
c) Links para documentação externa sobre o processo
d) Uma lista de palavras-chave que Claude deve usar

---

## Bloco 6 — Plugins e Evals

**Q25. Múltipla escolha**

Quais são os dois formatos de plugin?

a) Pessoal e empresarial
b) Processo end-to-end e toolkit da função
c) Automático e manual
d) Local e cloud

---

**Q26. Verdadeiro ou falso**

Ao instalar um plugin do marketplace da Anthropic, o usuário pode editar as skills dentro do plugin para adequar ao contexto do time.

---

**Q27. Múltipla escolha**

O que é um eval no contexto de skills do Cowork?

a) Um teste técnico de performance que mede a velocidade de execução da skill
b) Uma comparação lado a lado entre o output com a skill ativa e sem a skill ativa, avaliada em linguagem natural
c) Um processo de certificação que a Anthropic realiza antes de publicar uma skill
d) Um relatório automático gerado pelo Cowork após cada execução de skill

---

**Q28. Múltipla escolha**

Qual é o critério correto para considerar uma skill pronta para compartilhar?

a) Evals perfeitos em todos os casos testados
b) Aprovação de um administrador da organização
c) Os casos que importam passam significativamente melhor do que o baseline
d) A skill foi usada pelo menos 10 vezes pelo criador

---

**Q29. Resposta curta**

Por que compartilhar uma skill com o time sem rodar evals primeiro é um problema?

---

## Bloco 7 — Tarefas Agendadas, Dispatch e Extensões

**Q30. Múltipla escolha**

O que acontece se o computador estiver desligado no horário de uma scheduled task?

a) A tarefa é cancelada permanentemente
b) Claude executa a tarefa em um servidor remoto e salva o resultado quando você voltar
c) Claude aguarda até o computador estar ligado e executa assim que possível, notificando o atraso
d) A tarefa é reagendada automaticamente para o próximo horário disponível

---

**Q31. Verdadeiro ou falso**

Dispatch permite iniciar tarefas Cowork pelo celular mesmo com o computador desligado.

---

**Q32. Múltipla escolha**

Para que tipo de ferramenta Claude in Chrome é a solução recomendada?

a) Ferramentas com connector oficial configurado
b) Ferramentas que têm API pública disponível
c) Ferramentas que vivem no browser e não têm connector — dashboards internos, portais com login
d) Ferramentas do Microsoft 365

---

**Q33. Múltipla escolha**

Qual é a heurística correta para decidir entre usar Cowork e usar Claude dentro de um app M365?

a) Use Cowork para documentos Word. Use M365 para planilhas Excel
b) Use Cowork quando o trabalho puxa de muitas fontes e termina em um deliverable. Use M365 quando você está refinando um arquivo que já existe
c) Use M365 para tarefas simples. Use Cowork para tarefas complexas
d) Não há diferença — escolha o que for mais conveniente

---

**Q34. Resposta curta**

Descreva um fluxo de trabalho real que usa Cowork e Claude no M365 de forma complementar.

---

## Bloco 8 — Segurança e Compartilhamento

**Q35. Múltipla escolha**

Qual é a ação de maior impacto para trabalhar com segurança no Cowork?

a) Sempre usar o modo Ask before acting
b) Usar uma pasta de trabalho dedicada e específica para cada tarefa
c) Nunca conectar mais de dois connectors simultaneamente
d) Revisar o plano de cada ação antes de aprovar

---

**Q36. Verdadeiro ou falso**

Cowork é adequado para workflows regulados que precisam de audit trail completo.

---

**Q37. Múltipla escolha**

Um usuário escreve o prompt: "Limpe os arquivos antigos da pasta do cliente e avise o time no Slack." Qual é o problema com esse prompt do ponto de vista de segurança?

a) O prompt está muito longo
b) "Limpe" e "avise" são verbos destrutivos e de ação externa sem especificação do escopo — Claude pode interpretar de formas não intencionadas
c) O Slack não é um connector suportado
d) Claude não consegue acessar pastas de clientes

---

**Q38. Múltipla escolha**

Como plugins são distribuídos em uma organização Enterprise?

a) Cada usuário instala manualmente a partir de um link compartilhado
b) Um admin publica no marketplace privado da organização e define o nível de instalação — available, default, required ou hidden
c) Plugins são instalados automaticamente para todos quando criados por qualquer usuário
d) Plugins precisam ser aprovados pela Anthropic antes de serem distribuídos internamente

---

**Q39. Associação**

Associe cada nível de instalação de plugin ao seu comportamento:

A. Available — 1. Instalado e permanente — não pode ser desativado
B. Installed by default — 2. Aparece no Directory — instalação opcional
C. Required — 3. Já instalado — pode ser desativado
D. Hidden — 4. No marketplace mas não visível no Directory

---

**Q40. Resposta curta**

Cite três boas práticas para manter um plugin compartilhado saudável ao longo do tempo.

---

## 🎓 Questões oficiais do curso

Estas questões são extraídas diretamente do quiz oficial do curso Introduction to Claude Cowork da Anthropic Academy.

---

**QO1. Múltipla escolha**

Which of these tasks is the best fit for Cowork?

a) Brainstorming names for a new project with Claude
b) Summarizing a single PDF you've uploaded into the chat
c) Reading a folder of last month's meeting notes and saving a one-page summary back into it
d) Fixing a bug in your team's codebase and running the tests

---

**QO2. Múltipla escolha**

When you connect a working folder in Cowork, what can Claude do with it?

a) Read the files in it, but not make any changes
b) See file names only, not their contents
c) Access every folder on your computer from that point on
d) Read and write files in that folder (and it asks before deleting)

---

**QO3. Múltipla escolha**

A good Cowork prompt typically names which three things?

a) The deliverable you want, the inputs to use, and any nuance like audience or format
b) Your name, your team, and your deadline
c) The model, the temperature, and the token limit
d) A greeting, the question, and a thank-you

---

**QO4. Múltipla escolha**

Claude is partway through a task when you realize it's working from the wrong template. What's the best next step?

a) Wait for it to finish, then start over in a new conversation
b) Tell Claude now and direct it to the right template
c) Close the app to stop the task
d) You can't change direction once a task has started

---

**QO5. Múltipla escolha**

In the default permission mode, which of these actions will Claude pause and ask you to confirm before taking?

a) Reading a file in your connected folder
b) Searching a SharePoint site via the M365 connector
c) Sending a Slack message it drafted
d) Showing you its plan for a task

---

**QO6. Múltipla escolha**

What's the main difference between global instructions and project instructions in Cowork?

a) Global instructions apply to every Cowork session; project instructions apply only inside that project
b) Global instructions are set by your admin; project instructions are set by you
c) Global instructions are permanent; project instructions reset every session
d) There's no difference — they're two names for the same setting

---

**QO7. Múltipla escolha**

What needs to be true for a scheduled task to run at its set time?

a) You're in the conversation watching it
b) Nothing — scheduled tasks run in the cloud regardless
c) You're on an Enterprise plan
d) The Claude desktop app is open and your computer is awake

---

**QO8. Múltipla escolha**

Which statement best describes the relationship between skills and plugins?

a) They're two names for the same thing
b) Skills work in Cowork; plugins only work in Claude Code
c) A plugin bundles skills together so they can be installed in one package
d) Plugins are built by Anthropic; skills are built by users

---

**QO9. Múltipla escolha**

What does Claude in Chrome add to Cowork?

a) It lets Claude write and run code in the browser
b) It lets Claude read and act on web pages in your browser
c) It's required before you can run any Cowork task
d) It replaces the need for connectors entirely

---

**QO10. Múltipla escolha**

What's the recommended habit before you send, publish, or act on something Claude produced in Cowork?

a) Review it yourself — Claude accelerates the work, but you own the judgment
b) Ask Claude whether it's correct
c) Run it through a second Cowork session to double-check
d) Nothing extra — Cowork outputs are ready to ship as-is

---

## Gabarito comentado

**Q1 — b)**
Chat é turno a turno — você pergunta, Claude responde, você pergunta de novo. Cowork é uma sessão de trabalho onde Claude recebe uma delegação, planeja, executa múltiplos passos e entrega um resultado concreto salvo no seu computador.

**Q2 — c)**
Code é o modo para trabalho dentro de um repositório. Chat é para conversa e exploração. Cowork é para knowledge workers que trabalham com documentos, emails e ferramentas de produtividade.

**Q3 — Falso**
Cowork requer plano pago — Pro, Max, Team ou Enterprise.

**Q4 — b)**
Os três padrões são: multi-etapa, baseada em arquivos reais e multi-tool.

**Q5**
No Chat, Claude produz texto na janela de conversa — você copia, formata e salva manualmente. No Cowork, Claude lê os arquivos existentes, produz o documento no formato correto e salva de volta na pasta.

**Q6 — b)**
A pasta define o perímetro de acesso do Claude — o que ele pode ler, editar, criar e deletar.

**Q7 — Falso**
Claude não faz login por você. Você precisa estar autenticado no site antes.

**Q8 — b)**
No modo Ask before acting, Claude pausa antes de ações que afetam o mundo externo — enviar, postar, compartilhar.

**Q9 — c)**
Claude sempre pede confirmação antes de deletar arquivos permanentemente, independente do modo configurado.

**Q10**
Qualquer duas: criar pasta dedicada, incluir apenas arquivos necessários, fazer backup de arquivos insubstituíveis, testar em cópias antes de dados reais.

**Q11 — b)**
Os três elementos são: entrega, inputs e nuances.

**Q12 — Falso**
No Cowork a entrega é o produto — mais trabalho no prompt significa menos vai-e-vem depois.

**Q13 — b)**
As perguntas fecham gaps de contexto antes de Claude começar.

**Q14 — c)**
Usar Queue para redirecionar durante a execução é mais eficiente do que esperar e recomeçar.

**Q15**
Verificar se atende o objetivo real, se os fatos estão corretos e se há informações que parecem inventadas.

**Q16 — Associação correta:**
A → 3, B → 1, C → 2, D → 4

**Q17 — Falso**
Global instructions se aplicam a todas as tarefas Cowork — dentro e fora de projects.

**Q18 — b)**
Uma skill é um playbook para um processo específico. Um plugin bundla várias skills em torno de um job ou função.

**Q19 — b)**
A progressão recomendada é: Global instructions → Projects → Skills → Plugins.

**Q20**
Começar sem skill e observar correções reais produz um SKILL.md focado no que realmente importa.

**Q21 — b)**
SKILL.md é o runbook da skill — o único componente obrigatório.

**Q22 — Falso**
Scripts são opcionais. Muitas skills funcionam bem apenas com SKILL.md.

**Q23 — b)**
Claude identifica automaticamente quando uma tarefa corresponde a uma skill instalada.

**Q24 — b)**
Exemplos reais de outputs anteriores ensinam Claude o que "bom" significa para aquele processo específico.

**Q25 — b)**
Os dois formatos são: processo end-to-end e toolkit da função.

**Q26 — Verdadeiro**
O usuário pode customizar plugins instalados via Customize → Plugins → [Nome] → Customize.

**Q27 — b)**
Um eval é uma comparação lado a lado — com skill vs. sem skill — avaliada em linguagem natural.

**Q28 — c)**
O critério é que os casos que importam passem significativamente melhor do que o baseline.

**Q29**
Uma skill que funciona para o criador pode falhar para um colega com inputs ou phrasing ligeiramente diferentes. Quem usa pela primeira vez não tem contexto para contornar falhas.

**Q30 — c)**
Claude aguarda até o computador estar ligado, executa assim que possível e notifica o atraso.

**Q31 — Falso**
Dispatch requer desktop ligado, desbloqueado e com Cowork aberto.

**Q32 — c)**
Claude in Chrome é para ferramentas no browser sem connector — dashboards internos, portais com login.

**Q33 — b)**
Use Cowork para construir a partir de muitas fontes. Use M365 para refinar um arquivo que já existe.

**Q34**
Exemplo válido: Cowork constrói o primeiro draft de um relatório a partir de Slack, email e Drive e salva como Word. Você abre no Word e refina com Claude dentro do app.

**Q35 — b)**
A pasta dedicada define o perímetro de tudo que Claude pode alcançar.

**Q36 — Falso**
Cowork não captura atividade em audit logs ou Compliance API.

**Q37 — b)**
"Limpe" e "avise" são verbos sem escopo definido — Claude pode interpretar de formas não intencionadas.

**Q38 — b)**
Um admin publica no marketplace privado e define o nível de instalação.

**Q39 — Associação correta:**
A → 2, B → 3, C → 1, D → 4

**Q40**
Qualquer três: owner nomeado, evals antes de cada publicação, nomes específicos, revisão trimestral, aposentar o que ninguém usa.

---

## 🎓 Gabarito — Questões oficiais do curso

**QO1 — c)**
Ler uma pasta de notas de reunião e salvar um resumo de volta nela é multi-etapa, baseada em arquivos reais e produz um deliverable concreto — o padrão exato do Cowork. Brainstorming é Chat. Resumir um único PDF é Chat. Corrigir bug é Code.

**QO2 — d)**
Claude pode ler e escrever arquivos na pasta conectada. A única exceção é deleção permanente — Claude sempre pede confirmação antes.

**QO3 — a)**
Os três elementos são: a entrega que você quer, os inputs a usar e qualquer nuance como audiência ou formato.

**QO4 — b)**
Diga a Claude agora e direcione para o template correto. Cowork é construído para correções de curso — o custo de um redirecionamento no meio da tarefa é baixo.

**QO5 — c)**
Enviar uma mensagem no Slack é uma ação que toca o mundo externo. No modo padrão, Claude pausa e pede confirmação antes de enviar, postar ou compartilhar.

**QO6 — a)**
Global instructions se aplicam a todas as sessões Cowork. Project instructions se aplicam apenas dentro daquele project específico.

**QO7 — d)**
O Claude Desktop precisa estar aberto e o computador precisa estar acordado. Scheduled tasks não rodam na cloud — rodam no seu desktop.

**QO8 — c)**
Um plugin bundla skills juntas para que possam ser instaladas em um único pacote. Skills e plugins não são a mesma coisa, e a distinção de quem os cria não é o diferencial principal.

**QO9 — b)**
Claude in Chrome permite que Claude leia e aja em páginas web no seu browser — a ponte para ferramentas sem connector.

**QO10 — a)**
Revisar você mesmo antes de enviar, publicar ou agir. Claude acelera o trabalho, mas o julgamento final é seu.