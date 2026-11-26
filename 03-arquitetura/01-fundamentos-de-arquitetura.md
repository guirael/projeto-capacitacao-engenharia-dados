# Módulo 3: Pensamento Arquitetural em Engenharia de Dados

> **Objetivo:** Capacitar desenvolvedores de software a avaliar, projetar e selecionar padrões arquiteturais analíticos modernos (Data Warehouse, Data Lake, Data Lakehouse, Arquitetura Medallion, Modelagem Dimensional e Data Mesh), compreendendo trade-offs de custo, latência, complexidade e governança.
> **Público-alvo:** Desenvolvedores Backend, Fullstack, Arquitetos de Software e Engenheiros de Sistemas.
> **Tempo estimado de leitura:** 20 minutos
> **Pré-requisitos:** Módulo 1 (Mentalidade Orientada a Dados) e Módulo 2 (Fundamentos e Ciclo de Vida dos Dados).

---

## 1. Contextualização

À medida que um produto de software cresce e sua base de usuários se expande, os bancos de dados operacionais (OLTP) deixam de ser suficientes para suportar análises de negócios, relatórios em tempo real e modelos de aprendizado de máquina. Executar consultas analíticas pesadas — contendo agregação histórica, agrupamentos e junções de milhões de linhas — diretamente no banco de dados de produção degrada o desempenho das transações dos usuários e pode levar à paralisia total do sistema.

Para resolver o isolamento de carga, a engenharia de software tradicionalmente recorria à exportação periódica de dados para repositórios analíticos centralizados. No entanto, sem um **pensamento arquitetural em dados**, esses repositórios rapidamente se degeneram em estruturas rígidas, caras de manter ou em verdadeiros "pântanos de dados" (*data swamps*), onde a informação é armazenada sem qualidade, governança ou semântica clara.

O desafio moderno do desenvolvedor não é apenas "onde salvar o dado", mas como estruturar uma **arquitetura de dados resiliente, escalável e fracamente acoplada**. O pensamento arquitetural exige compreender como os diferentes paradigmas analíticos — do Data Warehouse tradicional ao Data Lakehouse e ao Data Mesh — se comportam, e como combinar padrões como a **Arquitetura Medallion** e a **Modelagem Dimensional** para entregar dados confiáveis ao produto.

---

## 2. Conceitos Fundamentais

### 2.1. Evolução dos Repositórios Analíticos: Data Warehouse, Data Lake e Data Lakehouse

A evolução do armazenamento analítico reflete o aumento no volume de dados e a necessidade de suportar dados não estruturados e análises avançadas:

| Paradigma | Características Principais | Tipos de Dados Suportados | Abordagem de Esquema | Principais Limitações |
| :--- | :--- | :--- | :--- | :--- |
| **Data Warehouse** | Armazenamento relacional centralizado, altamente otimizado para consultas SQL e Business Intelligence (BI). | Estruturados (Tabelas relacionais). | **Schema-on-Write:** O esquema deve ser definido rigorosamente antes da carga. | Custo elevado de armazenamento, inflexibilidade para evolução de esquemas e incapacidade de processar mídias/logs não estruturados. |
| **Data Lake** | Repositório em armazenamento de objetos distribuído (ex: AWS S3, Azure Blob, MinIO) que guarda dados brutos em grande escala. | Estruturados, Semiestruturados (JSON, XML) e Não Estruturados (Imagens, Áudios, Logs). | **Schema-on-Read:** A estrutura e a semântica são interpretadas no momento da leitura/consulta. | Ausência de transações ACID, falta de governança (risco de *data swamp*) e performance inconsistente em consultas analíticas. |
| **Data Lakehouse** | Camada aberta sobre armazenamento de objetos que adiciona suporte a transações ACID, versionamento de dados (*time travel*) e indexação colunar. | Estruturados, Semiestruturados e Não Estruturados. | **Schema Enforcement & Evolution:** Garante a qualidade na escrita enquanto permite evolução controlada. | Requer governança de metadados e mecanismos como Apache Iceberg, Delta Lake ou Apache Hudi. |

---

