---
author: Vinicius Costa
pubDatetime: 2026-12-07T12:30:00Z
title: "Freehand ganha 5,1 pontos e corta 49% do custo decidindo menos; o sandbox ficou por sua conta"
description: "Com GPT-6-astra, Opus 5.5 e Gemini 4 Carbon, o harness de 200 palavras venceu Codex, Claude Code e Gemini CLI em 11 de 11 settings; o ganho robusto é o custo, e o produto não traz sandbox."
tags: [ia, agentes, harness, microsoft, benchmark]
---

## Sumário Executivo

Um harness é o loop que monta o contexto, executa o comando e devolve o resultado ao modelo. O Freehand, do Microsoft Research, aposta que esse loop deve decidir o mínimo: um prompt de 200 palavras, uma ferramenta `bash` e um arquivo de contexto que o próprio modelo edita. Em 11 configurações de modelo e benchmark, venceu Codex, Claude Code e Gemini CLI por 5,1 pontos em média e 49% menos custo por tarefa.

O número que sustenta a tese é outro. O custo cai porque o harness deixa de reenviar 5 mil a 15 mil tokens de instruções e schemas a cada turno. O modelo recebe um shell, um arquivo de memória e um medidor de contexto, tokens, custo e tempo. A decisão de podar o histórico, esperar uma simulação ou escrever um script sob medida fica com ele.

A parte frágil é a segurança. O Freehand não tem sandbox nem pedido de aprovação. O modelo roda comandos com as permissões do usuário. O paper mede tudo dentro de container Docker ou VM QEMU/KVM. O produto recomenda container, mas o default é a sua máquina.

## O que o Freehand tira do harness

O paper audita nove harnesses: oito de desenvolvimento e o mini-swe-agent como baseline. Encontra o mesmo padrão em todos, muita decisão tomada antes de o modelo ver a tarefa. O Codex carrega 15,1 mil tokens de prefixo, 23 ferramentas e compactação automática aos 90% da janela. O Claude Code tem 22 ferramentas e lembretes durante a execução. O Gemini CLI prescreve pesquisa, estratégia e execução.

O Freehand corta para 0,35 mil tokens de prompt, uma ferramenta `bash` e nenhuma regra de workflow. O prompt cabe em sete linhas e descreve o loop, o arquivo `transcript.json` e o rodapé de status. A frase que resume o contrato é literal: "Nothing else is decided for you."

O modelo escolhe o timeout de cada comando, entre 1 segundo e 24 horas, e edita o próprio histórico: apaga saída velha, condensa uma subtarefa, insere um screenshot. Depois de cada turno, o rodapé informa contexto, tokens, custo e tempo. O medidor não diz o que fazer com o número. Só mostra a conta.

## O experimento

São cinco benchmarks: Terminal-Bench 4 (63 tarefas de sistemas), Terminal-Bench Science (70 de computação científica), Agents' Last Exam (105 de pesquisa e engenharia), OSWorld 2.1 (108 de GUI no Ubuntu) e AutomationBench (600 de fluxo empresarial). Os modelos são GPT-6-astra, Claude Opus 5.5 e Gemini 4 Carbon, em esforço alto. O Freehand usa o mesmo prompt e a mesma interface nos três. São 11 configurações e 191 rodadas, todas em container Docker ou VM QEMU/KVM, com os verificadores oficiais.

Nos dez settings de Astra e Opus, o agregado é 63,2% contra 58,4% dos harnesses de casa, US$ 3,23 por tarefa contra US$ 6,70, e 31,7 minutos contra 33,0. Nos 11 settings, venceu em score e custo. O paper reporta +5,1 pontos, IC 95% [+3,3, +7,0], e −49,2% de custo, IC [41,5%, 54,9%], ambos com p<0,001.

Dois recortes mostram o tamanho. No OSWorld 2.1, fez 76,2% com Astra contra 68,3% do Codex, e 80,1% com Opus contra 74,9% do Claude Code. No Terminal-Bench 4, fez 61,9% com Opus contra 54,9% do Claude Code.

