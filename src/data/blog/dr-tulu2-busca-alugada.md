---
author: Vinicius Costa
pubDatetime: 2026-12-01T18:30:00Z
title: "DR Tulu 2: a mesma busca de treino custa US$ 4.548 na web e US$ 17,52 no acervo local"
featured: false
draft: false
tags:
  - ia
  - pesquisa
  - agentes
  - treinamento
description: 'No experimento da AllenAI, a busca do treino cai de US$ 4.548 na web ao vivo para US$ 17,52 no acervo local, e o agente de 4B fica 0,9 ponto do de 397B.'
---

## Sumário Executivo

Em 1º de dezembro, a AllenAI publicou o [DR Tulu 2](https://huggingface.co/blog/allenai/dr-tulu2), um agente de pesquisa aberto de 4 bilhões de parâmetros, junto com o DR-Anything, a ferramenta que monta os ambientes onde ele treina. O anúncio diz que o modelo lidera entre agentes abertos de pesquisa profunda em nove de dez benchmarks. O número que muda a conversa, porém, está no meio do texto: no experimento comparativo, a conta de busca foi de US$ 17,52 no ambiente simulado e de US$ 4.548 na web ao vivo; a espera média por consulta, de 0,8 segundo contra 186 segundos.

Treinar um agente desses exige que ele pesquise muito. Boa parte das tentativas passa de cem buscas, e uma rodada inteira gera cerca de 10 milhões de consultas. Quando cada consulta é cobrada por uma API comercial, o limitador do treino deixa de ser a placa de vídeo e passa a ser a fatura e o limite de requisições. O DR Tulu original gastou cerca de US$ 5.000 só em taxas de busca por rodada.

O que a AllenAI fez foi mudar de quem é o acervo. Em vez de pesquisar na web ao vivo, o agente treina num recorte de documentos que a equipe monta, serve localmente e controla. O modelo continua o mesmo. O ambiente é que muda.

## A conta da busca

O anúncio mede, sobretudo, a nota no benchmark. A conta da busca aparece no meio do texto, e é ela que decide quem consegue treinar.

Os 186 segundos de espera média por consulta, medidos na web ao vivo, não são um incômodo de espera. Uma rodada de treino com milhões de buscas não fecha em tempo útil nesse ritmo, porque o tempo de parede cresce antes de o modelo aprender qualquer coisa. Com menos de um segundo por consulta, o treino longo passa a ser possível. É essa diferença que o texto resume na frase em que diz que a busca local tornou o reforço de horizonte longo viável.

O DR-Anything serve as páginas locais com BM25, um buscador clássico e barato. A coleta é feita antes do treino, e o custo de busca do experimento fecha em US$ 17,52. Os US$ 4.548 medem o mesmo tipo de trabalho pelo caminho alugado. A razão entre os dois números é de cerca de 260 vezes.

## Como o ambiente é construído

O DR-Anything parte de duas coisas: um acervo de documentos e um punhado de sementes, que podem ser nomes, fatos ou páginas que alguém clicou. Delas saem três peças.

A primeira é o material de treino. Um agente de pesquisa pronto vasculha o acervo em busca de fatos relacionados, e com essa evidência escreve uma pergunta e o critério de correção: resposta de referência para pergunta curta, rubrica para relatório longo.

A segunda é o acervo parecido com a web. Treinar só com os documentos que sustentam a resposta ensinaria o agente a procurar num ambiente limpo demais. O sistema gera consultas prováveis para cada pergunta, pega os dez primeiros resultados de cada uma e junta essas páginas à coleção, com o ruído que elas trazem.

A terceira é o buscador. O DR-Anything usa BM25, descrito no post como "deliberadamente mais fraco" e mais eficiente, escolhido para permitir escalar o ambiente.

O exemplo do texto é uma semente sobre parâmetros fisiológicos de capivara. O agente fez 35 buscas, leu 17 páginas e juntou 75 fatos de 50 documentos. Escreveu uma pergunta sobre massa corporal em áreas modificadas por humanos e 20 itens de rubrica. O sistema simulou 11 consultas prováveis e acrescentou 73 páginas mineradas da web.

## O retriever pior

A escolha do BM25 não é só economia. O texto afirma que treinar com um buscador mais fraco incentiva uma capacidade de busca mais forte no agente, na comparação com um retriever melhor que entrega a evidência pronta. A ideia é conhecida de quem já treinou modelo: ambiente fácil vira atalho, e o agente aprende a explorar a facilidade em vez de aprender a pesquisar.

Há um segundo resultado na mesma direção, e ele também aparece sem número no corpo do texto, só no gráfico: treinar sobre a coleção de páginas recuperadas rendeu mais acerto no BrowseComp do que treinar só com a Wikipédia ou só com os documentos de apoio. Páginas irrelevantes e distratoras fazem parte do currículo.

Vale registrar o que isso significa para quem treina. O acervo deixa de ser um detalhe de preparação de dados e vira uma decisão de projeto. O texto diz que, em experimentos deles, 100 perguntas bastaram para melhorar o desempenho do agente numa tarefa nova de pesquisa. Se cem perguntas resolvem num domínio, adaptar um agente a um acervo específico pode não exigir uma rodada de treino na web.

## O modelo, com o recorte certo

O DR-Tulu2-4B parte do Qwen3.5-4B e é treinado por reforço direto, sem destilação de um professor maior. A média nos dez benchmarks é 49,3. O texto compara com o Tongyi DeepResearch equipado com um sumarizador de páginas Qwen3-30B-A3B: a vantagem é de 9,7 pontos. Contra um agente montado sobre o Nemotron 3 Super 120B-A12B, a diferença passa de oito pontos.

O número mais chamativo é a comparação com o Qwen3.5-397B-A17B, quase cem vezes maior em parâmetros totais: 49,3 contra 50,2, diferença de 0,9 ponto, com vitória do DR-Tulu2-4B em quatro benchmarks. A derrota entre os agentes abertos é uma só, no BrowseComp-Plus, por meio ponto, e é contra o Tongyi com sumarizador: 53,1 contra 53,6.

As etapas mostram de onde vem o ganho: 30,8 no modelo de partida, 42,7 depois do ambiente de web geral, 44,3 depois do de ciência e 49,3 depois do de finanças. Treinar em finanças melhorou o FinSearchComp, de 52,4 para 57,8, e também os outros nove benchmarks, com o FrontierScience-Research subindo de 28,8 para 39,0.

O recorte que separa habilidade de conhecimento está no teste com e sem busca. Sem busca, o DR-Tulu2-4B marca 7,9 contra 6,9 do modelo de partida. Com busca, 48,8 contra 31,4. O treino não encheu o modelo de fatos. Ensinou o modelo a procurar.

## O que não está provado

A média de 49,3 é a melhor entre agentes abertos, e o texto é explícito sobre o que isso não quer dizer. O GPT-6.1 Sol, com busca, marca 65,7 na média de nove benchmarks, contra 48,8 do DR-Tulu2-4B. O modelo de 4B encostou no Qwen de 397B, mas continua a 17 pontos do modelo de fronteira. "Estado da arte entre abertos" é um recorte, não o topo da tabela.

A avaliação foi feita pelos próprios autores, nos benchmarks que escolheram. A checagem que o texto apresenta para a transferência da simulação é interna: agentes treinados no ambiente simulado contra agentes treinados nas mesmas perguntas na web ao vivo, ambos medidos depois na web. A média deu 38,2 contra 35,4, e o BrowseComp 37,3 contra 34,4. É um controle razoável, e não uma prova de que qualquer acervo sirva.

Há ainda um detalhe de integridade que merece registro: durante a avaliação com busca ao vivo, a equipe excluiu o Hugging Face dos resultados de busca e de leitura de página, porque o site hospeda vários dos benchmarks usados. A decisão é correta e mostra que o risco de vazamento foi considerado. Também mostra o quanto essas notas dependem de quem monta a avaliação.

## O que eu tiro disso

A primeira leitura possível é a de sempre: modelo pequeno, aberto, bom. É a leitura que o anúncio convida a fazer, e ela não é falsa.

A segunda é mais útil. O que a AllenAI publicou de mais reutilizável não é o checkpoint, é o DR-Anything. Se o gargalo do agente de pesquisa é uma API cobrada por consulta, a vantagem de quem treina deixa de estar só no modelo ou na GPU: passa a depender do acervo que a empresa escolhe e serve, da curadoria das sementes e da capacidade de responder milhares de buscas por segundo sem fatura por chamada.

Isso muda a pergunta de compra. Em vez de "qual modelo uso para pesquisa", a pergunta vira "qual acervo eu tenho, e ele consegue sustentar o treino sem cobrar por consulta". Para quem trabalha com documentos internos, a hipótese é boa: o acervo que interessa é o que a equipe monta e controla. O experimento da AllenAI não mede esse caso, mas mede o mecanismo que o tornaria possível.

## Conclusões

A AllenAI trocou a web alugada por um acervo próprio no treino do agente de pesquisa e publicou a conta. O modelo de 4B chega a 49,3, encosta no Qwen de 397B e fica atrás do GPT-6.1 Sol com busca. O detalhe que sobrevive à comparação de notas é outro: o buscador deliberadamente pior treinou o agente melhor, e o ambiente passou a ser peça de projeto, não preparação de dados.

A regra prática que fica: antes de escolher o modelo do seu agente, meça a latência e o custo da ferramenta que ele mais chama. Se ela é cobrada por chamada, o limite do seu agente está ali, não nos parâmetros.

## 📎 Fonte Original

- [Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments](https://huggingface.co/blog/allenai/dr-tulu2), AllenAI, 1º de dezembro de 2026.
- [DR Tulu 2 — relatório técnico](https://allenai.org/papers/dr-tulu2) e [código do DR-Anything](https://github.com/allenai/dr-tulu2).
- [Pesos do DR-Tulu2-4B](https://huggingface.co/allenai/DR-Tulu2-4B) e [coleção de dados e ambientes](https://huggingface.co/collections/allenai/dr-tulu2).

<div class="persona" data-audio="/audio/dr-tulu2-busca-alugada-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Vicente">
    <img src="/personas/vicente.webp" alt="Retrato de Vicente, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Vicente</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min 12: Vicente separa ambiente de treino de ambiente de prova e contesta o controle de transferência que o post chama de razoável. Não é a narração do texto.</small></p>
