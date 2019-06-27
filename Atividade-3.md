## Requisitos

- Implementação de uma curva na cena: movimento ou objeto;
- Shader próprio incluindo o modelo de iluminação e tonalização phong.

## Requisitos Atendidos

### Iluminação Phong

Nesta fase, realizamos a implementação do modelo de tonalização e iluminação de Phong. Para tal criamos um Vertex Shader e um Fragment Shader, além de aplicarmos conceitos aprendidos em sala de aula, como a equação do modelo de iluminação Phong. O shader criado foi aplicado no maior Pokémon da cena (Groudon)<br>

O modelo de iluminação Phong utiliza todos os termos de iluminação: luz ambiente, reflexão difusa e reflexão especular. O shader implementado aplica o modelo de iluminação para cada pixel de cada face do objeto. No <b>Vertex Shader</b>, utilizamos a matriz de visualização da cena e a matriz da câmera para calcular as normais interpoladas e as posições de cada vértice para utilização do Fragment Shader. No <b>Fragment Shader</b> utilizamos as variáveis fornecidas pelo vertex shader, além de todos os termos do modelo de iluminação Phong (Ia, Ka, Ifonte, Kd, &theta;, Ks, &alpha;, ns) para calcular e aplicar na cor de cada pixel.

### Curva de Bézier

Nesta fase, adicionamos o movimento de um objeto, esfera, criado para representar o sol, através da curva de Bézier. Não apenas o objeto se movimenta, mas também a luz, assim também podemos observar no plano a movimentação da luz sobre os demais objetos (Pokemon) e as sombras geradas. Para conseguir visualizar a curva de Bézier e o movimento da esfera e da luz, basta diminuir o zoom quando a câmera da cena estiver selecionada.

## Extras

Nesta fase, realizamos a alteração das câmeras, retiramos a câmera ortográfica e adicionamos uma nova câmera perspectiva que acompanha a posição da Pokeball. A posição da câmera perspectiva principal também foi alterada.<br>

Foi adicionado animação à Pokeball, que agora abre e fecha, além de se movimentar para frente (tecla W), para trás (tecla S) e para os lados, direita (tecla D) e esquerda (tecla A).<br>

Também foram adicionados efeitos de luz e sombra, juntamente a um controle da posição e intensidade. Junto a luz também adicionamos um objeto que representará o sol.