> Português
## Transformação de Tipos

- Conversão das variáveis percentuais para *float*.
- Conversão das variáveis *key* e *mode* para o tipo categórico, visando melhor representação e economia de memória.
- Criação da coluna *released_date* a partir das colunas de ano, mês e dia.
- Conversão das colunas de *streams* e *rankings* em formato numérico, tratando valores inválidos.


## Composição dos Dados

- Criação de uma tabela descritiva das variáveis contendo tipo, descrição, unidade e quantidade de valores faltantes.
- Análise da estrutura do dataset, incluindo número de instâncias, atributos e período de referência (2023).


## Tratamento de Dados Faltantes e Duplicados

- Preenchimento de valores ausentes na coluna *key* com a categoria *Unknown*.
- Remoção de registros com valores inválidos nas colunas *streams* e *in_shazam_charts*.
- Verificação da presença de valores faltantes e registros duplicados para garantir a qualidade dos dados.

>English
## Data Type Transformation

- Conversion of percentage-based features to *float*.
- Conversion of *key* and *mode* variables to categorical type for better representation and memory efficiency.
- Creation of the *released_date* column by combining year, month, and day attributes.
- Conversion of *streams* and *chart-related* columns to numeric format, handling invalid values.

## Data Composition

- Creation of a variable description table including data type, description, units, and missing values.
- Analysis of the dataset structure, including number of instances, attributes, and reference period (2023).

## Missing and Duplicate Data Handling

- Filling missing values in the *key* column with the "Unknown" category.
- Removal of records with invalid values in the *streams* and *in_shazam_charts* columns.
- Verification of missing values and duplicate records to ensure data quality.