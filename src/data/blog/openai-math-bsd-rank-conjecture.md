---
title: "O alvo Lean da BSD é um enunciado do DeepMind; a prova é da OpenAI e cobre a igualdade de postos"
author: Vinicius Costa
pubDatetime: 2026-12-21T09:45:00Z
featured: false
draft: false
tags:
  - ia
  - matematica
  - verificacao-formal
description: 'A OpenAI alega a igualdade de postos da BSD em 896 páginas; o alvo formal é o enunciado do DeepMind e 48 checagens Lean passaram, sem o coeficiente líder.'
---

Em 20/12/2026, às 01:19 UTC, a OpenAI mergeou no repositório [openai/math](https://github.com/openai/math) quatro manuscritos que alegam resultados sobre a conjectura de Birch e Swinnerton-Dyer. Eles entraram como família 386. O principal, com 896 páginas, afirma que o posto de E(ℚ) é igual à ordem de anulação de L(E, s) em s = 1, para toda curva elíptica E sobre ℚ. É a igualdade de postos da conjectura, um dos problemas do Millennium. O próprio paper diz: "We do not determine c_r_alg in general", ou seja, o coeficiente líder fica em aberto.

O enunciado formal que a OpenAI provou em Lean não foi escrito pela OpenAI. O arquivo de desafio BSD.lean é o do [Formal Conjectures](https://github.com/google-deepmind/formal-conjectures), do Google DeepMind, com o resto retirado, e o enunciado do weakBSD é, palavra por palavra, o do projeto do DeepMind. Andrew Sutherland, do MIT, checou os exports contra seis desafios e [as 48 checagens passaram](https://math.mit.edu/~drew/openai-bsd/).

## Sumário Executivo

A OpenAI alega a igualdade de postos para toda curva elíptica sobre ℚ, e não a conjectura BSD inteira: o coeficiente líder fica em aberto sobre ℚ, segundo o próprio repositório. A leva tem quatro manuscritos, com 896, 606, 988 e 79 páginas. O alvo formal da checagem independente é o enunciado do weakBSD do Formal Conjectures do DeepMind, comparado por texto-fonte e não compilado. Sutherland checou seis desafios em Lean, cinco do repositório e um extraído da prova BSD, com oito checagens cada: 48 de 48 passaram. As checagens conferem que os exports são ambientes Lean válidos e que os teoremas têm o enunciado dos desafios. Nenhuma delas é revisão por pares, e nenhuma lê o argumento dos manuscritos.

## O que a OpenAI alega

O [PR #10](https://github.com/openai/math/pull/10), "Add December 19 mathematics manuscripts and Lean formalizations", foi mergeado em 20/12 às 01:19:36 UTC, no commit 25d68c071b4859f800ddbe07a3d51f37830104d2. Os quatro manuscritos são de 19/12/2026:

- "On the Birch and Swinnerton-Dyer Conjecture for elliptic curves over ℚ", 896 páginas. Abstract: "We prove that for every elliptic curve E/Q the rank of E(Q) equals the order of vanishing of L(E, s) at 1." O texto também diz "This is Wiles's formulation of the Millennium Prize Problem" e "We do not determine c_r_alg in general".
- "Finiteness of Tate–Shafarevich groups of abelian varieties over number fields", 606 páginas. Abstract: "We prove that for every abelian variety over a number field, the Tate–Shafarevich group is finite."
- "The Riemann hypothesis for elliptic curves over ℚ and their symmetric powers", 988 páginas. Abstract: "For every elliptic curve E over Q and every integer m ≥ 1, we prove that all zeros of the completed L-function of Sym^m E have real part (m+1)/2."
- "The Tate conjecture for divisors in positive characteristic", 79 páginas. O abstract também deriva a fórmula BSD completa e a finitude de Sha para variedades abelianas sobre corpos de funções globais.

A entrada de 19/12 no histórico do repositório repete a ressalva: "The rank result over ℚ leaves the leading coefficient undetermined in general." Ela cita um artigo anterior, de 7/10, que dá a fórmula completa em coranks de Selmer zero e um.

## O alvo formal é o do DeepMind

A página de Sutherland diz que o enunciado é "word for word" o do teorema `WeierstrassCurve.Affine.Rat.weakBSD` em `FormalConjectures/Millennium/BSD.lean`, do Formal Conjectures, no commit `6d4b1f31`, a última mudança naquele arquivo, de 15/12/2026. O arquivo de desafio da OpenAI é o do Formal Conjectures — "This file was modified" — com o resto retirado (a conjectura forte, lemas de API, atributos) e uma definição copiada, para importar só o Mathlib. A comparação foi feita por texto-fonte; os arquivos do Formal Conjectures não foram compilados, porque importam bibliotecas próprias.

O weakBSD formalizado é: para toda curva elíptica E sobre ℚ, existe uma continuação meromorfa L da L-série cuja ordem em s = 1 é o posto de E(ℚ). A página de Sutherland chama o enunciado de "the weak Birch and Swinnerton-Dyer conjecture over ℚ, a Clay Millennium Prize Problem".

## As 48 checagens e o que elas conferem

Cada um dos seis desafios rodou em máquina própria, uma instância AWS nova, em rede própria, que nunca recebeu as fontes das provas. Foram oito checagens por desafio: a exportação do próprio desafio, o comparator, os dois `--compare` (con-leche e con-ron) e quatro kernels (Lean paranoid, nanoda, con-leche e con-ron).

As versões não são uma só. O desafio e os exports foram construídos com Lean v4.34.1 e Mathlib na tag v4.34.1. O comparator rodou em Lean v4.36.0, o `--compare` em v4.37.0-rc2 e os quatro kernels em v4.36.0, porque o Lean v4.34.1 não tem comparator nem kernel que leia exports. Os únicos axiomas aceitos foram propext, Classical.choice e Quot.sound.

A solução BSD, com a RH elíptica dentro, tem 14.694 módulos e 2.088.968 linhas. Os seis desafios juntos somam 19.775 módulos e 2.937.788 linhas. O export do BSD tem 9,33 GB descomprimido.

A página resume o que isso vale: "An export is untrusted data: nothing about how it was made matters, because a kernel rechecks every declaration in it from scratch, and comparator checks that each theorem has exactly the statement of the challenge, built independently from the challenge file, and uses no other axioms." E fecha com o limite: "A kernel checks that the export is a valid Lean environment; it does not say what the theorems state."

## O que o escopo cobre e o que deixa fora

O documento de escopo da família 386, [lean/docs/386.md](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/lean/docs/386.md), lista o que foi formalizado:

- a igualdade de postos para toda curva elíptica sobre ℚ;
- a finitude de Sha para toda variedade abeliana sobre corpo de números e, para cada primo p, a igualdade entre o corank de Selmer p-primário e o posto de Mordell–Weil;
- a RH elíptica (m = 1), provada "as part of the rank argument";
- sobre corpos de funções globais, a fórmula BSD completa para toda variedade abeliana, com o coeficiente líder no valor previsto;
- a conjectura de Tate para divisores em esquemas projetivos suaves de dimensão no máximo dois sobre corpo finito, com coeficientes Q_ℓ e Z_ℓ.

Fica de fora:

- a extensão da RH a potências simétricas superiores: "The third paper's extension to higher symmetric powers is not part of this formalization.";
- a extensão da conjectura de Tate a variedades suaves próprias de dimensão arbitrária, "outside this scope".

Para a alegação central sobre ℚ, a do posto e da L-série, o escopo cobre a igualdade de postos e a RH elíptica. O coeficiente líder não aparece.

## O que mudou desde a leva do Beal

A leva de 14/12 (família 385, Beal) tinha quatro manuscritos também, mas os números eram outros. O README dizia 752 manuscritos e 380 famílias; hoje diz 756 e 381. A solução Lean de Beal tinha 925 módulos e 176.218 linhas; a de BSD tem 14.694 e 2.088.968. A página de Sutherland de 15/12 cobria dois alvos; a de 20/12 cobre seis desafios e 48 checagens. E a ressalva de então dizia: "The statements checked are those in OpenAI's challenge files; whether they say what the papers claim is a separate question, not settled by these checks."

## O que o repositório diz de si

O README se descreve como uma coleção de "mathematical manuscripts and supporting proof artifacts produced by an unnamed internal OpenAI model". São 756 manuscritos em 381 famílias, com "~42% top-line results formalized". O texto avisa que "some of the unformalized results could have issues" e classifica o material como "a form of raw research data, rather than polished academic papers". Em média, cada resultado usou três horas de ChatGPT Pro, e o modelo recebeu cerca de 4.000 problemas. O histórico registra que, em 7/10/2026, um erro de sinal invalidou um argumento e três manuscritos foram retirados.

## O que o Clay pede

A [página da conjectura no Clay](https://www.claymath.org/millennium/birch-and-swinnerton-dyer-conjecture/) ainda marca o problema como "Unsolved". As [regras do Millennium Prize](https://www.claymath.org/millennium-problems/rules/) exigem três condições antes de considerar uma solução: publicação em "Qualifying Outlet", pelo menos dois anos desde a publicação e "general acceptance in the global mathematics community". As regras dizem também que "CMI does not accept direct submission of proposed solutions." Nenhuma das fontes diz que os manuscritos saíram em revista qualificada.

## O que eu tiro disso

O trabalho que a OpenAI fez e que dá para checar sem confiar em ninguém é o termo de prova. O enunciado já existia, escrito pelo DeepMind no Formal Conjectures; o que a OpenAI acrescentou foi um export de 9,33 GB que um kernel recheca declaração por declaração e que o comparator liga ao enunciado do desafio. Isso é uma contribuição verificável, e é diferente de "a conjectura foi provada".

A outra metade da fórmula é o coeficiente líder, e o repositório o declara fora do resultado sobre ℚ. Quem escrever que a BSD inteira foi demonstrada precisa dizer qual parte. Eu não usaria "provada" sem essa ressalva na mesma frase.

## O que fica de fora

- Revisão por pares: nenhuma das fontes diz que os manuscritos passaram por revista.
- Revisão de matemático de fora: até a data deste texto não encontrei nenhuma pública.
- A RH para potências simétricas: não está formalizada, segundo o escopo.
- O coeficiente líder sobre ℚ: o repositório o declara fora do resultado.
- A correspondência entre o enunciado formal e o que o paper afirma: comparada por texto-fonte, não compilada, e nenhuma das fontes a revisa.

## Conclusões

Quem for citar isso deve citar o que a fonte sustenta: quatro manuscritos mergeados em openai/math, a igualdade de postos sobre ℚ, o coeficiente líder em aberto, e 48 checagens de exports contra seis desafios Lean, um deles com o enunciado do Formal Conjectures. Não cite a conjectura como resolvida: as regras do Clay exigem revista, dois anos e aceitação, e nenhuma dessas condições aparece nas fontes. Para conferir por conta própria, o caminho é o BSD.lean do desafio e o arquivo do Formal Conjectures.

## 📎 Fonte Original

- Repositório: https://github.com/openai/math
- PR #10: https://github.com/openai/math/pull/10
- Escopo da família 386 (lean/docs/386.md, commit 25d68c071b4859f800ddbe07a3d51f37830104d2): https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/lean/docs/386.md
- Página de Andrew Sutherland (MIT): https://math.mit.edu/~drew/openai-bsd/
- Formal Conjectures (DeepMind): https://github.com/google-deepmind/formal-conjectures
- Clay, conjectura de BSD: https://www.claymath.org/millennium/birch-and-swinnerton-dyer-conjecture/
- Clay, regras do Millennium Prize: https://www.claymath.org/millennium-problems/rules/

<div class="persona" data-audio="/audio/openai-math-bsd-rank-conjecture-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Nadine">
    <img src="/personas/nadine.webp" alt="Retrato de Nadine, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Nadine</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min 19: Nadine discorda do foco: o gargalo não é verificação, é leitura, e o que ela quer ver medido é o coeficiente líder formalizado, uma leitura pública do argumento por matemático de fora e quantos manuscritos sem formalização alguém já revisou. Não é a narração do texto.</small></p>
