# Pauta

## O que é

Etapa que transforma um ponto de partida (um tema solto ou uma fonte bruta) em uma pauta delimitada, pronta para a pesquisa.

## Quando usar

No início de cada episódio, antes da pesquisa. Sempre que o ponto de partida for um material (artigo, documento, transcrição, link) ou um tema ainda amplo.

## Por que usar

A pesquisa precisa de um recorte claro para saber o que procurar e quando parar. Sem pauta, o levantamento se espalha e o episódio começa sem direção.

## Entrada

- **Ponto de partida:** um tema solto ou uma fonte bruta (artigo, documento, transcrição, link).
- **Perfil do canal** em `canais/<slug>.md`.

## Saída: a pauta

- **Tema:** o assunto do episódio.
- **Ângulo:** o recorte escolhido e o que fica de fora.
- **Pergunta central:** o que o episódio quer responder ou explorar.
- **Período:** as datas tratadas no episódio.
- **Público:** para quem o episódio é feito, respeitando o perfil do canal.

## Regras de base

- **Um ângulo por pauta:** se houver mais de um recorte possível, escolher um e registrar os outros como possíveis episódios.
- **Pergunta respondível:** a pergunta central precisa poder ser respondida com fontes. Pergunta de opinião pura não entra como pergunta central.
- **Fonte bruta não vira pauta sozinha:** material enviado como ponto de partida é lido e delimitado. Não é copiado para a pauta.

## Quando evitar

- Pauta com tema amplo demais para uma pergunta.
- Pauta que tenta cobrir vários acontecimentos sem um fio condutor.
- Pauta escrita sem considerar o perfil do canal.

## Aplicação em produção automatizada

- Receber o ponto de partida e o perfil, e devolver a pauta em formato estruturado, com os cinco campos.
- Só liberar a pesquisa quando todos os campos estiverem preenchidos.
- Na revisão, conferir se a pergunta central é respondível e se o período está definido.

## Relacionados

- [pesquisa](pesquisa.md)
- [onboarding](onboarding.md)
