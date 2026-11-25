# Qualidade e Testes

O projeto trata testes automatizados e análise estática como **portão de entrega**: um commit que quebra teste, migração ou verificação de build não chega à produção. Esta página mostra o que existe, como rodar e onde olhar os resultados.

[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=Dereckkk1_E-monitor&metric=alert_status)](https://sonarcloud.io/summary/overall?id=Dereckkk1_E-monitor)
[![Cobertura](https://sonarcloud.io/api/project_badges/measure?project=Dereckkk1_E-monitor&metric=coverage)](https://sonarcloud.io/summary/overall?id=Dereckkk1_E-monitor)
[![Manutenibilidade](https://sonarcloud.io/api/project_badges/measure?project=Dereckkk1_E-monitor&metric=sqale_rating)](https://sonarcloud.io/summary/overall?id=Dereckkk1_E-monitor)
[![Segurança](https://sonarcloud.io/api/project_badges/measure?project=Dereckkk1_E-monitor&metric=security_rating)](https://sonarcloud.io/summary/overall?id=Dereckkk1_E-monitor)

## Resumo

| Camada | Ferramenta | Cobertura medida |
|---|---|---|
| Backend (Go) | `go test`, PostgreSQL 16 real, cobertura do Go | **86,8%** das linhas (era 63,0% em 24/11/2026) |
| Frontend (React) | Vitest, Testing Library, jsdom, cobertura v8 | **51,0%** (antes do Vitest: sem medição) |
| Pipeline de fingerprint (Python) | pytest | não medida pelo Sonar |
| Ponta a ponta do navegador | Playwright | não entra na cobertura |
| Análise estática e qualidade | SonarCloud, `go vet`, ESLint | (ver abaixo) |

Números do SonarCloud em 25/11/2026, calculados sobre o código de produção (arquivos de teste ficam fora da conta). São cerca de 3.100 funções de teste em Go (437 arquivos) e cerca de 1.500 testes no frontend (84 arquivos).

---

## SonarCloud

- **Projeto público:** [Dereckkk1_E-monitor](https://sonarcloud.io/summary/overall?id=Dereckkk1_E-monitor).
- **Quality Gate:** perfil padrão do SonarCloud (*Sonar way*). Entre outras condições, exige **80% de cobertura no código novo**. Isso na prática obriga todo código Go e frontend novo a vir com teste.
- **Quando roda:** a cada push no `master`, dentro do job `test` do workflow `backend-ci` (ver [CI/CD](CI-CD)). A análise automática do SonarCloud fica desligada, porque a análise do CI já envia a cobertura junto.
- **O que ele analisa:** o **espelho público** do código, não o repositório privado, para que o que o Sonar mostra seja a versão higienizada.
- **O que é código e o que é teste:** arquivos de teste (`*_test.go`, `*.test.js`, `*.test.jsx`, `e2e/`, `fingerprint/tests/`) ficam fora da análise de código, para o Sonar não contar teste como produção. A cobertura é coletada do Go e do frontend. Python, infraestrutura, scripts e migrações ficam fora da conta de cobertura.

### Estado registrado

Levantamento de 25/11/2026:

| Métrica | Situação |
|---|---|
| Quality Gate | Aprovado (80% de cobertura no código novo, entre outras condições) |
| Cobertura | Backend Go **86,8%** · frontend **51,0%** |
| Bugs (confiabilidade) | 0, nota A |
| Manutenibilidade | Nota A |
| Duplicação | 1,9% |
| Segurança | Nota C, com backlog **visível** |

O backlog de segurança que sustenta a nota C **não é escondido**: são itens de endurecimento reais (dependências Python sem versão travada nos Dockerfiles, contêineres rodando como root, ffmpeg localizado pelo `PATH`, URLs `http` para streams de rádio, que são `http` por natureza). Os números atuais estão sempre no [painel do projeto](https://sonarcloud.io/summary/overall?id=Dereckkk1_E-monitor).

Quando os workflows passaram a ser analisados (eles vão para o espelho público), o Sonar apontou itens do próprio CI. Eles foram **corrigidos**, não suprimidos: o PostgreSQL descartável do CI deixou de ter senha fixa (passou a aceitar só conexão local, sem senha), `npm ci` passou a rodar com `--ignore-scripts`, a action do Sonar ficou fixada por SHA e o `pip` passou a aceitar só pacote binário.

### Política de supressões

Supressões de regra (`sonar.issue.ignore.multicriteria`) existem **somente para falsos positivos conferidos linha a linha**, cada um com o motivo comentado no workflow. Endurecimento real **não é suprimido**. Quando um falso positivo pode ser resolvido no código sem mudar o comportamento, a preferência é resolver. Exemplo: a extensão do arquivo enviado no upload agora vem de uma lista literal (`switch`) em vez de derivar do nome do arquivo, o que elimina o alerta de *path traversal* sem mudar o comportamento.

---

## Testes do backend (Go)

O núcleo do sistema é probabilístico (fingerprint com limiares). Por isso a suíte foi construída em camadas, do determinístico ao áudio real. São cerca de 3 mil funções de teste, concentradas onde está o risco.

| Camada | O que cobre |
|---|---|
| **Unitários do motor de detecção** | STFT, picos, pareamento e hash. Há vetores que garantem **paridade bit a bit** entre a geração em Python e a análise ao vivo em Go. Máquina de estados (confirmação, cooldown, janelas curtas, tempo limite) e histograma de matching. |
| **Regressão com áudio real** | Decodifica áudios-mestre pelo mesmo pipeline da produção, monta o índice em memória e conduz o matcher janela a janela. Cada falso positivo real encontrado virou um teste de regressão permanente. |
| **Domínio de negócio** | Categorização por cota, exceções por célula, grade plano × executado, ciclo de vida da campanha, desambiguação de cortes, projeções por campanha e o filtro canônico de contagem. É a maior concentração da suíte. |
| **Integração com banco real** | Repositórios, visões SQL e funções rodam contra um PostgreSQL 16 descartável. Um teste de **paridade** garante que as duas implementações da regra de cota (Go e SQL de recategorização) dão o mesmo veredito. |
| **Contrato da API e autorização** | Testes sobre as rotas verificam papéis por rota (operador não altera webhooks, cliente não enxerga outro cliente), formatos e códigos de erro. O controle de acesso é travado por teste, não por convenção. |
| **MCP** | Inventário das ferramentas, níveis de confirmação, escopo e fluxo de aprovação de ações críticas. |
| **Desempenho** | *Benchmarks* do motor de matching e métrica de duração da janela de matching. |

### Como o CI isola o banco

O CI cria um banco-modelo já migrado e **clona um banco por pacote de teste**, rodando 3 pacotes em paralelo. Antes disso, os pacotes se contaminavam uns aos outros e as verificações de segurança dos testes recusavam os últimos. Para evitar que um teste destrutivo rode num banco real, existe uma guarda (`dbtest`) que **se recusa a executar** se o banco alvo tiver volume de dados típico de ambiente real.

### Rodar localmente

```bash
cd workers

# Compila como a imagem de produção e analisa
CGO_ENABLED=0 GOOS=linux go build ./...
go vet ./...

# Testes que não precisam de banco (os de banco são pulados sem a variável abaixo)
go test ./...
```

Para incluir os testes de integração, use **um PostgreSQL 16 descartável**, nunca um banco com dados reais:

```bash
# 1. Banco descartável, sem senha e só no localhost (igual ao CI)
docker run -d --name rc-test-pg -p 127.0.0.1:55433:5432 \
  -e POSTGRES_USER=radiocheck -e POSTGRES_HOST_AUTH_METHOD=trust \
  -e POSTGRES_DB=radiocheck_tmpl postgres:16-alpine

# 2. Migrações (mesma imagem do Compose) e partições dos meses passados
docker run --rm --network host -v "$PWD/../migrations:/migrations:ro" \
  migrate/migrate:v4.17.1 -path=/migrations \
  -database "postgres://radiocheck@localhost:55433/radiocheck_tmpl?sslmode=disable" up
# (depois, aplique scripts/ci/test-db-partitions.sql no mesmo banco)

# 3. Um banco por pacote, com cobertura, igual ao CI
PG_URL_BASE=postgres://radiocheck@localhost:55433 \
TEMPLATE_DB=radiocheck_tmpl PARALELO=3 \
  bash ../scripts/ci/go-test-isolado.sh
```

Para um pacote isolado, aponte `TEST_DATABASE_URL` para o banco descartável e rode `go test ./internal/catalog/...`.

---

## Testes do frontend (Vitest)

- **Ferramentas:** Vitest, Testing Library (React), jsdom e cobertura **v8**.
- **Infraestrutura compartilhada:** `frontend/src/test-utils/` renderiza as páginas com os *providers* reais (rotas, React Query, autenticação) e simula a API pelo adaptador do `axios`, de modo que a página exercita o caminho real de requisição e resposta.
- **Fuso fixo:** os testes rodam em `America/Sao_Paulo`, porque o CI roda em UTC e a máquina de desenvolvimento em BRT. Sem isso, um teste que confere data formatada passaria num ambiente e quebraria no outro.
- **O que cobre:** cliente HTTP e hooks de dados, contextos de autenticação e do player, componentes de interface (modal de detalhe do dia, vazios guiados, player de rádio, selos de saúde) e páginas (login, conta, usuários, clientes, painéis, pendências, tipos de material, webhooks).
- **Ponta a ponta:** especificações do Playwright em `frontend/e2e/` cobrem fluxos como entrada pela Central de Clientes, autorização de IA, vínculo de campanha e cadastro de cliente. Elas não entram na cobertura medida.

```bash
cd frontend
npm ci
npm test                  # vitest run
npm run test:coverage     # com cobertura (gera coverage/ e lcov)
npm run lint
npm run test:e2e          # Playwright, requer o sistema rodando
```

---

## TDD: teste antes da correção

A prática adotada para correção de defeitos e para funcionalidade nova é o ciclo **vermelho, verde, refatorar**:

1. Escreve-se um teste que descreve o comportamento correto e **falha**.
2. Implementa-se o mínimo para ele passar.
3. Refatora-se com o teste protegendo o comportamento.

Exemplos no repositório:

| Teste | O que trava |
|---|---|
| `TestExtensaoDeAudio` e `TestUpload_RecusaExtensaoForaDaLista` | A extensão do áudio enviado só pode ser uma das cinco permitidas, e o valor usado é sempre um literal. Nomes como `../../etc/passwd`, `x.mp3/../y` ou `musica.mp3.exe` são recusados com **400** e **nenhum arquivo** é criado no diretório de masters. |
| Teste de paridade da categorização por cota | As duas implementações da regra (Go e SQL) dão o mesmo veredito para a mesma célula-dia. Divergência é bug de um dos motores, e a correção vai no motor, nunca no teste. |
| Testes de regressão do matcher com áudio real | Um jingle que compartilha trecho final com um spot do mesmo cliente não gera falso positivo, e a exclusão de hashes compartilhados não quebra a detecção legítima. |
| Teste de composição do CPM | O CPM dinâmico precisa incluir a bonificação a preço de tabela no numerador. Uma "simplificação" acidental volta a reprovar o teste. |
| Testes de autorização das rotas | Um papel sem permissão leva 403 em rotas administrativas. |

O resultado prático é que cada defeito encontrado em operação vira um teste permanente.

### Evidência no histórico: o teste entra antes do código

O histórico de commits mostra o ciclo. Primeiro entra um commit **só de teste**, que trava o
comportamento atual ou descreve o esperado. Depois, no mesmo pacote, vem a refatoração ou a
correção, protegida por esse teste. Há pelo menos **21 pares** assim. Alguns, pelo título
(dá pra buscar no histórico do repositório):

| Data | 1º: o teste | 2º: o código protegido por ele |
|---|---|---|
| 2026-10-29 | `test(handlers): o EmSegundoPlano dos handlers chega às ações` | `fix(acoes): DELETE de regra inexistente volta a ser 204` |
| 2026-10-29 | `test(handlers): trava Update de cliente com CNPJ novo/apagado` | `refactor(acoes): EditarCliente …` |
| 2026-10-30 | `test(handlers): trava cancelar/apagar/CPM/preço antes da extração` | `refactor(acoes): cancelar/apagar campanha, CPM fixo e preços …` |
| 2026-10-30 | `test(handlers): trava veiculação manual, ignorar e restaurar …` | `refactor(acoes): veiculação manual, ignorar e restaurar saem do handler` |
| 2026-10-30 | `test(handlers): trava criação e edição de usuário antes da extração` | `refactor(acoes): criação e edição de usuário saem do handler` |
| 2026-10-30 | `test(handlers): trava webhook antes da extração` | `refactor(acoes): configuração e teste de webhook saem do handler` |
| 2026-11-03 | `test(mcp): categoria 6 nas críticas de campanha e veiculação` | `fix(acoes): apagar campanha pelo MCP reconfere o histórico …` |

O padrão "trava antes da extração" é o TDD aplicado a refatoração. Os testes de caracterização
entram primeiro e ficam verdes com o código antigo. A extração da regra de negócio do handler
HTTP pra camada `acoes` só é aceita se continuarem verdes.

---

## Defeitos que a suíte encontrou: vermelho, depois verde

Na rodada de cobertura de novembro de 2026, escrever o teste do comportamento **esperado**, e não do que o código fazia, revelou **23 defeitos reais**: 13 no backend e 10 no frontend. Cada um seguiu o mesmo ciclo:

1. **Vermelho.** O teste entrou descrevendo o comportamento certo e falhando. Ficou registrado como `t.Skip("BUG: …")` em Go ou `test.skip` no frontend, para não quebrar o pipeline enquanto a correção não vinha.
2. **Verde.** A correção entrou no mesmo commit que removeu o *skip*. Antes de commitar, o teste foi rodado duas vezes: **sem** a correção, para confirmar que falha, e **com** ela, para confirmar que passa.
3. **Regressão.** O teste ficou na suíte. Se o defeito voltar, o CI fica vermelho.

Hoje não resta nenhum *skip* de defeito na suíte. Alguns exemplos:

| Onde | O defeito | A correção |
|---|---|---|
| Detecção de trechos compartilhados | A faixa do **outro** comercial somava o início da janela duas vezes. Uma vinheta podia ser lida como parte de outro spot e deixar de ser marcada. | A faixa passou a ser relativa à janela analisada. |
| Webhooks | A vigência era comparada com a data em UTC. Uma veiculação às 23h30 (Brasília) do último dia não gerava webhook. | A comparação passou a usar a data de São Paulo. |
| Datas de calendário no frontend | `new Date('AAAA-MM-DD')` é UTC. Painel, capa do PDF e grade de distribuição mostravam o dia anterior. | As datas passaram a ser lidas como data de calendário local. |
| Etapa "Conexão" do assistente | O ping automático nunca chegava ao servidor, e toda emissora aparecia "sem URL". | Sem linha semeada, vale a URL cadastrada. |
| Chaves de API | A revogação ignorava o cliente da URL. | A revogação passou a exigir o cliente dono da chave. |
| Agregados por emissora | O filtro de carteira do cliente era ignorado em dois dos três agregados. | O filtro passou a valer nos três. |
| Validações | Mês inválido e tipo em uso respondiam 500, e o bloqueio aceitava texto que não é IP. | Respostas 400 e 409 com mensagem. |

---

## Outras verificações automáticas

| Verificação | Onde | O que impede |
|---|---|---|
| Build cruzado para Linux sem CGO | `backend-ci`, job `build` | Quebrar o build da imagem de produção |
| `go vet` | `backend-ci` | Erros estáticos e testes que nem compilam |
| Executável novo fora do Dockerfile | `scripts/ci/check-dockerfile-cmds.sh` | Subir a imagem sem um binário |
| Versão do Go acima da imagem | `scripts/ci/check-go-version.sh` | Build quebrando com "requires go >= X" |
| Migrações num banco limpo | `backend-ci`, job `test` | Migração que não aplica |
| Migrações contra cópia dos dados reais | `scripts/deploy.sh` (teste em sombra) | Migração que só falha com volume real de dados |
| `npm ci --dry-run` do lockfile | Procedimento do projeto antes do push | Quebrar o build do Cloudflare Pages |
| `actionlint` | Manual, ao mexer em workflow | Erros de sintaxe nos workflows |
