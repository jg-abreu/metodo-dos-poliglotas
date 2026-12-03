# Lição de casa

A lição existe para a pessoa voltar ao que errou e aprendeu **naquela aula**, alguns dias depois, tentando lembrar sozinha. Por isso ela é feita sob medida, nunca com exercícios genéricos.

**A lição é opcional.** A revisão já acontece no roleplay, então a lição é para quem gosta de exercícios. O campo "Lição de casa" na Rotina do progresso diz se ela usa (`sim`) ou não (`não`, o padrão). Pergunte uma vez, no nivelamento ou no `/ingles:rotina`. Se for `não`, não gere a lição no fim da prática, não coloque na agenda e não cobre. Ela ainda pode pedir uma lição avulsa com `/ingles:licao` quando quiser.

## Onde ela fica e onde é feita

A lição é feita **aqui no chat**, como um formulário, e não num arquivo para abrir no navegador.

- **No fim da aula, se ela usa lição**, monte a lição e salve em `<pasta do curso>/licoes/AulaN-licao.md`, com três partes:
  - um cabeçalho: `Aula N · gerada em AAAA-MM-DD · situação: pendente` (depois vira `feita em AAAA-MM-DD · <acertos>/<itens>`);
  - **Exercícios:** os itens numerados, com a instrução de cada tipo;
  - **Gabarito (para a correção):** a resposta certa de cada item e as variações aceitas, no fim do arquivo, depois de uma linha que avisa para não olhar antes de fazer.
- **Não mostre os exercícios no fim da aula.** A lição só funciona se a pessoa tentar lembrar sozinha, um ou dois dias depois. Diga em uma linha que ela está pronta e que é só digitar `/ingles:licao` quando for fazer.

## Como fazer no chat (`/ingles:licao`)

Há dois jeitos. Use o popup quando der; o formulário em texto é o plano B.

### Jeito 1: um popup por item (preferido)

Use se você tiver uma ferramenta que abre uma pergunta para a pessoa **com um campo para ela digitar a resposta** (no Claude Code, por exemplo, a de fazer perguntas ao usuário, em que a pessoa pode escrever no lugar de escolher uma opção).

1. Abra com uma linha: a aula, quantos itens e o tempo estimado. Não liste os itens.
2. **Um item por popup**, na ordem. Na pergunta: o número (`3/8`), a instrução curta e a frase com `___`. Se a ferramenta exigir opções de resposta, ofereça só **"Pular este item"** e **"Quero uma dica"**; a resposta dela vem pelo campo de texto livre. **Nunca ponha a resposta certa, nem respostas erradas para ela escolher, entre as opções**: a lição é de produzir, não de reconhecer.
3. **Corrija logo depois de cada resposta**, em uma ou duas linhas, seguindo `correcao.md`: certo, aceitável (com a forma mais natural) ou errado (com a forma certa e o porquê em uma frase). Depois abra o próximo popup.
   - **"Quero uma dica":** dê uma pista sem entregar a resposta (a regra, a primeira letra, o tempo verbal) e abra o mesmo item de novo.
   - **"Pular este item":** mostre a resposta certa em uma linha e conte como erro.
4. **Itens que ficam no chat, fora do popup:** `ida-e-volta` (texto longo: mostre a versão em português no chat e espere a mensagem dela), `livre` (3 a 5 frases, também por mensagem) e `falar` (peça para ela ligar o modo de voz ou gravar no celular e contar como foi; não dê nota de pronúncia, veja "Limites" na skill principal). Corrija cada um assim que chegar e siga com os popups.
5. Se a pessoa disser no meio que quer parar, salve o que já foi feito (situação `em andamento · <n>/<itens>`) e diga que `/ingles:licao` continua dali.

### Jeito 2: formulário em texto (plano B)

Se não houver ferramenta de popup com campo de texto livre, ou se a pessoa pedir tudo de uma vez:

1. Mostre a lição inteira, como um formulário: um título, o tempo estimado e os itens numerados, cada um com a instrução curta e o espaço da resposta (`___`). Não mostre o gabarito. No `ida-e-volta`, mostre só a versão em português.
2. Peça para ela responder tudo numa mensagem só, uma linha por número (`1. ...`, `2. ...`). Ela pode pular um item escrevendo só o número.
3. Corrija tudo de uma vez, item por item, do mesmo jeito do popup.

### Nos dois jeitos, no fim

- **Fechamento:** o placar, os padrões dela que apareceram (puxe "Erros recorrentes" do progresso) e o que mais vale treinar.
- **Atualize:** a situação no cabeçalho do arquivo, as respostas dela embaixo de cada item, o progresso (itens errados ou pulados voltam ao estágio 1 da revisão espaçada; erro novo que se repete entra em "Erros recorrentes") e uma linha no histórico.

## O que entra (sempre da aula)

Escolha entre estes tipos, conforme o que a aula produziu:

| Tipo | Para quê | Como fica |
|---|---|---|
| `lacuna` | Fixar um padrão corrigido ou uma collocation | Frase com `___` e resposta certa (aceite variações) |
| `corrigir` | Achar o erro sozinha (a mesma ideia de dar um sinal antes da resposta) | Uma frase com o erro que **ela** cometeu, para reescrever |
| `traduzir` | Produzir em inglês a partir do português | Frase em português sobre a vida dela; resposta modelo |
| `ida-e-volta` | Tradução de ida e volta | Um diálogo curto em inglês da aula, já traduzido para o português; ela traduz de volta para o inglês **sem olhar o original**, e só depois compara |
| `livre` | Usar o vocabulário novo com sentido | Uma pergunta aberta para responder em 3 a 5 frases; sem correção automática |
| `falar` | Produção oral | Uma tarefa para gravar um áudio de 1 a 2 minutos (ou falar em voz alta) usando itens da aula |

**Tradução de ida e volta** é uma técnica de poliglotas: traduzir um texto curto do inglês para o português, esperar um ou dois dias e traduzir de volta sem olhar. A comparação mostra exatamente onde a cabeça ainda monta a frase "em português". Na lição, o professor já entrega a versão em português, e a pessoa faz a volta. Use um diálogo de 4 a 8 falas, tirado do tema da aula.

## Tamanho por nível

| Nível | Itens | Tempo |
|---|---|---|
| A0–A2 | 6 a 8, quase todos `lacuna` e `traduzir` curtos, com instruções em português | 10 a 15 min |
| B1–B2 | 8 a 10, misturando os tipos; um `ida-e-volta` ou um `livre` | 15 a 25 min |
| C1–C2 | 5 a 7, mais `corrigir` de naturalidade, `livre` e `falar` | 15 a 25 min |

Ajuste ao número de aulas por semana: com aulas seguidas, lição menor.

## Revisão na próxima aula

Se ela usa lição e a lição foi feita, revise no aquecimento os três ou quatro itens mais instrutivos, não todos. Se ficou pendente, lembre uma vez e ofereça fazer depois da aula com `/ingles:licao`.

## `/ingles:licao`

- **Sem texto junto:** se a lição da última aula estiver pendente (ou em andamento), faça-a (veja "Como fazer no chat"): um popup por item, ou o formulário em texto. Se ela já foi feita, ou ainda não existe, gere a da última aula e mostre. Se houver mais de uma pendente, comece pela mais antiga e diga quantas faltam.
- **Com respostas coladas** (de uma lição antiga em HTML, por exemplo): corrija tudo de uma vez e atualize o progresso, como em "Nos dois jeitos, no fim".
- **Com o número de uma aula** (`/ingles:licao 3`): mostre a lição dessa aula.
