# Observability Engineering Skill

Agent skill (`observability-engineering-charity`) para implementar, auditar, integrar e validar observabilidade moderna baseada nos princípios de *Observability Engineering* (Charity Majors et al.).

## Capacidades

- **Descoberta automática:** detecta runtime, framework, bancos/ORMs, tabelas de telemetria/auditoria já existentes, stack de monitoramento atual, estado do Git e restrições de RAM/CPU antes de propor mudanças.
- **Implementação em fatias verificáveis:** OpenTelemetry + Wide Events (`main: true`), `exception.slug` estático, proteção contra PII e validação com amostra real de JSON antes de expandir.
- **Auditoria completa + OWASP:** 5 testes de observabilidade real, auditoria técnica (cardinalidade, silos, erros silenciados), verificação de tabelas existentes e auditoria de segurança OWASP Top 10 (A01, A02, A05, A06, A09) para ferramentas e pipelines de monitoramento.
- **SLI, SLO, Error Budget e SLA:** design de SLIs *event-based*, alertas por Multi-Window Burn Rate, margem entre SLO interno e SLA contratual, e geração de dashboards JSON para Grafana (com suporte opcional a `grafana/mcp-grafana`).
- **Arquitetura de dados:** verificação prévia de tabelas existentes e checklist DDL seguro com confirmação explícita antes de aplicar alterações.

## Instalação

Via CLI (`skills`):

```bash
npx skills add Kelvinsantosyz/Observability-engineering-skill
```

Ou copiando manualmente para o diretório de skills do seu projeto (`.agents/skills/observability-engineering-charity/`) ou global (`~/.agents/skills/observability-engineering-charity/`).

## Estrutura

```text
.
├── SKILL.md
├── README.md
├── LICENSE
├── assets/
│   └── evals.json
└── references/
    ├── foundations.md
    ├── slo-sla-and-owasp.md
    └── stacks-and-schema.md
```
