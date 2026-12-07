# Stacks, Wide Event Canônico e Catálogo de Atributos

> Ferramentas e versões mudam. Trate as listas abaixo como ponto de partida e confirme a versão e o estado atual do projeto antes de recomendar.

## Como escolher a stack

Decida por perfil, não por marca. Mantenha **OpenTelemetry** como camada de instrumentação portável.

| Perfil / cenário | Stack candidata | Motivo |
| :--- | :--- | :--- |
| Produto SaaS, foco em depuração | OpenTelemetry + backend colunar gerenciado (ex.: Honeycomb) | Alta cardinalidade e consultas ad-hoc rápidas. |
| Open source / self-hosted | OpenTelemetry + ClickHouse + UI (ex.: HyperDX, SigNoz) | SQL, desempenho colunar, bom custo para Wide Events e traces. |
| Desenvolvimento local / agentes de IA | OpenTelemetry + DuckDB, ou Collector → console/JSON | Baixo custo para validar instrumentação. |
| Stack existente | OTel SDK + Collector → Datadog, New Relic, Grafana (Tempo + Loki + Prometheus) ou Elastic | Reusa OTLP e preserva a ferramenta já adotada. |
| Infraestrutura tradicional e redes | Zabbix, Checkmk, Nagios | Foco em host/rede, não em código próprio. |
| Nuvem nativa | CloudWatch, Azure Monitor, Google Cloud Observability | Integração direta com o provedor. |

Para serviços de terceiros e infraestrutura gerenciada, use as métricas e logs que o fornecedor expõe. Para código próprio, prefira eventos amplos e traces.

## Regras para Prometheus + Grafana (SLOs + Exemplars)

Atributos OpenTelemetry usam ponto (`http.route`); em Prometheus viram `_` (`http_route`).

- **Labels permitidos (baixa cardinalidade):** `service`, `http_route` (template, nunca o path bruto), `status_class` (`2xx`/`4xx`/`5xx`), `service_version`.
- **Labels proibidos:** `user.id`, `trace.trace_id`, `http.request.id`, `deploy.build_id` de alta rotatividade, `url.path` com IDs. Causam explosão de séries.
- **Exemplars:** habilite `trace_id` nos histogramas de SLI e ligue o datasource do Prometheus ao Tempo/Loki para saltar de um alerta de burn rate ao trace ou evento.
- **Orçamento enxuto:** em serviços leves (ex.: binário único com 256–512 MiB), mantenha a observabilidade em `profiles: ["observability"]` opcional, com `mem_limit` e retenção curta (24h–7d).

## Integração com Grafana via MCP

Matriz de stack por necessidade, fluxo de provisionamento em 1 comando e conexão MCP em [grafana-mcp-provisioning.md](grafana-mcp-provisioning.md).

## Instrumentação

OpenTelemetry é o padrão; não instale agentes proprietários como primeira escolha. Pacotes, mecanismo de contexto e log estruturado por linguagem (Node, Browser, Go, Python, JVM, .NET, Rust, PHP, Ruby, Elixir, Swift, Android, C/C++) em [software-profiles.md](software-profiles.md). Siga [engineering-standards.md](engineering-standards.md).

## Wide Event canônico

Um evento principal por requisição/job. Valores abaixo são exemplos.

```json
{
  "timestamp": "2026-01-15T14:23:01.042Z",
  "schema.version": "1",
  "main": true,
  "duration_ms": 142,
  "service.name": "checkout-api",
  "deployment.environment.name": "production",
  "service.version": "v123",
  "deploy.build_id": "b-4471",
  "trace.trace_id": "7f3a9c4e1b2d5a68",
  "trace.span_id": "1a2b3c4d",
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
  "sample_rate": 1,
  "error": false,
  "exception.slug": null
}
```

## Catálogo de atributos

**Um conceito, um nome.** Siga as convenções semânticas do OpenTelemetry quando existir equivalente; os demais são do domínio da aplicação. Antes de criar atributo novo, procure aqui e acrescente ao catálogo.

- **Evento e schema:** `main`, `schema.version`, `sample_rate`, `duration_ms`.
- **Serviço e infra:** `service.name`, `deployment.environment.name`, `service.team`, `service.instance.id`, `cloud.region`, `cloud.availability_zone`, `instance.type`, `instance.cpu_count`, `instance.memory_mb`.
- **Build e deploy (nome canônico único):** `service.version`, `deploy.build_id`, `deploy.git_hash`, `deploy.trigger`, `deploy.age_minutes`.
- **Correlação:** `trace.trace_id`, `trace.span_id`, `http.request.id`.
- **Feature flags:** `feature_flag.<nome>` (`true`/`false`).
- **HTTP e rotas:** `http.request.method`, `http.route`, `url.path`, `http.response.status_code`, `http.request.body_size`, `http.response.body_size`, `user_agent.original`, `user_agent.device`, `user_agent.os`, `user_agent.browser`.
- **Tempos e resumos:** `auth.duration_ms`, `payload_parse.duration_ms`, `stats.db_query_count`, `stats.db_query_duration_ms`, `stats.cache_query_count`, `stats.http_requests_count`.
- **Erros:** `error` (`true`/`false`), `exception.type`, `exception.message`, `exception.stacktrace`, `exception.expected`, `exception.slug` (atributo próprio; estático e único no código).
- **Usuário e negócio:** `user.id`, `user.type` (`free`, `pro`, `enterprise`), `user.auth_method`, `user.team.id`, `user.org.id`, `ratelimit.limit`, `ratelimit.remaining`, `cache.<recurso>`, `localization.country`, `localization.currency`.
- **Operacional:** `uptime_sec`, `metrics.memory_mb`, `metrics.cpu_load`, `metrics.gc_pause_time_ms`, `metrics.event_loop_latency_ms`.

Sobre PII: `user.id` deve ser um identificador interno opaco, nunca CPF ou e-mail. Se precisar correlacionar com dado pessoal, use HMAC com segredo estável.
