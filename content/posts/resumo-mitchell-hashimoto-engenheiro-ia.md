---
title: "Resumo: Como ser um bom engenheiro na era da IA (Ryan Peterman, com Mitchell Hashimoto)"
date: 2026-12-16
description: "Resumo detalhado da conversa de Mitchell Hashimoto (cofundador da HashiCorp, criador do Ghostty e Rex) com Ryan Peterman sobre escrever software na era da IA — quando ler código, quando delegar, e por que julgamento humano ainda importa."
tags:
  - engenharia
  - IA
  - carreira
---

> **Resumo do vídeo** ["How To Be A Great Engineer In The AI Era | Mitchell Hashimoto"](https://youtu.be/qHrXR1KYVjg), publicado por Ryan Peterman em 14/12/2026. A conversa tem 1h13min e cobre desde a rotina de code review de Hashimoto até os bastidores técnicos do Rex, seu novo terminal.

---

Mitchell Hashimoto — cofundador da HashiCorp que deixou o cargo de liderança para voltar a ser engenheiro individual e agora constrói o Rex, um terminal de próxima geração — sentou com Ryan Peterman para conversar sobre como ser um bom engenheiro na era da IA. O resultado é uma discussão cheia de nuances sobre delegação, julgamento humano, e por que "espectro" é a palavra-chave para entender o papel da IA no desenvolvimento de software.

## Ainda escrevo e leio código? Sim, mas muito menos

A primeira pergunta de Ryan vai direto ao ponto: amigos na Anthropic que não escrevem código há meio ano, pessoas no extremo oposto preocupadas com regressões introduzidas por IA — onde Hashimoto se coloca nesse espectro?

> "Yes and yes, but dramatically less than I did before."

Hashimoto ficou conhecido por um tweet viral: "I read the code, that's it." Ele esclarece que nunca quis dizer que lê **todo** código o tempo todo, mas que existe um espectro. Para ele, a divisão se faz com duas perguntas:

1. **A especificação é clara e bem definida?** Se sim, o modelo provavelmente vai acertar sozinho.
2. **Existe uma boa suíte de verificação?** Testes, fuzzing, verificação formal — algo que confirme que o código faz o que deveria.

### O exemplo das bindings Swift do Rex

O produto que Hashimoto está construindo (Rex) tem bindings em Swift para a biblioteca Libghosty, o emulador de terminal por baixo dos panos. Isso é muito código Swift gerado por IA que ele quase não lê — e por um motivo concreto: o Libghosty é de altíssima qualidade, muito bem revisado, e o que está sendo feito já foi feito dezenas de vezes. O modelo consegue verificar seu trabalho contra o próprio Ghostty e outros terminais de referência. Com 100 mil usuários em beta, a taxa de bugs é baixíssima.

Já o código do próprio Libghosty — o bloco construtivo de baixo nível — ele **revisa tudo**. E quando revisa, encontra problema em quase 100% das vezes. Não é detalhe estilístico: é problema lógico. Trabalho duplicado que não precisava existir, testes que esqueceram do Windows, bugs resolvidos com _special casing_ em vez de resolver o problema geral. São os mesmos erros que um humano cometeria em code review pré-IA.

> "It's never perfect the first time. There's always something that needs to be cleaned up."

### "Verified garbage" — criptografia gerada por IA e formalmente verificada

Hashimoto menciona um projeto que saíra um dia antes da gravação: **Formally Verified Garbage**, uma biblioteca de criptografia inteiramente escrita por LLMs em assembly por arquitetura. A ideia: como cada arquitetura de CPU é bem especificada (ciclos, timings), é mais fácil verificar formalmente instruções de máquina do que código de alto nível. A matriz de "toda arquitetura × todo algoritmo de criptografia" é inviável para humanos, mas perfeita para LLMs. A tese é que criptografia é tão bem especificada e testada que, combinada com arquiteturas bem especificadas, pode produzir saídas argumentavelmente perfeitas — e mais seguras.

## "Slop" não lido pode ser bom

Ryan menciona um tweet de Hashimoto sobre como IA "slop" (código de baixa qualidade) pode ser bom. Hashimoto explica: depende do contexto. O exemplo mais óbvio é **código de prova de conceito**. Antes, um engenheiro sênior podia dizer "acho que essa ideia é boa, mas levará três semanas para provar com uma demo". Hoje isso não deveria existir mais:

> "You should have already slopped it up — show me a demo this afternoon."

Mas quando se trata de código em produção, com usuários reais, a balança muda. Hashimoto faz uma comparação com a engenharia de software tradicional: sempre existiu a troca entre velocidade de prova de conceito e qualidade de implementação. A diferença agora é que a opção de **não olhar o código** entrou no leque de escolhas.

Otimizou-se também o tempo de trabalho: onde antes havia três semanas de POC seguidas de seis meses de implementação, agora há um dia de POC seguido de talvez um mês de implementação — e isso já é no lado lento.

## IA força todo mundo a virar gestor

Para Hashimoto, a fricção que as pessoas sentem com IA é a mesma fricção de se tornar gestor pela primeira vez. É um processo aprendido, não inato:

> "I've always viewed AI as like it's forcing everyone to become a manager."

Um bom gestor sabe priorizar o que precisa da sua atenção — é uma característica positiva. Um mau gestor microgerencia tudo, não deixa a equipe crescer e trabalha menos por estar ocupado demais olhando cada detalhe. A IA coloca engenheiros exatamente nessa posição: delegar para um modelo é delegar para alguém que precisa de orientação, e saber **quando** revisar é a habilidade central.

## Que nível de engenheiro são os modelos de hoje?

Ryan pergunta onde os modelos estariam numa escala de engenheiro humano. Hashimoto é enfático:

> "They're very senior. I would say they're very senior."

Mas com uma ressalva crucial: os erros que cometem **não são técnicos**. São erros de empatia — a mesma empatia que faz alguém ser um bom engenheiro em vez de apenas um engenheiro competente.

O modelo resolve o problema. Resolve bem. Mas perde de vista o que **parece bom para o usuário**: uma solução que introduz mais um passo no onboarding, que é difícil de configurar. Hashimoto compara com um traço clássico de engenheiros recém-saídos de universidades de ponta: capacidade técnica excelente, mas entendimento "infantil" de cliente e pessoas.

> "Academics is very good at — you either have a solution or you don't have a solution. It's black and white. The real world is shades of gray."

## Conselho de carreira: o "nitty gritty" técnico é commodities

Ryan levanta a pergunta que muita gente está fazendo: se a capacidade técnica está sendo commoditizada, o valor está nessa "área cinzenta" de julgamento e trade-offs?

Hashimoto concorda — e diz que **sempre foi assim**. Os detalhes técnicos, você supera rapidamente na carreira. Por volta dos 30, já está delegando e perdendo o contato com os detalhes exatos. A diferença é que agora essa compressão acontece no início da carreira, não no meio.

## O Rex e os bastidores técnicos

A segunda metade da conversa mergulha no Rex e no Ghostty. Alguns destaques:

### PTY: por que ainda importa

Hashimoto explica por que um terminal precisa de PTY (_pseudo-terminal_) em vez de um pipe comum. O PTY tem "line disciplines" que modificam bytes — por exemplo, reescreve `\n` para `\r\n` automaticamente. Programas dependem desse comportamento. Sem PTY, a saída de terminal vira uma "escadaria" porque newline só desce o cursor, e é o carriage return que volta ao início da linha. O Ctrl+C também passa pelo PTY: o terminal envia o byte, o kernel intercepta e manda um sinal SIGINT para o programa.

### Reverse proxy automático de localhost

Rex tem uma conexão direta cliente-servidor (não via SSH), o que permite saber se o usuário está falando com a máquina local ou remota. Quando Rex vê uma URL `localhost` vinda de um servidor remoto, abre automaticamente um reverse proxy e o link abre no navegador da máquina cliente. Algo que SSH faz com `-R`, mas manualmente.

### O ganho de 2x em performance

A otimização mais satisfatória de Hashimoto: descobriu que macOS e Linux enviam dados de PTY em chunks de **1024 bytes**, não importa o tamanho do buffer. Cada syscall é cara. Ele tentou multithreading antes e falhou. Depois de meses ajustando o data structure, o busy loop e o message passing certos, conseguiu 100% de fill rate nos buffers e 99,8% de tempo de processamento ocupado. O resultado: **dobrou** a performance de todas as cargas de trabalho do terminal. Depois que o Ghostty fez isso, outros terminais portaram a mesma implementação.

> "I showed up in the maintainer channel like 'I just sped up processing by 100%' — they were like, what?"

## Por que deixar a liderança e voltar a ser IC?

Ryan pergunta sobre a decisão incomum de Hashimoto de sair de um cargo de liderança para voltar a ser contribuidor individual. A resposta é direta:

> "I'm not in it to have the power. I want to have enough power such that the products coming out are good — but that's it."

Ele observa que hoje, com IA, mais pessoas em cargos executivos conseguem fazer trabalho de produto real — ele mesmo tem agentes trabalhando enquanto passa tempo com a família e revisa o código depois.

## Por que pegou capital de risco (VC) pela segunda vez

**VC** é a sigla em inglês para *Venture Capital* — em português, **capital de risco**. São fundos de investimento que aportam dinheiro em empresas jovens com alto potencial de crescimento em troca de uma fatia (equity). O contrato pressupõe que a empresa vai crescer rápido e gerar um retorno financeiro muito acima do investido — o que significa que o VC não é só dinheiro: vem com a expectativa de construir um negócio escalável e lucrativo, não uma empresa pequena e estável.

Hashimoto poderia se autofinanciar. Pegou VC novamente por três razões:

1. **Sinal de intenção** — o fato de aceitar capital de risco comunica que a empresa pretende ter impacto na indústria, não ser apenas um projeto pequeno.
2. **Um bom VC é valioso** — alguém que desafia suas ideias em vez de só concordar, equilibrando seu hiperfoco técnico com a dimensão de negócio. Um bom investidor não é só dinheiro, é também um contraponto honesto.
3. **Oportunidade para a equipe** — uma empresa com capital de risco dá a cofundadores e empregados uma chance de sucesso financeiro que um *lifestyle business* (negócio de estilo de vida, sem ambição de escala) não oferece.

Ele cita o IPO da Anthropic: algo como um em cada três empregados fez 10 milhões de dólares ou mais. Nada mais oferece isso.

## A visão controversa: julgamento humano importa

Quando Ryan pergunta sobre uma visão controversa que ele acha que será provada certa no futuro, Hashimoto ri:

> "The controversial view is that human judgment matters."

Ele usa IA extensivamente — descreve sua "fábrica de software" pessoal com agentes em loop. Mas sustenta que dá para perceber a diferença entre software onde julgamento humano ainda jogou um papel importante e software que saiu de uma fábrica automatizada.

> "I'm hoping we're on our 'drunk with power' phase. We get over it, and we realize: okay, let's actually build stuff that's good again."

## Conselho para quem está começando

Duas coisas, para quem está entrando na indústria:

1. **Entenda primeiros princípios** — como computadores, redes e sistemas operacionais funcionam. Mesmo que você nunca leia o código, esse conhecimento guia decisões de produto. Hashimoto diz que pode olhar para software numa TV e imaginar como funciona por dentro — e isso é valioso mesmo que nunca vá escrever software para TV.

> "I could look at software on my TV and I could imagine like I know how it's working. That's valuable knowledge to have even though I'll never write software for a TV."

2. **Fique muito bom em dirigir IA** — agentes, enxames de agentes, a mecânica completa. Essa será a habilidade diferenciadora da próxima geração.

---

*Resumo do vídeo ["How To Be A Great Engineer In The AI Era | Mitchell Hashimoto"](https://youtu.be/qHrXR1KYVjg) de Ryan Peterman, publicado em 14/12/2026.*