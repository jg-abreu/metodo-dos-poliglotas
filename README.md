# Método dos Poliglotas

Um plugin para o Claude (app e Claude Code) que organiza o seu inglês **do jeito que os poliglotas aprendem**, para quem fala português do Brasil, do zero ao avançado.

**Instalar:** `jg-abreu/metodo-dos-poliglotas`, no app do Claude ou no Claude Code · **Stack:** plugin do Claude · skills em Markdown

Não é um curso com aulas fixas. É um sistema que mantém você **exposto a muito inglês que você entende e gosta**, transforma o que você pega nesse conteúdo em fala, e lembra de tudo:

- **recomenda o que assistir, ouvir e ler**: séries, canais e vídeos do YouTube, podcasts e livros graduados, pelo seu nível e pelo que você gosta, com link e o jeito de assistir (legenda em inglês, velocidade);
- **soma as suas horas de exposição**, a medida principal do progresso, como fazem as comunidades de imersão;
- separa a exposição em **dois modos**: uma **sessão focada** de uns 20 minutos, estudando um trecho a fundo, e **exposição solta** no resto do dia (trajeto, academia, louça);
- **guarda as frases que você pega** nas séries e nos vídeos e faz você usá-las depois;
- **corrige as frases que você tenta montar sozinho** (no roleplay mental do banho ou respondendo a um personagem): diz se está certo, por que não e como um nativo diria;
- faz **roleplay** por texto ou **por voz**, em situações que você já vive, vai viver em breve ou quer muito viver: entrevista de emprego, reunião, viagem, conversa livre;
- prepara **shadowing**, de preferência com trechos do que você está assistindo;
- **corrige do jeito que a pesquisa mostra que funciona**: só interrompe o que quebra o sentido, dá primeiro uma chance de você mesmo se corrigir e agrupa os erros por padrão;
- conhece os **erros típicos de brasileiros** (falsos cognatos, "I have 25 years", "explain me"...) e explica de onde cada um vem;
- tem **lição de casa e revisão com cartões opcionais** (estilo Anki): a revisão já acontece no roleplay, e os exercícios ficam para quem gosta;
- monta uma **rotina semanal** com a exposição todo dia no centro, no tempo que você tem.

Tudo fica salvo numa pasta no seu computador, e cada conversa continua de onde a anterior parou.

## Sumário

