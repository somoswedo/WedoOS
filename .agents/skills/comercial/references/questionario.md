# Questionário para outra pessoa responder

Use quando a decisão depende de informação que o usuário não tem e outra pessoa tem: o dono do negócio
(briefing de campanha, de site, de sistema), um parceiro, um fornecedor ou alguém da equipe. O
questionário tira da pessoa o que falta, sem que o usuário precise adivinhar.

## Pergunte sobre o envio, não sobre o assunto

Antes de escrever, leia a entidade (`contexto.md`, `historico.md`, `fontes.md`, transcrições). O que já
está registrado não vira pergunta. Depois, pergunte ao usuário só o que ele sempre sabe, numa mensagem:

1. **Para quem vai?** Papel, quanto entende do assunto, relação com a empresa e por onde vai responder
   (WhatsApp, reunião, documento). Isso define o tom e quanto contexto o questionário precisa levar.
2. **O que você precisa saber no fim?** As decisões ou os fatos que travam o próximo passo. Pronto quando
   houver uma lista concreta do que o usuário vai conseguir decidir depois das respostas.

As perguntas do documento miram a diferença entre o que a pessoa sabe e o que o usuário precisa.

## Regras das perguntas

- Mais importante primeiro: talvez só haja uma rodada de resposta.
- Uma ideia por pergunta, nunca duas juntas.
- Na linguagem de quem responde. Dono de loja não sabe o que é "CPA"; sabe "quanto você pode gastar
  para vender uma peça".
- Prefira pergunta com opções ou número quando a resposta vira decisão ("verba por mês: até R$ 500,
  R$ 500 a R$ 1.500, mais de R$ 1.500").
- Explique o porquê só onde a pergunta poderia ser mal lida ou receber resposta preguiçosa.
- "Não sei" e resposta parcial servem: diga isso no começo.
- Nada de pergunta que o usuário mesmo poderia responder olhando o site, o Instagram ou o Google da pessoa.

## Dois formatos

**Documento** (reunião, e-mail, formulário): use o modelo abaixo.

**WhatsApp** (o padrão para dono de pequeno negócio): no máximo 5 a 7 perguntas, numeradas, uma linha
cada, sem títulos nem negrito, com uma frase de abertura dizendo para que serve e quanto tempo leva.
Se precisar de mais, divida em duas mensagens por tema e mande a segunda depois da resposta.

## Modelo de documento

```markdown
# <Título do questionário>

**Para quê:** por que este questionário existe e qual decisão depende dele.

**De:** <usuário> · **Para:** <pessoa> · **Como as respostas serão usadas:** <onde entram>

## Contexto

Um parágrafo para quem não está na cabeça do usuário. O suficiente para responder bem.

## Como responder

Prazo e tempo estimado. "Não sei" e respostas parciais ajudam: marque o que tiver dúvida em vez de pular.

## <Tema>

### <Pergunta, uma ideia só>

_Por que importa: <só quando necessário>._

>

## Mais alguma coisa?

Algo que não perguntamos e que deveríamos saber?
```

## Depois

Salve em `entregas/` da entidade (`AAAA-MM-DD-questionario-<tema>.md`) e registre o envio no
`historico.md`. Enviar é ação externa: mostre o texto final e espere confirmação. Quando a resposta
chegar, ela é fonte: guarde o original em `fontes.md` ou `transcricoes/` e só promova ao `contexto.md`
com aprovação, separando fato declarado de inferência.

---

Adaptado de to-questionnaire (Matt Pocock, MIT). Ver `ATTRIBUTIONS/`.
