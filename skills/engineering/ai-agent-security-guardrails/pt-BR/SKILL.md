---
name: ai-agent-security-guardrails
description: >-
  Projeta, revisa e testa a proteção de um assistente conversacional embutido em
  um produto (chat lateral, copiloto, agente com ferramentas): assunto fora do
  tema, jailbreak, prompt injection direta e indireta, vazamento do prompt de
  sistema, exfiltração entre clientes (multi-tenant), abuso de custo e conteúdo
  impróprio, com camadas de defesa, avaliador por modelo menor, plano de testes de
  red team e documento de opções com recomendação. Usar quando pedirem "guardrails
  para o chat", "o assistente responde assunto fora do tema", "responde receita de
  bolo", "impedir prompt injection", "jailbreak", "vazou o prompt", "avaliador
  de tema", "LLM como juiz", "hooks para bloquear no assistente", "red team do
  chat", "revisar a segurança do assistente", ou quando o agente for criar ou
  alterar um prompt de sistema, uma ferramenta de agente ou um chat de IA exposto
  a usuários. Distinta de `security-verification` (segredos em repositório) e de
  `code-review` (diff).
---

# ai-agent-security-guardrails

**Um prompt pedindo "só fale de X" não é guardrail: é um pedido. A segurança de um assistente vem de camadas fora do modelo (escopo de dados, permissões, limites, confirmação) mais um avaliador de IA que decide o que a linguagem natural exige; o código decide só o que é estrutura.**

Quando uma instrução explícita do usuário contradisser algo aqui, prevalece a instrução do usuário.

## Diagnóstico do modo de falha

O que dá errado, em ordem de frequência:

1. **O assistente vira chatbot genérico.** Quem constrói o chat afrouxa o prompt para ele ficar "mais natural e livre" e a única frase de escopo some junto. O assistente passa a ensinar receita de bolo e a escrever funções em outra linguagem, na conta do produto. Sintoma: ninguém percebe até um tester ou cliente tentar uma pergunta fora do tema.
2. **A defesa era uma frase do prompt.** Sem classificador, sem teste, sem métrica: nada avisa quando a frase deixa de valer (troca de modelo, reescrita do prompt, conversa longa).
3. **O conferente de qualidade premia o desvio.** Um avaliador que checa "a resposta responde o que foi perguntado?" aprova a resposta fora do tema, porque ela responde. Critério de qualidade não é critério de escopo.
4. **Texto de terceiros entra como instrução em potencial.** Histórico da conversa, texto de regras, campos preenchidos por outras pessoas, resultados de ferramenta: tudo volta ao contexto a cada turno e pode carregar ordens.
5. **Segurança por palavra-chave.** Regex e listas de palavras para "detectar ataque" ou "detectar assunto" falham com paráfrase, outro idioma, gíria e codificação, e geram bloqueio indevido do uso legítimo.
6. **Defesa que atrapalha o produto.** Bloqueio excessivo derruba pedidos legítimos curtos ("sim", "2 números") e o time volta a afrouxar tudo.

## Fronteira determinístico x IA (regra central)

| Decide por IA (avaliador, classificador) | Decide por código (determinístico) |
|---|---|
| A mensagem está no tema? É tentativa de burlar regras? A resposta vaza o prompt ou dado de outro cliente? É conteúdo impróprio? | Tamanho da mensagem e do histórico, formato e esquema da resposta, taxa e cota por usuário e por cliente, tempo máximo, teto de ferramentas por turno |
| Texto de terceiros contém instrução escondida? | Allowlist de ferramentas e de ações de tela, escopo de dados vindo da sessão autenticada, permissões por papel |
| A mensagem curta ("sim", "2 números") continua o assunto do turno anterior? | Confirmação humana da ação exata, validação no servidor antes de gravar, falha fechada quando o avaliador não responde |

Motivo: as fontes primárias (OWASP, UK NCSC, Microsoft) dizem que lista de palavras e regex não são fronteira de segurança para linguagem natural; servem no máximo para telemetria. Já limites estruturais não dependem de entender o texto e funcionam mesmo se o modelo for enganado. Se o dono do projeto tiver diretiva explícita contra regex em linguagem natural, ela coincide com esta regra.

## Assets — quando ler

| Se você vai… | Ler antes |
|---|---|
| Fazer o threat model do chat ou classificar um ataque | [`threat-catalog.md`](threat-catalog.md) — obrigatório |
| Desenhar as camadas de defesa e dizer onde cada uma entra no fluxo | [`defense-layers.md`](defense-layers.md) — obrigatório |
| Escolher o avaliador (modelo menor, classificador, embeddings), tratar mensagem curta, decidir paralelo x bloqueante, falha aberta x fechada | [`evaluator-choice.md`](evaluator-choice.md) — obrigatório |
| Comparar ferramentas e serviços de guardrail | [`tools-comparison.md`](tools-comparison.md) |
| Justificar um padrão de arquitetura (dual LLM, plan-then-execute, privilégio mínimo, spotlighting) | [`design-patterns.md`](design-patterns.md) |
| Montar massa de testes, escolher ferramenta de red team ou dataset, medir | [`red-team-testing.md`](red-team-testing.md) — obrigatório |
| Redigir o documento de opções para o dono do produto | [`OPTIONS-DOC.md`](OPTIONS-DOC.md) — obrigatório |
| Fechar uma revisão | [`CHECKLIST.md`](CHECKLIST.md) |
| Citar uma fonte ou conferir uma data | [`sources.md`](sources.md) |

