10-api/insights.md

# Building with the Claude API — Insights

## O curso mais longo da trilha cobre o que os outros apenas introduzem

Este curso repete temas de módulos anteriores — tool use, MCP, agent loop, extended thinking — mas com implementação real em código. A diferença é que aqui você vê o mecanismo completo: o JSON Schema sendo construído, o loop sendo implementado, o stop_reason sendo verificado. Quem fez os módulos anteriores vai reconhecer os conceitos; quem não fez vai precisar de mais atenção nos notebooks.

## Prompt evaluation não é opcional em produção

O curso trata avaliação de prompts como etapa obrigatória, não como refinamento opcional. A razão é concreta: usuários reais fornecem inputs que o desenvolvedor nunca testou. Um prompt que funciona em 10 exemplos manuais pode quebrar no 11º. O pipeline de eval — dataset → grader → score → iteração — é o que separa um prompt de desenvolvimento de um prompt de produção.

O insight prático: começar com `num_cases=2` e `max_concurrent_tasks=1` para iterar rápido. Só aumentar quando o prompt estiver estável.

## A description da ferramenta é mais importante que a implementação

Uma ferramenta com implementação perfeita e description vaga vai ser usada incorretamente. Claude lê a description para decidir quando e como chamar a ferramenta — não o código. Escrever descriptions com o mesmo cuidado que se escreve um system prompt não é exagero. Inclua: o que a ferramenta faz, quando deve ser usada, o que retorna, e qualquer restrição relevante.

## `response.content` é sempre um array — mesmo quando parece que não deveria ser

Em protótipos simples, `response.content[0].text` funciona. Em produção, Claude pode retornar múltiplos blocos — texto seguido de tool call, thinking seguido de texto, múltiplas tool calls em paralelo. Iterar e verificar `block.type` não é burocracia defensiva: é o contrato da API.

## O loop de tool use tem uma ordem que não pode ser violada

A sequência é: receber resposta com `tool_use` → executar ferramenta → adicionar resposta do assistente ao histórico → adicionar resultado da ferramenta como mensagem `user` → enviar tudo de volta. Inverter a ordem ou esquecer de incluir `response.content` completo (não só o texto) no histórico quebra o contexto e produz erros difíceis de diagnosticar.

## Chunking ruim destrói um pipeline RAG funcionalmente correto

Um sistema RAG pode ter embeddings perfeitos, busca por similaridade correta e prompt bem construído — e ainda assim retornar respostas erradas se o chunking for inadequado. O exemplo do curso é direto: "bugs" em um documento de pesquisa médica e "bugs" em um documento de engenharia de software vão para chunks diferentes se a estratégia for por seção, mas podem acabar no mesmo chunk se a estratégia for por tamanho fixo sem overlap suficiente.

A decisão de chunking precisa ser tomada com conhecimento do tipo de documento. Não existe padrão universal.

## BM25 não substitui busca semântica — complementa

Busca semântica encontra conteúdo conceitualmente relacionado. BM25 encontra termos exatos. Para IDs de incidente, códigos de erro, nomes técnicos específicos, a busca semântica pode retornar seções "relacionadas" que não contêm o termo procurado. BM25 garante que termos raros e específicos sejam encontrados onde aparecem. O Retriever com RRF combina os dois sem precisar escolher.

## Prompt caching tem custo de invalidação que precisa ser planejado

O cache é invalidado por qualquer mudança — um caractere, uma vírgula, uma quebra de linha. Em sistemas onde o system prompt muda por usuário ou por sessão, caching não ajuda. O ganho real é em aplicações onde o system prompt e os schemas de ferramentas são idênticos em centenas de chamadas por hora. Calcular o custo antes de implementar: `tokens_do_system_prompt × chamadas_por_hora × custo_por_token`.

## Extended thinking e temperature são mutuamente exclusivos — e isso não é óbvio

A documentação menciona, mas é fácil esquecer quando se adiciona thinking a uma função `chat` que já passa temperature. O erro não é sempre imediato — dependendo da versão do SDK, pode falhar silenciosamente ou retornar resultado inesperado. Criar uma função separada para chamadas com thinking é mais seguro do que adicionar um parâmetro à função existente.

## Code execution começa com slate limpo em cada execução

Cada vez que Claude executa código no container, o ambiente é reiniciado. Variáveis, imports e dados da execução anterior não existem. O curso documenta isso explicitamente no prompt enviado ao modelo — e é necessário: sem essa instrução, Claude pode tentar usar variáveis de execuções anteriores e falhar.

## Workflows são mais confiáveis que agentes — e isso é uma escolha de design, não limitação

O curso é explícito: preferir workflows onde possível. A flexibilidade dos agentes tem custo — taxa de sucesso menor, comportamento menos previsível, avaliação mais difícil. Para a maioria das aplicações em produção, um workflow bem projetado supera um agente genérico em confiabilidade.

O sinal para usar agente em vez de workflow: quando você genuinamente não consegue antecipar os passos necessários para completar a tarefa. Se consegue escrever os passos, escreva um workflow.

## Ferramentas abstratas produzem agentes mais capazes

Claude Code usa `bash`, `read`, `write`, `edit` — não `refactor_python_function` ou `install_npm_package`. Ferramentas genéricas e combináveis permitem que Claude resolva problemas que os desenvolvedores nunca anteciparam. Ferramentas hiper-especializadas limitam o agente ao que foi explicitamente planejado.

A pergunta útil ao projetar ferramentas para agentes: "Claude consegue combinar essas ferramentas para resolver algo que eu não previ?"

## Environment inspection é o que separa agentes que funcionam de agentes que parecem funcionar

Um agente que executa ações sem verificar os resultados está operando às cegas. Claude Code lê arquivos antes de modificar. Computer Use recebe screenshot após cada ação. Sem esse feedback, o agente não tem como saber se a ação funcionou, se o estado mudou como esperado, ou se precisa corrigir o curso.

Ao projetar agentes, a pergunta obrigatória é: "Como Claude vai saber se essa ação funcionou?"

## MCP em produção resolve manutenção, não complexidade inicial

Conectar a um servidor MCP pela primeira vez não é mais simples do que escrever uma ferramenta customizada. O ganho é no longo prazo: quando o provedor atualiza a API, você não muda nada. Para integrações internas que você controla e mantém, ferramentas customizadas continuam sendo mais diretas. MCP faz sentido quando o custo de manutenção de uma integração externa supera o custo de configurar o servidor.

## O PromptEvaluator do curso é um sistema completo reutilizável

A classe `PromptEvaluator` nos notebooks não é apenas um exercício — é um sistema de avaliação funcional com geração de dataset em duas etapas, grading com critérios obrigatórios, concorrência via ThreadPoolExecutor e relatório HTML. Vale manter como referência para qualquer projeto que precise de avaliação sistemática de prompts.