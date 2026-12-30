# Engenharia de prompt para modelos abertos de código

**TL;DR:** em modelo aberto, o texto do prompt pesa menos que o encaixe com o modelo: devolver o raciocínio intacto, usar o parser e o sampling certos, escolher o effort e dar poucas tools com schema rígido. Os fornecedores quase não publicam técnica de redação; o Kimi é a exceção. A evidência independente aponta na mesma direção: mudar só o harness move o resultado em vários pontos.

- **Consulta:** 2026-12-29
- **Relacionado:** [engenharia de prompt para Claude](prompt-engineering-claude.md), [context-compaction](context-compaction.md)
- **Leitura:** quase todas as páginas foram lidas por extração, não na íntegra. O que veio só de resumo de busca está marcado com **(R)**.

"Aberto" aqui significa pesos para baixar. Várias licenças são próprias e têm condições; leia antes de uso comercial.

## 1. Quais modelos

Terminal-Bench 4.1 rodado pela Artificial Analysis, com o mesmo harness para todos, relatado em [1] (checado pelo autor em 2026-12-10):

| Modelo | Terminal-Bench 4.1 | US$ por MTok (input / output) | Licença |
|---|---|---|---|
| Kimi K3.1 Pro | 68,2% | 2,00 / 10,00 | Própria |
| Amazon Ergo | 49,0% | 1,00 / 3,00 | Própria |
| GLM-5.3 | 40,9% | 1,40 / 4,40 | Própria |
| Tencent Hy4 | 37,9% | 0,83 / 2,50 | Própria |
| Ling 3.2 Flash | 35,4% | 0,075 / 0,22 | MIT |
| MiMo-V2.6-Pro | 35,4% | 0,43 / 0,87 | MIT |
| DeepSeek V4.1 Flash 1017 | 32,3% | 0,30 / 1,20 | MIT |
| Qwen4-35B-A3B | 21,2% | 0,06 / 0,36 | Apache 2.0 |

- **GLM-5.4:** pesos publicados em 2026-12-23 [2] (R), depois desse ranking. Não achei nota independente dele.
- **Para uma GPU:** Qwen4-35B-A3B e Qwen3.8-27B, ambos Apache 2.0. O segundo relata 61,7% no SWE-bench Pro [3] (R), número que não é comparável com a tabela.
- **Cuidado com nota de fornecedor:** o DeepSeek V4.1 Flash relata 90,6% no Terminal-Bench 2.1 (R) e fez 32,3% no 4.1 independente. São versões e harnesses diferentes, então a distância não mede exagero, mas mostra que os números não se misturam.

**[opinião]** Qualidade: Kimi K3.1 Pro. Licença permissiva via API: DeepSeek V4.1 Flash. Local: um dos Qwen. Este doc detalha Kimi, GLM, DeepSeek, Ergo e Qwen4; não li a documentação de Hy4, Ling, MiMo e Qwen3.8.

## 2. Configuração por modelo

**[fato]**, conforme a documentação de cada fornecedor.

| | Kimi K3.1 Pro [4] | GLM-5.3 / 5.4 [5][6] | DeepSeek V4.1 Flash [7][8] | Amazon Ergo [9] | Qwen4-35B-A3B [10][11] |
|---|---|---|---|---|---|
| Thinking | Sempre ligado | Sempre ligado | Pode desligar | Sempre ligado | Ligado por padrão, pode desligar |
| Effort | `low`, `high`, `max` | `low`, `high`, `max` (5.3) | 1 a 100 nos pesos; níveis nomeados na API | Nenhum listado | Quatro níveis (R) |
| Effort padrão | `max` | `max` (5.3) | n/d | n/a | `high` (R) |
| Temperature / top_p | Fixos em 1,0 / 0,95: omitir | 1,0 no exemplo | 1,0 / 0,95 ou 1,0 | 1,0 / 0,99 | 1,0 / 0,95, top_k 20; sem thinking, 0,7 / 0,8 |
| Devolver o raciocínio | Sim, mensagem inteira | Sim, sem editar nem reordenar | Sim, em requisição com tools; senão erro 400 (R) | Não documentado | Preservado por padrão (R) |

Armadilhas:

