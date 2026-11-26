### Modelagem Dimensional: Star Schema, Snowflake Schema e Tabelas Analíticas

**Objetivo:** Compreender os fundamentos da modelagem dimensional para ambientes OLAP e Data Warehouses, diferenciando tabelas fato e dimensão, chaves substitutas e os trade-offs entre Star Schema e Snowflake Schema.
**Público-alvo:** Engenheiros de Dados, Engenheiros de Analytics, Desenvolvedores Backend e Arquitetos de Soluções.
**Tempo estimado de leitura:** 18 minutos
**Pré-requisitos:** Fundamentos em SQL e diferença entre OLTP e OLAP (`papel-da-engenharia-de-dados.md`).

--------------------------------------------------------------------------------

#### 1. Contextualização

Em bancos de dados transacionais (OLTP), a modelagem busca a alta normalização (como a 3ª Forma Normal) para evitar redundâncias e garantir escritas rápidas e consistentes em registros individuais. Contudo, quando analistas e ferramentas de Business Intelligence (BI) precisam cruzar milhões ou bilhões de linhas para responder a perguntas de negócio — como "qual foi a receita total por categoria de produto e região no último trimestre?" — esquemas altamente normalizados exigem dezenas de `JOIN`s encadeados, tornando as consultas lentas e complexas.

A **modelagem dimensional** resolve esse desafio ao reorganizar os dados especificamente para leitura analítica (OLAP). Entre suas técnicas, o **Star Schema** (Esquema Estrela) consolidou-se como o padrão mais adotado em Data Warehouses e na camada de apresentação (Gold) de Lakehouses modernos, oferecendo simplicidade estrutural e alta velocidade de consulta.

--------------------------------------------------------------------------------

#### 2. Conceitos Fundamentais

##### 2.1. O que é o Star Schema?

O **Star Schema** é uma técnica de modelagem dimensional que organiza dados analíticos em torno de uma **tabela fato central** — contendo métricas numéricas quantitativas — cercada por múltiplas **tabelas dimensão** — contendo atributos descritivos. Seu nome deriva da disposição visual dessas tabelas, que lembra uma constelação ou estrela:

```text
                    [ Dim_Produto ]
                          |
                          | (1:N)
                          v
[ Dim_Cliente ] ──(1:N)──> [ Fato_Vendas ] <──(1:N)── [ Dim_Data ]
                          ^
                          | (1:N)
                          |
                    [ Dim_Loja ]
```

Essa arquitetura segue duas regras rígidas:
1. Todo relacionamento é de **um-para-muitos (1:N)**, onde a dimensão representa o lado "um" e a tabela fato representa o lado "muitos".
2. Cada tabela dimensão conecta-se **diretamente e apenas** à tabela fato central. Dimensões não se conectam entre si em um Star Schema puro, garantindo consultas de apenas um salto (*single-hop joins*).

##### 2.2. Componentes do Star Schema

* **Tabela Fato (*Fact Table*):** O núcleo do modelo. Armazena eventos ou transações de negócio em um nível específico de detalhe (**granularidade**), como "um item de pedido de venda". Possui muitas linhas, relativamente poucas colunas, e concentra:
  * **Métricas quantitativas (Medidas):** valores numéricos mensuráveis (ex.: `valor_venda`, `quantidade_vendida`, `lucro`).
  * **Chaves Estrangeiras (FKs):** referências para as chaves primárias de todas as dimensões conectadas. Sua própria chave primária costuma ser composta pela combinação dessas chaves estrangeiras.
* **Tabelas Dimensão (*Dimension Tables*):** Fornecem o contexto qualitativo que responde ao *"quem, o quê, quando, onde e como"* dos fatos (ex.: nome do produto, região do cliente, dia da semana). São menores em número de linhas, porém mais largas em colunas descritivas, e mantêm estrutura **desnormalizada** para evitar junções adicionais.
* **Chaves Primárias (PK), Estrangeiras (FK) e Chaves Substitutas (*Surrogate Keys*):**
  * Cada tabela dimensão possui uma PK única — frequentemente uma **chave substituta** (um identificador numérico simples e estável gerado no Data Warehouse, independente do ID operacional da origem).
  * A tabela fato armazena as respectivas FKs que apontam para as PKs das dimensões, permitindo indexação eficiente (como índices *bitmap*) e algoritmos rápidos de junção (*hash joins*).

##### 2.3. Star Schema vs. Snowflake Schema

O **Snowflake Schema** (Esquema Floco de Neve) é uma variação em que as tabelas dimensão são **normalizadas**, dividindo-se em sub-dimensões hierárquicas (por exemplo, `Dim_Produto` conectando-se a `Dim_Subcategoria`, que por sua vez se conecta a `Dim_Categoria`).

