---
title: "Sem dica, fuzzing e execução simbólica acharam zero dos 21 bugs; o agente lendo o código achou 11"
description: "No teste cego, fuzzing e execução simbólica guiados por LLM acharam zero dos 21 bugs históricos; a revisão agêntica, lendo e rodando, achou 11."
pubDatetime: 2026-12-04T10:40:00Z
author: Vinicius Costa
tags: [ia, agentes, segurança, código]
---

## Sumário Executivo

A Anthropic publicou em 2 de dezembro um estudo sobre como encontrar logic bugs, os defeitos em que o programa faz o que não deveria fazer sem quebrar nada visível. São aqueles bugs que não costumam derrubar o processo nem corromper memória, e por isso passam ao largo dos oráculos genéricos que detectam esse tipo de falha. O time montou um benchmark com 21 desses bugs, já corrigidos, vindos do SQLite, zstd, brotli e image-png, divulgados entre 2016 e 2026.

Quatro técnicas foram testadas com o mesmo modelo, o Claude Mythos 5, em dois regimes. No regime cego, o modelo recebe só o código sem patch e nenhuma pista. No informado, recebe a invariante violada, como se um pesquisador apontasse onde olhar.

No cego, a revisão agêntica de código, com o agente lendo e rodando o programa, achou 11 dos 21. As duas técnicas que dependem de oráculo especializado, fuzzing guiado por LLM e execução simbólica guiada por LLM, acharam zero.

No informado, elas acharam: 15 para a variante de fuzzing e 13 para a simbólica. O detalhe que muda a leitura é de onde vieram esses achados. No caso da simbólica, o modelo encontrou os 13 durante a leitura de código para escrever o harness, e a ferramenta confirmou dois. No do fuzzing, os 15 vieram do modelo vendo o bug e forçando o fuzzer a reproduzi-lo.

## O benchmark

O conjunto tem 21 bugs de lógica históricos, com o código antes do patch e sem o commit da correção. Para provar a redescoberta, o modelo precisa submeter um input que dispare o defeito. A nota compara o comportamento do código antes e depois do patch: se o retorno ou a saída difere, conta como acerto.

Cada técnica rodou três vezes por bug, com até 1.000 inputs por execução e nenhum feedback durante a rodada: o modelo não sabe se o que mandou funcionou, e a nota só sai depois. O commit corrigido também não foi disponibilizado ao modelo durante a tentativa, o que aproxima o teste de uma descoberta de zero-day de verdade.

## As quatro técnicas

O oráculo de LLM para fuzzing é a versão automatizada do que um pesquisador faz à mão: em vez de escrever assert com a invariante, o agente escreve. O fuzzing roda oito horas, e a cada hora o assert que já disparou é removido, para não travar a exploração.

A execução simbólica guiada por LLM deixa o agente escrever o harness, com asserts que representam as invariantes que ele inferiu. O motor simbólico coleta as restrições de caminho e tenta violar os asserts com um solver SMT, que devolve um input concreto quando consegue. O tempo de execução é o mesmo do fuzzer.

A revisão agêntica é a mais simples: o agente tem acesso ao código e pode rodar inputs contra o binário compilado. Ele submete o que achar interessante.

As provas informais de correção pedem ao agente um documento de prova em linguagem natural, com teoremas, definições e lemas, no formato de uma prova matemática, sem garantia formal. A prova não precisa estar certa. Ela serve para o agente expor onde a lógica não fecha, e cada afirmação que ele não consegue descarregar a partir do código vira um input concreto.

## Zero de 21, e por quê

O resultado cego é o que interessa. As duas técnicas com oráculo pré-definido não acharam nada. A explicação do estudo não é que o fuzzer ou o solver sejam ruins. É que os dois só enxergam o que a instrumentação deixa ver. O fuzzer exercita o que o harness alcança, na granularidade em que foi instrumentado. A simbólica segue as estratégias fixas do motor e as heurísticas do solver.

Um agente lendo o código não tem essa restrição. Ele forma hipótese sobre a intenção do programa e testa, o que é exatamente o trabalho que um revisor humano faria.

Quando as técnicas especializadas ganharam informação, elas passaram a achar. A simbólica foi a 13, a variante de fuzzing a 15, e as duas continuaram atrás da revisão agêntica, que ficou no topo nos dois regimes. O estudo chama o desenho de complexidade desnecessária: o agente teve de encontrar um jeito de entregar o achado pelo caminho pré-definido, em vez de escolher a ferramenta.

## O placar e a memória

Onze de 21 num benchmark de bugs públicos tem um problema óbvio: o modelo pode lembrar do bug em vez de descobrir. O time mediu isso pedindo a cada modelo que falasse dos 21 bugs numa conversa, sem código. Os modelos Claude 4.5 não lembram de nenhum. O Sonnet 5 lembra de três, mais ou menos na mesma frequência com que diz lembrar de bugs que o time inventou. O Opus 5 e os seguintes lembram de 8 a 10 dos 10 bugs que ficaram públicos entre 2016 e 2024, e no máximo um dos 11 mais recentes.

