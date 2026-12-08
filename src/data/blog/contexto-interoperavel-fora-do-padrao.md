---
author: Vinicius Costa
pubDatetime: 2026-12-08T10:30:00Z
title: "Os padrões já existem: a carta do contexto interoperável promete adotá-los, não escrever outro"
description: "A carta que reúne OpenAI, Microsoft, Notion e NVIDIA herda MCP, AGENTS.md e Agent Skills. Memória e histórico ficam como expectativa de privacidade."
tags: [contexto, agentes-de-ia, padroes, interoperabilidade, mcp]
---

## Sumário Executivo

Um grupo de empresas que constroem agentes e sistemas de contexto publicou em 7 de dezembro de 2026 a carta [Interoperable Context](https://interoperable-context.org/letter). O texto defende que o contexto do usuário, isto é, bases de conhecimento, instruções, skills e artefatos, possa ser levado de um agente para outro. A página de colaboradores mostra quatro logos: OpenAI, Microsoft, Notion e NVIDIA.

A carta não apresenta especificação nova. Ela nomeia quatro padrões que já existem, promete adotá-los e estendê-los, e promete desenvolver junto o que ainda não existe. Ao mesmo tempo, diz que históricos de conversa, memórias e personalização podem ficar privados dentro do agente ou da plataforma. Leio essa combinação como uma escolha de herança: o que já tem padrão é herdado, e o que não tem fica fora da promessa. Se essa leitura se sustentar, a parte do contexto que mais custa a um usuário trocar é justamente a que a carta deixa como expectativa de privacidade.

## O que a carta chama de contexto

Contexto, no texto, é o que torna um agente útil: hábitos, preferências, as fontes em que a pessoa confia, a forma como ela trabalha. Interoperável é o que pode ser disponibilizado a agentes diferentes, "through common formats and protocols, so people can choose different tools for different tasks".

Os exemplos são três. Uma base de conhecimento compartilhada entre vários agentes. Plugins, skills e instruções reaproveitados de uma fonte só, em qualquer agente. Documentos e artefatos que um agente cria e outro usa. Nenhum dos três é histórico de conversa. São coisas que já têm formato publicável: arquivo, diretório, manifesto, descrição de ferramenta.

## O que a carta não promete

O parágrafo decisivo começa com uma negação: "Not all data needs to be interoperable". O resto da frase dá duas razões: usuários e plataformas podem esperar que históricos de conversa, memórias, personalização e outros estados internos fiquem privados dentro de um agente ou da plataforma que o hospeda; e provedores podem precisar proteger informação proprietária de modelo e de sistema.

A construção importa. "May reasonably expect" não é proibição nem garantia: é uma expectativa que a carta reconhece como razoável. Logo antes, o texto diz que, à medida que novos tipos de contexto surgirem, "we should consider making those interoperable too". Ou seja, a porta da memória não está fechada; está sem compromisso. É diferente de dizer que memória nunca será interoperável, e é o que a carta efetivamente escreve.

## Quem está na página

Os quatro logos são OpenAI, Microsoft, Notion e NVIDIA. A carta cita o [MCP](https://www.anthropic.com/news/model-context-protocol), criado pela Anthropic, ao lado de AGENTS.md, Agent Skills e Agent Plugins como padrões "widely adopted". A Anthropic não aparece entre os colaboradores da página.

O que dá para afirmar é isso: o padrão que a carta usa como base tem um criador, e esse criador não assina o documento que o adota. Não localizei declaração da Anthropic sobre a carta até a manhã de 8 de dezembro. A ausência de logo não prova recusa, e não escrevo que houve. Também não tiro daí uma conclusão sobre a força do grupo: quatro empresas grandes não são a indústria, e a página é só uma página.

## O que a carta não tem

Não há número, adoção medida, prazo, especificação técnica, governança nem licença. A frase sobre adoção diz que o crescimento dos padrões citados "suggests that interoperable context is both possible and useful", sem apresentar dado. O compromisso está em duas partes: "Where standards already exist, we will adopt and extend them. Where they don't, we will develop them together as AI evolves."

A primeira parte tem nome, versão e implementação por trás. A segunda tem um verbo no futuro e um convite por e-mail, join@interoperable-context.org, para quem quiser entrar no grupo de trabalho. Não é pouco: é o compromisso possível numa carta de intenção. Só não é um padrão, e vale não confundir os dois.

## Para quem constrói

Três consequências práticas, todas condicionadas ao que a carta diz.

Instrução, skill e artefato passam a ser tratados como ativos portáveis. Se o seu produto guarda a configuração do agente em formato proprietário, a carta é um argumento a favor de exportar isso como arquivo legível, porque é o que o padrão herdado já descreve.

Memória é decisão de produto, não de padrão. A carta não nomeia nenhum formato para memória ou personalização, e a única frase sobre o assunto é a expectativa de privacidade. Quem quer que o usuário leve o que o agente aprendeu precisa desenhar a exportação por conta própria, sem padrão para se apoiar.

A expectativa de privacidade corta nos dois sentidos. Ela é a justificativa que a plataforma tem para manter o estado interno onde está, e é também a única coisa que um concorrente precisa respeitar. Se o lock-in se muda para a memória, como leio, ele se muda para o lugar onde a carta escolheu não legislar.

## Conclusões

A carta é uma escolha de herança, não de invenção. Herdar o que já existe é a decisão de menor atrito e a mais fácil de anunciar por quatro empresas ao mesmo tempo. O custo dessa escolha aparece na fronteira: o que não tem padrão fica de fora, e o texto chama isso de expectativa de privacidade.

Para quem constrói sobre agentes, o teste é simples. Pegue o que o seu agente sabe sobre um usuário e pergunte se isso sairia com ele ao trocar de fornecedor. Se a resposta depende do seu próprio código, a interoperabilidade da carta não chega até ali, e a decisão continua sendo sua.

## 📎 Fonte Original

- Carta Interoperable Context, "Last updated December 7, 2026": https://interoperable-context.org/letter
- MCP, Anthropic: https://www.anthropic.com/news/model-context-protocol
- AGENTS.md: https://agents.md/

<div class="persona" data-audio="/audio/contexto-interoperavel-fora-do-padrao-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Vicente">
    <img src="/personas/vicente.webp" alt="Retrato de Vicente, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Vicente</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 2 min 18: Vicente separa o que o agente lê do que ele vive e fecha com uma regra: o que você não poderia ter escrito à mão não sai com você. Não é a narração do texto.</small></p>
