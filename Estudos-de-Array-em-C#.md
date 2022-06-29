Array em C# aceita itens apenas de um único tipo, não da pra misturar os tipos igual em javascript onde é possível colocar em um array string junto com um number ou um booleano.

## Notação

Exemplo array de string com a quantidade de elementos definidos.

- O index sempre começa no zero.

```
string[] linguagens = news string[3];
linguagens[0] = "C#"
linguagens[1] = "Javascript"
linguagens[2] = "Python"
```
Para exibir um dos valores do array é necessário informar o index em qual ele se encontra:

```
Console.WriteLine("Item: " + linguagens[2]);
```

Para exibir todos os itens do array é necessário fazer um loop passando por todos.

## Outra forma de fazer um array

Qual é a real diferença entre essas formas de fazer um array?

```
string[] movies = {"lord", "adega", "lança"};

for (int i = 0; i < movies.Length; i++)
{
	Console.WriteLine(movies[i]);
}
``` 

## Exercício de organização em ordem alfabética

```
string[] movies = new string[4];

Console.WriteLine("Digite o nome de 4 filmes");

for(int i = 0; movies.Length; i++)
{
	movies[i] = Console.ReadLine();
}

Console.WriteLine("Ordenando em ordem alfabetica");

Array.Sort(movies);

for(int i = 0; movies.Length; i++)
{
	Console.WriteLine(movies[i]);
}

Console.ReadKay();
```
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

## Não sei quantos itens vou adicionar no array, e agora?

Caso por exemplo você precise fazer uma lista de compras onde não é possível saber exatamente a quantidade de itens então uma solução é usar listas.

### List

`Notação`
```
List<string> shoppingList = new List<string>();
shoppingList.Add("dreams");
shoppingList.Add("mirecles");
shoppingList.Add("raibows");
``` 

No loop da uma lista para contar o tamanho dela utilizamos o `Count`:

```
for(int i = 0; shoppingList.Count; i++)
{
	Console.WriteLine(shoppingList[i]);
}
```

## Links
- https://youtu.be/YiE0oetGMAg
- https://www.alura.com.br/conteudo/csharp-array-tipo-generico?gclid=Cj0KCQjwwJuVBhCAARIsAOPwGARTx4PD6BsRwe0Pq1jezGIgwW7JqMp6kHjxnd_KTDbK-MjuiPZdY-AaAtzZEALw_wcB
- https://www.youtube.com/watch?v=gc5ofDdhls4

_____________________