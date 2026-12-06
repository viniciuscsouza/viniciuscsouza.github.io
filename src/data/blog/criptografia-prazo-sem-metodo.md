---
author: Vinicius Costa
pubDatetime: 2026-12-06T10:00:00Z
title: "OpenAI e Anthropic antecipam migração para 2027 por falhas que ninguém de fora pode conferir"
description: "As duas empresas dizem ter achado falhas na matemática que protege a internet, retêm o método e adiantam a própria migração. O que dá para verificar."
tags: [criptografia, seguranca, agentes-de-ia, openai, anthropic]
---

## Sumário Executivo

Em 5 de dezembro, OpenAI e Anthropic publicaram uma declaração conjunta. Testando modelos que ainda não lançaram, pesquisadores das duas empresas encontraram, separadamente, falhas "in some of the cryptography that protects the internet". As falhas, segundo o texto, estão "in the underlying mathematics and have always existed". As empresas dizem ter reportado ao governo americano e estar antecipando a migração dos próprios sistemas "from several years out to the first half of 2027". O método e o cronograma exato da descoberta não serão publicados.

Três dias antes, a NSA já tinha orientado donos de sistemas de segurança nacional a acelerar a transição para criptografia pós-quântica. A CISA, no seu comunicado conjunto, declarou que os avanços recentes "do not present an immediate and widespread threat" à criptografia em uso.

Nenhum dos três documentos nomeia o algoritmo, o parâmetro ou a curva que caiu. Quem lê fica com um prazo, uma lista de inventário e a palavra das duas empresas. Este texto separa o que dá para conferir do que é declaração.

## O que a declaração diz, palavra por palavra

