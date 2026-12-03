# Modelo do arquivo de progresso

Use esta estrutura para `<pasta do curso>/progresso.md`. O arquivo é da pessoa, não um log técnico: escreva de forma que ela consiga ler e editar. Atualize as seções no lugar (não duplique) e acrescente uma linha ao histórico a cada conversa.

Seções que ainda não fazem sentido podem ficar com "—" até serem usadas. Não invente notas nem números para preencher.

```markdown
# Inglês — <nome ou apelido, se a pessoa quiser>

_Última atualização: AAAA-MM-DD · Aulas feitas: <n> · Formato do progresso: 1_

## Perfil
- **Objetivo:** <principal> (secundários: <...>)
- **Contexto:** <o que faz, área, com quem fala em inglês, o que quer conseguir explicar>
- **Prazo:** <data e motivo, ou "contínuo">
- **Nível:** escrito <CEFR> · falado <CEFR ou "não medido"> — _avaliado em AAAA-MM-DD_
- **Nível alvo:** <CEFR>
- **O que trava:** <itens>

## Configuração
- **Duração da aula:** 25 | 50 | 90 min
- **Estilo do professor:** acolhedor | equilibrado | exigente
- **Português na aula:** nenhum | só quando eu pedir | livre quando eu travar
- **Formato:** texto | voz | os dois
- **Tempo por dia fora das aulas:** <minutos>

## Notas (1 a 5)
| Dimensão | Atual | Observação |
|---|---|---|
| Fluência (ritmo, hesitação) | — | |
| Precisão (gramática, preposições, artigos) | — | |
| Repertório (vocabulário, collocations) | — | |
| Registro (adequação ao contexto) | — | |
| Objetivo (<ex.: entrevista>) | — | |

**Histórico de notas:** _(Aula N: F/P/R/Reg/Obj)_

## Erros recorrentes (atacar no bloco 2)
| Padrão | Exemplo dela | Forma certa | Visto em | Aulas limpas | Próxima revisão |
|---|---|---|---|---|---|
| — | — | — | — | — | — |

### Superados ✅
- <padrão> — superado na Aula N

## Interferência do português (o que ela costuma fazer)
- <itens de interferencia-ptbr.md que já apareceram>

## Vocabulário em revisão
| Termo | Frase | Significado | Origem | Estágio | Próxima revisão | Anki |
|---|---|---|---|---|---|---|
| — | — | — | Aula N / série X | 1–5 | AAAA-MM-DD | sim/não |

### Já usa sem ajuda
- <termo> (desde a Aula N)

## Banco de temas
- [ ] <tema adaptado à vida dela>
- [x] <tema já usado> — Aula N

## Rotina
- <dia ou frequência>: <atividade> (<minutos>)
- **Conteúdo atual:** <série, podcast, livro que ela está usando>

## Próxima aula
- **Número:** Aula <N>
- **Tema:** <...>
- **Formato:** <conversa, roleplay, simulação...>
- **Alvo de língua:** <...>
- **Atividade de fluência:** <4/3/2, resposta rápida, recontar, shadowing>
- **Lição de casa a revisar:** <arquivo ou "nenhuma">

## Agenda
_(Opcional: só existe depois do primeiro `/ingles:agenda`. Veja `agenda.md`.)_
- **App:** <TickTick, Todoist, Google Calendar…> · **Lista ou calendário:** <nome>
- **Modo:** automático | manual — _autorizado em AAAA-MM-DD_
- **Preferências:** <dias e horários das aulas, horários a evitar, período lido (padrão 7 dias)>

### Itens na agenda
| Item | Data | ID no app | Situação |
|---|---|---|---|
| — | — | — | — |

## Resumos mensais
_(Opcional: escrito pelo balanço do mês. Mantenha os 6 mais recentes; os mais antigos podem virar uma linha cada.)_
### <Mês/AAAA>
- **Números:** <aulas (texto/voz)>, <lições>, <dias de revisão> (<comparação com o mês anterior>)
- **Notas:** <F/P/R/Reg/Obj no começo → no fim do mês>
- **Avanços:** <erros superados, vocabulário que passou a usar sem ajuda>
- **Atrasado:** <itens de revisão vencidos há mais de 7 dias, ou "nada">

## Tarefas agendadas
_(Opcional: só existe depois que o professor oferece o balanço do mês. Veja `tarefas-agendadas.md`.)_
| Tarefa | Quando roda | Criada em |
|---|---|---|
| Inglês - balanço do mês | dia 1, 9h | AAAA-MM-DD |

## Histórico
- AAAA-MM-DD — <nivelamento | aula N (texto/voz) | registro | rotina | ajuste | revisão | balanço do mês | tarefas agendadas> — <uma linha: o que aconteceu e o que ficou combinado>
```

## Formatos

| Formato | Versão do projeto | O que mudou |
|---|---|---|
| 1 | 1.0.0 | Primeira versão |

## Como migrar

Se o `progresso.md` da pessoa tiver um "Formato do progresso" menor que o último da tabela acima (ou não tiver o campo):

1. Acrescente as seções que faltam, vazias ou com "—". Nunca apague conteúdo da pessoa.
2. Mova informações que mudaram de lugar para a seção nova.
3. Atualize o número do formato no topo.
4. Registre no histórico: "AAAA-MM-DD — migração — formato X para Y".
5. Conte à pessoa em uma linha.
