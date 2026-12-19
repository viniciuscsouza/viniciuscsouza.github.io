---
title: "Gemini Live Duplex 1: o model card não vê capacidade nova contra os modelos de base; a conversa muda"
author: Vinicius Costa
pubDatetime: 2026-12-19T09:30:00Z
featured: false
draft: false
tags:
  - ia
  - agentes
  - gemini
description: 'O model card do Gemini Live Duplex 1 não vê capacidade nova contra os modelos de base; o anúncio vende a conversa sem turno e um benchmark no mesmo dia.'
---

Em 16 de dezembro de 2026, a Google DeepMind anunciou dois modelos de voz: o [Gemini Live 1 e o Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/). O Duplex 1 é o primeiro modelo full-duplex da casa: vê, ouve e fala ao mesmo tempo. O Live 1 é o motor de produção para agentes de voz em escala.

As model cards dos dois ([Duplex 1](https://deepmind.google/models/model-cards/gemini-live-duplex-1) e [Live 1](https://deepmind.google/models/model-cards/gemini-live-1)), publicadas no mesmo dia, dizem que, em relação ao Gemini 3.7 Flash e ao Gemini 4 Hydrogen, nenhum deles tem "meaningful new capabilities". O que mudou é a interface. Quem constrói agente de voz precisa separar esses dois conceitos antes de ler qualquer número de benchmark.

## Sumário Executivo

A Google anunciou dois modelos com papéis diferentes. O Live 1 é para produção, com 70+ idiomas, 2000+ vozes e contexto de até 128K. O Duplex 1 é o modelo de stream contínuo, com 64K de contexto e otimização primária para inglês. As model cards dizem que, contra os modelos em que se baseiam, os dois não têm capacidade nova relevante; o que muda é a interface. O [LiveAV-Bench](https://storage.googleapis.com/gweb-uniblog-publish-prod/documents/liveav-bench__evaluating_real-time_audio-visual_full-duplex_assistants.pdf), publicado no mesmo dia pelos autores do modelo, dá ao Duplex 1 um índice de 72,8, contra 47,1 a 66,6 dos outros três. O próprio paper mostra o outro lado: 29,3 de proatividade no Duplex 1, e 62,0 no "Lets you finish", contra 91,7 do GPT-Realtime-2.1. Para quem constrói, a escolha entre turno e stream vem antes de qualquer benchmark.

## Dois modelos, dois papéis

Os dois saem da mesma base: "primarily based on Gemini 3 Pro, with extended capabilities from Gemini 4 Hydrogen", dizem as cards. O Hydrogen é dependência declarada, não lançamento deste anúncio.

O Live 1 aceita áudio, imagem, vídeo e texto, com até 128K de contexto, e devolve áudio e texto com até 64K. Está no AI Studio, na Gemini API e no app Gemini para celular; o anúncio fala em 70+ idiomas e 2000+ vozes.

O Duplex 1 recebe áudio e vídeo contínuos, com até 64K de contexto, e devolve áudio e texto contínuos. Está no AI Studio e na Gemini API, pela Live Interactions API (v1beta), com chamadas de ferramenta assíncronas e grounding na Busca Google. Não está no app Gemini. A card diz que ele é "primarily optimized for English" e que outros idiomas "may vary"; o anúncio cita 2000+ vozes.

Números de terceiros, todos como a Google reporta: Duplex 1 em #1 no Artificial Analysis Speech-to-Speech Index (Live 1 em #3), os dois no topo do Real World VoiceEQ da Hume, 88,4% no Full-Duplex-Bench v1.5 e 88,0% do Live 1 no Tau-Bench 3.0 Voice, contra 79,2% do modelo anterior. Os dois carregam marca d'água SynthID em todo áudio.

## O model card diz o que o anúncio não diz

O anúncio mostra o que mudou. A model card mostra o que foi medido. Na seção de Frontier Safety, a Google diz que o Gemini 3.7 Flash e o Gemini 4 Hydrogen não atingiram nenhum Tracked or Critical Capability Level, e completa: "Our assessments have shown that Gemini Live Duplex 1 does not have meaningful new capabilities or material increases in performance compared to Gemini 3.7 Flash or Gemini 4 Hydrogen". A mesma frase está na card do Live 1.

A avaliação se apoia nos modelos de base "due to the extended capabilities". Contra eles, o model card não identifica capacidade nova relevante; o que sobra é a mudança de interface.

A card traz três linhas: o corte de conhecimento é janeiro de 2025, cerca de 23 meses antes da publicação; a versão com capacidades estendidas "may use more tokens to maximize performance"; e há "occasional slowness or timeout issues". Para quem faz orçamento, essas linhas pesam mais que o título do anúncio.

## O turno acaba: stream contínuo

O Duplex 1 roda três trilhas em paralelo: o seu vídeo, o seu áudio e a voz do modelo. Nenhuma para as outras. Você pode dizer um "mm-hmm" sem fazer o modelo parar, e ele responde com sinais de escuta. Ele também pode interromper o próprio raciocínio para corrigir um erro que viu na tela, e cede a fala quando você redireciona. O anúncio diz que o modelo "keeps watching even while it speaks". Benchmarks de áudio isolado não medem isso.

## O benchmark que nasceu com o modelo

No mesmo dia, a Google DeepMind publicou o LiveAV-Bench: 861 fitas (16,4 horas), 1.944 momentos pontuados, 13 cenários e 542 vídeos de origem. O paper é dos autores do modelo. As fitas usam usuários sintéticos (30 vozes, oito estilos de fala); o juiz é um LLM que concorda com anotadores humanos em 78,6% dos julgamentos, contra 79,8% entre os humanos. Os dois Gemini rodaram com thinking_level=medium.

    Modelo                       Natural  Smart  Fast   Índice  Primeiro áudio (mediana)
    Gemini Live Duplex 1           75,2    62,3   93,2   72,8    0,6 s
    Gemini Live 1 (vídeo pro.)     60,2    63,7   88,7   66,6    0,8 s
    Qwen3.8-Omni                   44,9    45,4   58,4   47,6    1,6 s
    GPT-Realtime-2.1               48,7    51,0   37,6   47,1    2,2 s

No Natural, o Duplex 1 fica de 14,9 a 30,3 pontos à frente das APIs por turno. No Smart, os dois Gemini empatam (62,3 contra 63,7, p = 0,40). No índice, o Duplex 1 leva 6,2 pontos sobre o Live 1 com vídeo proativo. Os tempos foram medidos de um único cliente na Europa, sem descontar a ida e volta da rede.

## O outro lado que o paper mede

O paper diz que a proatividade é "the single largest bottleneck across every evaluated system". O Duplex 1 marca 29,3 nela, e o Live 1 com vídeo proativo, 22,7. Qwen3.8-Omni e GPT-Realtime-2.1 ficam em 0,4 e 0,7, porque as APIs por turno não expõem um gatilho de vídeo proativo. Quando o modelo está falando, os dois Gemini caem para 20,8 a 22,9 nos alertas; quando o usuário fala, para 0,0 a 8,8.

O trade-off aparece nas medidas de turno. Em "Lets you finish", o Duplex 1 tem 62,0, contra 91,7 do GPT-Realtime-2.1. Em "Yields to barge-in", tem 64,0, com parada mediana de 1,11 s, contra 99,7 do Live 1 com vídeo proativo, com 0,24 s. Nos distratores, o quadro se inverte: o Duplex 1 segue a fala com 97,0 em backchannels, contra 53,6 do Live 1 com vídeo proativo.

## O que eu tiro disso

A distinção que eu levo é entre capacidade e interface. O anúncio vende a interface; a card, contra os modelos de base, não vê capacidade nova relevante. Em vez de "ficou mais inteligente?", a pergunta útil é "meu caso pede stream ou turno?".

O benchmark é piso, não prova: mostra que a interface funciona nos cenários que a equipe escolheu. Se o seu produto tem fala de fundo ou pausas longas de cliente, o número que importa é o que você mede com as suas gravações.

Pelos [preços oficiais](https://ai.google.dev/gemini-api/docs/pricing) de 19/12, o Duplex 1 cobra US$ 0,09 por minuto de sessão em áudio (US$ 0,105 com vídeo a 1 FPS) mais US$ 1,50/US$ 7,50 por milhão de tokens de thinking; o Live 1 cobra US$ 0,005/min de áudio na entrada e US$ 0,018/min na saída. Nos dois, o cache implícito dá 95% de desconto. Meça a duração média da sua sessão antes de escolher.

## O que fica de fora

- O Duplex 1 não está no app Gemini; lá entrou o Live 1, na atualização que, segundo o anúncio, age no que você mostra e termina a tarefa depois que você desliga.
- O LiveAV-Bench é dos autores do modelo, com usuários sintéticos e juiz LLM.
- Os números de Artificial Analysis, Hume, Full-Duplex-Bench v1.5 e Tau-Bench 3.0 estão aqui como a Google os reporta; não conferi nos sites de origem.
- O desconto de 95% vale para o token em cache, não para a fatura.

## Conclusões

Para quem constrói em português, a resposta é curta: o Duplex 1 é otimizado para inglês, e só o Live 1 o anúncio promete em 70+ idiomas. Para quem constrói em inglês, a decisão é de produto: onde o usuário precisa terminar a frase em paz, a API por turno ainda ganha no paper; onde o produto vive de vídeo ao vivo e diálogo contínuo, o Duplex 1 é o único dos quatro avaliados que passa de 70 no índice.

## 📎 Fonte Original

- Anúncio: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/
- Model card do Gemini Live Duplex 1: https://deepmind.google/models/model-cards/gemini-live-duplex-1
- Model card do Gemini Live 1: https://deepmind.google/models/model-cards/gemini-live-1
- Paper do LiveAV-Bench: https://storage.googleapis.com/gweb-uniblog-publish-prod/documents/liveav-bench__evaluating_real-time_audio-visual_full-duplex_assistants.pdf
- Preços: https://ai.google.dev/gemini-api/docs/pricing

<div class="persona" data-audio="/audio/gemini-live-duplex-1-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Vicente">
    <img src="/personas/vicente.webp" alt="Retrato de Vicente, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Vicente</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 1 min 58: Vicente defende que a decisão de quando o modelo fala saiu do código do cliente e passou para dentro do modelo, e que isso se mede com duas taxas no seu tráfego. Não é a narração do texto.</small></p>
