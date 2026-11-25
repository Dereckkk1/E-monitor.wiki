# Arquitetura (modelo C4)

O modelo C4 descreve o sistema em níveis, do mais amplo ao mais detalhado:

1. **Contexto**: o sistema como uma caixa, com pessoas e sistemas ao redor.
2. **Contêineres**: as partes que rodam e se comunicam (processos, bancos, filas).
3. **Componentes**: a estrutura interna do contêiner mais importante, a API em Go.

Os diagramas são `flowchart` do Mermaid com as convenções visuais do C4. A sintaxe C4 própria do Mermaid ainda é experimental e, no GitHub, sobrepõe textos. Por isso a notação vem das cores e dos rótulos:

| Cor | Elemento |
|---|---|
| Azul-escuro | Pessoa |
| Azul | O sistema (nível 1) ou um contêiner (níveis 2 e 3) |
| Azul-claro | Componente dentro de um contêiner |
| Cinza | Sistema externo |
| Caixa tracejada | Fronteira (Cloudflare, VM, processo da API) |

O tipo aparece entre colchetes em cada caixa, por exemplo `[Pessoa]` ou `[Go 1.26]`. O texto de cada nível descreve todos os elementos, para a leitura não depender do desenho.

---

## Nível 1: Contexto

O E-monitor **observa passivamente** os streams públicos das emissoras. Ele não se conecta a sistemas das rádios e não usa captura por antena.

```mermaid
flowchart LR
  op["<b>Operador / Administrador</b><br/>[Pessoa]<br/>Equipe interna"]
  cli["<b>Cliente / agência</b><br/>[Pessoa]<br/>Anunciante"]
  integ["<b>Sistemas integradores</b><br/>[Sistema externo]<br/>Leem a API"]
  ia["<b>Assistentes de IA</b><br/>[Sistema externo]<br/>Clientes MCP"]
  hub["<b>Central de Clientes</b><br/>[Sistema externo]<br/>Login único"]

  emon["<b>E-monitor</b><br/>[Sistema]<br/>Detecta comerciais nos<br/>streams e guarda a prova"]

  radio["<b>Emissoras AM/FM</b><br/>[Sistema externo]<br/>Streams públicos"]
  smtp["<b>Servidor SMTP</b><br/>[Sistema externo]<br/>Alertas e convites"]
  r2["<b>Backup externo</b><br/>[Sistema externo]<br/>Cópia do banco"]

  op -->|opera| emon
  cli -->|consulta| emon
  integ <-->|REST e webhooks| emon
  ia -->|MCP| emon
  hub -->|SSO| emon
  emon -->|lê o áudio 24/7| radio
  emon -->|e-mails| smtp
  emon -->|backup diário| r2

  classDef pessoa fill:#08427b,stroke:#052e56,color:#ffffff
  classDef sistema fill:#1168bd,stroke:#0b4884,color:#ffffff
  classDef externo fill:#6b6b6b,stroke:#4d4d4d,color:#ffffff
  classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
  classDef componente fill:#85bbf0,stroke:#5d82a8,color:#000000
  class op,cli pessoa
  class emon sistema
  class integ,ia,hub,radio,smtp,r2 externo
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
flowchart TB
  op["<b>Operador</b><br/>[Pessoa]"]
  cli["<b>Cliente / agência</b><br/>[Pessoa]"]
  integ["<b>Integradores</b><br/>[Sistema externo]"]

  subgraph cf["Cloudflare"]
    spa["<b>Frontend SPA</b><br/>[React 19, Vite 8]"]
    tun["<b>Tunnel</b><br/>[cloudflared]"]
  end

  radio["<b>Emissoras</b><br/>[Sistema externo]"]

  subgraph vm["VM Linux · Docker Compose"]
    api["<b>API e núcleo</b><br/>[Go 1.26]<br/>REST, captura, matching,<br/>evidência e jobs"]
    nats["<b>NATS</b><br/>[eventos]"]
    fp["<b>Fingerprint</b><br/>[Python]"]
    pg[("<b>PostgreSQL 16</b>")]
    s3[("<b>MinIO</b><br/>[S3]")]
    bkp["<b>Backup</b><br/>[pg_dump]"]
    obs["<b>Observabilidade</b><br/>[Prometheus, Grafana,<br/>Alertmanager, Jaeger]"]
  end

  smtp["<b>SMTP</b><br/>[Sistema externo]"]
  r2["<b>Backup externo</b><br/>[Sistema externo]"]

  op --> spa
  cli --> spa
  spa -->|JSON + JWT| tun
  integ -->|REST + chave| tun
  tun --> api
  radio -->|áudio| api
  api --> nats
  api --> pg
  api --> s3
  api --> smtp
  nats --> fp
  fp --> pg
  api -.->|métricas e traces| obs
  bkp --> pg
  bkp --> r2

  classDef pessoa fill:#08427b,stroke:#052e56,color:#ffffff
  classDef sistema fill:#1168bd,stroke:#0b4884,color:#ffffff
  classDef externo fill:#6b6b6b,stroke:#4d4d4d,color:#ffffff
  classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
  classDef componente fill:#85bbf0,stroke:#5d82a8,color:#000000
  class op,cli pessoa
  class integ,radio,smtp,r2 externo
  class spa,tun,api,nats,fp,pg,s3,bkp,obs container
  style cf fill:none,stroke:#888,stroke-dasharray:6 4
  style vm fill:none,stroke:#888,stroke-dasharray:6 4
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

**Caminho HTTP** (portal, integradores e assistentes de IA). A caixa tracejada é o processo `api`:

```mermaid
flowchart TB
  spa["<b>Frontend SPA</b><br/>[Contêiner]"]
  integ["<b>Integradores</b><br/>[Sistema externo]"]
  ia["<b>Assistentes de IA</b><br/>[Sistema externo]"]

  subgraph api[" "]
    router["<b>Router REST</b><br/>[chi + middlewares]"]
    auth["<b>Autenticação e escopo</b><br/>[JWT, chave de API]"]
    handlers["<b>Handlers de domínio</b><br/>[api/handlers]"]
    mcp["<b>Servidor MCP</b><br/>[mcp]"]
    acoes["<b>Ações compartilhadas</b><br/>[acoes]"]
    catalog["<b>Catálogo e categorização</b><br/>[catalog, categorizer]"]
    extras["<b>Pós-venda e gravação</b><br/>[postsale, recording]"]
  end

  pg[("<b>PostgreSQL</b>")]
  s3[("<b>MinIO</b>")]

  spa --> router
  integ --> router
  ia --> router
  router -->|valida| auth
  router --> handlers
  router --> mcp
  handlers --> acoes
  mcp --> acoes
  handlers --> catalog
  acoes --> catalog
  handlers --> extras
  catalog --> pg
  extras --> s3

  classDef pessoa fill:#08427b,stroke:#052e56,color:#ffffff
  classDef sistema fill:#1168bd,stroke:#0b4884,color:#ffffff
  classDef externo fill:#6b6b6b,stroke:#4d4d4d,color:#ffffff
  classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
  classDef componente fill:#85bbf0,stroke:#5d82a8,color:#000000
  class spa,pg,s3 container
  class integ,ia externo
  class router,auth,handlers,mcp,acoes,catalog,extras componente
  style api fill:none,stroke:#888,stroke-dasharray:6 4
