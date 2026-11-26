### Evolução de Schema: Gerenciando Mudanças Estruturais em Pipelines Modernos

**Objetivo:** Compreender o que é evolução de esquema (*schema evolution*), os tipos de alterações estruturais mais comuns e como conectores, analisadores de formato, motores de processamento e tabelas (como Delta Lake e Schema Registry) lidam com essas mudanças sem interromper pipelines.
**Público-alvo:** Engenheiros de Dados, Desenvolvedores Backend e Arquitetos de Dados.
**Tempo estimado de leitura:** 18 minutos
**Pré-requisitos:** Fundamentos de Pipelines (`fundamentos-de-pipelines.md`) e Arquitetura Medallion (`arquitetura-medallion.md`).

--------------------------------------------------------------------------------

#### 1. Contextualização

Em ecossistemas modernos de dados — especialmente ao lidar com dados semiestruturados (JSON), fluxos contínuos de eventos (Kafka) ou integrações com APIs de terceiros — a estrutura dos dados raramente permanece estática. Aplicações evoluem continuamente: novos atributos são adicionados aos eventos, campos antigos deixam de ser enviados, nomes de colunas são ajustados ou tipos numéricos precisam ser ampliados.

Quando um pipeline de dados não está preparado para lidar com essas modificações, qualquer alteração na origem pode causar falhas abruptas em produção, perda silenciosa de dados ou quebra de tabelas analíticas. A **evolução de schema (*schema evolution*)** é a capacidade de um sistema adaptar-se a essas mudanças estruturais ao longo do tempo, sustentando pipelines resilientes e de longa duração sem exigir intervenções manuais constantes.

--------------------------------------------------------------------------------

#### 2. Conceitos Fundamentais

##### 2.1. Tipos Comuns de Alteração de Esquema

As modificações estruturais mais frequentes em fontes e tabelas analíticas dividem-se em cinco categorias:

1. **Novas colunas:** Adição de campos não definidos anteriormente (com eventual preenchimento padrão ou `NULL` para registros antigos).
2. **Renomeação de colunas:** Alteração do identificador de um campo (ex.: `name` para `full_name`).
3. **Colunas removidas:** Retirada de colunas que não existem mais no esquema da fonte ou tabela.
4. **Ampliação de tipo (*Type Widening*):** Conversão de um tipo para outro mais amplo e compatível (ex.: `INT` para `DOUBLE`).
5. **Outras alterações de tipo:** Mudanças incompatíveis entre tipos distintos (ex.: `INT` para `STRING`), que normalmente exigem reescrita ou tratamento especial.

##### 2.2. Os Quatro Componentes Independentes da Evolução

Em plataformas modernas como o Databricks, a evolução de esquema não é gerenciada por um único interruptor global, mas por **quatro categorias independentes de componentes** que precisam estar alinhadas:

```text
[ 1. Conectores ] ──> [ 2. Analisadores de Formato ] ──> [ 3. Engine ] ──> [ 4. Conjunto de Dados ]
 (Auto Loader,         (from_json, from_avro,             (Structured       (Tabelas Delta, Views,
  Kafka, Delta, CDC)    from_protobuf, from_csv)           Streaming)        Materialized Views)
```

Por exemplo, ao ingerir dados com **Auto Loader** para uma **tabela Delta**, existem dois esquemas persistidos: o esquema rastreado pelo Auto Loader e o esquema da tabela Delta de destino. Quando o Auto Loader evolui seu esquema, a tabela Delta também precisa evoluir (via `mergeSchema` ou comando DDL) para que a gravação não falhe.

##### 2.3. Comportamento por Conector e Analisador de Formato

