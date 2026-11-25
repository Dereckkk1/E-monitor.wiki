# Deploy

Esta página explica como o E-monitor sobe: no computador de quem desenvolve, em produção e como cada entrega é protegida.

A entrega é **assimétrica de propósito**, porque o risco dos dois lados é diferente:

| Parte | Como publica | Por quê |
|---|---|---|
| **Frontend** | Automático, a cada push na branch principal (Cloudflare Pages) | Não guarda estado nem segredo. A pior regressão é visual e se desfaz com um clique. |
| **Backend** | Pipeline de CD com **aprovação manual** que roda o script `scripts/deploy.sh` na VM | Toca banco, evidências e credenciais. Publicar continua sendo uma decisão humana, mas só sai um commit já aprovado pelo CI. |

---

## 1. Rodar localmente

### Pré-requisitos

| Ferramenta | Versão | Para quê |
|---|---|---|
| Docker (com `docker compose`) | 24 ou mais | PostgreSQL, NATS, MinIO, API, fingerprint |
| Node.js | 20 ou mais (o CI usa 22) | Frontend (Vite) |
| Git | qualquer | Clonar o repositório |

Go e Python só são necessários para compilar ou testar fora de contêiner.

### Antes de subir: o segredo do JWT

A API se recusa a subir sem `JWT_SECRET` (mínimo de 32 caracteres), e o `.env.example` não traz essa variável. Depois de criar o `.env`, acrescente uma linha com um valor gerado na hora:

```bash
echo "JWT_SECRET=$(openssl rand -hex 32)" >> infra/docker/.env
```

### Caminho rápido

Na raiz do repositório:

```bash
# Linux, macOS ou Git Bash
./scripts/start.sh

# Windows (PowerShell)
.\scripts\start.ps1
```

O script cria `infra/docker/.env` a partir de `.env.example` (se não existir), sobe o Compose, espera a API ficar saudável, instala as dependências do frontend e inicia o Vite em primeiro plano. `Ctrl+C` para só o frontend. Os contêineres continuam de pé.

### Caminho manual

```bash
# 1. Configuração
cp infra/docker/.env.example infra/docker/.env

# 2. Backend
docker compose -f infra/docker/docker-compose.yml --env-file infra/docker/.env up -d --build

# 3. Saúde
curl http://localhost:8080/v1/internal/health

# 4. Frontend
cd frontend && npm install && npm run dev
```

### Endereços locais (padrões do `.env.example`)

