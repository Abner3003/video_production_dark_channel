# Migrações

Registro de mudanças estruturais na skill. Cada entrada diz o que mudou, por quê e onde está o estado anterior.

## 2026-12-29: fonte bruta sai da pesquisa e entra na etapa de pauta

**Antes:** a pesquisa aceitava fonte bruta (artigo, documento, transcrição, link) como ponto de partida e delimitava o escopo a partir dela.

**Depois:** a pesquisa recebe só a pauta delimitada (tema, ângulo, pergunta central, período e público). A nova etapa de pauta ([pauta](pauta.md)) recebe o tema solto ou a fonte bruta, junto com o perfil do canal, e entrega a pauta.

**Motivo:** separar a delimitação do material cru da pesquisa. Com isso, a pesquisa tem escopo claro e não precisa interpretar material sem recorte.

**Estado anterior:** o texto exato da versão anterior não foi preservado. Não havia repositório git nem diff quando a mudança foi feita. O que ficou registrado é a mudança de comportamento acima.

**Backups a partir desta data:** cópia completa de `skill.md`, `motor/` e `canais/` em `backups/`, com a data e um nome curto. O primeiro está em `backups/2026-12-29_pos-pauta/`, e representa o estado depois desta mudança.
