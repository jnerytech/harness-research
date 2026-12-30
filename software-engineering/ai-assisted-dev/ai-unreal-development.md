# Desenvolvimento com agentes de IA na Unreal Engine 5.9: MCP, skills, CLI e harness

Consulta das fontes: 2026-12-29. **(C)** = lido no código ou nos docs do repo clonado; **(R)** = página lida via resumo; **(B)** = só trecho de busca. Par deste doc para Godot: [ai-game-development](ai-game-development.md).

**Nada aqui foi executado na Unreal.** A engine não cabia no ambiente de pesquisa. Só o script da seção 5.3 foi testado, com um editor falso.

## 1. TL;DR

- A versão atual é a **5.9** (10/12/2026). Ao contrário do Godot, há MCP **oficial**, dentro do editor e ainda experimental, e plugin oficial da Epic para Claude Code. Comece por eles.
- **Prefira C++ a Blueprint para o que o agente escreve.** Nas mesmas 10 tarefas, com o MCP da Epic, agentes completaram 65,7% em C++ e 35,7% em Blueprint. Compilar não basta: a falha dominante é código que compila e se comporta errado.
- **Atenção ao prazo de validade:** a UE6 não terá Blueprints nem o framework de Actors. Projeto novo na 5.9 nasce sabendo que migrar exigirá conversão.

## 2. Problema que resolve

O ciclo do agente é agir, observar e corrigir. Na Unreal ele quebra em pontos diferentes do Godot:

| Ponto | Godot 4.8 | Unreal 5.9 |
|---|---|---|
| Cenas e assets | Texto (`.tscn`) | **Binário** (`.uasset`, `.umap`): editar como texto corrompe [1] |
| Lógica visual | Quase tudo é script | Blueprint exige editor ou API |
| MCP | Só comunidade | **Oficial**, experimental |
| Custo de cada verificação | Segundos em projeto mínimo | Compilar C++ e abrir o editor; o benchmark reserva até 6 GB por execução avaliada [2] |
| Exit code | Sai 0 com erro de runtime | O editor sai 0 **mesmo com teste falhando** [2] |

**[inferência]** Por isso a ordem muda. No Godot, o MCP é opcional por muito tempo. Na Unreal, sem editor (via MCP ou Python) o agente praticamente não toca em assets.

## 3. Abordagens e trade-offs

```mermaid
flowchart TD
    A[Claude Code] --> B{O que muda?}
    B -- C++ --> C[Edita arquivo e compila com Build]
    B -- asset, nível, Blueprint --> D[Unreal MCP no editor aberto]
    C -- erro --> A
    D --> E[Compila, salva e lê de volta]
    C -- ok --> F[Teste funcional em PIE]
    E --> F
    F --> G{index.json: rodou e passou?}
    G -- não --> A
    G -- sim --> H[Captura ou playtest humano]
```

### 3.1 O que a Epic entrega na 5.9

| Peça | O que faz | Status |
|---|---|---|
| **Unreal MCP** | Servidor dentro do editor, em `127.0.0.1:8000/mcp`, ligado por padrão | Experimental [3] |
| **Unreal Assistant** | Painel que roda Claude Code, Codex, Cursor, OpenCode ou outro agente via ACP | Experimental, desligado por padrão [3][4] |
| **Performance toolsets** | Dados de profiling de CPU e GPU ligados aos assets | Experimental [4] |
| **Unreal Insights MCP** | Inicia, para e analisa traces | Experimental [4] |
| **Fab Agent API e MCP** | Busca e baixa assets gratuitos | Experimental [4] |
| **Unreal Canvas** | Gera imagem, vídeo e mesh com modelos que você contrata | Experimental [4] |
| [**Plugin para Claude Code**](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin/tree/0e27bde2b55c5d3f6948532f4296aaa3654d8f4b) | 3 skills e um hook de contexto | No marketplace oficial da Anthropic (C) |

Detalhes do Unreal MCP que importam para o harness [3] (R):

