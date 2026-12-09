---
name: pause-and-resume-work
description: Pausa com urgência o trabalho de um agente, de uma sessão ou de uma árvore inteira de subagentes sem perder nada (aviso a todos ao mesmo tempo, commit do que estiver coerente, handoff por agente, manifesto de pausa) e depois retoma de onde parou, no modelo que o usuário escolher, sem refazer o que já foi commitado. Usar quando o usuário disser "pausa todos os agentes", "salva o trabalho e para", "pare os subagentes com handoff", "os créditos estão acabando", "para tudo agora", "vou trocar de modelo", "retoma de onde parou", "retome os agentes pausados" ou "continua com um modelo mais barato". Para só recuperar o contexto depois de queda de sessão por limite, usar `session-recovery`; para um handoff de uma sessão só, usar `handoff`.
---

# pause-and-resume-work

**Parar um agente é um evento planejado: cada agente da árvore salva o próprio estado antes de parar, e quem retoma continua do handoff, não do zero.**

## Diagnóstico do modo de falha

Sob urgência (economizar créditos, trocar de modelo, limite chegando) o agente tende a:

- **Matar à força** e perder edição não commitada.
- **Avisar só o agente de cima**: os subagentes dele continuam gastando.
- **Deixar handoff vago** ("estava mexendo no módulo X"): ninguém sabe o próximo passo exato.
- **Retomar do zero**, refazendo trabalho commitado, ou no modelo errado.

## Qual fluxo usar

| Pedido do usuário | Fluxo |
|---|---|
| "pausa tudo", "os créditos estão acabando" | Pausa total (abaixo), todos os agentes |
| "para só o agente do módulo X" | Pausa de um agente: mesmo fluxo, lista com um agente (e os subagentes dele) |
| "retoma tudo", "retoma de onde parou" | Retomada total |
| "retoma só o do módulo X" | Retomada parcial: só as linhas pedidas do manifesto; as demais seguem pausadas |
| "retoma com modelo mais barato/forte" | Retomada com modelo informado em cada briefing (sem pedido, o mais barato que sustente a tarefa) |

## Pausa (suave, urgente, recursiva)

1. **Listar** todos os agentes e subagentes ativos: ferramenta de listar agentes, ledger da orquestração (se existir) e sessões locais que o usuário citou. Se não der para listar, diga isso e peça os nomes.
2. **Avisar todos de uma vez**, em paralelo, com a mensagem de [`PAUSE-MESSAGE.md`](PAUSE-MESSAGE.md) (leia antes de enviar; é obrigatório). Defina antes o caminho comum dos handoffs e o prazo.
3. **Esperar** as notificações de conclusão. Sem polling e sem mensagens de "terminou?".
4. **Prazo estourado:** quem não respondeu no prazo curto declarado já foi avisado; só então pare à força com a ferramenta de parar tarefa e registre "parado à força". Nunca pare à força sem ter tentado o aviso.
5. **Gravar o manifesto** conforme [`PAUSE-MANIFEST.md`](PAUSE-MANIFEST.md): uma linha por agente (papel, modelo, worktree, branch, último hash, caminho do handoff, estado).
6. **Relatar ao usuário**, curto: o que ficou salvo, o que foi parado à força, o que ficou arriscado, onde está o manifesto.

<regras-da-pausa>
- Nunca descartar trabalho não commitado: nada de `reset`, `clean`, `checkout --` nem `stash`.
- Nunca apagar worktree.
- Edição incompleta que não pode ser commitada sem quebrar o build: descreva no handoff (arquivo, o que falta, como terminar), não commite quebrado.
- Pausa não faz `push`, `merge` nem deploy.
- Nenhum agente lança subagente novo depois do aviso.
- Handoff sem segredo (token, senha, chave, cookie).
</regras-da-pausa>

## Retomada (quando o usuário pedir)

1. **Ler** o manifesto e cada handoff apontado.
2. **Conferir** que worktree e hash atual batem com o handoff (`git -C <worktree> rev-parse HEAD` e `git status --short`). Se divergirem, pare e relate ao usuário; não "conserte".
3. **Relançar um agente novo por trabalho pausado**, com briefing autocontido de [`RESUME-BRIEFING.md`](RESUME-BRIEFING.md) (leia antes; obrigatório): aponta handoff, worktree, limites e proibições originais, e o modelo pedido.
4. **Paralelismo:** um por vez se mexem nos mesmos arquivos; em paralelo se os arquivos são disjuntos.
5. **Não repetir** o que já está commitado. Recursivo: o agente relançado relança os subagentes dele pelos handoffs que ele mesmo registrou.
6. **Fechar:** atualizar o manifesto com o estado de cada linha (retomado, concluído, bloqueado).
7. Sessão pausada que pertence a outra pessoa ou a outra máquina: só avise o usuário; não aja nela.

## Formato do handoff

Cada agente escreve o handoff conforme [`HANDOFF-FORMAT.md`](HANDOFF-FORMAT.md) (leia ao pedir ou escrever um handoff; obrigatório). Para uma sessão única e longa sem árvore de agentes, use `handoff`.

## Escapes de falha

- Agente não responde nem aceita parada: registre "sem resposta", anexe o que o `git status` do worktree dele mostra, e diga ao usuário que o estado é incerto.
- Worktree sumiu ou hash não existe mais: pare a retomada daquela linha e relate.
- Handoff ausente de um agente que respondeu "salvo": cobre o handoff uma vez; se não vier, trate como "sem resposta".

## Checklist de fechamento

Pausa (cada item se confirma por saída de comando ou arquivo):

- [ ] Lista de agentes ativos registrada e cada um recebeu o aviso (mensagens enviadas na mesma rodada).
- [ ] Para cada linha "salvo": o arquivo de handoff existe (`ls <caminho>`) e `git -C <worktree> status --short` está vazio ou descrito no handoff.
- [ ] Último hash do manifesto é igual a `git -C <worktree> rev-parse HEAD`.
- [ ] Todo "parado à força" tem registro de que o aviso foi enviado antes.
- [ ] Nenhum `push`, `merge`, `reset`, `clean` ou `stash` aparece no histórico de comandos da pausa; nenhum worktree removido (`git worktree list`).
- [ ] Manifesto gravado e relatório entregue ao usuário.

Retomada:

- [ ] Hash e worktree conferidos com cada handoff antes de relançar (saída dos comandos citada).
- [ ] Cada agente novo recebeu briefing com handoff, worktree, limites, proibições e modelo.
- [ ] Nenhum commit já existente foi refeito (`git log` do worktree só cresce a partir do hash do handoff).
- [ ] Manifesto atualizado com o estado final de cada linha.
- [ ] O que não pôde ser verificado foi dito ao usuário.
