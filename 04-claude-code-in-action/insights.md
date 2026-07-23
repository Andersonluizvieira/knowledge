insights.md — Claude Code in Action
1. Mudanças de mentalidade
Sessões longas exigem uma postura diferente de sessões curtas
Em sessões curtas, o custo de errar é baixo — você vê o problema imediatamente e corrige. Em sessões longas, o custo se acumula. Uma direção errada que dura 30 minutos de execução é muito mais cara do que uma que dura 2 turnos.

Isso muda onde você investe atenção: menos na execução, mais no planejamento e no steering inicial. O Plan Mode não é uma etapa extra — é onde você recupera tempo que gastaria corrigindo depois.

A diferença entre "Claude geralmente faz" e "Claude sempre faz"
CLAUDE.md e skills são instruções. Hooks são código. Essa distinção não é semântica — é operacional.

Para qualquer regra onde "geralmente" não é suficiente, a pergunta certa é: isso pertence a um hook? Se a resposta for sim, colocar no CLAUDE.md é o lugar errado independente de quão enfaticamente você escreva a regra.

Verificação não é desconfiança — é engenharia
Verificar o trabalho de um run não supervisionado não é sinal de que você não confia no Claude. É o mesmo princípio de ter testes automatizados: você não escreve testes porque desconfia do seu próprio código, você escreve porque sistemas complexos falham de formas não óbvias.

A verification skill e os stop hooks são a infraestrutura de qualidade do seu workflow com Claude Code — não uma medida de segurança defensiva.

2. O que o material sugere que vai importar na prática
CLAUDE.md cresce até parar de funcionar
O padrão mais comum é: você adiciona uma regra quando algo dá errado, adiciona outra, e outra. O arquivo cresce. Claude começa a ignorar partes dele — não por bug, mas porque cada linha compete com todas as outras.

O sinal de que o arquivo está grande demais é quando você percebe que Claude está ignorando regras que estão lá. A solução não é adicionar mais ênfase — é remover o que não é essencial e mover hard rules para hooks.

A verification skill é a primeira porque resolve o problema mais caro
O problema mais caro em sessões longas não é Claude escrever código errado — é você não descobrir que o código está errado até muito depois. A verification skill fecha esse gap automaticamente, sem depender de você lembrar de pedir.

O terceiro passo da skill — verificar que nenhum teste foi enfraquecido — é o que a maioria das pessoas não verifica manualmente. Testes podem passar por razões erradas. A skill torna isso explícito.

Exit code 1 não bloqueia — e isso pega todo mundo
A intuição é que exit code 1 é erro e portanto bloqueia. Não bloqueia. Claude executa o comando mesmo assim.

Para bloquear, exit 2. Para não bloquear mas logar, qualquer outro código diferente de 0 e 2. Errar isso em um hook de segurança significa que a regra parece estar funcionando mas não está.

updatedInput substitui o objeto inteiro
Quando um PreToolUse hook retorna updatedInput para reescrever uma tool call, o campo substitui o objeto input completo. Campos que você não alterou explicitamente são perdidos.

Isso significa que um hook de redação de secrets que só retorna o campo command vai apagar todos os outros campos do input. Você precisa ecoar de volta os campos que não está alterando.

Routines têm um limite que parece óbvio mas surpreende
Routines rodam no máximo uma vez por hora. Para trabalho que precisa de frequência maior, routines não são a ferramenta. O outro limite menos óbvio é que cada run começa de um clone fresh do default branch — estado local não persiste entre runs.

O classifier do auto mode não é um code reviewer
Auto mode é frequentemente entendido como "Claude com supervisão." A supervisão que o classifier oferece é sobre intenção e segurança — não sobre qualidade ou correção do código.

Código quebrado que não é perigoso passa pelo classifier sem problema. A camada de qualidade é o stop hook com testes — não o classifier.

3. O que funciona melhor do que parece
Compaction com instruções específicas
/compact sem instruções é um risco calculado. /compact com instruções específicas sobre o que preservar é uma ferramenta de steering poderosa — você está moldando ativamente o que Claude vai "lembrar" do que aconteceu antes.

Usar compaction direcionada no momento certo — antes de uma fase crítica de implementação — pode melhorar significativamente a qualidade da execução que vem depois.

Rewind para side conversations
O caso de uso menos óbvio do Rewind é "Summarize from here" para liberar espaço de uma conversa lateral sem perder o contexto principal. Quando você faz uma pergunta exploratória no meio de uma sessão longa e quer descartar essa troca sem afetar o resto, esse é o caminho.

Goal para tarefas com critério claro de conclusão
Goal funciona melhor quando o critério de conclusão é objetivo e verificável pelo output — como resultado de testes ou output do type checker. Para critérios subjetivos ou que dependem de julgamento humano, goal não é a ferramenta certa porque o evaluator só lê o transcript.

Plugins como forma de onboarding de time
Um plugin bem construído é uma forma de onboarding técnico. Quando um novo membro do time instala o plugin, ele herda automaticamente as skills, hooks e configurações que o time levou meses para refinar. Isso é mais confiável do que documentação e mais rápido do que pair programming para transferir práticas operacionais.

4. O que funciona pior do que parece
Ênfase em excesso no CLAUDE.md
IMPORTANT e YOU MUST funcionam aumentando a prioridade relativa de uma regra. Quando todas as regras têm ênfase máxima, nenhuma tem prioridade real — o arquivo volta ao estado flat e a ênfase não faz diferença.

Tratar ênfase como orçamento escasso é o que faz ela funcionar.

Confiar no resumo de Claude para verificar um run não supervisionado
O resumo de Claude sobre o que ele fez é gerado pelo mesmo processo que fez o trabalho. Um run que tomou uma direção inesperada vai produzir um resumo que faz essa direção parecer razoável.

O diff não mente da mesma forma. Começar pela verificação pelo diff — não pelo resumo — é o que revela arquivos tocados fora do escopo original.

Instalar plugins sem inspecionar os hooks
A consequência menos óbvia de instalar um plugin sem ler os hooks é que eles stackam com os seus. Você pode ter um PreToolUse hook seu e um PreToolUse hook do plugin disparando em cada tool call — e não saber que o segundo existe.

O risco não é apenas segurança. É comportamento inesperado que é difícil de debugar porque a causa não está no seu código.

Bypass permissions fora de ambiente isolado
Bypass permissions é apresentado como uma opção, mas o curso é explícito: apenas dentro de containers ou VMs isoladas. Fora desse contexto, você está removendo todos os safety nets sem a contenção que tornaria isso aceitável.