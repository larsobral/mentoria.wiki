## No C# existem os seguintes modificadores

| Modificador        | Funcionamento                                                                    |
|--------------------|----------------------------------------------------------------------------------|
| public             | O acesso não é restrito.                                                         |
| protected          | O acesso é limitado às classes ou tipos derivados daclasse que a variável está.  |
| Internal           | O acesso é limitado ao conjunto de módulos(assembly) corrente.                   |
| protected internal | O acesso é limitado ao conjunto corrente ou tiposderivados da classe recipiente. |
| private            | O acesso é limitado à classe que a variável está.                                |

## No C# os modificadores de acesso mais utilizados são:

**public:** acessível de qualquer ponto do código, ou seja não impõe restrições;

**private:** acessível somente dentro do contexto onde foi declarado, ou seja, um membro privado dentro de uma classe só é acessível dentro da própria classe;

**protected:** o elemento é acessível dentro da classe e suas derivadas;

**internal:** é o padrão no C#. Caso nenhum modificador seja declarado, definirá a acessibilidade do elemento dentro do executável ou dll onde foi declarado;

**protected internal:** é proveniente união dos modificadores protected e internal.

Restringimos a visibilidade de campos de uma classe para que não sejam acessados de outros pontos do código;
Criamos métodos públicos para manipulação de campos privados, aplicando uma boa prática e implementando o conceito de encapsulamento de campos de uma classe;
A sintaxe utilizada pelo C# para definir uma propriedade, que facilita a criação de operações para leitura e escrita de informação em um objeto;
As propriedades autoimplementadas podem ajudar na legibilidade do código.

- https://docs.microsoft.com/pt-br/dotnet/csharp/programming-guide/classes-and-structs/access-modifiers
- https://youtu.be/RN-YEQ6d-fs
- https://www.devmedia.com.br/introducao-a-variaveis-e-constantes-no-csharp/29629

## Nomenclaturas em .Net para cada situações

- https://www.devmedia.com.br/nomenclaturas-em-net/16961



## O que é uma expressão lambda?
https://imasters.com.br/desenvolvimento/c-expressoes-lambda-revisitado#:~:text=Uma%20express%C3%A3o%20Lambda%20%C3%A9%20uma,valor%20de%20chamadas%20de%20fun%C3%A7%C3%A3o.


## tipo anulável 

- https://acervolima.com/c-tipos-anulaveis/
- https://stackoverflow.com/questions/70291276/converting-null-literal-for-console-readline-for-string-input