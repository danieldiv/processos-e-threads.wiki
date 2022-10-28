<div align="justify">

Como na `etapa V` é adicionada duas novas politicas de escalonamento, será apresentado 3 resultados, o primeiro sendo o **Roudin Robin (FIFO)**, o segundo **Menor job primeiro** e por fim **Maior job primeiro**. Devido a mudanças significativas no código o tempo de intercessoes em todas as politicas teve um aumento.

# Politicas

## Roudin Robin (FIFO)

![Scrennshot](imgs/res-f-1.png "grafico tempo fifo 1")
![Scrennshot](imgs/res-f-2.png "grafico tempo fifo 2")

### Tempo

<!-- - Teste realizado utilizando uma media de 10 tempos analisados, é possível observar que o tempo de intercessões é o mais custoso.

> Os teste foram realizados pelo WSL no Windows 10

- Os tempos em (segundos) podem ser encontrados na tabela abaixo
  - O tempo de processamento é obtido pelo tempo total do escalonador menos o tempo de intercessões

| Leitura  | Processamento | Intercessoes |
| -------- | ------------- | ------------ |
| 0.000913 | 0.001085      | 0.015248     |
| 0.001511 | 0.001584      | 0.017770     |
| 0.001023 | 0.001095      | 0.016272     |
| 0.000939 | 0.000982      | 0.016569     |
| 0.000939 | 0.000982      | 0.016569     |
| 0.000941 | 0.001118      | 0.014415     |
| 0.000956 | 0.000993      | 0.016802     |
| 0.001823 | 0.001989      | 0.016054     |
| 0.000996 | 0.001080      | 0.014514     |
| 0.000947 | 0.000985      | 0.016693     | -->

## Menor job primeiro

![Scrennshot](imgs/res-ljf-1.png "grafico tempo ljf 1")
![Scrennshot](imgs/res-ljf-2.png "grafico tempo ljf 2")

<!--
### Tempo

<!-- - Teste realizado utilizando uma media de 10 tempos analisados, é possível observar que o tempo de intercessões é o mais custoso.

> Os teste foram realizados pelo WSL no Windows 10

- Os tempos em (segundos) podem ser encontrados na tabela abaixo
  - O tempo de processamento é obtido pelo tempo total do escalonador menos o tempo de intercessões

| Leitura  | Processamento | Intercessoes |
| -------- | ------------- | ------------ |
| 0.000913 | 0.001085      | 0.015248     |
| 0.001511 | 0.001584      | 0.017770     |
| 0.001023 | 0.001095      | 0.016272     |
| 0.000939 | 0.000982      | 0.016569     |
| 0.000941 | 0.001118      | 0.014415     |
| 0.000956 | 0.000993      | 0.016802     |
| 0.001823 | 0.001989      | 0.016054     |
| 0.000996 | 0.001080      | 0.014514     |
| 0.000947 | 0.000985      | 0.016693     |
| 0.001465 | 0.001158      | 0.017491     | -->

## Maior job primeiro

![Scrennshot](imgs/res-big-job-first-1.png "grafico tempo bjf 1")
![Scrennshot](imgs/res-big-job-first-2.png "grafico tempo bjf 2")

### Tempo

<!-- - Teste realizado utilizando uma media de 10 tempos analisados, é possível observar que o tempo de intercessões é o mais custoso.

> Os teste foram realizados pelo WSL no Windows 10

- Os tempos em (segundos) podem ser encontrados na tabela abaixo
  - O tempo de processamento é obtido pelo tempo total do escalonador menos o tempo de intercessões

| Leitura  | Processamento | Intercessoes |
| -------- | ------------- | ------------ |
| 0.000913 | 0.001085      | 0.015248     |
| 0.001511 | 0.001584      | 0.017770     |
| 0.001023 | 0.001095      | 0.016272     |
| 0.000939 | 0.000982      | 0.016569     |
| 0.000941 | 0.001118      | 0.014415     |
| 0.000956 | 0.000993      | 0.016802     |
| 0.001823 | 0.001989      | 0.016054     |
| 0.000996 | 0.001080      | 0.014514     |
| 0.000947 | 0.000985      | 0.016693     |
| 0.001465 | 0.001158      | 0.017491     | -->

</div>
