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