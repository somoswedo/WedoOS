# Entrega do site

Valide responsividade, acessibilidade, desempenho, metadados, schema aplicável, formulários, estados de
erro, privacidade, analytics e eventos. Faça preview e testes antes de publicar. Registre URL,
hospedagem, propriedade, integrações e procedimento de rollback.

## Ferramentas de revisão

Quando estiverem instaladas no ambiente, use:

- `web-design-guidelines`: revisa o código de interface contra as regras da Vercel e aponta
  `arquivo:linha`. Não corrige; a correção é um passo separado, com aprovação.
- `vercel-react-best-practices`: regras de desempenho para React e Next.js, ao escrever ou revisar
  componentes, busca de dados e bundle.

Sem elas, use as listas abaixo. Em qualquer caso, a lista é o mínimo antes de mostrar ao cliente.

## Interface (antes de cada entrega)

**Acessibilidade**
- Botão só com ícone tem `aria-label`; ícone decorativo tem `aria-hidden="true"`.
- Todo campo tem `<label>` (ou `aria-label`). Imagem tem `alt` (`alt=""` se for decorativa).
- `<button>` para ação, `<a>`/`<Link>` para navegação; nunca `<div onClick>`.
- Títulos em ordem (`h1` a `h6`), um `h1` por página, link "pular para o conteúdo".
- Atualização assíncrona (toast, validação) anunciada com `aria-live="polite"`.

**Foco e teclado**
- Foco visível em tudo que é clicável (`:focus-visible`); nunca `outline: none` sem substituto.
- Dá para usar o site inteiro só com teclado, inclusive menu, modal e carrossel.

**Formulários**
- `type`, `inputmode` e `autocomplete` certos (telefone abre teclado numérico no celular).
- Erro aparece junto do campo, diz como corrigir e não apaga o que a pessoa digitou.
- Botão de envio mostra estado de carregamento e não envia duas vezes.
- Confirmação clara depois do envio, dizendo o que acontece agora.

**Animação**
- Respeite `prefers-reduced-motion`. Anime `transform` e `opacity`, não `width`, `top` ou `left`.
- Nada de animação que bloqueie a leitura ou o clique.

**Imagens e layout**
- `width` e `height` (ou `aspect-ratio`) em toda imagem, para não pular a página.
- `next/image` ou `srcset` com tamanhos certos; `priority` só na imagem principal da primeira dobra.
- Textos longos não estouram o layout (nomes, endereços, valores); teste com conteúdo real.
- Área de toque de pelo menos 44 × 44 px no celular.

**Conteúdo e formato**
- Datas, números e moeda em `pt-BR` (`Intl`): R$ 1.500,00, 29/10/2026.
- Aspas curvas e reticências tipográficas; marca e nomes próprios com `translate="no"`.
- Modo escuro, se existir, com contraste conferido; `color-scheme` declarado.

## Desempenho em Next.js e React

As regras de maior impacto, nesta ordem:

1. **Sem cascata de requisições.** Chamadas independentes em paralelo (`Promise.all`); condição
   barata checada antes do `await`; busca de dados no servidor sempre que possível.
2. **Bundle pequeno.** Importe direto do arquivo, não de um índice que puxa a biblioteca inteira;
   `next/dynamic` para o que é pesado e fica abaixo da dobra (mapa, carrossel, player);
   scripts de terceiros (Pixel, chat, GA) com `next/script` e estratégia `afterInteractive` ou `lazyOnload`.
3. **Servidor.** Server Components por padrão; `"use client"` só onde há interação; cache e
   revalidação explícitos; não serialize objetos enormes para o cliente.
4. **Re-render.** Estado no nível mais baixo possível; nada de objeto ou função nova como prop em
   lista grande sem necessidade.

Meça antes de dizer que está rápido: Lighthouse ou PageSpeed no celular, com a URL de preview.

## Antes de publicar

- Testar os caminhos críticos no celular e no computador: CTA principal, WhatsApp, formulário, mapa.
- Metadados (title, description, Open Graph com imagem), favicon, `robots` e sitemap.
- Analytics e Pixel com consentimento quando aplicável; conversão disparando no sucesso confirmado
  (ver `../../anuncios/references/medicao.md`).
- Publicar é ação externa: mostre o preview e espere confirmação.

---

Regras de interface adaptadas das Web Interface Guidelines e de react-best-practices (Vercel). Ver `ATTRIBUTIONS/`.
