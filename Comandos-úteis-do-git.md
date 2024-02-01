### Verificar a branch atual e suas divergências com a branch remota
```
git status
```
### Atualizar a branch local com a branch remota
```
git pull
```
### Enviar modificações para a branch remota
```
git push
```
### Atualizar lista de branchs remotas
```
git remote update origin --prune
```
### Deletar branchs locais que já foram mergeadas
```
git branch -D `git branch --merged | grep -v \* | xargs`
```
### Criando uma branch:
```
git branch <nome_da_branch>
```
### Alternar entre branches:
```
git checkout <nome_da_branch>
```
### Histórico de commits:
```
git log
```
### Reverter commits
```
git revert 2f5451f --no-edit
```
### 2 formas de atualizar a [branch local com a master](https://medium.com/whatsgooddev/como-atualizar-sua-branch-no-git-de-forma-apropriada-ccbc932c3a1c)
Realizando um commit de merge:
```
git merge main
```
Realizando um rebase:
```
git pull origin main --rebase
```

### Puxar arquivos da main para sua branch 
Muito útil para quando surgem modificações em arquivos que não eram para estar na branch
- para um único arquivo: 
```
git checkout main path/to/file.py
```
- para vários arquivos em uma pasta: 
```
git checkout main path/to/dir/
```


## [Arquivar](https://www.atlassian.com/br/git/tutorials/saving-changes/git-stash) alterações inacabadas na branch
Bastante útil quando se trabalha em diversas branches e as modificações ainda não estão prontas para serem enviadas a master

### Arquiva modificações:
```
git stash
```
### Desarquiva modificações:
```
git stash pop
```
## Bug no Pré-commit

- O erro: 
![image](https://github.com/basedosdados/pipelines/assets/105399231/7a36883d-f8d5-4dbb-b550-e66c41e8e631)

- Resolução: 
1. Caminhe até o `.pre-commit-hooks.yaml` que o File indica. 
2. Exclua a linha "stages" do arquivo. 
3. Caso você não consiga salvar o arquivo via bloco de notas/vscode, precisará abrir o arquivo via terminal do linux através do `sudo nano .pre-commit-hooks.yaml`.
4. Link para o [PR](https://github.com/psf/black/issues/4065) que registra o erro e aponta resoluções

