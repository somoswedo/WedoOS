# Ficha de post

Use quando o pedido for um post ou carrossel que outra pessoa vai montar (Canva, Figma). A ficha
entrega o conteúdo fechado e a hierarquia visual; quem monta decide a composição, pode trocar fundo
por placa, acrescentar ou tirar elementos.

A ficha não é modelo de layout. Ela fixa cores, fontes e o papel de cada texto (título, subtítulo,
legenda, rodapé), não a posição. Posições só entram como recomendação, salvo regra fixa do guia.

## Antes de escrever

1. Leia o guia de marca da entidade (na organização: `contexto/marca/design-guide.md`) e o banco de
   frases, se existir (`contexto/marca/banco-de-frases.md`).
2. Escolha o formato pelo objetivo do conteúdo, usando os formatos definidos no guia. Sem guia ou sem
   formatos, pergunte antes de inventar identidade.
3. Verifique o rodízio: quais formatos saíram nos últimos posts registrados. Sem registro, diga isso.
4. Fatos, números e depoimentos só com fonte real. Sem prova, use a versão que se sustenta sem ela.

## Estrutura

Gancho, corpo e CTA. O card 1 precisa parar o dedo. Cada card do corpo carrega uma ideia e puxa o
próximo. A CTA pede uma ação só. Em carrossel, o número de cards é o que o raciocínio pede.

## Formato da ficha

```markdown
# Ficha · <tema> · <data>

**Formato:** <formato do guia> · **Peça:** post único | carrossel de N cards | story
**Objetivo:** <o que o post deve provocar> · **Ação esperada:** <a CTA>
**Por que este formato:** <rodízio e encaixe com o objetivo>

## Card 1 · gancho
- **Fundo:** <cor do guia ou foto>
- **Textos:** (na ordem em que aparecem)
  - <texto> · <fonte e peso> · <cor> · <tamanho relativo: título | ~1/4 do título | corpo>
- **Hierarquia:** <o que lê primeiro, segundo e por último; posição só como sugestão>
- **Detalhe:** <elemento gráfico ou cor de destaque, ou "nenhum">
- **Foto:** <descrição, quando o formato pede>

## Card 2..N
<mesmo bloco por card; último card = CTA>

**Rodapé (todos os cards):** <versão do logo e @; posição recomendada pelo guia>

## Legenda
<texto, uma CTA>

**Hashtags:** <8 a 15, quando o canal usar>
```

## Pré-visualização em HTML

Depois da ficha, ofereça uma pré-visualização (gere direto se o usuário pedir para ver). Ela é um
esboço da hierarquia, não o post final:

- Um arquivo HTML com um bloco por card, na proporção do canal (feed 1080 × 1350, story 1080 × 1920).
- Cores e fontes do guia (Google Fonts), textos reais da ficha e o logo do guia no rodapé.
- Ao lado de cada card, rótulos discretos fora da arte: cor majoritária, cor de detalhe, título,
  subtítulo, legenda. Nunca rótulo de formato dentro da arte.
- Sem foto inventada: onde o formato pede foto, um bloco cinza com a descrição da foto sugerida.
- Salve junto da ficha (`mockups/` da marca da organização ou `entregas/` da entidade) e abra no
  navegador. Avise que é referência para quem monta, não peça pronta.

## Antes de entregar

- Releia contra a seção de voz do guia: palavras proibidas, travessão, promessas sem prova.
- Leia em voz alta. Se soar como propaganda genérica, reescreva.
- Nenhum rótulo interno de formato no texto da arte, salvo se o guia permitir.
- Se a peça foge dos formatos do guia, ofereça um mockup antes da montagem.

Salve a ficha na pasta da entidade (`entregas/`) quando for de cliente ou projeto; para o perfil da
própria organização, entregue na conversa salvo pedido contrário.
