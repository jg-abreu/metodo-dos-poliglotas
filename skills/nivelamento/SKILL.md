---
name: nivelamento
description: Atalho do Professor de Inglês (plugin ingles) — faz ou refaz o nivelamento e cria o perfil. Use quando o usuário digitar /ingles:nivelamento.
disable-model-invocation: true
---

# /ingles:nivelamento

Este é um atalho da skill **professor-ingles**.

1. Leia o arquivo `${CLAUDE_PLUGIN_ROOT}/skills/professor-ingles/SKILL.md` (se esse caminho não funcionar, use `../professor-ingles/SKILL.md`, na pasta vizinha a esta, ou procure a skill `professor-ingles` entre as skills instaladas) e siga as instruções dele, incluindo ler o `progresso.md` da pessoa e respeitar o estilo de professor gravado lá. Os arquivos citados nele (`references/`, `templates/`) ficam na pasta dessa skill.
2. Em vez de começar pelo fluxo padrão, vá direto para esta ação: Faça o nivelamento (seção "Fluxo 1" e `references/nivelamento.md`). Se o progresso já existir, refaça o perfil sem apagar aulas, vocabulário nem erros recorrentes.

Se a skill `professor-ingles` não for encontrada, avise a pessoa que o plugin `ingles` parece incompleto e que vale reinstalar.

Texto enviado junto com o atalho (pode estar vazio): $ARGUMENTS
