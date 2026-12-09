# FINAL-REPORT — Contrato do relatório de entrega

## Diagnóstico do modo de falha

O relatório diz "feito, testes passando" e o dono não consegue conferir: não há requisito ligado a prova, os comandos não aparecem, o que não foi verificado some, e a diferença entre o que o Tech Lead conferiu e o que o subagente alegou desaparece. Entrega sem evidência é opinião.

## Regras

- **Rastreável ao pedido original.** Cada exigência do pedido literal aparece com seu critério, seu teste e seu commit.
- **Evidência real:** comando executado e saída (resumida, nunca inventada), hash de commit, caminho de arquivo. Contagem sem o comando que a produziu não entra.
- **Franqueza:** FATO separado de INFERÊNCIA; "conferi" separado de "o agente diz"; o que não foi verificado e os desvios do plano, ditos.
- **Sem segredo nem dado pessoal.** Sem caminho de máquina do usuário em artefato que vai para o repositório; no chat, caminhos de trabalho são úteis.
- **Autossuficiente no chat** (`ask-with-context`): o dono lê e decide sem abrir arquivo. Documento longo vai como anexo, com o essencial no corpo.
- **Curto no corpo, completo na evidência.** Primeiro o veredito, depois o detalhe.

## Estrutura

<final-report-template>

```markdown
# Entrega: <nome da feature>

## Veredito
<Entregue | Entregue com pendências | Parcial | Bloqueada>. <Duas frases: o que o usuário consegue fazer agora e o que falta.>

## Onde está
- Repositório: <caminho ou remoto>   Branch de integração: <branch>   Último commit: <hash>
- Worktrees e branches de fatias: <removidos | mantidos: lista e motivo>
- Push/PR/deploy: <não feitos (não pedidos) | feitos a pedido: referência>

## Rastreabilidade
| Exigência do pedido | Critério de aceite | Teste / verificação | Commit(s) | Resultado |
|---|---|---|---|---|
| "<trecho literal>" | AC-1 | <arquivo do teste ou verificação> | <hash> | passou / falhou / bloqueado |

## Verificações rodadas (por mim)
| Comando | Onde | Resultado |
|---|---|---|
| `<lint>` | base integrada | <saída resumida> |
| `<typecheck>` | | |
| `<testes>` | | <n passaram, n falharam> |
| `<build>` | | |
| Varredura de segredos | | <ferramenta e saída> |
| Verificação independente dos critérios | <agente/modelo> | <resumo por critério> |

## Repositório
- Estrutura/arquitetura: <padrão e regra de dependência, ADRs: lista>
- Qualidade: hooks <prova: commit inválido recusado>, linter, formatter, typecheck, CI <sim/não e por quê>
- Documentação: README, CLAUDE.md, specs, ADRs <ok/pendente>
- Histórico: <n> commits por feature em Conventional Commits

## Orquestração
| Fatia | Modelo | Resultado da revisão | Rodadas de ajuste |
|---|---|---|---|
| <fatia> | Sonnet | aprovada | 1 |

## Achados
| Sev. | Onde | Achado | Destino (feito / mantido por decisão de <quem> / aguarda o dono) |
|---|---|---|---|

## Não verificado
- <item e por quê>

## Desvios do plano e suposições adotadas
- <desvio ou suposição, com o efeito se estiver errada>

## Decisões pendentes do dono
<cada uma completa, no formato de ask-with-context>
```

</final-report-template>

## Checklist antes de enviar

- [ ] Histórico sem assinatura de ferramenta e textos entregues sem marca de IA (`text-integrity.md`), com a busca que provou
- [ ] Toda exigência do pedido literal tem linha na rastreabilidade
- [ ] Cada "passou" tem comando e saída que eu vi
- [ ] "Não verificado" e "desvios" preenchidos (ou "nenhum", conferido)
- [ ] Pendências do dono completas, no formato de `ask-with-context`
- [ ] Varredura de segredos feita; nada sensível no texto
- [ ] Veredito coerente com o que a tabela mostra (falha escondida em "passou" é erro)
