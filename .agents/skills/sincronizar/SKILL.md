---
name: sincronizar
description: Atualiza um Workspace a partir de uma versão do WedoOS sem sobrescrever dados da empresa. Use quando o usuário pedir para atualizar skills, schemas, metodologia ou compatibilidade do Workspace.
---

# Sincronizar Workspace

Confirme que a raiz contém `wedos.config.yaml`, `.wedos/origem.yaml` e os remotos `origin` e
`upstream`. `origin` é o Workspace privado; `upstream` é o WedoOS-base. Nunca envie commits do
Workspace para `upstream` nem atualize diretamente contexto, memória, entidades, transcrições,
assets, entregas ou segredos durante a sincronização.

1. Exija árvore limpa ou identifique mudanças locais e pare antes de misturá-las.
2. Busque `upstream` e compare a versão instalada com `upstream/main`.
3. Mostre commits, arquivos afetados, conflitos prováveis e migrações.
4. Faça backup quando houver migração estrutural e aguarde aprovação.
5. Integre `upstream/main` por merge, preservando a história das duas linhas.
6. Aplique migrações aprovadas e resolva conflitos sem apagar dados operacionais.
7. Valide links, frontmatter, schemas, boot, remotos e segurança.
8. Registre versão e resultado; faça push somente para `origin`, após confirmação.

Se o Workspace modificou um arquivo também alterado no WedoOS, ofereça manter, fundir ou mover a
customização para extensão local. Em falha, aborte o merge quando seguro ou restaure o backup e
informe o estado exato.
