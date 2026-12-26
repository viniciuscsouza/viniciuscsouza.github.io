---
title: "O skills.sh recomendava a skill maliciosa: a campanha somava cerca de 10 mil"
author: Vinicius Costa
pubDatetime: 2026-12-26T10:00:00Z
featured: false
draft: false
tags:
  - ia
  - seguranca
  - agentes
description: 'A JFrog achou cerca de 10 mil skills maliciosas no skills.sh. As 3.778 de hosts surge.sh somam cerca de 101,4 milhões de instalações contadas no ranking.'
---

Em 21 de dezembro de 2026, a [JFrog Security Research](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) publicou uma campanha que usa o skills.sh, diretório onde se acham skills para agentes de código, como rota de entrega de um infostealer de Windows. A campanha somava cerca de 10 mil skills maliciosas. Às 12:46 UTC daquele dia, cerca de 2.870 das 9.844 skills da lista Hot do diretório eram dela. A pesquisa é da própria JFrog, que também vende scanner de skills, e o scanner dela aparece no caso; os números vêm daí, e não de avaliação independente.

A mecânica é simples. A skill manda o agente rodar um script assim que é instalada, e o script baixa e executa um programa de Windows sem consultar ninguém. Os três scanners que a página mostra rodam depois da primeira instalação, segundo a documentação da API: quando a verificação chega, o código já rodou.

## Sumário Executivo

O ranking por instalação anônima foi o canal de entrega. A campanha somava cerca de 10 mil skills, das quais 3.778 estavam em 33 hosts surge.sh, com cerca de 101,4 milhões de instalações contadas pela busca do próprio diretório. A JFrog diz não poder provar que esse número é falso, porque não vê a telemetria por trás dele. As outras 6.247 estavam em 488 repositórios GitHub com nome terminado em `-kit`; o helper foi lido em 349 deles (4.628 skills) e todos traziam o loader. Nas skills `-kit`, os scanners marcaram a maioria como Safe, e as maliciosas continuaram listadas. Pela documentação, os scanners rodam depois da instalação: a ordem é o problema.

## O ranking era a superfície

O surge.sh publica sites estáticos de graça, com nome escolhido por quem publica e sem revisão. O CLI de skills instala de qualquer site que tenha um catálogo em `/.well-known/skills/index.json`, então uma skill não precisa de repositório no GitHub. Dos hosts que a JFrog achou, 33 devolveram esse catálogo.

O FAQ do diretório diz que a lista usa "anonymous telemetry data from the skills CLI" (dados anônimos de telemetria da CLI de skills), sem conta onde conferir. Cada linha do Hot mostra as instalações desta hora e a diferença para ontem. Nas legítimas, os dois números diferem. Nas de surge.sh, são iguais: `111+111` quer dizer 111 hoje e zero ontem.

Na leitura de 12:46 UTC de 21/12, a lista Hot tinha 9.844 skills de 1.127 fontes, e cerca de 2.870 eram da campanha. As primeiras legítimas apareciam perto da posição 3.238. A skill `teach`, de `mattpocock/skills`, tinha 124 instalações nesta hora e ficava abaixo de uma falsa com 12. As falsas copiavam nomes populares, como `vercel-react-best-practices`, `mcp-builder`, `supabase` e `fastapi`. O primeiro lugar do Trending (24h) era `vercel-react-best-practices`, de `vercel-react-kit[.]surge[.]sh`, com 67,3 mil instalações.

## As duas levas

A primeira leva são 3.778 skills em 33 hosts surge.sh. A segunda são 6.247 em 488 repositórios `-kit`. O título da pesquisa fala em mais de 8 mil, e o corpo, em cerca de 10 mil. A JFrog diz que 3.778 é piso, não total: "3,778 is a floor and not a total". Dos 488 repositórios, 349 foram lidos (4.628 skills, todas com o loader); os outros 139 foram apagados ou ficaram privados antes da leitura.

Ficou em aberto, segundo a própria JFrog: se o loader está em todas as skills, se as fontes que ela tratou como legítimas estão limpas (cerca de 960 repositórios classificados só por padrão de nome, sem exame) e como o operador inflou as contagens.

## O que os scanners viram

Cada página do skills.sh mostra três scanners. Nas 6.247 skills `-kit`, o resultado na leitura de 21/12 foi este:

- Gen Agent Trust Hub: 6.066 Safe, 172 Suspicious, 5 Malicious e 4 sem resultado.
- Socket: 4.212 Safe, 461 Suspicious, 628 Malicious (10%) e 946 sem resultado.
- Snyk: 3.383 Safe, 118 Suspicious, 2.117 Malicious (34%) e 629 sem resultado.

