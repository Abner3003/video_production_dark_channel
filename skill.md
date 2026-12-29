---
name: video-production-dark-channel
description: Produção audiovisual assistida por IA para canais dark no YouTube (pauta, pesquisa, narrativa, roteiro, pré-produção visual, som, finalização, montagem e revisão). Use quando o usuário pedir para criar, planejar, roteirizar ou revisar um vídeo/episódio de um canal, ou mencionar "dark channel", "pauta", "roteiro de canal", "estilo do canal".
---

# Produção audiovisual assistida por IA

## Objetivo

Skill genérica de produção audiovisual. Inicialmente voltada a canais dark no YouTube. Operada pelo desenvolvedor para vários canais em paralelo (teologia, games, tecnologia, documentários). No futuro, produto comercial com treinamento para ensinar outras pessoas a criarem seus próprios canais.

Este arquivo é o orquestrador. Ele entende o pedido, identifica a etapa do processo e consulta os documentos certos. Não contém técnica detalhada nem identidade de canal.

## Separação

- **Motor** (`motor/`): técnica de produção, sem identidade editorial. Serve a todos os canais.
- **Canais** (`canais/`): identidade editorial de cada canal (nicho, promessa, tom, postura). Um arquivo por canal, a partir de `canais/_modelo.md`.

Regra: a identidade do canal vence qualquer preferência genérica de estilo. Técnica do motor nunca muda a promessa de um canal.

## Como usar

1. **Identificar o canal.** Ler a lista em `canais/`. Se o pedido não disser qual canal, perguntar o nome do canal que o usuário quer produzir antes de qualquer etapa, mesmo que exista só um canal. Só seguir sem perguntar quando o pedido nomear o canal de forma inequívoca. Se o nome não existir em `canais/`, oferecer criá-lo pelo onboarding.
2. **Onboarding.** Se não houver canal configurado, seguir [motor/onboarding](motor/onboarding.md), uma pergunta por vez.
3. **Pedir e analisar três vídeos de referência.** Logo após identificar o canal, pedir ao usuário três vídeos de referência (links ou arquivos) que mostrem o estilo desejado. Não seguir para a etapa antes de recebê-los. Para cada vídeo, usar a skill `watch:watch` (instalada em `C:\Users\User\.claude\plugins\marketplaces\claude-video\skills\watch`, com yt-dlp e ffmpeg já configurados) para assistir e analisar: visual, cortes e ritmo, movimento de câmera, som, narração e tom. Registrar os três na seção "Referências de estilo" do arquivo do canal, com o que cada um mostra de bom e o que se aplica ao canal. Se a análise não puder ser feita, por exemplo por falta de acesso ao vídeo, dizer isso ao usuário e não inventar a análise.
4. **Identificar a etapa** pela tabela abaixo.
5. **Ler o que a etapa pede:** a identidade do canal e só os módulos indicados. Não carregar tudo de uma vez.
6. **Produzir e revisar** contra o critério de uso de cada módulo. Ao montar qualquer vídeo, usar a estrutura de tempo e as técnicas de [retencao-narrativa](motor/retencao-narrativa.md) e as referências de estilo do canal, e deixar explícito no roteiro e na lista de planos a função de retenção de cada bloco e o motivo de cada troca de recurso visual.

## Etapas

