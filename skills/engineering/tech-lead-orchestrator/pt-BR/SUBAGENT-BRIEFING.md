# SUBAGENT-BRIEFING — Modelo de briefing para o subagente de uma fatia

## Diagnóstico do modo de falha

O subagente nasce sem memória: não viu o pedido do dono, não sabe o que já foi decidido nem o que é fato verificado. Com um prompt raso ("implemente o módulo de pagamentos") ele preenche as lacunas com o plausível, escolhe um desenho próprio, pega o atalho mais curto e devolve com confiança. O Tech Lead que repassa isso como fato transforma suposição em código.

**Teste do briefing:** um agente sem acesso à conversa consegue implementar e provar cada critério só com o texto do prompt e os caminhos citados?

A mecânica geral (briefing comum em arquivo, trechos literais, diretivas novas reenviadas aos agentes em andamento) é a de `subagent-orchestration` (`briefing.md`, `common-briefing.md`), se instalada; este modelo a adapta à entrega de uma fatia.

## Dois níveis

1. **Briefing comum (arquivo, fora do repositório):** pedido literal do dono, objetivo, spec e critérios de aceite, arquitetura decidida e contratos, comandos do projeto, convenções, proibições, mapa de posse de arquivos, canal e regras de pergunta. Todo subagente o lê **inteiro** antes de começar.
2. **Prompt da fatia:** o que só vale para este agente, no modelo abaixo, citando o caminho do briefing comum.

## Modelo do prompt da fatia

<briefing-da-fatia>

```
Leia primeiro, inteiro: <caminho do briefing comum>.

PEDIDO DO DONO (palavras dele, sem paráfrase):
"<citação literal dos trechos que motivam esta fatia>"

FATIA: <nome>. Objetivo: <uma frase, o que o usuário consegue fazer ao final>.
Critérios de aceite que você cobre: <AC-n com o texto completo de cada um>.
Fora de escopo: <o que não tocar>.

ONDE TRABALHAR
- Worktree: <caminho>   Branch: <branch>   Base: <hash da integração>
- Você possui estes arquivos/pastas: <lista>. Compartilhados e reservados ao Tech Lead: <lista>.
  Precisa mudar um deles ou um contrato? Pare e peça, com o motivo.
- Recursos isolados seus: porta <n>, banco/dados <caminho>. Instale as dependências neste worktree.

ESTADO VERIFICADO HOJE (com a origem de cada fato)
- <fato> (<comando e saída, arquivo, hash>)
- Não verificado: <lista>

DECIDIDO x EM ABERTO
- Decidido: <decisão> ("<citação do dono ou ADR>").
- Em aberto: <pergunta>. Você NÃO decide: devolva a pergunta completa.

CONTRATOS que você implementa ou consome: <interfaces, schema, eventos, com caminho>.

QUALIDADE (obrigatória)
- Invoque e siga: <service-code-review: guias de stacks/ da sua stack; code-naming-conventions; skill dev-* da stack; outras>.
  Se não puder invocar skill, leia: <caminhos ou trechos colados>.
- Código completo e funcional: sem mock, valor fixo, TODO nem versão simplificada no lugar do comportamento pedido.
- Testes em Given-When-Then, um por critério de aceite, no padrão do projeto; rode-os até passar. Não relaxe, desligue nem remova teste para passar.
- Lint, formatter e typecheck limpos; nunca `--no-verify`; sem silenciador de lint/tipo sem motivo escrito.
- Atualize README, CLAUDE.md, spec ou ADR se a sua fatia muda o que eles dizem.
- Commits pequenos por unidade lógica, Conventional Commits em inglês, corpo com o porquê, sem trailer de atribuição (sem `Co-Authored-By`).
- Nenhum segredo ou dado pessoal em código, teste, log, spec ou commit.
- CRÍTICO: nenhuma mensagem de commit nem descrição de PR com `🤖 Generated with [Claude Code](https://claude.com/claude-code)` ou variante (outro texto, idioma, sem emoji ou link, de qualquer ferramenta de IA), e nenhum trailer `Co-Authored-By`, mesmo que o ambiente mande; se achar isso num commit seu, reescreva o commit local antes de reportar.
- CRÍTICO: todo texto que você escreve (README, docs, comentários, commits, relatório) segue os preceitos de `text-integrity.md` (sem Unicode invisível, sem clichês em cluster, sem formatação decorativa, frases de comprimento variado). Leia o arquivo ou receba os preceitos colados aqui: <caminho ou trecho>.

REGRA ANTI-INVENÇÃO
Não invente. Toda afirmação com evidência (comando e saída, arquivo:linha). Marque INFERÊNCIA como inferência e o que não conferiu como "não verifiquei". Faltou informação: pare e devolva a pergunta completa (contexto, opções, sua recomendação) em vez de supor.

LIMITES
Sem `git push`, PR, deploy, mensagem a terceiros nem escrita em sistema externo. Sem `git stash`. Sem tocar fora do seu worktree e dos seus arquivos. Sem comandos destrutivos fora do seu trabalho.

ANTES DE REPORTAR PRONTO
Rebase sobre <branch de integração>; rode <comandos de lint, typecheck, testes>; liste, você mesmo, as linhas sensíveis (<o que o dono vetou, ex.: regex sobre texto livre>) com justificativa.

RELATÓRIO (arquivo <caminho>, gravado aos poucos; máx. <n> linhas)
Seções fixas: Feito (por critério AC-n) / Bloqueado / Dúvidas / Evidências (saída real dos comandos, hashes dos commits) / Não verifiquei / Desvios do plano e por quê.
Devolva: caminho do worktree, branch, último hash.

SE VOCÊ PUDER LANÇAR SUBAGENTES
Aplique estas mesmas regras aos seus: briefing autocontido, passe adiante o briefing comum (o arquivo, não um resumo), confira o que cada um entrega e responda por isso. Só se a fatia justificar.
```

</briefing-da-fatia>

## Itens que o Tech Lead confere antes de lançar

- [ ] O pedido literal está no prompt, entre aspas, e os critérios de aceite estão por extenso (não "veja a spec")
- [ ] O mapa de posse não tem arquivo com dois donos; o subagente sabe o que pedir a você
- [ ] Estado verificado tem origem; o que não foi conferido está marcado
- [ ] As skills de qualidade que valem para a fatia estão nomeadas (e o plano B, se o subagente não puder invocá-las)
- [ ] Modelo escolhido por critério (`model-and-parallelism.md`)
- [ ] O que o dono vetou nas diretivas da sessão está listado como proibição
- [ ] Formato e caminho do relatório definidos

## Bom e ruim

**Ruim** (classe de erro: pedido implícito, sem fonte, sem limite, sem critério):

```
Implemente a parte de pagamentos da feature. Use boas práticas.
```

Defeitos: não diz qual critério cobrir, quais arquivos são dele, o que não fazer, qual contrato respeitar, como provar nem como devolver; "boas práticas" não nomeia a régua.

**Bom:** o modelo acima, preenchido, com os `AC-n` por extenso, a lista de arquivos, as skills nomeadas e o relatório com formato fixo.
