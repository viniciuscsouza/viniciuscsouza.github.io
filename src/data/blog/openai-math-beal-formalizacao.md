---
title: "O openai/math alega Beal; o Lean prova a conjectura por outra via e não cobre os outros três papers"
author: Vinicius Costa
pubDatetime: 2026-12-16T09:30:00Z
featured: false
draft: false
tags:
  - ia
  - matematica
  - verificacao-formal
description: 'OpenAI publicou quatro manuscritos alegando provar Beal; o Lean prova a conjectura por outra via, e o repo declara ~42% dos resultados de topo formalizados.'
---

Em 15/12, a OpenAI subiu para o [openai/math](https://github.com/openai/math), repositório público de manuscritos de matemática, quatro papers que alegam uma prova da conjectura de Beal. A conjectura diz que, se A^x + B^y = C^z com x, y e z maiores que 2, então A, B e C têm um fator primo em comum. A [AMS](https://www.ams.org/profession/prizes-awards/ams-supported/beal-prize) recomenda premiar com US$ 1 milhão uma prova ou um contraexemplo publicado em revista revisada por pares. Junto com os papers veio uma formalização em Lean, a linguagem em que o computador confere cada passo de uma demonstração.

O mesmo repositório publica o escopo da formalização: o Lean prova a conjectura de Beal por um caminho diferente do paper principal e não cobre os resultados principais dos outros três. Andrew Sutherland, do MIT, [checou esses alvos](https://math.mit.edu/~drew/beal/) e todas as verificações passaram. O que passou foi o Lean; o paper de 45 páginas não tem revisão por pares publicada. Este post separa alegação, artefato e verificação.

## Sumário Executivo

A OpenAI adicionou quatro manuscritos alegando prova de Beal ao openai/math em 15/12, pelo PR #9. O próprio repositório declara que cerca de 42% dos resultados de topo estão formalizados e classifica o catálogo como dados brutos de pesquisa. O escopo da família 385 diz que o Lean prova Beal e o Último Teorema de Fermat por uma prova diferente da do paper, e que não cobre os resultados principais dos outros três. A checagem independente passou em build, axiomas, replays de kernel e Comparator, mas confere os enunciados dos arquivos de desafio, não o conteúdo dos papers. A consequência é que a parte que dá para checar por fora é o alvo formal, e não a manchete.

## O que a OpenAI publicou

O PR #9 entrou no repositório em 15/12: o commit b114a05 é de 07:37 UTC e o merge d8a83e9, de 07:46 UTC. Ele traz a família 385, "Beal's conjecture and powerful progressions", com quatro manuscritos datados de 14/12. O principal é "Beal's conjecture and primes of order three"; os outros três tratam da conjectura de Erdős–Mollin–Walsh, de comparação adélica e de desigualdades de altura espectral.

A entrada do histórico diz que eles "prove Beal's conjecture, giving a new proof of Fermat's Last Theorem". O [paper principal](https://github.com/openai/math/blob/d8a83e95f2784780115951f4e26343f0de305676/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf) tem 45 páginas e o abstract abre com "We prove Beal's conjecture".

O catálogo inteiro tem outro peso. O README fala em 752 manuscritos organizados em 380 famílias. Ele também diz que o repositório tem "~42% top-line results formalized" e que os manuscritos "are best understood as a form of raw research data, rather than polished academic papers". Segundo o README, cada resultado consumiu em média três horas de ChatGPT Pro com um modelo interno não nomeado, e o modelo recebeu cerca de 4.000 problemas.

## Alegação e alvo formal

O [escopo da família 385](https://github.com/openai/math/blob/d8a83e95f2784780115951f4e26343f0de305676/lean/docs/385.md) traz a diferença que importa. A frase é: "The Lean proof of Beal's conjecture differs from the proof in the first paper, and the formalization does not cover the main results of the other three papers." Em português, a prova em Lean não é a do primeiro paper, e a formalização não cobre os resultados principais dos outros três.

O mesmo arquivo afirma que o Lean prova Beal: com expoentes i, j, k maiores ou iguais a 3, x, y e z têm um divisor primo comum. Para expoentes iguais, a redução a bases coprimas dá o Último Teorema de Fermat.

Os arquivos de desafio só declaram o alvo, com `sorry` no lugar da prova; a prova fica nos módulos de solução: OAI.NumberTheory.Beal.GCD para Beal e OAI.NumberTheory.Beal.FermatLastTheorem para FLT. O Comparator confere a solução contra o enunciado do desafio. O [catálogo de formalizações](https://github.com/openai/math/blob/d8a83e95f2784780115951f4e26343f0de305676/lean/formalization.yaml) tem versão v0.4, escopo "Partial progress." e revisão com status "unchecked". Dos quatro papers da família, só "Beal's conjecture and primes of order three" aparece como fonte.

## A checagem independente

A página de Sutherland, atualizada em 15/12 às 15:21 UTC, diz que as checagens rodaram com Claude Code e terminaram. A base é o commit d8a83e95f278, com Lean v4.34.1 e Mathlib d13f23b7. Resumo das checagens:

- 925 módulos e 176.218 linhas de Lean, sobre o Mathlib e nada além.
- Build em sandbox sem rede: 194 s, 0 erros, 0 panics, e a árvore de código não mudou depois.
- Os arquivos de desafio da OpenAI, compilados contra um Mathlib limpo: 2 avisos de sorry e 0 erros.
- #print axioms: os dois teoremas dependem exatamente de propext, Classical.choice e Quot.sound.
- Replay de kernel: leanchecker aceitou 925 de 925 módulos em 224 s, e lean4lean aceitou 925 de 925 em 302 s.
- Comparator: lake comparator nos dois alvos, com 47 min 54 s para Beal e 48 min 10 s para FLT, e a versão standalone deu "Your solution is okay!". Os kernels con-leche, con-ron, nanoda, o padrão e o paranoid também passaram. O enunciado de Beal foi comparado por texto com o de [Formal Conjectures](https://github.com/google-deepmind/formal-conjectures), sem compilar um contra o outro.

A ressalva da própria página é a mais importante: "The statements checked are those in OpenAI's challenge files; whether they say what the papers claim is a separate question, not settled by these checks." Ou seja: se os enunciados dizem o que os papers afirmam, isso não foi checado. Sutherland não revisou o paper.

## O histórico já tem retratação

Em 07/10, o histórico diz que um erro de sinal invalidou um argumento de cancelamento e a construção usada por dois papers dependentes. Três manuscritos foram retirados: "Algebraicity of Weil classes on split abelian eightfolds", "Algebraicity of Kuga–Satake Correspondences for K3 Surfaces" e "The rational Hodge conjecture for products of K3 surfaces". Outros 14 foram revisados com reparos de prova e correções de enunciado. Naquela data, a conta do próprio repositório era 300 de 719 resultados de topo formalizados, ou seja, ~42%.

Isso não diz nada sobre o paper de Beal; diz que houve erro publicado e retirada.

## O que eu tiro disso

Formalizado e verificado são duas coisas. Nesta leva, a verificação independente cobriu dois alvos da família 385: Beal e FLT. O README diz que o catálogo tem cerca de 42% dos resultados de topo formalizados, e o campo de revisão do catálogo está em "unchecked". Formalizado quer dizer que existe alvo em Lean; não diz que alguém de fora rodou a checagem.

Dois cuidados. O denominador (752 manuscritos, 380 famílias) é do próprio repositório. E 42% não é percentual de provas corretas: é a fração de resultados de topo com formalização, como o README escreve, que avisa que parte do não formalizado pode ter problemas, sem dizer quanto.

Para quem lê pesquisa de modelo, a unidade de verificação é o alvo formal, não a manchete. Antes de repetir um anúncio dessas, eu abriria o escopo da família, leria o que o Lean cobre e procuraria o status de revisão.

## O que fica de fora

Ficam de fora cinco perguntas: se os enunciados dos arquivos de desafio dizem o que os papers afirmam (a página de Sutherland diz que é "outra questão"); se a prova em Lean e a do paper são equivalentes, o escopo só registra que diferem; quanto do não formalizado tem erro; revisão por pares, não encontrei nenhuma publicada; e a página da AMS dá US$ 1 milhão, exige publicação em revista revisada por pares e marca a próxima premiação para 2028, o que um upload no GitHub não cumpre.

## Conclusões

O que a leva de 15/12 deixa é um jeito de ler o próximo anúncio. O que dá para conferir sem acreditar em ninguém tem arquivo, alvo e status de revisão; o que sobra na manchete não tem. O repositório publica o seu próprio número (752 manuscritos, 380 famílias, ~42% dos resultados de topo formalizados), e é esse número que vale para medir a próxima leva. Se a comunidade matemática decidir se o paper de 45 páginas está certo, o Lean que já passou não responde: ele prova um alvo formal, por outra via.

## 📎 Fonte Original

Primárias (consultadas em 16/12/2026):
- openai/math, repositório: https://github.com/openai/math
- PR #9, "Add December 14 mathematics manuscripts and Lean formalizations": https://github.com/openai/math/pull/9
- Paper principal (45 páginas): https://github.com/openai/math/blob/d8a83e95f2784780115951f4e26343f0de305676/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf
- Escopo da família 385 (lean/docs/385.md): https://github.com/openai/math/blob/d8a83e95f2784780115951f4e26343f0de305676/lean/docs/385.md
- Catálogo de formalizações (lean/formalization.yaml): https://github.com/openai/math/blob/d8a83e95f2784780115951f4e26343f0de305676/lean/formalization.yaml
- Verificação independente, Andrew Sutherland (MIT): https://math.mit.edu/~drew/beal/
- AMS, Beal Prize: https://www.ams.org/profession/prizes-awards/ams-supported/beal-prize

Secundárias:
- Formal Conjectures (google-deepmind), referência de enunciado citada por Sutherland: https://github.com/google-deepmind/formal-conjectures

<div class="persona" data-audio="/audio/openai-math-beal-formalizacao-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Vicente">
    <img src="/personas/vicente.webp" alt="Retrato de Vicente, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Vicente</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min 14: Vicente chama de costura o trecho entre o paper e o alvo do desafio: o Lean prova o enunciado do arquivo, não a alegação. Não é a narração do texto.</small></p>
