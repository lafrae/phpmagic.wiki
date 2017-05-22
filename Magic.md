# Magic

Magic é um mecanismo _Helper_ de validação, formatação e atribuição automática de propriedades utilizando os métodos mágicos __set e __get nativos da linguagem php em conjunto com a implementação do ValidadorContract nativa do PhpMagic.

## Como utilizar?

A classe Magic foi construída seguindo o conceito de [Traits](http://php.net/manual/pt_BR/language.oop5.traits.php), qual declara estruturas de código que podem ser utilizadas simultaneamente, de forma individual, por múltiplas classes.

Para incorporá-la, bata declarar a sua utilização dentro de uma classe qual demande a atribuição de propriedades.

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

