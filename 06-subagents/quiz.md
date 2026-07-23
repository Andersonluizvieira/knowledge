Status do 06-subagents:

concepts.md ✅
usage.md ✅
insights.md ✅
quiz.md ⬜ Próximo
quiz_eng.md ⬜ Pendente

---

06-subagents/quiz.md

# quiz.md — Introduction to Subagents

## Instruções

Responda cada questão antes de consultar o gabarito.
O objetivo não é acertar tudo — é identificar o que ainda não está consolidado.

---

## Bloco 1 — Fundamentos de Subagents

**Q1. Múltipla escolha**

O que é um subagent no Claude Code?

a) Um modelo Claude diferente que roda em paralelo com o modelo principal
b) Um assistente especializado que roda em sua própria janela de contexto isolada, executa uma tarefa e retorna apenas um resumo ao thread principal
c) Uma skill com permissões expandidas que pode modificar arquivos
d) Um hook que dispara automaticamente quando o contexto principal está cheio

---

**Q2. Múltipla escolha**

O que acontece com o contexto do subagent quando ele termina?

a) É salvo em .claude/agents/ para referência futura
b) É mesclado ao contexto do thread principal
c) É descartado — apenas o resumo volta ao thread principal
d) É compactado e armazenado para a próxima sessão

---

**Q3. Verdadeiro ou falso**

Subagents são úteis principalmente porque têm mais conhecimento especializado do que o thread principal do Claude Code.

---

**Q4. Múltipla escolha**

Quais dois inputs um subagent recebe quando é lançado?

a) O histórico completo da conversa principal e uma lista de arquivos do projeto
b) Um system prompt do arquivo de configuração e uma task description escrita pelo agente principal
c) O CLAUDE.md do projeto e o prompt original do usuário
d) Uma lista de ferramentas disponíveis e o contexto compactado da sessão atual

---

**Q5. Resposta curta**

Qual é o principal tradeoff ao usar subagents em vez de manter o trabalho no thread principal?

---

## Bloco 2 — Subagents Built-in e Custom

**Q6. Múltipla escolha**

Qual subagent built-in é mais adequado para investigar rapidamente como autenticação funciona em um codebase desconhecido?

a) General purpose
b) Plan
c) Explore
d) Não há subagent built-in adequado para isso — é necessário criar um custom

---

**Q7. Múltipla escolha**

Onde fica o arquivo de configuração de um project-level custom subagent?

a) ~/.claude/agents/
b) .claude/skills/
c) .claude/agents/
d) .claude/settings/

---

**Q8. Verdadeiro ou falso**

Ao criar um subagent via /agents, você pode deixar Claude gerar o nome, descrição e system prompt com base em uma descrição do que você quer que o subagent faça.

---

**Q9. Múltipla escolha**

Qual campo do frontmatter do subagent controla quando Claude decide lançá-lo automaticamente?

a) name
b) tools
c) model
d) description

---

**Q10. Múltipla escolha**

Um desenvolvedor quer que o subagent de code review seja sugerido automaticamente após grandes mudanças de código. Qual modificação na descrição alcança isso?

a) Adicionar "automatic: true" ao frontmatter
b) Adicionar "proactively" à descrição: "Proactively suggest running this agent after major code changes"
c) Mover o subagent de project-level para user-level
d) Adicionar um hook PostToolUse que lança o subagent após edições

---

## Bloco 3 — Descrições e Input Prompts

**Q11. Múltipla escolha**

Além de controlar quando o subagent é ativado, qual é o segundo papel da descrição?

a) Define o modelo Claude que o subagent usa
b) Molda o input prompt que o agente principal escreve para o subagent quando o lança
c) Determina quais ferramentas o subagent pode acessar
d) Especifica o formato de output que o subagent deve seguir

---

**Q12. Múltipla escolha**

Uma descrição de subagent diz: "You must tell the agent precisely which files you want it to review." Qual é o efeito dessa instrução?

a) Restringe o subagent a apenas os arquivos mencionados pelo usuário
b) Faz o agente principal escrever um input prompt mais específico, listando os arquivos reais a revisar
c) Adiciona uma etapa de confirmação antes do subagent iniciar
d) Não tem efeito — a descrição é usada apenas para trigger, não para moldar o input

---

**Q13. Verdadeiro ou falso**

A descrição de um subagent pode incluir exemplos de conversas para ajudar Claude a entender quando delegar trabalho para esse subagent.

---

**Q14. Resposta curta**

Por que a descrição do subagent é mais importante do que parece à primeira vista?

---

## Bloco 4 — Output Format e Obstacle Reporting

