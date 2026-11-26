### Idempotência em Pipelines de Dados: Garantindo Consistência e Tolerância a Falhas

**Objetivo:** Compreender o conceito de idempotência sob as óticas de Engenharia de Software (APIs) e Engenharia de Dados (pipelines), entender sua importância para tolerância a falhas e implementar padrões seguros como *Delete-Write*, *Upsert/Merge* e *Watermarking*.
**Público-alvo:** Engenheiros de Dados, Desenvolvedores Backend e Arquitetos de Software.
**Tempo estimado de leitura:** 15 minutos
**Pré-requisitos:** Fundamentos Práticos de Pipelines e Resiliência (`fundamentos-de-pipelines.md`).

--------------------------------------------------------------------------------

#### 1. Contextualização

Em sistemas distribuídos, a pergunta nunca é *"se"* algo vai falhar, mas *"quando"* vai falhar. Redes oscilam, conexões com bancos caem e servidores reiniciam no meio da execução de scripts. Quando um pipeline quebra após processar metade de um arquivo de 1 milhão de linhas, o orquestrador (como Apache Airflow) normalmente aciona uma nova tentativa automática (*retry*).

Se o pipeline não tiver sido projetado com **idempotência**, essa segunda tentativa duplicará os registros já inseridos anteriormente, inflando métricas financeiras e corrompendo a confiança nos dados. Projetar pipelines idempotentes é um dos pilares fundamentais para construir sistemas de dados confiáveis e à prova de falhas.

--------------------------------------------------------------------------------

#### 2. Conceitos Fundamentais

##### 2.1. O que é Idempotência?

**Idempotência** é a propriedade de poder executar uma mesma operação ou rotina várias vezes e obter **exatamente o mesmo resultado final** que seria obtido em uma única execução. Uma analogia clássica é o botão de chamar o elevador: apertá-lo dez vezes seguidas não faz o elevador ir para o 50º andar — ele executa a mesma ação de levá-lo ao andar desejado.

* **Na Engenharia de Software (APIs REST):**
  * `PUT` e `DELETE` devem ser idempotentes (deletar o usuário ID 10 duas vezes mantém o mesmo estado final: o usuário não existe).
  * `POST` geralmente não é idempotente por padrão, pois tende a criar um novo recurso a cada chamada.
* **Na Engenharia de Dados (Pipelines):**
  * Significa poder **reprocessar um arquivo, uma mensagem ou um lote inteiro de dados** sem gerar duplicidades no destino final, garantindo semântica *Exactly-Once* (exatamente uma vez) no estado armazenado.

##### 2.2. Por que a Idempotência é Indispensável?

1. **Tolerância a Falhas (*Fault Tolerance*):** Permite habilitar *retries* automáticos em orquestradores com total segurança, sem medo de corromper tabelas.
2. **Consistência de Dados:** Garante que analistas de BI e cientistas de dados trabalhem com números reais, livres de inflação artificial por reprocessamentos.
3. **Redução de Custos Operacionais:** Elimina horas de engenharia gastas escrevendo scripts emergenciais de limpeza e desduplicação após incidentes — a recuperação passa a ser simplesmente *"rodar o job novamente"*.

##### 2.3. Principais Métodos de Implementação

| Método | Como Funciona | Melhor Cenário de Uso | Atenção / Trade-off |
| ------ | ------ | ------ | ------ |
| **1. Delete-Write (Sobrescrita de Partição)** | Antes de inserir, apaga tudo o que existe para aquela partição/data específica (dentro de uma transação). | Processamento em lote (*Batch*) particionado por data. | Simples e muito rápido; exige atenção com dados atrasados (*late arriving data*) de dias anteriores. |
| **2. Upsert (Merge)** | Verifica a chave única: se o ID já existe, atualiza (`UPDATE`); se não existe, insere (`INSERT`). | Atualizações incrementais ou mudanças de status (ex.: pedidos) onde não se pode apagar a partição. | Maior consumo de CPU/I/O, pois o banco precisa consultar índices linha a linha. |
| **3. Tabela de Controle (*Watermarking* / *Idempotency Key*)** | Mantém uma tabela auxiliar registrando arquivos ou `event_id`s já processados. Se já constar, ignora. | Ingestão baseada em arquivos ou consumidores de filas/Kafka (*At-Least-Once*). | Exige manutenção e limpeza periódica da tabela de controle. |

--------------------------------------------------------------------------------

#### 3. Aplicação Prática: O Cenário TechStore

Considere a rotina noturna da **TechStore** responsável por ingerir o arquivo `vendas_2026-11-24.csv` (com 1 milhão de linhas) no Data Warehouse às 03:00 AM. Às 03:15 AM, após inserir 500.000 linhas, a conexão cai e o script falha.

* **Sem Idempotência (O Caos):** O orquestrador reinicia o job do zero. As primeiras 500.000 linhas são inseridas novamente, seguidas das outras 500.000. O banco passa a registrar **1,5 milhão de linhas**, inflando a receita do dia em 50% e induzindo a diretoria a decisões erradas.
* **Com Idempotência (O Ideal):** O pipeline utiliza **Delete-Write transacional por partição** ou **Upsert (Merge)** pela chave natural do pedido. Ao reiniciar, o sistema limpa ou atualiza os registros daquela data/chave e completa a carga com exatamente **1 milhão de registros íntegros**.

