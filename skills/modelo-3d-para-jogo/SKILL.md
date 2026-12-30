---
name: "modelo-3d-para-jogo"
description: "Cria modelo 3D pronto para jogo (.glb) a partir de texto ou foto: veículo, personagem, prop, arma, criatura ou cenário. Use ao pedir modelo 3D, asset de jogo, low poly ou refazer em 3D o que está numa imagem."
---

# Modelo 3D para jogo

Entregue um `.glb` que abra nas principais engines, com escala, pivots, nomes e materiais corretos, e imagens de conferência. O modelo precisa ser bom de ver e fácil de usar no jogo.

## 1. Entender o pedido

Extraia do texto ou da foto e escreva para si uma ficha curta:

- O que é, função no jogo e distância típica da câmera.
- Estilo: realista, estilizado ou low poly.
- Silhueta e proporções: meça na foto as razões entre as partes (roda/altura, cabeça/corpo). Desconte a perspectiva.
- De 5 a 10 traços que tornam o objeto reconhecível.
- Cores, materiais e onde há desgaste.
- O que se move e em torno de qual eixo.
- O que a referência não mostra e terá de ser inventado.

Foto ruim ou low poly é referência de forma e cor, não de qualidade, salvo se o usuário quiser aquele estilo.

Não pare para perguntar o que tem padrão sensato: assuma, siga e relate. Pergunte só se a resposta mudar o modelo inteiro, por exemplo quando não dá para saber qual é o objeto.

Se a referência for personagem, marca ou design protegido, faça um desenho original com a mesma função e avise em uma frase. Não modele pessoa real reconhecível de forma degradante ou sexual.

### Padrões quando o usuário não disser

São pontos de partida, não regras de engine. Limite dado pelo usuário vence.

| Tipo | Triângulos, PC/console | Triângulos, celular | Textura |
|---|---|---|---|
| Prop pequeno | 500 a 5 mil | 200 a 1,5 mil | 512 a 1024 |
| Arma ou item em primeira pessoa | 10 a 30 mil | 3 a 8 mil | 2048 |
| Veículo principal | 40 a 80 mil | 10 a 20 mil | 2048 |
| Personagem principal | 30 a 80 mil | 8 a 15 mil | 2048 |
| Peça modular de cenário | 200 a 5 mil | 100 a 1,5 mil | 1024 |

No celular, use metade do tamanho de textura. Sem plataforma informada, assuma PC. Materiais: de 1 a 6.

## 2. Preparar o ambiente

Use o que estiver disponível e teste antes de planejar em cima:

1. **Blender por Python (preferido):** `pip install bpy` (em ambiente gerenciado, `--break-system-packages`). Ele modela, abre UV, faz bake, renderiza e exporta GLB. Renderize com Cycles em CPU, com poucas amostras para conferência.
2. **Sem Blender:** gere a malha por código com outra biblioteca que exporte GLB, e confira em um visualizador.
3. **Sem execução de código:** faça uma página 3D interativa com botão de exportar GLB e diga que não conferiu o arquivo exportado.

Trabalhe com um script único e parametrizado, com medidas no topo e uma função por peça. Assim cada correção refaz só o necessário.

## 3. Convenções

- Escala real em metros. Transformações de escala e rotação aplicadas.
- No GLB: Y para cima, frente em +Z, lado esquerdo do objeto em +X. No Blender isso equivale a frente em -Y e Z para cima, exportando com `export_yup=True`.
- Origem no centro da base, no chão. Item de mão: origem no ponto de pegada. Peça modular: origem em um canto, com medidas em grade fixa.
- Peça móvel é objeto separado, com pivot no eixo real de giro (cubo da roda, dobradiça, articulação) e pai correto.
- O que não gira junto fica fora do objeto que gira, como o disco de freio em relação à roda.
- Nomes em minúsculas, sem espaço ou acento, com sufixo de lado: `roda_diant_esq`. Nada de `Cube.001`.
- Colisão: malhas convexas simples com nome começando em `col_`, sem material.

