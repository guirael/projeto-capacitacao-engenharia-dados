### ETL vs. ELT: Estratégias de Integração e Transformação de Dados

**Objetivo:** Compreender as definições, o funcionamento e as oito diferenças fundamentais entre os padrões ETL (Extract, Transform, Load) e ELT (Extract, Load, Transform), identificando vantagens, desafios, segurança de dados sensíveis (PII) e casos de uso ideais para cada abordagem.
**Público-alvo:** Engenheiros de Dados, Desenvolvedores Backend, Arquitetos de Soluções e Analistas de Dados.
**Tempo estimado de leitura:** 16 minutos
**Pré-requisitos:** Ciclo de Vida dos Dados (`ciclo-de-vida-dos-dados.md`).

--------------------------------------------------------------------------------

#### 1. Contextualização

Todo sistema analítico precisa consolidar informações dispersas em bancos relacionais, sistemas NoSQL, CRMs, ERPs, APIs, logs de aplicações e dispositivos IoT. Os dois principais processos de integração que levam esses dados da origem ao destino analítico são o **ETL** e o **ELT**.

Embora ambos executem as mesmas três etapas essenciais — **Extrair, Transformar e Carregar** — a inversão na ordem dessas operações muda profundamente os requisitos de infraestrutura, os custos de nuvem, a velocidade de disponibilização, a manutenção dos pipelines e a proteção de dados sensíveis. Escolher conscientemente entre ETL e ELT é uma decisão arquitetural central em projetos modernos de dados.

--------------------------------------------------------------------------------

#### 2. Conceitos Fundamentais

##### 2.1. O que distingue ETL de ELT?

```text
ETL (Extract -> Transform -> Load):
[ Fontes ] ──(Extrair)──> [ Área de Preparação / Servidor ETL ] ──(Carregar Dados Prontos)──> [ DW / Destino ]

ELT (Extract -> Load -> Transform):
[ Fontes ] ──(Extrair)──> [ Cloud DW / Data Lake / Lakehouse ] ──(Transformar Internamente via SQL/Spark)──> [ Camadas Refinadas ]
```

* **ETL (Extrair, Transformar, Carregar):** Surgiu na década de 1970 e tornou-se o padrão clássico de projetos de Data Warehouse. Os dados brutos são extraídos e transformados **fora do sistema de destino** (em uma área de preparação ou servidor intermediário) para se adequarem a um esquema predefinido antes de serem carregados.
* **ELT (Extrair, Carregar, Transformar):** Ganhou escala por volta de 2010 com o avanço da computação em nuvem. Os dados brutos são carregados **imediatamente no sistema de destino** (Cloud DW, Data Lake ou Lakehouse) e transformados **dentro do próprio destino**, aproveitando sua capacidade computacional escalável (com ferramentas como SQL e **dbt**).

##### 2.2. Oito Diferenças Fundamentais entre ETL e ELT

| Dimensão | ETL (Extract, Transform, Load) | ELT (Extract, Load, Transform) |
| ------ | ------ | ------ |
| **1. Ordem e local das etapas** | Transformação ocorre em trânsito, em área de preparação externa antes da carga. | Carga bruta ocorre direto no destino; transformação é feita dentro do próprio destino. |
| **2. Tipos de dados** | Mais adequado para **dados estruturados** compatíveis com esquema predefinido. | Projetado para dados **estruturados, semiestruturados e não estruturados** (*schema-on-read*). |
| **3. Volume de dados** | Mais adequado para conjuntos de dados menores ou médios. | Projetado para **Big Data** e grandes volumes em nuvem. |
| **4. Velocidade** | Movimentação inicial mais lenta pela transformação prévia, mas o dado chega pronto para uso. | Carga muito mais rápida ao destino; dados não estruturados podem levar tempo até serem formatados. |
| **5. Custo** | Custo inicial mais alto (infraestrutura intermediária e engenharia dedicada). | Custo inicial menor em stacks simples; crescimento imprevisível de volume pode elevar custos em nuvem. |
| **6. Manutenção** | Maior manutenção: mudanças nas fontes ou nos requisitos exigem reengenharia do pipeline. | Menor manutenção estrutural devido à simplicidade da carga bruta e transformações modulares. |
| **7. Privacidade e segurança** | Permite **mascarar ou criptografar PII em trânsito** antes que cheguem ao destino. | Dados brutos entram no destino primeiro; exige forte **governança de dados** na nuvem contra exposição. |
| **8. Contexto histórico** | Consolidado desde a década de 1970 em ambientes on-premises e legados. | Padrão moderno impulsionado pela computação em nuvem (~2010 em diante). |

