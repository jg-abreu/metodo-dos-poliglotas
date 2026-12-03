# Professor de Inglês

Um plugin para o Claude (app e Claude Code) que funciona como um **professor particular de inglês** para quem fala português do Brasil, do zero ao avançado.

Não é um chat solto que corrige frases. É um curso que lembra de você:

- **faz um nivelamento** pela sua fala, não pelo que você acha que sabe, e monta o perfil com seu objetivo, seu trabalho e o que te trava;
- **dá aulas de conversação** por texto ou **por voz**, sobre a sua vida, em blocos: aquecimento, revisão, tema do dia, um alvo de língua, fluência e fechamento;
- **corrige do jeito que a pesquisa mostra que funciona**: só interrompe o que quebra o sentido, dá primeiro uma chance de você mesmo se corrigir, agrupa os erros por padrão e sempre ensina a regra com exemplos;
- conhece os **erros típicos de brasileiros** (falsos cognatos, "I have 25 years", "explain me"...) e explica de onde cada um vem;
- **lembra dos seus erros e do seu vocabulário** e traz de volta em intervalos espaçados (1, 3, 7, 16 e 35 dias), fazendo você lembrar antes de mostrar a resposta;
- monta uma **lição de casa** com os erros da própria aula, incluindo tradução de ida e volta, que você faz no chat, um item por vez num popup (`/ingles:licao`);
- faz a **revisão diária estilo Anki aqui na conversa**, cartão por cartão, e corrige a frase inteira que você escreve (ou exporta para o Anki, se preferir);
- monta uma **rotina semanal** de estudo fora das aulas (séries, podcasts, leitura, shadowing) com o tempo que você tem;
- acompanha sua **evolução em notas**, aula a aula;
- tem objetivos prontos: **entrevista de emprego em tecnologia**, **trabalho e reuniões**, **provas** (IELTS, TOEFL, Cambridge), **fluência no dia a dia** e **começar do zero**.

Tudo fica salvo numa pasta no seu computador, e cada conversa continua de onde a anterior parou.

## Instalação

O professor é um plugin chamado `ingles`. Uma instalação traz o professor e todos os atalhos.

### Recomendado: app do Claude + um Projeto

O jeito recomendado é instalar o plugin no app do Claude para computador e usar o professor dentro de um **Projeto**:

- todas as aulas ficam juntas, com as mesmas instruções, e a lista do Projeto vira o histórico do curso;
- a pasta do curso fica ligada ao Projeto, então toda conversa já começa lendo o seu progresso;
- tem **modo de voz** para as aulas e o shadowing;
- a lição de casa abre **um item por vez num popup**, com correção na hora;
- o **balanço do mês** fica agendado e roda dentro do Projeto.

Antes de começar, deixe ligada nas configurações a criação e edição de arquivos (execução de código). Os nomes dos menus podem mudar entre versões do app.

**1. Adicione o marketplace.** Em **Plugins**, clique em **Add > Add marketplace**, cole `jg-abreu/professor-ingles` e clique em **Sync**.

![Adicionar o marketplace jg-abreu/professor-ingles](docs/prints/01-marketplace.png)

**2. Adicione o plugin Ingles.** Ele aparece na lista de plugins. Na página dele dá para ver os atalhos e a versão instalada.

![Página do plugin Ingles instalado](docs/prints/02-plugin.png)

**3. Crie um Projeto.** Em **Projects > New project**, dê um nome (por exemplo, "Curso de Inglês") e clique em **Create project**.

![Criar o Projeto Curso de Inglês](docs/prints/03-projeto.png)

**4. Ligue a pasta do curso ao Projeto.** Na página do Projeto, em **Context**, clique em **Add > Link local folder**.

![Ligar uma pasta local ao Projeto](docs/prints/04-ligar-pasta.png)

Escolha a pasta onde vão ficar seu progresso, suas aulas e suas lições (por exemplo, `Documentos\ingles`; pode ser uma pasta vazia).

![Escolher a pasta do curso](docs/prints/05-pasta.png)

Quando o app perguntar se o Claude pode alterar arquivos nessa pasta, escolha **Always allow**. Sem isso, o professor lê o progresso mas não consegue salvar a aula.

![Permitir que o Claude altere os arquivos da pasta](docs/prints/06-permissao.png)

**5. Cole as instruções do Projeto.** Clique em **Instructions > Edit** e cole:

```
Toda conversa neste projeto é uma aula do meu curso de inglês.
Use o plugin "ingles" (skill professor-ingles) desde a primeira mensagem.
Leia e salve o progresso (progresso.md) na pasta do curso desta conversa,
seguindo as regras do professor para escolher a pasta.
Use uma conversa nova para cada aula ou sessão de shadowing.
Fora da aula, responda em português do Brasil.
```

**6. Teste.** Numa conversa nova do Projeto, digite `/ingles`: a lista de atalhos aparece. Comece por `/ingles:nivelamento`.

![Atalhos do professor numa conversa do Projeto](docs/prints/07-atalhos.png)

Cada conversa ganha um nome com a data, como `Aula - (01/12/2026)`.

**Não coloque o progresso nos arquivos do Projeto** (em Context, como arquivo enviado). Ali o Claude só lê, não atualiza: o professor leria o progresso, mas não conseguiria salvar a aula. O progresso fica na pasta ligada.

Plugins instalados no app também aparecem no Claude Code da mesma conta.

### Sem Projeto

Também funciona numa conversa comum do app aberta na pasta do curso: o professor procura o progresso na pasta da conversa. Você só perde as instruções fixas e as aulas agrupadas.

### No Claude Code

```
/plugin marketplace add jg-abreu/professor-ingles
/plugin install ingles@professor-ingles
```

A pasta do curso fica em `~/.professor-ingles/`, a não ser que você abra o Claude Code numa pasta que já tenha um `progresso.md`.

### Onde ficam seus arquivos

O professor procura o progresso primeiro na pasta da conversa e depois em `~/.professor-ingles/`. Se a conversa só tiver acesso à pasta dela, ele pergunta antes de criar o curso ali. Ele nunca espalha arquivos do curso dentro de um projeto de código.

```
<pasta do curso>/
├── progresso.md      ← perfil, erros recorrentes, vocabulário, notas, próxima aula
├── aulas/            ← o registro de cada aula: Aula1.md, Aula2.md...
├── licoes/           ← lições de casa (feitas no chat)
├── briefing.md       ← o último texto gerado para aula por voz no celular
└── anki/             ← frases exportadas para o Anki (/ingles:anki exportar)
```

### Atualizar

