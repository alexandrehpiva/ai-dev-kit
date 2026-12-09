# Skills disponíveis — AI Dev Kit

Framework de desenvolvimento assistido por agentes de IA.
Skills organizadas em buckets: `engineering/`, `productivity/`, `knowledge/` (+ `custom/` local).

**Regra de carregamento:** cada skill tem um `SKILL.md` dentro de uma subpasta de locale (`pt-BR/` ou `en-US`). O agente lê o `SKILL.md` quando a situação casa com o gatilho descrito abaixo — e só então carrega os assets referenciados dentro dele, conforme necessário.

**Regra de leitura proativa:** quando o usuário fizer uma pergunta sobre um tema coberto por uma skill (ex: padrões do time, convenções, fluxos, ferramentas), **leia a skill imediatamente e responda a partir dela** — nunca pergunte ao usuário se deve ler. A decisão de ler é sua, não do usuário.

---

## Como criar e manter skills

Cada skill é uma pasta em `skills/<bucket>/<nome-da-skill>/` com subpastas de locale e assets opcionais:

```
skills/<bucket>/<nome>/
  pt-BR/
    SKILL.md
    <assets opcionais>
  en-US/          ← adicionar quando tradução existir
    SKILL.md
    <assets opcionais>
```

O arquivo `SKILL.md` sempre vive dentro de uma subpasta de locale para skills oficiais. Skills flat (sem subpasta) são suportadas apenas para custom skills locais. A CLI detecta automaticamente a estrutura.

Ao criar ou atualizar uma skill, leia `docs/conventions.md` e a skill `write-a-skill` — ambos são obrigatórios.

## CLI (resumo operacional)

Detalhes em [`cli/README.md`](cli/README.md) e [`docs/usage.md`](docs/usage.md). Atalho global: `aidk` ≡ `ai-dev-kit`.

| Comando | Comportamento relevante |
|---|---|
| `aidk skills install` | Interativo (TUI **Ink**): uma linha por nome; colisão oficial/custom → `select` de variante; skills **já instaladas** no target não aparecem. Flags `--all` / `--skills` / `--bucket` sem TUI. |
| `aidk skills uninstall` | Interativo (Ink): primeira opção **Todas as skills** (`a` = toggle all). Não interativo: `--all` ou `--skills` (+ `--target` opcional). Remove symlinks do projeto; não apaga o store. |
| `aidk skills switch` | Troca variante custom ↔ oficial quando ambas existem. |
| `aidk update` | `git pull` do store, reconstrói o CLI (`dist` limpo + bins), atualiza skills nos projetos rastreados. `--no-pull` / `--cli-only` para rebuild local (rollback). Não exige `./install.sh` de novo. |
| `aidk uninstall` | Remove config/cache/bins do **kit** (diferente de `skills uninstall`). |

Prompts interativos: React + Ink (`cli/src/utils/ui.ts`). Separadores não focáveis; hint estável; summary compacto.

---

# Engineering

Skills focadas em código: construir, revisar, depurar e operar sistemas.

---

## technical-refinement

**Arquivo:** `skills/engineering/technical-refinement/pt-BR/SKILL.md` (também disponível em `en-US`)

**Descrição:** Investigar uma task, analisar os repositórios relacionados, tomar todas as decisões técnicas e redigir subtasks com completude total antes de qualquer linha de código. Cobre o fluxo de investigação (contexto da task, estado de branches, código, cadeia de serviços), o princípio de fatiamento por entrega vertical (evitar corte horizontal por camada), decisões de estrutura de tasks (subtask vs. task de débito técnico, mesclar vs. dividir) e a proteção da task-mãe (redação é responsabilidade de produto). Integra com `grill-me` (fechar decisões em aberto — contrato, nomenclatura, componente em fim de vida), `study` (investigação de código densa) e `task-writing` (formato final da subtask). Resolve repositórios pelo GitHub (mapa de projetos do time), nunca por path local; para conhecimento arquitetural profundo de um repositório específico, consulta a skill `knowledge-base` se instalada.

**Quando usar:** o usuário pedir para "refinar tecnicamente" uma task, "criar subtasks técnicas", "analisar o que precisa ser feito" para implementar algo, ou investigar repositórios antes de escrever tasks.

---

## task-context

**Arquivo:** `skills/engineering/task-context/pt-BR/SKILL.md`

**Descrição:** Ler uma subtask do rastreador de tasks e montar a visão completa da feature antes de implementar — lê o épico, as subtasks irmãs (contratos produzidos e consumidos), as dependências de onda e o estado atual do código nos repositórios relevantes. Produz um checklist de contexto que o agente confirma antes de abrir qualquer editor. Integra com `study` (investigação densa), `grill-me` (decisões em aberto) e as skills de implementação.

**Quando usar:** o usuário fornecer URL/ID de subtask e pedir para implementar; disser "leia a task", "entenda a feature", "me dê contexto da subtask", "quero implementar a task X".

---

## task-writing

**Arquivo:** `skills/engineering/task-writing/pt-BR/SKILL.md`

**Descrição:** Escrever tarefas e histórias de usuário no padrão US. Decide os detalhes técnicos concretos (endpoints, nomes de campos, payloads, estados) antes de escrever, depois aplica o formato do `US-FORMAT.md`. Critérios de aceite obrigatórios: Given/When/Then só com comportamento testável por QA, checklist de entregáveis nos demais casos (documentação, processo, pesquisa, decisão). Asset `US-FORMAT.md` é o contrato de saída — lê-lo antes de redigir qualquer task.

**Quando usar:** o usuário pedir para escrever, detalhar, dividir ou criar uma task ou subtask; quiser transformar um requisito em história estruturada; mencionar "user story", "US", "escrever task", "critérios de aceite".

---

## code-review

**Arquivo:** `skills/engineering/code-review/pt-BR/SKILL.md`

**Descrição:** Revisar um diff/PR em busca de bugs de corretude e melhorias de reuso/simplificação. Lead com os achados de maior impacto; nits claramente marcados como não-bloqueantes. Asset `RECURRING-CHECKS.md` contém os checks de alta taxa de aceitação destilados de reviews reais — lê-lo antes de qualquer revisão.

**Quando usar:** o usuário pedir code review; mencionar "revisar PR", "code review", "feedback nessa mudança"; ou quando uma mudança estiver pronta para revisão.

**Nota:** existe o agente [`code-reviewer`](agents/code-reviewer.md) que encapsula essa skill com um system prompt de papel — prefira spawná-lo quando o objetivo for produzir uma review pendente estruturada.

---

## service-code-review

**Arquivo:** `skills/engineering/service-code-review/pt-BR/SKILL.md`

**Descrição:** Review geral de um serviço inteiro (backend, frontend, worker): arquitetura e camadas (nomeando e explicando o padrão), estrutura de pastas, qualidade, dados, segurança, integrações, testes, processo e escolhas técnicas contra a documentação oficial. Evidência `arquivo:linha`, régua declarada (regras do projeto → documentação oficial da versão usada → comunidade), motivação do desenho antes do veredito, verificação adversarial dos achados altos e de desenho, relatório em formato fixo (`REVIEW-REPORT.md`), triagem separada por quem tem o contexto (`TRIAGE.md`, adiar só com decisão do dono) e painel de situação final por severidade (seção 12). Guias por linguagem, framework, ORM e banco em `stacks/`, com tabela de versões e data de verificação; `scripts/detect_stack.py` detecta a stack e aponta guias velhos ou ausentes. Guia transversal `nosql-access-patterns` para listas, busca, ordenação, paginação e contadores em bancos não relacionais. Modo subagente em `REVIEWER-PROMPT.md`; crescimento dos guias em `maintaining-guides.md` + `STACK-GUIDE-FORMAT.md`.

**Quando usar:** "review geral do backend", "review completo do serviço", "auditoria do código", "avaliar a arquitetura deste repositório", "qual padrão de arquitetura é este e por quê", "o projeto segue as boas práticas do framework?", ou criar/atualizar um guia de stack. Para um diff ou PR, usar `code-review`.

---

## code-naming-conventions

**Arquivo:** `skills/engineering/code-naming-conventions/pt-BR/SKILL.md`

**Descrição:** Aplica e revisa a convenção de língua e nomenclatura do código - nomes de arquivos, pastas, identificadores, tipos e valores internos em inglês; prompts de IA, docstrings, comentários, mensagens de commit e textos para pessoas na língua do projeto; identificadores e tags que se repetem como texto viram enumeradores ou constantes, sem magic strings.

**Quando usar:** ao escrever ou revisar código junto de `dev-squad`, `code-review` ou `service-code-review`; ou quando o usuário disser "padrão de nomenclatura", "nomes misturados em português e inglês", "magic strings", "vira enum", "padronizar os nomes", "/code-naming-conventions".

---

## codebase-deep-dive

**Arquivo:** `skills/engineering/codebase-deep-dive/pt-BR/SKILL.md`

**Descrição:** Estuda um repositório de código de ponta a ponta (estrutura, stack, banco de dados/migrations, Docker/infra, configs de raiz, env vars, lint/hooks/CI, convenções de commit, docs/specs de IA, nomenclatura e idioma código-vs-comentários), registra os achados numa nota-índice + notas por frente na base de notas do usuário, e depois conduz um percurso de aprendizado guiado com checkpoints até o domínio do repositório. Checklist completo de cobertura em `REPO-STUDY-CHECKLIST.md`.

