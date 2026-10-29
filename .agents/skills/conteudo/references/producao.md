# Produção e reaproveitamento

Escolha um argumento central e adapte a mesma ideia ao comportamento do canal, sem apenas cortar
ou alongar texto. Preserve fatos e fontes entre formatos. Registre tema, tese, público, CTA,
fontes, derivações e estado editorial.

Escrita: `../../../../sistema/metodologia/escrita.md`. Monte por partes (gancho, cada card ou cena,
legenda, CTA), com duas ou três opções para o gancho.

## Gancho

O primeiro card ou os primeiros 3 segundos decidem se o resto é visto. Em vídeo, ação visual, fala e
legenda se completam, nunca repetem a mesma frase. Em carrossel, a capa promete sem entregar tudo e o
título não descreve a imagem. Detalhes e aberturas: `../../anuncios/references/criativos.md`, seção Gancho.

## Vídeo

Escolha a ferramenta pelo tipo de peça:

| Peça | Ferramenta |
|---|---|
| Texto animado, números, gráfico, antes e depois, lista, título, legenda sobre vídeo | HyperFrames (`/hyperframes`) |
| Projeto que já existe em Remotion | Remotion (ou `/remotion-to-hyperframes` para migrar, se instalado) |
| Cena realista, produto em uso, pessoa, movimento de câmera | Higgsfield, quando conectado |
| Gravação real (dono falando, bastidor, depoimento) | Câmera do celular; HyperFrames para legenda e cartelas por cima |

Fluxo com HyperFrames:

1. Defina formato antes de começar: 1080 × 1920 para reels e stories, 1080 × 1350 para feed. O padrão
   da ferramenta é 1920 × 1080, então peça o vertical explicitamente.
2. Vídeo com mais de ~15 s que conta algo: três roteiros diferentes em palavras, a pessoa escolhe.
3. Texto, cores e mídias como variáveis, para gerar versões sem refazer.
4. Fontes da marca precisam de arquivo em `assets/fonts/`; cores vêm da marca aplicável.
5. Mostre a prévia; renderize só depois da aprovação.
6. Legenda sempre (a maioria assiste sem som); texto dentro da área segura.
7. Música e narração: caminhos gratuitos locais primeiro; voz e música da HeyGen gastam créditos.

Privacidade: a telemetria do HyperFrames fica desligada e não se envia `hyperframes feedback` (canal
público) sem autorização expressa.

## Reaproveitamento

Uma ideia pode virar carrossel, reel, story e legenda de anúncio, mas cada formato muda a abertura, o
ritmo e o tamanho. Registre de qual peça saiu cada derivação.