- **[fato]** Precisa do plugin **All Toolsets**: sem ele, o servidor sobe sem ferramentas.
- **[fato]** Tool search ligado: na 5.9 o cliente vê 4 meta-tools (`list_toolsets`, `describe_toolsets`, `describe_tools`, `call_tool`) em vez de centenas.
- **[fato]** Não tem autenticação. Fica em loopback e confere o header `Origin`.
- **[fato]** Dá para criar tools do projeto em C++ (`meta = (AICallable)`) ou Python, com modo de acesso Read, Write ou Execute.
- **[fato]** Em commandlet, só sobe com `-ModelContextProtocolStartServer`.
- **[fato]** O plugin para Claude Code foi atualizado pela última vez em 23/10, antes da 5.9, e ainda descreve 3 meta-tools. (C) **[inferência]** Deve funcionar porque o agente descobre as tools em tempo real, mas confira.

Um teste independente na 5.8.3 encontrou 52 toolsets e 830 tools, montou um cenário simples em cerca de 2 minutos e falhou ao salvar o nível nas duas vezes. Um diálogo de "Salvar como" travou o servidor até fechar o editor [5] (R). **[opinião]** Salve o mapa com nome antes de chamar o agente.

### 3.2 MCPs da comunidade

| Servidor | Versão lida | Unreal | Quando usar |
|---|---|---|---|
| [VibeUE](https://github.com/kevinpbuckley/VibeUE/tree/3a977ea87da3700e55663750bcdfc2097186063a) | 5.0 | 5.9 (branch à parte para 5.8) | **Complemento:** registra tools no MCP da Epic, sem segundo servidor |
| [UE-MCP](https://github.com/db-lyon/ue-mcp/tree/8089ae133eeeda1020383a2594bae972b4409089) | 1.4.16 | 5.4 a 5.9 | Fluxos com rollback e guardas de escrita |
| [EngineWire](https://github.com/ChiR24/Unreal_mcp/tree/88e9bb060e90771f3f970cba316b850e2108df79) | 0.6.1-beta-d | 5.0 a 5.9 (estável: até 5.8) | Engine antiga; exige token por projeto |
| [Monolith](https://github.com/tumourlove/monolith/tree/cdd0dafca22337bcc35af6bd842226c1b8bcb434) | 0.25.0 | 5.7 e 5.8 | Só com firewall, ver abaixo |
| [chongdashu/unreal-mcp](https://github.com/chongdashu/unreal-mcp) | commit de 04/2025 | 5.5+ | **Evite:** parado há 20 meses, apesar da popularidade |
| [flopperam](https://github.com/flopperam/unreal-engine-mcp) | commit de 06/2026 | 5.5+ | **Evite:** comprado pela Aura, que manda usar o produto dela |

Capacidades conforme os repositórios (C).

- **[fato]** O Monolith avisa que escuta em **todas as interfaces de rede**, por limitação do módulo HTTP usado. Numa rede não confiável, bloqueie a porta 9316. (C)
- **[opinião]** Comece só com o da Epic. Some o VibeUE quando faltar algo específico, como landscape ou edição fina de animação.

### 3.3 Skills

| Pacote | Alvo | Skills | Descrições no contexto* | Diferencial |
|---|---|---|---|---|
| [416rehman/unreal-skills](https://github.com/416rehman/unreal-skills/tree/52b0b550afeb0e4a81e57e1bc953cb302a03fc7c) | **5.9** | 7 | ~0,4 mil tokens | Auditado contra a 5.9.0 instalada; hook que barra edição de `.uasset` |
| [Epic](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin/tree/0e27bde2b55c5d3f6948532f4296aaa3654d8f4b) | 5.8+ | 3 | ~0,8 mil | Oficial; ensina a criar toolsets |
| [ehartye/agent-unreal](https://github.com/ehartye/agent-unreal/tree/f6c72f868a40d1d185670cff2538cbd1c28cbabc) | 5.8 | 16 | ~4,2 mil | Launcher e suíte de verificação para Windows |
| [quodsoler](https://github.com/quodsoler/unreal-engine-skills/tree/f3742d7b688690810df369802b90430324e380b9) | 5.8 | 31 | ~5,8 mil | C++ a fundo; diz ter compilado cada exemplo |

\* Medida nossa: caracteres do frontmatter ÷ 4.

- **[opinião]** Use Epic + 416rehman. Acrescente quodsoler se o projeto for C++ pesado, sabendo que cada skill dele tem ~7,5 mil tokens em média.
- Não achei medição do efeito de nenhum pacote.

### 3.4 CLI

| Objetivo | Comando | Cuidado |
|---|---|---|
| Compilar | `Build.bat <Projeto>Editor Win64 Development -project=<abs> -waitmutex` | Exit code confiável. Compile também o target do jogo [2] |
| Rodar testes | `UnrealEditor-Cmd <uproject> -ExecCmds="Automation RunTests <filtro>;Quit" -ReportExportPath=<pasta> -unattended -nullrhi` | **Leia o `index.json`, não o exit code** [2][6] |
| Tempo fixo | `-deterministic -FPS=60` | Torna a amostragem reproduzível [2] |
| Script de editor | `UnrealEditor-Cmd <uproject> -run=pythonscript -script=<arquivo>` | Sem janela |
| Empacotar | `RunUAT BuildCookRun -project=<abs> -platform=Win64 -build -cook -stage -pak` | Demorado; use em marco, não a cada mudança |

- **[fato]** `-nullrhi` não desenha nada. Serve para lógica; teste visual precisa de renderização de verdade.
- **[fato]** O próprio CraftBench-UE usa timeout e encerra o editor à força, porque às vezes ele termina os testes e não fecha. (C)

### 3.5 Harness

**[opinião]** Claude Code no terminal, com o editor aberto ao lado. O painel Unreal Assistant é cômodo, mas ainda experimental, e a Epic avisa que as capacidades variam conforme o agente [4]. Não encontrei comparação entre harnesses com o mesmo modelo na Unreal.

## 4. Evidência

Aqui a Unreal está melhor servida que o Godot: há teste com e sem MCP de editor.

### 4.1 CraftBench-UE [2][7]: 70 tarefas na 5.8, 7 modelos, todos no Claude Code

| Tipo de tarefa | Só arquivo e shell | + Unreal MCP (Epic) | + Aura MCP |
|---|---|---|---|
| C++ (33) | 77,9% | **86,1%** | **87,9%** |
| Blueprint (25) | não medido | 62,9% | 62,9% |
| Script de editor (12) | não medido | 73,8% | 78,6% |

As mesmas 10 mecânicas, feitas dos dois jeitos:

| Configuração | C++ | Blueprint |
|---|---|---|
| Unreal MCP | **65,7%** | 35,7% |
| Aura MCP | **71,4%** | 28,6% |

- **[fato]** Todos os modelos completaram mais em C++ do que em Blueprint.
- **[fato]** O MCP ajudou 6 dos 7 modelos em C++, mas aumentou o tempo em todos. O GLM-5.3 Flash piorou com o da Epic (78,8% → 69,7%).
- **[fato]** Entre os Blueprints entregues no prazo e aprovados na inspeção do asset, 42% a 50% falharam no jogo rodando.
- **[fato]** Os agentes liam o asset de volta em quase todas as execuções, mas raramente liam o estado do jogo rodando (24 de 175 com o MCP da Epic).
- **Ressalvas:** autores ligados à empresa do **Aura MCP**; o teste sem MCP rodou em dois hosts e os demais em um, então o ganho não se deve com certeza só ao MCP; uma tentativa por tarefa.

### 4.2 GameEngineBench [8]: 110 tarefas de C++ em 9 projetos reais

| Configuração | Resolvidas | Custo por acerto |
|---|---|---|
| Fable 5 (max), Claude Code | 46,4% | US$ 42,20 |
| GPT-5.5 (high), Codex | 34,5% | US$ 7,01 |
| Opus 4.8 (max), Claude Code | 31,8% | US$ 33,70 |
| Sonnet 4.6 (high), Claude Code | 11,8% | US$ 26,28 |

- **[fato]** Os quatro primeiros não se separam estatisticamente.
- **[fato]** Só 24 de 1.210 entregas não compilaram; **821 compilaram e falharam no comportamento**.
- **[fato]** Das entregas que passaram em testes estáticos, unitários e de integração, 42,4% falharam em algum teste ponta a ponta.
- **[inferência]** As taxas são menores que no CraftBench-UE porque os projetos são reais e o agente só podia compilar, não rodar. Os dois números não são comparáveis entre si.
- São modelos anteriores aos atuais. Não achei resultado publicado para Opus 5.x.

### 4.3 O que é moda ou não está provado

| Afirmação | Status |
|---|---|
| "MCP de editor ajuda na Unreal" | **Sustentado para C++**, com as ressalvas acima |
| "Mais tools é melhor" | **Sem apoio.** Aura (176 tools diretas) e Epic empataram em Blueprint; a primeira requisição da Aura foi ~4x maior |
| "Blueprint é mais fácil para IA" | **Contrariado** pelos dados acima |
| "IA converte UE5 para UE6 barato" | **Alegação da Epic.** Protótipo do Fortnite existe, mas desempenho, memória e arquitetura ainda estão em verificação [9] |

## 5. Aplicação prática

### 5.1 Antes de começar: UE5 ou esperar a UE6?

- **[fato]** A Epic confirmou em novembro que a UE6, inclusive o Early Access, não terá Blueprints nem o Actor Gameplay Framework. Gameplay será em Verse, sobre Scene Graph. A UE5 segue recebendo correções e melhorias pontuais, sem prazo anunciado [9] (R).
- **Conflito entre fontes:** relatos do Unreal Fest Tokyo dizem que o framework de gameplay em **C++** também sai [10] (B). O post oficial não fala de C++.
- A imprensa cita Early Access no fim de 2027 [11] (B); o post oficial não dá data.
- **[opinião]** Jogo para lançar nos próximos dois anos: 5.9. Se for aprender do zero pensando no longo prazo, investir pesado em Blueprint agora rende menos. Mantenha as regras do jogo isoladas dos Actors: melhora os testes hoje e facilita a conversão depois.

### 5.2 Setup recomendado para Claude Code **[opinião]**

1. Projeto **C++**, com controle de versão que suporte lock de binário, e commit antes de cada sessão.
2. No editor: plugins **Unreal MCP** e **All Toolsets**. Depois, no console, `ModelContextProtocol.GenerateClientConfig ClaudeCode`, que gera o `.mcp.json`.
3. No Claude Code:

```
/plugin install unreal-engine-skills-for-claude-code@claude-plugins-official
/plugin marketplace add 416rehman/unreal-skills
/plugin install unreal-5-9@unreal-skills
```

4. `CLAUDE.md` curto:

```markdown
# CLAUDE.md
- Unreal 5.9. Gameplay em C++; Blueprint só para ligar assets e ajustar valores.
- Regras do jogo em classes sem dependência de Actor sempre que possível.
- Nunca edite .uasset ou .umap como arquivo. Use o Unreal MCP ou Python de editor.
- Salve antes e depois de mudança em lote. Leia o resultado de cada tool antes de seguir.
- Compilar não é prova. Rode o teste funcional em PIE e confira o estado do jogo.
- Não declare pronto o que não rodou. Diga o que ficou sem verificar.
```

5. Um teste funcional por mecânica, escrito **antes** de pedir a implementação.

### 5.3 Checador de testes

Decide pelo relatório, porque o editor sai com 0 mesmo quando o teste falha.

**Status:** testado com um editor falso que sempre sai 0, nos casos passou, falhou, não rodou, lista vazia e sem relatório. **Não foi testado na Unreal.** O formato do JSON vem do código do CraftBench-UE (5.8). Ele não separa sucesso limpo de sucesso com aviso.

```python
#!/usr/bin/env python3
"""Roda testes de automação da Unreal e decide pelo relatório, não pelo exit code.

Uso: ue_test.py <UnrealEditor-Cmd> <projeto.uproject> <filtro>
Exit 0 = ao menos um teste rodou e todos passaram. Qualquer outra coisa = 1.
"""
import json, subprocess, sys, tempfile
from pathlib import Path


def verdict(report: Path) -> tuple[bool, str]:
    if not report.is_file():
        return False, "sem index.json: o editor caiu ou o filtro não achou testes"
    tests = json.loads(report.read_text(encoding="utf-8-sig")).get("tests", [])
    if not tests:
        return False, "nenhum teste rodou"
    bad = [t for t in tests if t.get("state") != "Success"]
    lines = [f"  {t.get('state')}: {t.get('fullTestPath', '?')}" for t in bad]
    return not bad, "\n".join([f"{len(tests) - len(bad)}/{len(tests)} passaram", *lines])


def main(editor: str, project: str, test_filter: str) -> int:
    with tempfile.TemporaryDirectory() as out:
        cmd = [editor, str(Path(project).resolve()),
               f"-ExecCmds=Automation RunTests {test_filter};Quit",
               f"-ReportExportPath={out}", "-unattended", "-nopause", "-nosplash",
               "-nullrhi", "-deterministic", "-FPS=60", "-log"]
        try:
            code = subprocess.run(cmd, stdout=subprocess.DEVNULL, timeout=1800).returncode
        except subprocess.TimeoutExpired:
            print("FALHOU: passou de 30 minutos")
            return 1
        ok, text = verdict(Path(out) / "index.json")
    print(f"{'OK' if ok else 'FALHOU'} (exit do editor: {code})\n{text}")
    return 0 if ok else 1


if __name__ == "__main__":
    if len(sys.argv) != 4:
        sys.exit(__doc__)
    sys.exit(main(*sys.argv[1:]))
```

### 5.4 O que delegar

| Delegue | Acompanhe de perto | Não delegue |
|---|---|---|
| C++ com teste funcional pronto | Blueprint, UMG, animação | Diversão, *feel*, direção de arte |
| Scripts de editor, import, renomear em lote | Montagem de nível | Decidir UE5 ou UE6 |
| Análise de profiling | **Multiplayer:** 18,4% do que passava em um só mundo falhou no cliente [8] | Aceitar mudança grande sem diff |

### 5.5 Segurança e licença

- **[fato]** A tool `execute_tool_script` roda Python arbitrário no editor. A Epic recomenda não usar `--dangerously-skip-permissions` com o plugin. (C)
- **[fato]** "Localhost não é fronteira de confiança": qualquer processo do seu usuário alcança o servidor. (C)
- O plugin registra uso por padrão, segundo [5]; desligue com `ModelContextProtocol.EnableAnalytics 0` (R).
- **[fato]** A EULA de 10/12/2026 permite usar a engine por agentes de IA, e **você responde pelo que o agente fizer** [12] (B). Leia o texto oficial antes de lançar.
- Para declaração de IA na Steam, vale a seção 5.5 do [doc de Godot](ai-game-development.md).

### 5.6 Ideias para um harness próprio

- **Meta-tools de descoberta:** 4 tools no contexto no lugar de centenas.
- **Skills servidas pelo próprio projeto:** a Unreal expõe skills registradas no projeto pelo mesmo MCP.
- **Modo de acesso declarado por tool** (Read, Write, Execute), que o harness pode usar para aprovar.
- **Revisão otimista:** o editor de Blueprint em texto exige a revisão lida e recusa edição sobre versão antiga. É o mesmo princípio de `If-Match` em API HTTP.
- **Teste que discrimina:** no CraftBench-UE, uma tarefa só entra se a solução certa passa e cada erro plausível falha por um motivo diferente.

## 6. Fontes

Consultadas em 2026-12-29.

1. 416rehman, [unreal-skills](https://github.com/416rehman/unreal-skills) (C)
2. RamenVR, [craftbench-ue, código](https://github.com/ramenvr/craftbench-ue/tree/419d14c384c80797f8103df70fd86888f1a16d35) (C)
3. Epic, [Unreal MCP in Unreal Editor](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor?lang=en-US) (R)
4. Epic, [Unreal Engine 5.9 Release Notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes?lang=en-US) (R, só a primeira metade)
5. Voyager, [Unreal Engine MCP](https://voyager.so/blog/unreal-engine-mcp) (R, testes na 5.8.3)
6. Epic, [Run Automation Tests](https://dev.epicgames.com/documentation/unreal-engine/run-automation-tests-in-unreal-engine) (R)
7. Wu, Calderone e Tsen, [CraftBench-UE, paper](https://arxiv.org/html/2609.23142v1) (R)
8. [GameEngineBench, v3](https://arxiv.org/pdf/2607.03525v3) (R)
9. Epic, [An update on Blueprints and the path to UE6](https://www.unrealengine.com/news/an-update-on-blueprints-and-the-path-to-ue6) (R) e [Digital Production](https://digitalproduction.com/2026/12/02/unreal-engine-6-blueprints-verse-scene-graph/) (R)
10. Algosyntax, [UE6 Removes Blueprints and Actors](https://store.algosyntax.com/blog/unreal-engine-6-removes-blueprints-and-actors/) (B)
11. This Week in Videogames, [Epic walks back plans](https://thisweekinvideogames.com/news/epic-walks-back-plans-to-include-blueprints-in-unreal-engine-6-says-ai-will-massively-help-convert-ue5-games/) (B)
12. Epic, [EULA Change Log](https://www.unrealengine.com/eula-change-log/unreal) (B: o trecho de busca traz a atualização 23; a cópia que abrimos era antiga)

**Lacunas:** nada executado na engine; UEFN e Verse ficaram fora; desempenho em máquina modesta não pesquisado; geração de assets só citada.
