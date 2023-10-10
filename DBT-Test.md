## Exemplos

### Conexão com diretórios

```yaml
models:
  - name: orders
    columns:
      - name: id_municipio
        tests:
          - relationships:
              to: ref('br_bd_diretorios_brasileiros__municipios')
              field: id_municipio
```

### Nenhum valor nulo na coluna

```yaml
models:
  - name: orders
    columns:
      - name: order_id
        tests:
          - not_null
```

### Chaves únicas

```yaml
models:
  - name: orders
    columns:
      - name: order_id
        tests:
          - unique
          - not_null
```

#### Chaves únicas com mais de uma coluna

```yaml
version: 2

models:
  - name: orders
    tests:
      - unique:
          column_name: "(country_code || '-' || order_id)" 
```
#### Chaves únicas com mais de uma coluna para bases grandes

```yaml
models:
  - name: orders
    tests:
      - dbt_utils.unique_combination_of_columns:
          combination_of_columns:
            - country_code
            - order_id
```
### A coluna não é inteiramente nula

```yaml
models:
  - name: orders
    columns:
      - name: id
        tests:
          - dbt_utils.not_null_proportion:
              at_least: 0.05
```


