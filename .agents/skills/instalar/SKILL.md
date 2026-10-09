---
name: instalar
description: Cria ou reconfigura um Workspace privado do WedoOS, entrevistando o usuário sobre empresa, trabalho, marca, funil, módulos e integrações. Use na primeira execução ou quando o usuário pedir para instalar o sistema para uma organização.
---

# Instalar o WedoOS

Determine se o usuário está no produto-base ou num Workspace. No produto-base, crie uma pasta ou
repositório irmão a partir de `sistema/templates/workspace/`; nunca preencha contexto na distribuição.
Num Workspace existente, leia o contexto e preserve campos já preenchidos. Conduza uma pergunta por
vez. Não instale dependências nem conecte serviços sem necessidade.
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

Antes de criar, confirme nome, caminho, privacidade e se deve iniciar Git. Mostre um resumo antes de
escrever. Depois de aprovado, copie o template, as skills e os componentes de runtime necessários;
preencha apenas os arquivos cabíveis, gere `wedos.config.yaml` e `.wedos/origem.yaml`, valide a ponte
de skills e liste configurações opcionais ainda pendentes.

Não solicite tokens antecipadamente. Cada integração cuida da própria configuração na
primeira utilização.
