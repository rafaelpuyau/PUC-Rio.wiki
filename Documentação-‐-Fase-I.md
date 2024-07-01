# Welcome to the PUC-Rio - Sprint III - wiki!

## Engenharia de Dados

### Author: Rafael Puyau
### Data: 12/07/2024

#### Fase I - ETL

O conjunto de dados foi, inicialmente, obtido no [kaggle](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset), uma fonte reconhecida por disponibilizar conjuntos de dados de alta qualidade para projetos de machine learning, data science e data engineering. Isso garante a confiabilidade e a integridade dos dados utilizados nesta sprint. 

Para este trabalho, em específico, e para demonstrar um processo, mínimo de ETL, optei por usar o dataset que já se encontra nesse repositório, fazendo a carga do mesmo através da _raw url_ que o Github disponibiliza. 

Abaixo estão os passos comentados para o processo de **ETL**:

1. Importação da biblioteca Pandas
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/0eafb8f4-ffb0-4874-995e-32ab562405ca)

2. Mensagem para indicar o início do processo
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/0067f2eb-f36b-4c43-9355-3a90b333e19a)

3. Carregamento do dataset para um dataframe _pandas_ com `pd.read_csv` e em seguida a conversão para um dataframe _pyspark_ com `spark.createDataFrame`
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/8a3e8976-73da-43cc-8b5b-deb263e3bc65)

4. Salvando o conjunto de dados no _databricks file system_ e convertendo-o para o formato `parquet`
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/fff1d874-045c-45cd-bfd1-ab02da634939)

5. Criação de uma tabela temporária para o uso de comandos SQL
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/18985457-e182-4529-a98f-2bd158e78cc6)

6. Mensagem que informa o encerrmento desta etapa
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/40313cfb-9070-427e-ad59-96ca2feaefe8)


