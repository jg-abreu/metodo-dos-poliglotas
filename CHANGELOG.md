# Changelog

Todas as mudanças relevantes do projeto ficam aqui. O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e as versões seguem o [versionamento semântico](https://semver.org/lang/pt-BR/) (as regras estão em [CONTRIBUTING.md](CONTRIBUTING.md)).

## [Não lançado]

## [2.1.2] - 2026-12-03

### Alterado
- O repositório passou a se chamar `jg-abreu/metodo-dos-poliglotas`, o nome do produto. Os links do README, do changelog e do `plugin.json` apontam para o endereço novo. O nome do marketplace (`professor-ingles`), o do plugin (`ingles`), o da skill e a pasta do curso (`~/.professor-ingles/`) continuam os mesmos, então quem já instalou não precisa fazer nada.

## [2.1.1] - 2026-12-03

### Alterado
- O "cardápio" agora se chama **lista de conteúdos** (seção "Conteúdos" no progresso). Um progresso com a seção antiga é renomeado sozinho.

### Corrigido
- `/ingles:assistir`: o link de cada recomendação agora é o do próprio conteúdo (o canal, o site oficial, a página do podcast ou da série), não o de uma matéria, repositório ou página de terceiros sobre ele. Sem o endereço oficial, a recomendação vai só pelo nome.
- A skill principal dá exemplos neutros de dois objetivos, sem sugerir um par como padrão.

## [2.1.0] - 2026-12-03

### Adicionado
- Até dois objetivos principais com o mesmo peso (por exemplo, entrevista em tecnologia e fluência no dia a dia). As práticas alternam entre os dois, o banco de temas cobre os dois e o `/ingles:assistir` recomenda conteúdo para os dois. O `/ingles:ajustar` soma um segundo objetivo.
- O objetivo "Fluência no dia a dia" agora cobre **trocar ideias**: papo livre com você opinando e discordando como um amigo, troca de opiniões em que você toma o lado oposto, contar e reagir. Também entram frases para opinar, concordar e discordar, reagir, ganhar tempo sem pedir desculpa e manter a conversa andando, e um jeito de medir se ela sustenta a conversa.

## [2.0.0] - 2026-12-03

### Alterado
- O plugin agora se chama **Método dos Poliglotas** no texto e nas descrições. Os atalhos continuam `/ingles:...`, e a skill continua `professor-ingles`, então nada muda na instalação.
- O foco deixou de ser a aula: a exposição (horas de inglês que a pessoa entende, sobre o que ela gosta) é o centro da rotina e a medida principal do progresso.
- `/ingles:aula` virou `/ingles:roleplay`: por padrão, uma prática curta de 10 a 20 minutos numa situação de verdade, usando as frases capturadas e os itens de revisão. `/ingles:roleplay completa` faz a sessão inteira em seis blocos, como a aula de antes.
- O Anki e a lição de casa ficaram opcionais: a revisão espaçada já acontece no roleplay. O plugin pergunta uma vez se a pessoa quer cartões e lição (o padrão das duas é não), e `/ingles:ajustar` liga e desliga. Com a lição desligada, a prática não gera lição, a agenda não a inclui e ninguém cobra; `/ingles:licao` ainda gera uma avulsa quando a pessoa pede.
- Rotina, balanço do mês, `/ingles:progresso` e nivelamento passam a falar de horas de exposição e do cardápio. O "nunca zero" agora é 5 minutos de inglês, de qualquer tipo.
- Progresso no formato 2: novas seções "Exposição" e "Cardápio" (com a coluna "Modo": focado ou difuso) e os campos "Estilo", "Duração da prática", "Revisão com cartões", "Lição de casa" e "Sessão focada". O progresso antigo é migrado na primeira conversa, perguntando antes sobre o Anki.

### Adicionado
- `/ingles:assistir`: recomenda séries, canais, vídeos, podcasts e leituras pelo nível e pelos interesses, com link (buscado na web, nunca inventado) e o jeito de assistir; monta o cardápio e soma as horas.
- `/ingles:frases`: explica e guarda as frases que a pessoa pegou no conteúdo, com a origem, e pede uma frase nova dela com cada uma.
- `references/metodos.md`: a base do método, com o que a pesquisa mostra (Krashen, Nation, Swain, Schmidt, Long, Lewis, Pimsleur, Lyster e Saito) e as técnicas dos poliglotas (Kaufmann, Lampariello, Arguelles, Machová, Olly Richards, Benny Lewis, Wyner, comunidades de imersão), incluindo onde eles discordam.
- `references/exposicao.md`: o cardápio, as regras para recomendar conteúdo, a captura de frases e a soma das horas.
- O shadowing prefere trechos do que a pessoa está assistindo.
- As ideias do canal Beyond With John, de John Koeller (método Autodidata Fluente), tiradas das transcrições dos vídeos: a exposição em dois modos, uma sessão focada de uns 20 minutos e exposição difusa no resto do dia (com base em Barbara Oakley); o conteúdo escolhido pelo nível, pelo gosto e pelo trabalho; responder em voz alta ao que os personagens perguntam; o roleplay em situações que a pessoa já vive, vai viver ou quer muito viver, para achar as lacunas; o roleplay sozinha na rotina; e o feedback de erro em cada frase (com base em Stanislas Dehaene).
- Na base do método (`metodos.md`), as ideias de outros canais brasileiros de referência, também tiradas das transcrições: Mairo Vergara (frases por dia com a frase inteira, ouvir gente falando todo dia, dicionário monolíngue a partir do intermediário, fluência leva anos), Lívia Lobo (falar desde o primeiro dia, o básico dos tempos verbais cedo, imagens em vez de tradução), Gabriel Poliglota (alternar intensidade, recurso e nível), Kaio Dias (praticar sozinho, ensinar o que aprendeu) e *Bem fácil, na real* (falar sozinho, conversar com IA por voz, fazer tudo junto). Novos pontos de discordância: gramática, tradução e prazo.
- `/ingles:frases` também corrige uma frase que a pessoa tentou montar sozinha: diz se está certa, por que não, como um nativo diria e dá alternativas. Guarda só as frases que servem para ela agora.
- Para quem está começando, `/ingles:assistir` pode escrever uma história curta em inglês básico sobre os interesses ou o trabalho da pessoa.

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

[Não lançado]: https://github.com/jg-abreu/metodo-dos-poliglotas/compare/v2.1.2...HEAD
[2.1.2]: https://github.com/jg-abreu/metodo-dos-poliglotas/releases/tag/v2.1.2
[2.1.1]: https://github.com/jg-abreu/metodo-dos-poliglotas/releases/tag/v2.1.1
[2.1.0]: https://github.com/jg-abreu/metodo-dos-poliglotas/releases/tag/v2.1.0
[2.0.0]: https://github.com/jg-abreu/metodo-dos-poliglotas/releases/tag/v2.0.0
[1.3.0]: https://github.com/jg-abreu/metodo-dos-poliglotas/releases/tag/v1.3.0
[1.2.0]: https://github.com/jg-abreu/metodo-dos-poliglotas/releases/tag/v1.2.0
[1.1.0]: https://github.com/jg-abreu/metodo-dos-poliglotas/releases/tag/v1.1.0
[1.0.4]: https://github.com/jg-abreu/metodo-dos-poliglotas/releases/tag/v1.0.4
[1.0.3]: https://github.com/jg-abreu/metodo-dos-poliglotas/releases/tag/v1.0.3
[1.0.2]: https://github.com/jg-abreu/metodo-dos-poliglotas/releases/tag/v1.0.2
[1.0.1]: https://github.com/jg-abreu/metodo-dos-poliglotas/releases/tag/v1.0.1
