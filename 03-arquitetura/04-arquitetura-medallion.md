### Arquitetura Medallion: Organização Progressiva de Dados em Camadas

**Objetivo:** Compreender o padrão arquitetural Medallion (Bronze, Silver e Gold) no contexto de Data Lakehouses, entendendo o papel de cada camada, a aplicação de ELT, o suporte a processamento batch e streaming e sua compatibilidade com Data Mesh.
**Público-alvo:** Engenheiros de Dados, Arquitetos de Dados, Desenvolvedores Backend e Engenheiros de Analytics.
**Tempo estimado de leitura:** 16 minutos
**Pré-requisitos:** Ciclo de Vida dos Dados (`ciclo-de-vida-dos-dados.md`) e Modelagem Dimensional (`modelagem-dimensional.md`).

--------------------------------------------------------------------------------

#### 1. Contextualização

Com a popularização dos Data Lakes, muitas organizações passaram a armazenar grandes volumes de dados brutos em armazenamento de objetos de baixo custo. Porém, sem uma organização lógica clara e sem controle de qualidade progressivo, esses repositórios rapidamente se degradavam em ambientes desgovernados (*data swamps*), dificultando a reutilização de dados entre times de BI, Ciência de Dados e Machine Learning.

A **Arquitetura Medallion** (também chamada de arquitetura *multi-hop*) surgiu como um padrão de design lógico para Data Lakehouses visando resolver exatamente esse problema: estruturar e elevar incrementalmente a qualidade dos dados à medida que eles fluem por três camadas distintas — **Bronze**, **Silver** e **Gold** — garantindo governança, auditabilidade e performance.

--------------------------------------------------------------------------------

#### 2. Conceitos Fundamentais

##### 2.1. O que é a Arquitetura Medallion?

A **Arquitetura Medallion** organiza os dados de um Lakehouse em três camadas sequenciais, nas quais cada estágio refina a estrutura, a limpeza e a modelagem dos registros:

```text
[ Fontes Externas ] ──(Ingestão/CDC)──> [ BRONZE ] ──(Limpeza/Conformação)──> [ SILVER ] ──(Agregação/BI)──> [ GOLD ]
  (OLTP, APIs, IoT)                     (Dados Brutos)                        (Visão Corporativa)             (Pronto p/ Consumo)
```

Esse fluxo promove reutilização de dados, governança centralizada e pontos de entrada bem definidos para diferentes perfis de consumidores.

##### 2.2. As Três Camadas em Detalhe

| Camada | Papel Principal | Estrutura e Modelagem | Transformações Aplicadas | Consumidores Típicos |
| ------ | ------ | ------ | ------ | ------ |
| **Bronze (Raw)** | Repositório fiel e imutável dos dados de origem (*as-is*). | Mantém a estrutura original da fonte + metadados (data/hora de carga, ID do processo). | Nenhuma transformação destrutiva; foco em ingestão rápida e CDC. | Pipelines de Engenharia de Dados e auditoria. |
| **Silver (Cleansed / Conformed)** | Visão corporativa unificada (*Enterprise view*) das entidades e transações. | Dados padronizados, desduplicados e conformados (modelos próximos a 3NF ou Data Vault). | Limpeza mínima (*just-enough*), validação, matching e merge entre fontes. | Analistas avançados, Cientistas de Dados e pipelines para a Gold. |
| **Gold (Curated / Serving)** | Camada de apresentação otimizada para consumo de negócio e leitura rápida. | Modelos desnormalizados voltados à leitura (ex.: Star Schema de Kimball ou Data Marts). | Regras de negócio complexas, agregações e métricas finais de qualidade. | Ferramentas de BI, dashboards executivos, ML e aplicações. |

###### Camada Bronze: Auditabilidade e Reprocessamento
A camada Bronze funciona como um arquivo histórico fiel (*cold storage* ou histórico completo) do que veio dos sistemas externos. Ao preservar o dado bruto exatamente como chegou — acrescido apenas de colunas de metadados como `load_timestamp` e `process_id` — ela viabiliza **linhagem de dados (*data lineage*)**, **auditabilidade** e **reprocessamento completo** a qualquer momento, sem precisar consultar ou sobrecarregar novamente os sistemas operacionais de origem.

