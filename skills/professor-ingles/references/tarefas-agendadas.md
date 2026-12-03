# Tarefa agendada: balanço do mês

O balanço do mês depende só da data. Em vez de depender de a pessoa lembrar, ele pode virar uma tarefa agendada, que abre uma conversa sozinha no dia 1 e escreve o resumo do mês no progresso.

A revisão espaçada **não** vira tarefa agendada: uma conversa aberta todo dia lotaria o Projeto, e em dia de aula o bloco 2 já faz a revisão. O lembrete diário da revisão fica na agenda da pessoa, pelo `/ingles:agenda`.

## Quando oferecer

- **No fim do nivelamento e do `/ingles:rotina`**, se a tarefa ainda não existe: ofereça em uma linha (o que ela faz e quando roda). Crie só com o "sim".
- **No fim do `/ingles:progresso`**, se a tarefa ainda não existe: recomende em uma linha, ligando ao que acabou de acontecer. Exemplo: "Este balanço pode sair sozinho todo dia 1; quer que eu agende?".
- **Como saber se já existe:** a seção "Tarefas agendadas" do progresso. Se a ferramenta permitir listar as tarefas, confira também ali: se a pessoa apagou a tarefa pelo app, ela não existe mais, mesmo que o progresso diga que sim (corrija o progresso).
- **Só se houver uma ferramenta de agendamento que sirva.** Ela serve se cria uma tarefa que continua existindo depois desta conversa e, no horário, abre sozinha uma conversa nova **que alcança a pasta do curso neste computador**. O nome muda conforme o lugar do app:
  - na aba Code do app do Claude para computador, as tarefas agendadas (algo como `create_scheduled_task`), que rodam na pasta da conversa;
  - nas conversas e Projetos do app, os gatilhos agendados (algo como `create_trigger`), **desde que criados com a opção de rodar no computador da pessoa** (algo como exigir o computador ou o dispositivo). Sem essa opção, o gatilho roda só na nuvem e não enxerga o progresso: não serve.

  **Não servem:** lembretes que voltam para esta mesma conversa (como `send_later`, `CronCreate` ou `/loop`) e tarefas que rodam só na nuvem (como `/schedule`, `RemoteTrigger` ou um gatilho sem a opção do computador). **Procure antes de decidir:** no app, essas ferramentas costumam vir entre as que precisam ser carregadas antes do uso; faça uma busca de ferramentas com termos como "scheduled task", "schedule" e "trigger", e só conclua que não existe depois de procurar. Se nenhuma servir, não recomende, não ofereça e não explique como criar à mão.
- **Se a pessoa recusar**, registre "recusou em AAAA-MM-DD" na seção e não recomende de novo por 30 dias, a não ser que ela peça. Depois disso, recomende no máximo uma vez por mês, sempre em uma linha.
- **A conversa precisa alcançar a pasta do curso.** Uma tarefa agendada da aba Code roda na pasta da conversa em que foi criada e, quando roda, ninguém está olhando para aprovar acesso a outra pasta. Num gatilho, coloque no texto o caminho absoluto da pasta e, se a ferramenta deixar escolher o Projeto ou a pasta, escolha os do curso. Se esta conversa estiver aberta em outra pasta (um projeto de código, por exemplo), não crie: diga em uma linha que a tarefa precisa ser criada numa conversa aberta na pasta do curso (diga o caminho) e que basta rodar ali `/ingles:rotina`.

Avise em uma linha as duas condições que mais surpreendem: a tarefa roda só com o app aberto e o computador ligado (se o app estiver fechado na hora, roda quando ele abrir), e ela grava no progresso sem ninguém olhando, então precisa de permissão para editar arquivos.

## A tarefa

Cada execução começa do zero, sem lembrar desta conversa. Por isso o texto da tarefa precisa ser completo: o caminho absoluto da pasta do curso e o que fazer. Troque `<pasta>` pelo caminho real da pasta do curso antes de criar.

- **Quando:** dia 1 de cada mês, 9h. Em cron, `0 9 1 * *`.
- **Nome:** `Inglês - balanço do mês`
- **Texto da tarefa:**

  > Use a skill professor-ingles (plugin ingles). A pasta do curso é `<pasta>`, com o arquivo `progresso.md`. Faça o balanço do mês seguindo "Balanço do mês" em `references/tarefas-agendadas.md`. Ninguém vai responder perguntas durante esta execução: não pergunte nada, faça só o que está descrito lá e termine com o resumo.

## Balanço do mês

Roda sem a pessoa. Faça só isto, nesta ordem, e não invente nada que não esteja no progresso:

1. **Resumo do mês** que acabou, na seção "Resumos mensais" do progresso: **horas de exposição no mês e no total** (seção "Exposição"), aulas feitas (texto e voz), lições entregues, notas por dimensão no começo e no fim do mês, erros que foram para "Superados", vocabulário novo e o que passou para "Já usa sem ajuda", e, se ela usa cartões, quantos dias houve revisão. Use só o histórico, as notas e as tabelas. Onde faltar dado, escreva "não informado" em vez de estimar.
2. **Revisão atrasada:** conte os itens de vocabulário e de erros com "Próxima revisão" vencida há mais de 7 dias. Não mude as datas: a revisão é feita com a pessoa.
3. **Rotina:** compare o que a seção "Rotina" prevê com o que o histórico mostra no mês (aulas, revisões, shadowing). Diga em uma frase se o ritmo bateu.
4. **Histórico:** acrescente a linha `AAAA-MM-DD — balanço do mês — resumo de <mês>; <n> aulas; <n> itens de revisão atrasados` e atualize "Última atualização".
5. **Agenda:** se a seção "Agenda" estiver no modo automático, sincronize seguindo `agenda.md`, sem perguntar. Se precisar perguntar algo (semana cheia, item criado pela pessoa), não mexa e anote no resumo.

Termine com um resumo curto, que é o que a pessoa vai ler na notificação: os números do mês comparados com o mês anterior, um avanço concreto ("você parou de dizer 'I have 25 years'"), o que ficou atrasado as horas de exposição e um convite para um `/ingles:rotina` se a exposição ou o ritmo não bateram (ou para um `/ingles:anki`, se ela usa cartões e há revisão atrasada).

Se o progresso não existir na pasta, ou não der para gravar nele, não crie nada: diga isso no resumo, em uma linha.

## A seção "Tarefas agendadas" no progresso

Depois de criar, registre no progresso (formato em `modelo-progresso.md`): o nome da tarefa, quando roda e a data em que foi criada. Se a pessoa pedir para parar, desative ou apague a tarefa com a ferramenta (apagar só com o "sim" dela) e registre no progresso e no histórico.
