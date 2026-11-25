# User Stories e Casos de Uso

## Papéis

| Papel | No sistema | Descrição |
|---|---|---|
| **Operador** | `admin` (e `operator` no backend) | Equipe interna de checking e mídia. Usa o sistema o dia todo. |
| **Cliente** | `viewer` | Anunciante ou agência. Consulta os próprios dados, sem editar nada. |
| **Integrador** | chave de API | Sistema externo que lê veiculações e recebe webhooks. |
| **Sistema** | processos internos | Captura, detecção, evidência e jobs. Age sem intervenção humana. |

### Personas

- **Ana, líder de Customer Success (operador).** Precisa garantir que os materiais dos clientes foram entregues e que veicularam dentro do período certo. Quer detectar déficit a tempo de cobrar reposição da emissora.
- **Renata, gestora de mídia em agência (cliente).** Precisa prestar contas todo mês. Quer exportar relatórios por campanha com data, hora, emissora e prova de áudio.
- **Eduardo, diretor de marketing de um anunciante regional (cliente).** Não é técnico. Quer abrir o portal e responder em menos de um minuto: "meu comercial tocou hoje? Em quais rádios? Posso ouvir?".

---

## Diagrama de casos de uso

```mermaid
flowchart LR
  OP(["Operador<br/>(equipe interna)"])
  CL(["Cliente / agência<br/>(viewer)"])
  INT(["Sistema integrador"])
  SYS(["Sistema<br/>(automático)"])

  subgraph GOP["Operação"]
    direction TB
    UC1(["UC01 Cadastrar emissora e cliente"])
    UC2(["UC02 Enviar material de áudio"])
    UC3(["UC03 Criar campanha pelo assistente"])
    UC6(["UC06 Registrar veiculação manual em lote"])
    UC8(["UC08 Operar a saúde do sistema"])
    UC9(["UC09 Administrar usuários e permissões"])
    UC10(["UC10 Publicar pós-venda"])
    UC11(["UC11 Programar e editar gravação"])
  end

  subgraph GCON["Consulta e comprovação"]
    direction TB
    UC5(["UC05 Consultar grade e evidência"])
    UC7(["UC07 Ver indicadores, mapa e relatórios"])
    UC12(["UC12 Abrir o pós-venda pelo link"])
  end

  subgraph GAUT["Autônomos e integração"]
    direction TB
    UC4(["UC04 Detectar veiculações 24/7"])
    UC13(["UC13 Ler API e receber webhooks"])
  end

  OP --> GOP
  OP --> GCON
  CL --> UC5
  CL --> UC7
  CL --> UC12
  SYS --> UC4
  INT --> UC13
```

| Caso de uso | Ator | Resumo |
|---|---|---|
| UC01 | Operador | Cadastra emissora (com teste de conexão do stream) e cliente. |
| UC02 | Operador | Envia o áudio do comercial; o fingerprint é gerado sozinho. |
| UC03 | Operador | Monta a campanha em 6 etapas: dados, emissoras, conexão, materiais, distribuição e preços. |
| UC04 | Sistema | Monitora as emissoras-alvo e detecta veiculações. |
| UC05 | Operador, Cliente | Consulta a grade plano × executado e abre a evidência de cada inserção. |
| UC06 | Operador | Registra veiculações manuais em lote com comprovante em PDF. |
| UC07 | Operador, Cliente | Indicadores, mapa ao vivo, relatórios CSV e PDF. |
| UC08 | Operador | Acompanha streams, workers, falhas do dia e monitoramento da API. |
| UC09 | Operador | Cria usuários, define papéis e bloqueia acessos abusivos. |
| UC10 | Operador | Monta e envia o relatório de fechamento. |
| UC11 | Operador | Agenda a gravação de um trecho e exporta os trechos desejados. |
| UC12 | Cliente | Abre o documento de pós-venda pelo link pessoal recebido por e-mail. |
| UC13 | Integrador | Consulta veiculações com chave de API e recebe webhooks assinados. |

---

## User stories do operador

Formato: **Como** papel, **quero** ação, **para** benefício. Cada história traz critérios de aceite verificáveis.

### Catálogo

**US-01. Cadastrar emissora com teste de conexão**
Como operador, quero cadastrar uma emissora e testar o stream antes de salvar, para não monitorar uma URL morta.
- Dado um stream válido, o teste de conexão informa sucesso.
- Dado um stream inacessível, o teste informa a falha e o motivo.
- A emissora salva aparece no catálogo e pode ser escolhida em campanhas.

**US-02. Corrigir o endereço do stream de uma emissora**
Como operador, quero trocar a URL do stream pela própria tela, para recuperar uma emissora sem esperar um deploy.
- A troca é testada pelo mesmo teste de conexão.
- O worker da emissora passa a usar a URL nova sozinho, sem reinício manual.

