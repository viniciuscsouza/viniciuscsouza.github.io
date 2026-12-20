---
title: "A Anthropic vai bloquear pesquisa de pré-treino no próximo Opus e já limita o treino desde o Fable 5.2"
author: Vinicius Costa
pubDatetime: 2026-12-20T09:30:00Z
featured: false
draft: false
tags:
  - ia
  - seguranca
  - anthropic
description: 'A Anthropic vai bloquear pesquisa de pré-treino no próximo Opus e diz que já mudou o treino desde o Fable 5.2 para os modelos não passarem do Opus 5.5.'
---

Em 18/12/2026, a Anthropic publicou [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research), assinado por Sam McCandlish, cofundador e Responsible Scaling Officer da empresa. O texto anuncia que, a partir do próximo modelo Opus, a empresa vai bloquear pesquisa de pré-treino de modelos de linguagem (LLMs). Também diz que, desde o lançamento do Fable 5.2 em novembro, mudou o treino dos modelos publicados para que cada um avance mais devagar nessa mesma área.

A Reuters noticiou a medida no dia 19, em [sua cobertura](https://www.reuters.com/business/anthropic-expands-claude-safeguards-block-pretraining-research-2026-12-19/). Importa porque é um laboratório limitando o próprio produto, e a página declara onde esse limite para. Ela diz que não cobre toda a pesquisa de IA, que o bloqueio pode pegar trabalho legítimo e que os modelos internos da empresa não têm os mesmos limites. Vale separar o que o texto afirma do que ele só sugere.

## Sumário Executivo

A Anthropic vai bloquear, no próximo Opus, o trabalho sobre dados de pré-treino, tokenizadores, arquiteturas, otimizadores e escala de LLMs, em todos os tamanhos de modelo. A maior parte do trabalho de RL e de kernels fica de fora neste primeiro modelo. Nos apps, o trabalho bloqueado volta automaticamente para um modelo anterior; na API, isso depende de o desenvolvedor optar. Desde o Fable 5.2, o treino dos modelos publicados também foi alterado para que eles avancem menos nessa área, e a empresa diz que as duas medidas miram um teto: o Opus 5.5. O argumento central é que multiplicadores de compute são ideias, e uma ideia compartilhada não se recolhe. Para quem faz pesquisa de pré-treino com modelos publicados, a consequência é que o trabalho pode ser barrado ou cair para um modelo mais antigo, e a própria página admite que isso vai pegar pesquisa legítima.

## O que passa a ser bloqueado

O bloqueio começa no próximo modelo Opus. A página não dá data. O escopo, como o texto descreve:

- Pesquisa sobre dados de pré-treino de LLMs, tokenizadores, arquiteturas de modelo, otimizadores e escala, em todos os tamanhos de modelo.
- A maior parte do trabalho de RL e de kernels não entra nesse primeiro modelo. A página diz que "Most reinforcement learning (RL) and kernel work won't be blocked on our next Opus model", mas a empresa espera incluir RL em modelos futuros.
- Os bloqueios são visíveis para o usuário. Nos apps, o trabalho bloqueado volta automaticamente para um modelo Claude anterior. Na API, o fallback depende de o desenvolvedor optar: "API developers can opt in".
- Valem para todos os usuários por padrão. A empresa diz que muitas vezes não consegue saber quem está por trás de um pedido, e que multiplicadores se espalham rápido. Se uma startup ou um pesquisador independente publica um de manhã, laboratórios do mundo inteiro podem estar usando à tarde. Por isso, a página admite que vai bloquear pesquisa legítima e, às vezes, trabalho sem relação com o alvo.

## A segunda medida: o treino desde o Fable 5.2

Essa parte já está em vigor. Desde o Fable 5.2, a Anthropic mudou o treino dos modelos publicados para limitar "how much each new model improves at developing pretraining methods, AI architectures, and kernels". Em kernels, a mudança no treino é usada no lugar de bloqueio, para não atrapalhar trabalho vizinho, como código de GPU para jogos. Nas áreas de maior risco, a empresa diz que a mudança sozinha não basta, e por isso usa bloqueios como "defense in depth".

Mudança de treino não é bloqueio. Ela não depende de pedido. A página diz: "They're part of the model itself, so they're always there. They affect capability by limiting what Claude knows; they don't target how it acts."

Para sustentar que o efeito é pequeno, o texto mostra duas figuras de uma avaliação interna. Na primeira, o Fable 5.2 é "at least as honest" que uma versão treinada sem as mudanças, e fica "within noise" em alucinação. Na segunda, fica "within noise" em código geral e em machine learning tradicional. O texto não traz os valores das figuras, só a comparação.

A página também admite um problema. Às vezes o Claude é "too cautious", pede aprovações que não precisa ou para antes de terminar. A empresa diz que a evidência não aponta essas falhas como causadas pelas salvaguardas de pesquisa em LLM, porque elas também aparecem em modelos sem as mudanças. A evidência não descarta a causa, só não a aponta.

## Por que pré-treino: o multiplicador que sai de manhã

Um compute multiplier é uma melhoria de algoritmo que faz o mesmo trabalho com menos chips. Pesquisadores acham os pequenos com frequência. Um de porte médio pode reduzir à metade os chips necessários para treinar um modelo até certo nível, e eles se compõem. Segundo a página, "three multipliers that each halve compute demand would, together, divide it by eight".

Controlar a difusão de chips é relativamente fácil: eles saem de poucas fábricas muito especializadas. Ideias não têm esse gargalo. Um multiplicador pode sair de experimentos baratos e se espalhar por artigos, vazamentos, código compartilhado, ou quando um pesquisador muda de emprego. A página resume: "Once shared, they cannot be recalled."

O ponto que mais pesa é o tempo. A página diz que "A multiplier that once took humans over a year to find might now be found by a state-of-the-art AI model in hours." O custo de achar esses atalhos cai, e a janela entre descobrir e todo mundo usar encolhe junto.

A página lista três riscos. O primeiro é que modelos perigosos se espalhem: os controles contra armas biológicas e ataques cibernéticos servem pouco se alguém pode usar o Claude para criar um modelo novo que não recuse esses pedidos. O segundo é que o progresso passe do controle humano: cada multiplicador gera modelos mais capazes, que ajudam a achar outros. Aqui o texto cita Dario Amodei, que, segundo a página, disse que seria "dangerous and ill-advised" qualquer empresa deixar esse ciclo rodar, e McCandlish diz que concorda. O terceiro é que a China alcance os EUA. Laboratórios americanos ficam, segundo o texto, "rarely more than six to 12 months ahead" dos melhores chineses, e essa vantagem está em chips e algoritmos. Laboratórios chineses já tentaram alcançar treinando modelos com respostas do Claude. Se conseguirem usar o Claude para achar os próprios multiplicadores, "they don't need to copy from us at all". A empresa diz que tem defesas que dificultam isso.

## Onde o limite para

A página declara o escopo, e isso muda a leitura. "We aren't blocking all AI research." Código e ML em modelos que não são LLM, como os financeiros, de recomendação ou de prevenção a fraude, não são alvo. Não é "a Anthropic deixou de fazer pesquisa de IA", e código e ML não estão bloqueados em geral.

Sobre falso positivo, a página é direta: "the blocks won't be perfect and may flag some work we didn't mean to block, especially work related to LLM training." A empresa diz que está trabalhando para deixar os bloqueios mais precisos.

Sobre os modelos internos, o texto reconhece a objeção: "our research models don't have these limits", e a empresa estaria guardando uma capacidade para si. A resposta está na página: "When our models help us find a compute multiplier, we can guard it, test the models we build with it, and slow down if we need to. When a released model helps someone else find one, we can't do any of that." A resposta explica a diferença de controle. Não diz quem verifica o uso interno.

Em junho, a própria empresa lançou uma salvaguarda que enfraquecia respostas sem avisar o usuário, para mirar mais estreito e lançar com menos falsos positivos. Depois, passou a mostrar o fallback. A frase da página é "triggering the safeguard invisibly was the wrong choice". A admissão veio da empresa, não de um crítico.

A negação vem logo depois: "We don't train Claude to sabotage work, hide its abilities, or mislead people." É ela que separa a mudança de treino de um modelo que erra de propósito. A página não traz prova externa para isso. Traz a própria afirmação e as figuras de honestidade.

## O que é voluntário

"These steps are voluntary." A página diz isso com todas as letras. Os compromissos no texto são:

- Atrasar o próximo grande pré-treino em pelo menos seis semanas, principalmente para melhorar a segurança dos pesos do modelo e o alinhamento.
- Testar uma espera de 14 dias antes de usar novos modelos de fronteira em pesquisa de capacidades.
- Apoiar leis que valham para todo desenvolvedor de fronteira, com espera de talvez 60 a 90 dias e poder do governo para bloquear treinos ou lançamentos.

Os prazos servem a coisas diferentes. As seis semanas são para melhorar a segurança dos pesos e o alinhamento; os 14 dias são uma espera testada antes de usar modelos de fronteira em pesquisa de capacidades; os 60 a 90 dias valeriam para todo desenvolvedor de fronteira, por lei, com poder de governo para bloquear treinos ou lançamentos.

O último parágrafo é um pedido: "Every frontier developer should disclose how its released models could speed up AI research, and what it's doing about these risks." Em português: todo desenvolvedor de fronteira deveria dizer como seus modelos lançados podem acelerar a pesquisa em IA e o que faz sobre isso.

## O que eu tiro disso

O ponto que mais me interessa é quem consegue conter o que descobre. A Anthropic põe o limite no produto que sai, não no que usa por dentro. Internamente, diz o texto, a empresa pode guardar um multiplicador, testar o modelo construído com ele e desacelerar. Fora, nada disso acontece. O critério, então, é de contenção. O bloqueio mira o lugar onde, pelo próprio texto, a empresa perde esse controle.

A medida é voluntária, e isso me preocupa mais do que a medida em si. Se o próximo laboratório não adotar a mesma regra, quem busca um multiplicador só precisa de outro modelo. A página preferiria que não fosse voluntária e pede leis que valham para todos. Concordo com o pedido. Não vejo, no texto, como ele se concretiza sem terceiros obrigando.

O teto é o Opus 5.5, e ele é um número de capacidade, não de comportamento. A própria página separa as duas coisas quando diz que a mudança afeta o que o Claude sabe, não o que ele faz. Só que o texto não publica a medição que define esse teto. O leitor precisa aceitar a comparação como está.

## O que fica de fora

O texto é um comunicado da própria empresa, e tem limites claros:

- Não há benchmark público. As figuras são de uma avaliação interna.
- Não há data para o próximo Opus.
- A página não diz com que frequência os bloqueios vão atingir pesquisa legítima. Não há percentual.
- Não há verificação independente. Não testei nenhum modelo. Este post lê o que a empresa publicou e o que a Reuters noticiou.

Há também reação pública. No Hacker News, no dia 20, o item mais votado chamava a Anthropic de uma das maiores ameaças à liberdade científica. Há relatos de usuários dizendo que o Opus 5.5 recusa código ligado a biologia. Não verifiquei esses relatos e não os trato como fato. Isso é reação. Não mede nada sobre o produto.

## Conclusões

Para quem faz pesquisa de pré-treino com modelos da Anthropic, a consequência é concreta. O próximo Opus pode bloquear esse trabalho. Nos apps, a alternativa automática é um modelo anterior. Na API, o texto não detalha o que acontece sem a opção do desenvolvedor, então quem depende da API precisa considerar isso antes de o modelo sair. Quem trabalha com código e ML fora de LLM encontra, no texto, a informação de que esse trabalho não é alvo dos bloqueios.

## 📎 Fonte Original

- Sam McCandlish, "Expanding our safeguards on AI research", Anthropic, 18/12/2026: https://www.anthropic.com/news/expanding-safeguards-ai-research
- Reuters, 19/12/2026, cobertura da medida: https://www.reuters.com/business/anthropic-expands-claude-safeguards-block-pretraining-research-2026-12-19/

<div class="persona" data-audio="/audio/safeguards-pesquisa-pretreino-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Bruna">
    <img src="/personas/bruna.webp" alt="Retrato de Bruna, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Bruna</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min 07: Bruna discorda do foco do post: o bloqueio é a parte administrável; a mudança de patamar é o treino, que ajusta a capacidade sem aviso e sem número, e por isso ela mede antes de trocar de versão. Não é a narração do texto.</small></p>
