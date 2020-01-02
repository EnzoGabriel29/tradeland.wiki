# Bem-vindo à wiki de Tradeland!

## Interface

Ao abrir o jogo, o menu principal irá aparecer.

![](https://i.imgur.com/mMcUmF8.png)

Ao clicar em Iniciar, você poderá inserir o nome do personagem e a sua 
classe, onde pode assumir o valor de mago, curandeiro ou gladiador (ver [Classes](#Classes)). Por 
fim, você também pode definir a dificuldade do jogo. Note que, após 
a dificuldade ser definida, não poderá ser mais alterada no decorrer 
do jogo.

![](https://i.imgur.com/WBCdHxx.png)

Definidas as configurações, o painel principal do jogo irá aparecer:

<img src="https://i.imgur.com/UcxqHCH.png" alt="drawing" width="750"/><br>

Nele, você verá algumas informações, como:

- os atributos do seu personagem, que incluem vida, experiência e o nível

<img src="https://i.imgur.com/jqmxam0.png" alt="drawing" width="750"/><br>

- a mochila do personagem, que contém os itens que o personagem 
está carregando atualmente. Ao passar o mouse sobre um item da 
mochila, aparecerão algumas informações sobre o mesmo.

<img src="https://i.imgur.com/rqC3f6S.png" alt="drawing" width="750"/><br>

- o estado de alguns itens do personagem, como a sua armadura e o 
tempo restante das poções consumidas. Além disso, estão 
disponíveis algumas informações de batalhas, como o nome e o nível
de vida do inimigo e o ataque que está sendo utilizado pelo personagem nessa batalha

<img src="https://i.imgur.com/99tocZL.png" alt="drawing" width="750"/><br>

- o registro de ações do jogo

<img src="https://i.imgur.com/eVXjSeg.png" alt="drawing" width="750"/><br>

**Exemplo de um jogo em andamento:**

<img src="https://i.imgur.com/zJZPqdz.png" alt="drawing" width="750"/><br>

Por fim, existem botões de ação que servem para guiar o personagem 
durante o jogo.

<table width="800">
  <tr>
    <td align="center"><b>Botão</b></td>
    <td align="center"><b>Descrição</b></td>
  </tr>
  <tr>
    <td align="center"><b>Visitar comerciante</b></td>
    <td>Faz o personagem visitar o comerciante (ver <a href="#Comerciante">Comerciante</a>).</td>
  </tr>
  <tr>
    <td align="center"><b>Visitar alquimista</b></td>
    <td>Faz o personagem visitar o alquimista (ver <a href="#Alquimista">Alquimista</a>).</td>
  </tr>
  <tr>
    <td align="center"><b>Dar um passeio/Voltar para casa</b></td>
    <td>Faz o personagem dar um passeio (ver <a href="#Passeio">Passeio</a>).</td>
  </tr>
  <tr>
    <td align="center"><b>Utilizar item</b></td>
    <td>Faz o personagem utilizar um item da mochila, selecionando na tabela.</td>
  </tr>
  <tr>
    <td align="center"><b>Limpar registro</b></td>
    <td>Limpa o registro do jogo, indicado pela área branca.</td>
  </tr>
</table>

## Personagem

A dinâmica do jogo se desenvolve em torno do personagem. Existe apenas 
um personagem principal, controlado pelo jogador.

### Atributos

O jogador possui alguns atributos, que são modificados durante o jogo.

O principal atributo é a vida do personagem, visto que o jogo acaba 
quando a mesma chega a zero. Apesar de a única maneira da vida ser 
diminuída ser em batalhas contra inimigos, existem mais de uma 
maneira de recuperá-la, como por poções (ver [Poção](#Poção)) ou
caso o personagem seja um Curandeiro.

Outro atributo importante é a fome, que também encerra o jogo quando seu 
valor chega a zero. A cada um minuto, a fome do personagem aumenta 
em 5 pontos, num máximo de 100. É possível diminuir a fome por meio de 
comidas compradas na loja ou via batalhas (ver [Comida](#Comida)).

O atributo de experiência, de acordo com seu valor, pode desbloquear 
conquistas, como mais ataques e mais pontos de vida, isto é, o personagem 
aumenta seu valor máximo de vida e, consequentemente, a sua resistência. 
A cada 100 pontos de experiência, o personagem aumenta seu nível. A 
principal forma de ganhar experiência é por meio de batalhas 
(ver [Batalha](#Batalha)).

Outros atributos são a força, que influencia no dano causado a um 
inimigo e a inteligência, que auxilia a classe Mago.

### Classes

Um personagem pode escolher entre três classes diferentes, cada
uma com um atributo específico.

<table width="800">
  <tr>
    <td colspan="2" align="center"><b>Mago</b></td>
  </tr>
  <tr>
    <td align="center"><b>Ao começar uma partida</b></td>
    <td>Começa com 20 pontos de inteligência adicionais</td>
  </tr>
  <tr>
    <td align="center"><b>Ao ganhar uma batalha</b></td>
    <td>Ganha 3 pontos de inteligência adicionais, além de 1 ponto de força</td>
  </tr>
  <tr>
    <td align="center"><b>Ao avançar de nível</b></td>
    <td>Ganha o triplo do valor do nível alcançado em inteligência</td>
  </tr>
  <tr>
    <td align="center"><b>Ao realizar um ataque</b></td>
    <td>Aumenta 1/10 do valor de pontos de inteligência no ataque</td>
  </tr>
</table>

<table width="800">
  <tr>
    <td colspan="2" align="center"><b>Gladiador</b></td>
  </tr>
  <tr>
    <td align="center"><b>Ao começar uma partida</b></td>
    <td>Começa com 20 pontos de força adicionais</td>
  </tr>
  <tr>
    <td align="center"><b>Ao ganhar uma batalha</b></td>
    <td>Ganha 3 pontos de força adicionais</td>
  </tr>
  <tr>
    <td align="center"><b>Ao avançar de nível</b></td>
    <td>Ganha o triplo do valor do nível alcançado em força</td>
  </tr>
  <tr>
    <td align="center"><b>Ao realizar um ataque</b></td>
    <td>Aumenta 1/10 do valor de pontos de força no ataque</td>
  </tr>
</table>

<table width="800">
  <tr>
    <td colspan="2" align="center"><b>Curandeiro</b></td>
  </tr>
  <tr>
    <td align="center"><b>Ao começar uma partida</b></td>
    <td>Começa com 20 pontos de vida máxima adicionais</td>
  </tr>
  <tr>
    <td align="center"><b>Ao ganhar uma batalha</b></td>
    <td>Ganha 3 pontos de vida adicionais, além de 1 ponto de força</td>
  </tr>
  <tr>
    <td align="center"><b>Ao avançar de nível</b></td>
    <td>Ganha o triplo do valor do nível alcançado em vida</td>
  </tr>
  <tr>
    <td align="center"><b>Ao realizar um ataque</b></td>
    <td>Aumenta 1/10 do valor de pontos de vida no ataque</td>
  </tr>
</table>

## Passeio

Para o personagem evoluir no jogo, ele pode dar um passeio pelo reino. No passeio,
pode-se encontrar inimigos, que poderão ser combatidos para ganhar itens e
experiência e baús, nos quais poderão ser encontradas moedas, poções e comidas
que poderão ser armazenadas na mochila do personagem. É possível entrar e sair de
um passeio a qualquer hora, porém caso o personagem saia de um passeio no meio de
uma batalha, serão perdidos 10 pontos de experiência.

### Batalha

Durante o passeio do personagem, inimigos poderão aparecer. De acordo com a dificuldade
definida pelo usuário no início do jogo, inimigos podem causar mais dano no personagem
e/ou surgirem com mais pontos de vida, sendo assim mais difíceis de serem derrotados.
Quando o personagem encontrar com um inimigo, uma mensagem irá aparecer no registro do
jogo, com o nome do inimigo e a sua quantidade de vida. A barra abaixo do seletor de
ataques também será definida com esses atributos.

O sistema de ataque do jogo é automático, ou seja, não é preciso o usuário realizar
nenhuma ação para atacar o inimigo. Caso a vida do personagem chegue ao zero durante
a batalha, o jogo é encerrado. Caso contrário, o personagem ganha 10 pontos de experiência
e existe uma chance de ser dropado um item relacionado ao inimigo derrotado (ver [Item](#Item)).

### Item

Quando o personagem ganha uma batalha, é possível que seja dropado um item relativo ao
inimigo que foi derrotado nesssa batalha. Existem três classes de item: itens classe C,
que são os itens mais comuns de serem encontrados no reino; itens classe B, que aparecem
com uma certa frequência, mas não muito; e itens classe A, que são os mais raros.

As classes de item são importantes na hora de realizar trocas com o alquimista (ver [Alquimista](#Alquimista)).

<table width="800">
  <tr>
    <td align="center"><b>Inimigo</b></td>
    <td align="center"><b>Itens classe A</b></td>
    <td align="center"><b>Itens classe B</b></td>
    <td align="center"><b>Itens classe C</b></td>
  </tr>
  <tr>
    <td align="center"><b>Dragão</b></td>
    <td>Escama de dragão</td>
    <td>Saliva de dragão, cauda de dragão</td>
    <td>Asa de dragão, chifre de dragão, pata de dragão, narina de dragão</td>
  </tr>
  <tr>
    <td align="center"><b>Trasgo</b></td>
    <td>Coração de trasgo</td>
    <td>Pele de trasgo, orelha de trasgo</td>
    <td>Tanga de trasgo, unha de trasgo, bastão de trasgo, touca de trasgo</td>
  </tr>
  <tr>
    <td align="center"><b>Ogro</b></td>
    <td>Dedo de ogro</td>
    <td>Pelo de ogro, carcaça de ogro</td>
    <td>Pele de ogro, gordura de ogro, pelo de ogro, sobrancelha de ogro</td>
  </tr>
  <tr>
    <td align="center"><b>Gigante</b></td>
    <td>Olho de gigante</td>
    <td>Meleca de gigante, couro de gigante</td>
    <td>Sangue de gigante, pele de gigante, tanga de gigante, barba de gigante</td>
  </tr>
  <tr>
    <td align="center"><b>Bruxa</b></td>
    <td>Varinha de bruxa</td>
    <td>Chapéu de bruxa, cabelo de bruxa</td>
    <td>Nariz de bruxa, vassoura de bruxa, verruga de bruxa, colar de bruxa</td>
  </tr>
  <tr>
    <td align="center"><b>Vampiro</b></td>
    <td>Cabeça de vampiro</td>
    <td>Dente de vampiro, capa de vampiro</td>
    <td>Pingente de vampiro, língua de vampiro, sangue de vampiro, pele de vampiro</td>
  </tr>
</table>

### Comida

No decorrer do jogo, o personagem também pode sentir fome (afinal, ninguém é de ferro).
Durante o passeio é possível encontrar baús que podem ter comidas, onde cada uma recupera
uma quantidade específica de fome.

<table width="800">
  <tr>
    <td align="center"><b>Comida</b></td>
    <td align="center"><b>Descrição</b></td>
  </tr>
  <tr>
    <td align="center"><b>Uva</b></td>
    <td>Recupera 1 ponto de fome.</td>
  </tr>
  <tr>
    <td align="center"><b>Maçã</b></td>
    <td>Recupera 2 pontos de fome.</td>
  </tr>
  <tr>
    <td align="center"><b>Banana</b></td>
    <td>Recupera 5 pontos de fome.</td>
  </tr>
  <tr>
    <td align="center"><b>Cenoura</b></td>
    <td>Recupera 10 pontos de fome.</td>
  </tr>
  <tr>
    <td align="center"><b>Ensopado</b></td>
    <td>Recupera 20 pontos de fome.</td>
  </tr>
  <tr>
    <td align="center"><b>Frango</b></td>
    <td>Recupera 50 pontos de fome.</td>
  </tr>
</table>

No reino, também existem cozinheiros que passam pelos baús deixando
alguns temperos nas comidas, por isso não estranhe se, quando o personagem
consumir a comida de algum baú durante os seus passeios, acabar diminuindo
o dobro de pontos de fome o qual a comida deveria diminuir. Por outro lado,
alguns cozinheiros não sabem fazer um tempero agradável, por isso também não
estranhe se, ao invés da comida diminuir a fome, acabar aumentando a fome do
personagem. Acontece de vez em quando, mas caso ocorra, irá aparecer no registro.
Outra forma de adquirir comida é por meio da loja (ver [Comerciante](#Comerciante)).

### Poção

Além de comidas, é possível encontrar poções nos baús. Poções servem para 
melhorar alguns dos seus atributos caso você não esteja indo bem nas batalhas.
Existem três poções: poção de vida, poção de força e poção de sagacidade, onde
as duas últimas foram aprimoradas de tal modo que o efeito delas ainda persiste
durante um minuto após serem consumidas. Assim como as comidas, as poções também
melhoram um efeito específico no personagem.

<table width="800">
  <tr>
    <td align="center"><b>Poção</b></td>
    <td align="center"><b>Tipo</b></td>
    <td align="center"><b>Descrição</b></td>
  </tr>
  <tr>
    <td align="center"><b>Poção de vida</b></td>
    <td align="center">Instantânea</td>
    <td>Aumenta 30 pontos de vida. Caso a classe do
personagem seja Curandeiro, existe uma chance de a poção aumentar
20 pontos de vida adicionais.</td>
  </tr>
  <tr>
    <td align="center"><b>Poção de força</b></td>
    <td align="center">Temporária</td>
    <td>Aumenta 20 pontos de força. Caso a classe do
personagem seja Gladiador, existe uma chance de a poção aumentar
20 pontos de força adicionais.</td>
  </tr>
  <tr>
    <td align="center"><b>Poção de sagacidade</b></td>
    <td align="center">Temporária</td>
    <td>Aumenta 30 pontos de inteligência. Caso a classe do
personagem seja Mago, existe uma chance de a poção aumentar
20 pontos de inteligência adicionais.</td>
  </tr>
</table>

Outra forma de adquirir poções é por meio da loja (ver [Comerciante](#Comerciante)).

## Ataque

Conforme o personagem vai batalhando e ganhando experiências durante o jogo, é possível
que ele aprenda novas técnicas de batalha durante a sua jornada. Por isso, a cada vez que
determinados níveis são alcançados, alguns ataques vão sendo adicionados a seu inventário.
Quanto maior o nível alcançado, mais dano o ataque terá. É possível alterar o tipo de ataque
a qualquer hora na lista suspensa de ataques no menu principal, porém é possível alterar 
apenas quando o personagem não estiver em uma batalha.

<table width="800">
  <tr>
    <td rowspan="2" align="center"><b>Nível</b></td>
    <td colspan="3" align="center"><b>Nome do ataque</b></td>
    <td rowspan="2" align="center"><b>Dano adicional</b></td>
  </tr>
  <tr>
    <td align="center"><b>Mago</b></td>
    <td align="center"><b>Gladiador</b></td>
    <td align="center"><b>Curandeiro</b></td>
  </tr>
  <tr>
    <td align="center"><b>2</b></td>
    <td align="center">Raio de energia</td>
    <td align="center">Soco paralisante</td>
    <td align="center">Clarão de luz</td>
    <td align="center">20</td>
  </tr>
  <tr>
    <td align="center"><b>4</b></td>
    <td align="center">Espinhos mágicos</td>
    <td align="center">Picada de abelha</td>
    <td align="center">Névoa lacrimejante</td>
    <td align="center">30</td>
  </tr>
  <tr>
    <td align="center"><b>8</b></td>
    <td align="center">Rajada de fogo</td>
    <td align="center">Avalanche manual</td>
    <td align="center">Rajada de fogo</td>
    <td align="center">40</td>
  </tr>
  <tr>
    <td align="center"><b>16</b></td>
    <td align="center">Trovão incandescente</td>
    <td align="center">Golpe cauterizador</td>
    <td align="center">Penitência</td>
    <td align="center">50</td>
  </tr>
  <tr>
    <td align="center"><b>32</b></td>
    <td align="center">Explosão mística</td>
    <td align="center">Murro da aflição</td>
    <td align="center">Choque sagrado</td>
    <td align="center">60</td>
  </tr>
  <tr>
    <td align="center"><b>64</b></td>
    <td align="center">Sopro do dragão</td>
    <td align="center">Apunhalada mortal</td>
    <td align="center">Cura reversa</td>
    <td align="center">70</td>
  </tr>
</table>

## Armadura

Um personagem pode possuir uma armadura para autodefesa, que foi legalizada
pelo novo governante do reino. O personagem pode adicionar elmo, peitoral,
calças e botas, porém como não é um item empilhável, é possível apenas ter
uma armadura de cada tipo de uma vez. Após uma peça ultrapassar o máximo de
dano que ela pode receber, ela é retirada do personagem automaticamente.
Cada armadura possui uma porcentagem de proteção do personagem dependendo
do seu tipo. 

<table width="800">
  <tr>
    <td align="center"><b>Tipo</b></td>
    <td align="center"><b>Porcentagem</b></td>
  </tr>
  <tr>
    <td align="center"><b>Capacete</b></td>
    <td>Absorve 15% do dano recebido.</td>
  </tr>
  <tr>
    <td align="center"><b>Peitoral</b></td>
    <td>Absorve 35% do dano recebido.</td>
  </tr>
  <tr>
    <td align="center"><b>Calças</b></td>
    <td>Absorve 15% do dano recebido.</td>
  </tr>
  <tr>
    <td align="center"><b>Botas</b></td>
    <td>Absorve 5% do dano recebido.</td>
  </tr>
</table>

Note que uma armadura completa absorve 70% do dano recebido.

A única forma de adquirir armaduras é por meio da loja (ver [Comerciante](#Comerciante)).

## Comerciante

Em todo reino que se preze, existe um comerciante, e nesse caso não é diferente.
O comerciante pode vender diversos itens para o personagem, e o personagem pode pagar
com as moedas encontradas durante o seu passeio. São vendidas comidas, poções e armaduras
por preços muito acessíveis a qualquer aldeão. Só é possível visitar o comerciante quando
você não estiver em um passeio. É possível comprar mais de um item de uma vez caso necessário.

<table width="800">
  <tr>
    <td colspan="3" align="center"><b>Tabela de preços</b></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><b>Item</b></td>
    <td align="center"><b>Preço</b></td>
  </tr>
  <tr>
    <td rowspan="6" align="center"><b>Comidas</b></td>
    <td align="center">Uva</td>
    <td align="center">3 moedas</td>
  </tr>
  <tr>
    <td align="center">Maçã</td>
    <td align="center">5 moedas</td>
  </tr>
  <tr>
    <td align="center">Banana</td>
    <td align="center">15 moedas</td>
  </tr>
  <tr>
    <td align="center">Cenoura</td>
    <td align="center">25 moedas</td>
  </tr>
  <tr>
    <td align="center">Ensopado</td>
    <td align="center">45 moedas</td>
  </tr>
  <tr>
    <td align="center">Frango</td>
    <td align="center">95 moedas</td>
  </tr>
  <tr>
    <td rowspan="3" align="center"><b>Poções</b></td>
    <td align="center">Poção de vida</td>
    <td align="center">20 moedas</td>
  </tr>
  <tr>
    <td align="center">Poção de sagacidade</td>
    <td align="center">30 moedas</td>
  </tr>
  <tr>
    <td align="center">Poção de força</td>
    <td align="center">50 moedas</td>
  </tr>
  <tr>
    <td rowspan="4" align="center"><b>Armaduras</b></td>
    <td align="center">Capacete</td>
    <td align="center">40 moedas</td>
  </tr>
  <tr>
    <td align="center">Peitoral</td>
    <td align="center">100 moedas</td>
  </tr>
  <tr>
    <td align="center">Calças</td>
    <td align="center">40 moedas</td>
  </tr>
  <tr>
    <td align="center">Botas</td>
    <td align="center">20 moedas</td>
  </tr>
</table>

![](https://i.imgur.com/FQx1WYw.png)

## Alquimista

O alquimista é o guru do governante, e é o maior fornecedor de poções do reino.
Ele não cobra nada de adicional para fazer as poções, porém os aldeões precisam
fornecer os materiais para que ele prepare as poções. Os materiais são os itens
adquiridos pelos inimigos derrotados, onde ele consegue extrair algumas propriedades
mágicas e, de acordo com os itens que o aldeão fornecer a ele, ele consegue preparar
determinada poção. Para uma poção ficar pronta, é preciso de, pelo menos, um item 
classe A, dois itens classe B e quatro itens classe C (ver [Item](#Item)).

Conforme o personagem adiciona itens à bancada do alquimista, a barra de progresso
no canto superior da tela vai se enchendo, e quando todos os itens estiverem verificados,
ele fará uma poção automaticamente. Ao receber a poção, os itens são retirados do seu
inventário e a poção irá direto para a sua mochila. Cada combinação de item gera uma
poção diferente.

![](https://i.imgur.com/loURkIi.png)