**Quando usar:** o usuário pedir "estuda esse repositório a fundo", "mapeia a arquitetura do projeto", "quero dominar esse código", "documenta tudo sobre esse repo", "me guia no aprendizado deste projeto", ou pedir auditoria completa de um codebase antes de contribuir nele.

---

## architecture-diagrams

**Arquivo:** `skills/engineering/architecture-diagrams/pt-BR/SKILL.md`

**Descrição:** Gera diagramas de arquitetura estilo docs oficiais de cloud em dois motores: `.drawio` editável com ícones `mxgraph.aws4` (lib stdlib `scripts/drawio_arch_lib.py` + exemplo executável) e lib `diagrams` + Graphviz. Exige que toda caixa e seta corresponda ao código/IaC e que o diagrama seja legível: contêineres de fronteira (nuvem, rede, externos), cartões com ícone, cor por categoria, setas numeradas por tema de fluxo (tracejado = assíncrono), legenda e notas no rodapé. Assets: `visual-patterns.md`, `drawio-engine.md`, `diagrams-engine.md`, `layout-and-labels.md`, `icon-selection.md`, `verify-against-reality.md`, contrato `EVIDENCE-TABLE-FORMAT.md` (tabela de evidências por seta).

**Quando usar:** o usuário pedir "desenho de arquitetura", "diagrama estilo AWS docs", "diagrama com ícones e setas", "desenha a arquitetura desse projeto"; ou pedir correção de um diagrama já gerado (ícones sumidos, texto cortado, seta errada/faltando, falta legenda ou ordem de fluxo).

---

## bpmn-flow-diagrams

**Arquivo:** `skills/engineering/bpmn-flow-diagrams/pt-BR/SKILL.md`

**Descrição:** Gera diagramas de fluxo no estilo BPMN (raias por ator, gateways `+`/`x`/`o`, eventos de início/fim/mensagem, objetos de dado, repositórios) com rótulos em linguagem de negócio, como `.drawio` editável (padrão) ou SVG, via bibliotecas Python stdlib (`scripts/`) com validação de XML e de parâmetros. Exige que todo gateway, raia e evento venha de fonte confirmada (código ou documentação validada), distingue seta síncrona de assíncrona, marca ausências como `gap`, e termina com renderização para revisão visual e legenda com fonte. Assets: `shapes-and-colors.md` (vocabulário e status), `layout-grid.md` (grade e anti-sobreposição), `verify-against-code.md` (confirmação na fonte), `LEGEND-FORMAT.md` (contrato da legenda), `scripts/` (libs e exemplos executáveis).

**Quando usar:** o usuário pedir "diagrama tipo BPMN", "fluxograma com raias", "desenha esse fluxo com gateway/eventos", "arquivo .drawio"; ou quando uma documentação descrever um processo passo a passo (onboarding, aprovação, webhooks) que ganha com raias e pontos de decisão. Para infraestrutura com ícones de provedor, usar `architecture-diagrams`.

---

## c4-diagrams

**Arquivo:** `skills/engineering/c4-diagrams/pt-BR/SKILL.md`

**Descrição:** Desenha diagramas C4 em `.drawio` editável com lib Python stdlib (`scripts/c4_drawio_lib.py`) que aplica as regras de notação de c4model.com (título com escopo, legenda automática, tipo/descrição/tecnologia, seta unidirecional rotulada) e recusa gravar diagrama que as viole. Assets: `c4-notation.md` (abstrações, tabela de diagramas, notação, checklist de 21 perguntas, FAQ), `engine.md` (API, tokens WCAG, lições de layout), `scripts/` (lib, tokens, exemplo e cinco diagramas renderizados).

**Quando usar:** o usuário pedir "diagrama C4", "diagrama de contexto/contêineres/componentes", "desenha a arquitetura em C4", ou revisar um diagrama C4 contra o checklist oficial. Infra de nuvem com ícones: `architecture-diagrams`; processos: `bpmn-flow-diagrams`.

---

## infosec-review-doc

**Arquivo:** `skills/engineering/infosec-review-doc/pt-BR/SKILL.md`

**Descrição:** Produz o documento de produto, arquitetura e controles de segurança e privacidade que a área de Segurança da Informação (ou o comitê de arquitetura) do cliente pede antes de aprovar uma solução: PDF único e confidencial, com diagrama de arquitetura, **origem identificada em cada afirmação** (chips), itens não decididos marcados como "Proposta · a confirmar", fluxo do dado sensível, privacidade/LGPD, inventário preliminar da superfície de exposição e glossário. Processo em sete fases (pedido literal → fontes → quadro de afirmações → estrutura → diagrama → geração → verificação independente → entrega revisada pelo autor). Assets: `source-gathering.md`, `DOCUMENT-STRUCTURE.md`, `provenance-tags.md`, `architecture-section.md`, `security-controls-catalog.md`, `privacy-and-data-flow.md`, `exposure-annex.md`, `visual-layout.md`, `verification.md`, `delivery.md`; scripts `doc_lib.py` (HTML→PDF por Chrome headless, sumário em duas passagens) e `lint_doc.py` (marcadores, links, origem vazia, termos proibidos, páginas órfãs), com testes, e `templates/build_doc.example.py`. Usa `architecture-diagrams`/`c4-diagrams`, `hallucination-guard` e `grill-me`.

**Quando usar:** o usuário pedir "documentação para a SI", "documento para a segurança da informação", "dossiê de segurança", "documentação de arquitetura para o CAT", "lista de endpoints para o time de segurança", ou uma reunião de segurança exigir documentação do produto. Pacote de preparação do pentest: `pentest-readiness-doc`.

---


## pentest-readiness-doc

**Arquivo:** `skills/engineering/pentest-readiness-doc/pt-BR/SKILL.md`

**Descrição:** Produz o pacote técnico de pré-engajamento para o teste de intrusão (pentest) de uma aplicação web, que o time de produto/desenvolvimento entrega à empresa de pentest e à Segurança da Informação do cliente: tipo de teste, matriz de escopo com exclusões, ambientes e janelas, contas de teste por papel (em pares, para controle de acesso), arquitetura e fluxos críticos, APIs, nuvem e terceiros (o que a autorização do cliente não cobre), regras de engajamento propostas, contatos de emergência, tratamento de dados, severidade (CVSS v4.0), relatório e reteste. Separa escopo (o quê) de regras de engajamento (como) e diz quem preenche cada seção (dev, cliente, empresa de pentest, jurídico). Padrões com versão, link e data de acesso (WSTG, ASVS 5.0, OWASP Top 10:2025, API Security Top 10:2023, PTES, NIST SP 800-115); o que não foi lido no original fica `[não confirmado]`. Assets: `DOCUMENT-STRUCTURE.md`, `standards.md`, `scope-and-roe.md`, `cloud-and-third-parties.md`, `test-environment.md`, `legal-and-compliance.md`, `severity-and-reporting.md`, `interview.md` (30 perguntas em lotes), `common-mistakes.md`; templates (documento, CSV de alvos, plano de contas sem senha) e exemplo genérico; `scripts/lint_pentest_doc.py` (seções obrigatórias, placeholders, exclusão sem motivo, versões desatualizadas, segredos e PII) com testes. Reaproveita o documento da `infosec-review-doc` quando existir.

**Quando usar:** o usuário pedir "documento para pentest", "preparar o pentest", "escopo do pentest", "regras de engajamento", "RoE", "pacote para a empresa de pentest", "o que mandar para o pentester", "pré-engajamento" ou "teste de intrusão". Não executa o pentest nem escreve o relatório de achados.

---

## infra-tickets-doc

**Arquivo:** `skills/engineering/infra-tickets-doc/pt-BR/SKILL.md`

**Descrição:** Produz o lote de chamados de infraestrutura que o time de produto ou fornecedor entrega ao cliente para abrir junto à infra, SRE, DBA ou DevOps (ServiceNow ou outro catálogo): um chamado por recurso, cada um com "Texto para colar" escrito para quem cria o recurso (tópicos curtos, sem regra interna da aplicação nem padrão do provedor, com "Preciso de volta" e tags), ordem de abertura e dependências em levas, versão de homologação e contraparte de produção por mudança formal (GMUD/CAB), lacunas `[A CONFIRMAR]` em destaque, HTML e PDF, revisão e acompanhamento até o atendimento. Chamado de deploy sempre com a seção "Build e deploy" (repositórios, Dockerfile, imagens, entrypoint, variáveis por Deployment, branch por ambiente, rollout conjunto). Assets: `discovery.md` (catálogo, padrões do cliente, perguntas em lotes), `ordering-and-dependencies.md`, `writing-rules.md`, `DOCUMENT-STRUCTURE.md` (quadro de abertura, cartão por chamado, especificação JSON), `production-change.md`, `review.md` (lint, revisor SRE cego, conferência contra o código, checklist do PDF), `follow-up.md` (leva congelada, comentário x chamado de ajuste, código e chamado em sincronia); 15 casos em `cases/` (banco, filas, bucket, chaves, segredos, identidade da carga, esteira, deploy em Kubernetes, CDN, API Gateway, cache, saída de rede, DNS/WAF, acessos humanos, observabilidade); pares antes/depois em `examples/`; template HTML neutro; `scripts/build_tickets_html.py` (JSON para HTML) e `scripts/lint_tickets.py` (aspas angulares, "Build e deploy", JSON, curingas, segredos, frases de bastidor, outro ambiente) com testes. PDF pela `generate-pdf-report`.

