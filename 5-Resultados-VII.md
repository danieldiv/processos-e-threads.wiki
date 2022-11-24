## Analize de tempo utilizando 100 valores para calcular a média de cada entrada da thread

- A quantidade de thread `1` representada `1` thread para o **produtor** e outra para o **consumidor**. O máximo de threads utilizadas foi de `200`, ou seja, `100` para o **produtor** e `100` para o **consumidor**

### Dados colentados utilizando ambiente do git

| Threads | Leitura  | Escalonamento | Processamento | Chaveamento | Intercessoes |
| ------- | -------- | ------------- | ------------- | ----------- | ------------ |
| 1       | 0.000976 | 0.012899      | 0.002453      | 0.008217    | 0.002229     |
| 2       | 0.000997 | 0.014967      | 0.002792      | 0.009565    | 0.002610     |
| 3       | 0.001116 | 0.014208      | 0.002528      | 0.009163    | 0.002517     |
| 4       | 0.000595 | 0.014767      | 0.002506      | 0.009880    | 0.002381     |
| 5       | 0.000850 | 0.013516      | 0.002316      | 0.008622    | 0.002578     |
| 6       | 0.000675 | 0.010156      | 0.002396      | 0.005698    | 0.002062     |
| 7       | 0.000774 | 0.010961      | 0.002206      | 0.006761    | 0.001995     |
| 8       | 0.000590 | 0.010783      | 0.002395      | 0.006256    | 0.002132     |
| 9       | 0.000651 | 0.010643      | 0.002282      | 0.006373    | 0.001988     |
| 10      | 0.000651 | 0.010761      | 0.002394      | 0.006362    | 0.002006     |
| 15      | 0.001148 | 0.010442      | 0.002210      | 0.006125    | 0.002107     |
| 20      | 0.000597 | 0.010294      | 0.002284      | 0.006006    | 0.002004     |
| 30      | 0.000638 | 0.011177      | 0.002184      | 0.006828    | 0.002165     |
| 50      | 0.000829 | 0.014451      | 0.002393      | 0.009595    | 0.002463     |
| 100     | 0.000986 | 0.016806      | 0.002285      | 0.011797    | 0.002725     |
| 200     | 0.000640 | 0.023540      | 0.002412      | 0.017989    | 0.003139     |

### Dados colentados utilizando notebook linux ubuntu

- i7 2GHz 4 nucleos, 6GB RAM

| Threads | Leitura  | Escalonamento | Processamento | Chaveamento | Intercessoes |
| ------- | -------- | ------------- | ------------- | ----------- | ------------ |
| 1       | 0.000656 | 0.010482      | 0.002467      | 0.005429    | 0.002586     |
| 2       | 0.001046 | 0.012348      | 0.002473      | 0.006967    | 0.002909     |
| 3       | 0.000636 | 0.012709      | 0.002418      | 0.007258    | 0.003033     |
| 4       | 0.000641 | 0.012987      | 0.002408      | 0.007485    | 0.003094     |
| 5       | 0.001378 | 0.014505      | 0.002611      | 0.008909    | 0.002985     |
| 6       | 0.000623 | 0.014961      | 0.002427      | 0.009612    | 0.002922     |
| 7       | 0.000672 | 0.016373      | 0.002487      | 0.010983    | 0.002904     |
| 8       | 0.000628 | 0.015903      | 0.002459      | 0.010535    | 0.002908     |
| 9       | 0.000644 | 0.017419      | 0.002511      | 0.011999    | 0.002909     |
| 10      | 0.000670 | 0.017453      | 0.002448      | 0.012047    | 0.002958     |
| 15      | 0.000972 | 0.014007      | 0.002476      | 0.008716    | 0.002815     |
| 20      | 0.000658 | 0.012819      | 0.002515      | 0.007485    | 0.002819     |
| 30      | 0.000629 | 0.012693      | 0.002508      | 0.007409    | 0.002775     |
| 50      | 0.000633 | 0.014296      | 0.002527      | 0.008871    | 0.002897     |
| 100     | 0.000626 | 0.017062      | 0.002569      | 0.011464    | 0.003029     |
| 200     | 0.000628 | 0.024151      | 0.002653      | 0.017829    | 0.003669     |

### Analise pelo gráfico (ambiente: Git)

- A média dos tempos foi realizado no ambiente disponibilizado pelo git.

- A analise é possivel fazer em `3 partes`, a primeira é quando se utiliza poucas **_threads_** e vai aumentando a sua quantidade, que até `5` **_threads_** começa a ter uma redução em relação as anteriores porém é mais lento do que se utilizar apenas uma thread.

- Entre `6` e `20` **_threads_** é possível observar o ganho que se tem ao se utilizar multiprogramação, com `30` **_threads_** ainda possui um ganho significativo porém menor do que o seu anterior.

- A partir de `30`, colocar mais **_threads_** aumenta o tempo de chaveamento, não possuindo vantagens ter muitas **_threads_** para o sistema de classificação com `50` dados para classificar.

> Se fizer uma média entre 6 e 20 threads, a quantidade de threads ideal seria de 13 threads.

- Como a codificação esta utilizando template, é necessário limpar os dados do build antes de compilar, porém, quando se compila a primeira vez pode ter alterações nos resultados, como o tempo de leitura, que é mais rápido em relação aos demais e em alguns casos ele passa a ter um custo muito alto.

- Portanto foi feito o **clean** dos dados, a **compilação** e depois a sua **execução**.

### Analise pelo gráfico (ambiente: Notebook)

- A primeira diferença que é possivel observar é que agora utilizar apenas `1` thread é mais rapido, a medida que vai aumentando a quantidade de threads, o tempo de chaveamento também aumenta, entre `15` e `30` tem um redução do chaveamento mas a partir de `30` aumentar as threads irá novamente aumentar o tempo de chaveamento.

> O tempo de escalonamento é a soma de processamento, chaveamento e intercessoes

### Gráfico gerado a partir dos dados compilados pelo ambiente do git

![Scrennshot](imgs/grafico-tempo-normalizado-6.png "grafico tempo normalizado 6")

### Gráfico gerado a partir dos dados compilados pelo notebook

![Scrennshot](imgs/grafico-tempo-normalizado-7.png "grafico tempo normalizado 7")
