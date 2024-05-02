# Configurações para rodar um modelo dbt localmente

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


## Alterar as credenciais em `profiles.yml`:
Para que o teste dos modelos seja feito localmente é necessário mudar o caminho das credenciais que ficam no arquivo `profiles.yml`.
* Criar uma cópia do arquivo `profiles.yml` original fora do repo `queries-basedosdados-dev`,
* No campo `keyfile` altera o caminho para a credencial local (se vc já usou o pacote `basedosdados` ela deve estar em `/home/<user>/.basedosdados/credentials/prod.json`)

Pronto! agora você já tem seu ambiente configurado para desenvolver e rodar os modelos no seu ambiente local.

# Como rodar o modelo?
Mais informações: https://docs.getdbt.com/reference/node-selection/syntax
### Materializando o modelo no BigQuery:
```bash
# materializa um único modelo pelo nome
$ dbt run --select dataset_id__table_id --profiles-dir <path/to/profiles.yml>     

# materializa todos os modelos em uma pasta      
$ dbt run --select model.dateset_id.table_id --profiles-dir <path/to/profiles.yml>      

# materializa todos os modelos no caminho 
$ dbt run --select /models/dataset_id --profiles-dir <path/to/profiles.yml>
 
# materializa um único modelo pelo caminho sql
$ dbt run --select /models/dataset/table_id.sql --profiles-dir <path/to/profiles.yml> 
```

### Verificando o modelo com os testes incluídos no `schema.yaml` 
* Comando para executar o modelo: `dbt test --select <path/to/dataset> --profiles-dir <path/to/profiles.yml>`  
* **Obs:** Como os testes ficam no arquivo `schema.yml` não é possível passar o caminho do `.sql` para realizar testes, mas 

