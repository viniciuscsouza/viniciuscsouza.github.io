---
title: "O modelo era o mesmo: 12% contra 50,4% separava dois harnesses no VAKRA"
description: "Com o mesmo GPT-OSS-120B, o CUGA fazia 12% do que o ReAct de referência fazia 50,4% no VAKRA. Três configurações depois: 67,9%, sem ablação."
pubDatetime: 2026-12-03T09:30:00Z
author: Vinicius Costa
tags: [ia, agentes, benchmarks, harness]
---

## Sumário Executivo

Em 1º de dezembro, a IBM Research publicou um relatório sobre o próprio agente open-source, o CUGA, rodando no VAKRA, um benchmark de mais de 8 mil APIs que também é da IBM. O modelo não mudou em nenhum teste: GPT-OSS-120B dos dois lados. O que mudou foi o harness, a camada que decide quais ferramentas o modelo vê e como ele as chama.

Na primeira execução, medida numa amostra de tarefas, o CUGA acertou 12% das tarefas de Tool Selection e 19% das de multihop. Um agente ReAct de referência, com o mesmo modelo, acertou 50,4% e 27,9%. A distância entre os dois, ali, era de harness.

Três áreas de configuração depois, o CUGA marcou 67,9% em Tool Selection e 52,8% em multihop. Essa comparação entre antes e depois não é maçã com maçã: a linha de base veio de uma amostra e o resultado final, do conjunto de teste.

O caso é do fornecedor avaliando o próprio agente, num benchmark do próprio fornecedor, com um juiz que é o mesmo modelo testado. Isso não anula o resultado, mas define o que ele é: um caso bem documentado de que configuração de execução muda nota, não uma medição independente.

## Dois harnesses, o mesmo modelo

Harness é o que fica entre o modelo e o mundo: o catálogo de ferramentas que ele vê, o formato da chamada, o que ele faz com a resposta que volta.

A IBM chama o trabalho de "harness engineering through configuration" porque as mudanças ficaram em opções do agente, não em código escrito para o benchmark. O CUGA e o agente de referência rodaram com o mesmo GPT-OSS-120B. A referência é um LangGraph ReAct, o desenho mais comum de agente com ferramentas.

O ponto de partida era ruim. "Each failure that we examined pointed to the harness, not to the model", escrevem os autores. A frase é do fornecedor sobre o próprio produto, então vale como hipótese, não como conclusão. O que dá para conferir são os números e o código, e os dois estão abertos.

## O que foi configurado

