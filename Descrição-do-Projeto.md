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

***
***

# Inicio.Dart

Esse código define a classe Inicio, que serve como um modelo para os botões que aparecem na tela inicial do app.

Aqui estão os atributos da classe Inicio:

* _titulo:_ (opcional) Caminho para a imagem do título, que aparece apenas no primeiro botão.

* _imgBotao:_ (opcional) Caminho para uma imagem que aparece ao lado do botão.

* _posicaoImgBotao:_ (opcional) Posição horizontal da imagem ao lado do botão, permitindo ajustar o alinhamento.

* _textoBotao:_ Texto que aparece no botão (como "Biografia", "Trabalhos" ou "Nintendo").

* _caminho:_ Widget para onde o botão leva o usuário ao ser pressionado, ou seja, a tela de destino.

* _corBotao:_ Cor de fundo do botão.

![image](https://github.com/user-attachments/assets/6cf7b3ad-51ac-43d3-8451-6034db943860)

***
***

# BiografiaPag.Dart e NintendoPag.Dart

As telas Biografia e Nintendo possuem as mesmas propriedades no aplicativo, mostrando todo conteúdo sobre a vida de Shigeru Miyamoto e sua trajetória pela Nintendo, com imagens e descrições.

## _Lista conteudo_
### É uma lista de atributos, onde cada atributo representa uma parte na tela da biografia. Nela contêm:

* _titulo:_ título principal da seção.

* _imagem:_ caminho para uma imagem principal.

* _descricao:_ descrição ou texto da seção.

* _corFundo:_ imagem de fundo da seção.

* _arredondamento:_ grau de arredondamento para os cantos da imagem principal.

* _imagem2 (opcional):_ uma segunda imagem para exibição extra, usada em algumas seções.

![image](https://github.com/user-attachments/assets/d3f871b8-81e5-4c58-84d7-6becd9e85e5e)

***

## Classe Biografia e Nintendo

É um widget sem estado (StatelessWidget) que constrói a tela da biografia.

* _AppBar:_ Barra de navegação com botão de voltar (uma seta no canto superior esquerdo) e uma cor personalizada.

* _Body (SingleChildScrollView, Center, Column):_ Área principal da tela com rolagem vertical. O center e column, centraliza e organiza os widgets respectivamente assim facilitando a visualização.

![image](https://github.com/user-attachments/assets/66b4db9b-b8cb-4e06-8760-ec97ce37af27)

## Estrutura do Conteúdo

titulo principal da biografia ou da Nintendo no topo.

* _Container de Fundo:_ Para cada seção de conteúdo, cria-se um container que:

  * _Imagem Principal:_ Mostra a imagem da seção com o arredondamento especificado.

  * _Caixa de Texto:_ Contém o subtítulo e a descrição, ambos centralizados e estilizados.

  * _Imagem Extra (opcional):_ Se houver uma segunda imagem (imagem2), ela será exibida abaixo da descrição com uma altura ajustada.

![image](https://github.com/user-attachments/assets/0e742194-bba8-4ff3-ac38-f579cd86b799)
![image](https://github.com/user-attachments/assets/208dbdcd-b30e-4aae-8b87-9b7f2fa95855)
![image](https://github.com/user-attachments/assets/206bbc8f-bc47-4444-9277-bb006167753a)
![image](https://github.com/user-attachments/assets/8ccd4651-4d12-4713-b8a8-eb448ca9622b)

***

# Conteudo.Dart

Esse código define a classe Conteudo, que serve como um modelo para cada parte da biografia e da página Nintendo de Shigeru Miyamoto no app.

Atributos da Classe Conteudo:

* _titulo (opcional):_ Título principal da seção.

* _imagem:_ Caminho para a imagem principal da seção.

* _imagem2(opcional):_  Caminho para uma segunda imagem adicional.

* _descricao:_ Descrição ou texto da seção.

* _corFundo (opcional):_  Cor ou imagem de fundo da seção.

* _arredondamento:_ Grau de arredondamento dos cantos da imagem principal.

* _subtitulo (opcional):_ Subtítulo para a seção.

![image](https://github.com/user-attachments/assets/982ebbd3-5583-4f61-99cf-32c1f40ba2af)
