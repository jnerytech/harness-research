# Projeto 3D que escala: estrutura comum a jogo e vídeo

**TL;DR:** jogo e vídeo compartilham a mesma base: um asset-fonte de alta qualidade, contratos fixos (escala, pivot, nomes) e saídas geradas para cada destino. O que muda é o fim do pipeline: orçamento por frame no jogo, imagem final no vídeo. Se o projeto vai para os dois, bifurque no export, não na modelagem.

Fontes consultadas em 2026-12-25. Os exemplos usam o Blender. Detalhes por destino em [games.md](games.md) e [video.md](video.md); movimento em [animation.md](animation.md).

## 1. Problema que resolve

Um projeto 3D trava quando mudar uma coisa exige refazer várias: pivot errado em centenas de cópias, rig refeito porque a malha mudou, cena que só abre na máquina de quem criou. As causas são as mesmas do software: acoplamento, duplicação e falta de contrato.

| Software | Equivalente em 3D |
|---|---|
| Módulo, biblioteca | Asset em arquivo próprio, linkado nas cenas |
| Instância, herança | Mesh data compartilhado, material instance, library override |
| Interface pública | Escala, pivot, grid, nomes de objetos e bones |
| Código-fonte e build | `.blend` e o FBX, glTF ou frame gerado |
| Breaking change | Mudança de rig ou hierarquia que quebra cenas prontas |
| Lint e CI | Validação de nome, escala, triângulos, UV e dependências |

A tabela é analogia nossa **[inferência]**.

## 2. Abordagens e trade-offs

### Um asset-fonte, várias saídas

