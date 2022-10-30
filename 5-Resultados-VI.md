<div align="justify">

Devido a semelhança no resultado das classes encontradas, as imagens não serão apresentadas nesta página. A analize do tempo agora esta mais detalhada, sendo possivel observar o tempo de chaveamento de processos quando se utiliza threads. A forma como se analiza as intercessões foi otimizada.

> A analize dos tempos abaixo ainda não se utiliza uma memória primaria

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

<!-- - No gráfico abaixo é possivel analizar a média dos tempos encontrados acima. Como o tempo foi dado em segundos e esta abaixo de zero, inicialmente foi multiplicado todos os valores por `1000` para ficar em um intervalo maior ou igual a zero, em seguida é feito o desvio padrão e também multiplicado por `1000` para manter o mesmo padrão. Após aplicar a normalização o resultado apresentou valores negativos, para corrigir foi somado `1` em cada valor do resultado. -->

![Scrennshot](imgs/grafico-tempo-normalizado-3.png "grafico tempo fifo 1")

### Tempo de leitura

<!-- - O tempo de leitura é separado do escalonador, portanto a média dos `10` tempos foi repassada para todas as politicas, sendo também possivel analizar valores iguais no tempo normalizado. -->

### Tempo das intercessões

<!-- - Apesar do tempo de **intercessões** analizado estar abaixo de `0`, apos fazer a normalização é possivel observar que ao se utilizar a politica `Fifo` no escalonador ela gasta mais do que o dobro se comparado com a politica `Menor job primeiro`. O tempo do `Maior job primeiro` esta um pouco abaixo em relação ao `Menor job primeiro`, o que deve ter sido causado pela pouca quantidade de dados processados. Já ao analizar o tempo de **processamento**, a politica `Menor job primeiro` passa pouco tempo fazendo processamento, o que faz sentido, já que ela passa mais tempo fazendo intercessões em comparação com `Maior job primeiro`.

> Para o funcionamento das politicas `Menor job primeiro` e `Maior job primeiro` é necessario a utilização de pacotes, o que aumenta a complexidade e o processamento, porém o ganho ao se utilizar os dados organizados é bastante visivél. -->

</div>
