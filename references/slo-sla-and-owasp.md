# SLI, SLO, SLA, Dashboards Grafana e Auditoria OWASP

## SLI, SLO, Error Budget e SLA (baseado em *Observability Engineering*)

### Distinção essencial

- **SLI (Service Level Indicator):** medida quantitativa da experiência real do usuário (ex.: proporção de requisições elegíveis atendidas com sucesso dentro do limite de latência).
- **SLO (Service Level Objective):** meta interna sobre o SLI em uma janela móvel (ex.: 28 ou 30 dias), definindo o **Error Budget** (`100% - SLO`). Quando o orçamento se esgota, a equipe prioriza confiabilidade sobre novas features.
- **SLA (Service Level Agreement):** compromisso externo/contratual com penalidades ou créditos. O SLA deve ser **mais folgado** que o SLO interno (ex.: SLA contratual `99,5%` → SLO interno `99,9%`), garantindo margem para agir antes de violar o contrato.

### Event-based SLIs vs. médias temporais

Seguindo *Observability Engineering*, prefira **SLIs baseados em eventos** (*event-based*):

$$\text{SLI} = \frac{\text{Eventos bons}}{\text{Eventos elegíveis}} \times 100\%$$

- **Por que evitar médias temporais (ex.: média de 1 minuto)?** Médias por intervalo escondem picos curtos que afetam centenas de usuários em horários de pico e dão o mesmo peso a minutos vazios da madrugada e minutos de alto tráfego.
- **Elegibilidade:** filtre ruído operacional que não representa o usuário (ex.: `/healthz`, `/readyz`, `kube-probe`, crawlers bloqueados ou cancelamentos do cliente quando aplicável).
- **Definição de "evento bom":** combine **corretude + latência** por jornada crítica (ex.: `POST /checkout` com `status < 500` **e** `duration_ms <= 2000`; ou ingestão de agente concluída em `<= 5000ms` sem erro).

### Error Budget e Multi-Window Burn Rate

Substitua alertas ruidosos de causas potenciais (`CPU > 80%`) por alertas de **taxa de queima do Error Budget** (*burn rate*):

- **Fast burn (ex.: 14,4x em 5m + 1h):** orçamento mensal será consumido em horas → alerta imediato (*page* / incidente).
- **Slow burn (ex.: 1x–3x em 6h + 24h):** degradação gradual → abrir tarefa/ticket para investigação antes de esgotar o orçamento.

### Fórmulas prontas de referência

**1. SLI de Disponibilidade + Latência (PromQL — baixa cardinalidade):**
```promql
sum(rate(http_server_request_duration_seconds_bucket{service="api",http_route!~"/healthz|/readyz",status_class!="5xx",le="1.0"}[5m]))
/
sum(rate(http_server_request_duration_seconds_count{service="api",http_route!~"/healthz|/readyz"}[5m]))
```

**2. SLI sobre Wide Events (SQL colunar — ClickHouse / DuckDB):**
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

---

## Geração de Gráficos e Dashboards no Grafana

Ao gerar dashboards ou gráficos para a aplicação analisada, entregue um JSON provisionável (ex.: `deploy/observability/grafana/dashboards/app-slo-overview.json`) com painéis alinhados aos dados reais do sistema:

1. **Compliance de SLO (%) & Error Budget restante:** gauge/stat comparando o SLI atual contra a meta (ex.: `99.9%`) e o percentual restante do orçamento na janela de 28–30 dias.
2. **Multi-Window Burn Rate:** série temporal mostrando consumo rápido (1h) vs. lento (6h/24h) com linhas de threshold.
3. **Taxa de erro e Latência (p95 / p99) por `http.route`:** separando rotas críticas do usuário (`status_class="5xx"` e histograma por rota estável).
4. **Comparação por versão (`service.version` / `deploy.build_id`):** painel para validar deploys/canários lado a lado.
5. **Saturação de dependências + Exemplars (`trace_id`):** latência/erros de banco ou fila vinculados por Exemplars para abrir o trace/Wide Event completo no Tempo/Loki.

**Regra de entrega:** se o Grafana MCP estiver conectado na sessão e o usuário autorizar, crie ou atualize o dashboard diretamente no Grafana; caso contrário, salve o JSON pronto para provisioning automático (`dashboards/*.json`).

---

## Auditoria de Segurança OWASP em Aplicações de Monitoramento

Inclua na auditoria a verificação de vulnerabilidades no pipeline de telemetria e nas ferramentas de monitoramento (Grafana, Prometheus, OpenTelemetry Collector, Loki, Tempo, ELK, Zabbix, etc.) mapeadas ao **OWASP Top 10**:

- **A01 — Broken Access Control:**
  - Endpoints `/metrics`, `/debug/pprof`, `/healthz/detail` ou portas administrativas (`3000`, `9090`, `4317`, `4318`) expostos em `0.0.0.0` sem autenticação ou isolamento de rede.
  - Login anônimo habilitado em produção (ex.: `GF_AUTH_ANONYMOUS_ENABLED=true`).
  - Tokens de Service Account (`GRAFANA_SERVICE_ACCOUNT_TOKEN`, chaves de API) com papel `Admin` quando `Viewer`/leitura é suficiente.
- **A02 — Cryptographic Failures (e vazamento de PII):**
  - Tráfego OTLP, scraping ou logs trafegando em HTTP sem TLS fora de `localhost` ou rede privada isolada.
  - Segredos ou PII (`password`, `token`, `Authorization`, `Cookie`, `cpf`, `email`) vazando em logs, atributos de spans ou labels de métricas.
- **A05 — Security Misconfiguration:**
  - Credenciais padrão (`admin/admin`), segredos hardcoded no `docker-compose.yml` ou arquivos versionados.
  - Modo debug/verbose ativo em produção, CORS permissivo (`*`), ou ausência de cabeçalhos de segurança e redação no reverse proxy.
- **A06 — Vulnerable & Outdated Components:**
  - Imagens de contêiner usando tag `:latest` sem pinning de versão ou com imagens obsoletas sem patch de segurança.
- **A09 — Security Logging & Monitoring Failures:**
  - Erros silenciados (`_ = ...`, `catch {}`) em autenticação, auditoria ou ingestão.
  - Ausência de trilha de auditoria para ações administrativas/login ou risco de *log injection* (interpolação de entrada não sanitizada com quebras de linha em logs de texto).
  - Falta de visibilidade sobre falhas repetidas de autenticação, bloqueios de rate limit ou expiração de tokens.