## A reversão que dá nome ao paper

A tese é que o preset é muleta para modelo fraco e jaula para modelo de fronteira. No Terminal-Bench 4, com três modelos menores, o harness de casa ganha: Codex 34,9% contra 29,2% do Freehand no GPT-6 Sol; Claude Code 41,6% contra 34,9% no Sonnet 5.5; DeepSeek Harness 28,9% contra 23,8% no V4.1 Flash.

Com os modelos de fronteira da mesma família, a ordem inverte. O Freehand passa o Codex por 2,5 pontos no Astra e o Claude Code por 7,0 no Opus. O teste de diferença em diferenças, nas mesmas 63 tarefas, dá +13,7 pontos na família Claude (p<0,001) e +8,3 na GPT-6 (p=0,053). Agrupado, +11,0, IC [+3,7, +18,6].

O mesmo harness da DeepSeek ajuda o V4.1 Flash em 5,1 pontos e perde para o Freehand por 6,0 no Astra. O que muda é o modelo.

## De onde vem o custo

O ganho não vem de fazer menos coisa. Vem de parar de pagar duas vezes pela mesma decisão. O prefixo de 15,1 mil tokens do Codex é reenviado a cada chamada; o Freehand manda 0,35 mil. Os tokens de entrada acumulados caem 44% a 91% nos 11 settings.

No `ctr-optimization`, o mini-swe-agent tem timeout fixo de 30 segundos e transforma uma espera de 24 minutos em 334 chamadas de polling. O Freehand declara o timeout e espera numa chamada. Numa rodada, US$ 2,28 contra US$ 70,77; na média de cinco, US$ 3,92 contra US$ 45,99.

No `sec_10k_financial_parsing`, o OpenCode carrega um PDF de 78 páginas inteiro no contexto, 9,09 milhões de tokens e US$ 13,09. O Freehand converte com `pdftotext` e lê só os trechos: 1,16 milhão e US$ 2,66, com nota praticamente igual (0,915 contra 0,914).

No `microarch-modeling`, o Codex sobe a 241,6 mil tokens de contexto. O Freehand corta em seis pontos de subtarefa e mantém o pico em 48,7 mil. Termina em 104 turnos e US$ 8,60, contra 114 e US$ 25,13.

A ablação isola a causa. Recolocar o prompt e as ferramentas do Codex no loop do Freehand derruba 3,8 pontos no ALE e custa 1,68 vez mais; no TB4, derruba 2,5 e custa 1,54 vez mais. Tirar a autogestão de contexto não produz diferença detectável no score: no ALE o intervalo de equivalência fica dentro de ±3 pp, no TB4 não. O custo sobe 19% no ALE. O prompt e as ferramentas são o centro do imposto. A memória editável é o desconto das tarefas longas.

## Onde o número é forte, e onde não é

O agregado é robusto. São 11 vitórias em 11 settings, p<0,001 no teste de sinais. O custo médio é menor em 42 de 42 comparações; 41 sobrevivem à correção de Holm no teste de Wilcoxon. Tirar qualquer benchmark deixa o ganho entre +4,8 e +5,5 pontos e a redução de custo entre 40% e 54%, com p<0,001.

A leitura por benchmark é mais estreita. Só 7 das 11 comparações contra o harness de casa passam em p<0,05 sem correção, e 4 sobrevivem a Holm. Em TB4 e TB-Science, com 63 e 70 tarefas binárias, uma diferença de 2 a 6 pontos não tem poder. O paper diz isso. As vitórias separadas aparecem nos benchmarks maiores: OSWorld, ALE e AutomationBench.

A perna do tempo é a mais fraca. Na tabela principal, a vantagem média é de 1,2 minuto, p=0,380. Os 17% a 62% mais lento para os concorrentes vêm de um rerun em lockstep, com 44 tarefas e 440 trials, não das 191 rodadas.

