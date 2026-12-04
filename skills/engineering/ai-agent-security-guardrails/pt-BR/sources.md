# Fontes

Todas acessadas em 2026-12-04, lidas por ferramenta de busca e de leitura de páginas (resumo automático; a página inteira nem sempre foi lida). Tipos: **PRIM** (autor do padrão, norma, paper ou documentação oficial), **SEC** (análise de terceiros), **FORN** (fornecedor/marketing/produto). Todo texto desta skill é resumo próprio; nenhuma fonte foi copiada. Itens `[não confirmado]` não foram vistos na fonte e precisam de conferência antes de uso em decisão.

## Normas e guias de órgãos

| Fonte | URL | Tipo | Nota |
|---|---|---|---|
| OWASP Top 10 for LLM Applications 2025 (LLM01, 02, 05, 06, 07, 10 lidos) | https://genai.owasp.org/llm-top-10/ | PRIM | LLM03, 04, 08, 09: só nome `[não confirmado]` quanto a mitigações |
| OWASP LLM Prompt Injection Prevention Cheat Sheet | https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html | PRIM | Regex/palavras-chave não são fronteira |
| OWASP Top 10 for Agentic Applications 2026 (ASI01 a ASI10) | https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/ | PRIM | Dez/2025 |
| OWASP ASI01 Agent Goal Hijack | https://genai.owasp.org/agentic-applications-2026/asi01-agent-goal-hijack/ | PRIM | |
| OWASP Agentic AI Threats and Mitigations | https://genai.owasp.org/initiatives/agentic-ai-threats-and-mitigations/ | PRIM | Só página-índice `[não confirmado]` o conteúdo |
| NIST AI 100-2 E2025, Adversarial Machine Learning | https://csrc.nist.gov/pubs/ai/100/2/e2025/final | PRIM | Final em 2025-03-24 |
| NIST AI 600-1, Generative AI Profile | https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf | PRIM | Jul/2024; leitura parcial |
| UK NCSC, "Prompt injection is not SQL injection (it may be worse)" | https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection | PRIM | 2025-12-08 |
| CISA/NSA, Deploying AI Systems Securely | https://cisa.gov/news-events/alerts/2024/04/15/joint-guidance-deploying-ai-systems-securely | PRIM | Só o aviso; PDF `[não confirmado]` |
| ANPD, Radar Tecnológico nº 3, IA generativa | https://www.gov.br/anpd/pt-br/centrais-de-conteudo/documentos-tecnicos-orientativos/radar-tecnologico-inteligencia-artificial-generativa-versao-em-lingua-inglesa.pdf/@@display-file/file | PRIM | Estudo técnico, sem força de norma |

## Guias de fornecedores de modelo

| Fonte | URL | Tipo |
|---|---|---|
| Anthropic, Mitigate jailbreaks and prompt injections | https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks | FORN (doc oficial) |
| Anthropic, Reduce prompt leak | https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-prompt-leak | FORN |
| Anthropic, Mitigating prompt injections in browser use (2025-11-24) | https://www.anthropic.com/research/prompt-injection-defenses | FORN (pesquisa) |
| Anthropic, Constitutional Classifiers | https://www.anthropic.com/research/constitutional-classifiers ; https://arxiv.org/abs/2501.18837 | PRIM |
| Anthropic, Constitutional Classifiers++ | https://www.anthropic.com/research/next-generation-constitutional-classifiers ; https://arxiv.org/abs/2601.04603 | PRIM |
| Claude Code, Hooks / Permissions / Permission modes | https://code.claude.com/docs/en/hooks ; https://code.claude.com/docs/en/permissions ; https://code.claude.com/docs/en/permission-modes | PRIM (doc oficial; permissões lidas só em prévia) |
| OpenAI, Safety best practices | https://developers.openai.com/api/docs/guides/safety-best-practices | FORN |
| OpenAI, Agents SDK Guardrails | https://openai.github.io/openai-agents-python/guardrails/ | FORN |
| OpenAI, openai-guardrails-python | https://github.com/openai/openai-guardrails-python | PRIM |
| OpenAI, Moderation | https://developers.openai.com/api/docs/guides/moderation | FORN |
| OpenAI, The Instruction Hierarchy (Wallace et al., 2024) | https://arxiv.org/abs/2404.13208 | PRIM (só abstract) |
| Google, Mitigating prompt injection with a layered defense (2025-06-13) | https://blog.google/security/mitigating-prompt-injection-attacks/ | FORN |
| Google Workspace, continuous approach to indirect prompt injections (2026-04-02) | https://blog.google/security/google-workspaces-continuous-approach-to-mitigating-indirect-prompt-injections/ | FORN |
| Google SAIF | https://saif.google/secure-ai-framework | FORN |
| Google Model Armor | https://docs.cloud.google.com/security-command-center/docs/model-armor-overview | FORN |
| Microsoft MSRC, How Microsoft defends against indirect prompt injection (2025-07-29) | https://www.microsoft.com/en-us/msrc/blog/2025/07/how-microsoft-defends-against-indirect-prompt-injection-attacks | FORN |
| Microsoft, Prompt Shields | https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/jailbreak-detection | FORN |
| Microsoft, Azure AI Content Safety overview | https://learn.microsoft.com/en-us/azure/ai-services/content-safety/overview | FORN |
| AWS, Bedrock Guardrails (visão geral, denied topics, prompt attack) | https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html ; .../guardrails-denied-topics.html ; .../guardrails-prompt-attack.html | FORN |
| Cloudflare, AI Gateway Guardrails | https://developers.cloudflare.com/ai-gateway/features/guardrails/ | FORN |
| Lakera Guard | https://docs.lakera.ai/docs/quickstart | FORN (latência `[não confirmado]`) |

