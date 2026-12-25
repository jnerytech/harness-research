# 3D para jogos

**TL;DR:** no jogo, cada frame tem orçamento e a câmera é do jogador. Por isso a indústria valida cedo com graybox, reaproveita kits modulares e entrega à engine uma versão enxuta do asset. O limite certo de triângulos depende da plataforma: meça na engine, não copie número de fórum.

Fontes consultadas em 2026-12-25. Base comum em [project-structure.md](project-structure.md); movimento em [animation.md](animation.md).

## 1. Problema que resolve

Produzir muito conteúdo, com time limitado, que rode em tempo real e possa ser visto de qualquer ângulo. Otimizar no fim sai caro, porque o erro já está em todos os assets.

## 2. Abordagens e trade-offs

### Do blockout à engine

```mermaid
flowchart LR
  A[Graybox jogável] --> B[Alta resolução]
  B --> C[Retopologia]
  C --> D[UV e bake]
  D --> E[Textura PBR]
  E --> F[Rig e skin, se deformar]
  F --> G[Export]
  G --> H[Teste na engine]
  H -. escala, pivot, custo .-> A
```

A sequência é a usual, mas varia por estúdio e por asset **[inferência]**. Asset rígido pula rig; asset com Nanite pode pular a retopologia.

### Kits modulares: o caso Skyrim

