# Programação de jogos 3D: arquitetura, física, performance e processo

Consulta das fontes: 2026-12-25. Vários trechos foram lidos em resumo ou em resultado de busca, não na íntegra (ver seção 6).

## 1. TL;DR

- Separe simulação de apresentação: física em timestep fixo, render interpolado.
- Componha entidades com componentes pequenos, mantenha as regras fora da engine quando der e meça antes de otimizar.
- Os problemas mais citados em estudos de postmortems antigos são de escopo e gestão, não de técnica. Protótipo cedo e corte de escopo valem mais que a arquitetura perfeita.

## 2. Problema que resolve

Um jogo é um sistema de tempo real: a 60 fps, input, IA, física, animação e render dividem cerca de 16,7 ms por frame (33,3 ms a 30 fps). Além disso, os requisitos mudam o tempo todo, porque "ser divertido" só se descobre jogando. A arquitetura precisa atender às duas pressões: **frame previsível** e **iteração barata**.

## 3. Abordagens e trade-offs

### 3.1 Game loop

```mermaid
flowchart LR
    I[Input] --> A[Acumula tempo do frame]
    A --> C{Acumulado >= dt fixo?}
    C -- sim --> S[Passo de simulação] --> C
    C -- não --> R[Interpola os 2 últimos estados e renderiza]
    R --> I
```

- **[fato]** Com dt variável, o resultado da simulação depende do framerate: molas explodem e objetos rápidos atravessam paredes. A solução é dt fixo + acumulador + interpolação. [1]
- **[fato]** *Spiral of death*: se simular um passo demora mais que o tempo que ele representa, o jogo se atrasa cada vez mais. Deixe folga ou limite os passos por frame. [1]
- Na Unity, `FixedUpdate` é o passo fixo (padrão de 0,02 s, 50 Hz [2]) e `Update` roda por frame. **[opinião]** Regra prática: leia input em `Update`, aplique física em `FixedUpdate` e mova a câmera em `LateUpdate`.

### 3.2 Arquitetura

| Abordagem | Use quando | Custo |
|---|---|---|
| **Componentes** (GameObject/MonoBehaviour) | Padrão para a maioria dos jogos | Comunicação entre componentes, indireção [3] |
| **Dados em assets** (ScriptableObject) | Itens, inimigos, armas, tuning por designers | Estado mutável em asset confunde; trate como somente leitura em runtime **[opinião]** |
| **Núcleo de regras em código puro** | Combate, economia, inventário, progressão | Camada de adaptação até a engine |
| **ECS / data-oriented** (DOTS) | Milhares de entidades semelhantes, gargalo medido de CPU | Mais complexidade, menos flexibilidade |

**Patterns que mais aparecem** (catálogo em *Game Programming Patterns* [4]):

| Pattern | Uso típico |
|---|---|
| State | Personagem, IA, fluxo de telas |
| Command | Input remapeável, replay, undo |
| Observer / Event Queue | UI, áudio e conquistas reagindo ao gameplay |
| Object Pool | Projéteis, partículas, inimigos |
| Type Object | Variações definidas por dados, não por subclasses |
| Spatial Partition | Consultas de proximidade |

- **[fato]** Componentes se comunicam por estado compartilhado, referência direta ou mensagem. Nystrom recomenda misturar as três. [3]
- **[fato]** Nystrom considera que Singleton costuma fazer mais mal do que bem: é estado global e acopla módulos. As alternativas são passar a dependência, usar Service Locator ou eliminar o "manager". [5]
- **[opinião]** Em jogo pequeno, um ou dois singletons de serviço (áudio, save) são toleráveis. O problema é regra de gameplay dentro deles.
- **[opinião]** Eventos servem para notificar, não para controlar o fluxo principal. Com evento em tudo, ninguém consegue seguir a execução.

### 3.3 Física 3D

| Prática | Motivo |
|---|---|
| Colliders primitivos ou mesh simplificada | **[fato]** Mesh Colliders costumam ser caros [2] |
| Configurar a Layer Collision Matrix | **[fato]** Reduz sobreposições e callbacks inúteis [2] |
| Não mover `transform` de corpo com física | **[fato]** Com interpolação ligada, a física controla o transform, e alterá-lo por fora quebra o movimento [6][7] |
| `MovePosition` para corpos kinematic; força ou velocidade para dinâmicos | **[fato]** `MovePosition` respeita a interpolação; para teleporte use `Rigidbody.position` [8]. A parte dos dinâmicos é **[opinião]** |
| Interpolação só no que a câmera segue | **[fato]** Recomendação da documentação [6] |
| Continuous collision só em objetos rápidos | **[fato]** Evita atravessar paredes, mas pesa na CPU [9] |
| Queries `NonAlloc` ou em lote (`RaycastCommand`) | **[fato]** Evita garbage. Hits além do tamanho do array são ignorados [10] |

