# Desenvolvimento de jogos com agentes de IA: Godot, MCP, skills, CLI e harness

Consulta das fontes: 2026-12-29. **(C)** = lido no código ou nos docs do repo clonado; **(R)** = página lida via resumo; **(B)** = só trecho de busca; **(T)** = testado por nós, ver [experimento](../../experiments/2026-12-29-godot-cli-agent-loop.md).

## 1. TL;DR

- Godot combina bem com agentes: cenas e scripts são texto, e a engine roda, valida e grava imagem pela linha de comando. Comece por CLI + hooks; MCP entra quando faltar olho ou mão no jogo em execução.
- O que tem evidência é o **feedback visual do jogo rodando**: GPT-5.4 subiu de 41,1% para 52,0% no GameDevBench. Não achei estudo controlado, em Godot, mostrando que um pacote de skills ou um MCP de editor melhora o resultado. Na Unreal há indício a favor do MCP em C++.
- Agentes acertam cerca de 70% de tarefas pequenas e ficam abaixo de 60/100 ao construir um jogo inteiro. Diversão, *feel* e direção de arte continuam com pessoas.

## 2. Problema que resolve

Um agente de código fecha o ciclo sozinho quando consegue **agir, observar e corrigir**. Em jogo, três coisas quebram esse ciclo:

1. **O erro é visual ou temporal.** Compila, mas o sprite está errado ou o pulo não funciona.
2. **A API mudou.** O treino mistura Godot 3 e várias versões 4.x. Pacotes de skills independentes apontam o mesmo sintoma: `yield`, `instance()`, `export var` [1][2][3].
3. **A engine não avisa direito.** O Godot sai com código 0 mesmo após erro de runtime (T).

## 3. Abordagens e trade-offs

```mermaid
flowchart TD
    A[Agente: Claude Code, Codex...] --> B[Edita .gd e .tscn]
    B --> C[CLI do Godot: import, carga, smoke]
    C -- erro --> A
    C -- ok --> D[Movie writer: imagem ou vídeo]
    D -- visual errado --> A
    D -- ok --> E{Precisa interagir?}
    E -- sim --> F[MCP de runtime: input, estado, tempo]
    F -- falhou --> A
    F -- ok --> G[Playtest humano]
    E -- não --> G
```

### 3.1 As quatro camadas

| Camada | Para que serve | Garante algo? | Custo |
|---|---|---|---|
| **CLI** | Importar, validar, testar, exportar, capturar | Sim, se a saída for lida direito | Quase zero |
| **Hooks** | Obrigar a verificação e barrar edição perigosa | Sim, executa sempre | Script para manter |
| **MCP** | Editor aberto e jogo em execução | Não, o modelo decide se chama | Processo extra, superfície de ataque |
| **Skills** | Conhecimento sob demanda | Não, precisa ser acionada | Contexto e desatualização |

**[opinião]** A ordem de adoção é a da tabela. A maioria dos guias começa pelo MCP, que é a camada mais visível, não a mais necessária.

### 3.2 CLI do Godot

Versão atual: **4.8**, estável desde 10/12/2026 [4] (B).

| Objetivo | Comando | Cuidado (T) |
|---|---|---|
| Importar assets | `godot --headless --path . --import` | Sai 0 mesmo com script quebrado |
| Checar um script | `godot --headless --path . --check-only --script res://x.gd` | Sai 1 em erro de parse, mas **acusa falso erro se o script usa autoload** |
| Rodar N frames | `godot --headless --path . --quit-after 120` | Sai 0 mesmo com `SCRIPT ERROR` |
| Gravar imagem ou vídeo | `godot --path . --write-movie out/f.png --fixed-fps 30 --quit-after 30` | Aborta com `--headless`; em Linux sem tela, use `xvfb-run` |
| API da versão instalada | `godot --headless --dump-extension-api-with-docs` | JSON de 12 MB: consulte por script, não jogue no contexto |
| Language server sem janela | `godot --headless --editor --path . --lsp-port 6005` | Respondeu ao `initialize`; não testamos o uso completo |
| Exportar | `godot --headless --export-release "<preset>" <saída>` | Não testado aqui |

- **[fato]** Por padrão, chamar método inexistente em objeto tipado passa no `--check-only`. Com `gdscript/warnings/unsafe_method_access=2` e `unsafe_property_access=2`, vira erro. (T)
- **[inferência]** Isso torna GDScript tipado um requisito do harness, não só estilo. O custo é tipar tudo, inclusive `@onready var box: ColorRect = $Box`.
- **[fato]** Dois autores de skills sugerem C# quando possível, porque o compilador pega o erro antes de rodar [2][5]. A contrapartida: C# não exporta para web no Godot 4 [2].

