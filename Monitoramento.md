# Monitoramento e Observabilidade

O E-monitor roda 24/7 e depende de streams de terceiros. Por isso a observabilidade é parte do produto: o objetivo não é esconder falhas das emissoras, e sim **evidenciá-las** rápido.

A pilha é toda auto-hospedada e sobe no mesmo Docker Compose da aplicação:

| Ferramenta | Papel | Configuração |
|---|---|---|
| **Prometheus** | Coleta métricas e avalia regras de alerta | `infra/prometheus/prometheus.yml`, `infra/prometheus/alerts.yml` |
| **Grafana** | Dashboards, provisionados por arquivo | `infra/grafana/dashboards/`, `infra/grafana/datasources/` |
| **Alertmanager** | Agrupa e roteia alertas | `infra/alertmanager/alertmanager.yml` |
| **Jaeger** (OpenTelemetry) | Traces distribuídos | `OTEL_*` no serviço `api` do Compose |
| **node-exporter** | Lê métricas de backup escritas em arquivo | Compose, modo *textfile* |

Além disso, o próprio portal tem telas de monitoramento (ver [no fim da página](#monitoramento-dentro-do-próprio-portal)).

```mermaid
flowchart TB
  API["<b>API (Go)</b><br/>/metrics"]
  BK["<b>Serviço de<br/>backup</b>"]
  NODE["<b>node-exporter</b>"]
  PROM["<b>Prometheus</b>"]
  GRAF["<b>Grafana</b><br/>3 dashboards"]
  AM["<b>Alertmanager</b>"]
  CH(["Canal de<br/>notificação"])
  JG["<b>Jaeger</b><br/>traces"]

  BK -->|arquivos .prom| NODE
  API -->|scrape 15 s| PROM
  NODE -->|scrape| PROM
  API -->|spans OTLP| JG
  PROM --> GRAF
  PROM -->|regras| AM
  AM --> CH
```

---

## Prometheus

O `prometheus.yml` define coleta a cada **15 segundos** de dois alvos:

| Job | Alvo | O que expõe |
|---|---|---|
| `radiocheck_api` | `api:8080` (`/metrics`) | Todas as métricas `radiocheck_*` da aplicação |
| `node_exporter` | `node-exporter:9100` | As métricas de backup e de teste de restauração, escritas em arquivo pelo script de backup |

### Métricas expostas pela API

Todas começam com `radiocheck_`.

**Captura e workers**

| Métrica | Tipo | Significado |
|---|---|---|
| `worker_active_total` | gauge | Workers de captura em execução |
| `worker_bytes_received_total{station_id}` | counter | Bytes recebidos do stream por emissora |
| `worker_reconnects_total{station_id}` | counter | Tentativas de reconexão |
| `worker_stall_restarts_total{station_id}` | counter | Reinícios por estagnação (conectado sem áudio) |
| `worker_connect_backoff_seconds{station_id}` | gauge | Espera atual do circuit breaker de conexão |
| `worker_commercials{station_id}` | gauge | Comerciais carregados no worker |
| `worker_reconcile_runs_total{station_id,outcome}` | counter | Ciclos do reconciliador de materiais por emissora |
| `fleet_reconcile_actions_total{action}` | counter | Correções aplicadas pelo reconciliador da frota |
| `station_threshold{station_id}` | gauge | Limiar mínimo de hashes em vigor por emissora |
| `station_threshold_refreshes_total{station_id,outcome}` | counter | Atualizações do limiar dinâmico |

**Detecção e auditoria**

| Métrica | Tipo | Significado |
|---|---|---|
| `detections_total{station_id,status}` | counter | Detecções por emissora e estado |
| `match_window_duration_seconds{station_id}` | histogram | Duração de cada janela de matching (base da capacidade) |
| `match_disambiguation_total{action}` | counter | Efeitos da desambiguação de cortes (suprimida, retratada, reatribuída etc.) |
| `match_short_single_window_total` | counter | Detecções de material curto confirmadas em uma janela |
| `cooldown_possible_reair_total{station_id}` | counter | Possíveis reveiculações engolidas pelo cooldown |
| `audit_attempts_total{result}` | counter | Auditorias de evidência por resultado (aprovada, rejeitada, erro) |
| `audit_score`, `audit_coverage`, `audit_duration_seconds` | histogram | Pontuação, cobertura e duração da auditoria |

**Evidência e armazenamento**

| Métrica | Tipo | Significado |
|---|---|---|
| `evidence_upload_failures_total` | counter | Falhas ao enviar evidência ao S3 |
| `evidence_queue_size` | gauge | Itens na fila de reenvio de evidência |
| `evidence_storage_bytes{tier}` | gauge | Armazenamento por camada |
| `evidence_tier_movements_total{from,to}` | counter | Objetos movidos entre camadas |
| `evidence_tiering_last_run_timestamp` | gauge | Última execução do job de camadas |
| `evidence_tiering_errors_total` | counter | Erros não fatais do job de camadas |
| `evidence_pruned_total`, `evidence_pruned_bytes_total` | counter | Clipes e bytes apagados pela retenção local |

**Campanhas, categorização e jobs**

| Métrica | Tipo | Significado |
|---|---|---|
| `campaigns_by_status{status}` | gauge | Campanhas por estado do ciclo de vida |
| `campaign_lifecycle_transitions_total{from,to}` | counter | Transições automáticas de estado |
| `recategorize_failures_total{origin}` | counter | Falhas de recategorização por origem |
| `projection_drift_healed_total{from,to}` | counter | Categorias corrigidas pelo reconciliador |
| `projection_drift_last_run` | gauge | Divergências achadas no último ciclo |
| `calibration_runs_total{result}`, `calibration_duration_seconds` | counter, histogram | Execuções da calibração |
| `calibration_last_success_timestamp{station_id}` | gauge | Última calibração bem-sucedida |
| `fingerprint_stuck{status}`, `fingerprint_retries_total{status}` | gauge, counter | Materiais com fingerprint preso e reenvios |
| `notifications_sent_total{type}`, `notifications_failed_total{type}`, `notifications_recipients{type}` | counter, gauge | E-mails de alerta de campanha |

**Webhooks**

| Métrica | Tipo | Significado |
|---|---|---|
| `webhook_deliveries_total{status}` | counter | Entregas por estado (enfileirada, entregue, falha, nova tentativa, morta) |
| `webhook_delivery_duration_seconds` | histogram | Duração das requisições de entrega |
| `webhook_queue_size` | gauge | Entregas pendentes |
| `webhook_dlq_size` | gauge | Entregas mortas (dead-letter) |

**Backup (via arquivo de texto no node-exporter)**

| Métrica | Significado |
|---|---|
| `postgres_backup_last_success_timestamp` | Instante do último backup bem-sucedido |
| `postgres_backup_size_bytes`, `postgres_backup_duration_seconds` | Tamanho e duração do último backup |
| `postgres_restore_test_last_status` | Resultado do último teste de restauração (1 ok, 0 falha) |

---

## Alertas (Prometheus)

As regras ficam em `infra/prometheus/alerts.yml`. Cada alerta importante tem um runbook no repositório com causas prováveis e ações.

### Grupo `radiocheck`

| Alerta | Condição resumida | Severidade |
|---|---|---|
| `StreamDownProlongado` | Nenhum byte recebido por 10 minutos com workers ativos | crítico |
| `EvidenceUploadFailures` | Mais de 10 falhas de upload de evidência na última hora | crítico |
| `DiskSpaceCritical` | Menos de 5% livre num sistema de arquivos real | crítico |
| `DiskSpaceWarning` | Menos de 15% livre por 15 minutos | aviso |
| `BackupNotRunning` | Último backup bem-sucedido há mais de 26 horas | crítico |
| `BackupMetricMissing` | A métrica de backup nunca apareceu (o pipeline pode estar quebrado) | crítico |
| `RestoreTestFailed` | O último teste de restauração falhou | crítico |
| `EvidenceTieringStalled` | Job de camadas de evidência sem rodar há mais de 48 horas | aviso |
| `CalibrationStale` | Calibração de uma emissora sem sucesso há mais de 14 dias | aviso |

### Grupo `radiocheck-novos`

| Alerta | Condição resumida | Severidade |
|---|---|---|
| `MultipleStreamsDown` | Três ou mais workers sem dados em 5 minutos (sugere causa comum, como a rede de saída) | crítico |
| `EvidenceQueueGrowing` | Fila de evidência acima de 100 itens e crescendo por 15 minutos | aviso |
| `DetectionRateAnomaly` | Taxa de detecções confirmadas abaixo de 30% da média de 7 dias, por 30 minutos | aviso |
| `WorkerHighMemory` | Contêiner acima de 1,5 GiB por 30 minutos (indício de vazamento) | aviso |
| `ClockDrift` | Diferença de relógio acima de 2 s | aviso |
| `FingerprintStuck` | Material com fingerprint preso por mais de 30 minutos | aviso |
| `WorkerStallLoop` | Dez ou mais reinícios por estagnação em 30 minutos numa emissora | crítico |
| `AuditRejectedSpike` | Mais de 8% das detecções rejeitadas pela auditoria em 6 horas | aviso |
| `DedupSuppressedSuspect` | A desambiguação suprimiu uma tocada provavelmente real | aviso |
| `LifecycleSchedulerStuck` | Agendador de ciclo de vida de campanhas sem rodar há mais de 5 minutos | crítico |

### Roteamento (Alertmanager)

O Alertmanager agrupa alertas (espera de 30 s, intervalo de grupo de 5 min, repetição a cada 4 h) e os envia a um canal de mensagens por webhook. O endereço do webhook é configuração de ambiente, fora do repositório.

---

## Grafana

Os dashboards são carregados por *provisioning* a partir de `infra/grafana/dashboards/`, numa pasta chamada "Radiocheck". A fonte de dados Prometheus também é provisionada. A senha do administrador vem de variável de ambiente (`GRAFANA_ADMIN_PASSWORD`).

### Radiocheck — Operações (`radiocheck-ops`)

| Painel | Tipo |
|---|---|
| Workers Ativos | stat |
| Detecções por hora | série temporal |
| Falhas de upload de evidência | stat |

### Radiocheck — Detecções (`radiocheck-deteccoes`)

| Painel | Tipo |
|---|---|
| Detecções por hora (total) | série temporal |
| Detecções por estação (top 10) | bargauge |
| Distribuição de duração de janela de match | heatmap |
| Versões: supressões e retratações (taxa por hora) | stat |
| Versões: supressões nas últimas 24h | stat |
| Verificação neural: taxa | gauge |
| Detecções por status | pizza |
| Latência de confirmação (p50, p95, p99) | série temporal |

### Radiocheck — Infra (`radiocheck-infra`)

| Painel | Tipo |
|---|---|
| CPU por contêiner | série temporal |
| Memória por contêiner | série temporal |
| Uso de disco por ponto de montagem | gauge |
| Throughput de rede | série temporal |
| PostgreSQL: taxa de commits e rollbacks | série temporal |
| NATS: throughput de mensagens | série temporal |
| Uso de armazenamento de evidência por camada | gauge |
| Backup: horas desde o último sucesso | stat |
| Atraso de ingestão de detecção por estação | série temporal |

---

## Jaeger e OpenTelemetry

- A API exporta **traces** por OTLP gRPC para o Jaeger. O Jaeger sobe no Compose com a interface em `:16686`.
- Os spans cobrem o caminho crítico de uma detecção, da janela de matching à entrega do webhook, e o contexto de trace viaja nos cabeçalhos do NATS, então um trace pode atravessar vários componentes.
- A amostragem padrão é de **5%** (`parentbased_traceidratio`). Os registros de detecção no PostgreSQL e as métricas do Prometheus continuam em 100%, só os traces são amostrados. Em investigação, eleva-se o valor temporariamente.
- Se `OTEL_EXPORTER_OTLP_ENDPOINT` estiver vazio, o tracing é desligado sem afetar a subida.
- O perfilamento de CPU e memória (`pprof`) é exposto em porta interna do contêiner, sem publicação externa.

---

## Monitoramento dentro do próprio portal

Além das ferramentas acima, o administrador tem telas que respondem "o que está acontecendo agora":

| Tela | O que mostra |
|---|---|
| `/operations` | Estado ao vivo de cada worker: bytes, reconexões, reinícios por estagnação, limiar vigente |
| `/admin/overview` | Saúde da plataforma inteira: banco, mensageria, armazenamento, verificador neural, observabilidade, pipeline de fingerprint |
| `/admin/station-failures` | Emissoras com falha no dia, campanhas com inserções perdidas e série diária de falhas |
| `/admin/monitoring` | Telemetria HTTP por rota, por IP e por usuário, com pontuação de risco, bloqueio de IP e usuário e *Web Vitals* |
| Sininho e resumo diário | Notificações de falha dos últimos 7 dias e modal de resumo na primeira entrada do dia |
| E-mails diários | Campanhas iniciando e terminando, e emissoras fora do ar há mais de 2 horas |

A telemetria HTTP por requisição é guardada no PostgreSQL com retenção de 30 dias.

---

## Limitações conhecidas

Para não superestimar o que está em funcionamento, estes pontos são parciais no Compose versionado no repositório (a produção pode ter exportadores adicionais):

- O `node-exporter` do Compose roda **apenas com o coletor de arquivos de texto**, o suficiente para as métricas de backup. As regras que dependem de métricas de sistema de arquivos, de relógio (`node_timex_*`) ou de contêineres (cAdvisor) precisam desses exportadores, que não fazem parte do Compose. Isso afeta `DiskSpaceCritical`, `DiskSpaceWarning`, `ClockDrift` e `WorkerHighMemory`, e os painéis de CPU, memória, disco e rede do dashboard de Infra.
- Os painéis de PostgreSQL e NATS do dashboard de Infra dependem de exportadores dedicados que também não estão no Compose.
- `LifecycleSchedulerStuck` depende de uma métrica (`radiocheck_lifecycle_scheduler_last_run_timestamp`) que a aplicação ainda não expõe, e o alerta `DBLatencyHigh` está comentado pelo mesmo motivo.
- Os alertas e os dashboards de aplicação (workers, detecções, evidência, backup, webhooks, auditoria) usam métricas que a API de fato expõe.
