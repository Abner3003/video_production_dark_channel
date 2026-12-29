# Roteiro

## O que é

Texto que organiza, em blocos, a narração e o que aparece na tela em cada momento do vídeo.

## Quando usar

Depois da pesquisa e da estrutura narrativa, e antes da produção visual e sonora.

## Por que usar

O roteiro é o contrato entre narração, imagem e som. Sem ele, cada etapa improvisa, e o canal perde consistência.

## Estrutura de bloco

Cada bloco do roteiro tem:

- **Função:** gancho, contexto, desenvolvimento, virada, desfecho ou reflexão.
- **Narração:** o texto falado.
- **Imagem:** função do plano (mostrar, contrastar, contextualizar, preparar), escala e movimento.
- **Som:** voz, ambiência, efeito, impacto, música ou silêncio, com o critério de uso.
- **Texto na tela:** nomes, datas e números, se houver.
- **Fatos:** identificadores dos fatos usados no bloco (por exemplo, F-003), que apontam para as fontes registradas em [fontes-de-informacao](fontes-de-informacao.md). Este campo é interno: a narração não precisa repetir os identificadores.
- **Duração estimada:** calculada pelo número de palavras da narração e ajustada depois da gravação.

## Regras de base

- **Narração escrita para ouvir:** frases curtas, sem parênteses e sem construções que só funcionam no texto.
- **Uma ideia por bloco.**
- **Imagem e narração complementares:** nunca a mesma informação repetida palavra por palavra.
- **Duração pelo texto:** para narração em português, estimar cerca de 2,3 a 2,5 palavras por segundo. Calibrar com a primeira gravação do canal.

## Quando evitar

- Roteiro que só existe na cabeça de quem vai narrar.
- Frases longas e cheias de subordinadas, difíceis de falar com clareza.
- Roteiro sem fatos verificados ou sem indicação de fonte.

## Aplicação em produção automatizada

- Gerar o roteiro em blocos com os campos acima, em formato estruturado (por exemplo, JSON ou tabela), para que as etapas seguintes leiam o mesmo arquivo.
- Calcular duração por bloco e total, e comparar com a duração típica do canal.
- Rastreabilidade: todo fato citado no roteiro tem identificador, e todo identificador aponta para pelo menos uma fonte registrada. Conferir nos dois sentidos antes de liberar a produção.
- Na revisão, checar: fatos sem identificador ou sem fonte, blocos sem função, narração com frases longas demais e promessa do gancho não resolvida.

## Relacionados

- [narrativa-audiovisual](narrativa-audiovisual.md)
- [pesquisa](pesquisa.md)
- [retencao](retencao.md)
