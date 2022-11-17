<div align="justify">

## Etapa I

- Na etapa I é trabalhado a tokenização e mapeamento do arquivo `D`, fazendo a leitura linha a linha do arquivo onde as 4 primeiras colunas irá representar as chaves da hash `itens`, possuindo as linhas onde as chaves aparecem como valores, e a coluna 5 irá reprentar as `classes`.

  - Como as chaves dos itens podem repetir em colunas diferentes, a indexação será feita de forma separada, ou seja, se um item aparece na coluna 1 e 3 com valor 23.4, a chave da hash sera (1,23.4) e (3,23.4) sem os parenteses

- [Exemplo] Ao fazer a leitura das linhas `8, 9 e 10` a tokenização será feita da seguinte maneira

<div>
  <img src="https://github.com/danieldiv/processos-e-threads/blob/main/resource/imgs/linhasD.png" width=35%>
</div>

- Faz a leitura da linha `8` e chama um metodo de tokenização, que irá separar a string em varios tokens utilizando a `,` como separador, cada token será utilizando como chave adicionando a linha `8` em um vetor de valores para cada item. O mesmo processo será realizado na linha `9` e `10`.

- Após o processamento das linhas acima, a hash dos `itens` ficará da seguinte maneira.

  - `1,4.9` -> 8
  - `2,3.1` -> 8
  - `3,1.5` -> 8, 10
  - `4,0.1` -> 8
  - `1,5.7` -> 9
  - `2,3.8` -> 9
  - `3,1.7` -> 9
  - `4,0.3` -> 9
  - `1,5.3` -> 10
  - `2,3.7` -> 10
  - `4,0.2` -> 10

- Já a hash das `classes` será a seguinte
  - `Iris-setosa` -> 8, 9, 10

## Etapa II

- Na etapa II segue um processo bem parecido com a etapa I, com a diferença de que agora será feita a leitura do arquivo `T`, e sua tokenização irá utilizar a linha como chave e as 4 primeiras colunas como valores. A hash utilizada será a `tarefasT`

<div>
  <img src="https://github.com/danieldiv/processos-e-threads/blob/main/resource/imgs/linhasT.png" width=35%>
</div>

- [Exemplo] Ao fazer a leitura das linhas `29, 30 e 31` a hash `tarefasT` ficará da seguinte maneira

  - `29` -> `1,6.8`, `2,2.8`, `3,4.8`, `4,1.4`
  - `30` -> `1,7.2`, `2,3.2`, `3,6.0`, `4,1.8`
  - `31` -> `1,5.4`, `2,3.9`, `3,1.7`, `4,0.4`

- Após o mapeamento da hash é feita a combinação dos valores das `tarefasT` com as chaves dos `itens`, onde inicialmente será feito a seleção apenas dos itens em comum salvando em uma nova hash com os valores removidos, ou seja, caso o valor `3,6.0` não exista na hash `itens`, não tem a necessidade de manter o valor salvo.

- Nesta etapa não foi utilizado a coluna `5`, pois na etapa III será feita a intercessão dos valores das `tarefasT` com os de `itens` e posteriormente com as `classes`, para que seja possivel encontrar as **classes** pertencente as `tarefasT`.

## Etapa III

- Na etapa III é necessário que as etapas I e II estejam concluídas, pois atravez delas sera feita as intercessões das **combinações** realizadas. Para que seja feita a **intercessão** é utilizado `2` vetores, o primeiro representa a `combinação` e o segundo representa as `classes`, nos vetores das **combinações** pode acontecer de exitir mais de uma chave na **combinação**, sendo necessário realizar a **intercessão** primeiro entre as combinações até restar apenas um vetor, para depois testar com as `classes`.

## Etapa IV

- A etapa IV é onde será utilizada a `cache` para que seja possivel armazenar o resultado das `intercessoes` já realizadas. Para o seu funcionamento, primeiro é feita a busca da combinação em cache, caso exista, apenas se utiliza o resultado, caso contrario, é feito o processamento para realizar as intercessoes e encontrar as pontuacoes de cada classe.

- Nesta etapa a modificação feita é para **otimização**, porém não foi possível analizar se houve um ganho de tempo ao se buscar primeiro em cache, pois a quantidade de `dados` utilizados para teste é pequena.

> A politica utilizada até esta etapa é a **Roudin Robin (FIFO)**

## Etapa V

- Antes de começar a falar sobre as duas novas politicas adicionadas, é importante detalhar como esta o funcionamento até agora. Inicialmente se utilizava apenas a politica do tipo `FIFO`, onde após fazer a **leitura**, **normalização** e **combinacao** dos dados, é processada cada combinação realizada de cada processo e apresentado a sua possivel `classe`. Nesta politica ao se executar um processo ele já é finalizado.

