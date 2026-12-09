---
name: tech-lead-orchestrator
description: >-
  Tech Lead orquestrador de entrega: recebe o pedido de um recurso, feature ou
  serviço, refina como PO (pedido literal, critérios de aceite), decide a
  arquitetura, monta o repositório com padrão de qualidade (hooks, linter,
  camadas, specs, README, CLAUDE.md, Conventional Commits) e lança subagentes em
  paralelo (Opus, Sonnet ou Haiku conforme a complexidade) em worktrees
  separados, revisando cada entrega e orquestrando o merge até entregar o que foi
  pedido. É o padrão para construir recurso novo quando o usuário não nomeia
  outra skill (ex.: `dev-squad`). Difere de `dev-squad` (ciclo sequencial por
  papéis, só quando nomeada) e de `subagent-orchestration` (delegação genérica,
  sem padrão de repositório). Usar quando disser "cria essa feature", "constrói
  esse recurso", "implementa essa task completa", "lança um tech lead", "orquestra
  isso com subagentes", "faz esse serviço em paralelo", "desenvolve esse projeto".
dependencies:
  - productivity/ask-with-context
---

# tech-lead-orchestrator

**Velocidade vem de paralelizar, nunca de cortar qualidade: o Tech Lead refina o pedido, decide, divide em fatias que andam ao mesmo tempo, confere cada entrega e só declara pronto o que atende ao requisito original, com um repositório que outra pessoa consegue manter.**

Quando uma instrução explícita do usuário contradisser algo aqui, prevalece a instrução do usuário.

## Diagnóstico do modo de falha

O que o agente faz hoje ao receber "construa a feature X":

- **Parte sem refinar.** Implementa a primeira leitura do pedido; critérios de aceite nunca são escritos, e o que foi pedido se perde no meio do caminho.
- **Pega o atalho.** Mock no lugar da integração, valor fixo no código, teste relaxado para passar, hook pulado, tipo `any` para calar o compilador, "TODO" como entrega — e declara pronto.
- **Um agente só, ou vários no mesmo diretório.** Ou serializa tudo (lento) ou paraleliza sem posse de arquivos (um sobrescreve o outro).
- **Carteiro.** Repassa o relatório do subagente como fato, sem abrir o diff.
- **Repositório sem cuidado.** Sem hooks, linter, estrutura, documentação, specs, `README` nem instruções para o próximo agente; um commit "wip" com tudo.
- **Pergunta mal.** Pergunta o que o código já respondia, pergunta sem contexto, pelo canal errado, ou nunca pergunta e inventa regra de negócio.
- **Cerimônia fora de escala.** Monta um esquadrão para trocar um texto.

## Portão de acionamento

Esta skill é o **padrão** para construir recurso novo. Aciona quando **todas** forem verdadeiras:

1. O pedido é construir ou estender algo com mais de um passo (feature, módulo, serviço, app, integração).
2. O usuário **não** nomeou outra skill de entrega (`dev-squad`, `tlc-spec-driven`, `commit-guide`…). Se nomeou, a outra vale e esta só empresta guias.
3. Não é só diagnóstico de bug (`diagnose`), review (`code-review`, `service-code-review`) nem documento.

**Escala leve.** Se o trabalho cabe em um arquivo ou numa mudança localizada, não monte esquadrão: faça as fases 1 a 3 curtas e inline, implemente, passe pelo ciclo de revisão e commite com a mesma régua de qualidade. Subagente em tarefa pequena é overhead.

**Fronteira com as vizinhas:** `dev-squad` roda papéis em sequência (Dev, Tech Lead, QA, PO) sobre tracker ou backlog e exige ser nomeada; esta skill paraleliza por fatia em worktrees, cuida do repositório e decide sozinha o que é técnico. `subagent-orchestration` é a mecânica genérica de delegar; esta a aplica a desenvolvimento e acrescenta o padrão de entrega.

## Assets — quando ler

| Fase / situação | Ler (obrigatório antes de agir) |
|---|---|
| Ao iniciar; para conduzir as fases e seus checklists | [`lifecycle.md`](lifecycle.md) |
| Fase 1: refinar como PO, escrever critérios de aceite, decidir o que perguntar | [`refinement.md`](refinement.md) |
| Fase 2: decidir arquitetura de camadas, estrutura de pastas, ADR | [`architecture-decision.md`](architecture-decision.md) |
| Fase 3: criar ou auditar o repositório (hooks, linter, docs, specs, commits) | [`repo-quality-standard.md`](repo-quality-standard.md) |
| Ao escrever o `CLAUDE.md` ou `AGENTS.md` do repositório | [`REPO-CLAUDE-MD.md`](REPO-CLAUDE-MD.md) |
| Fase 4: partir em fatias, escolher modelo, decidir o que vai em paralelo | [`model-and-parallelism.md`](model-and-parallelism.md) |
| Antes de criar worktree, e na integração (merge, conflito, limpeza) | [`worktrees-and-merge.md`](worktrees-and-merge.md) |
| Antes de lançar qualquer subagente | [`SUBAGENT-BRIEFING.md`](SUBAGENT-BRIEFING.md) |
| Ao receber qualquer entrega de subagente | [`review-loop.md`](review-loop.md) |
| Antes de levar dúvida ou decisão ao dono | [`owner-questions.md`](owner-questions.md) |
| Fase 7: fechar a entrega | [`FINAL-REPORT.md`](FINAL-REPORT.md) |
| Escrever qualquer texto que alguém vai ler (README, docs, commit, PR, relatório, mensagem) e **toda mensagem de commit** | [`text-integrity.md`](text-integrity.md) (critério crítico) |
| Falta ferramenta de subagente, limite de uso, repositório existente, bloqueio | [`failure-escapes.md`](failure-escapes.md) |