##### 2.3. Benefícios e Desafios

* **Benefícios do ELT:** Movimentação mais rápida; maior resiliência (falhas na transformação não interrompem a ingestão bruta); reutilização dos dados brutos originais por diferentes stakeholders; alta escalabilidade em nuvem; eficiência de custos iniciais.
* **Desafios do ELT:** Exigência rigorosa de segurança/governança para dados brutos sensíveis no destino; possível aumento progressivo de custos de computação e armazenamento na nuvem; baixa compatibilidade com infraestrutura legada limitada.
* **Benefícios do ETL:** Melhoria da qualidade (limpeza e desduplicação) antes da entrada no destino; forte apoio à conformidade regulatória ao proteger dados sensíveis em trânsito; compatibilidade com sistemas legados locais; redução do volume armazenado no destino por filtragem prévia.
* **Desafios do ETL:** Necessidade de infraestrutura intermediária e definição prévia de todas as regras de negócio; maior investimento inicial em mão de obra e servidores; fragilidade diante de mudanças inesperadas de esquema na origem.

##### 2.4. Processamento em Tempo Real e Ferramentas

Tanto ETL quanto ELT podem operar em lote (*batch*) ou integrados a fluxos contínuos de eventos (como **Apache Kafka**) para casos de tempo real. No ecossistema ELT moderno, ferramentas baseadas em SQL como o **dbt** (*data build tool*) são amplamente utilizadas para transformar dados diretamente dentro de plataformas como BigQuery, Snowflake, Redshift e Lakehouses.

--------------------------------------------------------------------------------

#### 3. Aplicação Prática: O Cenário TechStore

Na **TechStore**, coexistem dois cenários distintos de integração que ilustram quando usar cada padrão:

1. **Cenário ELT (Logs de Navegação e Pedidos no Lakehouse):** A TechStore coleta milhões de eventos de clique em JSON diariamente. A equipe usa ELT para carregar os eventos brutos rapidamente na camada Bronze do Lakehouse e depois executa transformações SQL com dbt para gerar modelos analíticos nas camadas Silver e Gold.
2. **Cenário ETL (Dados Financeiros e PII de Clientes):** Ao integrar dados de cartão e documentos pessoais de um sistema ERP legado para relatórios de auditoria, a equipe utiliza ETL para **mascarar e criptografar informações de identificação pessoal (PII)** em trânsito antes que qualquer registro seja persistido no repositório analítico em nuvem.

--------------------------------------------------------------------------------

#### 4. Exemplo Técnico: Comparativo Prático em SQL / Pipeline

Abaixo estão representadas as duas lógicas: filtragem e mascaramento prévio (ETL) versus carga bruta e transformação no destino (ELT).

```sql
-- =========================================================================
-- ABORDAGEM ETL (Executada em área de preparação ANTES de carregar no DW)
-- Mascara PII e filtra registros inválidos antes da carga final
-- =========================================================================
SELECT
    pedido_id,
    SHA2(cpf_cliente, 256) AS cpf_hash_anonimizado, -- Proteção de PII em trânsito
    UPPER(TRIM(categoria)) AS categoria_padronizada,
    valor_total
FROM staging_erp_pedidos
WHERE status <> 'CANCELADO_TESTE'
  AND valor_total > 0;


-- =========================================================================
-- ABORDAGEM ELT (Executada DENTRO do Data Warehouse / Lakehouse após carga bruta)
-- Dados brutos já estão salvos na camada raw/bronze para reuso futuro
-- =========================================================================
CREATE OR REPLACE TABLE gold.receita_diaria AS
SELECT
    DATE(event_timestamp) AS data_venda,
    categoria,
    COUNT(DISTINCT order_id) AS total_pedidos,
    SUM(amount)              AS receita_bruta
FROM bronze.raw_orders_json
GROUP BY 1, 2;
```

