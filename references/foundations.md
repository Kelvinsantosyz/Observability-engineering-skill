# Fundamentos de Observabilidade e Modelo Mental

## Observabilidade como propriedade do software

Trate observabilidade como uma propriedade do software confiável: a equipe precisa conseguir investigar estados internos que não foram previstos antes de encontrá-los em produção. Em sistemas distribuídos, falhas parciais, dependências lentas e combinações novas de estado tornam insuficiente depender apenas de alertas predefinidos ou da intuição de poucas pessoas experientes.

Use a telemetria para validar a intenção do desenvolvedor contra o comportamento real do sistema. Uma implementação só está validada quando os dados permitem responder perguntas relevantes sobre o impacto de uma mudança, incluindo perguntas que não foram antecipadas no momento do deploy. Avalie qualitativamente: alguém da equipe consegue identificar uma regressão, explicar quem foi afetado e localizar a mudança responsável sem depender de um especialista específico?

## Cardinalidade e dimensionalidade

- **Cardinalidade** é o número de valores distintos de um atributo. `user.id`, `trace.trace_id` e `deploy.build_id` podem ter muitos valores distintos e, portanto, alta cardinalidade.
- **Dimensionalidade** é a variedade de combinações que surge ao cruzar atributos. Para `n` atributos binários, existem até $2^n - 1$ combinações não vazias: 4 atributos permitem 15; 8 permitem 255; 30 permitem 1.073.741.823 (cerca de 1,1 bilhão).
- Não confunda custo de indexação ou consulta de um backend específico com inutilidade dos dados. Preserve atributos de alta cardinalidade quando ajudam a encontrar usuários, builds, traces e outliers; escolha armazenamento e retenção conforme volume, consulta e orçamento.
- Evite pré-agregar ou remover dimensões na ingestão quando isso impedir perguntas futuras. Uma agregação pode ser recalculada a partir dos eventos brutos; os detalhes descartados não podem ser reconstruídos.
- Alta cardinalidade tem custo real em backends de métricas (séries temporais). A regra prática está em [stacks-and-schema.md](stacks-and-schema.md).

## Escolha do modelo de armazenamento

Os três pilares (métricas, logs e traces em ferramentas separadas) continuam úteis quando a equipe precisa observar infraestrutura ou dependências de terceiros, tem padrões operacionais existentes ou precisa de séries temporais agregadas e econômicas. O custo é a correlação entre silos: perguntas novas podem exigir joins manuais, mudanças de instrumentação ou conhecimento de como os sistemas de cada fornecedor se relacionam.

Para software próprio, em que a equipe controla o código e a instrumentação, considere eventos estruturados amplos em armazenamento colunar unificado. Um Wide Event ou canonical log reúne contexto de requisição, usuário, negócio, feature flags, dependências, erros e deploy; traces relacionados complementam a investigação de operações internas. Isso permite filtrar e agrupar por dimensões escolhidas durante a análise, sem prever cada consulta antes.

Não há vencedor universal. Decida com base em:

1. Quais perguntas de depuração e operação a equipe precisa responder, inclusive as inesperadas.
2. Se os dados são de código próprio, infraestrutura ou serviços externos.
3. Volume, retenção, latência de consulta, custo e capacidades do backend.
4. Necessidade de correlação entre logs, métricas e traces e custo de manter essa correlação.
5. Requisitos de privacidade e conformidade (LGPD, retenção, acesso).

## Capacidades esperadas

Uma instrumentação útil permite comparar resultados por versão/build e estado de feature flag, localizar outliers e grupos afetados, investigar SLOs por rota ou usuário e responder perguntas novas sem exigir outro deploy apenas para adicionar um filtro. A capacidade de encontrar uma resposta deve ser compartilhada pela equipe, não concentrada em poucas pessoas que conhecem peculiaridades invisíveis do sistema.

## Core Analysis Loop

1. Observe uma anomalia (SLO, alerta, relato de usuário).
2. Confirme nos dados, delimitando janela e população afetada.
3. Agrupe e compare por dimensões de alta cardinalidade (build, flag, rota, tipo de usuário, região).
4. Isole a causa provável e formule uma hipótese testável.
5. Teste a hipótese com nova consulta; repita até explicar.

## Software, manutenção e agentes de IA

Avalie qualidade em relação ao propósito e às restrições do sistema: uma startup e um sistema crítico de segurança não têm o mesmo orçamento de risco, latência ou operação. Considere o custo do ciclo de vida; manutenção, incidentes e mudanças futuras frequentemente dominam o custo total.

Agentes de IA podem acelerar a produção de código e tornar a verificação o gargalo. Código gerado continua sujeito a comportamento não determinístico, estados raros e interações inesperadas em produção. Torne observável a intenção do agente e o resultado do sistema: registre contexto de execução, versão/build, flags, dependências, duração e resultado com controles de privacidade. Não presuma que testes locais ou aprovação do código provam o comportamento em produção.

## Leitura complementar

- *Observability Engineering* (Majors, Fong-Jones, Miranda): observabilidade, alta cardinalidade, Wide Events, SLOs orientados a eventos.
- Site Reliability Workbook (Google): alertas por burn rate.
- Documentação do OpenTelemetry: convenções semânticas e Collector.

Use como contexto conceitual; não reproduza trechos.