O guia de 3D Commerce da Khronos parte de um "Base Asset" de alta resolução, com vida longa, e gera dele variantes otimizadas por destino ([Publishing Targets](https://github.com/mlimper/3DC-Asset-Creation/blob/main/asset-creation-guidelines/full-version/sec99_PublishingTargets/PublishingTargets.md)) **[fato]**. O guia é de e-commerce; estender a ideia a jogo e vídeo é **[inferência]**.

```mermaid
flowchart LR
  C[Conceito e referência] --> B[Blockout]
  B --> S[Asset-fonte: malha, UV, material, rig]
  S --> G[Export: baixa resolução, bake, bones de deformação]
  S --> V[Link nos shots: alta resolução, rig completo]
  G --> E[Engine]
  V --> R[Render e composição]
```

| Decisão | Jogo | Vídeo | Se for para os dois |
|---|---|---|---|
| Malha | Orçamento de tempo real | O que a câmera mostra | Alta na fonte, baixa derivada com bake |
| Material | PBR que a engine entende | Qualquer node do renderer | PBR simples na base; efeitos só na versão de vídeo |
| Rig | Hierarquia estável, poucos bones exportados | Controles e deformers livres | Mesmo esqueleto de deformação, controles por cima |
| Animação | Clipes curtos, interrompíveis | Performance por shot | Compartilhe esqueleto e poses; anime separado |
| Luz | Tempo real ou bake | Por shot | Não compartilhe |

As recomendações da última coluna são **[opinião]**.

### Um arquivo ou vários

| Abordagem | Quando serve | Custo |
|---|---|---|
| Tudo em um `.blend` | Estudo, peça única | Ninguém trabalha em paralelo; o arquivo cresce sem limite |
| Assets em arquivos próprios, linkados | Projeto com reuso, mesmo solo | Exige caminhos relativos e nomes estáveis |
| Asset dividido por camada (modelagem, rig, shading) | Time com especialistas | Precisa de ferramenta de publish e merge |

O Blender Studio usa a terceira. Cada camada tem seu arquivo, publica só o que é dela, e apenas breaking change cria versão nova do asset; os shots prontos continuam no rig antigo ([asset pipeline](https://studio.blender.org/blog/asset-pipeline-update-2022)) **[fato]**. O texto descreve o desenho de 2022, que pode ter evoluído.

### Link, append e override

- **Link** mantém a referência ao original; **append** copia e perde o vínculo.
- **Library override** edita localmente um dado linkado e mantém a sincronia com a fonte ([manual](https://docs.blender.org/manual/en/5.2/files/linked_libraries/library_overrides.html)) **[fato]**.
- O manual recomenda que todas as collections do personagem sejam filhas de uma raiz; fora disso, o override fica menos confiável **[fato]**.

## 3. Contratos do projeto

Defina antes do primeiro asset final e não mude no meio.

| Contrato | Regra sugerida | Base |
|---|---|---|
| Unidade | Metros; um cubo de 1 m de teste no destino | Unity sugere o [cubo de 1 metro](https://docs.unity3d.com/560/Documentation/Manual/HOWTO-ArtAssetBestPracticeGuide.html) (página antiga, 5.6) |
| Transform | Rotação e escala aplicadas antes de rig e export | **[opinião]**, prática comum |
| Pivot | No ponto de encaixe ou no eixo de rotação | Mudar tarde custou [correção manual em centenas de instâncias](https://gamedeveloper.com/design/skyrim-s-modular-approach-to-level-design) na Bethesda |
| Nome | Prefixo de tipo + identificador do asset | [Blender Studio](https://studio.blender.org/tools/naming-conventions/datablock-names), [Epic](https://dev.epicgames.com/documentation/unreal-engine/recommended-asset-naming-conventions-in-unreal-engine-projects) |
| Versão da ferramenta | Uma só para o projeto inteiro | Blender 5.2 é [LTS até julho de 2028](https://www.blender.org/releases/5-2/); a estável é a [5.3](https://projects.blender.org/blender/blender-developer-docs/raw/branch/main/docs/release_notes/index.md) |

Nomes no Blender Studio **[fato]**: `CH-` personagem, `PR-` prop com rig, `LI-` item de biblioteca, `SE-` set; dentro do arquivo, `GEO-`, `RIG-`, `LGT-`, `HLP-` e `TMP-`. O nome é único na produção inteira, porque nome repetido desestabiliza os overrides.

### Estrutura de pastas sugerida **[opinião]**

```text
projeto/
├── assets/
│   ├── characters/   um .blend por personagem
│   ├── props/
│   ├── environment/  kits modulares
│   └── materials/    materiais e node groups compartilhados
├── animation/        clipes de jogo, um arquivo por personagem ou conjunto
├── shots/            vídeo: uma pasta por shot
├── textures/
├── export/           gerado; nunca editado à mão
└── render/           gerado; fora do versionamento
```

### Versionamento

Binário não tem merge, então o que evita conflito é lock e arquivo pequeno por responsabilidade.

| Opção | Situação |
|---|---|
| Perforce P4 | [Comum com Unreal](https://www.perforce.com/blog/vcs/how-use-unreal-engine-5-perforce), com lock de arquivo. A fonte é o fornecedor. |
| Git + Git LFS | Suficiente para uma pessoa ou time pequeno **[opinião]**. Configure o LFS antes do primeiro commit. |
| Lore | Open source da Epic, de junho de 2026, ainda pré-1.0 e com [lock apenas consultivo](https://get.assembla.com/blog/lore-vs-perforce/). A análise é de um fornecedor que hospeda Perforce. |

## 4. Evidência

- **Sustentado por caso documentado:** kits modulares, camadas por departamento, custo de mudar pivot tarde. São relatos de quem fez, não comparações controladas.
- **Sustentado por documentação oficial:** overrides, nomes, suporte de versões.
- **Convenção, sem prova de superioridade:** qual prefixo usar, qual estrutura de pastas. O ganho está em ser consistente **[inferência]**.
- **Não encontrado:** estudo controlado que meça produtividade entre estruturas de projeto 3D.

## 5. Aplicação prática

1. Escreva os contratos da seção 3 em uma página.
2. Faça um asset feio e leve até o fim nos dois destinos: engine e frame renderizado.
3. Corrija escala, eixo, pivot e material nesse asset, não em cinquenta.
4. Só então produza em volume.

**Conexão com harnesses [inferência]:** o Blender é scriptável em Python, então os contratos viram checagem automática: nome fora do padrão, escala não aplicada, textura ausente, triângulos acima do limite. Se um agente gerar ou editar assets, essa validação determinística faz o papel dos testes.

## 6. Fontes

Todas consultadas em 2026-12-25.

- [Blender Studio: datablock names](https://studio.blender.org/tools/naming-conventions/datablock-names)
- [Blender Studio: asset pipeline update 2022](https://studio.blender.org/blog/asset-pipeline-update-2022)
- [Manual do Blender 5.2: library overrides](https://docs.blender.org/manual/en/5.2/files/linked_libraries/library_overrides.html) (lido por trechos de busca)
- [Notas de versão do Blender](https://projects.blender.org/blender/blender-developer-docs/raw/branch/main/docs/release_notes/index.md)
- [Khronos 3D Commerce: Publishing Targets v1.0](https://github.com/mlimper/3DC-Asset-Creation/blob/main/asset-creation-guidelines/full-version/sec99_PublishingTargets/PublishingTargets.md) (cópia do guia, de 2020)
- [Epic: nomes de assets](https://dev.epicgames.com/documentation/unreal-engine/recommended-asset-naming-conventions-in-unreal-engine-projects)
- [Joel Burgess: Skyrim's Modular Approach to Level Design](https://gamedeveloper.com/design/skyrim-s-modular-approach-to-level-design)
- [Perforce com Unreal Engine 5](https://www.perforce.com/blog/vcs/how-use-unreal-engine-5-perforce)
- [Assembla: Lore vs Perforce](https://get.assembla.com/blog/lore-vs-perforce/)
