---
name: licao
description: Atalho do Método dos Poliglotas (plugin ingles) — lição de casa opcional: faz a lição da última prática aqui no chat (ou gera uma avulsa, para quem não usa lição), um item por vez num popup (ou como formulário), e corrige as respostas. Use quando o usuário digitar /ingles:licao.
disable-model-invocation: true
---

# /ingles:licao

Este é um atalho da skill **professor-ingles**.

1. Leia o arquivo `${CLAUDE_PLUGIN_ROOT}/skills/professor-ingles/SKILL.md` (se esse caminho não funcionar, use `../professor-ingles/SKILL.md`, na pasta vizinha a esta, ou procure a skill `professor-ingles` entre as skills instaladas) e siga as instruções dele, incluindo ler o `progresso.md` da pessoa e respeitar o estilo gravado lá. Os arquivos citados nele (`references/`, `templates/`) ficam na pasta dessa skill.
2. Se esta for a primeira mensagem da conversa, comece a sua resposta com a linha `**Lição - (DD/MM/AAAA)**`, com a data de hoje (veja "Nome da conversa" na skill principal); se a conversa já tinha começado antes, não repita essa linha. Depois, em vez de começar pelo fluxo padrão, vá direto para esta ação: Siga "/ingles:licao" e "Como fazer no chat" em `references/licao-de-casa.md`: sem texto junto, faça a lição pendente da última aula (se não houver, gere e faça): de preferência um popup por item, com campo para digitar e correção logo depois de cada resposta; sem popup, o formulário em texto, corrigido de uma vez; com respostas coladas, corrija e atualize o progresso. Nunca gere HTML.
3. Se esta ação precisar do progresso e ele ainda não existir, explique isso em uma linha e ofereça fazer o nivelamento primeiro.
4. Ao terminar, registre esta conversa com uma linha no histórico do progresso (`progresso.md`), como manda a skill principal, mesmo que nada mais mude. Se a agenda estiver no modo automático (seção "Agenda"), sincronize a agenda seguindo `references/agenda.md`.

Se a skill `professor-ingles` não for encontrada, avise a pessoa que o plugin `ingles` parece incompleto e que vale reinstalar.

Texto enviado junto com o atalho (pode estar vazio): $ARGUMENTS