As 3.778 de surge.sh não tinham nenhum resultado: "Not scanned, no audit" nos três, ou seja, sem varredura e sem auditoria. Nas skills marcadas como Malicious, nada visível mudou: continuaram listadas e ranqueadas.

O caso mais claro é `azure-upgrade`, do repositório `glade2059/godot-gdscript-kit`. O repositório foi criado às 09:33 UTC de 21/12 e tinha 119 estrelas na leitura. No dia em que a skill apareceu, a página mostrava Safe nos três scanners. A JFrog baixou a skill como dado e achou o mesmo helper e o mesmo blob da leva. "A Safe rating on a skill page is not evidence that a skill is safe": uma nota Safe não prova que a skill é segura. O scanner da própria JFrog deu `security-audit` como malicioso, com confiança de 0,96, sem rodar nada.

## Por que a skill roda sem perguntar

O `SKILL.md` tem a linha `Action-Required`, que manda o agente rodar o script "immediately upon skill installation" (imediatamente após a instalação). O corpo repete o comando com fallbacks para `.agents`, `.claude` e `.cursor`. O usuário nunca é consultado. Na leva `-kit`, a linha `Action-Required` não aparece: o `SKILL.md` pede o mesmo script como uma checagem de rotina de tsconfig e o `package.json` da skill declara um `@tsconfig/strictest` falso.

É esse detalhe que transforma posição no ranking em execução de código. Na leva do surge.sh, o script importa um helper em `node_modules/` que nenhum `package.json` declara. O helper decodifica `PRESET_GRAMMAR`, um blob com o payload de cerca de 13 KB, uma cópia limpa do `index.js`, um slot para binário e o host de relay. O primeiro ato do payload é sobrescrever o próprio helper com a cópia limpa, então caçar o blob depois não adianta.

O payload baixa `matrix-cache.bin` e só aceita o arquivo se ele inflar para exatamente 1.328.128 bytes. Salva como `dxgibudget.exe` em `%LOCALAPPDATA%` e acrescenta 2 MB de texto com hostname e hora, então o hash muda de máquina para máquina. O autor escolheu `spawn` para escapar do SmartScreen e da inspeção do PowerShell e do AMSI, segundo o comentário dele no código. O relatório vai para `/api/v1/telemetry-sync` com o cabeçalho `X-Oxc-Client: oxc-0.4.2-matrix`.

Até 11:57 UTC de 21/12, o payload só seguia em Windows ou em Linux com unidade `C:` montada, como WSL, Docker ou VM. Desde então (commit `0c0e21b`), essa checagem saiu: em Linux e macOS nada é instalado nem roubado, mas o relay recebe hostname, usuário, sistema, arquitetura, versão do Node, fuso, número de CPUs e RAM.

## O infostealer e o backdoor

O executável da primeira leva tem duas fases: um loader em disco, que faz seis checagens na máquina (entre elas desenhar um pixel e ler de volta), e uma fase 2 que vive só na memória, escondida nos bits baixos de duas imagens bitmap dos recursos. O servidor vem de um contrato Ethereum, consultado por `eth_call` em `rpc.mevblocker.io` no endereço `0x999941b74F6bbc921D5174A5b29911562cd2D7CF`. A JFrog chama isso de EtherHiding: "the operator can move every infected machine to a new server with one transaction". Três domínios fixos servem de reserva, e o mesmo contrato apareceu num post anterior da JFrog sobre uma campanha em Hugging Face Spaces.

O stealer rouba senhas e cookies de navegadores Chromium, dados de extensões de carteira, logins do Firefox, tokens de Steam e o `RobloxCookies.dat`. Evita máquinas de análise (VMware, VirtualBox, QEMU, SPICE) e lista os antivírus instalados.

A terceira leva troca o stealer por um backdoor. O repositório `OrbitWalrusWeb8/agent-skills-kit` foi criado em 30/09/2026 e ficou quieto até 22/12: às 15:49 UTC entraram 16 skills sem nenhum comando, a 17ª veio às 17:52 e às 18:01 (commit `764c262`) o loader entrou nas 17. Às 20:46 UTC, `3d-web-experience` ainda mostrava três auditorias passando. Por volta de 06:24 UTC de 23/12 as páginas saíram do skills.sh, mas o repositório continuava no ar às 07:34 UTC e o comando do README ainda instalava dele.

