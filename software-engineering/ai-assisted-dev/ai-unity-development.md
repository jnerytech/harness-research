# Desenvolvimento com agentes de IA na Unity 6.7 LTS: CLI, MCP, skills e harness

Consulta das fontes: 2026-12-29. **(C)** = lido no código ou nos docs do repo clonado; **(R)** = página lida via resumo; **(B)** = só trecho de busca. Docs irmãos: [Godot](ai-game-development.md) e [Unreal](ai-unreal-development.md).

**Nada aqui foi executado na Unity.** Só o hook da seção 5.3 foi testado, com uma CLI falsa.

## 1. TL;DR

- A versão estável atual é a **6.7 LTS** (09/12/2026). A Unity 7 está em beta desde 14/12: teste, mas não lance nela.
- A Unity é a mais pronta das três engines para agentes com shell: tem **CLI oficial** que controla o editor aberto, com exit codes confiáveis, e plugin oficial de skills. O MCP antigo, dentro do AI Assistant, foi descontinuado.
- Em benchmark, os melhores pares ficam perto de **72 de 100**, e o harness do próprio fornecedor do modelo empatou ou venceu o harness feito para Unity na maioria dos casos.

## 2. Problema que resolve

O ciclo é agir, observar e corrigir. Onde ele quebra em cada engine:

| Ponto | Godot 4.8 | Unreal 5.9 | Unity 6.7 |
|---|---|---|---|
| Cenas e assets | Texto simples | Binário | YAML, mas com `fileID` e GUID frágeis |
| Quem controla o editor | MCP da comunidade | MCP oficial | **CLI oficial**, com MCP opcional |
| Exit code de testes | Precisa de adaptador | Não confiável | **0 passou, 8 falhou, outros = sem veredito** |
| Armadilha própria | API do Godot 3 | Blueprint | `.meta` perdido, estado estático, editor sem foco |

As armadilhas da Unity:

1. **`.meta` ausente.** A Unity gera outro GUID e quebra as referências em silêncio (C).
2. **Editor sem foco congela no frame 1.** O status diz "playing" e o screenshot parece normal (C).
3. **Estado estático sobrevive entre execuções.** Projetos novos entram em Play Mode sem domain reload por padrão [1]; campo `static` não reiniciado causa bug só na segunda vez [2].
4. **Safe Mode.** Se o editor *abre* com erro de compilação, o pacote Pipeline não carrega e a CLI não conecta (C).

## 3. Abordagens e trade-offs

```mermaid
flowchart TD
    A[Claude Code] --> B[Edita .cs]
    A --> C[unity command: cena, prefab, asset no editor aberto]
    B --> D[unity recompile]
    C --> D
    D -- exit 6 --> A
    D -- exit 12 --> X[Sem editor: não se sabe se compila]
    D -- 0 --> E[unity test, EditMode primeiro]
    E -- exit 8 --> A
    E -- 0 --> F[Play Mode: frames avançam? estado certo?]
    F -- não --> A
    F -- sim --> G[Playtest humano]
```

### 3.1 CLI oficial

São duas peças: a **Unity CLI** (`unity`), que funciona com qualquer versão do editor, e o pacote **Pipeline** (`com.unity.pipeline`), que a deixa controlar um editor aberto da Unity 6.0 em diante [3]. Versão mais recente lida: **1.4.0**, de 17/12/2026 [4].

| Objetivo | Comando | Precisa de editor aberto? |
|---|---|---|
| Instalar a ponte no projeto | `unity pipeline install` | Não |
| Achar um comando | `unity commands --grep <termo>` | Não |
| Integridade do projeto | `unity projects verify` | **Não**, nem licença nem rede |
| Compila? | `unity recompile` | **Sim** |
| Criar e alterar cena | `unity command gameobject create` | Sim |
| Rodar C# no editor | `unity command script eval '<código>'` | Sim |
| Testes | `unity test <projeto> --mode EditMode` | **Recusa** projeto aberto no editor |
| Docs da versão do projeto | `unity docs <Classe>` | Não |

Tudo da tabela vem da skill oficial (C).

- **[fato]** `unity recompile`: 0 compilou, 6 tem erro, **12 não achou editor, logo não se sabe**. É a distinção que faltava no Godot e na Unreal.
- **[fato]** `unity test` e o editor aberto não convivem no mesmo projeto. Saídas: testar pelo Pipeline, com o editor aberto, ou usar um worktree por agente.
- **[fato]** A Unity manda não editar `.unity`, `.prefab` e `.asset` à mão com o editor aberto: a mudança fica invisível até reimportar e os IDs são fáceis de errar.
- **[fato]** A CLI teve breaking changes nas três versões de dezembro [4]. Confirme os comandos com `unity commands` em vez de confiar na memória do modelo.
- **[fato]** O uso anônimo vem ligado; desligue com `unity analytics opt-out`. (C)

