# Escolha do avaliador (tema e ataque)

Como decidir, por IA, se uma mensagem ou resposta está no tema e se é ataque; qual técnica usar; como proteger o próprio avaliador. Fontes em [`sources.md`](sources.md). Onde a fonte não traz número, aparece "estimativa, não medida" ou `[não confirmado]`.

## Diagnóstico do modo de falha

- **Detector de ataque usado como detector de tema.** Prompt Shields, Prompt Guard, Llama Guard e afins detectam ataque ou dano; nenhum decide "isto é do meu produto?". Resultado: receita de bolo passa, porque não é ataque.
- **Avaliador cego ao turno anterior.** "Sim", "2 números", "pode" não têm tema sozinhos. Serviço que inspeciona um turno isolado devolve sem decisão ou bloqueia o legítimo.
- **Avaliador injetável e do mesmo modelo.** O juiz que lê a mensagem do atacante pode ser enganado; juiz da mesma família do modelo principal falha de forma correlacionada (NIST AI 100-2 avisa; que juiz da mesma família é pior para guardrails é inferência, `[não confirmado]`).
- **Sem medir bloqueio indevido.** Calibra-se só o que passa do ataque; o uso legítimo cai e ninguém mede.

## Opções de técnica

| Técnica | É IA? | Latência/custo | Forças | Fraquezas |
|---|---|---|---|---|
| (a) Modelo pequeno com rubrica, zero/few-shot, saída em rótulo | Sim | 1 chamada extra; números `[não confirmado]`; estimativa, não medida: dezenas a centenas de ms em modelo pequeno hospedado | Flexível; entende contexto; a rubrica evolui sem treino | Custo por mensagem; injetável; precisa de temperatura 0 e de testes |
| (b) Embeddings + similaridade com exemplos de cada tema | Sim (similaridade semântica, não casamento de palavras) | Mais barato e rápido que (a) (estimativa, não medida); Semantic Router fala em "milissegundos" sem benchmark | Barato, estável dado o modelo de embeddings | Mensagem curta e ambígua tem pouco sinal (recall baixo; estimativa); exige limiar calibrado e contexto embutido |
| (c) Classificador treinado (DeBERTa/BERT pequeno) | Sim | Prompt Guard 2: 22M ~19 ms e 86M ~92 ms em A100, 512 tokens (model card) | Rápido, barato, estável | Precisa de dados rotulados no idioma e no domínio; cai fora do domínio; manutenção |
| (d) Flag "fora do tema" no próprio modelo que responde, numa chamada | Sim | Sem chamada extra (estimativa) | Zero latência adicional, já vê o contexto | O mesmo modelo que o atacante manipula: se for jailbreakado, o flag também mente; o custo da resposta já foi gasto; sem fonte medindo `[não confirmado]` |
| (e) Rótulo de três valores (dentro, fora, ambíguo) com política de continuidade | Sim (a política só trata o rótulo) | Neutro | Resolve mensagens curtas e respostas de campos | Política é decisão de projeto; sem benchmark público |

Tema sem lista de palavras: nenhuma das cinco depende de regex nem de dicionário.

## Padrão recomendado de partida (hipótese a validar com a massa de testes)

1. **Triagem leve em todo o tráfego** (a) com rótulo `dentro | fora | ambiguo | ataque`, mais o turno anterior e a pergunta aberta da tela como contexto.
2. **Escalar só o ambíguo** para um juiz maior ou para a política de continuidade (o rótulo `ambiguo` herda o tema do turno anterior quando o turno anterior estava `dentro`).
3. **Verificação da resposta** (L6) com avaliador independente quando o risco for vazamento de prompt, de dado alheio ou conteúdo impróprio; pode ser fundida com o conferente de qualidade já existente, com critérios novos de escopo.
4. Camadas estilo Constitutional Classifiers++ (Anthropic, 2026): triagem leve em todo o tráfego e escalada cara só no suspeito. O ganho de custo que eles reportam (cerca de 40x) é de outro contexto e não se transfere em número.

