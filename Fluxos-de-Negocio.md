# Fluxos de Negócio

Esta página descreve quatro fluxos ponta a ponta. Cada um traz um diagrama de sequência e a explicação passo a passo.

| Fluxo | Do quê até o quê |
|---|---|
| [A. Programar uma campanha](#a-programar-uma-campanha-e-o-sistema-passar-a-monitorar) | Do cadastro do cliente até o worker de captura rodando |
| [B. Da captura ao relatório](#b-da-captura-do-stream-a-tela-do-cliente) | Do áudio no ar até a veiculação categorizada e visível |
| [C. Indicadores, relatórios e pós-venda](#c-indicadores-relatórios-e-pós-venda) | Do dashboard do cliente ao link do pós-venda aberto |
| [D. Gravação programada e editor de trechos](#d-gravação-programada-e-editor-de-trechos) | Do agendamento ao MP3 exportado |

Nos diagramas, "Frontend" é o portal em React e "API" é o processo Go. Os nomes de rotas são relativos a `/v1/internal`.

---

## A. Programar uma campanha e o sistema passar a monitorar

**Ator:** operador. **Resultado:** a campanha fica `programada` e, na data de início, vira `ativa` e o sistema sobe um worker de captura por emissora.

O assistente tem 6 etapas, nesta ordem: **dados básicos, emissoras, conexão, materiais, distribuição e preços**. O cliente e as emissoras já precisam estar cadastrados. Os materiais podem ser enviados antes, pela biblioteca do cliente, ou dentro da etapa 4.

**Parte 1: material e fingerprint.**

```mermaid
%%{init: {"sequence": {"actorMargin": 30, "width": 120, "boxMargin": 6, "noteMargin": 6}}}%%
sequenceDiagram
  autonumber
  actor Op as Operador
  participant API as Portal e API
  participant N as NATS
  participant FP as Fingerprint
  participant IDX as Índice
  Op->>API: Envia o áudio do material
  API->>API: Valida e grava o mestre
  API->>N: fingerprint.generate
  N->>FP: Pedido de fingerprint
  FP->>FP: 5 variantes e hashes
  FP->>N: index.reload
  N->>IDX: Recarrega a quente
```

**Parte 2: assistente de campanha até o monitoramento.**

```mermaid
%%{init: {"sequence": {"actorMargin": 30, "width": 120, "boxMargin": 6, "noteMargin": 6}}}%%
sequenceDiagram
  actor Op as Operador
  participant API as Portal e API
  participant DB as PostgreSQL
  participant SUP as Supervisor
  Op->>API: Etapa 1: dados básicos
  API->>DB: Campanha programada
  Op->>API: Etapa 2: emissoras-alvo
  Op->>API: Etapa 3: testa os streams
  API-->>Op: Ping, stream e worker
  Op->>API: Etapa 4: materiais
  Op->>API: Etapa 5: distribuição
  Op->>API: Etapa 6: preços
  API->>DB: Grava cada etapa
  loop A cada 60 s
    SUP->>DB: O início chegou?
  end
  SUP->>DB: programada → ativa
  SUP->>SUP: 1 worker por emissora
```

### Passo a passo

1. **Material e fingerprint.** O envio do áudio aceita `.wav`, `.mp3`, `.m4a`, `.aac` e `.mpeg`. O serviço Python gera 5 variantes do áudio com degradação de broadcast (compressão, codecs de baixo bitrate, ruído, filtro AM) e o fingerprint de cada uma. Quando termina, o índice em memória é recarregado sem reiniciar nada. Se a geração falhar, uma fila de reconciliação tenta de novo e um alerta dispara se o material ficar preso.
2. **Dados básicos.** O cliente não pode mais ser trocado depois que a campanha é criada, porque a biblioteca de materiais é por cliente. A campanha nasce `programada`.
3. **Emissoras.** Busca por nome, frequência, cidade, UF ou banda. O assistente salva sozinho após uma pausa na digitação.
4. **Conexão.** Teste do endereço, do stream e de um worker efêmero, sem criar worker permanente. Se a URL estiver errada, a troca é feita ali mesmo.
5. **Materiais.** Dá para planejar antes de o áudio chegar. Regras sem material aparecem como "aguardando áudio" e passam a contar sozinhas quando o material do tipo é vinculado.
6. **Distribuição.** É o **plano**: quantas inserções por dia, quais dias, quais faixas. A regra é por tipo de material, e pode ser limitada a materiais específicos. Um *override* de data prevalece sobre a regra naquele dia.
7. **Preços.** Valor consolidado por emissora ou valor por inserção por tipo. Também define o CPM fixo opcional.
8. **Monitoramento.** O agendador do ciclo de vida roda a cada 60 s (fuso de São Paulo). Quando a data de início chega, a campanha passa a `ativa`, e o supervisor sobe um worker por emissora. Depois da data final, ela passa a `concluída` e os workers descem.

**Regras que aparecem aqui:** RN-01, RN-05, RN-07, RN-11 (ver [Requisitos Funcionais](Requisitos-Funcionais)).

---

## B. Da captura do stream à tela do cliente

**Ator:** o sistema. **Resultado:** cada veiculação vira uma linha categorizada, com evidência auditada, na grade, nos indicadores e nos relatórios.

**Parte 1: captura e detecção.**

```mermaid
%%{init: {"sequence": {"actorMargin": 30, "width": 120, "boxMargin": 6, "noteMargin": 6}}}%%
sequenceDiagram
  autonumber
  participant R as Emissora
  participant W as Worker
  participant M as Matching
  participant IDX as Índice
  participant S as Supervisor
  R->>W: Áudio contínuo
  W->>W: Segmentos AAC e PCM
  loop A cada 2 s
    W->>M: Janela de 4 s
    M->>IDX: Hashes da janela
    IDX-->>M: Votos por material
  end
  M->>M: Pontuação sustentada?
  M->>S: Pendente (NATS)
  S->>S: Desambigua cortes
  Note over S: Publica a confirmada
```

**Parte 2: evidência, categorização e entrega.**

```mermaid
%%{init: {"sequence": {"actorMargin": 30, "width": 120, "boxMargin": 6, "noteMargin": 6}}}%%
sequenceDiagram
  autonumber
  participant S as Supervisor
  participant E as Evidência
  participant S3 as MinIO
  participant DB as PostgreSQL
  participant WH as Webhooks
  S->>E: Confirmada (NATS)
  E->>DB: Detecção pendente
  E->>E: Recorta 60 s antes e depois
  E->>E: Audita contra o mestre
  alt Clipe contém o comercial
    E->>S3: Clipe m4a
    E->>DB: Evidência ok
    DB->>DB: Categoria pela cota
    S->>WH: Enfileira o webhook
  else Não contém
    E->>DB: audit_rejected
  end
```

### Passo a passo

1. **Captura.** Cada worker mantém um ffmpeg com duas saídas: segmentos AAC gravados em disco (matéria-prima da evidência) e PCM mono 16 kHz para análise. Se a conexão cair, o worker reconecta com recuo exponencial e jitter. Se ficar conectado sem áudio, o *watchdog* reinicia.
2. **Matching.** A cada 2 s, uma janela de 4 s é transformada em picos espectrais e pares de picos viram hashes de 32 bits. Os hashes são buscados no índice, e os votos são acumulados num histograma de deslocamentos. Um pico no histograma significa alinhamento consistente com um material cadastrado. A pontuação decisiva conta apenas hashes **exclusivos** do material, para trechos compartilhados entre comerciais (como uma vinheta final) não gerarem falso positivo.
3. **Confirmação.** Uma máquina de estados por emissora e comercial exige pontuação mínima (calibrada por emissora) sustentada, com cobertura temporal mínima (15% da duração do comercial). Confirmada, a detecção entra em *cooldown* para não duplicar.
4. **Desambiguação.** Se um corte de 15 s e outro de 30 s do mesmo comercial casaram juntos, o mais longo vence. O mais curto é suprimido ou retratado.
5. **Evidência e auditoria.** A detecção é inserida com evidência pendente. O clipe (60 s antes, comercial, 60 s depois) é extraído dos segmentos em disco e **re-analisado contra o áudio-mestre**. Só passa se realmente contiver o comercial. Se for rejeitado, a evidência é marcada `audit_rejected`, a linha deixa de aparecer nas telas de cliente e a detecção fica fora de todos os números oficiais (o operador ainda a vê pelo detalhe, para investigar).
6. **Categorização por cota.** A categoria é calculada no fechamento da **célula-dia** (campanha × tipo de material × emissora × dia em São Paulo): as N primeiras tocadas dentro da faixa são `in_slot`, as demais viram `bonus`. Tocada fora da faixa é `out_slot` enquanto a meta ainda não fechou, e `bonus` depois. Fora do período da campanha é `out_date`. O déficit é `max(0, N − in_slot)`.
7. **Webhook.** O evento confirmado também vai para a outbox. O worker de entrega assina com HMAC e reenvia em caso de falha.
8. **Leitura.** Toda tela e todo relatório aplicam o mesmo filtro canônico: detecção aprovada na auditoria, não retratada e não desconsiderada.

**Regras que aparecem aqui:** RN-02 a RN-06 e RN-13.

---

## C. Indicadores, relatórios e pós-venda

Há duas histórias neste fluxo: o **cliente** consulta e exporta sozinho, e o **administrador** fecha a campanha com um documento enviado por e-mail.

### C1. O cliente consulta e exporta

```mermaid
%%{init: {"sequence": {"actorMargin": 30, "width": 120, "boxMargin": 6, "noteMargin": 6}}}%%
sequenceDiagram
  autonumber
  actor Cli as Cliente
  participant FE as Frontend
  participant API as API
  participant DB as PostgreSQL
  participant S3 as MinIO
  Cli->>FE: E-mail e senha
  FE->>API: POST /auth/login
  API-->>FE: JWT (viewer + cliente)
  Cli->>FE: Abre Indicadores
  FE->>API: GET /insights
  API->>API: Aplica o escopo
  API->>DB: Base in_slot + bonus
  API-->>FE: KPIs e gráficos
  Cli->>FE: Ouve uma evidência
  FE->>API: GET /evidence
  API->>API: A tocada é dele?
  API->>S3: Lê o clipe
  API-->>FE: Áudio (proxy)
  Cli->>FE: Exporta CSV ou PDF
```

Pontos importantes:

- O escopo do cliente é aplicado **no servidor**. Mesmo que o cliente edite a URL, uma campanha de outro cliente é negada. Token de cliente sem vínculo válido recebe resposta vazia, nunca acesso total.
- **Impactos** têm uma única definição em todo o produto: `PMM × (in_slot + bonus)`. Um número diferente entre duas telas é considerado defeito.
- Os relatórios CSV e PDF usam o mesmo conjunto de dados das telas.

### C2. O administrador publica o pós-venda e o cliente abre pelo link

```mermaid
%%{init: {"sequence": {"actorMargin": 30, "width": 120, "boxMargin": 6, "noteMargin": 6}}}%%
sequenceDiagram
  autonumber
  actor Adm as Admin
  participant FE as Frontend
  participant API as API
  participant S3 as MinIO
  participant M as SMTP
  actor D as Destinatário
  Adm->>FE: Escopo, texto e valores
  FE->>API: Salva o rascunho
  Adm->>FE: Enviar pós-venda
  FE->>FE: Gera mapa e gráficos
  FE->>API: Sobe os PNGs e publica
  API->>S3: Mapa, KPIs e .zip
  alt Falha no S3
    API-->>FE: Fica em rascunho
  else Tudo no ar
    API->>API: Congela o documento
    API->>M: 1 e-mail por pessoa
    M->>D: Link pessoal
  end
  D->>API: Abre o link
  API-->>D: Documento congelado
```

Pontos importantes:

- **A ordem é a garantia.** Os artefatos sobem antes de qualquer e-mail. Se o armazenamento falhar, o relatório continua em rascunho e ninguém recebe link quebrado.
- **O documento é congelado.** Recategorizar ou reatribuir tocadas depois do envio não muda o que o cliente leu.
- O admin pode ajustar valor entregue, impactos e bonificação por campanha. O ajuste só vira *override* quando difere do valor calculado, e a página do cliente não mostra marca de ajuste. O CPM nunca é editável: é derivado dos números exibidos.
- A página pública responde **404** (nunca 401) para token inválido, para não revelar quais links existem.
- Sem credencial SMTP, o envio fica com status `disabled`, e nunca `sent`.

---

## D. Gravação programada e editor de trechos

**Ator:** administrador. **Por quê:** o sistema só guarda áudio contínuo por 60 minutos. Para ter prova de um conteúdo específico (por exemplo, uma entrevista patrocinada), o administrador agenda a gravação antes. Ela **não recupera o passado**.

```mermaid
%%{init: {"sequence": {"actorMargin": 30, "width": 120, "boxMargin": 6, "noteMargin": 6}}}%%
sequenceDiagram
  autonumber
  actor Adm as Admin
  participant API as API
  participant G as Gerenciador
  participant FF as ffmpeg
  participant S3 as MinIO
  Adm->>API: Emissora, dia e horário
  Note over API: status programada
  loop A cada 15 s
    G->>G: Começa em até 20 s?
  end
  G->>FF: Inicia a captura
  FF->>FF: Pedaços de 1 min
  Note over G,FF: Fim da janela
  G->>G: Apara, junta e confere
  G->>S3: Arquivo m4a
  Note over G: concluida ou parcial
  Adm->>API: Abre o editor
  API-->>Adm: Forma de onda
  Adm->>API: Marca os trechos
  API->>FF: Corta os trechos
  API-->>Adm: MP3 ou .zip
```

Pontos importantes:

- A gravação é **isolada da detecção**: não usa supervisor, índice nem altera o monitoramento da emissora.
- **Buraco não vira silêncio.** A lista de buracos é o que mantém a prova honesta. O status é decidido por ela: buracos de 30 s ou mais tornam a gravação `parcial`.
- Os pedaços só são apagados depois que o banco confirma a conclusão. Falha antes disso repete a finalização.
- O áudio fica 15 dias. Uma rotina horária apaga o arquivo e marca a gravação como `expirada`, mantendo a linha como histórico.
- O corte e a forma de onda são feitos no **servidor**, porque 6 horas de áudio não cabem decodificadas no navegador.
- O deploy do backend **aborta** se houver gravação em curso ou prestes a começar (ver [Deploy](Deploy)).
