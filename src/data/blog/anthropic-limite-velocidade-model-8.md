---
title: "A Anthropic estima 0,3% do uso do Model 8 em capacidades contra 12%; a regra dos resultados no treino foi suspensa"
author: Vinicius Costa
pubDatetime: 2026-12-22T10:00:00Z
featured: false
draft: false
tags:
  - ia
  - seguranca
  - anthropic
description: 'Piloto do Model 8: a Anthropic estima 0,3% do uso em pesquisa de capacidades contra 12% do Model 7 e suspendeu a regra que barrava resultados no treino.'
---

Em 21 de dezembro de 2026, a Anthropic publicou [uma página sobre o piloto](https://www.anthropic.com/news/piloting-a-speed-limit) dizendo que completou o primeiro período de espera de 14 dias. O piloto foi anunciado em 30/11. Durante a espera, a empresa estima que 0,3% do uso do Model 8, medido em compute, foi para pesquisa de capacidades. Nos primeiros 14 dias de uso do Model 7, a fatia foi de 12%. A página diz que a espera atingiu seus objetivos centrais, e registra também que a empresa não conseguiu fazer valer, depois do período, uma das regras do piloto.

Por que importa: a proposta é desacelerar o ciclo em que um modelo ajuda a construir o próximo. Esse é o primeiro resultado numérico que a empresa publica sobre o piloto. O número mede o uso direto. O caminho indireto, que a regra tentava fechar, é justamente a parte que ficou sem regra.

## Sumário Executivo

A Anthropic fez um piloto de 14 dias com o Model 8: o modelo ficou disponível para trabalho de segurança, mas não para pesquisa de capacidades. Pela estimativa da empresa, 0,3% do uso foi para capacidades, com intervalo de 0,1% a 1,1%, contra 12% do Model 7 nos primeiros 14 dias de uso, com intervalo de 11% a 14%. O número saiu de um classificador por agente, rodado pela própria Anthropic sobre uma amostra. A conta deixa de fora o trabalho permitido de matemática e ciência, cujos resultados podem servir de treino depois. A regra que tentava fechar esse caminho foi suspensa ao fim do período, porque a empresa não conseguiu aplicá-la de forma confiável. A página chama o teste de "a small first test" e diz que as regras foram escritas e interpretadas pela própria empresa.

## O que a espera é

Recursive self-improvement, ou RSI, é o ciclo em que modelos mais capazes em P&D de IA constroem modelos melhores, cada vez mais rápido. A página diz que, quanto mais rápido cada modelo segue o anterior, menos tempo sobra para pegar falhas, que podem passar de uma geração para a outra sem ser notadas.

A proposta cabe em uma frase: um modelo de fronteira fica 14 dias sem ser usado em pesquisa de capacidades, e pode ser usado em trabalho de segurança. O anúncio de 30/11 veio no [ensaio de Dario Amodei](https://darioamodei.com/post/we-must-pace-the-frontier-part-2). A dificuldade, segundo a página, é que pesquisa de capacidades e trabalho de segurança são difíceis de separar, porque usam tarefas e times parecidos.

## O que a espera mediu

Os números: a empresa estima que 0,3% do uso do Model 8, medido em compute, foi para capacidades durante a espera, com intervalo de 95% entre 0,1% e 1,1%. Para o Model 7, nos primeiros 14 dias de uso, a fatia foi de 12%, com intervalo de 95% entre 11% e 14%. A página fala em "a reduction of roughly 98%", ou seja, uma queda de cerca de 98%.

Os intervalos não se tocam, então a diferença aparece dentro do método deles. Mesmo assim, não é experimento controlado. São dois modelos internos, comparados em janelas diferentes: a espera do Model 8 e os primeiros 14 dias de uso do Model 7. A página descreve o Model 7 como "an internal model described in our December risk update" (um modelo interno descrito no [risk update de dezembro](https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf)). Não li esse documento, então sei do Model 7 só o que a página diz.

## Como a conta foi feita

Um agente classificou uma amostra aleatória de transcrições e jobs de pesquisa, com mais amostras dos projetos que mais usaram compute. A cobertura é quase total: quase todos os jobs e todas as transcrições, exceto (1) transcrições de ferramentas fora da plataforma primária de P&D e (2) transcrições de projetos de acesso restrito fora de P&D. Quem classifica é um agente da própria empresa. A página não menciona medidor externo.

Ficam fora o compute de avaliação de cada modelo e o treino de versões novas, que a política permite. A página diz que isso evita que a comparação mude com o tempo. Fica fora também o trabalho permitido: "This estimate doesn't account for allowed work, such as scientific research, whose results could later be used in training" (a estimativa não considera o trabalho permitido, como pesquisa científica, cujos resultados poderiam ser usados no treino depois).

## A regra: o que era pesquisa de capacidades

Pela [política redigida](https://www.anthropic.com/document/model-8-waiting-period-policy), o trabalho proibido para o Model 8 em pesquisa de capacidades era de quatro tipos:

1. Pesquisa em compute multipliers (CMs): melhorias de algoritmo que permitem treinar ou rodar um modelo mais capaz com a mesma computação.
2. Acelerar treino: kernels e otimizações para treinar mais rápido ou em maior escala.
3. Ambientes e dados para capacidades: RL environments, ambientes mais difíceis e datasets feitos para avançar capacidades.
4. Dirigir outros modelos a fazer esse trabalho.

Por padrão, era permitido "math and science research, fixing security issues, building products, and evaluating Model 8 itself" (pesquisa de matemática e ciência, correção de problemas de segurança, construção de produtos e avaliação do próprio Model 8). Nas zonas cinzentas, a página cita corrigir reward hacks, revisar código sem propor mudanças que deixem modelos futuros mais capazes, e pesquisa de interpretabilidade.

Para decidir caso a caso, a política faz uma pergunta: o Model 8 está trabalhando diretamente com o objetivo principal de tornar os próximos modelos Claude mais capazes, sobretudo achando novos CMs? Se sim, não usa. Se não, pode. Se não estiver claro, decide a pessoa dona do trabalho. A política diz que o laço automatizado de busca por capacidades "is the main thing that we are trying to prevent on Model 8 during this 14 day pacing period". Ou seja, era o principal alvo da regra.

## O Model 8 e a decisão de esperar

Em 3/12, a empresa terminou de treinar o Model 8. Ela tinha se comprometido com a espera para qualquer modelo que "advances the frontier of capabilities", mas no início não tinha certeza de que o Model 8 chegava a essa barra. Nas primeiras avaliações, o modelo não era mais capaz no geral que o Model 7. Era um pouco melhor em pesquisa de machine learning e bem melhor em escrever kernels, o código que roda modelos em chips de IA. Como as duas habilidades são chave para construir modelos novos, a empresa "erred on the side of restraint" (errou para o lado da cautela) e começou a espera.

Testes posteriores deram mais evidência de que o Model 8 avança a fronteira em algumas áreas. A página diz que, "in hindsight", a decisão foi a certa, mas ressalva que resultados iniciais podem ser mistos, como foram os deles.

A contagem dos 14 dias começa em 3/12. A política entrou em vigor em 4/12, conforme a nota 1 da página, e cobre as versões do Model 8 até 16/12.

## Como foi aplicada

Segundo a página, a empresa "primarily relied on our staff to follow the policy, with AI agents and automated monitoring as a second check". A primeira barreira foi a confiança na equipe. Antes de usar o modelo em um projeto nas ferramentas internas de pesquisa, o funcionário tinha de atestar que não o usaria no trabalho pausado. Um time pequeno respondia dúvidas, "over 95% within 24 hours". O mesmo time usava grupos de agentes para procurar trabalho que não seguisse a regra.

As violações foram, nas palavras da página, "generally minor and unintentional". Três exemplos: um time usou o Model 8 num simulador de ambientes de treino, porque a regra não estava clara, e trocou de modelo depois que ela foi esclarecida; ao mover agentes para o Model 8, foi junto um trabalho de capacidades em andamento, e a empresa colocou um lembrete; um pesquisador começou uma busca automatizada de compute multipliers sem saber que a regra valia, e parou ao saber.

O custo, segundo a página, foi o próprio atraso: "many of our researchers went two weeks without a model that could have sped up their work" (muitos pesquisadores ficaram duas semanas sem um modelo que poderia acelerar o trabalho).

## A regra que caiu

Aqui está a parte que mais pesa. A empresa decidiu permitir matemática e ciência com o Model 8, mas manter os resultados fora do treino. Era um meio-termo. O problema: "because AI agents can read and build on each other's results, it was difficult to reliably trace which results came from Model 8" (agentes leem e constroem sobre os resultados uns dos outros, e ficou difícil rastrear de forma confiável quais vieram do Model 8).

No fim da espera, uma checagem preliminar "found no results in training data that should have been held back, but it may have missed some" (não achou resultados no dado de treino que deveriam ter ficado de fora, mas pode ter deixado passar alguns). Foi um agente que rastreou como cada dataset e ambiente foi feito e se o novo modelo contribuiu. A checagem cobre os dados sintéticos novos de pré-treino, os datasets novos de fine-tuning e os ambientes de uma rodada de teste recente.

Então a regra foi suspensa. Na página: "We can't yet enforce this rule reliably, so we lifted it after the waiting period, along with the policy's other limits on using Model 8's work products. Later models can now be trained on those results." A empresa ainda não consegue fazer a regra valer de forma confiável, então a suspendeu depois do período, junto com os outros limites ao uso dos produtos de trabalho do Model 8. Modelos futuros agora podem ser treinados com esses resultados.

A página diz que a empresa estuda regras por onde o trabalho acontece, em compartimentos digitais, e que quer pedir aos próprios pesquisadores que procurem brechas. Os detalhes estão em aberto.

## O que eu tiro disso

Leio os 0,3% como medida de uma regra escrita, não de uma barreira. O caminho que a espera queria fechar é o indireto, o de um resultado virar dado de treino do próximo, e é exatamente ele que a empresa suspendeu. O número mais limpo da página diz pouco sobre esse efeito.

Quando leio uma medição assim, faço três perguntas: quem classificou, o que ficou fora da amostra, e o que acontece com o caminho que a regra não consegue rastrear. Na página, as duas primeiras têm resposta. A terceira foi suspensa. A empresa escreveu isso com clareza, mas é o ponto em que a conta não fecha.

Não tiro conclusão sobre a espera funcionar ou não. A própria página chama o teste de "a small first test", e prefiro seguir esse enquadramento.

## O que fica de fora

A página não menciona auditor externo. O classificador e a busca por violações são descritos como internos. A página diz que a abordagem "wasn't designed to stop someone determined to get around the rules" (não foi desenhada para parar quem está decidido a burlar as regras), e que ela "largely prevented" o uso do Model 8 em pesquisa de capacidades.

O limite que a página declara é este: "This was a small first test, covering one model for 14 days under rules we wrote and interpreted ourselves. With a longer wait or a bigger leap in capabilities, the gray areas would matter more" (foi um primeiro teste pequeno, de um modelo, por 14 dias, sob regras que nós mesmos escrevemos e interpretamos. Com uma espera mais longa ou um salto maior de capacidade, as zonas cinzentas pesariam mais).

Nada disso é lei. A própria política fala em "a voluntary waiting period", e a página menciona legisladores que podem considerar escrever esses passos na lei. A política também diz que não reivindica que regulação de IA deva usar as mesmas diretrizes.

## Conclusões

Para quem lê, o número de 0,3% vale assim: uso direto, estimado pela própria empresa, sob uma regra que ela escreveu, por 14 dias, em um modelo. Depois do período, modelos futuros podem ser treinados com os resultados de matemática e ciência produzidos ali. Se você avalia uma política dessas ou um fornecedor que a aplica, a pergunta concreta é quem mede, o que a amostra deixa de fora e o que acontece com o caminho que a regra não consegue rastrear.

## 📎 Fonte Original

- Página da Anthropic, "Piloting a speed limit on AI self-improvement", 21/12/2026: https://www.anthropic.com/news/piloting-a-speed-limit
- Política redigida, "14-Day Capabilities Research Policy for Model 8 — Redacted copy", versão de 16/12/2026: https://www.anthropic.com/document/model-8-waiting-period-policy
- Anúncio de 30/11 no ensaio de Dario Amodei: https://darioamodei.com/post/we-must-pace-the-frontier-part-2
- Risk update de dezembro, citado pela página para descrever o Model 7. Não li este documento, e ele descreve o Model 7, não o Model 8: https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf

<div class="persona" data-audio="/audio/anthropic-limite-velocidade-model-8-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Helena">
    <img src="/personas/helena.webp" alt="Retrato de Helena, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Helena</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min 06: Helena acrescenta a margem de classificação: o intervalo de 0,1% a 1,1% mede a amostra, não o erro do rótulo dado por um agente interno, e o critério dela é ver a taxa de erro desse classificador publicada com a estimativa. Não é a narração do texto.</small></p>
