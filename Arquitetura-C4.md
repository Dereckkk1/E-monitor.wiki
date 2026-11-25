# Arquitetura (modelo C4)

O modelo C4 descreve o sistema em níveis, do mais amplo ao mais detalhado:

1. **Contexto**: o sistema como uma caixa, com pessoas e sistemas ao redor.
2. **Contêineres**: as partes que rodam e se comunicam (processos, bancos, filas).
3. **Componentes**: a estrutura interna do contêiner mais importante, a API em Go.

Os diagramas são Mermaid. O suporte a C4 do Mermaid é recente e o layout é automático, então os elementos podem se reposicionar entre versões do GitHub. O texto de cada nível descreve todos os elementos, para a leitura não depender do desenho.

---

## Nível 1: Contexto

O E-monitor **observa passivamente** os streams públicos das emissoras. Ele não se conecta a sistemas das rádios e não usa captura por antena.

```mermaid
C4Context
  title Nível 1: Contexto do E-monitor

  Person(op, "Operador / Administrador", "Equipe interna de checking e mídia. Cadastra, monta campanhas e investiga falhas.")
  Person(cli, "Cliente / agência", "Anunciante que consulta veiculações, ouve provas e exporta relatórios.")
  System_Ext(integ, "Sistemas integradores", "Software de terceiros que lê a API com chave e recebe webhooks.")
  System_Ext(ia, "Assistentes de IA", "Clientes MCP que operam o sistema a pedido do administrador.")

  System(emon, "E-monitor", "Monitora streams de rádio 24/7, detecta comerciais por fingerprint, guarda evidência auditada e confronta com o plano contratado.")

  System_Ext(radio, "Emissoras AM/FM", "Streams públicos HTTP, Icecast, Shoutcast ou HLS.")
  System_Ext(smtp, "Servidor SMTP", "Envia e-mails de alerta, boas-vindas e pós-venda.")
  System_Ext(hub, "Central de Clientes", "Plataforma da empresa. Oferece entrada por SSO e a triagem de sugestões.")
  System_Ext(r2, "Armazenamento externo de backup", "Cópia remota do backup diário do banco.")

  Rel(radio, emon, "Áudio contínuo", "HTTP/Icecast/HLS")
  Rel(op, emon, "Opera e configura", "HTTPS")
  Rel(cli, emon, "Consulta e exporta", "HTTPS")
  Rel(integ, emon, "Lê veiculações", "REST + chave de API")
  Rel(emon, integ, "Notifica veiculações", "Webhook assinado (HMAC)")
  Rel(ia, emon, "Consulta e propõe ações", "MCP sobre HTTPS, OAuth 2.1")
  Rel(emon, smtp, "Envia e-mails", "SMTP")
  Rel(hub, emon, "Encaminha usuário já autenticado", "SSO")
  Rel(emon, r2, "Envia backup diário", "S3 API")
```

| Elemento | Papel |
|---|---|
| **Operador / Administrador** | Usa o portal completo: cadastros, campanhas, painéis de saúde, pós-venda, gravações e usuários. |
| **Cliente / agência** | Usa um subconjunto do portal, filtrado no servidor pelo cliente (ou carteira de clientes) vinculado. |
| **Sistemas integradores** | Consomem `GET /v1/detections` com chave de API e recebem webhooks. |
| **Assistentes de IA** | Falam com o endpoint `/mcp`. Ações críticas só se concretizam depois que o administrador aprova na tela `/pendentes`. |
| **E-monitor** | O sistema em si. |
| **Emissoras AM/FM** | Fonte do áudio. O sistema só lê streams que as próprias emissoras publicam. |
| **Servidor SMTP** | E-mails diários de alerta, convites e o envio do pós-venda. |
| **Central de Clientes** | Opcional. O login local continua funcionando mesmo sem ela. |
| **Armazenamento externo de backup** | Destino da cópia remota do `pg_dump` diário. |

---

## Nível 2: Contêineres

Tudo que roda no servidor sobe como contêiner Docker, orquestrado por Docker Compose. O frontend é publicado numa CDN à parte. O núcleo é um **monólito Go deliberado**: um único binário faz API, captura, matching, evidência e jobs, porque o gargalo é I/O e ffmpeg, e um processo só simplifica o deploy.