Function calling (#777): `cuga_lite_execution_mode = "function_calling"`, junto com `cuga_lite_step_discipline = "one_tool_per_step"`. O padrão era `"codeact"`.

Shortlister (#664): a seção `[shortlister]` com `strategy = "embedding"` e `top_k = 128`. O padrão era `llm`, que gasta uma chamada de modelo para escolher ferramentas. `hybrid` e uma classe própria também são opções.

Resposta final (#707): a seção `[final_answer]`, com `instructions` e uma função de limpeza.

São quinze pull requests no total. O que é específico do VAKRA ficou num adapter aberto no `cuga-eval`, separado do agente. PRs novos rodam contra splits de regressão: mudança que piora o desempenho no benchmark falha antes do merge.

Essa última parte é a mais reaproveitável do relatório. Configuração sem teste de regressão é folclore com sintaxe.

## O erro do modo code-first

O modo `codeact` faz o agente escrever um script com a cadeia inteira de chamadas antes de ver qualquer resultado. Funciona quando os passos são independentes. Quebra quando cada passo depende do anterior.

O relatório nomeia duas causas. A primeira: "A model cannot select from hundreds of tools that look almost the same". Com o catálogo inteiro no prompt, o modelo escolhe a ferramenta errada ou inventa argumentos. A segunda: "Code-first execution commits to a full chain of tool calls before it sees one result".

O exemplo vem do conjunto de treino do VAKRA. A pergunta é "In the nation where Harvard University is located, what is the percentage of female university students in 2016?". O agente chamou as duas ferramentas sem inspecionar o resultado intermediário. A primeira devolveu `{"country_name": "United States of America"}`. Em vez de extrair o nome do país, o agente passou o registro inteiro para a segunda ferramenta. A busca falhou.

O erro não é de raciocínio sobre o país. É de contrato entre duas chamadas: o que uma devolve não é o que a outra espera, e o agente nunca olhou.

```mermaid
flowchart TD
    A["Pergunta"] --> B["Shortlister por embedding, top_k 128"]
    B --> C{"Modo de execucao"}
    C -->|"codeact, o padrao"| D["Script com a cadeia inteira"]
    C -->|"function calling"| E["Uma ferramenta por passo"]
    E --> F["Le o resultado"]
    F --> G{"Resposta pronta?"}
    G -->|"nao"| E
    G -->|"sim"| H["Pipeline de resposta final"]
    D --> H
    H --> I["Resposta"]
```

## O que o benchmark mede

O VAKRA tem mais de 8.000 APIs executáveis em 62 domínios, derivadas do BIRD-SQL, que reúne 12.751 pares de pergunta e SQL. O split de teste soma cerca de 5.056 tarefas: BI SEL (549), BI SLOT (1.397), Dashboard APIs (1.597), Multi-hop Reasoning (869) e Multi-source Multi-hop (644). No conjunto de Dashboard APIs, cada amostra traz 116 ferramentas.

A avaliação não compara texto solto. As chamadas previstas são re-executadas contra o ambiente, com uma checagem programática de contenção. Só nos casos inconclusivos entra um juiz LLM. A política é verificada de forma determinística: consultar uma fonte proibida marca falha, mesmo que a resposta final esteja certa.

O juiz é o GPT-OSS-120B a temperatura 0, o mesmo modelo em que o CUGA roda. O paper justifica a escolha citando trabalhos anteriores de LLM-as-judge e diz que modelos abertos de raciocínio já competem com avaliadores proprietários em benchmarks do tipo RewardBench.

## O que os números não mostram

A divisão do ganho em cerca de 45% para function calling, 30% para o shortlister, 20% para o pipeline de resposta final e 5% para mudanças menores é estimativa dos autores. Não é ablação. Eles não testaram cada mudança isolada, então a ordem de importância é plausível, não medida.

Cada nota da tabela vem de uma única execução. Não há repetição publicada, e por isso a variação entre rodadas é desconhecida.

O juiz é o mesmo modelo do agente. Nos casos que vão para o LLM, avaliador e avaliado compartilham o GPT-OSS-120B. O paper não mede o efeito disso no placar. Dá para afirmar que a régua não é independente do modelo testado.

Contra o modelo de fronteira, a distância encurtou e não fechou. O GPT-5.5 com ReAct marca 50,3%, 72,2% e 54,7% nas três primeiras capacidades, contra 47,2%, 67,9% e 52,8% do CUGA. O CUGA ganha só na quarta, 33,4% contra 28,8%, e essa é a capacidade que o relatório diz não estar resolvida. Os números do GPT-5.5 são com ReAct, não com o harness do CUGA, então a comparação mede o que um modelo de fronteira faz num harness comum.

No paper, o GPT-5.5 chega a 70,4% em tarefas single-hop no estilo endpoint e a 50–51% em BI composicional. Em consultas sem resposta, a acurácia cai a 2,4%. É o tipo de número que descreve o estado do problema melhor que qualquer média.

## O que eu tiro disso

Se você roda modelo aberto por custo, privacidade ou on-premises, o primeiro lugar que eu olharia numa falha de agente é o modo de execução, não o modelo. A pergunta é simples: o agente monta a cadeia inteira antes de ver o primeiro resultado? Se monta, ele está adivinhando o que a próxima chamada vai receber.

O teste custa uma tarde. Rode o mesmo conjunto de tarefas, com o mesmo modelo, uma vez de cada modo, e compare. Repita cada configuração mais de uma vez, porque o relatório publica uma execução por nota e você não sabe qual é a variância.

Três configurações não substituem um modelo melhor. Elas evitam que você troque de modelo pelo motivo errado.

## Conclusões

O que o relatório entrega não é um número de vitória, é uma ordem de diagnóstico: catálogo, modo de execução, formato da resposta. Nessa ordem, o harness aberto fechou parte da distância para o de fronteira, e a parte que sobrou é justamente onde a tarefa tem muitas fontes, várias etapas e uma política para obedecer.

A capacidade 4 continua em 33,4%. Ali, nenhuma configuração resolveu o problema, e a nota é baixa para todo mundo. Se o seu agente trabalha cruzando sistemas com regra escrita, é esse o número que importa, não o salto do multihop.

## 📎 Fonte Original

Post da IBM Research (01/12/2026, "Harness Engineering Through Configuration: What VAKRA Taught CUGA"): https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra

Paper do VAKRA: https://arxiv.org/abs/2608.12282

Código do agente (PRs #777, #664 e #707, com o adapter de VAKRA no `cuga-eval`): https://github.com/cuga-project/cuga-agent

Código e dados do VAKRA: https://github.com/IBM/vakra · dataset em https://huggingface.co/datasets/ibm-research/VAKRA · leaderboard em https://ibm-research-vakra.hf.space/

<div class="persona" data-audio="/audio/cuga-vakra-harness-configuracao-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Nadine">
    <img src="/personas/nadine.webp" alt="Retrato de Nadine, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Nadine</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min 07: A conta que o relatório não publica é a de chamadas de modelo por tarefa. Não é a narração do texto.</small></p>