| Componente | Novas Colunas | Renomeação / Remoção | Ampliação de Tipo (*Type Widening*) | Outras Alterações de Tipo |
| ------ | ------ | ------ | ------ | ------ |
| **Auto Loader** | Suportado via `cloudFiles.schemaEvolutionMode` (requer reinício após detecção). | Renomeação tratada como nova coluna + `NULL` na antiga; remoção como exclusão lógica (`NULL`). | Suportado com `addNewColumnsWithTypeWidening`. | Capturado em `rescuedDataColumn` (modo `rescue`) ou exige ajuste manual. |
| **Conector Delta (Streaming)** | Suportado automaticamente com `mergeSchema`. | Suportado com mapeamento de colunas (`column mapping`) + `schemaTrackingLocation` e flags Spark (`allowSourceColumnRename` / `allowSourceColumnDrop`). | Suportado com `mergeSchema` + `delta.enableTypeWidening`. | Não suportado nativamente em streaming. |
| **Conectores Kafka / Kinesis / Pub/Sub** | Retornam bloco binário; evolução delegada ao analisador de formato. | Delegado ao analisador de formato. | Delegado ao analisador de formato. | Delegado ao analisador de formato. |
| **Conectores SaaS e CDC** | Adaptação com reinicialização automática. | Renomeação tratada como nova coluna; remoção como `NULL`. | Exige *refresh* completa. | Exige *refresh* completa. |
| **`from_avro` / `from_protobuf`** | Gerenciado via **Confluent Schema Registry** (ou atualização manual). | Gerenciado via Schema Registry. | Gerenciado via Schema Registry. | Gerenciado via Schema Registry. |
| **`from_csv` / `from_xml`** | Não suportado. | Não suportado. | Não suportado. | Não suportado. |

##### 2.4. Comportamento nos Datasets de Destino (Tabelas Delta, Streaming e Views)

* **Tabelas Delta:**
  * **Novas colunas:** Evoluem automaticamente com `mergeSchema = true`, sem reescrever a tabela.
  * **Renomeação e Remoção:** Suportadas via `ALTER TABLE` DDL sem reescrita física quando o **mapeamento de colunas (*column mapping*)** está ativado.
  * **Ampliação de tipo:** Aplicada automaticamente quando `mergeSchema` e `delta.enableTypeWidening` estão habilitados, ou manualmente via `ALTER TABLE`.
  * **Outras alterações de tipo:** Exigem reescrita completa da tabela com a opção `overwriteSchema`.
* **Visões Materializadas (*Materialized Views*):** Qualquer mudança no esquema ou na consulta de definição aciona um recálculo completo.
* **Views:** Podem usar modos como `SCHEMA EVOLUTION` ou `SCHEMA TYPE EVOLUTION` para acompanhar alterações automaticamente quando não há lista explícita de colunas (`column_list`).

--------------------------------------------------------------------------------

#### 3. Aplicação Prática: O Cenário TechStore

No barramento de eventos da **TechStore**, o microsserviço de usuários publica registros em um tópico Kafka serializados em **Apache Avro**, com contratos gerenciados no **Confluent Schema Registry**.

Em uma nova versão do aplicativo, o time de produto adiciona o campo `loyalty_tier` (nível de fidelidade) ao evento de cadastro. Como o pipeline de ingestão para a camada Bronze utiliza:
1. O conector Kafka (que entrega o payload binário);
2. O analisador `from_avro` conectado ao Schema Registry com `avroSchemaEvolutionMode = "restart"` (padrão *fail-fast* para reiniciar e adotar o novo esquema);
3. A escrita em tabela Delta com `.option("mergeSchema", "true")`;

O pipeline detecta o novo campo registrado no Schema Registry, atualiza o plano de execução e incorpora a coluna `loyalty_tier` na tabela Bronze sem necessidade de reescrever o histórico ou alterar manualmente o código do pipeline.

--------------------------------------------------------------------------------

#### 4. Exemplo Técnico: Ingestão Kafka + Avro Schema Registry + Delta Lake

O código PySpark abaixo ilustra a configuração coordenada entre conector Kafka, decodificação Avro com Schema Registry e evolução aditiva em tabela Delta:

```python
from pyspark.sql.functions import col
from pyspark.sql.avro.functions import from_avro

# 1. Leitura do tópico Kafka (retorna bloco binário)
raw_df = (
    spark.readStream
    .format("kafka")
    .option("kafka.bootstrap.servers", "<broker_server:port>")
    .option("subscribe", "techstore.users")
    .option("startingOffsets", "earliest")
    .load()
)

# 2. Decodificação Avro integrada ao Confluent Schema Registry
decoded_df = from_avro(
    data=col("value"),
    jsonFormatSchema=None,
    subject="techstore.users-value",
    schemaRegistryAddress="<schema_registry_url>",
    options={
        "avroSchemaEvolutionMode": "restart",  # Reinicia ao detectar mudança de esquema no Registry
        "mode": "FAILFAST"
    }
).alias("payload")

bronze_df = raw_df.select(decoded_df, "timestamp").select("payload.*", "timestamp")

# 3. Escrita em tabela Delta habilitando evolução de esquema aditiva (novas colunas)
(
    bronze_df.writeStream
    .format("delta")
    .option("checkpointLocation", "/checkpoints/bronze_users")
    .outputMode("append")
    .option("mergeSchema", "true")
    .trigger(availableNow=True)
    .toTable("catalog.bronze.users")
)
```

