# 🚀 Projeto Hands-On: Pipeline Analítico da TechStore

Bem-vindo(a) ao desafio prático de Engenharia de Dados! Neste projeto, você aplicará conceitos fundamentais de arquitetura, modelagem e construção de pipelines para resolver problemas reais de escalabilidade e confiabilidade de dados de um e-commerce.

---

## 📖 1. Contexto e Problema de Negócio

A **TechStore** é uma plataforma de e-commerce em rápido crescimento. Com o aumento do volume de vendas e do time de engenharia, a empresa passou a enfrentar três gargalos críticos:

1. **Lentidão no Checkout:** Consultas analíticas pesadas estão rodando diretamente no banco de dados transacional (OLTP) da aplicação, gerando bloqueios (*locks*) e degradando a experiência de compra dos clientes.
2. **Quebra Frequente de Dashboards:** Sempre que o time de backend adiciona uma nova coluna ou altera um payload na aplicação, os relatórios gerenciais quebram sem aviso prévio.
3. **Métricas Divergentes e Dados Inconsistentes:** Pedidos duplicados e registros inválidos (como valores negativos) estão entrando nos relatórios, fazendo com que o time Financeiro e o de Marketing cheguem a números diferentes de faturamento.

### 🎯 Sua Missão
Construir um **pipeline de dados local (ELT)** que desacopla a carga analítica do banco operacional, organiza os dados em camadas (**Arquitetura Medallion**), garante a qualidade através de **Contratos de Dados** e entrega um modelo dimensional (**Star Schema**) confiável para o time de negócios.

---

## 📚 2. Conteúdos Abordados

Este projeto consolida os seguintes tópicos da trilha de Engenharia de Dados:

* **01. Fundamentos:** Papel da Engenharia de Dados (separação OLTP vs. OLAP), Ciclo de Vida dos Dados e *Data Literacy* (padronização de métricas de negócio).
* **02. Modelagem:** Modelagem de Dados, Contratos de Dados (validação de regras e tipos) e Evolução de Schema (compatibilidade retroativa).
* **03. Arquitetura:** Lakehouse local (arquivos Parquet + engine analítica), Modelagem Dimensional (Fatos e Dimensões) e Arquitetura Medallion (Bronze, Prata e Ouro).
* **04. Pipelines:** Fluxo ELT em Batch, Fundamentos de Pipelines e Idempotência.

---

## 🛠️ 3. Setup do Ambiente

Para focar na engenharia e arquitetura dos dados sem gastar tempo configurando servidores ou clusters, utilizaremos uma stack moderna, leve e 100% local baseada em **Python (`polars`)** e **SQL (`duckdb`)**.

### Pré-requisitos
* Python 3.10 ou superior instalado.
* Editor de código de sua preferência (ex: VS Code).

### Passo a Passo de Instalação

1. Crie o diretório do projeto e configure o ambiente virtual:
```bash
mkdir techstore-data-pipeline
cd techstore-data-pipeline
python -m venv .venv

# Ative o ambiente virtual:
# Linux/macOS:
source .venv/bin/activate
# Windows:
.venv\Scripts\activate
```

2. Instale as bibliotecas necessárias:
```bash
pip install polars duckdb
```

3. Crie a estrutura de diretórios sugerida para o repositório:
```text
techstore-data-pipeline/
├── data/
│   ├── oltp_source/      # Arquivos JSON brutos simulando exports da aplicação
│   ├── bronze/           # Dados brutos convertidos para Parquet
│   ├── silver/           # Dados limpos, validados e padronizados
│   └── gold/             # Tabelas dimensionais prontas para consumo analítico
├── src/
│   ├── generate_data.py  # Script fornecido para gerar a massa de dados inicial
│   ├── 01_bronze.py      # [SEU CÓDIGO] Ingestão para camada Bronze
│   ├── 02_silver.py      # [SEU CÓDIGO] Limpeza, contrato e evolução de schema
│   └── 03_gold.py        # [SEU CÓDIGO] Modelagem dimensional e métricas
└── README.md
```

---

## 📦 4. Massa de Dados Inicial (Simulação OLTP)

Crie o arquivo `src/generate_data.py` com o código abaixo e execute-o para simular dois lotes diários de pedidos exportados pela aplicação da TechStore:

```python
import json
from pathlib import Path

SOURCE_DIR = Path("data/oltp_source")
SOURCE_DIR.mkdir(parents=True, exist_ok=True)

# Lote Dia 1: Contém pedido duplicado (ord-002) e pedido inválido (ord-003)
batch_day_1 = [
    {"order_id": "ord-001", "customer_id": "cust-10", "customer_email": "ana@email.com", "total_amount": 1500.00, "status": "CONFIRMED", "created_at": "2026-11-20T10:00:00Z"},
    {"order_id": "ord-002", "customer_id": "cust-20", "customer_email": "bruno@email.com", "total_amount": 350.50, "status": "CONFIRMED", "created_at": "2026-11-20T11:30:00Z"},
    {"order_id": "ord-002", "customer_id": "cust-20", "customer_email": "bruno@email.com", "total_amount": 350.50, "status": "CONFIRMED", "created_at": "2026-11-20T11:30:00Z"},
    {"order_id": "ord-003", "customer_id": "cust-30", "customer_email": "carla@email.com", "total_amount": -50.00, "status": "CANCELLED", "created_at": "2026-11-20T12:00:00Z"}
]

# Lote Dia 2: Evolução de Schema (aplicação passou a enviar o campo 'coupon_code')
batch_day_2 = [
    {"order_id": "ord-004", "customer_id": "cust-10", "customer_email": "ana@email.com", "total_amount": 2200.00, "status": "CONFIRMED", "created_at": "2026-11-21T09:15:00Z", "coupon_code": "TECH10"},
    {"order_id": "ord-005", "customer_id": "cust-40", "customer_email": "diego@email.com", "total_amount": 890.00, "status": "CONFIRMED", "created_at": "2026-11-21T14:45:00Z", "coupon_code": None}
]

(SOURCE_DIR / "orders_2026-11-20.json").write_text(json.dumps(batch_day_1, indent=2))
(SOURCE_DIR / "orders_2026-11-21.json").write_text(json.dumps(batch_day_2, indent=2))
print("Arquivos OLTP gerados em data/oltp_source/")
```

