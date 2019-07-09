## Requisitos
- Dois objetos carregados de arquivos;
- Cinco objetos no total;
- Dois movimentos distintos;
- Uma curva de bézier;
- Textura em algum modelo obj;
- Textura em algum objeto simples;
- Shader próprio com cálculo de iluminação phong (em shader próprio);
- Duas posições distintas de câmeras;
- Alguma iteração do usuário (teclado ou mouse);
- Um objeto articulado (uso movimento relativo);

## Requisitos Extras:
- Detecção de colisão;
- Mais objetos, texturas, shaders, cameras, etc ...

## Requisitos Atendidos
Todos os requisitos desta fase foram atendidos, muitos deles já haviam sido atendidos nas fases anteriores. Nesta fase, focamos em deixar o projeto prático com aspecto de jogo.

Ao iniciar o jogo é apresentado uma tela contendo o nome do jogo e um botão para iniciar, também é possível notar um ícone em que é podemos silenciar a música de abertura. Ao clicar em "Jogar!" o usuário é encaminhado para página de tutorial, nesta página é possível saber quais são as teclas utilizadas para movimentar a pokeball e mudar a opção de câmera selecionada, também há nesta página um botão em que é possível silenciar a música do tutorial e um botão "Vamos Começar!" que faz com que o usuário seja encaminhado para o jogo. 

O nome dado ao jogo é: Pokémon Catch, neste jogo o usuário deve capturar, utilizando a pokeball, todos os pokémon distribuídos pelo plano em um determinado tempo. De acordo com o tempo em que o usuário leva para capturar todos os pokémon será gerado uma pontuação e uma classificação por estrelas. Caso o usuário não consigo capturar todos os pókemon no tempo limite, então perderá o jogo. 

O jogo, Pokémon Catch, apresenta cinco pokémon, uma pokeball, um plano e uma esfera que representa o sol. A pokeball é animada, abre e fecha, além de se movimentar para frente, trás, esquerda e direita. A esfera que representa o sol e a luz realizam um movimento através da curva de bézier, é possível notar no plano a iluminação e os efeitos de sombra gerados. O modelo de tonalização e iluminação adotado foi o Phong com shader próprio, como descrito na fase anterior.

## Extras

Os requisitos extras também foram atendidos. Utilizamos a detecção de colisão para que fosse possível atribuir os objetos em posições aleatórias no plano e não colidissem, além disso, a detecção também foi utilizada para captura das pokémon pela pokeball. Para realizar a detecção de colisão utilizamos <b>Bounding Box</b>, assim se tornou simples verificar se os objetos colidiam.

Também houve a adição de mais objetos, texturas e shaders. Também houve a adição de músicas e efeitos sonoros. É possível notar que há uma musica específica para cada página/momento do jogo, assim como há efeitos sonoros para a seleção de um botão e a captura de um pokémon. Além disso, também adicionamos uma <b>Skybox</b> para que fosse possível deixar o jogo mais realista.

## Continuações Futuras

Adicionar mais pókemon, assim conforme a pokeball captura os pokémon presente no plano, mais pokémon são adicionados. Outra ideia para continuações futuras seria adicionar mecanismos que aumentem o tempo disponível para o usuário poder realizar a captura, por exemplo um objeto especial, ou dificultem que o usuário capture todos os pokémon. Além disso, poderíamos adicionar objetos, pokémon, com diferentes pontuações(valores).

