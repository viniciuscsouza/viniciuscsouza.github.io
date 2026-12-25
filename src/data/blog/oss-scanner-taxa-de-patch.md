---
title: "O OSS Scanner acha a falha; o que fecha o buraco ainda é trabalho de mantenedor"
author: Vinicius Costa
pubDatetime: 2026-12-25T10:00:00Z
featured: false
draft: false
tags:
  - ia
  - seguranca
  - anthropic
description: 'Em dois meses, 594 projetos aderiram ao OSS Scanner e 25% dos 85.077 relatórios viraram correção. Relatório com patch proposto foi corrigido mais.'
---

Em 22 de dezembro de 2026, a Anthropic publicou os primeiros resultados do [OSS Scanner](https://www.anthropic.com/research/oss-scanner-dec-2026). É uma ferramenta gratuita e opt-in que usa os modelos da empresa para achar vulnerabilidades em código aberto e sugerir patch. Foi [lançada em outubro](https://www.anthropic.com/research/launching-opt-in-vuln-finding-service-for-open-source). Em dois meses, 594 projetos aderiram, e os mantenedores corrigiram 21.337 problemas reportados pelo scanner. Os números são do próprio fornecedor.

Dos 85.077 relatórios enviados até 15 de dezembro, 25% já foram corrigidos. Relatórios que chegaram com patch proposto foram cerca de 40% mais propensos à correção em duas semanas, na comparação com relatórios do mesmo pacote sem patch. O próprio post avisa que isso pode apenas selecionar as falhas mais fáceis de consertar, e é com essa ressalva que leio o número.

## Sumário Executivo

O gargalo saiu da detecção e parou na correção. O OSS Scanner manda relatório em escala e, mesmo assim, a taxa de correção acumulada voltou ao patamar anterior ao lançamento, agora sobre um conjunto muito maior de achados. O que o post acrescenta é a qualidade do que chega junto com o relatório: a maior parte dos achados leva patch proposto, e patch proposto foi escrito pelo Claude, aprovado por um segundo agente e menos sujeito a reversão que o do mantenedor, com confundidor declarado pela própria Anthropic. Do lado de quem mantém, a taxa crescente pode refletir quem optou por receber os relatórios. Fica a pergunta que o dado do fornecedor não responde: o que acontece nos projetos que não aderiram. Por isso o número que eu mediria é patch mesclado e reversão, não relatório enviado.

## Antes e depois do scanner

Antes do scanner existia o programa manual de divulgação coordenada (CVD). Entre abril e o início de outubro, a Anthropic compartilhou 1.338 vulnerabilidades validadas à mão, a maioria alta ou crítica. Os mantenedores corrigiram pelo menos 496, cerca de 37%. Até o início de outubro, a empresa também tinha enviado 3.214 relatórios sem validação, porque alguns mantenedores queriam os achados antes.

O scanner foi lançado em 8 de outubro, e os primeiros relatórios saíram em 15 de outubro. Dos 12.253 achados classificados como alta ou crítica, que são 14% do total, 4.378 viraram correção: 36%. Somando CVD e scanner, são 90.356 relatórios e 22.761 correções, sendo 21.337 do scanner e 1.424 do CVD.

O dado de ritmo é o mais forte: nas duas semanas seguintes aos primeiros relatórios do scanner, os mantenedores corrigiram tantas vulnerabilidades de alta e crítica quanto nos seis meses anteriores de relatório manual.

## A taxa tem um filtro embutido

A taxa acumulada de correção de alta e crítica, somando CVD e scanner, é 35%. Para baixa e média, é 25%. Antes do scanner, a de alta e crítica oscilava entre 28% e 35%. Com o influxo, caiu para cerca de 24% em meados de outubro e depois subiu até 35,3%. Voltou ao patamar de antes, agora sobre um conjunto bem maior.

O post escreve: "the growing patch rate may reflect self-selection, because maintainers who opt in to reports are more likely to act on them". A taxa crescente pode refletir autosseleção: quem aderiu é mais propenso a agir.

A acurácia tem a mesma origem. Os revisores são especialistas externos que validam os achados do programa CVD da própria Anthropic, não avaliadores independentes. Antes do lançamento, 88% dos 97 achados críticos e altos passaram no critério do CVD. Em dezembro, 99 de 100 passaram; o único fora era uma vulnerabilidade real, mas já pública. Para os médios foram 46 de 49 (94%) e para os baixos, 39 de 51 (76%). Nas notas de severidade, scanner e revisores concordaram em 78% dos 186 achados confirmados, e quando divergiram foi quase sempre por um nível (38 de 40). Os revisores, porém, viam a nota do scanner.

Do lado dos mantenedores, em cerca de 1.600 avisos de 76 projetos, 3,5% dos achados não eram bug. Menos de 5% dos relatórios comentados geraram reclamação. A queixa mais comum foi severidade acima do que o modelo de ameaça do projeto sustentava; alguns também acharam o relatório longo ou o primeiro lote grande demais para uma equipe pequena.

## O patch que vem junto

Dos 85.077 relatórios, 84% (71.199) chegaram com ao menos um patch aprovado pelo Claude. Outros 14% (12.213) tinham só patches rejeitados, e 2% (1.665) não tinham patch. A diferença de 40% da abertura é medida dentro do mesmo pacote: ali, o achado que já vem com patch foi corrigido mais em duas semanas que o vizinho sem patch. É associação, não efeito medido do patch.

Dos patches mesclados, 17% entraram como vieram, 49% com pequenas mudanças e 34% foram reescritos pelo mantenedor ou substituídos por um dele. Em 14 dias, foram revertidos ou corrigidos de outro modo 0,2% dos patches do Claude mesclados sem mudança, 2,3% dos escritos pelo mantenedor e 3,2% dos modificados. Controlando tamanho e complexidade, a diferença continua: 0,5% contra 2,3%, com significância estatística.

Dos patches do Claude, 85% resolveram o problema sem criar outro. Dos escritos pelo mantenedor, 62%. Os do mantenedor tiveram cerca de quatro vezes mais chance de introduzir problema novo (22% contra 5%) e o dobro de ficar incompletos (22% contra 10%). O post estima que 82% dos bugs introduzidos e 64% das correções incompletas nesses patches teriam sido evitados com o patch do Claude sem edição.

A comparação não é limpa. O post reconhece que mantenedores tendem a escrever a própria correção nos bugs mais difíceis, que são mais propensos a erro qualquer que seja o autor. Ulises Gascón, do Express e do Lodash, escreveu: "Across roughly 120 reports, I did not find a single hallucinated vulnerability". Em cerca de 120 relatórios, não achou nenhuma vulnerabilidade inventada, e cerca de 10% atingiram o critério para CVE.

## O que o preço diz

Foram 827 pacotes de relatórios em dois meses. Cada um tinha em média 103 bugs e custou cerca de US$ 8.200 em API; a mediana foi de US$ 7.100 por pacote. A Anthropic estima US$ 8,7 milhões em API até agora, cobertos pelo Defender Advantage Fund, mais dezenas de milhares de dólares em servidores. Por relatório, dá US$ 79; por relatório de alta e crítica, US$ 550.

Cada vulnerabilidade passa por mais de uma dúzia de etapas: validar o achado, gerar e validar o patch, reescrever o relatório, remover duplicatas e padronizar a severidade. O post diz que o scanner ainda não foi otimizado para custo. A conta fica com quem envia. Para o mantenedor de projeto pequeno, o que pesa é o tamanho do lote.

## O que eu mediria

Eu mediria patch mesclado e reversão em 14 dias, não relatório enviado. Relatório enviado mede o trabalho do scanner. Patch mesclado e reversão medem o que chega ao código e se sustenta depois da primeira aprovação. O post dá essas métricas agregadas; eu queria as duas séries mês a mês e por projeto.

A pergunta que o número do fornecedor não responde é o que acontece nos projetos que não fizeram opt-in. Os números vêm de quem aderiu, e aderir já é um filtro. Sem grupo de comparação fora do programa, não dá para separar o efeito da ferramenta do efeito de quem pediu os relatórios.

## Conclusões

O próprio post diz: "We're at the midpoint of automating the find-and-fix loop". Estamos no meio do caminho para automatizar o ciclo de achar e corrigir, e o Claude ainda não automatiza a correção por completo.

Para quem mantém um projeto aberto: se for aderir, defina o guia de patch e o corte de severidade no `project.yaml` antes do primeiro lote. A versão nova aceita guias opcionais de relatório e de patch, corte de severidade mínima e relatórios pelo GitHub Security Advisories, tudo por PR no [repositório público](https://github.com/anthropics/oss-scanner). A Anthropic pode pausar os scans de um projeto até a maior parte dos achados ser tratada, e avisa antes. Para quem só consome a dependência: confira se a versão corrigida saiu numa release, não só se existe commit com o conserto. O post identifica correções pelo ID do relatório em commit ou release, ou casando o código com o relatório.

## 📎 Fonte Original

- Primária: Anthropic, "OSS Scanner: Early results and updates" (22/12/2026). https://www.anthropic.com/research/oss-scanner-dec-2026
- Anúncio de outubro: https://www.anthropic.com/research/launching-opt-in-vuln-finding-service-for-open-source
- Site do OSS Scanner: https://red.anthropic.com/oss-scanner/
- Repositório: https://github.com/anthropics/oss-scanner
- Programa de divulgação coordenada (CVD): https://red.anthropic.com/2026/cvd/

Os números são do próprio fornecedor. A acurácia foi checada por revisores do programa CVD da própria Anthropic, não por avaliação independente.

<div class="persona" data-audio="/audio/oss-scanner-taxa-de-patch-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Caio">
    <img src="/personas/caio.webp" alt="Retrato de Caio, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Caio</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min 31: Caio lê o patch proposto como rascunho: um em cada três o mantenedor reescreveu, e é o percentual de patches que entram sem edição que ele acompanharia todo mês. Não é a narração do texto.</small></p>