**Quando usar:** o usuário pedir "chamados de infra", "abrir chamados no ServiceNow", "pedir recursos à infra do cliente", "texto para o SRE", "lote de chamados", "leva de chamados", "PDF dos chamados", "ordem de abertura dos chamados", "chamado de ajuste", "chamado de acesso", "preparar GMUD" ou disser que "o SRE não entendeu o chamado".

---


## architecture-docs

**Arquivo:** `skills/engineering/architecture-docs/pt-BR/SKILL.md`

**Descrição:** Documenta arquitetura com o template arc42 (12 seções; Building Block View obrigatória) escolhendo só as seções necessárias, e registra decisões como ADR (estrutura de Nygard), ligando cada seção ao diagrama C4 correspondente. Assets: `arc42-sections.md` (o que cada seção pede, literal da fonte), `templates/arc42-skeleton.md`, `templates/adr-nygard.md`. Conteúdo arc42 em CC BY-SA 4.0.

**Quando usar:** o usuário pedir "documentação de arquitetura", "arc42", "ADR", "registro de decisão", "metas de qualidade", "estratégia de solução". Diagramas: `c4-diagrams`.

---

## dev-squad

**Arquivo:** `skills/engineering/dev-squad/pt-BR/SKILL.md` (também disponível em `en-US`)

**Descrição:** Orquestrador multi-agente de desenvolvimento: coordena Dev Sênior, Tech Lead, QA e PO proxy num ciclo estruturado (investigação técnica, plano, implementação, code review, testes, entrega). Usa task tracker conectado (MCP/CLI de Jira, ClickUp, Linear, GitHub Issues etc.), backlog Markdown local ou contexto inline; toda comunicação entre agentes passa pelo orquestrador e decisões de produto sobem ao usuário. Skills `dev-*` da stack são **recomendação** (fallback: melhores práticas atuais + pesquisa na internet). Ficha de padrões de acesso de listas (`data-access-patterns.md`) obrigatória antes de fechar modelo de dados não relacional. Assets em `agents/`, `orchestrator/`, `po-proxy/`, `task-management.md`, `qa-reports.md`, `tracker-hierarchy.md`, `data-access-patterns.md`.

**Quando usar:** o usuário pedir para rodar o dev-squad, orquestrar um ciclo de desenvolvimento com papéis (dev/tech lead/QA) ou nomear a skill.

**Nota:** `disable-model-invocation: true`. Depende de `grill-me` (`dependencies:`); usa `task-writing`, `security-verification`, `recall-directives` e `agent-memory` quando disponíveis.

---

## tech-lead-orchestrator

**Arquivo:** `skills/engineering/tech-lead-orchestrator/pt-BR/SKILL.md`

**Descrição:** Tech Lead orquestrador de entrega de recurso novo: refina o pedido como PO (pedido literal e critérios de aceite em Given-When-Then, spec no repositório), decide a arquitetura de camadas e a estrutura de pastas (com ADR, pela régua de `service-code-review`), monta a base serial do repositório com padrão de qualidade (formatter, linter, typecheck, hooks de pré-commit e commit-msg, CI, `README`, `CLAUDE.md` do repositório, specs, `.gitignore`, segredos, Conventional Commits por feature) e lança subagentes em paralelo, um worktree e uma branch por fatia vertical, com posse de arquivos e modelo escolhido por complexidade (Haiku para o mecânico especificado, Sonnet por padrão, Opus para decisão cara de reverter). Revisa cada entrega (diff, testes, atalhos proibidos, revisor independente), orquestra o merge com a suíte verde a cada fatia e fecha com relatório de evidência rastreável ao pedido. Perguntas ao dono só quando estritamente necessárias, pelo canal de origem do pedido, no formato de `ask-with-context`. Assets: ciclo de fases, refinamento, decisão de arquitetura, padrão de repositório, modelo de `CLAUDE.md`, modelo e paralelismo, worktrees e merge, briefing de subagente, ciclo de revisão, perguntas ao dono, relatório final, anti-padrões e escapes (`lifecycle.md`, `refinement.md`, `architecture-decision.md`, `repo-quality-standard.md`, `REPO-CLAUDE-MD.md`, `model-and-parallelism.md`, `worktrees-and-merge.md`, `SUBAGENT-BRIEFING.md`, `review-loop.md`, `owner-questions.md`, `FINAL-REPORT.md`, `failure-escapes.md`).

**Quando usar:** é o **padrão** para construir recurso, feature, módulo ou serviço novo quando o usuário não nomeia outra skill de entrega (ex.: `dev-squad`): "cria essa feature", "constrói esse recurso", "implementa essa task completa", "lança um tech lead", "orquestra isso com subagentes", "faz esse serviço em paralelo", "desenvolve esse projeto". Em tarefa pequena aplica a escala leve (sem esquadrão). Distinta de `dev-squad` (ciclo sequencial por papéis, só quando nomeada), de `subagent-orchestration` (mecânica genérica de delegação) e de `diagnose`/`code-review` (bug e review).

**Nota:** acionável também pelo agente (sem `disable-model-invocation`). Critério crítico em `text-integrity.md`: texto sem marca de geração por IA (preceitos completos de `avoid-ai-text-watermarks`) e commits/PR sem a assinatura `Generated with [Claude Code]` ou variantes. Depende de `ask-with-context` (`dependencies:`); usa em prosa `subagent-orchestration`, `delegate-to-cheaper-agents`, `service-code-review`, `code-review`, `code-naming-conventions`, `architecture-docs`, `qa-e2e-testing`, `security-verification`, `commit-guide`, `context-compaction`, `session-limit-guard`, `grill-me` e `open-pr` quando disponíveis.

---

## security-verification

**Arquivo:** `skills/engineering/security-verification/pt-BR/SKILL.md`

**Descrição:** Verificações de segurança em repositórios: varredura de segredos com Gitleaks (histórico e working tree), distinção segredo vs PII, higiene de `.env`/`.gitignore` e remediação segura (rotacionar o segredo primeiro, depois reescrever histórico com `git filter-repo` e force-push — procedimento em `purgar-historico.md`).

**Quando usar:** o usuário pedir para verificar segurança, procurar vazamentos/segredos, rodar gitleaks, auditar histórico de commits ou remover dados sensíveis do repositório; ou o agente, por conta própria, para a varredura antes de publicar/enviar código a um remote com sinal de segredo.

**Nota:** acionável também pelo agente (sem `disable-model-invocation`), só para a varredura (somente leitura); a remediação destrutiva (rotação, reescrita de histórico, force-push) nunca é automática e exige confirmação explícita.

---

## ai-agent-security-guardrails

**Arquivo:** `skills/engineering/ai-agent-security-guardrails/pt-BR/SKILL.md`

**Descrição:** Projeta, revisa e testa a proteção de um assistente conversacional embutido em produto (chat lateral, copiloto, agente com ferramentas) contra assunto fora do tema, jailbreak, prompt injection direta e indireta, vazamento do prompt, exfiltração entre clientes (multi-tenant), abuso de custo e conteúdo impróprio. Regra central: o código decide só estrutura (tamanho, formato, taxa, esquema, permissões, escopo de dados) e a IA decide o que é linguagem (tema, ataque), sem regex nem lista de palavras. Procedimento em 8 passos (mapa do fluxo com arquivo:linha, threat model, escopo escrito, camadas de defesa, escolha do avaliador por modelo menor, plano de testes de red team, métricas, documento de opções A/B/C com UMA recomendação). Assets: catálogo de ameaças, camadas de defesa (mapa dos hooks do Claude Code para chat de produto), escolha do avaliador, comparativo de ferramentas, padrões de design, red team e datasets, formato do documento de opções, checklist e fontes com URL e data.

**Quando usar:** "guardrails para o chat", "o assistente responde assunto fora do tema", "impedir prompt injection", "jailbreak", "vazou o prompt", "avaliador de tema", "LLM como juiz", "red team do chat", ou ao criar/alterar prompt de sistema, ferramenta de agente ou chat de IA exposto a usuários. Distinta de `security-verification` (segredos em repositório) e `code-review` (diff).

---

## commit-guide

**Arquivo:** `skills/engineering/commit-guide/pt-BR/SKILL.md` (também disponível em `en-US`)

**Descrição:** Guiar o dev por um fluxo de staging de um commit atômico e passado por um portão de qualidade. Detecta a stack do projeto e aciona a skill `dev-*` especialista correspondente quando existir (`dev-ts-angular`, `dev-ts-nest`, `dev-python-fastapi`, ...), roda build/lint/test, e aciona `code-review` sobre o diff. Divide em commits atômicos com um checkpoint obrigatório; usa `grill-me` como escape hatch quando a fronteira de um commit misto é genuinamente ambígua. Nunca commita ou faz push sem confirmação explícita por commit.

**Quando usar:** o usuário pedir para preparar, organizar ou dividir um commit; disser "commit guide", "prepara esse commit", "me ajuda a comitar"; ou quando houver mudanças pendentes prontas para virar commit(s).

**Nota:** `disable-model-invocation: true` — só dispara quando pedida explicitamente, nunca proativamente. Composta com `code-review` e `grill-me` (chama-as, não duplica seu conteúdo) — e com qualquer skill `dev-*` cujo escopo case com a stack detectada.

---

## dev-python

**Arquivo:** `skills/engineering/dev-python/pt-BR/SKILL.md`

