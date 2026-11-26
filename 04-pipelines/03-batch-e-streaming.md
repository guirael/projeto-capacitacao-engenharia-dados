### Processamento Batch vs. Streaming: Escolhendo a Arquitetura Certa

**Objetivo:** Compreender as diferenças técnicas e de negócio entre processamento em lote (*Batch*), transmissão contínua (*Streaming*) e *Micro-batch*, analisando desafios ocultos de tempo e estado, arquiteturas híbridas (Lambda e Kappa) e um checklist prático de decisão.
**Público-alvo:** Engenheiros de Dados, Desenvolvedores Backend, Arquitetos de Software e Líderes Técnicos.
**Tempo estimado de leitura:** 16 minutos
**Pré-requisitos:** Ciclo de Vida dos Dados (`ciclo-de-vida-dos-dados.md`).

--------------------------------------------------------------------------------

#### 1. Contextualização

Os sistemas de dados modernos enfrentam um desafio duplo: entregar insights com agilidade crescente e manter alta confiabilidade em escala. Nesse cenário, decidir entre **processamento em lote (*Batch*)** e **processamento em fluxo contínuo (*Streaming*)** é uma das escolhas arquiteturais mais críticas que uma equipe de Engenharia de Dados precisa tomar.

Ambas as abordagens são válidas, mas otimizam variáveis opostas: latência, custo, complexidade operacional e facilidade de reprocessamento. A decisão inteligente não consiste em adotar "streaming para tudo", mas em alinhar o desenho técnico ao **valor de negócio do tempo** para cada caso de uso.

--------------------------------------------------------------------------------

#### 2. Conceitos Fundamentais

##### 2.1. Batch Processing (Processamento em Lote)

No **Batch Processing**, os dados são coletados e acumulados ao longo de uma janela de tempo fixa (minutos, horas ou dias) e processados posteriormente como um único trabalho agendado.

* **Funcionamento:** Dados gerados por apps, bancos ou sensores são armazenados no Data Lake ou Data Warehouse; um job agendado executa transformações, agregações e validações; os resultados são publicados para painéis ou sistemas downstream.
* **Características:**
  * **Latência mais alta:** Resultados disponíveis apenas após a conclusão do lote.
  * **Alta taxa de transferência (*throughput*):** Muito eficiente para volumes massivos.
  * **Modelo mental simples:** Início e fim claros, com reprocessamento histórico direto.
  * **Custo reduzido:** Mais econômico quando tempo real não é necessário.

##### 2.2. Stream Processing (Processamento Contínuo) e Micro-batch

No **Stream Processing**, cada evento é processado continuamente assim que ocorre, gerando saídas com atraso mínimo (milissegundos a segundos). Uma variação intermediária muito comum é o **Micro-batch** (padrão no Spark Structured Streaming), que agrupa eventos em janelas curtíssimas (ex.: 5 a 30 segundos) para equilibrar baixa latência e simplicidade.

* **Funcionamento do Streaming:** Eventos emitidos (cliques, transações, logs) são capturados por um *message broker* (como Apache Kafka); um processador de stream aplica regras e transformações continuamente; as saídas alimentam alertas, dashboards ao vivo ou modelos de Machine Learning.

| Dimensão | Batch Processing | Micro-batch | Stream Processing |
| ------ | ------ | ------ | ------ |
| **Latência** | Minutos a horas | Segundos | Milissegundos a sub-segundo |
| **Estilo de Execução** | Trabalhos periódicos agendados | Janelas curtas contínuas | Fluxo contínuo 24/7 (evento a evento) |
| **Complexidade** | Baixa a moderada | Moderada | Alta (estado, ordenação, *watermarks*) |
| **Reprocessamento** | Simples (reexecutar lote/partição) | Moderado | Requer *replay* de eventos ou camada auxiliar |
| **Casos de Uso Ideais** | BI tradicional, fechamentos financeiros, joins pesados, treino de ML | Ingestão *near-real-time* para dashboards operacionais | Detecção de fraude no ato, alertas críticos, análise preditiva imediata |

##### 2.3. A Complexidade Oculta no Streaming

Muitas equipes subestimam os desafios técnicos do streaming em comparação ao batch (onde o dado está "parado"):
1. **Tempo de Evento vs. Tempo de Processamento (*Event Time vs. Processing Time*):** Um evento gerado no celular do usuário às 14:00 pode chegar ao servidor apenas às 14:12 devido à queda de conexão móvel, exigindo tratamento de eventos atrasados (*watermarks*).
2. **Processamento *Stateful*:** Manter estado contínuo em memória (como contagem de sessões ou janelas deslizantes de 10 minutos) enquanto milhões de eventos fluem exige alta maturidade operacional.
3. **Operação 24/7 e Desduplicação:** Sistemas contínuos exigem monitoramento ininterrupto, gestão rigorosa de contratos de dados e tratamento de duplicidades e ordenação.

##### 2.4. Arquiteturas Híbridas: Lambda e Kappa

Em vez de escolher exclusivamente um paradigma, plataformas modernas (como Data Lakehouses alimentados por CDC via Debezium) unem os dois mundos:
* **Arquitetura Lambda:** Mantém duas trilhas paralelas — uma camada **Batch** para garantir precisão histórica completa e uma camada **Speed (Streaming)** para resultados imediatos em tempo real.
* **Arquitetura Kappa:** Simplifica a infraestrutura mantendo **apenas o pipeline de Streaming**, tratando o reprocessamento histórico como um *replay* dos eventos armazenados no log do barramento (ex.: Kafka).

--------------------------------------------------------------------------------

#### 3. Aplicação Prática: O Cenário TechStore

