# Guia de prompting do Claude Sonnet 5.6

**TL;DR:** guia oficial da Anthropic, mais focado em agentes de longa duração que o do Opus 5.6. Para um harness, o essencial é: usar compaction em vez de limpar thinking e tool results antigos, salvar progresso após cada ação com efeito e remover tools com `tool_removal`. Os números são de testes internos do fornecedor, sem metodologia publicada na página.

- **Fonte:** [Escrevendo prompts para o Claude Sonnet 5.6](https://platform.claude.com/docs/pt-BR/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6)
- **Consulta:** 2026-12-28, texto integral da versão pt-BR
- **Tipo:** documentação oficial, fonte única
- **Relacionado:** [guia do Opus 5.6](prompting-claude-opus-5-6.md)

Salvo marcação em contrário, as afirmações abaixo são **[fato]** no sentido de "documentado nessa página". Os efeitos são os relatados pela Anthropic e não foram reproduzidos aqui.

## Por que importa

- Cobre falhas típicas de sessão longa: contexto cheio, ação repetida, detalhe perdido no resumo, tool que não existe mais.
- Mede o efeito de prompts de compaction diferentes, com a perda de cada um.
- Recomenda rodar primeiro os prompts existentes e mudar só onde o problema aparecer.

## O que quebra ou muda na migração do Sonnet 5.5

| Mudança | Consequência |
|---|---|
| Thinking adaptativo é o único modo | Integração que desativa o thinking precisa ser atualizada; a página avisa de erro 400 nessa área |
| Edição de turnos anteriores e structured outputs | Também mudaram; a página remete ao guia de migração, não consultado aqui |
| Effort padrão caiu de `high` para `medium` | Requisição sem effort definido muda de nível sem aviso |
| Trabalho mais minucioso | Cerca de 10% mais caro nos níveis padrão, no Claude Code |
| Mais classificadores de segurança | Requisição que passava no 5.5 pode voltar com `stop_reason: "refusal"` |

Editar o system prompt no meio da conversa pode retornar erro 400, como no Opus 5.6.

## Effort e latência

- **Começar em `medium`.** Em `low`, custa menos e muitas vezes ainda supera o Sonnet 5.5, mas níveis baixos verificam menos o próprio trabalho.
- **`max` por último:** pode gastar muito mais sem melhorar. O thinking conta para `max_tokens`, pode consumir tudo e deixar a resposta vazia. Em coding longo, isso ocorre às vezes também em `high` e `xhigh`.
- **Menos thinking:** `low` mais um prompt de thinking mínimo cortou mais da metade dos tokens de thinking em chat e coding. Pode perder precisão em lógica longa e formatação rígida.
- **Agente que consulta memória antes de responder:** a página troca esse prompt por outro par, que cortou cerca de 10% do output em `low`.
- **Chat ao vivo:** mesmo em `low`, pode demorar mais que o Sonnet 5.5 sem thinking. Medir antes; o próprio guia admite que o Sonnet 5.5 ou o Haiku 5.5 podem servir melhor.

## Sessões longas

| Problema | Ajuste | Efeito relatado | Contrapartida |
|---|---|---|---|
| Chama tools até encher o contexto e para sem mensagem final | Compaction (beta) | Evita o problema | n/a |
| Harness limpa thinking e tool results antigos | Trocar por compaction | Com a limpeza, a tarefa pode custar várias vezes mais e às vezes não termina | n/a |
| Repete ações após interrupção ou reset de contexto | Salvar na memória ação, resultado exato e ID, antes da próxima tool call | Mais tarefas interrompidas concluídas corretamente | Cerca de 8% mais requisições; notas mais sujeitas a ficar desatualizadas |
| Chama tool que foi removida | Bloco `tool_removal`, com o beta `inline-tools-2026-09-15` na Claude API | Reduz as chamadas | Se a lista de tools for editada, há risco de erro 400; incluir o aviso no system prompt desde o início |

### Dois prompts de compaction

| | Preserva caminhos | Preserva detalhes iniciais |
|---|---|---|
| Uso | Coding | Chat de longa duração |
| Resultado | Quase todos os caminhos lembrados, contra pouco menos de 80% com o prompt padrão | Lembra melhor os detalhes iniciais; resumo de cerca de 1.000 palavras |
| Risco | Acréscimos ao texto podem causar perda de contexto; testar | Perde caminhos e detalhes de tarefas concluídas; mais chance de revelar dado confidencial |

**Segurança:** o resumo pode copiar segredos do system prompt, mesmo com ordem de não revelar. Não mostrar resumos ao usuário final.

## Comportamento do agente

O texto exato de cada prompt está na fonte.

| Problema | Ajuste | Efeito relatado | Contrapartida |
|---|---|---|---|
| Pergunta demais | Escolher a opção sensata, seguir e relatar; parar só em passo arriscado não aprovado | Para muito menos em pedidos vagos | Adivinha mais, faz mais edições não pedidas, gasta mais output |
| Faz mudanças não pedidas | Somar ao anterior a regra da menor mudança completa | Muito menos mudanças e mensagens indesejadas em tarefas de escritório | Ajuda menos em coding; deixa de fazer pequenas correções desejadas |
| Busca demais na web | Poucas buscas por vez e parar quando cada parte tiver boa fonte | Sem estouro de contexto; 30% ou mais de queda em chamadas web e tokens de input | Pode parar cedo em resposta difícil; subir o effort nesses casos |
| Silêncio durante o trabalho | Plano curto e avisos por etapa | Plano antes da primeira tool call | Cerca de 8% mais output; verboso em chat simples |
| Relatório final omite fatos | Listar mudanças, falhas, suposições e o que não foi lido ou testado | Omite menos em tarefas de escritório | Relatório 20–25% mais longo |
| Demora a mostrar edição web | Publicar primeiro e fazer uma checagem curta depois | Espera mediana cerca de 40% menor em `medium` e 50% em `high` | Cerca de 1 em 10 edições republicada; não usar em planilha ou contrato |
| Pausa no computer use | Agrupar as ações previsíveis em uma chamada | Quase sem pausas em apps simulados | Só vê a tela no fim; evitar se ela carrega devagar ou se cada ação precisa de checagem |

## Regras, formato e recusas

- **Regra de formato ou persona:** um reforço no system prompt manteve a regra em cerca de 90% das conversas, contra cerca de 60% com um system prompt curto.
- **Texto do usuário:** regra vai no system prompt, não na primeira mensagem. Envolver o texto livre em JSON ajuda o modelo a separá-lo das regras.
- **Formatação:** segue a instrução à risca. Regra antiga contra Markdown pode eliminar quase todas as listas.
- **Citações:** proibir tags, notas ou marcação pode suprimir as citações da API. Esclarecer que a regra vale só para o texto lido pelo usuário.
- **Raciocínio na resposta:** remover esse pedido, que pode gerar recusa `reasoning_extraction`. Para inspecionar, usar `display: "summarized"`.

## Comparação com o guia do Opus 5.6

| Tema | Opus 5.6 | Sonnet 5.6 |
|---|---|---|
| Effort inicial | `medium` | `medium` |
| Aviso de progresso (mesmo prompt) | Cerca de 10% mais output | Cerca de 8% mais output |
| Autonomia | Cauteloso demais, trata aviso de outro agente como regra | Pergunta demais e também faz mudanças não pedidas |
| Compaction | Foco em `max_tokens` suficiente para o resumo | Foco no conteúdo do resumo e em não limpar contexto |
| Comandos lentos e cache de 1 hora | Seções próprias | Não aborda |
| Memória, remoção de tools e persona | Não aborda | Seções próprias |

A ausência de um tema em um guia não prova que o outro modelo não tenha o problema.

## Leitura crítica

- **[inferência]** Salvar ação, resultado e ID antes do próximo passo é um log de operações para retomada. Só com prompt, a garantia é fraca: se a queda ocorrer entre a ação e a nota, a repetição continua possível. Idempotência nas tools cobre esse intervalo.
- **[inferência]** Nenhum dos dois prompts de compaction preserva tudo. O harness pode manter caminhos e IDs em estado estruturado, fora do resumo.
- **[opinião]** Reforço de regra em 90% é bom para persona e insuficiente para segurança. Permissão se aplica no código.
- **[opinião]** Prompt de autonomia deve ser escolhido por modelo, com testes nos casos em que o agente deveria parar.
- **Tensão com outra prática:** limpar tool results antigos é uma forma comum de economizar contexto. A página diz que, neste modelo, isso pode sair mais caro, mas não explica a causa nem dá números exatos.
- **Limite da evidência:** a página não informa tamanho de amostra nem variância. Vários resultados vêm de tarefas de escritório, não de coding.

## A testar

1. Limpeza de tool results contra compaction na mesma tarefa longa: custo, conclusão e acertos de cache.
2. Interrupção forçada entre a ação e a nota de memória, com e sem tools idempotentes.
3. Os dois prompts de compaction em coding: caminhos, decisões e tentativas sem sucesso preservados.