```mermaid
C4Container
  title Nível 2: Contêineres do E-monitor

  Person(op, "Operador / Administrador", "Equipe interna")
  Person(cli, "Cliente / agência", "Anunciante")
  System_Ext(integ, "Sistemas integradores", "API + webhooks")
  System_Ext(radio, "Emissoras AM/FM", "Streams públicos")
  System_Ext(smtp, "Servidor SMTP", "E-mails")
  System_Ext(r2, "Backup externo", "Cópia remota do banco")

  Container(spa, "Frontend SPA", "React 19, Vite 8, Cloudflare Pages", "Portal de operação e do cliente. Publicado a cada push no master.")
  Container(tunnel, "Cloudflare Tunnel", "cloudflared", "Expõe a API em HTTPS sem abrir portas na VM.")

  System_Boundary(vm, "Servidor de aplicação (VM no Google Cloud, Docker Compose)") {
    Container(api, "API e núcleo", "Go 1.26, chi", "REST, supervisor de workers, captura com ffmpeg, matching, evidência, auditoria e jobs.")
    Container(fp, "Serviço de fingerprint", "Python 3.11, numpy/scipy", "Gera as variantes de simulação de broadcast e os hashes de cada material.")
    Container(clap, "Verificador neural", "Python, CLAP", "Embeddings de áudio. Provisionado, fora do caminho crítico.")
    ContainerDb(pg, "PostgreSQL 16", "SQL", "Catálogo, detecções (partições mensais), usuários, regras, preços.")
    Container(nats, "NATS 2.10", "Mensageria", "Eventos internos: fingerprint, recarga do índice, detecções.")
    ContainerDb(s3, "MinIO", "API S3", "Evidências em áudio, anexos e arquivos de apoio.")
    Container(backup, "Serviço de backup", "pg_dump, aws-cli", "Backup diário com cópia remota e métrica de último sucesso.")
    Container(prom, "Prometheus", "Métricas", "Coleta métricas da API e do node-exporter e avalia alertas.")
    Container(graf, "Grafana", "Dashboards", "Painéis provisionados por arquivo.")
    Container(alert, "Alertmanager", "Alertas", "Roteia alertas disparados pelo Prometheus.")
    Container(jaeger, "Jaeger", "OpenTelemetry", "Traces distribuídos amostrados.")
  }

  Rel(cli, spa, "Usa", "HTTPS")
  Rel(op, spa, "Usa", "HTTPS")
  Rel(spa, tunnel, "Chama a API", "JSON/HTTPS + JWT")
  Rel(tunnel, api, "Encaminha", "HTTP local")
  Rel(integ, tunnel, "Lê veiculações", "REST + chave")
  Rel(api, integ, "Webhooks assinados", "HTTPS")
  Rel(radio, api, "Áudio 24/7 (ffmpeg)", "HTTP/Icecast/HLS")
  Rel(api, pg, "Lê e grava", "SQL")
  Rel(api, s3, "Guarda e serve evidências", "S3")
  Rel(api, nats, "Publica e assina eventos", "NATS")
  Rel(nats, fp, "fingerprint.generate", "NATS")
  Rel(fp, pg, "Grava hashes", "SQL")
  Rel(fp, nats, "index.reload", "NATS")
  Rel(api, clap, "Verificação em casos incertos", "HTTP")
  Rel(api, smtp, "Envia e-mails", "SMTP")
  Rel(backup, pg, "Dump diário", "pg_dump")
  Rel(backup, r2, "Cópia remota", "S3 API")
  Rel(prom, api, "Coleta /metrics", "HTTP")
  Rel(prom, alert, "Dispara alertas", "HTTP")
  Rel(graf, prom, "Consulta", "PromQL")
  Rel(api, jaeger, "Envia spans", "OTLP gRPC")
```

