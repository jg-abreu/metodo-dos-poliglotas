---
name: progresso
description: Atalho do Professor de Inglês (plugin ingles) — mostra a evolução até aqui. Use quando o usuário digitar /ingles:progresso.
disable-model-invocation: true
---

# /ingles:progresso

Este é um atalho da skill **professor-ingles**.

1. Leia o arquivo `${CLAUDE_PLUGIN_ROOT}/skills/professor-ingles/SKILL.md` (se esse caminho não funcionar, use `../professor-ingles/SKILL.md`, na pasta vizinha a esta, ou procure a skill `professor-ingles` entre as skills instaladas) e siga as instruções dele, incluindo ler o `progresso.md` da pessoa e respeitar o estilo de professor gravado lá. Os arquivos citados nele (`references/`, `templates/`) ficam na pasta dessa skill.
2. Em vez de começar pelo fluxo padrão, vá direto para esta ação: Mostre a evolução (seção "Progresso"): notas ao longo das aulas, erros superados, vocabulário que já usa sem ajuda, aulas feitas e ritmo da rotina. Poucas linhas, sem escrever arquivos além da linha no histórico.
3. Se esta ação precisar do progresso e ele ainda não existir, explique isso em uma linha e ofereça fazer o nivelamento primeiro.

Se a skill `professor-ingles` não for encontrada, avise a pessoa que o plugin `ingles` parece incompleto e que vale reinstalar.

Texto enviado junto com o atalho (pode estar vazio): $ARGUMENTS
