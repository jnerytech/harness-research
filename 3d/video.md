# 3D para vídeo

**TL;DR:** no vídeo, a câmera é sua: só o que aparece no shot precisa existir. O projeto escala por shot, com animação, efeitos e luz em arquivos separados que se linkam. Aprove o tempo com animatic e playblast antes de renderizar, e renderize sequência de imagens, nunca direto em vídeo.

Fontes consultadas em 2026-12-25. Base comum em [project-structure.md](project-structure.md); movimento em [animation.md](animation.md).

## 1. Problema que resolve

Render é caro e lento. O pipeline existe para que as decisões de história, câmera e tempo sejam tomadas quando mudar ainda é barato, e para que uma falha não jogue horas de render fora.

## 2. Abordagens e trade-offs

### Do roteiro ao arquivo final

```mermaid
flowchart LR
  A[Storyboard] --> B[Animatic com som]
  B --> C[Layout: câmera e blockout]
  C --> D[Animação]
  D --> E[Efeitos]
  D --> F[Luz]
  E --> F
  F --> G[Render em sequência]
  G --> H[Composição e cor]
  H --> I[Montagem e vídeo final]
  C -. playblast .-> B
  D -. playblast .-> B
```

No Blender Studio, as partes do animatic vão sendo trocadas pelos shots de layout e, depois, pelas versões seguintes ([editorial](https://studio.blender.org/tools/artist-guide/pre-production/editorial)) **[fato]**. A montagem existe desde o começo e sempre roda inteira. É integração contínua aplicada a filme **[inferência]**.

### Um shot, vários arquivos

Como foi feito em [Sprite Fright](https://studio.blender.org/blog/exploring-production-files/) **[fato]**:

| Arquivo | Contém | Entrega |
|---|---|---|
| Animação | Personagens e props linkados, com coleções pesadas desligadas para o playback fluir | Collection `<shot>.anim.output` |
| Efeitos | Fogo, fluido, fumaça, partículas | Collection própria |
| Luz | Luzes, set dressing extra, ambiente e composição | Frames finais |

A collection de output é uma interface: o arquivo de luz enxerga só ela, e o animador muda o resto sem quebrar ninguém **[inferência]**.

| Organização | Quando usar **[opinião]** |
|---|---|
| Uma cena, várias câmeras | Vídeo curto, um ambiente, uma pessoa |
| Um arquivo por shot, assets linkados | A partir de alguns shots, ou se houver revisão de cliente |
| Um arquivo por tarefa em cada shot | Mais de uma pessoa no mesmo shot |

### Render

| | Sequência de imagens | Direto em vídeo |
|---|---|---|
| Queda no meio | Continua do frame que faltou | Perde ou corrompe o arquivo |
| Refazer um trecho | Só os frames afetados | Tudo |
| Composição depois | Sim, com passes em EXR | Muito limitada |
| Espaço em disco | Alto | Baixo |

O manual do Blender trata a sequência como o caminho estável e desaconselha o render direto em vídeo ([2.82](https://docs.blender.org/manual/en/2.82/render/output/animation.html)) **[fato]**. A página é antiga, mas o motivo não mudou. Exceção: playblast e teste curto.

- **Intermediário:** o manual recomenda OpenEXR, que guarda cor scene linear sem perda ([4.2](https://docs.blender.org/manual/de/4.2/render/color_management.html)) **[fato]**.
- **Farm:** o [Flamenco](https://flamenco.blender.org/usage/job-types/builtin), do Blender Studio, distribui frames entre máquinas e monta um preview **[fato]**.

### Cor

- Renderize e componha em scene linear; converta para a tela só na saída.
- Escolha a view transform no início e mantenha em todos os shots. O Blender oferece [AgX e ACES 2.0, entre outras](https://docs.blender.org/manual/en/dev/render/color_management/displays_views.html) (manual dev) **[fato]**.
- Normal map, roughness e displacement são dado, não cor: marque como Non-Color.
- AgX para projeto independente, ACES quando outra ferramenta ou parceiro já usa **[opinião]**.

### OpenUSD

USD permite que cada departamento trabalhe em sua própria layer, e a composição resolve o resultado sem destruir o original ([Pixar](https://graphics.pixar.com/usd/docs/)) **[fato]**. Vale quando há várias ferramentas ou estúdios. Dentro só do Blender, link e override cobrem o caso com menos complexidade **[opinião]**.

## 3. Evidência

- **Caso documentado:** divisão por tarefa e montagem contínua, em produção aberta e com arquivos publicados.
- **Documentação oficial:** sequência de imagens, EXR e gestão de cor.
- **Dogma:** "vídeo precisa de malha altíssima". Precisa do que a câmera mostra; fundo distante e desfocado não **[opinião]**.
- **Não encontrado:** dado comparando o custo de retrabalho com e sem animatic. A recomendação se apoia em prática de estúdio.

## 4. Aplicação prática

Vídeo curto feito por uma pessoa **[opinião]**:

1. Monte um animatic com imagens paradas e som. Acerte a duração ali.
2. Faça o layout com blocos e a câmera final. Troque no animatic.
3. Detalhe só o que a câmera vê.
4. Anime e exporte playblast; aprove o movimento antes da luz.
5. Renderize um frame por shot em qualidade final e meça o tempo.
6. Calcule o total: segundos × fps × tempo por frame. Se não couber, corte samples, resolução ou shots agora.
7. Renderize em EXR ou PNG, componha e só então gere o vídeo.

Exemplo do passo 6: 30 s a 24 fps são 720 frames. A 2 min por frame, dá 24 horas de máquina.

**Conexão com harnesses [inferência]:** o frame é uma tarefa idempotente com saída em arquivo. Por isso o render retoma e paraleliza bem, o mesmo princípio de checkpoint para agentes de longa duração.

## 5. Fontes

Todas consultadas em 2026-12-25.

- [Blender Studio: exploring the production files](https://studio.blender.org/blog/exploring-production-files/)
- [Blender Studio: editorial](https://studio.blender.org/tools/artist-guide/pre-production/editorial) (trechos de busca)
- [Manual do Blender 2.82: rendering animations](https://docs.blender.org/manual/en/2.82/render/output/animation.html) (trechos de busca)
- [Manual do Blender 4.2: color management](https://docs.blender.org/manual/de/4.2/render/color_management.html) (trechos de busca)
- [Manual do Blender dev: displays and views](https://docs.blender.org/manual/en/dev/render/color_management/displays_views.html) (trechos de busca)
- [Flamenco: job types](https://flamenco.blender.org/usage/job-types/builtin) (trechos de busca)
- [Pixar: Introduction to USD](https://graphics.pixar.com/usd/docs/) (trechos de busca)
