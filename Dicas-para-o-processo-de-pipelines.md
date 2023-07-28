# Processo de instalação


## Instalar o WSL 2 - Ubuntu
* Se você usa o windows é essencial fazer esse passo 
* Siga esse [passo a passo](https://learn.microsoft.com/pt-br/windows/wsl/install) 

## Instalar o pyenv 
É importante instalar o pyenv para garantir que a versão de python é padrão. Escrevemos um passo a passo resumido mas recomendamos [esse material](https://realpython.com/intro-to-pyenv/) para mais informações. 
* Comando para instalar dependencias: `sudo apt-get install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python-openssl`
* Comando para instalar o pyenv: `curl https://pyenv.run | bash`
   * ATENÇÃO: leia atentamente os avisos depois desse comando, existe um passo a passo essencial para que o pyenv funcione  
* Comando para ver lista de versões do pyenv: `pyenv install --list`
* Comando para instalar a versão padrão de desenvolvimento: `pyenv install -v 3.9.17`
* Comando para definir essa versão como versão global: `pyenv global 3.9.17`

## Criar o ambiente virtual
* Comando para criar o ambiente: `python -m venv .venv`
* Comando para ativar o ambiente: `source .venv/bin/activate`

## Atualizar o `pip` 
É muito importante garantir que a versão está atualizada na venv antes de instalar o `poetry`
* Comando para atualizar o `pip`: `python -m pip install --upgrade pip`

## Instalando os pacotes necessários
* Com o `pip` atualizado, instalar o `poetry`: `pip install poetry`
* Na pasta de `pipelines` rodar o comando  `poetry install`

## Erros comuns
### Arquivo `.env`
* Se atente para sempre carregar o arquivo com o comando `source .env`
* Garanta que o arquivo `.env` está certinho:
  * Não deve ter espaços após o `:`
  * Não pode ter `_`a mais nem a menos

### Arquivo `auth.toml`
* Não se esqueça de criar o arquivo `auth.toml` na pasta `$HOME/.prefect` conforme descrito no `README.md`


# Processo de desenvolvimento

## Nomeação de Branch para Registro de Fluxo e Criação de Imagem Docker
Para garantir um fluxo eficiente através das actions `Register flows (staging)` e `Build Docker image`, é fundamental seguir uma premissa importante: todas as branches devem iniciar com o prefixo `staging/`.

Ao adotar essa convenção, as duas actions poderão ser executadas corretamente, permitindo que você prossiga com as etapas do processo de criação de pipeline sem problemas. Caso contrário, as ações serão ignoradas `(skip)`, o que tornará inviável o teste no Prefect. Sem a imagem e o registro atualizados da sua pipeline, a continuidade do processo será comprometida.

Portanto, aconselhamos enfaticamente que você siga a padronização de nomear suas branches da seguinte forma: `staging/<nome_do_seu_dataset>`. Essa abordagem nos ajudará a manter uma padronização consistente e facilitará a manutenção das branches ao longo do tempo.

Seguindo essas diretrizes, poderemos garantir uma execução suave e bem-sucedida de nossos fluxos de trabalho e pipelines. Caso tenha alguma dúvida sobre a nomeação de branches ou qualquer aspecto do processo, sinta-se à vontade para entrar em contato com a equipe para obter assistência.

## O Flow não foi registrado no prefect:
Ações a tomar:
* Verificar se o PR tem conflitos - consertar conflitos
* Verificar se a pipeline está listada no arquivo `pipelines/datasets/__init__.py` - incluir no arquivo
* Tentar fazer um novo commit com comentário nas tasks ao invés dos flows
* Tentar fazer um novo commit renomeando o flow
* Tentar mudanças em algum comentário do arquivo e não na diagramação do arquivo (pular linhas ou excluir linhas vazias).

## O run_dbt_model falhou:
* Primeiro, leia o log do prefect com muita atenção, muitas vezes ali tá bem indicado o que aconteceu
* Se a mensagem recebida for: `Exception: There are no results here. This probably indicates that the task failed.` o mais provável é que o dbt não encontrou o seu modelo isso pode acontecer por que:
  * o seu conjunto não está listado no arquivo `dbt_projects.yaml`
  * o nome do `table_id.sql` está diferente do `schema.yaml`
 

# Levando os dados de dev pra prod

## A action de `sync-dbt-schema` trouxe alguns outros arquivos extras
* Você pode usar o comando `git restore` pra puxar o arquivo na master


# Comandos úteis do git para melhorar o fluxo de desenvolvimento

### Verificar a branch atual e suas divergências com a branch remota
- `git status`

### Atualizar a branch local com a branch remota
- `git pull`

### Enviar modificações para a branch remota
- `git push`

### 2 formas de atualizar a [branch local com a master](https://medium.com/whatsgooddev/como-atualizar-sua-branch-no-git-de-forma-apropriada-ccbc932c3a1c)

Realizando um commit de merge:
 - `git merge master`

Realizando um rebase:
 - `git pull origin master --rebase`

### [Arquivar](https://www.atlassian.com/br/git/tutorials/saving-changes/git-stash) alterações inacabadas na branch
Bastante útil quando se trabalha em diversas branches e as modificações ainda não estão prontas para serem enviadas a master

Arquiva modificações:
- `git stash`

Desarquiva modificações:
- `git stash pop`





