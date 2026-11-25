# CI/CD

O projeto usa **GitHub Actions** com três workflows em `.github/workflows/`. Esta página explica o que cada um faz, quando roda e quais portões protegem a produção. Ela também explica o modelo de **dois repositórios**: um privado, onde o desenvolvimento acontece, e um público, que é um espelho gerado.

| Workflow | Quando roda | Resumo |
|---|---|---|
| [`backend-ci.yml`](#1-backend-ci) | Todo push no `master`; pull request que toca backend; manual | Compila como a imagem de produção, analisa, testa com PostgreSQL real, mede cobertura e envia ao SonarCloud |
| [`deploy-backend.yml`](#2-deploy-backend) | **Somente manual** (botão *Run workflow*) | Portão (master e CI verde) e depois roda o `deploy.sh` no servidor |
| [`public-mirror.yml`](#3-public-mirror) | Todo push no `master`; manual | Gera o espelho público higienizado, passa na trava anti-vazamento e publica |

O frontend **não** passa por estes workflows para ser publicado: o Cloudflare Pages faz o build e a publicação sozinho a cada push (ver [Deploy](Deploy)). Os testes do frontend, porém, rodam dentro do `backend-ci`.

```mermaid
flowchart TB
  P["Push no master"] --> CI["backend-ci"]
  P --> MIR["public-mirror"]
  P --> CFP["Cloudflare Pages<br/>(publica o frontend)"]
  CI --> B["job build"]
  CI --> T["job test"]
  T --> SON["SonarCloud<br/>(só no master)"]
  CI -->|verde no SHA| G["deploy-backend<br/>(botão manual)"]
  G --> PORT["Portão"]
  PORT --> VM["Runner na VM:<br/>scripts/deploy.sh"]
  MIR --> TRAVA["Trava anti-vazamento"]
  TRAVA -->|aprovada| PUB["Repositório público (espelho)"]
  TRAVA -->|reprovada| FAIL["Nada é publicado"]
```

---

## 1. backend-ci

**Objetivo:** reproduzir antes do deploy o que a imagem de produção faz, e o que a VM não faz (testes e análise estática).

**Gatilhos:**

- `push` no `master`, **sem filtro de caminho**. O deploy só libera um commit que tenha este workflow verde, então ele precisa rodar em todo push.
- `pull_request` com base no `master`, apenas quando o PR mexe em `workers/`, `migrations/`, no Dockerfile do backend, em `scripts/ci/`, `scripts/mirror/` ou no próprio workflow.
- `workflow_dispatch` (manual).

A execução de um mesmo branch é serializada (`concurrency`), e uma execução em andamento num PR é cancelada por uma mais nova. No `master` nunca se cancela.

### Job `build` (linux e vet)

| Passo | Por quê |
|---|---|
| `go mod download` e `go mod verify` | O Dockerfile faz `go mod download`. `go.mod` e `go.sum` precisam estar consistentes. |
| `CGO_ENABLED=0 GOOS=linux go build ./...` | É o **mesmo** build da imagem. Compilar nativo no Windows passar não garante que o cross-compile para Linux passe. |
| `go vet ./...` | Análise estática, que também compila os testes. |
| `scripts/ci/check-dockerfile-cmds.sh` | Todo executável novo em `workers/cmd/*` precisa estar listado no Dockerfile. Sem isso, o deploy sobe sem o binário e o erro só aparece na hora de usá-lo. |
| `scripts/ci/check-go-version.sh` | A diretiva `go` do `go.mod` não pode ser maior que a versão do Go da imagem de build. |

### Job `test` (PostgreSQL 16 e migrações)

| Passo | O que faz |
|---|---|
| Sobe `postgres:16-alpine` | Como *service container* do job, com um banco-**modelo**. Sem senha: o banco é descartável e só aceita conexão local do runner, que também é descartável. |
| Desliga `fsync` (só aqui) | O banco é descartável. Velocidade importa mais que durabilidade. **Nunca em produção.** |
| Aplica as migrações | Com `migrate/migrate:v4.17.1`, a **mesma imagem** do serviço `migrate` do Compose |
| Cria partições de meses passados | As migrações só criam partições do mês corrente em diante, e os testes usam datas fixas |
| `go test` com **um banco por pacote** | Cada pacote ganha um clone do banco-modelo (`CREATE DATABASE ... TEMPLATE`), com 3 pacotes em paralelo. Isso evita que pacotes se sujem e elimina a necessidade de rodar em série. Gera `coverage.out`. |
| Testes do frontend | `npm ci --ignore-scripts` e `npm run test:coverage` (Node 22). Sem scripts de instalação e sem `npx`, só o que está travado no lockfile roda. |
| Espelho público e SonarCloud | **Somente no `master`**, em `push` ou execução manual, e só se o token do Sonar estiver configurado |

O SonarCloud analisa o **espelho público**, não o repositório privado, porque o projeto no Sonar é público: o código que ele mostra precisa ser o higienizado. A cobertura é reaproveitada do `go test` e do Vitest. Ver [Qualidade e Testes](Qualidade-e-Testes).

---

## 2. deploy-backend

**Objetivo:** executar o `scripts/deploy.sh` no servidor de produção, **sem SSH vindo de fora**.

### Como funciona sem abrir portas

Um *runner* self-hosted do GitHub fica instalado na própria VM, com o rótulo `emonitor-prod`. Ele só faz conexão **de saída** para o GitHub. Nenhuma porta nova é aberta, e nenhuma credencial de acesso à VM fica no GitHub.

### Aprovação manual

Não existe deploy automático por push, **de propósito**. A aprovação é o próprio botão **Run workflow**. Só quem tem permissão de escrita no repositório pode disparar. O pedido exige um **motivo**, que vai para o resumo da execução junto com o commit e o autor. Há também uma opção explícita para pular a guarda de gravação (`pular_guarda_gravacao`).

Duas execuções nunca rodam ao mesmo tempo, e uma execução em andamento nunca é cancelada no meio (`cancel-in-progress: false`).

### Os portões

```mermaid
sequenceDiagram
  autonumber
  actor Aprov as Aprovador
  participant GH as GitHub Actions
  participant P as Job portão
  participant R as Runner na VM
  participant D as scripts/deploy.sh

  Aprov->>GH: Run workflow (motivo)
  GH->>P: Inicia o job portão
  P->>P: 1. Branch precisa ser master
  P->>GH: 2. Busca o backend-ci do evento push neste SHA
  alt Não existe, não terminou ou não está verde
    GH-->>P: Falha
    P-->>Aprov: Deploy recusado
  else Verde
    P->>R: Libera o job deploy
    R->>R: 3. Clone da VM no master e SHA presente no origin/master
    R->>D: Executa com DEPLOY_SHA igual ao SHA aprovado
    D->>D: Backup, sombra, build, subida, tripwire e health check
    D-->>Aprov: Resumo com o commit publicado e o resultado
  end
```

1. **Só `master`.** O `deploy.sh` também barra outras branches.
2. **CI verde neste commit.** O workflow consulta a execução do `backend-ci` do **evento `push`** naquele SHA. Uma execução de pull request no mesmo commit não vale, porque testa a fusão com outra base e não o código que vai para a VM.
3. **Só o que foi testado vai ao ar.** Na VM, o commit precisa estar no `origin/master`, e o script recebe `DEPLOY_SHA`. Ele publica **exatamente esse commit** (`merge --ff-only`), mesmo que alguém tenha dado push depois do clique. Se o `master` andou, isso vira apenas um aviso.

Depois do portão, o `deploy.sh` roda a sequência de salvaguardas descrita em [Deploy](Deploy): backup verificado, teste de migrações em sombra, guarda de gravação, tripwire de contagem de linhas e health check.

---

## 3. public-mirror

### O modelo de dois repositórios

| Repositório | Papel |
|---|---|
| **Privado** | Onde o desenvolvimento acontece. É a fonte da verdade: a VM, o Cloudflare Pages e os pull requests apontam para ele. |
| **Público** (TCC) | **Espelho derivado**, gerado automaticamente a partir do `master` do privado. Nunca recebe push manual. |

O espelho existe para **proteger dados de clientes**. O repositório de desenvolvimento contém material operacional que não deve ser público, e a avaliação do TCC e o SonarCloud exigem um repositório aberto. A solução é publicar uma versão **higienizada**, gerada por regra, em vez de manter dois repositórios editados à mão.

### O que o workflow faz

1. Faz checkout do histórico **inteiro** (`fetch-depth: 0`).
2. Instala `git-filter-repo` numa versão fixa. Usar a mesma versão em todo lugar é o que torna os commits do espelho reproduzíveis.
3. Roda `scripts/mirror/build_mirror.py`, que:
   - mantém apenas os caminhos autorizados (**negado por padrão**);
   - substitui identificadores sensíveis por apelidos neutros;
   - executa a **trava anti-vazamento**: varre **todo o histórico gerado** à procura de termos proibidos (nomes, e-mails internos, endereços, documentos e segredos).
4. Se a trava reprovar, o job **falha e nada é publicado**.
5. Se aprovar, publica no repositório público com `git push --force`, usando uma **chave de deploy** que só alcança o espelho (não um token pessoal).
6. Sem a chave configurada, o workflow apenas valida: gera e trava, mas não publica.

As publicações ficam em fila (`concurrency` sem cancelamento), nunca duas ao mesmo tempo.

### Regras do projeto para esse modelo

- Ninguém faz push no repositório público. Há uma guarda local que recusa.
- Em código, testes e mensagens de commit, usam-se nomes genéricos (por exemplo, "Cliente Exemplo").
- O build do espelho roda também dentro do `backend-ci` do `master`, para o SonarCloud analisar o mesmo código que o público vê.

---

## Evidência de execução

Os workflows **rodam no repositório privado** da organização. No espelho público o Actions fica desligado de propósito: lá os arquivos existem só para leitura, e uma execução no público falharia por falta dos segredos. A tabela abaixo transcreve execuções reais, consultadas na API do GitHub. Os commits aparecem pelo título, porque o espelho reescreve o histórico e os SHAs públicos são diferentes dos privados.

| Data (Brasília) | Workflow | Gatilho | Commit | Resultado | Duração |
|---|---|---|---|---|---|
| 24/11/2026 15:09 | `backend-ci` | manual | primeira execução do pipeline | ❌ falhou | 9 min |
| 24/11/2026 15:24 | `backend-ci` | push | `fix(ci): banco de teste isolado por pacote + partições` | ❌ falhou | 17 min |
| 24/11/2026 15:42 | `backend-ci` | push | `fix(ci): timeout de 25m por pacote…` | ❌ falhou | 30 min |
| 24/11/2026 16:14 | `backend-ci` | push | `fix(ci): menos partições de teste + Postgres do CI sem fsync` | ✅ verde | 18 min |
| 24/11/2026 16:54 | `deploy-backend` | botão | `docs: CI verde, consumo de minutos medido…` | ✅ publicado | 6 min |
| 25/11/2026 07:15 | `deploy-backend` | botão | `docs(ci-cd): estado final do Sonar…` | ✅ publicado | 6 min |
| 25/11/2026 07:34 | `backend-ci` | push | `test(frontend): Vitest + Testing Library + cobertura v8…` | ✅ verde | 23 min |
| 25/11/2026 08:20 | `backend-ci` | push | `test(supervisor,ingestor,index): cobertura…` | ✅ verde | 29 min |
| 25/11/2026 08:56 | `backend-ci` | push | `ci(sonar): gate verde de novo…` | ✅ verde | 17 min |

Todas as execuções do `public-mirror` no período terminaram em sucesso (entre 30 e 40 segundos cada), com a trava anti-vazamento aprovada.

**O que as três primeiras falhas mostram.** Na primeira execução, 894 testes falharam, nenhum por defeito do produto. Os pacotes dividiam um banco só e se sujavam: depois de alguns pacotes, a guarda contra banco real recusava os seguintes. Também faltavam partições dos meses passados. Na segunda, o tempo limite padrão de 10 minutos por pacote não bastou. Na terceira, o pacote do MCP levou 25 minutos, porque cada teste esvaziava centenas de partições. Cada falha virou uma correção no próprio pipeline: um banco clonado por pacote, menos partições, o PostgreSQL do CI sem `fsync` e um tempo limite maior. A partir da quarta execução, o CI ficou verde. Nenhum desses commits foi para produção antes do verde, porque o portão do `deploy-backend` exige o `backend-ci` verde no mesmo SHA.

**O que o resumo de um deploy registra.** Cada execução do `deploy-backend` grava no resumo da execução o motivo informado, o commit publicado, o autor e o resultado de cada salvaguarda do `deploy.sh`: backup verificado, teste das migrações sobre uma cópia dos dados, guarda de gravação, contagem de linhas antes e depois e verificação de saúde da API.

---

## Segredos e variáveis

Valores nunca ficam no repositório. O que cada workflow espera:

| Item | Usado por | Para quê |
|---|---|---|
| Chave de deploy do espelho (secret) | `public-mirror` | Escrever no repositório público |
| Token do SonarCloud (secret) | `backend-ci` | Enviar a análise. Sem ele, o CI roda normal e só pula o Sonar. |
| Organização e chave do projeto no Sonar (variables) | `backend-ci` | Identificar o projeto |
| Endereço do espelho (variable, opcional) | `public-mirror` | Trocar o destino |

## Convenções do repositório

- **Lint de workflow:** o `actionlint` valida os arquivos de workflow. O rótulo `emonitor-prod` está declarado em `.github/actionlint.yaml`.
- **Permissões mínimas:** os workflows declaram `permissions` explícitas. O deploy precisa apenas de leitura de conteúdo, de Actions e de checks.
- **Entrada em *shell* via ambiente:** textos digitados pelo usuário (como o motivo do deploy) chegam ao script por variável de ambiente, nunca interpolados diretamente no comando. Isso evita injeção de comando.
