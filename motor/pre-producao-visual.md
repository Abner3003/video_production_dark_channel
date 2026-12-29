# Pré-produção visual

## O que é

Etapa que transforma cada cena da narrativa em uma lista de planos: qual imagem, qual movimento, por quanto tempo e quais recursos são necessários para produzi-la. Não gera arquivos. Só planeja.

## Quando usar

Depois do roteiro, antes de qualquer geração de imagem, vídeo, animação ou captura.

## Por que usar

Planejar antes de produzir evita gerar material que não serve à cena, e deixa claro o que falta antes de gastar tempo ou créditos. Também permite revisar a parte visual sem depender dos arquivos.

## Entrada

- Blocos do roteiro, cada um com função, narração, fatos (identificadores) e direção da cena.
- Identidade visual do canal em [identidade-visual](identidade-visual.md).
- Regras de [cinematografia](cinematografia.md), [movimento-de-cameras](movimento-de-cameras.md) e [motion-design](motion-design.md).

## Saída

Uma lista de planos, em ordem, com estes campos:

- **Cena e bloco de origem.**
- **Imagem:** o que aparece no plano, com o assunto principal e a escala (geral, médio ou close).
- **Função do plano:** mostrar, contrastar, contextualizar ou preparar.
- **Movimento:** nenhum, Ken Burns, pan, zoom ou parallax, com ponto inicial e final.
- **Duração:** calculada pelo tempo de leitura e pelo trecho da narração que o plano acompanha.
- **Recurso necessário:** fonte de imagem (captura, arquivo licenciado, ilustração, imagem gerada), elemento gráfico ou modelo do canal.
- **Status:** planejado, aguardando recurso ou aprovado.

## Regras de base

- **Elaboração sob medida:** cena gerada ou complexa só para aberturas e grandes viradas. Marcar esses planos como elaborados e conferir a regra.
- **Alternância de recursos:** a lista alterna entre recursos sem geração (Ken Burns, mapas animados, colagens de papel, parallax, motion graphics, capturas licenciadas e silêncio) e recursos gerados. Geração de imagem ou vídeo só entra quando nenhum recurso sem geração serve à cena, e fica restrita às aberturas e viradas. Isso também é a estratégia de economia: a geração não é o padrão do episódio. Em canal de nível de animação alto, a maior parte dos planos usa animação sobre recursos sem geração (mapas, colagens, texto cinético), e a economia continua vindo de não gerar.
- **Modelo do canal:** usar o modelo de imagem ou de vídeo registrado no arquivo do canal. Se o canal marcar "não tenho modelo específico", o plano registra "gerar com ferramenta a definir" e não assume modelo nenhum.
- **Revisão de custo:** antes de aprovar a lista, contar os planos gerados e conferir se a quantidade é a que o usuário aceitou para o episódio.
- **Sem repetição literal:** o plano não repete o que a narração diz palavra por palavra.
- **Recurso antes de produção:** se um plano pede um recurso que o canal não tem, a lista marca o problema em vez de improvisar.

## Quando evitar

- Gerar arquivos antes de a lista estar aprovada.
- Criar planos que não saem de uma cena da narrativa.
- Usar movimento constante em todos os planos.

## Aplicação em produção automatizada

- Gerar a lista de planos em formato estruturado, uma linha por plano, para que a etapa de geração ou captura leia o mesmo arquivo.
- Não iniciar nenhuma geração enquanto a lista não estiver completa e aprovada.
- Na revisão, conferir: cada cena com planos, cada plano com função e duração, e os planos elaborados restritos às aberturas e viradas.

## Relacionados

- [roteiro](roteiro.md)
- [cinematografia](cinematografia.md)
- [movimento-de-cameras](movimento-de-cameras.md)
- [motion-design](motion-design.md)
- [identidade-visual](identidade-visual.md)
