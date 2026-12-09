---
title: "Dois meses de Claude Code: 14% mais projetos iniciados sem mudança na submissão de papers"
author: Vinicius Costa
pubDatetime: 2026-12-09T10:00:00Z
featured: false
draft: false
tags:
  - agentes
  - pesquisa
  - avaliacao
description: 'Ensaio randomizado com 960 cientistas sociais: dois meses de agente de código elevaram em 14% os projetos iniciados, sem mais submissões em seis meses.'
---

Em 7 de dezembro, o Anthropic Institute publicou [o relatório](https://www.anthropic.com/research/social-science-rct) de um experimento com cientistas sociais quantitativos. Dos 960 pesquisadores que ainda não usavam agentes de código, 400 foram sorteados para ganhar dois meses de Claude Max de graça; os outros 560 formaram o grupo de controle. A manchete é que o grupo tratado começou 14% mais projetos empíricos. Os autores dizem que é a primeira avaliação randomizada de como o acesso sustentado a uma ferramenta de IA muda o trabalho em andamento de pesquisadores.

O número merece uma leitura mais lenta que a manchete, porque um projeto iniciado não é um paper entregue.

## Como o desenho funciona

O estudo começou em março de 2026, com desfechos e especificações de modelo pré-registrados. Entraram 1.208 respondentes qualificados; 248 já usavam agentes de código e ficaram fora do sorteio, mas continuaram sendo acompanhados. A assinatura dada aos tratados custou, nas palavras dos autores, uma taxa relativamente pequena: US$ 200 pelos dois meses. Na pesquisa de seis meses, responderam 82% dos tratados, 79% do controle e 70% dos early adopters.

Quem assina o relatório importa para ler o resultado. Dois autores, Wilmers e Lyttelton, começaram a investigação como projeto de pesquisa do MIT; o terceiro, Massenkoff, ajudou a iniciar uma colaboração em que a Anthropic forneceu contas e tokens. O estudo é pré-registrado e randomizado, mas não é independente do fornecedor da ferramenta testada.

## O 14% e os dois nulos

Os tratados começaram 14% mais projetos empíricos que o controle. Repare no verbo: o desfecho medido foi projeto iniciado, autodeclarado, não paper concluído. Nos desfechos de chegada, o resultado é nulo: os tratados não submeteram nem postaram mais papers de forma estatisticamente significativa, e o avaliador automático deu a eles nota de qualidade igual à do controle.

A janela de seis meses é curta para papers que estavam sendo acelerados, e os autores admitem que submissões podem aparecer em períodos seguintes. Esse é o argumento a favor de esperar, e também o motivo para não ler o nulo como prova de que nada mudou. Ele diz o que aconteceu nessa janela, e só isso.

## Onde o ganho apareceu

As perguntas de uso falavam de IA em geral, não só de agentes de código, e se referiam a um paper recente que o respondente descreveu e enviou. Com esse recorte, os tratados usaram mais IA em limpeza de dado (34% contra 25% do controle, cerca de 40% mais provável), em análise (42% contra 35%) e em checagem de robustez (39% contra 28%, também cerca de 40% mais provável). Nas etapas iniciais, de idealização à coleta, não houve diferença. O uso se concentrou em limpeza, análise, robustez, escrita e revisão, e geração de teoria apareceu pouco.

Ferramenta adotada não é ferramenta no gargalo. Dois meses de acesso bastaram para levar o uso a 80% do grupo tratado; em outubro, meses depois do fim do período grátis, 46% ainda usavam agentes regularmente, quase o dobro do controle, e 31% tinham pago a assinatura, contra 14% do controle. O produto pegou. O paper é que não apareceu.

Os gargalos mais citados pelos respondentes foram encontrar e acessar dados adequados e escrever o paper. Nesses dois, os tratados ficaram parecidos com o controle. Limpeza de dado e codificação aparecem como restrição moderada ou grande para cerca de um terço dos participantes do grupo de controle: pesam, mas não lideram a lista.

Leio assim: o agente acelerou o meio do trabalho, e as duas pontas do funil ficaram como estavam. Isso é coerente com o nulo em submissões, embora o estudo não prove essa ligação de forma direta.

## Quem já usava agente

Os 248 early adopters começaram mais projetos, submeteram ou postaram mais papers e tiveram notas de qualidade e de esforço maiores. Os autores leem isso como seleção positiva. O modelo controla pela produtividade de base, medida nos seis meses anteriores, período que em grande parte veio antes da adoção. O controle ajuda, mas não elimina a escolha: quem decidiu adotar já era diferente de quem não decidiu, em aspectos que essa medida talvez não capture. Por isso o resultado dos early adopters não pode ser lido como efeito da ferramenta. A comparação que o desenho sustenta é a dos sorteados.

A adoção também seguiu linhas de desigualdade. Os early adopters eram enviesados para economistas, universidades de topo e nomes tipicamente masculinos, e entre os participantes não tratados pelo experimento a adoção dos economistas foi de 39% para 72%. Seis meses depois, entre os tratados, 66% dos que estavam em universidades top-25 usavam agente, contra 41% dos de fora; no controle, os números foram 30% e 24%. Nas palavras dos autores, em tradução minha: "As diferenças de exposição aos agentes de código não foram a principal razão para as lacunas de adoção entre grupos."

## Quem avalia a qualidade

A nota de qualidade não é a de um parecerista. O avaliador é o Claude Opus 5.5, que faz a média de seis dimensões: importância da contribuição, fundamentação teórica, desenho de pesquisa, dados, alinhamento entre afirmação e evidência, e uma dimensão combinada de execução e robustez da análise. Há uma medida separada de esforço, definida como quanto esforço uma equipe competente com ferramentas anteriores a 2023 precisaria para produzir o trabalho.

Os autores validaram o avaliador em um corpus de papers de acesso aberto dos próprios respondentes, sem identificação de autor ou revista. As notas foram parecidas para papers que o modelo reconhecia e para os que não reconhecia, e também para papers anteriores e posteriores ao corte de treino. Esse cuidado é real. Ainda assim, o avaliador é do mesmo fornecedor da ferramenta testada, e consistência interna não garante que a nota capture o que um parecerista de revista captaria. Os próprios autores escrevem, em tradução minha: "São conceitos difíceis de medir, e nossos métodos claramente não conseguem captar algumas dimensões da qualidade."

Trato a nota como sinal, não como veredito.

## O que o estudo não prova

- A amostra é de acadêmicos ativos nos EUA e no Canadá, recrutados por e-mail com o experimento anunciado. Os autores dizem que, por isso, as taxas de adoção provavelmente ficam acima das que se veriam na população geral de cientistas sociais quantitativos: os 20% que viraram 40% são da amostra, não do país.
- A janela é de seis meses. O nulo em submissões pode mudar.
- Projetos e submissões são autorrelatados, e a qualidade é julgada por um LLM.
- O recorte é ciência social quantitativa, uma comunidade pequena. O estudo não diz que IA não serve para pesquisa.

## O que eu tiro disso

Os autores fecham com uma frase que resume a questão. Em tradução minha: "Para realizar o potencial dessas ferramentas, provavelmente é preciso mudar o fluxo de trabalho científico, e não só automatizar tarefas de código isoladas."

O levantamento exploratório vai na mesma direção. A expectativa de que a IA iguale os melhores pesquisadores até 2030 aparece em 89% das respostas na análise de dados, 70% na escrita e 36% no ciclo completo de pesquisa. Os tratados foram um pouco mais otimistas, com diferença pequena e marginalmente significativa. A maioria dessas perguntas não foi pré-registrada, então serve como indício de onde as pessoas apostam, não como previsão.

Para quem monta projeto ou time, a consequência prática é trocar a pergunta antes de comprar a ferramenta. Em vez de quanto ela acelera a etapa que já é rápida, a pergunta é onde o projeto para. Se a parada estiver em achar dado e escrever, o agente de código, pelo que este estudo mostra, não resolve esse trecho sozinho. Medir projetos concluídos, e não só iniciados, é o mínimo para saber se a ferramenta mudou algo que importa.

<div class="persona" data-audio="/audio/agente-acelera-o-comeco-ciencia-social-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Caio">
    <img src="/personas/caio.webp" alt="Retrato de Caio, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Caio</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min 3: O Caio acha que a ferramenta pegou e mesmo assim não destravou a fila, e mede time por projeto terminado, não por projeto começado. Não é a narração do texto.</small></p>
