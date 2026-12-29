# Animação de recortes (cutout)

Técnica opcional. Não é padrão do motor: só entra em um episódio quando o perfil do canal permitir e na intensidade que ele definir.

## O que é

Animação feita a partir de elementos recortados e separados em camadas: fotos, papéis, texturas, ilustrações e formas recortadas. Cada elemento se move de forma independente, sobre um fundo, e a câmera virtual enquadra o conjunto.

## Quando usar

- Documentários, histórias e explicações em que uma imagem real precisa ser decomposta, contextualizada ou reconstruída.
- Trechos que mostram relações entre elementos: causa e efeito, escala, linha do tempo, mapas, mecanismos.
- Reconstituições em que não há material de arquivo suficiente.

## Quando evitar

- Quando houver material real suficiente e o recorte só serviria para enfeitar.
- Em momentos de emoção intensa, onde a estilização distancia o espectador.
- Em cenas de dados precisos, em que um gráfico limpo comunica melhor.
- Em excesso: mais de um estilo de animação no mesmo episódio sem motivo.

## Como combinar elementos

- **Fotos:** usar recortes de imagens reais, com a mesma tratativa de cor do resto do episódio.
- **Papéis e texturas:** dão a sensação de material físico. Uma textura por família de elemento, para não poluir.
- **Recortes:** contornos limpos e legíveis. Bordas simples funcionam melhor que bordas muito detalhadas.
- **Camadas:** organizar em três planos, fundo, assunto e primeiro plano. Cada camada tem um papel narrativo.

Regras de base:

- Poucos elementos por cena, cada um com função.
- Mesma linguagem de contorno, sombra e textura em todo o episódio.
- Elementos que se movem são os que importam para a história.

## Movimento, paralaxe, transições e som

- **Movimento de câmera:** o mesmo vocabulário de [movimento-de-cameras](movimento-de-cameras.md), com movimentos lentos e motivados. A câmera virtual acompanha o assunto, não o cenário.
- **Paralaxe:** a separação entre camadas deve ser sutil. Ela dá profundidade quando o espaço importa para a história.
- **Transições:** cortes secos ou transições de corte simples. Evitar efeitos decorativos entre cenas.
- **Som:** o mesmo critério de [sound-design](sound-design.md). Efeitos pontuais, sincronizados à ação que o recorte mostra. Ambiência discreta. Voz sempre em primeiro plano.

## Traduzir em pré-produção e montagem

**Pré-produção:**

- Para cada cena em estilo de recorte, listar as camadas, os elementos de cada camada, as texturas e o movimento de cada elemento.
- Marcar quais elementos são recortes de fotos reais e quais são ilustrações, para controle de licença e de consistência.
- Definir a intensidade de movimento e paralaxe da cena, dentro do limite do canal.

**Montagem:**

- Sincronizar o movimento dos elementos com a narração, no ponto em que a frase indica a ação.
- Manter o tempo de leitura dos textos e legendas, sem que o movimento os atrapalhe.
- Revisar: cada elemento animado tem função, a intensidade está dentro do perfil e o estilo não muda no meio do episódio.

## Relação com o perfil do canal

Este módulo não define estilo de canal. O perfil em `canais/<slug>.md` decide duas coisas:

- **Se** o canal usa animação de recortes.
- **Com que intensidade:** nenhuma, pontual ou frequente.

Sem essa definição no perfil, a técnica não entra no episódio.

## Aplicação em produção automatizada

- Receber a cena e o perfil. Se o perfil não permitir o estilo, a cena segue com a técnica padrão do canal.
- Gerar a lista de camadas e elementos por cena, no formato da [pre-producao-visual](pre-producao-visual.md).
- Na revisão, conferir: estilo permitido pelo perfil, número de elementos por cena, paralaxe dentro do limite e som sem exagero.

## Relacionados

- [cinematografia](cinematografia.md)
- [movimento-de-cameras](movimento-de-cameras.md)
- [sound-design](sound-design.md)
- [pre-producao-visual](pre-producao-visual.md)
- [montagem](montagem.md)
