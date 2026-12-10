---
author: Vinicius Costa
pubDatetime: 2026-12-10T22:00:00Z
title: "O modelo é a parte descartável: o que guardar para a IA local não virar uma pasta de downloads"
description: "Três camadas, um runtime e um cofre verificado: como escolher modelos de pesos disponíveis por hardware e licença, não por ranking."
tags: [ia, pesos-abertos, infraestrutura, local, privacidade]
---

## Sumário Executivo

Em 9 de dezembro, os deputados Josh Gottheimer e John Moolenaar apresentaram o TRACE Act, o H.R. 11301. O projeto exigiria de plataformas como Hugging Face e GitHub o registro de quem sobe ou baixa modelos de IA, agentes e ferramentas de hacking ligados a adversários estrangeiros, incluindo a China. É projeto de lei, não lei. Foi encaminhado à Comissão de Energia e Comércio, e o texto ainda não estava publicado no Congress.gov em 10 de dezembro.

A reação natural é baixar tudo agora. Eu acho a reação errada. O modelo é a parte perecível; o que continua útil é o stack: pesos, tokenizador, configuração, licença, quantização, runtime, hardware e um teste de aceitação. Vinte modelos sem esse conjunto não são um cofre, são um download grande.

Este post propõe três camadas e uma política de preservação. A licença entra na escolha, não no rodapé. E os modelos sem censura entram com uma ressalva medida: reduzem recusas, mas cobram em MMLU, KL divergence e qualidade.

## O TRACE Act é um aviso, não um cronômetro

O release dos autores é explícito: plataformas como Hugging Face e GitHub teriam de registrar quem sobe e baixa modelos, agentes e ferramentas de hacking de adversários estrangeiros, incluindo a China. O Semafor, que noticiou o texto antes da apresentação, descreve um “know your customer” para modelos: o Departamento de Comércio escreveria as regras, os modelos cobertos incluiriam os ligados a países de preocupação, como China, Irã e Coreia do Norte, e haveria um limiar de tamanho ou capacidade a definir. As multas citadas são de até US$ 50 mil para plataformas e US$ 10 mil para usuários.

Nada disso é lei. O Congress.gov registra a introdução em 9 de dezembro, o encaminhamento à Comissão de Energia e Comércio e, em 10 de dezembro, que o texto ainda não havia sido recebido. O projeto pode elevar a burocracia e o custo de conformidade das plataformas, não muda a matemática de rodar um arquivo local. Se passar, baixar um modelo coberto pode ficar mais burocrático. Não há evidência, até agora, de que ele altere a execução de um arquivo que já está no disco.

## O modelo é a parte perecível

A cada mês, um modelo novo lidera a tabela. O que não muda é o procedimento: escolher pelo que cabe no hardware, verificar a proveniência, medir o custo da quantização, guardar o original e manter um runtime que não te prende. Chamo esse conjunto de stack: pesos, tokenizador, configuração, licença, quantização, runtime, hardware e teste de aceitação. O modelo é uma dessas peças, e é a que envelhece mais rápido.

A pergunta útil não é “qual é o melhor modelo”. É “qual conjunto eu consigo verificar, rodar e restaurar daqui a seis meses”. Um modelo que você não consegue restaurar é um arquivo grande; um que você não consegue medir é uma opinião.

## Três camadas, não vinte modelos

### Camada 1: o 9B do dia a dia

Para 8 GB a 16 GB de memória, o alvo é um modelo que responde rápido e faz bem escrita, extração e conversa. O Ornith 1.5 9B oficial tem 9,65 bilhões de parâmetros, licença MIT, Q4_K_M de 5,78 GB, Q8_0 de 9,79 GB e um projetor de visão de 0,92 GB; os arquivos estão em `ornith-ai/Ornith-1.5-9B-GGUF`. A alternativa uncensored é `mradermacher/Ornith-1.5-9B-uncensored-GGUF`, quantização do `junafinity/Ornith-1.5-9B-uncensored`, que se declara Apache 2.0; é outro modelo, não o oficial.

