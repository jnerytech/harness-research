# Pipeline de assets 3D para jogos: do briefing ao lançamento

Consulta das fontes: 2026-12-26. Todas foram lidas só em trechos de resultado de busca, não na íntegra. Kits, orçamento e export estão em [games.md](games.md); movimento, em [animation.md](animation.md).

## 1. TL;DR

- O caminho clássico é: briefing → concept → blockout → high poly → low poly → UV → bake → texturas → rig/animação → LOD e colisão → engine → build e QA → lançamento.
- Rig e animação só entram se o asset se deforma ou se move por esqueleto.
- Valide cedo: blockout testado dentro da engine custa pouco para mudar; asset texturizado e animado custa muito.

## 2. Problema que resolve

O modelo detalhado que o artista esculpe costuma ser pesado demais para renderizar em tempo real. O pipeline transfere a aparência desse modelo para uma versão leve, sem perder controle de escala, qualidade e performance.

## 3. Abordagens e trade-offs

### 3.1 Fluxo de um asset

```mermaid
flowchart TD
    A[Briefing e orçamento técnico] --> B[Concept e referências]
    B --> C[Blockout]
    C --> D{Funciona no jogo?}
    D -- não --> C
    D -- sim --> E[High poly]
    E --> F[Low poly / retopologia]
    F --> G[Abertura de UV]
    G --> H[Bake]
    H --> I{Bake limpo?}
    I -- não --> F
    I -- sim --> J[Texturas e materiais PBR]
    J --> K{Deforma ou anima?}
    K -- sim --> L[Rig e skinning]
    L --> M[Animação]
    M --> N[LODs e colisão]
    K -- não --> N
    N --> O[Exportar e importar na engine]
    O --> P[Montagem: materiais, prefab, luz]
    P --> Q{Visual e performance ok?}
    Q -- não: volta à etapa da causa --> F
    Q -- sim --> R[Aprovado e versionado]
    R --> S[Build, QA e lançamento]
    S --> T[Patches e suporte]
```

A seta de reprovação aponta para o low poly como caso comum. O correto é voltar à etapa que causou o defeito.

### 3.2 O que cada etapa entrega

| Etapa | Entrega | Critério para avançar |
|---|---|---|
| Briefing | Função, plataforma, limites de polígonos e textura | Limites escritos |
| Concept | Referências, vistas do objeto | Direção de arte aprovada |
| Blockout | Volumes simples em escala real | Testado na engine, com câmera e personagem |
| High poly | Modelo com todo o detalhe | Silhueta e detalhe aprovados |
| Low poly | Malha leve e limpa | Dentro do orçamento, deforma bem nas articulações |
| UV | Superfície aberta em 2D | Pouca distorção, densidade consistente |
| Bake | Normal, AO e outros mapas | Sem manchas ou costuras visíveis |
| Texturas | Materiais PBR | Conferidos na luz do jogo |
| Rig e skinning | Esqueleto e pesos | Poses extremas sem quebrar |
| Animação | Clipes | Loops e transições corretos |
| LOD e colisão | Versões simplificadas e malha de colisão | Troca de LOD discreta |
| Engine | Prefab/Blueprint pronto | Medido no hardware alvo |

Os critérios são **[opinião]**.

### 3.3 Onde o fluxo muda

| Caso | Mudança |
|---|---|
| Low poly estilizado | **[opinião]** Pode pular high poly e bake |
| Cenário modular | **[opinião]** Kit de peças com medidas fixas e texturas compartilhadas |
| Unreal com Nanite | **[fato]** LOD é automático [2]. **[inferência]** Reduz a necessidade de retopologia agressiva em malhas compatíveis, mas não elimina UV, materiais e colisão |
| Plataforma sem Nanite | **[fato]** A engine usa uma fallback mesh simplificada [3] |

### 3.4 Onde o asset entra no projeto

```mermaid
flowchart LR
    P[Protótipo com blockouts] --> V[Vertical slice: poucos assets finais]
    V --> G{Custo e qualidade validados?}
    G -- não --> P
    G -- sim --> R[Produção em lote]
    R --> A[Alpha] --> B[Beta] --> L[Lançamento] --> S[Suporte]
```

**[opinião]** Não comece a produção em lote antes de levar um asset de cada tipo até o fim. É isso que revela o custo real. Ver [game-development](../software-engineering/practices/game-development.md).

## 4. Evidência

| Afirmação | Status |
|---|---|
| Ordem blockout → high → low → UV → bake → PBR → rig/LOD → engine | Convergente entre estúdios e tutoriais [1][4]. É prática de mercado, não estudo |
| Posição do rig e dos LODs | **[inferência]** Varia entre equipes e pode andar em paralelo com texturas |
| Tempo médio por etapa | Não pesquisado aqui |

## 5. Aplicação prática

1. Escolha um prop simples, sem animação, e percorra o fluxo inteiro.
2. Depois, repita com um personagem.
3. Automatize as checagens objetivas na importação: escala, pivot, nomes, contagem de polígonos, tamanho de textura.

**[inferência]** O passo 3 é o equivalente a CI para arte, e também um bom alvo para agentes: a verificação é objetiva, ao contrário do julgamento estético.

## 6. Fontes

Consultadas em 2026-12-26, em trechos de busca.

1. Game-Ace, [3D modeling for video games](https://game-ace.com/blog/3d-modeling-for-video-games) (fornecedor de serviço)
2. Epic Games, [Nanite Virtualized Geometry](https://dev.epicgames.com/documentation/en-US/unreal-engine/nanite-virtualized-geometry-in-unreal-engine)
3. Epic Games, [Nanite Technical Details](https://dev.epicgames.com/documentation/unreal-engine/nanite-technical-details?lang=en-US)
4. Kaedim, [Stages of a Game-Ready Asset](https://docs.kaedim3d.com/creating-assets/game-ready-assets/stages-of-a-game-ready-asset) (fornecedor de ferramenta)
