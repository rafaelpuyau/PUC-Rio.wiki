# Welcome to the PUC-Rio - Sprint III - wiki!

## Engenharia de Dados

### Author: Rafael Puyau
### Data: 12/07/2024

#### Fase II - Pré-processamento e Queries

Após o processo de ETL, o conjunto de dados se encontra no ambiente de _cloud_ do **Databricks**. Antes de responder as perguntas, explorei e analisei o dataset para conhecer um pouco mais sobre os dados. 

Esta fase ocorreu na camada `silver` do meu `pipeline de dados`. 
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/6717b7a4-59b6-4d15-896a-24bf568a0ad3)

##### Pré-processamento

A primeira etapa foi realizar o profiling do conjunto de dados, usando os recursos do próprio **Databricks**. 
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/ecc94f7c-8d5e-4548-8386-606ff1288ecb)
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/880aaf03-6ab3-436b-a0c8-96e3532add6d)
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/da4ae91d-81c6-4a0c-bc45-089d079b248d)

A análise e o pré-processamento foram realizados em `PySpark`.

1. Importação das funções do `PySpark`
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/e4091f45-709a-428f-b83e-3f839f682465)

2. Verificando o shape do conjunto de dados
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/62367a01-1e01-4675-ba19-cc621d4f2f34)

3. Coletando informações
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/9b8d21e5-e5e2-4799-a9d0-9dc798953e99)
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/63945728-7ac8-4a55-b868-d9203ec1420e)
A diferença entre os métodos `describe`e `summary` é que neste segundo, são apresentados os _quartis_ e assim conseguimos visualizar e entender a distribuição dos dados.

4. Verificação de valores nulos 
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/ffbea951-f15b-4905-926b-08fac4d013d2)
O conjunto de dados não apresenta nenhum valor nulo, o que é muito bom! A qualidade de dados, para os modelos de **Machine Learning** é muito importante!

VALE LEMBRAR

    "Entra lixo, sai lixo"

5. Eliminando valores duplicados no conjunto de dados
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/75250a6b-625b-4cde-9b8b-9be44597baf1)
Neste conjunto de dados havia 723 observações duplicadas. Para que não tenha um problema no algoritmo de machine learning, gerando um vício no mesmo, essas observações duplicadas foram removidas. Esta redução do conjunto de dados em  70,53% poderá impactar o treinamento do modelo não deixando uma acurácia muito alta. 
No dia-a-dia, seria necessário buscar mais dados para melhorar a performance do modelo bem como sua acurácia. A engenharia de dados poderá coletar mais dados de outras fontes e juntar essas bases ao longo do pipeline de dados.

6. Transformação de valores numéricos em categóricos e criando uma nova coluna `descritive_sex`
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/0180b11c-6096-4c7c-8f1e-1db45ef9193e)

7. Transformação de valores numéricos em categóricos na coluna `target`
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/cf6949e8-fdc9-4fd0-b331-592bd3086ced)

8. Atualização da tabela temporária após o pré-processamento para a execução dos comandos em `SQL`
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/30d98807-e802-4227-bb93-59defb66dbe0)

9. Criação da tabela `tbl_heart` com os dados minimamente tratados para as realização das consultas em `SQL`
![image](https://github.com/user-attachments/assets/6ff5863b-5f97-462d-ae98-c5c37312eeec)
![image](https://github.com/user-attachments/assets/f27de95f-d6f4-491d-aadf-102bea79a2df)

##### Queries

A doença cardíaca é muito comum em idosos, composta pela faixa etária de 60 anos ou mais, porém, pode ser fatal para pessoas mais jovens. O conjunto de dados estudado mostra que pessoas na faixa etária entre 38 e 43 anos, 47 à 57 anos e 62 à 71 anos tem maior probabilidade de ter um ataque do coração. Vale ressaltar que possoas com idade inferior à 33 anos e superior à 71 anos tem baixa propensão de sofrer desse mal.

![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/22fd34cb-650f-43e8-aa56-b0c19bea5d1c)

Elaborei 10 perguntas para serem respondidas com `SQL` e em `PySpark` usando, neste caso, os _dataframes_, conforme a seguir:

Q1. Qual a distribuição entre pessoas do sexo masculino e feminino?
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/cf60c662-b510-4609-9773-305452689c30)
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/495a74b3-9f1f-4156-b591-edef0a95ae8d)

