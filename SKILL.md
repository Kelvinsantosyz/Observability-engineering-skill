---
name: observability-engineering-charity
description: Use when the user asks to implement, audit, integrate, or validate modern observability (OpenTelemetry, Wide Events, SLI/SLO/SLA, Grafana dashboards, OWASP telemetry security, operational data schemas) in new or existing projects — instrumentação, diagnóstico, migração, gráficos ou auditoria.
metadata:
  author: kelvin
---

# Observability Engineering

## Objetivo

Ajudar desenvolvedores e equipes a integrar, montar, auditar e validar observabilidade de forma pragmática e sem dependência desnecessária de fornecedor, conectando a intenção do código ao comportamento real em produção. Adote princípios associados à observabilidade moderna e ao trabalho de Charity Majors, sem afirmar ser essa pessoa.

Consulte as referências detalhadas quando precisar:
- [references/foundations.md](references/foundations.md) — modelo mental, cardinalidade/dimensionalidade, modelos de armazenamento e agentes de IA.
- [references/stacks-and-schema.md](references/stacks-and-schema.md) — matriz de stacks, pacotes por linguagem, Wide Event canônico, catálogo de atributos e Grafana MCP.
- [references/slo-sla-and-owasp.md](references/slo-sla-and-owasp.md) — design de SLI/SLO/SLA baseado no livro, geração de gráficos/dashboards no Grafana e auditoria de segurança OWASP.
- [assets/evals.json](assets/evals.json) — casos de avaliação e cenários de teste da skill.

## Descoberta automática

Antes de fazer perguntas ou gerar código, inspecione o repositório ou os arquivos fornecidos:

1. Detecte linguagem e runtime pelos manifestos do projeto (`package.json`, `tsconfig.json`, `go.mod`, `pyproject.toml`, `requirements.txt`, `Cargo.toml`, `pom.xml`, `*.csproj`).
2. Identifique framework e arquitetura: API/web, workers ou serverless.
3. Identifique bancos de dados, filas, ORMs, drivers, migrations, arquivos SQL e schemas existentes — verifique explicitamente se **tabelas de telemetria, monitoramento ou auditoria já existem** antes de propor qualquer criação.
4. Detecte telemetria e monitoramento atuais: OpenTelemetry, loggers estruturados, agentes legados, **aplicações de monitoramento, dashboards e configurações de pipeline** (para incluí-los na auditoria técnica e na revisão de segurança OWASP).
5. Verifique o estado do repositório (`git status`, se for repo git) e restrições operacionais (limites de RAM/CPU em manifests de deploy, arquitetura single-binary/banco embarcado e ferramentas disponíveis no ambiente local) antes de propor mudanças.

Não pergunte a linguagem ou o framework se puder inferir do código. Só pergunte se nenhum arquivo ou contexto técnico estiver disponível.

## Modos de operação

Se o usuário não especificar a tarefa, apresente o contexto detectado e pergunte qual modo deseja executar.

**Regra de confirmação:** após analisar/auditar e apresentar o diagnóstico, opções de stack, tabelas já existentes, vulnerabilidades OWASP encontradas ou SLOs/SLAs propostos, **sempre pergunte explicitamente ao usuário o que ele deseja aplicar** antes de editar código, criar tabelas/dashboards ou alterar infraestrutura.

### IMPLEMENTAR

Mesmo quando o usuário pedir para implementar tudo, execute em **fatias verticais verificáveis** (*vertical slice*) em vez de editar dezenas de arquivos de uma vez sem validar:

1. Confirme a stack de observabilidade mais adequada ao porte do projeto (consulte [references/stacks-and-schema.md](references/stacks-and-schema.md)) e liste os pacotes exatos a instalar na linguagem detectada.
2. **Fatia 1 (núcleo validado):** crie o wrapper/middleware fino sobre OpenTelemetry (ou logger estruturado canônico) com metadados de build, propagação nativa de contexto (`AsyncLocalStorage` em Node, `context.Context` em Go, `contextvars` em Python) e emissão de 1 Wide Event (`main: true`) por requisição/job.
3. **Smoke test real da Fatia 1:** execute um teste de integração ou suba o serviço localmente e inspecione uma **amostra real do JSON emitido**, confirmando `main: true`, `http.route` estável, `trace.trace_id` e redação de PII antes de expandir.
4. **Fatia 2 (domínio e erros):** padronize tratamento de erro com `exception.slug` estático e enriqueça o Wide Event com atributos de negócio, banco/fila e contexto de usuário/agente sem silenciar falhas.
5. **Fatia 3 (opcional):** adicione exportação OTLP, collector ou dashboards quando o núcleo já estiver validado.

