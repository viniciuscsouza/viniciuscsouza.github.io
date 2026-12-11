---
title: "A Anthropic diz ter cruzado o limiar de P&D com 2,17×, e o intervalo começa em 1,74×"
author: Vinicius Costa
pubDatetime: 2026-12-11T10:00:00Z
featured: false
draft: false
tags:
  - modelos
  - avaliacao
  - seguranca
description: 'A Anthropic declara cruzado o limiar de automação de P&D com 2,17× de aceleração, mas o intervalo vai de 1,74× a 2,67× — abaixo do 2× que a regra exige.'
---

Em 10 de dezembro, a Anthropic publicou duas atualizações ao Risk Report de agosto. Uma trata do risco de automação de P&D em IA — modelos usados para treinar os próprios sucessores. Em agosto, a empresa classificava esse risco como "low" (baixo). Agora diz "uncertain": não dá mais para afirmar que é baixo, embora chamar de "medium" ou "high" seria exagero.

A declaração de que o limiar de "aceleração dramática" do Responsible Scaling Policy (RSP) foi cruzado vem com um número: 2,17× na inclinação do AECI, índice interno que soma benchmarks públicos e resultados internos. O dado é da própria empresa, medido sobre modelos internos, sem verificação independente.

## Sumário Executivo

A Anthropic cruzou o limiar de automação de P&D e classificou o risco como incerto, não como baixo. O número que sustenta o cruzamento tem intervalo de confiança que atravessa o próprio limiar, e a empresa escreve isso. A resposta foi adiar o próximo pré-treino, exigir aprovação do responsável de scaling e restringir o acesso aos pesos — nenhuma delas muda como a aceleração é medida.

## O que o limiar exige

O cenário de aceleração dramática tem duas condições. Primeira: dobrar o ritmo de progresso agregado em capacidades, em relação ao esperado e ao ritmo mais rápido já visto sem contribuição relevante da IA à pesquisa. Dobrar, no texto, quer dizer produzir em um ano o que se veria em dois no ritmo de base. Segunda: é plausível que esse dobro se deva, substancialmente, à automação de pesquisa e engenharia.

## O número e o intervalo

A estimativa central para a inclinação do AECI é de 2,17×, com intervalo de 95% de 1,74× a 2,67×. A inclinação passou de cerca de 15 pontos por ano para cerca de 33 depois de uma quebra de tendência por volta de outubro de 2025.

O texto admite o problema por escrito: a estimativa central é de 2,17×, "embora o intervalo de confiança se estenda abaixo de 2×". Logo depois vem a frase que sustenta a decisão: é "altamente plausível" que o aumento exceda o fator 2, e o melhor palpite da empresa é que excede.

Um intervalo de 1,74× a 2,67× não mostra que o limiar foi cruzado. Mostra que 2× está dentro da faixa plausível. E "altamente plausível" é juízo, não medida. Para um limiar de risco, essa diferença pesa mais que o número central.

## A metade da atribuição

A segunda condição é a parte mais fraca da conta, e o próprio relatório mostra por quê. Enquetes informais dão 12× de ganho médio a partir do Model 4, mas a tabela classifica a qualidade como muito ruim, provavelmente uma superestimativa. Entrevistas com pesquisadores dão acelerações compatíveis com cerca de 2× ou mais em setembro, possivelmente crescentes, com qualidade "moderada, ainda que ruidosa", e podem se concentrar em trabalho excepcionalmente acelerado.

O que falta é o contrafactual: o que teria acontecido sem IA. O texto diz que isso não se observa diretamente. Medir exigiria uma empresa de fronteira separada, proibida de usar IA na pesquisa, rodando por meses ou anos. O texto não diz que alguém tenha feito isso. A conclusão de que o ritmo cairia sem IA é uma crença dos autores. Além disso, as contribuições totalmente autônomas que eles observam ainda não são um grande contribuinte para o progresso geral.

Minha leitura: a primeira condição tem intervalo que atravessa o limiar, e a segunda é uma crença sobre um cenário que ninguém observa. O cruzamento se apoia justamente na parte que a empresa diz não conseguir medir.

## Declarado antes do fim do treino

A Anthropic declarou o cruzamento antes de o Model 7 terminar o treino. Segundo o texto, a melhor estimativa de aceleração já estava perto do limiar, e a empresa esperava que o Model 7 acelerasse ainda mais. A declaração se apoiava no que se esperava do modelo, não no que ele já fazia.

A nota de rodapé 1 admite isso: a determinação inicial foi feita em vista de expectativas futuras, e não de observações dos modelos da época. Agora, segundo a mesma nota, "hoje acreditamos que este modelo cruza o limiar, sem depender de expectativas futuras".

Trocar "pelo que esperamos" por "pelo modelo atual" é trocar uma previsão por uma afirmação sobre o presente. Essa afirmação precisa de dado presente, e o dado que o texto apresenta é o intervalo que atravessa 2×.

## O que mudou quando o número não fechou

As medidas são de proteção e de prazo, não de medição.

