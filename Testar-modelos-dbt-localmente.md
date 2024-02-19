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

### Erros ao testar o modelo DBT local
## Runtime Error: log
```bash
Unable to generate access token, if you're using impersonate_service_account,
  make sure your initial account has the "roles/iam.serviceAccountTokenCreator"
 role on the account you are trying to impersonate.

{'error': 'invalid_grant', 
'error_description': 
'Invalid JWT: Token must be a short-lived token (60 minutes) and in a reasonable timeframe. 
Check your iat and exp values in the JWT claim.'})
```
* O erro ocorre em virtude de um descompasso do horário do WSL2 com o horário do Windows. Por alguns [motivos](https://stackoverflow.com/questions/76274287/how-to-set-wsl2-clock-to-the-pcs-system-clock-from-within-a-c-program-so-that) o horário do WSL pode ficar defasado. Como os tokens de validação de acesso da service account duram 60 minutos, se o horário local do WSL2 tiver uma defasagem maior ocorre o erro.* 

Uma das alternativas para resolver o erro acima é: 
- No console do Powershell rode o comando abaixo para ver o horário no windows e o horário no WSL2; 
```bash
Get-Date; wsl.exe date
```
- Abra o console do WSL: ver mais detalhes em [guia](https://tomssl.com/fixing-clock-drift-in-wsl2-using-windows-terminal/)
```
#instale 
sudo apt install ntpdate
# rode o comando para sincronizar os horários
sudo ntpdate time.windows.com
``` 