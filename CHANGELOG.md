# Changelog

Todas as mudanças relevantes do projeto ficam aqui. O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e as versões seguem o [versionamento semântico](https://semver.org/lang/pt-BR/) (as regras estão em [CONTRIBUTING.md](CONTRIBUTING.md)).

## [Não lançado]

## [1.3.0] - 2026-12-02

### Adicionado
- Balanço do mês como tarefa agendada no app do Claude para computador: no dia 1, escreve o resumo do mês no progresso (aulas, notas, erros superados, vocabulário novo, ritmo da rotina) e conta a revisão atrasada, sem precisar da pessoa. O professor oferece no fim do nivelamento e do `/ingles:rotina`, e recomenda em uma linha no fim do `/ingles:progresso` quando a tarefa ainda não existe. Serve a tarefa agendada da aba Code ou o gatilho agendado das conversas e Projetos, desde que rode no computador da pessoa.
- Seções opcionais "Resumos mensais" e "Tarefas agendadas" no progresso (sem mudança de formato).

### Alterado
- A lição de casa é feita no chat, com `/ingles:licao`: um item por vez num popup, com campo para digitar e correção logo depois de cada resposta (com "Quero uma dica" e "Pular este item"). Onde não houver popup, vira um formulário em texto, respondido numa mensagem só. No fim da aula, a lição só é salva em `licoes/AulaN-licao.md` (com o gabarito no fim), sem mostrar os exercícios, para ela tentar lembrar um ou dois dias depois.

### Removido
- A lição em HTML (`templates/licao.html`). Lições antigas continuam valendo: é só colar as respostas no `/ingles:licao`.

## [1.2.0] - 2026-12-02

### Adicionado
- `/ingles:anki` agora faz a revisão espaçada na própria conversa, estilo Anki: até 10 cartões vencidos por vez (os mais atrasados primeiro), a pessoa escreve a frase inteira antes de ver a resposta, a nota decide o estágio e as novas datas vão para o progresso. Sem app de fora, o que resolve quem não quer pagar o Anki no iPhone.

### Alterado
- A exportação para o Anki passou para `/ingles:anki exportar`. O arquivo gerado é o mesmo de antes.

## [1.1.0] - 2026-12-02

### Adicionado
- `/ingles:agenda`: lê a agenda da pessoa (TickTick, Todoist, Google Calendar ou o app conectado), sugere onde encaixar as tarefas do progresso sem lotar dias cheios e cria os itens depois da aprovação.
- Modo automático: autorizado uma vez, a agenda é sincronizada no fim de cada conversa, sempre lendo a semana antes. Os itens do plugin ganham etiqueta própria e ficam registrados no progresso para não duplicar.
- Seção opcional "Agenda" no progresso (sem mudança de formato).

## [1.0.4] - 2026-12-01

### Alterado
- Descrições padronizadas com o plugin irmão: o plugin, o marketplace e todos os atalhos seguem o mesmo formato ("Atalho do <nome> (plugin <x>) — <o que faz>. Use quando o usuário digitar /<x>:<atalho>.").

## [1.0.3] - 2026-12-01

### Corrigido
- A linha com o nome da conversa só aparece quando o atalho abre a conversa. Um atalho usado no meio de uma conversa que já começou não repete a linha.

## [1.0.2] - 2026-12-01

### Corrigido
- Os atalhos agora seguem as regras gerais que eles pulavam: a primeira resposta começa com o nome da conversa (`<Tipo> - (DD/MM/AAAA)`) e a conversa sempre ganha uma linha no histórico do progresso.

## [1.0.1] - 2026-12-01

Primeira versão lançada.

### Adicionado
- Professor de inglês com nivelamento pela fala, aulas em seis blocos (texto ou voz) e estilos acolhedor, equilibrado e exigente.
- Política de correção por nível: triagem do que corrigir, sinal antes da resposta, padrões com regra e exemplos, level-ups.
- Lista de erros típicos de falantes de português.
- Aula por voz na mesma conversa do app do Claude: preparar por texto (`/ingles:aula`), falar por voz e salvar por texto (`/ingles:salvar`). Para o celular, briefing e relatório.
- Cada conversa ganha um nome com o tipo e a data (`Aula - (DD/MM/AAAA)`, `Shadowing - (...)`), no mesmo padrão do plugin `mentor`.
- README com "Onde ficam seus arquivos" e "Usar com um Projeto do Claude", na mesma estrutura do mentor.
- `/ingles:shadowing`: sessão de shadowing por voz com trechos feitos do vocabulário e dos erros da pessoa.
- Pasta do curso escolhida pela conversa: uma pasta ligada à conversa no app do Claude ou `~/.professor-ingles/`.
- Plugin `ingles` com marketplace próprio, instalável pelo app do Claude e pelo Claude Code. `scripts/empacotar.ps1` gera o `.zip` do plugin para testes.
- Revisão espaçada do vocabulário e dos erros recorrentes, e exportação para o Anki.
- Lição de casa interativa em HTML, com tradução de ida e volta.
- Rotina semanal de estudo fora das aulas.
- Objetivos: entrevista em tecnologia, trabalho e reuniões, provas, fluência e começar do zero.
- Arquivo de progresso (`progresso.md` na pasta do curso). **Formato do progresso: 1.**
- Onze atalhos (`/ingles:aula`, `/ingles:salvar`, `/ingles:shadowing`...).

[Não lançado]: https://github.com/jg-abreu/professor-ingles/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/jg-abreu/professor-ingles/releases/tag/v1.1.0
[1.0.4]: https://github.com/jg-abreu/professor-ingles/releases/tag/v1.0.4
[1.0.3]: https://github.com/jg-abreu/professor-ingles/releases/tag/v1.0.3
[1.0.2]: https://github.com/jg-abreu/professor-ingles/releases/tag/v1.0.2
[1.0.1]: https://github.com/jg-abreu/professor-ingles/releases/tag/v1.0.1
