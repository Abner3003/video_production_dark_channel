# Retrato de 2026-12-29, depois da etapa de pauta

## Estado do projeto neste retrato

- `skill.md`: orquestrador. Pipeline de sete etapas: pauta, pesquisa, pacote para a narrativa, narrativa, roteiro, pré-produção visual com som e finalização, montagem e revisão.
- `canais/`: `_modelo.md` (modelo de identidade) e `alem-do-jogo.md` (perfil do canal).
- `motor/`: técnica sem identidade editorial. Inclui pauta, pesquisa, fontes de informação, narrativa, retenção, roteiro, pré-produção visual, identidade visual, cinematografia, movimento de câmera, motion design, sound design, color grading, montagem, onboarding, migrações e referências cinematográficas (vazio).

## O que mudou nesta data

- Criada a etapa de pauta (`motor/pauta.md`): recebe tema solto ou fonte bruta, com o perfil do canal, e entrega tema, ângulo, pergunta central, período e público.
- A pesquisa passou a receber só a pauta delimitada. Antes, aceitava fonte bruta e delimitava o escopo a partir dela. Detalhes em `motor/migracoes.md`.
- Tipografia e licenças foram para `motor/identidade-visual.md`. O antigo `fontes.md` deixou de existir.
- Fatos de pesquisa ganharam identificadores (F-001, F-002…), ligados às fontes registradas e rastreados até o roteiro.
- Criada a pré-produção visual (`motor/pre-producao-visual.md`), que gera a lista de planos sem gerar arquivos.
- Narrativa com contrato explícito de entrada e saída.
- Entradas, saídas e critérios de conclusão em cada etapa do pipeline.

## Decisões tomadas

- A entrada da pesquisa é só a pauta delimitada. Fonte bruta passa pela etapa de pauta antes.
- Narrativa recebe pesquisa validada e perfil editorial, e devolve premissa, gancho, progressão e cenas. Não define ferramenta.
- Identificadores de fato e referências de origem acompanham a estrutura até o roteiro, sem precisar aparecer no texto final.
- A pré-produção visual planeja planos (imagem, movimento, duração e recurso) e não gera arquivos. A geração só começa com a lista completa e aprovada.
- Tipografia e licenças ficam em identidade visual. Fontes de informação ficam em pesquisa.
- O Além do Jogo é só um perfil de canal. O motor não tem regra própria para ele.
- Git fica para quando o estado estiver redondo. O primeiro commit marca essa base.

## Pendências

- Revisar a arquitetura com a estrutura na mão: motor, perfis de canal, onboarding e integração com N8N, nessa ordem.
- Decidir se o orquestrador deve exigir a ordem do pipeline de forma explícita (já está descrita, falta decidir se é regra obrigatória).
- Preencher `motor/referencias-cinematograficas.md`, que está vazio.
- Expandir `motor/color-grading.md` com valores e exemplos, quando houver quadros aprovados do canal.
- Calibrar a estimativa de palavras por segundo em `motor/roteiro.md` com a primeira gravação real.
- Decidir a estrutura para vários canais em paralelo, se o motor deve ficar em pasta própria.
- Integração com N8N ainda não foi desenhada.
- Watch (plugin de análise de vídeo) está instalado, mas não testado. Faltam Python 3.10+, FFmpeg e yt-dlp.

## Limites deste retrato

- Não há repositório git. O histórico anterior a esta data não foi preservado, exceto pelo que está em `motor/migracoes.md`.
- A pasta `backups/` ficou fora deste retrato, para não duplicar cópias.