**Descrição:** Desenvolver, refatorar e revisar código Python em qualquer framework, package manager ou arquitetura — não mais restrita a FastAPI. Detecta package manager (Poetry/uv), framework/arquitetura (FastAPI, Lambda) e, quando ambíguo, inspeciona `Makefile`/`Dockerfile` para confirmar o entrypoint. Assets: `poetry.md`, `uv.md`, `code-quality.md` (ruff/pre-commit/type checking, agnóstico de framework), `fastapi/fastapi.md`, `fastapi/sqlalchemy.md` (SQLAlchemy async + Alembic), `lambda/lambda.md` (handler, empacotamento sem venv, Dockerfile uv/Poetry). Django e pipelines de dados ainda não têm asset — a tabela-router do `SKILL.md` já reserva a entrada. Para projeto novo, compõe com `grill-me` (uma pergunta por vez, com recomendação) antes de criar/planejar: package manager → framework/arquitetura → decisões específicas.

**Quando usar:** o usuário pedir para implementar, refatorar ou revisar código Python; trabalhar em projeto uv/Poetry; mencionar FastAPI, Lambda, SQLAlchemy ou serviços Python.

**Nota:** substitui e descontinua `dev-python-fastapi` (mantida em `skills/engineering/dev-python-fastapi/` e `skills/custom/dev-python-fastapi/` só como referência histórica, marcada `disable-model-invocation: true`).

---

## dev-ts-angular

**Arquivo:** `skills/engineering/dev-ts-angular/en-US/SKILL.md`

**Descrição:** Develop, refactor, and review TypeScript/Angular code to senior standard. Covers Angular v17+ hard rules (standalone, signals, signal forms, `inject()`, block control flow), Smart vs. Dumb component architecture, strict typing, Vitest TDD, Tailwind, and WCAG 2.2 accessibility. Asset `angular-patterns.md` contains canonical Good/Bad code pairs.

**Quando usar:** o usuário for implementar, refatorar ou revisar componentes, serviços, pipes, guards ou resolvers Angular; trabalhar em projeto Angular v17+; mencionar Angular, signals, services, routes ou TypeScript frontend.

---

## dev-ts-nest

**Arquivo:** `skills/engineering/dev-ts-nest/pt-BR/SKILL.md` (também disponível em `en-US`)

**Descrição:** Desenvolver, refatorar e revisar código NestJS/TypeScript no padrão sênior. Cobre anatomia de módulo (module-first, DI por construtor), DTOs com `class-validator`, uso de RxJS para chamadas HTTP (`Observable` vs `lastValueFrom`), mapeamento de erro do upstream, logging e segurança. Asset `nest-patterns.md` contém pares Bom/Ruim canônicos; asset `prisma-orm.md` traz o checklist de Prisma (schema, `onDelete`, índices, migrations, transações, camadas, testes) com fontes da documentação oficial e da comunidade, lido quando o projeto usa Prisma.

**Quando usar:** o usuário for implementar, refatorar ou revisar módulos, controllers, services ou DTOs NestJS; trabalhar em um projeto BFF NestJS; ou mencionar NestJS, Nest, RxJS, HttpService, código TypeScript de backend ou Prisma (schema, migrations).

---

## dev-ts-react

**Arquivo:** `skills/engineering/dev-ts-react/pt-BR/SKILL.md`

**Descrição:** Desenvolver, refatorar e revisar código React/TypeScript no padrão sênior, para SPA client-side (Vite). Cobre anatomia feature-first, componentes de função + hooks, data-fetching via camada dedicada (React Query ou equivalente, nunca `useEffect` manual), estados explícitos de loading/erro/sucesso, formulários com schema único compartilhado. Asset `react-patterns.md` contém pares Bom/Ruim canônicos e tabela de anti-padrões.

**Quando usar:** o usuário for implementar, refatorar ou revisar componentes, hooks, rotas ou chamadas de API em um frontend React; trabalhar num projeto Vite+React; ou mencionar React, componente, hook, JSX/TSX, React Query, Zustand, React Router.

---

## dev-go

**Arquivo:** `skills/engineering/dev-go/pt-BR/SKILL.md`

**Descrição:** Desenvolver, refatorar e revisar código Go/Gin no padrão sênior, com foco em serviços multi-tenant sobre DynamoDB/AWS SDK. Cobre anatomia de serviço (`cmd/`, `internal/{config,model,repository,service,middleware,handler}`), `attributevalue` para DynamoDB, propagação de `context.Context`, migrations idempotentes e a regra de ouro multi-tenant (toda mutação por ID verifica organização; toda permissão vem do claim de role, nunca de wildcard fixo; todo `Scan` multi-tenant é suspeito até provar que tem GSI). Asset `go-patterns.md` contém pares Bom/Ruim canônicos derivados de achados reais de code review (autorização wildcard, JWT sem audience, Scan sem filtro de tenant, comparação de grupo por substring, entre outros) e uma tabela de qual padrão copiar entre serviços irmãos divergentes.

**Quando usar:** o usuário for implementar, refatorar ou revisar handlers, services, repositories ou middleware Go; trabalhar em um serviço Go com Gin, DynamoDB ou Cognito; ou mencionar Go, Gin, AWS SDK v2, JWT/Cognito, DynamoDB ou código Go de backend.

---

## diagnose

**Arquivo:** `skills/engineering/diagnose/pt-BR/SKILL.md`

**Descrição:** Depurar um bug ou regressão construindo primeiro um loop de feedback (reproduzir o erro de forma confiável) e depois formando hipóteses falsificáveis. Não especula nem aplica patches sem reprodução. Se não conseguir reproduzir, pede explicitamente o que falta.

**Quando usar:** o usuário reportar algo quebrado, um erro sendo lançado, uma regressão de performance; mencionar "debug", "diagnosticar", "por que isso está falhando".

---

## write-a-dev-stack

**Arquivo:** `skills/engineering/write-a-dev-stack/pt-BR/SKILL.md`

**Descrição:** Desenha e implementa um CLI/orquestrador de stacks locais para uma jornada (apps, APIs, workers, infra Docker): um processo por janela de terminal, hot reload, portas sincronizadas via templates, `depends_on` + health wait, `up`/`down`/`status`, config em camadas sem paths hardcoded. Assets: `DESIGN-CONTRACT.md`, `CATALOG-SCHEMA.md`, `ANTI-PATTERNS.md`, `VALIDATION.md`. Compõe com `study`, `grill-me` e `project-bootstrap`.

**Quando usar:** o usuário pedir para "subir a stack", "orquestrar serviços locais", "CLI para subir o portal/jornada", "dev stack", "um terminal por serviço", "write-a-dev-stack", ou criar um orquestrador no estilo de stacks locais.

---

## qa-e2e-testing

**Arquivo:** `skills/engineering/qa-e2e-testing/pt-BR/SKILL.md`

**Descrição:** Mapeia toda tela/rota e ação com efeito colateral de uma aplicação, fecha um plano de testes de QA completo via `grill-me` (golden path + consistência de estado de UI + propagação para outras telas + cenários adversos + fronteira + diferenciação por tier/plano + concorrência), salva o plano com `TEST-PLAN-TEMPLATE.md`, e implementa/estende a suíte e2e existente do projeto rodando um cenário por vez (corrige antes de avançar). Compõe com `grill-me`, `study` e a suíte e2e já existente do projeto.

**Quando usar:** o usuário pedir "testes e2e", "revisão de QA completa", "mapear e testar cada tela", "testar como um QA faria", relatar que "os botões não refletem o estado real", ou quando o produto vai receber usuários reais e precisa de cobertura de regressão end-to-end.

---

## accessibility-review

**Arquivo:** `skills/engineering/accessibility-review/pt-BR/SKILL.md`

**Descrição:** Avalia a acessibilidade de um protótipo ou interface (desktop, tablet e celular) contra a WCAG 2.2 níveis A e AA (55 critérios), critério por critério e com evidência: varredura automatizada com axe-core e Playwright em vários viewports e estados (`scripts/axe-scan.mjs`, cenários com passos, rascunho de percurso de foco), roteiros manuais `M1`…`M12` (teclado, foco, leitor de tela, contraste, alternativas em texto, semântica, formulários, ARIA e mensagens de status, zoom e reflow, toque e gestos, tempo e mídia, consistência), cálculo de contraste (`scripts/contrast.py`) e relatório gerado por `scripts/a11y_report.py` que nunca dá "Passou" sem evidência escrita e separa Falhou, Passou, Não se aplica, Não verificado, Revisar e Conflito. Assets: `METHOD.md` (13 regras e portão para "Passou"), `CRITERIA.md` (tabela dos critérios com regras axe, roteiro e "aplica quando"), `automated-testing.md`, `manual-checks.md`, `form-factors.md`, `A11Y-REPORT.md`. Compõe com `interactive-prototype` (cria as telas), `qa-e2e-testing` (regressão com axe no e2e) e `hallucination-guard`.

**Quando usar:** o usuário pedir "avaliar a acessibilidade", "revisão WCAG", "isso é acessível?", "auditoria de acessibilidade", "checar contraste", "testar com teclado", "testar com leitor de tela" ou "a11y".

---

# Productivity

Skills agnósticas de workflow: colaboração, planejamento e meta-trabalho.

---

## write-a-skill

**Arquivo:** `skills/productivity/write-a-skill/pt-BR/SKILL.md`

