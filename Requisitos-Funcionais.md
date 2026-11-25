# Requisitos Funcionais

Esta página lista o que o E-monitor **faz**. A numeração RF-01 a RF-27 segue o RFC do projeto. Os itens RF-28 a RF-37 são funcionalidades entregues depois do RFC; estão marcadas como tal.

Convenções da coluna "Onde está":

- `backend:` pacote ou arquivo em `workers/internal/...`
- `tela:` rota do frontend (arquivo em `frontend/src/pages/`)
- Rotas da API são relativas a `/v1/internal`.

Papéis: **admin** (administrador), **operator** (operador), **viewer** (cliente/agência). Nas telas, a escrita é do admin; o operador existe no backend, mas a interface hoje libera a maior parte das telas de gestão apenas ao admin.

---

## Catálogo e campanhas

| ID | Requisito | Onde está |
|---|---|---|
| **RF-01** | O operador cadastra **emissoras** (nome, banda AM/FM, frequência, cidade/UF, URL do stream) e **testa a conexão** do stream antes de salvar. | tela: `/stations`, `/stations/:id/edit` · backend: `handlers/stations.go` (`POST /stations`, `POST /stations/{id}/connection-test`, `PATCH /stations/{id}/stream-url`) |
| **RF-02** | O operador cadastra **clientes** (razão social, CNPJ, contatos) e os **desativa/reativa** sem perder histórico. A exclusão é recusada enquanto houver vínculos. | tela: `/clients` · backend: `handlers/clients.go` (`/clients/{id}/deactivate`, `/activate`) |
| **RF-03** | O operador mantém uma **biblioteca de materiais de áudio por cliente**, com tipo (Spot 30 s, Spot 60 s, Testemunhal, Citação, Vinheta, Jingle etc.), título e roteiro. Os tipos são globais e editáveis. | tela: `/materials`, `/material-types` · backend: `handlers/materials.go`, `handlers/material_types.go` |
| **RF-04** | O sistema **gera o fingerprint** de cada material enviado e o disponibiliza para detecção **sem reiniciar serviços** (recarga a quente do índice). Falhas entram numa fila de reconciliação que tenta de novo. | `fingerprint/` (Python) · backend: `events/nats.go`, `index/loader.go`, `fingerprintqueue/` |
| **RF-05** | O sistema **avisa** quando um material novo é muito parecido com outro do mesmo cliente (possível duplicata), destacando os trechos sobrepostos. Envio de arquivo idêntico reaproveita o material existente. | backend: `similarity/`, `handlers/materials.go` (`/materials/{id}/similarity/acknowledge`) |
| **RF-06** | O operador cria e edita campanhas por um **assistente de 6 etapas**: dados básicos, emissoras-alvo, conexão (teste do stream), materiais, distribuição e preços. | tela: `/campaigns/new`, `/campaigns/:id/edit` (`CampaignWizardPage.jsx`) · backend: `handlers/campaigns.go` |
| **RF-07** | O operador define o **plano de veiculação** por tipo de material: inserções por dia, dias da semana, faixa horária e emissoras. Aceita **exceções por data** (override da célula) e restrição opcional a **materiais específicos**. | backend: `handlers/distribution_rules.go`, `handlers/distribution_overrides.go`, `catalog/distribution_rules.go` |
| **RF-08** | O operador configura a **precificação** por emissora (valor consolidado ou por inserção, por tipo), o **CPM fixo** opcional da campanha e o **público-alvo (PMM)** por cliente e emissora. | backend: `handlers/pricing.go`, `handlers/client_target_pmm.go`, `PUT /campaigns/{id}/fixed-cpm` |
| **RF-09** | O estado da campanha avança sozinho pelas datas (**programada, ativa, concluída**). O operador só cancela manualmente. Campanha cancelada sai dos seletores e dos indicadores operacionais, mas permanece no histórico marcada como cancelada. | backend: `catalog/` (ciclo de vida), `POST /campaigns/{id}/cancel` (admin) |

## Detecção e evidência (comportamento autônomo)

