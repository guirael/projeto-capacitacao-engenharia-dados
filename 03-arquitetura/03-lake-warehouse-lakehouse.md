### Data Warehouse, Data Lake e Data Lakehouse: Evolução e Critérios de Escolha

**Objetivo:** Compreender a evolução das arquiteturas de repositórios analíticos — do Data Warehouse tradicional ao Data Lake e ao Data Lakehouse — analisando vantagens, desvantagens, formatos abertos e critérios objetivos de escolha.
**Público-alvo:** Arquitetos de Soluções, Engenheiros de Dados, Desenvolvedores Backend e Líderes Técnicos.
**Tempo estimado de leitura:** 16 minutos
**Pré-requisitos:** Ciclo de Vida dos Dados (`ciclo-de-vida-dos-dados.md`).

--------------------------------------------------------------------------------

#### 1. Contextualização

À medida que as organizações passaram a coletar não apenas registros transacionais em tabelas relacionais, mas também logs de aplicações, eventos JSON, imagens e fluxos contínuos de sensores, o modelo clássico de armazenamento analítico começou a enfrentar limitações de custo e flexibilidade.

Ao longo das últimas décadas, a arquitetura de dados evoluiu em três gerações principais: o **Data Warehouse**, focado em dados estruturados e SQL previsível; o **Data Lake**, focado em armazenamento barato e variedade de formatos; e o **Data Lakehouse**, que unifica a flexibilidade do Lake com a governança, transações ACID e performance analítica do Warehouse. Entender esses trade-offs evita decisões guiadas por modismos e garante alinhamento entre orçamento, maturidade da equipe e objetivos de negócio.

--------------------------------------------------------------------------------

#### 2. Conceitos Fundamentais

##### 2.1. Evolução das Três Gerações de Armazenamento

```text
1ª Geração: Data Warehouse
   [ Fontes OLTP ] ──(ETL)──> [ Data Warehouse (Esquema Rígido / SQL Rápido) ]

2ª Geração: Data Lake
   [ Fontes Diversas ] ──(Load)──> [ Data Lake (Object Storage - Sem ACID nativo) ]

3ª Geração: Data Lakehouse
   [ Fontes Diversas ] ──> [ Object Storage (S3/GCS/Blob) ]
                                 |
                    [ Camada ACID (Delta Lake / Iceberg / Hudi) ]
                                 |
                    [ Motor Unificado (BI + SQL + Streaming + ML) ]
```

##### 2.2. Data Warehouse: O Clássico

O **Data Warehouse (DW)** é um repositório otimizado para análises em **dados estruturados**, utilizando esquema pré-definido na escrita (**Schema-on-Write**). Exemplos incluem Teradata, Oracle, Snowflake, Google BigQuery e Amazon Redshift.

* **Vantagens:**
  * **Performance SQL previsível:** Consultas analíticas complexas executam com alta velocidade.
  * **Maturidade:** Ferramentas, conectores e práticas de mercado bem estabelecidas.
  * **Simplicidade:** A plataforma abstrai grande parte da complexidade de infraestrutura.
  * **Suporte Enterprise:** Forte respaldo de fornecedores e recursos consolidados de compliance.
* **Desvantagens:**
  * **Custo elevado:** Licenciamento e cobrança por TB armazenado ou processado podem crescer rapidamente.
  * **Rigidez estrutural:** O esquema pré-definido dificulta adaptações rápidas.
  * ***Vendor lock-in*:** Migrar grandes volumes e lógicas entre fornecedores proprietários é complexo.
  * **Limitação de formatos:** Suporte restrito para dados semiestruturados e não estruturados.

##### 2.3. Data Lake: Armazenamento Massivo e Flexível

O **Data Lake** baseia-se em armazenamento de objetos em nuvem de baixo custo (AWS S3, Google Cloud Storage, Azure Blob), retendo dados estruturados, semiestruturados e não estruturados em seu formato nativo (**Schema-on-Read**). Apesar da economia e flexibilidade, Data Lakes puros sofrem com a ausência de transações ACID nativas, dificuldade em executar atualizações/exclusões pontuais e alto risco de degradação sem governança adequada.

##### 2.4. Data Lakehouse: O Modelo Unificado