###### Camada Silver: Visão Unificada com ELT
Na transição da Bronze para a Silver, o padrão predominante é o **ELT** (*Extract, Load, Transform*), e não o ETL rígido tradicional. Aplicam-se apenas transformações e limpezas mínimas (*just-enough*) para integrar diferentes fontes em entidades mestras consistentes (como clientes mestres, lojas e transações sem duplicidade), priorizando velocidade e agilidade na disponibilização dos dados para análises exploratórias e Ciência de Dados.

###### Camada Gold: Consumo em Alta Performance
A camada Gold organiza os dados em bases específicas por projeto ou domínio (como *Customer Analytics*, *Inventory Analytics*, *Customer Segmentation* ou *Sales Analytics*). Aqui são aplicadas as regras de negócio finais e modelos desnormalizados com poucos `JOIN`s (como **Star Schemas**), otimizando o tempo de resposta em relatórios e pipelines de Machine Learning.

##### 2.3. Batch, Streaming e Compatibilidade com Data Mesh

* **Batch e Streaming no mesmo padrão:** A arquitetura Medallion não se restringe a cargas em lote. Em plataformas modernas (como Databricks Lakeflow / Spark Declarative Pipelines com tabelas de streaming e *materialized views*), o fluxo Bronze → Silver → Gold pode operar tanto em *batch* quanto de forma incremental contínua (*streaming*).
* **Compatibilidade com Data Mesh:** Como as tabelas Bronze e Silver podem alimentar múltiplos fluxos em relação **um-para-muitos (1:N)**, uma mesma tabela Silver corporativa pode servir de base para diversos produtos de dados independentes na camada Gold, alinhando-se aos princípios de **Data Mesh**.
* **Benefícios no Lakehouse:** Aliada a formatos de tabela com suporte a **transações ACID** e **Time Travel** (como Delta Lake), a arquitetura permite criar pipelines incrementais simples, auditar alterações e reconstruir tabelas derivadas a partir dos dados brutos sempre que necessário.

--------------------------------------------------------------------------------

#### 3. Aplicação Prática: O Cenário TechStore

Na **TechStore**, os dados de vendas chegam de múltiplas frentes: eventos de checkout do microsserviço de pedidos (via CDC/Kafka), logs de navegação do aplicativo e dados de estoque do ERP.

Aplicando a Arquitetura Medallion:
1. **Bronze (`bronze_orders_raw`):** Recebe os payloads JSON brutos de pedidos exatamente como emitidos pela origem, adicionando `ingested_at` e `source_system`. Se uma regra de cálculo de desconto mudar no futuro, todo o histórico pode ser reprocessado a partir daqui.
2. **Silver (`silver_orders_conformed`):** Remove eventos duplicados entregues pelo Kafka, converte timestamps para UTC, padroniza códigos de moeda e cruza os pedidos com o cadastro mestre de clientes.
3. **Gold (`gold_sales_star_schema` / `gold_daily_revenue`):** Gera o modelo dimensional em Star Schema para os painéis de BI e tabelas agregadas de receita diária por região e categoria para a diretoria.

--------------------------------------------------------------------------------

#### 4. Exemplo Técnico: Fluxo Medallion com PySpark / Delta Lake

O exemplo abaixo ilustra a progressão lógica entre as três camadas utilizando PySpark e Delta Lake:

```python
from pyspark.sql import functions as F

# 1. CAMADA BRONZE: Ingestão bruta "as-is" com metadados de auditoria
df_bronze = (
    spark.readStream.format("cloudFiles")
    .option("cloudFiles.format", "json")
    .load("/data/raw/orders/")
    .withColumn("ingested_at", F.current_timestamp())
    .withColumn("source_file", F.input_file_name())
)
df_bronze.writeStream.format("delta").option("checkpointLocation", "/chk/bronze_orders").toTable("bronze.orders")

# 2. CAMADA SILVER: Limpeza "just-enough", desduplicação e padronização
df_silver = (
    spark.read.table("bronze.orders")
    .filter(F.col("order_id").isNotNull() & (F.col("amount") > 0))
    .dropDuplicates(["order_id"])
    .withColumn("order_date", F.to_date(F.col("event_timestamp")))
    .select("order_id", "customer_id", "category", "amount", "order_date", "ingested_at")
)
df_silver.write.format("delta").mode("overwrite").saveAsTable("silver.orders_conformed")

# 3. CAMADA GOLD: Agregação de negócio pronta para BI
df_gold = (
    spark.read.table("silver.orders_conformed")
    .groupBy("order_date", "category")
    .agg(
        F.count("order_id").alias("total_orders"),
        F.sum("amount").alias("total_revenue")
    )
)
df_gold.write.format("delta").mode("overwrite").saveAsTable("gold.daily_sales_by_category")
```

