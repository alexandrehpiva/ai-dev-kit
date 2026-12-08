# repo-quality-standard — O repositório faz parte da entrega

## Diagnóstico do modo de falha

O agente entrega código que funciona na máquina dele e um repositório que ninguém mais consegue operar: sem hooks, nada impede o próximo commit de quebrar o lint; sem `README` e `CLAUDE.md`, o próximo agente redescobre o projeto do zero; sem pasta de specs, o requisito vive só no chat; com um commit "wip" gigante, não há revert, bisect nem revisão possível. O contrário também é falha: encher um repositório pequeno de cerimônia que ninguém usa.

## Regra central

**Todo item abaixo existe para resolver um problema concreto de manutenção; o núcleo é obrigatório em repositório novo, o complementar entra quando o problema existe.** Em repositório existente, este asset é uma **auditoria**: respeite o que o projeto já usa, aponte as lacunas e proponha (`failure-escapes.md`).

## Núcleo (repositório novo: tudo; existente: confira e complete só o que a feature exige)

| Item | O que fazer | Por quê |
|---|---|---|
| **Estrutura e camadas** | Pastas e regra de dependência decididas em `architecture-decision.md`, impostas por lint de fronteira ou teste de arquitetura quando a stack tem | A estrutura sobrevive ao pico de pressa |
| **Formatter** | Um só, com configuração versionada, rodando em modo de verificação no hook e na CI | Fim de diff de estilo e de discussão de formatação |
| **Linter** | Ruleset estrito da stack (o guia de framework de `service-code-review` indica o que cobrar), warnings tratados como erro | Pega bug e dívida antes do review |
| **Typecheck** | Modo estrito quando a linguagem tem | Contrato verificado por máquina |
| **Testes** | Runner configurado, comando único (`test`), testes unitários e de integração onde há regra e borda; nome e corpo em Given-When-Then (preparar, agir, verificar) | Cada critério de aceite tem um teste que o prova |
| **Hooks locais** | `pre-commit` rápido (formatter e linter só nos arquivos em stage, varredura de segredo); `commit-msg` valida Conventional Commits; `pre-push` (ou CI) roda typecheck e testes. Instale pelo gerenciador da stack (por exemplo `husky` + `lint-staged` + `commitlint` em Node, o framework `pre-commit` em Python, `lefthook` em qualquer uma) e documente o passo de instalação | Barra o erro no ponto mais barato de corrigir |
| **CI** | Repete os mesmos comandos dos hooks (hook local pode ser pulado; a CI é a verdade), mais build; falha bloqueia merge | Garantia que não depende da máquina de ninguém |
| **`README.md`** | O que é, pré-requisitos, instalar, rodar, testar, estrutura de pastas, como contribuir, onde estão docs e specs. Comandos copiáveis e testados num clone novo | Primeira porta de entrada humana |
| **`CLAUDE.md` do repositório** | Contexto operacional para agentes: comandos, arquitetura em poucas linhas, convenções, o que não fazer, onde estão spec e ADR (modelo em `REPO-CLAUDE-MD.md`). Se o repositório já usa `AGENTS.md`, mantenha um e aponte o outro | O próximo agente não redescobre o projeto |
| **`docs/specs/`** | Uma spec por feature (`refinement.md`), com critérios de aceite e status | O requisito mora no repositório, não no chat |
| **`docs/adr/`** e `docs/architecture.md` | Decisões difíceis de reverter e a visão de blocos com a regra de dependência (`architecture-docs`, `c4-diagrams` quando o dono quer diagrama) | Por que é assim, para quem vier depois |
| **`.gitignore`** | Específico da stack, sem segredo, sem artefato de build, sem pasta de IDE pessoal | Não vazar nem poluir |
| **Segredos** | `.env.example` com chaves e valores fictícios; configuração lida do ambiente e validada na subida; varredura de segredo (`gitleaks` ou equivalente, `security-verification`) no hook e na CI; nenhum segredo em código, teste, log, spec ou commit | Vazamento é irreversível |
| **Commits** | Conventional Commits em inglês (`feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `build`, `ci`), escopo substantivo, um assunto por commit, corpo explicando o porquê quando não é óbvio, referência à spec ou à issue; commits **por feature** e por unidade lógica, nunca um commit gigante (`commit-guide` define a atomicidade) | Histórico que serve para revisar, reverter e fazer bisect |
| **Nomes e língua** | Identificadores, arquivos e pastas em inglês; prosa (commit, docstring, documentação) na língua do projeto; enumeradores no lugar de string repetida (`code-naming-conventions`) | Consistência verificável |

## Complementar (entra quando o problema existe)

- **`CHANGELOG.md`** e versionamento semântico quando o artefato é publicado ou consumido por terceiros; pode ser gerado dos commits convencionais.
- **`CONTRIBUTING.md`, template de PR e de issue, `CODEOWNERS`** quando há mais de uma pessoa ou fluxo de revisão formal.
- **Automação de dependências** (Dependabot, Renovate) e auditoria de vulnerabilidade na CI quando o projeto vive além da entrega.
- **`Dockerfile`/compose** quando o deploy ou o ambiente local o exigem; **`Makefile` ou scripts** para comandos que se repetem (`setup`, `check`, `seed`).
- **Observabilidade** (log estruturado sem dado pessoal, health check, correlação de requisição) em serviço que roda em produção.
- **Cobertura mínima** com limiar realista, quando o time quer impedir regressão; meta artificial incentiva teste inútil.
- **Proteção de branch e revisão obrigatória:** recomendação ao dono; configurar no remoto é decisão e ação dele.
- **Licença** quando o repositório pode ser publicado; a escolha é do dono.

## Como montar sem gastar o prazo

1. **Pesquise a versão atual** das ferramentas da stack (documentação oficial); não use receita de memória, que costuma estar velha. Os guias de `service-code-review` indicam o que a convenção atual cobra.
2. **Instale as ferramentas num único commit de base** (`chore: scaffold ...`), em série e antes das fatias. Um subagente Sonnet com spec fechada faz isso bem; você revisa.
3. **Prove que funciona:** clone limpo → instalar → `lint`, `typecheck`, `test` verdes. Faça um commit de teste com mensagem inválida e confirme que o `commit-msg` o recusa; um com formato quebrado e confirme o `pre-commit`. Anexe a saída ao relatório. Hook que nunca foi visto falhando não está provado.
4. **Documentos nascem na base, não no fim:** `README`, `CLAUDE.md` e spec são criados na base serial e crescem com as fatias; cada fatia atualiza a documentação do que entrega (parte do critério de pronto).
5. **Commits da base separados por assunto:** estrutura, ferramentas de qualidade, hooks, documentação, contratos.

## Critério de pronto do repositório (para o relatório final)

- [ ] Clone limpo → instalar → lint, typecheck e testes verdes (comandos e saída anexados)
- [ ] Hooks barram mensagem inválida e código fora do padrão (prova registrada)
- [ ] `README`, `CLAUDE.md`, spec e ADR presentes e conferidos contra o código
- [ ] Varredura de segredos limpa; `.env.example` sem valor real
- [ ] Histórico: commits por feature, Conventional Commits, mensagens que explicam o porquê
- [ ] CI configurada com os mesmos comandos (ou ausência declarada, se o dono não quer ou não há remoto)
