---
title: "Claude Conjectures: 2,3 milhões de pistas, 270 conjecturas curadas e o gargalo que mudou de lado"
author: Vinicius Costa
pubDatetime: 2026-12-18T10:30:00Z
featured: false
draft: false
tags:
  - ia
  - agentes
  - ciencia
description: 'Agentes Claude geraram 2,3 milhões de pistas de biologia; 270 viraram conjecturas curadas. O gargalo agora é o experimento; a bolsa é de US$ 120 mil.'
---

Em 17 de dezembro, a Anthropic publicou o [anúncio do Claude Conjectures](https://www.anthropic.com/conjectures). É um catálogo aberto, em [conjectures.claude.com](https://conjectures.claude.com), com conjecturas de biologia feitas por times de agentes Claude a partir de dados públicos. Conjectura, no sentido do anúncio, é uma afirmação com evidência forte que ainda não foi confirmada por experimento. O catálogo saiu junto com um paper técnico e um programa de bolsas de até US$ 100 milhões.

O paper diz que os agentes geraram cerca de 2,3 milhões de pistas e que 270 viraram conjecturas curadas para o estudo. Cerca de 75% delas foram encontradas pela primeira vez depois da troca para o Model 7, que rodou quatro semanas. A geração de ideias deixou de ser o gargalo. Agora o limite é quantas conjecturas uma bancada consegue testar, e a Anthropic oferece bolsas para isso.

## Sumário Executivo

A Anthropic publicou um catálogo aberto de conjecturas de biologia, um paper técnico e bolsas de até US$ 100 milhões. O paper conta o funil: 2,3 milhões de pistas únicas, cerca de 60 mil postadas para revisão humana, cerca de 2 mil engajadas e 270 conjecturas curadas para o estudo. Quatro conjecturas tiveram evidência preliminar no laboratório da própria empresa, que assina o paper inteiro e já pediu patente provisória para duas delas; todas as quatro foram testadas em sistema livre de células ou com proteína purificada. Nenhuma foi testada em organismo vivo. Cerca de 75% das 270 foram encontradas pela primeira vez depois da troca para o Model 7, que rodou quatro semanas, contra sete do Model 4. A bolsa é de US$ 120 mil em dinheiro por conjectura, mais US$ 100 mil em créditos. A consequência: o gargalo passou da ideia para a bancada.

## O que a Anthropic anunciou

O anúncio diz que a equipe de biologia molecular trabalhou dois meses com times de agentes Claude e produziu dezenas de milhares de candidatas a descoberta. O catálogo traz uma lista curada de algumas centenas, cada uma com a afirmação, a evidência, por que pode importar e sugestões de pesquisa. Conjectura, segundo o anúncio, é mais desenvolvida que hipótese e foi refinada por cientistas humanos. O catálogo existe para que um laboratório de fora possa examinar a evidência de cada conjectura antes de investir bancada.

Três artefatos acompanham o anúncio. O catálogo. O [VIA-align](https://github.com/anthropics/via-align), alinhador de estruturas de proteínas que, segundo o anúncio, iguala a acurácia das ferramentas lentas com quase a velocidade das rápidas; o paper diz que sai sob licença Apache 2.0. E o mgdb, banco de proteínas e DNA da equipe, agora disponível como conector público do Claude, que é o que deixa um agente consultar bilhões de proteínas e o DNA em volta delas.

O teto de US$ 100 milhões é do programa, não valor por conjectura. Cada projeto aceito recebe US$ 120 mil em dinheiro (até US$ 20 mil para custos indiretos) e mais US$ 100 mil em créditos de Claude. Há uma bolsa por conjectura. É preciso ter vínculo com instituição acadêmica ou sem fins lucrativos e acesso a Claude Enterprise ou Team. Não há prazo fixo; a revisão começa na primeira semana de janeiro. Os resultados são do laboratório, e a Anthropic pede que sejam compartilhados em até seis meses, inclusive os nulos; quem publicar nesse prazo pode pedir financiamento adicional. O anúncio foi atualizado em 18/12 para deixar claro que os US$ 120 mil são separados dos créditos.

## O funil: 2,3 milhões de pistas, 270 conjecturas

O paper traz um funil que o anúncio não detalha:

- cerca de 2,3 milhões de pistas únicas (leads);
- cerca de 331 mil marcadas como promissoras e estendidas por outros agentes;
- cerca de 60 mil postadas em um fórum para revisão humana;
- cerca de 2 mil com as quais a equipe engajou;
- 270 conjecturas curadas para o estudo.

Os dois números de conjecturas não são a mesma coisa. O anúncio fala em algumas centenas no catálogo. O paper fala em 270 curadas para o estudo. Os textos não dizem se é o mesmo conjunto.

A cadeia de revisão tem vários passos. Outros agentes criticam a pista, avaliam novidade e força da evidência lendo literatura aberta e tentam reproduzir a análise. Outro grupo gradua a importância. O que passa vai para um fórum que a equipe de ciência monitora, e ali os cientistas pedem esclarecimentos, sugerem análises e desafiam o raciocínio. Só então a pista vira conjectura.

Parte das campanhas foi totalmente autônoma depois de iniciada. Em outras, cientistas davam feedback numa discussão compartilhada. Num teste sem intervenção humana, times de 1 a 100 agentes rodaram 24 horas, e o ritmo de descoberta cresce com o tamanho do time e a capacidade do modelo. Nada disso quer dizer que a IA descobriu sozinha: os cientistas da casa escolhem, refinam e questionam cada conjectura.

A escala da leitura é a outra parte. Foram 15,4 milhões de janelas de até 64 kb, 601 bilhões de bases distintas, de 533.564 genomas e contigs procarióticos, eucarióticos e virais. Elas foram lidas nas semanas 3 a 11 por uma versão inicial do Mythos 5.2, por dois outros modelos internos e, a partir da semana 8, pelo Model 7. No "genome gazing", o agente recebe até 64.000 letras de DNA cru e procura padrões sem software especialista. O paper compara isso à matemática e ao software, onde a verificabilidade dá retorno imediato. Em biologia, o experimento é lento e caro.

## O que 4 semanas de um modelo melhor fizeram

O paper apresenta o período como três meses de descoberta agêntica e o detalha em sete semanas com o Model 4 mais quatro semanas com o Model 7 (onze, na soma).

A troca de modelo é o dado mais forte. Depois dela, as pistas com nota 3 ou mais ficaram duas vezes mais prováveis, e as de nota 4 e 5 subiram cerca de dez vezes por bilhão de tokens de saída. Cerca de 75% das conjecturas curadas foram encontradas pela primeira vez depois da troca, nas quatro semanas do Model 7, contra sete semanas do Model 4. O paper diz que esse aumento não se explica só pelo uso de tokens.

O abstract fala em eficiência subindo cerca de 50 vezes entre gerações recentes de modelo. No corpo, isso é leads de nota alta por token ao longo de seis modelos. Não é velocidade contra a versão anterior, e o paper não dá uma unidade única para a conta.

No teste de alinhadores, times de 10 agentes para cada modelo construíram ferramentas de alinhamento estrutural. O pipeline do Model 7 foi mais sensível e de duas a seis vezes mais rápido.

O paper fala em Model 4, Model 7 e numa versão inicial do Mythos 5.2. Não diz qual modelo comercial é qual, e este post também não faz essa correspondência.

## As quatro que foram para a bancada

O teste foi feito no laboratório da própria Anthropic, por autores que são todos funcionários da empresa, e o paper declara que a Anthropic pediu patente provisória para FRIDGE e para o ebg. Com esse vínculo à vista, o que o anúncio chama de evidência preliminar são quatro casos, todos in vitro, em sistema livre de células ou com proteína purificada. Nenhum foi em organismo vivo.

- FRIDGE, uma família de nucleases guiadas por RNA com dois guias de cinco ribonucleotídeos. Dos 24 ortólogos testados em sistema livre de células, 4 cortaram as duas fitas no sítio previsto.
- Uma nuclease de restrição em coral. Testaram 12 em sistema livre de células, e 3 degradaram DNA de fago. As versões mutadas no sítio catalítico não degradaram.
- Inteínas em animais, nas polimerases de transposons Polinton, em pelo menos dez filos. Das cinco construções testadas entre SNAP-tag e GFP, todas deram o produto do splicing.
- O operon ebg de E. coli, cujo substrato natural era desconhecido havia mais de 50 anos. Os agentes propuseram galactosil-hidroxilisina. A EbgA purificada, com a EbgC, liberou galactose e hidroxilisina mais rápido que a LacZ.

Fica de fora da lista o candidato a 23º aminoácido, com evidência em dados públicos: aguarda teste e não está verificado.

## O que eu tiro disso

Os cientistas da casa dizem que normalmente teriam sorte de achar um punhado de ideias tão fortes em um ano. Se isso se sustenta, ideia deixou de ser o recurso escasso. O que escasseia é bancada e fila de quem testa.

Leio o catálogo como uma fila de experimentos, não como lista de descobertas. Quatro testes iniciais contra 270 curadas mostram o tamanho da fila. A bolsa é o preço que a Anthropic paga para a fila andar. Michael Fischbach, de Stanford, diz que as conjecturas desafiam a premissa de que a IA não gera ideias novas (tradução minha). Concordo, e essa é a parte fácil. O teste é a parte cara.

Para quem constrói com agentes, o que pesa é o funil. Entre 60 mil postagens e 2 mil engajadas, a conta passa por gente que lê. Esse custo não escala junto com o modelo, e o paper não publica custo total em tokens, dólares ou tempo humano.

O próprio anúncio traz o limite do formato: "Some will undoubtedly prove false; others may already be known to scientists." Algumas vão ser falsas, e outras talvez já sejam conhecidas. Um catálogo com centenas de entradas tem as duas coisas.

## O que fica de fora

- O paper não diz se as conjecturas foram confrontadas com a literatura que os cientistas já conheciam; o anúncio admite que algumas podem ser conhecidas.
- Não há avaliação independente: todos os números e as quatro verificações vêm de um paper assinado por funcionários da Anthropic.
- O paper não informa quantas pistas foram descartadas entre o fórum e as 270, nem o tempo humano gasto nos 60 mil itens.
- O retrato é de um momento: segundo o anúncio, muitas buscas ainda estavam rodando.

## Conclusões

Se você faz pesquisa com bancada, a pergunta é quantas conjecturas do catálogo o seu grupo consegue testar antes de qualquer outra coisa; a revisão começa na primeira semana de janeiro e exige vínculo institucional e acesso a Claude Enterprise ou Team. Se você constrói com agentes, o número a medir no seu próprio fluxo é quantos achados por hora uma pessoa consegue revisar, porque é essa taxa que virou o teto.

## 📎 Fonte Original

- Anúncio: https://www.anthropic.com/conjectures
- Paper técnico: https://www.anthropic.com/document/scaling-agentic-discovery-reveals-anomalous-biological-phenomena
- Catálogo: https://conjectures.claude.com
- VIA-align: https://github.com/anthropics/via-align

<div class="persona" data-audio="/audio/claude-conjectures-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Nadine">
    <img src="/personas/nadine.webp" alt="Retrato de Nadine, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Nadine</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 1 min 56: Nadine cobra o que o anúncio não mede: quatro testes sustentam a mudança de gargalo, e a taxa de sobrevivência das 270 continua desconhecida. Não é a narração do texto.</small></p>
