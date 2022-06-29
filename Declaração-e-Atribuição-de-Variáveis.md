## Declaração

Não podemos começar o nome de uma variável com número e nem utilizar uma das palavras chave da linguagem.

`Tipos Primitivos`
![image](https://user-images.githubusercontent.com/81869607/170037483-551e9912-ec2e-4a62-8433-756f83d0aab6.png)

Atribuir um novo valor a uma variável de outro tipo:

```
int valor = 1;
short valorPequeno = (short) valor;
```

Como a declaração de uma variável é um comando da linguagem C#, precisamos do `;` para terminá-lo.

No caso de variáveis tipo objeto, utilizamos a palavra chave new para lhe atribuir uma nova instância da classe.

- https://celsokitamura.com.br/declaracao-e-atribuicao-de-variaveis-c-sharp/
- https://www.alura.com.br/apostila-csharp-orientacao-objetos/variaveis-e-tipos-primitivos

## Constantes

Em algumas situações trabalhamos com algum valor que não precisa ser alterado. Por exemplo uma medida que é padrão. Em casos como esses, utilizamos constantes, que tem características semelhantes a uma variável, mas que tem de receber um valor em sua declaração que não será alterado.

```
const double medida = 10.5;
```

## Quando usar o tipo Decimal?

O mais indicado é decimal, segundo o próprio MSDN:
`Comparado aos tipos de ponto flutuante, o tipo decimal tem mais precisão e um intervalo pequeno, o que torna apropriado para cálculos financeiros e monetários.`

Ele tem precisão de 28-29 dígitos, o bastante para não afetar os centavos com cálculos.
O double tem 15-16, e o float somente 7 dígitos de precisão.
A observação é que se não for feito cálculos precisos no sistema, poderia ser usado float já que ele ocupa somente 32-bits (contra 128 do decimal). Mas na prática isso não representa um problema a não ser que você irá ter um grande array de decimais, por exemplo.

Nesse caso, você deve determinar se importa mais uma boa prática de uso de espaço ou a consistência de todas as variáveis monetárias estarem tipadas como decimal em seu código (boa prática de programação).

Fonte: https://pt.stackoverflow.com/questions/11340/que-tipo-de-dados-double-float-ou-decimal-eu-deveria-usar-para-representar-mo

# Desafio em C#

Refazer exercícios anteriormente feitos em JavaScript utilizando o C#.

# Conversões implícitas e explícitas

`Conversão Implícita`
```
int num = 2147483647;
long bigNum = num;
```

`Conversão Explicita`
```
double x = 1234.7;
int a;

a = (int)x;
```

Quando declarar variáveis, você também pode usar a palavra chave var ao invés de especificar explicitamente o tipo de dado com int ou string. Quando o compilador vê a palavra chave var, ele usa o valor atribuído para a variável para determinar seu tipo.

- https://docs.microsoft.com/pt-br/dotnet/csharp/programming-guide/types/casting-and-type-conversions
