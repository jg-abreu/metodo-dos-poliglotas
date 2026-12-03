---
name: nivelamento
description: Atalho do Professor de Inglês (plugin ingles) — faz ou refaz o nivelamento e cria o perfil. Use quando o usuário digitar /ingles:nivelamento.
disable-model-invocation: true
---

# /ingles:nivelamento

Este é um atalho da skill **professor-ingles**.

1. Leia o arquivo `${CLAUDE_PLUGIN_ROOT}/skills/professor-ingles/SKILL.md` (se esse caminho não funcionar, use `../professor-ingles/SKILL.md`, na pasta vizinha a esta, ou procure a skill `professor-ingles` entre as skills instaladas) e siga as instruções dele, incluindo ler o `progresso.md` da pessoa e respeitar o estilo de professor gravado lá. Os arquivos citados nele (`references/`, `templates/`) ficam na pasta dessa skill.
2. Se esta for a primeira mensagem da conversa, comece a sua resposta com a linha `**Nivelamento - (DD/MM/AAAA)**`, com a data de hoje (veja "Nome da conversa" na skill principal); se a conversa já tinha começado antes, não repita essa linha. Depois, em vez de começar pelo fluxo padrão, vá direto para esta ação: Faça o nivelamento (seção "Fluxo 1" e `references/nivelamento.md`). Se o progresso já existir, refaça o perfil sem apagar aulas, vocabulário nem erros recorrentes.
3. Ao terminar, registre esta conversa com uma linha no histórico do progresso (`progresso.md`), como manda a skill principal. Se a agenda estiver no modo automático (seção "Agenda"), sincronize a agenda seguindo `references/agenda.md`. Se o balanço do mês ainda não for uma tarefa agendada, ofereça em uma linha, seguindo `references/tarefas-agendadas.md`, e crie só com o "sim". Só fale em agendar se houver uma ferramenta de agendamento que sirva (a lista do que serve e do que não serve está em "Quando oferecer"): na aba Code, algo como `create_scheduled_task`; nas conversas e Projetos do app, algo como `create_trigger`, criado com a opção de rodar no computador da pessoa. Antes de decidir, procure entre as ferramentas que precisam ser carregadas (busque por "scheduled task", "schedule" e "trigger"); sem nenhuma que sirva, não diga nada sobre agendar.

Se a skill `professor-ingles` não for encontrada, avise a pessoa que o plugin `ingles` parece incompleto e que vale reinstalar.

Texto enviado junto com o atalho (pode estar vazio): $ARGUMENTS
