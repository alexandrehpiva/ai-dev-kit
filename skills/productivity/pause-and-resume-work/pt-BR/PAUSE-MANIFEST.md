# Manifesto de pausa

Um arquivo por pausa (por exemplo `pause-manifest-<data-hora>.md`), na pasta combinada dos handoffs, fora de qualquer worktree de trabalho. Uma linha por agente, incluindo subagentes (coluna "pai").

<pause-manifest-template>
# Manifesto de pausa — <data e hora>

Motivo: <texto curto> · Pedido por: dono · Modelo-alvo na retomada: <indicado ou "mais barato que sustente">

| Agente | Pai | Papel | Modelo | Worktree | Branch | Último hash | Handoff | Estado |
|---|---|---|---|---|---|---|---|---|
| <nome> | <nome ou raiz> | <ex.: implementação do módulo X> | <modelo> | <caminho> | <branch> | <hash> | <caminho> | salvo / parado à força / sem resposta |

Estados após a retomada: retomado, concluído, bloqueado.

## Riscos
- <agente>: <o que pode estar perdido ou incerto>
</pause-manifest-template>

Regras: o hash vem de `git -C <worktree> rev-parse HEAD` rodado por você, não do que o agente disse; "parado à força" e "sem resposta" ficam em "Riscos" com o `git status --short` do worktree.
