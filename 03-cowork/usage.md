03-cowork/usage.md

# usage.md — Introduction to Claude Cowork

## 1. Requisitos e acesso

Cowork requer plano pago — Pro, Max, Team ou Enterprise.

Para acessar:

1. Instale o Claude Desktop em claude.com/download
2. Abra o app e faça login
3. Localize o seletor de modo no canto superior direito
4. Selecione Cowork

Se Cowork não aparecer no seletor, verifique se o plano é pago e se o app está atualizado.

---

## 2. Setup inicial

### Passo 1 — Escolha a pasta de trabalho

Clique em Work in a project na barra de prompt e selecione uma pasta no seu computador.

Boas práticas para a pasta:

| Faça | Não faça |
|---|---|
| Crie uma pasta específica para o projeto | Aponte para Documents, Downloads ou Desktop |
| Inclua apenas os arquivos que a tarefa precisa | Dê acesso a arquivos irrelevantes |
| Faça backup de arquivos insubstituíveis antes | Assuma que Claude não vai deletar nada |
| Teste workflows novos em cópias primeiro | Rode a primeira vez em dados de produção |

### Passo 2 — Conecte os apps

Acesse Customize e ative os connectors relevantes para o seu trabalho.

Connectors mais comuns para começar:

| Connector | Para que serve |
|---|---|
| Gmail ou Outlook (M365) | Contexto de emails, rascunhar respostas, encontrar threads |
| Slack ou Teams (M365) | Buscar histórico de canais, sintetizar discussões |
| Google Drive ou SharePoint | Acessar documentos que não estão na máquina local |
| Notion, Asana, Linear | Consultar tarefas e projetos |

### Passo 3 — Configure as permissões

| Modo | Quando usar |
|---|---|
| Ask before acting | Padrão — recomendado para ferramentas novas ou tarefas críticas |
| Act without asking | Apenas quando você está supervisionando ativamente e confia nos arquivos e sites |

---

## 3. Escrevendo um bom prompt Cowork

Um prompt Cowork eficaz tem três partes:

**1. Nome a entrega**
O que deve ser produzido — formato e tamanho específicos.
"Um memo de uma página", "uma slide para o QBR", "uma lista ranqueada com notas por candidato."

**2. Nome os inputs**
Qual pasta, quais canais, qual período, qual aplicação.
"Os PDFs de calls com analistas na pasta Q3 Competitive Review e o memo do trimestre passado como referência de formato."

**3. Nome as nuances**
O que Claude não conseguiria inferir sozinho.
"Para o exec team no offsite de liderança — lidere com a recomendação e sinalize qualquer coisa que não conseguimos verificar."

Exemplo completo:

Escreva um memo de quatro páginas sobre os movimentos competitivos do Q3. Leia os PDFs de calls com analistas e o memo do trimestre passado na pasta Q3 Competitive Review. Use o template do board memo do Q2 como referência de formato. O memo é para o exec team no offsite de liderança — lidere com a recomendação e sinalize qualquer coisa que não conseguimos verificar.

---

## 4. Durante a execução da tarefa

### Respondendo às perguntas de clarificação

Claude faz perguntas antes de começar para fechar gaps de contexto. A maioria apresenta opções — clique na que se encaixa. Se nenhuma se encaixar, responda com suas próprias palavras.

Responda de forma específica. "O FINAL.docx" é melhor do que "qualquer um dos dois."

### Acompanhando o progresso

Claude exibe o plano e o progresso na aba Progress. Ao ver o plano:

- O plano faz sentido?
- Os passos estão na ordem certa?
- Está usando as fontes certas?

Redirecione antes de Claude terminar se algo estiver errado — não espere o resultado para corrigir.

### Steering mid-task

Se Claude estiver indo na direção errada, interrompa. Clique em Queue para enviar uma instrução enquanto a tarefa ainda está rodando.

Se o problema for estrutural — fonte errada, abordagem errada — pare a tarefa, refine o prompt e recomece com o que aprendeu.

---

## 5. Revisando o deliverable

Revise o resultado como você revisaria o trabalho de um colega competente mas que não conhece o contexto todo.

| O que verificar | Por que importa |
|---|---|
| Atende o objetivo real? | Claude pode produzir algo sutilmente diferente do que você pediu |
| Os fatos estão corretos? | Peça a Claude que identifique os docs de onde puxou — verifique você mesmo |
| Algo parece inventado? | Data, nome ou citação que você não consegue rastrear a um input é um sinal de alerta |