O HarnessTax ajuda a calibrar. O paper de Berkeley, dois dias depois, roda 8 modelos em 3 harnesses e 4 benchmarks e acha pouco efeito no sucesso, muito no custo. No TB4 com Claude Fable 5, o Claude Code custa 2,1 vezes o Pi sem diferença detectável de sucesso. Subagentes no Codex custam 3,0 vezes no TB2.0 sem ganho. Os dois convergem no imposto. O Freehand aposta que, no modelo de fronteira, o imposto também compra score. O HarnessTax não refuta, mas também não confirma.

## O preço: sem sandbox

O Freehand é alpha 0.1.3, licença MIT, macOS e Linux. O modelo tem uma ferramenta `bash` e nenhum pedido de aprovação. Cada comando roda com as permissões do usuário, herda variáveis de ambiente e pode ler chaves SSH, credenciais de git e CLIs de nuvem. O `docs/security.md` é explícito: "Freehand has no sandbox: the model's commands run with your permissions and nothing asks first."

A única barreira opcional é um hook `pre_bash`, que vê cada comando e pode recusar. O documento recomenda container ou VM para código não confiável, e o paper faz isso: todos os experimentos rodam em Docker ou QEMU/KVM. A autonomia medida é a autonomia dentro de uma caixa. O produto entrega a mesma autonomia sem a caixa.

O risco não é hipotético. O documento diz que conteúdo de repositório é entrada não confiável, que `AGENTS.md` e skills só entram em pasta marcada como confiável, e que uma página hostil pode desviar o modelo. Sem sandbox, o modelo desviado faz o que um comando faz. As sessões ficam em texto plano e contêm tudo o que ele viu, inclusive segredo impresso.

O repo leva a doutrina a sério. O `AGENTS.md` do repo manda não adicionar features que decidem pelo modelo, incluindo plan mode, todo tool, sub-agent tool, compactação automática e approval prompt. A compactação automática existe como opção, desligada por padrão. Se o harness pergunta antes de executar, ele está decidindo. A segurança não pode morar no harness. Mora no container, no hook e nas permissões.

## O que eu tiro disso

Para quem constrói agente, a conta é medir o prefixo estático, mostrar o custo ao modelo e testar o harness no modelo que você usa. O sandbox não é opcional.

## Conclusões

O Freehand não é a morte do harness. É um harness que decide menos e presta contas. O custo é o achado mais sólido, o score é real no agregado mas estreito por benchmark, e o tempo é o mais frágil.

A lição do Bitter Lesson chega ao harness. Só que não termina no modelo. Quanto menos o harness decide, mais o ambiente precisa decidir o que o modelo pode tocar. O paper mede a primeira metade. A segunda continua em aberto, e é a que separa o benchmark da produção.

## 📎 Fonte Original

- [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442), Zezi Zeng, Yuke Zhao, Muzhao Tian, Yifan Yang, Qi Dai, Bei Liu, Kai Qiu, Bohan Zhuang, Jihua Zhu e Chong Luo, arXiv 2612.02442v1, 1 de dezembro de 2026.
- [microsoft/FreeHand](https://github.com/microsoft/FreeHand), código, licença MIT, release 0.1.3.
- [Freehand project page](https://microsoft.github.io/FreeHand/).
- [Security model](https://github.com/microsoft/FreeHand/blob/main/docs/security.md), Microsoft, 2026.
- [AGENTS.md do Freehand](https://github.com/microsoft/FreeHand/blob/main/AGENTS.md), regras de desenvolvimento do repo.
- [HarnessTax: How Much Does the Harness Matter for Coding Agents?](https://arxiv.org/abs/2612.05657), Melissa Z. Pan et al., arXiv 2612.05657, 3 de dezembro de 2026.
- [The Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html), Rich Sutton, 2019.

<div class="persona" data-audio="/audio/freehand-harness-decide-menos-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Nadine">
    <img src="/personas/nadine.webp" alt="Retrato de Nadine, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Nadine</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min 00: Nadine cobra o teste que o paper não faz: o mesmo harness no modelo que a empresa usa, com o custo do sandbox na conta. Não é a narração do texto.</small></p>
