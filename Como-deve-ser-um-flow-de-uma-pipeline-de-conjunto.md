1. Check for updates:  
 Verifica na fonte original se existem dados mais atualizados que os metadados, caso não exista utilizar um método que o flow seja cancelado
2. Extract and Load:  
 Buscar contruir as tasks para que apenas extraia os dados e suba no BQ 
3. A transformação dos dados rola via dbt na task execute dbt model
3. Permissionamento:  
 Usando row acces policy ajusta o permissionamento da base
4. Update metadata:
 Atualiza os metadados através de uma consulta no BQ após o execute_dbt_model rodar 

 