No calendário, o pré-treino do próximo modelo de fronteira ficou para janeiro, e o PDF mede o adiamento em "at least six weeks" — pelo menos seis semanas, não um prazo fechado. Há também um teste de 14 dias de espera antes de usar modelos novos em pesquisa de capacidades, que, segundo o texto, não valeu para os modelos descritos e pode ser revisto.

Na aprovação, o Responsible Scaling Officer precisa aprovar as avaliações de risco antes de cada treino ou implantação substancialmente mais poderosa. Na segurança dos pesos, clusters de computação altamente restritos passam a ser exigidos para treinar e rodar os modelos mais capazes; a empresa descreve isso como o estágio inicial de um programa maior.

O motivo central da mudança, segundo o anúncio, é segurança: nenhum desenvolvedor de fronteira tem, hoje, medidas fortes o bastante para impedir o roubo de pesos pelos atores mais sofisticados. A resposta é conter o que se consegue conter. É defensável, mas responde sobre o que proteger e quando treinar, não sobre como medir a aceleração.

## Alinhamento: quatro de cinco

O roadmap de segurança tem cinco objetivos, e quatro estão cumpridos. No objetivo "eyes on everything", o subobjetivo de segurança foi cumprido; o de alinhamento, não. O critério exigia "Fully or near-fully in place" em pelo menos 60% dos 11 invariantes de observabilidade, e "Mostly in place" em pelo menos 80%. Todos os 11 estão ao menos em "Mostly in place", e oito estão em "Fully or near-fully".

O alinhamento é outra história. Para um modelo com monitorabilidade comparável à dos Claude atuais, mas capacidades gerais de um engenheiro de pesquisa de entrada em tempo integral, a empresa diz que o monitoramento não basta para revelar, com alta probabilidade, sabotagem grave em casos de alto risco. A probabilidade de detecção seria "around medium", e "low or medium" para modelos desalinhados de forma generalizada.

A nota de misalinhamento catastrófico continua "low", mas a empresa diz que o risco aumentou desde agosto e que já não sustenta o "very low" que a evidência de então indicava — em agosto ela publicou "low" por precaução, enquanto analisava incidentes de avaliação de cibersegurança. A mudança não vem de incidente nem de comportamento observado, e a empresa escreve isso: vem de o Model 7 ser substancialmente mais capaz, o que torna inerentemente mais difícil ter confiança nas avaliações.

"Em torno de médio" não é garantia. Para um subobjetivo que a própria empresa diz não ter cumprido, é o número que sobra.

## Não é automação completa

Automação completa, com modelos construindo os sucessores do zero, não existe: a empresa diz que ainda não chegou lá. A Anthropic não acredita que seus modelos sejam hoje capazes de RSI completa, a melhoria recursiva de IA por IA, mas considera plausível que sistemas da indústria cheguem lá num futuro relativamente próximo, se a fronteira não for freada.

O que existe são casos: alguns em que o modelo desenvolve, do início ao fim, uma melhoria boa o bastante para uso direto em produção. O texto não diz com que frequência isso acontece. Tratar casos pontuais como processo de automação seria extrapolar.

## Conclusões

A Anthropic cruzou o limiar antes do que esperava e com modelos menos capazes do que previa. A nota de risco não piorou porque o modelo ficou perigoso: piorou porque a empresa perdeu a capacidade de argumentar que ele não é. Quando a confiança é o que falha, o rótulo "incerto" é mais honesto que "baixo" — e mais difícil de usar como decisão.

O limiar do RSP foi escrito para ser um gatilho. Aqui ele virou um evento administrativo: a empresa o declarou antes do fim do treino, sobre um número cujo intervalo atravessa a linha, e respondeu com calendário e controle de acesso. Nada disso é errado. Mas o próximo Risk Report completo, previsto para os próximos meses, é onde esse intervalo tem de encolher. Se ele sair com o mesmo 2,17× e o mesmo 1,74× embaixo, o limiar deixou de medir risco e passou a medir disposição.

## 📎 Fonte Original

- [Anthropic, "Updating the alignment and AI R&D risk assessments from our August Risk Report"](https://www.anthropic.com/news/risk-report-updates), 10 dez. 2026.
- [AI R&D Risk Update: December 2026](https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf) (PDF, 49 páginas).
- [Alignment Risk Update: December 2026](https://assets.claude.com/3199356bf2d4d9dcf89f3d15d1eea9c3e40e2d40.pdf) (PDF, 81 páginas).
- [Responsible Scaling Policy](https://www.anthropic.com/responsible-scaling-policy), atualizada em 10 dez. 2026.
- [Dario Amodei, "We Must Pace the Frontier, Part 2"](https://darioamodei.com/post/we-must-pace-the-frontier-part-2).

<div class="persona" data-audio="/audio/rsp-limiar-incerto-2x-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Nadine">
    <img src="/personas/nadine.webp" alt="Retrato de Nadine, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Nadine</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min 05: Nadine cobra a regra: o gatilho deveria disparar no piso do intervalo, não no centro, e a atribuição deveria ter faixa de erro como a aceleração tem. Não é a narração do texto.</small></p>
