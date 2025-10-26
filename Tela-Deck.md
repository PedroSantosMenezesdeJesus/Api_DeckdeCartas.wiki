# Tela Deck

## Função

A tela de Deck é acessada pelo bottomNavigationBar e permite o Usuário tocar em quatro botões, com cada um possuindo uma função, sendo essa:

- Que adicione um Deck de Cartas

- Que embaralhe o Deck

- Que compre cartas

- Que retorna cartas ao deck

após isso será utilizado uma função da Api deck de cartas, sendo essas A Brand New Deck, Reshuffle the Cards, Draw a Card e Returning cards to the deck, Respectivamente

## Imagens para representar a Tela Deck

<img width="333" height="693" alt="image" src="https://github.com/user-attachments/assets/11630acd-1d29-49cc-ab41-2c0697e16211" />

<img width="330" height="692" alt="image" src="https://github.com/user-attachments/assets/0807cd5b-0912-4c64-8299-b39b9cc24049" />

<img width="336" height="696" alt="image" src="https://github.com/user-attachments/assets/a4c7687d-ac79-41c7-9da5-89c52d2184bd" />

<img width="340" height="700" alt="image" src="https://github.com/user-attachments/assets/6649d3eb-2e59-4803-b39f-98ae9fd5e6b3" />

## Classes, Métodos e Atributos

- Usamos uma classe Deck, cujo os atributos são deckId, shuffled, sucess, remaing e cards, e o método fromJson que pega os atributos do json da Api, e uma classe Card, cujo os atributos são code e image e o metodo fromJson que tambem pega o valor dos atributos do json da Api

- Como Método usamos o GetDeck, GetShuffle, GetBuyCard e GetReturnCards, que servem para pegar as funções da api, e fazer ela serem enviadas para os atributos das classes para que sejam utilizados na tela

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