### 3.3 Servidores MCP

O Godot **não tem MCP oficial** [6] (B). Os abaixo são da comunidade.

| Servidor | Versão lida | O que cobre | Instala no projeto? | Quando usar |
|---|---|---|---|---|
| [godot-mcp-runtime](https://github.com/Erodenn/godot-mcp-runtime/tree/3b8a4f311d29f96af166632e710429d072a1f372) | 4.0.1 | 43 tools: edição headless, screenshot, input, profiling | Não: injeta um autoload e remove depois | **Primeira opção** para testar sem sujar o repo |
| [satelliteoflove/godot-mcp](https://github.com/satelliteoflove/godot-mcp/tree/590017fb75e4bdc70e9508252bb90610c97ea9af) | 4.4.0 | 21 tools: congela e avança o tempo do jogo, estado em JSON, tilemap | Sim, addon (4.5+) | Testar gameplay de forma reproduzível |
| [Godot AI](https://github.com/hi-godot/godot-ai/tree/7aab6347b8589367ff8830a46637ba9cd76fc1eb) | 4.6.8 | 47 tools, 210 operações: editor aberto, screenshot, input | Sim, addon (4.7+) e `uv` | Trabalhar junto com o editor aberto |
| [IvanMurzak/Godot-MCP](https://github.com/IvanMurzak/Godot-MCP/tree/5a230d34abd8ebb3c37a70baa1ec7978f54ebe42) | commit de 29/12 | Editor, build de C#, validação de GDScript | Sim, exige Godot .NET | Projeto C# |
| [tugcantopaloglu/godot-mcp](https://github.com/tugcantopaloglu/godot-mcp/tree/ec345ca0dfb19533776ffb91495c17bc89269c73) | 3.5.0 | 170 tools | Parcial | Só se faltar algo nos outros |
| [Coding-Solo/godot-mcp](https://github.com/Coding-Solo/godot-mcp/tree/1209744fad78f3998f98c7394fd0f6ef50da5281) | 0.1.1 | 14 tools: abrir, rodar, ler saída | Não | **Evite o pacote npm**, ver abaixo |

Capacidades conforme os repositórios (C). **Não executamos nenhum desses servidores.**

- **[fato]** O mais popular está defasado. O último commit do Coding-Solo (16/04/2026) corrige execução arbitrária de script via `add_node`/`create_scene`, mas o npm só tem a versão 0.1.1, de 03/02/2026. O comando `npx @coding-solo/godot-mcp`, que quase todo guia recomenda, instala a versão sem a correção. (C)
- **[fato]** Nenhum é sandbox. O godot-mcp-runtime avisa que não isola nada: até tools headless executam `_init` de autoloads. O Godot AI diz que um cliente autenticado roda código no editor com as permissões do usuário. (C)
- **[fato]** O Godot AI envia telemetria por padrão; desligue com `GODOT_AI_DISABLE_TELEMETRY=true`. (C)
- **[opinião]** O desenho do satelliteoflove é o melhor para estudar: separa tools de leitura e de escrita, tem `--read-only` e não duplica o que o agente já faz editando arquivo.

**Outras engines, para comparação**

- **Unity:** descontinuou o MCP embutido no AI Assistant e passou para a Unity CLI. Se o agente tem shell, recomenda comandos diretos, por serem mais rápidos e gastarem menos tokens [7] (R). `unity mcp` segue suportado. Análise completa em [ai-unity-development](ai-unity-development.md), que também compara as três engines.
- **Unreal:** a Epic tem MCP próprio dentro do editor desde a 5.8, ainda experimental [8] (B). Análise completa em [ai-unreal-development](ai-unreal-development.md).
- **[inferência]** A Unity chegou à mesma ordem defendida aqui: CLI primeiro, MCP para quem não tem shell.

### 3.4 Skills

| Pacote | Skills | Descrições no contexto* | Diferencial |
|---|---|---|---|
| [godogen](https://github.com/htdt/godogen/tree/07eaa1d11e82dc15bfdee1fcda994ec09cb6d965) | 2 | ~0,2 mil tokens | Armadilhas que falham em silêncio, captura, geração de assets |
| [ziva-sh/godot-skills](https://github.com/ziva-sh/godot-skills/tree/f3199da6413bc40bfb8733bd0189761c237c64cf) | 6 | ~1,0 mil | Pequeno; snippets checados na 4.7.2. O autor vende um plugin |
| [Qb-Lab/godot-agent-skills](https://github.com/Qb-Lab/godot-agent-skills/tree/11a983fa6a12ffab572bee9cece3dc6742147c92) | 15 | ~2,5 mil | **Hooks** para cena e verificação |
| [GodotPrompter](https://github.com/jame581/GodotPrompter/tree/c44b1fef14b518d203d1ac6fb47d3d6b0e97dd3b) | 60 | ~2,8 mil | Cobertura ampla, GDScript e C# |
| [EL4CTEO/godot-skills](https://github.com/EL4CTEO/godot-skills/tree/94f4bc909ae102d491c8e20521fccd480fdff365) | 23 | ~3,1 mil | **Scripts** que consultam a API instalada e editam cena pela engine; alvo 4.8 |
| [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/07bce98d05ba2a91b191a1e5fc543d9ea53dc6d1) | 82 | ~8,6 mil | 12 engines, com router |

\* Medida nossa: caracteres do frontmatter ÷ 4. É estimativa, e o harness pode truncar.

- **[opinião]** Instale **um** pacote geral. Para Godot 4.8, o EL4CTEO é o mais alinhado a harness, porque entrega ferramenta e não só texto. Do Qb-Lab, aproveite os hooks.
- **[fato]** O autor do godogen começou com planejador, arquiteto, subagente por tarefa, 828 linhas de referência e 860 páginas de docs. Removeu quase tudo, dizendo que os modelos passaram a fazer melhor sozinhos. (C) É relato de um autor, sem medição publicada.
- **[inferência]** Skill boa registra o que o modelo não descobre rápido: armadilha silenciosa, versão, comando. Tutorial de conceito geral envelhece e custa contexto.

### 3.5 Harness

| Opção | O que é | Observação |
|---|---|---|
| **Claude Code / Codex CLI** | Harness geral + camadas acima | Ocupam o topo do GameDevBench [9] |
| [Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios/tree/abc0de79d6ceb0b5d7aa693945849b3937afbe6a) | Template com agentes, 78 skills, hooks e rules | O padrão hoje é jogo web. O próprio README diz que a rota Godot **não foi testada** como a web |
| **Summer Engine** | Engine compatível com Godot, com agente | Binário proprietário [10] |
| **Ziva** | Assistente dentro do editor | Plugin proprietário [3] |

**[opinião]** Fique no harness geral. O ganho dos especializados não está demonstrado em Godot, e o acoplamento a uma engine modificada é caro de desfazer. Na Unity, o harness do fornecedor do modelo venceu o especializado em 5 de 7 modelos (ver [ai-unity-development](ai-unity-development.md), seção 4.1).

## 4. Evidência

### 4.1 GameDevBench (ICML 2026, 333 tarefas em Godot) [9][11]

Efeito do feedback, em % de tarefas resolvidas:

| Harness e modelo | Base | + screenshot do editor | + vídeo do jogo | + ambos |
|---|---|---|---|---|
| Claude Code, Haiku 4.5 | 13,8 | 15,6 | **18,6** | 16,5 |
| Codex, GPT-5.4 Mini | 36,9 | 37,8 | **43,2** | 39,0 |
| Gemini CLI, Gemini 3 Flash | 45,4 | 45,4 | **46,9** | 44,1 |
| Codex, GPT-5.4 | 41,1 | n/d | n/d | **52,0** |
| Claude Code, Sonnet 4.5 | 28,8 | n/d | n/d | **34,8** |

- **[fato]** O "vídeo" é só uma instrução no prompt ensinando `--write-movie`. O "screenshot" é um MCP que fotografa o editor. (C)
- **[inferência]** Nos três casos comparáveis, uma linha de CLI ajudou mais que o MCP de screenshot. **Isso não condena os MCPs da seção 3.3**, que têm input e estado em runtime e não foram testados.
- **Ressalva:** o intervalo de confiança do leaderboard é de cerca de ±5 pontos. As diferenças pequenas podem ser ruído.
- **[fato]** O feedback custa: GPT-5.4 foi de US$ 0,156 para US$ 0,522 por tarefa (mediana).
- **[fato]** Por categoria: gameplay 51,4%, 3D 38,4%, 2D 33,0%, UI 32,0% (média de 8 agentes).
- **[fato]** Leaderboard atual: Opus 5.5 xhigh no Claude Code 70,6%; GPT-6.1 Sol xhigh no Codex 70,0%. (C) É empate técnico, e as versões do harness mudaram entre rodadas.
- **[fato]** O harness pode pesar: Gemini 3 Flash fez 45,4% no Gemini CLI e 30,3% no OpenHands. Com Haiku 4.5 e GPT-5.4 Mini, quase não houve diferença.

### 4.2 SWE-Game (247 tarefas, 41 jogos) [12] (R)

| Tarefa (melhor resultado, sempre do Opus 5) | Nota de 0 a 100 |
|---|---|
| Corrigir bug | 83,5 |
| Portar Godot → Unity | 72,4 |
| Jogo a partir de um GDD | 59,7 |
| Completar esqueleto | 54,1 |
| Jogo a partir de um briefing curto | 50,4 |

- **[fato]** O maior grupo de falhas do Opus 5 (36,9%) e do GPT-5.6 Luna (56,4%) é **requisito omitido**.
- **[fato]** Checagem executável teve 92,6% de acurácia balanceada, contra 78,4% de um juiz por vídeo.
- **[inferência]** Duas consequências: escrever GDD com critérios verificáveis rende mais que briefing solto, e o teste executável deve vir antes do "olhe o screenshot".

### 4.3 O que é moda ou não está provado

| Afirmação | Status |
|---|---|
| "Precisa de MCP para usar IA no Godot" | **Falso.** Resultados do topo usam CLI; a rodada do GPT-6 Astra teve o MCP desligado |
| "Mais tools é melhor" | **Sem evidência** |
| "Pacote de skills melhora o resultado" | **Não achei medição controlada** |
| "Estúdio de agentes supera um agente" | **Não achei medição** em Godot |
| Comparativos de "melhor MCP" | **Conflito de interesse frequente:** Ziva, Oryn e Summer publicam sobre a própria categoria |

## 5. Aplicação prática

### 5.1 Setup recomendado para Claude Code

**[opinião]**, com peças testadas no [experimento](../../experiments/2026-12-29-godot-cli-agent-loop.md):

1. Git desde o início, com `.godot/` ignorado e `*.uid` versionados.
2. Avisos `unsafe_*` como erro e GDScript tipado.
3. `tools/verify.sh` e um hook `Stop` que impede encerrar com a verificação falhando.
4. `CLAUDE.md` curto (abaixo).
5. Um pacote de skills.
6. Só então um MCP de runtime, em escopo de projeto:

```bash
claude mcp add godot --scope project --env GODOT_PATH=/caminho/do/godot -- npx -y godot-mcp-runtime@4.0.1
```

Fixe a versão, como acima: `npx` sem versão executa o que for publicado amanhã.

```markdown
# CLAUDE.md
- Godot 4.8, GDScript com tipos estáticos em tudo.
- Antes de usar uma API da engine de que não tenha certeza, consulte a versão instalada.
- Não escreva a estrutura de .tscn/.tres à mão (nodes, ids, uid). Alterar valor de propriedade pode.
- Depois de mudar código ou cena: `tools/verify.sh`. O exit code do Godot não basta.
- Mudança visual: grave frames com `--write-movie` e olhe a imagem antes de concluir.
- Não declare pronto o que não rodou. Diga o que ficou sem verificar.
```

A regra do `.tscn` é cautela **[opinião]**: o Qb-Lab bloqueia a edição estrutural, enquanto o satelliteoflove manda criar cena escrevendo o arquivo. Os dois funcionam se a carga for verificada depois.

### 5.2 Particularidades do Claude Code

- **[fato]** Tool search vem ligado: só nomes e instruções dos MCPs entram no início da sessão. Muitas tools pesam menos do que se costuma dizer. `alwaysLoad` traz um servidor inteiro de volta ao contexto. [13]
- **[fato]** Saída de MCP tem limite padrão de 25.000 tokens (`MAX_MCP_OUTPUT_TOKENS`). [13]
- **[fato]** Em `claude -p`, servidores do `.mcp.json` carregam **sem pedir aprovação**. [13] Confira esse arquivo em repo de terceiros.
- **[fato]** O hook `Stop` bloqueia com exit 2 e recebe `stop_hook_active`; há limite de 8 continuações seguidas sem chamada de tool. [14]
- **[fato]** Há plugins de LSP da comunidade para GDScript [15] (B). Plugins de LSP só funcionam em sessão de terminal, não na nuvem [16].

### 5.3 O que delegar

| Delegue | Acompanhe de perto | Não delegue |
|---|---|---|
| Correção de bug com reprodução | UI, animação 2D, shaders | "Está divertido?" |
| Regras puras e testes | Montagem de cena 3D | *Feel*, ritmo, dificuldade |
| Ferramentas, import, CI, export | Refactor que move recursos | Direção de arte |

Isso segue as taxas da seção 4 e o núcleo de regras separado da engine, descrito em [game-development](../practices/game-development.md).

### 5.4 Segurança

- Rode em container ou usuário separado: abrir um projeto Godot executa código (`@tool`, autoloads).
- Libere automaticamente só tools de leitura; mantenha aprovação para execução de GDScript.
- Trate asset, addon e README baixado como entrada não confiável.

### 5.5 Publicação

**Conflito entre fontes.** Vários sites dizem que a Valve mudou o formulário em janeiro de 2026 e que assistentes de código não são mais o foco [17] (B). A cópia da página oficial que consegui ler, sem data, ainda cita "código" entre o conteúdo pré-gerado [18]. Leia o formulário atual no Steamworks antes de publicar. Arte, som, texto e tradução gerados por IA que vão no jogo devem ser declarados.

### 5.6 Ideias para um harness próprio

- **Relógio controlável:** congelar e avançar o tempo torna o teste reproduzível. Vale para qualquer sistema com concorrência.
- **Estado em JSON antes de pixel:** screenshot só quando a pergunta é visual.
- **Exit code não é verdade:** o harness precisa normalizar o resultado de ferramentas que falham em silêncio.
- **`null` com aviso** em vez de número inventado, como faz o godot-mcp-runtime.
- **Skill aconselha, hook garante.**

## 6. Fontes

Consultadas em 2026-12-29.

1. Qb-Lab, [godot-agent-skills](https://github.com/Qb-Lab/godot-agent-skills) (C)
2. EL4CTEO, [godot-skills](https://github.com/EL4CTEO/godot-skills) (C)
3. Ziva, [godot-skills](https://github.com/ziva-sh/godot-skills) (C, fornecedor)
4. Godot Learning, [What's New in Godot 4.8](https://godotlearning.com/blog/godot-4-8-whats-new) (B); binário 4.8 oficial baixado do GitHub (T)
5. htdt, [godogen](https://github.com/htdt/godogen) (C)
6. Chunkyard, [MCP servers for game development](https://chunkyard.net/blog/best-mcp-servers-for-game-development) (B, fornecedor)
7. Voyager, [Unity MCP](https://voyager.so/blog/unity-mcp) (R), que cita o [guia de migração da Unity](https://docs.unity.com/en-us/unity-cli/replace-mcp-server-unity-cli) (R)
8. Epic, [Unreal MCP](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor?lang=en-US) e [Voyager](https://voyager.so/blog/unreal-engine-mcp) (B)
9. Chi et al., [GameDevBench: código e resultados](https://github.com/waynchi/gamedevbench/tree/54589a477d6c1a15255707a861db6b01126797aa) (C)
10. Erodenn, [comparativo de servidores](https://github.com/Erodenn/godot-mcp-runtime/blob/3b8a4f311d29f96af166632e710429d072a1f372/docs/comparison.md) (C, autor de um dos servidores, dados de julho)
11. Chi et al., [GameDevBench, paper](https://arxiv.org/html/2602.11103) (R)
12. [SWE-Game](https://arxiv.org/pdf/2609.33678) (R)
13. Claude Code, [MCP](https://code.claude.com/docs/en/mcp) (R)
14. Claude Code, [Hooks](https://code.claude.com/docs/en/hooks) (R)
15. [claude-code-gdscript-lsp](https://purplejelly.itch.io/gdscript-lsp) (B)
16. Claude Code, [Code intelligence](https://code.claude.com/docs/en/plugins/code-intelligence) (B)
17. GameGeniusLab, [Steam AI Disclosure](https://www.gamegeniuslab.com/steam-ai-disclosure/) (B)
18. Valve, [Content Survey](https://partner.steamgames.com/doc/gettingstarted/contentsurvey) (R, cópia sem data)

**Lacunas:** nenhum MCP foi executado; GdUnit4 e GUT não foram testados; geração de assets por IA ficou só citada; Unity e Unreal entram apenas como comparação.
