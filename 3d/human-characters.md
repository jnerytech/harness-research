# Personagens humanos 3D para jogos

**TL;DR:** decida estilo, distância de câmera e número de personagens em tela antes de tudo, porque isso define o orçamento. Personagem falha em movimento, não parado: teste a deformação com rig provisório antes de texturizar. Para humano realista, partir de uma base pronta costuma valer mais que modelar do zero.

Fontes consultadas em 2026-12-30, salvo indicação. **(R)** = página lida via resumo; **(B)** = só trecho em resultado de busca. O fluxo geral está em [asset-pipeline.md](asset-pipeline.md), o export em [games.md](games.md) e o rig em [animation.md](animation.md).

## 1. Problema que resolve

Humanos são o asset mais difícil: o jogador percebe erro de proporção, rosto e movimento com facilidade, a malha se deforma o tempo todo e o custo se multiplica pelo número de personagens em tela.

## 2. Abordagens e trade-offs

### De onde partir

| Caminho **[opinião]** | Use quando | Custo |
|---|---|---|
| Base pronta ou gerador de humanos | Realista, equipe pequena, muitos NPCs | Menos identidade visual, licença a conferir |
| Base mesh própria + variações | Elenco estilizado e coeso | Investimento inicial, depois barato |
| Escultura do zero | Protagonista ou estilo único | Mais lento, exige anatomia |
| Scan | Semelhança com pessoa real | Limpeza, retopologia, direito de imagem |
| Geração por IA | Concept, blockout, figurante distante | Topologia e rig precisam de revisão |

Exemplo de licença: o MetaHuman é gratuito abaixo de US$ 1 milhão de receita e pode ser usado em qualquer engine [1] **[fato]**. Confira o EULA antes de publicar.

### Fluxo com portão de deformação

```mermaid
flowchart TD
    A[Estilo, câmera, plataforma, qtd. em tela] --> B[Referências e proporção]
    B --> C[Blockout na engine]
    C --> D[Escultura]
    D --> E[Retopologia]
    E --> F[Rig provisório + poses extremas]
    F --> G{Deforma bem?}
    G -- não --> E
    G -- sim --> H[UV, bake, texturas]
    H --> I[Rig final, rosto, roupa, cabelo]
    I --> J[LODs]
    J --> K{Ok no hardware alvo, com N personagens?}
    K -- não: volta à causa --> E
    K -- sim --> L[Aprovado]
```

O portão antes da UV é a prática que mais economiza retrabalho: mudar topologia depois invalida UV, bake e pesos **[opinião]**.

### Forma e proporção

Tudo aqui é prática de ofício **[opinião]**:

- Ordem: silhueta → volumes grandes → planos do rosto → detalhe. Poro não salva proporção errada.
- Adulto realista tem cerca de 7,5 cabeças de altura; o estilizado muda isso de propósito.
- Erros comuns: mãos e pés pequenos, olhos grandes ou altos demais, orelha fora do lugar, pescoço cilíndrico, ombro sem clavícula.
- Quebre a simetria no fim, depois de rig e pesos.
- Avalie na câmera e na luz do jogo, não no close do editor.

### Topologia

- Guias de praticantes convergem: as arestas seguem a musculatura [2][3], com loops de suporte em cotovelos, joelhos, ombros e punhos [4] **[fato]**.
- Três loops por articulação que dobra é um bom mínimo, com mais densidade no lado externo **[opinião]**.
- Triângulo é aceitável onde não deforma. "Só quads" é regra de edição, não de render: a GPU desenha triângulos **[opinião]**.
- Apague a pele coberta por roupa: economiza e evita que ela atravesse o tecido **[opinião]**.

### Rig e skinning

- Linear blend skinning, o método padrão, perde volume: o cotovelo colapsa e o antebraço torce como papel de bala. Dual quaternion corrige os dois, mas cria inchaço na dobra [5] **[fato]**.
- Distribuir a torção em bones de twist é a correção usual no antebraço [4] **[fato]**. Faça o mesmo em braço e coxa, e use corretivos em ombro e quadril **[opinião]**.
- Teste sempre: braços para cima, agachamento, cotovelo a 140°, punho a 90°, torção de tronco **[opinião]**.
- Um esqueleto único para o elenco permite compartilhar animação **[opinião]**.
- Exemplo de requisito de engine: a Unity exige ao menos 15 bones para humanoide [6] e T-pose para montar o Avatar [7] **[fato]**.

### Mãos

Sem marca, é prática de ofício **[opinião]**.

