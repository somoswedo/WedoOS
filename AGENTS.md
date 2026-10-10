# WedoOS · produto e Workspace

## Boot

Se `wedos.config.yaml` não existir, esta raiz é o produto-base ou um clone ainda não instalado. Não
grave dados empresariais antes de `/instalar`. Se existir, esta mesma raiz é um Workspace.

No produto-base, leia somente:

1. `README.md`
2. `docs/arquitetura.md`
3. `sistema/catalogo-skills/INVENTARIO.md`

Não confunda exemplos e templates com dados reais.

No Workspace, leia primeiro `contexto/empresa.md`, `contexto/preferencias.md` e `contexto/agora.md`.
Depois, abra somente entidades e fontes necessárias ao pedido.

## Compatibilidade e skills

As skills canônicas ficam em `.agents/skills/`. A pasta `.claude/skills` é uma ponte
criada pelo instalador. Antes de agir, procure uma skill pertinente. Skills extensas
devem manter decisões comuns no `SKILL.md` e detalhes condicionais em `references/`.

## Regras distribuídas ao Workspace

- Nunca responda sobre cliente, proposta ou projeto apenas pela memória da conversa no Workspace.
- Leia `contexto.md`, `historico.md`, `tarefas.yaml`, `fontes.md` e as fontes relevantes.
- Diferencie fala literal, paráfrase, fato declarado, fato verificado e inferência.
- Citação literal exige participante, data, arquivo e timestamp quando disponível.
- Não invente trecho ausente. Marque lacunas como pendentes de validação.
- Material bruto permanece em `transcricoes/`; documentos derivados apontam para ele.

## Entidades

Propostas, clientes e projetos usam um identificador estável e os arquivos:

- `registro.yaml`: estado estruturado e fonte do futuro CRM.
- `contexto.md`: entendimento consolidado atual.
- `historico.md`: linha do tempo acrescentada, nunca reescrita.
- `tarefas.yaml`: tarefas estruturadas, responsáveis e prazos.
- `decisoes.md`: decisões datadas e seus motivos.
- `fontes.md`: índice de evidências e documentos de origem.
- `assets/` e `entregas/`: insumos e resultados.

Uma proposta aceita é convertida em cliente preservando id, histórico e fontes.

## Transcrições

Automações podem adicionar arquivos em `transcricoes/entrada/`, mas não promovem
informações para contexto durável sem revisão. O processamento produz sugestões de
fatos, dores, tarefas, decisões, objeções e citações. A promoção exige aprovação.

## Marca e entregáveis externos

Antes de escrever algo externo, leia a marca aplicável. Cada projeto define um modo:

- `principal`: identidade principal da organização.
- `co-branded`: organização com presença da marca do cliente ou parceiro.
- `submarca`: identidade relacionada, mas distinta.
- `independente`: identidade própria.

Referências visuais podem definir estrutura e layout sem definir identidade. Nunca
transforme cores, fontes ou elementos de uma referência em regra de marca sem pedido.

Antes de gerar site, deck ou documento, apresente um roteiro com página, objetivo,
abordagem, evidência e padrão visual sugerido. Espere aprovação antes de produzir.

## Escrita e memória no Workspace

- Fato da empresa: `contexto/empresa.md`.
- Preferência durável: `contexto/preferencias.md`.
- Prioridade e rumo: `contexto/estrategia.md`.
- Integração e acesso: `contexto/integracoes.md`.
- Automação ativa: `contexto/automacoes.md`.
- Continuidade: `contexto/agora.md`.
- Decisão com motivo: `memoria/decisoes.md`.
- Trabalho de uma entidade: pasta da entidade.
- Pergunta trivial: não salvar.

Histórico, diário e decisões são acrescentados; não apague o passado. Datas são
absolutas. Mudanças substituem registros antigos por nova entrada que referencia a anterior.

## Segurança

- Nunca versionar `.env`, tokens, credenciais ou transcrições marcadas como privadas.
- Antes de publicar, enviar, cobrar, mover etapa comercial ou alterar sistema externo,
  mostre a ação e obtenha confirmação.
- Integrações e dependências são instaladas sob demanda, não durante o clone.

## CRM

O CRM é uma visualização gerada e somente leitura dos registros das entidades. O painel
nunca é a fonte de verdade. Mudanças feitas pela futura interface devem escrever nos mesmos
schemas e registrar evento no histórico.

## Compatibilidade

Mudanças em skills podem ser compatíveis sem migração. Mudanças em schemas ou estrutura do Workspace
devem aumentar versão, incluir migração e preservar backup. `/sincronizar` mostra o diff e nunca
sobrescreve contexto empresarial, memória ou entidades.
