# Engenharia de prompt para Claude Opus 5.6, Sonnet 5.6 e Haiku 5.5

**TL;DR:** nos modelos atuais, o ganho vem menos de truque de redação e mais de quatro coisas: objetivo e contexto claros, effort bem escolhido, critério de verificação e prompt enxuto. Comece com o prompt que já tem, meça e some uma instrução só para uma falha observada. "Pense passo a passo", persona de especialista e regras em caixa alta perderam valor ou atrapalham.

- **Consulta:** 2026-12-29
- **Detalhe por modelo:** [Opus 5.6](../references/prompting-claude-opus-5-6.md), [Sonnet 5.6](../references/prompting-claude-sonnet-5-6.md), [Haiku 5.5](../references/prompting-claude-haiku-5-5.md)
- **Marcação:** **[fato]** significa documentado na fonte citada. Números da Anthropic vêm de testes internos, sem metodologia publicada nas páginas.

## 1. Os modelos

**[fato]** Haiku 5.5 é o Haiku mais recente na tabela de modelos atuais. [1]

| | Opus 5.6 | Sonnet 5.6 | Haiku 5.5 |
|---|---|---|---|
| Indicação oficial | Coding agêntico longo e trabalho de conhecimento | Equilíbrio de velocidade e inteligência | Alto volume e baixa latência: classificar, extrair, rotear |
| Preço por MTok (input / output) | US$ 4 / 20 | US$ 2 / 10 | A partir de US$ 0,10 / 0,50 |
| Thinking | Adaptativo, sempre ligado | Adaptativo, sempre ligado | Adaptativo, desligável até `high` |
| Effort padrão | `medium` | `medium` | `medium` |
| Contexto / output máximo | 1M / 128K | 1M / 128K | 1M / 128K |

## 2. O que funciona nos três

Fonte: [2], salvo indicação.

| Técnica | Como aplicar | Por que |
|---|---|---|
| Ser específico | Dizer resultado, formato e limites. Teste: um colega sem contexto conseguiria executar? | O modelo segue o que está escrito e adivinha menos |
| Explicar o motivo | "Será lido em voz alta, então evite reticências" em vez de "NUNCA use reticências" | Ele generaliza a partir da razão |
| Pedir ação com verbo de ação | "Altere esta função", não "pode sugerir mudanças?" | Pedido de sugestão pode render só sugestão |
| Dizer o que fazer | "Escreva em parágrafos corridos" em vez de "não use markdown" | Instrução positiva guia melhor o formato |
| Separar com tags XML | `<instructions>`, `<context>`, `<input>` | Menos confusão entre instrução e dado |
| Documento longo no topo | Material primeiro, pergunta no fim (20 mil tokens ou mais) | Até 30% de ganho de qualidade em testes da Anthropic |
| Citar antes de concluir | Pedir os trechos relevantes e depois a análise | Foco no que importa em documento longo |
| Dar critério de verificação | "Antes de terminar, confira contra [critério]" | Pega erros, sobretudo em código e matemática |
| Controlar profundidade pelo effort | Testar dois ou três níveis nas próprias avaliações | É o controle principal nos três guias |

**Exceção [fato]:** no Opus 5, a página manda remover pedidos de autoverificação, porque causam verificação em excesso. Ela não diz se isso vale para o Opus 5.6. Testar antes de adotar.

## 3. O que mudou: hábitos a abandonar

| Hábito antigo | Hoje | Base |
|---|---|---|
| "Pense passo a passo" e plano detalhado de raciocínio | Instrução geral mais effort | [2]; estudo independente [4] |
| Pedir o raciocínio na resposta (`<thinking>`, "Thought:") | Pode ser recusado com `reasoning_extraction`; ler o resumo dos blocos de thinking | [2] e os três guias |
| Prefill da resposta | Erro 400 desde o Claude 4.6; usar structured outputs ou instrução direta | [2] |
| `budget_tokens` | Erro 400 desde o 4.7; usar effort | [2] |
| "CRÍTICO: você DEVE usar esta tool" | "Use esta tool quando..." O tom agressivo causa uso em excesso (relatado no Opus 4.5 e 4.6) | [2] |
| System prompt cheio de regras | Cortar e carregar contexto sob demanda | [3] |
| Editar o system prompt no meio da conversa | Pode dar erro 400; mandar a instrução em mensagem nova | Três guias |

**[fato]** A Anthropic removeu mais de 80% do system prompt do Claude Code para modelos como Opus 5 e Fable 5, sem perda mensurável nas avaliações internas de coding. [3]
**Ressalva:** vale para coding, no harness deles e em modelos anteriores aos daqui. É motivo para testar um prompt menor, não prova de que o seu pode encolher igual.

## 4. Ajuste por modelo

