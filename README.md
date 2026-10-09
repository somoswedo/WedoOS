# WedoOS

Sistema operacional reutilizável para empresas trabalharem com agentes de IA sem espalhar contexto,
decisões e dados comerciais por conversas isoladas.

O WedoOS reúne skills para operação, propostas, projetos, transcrições, conteúdo, SEO, mídia paga,
sites, dados, crescimento e RevOps. A distribuição permanece genérica; cada empresa usa um
**Workspace privado** separado.

> Acesso: repositório privado. O proprietário concede acesso individualmente pelo GitHub.

> Status: versão inicial em desenvolvimento. Schemas e fluxos ainda podem mudar antes da primeira
> versão estável.

## Produto e Workspace

```text
WedoOS                         Empresa-Workspace
├── skills                    ├── contexto
├── schemas                   ├── memoria
├── templates       ───────▶  ├── propostas
├── metodologia               ├── clientes
├── avaliações                ├── projetos
└── migrações                 ├── transcricoes
                              └── crm
```

O repositório WedoOS não deve conter clientes, transcrições, identidade visual, estratégia ou
credenciais de uma empresa instalada. Esses dados pertencem exclusivamente ao Workspace.

## Por que existe

- Contexto empresarial durável e revisável.
- Uma fonte de verdade para propostas, clientes e projetos.
- Transcrições preservadas e conhecimento promovido somente após revisão.
- Citações e decisões rastreáveis até a fonte.
- Skills especializadas sem duplicação de capacidades.
- CRM derivado dos mesmos arquivos, em vez de uma base paralela.
- Atualizações do sistema sem substituir os dados da empresa.

## Começo rápido

1. Clone este repositório.
2. Abra a pasta no Codex ou Claude Code.
3. Execute `/instalar`.
4. Escolha o nome, caminho e privacidade do novo Workspace.
5. Responda à entrevista inicial.
6. Abra o Workspace criado e execute `/iniciar`.

O clone não executa scripts, instala dependências ou conecta serviços automaticamente. Cada
integração é configurada quando uma capacidade realmente precisar dela.

## Comandos principais

| Comando | Função |
|---|---|
| `/instalar` | Cria um Workspace e configura a organização por entrevista. |
| `/iniciar` | Abre uma sessão mostrando continuidade, prazos e prioridades. |
| `/atualizar` | Propõe alterações de memória e contexto ao encerrar o trabalho. |
| `/sincronizar` | Atualiza o runtime do Workspace com preview, backup e validação. |
| `/validar-workspace` | Verifica estrutura, versões, schemas, links e segurança. |
| `/nova-entidade` | Cria proposta, cliente ou projeto com ID e arquivos canônicos. |
| `/processar-transcricoes` | Extrai fatos, tarefas, decisões e citações com fontes. |
| `/planejar-entregavel` | Aprova a narrativa página a página antes da produção. |
| `/gerar-proposta` | Produz proposta a partir de roteiro e dados aprovados. |
| `/mapear-rotinas` | Identifica o que eliminar, simplificar, assistir ou automatizar. |

## Famílias de capacidades

- **Comercial:** pesquisa, qualificação, proposta, sales enablement e handoff.
- **Conteúdo:** estratégia, produção, carrossel, revisão e publicação.
- **SEO:** técnico, editorial, local, programático, schema e visibilidade em IA.
- **Anúncios:** estratégia, campanhas, criativos, mensuração e otimização.
- **Sites:** contexto, arquitetura, copy, CRO, construção e QA.
- **Dados:** análise, tracking, métricas e experimentos.
- **Crescimento:** lançamento, preço, aquisição, lifecycle e retenção.
- **RevOps:** funil, scoring, routing, tarefas, recebimentos e CRM derivado.

Consulte `sistema/catalogo-skills/INVENTARIO.md` para cobertura e pendências das fontes estudadas.

## Princípios operacionais

- Informação material possui fonte e data.
- Transcrição bruta nunca é sobrescrita.
- Aspas contêm somente fala literal verificável.
- Fato, cálculo, observação, inferência e hipótese são diferentes.
- Ação externa relevante exige preview e confirmação.
- Referência de layout não se torna identidade visual automaticamente.
- Site, deck ou documento multipágina exige storyboard aprovado.
- Assinatura, vencimento e recebimento são eventos distintos.
- O CRM é uma visão; registros do Workspace são a fonte de verdade.

## Estrutura do repositório

```text
.agents/skills/                  skills canônicas e referências
sistema/schemas/                 contratos de dados
sistema/templates/workspace/     instalação limpa
sistema/templates/entidade/      proposta, cliente e projeto
sistema/metodologia/             evidência e qualidade
sistema/catalogo-skills/         fusões, cobertura e pendências
sistema/evals/                   cenários de comportamento
docs/                            arquitetura e roadmap
ATTRIBUTIONS/                    avisos de terceiros
```

`.claude/skills` aponta para `.agents/skills`, mantendo uma única cópia das capacidades.

## Privacidade e segurança

- Não versione `.env`, tokens, chaves ou credenciais.
- Workspaces empresariais devem ser privados por padrão.
- Integrações devem usar o mecanismo seguro do ambiente, nunca arquivos Markdown.
- Automações podem importar material bruto, mas não promovem fatos sem revisão.
- `/sincronizar` não altera contexto, memória, entidades ou transcrições.

Veja `SECURITY.md` antes de disponibilizar uma instalação.

## Desenvolvimento e validação

Toda skill possui nome e gatilho claros, workflow, saída, checkpoints e referências condicionais.
Antes de aceitar uma fusão, verifique os cenários em `sistema/evals/` e execute validações de
frontmatter, links, schemas e ausência de segredos.

## Origens e atribuições

O WedoOS sintetiza aprendizados obtidos durante a análise de RatosOS, MazyOS e Marketing Skills.
A implementação e a redação são próprias. Componentes derivados de material sob licença MIT mantêm
os avisos aplicáveis em `ATTRIBUTIONS/`.

## Uso e propriedade

Este é um repositório privado e não possui licença open source. Acesso ao GitHub não transfere
titularidade nem concede permissão para redistribuir, sublicenciar ou publicar o conteúdo. Materiais
de terceiros continuam sujeitos aos respectivos avisos em `ATTRIBUTIONS/`.