**US-03. Cadastrar e desativar clientes**
Como operador, quero cadastrar um cliente e poder desativá-lo, para encerrar o acesso sem perder o histórico.
- Cliente desativado não consegue entrar, e seus webhooks ficam suspensos.
- Todo o histórico de campanhas e veiculações continua consultável.
- A exclusão definitiva é recusada enquanto houver vínculos.

**US-04. Enviar o áudio de um comercial**
Como operador, quero enviar o áudio de um comercial para a biblioteca do cliente, para que o sistema passe a reconhecê-lo.
- Aceita os formatos `.wav`, `.mp3`, `.m4a`, `.aac` e `.mpeg`. Qualquer outra extensão é recusada.
- O fingerprint é gerado automaticamente e o material fica pronto para detecção sem reinício de serviço.
- Se a geração falhar, o material é sinalizado e uma fila de reconciliação tenta de novo.

**US-05. Ser avisado de material duplicado**
Como operador, quero ser avisado quando um material novo é muito parecido com outro do mesmo cliente, para evitar versões repetidas.
- O aviso destaca os trechos sobrepostos.
- Enviar o mesmo arquivo de novo reaproveita o material existente.

### Campanhas

**US-06. Criar uma campanha pelo assistente**
Como operador, quero criar a campanha em etapas guiadas, para não esquecer nenhuma configuração.
- O assistente tem 6 etapas e valida cada uma antes de avançar.
- O cliente não pode ser trocado depois que a campanha é criada.
- A etapa de materiais é opcional: dá para planejar antes de o áudio chegar.

**US-07. Definir o plano de veiculação**
Como operador, quero definir quantas inserções por dia, em quais dias e faixas horárias, para cada tipo de material e emissora.
- Posso abrir uma exceção para uma data específica (override).
- Posso restringir uma regra a materiais específicos.
- A tolerância de ±15 minutos na faixa horária é aplicada na classificação.

**US-08. Definir preços e público-alvo**
Como operador, quero informar o valor por emissora, o CPM fixo opcional e o público-alvo por cliente e emissora, para calcular investimento e CPM.
- Precificação consolidada exige valor de contrato por emissora.
- Precificação por inserção exige valor unitário por tipo.
- Emissora sem público-alvo cadastrado fica fora do total de impactos-alvo.

**US-09. Deixar a campanha seguir sozinha o ciclo de vida**
Como operador, quero que a campanha ative e conclua conforme as datas, para não precisar mexer em estado.
- Na data de início, a campanha passa a ativa e os workers sobem.
- Depois da data final, passa a concluída.
- Posso cancelar manualmente, e a campanha cancelada some dos seletores, mas continua no histórico, marcada.

### Acompanhamento

**US-10. Ver o plano contra o executado**
Como operador, quero ver a grade emissora × material × dia, para encontrar rapidamente onde há déficit.
- A grade mostra esperado, dentro da faixa, fora da faixa, fora da data, bônus e faltas.
- Clicar em um dia abre o detalhe com o plano do dia e as tocadas.

**US-11. Ouvir e auditar a prova**
Como operador, quero ouvir a evidência de uma veiculação e ver os indicadores da detecção, para responder a qualquer questionamento com prova.
- O player toca 60 s antes, o comercial e 60 s depois, e o arquivo pode ser baixado.
- A tela mostra confiança e cobertura da detecção.
- Posso desconsiderar uma veiculação indevida, e a ação é reversível e registrada.

**US-12. Registrar veiculações manuais em lote**
Como operador, quero registrar veiculações que o sistema não captou, anexando o comprovante da emissora, para fechar o plano de um dia com stream fora do ar.
- Um PDF de comprovante pode gerar várias veiculações, de materiais diferentes.
- As manuais entram na grade e nas contagens como as automáticas.

**US-13. Saber quais emissoras falharam hoje**
Como operador, quero ver as emissoras com falha no dia e as campanhas afetadas, para cobrar reposição.
- A lista mostra quedas e déficit por emissora e por campanha.
- O déficit separa "não tocou" de "tocou fora do horário".
- Existe um resumo diário na primeira entrada do dia e e-mails diários configuráveis.

**US-14. Acompanhar a saúde do sistema**
Como operador, quero uma visão geral de banco, mensageria, armazenamento, workers e streams, para diagnosticar rápido.
- A tela de visão geral indica o que está fora do ar.
- A tela de operações mostra bytes recebidos, reconexões e reinícios por emissora.

### Administração e fechamento

**US-15. Gerenciar usuários**
Como administrador, quero criar usuários, definir o papel e vincular clientes, para dar a cada pessoa só o acesso de que precisa.
- Usuário cliente é sempre vinculado a pelo menos um cliente.
- Posso redefinir a senha e bloquear um usuário ou um IP.
- Ao criar, posso enviar um e-mail de boas-vindas com link de onboarding.