# Erro de dbt cloud CLI: 
![image](https://github.com/basedosdados/pipelines/assets/105399231/20838b87-b195-4502-831c-7a7db71903ee)
Caso você esteja com esse erro:
1. Rode `which dbt`
2. Exclua a `virtualenv` do repositório
3. Reinstale o processo o `poetry` e crie outra `virtualenv`

# Erros ao testar o modelo DBT local
### Runtime Error: log
```
Unable to generate access token, if you're using impersonate_service_account,
  make sure your initial account has the "roles/iam.serviceAccountTokenCreator"
 role on the account you are trying to impersonate.

{'error': 'invalid_grant', 
'error_description': 
'Invalid JWT: Token must be a short-lived token (60 minutes) and in a reasonable timeframe. 
Check your iat and exp values in the JWT claim.'})
```
* O erro ocorre em virtude de um descompasso do horário do WSL2 com o horário do Windows. Por alguns [motivos](https://stackoverflow.com/questions/76274287/how-to-set-wsl2-clock-to-the-pcs-system-clock-from-within-a-c-program-so-that) o horário do WSL pode ficar defasado. Como os tokens de validação de acesso da service account duram 60 minutos, se o horário local do WSL2 tiver uma defasagem maior ocorre o erro.* 

Uma das alternativas para resolver o erro acima é seguir os passos abaixo (para mais detalhes acessar [esse guia](https://tomssl.com/fixing-clock-drift-in-wsl2-using-windows-terminal/)): 
- No console do Powershell rode o comando abaixo para ver o horário no windows e o horário no WSL2; 
```bash
Get-Date; wsl.exe date
```
- No console do WSL 
```bash
#instale 
sudo apt install ntpdate
#rode o comando para sincronizar os horários
sudo ntpdate time.windows.com
``` 

# Testes a serem adicionados no schema.yaml

### Conexão com diretórios

```yaml
models:
  - name: orders
    columns:
      - name: id_municipio
        tests:
          - relationships:
              to: ref('br_bd_diretorios_brasil__municipio')
              field: id_municipio
```

### Chaves únicas

```yaml
models:
  - name: orders
    tests:
      - dbt_utils.unique_combination_of_columns:
          combination_of_columns:
            - country_code
            - order_id
```
### Valores sequenciais (para garantir a completude de anos e meses)
```yaml
models:
  - name: dataset_id__table_id
    columns:
      - name: ano
        tests:
          - dbt_utils.sequential_values:
              interval: 1
      - name: mes
        tests:
          - dbt_utils.sequential_values:
              interval: 1
              group_by_columns: ['ano']
```

### Não nulidade das colunas
```yaml
models:
  - name: dataset_id__table_id
    description: 
    tests:
      - not_null_proportion_multiple_columns:
          at_least: 0.05
```

# Testes customizados
- Ficam em `models/tests/generic` em [queries-basedosdados-dev](https://github.com/basedosdados/queries-basedosdados-dev/tree/main/tests/generic) e [queries-basedosdados](https://github.com/basedosdados/queries-basedosdados/tree/main/tests/generic)

### custom_relationships.sql
- Tem duas features adicionais ao teste de `relationships`.
1. Permite explicitar valores que vão ser ignorados no momento de realizar o teste de relação. 
2. Definir uma proporção de valores sem correspondência que podem ser tolerados.

```yaml
models:
  - name: dataset_id__table_id
    description: Table description
    tests:
      - custom_relationships:
        to: ref('br_bd_diretorios_mundo__sistema_harmonizado')
        field: id_sh4
        ignore_values: ["'5410'"]
        proportion_allowed_failures: 0 
```
1. ignore_values: lista com valores que serão ignorados durate o teste;
2. proportion_allowed_failures: percentual de linhas duplicadas aceitas durante o teste;

### custom_unique_combination_of_columns.sql
- Uma feature adicional ao teste `unique_combination_of_columns`
1. Permite inserir uma proporção de chaves únicas que repetidas que pode ser tolerada. Usar com parcimônia! Pode mascarar repetição de linhas.

```yaml
models:
  - name: dataset_id__table_id
    description: Table description
    tests:
      - custom_unique_combinations_of_columns:
          combination_of_columns:
            - column_1
            - colum_2
          proportion_allowed_failures: 5
```

1. proportion_allowed_failures: percentual de linhas duplicadas aceitas durante o teste;


# Testes Incrementais 
- com config `where` e a macro `custom_get_where_subquery`

### where
- O where é inserido a nível do teste e permite inserir lógica SQL para filtrar os dados. 

```yaml
models:
  - name: dataset_id__table_id
    description: Table description
    tests:
      - custom_unique_combinations_of_columns:
          combination_of_columns:
            - column_1
            - colum_2
          proportion_allowed_failures: 5
          config:
                where: "date_column = current_date"
```

#### uso do `where` com a macro customizada [custom_get_where_subquery](https://github.com/basedosdados/queries-basedosdados/blob/main/macros/custom_get_where_subquery.sql) 

- A macro detecta a presença da keyword __most_recent_year_month__, especificada na configuração where dentro do arquivo schema.yml de um modelo dbt. Quando identifica essa keyword, a macro executa uma consulta para determinar os valores mais recentes de ano e mês disponíveis nos dados do modelo. Em seguida, substitui a keyword __most_recent_year_month__ pelos valores mais recentes de ano e mês encontrados. Isso permite que o teste seja executado de forma restrita, abordando apenas os dados correspondentes ao período mais recente, garantindo assim um foco eficiente e otimizado na verificação de integridade ou consistência dos dados mais atualizados.

ex. 
```yaml
models:
  - name: dataset_id__table_id
    description: Table description
    tests:
      - custom_unique_combinations_of_columns:
          combination_of_columns:
            - column_1
          proportion_allowed_failures: 5
          config:
            where: __most_recent_year_month__
```
Ver implementação em [br_bcb_estban](https://github.com/basedosdados/queries-basedosdados/blob/main/models/br_bcb_estban/schema.yml)

# Protocolos de testes
Passos e opções estruturadas para lidar com casos especiais nos testes

####  Protocolo de como lidar com id_municipio (ou outra chave) quando tem poucos casos que não estão no diretório

1. Utilizar o teste customizado custom_relationships
- O parâmetro `ignore_values` dá  opção de inserir uma lista com valores que serão ignorados durate o teste;
```yaml
models:
  - name: id_sh4
    description: ID Sistema Harmonizado
    tests:
      - custom_relationships:
        to: ref('br_bd_diretorios_mundo__sistema_harmonizado')
        field: id_sh4
        ignore_values: ["'5410'"] # O valor 5410 será ignorado
```

- O parâmetro `proportion_allowed_failures` dá a opção de especificar um percentual de linhas duplicadas aceitas durante o teste;
```yaml
models:
  - name: id_sh4
        description: ID Sistema Harmonizado
        tests:
          - custom_relationships:
              to: ref('br_bd_diretorios_mundo__sistema_harmonizado')
              field: id_sh4
              proportion_allowed_failures: 10 # O teste so quebra se mais de 10% dos valores não tiverem match

```

2. Utilizar o teste relationships default em conjunto com uma configuração específica com o config where
```yaml
models:
  - name: id_sh4
    description: ID Sistema Harmonizado
    tests:
      - relationships:
        to: ref('br_bd_diretorios_mundo__sistema_harmonizado')
        field: id_sh4
          config:
                where: "id_sh4 not in ('9999999)"
```

