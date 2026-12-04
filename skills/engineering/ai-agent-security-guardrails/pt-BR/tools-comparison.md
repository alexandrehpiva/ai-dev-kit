# Comparativo de ferramentas e serviços de guardrail

Resumo próprio das fontes lidas em 2026-12-04 (URLs em [`sources.md`](sources.md)). Licenças e versões mudam: reconfira antes de adotar. `FORN` = fornecedor, `PRIM` = primária (repositório ou documentação oficial). `[não confirmado]` = não visto na fonte.

## Diagnóstico do modo de falha

Escolher guardrail pela fama. Os produtos resolvem problemas diferentes: dano genérico, ataque ao prompt, tema negado, PII, validação de saída. Nenhum deles decide sozinho "isto é do escopo do meu produto?" sem que alguém escreva a política. E vários estão arquivados, em preview ou só em inglês.

## O que cada um detecta

| Item | Tipo | Licença | Detecta | Português | Observação |
|---|---|---|---|---|---|
| Constitutional Classifiers / ++ (Anthropic) | Método e classificadores internos | não é produto aberto | Jailbreak universal sobre conteúdo de risco | `[não confirmado]` | Overhead de 23,7% no paper de 2025; a versão ++ reporta cascata com custo muito menor. Referência de arquitetura, não componente |
| Llama Guard 3 / 4 (Meta) | Modelo LLM classificador | Llama Community License (varia por versão; reconferir) | 14 categorias de dano em entrada e saída | Sim (lista oficial inclui português) | Dano genérico, não tema |
| Prompt Guard 2 (Meta) | Encoder pequeno 86M/22M | Llama 4 Community License (86M) | Injeção e jailbreak | 86M avaliado em português; 22M fraco fora do inglês | Janela de 512 tokens; não decide tema |
| LlamaFirewall (Meta) | Framework para agentes | software `[não confirmado]`; CodeShield MIT | Injeção, desalinhamento, código inseguro | herda | Para agentes com ferramentas; excesso para chat simples |
| NeMo Guardrails (NVIDIA) | Biblioteca (Colang + YAML) | Apache-2.0 | Rails de entrada, diálogo, saída, tópico, jailbreak, PII | depende do modelo | Rails de tópico existem; doc em evolução (API renomeada) |
| NemoGuard Topic Control | LoRA sobre Llama 3.1 8B | licenças divergentes por canal | on-topic / off-topic conforme o tema do prompt | card marca inglês | Recebe a conversa inteira; treinado em poucos domínios |
| Guardrails AI | Biblioteca de validadores | Apache-2.0 | O que o validador do Hub fizer | depende | Inferência hospedada em descontinuação (2026) |
| OpenAI Guardrails / Agents SDK | Biblioteca e recurso do SDK | MIT | Jailbreak, off topic, moderação, PII, injeção em ferramenta, etc. | `[não confirmado]` | Entrada paralela ou bloqueante; modelo barato recomendado |
| Microsoft Prompt Shields / Azure AI Content Safety | Serviço | pago | Ataque de usuário e de documento; dano; groundedness (preview) | treinado majoritariamente em inglês; testar | Não decide aderência ao tema; não enviar o prompt de sistema |
| Google Model Armor | Serviço | pago | Injeção, URLs, dado sensível, conteúdo | testado em português entre outros | Turno único, sem histórico; menos de 3 palavras = sem decisão |
| AWS Bedrock Guardrails | Serviço | pago | Tópicos negados, filtros, PII, ataque de prompt (tier Standard) | Classic limitado; Standard amplo | Lógica é negar tema, não permitir só um |
| Lakera Guard | Serviço | comercial | Ataque de prompt, vazamento, conteúdo | doc cita 100+ idiomas (via busca) | Latência divulgada só por terceiros `[não confirmado]` |
| Cloudflare AI Gateway Guardrails | Serviço | pago | Llama Guard 3 + Prompt Guard 2 no gateway | herda | Política por gateway; streaming sem política de resposta |
| OpenAI Moderation API | Serviço | gratuita | 13 categorias de dano | `[não confirmado]` | Não é de tema nem de injeção |
| ProtectAI LLM Guard | Biblioteca | MIT | Scanners de entrada e saída | modelos em inglês `[não confirmado]` | Arquivado; vários scanners são lista/regex, o que não serve para decisão |
| Rebuff | Biblioteca | Apache-2.0 | Injeção em 4 camadas | não | Arquivado (2025), protótipo |

## Leitura prática

1. **Dano e ataque** (Llama Guard, Prompt Guard 2, Prompt Shields, Model Armor): úteis como camada adicional; não cobrem tema.
2. **Tema**: precisa de rubrica própria por modelo (opção (a) de [`evaluator-choice.md`](evaluator-choice.md)); NemoGuard Topic Control, off-topic da OpenAI e tópicos negados da AWS cobrem parte, com limites de idioma e de modelo de política.
3. **Biblioteca vs. serviço**: biblioteca dá controle e custo previsível, mas exige operar; serviço entrega rápido e cobra por chamada. Para multi-tenant com dados pessoais, confira onde o texto é enviado.
4. **Evite componentes de lista/regex** para decisão (Rebuff heurístico, scanners de substring do LLM Guard).
5. **Cuidado com acoplamento**: nomes e APIs mudam (NeMo renomeou classes; Guardrails AI muda a inferência hospedada). Isole o guardrail atrás de uma interface própria com contrato `{rótulo, motivo}`.

## Como escolher em 5 perguntas

| Pergunta | Se sim | Se não |
|---|---|---|
| O produto já usa um provedor de LLM com modelo menor barato? | Opção (a) com esse modelo (zero componente novo) | Considerar serviço gerenciado |
| Há dado pessoal ou de cliente que não pode sair do ambiente? | Modelo/serviço dentro do ambiente ou provedor já aprovado | Serviço externo é possível |
| O tráfego é majoritariamente português? | Medir cada candidato com casos próprios antes de adotar | — |
| Há ferramentas que alteram estado? | Verificação bloqueante e validação no servidor (não depender de classificador) | Paralelo é aceitável |
| O time consegue manter rubrica e massa de testes? | (a) ou (c) com dados próprios | Serviço pronto + testes mínimos |