| Critério | Star Schema | Snowflake Schema |
| ------ | ------ | ------ |
| **Estrutura das Dimensões** | Desnormalizada (tabela única e larga por dimensão). | Normalizada (dimensões divididas em sub-dimensões hierárquicas). |
| **Performance de Consulta** | **Mais rápida:** exige menos `JOIN`s (apenas um salto até o fato). | **Mais lenta:** exige `JOIN`s em múltiplos saltos (*multi-hop*). |
| **Eficiência de Armazenamento** | **Menor:** há redundância intencional de atributos descritivos nas dimensões. | **Maior:** reduz redundância e ocupa menos espaço em disco. |
| **Simplicidade para BI/Usuários** | **Alta:** modelo intuitivo para consultas *ad-hoc* e *self-service* BI. | **Moderada/Complexa:** navegação exige maior conhecimento da hierarquia. |
| **Cenário Ideal** | Dashboards de BI críticos em performance e análises multidimensionais (*slice and dice*). | Dados hierárquicos complexos onde integridade e economia de espaço são prioritárias. |

> **Nota arquitetural:** Em ambientes corporativos de grande escala, é comum adotar um **modelo híbrido**, aplicando Star Schema nas dimensões de acesso mais frequente e Snowflake apenas onde a complexidade hierárquica justifica a normalização.

##### 2.4. Etapas para Projetar um Star Schema

1. **Identificar o processo de negócio e a granularidade:** Definir exatamente o que uma única linha da tabela fato representa (ex.: uma linha por item vendido).
2. **Separar fatos e dimensões:** Isolar medidas numéricas (receita, quantidade) dos atributos contextuais (cliente, produto, data, loja).
3. **Estruturar relacionamentos radiais:** Garantir que cada dimensão seja desnormalizada e ligada diretamente à tabela fato em relação 1:N.
4. **Definir chaves e índices:** Atribuir *surrogate keys* nas dimensões, referenciá-las como FKs no fato e indexar essas chaves.
5. **Implementar a carga (ETL/ELT):** Carregar dimensões e fatos preservando a integridade referencial diante da redundância intencional das dimensões.

--------------------------------------------------------------------------------

#### 3. Aplicação Prática: O Cenário TechStore

Na plataforma de varejo **TechStore**, a diretoria precisa acompanhar indicadores como receita total, lucro e volume de vendas por categoria de produto, perfil de cliente e região da loja.

No banco transacional (OLTP), essas informações estão espalhadas por diversas tabelas normalizadas (`pedidos`, `itens_pedido`, `produtos`, `categorias`, `marcas`, `clientes`, `enderecos`). Para viabilizar dashboards rápidos no Data Warehouse, a engenharia modela um Star Schema composto por:
* **Tabela Fato:** `Fato_Vendas` (contendo `sk_produto`, `sk_cliente`, `sk_data`, `sk_loja`, `quantidade`, `valor_total`).
* **Dimensões:** `Dim_Produto` (já trazendo nome, marca e categoria juntos), `Dim_Cliente`, `Dim_Data` e `Dim_Loja`.

Com essa estrutura, para calcular a receita total da categoria `'Eletrônicos'` na região `'Nordeste'`, a consulta SQL realiza apenas dois `JOIN`s diretos (`Fato_Vendas` com `Dim_Produto` e `Dim_Loja`), entregando resposta imediata nos painéis de BI.

--------------------------------------------------------------------------------

#### 4. Exemplo Técnico: Implementação de Star Schema em SQL

Abaixo está o DDL simplificado em SQL para criar o modelo dimensional da **TechStore** e uma consulta analítica típica de *slice and dice*:

```sql
-- Dimensão Produto (desnormalizada: inclui marca e categoria na mesma tabela)
CREATE TABLE Dim_Produto (
    sk_produto      INT PRIMARY KEY,
    id_produto_orig VARCHAR(50) NOT NULL,
    nome_produto    VARCHAR(200) NOT NULL,
    marca           VARCHAR(100),
    categoria       VARCHAR(100) NOT NULL
);

-- Dimensão Loja
CREATE TABLE Dim_Loja (
    sk_loja         INT PRIMARY KEY,
    nome_loja       VARCHAR(150) NOT NULL,
    cidade          VARCHAR(100),
    regiao          VARCHAR(50) NOT NULL
);

-- Dimensão Data
CREATE TABLE Dim_Data (
    sk_data         INT PRIMARY KEY, -- Ex: 20261124
    data_completa   DATE NOT NULL,
    mes             INT NOT NULL,
    trimestre       INT NOT NULL,
    ano             INT NOT NULL
);

-- Tabela Fato Central
CREATE TABLE Fato_Vendas (
    sk_produto      INT NOT NULL,
    sk_loja         INT NOT NULL,
    sk_data         INT NOT NULL,
    quantidade      INT NOT NULL,
    valor_total     DECIMAL(12, 2) NOT NULL,
    PRIMARY KEY (sk_produto, sk_loja, sk_data),
    FOREIGN KEY (sk_produto) REFERENCES Dim_Produto(sk_produto),
    FOREIGN KEY (sk_loja)    REFERENCES Dim_Loja(sk_loja),
    FOREIGN KEY (sk_data)    REFERENCES Dim_Data(sk_data)
);

-- Consulta analítica de salto único (single-hop join)
SELECT
    p.categoria,
    l.regiao,
    d.ano,
    SUM(f.valor_total) AS receita_total,
    SUM(f.quantidade)  AS unidades_vendidas
FROM Fato_Vendas f
JOIN Dim_Produto p ON f.sk_produto = p.sk_produto
JOIN Dim_Loja    l ON f.sk_loja    = l.sk_loja
JOIN Dim_Data    d ON f.sk_data    = d.sk_data
WHERE p.categoria = 'Eletrônicos'
  AND l.regiao    = 'Nordeste'
GROUP BY p.categoria, l.regiao, d.ano;
```

