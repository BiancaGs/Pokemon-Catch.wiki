## Requisitos

- Implementação de uma curva na cena: movimento ou objeto;
- Shader próprio incluindo o modelo de iluminação e tonalização phong.

## Requisitos Atendidos

### Iluminação Phong

Nesta fase, realizamos a implementação do modelo de tonalização e iluminação de Phong. Para tal criamos um Vertex Shader e um Fragment Shader, além de aplicarmos conceitos aprendidos em sala de aula, como a equação do modelo de iluminação Phong. O shader criado foi aplicado no maior Pokémon da cena (Groudon)<br>
O modelo de iluminação Phong utiliza todos os termos de iluminação: luz ambiente, reflexão difusa e reflexão especular. O shader implementado aplica o modelo de iluminação para cada pixel de cada face do objeto. No <b>Vertex Shader</b>, utilizamos a matriz de visualização da cena e a matriz da câmera para calcular as normais interpoladas e as posições de cada vértice para utilização do Fragment Shader. No <b>Fragment Shader</b> utilizamos as variáveis fornecidas pelo vertex shader, além de todos os termos do modelo de iluminação Phong (Ia, Ka, Ifonte, Kd, &theta;, Ks, &alpha;, ns) para calcular e aplicar na cor de cada pixel.

### Curva de Bézier

## Extras