**Q15. Múltipla escolha**

Qual é o principal benefício de definir um output format estruturado no system prompt do subagent?

a) Permite que o subagent use ferramentas adicionais não listadas no frontmatter
b) Cria pontos naturais de parada e previne runs muito longos — o subagent sabe que terminou quando preencheu cada seção
c) Aumenta a velocidade de execução do subagent
d) Permite que o subagent se comunique diretamente com outros subagents

---

**Q16. Verdadeiro ou falso**

Um subagent sem output format definido sempre termina quando conclui a tarefa principal, independente de quanto contexto acumulou.

---

**Q17. Múltipla escolha**

Por que incluir uma seção "Obstacles Encountered" no output format do subagent é importante?

a) É obrigatório pela Anthropic para todos os subagents em produção
b) Garante que workarounds, configurações especiais e problemas descobertos pelo subagent apareçam no resumo — evitando que o thread principal redescubra os mesmos problemas
c) Permite que o subagent solicite ferramentas adicionais durante a execução
d) É necessário apenas para subagents que modificam arquivos

---

**Q18. Múltipla escolha**

Um subagent de research descobre que um comando precisa de uma flag especial para funcionar corretamente, mas não inclui essa informação no resumo. O que acontece?

a) Claude Code automaticamente documenta isso no CLAUDE.md
b) O thread principal vai redescobrir o mesmo problema por conta própria, desperdiçando tempo e tokens
c) O próximo subagent lançado recebe essa informação automaticamente
d) O hook PostToolUse captura e salva essa informação

---

## Bloco 5 — Limitação de Ferramentas

**Q19. Associação**

Associe cada tipo de subagent ao conjunto correto de ferramentas:

A. Research / read-only — 1. Bash, Edit, Glob, Grep, Read, Write
B. Code reviewer — 2. Glob, Grep, Read
C. Styling / modificação de código — 3. Bash, Glob, Grep, Read

---

**Q20. Verdadeiro ou falso**

Dar acesso a todas as ferramentas para um subagent por conveniência é uma prática recomendada — o subagent vai usar apenas o que precisa.

---

**Q21. Múltipla escolha**

Um code reviewer subagent precisa de acesso ao Bash. Por quê?

a) Para compilar o código e verificar se há erros de build
b) Para rodar git diff e ver as mudanças recentes
c) Para executar os testes e verificar se passam
d) Para instalar dependências necessárias para a review

---

## Bloco 6 — Quando usar e quando não usar

**Q22. Múltipla escolha**

Qual é a regra de decisão central para usar um subagent?

a) Use subagent quando a tarefa leva mais de 5 minutos para completar
b) Use subagent quando o trabalho intermediário NÃO importa para o thread principal — você só precisa do resultado final
c) Use subagent sempre que o contexto principal estiver acima de 50% de uso
d) Use subagent quando a tarefa envolve mais de 3 arquivos diferentes

---

**Q23. Múltipla escolha**

Por que code review funciona melhor com um subagent do que com o thread principal?

a) O subagent tem acesso a um modelo mais avançado para análise de código
b) O subagent vê o código em contexto separado — sem o histórico de como foi construído — aplicando critérios de review com perspectiva mais imparcial
c) O subagent pode modificar o código diretamente durante a review
d) O subagent tem acesso a bases de dados de vulnerabilidades de segurança

---

**Q24. Verdadeiro ou falso**

Um subagent descrito como "você é um especialista em Python" tem capacidades significativamente maiores do que o thread principal para tarefas de Python.

---

**Q25. Múltipla escolha**

Por que pipelines sequenciais de subagents frequentemente falham?

a) Claude Code tem um limite de 3 subagents por sessão
b) Cada subagent em sequência tem acesso a menos ferramentas do que o anterior
c) Quando cada etapa depende das descobertas da anterior, informação crítica se perde nas transferências entre subagents
d) Subagents sequenciais consomem o dobro de tokens por etapa

---

**Q26. Múltipla escolha**

Por que usar um subagent como test runner é um anti-padrão?

a) Subagents não têm acesso ao Bash para rodar testes
b) Quando testes falham, você precisa do output completo para diagnosticar — um subagent que retorna "tests failed" esconde a informação necessária
c) Testes rodam mais lentamente dentro de subagents
d) Subagents não podem acessar arquivos de teste

---

**Q27. Resposta curta**

Descreva um cenário onde usar um subagent claramente ajuda e um cenário onde claramente atrapalha. Explique o raciocínio para cada um.

---

## Bloco 7 — Casos de uso avançados

**Q28. Múltipla escolha**

