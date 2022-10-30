<div align="justify">

Como na `etapa V` é adicionada duas novas politicas de escalonamento, será apresentado 3 resultados, o primeiro sendo o **Roudin Robin (FIFO)**, o segundo **Menor job primeiro** e por fim **Maior job primeiro**. Devido a mudanças significativas no código o tempo de intercessoes em todas as politicas teve um aumento. O tempo observado esta em segundos.

> A leitura dos arquivos `D` e `T` ocorrem apenas uma vez na execução do código, portanto para analizar o tempo de leitura se fez necessário executar a aplicação **10** vezes.

# Politicas

## Roudin Robin (FIFO)

![Scrennshot](imgs/res-f-1.png "grafico tempo fifo 1")
![Scrennshot](imgs/res-f-2.png "grafico tempo fifo 2")

### Tempo

| Leitura  | Intercessoes | Processamento |
| -------- | ------------ | ------------- |
| 0.001677 | 0.014766     | 0.001455      |
| 0.045255 | 0.017681     | 0.00992       |
| 0.001584 | 0.017097     | 0.000987      |
| 0.002061 | 0.018272     | 0.001156      |
| 0.002507 | 0.113028     | 0.00387       |
| 0.000936 | 0.057011     | 0.003493      |
| 0.001944 | 0.018119     | 0.001237      |
| 0.000986 | 0.017937     | 0.001336      |
| 0.001720 | 0.015757     | 0.001145      |
| 0.001811 | 0.016857     | 0.001345      |

## Menor job primeiro

![Scrennshot](imgs/res-ljf-1.png "grafico tempo ljf 1")
![Scrennshot](imgs/res-ljf-2.png "grafico tempo ljf 2")

### Tempo

| Leitura  | Intercessoes | Processamento |
| -------- | ------------ | ------------- |
| 0.001677 | 0.017371     | 0.001134      |
| 0.045255 | 0.016596     | 0.001095      |
| 0.001584 | 0.034119     | 0.002900      |
| 0.002061 | 0.017659     | 0.001496      |
| 0.002507 | 0.017601     | 0.001768      |
| 0.000936 | 0.018937     | 0.001191      |
| 0.001944 | 0.015855     | 0.001030      |
| 0.000986 | 0.053288     | 0.001270      |
| 0.001720 | 0.016963     | 0.001215      |
| 0.001811 | 0.016866     | 0.001580      |

## Maior job primeiro

![Scrennshot](imgs/res-bjf1.png "grafico tempo bjf 1")
![Scrennshot](imgs/res-bjf2.png "grafico tempo bjf 2")

### Tempo

| Leitura  | Intercessoes | Processamento |
| -------- | ------------ | ------------- |
| 0.001677 | 0.016798     | 0.001421      |
| 0.045255 | 0.039520     | 0.002831      |
| 0.001584 | 0.018674     | 0.001198      |
| 0.002061 | 0.020440     | 0.001816      |
| 0.002507 | 0.018529     | 0.001472      |
| 0.000936 | 0.017781     | 0.001166      |
| 0.001944 | 0.016836     | 0.001277      |
| 0.000986 | 0.016176     | 0.001129      |
| 0.001720 | 0.016481     | 0.001270      |
| 0.001811 | 0.017046     | 0.001174      |

## Analize da média dos tempos

- No gráfico abaixo é possivel analizar a média dos tempos encontrados acima. Como o tempo foi dado em segundos e esta abaixo de zero, inicialmente foi multiplicado todos os valores por `1000` para ficar em um intervalo maior ou igual a zero.

- Para normalizar os dados se utilizou da formula [(X - min(X)) / (max(X) - min(X))](https://stats.stackexchange.com/a/70554). Onde o `X` representa o valor a ser normalizado, `min(X)` o menor valor da amostra e `max(X)` o maior valor da amostra.

- Apos a normalização o valor `X` fica em um intervalor entre **0** e **1**. Como alguns valores ficaram bem proximos de 0, foi somado `+1` para uma melhor visualização. Até esta etapa o sistema passa a maior parte do tempo fazendo intercessões.

> Este gráfico apresenta com mais precisão o consumo de tempo das `3` observações.

<!-- , em seguida é feito o desvio padrão e também multiplicado por `1000` para manter o mesmo padrão. Após aplicar a normalização o resultado apresentou valores negativos, para corrigir foi somado `1` em cada valor do resultado. -->

![Scrennshot](imgs/grafico-tempo-normalizado-1.png "grafico tempo fifo 1")

> (Grafico 1) Analize feita utilizando todos os valores para normalizar

### Tempo de leitura

- O tempo de leitura é separado do escalonador, portanto a média dos `10` tempos foi repassada para todas as politicas, sendo também possivel analizar valores iguais no tempo normalizado.

## Analize da média dos tempos (separados)

- Como no **Gráfico 1** não é possivel analizar com mais detalhes cada uma das `3` observações, foi feito um gráfico separado para que isso fosse possivel, que pode ser conferido no **gráfico 2**.

- Para analizar

![Scrennshot](imgs/grafico-tempo-normalizado-1-b.png "grafico tempo fifo 2")

> (Grafico 2) Dados da Leitura, Intercessoes e Processamentos analizados separadamente.

### Tempo das intercessões

- Apesar do tempo de **intercessões** analizado estar abaixo de `0`, apos fazer a normalização é possivel observar que ao se utilizar a politica `Fifo` no escalonador ela gasta mais do que o dobro se comparado com a politica `Menor job primeiro`. O tempo do `Maior job primeiro` esta um pouco abaixo em relação ao `Menor job primeiro`, o que deve ter sido causado pela pouca quantidade de dados processados. Já ao analizar o tempo de **processamento**, a politica `Menor job primeiro` passa pouco tempo fazendo processamento, o que faz sentido, já que ela passa mais tempo fazendo intercessões em comparação com `Maior job primeiro`.

> Para o funcionamento das politicas `Menor job primeiro` e `Maior job primeiro` é necessario a utilização de pacotes, o que aumenta a complexidade e o processamento, porém o ganho ao se utilizar os dados organizados é bastante visivél.

</div>
