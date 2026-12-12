# Observability Engineering Skill

[![Version](https://img.shields.io/badge/version-3.0.0-38bdf8?style=flat-square)](./SKILL.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-22c55e?style=flat-square)](./LICENSE)
[![GitHub Pages](https://img.shields.io/badge/download-GitHub%20Pages-6366f1?style=flat-square)](https://kelvinsantosyz.github.io/Observability-engineering-skill/)
[![OpenTelemetry](https://img.shields.io/badge/standard-OpenTelemetry-f59e0b?style=flat-square)](https://opentelemetry.io/)

Agent skill (`observability-engineering`) que **analisa o código inteiro de qualquer software** e implementa, audita, integra ou valida observabilidade moderna com **OpenTelemetry**, **Wide Events**, **SLI/SLO**, **Grafana MCP** e **segurança OWASP** — entregando um mapa completo de tags com arquivo, linha, motivo e severidade.

> **Página oficial de download:** https://kelvinsantosyz.github.io/Observability-engineering-skill/

---

## Instalação rápida

### Opção 1 — Via CLI (`skills`)
```bash
npx skills add Kelvinsantosyz/Observability-engineering-skill
```

### Opção 2 — Download direto (`.zip` via GitHub Pages)
Instala no projeto atual (`.agents/skills/observability-engineering/`):
```bash
curl -fsSL https://kelvinsantosyz.github.io/Observability-engineering-skill/observability-engineering.zip -o skill.zip \
  && unzip -o skill.zip -d .agents/skills/observability-engineering \
  && rm skill.zip
```

Para instalar globalmente na máquina (`~/.agents/skills/observability-engineering/`), basta trocar o destino do `unzip`.

### Opção 3 — Clone manual
```bash
git clone https://github.com/Kelvinsantosyz/Observability-engineering-skill.git .agents/skills/observability-engineering
```

---

## Como a skill funciona

Antes de propor qualquer código, a skill faz uma **varredura completa do repositório** (manifestos, entrypoints, banco, filas, chamadas HTTP externas, blocos `catch`/`except`/`if err`, jornadas críticas e pontos com PII) e classifica o projeto em um ou mais perfis.

### 5 modos de operação

| Modo | O que entrega |
| :--- | :--- |
| **Implementar** | Entrega incremental em fatias verificáveis: SDK OTel + contexto nativo + 1 Wide Event (`main: true`) por unidade de trabalho + smoke test com JSON real antes de expandir. |
| **Auditar** | 5 testes de observabilidade real, auditoria técnica (cardinalidade, silos, erros silenciados), inventário de tabelas existentes, checklist OWASP Top 10 e plano em PRs pequenos. |
| **Integrar / Migrar** | Migração gradual preservando o que funciona: serviço piloto OTLP → Collector central (normalização + redação de PII) → substituição de agentes proprietários. |
| **Validar & SLOs** | SLIs *event-based* (sem health checks), alertas por Multi-Window Burn Rate, comparação canário vs. baseline e dashboards JSON validados com valores reais escapados. |
| **Arquitetura de dados** | Verificação de migrations/schemas existentes e checklist DDL estrito (`snake_case`, PKs, FKs explícitas, `TIMESTAMPTZ`, índices justificados e retenção). |

---

## Cobertura universal (10 perfis e 14 linguagens)

| Perfil | Unidade de trabalho (`main: true`) | Identificador estável |
| :--- | :--- | :--- |
| **API HTTP / gRPC** | Requisição | `http.route` / `rpc.method` |
| **Worker / Fila** | Mensagem | `messaging.destination.name` |
| **Batch / Cron** | Execução do job | `app.job.name` |
| **Serverless** | Invocação | `faas.name` + `faas.trigger` |
| **Frontend Web (RUM)** | Página / interação | `app.page.route` |
| **Mobile** | Tela / sessão | `app.screen.name` |
| **Desktop** | Ação / sessão | `app.action.name` |
| **CLI** | Execução do comando | `process.command` + `app.cli.subcommand` |
| **Embarcado / IoT** | Ciclo de leitura/envio | `device.id` (hash) + `app.cycle.name` |
| **Legado / Terceiros** | Coleta na borda | Receivers do Collector (`filelog`, `prometheus`, `sqlquery`) |

**SDKs e propagação de contexto mapeados para:** Node.js/TS, Browser, Go, Python, Java/Kotlin (JVM), .NET, Rust, PHP, Ruby, Elixir, Swift/iOS, Android, Flutter/React Native e C/C++.

---

## Stack por necessidade + Grafana MCP

A skill recomenda apenas os componentes que o projeto realmente precisa (com estimativa de RAM/CPU) e **sempre pergunta antes de baixar ou instalar qualquer coisa**:

> *"Quer que eu conecte o Grafana via MCP para criar os datasources, os dashboards e as tabelas e ligar o software à observabilidade?"*

Quando aceito, gera o provisionamento em **1 comando**:
- Detecção automática de porta ocupada (`3000` → `3001`)
- Credenciais locais em `.env.observability` (`chmod 0600`, fora do Git)
- Datasources e dashboards provisionados por arquivo com UIDs fixos e exemplars `trace_id` → Tempo
- Service Account (`Editor` para criar dashboards, `Viewer` para auditoria) com token de TTL salvo em `0600`
- Atualização segura de `~/.gemini/config/mcp_config.json` sem apagar outros servidores nem imprimir tokens

---

## Mapa de tags obrigatório

Em **Implementar** e **Auditar**, a resposta inclui uma tabela apontando cada tag/atributo inserido ou faltante, o local exato, o motivo e o grau de severidade:

| Severidade | Critério |
| :--- | :--- |
| **Crítico** | Sem ela um incidente em jornada crítica fica invisível, ou há risco de vazamento de PII/segredo. |
| **Alto** | Evento principal, propagação de contexto, chamadas a banco/fila/HTTP, `service.version` / `deploy.build_id`. |
| **Médio** | Atributos de negócio, `feature_flag.*`, contagens e detalhes de performance. |
| **Baixo** | Enriquecimento opcional, debug e conveniência visual em dashboards. |

---

## Exemplos de uso

- *"Analise este repositório e implemente observabilidade com OpenTelemetry e mapa de tags."*
- *"Audite a telemetria e segurança OWASP deste serviço antes de ir para produção."*
- *"Instrumente esta API Go e suba o monitoramento com Grafana MCP."*
- *"Adicione observabilidade a esta CLI em Rust com flush antes do exit."*

---

## Estrutura do repositório

```text
.
├── SKILL.md                              # Fluxo principal, descoberta, modos e mapa de tags
├── README.md                             # Documentação do repositório
├── LICENSE                               # Licença MIT
├── assets/
│   └── evals.json                        # 16 cenários de avaliação da skill
├── docs/
│   ├── .nojekyll                         # Desativa processamento Jekyll no GitHub Pages
│   ├── index.html                        # Página de download e instalação rápida
│   └── observability-engineering.zip     # Pacote pronto para download direto
├── .github/workflows/
│   └── pages.yml                         # Build e deploy automático no GitHub Pages
└── references/
    ├── audit-report-template.md          # Template de auditoria + mapa de tags
    ├── engineering-standards.md          # Regras de SDK, PII, cardinalidade e testes
    ├── foundations.md                    # Fundamentos de eventos amplos e armazenamento
    ├── grafana-mcp-provisioning.md       # Matriz de stack e provisionamento Grafana MCP
    ├── slo-sla-and-owasp.md              # SLIs, burn rate, dashboards e OWASP Top 10
    ├── software-profiles.md              # 10 perfis de software e SDKs para 14 linguagens
    └── stacks-and-schema.md              # Wide Event canônico e catálogo de atributos
```

---

## Licença

Distribuído sob a licença [MIT](./LICENSE).