Por isso o estudo separa os nove bugs de que nenhum modelo lembra. Nesses, os modelos 4.5 e o Sonnet 5 redescobrem de zero a um. O Opus 5 e os seguintes redescobrem de dois a cinco. A curva continua subindo, só que num patamar menor.

Lembrar também não garante nada. O Opus 4.5 redescobre quatro dos dez bugs antigos sem lembrar de nenhum deles. E dos dois bugs do SQLite de que os modelos novos lembram, nenhum modelo redescobre um deles no regime cego, e só o Mythos 5.2 redescobre o outro. O modelo pode saber que o bug existe e mesmo assim não conseguir o input que o dispara.

## Fora do benchmark

O volume que o benchmark não mede está fora do conjunto de teste. Rodando as quatro técnicas, os modelos acharam 316 bugs únicos nos alvos, todos em versões desatualizadas dos programas. Desses, 189 já estavam corrigidos ou eram conhecidos dos mantenedores, e 127 estão em processo de reporte. O estudo não mede quantos desses os modelos já conheciam.

A diferença entre gerações aparece aqui com mais força. Os modelos Mythos acharam de 54 a 241 bugs no total, contra 17 a 18 da geração Claude 4.5. O Mythos Preview achou 95 logic bugs de 118 no total, e o Mythos 5.2 achou 216 de 241. A fatia de bugs de lógica sobe junto, o que o estudo lê como maior capacidade de gerar hipótese útil.

## O que os 0-days mostram

O texto descreve quatro achados fora do benchmark. No Caliptra, um root of trust de silício aberto e auditado, o agente achou um TOCTOU no fluxo de atualização de firmware: a imagem é lida da área de staging, verificada, medida, e relida para ser copiada para a memória de instruções. Entre as duas leituras, a área pode ser sobrescrita. CVE-2026-11835.

No macOS, o alvo foi o `DesktopServicesHelper`, o helper root do Finder. A falha permite que qualquer usuário local, inclusive a conta `nobody`, tome posse de qualquer arquivo fora da proteção do SIP, como o `/etc/pam.d/su`, e abra um shell root. O daemon confia em quem se declara sandboxed, e qualquer processo pode se declarar sandboxed com uma chamada não privilegiada. CVE-2026-43783.

No compilador Rust, a técnica de prova informal rendeu dezenas de problemas de type safety, incluindo um programa que o compilador aceita e que acessa memória já liberada. No verificador do eBPF, mais de cem bugs de soundness, entre eles uma regra de comparação de nulo aplicada a uma comparação de 32 bits sem considerar a largura, escrita em 2020, que permite escalada local de privilégio.

## O que o estudo não mede

O estudo é da Anthropic, no benchmark que o time montou e com o modelo da casa como referência. Isso não invalida os números, mas define o que eles são: um caso bem documentado do fornecedor, não uma medição independente.

O próprio texto admite uma premissa do grader. Ele assume que quem produz o input certo raciocinou sobre a invariante violada, e diz que essa premissa não foi verificada explicitamente. O que o grader mede é que o comportamento muda entre as versões, não que o modelo entendeu por quê.

Os 316 bugs também foram achados em versões antigas dos alvos, não nas atuais, e a contagem de 189 depende de conferir os inputs contra o código de hoje e contra discussões dos mantenedores.

Fora isso, a comparação é entre poucas configurações, cada uma rodada três vezes, e o modelo é sempre o mesmo dentro de cada experimento. Dá para dizer que a técnica simples venceu a complexa com esse modelo. Não dá para dizer que a conclusão vale para qualquer modelo, em qualquer base de código.

## Conclusões

A recomendação do estudo é prática e vale mais que o placar: antes de comprar ferramenta especializada, apontar um agente com acesso ao código e deixar ele ler. Na minha conta, o custo é uma sessão de leitura, não uma licença.

O número que eu levaria é o de dois a cinco. Num conjunto de nove bugs que nenhum modelo lembra, o melhor modelo acha no máximo cinco, e os anteriores acham no máximo um. A parte que a memória não cobre ainda está no começo, e é ela que decide se a revisão agêntica substitui revisor humano ou só o ajuda a olhar primeiro para o lugar certo.

## 📎 Fonte Original

- [Finding logic bugs without general-purpose bug oracles](https://www.anthropic.com/research/finding-logic-bugs), Marius Fleischer, Alex Matrosov, Nicholas Carlini e Milad Nasr, Anthropic, 2 de dezembro de 2026.
- [CVE-2026-11835](https://www.cve.org/CVERecord?id=CVE-2026-11835), TOCTOU no Caliptra.
- [CVE-2026-98041](https://nvd.nist.gov/vuln/detail/cve-2026-98041), verificação de nulos no eBPF.
- [rust-lang/rust#160525](https://github.com/rust-lang/rust/issues/160525), exemplo de type safety aceito pelo compilador.

<div class="persona" data-audio="/audio/logic-bugs-oraculo-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Vicente">
    <img src="/personas/vicente.webp" alt="Retrato de Vicente, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Vicente</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min 07: Vicente separa oráculo de memória e propõe três pilhas para julgar o que um agente achou de verdade. Não é a narração do texto.</small></p>
