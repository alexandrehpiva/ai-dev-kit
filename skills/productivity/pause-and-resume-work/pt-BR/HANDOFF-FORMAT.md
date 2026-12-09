# Formato do handoff de pausa

Um arquivo por agente. Escreva para quem não viu nada da conversa. Sem segredos (tokens, senhas, chaves, cookies) e sem colar dados pessoais.

<handoff-template>
# Handoff — <papel do agente>

1. **Estado encontrado**: situação do trabalho ao receber a pausa (uma ou duas frases).
2. **Feito e commitado**: lista de itens com o hash de cada commit.
3. **O que falta**: itens restantes, em ordem.
4. **Arquivos em edição, não commitados**: caminho, o que está incompleto, como terminar. "Nenhum" se limpo.
5. **Resultado do último teste**: comando exato, saída resumida, data e hora; "não rodado" se for o caso.
6. **Pendências de revisor**: apontamentos abertos e o arquivo/linha de cada um.
7. **Armadilhas descobertas**: o que parecia certo e não era, comandos que falham, dependências escondidas.
8. **Próximo passo exato**: a primeira ação concreta de quem retomar (comando ou arquivo e mudança).
9. **Worktree, branch e último hash**: onde o trabalho está e em que ponto.
10. **Subagentes e seus handoffs**: nome, papel, caminho do handoff de cada um (ou "nenhum").
11. **Limites e proibições originais**: o que este agente não podia fazer (ex.: sem push, sem deploy, arquivos que não tocar).
</handoff-template>

## Bom e ruim

- Bom: "Falta validar o campo de data no formulário; arquivo `form.ts` linha ~80 tem o `if` aberto; próximo passo: fechar o `if` e rodar `npm test form`."
- Ruim: "Estava ajustando o formulário, falta pouco."
