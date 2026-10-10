---
name: instalar
description: Cria ou reconfigura um Workspace privado do WedoOS, entrevistando o usuário sobre empresa, trabalho, marca, funil, módulos e integrações. Use na primeira execução ou quando o usuário pedir para instalar o sistema para uma organização.
---

# Instalar o WedoOS

Instale na própria raiz aberta. O fluxo esperado é o usuário clonar WedoOS usando o nome desejado para
o Workspace, abrir essa pasta e executar `/instalar`. Não crie pasta filha, repositório irmão,
submódulo nem segunda cópia das skills.

Detecte o estado:

- Sem `wedos.config.yaml`: clone limpo a transformar em Workspace.
- Com `wedos.config.yaml`: Workspace existente a reconfigurar; preserve dados preenchidos.

Conduza uma pergunta por vez. Não instale dependências nem conecte serviços sem necessidade.
Use `references/entrevista.md` para aprofundar cada bloco sem transformar a instalação em formulário.

Reúna e confirme:

1. Empresa, modelo de negócio, equipe e entregas.
2. Preferências de trabalho e comunicação.
3. Prioridades e prazos atuais.
4. Marca principal e local dos assets.
5. Processo comercial, etapas, temperaturas e probabilidades.
6. Módulos desejados: comercial, transcrições, sites, conteúdo, SEO, anúncios,
   dados, crescimento e integrações.
7. Codex, Claude Code ou ambos.

Antes de escrever, confirme organização, nome do Workspace, privacidade, remoto privado desejado e
conta/organização do GitHub. Mostre um resumo. Depois da aprovação:

1. Expanda `sistema/templates/workspace/` na raiz sem substituir arquivos preenchidos.
2. Preencha contexto e `wedos.config.yaml` apenas com informações confirmadas.
3. Renomeie o remoto atual `origin` para `upstream`, preservando a URL do WedoOS.
4. Crie ou conecte o repositório privado do Workspace como novo `origin`, somente com autorização.
5. Faça commit inicial da instalação e push após mostrar arquivos e destino.
6. Valide boot, skills, schemas, remotos e ausência de segredos.

Se `origin` e `upstream` já existirem, não os recrie. Nunca envie dados a `upstream`. O WedoOS-base
permanece sem diretórios operacionais, reduzindo conflitos quando o Workspace recebe atualizações.

Não solicite tokens antecipadamente. Cada integração cuida da própria configuração na
primeira utilização.
