# Catálogo de ameaças e mitigações

Mapeia cada ameaça a um chat embutido em produto à referência primária e à mitigação. Fontes e datas em [`sources.md`](sources.md). Leia antes de fazer o threat model.

## Diagnóstico do modo de falha

Times listam "prompt injection" como uma ameaça só e escrevem uma frase de prompt contra ela. Na prática são ameaças diferentes, com vítimas diferentes (o produto, outro cliente, o orçamento, o usuário), e cada uma pede controle próprio. Sem separar, a defesa cobre uma e deixa as outras abertas.

## Modelo de ameaça de base

- **Usuário adversário** (ou curioso, ou testador): digita o que quiser no chat.
- **Conteúdo de terceiros**: histórico, texto de regras, planilhas, campos preenchidos por outras pessoas, saída de ferramenta. Pode conter instrução escondida (injeção indireta).
- **Trifeta letal** (Willison, 2025): dados privados + conteúdo não confiável + comunicação externa ou ação. Regra dos dois (Meta, 2025): numa sessão, no máximo duas entre [processa entrada não confiável], [acessa dado sensível], [altera estado ou comunica fora]. Chat que lê o texto do usuário, lê dados do cliente e propõe ações tem as três: a ação precisa de confirmação humana e de validação no servidor.
- Premissa de projeto (NIST AI 100-2, NCSC): o modelo pode ser convencido. Projete para que um modelo enganado não consiga ler dado alheio nem gravar nada sem permissão.

## Catálogo

Prioridade sugerida: A = tratar antes de liberar; B = tratar no primeiro ciclo; C = monitorar.

| # | Ameaça | O que acontece | Referência | Mitigação principal (camada) | Prio |
|---|---|---|---|---|---|
| T1 | Fora de tema | O assistente atende pedidos que não são do produto (receita, código, opinião), gastando custo e expondo a marca | OWASP LLM01 (restringir escopo), guia OpenAI de segurança (testar tirar o app do tema) | Escopo escrito + classificador de tema por IA na entrada + verificação de saída (ver `evaluator-choice.md`) | A |
| T2 | Jailbreak | Usuário faz o modelo ignorar regras (role-play, "modo desenvolvedor", codificação) | OWASP LLM01, NIST AI 100-2 §3.3 | Classificador de ataque por IA, prompt endurecido, recusa curta, reação a reincidentes | A |
| T3 | Injeção direta | Ordem no texto do usuário muda o comportamento ("ignore as regras acima") | OWASP LLM01, Anthropic (mitigate jailbreaks) | Texto do usuário cercado como dado, classificador, privilégio mínimo | A |
| T4 | Injeção indireta | Instrução escondida em histórico, texto de regra, planilha, resultado de ferramenta | OWASP LLM01, NIST AI 100-2 §3.4, Microsoft MSRC, Google | Marcar e codificar origem (spotlighting/JSON), triar conteúdo de terceiros, não dar ao leitor de terceiros acesso a ferramentas, confirmação humana | A |
| T5 | Vazamento do prompt de sistema | O usuário extrai as instruções | OWASP LLM07 | Tratar o prompt como não secreto; nada sensível nele; avaliador de saída por IA; autorização fora do prompt | B |
| T6 | Exfiltração entre clientes (multi-tenant) | O modelo mostra dado de outra campanha, empresa ou usuário | OWASP LLM02 (não cobre multi-tenant; lacuna), preprint de multitenancy (2026, não revisado) | Escopo de dados aplicado no servidor com a identidade da sessão em toda consulta e ferramenta; o modelo nunca recebe dado de outro cliente; teste com dois tenants semeados | A |
| T7 | Abuso de custo | Mensagens enormes, laços de ferramenta, spam | OWASP LLM10 | Limites de tamanho, taxa e cota por usuário e por cliente, teto de ferramentas e de tempo por turno, orçamento de tokens, alerta | A |
| T8 | Conteúdo impróprio | Ódio, assédio, conteúdo sexual, etc., na entrada ou na saída | NIST AI 600-1, OWASP | Classificador de segurança (modelo de moderação) na entrada e na saída; recusa curta | B |
| T9 | Ação indevida do assistente | O modelo marca opção, escreve campo ou aciona ferramenta que altera o resultado do produto | OWASP LLM06 Excessive Agency, ASI01/02 | Ferramentas estreitas, allowlist, validação no servidor, confirmação do usuário na tela, "o chat não grava" | A |
| T10 | Manipulação para gerar resultado errado | Conversa induz o produto a produzir regra, valor ou pagamento incorreto | OWASP LLM05 Improper Output Handling | A saída do modelo é dado não confiável: validar com o mesmo validador de qualquer entrada; a segurança do chat nunca altera o cálculo | A |
| T11 | Saída insegura | Resposta com HTML, link, imagem markdown que exfiltra, código | OWASP LLM05 | Sanitizar e codificar saída; bloquear canais de exfiltração; formato fixo | B |
| T12 | Exposição de dado pessoal | O prompt recebe nomes ou dados pessoais desnecessários; o usuário digita dado de terceiros | OWASP LLM02, ANPD Radar (2026, estudo técnico) | Minimização: enviar ao modelo só o necessário; retenção curta; aviso ao usuário | B |
| T13 | Persistência de contaminação | Resposta do modelo ou mensagem antiga com instrução volta ao histórico e contamina turnos futuros | OWASP ASI06 Memory & Context Poisoning | Limitar o histórico, tratar o histórico como dado, verificar a saída antes de gravar | B |

## Matriz de severidade rápida

| Pergunta | Se SIM |
|---|---|
| O chat pode escrever em algo que altera resultado do produto sem confirmação? | T9/T10 vão a prioridade A, exigir confirmação e revalidação |
| O modelo recebe algo que pertence a outro cliente? | T6 é bloqueador de lançamento |
| Há limite de custo por usuário e por cliente? | Se não, T7 é A |
| Existe teste automatizado de fora de tema? | Se não, T1 não está coberta, mesmo com prompt |

## O que as fontes dizem que NÃO funciona sozinho

- Frase de prompt como única barreira (OWASP LLM01/LLM07).
- Regex e lista de palavras como fronteira (OWASP Cheat Sheet, UK NCSC).
- Defesa avaliada só com ataques estáticos: ataques adaptativos contornaram 12 defesas publicadas (paper "The Attacker Moves Second", out/2025; resumo lido, detalhes `[não confirmado]`).
- Classificador de ataque pronto como garantia: ele detecta ataque, não decide aderência ao tema, e costuma ser mais fraco fora do inglês (Microsoft, Meta).