**Descrição:** Meta-skill: como escrever e manter skills no AI Dev Kit. Cobre processo de criação (nomear a dor, domínio, estrutura, redação, registro, checklist), anatomia (estrutura locale-aware com `pt-BR/SKILL.md` + `en-US/SKILL.md` e assets co-localizados), frontmatter (`description`, `version`, `dependencies`, `disable-model-invocation`, `license`, `argument-hint`) e **skills evolutivas** (versão declarada, detecção por script, migração idempotente com plano e uma aprovação, Passo 0, script antes de prosa, checklists verificáveis) e o **fluxo CRÍTICO de criação**: perguntar ao usuário o escopo — oficial (locale-aware no store, com registro e versionamento), custom no AIDK (flat em `skills/custom/`, sem publicação) ou local (flat no projeto atual) — explicando o contexto de cada opção, e instalar imediatamente. Assets: `SCOPE-QUESTION.md` (contrato da pergunta de escopo), `craft.md` (técnicas de redação, progressive disclosure, composabilidade, dependências hard/soft, scripts, skills de setup), `security-and-privacy.md` (segredos, dados pessoais, generalização, atribuição de terceiros, varredura antes de publicar) e `skill-writing-patterns.md` (estudo detalhado da coleção mattpocock/skills). Leia `docs/conventions.md` em conjunto.

**Quando usar:** o usuário pedir para criar, estruturar, refatorar ou revisar uma skill; definir uma nova capacidade para um agente; mencionar "write a skill", "create a skill", "nova skill".

---

## handoff

**Arquivo:** `skills/productivity/handoff/pt-BR/SKILL.md`

**Descrição:** Produzir um documento de handoff denso para que outra sessão (ou agente) retome o trabalho sem perder contexto. Foco em cobertura, não em compressão. **⚠️ CRÍTICO: antes de criar qualquer arquivo, pergunta ao usuário onde salvar — nunca assume um caminho padrão.** Segue template de 14 seções. Não duplica artefatos versionados.

**Quando usar:** o usuário pedir "handoff", "salvar o estado da sessão", "passar contexto para outra sessão".

---

## archive-session

**Arquivo:** `skills/productivity/archive-session/pt-BR/SKILL.md`

**Descrição:** Criar um arquivo histórico autossuficiente de uma sessão, fase ou projeto — um registro congelado no tempo, não uma passagem de bastão. Ao contrário do `handoff`, memórias são copiadas como snapshot (não referenciadas), documentos-chave são incluídos por cópia, não há "próxima ação", e o resultado é sempre uma pasta. O arquivo deve ser compreensível sem acesso a nenhum outro sistema.

**Quando usar:** o usuário disser "arquive esta sessão", "fase concluída", "encerre o projeto", "quero um snapshot deste momento", ou quando a intenção for preservar o que era verdade agora, não continuar de onde parou.

---

## ask-with-context

**Arquivo:** `skills/productivity/ask-with-context/pt-BR/SKILL.md`

**Descrição:** Escreve toda pergunta, decisão pendente, risco ou pedido de autorização ao usuário de forma autossuficiente no próprio chat: o que é em linguagem simples, exemplo concreto do que a pessoa final vê, o que o usuário já disse sobre o tema, opções, recomendação com razão, efeito de cada resposta e o que não foi verificado. Evita rótulos soltos, "sim, como recomendei" e ponteiros para notas.

**Quando usar:** o usuário disser "traga contexto", "não entendi nadinha", "pare de ser vago", "/ask-with-context"; ou o agente for levantar decisões, perguntas, riscos ou pendências (inclusive no fechamento de turnos longos e ao relatar achados de agentes).

---

## grill-me

**Arquivo:** `skills/productivity/grill-me/pt-BR/SKILL.md`

**Descrição:** Entrevistar o usuário de forma implacável sobre um plano, design ou decisão técnica até atingir entendimento compartilhado completo. Uma pergunta por vez, com recomendação do agente. Encerramento com resumo de decisões e Q&A salvo em `tmp/`.

**Quando usar:** o usuário pedir "grill me", "challenge my plan", "questione meu plano", quiser que o design seja desafiado antes de ser construído; ou o agente, por conta própria, diante de uma decisão ambígua ou de alto impacto que o código e a documentação não resolvem.

**Nota:** acionável também pelo agente, sem pedido manual (sem `disable-model-invocation`), só para decisões bloqueantes que código, documentação e padrões não resolvem; a seção "Acionamento pelo agente (dinâmico)" do `SKILL.md` define quando acionar e quando não.

---

## zoom-out

**Arquivo:** `skills/productivity/zoom-out/pt-BR/SKILL.md`

**Descrição:** Mapear uma área desconhecida do codebase — módulos, callers e como se conectam — antes de mergulhar no código.

**Quando usar:** o usuário disser "zoom out", "mapeie essa área", "não conheço esse código".

**Nota:** `disable-model-invocation: true`.

---

## mine-skills

**Arquivo:** `skills/productivity/mine-skills/pt-BR/SKILL.md`

**Descrição:** Varre o histórico de uma conversa — inclusive além do que sobrou após compactações, reaproveitando o `transcript-sources.md` de `recall-directives` em vez de duplicar essa lógica — em busca de padrões que valem virar skill: trabalho manual repetido, reclamação recorrente, pedido explícito de "isso vira skill?", ou processo ad hoc que resolveu bem um problema estruturalmente recorrente. Só reporta como candidata o que tem evidência real (recorrência ou pedido explícito); cruza com `agent-memory` para não duplicar o que já está registrado. Devolve um relatório rankeado por confiança — não cria nenhuma skill sozinha, delega a construção da candidata aprovada para `write-a-skill`.

**Quando usar:** o usuário pedir para identificar possíveis skills a partir do histórico do chat, perguntar "isso vira skill?", pedir um retro de sessão focado em automação/ferramentas.

---

## skill-gap-audit

**Arquivo:** `skills/productivity/skill-gap-audit/pt-BR/SKILL.md`

**Descrição:** Depois de uma sessão guiada por skills (sobretudo ciclos multi-agente como `dev-squad`), audita todo o histórico da sessão — inclusive trechos perdidos em compactações/sumarizações, reaproveitando `transcript-sources.md` de `recall-directives` — em busca de diretrizes que deveriam existir nas skills usadas mas não existiam, evidenciadas por um incidente real (erro do agente principal ou de subagentes, retrabalho, correção do usuário). Diferente de `mine-skills` (minera candidatas a skill **nova**), esta minera correções em skills **já existentes**. Produz uma lista numerada de sugestões por skill (o que adicionar/alterar/remover, o incidente que motiva, o porquê — contrato em `SUGGESTION-FORMAT.md`), aguarda o usuário aceitar ou rejeitar item a item, e aplica cada item aceito via `write-a-skill` — detectando custom vs. oficial, e para oficiais incrementando a versão do kit em `CHANGELOG.md`/`cli/package.json`.

**Quando usar:** o usuário pedir para "auditar as skills desta sessão", "por que o agente esqueceu isso", "atualizar as skills com o que aconteceu", "revisão pós-sessão das skills"; ou após um incidente causado por falta de diretriz numa skill (ex.: subagentes colidindo na mesma branch).

---

## subagent-orchestration

**Arquivo:** `skills/productivity/subagent-orchestration/pt-BR/SKILL.md`

**Descrição:** Orquestra trabalho com subagentes em paralelo quando fizer sentido: o agente principal parte lotes disjuntos, lança subagentes com protocolo explícito, monitora até conclusão, trata falhas recuperáveis e consolida resultado — sem criar scripts monolíticos para fazer o trabalho que agentes deveriam executar. Subagente que não resolve dentro do escopo devolve BLOCKED ao principal; o principal relança com outra abordagem no mesmo escopo ou pergunta ao usuário em bloqueios sérios. Mantém a conversa livre para o usuário responder decisões pendentes enquanto os agentes trabalham, exige briefing autocontido anti-alucinação (pedido literal, estado verificado com origem, referências por caminho, limites, isolamento), usa o transcript da sessão principal como fonte primária via busca pontual, separa papéis no ciclo de desenvolvimento e fecha com evidência e limpeza. Agnóstica de domínio (código, backup, CI, etc.).

**Quando usar:** tarefa grande ou paralelizável; usuário pedir subagentes, "orquestre com subagentes", "mantenha a conversa livre", "passe contexto bem explicado", "deixa um agente fazendo isso", paralelismo ou autonomia até terminar, "super-contextualize os agentes", "avalie o que eles fizeram", "peça alterações" ou revisão recursiva dos subagentes dos subagentes; ou quando surgir tentação de script único no lugar de delegação.

---

## pause-and-resume-work

**Arquivo:** `skills/productivity/pause-and-resume-work/pt-BR/SKILL.md`

**Descrição:** Pausa com urgência o trabalho de um agente, de uma sessão ou de uma árvore de subagentes sem perder nada: aviso a todos de uma vez e em paralelo (recursivo), commit do que estiver coerente, handoff por agente, parada à força só depois do aviso e manifesto de pausa (agente, papel, modelo, worktree, branch, hash, handoff, estado). Retoma de onde parou: confere worktree e hash contra cada handoff, relança um agente novo por trabalho pausado com briefing autocontido, no modelo pedido (sem pedido, o mais barato que sustente a tarefa), sem refazer o que já está commitado. Nunca descarta trabalho (sem reset, clean, stash), nunca apaga worktree, não faz push, merge nem deploy na pausa. Assets: `PAUSE-MESSAGE.md`, `PAUSE-MANIFEST.md`, `HANDOFF-FORMAT.md`, `RESUME-BRIEFING.md`.