| Contêiner | Responsabilidade |
|---|---|
| **Frontend SPA** | Interface em React. Não guarda estado nem segredo. Fala só com a API. |
| **Cloudflare Tunnel** | Túnel de saída da VM até a borda da Cloudflare. A API não precisa de porta pública aberta. |
| **API e núcleo (Go)** | Tudo que é lógica do sistema. Detalhado no nível 3. |
| **Serviço de fingerprint (Python)** | Assina `fingerprint.generate`, decodifica o master, aplica 5 variantes de simulação de broadcast, calcula os hashes, grava no banco e avisa o índice por `index.reload`. |
| **Verificador neural** | Serviço de embeddings CLAP. Está implantado ao lado do núcleo, reservado para evoluir a verificação de casos ambíguos. |
| **PostgreSQL 16** | Fonte da verdade. Tabelas de detecção e de saúde de stream são particionadas por mês, e os hashes de fingerprint por hash. As migrações são aplicadas pelo `golang-migrate` (serviço `migrate` do Compose). |
| **NATS 2.10** | Barramento de eventos. Subjects: `fingerprint.generate`, `fingerprint.shared-scan`, `material.similarity-check`, `index.reload`, `detections.pending`, `detections.confirmed`, `detections.retracted`. |
| **MinIO** | Armazenamento compatível com S3 para evidências em áudio. O acesso do navegador passa pela API (proxy autenticado) ou por URL assinada de curta duração. |
| **Serviço de backup** | Roda o backup logo na subida e depois a cada 24 h, com retenção local de 7 dias e cópia remota. Publica a métrica de último sucesso. |
| **Prometheus, Grafana, Alertmanager, Jaeger** | Pilha de observabilidade. Ver [Monitoramento](Monitoramento). |

Outros serviços auxiliares no Compose: `migrate` (aplica as migrações e sai), `minio-init` (cria o bucket), `segments-cleanup` (apaga segmentos de áudio com mais de 60 minutos), `node-exporter` (lê métricas de backup escritas em arquivo), `radio-sim` (simulador de rádio, só no perfil de desenvolvimento) e `redis` (reservado para uso futuro).

---

## Nível 3: Componentes da API

O processo `api` é onde mora quase tudo. Os componentes abaixo são pacotes Go em `workers/internal/`.

```mermaid
C4Component
  title Nível 3: Componentes do contêiner API e núcleo (Go)

  Container(spa, "Frontend SPA", "React", "Portal")
  Container(nats, "NATS", "Mensageria", "Eventos")
  ContainerDb(pg, "PostgreSQL", "SQL", "Dados")
  ContainerDb(s3, "MinIO", "S3", "Evidências")
  System_Ext(radio, "Emissoras", "Streams")
  System_Ext(integ, "Integradores", "API e webhooks")

  Container_Boundary(api, "API e núcleo (Go)") {
    Component(router, "Router REST", "chi", "Cerca de 18 domínios de rotas. Middlewares: JWT, papéis, CORS, telemetria, bloqueio de IP, tracing.")
    Component(auth, "Autenticação e escopo", "auth/", "JWT HS256, bcrypt, chaves de API, limites de taxa e escopo por cliente.")
    Component(handlers, "Handlers de domínio", "api/handlers/", "Estações, clientes, campanhas, materiais, regras, preços, detecções, relatórios, insights.")
    Component(catalog, "Catálogo e categorização", "catalog/, categorizer/", "Repositórios, regras de distribuição, fechamento por cota, grade diária, reconciliador de projeções.")
    Component(supervisor, "Supervisor", "supervisor/", "Um worker por emissora ativa, ciclo de vida da campanha, desambiguação de cortes, watchdog.")
    Component(ingestor, "Workers de captura", "ingestor/", "ffmpeg com segmentos AAC em disco e PCM 16 kHz, anel de 35 s, janelas de 4 s a cada 2 s.")
    Component(match, "Motor de matching", "match/", "Histograma de deslocamentos, máquina de estados por emissora e comercial, cooldown.")
    Component(index, "Índice em memória", "index/", "Hashes dos materiais ativos. Recarga por NATS e reconciliação periódica.")
    Component(evidence, "Evidência e auditoria", "evidence/, audit/, segments/", "Recorta o clipe, audita contra o mestre, envia ao S3 e grava detecção e projeção.")
    Component(webhook, "Webhooks", "webhook/", "Outbox no banco, entrega com HMAC, reentrega e dead-letter.")
    Component(jobs, "Jobs de operação", "calibration/, campaignalerts/, fingerprintqueue/, assertiveness/", "Calibração por emissora, retenção, partições, e-mails de alerta, fila de fingerprint.")
    Component(extras, "Pós-venda, gravação e MCP", "postsale/, recording/, mcp/, acoes/", "Fechamento congelado, gravação programada, servidor MCP e ações compartilhadas.")
    Component(obs, "Observabilidade", "metrics/, observability/, reqmetrics/", "Métricas Prometheus, OpenTelemetry e telemetria por rota.")
  }

  Rel(spa, router, "Chama", "JSON/HTTPS")
  Rel(integ, router, "Chama", "REST + chave")
  Rel(router, auth, "Valida token e escopo")
  Rel(router, handlers, "Despacha")
  Rel(handlers, catalog, "Usa")
  Rel(handlers, extras, "Usa")
  Rel(catalog, pg, "Lê e grava", "SQL")
  Rel(radio, ingestor, "Áudio", "HTTP/HLS")
  Rel(supervisor, ingestor, "Sobe e derruba")
  Rel(ingestor, match, "Janelas de PCM")
  Rel(match, index, "Consulta hashes")
  Rel(index, pg, "Carga inicial", "SQL")
  Rel(match, nats, "detections.pending", "NATS")
  Rel(nats, supervisor, "Desambigua e confirma")
  Rel(supervisor, nats, "detections.confirmed", "NATS")
  Rel(nats, evidence, "Processa confirmadas")
  Rel(evidence, s3, "Envia clipe", "S3")
  Rel(evidence, catalog, "Grava e categoriza")
  Rel(nats, webhook, "Enfileira entrega")
  Rel(webhook, integ, "POST assinado", "HTTPS")
  Rel(jobs, catalog, "Mantém dados")
  Rel(router, obs, "Registra métricas")
```

