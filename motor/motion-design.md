# Motion design

## O que é

Elementos gráficos em movimento: textos na tela, legendas, lower thirds, gráficos, mapas animados e transições.

## Quando usar

Quando um dado, um nome, uma data ou uma relação precisa ficar visível e legível enquanto a narração segue.

## Por que usar

Texto e gráfico na tela ajudam a fixar nomes, datas, números e relações. Em documentário, reforçam a credibilidade da informação.

## Regras de base

- **Legibilidade:** tamanho, contraste e tempo de tela suficientes para ler sem pressa.
- **Sutileza:** movimento curto e suave. O elemento entra, fica e sai sem chamar atenção por si. Vale para os níveis baixo e médio; no nível alto, a animação é o recurso principal do estilo (ver "Níveis de animação").

- **Consistência:** mesmo estilo de lower third, legenda e gráfico em todo o canal.
- **Sem sobrecarga:** um elemento gráfico principal por vez.
- **Legenda de destaque:** para frase de impacto ou conceito central, a legenda sai do rodapé e ocupa o centro do quadro. Texto em caixa alta, sans-serif em negrito, com fundo escurecido atrás. As palavras-chave recebem uma faixa de cor com degradê (por exemplo, roxo para azul) e aparecem no momento em que são faladas. Usar só nos pontos de ênfase marcados no roteiro, algumas vezes por vídeo. Nas demais falas, a legenda segue o padrão do canal, discreta e no rodapé.
- **Imagem de fundo da legenda de destaque:** precisa ser de uso licenciado ou própria. Não reaproveitar cenas de filmes ou séries como fundo, mesmo escurecidas, como no exemplo de referência com crédito de estúdio no rodapé.
- **Estilo documental (opcional):** só entra se a identidade do canal pedir. Recursos possíveis: fotos em preto e branco com borda branca, como recorte; papel amassado ou colagem como fundo; destaque da palavra-chave no momento em que ela é falada. Taxa de quadros reduzida nos elementos de papel (cerca de 14 fps) é uma escolha de estilo, não um erro, e deve ser registrada como tal no arquivo do canal.

## Níveis de animação

Cada canal escolhe um nível, registrado em "Aplicação do motor" no arquivo do canal:

- **Baixo:** animação pontual. Lower thirds e uma ou outra transição. A imagem é quase estática.
- **Médio:** animação em boa parte das cenas, com mapas animados, texto que acompanha a fala e transições regulares.
- **Alto:** animação em quase todas as cenas, com camadas gráficas sobre a imagem principal. Observado em vídeo de referência analisado em quadros (2026-12-29): o apresentador aparece em boa parte do tempo, com gráficos sobrepostos (cartões em grade repetindo uma imagem, faixa de forma de onda, divisão de tela com mapas, barras com logos de ferramentas, selo numerado com o nome do capítulo, faixa de filme para ilustrar taxa de quadros, captura de tela de software), e cada seção usa uma cor de fundo própria. Canais sem apresentador podem atingir o mesmo nível com mapas animados e colagens em tela cheia, mas o nível é o mesmo: animação presente em quase todos os planos.

No nível alto, a maioria dos planos usa esses recursos animados. Eles são baratos de produzir e não exigem geração de imagem. Por isso o nível alto não aumenta a geração com IA: a economia continua vindo de não gerar, e a geração segue restrita a aberturas e viradas (ver [pre-producao-visual](pre-producao-visual.md)).

## Quando evitar

- Transições chamativas entre todos os blocos.
- Texto que repete a narração palavra por palavra.
- Gráficos com excesso de cor, animação ou detalhe.
- Efeitos que disputam a atenção com a imagem.

## Aplicação em produção automatizada

- Marcar no roteiro quais informações pedem texto na tela (nomes, datas, números, locais) e em que trecho da narração.
- Usar um conjunto fixo de modelos por canal, em vez de criar gráficos novos a cada episódio.
- Na revisão, verificar se cada texto fica tempo suficiente para leitura e se não há mais de um elemento principal ao mesmo tempo.

## Relacionados

- [identidade-visual](identidade-visual.md)
- [montagem](montagem.md)
