## Introdução

Conceitualmente, um objeto não pode existir em dois lugares ao mesmo tempo. Em programação, isso também é uma verdade.
Em alguns casos, precisamos trabalhar com cópias de um mesmo objeto (apesar dessa necessidade ser extremamente rara). Um clone é um objeto idêntico, mas no fundo são dois objetos distintos. O clone da ovelha Dolly era idêntico à original (matriz), mas era outra ovelha! (Dr. Albieri já ensinou isso em "O Clone"! lol).

Brincadeiras a parte, como estamos falando de dois objetos distintos, não tem jeito: temos que copiar o conteúdo de cada propriedade do objeto origem para o objeto destino.

## Utilizando RTTI

O Delphi possui o mecanismo de RTTI (Run-time Type Information) que permite que varias informações geradas pelo compilador possam ser consultadas e alteradas em tempo de execução. Em outras linguagens o conceito é conhecido como _reflection_.

Para implementarmos nosso exemplo, iremos utilizar três componentes do RTTI:
* TRttiContext - O contexto, semelhante a uma "connection" para o banco de dados, é um canal para facilitar o acesso aos objetos em memória;
* TRttiType - Possui métodos para pesquisar características de um tipo (classe, record, etc...) como propriedades, campos, métodos, etc.;
* TRttiProperty - Informações sobre uma propriedade; 

## Vamos ao código!

A intenção desse código é exemplificar o básico do RTTI para 

## Atenção!

Aqui estamos trabalhando um objeto com propriedades simples (tipos de dados básicos). Objetos mais complexos - por exemplo, com uma propriedade que seja outro objeto (_nested objects_) - precisam ser tratados com recursos mais avançados de RTTI e não é o foco deste artigo.

## Referência
Usei como base os conceitos deste artigo da Embarcadero:
[RTTI (Run-time Type Information)](https://edn.embarcadero.com/br/article/41728)