- **[opinião]** Personagem jogável raramente deve ser um rigidbody dinâmico puro. Um controller kinematic dá controle previsível, porque *game feel* pede física "errada" de propósito: gravidade maior na queda, coyote time, input buffer.
- **[opinião]** Mantenha escala real (1 unidade = 1 metro) e evite razões extremas de massa entre corpos ligados.

### 3.4 Performance

Ordem de trabalho: **definir o orçamento → medir no hardware alvo → descobrir se o limite é CPU ou GPU → corrigir o maior item → medir de novo**.

**CPU e memória**
- **[fato]** Alocar em hot path é um dos principais riscos de performance na Unity, por causa do garbage collector. [11] Evite LINQ em código por frame, guarde referências em `Awake` [12] e use pooling (`UnityEngine.Pool` já vem pronto [13]).
- **[fato]** Muitos `Update` ativos custam chamadas entre código nativo e gerenciado. Um update manager central reduz isso. [14] **[opinião]** Só compensa com centenas ou milhares de objetos.
- **[fato]** Data locality pode render muito: ~50x em um benchmark do próprio autor. Ele mesmo recomenda aplicar só com cache miss comprovado em profiler. [15]

**GPU e render**
- **[fato]** Em URP e HDRP, a Unity recomenda habilitar o SRP Batcher e usar o GPU Resident Drawer no lugar da API de baixo nível. [16] O Resident Drawer rende mais em cenas grandes com muitas meshes repetidas; occlusion culling, em interiores e cenas densas. [17]
- **[opinião]** O básico que mais rende em 3D: LOD, poucos materiais e variantes de shader, texturas comprimidas, luz estática pré-calculada, e cuidado com sombras em tempo real e overdraw de transparências.

### 3.5 Práticas de projeto e equipe

- **[fato]** Versionar sempre os `.meta`, manter a serialização em texto e configurar o Smart Merge (`UnityYAMLMerge`) antes de tudo. Se a equipe não tolera perder trabalho, use também file locking. [18]
- Binários vão para Git LFS, ou para um VCS com lock (Perforce, Unity Version Control) quando há muitos artistas.
- **[opinião]** Divida cenas grandes em cenas aditivas e prefabs. Isso reduz conflitos e permite trabalho paralelo.
- **[opinião]** Separe o código em assemblies (`.asmdef`) por domínio: compila mais rápido e impõe a direção das dependências.
- **[opinião]** Build automatizado no hardware alvo desde o início, cheats/debug menu e tuning sem recompilar.
- **[opinião]** Fluxo comum: protótipo → *vertical slice* → produção → alpha → beta. Protótipo é descartável; não o promova a produção.

### 3.6 Estado da Unity (dez/2026)

- **[fato]** A Unity 6.7 LTS saiu em dezembro de 2026. É a última da série 6, com dois anos de suporte, e serve de ponte para a Unity 7, que muda a base para CoreCLR. [19]
- **[fato]** Na 6.7, CoreCLR ainda é experimental no player desktop. A novidade gráfica central é em URP (Surface Cache GI, SSR, GTAO). [20]
- **[opinião]** Projeto novo: 6.7 LTS + URP. Projeto em produção: não troque de versão major sem motivo concreto.

## 4. Evidência

| Afirmação | Status |
|---|---|
| Timestep fixo com interpolação | **Sólido.** Decorre da integração numérica e é adotado pelas engines |
| Gestão e escopo causam mais problema que técnica | **Sustentado, com ressalva.** Petrillo et al., 20 postmortems: escopo, feature creep e corte de features são os mais comuns [21]. Uma análise posterior cobriu 200 postmortems (1997-2019) e 927 problemas [22]. Postmortem é autorrelato, com viés de quem publica |
| "Jogo não dá para testar automaticamente" | **Contestado.** A Rare fez Sea of Thieves com testes automatizados de gameplay desde o início [23]. É um caso, não prova geral. Só 4% de 1.035 problemas em postmortems tratam de testes [24] |
| "ECS é sempre mais rápido" | **Moda, se dito assim.** O ganho depende de volume de entidades e padrão de acesso [15] |
| "`GetComponent` e `Camera.main` são lentíssimos" | **Desatualizado.** A Unity diz que deixaram de ser muito caros a partir da 2020.2 [25]. Guardar a referência continua recomendado [12] |
| Qual arquitetura de código gera jogos melhores | **Não achei estudo controlado.** É experiência de praticantes |

## 5. Aplicação prática

### 5.1 Checklist para um jogo 3D novo

