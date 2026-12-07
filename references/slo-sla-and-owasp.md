# SLI, SLO, SLA, Dashboards Grafana e Auditoria OWASP

## SLI, SLO, Error Budget e SLA

### Distinção essencial

- **SLI (Service Level Indicator):** medida quantitativa da experiência real do usuário (ex.: proporção de requisições elegíveis atendidas com sucesso dentro do limite de latência).
- **SLO (Service Level Objective):** meta interna sobre o SLI em uma janela móvel (ex.: 28 ou 30 dias), definindo o **Error Budget** (`100% - SLO`). Com o orçamento esgotado, a equipe prioriza confiabilidade sobre novas features.
- **SLA (Service Level Agreement):** compromisso externo/contratual com penalidades ou créditos. O SLA deve ser **mais folgado** que o SLO interno (ex.: SLA `99,5%`, SLO interno `99,9%`), dando margem para agir antes de violar o contrato.

### Como definir um SLO (passo a passo)

1. Escolha a **jornada crítica** do usuário (ex.: `POST /api/checkout`), não o componente técnico.
2. Defina **evento elegível**: exclua `/healthz`, `/readyz`, `kube-probe`, tráfego sintético identificado e cancelamentos do cliente (quando aplicável).
3. Defina **evento bom**: corretude **e** latência (ex.: `http.response.status_code < 500` **e** `duration_ms <= 2000`). Erros 4xx por entrada inválida normalmente não contam como ruim.
4. Escolha SLO e janela com base em dados históricos, não em um número aspiracional. Comece pelo que o serviço já entrega e aperte gradualmente.
5. Documente: dono, jornada, definição, SLO, janela, política de orçamento esgotado.
6. Revise trimestralmente.

### Event-based SLIs vs. médias temporais

$$\text{SLI} = \frac{\text{Eventos bons}}{\text{Eventos elegíveis}} \times 100\%$$

- Médias por intervalo escondem picos curtos que afetam muitos usuários em horário de pico e dão o mesmo peso a minutos vazios e a minutos de alto tráfego.
- Em serviços de baixo volume, poucos eventos movem muito o SLI; use janelas maiores e informe `eligible_events` junto do percentual.

### Error Budget e Multi-Window Burn Rate

Alerte pela **taxa de queima** do orçamento, não por causas potenciais (`CPU > 80%`). Burn rate = (taxa de erro observada) / (1 - SLO). Cada alerta combina uma janela longa (significância) com uma curta (reação rápida e reset).

| Severidade | Burn rate | Janela longa | Janela curta | % do orçamento de 30d consumido | Ação |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Page (fast) | 14,4x | 1h | 5m | 2% | Acionar plantão |
| Page (medium) | 6x | 6h | 30m | 5% | Acionar plantão |
| Ticket (slow) | 3x | 1d | 2h | 10% | Ticket prioritário |
| Ticket (slow) | 1x | 3d | 6h | 10% | Ticket |

Valores de referência; ajuste ao SLO, ao volume e à capacidade do time.

### Fórmulas de referência

**1. SLI de disponibilidade + latência (PromQL, baixa cardinalidade).** O limite de latência do SLI deve ser igual ao do SQL abaixo (2 s) e **precisa existir como bucket** do histograma; senão, o resultado é aproximado.

```promql
# Eventos bons: sucesso e latência <= 2s
sum(rate(http_server_request_duration_seconds_bucket{service="api",http_route!~"/healthz|/readyz",status_class!="5xx",le="2.0"}[5m]))
/
# Eventos elegíveis
sum(rate(http_server_request_duration_seconds_count{service="api",http_route!~"/healthz|/readyz"}[5m]))
```

**2. Burn rate com recording rule e alerta (SLO 99,9%).**

```yaml
groups:
  - name: slo-api
    rules:
      - record: slo:error_ratio:rate1h
        expr: |
          1 - (
            sum(rate(http_server_request_duration_seconds_bucket{service="api",http_route!~"/healthz|/readyz",status_class!="5xx",le="2.0"}[1h]))
            /
            sum(rate(http_server_request_duration_seconds_count{service="api",http_route!~"/healthz|/readyz"}[1h]))
          )
      - record: slo:error_ratio:rate5m
        expr: |
          1 - (
            sum(rate(http_server_request_duration_seconds_bucket{service="api",http_route!~"/healthz|/readyz",status_class!="5xx",le="2.0"}[5m]))
            /
            sum(rate(http_server_request_duration_seconds_count{service="api",http_route!~"/healthz|/readyz"}[5m]))
          )
      - alert: SLOFastBurn
        expr: slo:error_ratio:rate1h > (14.4 * 0.001) and slo:error_ratio:rate5m > (14.4 * 0.001)
        for: 2m
        labels: {severity: page}
        annotations:
          summary: "Orçamento de erro da API queimando a 14,4x"
```

