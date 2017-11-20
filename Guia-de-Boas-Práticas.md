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

## Rastreamento de Defeitos
Defeitos em um sistema podem ocorrer devido a omissão de informações, ou definições de dados ou comandos. Podem ser de dois tipos - Defeitos do próprio produto ou discordância entre expectativas do cliente/usuário. 

## Categorizando defeitos
A partir de todo o conhecimento adquirido de como escrever um bom caso de teste, é possível e recomendado categorizar os defeitos que foram encontrados, em diferentes tipos com base nos principais problemas que eles abordam. Alguns defeitos abordam problemas de segurança ou no banco de dados, enquanto outros podem ser decorrentes a problemas de funcionalidade ou de Interface de Usuário.

De acordo com “Beginners Guide To Software Testing” classificam-se  os defeitos em 5 categorias :

1. **Defeitos de segurança:** os defeitos de segurança geralmente envolvem manipulação incorreta de dados enviados pelo usuário para o sistema. Esses defeitos são os mais severos e requerem prioridade máxima para uma correção.
Exemplos: Autenticação: Aceitando um nome de usuário / senha inválido. Autorização: Acessibilidade a recursos, sem permissão fornecida.
2. **Qualidade de dados / Defeito no banco de dados**: Ocorrem devido ao manuseio inadequado de dados no banco de dados.
Exemplos: Valores não apagados. Valores incorretos / errados / nulos inseridos no lugar dos valores reais.
3. **Defeitos de Funcionalidade Crítica:** a ocorrência desses erros dificulta a funcionalidade principal da aplicação.
Exemplos: Exceções
4. **Defeitos de Funcionalidade:** esses defeitos afetam a funcionalidade da aplicação.
Exemplos: Botões como Salvar, Excluir, Cancelar não executando as funções pretendidas. Uma funcionalidade ausente (ou) um recurso que não está funcionando da maneira que se espera. Execução contínua de loops.
5. **Defeitos da Interface de Usuário:** São problemas relacionados à Interface de Usuário, e geralmente são considerados menos graves. Exemplos: Erro incorreto / aviso / mensagens de interface do usuário. Erros de ortografia. Problemas de alinhamento.

## Reportando Falha
Uma vez que os casos de teste são desenvolvidos usando as técnicas citadas anteriormente, eles são executados, no qual é quando os erros ocorrem. Depois de todos os defeitos serem propriamente categorizados, é muito importante que esses bugs sejam relatados o mais rápido possível. Desse modo, não é suficiente somente encontrar os defeitos, é muito importante também que os mesmo sejam relatados de forma clara e eficiente para aconteça uma correção apropriada.
Quando documento para reportar os defeitos for redigido, devem ser fornecidos detalhes suficientes ao informar o bug, tendo em mente as pessoas que o usarão - analista de teste, desenvolvedor, gerente de projeto, outros testadores e etc. Isso significa que o relatório que irá ser escrito deve ser conciso, direto e claro. A seguir estão os detalhes que seu relatório deve conter:

- Título
- Identificador (número, ID) 
- Nome da aplicação e versão 
- A função, módulo, recurso, objeto, tela, onde ocorreu o erro.
- O ambiente (OS, navegadores) 
- Tipo do Defeito, Categoria/Severidade/Prioridade 
  * Categoria do Defeito: Segurança, Banco de dados, Funcionalidade , UI 
  * Severidade do Defeito: – Muito Alta, Alta, Médio, Baixa, Muito Baixa
  * Prioridade: Prioridade recomendada para a correção do defeito – P0, P1, P2, P3, P4, P5 (P0-Maior prioridade, P5-Menor 
  Prioridade) 
- Status (Aberto, Pendente, Corrigido, Fechado, reaberto) 
- Nome do caso de teste/numero/identificador 
- Descrição da falha 
- Passo a Passo para a falha
- Resultados Atuais 
- Comentários do Testador

Uma vez que o defeito relatado é corrigido, o responsável pelo teste precisa testar novamente para confirmar a correção. Isso geralmente é feito executando os possíveis cenários onde o erro pode ocorrer. Uma vez que o reteste seja finalizado, o erro pode ser fechado.





## Referências
<ul>
<li>https://blog.testlodge.com/how-to-write-test-cases-for-software-with-sample/
<li>https://www.guru99.com/test-case.html
Beginners Guide To Software Testing - Padmini C - <li>http://www.softwaretestingclass.com/wp-content/uploads/2016/02/Beginner-Guide-To-Software-Testing.pdf
</ul>







