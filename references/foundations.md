# Fundamentos de Observabilidade e Modelo Mental

## Observabilidade como propriedade do software

Trate observabilidade como uma propriedade do software confiável: a equipe precisa conseguir investigar estados internos que não foram previstos antes de encontrá-los em produção. Em sistemas distribuídos, falhas parciais, dependências lentas e combinações novas de estado tornam insuficiente depender apenas de alertas predefinidos ou da intuição de poucas pessoas experientes.

Use a telemetria para validar a intenção do desenvolvedor contra o comportamento real do sistema. Uma implementação só está validada quando os dados permitem responder perguntas relevantes sobre o impacto de uma mudança, incluindo perguntas que não foram antecipadas no momento do deploy. Avalie isso qualitativamente: alguém da equipe consegue identificar uma regressão, explicar quem foi afetado e localizar a mudança responsável sem depender de um especialista específico?

## Cardinalidade e dimensionalidade

- **Cardinalidade** é o número de valores distintos de um atributo. `user.id`, `trace.trace_id` e `deploy.build_id` podem ter muitos valores distintos e, portanto, alta cardinalidade.
- **Dimensionalidade** é a variedade de combinações que surge ao cruzar atributos. Para `n` atributos binários, existem até $2^n - 1$ combinações não vazias: 4 atributos permitem 15 combinações; 8 permitem 255; 30 permitem 1.073.741.823 (cerca de 1,1 bilhão).
- Não confunda custo de indexação ou consulta de um backend específico com inutilidade dos dados. Preserve atributos de alta cardinalidade quando eles ajudam a encontrar usuários, builds, traces e outliers; selecione armazenamento e retenção de acordo com volume, consulta e orçamento.
- Evite pré-agregar ou remover dimensões na ingestão quando isso impedir perguntas futuras. Uma agregação pode ser recalculada a partir dos eventos brutos; os detalhes descartados não podem ser reconstruídos.

## Escolha do modelo de armazenamento

Os três pilares (métricas, logs e traces em ferramentas separadas) continuam úteis quando a equipe precisa observar infraestrutura ou dependências de terceiros, tem padrões operacionais existentes ou precisa de séries temporais agregadas e econômicas. O custo é a correlação entre silos: perguntas novas podem exigir joins manuais, mudanças de instrumentação ou conhecimento de como os sistemas de cada fornecedor se relacionam.

Para software próprio, em que a equipe controla o código e a instrumentação, considere eventos estruturados amplos em armazenamento colunar unificado. Um Wide Event ou canonical log pode reunir contexto de requisição, usuário, negócio, feature flags, dependências, erros e deploy; traces relacionados complementam a investigação de operações internas. Isso permite filtrar e agrupar por dimensões escolhidas durante a análise, sem prever cada consulta antes.

Decida com base em:

1. Quais perguntas de depuração e operação a equipe precisa responder, inclusive perguntas inesperadas.
2. Se os dados são de código próprio, infraestrutura ou serviços externos.
3. Volume, retenção, latência de consulta, custo e capacidades do backend.
4. Necessidade de correlação entre logs, métricas e traces e custo de manter essa correlação.

## Capacidades esperadas

Uma instrumentação útil permite comparar resultados por versão/build e estado de feature flag, localizar outliers e grupos afetados, investigar SLOs por rota ou usuário e responder perguntas novas sem exigir outro deploy apenas para adicionar um filtro. A capacidade de encontrar uma resposta deve ser compartilhada pela equipe, não concentrada em duas ou três pessoas que conhecem peculiaridades invisíveis do sistema.

## Software, manutenção e agentes de IA

Avalie qualidade em relação ao propósito e às restrições do sistema: uma startup e um veículo espacial não têm o mesmo orçamento de risco, latência ou operação. Para qualquer contexto, considere o custo do ciclo de vida; manutenção, incidentes e mudanças futuras frequentemente dominam o custo total, mesmo quando o primeiro desenvolvimento foi rápido.

Agentes de IA podem acelerar a produção de código e tornar a verificação o gargalo. Código gerado continua sujeito a comportamento não determinístico, estados raros e interações inesperadas em produção. Por isso, torne observável a intenção do agente e o resultado do sistema: registre contexto de execução, versão/build, flags, dependências, duração e resultado com controles de privacidade. Não presuma que testes locais ou aprovação do código provam o comportamento em produção.

## Referência de leitura

Use estes tópicos do Capítulo 1 de *Observability Engineering* (2ª edição) e a abertura do Capítulo 2 como contexto conceitual, não como texto a reproduzir:

- **Páginas 7–9:** observabilidade como propriedade de confiabilidade; diagnóstico de falhas parciais; alta cardinalidade; capacidades de investigação e introdução aos três pilares.
- **Páginas 11–15:** limites dos silos para depurar código próprio; armazenamento unificado de eventos estruturados; Wide Event em JSON e crescimento combinatório da dimensionalidade.
- **Páginas 16–18:** telemetria como validação da intenção do desenvolvedor, papel da produção na verificação de mudanças feitas com agentes e síntese entre os modelos de armazenamento.
- **Página 20:** qualidade contextual e custo de manutenção ao longo do ciclo de vida.