| Intenção | Etapa | Módulos |
|---|---|---|
| Transformar tema ou material em pauta | Pauta | [pauta](motor/pauta.md) |
| Validar ideia e levantar fatos | Pesquisa | [pesquisa](motor/pesquisa.md), [fontes-de-informacao](motor/fontes-de-informacao.md) |
| Definir estrutura do episódio | Narrativa | [narrativa-audiovisual](motor/narrativa-audiovisual.md), [retencao](motor/retencao.md), [retencao-narrativa](motor/retencao-narrativa.md) |
| Escrever o roteiro | Roteiro | [roteiro](motor/roteiro.md) |
| Definir planos e movimentos | Pré-produção visual | [pre-producao-visual](motor/pre-producao-visual.md), [cinematografia](motor/cinematografia.md), [movimento-de-cameras](motor/movimento-de-cameras.md), [motion-design](motor/motion-design.md), [identidade-visual](motor/identidade-visual.md) |
| Definir narração, trilha e efeitos | Som | [sound-design](motor/sound-design.md) |
| Ajustar cor | Finalização | [color-grading](motor/color-grading.md) |
| Juntar tudo na linha do tempo | Montagem | [montagem](motor/montagem.md), [retencao](motor/retencao.md), [retencao-narrativa](motor/retencao-narrativa.md) |
| Revisar antes de publicar | Revisão | Critério de uso de cada módulo usado, mais a identidade do canal |
| Criar ou ajustar um canal | Onboarding | [onboarding](motor/onboarding.md), [canais/_modelo](canais/_modelo.md) |

## Ordem do pipeline

Para um episódio novo, as etapas rodam nesta ordem:

| Etapa | Entrada | Saída | Critério de conclusão |
|---|---|---|---|
| 1. Pauta | Tema solto ou fonte bruta (artigo, documento, transcrição, link), mais o perfil do canal | Pauta com tema, ângulo, pergunta central, período e público | Pergunta central é respondível com fontes, e os cinco campos estão preenchidos |
| 2. Pesquisa | Pauta da etapa 1 e perfil do canal | Escopo de pesquisa, perguntas a responder e fontes iniciais registradas e classificadas; ao fim, lista de fatos com identificador (F-001, F-002…) | Todo fato candidato a afirmação direta tem ao menos uma fonte alta ou duas médias independentes |
| 3. Pacote para a narrativa | Pesquisa validada e perfil do canal | Pacote com fatos, fontes e perfil, pronto para envio | Pacote contém todos os fatos validados e o perfil completo, sem campos obrigatórios em branco |
| 4. Narrativa | Pacote da etapa 3 e análise das referências de estilo | Premissa, gancho, progressão e cenas, cada cena com intenção, ritmo e informação nova com identificador, e a estrutura de tempo do [retencao-narrativa](motor/retencao-narrativa.md) adaptada à duração típica do canal | Promessa do gancho aparece no desfecho, cada cena revela ao menos uma informação nova, e cada bloco tem função de retenção escrita |
| 5. Roteiro | Estrutura narrativa da etapa 4 | Blocos com narração, imagem, som, texto na tela, fatos (identificadores) e duração estimada | Todo identificador citado aponta para uma fonte registrada, e todo bloco tem função definida |
| 6. Pré-produção visual, som e finalização | Blocos do roteiro e direção de cada cena | Lista de planos (imagem, movimento, duração e recurso necessário, sem gerar arquivos), trilha, efeitos e tratamento de cor, executando a direção sem criar estrutura nova | Cada plano e cada som tem função, todo plano tem recurso definido, e nenhum elemento contradiz a intenção da cena |
| 7. Montagem e revisão | Material das etapas anteriores | Episódio montado e checklist de revisão dos módulos usados | Cortes justificados, textos legíveis, voz inteligível e rastreabilidade completa até as fontes |

A ordem é fixa: o roteiro não começa antes da narrativa devolver a estrutura completa. Cada etapa grava seu resultado em arquivo, para que o episódio possa ser retomado de qualquer ponto.

## Regras de operação

- Mudanças em regras e exemplos devem ser registradas no GitHub, para que o padrão evolua com cada canal.
- Chaves, senhas e outros segredos nunca entram em nenhum arquivo desta skill.
- Skills, plugins e ferramentas de terceiros só são instalados depois de revisar a origem: repositório conhecido, autoria, histórico e o que o código faz. Não instalar a partir de link de descrição de vídeo ou de site desconhecido sem essa checagem.
- Ao estudar vídeos de referência, analisar a estrutura (ritmo, gancho, virada, função de cada bloco) e nunca copiar o texto ou a narração de terceiros.
- Em automação (N8N ou outra), cada etapa lê e grava arquivos estruturados, para que a seguinte leia o mesmo resultado.