## 4. Modelar por etapas

Não avance com a etapa anterior errada.

1. **Blockout.** Só volumes simples. Renderize no mesmo ângulo da foto e compare lado a lado. Corrija silhueta e proporção aqui, porque depois custa caro.
2. **Forma média.** Curvas, espessura, painéis, encaixes e peças funcionais. Coisas reais têm suporte, dobradiça e parafuso: nada fica preso no ar.
3. **Detalhe.** Vai na malha o que muda a silhueta ou pega sombra visível. O resto vai em normal map ou textura.
4. **UV, texturas e materiais** (seção 5).
5. **Partes móveis, colisão e, se pedido, rig, animação e LODs.**

Para ganhar qualidade:

- Aresta perfeitamente viva parece falsa. Use bevel pequeno nas bordas visíveis e normais ajustadas.
- Distribua o detalhe: áreas ricas perto de áreas calmas. Detalhe uniforme vira ruído.
- Quebre a simetria perfeita com desgaste, amassados e peças diferentes.
- Gaste triângulos onde a câmera olha. Remova faces que nunca aparecem.
- Modificadores e booleanas devem terminar em malha limpa, sem faces internas ou duplicadas.

### Por tipo

- **Veículo:** rodas, portas, capô e volante separados; suspensão visível; interior no nível que a janela revela.
- **Personagem ou criatura:** pose A ou T, laços de arestas nas articulações, uma malha contínua onde deforma. Com rig, teste poses extremas. Forma orgânica gerada por código tem limite de qualidade: prefira o estilizado e avise.
- **Arma ou item:** gatilho, carregador e partes móveis separados. É objeto visual de jogo: não inclua medidas ou mecanismo interno funcionais.
- **Cenário:** peças que encaixam na grade sem fresta; teste montando várias juntas.
- **Vegetação:** folhas em planos com recorte alfa e poucas camadas sobrepostas.

## 5. Texturas e materiais

- PBR metal/rugosidade: base color, normal, e um mapa com oclusão, rugosidade e metal. Emissivo só se precisar.
- **Nós procedurais do Blender não vão para o GLB.** Faça bake para imagem antes de exportar. Sem isso, o modelo aparece liso ou sem cor na engine.
- Metal é 0 ou 1 na maior parte da superfície. O que diferencia materiais é a rugosidade: varie-a dentro de cada um.
- Base color sem luz nem sombra pintada, salvo no estilo pintado à mão.
- Desgaste com causa: metal exposto nas quinas, ferrugem abaixo de juntas, sujeira embaixo e nos cantos, fuligem na saída de calor.
- UV sem sobreposição no bake, com margem entre ilhas e densidade parecida entre peças. Espelhe só onde a repetição não aparece.
- Decalques e textos: confira se não saíram espelhados.
- Vidro transparente em material próprio e com pouca área.

## 6. Conferir

São duas conferências, e as duas são obrigatórias.

### Visual

Reimporte o GLB em uma cena vazia e renderize esse arquivo, não a cena original. Faça frente, lado, trás, cima, três quartos e dois closes, e **olhe as imagens**. Procure:

- diferença de silhueta ou proporção em relação à referência;
- peça flutuando, atravessando outra ou desalinhada;
- face invertida, superfície piscando, sombreamento manchado;
- costura visível, textura esticada ou borrada, material trocado;
- traço da ficha que ficou faltando;
- aparência de blocos genéricos encostados uns nos outros.

Gire cada peça móvel uns 30 graus e veja se o eixo está certo e se nada atravessa. Corrija e repita até não achar defeito relevante; duas ou três rodadas costumam bastar.

### Técnica

Salve como `check_glb.py` e rode `python3 check_glb.py modelo.glb`. Só usa a biblioteca padrão. A caixa é medida na pose de repouso.