--------------------------------------------------------------------------------

#### 5. Boas Práticas e Erros Comuns

##### Boas Práticas
* **Defina a granularidade antes de modelar:** Documente claramente o que representa cada linha da tabela fato para evitar somas duplicadas ou métricas inconsistentes.
* **Utilize Surrogate Keys:** Evite usar chaves naturais de sistemas operacionais diretamente nas junções analíticas; chaves substitutas isolam o Data Warehouse de mudanças nos sistemas de origem.
* **Priorize leitura e simplicidade para BI:** Desnormalizar dimensões reduz `JOIN`s e facilita o uso por ferramentas OLAP e usuários de negócio.

##### Erros Comuns
* **Usar Star Schema em sistemas transacionais (OLTP):** A redundância nas dimensões torna escritas, atualizações e inserções frequentes lentas e propensas a inconsistências.
* **Conectar dimensões entre si em um modelo Star:** Criar elos entre `Dim_Produto` e `Dim_Categoria` transforma o modelo em Snowflake sem planejamento, adicionando saltos desnecessários às consultas.
* **Misturar granularidades na mesma tabela fato:** Inserir linhas de pedido junto com linhas de resumo mensal na mesma tabela invalida agregações SQL (`SUM`, `COUNT`).

--------------------------------------------------------------------------------

#### 6. Aplicação no Produto

Um modelo dimensional bem estruturado conecta os dados brutos operacionais diretamente às decisões estratégicas do produto:
* **Self-Service BI e Data Literacy:** A separação intuitiva entre fatos mensuráveis e dimensões descritivas reduz erros na criação de relatórios por analistas e gestores de produto.
* **Consistência de KPIs:** Relacionamentos 1:N diretos garantem que agregações de receita, margem e volume produzam o mesmo resultado em qualquer dashboard da empresa.
* **Velocidade de Análise:** Consultas com poucos `JOIN`s reduzem a latência de painéis executivos e otimizam o consumo de recursos computacionais no Data Warehouse.

--------------------------------------------------------------------------------

#### 7. Resumo

* O **Star Schema** é o modelo padrão para OLAP e Data Warehouses, estruturado em uma **tabela fato central** cercada por **tabelas dimensão desnormalizadas**.
* Relacionamentos seguem o padrão **1:N** com conexão radial direta (um único salto), acelerando consultas e simplificando ferramentas de BI.
* Em contraste com o **Snowflake Schema** (dimensões normalizadas, menor redundância, mais `JOIN`s), o Star Schema troca espaço em disco por **máxima performance de leitura**.
* A definição clara de **granularidade** e o uso de **chaves substitutas** são essenciais para a integridade do modelo.

--------------------------------------------------------------------------------

#### 8. Para Aprofundar

* **Artigo:** *What Is a Star Schema? A Complete Guide for Data Modeling* — Snowflake.
* **Artigo:** *What is Medallion Architecture?* — Databricks (aplicação de Star Schema na camada Gold).
* **Referência Clássica:** *The Data Warehouse Toolkit* (Ralph Kimball & Margy Ross) — Fundamentos de modelagem dimensional.

--------------------------------------------------------------------------------

#### 9. Questões para Reflexão

1. Por que o Star Schema é inadequado para bancos de dados transacionais (OLTP) de alta escrita, mas altamente eficiente para cargas analíticas (OLAP)?
2. Em que cenário de negócio você optaria por normalizar uma dimensão (Snowflake Schema) ou adotar um modelo híbrido em vez de um Star Schema puro?
3. Qual o impacto prático na confiabilidade de um relatório de vendas se a equipe não definir a granularidade exata da `Fato_Vendas` antes de iniciar o pipeline?
