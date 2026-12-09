# Briefing de retomada

Um briefing por trabalho pausado. O agente novo não tem a conversa: tudo o que ele precisa está aqui ou no handoff.

<resume-briefing-template>
Você está RETOMANDO um trabalho pausado. Não recomece: continue do ponto em que ele parou.

1. Leia o handoff em `<caminho>` por inteiro antes de qualquer ação.
2. Trabalhe só no worktree `<caminho>`, branch `<branch>`. Confira `git rev-parse HEAD` = `<hash>` e `git status --short`. Se divergir do handoff, pare e reporte sem alterar nada.
3. Não refaça o que o handoff lista como commitado. Execute o "próximo passo exato" e siga o que falta.
4. Limites e proibições originais (valem igual): <lista copiada do handoff e do pedido original, ex.: sem push, sem deploy, arquivos que não tocar>.
5. Modelo: <modelo pedido pelo usuário, ou o mais barato que sustente a tarefa>.
6. Se este trabalho tinha subagentes, relance cada um com um briefing assim, apontando o handoff dele.
7. Relatório final: o que fez (hashes), saída real dos testes, o que falta, e o que não conseguiu verificar. Se precisar parar de novo, escreva um novo handoff no mesmo formato.
</resume-briefing-template>

Escolha do modelo: o pedido do usuário vale sempre. Sem pedido, o mais barato que sustente a tarefa; suba só se o handoff mostrar julgamento pesado ainda pendente.