--------------------------------------------------------------------------------

#### 5. Boas Práticas e Erros Comuns

##### Boas Práticas
* **Mantenha a camada Bronze imutável:** Nunca aplique filtros que descartem registros na ingestão inicial; preserve tudo para auditoria e reprocessamento.
* **Aplique transformações pesadas apenas da Silver para a Gold:** Mantenha a Silver ágil e reutilizável por diferentes times, deixando agregações específicas de projeto para a Gold.
* **Use formatos com transações ACID:** Utilize Delta Lake, Apache Iceberg ou formatos equivalentes para garantir leituras consistentes e *Time Travel* entre camadas.

##### Erros Comuns
* **Conectar dashboards de BI diretamente na camada Bronze:** Obriga ferramentas analíticas a lidar com JSONs brutos, duplicidades e dados não validados, degradando performance e confiabilidade.
* **Duplicar regras de negócio na Silver para cada departamento:** Transforma a Silver em um conjunto de silos específicos, perdendo seu propósito de visão corporativa única.
* **Não registrar metadados de ingestão na Bronze:** Dificulta rastrear quando e por qual processo um lote defeituoso entrou no Lakehouse.

--------------------------------------------------------------------------------

#### 6. Aplicação no Produto

A adoção da Arquitetura Medallion traz ganhos diretos para times de produto e negócio:
* **Consolidação *pan-EDW*:** Permite unir dados antes isolados em Data Marts tradicionais com novas fontes (como eventos de IoT, manufatura ou logs digitais) em uma mesma plataforma analítica.
* **Autonomia para diferentes perfis:** Cientistas de dados exploram a camada Silver para treinar modelos, enquanto analistas de negócio consomem métricas prontas e governadas na camada Gold.
* **Resiliência a mudanças de regra:** Se uma métrica de negócio for redefinida, basta reprocessar da Silver ou da Bronze para a Gold sem impactar os bancos operacionais da aplicação.

--------------------------------------------------------------------------------

#### 7. Resumo

* A **Arquitetura Medallion** (*multi-hop*) organiza o Lakehouse em **Bronze** (bruto), **Silver** (limpo e conformado) e **Gold** (agregado e pronto para consumo).
* Segue tipicamente o modelo **ELT**, aplicando limpeza mínima até a Silver e regras de negócio complexas até a Gold.
* Suporta tanto **batch** quanto **streaming**, além de ser compatível com arquiteturas de **Data Mesh** (relação 1:N entre camadas).
* Garante **linhagem**, **auditabilidade** e capacidade de **reprocessamento** a partir dos dados originais preservados na Bronze.

--------------------------------------------------------------------------------

#### 8. Para Aprofundar

* **Artigo Técnico:** *What is Medallion Architecture?* — Databricks.
* **Documentação:** *Combine streaming tables and materialized views in a single pipeline* — Databricks.
* **Artigo:** *How Incremental ETL Makes Life Simpler With Data Lakes* — Databricks Blog.

--------------------------------------------------------------------------------

#### 9. Questões para Reflexão

1. Por que a camada Bronze deve preservar os dados exatamente como vieram da origem (*as-is*), mesmo quando contêm registros duplicados ou formatos inconsistentes?
2. Qual a diferença prática entre a modelagem aplicada na camada Silver (visão corporativa) e a modelagem aplicada na camada Gold (consumo de BI)?
3. Como o uso de transações ACID e *Time Travel* no Lakehouse fortalece a confiabilidade de um pipeline Medallion?
