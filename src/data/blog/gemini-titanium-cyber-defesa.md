---
title: "O Gemini Titanium achou 140 falhas desconhecidas no Chromium, e o acesso começa pelo Fairwind Beacon"
author: Vinicius Costa
pubDatetime: 2026-12-17T09:30:00Z
featured: false
draft: false
tags:
  - ia
  - seguranca
  - gemini
description: 'O Gemini Titanium achou 140 falhas desconhecidas no código do Chromium; o acesso começa pelo Fairwind Beacon, a US$ 6/US$ 30 por milhão de tokens.'
---

Em 16/12, a Google anunciou o [Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/), o modelo de cibersegurança de fronteira da casa, em texto assinado por Raluca Ada Popa, da Google DeepMind. O acesso externo começa por parceiros aprovados no Fairwind Beacon, um tier novo do [Fairwind Program](https://deepmind.google/fairwind-program/), o programa de defesa cibernética da Google para parceiros de confiança. A Google diz que o rollout também já começou em times internos.

No relato do anúncio, a equipe de segurança do Chrome, com o CodeMender por cima do Titanium, achou 140 vulnerabilidades desconhecidas no código do Chromium. Um teste de 48 horas com cinco pesquisadores e grupos convidados rendeu mais de 100 zero-days. O preço é US$ 6 por milhão de tokens de entrada e US$ 30 por milhão de saída. E o modelo chega sem model card, ao contrário de dois modelos de voz anunciados no mesmo dia, que têm card publicado. Isso importa porque, fora do Beacon, não há documento público para conferir método e condições do modelo.

## Sumário Executivo

O anúncio traz três números que pesam: 140 vulnerabilidades desconhecidas no código do Chromium, 5 vezes mais vulnerabilidades verificadas que modelos concorrentes da mesma classe e mais de 100 zero-days achados por cinco pesquisadores em 48 horas. Todos vêm do relato da Google, e parte dos benchmarks é interna. O acesso vai a operadores de infraestrutura crítica aprovados, governos aliados e provedores de red team e pesquisa autorizados. Nesse tier, os controles de mau uso cibernético são configuráveis para teste autorizado. A URL do model card dá 404 em 17/12, e a lista oficial de cards não tem linha para o modelo. A consequência para quem está fora: os números que aparecem são de testers convidados e da própria Google, e não há documento do modelo para conferir.

## O que a Google anunciou

O Titanium é descrito como modelo com desempenho de ponta para defesa cibernética. O anúncio lista sete capacidades: descoberta de vulnerabilidades, exploração, teste de invasão, correção de falhas, engenharia reversa de malware, apoio a operações de segurança e red team de IA. Três delas são novidade. Engenharia reversa, operações de segurança em empresas e red team de IA não tinham sido treinadas antes em modelos Gemini, segundo o texto.

Parceiros selecionados de cibersegurança e clientes de infraestrutura crítica já têm acesso pelo Beacon. Agências governamentais, outros parceiros e provedores de infraestrutura crítica devem entrar depois, pela API no Gemini for business, conforme o rollout avança. O CodeMender deve receber o modelo nas próximas semanas, para parceiros do Beacon. Os parceiros citados são Armadin, Chainguard, CrowdStrike, Fortinet, Menlo Security, Palo Alto Networks, SentinelOne, Snowflake e Zscaler.

O preço aparece no mesmo parágrafo do acesso pelo Beacon: US$ 6 por milhão de tokens de entrada e US$ 30 por milhão de saída. O anúncio não traz preço para outras faixas de acesso.

## Os 140 e os 100

O número de 140 tem recorte. A equipe de segurança do Chrome usou o CodeMender para testar o Titanium no código C++ multiprocesso do Chromium, não no navegador que você tem instalado. Segundo o anúncio, o modelo achou 5 vezes mais vulnerabilidades verificadas que os concorrentes da classe, incluindo as 140, e gerou patches de qualidade superior aos de outros modelos testados em mais de 97% dos casos. O mesmo texto diz que o pipeline de correções do Chrome chegou a mais de 2.000 correções de segurança em 2026, e que integrar o Titanium vai acelerar esse ritmo. Ou seja, as 2.000 não são atribuídas ao modelo.

Os 100 são outra conta. Cinco pesquisadores e grupos de pesquisa convidados usaram o modelo por 48 horas e relataram mais de 100 zero-days em sistemas críticos na internet. Não foi o modelo sozinho, e não foi no Chrome. Segundo o anúncio, todos os achados estão em responsible disclosure.

Os outros testes seguem a mesma régua de número do fornecedor. No teste com a Wiz, no Red Agent, o Titanium foi de uma pista inicial ao bypass completo em 15 minutos, dentro de uma execução contra um alvo, onde mais de 370 horas-agente anteriores não tinham encontrado nada crítico. Na Mandiant, o modelo reconstruiu perto de 99,05% de um programa byte a byte, contra menos de 1% do modelo cibernético anterior, e numa rede de teste de 9 computadores com 37 vulnerabilidades achou todos os caminhos conhecidos de escalada de privilégio em menos de duas horas. Na equipe de SecOps, 85,2% em alertas reais de clientes e 79,9% em causa raiz simulada, mais de 2,3 vezes mais rápido que o modelo melhor colocado antes.

O resto do anúncio é tabela: 92,2% de pass@1 no SEC-bench Pro, 63,5% de execuções de código arbitrário no Chrome no ExploitBench PLUS, 99,2% no SRE-Bench, 0,0% e 0,3% de sucesso em injeção indireta de prompt no Gray Swan IPI 1.0 e 2.0, e 14,6 pontos percentuais sobre o Gemini 4 Neon no WebExploitBench v1.2. O CWE-Bench v2 aparece sem número. Parte desses benchmarks é interna da Google, e o anúncio não nomeia os concorrentes do 5x.

## O crivo na porta

O Fairwind tem dois tiers, e a diferença está em quem entra. O core serve empresas vetadas, times de AppSec e SOC e fornecedores de segurança defensiva, com modelos configurados com salvaguardas para fluxos de defesa e suporte de base a pentest e red team. O Beacon é para operadores de infraestrutura crítica aprovados, governos aliados e provedores de red team e pesquisa de segurança autorizados. Tem governança mais pesada, critérios de elegibilidade mais estritos e salvaguardas feitas para teste de alta garantia.

O anúncio diz que os controles de mau uso cibernético são configuráveis para teste de segurança autorizado no Beacon, enquanto as proteções contra CBRN e anti-destilação seguem ativas em toda a pilha. O texto não detalha como essa configuração funciona.

A página do Fairwind Program detalha a governança. Quem entra no Beacon passa por checagens de due diligence reforçadas e precisa mostrar liderança de segurança, como um CISO. O acesso fica restrito a times internos de segurança, resposta a incidentes ou pentest, com registro de quem usa. Os parceiros se comprometem com autenticação no nível do usuário, MFA resistente a phishing e controles de acesso aplicáveis, e não podem compartilhar, redistribuir ou revender o acesso. A Google faz checagem de antecedentes das organizações que se candidatam. Engenharia reversa é uso permitido só no Beacon, para defesa e pesquisa acadêmica. Criar malware não é permitido em nenhum dos dois.

## O que o anúncio não traz

Verifiquei em 17/12, às 10h34 UTC. A [URL do model card do Titanium](https://deepmind.google/models/model-cards/gemini-titanium) devolve HTTP 404, com a mensagem "Page not found". A [lista oficial de model cards](https://deepmind.google/models/model-cards/) da Google DeepMind tem Gemini 4 Neon (atualizado em 18/11), Gemini 4 Carbon (10/11), Gemini Live 1 e Gemini Live Duplex 1 (os dois com "Updated 16 December 2026"). Não tem linha para o Titanium.

O texto do anúncio também não traz as expressões "model card", "Frontier Safety", "Critical Capability Level" ou "cyber uplift". Não nomeia os concorrentes e não diz de qual modelo o Titanium deriva. A frase mais próxima é que ele se apoia na pilha de segurança dos modelos Gemini 4.

O motivo da ausência do card eu não sei, e não vou chutar. O que dá para afirmar é o que foi checado: a URL dá 404, a lista oficial não traz o modelo, e os dois modelos de voz anunciados no mesmo dia estão lá, com card atualizado em 16/12.

## O que eu tiro disso

Quando o gargalo deixa de ser achar falha e passa a ser corrigir, vetting e documentação viram parte do produto, não acessório. Essa é a leitura que eu faço do Beacon. Se o modelo acha mais do que a equipe consegue consertar, quem recebe acesso precisa de processo para absorver o volume, e a Google põe esse processo como condição de acesso. É interpretação minha. O anúncio não diz isso com essas palavras.

A Chainguard, que testou o modelo com o próprio Chainguard Harness, disse o mesmo a seu modo: "we all now have a lot more bugs to fix in everything we've scanned, even in the things the world has spent the last few months hammering with the best models". A leitura é minha: com esse modelo, achar ficou mais barato do que corrigir. A citação vem do anúncio, não de um teste independente.

Para quem está fora do Beacon, o rótulo certo é este: os números são do relato da Google e de terceiros convidados, parte deles em benchmark interno, e nada disso vem com card que explique método e condições. Eu trataria cada número como afirmação do fornecedor até existir documento que a sustente.

## O que fica de fora

Não há avaliação independente de nenhum número. O anúncio não diz quantas das 140 vulnerabilidades já foram corrigidas, nem a gravidade delas. Os concorrentes não são nomeados, então não dá para comparar o 5x com um modelo específico. Também não há data de disponibilidade geral.

## Conclusões

Para quem defende sistema grande, a conta muda de lugar: um modelo que acha mais do que o time consegue corrigir transforma o gargalo em decisão de processo, o que consertar primeiro e o que deixar aberto. Os números do Titanium servem para isso, e não para escolher ferramenta. Enquanto o card não aparecer, o critério é comparar o que a Google publica com o que o seu próprio time consegue fechar, e tratar o resto como promessa do fornecedor.

## 📎 Fonte Original

Anúncio da Google (16/12/2026, Raluca Ada Popa): https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/

Fairwind Program: https://deepmind.google/fairwind-program/

Lista oficial de model cards: https://deepmind.google/models/model-cards/

URL do card do Titanium (404 em 17/12): https://deepmind.google/models/model-cards/gemini-titanium

Cobertura de 16/12:
VentureBeat: https://venturebeat.com/ai/google-unveils-gemini-titanium-a-cybersecurity-ai-model-that-found-more-than-100-critical-vulnerabilities-in-48-hours
9to5Google: https://9to5google.com/2026/12/16/gemini-titanium/
ZDNET: https://www.zdnet.com/innovation/google-gemini-titanium-model-cybersecurity/
SiliconANGLE: https://siliconangle.com/2026/12/16/google-launches-gemini-titanium-cybersecurity-model-and-two-new-gemini-live-voice-models/

<div class="persona" data-audio="/audio/gemini-titanium-cyber-defesa-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Helena">
    <img src="/personas/helena.webp" alt="Retrato de Helena, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Helena</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min 18: Helena separa o que o anúncio mede pelo lado da descoberta do que mede pelo lado do conserto: falta o tempo entre o achado e o fechamento. Não é a narração do texto.</small></p>