Se o draft estiver majoritariamente correto, diga a Claude o que mudar em vez de recomeçar do zero. Claude lembra a conversa e edita mais rápido do que regenera.

Se o draft estiver errado em algo estrutural, o prompt estava faltando o contexto estrutural. Aponte o novo contexto e peça os ajustes.

---

## 6. Global instructions e Projects

### Global instructions

Escreva um bloco de instruções que se aplica a todas as tarefas Cowork.

O que incluir:

- Seu papel e função
- Tom e formato preferidos
- Preferências de output
- O que Claude nunca deve fazer

Como configurar: Customize → Global instructions

### Projects

Use Projects para streams de trabalho recorrentes com contexto compartilhado.

Dentro de um project, Claude trabalha como alguém já dentro do time — com acesso aos arquivos, histórico e decisões relevantes.

Quando criar um project:

| Situação | Usar project |
|---|---|
| Trabalho recorrente com o mesmo contexto | ✅ |
| Cliente ou conta específica | ✅ |
| Tarefa pontual sem continuidade | ❌ |

---

## 7. Construindo uma Skill

### Com Claude

Inicie uma nova conversa em Cowork e diga:

Quero construir uma skill para [processo recorrente]. Me guie pelo que você precisa saber.

Claude vai perguntar sobre o que a skill deve fazer, quando deve ser ativada, como é um bom output e quais recursos usar. Responda com exemplos reais — templates, outputs anteriores, referências concretas.

### Estrutura da pasta de skill

A skill é uma pasta. O que vai dentro depende do processo:

| Arquivo | Obrigatório | Função |
|---|---|---|
| SKILL.md | ✅ Sempre | Instruções — o que fazer, quando usar, como executar |
| Assets | Quando necessário | Templates, logos, fontes, slide masters |
| References | Quando necessário | Exemplos de bom output, style guides |
| Scripts | Quando necessário | Código para partes que devem rodar igual toda vez |

### Atualizando uma skill

Diga a Claude o que mudar:

Adicione um passo que sinaliza qualquer deal acima de $100K que escorregou dois estágios — isso sempre importa.

Claude atualiza a skill em place.

---

## 8. Rodando Evals

Evals são o teste de qualidade antes de compartilhar uma skill com o time.

### Como rodar

Skill-creator gera dois ou mais prompts realistas e produz para cada um:
- Output com a skill ativa
- Output sem a skill ativa (baseline)

Para cada par, responda:

1. Qual versão eu enviaria?
2. O que está faltando ou errado na versão com skill?

Escreva feedback específico:

Bom: "O tom está formal demais — use linguagem mais direta."
Ruim: "Não ficou certo."

### Ciclo de iteração

Feedback → Claude revisa a skill → Rodar os mesmos prompts novamente.

Mude uma coisa por vez. A maioria das skills fica pronta após uma ou duas rodadas.

O critério não é evals perfeitos — é que os casos que importam passem significativamente melhor do que o baseline.

---

## 9. Instalando e Customizando Plugins

### Instalando do marketplace

Customize → Plugins → Browse → Install → Aprovar os connectors do plugin.

As skills do plugin ficam disponíveis imediatamente.

### Customizando um plugin instalado

Customize → Plugins → [Nome do plugin] → Customize

Uma nova tarefa Cowork abre. Forneça contexto específico:

Aqui estão nossos últimos três NDAs com redlines. Atualize a skill /nda-triage neste plugin para que o formato e o tom correspondam a esses.

Claude adapta o plugin em place.

### Construindo um plugin do zero

Trabalhe com Cowork para bundlar as skills do workflow. Claude empacota as skills, inclui os connectors necessários e prepara para instalação.

---

## 10. Tarefas Agendadas

### Configurando com /schedule

Opção 1 — Do zero:

/schedule

Descreva a tarefa e a cadência. Claude drafta um prompt para você revisar e aceitar.

Opção 2 — A partir de uma tarefa existente:
Execute a tarefa uma vez, confirme que o output está correto, depois use /schedule para transformar em recorrente.

### Boas práticas para scheduled tasks

