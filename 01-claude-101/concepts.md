# concepts.md — Claude 101

---

## 1. O que é Claude

### Modelo de linguagem

Claude é um modelo de linguagem de grande escala (*Large Language Model* — LLM) desenvolvido pela Anthropic.

Um LLM é um sistema treinado em grandes volumes de texto para aprender padrões de linguagem. A partir desse treinamento, o modelo consegue compreender instruções, responder perguntas, analisar informações e gerar conteúdo em linguagem natural.

Claude não executa código internamente por padrão, não acessa a internet por conta própria e não possui memória entre sessões. O que ele faz é processar o texto que recebe e gerar o texto mais adequado como resposta.

---

### Modelo vs. plataforma

Essa distinção é fundamental e frequentemente ignorada por iniciantes.

**Claude** é o modelo — o sistema de inteligência artificial em si, resultado do processo de treinamento da Anthropic.

**Claude.ai** é a plataforma — a interface web e o conjunto de funcionalidades construídas sobre o modelo.

**API da Anthropic** é o acesso direto ao modelo — sem interface, sem funcionalidades adicionais, apenas o modelo respondendo a requisições.

| | Claude (modelo) | Claude.ai (plataforma) | API |
|---|---|---|---|
| O que é | Sistema de IA | Interface + recursos | Acesso programático |
| Quem usa | — | Usuários finais | Desenvolvedores |
| Artifacts | Não nativo | ✅ | Não nativo |
| Projects | Não nativo | ✅ | Não nativo |
| Skills | Não nativo | ✅ | Não nativo |
| Connectors | Não nativo | ✅ | Configurável |

Funcionalidades como Artifacts, Skills, Connectors e Projects são recursos da plataforma Claude.ai, não capacidades isoladas do modelo em estado bruto. O modelo pode ser acessado sem nenhuma dessas funcionalidades — via API, por exemplo — e ainda assim ser plenamente funcional para geração de texto.

---

### Como Claude processa informação

Claude opera em um ciclo simples:

```
Entrada (prompt) → Processamento → Saída (resposta)
```

O modelo não raciocina como um humano. Ele gera respostas token a token, com base em padrões aprendidos durante o treinamento e no contexto fornecido na conversa.

Isso tem implicações práticas:
- A qualidade da entrada influencia diretamente a qualidade da saída
- Claude não "sabe" o que o usuário quer — ele infere a partir do que foi escrito
- Instruções ambíguas produzem respostas ambíguas

---

## 2. Fundamentos da interação

### O que é um prompt

Prompt é a entrada enviada ao Claude. Pode ser uma instrução, uma pergunta, um contexto, um exemplo ou qualquer combinação desses elementos.

Um prompt tem componentes que podem ser combinados conforme a necessidade:

| Componente | Descrição | Exemplo |
|---|---|---|
| Instrução | O que Claude deve fazer | *Resuma o texto abaixo* |
| Contexto | Informação de apoio | *O texto é um relatório financeiro* |
| Formato | Como a resposta deve ser estruturada | *Retorne em tópicos* |
| Restrição | O que Claude não deve fazer | *Não inclua jargão técnico* |
| Persona | Como Claude deve se comportar | *Responda como um analista sênior* |
| Exemplo | Modelo de resposta esperada | *Veja o exemplo abaixo* |

Nem todos os componentes são necessários em todo prompt. A escolha depende da complexidade da tarefa.

---

### Contexto e janela de contexto

**Contexto** é tudo que Claude considera ao gerar uma resposta: o histórico da conversa, as instruções recebidas e qualquer informação fornecida pelo usuário.

**Janela de contexto** é o limite de informação que Claude consegue processar de uma vez. Esse limite é medido em tokens — unidades de texto que correspondem aproximadamente a partes de palavras.

Implicações práticas da janela de contexto:

- Conversas longas podem fazer com que informações anteriores percam relevância
- Documentos muito extensos podem ultrapassar o limite ou reduzir a qualidade da análise
- O modelo não prioriza automaticamente o que é mais importante — ele processa o que está presente

**Tokens** não equivalem diretamente a palavras. Uma palavra pode ser um ou mais tokens. Em português, palavras longas ou com acentuação tendem a gerar mais tokens do que em inglês.

---

### Como o contexto afeta a qualidade da resposta

O contexto é o principal fator de qualidade em uma interação com Claude.

Mais contexto relevante → resposta mais precisa e útil.
Contexto irrelevante ou contraditório → resposta degradada.
Sem contexto → Claude infere e assume — nem sempre corretamente.

Exemplos de como o contexto afeta o resultado:

