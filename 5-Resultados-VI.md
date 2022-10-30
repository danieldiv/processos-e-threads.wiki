<div align="justify">

Devido a semelhança no resultado das classes encontradas, as imagens não serão apresentadas nesta página. A analize do tempo agora esta mais detalhada, sendo possivel observar o tempo de chaveamento de processos quando se utiliza threads. A forma como se analiza as intercessões foi otimizada.

> A analize dos tempos abaixo ainda não se utiliza uma memória primaria.

# Politicas

## Roudin Robin (FIFO)

### Tempo

| Leitura  | Escalonamento | Processamento | Chaveamento | Intercessoes |
| -------- | ------------- | ------------- | ----------- | ------------ |
| 0.001677 | 0.021660      | 0.017431      | 0.000000    | 0.004230     |
| 0.001124 | 0.024302      | 0.019702      | 0.000000    | 0.004600     |
| 0.001065 | 0.018308      | 0.14795       | 0.000000    | 0.003513     |
| 0.001022 | 0.018629      | 0.015128      | 0.000000    | 0.003500     |
| 0.001010 | 0.021052      | 0.017345      | 0.000000    | 0.003707     |
| 0.002337 | 0.024155      | 0.019612      | 0.000000    | 0.004544     |
| 0.001018 | 0.023310      | 0.018745      | 0.000000    | 0.004565     |
| 0.001213 | 0.020694      | 0.017011      | 0.000000    | 0.003683     |
| 0.001003 | 0.020733      | 0.016897      | 0.000000    | 0.003836     |
| 0.001741 | 0.020259      | 0.016391      | 0.000000    | 0.003868     |

## Menor job primeiro

### Tempo

| Leitura  | Escalonamento | Processamento | Chaveamento | Intercessoes |
| -------- | ------------- | ------------- | ----------- | ------------ |
| 0.001677 | 0.036002      | 0.013426      | 0.012478    | 0.010098     |
| 0.001124 | 0.044847      | 0.023115      | 0.011396    | 0.010336     |
| 0.001065 | 0.049740      | 0.021784      | 0.015524    | 0.012432     |
| 0.001022 | 0.080642      | 0.05077       | 0.018236    | 0.011629     |
| 0.001010 | 0.064700      | 0.019994      | 0.033449    | 0.011258     |
| 0.002337 | 0.073229      | 0.040608      | 0.020716    | 0.011905     |
| 0.001018 | 0.068942      | 0.020794      | 0.016463    | 0.031686     |
| 0.001213 | 0.047122      | 0.024864      | 0.011415    | 0.010843     |
| 0.001003 | 0.055673      | 0.015997      | 0.027493    | 0.012184     |
| 0.001741 | 0.070981      | 0.047547      | 0.012219    | 0.011215     |

## Maior job primeiro

### Tempo

| Leitura  | Escalonamento | Processamento | Chaveamento | Intercessoes |
| -------- | ------------- | ------------- | ----------- | ------------ |
| 0.001677 | 0.068708      | 0.045339      | 0.013844    | 0.009525     |
| 0.001124 | 0.035941      | 0.014188      | 0.011324    | 0.010429     |
| 0.001065 | 0.036337      | 0.013107      | 0.011963    | 0.011267     |
| 0.001022 | 0.039926      | 0.014840      | 0.012743    | 0.012343     |
| 0.001010 | 0.050762      | 0.025662      | 0.012399    | 0.012701     |
| 0.002337 | 0.073469      | 0.039066      | 0.019919    | 0.014484     |
| 0.001018 | 0.081707      | 0.018390      | 0.008330    | 0.071647     |
| 0.001213 | 0.061081      | 0.040117      | 0.010930    | 0.010034     |
| 0.001003 | 0.040082      | 0.018714      | 0.011372    | 0.009996     |
| 0.001741 | 0.075458      | 0.055847      | 0.009988    | 0.009624     |

## Analize da média dos tempos

- O gráfico abaixo foi gerado utilizando a formula da [Página 4](https://github.com/danieldiv/processos-e-threads/wiki/4-Resultados-V) para apresentar os dados entre `0` e `1`.

![Scrennshot](imgs/grafico-tempo-normalizado-3.png "grafico tempo fifo 1")

> (Gráfico 3)

### Tempo de leitura

- Como agora já se utiliza **thread** e algoritimos mais complexos, o tempo de leitura é o que gera menos impacto no tempo de execução.

### Tempo do escalonamento

- O tempo de escalonamento é o tempo total gasto para realizar todas as operacoes, sendo elas, **processamento**, **chaveamento** e **intercessoes**. Das `3` politicas analizadas, a `Fifo` não utiliza threads, logo a sua execução é mais simples, o que reduz em aproximadamente **50%** do tempo em relação as outras `2`.

> Provavelmente pelo pouca quantidade de dados, ao se utilizar a politica `Maior job primeiro`, a sua execução foi mais rápida em relação a politica `Menor job primeiro`.

### Tempo do processamento

- Como o tempo de processamento é obtido por (escalonamento - chaveamento - intercessoes), ele apresentou um resultado bastante similiar para as `3` politicas.

### Tempo de chaveamento

- Quando se faz chavemento de processos nas threads, o tempo de intercessão é contabilizado junto, portanto foi retirado do tempo de chaveamento para uma analize mais precisa. O tempo de chaveamento na politica `Fifo` esta em `0` pois nela não se utiliza **threads**. Assim como no escalonamento, no chaveamento o tempo da politica `Maior job primeiro` também apresentou uma redução em relação ao `Menor job primeiro`.

### Tempo das intercessões

- Pela complexidade ao se utilizar **threads** as politicas `Menor job primeiro` e `Maior job primeiro` gastam mais tempo em relação a politica `Fifo` ao fazerem **intercessões**.

</div>