Q2. Qual a quantidade entre pessoas do sexo masculino e feminino de apresentarem tendência de ataque do coração?
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/ada69d8b-8c73-4e24-9608-ee5de16b4a54)
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/f390377b-3229-45b4-b856-5312e2056bd1)

Q3. Qual a quantidade da tendência de ataque do coração por tipo de dor no peito?

Existem quatro tipos de dor no peito:

* angina assintomática (valor 0 no dataset)
* atípica (valor 1 no dataset)
* dor não anginosa (valor 2 no dataset)
* angina típica (valor 3 no dataset)

A maioria dos pacientes com doenças cardíacas apresenta dor no peito assintomática. Esse grupo de pessoas pode apresentar sintomas atípicos, como indigestão, gripe ou distensão muscular no peito. Um ataque assintomático, como qualquer ataque cardíaco, envolve bloqueio do fluxo sanguíneo para o coração e possíveis danos ao músculo cardíaco. Os fatores de risco para ataques cardíacos assintomáticos são os mesmos daqueles com sintomas cardíacos. Esses fatores incluem:

* Idade
* Diabetes
* Excesso de peso
* História familiar de doença cardíaca
* Pressão alta
* Colesterol alto
* Falta de exercício
* Ataque cardíaco prévio
* Uso do tabaco

![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/fa0953d4-0ba4-4e43-a1ab-43caf55357f3)
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/92f50c7b-279a-4f87-aceb-b1953902b7fd)

Q4. Qual a quantidade de pessoas do sexo masculino e feminino por nível de talassemia?

A cardiomiopatia beta talassemia é caracterizada principalmente por dois fenótipos distintos, tipo dilatado, com dilatação ventricular esquerda e contratilidade prejudicada e um fenótipo restritivo, com sensação ventricular esquerda restritiva, hipertensão pulmonar e insuficiência cardíaca direita. Problemas cardíacos, insuficiência cardíaca congestiva e ritmos cardíacos anormais podem estar associados à talassemia grave.

![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/3e7b2615-b3dd-4881-8fab-1cf9194d92c3)
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/83eb2bee-25d6-43d6-a093-073390eb8648)
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/71e8b1d9-c1c1-4e04-8825-693958cbbc15)

Q5. Qual a quantidade da tendência de ataque do coração por slope?
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/03b8b926-de06-4a63-92db-01757f6de5f7)
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/abeb7146-4857-4dca-9eda-1d9531575637)

Q6. Quantas pessoas do sexo masculino e do sexo feminino tem entre 30 e 50 anos?
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/e2ffe630-916b-484f-b84a-80b934d5a4fc)
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/e073492e-5401-47a6-9748-09b1dbc57cbb)

Q7. Quantas pessoas, por sexo, abaixo dos 50 anos possem tendência de um ataque do coração?
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/5ea3cbac-7b35-4aa0-a2d6-ef9e7f1cd974)
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/299322d1-7de7-4ae0-95ee-830fa1c583c6)

Q8. Qual a média de idade das mulheres entrevistadas que não possuem tendência de sofrer de um ataque do coração?
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/55fb584c-b3d3-40e0-bd7f-fa34d30b72d4)
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/92c152a5-45c4-4036-9320-4836d9330799)

Q9. Qual a idade da pessoa mais nova e mais velha do conjunto de dados, por sexo?
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/a63e1a8c-46aa-422f-9c74-ada4c759dd5c)
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/96dfc19f-c601-4d33-ab52-3e529d8957c5)

Q10. Quantas pessoas, por faixa etária, com colesterol acima de 300 apresentam tendência de um ataque do coração?
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/3d01978b-f09b-4b0b-b5c7-46677849bbd7)
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/76f7e4d0-4672-4d63-a87e-f505b529db5d)
![image](https://github.com/rafaelpuyau/PUC-Rio/assets/67115933/521eefa5-ff4c-416b-96b4-f3b12d054c0b)

[Clique aqui](https://github.com/rafaelpuyau/PUC-Rio/blob/main/Sprint_III/silver.ipynb) para visualizar o notebook da camada **silver**