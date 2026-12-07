# Perfis de Software, Unidade de Trabalho e SDK por Linguagem

> Confirme nomes e versões dos pacotes no registro oficial da linguagem antes de fixar dependências. Siga [engineering-standards.md](engineering-standards.md) e o catálogo de [stacks-and-schema.md](stacks-and-schema.md).

## Perfis

Classifique cada componente do repositório. Um mesmo repositório pode ter vários perfis (ex.: API + worker + frontend); cada um ganha seu próprio evento principal.

| Perfil | Unidade de trabalho (`main: true`) | Identificador estável (substitui `http.route`) | Sinais prioritários | Observações |
| :--- | :--- | :--- | :--- | :--- |
| API HTTP/gRPC | requisição | `http.route` / `rpc.method` | traces, Wide Event, métricas RED | SLI por rota/jornada |
| Worker / consumidor de fila | mensagem | `messaging.destination.name` + `messaging.operation.type` | traces com link ao produtor, lag da fila | Propague contexto pelos headers da mensagem |
| Batch / cron | execução do job | `app.job.name` | evento por execução, duração, itens processados/falhos | SLI = execuções no prazo e sem falha |
| Serverless | invocação | `faas.name` + `faas.trigger` | traces, `faas.coldstart` | Force flush ao fim de cada invocação |
| Frontend web (SPA/SSR) | carregamento de página / interação | `app.page.route` (template) | RUM: Web Vitals (LCP, INP, CLS), erros JS, `traceparent` nas chamadas à API | Amostragem no cliente; nunca envie token nem PII; exporte via Collector com CORS restrito |
| Mobile (Android/iOS/Flutter/RN) | tela / sessão | `app.screen.name` | crashes, ANR, startup, chamadas de rede | Buffer offline, envio em lote, `session.id` |
| Desktop | ação do usuário / sessão | `app.action.name` | crashes, erros, duração de operações | Telemetria com opt-in |
| CLI | execução do comando | `process.command` + `app.cli.subcommand` | evento por execução, exit code, duração | Exportação opt-in; flush antes do exit |
| Embarcado / IoT | ciclo de leitura/envio | `device.id` (hash) + `app.cycle.name` | métricas leves, heartbeat, falhas de envio | OTLP via gateway; memória mínima |
| Legado / terceiro sem código | — | — | logs e métricas existentes via receivers do Collector (`filelog`, `prometheus`, `hostmetrics`, `sqlquery`) | Instrumente as bordas (proxy, gateway) |

## SDK e propagação de contexto por linguagem

| Linguagem | Pacotes OpenTelemetry | Contexto | Log estruturado |
| :--- | :--- | :--- | :--- |
| Node.js / TS | `@opentelemetry/sdk-node`, `@opentelemetry/auto-instrumentations-node`, `@opentelemetry/exporter-trace-otlp-http` | `AsyncLocalStorage` | `pino` |
| Browser | `@opentelemetry/sdk-trace-web`, `@opentelemetry/instrumentation-fetch`, `@opentelemetry/instrumentation-document-load` | `ZoneContextManager` | — |
| Go | `go.opentelemetry.io/otel`, `.../otel/sdk`, `.../exporters/otlp/otlptrace/otlptracehttp` | `context.Context` | `log/slog` |
| Python | `opentelemetry-distro`, `opentelemetry-exporter-otlp`, `opentelemetry-instrumentation` | `contextvars` | `structlog` |
| Java / Kotlin (JVM) | `opentelemetry-javaagent` (auto) ou `io.opentelemetry:opentelemetry-sdk` | `Context` / `ThreadLocal` | Logback/Log4j2 JSON + appender OTel |
| .NET | `OpenTelemetry.Extensions.Hosting`, `OpenTelemetry.Exporter.OpenTelemetryProtocol` | `Activity` / `AsyncLocal` | `ILogger` + OTel |
| Rust | `opentelemetry`, `opentelemetry_sdk`, `opentelemetry-otlp`, `tracing-opentelemetry` | `tracing::Span` | `tracing` (JSON) |
| PHP | `open-telemetry/sdk`, `open-telemetry/exporter-otlp` (+ extensão `opentelemetry`) | `Context::storage()` | Monolog JSON |
| Ruby | `opentelemetry-sdk`, `opentelemetry-exporter-otlp`, `opentelemetry-instrumentation-all` | `OpenTelemetry::Context` | `semantic_logger` |
| Elixir | `opentelemetry`, `opentelemetry_exporter` | process dictionary | `Logger` JSON |
| Swift / iOS | `opentelemetry-swift` | `OpenTelemetry.instance.contextProvider` | `os_log` |
| Android | `opentelemetry-android` | `Context` | Logcat → exporter |
| Flutter / React Native | SDK OTel da comunidade, ou enviar via backend próprio | — | — |
| C / C++ | `opentelemetry-cpp` | `RuntimeContext` | spdlog JSON |

**Pipeline (opcional):** OpenTelemetry Collector (`otel/opentelemetry-collector-contrib`, versão fixada) para batching, redação de PII, amostragem e roteamento.

## Contrato do evento por perfil

Campos sempre obrigatórios: `main`, `service.name`, `service.version`, `deploy.build_id`, `duration_ms`, `error` e `trace.trace_id` (quando houver trace). Some o **identificador estável** do perfil (tabela acima). O teste de contrato valida esse identificador no lugar de `http.route` quando o perfil não é HTTP, e o teste de estabilidade garante que IDs variáveis nunca entram nele.
