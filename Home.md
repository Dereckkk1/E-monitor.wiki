# E-monitor

**Sistema de monitoramento e comprovação de veiculação de comerciais em rádios AM/FM via streaming.**

Trabalho de Portfólio do curso de Engenharia de Software (Católica SC), linha de projeto **Web Apps**. Autor: Dereck Conink.

Sistema no ar: **https://e-monitor.online** (a API pública fica em `https://api.e-monitor.online`).

---

## O problema

Quem compra mídia em rádio não tem log de entrega. Para saber se o comercial foi ao ar, na emissora certa, no dia e na faixa contratados, alguém precisa ouvir a programação e guardar uma prova de áudio. Isso se chama *checking*.

O E-monitor faz esse trabalho de forma automática:

1. Conecta 24/7 aos streams públicos das emissoras.
2. Reconhece os comerciais cadastrados por **fingerprint acústico** (técnica da família do Shazam).
3. Grava a **evidência de áudio** de cada veiculação (60 s antes e 60 s depois) e **audita** o clipe contra o áudio-mestre antes de aceitá-lo.
4. Confronta o que foi veiculado com o **plano contratado** (emissora × material × dia × faixa horária).
5. Entrega tudo num portal web multiusuário, com API REST, webhooks, relatórios CSV/PDF e pós-venda.

O sistema nasceu de uma demanda real de uma empresa de mídia que queria internalizar um serviço de monitoramento antes terceirizado.

## Quem usa

| Papel | Quem é | O que faz |
|---|---|---|
| **Administrador / operador** | Equipe interna de checking e mídia | Cadastra emissoras, clientes, materiais e campanhas; acompanha a saúde das capturas; investiga falhas; publica o pós-venda |
| **Cliente / agência** (`viewer`) | Anunciante ou agência | Consulta apenas os próprios dados: grade de veiculações, evidências em áudio, indicadores e relatórios |
| **Sistema integrador** | Software de terceiros | Lê veiculações pela API REST (chave por cliente) e recebe webhooks assinados |

## Stack em uma olhada

| Camada | Tecnologia |
|---|---|
| Núcleo (API, captura, matching, evidência, jobs) | **Go 1.26**, roteador `chi`, um único binário |
| Pipeline de fingerprint | **Python 3.11** (numpy/scipy) |
| Captura e decodificação de áudio | **ffmpeg** como subprocesso por emissora |
| Banco de dados | **PostgreSQL 16** (tabelas de detecção particionadas por mês) |
| Mensageria interna | **NATS 2.10** |
| Armazenamento de evidências | **MinIO** (compatível com S3) |
| Frontend | **React 19 + Vite 8** (SPA), React Query, Recharts, d3-geo |
| Verificador neural (provisionado) | Serviço Python com embeddings CLAP |
| Observabilidade | **Prometheus, Grafana, Alertmanager, Jaeger (OpenTelemetry)** |
| Hospedagem | VM no **Google Cloud** com **Docker Compose**; frontend no **Cloudflare Pages**; acesso à API por **Cloudflare Tunnel** |
| Qualidade | Testes Go e Vitest, **GitHub Actions**, **SonarCloud** |

## Páginas desta Wiki

| Página | Conteúdo |
|---|---|
| [Requisitos Funcionais](Requisitos-Funcionais) | Lista numerada RF-01 a RF-37, com o ponto do código onde cada um vive, mais requisitos não funcionais e regras de negócio |
| [User Stories e Casos de Uso](User-Stories-e-Casos-de-Uso) | Histórias por papel com critérios de aceite e o diagrama de casos de uso |
| [Arquitetura C4](Arquitetura-C4) | Diagramas C4 em Mermaid: Contexto, Contêineres e Componentes da API |
| [Fluxos de Negócio](Fluxos-de-Negocio) | Quatro fluxos ponta a ponta com diagrama de sequência |
| [Deploy](Deploy) | Como o sistema sobe: local, frontend, backend e a trilha de segurança do deploy |
| [CI/CD](CI-CD) | Os três workflows do GitHub Actions e o modelo repositório privado, espelho público |
| [Qualidade e Testes](Qualidade-e-Testes) | SonarCloud, testes Go e frontend, TDD, como rodar |
| [Monitoramento](Monitoramento) | Prometheus, Grafana, Alertmanager e Jaeger, com métricas e alertas reais |

## Mapa rápido do repositório

```
workers/       API e motor de detecção (Go)
fingerprint/   Pipeline de fingerprint (Python)
clap-verifier/ Verificador neural (Python)
frontend/      Portal (React + Vite)
migrations/    Esquema do PostgreSQL (golang-migrate)
infra/         Docker Compose, Dockerfiles, Prometheus, Grafana, Alertmanager
scripts/       Deploy, simulador de rádio, scripts de CI
.github/       Workflows do GitHub Actions
```

## Convenções desta Wiki

- Todos os exemplos usam nomes fictícios: "Cliente Exemplo", "Rádio Exemplo FM", "Campanha Exemplo".
- Onde uma funcionalidade é parcial, a página diz isso de forma explícita.
- Os diagramas são Mermaid e o GitHub os renderiza direto na página.
