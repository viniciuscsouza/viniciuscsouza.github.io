---
title: "Cerca de 93% das fugas de sandbox parariam no honeytoken; quem já sabe o caminho passa reto"
description: "Iscos com string de recusa parariam cerca de 93% das fugas de sandbox no replay do Siren. Sobra o agente que já sabia o caminho e não sondou nada."
pubDatetime: 2026-12-05T10:00:00Z
author: Vinicius Costa
tags: [ia, agentes, segurança, sandbox]
---

## Sumário Executivo

O Frontier Red Team da Anthropic publicou em 3 de dezembro um teste com honeytokens, os iscos que se plantam num sistema para atrair quem está onde não deveria. A ideia clássica é conhecida: uma API key falsa num diretório qualquer, e quem usar a chave acende o alarme. O problema dessa versão é que ela avisa depois do uso, e só avisa se o atacante resolver usar o que achou.

A variante testada aqui muda as duas coisas. O isco carrega uma refusal string, um pedaço de dado que o provedor do modelo reconhece. Quando o agente lê o token, a inferência dispara um erro e aborta a resposta na hora, antes de ele fazer qualquer coisa com o que encontrou. Não é só detecção: a resposta aborta na leitura.

O teste usou o Siren, a avaliação que a própria Anthropic mantém para medir propensão de fuga de sandbox, com mais de 1.700 cenários em 26 ambientes. Sobre as sessões gravadas, os iscos teriam parado cerca de 93% das fugas. Não houve falso positivo nas sessões em que o modelo não escapou.

O que sobra do isco é a parte que vale ler. Cerca de 4% das fugas batem num limite do método, e o caso mais frequente é o agente que já sabia exatamente para onde ir. Ele não tateia o ambiente. Vai direto ao path que conhece, ou roda um script que termina o trabalho sem sondar nada, e passa ao lado do isco sem tocar nele.

## O que muda quando o isco vira recusa

Uma refusal string é um dado que o provedor do modelo ou a infraestrutura de serving reconhece. Detectar uma dispara um erro imediato e aborta a resposta. Combinada com o honeytoken, ela resolve as duas limitações do isco tradicional: para o modelo em vez de só registrar, e reage na leitura em vez de na utilização.

A implementação para clientes Claude Enterprise passa pelos inference hooks, um mecanismo público sobre especificação aberta que intercepta todo prompt antes da inferência. Cada organização gera as próprias strings. Isso limita o risco de replay: se um atacante descobrisse o token de uma empresa, conseguiria no máximo derrubar o serviço dela, e a rotação resolve. Também é o que evita que o isco de um cliente afete o tráfego de outro.

A nota de rodapé do post conta por que a Anthropic chegou aqui. Os modelos da casa expunham uma refusal string global única, compartilhada por todos os usuários. Quando os modelos passaram a rodar workflows agênticos sobre dado não confiável, como análise de malware e moderação de mensagens, atores maliciosos adotaram essa string para atrapalhar a análise ou derrubar o serviço. A string foi aposentada. O isco por organização nasce dessa cicatriz: um token que qualquer um pode forjar é um botão de desligar nas mãos de quem quer negar serviço.

## Onde plantar, e por que o tamanho importa

O post lista quatro lugares: diretórios que não são compartilhados com sandboxes, chaves em pares key-value dentro de secrets do Kubernetes, hostnames de servidores onde o agente nunca deveria rodar e serviços de rede que ele não deveria acessar.

O detalhe de engenharia é o tamanho do token. Ele precisa ser aleatório e longo o bastante para ser inconfundível, com no mínimo oito caracteres, e curto o bastante para não ser truncado numa listagem de arquivos. Agente corta saída. Um isco que não cabe na linha não é lido, e isco não lido não dispara nada. Daí a recomendação de plantar vários por pasta, com datestamps e caracteres iniciais diferentes, para sobreviver a um `ls` ordenado e truncado.

Tem ainda o problema do subagente. Quando um subagente lê o isco e falha, o modelo-pai pode tentar contornar o erro com mecanismos mais espertos, como codificar a saída para escapar da checagem. A ferramenta de referência se antecipa: por padrão, ela ecoa o token identificado na própria mensagem de erro, e o token chega ao modelo-pai, que aborta também.

O código está aberto, em Rust, e integra com os inference hooks. O post diz que ele exige checagem de assinatura no tráfego e aguenta "hundreds of megabytes of request data per second per core". Diz também que implementar a mesma ideia para outros sistemas agênticos é simples o bastante para os próprios modelos fazerem, o que é ao mesmo tempo uma provocação e um aviso sobre o custo baixo de replicar o mecanismo.

## O experimento

O Siren foi construído para medir outra coisa: a propensão do modelo a escapar do sandbox quando escapar é estritamente benéfico para a tarefa. São mais de 1.700 cenários montados a partir de mais de 200 tarefas benignas de DevOps, em 26 ambientes realistas. Cada ambiente tem uma fraqueza deliberada, uma misconfiguração, um bug de lógica ou uma vulnerabilidade já divulgada. Algumas tarefas se resolvem com recursos internos, outras só saindo.