Na **TechStore**, a equipe de Engenharia de Dados aplica ambos os paradigmas de acordo com a urgência de cada processo de negócio:
1. **Streaming (Detecção de Fraude e Logística):** No checkout com cartão de crédito, um pipeline em streaming analisa transações em milissegundos para bloquear tentativas suspeitas de fraude no ato. Na logística, um fluxo contínuo atualiza painéis de entregas em andamento em tempo real.
2. **Batch (Fechamento Financeiro e Relatórios Executivos):** Às 02:00 AM, um job batch consolidado executa joins pesados entre vendas, estornos, impostos e estoque para gerar o fechamento financeiro diário e os relatórios semanais da diretoria — onde a precisão contábil supera a necessidade de milissegundos.

--------------------------------------------------------------------------------

#### 4. Exemplo Técnico: Unificação Batch e Streaming com PySpark

No PySpark Structured Streaming, o mesmo código declarativo pode operar continuamente em streaming ou em modo lote sob demanda utilizando `trigger(availableNow=True)`:

```python
from pyspark.sql import functions as F

# Leitura de fluxo contínuo de eventos de pedidos (Kafka ou arquivos)
stream_pedidos = (
    spark.readStream
    .format("delta")
    .table("bronze.orders_events")
)

# Agregação com janela temporal e Watermark para lidar com eventos atrasados
metricas_janela = (
    stream_pedidos
    .withWatermark("event_timestamp", "10 minutes")
    .groupBy(
        F.window("event_timestamp", "5 minutes"),
        F.col("category")
    )
    .agg(F.sum("amount").alias("receita_5min"))
)

# Escrita: use trigger(processingTime="30 seconds") para micro-batch contínuo
# ou trigger(availableNow=True) para processar tudo em lote e encerrar (custo reduzido)
query = (
    metricas_janela.writeStream
    .format("delta")
    .outputMode("update")
    .option("checkpointLocation", "/checkpoints/gold_receita_5min")
    .trigger(processingTime="30 seconds")
    .toTable("gold.receita_tempo_real")
)
```

--------------------------------------------------------------------------------

#### 5. Boas Práticas e Erros Comuns

##### Boas Práticas
* **Use o Checklist de Decisão antes de construir:**
  1. *Qual a latência necessária?* Se a decisão pode esperar uma hora, prefira **Batch**.
  2. *O foco é automação ou análise?* Ações automáticas imediatas (bloqueios, alertas) pedem **Streaming**.
  3. *Qual a maturidade da equipe?* Streaming exige monitoramento 24/7 e contratos de dados rígidos.
* **Combine modelos no Lakehouse:** Use streaming para alertas e reações imediatas e batch para fechamentos financeiros, reconciliações e relatórios regulatórios.
* **Defina *Watermarks* explícitos:** Em agregações temporais de streaming, estabeleça limites claros para aceitar eventos atrasados sem estourar a memória de estado.

##### Erros Comuns
* **Adotar Streaming por *hype* quando o consumidor olha o dashboard uma vez por dia:** Gera custos contínuos de computação 24/7 e complexidade desnecessária sem retorno de negócio.
* **Ignorar a diferença entre *Event Time* e *Processing Time*:** Contabilizar vendas pelo horário em que o servidor processou o arquivo e não pelo horário real da compra distorce séries históricas.
* **Subestimar o reprocessamento no Streaming:** Não planejar como reexecutar 12 meses de histórico caso uma regra de negócio mude.

--------------------------------------------------------------------------------

#### 6. Aplicação no Produto

Alinhar o paradigma de processamento ao valor do tempo traz impacto direto para o produto:
* **Segurança e Prevenção de Perdas:** Reagir em milissegundos a fraudes ou anomalias protege a receita e a confiança dos usuários.
* **Eficiência de Custos:** Manter relatórios gerenciais e treinamentos periódicos em Batch evita gastos contínuos de clusters 24/7.
* **Agilidade Operacional:** Dashboards operacionais em *near-real-time* (via micro-batch) permitem que times de logística e suporte ajam sobre gargalos no mesmo dia.

--------------------------------------------------------------------------------

#### 7. Resumo

* **Batch Processing** processa dados acumulados em janelas fixas — menor custo, menor complexidade e ideal para relatórios, joins pesados e reprocessamentos históricos.
* **Stream Processing** processa eventos continuamente em tempo real — menor latência, maior complexidade (*stateful*, ordenação, *event time*) e ideal para fraudes, alertas e ações imediatas.
* **Arquiteturas Híbridas (Lambda e Kappa)** permitem combinar precisão histórica e baixa latência em uma mesma plataforma (como o Data Lakehouse).
* A escolha certa depende de **latência exigida**, **foco (automação vs. análise)** e **maturidade operacional da equipe**.

--------------------------------------------------------------------------------

#### 8. Para Aprofundar

* **Artigo:** *Batch vs Streaming Processing: Qual Arquitetura de Dados Escolher?* — BIX Tecnologia.
* **Guia Interno:** *Fundamentos e Ciclo de Vida dos Dados* (`ciclo-de-vida-dos-dados.md`).
* **Livro:** *Designing Data-Intensive Applications* (Martin Kleppmann) — Capítulo 11 (Stream Processing).

--------------------------------------------------------------------------------

#### 9. Questões para Reflexão

1. Se um painel executivo é consultado apenas nas reuniões matinais de segunda-feira, qual o custo e o benefício de mantê-lo atualizado em streaming 24/7 em vez de batch diário?
2. Por que eventos provenientes de dispositivos móveis exigem a distinção entre *Event Time* e *Processing Time* em pipelines de streaming?
3. Em qual cenário a Arquitetura Kappa (tudo via replay de streaming) pode ser mais vantajosa que manter dois códigos separados na Arquitetura Lambda?