- Configure para draft primeiro — revise antes de ativar envio automático
- Teste em cópias dos dados antes de apontar para dados de produção
- Mantenha o computador ligado e Claude aberto no horário agendado

---

## 11. Dispatch

Para iniciar tarefas Cowork pelo celular:

1. Abra o app Claude no celular
2. Envie a tarefa pelo app
3. A tarefa roda no seu desktop
4. Você recebe push notification quando termina

Requisitos: desktop ligado, desbloqueado e com Cowork aberto.

---

## 12. Claude in Chrome

### Setup

Instale a extensão Claude in Chrome no Chrome. Veja Get started with Claude in Chrome para instruções atualizadas.

### Uso com Cowork

Você não precisa gerenciar Claude in Chrome separadamente. No prompt do Cowork, descreva a tarefa normalmente — Claude delega automaticamente os passos de browser para Claude in Chrome e usa os resultados para construir o deliverable.

Exemplo:

Abra o dashboard de saúde de clientes no Chrome, puxe todas as contas em amarelo ou vermelho, e para cada uma puxe os últimos 30 dias de atividade da pasta do cliente no Drive e threads recentes no #customer-success no Slack. Construa um resumo de uma página que eu possa revisar antes da minha call de sexta.

### Cuidados

- Você precisa estar logado no site — Claude não faz login por você
- Seja deliberado sobre quais sites você dá acesso ao Claude
- Revise as ações antes de aprovar em sites sensíveis

---

## 13. Claude para Microsoft 365

### Instalação

Instale o add-in Claude para o app M365 que você usa mais. Veja Work across Excel, PowerPoint, and Word para setup e disponibilidade por plano.

Claude for Outlook é um beta separado com listing próprio.

Se add-ins são gerenciados pelo seu time de TI, consulte antes de instalar.

### Moves mais úteis por app

Excel:
Puxe os actuals da aba Q3, compare com o plano Q3 no mesmo workbook, e escreva o comentário de variância na coluna F ao lado de cada linha.

PowerPoint:
Pegue a análise que acabei de fazer no Excel e transforme em um deck de três slides para o QBR, usando nosso template de deck.

Word:
Rascunhe o executive summary baseado no corpo deste memo e nos dados de fonte referenciados no apêndice.

Outlook:
Encontre 30 minutos com o time antes de quinta. Rascunhe o convite com os participantes.

---

## 14. Trabalhando com segurança

### Setup preventivo

| Ação | Por que importa |
|---|---|
| Use pasta dedicada, não catch-all | Limita o que Claude pode alcançar |
| Faça backup de arquivos insubstituíveis | Claude pede confirmação antes de deletar, mas confirmações podem ser clicadas por engano |
| Teste em cópias primeiro | Valide o comportamento antes de apontar para dados reais |

### Prompts seguros

| Faça | Não faça |
|---|---|
| "Remova a seção do draft, mas mantenha o arquivo" | "Corte a seção" — ambíguo |
| "Apenas os 3 arquivos mais recentes" | "Os arquivos desta pasta" — escopo aberto |
| "Rascunhe apenas — não envie" | "Envie o email" sem revisar primeiro |

### Três verificações durante a execução

1. Leia o plano antes de Claude começar — redirecione se algo estiver errado
2. Observe padrões inesperados — se Claude estiver tocando arquivos ou sites que você não mencionou, pare a tarefa
3. Leia os prompts de confirmação com atenção — não clique por reflexo

### Quando Cowork não é a ferramenta certa

- Workflows regulados que precisam de audit trail
- Qualquer coisa que você não confiaria a um colega sem supervisão
- Dados pessoais altamente sensíveis fora do limite aprovado pelo seu time de TI

---

## 15. Compartilhando plugins com o time

### Hand-off para o marketplace da organização

Leve o plugin para quem gerencia o marketplace da sua org — team lead, enablement ou TI. Informe para quem é e como deve ser instalado.

### Boas práticas de manutenção

| Prática | Detalhe |
|---|---|
| Um owner por plugin | Pessoa nomeada que revisa mudanças e decide quando atualizar ou aposentar |
| Evals antes de cada publicação | Se os casos que importam não passarem, não publique |
| Nomes específicos | "sales-customer-renewal-prep" em vez de "meeting-prep" |
| Revisão trimestral | O que está instalado, o que está sendo usado, o que ficou obsoleto |