--------------------------------------------------------------------------------

#### 5. Boas Práticas e Erros Comuns

##### Boas Práticas
* **Use ELT como padrão em nuvem para grandes volumes:** Carregue os dados brutos rapidamente no Lakehouse/DW e mantenha a camada original intacta para reprocessamentos e novos casos de uso.
* **Use ETL quando conformidade e privacidade exigirem proteção em trânsito:** Em setores como saúde e finanças, mascare ou criptografe dados sensíveis (PII) antes da persistência no destino analítico.
* **Adote versionamento e testes nas transformações:** Ferramentas como dbt permitem aplicar engenharia de software (Git, testes, linhagem) sobre transformações ELT.

##### Erros Comuns
* **Achar que o ELT eliminará completamente o ETL:** O ETL continua indispensável para migração de sistemas legados, unificação de formatos heterogêneos antes da carga e proteção rigorosa de PII em trânsito.
* **Carregar dados brutos via ELT sem governança de acesso:** Expor tabelas brutas contendo e-mails, CPFs ou dados sensíveis sem controle de acesso (RBAC) cria riscos graves de conformidade (LGPD/GDPR).
* **Escrever regras de negócio complexas em scripts ETL rígidos:** Torna qualquer alteração de métrica lenta e dependente de reengenharia completa do pipeline.

--------------------------------------------------------------------------------

#### 6. Aplicação no Produto

A escolha adequada entre ETL e ELT equilibra agilidade, custo e segurança para o produto:
* **Velocidade para Analytics e IA:** Com ELT, novos dados ficam disponíveis rapidamente no destino para que analistas e cientistas de dados criem modelos sob demanda.
* **Segurança em indústrias reguladas:** Com ETL (ou abordagens híbridas), a empresa cumpre exigências legais garantindo que dados sensíveis não entrem em texto claro no ambiente analítico.
* **Otimização de custos:** Filtrar dados irrelevantes via ETL reduz volume em nuvem, enquanto o ELT evita manter servidores intermediários ociosos.

--------------------------------------------------------------------------------

#### 7. Resumo

* **ETL** transforma os dados em uma área de preparação **antes** da carga; **ELT** carrega os dados brutos **primeiro** e transforma **dentro** do sistema de destino.
* **ELT** destaca-se em Big Data, dados semi/não estruturados, velocidade de ingestão e reutilização em nuvem (Cloud DWs e Lakehouses).
* **ETL** destaca-se em sistemas legados, sincronização prévia de múltiplas fontes e **proteção de dados sensíveis (PII) em trânsito**.
* Na prática, muitas organizações combinam ambos os padrões conforme os requisitos de cada carga de trabalho.

--------------------------------------------------------------------------------

#### 8. Para Aprofundar

* **Artigo:** *ELT versus ETL: semelhanças e diferenças* — IBM Think.
* **Guia Interno:** *Fundamentos e Ciclo de Vida dos Dados* (`ciclo-de-vida-dos-dados.md`).
* **Ferramentas:** Documentação oficial do **dbt** (*data build tool*) e padrões de integração contínua com Apache Kafka.

--------------------------------------------------------------------------------

#### 9. Questões para Reflexão

1. Por que o padrão ELT pode representar um risco de conformidade (LGPD/GDPR) se implementado sem controles de acesso e mascaramento na camada de destino?
2. Em que situação a transformação prévia (ETL) reduz custos de armazenamento e processamento na nuvem em comparação ao carregamento bruto (ELT)?
3. Como uma empresa pode combinar ETL e ELT em uma mesma arquitetura sem criar silos de dados?
