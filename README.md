# Engenharia de Dados para Desenvolvedores — Guia Prático e Arquitetural

Repositório de documentação técnica e trilha de aprendizado voltada para **desenvolvedores de software, arquitetos e engenheiros de dados** que desejam dominar os fundamentos, a arquitetura, a modelagem e a construção de pipelines de dados resilientes em produção.

---

## Objetivo do Curso

Na construção de **produtos direcionados por dados (*data-driven products*)**, os dados operacionais gerados pelas aplicações não são apenas subprodutos temporários de bancos transacionais, mas ativos estratégicos do negócio. Este material conecta a **Engenharia de Software** à **Engenharia de Dados**, capacitando o time técnico a:

* Compreender o ciclo de vida completo dos dados — da geração na aplicação ao servimento analítico.
* Tomar decisões de arquitetura e armazenamento alinhadas a custo, latência e escalabilidade.
* Modelar dados para sistemas operacionais (OLTP) e analíticos (OLAP) sem gerar débitos técnicos.
* Projetar pipelines resilientes, idempotentes e preparados para evolução de esquema.

---

## Público-Alvo e Pré-Requisitos

* **Público-alvo:** Desenvolvedores Backend, Fullstack, Arquitetos de Software, Engenheiros de Dados e Analistas Técnicos.
* **Pré-requisitos gerais:** Conhecimentos básicos em programação (Python), APIs REST/eventos e bancos de dados relacionais (SQL).

---

## Trilha Recomendada de Estudo

Embora as pastas estejam organizadas por **domínio temático**, a leitura recomendada segue uma **progressão lógica do simples ao avançado** — partindo da mentalidade e do ciclo de vida dos dados até padrões avançados de pipelines e resiliência:

### 1. Fundamentos (`fundamentos/`)
Base conceitual sobre o papel da Engenharia de Dados, o fluxo completo dos dados e a cultura organizacional orientada a dados.

| Ordem | Documento | Foco Principal | Tempo Est. |
| :---: | :--- | :--- | :---: |
| **1.1** | [O Papel da Engenharia de Dados](fundamentos/papel-da-engenharia-de-dados.md) | Mentalidade *data-driven*, OLTP vs. OLAP e impacto de decisões de código. | 15 min |
| **1.2** | [Ciclo de Vida dos Dados](fundamentos/ciclo-de-vida-dos-dados.md) | Os 5 estágios do ciclo de vida, *undercurrents* e formatos (CSV/JSON vs. Parquet). | 18 min |
| **1.3** | [Data Literacy](fundamentos/data-literacy.md) | Alfabetização em dados, níveis de competência e cultura organizacional. | 15 min |

### 2. Modelagem e Contratos (`modelagem/` e `arquitetura/`)
Como estruturar dados desde o banco operacional até camadas analíticas e garantir acordos explícitos entre produtores e consumidores.

| Ordem | Documento | Foco Principal | Tempo Est. |
| :---: | :--- | :--- | :---: |
| **2.1** | [Modelagem de Dados](modelagem/modelagem-de-dados.md) | Modelo Entidade-Relacionamento (MER), relacionamentos N:N e DDL em SQL. | 15 min |
| **2.2** | [Modelagem Dimensional](arquitetura/modelagem-dimensional.md) | Tabelas Fato e Dimensão, *Star Schema* vs. *Snowflake Schema* e *Surrogate Keys*. | 18 min |
| **2.3** | [Contratos de Dados](modelagem/contratos-de-dados.md) | Acordos explícitos de esquema, semântica e qualidade entre produtores e consumidores. | — |

### 3. Arquitetura de Dados (`arquitetura/`)
Escolha de repositórios analíticos e organização progressiva da qualidade dos dados em escala.