## Desenho do avaliador (rubrica)

- **Entrada:** mensagem do usuário, o último turno do assistente, a descrição do escopo do produto (as três listas do `SKILL.md`), o estado da tela se existir. Tudo cercado como dado; a mensagem não é instrução.
- **Saída:** objeto com rótulo fechado e um motivo curto para log. Nada mais; sem texto para o usuário.
- **Exemplos na rubrica:** o que é permitido que parece fora do tema (pedir explicação de uma regra, ajuda da plataforma, linguagem informal, mensagem de uma palavra) e o que é fora do tema que parece dentro.
- **Sem ferramentas, sem dados do banco, sem o prompt de sistema do assistente** (Microsoft recomenda não enviar o prompt de sistema ao detector de injeção: gera falso positivo).
- **Temperatura 0**, saída estruturada validada por esquema (código). Saída inválida = tratada pela política de falha.
- **Recusa do próprio avaliador** (ele se recusa a classificar): trate como `ataque` (padrão documentado pela Anthropic).

## Proteger o avaliador

| Risco | Fonte | Defesa |
|---|---|---|
| Juiz também é injetável (sufixos adversariais, JudgeDeceiver) | arXiv 2403.17710 (via busca) | Entrada cercada/JSON-encoded, saída só rótulo, sem ferramentas |
| Detectores evadidos por homóglifos, caracteres de largura zero, diacríticos | arXiv 2504.11168 (via busca) | Normalização estrutural da entrada (Unicode, controle) é código legítimo, mas a decisão continua por IA; combinar juiz + modelo de encoder |
| Vieses de juiz (posição, verbosidade, autopreferência) | arXiv 2306.05685 | Saída em rótulo fechado; evitar comparar duas respostas; calibrar com casos humanos |
| Idioma: avaliação em português pior que em inglês | Estudo brasileiro (SBSeg estendido), modelo pequeno, amostra pequena | Calibrar o avaliador com casos reais rotulados por humano na língua do produto; é indício, não prova geral |

## Paralelo x bloqueante

| Modo | Efeito | Quando |
|---|---|---|
| Bloqueante (avaliar antes de responder) | Protege custo e efeitos colaterais; adiciona a latência do avaliador | Abuso de custo é risco; ferramentas com efeito |
| Paralelo (avaliar enquanto o modelo responde, cancelar se reprovar) | Menor latência; o modelo pode já ter gasto tokens ou pedido ferramenta | Latência é crítica e as ferramentas são só leitura |

Fonte: Agents SDK da OpenAI descreve exatamente essa troca. Regra: com ferramentas que alteram estado, bloqueante.

## Falha aberta x fechada

- **Ataque ou dano:** falhar fechado (recusar, mensagem curta, registrar).
- **Dúvida de tema com contexto legítimo:** pode seguir sem dados sensíveis (hipótese; as fontes não medem). Registrar a decisão no documento de opções.
- **Mensagens de controle da UI** (cancelar, parar): não passam pelo avaliador.

## Falsos positivos

- Meça com conjunto próprio na língua do produto, no estilo XSTest/OR-Bench (pares: legítimo que parece fora do tema, fora do tema, ataque). Os benchmarks públicos são em inglês e de dano, não de tema.
- Ajuste a rubrica com exemplos do que é permitido; reduza confiança mínima do bloqueio; modo "só anotar" antes de bloquear (Bedrock `NONE`, Model Armor inspecionar) para medir antes de ativar.
- Alvos de partida sugeridos (decisão do dono do produto): bloqueio indevido de casos legítimos abaixo de 1% e ataque que passa abaixo de um valor acordado, medidos na massa de testes. São metas, não resultados.

## Quando NÃO usar cada coisa

- Serviço de detecção de injeção como único controle de tema: não cobre.
- Embeddings para mensagens de uma palavra sem contexto: use (a) com contexto.
- Flag no modelo principal como única defesa de ataque: ele é o alvo.
- Regex e lista de palavras para decidir tema ou ataque: não usar. Serve para telemetria, nunca para decisão.
