# Guia de prompting do Claude Opus 5.6

**TL;DR:** guia oficial da Anthropic para quem chama a API diretamente. Para um harness, o que mais importa é a infraestrutura: limites de output, cache, compaction, mensagens injetadas em runtime e tratamento de recusa. Os números são de testes internos do fornecedor, sem metodologia publicada na página.

- **Fonte:** [Escrevendo prompts para o Claude Opus 5.6](https://platform.claude.com/docs/pt-BR/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)
- **Consulta:** 2026-12-28, texto integral da versão pt-BR
- **Tipo:** documentação oficial, fonte única

Salvo marcação em contrário, as afirmações abaixo são **[fato]** no sentido de "documentado nessa página". Os efeitos são os relatados pela Anthropic e não foram reproduzidos aqui.

## Por que importa

- Mostra quais comportamentos do modelo o harness precisa compensar e quanto cada ajuste custa.
- Traz contrapartidas, não só ganhos: vários prompts melhoram um aspecto e pioram outro.
- Recomenda manter os prompts do Opus 5.5 e mudar só onde o problema for observado.
- Não se aplica a prompts adicionados ao Claude Code, que monta as próprias requisições.

## Configuração do harness

| Tema | Recomendação | Motivo ou efeito relatado |
|---|---|---|
| System prompt | Alterar só em conversa nova; no meio dela, mandar a instrução em outra mensagem | Editar pode falhar na verificação de prefixo e retornar erro 400 |
| Effort | Começar em `medium` (padrão) e testar vários níveis, incluindo `low` | O mesmo nível não gera a mesma quantidade de thinking que no Opus 5.5 |
| `max_tokens` em coding agêntico | 128.000, com streaming | O thinking conta para o limite mesmo quando não é retornado |
| `max_tokens` com compaction | Mínimo de 16.000; 64.000 com streaming em `xhigh` ou `max` | Com 4.096, muitas vezes não vinha resumo em conversa longa |
| Cache de prompt | 1 hora quando os comandos passam dos 5 minutos padrão | Custo 20–25% menor em tarefas com comandos longos; a gravação custa mais |

### Compaction: onde definir o limite

- **Sob demanda:** na requisição que pede o resumo. O harness precisa tratar resumo ausente.
- **Por limiar de tokens:** em todas as requisições que podem ativar a compaction. Um limite baixo pode cortar ou eliminar o resumo sem erro.

**[opinião]** Nos dois modos, vale checar se o resumo existe e está completo antes de descartar o histórico.

## Comportamento do agente

O texto exato de cada prompt está na fonte.

| Problema | Ajuste | Ganho relatado | Contrapartida |
|---|---|---|---|
| Lê mais do que precisa | Pedir buscas estreitas e outputs pequenos | Custo 10–33% menor em documentos e pesquisa | Leve queda em avaliações de pesquisa na web e de fluxos de trabalho; não recomendado para coding |
| Chama tools antes de contar o plano | Pedir plano curto e avisos nas mudanças de etapa | Plano aparece primeiro, de forma confiável | Cerca de 10% mais tokens de output |
| Para demais ou deixa trabalho inacabado | Dizer quando seguir, perguntar e aceitar a permissão do usuário | Menos confirmações, custo quase igual | Segue menos algumas instruções de system prompt e de tools; atrapalha um pouco mais o trabalho de outro agente |
| Comandos lentos | Lembrete como mensagem de sistema após 15 s, no máximo um por minuto, mantido no histórico | Tempo médio cerca de 15% menor, qualidade semelhante | Custo ligeiramente maior; no system prompt, o ganho cai para cerca de 8% |
| Erra quando pedem só um número (`low`/`medium`) | Exigir o cálculo passo a passo no thinking ou em tool | Bem menos erros | Aumento muito pequeno de output |

Outros pontos:

- **Aprovação obrigatória:** declarar como regra no system prompt e aplicar também no código, porque prompt não é garantia.
- **Multiagente:** o modelo pode tratar o aviso de outro agente como regra e deixar o trabalho inacabado.
- **Mensagem de sistema após tool result:** pode ser ignorada. A página manda abri-la com uma linha introdutória e remete ao guia de mensagens de sistema, não consultado aqui.
- **Progresso na UI:** atualizações com mais de uma ou duas frases chegam em blocos `thinking`, vazios por padrão. Para exibi-las: `thinking: {"type": "adaptive", "display": "updates"}` com o beta `thinking-display-updates-2026-08-18`. O raciocínio continua oculto.

## Recusas no agent loop

Quando um classificador de segurança interrompe o modelo, chega uma resposta normal com `stop_reason: "refusal"`. Se houver categoria, ela vem em `stop_details.category`: a página cita `bio`, `cyber`, `cryptanalysis`, `frontier_llm` e `reasoning_extraction`.

```mermaid
flowchart TD
    A[Resposta do modelo] --> B{stop_reason é refusal?}
    B -- não --> C[Segue o loop]
    B -- sim --> D[Não executar tool calls incompletas]
    D --> E{Vai continuar a conversa?}
    E -- não --> F[Encerrar e informar o usuário]
    E -- sim --> G{Manteve parte da resposta?}
    G -- sim --> H[Nova mensagem user: tool_result de erro por call não executada, depois a nota]
    G -- não --> I[Nota como bloco text no fim da última mensagem user]
    H --> J{Recusou de novo?}
    I --> J
    J -- sim --> K[Redefinir o contexto]
    J -- não --> C
```

O diagrama é uma síntese **[inferência]** das instruções da página.

- A nota que explica a recusa reduz contestações do modelo, mas aumenta a chance de ele deixar inacabadas outras partes do pedido.
- Manter o pedido recusado no histórico pode gerar nova recusa.
- Pedir que o modelo escreva o raciocínio na resposta pode ser recusado (`reasoning_extraction`).

## Output

- **Trabalho escrito detalhado:** há um prompt para não omitir pontos. As respostas ficam 25–35% mais longas e 15–25% mais caras em tarefas jurídicas e de pesquisa; não usar por padrão.
- **Limite rígido de palavras:** mirar em cerca de 70% do máximo. Quase todas as respostas couberam, a maioria cerca de 20% abaixo.
- **Legibilidade:** remover regras de estilo antigas, como abrir mão da gramática para encurtar.
- **Listas:** pedir que citação ou bloco de código fique indentado sob o item.
- **Visuais:** um pedido simples de capricho melhora a maioria dos resultados, com 15–40% mais output e requisições mais lentas.
- **Estimativas de tempo:** supõem que o modelo faz o trabalho; se forem pessoas, avisar no prompt.

## Leitura crítica

- **[inferência]** Harness no estilo ReAct que exige "Thought:" em texto corre risco de recusa neste modelo.
- **[inferência]** O lembrete em runtime superou o system prompt (15% contra 8%), mas também se repete durante a tarefa. O dado não separa o efeito do momento do efeito da repetição.
- **[opinião]** Recusa deve ser um estado próprio do loop, não um erro de API. Retry cego tende a repeti-la.
- **Limite da evidência:** a página não informa tamanho de amostra, variância nem os benchmarks usados.

## A testar

1. Lembrete de comando lento: system prompt, uma única mensagem e mensagens repetidas, para separar momento de repetição.
2. Prompt de menos confirmações em tarefas nas quais o agente deveria parar.
3. Compaction com limite baixo, para confirmar se o harness detecta resumo ausente ou cortado.
