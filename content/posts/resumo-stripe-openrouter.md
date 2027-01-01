---
title: "Resumo: Por que a Stripe pagou US$ 7 bilhões por um roteador de IA (MIT Technology Review)"
date: 2026-12-30
description: "Resumo do artigo de Diego Barreto no MIT Technology Review: a aquisição da OpenRouter pela Stripe mostra que escolher qual modelo de IA executa cada tarefa deixou de ser assunto de engenharia e virou estratégia de CFO."
tags: ["ia", "negócios", "infraestrutura", "gestão"]
images: ["/images/resumo-stripe-openrouter.jpeg"]
---

> *Resumo do artigo de Diego Barreto, publicado no MIT Technology Review Brasil em 29 de dezembro de 2026. O texto analisa por que a Stripe pagou mais de US$ 7 bilhões pela OpenRouter, uma startup que não treina modelos nem vende assistentes — apenas roteia pedidos entre mais de 400 modelos de 80 provedores, escolhendo a melhor combinação de preço, velocidade e qualidade para cada requisição.*

![Roteamento de modelos de IA — a aquisição da OpenRouter pela Stripe](/images/resumo-stripe-openrouter.jpeg "Roteador de IA: cabos de fibra óptica representando diferentes modelos convergindo para uma rota ótima")

---

A Stripe, empresa americana que processa os pagamentos online de milhões de negócios, cresceu decidindo por qual caminho o dinheiro deve passar a cada compra. Em agosto, apostou no mesmo raciocínio para investir em inteligência artificial. Fechou a maior aquisição de sua história e pagou, segundo a Bloomberg, mais de US$ 7 bilhões pela OpenRouter, uma startup que não treina modelos de IA nem vende assistentes virtuais. O negócio dela é distribuir os pedidos das empresas entre mais de 400 modelos de mais de 80 provedores, escolhendo, para cada pedido, a melhor combinação de preço, velocidade e qualidade. Em maio, a OpenRouter valia US$ 1,3 bilhão. Três meses depois, passou a valer mais de cinco vezes esse valor.