### 2.2. A Arquitetura Medallion (Bronze, Prata e Ouro)

A **Arquitetura Medallion** é um padrão de design para organização lógica dos dados dentro de um Data Lakehouse. Ela divide o fluxo de transformação em três camadas incrementais de qualidade:

```
[ Fontes OLTP / CDC / APIs ] 
            │
            ▼
┌─────────────────────────┐
│     CAMADA BRONZE       │  --> Dados Brutos (Raw / Ingestion)
│  (Append-Only, Native)  │      Preserva o histórico exatamente como veio da origem.
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│      CAMADA PRATA       │  --> Dados Limpos e Enriquecidos (Cleansed / Enriched)
│ (Validated, Deduplicated)│      Esquemas impostos, nulos tratados, chave de junção única.
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│       CAMADA OURO       │  --> Dados Curados para Negócio (Curated / Business-Ready)
│  (Dimensional / Aggs)   │      Modelados em Fatos e Dimensões para BI e Analytics.
└─────────────────────────┘
```

1. **Camada Bronze (Raw / Ingestão):**
   * *Propósito:* Ponto de entrada do ecossistema. Armazena os dados brutos exatamente como foram capturados da origem (JSONs, payloads de CDC, arquivos CSV).
   * *Regra de Ouro:* É uma camada imutável, *append-only* e auditável. Se um pipeline falhar downstream, a camada Bronze permite reprocessar todo o histórico sem reinterrogar os bancos operacionais.
2. **Camada Prata (Enriched / Cleansed):**
   * *Propósito:* Funciona como a "fonte única da verdade" (*Single Source of Truth*) corporativa.
   * *Transformações:* Limpeza de registros corrompidos, tipagem estrita de colunas, tratamento de valores ausentes, deduplicação por chave de negócio e aplicação de esquemas padronizados.
3. **Camada Ouro (Curated / Business-Ready):**
   * *Propósito:* Camada de consumo final otimizada para performance de leitura.
   * *Estrutura:* Dados altamente agregados, métricas consolidadas e tabelas organizadas segundo os princípios da **Modelagem Dimensional**.

---

### 2.3. Modelagem Dimensional (Kimball)

Criada por Ralph Kimball, a **Modelagem Dimensional** busca otimizar a velocidade de leitura e simplificar o entendimento das consultas SQL para analistas e ferramentas de BI, opondo-se à normalização estrita (3NF) usada em sistemas OLTP.

A modelagem dimensional estrutura os dados em dois tipos de tabelas:

* **Tabelas Fato (*Fact Tables*):** Armazenam eventos de negócios quantificáveis e numéricos (ex: `f_vendas`, `f_transacoes_cartao`, `f_acessos_log`).
  * *Conteúdo:* Contêm chaves estrangeiras (*Foreign Keys*) apontando para tabelas dimensão e métricas numéricas acumuláveis (ex: `valor_total`, `desconto`, `quantidade`).
  * *Granularidade:* Define o nível de detalhe de cada linha na tabela fato (ex: *uma linha por item de pedido finalizado*).
* **Tabelas Dimensão (*Dimension Tables*):** Armazenam o contexto descritivo e contextual ao redor dos eventos (ex: `d_cliente`, `d_produto`, `d_tempo`, `d_categoria`).
  * *Conteúdo:* Atributos textuais desnormalizados usados para filtragem, agrupamento e ordenação nas consultas (`GROUP BY`, `WHERE`).

#### Esquema Estrela (*Star Schema*) vs. Esquema Floco de Neve (*Snowflake Schema*)
* **Star Schema:** As tabelas dimensão conectam-se diretamente à tabela fato de forma totalmente desnormalizada. É o padrão recomendado por minimizar junções (*joins*) e maximizar a performance em motores colunares.
* **Snowflake Schema:** As tabelas dimensão são parcialmente normalizadas em sub-dimensões (ex: `d_produto` conecta a `d_subcategoria` que conecta a `d_categoria`). Aumenta a complexidade das consultas e raramente justifica a economia marginal de espaço em disco no ecossistema moderno.

