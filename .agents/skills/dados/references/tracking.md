# Tracking

Comece por decisões e perguntas, depois eventos. Para cada evento: nome, gatilho, propriedades,
usuário, fonte, destino, consentimento e teste. Defina conversões, UTMs, identidade e governança.
Valide no ambiente real sem coletar dados pessoais desnecessários.

## Plano de eventos

Monte uma tabela antes de instalar qualquer coisa:

`| Evento | Gatilho exato | Propriedades | Destino (GA4, Meta, Google Ads) | Conversão? | Teste |`

- Nomes em `objeto_acao`, minúsculas, sem acento (`form_enviado`, `whatsapp_clique`,
  `agendamento_confirmado`). Na Meta, use os eventos padrão (`Lead`, `Contact`, `Schedule`, `Purchase`).
- Poucos eventos que representam ações de negócio. Clique em tudo não ajuda a decidir nada.
- Gatilho no sucesso confirmado, nunca na tentativa (ver `../../anuncios/references/medicao.md`).
- Para negócio local, quase sempre: clique no WhatsApp, clique para ligar, rota no mapa, formulário
  enviado, agendamento confirmado, e compra quando houver loja.

## UTMs

Minúsculas, sem espaço, padrão fixo e registrado: `utm_source` (instagram, google, whatsapp),
`utm_medium` (cpc, social, bio, qr), `utm_campaign` (`aaaa-mm-tema`), `utm_content` (variação do
criativo). Link da bio, QR Code e placa NFC também levam UTM, para saber o que trouxe a visita.

## GA4 e GTM

- Uma propriedade por site; fluxo da web com medição otimizada ligada.
- Marque como conversão (evento-chave) só o que importa para o negócio.
- Exclua tráfego interno (IP da empresa e de quem administra o site).
- Com GTM, um contêiner por site; publique com nome de versão e descrição do que mudou.
- Verifique no DebugView e no modo Preview antes de dizer que funciona.

## Consentimento e privacidade

Não envie nome, e-mail ou telefone em texto aberto para o GA4. Dado pessoal para plataforma de anúncio
só com base legal e, quando possível, com hash. Banner de consentimento quando o site atender público
que exija (LGPD pede transparência e finalidade).

## Entrega

Plano de eventos, IDs usados (GA4, Pixel, contêiner), onde cada tag está, como verificar em cinco
minutos e o que ficou pendente de confirmação.

---

Adaptado de analytics e conversion-tracking (Corey Haines, MIT). Ver `ATTRIBUTIONS/`.
