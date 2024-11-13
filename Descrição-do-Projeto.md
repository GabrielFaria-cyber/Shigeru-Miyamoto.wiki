# Main.Dart

## _Lista inicio_
### É uma lista de atributos, onde cada atributo está associado a um botão na tela inicial. Cada botão tem:

* _titulo:_ o caminho para uma imagem do título (usado apenas no primeiro item).

* _textoBotao:_ o texto que aparece no botão.

* _caminho:_ a tela para onde o botão leva.

* _corBotao:_ a cor do botão.

* _imgBotao:_ a imagem exibida ao lado do botão (opcional).

* _posicaoImgBotao:_ a posição horizontal da imagem do botão.

![image](https://github.com/user-attachments/assets/3cea0108-904c-44ad-b8a3-3088304f7ec4)

***

## _Função main:_ 
É o ponto de entrada do app, chamando MyApp, o widget principal.

## _Classe MyApp:_ 
Define o app e configura a página inicial (MyHomePage).

![image](https://github.com/user-attachments/assets/76132c14-8f95-41fa-ad65-42dc7542004e)

***

## _Classe MyHomePage_

* _Scaffold:_ é responsável por criar um layout básico para a interface de usuário do aplicativo, nesse caso com uma cor de fundo escura.

* _SingleChildScrollView:_  é um widget que permite criar uma área de rolagem na tela, assim sendo possível mostrar todo o conteúdo.

* _Título (em forma de imagem):_ Mostra uma imagem do título no topo, ajustando a largura ao tamanho da tela.

![image](https://github.com/user-attachments/assets/da354988-8647-4df9-9b72-64860b8d4f1b)

* _Botões:_ Exibe cada botão da lista inicio em uma coluna. Para cada botão:

  * _ElevatedButton:_ Define o botão com as cores e estilos especificados. Ao ser pressionado, o botão leva o usuário para a tela correspondente usando Navigator.push.

  * _Imagem do Botão (opcional):_ Se o item tiver uma imagem (imgBotao), ela será posicionada ao lado do botão, com posição ajustável (posicaoImgBotao).

![image](https://github.com/user-attachments/assets/0618d2da-7d0a-4636-a7a1-af3908f0fba5)

![image](https://github.com/user-attachments/assets/26370862-c488-451f-b548-9357c45c161a)