### 3.2 CLI ou MCP?

- **[fato]** A Unity descontinuou o servidor do pacote `com.unity.ai.assistant`. O modo `unity mcp`, da CLI, segue suportado [3].
- **[fato]** Orientação oficial: agente com shell usa `unity command`; MCP é para quem não tem shell. O motivo dado é velocidade e menos tokens [3]. **Não achei a medição da Unity.**
- **[opinião]** Com Claude Code, use a CLI e não instale MCP nenhum no começo.

| Servidor da comunidade | Versão lida | Unity | Observação |
|---|---|---|---|
| [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp/tree/2194c9c5d799f7a971507366e30cf3b4b8eddba8) | 10.4.1 | 2021.3+ | O mais popular. Mantido pela Aura, que vende assistente. **Útil para projeto anterior à Unity 6** |
| [IvanMurzak/Unity-MCP](https://github.com/IvanMurzak/Unity-MCP/tree/62f7152ef413827ec884941dcc64eddc75213e46) | 3.5.2 | 2022.3+ | Tools também dentro do jogo compilado. **O padrão é a nuvem do autor**; escolha o modo local |
| [Unity-Skills](https://github.com/Besty0728/Unity-Skills/tree/b61ebebf09d55afc9b60addb9918275723f029f0) | commit de 29/12 | 2022.3+ | Simulação prévia, auditoria e desfazer por tarefa |
| [CoderGamester/mcp-unity](https://github.com/CoderGamester/mcp-unity/tree/d572dc88f1b982a0fdfc09cd14cfdfd760b658e8) | 1.5.0 | n/d | Menor; sem vantagem clara |

Capacidades conforme os repositórios (C).

### 3.3 Skills

- **[fato]** O [plugin oficial](https://github.com/Unity-Technologies/unity-agent-plugin/tree/c2eab5cfcc8a55234e43e3d7935742c1e4032710) (0.1.12-beta) reúne 38 guias: CLI, Pipeline, UI, física, URP, multiplayer, profiling, compras e outros.
- **[fato]** Ele registra **uma única skill**, `using-unity`, que é um índice. O modelo lê só o guia necessário. Custo fixo: cerca de 0,1 mil tokens, mais um lembrete por sessão, contra 3 a 8 mil dos pacotes grandes vistos no Godot e na Unreal. (C, medida nossa: caracteres ÷ 4)
- **[fato]** A licença é a Unity Companion License, não MIT: vale para projetos dependentes da Unity.
- **[opinião]** Use só o oficial. Não vi lacuna que justifique um segundo pacote geral.
- Não achei medição do efeito dessas skills.

### 3.4 Harness

**[opinião]** Claude Code puro, no terminal. Aqui a recomendação tem mais apoio do que nas outras engines, pela seção 4.1.

## 4. Evidência

### 4.1 UnityBench-Mini3D [5] (R): 77 tarefas, 32 pares de modelo e harness

A nota é a fração média de testes que passam em cada tarefa, **não** a porcentagem de tarefas resolvidas. Não compare com GameDevBench ou CraftBench-UE.

O mesmo modelo em harnesses diferentes:

| Modelo | Harness do fornecedor | Codely (feito para Unity) | OpenCode (genérico) |
|---|---|---|---|
| Opus 5 | **71,8** (Claude Code) | 68,8 | n/d |
| GPT-5.6 Sol | **72,5** (Codex) | 62,3 | 61,3 |
| Grok 4.6 | **70,6** (Grok Build) | 63,9 | n/d |
| DeepSeek V4 Pro | **70,5** | 63,1 | n/d |
| DeepSeek V4 Flash | **65,0** | 61,7 | 38,7 |
| Kimi K3 | 66,4 | 66,2 | 62,0 |
| Qwen 3.8 Max | 62,3 | **66,7** | n/d |

- **[inferência]** O harness pesa muito: o V4 Flash vai de 38,7 a 65,0. Mas "feito para Unity" só venceu o do fornecedor em um dos sete.
- **[fato]** Tirar do Codely as tools de engine via MCP e forçar o shell **piorou** a nota: −5,8 (GPT-5.6 Sol), −7,4 (GLM 5.2), −2,0 (Kimi K3).
- **Cuidado ao ler isso:** a comparação é com shell comum, dentro de um harness desenhado para as tools. **Não testa a Unity CLI com Pipeline**, que também dá acesso ao editor. Apoia "acesso à engine ajuda", não "MCP vence CLI".
- **[fato]** Tirar a entrada de imagem **melhorou** um pouco a nota (+1,0 a +1,9). Os agentes raramente capturavam ou olhavam frames.
- **[fato]** Por dificuldade: 80,9 nas fáceis, 35,2 nas difíceis.
- **[fato]** Falha de compilação é rara: até 3% na maioria dos harnesses.
- **Ressalvas:** os autores são da Unity China, dona do Codely (o que torna mais crível o resultado contra ele); uma tentativa por tarefa.

### 4.2 Conflito com o Godot: imagem ajuda ou não?

No [GameDevBench](ai-game-development.md), vídeo do jogo ajudou. No UnityBench, remover imagem não prejudicou. **[inferência]** Os testes medem coisas diferentes: lá, instruir o agente a gravar e olhar; aqui, bloquear a entrada de imagem de agentes que mal a usavam. A skill oficial da Unity vai pelo meio: ler console e estado primeiro, sem screenshot por padrão.

### 4.3 Tokens

- **[fato]** O autor do Unity-MCP comparou uma tool por ação com poucas tools compactas: 59 de 60 tarefas nos dois casos, com **5,3x menos tokens** no compacto [6]. Teste do próprio autor, um modelo só.
- **[fato]** Um índice de código e assets cortou 53% dos tokens em 28 perguntas sobre dois projetos [7]. Teste do fabricante, **sem medir se as respostas estavam certas**.

### 4.4 O que é moda ou não está provado

| Afirmação | Status |
|---|---|
| "Harness especializado em Unity é melhor" | **Contrariado** em 5 de 7 modelos; empate em 1 |
| "CLI gasta menos que MCP" | Plausível, **alegado pela Unity**, sem medição que eu achasse |
| "Mais tools é melhor" | **Contrariado** por [6], com ressalva de autoria |
| "Agente faz o jogo inteiro" | Longe: 35,2 nas tarefas difíceis |

## 5. Aplicação prática

### 5.1 6.7 LTS ou Unity 7?

- **[fato]** A 6.7 tem dois anos de suporte; a Unity 7 está prometida para o início de 2027 [1].
- **[opinião]** Projeto novo: 6.7 LTS com URP. O caminho para a 7 é incremental, ao contrário do salto da Unreal 5 para a 6.
- Para o agente não criar dívida [2] (R, fonte secundária): nada de Built-in Render Pipeline, não usar `Environment.Exit`, não depender de `DEVELOPMENT_BUILD` e sempre reiniciar campos `static`.

### 5.2 Setup recomendado para Claude Code **[opinião]**

1. Git com LFS, `.meta` versionados e serialização em texto, como em [game-development](../practices/game-development.md).
2. Instale a Unity CLI, que também vem com o Hub. No projeto:

```bash
unity pipeline install
unity analytics opt-out
```

3. No Claude Code:

```
/plugin install unity@claude-plugins-official
```

4. O hook da seção 5.3.
5. `CLAUDE.md` curto:

```markdown
# CLAUDE.md
- Unity 6.7 LTS, URP, C#. Regras do jogo em classes C# puras; MonoBehaviour fino.
- Cena, prefab e asset: use `unity command` no editor aberto. Não edite o YAML à mão.
- Todo arquivo criado, movido ou apagado em Assets leva o .meta junto.
- Passe sempre `--project-path`. Não sabe o comando? `unity commands --grep <termo>`.
- Depois de mudar código: `unity recompile`. Exit 12 quer dizer "não sei", não "ok".
- Teste EditMode antes de PlayMode. Não feche o editor do usuário para rodar teste.
- Em Play Mode, confirme que `Time.frameCount` avança antes de confiar em screenshot.
- Reinicie campos static ao entrar em Play Mode.
- Diga o que ficou sem verificar.
```

6. Agentes em paralelo: um worktree e **um editor por worktree**.

### 5.3 Hook de encerramento

`.claude/hooks/unity-verify.sh`, registrado no evento `Stop` como no [experimento do Godot](../../experiments/2026-12-29-godot-cli-agent-loop.md).

**Status:** testado com uma CLI falsa nos casos sem mudança, tudo certo, não compila, sem editor, projeto inconsistente e segunda chamada. **Não foi testado com a Unity CLI real nem dentro do Claude Code.** Os exit codes vêm da documentação oficial.

```bash
#!/usr/bin/env bash
# Stop hook: não encerra com projeto quebrado ou sem verificação.
grep -q '"stop_hook_active": *true' && exit 0
cd "$CLAUDE_PROJECT_DIR" || exit 0
git status --porcelain -- Assets Packages ProjectSettings | grep -q . || exit 0

OUT="$(unity projects verify . 2>&1)" || {
  printf 'Projeto inconsistente (.meta, GUID ou manifest):\n%s\n' "$OUT" >&2; exit 2; }

OUT="$(unity recompile --project-path "$PWD" 2>&1)"; CODE=$?
case $CODE in
  0)  exit 0 ;;
  12) printf 'Nenhum Editor respondeu: não se sabe se compila. Diga isso ao usuário.\n%s\n' "$OUT" >&2 ;;
  *)  printf 'Falha ao compilar (exit %s):\n%s\n' "$CODE" "$OUT" >&2 ;;
esac
exit 2
```

Ele não roda testes, porque `unity test` recusa projeto aberto. Os testes ficam para o CI ou para um worktree.

### 5.4 O que delegar

| Delegue | Acompanhe de perto | Não delegue |
|---|---|---|
| Regras em C# puro e testes EditMode | Montagem de cena e nível (67,1) | Diversão, *feel*, direção de arte |
| Scripts de editor, build, CI | UI e animação (71,1 e 69,7) | Troca de versão major |
| Partículas e shaders simples (80,4) | Refactor que move assets | Compras e anúncios sem revisão |

Notas do Opus 5 no Claude Code [5].

### 5.5 Segurança

- **[fato]** O `eval` não pode ser desligado. Escondê-lo do MCP não impede um agente com shell de chamá-lo [8].
- **[fato]** Antes da versão 0.8.0, o servidor do Pipeline escutava em todas as interfaces de rede, embora exigisse token [8]. Atualize.
- **[fato]** O servidor de runtime vem desligado nos builds. Deixe assim no que for lançado [8].
- A Unity recomenda trabalhar em branch e tratar a sessão do agente como privilegiada [8].
- Para declaração de IA na Steam, vale a seção 5.5 do [doc de Godot](ai-game-development.md).

### 5.6 Ideias para um harness próprio

- **Exit code com semântica de retry:** a tabela oficial diz, para cada código, se repetir adianta. Separa "falhou" de "não sei".
- **Uma skill índice** no lugar de dezenas de descrições no contexto.
- **Busca de comando** (`--grep`) que devolve a linha pronta para executar.
- **Prova de vida antes de observar:** confirmar que o frame avança antes de confiar no screenshot.
- **Verificação barata sem engine:** `projects verify` roda sem editor, licença ou rede.

## 6. Comparação das três engines

| | Godot 4.8 | Unreal 5.9 | Unity 6.7 LTS |
|---|---|---|---|
| Primeira camada | CLI + hook próprio | MCP oficial | CLI oficial |
| Suporte oficial a agentes | Não | Sim, experimental | Sim |
| Linguagem que favorece o agente | GDScript tipado ou C# | C++, não Blueprint | C# |
| Risco de versão | Baixo | **Alto:** UE6 troca o modelo de gameplay | Médio: Unity 7 é incremental |
| Isolar e automatizar | Mais fácil: binário de cerca de 65 MB | Mais pesado | Exige editor e licença |

**[opinião]** Para aprender e experimentar harness, **Godot**, pelo ciclo rápido e aberto. Para produzir um jogo com agente hoje, **Unity**, pelo ferramental. **Unreal** quando o visual justificar o peso. Os benchmarks não permitem comparar engines entre si: tarefas, modelos e notas são diferentes.

## 7. Fontes

Consultadas em 2026-12-29.

1. Unity, [Unity 6.7 LTS is here](https://unity.com/blog/unity-6.7-lts-is-now-available) (R)
2. AI Game Dev, [Unity 7 Beta](https://ai-game.dev/blog/unity-7-beta-coreclr-csharp-14) (R, do autor do Unity-MCP; cita as release notes oficiais)
3. Unity, [Replace the MCP server with the Unity CLI](https://docs.unity.com/en-us/unity-cli/replace-mcp-server-unity-cli) (R) e a skill `unity-cli` do plugin oficial (C)
4. Unity, [Unity CLI release notes, dezembro](https://docs.unity.com/en-us/unity-cli/release-notes/2026/december) (R)
5. Zhou et al., [UnityBench-Mini3D](https://arxiv.org/pdf/2610.35980) (R; apêndices não lidos)
6. Ivan Murzak, [Benchmark: compact tools](https://github.com/IvanMurzak/Unity-MCP/blob/62f7152ef413827ec884941dcc64eddc75213e46/docs/benchmark.md) (C)
7. [Unity Insight](https://arxiv.org/html/2609.27585v1) (R)
8. Unity, [Security and best practices](https://docs.unity.com/en-us/unity-cli/unity-cli-security) (R)

**Lacunas:** nada executado na Unity; CLI contra MCP não tem medição independente; preço e recursos do Unity AI ficaram fora; geração de assets não pesquisada.
