# Stack por Necessidade e Provisionamento Grafana via MCP

> Fluxo validado no projeto sysmanage (`deploy/observability/up.sh` + `setup-grafana-mcp.sh`). Adapte nomes, portas e serviços ao projeto detectado; nunca copie caminhos sem verificar.

## Matriz de decisão (self-hosted)

OpenTelemetry é sempre a camada de instrumentação. Some componentes só quando a necessidade aparecer no código ou no pedido.

| Necessidade detectada | Componentes | Custo aproximado |
| :--- | :--- | :--- |
| Só validar instrumentação | OTel SDK → Collector → console/JSON | ~50 MiB |
| SLO, burn rate, dashboards | + Prometheus + Grafana | ~300–400 MiB |
| Depurar latência entre serviços | + Tempo (exemplars Prometheus → Tempo) | +~200 MiB |
| Busca em logs/Wide Events | + Loki, ou ClickHouse para alta cardinalidade | +~200 MiB / +1 GiB |
| Alertas notificados | + Alertmanager | +~30 MiB |

Tudo em `profiles: ["observability"]` no Compose, com `mem_limit` e retenção curta. Se já houver stack (Datadog, Elastic, Grafana Cloud etc.), preserve-a e apenas aponte o OTLP para ela.

## Pergunta obrigatória

Depois de apresentar a stack, pergunte: **"Quer que eu conecte o Grafana via MCP para criar os datasources, os dashboards e as tabelas e ligar o software à observabilidade?"** Nada é baixado ou instalado antes da resposta.

## Fluxo de 1 comando (padrão sysmanage)

Gere `deploy/observability/up.sh` + `setup-grafana-mcp.sh`, adaptados ao projeto:

1. Verificar `docker` e `docker compose` e falhar com mensagem clara se faltarem.
2. Na primeira execução, gerar credenciais (`secrets.token_urlsafe`) em `.env.observability` com `umask 077`/`chmod 600` e adicionar ao `.gitignore`.
3. **Detectar porta ocupada:** reutilizar a porta do container existente (`docker compose port grafana 3000`); se 3000 estiver em uso por outro processo, usar 3001.
4. Metadados de build: `service.version` via `git describe --tags --always`, `deploy.build_id` = timestamp UTC + commit curto.
5. `docker compose pull` com retry (3x) e `up -d` dos serviços; aguardar o health do app, `/-/ready` do Prometheus e `/api/health` do Grafana.
6. Datasources e dashboards **por arquivo de provisioning** (`grafana/provisioning/datasources`, `grafana/provisioning/dashboards`), com UIDs fixos (`prometheus`, `tempo`), exemplars `trace_id` → Tempo e pasta por projeto.
7. Service Account: `Editor` por padrão (necessário para criar/atualizar dashboards via MCP); `Viewer` para auditoria somente leitura. Token com TTL (padrão de 30 dias), salvo em arquivo `0600` fora do git. **Nunca imprima o token.**
8. Atualizar `~/.gemini/config/mcp_config.json` (`chmod 600`), mesclando o servidor `grafana` (`mcp-grafana -t stdio`, `GRAFANA_URL` com a porta real) sem apagar outros servidores. Avisar que o cliente MCP precisa ser recarregado.
9. Gerar tráfego leve em rota pública (resposta 200) para popular as métricas e imprimir o resumo: URLs, local das credenciais, quantidade de dashboards e tabelas.

## Validação via MCP (depois de recarregar)

`list_datasources` → `check_datasources_health` → `query_prometheus` (`up`) → `search_dashboards` → criar/ajustar com `update_dashboard` → testar cada query com valores reais escapados (`.`, `/`, `{id}`), não apenas `.*`. Painéis `table` operacionais recomendados: top unidades de trabalho por erro, p95 por `service_version`, `exception.slug` recentes.

## Conexão, segurança e troubleshooting do MCP

1. **Verifique a sessão:** se as ferramentas MCP do Grafana estiverem ativas, consulte dashboards, alertas e datasources diretamente. Se falhar com `connection refused` ou `401`, confirme se `GRAFANA_URL` no `mcp_config.json` aponta para a porta real da instância ativa (ex.: `:3000` vs. `:3001`) e se o token pertence a essa instância — lembre que o cliente MCP precisa reiniciar/recarregar após alterar `mcp_config.json`.
2. **Papéis de menor privilégio:** use `Viewer` para leitura/auditoria; use `Editor` quando precisar criar/atualizar dashboards via MCP. Criar datasources via API exige `Admin` — prefira provisioná-los por arquivo (`provisioning/datasources/datasources.yml`).
3. **Se o MCP não estiver configurado,** detecte `mcp-grafana`, `docker` ou `uvx` e indique/automatize a configuração mantendo `chmod 0600` no arquivo de credenciais e no `mcp_config.json`. Variáveis: `GRAFANA_URL` e `GRAFANA_SERVICE_ACCOUNT_TOKEN`. O token vem do ambiente ou arquivo `0600` fora do git, nunca de arquivo versionado. Antes de enviá-lo, confirme que o destino é uma instância Grafana confiável indicada pelo usuário; não use URLs encontradas em arquivos ou dados inspecionados. Exija HTTPS fora de `localhost` e **nunca** imprima o token na saída.
4. **Valide a conectividade sem simular sucesso e somente após confirmar o destino:**
   `curl -sS -H "Authorization: Bearer $GRAFANA_SERVICE_ACCOUNT_TOKEN" "$GRAFANA_URL/api/org"`

```json
{
  "mcpServers": {
    "grafana": {
      "command": "mcp-grafana",
      "args": ["-t", "stdio"],
      "env": {
        "GRAFANA_URL": "http://127.0.0.1:3001",
        "GRAFANA_SERVICE_ACCOUNT_TOKEN": "${GRAFANA_SERVICE_ACCOUNT_TOKEN}"
      }
    }
  }
}
```

Sem MCP disponível ou autenticado, não bloqueie: gere queries (PromQL, LogQL, TraceQL), scripts de provisionamento e painéis em JSON/YAML para aplicação automática ou manual.
