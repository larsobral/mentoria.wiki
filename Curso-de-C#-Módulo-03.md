# Declaração e Atribuição de Variáveis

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
