# refinement — Refinar como PO antes de qualquer código

## Diagnóstico do modo de falha

O agente trata o pedido como especificação completa. Ele é um desejo: faltam usuário, situação, regra de borda, o que NÃO fazer e como saber que ficou pronto. Sem critério de aceite escrito, cada subagente implementa a sua leitura e a integração revela que são três produtos. O oposto também falha: perguntar tudo ao dono antes de olhar o código, a documentação e o histórico, que já respondiam metade.

## Papéis

Você acumula dois chapéus, e deve dizer qual está usando:

- **PO proxy:** esclarece o *quê* e o *para quê*, escreve critérios de aceite. Decide sozinho o que o pedido e o contexto já determinam; o que é regra de negócio, prioridade ou escopo sem fonte vai ao dono.
- **Tech Lead:** decide o *como*.

Quando o pedido vem de um tracker, use `task-context` (visão da feature e irmãs) e `technical-refinement`/`task-writing` (formato de história), se instaladas, em vez de reinventar o formato.

## Procedimento

1. **Registre o pedido literal**, sem paráfrase, entre aspas, com data e canal. Em mensagem longa ou de áudio transcrito, ignore o ruído (digressão, correção, trecho solto) mas preserve cada exigência; liste as exigências numeradas ao lado da citação.
2. **Leia o contexto antes de perguntar:** `README`, instruções de agente (`CLAUDE.md`, `AGENTS.md`), specs e ADR existentes, manifestos, CI, estrutura de pastas e `git log` recente do repositório-alvo; tracker, se houver. Anote o que leu e o que encontrou (fato) separado do que supôs (inferência).
3. **Reescreva o pedido como objetivo**: quem usa, em que situação, o que consegue fazer ao final, por que isso importa. Uma frase.
4. **Escreva os critérios de aceite** em Given-When-Then, numerados (`AC-1`, `AC-2`…): caminho feliz, bordas, erros, permissões, e requisitos não funcionais que o pedido implica (desempenho, segurança, acessibilidade) quando verificáveis. Cada critério é observável por teste ou por inspeção direta; "funciona bem" não é critério.
5. **Escreva o fora de escopo** e as **suposições** (cada uma marcada como suposição, com o que muda se for falsa).
6. **Cada exigência do pedido literal cai em pelo menos um critério**, e cada critério aponta a uma exigência. Se sobrar exigência sem critério ou critério sem exigência, ajuste.
7. **Separe as perguntas** (portão abaixo) e leve só as bloqueantes ao dono; as demais viram suposição registrada, com a sua recomendação, que o dono pode reverter depois.
8. **Grave a spec** na pasta de specs do repositório (`docs/specs/<slug>.md` ou a convenção que ele já usa): objetivo, exigências, critérios, fora de escopo, suposições, perguntas respondidas, status. A spec descreve comportamento, não implementação.

<spec-exemplo>

```markdown
# Spec: <nome da feature>
Status: aprovada | em refino | implementada
Pedido original: "<citação literal>"

## Objetivo
<quem> consegue <o quê> <em que situação>, para <por quê>.

## Critérios de aceite
- AC-1 (exigência 1): Dado <contexto>, quando <ação>, então <resultado observável>.
- AC-2 (exigência 1): Dado <borda>, quando <ação>, então <resultado>.

## Fora de escopo
- <item>

## Suposições (reversíveis)
- S-1: <suposição>. Se falsa: <o que muda>.

## Decisões do dono
- <data>: "<citação>" → <efeito>
```

</spec-exemplo>

## Portão — a pergunta deve ir ao dono

Leve ao dono apenas se **todas** forem verdadeiras:

1. O código, a documentação, o tracker e o histórico não respondem.
2. Uma suposição errada custa retrabalho relevante ou produz comportamento de negócio errado (não é detalhe de implementação).
3. Não há padrão sensato de mercado que você possa adotar e registrar como suposição reversível.

Faltando uma, decida, registre e siga. Perguntas bloqueantes saem juntas, na mesma mensagem (até 3), antes de lançar a fase 4; as não bloqueantes não seguram o trabalho. Como perguntar: `owner-questions.md`.

## Checklist de saída

- [ ] Pedido literal e lista numerada de exigências
- [ ] Critérios de aceite verificáveis, cobrindo todas as exigências, sem critério órfão
- [ ] Fora de escopo e suposições escritos
- [ ] Spec gravada no repositório
- [ ] Perguntas bloqueantes enviadas (ou "nenhuma", com o motivo)
