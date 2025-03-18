# Nova Arquitetura de Integração com DBT

## Introdução
Nossa integração com o DBT (Data Build Tool) passou por uma importante evolução arquitetural. Este documento explica as mudanças implementadas e seus benefícios para o processo de desenvolvimento e teste de modelos de dados.

## Evolução da Arquitetura: RPC para CLI

### Arquitetura Anterior (RPC)
```mermaid
graph TD
    A[Pipeline Prefect] --> B[Cliente DBT RPC]
    B --> C[Servidor DBT RPC]
    C --> D[Modelos DBT]
    C --> E[BigQuery]
    
    style C fill:#f96,stroke:#333,stroke-width:2px
    style B fill:#69f,stroke:#333,stroke-width:2px
```

Na arquitetura anterior:
- Um servidor DBT-RPC precisava estar em execução continuamente
- Os pipelines se conectavam ao servidor através do cliente DBT RPC
- O servidor intermediava todas as comunicações com o DBT

### Nova Arquitetura (CLI)
```mermaid
graph TD
    A[Pipeline Prefect] --> B[dbtRunner CLI]
    B --> C[Modelos DBT]
    B --> D[BigQuery]
    
    style B fill:#69f,stroke:#333,stroke-width:2px
```

Na nova arquitetura:
- Eliminamos a camada intermediária do servidor RPC
- Os pipelines interagem diretamente com o DBT via `dbtRunner`
- O fluxo é mais direto e transparente
- Os logs e resultados são processados no próprio pipeline
- A infraestrutura é significativamente mais simples
- Maior flexibilidade para testar modelos em desenvolvimento em branches específicas

## Novo Fluxo de Execução
```mermaid
sequenceDiagram
    participant U as Usuário
    participant P as Pipeline Prefect
    participant G as Git Repo
    participant D as DBT CLI
    participant E as Env Vars
    participant B as BigQuery
    U->>P: Executa Flow (opcionalmente com parâmetro branch)
    P->>G: Clona repositório DBT na branch especificada
    P->>E: Verifica variáveis de ambiente para credenciais
    P->>P: Configura profiles.yml
    P->>D: Instala dependências
    P->>D: Executa comando DBT
    D->>B: Processa modelos
    B-->>D: Retorna resultados
    D-->>P: Processa logs e resultados
    P-->>U: Exibe logs detalhados
```

O novo fluxo de execução:
1. O usuário inicia o fluxo Prefect (podendo especificar uma branch específica)
2. O repositório com modelos DBT é clonado localmente na branch especificada
3. O sistema verifica variáveis de ambiente para credenciais
4. O arquivo `profiles.yml` é configurado (com credenciais de ambiente ou arquivo personalizado)
5. As dependências DBT são instaladas localmente
6. Os comandos DBT são executados diretamente via CLI
7. Os resultados e logs são processados e apresentados ao usuário

## Melhorias para Desenvolvimento Local

### Autenticação e Personalização de Credenciais
```mermaid
graph TD
    A[Início do Flow] --> B{custom_keyfile_path fornecido?}
    B -->|Sim| C[Encontra profiles.yml]
    B -->|Não| F[Verifica variável de ambiente]
    C --> D[Atualiza keyfile no profiles.yml]
    F --> G{Usar credenciais de ambiente?}
    G -->|Sim| H[Atualiza profiles.yml para usar OAuth]
    G -->|Não| I[Mantém configuração original]
    D --> E[Instala dependências DBT]
    H --> E
    I --> E
    E --> J[Executa comando DBT]
```

A nova implementação permite múltiplas opções de autenticação:
- O parâmetro `custom_keyfile_path` permite especificar o caminho para credenciais locais
- A função `_update_profiles_for_env_credentials` configura profiles.yml para usar autenticação OAuth com variáveis de ambiente
- O parâmetro `use_env_credentials` (padrão: True) controla se deve usar autenticação baseada em ambiente
- Elimina a necessidade de arquivos de credenciais no disco, aumentando a segurança
- O sistema detecta automaticamente o tipo de autenticação necessário

### Tratamento Aprimorado de Erros
```mermaid
graph TD
    A[Execução do comando DBT] --> B{Comando bem-sucedido?}
    B -->|Sim| C[Registra sucesso]
    B -->|Não| D[Extrai mensagens de erro]
    D --> E[Processa arquivo de log]
    D --> F[Verifica erros de compilação]
    D --> G[Verifica erros nos modelos]
    E --> H[Formata mensagens de erro]
    F --> H
    G --> H
    H --> I[Exibe erro detalhado no Prefect UI]
```

O sistema de tratamento de erros foi refeito:
- Extração de erros de múltiplas fontes no resultado do DBT
- Processamento do arquivo de log para obter informações detalhadas
- Formatação clara de mensagens, com erros numerados e em linhas separadas
- Inclusão de contexto adicional (comando executado, diretório de trabalho)
- Exibição na interface do Prefect

