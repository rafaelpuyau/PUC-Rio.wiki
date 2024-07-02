# Welcome to the PUC-Rio - Sprint III - wiki!

## Engenharia de Dados

### Author: Rafael Puyau
### Data: 12/07/2024

#### Fase I - Pré-processamento e Queries

Após o processo de ETL, o conjunto de dados se encontra no ambiente de _cloud_ do *Databricks*. Antes de responder as perguntas, explorei e analisei o dataset para conhecer um pouco mais sobre os dados. 

Esta fase ocorreu na camada `silver` do meu `pipeline de dados`. 
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/6717b7a4-59b6-4d15-896a-24bf568a0ad3)

##### Pré-processamento

A análise e o pré-processamento foram realizados em `PySpark`.

1. Importação das funções do `PySpark`
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/e4091f45-709a-428f-b83e-3f839f682465)

2. Verificando o shape do conjunto de dados
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/62367a01-1e01-4675-ba19-cc621d4f2f34)

3. Coletando informações
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/9b8d21e5-e5e2-4799-a9d0-9dc798953e99)

3.1 A diferença entre os métodos `describe`e `summary` é que neste segundo, são apresentados os _quartis_.
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/63945728-7ac8-4a55-b868-d9203ec1420e)

4. Verificação de valores nulos 
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/ffbea951-f15b-4905-926b-08fac4d013d2)

5. Eliminando valores dupliados no conjunto de dados
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/75250a6b-625b-4cde-9b8b-9be44597baf1)


##### Queries

Optei por responder as 10 questões, tanto em `SQL` quanto em `PySpark` usando, neste caso, os _dataframes_.