O **Data Lakehouse** combina o armazenamento de baixo custo do Data Lake (object storage) com as capacidades de gerenciamento e confiabilidade do Data Warehouse — incluindo **transações ACID**, versionamento de dados (**Time Travel**) e boa performance analítica. Isso é viabilizado por formatos de tabela abertos (*Open Table Formats*) como **Delta Lake**, **Apache Iceberg** e **Apache Hudi**.

* **Vantagens:**
  * **Custo de armazenamento:** Até **10x mais barato** em object storage comparado a Data Warehouses tradicionais.
  * **Flexibilidade total:** Suporta dados estruturados, semiestruturados (JSON, logs) e não estruturados (imagens, áudios).
  * **Plataforma unificada:** Atende *batch*, *streaming*, BI e Machine Learning/IA sobre a mesma base de dados.
  * **Padrões abertos (*Open-source*):** Reduz drasticamente o *vendor lock-in*, mantendo portabilidade.
* **Desvantagens:**
  * **Maior complexidade:** Exige gerenciar mais componentes arquiteturais.
  * **Maturidade em evolução:** Ecossistema mais recente em comparação a DWs legados.
  * **Performance:** Consultas SQL puras podem exigir otimização adicional frente a Warehouses altamente especializados.
  * **Necessidade de expertise:** Demanda engenheiros com domínio de stacks modernas.

##### 2.5. Comparativo Lado a Lado: Data Warehouse vs. Data Lakehouse

| Critério | Data Warehouse | Data Lakehouse |
| ------ | ------ | ------ |
| **Custo de Armazenamento** | Alto ($/TB) | Baixo (Object Storage) |
| **Tipos de Dados** | Predominantemente estruturados | Todos (estruturados, semi e não estruturados) |
| **Performance SQL** | Excelente | Boa (em rápida evolução) |
| **Suporte a ML / IA** | Limitado | Nativo |
| **Streaming** | Difícil | Nativo |
| ***Vendor Lock-in*** | Alto | Baixo (padrões abertos) |
| **Complexidade Operacional** | Baixa | Média |
| **Maturidade** | Alta | Média |

##### 2.6. Convergência e Arquiteturas Híbridas

O mercado atual caminha para a convergência: Data Warehouses tradicionais passaram a incorporar suporte a formatos abertos (como Snowflake com Apache Iceberg), enquanto Lakehouses evoluíram em performance SQL (como Databricks SQL Serverless). Na prática, muitas empresas operam em **modelo híbrido**, mantendo o Data Warehouse para BI crítico e compliance, e o Lakehouse para Machine Learning, streaming e análises exploratórias.

--------------------------------------------------------------------------------

#### 3. Aplicação Prática: O Cenário TechStore

A **TechStore** iniciou sua operação analítica com um Data Warehouse gerenciado para relatórios financeiros e de vendas, onde 95% das consultas eram SQL sobre tabelas estruturadas. No entanto, com o crescimento do aplicativo móvel, o volume de dados passou a crescer mais de 50% ao ano, incluindo logs de clique em JSON e imagens de catálogo para modelos de recomendação visual.

Os custos anuais de armazenamento e processamento no DW dispararam, e o time de Ciência de Dados enfrentava bloqueios para treinar modelos de ML diretamente sobre dados não estruturados. Seguindo uma abordagem pragmática, a TechStore executou uma Prova de Conceito (PoC) de **Data Lakehouse** em um caso de uso não crítico (análise de logs de navegação), comparou custos e latência reais e migrou gradualmente as cargas de ingestão e ML para o Lakehouse, mantendo o DW apenas onde o BI regulatório exigia.

--------------------------------------------------------------------------------

#### 4. Exemplo Técnico: Operações ACID e Time Travel no Lakehouse (Delta Lake)

O exemplo em Python/PySpark abaixo demonstra como um Data Lakehouse garante atomicidade (ACID) e consulta histórica (*Time Travel*) diretamente sobre armazenamento de objetos, superando a limitação de Data Lakes tradicionais:

```python
from delta.tables import DeltaTable

# 1. Gravação inicial no Lakehouse (Object Storage com camada ACID Delta)
df_vendas.write.format("delta").mode("overwrite").save("/lakehouse/silver/vendas")

# 2. Atualização segura (MERGE/UPSERT) com garantia ACID — sem corromper leituras simultâneas
delta_table = DeltaTable.forPath(spark, "/lakehouse/silver/vendas")
(
    delta_table.alias("target")
    .merge(df_atualizacoes.alias("source"), "target.order_id = source.order_id")
    .whenMatchedUpdateAll()
    .whenNotMatchedInsertAll()
    .execute()
)

# 3. Time Travel: Consultar exatamente o estado da tabela na versão 0 (auditoria)
df_versao_anterior = (
    spark.read.format("delta")
    .option("versionAsOf", 0)
    .load("/lakehouse/silver/vendas")
)
df_versao_anterior.show(5)
```

--------------------------------------------------------------------------------

#### 5. Boas Práticas e Erros Comuns

##### Boas Práticas
* **Decida com dados, não com *hype*:** Execute uma Prova de Conceito (PoC) em um caso de uso não crítico para comparar custo real e performance antes de migrar toda a plataforma.
* **Adote formatos de tabela abertos:** Utilize Delta Lake, Apache Iceberg ou Apache Hudi para garantir portabilidade e evitar aprisionamento tecnológico.
* **Avalie o perfil da equipe:** Considere se o time possui maturidade técnica para operar um Lakehouse ou se a simplicidade de um DW atende melhor ao momento atual.

##### Erros Comuns
* **Migrar para Lakehouse sem governança:** Sem catálogos e camadas definidas (como Medallion), o Lakehouse volta a apresentar os problemas de um Data Lake desorganizado.
* **Subestimar custos crescentes em Data Warehouses:** Manter terabytes de logs brutos e dados não agregados dentro de DWs proprietários eleva drasticamente a fatura de nuvem.
* **Forçar Machine Learning pesado dentro de um DW tradicional:** Extrair grandes volumes constantemente para fora do DW gera gargalos de rede e custos extras de processamento.

--------------------------------------------------------------------------------

#### 6. Aplicação no Produto

A escolha correta da arquitetura de repositório impacta diretamente a sustentabilidade do produto:
* **Para Startups e Scale-ups:** Iniciar com um **Data Lakehouse** reduz o custo inicial, oferece flexibilidade para experimentar novos formatos de dados e escala naturalmente com o crescimento.
* **Para Empresas Enterprise:** Avaliar a transição para o Lakehouse torna-se estratégico quando os custos do DW ultrapassam patamares elevados (ex.: >$500K/ano), quando projetos de ML ficam bloqueados ou quando o volume de dados cresce acima de 50% ao ano.
* **Para Indústrias Reguladas:** Data Warehouses ainda oferecem vantagem em maturidade e compliance imediato, embora o Lakehouse venha reduzindo rapidamente essa diferença.

--------------------------------------------------------------------------------

#### 7. Resumo

* **Data Warehouse:** Ideal para dados estruturados, workloads 90%+ SQL, equipes enxutas e alta exigência de compliance, porém com maior custo e rigidez.
* **Data Lake:** Armazenamento barato para qualquer tipo de dado (*Schema-on-Read*), mas sem transações ACID nativas.
* **Data Lakehouse:** Unifica o baixo custo do object storage com transações ACID, *Time Travel*, suporte nativo a ML/streaming e padrões abertos (Delta Lake, Iceberg, Hudi).
* Não existe arquitetura única: **modelos híbridos** combinam DW para BI crítico e Lakehouse para ML e exploração.

--------------------------------------------------------------------------------

#### 8. Para Aprofundar

* **Artigo:** *Data Lakehouse vs Data Warehouse: Qual Escolher em 2025?* — Techrom.
* **Guia Interno:** *Fundamentos e Ciclo de Vida dos Dados* (`ciclo-de-vida-dos-dados.md`).
* **Documentação:** Apache Iceberg & Delta Lake — Especificações de Open Table Formats.

--------------------------------------------------------------------------------

#### 9. Questões para Reflexão

1. Se a sua organização possui 95% de cargas baseadas em SQL estruturado e uma equipe pequena sem engenheiros especializados em sistemas distribuídos, qual arquitetura oferece melhor retorno imediato?
2. Como os formatos de tabela abertos (Delta Lake, Iceberg, Hudi) resolvem o problema do *vendor lock-in* em comparação aos Data Warehouses tradicionais?
3. Em que momento do crescimento de um produto digital justifica-se sair de um Data Warehouse puro para uma arquitetura híbrida ou baseada em Lakehouse?