--------------------------------------------------------------------------------

#### 5. Boas Práticas e Erros Comuns

##### Boas Práticas
* **Configure `rescuedDataColumn` no Auto Loader:** Garante que campos inesperados ou incompatibilidades de tipo não sejam descartados silenciosamente, permitindo inspeção e recuperação posterior.
* **Habilite `column mapping` em tabelas Delta críticas:** Permite renomear ou remover colunas via metadados (`ALTER TABLE`) sem o custo de reescrever terabytes de arquivos Parquet.
* **Use um Schema Registry para streaming:** Centralize contratos Avro/Protobuf no Schema Registry para validar compatibilidade antes que eventos incompatíveis cheguem ao pipeline.

##### Erros Comuns
* **Habilitar `mergeSchema` sem alinhar o conector/parser:** Como cada componente é independente, ativar a evolução apenas na tabela Delta não impede falhas no `from_json` ou no motor de streaming.
* **Confundir `mergeSchema` com suporte a qualquer mudança:** `mergeSchema` cobre adições e ampliações compatíveis (quando habilitado), mas não resolve alterações destrutivas de tipo (ex.: `INT` → `STRING`) sem `overwriteSchema`.
* **Ignorar a reinicialização de planos em Structured Streaming:** Em streaming, o plano reutiliza o esquema da fase de planejamento; mudanças de origem exigem reinício da consulta para replanejamento.

--------------------------------------------------------------------------------

#### 6. Aplicação no Produto

Tratar a evolução de schema como parte da arquitetura traz benefícios diretos para a velocidade de entrega do produto:
* **Deploy contínuo sem quebras analíticas:** Squads de produto podem adicionar novos atributos de telemetria ou negócio sem paralisar os pipelines da Engenharia de Dados.
* **Preservação de dados inesperados:** Mecanismos como `rescuedDataColumn` evitam perda de receita analítica ou métricas de conversão quando campos mudam de tipo inesperadamente na origem.
* **Manutenção previsível:** Separa mudanças aditivas seguras (automáticas) de mudanças disruptivas (governadas por contrato e reprocessamento controlado).

--------------------------------------------------------------------------------

#### 7. Resumo

* **Evolução de schema** é a capacidade de adaptar pipelines a novas colunas, renomeações, remoções e alterações/ampliações de tipo ao longo do tempo.
* A arquitetura envolve **quatro camadas independentes**: Conectores, Analisadores de Formato, Engines de Processamento e Datasets de Destino.
* Em **Delta Lake**, `mergeSchema` habilita evolução aditiva, `column mapping` permite renomear/remover colunas sem reescrita, `type widening` amplia tipos compatíveis e `overwriteSchema` permite reescrita completa em mudanças incompatíveis.
* Para fluxos Kafka/Avro/Protobuf, a integração com um **Schema Registry** coordena a evolução entre produtores e consumidores.

--------------------------------------------------------------------------------

#### 8. Para Aprofundar

* **Documentação Oficial:** *Evolução do esquema em Databricks* — Databricks on Google Cloud.
* **Documentação:** *Como funciona a evolução do esquema do Auto Loader* e *Mapeamento de colunas (Column Mapping) no Delta Lake*.
* **Referência:** *Confluent Schema Registry & Structured Streaming* — Integração com `from_avro` e `from_protobuf`.

--------------------------------------------------------------------------------

#### 9. Questões para Reflexão

1. Por que habilitar apenas `mergeSchema = "true"` na escrita de uma tabela Delta não é suficiente para garantir evolução automática quando os dados vêm de um tópico Kafka decodificado com `from_json`?
2. Qual a diferença operacional entre uma **ampliação de tipo (*type widening*)** e uma alteração arbitrária de tipo (como `INT` para `STRING`) em termos de reescrita de dados?
3. Em que situação o uso de `rescuedDataColumn` no Auto Loader protege o negócio contra perda de informações?
