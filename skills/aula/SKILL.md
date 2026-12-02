---
name: aula
description: Atalho do Professor de Inglês (plugin ingles) — prepara e dá a aula, por texto ou por voz na mesma conversa. Use quando o usuário digitar /ingles:aula.
disable-model-invocation: true
---

# /ingles:aula

Este é um atalho da skill **professor-ingles**.

1. Leia o arquivo `${CLAUDE_PLUGIN_ROOT}/skills/professor-ingles/SKILL.md` (se esse caminho não funcionar, use `../professor-ingles/SKILL.md`, na pasta vizinha a esta, ou procure a skill `professor-ingles` entre as skills instaladas) e siga as instruções dele, incluindo ler o `progresso.md` da pessoa e respeitar o estilo de professor gravado lá. Os arquivos citados nele (`references/`, `templates/`) ficam na pasta dessa skill.
2. Se esta for a primeira mensagem da conversa, comece a sua resposta com a linha `**Aula - (DD/MM/AAAA)**`, com a data de hoje (veja "Nome da conversa" na skill principal); se a conversa já tinha começado antes, não repita essa linha. Depois, em vez de começar pelo fluxo padrão, vá direto para esta ação: Dê a próxima aula (seção "Fluxo 2" e `references/aula.md`). Se a conversa estiver no app do Claude, onde a pessoa pode ligar o modo de voz, comece preparando por escrito, como em "Na mesma conversa" de `references/voz.md`, e espere ela falar. Se a pessoa mandou um tema junto, use esse tema no bloco principal.
3. Se esta ação precisar do progresso e ele ainda não existir, explique isso em uma linha e ofereça fazer o nivelamento primeiro.
4. Ao terminar, registre esta conversa com uma linha no histórico do progresso (`progresso.md`), como manda a skill principal, mesmo que nada mais mude. Se a agenda estiver no modo automático (seção "Agenda"), sincronize a agenda seguindo `references/agenda.md`.

Se a skill `professor-ingles` não for encontrada, avise a pessoa que o plugin `ingles` parece incompleto e que vale reinstalar.

Texto enviado junto com o atalho (pode estar vazio): $ARGUMENTS
