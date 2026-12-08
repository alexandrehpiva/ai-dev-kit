# REPO-CLAUDE-MD — Modelo do `CLAUDE.md` do repositório

Contrato do arquivo de instruções para agentes que a skill cria **dentro do repositório entregue**. Em repositório que já usa `AGENTS.md`, escreva o conteúdo ali e deixe o `CLAUDE.md` apontando para ele (ou o contrário), sem duplicar.

## Princípios

- **Curto e operacional.** É lido a cada sessão; cada linha precisa mudar o que o agente faz. Prosa informativa vira `docs/`.
- **Comandos reais, testados.** Nada de comando que você não rodou neste repositório.
- **Aponta, não copia.** Decisões ficam em `docs/adr/`, comportamento em `docs/specs/`; o `CLAUDE.md` diz onde.
- **Atualizado na mesma fatia que muda o fato.** Mudou o comando, a estrutura ou a convenção: o arquivo muda no mesmo commit.
- **Sem segredo, sem dado pessoal, sem caminho de máquina.**

## Modelo

<claude-md-template>

```markdown
# <nome do projeto>

<Uma frase: o que o sistema faz e para quem.>

## Comandos

| Tarefa | Comando |
|---|---|
| Instalar dependências e hooks | `<comando>` |
| Rodar em desenvolvimento | `<comando>` |
| Lint e formatação (verificar / corrigir) | `<comando>` / `<comando>` |
| Typecheck | `<comando>` |
| Testes (tudo / um arquivo) | `<comando>` / `<comando>` |
| Build | `<comando>` |

## Arquitetura

<Padrão em duas ou três linhas (ex.: camadas com regra de dependência para dentro) e a árvore de pastas de primeiro nível com o papel de cada uma.>
Regra de dependência: <quem pode importar quem>. Imposta por: <ferramenta>.
Decisões: `docs/adr/`. Visão de blocos: `docs/architecture.md`.

## Convenções

- Commits: Conventional Commits em inglês, um assunto por commit, escopo substantivo, corpo explica o porquê. Os hooks validam.
- Nomes: identificadores, arquivos e pastas em inglês; textos para pessoas em <língua do projeto>; sem string repetida (use enumerador ou constante).
- Testes: Given-When-Then; um teste por critério de aceite; local: <pasta>.
- Specs: toda feature tem `docs/specs/<slug>.md` com critérios de aceite; atualize-a junto com o código.

## Regras para agentes

- Rode `<comando de checagem>` antes de commitar; não use `--no-verify`.
- Não adicione dependência sem registrar o motivo no commit; não edite arquivos gerados nem o lockfile à mão.
- Não commite segredo; configuração vem do ambiente (`.env.example` lista as chaves).
- Antes de mudar contrato público (API, schema, evento), leia `docs/adr/` e a spec da feature.
- <Outras armadilhas deste projeto: porta ocupada, serviço local necessário, ordem de migração.>

## Onde está o quê

- Requisitos e critérios: `docs/specs/`
- Decisões de arquitetura: `docs/adr/`
- Como contribuir: `README.md`
```

</claude-md-template>

## Verificação

- [ ] Cada comando do quadro foi executado no repositório e funciona num clone limpo
- [ ] Nenhum trecho repete o `README` ou uma ADR; só aponta
- [ ] Menos de ~100 linhas; se passou, mova detalhe para `docs/`
