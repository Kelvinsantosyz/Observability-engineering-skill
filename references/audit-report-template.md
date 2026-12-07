# Template de Relatório de Auditoria

Use exatamente esta estrutura. Cada achado cita **evidência** (arquivo:linha, trecho de config ou saída de comando). Sem evidência, o item vai em "Não verificado".

## 1. Resumo (máx. 6 linhas)

- Escopo auditado (serviços, repositórios, ambientes) e commit/versão.
- Edição do OWASP Top 10 usada como referência.
- Nota geral: Crítico / Alto / Médio / Baixo, com a contagem de achados por severidade.
- Os 3 achados mais importantes.

## 2. Contexto detectado

| Item | Encontrado | Não encontrado |
| :--- | :--- | :--- |
| Linguagem/framework | | |
| Banco/filas/migrations | | |
| Tabelas de telemetria/auditoria existentes | | |
| Telemetria atual (OTel, logs, agentes) | | |
| Dashboards e alertas | | |
| Restrições de recursos (RAM/CPU) | | |

## 3. Cinco testes de observabilidade real

Para cada teste: **Passa / Passa parcialmente / Falha**, com evidência.

1. **Ownership:** o time percebe o efeito do último deploy em minutos?
2. **Depuração compartilhada:** qualquer pessoa da equipe investiga um incidente, ou só quem "conhece o sistema"?
3. **Mistérios normalizados:** existem problemas recorrentes tratados como "é assim mesmo"?
4. **Fatiamento:** é possível agrupar por `user.id`, `deploy.build_id`, `feature_flag.*` e `http.route` sem pré-indexar?
5. **Confiança em deploys:** deploys são validados com critério explícito em produção?

## 4. Achados técnicos

Uma linha por achado, ordenados por severidade.

| ID | Sev. | Categoria | Achado | Evidência | Correção sugerida | Esforço (P/M/G) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | | Cardinalidade / Estrutura / PII / Erros / Nomes / SLO | | | | |

Verificações mínimas: atributos de alta cardinalidade ausentes; métricas pré-agregadas em excesso; logs não estruturados; IDs em nome de span/rota; PII em texto plano; erros sem `exception.slug`; nomes inconsistentes com [stacks-and-schema.md](stacks-and-schema.md); SDK sem shutdown/batching/amostragem; ausência de testes de contrato e de redação.

## 4b. Mapa de tags

Uma linha por tag, atributo, span, métrica ou log **faltante ou incorreto**, indicando onde deve entrar e por quê. Severidade conforme o critério do `SKILL.md` (Crítico / Alto / Médio / Baixo).

| Sev. | Arquivo:linha | Tag / atributo | Tipo | Por quê | Convenção |
| :--- | :--- | :--- | :--- | :--- | :--- |
| | | | span / atributo / métrica / log / evento | | OTel semconv / própria (`app.*`) |

## 5. Segurança (OWASP) do pipeline de telemetria

| ID | Sev. | OWASP | Componente | Achado | Evidência | Correção |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| S-01 | | | | | | |

Use o checklist de [slo-sla-and-owasp.md](slo-sla-and-owasp.md). Marque categorias sem achado como "verificado, sem achados" para distinguir de "não verificado".

## 6. SLI/SLO propostos (se aplicável)

Por jornada crítica: definição de evento elegível, evento bom, SLO, janela, SLA (se existir) e política de alerta por burn rate.

## 7. Plano priorizado

| Ordem | PR | Itens (IDs) | Esforço | Risco | Como validar |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | | | | | |

Regras: PRs pequenos e independentes; correções de segurança Crítico/Alto primeiro; nada de reescrita big-bang.

## 8. Não verificado

Liste o que não foi possível checar (ambiente de produção, segredos externos, serviços de terceiros) e por quê.

## 9. Próximo passo

Termine com **uma** pergunta: quais IDs do plano o usuário quer que sejam aplicados agora.

## Critério de "pronto"

- Todos os achados têm ID, severidade e evidência com arquivo:linha (ou comando/config quando não houver linha).
- O mapa de tags cobre todos os perfis detectados no repositório.
- As 5 seções de verificação (testes, técnico, OWASP, SLO, não verificado) estão presentes, mesmo que vazias.
- Nenhuma alteração foi aplicada antes da confirmação do usuário.
