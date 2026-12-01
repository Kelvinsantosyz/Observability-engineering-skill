# Stacks, Wide Event Canônico e Catálogo de Atributos

## Stacks recomendadas

### Backend

| Perfil / cenário | Stack recomendada | Motivo |
| :--- | :--- | :--- |
| Produto / dev loop (SaaS) | OpenTelemetry + Honeycomb | Armazenamento colunar unificado, alta cardinalidade, consultas rápidas e BubbleUp. |
| Open source / self-hosted | OpenTelemetry + ClickHouse + HyperDX | Desempenho colunar, SQL e bom custo-benefício para Wide Events e traces. |
| Desenvolvimento local / agentes de IA | OpenTelemetry + DuckDB ou OTel Collector → Console/JSON | Baixo custo para validar instrumentação localmente. |
| Integração com stack existente | OpenTelemetry SDK + OTel Collector → Datadog, New Relic, Grafana (Tempo + Loki + Prometheus) ou Elastic | Usa OTLP e preserva portabilidade para a ferramenta já adotada. |

### Panorama de ferramentas por categoria

Use esta referência para recomendar ou integrar conforme o contexto da equipe (mantendo **OpenTelemetry** como camada de instrumentação portável):

1. **Open-Source e Auto-hospedados (Self-Hosted):**
   - **Stack Grafana (LGTM):** Prometheus ou Mimir (métricas), Loki (logs), Tempo (traces) e Grafana (visualização e alertas).
   - **SigNoz / Uptrace / Apache SkyWalking:** Alternativas open-source modernas que unificam APM, métricas, logs e traces com suporte nativo a OpenTelemetry.
   - **Elastic Stack (ELK):** Elasticsearch, Logstash e Kibana — referência para busca/análise de logs em grande volume e APM.
   - **VictoriaMetrics / Thanos / Cortex:** Escalabilidade de longo prazo e alta disponibilidade para métricas compatíveis com Prometheus.
   - **Jaeger / Zipkin:** Especializadas em *distributed tracing*.
   - **Zabbix / Nagios / Checkmk / Icinga:** Monitoramento tradicional de infraestrutura, redes, servidores e disponibilidade on-premises/híbrida.

2. **Plataformas SaaS Comerciais (All-in-One e especializadas):**
   - **Datadog / New Relic / Dynatrace / Splunk:** Plataformas corporativas completas (infra, APM, logs, RUM, SIEM e análise assistida por IA).
   - **Grafana Cloud:** Versão gerenciada da stack Grafana (métricas, logs, traces e k6).
   - **Honeycomb / Sentry:** Especializadas — Honeycomb para debugging de alta cardinalidade em sistemas distribuídos; Sentry para rastreamento de erros e performance de código.

3. **Nativos de Nuvem (Cloud-Native):**
   - **AWS CloudWatch**, **Azure Monitor** (inclui Application Insights) e **Google Cloud Observability** (antigo Stackdriver).

### Comparativo rápido por perfil de uso

| Perfil / Necessidade | Principais escolhas |
| :--- | :--- |
| Infraestrutura tradicional e redes | Zabbix, Checkmk, Nagios |
| Contêineres e microsserviços (Open-Source) | Stack Grafana (Prometheus, Loki, Tempo), SigNoz |
| Observabilidade corporativa completa (SaaS) | Datadog, Dynatrace, New Relic |
| Análise pesada de logs e segurança | Elastic Stack (ELK), Splunk |
| Monitoramento de erros em aplicações | Sentry, Bugsnag, Rollbar |

### Regras práticas para Prometheus + Grafana (SLOs + Exemplars)

Ao usar Prometheus + Grafana para SLOs de experiência do usuário:

- **Labels permitidos (baixa cardinalidade):** restrinja labels de métricas a dimensões limitadas como `service`, `http_route` (template da rota, nunca o path bruto), `status_class` (`2xx`/`4xx`/`5xx`) e `service_version`.
- **Labels proibidos em métricas:** nunca coloque `user.id`, `trace.trace_id`, `request.id`, `deploy.build_id` de alta rotatividade ou `url.path` com IDs em labels de métricas — eles causam explosão de séries temporais no TSDB.
- **Exemplars para alta cardinalidade:** habilite **Exemplars** (`trace_id`) nos histogramas/contadores de SLI e configure o datasource do Prometheus no Grafana com link para Tempo/Loki, permitindo saltar de um alerta de *burn rate* para o trace ou Wide Event completo.
- **Orçamento enxuto / self-hosted:** para serviços leves (ex.: binário único com limite de 256–512 MiB de RAM), mantenha a stack de observabilidade em `profiles: ["observability"]` opcional, defina `mem_limit` explícito e retenção curta (ex.: 24h–7d) para não competir com a aplicação.

### Integração opcional com Grafana via MCP

Quando o ambiente tiver o servidor MCP oficial do Grafana (`grafana/mcp-grafana`) conectado, use-o de forma **opcional** para fechar o ciclo de validação sem sair do editor:

1. **Verifique primeiro na sessão:** cheque se as ferramentas MCP do Grafana já estão disponíveis; se estiverem, consulte dashboards, alertas e datasources diretamente para validar hipóteses.
2. **Se não estiverem ativas, detecte o runtime local:** verifique se há `mcp-grafana` (binário Go), `docker` ou `uvx` disponível para indicar o comando exato no `mcp_config.json` (compatível via `stdio` com Antigravity, Claude Code, Codex CLI e Cursor).
   - **Variáveis de ambiente:** `GRAFANA_URL` (ex.: `http://localhost:3000` ou URL do Grafana Cloud) e `GRAFANA_SERVICE_ACCOUNT_TOKEN` (token de Service Account com escopo mínimo, preferencialmente somente leitura para auditoria/validação).
   - **Formas de execução local:** binário Go (`go install github.com/grafana/mcp-grafana/cmd/mcp-grafana@latest` → `mcp-grafana`), `uvx mcp-grafana` ou container (`mcp/grafana -t stdio`).
3. **Valide a conectividade sem simular sucesso:** entregue o comando de verificação antes de assumir conexão ativa:
   - `curl -sS -H "Authorization: Bearer $GRAFANA_SERVICE_ACCOUNT_TOKEN" "$GRAFANA_URL/api/health"`

- **Exemplo de configuração (`mcp_config.json`):**

```json
{
  "mcpServers": {
    "grafana": {
      "command": "mcp-grafana",
      "env": {
        "GRAFANA_URL": "http://localhost:3000",
        "GRAFANA_SERVICE_ACCOUNT_TOKEN": "<seu-token>"
      }
    }
  }
}
```

- **Regra de uso:** se o MCP do Grafana não estiver disponível ou autenticado, não bloqueie o fluxo — gere as queries (PromQL, LogQL, TraceQL) e os painéis em JSON/YAML para o usuário aplicar manualmente.

### Instrumentação

Use OpenTelemetry como padrão para portabilidade; não instale agentes proprietários como primeira escolha.

- **Node.js / TypeScript:** `@opentelemetry/sdk-node`, `@opentelemetry/auto-instrumentations-node`, `@opentelemetry/exporter-trace-otlp-http` e `pino` se houver logs canônicos.
- **Go:** `go.opentelemetry.io/otel`, `go.opentelemetry.io/otel/sdk`, `go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp` e `log/slog`.
- **Python:** `opentelemetry-distro`, `opentelemetry-exporter-otlp`, `opentelemetry-instrumentation` e `structlog`.
- **Pipeline de produção (opcional):** OpenTelemetry Collector (`otel/opentelemetry-collector-contrib`) para batching, redação de PII e roteamento.

## Wide Event canônico

Use como referência um evento principal com contexto suficiente para investigação:

```json
{
  "timestamp": "2024-11-14T14:23:01.042Z",
  "main": true,
  "duration_ms": 142,
  "service.name": "checkout-api",
  "service.environment": "production",
  "service.version": "v123",
  "deploy.build_id": "b_4471",
  "trace.trace_id": "7f3a9c",
  "trace.span_id": "1a2b3c",
  "http.request.method": "POST",
  "http.route": "/api/checkout",
  "http.response.status_code": 200,
  "http.response.body_size": 4218,
  "user.id": "u_8821",
  "user.type": "enterprise",
  "user.org.id": "org_278",
  "feature_flag.new_checkout": true,
  "cache.session_info": true,
  "stats.db_query_count": 4,
  "stats.db_query_duration_ms": 89,
  "auth.duration_ms": 12,
  "error": false,
  "exception.slug": null
}
```

## Catálogo de atributos

Use nomes consistentes ao instrumentar ou auditar:

- **Serviço e infra:** `service.name`, `service.environment`, `service.team`, `service.slack_channel`, `instance.id`, `instance.type`, `instance.cpu_count`, `instance.memory_mb`, `cloud.region`, `cloud.availability_zone`.
- **Build e deploy:** `service.version`, `service.build.id`, `service.build.git_hash`, `service.build.deployment.trigger`, `service.build.deployment.age_minutes`.
- **Feature flags:** `feature_flag.<nome>` (`true`/`false`).
- **HTTP e rotas:** `http.request.method`, `http.route`, `url.path`, `http.request.id`, `http.response.status_code`, `http.request.body_size`, `http.response.body_size`, `user_agent.device`, `user_agent.OS`, `user_agent.browser`, `user_agent.service`.
- **Tempos e resumos assíncronos:** `auth.duration_ms`, `payload_parse.duration_ms`, `stats.db_query_count`, `stats.db_query_duration_ms`, `stats.cache_query_count`, `stats.http_requests_count`.
- **Erros:** `error` (`true`/`false`), `exception.type`, `exception.message`, `exception.stacktrace`, `exception.expected`, `exception.slug`.
- **Usuário e negócio:** `user.id`, `user.type` (`free`, `pro`, `enterprise`), `user.auth_method`, `user.team.id`, `user.org.id`, `ratelimit.limit`, `ratelimit.remaining`, `cache.<recurso>`, `localization.country`, `localization.currency`.
- **Operacional e filtragem:** `main` (`true`), `uptime_sec`, `uptime_sec_log_10`, `metrics.memory_mb`, `metrics.cpu_load`, `metrics.gc_pause_time_ms`, `metrics.event_loop_latency_ms`.
