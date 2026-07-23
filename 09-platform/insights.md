09-platform/insights.md

# Claude Developer Platform — Insights

## A plataforma não é só acesso ao modelo

A distinção entre as três camadas — primitivos, infraestrutura, controles — não é marketing. Ela reflete uma progressão real de maturidade: você começa nos primitivos, descobre os limites quando escala, e passa a depender da infraestrutura e dos controles para operar em produção. Entender em qual camada você está evita buscar solução na camada errada.

## O loop manual ensina o que o managed agent esconde

Implementar o agent loop manualmente pelo menos uma vez — com o while, o switch de `stop_reason`, o empurrar de tool results de volta para messages — é necessário para entender o que managed agents fazem por você. Quem pula direto para managed agents sem entender o loop manual não sabe o que está delegando.

## Descrições de ferramentas são código, não documentação

A description de uma ferramenta não é um comentário para humanos. É a instrução que Claude lê para decidir se e quando chamar a ferramenta. Uma description vaga produz o mesmo problema que uma instrução ambígua para um desenvolvedor: comportamento imprevisível. Escrever descriptions com o mesmo cuidado que se escreve um system prompt é a diferença entre um agente que funciona e um que fica preso em loops ou ignora ferramentas disponíveis.

## `response.content` é sempre um array — sem exceções

A tentação de tratar a resposta como string é grande, especialmente em protótipos. O problema aparece quando Claude retorna múltiplos blocos — texto seguido de tool call, ou thinking seguido de texto. Iterar e verificar `block.type` não é burocracia: é o contrato da API.

## O modelo certo é o mais barato que você colocaria em produção

A lógica de seleção de modelo não é "qual é o melhor" — é "qual é o suficiente". Haiku resolve classificação, extração e roteamento com qualidade adequada a uma fração do custo de Opus. O erro mais comum é usar Opus por padrão porque parece mais seguro. A avaliação com exemplos reais antes de escrever código de produção não é opcional — é o que separa uma decisão de modelo de um chute.

## Extended thinking tem custo real — use com critério

Ativar thinking em tarefas simples não melhora a qualidade. Adiciona latência e tokens sem ganho. O sinal para usar thinking não é "a tarefa é importante" — é "a tarefa envolve trade-offs, múltiplos passos de raciocínio, ou comparação entre opções onde uma resposta direta seria superficial".

## Server tools mudam o modelo mental do agent loop

Com ferramentas customizadas, você executa a ferramenta e devolve o resultado. Com server tools, a Anthropic executa e o resultado já vem na resposta. Isso elimina o loop para esses casos — mas também significa que você não controla a execução. Para web search e code execution em sandbox, essa troca é quase sempre favorável. Para lógica de negócio proprietária, não é.

## MCP resolve manutenção, não integração inicial

Conectar a um servidor MCP não é mais simples do que escrever uma ferramenta customizada na primeira vez. O ganho de MCP é no longo prazo: quando o provedor atualiza a API dele, você não muda nada. Para integrações internas que você controla, ferramentas customizadas continuam sendo a escolha certa. MCP faz sentido quando o custo de manutenção de uma integração externa supera o custo de configurar o servidor.

## Contexto não é gratuito nem infinito — e os dois lados importam

O erro mais comum em agentes de longa duração é tratar o contexto como ilimitado até a requisição falhar. O segundo erro mais comum é focar só no tamanho e ignorar o custo. Você paga por tokens de entrada em cada chamada. Um system prompt de 4.000 tokens chamado 100 vezes por hora é 400.000 tokens de entrada por hora — só de system prompt. Prompt caching existe para esse problema específico.

## Just-in-time context é uma decisão de arquitetura, não um recurso da API

Dos quatro padrões de gerenciamento de contexto, just-in-time é o único que não tem nada especial na API. É uma escolha de design: não carregar o livro inteiro no system prompt, expor ferramentas de lookup, deixar o agente buscar o que precisa. Essa decisão precisa ser tomada antes de escrever código — refatorar um agente que carrega tudo upfront é trabalhoso.

## Managed agents são a delegação do loop, não do controle

Usar managed agents não significa abrir mão de controle sobre o que o agente faz. Você ainda define o agente, o ambiente, as ferramentas e as permissões. O que você delega é a execução do loop, o gerenciamento do sandbox e a resiliência a falhas de rede. A distinção importa: managed agents para tarefas longas e com estado, loop manual para tarefas onde você precisa inspecionar cada passo.

## Abrir o stream antes do kickoff não é detalhe de implementação

É uma restrição do protocolo: o stream só entrega eventos que ocorrem após sua abertura. Enviar o kickoff antes de abrir o stream significa perder eventos — possivelmente incluindo a resposta completa. Em produção, isso produz sessões que parecem travar sem motivo aparente.

## Skills e tools resolvem problemas diferentes — misturá-los produz soluções erradas

A pergunta "devo usar uma tool ou uma skill?" tem resposta clara: se o problema é acessar dados ou executar uma ação, é tool. Se o problema é ensinar Claude a seguir um procedimento específico — seu formato, seu checklist, seu padrão de saída — é skill. Usar tool quando o problema é de procedimento produz código desnecessário. Usar skill quando o problema é de integração produz um agente que não consegue acessar o que precisa.

## Claude Code é mais útil com arquivos já estruturados

Um stub com assinaturas de função e tipos definidos produz código melhor do que um arquivo vazio com uma descrição em comentário. Claude Code lê a estrutura existente e preenche a implementação. O padrão "stub + prompt com arquivo, padrão e estado final" é mais confiável do que "descrever tudo do zero".