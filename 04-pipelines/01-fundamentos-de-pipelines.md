# Módulo 5 — Fundamentos Práticos de Pipelines e Resiliência em Sistemas Distribuição

> **Objetivo:** Capacitar o desenvolvedor de software a projetar e implementar pipelines de dados resilientes, idempotentes e sem perda de eventos, resolvendo o problema da escrita dupla através do padrão Transactional Outbox e Change Data Capture (CDC).
> **Público-alvo:** Desenvolvedores Backend, Fullstack e Arquitetos de Software.
> **Tempo estimado de leitura:** 20 minutos.
> **Pré-requisitos:** Módulo 3 (Pensamento Arquitetural) e Módulo 4 (Modelagem e Contratos de Dados).

---

## 1. Contextualização

Em arquiteturas modernas de microsserviços e aplicações orientadas a eventos (*Event-Driven Architectures*), um dos maiores desafios de engenharia de software é manter a consistência entre o estado operacional mantido em bancos de dados transacionais (OLTP) e a transmissão de eventos para barramentos analíticos ou serviços downstream (como Apache Kafka ou RabbitMQ).

Garantir que um evento seja transmitido exatamente quando (e somente quando) uma alteração no estado do banco de dados for confirmada parece simples à primeira vista. No entanto, em sistemas distribuídos, a tentativa de atualizar duas fontes de dados independentes sem um coordenador de transações globais expõe a aplicação a falhas catastróficas conhecidas como o **Problema da Escrita Dupla (*Dual-Write Problem*)**.

Compreender as causas da escrita dupla e aplicar padrões resilientes como o **Transactional Outbox** aliado ao **Log-Based Change Data Capture (CDC)** é indispensável para criar pipelines de dados que sejam tolerantes a falhas, auditáveis e idempotentes.

---

## 2. Conceitos Fundamentais

### 2.1. O Problema da Escrita Dupla (*Dual-Write Problem*)

O problema ocorre quando um método de negócio tenta realizar duas operações de E/S distintas sequencialmente em recursos distribuídos:

1. Salvar ou atualizar um registro no banco de dados relacional local (ex: PostgreSQL).
2. Publicar uma mensagem em um barramento de eventos (ex: Apache Kafka).

Se a aplicação sofrer um travamento (*crash*) ou perda de rede **após** confirmar a transação no banco de dados, mas **antes** de enviar a mensagem ao Kafka, o evento de negócio é perdido silenciosamente. O banco de dados fica em um estado, mas o ecossistema analítico e os microsserviços vizinhos nunca ficam sabendo da alteração.

Inversamente, se a aplicação enviar a mensagem ao Kafka **primeiro** e a transação no banco falhar logo em seguida (por exemplo, devido a uma violação de chave estrangeira), uma **mensagem fantasma** é espalhada pelo sistema, notificando consumidores sobre um evento que jamais existiu no banco operacional.

Tentar resolver isso com blocos `try/catch` e *retries* de código aumenta a complexidade sem oferecer garantias reais de atomicidade, pois retries podem falhar indefinidamente ou causar duplicações severas sob instabilidade de rede.

### 2.2. O Padrão Transactional Outbox

O padrão **Transactional Outbox** resolve a escrita dupla ao transformar a comunicação distribuída em uma operação **ACID local** dentro do banco de dados relacional da aplicação.

A mecânica é simples e elegante:
1. Uma tabela dedicada chamada `outbox` é criada no mesmo esquema e banco de dados onde os dados operacionais residem.
2. Quando a aplicação executa um método de negócio (ex: criar pedido), ela insere a entidade operacional (tabela `orders`) **e** grava o evento de domínio na tabela `outbox` **dentro da mesma transação ACID local**.
3. Se a transação for revertida (*rollback*), tanto a ordem quanto o evento são descartados. Se for confirmada (*commit*), ambos são persistidos de forma atômica.

Após o registro atômico na tabela `outbox`, um componente separado chamado **Relay (Transmissor)** lê assincronamente os registros da tabela `outbox` e os publica no barramento de eventos.

### 2.3. Transmissão do Evento: Polling Relay vs. Log-Based CDC

Existem duas abordagens principais para implementar o componente *Relay*:

#### A. Polling Relay (Consulta Periódica)
O Relay executa um loop temporizado para consultar novos eventos na tabela outbox e os marca como processados após a publicação.
* **Desvantagens:** Gera carga constante de I/O de leitura/escrita no banco de dados operacional, introduz latência perceptível e gera contenção de índices em tabelas de alto volume.

#### B. Log-Based Change Data Capture (CDC)
Em vez de emitir consultas SQL, o Relay lê diretamente os arquivos de log de transação do banco de dados (*Write-Ahead Log - WAL* no PostgreSQL). Ferramentas especializadas como o **Debezium** atuam como leitores do WAL via decodificação lógica nativa (plugin `pgoutput`).

