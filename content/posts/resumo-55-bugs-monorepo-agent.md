---
title: "Resumo: Como consertei 55 bugs numa semana tornando meu monorepo mais amigável para agents (Takuya Matsuyama / craftzdog)"
date: 2026-12-19
description: "Resumo do vlog de Takuya Matsuyama (craftzdog): como reestruturar o monorepo do Inkdrop para que agents de IA copiem bons padrões em vez de ruins — e como regras de lint rigorosas viraram uma máquina de encontrar bugs."
tags: ["engenharia", "ia", "agentes", "arquitetura"]
---

> *Resumo do vlog de Takuya Matsuyama, conhecido como craftzdog — desenvolvedor solo do Inkdrop, editor de notas em Markdown para Electron e React Native. No vídeo, ele conta como reestruturou seu monorepo para que seus agents de IA copiem bons padrões em vez de ruins, e como regras de lint rigorosas viraram uma máquina de encontrar bugs — 55 deles, todos escritos por ele à mão. O vídeo foi publicado em 14 de dezembro de 2026.*

---

No vídeo anterior, Takuya migrou 39 repositórios para um monorepo para impulsionar seu agentic coding. Funcionou tão bem que ele resolveu ir além: reestruturar todo o monorepo para que seus agents de IA **copiem bons padrões em vez de ruins**. Ao longo desse processo, 55 bugs surgiram e foram corrigidos — todos escritos por ele à mão.

## O problema: agents que repetem os mesmos erros

Depois da migração para o monorepo, Takuya percebeu que revisar o código gerado por IA estava consumindo muito tempo. Seus agents cometiam sempre os mesmos deslizes:

- Inseriam comentários justificando suas mudanças, que eram chatos e inúteis
- Faziam patches no arquivo errado só para atingir o objetivo
- Escolhiam soluções de mínimo local em vez de pensar na estrutura completa do projeto

Ele tentou escrever mais regras para os agents, mas não resolveu. Foi então que assistiu à palestra de Lauren Tan (poteto), *"All Code Is Slop (Except Mine)"* — a mesma palestra que [já resumi aqui no blog](/posts/resumo-confiar-agents-ia-codigo-lauren-tan/).

## A inspiração: sua codebase é a memória do agent

O ponto central de Lauren: **a codebase é um dos maiores inputs para agents**. Funciona como a memória deles. Se a codebase tem maus padrões, o próximo agent vai replicá-los — porque parecem o padrão estabelecido. O código chega tão rápido hoje que cresce como algo orgânico. Ela chama isso de *organic architecture*.

A recomendação prática: sempre que você corrigir um agent, transforme a correção em um **check determinístico** — uma regra de lint — em vez de adicionar mais uma linha no seu AGENTS.md.

> "If the codebase has bad pattern, the next agent will replicate it. Because it looks like the established pattern."

Takuya também conseguiu o Claude Ultra grátis por seis meses através do programa *Claude for Open Source* da Anthropic, graças à sua atividade em código aberto. Isso permitiu usar o Claude Sonnet sem se preocupar com o limite de tokens — o momento perfeito para colocar os princípios de Lauren em prática.

## Restruturando diretórios: estrutura como contexto

A estrutura de diretórios é uma forma de contexto. Takuya lê o nome de um diretório como o escopo ou papel do código dentro dele — e agents fazem o mesmo. O princípio de Lauren é **agrupar código por funcionalidades e camadas**, não por tipos genéricos como `utils` e `modules`.

Takuya corrigiu duas coisas principais:

### 1. Fronteiras de importação

O main process e o renderer não podem mais importar um ao outro. Isso é proibido e o lint reporta se acontecer. Cada canal de IPC (*internal process call*) agora é tipado contra um contrato compartilhado. E apenas o main process escreve o arquivo de configuração.

### 2. Layout do app desktop

| Antes | Depois |
|---|---|
| Agrupado por tipo (components, hooks, actions separados) | Agrupado por feature |
| Imports espalhados | Import só via `index.ts` |
| Fronteiras implícitas | Fronteiras explícitas e enforced |

Cada pasta de feature contém seus próprios components, hooks, actions, reducers, command handlers e testes. O resto do app importa tudo apenas através do `index.ts` da feature. Ele aplicou o mesmo padrão no app mobile e no web editor — os três apps compartilham uma única estrutura.

Durante a reestruturação, encontrou muitos imports ilegais que cruzavam as fronteiras. Era o mau padrão que ele mesmo tinha criado.

## A reflexão: eu fazia o mesmo que meus agents

Enquanto reestruturava, Takuya percebeu algo desconfortável: **ele tinha trabalhado exatamente como seus agents**.

