# Como configurar para rodar um modelo dbt localmente
Um -- breve -- passo a passo de como rodar um modelo (ou vários modelos) localmente, usando o repositório [`queries-basedosdados-dev`](https://github.com/basedosdados/queries-basedosdados-dev): 

## Acessar o diretório
* Comando para acessar o diretório: ` cd <path/do/seu/clone/queries-basedosdados-dev>` 

## Criar o ambiente virtual
* Comando para criar o ambiente: `python -m venv .venv`
* Comando para ativar o ambiente: `source .venv/bin/activate`

## Atualizar o `pip` 
É muito importante garantir que a versão está atualizada na venv antes dos próximos passos.
* Comando para atualizar o `pip`: `python -m pip install --upgrade pip`

## Instar as dependências
* Com o `pip` atualizado, instalar as dependências do `requirements.txt`:  `pip install -r /path/to/requirements.txt`

## Alterar as credenciais em `profiles.yml`:
* Para que o teste dos modelos seja feito localmente é necessário mudar o caminho das credenciais que ficam no arquivo `profiles.yml`. Agora o caminho precisa apontar para a sua credencial local. Sugerimos criar uma cópia do arquivo `profiles.yml` original, mantendo as credenciais da cloud.
* Cria uma pasta na sua `/home` chamada `.dbt`
* Levar a cópia do arquivo `profiles.yaml` para a pasta
* Altera o caminho para a credencial local no campo `keyfile`:

Pronto! agora você já tem seu ambiente configurado para desenvolver e rodar o seu modelo (ou modelos) da sua máquina local.

## Como fazer o teste?
### Rodando com o `dbt run`:
* Comando para executar o modelo: `dbt run --select <path/to/my_model.sql>
* É importante ressaltar, caso a cópia do arquivo `profiles.yml` não esteja na pasta `home/.dbt`, é necessário passar a flag `--profiles-dir` apontando para o arquivo.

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