| Componente | O que faz |
|---|---|
| **Router REST** | Define as rotas por papel. Rotas públicas (login, SSO, boas-vindas, pós-venda por token), rotas de leitura para admin, operador e cliente, e rotas de escrita restritas. |
| **Autenticação e escopo** | Valida o JWT (8 h), resolve o papel e o cliente. Para chave de API, assume o escopo do cliente dono. Limita tentativas de login por IP. |
| **Handlers de domínio** | Camada HTTP fina. A regra de negócio fica nos pacotes `catalog`, `acoes` e correlatos. |
| **Catálogo e categorização** | Duas implementações da regra de cota (Go e SQL de recategorização) são mantidas iguais por um teste de paridade. |
| **Supervisor** | Mantém um worker por emissora com campanha ativa. Reconcilia mudanças de URL e de materiais, reinicia workers estagnados e deduplica cortes antes de publicar. |
| **Workers de captura** | Um subprocesso ffmpeg por emissora, com duas saídas: segmentos AAC em disco (matéria-prima da evidência) e PCM mono 16 kHz para análise. |
| **Motor de matching** | A cada 2 s analisa uma janela de 4 s. Uma máquina de estados exige pontuação sustentada e cobertura temporal mínima antes de confirmar. |
| **Índice em memória** | Troca atômica quando recarregado. Marca hashes compartilhados entre materiais para que não contem como prova. |
| **Evidência e auditoria** | Extrai o clipe, re-fingerprinta e compara com o mestre. Só então persiste como confirmado. |
| **Webhooks** | Outbox em tabela, lida com `FOR UPDATE SKIP LOCKED`. |
| **Jobs de operação** | Rodam como goroutines no mesmo processo. |
| **Pós-venda, gravação e MCP** | Funcionalidades isoladas da detecção. A gravação, por exemplo, não usa supervisor nem índice. |
| **Observabilidade** | Expõe `/metrics` e exporta spans por OTLP. |

---

## Visão de implantação

```mermaid
flowchart LR
  U(["Usuário"]) -->|HTTPS| CF["Cloudflare<br/>Pages (frontend)"]
  U -->|HTTPS| CFT["Cloudflare Tunnel<br/>api.e-monitor.online"]
  CFT --> VM
  subgraph VM["VM Linux no Google Cloud"]
    direction TB
    DC["Docker Compose:<br/>api, fingerprint, clap-verifier,<br/>postgres, nats, minio, redis,<br/>prometheus, grafana, alertmanager,<br/>jaeger, backup, node-exporter"]
    DISK[("Discos persistentes<br/>banco, evidências, masters")]
    RUN["Runner do GitHub Actions<br/>(só trabalha durante o deploy)"]
    DC --- DISK
  end
  GH["GitHub Actions"] -.->|conexão de saída| RUN
```

Os dados que não podem ser perdidos (banco, evidências, arquivos-mestre) ficam em discos persistentes montados nos contêineres, separados do disco do sistema. Os detalhes de operação estão em [Deploy](Deploy).
