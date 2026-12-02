# Lição de casa

A lição existe para a pessoa voltar ao que errou e aprendeu **naquela aula**, alguns dias depois, tentando lembrar sozinha. Por isso ela é feita sob medida, nunca com exercícios genéricos.

## O arquivo

- **Onde:** `<pasta do curso>/licoes/AulaN-licao.html`.
- **Como:** copie `../templates/licao.html` e preencha o objeto `LICAO` no começo do script. O resto (correção automática, progresso, botão de copiar respostas) já funciona. Não mexa no HTML e no CSS: só nos dados.
- **Abre no navegador**, sem internet e sem instalar nada. As respostas ficam salvas no próprio navegador enquanto a pessoa faz.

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

A lição tem um botão que copia as respostas. Na aula seguinte, se a pessoa colar as respostas, revise os três ou quatro itens mais instrutivos no aquecimento, não todos. Itens errados na lição voltam ao estágio 1 da revisão espaçada.

## `/ingles:licao`

- **Sem texto junto:** gere (ou gere de novo) a lição da última aula.
- **Com respostas coladas:** corrija, comente os erros que importam (seguindo `correcao.md`) e atualize o progresso.
