# Guia de prompting do Claude Haiku 5.5

**TL;DR:** guia oficial da Anthropic. O Haiku 5.5 é o primeiro Haiku com níveis de effort, e boa parte das falhas descritas aparece em `low` com system prompt longo: pula busca, para cedo, não verifica. Para um harness, os pontos críticos são informar a data, nunca pôr texto do usuário dentro de `tool_result` e tratar recusa no client.

- **Fonte:** [Prompting Claude Haiku 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5)
- **Consulta:** 2026-12-29, texto integral da versão em inglês
- **Tipo:** documentação oficial, fonte única
- **Relacionado:** [Opus 5.6](prompting-claude-opus-5-6.md), [Sonnet 5.6](prompting-claude-sonnet-5-6.md), [síntese dos três](../patterns/prompt-engineering-claude.md)

Salvo marcação em contrário, as afirmações são **[fato]** no sentido de "documentado nessa página". Os efeitos são os relatados pela Anthropic e não foram reproduzidos aqui.

## Migração do Haiku 4.5

- Prompts antigos devem funcionar sem mudança, exceto os que pedem o raciocínio escrito na resposta.
- `budget_tokens` retorna erro 400. O controle agora é o effort.
- Thinking vem ligado e conta para `max_tokens` (até 128.000). Limite dimensionado sem thinking pode cortar a resposta.
- Mudar o system prompt em conversa retomada, devolvendo os blocos de thinking, pode dar erro 400. Instrução nova vai no turno mais recente.

## Effort

| Nível | Uso indicado | Cuidado |
|---|---|---|
| `low` | Chat, tarefa curta com tools, alto volume | Em prompt longo de agente, tende mais a pular busca, parar cedo ou não verificar |
| `medium` (padrão) | Ponto de partida, inclusive coding agêntico | Ainda pode declarar código pronto sem checagem |
| `high` | Trabalho de conhecimento, tarefa longa, instrução rígida | Custo maior |
| `xhigh` / `max` | Só se o ganho nas suas avaliações pagar o custo | Comparar com o Sonnet 5.6; em `xhigh`, a resposta visível às vezes vem vazia |

- Pedir "responda direto" no prompt não impediu o thinking nos testes. Baixar o effort funciona.
- Dá para desligar o thinking até `high`. Em `xhigh` e `max`, isso retorna erro 400.
- Mudar o effort global entre requisições invalida o cache das mensagens. O effort por mensagem (beta) preserva o cache.

## Problemas e ajustes

O texto exato de cada prompt está na fonte.

| Problema | Ajuste | Efeito relatado | Contrapartida |
|---|---|---|---|
| Responde com dado velho | Informar a data atual e listar o que muda com o tempo (preço, versão, cargo) | Busca mais quando a resposta mudou; busca à toa em só 0–3% dos casos | Dispensável com prompt curto em `medium` |
| Regra "sempre busque" | Não usar | n/a | Buscou em metade dos prompts que não precisavam, sem mais acertos |
| Com thinking desligado e saída JSON, pula a tool | Thinking adaptativo, ou tirar o formato JSON dessa requisição, ou forçar com `tool_choice` | `tool_choice` restaurou a chamada | Sem texto antes da chamada |
| Para cedo em prompt longo e `low` | Pedir que siga até concluir e pare só em bloqueio ou risco | n/d | Subir para `medium` cortou as paradas pela metade, com mais que o dobro de tokens de output |
| Diz que o código está pronto sem testar | Exigir checagem que exercite a mudança; checagem só de sintaxe não conta | Verifica mais e o desempenho melhora | Mais tokens |
| Chatbot cede quando o usuário insiste | Declarar que as regras valem para a conversa inteira | Segue mais o system prompt | Usar também `high` se for crítico |
| Raciocínio vaza no texto visível | Thinking adaptativo e `medium` | n/d | Custo |

## Mensagem do usuário no meio da tarefa

O modelo é treinado para desconfiar do que chega por tool result. Por isso, pode ignorar a mensagem de um usuário entregue no lugar errado.

- Nunca colocar texto do usuário dentro de `tool_result`.
- Colocar esse texto como bloco `text` depois do último `tool_result`, na mesma mensagem `user`.
- Aviso do harness vai em mensagem de sistema separada, nunca no mesmo bloco que a fala do usuário.

## Recusas

- Chegam com `stop_reason: "refusal"`. Categorias citadas: `cyber`, `frontier_llm`, `bio`, `reasoning_extraction`, `general_harms`.
- **Não há fallback no servidor.** Repetir a mesma requisição costuma gerar outra recusa.
- Para ler um resumo do raciocínio, usar `display: "summarized"`, não pedir no prompt.

## Leitura crítica

- **[inferência]** Prompt longo combinado com `low` é a pior configuração para agente com este modelo. Antes de somar regras, vale encurtar o prompt ou subir o effort.
- **[inferência]** A regra sobre `tool_result` é design de canal: o harness precisa preservar a origem de cada texto, porque o modelo usa a posição como sinal de confiança.
- **[opinião]** Um roteador barato em `low` faz sentido; um agente de coding em `low`, só com verificação imposta pelo harness.
- **Limite da evidência:** sem tamanho de amostra, variância nem benchmarks nomeados.

## A testar

1. Mesma tarefa de agente: prompt curto em `low`, prompt longo em `low` e prompt longo em `medium`.
2. Mensagem do usuário dentro e fora de `tool_result`: taxa de atendimento.
3. Haiku 5.5 em `xhigh` contra Sonnet 5.6 em `low`: custo e acerto.
