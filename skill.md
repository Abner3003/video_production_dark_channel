# Produção audiovisual assistida por IA

## Objetivo

Skill genérica de produção audiovisual. Inicialmente voltada a canais dark no YouTube. Operada pelo desenvolvedor para vários canais em paralelo (teologia, games, tecnologia, documentários). No futuro, produto comercial com treinamento para ensinar outras pessoas a criarem seus próprios canais.

Este arquivo é o orquestrador. Ele entende o pedido, identifica a etapa do processo e consulta os documentos certos. Não contém técnica detalhada nem identidade de canal.

## Separação

- **Motor** (`motor/`): técnica de produção, sem identidade editorial. Serve a todos os canais.
- **Canais** (`canais/`): identidade editorial de cada canal (nicho, promessa, tom, postura). Um arquivo por canal, a partir de `canais/_modelo.md`.

Regra: a identidade do canal vence qualquer preferência genérica de estilo. Técnica do motor nunca muda a promessa de um canal.

## Como usar

1. **Identificar o canal.** Ler a lista em `canais/`. Se o pedido não disser qual canal e houver mais de um, perguntar antes de produzir.
2. **Onboarding.** Se não houver canal configurado, seguir [motor/onboarding](motor/onboarding.md), uma pergunta por vez.
3. **Identificar a etapa** pela tabela abaixo.
4. **Ler o que a etapa pede:** a identidade do canal e só os módulos indicados. Não carregar tudo de uma vez.
5. **Produzir e revisar** contra o critério de uso de cada módulo.

## Etapas

| Intenção | Etapa | Módulos |
|---|---|---|
| Transformar tema ou material em pauta | Pauta | [pauta](motor/pauta.md) |
| Validar ideia e levantar fatos | Pesquisa | [pesquisa](motor/pesquisa.md), [fontes-de-informacao](motor/fontes-de-informacao.md) |
| Definir estrutura do episódio | Narrativa | [narrativa-audiovisual](motor/narrativa-audiovisual.md), [retencao](motor/retencao.md) |
| Escrever o roteiro | Roteiro | [roteiro](motor/roteiro.md) |
| Definir planos e movimentos | Pré-produção visual | [pre-producao-visual](motor/pre-producao-visual.md), [cinematografia](motor/cinematografia.md), [movimento-de-cameras](motor/movimento-de-cameras.md), [motion-design](motor/motion-design.md), [identidade-visual](motor/identidade-visual.md) |
| Definir narração, trilha e efeitos | Som | [sound-design](motor/sound-design.md) |
| Ajustar cor | Finalização | [color-grading](motor/color-grading.md) |
| Juntar tudo na linha do tempo | Montagem | [montagem](motor/montagem.md), [retencao](motor/retencao.md) |
| Revisar antes de publicar | Revisão | Critério de uso de cada módulo usado, mais a identidade do canal |
| Criar ou ajustar um canal | Onboarding | [onboarding](motor/onboarding.md), [canais/_modelo](canais/_modelo.md) |

## Ordem do pipeline

Para um episódio novo, as etapas rodam nesta ordem:

| Etapa | Entrada | Saída | Critério de conclusão |
|---|---|---|---|
| 1. Pauta | Tema solto ou fonte bruta (artigo, documento, transcrição, link), mais o perfil do canal | Pauta com tema, ângulo, pergunta central, período e público | Pergunta central é respondível com fontes, e os cinco campos estão preenchidos |
| 2. Pesquisa | Pauta da etapa 1 e perfil do canal | Escopo de pesquisa, perguntas a responder e fontes iniciais registradas e classificadas; ao fim, lista de fatos com identificador (F-001, F-002…) | Todo fato candidato a afirmação direta tem ao menos uma fonte alta ou duas médias independentes |
| 3. Pacote para a narrativa | Pesquisa validada e perfil do canal | Pacote com fatos, fontes e perfil, pronto para envio | Pacote contém todos os fatos validados e o perfil completo, sem campos obrigatórios em branco |
| 4. Narrativa | Pacote da etapa 3 | Premissa, gancho, progressão e cenas, cada cena com intenção, ritmo e informação nova com identificador | Promessa do gancho aparece no desfecho, e cada cena revela ao menos uma informação nova |
| 5. Roteiro | Estrutura narrativa da etapa 4 | Blocos com narração, imagem, som, texto na tela, fatos (identificadores) e duração estimada | Todo identificador citado aponta para uma fonte registrada, e todo bloco tem função definida |
| 6. Pré-produção visual, som e finalização | Blocos do roteiro e direção de cada cena | Lista de planos (imagem, movimento, duração e recurso necessário, sem gerar arquivos), trilha, efeitos e tratamento de cor, executando a direção sem criar estrutura nova | Cada plano e cada som tem função, todo plano tem recurso definido, e nenhum elemento contradiz a intenção da cena |
| 7. Montagem e revisão | Material das etapas anteriores | Episódio montado e checklist de revisão dos módulos usados | Cortes justificados, textos legíveis, voz inteligível e rastreabilidade completa até as fontes |

A ordem é fixa: o roteiro não começa antes da narrativa devolver a estrutura completa. Cada etapa grava seu resultado em arquivo, para que o episódio possa ser retomado de qualquer ponto.

## Regras de operação

- Mudanças em regras e exemplos devem ser registradas no GitHub, para que o padrão evolua com cada canal.
- Chaves, senhas e outros segredos nunca entram em nenhum arquivo desta skill.
- Em automação (N8N ou outra), cada etapa lê e grava arquivos estruturados, para que a seguinte leia o mesmo resultado.