**US-16. Publicar o pós-venda**
Como administrador, quero montar o fechamento de uma campanha e enviá-lo ao cliente, para substituir o relatório montado à mão.
- O documento traz valor entregue, impactos, CPM, bonificação, mapa e *checking* por emissora.
- Publicar sobe os artefatos antes de qualquer e-mail: se o armazenamento falhar, nada é enviado.
- O que foi aprovado no preview é exatamente o que o cliente lê, hoje e depois.
- Posso reenviar e revogar o link de cada destinatário.

**US-17. Programar uma gravação**
Como administrador, quero agendar a gravação de um trecho do stream, para ter prova de um conteúdo que o sistema não guarda por padrão.
- O áudio fica guardado por 15 dias.
- Buracos na captura são listados, e o status distingue gravação completa de parcial.

**US-18. Exportar só os trechos que interessam**
Como administrador, quero marcar trechos na forma de onda e exportá-los em MP3, para enviar só o necessário.
- Exporto um trecho ou todos num `.zip`.
- A gravação original não é alterada.

---

## User stories do cliente (viewer)

**US-19. Descobrir se meu comercial tocou**
Como cliente, quero abrir o portal e ver se meu comercial tocou hoje e em quais rádios, para não depender de relatório mensal.
- Depois do login, o Dashboard mostra minhas campanhas em atividade.
- Em Veiculações, a grade mostra esperado e executado por emissora e por dia.
- Chego à primeira resposta em menos de 30 segundos, sem treinamento.

**US-20. Ouvir a prova**
Como cliente, quero ouvir e baixar o áudio de uma veiculação, para conferir que o meu comercial realmente foi ao ar.
- O player e o download estão no detalhe da veiculação.
- Só vejo evidências das minhas campanhas.

**US-21. Exportar relatórios**
Como cliente, quero exportar relatórios por campanha em CSV e PDF, para prestar contas ao anunciante.
- O relatório traz data, hora, emissora e material de cada inserção.
- Posso selecionar várias campanhas de um mesmo cliente no Relatório Data e Hora.

**US-22. Ver indicadores**
Como cliente, quero ver impactos, CPM e participação por emissora, e exportar em PNG ou PDF, para repassar à diretoria.
- Os indicadores respeitam o período e as campanhas escolhidas.
- Os números são os mesmos de qualquer outra tela e relatório.

**US-23. Acompanhar no mapa**
Como cliente, quero ver no mapa as emissoras da minha campanha e as veiculações chegando, para sentir a campanha no ar.
- O mapa mostra a cobertura e as cidades no alcance de cada emissora.
- O feed lista as últimas veiculações, com o nome da campanha quando há mais de uma.

**US-24. Receber o pós-venda sem criar conta**
Como cliente, quero abrir o fechamento da campanha por um link recebido por e-mail, para ver o resultado sem precisar de login.
- O link é pessoal, abre direto no documento e permite baixar os relatórios.
- Link revogado ou inexistente responde "não encontrado".

**US-25. Não ver dados de outros clientes**
Como cliente, quero ter a certeza de que só vejo o que é meu, para confiar no sistema.
- Tentativa de acessar campanha ou evidência de outro cliente é negada no servidor.
- Token de cliente sem vínculo válido recebe respostas vazias, nunca acesso total.

---

## User stories do integrador e do sistema

**US-26. Ler veiculações por API**
Como integrador, quero consultar as veiculações do meu cliente com uma chave de API, para alimentar outro sistema.
- A chave é de um único cliente e só devolve os dados dele.
- Há limite de requisições por chave (padrão de 60 por minuto).
- A chave é exibida uma única vez na criação e pode ser revogada.

**US-27. Receber webhooks assinados**
Como integrador, quero ser avisado a cada veiculação confirmada ou retratada, para reagir sem consultar a API o tempo todo.
- O corpo é assinado com HMAC para eu validar a origem.
- Falhas são reentregues automaticamente com recuo, e entregas mortas ficam registradas para reenvio manual.

**US-28. Capturar sem ficar de olho**
Como sistema, quero reconectar sozinho quando um stream cai e reiniciar workers estagnados, para perder o mínimo possível de captura.
- A reconexão usa recuo exponencial com jitter.
- Cada queda e retorno gera um evento de saúde.
- Emissoras que falham seguidamente passam a ser tentadas com espaçamento maior (circuit breaker).

**US-29. Não contar a mesma tocada duas vezes**
Como sistema, quero deduplicar cortes do mesmo comercial, para o cliente nunca ver a mesma inserção duas vezes.
- Quando cortes de 15 s e 30 s casam juntos, o mais longo prevalece.
- O corte mais curto é suprimido antes de publicar ou retratado depois.