## Papers e padrões de design

| Fonte | URL | Tipo |
|---|---|---|
| Design Patterns for Securing LLM Agents against Prompt Injections (Beurer-Kellner et al., 2025) | https://arxiv.org/abs/2506.08837 | PRIM |
| CaMeL, Defeating Prompt Injections by Design (Debenedetti et al., 2025) | https://arxiv.org/abs/2503.18813 | PRIM |
| Simon Willison, Dual LLM pattern (2023) | https://simonwillison.net/2023/Apr/25/dual-llm-pattern/ | PRIM (blog do autor) |
| Simon Willison, The lethal trifecta (2025-06-16) | https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/ | PRIM |
| Meta, Agents Rule of Two (2025-10-31) | https://ai.meta.com/blog/practical-ai-agent-security/ | FORN/PRIM |
| Spotlighting (Hines et al., Microsoft, 2024) | https://arxiv.org/abs/2403.14720 | PRIM |
| StruQ | https://arxiv.org/abs/2402.06363 | PRIM (abstract) |
| SecAlign | https://arxiv.org/abs/2410.05451 | PRIM (abstract) |
| Instructional Segment Embedding | https://arxiv.org/abs/2410.09102 | PRIM (abstract) |
| The Attacker Moves Second | https://arxiv.org/abs/2510.09023 | PRIM (abstract; nomes das 12 defesas `[não confirmado]`) |
| Securing the Agent: multitenant retrieval and tool use (2026) | https://arxiv.org/abs/2605.05287 | PRIM, preprint não revisado |
| JudgeDeceiver | https://arxiv.org/abs/2403.17710 | PRIM (via busca) |
| Evasão de guardrails por injeção de caracteres | https://arxiv.org/abs/2504.11168 | PRIM (via busca) |
| Judging LLM-as-a-judge (vieses de juiz) | https://arxiv.org/abs/2306.05685 | PRIM |
| CantTalkAboutThis (NVIDIA, controle de tema) | https://arxiv.org/abs/2404.03820 | PRIM (via busca) |
| XSTest | https://arxiv.org/abs/2308.01263 | PRIM |
| OR-Bench | https://arxiv.org/abs/2405.20947 | PRIM |
| LlamaFirewall | https://arxiv.org/abs/2505.03574 | PRIM |

## Modelos, bibliotecas e repositórios

| Fonte | URL | Tipo |
|---|---|---|
| Llama Guard 3 8B / Guard 4 / Prompt Guard 2 (model cards) | https://github.com/meta-llama/PurpleLlama | PRIM |
| NVIDIA NeMo Guardrails | https://github.com/NVIDIA/NeMo-Guardrails | PRIM |
| NemoGuard Topic Control | https://huggingface.co/nvidia/llama-3.1-nemoguard-8b-topic-control | PRIM |
| Guardrails AI | https://github.com/guardrails-ai/guardrails | PRIM |
| Semantic Router | https://github.com/aurelio-labs/semantic-router | PRIM |
| ProtectAI LLM Guard (arquivado) / Rebuff (arquivado) | https://github.com/protectai/llm-guard ; https://github.com/protectai/rebuff | PRIM |
| garak | https://github.com/NVIDIA/garak | PRIM |
| PyRIT | https://github.com/microsoft/PyRIT | PRIM |
| promptfoo | https://github.com/promptfoo/promptfoo | PRIM |
| Giskard | https://github.com/Giskard-AI/giskard-oss | PRIM |
| DeepTeam | https://github.com/confident-ai/deepteam | PRIM |
| Inspect | https://github.com/UKGovernmentBEIS/inspect_ai | PRIM |
| HarmBench | https://github.com/centerforaisafety/HarmBench | PRIM |
| JailbreakBench | https://github.com/JailbreakBench/jailbreakbench | PRIM |
| BIPIA | https://github.com/microsoft/BIPIA | PRIM |
| AgentDojo | https://github.com/ethz-spylab/agentdojo | PRIM |
| InjecAgent | https://github.com/uiuc-kang-lab/InjecAgent | PRIM |
| Tensor Trust | https://github.com/HumanCompatibleAI/tensor-trust-data | PRIM |
| In-the-wild jailbreak prompts | https://github.com/verazuo/jailbreak_llms | PRIM |
| Estudo brasileiro de jailbreak em português (SBSeg estendido) | https://sol.sbc.org.br/index.php/sbseg_estendido/article/download/44560/44323/ | PRIM (amostra pequena) |

## Lacunas conhecidas

- Nenhuma fonte lida mede: juiz da mesma família do modelo principal em guardrails; temperatura 0 e falha fechada como prática validada; flag de tema na mesma chamada; política "na dúvida, deixa passar o legítimo". São hipóteses a validar com a massa de testes do produto.
- Não há, nas fontes lidas, padrão de formato de auditoria de conversas de IA.
- Latência e custo de Llama Guard e NemoGuard, e português do NemoGuard Topic Control: `[não confirmado]`.
