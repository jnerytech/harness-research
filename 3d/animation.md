# Animação 3D: do rig ao clipe

**TL;DR:** animar fica fácil quando malha, rig e hierarquia foram feitos para isso, e quando o movimento passa por blocking antes da interpolação. No vídeo, a animação serve à câmera; no jogo, serve à resposta do controle. O mesmo rig pode atender aos dois, mas o clipe raramente.

Fontes consultadas em 2026-12-25. Estrutura em [project-structure.md](project-structure.md); destinos em [games.md](games.md) e [video.md](video.md).

## 1. Problema que resolve

Dois retrabalhos dominam: descobrir que a malha não dobra depois de texturizada e ajustar curva de um movimento cuja pose ainda ia mudar. Os dois se evitam com ordem de trabalho.

## 2. Preparar para animar

### Precisa mesmo de armature?

| Caso | Técnica **[opinião]** |
|---|---|
| Porta, roda, robô, máquina | Peças separadas, pivot no eixo real, parent |
| Personagem, criatura, tecido simples | Armature com skin |
| Rosto, correção de dobra | Shape keys, sozinhas ou com bones |
| Repetição e variação em massa | Geometry Nodes; no jogo, precisa de bake ou equivalente na engine |

### Malha

- Edge loops acompanham a dobra e se concentram nas juntas. Uma [referência prática](https://michael-vl.github.io/learning-wiki/blender/topology/) sugere ao menos três em cotovelo e joelho; é wiki pessoal, trate como ponto de partida **[opinião]**.
- A documentação da [CryEngine](https://cryengine.com/docs/static/engines/cryengine-3/categories/1114113/pages/1310850) recomenda modelar com as juntas levemente dobradas e com polígonos suficientes nelas **[fato]**.
- Teste poses extremas com um rig simples antes de UV e textura.

### Rig

Três papéis, que convém manter separados **[opinião]**:

| Camada | Função | Vai para a engine? |
|---|---|---|
| Controle | O que o animador toca | Não |
| Mecanismo | IK, constraints, drivers | Não |
| Deformação | Move a malha | Sim |

- Todo bone tem nome com sentido; nunca `Bone.023`. Lados em `.L` e `.R` ([Blender Studio](https://studio.blender.org/tools/naming-conventions/datablock-names)) **[fato]**.
- A Unity converte IK em FK na importação, e nodes de IK esquecidos no modelo [ainda custam cálculo](https://docs.unity.com/en-us/engine/6000.7/manual/assets-and-media/asset-types/models/creating-dccassets/modeling-optimized-characters) **[fato]**.
- Constraints, trocas de parent e IK/FK do shot ficam prontas antes de animar. Mudar depois pode obrigar a recomeçar ([Sprite Fright](https://studio.blender.org/blog/sprite-fright-animation-tips-learned-hard-way)) **[fato]**.

## 3. Animar

```mermaid
flowchart LR
  A[Referência filmada] --> B[Blocking: poses-chave, stepped]
  B --> C{Pose e ritmo aprovados?}
  C -- não --> B
  C -- sim --> D[Blocking plus: breakdowns, arcos]
  D --> E[Spline]
  E --> F[Polish: dedos, rosto, secundários]
```

- **Blocking:** só o corpo, com interpolação constante. Rosto, dedos, cabelo e roupa ficam para o fim.
- **Feedback cedo:** o animador de Sprite Fright mostra o trabalho por volta de um quarto do prazo, ainda cru.
- **Não pule para spline:** fundir as etapas dificulta mudar pose e tempo depois ([Vershinin](https://gamedeveloper.com/art/more-than-movements-solving-animation-problems)).
- **Controvérsia:** há quem critique o stepped, porque o movimento [amolece ao virar spline](https://blog.syncsketch.com/?p=75663). A saída é adicionar breakdowns antes de converter.

### Jogo e vídeo pedem coisas diferentes

| | Jogo | Vídeo |
|---|---|---|
| Câmera | Do jogador, qualquer ângulo | Fixa; dá para trapacear fora do quadro |
| Unidade | Clipe reutilizável | Shot |
| Antecipação | Curta no jogador, longa no inimigo para dar leitura | A que a cena pedir |
| Follow-through | Precisa poder ser interrompido | Livre |
| Fim do clipe | Encaixa em loop ou transição | Corte |
| Teste | Na engine, com controle na mão | Playblast na montagem |

As linhas de antecipação, câmera e follow-through vêm de [Jonathan Cooper, *Game Anim*](https://www.gamedeveloper.com/production/the-12-principles-of-animation-in-video-games) **[fato]**; as demais são **[inferência]**. Cooper sugere marcar o frame em que o jogador retoma o controle, para o fim do movimento só tocar se não houver novo comando.

## 4. Organizar clipes no Blender

- **Uma action por movimento** (`idle`, `walk`, `jump`). O [manual](https://docs.blender.org/manual/it/5.0/animation/actions.html) descreve esse uso para bibliotecas: cada action pode ser linkada ou exportada como animação distinta **[fato]**.
- **Slots** permitem que uma action anime vários data-blocks, como objeto e material. Servem para o que sempre toca junto **[fato]**.
- **Layers** existem no modelo de dados, mas o manual da 5.0 diz que ainda não aparecem na interface; o NLA segue como opção para combinar clipes **[fato]**. Não confirmamos se isso mudou na 5.3.
- **Nome:** `ANI-<asset>-<movimento>-v001`, no padrão do Blender Studio.

### Reuso entre personagens na Unreal

| Situação | Caminho ([doc](https://dev.epicgames.com/documentation/unreal-engine/skeletons-in-unreal-engine)) **[fato]** |
|---|---|
| Mesmos nomes e hierarquia | Compartilhar o Skeleton |
| Mesma estrutura, proporção diferente | Animation Retargeting |
| Estrutura muito diferente | IK Rig Retargeting |

Bone extra na ponta não atrapalha. Renomear ou reordenar quebra o compartilhamento; inserir no meio pode deslocar transforms. Trate o esqueleto como API pública: acrescentar é compatível, renomear é breaking change **[inferência]**.

### Root motion ou in-place

| | In-place | Root motion |
|---|---|---|
| Quem move o personagem | O código, pela cápsula de colisão | A própria animação |
| Bom para **[opinião]** | Andar, correr, pular | Golpe pesado, escalada, finalização |
| Risco | Pé deslizando | Menos controle do jogador |

Sem root motion, uma animação que se desloca [sai da cápsula e perde a colisão](https://docs.unrealengine.com/4.27/AnimatingObjects/SkeletalMeshAnimation/RootMotion); com ele, o root bone precisa partir da origem, sem rotação **[fato]**. Decida por clipe e crie o root bone desde o início.

## 5. Evidência

- **Consenso entre fontes independentes:** blocking antes de spline, referência filmada, secundários por último.
- **Documentação oficial:** regras de esqueleto, root motion, actions.
- **Opinião de especialista:** as diferenças entre jogo e filme em Cooper. É fonte forte, mas não experimento.
- **Não encontrado:** medição de tempo entre fluxos de animação.

## 6. Aplicação prática

Primeiro exercício que cobre os dois destinos **[opinião]**:

1. Personagem de blocos, com root bone e cerca de 20 bones de deformação.
2. Anime `idle` e `walk` em loop, in-place. Leve à engine e controle com o teclado.
3. No mesmo rig, anime um shot de 5 segundos com câmera fixa e renderize em sequência.
4. Anote o que precisou mudar entre um e outro. Isso vira contrato do projeto.

O registro cabe em `experiments/`.

## 7. Fontes

Todas consultadas em 2026-12-25.

- [Rik Schutte: Sprite Fright, animation tips](https://studio.blender.org/blog/sprite-fright-animation-tips-learned-hard-way)
- [Mikhail Vershinin: More Than Movements](https://gamedeveloper.com/art/more-than-movements-solving-animation-problems)
- [Jonathan Cooper: The 12 principles of animation in video games](https://www.gamedeveloper.com/production/the-12-principles-of-animation-in-video-games)
- [Epic: Skeletons](https://dev.epicgames.com/documentation/unreal-engine/skeletons-in-unreal-engine)
- [Epic: Root Motion, 4.27](https://docs.unrealengine.com/4.27/AnimatingObjects/SkeletalMeshAnimation/RootMotion) (trechos de busca)
- [Unity: personagens otimizados](https://docs.unity.com/en-us/engine/6000.7/manual/assets-and-media/asset-types/models/creating-dccassets/modeling-optimized-characters)
- [Manual do Blender 5.0: actions](https://docs.blender.org/manual/it/5.0/animation/actions.html) (trechos de busca)
- [Blender Studio: datablock names](https://studio.blender.org/tools/naming-conventions/datablock-names)
- [SyncSketch: crítica ao stepped](https://blog.syncsketch.com/?p=75663) (trechos de busca)
- [CryEngine: modeling (animated)](https://cryengine.com/docs/static/engines/cryengine-3/categories/1114113/pages/1310850) (trechos de busca)