**Quando usar:** "pausa todos os agentes", "salva o trabalho e para", "pare os subagentes com handoff", "os créditos estão acabando", "retoma de onde parou", "retome os agentes pausados", "continua com um modelo mais barato". Distinta de `handoff` (uma sessão só) e de `session-recovery` (recuperar contexto após queda por limite).

---

## session-limit-guard

**Arquivo:** `skills/productivity/session-limit-guard/pt-BR/SKILL.md`

**Descrição:** Detecta compactação de contexto (`compact_boundary`, `isCompactSummary`, hook `SessionStart`), lê o uso do limite de 5 horas/semanal (statusLine `rate_limits`) e, ao estourar o limite, agenda a retomada automática da mesma sessão após o reset (launchd + `claude -p --resume`), parando antes de lançar mais subagentes. Inclui script stdlib com testes e guia de instalação dos hooks.

**Quando usar:** sessão longa, autônoma ou com subagentes em background; "vou dormir", "deixa rodando", "não quero que trave quando acabar o limite", "monitora os tokens", "a sessão foi compactada", "o limite estourou".

---

## plan-with-diffs

**Arquivo:** `skills/productivity/plan-with-diffs/pt-BR/SKILL.md`

**Descrição:** Antes de alterar qualquer coisa (código, prompt, configuração, documentação, infraestrutura), apresenta ao usuário um plano por item com o motivo, o mecanismo da mudança, o diff real gerado por ferramenta numa área isolada, o efeito esperado, o risco e como testar, e só aplica depois da aprovação explícita.

**Quando usar:** o usuário disser "me traga o plano com o diff", "mostra o que vai alterar antes", "quero ver o diff antes de aprovar", "como vai corrigir, o que vai fazer?", "só para eu ver que você não está alucinando", "/plan-with-diffs"; ou uma mudança aprovada em termos gerais ainda não foi mostrada em detalhe.

---

## delegate-to-cheaper-agents

**Arquivo:** `skills/productivity/delegate-to-cheaper-agents/pt-BR/SKILL.md`

**Descrição:** O agente orquestrador, que tem o contexto e já fechou as decisões, transforma o trabalho em especificações fechadas e lança um ou mais subagentes em paralelo com modelos mais baratos (Haiku, Sonnet) para executar a parte operacional e ferramental, e depois confere o resultado contra a especificação.

**Quando usar:** o usuário disser "manda um haiku fazer", "usa um modelo mais barato", "lança agentes baratos em paralelo", "o trabalho já está decidido, só executar", "você planeja e um agente executa", "/delegate-to-cheaper-agents"; ou quando o que resta é aplicar, rodar, gerar, copiar ou conferir algo já decidido.

---

## recall-directives

**Arquivo:** `skills/productivity/recall-directives/pt-BR/SKILL.md`

**Descrição:** Antes de executar a tarefa pedida, varre todo o histórico de prompts do usuário na conversa atual — inclusive trechos perdidos em compactações/sumarizações automáticas — para recuperar reclamações, diretivas de processo, vontades/objetivos e contexto de decisão que podem ter sido esquecidos, **relê as skills atualmente carregadas relevantes à tarefa** (mesma disciplina de "reler mesmo já tendo lido" da `agent-memory`, estendida a skills — elas também saem da janela visível, e o arquivo pode ter sido editado em disco depois de carregado), cruza com a memória do agente já existente e persiste o que faltar antes de prosseguir. **Agnóstica de harness:** `transcript-sources.md` traz pontos de partida para localizar o transcript completo em disco por ferramenta (Claude Code, Cursor, Copilot Chat), sempre como algo a verificar antes de confiar, com fallback explícito para trabalhar só com o contexto atual quando nada disso se aplica. Reativo (recupera o que se perdeu), em vez de proativo como `context-compaction` (previne a perda enquanto o contexto ainda está presente); usa o protocolo de leitura/escrita da skill de memória do projeto (`agent-memory` ou equivalente) em vez de reimplementá-lo.

**Quando usar:** a conversa é longa, já foi compactada/sumarizada, ou é continuação de uma sessão anterior; ou o usuário pedir "revise o histórico antes de continuar", "não perca o que eu já pedi", "você lembra do que eu falei antes?".

---

## context-compaction

**Arquivo:** `skills/productivity/context-compaction/pt-BR/SKILL.md`

**Descrição:** Disciplina para preservar contexto de alto valor em tarefas longas: compactar (densificar sem perda) em vez de sumarizar, externalizando o essencial num ledger em disco (`context-ledgers/`) que sobrevive à compactação automática do harness e é relido para re-ancorar. Traz portão de decisão, escape de falha e regra de privacidade (nenhum segredo no ledger). Assets: `LEDGER-FORMAT.md` (contrato: anti-padrões, duas zonas — valores exatos vs decisões load-bearing —, inventário, checkpoints incrementais, estrutura adaptativa, privacidade, verificação) e `compaction-strategies.md` (reduzir na ingestão, externalizar, re-ancorar, cadência). Base do checklist da `hallucination-guard`.

**Quando usar:** tarefa longa ou de muitas iterações; contexto crescendo ou detalhe escapando; antes de operações que enchem a janela; "compacte o contexto", "não perca o contexto", "o contexto está ficando grande".

---

## hallucination-guard

**Arquivo:** `skills/productivity/hallucination-guard/pt-BR/SKILL.md`

**Descrição:** Protocolo de verificação contínua para conversas longas: captura verbatim de cada prompt do usuário num checklist vivo (seções acrescentadas ao ledger da `context-compaction`), revalida cada artefato gravado contra as diretivas literais, marca proveniência do que não foi confirmado e usa subagente verificador independente antes de qualquer conteúdo virar verdade durável. Impede a bola de neve de alucinação (erro gravado e reusado como fato). Assets: `CHECKLIST-FORMAT.md`, `VERIFIER-PROMPT.md`, `provenance-marking.md`, `subagent-delegation.md`. Depende (hard) da `context-compaction`.

**Quando usar:** após compactação/sumarização do contexto, ao retomar sessão longa, antes de gravar nota/doc/diagrama/spec/memória; "você está alucinando", "confere o que você escreveu", "de onde você tirou isso?".

---

## study

**Arquivo:** `skills/productivity/study/pt-BR/SKILL.md`

**Descrição:** Investigação técnica profunda antes de implementar: lê todo o código e contexto relevante, mapeia o espaço do problema, identifica opções com trade-offs, forma uma opinião defendida e entrega achados estruturados. Nenhuma linha de código é escrita durante o `/study`.

**Quando usar:** o usuário pedir análise técnica profunda, comparação de abordagens, ou quiser entender o estado atual antes de decidir o que fazer.

**Nota:** `disable-model-invocation: true`.

---

## teach-to-build

**Arquivo:** `skills/productivity/teach-to-build/pt-BR/SKILL.md`

**Descrição:** Ensinar o usuário a construir um projeto do zero, criando tutoriais em prosa corrida na pasta `learn/` do repositório alvo. Agnóstica de linguagem. O agente ensina — não constrói.

**Quando usar:** o usuário pedir "me ensine a criar", "crie um tutorial", "quero aprender fazendo".

**Nota:** `disable-model-invocation: true`.

---

## open-pr

**Arquivo:** `skills/productivity/open-pr/pt-BR/SKILL.md`

**Descrição:** Abrir um Pull Request seguindo o modelo de descrição desta skill (seções obrigatórias + vínculo opcional com a task do rastreador) e o fluxo correto: branch publicada → descrição no modelo → criação via `gh` (ou `github-integration` se instalada). Inclui o asset `pr-description-model.md` com o template.

**Quando usar:** o usuário pedir "abrir um PR", "criar pull request", "abre o PR dessa branch", "manda pra review", ou ao finalizar uma feature e submetê-la.

**Nota:** `disable-model-invocation: true` — só quando explicitamente solicitado.

---

## think-then-organize

**Arquivo:** `skills/productivity/think-then-organize/pt-BR/SKILL.md`

**Descrição:** Skill **companheira do prompt de trabalho**: quando anexada ou citada no mesmo turno do pedido, obriga o agente a pensar e organizar exatamente todos os itens daquela mensagem **antes** de executar. Com `session-ticks` no mesmo prompt, recarrega o `SKILL.md` e o plano **a cada tick** (`with-session-ticks.md`). Não é recuperação de sessão compactada.

**Quando usar:** esta skill está no mesmo prompt que o trabalho; ou o usuário disser "pense e se organize", "se organize e faça direito", "/think-then-organize".

---

## session-recovery

**Arquivo:** `skills/productivity/session-recovery/pt-BR/SKILL.md`

**Descrição:** Recuperar o contexto e o estado de trabalho após interrupção por limite de tokens ou erro de sessão. Cobre a auditoria de contexto (diretivas, histórico), auditoria de ambiente (git, tasks, agentes, filesystem), sincronização do plano e retomada qualificada de subagentes com prompts detalhados. Integra com `subagent-orchestration` (monitoramento), `recall-directives` (recuperação de contexto compactado) e `agent-memory`.

**Quando usar:** o usuário disser "acabaram os tokens", "limite de uso", "sessão caiu", "recupere o que estava fazendo" ou houver evidência de trabalho interrompido.

---

## playwright-mcp

**Arquivo:** `skills/productivity/playwright-mcp/pt-BR/SKILL.md`

