# Godot 4.8 pela CLI: dá para um agente confiar no resultado?

**TL;DR:** não no exit code. O Godot saiu com 0 em erro de runtime, cena quebrada e import com script inválido. Um checador que roda dentro do projeto, somado à leitura do log, pegou todos os casos testados em cerca de 4 segundos. Contexto em [ai-game-development](../software-engineering/ai-assisted-dev/ai-game-development.md).

## 1. Hipótese

A CLI do Godot basta para um agente saber se a mudança funcionou, sem MCP.

## 2. Setup

- Godot 4.8.stable.official.6b1d9928d, Linux x86_64, SHA-512 conferido com o publicado no release.
- Sem GPU; captura com `xvfb-run` e renderer `gl_compatibility`.
- Projeto mínimo: uma cena, um script que move um quadrado, depois um autoload e um `class_name`.
- Nenhum modelo de IA participou: testamos a ferramenta, não o agente.

## 3. Execução e resultado

### Comportamento da CLI

| Caso | Exit code | Dá para notar? |
|---|---|---|
| `--import` com script de sintaxe inválida, fora da cena | **0** | Sem mensagem de erro |
| `--check-only` no mesmo script | 1 | Sim |
| `--check-only` em script correto que usa autoload | **1** | Falso erro: `Identifier not found` |
| `--check-only` com método inexistente em objeto tipado | **0** | Não |
| Idem, com `unsafe_method_access=2` | 1 | Sim |
| Jogo com erro de runtime, `--quit-after 5` | **0** | Só no log |
| Cena que aponta para script inexistente, `--quit` | **0** | Só no log |
| Script `SceneTree` que quebra antes do `quit()` | não termina | Só com `timeout` |
| `--headless --write-movie` | 134 (abort) | Sim |
| `xvfb-run` + `--write-movie`, 30 frames, 2 vezes | 0 | PNGs idênticos nas duas rodadas |

### Checador proposto

| Caso | `verify.sh` |
|---|---|
| Projeto correto, com autoload, `class_name` e classe abstrata | OK |
| Sintaxe do Godot 3 (`yield`) | Falhou, como esperado |
| Método inexistente em objeto tipado | Falhou, como esperado |
| Node inexistente em `@onready` | Falhou, como esperado |
| Cena quebrada que ninguém referencia | Falhou, como esperado |

O hook `Stop` liberou sem mudanças, bloqueou com o projeto quebrado, não bloqueou duas vezes seguidas e liberou após a correção. Ele foi chamado direto no shell, **não dentro de uma sessão do Claude Code**.

## 4. Arquivos testados

Em `project.godot`:

```ini
[debug]
gdscript/warnings/unsafe_method_access=2
gdscript/warnings/unsafe_property_access=2
```

`tools/check.gd`:

```gdscript
extends Node
# Carrega todo .gd/.tscn/.tres do projeto, com autoloads ativos, e sai com 1 se algo falhar.
var failed := 0

func _ready() -> void:
	_walk("res://")
	print("CHECK: %d falha(s)" % failed)
	get_tree().quit(1 if failed > 0 else 0)

func _walk(dir: String) -> void:
	for sub in DirAccess.get_directories_at(dir):
		if not sub.begins_with(".") and sub != "addons":
			_walk(dir.path_join(sub))
	for file in DirAccess.get_files_at(dir):
		if file.get_extension() in ["gd", "tscn", "tres"]:
			_check(dir.path_join(file))

func _check(path: String) -> void:
	var res := ResourceLoader.load(path)
	var script := res as GDScript
	if res == null or (script != null and not script.can_instantiate() and not script.is_abstract()):
		failed += 1
		printerr("CHECK FALHOU: ", path)
```

`tools/check.tscn`:

```
[gd_scene load_steps=2 format=3]

[ext_resource type="Script" path="res://tools/check.gd" id="1"]

[node name="Check" type="Node"]
script = ExtResource("1")
```

`tools/verify.sh`:

```bash
#!/usr/bin/env bash
# Uso: tools/verify.sh [pasta-do-projeto]. Exit 0 = passou, 1 = falhou.
set -uo pipefail
GODOT="${GODOT_BIN:-godot}"; ROOT="${1:-.}"; FAIL=0
BAD='SCRIPT ERROR|Parse Error|Failed to load|Failed loading|CHECK FALHOU'

run() { # nome, limite em segundos, argumentos do Godot
  local name="$1" limit="$2" out code; shift 2
  out="$(timeout "$limit" "$GODOT" --headless --path "$ROOT" "$@" 2>&1)"; code=$?
  if [ "$code" -ne 0 ] || grep -qE "$BAD" <<<"$out"; then
    FAIL=1; echo "FALHOU: $name (exit $code)"
    grep -E -A1 "$BAD" <<<"$out" | head -12
  fi
}

run "import" 300 --import
run "carga de scripts e cenas" 120 res://tools/check.tscn
run "cena principal por 120 frames" 60 --quit-after 120
[ "$FAIL" -eq 0 ] && echo "OK"
exit "$FAIL"
```

`.claude/hooks/godot-verify.sh`:

```bash
#!/usr/bin/env bash
# Stop hook: não deixa encerrar com a verificação falhando.
grep -q '"stop_hook_active": *true' && exit 0
cd "$CLAUDE_PROJECT_DIR" || exit 0
git status --porcelain -- '*.gd' '*.tscn' '*.tres' project.godot | grep -q . || exit 0
OUT="$(tools/verify.sh . 2>&1)" && exit 0
printf 'A verificação do Godot falhou:\n%s\n' "$OUT" >&2
exit 2
```

`.claude/settings.json`:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/godot-verify.sh",
            "timeout": 600
          }
        ]
      }
    ]
  }
}
```

Dê `chmod +x` nos dois scripts. Exclua `tools/` do export.

## 5. Conclusão e próximos passos

A hipótese vale **com adaptador**: a CLI basta para erros de código e de recurso, desde que o harness leia o log e não só o exit code.

**Limites:**
- O smoke só percorre a cena principal por 120 frames. Bug que depende de input passa.
- O hook compara com o último commit: se o agente commitar antes de encerrar, nada é checado.
- O checador executa código do projeto (autoloads). Não rode em projeto não confiável.
- Projeto minúsculo; o tempo em projeto real não foi medido.
- Avisos `unsafe_*` como erro podem quebrar código sem tipos já existente.

**Próximo passo:** rodar as mesmas 10 tarefas no Claude Code com (a) só CLI, (b) CLI + skills e (c) CLI + MCP de runtime, medindo sucesso, tokens e tempo.
