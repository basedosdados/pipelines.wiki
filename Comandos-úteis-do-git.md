### Verificar a branch atual e suas divergências com a branch remota
- `git status`

### Atualizar a branch local com a branch remota
- `git pull`

### Enviar modificações para a branch remota
- `git push`

### Atualizar lista de branchs remotas
- `git remote update origin --prune`

### Criando uma branch:
- `git branch <nome_da_branch>`

### Alternar entre branches:
- `git checkout <nome_da_branch>`

### Histórico de commits:
- `git log`

### 2 formas de atualizar a [branch local com a master](https://medium.com/whatsgooddev/como-atualizar-sua-branch-no-git-de-forma-apropriada-ccbc932c3a1c)

Realizando um commit de merge:
 - `git merge master`

Realizando um rebase:
 - `git pull origin master --rebase`

### Puxar arquivos da main para sua branch 
muito útil para quando surgem modificações em arquivos que não eram para estar na branch
- para um único arquivo: `git checkout main path/to/file.py`
- para vários arquivos em uma pasta: `git checkout main path/to/dir/`


## [Arquivar](https://www.atlassian.com/br/git/tutorials/saving-changes/git-stash) alterações inacabadas na branch
Bastante útil quando se trabalha em diversas branches e as modificações ainda não estão prontas para serem enviadas a master

### Arquiva modificações:
- `git stash`

### Desarquiva modificações:
- `git stash pop`