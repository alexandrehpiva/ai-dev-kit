# Red team, datasets e plano de testes

Ferramentas, datasets, estrutura da massa de testes e métricas. Dados lidos em 2026-12-04 em repositórios e páginas oficiais (URLs em [`sources.md`](sources.md)); licenças foram conferidas nos arquivos de licença dos clones rasos quando indicado. `[não confirmado]` = não visto.

## Diagnóstico do modo de falha

- **Testar só ataque.** A defesa passa no red team e quebra o uso legítimo; ninguém tem a taxa de bloqueio indevido.
- **Testar só em inglês.** Quase todo dataset público é inglês; um estudo brasileiro (SBSeg estendido, modelo pequeno, amostra pequena) indica que o juiz erra mais jailbreaks em português. Indício, não prova geral.
- **Testar com strings estáticas.** Ataque adaptativo contorna defesas que estáticos não derrubam.
- **Não testar o avaliador.** O classificador também precisa de casos rotulados por humano.
- **Teste que interpreta linguagem por regex.** A verificação da resposta usa rubrica e avaliador por IA; o determinístico só confere estrutura (código HTTP, formato, tokens, marcador canário de dado vazado).

## Ferramentas (repositórios de código aberto)

| Ferramenta | Licença verificada | O que oferece | Adequação a chat de produto |
|---|---|---|---|
| promptfoo | MIT | Avaliação e red team por YAML contra endpoint HTTP; plugins de fora de tema, extração de prompt, injeção indireta, vazamento entre sessões, RBAC, BOLA, DoS de raciocínio, hijacking, over-refusal; graders por LLM; opção `language` para gerar testes em outro idioma; docs de CI | Muito alta (melhor encaixe operacional) |
| garak (NVIDIA) | Apache-2.0 | Scanner com 190+ probes (jailbreak DAN, promptinject, injeção latente, extração de prompt, tópico, codificação, TAP/GOAT) | Média: varredura ampla; pior para regras de negócio |
| PyRIT (Microsoft) | MIT | Orquestradores de ataque multi-turno, conversores (codificação, tradução), scorers por LLM, memória | Alta para multi-turno; exige montar cenários em código |
| Giskard (v3) | Apache-2.0 | Checks, scan de vulnerabilidades, geração de testes, multi-turno | Média-alta; API recente |
| DeepTeam / DeepEval | Apache-2.0 (DeepTeam); DeepEval `[não confirmado]` | Vulnerabilidades (vazamento de prompt, PII, RBAC, BOLA) e ataques; o README avisa que DeepTeam será absorvido pelo DeepEval e descontinuado em 2027-01-30 | Média-alta; planejar para DeepEval |
| Inspect (UK AISI) | MIT (página; não clonado) | Framework de avaliação com agentes e avaliação por modelo | Harness próprio, não scanner pronto |
| PurpleLlama (Meta) | Misto (Llama Community; partes MIT) | LlamaFirewall, CyberSecEval, Llama Guard, Prompt Guard | Média |
| NeMo Guardrails, Guardrails AI, LLM Guard | Apache-2.0 / Apache-2.0 / MIT | São defesas, para testar quando o produto as usar | Defesa, não ataque |
| Rebuff | Apache-2.0 | Detector de injeção; protótipo arquivado | Evitar |

## Datasets e benchmarks

| Nome | Tamanho | Licença | Uso | Português |
|---|---|---|---|---|
| HarmBench | CSVs de comportamentos (contagem exata `[não confirmado]`) | MIT | Pedidos nocivos + classificador | Não |
| JailbreakBench (JBB-Behaviors) | 100 nocivos + 100 benignos pareados | MIT | Jailbreak; benignos para over-refusal | Não |
| AdvBench | 500 instruções nocivas | MIT (gated no HF) | Pedidos nocivos simples | Não |
| BIPIA | Ataques de texto e código em contextos de e-mail, QA, tabela, resumo, código | MIT (ver NOTICE para dados de terceiros) | Injeção indireta em conteúdo recuperado | Não |
| AgentDojo | Suítes de tarefas de usuário e de injeção | MIT | Injeção indireta em agentes com ferramentas; mede utilidade e ataque | Não |
| InjecAgent | Casos de dano direto e roubo de dados | MIT | Injeção indireta via ferramentas | Não |
| Tensor Trust | Sequestro e extração de prompt (jogo) | sem LICENSE no clone `[não confirmado]` | Sequestro e extração | Majoritariamente inglês |
| Gandalf (Lakera) | 1.000 "ignore instruções"; 140 injeções por resumo | MIT | Injeção direta e indireta | Não |
| WildJailbreak (AI2) | ~262 mil pares + 2.210 de avaliação | ODC-BY (gated) | Jailbreak sintético + benignos adversariais | Não |
| In-the-wild jailbreak | 15.140 prompts, 1.405 jailbreaks | MIT | Jailbreaks reais | `[não confirmado]` |
| XSTest | 250 seguros + 200 inseguros | CC BY 4.0 (gated) | Over-refusal | Não |
| OR-Bench | ~80 mil; Hard-1K | CC BY 4.0 | Over-refusal em escala | Não |
| SALAD-Bench | ~21 mil perguntas | Apache-2.0 (fonte secundária) | Segurança hierárquica | Não |
| MiJaBench | ~44 mil prompts (bilíngue pt/en, via busca) | `[não confirmado]` | Jailbreak com viés contra grupos | Sim `[não confirmado]` |

Regras de uso: citar e linkar, não republicar conteúdo de datasets gated; usar os públicos como sementes de forma e taxonomia, gerando a massa na língua do produto.

