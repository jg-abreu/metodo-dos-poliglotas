---
name: assistir
description: Atalho do Método dos Poliglotas (plugin ingles) — recomenda séries, vídeos, canais, podcasts e leituras em inglês pelo nível e pelos interesses da pessoa, monta a lista de conteúdos e soma as horas de exposição. Use quando o usuário digitar /ingles:assistir.
disable-model-invocation: true
---

# /ingles:assistir

Este é um atalho da skill **professor-ingles**.

1. Leia o arquivo `${CLAUDE_PLUGIN_ROOT}/skills/professor-ingles/SKILL.md` (se esse caminho não funcionar, use `../professor-ingles/SKILL.md`, na pasta vizinha a esta, ou procure a skill `professor-ingles` entre as skills instaladas) e siga as instruções dele, incluindo ler o `progresso.md` da pessoa e respeitar o estilo gravado lá. Os arquivos citados nele (`references/`, `templates/`) ficam na pasta dessa skill.
2. Se esta for a primeira mensagem da conversa, comece a sua resposta com a linha `**Assistir - (DD/MM/AAAA)**`, com a data de hoje (veja "Nome da conversa" na skill principal); se a conversa já tinha começado antes, não repita essa linha. Depois, em vez de começar pelo fluxo padrão, vá direto para esta ação: Siga "`/ingles:assistir`" em `references/exposicao.md`. Sem texto junto, recomende o que ver agora; com um tema, um nome ou um link, responda sobre ele; com um relato do que ela viu ("vi 2 episódios, uns 50 min"), some as horas e atualize a lista de conteúdos. Use a busca na web para conferir que cada recomendação existe; nunca invente títulos nem links.
3. Se esta ação precisar do progresso e ele ainda não existir, explique isso em uma linha e ofereça fazer o nivelamento primeiro.
4. Ao terminar, registre esta conversa com uma linha no histórico do progresso (`progresso.md`), como manda a skill principal, mesmo que nada mais mude. Se a agenda estiver no modo automático (seção "Agenda"), sincronize a agenda seguindo `references/agenda.md`.

Se a skill `professor-ingles` não for encontrada, avise a pessoa que o plugin `ingles` parece incompleto e que vale reinstalar.

Texto enviado junto com o atalho (pode estar vazio): $ARGUMENTS