1. Protótipo da mecânica central com cubos, sem arquitetura.
2. Definir plataforma alvo, fps e orçamento de frame.
3. Repositório com LFS, `.meta`, texto e Smart Merge.
4. Regras em código puro testável; MonoBehaviours finos como adaptadores.
5. Dados de balanceamento em ScriptableObjects.
6. Layers de colisão definidas antes de povoar o mapa.
7. Profiling no hardware alvo a cada marco, não só no final.
8. Lista de cortes pronta antes de precisar dela.

### 5.2 Testes

O "MonoBehaviour fino + regra pura" é o **humble object** descrito em [khorikov-unit-testing](../testing/khorikov-unit-testing.md): testes unitários nas regras, poucos testes de integração em cena e playtest humano para diversão e *feel*.

### 5.3 Conexão com harnesses de agentes

**[inferência]** Paralelos úteis:

| Jogo | Harness |
|---|---|
| Game loop com limite de passos por frame | Agent loop com limite de turnos |
| Orçamento de frame (ms) | Orçamento de contexto (tokens) |
| Command (input vira objeto, permite replay) | Tool call registrada, permite replay e auditoria |
| Simulação separada do render | Núcleo do agente separado da UI |

## 6. Fontes

Consultadas em 2026-12-25. **(R)** = página lida via resumo; **(B)** = só trecho em resultado de busca.

1. Glenn Fiedler, [Fix Your Timestep!](https://gafferongames.com/post/fix_your_timestep/) (R)
2. Unity, [Enhanced physics performance](https://unity.com/how-to/enhanced-physics-performance-smooth-gameplay) (B)
3. Robert Nystrom, [Component](https://gameprogrammingpatterns.com/component.html) (R)
4. Robert Nystrom, [Game Programming Patterns](https://gameprogrammingpatterns.com/contents.html) (R)
5. Robert Nystrom, [Singleton](https://gameprogrammingpatterns.com/singleton.html) (R)
6. Unity, [RigidbodyInterpolation](https://docs.unity3d.com/ScriptReference/RigidbodyInterpolation.html) (B)
7. Unity Issue Tracker, [UUM-12639](https://issuetracker.unity3d.com/issues/interpolation-breaks-when-temporarily-moving-an-interpolated-rigidbodys-transform) (B)
8. Unity, [Rigidbody.MovePosition](https://docs.unity3d.com/ScriptReference/Rigidbody.MovePosition.html) (B)
9. Unity, [Collision detection modes](https://docs.unity3d.com/ja/6000.0/Manual/physics-optimization-cpu-rigidbody-collision-modes.html) (B)
10. Unity 6.7, [Raycasts and queries](https://docs.unity.com/en-us/engine/6000.7/manual/physics-section/physics-overview/physics-optimization/memory/raycasts-queries) (R)
11. Unity 7.0, [Programming best practices](https://docs.unity.com/en-us/engine/7000.0/manual/scripting/get-started/programming-best-practices) (B)
12. Unity 6.7, [Programming best practices](https://docs.unity.com/en-us/engine/6000.7/manual/scripting/get-started/programming-best-practices) (B)
13. Unity, [Performance best practices](https://unity.com/how-to/best-practices-performance-optimization-unity) (B)
14. Unity, [Advanced programming and code architecture](https://unity.com/how-to/advanced-programming-and-code-architecture) (B)
15. Robert Nystrom, [Data Locality](https://gameprogrammingpatterns.com/data-locality.html) (R)
16. Unity, [Choose a method for optimizing draw calls](https://docs.unity3d.com/ja/current/Manual/optimizing-draw-calls-choose-method.html) (B)
17. Android Developers, [Optimize GPU rendering (Unity)](https://developer.android.com/develop/xr/unity/performance/gpu-rendering) (B)
18. Unity, [Scenes and Prefabs with version control](https://unity.com/blog/author-scenes-and-prefabs-with-verson-control) (B)
19. GamesBeat, [Unity 6.7 LTS](https://gamesbeat.com/unity-6-7-lts-update-completes-unity-6-and-bridges-to-unity-7/) (B)
20. Unity Discussions, [Unity 6.7 LTS is now available](https://discussions.unity.com/t/unity-6-7-lts-is-now-available/1743329) (R)
21. Petrillo et al., citado em [Dataset of Video Game Development Problems](https://arxiv.org/pdf/2001.00491) (B)
22. Politowski et al., [Game Industry Problems](https://arxiv.org/abs/2009.02440) (B)
23. Robert Masella (Rare), [GDC 2019](https://gdcvault.com/play/1026366/Automated-Testing-of-Gameplay-Features) (B)
24. Politowski et al., [A Survey of Video Game Testing](https://arxiv.org/pdf/2103.06431) (B)
25. Unity, [Advanced programming (nota sobre 2020.2)](https://unity.com/en/how-to/advanced-programming-and-code-architecture) (B)

**Lacunas:** multiplayer/netcode, animação, IA de NPC e áudio ficaram fora. Práticas marcadas como [opinião] não têm fonte verificada aqui.
