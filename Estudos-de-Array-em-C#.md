Array em C# aceita apenas um unico tipo, não da pra misturar os tipos igual em javascript onde é 
possivel colocar em um array string junto com um number ou um booleano.

## Arquitetura

Exemplo array de string com a quantidade de 
elementos definidos.

- o index sempre começa no zero.
- matriz
- lista

```
string[] linguagens = news string[3];
linguagens[0] = "C#"
linguagens[1] = "Javascript"
linguagens[2] = "Python"
```
Para exibir um dos valores do array é necessario
informar o index em qual ele se encontra:

```
Console.WriteLine("Item: " + linguagens[2]);
```

Para exibir todos os itens do array é necessario
fazer um loop passando por todos.

## Outra forma de fazer um array

Qual é a real diferença entre esses estilos de array?

string[] movies = {"lord", "adega", "lança"};

for (int i = 0; i < movies.Length; i++)
{
	Console.WriteLine(movies[i]);
}

## Exercicio de organização em ordem alfabetica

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

## Não sei quantos itens vou adicionar no array, e agora?
Caso por exemplo voce precise fazer uma lista de compras 
onde não é possviel saber exatamente a quantidade de itens então uma solução é usar listas.

### List

`Arquitetura`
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