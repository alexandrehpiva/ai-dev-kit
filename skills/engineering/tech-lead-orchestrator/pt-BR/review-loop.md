# review-loop — Acompanhar e revisar o trabalho dos subagentes o tempo todo

## Diagnóstico do modo de falha

- **Carteiro.** O Tech Lead lê "pronto, testes passando" no relatório e integra. O subagente subestimou um defeito, tocou fora do escopo ou fez o atalho que o briefing proibia, e ninguém abriu o diff.
- **Auto-aprovação.** Quem implementou também revisa e testa: o erro de leitura do requisito atravessa todas as etapas sem ninguém para contestá-lo.
- **Disparar e abandonar.** Os agentes rodam horas sem acompanhamento; ao reaparecer, o trabalho derivou ou parou.
- **Aceitar por cansaço ou descartar por impaciência.** A primeira entrega é aprovada com ressalva vaga, ou jogada fora sem pedir ajuste.

## Regra central

**Nada que um subagente diz vira fato antes de você conferir contra a fonte (o diff, a saída real, o requisito). Delegar o trabalho não delega a responsabilidade pelo resultado.**

## Acompanhar

- Acompanhe cada fatia até o estado final (pronta, bloqueada, devolvida); pergunte, retome ou relance, não espere o relatório só no fim. A conversa com o dono continua livre enquanto isso: levante pendências e responda dúvidas (`owner-questions.md`).
- Mantenha o ledger: estado, último hash, achados abertos, rodada de revisão.
- Cheque cedo: um primeiro commit ou plano da fatia, revisado em poucos minutos, evita descobrir o desvio no relatório final. Para fatia de risco, peça o plano antes do código.
- Subagente bloqueado devolve a pergunta; você responde pela spec, pela ADR ou pelo requisito, ou leva ao dono se só ele resolve.

## Revisar cada entrega (ordem fixa)

1. **Abra o artefato, não o resumo.** `git -C <worktree> log --stat <integração>..HEAD` e o diff completo, no worktree do subagente.
2. **Escopo.** Só arquivos da fatia? Algum arquivo compartilhado ou contrato mexido sem pedir? Reprove.
3. **Requisito.** Para cada critério de aceite da fatia: onde está o código e qual teste o prova. Critério sem teste, ou teste que não verifica o comportamento, não conta.
4. **Atalhos.** Procure o que o briefing proíbe: mock ou valor fixo no lugar do comportamento, teste relaxado, desligado ou removido, `skip`/`only`, silenciador de lint ou de tipo, TODO, tratamento de erro engolido, dependência nova sem motivo, segredo, código morto, cópia de exemplo do briefing.
5. **Qualidade.** Aplique a régua: `code-review` ao diff (corretude, reuso, simplicidade); `service-code-review` (dimensões do `CHECKLIST.md` e guias de `stacks/` da stack) para arquitetura, camadas, dados, segurança e testes; `code-naming-conventions` para nomes e língua. Confira regra de dependência e lint de fronteira.
6. **Execute você mesmo:** lint, typecheck e testes no worktree dele (`cd <worktree> && <comandos>`), e os testes-chave dos critérios. A saída do relatório dele é alegação até você ver a sua.
7. **Commits.** Conventional Commits, um assunto por commit, corpo com o porquê, sem segredo, sem arquivo gerado ou lixo, histórico que dá para reverter por unidade. **Crítico:** nenhuma mensagem com assinatura de ferramenta (`Generated with [Claude Code]...` ou variante) nem trailer `Co-Authored-By`; busque com `git log --format=%B <integração>..HEAD`. Achou: devolva e exija reescrita do commit local.
8. **Documentação.** README, `CLAUDE.md`, spec e ADR refletem o que a fatia mudou. **Crítico:** os textos da fatia passam pelo portão de `text-integrity.md` (Unicode invisível, clichês em cluster, formatação decorativa).
9. **Reclassifique a severidade** pela ótica de quem usa o resultado: o que o agente chamou de "detalhe" mas o usuário final percebe sobe de gravidade.
10. **Decida:** aprovar, aprovar com ajuste pequeno que você mesmo faz, ou devolver com achados.

## Revisor independente

Para fatia de risco (segurança, autenticação, dinheiro, dados de terceiros, migração, concorrência, contrato público) ou quando o Tech Lead é parte interessada, lance um **revisor** separado do implementador, com briefing próprio: o diff, os critérios, a régua (`service-code-review`/`code-review`) e a instrução de **não corrigir**, só apontar com `arquivo:linha`, severidade e evidência. Modelo igual ou mais forte que o do implementador. Você ainda confere por amostragem os achados do revisor e o que ele não viu.

**Verificação final independente** (Fase 6): outro agente executa os critérios de aceite contra o conjunto integrado, com a spec e sem o histórico do implementador, e devolve por critério passou, falhou ou bloqueado, com evidência. Para interface, use `qa-e2e-testing` se instalada.

## Pedir ajuste

- Cite o defeito **com evidência** (arquivo:linha, saída do teste) e o critério que falta; não escreva "melhore".
- **Mesmo agente**, por mensagem de continuação, quando o erro é pontual e o contexto dele está enxuto.
- **Agente novo** com briefing corrigido quando o contexto está inchado, o erro se repetiu ou nasceu do briefing. Diga no novo briefing a causa adotada e o que o anterior errou.
- Depois do ajuste, **revise de novo do passo 1**: aceitar a correção sem reabrir o diff repete o erro do carteiro.
- Duas rodadas sem melhora no mesmo ponto: suba o modelo, refine o briefing ou pegue você a parte; se for decisão do dono, leve a ele.

## Quando o subagente também orquestra (recursividade)

Um subagente que lança agentes aplica **todas** estas regras aos seus e responde pelo que entregam: briefing autocontido, o briefing comum repassado como arquivo, posse de arquivos e limites herdados (cinco agentes com quatro filhos são vinte consumidores do mesmo recurso), conferência antes de reportar. O relatório dele separa "conferi nos filhos" de "o filho diz". Você amostra o nível de baixo: abra ao menos um item entregue por um filho. Se o ambiente não deixa subagente lançar subagente, o trabalho sobe a você.

## O que registrar

No ledger, por entrega: rodada de revisão, achados (severidade, arquivo:linha, destino), o que você conferiu e o que aceitou por confiança (e por quê). O relatório final separa "conferi" de "o agente diz".

## Checklist por entrega

- [ ] Diff completo lido; escopo respeitado
- [ ] Cada critério da fatia → código → teste, com teste rodado por mim
- [ ] Atalhos proibidos procurados e ausentes
- [ ] Lint, typecheck e testes rodados por mim, com saída
- [ ] Commits, documentação e nomes conferidos
- [ ] Commits e PR sem assinatura de ferramenta (`git log --format=%B <base>..HEAD`) e textos da fatia sem marca de IA, varridos conforme `text-integrity.md`
- [ ] Revisor independente acionado quando o portão de risco se aplica
- [ ] Decisão registrada (aprovada / ajuste / devolvida) e severidade reclassificada
