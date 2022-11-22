## Analize de tempo utilizando 100 valores para calcular a média de cada entrada da thread

- A quantidade de thread `1` representada `1` thread para o **produtor** e outra para o **consumidor**. O máximo de threads utilizadas foi de `200`, ou seja, `100` para o **produtor** e `100` para o **consumidor**

| Threads | Leitura  | Escalonamento | Processamento | Chaveamento | Intercessoes |
| ------- | -------- | ------------- | ------------- | ----------- | ------------ |
| 1       | 0.000669 | 0.011346      | 0.002320      | 0.006659    | 0.002367     |
| 2       | 0.003695 | 0.013264      | 0.002251      | 0.008623    | 0.002390     |
| 3       | 0.001805 | 0.016401      | 0.002602      | 0.010922    | 0.002877     |
| 4       | 0.000854 | 0.015516      | 0.002461      | 0.010505    | 0.002550     |
| 5       | 0.000928 | 0.013583      | 0.002936      | 0.008282    | 0.002366     |
| 6       | 0.001397 | 0.012765      | 0.002228      | 0.008292    | 0.002245     |
| 7       | 0.000948 | 0.012290      | 0.002340      | 0.007613    | 0.002337     |
| 8       | 0.000594 | 0.012829      | 0.002409      | 0.008257    | 0.002163     |
| 9       | 0.000999 | 0.010240      | 0.002206      | 0.005863    | 0.002170     |
| 10      | 0.005415 | 0.010558      | 0.002386      | 0.006015    | 0.002156     |
| 15      | 0.001531 | 0.013087      | 0.002592      | 0.007982    | 0.002513     |
| 20      | 0.000943 | 0.012452      | 0.002324      | 0.007808    | 0.002320     |
| 30      | 0.001189 | 0.014100      | 0.002367      | 0.009253    | 0.002480     |
| 50      | 0.000957 | 0.016691      | 0.002624      | 0.011306    | 0.002761     |
| 100     | 0.000980 | 0.023888      | 0.003025      | 0.017222    | 0.003641     |

### Analise pelo gráfico

- A média dos tempos foi realizado no ambiente disponibilizado pelo git, e nele a utilização de 9 threads apresentou o melhor resultado em comparacao com as demais.

- A medida que a quantidade de threads vai aumentando o gasto em chaveamento também aumenta até atingir 3 threads, depois ela começa a reduzir até chegar em 9 threads, valores acima de 9 threads o custo do escalonador passa a maior parte do tempo fazendo chaveamento.

> O tempo de escalonamento é a soma de processamento, chaveamento e intercessoes

> O tempo de leitura não está junto com o tempo de escalonamento, e em alguns casos o tempo de leitura é muito alto, sendo que não foi possível indentificar o motivo dessa ocorrência.

![Scrennshot](imgs/grafico-tempo-normalizado-5.png "grafico tempo normalizado 4")
