---
title: "Summary: Why Stripe paid US$7 billion for an AI router (MIT Technology Review)"
date: 2026-12-30
description: "Summary of Diego Barreto's article in MIT Technology Review: Stripe's acquisition of OpenRouter shows that choosing which AI model runs each task has shifted from an engineering concern to a CFO strategy."
tags: ["ai", "business", "infrastructure", "management"]
images: ["/images/resumo-stripe-openrouter.jpeg"]
---

> *Summary of Diego Barreto's article, published in MIT Technology Review Brasil on December 29, 2026. The piece analyzes why Stripe paid over US$7 billion for OpenRouter, a startup that doesn't train models or sell assistants — it routes requests across more than 400 models from 80 providers, choosing the best combination of price, speed, and quality for each request.*

![AI model routing — Stripe's acquisition of OpenRouter](/images/resumo-stripe-openrouter.jpeg "AI router: fiber-optic cables representing different models converging into an optimal route")

---

Stripe, the American company that processes online payments for millions of businesses, grew by deciding which path money should take with each purchase. In August, it applied the same reasoning to invest in artificial intelligence. It closed the largest acquisition in its history and paid, according to Bloomberg, more than US$7 billion for OpenRouter, a startup that doesn't train AI models or sell virtual assistants. Its business is distributing companies' requests across more than 400 models from more than 80 providers, choosing the best combination of price, speed, and quality for each request. In May, OpenRouter was valued at US$1.3 billion. Three months later, it was worth more than five times that.

John Collison, co-founder of Stripe, [explained the purchase in a post on X](https://x.com/collision/status/2090130783495504235): "As AI becomes a large share of enterprise budgets, allocating that budget well becomes increasingly important." When a payments company spends that amount to buy a model router, the signal is clear. Choosing which AI does each job has become a management topic.

## The AI triage

A model router is a software layer between a company's applications and its AI providers. Each request passes through it, and it decides which model will handle it. Simple requests go to smaller, cheaper models, often open-source. The harder ones go to the most advanced and expensive models. Beyond saving money, the router brings order to the house. Spending, which without it arrives consolidated at the end of the month, starts to show up by team, by agent, and by task. Each area gets a ceiling on premium model spending.

Academic research and market data show that routing reduces cost by 35% to 98%, with little to no quality loss.

Chart sources: [FrugalGPT](https://arxiv.org/abs/2305.05176) (Chen, Zaharia, and Zou, Stanford, 2023), [RouteLLM](https://lmsys.org/blog/2024-07-01-routellm/) (LMSYS and UC Berkeley, 2024, with cuts from 35% on GSM8K to 85% on MT-Bench), and [HPCwire](https://hpcwire.com/aiwire/2026/08/19/the-enterprise-ai-cost-reckoning-why-falling-per-token-prices-arent-saving-you) (August 2026).

The studies measure the ceiling in controlled environments. In companies, savings fall below that ceiling and remain significant regardless. Gartner goes further. [In July 2026, the consultancy stated](https://www.gartner.com/en/documents/8099697) that, to manage costs and reliability, routing has become more important than the choice of base model. Its market guide on AI gateways, from October 2025, already projected that by 2028, 70% of teams building multi-model applications would use this layer. In 2025, it was 25%.

Routing is also already working at scale in Brazil. As CEO of iFood, the author knows the case from the inside. At Zoop, an infrastructure company, the Toqan Router processes more than 10 trillion tokens per month and reduced AI usage costs by more than 90%.

## Why the bill doesn't add up

A token is the smallest unit of text a model reads or writes, and it's how providers charge. The cost per token is plummeting. For the same quality level, the price drops to about a tenth of the previous year's value, according to Andreessen Horowitz, one of the world's most influential venture capital firms. In November 2021, GPT-3 cost US$60 per million tokens. Three years later, a model of equivalent performance cost US$0.06 — a thousandth of the original price. Yet companies' bills only go up. [Data from Ramp](https://ramp.com/leading-indicators/the-tokenmaxxing-comedown-companies-grapple-with-the-ai-fomo-premium), a North American corporate card fintech, shows that average monthly enterprise spending on tokens grew 13x between January 2025 and January 2026. [In a Cloudera survey](https://www.cloudera.com/campaign/the-state-of-enterprise-ai-2026-the-new-rules-of-scale.html) of 1,500 IT leaders, 89% said they had limited or redesigned their AI use cases this year because of this cost.

Three forces explain the mismatch:

1. **Agents** — While a chatbot answers a question with a single model call, an agent might need dozens to plan, query systems, check its own work, and retry.
2. **Reasoning models** — They generate thousands of "thinking" tokens before answering. The user doesn't see these tokens, but the company pays for them.
3. **No rules** — When no one sets a rule, every request ends up at the most expensive model, which can cost hundreds of times more per token than another model from the same provider.

The first two forces are the price of progress. The third is waste, and it's what the router eliminates.

## What can go wrong

Yes, routing has risks, and ignoring them can just swap one problem for another:

- **Choice errors** — a hard request sent to a cheap model comes back with a bad answer.
- **Latency** — the extra layer adds milliseconds to each call, which matters in real-time applications.
- **Maintenance** — new models arrive every month, routing rules age quickly, and someone needs to keep them current.
- **Single point of failure** — by concentrating all traffic, the router becomes a single point of failure and control, requiring redundancy.

None of these risks invalidates routing, but all of them demand it be treated as an internal product, with an owner, clear goals, and periodic reviews.

## Where to start

The path works for a 500-person company as well as a 50,000-person one:

1. **Treat adoption and governance as one** — whoever launches an AI program without routing rules will see costs rise at the same rate as usage. Rules need to exist from day one.
2. **Make the model follow the task, not the other way around** — list the most frequent tasks, define for each one the cheapest model that delivers the required quality, and review this list every quarter. Most requests are repetitive and simple, and that's exactly where cost concentrates.
3. **Dose premium model usage** — banning them stifles innovation, and unlimited access blows the budget. A per-team budget solves both problems.
4. **Centralize access** — all usage should go through a single entry point. Centralizing gives the company visibility into costs, negotiating power with providers, and control over sensitive data.

## Change the yardstick

The cost of each task AI performs is the metric that matters. A company that spends more and gets ten times more work done is doing well. One that spends less because it slowed adoption is falling behind. The question shifts from "How much did we spend on AI this month?" to "How much does each solved task cost?" From that answer, you can go further and ask, "Can we get the same result with a cheaper model?"

Stripe didn't pay more than US$7 billion for a cost-cutting tool. It paid for an automatic answer to these questions, request by request. The AI bill will grow in every company that takes the technology seriously. The difference will be between those who decide where to spend and those who discover the bill at the end of the month.

---

*Original article by Diego Barreto, published in [MIT Technology Review Brasil](https://mittechreview.com.br/por-que-stripe-pagou-7-bilhoes-por-roteador-de-ia/) on December 29, 2026.*
