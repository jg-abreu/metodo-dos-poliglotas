---
name: shadowing
description: Atalho do Método dos Poliglotas (plugin ingles) — prepara uma sessão de shadowing (repetir trechos em voz alta logo depois de ouvir, imitando o ritmo) para fazer por voz, de preferência com um trecho do conteúdo que a pessoa está assistindo. Use quando o usuário digitar /ingles:shadowing.
disable-model-invocation: true
---

# /ingles:shadowing

Este é um atalho da skill **professor-ingles**.

1. Leia o arquivo `${CLAUDE_PLUGIN_ROOT}/skills/professor-ingles/SKILL.md` (se esse caminho não funcionar, use `../professor-ingles/SKILL.md`, na pasta vizinha a esta, ou procure a skill `professor-ingles` entre as skills instaladas) e siga as instruções dele, incluindo ler o `progresso.md` da pessoa e respeitar o estilo gravado lá. Os arquivos citados nele (`references/`, `templates/`) ficam na pasta dessa skill.
2. Se esta for a primeira mensagem da conversa, comece a sua resposta com a linha `**Shadowing - (DD/MM/AAAA)**`, com a data de hoje (veja "Nome da conversa" na skill principal); se a conversa já tinha começado antes, não repita essa linha. Depois, em vez de começar pelo fluxo padrão, vá direto para esta ação: Prepare uma sessão de shadowing seguindo "Sessão de shadowing" em `references/voz.md`. Se a pessoa mandou junto um trecho, uma transcrição ou um link do que está assistindo, use esse material; se mandou um tema, use o tema; se nada veio, prefira um trecho do que está em "Assistindo agora" na lista de conteúdos.
3. Se esta ação precisar do progresso e ele ainda não existir, explique isso em uma linha e ofereça fazer o nivelamento primeiro.
4. Ao terminar, registre esta conversa com uma linha no histórico do progresso (`progresso.md`), como manda a skill principal, mesmo que nada mais mude. Se a agenda estiver no modo automático (seção "Agenda"), sincronize a agenda seguindo `references/agenda.md`.

Se a skill `professor-ingles` não for encontrada, avise a pessoa que o plugin `ingles` parece incompleto e que vale reinstalar.

Texto enviado junto com o atalho (pode estar vazio): $ARGUMENTS
