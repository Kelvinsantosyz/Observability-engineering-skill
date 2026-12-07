# Padrões de Engenharia para Instrumentação

Leia antes de escrever ou revisar código de telemetria. Estas regras valem para qualquer linguagem; adapte os nomes de API.

## 1. Configuração

- Configure o SDK por variáveis de ambiente padrão do OpenTelemetry (`OTEL_SERVICE_NAME`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_HEADERS`, `OTEL_TRACES_SAMPLER`, `OTEL_RESOURCE_ATTRIBUTES`), não por constantes no código.
- Segredos de exportação (tokens, headers) vêm de variáveis de ambiente ou gerenciador de segredos. Nunca versionados.
- Falha de telemetria **nunca** derruba nem bloqueia a aplicação: exportação assíncrona, timeout curto, fila limitada, descarte com contador de eventos perdidos.

## 2. Ciclo de vida do SDK

- Inicialize o SDK antes de qualquer outro import/instrumentação (Node: arquivo de bootstrap carregado via `--require`/`--import`).
- Faça **shutdown gracioso** (`SIGTERM`/`SIGINT`): flush de spans e eventos pendentes com timeout. Em serverless, force flush ao fim de cada invocação.
- Use `BatchSpanProcessor`/batch de logs em produção; processor síncrono só em testes locais.

## 3. Recurso e metadados de build

- Defina no Resource: `service.name`, `service.version`, `deployment.environment.name`, `service.instance.id`.
- Injete `deploy.build_id` e `git_hash` no build (CI), não em tempo de execução.
- Valores vêm de uma única fonte de verdade; nada de versão escrita à mão em vários arquivos.

## 4. Convenções de nomes

- Siga as convenções semânticas do OpenTelemetry sempre que existir atributo equivalente (`http.request.method`, `http.response.status_code`, `http.route`, `url.path`, `user_agent.original`, `db.system`, `exception.type`).
- Atributos próprios usam prefixo de domínio (`app.`, `deploy.`, `feature_flag.`), `snake_case` por segmento, notação de ponto.
- **Um conceito, um nome.** Antes de criar atributo, consulte [stacks-and-schema.md](stacks-and-schema.md). Se criar, adicione ao catálogo.
- Registre a versão do schema de atributos no evento (`schema.version`) e trate renomeações como mudança com depreciação (emitir os dois nomes por uma janela).

## 5. Wide Event e erros

- Exatamente um evento `main: true` por unidade de trabalho; enriqueça ao longo do ciclo de vida do request (middleware inicia, handlers adicionam, `finally` emite).
- Emita o evento mesmo em exceção, timeout e cancelamento (bloco `finally`/`defer`).
- Erro esperado de negócio (`exception.expected: true`) é diferente de falha. Não conte validação de entrada como erro de SLI.
- Nunca engula exceção para "proteger" a telemetria: registre e relance.
- Cada ponto de erro relevante tem `exception.slug` único e estático.

## 6. Privacidade

- **Lista de permissão (allowlist) para atributos de payload**, não lista de bloqueio. Corpo de request/response não entra por padrão.
- Redija na origem (processador do SDK) e novamente no Collector (defesa em profundidade).
- Para correlacionar sem expor, use hash de mão única com sal/segredo estável (HMAC), nunca hash simples de CPF ou e-mail.
- Cabeçalhos sensíveis sempre redigidos: `Authorization`, `Cookie`, `Set-Cookie`, `X-Api-Key`.
- Query strings e `url.full` passam por filtro de parâmetros sensíveis.
- Defina retenção por classe de dado e documente quem acessa a telemetria.

## 7. Cardinalidade e custo

- Eventos/traces: preserve alta cardinalidade. Métricas: só baixa cardinalidade (ver [stacks-and-schema.md](stacks-and-schema.md)).
- Amostragem: comece com 100% em baixo volume. Ao amostrar, use **tail sampling** no Collector que sempre mantenha erros, requisições lentas e rotas de SLO, e registre a taxa (`sample_rate`) no evento para que contagens sejam reponderadas.
- Defina limites de tamanho: máximo de atributos por evento, comprimento máximo de strings, profundidade de objetos.
- Retenção em camadas: quente (dias), morna agregada (semanas/meses), com descarte automático.

## 8. Testes (obrigatórios na Fatia 1)

1. **Contrato do evento:** teste que valida os campos obrigatórios (`main`, `service.name`, `service.version`, `duration_ms`, `trace.trace_id` e o identificador estável do perfil: `http.route`, `messaging.destination.name`, `app.job.name`… ver [software-profiles.md](software-profiles.md)).
2. **Identificador estável:** unidades de trabalho com IDs diferentes geram o mesmo identificador (ex.: mesmo `http.route`).
3. **Redação de PII:** teste com payload contendo senha, token, CPF e e-mail e asserção de que nada aparece no evento nem nos spans.
4. **Caminho de erro:** evento é emitido com `error: true` e `exception.slug` quando o handler lança exceção.
5. **Exportador indisponível:** a aplicação continua respondendo com o endpoint OTLP fora do ar.
6. **Smoke test:** execução real com amostra do JSON anexada ao relatório.

## 9. Pipeline (Collector)

- Ordem recomendada dos processors: `memory_limiter` primeiro, depois `resource`/`attributes` (redação), `tail_sampling`, e `batch` por último.
- Versão fixada da imagem (por digest quando possível); nunca `:latest`.
- Receivers OTLP escutando em interface restrita ou atrás de autenticação/TLS; portas `4317`/`4318` não expostas à internet.
- Health check do próprio Collector e alerta para fila cheia e descarte de dados.

## 10. Observabilidade da observabilidade

- Monitore: taxa de eventos descartados, latência de exportação, tamanho de fila, uso de memória do Collector e custo/volume por serviço.
- Alerte quando o fluxo de telemetria de um serviço cair a zero (ausência de dados é incidente).
- Versione dashboards e regras de alerta como código no repositório, com revisão em PR.

## 11. Entrega de mudanças

- PRs pequenos: um serviço ou uma fatia por vez.
- Feature flag ou variável de ambiente para desligar a nova instrumentação sem redeploy.
- Registre no PR o impacto medido (latência adicional, memória, volume de dados por requisição).
