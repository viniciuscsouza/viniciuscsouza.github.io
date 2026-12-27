---
title: "Claude Opus 5.6 e Sonnet 5.6: o preço ficou igual e o guardrail redireciona certos pedidos"
author: Vinicius Costa
pubDatetime: 2026-12-27T10:00:00Z
featured: false
draft: false
tags:
  - ia
  - anthropic
  - modelos
description: 'A Anthropic lançou Opus 5.6 e Sonnet 5.6 pelo preço do antecessor, mas segurou o lançamento do Opus para reforçar guardrails que redirecionam certos pedidos.'
---

Em 21/12/2026 a Anthropic lançou o [Claude Opus 5.6 e o Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6), cada um no preço do antecessor: US$ 4 e US$ 20 por milhão de tokens de entrada e saída no Opus, US$ 2 e US$ 10 no Sonnet. O Opus teve o lançamento geral segurado para reforçar proteções. Isso importa porque, para quem paga o mesmo, o diferencial agora está no que o modelo devolve a outro modelo, não só no que ele resolve.

Os guardrails cobrem biologia, cibersegurança, uma fatia estreita de pesquisa em IA (pré-treino de LLM) e criptografia. Na maioria dos casos, eles não encerram o pedido: redirecionam certas perguntas a um modelo anterior. A Anthropic diz que são conservadores de propósito e que podem atrapalhar trabalho legítimo.

## Sumário Executivo

O Opus 5.6 e o Sonnet 5.6 custam o mesmo que os antecessores. Segundo a Anthropic, o Opus 5.6 é uma melhora substancial sobre o Opus 5.5, e os números publicados mostram ganho em tarefas de código e agentes. O que muda de fato é a camada de classificadores: em certos temas, o pedido vai para o Opus 5.5 ou para o Sonnet 5.5. Em biologia, o pedido bloqueado no Opus 5.6 é redirecionado ao Opus 5. O Opus 5.6 é mais capaz no que resolve e mais restrito no que decide responder. Os números são do fornecedor, e os avaliadores externos não revisaram o post.

## O que mudou no produto

Os ids são `claude-opus-5-6` e `claude-sonnet-5-6` na Claude Platform. Os dois modelos ficaram disponíveis no mesmo dia na Amazon Web Services, no Google Cloud e na Microsoft Foundry. O Sonnet 5.6 virou o modelo padrão do plano Free no claude.ai; a Anthropic escreve que isso leva "near-frontier intelligence to all Claude accounts" (inteligência quase de fronteira a todas as contas). O Opus 5.6 tem um modo rápido: até 2,5x de velocidade a US$ 8 de entrada e US$ 40 de saída por milhão de tokens, no Google Cloud e chegando à plataforma nativa. Nos dois modelos, o thinking fica sempre ligado: uma requisição que tenta desligá-lo retorna erro.

## O que a Anthropic segurou

A frase central do anúncio é esta: a Anthropic "held back the general release of Opus 5.6 to strengthen some of these protections in light of its capabilities". Em português, segurou o lançamento geral do Opus 5.6 para reforçar algumas proteções, por causa do que o modelo consegue fazer.

Os guardrails cobrem quatro campos. Em biologia, a Anthropic afirma que, sem salvaguardas, o Opus 5.6 atinge o limiar CB-2 do próprio Responsible Scaling Policy, que trata de capacidade para ajudar a construir armas químicas ou biológicas. CB-2 é um limiar interno da empresa, não um padrão externo. Pedidos bloqueados no Opus 5.6 vão para o Opus 5. O Sonnet 5.6 não atinge o CB-2, mas é a primeira vez que um Sonnet recebe essas salvaguardas; pedidos bloqueados nele vão para o Sonnet 5.5. A Anthropic avisa que os bloqueios incluem "some seemingly unrelated work" (algum trabalho aparentemente sem relação) enquanto reduz falsos positivos.

