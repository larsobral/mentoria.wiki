Livro - Clean Code

Autor Robert Martim

**Versão original com imagens de exemplo se encontra no link:** [aqui](https://docs.google.com/document/d/1mCa4Mpy-jYd4fxCP1Jeya0-Xvnwqh0885ywfcZ_8fjM/edit?usp=sharing)

# Testes de Unidade
Os testes unitários não servem apenas para verificar se uma função está funcionando, mas sim para garantir que a função se mantenha em funcionamento após alguma alteração na base do código;

Vantagens:
- Prevenir problemas futuros;
- Garantir um software de qualidade;
- Aumentar a produtividade da pessoa desenvolvedora; 

## 1.As três leis do TDD
TDD é uma sigla para Test Driven Development, ou Desenvolvimento Orientado a Testes.

Primeira Lei: Não se deve escrever o código de produção até criar um teste de unidade de falhas.
Segunda Lei: Não se deve escrever mais de um teste de unidade do que o necessário para falhar, e não compilar é falhar.
Terceira Lei: Não se deve escrever mais códigos de produção do que o necessário para aplicar o teste de falha atual.

Se trabalharmos dessa forma, criaríamos dezenas de testes a cada dia, centenas a cada mês e milhares a cada ano;
 O tamanho desses testes pode competir com o tamanho do próprio código de produção.



## 2.Como manter os testes limpos
No livro ele dá o exemplo de um time que tinha o lema de basicamente “é melhor ter testes porcos do que não ter nenhum”. Mas o autor explica que na verdade o time não percebeu, mas aquele tipo de teste equivale a não ter teste algum.

Nesses testes as variáveis não precisavam de nomes bem selecionados, as funções de teste não tinham de ser curtas e descritivas e os códigos dos testes não precisavam ser bem desenvolvidos, se o resto dos códigos funcionasse e que cobrisse o código de produção, já era o suficiente.

 O problema é que os testes devem ser alterados conforme o código de produção evolui. Quanto pior o teste, mais difícil será mudá-lo. Quanto mais confuso for o código de teste, maiores são as chances do time perder mais tempo tentando entender o teste do que desenvolvendo o código de produção.

 Conforme você modifica o código de produção, os testes antigos começam a falhar e a confusão no código de teste torna difícil fazer com que esses testes passem. Sendo assim, os testes começam a ser vistos como um problema em constante crescimento.

 No time, o custo de manutenção dos testes da equipe aumentou. Eventualmente, tornou-se a maior reclamação entre os desenvolvedores. Quando os gerentes perguntaram por que as estimativas estão ficando tão grandes, os desenvolvedores culpam os testes. No final, são forçados a descartar totalmente a suíte de testes.

Sem um conjunto de testes, eles perdem a capacidade de garantir que as alterações em seu código funcionem conforme o esperado. Sem um conjunto de testes, eles não podem garantir que as alterações em uma parte do sistema não danifiquem outras partes do mesmo. A taxa de defeitos começa a aumentar. À medida que o número de defeitos indesejados aumenta, eles começam a temer as mudanças.

A moral da história: o código de teste é tão importante quanto o código de produção. Não é um cidadão de segunda classe. Requer pensamento, design e cuidado. Deve ser mantido tão limpo quanto o código de produção.






## 3.Os testes habilitam as -ilities
[ilities vem do inglês, e representa o final o final das palavras: Usability, Maintainability, Scalability, Availability, Extensibility, Portability etc]

São os testes unitários que mantêm nosso código flexível, sustentável e reutilizável. A razão é simples. Se você tem testes, não tem medo de fazer alterações no código! Sem testes, toda mudança é um possível bug. Não importa o quão flexível seja sua arquitetura, sem testes você ficará relutante em fazer alterações por causa do medo de introduzir bugs não detectados.

Portanto, ter um conjunto automatizado de testes unitários que cubram o código de produção é a chave para manter seu design e arquitetura o mais limpo possível. Os testes habilitam todas as -ilities, porque os testes permitem a mudança.

## 4.Testes limpos
O que torna um teste limpo? A legibilidade talvez seja ainda mais importante em testes unitários do que no código de produção. O que torna os testes legíveis? 
A mesma coisa que torna todo o código legível: clareza, simplicidade e densidade de expressão. Em um teste, você quer dizer muito com o mínimo de expressões possível.
No final esse código não foi feito para ser lido. O pobre leitor é inundado com um monte de detalhes que devem ser entendidos antes que os testes façam algum sentido.


Uma estrutura que o livro traz é o conceito dos 3As (Arrange, Act, Assert) em pt-br Construir-Operar-Verificar.

O modelo Triple A é um padrão que diz que todo o teste de unidade deve possuir três etapas: Arrange (Preparar o teste), Act (Rodar o teste) e Assert (Verificar as asserções)




## 5.Linguagem de testes específica ao domínio
Os testes acima mostram a técnica de construção de uma linguagem específica a um domínio para seus testes. Em vez de usar APIs que os programadores utilizam para manipular o sistema, construímos uma série de funções e utilitários que usam tais APIs e que tornam os testes mais convenientes de se escrever e mais fáceis de ler.

## 6.Um padrão duplo
Esta parte trata de diferenças de padrões que podem facilitar a escrita de testes com relação ao código de produção.
Haverão coisas que você fará normalmente em um ambiente de testes mas nunca fará no ambiente de produção, mas isso não envolve questões de limpeza, ou seja, tanto código de teste quanto código de produção ambos devem ser limpos.

No livro ele fala que ele não precisa ser mais eficiente do que o código de produção pois ele roda no ambiente de teste e esses dois ambientes têm requisitos diferentes.





## 7.Uma afirmação por teste
Há uma escola de pensamento que diz que toda função de teste deve ter uma e apenas uma declaração ‘assert‘. A leitura de testes com essa abordagem chegam a uma única conclusão que é rápida e fácil de entender.

Sugestão: Se você acha que fazer isso vai gerar um monte de código duplicado, podemos eliminar a duplicação usando o padrão TEMPLATE METHOD por exemplo. Ou poderíamos criar uma classe de teste separada para testar outras propriedades.

Autor: Eu não tenho medo de colocar mais de uma afirmação em um teste. Acho que a melhor coisa que podemos dizer é que o número de afirmações em um teste deve ser minimizado.

## 8.Um único conceito por teste
[ele dá um exemplo com uma função testando várias coisas ao mesmo tempo.]
Talvez a regra melhor seja testar um único conceito em cada função de teste. Não queremos funções de teste longas que testam coisas diversas, uma após a outra.

Portanto, não são as múltiplas afirmações em cada seção que causam o problema. Em vez disso, é o fato de haver mais de um conceito sendo testado. Portanto, provavelmente a melhor regra é que você deve minimizar o número de afirmações por conceito e testar apenas um conceito por função de teste.



## 9.F.I.R.S.T

A sigla F.I.R.S.T significa, Fast (Rápido), Isolated (Isolado), Repeatable (Repetível), Self-Validating (Auto Validável) and Thorough and Timely (Minucioso e Objetivo). 

A ideia é que comecemos a pensar nessas características ao criar um teste:

Fast: Os testes unitários devem ser rápidos, caso contrário serão um enorme gargalo no desenvolvimento da sua aplicação.

Espera-se que em aplicações maiores, tenhamos milhares de testes. Agora imagine uma aplicação que contém 3000 testes e que cada teste leva 1 segundo para completar sua execução. Serão necessários 50 minutos para finalizar a suíte de testes. Por esse motivo, o ideal é que um teste seja executado em apenas alguns milissegundos.

Uma das causas de lentidão nos testes é a dependência de coisas externas como bancos de dados, arquivos e aplicações externas. Eles levam muito tempo para entregar algum resultado. Para criar essas dependências você pode usar mock em seus testes.

Independent: Seus testes devem ser capazes de se validar sozinhos, sem depender do resultado ou estado de um teste anterior. Isso garante que cada teste seja executado individualmente e que o seu resultado só interfira no cenário esperado.

Se seu teste depende de algum pre processamento de algum dado, estes dados devem ser processados na configuração do teste e restaurados após a sua execução para não afetar os testes que serão executados depois.

Repeatable: Os testes devem ser capazes de ser executados repetidas vezes em qualquer ambiente sem variação dos seus resultados. Por esse motivo, devemos remover as dependências externas como acesso a banco de dados, ambiente ou rede, seu teste unitário deve depender apenas do código para se resolver. Esse cuidado garante que o teste só falhe por causa de algum erro no código ou na configuração do teste e não por algum problema externo.

Self-Validating: Os testes devem ter uma saída booleana, obtenham ou não êxito.Eles devem ser capazes de validar a si mesmos, interpretando os resultados para ver se é o esperado ou não sem uma intervenção manual.

Timely: Os testes precisam ser escritos em tempo hábil. Os testes unitários devem ser escritos antes do código de produção que os faz passar. Se você escrever testes após o código de produção, poderá achar o código de produção difícil de testar. E ele provavelmente precisará de ser refatorado antes de passar em todos os testes.

## 10.Conclusão
Se deixar os testes se degradarem, seu código também irá. Mantenha limpos os seus testes.
