# Onboarding de primeira execução

## Quando usar

Quando o pedido não tiver canal configurado, ou quando `canais/` estiver vazio.

## Regra principal

Entreviste de forma progressiva. Faça **uma pergunta por vez**, espere a resposta, salve e só então faça a próxima. Nunca despeje o questionário inteiro de uma vez.

## Sequência

1. **Nicho.** Pergunte apenas isto primeiro: "Qual é o nicho do canal? Por exemplo: games, teologia, tecnologia ou documentários."
2. **Nome e promessa.** Com o nicho em mãos: "Qual é o nome do canal e, em uma frase, o que ele promete ao espectador?"
3. **Tom.** "Escolha três palavras que descrevam o tom do canal."
4. **Formato.** "Qual é a duração típica de um episódio?"
5. **Público e idioma.** "Para quem o canal fala e em qual idioma?"
6. **Postura editorial.** "O que o canal nunca faz?"
7. **Modelo de imagem.** "Qual modelo de geração de imagem você usa para este canal? Se não tiver um modelo específico, responda 'não tenho modelo específico'."
8. **Modelo de vídeo.** "Qual modelo de geração de vídeo você usa para este canal? Se não tiver um modelo específico, responda 'não tenho modelo específico'."

Nas perguntas 7 e 8, a opção "não tenho modelo específico" é válida e não deve ser trocada por um modelo sugerido. Nunca assumir um modelo que o usuário não informou.

Só avance para a pergunta seguinte depois de salvar a resposta anterior.

## Ao final

- Criar `canais/<slug>.md` a partir de `canais/_modelo.md`, com o slug em minúsculas e sem acentos.
- Preencher as seções de identidade com as respostas.
- Preencher a seção "Recursos de geração" com os modelos de imagem e de vídeo, ou com "não tenho modelo específico".
- Deixar os campos de referência visual e de aplicação do motor em branco. Eles serão preenchidos quando houver quadros e exemplos aprovados.
- Registrar a data no registro de mudanças.

## Quando evitar

- Perguntar sobre equipamento, ferramentas ou fontes antes de a identidade estar definida.
- Pular a etapa de nicho e ir direto para a produção.
- Salvar um canal com campos obrigatórios em branco sem avisar.
