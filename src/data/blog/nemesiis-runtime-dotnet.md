---
title: "NemesIIS: a falha mora no .NET Framework que vem ligado no Windows; 81 servidores do governo dos EUA em 13 horas"
author: Vinicius Costa
pubDatetime: 2026-12-15T09:15:00Z
featured: false
draft: false
tags:
  - seguranca
  - vulnerabilidade
  - asp-net
description: 'O CVE-2026-142748 está no pipeline do ASP.NET, dentro do .NET Framework: um request sem login basta e 81 servidores do governo dos EUA ganharam web shell.'
---

Em 8 de dezembro, a Microsoft corrigiu o [CVE-2026-142748](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748), uma execução remota de código sem autenticação no ASP.NET. ASP.NET é o framework que roda aplicações web dentro do IIS, o servidor web do Windows. Ele vem junto com o .NET Framework, o runtime que acompanha o sistema.

A primeira tentativa observada pela [Infrawatch](https://infrawatch.com/blog/artex-us-government-servers-nemesiis) foi às 07:28 UTC do dia seguinte. Até 10/12, às 02:09 UTC, o atacante tinha web shell funcional em 81 servidores do governo dos EUA, de 65 órgãos. A velocidade tem explicação: a falha está no runtime que vem ligado em qualquer Windows Server com ASP.NET habilitado. Ninguém precisa ter um site próprio para estar exposto.

## Sumário Executivo

A Microsoft corrigiu o CVE-2026-142748 em 8/12. A falha está no pipeline de compilação do ASP.NET, dentro do .NET Framework, e afeta IIS com ASP.NET habilitado na configuração padrão. Basta um request HTTP sem autenticação. A Infrawatch registrou web shells funcionais em 81 servidores do governo dos EUA, num registro mantido pelos próprios atacantes. A [SOCRadar](https://socradar.io/blog/global-nemesiis-pandemic/) descreveu um segundo operador, com loaders em memória em 532 servidores IIS em 56 países. O conserto listado pela Microsoft é o update do .NET Framework, seguido de reinício. Limpar o disco não basta: as machine keys precisam ser rotacionadas e o w3wp.exe precisa ser investigado.

## Onde a falha mora

A MSRC dá CVSS 9.8 na base, marca "Exploited: Yes" e, na revisão de 9/12, diz que tinha evidência confiável de ataques observados. A mesma página marca "Publicly disclosed: No", o que não bate com a publicação do pesquisador em 8/12.

Pela FAQ da MSRC (tradução minha), um atacante sem autenticação envia um request montado para uma aplicação ASP.NET em .NET Framework que usa compilação em tempo de execução. A execução acontece com as permissões dessa aplicação, e nenhuma interação do usuário é necessária. O pipeline também é usado por aplicações de terceiros e por frameworks web, e qualquer uma que o use pode ser afetada.

O pesquisador Adam Kues, da [Searchlight Cyber](https://www.slcyber.io/research/nemesiis), confirmou a falha numa instalação limpa do Windows, com IIS e ASP.NET habilitados e o site padrão intocado. O gatilho está no padrão. O ASP.NET compila páginas em VB.NET por default, e o VB.NET vem instalado com o .NET Framework. Toda instalação padrão tem um .aspx comprimido na pasta WinSxS, sem declaração de linguagem, que o ASP.NET trata como VB.

No [writeup](https://www.slcyber.io/research/nemesiis-writeup), a cadeia tem três peças em alto nível: um path traversal no tratamento legado de caminhos, uma confusão entre caminho e query num rewrite com cookieless, e uma injeção de código no compilador VB.NET, que recebe o nome do arquivo sem escape. O autor resume: qualquer instalação com IIS e ASP.NET que tenha um aspx em VB, ou sem linguagem declarada, cai com um único request. A cadeia passa por código nativo do IIS e por ASP.NET; o update que fecha a porta, porém, é o do .NET Framework. É esse que a MSRC lista, nas versões 3.5 e 4.6.2 a 4.8.1, para Windows 10, Windows 11 e Windows Server 2016, 2019, 2022 e 2025. O writeup fala em Windows Server 2012 a 2025; a lista da MSRC cobre de 2016 a 2025. O inventário precisa partir da versão real de cada máquina.

A [OpenAI](https://openai.com/index/vulnerability-response-with-ai/), cujos modelos Daybreak e Codex foram usados na descoberta, diz que a falha é uma cadeia de erros lógicos no software compartilhado pelo Exchange e pelo SharePoint. No Exchange testado, a execução não exigia login. No SharePoint, exigia conta com permissão para editar conteúdo do site. Confirmar uma versão vulnerável diz pouco sobre a outra. Segundo a MSRC, .NET 5 em diante e .NET Core não são afetados.

## O que o patch não resolve

O update fecha a porta para o próximo request. Não tira o que já entrou.

A CISA incluiu a falha no catálogo KEV em 9/12, com prazo até 12/12. O catálogo marca `knownRansomwareCampaignUse` como Known. Esse campo é da CISA; a SOCRadar registra "None found" para ransomware nas duas operações, e a Infrawatch não menciona ransomware no relatório.

Recomendações, em ordem:

1. Instalar o update do .NET Framework e reiniciar, como pede a MSRC.
2. Rotacionar as machine keys, mesmo sem web shell identificada. A Infrawatch diz que a web shell conseguia extrair as chaves que cifram sessões de usuário, e uma chave já copiada continua valendo depois do patch.
3. Investigar o w3wp.exe e conferir os logs do HTTP.sys.
4. Se houver suspeita de loader em memória, capturar imagem de memória do w3wp.exe antes de reciclar o pool de aplicativos.

## As duas operações

A Infrawatch atribui a operação a um ator de língua chinesa e avalia como "almost certain" que ele usou o ARTEX, um framework ofensivo agêntico baseado em IA, ou um fork. Os indícios: as tarefas se chamam intent, o diretório de tarefas é igual ao da imagem oficial do ARTEX, e aparecem scripts auxiliares vistos em outras intrusões. A Infrawatch considera "highly likely" que o framework orquestrou as invasões em paralelo: 928 tarefas em 13 horas, mais de uma por minuto.

O ator mantinha um registro próprio: 144 web shells em 92 servidores, 123 funcionais em 81. O primeiro registro é de 09/12 às 13:24 UTC e o último de 10/12 às 02:09 UTC. Em 31 servidores, a shell chegou a NT AUTHORITY\SYSTEM. São números do registro do atacante, não uma contagem independente de vítimas. Entre os 65 órgãos há 10 federais (três são cortes), 10 estaduais e 45 municipais. Houve tentativas sem sucesso contra pelo menos 1.386 servidores militares dos EUA, um contratante de defesa e duas agências federais de saúde.

A SOCRadar descreve outro operador, com infraestrutura na Hosteons, de Singapura. Ele colocou loaders em memória em 532 servidores IIS expostos, em 56 países, a partir de uma lista de 25.405 endpoints. O primeiro loader foi confirmado às 11:06 UTC de 10/12. Entrou na rede interna de 23 organizações e levou credenciais de domínio, caixas de correio, chaves de nuvem e bancos de dados. A SOCRadar também achou o ARTEX instalado no servidor desse operador, servindo um modelo DeepSeek.

Os dois relatórios citam o ARTEX. A SOCRadar diz não ter achado infraestrutura, ferramenta ou vítima em comum entre as operações. Os números do primeiro operador da SOCRadar (150 web shells em 92 hosts) e os da Infrawatch (144 em 92) são parecidos; não consigo confirmar que sejam o mesmo grupo.

A diferença de detecção é a parte prática. O primeiro deixou web shell em disco, e um scan de arquivos acha. O segundo roda um loader sem arquivo dentro do w3wp.exe. A SOCRadar diz que scans de web shell baseados em arquivo não vão encontrá-lo.

Em 14/12, reportagens passaram a dar nomes de órgãos, entre eles NASA, DOE e USPTO. Segundo TNW, Politico e SecurityWeek, os próprios atacantes expuseram seus registros online por descuido, e SOCRadar, Hudson Rock e Infrawatch os acharam. Os nomes vêm desses dados, não de confirmação oficial. As contagens também não batem: a SOCRadar fala em 11 agências federais; a Infrawatch, em 7 agências e 3 cortes.

## O que eu tiro disso

A descoberta não foi automática. O próprio pesquisador escreve que os modelos ainda pediram muita orientação: onde olhar, onde não olhar e como encadear os achados até a RCE. O que encurtou o prazo está na camada de ação. Um request é fácil de automatizar, e um harness o dispara em paralelo contra listas de milhares de alvos. A Infrawatch estima, como provável, cerca de 23 horas entre o patch e o acesso funcional nos servidores do governo.

"Não rodamos ASP.NET" não responde nada. A falha não depende de site próprio, e a Searchlight a confirmou com o site padrão. Se a máquina tem IIS, ASP.NET habilitado e .NET Framework na faixa afetada, ela entra no inventário. O inventário é por máquina, não por aplicação.

A limpeza depende de saber qual operador passou. Quem olha só o disco e não acha arquivo suspeito pode estar olhando a máquina que o loader em memória já visitou. A pergunta é onde o código está agora: no disco, na memória ou nos dois.

## O que fica de fora

- Os números de Infrawatch e SOCRadar são registros dos atacantes, não contagem independente de vítimas.
- Os 510 mil servidores IIS com ASP.NET clássico que a Infrawatch viu expostos em 11/12 (110 mil nos EUA) não são 510 mil vulneráveis. A Infrawatch diz que não dá para avaliar isso pelo número da versão.
- Os blogs falam em mais de 300 organizações possivelmente afetadas. É estimativa potencial, não confirmada.
- A reportagem original da Reuters devolveu 401 e CAPTCHA. Cito o que ela trouxe pelas versões de TNW, Politico e SecurityWeek.
- Não há payload, URL maliciosa nem passo a passo aqui.

## Conclusões

Não aparecer na lista do atacante não é atestado de limpeza: a lista é o que ele anotou no próprio registro, e o registro só apareceu porque a pasta de trabalho dele ficou legível publicamente às 09:46 UTC de 10/12, segundo a linha do tempo da Infrawatch. Quem tem Windows Server com .NET Framework na faixa afetada e ASP.NET habilitado precisa tratar cada máquina como candidata a ter sido visitada entre 9 e 10/12, independente do nome que circula nas reportagens. A conferência começa pela versão do .NET Framework na máquina, não pelo site que ela hospeda.

## 📎 Fonte Original

Primárias:

- MSRC, CVE-2026-142748, revisado em 09/12/2026: https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748
- Searchlight Cyber, Adam Kues, "NemesIIS: Pre-Authentication Remote Code Execution in Microsoft IIS and ASP.NET Framework", 08/12/2026: https://www.slcyber.io/research/nemesiis
- Searchlight Cyber, "NemesIIS: The Path to RCE in Microsoft IIS", 09/12/2026: https://www.slcyber.io/research/nemesiis-writeup
- OpenAI, "Scaling a coordinated response to critical vulnerabilities", 08/12/2026: https://openai.com/index/vulnerability-response-with-ai/
- Infrawatch, 11/12/2026: https://infrawatch.com/blog/artex-us-government-servers-nemesiis
- SOCRadar, 12/12/2026: https://socradar.io/blog/global-nemesiis-pandemic/

Secundárias:

- Reuters, 14/12/2026 (original inacessível na leitura; ver TNW, Politico e SecurityWeek): https://www.reuters.com/legal/government/us-space-energy-patent-agencies-hit-by-new-ai-hacking-wave-data-shows-2026-12-14
- TNW, 14/12/2026: https://thenextweb.com/news/ai-hacks-nasa-us-agencies-microsoft-iis
- Politico, 14/12/2026: https://www.politico.com/news/2026/12/14/hackers-microsoft-nemesiis-vulnerability-01210254
- SecurityWeek, 14/12/2026: https://www.securityweek.com/us-government-servers-hacked-via-nemesiis-flaw-in-ai-driven-attacks/
- CISA, catálogo KEV, consultado em 15/12/2026: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json

<div class="persona" data-audio="/audio/nemesiis-runtime-dotnet-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Nadine">
    <img src="/personas/nadine.webp" alt="Retrato de Nadine, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Nadine</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min 09: Nadine cobra o denominador que falta: os números de vítimas são o registro do atacante, e ninguém mediu quantas máquinas estavam de fato na faixa afetada. Não é a narração do texto.</small></p>
