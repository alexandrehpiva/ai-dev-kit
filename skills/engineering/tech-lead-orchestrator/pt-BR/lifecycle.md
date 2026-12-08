# lifecycle — As fases da entrega, com checklists

## Diagnóstico do modo de falha

Sem fases, o agente começa a codar na primeira leitura do pedido e só descobre o que faltava na integração; sem checklist por fase, "acho que terminei" substitui a verificação. Numa sessão longa a compactação apaga o ponto em que ele estava. As fases dão um lugar para retomar e um critério para sair de cada uma.

## Estado da orquestração (leia antes da Fase 0)

Mantenha, **fora** do repositório (pasta temporária da sessão ou pasta combinada com o dono), dois arquivos:

- **Briefing comum:** pedido literal do dono entre aspas, diretivas permanentes, comandos do projeto, proibições, mapa de posse de arquivos, canal de origem. É o que todo subagente lê primeiro (mecânica em `subagent-orchestration`, `common-briefing.md`, se instalada; o modelo está em `SUBAGENT-BRIEFING.md`).
- **Ledger:** uma linha por fatia (dono, modelo, worktree, branch, estado, último hash, revisão). Reescreva-o a cada mudança; é ele que você relê após compactação ou limite de uso (`context-compaction`, `session-limit-guard`, se instaladas).

O que é do produto (spec, ADR, README) vai **dentro** do repositório; o que é da orquestração não polui o histórico.

## Fase 0 — Ativar

1. Aplique o portão de acionamento do `SKILL.md` e decida a escala (leve ou completa).
2. Confira o que o ambiente oferece: ferramenta de subagente? escolha de modelo por subagente? subagente pode lançar subagente? `git` com suporte a `worktree`? Rode `git --version` e `git worktree list` no repositório-alvo. O que faltar muda o plano (`failure-escapes.md`).
3. Identifique o **canal de origem** do pedido (chat da sessão, mensageria, ticket). Dúvidas voltam por ele (`owner-questions.md`).
4. Defina o papel: você é o Tech Lead. Se o ambiente permitir e a tarefa for grande, pode lançar um Tech Lead como subagente que orquestra os demais; nesse caso aplique a recursividade de `review-loop.md` e lembre que as perguntas ao dono sobem por você.

- [ ] Escala decidida; ferramentas conferidas; canal de origem anotado; arquivos de estado criados

## Fase 1 — Receber e refinar como PO

Leia [`refinement.md`](refinement.md). Saída: pedido literal registrado, contexto lido, critérios de aceite em Given-When-Then, fora de escopo, suposições, perguntas bloqueantes (se houver) e a **spec** da feature.

- [ ] Pedido literal no briefing comum
- [ ] Critérios de aceite verificáveis, numerados, aprovados por você contra o pedido
- [ ] Perguntas respondidas pela fonte; só as bloqueantes vão ao dono

## Fase 2 — Decidir a arquitetura

Leia [`architecture-decision.md`](architecture-decision.md). Saída: stack, padrão de camadas, estrutura de pastas e contratos entre fatias, com ADR para o que é difícil de reverter.

- [ ] Opções comparadas e escolha justificada; ADR gravada quando couber
- [ ] Repositório existente: padrões dele lidos e respeitados

## Fase 3 — Base serial

Leia [`repo-quality-standard.md`](repo-quality-standard.md) (e [`REPO-CLAUDE-MD.md`](REPO-CLAUDE-MD.md) para escrever o `CLAUDE.md`). Faça (você ou um subagente, mas **em série e antes do paralelo**): estrutura de pastas, ferramentas de qualidade, hooks, documentação mínima, contratos e primeiro commit verde. Em repositório existente, esta fase é a auditoria do que a feature precisa, sem reformar o que não é dela.

- [ ] Lint, formatter, typecheck e testes rodam limpos num clone novo
- [ ] Hooks instalados e verificados (um commit de teste com mensagem inválida é recusado)
- [ ] Spec, ADR e README no lugar; base commitada na branch de integração

## Fase 4 — Planejar e lançar

Leia [`model-and-parallelism.md`](model-and-parallelism.md), [`worktrees-and-merge.md`](worktrees-and-merge.md) e [`SUBAGENT-BRIEFING.md`](SUBAGENT-BRIEFING.md). Parta o trabalho em fatias verticais, desenhe o grafo de dependência, atribua dono de arquivos, escolha o modelo, crie um worktree por subagente e lance em paralelo o que for independente.

- [ ] Cada fatia: critérios de aceite que ela cobre, arquivos que possui, modelo, worktree, briefing autocontido
- [ ] Nenhum arquivo com dois donos; arquivos compartilhados nomeados e reservados a você
- [ ] Ledger preenchido

## Fase 5 — Acompanhar e revisar

Leia [`review-loop.md`](review-loop.md). Enquanto os subagentes trabalham, a conversa com o dono continua livre: levante pendências, responda perguntas. Cada entrega passa por revisão (diff, testes, critério) antes de ser integrada; reprove, peça ajuste e reabra a revisão.

- [ ] Toda entrega revisada por mim e, em fatia de risco, por revisor independente
- [ ] Achados registrados no ledger com severidade e destino

## Fase 6 — Integrar e verificar

Merge orquestrado na ordem do grafo (`worktrees-and-merge.md`); a cada merge rode lint, typecheck e testes na base de integração. Ao final, um **verificador independente** executa os critérios de aceite contra o conjunto integrado, e você roda a régua de `service-code-review` (ao menos checklist núcleo e guias da stack) ou `code-review` sobre o diff total.

- [ ] Suíte completa verde na base integrada, com o comando e a saída
- [ ] Cada critério de aceite: passou, falhou ou ficou bloqueado, com evidência
- [ ] Achados Críticos e Altos tratados; adiar só com decisão do dono

## Fase 7 — Entregar

Monte o relatório de [`FINAL-REPORT.md`](FINAL-REPORT.md). Remova worktrees e branches já integradas. Leve as pendências ao dono no formato de `ask-with-context`. `push`, PR e deploy só se o dono pediu (`open-pr` ajuda na descrição).

- [ ] Relatório com evidência e "não verificado" explícito
- [ ] `git worktree list` sem sobras; `git status` limpo na base
- [ ] Nada de segredo ou dado pessoal no repositório (varredura feita)
