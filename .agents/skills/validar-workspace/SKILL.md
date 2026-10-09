---
name: validar-workspace
description: Verifica estrutura, segurança, versões, links e dados mínimos de um Workspace WedoOS. Use depois da instalação, sincronização, migração ou quando o sistema parecer inconsistente.
---

# Validar Workspace

Faça verificações somente leitura por padrão:

- presença e sintaxe de `wedos.config.yaml` e `.wedos/origem.yaml`;
- diretórios obrigatórios e arquivos de boot;
- descoberta das skills e correspondência entre pasta e `name`;
- referências locais e schemas disponíveis;
- compatibilidade entre versão do engine e schema;
- ausência de tokens, chaves, `.env` ou transcrições privadas rastreadas;
- registros com IDs únicos, tipos válidos e fontes resolvíveis;
- índices e CRM identificados como derivados;
- symlink de compatibilidade com Claude quando habilitado.

Entregue relatório por severidade: bloqueador, erro, alerta e sugestão. Para correções, mostre o plano
antes de escrever. Nunca “conserte” removendo dados ou regenerando histórico sem autorização.