### Camada 2: o 27B–35B de qualidade

O Qwen3.8-27B é denso, tem 27 bilhões de parâmetros, contexto nativo de 262.144 tokens e licença Apache 2.0. O Q4_K_M fica em 16,55 GB, com um projetor de visão de 0,93 GB. Em 24 GB, é confortável; em 16 GB, só com offload e paciência.

O Qwen4-35B-A3B é mais interessante e mais fácil de errar. O cartão diz 35 bilhões com 3 bilhões ativados, mais 20 bilhões de n-gram embedding e 2 bilhões de MTP. O Q4_K_XL tem 24,72 GB e a tabela de n-gram tem 11,52 GB, que o llama.cpp carrega junto. São 36,24 GB de pesos, mais 0,90 GB de visão e o KV. Ativar 3 bilhões por token reduz o compute, não a memória residente.

Esse é o erro que mais aparece nos guias de hardware: contar parâmetro ativo como tamanho do modelo. Em um MoE, todos os experts precisam estar disponíveis; o ativo é o que passa pela conta por token. Com 24 GB de VRAM e 32 GB de RAM, o 35B-A3B roda com offload. Com só 24 GB, não.

### Camada 3: o especialista

Para código, o Qwen3-Coder-Next tem 80 bilhões totais, 3 bilhões ativos, 262.144 tokens de contexto e licença Apache 2.0. O Q4_K_M oficial tem 48,4 GB. Em 64 GB de memória unificada, começa a fazer sentido; em 48 GB, não cabe.

Para 128 GB de memória unificada, o Qwen3.8-Flash-Next é o outro extremo: 125 bilhões de parâmetros, 6 bilhões ativos, mais 51 bilhões de n-gram e 4 bilhões de MTP. O IQ3_S oficial, do ISTA-DASLab, tem 83,62 GB mais 0,91 GB do projetor de visão, 84,53 GB. A licença do modelo é a Qwen Community 1.0, não Apache. O abliterated do SC117 é outro artefato, com 83,86 GB de IQ3_S e 4,14 GB de MTP; não misture os dois.

### O que preservar, não o que rodar

Isso não é uma quarta camada; é a política do cofre. Kimi K3.1 Pro (classe 3T, licença própria), DeepSeek V4.1 Flash (763 bilhões, MIT), GLM-5.3 Flash (320 bilhões totais, 18 bilhões ativos, MIT) e GPT-OSS 120B (117 bilhões totais, 5,1 bilhões ativos, Apache 2.0) são referências. Guarde o cartão, a licença e o hash; rodar no laptop é outra atividade. A licença define redistribuição, uso comercial e derivados; leia o texto, não só o selo.

## O imposto do uncensored

“Uncensored”, “abliterated” e “heretic” não são sinônimos. A família abliterated projeta a direção de recusa para fora das ativações; o Heretic automatiza a busca por camadas e intensidade; outras variantes editam tensores ou camadas específicas. São intervenções diferentes, com custos diferentes.

Os números abaixo são dos model cards, não validação independente. O Qwen4-35B-A3B Uncensored Heretic v2, do OS-Software, reduz as recusas de 206/208 para 17/208. O MMLU cai de 81,58% para 80,54%. O HumanEval sobe de 90,04% para 93,90%. O KL divergence contra o original fica em 0,0565 no japonês e 0,0704 no inglês. O HumanEval subir enquanto o MMLU cai é um desvio, não uma melhoria geral.

O Qwen3-Coder-Next Uncensored Heretic, do llmfan46, reduz as recusas de 100/100 para 8/100 com KL de 0,1488. O Huihui 27B se chama de “crude, proof-of-concept”; o SC117 troca 144 tensores em um modelo já quantizado. São derivados, não o original.

A regra que eu usaria: baixe o derivado só quando a recusa for o bloqueio real do seu caso; guarde o original, isole o runtime e meça no seu conjunto. O número do publicador não é o seu.

