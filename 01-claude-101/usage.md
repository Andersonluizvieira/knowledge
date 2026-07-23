# usage.md — Claude 101

---

## 1. Construindo prompts eficazes

### Anatomia de um bom prompt

Um prompt eficaz não precisa ser longo — precisa ser claro.

Os elementos abaixo podem ser combinados conforme a complexidade da tarefa. Nem todos são necessários em todo prompt.

```
[Persona]     Quem Claude deve ser
[Instrução]   O que Claude deve fazer
[Contexto]    O que Claude precisa saber
[Formato]     Como a resposta deve ser estruturada
[Restrição]   O que Claude não deve fazer
[Exemplo]     Como a resposta deve se parecer
```

---

### Exemplos comparativos

**Prompt fraco:**
```
Me fala sobre gestão de projetos.
```

**Prompt forte:**
```
Você é um gerente de projetos sênior.
Explique os três principais erros cometidos por times que adotam
metodologias ágeis pela primeira vez.
Estruture em tópicos, com título e explicação de até 3 linhas cada.
Não use jargão sem explicação.
```

---

**Prompt fraco:**
```
Analisa esse contrato.
```

**Prompt forte:**
```
Analise o contrato abaixo e identifique:
1. Cláusulas de rescisão
2. Obrigações financeiras das partes
3. Pontos de risco para o contratante

Retorne em formato de tabela com as colunas: Cláusula, Descrição, Nível de risco.
Seja objetivo. Não parafraseie o contrato — interprete.
```

---

### Quando o prompt é suficiente

Um prompt é suficiente quando contém:
- Uma instrução clara sobre o que fazer
- Contexto mínimo necessário para Claude não precisar adivinhar
- Formato esperado, se a estrutura da resposta importar

Se qualquer um desses elementos estiver ausente e for relevante para a tarefa, a resposta provavelmente exigirá correção.

---

## 2. Mentalidade iterativa na prática

### O ciclo completo

```
Solicitar → Revisar → Corrigir → Refinar → Consolidar
```

Cada etapa tem uma função:

| Etapa | O que fazer |
|---|---|
| Solicitar | Enviar o prompt inicial com o máximo de clareza possível |
| Revisar | Ler a resposta criticamente — o que está certo, errado, incompleto |
| Corrigir | Apontar especificamente o que precisa mudar |
| Refinar | Solicitar ajustes incrementais até o resultado ser adequado |
| Consolidar | Extrair o resultado final — copiar, salvar ou transformar em Artifact |

---

### Como identificar quando a resposta está incompleta

Sinais de que a resposta precisa de refinamento:

- Resposta genérica que poderia se aplicar a qualquer situação
- Ausência de detalhes que foram solicitados
- Formato diferente do esperado
- Tom inconsistente com o objetivo
- Informações que parecem corretas mas não foram verificadas
- Resposta que responde uma pergunta diferente da feita

---

### Como dar feedback corretivo ao Claude

Feedback vago gera correção vaga.

| Feedback vago | Feedback específico |
|---|---|
| *Não gostei, refaça* | *O tom está informal demais. Reescreva em linguagem executiva* |
| *Ficou longo* | *Reduza para no máximo 150 palavras, mantendo os três pontos principais* |
| *Não era isso* | *Você respondeu sobre X, mas eu precisava de Y. Refaça focando em Y* |
| *Melhora aí* | *O segundo parágrafo está confuso. Reescreva com uma ideia por frase* |

---

### Refinamento incremental vs. reescrita completa

**Refinamento incremental** — quando a resposta está parcialmente correta:
```
Mantenha a estrutura, mas ajuste apenas o terceiro tópico.
O problema é [X]. Corrija considerando [Y].
```

**Reescrita completa** — quando a resposta está fundamentalmente errada:
```
Vamos recomeçar. Desta vez, foque em [X].
Ignore a resposta anterior.
```

Saber distinguir os dois casos economiza tempo e evita conversas circulares.

---

## 3. Corrigindo problemas comuns

### Resposta genérica

**Sintoma:** a resposta poderia ter sido gerada para qualquer pessoa, em qualquer contexto.

**Causa:** prompt sem contexto suficiente.

**Como corrigir:**
```
Sua resposta está genérica. Considere que:
- Audiência: [descrever]
- Objetivo: [descrever]
- Restrição: [descrever]

Reescreva com base nesse contexto.
```

---

### Resposta com tamanho inadequado

**Sintoma:** resposta muito longa quando se precisava de algo conciso, ou muito curta quando se precisava de profundidade.

**Causa:** Claude estima o tamanho esperado quando não há instrução explícita.

**Como corrigir:**

Para respostas longas demais:
```
Resuma em no máximo [X] palavras, mantendo apenas os pontos essenciais.
```

Para respostas curtas demais:
```
Expanda a resposta. Para cada ponto, adicione contexto, exemplo e implicação prática.
```

---

### Formato incorreto

**Sintoma:** resposta em texto corrido quando se esperava tópicos, ou JSON malformado, ou markdown não renderizado.

**Causa:** formato não especificado no prompt.

**Como corrigir:**
```
Reformate a resposta anterior no seguinte formato:
[descrever o formato ou mostrar exemplo]
```

