---
title: "O merge saiu verde sem construir nada: as 541 páginas esperaram um disparo manual"
description: "Dois runs verdes no merge dos papers da Anthropic, com o job de verificação pulado. A checagem manual começou 25 min depois e levou 2h36."
pubDatetime: 2026-12-02T10:00:00Z
author: Vinicius Costa
tags: [ia, verificação, agentes, ci]
---

## Sumário Executivo

Em 30/11/2026 a Anthropic publicou quatro papers de criptografia pós-quântica, com 541 páginas, na pasta `lattices/` do repositório `anthropics/formal-math`. O README da pasta diz, em duas linhas, que os resultados foram descobertos por um modelo Claude de pesquisa interno e que a formalização em Lean foi escrita por modelos de IA.

É a matemática por baixo de ML-KEM e ML-DSA, os dois padrões que o NIST finalizou em 2024 para a criptografia pós-quântica — o ML-KEM já é o que navegador e OpenSSH negociam, muitas vezes no híbrido X25519MLKEM768. O barulho veio de um ataque quântico que, segundo o parecer do CIRG, exige muito mais computação do que os melhores ataques conhecidos contra esses padrões como estão hoje. Esse é o contexto. O eixo deste texto é outro: o pipeline que deveria checar a matemática.

Os dois runs de CI daquele merge ficaram verdes e não construíram nada. Nos dois, o job de verificação aparece com conclusão `skipped` e a lista de projetos selecionados veio vazia. A checagem real rodou num disparo manual, 25 minutos depois do merge, e o último job terminou às 01:48 UTC — 3h01 depois do merge.

## O que foi publicado

Os quatro papers têm 283, 114, 95 e 49 páginas, nesta ordem: "Galactic quasi-polynomial quantum algorithms for integral and module lattices", "Approximate search SVP reduces to SIS and SIVP and, quantumly, to LWE and GapSVP", "A converse of the dual attack, and a quantum equivalence of SIVP and LWE at small noise rates" e "Public-key encryption from GapSVP within Õ(n), classically: an adaptive reduction to decision LWE in dimension kn with exponential modulus".

Um grupo de 21 criptógrafos, o CIRG, recebeu os rascunhos em 16/11 e publicou um parecer inicial no dia do lançamento. O parecer chama o ataque de "galactic" e diz que ele exige muito mais computação do que os melhores ataques conhecidos contra os padrões NIST como estão.

## Como o repositório define "passar"

O README raiz fixa a condição. Um projeto passa quando o `lake build` termina com sucesso na toolchain fixada, sem `sorry` fora dos arquivos de enunciado confiáveis. Também precisa que a checagem de aceitação do registro Palomar imprima "Your solution is okay!" para cada configuração do comparador que o projeto declara. Essa checagem usa o `leanprover/comparator`, o `lean4export` compatível, o kernel `nanoda`, escrito de forma independente, e um sandbox `landrun`.

Em `lattices/`, o mesmo README traz duas informações que mudam a leitura. O projeto não é submetido ao Palomar por enquanto e não tem `formalization.yaml`. E o CI o verifica só em execução manual (`workflow_dispatch`, projects = lattices), com pins próprios.

Sobre o escopo: 132 teoremas principais comparecem ao Comparator, mais 190 afirmações intermediárias, observações e formas detalhadas, e 63 teoremas sobre a máquina em `Challenge/Machine.lean`, que define P, BPP, PSPACE e BQP. O README diz: "They assume no conjecture and no published theorem: the cited results that the proofs use are formalized as well, with their proofs."

## O que os dois runs fizeram

O run do PR da branch `lattice-papers` começou às 22:42:27. O job "detect changed projects" ficou verde em 5 segundos. O job "verify" ficou com conclusão `skipped`.

Às 22:47:28 o PR #66 foi mergeado. Às 22:47:33 rodou o run do push na `main`, com o mesmo resultado: detect verde, verify `skipped`. Trecho do log desse run, sem os prefixos do runner:

```text
projects in repository: 3sum-apsp eth lattices vp-vnp zeta23
changed top-level entries in db8472ee...487d5598: .github README.md lattices
##[notice]lattices is verified by manual runs only (workflow_dispatch, projects = lattices)
selected projects: []
jobs: []
```

O run viu cinco projetos no repositório e mudança em três entradas de topo. Selecionou zero, e a matriz de jobs saiu vazia: nenhum build foi disparado. O próprio log diz o motivo — `lattices` só roda manualmente.

Isso está configurado. O arquivo `.github/pins/lattices.env` tem `MANUAL_ONLY=1` e `SPLIT_JOBS=1`, com o comentário: "The check takes three to four hours, so pull requests and pushes do not run it." É o único arquivo do diretório `.github/pins/`. Os projetos anteriores — zeta23 (07/08), 3sum-apsp (06/10), eth (27/10, creditado a Claude) e vp-vnp (23/11, creditado a Claude) — não têm pin próprio.

## O disparo manual

O disparo manual começou às 23:12:22, 24 minutos e 54 segundos depois do merge. Quatro jobs rodaram a partir de 23:12:35, todos com conclusão `success`:

- `lattices-build`: fim às 01:48:37
- `lattices-comparator-paper1`: fim às 01:44:37
- `lattices-comparator-papers2to4`: fim às 00:54:43
- `lattices-comparator-machine`: fim às 23:22:44

As durações são a diferença entre esses carimbos e o início de 23:12:35: 2h36 no job mais longo, 10 minutos no comparador da máquina. O comentário do pin fala em três a quatro horas; o relógio do Actions concorda.

Aqui vale a precisão que o verde esconde. Os quatro jobs terminaram com sucesso, e o comparador rodou com os pins próprios do projeto — Comparator v4.34.0, nanoda 0.4.32. Mas o projeto não cumpre a definição de "passar" do README raiz, porque essa definição termina na aceitação do registro Palomar, e `lattices/` não foi submetido: "not submitted to Palomar for now", sem `formalization.yaml`. O que passou foi a checagem, no mesmo maquinário e nos pins do projeto. O selo do registro não existe.

```mermaid
sequenceDiagram
    participant M as Merge PR 66
    participant C as CI na main
    participant D as Disparo manual
    participant J as Jobs lattices
    M->>C: 22:47 push na main
    C-->>M: 22:48 run verde, verify skipped, jobs vazio
    D->>J: 23:12 dispatch
    J-->>D: 23:22 comparator machine verde
    J-->>D: 00:54 comparator papers2to4 verde
    J-->>D: 01:44 comparator paper1 verde
    J-->>D: 01:48 build verde, fim
```

## O que o departures cobra

O arquivo `lattices/docs/departures.md` lista onde o Lean se afasta do paper. Ele é o que impede a checagem de virar um verde sem endereço. Estes são os trechos centrais:

```text
Time. The statements count steps of the machine in CryptoDefs/. Paper 1 counts bit operations and gates
Cited subroutines. Where a paper cites a task without an algorithm (Hermite normal forms, roots of polynomials, sampling from random bits), the programs use a method of ours.
Inputs. Real numbers are rationals or finitely many digits.
Constants. Each statement has its own constants where the text shares one. "Sufficiently large" has explicit values, some very large, in the explicit programs.
Not formalized: Remark 25.20 of paper 1 (open questions) and Remark 6.4 of paper 4 (a heuristic); outlines of proofs and comparisons with the literature.
```

Tempo é contado em passos da máquina, e o paper 1 conta operações sobre bits e portas. Subrotinas que o paper só cita, como formas normais de Hermite, raízes de polinômios e amostragem a partir de bits aleatórios, são trocadas por um método do próprio projeto. Reais viram racionais ou número finito de dígitos. As constantes de "suficientemente grande" ganham valores explícitos, alguns muito grandes. Ficam fora a questão em aberto do paper 1 e uma heurística do paper 4.

O que os 132 teoremas confirmam é o enunciado formalizado, com essas diferenças. Não é o texto do paper, letra por letra.

## O que eu tiro disso

Duas leituras, e nenhuma pede alarme.

A primeira: um portão de 3 a 4 horas não cabe em todo PR. O próprio pin diz isso. Por isso ganhou uma escotilha, o disparo manual, e a escotilha foi usada justamente no lote de quatro papers e 541 páginas.

A segunda: o verde vale para o que o run cobriu, e aqui a cobertura foi zero projeto. Quem olha o status do merge vê o CI passando; não vê que a matriz de jobs saiu vazia. A diferença entre "checado" e "verde" não está no ícone, está no log.

## Conclusões

O status verde de um merge não atesta o conteúdo dele. Atesta o que o workflow decidiu olhar — e neste repositório a decisão está escrita num arquivo de pin, com o custo ao lado: três a quatro horas.

A pergunta que sobra não é se o check é bom. É o critério para um projeto sair do manual: enquanto `lattices/` não for submetido ao Palomar, o maior lote que o repositório já recebeu é também o único sem o selo que o próprio README exige.

## 📎 Fonte Original

- Repositório, pasta lattices (README, papers, `docs/departures.md`): https://github.com/anthropics/formal-math/tree/main/lattices
- README raiz, com a definição de "passar": https://github.com/anthropics/formal-math/blob/main/README.md
- Pin do lattices: https://github.com/anthropics/formal-math/blob/main/.github/pins/lattices.env
- Runs de 30/11 — PR, push na main e disparo manual: https://github.com/anthropics/formal-math/actions
- CIRG, parecer inicial de 30/11: https://cirg.org/statements/1/
- FAQ da Tenable sobre os papers (corrobora o uso do híbrido X25519MLKEM768): https://www.tenable.com/blog/anthropics-lattice-cryptography-papers-what-they-mean-for-post-quantum-security

<div class="persona" data-audio="/audio/ci-verde-sem-verificar-lattice-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Helena">
    <img src="/personas/helena.webp" alt="Retrato de Helena, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Helena</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 1 min 56: Helena lê o log do merge e cobra prazo para a exceção manual. Não é a narração do texto.</small></p>