Por que um subagent de copywriting com system prompt customizado produz resultados melhores do que pedir ao thread principal?

a) O subagent tem acesso a um banco de dados de textos de marketing
b) O system prompt padrão do Claude Code é otimizado para código técnico conciso — um system prompt customizado para copywriting remove essas instruções e substitui por foco em tom, audiência e estilo
c) O subagent de copywriting usa automaticamente o modelo Opus
d) O thread principal não consegue gerar texto de marketing por restrições de segurança

---

**Q29. Múltipla escolha**

Um subagent de styling é configurado para ler os arquivos de design system no início de cada sessão. Qual é a vantagem dessa abordagem?

a) Reduz o número de tool calls necessários durante a execução
b) O subagent já tem acesso aos tokens, variáveis e padrões do design system antes de qualquer tarefa — sem precisar de instrução explícita a cada solicitação
c) Permite que o subagent modifique os arquivos de design system automaticamente
d) Aumenta a velocidade de matching semântico com skills relacionadas

---

**Q30. Resposta curta**

Qual é a diferença entre um subagent project-level e um user-level? Quando usar cada um?

---

---

## Gabarito comentado

**Q1 — b)**
Um subagent é um assistente especializado que roda em sua própria janela de contexto isolada. Ele executa uma tarefa de forma independente e retorna apenas um resumo ao thread principal. Todo o trabalho intermediário fica isolado e é descartado quando o subagent termina.

**Q2 — c)**
Quando um subagent termina, toda a conversa é descartada. Apenas o resumo volta ao thread principal. Isso é intencional — é o que mantém o contexto principal limpo.

**Q3 — Falso**
Subagents não têm mais conhecimento especializado do que o thread principal. Claude já tem o conhecimento. O valor dos subagents está no isolamento de contexto — não na especialização. Criar subagents com base em "expertise" sem considerar o isolamento é o anti-padrão mais comum.

**Q4 — b)**
O subagent recebe um system prompt do arquivo de configuração (que define seu papel e comportamento) e uma task description escrita pelo agente principal com base no que você pediu.

**Q5**
O principal tradeoff é perda de visibilidade. Quando um subagent termina, toda a conversa é descartada — você não vê os arquivos lidos, as buscas feitas, os caminhos explorados. Você ganha contexto principal limpo, mas perde a capacidade de entender como o subagent chegou às suas conclusões.

**Q6 — c)**
O Explore subagent é otimizado para busca rápida e navegação em codebases — exatamente o caso de uso de investigar como autenticação funciona em código desconhecido.

**Q7 — c)**
Project-level subagents ficam em .claude/agents/ dentro do repositório. User-level subagents ficam em ~/.claude/agents/ e estão disponíveis em todos os projetos.

**Q8 — Verdadeiro**
Ao criar um subagent via /agents e selecionar Create new agent, você pode descrever o que quer que o subagent faça e Claude gera o nome, descrição e system prompt automaticamente.

**Q9 — d)**
A description é o campo que controla quando Claude decide lançar o subagent automaticamente. Os nomes e descrições de todos os subagents disponíveis são incluídos no system prompt do agente principal — é assim que ele decide qual subagent usar e quando.

**Q10 — b)**
Adicionar "proactively" à descrição faz Claude sugerir o subagent com mais frequência. "Proactively suggest running this agent after major code changes" é específico o suficiente para ser útil sem ser intrusivo.

**Q11 — b)**
A descrição molda o input prompt que o agente principal escreve para o subagent quando o lança. A descrição não controla apenas quando o subagent roda — ela influencia o que o subagent recebe como instrução inicial.

**Q12 — b)**
Incluir "You must tell the agent precisely which files you want it to review" na descrição faz o agente principal escrever um input prompt mais específico, listando os arquivos reais. Isso melhora significativamente a qualidade do trabalho do subagent.

**Q13 — Verdadeiro**
A descrição pode incluir exemplos de conversas para ajudar Claude a entender cenários específicos onde o subagent deve ser usado. Exemplos concretos melhoram a precisão do matching.

**Q14**
A descrição faz dois trabalhos: controla quando o subagent é ativado (trigger) e molda o input prompt que o agente principal escreve para o subagent (qualidade do input). Melhorar a descrição não é apenas sobre quando o subagent roda — é sobre a qualidade das instruções que ele recebe, o que afeta diretamente a qualidade do resultado.

**Q15 — b)**
Um output format estruturado cria pontos naturais de parada — o subagent sabe que terminou quando preencheu cada seção. Sem formato definido, subagents tendem a continuar pesquisando indefinidamente sem saber quando estão prontos.