- A mão aberta vai do queixo ao meio da testa. O dedo médio, visto pelo dorso, tem cerca de metade do comprimento da mão.
- Os nós dos dedos formam um arco. O polegar nasce na lateral da palma, girado em relação aos outros dedos.
- Um guia de fornecedor recomenda 2 a 3 loops por nó e aponta o encontro dos dedos com a palma como ponto comum de falha [8] **[fato]**. A membrana entre os dedos avança até cerca de metade da primeira falange [9].
- Modele com dedos levemente flexionados e afastados: facilita pesos e bake.
- Rig: 3 bones por dedo; metacarpo extra no polegar e, se houver close, no mindinho. Longe da câmera, junte os dedos em grupos.
- Poses de teste: punho fechado, pinça polegar-indicador, mão espalmada, segurar o objeto real do jogo.

### Rosto

- Loops concêntricos em olhos e boca, mais um do nariz ao canto da boca. Sem eles, piscar e falar não funcionam.
- Pálpebra com espessura; interior da boca, dentes e língua como peças separadas. Olho é esfera própria, com pivot no centro.
- O conjunto de 52 blend shapes derivado do ARKit é descrito como padrão de fato em jogos [10], e a Apple permite usar só parte dos coeficientes [11] **[fato]**. Adotar esses nomes mantém a compatibilidade com captura facial.
- A Epic nota que a maioria dos rostos de jogo combina blend shapes com bones [12] **[fato]**. Divisão usual: bones para mandíbula, olhos e pálpebras; shapes para lábios, bochechas e corretivos.
- Olhos rendem mais que textura de pele: córnea com reflexo, sombra da pálpebra, linha úmida, piscadas e micro-movimentos.
- Pele: varie roughness por região, use subsurface scattering se couber, não pinte luz no base color.
- Poses de teste: piscar até fechar, "A", "O", "M/B/P", sorriso, raiva. Combine sorriso com boca aberta, onde shapes somados costumam quebrar.

### Cabelo

| Técnica **[opinião]** | Use quando | Cuidado |
|---|---|---|
| Malha sólida | Estilizado, personagem distante | Silhueta precisa ser forte |
| Cards | Realista portátil | Overdraw e ordenação de transparência |
| Strands | Hardware forte, close | Custo de GPU e memória |

- A Frostbite descreve cards como o padrão da indústria [13], mas isso está mudando: Indiana Jones and the Great Circle usou strands em quase tudo, e a equipe aponta o fluxo de cards como demorado [14] **[fato]**.
- Ordem dos cards: base que cobre o couro cabeludo → volume → mechas de quebra → fios soltos. Cada camada com menos cards que a anterior.
- Cards quase coplanares empilhados aumentam overdraw e flicker; prefira alpha clip a blend quando o visual permitir [15] **[fato]**.
- Pinte o couro cabeludo na cor do cabelo e suavize a linha frontal com fios curtos. Linha dura parece peruca.
- UV dos cards sempre na mesma direção, para o brilho anisotrópico seguir o fio.
- Escureça raiz e camadas internas: dá profundidade sem geometria.
- Movimento: poucos bones com física nas mechas longas; cabelo curto fica rígido na cabeça.

### Export para GLB

Testado em 2026-12-30 com Blender 5.3.1 em Python, em malhas mínimas. A importação em engine não foi testada **[fato]**.

| O que | Resultado |
|---|---|
| Shape keys com nomes do ARKit | Nomes preservados em `extras.targetNames` |
| Alpha → Math `Greater Than` → Principled | `alphaMode: MASK` |
| Alpha ligado direto no Principled | `alphaMode: BLEND` |
| Vértice com 6 influências, opções padrão | Só as 4 maiores ficam, renormalizadas, com aviso |
| O mesmo com `export_all_influences=True` | Todas ficam, em um segundo conjunto de joints |

### Orçamento

Especificação do MetaHuman, em vértices [16] **[fato]**. É referência, não meta:

| LOD | Cabeça | Joints da cabeça | Corpo | Influências (cabeça / corpo) |
|---|---|---|---|---|
| 0 | 24.000 | 713 | 30.500 | 12 / 8 |
| 1 | 12.000 | 529 | 7.600 | 12 / 8 |
| 2 | 6.000 | 397 | 3.350 | 12 / 8 |
| 3 | 2.500 | 283 | 1.507 | 8 / 4 |

- O cabelo em cards do LOD 0 soma 30.000 vértices, mais que a cabeça. Em iOS/Android, o melhor LOD indicado é o 3, com textura de até 2048 [16] **[fato]**.
- [games.md](games.md) traz as recomendações da Unity: uma só skinned mesh, poucos materiais, até quatro influências. Roupa modular em várias malhas conflita com isso: combine as peças em runtime ou limite a modularidade a quem está perto **[inferência]**.
- Corte bones e influências junto com os vértices em cada LOD. Reduzir só polígonos deixa o custo de animação intacto **[opinião]**.

## 3. Evidência

