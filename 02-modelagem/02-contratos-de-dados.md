# Modelagem e Contratos de Dados (ODCS)

> **Objetivo:** Compreender a transição da modelagem transacional para a analítica, aplicar estratégias de evolução de esquemas e implementar Contratos de Dados (*Data Contracts*) no padrão ODCS para garantir a qualidade desde a origem (*shift-left*).
> **Público-alvo:** Desenvolvedores de software, arquitetos de aplicações e engenheiros backend.
> **Tempo estimado de leitura:** 20 minutos
> **Pré-requisitos:** Módulo 2 (Fundamentos e Ciclo de Vida dos Dados) e Módulo 3 (Pensamento Arquitetural).

---

## 1. Contextualização

Em arquiteturas de microsserviços e ecossistemas distribuídos, é comum que equipes de desenvolvimento alterem a estrutura de um banco de dados relacional ou o payload de uma API para atender a uma nova funcionalidade do produto. Se uma coluna for renomeada, o tipo de um atributo for modificado (por exemplo, de `integer` para `string`), ou um campo for removido, essas alterações produzem "efeitos colaterais catastróficos" a jusante (*downstream*).

Pipelines de dados, modelos de aprendizado de máquina e relatórios executivos que consomem essas informações quebram sem aviso prévio. Esse fenômeno é conhecido como **degradação não gerenciada do esquema** (*schema drift*).

Historicamente, as equipes tentavam resolver esse problema de forma reativa: criando rotinas de limpeza no Data Warehouse ou disparando alertas quando um pipeline falhava na madrugada. A abordagem moderna propõe o **Shift-Left na Qualidade de Dados** — mover a responsabilidade e as verificações de qualidade para a origem (o código da aplicação), tratando os dados expostos como uma API pública regida por um **Contrato de Dados (*Data Contract*)**.

---

## 2. Conceitos Fundamentais

### 2.1. Modelagem Operacional (OLTP) vs. Modelagem Analítica (OLAP)

A modelagem de dados difere drasticamente dependendo do propósito primário do sistema:

* **Modelagem Operacional (3NF - Terceira Forma Normal):** Focada em otimizar a escrita, evitar redundância e garantir a integridade referencial em transações rápidas. Utiliza chaves primárias e estrangeiras estritas, dividindo os dados em muitas tabelas relacionais normalizadas.
* **Modelagem Analítica (Desnormalizada / Dimensional):** Focada em otimizar a velocidade de leitura e simplificar consultas complexas com grandes agregações. Agrupa contextos descritivos em tabelas dimensão e métricas em tabelas fato, aceitando redundância controlada para evitar *joins* dispendiosos.

### 2.2. Identificadores: Business Keys, UUIDs e Surrogate Keys

No desenvolvimento de software e engenharia de dados, três tipos de chaves desempenham papéis distintos:

1. **Chave de Negócio (*Business Key / Natural Key*):** Identificador do mundo real usado pela aplicação (ex: `CPF`, `codigo_sku`, `numero_pedido`). Pode mudar ao longo do tempo por regras regulatórias ou reestruturações do negócio.
2. **UUID (*Universally Unique Identifier*):** Identificador de 128 bits gerado pela aplicação operando de forma distribuída (ex: `a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11`). Excelente para evitar colisão de chaves entre microsserviços sem precisar consultar um banco centralizado.
3. **Chave Substituta (*Surrogate Key*):** Chave primária numérico-sequencial ou hash gerada exclusivamente dentro do ambiente analítico (Data Warehouse/Lakehouse) para identificar uma versão única de um registro (crucial para o tratamento de histórico em *Slowly Changing Dimensions* - SCD Tipo 2).

### 2.3. Evolução de Schemas e Compatibilidade

Quando a estrutura de um evento ou tabela precisa mudar, a alteração deve respeitar regras de compatibilidade para não quebrar os consumidores:

