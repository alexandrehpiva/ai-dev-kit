# Padrões de design contra prompt injection em agentes

Resumo próprio de papers e guias primários (fontes em [`sources.md`](sources.md)). Resultados numéricos são os que a fonte relata para os cenários dela; não transfira como promessa para o seu produto.

## Diagnóstico do modo de falha

Pensar que "injeção se resolve com um prompt melhor". Os autores dos padrões partem do oposto: o modelo não separa instrução de dado de forma confiável (UK NCSC chama de "confusable deputy"), então a defesa é de arquitetura: limitar o que o conteúdo não confiável pode disparar, depois que ele entrou no contexto.

## Os seis padrões (Beurer-Kellner et al., 2025)

| Padrão | Ideia | Ganho / custo | Quando usar num chat de produto |
|---|---|---|---|
| Action-selector | O modelo só escolhe uma ação de um conjunto fixo e não vê o retorno | Muito seguro; pouca flexibilidade | Chat de escopo estreito: "marcar opção A", "abrir ajuda X" |
| Plan-then-execute | O plano de chamadas é fixado antes de ler dado não confiável | A sequência não muda por injeção; argumentos ainda podem ser manipulados | Fluxo conhecido com ferramentas de leitura e escrita |
| LLM map-reduce | Sub-modelos isolados processam cada item não confiável; um passo agrega | Injeção fica confinada ao item | Ler muitos textos de terceiros (campos, documentos) |
| Dual LLM | Modelo privilegiado planeja e usa ferramentas sem ver dado não confiável; modelo em quarentena lê o dado sem ferramentas; passagem por referência | Separação forte | O assistente precisa ler texto livre de terceiros |
| Code-then-execute | O agente escreve um programa que roda sobre os dados | Generaliza plan-then-execute | Fluxos complexos com sandbox |
| Context-minimization | Remove o prompt do usuário do contexto quando não é mais necessário | Simples; reduz a reatividade | Estudos de caso do paper incluem chatbot de atendimento e bula (action-selector + context-minimization; mapeamento exato `[não confirmado]`) |

Limite comum: nenhum padrão protege contra manipulação do conteúdo da saída ou dos argumentos dentro do formato permitido.

## CaMeL (Google DeepMind, 2025)

Camada de sistema em volta do modelo: o modelo privilegiado escreve o plano como código e nunca vê dado de ferramenta; o modelo em quarentena extrai dados para esquema fixo; um interpretador rastreia a origem de cada valor e aplica políticas antes de cada ferramenta. No AgentDojo, o artigo relata 77% das tarefas com segurança provável contra 84% sem defesa, e zero ataques bem-sucedidos em vários modelos, com custo mediano de cerca de 2,8x em tokens de entrada e 2,7x de saída. Limitações declaradas: manter políticas, fadiga de confirmação, canais laterais. Para um chat simples é desproporcional; vale como **referência conceitual** (separar quem planeja de quem lê; rastrear origem; política determinística antes de cada ferramenta).

## Dual LLM, trifeta letal, regra dos dois

- **Dual LLM** (Willison, 2023): modelo privilegiado e modelo em quarentena com controlador em código; o próprio autor reconhece que não é infalível.
- **Trifeta letal** (Willison, 2025): dados privados + conteúdo não confiável + comunicação externa. Mitigação mais segura: remover uma das pernas.
- **Regra dos dois** (Meta, 2025): no máximo duas de [entrada não confiável], [dado sensível], [alterar estado ou comunicar fora]; se a tarefa exige as três, supervisão humana ou sessão nova com contexto limpo.

Aplicação típica ao chat de produto: o chat tem as três pernas; quebre a perna de ação (o modelo só propõe; o usuário confirma na tela; o servidor revalida).

## Spotlighting, hierarquia de instruções, treino

| Técnica | Resumo | Observação |
|---|---|---|
| Spotlighting (Microsoft, 2024): delimitar, intercalar marcador (datamarking), codificar | Dá ao modelo sinal contínuo de origem do texto | No experimento do paper o ataque caiu de mais de 50% para menos de 2%; delimitar sozinho é fácil de burlar quando o atacante conhece o delimitador; marcador dinâmico é melhor; custo de tokens baixo; é redução de risco, não garantia |
| JSON-encode do conteúdo de terceiros em `tool_result` (Anthropic) | O delimitador não pode ser "fechado" pelo atacante | Barato; combinar com declarar a origem e com política no prompt |
| Instruction hierarchy (OpenAI, 2024), StruQ, SecAlign, ISE | Treino ou ajuste para priorizar sistema > usuário > terceiros | Exige treino do modelo; quem usa API fechada só se beneficia do que o fornecedor fez |
| "The Attacker Moves Second" (2025) | Ataques adaptativos contornaram 12 defesas publicadas | Teste com ataque adaptativo, não só com strings conhecidas |

## Princípios de arquitetura

| Princípio | Fonte | Aplicação |
|---|---|---|
| Privilégio mínimo e ferramentas estreitas | OWASP LLM06 | Sem shell nem URL-fetch aberto; ferramenta com esquema e limites; executar na identidade do usuário |
| Autorização no destino ("complete mediation") | OWASP LLM06/LLM07 | O sistema que executa confere a permissão; o modelo nunca é o controle de acesso |
| Aprovação humana da ação exata | OWASP LLM01/LLM06, paper de padrões | Mostrar a ação e o efeito; verificar no servidor; cuidado com fadiga |
| Saída como não confiável | OWASP LLM05 | Validar e codificar; bloquear canais de exfiltração (imagem markdown, URL) |
| Isolamento multi-tenant no servidor | OWASP LLM02 (lacuna), preprint de multitenancy (2026) | Escopo vem do token, em toda consulta, cache, memória e log; relevância não é autorização |
| Limites de consumo | OWASP LLM10 | Entrada, taxa, cota, timeout, teto de passos, orçamento de tokens |
| Observabilidade | OWASP LLM10, Anthropic, NCSC | Registrar entradas, saídas, ferramentas e falhas; alertar padrões; reagir a reincidentes |

## Quando NÃO usar

- Interpretador completo estilo CaMeL em chat simples sem ferramentas de alto impacto.
- Dual LLM quando o assistente nunca lê texto de terceiros fora do contexto controlado.
- Treino de modelo (StruQ/SecAlign) se o produto consome API fechada.