| ID | Requisito | Onde está |
|---|---|---|
| **RF-10** | O sistema **monitora 24/7** o stream de cada emissora com campanha ativa e **reconecta sozinho** após queda (recuo exponencial com jitter), com *watchdog* para stream conectado sem áudio. | backend: `supervisor/`, `ingestor/` |
| **RF-11** | O sistema **detecta** automaticamente a veiculação de qualquer material cadastrado. O horário oficial é o **instante em que o áudio foi captado**; o processamento posterior nunca altera esse horário. | backend: `match/`, `index/`, `ingestor/worker.go` |
| **RF-12** | Para cada veiculação confirmada, o sistema **grava a evidência**: 60 s antes + comercial + 60 s depois. | backend: `evidence/`, `segments/`, armazenamento em `storage/` |
| **RF-13** | Cada evidência é **auditada** antes de valer: o clipe gravado é re-analisado contra o áudio-mestre. Sem prova válida, a detecção não é apresentada como confirmada. | backend: `audit/`, `evidence/` |
| **RF-14** | O sistema **distingue cortes** do mesmo comercial (15/30/45/60 s) e reporta apenas o corte efetivamente veiculado. | backend: `supervisor/` (desambiguação), `match/` |
| **RF-15** | O sistema **classifica** cada veiculação contra o plano: dentro da faixa (`in_slot`), fora da faixa (`out_slot`), fora da data (`out_date`) ou bônus (`bonus`). O fechamento é por **cota da célula-dia**. | backend: `categorizer/`, `catalog/detections.go` |
| **RF-16** | O administrador registra **veiculações manuais** retroativas, uma a uma ou **em lote**, anexando comprovante em PDF e áudio. | backend: `handlers/detections_manual_batch.go` (`POST /detections/manual`, `/detections/manual/batch`) |

## Consulta, relatórios e integração

| ID | Requisito | Onde está |
|---|---|---|
| **RF-17** | O sistema exibe a **grade emissora × material × dia** da competência, confrontando esperado e executado, com saldos de faltas e bônus e detalhe por dia. | tela: `/detections` · backend: `catalog/daily_summary.go`, `GET /campaigns/{id}/daily-summary` |
| **RF-18** | O usuário **ouve e baixa a evidência** de qualquer veiculação, com os indicadores técnicos da detecção (confiança, cobertura). O administrador pode **desconsiderar** uma veiculação (reversível). | tela: `/detections/:id` · backend: `GET /detections/{id}/evidence`, `/evidence/url`, `POST /detections/{id}/ignore` |
| **RF-19** | O sistema oferece **dashboards de indicadores** (impactos, CPM, investimento, participação por emissora, resumo diário) com exportação em PNG e PDF. | tela: `/insights`, `/dashboard` · backend: `handlers/insights.go` |
| **RF-20** | O sistema exibe um **mapa do Brasil ao vivo** com as emissoras monitoradas, raio de cobertura e feed de veiculações em tempo real. | tela: `/live-map` · backend: `handlers/live_map.go` |
| **RF-21** | O sistema gera **relatórios por campanha** em CSV (consolidado e detalhado por data/hora) e PDF, além do **Relatório Data e Hora** com seleção de várias campanhas de um cliente. | tela: `/reports/airtime` · backend: `handlers/reports.go`, `reportcsv/` |
| **RF-22** | Usuários **cliente** só enxergam os dados do próprio cliente (campanhas, veiculações, evidências, relatórios). O escopo é aplicado no servidor. | backend: `auth/scope.go`, `auth/jwt.go` |
| **RF-23** | O sistema expõe **API REST por chave de API** (uma por cliente) e envia **webhooks assinados (HMAC)** a cada veiculação confirmada ou retratada, com reentrega automática e fila de falhas (dead-letter). | backend: `auth/apikey.go`, `webhook/`, `handlers/webhooks.go`, `handlers/apikeys.go` · rotas externas: `/v1/detections` |

## Operação e administração

| ID | Requisito | Onde está |
|---|---|---|
| **RF-24** | Painéis de operação: saúde dos streams (uptime, eventos), estado dos workers de captura, visão geral da infraestrutura, **falhas do dia por emissora e por campanha**, série diária de falhas e **Visão Gerencial** (KPIs entre campanhas, mapa e feed). | tela: `/operations`, `/admin/overview`, `/admin/station-failures`, `/management` · backend: `handlers/system_health.go`, `handlers/admin_*failures*.go`, `handlers/management_overview.go` |
| **RF-25** | Notificações de falha: central no painel (sininho), **resumo diário** na primeira entrada do dia e **e-mails diários** configuráveis (campanhas iniciando/terminando, emissoras fora do ar). | backend: `handlers/admin_notifications.go`, `handlers/admin_daily_failures_digest.go`, `campaignalerts/`, `mailer/` |
| **RF-26** | O administrador **gerencia usuários** (perfis admin, operador e cliente), redefine senhas e **bloqueia usuários ou IPs** abusivos. Há telemetria por rota, IP e usuário. | tela: `/admin/users`, `/admin/monitoring` · backend: `handlers/users.go`, `handlers/admin_monitoring.go`, `reqmetrics/` |
| **RF-27** | **Central de sugestões** em que usuários registram demandas e acompanham o andamento (conversa, anexos, estados). Parcial: a criação e a conversa ficam no E-monitor, e a triagem passou para a Central de Clientes da empresa. | tela: `/admin/suggestions` · backend: `handlers/suggestions_hub*.go` |