* **Backward Compatibility (Compatibilidade Reversa):** O novo código/esquema consegue ler dados gravados pelo esquema antigo. (Ex: adicionar um campo opcional/nulo).
* **Forward Compatibility (Compatibilidade Futura):** O código antigo consegue ler dados gravados pelo novo esquema, ignorando campos desconhecidos.
* **Full Compatibility:** O esquema é simultaneamente *backward* e *forward compatible*.

### 2.4. O que é um Contrato de Dados (*Data Contract*)?

Um **Contrato de Dados** é um acordo formal, auditável e versionado entre o time produtor (desenvolvedores da aplicação OLTP) e os times consumidores (engenheiros de dados, analistas, cientistas de dados). Ele estabelece:

* **Estrutura de Dados (*Schema*):** Nomes dos campos, tipos de dados, obrigatoriedade e compatibilidade.
* **Semântica:** Definição clara do significado de cada atributo de negócio.
* **Regras de Qualidade:** Restrições formais (intervalos válidos, regex, taxas de nulos permitidas).
* **SLAs/SLOs:** Latência de entrega, frequências de atualização e disponibilidade.
* **Governança:** Proprietário do dado (*Data Owner*), classificação de sensibilidade (PII/LGPD) e políticas de retenção.

O padrão aberto dominante para especificação desses contratos é o **Open Data Contract Standard (ODCS)**, mantido sob a tutela da Linux Foundation AI & Data.

---

## 3. Aplicação Prática

Imagine que na plataforma **TechStore**, o serviço de checkout emita um evento de compra finalizada. Sem um contrato de dados, um desenvolvedor decide alterar o campo `valor_total` de `float` para uma estrutura aninhada em JSON `{"valor": 150.00, "moeda": "BRL"}`.

Se essa alteração for implantada sem comunicação prévia:
1. O pipeline CDC (Debezium) captura o novo evento.
2. O parser da camada Prata tenta converter `valor_total` para numérico e lança exceção.
3. O dashboard de vendas diárias para de atualizar.
4. O modelo de detecção de fraudes passa a receber valores nulos e falha silenciosamente.

Com um **Data Contract ODCS** integrado à esteira de CI/CD:
* A alteração da aplicação dispara um teste automatizado contra o contrato `orders_v1.yaml`.
* O CI identifica uma quebra de compatibilidade (*breaking change*) e bloqueia o *Pull Request*.
* O desenvolvedor é notificado para criar uma nova versão do contrato (`orders_v2.yaml`) mantendo o campo antigo temporariamente ativado (depreciação graciosa).

---

## 4. Exemplo Técnico: Especificação ODCS em YAML

Abaixo está um exemplo real e completo de contrato de dados no padrão **Open Data Contract Standard (ODCS)** para o evento de checkout de pedidos do **TechStore**.

```yaml
dataContractSpecification: 0.9.3
id: urn:techstore:orders:checkout-event
info:
  title: Evento de Checkout de Pedidos (TechStore)
  version: 1.2.0
  description: Contrato de dados oficial publicado pelo microsserviço de Checkout para registrar transações de vendas concluídas.
  owner: Time de Checkout & Pagamentos (checkout-team@techstore.com)
  domain: Vendas

servers:
  production:
    type: kafka
    host: kafka-prod.techstore.internal:9092
    topic: techstore.checkout.orders.v1

models:
  OrderCheckoutEvent:
    description: Representação estruturada de um pedido aprovado.
    type: object
    fields:
      order_id:
        type: string
        format: uuid
        required: true
        description: Identificador único universal (UUID v4) do pedido gerado pela aplicação.
        quality:
          - type: unique
          - type: regex
            pattern: "^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"

      customer_id:
        type: string
        format: uuid
        required: true
        description: UUID do cliente comprador.
        pii: true
        classification: Confidential

      total_amount:
        type: number
        required: true
        description: Valor total transacionado do pedido em Reais (BRL).
        quality:
          - type: min
            value: 0.01
          - type: max
            value: 100000.00

      status:
        type: string
        required: true
        description: Status atual da transação.
        enum:
          - APPROVED
          - PROCESSING
          - CANCELLED

      created_at:
        type: string
        format: date-time
        required: true
        description: Timestamp ISO-8601 da criação do pedido obrigatoriamente em UTC (ex: 2026-10-17T18:00:00Z).

servicelevels:
  freshness:
    description: Tempo máximo de latência entre a gravação no banco transacional e a publicação no tópico Kafka.
    threshold: 5s
  availability:
    description: Uptime do serviço de emissão de eventos.
    percentage: 99.9%
```