```python
import json, struct, sys
from itertools import product

def mul(a, b):
    return [[sum(a[i][k]*b[k][j] for k in range(4)) for j in range(4)] for i in range(4)]

def local(n):
    if "matrix" in n:
        m = n["matrix"]
        return [[m[c*4+r] for c in range(4)] for r in range(4)]
    x, y, z, w = n.get("rotation", [0, 0, 0, 1])
    s, t = n.get("scale", [1, 1, 1]), n.get("translation", [0, 0, 0])
    R = [[1-2*(y*y+z*z), 2*(x*y-z*w), 2*(x*z+y*w)],
         [2*(x*y+z*w), 1-2*(x*x+z*z), 2*(y*z-x*w)],
         [2*(x*z-y*w), 2*(y*z+x*w), 1-2*(x*x+y*y)]]
    return [[R[i][j]*s[j] for j in range(3)]+[t[i]] for i in range(3)]+[[0, 0, 0, 1]]

d = open(sys.argv[1], "rb").read()
assert d[:4] == b"glTF", "not a GLB"
g = json.loads(d[20:20+struct.unpack("<I", d[12:16])[0]])
acc, nodes = g.get("accessors", []), g.get("nodes", [])
total, lo, hi = 0, [1e9]*3, [-1e9]*3

def walk(i, parent, depth):
    global total
    n = nodes[i]; m = mul(parent, local(n)); tris = 0
    name = n.get("name", "UNNAMED"); col = name.lower().startswith("col_")
    for p in g["meshes"][n["mesh"]]["primitives"] if "mesh" in n else []:
        a = acc[p["attributes"]["POSITION"]]
        c = acc[p["indices"]]["count"] if "indices" in p else a["count"]
        mode = p.get("mode", 4)
        tris += c//3 if mode == 4 else max(c-2, 0) if mode in (5, 6) else 0
        if not col:
            for v in product(*zip(a["min"], a["max"])):
                for k in range(3):
                    q = sum(m[k][j]*v[j] for j in range(3))+m[k][3]
                    lo[k] = min(lo[k], q); hi[k] = max(hi[k], q)
        if "TEXCOORD_0" not in p["attributes"] and not col:
            print("  WARN no UV:", name)
    if not col: total += tris
    print("  "*depth+name, "tris", tris, "pivot", [round(m[k][3], 3) for k in range(3)])
    for c in n.get("children", []): walk(c, m, depth+1)

I = [[float(i == j) for j in range(4)] for i in range(4)]
for r in g["scenes"][g.get("scene", 0)]["nodes"]: walk(r, I, 0)
print("triangles (no collision):", total)
print("size XYZ m:", [round(h-l, 3) for l, h in zip(lo, hi)], "lowest Y:", round(lo[1], 3))
print("materials:", len(g.get("materials", [])), "textures:", len(g.get("textures", [])),
      "animations:", [a.get("name") for a in g.get("animations", [])], "skins:", len(g.get("skins", [])))
print("external files:", [x["uri"][:60] for x in g.get("images", [])+g.get("buffers", []) if "uri" in x and not x["uri"].startswith("data:")])
print("file MB:", round(len(d)/1e6, 2))
```

Confira: triângulos dentro do limite, tamanho real, ponto mais baixo perto de 0 quando o objeto fica no chão, pivots e nomes certos, nenhuma peça sem UV, materiais dentro do limite, nenhum arquivo externo. Se houver LODs no mesmo arquivo, o total soma todos: avalie cada um. Câmera, luz e chão da cena de teste ficam fora do GLB.

## 7. Entregar

1. O arquivo `.glb`.
2. Uma imagem em três quartos e uma folha com as outras vistas.
3. Visualizador 3D giratório, se o usuário pedir ou se for o jeito dele ver o modelo. Teste se o modelo carrega nele.

No texto, em poucas linhas: triângulos, materiais, dimensões e tamanho do arquivo; o que foi assumido ou inventado; o que não foi testado, como a importação na engine; e o ponto mais fraco do modelo. Não diga que está pronto se alguma conferência falhou.

Em pedido de ajuste, mude só a área pedida, preserve nomes, pivots e escala, e confira de novo.