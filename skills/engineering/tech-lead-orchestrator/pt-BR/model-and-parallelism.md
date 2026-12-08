# model-and-parallelism — Partir o trabalho, escolher o modelo, decidir o que corre em paralelo

## Diagnóstico do modo de falha

- **Tudo em série.** Um agente faz uma feature inteira devagar, e o ganho de paralelizar se perde.
- **Paralelo sem fronteira.** Vários agentes na mesma pasta, ou fatias que dependem uma da outra lançadas juntas: retrabalho e conflito no merge.
- **Modelo por hábito.** O mais forte para renomear arquivo (caro) ou o mais barato para decidir arquitetura (erra e ninguém percebe).
- **Paralelismo como atalho.** Dividir para terminar rápido e aceitar o que vier. Aqui o paralelo existe para **manter** a qualidade em prazo curto: cada fatia pequena, com dono, critério e revisão.

## Como partir o trabalho

1. **Fatias verticais** (uma capacidade que o usuário percebe, atravessando as camadas) em vez de fatias horizontais ("todos os modelos", "todos os controllers"), que só ficam úteis juntas e geram o maior conflito.
2. **Grafo de dependência.** Para cada fatia: o que ela precisa que exista antes (contratos, base, outra fatia). Fatias sem dependência entre si correm juntas; as demais esperam a dependência ser **integrada** (não apenas "pronta no worktree").
3. **Tamanho certo.** Uma fatia cabe no contexto de um subagente com folga e tem critérios de aceite próprios. Grande demais: parta. Pequena a ponto de o briefing custar mais que o código: agrupe ou faça você.
4. **Posse de arquivos.** Cada arquivo tem um dono (uma fatia) ou é **compartilhado e reservado ao Tech Lead**: lockfile, manifesto de dependências, registro de rotas ou módulos, configuração central, migrações numeradas, índice de documentação, `CHANGELOG`. O mapa de posse vai no briefing comum. O dono de uma fatia pede ao Tech Lead a mudança num arquivo compartilhado, ou usa um ponto de extensão previsto (um arquivo de registro por fatia, em vez de uma lista central).
5. **Contratos primeiro.** Interfaces, tipos, schema de API e de evento entre fatias são escritos e congelados na base serial; as fatias os implementam ou consomem, sem mudá-los.

## O que vai em paralelo e o que não vai

| Em paralelo | Em série |
|---|---|
| Fatias verticais independentes (cada uma no seu worktree) | Base: estrutura, ferramentas de qualidade, hooks, contratos, primeiro commit |
| Leitura e diagnóstico (investigar duas partes do código) | Decisão de arquitetura e mudança de contrato |
| Testes de fatias distintas, com recursos isolados | Mudança em arquivo compartilhado (você) |
| Revisão independente de uma entrega enquanto outra é implementada | Migração de banco e operação global (reconstruir ambiente, reiniciar serviço) |
| Documentação de uma fatia pronta | Merge na base de integração |

**Recurso compartilhado com limite** (porta, banco local, conta de teste, cota de API, ambiente): cada agente usa o seu (porta e banco por worktree) ou você serializa o que conflita. Quando o subagente puder lançar os seus (ver `review-loop.md`), os limites somam entre níveis.

**Quantos ao mesmo tempo.** Comece pelo número de fatias independentes, limitado pelo que o ambiente aguenta (CPU, memória, cota de uso, limite de taxa). Em dúvida, menos agentes com fatias melhores. Observe o limite de uso do harness e pare de lançar quando ele apertar (`failure-escapes.md`).

## Escolha do modelo

O critério é a **natureza do trabalho e o custo do erro**, não preferência. Se o dono ou o projeto definiu o modelo, vale a escolha dele. Quando a ferramenta de subagente permite escolher o modelo, escolha por fatia; quando não permite, registre no ledger que todos rodam no modelo da sessão e compense com briefing e revisão mais fortes.

| Modelo | Use para | Sinal de que é o certo | Sinal de que errou |
|---|---|---|---|
| **Haiku** | Trabalho **mecânico totalmente especificado**: criar arquivos com conteúdo dado, aplicar um diff decidido, renomear, regenerar arquivos derivados, rodar comandos e reportar | Você consegue escrever o conteúdo exato ou os comandos exatos; o resultado é conferível por diff ou saída (`delegate-to-cheaper-agents`) | Ele pede decisão, inventa detalhe ou "melhora" o que não devia |
| **Sonnet** (padrão) | Implementar uma fatia com julgamento delimitado: código e testes dentro de contrato e regras dadas, correção de bug com causa adotada, documentação, revisão de diff com checklist, configuração de ferramentas | Há critérios de aceite, contratos e exemplos no briefing | Trava em decisão de desenho que o briefing não fechou; devolva a decisão a você |
| **Opus** | O que o Sonnet não sustenta com segurança: **decisão de arquitetura** cara de reverter, modelagem de dados, desenho de segurança e autenticação, diagnóstico de causa difícil, revisão independente de fatia de risco, análise de trade-off com muitas variáveis | O erro custa caro e é difícil de notar depois; a tarefa pede ponderar alternativas | Ele está sendo usado para mecânica (desperdício): troque |

Regras:

- **Briefing primeiro, modelo depois.** Se o resultado veio fraco, melhore o briefing antes de subir o modelo; muita vez a causa é contexto faltando.
- **Quem implementa não revisa.** Revisor independente é outro agente, com contexto próprio; em fatia de risco, de modelo igual ou mais forte que o do implementador.
- **O Tech Lead decide pela tarefa, não pelo nome do cargo:** você pode usar um subagente Opus como segunda opinião numa decisão sua, mas a decisão e a responsabilidade continuam suas.
- **Agente novo com briefing bom** custa menos e erra menos que reaproveitar um com contexto inchado.
- **Registre no ledger** o modelo de cada fatia e, se mudou, por quê.

## Checklist da partição

- [ ] Fatias verticais, cada uma com critérios de aceite, dono de arquivos, contratos que usa e modelo
- [ ] Grafo de dependência; o que corre junto está marcado
- [ ] Arquivos compartilhados listados e reservados
- [ ] Recursos compartilhados isolados por agente ou serializados
- [ ] Modelo justificado por fatia
