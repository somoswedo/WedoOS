# Inventário de origem e destino

Este arquivo controla cobertura funcional. “Fundida” significa que a capacidade foi reescrita dentro
de uma skill canônica; não que o texto ou a implementação original foi copiado.

## RatosOS / ccos-ratos

| Origem | Destino WedoOS | Estado |
|---|---|---|
| setup | instalar | fundida |
| iniciar | iniciar | fundida |
| atualizar | atualizar | fundida |
| mapear | mapear-rotinas | fundida |
| novo-projeto | nova-entidade | fundida e ampliada |
| carrossel | conteudo | fundida |
| publicar-instagram | conteudo/publicacao | fundida, integração sob demanda |
| compartilhar | núcleo futuro | pendente |
| syncar | sincronizar | fundida e adaptada à separação produto/Workspace |
| faxina | governança futura | pendente |

## MazyOS

| Origem | Destino WedoOS | Estado |
|---|---|---|
| instalar | instalar | fundida e ampliada |
| abrir | iniciar | fundida |
| atualizar / salvar | atualizar | fundida |
| novo-projeto | nova-entidade | fundida |
| mapear-rotinas | mapear-rotinas | fundida e ampliada |
| carrossel / aprovar-post / publicar-tema | conteudo | fundida |
| seo | seo | fundida e ampliada |
| anuncio-google / relatorio-ads | anuncios | fundida e ampliada |
| responder-avaliacoes | seo/local | parcialmente fundida; ação externa sob demanda |
| analisar-dados | dados | fundida e ampliada |
| email-profissional | comunicação futura | pendente |

## Capacidades nativas acrescentadas pelo WedoOS

| Capacidade | Skill | Motivo |
|---|---|---|
| validação de instalação | validar-workspace | detectar estrutura, segurança e versão antes de operar |
| atualização protegida | sincronizar | receber melhorias do produto sem tocar nos dados da empresa |

## Marketing Skills

| Origens | Destino WedoOS | Estado |
|---|---|---|
| seo-audit, ai-seo, programmatic-seo, schema-markup | seo | fundida |
| paid-ads, ad-creative | anuncios | fundida |
| content-strategy, social-content, copy-editing | conteudo | fundida |
| product-marketing-context, site-architecture, copywriting, page-cro | sites | fundida |
| form-cro, signup-flow-cro, onboarding-cro, popup-cro, paywall-upgrade-cro | sites/crescimento | fundida em nível de método; referências especializadas ainda podem crescer |
| customer-research, sales-enablement, competitor-alternatives | comercial | fundida |
| analytics-tracking, ab-test-setup | dados | fundida |
| launch-strategy, pricing-strategy, referral-program, lead-magnets, free-tool-strategy | crescimento | fundida |
| churn-prevention, email-sequence | crescimento | fundida |
| revops | revops | fundida e adaptada ao CRM derivado |
| marketing-ideas, marketing-psychology | crescimento/conteudo | princípios fundidos; catálogo detalhado pendente |
| cold-email | comercial/comunicação futura | princípios fundidos; playbook dedicado pendente |

## Regra de cobertura

Uma capacidade só muda para “fundida” quando há gatilho, entradas, workflow, saída, riscos e pelo
menos um cenário de avaliação. Integração externa não é instalada apenas porque a capacidade existe.
Pendência não impede o núcleo; orienta a próxima rodada de implementação.
