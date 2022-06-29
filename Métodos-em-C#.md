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

## Métodos em C #

https://docs.microsoft.com/pt-br/dotnet/csharp/methods


[...]