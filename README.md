# WedoOS

Sistema operacional reutilizável para empresas organizarem contexto, memória, propostas,
clientes, projetos, transcrições, conteúdo, marketing e operação comercial com agentes de IA.

Este repositório é o **produto-base**. Ele não deve armazenar dados reais de nenhuma
empresa instalada. Cada organização trabalha em um repositório privado separado, criado por
`/instalar`, chamado de Workspace.

## Começar

1. Clone o WedoOS e abra a pasta no Codex ou Claude Code.
2. Execute `/instalar` e escolha onde criar o Workspace privado.
3. Responda à entrevista; os dados são escritos no Workspace, não neste repositório.
4. Abra o Workspace para trabalhar e use `/iniciar` e `/atualizar`.

O clone não executa scripts nem instala integrações automaticamente. Dependências e
credenciais são configuradas somente quando uma capacidade precisar delas.

## Princípios

- Uma informação tem uma fonte de verdade.
- Transcrição bruta nunca é sobrescrita.
- Resumo, histórico e tarefa mantêm referência à fonte.
- Aspas só contêm falas literais verificadas.
- Roteiros de sites, decks e documentos precisam de aprovação antes da geração.
- O futuro CRM lê os arquivos do sistema; ele não cria uma base paralela.

## Produto e instalação

- `.agents/skills/`: capacidades canônicas distribuídas.
- `sistema/schemas/`: contratos de dados mantidos pelo produto.
- `sistema/templates/workspace/`: esqueleto limpo de uma instalação.
- `sistema/templates/entidade/`: esqueleto de proposta, cliente ou projeto.
- `sistema/metodologia/`: regras compartilhadas pelas skills.
- `sistema/evals/`: cenários de avaliação.
- `docs/`: arquitetura, segurança, atualização e roadmap.

Um Workspace contém `contexto/`, `memoria/`, `propostas/`, `clientes/`, `projetos/`,
`transcricoes/`, `crm/` e sua própria configuração privada.