O plugin se atualiza pelo marketplace. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md) e nas [releases](https://github.com/jg-abreu/professor-ingles/releases). Se o formato do seu progresso mudar, o professor atualiza o arquivo na próxima conversa sem apagar nada.

## Como usar

Basta conversar com o agente. Por exemplo:

- "Quero aprender inglês, me dá uma aula"
- "Vamos conversar em inglês, corrige meus erros"
- "Tenho entrevista em inglês daqui a três semanas"
- "Como eu estudo inglês sozinho no dia a dia?"

Na primeira conversa ele faz o nivelamento (uns 5 minutos). Depois, é só pedir a aula.

### Atalhos

Digite `/ingles` para ver todos na lista de comandos.

| Atalho | O que faz |
|---|---|
| `/ingles:nivelamento` | Faz ou refaz o nivelamento e o perfil |
| `/ingles:aula` | Prepara e dá a aula, por texto ou por voz |
| `/ingles:shadowing` | Prepara uma sessão de shadowing para fazer por voz |
| `/ingles:salvar` | Salva a aula que você acabou de ter |
| `/ingles:briefing` | Gera um texto para ter a aula por voz no celular |
| `/ingles:licao` | Faz a lição de casa no chat, um item por vez, e corrige na hora |
| `/ingles:anki` | Revisão espaçada estilo Anki aqui na conversa (`/ingles:anki exportar` gera o arquivo para o Anki) |
| `/ingles:rotina` | Monta ou ajusta sua rotina de estudo |
| `/ingles:agenda` | Lê sua agenda, sugere onde encaixar aulas, lições e rotina, e cria as tarefas |
| `/ingles:progresso` | Mostra sua evolução |
| `/ingles:ajustar` | Muda estilo, duração da aula, objetivo ou quanto corrigir |
| `/ingles:ajuda` | Lista os atalhos |

Durante a aula: `/pt` explica em português · `/again` repete mais simples · `/harder` sobe a dificuldade · `/time` diz onde estamos · `/skip` pula o bloco · `end lesson` encerra.

## Aula por voz

Falar é o que mais treina a fluência. No app do Claude, numa conversa dentro da pasta do curso, tudo acontece na mesma conversa:

1. **Digite** `/ingles:aula` (ou `/ingles:shadowing`). O professor lê seu progresso e escreve o plano da aula.
2. **Ligue o modo de voz** e fale. Ele segue o plano que acabou de escrever. Para encerrar, diga *end lesson*.
3. **Saia da voz e digite** `/ingles:salvar`. Ele lê a aula na própria conversa, salva o registro, gera a lição de casa e atualiza seu progresso.

**No celular**, onde a conversa não tem acesso à pasta do curso: `/ingles:briefing` gera um texto com seu perfil e o plano da aula. Cole numa conversa nova, ligue a voz e, no fim, peça *"give me the lesson report"*. Depois, numa conversa dentro da pasta, digite `/ingles:salvar` e cole o relatório.

Se você está começando do zero (A0 a A2), o professor recomenda as três primeiras aulas por texto: dá para reler e ir no seu ritmo.

## Lição de casa

No fim de cada aula, o professor monta a lição com os seus erros e o vocabulário daquela aula, mas não mostra os exercícios: a ideia é você tentar lembrar sozinho um ou dois dias depois. Quando for fazer, digite `/ingles:licao`. Cada item abre num popup; escreva a resposta no campo de texto, peça uma dica ou pule. A correção vem logo depois de cada resposta, e no fim você vê o placar e o que mais vale treinar. Os itens errados voltam para a revisão espaçada.

![Um item da lição de casa no popup, com as opções de dica e de pular](docs/prints/08-licao.png)

Os itens longos (tradução de ida e volta, resposta livre e o exercício de falar) ficam no chat normal. Onde o popup não existir, a lição aparece inteira como um formulário, e você responde tudo numa mensagem só.

## Agenda

O professor coloca na sua agenda as aulas, a lição de casa e a rotina (Anki, série, shadowing). Funciona com o app de tarefas ou calendário que você tiver conectado ao Claude (TickTick, Todoist, Google Calendar, Microsoft To Do…).

1. **Lê a sua semana primeiro:** compromissos, dias cheios, tarefas atrasadas e o que o plugin `mentor` já marcou.
2. **Sugere** onde cada item cabe, com o motivo, sem lotar os dias cheios.
3. **Cria** depois do seu "sim".

Na primeira vez (`/ingles:agenda`) ele pergunta se pode fazer isso sozinho daqui pra frente. Com o "sim", a agenda passa a ser atualizada no fim de cada conversa, sempre lendo a semana antes, e ele só pergunta de novo se a semana não comportar tudo. Ele nunca apaga tarefas e nunca mexe nas que você criou sem perguntar. Para desligar, é só pedir.

**Uma permissão só:** na primeira vez que o plugin criar uma tarefa, o app do Claude pede permissão para usar o conector da sua agenda. Escolha **Always allow** para não ser perguntado de novo.

**Sem abrir o Claude:** no Projeto do curso, em **Scheduled**, crie uma tarefa semanal que rode `/ingles:agenda` (por exemplo, domingo à noite).

**TickTick:** ele ainda não está no diretório de conectores do Claude. Para usar, conecte um servidor MCP de TickTick; enquanto isso, o plugin entrega a lista pronta para você copiar.

## Balanço do mês (tarefa agendada)

No app do Claude para computador, o professor oferece (no fim do nivelamento ou do `/ingles:rotina`) criar uma tarefa agendada: no dia 1 de cada mês, ela escreve no progresso o resumo do mês (aulas, notas, erros superados, vocabulário novo, ritmo da rotina), conta a revisão atrasada e te avisa com um resumo. Se você abrir o `/ingles:progresso` e a tarefa ainda não existir, ele recomenda agendar em uma linha.

Num Projeto, a tarefa roda no seu computador, porque é ali que está a pasta do curso, e aparece em **Scheduled**, na barra lateral.

![O balanço do mês em Scheduled, rodando neste computador, no Projeto Curso de Inglês](docs/prints/09-tarefa.png) Ela só roda com o app aberto e o computador ligado (se o app estiver fechado na hora, roda quando ele abrir) e grava no progresso sem você olhando, então precisa de permissão para editar arquivos.

A revisão espaçada não vira tarefa agendada, para não abrir uma conversa por dia: o lembrete diário fica na sua agenda, pelo `/ingles:agenda`.

## O método

O professor junta o que a pesquisa sobre aquisição de segunda língua mostra e o que os poliglotas fazem na prática:

- **A conversa é a aula.** Você melhora tentando dizer coisas cada vez mais difíceis, não tendo artigos consertados. É ao tentar falar que você percebe o que falta (Merrill Swain).
- **Quatro partes equilibradas** (Paul Nation): entender, falar com sentido, estudar a forma e ganhar fluência com o que já sabe.
- **Você tenta se corrigir antes de receber a resposta.** Na meta-análise de Lyster e Saito (2010), isso rendeu mais do que só ouvir a forma certa, principalmente para iniciantes.
- **Recuperação ativa e revisão espaçada:** tentar lembrar fixa mais do que reler, e revisar na hora certa evita esquecer.
- **Fluência com o que já sabe:** atividades como o 4/3/2 (contar a mesma história três vezes, com menos tempo a cada vez).
- **Técnicas de poliglotas:** muito input do seu interesse, frases em vez de palavras soltas, tradução de ida e volta, shadowing e rotina diária curta ("nunca zero").

## Estrutura

```
.claude-plugin/
├── plugin.json                      # o plugin "ingles"
└── marketplace.json                 # o marketplace, para instalar pelo GitHub
skills/
├── professor-ingles/                # o professor
│   ├── SKILL.md                     # instruções principais
│   ├── references/
│   │   ├── nivelamento.md           # perguntas e diagnóstico de nível
│   │   ├── aula.md                  # os blocos da aula e as atividades
│   │   ├── correcao.md              # política de correção por nível
│   │   ├── interferencia-ptbr.md    # erros típicos de brasileiros
│   │   ├── voz.md                   # aula por voz, briefing e relatório
│   │   ├── revisao-espacada.md      # intervalos de revisão e exportação para o Anki
│   │   ├── licao-de-casa.md         # como montar a lição e fazer no chat
│   │   ├── tarefas-agendadas.md     # balanço do mês agendado
│   │   ├── rotina.md                # estudo fora da aula e ferramentas
│   │   ├── agenda.md                # ler a agenda, sugerir e criar as tarefas
│   │   ├── objetivos.md             # entrevista, trabalho, provas, fluência, do zero
│   │   └── modelo-progresso.md      # formato do arquivo de progresso
│   └── templates/
│       ├── aula.md                  # registro de cada aula
│       └── briefing.md              # texto da aula por voz
└── <atalho>/SKILL.md                # um atalho por pasta: aula, salvar, anki... (/ingles:aula)
scripts/
└── empacotar.ps1                    # gera dist/ingles.zip, para testar o plugin no app antes de publicar
```

## Projetos relacionados

- **[Mentor de Carreira para Devs](https://github.com/jg-abreu/mentor-carreira-dev):** se você usa os dois e seu objetivo é entrevista em tecnologia, o professor pode usar seu banco de histórias do mentor para simular entrevistas em inglês (ele pergunta antes).

## Inspiração e referências

- [MyEnglishTeacher](https://github.com/Szeckir/MyEnglishTeacher), de Thomaz (Algoritmo & Café): a ideia da aula em blocos, da triagem de correções e do vai-e-volta para a aula por voz.
- [Guia: como aprender idiomas do jeito que os poliglotas aprendem](https://guiaidiomas.luanderson.dev.br/), de Luanderson: o ciclo de estudo, a rotina e as técnicas de poliglotas.
- Lyster, R. e Saito, K. (2010). *Oral feedback in classroom SLA: A meta-analysis.* Studies in Second Language Acquisition.
- Ammar, A. e Spada, N. (2006). *One size fits all? Recasts, prompts, and L2 learning.* Studies in Second Language Acquisition.
- Nation, P. (2007). *The four strands.* Innovation in Language Learning and Teaching.
- Swain, M. (1985). *Communicative competence: Some roles of comprehensible input and comprehensible output in its development.*

## Contribuindo

- **Issues** (erros, explicações confusas, ideias) são sempre bem-vindas.
- **Pull requests** são aceitos para correções, novos objetivos em `references/objetivos.md` e itens para a lista de erros típicos. Mudanças no jeito do professor e nos atalhos começam por uma issue.

Os detalhes estão em [CONTRIBUTING.md](CONTRIBUTING.md).

## Aviso

Este professor ajuda a praticar e acompanha sua evolução, mas não substitui conversar com pessoas de verdade. Ele não ouve o seu áudio (recebe só a transcrição), então não avalia pronúncia com precisão. Notas e níveis são estimativas, não certificados. Ferramentas e preços citados podem mudar.

## Licença

[MIT](LICENSE)
