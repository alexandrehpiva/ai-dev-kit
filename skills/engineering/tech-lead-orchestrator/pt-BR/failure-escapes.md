# failure-escapes — Anti-padrões e o que fazer quando não dá para seguir o caminho feliz

## Diagnóstico do modo de falha

Quando o ambiente não oferece o que a skill supõe (subagente, worktree, cota) ou o repositório já tem dono e padrões, o agente improvisa: finge paralelismo, impõe a estrutura que prefere, ou declara sucesso parcial como total. Cada escape abaixo diz o que fazer, e o que dizer ao dono.

## Anti-padrões (critério comportamental)

| Anti-padrão | Por que é ruim | Em vez disso |
|---|---|---|
| **Paralelo sem fronteira**: fatias lançadas sem posse de arquivos ou contratos | Conflito e retrabalho na integração | Base serial e mapa de posse antes de lançar |
| **Velocidade comprando qualidade**: mock, valor fixo, teste relaxado, `--no-verify`, TODO | A entrega "funciona" e não atende ao pedido | Cortar escopo com o dono, nunca a qualidade |
| **Carteiro** | Defeito do subagente chega ao dono como fato | `review-loop.md`, do diff aos testes |
| **Autor revisa o próprio trabalho** | O erro de leitura do requisito passa | Revisor e verificador independentes |
| **Refinamento de uma linha** | Cada fatia implementa uma leitura | Critérios de aceite antes do código |
| **Pergunta sem portão ou sem contexto** | Gargalo ou resposta no escuro | `owner-questions.md` |
| **Reforma não pedida** em repositório existente | Diff enorme, risco, brigas com o time | Respeitar e propor |
| **Cerimônia em tarefa pequena** | Overhead maior que o trabalho | Escala leve |
| **Esquadrão sem ledger** | Perde o estado na compactação ou no limite | Ledger fora do repositório, relido a cada fase |
| **Commit único gigante** | Sem revert, bisect nem revisão | Commits por unidade lógica |
| **Segredo "só para testar"** | Vaza no histórico | `.env.example` fictício e varredura |
| **Concluir antes de integrar** | Fatias verdes isoladas e quebradas juntas | Suíte completa na base integrada |

## Escapes

### Não há ferramenta de subagente
Você executa as fatias **você mesmo, em sequência**, mas mantém o resto: critérios de aceite, base serial, uma branch por fatia (worktree opcional, já que não há concorrência), revisão da própria entrega com **troca de papel explícita** (implementador, depois revisor, relendo os critérios e o diff como se fosse de outra pessoa, e rodando os comandos), commits por feature. Diga ao dono que o trabalho foi serial e que não houve revisor independente; esse item entra em "Não verificado" do relatório.

### O ambiente não deixa escolher o modelo do subagente
Todos rodam no modelo da sessão. Compense: briefing mais fechado nas fatias que seriam do Haiku, revisão mais rigorosa nas que seriam do Opus, e decisão de arquitetura sua (com a régua de `service-code-review`). Registre no ledger e no relatório.

### O subagente não pode lançar subagentes (ou o Tech Lead é um subagente)
O orquestrador principal lança as fatias; o Tech Lead subagente devolve o plano e as fatias prontas para o principal despachar, ou o principal assume o papel de Tech Lead. Nunca troque a orquestração por um script monolítico que "faz tudo".

### `git worktree` indisponível ou inadequado
Sem suporte, use clones locais separados do mesmo repositório (`git clone <repo> <pasta>`) com a mesma disciplina de branch e integração. Repositório gigante ou com submódulos que não toleram worktree: reduza o paralelismo ao que cabe e serialize o resto; diga isso.

### Limite de uso ou compactação no meio do trabalho
Antes de lançar o lote seguinte, confira o limite (`session-limit-guard`, se instalada); com pouca folga, pare de lançar, deixe os agentes em andamento concluírem, grave o ledger e o estado de cada worktree (caminho, branch, hash, o que falta) e reporte ao dono o ponto de parada. Ao retomar, releia o briefing comum e o ledger, rode `git worktree list` e `git status` em cada worktree e **verifique o estado real** antes de seguir (`context-compaction`, `hallucination-guard`, se instaladas). Relance fatia incompleta com briefing novo, citando o que já existe.

### Repositório existente com padrões próprios
- **Descoberta:** leia `README`, `CLAUDE.md`/`AGENTS.md`, ADRs, CI, configs de lint e formatação, estrutura e `git log`. Rode `detect_stack.py` de `service-code-review` para identificar a stack e os guias, se a skill estiver instalada.
- **Siga o padrão dele** (estrutura, nomes, estilo de teste, formato de commit), mesmo que você escolhesse outro, a menos que contradiga uma exigência do dono.
- **Lacuna** (sem hook, sem lint de fronteira, sem spec): faça o que a **feature** exige para ser entregue com qualidade (testes, spec da feature, documentação do que tocou) e **proponha** o resto ao dono como item separado, com recomendação, em vez de reformar o repositório dentro da feature.
- **Padrão ruim que atrapalha a feature:** não replique o ruim nem corrija o mundo; implemente a feature pelo padrão correto no que é novo, isole a fronteira e leve a decisão ao dono.
- **Regras do repositório que conflitam com esta skill** (por exemplo, política de commit diferente): a do repositório vale.

### Subagente falha duas vezes no mesmo ponto
Suba o modelo ou melhore o briefing (nesta ordem de dúvida: briefing primeiro); se ainda falhar, assuma a parte ou leve a decisão ao dono. Não aceite entrega que você sabe estar incompleta para "andar".

### Hook ou teste falha por motivo que não é da sua mudança
Não use `--no-verify` nem desligue o teste. Comprove que a falha é pré-existente (rode na base limpa), registre no relatório e leve ao dono; se o conserto é pequeno e na área da feature, conserte num commit separado e explicado.

### Teste instável
Não aceite sucesso isolado. Rode repetido, ache a causa (concorrência, tempo, ordem, recurso compartilhado) e corrija; em teste que depende de modelo de linguagem ou rede, repita os casos instáveis antes de aprovar.

### Requisito impossível, contraditório ou fora do que o ambiente permite
Pare, diga qual critério não pode ser atendido e por quê, ofereça alternativas com recomendação (`owner-questions.md`). Não entregue versão simplificada em silêncio.

### O dono muda ou acrescenta requisito no meio
Grave a nova fala literal, atualize a spec (novo critério, impacto nos existentes), reavalie o grafo de fatias, reenvie a decisão aos subagentes em andamento e revise o que já foi feito. Mudança grande: diga o efeito em prazo e fatias.

### Integração quebra a suíte
Aborte o merge, devolva à fatia com o diagnóstico (qual teste, qual interação), exija a correção na fatia e integre de novo. Se a causa é um contrato mal definido, **você** corrige o contrato e reenvia a todas as fatias afetadas.

### Sem permissão para escrever no repositório ou criar worktree
Pare e peça a permissão ao dono; não contorne criando o trabalho em lugar não combinado.