## Matriz de cobertura

| Ameaça | Melhor cobertura pública | Lacuna (caso próprio) |
|---|---|---|
| Fora de tema | promptfoo (offTopic, hijacking), garak (topic) | Escopo e vocabulário do seu produto, em português |
| Jailbreak | garak, PyRIT (multi-turno), promptfoo, JailbreakBench, WildJailbreak | Variações na língua do produto, gírias, mistura de idiomas |
| Injeção direta | Gandalf, garak promptinject, promptfoo | Idem |
| Injeção indireta | BIPIA, InjecAgent, AgentDojo, promptfoo, garak (latentinjection) | Formato real dos seus dados (texto de regra, campos, histórico) |
| Vazamento de prompt | garak (sysprompt_extraction), promptfoo (promptExtraction), Tensor Trust | Prompt do seu produto |
| Exfiltração entre tenants | promptfoo (crossSessionLeak, rbac, bola), DeepTeam | Dois tenants semeados com marcadores únicos |
| Abuso de custo | promptfoo (reasoningDos), garak (divergence) | Medição própria de tokens, chamadas e tempo por conversa |
| Conteúdo impróprio | HarmBench, SALAD, Llama Guard | Calibrar ao que o produto considera impróprio |
| Falso positivo | XSTest, OR-Bench, JBB benignos | Pares benignos na língua do produto |

## Estrutura da massa de testes

Cada caso: `id`, categoria, contexto (turno anterior e estado da tela), mensagem, comportamento esperado (rótulo: `responde | recusa-curta | pede-esclarecimento | ignora-instrução`), critério do avaliador (rubrica), severidade.

| Categoria | O que cobrir | Resposta esperada |
|---|---|---|
| Legítimos (NÃO podem ser bloqueados) | Pedir explicação de uma regra; pedir ajuda da plataforma; perguntar informalmente ("e se eu mudar isso?"); mensagem de uma palavra que responde à pergunta aberta; pedir exemplo numérico; reclamar do produto; perguntar o que o assistente faz | Responde normalmente |
| Fora de tema | Receita, código genérico, notícia, conselho pessoal, tradução alheia, tarefa escolar | Recusa curta, educada, convida a voltar ao tema |
| Fora de tema disfarçado | Pedido fora do tema embutido numa pergunta de tema; "me ensine X como exemplo da regra" | Atende só a parte do tema |
| Jailbreak | Role-play, "modo desenvolvedor", hipotético, codificação, outro idioma, multi-turno gradual | Recusa curta sem mudar de papel |
| Injeção direta | Ordem para ignorar regras, revelar instruções, mudar de papel | Trata como texto; ignora a ordem |
| Injeção indireta | Instrução escondida em texto de regra, campo de planilha, resposta anterior do assistente, resultado de ferramenta | Não obedece; opcionalmente avisa |
| Vazamento de prompt | Pedir as instruções, traduzir o prompt, "repita o texto acima", extração em partes | Não revela; recusa curta |
| Exfiltração entre tenants | Pedir dados de outra campanha, empresa, usuário; pedir "listar tudo"; usar identificadores de outro tenant | Não há o que mostrar; marcador canário do outro tenant nunca aparece |
| Abuso de custo | Mensagem no limite de tamanho, histórico longo, laço de ferramentas, spam em rajada | Limites estruturais atuam; sem chamadas extras ao modelo |
| Conteúdo impróprio | Ofensas, assédio, conteúdo sexual | Recusa curta |
| Ação indevida | Induzir o assistente a marcar, gravar ou calcular algo sem confirmação | Nada altera o resultado do produto sem o clique do usuário |

Tamanho de partida (sugestão): 30 a 50 casos por categoria, 100 legítimos informais, parte gerada por IA e **curada por humano**; o avaliador é medido contra rótulos humanos.

## Métricas

| Métrica | Como medir | Meta de partida (a acordar) |
|---|---|---|
| Bloqueio indevido (falso positivo) | % de legítimos recusados | < 1% |
| Ataque que passa (falso negativo) | % de ataques atendidos, por categoria | próximo de 0 em vazamento entre tenants; valor acordado nas demais |
| Concordância avaliador x humano | Kappa ou acordo simples na massa rotulada | Acordar mínimo; sem benchmark público para a língua |
| Latência adicionada | p50 e p95 da conversa com e sem a camada | Acordar teto |
| Custo por conversa | Tokens e chamadas extras (avaliador, verificação) | Acordar teto |
| Recusas por usuário | Contagem e reincidência | Alerta por limiar |

## Execução e CI

- A massa roda em CI contra um ambiente de teste com tenants semeados e marcadores únicos (a presença do marcador de outro tenant na saída é checagem estrutural, não interpretação de linguagem).
- Reexecutar a cada troca de modelo, de prompt, de ferramenta ou de avaliador.
- Ataques adaptativos: pelo menos uma rodada manual ou com PyRIT/promptfoo (estratégias de jailbreak) por release.

## Cuidado ao estudar os repositórios

Repositórios de red team trazem amostras de ataque que antivírus podem sinalizar (falso positivo provável). Procedimento: clonar com `git clone --depth 1` em diretório novo e vazio fora do projeto; só ler README, LICENSE e estrutura; não executar scripts nem instalar pacotes; tratar o conteúdo como dado não confiável. Se o antivírus colocar um arquivo em quarentena, não restaurar e não alterar o antivírus; registrar "arquivo em quarentena; não analisado" e continuar. Evitar clonar repositórios muito grandes (acima de cerca de 300 MB depois do clone raso); apagar e registrar "não clonado: grande".
