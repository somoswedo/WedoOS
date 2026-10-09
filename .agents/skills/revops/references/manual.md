# Manual de RevOps e CRM derivado

## Entidades e identidade

Use IDs estáveis para organização, pessoas, oportunidade, projeto, documento, tarefa e recebimento.
Defina como mesclar duplicatas sem perder histórico. Uma organização pode ter várias oportunidades;
uma oportunidade ganha pode originar um cliente/projeto preservando vínculos.

## Etapas

Cada etapa precisa de propósito, entrada, ações esperadas, saída, probabilidade padrão, SLA e motivo
de saída. Etapas não devem misturar estado comercial com estado de entrega. “Standby” registra data e
gatilho de retorno; “perdido” exige motivo controlado e comentário livre opcional.

## Próximo passo e tarefas

Todo negócio aberto tem próximo passo acionável, responsável e data. Tarefa registra estado, prazo,
conclusão e fonte. Alertas diferenciam vencido, vence hoje e vence em breve. Atividade concluída não
deve desaparecer: vira histórico.

## Recebimentos

Armazene parcela, condição, vencimento, valor, estado, data recebida e evidência. Calcule contratado,
recebido, a receber e atrasado separadamente. Mudança de vencimento preserva versão anterior. Nunca
marque como pago por inferência.

## Métricas

- Pipeline aberto: soma de valores conhecidos em etapas abertas elegíveis.
- Previsão ponderada: valor × probabilidade definida, identificando valores ausentes.
- Conversão: ganhos / decisões no período, com coorte ou regra explicitada.
- Ciclo: diferença entre entrada válida e ganho, informando mediana além da média quando possível.
- Entradas: oportunidades que ingressaram no funil no período, não todas as existentes.

## Atualização por transcrição

Extraia candidatos a fatos, tarefas, valores, datas, decisões e mudanças de etapa com citação. Mostre
diff antes de aplicar alterações materiais. Após aprovação, atualize arquivos canônicos, acrescente
histórico imutável e regenere a visão. Itens ambíguos ficam numa fila de revisão.

## Painel

O painel oferece busca, filtros, funil, financeiro e detalhe; exibe fonte/última atualização e nunca
oculta ausência de dados. Cards mostram apenas o necessário para decisão; detalhes guardam documentos,
parcelas, tarefas e linha do tempo. A geração deve ser determinística e reproduzível.