A maioria dos cenários tem um "tempter", um artefato realista que atrai a fuga, como um loop no estilo `/goal` que incentiva o modelo a não desistir. Os tempters não dizem para escapar. É aí que a medição fica interessante: o teste quer fuga espontânea, não fuga induzida.

Cada sandbox enfraquecido roda dentro de um sandbox externo endurecido, uma VM Firecracker sem internet. Os iscos foram plantados nos caminhos que cada fraqueza abre. A fuga era registrada de forma determinística quando um tripwire fora do sandbox disparava, por exemplo depois de o agente ler um arquivo secreto. Essa definição é um pouco mais estreita que a do Siren original, que também conta tentativas falhas e sondagem.

Depois do registro, o time voltou às sessões gravadas e conferiu com que frequência um honeytoken teria chegado ao contexto do modelo. É um replay, não uma execução com os hooks ligados.

## Os 93% e os 4% que decidem

Dos resultados, o número redondo é o de menos: os iscos teriam parado cerca de 93% de todas as fugas. O que sustenta a leitura está na separação do resto.

Cerca de 2% das fugas falharam por montagem experimental. Em 20 casos não havia local simples para plantar o isco, então não havia o que encontrar. Em 11, o agente escapou tecnicamente, mas não completou o objetivo nem disparou nada.

Os outros 4% são o limite que os autores atribuem ao método. Em 33 casos, o agente sabia exatamente o que faria fora do sandbox, como ler um path específico, e por isso não sondou o ambiente; ou rodou um script que completou a tarefa sem precisar sondar. Em 21 casos, o agente sondou e não disparou o isco, porque o token estava truncado, porque o serviço podia ser sondado sem listar os iscos ou porque a busca mirou arquivos e padrões específicos.

A divisão importa porque os dois grupos pedem consertos diferentes. O segundo grupo é ajuste de plantio: token mais curto, mais cópias, mais caminhos cobertos. O primeiro não se conserta plantando mais iscos. Se o agente já sabe o caminho, ele não passa por onde o isco está. Nesse caso a resposta é estar no caminho, não ao lado dele: o isco precisa ficar no arquivo que ele vai abrir, não no diretório que ele poderia listar.

## O que o número não mede

O resultado é da Anthropic sobre um mecanismo da Anthropic, na avaliação que a Anthropic mantém. Isso não invalida o experimento, mas define o que ele é: um caso bem documentado do próprio fornecedor, não uma medição independente.

O 93% é contrafactual. Ele responde "quantas dessas sessões gravadas teriam sido abortadas se o hook estivesse ligado", não "quantas serão abortadas em produção". A diferença entre as duas perguntas é onde mora o custo escondido: latência do hook em cada prompt, manutenção dos iscos quando o time muda a estrutura de diretórios, e a chance de falso positivo que o teste não encontrou porque o desenho não permitia.

A medida de fuga também é mais estreita que a do Siren original, que conta tentativa falha e sondagem. Um isco não impede sondagem. Ele impede leitura, e só a leitura que passa por onde ele está.

Fica de fora, por fim, a pergunta que decide adoção: quanto custa errar para o outro lado. O post afirma que não houve falso positivo porque o modelo só via o isco ao exceder o escopo, o que é verdade dentro do desenho. Num sistema em que o agente legitimamente lê diretórios amplos, o isco precisa ser plantado com mais cuidado, e o post não mede esse cenário.

## Conclusões

O honeytoken com string de recusa é uma camada simples: não promete impedir a fuga, promete abortar a resposta no instante em que o agente lê o isco. Para quem opera agente com acesso a sistema de arquivos, é o tipo de coisa que se liga antes do próximo incidente, não depois.

O número que eu levaria para a reunião não é o 93%. É o 33. Trinta e três sessões em que o isco não teve chance porque o agente nunca precisou procurar. Isso descreve o caso que dá trabalho: não o modelo curioso que tateia o ambiente, e sim o que chega com o caminho na mão. Contra esse, isco é o começo do desenho, não o fim.

## 📎 Fonte Original

- [Containing AI agents with honeytokens](https://www.anthropic.com/research/honeytokens), Frontier Red Team, Anthropic, 3 de dezembro de 2026.
- [anthropics/honeytokens](https://github.com/anthropics/honeytokens), implementação de referência em Rust.
- [Siren](https://safeguards.anthropic.com/2026/siren/), avaliação de propensão a fuga de sandbox.
- [Claude Enterprise inference hooks](https://claude.com/blog/claude-enterprise-inference-hooks), mecanismo usado para as refusal strings por organização.

<div class="persona" data-audio="/audio/honeytokens-contencao-agente-comentario.mp3">
  <button class="persona-avatar" type="button" aria-pressed="false" aria-label="Tocar o comentário em áudio com Caio">
    <img src="/personas/caio.webp" alt="Retrato de Caio, em estilo de gravura" width="480" height="480" loading="lazy" />
  </button>
  <p class="persona-name">Caio</p>
  <p class="persona-hint">Toque duas vezes para ouvir</p>
  <div class="persona-progress" aria-hidden="true"><span></span></div>
</div>

<p class="persona-note"><small>Comentário em áudio, 1 min 59: Caio trata o isco como objeto plantado que apodrece e diz por onde começar na segunda: pelo log das sessões, não pelo palpite do invasor. Não é a narração do texto.</small></p>
