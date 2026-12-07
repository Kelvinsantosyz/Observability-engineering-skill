# Observability Engineering Skill (v3.0.0)

Agent skill (`observability-engineering`) para analisar o código inteiro de qualquer software e implementar, auditar, integrar ou validar observabilidade moderna com OpenTelemetry, Wide Events, SLI/SLO, Grafana MCP e segurança OWASP.

**Página de download (GitHub Pages):** https://kelvinsantosyz.github.io/Observability-engineering-skill/

## Capacidades

- **Análise completa do código + 10 perfis de software:** cobre API HTTP/gRPC, Worker/Fila, Batch/Cron, Serverless, Frontend Web (RUM), Mobile, Desktop, CLI, Embarcado/IoT e Legado/Terceiros.
- **14 linguagens com SDK e contexto:** Node/TS, Browser, Go, Python, Java/Kotlin, .NET, Rust, PHP, Ruby, Elixir, Swift, Android, Flutter/RN e C/C++.
- **Recomendação de stack por necessidade + Grafana MCP:** sugere apenas o necessário com estimativa de RAM/CPU e pergunta antes se você quer conectar ao Grafana via MCP (fluxo de 1 comando com detecção de porta ocupada, credenciais `0600` e provisionamento automático).
- **Mapa de tags obrigatório:** lista cada tag/atributo inserido ou faltante com `arquivo:linha`, tipo, motivo e severidade (`Crítico`, `Alto`, `Médio`, `Baixo`).
- **Auditoria completa + OWASP:** 5 testes de observabilidade real, auditoria técnica, inventário de tabelas existentes e segurança OWASP Top 10 aplicada à telemetria.
- **SLI, SLO, Error Budget e SLA:** eventos elegíveis/bons, alertas por Multi-Window Burn Rate e dashboards JSON para Grafana validados com valores reais.

## Instalação

Via CLI (`skills`):

```bash
npx skills add Kelvinsantosyz/Observability-engineering-skill
```

Via pacote `.zip` (GitHub Pages):

```bash
curl -fsSL https://kelvinsantosyz.github.io/Observability-engineering-skill/observability-engineering.zip -o skill.zip
unzip -o skill.zip -d .agents/skills/observability-engineering
```

Ou copiando manualmente para `.agents/skills/observability-engineering/` (projeto) ou `~/.agents/skills/observability-engineering/` (global).

## Estrutura

```text
.
├── SKILL.md
├── README.md
├── LICENSE
├── assets/
│   └── evals.json
├── docs/
│   └── index.html
├── .github/workflows/
│   └── pages.yml
└── references/
    ├── audit-report-template.md
    ├── engineering-standards.md
    ├── foundations.md
    ├── grafana-mcp-provisioning.md
    ├── slo-sla-and-owasp.md
    ├── software-profiles.md
    └── stacks-and-schema.md
```