- **GLM-5.3:** `thinking: disabled` faz a requisição falhar. Trocar para `enabled` com effort `low` antes de mudar o ID do modelo. [5]
- **GLM-5.3 na API comum:** o raciocínio antigo é descartado por padrão. Usar `clear_thinking: false`. No 5.4, já vem preservado. [6]
- **DeepSeek:** não há chat template Jinja; usar o encoder oficial. [7] Na API oficial, `temperature` é aceita e ignorada com thinking ligado (R). [8]
- **Qwen4:** um guia de terceiros relata que o model card usa `off` para desligar o thinking e a receita do vLLM usa `none`, e que valor inválido pode ser ignorado sem erro (R). [12] Conferir na resposta se o thinking parou mesmo.
- **Provedor:** a Tencent Cloud orienta devolver só o `content` no DeepSeek V4.1 Flash (R) [13], o oposto da API oficial. **[inferência]** O contrato é do par modelo e provedor, não do modelo.

## 3. O que fazer no prompt

A única orientação detalhada que achei é a do Kimi K3, versão anterior ao K3.1 Pro. [14][15] Aplicar aos outros é **[inferência]**.

| Prática | Como |
|---|---|
| System prompt curto | Papel, fluxo de trabalho e limites de qualidade. Nada além disso no começo |
| Regra de tool fica na tool | Não repetir no prompt o que o schema já diz |
| Formato por schema, não por texto | `required`, `enum`, `additionalProperties: false`. Erro de parâmetro se corrige no schema |
| Poucas tools | Só as da tarefa. Catálogo grande: uma tool de busca e carga sob demanda |
| Forçar só o primeiro passo | `tool_choice: "required"` no primeiro turno, depois `"auto"` |
| Erro como dado | Devolver a falha da tool em resultado estruturado para o modelo corrigir |
| Separar fato de inferência | Pedir que declare lacunas e não invente fontes |
| Definir o effort antes | Escolher pela complexidade, antes da conversa começar |

Para código, some:

- **Exigir teste da própria mudança.** O card do Ergo recomenda isso, porque a primeira tentativa erra mais que a dos melhores modelos fechados, e ele pode errar com confiança. [9]
- **Effort alto em tarefa complexa.** A Z.ai recomenda `max` para código. [5] Há relato de que o card do Qwen4 avisa que effort baixo pode sair caro em agente, por causar novas tentativas (R). [16]
- **Não pedir "pense passo a passo".** **[inferência]** Todos raciocinam por padrão, e o ganho é pequeno em modelos de raciocínio. Ver [a seção de evidência do doc do Claude](prompt-engineering-claude.md#5-evidência-consenso-controvérsia-e-lacuna).

## 4. O que muda em relação ao Claude

| Tema | Claude atual | Modelos abertos daqui |
|---|---|---|
| Effort padrão | `medium` | `max` no Kimi e no GLM-5.3: definir explicitamente, ou pagar por isso |
| Raciocínio no histórico | Devolver os blocos sem alterar | Igual, mas em campo próprio (`reasoning_content`), que client genérico costuma perder |
| Parser e template | Problema do fornecedor | Problema seu, se hospedar |
| Recusa por classificador | Estado próprio (`refusal`) | Não vi equivalente nas páginas lidas |
| Orientação de prompt | Guia por modelo, com efeitos medidos | Quase só parâmetros |

O que se repete nos dois lados: prompt enxuto, regra na descrição da tool, enum em vez de explicação e teste obrigatório.

## 5. Evidência

- **[fato]** Mantendo o modelo e trocando só o harness, um estudo cita alta de 69,7% para 77,0% no Terminal-Bench 2 e variação de até 15 pontos no SWE-bench Verified (R). [17]
- **[fato]** No UnityBench, o DeepSeek V4 Flash fez 65,0 no harness do fornecedor e 38,7 no OpenCode. Ver [ai-unity-development](../software-engineering/ai-assisted-dev/ai-unity-development.md), seção 4.1.
- **[fato]** Em ablação de um harness de coding, tools, middleware e memória melhoraram o resultado isoladamente; o system prompt sozinho **piorou** (R). [18]
- **[fato]** Com Qwen 3.6 Plus e MiniMax M2.5 em três harnesses abertos, o tipo de falha seguiu o harness, não o modelo (R). [19] São 50 tarefas.
- **[fato]** Nos logs do gpt-oss-120b, uma falha importante foi chamar tools que não existiam; os autores ligam a diferença de nota ao harness e ao formato de chat próprio (R). [20]
- **[fato]** Encurtar resultados antigos de tool e reagir a repetição melhorou o acerto com os pesos fixos, em mais de um modelo (R). [21]

**[inferência]** Preservar o raciocínio e encurtar tool results antigos não se contradizem: um mexe no que o modelo pensou, o outro no que as tools devolveram. O custo de cache é a parte a medir.

**Limites:**

- Os estudos usam gerações anteriores às da seção 1.
- Não achei teste independente de **redação** de prompt nestes modelos. A seção 3 é orientação de fornecedor.
- O ranking da seção 1 vem de um blog que cita a Artificial Analysis, não da página dela.

## 6. Checklist para o harness

1. Guardar a mensagem inteira do assistant, com raciocínio e tool calls, e devolvê-la sem alterar.
2. Ter um perfil por par modelo e provedor: sampling, effort, forma de desligar thinking, parser.
3. Validar os argumentos contra o schema e rejeitar tool desconhecida com erro estruturado.
4. Limitar rodadas e detectar chamada repetida.
5. Tratar `finish_reason: "length"` e resposta final vazia como erro.
6. Reservar output para o raciocínio, que conta no limite. O DeepSeek recomenda pelo menos 256K. [7]
7. Só declarar pronto depois de teste executado pelo harness.

**[opinião]** Fazer os itens 1 a 3 antes de mexer em qualquer frase do prompt. Se o raciocínio se perde ou o parser falha, nenhuma redação compensa.

## 7. A testar

1. Mesmo modelo com e sem o raciocínio devolvido: acerto, custo e acertos de cache.
2. System prompt longo contra um de três linhas, com as mesmas tools.
3. Effort `low`, `high` e `max` em tarefas próprias: custo por tarefa **concluída**, não por requisição.

## 8. Fontes

Consultadas em 2026-12-29. **(R)** indica que li só o resumo da busca.

1. [Best open-weight models for coding agents](https://baudwell.com/blog/best-open-weight-coding-models), Baudwell (secundária)
2. [Z.ai releases GLM-5.4 weights](https://rits.shanghai.nyu.edu/ai/z-ai-releases-glm-5-4-weights-for-its-754b-loop-transformer), NYU Shanghai (R)
3. [The 10 best open-weight LLMs for coding](https://hashnode.com/blog/best-open-weight-llms), Hashnode (secundária, R)
4. [Kimi K3.1 Pro quickstart](https://platform.kimi.ai/docs/guide/kimi-k3-1-pro-quickstart.md), Moonshot AI
5. [GLM-5.3](https://docs.z.ai/guides/llm/glm-5.3.md), Z.ai
6. [Thinking Mode](https://docs.z.ai/guides/capabilities/thinking-mode.md), Z.ai
7. [DeepSeek-V4.1-Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash), model card
8. [Thinking Mode](https://api-docs.deepseek.com/guides/thinking_mode/), DeepSeek (R)
9. [Amazon Ergo](https://huggingface.co/Amazon-FMR/Ergo), model card
10. [Qwen4-35B-A3B no vLLM](https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B), vLLM (R). Não consegui abrir o model card original
11. [How to use Qwen4-35B-A3B](https://www.orcarouter.ai/blog/qwen4-35b-a3b-usage-playbook), OrcaRouter (secundária, R)
12. Mesma fonte de 11
13. [DeepSeek na Tencent Cloud](https://www.tencentcloud.com/document/product/1300/80633) (R)
14. [Montar um agente com o Kimi K3](https://platform.kimi.com/docs/guide/use-kimi-k3-to-setup-agent.md), Moonshot AI
15. [Kimi K3 tool calling best practices](https://platform.kimi.ai/docs/guide/kimi-k3-tool-calling-best-practice.md), Moonshot AI
16. [Apa itu Qwen4-35B-A3B](https://apidog.com/id/blog/what-is-qwen-4-35b-a3b), Apidog (secundária, R)
17. [Stop Comparing LLM Agents Without Disclosing the Harness](https://arxiv.org/html/2605.23950), 2026-05 (R)
18. [Agentic Harness Engineering](https://arxiv.org/html/2604.25850v2), 2026-04 (R)
19. [The Scaffold Effect in Coding Agents](https://icml.cc/virtual/2026/82739), ICML 2026 (R)
20. [Harness e gpt-oss](https://arxiv.org/pdf/2604.00362), 2026-04 (R)
21. [Same Model, Different Harness](https://huggingface.co/papers/2608.26218), 2026-08 (R)
