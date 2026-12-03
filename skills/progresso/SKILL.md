---
name: progresso
description: Atalho do Método dos Poliglotas (plugin ingles) — mostra a evolução até aqui: horas de exposição, notas, erros superados e vocabulário. Use quando o usuário digitar /ingles:progresso.
disable-model-invocation: true
---

# /ingles:progresso

Este é um atalho da skill **professor-ingles**.

1. Leia o arquivo `${CLAUDE_PLUGIN_ROOT}/skills/professor-ingles/SKILL.md` (se esse caminho não funcionar, use `../professor-ingles/SKILL.md`, na pasta vizinha a esta, ou procure a skill `professor-ingles` entre as skills instaladas) e siga as instruções dele, incluindo ler o `progresso.md` da pessoa e respeitar o estilo gravado lá. Os arquivos citados nele (`references/`, `templates/`) ficam na pasta dessa skill.
2. Se esta for a primeira mensagem da conversa, comece a sua resposta com a linha `**Progresso - (DD/MM/AAAA)**`, com a data de hoje (veja "Nome da conversa" na skill principal); se a conversa já tinha começado antes, não repita essa linha. Depois, em vez de começar pelo fluxo padrão, vá direto para esta ação: Mostre a evolução (seção "Progresso"): primeiro as horas de exposição e o que ela está consumindo, depois as notas ao longo das práticas, erros superados, vocabulário que já usa sem ajuda, práticas feitas e ritmo da rotina. Poucas linhas, sem escrever arquivos além da linha no histórico.
3. Se esta ação precisar do progresso e ele ainda não existir, explique isso em uma linha e ofereça fazer o nivelamento primeiro.
4. Ao terminar, registre esta conversa com uma linha no histórico do progresso (`progresso.md`), como manda a skill principal, mesmo que nada mais mude. Se a agenda estiver no modo automático (seção "Agenda"), sincronize a agenda seguindo `references/agenda.md`. Se o balanço do mês ainda não for uma tarefa agendada, recomende agendar em uma linha, seguindo "Quando oferecer" em `references/tarefas-agendadas.md`. Só fale em agendar se houver uma ferramenta de agendamento que sirva (a lista do que serve e do que não serve está em "Quando oferecer"): na aba Code, algo como `create_scheduled_task`; nas conversas e Projetos do app, algo como `create_trigger`, criado com a opção de rodar no computador da pessoa. Antes de decidir, procure entre as ferramentas que precisam ser carregadas (busque por "scheduled task", "schedule" e "trigger"); sem nenhuma que sirva, não diga nada sobre agendar.

Se a skill `professor-ingles` não for encontrada, avise a pessoa que o plugin `ingles` parece incompleto e que vale reinstalar.

Texto enviado junto com o atalho (pode estar vazio): $ARGUMENTS
