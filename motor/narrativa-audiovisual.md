# Narrativa audiovisual

## O que é

Estrutura que organiza a informação e a emoção de um vídeo do começo ao fim: o que o espectador descobre, em que ordem, e o que sente em cada etapa.

## Quando usar

Na escolha do ângulo e na estrutura de cada episódio, antes do roteiro.

## Por que usar

Uma estrutura clara dá direção à história. O espectador entende por que continuar e chega ao fim com uma sensação de conclusão.

## Estrutura base

1. **Gancho:** uma pergunta, uma imagem ou um fato que prende a atenção nos primeiros segundos.
2. **Contexto:** o mínimo necessário para entender o que está em jogo.
3. **Desenvolvimento:** a história, com informações em ordem de progressão.
4. **Virada:** o ponto em que a história muda de direção ou revela algo importante.
5. **Desfecho e reflexão:** o que ficou, sem fechar com uma lição pronta. Quando o canal pede reflexão, a pergunta fica com quem assiste.

## Regras de base

- **Progressão de informação:** cada bloco revela algo novo e prepara o seguinte.
- **Uma ideia por bloco:** blocos com muitas ideias perdem o fio.
- **Promessa cumprida:** o título e o gancho prometem algo, e o vídeo entrega.

## Quando evitar

- Fórmula engessada que vira previsível para o público.
- Virada sem preparação, que parece truque.
- Desfecho que tenta resolver o que o material não resolve.

## Entrada e saída

Esta etapa é criativa e fica separada da geração visual e da montagem.

**Entrada:**

- **Pesquisa validada:** a lista de fatos com identificador e as fontes registradas, classificadas em [fontes-de-informacao](fontes-de-informacao.md).
- **Perfil editorial:** o arquivo do canal em `canais/<slug>.md` (nicho, promessa, tom, postura).

**Saída:**

- **Premissa:** a ideia central do episódio, em uma frase.
- **Gancho:** o que prende a atenção nos primeiros segundos, com o fato ou a pergunta que o sustenta.
- **Progressão:** a ordem em que a história revela as informações, do gancho ao desfecho.
- **Cenas:** a lista ordenada das cenas, cada uma com:
  - **Função na estrutura:** gancho, contexto, desenvolvimento, virada ou desfecho.
  - **Intenção:** o que a cena deve fazer com o espectador (provocar curiosidade, dar contexto, criar tensão, dar peso a uma revelação).
  - **Ritmo:** lento, médio ou rápido, com o motivo.
  - **Informação nova:** o fato que a cena revela, com o identificador (por exemplo, F-003).
  - **Direção para as etapas seguintes:** o que a imagem, o som e a montagem devem reforçar, sem decidir o plano exato.

A saída não define ferramenta de geração nem de edição. Ela descreve o que cada cena precisa cumprir.

Os identificadores de fato e as referências de origem acompanham a estrutura por dentro. Eles guiam a rastreabilidade até o roteiro, mas não precisam aparecer no texto final, a menos que o formato do episódio peça citação.

**Regra de precedência:** a geração visual e a montagem só executam essa direção. Elas não criam estrutura nova. Se uma cena não puder ser executada como descrita, a etapa seguinte devolve o problema para a narrativa ajustar.

## Aplicação em produção automatizada

- Receber a pesquisa validada e o perfil do canal, e devolver a saída por cena em formato estruturado.
- Verificar se a promessa do título aparece no desfecho.
- Verificar se cada cena revela ao menos uma informação nova.
- Só liberar a etapa de roteiro depois que essa saída estiver completa.

## Relacionados

- [fontes-de-informacao](fontes-de-informacao.md)
- [roteiro](roteiro.md)
- [retencao](retencao.md)
- [montagem](montagem.md)
