**To do**: 
  * _criar uma pipeline default com todos esses passos_

### 1. Check for updates:  
 Verifica na fonte original se existem dados mais atualizados que os metadados
* cria uma task para puxar a data de atualização da fonte original `get_table_source_max_date()`
* usar a task `from pipelines.utils.metadata.tasks import check_if_data_is_outdated` para comparar com metadados

**To do**: 
  * _Criar função para capturar data de atualização da fonte original em modelos genéricos:_
    * _ftp do governo_
    * _ckan - no nome do arquivo_
    * _criar função para download e extrair a data original diretamente do arquivo_
  * _achar uma maneira de separar os flows que atualizaram dados e os que não_

### 2. Extract and Load:  
Construir as tasks de modo que o código apenas extraia os dados e os envie para o BQ 
  * caso for necessário renomear e incluir ou excluir colunas usar o `utils/apply_architecture_to_dataframe` 
  * para upload: `create_table_and_upload_to_gcs` 

**To do**:
  * _criar função to_download_
    * _csv_
    * _zip_
    * _incluir opção de particionamento para arquivos grandes (chuncks)_

### 3. Transform: 
  A transformação dos dados rola via dbt na task execute dbt model
  * para criar yaml e arquivos .sql usar a função em `/queries-basedosdados-dev/gists/create_yaml_file.py` 

**To do**:
  * _macro de correção de municípios_

### 4. Tests:
  Depois da etapa de transformação, enquanto a pipeline está em desenvolvimento, é necessário passar por alguns testes essenciais:  
* Chaves únicas
* Conexão com diretórios
* Nenhuma coluna é inteiramente nula


**To do**:
  * _teste de concordância com o dicionário_

Esses testes já estão incorporados no script de construção do yaml

### 5. Update metadata e permissionamento:
Recentemente, percebemos que seria interessante juntar a função de update metadata com a modificação do row acces policy. Agora essa única função faz as duas coisas e os metadados e permissionamento ficam sempre sincronizados. 

Usar `from pipelines.utils.metadata.tasks import update_django_metadata`

### padronizações importantes:
* incluir sempre nas constantes:
  * table_name [TABLE_LIST]
  * url_data [TABLE_NAME_URL_DICT]
  * architecture [TABLE_NAME_ARCHITECTURE_DICT]