| Critério de Comparação | Polling Relay (SELECT / UPDATE Loop) | Log-Based CDC (Debezium + WAL) |
| :--- | :--- | :--- |
| **Impacto de Carga no Banco OLTP** | **Alto:** Consultas contínuas geram I/O de disco, varredura de tabelas e contenção de travas. | **Baixo/Mínimo:** Leitura sequencial de disco no log de transações sem executar queries SQL. |
| **Latência de Publicação** | **Média/Alta:** Limitada pelo intervalo configurado entre as execuções do poller. | **Sub-segundo:** Eventos são capturados e transmitidos no milissegundo em que o WAL é gravado. |
| **Roteamento de Eventos** | Requer código customizado para manipular filas e tópicos. | Usa transformações SMT (*Outbox Event Router*) para extrair o tópico de destino do payload. |
| **Captura de Exclusões/Mutações** | Não captura exclusões sem travas complexas na aplicação. | Captura todas as alterações (`INSERT`, `UPDATE`, `DELETE`) com estados *before* e *after*. |

### 2.4. Idempotência e Reprocessamento no Consumidor

Devido à natureza de redes distribuídas e reinicialização de processos, barramentos de mensagens operam primariamente com garantia de entrega **At-Least-Once (Pelo Menos Uma Vez)**. Isso significa que **duplicações de eventos vão acontecer**.

Para garantir a integridade dos pipelines downstream, todo consumidor de eventos deve ser **idempotente** — ou seja, processar a mesma mensagem uma ou dez vezes deve resultar no mesmo estado final do sistema.

Estratégias de Idempotência:
1. **Tabela de Mensagens Processadas (Idempotency Key):** Armazenar a `idempotency_key` ou o `event_id` do evento em uma tabela do consumidor dentro de uma transação única. Se o ID já existir, a mensagem é ignorada.
2. **Operações Upsert (Merge):** Gravar registros analíticos utilizando cláusulas `INSERT ON CONFLICT UPDATE` baseadas em identificadores naturais ou substitutos.

---

## 3. Aplicação Prática

No estudo de caso da **TechStore**, quando um cliente finaliza um checkout, a aplicação Spring Boot precisa atualizar o estoque e notificar a plataforma analítica sobre a venda.

Em vez de enviar uma requisição HTTP síncrona ou publicar diretamente no Kafka a partir do controller, o sistema executa a escrita no PostgreSQL incluindo o evento na tabela `outbox`.

O conector Debezium, monitorando o PostgreSQL WAL, lê a inserção na `outbox`, aplica a transformação **Outbox Event Router SMT** e envia a mensagem limpa para o tópico `techstore.orders.events` no Kafka.

---

## 4. Exemplo Técnico

### 4.1. DDL da Tabela Outbox no PostgreSQL

```sql
-- Tabela Outbox otimizada para o padrão Transactional Outbox
CREATE TABLE IF NOT EXISTS outbox (
    id UUID PRIMARY KEY,
    aggregate_type VARCHAR(255) NOT NULL,
    aggregate_id VARCHAR(255) NOT NULL,
    type VARCHAR(255) NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);

CREATE INDEX idx_outbox_created_at ON outbox (created_at);
```

### 4.2. Persistência Atômica do Evento em Python (SQLAlchemy)

```python
import uuid
import json
from datetime import datetime
from sqlalchemy.orm import Session

def criar_pedido_com_outbox(session: Session, cliente_id: str, valor_total: float):
    pedido_id = str(uuid.uuid4())
    evento_id = str(uuid.uuid4())
    
    # 1. Inserção operacional do pedido
    sql_pedido = """
        INSERT INTO pedidos (id, cliente_id, valor_total, status, criado_em)
        VALUES (:id, :cliente_id, :valor_total, 'CRIADO', NOW());
    """
    
    # 2. Inserção atômica do evento no Outbox
    payload_evento = {
        "pedido_id": pedido_id,
        "cliente_id": cliente_id,
        "valor_total": valor_total,
        "status": "CRIADO",
        "timestamp": datetime.utcnow().isoformat()
    }
    
    sql_outbox = """
        INSERT INTO outbox (id, aggregate_type, aggregate_id, type, payload, created_at)
        VALUES (:id, 'Pedido', :aggregate_id, 'PedidoCriado', :payload, NOW());
    """
    
    # Executa ambas no mesmo bloco transacional ACID
    session.execute(sql_pedido, {"id": pedido_id, "cliente_id": cliente_id, "valor_total": valor_total})
    session.execute(sql_outbox, {"id": evento_id, "aggregate_id": pedido_id, "payload": json.dumps(payload_evento)})
    session.commit()
    print(f"Pedido {pedido_id} e evento {evento_id} persistidos atomicamente!")
```

### 4.3. Consumidor Idempotente Analítico (Python + SQL)