**3. SLI sobre Wide Events (SQL colunar, ClickHouse/DuckDB).**

```sql
SELECT
  service_version,
  countIf(http_response_status_code < 500 AND duration_ms <= 2000) * 100.0 / count() AS sli_pct,
  count() AS eligible_events
FROM wide_events
WHERE main = true
  AND http_route NOT IN ('/healthz', '/readyz')
  AND timestamp >= now() - INTERVAL 28 DAY
GROUP BY service_version;
```

Os nomes de coluna assumem que os pontos dos atributos foram convertidos em `_` no backend. Ajuste ao schema real.

---

## Dashboards no Grafana

Entregue JSON provisionável (ex.: `deploy/observability/grafana/dashboards/app-slo-overview.json`) com painéis ligados aos dados reais do sistema.

**Painéis (gráficos + tabelas):**

1. **Compliance de SLO e Error Budget restante:** stat/gauge do SLI atual versus a meta e % do orçamento restante na janela.
2. **Multi-Window Burn Rate:** séries de 1h e 6h/24h com linhas de threshold nos valores da tabela acima.
3. **Taxa de erro e latência (p95/p99) por `http_route`:** apenas rotas estáveis.
4. **Comparação por versão (`service_version`):** deploys e canários lado a lado.
5. **Saturação de dependências + Exemplars (`trace_id`):** latência/erros de banco ou fila com link para o trace.
6. **Painéis de tabela (`type: "table"`):** visão tabular consolidada por rota (volume, 4xx, 5xx, p50/p95), catálogo de `exception.slug`, resumo de SLOs, saúde de targets/scrapes (`up`, `scrape_duration_seconds`, `scrape_samples_scraped`), grupos de regras SLO e alertas ativos (`ALERTS{alertstate=~"firing|pending"}`).

**Boas práticas de dashboard e armadilhas evitadas:**

- **Variáveis `:regex` em PromQL sempre com crase (raw string):** use `` label=~`${var:regex}` `` e **nunca** `label=~"${var:regex}"` com aspas duplas. Quando há valores reais com `.` (ex.: `v1.0.0`), `/` (ex.: `/api/v1/assets`) ou `{id}`, o Grafana escapa para `\.`, `\/`, `\{` e o Prometheus rejeita dentro de aspas duplas com `HTTP 400: parse error: unknown escape sequence`.
- **Tabelas Prometheus limpas:** em targets com `"format": "table"` e `"instant": true`, use agregações explícitas (`sum by (...)` / `max by (...)`) com as mesmas labels-chave, combinadas com transformações `merge` + `organize` (exclua `Time`; **não** aplique `labelsToFields` sobre frames já tabulares).
- **UIDs e DNS de datasources:** fixe `uid: "prometheus"` e `uid: "tempo"` no provisioning (`datasources.yml`). Dentro do Docker Compose use `http://prometheus:9090` e `http://tempo:3200`; em Grafana rodando nativamente no host (`localhost:3000`), use `http://127.0.0.1:9090` (senão ocorre `lookup prometheus: no such host`). Ao importar em Grafana pré-existente com datasource manual, inspecione `/api/datasources` e alinhe o `uid` real.
- Cada painel tem título claro, unidade correta, descrição com a definição do SLI e thresholds coerentes (verde dentro do SLO, vermelho fora); evite sobreposição em `gridPos` e IDs duplicados.
- Dashboards versionados no repositório, com `allowUiUpdates: false` no provisionamento para evitar divergência.
- Dashboard de visão geral primeiro; detalhes por serviço/pipeline em dashboards ligados por links.

**Provisionamento automático e validação obrigatória:**

