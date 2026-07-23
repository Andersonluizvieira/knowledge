03-cowork/insights.md

# insights.md — Introduction to Claude Cowork

## 1. Mudanças de mentalidade

### Delegar não é o mesmo que perguntar

A maioria das pessoas chega ao Cowork com o reflexo do Chat — faz uma pergunta, vê o que volta, faz outra. Esse padrão funciona no Cowork, mas subutiliza completamente o que ele foi construído para fazer.

A mudança real é passar de "o que Claude acha sobre isso" para "Claude, faça isso por mim." São interações fundamentalmente diferentes. Uma é consulta. A outra é delegação.

Cowork só entrega seu valor máximo quando você para de iterar em cima de respostas e começa a descrever resultados.

---

### O prompt mais longo no início economiza tempo no final

Quem vem do Chat tende a começar com prompts curtos e iterar. No Chat isso funciona porque a conversa é o produto. No Cowork a entrega é o produto — e cada rodada de "na verdade, também quero..." depois que Claude já trabalhou é mais cara do que ter especificado isso no início.

O trade-off é real: mais trabalho no prompt, menos vai-e-vem depois. Para tarefas que levam tempo para executar, esse trade-off quase sempre vale.

---

### A pasta de trabalho é uma decisão de segurança, não só de organização

A maioria das pessoas escolhe a pasta de trabalho por conveniência — a pasta onde os arquivos já estão. Mas a pasta define o limite do que Claude pode alcançar, editar e deletar.

Apontar Claude para uma pasta genérica como Documents é o equivalente a dar a um colega novo acesso irrestrito a tudo que você já produziu. Criar uma pasta específica para a tarefa não é burocracia — é controle.

---

### Steering mid-task é uma feature, não uma interrupção

O reflexo natural é esperar Claude terminar e então corrigir. Isso vem do Chat, onde interromper uma resposta não faz muito sentido.

No Cowork, interromper cedo é quase sempre melhor do que corrigir depois. O custo de um redirecionamento no meio da tarefa é baixo. O custo de recomeçar depois que Claude produziu um deliverable inteiro na direção errada é alto.

Ler o plano antes de Claude começar e usar Queue durante a execução não são passos opcionais — são onde você recupera o controle antes de precisar dele.

---

## 2. O que o material sugere que vai importar na prática

### Global instructions são subestimadas por quem começa

A maioria das pessoas configura os connectors e começa a usar Cowork sem escrever nenhuma global instruction. O resultado é que Claude começa cada tarefa sem saber quem você é, qual é o seu papel, ou como você prefere que o trabalho seja feito.

Cinco frases de global instructions — papel, tom, formato preferido, o que nunca fazer — mudam o ponto de partida de cada tarefa. É o investimento com maior retorno por palavra no Cowork.

---

### A progressão natural é correção → skill → plugin

Skills são mais fáceis de construir do que parecem. A maioria começa como um SKILL.md — um arquivo de texto que descreve um processo. Claude ajuda a escrever esse arquivo a partir de uma conversa.

O padrão recomendado é começar sem skill, observar onde você corrige Claude repetidamente, e documentar essas correções como skill. O plugin vem depois — quando a skill funciona bem o suficiente para compartilhar com o time.

Pular essa progressão — tentar criar um plugin antes de ter uma skill testada em uso real — produz plugins frágeis que ninguém usa.

---

### Evals são uma comparação lado a lado, não um processo técnico

Para cada prompt de teste, skill-creator produz dois outputs: com a skill ativa e sem a skill ativa. Você lê os dois e diz qual enviaria — e o que mudaria no que não enviaria.

Qualquer pessoa que consegue dizer "eu enviaria esse, não esse" consegue rodar um eval. O valor está em ter esse processo formalizado antes de compartilhar com o time.

---

### Claude in Chrome expande o alcance do Cowork para qualquer coisa no browser

Dashboards internos, portais de fornecedores, sistemas da empresa sem API — qualquer coisa que você consegue ver no browser, Claude consegue ler e agir sobre via Claude in Chrome.

Na prática, isso resolve o problema mais comum de quem começa a usar Cowork: "minha ferramenta não tem connector." Claude in Chrome é a ponte para esses casos.

---

### A distinção Cowork vs. M365 é sobre onde o trabalho está

Se você está construindo algo novo a partir de múltiplas fontes, use Cowork. Se você está refinando algo que já existe em um arquivo Office, use Claude dentro do app.

Na maioria dos fluxos reais, você usa os dois — Cowork constrói o primeiro draft, você abre no app e refina com Claude dentro do documento. Os dois se complementam, não competem.

---

## 3. O que funciona melhor do que parece

### Responder as perguntas de clarificação com especificidade

Claude faz perguntas antes de começar para fechar gaps. Respostas específicas às perguntas de clarificação são onde você recupera o controle sobre o output antes de Claude começar.

"O FINAL.docx" em vez de "qualquer um" é a diferença entre Claude usar a versão certa ou a versão errada como referência de formato.

---

### Testar scheduled tasks em cópias antes de apontar para dados reais

Scheduled tasks rodam quando você não está olhando. Rodar uma vez em cópia, revisar o output, confirmar que está correto — e só então apontar para os dados reais — é o padrão que evita surpresas.

---

### Usar Dispatch para capturar tarefas fora do horário de trabalho

O caso de uso mais valioso do Dispatch é o que acontece fora da frente do computador — uma ideia no caminho para casa, uma tarefa que surge durante uma reunião, algo que você quer que Claude faça enquanto você dorme.

Dispatch não substitui o trabalho na mesa. Ele captura o trabalho que você perderia se não tivesse como iniciar remotamente.

---

## 4. O que funciona pior do que parece

### Apontar Claude para uma pasta grande sem orientação

Cowork é bom em trabalhar com o contexto que você fornece. Não é bom em descobrir qual contexto é relevante dentro de uma pasta com centenas de arquivos sem orientação.

"Leia tudo na pasta Projects e me diga o que é relevante" produz resultados piores do que "leia os três arquivos de briefing na subpasta Q3 Client Reviews." Especificidade nos inputs é tão importante quanto especificidade na entrega.

---

### Usar Act without asking para tarefas novas

Act without asking é para quando você já conhece o comportamento da tarefa e confia nos arquivos e sites envolvidos. Usar para uma tarefa nova porque parece mais rápido é o caminho mais curto para uma ação que você não pretendia aprovar.

---

### Compartilhar uma skill sem rodar evals primeiro

Uma skill que funciona bem para você pode falhar para um colega que faz a mesma solicitação de forma ligeiramente diferente ou em um edge case que você nunca encontrou.

Evals não são burocracia — são o que separa "funciona para mim" de "funciona para o time."