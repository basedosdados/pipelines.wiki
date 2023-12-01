Tutorial de como usar a função `create_yaml_file()`, que cria os arquivos `schema.yml` e `<table_id>.sql` baseada na tabela de arquitetura. Ela fica dentro de `/queries-basedosdados-dev/gists/` e pode ser testada/executada com a criação de um script `test.py` (que está no `gitignore`, assim como no repo de pipelines) ou da forma que preferirem.

## **Ativar venv** 
```
source <seu_venv>/bin/activate
```
## **Instalar dependências**
```
pip install -r gists/requirements-gists.txt
```
## **Criar arquivo `test.py` com o código**
Exemplo de uso:
```py
from create_yaml_file import create_yaml_file
create_yaml_file(["https://docs.google.com/spreadsheets/d/1V2XHBXBB_biC0cLoMZ3FxtbC7CPLxQXZhIY7iJDtsSw/edit#gid=0",
                    "https://docs.google.com/spreadsheets/d/1-8A17UeshBP5OFcVN4o79nBleTKTFEdcpfDsq10ntkY/edit#gid=0"],
                 table_id = ["teste_1", "teste_2"], dataset_id= "br_teste_arthur",
                 unique_keys=["ano", "mes", "cnpj"],
                 mkdir= True)

```
**Rodar o código**
```
python3 gists/test.py
```