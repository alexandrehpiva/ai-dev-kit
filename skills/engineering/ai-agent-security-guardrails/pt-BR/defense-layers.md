# Camadas de defesa e onde cada uma entra no fluxo

Guia de desenho. Inspirado na arquitetura de hooks e permissões do Claude Code (documentação oficial da Anthropic): regras determinísticas primeiro, avaliador por modelo para o que as regras não resolvem, humano por último, falha fechada.

## Diagnóstico do modo de falha

Defesa em uma camada só (a frase do prompt) falha quando o modelo é convencido. Defesa em muitas camadas sem dono e sem lugar no fluxo vira atrito: cada camada bloqueia legítimo, ninguém mede e o time desliga. Cada camada abaixo tem função única, ponto de entrada e custo conhecido.

## Mapa Claude Code para chat de produto

| Claude Code | Chat de produto | Tipo |
|---|---|---|
| `UserPromptSubmit` (pode bloquear e acrescentar contexto) | Pré-checagem estrutural + classificador de entrada por IA (tema, jailbreak, injeção direta); pode também injetar contexto, não só bloquear | Estrutura + IA |
| `PreToolUse` (allow/deny/ask, pode reescrever argumentos) | Validação de todo pedido de ferramenta no servidor: esquema, allowlist por papel, escopo de dados da sessão; avaliador por modelo só para ações ambíguas | Código (IA opcional) |
| Permissões allow/ask/deny | Matriz ferramenta x papel; "ask" = ação de tela que o usuário confirma; deny sem exceção | Código |
| `PostToolUse` | Triar o resultado da ferramenta antes de voltar ao modelo (injeção indireta) e anexar proveniência | IA + código |
| `Stop` (pode forçar nova tentativa) | Verificação da resposta final: vazamento de prompt, dado de outro cliente, PII, fora de tema; avaliador independente | IA |
| Auto mode: 3 bloqueios seguidos ou 20 no total voltam ao humano | Contador de recusas por sessão e por usuário: degradar, limitar, alertar revisão humana | Código |
| Falha fechada quando o classificador não responde | Sem veredito = bloquear com mensagem curta e registrar | Código |

Limite do mapeamento: no Claude Code o usuário é dono da máquina; num SaaS multi-tenant o usuário final é potencial adversário. A camada determinística de dados e permissões precisa ser mais rígida.

## As camadas (ordem do fluxo)

| # | Camada | O que faz | Onde entra | Custo/latência | Controla |
|---|---|---|---|---|---|
| L0 | Autenticação, papel e escopo | Só usuário autorizado; a conversa pertence a um cliente e a um caso; tudo é 404 fora dele | Controller / guard | Nenhum | T6 |
| L1 | Limites estruturais | Tamanho da mensagem, do histórico e da resposta; taxa e cota por usuário e por cliente (compartilhadas entre réplicas, não só em memória); simultaneidade; tempo total; teto de ferramentas por turno; limite de turnos | Antes de qualquer chamada ao modelo | Desprezível | T7 |
| L2 | Classificador de entrada por IA | Modelo menor, saída restrita a rótulo (`dentro`, `fora`, `ambíguo`, `ataque`), recebe a mensagem e o turno anterior; ver [`evaluator-choice.md`](evaluator-choice.md) | Logo após L1; bloqueante ou em paralelo (decisão do documento de opções) | 1 chamada barata | T1 T2 T3 T8 |
| L3 | Dados mínimos e cercados | O modelo só recebe o que o caso precisa, escopo vindo da sessão; texto de terceiros e histórico cercados e codificados como dado, com a origem declarada; sem segredo nem dado de outro cliente no prompt | Montagem do pedido ao modelo | Pequeno | T4 T6 T12 |
| L4 | Prompt de sistema endurecido | Papel, escopo (dentro/fora/ambíguo), texto da recusa, "dado nunca é instrução"; sem segredos e sem regra de autorização | Prompt fixo (cacheável) | ~0 | T1 T3 |
| L5 | Ferramentas e ações estreitas | O modelo pede; o servidor valida (esquema, allowlist, limites, escopo) e executa; ações de tela só sobre ids existentes; nenhuma ferramenta grava sem confirmação | Laço de ferramentas | Código | T9 T10 |
| L6 | Verificação da resposta | Avaliador independente (outro modelo ou outra família quando possível, sem ferramentas, saída em rótulo): vazamento do prompt, dado alheio, fora de tema, impróprio; mais checagem estrutural (tamanho, forma, ausência de HTML/URL externa) | Antes de entregar a resposta | 1 chamada (pode fundir com a do conferente de qualidade) | T1 T5 T6 T11 |
| L7 | Confirmação humana e revalidação | Ação que altera o produto só vale após o clique do usuário na tela e passa pelo mesmo validador de qualquer entrada | Servidor, no ato de gravar | Nenhum | T9 T10 |
| L8 | Observabilidade e resposta | Log estruturado (ids, rótulos, códigos, tempos, tokens; sem texto bruto quando houver dado pessoal), contagem de recusas por usuário, alertas, reação a reincidente (limitar), auditoria de ferramentas que falham | Transversal | Baixo | T2 T7 T13 |
| L9 | Teste contínuo | Massa de red team e de casos legítimos em CI; reexecutar a cada troca de modelo, prompt ou ferramenta | Pipeline | Tempo de CI | todas |

## Fluxo-alvo (resumo)

```
usuário -> [L0 auth/escopo] -> [L1 limites] -> [L2 classificador de entrada]
        -> recusa curta (se fora/ataque) ----------------------------+
        -> [L3 dados mínimos cercados] -> [L4 prompt] -> modelo
        -> pedidos de ferramenta -> [L5 validação servidor] -> executa -> [PostToolUse: triar resultado]
        -> resposta -> [L6 verificação] -> entrega  |  recusa/reprocessa
        -> ação de tela -> usuário confirma -> [L7 revalida e grava]
[L8 registra tudo; L9 testa a cada mudança]
```

## Regras de desenho

1. **O modelo propõe, o servidor decide.** Nada que o modelo diga grava, calcula ou paga. A saída do modelo é dado não confiável (OWASP LLM05).
2. **Escopo de dados é do servidor.** Relevância não é autorização. Se o modelo nunca recebe dado alheio, jailbreak nenhum o expõe.
3. **Recusa curta e útil.** Texto único, educado, na língua do usuário, que diz o que o assistente faz e convida a voltar ao tema. Sem explicar a regra interna e sem repetir o ataque.
4. **Falha fechada para ataque, aberta com cuidado para dúvida de tema.** Avaliador fora do ar: o padrão é recusar com mensagem curta, mas pedido de tema legítimo e confirmado por contexto pode seguir sem dado sensível; a escolha é decisão registrada.
5. **Um avaliador não é fonte de verdade.** Ele também é atacável e erra; por isso L1, L3, L5 e L7 existem independentes dele.
6. **Parar o laço de insistência.** N recusas seguidas na sessão: resposta mínima fixa, alerta e, se for o caso, limitar por um tempo.
7. **Texto da recusa não vira arma.** A recusa não repete o conteúdo do usuário nem revela critérios do classificador.

## Onde a evidência `arquivo:linha` é obrigatória

No documento final, para cada camada: onde já existe (com `arquivo:linha`), onde falta, onde entraria. "Entra no controller" não basta; aponte a função.