> É possivel comparar com uma estrutura em lote, ou seja, o processo é não preemptivo

- As duas novas politicas adicionadas `Menor job primeiro (LJF)` e `Maior job primeiro (BJF)` estão utilizando um modelo semelhante aos pacotes de dados de Internet. Onde os dados não são entregues todos de uma vez, e são enviados varios pequenos pacotes que ao final são combinados em uma informação.

- Trazendo para a logica do `escalonador`, as **combinaçoes** já realizadas para cada processo serão quebradas em varios pacotes, ao se fazer isso é necessario colocar um identificar para falar a qual **processo** o `pacote` pertence. Cada pacote é adicionado em um mapeamento, onde é separado pelo tamanho das combinações em ordem crescente, ou seja, uma combinação menor é mais rapida de fazer intercessoes do que uma combinação maior.

> Ao se utilizar pacotes os processos passam a ser preemptivos e cada pacote será processado separadamente

- Para fazer as politicas funcionarem, foram feitas modificações em quase todo o código, e por consequencia a complexidade do sistema aumentou bastante, o que se fez necessário a utilização de templates para melhor aproveitamento das chamadas das funções. Apesar de estar mais complexo, o ganho de performance é consideravel, o que pode se conferido na pagina [Resultados V](https://github.com/danieldiv/processos-e-threads/wiki/3-Resultados-V).

## Etapa VI

- Nesta etapa será utilizado os pacotes criados na `etapa V`, porém agora a forma como serão processados será diferente, ou seja, serão utilizadas `threads`. A logica da execução das threads esta seguindo o modelo do **produtor e consumidor**.

- Para que fosse possivel utilizar o modelo acima, foi necessario a utilizacao de **2** filas auliares, uma para armazenar os `pacotes` e outra para o `buffer`. A fila de pacotes possui as mesmas informações dos pacotes presentes no mapeamento. E como a fila não ordena os seus valores automaticamente assim como no `set`, ela ira manter o ordem que esta salva no mapeamento, ou seja, do **menor para o maior** ou do **maior para o menor** dependendo da politica escolhida. A fila `buffer` é utilizada para armazenar os valores retirados da fila de `pacotes`, tanto o produtor quando o consumidor utilizam o fila `buffer`.

> Para evitar o acesso não valido dentro da fila, foi utilizado semafores com mutex.

### Funcionamento das Threads

- Na `etapa V` o processamento principal acontecia no `Kernel`, nesta etapa ainda continua sendo, porém com a modificação de que para se chamar o Kernel é necessário passar primeiro pela `Thread`.

- Equanto as threads do `produtor` ficam adicionando os valores retirados dos **pacotes** para dentro do `buffer`, as threads do `consumidor` ficam processando os seus dados, por se utilizar uma fila, ela cresce e decresce, logo, a execução do produtor continua enquando o fila de pacotes possuir dados e o consumidor fica executando até a fila de **pacotes** e **buffer** ficar vazia.

- Como a fila possui a logica de primeiro a entrar primeiro a sair, o consumidor processa o primeiro dado a entrar na fila. Por estar em threads, pode acontecer da cache não ser preenchida a tempo para que possa ser consultada, logo, é provavél que o tempo de intercessão sejá maior.

> Foi utilizada uma quantidade de `3` threads para o produtor e consumidor

### Memoria auxiliar

- Para tentar simular uma memoria auxiliar é necessário que as threads estejam funcionando, pois sera feita algumas modificações no `kernel` e em `mythread`.

- As modificações no `kernel` serão feitas onde faz a verificação de um processo envolvendo cache e intercessões quando necessario. Agora toda essa execução é feita em partes, com check da **cache, dados e classe**, e para cada uma das três é verificado o tempo de `QUANTUN` que para fazer os testes foi de 30 microssegundos. Caso o tempo seja maior do que o `QUANTUN` é retornado para a trhead que a chamou e em `mythread` é colocado o processo novamente na fila de execução quando necessario.

- Os possiveis problemas que poderia ter quando um processo que ja inicializou a verificação de cache e dados seria a repetição das verificações, portanto é utilizado uma struct `content_processo` para armazenar até qual verificação foi realizada para quando retornar o seu processamento seja possivel continuar de onde parou.

> Como o tempo é muito rápido, cada uma das `3` verificações inicia e finaliza, so após é verificado se passou ou não o tempo de `QUANTUN`.

</div>
