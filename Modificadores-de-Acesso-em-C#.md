## No C# existem os seguintes modificadores

| Modificador        | Funcionamento                                                                    |
|--------------------|----------------------------------------------------------------------------------|
| public             | O acesso não é restrito.                                                         |
| protected          | O acesso é limitado às classes ou tipos derivados daclasse que a variável está.  |
| Internal           | O acesso é limitado ao conjunto de módulos(assembly) corrente.                   |
| protected internal | O acesso é limitado ao conjunto corrente ou tiposderivados da classe recipiente. |
| private            | O acesso é limitado à classe que a variável está.                                |


- https://youtu.be/RN-YEQ6d-fs

Fonte: https://www.devmedia.com.br/introducao-a-variaveis-e-constantes-no-csharp/29629

## Métodos em C #

https://docs.microsoft.com/pt-br/dotnet/csharp/methods

## Declaração de arrays

```
tipo[] nomeDoArray = new tipo[tamanho_do_array];
```

Inserção de dados no array:

```
int[] array1 = new int[5] { 1, 3, 7, 12, 8 };
int[] array2 = { 1, 3, 2, 7, 6 };
```
No primeiro caso temos uma declaração explícita de um array que conterá cinco números inteiros. Aqui, se passarmos menos ou mais de cinco números entre as chaves haverá um erro de compilação, uma vez que sabemos que o array tem cinco posições.

No segundo caso, a declaração da quantidade de elementos no array é implícita e depende de quantos itens temos entre as chaves. Nesse exemplo passamos cinco números; assim, array2 possui cinco posições e não há possibilidade de erro de compilação.

*Outra forma de inserirmos os dados no array é acessando o item através de seu índice. Por exemplo, podemos fazer uma declaração simples e então iterarmos sobre todos os índices do array, adicionando os valores específicos para cada um deles.*

Fonte: https://www.devmedia.com.br/csharp-trabalhando-com-arrays/38596#declaracao

___________

## Classes

```
public class Produto //Nome da classe
{
  private int codigo; //Atributo da classe
    private string nome; //Atributo da classe
    private decimal preco; //Atributo da classe

    public int Codigo { get => codigo; set => codigo = value; } //Propriedade da classe
    public string Nome { get => nome; set => nome = value; } //Propriedade da classe

    public decimal Preco { get => preco; set => preco = value; } //Propriedade da classe
 }
```

- https://www.devmedia.com.br/como-criar-minha-primeira-classe-em-csharp/38785

## Nomenclaturas em .Net para cada situações

- https://www.devmedia.com.br/nomenclaturas-em-net/16961

## Construtor é obrigatório numa classe?

- https://www.guj.com.br/t/construtor-e-obrigatorio-numa-classe/83771

## O que é uma expressão lambda?
https://imasters.com.br/desenvolvimento/c-expressoes-lambda-revisitado#:~:text=Uma%20express%C3%A3o%20Lambda%20%C3%A9%20uma,valor%20de%20chamadas%20de%20fun%C3%A7%C3%A3o.


## tipo anulável 

- https://acervolima.com/c-tipos-anulaveis/
- https://stackoverflow.com/questions/70291276/converting-null-literal-for-console-readline-for-string-input