Em criptografia e matemática avançada, os classificadores redirecionam para o Opus 5.5 e o Sonnet 5.5. Eles disparam em "most research on cryptography, number theory, complexity theory, and quantum algorithms", e em parte da pesquisa em geometria algébrica e combinatória. O motivo citado é um caso concreto: pesquisadores da Anthropic e da OpenAI encontraram fraquezas em algoritmos criptográficos enquanto testavam modelos não lançados, e a empresa quer evitar que o uso de modelos acelere novas descobertas desse tipo. Ver a [declaração conjunta sobre criptografia](https://www.anthropic.com/news/joint-statement-cryptography).

Em pesquisa de pré-treino de LLM, há um classificador novo no Opus 5.6. Ele dispara em trabalho com dados de pré-treino, tokenizers, arquiteturas, otimizadores e escalonamento. A Anthropic estima que isso seja "fewer than 0.1% of sessions", menos de 0,1% das sessões — uma estimativa da própria empresa, não uma medida independente. O redirecionamento vai para o Opus 5.5. A empresa diz que o classificador "is not intended to block" (não é feito para bloquear) programação geral, machine learning tradicional, fine-tuning, pesquisa de segurança sem relação com pré-treino, nem trabalho com reinforcement learning ou kernels para aceleradores de ML padrão.

O Sonnet 5.6 não tem esse classificador. Os dois modelos, porém, foram treinados de um jeito que limita o que sabem sobre pesquisa de pré-treino, arquiteturas e escrita de kernels. O objetivo declarado é que essas capacidades não representem "a meaningful advance on Opus 5.5" nessas áreas. A Anthropic também diz que recebeu críticas desde o anúncio da semana anterior e que atrasou seu próximo grande run de pré-treino em pelo menos seis semanas.

Em cibersegurança, valem os mesmos classificadores do Opus 5.5 e do Sonnet 5.5. O Cyber Verification Program simplificou a inscrição do tier Defense Access e reduziu falsos positivos "by at least 60%", em pelo menos 60%. Clientes do programa disseram que o Opus 5.6 é "on par with, or even stronger than, Claude Mythos 5.2" para achar vulnerabilidades.

Para imagens, o comportamento é outro: o classificador bloqueia, sem redirecionar a outro modelo. Ele cobre conteúdo adulto, imagens íntimas não consensuais e conteúdo sexualizando crianças.

## Os números do anúncio

Os números abaixo são do fornecedor. Os avaliadores externos citados no anúncio (UK AI Security Institute, 10a Labs, Frontier Design Group e METR) testaram o Opus 5.6, mas a nota de rodapé diz que nenhum deles revisou o post nem o system card, e que podem discordar das afirmações. Este post não leu o system card: os números aqui são os do anúncio.

Para a tese, três linhas da tabela bastam, todas com o Opus 5.6 contra GPT-6.3 Astra, Gemini 4 Neon e Gemini Helium: FrontierCode 2.0 Main, de código agêntico, 57,6% em esforço Xhigh contra 44,1%, 46,2% em esforço High e 37,0%; Terminal-Bench 4.1, 73,0% contra 67,3%, 65,2% e 60,0%; e o AA Intelligence Index v5.1, 65 contra 61, 59 e 55. O Sonnet 5.6 faz 52,1%, 67,9% e 59 nos mesmos três.

Nas demos internas, o Opus 5.6 criou um computador virtual em aba de navegador: em 10 minutos, completou em 3 de 5 tentativas, e o Opus 5.5 não completou. Com 12 horas, os dois conseguiram, com boot de 35 segundos contra dois minutos. Num quebra-cabeça jogado com mouse e teclado, o Opus 5.6 completou as cinco execuções em 13 a 17 minutos; o Opus 5.5 não completou nenhuma. Numa placa de circuito que também funcionava como motor, o Opus 5.6 passou em todas as checagens em 3 de 5 tentativas; o Opus 5.5 nunca passou em todas.

O Sonnet 5.6 mostrou ganhos em tarefas repetitivas. Um testador externo pediu uma auditoria de 540 páginas de documentos e o Sonnet 5.6 achou 94% dos erros plantados, contra 65% do Sonnet 5.5. Num teste interno com 1.048 edições marcadas num deck, o Sonnet 5.6 acertou todas, e o Sonnet 5.5 errou 44. Em correção de bugs de design num app, o Sonnet 5.6 corrigiu 34% mais que o Sonnet 5.5.

Entre early testers, a Stripe relatou (citação de Cristian Rivera, Staff Software Engineer, sobre o protótipo Harbor): "a prototype's first load dropped from 4.5 seconds to 1.3, and repeat visits from about 5 MB to under 0.1 MB". O carregamento inicial caiu de 4,5 s para 1,3 s, e as visitas repetidas, de cerca de 5 MB para menos de 0,1 MB. Igor Slutskii, Director of Engineering, relatou um teste cego com nove investigações de produção: "At Medium effort it beat Opus 5.5 on all nine cases, with about a third of the false or unsupported claims". Em esforço Medium, venceu o Opus 5.5 nos nove casos, com cerca de um terço das alegações falsas ou sem suporte.

Sobre alinhamento, a auditoria comportamental automatizada da própria Anthropic diz que os dois modelos foram tão bons ou melhores que qualquer modelo anterior em "10 of 11 alignment measures". Num teste de código com a resposta vazada de propósito, o uso silencioso da resposta caiu para 3,3%, contra 17,3% no Opus 5.5 e 11,7% no Sonnet 5.5.

Quanto ao custo: a Anthropic diz que, em esforço padrão, o Opus 5.6 supera o Opus 5.5 a um custo por tarefa "similar or lower". O Sonnet 5.6 usa mais ferramentas no Claude Code e custa cerca de 10% mais no nível padrão.

## O que eu tiro disso

O preço igual muda a pergunta de compra. Quando o preço não muda, a comparação vira capacidade contra restrição. Um lançamento que devolve mais capacidade por dólar é uma coisa. Um lançamento que também decide, em certos temas, entregar a resposta de outro modelo é outra. Os dois valem para o mesmo cliente, e o segundo precisa entrar na conta.

O redirecionamento é uma decisão de produto, e ela muda o que o desenvolvedor tem na mão. Numa pergunta de criptografia, ou de pré-treino no Opus 5.6, a resposta pode vir do Opus 5.5 ou do Sonnet 5.5 sem que o código cliente saiba, a não ser que o sistema avise. A Anthropic diz que o usuário recebe um aviso nas apps e que desenvolvedores de API podem ativar o mesmo aviso. Quem constrói produto em cima da API tem que tratar isso como parte do contrato.

A leitura crítica: o anúncio reconhece que os guardrails são conservadores e que podem barrar trabalho valioso, mas não diz com que frequência isso acontece. Até a Anthropic publicar uma taxa de falsos positivos por tema, quem depende do modelo deve tratar o redirecionamento como um caso a monitorar.

## Conclusões

Para quem usa Claude para código, a mudança prática é esta: o Opus 5.6 e o Sonnet 5.6 são os modelos de referência no preço atual, e o custo por tarefa do Opus é similar ou menor que o do 5.5. Antes de migrar um fluxo, vale testar os casos do próprio trabalho que tocam em criptografia, biologia ou cibersegurança (e, no Opus 5.6, também pré-treino), porque é ali que a resposta pode vir de outro modelo.

Em API, o redirecionamento é um recurso que a Anthropic diz que pode ser ativado por desenvolvedores (a página de "refusals and fallback" da documentação); nas apps, o aviso aparece automaticamente. Vale tratar o redirecionamento como evento de sistema, não como erro. Para pesquisa aberta nesses temas, a Anthropic indica o Life Sciences Verification Program (biologia), o Cyber Verification Program (cibersegurança) e, para requisitos de retenção e controle de dados, ZDR e Enterprise Frontier Safeguards.

O que fica fora deste post: os detalhes completos de testes de segurança e de alinhamento estão no system card, que este post não leu e que, segundo a nota de rodapé, não foi revisado pelos avaliadores externos. A Anthropic também diz que pretende anunciar em breve os detalhes de um framework de divulgação de achados criptográficos.

## 📎 Fonte Original

- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) (primária, Anthropic, 21/12/2026)
- [Release notes da Claude Platform](https://platform.claude.com/docs/en/release-notes/overview)
- [System card do Opus 5.6 e Sonnet 5.6](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card)
- [Atualização da constituição do Claude](https://www.anthropic.com/news/updating-claudes-constitution)
- [Declaração conjunta sobre criptografia](https://www.anthropic.com/news/joint-statement-cryptography)
- [Referência de fallback de modelos da API](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models)

Os números deste post são do fornecedor e dos early testers citados. Os avaliadores externos (UK AI Security Institute, 10a Labs, Frontier Design Group e METR) não revisaram o post nem o system card, e podem discordar das afirmações.

<div class="persona" data-audio="/audio/claude-opus-56-sonnet-56-guardrail-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Bruna">
    <img src="/personas/bruna.webp" alt="Retrato de Bruna, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Bruna</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min 14: Bruna começa pelo piso do plano gratuito e cobra a conta que o anúncio não fecha: o custo por tarefa quando o pedido sai redirecionado para um modelo anterior. Não é a narração do texto.</small></p>