## Entregues depois do RFC

Estas funcionalidades existem no código e na documentação do repositório, mas não constavam na primeira versão do RFC.

| ID | Requisito | Onde está |
|---|---|---|
| **RF-28** | **Pós-venda**: o admin monta um relatório de fechamento em 3 passos (valor entregue, impactos, CPM, bonificação, mapa, *checking* por emissora, pacote de relatórios em `.zip`) e envia por e-mail. Cada pessoa abre por um **link pessoal** sem login. O documento é **congelado** no envio. | tela: `/admin/pos-venda`, `/pos-venda/:token` (pública) · backend: `postsale/`, `handlers/post_sale*.go` |
| **RF-29** | **Gravação programada**: o admin agenda a gravação de um trecho do stream (emissora, dia, início e fim). O áudio é guardado por 15 dias e o status distingue gravação completa de parcial, listando os buracos. | tela: `/admin/gravacoes` · backend: `recording/`, `handlers/recordings.go` |
| **RF-30** | **Editor de trechos**: marca trechos sobre a forma de onda da gravação e exporta em MP3 (um trecho ou todos em `.zip`). O corte é feito no servidor. | tela: `/admin/gravacoes/:id/editar` · backend: `recording/editor.go` |
| **RF-31** | **Multi-atribuição** (atrás de flag, desligada por padrão): uma tocada física conta para todas as campanhas que veiculam o mesmo áudio na mesma emissora. | backend: tabela `detection_campaigns`, `evidence/` |
| **RF-32** | **Usuário de agência com vários clientes**: um usuário `viewer` pode ter uma carteira de clientes. O escopo é uma lista no token, e o `/insights` exige escolher um cliente por vez. | backend: `users/`, `auth/scope.go` |
| **RF-33** | **Boas-vindas ao novo usuário**: ao criar usuário, o admin pode enviar e-mail e link público com credenciais iniciais (senha cifrada), vídeo e tutorial. Revogável. | tela: `/boasvindas/:token` (pública) · backend: `welcome/`, `handlers/welcome.go` |
| **RF-34** | **Entrada pela Central de Clientes** (SSO opcional): quem tem conta na central da empresa entra no E-monitor sem digitar senha de novo. O login local continua existindo. | tela: `/sso` · backend: `handlers/hubsso.go`, `hub/` |
| **RF-35** | **Acesso por assistentes de IA (MCP)**: servidor MCP no endpoint `/mcp` com OAuth 2.1, para o administrador consultar e operar o sistema por linguagem natural. Ações críticas viram pedido pendente aprovado na tela `/pendentes`. Parcial: o próprio documento da funcionalidade a marca como parcialmente implementada. | tela: `/autorizar-ia`, `/pendentes` · backend: `mcp/`, `acoes/` |
| **RF-36** | **Assertividade da plataforma**: card da Visão Gerencial com a taxa de acerto do último mês fechado, sempre exibida junto do volume que a sustenta. | backend: `assertiveness/`, `handlers/assertiveness.go` |
| **RF-37** | **Classe da emissora e raio de cobertura**: cruza o cadastro com os planos públicos da agência reguladora para estimar classe, raio e cidades dentro do alcance. | backend: `anatel/`, `geo/` |

---

## Regras de negócio principais

