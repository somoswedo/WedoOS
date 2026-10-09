# Manual de dados, tracking e experimentos

## Contrato da métrica

Para cada KPI registre nome, pergunta, fórmula, numerador, denominador, unidade, população, janela,
fuso, fonte, filtros, exclusões, proprietário e atualização. Uma mesma palavra como “conversão” pode
representar métricas diferentes; nunca compare antes de reconciliar definições.

## Plano de análise

Escreva decisão e hipóteses antes de explorar. Defina baseline e comparação válida. Faça perfil dos
dados, reconcilie totais com a fonte, examine coortes e segmentos relevantes e teste robustez. Marque
análises exploratórias para evitar certeza retrospectiva.

## Plano de eventos

Eventos representam ações de negócio, não cada clique disponível. Use nomes consistentes, propriedades
necessárias, identidade, timestamp, origem, consentimento, ambiente e versão. Crie tabela com evento,
gatilho exato, propriedades, exemplo, destino, responsável e teste. Valide duplicação, ordem, perda,
UTMs, cross-domain e exclusão de tráfego interno.

## Experimentos

Defina unidade de randomização, hipótese, controle, variante, métrica primária, guardrails, MDE ou
efeito relevante, poder/amostra, duração mínima e regra de decisão. Planeje contaminação, sazonalidade,
novidade e múltiplas comparações. Não interrompa ao primeiro resultado favorável.

## Relato

Publique versão dos dados/código, período, exclusões, resultado absoluto e relativo, incerteza,
efeitos adversos, segmentos pré-definidos, limitações e decisão. Resultado inconclusivo é aprendizado,
não licença para declarar que não há efeito.
