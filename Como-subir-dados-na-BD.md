# 1. Garanta que você já tem em mãos:
- o nome do conjunto e da tabela validada pela equipe dados da BD
- tabela de arquitetura validada pela equipe dados em um google_sheets com a permissão de edição para qualquer um com o link
- arquivo dos dados no formato .csv ou .parquet (pode ser em hive ou não) 
- código `download_data.py`
- código `clean_data.py` (se necessário)
- chave de acesso ao google cloud dos voluntários

# 2. Configurações para subir os dados e rodar o modelo DBT:

* Clonar o diretório `queries-basedosdados-dev` 

* Acessar o diretório `queries-basedosdados-dev`
```
cd <path/do/seu/clone/queries-basedosdados-dev>
```

* Atualizar o `pip` 
É muito importante garantir que a versão do pip está atualizada antes dos próximos passos.
```
python -m pip install --upgrade pip
```
* Instalar o poetry
```
pip install poetry
```

* Criar o ambiente virtual e instalar as dependências 
```
poetry install --with=dev && pre-commit install
```
* Ative o ambiente virtual
```
poetry shell
```
* Instalar os pacotes do dbt no ambiente local
```
dbt deps
``` 
# 3. Subir os dados brutos no BQ e montar os arquivos padrão para o modelo DBT

A gente criou um arquivo .py pra você seguir os passos ele se encontra em `queries-basedosdados-dev/gist/upload_data_and_create_dbt_files.py` mas segue aqui a explicação de cada bloco em português:

Definimos as variáveis para identificar o conjunto de dados, tabela, URL da arquitetura e caminho para os dados
```
    dataset_id = '<dataset_id>'
    table_id = '<table_id>'
    architecture_url = 'https://docs.google.com/spreadsheets/d/1mWNTeUVpLAufhxdnXLqcbKasv9MA3xbZ/edit#gid=1518247806'
    path_to_data = f"/path_to_datasets/{dataset_id}/{table_id}"  # Standardized path for data communication with the BD
```

Criamos um objeto do tipo Table da bd: 
```
    # Creating a Table object
    tb = bd.Table(
        dataset_id=dataset_id,
        table_id=table_id
    )
``` 

No próximo passo carregamos os dados para o Storage da BD e criamos uma tabela BigQuery que acessa esses dados diretamente do Storage
> Deixamos os parâmetros que mais usamos visíveis aqui, mas é importante explorar outras opções de parâmetros na documentação.
   
``` 
    tb.create(
        path=path_to_data,
        if_storage_data_exists='raise',
        if_table_exists='replace',
        source_format='csv'
    )
``` 
Essa função cria os arquivos padrão necessários para executar um modelo dbt 
> Atenção: ainda será necessário realizar modificações nos arquivos
```
    create_yaml_file(
        arq_url=architecture_url,
        table_id=table_id,
        dataset_id=dataset_id,
        preprocessed_staging_column_names=False) 
```

  