- Prefira um bootstrap em **1 comando** (ex.: `make obs-up` / `up.sh`) que: gera segredos locais em `.env.*` (`chmod 0600`, no `.gitignore`), detecta porta ocupada no host (ex.: alterna Grafana para `3001` se `3000` estiver em uso), aplica retry no `docker compose pull` contra `502` transitório de registry, conecta `OTEL_EXPORTER_OTLP_ENDPOINT` automaticamente, provisiona datasources + dashboards, atualiza o MCP (`0600`) e faz smoke test em rota pública `200 OK` (sem gerar `401` artificiais).
- **Checklist antes de concluir um dashboard:**
  1. Validar JSON, IDs únicos e ausência de sobreposição de `gridPos`.
  2. Com o Grafana acessível, confirmar saúde do datasource (`/api/datasources/uid/<uid>/health` -> `200 OK`), targets `up` no Prometheus e traces reais no Tempo.
  3. Executar as queries via `/api/ds/query` **com valores reais escapados** (`v1\.0\.0`, `\/api\/v1\/assets`, `\/api\/v1\/assets\/\{id\}`), nunca apenas `.*`, garantindo `0` erros `400/502`.
  4. Com Grafana MCP conectado e autorização do usuário, aplicar/validar direto via MCP; caso contrário, salvar os JSONs provisionáveis (`dashboards/*.json`).

---

## Auditoria de Segurança OWASP em Telemetria e Monitoramento

Cobre Grafana, Prometheus, OpenTelemetry Collector, Loki, Tempo, ELK, Zabbix etc. A numeração abaixo segue o **OWASP Top 10:2021**. A edição 2025 reorganizou e renomeou categorias; declare no relatório qual edição foi usada e mapeie se necessário.

Para cada categoria, registre "achado", "verificado, sem achados" ou "não verificado".

- **A01 Broken Access Control**
  - `/metrics`, `/debug/pprof`, `/healthz/detail` e portas administrativas (`3000`, `9090`, `4317`, `4318`) expostos em `0.0.0.0` sem autenticação ou isolamento de rede.
  - Login anônimo em produção (`GF_AUTH_ANONYMOUS_ENABLED=true`).
  - Tokens/Service Accounts com papel `Admin` onde `Viewer` basta; ausência de separação por time/organização no acesso a dados de telemetria.
- **A02 Cryptographic Failures**
  - OTLP, scraping ou logs em HTTP sem TLS fora de `localhost`/rede privada isolada.
  - Segredos ou PII (`password`, `token`, `Authorization`, `Cookie`, `cpf`, `email`) em logs, atributos de spans ou labels de métricas.
  - Dados de telemetria sensíveis armazenados sem criptografia em repouso quando a política exige.
- **A03 Injection**
  - *Log injection*: entrada do usuário com quebras de linha em logs de texto; prefira logs estruturados (JSON) com escape.
  - Variáveis de dashboard interpoladas em queries (PromQL, LogQL, SQL) sem restrição de valores.
- **A04 Insecure Design**
  - Telemetria sem classificação de dados, sem política de retenção e sem allowlist de atributos; PII coletada "por padrão".
- **A05 Security Misconfiguration**
  - Credenciais padrão (`admin/admin`), segredos hardcoded em `docker-compose.yml` ou arquivos versionados.
  - Debug/verbose em produção, CORS `*`, ausência de cabeçalhos de segurança no reverse proxy.
  - Collector sem `memory_limiter` (negação de serviço por volume).
- **A06 Vulnerable and Outdated Components**
  - Imagens `:latest`, sem pinning ou sem patch de segurança; Grafana/Collector com CVEs conhecidos.
- **A07 Identification and Authentication Failures**
  - Sem MFA/SSO no Grafana; senhas fracas; tokens sem expiração ou rotação; sessões sem timeout.
- **A08 Software and Data Integrity Failures**
  - Imagens sem digest/assinatura; plugins do Grafana e distribuições do Collector de origem não verificada; dashboards e configs de fonte não confiável aplicados sem revisão.
- **A09 Security Logging and Monitoring Failures**
  - Erros silenciados (`_ = ...`, `catch {}`) em autenticação, auditoria ou ingestão.
  - Sem trilha de auditoria de ações administrativas e logins; sem alerta para falhas repetidas de autenticação, rate limit ou expiração de token.
  - Ausência de alerta para queda do fluxo de telemetria.
- **A10 Server-Side Request Forgery**
  - Datasources, proxies e exporters configuráveis por usuários apontando para URLs arbitrárias (rede interna, metadata de nuvem); allowlist de destinos ausente.

**Severidade sugerida:** Crítico (exposição de dados ou acesso admin sem autenticação), Alto (segredos ou PII em telemetria, sem TLS em rede não confiável), Médio (componente desatualizado sem exploração direta), Baixo (hardening).
