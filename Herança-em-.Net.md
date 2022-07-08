## Definição básica de herança

A herança permite que você crie novas classes que podem ser reutilizadas e/ou estendidas. 

![exemplo](https://user-images.githubusercontent.com/81869607/177825011-1d1958f6-1984-4a22-8565-a3d9480a2342.png)

*A classe derivada(ou subclasse) herda características da classe base(ou superclasse), quando você define uma classe para derivar de outra classe, a classe derivada implicitamente ganha todos os membros da classe base, exceto seus construtores e destrutores.*

A classe derivada pode assim reutilizar o código na classe base, sem ter de voltar a implementá-lo. Na classe derivada, você pode adicionar mais membros. Desta maneira, a classe derivada estende a funcionalidade da classe base.

## Sintaxe

<img src="https://i.ibb.co/qj89d0c/code.png" width="500px;" alt="exemplo">

## Acesso Protegido

Quando os membros de uma classe base são herdados por classes derivadas, o fato delas serem visíveis ou não depende de sua acessibilidade.

A acessibilidade de um membro afeta sua visibilidade para classes derivadas, se um membro é:

1. `Publico` ele pode ser acessado tranquilamente nas classes derivadas.
1. `Privado` ela só visível na classe derivada que são diretamente aninhadas com a sua classe base(dentro dela).
1. `Protegido` Protegidos são visíveis apenas em classes derivadas.

Algumas pessoas utilizam _ antes do nome da variável para indicar que é um campo privado ou protegido.
```
_nome
```
A linguagem C# não suporta herança múltipla de classes, exemplo:
```
class Quadrado : Forma : Custo
```
Se uma classe derivada representa a classe final na hierarquia de herança e não pode se ser usada como uma classe base para outras classes derivadas. Por padrão, qualquer classe pode servir como classe base. 
##
## Links
* https://docs.microsoft.com/pt-br/dotnet/csharp/fundamentals/tutorials/inheritance
* http://www.linhadecodigo.com.br/artigo/2622/sobrecarga-heranca-polimorfismo-e-excecao-em-csharp.aspx
* https://www.devmedia.com.br/heranca-em-net/23605
* https://www.macoratti.net/18/06/c_tiphera1.htm#:~:text=A%20linguagem%20C%23%20n%C3%A3o%20suporta,ou%20mais%20de%20uma%20interface.


- http://gabsferreira.com/construtores-sao-herdados-no-csharp/