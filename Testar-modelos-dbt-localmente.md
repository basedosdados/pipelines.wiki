# Como configurar para rodar um modelo dbt localmente
Um -- breve -- passo a passo de como rodar um modelo localmente, usando o repositório [`queries-basedosdados-dev`](https://github.com/basedosdados/queries-basedosdados-dev): 

## Acessar o diretório
* Comando para acessar o diretório: ` cd <path/do/seu/clone/queries-basedosdados-dev>` 

## Criar o ambiente virtual
* Comando para criar o ambiente: `python -m venv .venv_dbt`
* Comando para ativar o ambiente: `source .venv_dbt/bin/activate`

## Atualizar o `pip` 
É muito importante garantir que a versão está atualizada na venv antes dos próximos passos.
* Comando para atualizar o `pip`: `python -m pip install --upgrade pip`

## Instar as dependências
* Com o `pip` atualizado, instalar as dependências do `requirements.txt`:  `pip install -r /path/to/requirements.txt`

## Alterar as credenciais em `profiles.yml`:
Para que o teste dos modelos seja feito localmente é necessário mudar o caminho das credenciais que ficam no arquivo `profiles.yml`.
* Criar uma cópia do arquivo `profiles.yml` original fora do repo `queries-basedosdados-dev`,
* No campo `keyfile` altera o caminho para a credencial local 

Pronto! agora você já tem seu ambiente configurado para desenvolver e rodar os modelos no seu ambiente local.

## Como rodar o modelo?
### Rodando com o `dbt run`:
* Comando para executar o modelo: `dbt run --select <path/to/my_model.sql> --profiles-dir <path/to/profiles.yml>`

### Rodando com o `dbt test`:
* Comando para executar o modelo: `dbt test --select <path/to/dataset> --profiles-dir <path/to/profiles.yml>`  
* **Obs:** Como os testes ficam no arquivo `schema.yml` não é possível passar o caminho do `.sql` para realizar testes. 

### Outros exemplos com o `dbt run`:
```
$ dbt run --select my_dbt_project_name           # runs all models in your project
$ dbt run --select my_dbt_model                  # runs a specific model
$ dbt run --select path.to.my.models             # runs all models in a specific directory
$ dbt run --select my_package.some_model         # run a specific model in a specific package
$ dbt run --select tag:nightly                   # run models with the "nightly" tag
$ dbt run --select /models/dataset               # run models contained in /models/dataset
$ dbt run --select /models/dataset/my_model.sql  # run a specific model by its path
```
Mais informações: https://docs.getdbt.com/reference/node-selection/syntax
