## Introdução

Conceitualmente, um objeto não pode existir em dois lugares ao mesmo tempo. Em programação, isso também é uma verdade.
Em alguns casos, precisamos trabalhar com cópias de um mesmo objeto (apesar dessa necessidade ser extremamente rara). 

Um clone é um objeto idêntico ao original, mas no fundo são dois objetos distintos. O clone da ovelha Dolly era idêntico à original (matriz), mas era outra ovelha! (Dr. Albieri já ensinou isso em "O Clone"! lol).

Brincadeiras a parte, como estamos falando de dois objetos distintos, não tem jeito: temos que copiar o conteúdo de cada propriedade do objeto origem para o objeto destino.

## Utilizando RTTI

O Delphi possui o mecanismo de RTTI (Run-time Type Information) que permite que varias informações geradas pelo compilador possam ser consultadas e alteradas em tempo de execução. Em outras linguagens o conceito é conhecido como _reflection_.

Para implementarmos nosso exemplo, iremos utilizar quatro componentes do RTTI:
* TRttiContext - O contexto, semelhante a uma "connection" para o banco de dados, é um canal para facilitar o acesso aos objetos em memória;
* TRttiType - Possui métodos para pesquisar características de um tipo (classe, record, etc...) como propriedades, campos, métodos, etc.;
* TRttiProperty - Informações sobre uma propriedade; 
* TValue - Tipo de dados semelhante ao _Variant_ para acessarmos o conteúdo da propriedade;

## Vamos ao código!

A unit principal do projeto é a _Clone.uItemEstoque.pas_. Nela definimos a classe **TItemEstoque**, que irá "simular" um objeto para controle de Item de Estoque.

As dependências para implementação do código são (_uses _em _implementation_):
* Rtti
* SysUtils
* ComObj
* TypInfo

### Construtor
No construtor do objeto vamos atribuir um ClassID (GUID) apenas para diferenciar o objeto origem do destino.
<pre>
<code>
constructor TItemEstoque.Create;
begin
  Self.FID := CreateClassID;
end;
</code>
</pre>

### Método _Clone_
Esta rotina exemplifica como criar uma instância nova do Item de Estoque e utilizar o Rtti para varrer todas as propriedades e atribuir o valor de _origem_ em _destino_.

<pre>
<code>
function TItemEstoque.Clone: TItemEstoque;
var
  lContext: TRttiContext;
  lSourceType, lDestinyType: TRttiType;
  lSourceProperty, lDestinyProperty: TRttiProperty;
  lValue: TValue;
begin
  Result := TItemEstoque.Create;
  //Obtém o tipo do objeto origem
  lSourceType := lContext.GetType(Self.ClassInfo);
  //Obtém o tipo do objeto destino - neste caso são do mesmo tipo, mas criei para fins didáticos
  lDestinyType := lContext.GetType(Result.ClassInfo);

  //Percorre todas as propriedades do objeto origem
  for lSourceProperty in lSourceType.GetProperties do
  begin
    //Ignora a propriedade ID, pois cada objeto terá a sua
    if SameText(lSourceProperty.Name, 'ID') then
      Continue;

    //Obtém a propriedade de mesmo nome no objeto destino para atribuir o valor (testa se existe)
    lDestinyProperty := lDestinyType.GetProperty(lSourceProperty.Name);
    if Assigned(lDestinyProperty) then
    begin
      //Pega o valor da propriedade do objeto origem para atribuir ao objeto destino
      lValue := lSourceProperty.GetValue(Self);
      lDestinyProperty.SetValue(Result, lValue);
    end;
  end;
end;
</code>
</pre>

### Método _ToString_
Este método irá "converter" o objeto ItemEstoque para _string_, permitindo que seja exibido na tela principal.

<pre>
<code>
function TItemEstoque.ToString: string;
var
  lSBuilder: TStringBuilder;
  lContext: TRttiContext;
  lSourceType: TRttiType;
  lSourceProperty: TRttiProperty;
  lValue: TValue;
  lFormattedValue: string;
begin
  lSBuilder := TStringBuilder.Create;
  try
    lSourceType := lContext.GetType(Self.ClassType);
    for lSourceProperty in lSourceType.GetProperties do
    begin
      lValue := lSourceProperty.GetValue(Self);
      //Para formatação, devemos tratar cada tipo do componente TValue
      case lValue.Kind of
        tkFloat:
        begin
          //Trantamento para conversão de campo Float para TDateTime
          if CompareText('TDateTime', lSourceProperty.PropertyType.Name) = 0 then
            lFormattedValue := QuotedStr(FormatDateTime('dd/mm/yyyy hh:MM:ss', lValue.AsExtended))
          else
            lFormattedValue := StringReplace(FormatFloat('##0.000', lValue.AsExtended), ',', '.', [rfReplaceAll]);
        end;
        else lFormattedValue := lValue.ToString;
      end;
      lSBuilder.AppendLine(lSourceProperty.Name + ': ' + lFormattedValue);
    end;
    Result := lSBuilder.ToString;
  finally
    lSBuilder.Free;
  end;
end;
</pre>
</code>

## Execução 
Desenvolvi um pequeno projeto para ficar mais fácil de visualizar o objeto clonado (código fonte no repositório) *.

**Tela inicial.**

Ao executar o programa, nenhum objeto foi criado ainda. Devemos criar o item de estoque **origem** (botão _"criar"_);

![Tela inicial do programa.](https://github.com/mauacruz/delphi_articles/blob/d795e0764c94700ac1f936fe4521fd916a4160d0/ObjectClone/images/tela%20inicial.png)

**Item original criado.**

Após criar o item original, o programa irá exibi-lo na campo a esquerda (método _"ToString"_ :) ). 

![Item de estoque origem criado.](https://github.com/mauacruz/delphi_articles/blob/d795e0764c94700ac1f936fe4521fd916a4160d0/ObjectClone/images/objeto%20origem%20criado.png)

**Item de estoque clonado.**

Próximo passo será clonar o item de estoque origem. Será criado o item de estoque **destino** (botão _"clonar"_). Note que o ID dos objetos são diferentes, porém o conteúdo dos campos iguais.

![Item de estque clonado para destino.](https://github.com/mauacruz/delphi_articles/blob/d795e0764c94700ac1f936fe4521fd916a4160d0/ObjectClone/images/objeto%20item%20estoque%20clonado.png)

* - O programa foi desenvolvido em Delphi 2010 usando apenas recursos nativos.

## Atenção!

Aqui estamos trabalhando um objeto com propriedades simples (tipos de dados básicos). Objetos mais complexos - por exemplo, com uma propriedade que seja outro objeto (_nested objects_) - precisam ser tratados com recursos mais avançados de RTTI e não é o foco deste artigo.

## Referência
[RTTI (Run-time Type Information)](https://edn.embarcadero.com/br/article/41728)

[Um pouco sobre o TValue](http://edgarpavao.com/2017/07/01/um-pouco-sobre-o-tvalue/)