#### Articulação entre Medallion e Modelagem Dimensional
> **Nota de Arquitetura:** A Arquitetura Medallion e a Modelagem Dimensional **não são concorrentes**, mas atuam em níveis complementares. A Arquitetura Medallion organiza os estágios de engenharia e refinamento físico dos dados (Bronze -> Prata -> Ouro), enquanto a Modelagem Dimensional define como os dados da **Camada Ouro** devem ser semanticamente estruturados para consumo analítico.

---

### 2.4. Data Mesh: Descentralização Arquitetural por Domínios

À medida que uma empresa cresce, a arquitetura analítica centralizada (seja Data Warehouse ou Data Lake) enfrenta um gargalo sociotécnico: a **equipe central de engenharia de dados** torna-se incapaz de entender o contexto de negócio de dezenas de domínios diferentes e atender à fila de chamados.

Idealizado por Zhamak Dehghani, o **Data Mesh** aplica o Projeto Orientado a Domínio (*Domain-Driven Design - DDD*) para descentralizar a arquitetura de dados em **4 Princípios Fundamentais**:

1. **Propriedade Orientada a Domínio (*Domain Ownership*):** A responsabilidade pelos dados analíticos deixa de ser do time central e passa para as equipes de produto/desenvolvimento que geram o dado (ex: time de Pagamentos é dono do produto de dados de pagamentos).
2. **Dados como Produto (*Data as a Product*):** Os dados expostos para a empresa são geridos com mentalidade de produto: possuem dono nomeado, SLA de entrega, documentação semântica, contratos de dados (*Data Contracts*) e qualidade garantida.
3. **Plataforma de Dados em Autosserviço (*Self-Serve Data Platform*):** Uma equipe central de plataforma fornece infraestrutura declarativa e ferramentas automatizadas (provisionamento de storage, observabilidade, catálogos) para que os times de domínio criem produtos de dados sem precisar gerenciar infraestrutura do zero.
4. **Governança Computacional Federada (*Federated Computational Governance*):** Representantes dos domínios definem padrões globais de interoperabilidade e segurança (ex: mascaramento de PII, conformidade com LGPD), que são impostos automaticamente via código (*computacionalmente*) pela plataforma.

---

## 3. Aplicação Prática

Vamos analisar como a plataforma de e-commerce **TechStore** aplica esses conceitos para integrar seu sistema operacional a uma plataforma analítica de alta performance.

### Cenario da TechStore
A aplicação de checkout grava transações no PostgreSQL operacional. O time de negócios precisa de relatórios diários de receita por região e acompanhamento de mudanças de endereço dos clientes ao longo do tempo.

Para atender à necessidade sem impactar o OLTP:
1. Os eventos de pedidos são capturados via CDC / Outbox e depositados brutos em arquivos Parquet no armazenamento de objetos na **Camada Bronze**.
2. Um pipeline de engenharia limpa os registros, valida schemas e remove duplicatas, gerando a **Camada Prata**.
3. Na **Camada Ouro**, os dados são estruturados segundo um **Esquema Estrela (Star Schema)** com uma tabela fato (`f_pedidos`) e tabelas dimensão (`d_cliente`, `d_produto`, `d_tempo`).

---

## 4. Exemplo Técnico

Abaixo apresentamos a implementação SQL para a construção do modelo dimensional da **Camada Ouro** do *TechStore*, demonstrando o uso de **Chaves Substitutas (*Surrogate Keys*)** e o controle de histórico com **Slowly Changing Dimensions (SCD Tipo 2)**.

### 4.1. Estrutura DDL da Camada Ouro (Esquema Estrela)