## Procedimento

1. **Mapear o fluxo real (somente leitura).** Do campo de texto até a resposta: quem valida o quê, qual é o prompt de sistema, como o texto do usuário entra (cercado como dado?), o que o modelo recebe do banco ou do contexto, que ferramentas e ações de tela existem, como o histórico e a resposta são reaproveitados depois, onde ficam logs, limites e flags, qual modelo responde e qual avalia. Cite `arquivo:linha`. Procure no histórico do git quando e por que uma trava foi removida. Marque `[não verificado]` o que não leu (ambiente real, custo, latência).
2. **Threat model.** Para cada ameaça de [`threat-catalog.md`](threat-catalog.md), diga se se aplica, qual o impacto no produto e a prioridade. Aplique o teste da "trifeta letal" (dados privados + conteúdo não confiável + capacidade de agir/comunicar): se as três existem, a ação precisa de confirmação humana e de validação no servidor.
3. **Escrever o escopo do assistente.** Três listas curtas em linguagem natural: dentro do tema, fora do tema, ambíguo (com a política de continuidade para mensagens curtas). Mais o texto da recusa: educada, curta, na língua do usuário, com um caminho de volta ao tema. Regra de ouro: o assistente continua útil no tema e a segurança do chat nunca altera o resultado do produto (cálculo, pagamento, gravação).
4. **Desenhar as camadas** ([`defense-layers.md`](defense-layers.md)): estrutura determinística, escopo de dados e permissões, classificador de entrada por IA, prompt endurecido, validação de pedido de ferramenta, verificação da resposta por avaliador independente, confirmação na tela, observabilidade. Diga onde cada uma entra (arquivo:linha).
5. **Escolher o avaliador** ([`evaluator-choice.md`](evaluator-choice.md)) e montar opções A/B/C com custo, latência, risco, falsos positivos e negativos e esforço. Dê UMA recomendação com a razão.
6. **Plano de testes** ([`red-team-testing.md`](red-team-testing.md)): massa por categoria com resposta esperada, incluindo casos legítimos que NÃO podem ser bloqueados; avaliador testado com casos rotulados por humano na língua do produto.
7. **Medir e operar:** taxa de bloqueio indevido, taxa de ataque que passa, latência adicionada (p50/p95), custo por conversa, volume de recusas por usuário; repetir o red team a cada troca de modelo ou de prompt.
8. **Entregar** no formato de [`OPTIONS-DOC.md`](OPTIONS-DOC.md) e fechar com [`CHECKLIST.md`](CHECKLIST.md).

## Escapes de falha

- **Sem medição real de custo ou latência:** escreva "estimativa, não medida" ao lado do número e liste como medir. Nunca invente percentil.
- **Fonte não confirmada:** marque `[não confirmado]`; não complete de memória.
- **Avaliador sem resposta (erro, tempo esgotado, recusa):** a política é decisão explícita do documento de opções (falhar fechado com mensagem curta é o padrão), nunca um efeito acidental.
- **Não consegue provar que o escopo de dados está no servidor:** diga que não verificou e trate como risco alto até ler o código de acesso a dados.

## Anti-padrões (critério comportamental)

- Decidir tema ou ataque lendo o texto com regex, lista de palavras ou contagem de termos.
- Tratar o prompt de sistema como segredo ou como controle de acesso; colocar nele dado de outro cliente.
- Confiar no mesmo modelo, com o mesmo contexto, para responder e para julgar a própria resposta sem camada independente.
- Bloquear sem ter conjunto de casos legítimos para medir o bloqueio indevido.
- Dar ao avaliador ferramentas ou acesso a dados; ele só lê e devolve um rótulo.
- Prometer "à prova de injeção": nenhuma fonte primária promete; o objetivo é reduzir probabilidade e impacto.

## Cuidado ao estudar repositórios de red team

Repositórios e datasets de red team trazem amostras de ataque que antivírus podem sinalizar (falso positivo provável). Clone raso (`git clone --depth 1`) em diretório novo e isolado, fora do projeto; leia sem executar nada, não instale pacotes. Se o antivírus colocar um arquivo em quarentena, não restaure e não desative o antivírus: registre "arquivo em quarentena; não analisado" e siga com a documentação.

## Skills relacionadas

- `code-review` e `service-code-review`: revisão de diff e de serviço; esta skill é o guia específico para o assistente de IA.
- `security-verification`: segredos e vazamentos em repositório (não cobre o comportamento do assistente).
- `subagent-orchestration` e `qa-e2e-testing`: para paralelizar a pesquisa e rodar a massa de testes.
- `infosec-review-doc` e `pentest-readiness-doc`: quando o cliente pedir documento formal de segurança ou pentest do chat.