Quando começou o Inkdrop, fez um fork do editor Atom — um projeto open source já maduro. Era sua primeira vez com Electron e ele não conhecia os padrões, então seguiu cegamente a estrutura de diretórios e os padrões de código do Atom, assumindo que eram as melhores práticas.

Funcionou por um tempo. Mas à medida que o app cresceu, os padrões deixaram de fazer sentido. Um diretório acabou com centenas de arquivos flat, muitos com o sufixo `-utils`, escondendo o escopo e o papel do código — para ele e para os agents.

> "I did with Atom's code exactly what my agents do with mine. I followed whatever pattern was already there without asking whether it still fit."

Essa constatação mudou sua forma de ver o problema. Os agents não estão sendo preguiçosos — estão fazendo exatamente o que todo desenvolvedor faz quando herda uma codebase: seguem o padrão existente.

## Lint rigoroso como guardrail e bug finder

Takuya adotou a config `@nkzw/oxlint-config`, de Christoph Nakazawa — criador do Jest, Yarn, React Native e Metro, hoje na VoidZero. É uma config *anti-slop*: regras estritas para que agents não cometam erros bobos, com atenção à performance.

A adoção não foi trivial. No início, reportou **11.589 findings em 2.422 arquivos**. Mas já se pagou:

- `rules-of-hooks` sozinha encontrou **18 bugs reais** — hooks chamados após um early return ou dentro de um loop
- Refatorar lógica de negócio com agents para satisfazer as novas regras exigiu revisitar o design e o fluxo atual

A regra `react-hooks/exhaustive-deps` foi especialmente produtiva. Ela exige que toda dependência de `useEffect` seja listada — adicionar uma muda quando o effect roda. Antes de cada fix, seus agents escreviam **component tests contra o código antigo**. Nenhum desses projetos tinha testes de componente antes.

### 55 bugs — todos meus

Esses testes encontraram muito mais bugs que a regra em si. **55 bugs corrigidos até agora**, cada um com um teste que falhou primeiro. Exemplo concreto: a search bar do editor se inscrevia em cada execução do effect e nunca desinscrevia — um único "find next" pulava vários matches. Um erro básico.

> "These bugs were all written by me by hand. Yeah, I'm not perfect."

Ele espera encontrar mais bugs antes de terminar — 13 bugs no mobile já estão pinados por testes, aguardando correção.

## Por que testes viraram economicamente viáveis

Takuya não escrevia unit tests exceto para partes críticas (data store e autenticação). Como dev solo, era economicamente impossível. Mas agora os agents escrevem código numa velocidade absurda — quase como gerenciar um time numa empresa da era pré-IA.

> "This scale can't be managed without thorough unit tests for every module, including the UI components."

A equação mudou: o custo de escrever testes deixou de ser o gargalo porque os agents os escrevem. O custo de *não* ter testes aumentou porque a velocidade de geração de código tornou regressões muito mais prováveis.

## O que não foi liso

Nem tudo funcionou sem atrito:

- **Fixers automáticos nem sempre são seguros** — às vezes aplicam correções que quebram outras coisas
- **Mass moves conflitam com branches abertas** — reorganizar diretórios com PRs em andamento gera conflitos
- **Require cycles no mobile** — dependências circulares que só aparecem após a reestruturação
- **Verificação atrasa em relação ao código** — os testes e checks não acompanham a velocidade de geração

Lauren Tan disse em outra palestra: *"It's not really a secret. It's a lot of hard work."* Takuya confirma — não houve atalho.

## A mudança na tarefa de engenharia

Para Takuya, a tarefa de engenharia mudou de natureza:

> "From improving code by hand to building high trust with agents through tools and design."

Não se trata mais de melhorar o código manualmente, mas de **construir confiança com agents através de ferramentas e design**. A nova estrutura e as fronteiras tornaram a codebase algo que ele tem prazer em deixar um agent copiar. As regras de lint rigorosas viraram um bug finder — porque forçaram testes em código que nunca os teve.

Como próximo passo, ele quer adicionar mais *runtime verification*. E fecha com um conselho direto:

> "If your agents keep making the same mistakes, I hope this helps you look at your codebase first."

---

*Fonte: [How I fixed 55 bugs in a week by making my monorepo more agent friendly](https://www.youtube.com/watch?v=32bQj6giCIg) — Takuya Matsuyama (craftzdog), publicado em 14 de dezembro de 2026. Texto complementar no [blog devas.life](https://www.devas.life/how-i-fixed-55-bugs-agent-friendly-monorepo/).*
