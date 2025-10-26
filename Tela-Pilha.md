# Tela Pilha

## Função

A tela de Pilha é acessada pelo bottomNavigationBar e permite o Usuário tocar em quatro botões, com cada um possuindo uma função, sendo essa:

- Que adicione cartas a pilhas de descarte

- Que embaralhar as pilhas

- Que mostre/liste as cartas das pilhas

- Que compre cartas das pilhas

após isso será utilizado uma função da Api deck de cartas, sendo essas Adding to Piles, Shuffle Piles, Listing Cards in Piles e Drawing from Piles, Respectivamente

## Imagens para representar a Tela Pile 

<img width="358" height="742" alt="image" src="https://github.com/user-attachments/assets/fefb6ad9-fa45-44ec-a499-22d633ac03dc" />

<img width="343" height="733" alt="image" src="https://github.com/user-attachments/assets/88b07fd9-36c5-4430-a723-7a34c856077a" />

<img width="366" height="732" alt="image" src="https://github.com/user-attachments/assets/e0fa0092-c847-42f8-b0f5-f1ffaeecdb6d" />

<img width="347" height="721" alt="image" src="https://github.com/user-attachments/assets/86ce1cac-298d-4060-90cc-a9ed705beeb6" />

## Classes, Métodos e Atributos

- Usamos uma classe Deck, cujo os atributos são deckId, shuffled, sucess, remaing e cards, e o método fromJson que pega os atributos do json da Api, e uma classe Card, cujo os atributos são code e image e o metodo fromJson que tambem pega o valor dos atributos do json da Api

- Como Método usamos o GetAddPile, GetShufflePile, GetListingCards e GetBuyCardPile, que servem para pegar as funções da api, e fazer ela serem enviadas para os atributos das classes para que sejam utilizados na tela

## Principais widgets usados para montar a interface no Flutter

| Widget             | Função                                                        |
|--------------------|---------------------------------------------------------------|
| `MaterialApp`       | É a base da aplicação Flutter                                |
| `Scaffold`          | Estrutura geral da tela                                      |
| `AppBar`            | A barra no topo com o título do app                          |
| `Center`            | Centraliza os elementos na tela                              |
| `Column`            | Organiza os elementos verticalmente                          |
| `Row`               | Organiza os elementos horizontalmente                        |
| `ListView.builder`  | Cria a lista de forma dinâmica com base nos dados dos jogos  |
| `Card`              | cria um card para organização de cada item                   |
| `ListTile`          | Estrutura de cada item (imagem, textos, ação ao clicar)      |
| `CircleAvatar`      | Mostra a imagem do jogo em formato circular                  |
| `BottomNavigatorBar`    | Leva para a outras telas quando o usuário toca em um dos itens da barra abaixo|
| `Scrollbar`         | serve para que a tela não tenha problema de tamanho e possa navega-la  |
| `Container`         | Serve para guardar as informações e o Column em um container   |
| `ElevateButton`    | um botão que quando é clicado ativa as funções da Api|




