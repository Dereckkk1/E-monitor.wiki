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

```mermaid
sequenceDiagram
  autonumber
  actor Op as Operador
  participant FE as Frontend
  participant API as API (Go)
  participant DB as PostgreSQL
  participant N as NATS
  participant FP as Fingerprint (Python)
  participant IDX as Índice em memória
  participant SUP as Supervisor

  Note over Op,DB: Pré-requisito: cliente e emissoras cadastrados
  Op->>FE: Envia o áudio do material
  FE->>API: POST /materials (arquivo, cliente, tipo, título)
  API->>API: Valida a extensão e grava o arquivo-mestre
  API->>DB: Cria o material (fingerprint pendente)
  API->>N: Publica fingerprint.generate
  N->>FP: Entrega o pedido
  FP->>FP: Gera 5 variantes de simulação de broadcast e os hashes
  FP->>DB: Grava os hashes e marca o material como pronto
  FP->>N: Publica index.reload
  N->>IDX: Recarrega o índice a quente

  Note over Op,DB: Etapa 1: dados básicos
  Op->>FE: Nome, cliente, data de início e fim
  FE->>API: POST /campaigns
  API->>DB: Grava a campanha (estado programada)

  Note over Op,DB: Etapa 2: emissoras
  Op->>FE: Marca as emissoras-alvo
  FE->>API: PUT /campaigns/{id}/stations
  API->>DB: Grava as emissoras da campanha

  Note over Op,API: Etapa 3: conexão (diagnóstico, não bloqueia)
  Op->>FE: Testa cada stream
  FE->>API: POST /stations/{id}/connection-test
  API-->>FE: Resultado do ping, do stream e do worker efêmero
  opt Stream com problema
    FE->>API: PATCH /stations/{id}/stream-url
    API->>DB: Atualiza só a URL
  end

  Note over Op,DB: Etapa 4: materiais (opcional)
  Op->>FE: Vincula materiais da biblioteca do cliente
  FE->>API: POST /campaigns/{id}/materials
  API->>DB: Cria os vínculos (todas as emissoras por padrão)

  Note over Op,DB: Etapa 5: distribuição
  Op->>FE: Define inserções por dia, dias da semana e faixas
  FE->>API: POST /campaigns/{id}/distribution-rules
  API->>DB: Grava as regras por tipo de material
  opt Exceção em uma data
    FE->>API: PUT /campaigns/{id}/distribution-overrides
    API->>DB: Grava o override da célula
  end

  Note over Op,DB: Etapa 6: preços
  Op->>FE: Valor por emissora e CPM fixo opcional
  FE->>API: PUT /campaigns/{id}/pricing/{stationID}
  API->>DB: Grava o preço por emissora
  Op->>FE: Concluir campanha

  Note over SUP,DB: Depois, sem intervenção humana
  loop A cada 60 segundos
    SUP->>DB: Promove campanhas cujo início chegou (programada para ativa)
  end
  SUP->>SUP: Sobe um worker de captura por emissora da campanha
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

```mermaid
sequenceDiagram
  autonumber
  participant R as Emissora
  participant W as Worker de captura
  participant M as Motor de matching
  participant IDX as Índice em memória
  participant N as NATS
  participant S as Supervisor
  participant E as Serviço de evidência
  participant A as Auditoria
  participant S3 as MinIO (S3)
  participant DB as PostgreSQL
  participant C as Categorizador
  participant WH as Webhooks
  actor U as Usuário
  participant FE as Frontend

  R->>W: Áudio contínuo do stream
  W->>W: ffmpeg grava segmentos AAC em disco e PCM 16 kHz no anel de 35 s
  loop A cada 2 s
    W->>M: Janela de 4 s de PCM
    M->>M: Filtro, STFT, picos e hashes
    M->>IDX: Busca os hashes no índice
    IDX-->>M: Votos por material e deslocamento
    M->>M: Histograma de deltas e pontuação única
  end
  M->>M: Máquina de estados: pontuação sustentada e cobertura temporal mínima
  M->>N: Publica detections.pending
  M->>M: Cooldown (duração do comercial mais 5 s)
  N->>S: Entrega a detecção pendente
  S->>S: Desambiguação (janela de 60 s, o corte mais longo prevalece)
  S->>N: Publica detections.confirmed
  N->>E: Entrega a detecção confirmada
  E->>DB: Insere a detecção (evidência pendente) e a projeção por campanha
  E->>E: Aguarda o pós-roll e recorta 60 s antes e depois dos segmentos
  E->>A: Re-fingerprint do clipe contra o mestre
  alt Clipe contém o comercial
    A-->>E: Aprovado
    E->>S3: Envia o clipe em m4a
    E->>DB: Evidência disponível
    DB->>C: Fechamento da célula-dia pela cota
    C->>DB: Categoria: in_slot, out_slot, out_date ou bonus
    N->>WH: detections.confirmed
    WH->>DB: Enfileira o webhook na outbox
  else Clipe não contém o comercial
    A-->>E: Rejeitado
    E->>DB: Evidência marcada como audit_rejected (fora de todas as contagens)
  end
  U->>FE: Abre a grade, o detalhe ou o relatório
  FE->>DB: Leitura pelo filtro canônico (aprovada, não retratada, não ignorada)
  FE-->>U: Contagens, evidência em áudio e indicadores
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
sequenceDiagram
  autonumber
  actor Cli as Cliente
  participant FE as Frontend
  participant API as API (Go)
  participant AUTH as Autenticação
  participant DB as PostgreSQL
  participant S3 as MinIO (S3)

  Cli->>FE: Entra com e-mail e senha
  FE->>API: POST /auth/login
  API-->>FE: JWT com papel viewer e o escopo de cliente
  Cli->>FE: Abre Indicadores e escolhe campanhas e período
  FE->>API: GET /insights
  API->>AUTH: Valida o token e aplica o escopo do cliente
  AUTH-->>API: Escopo travado nas campanhas do próprio cliente
  API->>DB: Consulta com o filtro canônico (in_slot + bonus)
  DB-->>API: KPIs, séries e participação por emissora
  API-->>FE: Impactos, investimento, CPM e gráficos
  Cli->>FE: Exporta o resumo em PNG ou PDF
  FE->>FE: Gera o arquivo no navegador

  Cli->>FE: Abre o Relatório Data e Hora
  FE->>API: GET /detections
  API-->>FE: Uma linha por tocada, com o player da evidência
  Cli->>FE: Ouve uma evidência
  FE->>API: GET /detections/{id}/evidence
  API->>AUTH: Confere que a veiculação pertence ao cliente
  API->>S3: Lê o clipe
  S3-->>API: Áudio
  API-->>FE: Stream de áudio (proxy autenticado)
  Cli->>FE: Baixa o CSV consolidado
  FE->>API: GET /reports/campaigns/{id}/consolidated.csv
  API-->>FE: CSV
