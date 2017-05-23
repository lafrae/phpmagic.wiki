# Magic

Magic é um mecanismo _Helper_ de validação, formatação e atribuição automática de propriedades utilizando os métodos [mágicos](http://php.net/manual/pt_BR/language.oop5.magic.php) __set e __get nativos da linguagem php em conjunto com a implementação do ValidadorContract nativa do PhpMagic.

## Entendendo a Magia

A classe Magic foi construída seguindo o conceito de [Traits](http://php.net/manual/pt_BR/language.oop5.traits.php), qual declara estruturas de código que podem ser utilizadas simultaneamente, de forma individual, por múltiplas classes.

Para incorporá-la, basta declarar a sua utilização dentro de uma classe qual demande a atribuição de propriedades.

```
namespace Solis\PhpMagic\Sample\Pessoas;

use Solis\PhpMagic\Helpers\Magic;

/**
 * Class Individuo
 *
 * @package Sample\PhpMagic\Pessoas
 */
class Individuo
{
   use Magic; //declaração de utilização da Trait Magic
}

```

## Definição do Schema

Como Magic funciona em conjunto com uma implementação do ValidorContract, é necessário que seja definido um schema de modo a proporcionar a correta validação e/ou formatação dos valores a serem atribuídos. 

O schema utilizado pelo mecanismo Magic de atribuição possuí algumas modificações em relação ao schema padrão utilizado pelo mecanismo de validação. 

```
{
   "name": "sPrimeiroNome",
   "property": "primeiroNome",
   "type": "string",
   "format" : [
       {
         "function" : "uppercase"
       } 
    ]
}
```
A entrada _property_ assume o papel do nome da propriedade da respectiva classe qual receberá o valor validado conforme o tipo declarado na entrada _type_.

Uma classe que declara a utilização da trait Magic deverá ter um schema vinculado a si em uma propriedade de nome $schema. 

```
/**
 * Class Individuo
 *
 * @package Sample\PhpMagic\Pessoas
 */
class Individuo
{
   use Magic;

    /**
     * @var array
     */
    protected $schema = [     
         "name"     => "sPrimeiroNome",
         "property" => "primeiroNome",
         "type"     => "string",
         "format"   => [
              [
                "function" => "uppercase"
              ] 
          ]
    ];

    /**
     * @var string
     */
    protected $primeiroNome;
}
```

É indicado que os dados a serem atribuídos a instancia da classe sejam fornecidos no formato de um array associativo, no qual os índices devem ser identificados de acordo com as entradas "name" especificadas no schema. 

```
use Solis\PhpMagic\Sample\Pessoas\Individuo;

$individuo = Individuo::make([
    'sPrimeiroNome' => 'Rafael',
]);
```
A classe deve possuir um método que utilize o princípio de factory, recebendo o array de dados como parâmetro e utilizando o método _attach_ para fazer a atribuição dos dados. 

```
/**
* make Individuo
*
* @param $dados
*
* @return static
*/
public static function make($dados)
{
   $individuo = new static();
   $individuo->attach($dados);
   return $individuo;
}
```

Se o valor da entrada "name" for igual ao nome de uma propriedade existente na classe, o mecanismo Magic não será acionado, e o valor será atribuído diretamente a propriedade da instancia criada.

## Composição de objetos

### Atribuição de apenas um valor

Em projetos orientados a objetos, é comum a aplicação do conceito de [composição](https://en.wikipedia.org/wiki/Object_composition) de modo a combinar objetos simples e/ou tipos de dados em estruturas mais complexas.

A definição do schema prevê a atribuição de objetos a propriedades de uma classe.

```
namespace Solis\PhpMagic\Sample\Veiculo;

use Solis\PhpMagic\Helpers\Magic;
use Solis\PhpMagic\Helpers\Types;

/**
 * Class Carro
 *
 * @package Solis\PhpMagic\Sample\Veiculo
 */
class Carro
{
    use Magic;

    /**
     * @var array
     */
    protected $schema = [
        [
            'name'     => 'sNome',
            'property' => 'nome',
            'type'     => Types::TYPE_STRING,
            'format'   => [
                [
                    'function' => 'uppercase'
                ]
            ]
        ],
        [
            'name'     => 'sRoda',
            'property' => 'roda',
            'class'    => [
                'class' => 'Solis\\PhpMagic\\Sample\\Veiculo\\Roda',
                'name'  => 'sMarca'
            ]
        ]
    ];

    /**
     * @var string
     */
    protected $nome;

    /**
     * @var roda
     */
    protected $roda;
}
```

No exemplo anterior, a classe Carro apresenta duas propriedades, $nome e $roda. A propriedade $nome é do tipo concreto string, sendo atribuída pelo comportamento padrão do Magic. 

A propriedade $roda apresenta um comportamento diferente. Esta espera como valor uma instancia da classe Roda. No schema, para que uma instancia de classe seja atribuída a uma propriedade é necessário que a entrada 'class' seja fornecida.

```
{
    'name'     : 'sRoda',
    'property' : 'roda',
    'class'    : {
       'class' : 'Solis\\PhpMagic\\Sample\\Veiculo\\Roda',
       'name'  : 'sMarca'
    }
}
```

A entrada class apresenta dois valores: _class_ representando o nome completo da classe a ser instanciada, e _name_ indicando a propriedade que será atribuída na classe instanciada com o valor fornecido. 

Ao realizar a instancia da classe Veículo, segundo a especificação do schema, devem ser fornecidos as propriedades _sNome_ e _sRoda_.

```
$veiculo = Carro::make([
   'sNome' => 'Kombi',
   'sRoda' => 'Pirelli',
]);
```

Como definido no schema, _sRoda_ será uma instancia da classe Roda, e o valor 'Pirelli' será atribuído a propriedade _sMarca_ pertencente a mesma. 

```
object(Solis\PhpMagic\Sample\Veiculo\Carro)[2]
  protected 'nome' => string 'KOMBI' (length=5)
  protected 'roda' => 
    object(Solis\PhpMagic\Sample\Veiculo\Roda)[3]
      protected 'schema' => 
        array (size=1)
          0 => 
            array (size=3)
              ...
      protected 'marca' => string 'Pirelli' (length=7)
```

Caso o valor a ser atribuído a uma propriedade composta for fornecido em array, uma array de classes será instanciado e atribuído a respectiva propriedade.

```
$veiculo = Carro::make([
   'sNome' => 'Kombi',
   'sRoda' => [
       'Pirelli',
       'Michelin',
       'GoodYear',
   ]
]);
```

Como visto no exemplo anterior, caso um array de string for fornecido a propriedade _sRoda_, um array de classes será instanciado, cada uma recebendo o valor string fornecido.

```
object(Solis\PhpMagic\Sample\Veiculo\Carro)[2]
  protected 'nome' => string 'KOMBI' (length=5)
  protected 'roda' => 
    array (size=3)
      0 => 
        object(Solis\PhpMagic\Sample\Veiculo\Roda)[3]
          protected 'schema' => 
            array (size=1)
              ...
          protected 'marca' => string 'Pirelli' (length=7)
      1 => 
        object(Solis\PhpMagic\Sample\Veiculo\Roda)[6]
          protected 'schema' => 
            array (size=1)
              ...
          protected 'marca' => string 'Michelin' (length=8)
      2 => 
        object(Solis\PhpMagic\Sample\Veiculo\Roda)[8]
          protected 'schema' => 
            array (size=1)
              ...
          protected 'marca' => string 'GoodYear' (length=8)
```
### Atribuição de grupos de valores

Em cenários práticos, pode haver a necessidade de atribuir não somente um, mas _n_ valores a uma propriedade composta. 

Continuando com o exemplo da classe Roda, suponhamos o cenário em que uma propriedade $polegada fosse adicionada a respectiva classe.

```
...
class Roda {
    ...
    protected $schema = [
        [
            'name'     => 'sMarca',
            'property' => 'marca',
            'type'     => Types::TYPE_STRING
        ],
        [
            'name'     => 'sPolegada',
            'property' => 'polegada',
            'type'     => Types::TYPE_FLOAT
        ]
    ];   
     ...
    protected $polegada;
}
```

O objetivo é que, ao realizar-se uma instancia da classe Veiculo, as informações relacionadas a $marca e $polegada fosse imediatamente fornecidas e atribuídas a instância da classe Roda vinculada ao mesmo.

Para atender a essa necessidade, uma modificação deve ser realizada na propriedade 'sRoda', declarada no schema da classe Carro. 

```
{
    'name'     : 'sRoda',
    'property' : 'roda',
    'class'    : {
       'class' : 'Solis\\PhpMagic\\Sample\\Veiculo\\Roda',
       'name'  : {
          'sMarca',
          'sPolegada'
       }
    }
}
```

Veja que agora a entrada _name_ vinculada a entrada _class_ fora devida como array, e essa recebe os valores das propriedades esperadas a serem atribuídas a classe Roda. 

```
$veiculo = Carro::make([
    'sNome' => 'Kombi',
    'sRoda' => [
       [
          'sMarca'    => 'Pirelli',
          'sPolegada' => 15
       ],
    ]        
]);
```

Ao instanciar a classe Veiculo, os dados vinculados a classe Roda devem ser fornecidos como array associativo, sendo as estradas com índices iguais aos definidos na entrada _name_ vinculado a entrada _sRoda_ no schema Veiculo. Os valores dos respectivos índices serão atribuídos a classe Roda conforme respectivo schema.