- [O que faz](#o-que-faz)
- [Como instalar](#como-instalar)
- [Como foi feito](#como-foi-feito)
- [O que quebrou e o que aprendi](#o-que-quebrou-e-o-que-aprendi)
- [Testes](#testes)

## O que faz

### Como usar

Basta conversar com o agente. Por exemplo:

- "O que eu assisto em inglês? Gosto de comédia e de tecnologia"
- "Vi dois episódios de The Office, uns 50 minutos"
- "Peguei essas frases numa série: ..."
- "Vamos fazer um roleplay de entrevista de emprego"
- "Como os poliglotas aprendem inglês?"

Na primeira conversa ele faz o nivelamento (uns 5 minutos) e pergunta do que você gosta. Depois, comece pelo `/ingles:assistir`.

### Atalhos

Digite `/ingles` para ver todos na lista de comandos.

| Parte do método | Atalho | O que faz |
|---|---|---|
| Começo | `/ingles:nivelamento` | Faz ou refaz o nivelamento e o perfil |
| **Exposição** | `/ingles:assistir` | Recomenda séries, vídeos, canais, podcasts e leituras; monta a sua lista de conteúdos e soma as horas |
| Captura | `/ingles:frases` | Explica e guarda as frases que você pegou no conteúdo, ou corrige uma frase que você tentou montar sozinho |
| Prática | `/ingles:roleplay` | Fala numa situação de verdade, por texto ou voz; `/ingles:roleplay completa` faz a sessão inteira em seis blocos |
| | `/ingles:shadowing` | Prepara uma sessão de shadowing para fazer por voz |
| | `/ingles:salvar` | Salva o roleplay ou o shadowing que você acabou de fazer |
| | `/ingles:briefing` | Gera um texto para praticar por voz no celular |
| Fixar (opcional) | `/ingles:licao` | Lição de casa opcional: faz no chat, um item por vez, e corrige na hora |
| | `/ingles:anki` | Revisão espaçada opcional, estilo Anki (`/ingles:anki exportar` gera o arquivo para o Anki) |
| Organizar | `/ingles:rotina` | Monta ou ajusta a sua rotina, com a exposição no centro |
| | `/ingles:agenda` | Lê a sua agenda e encaixa exposição, prática e lições |
| | `/ingles:progresso` | Mostra a evolução: horas de exposição primeiro, depois a fala |
| | `/ingles:ajustar` | Muda estilo, duração da prática, objetivo ou quanto corrigir; liga e desliga a lição de casa e os cartões |
| | `/ingles:ajuda` | Lista os atalhos |

O `/ingles:aula` das versões anteriores virou `/ingles:roleplay`; a aula inteira de antes agora é `/ingles:roleplay completa`.

Durante a prática: `/pt` explica em português · `/again` repete mais simples · `/harder` sobe a dificuldade · `/time` diz onde estamos · `/skip` pula o bloco · `end lesson` encerra.

### Prática por voz

Falar é o que mais treina a fluência. No app do Claude, numa conversa dentro da pasta do curso, tudo acontece na mesma conversa:

1. **Digite** `/ingles:roleplay` (ou `/ingles:shadowing`). Ele lê seu progresso e escreve o plano da prática.
2. **Ligue o modo de voz** e fale. Ele segue o plano que acabou de escrever. Para encerrar, diga *end lesson*.
3. **Saia da voz e digite** `/ingles:salvar`. Ele lê a prática na própria conversa, salva o registro e atualiza seu progresso (e gera a lição de casa, se você usa).

**No celular**, onde a conversa não tem acesso à pasta do curso: `/ingles:briefing` gera um texto com seu perfil e o plano da prática. Cole numa conversa nova, ligue a voz e, no fim, peça *"give me the lesson report"*. Depois, numa conversa dentro da pasta, digite `/ingles:salvar` e cole o relatório.

Se você está começando do zero (A0 a A2), ele recomenda as três primeiras práticas por texto: dá para reler e ir no seu ritmo.

### Lição de casa (opcional)

A lição vem desligada: a revisão já acontece no roleplay. Se você gosta de exercícios, ligue com `/ingles:ajustar` ou `/ingles:rotina`. Com ela ligada, no fim de cada prática ele monta a lição com os seus erros e o vocabulário daquela conversa, mas não mostra os exercícios: a ideia é você tentar lembrar sozinho um ou dois dias depois. Quando for fazer, digite `/ingles:licao`. Cada item abre num popup; escreva a resposta no campo de texto, peça uma dica ou pule. A correção vem logo depois de cada resposta, e no fim você vê o placar e o que mais vale treinar. Os itens errados voltam para a revisão espaçada.

![Um item da lição de casa no popup, com as opções de dica e de pular](docs/prints/08-licao.png)

Os itens longos (tradução de ida e volta, resposta livre e o exercício de falar) ficam no chat normal. Onde o popup não existir, a lição aparece inteira como um formulário, e você responde tudo numa mensagem só.

### Agenda

Ele coloca na sua agenda a exposição do dia, a prática e o shadowing (e a lição de casa e o Anki, se você usar). Funciona com o app de tarefas ou calendário que você tiver conectado ao Claude (TickTick, Todoist, Google Calendar, Microsoft To Do…).

1. **Lê a sua semana primeiro:** compromissos, dias cheios, tarefas atrasadas e o que o plugin `mentor` já marcou.
2. **Sugere** onde cada item cabe, com o motivo, sem lotar os dias cheios.
3. **Cria** depois do seu "sim".

Na primeira vez (`/ingles:agenda`) ele pergunta se pode fazer isso sozinho daqui pra frente. Com o "sim", a agenda passa a ser atualizada no fim de cada conversa, sempre lendo a semana antes, e ele só pergunta de novo se a semana não comportar tudo. Ele nunca apaga tarefas e nunca mexe nas que você criou sem perguntar. Para desligar, é só pedir.

**Uma permissão só:** na primeira vez que o plugin criar uma tarefa, o app do Claude pede permissão para usar o conector da sua agenda. Escolha **Always allow** para não ser perguntado de novo.

**Sem abrir o Claude:** no Projeto do curso, em **Scheduled**, crie uma tarefa semanal que rode `/ingles:agenda` (por exemplo, domingo à noite).

**TickTick:** ele ainda não está no diretório de conectores do Claude. Para usar, conecte um servidor MCP de TickTick; enquanto isso, o plugin entrega a lista pronta para você copiar.

### Balanço do mês (tarefa agendada)

No app do Claude para computador, ele oferece (no fim do nivelamento ou do `/ingles:rotina`) criar uma tarefa agendada: no dia 1 de cada mês, ela escreve no progresso o resumo do mês (horas de exposição, práticas, notas, erros superados, vocabulário novo, ritmo da rotina), conta a revisão atrasada e te avisa com um resumo. Se você abrir o `/ingles:progresso` e a tarefa ainda não existir, ele recomenda agendar em uma linha.

Num Projeto, a tarefa roda no seu computador, porque é ali que está a pasta do curso, e aparece em **Scheduled**, na barra lateral.

![O balanço do mês em Scheduled, rodando neste computador, no Projeto Curso de Inglês](docs/prints/09-tarefa.png) Ela só roda com o app aberto e o computador ligado (se o app estiver fechado na hora, roda quando ele abrir) e grava no progresso sem você olhando, então precisa de permissão para editar arquivos.

A revisão com cartões não vira tarefa agendada, para não abrir uma conversa por dia: se você usar, o lembrete fica na sua agenda, pelo `/ingles:agenda`.

## Como instalar

O Método dos Poliglotas é um plugin chamado `ingles`. Uma instalação traz o método e todos os atalhos.

### Recomendado: app do Claude + um Projeto

O jeito recomendado é instalar o plugin no app do Claude para computador e usar o plugin dentro de um **Projeto**:

- todas as conversas do curso ficam juntas, com as mesmas instruções, e a lista do Projeto vira o histórico do curso;
- a pasta do curso fica ligada ao Projeto, então toda conversa já começa lendo o seu progresso;
- tem **modo de voz** para o roleplay e o shadowing;
- a lição de casa abre **um item por vez num popup**, com correção na hora;
- o **balanço do mês** fica agendado e roda dentro do Projeto.

Antes de começar, deixe ligada nas configurações a criação e edição de arquivos (execução de código). Os nomes dos menus podem mudar entre versões do app.

**1. Adicione o marketplace.** Em **Plugins**, clique em **Add > Add marketplace**, cole `jg-abreu/metodo-dos-poliglotas` e clique em **Sync**.

![Adicionar o marketplace jg-abreu/metodo-dos-poliglotas](docs/prints/01-marketplace.png)

**2. Adicione o plugin Ingles.** Ele aparece na lista de plugins. Na página dele dá para ver os atalhos e a versão instalada.

![Página do plugin Ingles instalado](docs/prints/02-plugin.png)

**3. Crie um Projeto.** Em **Projects > New project**, dê um nome (por exemplo, "Curso de Inglês") e clique em **Create project**.

![Criar o Projeto Curso de Inglês](docs/prints/03-projeto.png)

**4. Ligue a pasta do curso ao Projeto.** Na página do Projeto, em **Context**, clique em **Add > Link local folder**.

![Ligar uma pasta local ao Projeto](docs/prints/04-ligar-pasta.png)

Escolha a pasta onde vão ficar seu progresso, suas práticas e suas lições (por exemplo, `Documentos\ingles`; pode ser uma pasta vazia).

![Escolher a pasta do curso](docs/prints/05-pasta.png)

Quando o app perguntar se o Claude pode alterar arquivos nessa pasta, escolha **Always allow**. Sem isso, ele lê o progresso mas não consegue salvar nada.

![Permitir que o Claude altere os arquivos da pasta](docs/prints/06-permissao.png)

**5. Cole as instruções do Projeto.** Clique em **Instructions > Edit** e cole:

```
Toda conversa neste projeto faz parte do meu curso de inglês.
Use o plugin "ingles" (skill professor-ingles) desde a primeira mensagem.
Leia e salve o progresso (progresso.md) na pasta do curso desta conversa,
seguindo as regras do plugin para escolher a pasta.
Use uma conversa nova para cada roleplay ou sessão de shadowing.
Fora da prática, responda em português do Brasil.
```

**6. Teste.** Numa conversa nova do Projeto, digite `/ingles`: a lista de atalhos aparece. Comece por `/ingles:nivelamento` e depois `/ingles:assistir`.

![Atalhos do plugin numa conversa do Projeto](docs/prints/07-atalhos.png)

Cada conversa ganha um nome com a data, como `Roleplay - (01/12/2026)`.

**Não coloque o progresso nos arquivos do Projeto** (em Context, como arquivo enviado). Ali o Claude só lê, não atualiza: ele leria o progresso, mas não conseguiria salvar nada. O progresso fica na pasta ligada.

Plugins instalados no app também aparecem no Claude Code da mesma conta.

### Sem Projeto

Também funciona numa conversa comum do app aberta na pasta do curso: o plugin procura o progresso na pasta da conversa. Você só perde as instruções fixas e as conversas agrupadas.

### No Claude Code

```
/plugin marketplace add jg-abreu/metodo-dos-poliglotas
/plugin install ingles@professor-ingles
```

A pasta do curso fica em `~/.professor-ingles/`, a não ser que você abra o Claude Code numa pasta que já tenha um `progresso.md`.

### Onde ficam seus arquivos

O plugin procura o progresso primeiro na pasta da conversa e depois em `~/.professor-ingles/`. Se a conversa só tiver acesso à pasta dela, ele pergunta antes de criar o curso ali. Ele nunca espalha arquivos do curso dentro de um projeto de código.

```
<pasta do curso>/
├── progresso.md      ← perfil, horas de exposição, lista de conteúdos, erros, frases, notas
├── aulas/            ← o registro de cada prática: Aula1.md, Aula2.md...
├── licoes/           ← lições de casa (feitas no chat)
├── briefing.md       ← o último texto gerado para a prática por voz no celular
└── anki/             ← frases exportadas para o Anki, se você usar (/ingles:anki exportar)
```

### Atualizar

O plugin se atualiza pelo marketplace. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md) e nas [releases](https://github.com/jg-abreu/metodo-dos-poliglotas/releases). Se o formato do seu progresso mudar, o professor atualiza o arquivo na próxima conversa sem apagar nada.

O repositório se chamava `jg-abreu/professor-ingles`. Se você adicionou o marketplace com esse nome, não precisa fazer nada: o GitHub redireciona o endereço antigo, e o plugin continua sendo `ingles@professor-ingles`.

## Como foi feito

### O método

A base está em [`metodos.md`](skills/professor-ingles/references/metodos.md): o que a pesquisa sobre aquisição de segunda língua mostra e o que os poliglotas fazem na prática. Em resumo:

- **Exposição é o motor.** Você aprende principalmente com muitas horas de inglês que você **entende**, sobre o que você gosta (Krashen). Por isso a exposição é o centro da rotina e a medida principal do progresso.
- **Entender quase tudo.** O conteúdo certo é aquele em que você entende a maior parte (a pesquisa fala em 95% a 98% das palavras para ler sem dicionário; Hu e Nation). Fácil e terminado vale mais que difícil e largado.
- **Frases, não palavras soltas.** O que você pega nas séries vira frase guardada com contexto e volta nos roleplays (Lewis).
- **Falar empurra.** É ao tentar dizer algo difícil que você percebe o que falta (Swain; Schmidt), e conversar com alguém que pede esclarecimento acelera (Long). Por isso o roleplay, desde cedo.
- **Você tenta se corrigir antes de receber a resposta.** Na meta-análise de Lyster e Saito (2010), isso rendeu mais do que só ouvir a forma certa.
- **Equilíbrio** (Nation): entender, falar com sentido, estudar a forma e ganhar fluência com o que já sabe.
- **Técnicas dos poliglotas:** shadowing (Arguelles), tradução de ida e volta (Lampariello), leitura com áudio e captura de frases (Kaufmann), histórias (Olly Richards), falar desde o primeiro dia (Benny Lewis), contar horas de input (comunidades de imersão) e rotina curta todo dia, "nunca zero" (Lýdia Machová).
- **Foco curto e exposição solta** (Barbara Oakley): uma sessão de uns 20 minutos com atenção total num trecho, e o resto do dia com inglês leve. A maioria fica só no segundo.
- **Feedback de erro** (Stanislas Dehaene): toda frase que você tenta montar recebe correção na hora, antes que o erro se fixe.
- **Fluência é hábito** (John Koeller, do Autodidata Fluente): várias vezes, todo dia. Roleplay mental de situações que você vive, vai viver ou quer viver; responder em voz alta ao que os personagens perguntam; conteúdo escolhido pelo nível, pelo gosto e pelo trabalho.
- **O que mais os poliglotas brasileiros repetem** (tirado das transcrições dos vídeos de Mairo Vergara, Lívia Lobo, Gabriel Poliglota, Kaio Dias e do canal *Bem fácil, na real*): falar desde cedo e sem vergonha, inclusive sozinho; anotar a frase inteira, não a palavra; ouvir gente falando todo dia (música ajuda, mas não basta); só o básico de gramática no começo; alternar o nível, o recurso e a intensidade; fazer tudo junto, todo dia.
- **Anki e lição de casa opcionais.** Tentar lembrar fixa, mas isso já acontece no roleplay. Cartões e exercícios ficam para quem gosta; quem não gosta põe esse tempo em mais exposição e mais fala.

### Estrutura

```
.claude-plugin/
├── plugin.json                      # o plugin "ingles"
└── marketplace.json                 # o marketplace, para instalar pelo GitHub
skills/
├── professor-ingles/                # o método (skill principal)
│   ├── SKILL.md                     # instruções principais
│   ├── references/
│   │   ├── nivelamento.md           # perguntas e diagnóstico de nível
│   │   ├── aula.md                  # o roleplay, a sessão completa e as atividades
│   │   ├── correcao.md              # política de correção por nível
│   │   ├── interferencia-ptbr.md    # erros típicos de brasileiros
│   │   ├── voz.md                   # prática por voz, shadowing, briefing e relatório
│   │   ├── revisao-espacada.md      # intervalos de revisão e exportação para o Anki
│   │   ├── metodos.md               # a base: pesquisa e técnicas dos poliglotas
│   │   ├── exposicao.md             # o que assistir, a lista de conteúdos, as frases e as horas
│   │   ├── licao-de-casa.md         # como montar a lição e fazer no chat
│   │   ├── tarefas-agendadas.md     # balanço do mês agendado
│   │   ├── rotina.md                # a rotina semanal, a exposição e as ferramentas
│   │   ├── agenda.md                # ler a agenda, sugerir e criar as tarefas
│   │   ├── objetivos.md             # entrevista, trabalho, provas, fluência, do zero
│   │   └── modelo-progresso.md      # formato do arquivo de progresso
│   └── templates/
│       ├── aula.md                  # registro de cada prática
│       └── briefing.md              # texto da prática por voz no celular
└── <atalho>/SKILL.md                # um atalho por pasta: assistir, roleplay, salvar... (/ingles:roleplay)
scripts/
└── empacotar.ps1                    # gera dist/ingles.zip, para testar o plugin no app antes de publicar
```

### Inspiração e referências

- [MyEnglishTeacher](https://github.com/Szeckir/MyEnglishTeacher), de Thomaz (Algoritmo & Café): a ideia da sessão em blocos, da triagem de correções e do vai-e-volta para a prática por voz.
- [Guia: como aprender idiomas do jeito que os poliglotas aprendem](https://guiaidiomas.luanderson.dev.br/), de Luanderson: o ciclo de estudo, a rotina e as técnicas de poliglotas.
- Krashen, S. (1982). *Principles and Practice in Second Language Acquisition.* Pergamon.
- Hu, M. e Nation, P. (2000). *Unknown vocabulary density and reading comprehension.* Reading in a Foreign Language.
- Nation, P. (2006). *How large a vocabulary is needed for reading and listening?* Canadian Modern Language Review.
- Nation, P. (2007). *The four strands.* Innovation in Language Learning and Teaching.
- Swain, M. (1985). *Communicative competence: Some roles of comprehensible input and comprehensible output in its development.*
- Schmidt, R. (1990). *The role of consciousness in second language learning.* Applied Linguistics.
- Long, M. (1996). *The role of the linguistic environment in second language acquisition.*
- Lewis, M. (1993). *The Lexical Approach.* Language Teaching Publications.
- Pimsleur, P. (1967). *A memory schedule.* The Modern Language Journal.
- Lyster, R. e Saito, K. (2010). *Oral feedback in classroom SLA: A meta-analysis.* Studies in Second Language Acquisition.
- Ammar, A. e Spada, N. (2006). *One size fits all? Recasts, prompts, and L2 learning.* Studies in Second Language Acquisition.
- Oakley, B. (2014). *A Mind for Your Mind* (no Brasil, *Aprendendo a aprender*): modo focado e modo difuso.
- Dehaene, S. (2020). *How We Learn* (no Brasil, *É assim que aprendemos*): os quatro pilares do aprendizado.
- [Beyond With John](https://www.youtube.com/@beyondwithjohn), de John Koeller (método Autodidata Fluente): a sessão focada de 20 minutos, o roleplay mental, responder ao conteúdo e o feedback de erro em cada frase.
- Canais de poliglotas e professores brasileiros, a partir das transcrições: [Mairo Vergara](https://www.youtube.com/watch?v=pvx7K3oGbaw), [Lívia Lobo](https://www.youtube.com/watch?v=2vIluDzP3ZY), [Gabriel Poliglota](https://www.youtube.com/watch?v=TMVCAA-E6iM), [Kaio Dias](https://www.youtube.com/watch?v=Z0HijwZYLhc) e [Bem fácil, na real](https://www.youtube.com/watch?v=3FYqGl9Jl0Y).
- Os poliglotas e as comunidades citados em `metodos.md`: Steve Kaufmann, Luca Lampariello, Alexander Arguelles, Lýdia Machová, Olly Richards, Benny Lewis, Gabriel Wyner, Refold e Dreaming Spanish.

## O que quebrou e o que aprendi

| Problema | Causa | Correção | Lição |
| --- | --- | --- | --- |
| O `/ingles:assistir` recomendava um conteúdo com o link de uma matéria ou página de terceiros sobre ele | Nada dizia de onde o link tinha de vir | O link é o do próprio conteúdo (o canal, o site oficial, a página do podcast ou da série); sem o endereço oficial, a recomendação vai só pelo nome | Sem link é melhor do que link errado |
| Os atalhos pulavam as regras gerais: a conversa ficava sem nome e sem linha no histórico do progresso | Cada atalho tinha as próprias instruções e não passava pelas regras da skill principal | Todo atalho começa a resposta com o nome da conversa e grava uma linha no histórico | Uma regra que vale para tudo precisa estar no caminho de cada atalho |
| Depois dessa correção, a linha com o nome da conversa se repetia no meio de conversas já começadas | A regra valia para todo uso do atalho, não só para o que abre a conversa | A linha só aparece quando o atalho abre a conversa | Ao corrigir uma regra, teste também o caso em que ela não devia valer |

## Testes

Não há testes automáticos: o plugin é feito de instruções em Markdown. Cada mudança é testada usando a skill num agente antes de enviar, como pede o [CONTRIBUTING.md](CONTRIBUTING.md). Para testar no app antes de publicar, o `scripts/empacotar.ps1` gera o `dist/ingles.zip`.

## Projetos relacionados

- **[Mentor de Carreira para Devs](https://github.com/jg-abreu/mentor-carreira-dev):** se você usa os dois e seu objetivo é entrevista em tecnologia, o roleplay de entrevista pode usar seu banco de histórias do mentor para simular entrevistas em inglês (ele pergunta antes).

## Contribuindo

- **Issues** (erros, explicações confusas, ideias) são sempre bem-vindas.
- **Pull requests** são aceitos para correções, novos objetivos em `references/objetivos.md` e itens para a lista de erros típicos. Mudanças no método e nos atalhos começam por uma issue.

Os detalhes estão em [CONTRIBUTING.md](CONTRIBUTING.md).

## Aviso

Este plugin ajuda a praticar e acompanha sua evolução, mas não substitui conversar com pessoas de verdade. Ele não ouve o seu áudio (recebe só a transcrição), então não avalia pronúncia com precisão. Notas e níveis são estimativas, não certificados. Ferramentas, preços e catálogos de séries e canais citados podem mudar, e ele não assiste os vídeos que recomenda: a sua opinião é que ajusta a lista de conteúdos.

## Licença

[MIT](LICENSE)

---
[João Abreu](https://joaoabreu.dev) · Back-end · Java · Spring Boot