John Collison, cofundador da Stripe, [explicou a compra numa frase publicada no X](https://x.com/collision/status/2090130783495504235): "À medida que a inteligência artificial vira uma fatia grande do orçamento das empresas, alocar bem esse orçamento fica cada vez mais importante." Quando uma empresa de pagamentos desembolsa esse valor para comprar um roteador de modelos, o sinal é claro. Escolher qual IA faz cada trabalho passou a ser um tema de gestão.

## A triagem da IA

Um roteador de modelos é uma camada de software entre as aplicações da empresa e os provedores de IA. Cada pedido passa por ele, que decide qual modelo vai atendê-lo. Pedidos simples vão para modelos menores e mais baratos, muitas vezes de código aberto. Os mais difíceis seguem para os modelos mais avançados e mais caros. Além de economizar, o roteador põe ordem na casa. O gasto, que sem ele chega consolidado no fim do mês, passa a aparecer por time, por agente e por tarefa. Cada área ganha um teto de gastos com os modelos premium.

Pesquisas acadêmicas e dados de mercado mostram que o roteamento reduz o custo entre 35% e 98%, com perda pequena ou nula de qualidade.

Fontes do gráfico: [FrugalGPT](https://arxiv.org/abs/2305.05176) (Chen, Zaharia e Zou, Stanford, 2023), [RouteLLM](https://lmsys.org/blog/2024-07-01-routellm/) (LMSYS e UC Berkeley, 2024, com cortes de 35% no GSM8K a 85% no MT-Bench) e [HPCwire](https://hpcwire.com/aiwire/2026/08/19/the-enterprise-ai-cost-reckoning-why-falling-per-token-prices-arent-saving-you) (agosto de 2026).

Os estudos medem o teto em ambientes controlados. Nas empresas, a economia fica abaixo desse teto e, mesmo assim, continua expressiva. O Gartner vai além. [Em julho de 2026, a consultoria afirmou](https://www.gartner.com/en/documents/8099697) que, para gerir os custos e a confiabilidade, o roteamento se tornou mais importante que a escolha do modelo de base. Seu guia de mercado sobre gateways de IA, de outubro de 2025, já projetava que, até 2028, 70% dos times que constroem aplicações com vários modelos usariam essa camada. Em 2025, eram 25%.

O roteamento também já funciona em escala no Brasil. Como CEO do iFood, o autor conhece o caso por dentro. Na Zoop, empresa de infraestrutura, o Toqan Router processa mais de 10 trilhões de tokens por mês e reduziu em mais de 90% o custo de uso da IA.

## Por que a conta não fecha

O token é a menor unidade de texto que um modelo lê ou escreve, e é por ele que os provedores cobram. O custo de cada token despenca. Para um mesmo nível de qualidade, o preço cai a cerca de um décimo do valor do ano anterior, segundo a Andreessen Horowitz, uma das mais influentes firmas de capital de risco do mundo. Em novembro de 2021, o GPT-3 custava US$ 60 por milhão de tokens. Três anos depois, um modelo de desempenho equivalente saía por US$ 0,06, um milésimo do valor inicial. Ainda assim, a conta das empresas só sobe. [Dados da Ramp](https://ramp.com/leading-indicators/the-tokenmaxxing-comedown-companies-grapple-with-the-ai-fomo-premium), fintech norte-americana de cartões corporativos, mostram que o gasto médio mensal das empresas com tokens cresceu 13 vezes entre janeiro de 2025 e janeiro de 2026. [Em uma pesquisa da Cloudera](https://www.cloudera.com/campaign/the-state-of-enterprise-ai-2026-the-new-rules-of-scale.html) com 1.500 líderes de TI, 89% disseram ter limitado ou redesenhado os usos da IA neste ano por causa desse custo.

Três forças explicam o descompasso:

1. **Agentes** — Enquanto um chatbot responde a uma pergunta com uma chamada ao modelo, um agente pode precisar de dezenas para planejar, consultar sistemas, conferir o próprio trabalho e tentar de novo.
2. **Modelos de raciocínio** — Eles geram milhares de tokens de "pensamento" antes de responder. O usuário não vê esses tokens, mas a empresa paga por eles.
3. **Falta de regras** — Quando ninguém define a regra, todo pedido acaba no modelo mais caro, que pode custar, por token, centenas de vezes mais que outro modelo do mesmo provedor.

As duas primeiras forças são o preço do progresso. A terceira é desperdício, e é ela que o roteador elimina.

## O que pode dar errado

Sim, rotear tem riscos, e quem os ignora pode apenas trocar um problema por outro:

- **Erro de escolha** — um pedido difícil enviado ao modelo barato volta com uma resposta ruim.
- **Tempo de resposta** — a camada extra acrescenta milissegundos a cada chamada, o que pesa em aplicações que funcionam em tempo real.
- **Manutenção** — modelos novos chegam todo mês, as regras de roteamento envelhecem rápido e precisam de alguém responsável por mantê-las em dia.
- **Ponto único de falha** — ao concentrar todo o tráfego, o roteador vira um ponto único de falha e de controle, o que pede redundância.

Nenhum desses riscos invalida o roteamento, mas todos exigem que ele seja tratado como um produto interno, com um responsável, metas claras e revisões periódicas.

## Por onde começar

O caminho vale tanto para uma empresa de 500 pessoas quanto para uma de 50 mil:

1. **Tratar adoção e governança como uma coisa só** — quem lança um programa de IA sem regras de roteamento verá o custo subir no mesmo ritmo do uso. As regras precisam existir desde o primeiro dia.
2. **Fazer o modelo seguir a tarefa, e não o contrário** — vale listar as tarefas mais frequentes, definir para cada uma o modelo mais barato que entrega a qualidade exigida e revisar essa lista a cada trimestre. A maioria dos pedidos é repetitiva e simples, e é justamente aí que o custo se concentra.
3. **Dosar o uso dos modelos premium** — proibi-los trava a inovação, e liberá-los sem limite estoura o orçamento. Um orçamento por time resolve os dois problemas.
4. **Centralizar o acesso** — todo o uso deve passar por uma só porta de entrada. Centralizar dá à empresa visibilidade sobre os custos, poder de negociação com os provedores e controle sobre os dados sensíveis.

## Troque a régua

O custo de cada tarefa que a IA executa é a métrica que importa. Uma empresa que gasta mais e realiza dez vezes mais trabalho está indo bem. Outra que gasta menos porque freou a adoção está ficando para trás. A pergunta deixa de ser "Quanto gastamos com IA este mês?" e passa a ser "Quanto custa cada tarefa resolvida?". A partir dessa resposta, é possível ir além e perguntar "Dá para chegar ao mesmo resultado com um modelo mais barato?".

A Stripe não pagou mais de US$ 7 bilhões por uma ferramenta de corte de custos. Pagou por uma resposta automática a essas perguntas, pedido a pedido. A conta de IA vai crescer em toda empresa que levar a tecnologia a sério. A diferença estará entre quem decide onde gastar e quem descobre a conta no fim do mês.

---

*Artigo original de Diego Barreto, publicado no [MIT Technology Review Brasil](https://mittechreview.com.br/por-que-stripe-pagou-7-bilhoes-por-roteador-de-ia/) em 29 de dezembro de 2026.*