| Serviço | Endereço |
|---|---|
| Frontend (Vite, com proxy de `/v1` para a API) | http://localhost:3000 |
| API Go | http://localhost:8080 |
| PostgreSQL | localhost:5432 |
| NATS (monitor) | localhost:4222 (http://localhost:8222) |
| MinIO (S3) e console | http://localhost:9000 e http://localhost:9001 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3001 |
| Alertmanager | http://localhost:9093 |
| Jaeger (interface) | http://localhost:16686 |

### Primeiro acesso

O login exige um usuário. A API cria o administrador inicial na subida se as duas variáveis abaixo estiverem definidas e o administrador ainda não existir (operação idempotente):

- `RADIOCHECK_BOOTSTRAP_ADMIN_EMAIL`
- `RADIOCHECK_BOOTSTRAP_ADMIN_PASSWORD` (mínimo de 12 caracteres)

### Variáveis de ambiente essenciais

Os valores ficam fora do repositório. O arquivo `infra/docker/.env.example` traz padrões para desenvolvimento, exceto o `JWT_SECRET` e as variáveis de administrador inicial, que você define.

| Variável | Para quê |
|---|---|
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Banco de dados |
| `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD`, `S3_BUCKET` | Armazenamento de evidências |
| `S3_PUBLIC_ENDPOINT` | Endereço do S3 que o **navegador** consegue alcançar (usado em URLs assinadas) |
| `JWT_SECRET` | Assinatura dos tokens. **Obrigatória, com pelo menos 32 caracteres.** |
| `API_PORT`, `POSTGRES_PORT`, `NATS_PORT` e afins | Portas expostas no host |
| `SMTP_*` e `MAIL_FROM` | E-mails. Sem credencial, o envio fica desligado (`noop`). |
| `OTEL_*` | Tracing. Vazio desliga o tracing sem quebrar a subida. |
| `DB_MAX_CONNS`, `API_GOMEMLIMIT`, `PG_*` | Ajuste de desempenho (padrões neutros em desenvolvimento) |

Atenção: o bloco `environment:` do serviço `api` no Compose é **explícito**. Variável nova lida pelo binário precisa de uma linha lá, senão chega vazia.

### Testando sem rádio real: o simulador

O perfil `sim` do Compose sobe o `radio-sim`, um servidor Icecast que toca os áudios-mestre em loop. Ele permite rodar o ciclo completo (captura, matching, evidência) em desenvolvimento. Use `docker compose --profile sim up -d radio-sim`.

### Limpar tudo

```bash
docker compose -f infra/docker/docker-compose.yml --env-file infra/docker/.env down -v
```

O `-v` apaga os volumes (banco e MinIO locais). **Nunca** rode isso em produção.

---

## 2. Frontend: Cloudflare Pages

O frontend é publicado pelo Cloudflare Pages ligado ao repositório. **Todo push na branch principal gera um build e uma publicação.**

| Configuração | Valor |
|---|---|
| Diretório raiz | `frontend` |
| Comando de build | `npm run build` |
| Saída | `dist` |
| Variável de build | `VITE_API_URL=https://api.e-monitor.online` |

O build roda `npm ci` em Linux. Por isso o `package-lock.json` precisa estar **completo e sincronizado** com o `package.json`, incluindo as dependências opcionais específicas de Linux. Um `npm install` no Windows pode podar essas entradas do lockfile e quebrar o build remoto. A rotina do projeto é validar com `npm ci --dry-run` antes do push e conferir que o lockfile não encolheu.

Para refazer uma publicação sem mudar código, use *Retry deployment* no painel do Pages. Para voltar a uma versão anterior, promova um deploy antigo.

---

## 3. Backend: produção

### Topologia

```
Navegador -> Cloudflare Pages (frontend)
Navegador -> api.e-monitor.online -> Cloudflare Tunnel -> API (porta local da VM)
```

- A VM é um servidor Linux no Google Cloud que roda todo o Docker Compose (API, fingerprint, PostgreSQL, NATS, MinIO, observabilidade e backup).
- A API **não tem porta pública aberta**. O `cloudflared` mantém um túnel de saída até a Cloudflare, e a Cloudflare termina o TLS.
- O acesso administrativo à VM é restrito por rede. O pipeline de CD funciona **sem abrir nenhuma porta nova** (ver abaixo).
- Os dados que não podem ser perdidos ficam em **discos persistentes montados nos contêineres**: banco, evidências, arquivos-mestre e segmentos de áudio. Eles sobrevivem a recriação de contêiner e a `docker compose down -v`.
- Em produção, o Compose base é combinado com um arquivo de sobreposição local da VM (não versionado), com os caminhos dos discos. O `.env` da VM define as variáveis de produção, entre elas `RADIOCHECK_ENV=production`, `JWT_SECRET`, as credenciais do banco, do S3 e do backup remoto, e o SMTP.

### Como o backend é publicado

```mermaid
flowchart TB
  A(["Push no master"])
  B["<b>backend-ci</b><br/>build, vet,<br/>testes, Sonar"]
  C["<b>Aprovador</b><br/>Run workflow:<br/>deploy-backend"]
  D["<b>Portão</b><br/>master e CI<br/>verde no SHA"]
  E["<b>Runner na VM</b><br/>deploy.sh com<br/>DEPLOY_SHA"]
  F{"Salvaguardas<br/>passaram?"}
  G(["API no ar"])
  H(["Deploy abortado"])
  A --> B
  B -->|verde| C
  C --> D
  D --> E
  E --> F
  F -->|sim| G
  F -->|não| H
```

1. Um commit chega ao `master`. O workflow `backend-ci` roda sozinho (ver [CI/CD](CI-CD)).
2. Alguém com permissão de escrita no repositório abre **Actions, deploy-backend, Run workflow** e escreve o motivo.
3. O **portão** confere que o pedido é do `master` e que o `backend-ci` está **verde exatamente naquele commit**.
4. Um *runner* instalado na VM (só conexão de saída para o GitHub) confere que o commit está no `origin/master` e executa `scripts/deploy.sh`, passando `DEPLOY_SHA`. O script publica **exatamente esse commit**, com `merge --ff-only`, mesmo que alguém dê push no master entre o clique e o `git pull`.
5. O `deploy.sh` roda as salvaguardas abaixo. Qualquer falha **aborta** a entrega.

O deploy manual, com o script executado direto na VM por SSH, continua válido como contingência quando o runner está fora.

### As salvaguardas do `deploy.sh`

| # | Etapa | O que garante |
|---|---|---|
| 1 | **Pré-checagens** | Docker de pé, `.env` presente, arquivo de sobreposição presente, branch `master` (qualquer outra exige confirmação explícita) |
| 2 | **Snapshot de contagens** | Conta linhas das tabelas críticas (usuários, clientes, campanhas, detecções, emissoras, materiais) antes de mexer em qualquer coisa |
| 3 | **Guarda de gravação** | Aborta se houver gravação programada em curso ou começando em menos de 10 minutos, pois recriar a API cortaria o áudio |
| 4 | **Backup verificado** | Roda o backup no serviço `backup` e exige confirmação de sucesso. **Sem backup confirmado, sem deploy.** |
| 5 | **Atualização do código** | `merge --ff-only` no commit aprovado (ou `git pull --ff-only` na entrega manual) |
| 6 | **Teste de migrações em sombra** | Sobe um PostgreSQL descartável, restaura uma cópia dos dados reais e aplica as migrações pendentes. Se falhar, o banco real **nem é tocado**. |
| 7 | **Build das imagens** | `docker compose build --pull`, seguido da limpeza do cache de build |
| 8 | **Guarda de gravação (de novo)** | O build leva minutos, e uma gravação pode ter começado nesse intervalo |
| 9 | **Subida** | `docker compose up -d`, sem `--force-recreate`: só recria serviços cuja configuração mudou |
| 10 | **Migrações** | Espera o serviço `migrate` terminar com sucesso |
| 11 | **Tripwire** | Conta as tabelas críticas de novo. Tabela zerada ou encolhimento acima de 50% **aborta** e aponta o backup para restauração |
| 12 | **Health check** | Aguarda `GET /v1/internal/health` por até 60 s. Sem resposta saudável, a entrega é considerada falha. |

Variáveis de escape existem para emergências (`SKIP_MIGRATION_SHADOW`, `SKIP_RECORDING_GUARD`, `SKIP_BACKUP`), mas o uso é desencorajado e o pipeline de CD só expõe a de gravação, como opção explícita.

### Por que cada salvaguarda existe

| Salvaguarda | Risco que cobre |
|---|---|
| Backup verificado | Um backup só configurado, sem nunca ter rodado, não protege nada. O deploy exige a prova de que ele rodou. |
| Teste em sombra | Uma migração pode passar num banco de desenvolvimento vazio e falhar com os dados reais (colisão de chave única, por exemplo), deixando o esquema inconsistente. |
| Tripwire | Detecta perda de dados causada por qualquer coisa que o script não previu. |
| Sem `--force-recreate` | Recriar serviços com dependências pode recriar o banco. O script só recria o que mudou. |
| Discos persistentes | Dados sobrevivem mesmo se um contêiner for recriado por engano. |
| `DEPLOY_SHA` | O que vai ao ar é o que o CI aprovou, não o que chegou depois. |

### Migrações de banco

- As migrações ficam em `migrations/` (pares `.up.sql` e `.down.sql`, numerados) e são aplicadas pelo `golang-migrate` no serviço `migrate` do Compose.
- Uma migração que depende de dados deve ser testada contra uma cópia dos dados reais, nunca só no banco local. O teste em sombra do deploy automatiza isso.
- O CI aplica todas as migrações num PostgreSQL 16 limpo antes de rodar os testes.

### Backup e recuperação

- O serviço `backup` faz um `pg_dump` logo na subida e depois a cada 24 h, com retenção local de 7 dias e **cópia remota** em armazenamento compatível com S3.
- Cada execução publica a métrica de último sucesso. Os alertas `BackupNotRunning` e `BackupMetricMissing` disparam se o backup falhar ou nunca aparecer (ver [Monitoramento](Monitoramento)).
- O deploy gera um backup extra imediatamente antes de qualquer mudança.
- **RPO** de até 24 h no pior caso (backup lógico, sem recuperação em ponto no tempo), e próximo de zero nas janelas de deploy. **RTO** alvo: até 4 horas úteis, reprovisionando a VM, religando os discos e rodando o deploy.

### Verificar depois do deploy

```bash
# Saúde da API (no próprio servidor)
curl -sf http://localhost:8080/v1/internal/health

# Estado dos contêineres (em produção, use os mesmos arquivos que o deploy.sh usa:
# Compose base + sobreposição local + .env, senão o comando enxerga outra configuração)
docker compose -f infra/docker/docker-compose.yml -f infra/docker/docker-compose.override.yml   --env-file infra/docker/.env ps
```

Depois, confira no portal as telas de visão geral (`/admin/overview`) e de operações (`/operations`) e o painel de alertas.
