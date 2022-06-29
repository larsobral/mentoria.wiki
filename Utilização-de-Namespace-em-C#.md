## Namespace
Namespaces em C# são conjuntos de identificadores que tem como função agrupar funcionalidades comuns assim também organizando-as.

![exemplo](https://miro.medium.com/max/640/0*aPPmNMgV31jagXy2.gif)

Que é utilizado no .NET para organizar suas bibliotecas e ajuda na composição do nome de uma classe. Para utilizar uma classe de determinado namespace, temos duas maneiras básicas: usar a diretiva using ou o nome completo qualificado.

- Podemos definir hierarquias e montar uma estrutura de organização que tenha namespaces dentro de outros namespaces.
- Quando vamos usar uma classe, devemos informar em qual namespace está a classe.

Por exemplo, em um projeto MVC, tenho uma namespace para Minha empresa (Empresa), uma para controladores (Controllers) e uma para visões (Views), nesse caso criamos name espaces para determinados locais e temos um melhor controle de cada um deles.

1. é um recurso que permite a organização e, se aplicado corretamente, evita a colisão de nomes e facilita na reutilização do código.
1. Pode ser encontrado na forma simples, aninhado ou longo.
1. O principal objetivo é criar um nome global único que o diferencie dos demais.
1. A diretiva using é usada em conjunto com um namespace para encurtar o caminho até os tipos contidos nele. Com using, é permitido a criação de alias(apelidos).
1. Podem ser agrupados e ter sua origem em diversos códigos, bibliotecas e módulos.
1. Namespaces podem estar encadeadas, ou seja, dentro de outras namespaces.
***

Fonte: https://unicorncoder.medium.com/namespaces-c-3a88252439c3