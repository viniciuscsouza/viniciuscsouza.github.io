---
title: "A segunda alínea do AUP: técnicas novas para a matemática de que a criptografia depende"
author: Vinicius Costa
pubDatetime: 2026-12-10T10:00:00Z
featured: false
draft: false
tags:
  - seguranca
  - politica
  - modelos
description: 'O AUP de 8 de dezembro proíbe técnicas novas para resolver a matemática de que a criptografia depende, e a Anthropic admite que o filtro pode barrar teoria dos números.'
---

Em 8 de dezembro, a Anthropic colocou no ar [uma atualização de política](https://claude.com/changelog/cyber-safeguards-cryptanalysis) e ligou guardrails novos de segurança cibernética no Opus 5.5, no Fable 5.2 e no Mythos 5.2. O anúncio tem uma frase só para a regra nova: proíbe usar Claude para "desenvolver métodos novos ou melhorados para quebrar criptografia amplamente usada, ou para resolver os problemas matemáticos dos quais sua segurança depende". A primeira metade é a que todo mundo entendeu. A segunda vai além do ataque: fala de resolver o problema matemático de base.

É essa segunda metade que muda a vida de quem pesquisa, e é a própria Anthropic que a coloca como resposta a "capacidades matemáticas aceleradas".

## Sumário Executivo

O texto da política é mais estreito que o filtro que a aplica. A Usage Policy diz que não proíbe projetar esquemas criptográficos novos. A página de changelog, do mesmo dia, avisa que os guardrails "podem bloquear trabalho não violador, incluindo o projeto de criptografia nova e pesquisa matemática que se sobrepõe a ela, como teoria dos números e teoria da complexidade computacional". A estimativa que a Anthropic publica, de afetar menos de 0,006% das sessões no Opus, é uma fatia do volume total de uso, e não diz qual é a taxa de recusa dentro do trabalho que a regra afirma não querer proibir.

## As duas alíneas, separadas

A [Usage Policy](https://www.anthropic.com/legal/aup), com efeito em 8 de dezembro, abre a seção "Do Not Develop Cryptographic Attacks" com duas proibições. A primeira é sobre "desenvolver métodos novos ou melhorados para quebrar criptografia amplamente usada implantada em sistemas do mundo real, incluindo esquemas legados ou obsoletos". A segunda é sobre "desenvolver técnicas novas ou melhoradas para resolver os problemas matemáticos dos quais a criptografia amplamente implantada depende para sua segurança".

A diferença entre as duas é a diferença entre conduta e capacidade. A primeira exige um alvo: quebrar alguma coisa que está no ar. A segunda não exige alvo nenhum, só o desenvolvimento de uma técnica sobre o problema matemático de base. Trabalho que produz essa técnica e não toca em sistema algum cabe na segunda alínea e não cabe na primeira.

A ressalva da mesma seção confirma o recorte, no papel: a seção "não proíbe aprender, ensinar ou explicar trabalho publicado, usar ou implementar criptografia, projetar novos esquemas criptográficos, ou pesquisa matemática não relacionada, desde que essas atividades não sejam usadas para os fins proibidos acima".

## Onde o filtro é mais largo que a regra

O problema é que a política não é o que roda no produto. O changelog descreve o que a Anthropic espera do classificador: "os guardrails podem bloquear trabalho não violador, incluindo o projeto de criptografia nova e pesquisa matemática que se sobrepõe a ela, como teoria dos números e teoria da complexidade computacional. Eles também podem sinalizar trabalho permitido por engano."

As duas frases, postas lado a lado, mostram onde está a distância. A permissão do AUP é condicionada ao propósito: projetar esquemas novos vale desde que a atividade não sirva aos fins proibidos. O changelog usa uma palavra mais forte para descrever o que o filtro barra: "trabalho não violador". Ou seja, a própria Anthropic classifica como não violador parte do que o filtro vai bloquear. A política permite; o filtro barra mesmo assim; e o erro é reconhecido no anúncio, com a expressão "por engano".

O caminho de correção nomeado para o falso positivo é `/feedback` no Claude Code. A página não descreve revisão, prazo nem instância de recurso para quem foi bloqueado. E o Cyber Verification Program, que o AUP apresenta como a via para pedir "acesso ajustado" a trabalho coberto pelos guardrails de segurança, não abre exceção aqui: o changelog diz que os guardrails "se aplicam a todos os clientes, incluindo os do Cyber Verification Program".

## O que a estimativa de 0,006% mede

A Anthropic escreve que os guardrails "devem afetar menos de 0,006% das sessões no Opus". Três qualificadores importam. É expectativa, não medição: o verbo é "expected". É sessão, não requisição nem pesquisador. E o denominador é o Opus, embora os guardrails estejam ligados em três modelos.

Para quem lê o número como "o bloqueio é raro", falta a metade que decide a questão. A pergunta de um pesquisador não é qual fração de todo o tráfego do Opus é afetada; é com que frequência uma pergunta legítima da área dele recebe recusa. Se a distribuição não for uniforme, e não há por que supor que seja, afetar menos de 0,006% do total convive com taxa alta em um domínio pequeno. A página não informa janela de medição, base de sessões nem recorte por classe de uso, então a estimativa não permite calcular essa taxa. Ela descreve o impacto esperado sobre o volume agregado, não o que o filtro barra do trabalho que diz cobrir.

## O que a regra deixa de fora

A lista de exclusões é a parte que um engenheiro de segurança testa primeiro, porque é ali que o filtro encontra o trabalho do dia a dia. Não é para restringir "adicionar criptografia a um app, desenvolver algoritmos quânticos não criptográficos, ou encontrar bugs em código de criptografia", e o cliente deve continuar podendo "consertar falhas como cipher suites obsoletas ou seeds aleatórias fracas, e atualizar código para seguir as boas práticas atuais".

A lista cobre o trabalho comum. O caso que sobra é o da transição para pós-quântico, que a NSA pediu em 2 de dezembro que fosse imediata. Transição é feita de avaliar propostas, comparar parâmetros e medir margem de segurança de esquema novo, e é exatamente o trecho em que "pesquisa matemática que se sobrepõe" vira "trabalho não violador bloqueado". A política permite projetar e avaliar; o filtro pode parar a avaliação antes de ela virar resultado.

## O que se ouve de fora

Paul Grubbs, que pesquisa criptografia na Universidade de Michigan, publicou no mesmo 8 de dezembro [um ensaio contra as restrições](https://web.eecs.umich.edu/~paulgrub/essay.html). Ele relata colegas cujos pedidos de pesquisa acadêmica comum passaram a ser recusados, em alguns casos por trabalho que os mesmos modelos aceitavam semanas antes. E situa a decisão numa sequência que não é só da Anthropic: segundo ele, o Financial Times noticiou em 4 de dezembro que a NSA pediu aos laboratórios de fronteira uma pausa nas investigações criptográficas, com o trabalho confinado a times pequenos cooperando com a agência, e a Reuters noticiou que a NSA avaliava clearances e acesso privilegiado às descobertas. Isso é reportagem, não comunicado das empresas, e a distinção importa.

O argumento dele é de consequência, e o trecho mais concreto é o da indústria: tirar essas ferramentas de quem precisa entender o resultado criptanalítico, identificar sistema vulnerável e desenhar a substituição segura, no momento em que elas são mais necessárias, seria um tiro no próprio pé. Não é preciso concordar com a conclusão dele para reconhecer o fato que a sustenta, que é o mesmo que o changelog admite em uma frase: o filtro vai errar para o lado do bloqueio.

## O que eu tiro disso

Política escrita sobre capacidade, e não sobre conduta, sempre precisa de uma lista de dano colateral. A Anthropic escreveu a lista, e a lista tem nome de disciplina: teoria dos números, complexidade computacional. Quando o único caminho nomeado para o falso positivo é um comando de feedback, o custo do erro fica com quem foi bloqueado, e o benefício da dúvida fica com o filtro.

Para quem constrói, sobram três coisas práticas. Não tratar a política como contrato de disponibilidade, porque o que o AUP permite e o que o produto entrega divergem, e a divergência está documentada pelo fornecedor. Instrumentar a recusa: se o seu fluxo depende de um modelo de fronteira para trabalho de criptografia, conte quantas requisições voltam sem resposta útil e guarde o texto do pedido, porque esse número descreve o seu caso e não sai de uma taxa agregada. E ter plano B para o trecho crítico, seja um modelo aberto rodando local, seja um fornecedor que não aplique o mesmo filtro.

## Conclusões

A ampliação de escopo é real e está assumida no texto: a regra cobre os problemas matemáticos de que a criptografia depende, não só os ataques a esquemas implantados, e a empresa nomeia teoria dos números e complexidade computacional como dano colateral esperado.

O que falta para julgar a política não é uma opinião sobre a intenção, é um número: a taxa de recusa dentro do trabalho que ela diz não querer proibir. Enquanto esse número não existe, o que se pode medir é o seu, na sua própria conta. Pegue a pergunta de pesquisa mais inocente que você tem e faça. Se ela voltar sem resposta, você já sabe qual é o denominador que importa para o seu trabalho, e ele não está na página do anúncio.

## 📎 Fonte Original

- Anthropic, ["Updates to our Usage Policy and cyber safeguards for cryptanalysis"](https://claude.com/changelog/cyber-safeguards-cryptanalysis), 8 de dezembro de 2026.
- Anthropic, [Usage Policy](https://www.anthropic.com/legal/aup), seção "Do Not Develop Cryptographic Attacks", com efeito em 8 de dezembro de 2026.
- Paul Grubbs, ["Un cri de cœur chiffré: why restricting LLM usage for cryptography research is bad"](https://web.eecs.umich.edu/~paulgrub/essay.html), 8 de dezembro de 2026.

<div class="persona" data-audio="/audio/criptanalise-a-segunda-alinea-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Helena">
    <img src="/personas/helena.webp" alt="Retrato de Helena, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Helena</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 1 min 37: A Helena cobra a taxa de falso positivo por área e diz que aceita a regra no dia em que ela for publicada. Não é a narração do texto.</small></p>
