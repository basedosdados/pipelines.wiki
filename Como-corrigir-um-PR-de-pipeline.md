* Verificar em `schedule.py`:
  * se a frequência de atualização faz sentido
  * se os parametros são os de produção
  * se os demais parametros estão consistentes
  * se existe algum parametro no flow que é obrigatório e não consta no schedule

* Verificar em `Flows.py`:
  * se os parâmetros do `flow` estão corretos
  * se os parâmetros dentro do `materialization_flow` estão corretos
  * se as condições `is_bd_pro` e `is_free` estão preenchidas corretamente na task `update_django_metadata`
  * se há a necessidade do `upstream_tasks = wait_upload_table` (para casos onde `bq_last_update=True`) na task `update_django_metadata`
  * se o nome do flow foi linkado ao final com o `schedule` correto


* Verificar no BQ:
  * se os dados tem a cobertura temporal conforme indicada nos metadados
  * se os dados estão bem preenchidos (sem colunas inteiras nulas)