| Situação | Efeito |
|---|---|
| Conversa longa com muitas correções | Claude pode perder o fio da instrução original |
| Documento extenso sem foco claro | Resposta genérica ou incompleta |
| Instrução clara com exemplo | Resposta aderente ao formato esperado |
| Contexto contraditório | Resposta inconsistente ou confusa |

---

## 3. Limitações estruturais

### Knowledge cutoff

O treinamento do Claude tem uma data de corte. Eventos, publicações, lançamentos e informações posteriores a essa data não estão disponíveis para o modelo.

Implicações:
- Claude pode desconhecer versões recentes de ferramentas e bibliotecas
- Informações sobre eventos recentes precisam ser fornecidas no prompt
- Claude pode responder com confiança sobre algo que mudou após o cutoff

Mitigação: fornecer a informação atualizada diretamente no prompt quando a precisão temporal for crítica.

---

### Sem memória nativa entre sessões

Por padrão, uma nova conversa não deve depender de informações de conversas anteriores. Cada sessão começa com contexto limpo.

Para reutilizar contexto entre sessões, é necessário:
- Fornecer o contexto novamente no início da conversa
- Utilizar recursos da plataforma como Projects
- Utilizar o recurso de memória quando disponível

Isso não é um bug — é uma característica arquitetural. O modelo processa o que está na janela de contexto atual. O que não está presente, não existe para ele naquele momento.

---

### O que Claude não consegue fazer sozinho

| Limitação | Descrição |
|---|---|
| Acessar a internet | Claude não navega por padrão — depende de Connectors ou ferramentas externas |
| Executar código | Claude gera código, mas não o executa nativamente sem ambiente configurado |
| Agir em sistemas externos | Requer integração via MCP ou ferramentas específicas |
| Lembrar sessões anteriores | Sem memória nativa entre conversas |
| Garantir precisão factual | Claude pode apresentar informações incorretas com aparência de certeza |

---

## 4. Outputs estruturados — Artifacts

### O que são Artifacts

Artifacts são conteúdos gerados pelo Claude que possuem valor independente da conversa.

Enquanto a resposta padrão do Claude é parte do fluxo da conversa, um Artifact é um objeto separado — exibido em painel próprio, editável e reutilizável.

---

### Tipos de Artifacts

| Tipo | Descrição |
|---|---|
| Documento | Texto estruturado — relatórios, resumos, documentação |
| Código | Scripts, funções, módulos em qualquer linguagem |
| HTML | Páginas web completas, renderizadas na interface |
| SVG | Gráficos vetoriais gerados por código |
| Mermaid | Diagramas de fluxo, sequência, arquitetura |
| React | Componentes interativos renderizados na interface |

---

### Quando Claude gera um Artifact automaticamente

Claude tende a gerar um Artifact quando o conteúdo:
- É extenso o suficiente para ter valor fora da conversa
- Possui estrutura própria — código, tabela, documento formatado
- Pode ser reutilizado ou evoluído em interações futuras
- Tem valor independente do contexto da conversa

É possível solicitar um Artifact explicitamente quando necessário.

---

## 5. Extensibilidade da plataforma

Esta seção apresenta os recursos da plataforma Claude.ai de forma introdutória. Cada tema possui módulo dedicado.

---

### Projects

Projects são espaços de trabalho persistentes dentro do Claude.ai.

Permitem armazenar contexto, instruções e conhecimento que ficam disponíveis em todas as conversas dentro do projeto — sem precisar repetir informações a cada sessão.

→ Introduzido no Claude 101. Aprofundado em módulos subsequentes.

---

### Skills

Skills são conjuntos de instruções e recursos reutilizáveis que estendem as capacidades do Claude para tarefas específicas — como criar documentos em formatos padronizados ou seguir metodologias definidas.

→ Aprofundado em `05-skills`.

---

### Connectors e MCP

Connectors conectam Claude a ferramentas e fontes de dados externas — como Google Drive, Slack ou sistemas corporativos.

O protocolo que viabiliza essas integrações é o MCP (*Model Context Protocol*), um padrão aberto desenvolvido pela Anthropic.

→ Aprofundado em `07-mcp` e `08-mcp-advanced`.

---

### Enterprise Search e Research

**Enterprise Search** permite que Claude consulte múltiplas fontes de conhecimento organizacional simultaneamente e responda com base nelas.

**Research** é uma capacidade de investigação autônoma — Claude planeja, executa múltiplas pesquisas e consolida os resultados em um relatório estruturado.

→ Aprofundado em `09-platform`.

---

### API

A API da Anthropic permite acesso direto ao modelo Claude sem a interface do Claude.ai — para integração em aplicações, automações e produtos.

→ Aprofundado em `10-api`.