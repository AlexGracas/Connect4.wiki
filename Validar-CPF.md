## Validação Simples - Formato

O método de validação simples de um CPF é uma [Expressão Regular](https://pt.wikipedia.org/wiki/Express%C3%A3o_regular) também chamado de Regex.
Para isso poder adicionado uma notação em cima da propriedade. Para ler o conteúdo completo da Microsoft sobre anotações e validações [clique aqui](https://docs.microsoft.com/pt-br/aspnet/core/tutorials/first-mvc-app/validation?view=aspnetcore-3.0).
Para criar uma restrição com base em uma expressão regular é necessário colocar uma anotação na propriedade desejada por exemplo a anotação

> [RegularExpression(@"EXPRESSAO_REGULAR")]

> public String CPF {get;set;}

### O símbolo @

O '@' no início de uma string serve para que os caracteres de escape como '\' não sejam avaliados. Usualmente a string _"Olá\nAlex"_ iria ser mostrada em duas linhas:

_Olá_

_Alex_

No entanto se a string estiver @"Olá\nAlex" o resultado final da string será _Olá\nAlex_

A expressão regular para um CPF com pontos e traços.
[0-9]{3}.[0-9]{3}.[0-9]{3}-[0-9]{2}$

