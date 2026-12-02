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

## `/ingles:anki`

Exporta os itens para o Anki, que faz a revisão espaçada no dia a dia da pessoa, entre as aulas.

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

Se a pessoa não usa Anki, explique em duas linhas o que é (um app gratuito de cartões que mostra cada um na hora certa de revisar) e indique `rotina.md`. Se ela preferir outro app de cartões que importe texto separado por tabulação, o mesmo arquivo serve.
