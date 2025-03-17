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
    
    style B fill:#6f9,stroke:#333,stroke-width:2px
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
    participant B as BigQuery

    U->>P: Executa Flow (opcionalmente com parâmetro branch)
    P->>G: Clona repositório DBT na branch especificada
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
3. O arquivo `profiles.yml` é configurado (opcionalmente com credenciais personalizadas)
4. As dependências DBT são instaladas localmente
5. Os comandos DBT são executados diretamente via CLI
6. Os resultados e logs são processados e apresentados ao usuário

## Melhorias para Desenvolvimento Local

### Personalização de Credenciais

```mermaid
graph TD
    A[Início do Flow] --> B{custom_keyfile_path fornecido?}
    B -->|Sim| C[Encontra profiles.yml]
    B -->|Não| F[Usa configuração padrão]
    C --> D[Atualiza keyfile no profiles.yml]
    D --> E[Instala dependências DBT]
    F --> E
    E --> G[Executa comando DBT]
```

A nova implementação permite fácil customização de credenciais:
- O parâmetro `custom_keyfile_path` permite especificar o caminho para credenciais locais
- O sistema atualiza automaticamente o arquivo `profiles.yml`
- Apenas o perfil "default" e ambiente "dev" são modificados
- Não há necessidade de edição manual de arquivos de configuração

### Tratamento Aprimorado de Erros

```mermaid
graph TD
    A[Execução do comando DBT] --> B{Comando bem-sucedido?}
    B -->|Sim| C[Registra sucesso]
    B -->|Não| D[Extrai mensagens de erro]
    D --> E[Extrai erros dos logs]
    D --> F[Verifica erros de compilação]
    D --> G[Verifica erros nos modelos]
    E --> H[Formata mensagens de erro]
    F --> H
    G --> H
    H --> I[Exibe erro detalhado no Prefect UI]
```

O sistema de tratamento de erros foi completamente refeito:
- Extração de erros de múltiplas fontes no resultado do DBT
- Formatação clara de mensagens, com erros numerados e em linhas separadas
- Inclusão de contexto adicional (comando executado, diretório de trabalho)
- Exibição detalhada na interface do Prefect 

## Benefícios da Nova Arquitetura

```mermaid
mindmap
  root((Nova Arquitetura DBT))
    Simplicidade
      Menos componentes
      Arquitetura direta
      Menos pontos de falha
    Desenvolvimento
      Ciclo mais rápido
      Feedback imediato
      Credenciais locais fáceis
    Diagnóstico
      Logs detalhados
      Erros formatados
      Contexto completo
    Manutenção
      Menos infraestrutura
      Alinhado com práticas modernas
      Menor overhead operacional
```

Os principais benefícios incluem:
- **Simplicidade**: Arquitetura mais limpa com menos componentes para gerenciar
- **Melhor Desenvolvimento**: Ciclo de desenvolvimento mais ágil com feedback rápido
- **Diagnóstico Facilitado**: Logs detalhados e mensagens de erro claras
- **Independência**: Desenvolvedores podem trabalhar com credenciais locais facilmente
- **Manutenção Reduzida**: Menos infraestrutura para monitorar e manter

## Seleção de Branch para Desenvolvimento e Testes

Uma das vantagens mais importantes da nova arquitetura é a possibilidade de selecionar uma branch específica do repositório de queries-basedosdados para desenvolvimento e testes. Esta funcionalidade permite que os desenvolvedores testem suas alterações em um ambiente isolado antes de integrar ao branch principal.

```mermaid
sequenceDiagram
    participant D as Desenvolvedor
    participant F as Flow Prefect
    participant G as Git Repo
    participant B as BigQuery

    D->>D: Cria branch feature/nova-feature
    D->>D: Desenvolve modelos DBT
    D->>F: Executa flow com branch=feature/nova-feature
    F->>G: Clona repositório na branch especificada
    F->>F: Configura ambiente
    F->>B: Executa modelos DBT
    B-->>F: Retorna resultados
    F-->>D: Exibe resultados e logs
    D->>D: Refina modelos se necessário
    D->>G: Merge para main quando pronto
```