---

## 📋 5. Especificação das Tarefas (O que você deve construir)

### Etapa 1: Ingestão para a Camada Bronze (`src/01_bronze.py`)
* **Objetivo:** Ler os arquivos JSON de `data/oltp_source/` e salvá-los em formato colunar **Apache Parquet** dentro de `data/bronze/`.
* **Requisitos:**
  * Não altere os valores originais dos dados nesta etapa (a camada Bronze deve ser um espelho fiel da origem).
  * Adicione duas colunas de metadados de auditoria em cada registro: `_ingested_at` (timestamp UTC da ingestão) e `_source_file` (nome do arquivo de origem).
* 💡 **Dica:** No Polars, você pode ler arquivos JSON com `pl.read_json()`, adicionar colunas literais com `.with_columns(pl.lit(...).alias(...))` e salvar usando `.write_parquet()`.

---

### Etapa 2: Qualidade, Contrato e Evolução de Schema na Camada Prata (`src/02_silver.py`)
* **Objetivo:** Consolidar os arquivos da camada Bronze em uma tabela limpa e confiável (`data/silver/orders_clean.parquet`).
* **Requisitos:**
  1. **Evolução de Schema:** Leia todos os arquivos Parquet da camada Bronze simultaneamente, lidando automaticamente com o fato de o lote do Dia 1 não possuir a coluna `coupon_code`.
  2. **Contrato de Dados:** Garanta que apenas pedidos válidos avancem (`order_id` não nulo e `total_amount > 0`). Converta explicitamente os tipos das colunas (`VARCHAR`, `DECIMAL(12,2)`, `TIMESTAMP`).
  3. **Privacidade (LGPD):** Não exponha o e-mail do cliente em texto claro na camada Prata. Aplique uma função de hash unidirecional (ex: SHA-256) no campo `customer_email`.
  4. **Idempotência:** Remova registros duplicados baseando-se no `order_id` (mantendo o registro mais recente). Se o script rodar 10 vezes seguidas, o resultado final deve ser idêntico.
* 💡 **Dicas:**
  * Você pode executar queries SQL diretamente sobre arquivos Parquet usando `duckdb.sql("...")` e exportar o resultado com `COPY (...) TO 'caminho.parquet' (FORMAT PARQUET)`.
  * Pesquise sobre o parâmetro `union_by_name = true` da função `read_parquet()` no DuckDB para lidar com evolução de schema.
  * Para deduplicação idempotente em SQL, utilize a *Window Function* `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)`.

---

### Etapa 3: Modelagem Dimensional e Métricas na Camada Ouro (`src/03_gold.py`)
* **Objetivo:** Construir um **Star Schema** a partir da camada Prata e extrair os indicadores oficiais de negócio.
* **Requisitos:**
  1. Crie a tabela dimensão `data/gold/dim_cliente.parquet` contendo os clientes únicos e seu e-mail anonimizado.
  2. Crie a tabela fato `data/gold/fato_vendas.parquet` contendo apenas pedidos com status `CONFIRMED`, chave estrangeira para cliente, data do pedido, cupom utilizado e valor líquido.
  3. Escreva uma consulta final (Camada Semântica) sobre a `fato_vendas` que retorne, agrupado por dia: **Total de Pedidos**, **Faturamento Diário** e **Ticket Médio**.
* 💡 **Dica:** Certifique-se de que a regra de negócio *"apenas pedidos CONFIRMED entram no faturamento"* esteja aplicada na criação da tabela fato, garantindo que qualquer ferramenta de BI conectada à camada Ouro calcule exatamente o mesmo número (*Data Literacy*).

---

## ✅ 6. Critérios de Aceite e Autoavaliação

Antes de finalizar o projeto, valide se a sua solução passa nos 4 testes abaixo:

- [ ] **Teste de Idempotência:** Rode os scripts `01`, `02` e `03` três vezes consecutivas. A `fato_vendas` deve conter exatamente **4 pedidos** (o pedido duplicado `ord-002` não pode ser somado duas vezes).
- [ ] **Teste de Contrato de Dados:** O pedido `ord-003` (valor `-50.00`) foi bloqueado na camada Prata e não aparece na camada Ouro.
- [ ] **Teste de Evolução de Schema:** Pedidos do dia `2026-11-20` (sem cupom) e `2026-11-21` (com cupom) coexistem sem erros, com valores nulos de cupom devidamente tratados (ex: `'NONE'`).
- [ ] **Teste de Governança:** O e-mail original dos clientes existe apenas na camada Bronze; nas camadas Prata e Ouro consta apenas o hash.

### 🔥 Desafio Bônus (Opcional)
Simule uma falha grave de contrato no backend: adicione manualmente um pedido no arquivo `orders_2026-11-21.json` onde o campo `total_amount` seja uma string inválida (ex: `"erro_api"`). Adapte sua camada Prata para que esse registro defeituoso seja descartado ou isolado sem quebrar a execução do pipeline (pesquise sobre `TRY_CAST` em SQL).