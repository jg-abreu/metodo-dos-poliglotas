---
name: frases
description: Atalho do Método dos Poliglotas (plugin ingles) — explica e guarda as frases que a pessoa pegou em séries, vídeos, podcasts ou leituras, ou corrige uma frase que ela tentou montar sozinha (dizendo se está certa, por que não e como um nativo diria), para usar depois na prática. Use quando o usuário digitar /ingles:frases.
disable-model-invocation: true
---

# /ingles:frases

Este é um atalho da skill **professor-ingles**.

1. Leia o arquivo `${CLAUDE_PLUGIN_ROOT}/skills/professor-ingles/SKILL.md` (se esse caminho não funcionar, use `../professor-ingles/SKILL.md`, na pasta vizinha a esta, ou procure a skill `professor-ingles` entre as skills instaladas) e siga as instruções dele, incluindo ler o `progresso.md` da pessoa e respeitar o estilo gravado lá. Os arquivos citados nele (`references/`, `templates/`) ficam na pasta dessa skill.
2. Se esta for a primeira mensagem da conversa, comece a sua resposta com a linha `**Frases - (DD/MM/AAAA)**`, com a data de hoje (veja "Nome da conversa" na skill principal); se a conversa já tinha começado antes, não repita essa linha. Depois, em vez de começar pelo fluxo padrão, vá direto para esta ação: Siga "`/ingles:frases`" em `references/exposicao.md`: se vieram frases que ela pegou, explique cada uma, guarde só as que servem para ela agora (com a origem) e peça uma frase nova dela com uma das expressões; se veio uma tentativa dela (o que quis dizer e como tentou), siga "Uma tentativa dela": diga se está certa, por que não, a forma natural e alternativas. Se nada veio junto, peça para ela colar as frases ou a tentativa.
3. Se esta ação precisar do progresso e ele ainda não existir, explique isso em uma linha e ofereça fazer o nivelamento primeiro.
4. Ao terminar, registre esta conversa com uma linha no histórico do progresso (`progresso.md`), como manda a skill principal, mesmo que nada mais mude. Se a agenda estiver no modo automático (seção "Agenda"), sincronize a agenda seguindo `references/agenda.md`.

Se a skill `professor-ingles` não for encontrada, avise a pessoa que o plugin `ingles` parece incompleto e que vale reinstalar.

Texto enviado junto com o atalho (pode estar vazio): $ARGUMENTS