---

## 5. Boas Práticas e Erros Comuns

### 5.1. Boas Práticas
* **Sempre utilize UTC para Timestamps:** Armazene e transmita datas no padrão ISO-8601 UTC (`YYYY-MM-DDTHH:MM:SSZ`). Trate fusos horários locais apenas na camada de apresentação (UI/BI).
* **Adote Identificadores Imutáveis (UUIDs):** Evite usar sequenciais de bancos relacionais (`INT AUTOINCREMENT`) em eventos de domínio ou APIs expostas.
* **Valide os Contratos no CI/CD:** Integre ferramentas de linting e verificação de contratos (como `cli` do ODCS ou scripts Python) nas esteiras do GitHub Actions / GitLab CI.
* **Aplique Depreciação Graciosa:** Ao realizar *breaking changes*, mantenha o contrato antigo ativo por um período de transição (SLA de migração).

### 5.2. Erros Comuns
* **Mudar Tipos de Dados Sem Versionamento:** Alterar um atributo de `integer` para `string` sem criar uma nova versão major do contrato.
* **Tipos de Dados Ambíguos em JSON:** Enviar valores monetários como `float` sem definir precisão decimal, gerando problemas de arredondamento IEEE 754.
* **Negligenciar Valores Nulos (*Nullability*):** Não definir explicitamente quais campos são obrigatórios (`required: true`), resultando em exceções `NullPointerException` em pipelines *downstream*.

---

## 6. Aplicação no Produto

Para os produtos de software da **TechStore**, a adoção de Contratos de Dados ODCS proporciona:

1. **Prevenção de Incidentes:** Testes automatizados impedem que código incompatível seja implantado em produção.
2. **Clareza de Responsabilidades:** O time de Checkout assume a autoria e manutenção do contrato do seu domínio, eliminando o empurra-empurra quando um relatório quebra.
3. **Descoberta Autônoma (*Data Discovery*):** Novos desenvolvedores ou analistas consultam os arquivos ODCS versionados no repositório Git para entender exatamente o significado e os limites de cada atributo.

---

## 7. Resumo

* A alteração de esquemas operacionais sem governança é a causa primária de falhas em sistemas analíticos.
* O **Shift-Left na Qualidade de Dados** desloca a responsabilidade da validação para a origem (a aplicação).
* **Contratos de Dados (ODCS)** formalizam esquemas, regras de qualidade, SLAs e semântica em arquivos YAML machine-readable versionados no Git.
* O uso estrito de **UTC**, **UUIDs** e regras de **compatibilidade de esquemas** garante a resiliência das integrações.

---

## 8. Para Aprofundar

* **Open Data Contract Standard (ODCS):** Documentação oficial mantida pelo Bitol Project / Linux Foundation AI & Data.
* **Data Contracts: Deploying Operational Data Pipelines with Confidence** (Andrew Jones, O'Reilly).
* **Fundamentals of Data Engineering** (Joe Reis & Matt Housley) — Capítulo sobre *Data Ingestion and Schema Evolution*.

---

## 9. Questões para Reflexão

1. Por que o uso de `float` para armazenar valores monetários pode causar problemas de integridade nos contratos de dados e como resolver isso?
2. Qual a diferença entre compatibilidade *Backward* e *Forward* em uma evolução de esquema e qual delas permite adicionar novos campos opcionais sem quebrar os consumidores antigos?
3. Como a integração de um contrato ODCS no pipeline de CI/CD do GitHub Actions protege os times de dados contra alterações repentinas feitas pelo time de backend?
