São conjuntos de instruções que podem ser chamados a qualquer momento.

*Definição*: Procedimento ou função pertencente a uma classe (várias linguagens de programação definem desta forma).

```
private string _nome;
public string Nome
        {
            get
            {
                return _nome;
            }
            set
            {
                if (value.Length < 3)
                {
                    Console.WriteLine("Nome do titular precisa ter pelo menos 3 caracteres.");
                }
                else
                {
                    _nome = value;
                }
            }

```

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

[...]