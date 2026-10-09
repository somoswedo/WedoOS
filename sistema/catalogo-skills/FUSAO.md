# Matriz de fusão de capacidades

O objetivo é preservar todas as capacidades úteis, não todos os arquivos originais.

## Famílias canônicas

| Família | Capacidades combinadas |
|---|---|
| Núcleo | instalar, iniciar, atualizar, sincronizar, faxina, compartilhar |
| Entidades | nova proposta, novo cliente, novo projeto, converter e arquivar |
| Conhecimento | registrar reunião, processar transcrições, pesquisa de cliente, fontes |
| Comercial | dossiê, proposta, sales enablement, versionamento, citações |
| Sites | contexto de produto, arquitetura, copywriting, CRO e analytics |
| Conteúdo | estratégia, social, carrossel, publicação e reaproveitamento |
| SEO | auditoria, SEO local, GEO/AI, schema e programático |
| Anúncios | estratégia, Google, Meta, criativos, rastreamento e relatório |
| Crescimento | lançamento, preços, referral, lead magnets, retenção e e-mail |
| Dados | análise, KPIs, experimentos e relatórios |
| RevOps | funil, scoring, routing, tarefas, recebimentos e futuro CRM |

## Famílias implementadas

- `seo`
- `anuncios`
- `conteudo`
- `sites`
- `comercial`
- `dados`
- `crescimento`
- `revops`

Cada família funciona como roteador enxuto. Os modos detalhados ficam em `references/` e só
devem ser lidos quando o pedido correspondente exigir.

## Critério por skill

Para cada fusão, registre: objetivo, gatilhos, entradas, melhores partes das fontes, lacunas,
conflitos, workflow canônico, saídas, confirmações externas e cenários de avaliação.

Consulte `INVENTARIO.md` para proveniência e cobertura. Uma família não deve alegar que substitui
uma origem enquanto capacidades relevantes estiverem marcadas como pendentes.

## Princípios de fusão

1. Um nome canônico por intenção do usuário; modos especializados vivem em referências.
2. Conservar o melhor workflow, não a redação nem peculiaridades acidentais da origem.
3. Resolver conflitos em favor de rastreabilidade, segurança, contexto e possibilidade de revisão.
4. Não instalar dependências ou ativar integrações no clone; configurar no primeiro uso autorizado.
5. Fazer ações externas em duas fases: preparar/mostrar e executar após confirmação.
6. Promover aprendizados específicos da organização para seu Workspace, sem contaminar regras gerais.
7. Validar com cenários realistas e casos adversos antes de considerar a fusão concluída.
