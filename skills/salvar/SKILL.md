---
name: salvar
description: Atalho do Professor de Inglês (plugin ingles) — salva no progresso a aula ou a sessão de shadowing desta conversa (por texto ou voz), ou uma aula a partir de um relatório colado. Use quando o usuário digitar /ingles:salvar.
disable-model-invocation: true
---

# /ingles:salvar

Este é um atalho da skill **professor-ingles**.

1. Leia o arquivo `${CLAUDE_PLUGIN_ROOT}/skills/professor-ingles/SKILL.md` (se esse caminho não funcionar, use `../professor-ingles/SKILL.md`, na pasta vizinha a esta, ou procure a skill `professor-ingles` entre as skills instaladas) e siga as instruções dele, incluindo ler o `progresso.md` da pessoa e respeitar o estilo de professor gravado lá. Os arquivos citados nele (`references/`, `templates/`) ficam na pasta dessa skill.
2. Em vez de começar pelo fluxo padrão, vá direto para esta ação: Salve a aula seguindo "`/ingles:salvar`" em `references/voz.md`. Se nada foi colado junto, a aula (ou a sessão de shadowing) está nesta conversa: leia a conversa desde o plano preparado. Se a pessoa colou um relatório, use o relatório. Não dê a aula de novo. Se não houver aula nem relatório, diga isso em uma linha.
3. Se esta ação precisar do progresso e ele ainda não existir, explique isso em uma linha e ofereça fazer o nivelamento primeiro.
4. Ao terminar, confira se a conversa ficou registrada com uma linha no histórico do progresso (`progresso.md`), como manda a skill principal, mesmo que nada mais mude. Se a agenda estiver no modo automático (seção "Agenda"), sincronize a agenda seguindo `references/agenda.md`.

Se a skill `professor-ingles` não for encontrada, avise a pessoa que o plugin `ingles` parece incompleto e que vale reinstalar.

Texto enviado junto com o atalho (pode estar vazio): $ARGUMENTS
