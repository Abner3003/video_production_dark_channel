# Pesquisa

## O que é

Levantamento e verificação de fatos, datas, nomes e contextos antes de escrever o roteiro.

## Quando usar

Na escolha do tema e em toda afirmação factual que entrará no roteiro.

## Por que usar

Um vídeo de canal dark depende de credibilidade. Um erro factual derruba a confiança do público e pode gerar problemas com a fonte do conteúdo.

## Entrada

A entrada é uma **pauta delimitada**, produzida pela etapa anterior de [pauta](pauta.md). Ela traz:

- **Tema**, **ângulo**, **pergunta central**, **período** e **público**.
- **Perfil do canal** em `canais/<slug>.md`, para que a pesquisa respeite o nicho e a postura.

A pesquisa não recebe fonte bruta. Se o ponto de partida for um material (artigo, documento, transcrição, link), ele passa primeiro pela etapa de pauta.

## Saída

- **Escopo de pesquisa:** o que entra e o que fica de fora, com o período.
- **Perguntas a responder:** a lista de perguntas que a pesquisa precisa fechar.
- **Fontes iniciais registradas:** as fontes já encontradas, com os campos de [fontes-de-informacao](fontes-de-informacao.md) e classificação de confiabilidade.

A pesquisa termina quando cada pergunta tem resposta com fonte, ou está marcada como não resolvida.

## Regras de base

- **Fonte primária primeiro:** documentos, declarações, registros e pessoas envolvidas valem mais que resumos.
- **Registrar a fonte de cada fato:** cada afirmação tem uma fonte anotada, com data de acesso.
- **Checar datas e nomes:** conferir em pelo menos duas fontes independentes.
- **Registrar contradições:** quando as fontes divergem, o vídeo deve dizer isso, sem escolher a versão mais conveniente.
- **Níveis de confiança:** marcar cada fato como confirmado, provável ou não verificado. Só o confirmado entra como afirmação direta.

## Quando evitar

- Confiar em um único resumo ou em uma postagem sem origem.
- Usar informação antiga como se fosse atual, sem checar.
- Preencher lacunas com suposição apresentada como fato.

## Aplicação em produção automatizada

- Gerar uma lista de fatos do episódio, cada um com fonte, data e nível de confiança.
- Bloquear a etapa de roteiro enquanto houver fato não verificado usado como afirmação direta.
- Guardar a lista junto ao episódio, para revisão futura.

## Relacionados

- [fontes-de-informacao](fontes-de-informacao.md)
- [roteiro](roteiro.md)
