## Diferença C# e .NET

No encontro da sexta passada tivemos esse questionamento e mesmo com uma resposta ainda fiquei pensando sobre e resolvi da uma pesquisada de forma mais especifica pra entender de fato a diferença entre o *C#* e o *framework .net*.

Com C# conseguimos criar uma aplicação para um ambiente e utilizando a plataforma .NET Framework podemos desenvolver para desktop, web, móvel, nativo da nuvem e muito mais.

`C#: Linguagem de Programação orientada a objetos que gera código executado pelo ambiente .NET.`

`.NET: Ambiente de execução (compilador, interpretador, máquina virtual, etc.) que executa os códigos escritos nas linguagens que compõem o ambiente, sendo C# uma dessas linguagens (outras sendo Visual Basic, F#, etc.).`

- https://marcionizzola.medium.com/estou-come%C3%A7ando-como-diferenciar-c-net-net-core-net-framework-net-mvc-968fb993abc0
- https://qr.ae/pvChQ7

## Diferenças de .NET e .NET Core

.NET é a estrutura completa, voltada especificamente para Windows e não pode ser usada em outras plataformas.

.NET Core é uma versão menor da estrutura que contém os componentes mais comuns que agora são independentes do sistema operacional. 

- https://qr.ae/pvChLi

## O que significa public static void main(String[] args)
Busquei um pouco sobre o significado do "cabeçalho" pra ter um pouco de clareza sobre o que está sendo feito nesse inicio.

```
public – o método main precisa ser público
```

```
static – o método tem que ser estático, ou seja, uma única ocorrência e livre de instância de classe.
```

```
void – significa que não tem retorno (ou retorno vazio).
```

```
main – nnome do método principal.
```

- https://www.professorisidro.com.br/public-static-void-mainstring-args-e-de-comer/

## Tipos de Aplicação

Nos exemplos inicias a gente fez os projetinhos como console mas existe outras possibilidades que o framework proporciona.

`Tirei um print do Terminal no vscode com uns exemplos`

![vscode](https://i.ibb.co/GVDF4xC/Program-cs-test-c-Visual-Studio-Code-23-05-2022-17-24-46-1.png)

## Primeira execução

```
using System;

class Programa
{
    static void Main(string[] args)
    {
        Console.WriteLine("Funcionou!");
    }
}
```
___________________