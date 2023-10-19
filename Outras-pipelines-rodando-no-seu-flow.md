* Contexto: Ocorreu durante a última sprint que a pipeline do stf estava rodando dentro de todas as outras pipelines em produção. 

***

* Solução: Não pode haver código python dentro de nenhum flow. Isso ocasiona que o bloco de código python seja reproduzido em todos os outros flows de maneira automática, aumentando o tempo e o processamento dos dados.