## A conta de memória que o guia erra

A conta:

```text
memória ≈ pesos + KV cache + overhead do runtime + visão + MTP
```

Os pesos saem do tamanho do arquivo, não do nome do modelo. Q4_K_M fica perto de 4,9 bits por peso; IQ3_S, perto de 3,66; Q8_0, perto de 8,5; BF16, 16. O KV cache cresce com o contexto e depende da arquitetura: atenção completa cresce por token; janela deslizante tem teto; camadas lineares custam pouco. Em contexto de 1M, o KV pode dominar. Some o projetor de visão e o MTP quando o pacote os separa.

A lista abaixo é memória total disponível para o modelo, somando VRAM e RAM. Offload troca velocidade por capacidade.

- 8–12 GB: 9B em Q4, contexto curto.
- 16 GB: 14B em Q4; 27B em Q4 só com offload.
- 24 GB: 27B em Q4/Q5.
- 32 GB: 27B em Q6; Q8 só com contexto curto e sem visão; 35B-A3B só com offload para a RAM.
- 48 GB: 35B-A3B em Q4 (36,24 GB + 0,90 GB de visão + KV), contexto moderado.
- 64 GB de memória unificada: 80B-A3B em Q4 apertado (48,4 GB + KV).
- 96 GB: 80B-A3B em Q4 com folga; 125B em IQ3 no limite (84,53 GB + KV).
- 128 GB: 125B em IQ3 com folga.
- 256 GB ou mais: 125B/320B com offload; 763B e 3T são data center.

“Cabe exatamente” não cabe. Deixe 1–2 GB de folga, mais o KV do contexto que você vai servir.

## O runtime é a peça que você não quer trocar

O modelo muda; o endpoint não deveria. Escolha um runtime que fale OpenAI-compatible e faça todo o resto apontar para ele. “OpenAI-compatible” cobre o básico; tool calling, visão, template de conversa e streaming variam. Teste o que você usa.

- **LM Studio** e **Ollama**: começar, testar GGUF e rodar em background.
- **llama.cpp**: controle fino de quantização, offload e contexto; **vLLM** e **SGLang**: serving de alta vazão.
- **Open WebUI**: interface; **OpenCode**: agente de código.

Para começar, LM Studio ou Ollama; para servir a casa, vLLM ou SGLang; para código, OpenCode em cima do endpoint. Anote a versão do runtime no manifesto.

## O cofre

O cofre não é uma pasta de downloads. É uma estrutura com manifesto, hash e licença. Algo assim:

```text
vault/
  models/
    qwen3.8-27b/
      official/      # safetensors, tokenizer, config, LICENSE, README
      gguf/          # Q4_K_M, mmproj
      manifest.json
  runtimes/
  licenses/
  tests/
```

O manifesto guarda repositório, revisão, arquivo, SHA-256, tamanho, licença, quantização, data, URL canônica, versão do runtime, argumentos de inicialização, template de conversa, contexto usado, hardware e resultado do teste. O `hf download` baixa para uma pasta local; o `sha256sum` confere o arquivo exato contra o SHA-256 publicado para aquele arquivo e revisão. Se o hash não bate, o arquivo não entra.

Guarde o original em safetensors, o tokenizador, o `config.json`, a licença e o README. O GGUF é derivado. Se um dia você quiser requantizar, fine-tunar ou auditar, o original é o que permite. O Q4 é o que roda hoje.

A regra de backup é 3-2-1: três cópias, dois meios, uma offline. Um SSD para trabalhar, um HD externo e uma cópia que não depende de conta. Teste a restauração uma vez; um backup nunca restaurado é uma esperança.

## Conclusões

O TRACE Act não é o fim dos pesos disponíveis. É um aviso de que o acesso pode ficar mais caro e mais documentado. A resposta certa não é baixar 2 TB no impulso; é montar um cofre pequeno que você sabe verificar, rodar e restaurar.

