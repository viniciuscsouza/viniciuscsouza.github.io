---
title: "Cinco CVEs, cerca de 3.000 dependentes diretos e nenhuma versão corrigida: o problema do orjson é quem pode publicar a correção"
author: Vinicius Costa
pubDatetime: 2026-12-13T09:30:00Z
featured: false
draft: false
tags:
  - seguranca
  - open-source
  - engenharia
description: 'A Trail of Bits e a OpenAI demonstraram falhas no orjson, que tem cerca de 3.000 dependentes diretos e segue sem versão corrigida. O conserto tem prazo.'
---

A versão mais recente do `orjson` no PyPI é a 3.13.0, publicada em 7 de outubro, e ela tem cinco CVEs atribuídos e nenhuma correção. A Trail of Bits descobriu as falhas em 25 de julho, avisou o mantenedor em 6 de agosto e tornou o caso público em 10 de dezembro, num [relatório assinado por dois pesquisadores da própria Trail of Bits e um da OpenAI](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/). No intervalo, o mantenedor publicou duas versões novas, a 3.12.0 e a 3.13.0, nenhuma delas com a correção. O prazo que a Python Software Foundation tinha marcado para o advisory, 17 de novembro, venceu sem resposta: 103 dias depois do primeiro aviso da Trail of Bits.

A biblioteca é muito usada. São por volta de 8 milhões de downloads por dia, cerca de 3.000 pacotes que dependem dela diretamente e outros 17.000 que dependem de forma indireta, segundo a contagem da própria Trail of Bits.

## Sumário Executivo

O `orjson` tem duas classes de falha demonstradas em teste, uma que permite execução de código ao serializar dado não confiável e outra que permite alterar o que a aplicação lê ao interpretar JSON não confiável. Não existe versão corrigida, e a conferência feita no PyPI hoje mostra que a última continua sendo a de 7 de outubro. O conserto disponível é um fork da Trail of Bits com a mesma API, mantido até 31 de maio de 2027, sem garantia de continuidade depois disso. O que o caso ensina não é sobre o `orjson`: é sobre a pergunta que se faz a uma dependência.

## Duas falhas, dois lados do parser

As duas equipes encontraram problemas diferentes no mesmo lugar, e as duas demonstraram execução de código nos seus testes.

A primeira falha está na serialização. O `orjson` permite execução arbitrária de código ao serializar dado não confiável, o que inverte a intuição de que o risco mora na entrada: aqui ele aparece na saída, quando o objeto que veio de fora é transformado de volta em texto.

A segunda está na leitura, e é a mais estranha. A OpenAI encontrou uma otimização de cache chave-valor na deserialização que usa uma função de hash fraca. Com ela dá para forjar ou reescrever o conteúdo de um payload, não só dentro de uma operação mas entre operações separadas, porque o cache do `orjson` persiste de um `loads` para o seguinte, no mesmo processo.

O exemplo que a Trail of Bits publicou usa JWT. Um payload legítimo com a chave `admin` valendo `false` e uma chave de grupo controlada pelo atacante volta do `json.loads` como deveria. O mesmo payload, passado pelo `orjson.loads`, volta como `{'admin': True}`.

O caso que atravessa requisições é pior de ler. Uma requisição anterior guarda `{"admin":false}` no cache do processo. Uma requisição posterior, de outro usuário, manda uma chave que não tem nada a ver, e o `orjson` a interpreta como `admin`. O cache aceita colisão, despejo e sobrescrita a pedido de quem controla a chave, então quem ataca mexe no que outras pessoas recebem da mesma instância.

As duas equipes dizem ter chegado às falhas com modelos da OpenAI, citados como GPT-5.6, GPT-6 e GPT-6 Cyber, sem número de tentativas nem custo.

## O calendário da caixa de entrada

A cronologia é a parte do caso que dá para auditar sem saber nada de Rust.

A Trail of Bits manda o primeiro e-mail em 6 de agosto. Em 14 de agosto sai a 3.12.0, com refatoração do código e sem a correção. Em 19 de agosto a OpenAI encontra os problemas de forma independente e procura Seth Larson, da Python Software Foundation, e Jacob Finkelman, da Rust Foundation, para coordenar. No mesmo dia Larson escreve ao mantenedor. Em 26 de agosto vem a única resposta, e ela não confirma as falhas nem entrega o threat model que foi pedido.

Em 8 de setembro Larson fixa 17 de novembro como prazo para o advisory. Em 7 de outubro sai a 3.13.0, sem reconhecer nem corrigir o que estava reportado. Em 15 de outubro o CNA da OpenAI atribui três CVEs: CVE-2026-111182, CVE-2026-111186 e CVE-2026-111189. Em 2 de novembro o CERT reconhece as falhas, atribui outras duas, CVE-2026-120505 e CVE-2026-120506, e informa que também não conseguiu falar com o mantenedor.

O prazo vence em 17 de novembro sem resposta: 103 dias desde a divulgação da Trail of Bits e 90 desde a da OpenAI, pela conta do próprio relatório. Em 23 de novembro as duas equipes se conectam. A publicação sai em 10 de dezembro.

