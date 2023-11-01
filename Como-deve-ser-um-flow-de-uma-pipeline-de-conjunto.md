### 1. Check for updates:  
 Verifica na fonte original se existem dados mais atualizados que os metadados
* data do metadado: `parse_coverage`
* data da fonte original: 

**To do**: 
  * criar função para extrair a data original do site quando:
    * ftp
    * no nome do arquivo ckan
  * criar função para extrair a data original diretamente do arquivo
  * achar uma maneira de separar os flows que atualizaram dados e os que não

### 2. Extract and Load:  
 Buscar contruir as tasks para que apenas extraia os dados e suba no BQ 
  * caso for necessário renomear e incluir ou excluir colunas usar o `utils/apply_architecture_to_dataframe` 
  * para upload: `create_table_and_upload_to_gcs` 

**To do**:
  * _criar função to download_
    * csv
    * zip
  * _criar função para particionar arquivos grandes_

### 3. Transform: 
  A transformação dos dados rola via dbt na task execute dbt model
  * para criar yaml usar o `create_yaml_file` 

**To do**:
  * _incorporar script de construção do .sql no `create_yaml_file`_
### 4. Tests:
  Depois da etapa de transformação, enquanto a pipeline está em desenvolvimento, é necessário passar por alguns testes essenciais:  
* Conexão com diretórios
* Não nulidade de certas colunas
* Chaves únicas
* Nenhuma coluna é inteiramente nula

**To do**:
* _incorporar tests  no `create_yaml_file`_ 
### 5. Permissionamento:  
Usando row acces policy ajusta o permissionamento da base

**To do**:
* _criar macro para que row access policy fique igual ao metadado_
### 6. Update metadata:
Usar `update_django_metadata` 

**To do**:
* refatorar função para ficar com menos ident
* refatorar pipelines para usar sempre a informação direto da tabela do bq 

### padronizações importantes:
* incluir sempre nas constantes:
  * table_name [TABLE_LIST]
  * url_data [TABLE_NAME_URL_DICT]
  * architecture [TABLE_NAME_ARCHITECTURE]