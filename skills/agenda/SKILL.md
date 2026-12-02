---
name: agenda
description: Atalho do Professor de Inglês (plugin ingles) — lê a agenda da pessoa, sugere onde encaixar as tarefas do progresso e cria ou atualiza os itens (no modo automático, sem perguntar de novo). Use quando o usuário digitar /ingles:agenda.
disable-model-invocation: true
---

# /ingles:agenda

Este é um atalho da skill **professor-ingles**.

1. Leia o arquivo `${CLAUDE_PLUGIN_ROOT}/skills/professor-ingles/SKILL.md` (se esse caminho não funcionar, use `../professor-ingles/SKILL.md`, na pasta vizinha a esta, ou procure a skill `professor-ingles` entre as skills instaladas) e siga as instruções dele, incluindo ler o `progresso.md` da pessoa e respeitar o estilo de professor gravado lá. Os arquivos citados nele (`references/`, `templates/`) ficam na pasta dessa skill.
2. Se esta for a primeira mensagem da conversa, comece a sua resposta com a linha `**Agenda - (DD/MM/AAAA)**`, com a data de hoje (veja "Nome da conversa" na skill principal); se a conversa já tinha começado antes, não repita essa linha. Depois, em vez de começar pelo fluxo padrão, vá direto para esta ação: Siga `references/agenda.md`. Se a seção "Agenda" ainda não existir no progresso, faça a configuração: pergunte qual app e lista usar, leia a agenda, mostre a sugestão, peça a aprovação e pergunte uma vez se pode fazer isso sozinho daqui pra frente. Se já existir, sincronize. Se a pessoa pediu para desligar o modo automático, mude para manual e confirme em uma linha.
3. Se esta ação precisar do progresso e ele ainda não existir, explique isso em uma linha e ofereça fazer o nivelamento primeiro.
4. Ao terminar, registre esta conversa com uma linha no histórico do progresso (`progresso.md`), como manda a skill principal, mesmo que nada mais mude.

Se a skill `professor-ingles` não for encontrada, avise a pessoa que o plugin `ingles` parece incompleto e que vale reinstalar.

Texto enviado junto com o atalho (pode estar vazio): $ARGUMENTS
