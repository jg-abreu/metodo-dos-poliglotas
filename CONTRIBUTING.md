# Como contribuir

Obrigado pelo interesse em melhorar o Professor de Inglês! Este é um projeto pessoal mantido por uma pessoa, então as contribuições seguem algumas regras para o professor continuar coerente.

## Issues: sempre bem-vindas

Abra uma issue para:
- **Reportar um erro**: o professor ensinou algo errado, corrigiu o que estava certo ou agiu de um jeito estranho (cole o trecho da conversa, sem dados pessoais).
- **Avisar sobre informação desatualizada**: uma ferramenta que mudou, um formato de prova que mudou, um link quebrado.
- **Sugerir uma ideia**: um atalho novo, uma atividade, um objetivo que falta.

Antes de abrir, veja se já existe uma issue parecida.

## Pull requests: aceitos para estas áreas

| Tipo de contribuição | Aceito? |
|---|---|
| Correções de inglês, de português, de informação e de links | ✅ Sim |
| Novos itens em `references/interferencia-ptbr.md` (com exemplo e de onde vem o erro) | ✅ Sim |
| Novos objetivos em `references/objetivos.md` (ex.: inglês para saúde, aviação, atendimento), seguindo o formato dos que já existem | ✅ Sim |
| Melhorias no modelo da lição de casa (`templates/licao.html`) que não mudam o formato dos dados | ✅ Sim |
| Mudanças no jeito do professor, na política de correção, nos blocos da aula ou nos atalhos (`SKILL.md`, `correcao.md`, `aula.md`, pastas dos atalhos em `skills/`, `.claude-plugin/`) | 💬 Abra uma issue primeiro para conversarmos |

Pull requests fora dessas áreas, ou sem uma issue prévia quando ela é pedida, podem ser fechados sem revisão. Não é nada pessoal: é a forma de manter o projeto organizado.

## Boas práticas

- **Uma mudança por pull request.** Fica mais fácil revisar.
- **Explique o porquê** na descrição. Para mudanças no método, cite de onde vem a ideia (estudo, livro, experiência como professor).
- **Siga o estilo do projeto**: português do Brasil, tom direto e acolhedor, instruções que explicam o motivo em vez de só mandar.
- **Não coloque dados pessoais** (seus ou de outras pessoas) nos exemplos.
- **Teste** a mudança usando a skill num agente antes de enviar, sempre que possível.

## Versões e changelog

O projeto usa [versionamento semântico](https://semver.org/lang/pt-BR/) e registra as mudanças em [CHANGELOG.md](CHANGELOG.md). Em pull requests, acrescente sua mudança na seção **Não lançado** do changelog; quem mantém o projeto decide o número da versão na hora do lançamento.

| Tipo de versão | Quando |
|---|---|
| **Major** (2.0.0) | Mudança que quebra o uso: atalho removido ou renomeado, ou progresso que precisa de migração (o "Formato do progresso" sobe) |
| **Minor** (1.1.0) | Funcionalidade nova: atalho, objetivo, atividade, seção opcional do progresso |
| **Patch** (1.0.1) | Correções: informação desatualizada, links, português, instruções mais claras |

Se a mudança altera a estrutura do `progresso.md`, suba o "Formato do progresso" em `references/modelo-progresso.md` e acrescente uma linha na tabela de formatos dizendo o que mudou e como migrar.

### Lançando uma versão (quem mantém)

1. Mova os itens de **Não lançado** para uma seção nova com a versão e a data, e atualize o campo `version` em `.claude-plugin/plugin.json`. Sem essa mudança, quem já instalou o plugin não recebe a atualização.
2. Faça o commit e crie a tag: `git tag -a v1.0.0 -m "v1.0.0"`.
3. Envie com `git push origin main --tags` e crie a release no GitHub com o texto da seção do changelog (`gh release create v1.0.0 --notes-file <arquivo>`).

## Tempo de resposta

Este projeto é mantido no tempo livre. Issues e pull requests podem levar alguns dias (ou mais) para serem respondidos. Obrigado pela paciência!
