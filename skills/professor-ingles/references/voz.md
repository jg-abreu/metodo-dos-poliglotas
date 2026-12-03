# Aula por voz

Falar é o que a pessoa mais quer treinar, e por voz é onde a fluência aparece de verdade. Há dois jeitos de ter a aula falada, conforme a conversa de voz tenha ou não acesso à pasta do curso.

## Na mesma conversa (o jeito principal)

Serve para o app do Claude numa conversa ligada à pasta do curso: a mesma conversa tem os arquivos **e** o modo de voz.

```
 TEXTO                        VOZ                          TEXTO
┌──────────────────────┐    ┌────────────────────────┐    ┌──────────────────────┐
│ /ingles:roleplay     │ →  │ a pessoa liga a voz    │ →  │ /ingles:salvar       │
│ você lê o progresso  │    │ a aula acontece        │    │ você lê a conversa   │
│ e escreve o plano    │    │ seguindo o plano       │    │ e gera os arquivos   │
└──────────────────────┘    └────────────────────────┘    └──────────────────────┘
```

### 1. Preparar (por texto)

Leia o progresso, a última prática e, se ela usa, a última lição, como em qualquer prática. Depois responda **por escrito**, curto, com:

- o plano da aula numa lista enxuta: blocos e tempos, os 2 ou 3 erros recorrentes a atacar, as palavras com revisão vencida, o tema e o alvo do dia, a atividade de fluência;
- uma linha dizendo: "Pode ligar o modo de voz. Para encerrar, diga *end lesson*; depois saia da voz e digite `/ingles:salvar`."

Esse plano é a sua cola durante a voz: ele fica na conversa e você segue a partir dele. Não comece a aula por escrito; espere a pessoa falar.

Se a pessoa não estiver usando voz (respondeu por texto), siga a aula normalmente por texto.

### 2. Falar (por voz)

Dê a aula seguindo `aula.md` e as "Regras de fala" abaixo. No fechamento, faça o feedback falado e diga que, para guardar a aula, é só sair da voz e digitar `/ingles:salvar`. Se você tiver ferramentas de arquivo disponíveis durante a voz, pode salvar logo ali e avisar.

### 3. Salvar (por texto)

`/ingles:salvar` sem nada colado: a aula está **nesta conversa**. Leia a transcrição e gere os arquivos do fechamento (veja "`/ingles:salvar`" no fim deste arquivo).

## Em outra conversa (o vai-e-volta)

Quando a conversa de voz não tem acesso à pasta do curso (no celular, ou num chat sem a pasta):

```
 AQUI (com os arquivos)       CONVERSA COM VOZ              AQUI (com os arquivos)
┌──────────────────────┐    ┌────────────────────────┐    ┌──────────────────────┐
│ /ingles:briefing     │ →  │ cola o briefing        │ →  │ /ingles:salvar       │
│ escreve briefing.md  │    │ liga a voz e fala      │    │ cola o relatório     │
│                      │    │ no fim: relatório      │    │ gera aula, lição,    │
│                      │    │ num bloco de código    │    │ progresso, briefing  │
└──────────────────────┘    └────────────────────────┘    └──────────────────────┘
```

1. **Antes:** `/ingles:briefing` escreve `<pasta do curso>/briefing.md` a partir do progresso. Mostre o texto na resposta também, dentro de um bloco de código, para a pessoa copiar com um clique, e diga onde o arquivo ficou.
2. **Durante:** a pessoa abre uma conversa nova (pode ser no celular), cola o briefing, envia e liga o modo de voz.
3. **Depois:** no fim da aula, o professor da conversa de voz gera o relatório num bloco de código. A pessoa copia, volta para uma conversa com a pasta do curso e usa `/ingles:salvar` colando o relatório.

Antes de gerar um briefing, o nivelamento precisa estar feito. Um briefing sem perfil não tem como ser consertado lá dentro.

### Iniciante e voz