```sql
-- ============================================================
-- CAMADA OURO: Tabela Dimensão Cliente (SCD Tipo 2)
-- ============================================================
CREATE TABLE gold.d_cliente (
    cliente_sk INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY, -- Surrogate Key (PK Analítica)
    cliente_id_natural VARCHAR(50) NOT NULL,               -- Business Key (ID do banco OLTP)
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL,
    estado VARCHAR(2) NOT NULL,
    cidade VARCHAR(50) NOT NULL,
    
    -- Colunas de Controle Temporal para SCD Tipo 2
    valido_desde TIMESTAMP WITH TIME ZONE NOT NULL,
    valido_ate TIMESTAMP WITH TIME ZONE NULL,
    is_atual BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE INDEX idx_cliente_natural ON gold.d_cliente(cliente_id_natural);

-- ============================================================
-- CAMADA OURO: Tabela Dimensão Tempo
-- ============================================================
CREATE TABLE gold.d_tempo (
    tempo_sk INT PRIMARY KEY, -- Formato YYYYMMDD (ex: 20261017)
    data_completa DATE NOT NULL,
    ano INT NOT NULL,
    mes INT NOT NULL,
    nome_mes VARCHAR(15) NOT NULL,
    trimestre INT NOT NULL,
    dia_da_semana VARCHAR(15) NOT NULL
);

-- ============================================================
-- CAMADA OURO: Tabela Fato Pedidos
-- ============================================================
CREATE TABLE gold.f_pedidos (
    pedido_id VARCHAR(50) NOT NULL,                        -- ID Degenerado do Pedido
    cliente_sk INT NOT NULL REFERENCES gold.d_cliente(cliente_sk), -- FK apontando para a versão exata da dimensão
    tempo_sk INT NOT NULL REFERENCES gold.d_tempo(tempo_sk),     -- FK para a dimensão tempo
    
    -- Métricas Numéricas Quantificáveis
    valor_total_bruto NUMERIC(12, 2) NOT NULL,
    valor_desconto NUMERIC(12, 2) NOT NULL,
    valor_liquido NUMERIC(12, 2) NOT NULL,
    quantidade_itens INT NOT NULL,
    
    created_at TIMESTAMP WITH TIME ZONE NOT NULL
);
```

### 4.2. Consulta Analítica de Alta Performance na Camada Ouro

Consulta SQL utilizada pelos dashboards executivos para calcular o faturamento e vendas totais agrupadas por estado e trimestre, navegando pelo histórico exato (SCD Tipo 2) sem necessidade de cálculos computacionalmente caros em tempo de execução:

```sql
SELECT 
    t.ano,
    t.trimestre,
    c.estado,
    COUNT(f.pedido_id) AS total_pedidos,
    SUM(f.valor_liquido) AS faturamento_liquido,
    AVG(f.valor_liquido) AS ticket_medio
FROM gold.f_pedidos f
JOIN gold.d_cliente c ON f.cliente_sk = c.cliente_sk
JOIN gold.d_tempo t ON f.tempo_sk = t.tempo_sk
WHERE t.ano = 2026
GROUP BY t.ano, t.trimestre, c.estado
ORDER BY faturamento_liquido DESC;
```

---

## 5. Boas Práticas e Erros Comuns

### Boas Práticas
* **Utilize Chaves Substitutas (*Surrogate Keys*):** Nunca utilize chaves primárias do banco OLTP (como IDs relacionais sequenciais) como chave primária da tabela dimensão no Data Warehouse/Lakehouse. Use UUIDs ou inteiros gerados analiticamente para desacoplar a camada analítica de alterações no sistema de origem.
* **Aposte na Arquitetura Medallion para Reprocessabilidade:** Mantenha os dados da Camada Bronze absolutamente imutáveis (*append-only*). Se as regras de negócio da Camada Prata mudarem no futuro, você poderá reconstruir todo o ecossistema reprocessando a partir do histórico bruto preservado em Bronze.
* **Adote SCD Tipo 2 apenas quando necessário:** Registre o histórico de alterações ativamente apenas para atributos críticos de análise (como endereço ou segmento de cliente). Para correções de digitação simples, utilize SCD Tipo 1 (sobrescrita) para evitar o inchaço desnecessário das tabelas dimensão.