Cinco CVEs atribuídos, duas releases publicadas no intervalo e nenhuma correção. Um CVE é um registro, não um conserto.

## O que substitui, e o que a troca custa

A recomendação da Trail of Bits é migrar para o `json` da biblioteca padrão ou para o `jiter`, se o desempenho e a API atenderem. É um "se" grande: o `orjson` é cerca de dez vezes mais rápido que a biblioteca padrão e tem suporte a tipos NumPy que as outras não trazem embutido. Em 11 de dezembro a recomendação foi corrigida. Antes apontava para o `pydantic_core`, agora aponta para o `jiter`. Quem leu a página no primeiro dia leu outro conselho.

Para quem não consegue trocar agora, a saída é o `meteorjson`, o fork da própria Trail of Bits. Ele mantém a API do `orjson` 3.13, foi testado contra dependências downstream conhecidas e muda só o necessário: as correções, melhorias de CI e um threat model que o projeto original não tinha.

O fork tem prazo. A Trail of Bits vai corrigir falhas confirmadas até 31 de maio de 2027, seja encontrando, seja recebendo relato de fora. Depois disso, nas palavras do relatório, nem a manutenção nem a passagem para outra organização estão garantidas, e o plano deve ser sair do `meteorjson` antes do fim da janela.

A troca tem caminho publicado, mas não é automática. O relatório traz `sed` para reescrever imports, `uv add meteorjson` e `uv remove orjson`, ou `meteorjson>=3.12,<4` no `requirements.txt`, e `uv tree --frozen --invert --package orjson` para achar dependência transitiva. Import com alias, import de vários módulos na mesma linha e texto que parece import dentro de string multilinha ficam para revisão à mão, e o relatório pede para rodar a suíte inteira antes de publicar. Existe ainda um shim, `meteorjson[orjson]`, que redireciona os imports por hook e não remove o pacote original do ambiente. A Trail of Bits também publicou uma skill, `migrate-orjson-to-meteorjson`, para que um agente faça a troca. É o formato novo de pacote de segurança: a ferramenta de correção entregue no mesmo formato que o agente lê.

## O que eu tiro disso

O número que costuma fechar uma discussão sobre dependência, o de downloads, é o que menos diz aqui. Oito milhões por dia medem adoção. Não medem se existe alguém com permissão de publicar no índice do PyPI e disposição de fazer isso numa terça-feira.

A pergunta que eu passei a fazer a uma dependência é outra: quem consegue publicar a correção, e em quantos dias? Se a resposta depende de uma pessoa, o risco é de uma pessoa, qualquer que seja o tamanho da base de usuários. O `orjson` não é um projeto abandonado no sentido público: o mantenedor publicou versões em agosto e em outubro. Ele é um projeto onde a correção de segurança não saiu, e o processo formal inteiro, com CERT, PSF, CNA e cinco CVEs, não mudou isso. Idade do último release também não serve de sinal, porque houve dois.

## O que fica de fora

O post tem um lado só. O mantenedor não se manifestou publicamente, e o relatório descreve o que chegou até ele, não o que ele pensa. Não há, nesse material, uma versão dele sobre a recusa em confirmar as falhas nem sobre o prazo perdido.

As duas falhas foram demonstradas por quem as encontrou, nos testes das duas equipes. O relatório não registra teste feito por alguém de fora delas.

Também não há auditoria do `meteorjson`. O fork tem threat model, testes contra dependências downstream e uma promessa de manutenção datada. Não tem revisão de terceiro.

O limite de baixo da lista de versões afetadas é "pelo menos 3.10.6", de julho de 2024. Versões mais antigas podem estar afetadas, e o relatório pede para não fazer downgrade como contorno.

## Conclusões

Se o seu projeto depende do `orjson`, direta ou indiretamente, a decisão desta semana é concreta: rodar `uv tree --frozen --invert --package orjson` para ver quem puxa, medir se o `jiter` ou a biblioteca padrão atendem, e, se não atenderem, entrar no `meteorjson` sabendo que ele tem prazo.

## 📎 Fonte Original

- [Unpatched critical vulnerabilities in orjson](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/) — Trail of Bits, 10/12/2026, com o relatório, a cronologia de divulgação e o fork `meteorjson`.
- [orjson no PyPI](https://pypi.org/project/orjson/) — conferido em 13/12/2026: a versão mais recente continua sendo a 3.13.0, de 7 de outubro.
- [meteorjson no PyPI](https://pypi.org/project/meteorjson/) — fork da Trail of Bits, versão 3.13.0, de 9/12/2026.
- [jiter](https://github.com/pydantic/jiter/) — parser alternativo em Rust, apontado na recomendação atualizada.

<div class="persona" data-audio="/audio/orjson-sem-versao-corrigida-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Helena">
    <img src="/personas/helena.webp" alt="Retrato de Helena, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Helena</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 1 min 46: Helena recusa o fork com prazo de validade e propõe medir o custo da troca antes. Não é a narração do texto.</small></p>
