# Medição e relatório

Confirme definições dos KPIs e integridade do tracking antes de interpretar. Compare com meta,
período e segmento; diferencie sinal de ruído. Relatório: resumo, gasto, resultado, funil,
criativos, alertas, hipóteses e ações priorizadas. Nunca atribua causalidade sem desenho adequado.

## Conversão: as regras que não se negociam

1. **Dispare no sucesso confirmado, nunca na tentativa.** Clique no botão de enviar conta erro de
   validação e robô. Página de obrigado precisa de garantia de que só abre depois do envio.
2. **Tag disparando não é conversão chegando.** São duas verificações separadas: o preview prova que a
   tag rodou; só a plataforma de destino (Gerenciador de Eventos, Google Ads, GA4) prova que chegou.
3. **Diga como sabe.** Toda constatação é *observada* (você viu na página, no contêiner, na requisição
   ou na tela da plataforma) ou *relatada* (alguém disse). Nunca apresente relatada como observada.
4. **Sintoma pede diagnóstico, não mudança.** Ache a causa, diga a menor mudança reversível que faria e
   pare para pedir confirmação. Nunca mexa em conta ou site que o usuário não nomeou nesta conversa.
5. **"Não achei a causa" é uma resposta válida.** Inventar uma não é. Liste o que descartou e o próximo passo.

## Antes de montar: três fatos

1. **O que conta como conversão?** Formulário confirmado, agendamento, compra, clique no WhatsApp.
2. **Para onde precisa ir?** Só GA4, uma plataforma de anúncio ou várias.
3. **O que executa o momento?** Formulário, agenda, chat, checkout; em que o site é feito; se tem GTM.

Responda pelo que dá para ver primeiro e pergunte o resto numa mensagem só. Pergunte sempre: **alguma
coisa já envia conversão por servidor ou integração nativa?** (API de Conversões, canal da loja,
importação offline). Isso não aparece no código da página.

## Lead × loja

- **Lead (clínica, serviço, concessionária):** o navegador muitas vezes é o único lugar onde o evento
  acontece. Foco em detectar o sucesso real do formulário ou agendamento.
- **Loja (Nuvemshop, Shopify):** o pedido existe no sistema. Use a integração nativa da plataforma com
  Meta e Google antes de qualquer código próprio; ela costuma enviar compra pelo servidor.

## WhatsApp como conversão

Para negócio local, o WhatsApp costuma ser o destino principal. Clique no botão de WhatsApp é
*intenção*, não lead: registre como `Contact` (Meta) ou evento próprio no GA4 e marque como conversão
secundária. Lead de verdade é quando a conversa vira orçamento ou agendamento; para levar isso de volta
à plataforma, registre no CRM e use importação offline ou API de Conversões quando o volume justificar.
Em campanha de mensagem (clique para WhatsApp), a métrica é conversa iniciada e qualidade das conversas,
não o Pixel do site.

## Meta (Pixel e API de Conversões)

- Um único caminho de instalação do Pixel (código direto **ou** GTM **ou** integração da plataforma).
  Instalação dupla é a causa mais comum de evento duplicado.
- Use eventos padrão (`Lead`, `Contact`, `Schedule`, `Purchase`), não nomes inventados: evento
  personalizado novo fica bloqueado até aprovação e precisa de conversão personalizada.
- Verifique em *Testar eventos* do Gerenciador de Eventos: `PageView` ao carregar e um único `Lead`
  segundos depois do envio de teste.
- Qualidade de correspondência (EMQ) de 3 a 5 só com Pixel é normal, não defeito. A API de Conversões
  envia pelo servidor, resiste a bloqueador e pode subir o EMQ; com Pixel e API juntos, use o mesmo
  `event_id` para não contar duas vezes.

## Verificação

- Teste num navegador real, na página real, com marcador identificável (e-mail ou nome de teste) para
  achar e apagar depois no CRM.
- Superfícies rápidas: DebugView do GA4 e Testar eventos da Meta confirmam em segundos; colunas do
  Google Ads podem levar um dia.
- Feche com um estado, não com um veredito: montado, instalado, disparo confirmado, chegada confirmada,
  ou chegada pendente com a checagem exata que falta ("envie um teste com tal e-mail e abra tal tela").

## Quando os números não batem

- GA4 e Google Ads diferindo de 10% a 30% é normal: contam, atribuem e datam diferente.
- Vale investigar: diferença acima de ~40%, inversão de direção, mudança súbita ou plataforma em zero.
- Os últimos 3 dias mentem: conversões entram com atraso de até 72 horas.
- Antes de comparar, alinhe ação de conversão, base de data, fuso, janela de atribuição e campanhas.
- "Muitos leads, poucos clientes": a campanha otimiza para formulário, não para venda. A correção é
  devolver o resultado do CRM à plataforma ou mudar o evento otimizado.

---

Adaptado de conversion-tracking (Corey Haines, MIT). Ver `ATTRIBUTIONS/`.
