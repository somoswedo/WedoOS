# Arquitetura: produto e Workspace

## WedoOS

Produto-base privado. Guarda skills, schemas, templates, metodologia, avaliações, documentação e
migrações. Pode ser compartilhado individualmente pelo proprietário e não guarda contexto ou operação
de uma empresa real.

## Workspace

Repositório privado de uma organização. Guarda contexto, memória, entidades, fontes, transcrições,
entregáveis e visões derivadas. Recebe uma cópia versionada das skills e do runtime necessário.

## Atualização

`/sincronizar` compara a versão declarada em `wedos.config.yaml` com a distribuição escolhida.
Pode atualizar `.agents/skills/`, schemas, metodologia e templates. Não substitui `contexto/`,
`memoria/`, entidades ou assets. Mudança estrutural exige backup, preview e migração explícita.

## Nomes

O produto é `WedoOS`. Um Workspace pode se chamar `WedoOS-Workspace` ou
`NomeDaEmpresa-Workspace`. O nome do repositório não determina a identidade da empresa.
