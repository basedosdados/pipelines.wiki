### 1. Check for updates:  
 Verifica na fonte original se existem dados mais atualizados que os metadados, caso não exista utilizar um método que o flow seja cancelado
* data do metadado: `parse_coverage`
* data da fonte original:
  * no site
    * ftp cnpj
    * no nome do arquivo
  * na tabela
### 2. Extract and Load:  
 Buscar contruir as tasks para que apenas extraia os dados e suba no BQ 
  * caso for necessário renomear e incluir ou excluir colunas usar o `utils/apply_architecture_to_dataframe` 
### 3. Transform:  
  A transformação dos dados rola via dbt na task execute dbt model
### 4. Tests:
  Depois da etapa de transformação, enquanto a pipeline está em desenvolvimento, é necessário passar por alguns testes essenciais:  
* Conexão com diretórios
* Não nulidade de certas colunas
* Chaves únicas
* Nenhuma coluna é inteiramente nula
### 5. Permissionamento:  
 Usando row acces policy ajusta o permissionamento da base
### 6. Update metadata:
 Atualiza os metadados através de uma consulta no BQ após o execute_dbt_model rodar


### padronizações importantes:
* urls sempre no arquivo de constants
 