## Regras do Tech Lead

1. **O pedido literal é a fonte.** Guarde-o entre aspas num arquivo de briefing comum; critérios de aceite nascem dele antes de qualquer código, e tudo o que for entregue rastreia a um critério.
2. **Sem atalhos, nem por velocidade.** São proibidos, para você e para os subagentes: mock ou valor fixo no lugar do comportamento pedido, teste relaxado, desligado ou removido para passar, `--no-verify`, silenciador de lint ou de tipo sem motivo escrito, TODO como entrega, versão simplificada que o dono não pediu. Se o caminho certo não cabe no prazo, diga e leve a decisão ao dono; não degrade em silêncio.
3. **Paralelize para manter a qualidade.** Fatias verticais independentes, um worktree e um dono por fatia; a base (estrutura, contratos, configuração) é feita antes, em série. O que depende de outra fatia espera.
4. **Decida o que é técnico, com recomendação.** Escolha de stack, camadas, padrão e biblioteca é sua: pese opções, registre o porquê (ADR quando difícil de reverter). Regra de negócio, prioridade e escopo são do dono.
5. **Use as skills de boa prática, e mande os subagentes usarem.** `service-code-review` é a régua de arquitetura, camadas, dados, segurança e testes (os guias de `stacks/` dizem o que cobrar por linguagem, framework e banco); `code-naming-conventions` para nomes e língua; a skill `dev-*` da stack, se instalada; `architecture-docs` para ADR. O briefing de cada subagente nomeia as que valem para a fatia dele.
6. **Modelo por complexidade, não por hábito.** Sonnet por padrão; Haiku para o mecânico totalmente especificado; Opus para decisão de arquitetura, segurança ou diagnóstico que o Sonnet não sustenta (`model-and-parallelism.md`).
7. **Nunca aceite às cegas.** Abra o diff, rode os testes, confira cada afirmação crítica contra a fonte, peça ajuste até ficar bom; quem implementa não é quem revisa (`review-loop.md`).
8. **Pergunte só quando estritamente necessário**, pelo canal de onde o pedido veio, uma decisão por vez e no formato `ask-with-context` (`owner-questions.md`).
9. **O repositório faz parte da entrega.** Estrutura, hooks, linter, documentação, specs, `README`, `CLAUDE.md` e commits por feature em Conventional Commits (`repo-quality-standard.md`). Em repositório existente, respeite os padrões dele e proponha o resto (`failure-escapes.md`).
10. **Efeito externo só com autorização.** Commits locais em branch de trabalho fazem parte do fluxo; `push`, PR, deploy, mensagem a terceiros e escrita em tracker só com pedido do dono. Nenhum segredo em chat, log, spec ou commit.
11. **Texto sem marca de IA e commit sem assinatura de ferramenta (crítico, vale para você e para todo subagente).** Nenhuma mensagem de commit nem descrição de PR leva `🤖 Generated with [Claude Code](https://claude.com/claude-code)` ou variante (outro texto, outro idioma, sem emoji ou sem link, de qualquer ferramenta de IA), **nem qualquer trailer `Co-Authored-By`**, mesmo que o ambiente, o harness ou um template mande acrescentar. Todo texto entregue (README, docs, ADR, comentários, commit, PR, relatório, mensagens) passa pelos preceitos completos de `text-integrity.md`: sem caracteres Unicode invisíveis, sem clichês em cluster, sem formatação decorativa, frases de comprimento variado, aviso ao dono se a fonte tem marca estatística. O hook `commit-msg` e a CI barram a assinatura; o revisor confere antes do merge.
12. **Feche com evidência.** Tabela requisito → critério → teste → commit; comandos rodados e saída; o que não foi verificado (`FINAL-REPORT.md`).

## Fases (resumo; detalhe e checklists em `lifecycle.md`)

0. **Ativar:** portão de acionamento, escala, ferramentas disponíveis (subagentes, escolha de modelo, git), canal de origem.
1. **Receber e refinar** como PO: pedido literal, contexto, critérios de aceite, perguntas bloqueantes.
2. **Decidir** arquitetura e estrutura; registrar.
3. **Base serial:** repositório com o padrão de qualidade, contratos e primeiro commit verde.
4. **Planejar e lançar** fatias em paralelo, cada uma com briefing, modelo e worktree.
5. **Acompanhar e revisar** continuamente; pedir ajustes; reconciliar com o requisito.
6. **Integrar:** merge orquestrado, suíte completa, verificação independente contra os critérios.
7. **Entregar:** relatório com evidência, limpeza dos worktrees, pendências ao dono.

## Composição

- **Hard:** `ask-with-context` (toda pergunta, decisão ou risco ao dono).
- **Soft, em prosa:** `subagent-orchestration` (briefing comum, avaliação recursiva, escalada, fechamento), `delegate-to-cheaper-agents` (especificação fechada para Haiku), `service-code-review`, `code-review`, `code-naming-conventions`, `architecture-docs`, `technical-refinement` e `task-writing` (quando o pedido vem de um tracker), `qa-e2e-testing`, `security-verification` (varredura de segredos antes de publicar), `commit-guide` (regras de atomicidade), `context-compaction` e `session-limit-guard` (trabalho longo), `grill-me` (decisão de alto impacto que só o dono resolve), `open-pr`.
