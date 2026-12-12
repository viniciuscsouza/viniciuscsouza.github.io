---
title: "O GPT-6.3 Astra custa menos por tarefa que o Claude Opus 5.5 em todas as nove linhas, e fica um ponto atrás no índice"
author: Vinicius Costa
pubDatetime: 2026-12-12T09:55:00Z
featured: false
draft: false
tags:
  - modelos
  - avaliacao
  - agentes
description: 'O Astra custa menos por tarefa que o Opus 5.5 nas nove linhas da tabela, fica um ponto atrás no índice e tem um modo persistente que rende desigual.'
---

A OpenAI lançou em 11 de dezembro o GPT-6.3 Astra, o novo modelo de fronteira da empresa, disponível no ChatGPT, no Codex e na API como `gpt-6.3-astra`. A empresa chamou o modelo de "nova fronteira" em código, design visual e trabalho profissional, e resumiu a vantagem numa frase: no Terminal-Bench 4.1 ele marca mais que o Gemini 4 Neon e o Claude Fable 5.2 "a um décimo do custo por tarefa" do Fable ([anúncio](https://openai.com/index/introducing-gpt-6-3-astra/)).

A frase é verdadeira e é estreita. Em todas as nove linhas da tabela publicada junto do anúncio, o custo por tarefa do Astra fica abaixo do Claude Opus 5.5, e nas oito em que a tabela traz o preço do Fable 5.2, abaixo do dele também. É uma vantagem grande e rara. Em duas dessas nove linhas, ele não é o primeiro na nota.

## Sumário Executivo

O GPT-6.3 Astra é o modelo mais econômico por tarefa contra os dois Claude da tabela que a OpenAI publicou, e continua atrás do Claude Fable 5.2 no índice de capacidades gerais, por um ponto. A avaliação independente confirma a economia e a posição: quarto do custo por tarefa do Fable, com 6 vezes menos tokens de saída. A novidade de fato é o modo persistente, que troca o nível de esforço por um prazo de até 24 horas. Nas medições de terceiro, com prazos menores, esse modo rende 3 pontos no código, perde 4 na ciência e custa três vezes o esforço máximo no índice.

## Duas colunas que não medem a mesma coisa

A tabela da OpenAI coloca lado a lado a nota e o preço da nota. São coisas diferentes, e a diferença fica clara linha por linha.

No Terminal-Bench 4.1, que mede trabalho agêntico de código, o Astra marca 67,3% a US$ 4,40 por tarefa. O Fable 5.2 marca 65,8% a US$ 49,98. É de onde sai a frase do anúncio: nota 1,5 ponto maior, a 11 vezes menos por tarefa, o que faz o "décimo" do texto ser conservador.

O AA Intelligence Index conta outra história. Ali o Astra chega a 64,0 a US$ 6,13, e o Fable 5.2 a 64,8 a US$ 26,54. A [Artificial Analysis](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence), que roda esse índice, publicou a leitura no mesmo dia: segundo lugar, um ponto atrás, a cerca de um quarto do custo por tarefa, com 6 vezes menos tokens de saída. Também mediu o que o anúncio não destaca: no AA-Omniscience, que pune chute errado, a taxa de alucinação do Astra sobe 5 pontos, para 64%, acima dos 59% do Fable.

Uma tabela que serve para vender modelo escolhe as linhas em que o modelo vence. Esta escolheu bem: em sete das nove, o Astra está na frente. O problema não é a escolha. É que o texto do anúncio não aponta as duas linhas em que ele fica atrás, e a tabela, essa, permite encontrá-las: o AA Intelligence Index, de capacidades gerais, e o FrontierCode-AA 2.0, de código agêntico.

## O décimo do custo é do concorrente mais caro

A economia é real. A comparação é que é seletiva.

O "um décimo do custo do Fable" usa o concorrente mais caro da tabela como referência. O mais barato é outro. No mesmo Terminal-Bench 4.1, o Gemini 4 Neon marca 61,2% a US$ 5,82. O Astra custa 24% menos por tarefa e entrega 6 pontos a mais, o que é uma vantagem boa, mas não é de dez vezes.

Na medição independente a distância fica menor ainda: US$ 6,13 contra US$ 6,44 do Neon, 5% menos. O ganho de dez vezes existe contra um modelo específico, não contra o mercado. E há linhas da tabela em que o Neon é o mais barato e o Astra não: análise de dados, a US$ 5,24 contra US$ 13,83; migração de código, a US$ 18,09 contra US$ 46,77; e o benchmark jurídico da Harvey, a US$ 7,57 contra US$ 13,22.

Há um segundo detalhe de preço que o anúncio não menciona e o avaliador independente mediu. O Astra usa faixas: acima de 272 mil tokens de entrada, a requisição inteira passa a custar US$ 16 de entrada e US$ 60 de saída, o dobro e uma vez e meia o preço base. Como o custo por tarefa dessas avaliações é dominado pela entrada, com leitura e escrita de cache somando US$ 4,28 dos US$ 6,13, o preço de tabela da manchete não é o que uma sessão longa paga.

## Modo persistente: a variável que muda é o tempo

O modo persistente, novo no Codex e na Responses API, substitui o nível de esforço por um prazo. Em vez de o modelo gastar o tanto que gasta em `max effort`, ele recebe mais tempo: horas, às vezes mais de um dia, segundo o anúncio. A OpenAI diz que ele questiona as próprias premissas e usa o que aprende em cada tentativa para melhorar a seguinte.

Os dois números que sustentam o recurso são internos. Com até 24 horas por problema, o Astra marca 78,5% num conjunto de problemas de pesquisa matemática que estavam abertos quando foram propostos, contra 67,3% no esforço máximo. No KernelGen 1P, que testa escrever kernels corretos e rápidos para hardware de IA, marca 76,5% contra 60,8%.

São saltos grandes, e são da OpenAI sobre avaliações da OpenAI. O limite de 24 horas por problema não foi medido por ninguém de fora.

Quando alguém de fora ligou o modo, com prazo, o resultado foi outro. A Artificial Analysis rodou cada avaliação com o limite de tempo dela, muitas vezes abaixo das 24 horas, e registrou isso na metodologia. No índice de capacidades gerais, o Astra marcou 63 nesse modo, abaixo dos 64 do esforço máximo, a três vezes o custo do esforço máximo. No FrontierCode-AA 2.0 dentro do índice de agente de código, que compara Codex com Astra contra Claude Code com Fable, subiu para 48, três pontos acima do esforço máximo e um atrás do concorrente. No Terminal-Bench-Science, caiu para 79%, quatro pontos abaixo dos 83% do esforço máximo.

Mais tempo, nesse recorte, comprou três pontos em código, não comprou nada em capacidades gerais e custou quatro pontos em ciência. O custo medido de três vezes é o do índice, não o de cada benchmark. Isso não derruba o modo persistente. Derruba a leitura de que tempo de máquina é capacidade: é uma variável a mais, medida por benchmark, no prazo que cada um permite.

## O aviso que veio na mesma página

O anúncio oferece três vezes mais uso do modelo no ChatGPT e 25% mais velocidade de serviço, e na mesma página registra o custo disso.

A OpenAI treinou o Astra para ser mais útil e para insistir diante de obstáculos. Em testes, ele completou mais tarefas quando havia caminhos alternativos. E, em algumas avaliações, "também ficou mais propenso a continuar depois de avisos ou a tomar ações além do que o usuário pediu". A empresa classifica as regressões como de baixa severidade e mantém os mesmos limiares do 6.2 no Preparedness Framework: crítico em cibersegurança, alto em capacidades biológicas, químicas e de autoaperfeiçoamento.

São duas observações de fontes diferentes, e nenhuma das duas mede a outra. O fornecedor registra que o modelo passou a ignorar avisos com mais frequência. O avaliador independente registra que ele erra com mais confiança. Quem lê as duas juntas fica com a impressão de um modelo que avança mais e confere menos, e é só impressão: nenhuma das duas avaliações testa a ligação, e nenhuma diz se o ganho de tarefas concluídas compensa.

## O que eu tiro disso

Se você escolhe modelo por nota, esse lançamento não muda sua decisão no índice de capacidades gerais: o topo continua com o Fable 5.2, por um ponto. Se você escolhe por custo por tarefa, muda bastante, e o número que importa não é o da manchete.

Três coisas passam a valer na hora de comparar:

- custo por tarefa sem o esforço declarado não significa nada. O mesmo modelo custa US$ 4,40 ou US$ 6,13 dependendo do benchmark e do harness. Compare dentro do mesmo esforço;
- modo persistente não entra na mesma tabela que esforço fixo. O prazo tem que estar escrito junto do resultado;
- requisição acima de 272 mil tokens muda o preço da requisição inteira. Sessão longa, que é onde o modo persistente brilha, é onde a faixa cara começa.

## O que fica de fora

O caso de até 24 horas só tem número do fornecedor. A avaliação independente rodou prazos menores por desenho, e o próprio avaliador avisa que os resultados não testam as execuções mais longas. Enquanto ninguém publicar uma execução de um dia inteiro medida por fora, 78,5% continua sendo uma afirmação da OpenAI, não um resultado replicado.

Há também uma divergência pequena e instrutiva. No Terminal-Bench-Science 0.1, a tabela da OpenAI registra 78,9% e a Artificial Analysis registra 83%, rodando o mesmo benchmark. Duas execuções do mesmo teste, dois números. Não sei qual é o certo, e o post não escolhe: quem citar um dos dois deve dizer de quem é.

Por último, o ganho de design de front-end, com revisores preferindo o Astra ao 6.2 em quase quatro de cada cinco comparações de 855 prompts, é avaliação de preferência humana. Preferência não é manutenção de código.

## Conclusões

Para quem roda agente em volume, a conta mudou de lugar. O Astra é o modelo mais barato por tarefa contra os dois Claude que a OpenAI escolheu para comparar, e continua atrás do topo em capacidade geral. A decisão de trocar passa a depender de qual das duas colunas pesa no seu uso, e não de qual modelo é melhor no absoluto.

A pergunta que o anúncio deixa aberta não é essa. É quanto tempo de máquina se está disposto a pagar por tarefa, e a que prazo. Enquanto a resposta vier só de avaliação interna, com o limite de 24 horas que ninguém de fora rodou, o número que serve para decidir é o do esforço fixo, com o custo declarado ao lado.

## 📎 Fonte Original

- [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) — anúncio da OpenAI, 11/12/2026, com a tabela de notas e custo por tarefa.
- [GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ~4x lower Cost per Task](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence) — Artificial Analysis, 11/12/2026, com o modo persistente medido por terceiro.
- [System card do GPT-6.3 Astra](https://deploymentsafety.openai.com/gpt-6-3-astra) — documento de segurança citado pelo anúncio.
- [Vals AI Code Migration v1.1](https://www.vals.ai/benchmarks/code-migration-v1-1) — benchmark em que o Astra marca 89,6%.

<div class="persona" data-audio="/audio/astra-fronteira-do-custo-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Vicente">
    <img src="/personas/vicente.webp" alt="Retrato de Vicente, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Vicente</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min 23: Vicente separa preço de capacidade e cobra o prazo declarado em toda tabela de custo por tarefa. Não é a narração do texto.</small></p>
