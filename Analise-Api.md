# Analise da Api

## Método e Atributos que serão utilizados

- A Brand New Deck:

  - Crie um deck novo de cartas
  - Atributos: success sendo um Bool, deck_id sendo uma String, shuffled sendo um Bool e remaining sendo um Int

<img width="1468" height="681" alt="image" src="https://github.com/user-attachments/assets/53baef63-0a44-43f5-aa2c-0f68500f1aa6" />


- Draw a Card:

  - compra cartas do deck, dependo da quantidade que foi aplicada e para funcionar é necessário estar atrelado a um deck_id
  - Atributos: success sendo um Bool, deck_id sendo uma String, remaining sendo um Int e card, que é uma lista com os atributos, code sendo uma String, image sendo uma String, value sendo uma String, suit sendo uma String  e images, que é uma lista com os atributos png e svg ambos são Strings

<img width="1474" height="403" alt="image" src="https://github.com/user-attachments/assets/e11986ef-d38b-44c4-98ab-7ce01f468e4d" />

<img width="871" height="868" alt="image" src="https://github.com/user-attachments/assets/959b4ddc-4a7a-43a6-8925-3ff69f9725ce" />

- Reshuffle the Cards:

  - embaralha todo deck, caso queira embaralhar somente as cartas sobrando é só aplicar remaining igual a verdadeiro, para funcionar deve se atribuir o deck_id
  - Atributos: success sendo um Bool, deck_id sendo uma String, shuffled sendo um Bool e remaining sendo um Int

<img width="1475" height="662" alt="image" src="https://github.com/user-attachments/assets/6e865d77-7300-4b28-95f0-417f79ae4ee3" />

- Returning cards to the deck:

  - é usado para retornar para o deck sendo elas usadas ou nas pilhas para serem reutilizadas
  - Atributos: success sendo um Bool, deck_id sendo uma String, shuffled sendo um Bool, remaining sendo um Int e piles que possuem o atributo discard que possue o atributo remaining que é um Int

<img width="1511" height="766" alt="image" src="https://github.com/user-attachments/assets/733e86cb-8c54-4cd4-9eca-ead6c4b708d2" />

- Adding to Piles:

  - pilhas tem muitas funções, pilhas são criadas instantemente apenas adicione uma carta comprada para a pilha, uma carta que está em uma pilha pode ser movida a outras pilhas 
  - Atributos: success sendo um Bool, deck_id sendo uma String, remaining sendo um Int e piles que possuem o atributo discard que possui o atributo remaining que é um Int

<img width="1455" height="792" alt="image" src="https://github.com/user-attachments/assets/04688ab5-9db3-4e18-a227-0a0adaa51231" />

- Shuffle Piles:

  - embaralhe as pilhas
  - Atributos: success sendo um Bool, deck_id sendo uma String, remaining  sendo um Int e piles que possuem o atributo discard que possui o atributo remaining que é um Int

<img width="1452" height="685" alt="image" src="https://github.com/user-attachments/assets/3881da45-1489-459c-a3e3-74c22affa18a" />

- Listing Cards in Piles:

  - Lista todas as cartas em uma pilha
  - Atributos: success sendo um Bool, deck_id sendo uma String, remaining sendo um Int e piles que possuem o atributo player que possui o atributos remaining que é Int e o cards, esse que possui os atributos de image, value, suit e code todos sendo String

<img width="1112" height="854" alt="image" src="https://github.com/user-attachments/assets/e743861c-8241-41dc-8894-e44b1a2a5f50" />

- Drawing from Piles:

  - compre cartas da pilha de descarte, a quantidade de cartas pode ser especifica ou não assim como a pilha escolhida
  - Atributos: success sendo um Bool, deck_id sendo uma String, remaining  sendo um Int e piles que possuem o atributo player que possui o atributos remaining que é um Int e o cards, esse que possui os atributos de image, value, suit e code todos sendo String

<img width="1176" height="812" alt="image" src="https://github.com/user-attachments/assets/f71ccd5d-e503-44b9-9bf1-36948446a9d7" />