```python
import json

def processar_evento_idempotente(db_conn, evento):
    evento_id = evento['id']
    payload = evento['payload']
    
    cursor = db_conn.cursor()
    try:
        # Registra a chave de idempotência para evitar duplicidade
        cursor.execute(
            """
            INSERT INTO eventos_processados (evento_id, processado_em)
            VALUES (%s, CURRENT_TIMESTAMP)
            ON CONFLICT (evento_id) DO NOTHING;
            """,
            (evento_id,)
        )
        
        # Se foi inserido agora (registro inédito), grava na camada analítica Bronze
        if cursor.rowcount > 0:
            cursor.execute(
                """
                INSERT INTO bronze_pedidos (pedido_id, cliente_id, valor_total, status, evento_bruto)
                VALUES (%s, %s, %s, %s, %s);
                """,
                (payload['pedido_id'], payload['cliente_id'], payload['valor_total'], payload['status'], json.dumps(payload))
            )
            db_conn.commit()
            print(f"Evento {evento_id} ingerido com sucesso na Camada Bronze.")
        else:
            db_conn.rollback()
            print(f"Evento duplicado ignorado: {evento_id}")
            
    except Exception as err:
        db_conn.rollback()
        print(f"Falha ao processar evento {evento_id}: {err}")
```

---

## 5. Boas Práticas e Erros Comuns

### 5.1. O Perigo Oculto dos *Replication Slots* no PostgreSQL
Para realizar o Log-Based CDC, ferramentas de captura criam um **Replication Slot** no PostgreSQL. 
* **Armadilha:** Se o leitor do CDC ou o barramento de destino ficar fora do ar por um período prolongado, o PostgreSQL **reterá todos os arquivos WAL no disco** da instância primária para garantir que o conector não perca nenhum dado quando reconectar.
* **Impacto:** Sem monitoramento de espaço em disco, o WAL acumulará rapidamente até **consumir 100% do disco da produção**, paralisando o banco de dados operacional.
* **Mitigação:** Configure o parâmetro `max_slot_wal_keep_size` (disponível a partir do PostgreSQL 13) para impor um limite máximo de retenção do WAL pelo slot e configure alertas de infraestrutura para monitorar a métrica `pg_replication_slots`.

### 5.2. Limpeza Periódica da Tabela Outbox (*Outbox Cleanup*)
Se você utilizar uma abordagem de consulta na Outbox ou guardar histórico, a tabela `outbox` crescerá indefinitivamente.
* **Boas Práticas:** Quando utilizar CDC, crie uma rotina de expurgo assíncrona ou utilize particionamento de tabela por data (`created_at`) para remover registros antigos de `outbox` periodicamente.

---

## 6. Aplicação no Produto

A adoção do Transactional Outbox com CDC traz impactos diretos na qualidade dos produtos de software:

1. **Rastreabilidade e Auditabilidade Total:** A tabela `outbox` e o log WAL servem como uma fonte imutável da verdade de tudo o que aconteceu na aplicação.
2. **Desacoplamento de Baixa Latência:** A aplicação não precisa aguardar chamadas HTTP lentas ou confirmações de rede para responder ao cliente final na API. A transação é local e a transmissão é assíncrona com latência sub-segundo.
3. **Sistemas Analíticos Confiáveis:** Zera o risco de métricas de produto divergentes causadas por eventos perdidos em falhas de escrita dupla.

---

## 7. Resumo

- **Dual-Write Problem:** Ocorre ao tentar atualizar o banco operacional e publicar mensagens sem transação distribuída, gerando eventos perdidos ou mensagens fantasmas.
- **Transactional Outbox:** Garante atomicidade gravando o dado operacional e o evento na tabela `outbox` dentro da mesma transação ACID local.
- **Log-Based CDC:** Lê as mutações diretamente do arquivo de log do banco (PostgreSQL WAL), oferecendo transmissão em tempo real de altíssima performance e sem overhead de consultas SQL.
- **Garantias de Consumo:** Redes operam em modo *At-Least-Once*. Consumidores downstream devem utilizar chaves de idempotência para ignorar mensagens duplicadas.
- **Atenção Operacional:** Monitore rigorosamente os *Replication Slots* do PostgreSQL para evitar o esgotamento do disco rígido do banco operacional.

---

## 8. Para Aprofundar

- **Microservices Patterns:** *Pattern: Transactional Outbox*, por Chris Richardson.
- **PostgreSQL Documentation:** *Logical Decoding & Replication Slots*.
- **Designing Data-Intensive Applications:** *Chapter 11: Stream Processing*, de Martin Kleppmann.

---

## 9. Questões para Reflexão

1. Por que tentar resolver o problema da escrita dupla utilizando transações distribuídas de duas fases (*Two-Phase Commit - 2PC*) é desaconselhado em arquiteturas modernas de microsserviços?
2. Em qual situação um banco de dados PostgreSQL pode ter seu disco lotado ao utilizar o conector Debezium e qual parâmetro previne a paralisação do banco?
3. Como a combinação da chave de idempotência (`event_id`) com cláusulas `ON CONFLICT DO NOTHING` em SQL protege uma camada analítica de dados duplicados?