[Relato de Joel Burgess, GDC 2013](https://gamedeveloper.com/design/skyrim-s-modular-approach-to-level-design) **[fato]**:

- 10 pessoas cuidaram das dungeons: 8 level designers e 2 artistas de kit, num time de cerca de 90.
- 7 kits geraram mais de 400 células.
- Prova de conceito levava de 1 a 3 semanas; graybox, de 1 a 4; acabamento, alguns meses.
- O footprint de um sub-kit deve ser múltiplo do footprint dos outros, e a peça fica dentro dele.
- O teste de estresse consiste em fechar o kit em loop e empilhar na vertical. É ali que o erro de grid aparece.
- Repetição de detalhe pequeno cansa mais do que repetição de arquitetura.

| | Modular | Peça única |
|---|---|---|
| Custo inicial | Alto: grid, encaixes e testes | Baixo |
| Custo por cenário novo | Baixo | Alto |
| Risco | Aparência repetida | Não escalar |
| Use em | Interiores, cidades, volume | Pontos de destaque |

### Geometria: LOD manual ou virtualizada

| | LOD tradicional | Nanite (Unreal) |
|---|---|---|
| Como funciona | Versões mais simples conforme a distância | Escolhe o detalhe por cluster em tempo real |
| Trabalho do artista | Gerar e revisar cada nível | Quase nenhum por mesh |
| Cuidado | Transição visível | Recurso sem suporte cai no fallback mesh |

- A Unity sugere cortar cerca de [50% dos triângulos por nível](https://unity.com/how-to/mobile-game-optimization-tips-part-1), em guia de mobile **[fato]**.
- A [documentação atual da Epic](https://dev.epicgames.com/documentation/unreal-engine/nanite-virtualized-geometry-in-unreal-engine) lista skeletal mesh entre os tipos aceitos pelo Nanite **[fato]**. Material antigo diz o contrário; confira a versão da engine.
- Plataforma sem Nanite usa o [fallback mesh](https://dev.epicgames.com/documentation/unreal-engine/nanite-technical-details), então ele também precisa ficar bom **[inferência]**.

### Orçamento

Não encontramos número universal, e a própria [Unity evita dar um](https://docs.unity.com/en-us/engine/6000.7/manual/assets-and-media/asset-types/models/creating-dccassets/modeling-optimized-characters). Como ordem de grandeza para **web e AR**, a Khronos publicou em 2020:

| Destino | Arquivo | Triângulos | Textura |
|---|---|---|---|
| Item único, AR mobile ou catálogo web | 3 MB | 150 mil | 2K |
| Item único, web desktop | 3 MB | 250 mil | 2K |
| Um item entre vários na cena | 1 MB | 40 mil | 1K |

Fonte: [Publishing Targets v1.0](https://github.com/mlimper/3DC-Asset-Creation/blob/main/asset-creation-guidelines/full-version/sec99_PublishingTargets/PublishingTargets.md) **[fato]**. É meta de produto em vitrine, não de personagem em jogo.

Para personagem, a Unity recomenda ([doc](https://docs.unity.com/en-us/engine/6000.7/manual/assets-and-media/asset-types/models/creating-dccassets/modeling-optimized-characters)) **[fato]**:

- um só Skinned Mesh Renderer; dois podem quase dobrar o tempo de render do modelo;
- o mínimo de materiais, com um extra só quando a parte pede outro shader;
- até quatro influências de bone por vértice.

O contador do Blender engana: a engine divide vértices em quebras de UV e de normal, e o total sobe.

### Formato de export

| Formato | Quando | Cuidado |
|---|---|---|
| FBX | Unreal e pipelines tradicionais | A Unreal documenta [FBX 2020.2](https://dev.epicgames.com/documentation/unreal-engine/fbx-skeletal-mesh-pipeline-in-unreal-engine) e uma animação por skeletal mesh em cada arquivo |
| glTF/GLB | Web e engines com suporte | Quads viram triângulos; curvas precisam virar mesh ([manual 2.91](https://docs.blender.org/manual/zh-hans/2.91/addons/import_export/scene_gltf2.html)) |

No [exporter FBX do Blender](https://docs.blender.org/api/4.5/bpy.ops.export_scene.html), `add_leaf_bones` vem ligado e `use_armature_deform_only` vem desligado (API 4.5) **[fato]**. Para engine, o usual é inverter os dois **[opinião]**.

## 3. Evidência

| Afirmação | Situação |
|---|---|
| Kits reduzem custo por cenário | Relato de estúdio, sem grupo de comparação |
| Validar em graybox antes do acabamento | Relato de estúdio; coerente com iteração curta em software |
| "Tudo tem que ser quad" | Exagero. A GPU só usa triângulos; quad importa em deformação, subdivision e edição |
| "Low poly sempre" | Depende da engine e da plataforma |
| "Merge de meshes sempre ajuda" | Controverso. Reduz draw calls, mas a [Unity alerta](https://docs.unity.com/en-us/asset-transformer-sdk/2025.7/manual/sdktips/export-guidelines) que destrói instâncias e aumenta o arquivo |

## 4. Aplicação prática

Checklist antes do export **[opinião]**:

- [ ] Rotação e escala aplicadas; pivot no lugar certo
- [ ] Normais corretas e nenhuma face solta
- [ ] UV sem sobreposição indevida e densidade de textura coerente com os vizinhos
- [ ] Modifiers aplicados só na cópia exportada
- [ ] Malha triangulada igual no bake e na engine
- [ ] Colisão simples, separada da malha visual
- [ ] Nome no padrão
- [ ] Testado na engine, com a câmera e a luz do jogo

**Conexão com harnesses [inferência]:** graybox é walking skeleton, e o orçamento por asset é um performance budget. Os itens mensuráveis do checklist podem virar script e bloquear o export.

## 5. Fontes

Todas consultadas em 2026-12-25.

- [Joel Burgess: Skyrim's Modular Approach to Level Design](https://gamedeveloper.com/design/skyrim-s-modular-approach-to-level-design)
- [Epic: Nanite](https://dev.epicgames.com/documentation/unreal-engine/nanite-virtualized-geometry-in-unreal-engine) e [detalhes técnicos](https://dev.epicgames.com/documentation/unreal-engine/nanite-technical-details) (lidos por trechos de busca)
- [Epic: pipeline FBX de skeletal mesh](https://dev.epicgames.com/documentation/unreal-engine/fbx-skeletal-mesh-pipeline-in-unreal-engine) (trechos de busca)
- [Unity: personagens otimizados](https://docs.unity.com/en-us/engine/6000.7/manual/assets-and-media/asset-types/models/creating-dccassets/modeling-optimized-characters)
- [Unity: otimização de arte para mobile](https://unity.com/how-to/mobile-game-optimization-tips-part-1) (trechos de busca)
- [Unity: Asset Transformer, export](https://docs.unity.com/en-us/asset-transformer-sdk/2025.7/manual/sdktips/export-guidelines) (trechos de busca)
- [Khronos 3D Commerce: Publishing Targets v1.0](https://github.com/mlimper/3DC-Asset-Creation/blob/main/asset-creation-guidelines/full-version/sec99_PublishingTargets/PublishingTargets.md)
- [Blender: API de export, 4.5](https://docs.blender.org/api/4.5/bpy.ops.export_scene.html) (trechos de busca)
