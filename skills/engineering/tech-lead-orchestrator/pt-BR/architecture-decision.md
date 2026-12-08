# architecture-decision — Decidir stack, camadas e estrutura de pastas

## Diagnóstico do modo de falha

Dois vícios opostos. O primeiro é **não decidir**: cada subagente escolhe a própria estrutura, e a integração junta três arquiteturas. O segundo é **decidir por moda ou por inércia**: aplica hexagonal com portas e casos de uso a um CRUD fino, ou joga tudo em `controllers/` e `utils/` num domínio com regra rica. A decisão certa é proporcional ao problema, escrita antes da divisão do trabalho e conferida contra a régua de `service-code-review`.

## Regra central

**Decida antes de paralelizar, registre o porquê, e prefira o desenho mais simples que preserva as garantias que o requisito exige.** Estrutura é contrato entre as fatias: sem ela, não há posse de arquivos nem merge previsível.

## Procedimento

1. **Repositório existente: o desenho dele vale.** Leia a estrutura, as instruções de agente, os ADRs e o histórico. Nomeie o padrão em uso (camadas, hexagonal, vertical slice, por feature…) e siga-o. Proponha mudança de padrão ao dono como item separado; não a embuta na feature (`failure-escapes.md`).
2. **Repositório novo: leia a régua antes de escolher.** Invoque `service-code-review` e leia os guias de `stacks/architecture/` (`backend-architecture-patterns.md`, `frontend-architecture.md`) e o guia de linguagem, framework e banco da stack escolhida; eles registram o consenso atual e como as convenções mudam entre versões. Se a skill não estiver disponível, pesquise a documentação oficial da versão que vai usar e declare isso na ADR.
3. **Levante as forças do problema** (do refinamento): complexidade das regras de negócio, tamanho do time (hoje e esperado), integrações, requisitos de desempenho, segurança e auditoria, vida útil, onde vai rodar.
4. **Compare pelo menos duas opções reais** para cada decisão estrutural (padrão de camadas, monólito modular ou serviços, tipo de banco, organização do frontend, estratégia de renderização). Para cada uma: o que ganha, o que custa, o que fica difícil de mudar depois.
5. **Escolha por proporção.** Os guias dão a tabela situação × escolha defensável. O que vale em qualquer caso: **regra de dependência** (regra de negócio não importa banco, framework web nem fila; implementações ficam na borda e entram por injeção), monólito modular antes de serviços distribuídos (extraia com motivo concreto), simplicidade proporcional ao domínio (fatia simples e fatia rica podem coexistir no mesmo serviço).
6. **Imponha o que decidiu com ferramenta, não com texto.** Regra de camada vira lint de fronteira ou teste de arquitetura quando a stack tem (guias de `stacks/` listam as ferramentas); sem isso, a regra é esquecida na primeira fatia pressionada.
7. **Desenhe as fronteiras entre as fatias:** módulos, contratos (interfaces, tipos, schema da API, eventos), pontos de composição. Os contratos são escritos na base serial (Fase 3) e **congelados**: mudar um contrato é decisão sua, com aviso a todas as fatias afetadas.
8. **Registre.** Decisão difícil de reverter, surpreendente sem contexto e resultado de trade-off real vira ADR (Nygard: contexto, decisão, consequências), em `docs/adr/NNNN-<slug>.md` ou onde o repositório já guarda; use `architecture-docs` quando instalada. Decisão pequena fica na spec ou no `CLAUDE.md` do repositório.
9. **Decisão grande e dúvida real: segunda opinião.** Quando a escolha é cara de reverter (modelo de dados, fronteira de serviço, autenticação, multi-tenant), peça a um subagente de modelo forte uma análise independente das opções, com o briefing completo, e confira o argumento dele contra a régua antes de adotar. Se só o dono pode resolver (custo, prazo, política da empresa), leve a decisão a ele com sua recomendação (`owner-questions.md`).

## Estrutura de pastas: decida estas perguntas e escreva as respostas

- Organização por **feature/domínio** ou por tipo técnico? (por feature degrada menos ao crescer; por tipo só em app pequeno)
- Onde ficam regra de negócio, acesso a dados, borda HTTP/CLI, configuração e ponto de composição?
- Onde ficam testes (junto do código ou em `tests/` espelhando a estrutura) e dados de teste?
- Onde ficam `docs/` (arquitetura, ADR, specs), scripts e configuração de ferramentas?
- Qual a regra de import entre módulos (quem pode importar quem), e qual ferramenta a impõe?

<exemplo-de-estrutura>

Ilustração stack-agnóstica de serviço com regra rica; adapte aos nomes e idioma do projeto:

```
<repo>/
  src/
    <feature-a>/          # uma pasta por feature/domínio
      domain/             # regra de negócio pura, sem I/O
      application/        # casos de uso; orquestra domínio e portas
      infrastructure/     # banco, filas, clientes externos (implementam as portas)
      interface/          # HTTP/CLI/eventos de entrada, validação de borda
    shared/               # só o que ≥2 features usam de fato
    main/                 # ponto de composição (injeção de dependências, config)
  tests/                  # espelha src/; unit, integration, e2e
  docs/
    architecture.md       # visão de blocos e regra de dependência
    adr/                  # decisões
    specs/                # uma spec por feature
  scripts/                # tarefas repetíveis (setup, seed, check)
  README.md  CLAUDE.md  CHANGELOG.md  .gitignore  .editorconfig  .env.example
```

Para um CRUD fino, colapse `domain/application/infrastructure` em uma camada simples por feature; a estrutura acima é para quando a regra justifica.

</exemplo-de-estrutura>

## Checklist de saída

- [ ] Padrão nomeado e justificado contra as forças do problema, com alternativa descartada e por quê
- [ ] Regra de dependência escrita e imposta por ferramenta (ou a ausência dela declarada como risco)
- [ ] Contratos entre fatias definidos e congelados
- [ ] ADR gravada para decisões difíceis de reverter; o resto na spec ou no `CLAUDE.md`
- [ ] Decisão não técnica ou de alto impacto levada ao dono, não decidida em silêncio
