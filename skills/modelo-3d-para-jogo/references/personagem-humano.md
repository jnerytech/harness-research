# Personagem humano: proporção, mãos, rosto, cabelo

Leia antes do blockout de qualquer humano ou humanoide. Vale junto com o `SKILL.md`. A parte de export foi testada no Blender 5.3; o resto é prática de ofício, para ajustar ao estilo pedido.

## Antes de modelar

- Defina quais partes a câmera verá de perto. Terceira pessoa gasta em silhueta e costas; primeira pessoa, em mãos; diálogo, em rosto.
- Mantenha o mesmo nível de realismo em pele, olhos, cabelo e roupa. Uma parte mais realista que as outras causa estranheza.
- Se o usuário tiver uma base mesh com licença, parta dela: humano realista feito só por código raramente convence.

## Proporção

- Adulto realista: cerca de 7,5 cabeças de altura. No estilizado, escolha o número e escreva na ficha.
- Olhos na metade da altura da cabeça. Orelha entre a sobrancelha e a base do nariz.
- Mão aberta: do queixo ao meio da testa. Pé: perto do comprimento do antebraço.
- Erros comuns: mãos e pés pequenos, olhos altos ou grandes demais, pescoço cilíndrico, ombro sem clavícula.
- Quebre a simetria só depois dos pesos.

## Malha do corpo

- Pelo menos 3 laços por articulação que dobra, com mais densidade no lado externo.
- Triângulos só onde não deforma.
- Apague a pele coberta por roupa, deixando uma faixa sob a borda do tecido.

## Mãos

- Os nós formam um arco, não uma reta. Os dedos têm comprimentos diferentes.
- O polegar nasce na lateral da palma, girado em relação aos outros dedos.
- De 2 a 3 laços por nó. Cuide do encontro dos dedos com a palma e da membrana entre eles.
- Modele com os dedos levemente flexionados e afastados.
- Rig: 3 ossos por dedo, metacarpo no polegar. Para personagem distante, agrupe os dedos.

## Rosto

- Laços concêntricos em olhos e boca, e um do nariz ao canto da boca.
- Pálpebra com espessura. Olho é esfera própria, com pivot no centro. Dentes, língua e interior da boca são peças separadas.
- Olho: córnea com rugosidade baixa e sombra da pálpebra. Rende mais que textura de pele.
- Pele: varie a rugosidade por região, com testa e nariz mais lisos. Sem luz pintada.
- Com expressão, use nomes do ARKit nos shape keys (`eyeBlinkLeft`, `jawOpen`, `mouthSmileLeft`), só os necessários. Eles facilitam a captura facial.
- Ossos para mandíbula e olhos; shape keys para lábios, bochechas e correções.

## Cabelo

- **Malha sólida:** estilizado ou distante. É o padrão quando o modelo é feito por código.
- **Cards:** realista. Não use fios de partículas: não vão para o GLB como cabelo.
- Camadas dos cards: base que cobre o couro cabeludo, volume, mechas de quebra, fios soltos. Cada uma com menos cards que a anterior.
- Não empilhe cards quase no mesmo plano: eles piscam e custam caro.
- Couro cabeludo pintado na cor do cabelo e fios curtos na linha da testa. Linha dura parece peruca.
- Todos os cards com o UV na mesma direção. Raiz e camadas internas mais escuras.
- Cards compartilham UV de propósito: deixe-os fora do teste de sobreposição e do bake do corpo, em material próprio de dois lados.

## Rig e deformação

- Ossos de torção no antebraço e, se couber, em braço e coxa. Sem eles, a malha torce como papel de bala.
- Um esqueleto só para todos os personagens do mesmo jogo.
- Até 4 influências por vértice.

Teste estas poses com rig provisório **antes do UV**, e olhe os renders:

| Parte | Poses |
|---|---|
| Corpo | Braços para cima, agachado, cotovelo a 140°, punho a 90°, tronco torcido |
| Mãos | Punho fechado, pinça, espalmada, segurando o item do jogo |
| Rosto, se tiver expressão | Olho fechado, "A", "O", "M", sorriso com boca aberta |

Se não houver rig no pedido, faça o teste mesmo assim quando o personagem for ser animado depois, e entregue sem o rig.

## Export para GLB no Blender

- Os nomes dos shape keys são preservados. Confira em `meshes[].extras.targetNames`.
- Alfa ligado direto no Principled exporta como `BLEND`, que dá erro de ordenação no cabelo. Para recorte, passe o alfa por um nó Math `Greater Than` 0,5: exporta como `MASK`.
- Com mais de 4 influências, o exportador fica com as 4 maiores e só avisa no log. Limite antes e repita as poses, para ver o que a engine verá.

## Na entrega

Inclua a folha de poses de teste e um close de rosto e mãos. Aponte a parte mais fraca: em humano, costuma ser rosto ou mãos.