| Afirmação | Situação |
|---|---|
| Uncanny valley existe | **Sustentado, com disputa.** Meta-análise de 72 estudos: efeito grande, g = 1,01; distorção facial teve o maior, g = 1,46 [17]. Não há consenso sobre a causa, e uma revisão de 2015 achou a evidência ambígua [18] |
| A causa é o descompasso entre partes | **Plausível.** A revisão de 2015 apoia *perceptual mismatch* como um dos caminhos [18] |
| Mais realismo agrada mais | **Não necessariamente.** Meta-análise em rede de 2025: em jogos, usuários costumam preferir avatares menos realistas [19] |
| Artefatos de linear blend skinning | **Sólido.** Decorre da matemática do método [5] |
| Regras de topologia, mãos incluídas | **Prática convergente.** Não achamos estudo controlado |

Consequência: mantenha o nível de realismo **igual** entre pele, olhos, cabelo e animação. Pele fotográfica com animação dura é pior que estilizado coerente **[inferência]**.

## 4. Aplicação prática

1. Escreva o orçamento com o pior caso: N personagens, plataforma, distância.
2. Leve **um** personagem até o fim antes de abrir o elenco.
3. Congele esqueleto, escala e convenção de nomes.
4. Monte uma cena de teste com poses extremas, luz do jogo e N cópias.
5. Automatize na importação: escala, contagem por LOD, bones, influências, materiais, vértices sem peso, pesos que não somam 1.

Para agentes: o passo 5 é verificável por script. Deformação e rosto exigem render das poses de teste e revisão humana **[inferência]**. A skill [`modelo-3d-para-jogo`](../skills/modelo-3d-para-jogo/SKILL.md) cobre a produção do GLB.

## 5. Fontes

1. Epic Games, [MetaHuman Licensing](https://www.metahuman.com/en-US/license) (R)
2. Creative Bloq, [How to create character models for games](https://www.creativebloq.com/how-create-character-models-games-18-top-tips-9113050) (B)
3. Creative Bloq, [Why perfectly built models can still look wrong in motion](https://www.creativebloq.com/3d/3d-art/why-perfectly-built-models-can-still-look-wrong-in-motion-and-how-to-fix-it) (B)
4. Novedge, [Weight Painting Best Practices](https://novedge.com/blogs/design-news/cinema-4d-tip-weight-painting-best-practices-for-clean-joint-deformations-in-cinema-4d) (B; revendedor de software)
5. Disney Research, [Real-time Skeletal Skinning with Optimized Centers of Rotation](https://la.disneyresearch.com/wp-content/uploads/Real-time-Skeletal-Skinning-with-Optimized-Centers-of-Rotation-Paper.pdf) (B)
6. Unity 6.4, [Creating models for animation](https://docs.unity3d.com/Manual/UsingHumanoidChars.html) (B)
7. Unity 6.6, [Importing a humanoid model](https://docs.unity3d.com/Manual/ConfiguringtheAvatar.html) (B)
8. Tripo, [Smart Low-Poly Hand Topology](https://www.tripo3d.ai/blog/explore/smart-mesh-topology-for-hands-fingers-low-poly) (B; fornecedor de ferramenta)
9. Polycount, [discussão sobre topologia de mão](https://polycount.com/discussion/comment/2381949) (B; fórum)
10. arXiv 2601.08234, [animação facial em tempo real por webcam](https://arxiv.org/html/2601.08234v1) (B)
11. Apple, [BlendShapeLocation](https://developer.apple.com/documentation/arkit/arfaceanchor/blendshapelocation.md) (B)
12. Epic Games, [Face AR Sample](https://dev.epicgames.com/documentation/unreal-engine/face-ar-sample-in-unreal-engine) (B)
13. EA Frostbite, [Hair Rendering and Simulation Part 2](https://ea.com/frostbite/amp/news/frostbite-hair-rendering-and-simulation-2) (B)
14. MachineGames e id Software, SIGGRAPH 2025, [Strand Hair in Indiana Jones](https://www.advances.realtimerendering.com/s2025/content/Strand%20Hair%20in%20IJGC%20-%20Final%20Slides%20%28Post-Conference%29.pdf) (B)
15. Seeles, [Hair cards and facial topology guide](https://www.seeles.ai/features/tools/dcc-hair-cards-facial-topology-guide) (B; fornecedor de ferramenta)
16. Epic Games, [Platform Support and LOD Specifications for MetaHumans](https://dev.epicgames.com/documentation/en-us/metahuman/platform-support-and-lod-specifications-for-metahumans) (R)
17. Diel, Weigelt, MacDorman (2022), [A Meta-analysis of the Uncanny Valley](https://orca.cardiff.ac.uk/id/eprint/148120/) (B)
18. Frontiers in Psychology (2015), [Review of empirical evidence on uncanny valley hypotheses](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4392592/) (B)
19. Frontiers in Psychology (2025), [Impact of virtual avatar appearance realism](https://www.frontiersin.org/articles/10.3389/fpsyg.2025.1624975/full) (B)