| ID | Regra |
|---|---|
| RN-01 | Todo material pertence a um único cliente. Uma campanha só vincula materiais do próprio cliente. |
| RN-02 | Uma detecção só conta nos números oficiais se tiver evidência aprovada na auditoria, não tiver sido retratada pela desambiguação e não tiver sido desconsiderada por um administrador. **O mesmo filtro vale em todas as telas e relatórios.** |
| RN-03 | A mesma tocada física nunca é contada duas vezes. Se dois cortes do mesmo cliente casam no mesmo instante, prevalece o mais longo. |
| RN-04 | Depois de confirmar, o mesmo comercial na mesma emissora entra em silêncio (*cooldown*) de duração do comercial mais 5 s. |
| RN-05 | A classificação segue as regras de distribuição, com tolerância de ±15 minutos na faixa horária. Uma exceção da célula (campanha × tipo × emissora × data) prevalece sobre a regra. |
| RN-06 | **Fechamento por cota**: as N primeiras tocadas dentro da faixa no dia são `in_slot`. As seguintes são `bonus`. Tocada fora da faixa é `out_slot` enquanto a meta do dia não fechou dentro da faixa, e `bonus` depois. O déficit é `max(0, N − in_slot)`: `out_slot` não abate o contrato. |
| RN-07 | Campanha cancelada sai de seletores, telas ao vivo e indicadores operacionais, mas permanece no histórico, marcada, com o saldo congelado na data do cancelamento. |
| RN-08 | Usuário `viewer` é sempre vinculado a pelo menos um cliente. Administradores e operadores nunca são. |
| RN-09 | Desativar um cliente bloqueia o login de seus usuários e suspende seus webhooks, preservando o histórico. |
| RN-10 | O limiar de detecção é calibrado por emissora, a partir do ruído medido no próprio stream (com piso global), e recalibrado periodicamente. |
| RN-11 | Precificação consolidada exige valor de contrato por emissora. Precificação por inserção exige valor unitário por tipo de material. |
| RN-12 | Público-alvo (PMM) sem cadastro para uma emissora **não** é zero: a emissora fica fora do total de impactos-alvo. Zero é um valor válido e conta como cadastro. |
| RN-13 | **Impactos** são sempre `PMM × (in_slot + bonus)`, igual em todas as telas e relatórios. |

---

## Requisitos não funcionais

| ID | Requisito | Como é atendido |
|---|---|---|
| RNF-01 | O horário da veiculação é o do instante da captura. Confirmação em menos de 30 s (p95) após o fim do comercial; evidência em até 3 min. | Janela de 4 s avaliada a cada 2 s; anel de PCM em memória; evidência extraída de segmentos em disco |
| RNF-02 | Suportar 200 emissoras simultâneas em um servidor. | Um worker por emissora; medição em piloto interno com 173 emissoras ativas numa VM de 8 vCPU |
| RNF-03 | Material novo pronto para detecção em minutos, sem reinício. | Fingerprint automático no envio, recarga do índice por evento NATS e reconciliação periódica |
| RNF-04 | Falso positivo abaixo de 1% e falso negativo abaixo de 5%. | Hashes compartilhados excluídos da pontuação, máquina de estados com cobertura mínima, auditoria da evidência, limiar por emissora |
| RNF-05 | Captura resiliente. | Reconexão com recuo, circuit breaker, *watchdog* de estagnação, eventos de saúde |
| RNF-06 | Nenhuma veiculação sem prova. | Auditoria pré-persistência (ver [Fluxos de Negócio](Fluxos-de-Negocio)) |
| RNF-07 | Backup diário e migrações ensaiadas contra cópia dos dados reais. | Serviço `backup` no Compose; teste de migração em sombra no deploy (ver [Deploy](Deploy)) |
| RNF-08 | Autenticação e autorização. | JWT HS256 com expiração de 8 h; papéis por grupo de rotas; senhas com bcrypt; chaves de API guardadas como hash SHA-256 |
| RNF-09 | Mitigações OWASP Top 10. | Limite de taxa de login por IP e por chave de API; bloqueio administrativo de IP e usuário; SQL parametrizado (driver `pgx`); TLS externo |
| RNF-10 | Observabilidade. | Prometheus, Grafana, Alertmanager, Jaeger e telemetria por rota (ver [Monitoramento](Monitoramento)) |
| RNF-11 | Retenção: evidências quentes por 30 dias e histórico de detecções por pelo menos 12 meses. | Tabelas particionadas por mês com manutenção automática; job de tiering de evidências |
| RNF-13 | Interface em português do Brasil, autoexplicativa para o cliente. | Portal responsivo com perfil cliente reduzido |

A numeração dos RNFs acompanha o RFC. O RNF-12 (meta de custo de infraestrutura) é um dado comercial e não é detalhado nesta Wiki.
