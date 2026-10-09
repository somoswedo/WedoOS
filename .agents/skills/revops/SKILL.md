---
name: revops
description: Define e mantém funil, etapas, qualificação, scoring, routing, dados comerciais, tarefas, recebimentos e handoffs que alimentarão o CRM. Use para pipeline, CRM, operação de receita ou higiene comercial.
---

# RevOps do WedoOS

Siga `../../../sistema/metodologia/contrato-de-skill.md`. O repositório é a fonte de verdade; o CRM
é uma visão gerada e nunca deve ser editado como base paralela. Escolha:

- Ciclo de vida, etapas e saídas: `references/funil.md`.
- Qualificação, scoring e routing: `references/scoring.md`.
- Governança, tarefas, recebimentos e indicadores: `references/operacao.md`.
- Para modelo derivado, atualização e painel: `references/manual.md`.

Antes de mudar etapa, confirme que os critérios de entrada e saída foram cumpridos. Toda mudança
material registra data, responsável e fonte. Não derive pagamento recebido apenas do vencimento.

## Modelo mínimo do negócio

Mantenha empresa/contato, tipo de oferta, etapa, temperatura, valor, probabilidade, previsão,
responsável, próximo passo com data, última interação, tarefas, documentos, condições, parcelas,
histórico e fontes. Campos calculados devem declarar fórmula. Campos desconhecidos continuam
desconhecidos; não use zero como substituto.

## Governança

Defina critérios observáveis de entrada e saída por etapa, SLA de resposta e follow-up, regras de
deduplicação, stale deal, routing, handoff e encerramento. Mudanças automáticas materiais entram numa
fila de revisão. Gere indicadores de pipeline, conversão, ciclo e receita somente com denominadores,
período e tratamento de negócios abertos explicitados.