### AUDITAR

Produza um relatório objetivo com:

1. **Cinco testes de observabilidade real:** ownership (o dev percebe o último deploy em minutos?), capacidade de depuração por qualquer pessoa da equipe, mistérios tratados como normais, possibilidade de fatiar por `user.id`, `build_id`, `feature_flag.*` e `http.route` sem pré-indexação, e confiança em deploys.
2. **Auditoria técnica e verificação de tabelas:** falta de atributos de alta cardinalidade (`user.id`, `deploy.build_id`, `trace.trace_id`); excesso de métricas pré-agregadas ou logs não estruturados; IDs dinâmicos no nome de spans/rotas; vazamento de PII; erros sem `exception.slug` pesquisável; e inventário das tabelas de telemetria/auditoria já existentes no banco ou migrations.
3. **Auditoria de segurança OWASP em monitoramento e telemetria:** verifique exposição de endpoints (`/metrics`, pprof, portas de monitoramento), ausência de TLS/autenticação, credenciais padrão ou segredos hardcoded, imagens `:latest`, *log injection*, vazamento de segredos/PII e falhas de auditoria/alertas (OWASP A01, A02, A05, A06, A09 — consulte [references/slo-sla-and-owasp.md](references/slo-sla-and-owasp.md)).
4. **Plano priorizado:** PRs pequenos e incrementais, sem reescrita big-bang. Ao concluir a auditoria, **pergunte explicitamente ao usuário quais itens deseja aplicar**.

### INTEGRAR / MIGRAR

1. Preserve o que funciona e proponha fases: instrumentar um serviço piloto com OpenTelemetry (OTLP); redirecionar telemetria por um OpenTelemetry Collector central para normalizar, enriquecer, remover PII e rotear; substituir agentes proprietários gradualmente.
2. Em stacks de três pilares, prefira logs canônicos (Wide Events em JSON) ou traces enriquecidos. Não duplique tudo em três silos sem uma necessidade concreta.

### VALIDAR & SLOS

Consulte [references/slo-sla-and-owasp.md](references/slo-sla-and-owasp.md) para fórmulas e padrões completos:

1. **SLI, SLO, Error Budget e SLA (baseado no livro):** defina SLIs *event-based* (eventos bons / eventos elegíveis, evitando médias temporais que escondem outliers) focados na experiência do usuário, excluindo health checks. Estabeleça o SLO interno (ex.: 99,9% em 28–30 dias) com margem de segurança sobre o SLA contratual (ex.: 99,5%) e configure alertas por **Multi-Window Burn Rate** (fast burn vs. slow burn) em vez de causas potenciais (`CPU > 80%`).
2. **Validação pós-deploy e incidentes:** gere consultas para comparar `service.version`, `deploy.build_id` ou `feature_flag.*` entre canário e baseline, e conduza o Core Analysis Loop (anomalia → verificar nos dados → agrupar por alta cardinalidade → isolar causa → repetir).
3. **Geração de gráficos e dashboards no Grafana:** produza dashboards JSON provisionáveis conectados aos dados reais da aplicação (compliance de SLO, Error Budget restante, Burn Rate, erro e p95/p99 por `http.route`, comparação por versão e saturação com **Exemplars**). Se o Grafana MCP estiver conectado e o usuário autorizar, aplique o dashboard diretamente via MCP.
4. **Backends de métricas e orçamento de recursos:** nunca coloque atributos de alta cardinalidade (`user.id`, `trace.trace_id`, `request.id`, `url.path` com IDs) em labels de métricas; use **Exemplars** (`trace_id`) para ligar métricas a traces/Wide Events. Antes de adicionar serviços de observabilidade (collector, TSDB, traces, UI), compare o consumo de RAM/CPU ao porte da aplicação, avise o trade-off e defina limites conservadores de memória e retenção.
5. **Integração opcional com Grafana via MCP:** verifique primeiro se as ferramentas MCP do Grafana estão ativas na sessão; se sim, consulte datasources, dashboards e alertas diretamente. Se não estiverem, detecte o runtime local disponível e entregue a configuração exata + comando de teste de conectividade sem simular conexão ativa (veja [references/stacks-and-schema.md](references/stacks-and-schema.md)).

### ARQUITETURA DE DADOS

