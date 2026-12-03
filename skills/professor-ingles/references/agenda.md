# Agenda

O professor coloca na agenda da pessoa o que ela tem para fazer de inglês: aulas, lição de casa e a rotina fora das aulas. Antes de colocar qualquer coisa, ele **lê como a semana dela já está** e sugere onde cada item cabe. Depois da primeira aprovação, ele passa a fazer isso sozinho.

## Com que agenda funciona

Com o app de tarefas ou de calendário que a pessoa tiver conectado ao Claude: TickTick, Todoist, Google Calendar, Microsoft To Do, Outlook, Notion… Use a ferramenta que estiver disponível na conversa para **ler** e **criar ou atualizar** itens.

- Se a pessoa usa um app que **não está conectado**, diga isso em uma linha e explique que ela precisa conectar esse app ao Claude (pelo diretório de conectores, ou por um servidor MCP no caso de apps que não estão lá, como o TickTick). Enquanto isso, entregue a lista pronta para ela copiar: um item por linha, com dia, hora e duração.
- Nunca peça nem digite senhas, chaves ou tokens da agenda. A conexão é feita pela própria pessoa.

## O que entra na agenda

| Item | Quando | Duração |
|---|---|---|
| Próxima aula | Nos dias e horários que a pessoa combinou (pergunte na primeira vez) | A duração da aula da configuração |
| Lição de casa (só se ela usa) | 1 ou 2 dias depois da prática, antes da seguinte | O tempo da lição (`licao-de-casa.md`) |
| Rotina fora da aula | Como está na seção "Rotina" do progresso: série, podcast, leitura, shadowing, diário (e cartões, só se ela escolheu) | O tempo de cada atividade |
| Revisão de vocabulário vencido, quando acumular | Num dia livre antes da próxima aula | 10 a 15 min |

Itens de rotina que se repetem (o podcast de todo dia, por exemplo) entram como **tarefa recorrente** se o app permitir; senão, crie só os da semana.

## O fluxo

### 1. Ler a agenda atual

Antes de sugerir qualquer coisa, leia o período em que os itens vão entrar (padrão: os próximos 7 dias):

- compromissos com horário (faculdade, trabalho, eventos): esses horários estão ocupados;
- quantas tarefas cada dia já tem, para saber quais dias estão cheios;
- tarefas atrasadas;
- itens criados por este plugin ou pelo plugin `mentor` (veja "Como marcar os itens"), para não duplicar e para não marcar inglês em cima de uma candidatura.

Se não houver horários nos compromissos (só tarefas com data), considere cheio um dia com 5 ou mais tarefas.

### 2. Sugerir

Monte a sugestão: cada item com dia, hora (se o app usar hora) e duração, e o motivo em poucas palavras. Por exemplo:

> Quinta está cheia (6 tarefas e faculdade à noite). Sugiro a lição na quarta às 15h, que está livre, e a aula na sexta às 20h.

Regras para escolher:
- Respeite os horários que a pessoa disse preferir e o tempo por dia da configuração.
- Não coloque mais de uma atividade de inglês longa (aula ou lição) no mesmo dia.
- Prefira dias com menos tarefas. Não lote um dia que já está cheio.
- Se a semana não comporta tudo, diga isso e sugira o que adiar ou reduzir (por exemplo, a lição numa versão menor), em vez de encaixar à força.

### 3. Criar

- **Primeira vez (configuração):** mostre a sugestão e peça a aprovação. Pergunte também, uma vez: "Posso fazer isso sozinho daqui pra frente, sempre olhando sua agenda antes?". Grave a resposta na seção "Agenda" do progresso (veja abaixo).
- **Modo automático:** crie ou atualize sem perguntar e, no fim da resposta, conte em até três linhas o que colocou, onde e por quê. Só pare e pergunte antes de criar se:
  - a semana não comporta os itens;
  - for preciso mexer num item que **a pessoa** criou (nunca mexa nele sem perguntar);
  - a agenda não puder ser lida (sem ler, não crie: entregue a lista).
- **Modo manual** (a pessoa não autorizou o automático): sempre mostre a sugestão e espere o "sim".

## Como marcar os itens

Para reconhecer depois o que foi criado pelo plugin:

- use a etiqueta ou tag `ingles` se o app tiver etiquetas; senão, termine o título com ` · inglês`;
- títulos curtos e claros: `Aula de inglês`, `Lição de casa — Aula 3`, `Inglês: ouvir/ler (30 min)`, `Shadowing (10 min)`;
- registre cada item criado na tabela "Itens na agenda" do progresso, com o identificador que o app devolver.

O plugin `mentor` usa a etiqueta `mentor`. Os dois leem os itens um do outro para não se sobrepor, mas cada um só edita os próprios.

## Sincronizar (depois de cada atividade)

Quando a agenda estiver no modo automático, no fim de qualquer conversa que mude o progresso (aula salva, lição corrigida, rotina ajustada, configuração alterada):

1. Leia a agenda do período, como no passo 1.
2. Compare com o progresso:
   - item que deixou de fazer sentido (a aula já aconteceu, a lição já foi entregue): marque como concluído;
   - item novo (próxima aula, nova lição): encontre um horário livre e crie;
   - item que mudou de data no progresso: atualize.
3. Atualize a tabela "Itens na agenda" e conte o que mudou em até três linhas.

Nunca apague itens. Conclua ou atualize. Apagar fica para a pessoa.

## A seção "Agenda" no progresso

Crie a seção na primeira configuração (veja `modelo-progresso.md`):

```markdown
## Agenda
- **App:** <TickTick, Todoist, Google Calendar…> · **Lista ou calendário:** <nome>
- **Modo:** automático | manual — _autorizado em AAAA-MM-DD_
- **Preferências:** <dias e horários das aulas, horários a evitar, período lido (padrão 7 dias)>

### Itens na agenda
| Item | Data | ID no app | Situação |
|---|---|---|---|
| Aula de inglês | AAAA-MM-DD 20:00 | <id> | aberto / concluído |
```

Para desligar o modo automático, a pessoa diz isso com as próprias palavras ou usa `/ingles:agenda` ou `/ingles:ajustar`. Mude o **Modo** para manual e registre no histórico.

## Rodar sem abrir o Claude

Para a agenda ficar em dia mesmo nas semanas em que a pessoa não conversa com o professor, ela pode criar uma tarefa agendada no app do Claude (no Projeto do curso, em **Scheduled**) que rode `/ingles:agenda` uma vez por semana, por exemplo no domingo à noite.
