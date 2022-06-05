Na linguagem C#, definiremos função como uma rotina (bloco de comandos), com objetos próprios (variáveis, constantes, arquivos...), que realiza uma tarefa e específica e retornando um valor (numérico, literal, lógico, endereço, etc.)

Uma função que não retorna nenhum valor(retorno nulo) é chamada, em algumas
linguagens, de procedimento, e na linguagem C#, em particular, de função com retorno do tipo void.

`Notação` 
```
Static tipo_de_retorno nome_função (declaração de parâmetros) 
{
    declaração dos objetos locais
    bloco de comandos
    return valor_de_retorno
}
```

Exemplo:
```
public static int cubo(int L) { return L * L * L; }

static void Main(string[] args) {
   Console.WriteLine(cubo(2));
}

```
## Parâmetros da função

`Exemplo`

```
static int somaUM(int a, int b) {
    a++;
    b++;
    return a + b;
}

static void Main(string[] args){
   int x = 3, y = 4;
   somaUM(x, y);
}
```

## Escopo
uma variável definida em um bloco de código só é acessível (ou, em vez disso, visível) dentro desse bloco de código. A variável não é acessível fora do bloco de código no qual está definida.

- Quando você define uma variável dentro de um bloco de código, a visibilidade dela é local para esse bloco de código e inacessível fora desse bloco de código.
- Para tornar uma variável visível dentro e fora de um bloco de código, você deve definir a variável fora do bloco de código.
- Não se esqueça de inicializar nenhuma variável cujo valor seja definido em um bloco de código, assim como uma instrução if.

_________
- https://docs.microsoft.com/pt-br/learn/modules/csharp-code-blocks/2-exercise-variable-scope
- http://eitas.com.br/tutorial/3/102
- https://docente.ifrn.edu.br/robinsonalves/disciplinas/programacao-estruturada-e-orientada-a-objetos/Aula-071%20-%20Funcoes%20e%20Procedimentos.pdf