```

Pontos importantes:

- O escopo do cliente é aplicado **no servidor**. Mesmo que o cliente edite a URL, uma campanha de outro cliente é negada. Token de cliente sem vínculo válido recebe resposta vazia, nunca acesso total.
- **Impactos** têm uma única definição em todo o produto: `PMM × (in_slot + bonus)`. Um número diferente entre duas telas é considerado defeito.
- Os relatórios CSV e PDF usam o mesmo conjunto de dados das telas.

### C2. O administrador publica o pós-venda e o cliente abre pelo link

```mermaid
sequenceDiagram
  autonumber
  actor Adm as Administrador
  participant FE as Frontend
  participant API as API (Go)
  participant DB as PostgreSQL
  participant S3 as MinIO (S3)
  participant SMTP as Servidor SMTP
  actor Cli as Destinatário

  Adm->>FE: Escolhe cliente, campanhas e período (passo 1)
  FE->>API: POST /post-sale/reports
  API->>DB: Cria o relatório em rascunho
  Adm->>FE: Edita texto, valores e linhas de checking (passo 2)
  FE->>API: PATCH /post-sale/reports/{id}
  Adm->>FE: Revisa o documento (passo 3)
  FE->>API: GET /post-sale/reports/{id}/preview
  API->>DB: Calcula os KPIs com a mesma base do /insights
  API-->>FE: Documento de pré-visualização

  Adm->>FE: Clica em Enviar pós-venda
  FE->>FE: Renderiza o mapa e os gráficos fora da tela e gera 2 PNGs por campanha
  FE->>API: POST /post-sale/reports/{id}/assets
  FE->>API: POST /post-sale/reports/{id}/publish
  API->>API: Gera os CSVs do período e monta o pacote .zip
  API->>S3: Sobe mapa, indicadores e relatórios
  alt Falha ao subir os artefatos
    S3-->>API: Erro
    API-->>FE: Aborta, o relatório continua em rascunho e nenhum e-mail sai
  else Artefatos no ar
    API->>DB: Recalcula os KPIs e congela o documento (status enviado)
    API->>DB: Cria um destinatário e um token por usuário ativo do cliente
    API->>SMTP: Envia um e-mail por destinatário, com o link pessoal
  end

  Cli->>FE: Abre /pos-venda/{token} (sem login)
  FE->>API: GET /public/post-sale/{token}
  API->>DB: Resolve o token e lê o documento congelado
  alt Token inexistente ou revogado
    API-->>FE: 404
  else Token válido
    API-->>FE: Documento congelado
    Cli->>FE: Baixa o pacote de relatórios
    FE->>API: GET /public/post-sale/{token}/campaigns/{cid}/bundle.zip
    API->>S3: Lê o .zip
    API-->>FE: Arquivo
  end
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
sequenceDiagram
  autonumber
  actor Adm as Administrador
  participant FE as Frontend
  participant API as API (Go)
  participant DB as PostgreSQL
  participant MGR as Gerenciador de gravação
  participant FF as ffmpeg dedicado
  participant S3 as MinIO (S3)

  Adm->>FE: Escolhe emissora, dia, início e fim
  FE->>API: POST /recordings
  API->>DB: Grava a gravação (status programada)
  loop A cada 15 s
    MGR->>DB: Procura gravações que começam em até 20 s
  end
  MGR->>FF: Inicia a captura (pedaços de 1 minuto)
  MGR->>DB: Status gravando
  FF->>FF: Grava pedaços em disco, alinhados ao relógio
  Note over MGR,FF: No fim da janela
  MGR->>DB: Status processando
  MGR->>MGR: Apara, junta e converte para m4a, e confere
  MGR->>S3: Sobe o arquivo final
  MGR->>DB: Conclui e registra os buracos de captura
  Note over DB: Status concluida, ou parcial se houver buraco de 30 s ou mais

  Adm->>FE: Abre o editor de trechos
  FE->>API: GET /recordings/{id}/peaks
  API-->>FE: Forma de onda reduzida (calculada no servidor)
  Adm->>FE: Marca um ou mais trechos
  FE->>API: POST /recordings/{id}/clips
  API->>FF: Corta os trechos com ffmpeg
  API-->>FE: MP3 (um trecho) ou .zip (vários)
```

Pontos importantes:

- A gravação é **isolada da detecção**: não usa supervisor, índice nem altera o monitoramento da emissora.
- **Buraco não vira silêncio.** A lista de buracos é o que mantém a prova honesta. O status é decidido por ela: buracos de 30 s ou mais tornam a gravação `parcial`.
- Os pedaços só são apagados depois que o banco confirma a conclusão. Falha antes disso repete a finalização.
- O áudio fica 15 dias. Uma rotina horária apaga o arquivo e marca a gravação como `expirada`, mantendo a linha como histórico.
- O corte e a forma de onda são feitos no **servidor**, porque 6 horas de áudio não cabem decodificadas no navegador.
- O deploy do backend **aborta** se houver gravação em curso ou prestes a começar (ver [Deploy](Deploy)).
