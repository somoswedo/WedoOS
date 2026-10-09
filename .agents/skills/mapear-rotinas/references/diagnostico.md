# Diagnóstico de rotinas

Para cada rotina capture: nome, objetivo, gatilho, frequência, volume, participantes, entradas,
decisões, regras, exceções, ferramentas, permissões, dados sensíveis, saída, destinatário, SLA, retrabalho,
erros comuns, custo aproximado, satisfação e evidência de sucesso.

## Classificação

- **Eliminar:** não produz valor ou existe por hábito.
- **Simplificar:** processo tem etapas, aprovações ou formatos desnecessários.
- **Padronizar:** decisão é repetida, mas ainda depende de julgamento explícito.
- **Assistir:** IA prepara, humano revisa ou decide.
- **Automatizar:** regras e exceções estão maduras, risco é controlado e rollback existe.

## Priorização

Compare frequência × tempo × dor × impacto × padronização × risco. Penalize dependência frágil,
falta de proprietário e dados ruins. Prefira primeiro fluxos reversíveis, observáveis e com revisão.

## Desenho futuro

Defina gatilho, skill canônica, dados lidos, artefatos escritos, integrações, checkpoints, fallback,
logs, métrica e dono. Decida se é extensão de família existente, nova referência, skill nova ou automação.
Só crie skill separada quando gatilho e resultado forem semanticamente distintos.