### Erros Comuns
* **Acessar a Camada Bronze Diretamente em Dashboards:** Permitir que ferramentas de BI leiam arquivos brutos em Bronze gera relatórios lentos, dados inconsistentes com registros nulos não tratados e alto custo de computação.
* **Normalizar Excessivamente as Dimensões (Snowflake Severo):** Aplicar a terceira forma normal (3NF) na Camada Ouro resulta em dezenas de junções SQL pesadas que degradam a performance de motores analíticos colunares.
* **Tentar Implementar Data Mesh em Equipes Pequenas:** Adotar Data Mesh em organizações com menos de 3 domínios independentes cria burocracia excessiva e custo de coordenação sem remover gargalos reais.

---

## 6. Aplicação no Produto

O pensamento arquitetural de dados impacta diretamente a experiência do produto e a tomada de decisão da engenharia:

1. **Features de Dados Embarcadas (*Embedded Analytics*):** Ao organizar dados na Camada Ouro com chaves dimensionais e resiliência SCD2, é possível expor dados históricos e dashboards diretamente dentro do produto para o usuário final (ex: "Sua evolução de compras nos últimos 12 meses") com respostas em sub-segundos.
2. **Desempenho e Isolamento Operacional:** O isolamento correto entre OLTP (banco relacional da aplicação) e Lakehouse (Arquitetura Medallion em Parquet/Iceberg) garante que picos de acessos a relatórios internos não afetem a latência da API de checkout.
3. **Auditabilidade e Segurança:** A governança federada e a separação Medallion garantem que dados sensíveis (PII) sejam mascarados na transição Bronze -> Prata, assegurando conformidade com a LGPD antes de disponibilizar acesso a cientistas e analistas de dados.

---

## 7. Resumo

* A arquitetura de dados moderna evoluiu do **Data Warehouse** (Schema-on-Write) e **Data Lake** (Schema-on-Read) para o **Data Lakehouse**, que combina armazenamento em objetos de baixo custo com garantias transacionais ACID.
* A **Arquitetura Medallion** estrutura o refinamento dos dados em três etapas: **Bronze** (dados brutos imutáveis), **Prata** (dados limpos e deduplicados) e **Ouro** (dados agregados e prontos para negócio).
* A **Modelagem Dimensional (Kimball)** organiza a Camada Ouro em **Tabelas Fato** (métricas de eventos) e **Tabelas Dimensão** (contexto descritivo), otimizando consultas em **Esquema Estrela (*Star Schema*)**.
* **SCD Tipo 2** preserva o histórico de alterações nas dimensões criando novas linhas com chaves substitutas (*Surrogate Keys*) e controle temporal (`valido_desde`/`valido_ate`).
* O **Data Mesh** é uma abordagem sociotécnica descentralizada baseada em 4 pilares: *Domain Ownership*, *Data as a Product*, *Self-Serve Platform* e *Federated Computational Governance*.

---

## 8. Para Aprofundar

* **Livro:** *Fundamentos de Engenharia de Dados*, de Joe Reis e Matt Housley (Capítulo 3: *Designing Good Data Architecture* e Capítulo 8: *Data Modeling*).
* **Livro:** *The Data Warehouse Toolkit: The Definitive Guide to Dimensional Modeling*, de Ralph Kimball & Margy Ross.
* **Artigo Técnico:** [How to Move Beyond a Monolithic Data Lake to a Distributed Data Mesh](https://martinfowler.com/articles/data-monolith-to-mesh.html), de Zhamak Dehghani (MartinFowler.com).
* **Especificação Aberta:** [Data Mesh Architecture - Key Concepts](https://www.datamesh-architecture.com/).

---

## 9. Questões para Reflexão

1. Por que a Camada Bronze na Arquitetura Medallion deve ser tratada como *append-only* e imutável? Quais são as vantagens dessa escolha em cenários de falha na Camada Prata?
2. Qual é a diferença técnica entre uma *Natural Key* (chave de negócio) e uma *Surrogate Key* (chave substituta) em um Data Warehouse, e por que a *Surrogate Key* é indispensável para implementar SCD Tipo 2?
3. Em que cenário arquitetural a adoção do **Data Mesh** é fortemente recomendada, e quando ela deve ser evitada por um time de desenvolvimento?
4. Como a Arquitetura Medallion e a Modelagem Dimensional trabalham juntas na construção de um Data Lakehouse?
