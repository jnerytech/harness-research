# Context compaction

**TL;DR:** compaction troca o histórico por uma versão menor para a sessão continuar. Resumir com LLM é o padrão dos harnesses, mas o melhor estudo que achei mostra que apagar tool results antigos empata em acerto e custo, e que as duas técnicas podem piorar o resultado. O desenho que recomendo: cortar output grande na entrada, resumir uma vez sob pressão, guardar fatos críticos fora do resumo e nunca descartar histórico sem validar o resumo.

Consultas em 2026-12-28. O código foi lido, não executado; os links apontam para o commit analisado.

## 1. Problema

O histórico cresce a cada turno e é reenviado a cada chamada. Isso traz três custos: dinheiro, latência e, no limite, erro de contexto cheio. No SWE-agent, os tool results somam cerca de 84% dos tokens de um turno médio ([Lindenbauer et al.](https://arxiv.org/html/2508.21433v1)) **[fato]**. O alvo principal é a saída das tools, não a conversa.

Compaction é compressão com perda. As perguntas de projeto são: quando rodar, o que preservar literalmente e o que fazer quando falha.

## 2. Técnicas

| Técnica | Como funciona | A favor | Contra |
|---|---|---|---|
| Truncar na entrada | Output grande vira prévia; o original fica em arquivo ou storage | Determinística; não reescreve o histórico; recuperável | Exige tool de leitura; a prévia pode esconder o que importa |
| Limpar tool results antigos (masking) | Troca o conteúdo por um placeholder e mantém as chamadas | Sem chamada extra de LLM | Reescreve o meio do histórico, o que invalida o cache a partir dali |
| Resumir com LLM | Troca o trecho antigo por um resumo | Preserva intenção e decisões | Custa uma chamada, perde detalhe, pode falhar ou vazar segredo |
| Resumo no servidor | O provedor gera o resumo e devolve um bloco | Menos código no harness | Preso ao provedor; menos controle |
| Recomeçar | Janela nova, com estado vindo de arquivos | Simples e previsível | Só funciona se o estado já estiver salvo |

Elas se combinam. Subagente é prevenção: a leitura pesada fica em outra janela.

## 3. Como os harnesses fazem

Tudo **[fato]**, salvo marcação.

| | Gatilho padrão | O que fica literal | Resumo vazio ou falho |
|---|---|---|---|
| **Claude Code** | Perto de 400K tokens nos modelos atuais com janela nativa de 1M (na prática, cerca de 367K) | System prompt; `CLAUDE.md` da raiz, rules sem `paths` e plano relidos do disco; caminhos de até 5 arquivos modificados | Se o contexto enche de novo logo após cada resumo, para depois de algumas tentativas e mostra erro |
| **Codex CLI** (resumo local) | 90% da janela, ou limite menor configurado | Mensagens recentes do usuário, até 20.000 tokens | Overflow: remove o item mais antigo e tenta de novo. Resumo vazio: ver seção 5 |
| **OpenHands SDK** | 240 eventos ou limite de input do modelo | Primeiros 4 eventos no agente padrão e a metade mais recente | Soft: segue sem compactar. Hard: resume tudo, cortando os eventos em 20% a cada nova tentativa, até 5 vezes |
| **Cline** (`agentic`) | 90% do input útil | Cerca de 20.000 tokens recentes e o último prompt digitado | Resumo vazio: pula e mantém o histórico. Erro: usa a estratégia `basic`, sem LLM |
| **LangChain** (middleware) | Nenhum; é preciso definir `trigger` | Últimas 20 mensagens | Erro propaga após até 3 tentativas |
| **Strands** (`auto`) | 85% da janela; tool result acima de 1.500 tokens vira prévia de 750 | 4 mensagens recentes | Não verificado neste modo |
| **Aider** | Histórico acima de 1/16 do input máximo, entre 1.024 e 8.192 tokens | A cauda recente, até metade do limite | Tenta o próximo modelo; se todos falham, avisa |

Fontes: Claude Code ([contexto](https://code.claude.com/docs/en/context-window), [limites](https://code.claude.com/docs/en/model-config), [funcionamento](https://code.claude.com/docs/en/how-claude-code-works)); Codex ([`compact.rs`](https://github.com/openai/codex/blob/8eb11e410dab255ba2cb9ab4545b73e4805a3e1a/codex-rs/core/src/compact.rs), [limite](https://github.com/openai/codex/blob/8eb11e410dab255ba2cb9ab4545b73e4805a3e1a/codex-rs/protocol/src/openai_models.rs#L627)); OpenHands ([condenser](https://github.com/OpenHands/software-agent-sdk/blob/de083aaac0ffa744f25bca5ff09adcd10b892a57/openhands-sdk/openhands/sdk/context/condenser/llm_summarizing_condenser.py), [falhas](https://github.com/OpenHands/software-agent-sdk/blob/de083aaac0ffa744f25bca5ff09adcd10b892a57/openhands-sdk/openhands/sdk/context/condenser/README.md)); Cline ([orquestração](https://github.com/cline/cline/blob/9989d14323e87ca176c90916100e9437751b9129/sdk/packages/core/src/extensions/context/compaction.ts), [`agentic`](https://github.com/cline/cline/blob/9989d14323e87ca176c90916100e9437751b9129/sdk/packages/core/src/extensions/context/agentic-compaction.ts), [constantes](https://github.com/cline/cline/blob/9989d14323e87ca176c90916100e9437751b9129/sdk/packages/core/src/extensions/context/compaction-shared.ts)); LangChain ([`summarization.py`](https://github.com/langchain-ai/langchain/blob/fa7da1c8db821b751c5a32814e9e89b2cba6ec54/libs/langchain_v1/langchain/agents/middleware/summarization.py)); Strands ([modos](https://github.com/strands-agents/sdk-python/blob/884089d4aed79d3f789d5b1f13cd6fb27e50b79e/site/src/content/docs/user-guide/sdk/context-management/built-in-modes.mdx)); Aider ([`history.py`](https://github.com/Aider-AI/aider/blob/5dc9490bb35f9729ef2c95d00a19ccd30c26339c/aider/history.py), [`models.py`](https://github.com/Aider-AI/aider/blob/5dc9490bb35f9729ef2c95d00a19ccd30c26339c/aider/models.py#L358)).

### Ideias para roubar

- **OpenHands, log append-only:** a compaction é um evento que marca outros como esquecidos. O histórico completo continua no disco e a visão do modelo é derivada dele. É event sourcing com tombstone.
- **OpenHands, soft e hard:** limite de tamanho pode esperar o próximo passo; contexto cheio não pode.
- **Cline, arquivos por código:** a lista de arquivos lidos e editados é extraída das tool calls. Se o resumo vier sem a seção `Files`, o código a acrescenta.
- **Cline, recuperação sem LLM:** quando o provedor já recusou a requisição, usa uma estratégia determinística, porque o resumidor pode estourar a mesma janela.
- **Cline, estimativa corrigida:** compara sua contagem com a real da requisição anterior e reduz o orçamento se estiver subestimando.
- **Codex, em segundo plano:** há código, atrás de feature flag, para preparar o resumo antes de ele ser necessário.
- **Strands, controle pelo modelo:** o modo `agentic`, experimental, mostra a ocupação da janela e dá tools para resumir, truncar e fixar mensagens.

## 4. Evidência

### Masking contra resumo

[Lindenbauer et al., "The Complexity Trap"](https://arxiv.org/html/2508.21433v3) comparou as duas no SWE-agent com SWE-bench Verified. Resolução em %, custo em US$ por instância:

| Modelo | Sem gestão | Masking | Resumo |
|---|---|---|---|
| Qwen3-32B | 17,0 / 1,12 | 15,0 / 0,55 | 16,0 / 0,50 |
| Qwen3-32B thinking | 23,0 / 0,51 | 24,6 / 0,46 | 24,8 / 0,51 |
| Qwen3-Coder 480B | 53,4 / 1,29 | 54,8 / 0,61 | 53,8 / 0,64 |
| Gemini 2.5 Flash | 32,8 / 0,41 | 35,6 / 0,18 | 36,0 / 0,24 |
| Gemini 2.5 Flash thinking | 40,4 / 0,56 | 36,4 / 0,24 | 31,4 / 0,25 |

- **Custo:** as duas cortam perto da metade na maioria dos casos.
- **Qualidade:** não é grátis. No Gemini com thinking, o resumo perdeu 9 pontos.
- **Trajetória:** em alguns modelos, o resumo alongou a execução. Os autores sugerem que ele incentiva o agente a continuar.
- **Híbrido:** custo 7% menor que masking e 11% menor que resumo, mas testado em um modelo e 50 instâncias.
- **Ajuste por harness:** no OpenHands, a janela de masking que servia ao SWE-agent piorou muito o resultado; só empatou depois de recalibrada.

**Limite:** modelos de 2025, um benchmark de coding e tarefas de até 250 turnos. Li a parte principal do paper, não os apêndices.

### O que contradiz isso

A Anthropic diz que, no Sonnet 5.6, limpar thinking e tool results antigos pode custar várias vezes mais e às vezes impedir a conclusão ([guia do Sonnet 5.6](../references/prompting-claude-sonnet-5-6.md)). Ela não explica a causa nem publica os dados.

**[inferência]** Os resultados podem conviver:

- **Cache:** limpar aos poucos reescreve o prefixo várias vezes; compactar reescreve uma.
- **Thinking:** a Anthropic fala em limpar também o thinking; o estudo mascara só as observações.
- **Modelo e duração:** as gerações e os tamanhos de tarefa são diferentes.

Não achei estudo que isole esses fatores. **[opinião]** A escolha entre masking e resumo deve ser medida por modelo.

### Prompt de resumo

Nos testes da Anthropic, um prompt que manda copiar caminhos de arquivo preservou quase todos; o padrão ficou pouco abaixo de 80%. Outro, voltado a detalhes iniciais, perdia caminhos. **[inferência]** Não há resumo universal: o prompt escolhe o que será esquecido.

## 5. Modos de falha

| Falha | Exemplo | Defesa |
|---|---|---|
| **Resumo vazio tratado como sucesso** | **[inferência]** pela leitura do código. Codex local: fora da fase `PostTurn`, o resumo é a última mensagem do assistente no histórico; sem texto novo, pode ser uma mensagem antiga ou vazio, e a troca segue. OpenHands: se a resposta vier sem bloco de texto, os eventos são esquecidos e nenhum resumo entra | Validar antes de trocar; manter o original se falhar |
| **Thinking consome o output** | O Cline subiu o limite do resumo de 4.096 para 8.192 por isso. No Opus 5.6, a Anthropic pede 16.000, ou 64.000 em `xhigh`/`max` ([guia](../references/prompting-claude-opus-5-6.md)) | Reservar output e checar o motivo de parada |
| **Resumo cobre só parte do trecho** | LangChain: por padrão, só os últimos 4.000 tokens do trecho a resumir chegam ao resumidor. O resto some | Ajustar `trim_tokens_to_summarize`; registrar o que ficou de fora |
| **Resumidor estoura a janela** | Codex remove itens antigos; OpenHands encurta eventos; Cline usa caminho sem LLM | Compactar antes do limite e ter saída determinística |
| **Loop de compaction** | Um output enorme enche o contexto logo após o resumo | Truncar na entrada; exigir progresso mínimo; limitar tentativas |
| **Regra perdida** | No Claude Code, rule com `paths` e `CLAUDE.md` de subpasta só voltam sob demanda | Reinjetar regra permanente a partir do disco |
| **Par quebrado** | Tool result sem a chamada correspondente é recusado por APIs | Cortar só em fronteira segura |
| **Vazamento** | O resumo pode copiar segredo do system prompt | Não mostrar o resumo ao usuário final |
| **Ação repetida** | O resumo não diz que um efeito externo já ocorreu | Registrar ação e ID fora do resumo; tools idempotentes |

Na API da Anthropic, o resumo pode faltar mesmo com resposta 200, e a chamada é cobrada. Com compaction por limiar, os totais de topo de `usage` não incluem o custo do resumo: é preciso somar `usage.iterations` ([sob demanda](https://platform.claude.com/docs/pt-BR/build-with-claude/compaction-on-demand), [por limiar](https://platform.claude.com/docs/pt-BR/build-with-claude/compaction-threshold)) **[fato]**.

## 6. Desenho recomendado

**[opinião]**, a partir do que está acima.

```mermaid
flowchart TD
    A[Tool result] --> B{Grande?}
    B -- sim --> C[Salvar original e pôr prévia no contexto]
    B -- não --> D[Pôr no contexto]
    C --> E{Próxima requisição passa do limite?}
    D --> E
    E -- não --> F[Chamar o modelo]
    E -- sim --> G[Resumir o trecho antigo em fronteira segura]
    G --> H{Resumo válido e menor?}
    H -- sim --> I[Trocar a visão e reinjetar regras e estado]
    H -- não --> J{Ainda cabe na janela?}
    J -- sim --> K[Manter o histórico e tentar depois]
    J -- não --> L[Redução determinística, sem LLM]
    I --> F
    K --> F
    L --> F
    F -- provedor recusou por tamanho --> L
```

1. **Separe log e visão.** O log é append-only; a compaction muda só o que o modelo vê. Permite auditar, refazer e desfazer.
2. **Trunque na entrada.** É a medida mais barata e evita o loop.
3. **Dispare com folga.** O resumo também precisa de input e output. Strands, Codex e Cline usam de 85% a 90%; em janela muito grande, compactar antes pode sair mais barato.
4. **Compacte em blocos grandes.** Cada reescrita invalida cache.
5. **Preserve por código o que é verificável:** arquivos tocados, IDs, tarefas, ações com efeito externo. Deixe para o LLM intenção, decisões e tentativas que falharam.
6. **Mantenha literais** o pedido atual e os turnos recentes.
7. **Troque de forma atômica.** Só substitua se o resumo tiver texto, a geração tiver terminado normalmente e o resultado for menor.
8. **Releia regras do disco**, em vez de confiar no resumo. A memória entre sessões é outro padrão: [persistent-memory](persistent-memory.md).
9. **Meça:** tokens antes e depois, custo do resumo, falhas, arquivos relidos e ações repetidas após compactar.

A conexão com engenharia clássica é direta: checkpoint de log, escrita atômica, degradação controlada e idempotência.

### Estrutura do resumo

Codex, OpenHands, Cline e LangChain convergem para algo próximo disto:

```markdown
## Objetivo e restrições do usuário
## Decisões e motivos
## Feito (com resultado e IDs)
## Em andamento e pendente
## Tentativas que falharam
## Arquivos (gerado por código)
## Próximo passo
```

O prompt do LangChain já pede opções rejeitadas e o motivo. "Tentativas que falharam" amplia essa ideia **[opinião]**: sem isso, o agente pode repetir o caminho ruim.

## 7. O que falta saber

- Masking contra resumo nos modelos atuais, com cache de prompt ativo.
- Efeito de várias compactions seguidas na mesma sessão.
- Ganho real da compaction em segundo plano.

**Experimento sugerido:** a mesma tarefa longa com masking gradual, masking em bloco, resumo e híbrido. Medir conclusão, custo com cache separado, arquivos relidos e ações repetidas.

## 8. Fontes

Consultadas em 2026-12-28. Código e documentação de cada harness estão linkados na seção 3.

- Lindenbauer et al., "The Complexity Trap: Simple Observation Masking Is as Efficient as LLM Summarization for Agent Context Management": https://arxiv.org/abs/2508.21433
- Anthropic, visão geral de compaction: https://platform.claude.com/docs/pt-BR/build-with-claude/compaction
- Anthropic, compaction sob demanda: https://platform.claude.com/docs/pt-BR/build-with-claude/compaction-on-demand
- Anthropic, compaction por limiar: https://platform.claude.com/docs/pt-BR/build-with-claude/compaction-threshold
- [Guia de prompting do Opus 5.6](../references/prompting-claude-opus-5-6.md)
- [Guia de prompting do Sonnet 5.6](../references/prompting-claude-sonnet-5-6.md)