**Q16 — Falso**
Sem output format definido, subagents tendem a continuar pesquisando além do necessário — sem um critério claro de quando estão prontos. O output format é o que cria esse critério.

**Q17 — b)**
A seção "Obstacles Encountered" garante que workarounds, configurações especiais e problemas descobertos pelo subagent apareçam no resumo. Sem ela, o thread principal vai redescobrir os mesmos problemas por conta própria, desperdiçando tempo e tokens.

**Q18 — b)**
Se o subagent não inclui a informação sobre a flag especial no resumo, o thread principal vai redescobrir o mesmo problema por conta própria. Isso é exatamente o tipo de informação que a seção "Obstacles Encountered" deve capturar.

**Q19 — Associação correta:**
A. Research / read-only → 2. Glob, Grep, Read
B. Code reviewer → 3. Bash, Glob, Grep, Read
C. Styling / modificação de código → 1. Bash, Edit, Glob, Grep, Read, Write

**Q20 — Falso**
Dar acesso a todas as ferramentas por conveniência elimina dois benefícios importantes: prevenção de efeitos colaterais não intencionais e clareza de papel. Um subagent de research com acesso a Edit e Write pode acidentalmente modificar arquivos. Definir ferramentas com cuidado é o que torna o papel do subagent previsível.

**Q21 — b)**
O code reviewer precisa de Bash para rodar git diff e ver as mudanças recentes. Sem isso, ele não consegue identificar quais arquivos foram modificados para revisar.

**Q22 — b)**
A regra de decisão central é: o trabalho intermediário importa para o thread principal? Se não — você só precisa do resultado — delegue para um subagent. Se sim — você precisa ver e reagir ao que está acontecendo — mantenha no thread principal.

**Q23 — b)**
O subagent vê o código em contexto separado — sem o histórico de como foi construído. O thread principal participou das decisões de implementação e tende a defender as escolhas que fez. O subagent revisor aplica critérios de review com perspectiva mais imparcial.

**Q24 — Falso**
Subagents que afirmam expertise não adicionam capacidade real. Claude já tem o conhecimento de Python — ou de qualquer outra tecnologia. Um subagent "especialista em Python" não faz nada que o thread principal não possa fazer diretamente.

**Q25 — c)**
Pipelines sequenciais falham quando cada etapa depende das descobertas da anterior. Informação crítica se perde nas transferências entre subagents. Bug fixing é o exemplo clássico — o que o segundo subagent precisa fazer depende do que o primeiro descobriu, e essa informação não sobrevive à transferência.

**Q26 — b)**
Quando testes falham, você precisa do output completo para diagnosticar o problema. Um subagent que retorna "tests failed" esconde exatamente a informação que você precisa, forçando você a criar scripts adicionais de debug para obter detalhes que teriam sido visíveis no output direto.

**Q27**
Cenário que ajuda: investigar onde autenticação é tratada em um codebase desconhecido. O thread principal precisa da resposta, não dos 15 arquivos lidos no caminho. O subagent Explore faz a exploração em seu contexto e retorna apenas a localização relevante — contexto principal permanece limpo.

Cenário que atrapalha: pipeline de três subagents para reproduzir, debuggar e corrigir um bug. Bug fixing é sequencialmente dependente — o que o segundo subagent precisa fazer depende do que o primeiro descobriu. Essa informação se perde na transferência, e o resultado é pior do que manter tudo no thread principal.

**Q28 — b)**
O system prompt padrão do Claude Code é otimizado para código técnico conciso — o que trabalha contra copywriting. Um subagent com system prompt focado em tom, audiência e estilo remove as instruções de coding e substitui por foco em escrita persuasiva. Não é apenas sobre o que você pede — é sobre o contexto base no qual o pedido é processado.

**Q29 — b)**
Um subagent que lê os arquivos de design system no início de cada sessão já tem acesso aos tokens, variáveis e padrões antes de qualquer tarefa. Isso é mais confiável do que instruir Claude a ler esses arquivos a cada solicitação — o subagent os carrega automaticamente como parte de sua inicialização.

**Q30**
Project-level subagents ficam em .claude/agents/ no repositório e estão disponíveis apenas no projeto atual. São compartilhados com o time via Git — qualquer pessoa que clonar o repo os recebe. Use para subagents específicos do projeto: code reviewer com os padrões do time, documentation generator com o formato da empresa.

User-level subagents ficam em ~/.claude/agents/ e estão disponíveis em todos os projetos na máquina. Use para subagents pessoais que você quer em qualquer projeto: seu estilo preferido de commit message, seu formato de PR description, seu checklist pessoal de review.