--------------------------------------------------------------------------------

#### 4. Exemplo Técnico: Delete-Write Transacional e Merge/Upsert

##### 4.1. Abordagem Delete-Write em SQL (com Transação Atômica)

```sql
-- Envolver em transação garante que, se o INSERT falhar, o DELETE sofre rollback
BEGIN TRANSACTION;

-- Passo 1: Limpa apenas a partição/data específica que será reprocessada
DELETE FROM dw.fato_vendas
WHERE data_venda = '2026-11-24';

-- Passo 2: Insere os dados limpos da camada staging
INSERT INTO dw.fato_vendas (id_venda, id_cliente, sku, data_venda, valor_total)
SELECT id_venda, id_cliente, sku, data_venda, valor_total
FROM staging.vendas_diarias
WHERE data_venda = '2026-11-24';

COMMIT;
```

##### 4.2. Abordagem Upsert (MERGE) em SQL / Lakehouse

```sql
MERGE INTO dw.fato_vendas AS target
USING staging.vendas_atualizadas AS source
ON target.id_venda = source.id_venda
WHEN MATCHED THEN
    UPDATE SET
        target.valor_total = source.valor_total,
        target.status      = source.status
WHEN NOT MATCHED THEN
    INSERT (id_venda, id_cliente, sku, data_venda, valor_total, status)
    VALUES (source.id_venda, source.id_cliente, source.sku, source.data_venda, source.valor_total, source.status);
```

--------------------------------------------------------------------------------

#### 5. Boas Práticas e Erros Comuns

##### Boas Práticas ("Diretrizes de Ouro")
* **Defina uma Chave Única de Negócio (*Natural Key*):** Nunca dependa apenas de IDs auto-incrementais gerados na hora da inserção; use chaves do domínio (ex.: `numero_pedido` ou combinação `data + id_cliente + sku`).
* **Trabalhe com Particionamento:** Apagar e reescrever uma partição diária (`DELETE WHERE data = X`) é muito mais barato e rápido do que executar *Upsert* na tabela inteira.
* **Preserve a Imutabilidade na Origem:** Nunca altere arquivos brutos (*Raw Data*), permitindo reprocessamentos fiéis a qualquer momento.
* **Envolva operações em Transações (Atomicidade):** Garante que uma falha após o `DELETE` não deixe a tabela vazia por meio de `rollback`.
* **Teste o cenário de falha:** Não teste apenas o "caminho feliz"; interrompa o script na metade em desenvolvimento, execute novamente e confirme que não houve duplicação.

##### Erros Comuns
* **Fazer `INSERT` / `append` cego em pipelines batch:** Qualquer reexecução por falha ou ajuste de métrica duplicará toda a base.
* **Não possuir chave primária confiável:** Sem um identificador único determinístico, torna-se praticamente impossível implementar *Upsert* ou controle de duplicidade.
* **Esquecer dados atrasados (*Late Arriving Data*) no Delete-Write:** Se um registro de 3 dias atrás chegar hoje, ele precisa reprocessar a partição da data original, não a de hoje.

--------------------------------------------------------------------------------

#### 6. Aplicação no Produto

Pipelines idempotentes protegem diretamente a confiabilidade do produto e a rotina do time de engenharia:
* **Confiabilidade Executiva:** Relatórios financeiros, faturamento e metas de produto mantêm exatidão mesmo diante de instabilidades de nuvem.
* **Recuperação Autônoma:** Orquestradores recuperam falhas transitórias automaticamente via *retries*, reduzindo alertas noturnos e trabalho manual (*toil*).
* **Reprocessamentos Seguros (*Backfills*):** Quando uma regra de cálculo muda, é possível reprocessar meses de histórico com segurança usando o mesmo pipeline.

--------------------------------------------------------------------------------

#### 7. Resumo

* **Idempotência** garante que executar um pipeline múltiplas vezes produza exatamente o mesmo resultado final de uma única execução.
* Viabiliza **tolerância a falhas (*retries*)**, **consistência (*Exactly-Once*)** e **redução de custos operacionais**.
* Os três principais métodos de implementação são **Delete-Write (por partição)**, **Upsert (Merge)** e **Tabela de Controle (*Watermarking* / *Idempotency Key*)**.
* Boas práticas essenciais incluem definir chaves naturais únicas, particionar por data, usar transações atômicas e testar falhas propositalmente.

--------------------------------------------------------------------------------

#### 8. Para Aprofundar

* **Artigo:** *Idempotência* — Data Universe (Alexandre Polselli).
* **Guia Interno:** *Fundamentos Práticos de Pipelines e Resiliência* (`fundamentos-de-pipelines.md`).
* **Padrões Relacionados:** *Transactional Outbox* e *Idempotency Key* em consumidores Kafka.

--------------------------------------------------------------------------------

#### 9. Questões para Reflexão

1. Qual a diferença de custo computacional e complexidade entre implementar idempotência via *Delete-Write* em partição diária versus *Upsert (Merge)* linha a linha?
2. Por que envolver o `DELETE` e o `INSERT` dentro de uma mesma transação ACID (`BEGIN TRANSACTION ... COMMIT`) é crítico na estratégia *Delete-Write*?
3. Como você adaptaria um pipeline *Delete-Write* diário para lidar corretamente com eventos atrasados (*late arriving data*) que chegam com três dias de atraso?
