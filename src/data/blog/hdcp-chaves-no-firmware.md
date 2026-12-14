---
title: "A chave privada do HDCP 2.x estava no firmware público, e a revogação atinge quem comprou o monitor"
author: Vinicius Costa
pubDatetime: 2026-12-14T09:30:00Z
featured: false
draft: false
tags:
  - seguranca
  - drm
  - firmware
description: 'Um agente achou 12 chaves privadas de HDCP 2.x em 814 firmwares públicos, de 303 modelos e 31 marcas. As chaves decifram vídeo protegido.'
---

Em outubro, um agente de IA foi procurar sinais de reconhecimento de conteúdo no firmware de um monitor. Não achou nenhum. Achou um certificado de receptor HDCP 2.x com a chave privada ao lado.

[Xusheng Li](https://binary.ninja/2026/12/10/breaking-hdcp-2x-keys-in-the-firmware.html), da Vector 35, que faz o Binary Ninja, mandou o agente varrer todo firmware público de monitor que conseguisse achar. A varredura chegou a 814 imagens, 303 modelos e 31 marcas, com 12 identidades de receptor e chave privada. O HDCP protege o link entre a fonte, como um Mac, e a tela. O sistema prevê revogar a identidade de um receptor comprometido, e a lista publicada pela DCP não tem nenhuma identidade revogada. Se a lista for usada, o aparelho que perde a reprodução protegida é o que está na casa de alguém.

## Sumário Executivo

O HDCP 2.x não caiu por criptografia fraca. A chave privada de um receptor estava num arquivo de firmware que qualquer pessoa baixa. A varredura achou 12 identidades com chave privada, presentes no firmware de 303 modelos. A chave sozinha não bastava: um segundo segredo global, o LC128, foi recuperado fora do firmware, e com os dois Li decifrou vídeo protegido. Dois monitores de varejo, um Pixio e um Samsung, foram confirmados ao vivo apresentando identidades vazadas. A revogação é o único remédio previsto e, pelo que a fonte apurou, nunca foi usada. Se for usada, atinge aparelho legítimo que compartilhe a identidade revogada, e o comprador não tem como saber se o dele é um deles.

## Onde o segredo estava

Em 2010 a chave-mestra do HDCP 1.x foi publicada, e com ela dá para gerar chaves de aparelho válidas. O 2.x tem desenho criptográfico diferente, e a fonte diz que o da revisão 2.3 parece ter resistido ao tempo. O que vazou aqui não foi a matemática. Foi um arquivo.

A chave não estava num chip protegido. Estava na imagem de atualização que o fabricante deixa para baixar. O certificado tinha assinatura válida da DCP, e a chave privada batia com a pública. Não era uma string perdida no binário.

Algumas chaves estavam ao lado do certificado. Outras exigiram mais trabalho. No firmware do Sony INZONE M9 II, a chave estava num registro criptografado do secure-store da MStar. O agente desempacotou uma camada comprimida, achou o registro pelo marcador de formato e encontrou a constante AES para abri-lo em outro ponto da mesma imagem pública. O cadeado estava na mesma caixa.

O corpus tem 303 modelos de 31 marcas. Samsung aparece com 71, LG com 68, ASUS com 27, Gigabyte/AORUS com 18 e KTC com 15. As outras 26 marcas completam as 31, e a fonte publica a tabela inteira. Mais que a contagem, pesa a repetição: as identidades se repetem entre modelos. A fonte sugere a explicação mais simples, o mesmo scaler, chip receptor ou componente de terceiros com a credencial já provisionada no código. É hipótese do autor, não medição: ele testou poucos aparelhos.

## A chave não bastava

HDCP 2.x não usa a chave de sessão Ks direto. Ele faz XOR de Ks com uma constante de 128 bits compartilhada globalmente, o LC128. O resultado, Ks ⊕ LC128, é a chave do cifrador de conteúdo. Com a chave privada dá para negociar a sessão, mas para decifrar o vídeo falta o LC128.

O agente não achou o LC128 nos firmwares e deu uma explicação plausível: o valor estaria em hardware de criptografia. Li foi atrás do outro lado do cabo, a fonte, e achou o valor num celular. Um OnePlus 7 Pro (modelo GM1915, Android 11 de abril de 2022) carrega a constante num app TEE chamado dxhdcp2. Esse app tinha um comando que respondia se um prefixo batia com o arquivo protegido. Isso bastou para recuperar os 16 bytes. Como o app recusava rodar em aparelho com root, o agente adaptou um exploit de driver de GPU e obteve root em cerca de 5,5 horas.

Com o valor em mãos, a busca refeita achou a constante em 627 arquivos de firmware distintos. Em 262 deles, a chave pública DCP completa vinha logo depois. A fonte resume: "The key was there the whole time, we just failed to detect it." A chave estava lá o tempo todo, só não tinha sido detectada.

A prova veio de hardware real. Li capturou o handshake pelo cabo HDMI, com um breakout de pinos e um analisador lógico, e viu qual certificado cada monitor apresentava. Um Pixio PX278 Wave e um Samsung U32J590 apresentaram identidades vazadas. A equipe de segurança da Pixio confirmou que a identidade e a chave expostas são as que o monitor usa de fato.

O contraponto veio de um LG 27GR83Q-B, que apresentou certificado diferente do que estava no firmware. A LG confirmou que seus aparelhos usam outro certificado. Li admite o limite: testou poucos monitores e não sabe quais outros modelos usam as identidades que achou. As 12 chaves, de qualquer forma, são válidas.

Para usar as chaves além do handshake, ele montou um receptor numa placa AMD/Xilinx ZCU104. Uma nova custa US$ 1.678 e tem oito semanas de prazo, então comprou uma usada no eBay. A placa tem IP de HDCP da AMD, mas o IP exige licença de adotante, e o código verifica um arquivo de licença. Sem ela, pediu ao agente que implementasse HDCP na FPGA do zero. Levou mais de 24 horas de tempo de parede, e funcionou. As 12 chaves autenticaram. O receptor decifrou e gravou frames de Sintel (CC BY 3.0, Blender Foundation) num player de teste Widevine no Chrome. Li diz ter confirmado também captura de Netflix em 4K, mas não publicou essa parte.

## O remédio que, segundo a fonte, nunca foi usado

O HDCP tem revogação. A DCP publica uma lista assinada, o SRM, com identidades comprometidas, e a fonte confere essa lista na autenticação. Li consultou a lista publicada do HDCP 2.x e não havia nenhuma identidade revogada. Ele escreve que o mecanismo parece nunca ter sido usado.

Mesmo com a lista publicada, ela precisa chegar à fonte. Um aparelho embarcado ou pouco atualizado pode demorar a receber um SRM novo, e a implementação pode estar no firmware ou no hardware. Segundo a fonte, a distribuição é menos direta que atualizar um navegador.

Revogar uma identidade compartilhada atinge o aparelho legítimo que a usa. Segundo a fonte, ele pode perder a reprodução protegida, deixando de funcionar com macOS e de tocar Netflix. Em unidade nova, dá para provisionar identidade nova. Em unidade já vendida, é muito mais difícil, porque exige entregar uma chave privada nova, e mandar essa chave em outra imagem pública permite extraí-la de novo.

O contrato de licença da DCP prevê, segundo a fonte, US$ 1 milhão em danos liquidados por quebra material de confidencialidade pelo adotante. O comprador do monitor não é adotante, não assinou o contrato e não tem canal para questionar a identidade que o aparelho apresenta. A punição prevista é para quem vazou. O efeito da correção fica com ele.

Na visão de Li, tirar a chave do firmware público é só o primeiro passo. Ele viu uma imagem com checagem só por CRC32 e nenhuma verificação de assinatura. Se cada aparelho tivesse segredo próprio, um comprometimento não atingiria a frota inteira. E já passou da hora de deixar o RSA-1024.

## O que eu tiro disso

A busca ficou barata. O conserto, não. Um agente varreu centenas de imagens de firmware, e o achado se confirmou em hardware real. O que não encolheu é o resto: distribuir a correção, convencer o fabricante e trocar chave em aparelho que já está na casa de alguém.

Minha leitura é que o caso desloca o problema de lugar. Não é que o HDCP 2.x tenha ficado fraco este ano; é que o segredo compartilhado transformou uma falha criptográfica em decisão comercial. Revogar é barato no papel e caro na prática, porque atinge modelos que já estão em uso e que dividem a mesma credencial. Quem decide não é quem descobriu.

Para quem compra, o incômodo é outro. O risco não é auditável: descobrir qual identidade o monitor apresenta exigiu breakout de HDMI e analisador lógico, coisa que ninguém faz na loja. A informação que decidiria a compra existe, mas só chega a ela quem já quebrou o aparelho.

Para quem constrói com agente, a assimetria mudou de lado. Procurar segredo em artefato publicado ficou barato para quem tem um agente e uma conexão. Esconder e consertar continuam caros, e a diferença entre os dois lados é o que mede o estrago.

## O que fica de fora

O limite mais importante é o número. As identidades aparecem no firmware de 303 modelos, mas só dois monitores de varejo foram confirmados ao vivo. Não há medição de quantos aparelhos em uso dependem dessas identidades.

A cronologia selecionada da fonte não registra resposta da Samsung sobre o U32J590, nem de ASUS ou MSI sobre uso real. A LG disse que as chaves de produção são separadas. A DCP respondeu que não vai poder responder a nenhuma pergunta sobre o assunto.

A fonte promete uma parte 2, sobre outros mecanismos para extrair chaves que não estão no firmware. Este post não cobre isso.

## Conclusões

A consequência que sobrou fora da discussão é esta: a única correção disponível passa pelo mesmo canal que criou o problema. Trocar a identidade de um aparelho em campo exige entregar firmware novo, e firmware público é exatamente onde a chave estava. Enquanto esse canal não for assinado, cada correção pode virar o próximo vazamento.

Para quem tem um desses monitores, isso significa que a reprodução protegida depende de uma decisão de terceiro e de uma atualização que talvez nunca chegue. Não há nada para instalar hoje.

## 📎 Fonte Original

Primária: Xusheng Li (Vector 35 / Binary Ninja), "Breaking HDCP 2.x -- Part 1: Keys in the Firmware", publicado em 10/12/2026. https://binary.ninja/2026/12/10/breaking-hdcp-2x-keys-in-the-firmware.html

Secundária: Matthew Green, "Reposted: A cryptanalysis of HDCP v2.1", 2012. https://blog.cryptographyengineering.com/2012/08/27/reposted-cryptanalysis-of-hdcp-v2/

Secundária: Schneier on Security, sobre a chave-mestra do HDCP 1.x, 2010. https://www.schneier.com/blog/archives/2010/09/master_hdcp_key.html

<div class="persona" data-audio="/audio/hdcp-chaves-no-firmware-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Caio">
    <img src="/personas/caio.webp" alt="Retrato de Caio, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Caio</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min: Caio olha o caso pelo lado do comprador: o segredo compartilhado empurra o custo da correção para quem está com o monitor na mesa, e o que ele faria na segunda é cobrar atualização assinada no contrato. Não é a narração do texto.</small></p>