A página da [declaração conjunta](https://openai.com/index/joint-statement-recent-advances-cryptography/) está datada de 5 de dezembro de 2026. Ela é curta, e o que dá para extrair dela são quatro parágrafos.

O primeiro parágrafo faz três afirmações: as falhas foram achadas durante teste de modelos não lançados; são de matemática "that have always existed"; não afetam os padrões pós-quânticos do NIST. O segundo diz que as empresas reportaram o achado ao governo e passaram a consultá-lo sobre "what to disclose and when". O terceiro apoia a recomendação oficial de acelerar a migração pós-quântica, com uma ressalva: as falhas "are also unrelated to Anthropic's recent papers on lattice cryptography".

O quarto parágrafo tem a única informação com consequência prática:

> OpenAI and Anthropic are aggressively bringing forward the migration of our own systems from several years out to the first half of 2027 with critical systems finishing migration earlier.

E o penúltimo explica o que não virá:

> We have restricted access to these findings, tightened security around our most capable models, and are not publishing our methods or exact discovery timelines.

## Três documentos, dois riscos que não são o mesmo

A leitura apressada junta tudo numa ameaça só. Os documentos não dizem isso.

O risco que a NSA descreve na [nota de 2 de dezembro](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) é o de sempre: "Adversaries are already collecting encrypted information to decrypt once the capabilities become available". Isso é colher hoje para decifrar quando houver computador quântico, argumento com anos de estrada e nada a ver com o que as duas empresas acharam.

A descoberta da OpenAI e da Anthropic é outra coisa. O texto não usa a palavra "clássico", mas "have always existed" e a separação explícita dos padrões pós-quânticos apontam para uma falha na matemática dos esquemas em uso hoje, e não para a ameaça quântica que a NSA descreve. Como a descoberta foi feita, o documento não diz além de "while testing unreleased models". A recomendação de migrar para pós-quântica faz sentido nos dois casos porque as famílias de algoritmo são diferentes. A urgência, não.

## O aval de que não há ameaça "imediata e disseminada" veio de quem tem o achado

O [comunicado da CISA](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) tem a formulação mais citada do dia:

> Our current assessment, in consultation with these technology companies, is that recent SI advances do not present an immediate and widespread threat to that cryptography.

A parte que costuma ficar de fora é "in consultation with these technology companies". O parecer de que não há ameaça imediata é dado por quem tem o achado e decidiu não abrir o método. Isso não torna o parecer falso. Torna-o não independente, e um parecer sobre criptografia precisa ser lido sabendo de quem é.

O mesmo comunicado chama as empresas de "SI companies", abre com "Super Intelligence" e emenda na Executive Order 14412, assinada em junho. O vocabulário é do governo: a CISA define "SI" e a NSA fala em "Frontier SI companies".

## O prazo de 2027 é da infraestrutura deles

A frase que virou manchete, "first half of 2027", é sobre "our own systems". Não é recomendação para o seu servidor, não é data de padrão novo, não é prazo regulatório. É a data em que OpenAI e Anthropic pretendem terminar a migração interna, com os sistemas críticos antes disso.

Para terceiros, o que a declaração oferece é um apontamento: "taking the steps the NSA has laid out". Ou seja, a parte executável está no [advisory em PDF](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF), não na declaração.

## A lista da NSA dá para executar sem saber o que caiu

O documento, PP-26-4956, versão 1.0 de dezembro, não traz data de 2027 nem prazo numérico. É uma sequência de ações, e a primeira é inventário:

- enumerar sistemas que usam criptografia: TLS, IPsec, SSH, PKI e certificados, assinatura de código, Wi-Fi, credenciais de identidade;
- registrar qual algoritmo cada sistema usa para troca de chave, assinatura e certificado, marcando o que não está aprovado no CNSA 2.0 nem no CNSA 1.0. A lista de exemplo inclui DSA, curvas elípticas que não sejam P-384 ou P-521 em ECDH e ECDSA, EdDSA, grupos Diffie-Hellman depreciados e criptografia baseada em pareamento;
- sinalizar sistemas que guardam dado com necessidade de proteção longa.

Depois vêm TLS 1.3 com troca de chave híbrida conforme a RFC 10024, atualização de firmware e, para o que não dá para corrigir, contenção. Um detalhe do documento vale mais que a lista: assinatura de firmware e raiz de confiança em hardware "may be difficult or impossible to update after acquisition". Nesses casos, parte da decisão de segurança é tomada na compra.

Vale um aviso sobre a lista de algoritmos. "Não aprovado no CNSA 2.0" é uma categoria de conformidade, não de quebra. Os documentos não dizem que DSA ou EdDSA foram os quebrados, e ninguém deve ler a lista como confissão.

## O que eu tiro disso

Inventário de criptografia é a ação que não depende de descobrir qual algoritmo caiu, e é a que sobra se o achado nunca for publicado.

Depois vem agilidade criptográfica, que é a capacidade de trocar algoritmo sem trocar produto. Ela se compra em contrato e em arquitetura: biblioteca atualizável, sem algoritmo fixo em firmware, com espaço e memória para o próximo conjunto de parâmetros.

Por último, a pergunta que eu faria a fornecedor a partir de hoje: qual é a sua data de migração e quais primitivas você ainda usa. Quem responder "estamos acompanhando" está na mesma posição que você. Quem responder com inventário e data tem algo verificável.

## O que fica de fora

A crítica ao conjunto é simples e não depende de saber criptografia. Os documentos pedem uma ação de indústria e não entregam o objeto que a justifica.

Não há algoritmo, parâmetro, curva, nem a data da descoberta. Sem isso, um engenheiro não consegue responder se o sistema dele está exposto. Só consegue reduzir o estrago possível.

A afirmação de que as falhas "do not affect NIST's post-quantum standards" é dos autores do achado, não de um terceiro: nada no texto aponta para paper, revisão por pares ou reprodução por alguém de fora. Pode estar certa. Ainda não é resultado, é declaração.

Há também uma contradição interna que a redação não escondeu. O texto diz que testar as capacidades criptográficas dos modelos antes do lançamento é boa prática "because finding weaknesses early gives defenders time to act". Duas frases depois, informa que não publica o método nem o cronograma. Defensor que não recebe o achado não ganha tempo para agir. Ganha prazo.

Fica de fora, por fim, o que a própria declaração descarta em uma linha: a relação com a linha de pesquisa em criptografia baseada em reticulados que a Anthropic publicou no [repositório de matemática formal](https://github.com/anthropics/formal-math/tree/main/lattices). Pode ser irrelevante, como o texto afirma. Sem o método, não há como avaliar.

## Checklist

1. Inventarie onde há criptografia, incluindo o que ninguém lembra: assinatura de código, VPN, certificado interno, credencial de máquina.
2. Marque o que não é CNSA 2.0 e o que pode não ser atualizável, com prioridade para firmware e raiz de confiança em hardware já comprado.
3. Suba TLS para 1.3 onde ainda não está e avalie troca de chave híbrida.
4. Peça data de migração a fornecedor de biblioteca, HSM e appliance.
5. Trate "não é ameaça imediata" como avaliação de terceiro interessado, não como laudo.

## Conclusões

O fato que sobra desta semana é um prazo: duas empresas que testam modelos de fronteira moveram a migração criptográfica interna de "vários anos" para o primeiro semestre de 2027. O achado que justifica o prazo fica trancado, e a avaliação de que não há ameaça imediata foi feita em consulta com quem o trancou.

Para quem constrói software, isso muda pouco no curto prazo e bastante no médio. Nenhum algoritmo em uso foi declarado quebrado em público. O que muda é a régua de quem cobra segurança: inventário deixa de ser documento de compliance e vira pré-requisito para responder a uma pergunta que ainda não foi feita. Quando o achado aparecer, ou quando um cliente perguntar, a resposta vai depender do que você mapeou este mês.

## 📎 Fontes

- [Joint statement from OpenAI and Anthropic on recent advances in cryptography](https://openai.com/index/joint-statement-recent-advances-cryptography/) (05/12/2026). Primária.
- [Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities), CISA.
- [NSA Advises Immediate Transition to Post-Quantum Cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) (02/12/2026).
- [Immediate Actions to Push Toward Post-Quantum](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF), NSA Cybersecurity Advisory PP-26-4956, dezembro de 2026.
- [Shafi Goldwasser sobre pesquisa legítima e adversários](https://fortune.com/2026/12/04/ai-quantum-computing-cryptography-goldwasser-anthropic-lattice/), Fortune, 04/12/2026 (citada na declaração conjunta).

<div class="persona" data-audio="/audio/criptografia-prazo-sem-metodo-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Nadine">
    <img src="/personas/nadine.webp" alt="Retrato de Nadine, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Nadine</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min: Nadine cobra a assimetria da declaração: quem tem o achado define o prazo de todos e guarda a prova. Ela discorda do post sobre o valor do inventário e fecha no que falta medir. Não é a narração do texto.</small></p>