**Descrição:** Dona da instalação e configuração do Playwright MCP (`@playwright/mcp` 0.0.85) em macOS, Windows e Linux, com o navegador Chromium padrão do sistema (Brave, Chrome, Edge, Chromium). Cobre o modo extensão (navegador real logado, token guardado fora do repositório; wrapper de Chaveiro no macOS) e o **headless com dados logados**: cópia do perfil (`clone_profile.py`: backup SQLite dos cookies em modo somente leitura, níveis minimal/light/full, destino padrão seguro fora de git e de pastas sincronizadas, `ignoreDefaultArgs` por SO para não perder a chave dos cookies, `--profile-directory`), `storageState` exportado gravado direto em arquivo + `--isolated`, sessionStorage via `--init-script` (`make_init_script.py`) e CDP numa cópia. Registro por harness com `configure_mcp.py` (Claude Code com escopo local real, Cursor, VS Code, Codex, Gemini; executável amarrado ao navegador da cópia; `--output-dir` fora do projeto), `check_setup.py` por modo e `detect_browser.py` com listagem de perfis sem dados pessoais. Instalação completa por SO (Node 20+, deps de Linux, arm64, sandbox como root, Windows), diagnóstico de "abriu deslogado" (incl. Chrome + Google `confirmidentifier`), segurança e troubleshooting. Verificado ao vivo em macOS (Brave/Chrome/Edge) e Linux em Docker; Windows marcado como não verificado.

**Quando usar:** "configura o Playwright MCP", "instala o playwright mcp", "usa meu navegador logado", "headless logado", "headless com meus cookies", "exporta a sessão/cookies", "o MCP abriu deslogado", "Brave/Edge/Chrome com Playwright", "playwright mcp no Windows/Linux".

---

## google-forms

**Arquivo:** `skills/productivity/google-forms/pt-BR/SKILL.md`

**Descrição:** Cria, edita, publica, testa e revisa formulários do Google Forms operando o navegador Chromium padrão do usuário (Chrome, Edge, Brave e outros) já logado no Google, via Playwright MCP em modo extensão (sem automatizar login nem copiar cookies); se não estiver pronto, oferece instalar pela `playwright-mcp` e só oferece o navegador do harness se existir na sessão e o usuário aceitar. Depende da skill `playwright-mcp`, dona da instalação, do registro por harness, do token e do diagnóstico do MCP: o Passo 0 roda `scripts/check_setup.py`, um adaptador fino que localiza e executa o `check_setup.py` da `playwright-mcp` em modo extensão e acrescenta o que é do Forms (aviso de PyYAML, verificação final na lista de formulários; status próprios `playwright_mcp_missing` e `playwright_mcp_error`), e `setup.md` diz só o que o Forms exige do MCP e aponta os assets da `playwright-mcp`. Fluxo em fases com checklist: especificação YAML gravada direto (pergunta só a pasta, se não houver pista) e aprovada pelo dono (a escolha "construir já" vale como aprovação) (`FORM-SPEC.md`, 7 modelos em `templates/specs/`, `validate_spec.py` com 74 regras e `pending_owner` para decisões de LGPD), revisão de UX independente opcional do spec e do formulário real (o dono escolhe antes de construir) (`ux-review.md` com 77 itens e `UX-REVIEW-REPORT.md`), construção pela interface (`ui-operations.md`, regras do operador e receitas verificadas ao vivo) ou por Apps Script para formulários grandes (`spec_to_gs.py` gera o `build-form.gs`; exportação e limpeza em `.gs`), verificação item a item, respostas e distribuição (`responses.md`), testes e limpeza só do que a sessão criou (`testing-and-cleanup.md`) e **documento de entrega em PDF** para humanos (`DELIVERY-DOC.md`, modelo em `templates/delivery-doc/` com exemplo completo, `build_delivery_doc.py` que valida âncoras, links, imagens, conteúdo mínimo e citações sem link). Scripts stdlib com testes. `forms-api.md` e a regra de confirmar toda escrita adaptados da skill google-forms de byungkyu (ClawHub, MIT-0). Dependências hard: `generate-pdf-report` e `playwright-mcp`.

**Quando usar:** "cria um Google Forms", "monta um formulário de inscrição/pesquisa/feedback/quiz", "edita meu formulário", "publica o form", "pega as respostas do formulário", "revisa a UX desse form", "gera a documentação/manual do formulário", ou um link docs.google.com/forms.

---

## analytics-tagging-plan

**Arquivo:** `skills/productivity/analytics-tagging-plan/pt-BR/SKILL.md`

**Descrição:** Produz o documento de Analytics de uma aplicação web: plano de medição (objetivos, KPIs), jornadas com pontos de medição, plano de tagueamento GA4/GTM (dicionário de eventos e parâmetros, especificação de dataLayer), privacidade e consentimento e plano de QA das tags. Cada evento responde uma pergunta de negócio e tem dono, gatilho exato, critério de aceite e nenhum dado pessoal. Limites do GA4 citados da documentação oficial com data de acesso (`ga4-rules.md`); page_view manual em SPA e GTM (`spa-and-gtm.md`); PII e Consent Mode com o que não foi confirmado marcado (`privacy-and-consent.md`); taxonomia `verbo_objeto` (`event-design.md`); jornadas → tabela por etapa (`journeys-mapping.md`); QA com Tag Assistant/DebugView (`qa-plan.md`); `interview.md`; templates (plano, dicionário CSV, dataLayer) e exemplo genérico de cadastro em etapas; `scripts/lint_event_dictionary.py` (limites, snake_case, nomes reservados, PII, duplicatas) com testes. Não implementa tag nem analisa relatórios.

**Quando usar:** o usuário pedir "plano de tagueamento", "documento de GA", "tagging plan", "plano de medição", "eventos do GA4", "dataLayer", "jornadas para analytics", "o que medir no GA", "especificação de eventos para o GTM", "revisar o tagueamento" ou "plano de QA das tags".

---

## generate-pdf-report

**Arquivo:** `skills/productivity/generate-pdf-report/pt-BR/SKILL.md`

**Descrição:** Gera PDFs bem estilizados (relatórios, comparativos, tabelas) a partir de um HTML autocontido com CSS de impressão, renderizado via Chrome/Chromium headless (`--print-to-pdf`) — sem depender de `weasyprint`/`wkhtmltopdf`/`pandoc`, que costumam faltar ou quebrar por lib nativa ausente. Renderiza e valida via `scripts/html_to_pdf.py` (detecta o Chrome em macOS/Linux/Windows, override por `CHROME_PATH`, confere o PDF gerado e conta páginas) e exige revisão visual do resultado. `PDF-STYLE-GUIDE.md` traz o contrato de estilo padrão: `@page`, cabeçalho de tabela escuro e repetido entre páginas, zebra, paginação sem linha partida, numeração, badges de status com ícone textual, legenda e rodapé de proveniência.

**Quando usar:** o usuário pedir "gera um PDF", "cria um PDF com essas tabelas", "exporta isso em PDF", "quero um relatório em PDF", ou quando o output final no chat precisar virar arquivo para compartilhar/imprimir.

---

## interactive-prototype

**Arquivo:** `skills/productivity/interactive-prototype/pt-BR/SKILL.md`

**Descrição:** Processo de produto completo para criar e evoluir protótipos navegáveis em HTML/CSS/JS, com técnicas de engenharia: **scaffold completo de repositório novo** (`scripts/scaffold.py` + `templates/`: shell, estilos em camadas, roteador/FLOWS, badge/changelog, botão Demo, README, design system, launch.json, `.gitignore`; `group-preflight.py` confere repositório pronto e acesso de push antes de ligar o modo grupo), estrutura dividida em arquivos + `build.py` para arquivo único (`dist/` ignorado no git), hot reload sem `package.json`, workflow de commit aprovado (versão semver e changelog só numerados na aprovação; entrada `Pendente` como espelho do worktree), previews compartilháveis e artefatos com versão no nome. Inclui direção estética distintiva (evita os "defaults de IA"; adaptada de anthropics/skills), exploração de 2-3 direções contrastantes antes de fixar o plano, design system extraído da referência real como fonte de verdade, fundamentos de UX/UI (heurísticas, leis de UX, Gestalt, estados, formulários, responsividade mobile-first, WCAG 2.2 AA, acabamento visual), portão de entrega `UX-REVIEW.md`, documentação de jornadas de usuário e compilação das jornadas em PDF com sumário (`journeys-to-pdf.py`, personas configuráveis) e **modo trabalho em grupo** opcional (`group-mode.md` e a família `group-*.md`, ligado por `prototype.config.json` v2) com camadas oficial/beta/rascunho/preview (beta ⊇ oficial; versões `vX.Y.Z` e `vX.Y.Z-beta.N`), conversa em vocabulário de produto para quem não é técnico, identidade verificada por camadas automáticas e auto-registro com aprovação por promoter (rollback e reintegração por janela de commits, sem reescrever histórico), compartilhamento por padrão com o time ("salvar só para mim" como exceção), promoção para o cliente com relatório "irá também ao cliente", correção urgente e desfazer por nova versão, artefatos registrados por camada (com alerta visível quando faltar permissão de edição), conflitos de produto decididos via `grill-me`, **componentização** (todo elemento reutilizável vira componente com contrato, catálogo e regras de negócio em `docs/`, `AGENTS.md`/`CLAUDE.md` enxutos) e **ciclo de vida da skill** (`version`, `skill-status.py` e `migrate.py` com plano e uma aprovação; `MIGRATIONS.md`), com scripts determinísticos de envelope JSON (`group-preflight`, `identity-check`, `group-share`, `group-promote`, `member-vetting`, `conflict-decisions`, `artifacts`, `config-validate`, `component-scan`, `group-setup`) e `checklists.md` por etapa. Inclui **recados do time** opcionais (`group-comms.md`, desligados por padrão): branch órfã `comms` com um arquivo JSON imutável por evento, `comms-setup/send/inbox/ack`, aviso por camadas — Passo 0, hook do Claude Code (`comms-hook.py`, só contagem), rotina periódica e vigia local macOS/Linux/Windows (`comms-watch.py`) — com o recado sempre tratado como dado, nunca como instrução. **Inteligência de design:** `design-md-standard.md` (DESIGN.md do repositório awesome-design-md como padrão de referência, sempre buscado na hora, com URL e data) e `design-research.md` (pesquisa na web com fontes de tipos diferentes, 2-3 direções com evidência e recomendação quando o usuário está indeciso ou sem referência). Dependências hard: `grill-me` e `hallucination-guard` (recarregadas no Passo 0). O `SKILL.md` é um roteador; o detalhe vive nos assets.

