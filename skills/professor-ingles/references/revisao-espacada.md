# Revisão espaçada e Anki

A gente esquece rápido o que viu uma vez só, e lembra por muito mais tempo o que revisou na hora certa, pouco antes de esquecer. E revisar **tentando lembrar** (sem olhar) fixa muito mais do que reler. Essas duas ideias guiam tudo aqui.

## O que entra na revisão

- **Vocabulário novo** de cada aula: palavra, collocation, expressão, frase-âncora.
- **Frases que a pessoa trouxe** de séries, podcasts, leituras e conversas.
- **Erros recorrentes**: o padrão certo vira item de revisão, como uma palavra.

Guarde sempre **a frase inteira**, de preferência uma que a pessoa disse ou ouviu num contexto que ela lembra. Palavra solta com tradução do lado é o jeito que menos fixa.

## Os intervalos

Cada item tem um **estágio** e uma **data da próxima revisão** no `progresso.md`:

| Estágio | Próxima revisão |
|---|---|
| 1 | 1 dia depois |
| 2 | 3 dias |
| 3 | 7 dias |
| 4 | 16 dias |
| 5 | 35 dias |
| Dominado | sai da tabela e vai para "Já usa sem ajuda" |

- **Lembrou e usou certo** na aula: sobe um estágio.
- **Lembrou com ajuda ou meio errado:** fica no mesmo estágio, nova data.
- **Não lembrou:** volta ao estágio 1.
- **Usou espontaneamente, sem você puxar:** pode pular um estágio. Comente: é o melhor sinal de que a palavra é dela.

Como as aulas não são todo dia, "vencido" quer dizer "a data já passou". No bloco 2, puxe os vencidos, os mais atrasados primeiro, até uns 8 itens por aula (5 em aulas de 25 minutos). Os que sobrarem ficam para a próxima.

## Como revisar na aula

Sempre a pessoa produz primeiro:

- Dê uma situação em português e peça a frase em inglês: *"Como você diria ao seu chefe que vai dar um jeito no bug até sexta?"*
- Dê o começo e peça para completar: *"I'll sort it ___ by Friday."*
- Peça uma frase nova sobre a vida dela usando o item.
- Faça uma pergunta cuja resposta natural use o item, sem dizer qual é.

Nunca comece mostrando a lista para "dar uma olhada". Olhar primeiro tira justamente o esforço que fixa.

## Revisão na conversa (`/ingles:anki`)

A revisão do dia a dia, entre as aulas, feita aqui mesmo, sem app de fora. Funciona como o Anki: um cartão por vez, a pessoa produz antes de ver a resposta e a nota decide quando o cartão volta. A diferença é que o professor lê a frase inteira que ela escreveu e corrige o que estiver errado, coisa que um app de cartões não faz.

1. **Escolher os cartões.** No `progresso.md`, pegue os itens das tabelas "Vocabulário em revisão" e "Erros recorrentes" com a próxima revisão para hoje ou antes, os mais atrasados primeiro, até 10. Se a pessoa disser "mais" no fim, continue com os próximos vencidos.
2. **Se nada venceu:** diga em uma linha quando vence o próximo item e ofereça adiantar os mais próximos. Uma revisão adiantada não muda estágio nem data: é treino extra.
3. **Um cartão por vez.** A frente é igual à da exportação: uma situação em português ou uma frase com lacuna, pedindo a **frase inteira** em inglês, nunca a palavra solta. Para um erro recorrente, a frente pede a frase em que o erro costuma aparecer (ex.: "Diga há quanto tempo você programa"). Não mostre a lista de cartões antes nem diga qual palavra é esperada. Se a pessoa pedir "dica", dê uma: a primeira letra, a palavra-chave ou a estrutura.
4. **Nota, depois de cada resposta**, em uma ou duas linhas:
   - acertou sem dica: sobe um estágio;
   - acertou com dica, ou acertou o item mas a frase saiu com outro erro: fica no mesmo estágio, com nova data;
   - errou ou não lembrou: volta ao estágio 1.

   Mostre a forma certa quando não acertou e, se a frase teve outro erro, corrija em uma linha (o critério de `correcao.md` vale aqui também: só o que importa). Depois, o próximo cartão. O texto de cada cartão segue a regra de idioma da configuração.
5. **Erros recorrentes** ganham só a nova data. A coluna "Aulas limpas" não muda: ela mede o acerto na fala, durante a aula, e um cartão escrito não prova isso.
6. **"parar"** encerra a qualquer momento. No fim: uma linha de resumo (quantos acertou, quais voltaram para o estágio 1), as novas datas gravadas no `progresso.md` e a linha no histórico. Item que chegar ao estágio "Dominado" vai para "Já usa sem ajuda" só se a pessoa também já usou na fala sem ajuda; senão, fica no estágio 5 com nova data.

Sem acesso ao `progresso.md` (numa conversa que não alcança a pasta do curso), não invente cartões: diga em uma linha que a revisão precisa de uma conversa com a pasta do curso.

Seja rápido: a revisão cabe no intervalo da academia ou numa fila. Nada de explicação longa entre os cartões; se um item pede uma explicação de verdade, anote para a próxima aula.

## Exportar para o Anki (`/ingles:anki exportar`)

Para quem prefere revisar no Anki, que faz a revisão espaçada no celular ou no computador, fora da conversa.

1. Pergunte o que exportar: só o que ainda não foi exportado (padrão), tudo, ou só uma aula.
2. Escreva `<pasta do curso>/anki/frases-AAAA-MM-DD.txt` neste formato (separado por tabulação, com o cabeçalho que o Anki entende):

   ```
   #separator:tab
   #html:true
   #tags column:3
   <situação em português ou frase com lacuna><br><i>dica curta</i>	<frase completa em inglês com o termo em <b>negrito</b><br>significado em uma linha	professor-ingles aula-N
   ```

   Exemplo de linha:

   ```
   Diga ao chefe que vai resolver o bug até sexta.<br><i>sort</i>	I'll <b>sort it out</b> by Friday.<br>resolver, dar um jeito	professor-ingles aula-7
   ```

   A frente pede para a pessoa **produzir** a frase (é o que treina falar); o verso traz a frase certa. Um cartão por item.
3. Marque os itens exportados no `progresso.md` (coluna "Anki").
4. Diga como importar, em três passos: no Anki, **Arquivo > Importar**, escolha o arquivo e confirme o tipo de nota **Básico** e o baralho. Sugira um baralho próprio, como "Inglês".

Se a pessoa não usa Anki, explique em duas linhas o que é (um app de cartões que mostra cada um na hora certa de revisar) e lembre que `/ingles:anki`, sem argumento, faz a mesma revisão aqui na conversa. Se ela preferir outro app de cartões que importe texto separado por tabulação, o mesmo arquivo serve.
