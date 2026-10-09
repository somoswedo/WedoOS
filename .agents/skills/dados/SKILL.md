---
name: dados
description: Analisa arquivos, define métricas, cria planos de tracking, relatórios e experimentos com conclusões rastreáveis. Use para CSV, Excel, JSON, dashboards, KPIs, GA4, eventos, funis ou testes A/B.
---

# Dados unificados

Siga `../../../sistema/metodologia/contrato-de-skill.md`. Defina decisão, pergunta, unidade de análise,
período, população, fonte, significado das colunas e qualidade antes de
calcular. Escolha:

- Análise e relatório: `references/analise.md`.
- Tracking e eventos: `references/tracking.md`.
- Experimentos: `references/experimentos.md`.
- Para contratos de métricas, planos e relato reproduzível: `references/manual.md`.

Preserve o arquivo bruto. Documente transformações, filtros e limitações. Diferencie correlação,
causalidade e hipótese. Recomendações devem apontar para os dados que as sustentam.

## Método

Congele o bruto; produza dicionário; examine cobertura, duplicatas, ausências, tipos, extremos e
mudanças de instrumentação; defina denominadores; calcule baseline e intervalos quando relevantes;
segmente sem fazer cherry-picking; confronte explicações alternativas; gere artefato reproduzível.

## Saída

Apresente pergunta, método, dados usados, qualidade, resultados, visualizações necessárias,
interpretação, limitações, conclusão no nível de evidência correto e próxima decisão. Em experimento,
pré-defina hipótese, métrica primária, guardrails, população, alocação, duração e regra de parada.