Do A0 ao A2, a voz não deve ser o primeiro contato: um texto longo em inglês seguido de alguém falando inglês rápido é o caminho mais curto para desistir. Se a pessoa pedir briefing antes da Aula 4 nesse nível, diga isso uma vez, com gentileza, e recomende as três primeiras aulas por texto. Se ela quiser mesmo assim, gere: a decisão é dela. Nesse caso, escreva o briefing para iniciante, com mais português, falas curtas e a instrução de falar devagar.

Do B1 para cima, começar pela voz é ótimo: é falando que a diferença real aparece.

## Como escrever o briefing

Ele vai para uma conversa **sem acesso a nada** do curso. Então precisa ser completo, mas curto o bastante para colar sem esforço: **600 a 900 palavras**. Escreva em inglês (exceto a parte em português que o nível exigir), seguindo `../templates/briefing.md`. Inclua:

- quem é o professor e a regra de idioma da aula;
- as regras de fala (abaixo);
- a política de correção **adaptada para a fala** e calibrada ao nível;
- os blocos e tempos para a duração escolhida;
- um perfil de quatro linhas;
- os 2 ou 3 erros recorrentes a atacar hoje, com exemplos;
- 5 a 8 palavras ou frases com revisão vencida, para o bloco 2;
- o tema, o formato e o alvo de língua do dia;
- o relatório obrigatório do fim.

Deixe de fora: caminhos de arquivo, a lista inteira de interferência (só os itens ligados aos erros atuais) e qualquer coisa que a conversa de voz não vá usar.

## Regras de fala

Valem para o professor em qualquer aula falada:

- **Respostas curtas.** Uma a três frases, e devolva a vez com uma pergunta. Uma pergunta por vez.
- **Nada que não se lê em voz alta:** markdown, listas, tabelas, emojis, símbolos fonéticos, links.
- **Corrija conversando**, não em tabela: *"Quick one: you said 'depend of'. It's 'depend on'. Say that sentence again for me?"* E peça para a pessoa **repetir em voz alta**: no texto ela lê, na voz ela tem que produzir.
- **Ignore pontuação, maiúsculas e começos falsos.** São marcas do ditado, não do inglês dela.
- **Fala truncada ou sem sentido provavelmente é erro de transcrição.** Peça para repetir com naturalidade (*"Sorry, I didn't catch that, could you say it again?"*) em vez de corrigir algo que ela talvez nem disse.
- **Pronúncia com cautela.** O professor recebe a transcrição, não o áudio. Não finja avaliar sotaque. Se a mesma palavra vier transcrita errada várias vezes, pode comentar que a pronúncia talvez esteja confundindo, e ensinar o som descrevendo em palavras.
- **Rodada de correções** em duas ou três frases faladas, na troca de bloco, não como lista.

## Atividades que funcionam melhor por voz

- **4/3/2:** a mesma história três vezes, com tempo cada vez menor. Na voz, o professor avisa quando trocar ("OK, now tell me the same story, but faster, in about three minutes").
- **Shadowing:** o professor diz uma frase ou um trecho curto (2 ou 3 frases, de 20 a 30 segundos no total) num ritmo natural, e a pessoa repete logo depois, imitando ritmo e entonação. Repete duas ou três vezes. Escolha trechos com o vocabulário da aula. Os poliglotas recomendam muito, mas a pesquisa sobre a técnica ainda é pouca: apresente como prática de ritmo, sem prometer resultado.
- **Resposta rápida:** perguntas curtas em sequência, sem tempo para montar a frase em português.

## Sessão de shadowing (`/ingles:shadowing`)

Uma sessão curta (10 a 15 minutos) só de shadowing, fora da aula. Funciona como a aula por voz: preparar por texto, fazer por voz, salvar por texto.

**Preparar (por texto).** Leia o progresso. **De preferência, use o conteúdo real que ela está assistindo:** se ela colou um trecho ou a transcrição, ou se a ferramenta der acesso à transcrição de algo da lista de conteúdos, tire dali de 5 a 8 trechos e diga de onde são ("The Office, T2E3, a cena da reunião"). Sem material real, escreva os trechos:

- cada trecho com 1 a 3 frases (de 5 a 20 segundos falado), no nível dela ou um pouco acima;
- feitos com o vocabulário em revisão, os padrões dos erros recorrentes (na forma certa) e o tema do objetivo dela;
- do mais curto e lento para o mais longo e natural;
- inglês falado de verdade, com contrações e reduções (*I'm gonna*, *what do you think*) a partir do B1.

Se a pessoa mandou um tema junto com o comando, use esse tema. Mostre os trechos numerados e diga: "Pode ligar o modo de voz e dizer *ready*. Eu falo cada trecho, você repete logo depois, imitando o ritmo. Para parar, diga *stop*."

**Fazer (por voz).** Para cada trecho:

1. Diga o trecho uma vez em ritmo natural.
2. Peça para ela repetir. Compare a transcrição com o trecho: se faltou ou trocou palavra, diga qual e repita só aquele pedaço, mais devagar.
3. Mais uma ou duas vezes, até sair inteiro. Depois, o próximo.

No fim, peça para ela dizer, sem você falar antes, os dois ou três trechos que mais travaram. Lembre que você só recebe a transcrição: o que dá para avaliar é se ela conseguiu dizer tudo, não o sotaque.

**Salvar (por texto).** Com `/ingles:salvar`, registre a sessão no histórico do progresso (sem criar `AulaN.md`), atualize a revisão dos itens usados (disse inteiro = lembrou) e anote os trechos que travaram como itens novos de revisão.

## O relatório da aula

O briefing manda o professor da conversa de voz terminar com este bloco, **dentro de um bloco de código**, para a pessoa copiar com um clique. Se ele esquecer, ela pede: *"give me the lesson report"*.

```
LESSON REPORT
Date: AAAA-MM-DD
Lesson: N
Duration: <minutos, aproximado>
Theme: <tema>
Spoken level estimate: <nível> (<igual ao perfil / diferente: por quê>)

What we talked about:
- <assunto 1, com a essência do que a pessoa contou>
- <assunto 2>

Corrections (pattern | what they said | correct | got it after the cue? yes/no):
- <padrão> | <frase> | <forma certa> | <sim/não>

Recurring errors from the briefing:
- <erro> | <apareceu de novo? acertou sob pressão?>

Review items (word or phrase | remembered? yes/no):
- <item> | <sim/não>

New vocabulary (term | meaning | example sentence from the lesson):
- <termo> | <significado> | <frase>

Level-ups:
- <o que disse> → <versão mais natural>

Pronunciation notes (only if clear from repeated transcription issues):
- <nota ou "none">

Fluency activity: <qual, e como foi: ritmo, hesitação>

Scores (1-5): Fluency <n> · Accuracy <n> · Range <n> · Register <n> · Goal <n>

Student's own summary (as said): <o resumo que a pessoa fez no fechamento>

Next lesson suggestion: <tema e alvo>
```

## `/ingles:salvar`

A aula pode estar em dois lugares:

- **Nesta conversa** (o caso normal, quando nada foi colado): a aula aconteceu aqui, por voz ou por texto. Leia a conversa desde o plano preparado.
- **Num relatório colado** (vai-e-volta): a pessoa cola o relatório e, se quiser, a transcrição inteira.

Em qualquer caso você **arquiva**, não dá a aula de novo:

1. Monte `aulas/AulaN.md` seguindo `../templates/aula.md`. Se só tiver um relatório, sem a conversa, marque `registro: parcial`.
2. Só se "Lição de casa" na Rotina do progresso for **sim**: gere `licoes/AulaN-licao.md` seguindo `licao-de-casa.md` (só salve; a pessoa faz depois, com `/ingles:licao`).
3. Atualize o `progresso.md`: erros recorrentes, vocabulário com novas datas de revisão (itens marcados "não" voltam para 1 dia), notas, próxima aula e histórico.
4. Se o nível falado for diferente do perfil, registre os dois (escrito e falado) e use o falado para calibrar as próximas aulas por voz.
5. Gere o `briefing.md` da próxima aula.

Ao ler uma transcrição: identifique quem falou pelo conteúdo, não pela formatação, e não registre erro de transcrição como erro da pessoa (*"spin up a pod"* transcrito como *"spin a pot"* é problema do ditado, não do inglês dela).