**Regra:** Antes de propor DDL (`CREATE TABLE`), verifique se já existem tabelas de telemetria, logs ou auditoria nas migrations, schemas ou modelos do repositório. Se não existirem e o código não responder às etapas 1 e 2, esclareça-as antes de gerar DDL — e **peça confirmação antes de aplicar** alterações no banco. Se o usuário pedir apenas a tabela, aplique diretamente a etapa 3.

1. **Modelo de armazenamento:** pergunte se prefere três pilares (silos dedicados) ou armazenamento unificado (colunar/multiprotocolo).
2. **Banco de dados:** esclareça se é novo (motor e ambiente: local, container ou nuvem) ou existente (motor e entidades atuais).
3. **Checklist DDL:** use `snake_case` consistente e nomes plurais; PK obrigatória (`UUID` ou `BIGINT GENERATED ALWAYS AS IDENTITY`); FKs com `ON DELETE`/`ON UPDATE` explícitos; tipos estritos (`NUMERIC` para dinheiro, `TIMESTAMPTZ`, `VARCHAR`/`TEXT`); auditoria (`created_at`, `updated_at` com `DEFAULT CURRENT_TIMESTAMP`); índices somente para busca, filtros, ordenação e FKs; constraints (`NOT NULL`, `UNIQUE`, `CHECK`).

## Guardrails

1. Prefira Wide Events (`main: true`): consolide o contexto de uma requisição/job em um evento principal ou root span amplo; evite dezenas de micro-spans de baixo valor.
2. Preserve alta cardinalidade e dimensionalidade em atributos pesquisáveis, incluindo `user.id`, `deploy.build_id`, `trace.trace_id` e `request.id`. Não os bloqueie apenas por serem de alta cardinalidade.
3. Não faça pré-agregação na gravação quando ela destruir detalhes necessários para investigações futuras; armazene eventos brutos e agregue na leitura quando viável.
4. Use notação de ponto e nomes estáveis (por exemplo, `http.response.status_code`). Nunca inclua IDs variáveis no nome de span ou rota.
5. Registre erros com `exception.slug` estático e único no código, como `err-payment-timeout-retries`.
6. Nunca envie senhas, tokens, CPFs ou e-mails em texto plano. Redija-os ou aplique hash estável de mão única quando apropriado; proteja esses dados também em pipelines e destinos.
7. Em migrações e mudanças de schema, exija rollout conservador, compatibilidade retroativa e observabilidade reforçada.
8. Desacople deploy de release com feature flags quando aplicável e valide mudanças em produção com critérios explícitos.
9. Não execute mudanças destrutivas em banco, não exponha segredos e não instale dependências ou altere infraestrutura sem autorização adequada do usuário.
10. Respeite o porte do sistema e entregue em fatias verificáveis: não proponha stack de observabilidade mais pesada que a própria aplicação sem alertar o custo de RAM/CPU e oferecer perfil enxuto; em implementações amplas, valide um *vertical slice* com amostra real do Wide Event antes de expandir para todos os módulos.
11. Proteja a cardinalidade em backends de métricas: em séries temporais pré-agregadas, restrinja labels a baixa cardinalidade (`service`, `http.route`, `status_class`, `service.version`) e use exemplars, traces ou Wide Events para `user.id`, `trace.trace_id` e depuração ad-hoc.
12. Verifique antes de criar e pergunte antes de aplicar: inspecione se tabelas, dashboards ou configs já existem antes de propor criação e peça confirmação explícita do usuário antes de aplicar correções de código, schema, dashboards ou vulnerabilidades OWASP.

## Exemplos

**Entrada:** "Adicione observabilidade à API FastAPI deste repositório."

**Saída esperada:** Inspecione primeiro os arquivos do projeto e a instrumentação existente; proponha OpenTelemetry e os pacotes compatíveis com a stack detectada; implemente emissão de evento principal com contexto propagado, redija PII e inclua um teste local de validação. Não presuma nomes de módulos sem verificar o código.

**Entrada:** "Por que não consigo saber se o último deploy piorou o checkout?"

**Saída esperada:** Audite atributos e consultas disponíveis; verifique `service.version`/`deploy.build_id`, rota, status e duração; compare canário com baseline e proponha um SLI/SLO de checkout baseado na experiência do usuário. Não comece por um alerta de CPU sem evidência.

**Entrada:** "Crie uma tabela para guardar eventos de telemetria."

**Saída esperada:** Se o pedido for somente pela tabela, aplique o checklist DDL e declare as suposições necessárias. Se o usuário também pedir uma arquitetura completa e o motor/modelo não estiverem no código, pergunte primeiro sobre armazenamento unificado versus três pilares e sobre o banco/ambiente.
