---
title: "Fatos da semana em engenharia de IA — 21 a 27 de dezembro de 2026"
author: Vinicius Costa
pubDatetime: 2026-12-28T11:30:00Z
featured: false
draft: false
tags:
  - resumo-semanal
  - ia
  - engenharia
description: 'Claude Opus 5.6, a conta dos agentes na Anthropic, o GPT-Ada da OpenAI, o acesso aos sandboxes da Mistral e o RSIBench.'
---

Na última semana de 2026, a Anthropic lançou Claude Opus 5.6 e Sonnet 5.6 pelo preço dos antecessores e, no mesmo dia, publicou uma medição incômoda: metade do P&D em IA da empresa já roda em nível em que o humano só supervisiona. A OpenAI abriu o GPT-Ada para um grupo pequeno de parceiros, a Microsoft contou como agentes escreveram a nova Galeria do Fotos, a Mistral avisou usuários de que sandboxes do Vibe criadas em novembro foram acessadas, e o RSIBench testou se agentes melhoram o próprio harness. O fio que atravessa os fatos é a verificação: o agente produz mais rápido, e conferir o que ele entrega virou o gargalo.

## Sumário Executivo

- Claude Opus 5.6 e Sonnet 5.6 saíram pelo preço do antecessor, mas a Anthropic segurou a liberação geral do Opus até reforçar guardrails que redirecionam certos pedidos. Com preço igual, a escolha pesa capacidade e restrição.
- A Anthropic mediu o próprio P&D: gasto mediano com agentes cerca de 100x desde janeiro, trabalho concluído por pessoa cerca de 9x, metade do trabalho em AL4. O funil aponta a verificação como gargalo.
- O GPT-Ada, primeiro modelo do Voyager, da OpenAI, fez 37,1 no GDPx contra 15,6 do Claude Fable 5.2 e passou em 90% dos projetos de um núcleo RISC-V. O acesso é por parceiro.
- A Mistral avisou usuários do Vibe de que sandboxes criadas em 3 e 4 de novembro foram acessadas. Quem usou o produto nesses dias deve rotacionar segredos e revisar pushes.
- A Microsoft escreveu a nova Galeria do Fotos com agentes, 1.021 commits em cinco semanas, e diz que o limite é a velocidade de verificação.
- No RSIBench, Claude Opus 5 ganhou 8,33 pontos percentuais no held-out; GPT-5.5 ganhou 0,55 no total e perdeu 8,33 em ciência. Ganho no treino não garante ganho fora dele.

## 1. Claude Opus 5.6 e Sonnet 5.6: mesmo preço, mais restrição

Em 21 de dezembro, a Anthropic lançou o [Claude Opus 5.6 e o Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6), pelo mesmo preço dos antecessores: US$ 4/US$ 20 por milhão de tokens no Opus e US$ 2/US$ 10 no Sonnet. O anúncio diz que a empresa segurou a liberação geral do Opus para reforçar proteções diante do que o modelo consegue fazer.

Os guardrails cobrem biologia, cibersegurança, uma fatia estreita de pesquisa em IA (pré-treino de LLM) e criptografia. Na maioria dos casos, o pedido não é recusado: é redirecionado a um modelo anterior. O Sonnet 5.6 é o padrão do plano gratuito do claude.ai.

Os números são do fornecedor. No FrontierCode 2.0 Main, o Opus 5.6 faz 57,6% contra 44,1% do GPT-6.3 Astra; no Terminal-Bench 4.1, 73,0% contra 67,3%. Num teste cego com nove investigações de produção da Klarna, venceu o Opus 5.5 nos nove casos, com cerca de um terço das alegações falsas ou sem suporte, segundo Igor Slutskii, diretor de engenharia da empresa.

A consequência: com preço igual, a comparação deixa de ser só custo; quem usa a API precisa tratar o redirecionamento como evento do sistema.

## 2. A conta da Anthropic: 100x de gasto, 9x de trabalho concluído