| Se você observar... | Opus 5.6 | Sonnet 5.6 | Haiku 5.5 |
|---|---|---|---|
| Autonomia ruim | Cauteloso demais: dizer quando seguir e quando perguntar | Pergunta demais **e** muda o que não foi pedido: "siga até o fim" mais "faça a menor mudança completa" | Para cedo em `low` com prompt longo: subir para `medium` ou pedir conclusão |
| Pesquisa ruim | Lê demais: buscas estreitas (não usar em coding) | Busca demais: poucas por vez, parar com boa fonte | Busca de menos: informar a data e o que muda com o tempo |
| Resposta ruim | Concisa demais em texto jurídico; erra conta quando pedem só o número | Relatório omite falhas e suposições: pedir explicitamente | Diz que terminou sem testar: exigir checagem real |
| Regra ignorada | O prompt de autonomia reduz a adesão a regras | Reforço no system prompt: cerca de 90% de adesão, contra 60% | Mesmo reforço, com `high` |
| Formato estranho | Remover regras velhas de estilo | Segue à risca: regra contra markdown elimina quase todas as listas | Raciocínio vaza no texto: `medium` com thinking |

**[inferência]** O mesmo prompt não serve bem aos três. "Seja mais autônomo" corrige o Opus e pode piorar as mudanças não pedidas do Sonnet. "Busque menos" ajuda Opus e Sonnet e agrava o Haiku.

## 5. Evidência: consenso, controvérsia e lacuna

**Chain of thought.** **[fato]** Em estudo da Wharton com GPQA Diamond, pedir passo a passo a modelos de raciocínio mudou a média em +2,9%, +3,1% e −3,3%, com 20–80% mais tempo. [4]

**Persona.** A doc da Anthropic recomenda dar um papel, para foco e tom. [2] **[fato]** Outro estudo da Wharton testou seis modelos: persona de especialista não melhorou a acurácia de forma consistente. [5]
**[opinião]** As duas coisas convivem: use papel para tom e escopo, não para esperar mais acerto.

**Exemplos (few-shot).** Aqui a própria Anthropic diverge:

- A doc recomenda de 3 a 5 exemplos e os chama de uma das formas mais confiáveis de guiar formato, tom e estrutura. [2]
- O post de julho diz que, em uso de tools, exemplos estreitam a exploração, e prefere tool bem desenhada, com parâmetros expressivos e enums. [3]
- **[inferência]** Não é contradição total: exemplo para **formato de saída**, interface para **uso de tool**.

**Compaction ou contexto novo.** A doc geral sugere considerar uma janela nova, retomando o estado pelos arquivos. [2] O guia do Sonnet 5.6 manda usar compaction em vez de limpar thinking e tool results antigos. São operações diferentes, mas a escolha pede teste. Ver [context-compaction](context-compaction.md).

**Limites:**

- Os estudos da Wharton usaram modelos antigos (o único Claude é o Sonnet 3.5) e só múltipla escolha.
- Não encontrei, nesta busca, avaliação independente de técnicas de prompt em Opus 5.6, Sonnet 5.6 ou Haiku 5.5.

## 6. Aplicação prática

### Esqueleto de prompt **[opinião]**

Junta as técnicas da seção 2. Remova o que a tarefa não precisar.

```xml
<context>
Para quem é, para que serve e por que importa.
</context>

<documents>
  <document index="1">
    <source>nome-do-arquivo</source>
    <document_content>...</document_content>
  </document>
</documents>

<task>
Verbo de ação + resultado esperado.
</task>

<constraints>
Limite e motivo do limite.
O que está fora do escopo.
Quando parar e perguntar.
</constraints>

<output_format>
Formato, tamanho e, se o formato for rígido, 3 a 5 exemplos variados.
</output_format>

<done_when>
Critério verificável. O que não foi testado deve ser dito.
</done_when>
```

### Processo

```mermaid
flowchart TD
    A[Definir casos de teste] --> B[Rodar o prompt atual em medium]
    B --> C{Qual falha apareceu?}
    C -- nenhuma --> D[Testar effort menor e prompt menor]
    C -- profundidade --> E[Mudar o effort]
    C -- comportamento --> F[Somar uma instrução do guia do modelo]
    C -- regra que não pode falhar --> G[Impor no código]
    D --> H[Medir de novo]
    E --> H
    F --> H
    G --> H
    H --> C
```

### Para um harness

- Guardar o system prompt **por modelo**, com cada instrução ligada à falha que a motivou. Sem isso, ninguém sabe o que pode sair na próxima versão.
- Tratar o prompt como código: versão, teste de regressão e remoção do que não muda o resultado.
- Colocar a regra da tool na descrição da tool, não repetida no system prompt. [3]
- Preservar a origem do texto: usuário, tool e harness em canais separados.
- Permissão se aplica no código. Mesmo com reforço, cerca de 90% de adesão não é controle de segurança.

## 7. A testar

1. Ablação do system prompt: remover um bloco por vez e medir nos três modelos.
2. Exemplos contra enum e descrição melhor, na mesma tool.
3. Pedido de autoverificação no Opus 5.6: ganho de acerto contra tokens gastos.

## 8. Fontes

Consultadas em 2026-12-29.

1. [Models overview](https://platform.claude.com/docs/en/models/overview), Anthropic
2. [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), Anthropic
3. [The new rules of context engineering for Claude 5 generation models](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models), Anthropic, 2026-07-24 (lido por extração, não na íntegra)
4. [The Decreasing Value of Chain of Thought](https://gail.wharton.upenn.edu/research-and-insights/tech-report-chain-of-thought/), Wharton, 2025-06 (lido por extração)
5. [Prompting Science Report 4: personas](https://gail.wharton.upenn.edu/?p=17231), Wharton, 2025-12 (lido por extração)
6. Guias por modelo: [Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6), [Sonnet 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6), [Haiku 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5)