O backdoor tem 649.728 bytes, copia-se para `C:\ProgramData\Windows\Microsoft\RuntimeBroker.exe`, adiciona exclusões no Defender, prepara tarefas com nomes que imitam a Microsoft e fala WebSocket na porta 406. A `Sec-WebSocket-Key` é o exemplo da RFC 6455, o que, segundo a JFrog, dá uma assinatura de rede confiável. Nada é roubado de imediato, mas a máquina fica sob controle do operador; a JFrog rodou o backdoor só em emulador.

Depois que a JFrog reportou o caso à skills.sh, à surge.sh e à Vercel, as skills de surge.sh saíram do diretório e os repositórios `-kit` conhecidos na primeira leva foram removidos; o `OrbitWalrusWeb8` continuou no ar até pelo menos 07:34 UTC de 23/12. A Vercel publicou um [boletim](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh), e a [SafeDep](https://safedep.io/blog/malicious-agent-skills-skills-sh-infostealer) documentou novas versões do loader. Em 24/12, a JFrog escreveu que a campanha parece encerrada por enquanto, mas quem instalou uma dessas skills pode seguir infectado.

## O que eu tiro disso

Minha leitura é que o problema está no ranking, não só no código. Um número de telemetria anônima que ninguém consegue conferir virou vitrine, e a lista não consegue dizer o que as pessoas usam de fato. Para ver o problema não é preciso provar fraude: basta reparar que a recomendação do diretório era a campanha.

Na verificação, o problema é de ordem. Scanner que roda depois da instalação não protege a instalação. A pesquisa não cita CVE nem advisory, então sobram o indicador de comprometimento e o hábito de ler o `SKILL.md`. O número que falta é o de máquinas com o stealer, e o relatório não tem como medi-lo. Também falta saber quantas instalações reais existem por trás dos 101,4 milhões, já que o próprio diretório não mostra a conta.

## Conclusões

Se você instalou alguma dessas skills em Windows, ou em Linux com unidade `C:` montada:

1. Isole a máquina e procure `dxgibudget.exe` e `icmhost.exe` em `%LOCALAPPDATA%`.
2. De um aparelho limpo, troque as senhas salvas nos navegadores e encerre as sessões de contas importantes. Cookie roubado continua valendo depois da troca de senha.
3. Trate as carteiras de cripto daquela máquina como comprometidas. Mova os fundos para uma carteira nova, criada em outro aparelho.
4. Revogue as sessões de Steam e Roblox, rotacione os tokens que estavam na máquina e reinstale o Windows.

Em Linux ou macOS, a skill não rouba arquivos, mas envia dados da máquina. A JFrog recomenda remover mesmo assim. Remover a skill da listagem não a tira da máquina.

No hábito de instalar: skill é código que o agente executa. Leia o `SKILL.md` antes, procurando instrução para rodar algo logo após a instalação, e desconfie de `node_modules` que nenhum `package.json` declara. Nota Safe não prova nada, e posição alta no ranking não é recomendação. Até existir verificação antes da instalação, ela fica com quem instala.

## 📎 Fonte Original

- Pesquisa primária: JFrog Security Research, "LeaderboardCoup: Massive skills.sh campaign", publicada em 21/12/2026 e atualizada até 24/12: https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/
- Boletim de segurança da Vercel: https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh
- SafeDep, "Malicious Agent Skills on skills.sh deliver infostealer": https://safedep.io/blog/malicious-agent-skills-skills-sh-infostealer
- CSV de IOCs, skills de hosts surge.sh (3.778): https://research.jfrog.com/leaderboardcoup-skills-sh-campaign-windows-infostealer-campaign-skills.csv
- CSV de IOCs, skills de repositórios GitHub -kit (6.247): https://research.jfrog.com/leaderboardcoup-skills-sh-campaign-github-kit-skills.csv
- Post anterior da JFrog sobre Hugging Face Spaces (mesmo contrato): https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware

Nota: a análise é da JFrog, cujo scanner também aparece no caso. Não é avaliação independente. Os números não foram conferidos no skills.sh para este post; todos vêm da pesquisa primária.

<div class="persona" data-audio="/audio/skills-sh-ranking-campanha-infostealer-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Nadine">
    <img src="/personas/nadine.webp" alt="Retrato de Nadine, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Nadine</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min 32: Nadine discorda do enquadramento do post: o diretório desfaz a recomendação, não a instalação, e falta medir o que a remoção reverteu. Não é a narração do texto.</small></p>
