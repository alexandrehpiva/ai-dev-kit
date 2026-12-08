# worktrees-and-merge — Um worktree por subagente e o merge orquestrado

## Diagnóstico do modo de falha

- **Dois agentes no mesmo diretório:** um sobrescreve o arquivo do outro, o `git status` mistura trabalhos e o commit leva o que não era seu.
- **Trabalhar no checkout principal.** Ele pode ter alterações não commitadas de outro trabalho; trocar de branch, `reset`, `checkout .` ou `stash` ali destrói o que não é seu.
- **Merge às cegas.** Fatias entram na ordem em que terminaram, o conflito é resolvido com "ficar com o meu" e a suíte só roda no fim, quando já ninguém sabe qual merge quebrou.
- **Sobra.** Worktrees e branches esquecidos acumulam e confundem a próxima sessão.

## Regra central

**Cada subagente trabalha numa cópia isolada do mesmo repositório (worktree), numa branch própria, só nos arquivos que possui; o Tech Lead integra uma fatia por vez, com a suíte verde a cada merge.**

## Nomes

- **Branch de integração:** `feat/<slug>/integration`, criada a partir da branch padrão. Nela entram a base serial e, depois, as fatias.
- **Branch de fatia:** `feat/<slug>/<fatia>`, criada a partir da integração **depois** da base commitada.
- Evite `feat/<slug>` e `feat/<slug>/<fatia>` ao mesmo tempo: o git não aceita uma branch ser prefixo de diretório de outra.
- **Pasta do worktree:** fora da árvore do repositório, por exemplo irmã dele: `<pasta-pai>/<repo>-wt/<fatia>`. Dentro da árvore, ferramentas de busca, lint e teste enxergam as cópias como código.
- Use o `slug` e a `fatia` em kebab-case, em inglês.

## Preparar (Tech Lead)

```bash
# 1. Base: worktree de integração a partir da branch padrão
git -C <repo> worktree add <pasta-pai>/<repo>-wt/integration -b feat/<slug>/integration <branch-padrao>
# ... Fase 3 (base serial) acontece e é commitada ali ...

# 2. Um worktree por fatia, a partir da integração já com a base
git -C <repo> worktree add <pasta-pai>/<repo>-wt/<fatia> -b feat/<slug>/<fatia> feat/<slug>/integration

# 3. Conferir
git -C <repo> worktree list
```

Se o repositório é novo e ainda sem commits, faça o commit inicial na branch padrão (a base serial) antes de criar worktrees. Em repositório com alterações pendentes de outro trabalho, **nunca** edite, faça stage ou troque de branch no checkout principal: tudo acontece nos worktrees.

Para cada worktree:

- Instale as dependências **nele** (cada worktree tem a sua árvore de arquivos; o hook de commit depende das ferramentas instaladas ali). Se o hook falhar por ferramenta ausente, instale; nunca use `--no-verify`.
- Isole recursos: porta, banco local, pasta de dados e arquivos temporários próprios por worktree (variável de ambiente ou arquivo de configuração local não versionado).
- Anote no ledger: fatia, caminho, branch, dono, modelo, base (hash da integração).

## Regras para o subagente (entram no briefing)

1. Trabalhe **somente** no seu worktree e na sua branch; não entre no worktree de outro nem no checkout principal.
2. Edite **somente** os arquivos que possui (mapa de posse). Precisa de mudança em arquivo compartilhado ou em contrato? Pare e peça ao Tech Lead, com o motivo.
3. **Nunca** `git stash` (a pilha é compartilhada entre os worktrees do mesmo repositório), `git reset --hard` fora do seu trabalho, `git push`, `--no-verify`, nem reescrita de histórico de branch alheia.
4. Commits pequenos, por unidade lógica, em Conventional Commits, com o porquê no corpo; teste e código da mesma unidade podem ir juntos, mas mudanças de assuntos distintos, não. Cada commit deixa lint e testes verdes.
5. Antes de reportar pronto: atualize sobre a integração (`git rebase feat/<slug>/integration`), rode lint, typecheck e testes da fatia e do conjunto, e reporte caminho, branch, último hash e a saída dos comandos.
6. Corrija os achados da revisão com **novos commits** claros, ou, se o Tech Lead pedir, reorganize o histórico da própria branch antes da integração.

## Integrar (Tech Lead)

Na ordem do grafo de dependência (a fatia da qual outras dependem primeiro; a mais arriscada cedo, para o conflito aparecer cedo), **uma fatia por vez**, depois da revisão aprovada (`review-loop.md`):

```bash
cd <pasta-pai>/<repo>-wt/integration
git merge --no-ff --no-commit feat/<slug>/<fatia>
# rodar lint, typecheck e a suíte completa
git commit    # mensagem em Conventional Commits, ex.: feat(<escopo>): integrate <fatia> slice (AC-1, AC-2)
# se a suíte falhar e a correção não for trivial:  git merge --abort
```

- **Gate a cada merge.** A integração só avança com lint, typecheck e testes verdes; a saída fica no ledger. Se falhar, `git merge --abort` (ou corrija à frente com um commit explicado) e devolva à fatia com o diagnóstico.
- **Conflito textual:** entenda a intenção das duas pontas pela spec e pelos commits, e resolva à mão; "ficar com o meu" ou "com o dele" por atacado é proibido. Conflito em arquivo compartilhado é seu por definição.
- **Conflito semântico** (compilam, mas o comportamento colide): devolva ao autor da fatia com a nova base e o critério violado; não remende no merge.
- **Fatias seguintes** atualizam sobre a integração (`git rebase feat/<slug>/integration`) antes da sua vez.
- Se a convenção do repositório for histórico linear ou squash, siga-a **sem perder** a divisão em commits por feature (um squash por fatia é aceitável; um squash de tudo, não).
- Depois do último merge, rode tudo de novo (lint, typecheck, testes, build), do zero num clone limpo se possível.

## Limpar (Tech Lead, depois da integração e da aprovação do dono, se pedida)

```bash
git -C <repo> worktree remove <pasta-pai>/<repo>-wt/<fatia>
# -d só aceita branch já contida na branch ATUAL: rode-o a partir do worktree de integração
git -C <pasta-pai>/<repo>-wt/integration branch -d feat/<slug>/<fatia>   # não use -D sem o dono
git -C <repo> worktree prune
git -C <repo> worktree list                     # só o checkout principal (e a integração, se for mantida)
```

Mantenha a branch de integração para o dono revisar, abrir o PR ou integrar; `push`, PR e merge na branch padrão só por pedido dele. Branch e worktree de fatia **não** integrada ficam e são listados no relatório.

## Checklist

- [ ] Nenhuma edição, stage ou troca de branch no checkout principal
- [ ] Um worktree e uma branch por fatia, fora da árvore do repositório, com dependências e recursos isolados
- [ ] Arquivos compartilhados só alterados por mim
- [ ] Cada merge com gate verde registrado; conflitos resolvidos com entendimento, não por atacado
- [ ] Limpeza feita ou sobras listadas