A lista de modelos muda. O stack fica. O que você quer é um conjunto que continue seu quando o próximo topo da tabela chegar.

## 📎 Fontes

Primárias:

- [Release do TRACE Act](https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools), Josh Gottheimer e John Moolenaar, 9 de dezembro de 2026.
- [H.R. 11301](https://www.congress.gov/bill/119th-congress/house-bill/11301), Congress.gov, 119º Congresso, introduzido em 9 de dezembro de 2026.
- [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) e [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B), Qwen.
- [Qwen3-Coder-Next](https://huggingface.co/Qwen/Qwen3-Coder-Next) e [Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next), Qwen.
- GGUF de referência: [Qwen4-35B-A3B (unsloth)](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF), [Qwen3-Coder-Next](https://huggingface.co/Qwen/Qwen3-Coder-Next-GGUF), [Qwen3.8-27B (unsloth)](https://huggingface.co/unsloth/Qwen3.8-27B-GGUF) e [Qwen3.8-Flash-Next GSQ-RCO (ISTA-DASLab)](https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF).
- [Kimi K3.1 Pro](https://huggingface.co/moonshotai/Kimi-K3.1-Pro), [DeepSeek V4.1 Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017) e [GLM-5.3 Flash](https://huggingface.co/zai-org/GLM-5.3-Flash).
- [GPT-OSS 120B](https://huggingface.co/openai/gpt-oss-120b), OpenAI.
- [Ornith 1.5 9B](https://huggingface.co/ornith-ai/Ornith-1.5-9B) e [Ornith 1.5 9B GGUF](https://huggingface.co/ornith-ai/Ornith-1.5-9B-GGUF), ornith-ai; [variante uncensored](https://huggingface.co/mradermacher/Ornith-1.5-9B-uncensored-GGUF), mradermacher, sobre [junafinity/Ornith-1.5-9B-uncensored](https://huggingface.co/junafinity/Ornith-1.5-9B-uncensored).
- [Qwen4 Heretic v2](https://huggingface.co/OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v2-GGUF), OS-Software; [Qwen3.8-27B abliterated](https://huggingface.co/huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF), Huihui AI; [Qwen3-Coder-Next uncensored](https://huggingface.co/llmfan46/Qwen3-Coder-Next-Uncensored-Heretic-GGUF), llmfan46; [Qwen3.8-Flash-Next abliterated](https://huggingface.co/SC117/Qwen3.8-Flash-Next-GSQ-RCO-abliterated-GGUF), SC117.
- [Hugging Face CLI](https://huggingface.co/docs/huggingface_hub/guides/cli) e [llama.cpp quantize](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md).
- [Heretic](https://heretic-project.org/) e [Refusal in Language Models Is Mediated by a Single Direction](https://arxiv.org/abs/2406.11717), Arditi et al.

Secundária:

- [Bipartisan duo wants to trace AI model use](https://www.semafor.com/article/12/09/2026/bipartisan-duo-wants-to-trace-ai-model-use), Semafor, 9 de dezembro de 2026.

Ferramentas:

- [LM Studio](https://lmstudio.ai/), [Ollama](https://ollama.com/), [llama.cpp](https://github.com/ggml-org/llama.cpp), [Open WebUI](https://github.com/open-webui/open-webui), [OpenCode](https://github.com/anomalyco/opencode), [vLLM](https://github.com/vllm-project/vllm), [SGLang](https://github.com/sgl-project/sglang).

Os números dos derivados uncensored são resultados publicados nos model cards, não uma validação independente. Os tamanhos de memória vêm dos GGUF oficiais quando disponíveis; nos derivados, do repositório indicado.

<div class="persona" data-audio="/audio/modelo-e-a-parte-descartavel-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Bruna">
    <img src="/personas/bruna.webp" alt="Retrato de Bruna, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Bruna</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min 27: Bruna começa pelo que mudou no disco, não no benchmark, e diz o que faria antes de comprar GPU: inventário, hash e teste de restauração. Não é a narração do texto.</small></p>
