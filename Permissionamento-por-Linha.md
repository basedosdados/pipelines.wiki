# Para incluir o permissionamento por linha
Para fazer o permissionamento por linha incluir os seguintes post-hooks no config do .sql da tabela 

```sql        
        post_hook = [
        'CREATE OR REPLACE ROW ACCESS POLICY allusers_filter 
                    ON {{this}}
                    GRANT TO ("allUsers")
                    FILTER USING (DATE_DIFF(DATE("{{ run_started_at.strftime("%Y-%m-%d") }}"),DATE(CAST(ano AS INT64),CAST(mes AS INT64),1), MONTH) > 6)',
        'CREATE OR REPLACE ROW ACCESS POLICY bdpro_filter 
                    ON  {{this}}
                    GRANT TO ("group:bd-pro@basedosdados.org", "group:sudo@basedosdados.org")
                    FILTER USING (DATE_DIFF(DATE("{{ run_started_at.strftime("%Y-%m-%d") }}"),DATE(CAST(ano AS INT64),CAST(mes AS INT64),1), MONTH) <= 6)']      
```

Não é necessário alterar o dbt_project.yaml

## No Modelo DBT Incremental
Para aplicar permissões por linha no Modelo DBT Incremental, é necessário remover todas as restrições para permitir que o modelo acesse a tabela. Em seguida, as restrições podem ser reativadas. Antes de executar o `post_hook`, é importante usar `pre_hook = "DROP ALL ROW ACCESS POLICIES ON {{ this }}"`. Caso contrário, ocorrerá um erro de "Access Denied".
```sql       
        pre_hook = "DROP ALL ROW ACCESS POLICIES ON {{ this }}",
        post_hook = [...]
```