Quando o formato é crítico, inclua um exemplo no prompt original:
```
Retorne exatamente neste formato:
{
  "campo1": "valor",
  "campo2": "valor"
}
```

---

### Informação incorreta

**Sintoma:** Claude apresenta dados, datas, nomes ou fatos com aparência de certeza, mas que estão errados.

**Causa:** Claude pode gerar informações plausíveis que não correspondem à realidade — especialmente em fatos específicos, dados numéricos e eventos recentes.

**Como corrigir:**

Antes da tarefa — instrução preventiva:
```
Se não tiver certeza sobre alguma informação, indique explicitamente.
Não invente dados. Prefira dizer que não sabe a apresentar informação não verificada.
```

Após identificar erro:
```
A informação [X] está incorreta. O correto é [Y].
Revise a resposta considerando essa correção.
```

**Regra prática:** qualquer dado crítico — número, data, nome, estatística — deve ser verificado em fonte externa antes de ser utilizado.

---

### Tom inadequado

**Sintoma:** resposta com linguagem informal quando se precisava de algo formal, ou técnica demais para uma audiência leiga.

**Causa:** Claude adota um tom padrão quando o tom esperado não é especificado.

**Como corrigir:**
```
Reescreva no seguinte tom: [descrever]

Exemplos do tom esperado:
- Executivo: direto, orientado a decisão, sem rodeios
- Técnico: preciso, com terminologia da área, sem simplificação excessiva
- Didático: explicativo, com exemplos, acessível para iniciantes
- Formal: estruturado, sem contrações, linguagem cuidadosa
```

---

## 4. Trabalhando com Artifacts

### Quando solicitar explicitamente

Claude nem sempre gera um Artifact automaticamente. Solicite explicitamente quando:

- O output precisa ser editado depois
- O resultado será compartilhado com outras pessoas
- O conteúdo será reutilizado em outras conversas ou contextos
- O formato exige renderização — HTML, React, Mermaid, SVG

Como solicitar:
```
Gere como Artifact.
Crie um documento separado com o resultado.
Retorne o código em um Artifact editável.
```

---

### Como iterar sobre um Artifact

Após a geração do Artifact, as iterações podem ser feitas de forma incremental — sem reescrever tudo.

Exemplos de iteração eficaz:
```
No Artifact atual, ajuste apenas a seção de introdução.
Adicione uma seção de conclusão ao documento existente.
Refatore apenas a função X do código, mantendo o restante.
```

Evite instruções que forçam reescrita completa quando apenas um ajuste é necessário. Isso preserva o trabalho já feito e reduz a chance de regressões no conteúdo.

---

### Como usar Artifacts para evoluir entregas

Artifacts funcionam bem como base para entregas incrementais:

```
Iteração 1: estrutura inicial
Iteração 2: conteúdo expandido
Iteração 3: revisão de tom e formato
Iteração 4: versão final para uso
```

Cada iteração parte do Artifact anterior. O resultado final é construído progressivamente, não de uma vez.

---

## 5. Decisões operacionais do dia a dia

### Quando reiniciar vs. continuar a conversa

| Situação | Decisão |
|---|---|
| A conversa está produtiva e o contexto está claro | Continuar |
| Claude começou a ignorar instruções anteriores | Reiniciar |
| A direção da tarefa mudou completamente | Reiniciar |
| Há contradições acumuladas na conversa | Reiniciar |
| A janela de contexto está sobrecarregada | Reiniciar |
| Apenas um ajuste pontual é necessário | Continuar |

Reiniciar não é falha — é higiene de contexto.

---

### Quando usar chat vs. Projects

| Situação | Usar |
|---|---|
| Tarefa pontual, sem necessidade de continuidade | Chat |
| Trabalho recorrente com o mesmo contexto | Project |
| Exploração rápida de uma ideia | Chat |
| Documentação ou processo em evolução | Project |
| Teste de prompt ou abordagem nova | Chat |
| Trabalho que exige memória de decisões anteriores | Project |

---

### Quando usar Claude vs. busca tradicional

| Necessidade | Usar |
|---|---|
| Encontrar um fato específico e verificável | Busca tradicional |
| Analisar, sintetizar ou transformar informação | Claude |
| Localizar uma fonte ou referência | Busca tradicional |
| Redigir, estruturar ou revisar conteúdo | Claude |
| Informação em tempo real | Busca tradicional |
| Raciocinar sobre um problema complexo | Claude |
| Verificar dado crítico | Busca tradicional + validação |

Claude e busca tradicional são complementares, não substitutos.

---

### Como organizar sessões de trabalho com Claude

Sessões bem organizadas produzem resultados melhores e são mais fáceis de retomar.

**Início de sessão:**
```
1. Definir o objetivo da sessão
2. Fornecer o contexto necessário
3. Especificar o formato de saída esperado
```

**Durante a sessão:**
```
- Fazer ajustes incrementais
- Salvar outputs relevantes como Artifacts
- Evitar mudanças bruscas de direção sem reiniciar
```

**Encerramento de sessão:**
```
- Consolidar o resultado final
- Exportar ou salvar o que será reutilizado
- Registrar o que funcionou e o que não funcionou
```

Esse último passo — registrar aprendizados — é o que alimenta o `insights.md`.