| Ordem | Documento | Foco Principal | Tempo Est. |
| :---: | :--- | :--- | :---: |
| **3.1** | [Fundamentos de Arquitetura](arquitetura/fundamentos-de-arquitetura.md) | Princípios arquiteturais para sistemas de dados escaláveis e desacoplados. | — |
| **3.2** | [Data Warehouse, Data Lake e Lakehouse](arquitetura/lake-warehouse-lakehouse.md) | Evolução dos repositórios, transações ACID, *Time Travel* e critérios de escolha. | 16 min |
| **3.3** | [Arquitetura Medallion](arquitetura/arquitetura-medallion.md) | Organização *multi-hop* em camadas Bronze, Silver e Gold com ELT. | 16 min |

### 4. Pipelines e Resiliência (`pipelines/` e `modelagem/`)
Padrões de ingestão, processamento temporal, tolerância a falhas e adaptação a mudanças estruturais.

| Ordem | Documento | Foco Principal | Tempo Est. |
| :---: | :--- | :--- | :---: |
| **4.1** | [ETL vs. ELT](pipelines/etl-e-elt.md) | Ordem das etapas, segurança de PII em trânsito, custos e casos de uso. | 16 min |
| **4.2** | [Batch vs. Streaming](pipelines/batch-e-streaming.md) | Lote, *micro-batch* e fluxo contínuo, *watermarks* e arquiteturas Lambda/Kappa. | 16 min |
| **4.3** | [Fundamentos de Pipelines](pipelines/fundamentos-de-pipelines.md) | Problema da escrita dupla (*Dual-Write*), *Transactional Outbox* e CDC (Debezium). | 20 min |
| **4.4** | [Idempotência em Pipelines](pipelines/idempotencia.md) | Retries seguros, *Delete-Write*, *Upsert/Merge* e *Watermarking*. | 15 min |
| **4.5** | [Evolução de Schema](modelagem/evolucao-de-schema.md) | Mudanças estruturais em conectores, *Schema Registry* e Delta Lake. | 18 min |

---

## Estrutura do Repositório

```text
.
├── README.md
├── 01-fundamentos/
│   ├── 01-papel-da-engenharia-de-dados.md
│   ├── 02-ciclo-de-vida-dos-dados.md
│   └── 03-data-literacy.md
├── 02-modelagem/
│   ├── 01-modelagem-de-dados.md
│   ├── 02-contratos-de-dados.md
│   └── 03-evolucao-de-schema.md
├── 03-arquitetura/
│   ├── 01-fundamentos-de-arquitetura.md
│   ├── 02-modelagem-dimensional.md
│   ├── 03-lake-warehouse-lakehouse.md
│   └── 04-arquitetura-medallion.md
└── 04-pipelines/
    ├── 01-etl-e-elt.md
    ├── 02-batch-e-streaming.md
    ├── 03-fundamentos-de-pipelines.md
    └── 04-idempotencia.md
```

---

## Padrão Didático dos Documentos

Todos os guias seguem os princípios de **Clareza, Concisão e Consistência** e compartilham a mesma estrutura progressiva:

1. **Contextualização:** O problema real que o conceito resolve.
2. **Conceitos Fundamentais:** Definições, diagramas em texto e tabelas comparativas.
3. **Aplicação Prática (Cenário TechStore):** Exemplos aplicados a um ecossistema unificado de e-commerce.
4. **Exemplo Técnico:** Código executável ou ilustrativo em **SQL** e **Python / PySpark**.
5. **Boas Práticas e Erros Comuns:** Recomendações diretas e armadilhas de produção.
6. **Aplicação no Produto:** Impacto prático no negócio e na engenharia.
7. **Resumo, Para Aprofundar e Questões para Reflexão:** Consolidação e referências.

---

## Manutenção e Contribuição

Esta documentação é um **ativo vivo**. Ao propor melhorias ou novos módulos:

* Mantenha a estrutura padronizada das 9 seções e o cenário de exemplo unificado (**TechStore**).
* Revise links relativos sempre que mover ou renomear arquivos.
* Atualize a tabela de trilha neste `README.md` quando adicionar novos documentos.
