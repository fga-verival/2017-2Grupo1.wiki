# Guia de Boas Práticas
Um caso de teste é um conjunto de condições e variáveis que, quando satisfeitas, conseguem verificar se uma funcionalidade foi implementada com sucesso.

Escrever um bom caso de teste pode se tornar uma tarefa difícil. Ele necessita ser bem escrito, sucinto, não ambíguo entre várias outras coisas. É necessário que após ler uma caso de teste, o seu executor consiga chegar facilmente a conclusão de que ele passou com sucesso ou não.

O Jake Bartlett, do blog testlodge tem algumas boas dicas de como escrever um bom caso de teste:

## Use um bom título
Um bom título é o primeiro passo para fazer um bom caso de teste. É por onde a pessoa que vai executá-lo vai começar. Um título que remeta bem a funcionalidade ajudará o testador  a localizar-se no sistema. Por exemplo, se você irá testar o cadastro de usuário do seu sistema, um título como “Cadastro de usuário” pode ser uma boa pedida.

## Use uma boa descrição
Uma descrição que realmente oriente o testador é de suma importância no caso de teste. Falar da funcionalidade, explicar o ambiente de teste, os dados que tem que ser utilizados, precondições, pós-condições e qualquer outro dado que possa ser relevante deve ser colocado na descrição.

## Adicionar precondições e premissas
Qualquer coisa que você está assumindo na hora em que o caso de teste está sendo criado deve ser explicitada. Precondições também devem ser colocadas. Informações como em qual página o teste deve começar a ser executado, se o usuário deve estar logado, se existe alguma dependência, qualquer informação que possa ser útil deve ser disponibilizada.

## Passo a passo lacônico
Este é um dos princípios mais importantes. Ser sucinto e claro no passo a passo. Cada passo para execução do teste deve ser o mais simples possível para que não aja ambiguidade. É necessário que seja fácil de ler e que leve direto ao ponto.

## Resultados esperados
E depois que todo o teste foi executado? É preciso saber se o resultado que obteve-se foi o resultado que realmente teria que ocorrer. Escrever como o teste deve reagir ao teste é importante para que o testador, ao final da execução, possa descrever o atual estado do caso de teste.

## Reusabilidade
Um caso de teste que é reusável traz um imenso valor ao time. Poder reutilizá-lo faz com que se economize tempo criando outros casos de teste. Por isso é importante tentar fazer um caso de teste bem feito, muito valor pode ser agregado a equipe.

## Exemplo de um caso de teste ruim:

## Exemplo de um bom caso de teste:

## Referências
<ul>
<li>https://blog.testlodge.com/how-to-write-test-cases-for-software-with-sample/
<li>https://www.guru99.com/test-case.html
</ul>