```

**Caminho da detecção** (do áudio à veiculação confirmada). As setas marcadas com NATS passam pelo barramento de eventos:

```mermaid
flowchart TB
  radio["<b>Emissoras</b><br/>[Sistema externo]"]

  subgraph api[" "]
    ing["<b>Workers de captura</b><br/>[ingestor + ffmpeg]"]
    match["<b>Motor de matching</b><br/>[match]"]
    idx["<b>Índice em memória</b><br/>[index]"]
    sup["<b>Supervisor</b><br/>[supervisor]"]
    ev["<b>Evidência e auditoria</b><br/>[evidence, audit]"]
    wh["<b>Webhooks</b><br/>[webhook]"]
    cat["<b>Catálogo e categorização</b><br/>[catalog]"]
  end

  s3[("<b>MinIO</b>")]
  pg[("<b>PostgreSQL</b>")]
  integ["<b>Integradores</b><br/>[Sistema externo]"]

  radio -->|áudio| ing
  ing -->|janelas de 4 s| match
  match <-->|hashes| idx
  match -->|pendente · NATS| sup
  sup -.->|1 worker por emissora| ing
  sup -->|confirmada · NATS| ev
  sup -->|confirmada · NATS| wh
  ev -->|clipe| s3
  ev --> cat
  cat --> pg
  wh -->|POST assinado| integ

  classDef pessoa fill:#08427b,stroke:#052e56,color:#ffffff
  classDef sistema fill:#1168bd,stroke:#0b4884,color:#ffffff
  classDef externo fill:#6b6b6b,stroke:#4d4d4d,color:#ffffff
  classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
  classDef componente fill:#85bbf0,stroke:#5d82a8,color:#000000
  class radio,integ externo
  class pg,s3 container
  class sup,ing,match,idx,ev,cat,wh componente
  style api fill:none,stroke:#888,stroke-dasharray:6 4

  classDef pessoa fill:#08427b,stroke:#052e56,color:#ffffff
  classDef sistema fill:#1168bd,stroke:#0b4884,color:#ffffff
  classDef externo fill:#6b6b6b,stroke:#4d4d4d,color:#ffffff
  classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
  classDef componente fill:#85bbf0,stroke:#5d82a8,color:#000000
  class radio,integ externo
  class nats,pg,s3 container
  class sup,ing,match,idx,ev,cat,wh componente
  style api fill:none,stroke:#888,stroke-dasharray:6 4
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

A caixa tracejada é a VM Linux no Google Cloud.

```mermaid
flowchart TB
  u(["Usuário"])
  gh["<b>GitHub Actions</b>"]
  tunnel["<b>Cloudflare Tunnel</b><br/>API em HTTPS"]
  pages["<b>Cloudflare Pages</b><br/>frontend"]

  subgraph vm[" "]
    run["<b>Runner do GitHub</b><br/>só no deploy"]
    dc["<b>Docker Compose</b><br/>api · fingerprint · postgres<br/>nats · minio · backup<br/>observabilidade"]
    disk[("<b>Discos persistentes</b><br/>banco · evidências · masters")]
  end

  u --> pages
  u --> tunnel
  tunnel --> dc
  gh -.->|jobs · o runner busca| run
  run -->|deploy.sh| dc
  dc --- disk
  classDef pessoa fill:#08427b,stroke:#052e56,color:#ffffff
  classDef externo fill:#6b6b6b,stroke:#4d4d4d,color:#ffffff
  classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
  class u pessoa
  class pages,tunnel,gh externo
  class dc,disk,run container
  style vm fill:none,stroke:#888,stroke-dasharray:6 4
```

Os dados que não podem ser perdidos (banco, evidências, arquivos-mestre) ficam em discos persistentes montados nos contêineres, separados do disco do sistema. Os detalhes de operação estão em [Deploy](Deploy).
