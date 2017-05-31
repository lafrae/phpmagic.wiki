# README

## O que é o PhpMagic
PhpMagic é um simples mecanismo de validação de propriedades.

## Como instalar?
Esse pacote foi desenvolvido de modo a ser instalado por meio da ferramenta de gerenciamento de dependências composer.

```
composer require solis/phpmagic
``` 

## Como utilizar?
Primeiramente é necessário definir um schema, representando as propriedades e seus respectivos tipo/formatações formatos. 

```
$schema = [
    [
        'name'     => 'iCode',  
        'property' => 'code',
        'type'     => Types::TYPE_INT,
    ],
    [
        'name'     => 'sFirstName'
        'property' => 'firstName',
        'type'     => Types::TYPE_STRING,
        'format'   => [
            [
                'function' => 'uppercase'
            ],
            [
                'function' => 'size',
                'params'   => 15
            ]
        ]
    ]
];
```

Em sequência, crie uma instancia da classe Validator e valide uma propriedade definida no schema

```
use Solis\PhpMagic\Classes\Validator;

try {

  $value = Validator::make($schema)->validate('firstName', 'Individuo');

} catch(\InvalidArgumentException $exception){
  $exception->getMessage();  
}
```

O Validator será responsável por validar e retornar o valor de acordo com o especificado no schema, lançando uma exceção casso o valor for inválido.