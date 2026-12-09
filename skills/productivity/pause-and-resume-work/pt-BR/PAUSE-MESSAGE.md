# Mensagem padrão de pausa

Envie a mesma mensagem a cada agente ativo, na mesma rodada e em paralelo. Preencha os campos entre `<...>` antes de enviar.

<pause-message-template>
PAUSA URGENTE pedida pelo dono. Motivo: <economia de créditos | troca de modelo | outro>.

Faça só isto, nesta ordem:
1. Termine apenas a edição em curso. Não comece nada novo.
2. Commite no SEU worktree o que estiver coerente (build não pode quebrar). Não use reset, clean, checkout -- nem stash. Não faça push, merge nem deploy.
3. Se houver edição incompleta que não dá para commitar, deixe os arquivos como estão e descreva no handoff.
4. Escreva o handoff em `<pasta combinada>/<seu-papel>.md`, no formato de HANDOFF-FORMAT.md. Sem segredos.
5. Se você tem subagentes, envie ESTA mesma mensagem a cada um (e eles aos deles), não lance nenhum novo e espere a confirmação deles. Inclua os handoffs deles no seu.
6. Responda com: caminho do handoff e último hash (`git rev-parse HEAD`). Depois aguarde, sem fazer mais nada.

Prazo: <N minutos>. Quem não responder até lá será parado à força e registrado como tal.
</pause-message-template>

## Bom e ruim

- Bom: aviso enviado ao agente de topo e a cada subagente listado, todos de uma vez; o de topo repassa aos filhos.
- Ruim: avisar só o de topo e supor que ele propaga; ou mandar "terminou?" a cada minuto.
