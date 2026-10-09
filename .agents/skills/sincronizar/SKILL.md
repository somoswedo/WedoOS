---
name: sincronizar
description: Atualiza um Workspace a partir de uma versão do WedoOS sem sobrescrever dados da empresa. Use quando o usuário pedir para atualizar skills, schemas, metodologia ou compatibilidade do Workspace.
---

# Sincronizar Workspace

Confirme que o diretório atual contém `wedos.config.yaml` e `.wedos/origem.yaml`. Resolva a origem e
a versão desejada do WedoOS. Nunca atualize diretamente contexto, memória, entidades, transcrições,
assets, entregas ou segredos.

1. Leia versão instalada, versão alvo e changelog/migrações.
2. Faça backup dos arquivos de runtime que serão substituídos.
3. Compare skills, schemas, templates e metodologia; classifique adição, modificação e remoção.
4. Mostre o diff resumido, incompatibilidades e migrações necessárias.
5. Aguarde aprovação.
6. Atualize runtime, preserve customizações identificadas e aplique migrações versionadas.
7. Valide links, frontmatter, schemas e boot.
8. Registre versão, data e resultado em `.wedos/origem.yaml` e no histórico técnico.

Se o Workspace modificou uma skill distribuída, não sobrescreva silenciosamente: ofereça manter,
fundir ou mover a customização para uma extensão local. Em falha, restaure o backup e informe o estado.