**Quando usar:** criar/editar/redesenhar tela, fluxo, landing page ou dashboard; "criar protótipo novo", "repositório do protótipo", "protótipo navegável", "design de UI", "direção visual", "isso parece genérico/feito por IA", "comparar direções de design", "design system", "subir o protótipo", "versionar/commitar o protótipo", "jornadas de usuário", "PDF das jornadas", "revisão de UX", "isso está responsivo?", "modo grupo/trabalho em grupo no protótipo", "versão beta", "publicar para o cliente", "preview para comparar".

---

## interactive-explainer

**Arquivo:** `skills/productivity/interactive-explainer/pt-BR/SKILL.md`

**Descrição:** Cria explicadores visuais interativos em um único HTML autossuficiente (sem rede nem biblioteca) que mostram como um processo, recurso ou sistema funciona: boards de etapas, canvas de nós e setas com auto-layout e roteamento medido, matrizes papel × etapa com dica, cartões de papel com amostras reais e verificação viva ("devolvido" → "passa"), catálogo de fichas com chips navegáveis, tema claro/escuro, teclado e URL com âncora. Traz um motor por dados (`templates/explainer-template.html` + JSON validado por `scripts/validate-explainer.py`, gerado por `build-explainer.py` e conferido por `render-check.py` em Chrome headless nas larguras 1440/768/375, com autoteste de geometria das setas e capturas), 15 `snippets/` de outros formatos (raias, máquina de estados, sequência, árvore de decisão, antes/depois, camadas, fluxo animado, mapa de calor, anatomia, "e se…", hierarquia, funil, jornada, simulador, linha do tempo) e guias completos (escolha do visual, anatomia, canvas, técnicas de seta, vocabulário visual, interações, divulgação progressiva, mostre-não-descreva, tokens, escrita, acessibilidade, verificação, armadilhas, exemplo de ponta a ponta). Estrutura livre (sem tipos de peça nem campos obrigatórios além do mínimo; blocos `sample` e `embed` para compor formatos). Defesas contra desenho inventado: `source` em nó e aresta (`--require-source`), hipótese visível (`status: "hipotese"`), conferência do arquivo e do trecho citados (`--source-root`, `quote`) e verificador independente (`source-packet.py`).

**Quando usar:** o usuário pedir "explica visualmente", "faz um explicador interativo", "monta um board/canvas com setas", "diagrama clicável", "mostra como esse recurso funciona", "artefato HTML que explica o fluxo", "jornada clicável", ou quando um texto longo sobre funcionamento ficaria melhor como algo que se explora. Não substitui diagrama formal estático (`bpmn-flow-diagrams`, `c4-diagrams`, `architecture-diagrams`) nem protótipo navegável de produto (`interactive-prototype`).

---

# Knowledge

Skills que leem/mantêm conhecimento persistente: template de Knowledge Base compartilhada (gera skill custom), disciplina operacional de cofre de notas e memória do agente sobre o desenvolvedor.

---

## knowledge-base

**Arquivo:** `skills/knowledge/knowledge-base/pt-BR/SKILL.md` (também disponível em `en-US`)

**Descrição:** Template e bootstrap para criar uma skill **custom** de Knowledge Base compartilhada. Na primeira execução: detecta ausência de custom, cria via `write-a-skill`, desinstala o template do projeto (`ai-dev-kit skills uninstall --skills knowledge/knowledge-base`), instala a custom (`ai-dev-kit skills install --skills custom/<nome>`), e passa a usá-la. Inclui incremento contínuo da KB só com autorização explícita e portão de segurança (sem secrets/PII/paths pessoais). Distingue KB do time de `agent-memory` / `memory`.

**Quando usar:** criar/montar KB ou skill de KB; bootstrap; atualizar a KB; ou quando ainda não existir skill custom de KB.

---

## knowledge-vault

**Arquivo:** `skills/knowledge/knowledge-vault/pt-BR/SKILL.md`

**Descrição:** Organiza e mantém um cofre de notas Markdown estilo Obsidian (wikilinks, tags, frontmatter) sobre produtos/projetos, software, empresas, reuniões e outras entidades de conhecimento — taxonomia de pastas por tipo de entidade, disciplina de nota (um conceito por arquivo, fonte verificada, sem inferir dado não confirmado), tags/wikilinks como grafo de conhecimento, protocolo de migração de material externo (`migration.md`), processamento de transcrição de reunião em prosa narrativa (`meeting-notes.md`), referência de sintaxe Markdown/Obsidian (`markdown-syntax.md`) e portão de confidencialidade (`confidentiality-gate.md`). Genérica e reutilizável em qualquer cofre — pessoal ou de time; minerada da skill pessoal `cofre-obsidian-alexandre`, generalizada por padrão. Distinta de `knowledge-base` (bootstrap de KB compartilhada de time) e de `agent-memory` (memória do agente sobre o dev).

**Quando usar:** criar, organizar ou expandir uma base de conhecimento em Markdown/Obsidian sobre produtos, projetos, software, empresas ou reuniões; "cria uma nota sobre X", "organiza isso no meu cofre", "monta a estrutura de pastas da minha KB", "migra esse material pra minha base de notas"; ou processar uma transcrição de reunião para virar nota.

---

## agent-memory

**Arquivo:** `skills/knowledge/agent-memory/pt-BR/SKILL.md` (também disponível em `en-US`)

**Descrição:** Manter a memória de longo prazo do agente sobre um dev e seu trabalho em um repositório de conhecimento qualquer — instruções duráveis, correções, preferências, fatos de projeto, decisões, referências técnicas e registros de sessões de chat, organizados em árvore de arquivos Markdown pequenos com `INDEX.md` por pasta e roteador raiz (`MEMORY.md`). Cobre o protocolo completo de leitura (todo turno, começando por `agent-conduct/`), busca, escrita (frontmatter mínimo, sem duplicação, promoção summary → detailed) e consolidação. Resolve a raiz da memória genericamente (pergunta ao dev se não estiver definida no ambiente), nunca assume path fixo. Distinta da Knowledge Base compartilhada: esta memória é do agente sobre um dev; fatos que servem ao time inteiro vão para a skill custom de KB gerada a partir do template `knowledge-base`.

**Quando usar:** no início de toda iteração (carregar conduta e entradas relevantes) e sempre que aprender algo durável; o usuário disser "lembre disso", "salve na sua memória", "consulte sua memória", "configure a memória do agente", "o que você sabe sobre X".

---

# Agentes disponíveis

Agentes são papéis especializados com system prompt próprio que carregam um conjunto de skills.

---

## code-reviewer

**Arquivo:** `agents/code-reviewer.md`

**Skills que usa:** `code-review`

**Descrição:** Revisor sênior de código. Revisa um diff/PR e retorna achados priorizados e acionáveis. Produz review como draft — nunca auto-submete.

**Quando usar:** uma mudança está pronta para revisão e você quer uma review pendente estruturada com comentários inline ancorados em linhas reais.

---

# Convenções críticas

- **Idioma das skills:** cada skill vive em sua subpasta de locale — `pt-BR/` para conteúdo em português, `en-US/` para inglês. Skills custom locais podem ser flat (sem subpasta). Código, identificadores e commits permanecem em inglês.
- **Estrutura locale-aware:** `skills/<bucket>/<nome>/pt-BR/SKILL.md` — nunca `SKILL.md` na raiz da skill para skills oficiais.
- **Assets co-localizados:** assets ficam na mesma subpasta de locale do `SKILL.md` que os referencia.
- **Locale padrão do dev:** configurado via `ai-dev-kit config set-locale <locale>`. Default: `pt-BR`.
- **Referências a projetos:** sempre por URL do GitHub (`org/<repo>`), nunca por caminho local.
- **Commits:** Conventional Commits em inglês (`feat:`, `fix:`, `docs:`, `chore:`…).
- **Skills pequenas:** `SKILL.md` sob ~200 linhas (teto, não meta). Acima disso, o arquivo vira um router e o detalhe vai para assets.
- **Assets lazily:** criar arquivo de asset só quando houver conteúdo real a escrever.
- **Registrar skills novas:** registrar no `AGENTS.md`, no `README.md` do bucket e no `README.md` raiz.

# NÃO mexer

- `.git/` — nunca editar diretamente.
- `PROGRESS.md` — checklist vivo do bootstrap; atualizar só ao concluir etapas documentadas nele.
