# Map e Unmapped

A função `map` e `unmapped` são usadas no Prefect para lidar com o fluxo de controle de tarefas em paralelo.

`map`: A função `map` é usada para criar várias instâncias de uma tarefa com base em uma lista de entradas. Cada instância da tarefa é executada em paralelo e recebe um item da lista de entrada. Isso é útil quando você tem uma tarefa que precisa ser executada várias vezes com diferentes entradas.

`unmapped`: A função `unmapped` é usada em conjunto com` map` quando você quer que um argumento seja o mesmo para todas as instâncias da tarefa mapeada, em vez de ser mapeado para uma lista de entradas.

Maiores informações aqui: 
* [How can I map over a list of inputs?](https://discourse.prefect.io/t/how-can-i-map-over-a-list-of-inputs/104)



#  Mapear fluxos com vários valores de parâmetros?
Para lidar com os vários parâmetros, você precisa criar uma lista de dicionário.
Para maiores informações: 
* [How to map over flows with various parameter values?](https://discourse.prefect.io/t/how-to-map-over-flows-with-various-parameter-values/365)




# Lidando com Upstream_tasks em task.map()
Para lidar com upstream_tasks dentro da task.map(), você precisa colocar acrescentar um colchetes, da seguinte forma: 

* `upstream_tasks=[unmapped(wait_for_materialization)]`

Para maiores informações: 

* [Upstream tasks issue with Task.map](https://github.com/PrefectHQ/prefect/issues/2752)
