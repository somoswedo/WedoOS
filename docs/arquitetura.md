# Arquitetura: produto e Workspace

## WedoOS

Produto-base privado. Guarda skills, schemas, templates, metodologia, avaliações, documentação e
migrações. Pode ser compartilhado individualmente pelo proprietário e não guarda contexto ou operação
de uma empresa real.

## Workspace

Clone do WedoOS transformado, na própria raiz, em repositório privado de uma organização. Guarda
runtime e dados operacionais no mesmo checkout, sem pasta interna, submódulo ou cópia paralela.

O clone começa com `origin` apontando para WedoOS. `/instalar` renomeia esse remoto para `upstream`
e configura o repositório privado da organização como novo `origin`.

## Atualização

`/sincronizar` compara o clone com `upstream/main`, mostra o diff e integra as mudanças por merge.
Como o produto-base não contém diretórios operacionais, atualizações normais não tocam `contexto/`,
`memoria/` ou entidades. Mudança estrutural exige backup, preview e migração explícita. Push é feito
somente para `origin`.

## Nomes

O produto é `WedoOS`. Um Workspace pode se chamar `WedoOS-Workspace` ou
`NomeDaEmpresa-Workspace`. O nome do repositório não determina a identidade da empresa.