Um estudo publicado pela Anthropic em 21 de dezembro descreve [como a IA está mudando a pesquisa em IA](https://www.anthropic.com/research/ai-changing-ai-research) dentro da empresa. Os números são da Anthropic, que diz que as estimativas são aproximadas e não calibradas.

O gasto mediano por pesquisador com agentes, a preço de tabela de API, cresceu cerca de 100x desde janeiro; a faixa vai de 60x a 350x conforme a premissa para modelos internos sem preço público. O percentil 90 passou de 4–5 vezes a mediana no primeiro semestre para 11 vezes no fim de novembro.

Em AL4, o humano dá a direção e supervisiona enquanto o agente conduz. Em fevereiro, menos de 1% do P&D em IA estava nesse nível; em agosto, 26%; no fim de novembro, cerca de metade. Nenhum fluxo chegou a AL5, o nível autônomo.

O dado que mais importa é o funil. De janeiro a outubro, o gasto cresceu cerca de 100x, as linhas de código por contribuidor cerca de 30x e o trabalho concluído por pessoa cerca de 9x. A própria Anthropic escreve que "speeding up one part of a process sometimes moves the bottleneck somewhere else". O tempo de equipe em mitigação de risco quase triplicou, contra alta de 37% em desenvolvimento de modelo.

A leitura prática: se o gasto sobe 100x e a entrega 9x, a conta não fecha com mais tokens; fecha com mais revisão por unidade de trabalho.

## 3. OpenAI Voyager: o GPT-Ada vai para poucos parceiros

Em 21 de dezembro, a OpenAI apresentou o [Voyager](https://openai.com/index/voyager/), programa que dá a um grupo pequeno de empresas e centros de pesquisa acesso a capacidades de fronteira. O primeiro modelo é o GPT-Ada, disponível no Codex, na API da OpenAI e em plataformas parceiras; os números são da própria OpenAI.

No GDPx, benchmark de design de chips da SemiAnalysis, o GPT-Ada fez 37,1 em modo persistente contra 15,6 do Claude Fable 5.2. Pedido para projetar um núcleo RISC-V de 64 bits fora de ordem, 90% dos projetos atenderam aos três critérios.

O caso de software é o mais útil para quem trabalha com agentes. Um engenheiro do Codex usou o GPT-Ada para construir o motor JavaScript jillclimb: em dois dias, cerca de 70 agentes ao mesmo tempo, 3.000 horas-agente, 99.162 testes e mais de 98% de conformidade. Foram mais de 375 mil linhas de código e teste; o engenheiro usou 2.130 palavras em 88 mensagens e, somados os outros experimentos, 4.157 palavras em 178 mensagens, cerca de 90 linhas testadas por palavra de prompt.

Não há data de disponibilidade pública nem preço: o acesso depende do problema de cada parceiro.

## 4. Mistral Vibe: sandboxes criadas em 3 e 4 de novembro foram acessadas

A Mistral não publicou aviso público sobre o caso até 27 de dezembro. O que existe é um e-mail de 24 de dezembro a alguns usuários do Vibe, reproduzido pela [ActuIA](https://www.actuia.com/en/news/mistral-ai-warns-some-vibe-users-of-an-intrusion-in-early-november/): a investigação interna "has just confirmed unauthorised access by an unidentified third party to a limited number of Vibe sandboxes". As sandboxes afetadas foram as criadas em 3 e 4 de novembro; a mensagem veio 50 dias depois dessa data, e a data do acesso não foi divulgada.

O e-mail diz que podem ter ficado expostos código-fonte de repositórios do GitHub, arquivos enviados, conteúdo e histórico de sessões e credenciais que estivessem na sandbox. A Mistral escreve que não consegue confirmar o que estava em cada sandbox; não há confirmação de cópia. Também não se sabe quantos usuários foram afetados nem como o terceiro entrou.

Na Vibe Code Web, cada sandbox recebe um token do GitHub que permite ao agente ler os repositórios escolhidos e dar push em nome do usuário. Quem usou o Vibe em 3 e 4 de novembro deve trocar senhas e chaves, revisar branches e commits enviados desde 3 de novembro e revogar a autorização do app Mistral no GitHub.

## 5. A Galeria do Fotos foi escrita por agentes; o limite é verificar

Em 22 de dezembro, a equipe da Microsoft publicou no [Command Line](https://commandline.microsoft.com/photos-app-front-end-rebuilt-with-ai-agents/) como reconstruiu o front end do Microsoft Photos com agentes. A nova Galeria virou a experiência padrão no Windows 11 em 16 de novembro. Os dados são da própria Microsoft.

O protótipo começou num hackathon em março. Cinco semanas depois da troca para o novo código, tinha 1.021 commits escritos principalmente por agentes. A equipe começou no Claude Code e passou ao GitHub Copilot em maio; há cerca de 30 skills, instruções reutilizáveis para rodar o app, tirar screenshot e ler telemetria.

A frase que resume o texto é: "Turns out the limit on agent-written code is how fast you can verify it." Os agentes reintroduziam bugs já corrigidos, e a saída foi escrever o que o próximo agente precisa saber e criar checagens automáticas. O benchmark de scroll roda sobre cerca de 47 mil fotos locais e mostra miniaturas que nunca carregaram ao lado do tempo de frame: um scroll suave com placeholders cinza passa no teste de frame e falha no do usuário.

## 6. RSIBench: o agente reescreve o próprio harness, e o held-out cobra

O [RSIBench](https://arxiv.org/abs/2612.41450), no arXiv em 24 de dezembro, testa se um agente consegue melhorar o próprio harness, a camada que organiza contexto, ferramentas e verificação, com os pesos do modelo congelados. A cada rodada, o agente revisa o harness usando as trajetórias das tarefas de treino; a revisão só é aceita se melhorar a média no treino.

São 100 tarefas, 50 de treino e 50 held-out, em quatro domínios; sete modelos e 28 execuções de cinco rodadas. O Claude Opus 5 ganhou 8,33 pontos percentuais no held-out e foi o único a melhorar nos quatro domínios. O GPT-5.5 ganhou 0,55 pp no total, mas perdeu 8,33 pp nas tarefas held-out de ciência. Das 28 execuções, 16 melhoraram, 8 empataram e 4 pioraram; só 32 das 140 revisões propostas passaram no portão de treino.

A transferência entre domínios é seletiva: o harness do Opus 5 evoluído em SWE melhorou ciência em 16,67 pp e piorou Environment Learning em 4,38 pp. Com 28 execuções e 50 tarefas held-out, o estudo não permite lei geral; mostra que a nota de treino pode enganar.

## Também na semana

- [OpenRouter Verified ZDR](https://openrouter.ai/blog/announcements/verified-zdr/): selo com auditoria independente trimestral; 127 modelos no primeiro dia; Modal é o primeiro provedor auditado.
- [Google](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/): Gemini Helium empata com o Hydrogen em inteligência usando mais de 40% menos tokens de saída; mais de 100 mil engenheiros em fluxo agent-first; o Neon cortou under-service em 43% e overreach em 13%, segundo o próprio Google.
- [Claude Code](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md): o `/usage` Stats contava tokens 2 a 3 vezes acima do real; corrigido na 2.1.354. Numa medição da [AmpUp](https://www.ampup.ai/blog/claude-code-token-usage), 37,1 bi viraram 19,1 bi, e 98% dos tokens eram releitura de contexto.
- [JFrog](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/): campanha de skills maliciosas no skills.sh; 3.778 skills em hosts surge.sh, com cerca de 101,4 milhões de instalações contadas pelo diretório. A própria JFrog diz que 3.778 é piso; o relatório fala em "4.000+".

## O que eu tiro disso

O fio aparece quando os números são colocados lado a lado. A Anthropic mostra o gasto subindo muito mais que a entrega, e a diferença é revisão, direção e autoridade para publicar, que seguem com humanos (autoridade em 19% dos fluxos). A Microsoft chega à mesma conclusão por dentro de um produto: o limite do código escrito por agente é a velocidade de verificação. O RSIBench dá o terceiro ângulo: um harness que melhora no treino pode piorar no held-out.

Para quem constrói, a consequência é tratar a verificação como parte do produto: conjunto held-out que o agente não viu, checagens automáticas, benchmark que separa ruído de ganho. Os números de Opus 5.6, GPT-Ada, Google e Microsoft são de quem os produziu; as estimativas de P&D da Anthropic não estão calibradas; o RSIBench tem amostra pequena.

## Conclusões

Se você usa agentes no dia a dia, a pergunta da semana não é qual modelo gera mais código. É quanto do que o agente produz você consegue conferir antes de subir. Na prática: mantenha um conjunto de verificação que o agente não viu; trate chaves que passaram por ambiente de agente como expostas; e desconfie de ganhos medidos só no conjunto em que o agente foi otimizado.

## 📎 Fontes

1. Anthropic, "Introducing Claude Opus 5.6 and Claude Sonnet 5.6", 21/12/2026 — https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
2. Anthropic, "How AI is changing AI research", 21/12/2026 — https://www.anthropic.com/research/ai-changing-ai-research
3. OpenAI, "Introducing OpenAI Voyager", 21/12/2026 — https://openai.com/index/voyager/
4. ActuIA, "Mistral AI warns some Vibe users of an intrusion in early November", 24–25/12/2026 — https://www.actuia.com/en/news/mistral-ai-warns-some-vibe-users-of-an-intrusion-in-early-november/ (documentação da Mistral: https://docs.mistral.ai/vibe/code/web/sandbox-environment)
5. Microsoft Command Line, "When agents write the code: Lessons from rebuilding Microsoft Photos", 22/12/2026 — https://commandline.microsoft.com/photos-app-front-end-rebuilt-with-ai-agents/
6. Zhang et al., "RSIBench: Can AI Agents Improve Their Own Harnesses?", arXiv:2612.41450, 24/12/2026 — https://arxiv.org/abs/2612.41450
7. OpenRouter, "Introducing Verified ZDR", 21/12/2026 — https://openrouter.ai/blog/announcements/verified-zdr/
8. Google, "How we got Gemini back to the frontier", 22/12/2026 — https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/
9. Claude Code changelog, 2.1.354 — https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
10. AmpUp, "Claude Code Was Counting Your Tokens Twice", 22/12/2026 — https://www.ampup.ai/blog/claude-code-token-usage
11. JFrog Security Research, "LeaderboardCoup...", 21/12/2026 — https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/

<div class="persona" data-audio="/audio/fatos-da-semana-2026-12-27-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Vicente">
    <img src="/personas/vicente.webp" alt="Retrato de Vicente, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Vicente</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min 15: Vicente distingue produzir de responder pelo que foi produzido e cobra o número que separa assistente de substituto: a autoridade para publicar. Não é a narração do texto.</small></p>
